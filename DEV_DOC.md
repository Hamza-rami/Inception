<div align="center">

# 🛠️ Inception — Technical Documentation

**Architecture, internals, and design rationale.**

This document explains **how** the Inception infrastructure is built: the container topology, networking model, TLS termination, PHP-FPM bridge, the WordPress bootstrap sequence, and the reasoning behind every major decision.

[Overview](#-1-overview) · [Structure](#-2-project-structure) · [Docker Architecture](#-3-docker-architecture) · [Network](#-4-network) · [Volumes](#-5-volumes) · [Nginx & TLS](#-6-nginx) · [PHP-FPM](#-7-php-fpm) · [WordPress Bootstrap](#-8-wordpress) · [MariaDB](#-9-mariadb) · [Redis](#-10-redis) · [FTP](#-11-ftp) · [Adminer](#-12-adminer) · [Netdata](#-13-netdata) · [Startup Order](#-14-startup-order) · [Request Lifecycle](#-15-request-lifecycle) · [Security](#-16-security) · [Design Choices](#-17-design-choices) · [Technologies](#-18-technologies)

</div>

---

## 1. Overview

The project builds a **complete web infrastructure** using **Docker Compose**. Every service runs in its own container and communicates through an isolated bridge network.

```
                         ┌───────────┐
                         │  Browser  │
                         └─────┬─────┘
                               │ HTTPS :443
                               ▼
                         ┌───────────┐
                         │   Nginx   │  (TLS termination, reverse proxy)
                         └─────┬─────┘
                               │ FastCGI
                               ▼
                         ┌───────────┐
                         │  PHP-FPM  │  (WordPress runtime)
                         └─────┬─────┘
                               │
                  ┌────────────┴────────────┐
                  ▼                         ▼
            ┌──────────┐               ┌──────────┐
            │  Redis   │               │ MariaDB  │
            │  cache   │               │   data   │
            └──────────┘               └──────────┘
```

---

## 2. Project Structure

```
srcs/
├── docker-compose.yml        # Stack definition, networks, volumes
├── .env                      # Environment variables & secrets
└── requirements/
    ├── nginx/                # Reverse proxy + TLS
    │   ├── Dockerfile
    │   ├── conf/nginx.conf
    │   └── tools/            # OpenSSL cert generation
    ├── wordpress/            # PHP-FPM + WordPress
    │   ├── Dockerfile
    │   └── tools/            # WP-CLI bootstrap script
    ├── mariadb/              # Database
    │   ├── Dockerfile
    │   └── tools/            # Init / start scripts
    └── bonus/
        ├── redis/            # Object cache
        ├── ftp/              # vsftpd
        ├── adminer/          # DB web UI
        ├── static/           # Static website
        └── netdata/          # Real-time monitoring
```

---

## 3. Docker Architecture

Each service follows the canonical Docker principle:

> **One service per container.**

This produces the following benefits:

- ✅ **Independent updates** — a WordPress upgrade never touches the database image.
- ✅ **Easier debugging** — isolate the failing service with `docker logs <name>`.
- ✅ **Better isolation** — namespace + cgroup boundaries per service.
- ✅ **Smaller images** — every Dockerfile only ships the layers a single service needs.

---

## 4. Network

All services belong to a single custom **bridge network** declared in `docker-compose.yml`:

```yaml
networks:
  inception:
    driver: bridge
```

Docker's **built-in DNS** automatically resolves service names to their container IPs. Example resolution path:

```
wordpress
   │
   ▼  (Docker DNS)
mariadb
   │
   ▼
172.x.x.x  ← ephemeral, do not hardcode
```

**Services never use fixed IP addresses** — the IP a container receives today is not the one it will have tomorrow.

---

## 5. Volumes

Persistent data is stored in **Docker named volumes**, decoupled from the host filesystem.

| Service     | Mount Point        | Purpose                    |
|-------------|--------------------|----------------------------|
| MariaDB     | `/var/lib/mysql`   | Database files             |
| WordPress   | `/var/www/html`    | Themes, plugins, uploads   |
| Netdata   ¹ | `/proc`, `/sys`    | Read-only host metrics     |

¹ Netdata uses **bind mounts** for `/proc` and `/sys` because it needs to read host kernel stats from inside the container.

Volumes guarantee data persistence even if containers are recreated by `docker compose up`.

---

## 6. Nginx

**Responsibilities:**

- HTTPS termination
- Reverse proxy
- Static file serving
- FastCGI forwarding to PHP-FPM

**Main configuration blocks:**

- `server { ... }` block
- `listen 443 ssl;`
- `server_name`
- `location / { ... }` matching
- `fastcgi_pass wordpress:9000;`

**Nginx never executes PHP directly.** It only forwards requests to the PHP-FPM pool over the FastCGI protocol.

---

## 7. TLS / SSL

The infrastructure uses a **self-signed certificate** generated with OpenSSL at build time.

Generated artifacts:

- `nginx.crt` — public certificate
- `nginx.key` — private key

**TLS is terminated at Nginx** before any request is forwarded to PHP-FPM or the static site. Internal traffic between Nginx and backends stays plaintext on the private `inception` network.

---

## 8. PHP-FPM

PHP-FPM is the runtime that actually executes WordPress PHP scripts.

```
Nginx
   │
   │  FastCGI (port 9000)
   ▼
PHP-FPM
```

PHP-FPM maintains a **pool of worker processes** instead of forking a new process per request, which is what makes it viable for production traffic.

---

## 9. WordPress Bootstrap

The WordPress init script performs the following sequence:

1. **Wait for MariaDB** — retries `mysqladmin ping` until the DB accepts connections.
2. **Download WordPress** core if not present.
3. **Generate `wp-config.php`** from the `.env` values.
4. **Configure Redis** as the object cache drop-in.
5. **Install WordPress** core.
6. **Create administrator** user (from `.env`).
7. **Create author** user (from `.env`).
8. **Install Redis Cache plugin** and enable the object cache drop-in.

Installation only runs when `wp-config.php` does not already exist — making subsequent restarts idempotent.

---

## 10. MariaDB

The MariaDB init script performs:

1. Initialize the database
2. Create the application database
3. Create the application user
4. Grant privileges to the application user
5. Start the MariaDB server

All WordPress application data is stored in this container's volume.

---

## 11. Redis

Redis is configured as the **WordPress object cache** drop-in.

**Purpose:**

- Cache frequently requested objects
- Reduce SQL queries to MariaDB
- Improve response time

> ⚠️ Redis **does not replace MariaDB** — it sits in front of it. MariaDB remains the source of truth.

---

## 12. FTP

`vsftpd` provides remote file management for the WordPress volume.

**Configuration:**

- ✅ Local users only
- ❌ Anonymous login disabled
- ✅ Chroot enabled (user jailed to its home directory)
- ✅ Passive mode enabled (port range `30000–30009`)

The FTP user is added to the `www-data` group so it can modify WordPress files while preserving ownership on the shared volume.

---

## 13. Adminer

Adminer is a lightweight PHP database management tool, served behind Nginx.

**Used for:**

- Browsing tables
- Executing arbitrary SQL
- Managing users and privileges

---

## 14. Netdata

Netdata provides **real-time system and container monitoring**.

**Mounted resources:**

- `/proc` (read-only)
- `/sys` (read-only)
- `docker.sock` (for container stats)

**Displays metrics for:**

- CPU
- Memory
- Network
- Per-container Docker stats

---

## 15. Startup Order

Although Docker Compose creates containers in dependency order, **service readiness is not guaranteed** just because a container started.

WordPress handles this by looping:

```bash
mysqladmin ping -h mariadb
```

…until MariaDB accepts connections, then proceeding with the bootstrap. This avoids the classic "WordPress can't connect on first boot" race condition.

---

## 16. Request Lifecycle

A typical cache-miss request walks the full stack:

```
Browser
   │
   ▼  HTTPS
Nginx
   │
   ▼  FastCGI
PHP-FPM
   │
   ▼
WordPress
   │
   ▼
Redis  ──►  cache HIT  ──►  return cached object
   │
   ▼  cache MISS
MariaDB
   │
   ▼
WordPress
   │
   ▼  HTML
Nginx
   │
   ▼
Browser
```

---

## 17. Security

| Control                          | Status |
|----------------------------------|--------|
| HTTPS only                       | ✅     |
| Self-signed TLS certificate      | ✅     |
| Dedicated MariaDB user (no root) | ✅     |
| Anonymous FTP disabled           | ✅     |
| FTP chroot enabled               | ✅     |
| Container namespace isolation    | ✅     |
| Persistent data isolated         | ✅     |

---

## 18. Design Choices

### Virtual Machine vs Docker

The project uses Docker because containers share the host kernel while remaining isolated by namespaces and cgroups — making them lighter and faster to start than full VMs.

### Secrets vs Environment Variables

Environment variables are used because this stack runs on plain Docker Compose (no Swarm / Kubernetes). Sensitive values are centralized in `srcs/.env`, which is excluded from version control.

### Bridge Network vs Host Network

A bridge network isolates services while providing automatic DNS resolution between containers — the right default for multi-container apps. The host network is reserved for performance-sensitive or debugging cases.

### Named Volumes vs Bind Mounts

Named volumes are used for persistent application data because Docker manages their lifecycle independently from the host filesystem. Bind mounts appear only where strictly required (Netdata's `/proc` and `/sys`).

---

## 19. Technologies

- 🐳 Docker & Docker Compose
- 🐧 Debian (Bullseye)
- 🌐 Nginx
- 🐘 PHP-FPM
- 📝 WordPress
- 🗄️ MariaDB
- ⚡ Redis
- 📁 vsftpd (FTP)
- 🔍 Adminer
- 📊 Netdata
- 🔐 OpenSSL

---

<div align="center">

Back to [README](./README.md) · User guide in [USER_DOC.md](./USER_DOC.md)

</div>
