# 🌍 Webapp (Symfony + Docker)

Symfony web application deployed using Docker Compose (Nginx + PHP-FPM + PostgreSQL).

## Structure

- `docker-compose.yml` : Docker stack configuration.
- `docker/` : Dockerfile + Nginx configuration.
- `symfony/` : application source code.

## Startup

```bash
docker compose up -d --build