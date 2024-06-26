## Sentry
when starting sentry by docker-compose, got Error: `context canceled`, mostly because the network is not stable, maybe the proxy connection is lost.

sentry-kafka consumes too much storage:
- `docker system df -v`
- not solved