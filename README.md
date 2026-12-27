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

1. Created an Ubuntu Server virtual machine.
2. Set up remote access from Windows using SSH.
3. Updated the system and took a `clean-install` snapshot.
4. Installed Docker and verified it with `hello-world`.
5. Deployed Uptime Kuma with Docker Compose and added an HTTP monitor.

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

## Troubleshooting

**SSH returned `Connection refused`.** The server was reachable, but nothing was accepting connections on port 22. Fixed by installing and enabling the SSH server:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

## Next steps

- Learn users, permissions and systemd.
- Add Prometheus and Grafana.
- Practice backup and restore.
- Automate the setup with Ansible.
