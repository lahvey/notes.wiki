## Sentry

### .env.custom
https://github.com/getsentry/self-hosted#customize-dotenv-env-file

### Docker
when starting sentry by docker-compose, got Error: `context canceled`, mostly because the network is not stable, maybe the [Proxy](Github#gfw) is lost.

### Storage
sentry-kafka consumes too much storage:
- `docker system df -v`
- not solved (maybe by [clean up](https://github.com/getsentry/self-hosted?tab=readme-ov-file#event-retention))