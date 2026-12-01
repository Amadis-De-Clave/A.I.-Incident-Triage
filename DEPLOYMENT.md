# Deployment

The API ships as a Docker image and can run on any Docker/Compose host or container
platform. This repository's Compose stack is for local development; it starts
PostgreSQL and Redis with development credentials and exposes their ports. Do not use
that stack as a public production deployment.

## Compose with managed data services

Provision PostgreSQL and Redis first, then create an untracked `.env` file containing
their connection URLs and a long, unique API key:

```dotenv
DATABASE_URL=postgresql://...
REDIS_URL=rediss://...
API_KEY=replace-with-a-long-random-secret
```

Start the API:

```sh
docker compose -f docker-compose.production.yml up --build -d
curl http://127.0.0.1:8000/health
```

The service binds to loopback so it can sit behind a TLS-terminating reverse proxy.
The API applies Alembic migrations during startup. The configured API key is required
for application endpoints; health, readiness, and metrics remain unauthenticated so
platform probes can work. Configure the public proxy to restrict `/metrics` and to
forward `X-API-Key` only over TLS. The built-in rate limiter is process-local; use a
shared gateway limit for multi-replica deployments.

Keep `.env` out of source control and use your hosting provider's secret manager in
place of a file where available. Use managed database backups, monitor `/ready` and
application logs, and test restore procedures before relying on persistent data.

## Before accepting real traffic

- Use strong, rotated secrets and TLS at the public edge.
- Restrict database and Redis network access to the application.
- Size PostgreSQL connections for the total API replica count.
- Add gateway-level authentication/rate limiting if the API key is not an adequate
  identity model for your users.
- Protect the metrics endpoint at the proxy and review retention for incident data.

This is a portable deployment baseline, not a managed cloud deployment or an uptime
guarantee.
