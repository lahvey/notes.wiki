## Sentry

### .env.custom
https://github.com/getsentry/self-hosted#customize-dotenv-env-file

### Docker Desktop
- Remove proxy setting (`overrideProxy*`) from `C:\Users\[USERNAME]\AppData\Roaming\Docker\settings.json`

### Docker
- when ./install.sh sentry, **It requires the use of both HTTP proxy and SOCKS proxy interchangeably**.
- when docker images need to install packages, unset the proxy.
```shell
export https_proxy=http://127.0.0.1:1080 && export http_proxy=http://127.0.0.1:1080 && export no_proxy=localhost,127.0.0.1
unset https_proxy && unset http_proxy
curl -v -x http://127.0.0.1:1080 https://www.google.com
```
or
```shell
ALL_PROXY=http://127.0.0.1:1080 ./install.sh
```
- when starting sentry by docker-compose, got Error: `context canceled`, mostly because the network is not stable, maybe the [Proxy](Linux#gfw) is lost.
- for error like this:

`W: Failed to fetch http://deb.debian.org/debian/dists/bookworm/InRelease  Could not connect to 127.0.0.1:8080 (127.0.0.1). - connect (111: Connection refused)`

it might have already cached the proxy, so `docker-compose build --no-cache symbolicator-cleanup` or `docker-compose build --no-cache` may work.

or use aliyun mirror (`/etc/docker/daemon.json`) for first part install, and after send data choice, use docker proxy.
```conf
{
  "data-root": "/data/docker",
  "registry-mirrors": ["https://xxx.mirror.aliyuncs.com"]
}
```

### Storage
sentry-kafka consumes too much storage:
- `docker system df -v`
- not solved (maybe by [clean up](https://github.com/getsentry/self-hosted?tab=readme-ov-file#event-retention), [reducing disk usage](https://develop.sentry.dev/self-hosted/troubleshooting/#reducing-disk-usage) and [run by custom env](https://develop.sentry.dev/self-hosted/#configuration))
```sh
#!/bin/bash

docker exec -i sentry-self-hosted-postgres-1 bash -c "psql -U postgres -d postgres -c \"DELETE FROM public.nodestore_node WHERE \"timestamp\" < NOW() - INTERVAL '7 days';\""

docker exec -i sentry-self-hosted-postgres-1 bash -c "psql -U postgres -d postgres -c 'VACUUM FULL public.nodestore_node;'"

```