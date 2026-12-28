# Homelab

My first homelab, built on a laptop to practice systems engineering skills.

## Environment

| Component | Details |
|---|---|
| Host | HP Pavilion x360, Intel i7-1165G7, 16 GB RAM, Windows 11 Home |
| Hypervisor | VirtualBox 7.2 |
| Guest OS | Ubuntu Server 26.04.1 LTS (2 vCPUs, 4 GB RAM, 30 GB disk) |
| Network | Bridged adapter |
| Containers | Docker and Docker Compose |
| Monitoring | Uptime Kuma |

## What I did

- **Server setup:** installed Ubuntu Server, enabled SSH access from Windows, updated the system and took a snapshot.
- **Containers and monitoring:** installed Docker and deployed Uptime Kuma with Docker Compose.
- **Users and permissions:** created a user, restricted a file with `chmod 600`, and built a shared group folder (`/srv/shared`, mode `2770`).
- **systemd:** wrote a `heartbeat` service, read its logs with `journalctl`, and confirmed that `Restart=always` brings it back after it is killed.
- **Backup and restore:** backed up Uptime Kuma's data, started it with an empty data folder, then restored the monitor and its history.

## Run Uptime Kuma

`compose.yaml`:

```yaml
services:
  kuma:
    image: louislam/uptime-kuma:2
    ports:
      - "3001:3001"
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

```bash
docker compose up -d
```

Then open `http://<server-ip>:3001`.

## Backup and restore

Run inside the folder that holds `compose.yaml`.

```bash
# Backup
docker compose stop
sudo tar -czf ~/kuma-backup.tar.gz data
docker compose start

# Restore
docker compose stop
sudo mv data data.old
sudo tar -xzf ~/kuma-backup.tar.gz
docker compose up -d
```

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| SSH: `Connection refused` | SSH server was not accepting connections | Installed and enabled `openssh-server` |
| SSH and web page timed out | The server's IP address had changed | Checked the new address with `hostname -I` |

## Next steps

- Add Prometheus and Grafana.
- Schedule automatic backups.
- Automate the setup with Ansible.
