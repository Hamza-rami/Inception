<div align="center">

# 👤 Inception — User Guide

**How to build, run, and use the Inception infrastructure.**

This is the end-user manual. It covers what you need to install, how to bring the stack up, and how to reach each service once it's running.

[Prerequisites](#-1-prerequisites) · [Build & Run](#-2-build--run) · [Stop & Clean](#-3-stop--clean) · [Access Services](#-4-access-services) · [Useful Commands](#-5-useful-commands) · [Troubleshooting](#-6-troubleshooting) · [Architecture](#-7-architecture)

</div>

---

## 1. Prerequisites

Before running the project, make sure you have:

| Tool             | Check                          |
|------------------|--------------------------------|
| Docker Engine    | `docker --version`             |
| Docker Compose   | `docker compose version`       |
| GNU Make         | `make --version`               |

```bash
docker --version
docker compose version
make --version
```

---

## 2. Build & Run

### Build every image and start the full stack

```bash
make
```

This is equivalent to `docker compose up --build -d`.

### Build only (without starting)

```bash
docker compose build
```

### Launch an already-built stack

```bash
make up
# or
docker compose up -d
```

---

## 3. Stop & Clean

| Goal                          | Command                                  |
|-------------------------------|------------------------------------------|
| Stop the stack (keep volumes) | `make down`                              |
| Stop + remove volumes         | `make clean`                             |
| Full reset (containers, volumes, images) | `make fclean`                  |
| Rebuild from scratch          | `make re`                                |

Or directly with Docker Compose:

```bash
docker compose down             # stop
docker compose down -v          # stop + delete volumes
docker system prune -af         # nuke unused images, networks, build cache
```

---

## 4. Access Services

> ⚠️ A self-signed certificate is used, so your browser will warn about an insecure connection on first visit. This is **expected** — accept the warning to continue.

### WordPress site

```
https://<DOMAIN_NAME>
```

Example (42 campus setup): `https://hrami.42.fr`

### WordPress admin panel

```
https://<DOMAIN_NAME>/wp-admin
```

Sign in with the administrator credentials defined in your `.env`:

- `WP_ADMIN` / `WP_ADMIN_PASSWORD`

### FTP

| Setting      | Value             |
|--------------|-------------------|
| Host         | `<DOMAIN_NAME>`   |
| Port         | `21`              |
| Username     | `FTP_USER`        |
| Password     | `FTP_PASSWORD`    |
| Passive ports| `30000–30009`     |

### Adminer (DB web UI)

```
https://<DOMAIN_NAME>/adminer
```

Sign in with the MariaDB credentials from your `.env`:

- Server: `mariadb`
- User: `MYSQL_USER`
- Password: `MYSQL_PASSWORD`
- Database: `MYSQL_DATABASE`

### Netdata (monitoring)

```
https://<DOMAIN_NAME>/netdata
```

Displays real-time metrics for:

- CPU
- Memory
- Network
- Docker containers

---

## 5. Useful Commands

```bash
# List running containers
docker ps

# Tail logs for the whole stack
docker compose logs -f

# Logs for a single service
docker compose logs -f nginx
docker compose logs -f wordpress
docker compose logs -f mariadb

# Open an interactive shell inside a container
docker exec -it wordpress bash
docker exec -it mariadb bash

# Inspect a container
docker inspect wordpress

# List volumes (verify persistence is in place)
docker volume ls
```

---

## 6. Troubleshooting

### 🔒 Browser shows an SSL warning

**Expected behavior.** The project ships a self-signed certificate. Click through the warning to proceed. In production you'd swap this for a real CA-issued cert (e.g. Let's Encrypt).

### ❌ WordPress can't connect to MariaDB

```bash
docker compose ps
```

Make sure `mariadb` is in the `running` state, not `starting` or `restarting`. The WordPress init script will retry on its own once MariaDB is ready.

### ❌ FTP won't connect

Check that:

- Port `21` is exposed on the host.
- Passive ports `30000–30009` are exposed.
- Your client is using the right credentials (`FTP_USER` / `FTP_PASSWORD`).
- Your firewall / NAT isn't blocking the passive port range.

### 💾 My changes disappeared after restart

```bash
docker volume ls
```

Both `mariadb_data` and `wordpress_data` should be present. If they are, your data is safe — `make down` keeps volumes, only `make clean` and `make fclean` remove them.

### 🐳 Container won't start / build fails

```bash
docker compose logs <service>
```

Read the last 30–50 lines — they almost always point to the actual error (bad env var, port already in use on the host, etc.).

---

## 7. Architecture

```
   Browser
      │
      │  HTTPS
      ▼
   Nginx
      │
      │  FastCGI
      ▼
   PHP-FPM  ─────►  WordPress
                       │
                ┌──────┴──────┐
                ▼             ▼
             Redis         MariaDB
```

---

<div align="center">

Back to [README](./README.md) · Deep dive in [DEV_DOC.md](./DEV_DOC.md)

</div>
