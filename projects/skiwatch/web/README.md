# skiwatch web

The ski conditions service at **https://skiwatch.tosak.net**. The image
`stevetosak/skiwatch` is one static Go binary on port 8080 (`Dockerfile` in
[stevetosak/skiwatch](https://github.com/stevetosak/skiwatch)). Its default
command `serve` does not migrate, so the initContainer runs `migrate` first
with the same `DATABASE_URL`, the only variable, from the Secret `credentials`.

The ArgoCD Application `skiwatch-web` syncs the overlay. The skiwatch CI pushes
`latest` and `alpha-<sha>` from `main`; its deploy job bumps `newTag` through
the tag-bump action.

The host carries no Cloudflare Access: the scheduled task posts its reports
from outside with a token of its own. The page is open to anyone with the
link, and the route adds `X-Robots-Tag` so that search engines do not list it.

Port 9090 serves `/metrics` to Prometheus alone. It names every watch, and a
watch is open to anyone who knows its address, so the port stays out of the
Service and the route. `SkiwatchReportMissing`
([`rules/skiwatch.yaml`](../../../core/monitoring/rules/skiwatch.yaml)) warns
when a watch had no good report for 14 hours.

## Applied out of band

```bash
cd tools/kluster && kluster services seed --env live          # the namespace and the Secret (Plan Mode first)
kubectl apply -f projects/skiwatch/web/manifests/service.yaml
kubectl apply -f projects/skiwatch/httproute.yaml
```

The database also needs the two grants of
[`core/cnpg/README.md`](../../../core/cnpg/README.md).
