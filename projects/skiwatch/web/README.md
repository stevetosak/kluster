# skiwatch web

The ski conditions service, meant for **https://skiwatch.tosak.net**. The image
`stevetosak/skiwatch` is one static Go binary on port 8080 (`Dockerfile` in
[stevetosak/skiwatch](https://github.com/stevetosak/skiwatch)). Its default
command `serve` does not migrate, so the initContainer runs `migrate` first
with the same `DATABASE_URL`, the only variable, from the Secret `credentials`.

The ArgoCD Application `skiwatch-web` syncs the overlay. The skiwatch CI pushes
`latest` and `alpha-<sha>` from `main`; its deploy job bumps `newTag` through
the tag-bump action.

The host carries no Cloudflare Access: the scheduled task posts its reports
from outside with a token of its own.

## Applied out of band

```bash
cd tools/kluster && kluster services seed --env live          # the namespace and the Secret (Plan Mode first)
kubectl apply -f projects/skiwatch/web/manifests/service.yaml
```

The database also needs the two grants of
[`core/cnpg/README.md`](../../../core/cnpg/README.md).

## Going live

The overlay holds 0 replicas, and the project has no `httproute.yaml`, because
a route needs a Probe target (`kluster services check`), and a target without a
running app fires `PublicHostDown`. Once the first tag bump is merged:

1. A pull request sets `count: 1`, adds `projects/skiwatch/httproute.yaml` with
   a response header `X-Robots-Tag: noindex, nofollow` (search engines must not
   list the page), and adds `https://skiwatch.tosak.net/health/live` to
   `public-hosts-2xx` in `core/monitoring/probes/public-hosts.yaml`.
2. Before its merge, the route is applied from the branch and
   `skiwatch.tosak.net` gets its proxied A record, so that the probe finds both.
3. After the merge, the pod is ready and
   `https://skiwatch.tosak.net/health` answers 200.
