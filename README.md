# FLAME-SMP

## 🚨 PufferPanel Port & Link (important)

- **Panel:** `http://localhost:8080` (or `http://<your-server-ip>:8080`)
- **SFTP:** `sftp://<your-server-ip>:5657`
- **Open these ports:** `8080/tcp`, `5657/tcp`, `25565/tcp` (Minecraft)

| Port | Protocol | Use |
|---|---|---|
| 8080 | TCP | PufferPanel Web UI |
| 5657 | TCP | PufferPanel SFTP |
| 25565 | TCP | Minecraft Java server (default/recommended) |

## PufferPanel setup for a Minecraft server

This repository includes a Docker Compose stack to run **PufferPanel + MariaDB** for Minecraft server management.

## 1) Prepare environment variables

```bash
cp .env.example .env
```

Edit `.env` and set strong passwords for:

- `DB_ROOT_PASSWORD`
- `DB_PASSWORD`

## 2) Start PufferPanel

```bash
docker compose up -d
```

Optional check:

```bash
docker compose ps
```

## 3) Create the first admin account

```bash
docker exec -it pufferpanel /pufferpanel/pufferpanel user add
```

Follow the prompt to create an admin user.

## 4) Add a Minecraft server in PufferPanel

1. Log in to the panel at `http://<your-server-ip>:8080`.
2. Go to **Servers** → **Create Server**.
3. Select a Minecraft template (Java/Bedrock as needed).
4. Set memory, disk, and the server port (for example `25565`).
5. Start the server and upload configs/plugins via SFTP if needed.

## Notes

- This setup mounts `/var/run/docker.sock` so PufferPanel can create containerized game servers.
- Registration is disabled by default (`PUFFER_PANEL_REGISTRATIONENABLED=false`). Create additional users as admin.
- Data persists in Docker volumes: `pufferpanel_data` and `pufferpanel_db`.
