# Containerized Web Infrastructure

A 1337 Docker Compose stack for WordPress, MariaDB and Nginx.

## Architecture and features

Nginx terminates local HTTPS and routes traffic to WordPress/PHP-FPM. MariaDB stores WordPress data, and Redis provides caching. Compose also defines a static site, Adminer, FTP and Netdata. Containers use Debian Bookworm-based images and named volumes.

## Build and use

Use Docker Engine, the Docker Compose plugin and Make. This is a local learning stack, not a production deployment. Configure your own development values privately before bringing it up, and never reuse demonstration credentials.

```bash
make
docker compose -f srcs/docker-compose.yml ps
make down
```

`make clean` removes volumes; `make fclean` additionally removes images. Review [Developer notes](DEV_DOC.md) and the [User guide](USER_DOC.md) before resetting the stack.
