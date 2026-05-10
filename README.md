# 🐬 MySQL Docker Setup

A production-ready MySQL setup using Docker Compose with Docker Secrets for secure credential management.

---

## 📁 Project Structure

```
.
├── docker-compose.yml       # Main compose file
├── init/                    # (Optional) SQL files auto-run on first start
│   └── schema.sql
└── README.md
```

---

## 🚀 Getting Started (After Pulling This Repo)

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed
- [Docker Compose](https://docs.docker.com/compose/install/) v2+
- Docker Swarm initialized (required for Docker Secrets)

---

### Step 1 — Initialize Docker Swarm

Docker Secrets require Swarm mode. If you haven't already:

```bash
docker swarm init
```

> If you're on a multi-node setup, run this on your manager node.

---

### Step 2 — Create Docker Secrets

Run these commands **once** on the server to register your secrets securely:

```bash
echo "your_strong_root_password" | docker secret create mysql_root_password -
echo "your_strong_app_password" | docker secret create mysql_password -
```

> ⚠️ Replace the placeholder values with real strong passwords. These are stored in Docker's encrypted secret store — not in any file on disk.

Verify secrets were created:

```bash
docker secret ls
```

---

### Step 3 — Start the Container

```bash
docker compose up -d
```

Check that the container is running and healthy:

```bash
docker compose ps
```

You should see `healthy` under the Status column after ~30 seconds.

---

### Step 4 — Verify the Connection

Connect to MySQL from inside the container:

```bash
docker exec -it mysql-container mysql -u appuser -p mydb
```

Or as root:

```bash
docker exec -it mysql-container mysql -u root -p
```

---

## ⚙️ Configuration

| Variable | Default | Description |
|---|---|---|
| `MYSQL_DATABASE` | `mydb` | Database name (set in compose) |
| `MYSQL_USER` | `appuser` | Non-root app user (set in compose) |
| `MYSQL_ROOT_PASSWORD` | via secret | Root password (Docker Secret) |
| `MYSQL_PASSWORD` | via secret | App user password (Docker Secret) |

To change `MYSQL_DATABASE` or `MYSQL_USER`, edit `docker-compose.yml` directly — these are not sensitive values.

---

## 🗄️ Seed / Schema Files (Optional)

Place any `.sql` files inside the `./init/` directory. They will be automatically executed **once** when the container is first created (i.e., when the volume is empty).

```
init/
└── schema.sql   ← runs automatically on first boot
```

> This does **not** re-run on subsequent restarts. To re-run, remove the volume (see below).

---

## 🔧 Common Commands

| Task | Command |
|---|---|
| Start | `docker compose up -d` |
| Stop | `docker compose down` |
| View logs | `docker compose logs -f db` |
| Restart | `docker compose restart db` |
| Check health | `docker compose ps` |
| Open MySQL shell | `docker exec -it mysql-container mysql -u root -p` |

---

## 🗑️ Resetting the Database

To wipe all data and start fresh (e.g., to re-run init scripts):

```bash
docker compose down -v
docker compose up -d
```

> ⚠️ `-v` removes the named volume. **This deletes all data permanently.**

---

## 🔐 Security Notes

- Secrets are stored in Docker's encrypted store, not in any file on disk
- Never commit passwords to Git — there is no `.env` file in this project by design
- The app user (`appuser`) has access only to `mydb` — root is not exposed to the app
- Secrets are mounted in memory at `/run/secrets/` inside the container and never appear in `docker inspect`

---

## 🩺 Troubleshooting

**Container stuck in "starting" state?**
```bash
docker compose logs db
```

**Health check failing?**
- Wait up to 30 seconds for MySQL to fully initialize on first run
- Check if secrets exist: `docker secret ls`

**Port 3306 already in use?**
- Stop any local MySQL instance: `sudo systemctl stop mysql`
- Or change the host port in `docker-compose.yml`: `"3307:3306"`

**Secret not found error?**
- Re-run Step 2 to create the missing secret
- Confirm with `docker secret ls`
