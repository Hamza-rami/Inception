<div align="center">

# 🐳 Inception

**A fully containerized web infrastructure built from scratch with Docker.**

Built as part of the **42 School** curriculum, this project deploys a complete production-like stack — **Nginx, WordPress, MariaDB, Redis, FTP, Adminer, a static site, and Netdata** — each running in its own isolated container, wired together through a custom Docker network with persistent volumes and self-signed TLS.

<br>

![Made with Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Shell](https://img.shields.io/badge/Shell_Script-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)
![42](https://img.shields.io/badge/42-000000?style=for-the-badge&logo=42&logoColor=white)

<br>

[Overview](#-overview) · [Architecture](#-architecture) · [Tech Stack](#-tech-stack) · [Quick Start](#-quick-start) · [Services](#-services) · [Project Structure](#-project-structure) · [Design Choices](#-design-choices) · [Resources](#-resources)

</div>

---

## 📌 Overview

**Inception** is a system administration project focused on building a complete web infrastructure using **Docker** and **Docker Compose**.

The goal: every service runs in **its own container**, built from a custom **Debian Bullseye** image, communicating over a private bridge network and persisting data through Docker named volumes. The entry point is an Nginx reverse proxy that terminates TLS, behind which WordPress (PHP-FPM) serves dynamic content backed by MariaDB, with Redis caching requests, FTP for file uploads, Adminer for DB administration, a static site, and Netdata for real-time monitoring.

This was a hands-on deep dive into containerization, networking, TLS, and infrastructure-as-code.

---

## 🏗️ Architecture

```
                          ┌──────────────┐
                          │   Browser    │
                          └──────┬───────┘
                                 │  HTTPS :443
                                 ▼
                          ┌──────────────┐
                          │     Nginx    │  ◀── TLS termination
                          └──────┬───────┘
                  ┌──────────────┼──────────────┐
                  │              │              │
                  ▼              ▼              ▼
           ┌────────────┐ ┌──────────┐ ┌──────────────┐
           │ WordPress  │ │ Static   │ │   Adminer    │
           │  (PHP-FPM) │ │  Site    │ │  (DB admin)  │
           └─────┬──────┘ └──────────┘ └──────┬───────┘
                 │                            │
                 └────────────┬───────────────┘
                              ▼
                       ┌────────────┐
                       │  MariaDB   │  ◀── persistent volume
                       └────────────┘

   Redis (object cache)  ·  FTP (file upload)  ·  Netdata (monitoring)
```

All services share a single custom Docker **bridge network** named `inception`. Only Nginx (443) and FTP (21, 30000-30009) are exposed to the host.

---

## 🧰 Tech Stack

| Layer            | Technology                                |
|------------------|-------------------------------------------|
| **Containerization** | Docker, Docker Compose                |
| **Web Server**   | Nginx (reverse proxy + TLS)               |
| **CMS**          | WordPress on PHP-FPM                      |
| **Database**     | MariaDB                                   |
| **Cache**        | Redis                                     |
| **DB Admin**     | Adminer                                   |
| **Monitoring**   | Netdata                                   |
| **File Transfer**| vsftpd (FTP)                              |
| **Base Image**   | Debian Bullseye (custom Dockerfiles)      |
| **TLS**          | Self-signed OpenSSL certificates          |
| **Automation**   | GNU Make                                  |

---

## ⚡ Quick Start

### Prerequisites

- Docker Engine 20+
- Docker Compose v2+
- `make`

### Run it

```bash
# 1. Clone the repository
git clone https://github.com/Hamza-rami/Inception.git
cd Inception

# 2. Configure your environment
cp srcs/.env srcs/.env.local   # then edit with your secrets

# 3. Build and start the full stack
make

# 4. Open the site
open https://localhost
```

### Useful commands

```bash
make           # build images and start all services
make down      # stop the stack (keeps volumes)
make clean     # stop and remove volumes
make fclean    # full reset: remove containers, volumes, and images
make re        # fclean + up
```

---

## 🧩 Services

| Service       | Role                                                 | Port(s)                  |
|---------------|------------------------------------------------------|--------------------------|
| **Nginx**     | Reverse proxy, TLS termination, static file serving  | `443`                    |
| **WordPress** | PHP-FPM application server                           | internal                 |
| **MariaDB**   | Persistent relational database                       | internal                 |
| **Redis**     | WordPress object cache                               | internal                 |
| **Adminer**   | Web UI for MariaDB                                   | internal (via Nginx)     |
| **FTP**       | File upload to the WordPress volume                  | `21`, `30000-30009`      |
| **Static**    | Lightweight static website served by Nginx           | internal                 |
| **Netdata**   | Real-time system & container monitoring              | internal (via Nginx)     |

---

## 📁 Project Structure

```
Inception/
├── Makefile                       # Build / clean / reset orchestration
├── README.md                      # You are here
├── DEV_DOC.md                     # Deep technical documentation
├── USER_DOC.md                    # End-user guide
└── srcs/
    ├── docker-compose.yml         # Stack definition
    ├── .env                       # Environment variables & secrets
    └── requirements/
        ├── nginx/                 # Reverse proxy
        │   ├── Dockerfile
        │   ├── conf/nginx.conf
        │   └── tools/             # TLS cert generation
        ├── wordpress/             # PHP-FPM + WordPress
        │   ├── Dockerfile
        │   └── tools/             # WP-CLI bootstrap
        ├── mariadb/               # Database
        │   ├── Dockerfile
        │   └── tools/             # Init scripts
        └── bonus/
            ├── redis/             # Object cache
            ├── ftp/               # vsftpd
            ├── adminer/           # DB web UI
            ├── static/            # Static site
            └── netdata/           # Monitoring agent
```

---

## 🎯 Design Choices

- **One service per container** — each component is isolated, independently restartable, and replaceable.
- **Custom Debian Bullseye images** — no pre-built shortcuts; every Dockerfile is hand-written with only the layers each service needs.
- **Custom bridge network** — services resolve each other through Docker DNS instead of hard-coded IPs.
- **Docker named volumes** — persistent data lives outside the container lifecycle and is portable across hosts.
- **TLS at the edge** — Nginx terminates HTTPS so backends speak plain HTTP on a private network.
- **No root processes in containers** — services run as dedicated users where possible.
- **Single entry point** — `make` is the only command a user needs to remember.

---

## ⚖️ Comparisons

### Virtual Machines vs Docker

| Virtual Machine          | Docker                              |
|--------------------------|-------------------------------------|
| Includes a full Guest OS  | Shares the host kernel              |
| Heavy                     | Lightweight                         |
| Slow startup              | Starts in seconds                   |
| Large storage footprint   | Small image size                    |
| Hardware-level isolation  | OS-level virtualization             |

### Secrets vs Environment Variables

- **Environment variables** — convenient for non-sensitive configuration; visible inside the container environment.
- **Docker Secrets** — mounted as in-memory files; recommended for passwords and private data. Where the runtime allowed, credentials are passed through `secrets:` instead of plain env vars.

### Bridge Network vs Host Network

- **Bridge (used here)** — containers talk via Docker DNS, isolated from the host; recommended for multi-container apps.
- **Host** — shares the host's network stack; no isolation; reserved for performance or debugging.

### Named Volumes vs Bind Mounts

- **Named volumes (used here)** — managed by Docker, portable, decoupled from host path layout — best for production data.
- **Bind mounts** — map a host directory directly; useful in dev for live reload, risky in prod.

---

## 🛠️ Skills Demonstrated

- Containerization with **Docker** and **Docker Compose**
- Writing lean, multi-stage **Dockerfiles** from scratch on Debian
- **TLS** certificate generation and HTTPS configuration
- **Reverse proxy** design with Nginx
- **Linux networking**, DNS, and bridge networks
- **Persistence** strategies and volume management
- **PHP-FPM** + **WordPress** deployment and configuration
- **MariaDB** administration and initialization scripts
- **Caching** with Redis (WordPress object cache)
- **Process orchestration** with GNU Make
- Debugging container issues with logs, exec, and inspect

---

## 📚 Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Reference](https://docs.docker.com/compose/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [MariaDB Knowledge Base](https://mariadb.com/kb/)
- [PHP Manual](https://www.php.net/docs.php)
- [WordPress Developer Resources](https://developer.wordpress.org/)
- [Redis Documentation](https://redis.io/docs/)

See `DEV_DOC.md` for the full technical write-up and `USER_DOC.md` for the end-user guide.

---

## 🤖 AI Usage

AI was used as a **learning and documentation assistant** — for understanding Docker networking and Linux namespaces, explaining Docker internals, reviewing Dockerfiles and the Compose configuration, debugging configuration issues, and improving documentation.

All design decisions, configuration files, and source code were written, tested, and validated manually.

---

<div align="center">

**Crafted by [Hamza Rami](https://github.com/Hamza-rami)** — 42 School

If this project helped or interested you, a ⭐ on the repo goes a long way.

</div>
