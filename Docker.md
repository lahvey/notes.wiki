## Sentry

### .env.custom
https://github.com/getsentry/self-hosted#customize-dotenv-env-file

### Docker
when starting sentry by docker-compose, got Error: `context canceled`, mostly because the network is not stable, maybe the [Proxy](Linux#gfw) is lost. It requires the use of both HTTP proxy and SOCKS proxy interchangeably.

### Storage
sentry-kafka consumes too much storage:
- `docker system df -v`
- not solved (maybe by [clean up](https://github.com/getsentry/self-hosted?tab=readme-ov-file#event-retention), [reducing disk usage](https://develop.sentry.dev/self-hosted/troubleshooting/#reducing-disk-usage) and [run by custom env](https://develop.sentry.dev/self-hosted/#configuration))