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
| Monitoring | Uptime Kuma, Prometheus, Node Exporter, Grafana |

## What I did

- **Server setup:** installed Ubuntu Server, enabled SSH access from Windows, updated the system and took a snapshot.
- **Users and permissions:** created a user, restricted a file with `chmod 600`, and built a shared group folder (`/srv/shared`, mode `2770`).
- **systemd:** wrote a `heartbeat` service, read its logs with `journalctl`, and confirmed that `Restart=always` brings it back after it is killed.
- **Uptime monitoring:** deployed Uptime Kuma with Docker Compose.
- **Backup and restore:** backed up Uptime Kuma's data and tested restoring it.
- **Automation:** wrote a backup script and scheduled it daily with a systemd timer.
- **Server metrics:** deployed Prometheus, Node Exporter and Grafana, and imported the Node Exporter Full dashboard (ID 1860).

## Case study: disk almost full

1. **Detected:** Grafana showed the root filesystem about 84% full.
2. **Investigated:** `df -h` showed a 14 GB root volume, and `sudo vgs` showed 14 GB unallocated in the LVM volume group.
3. **Fixed:** extended the volume and filesystem while the server was running:

   ```bash
   sudo lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv
   ```

4. **Verified:** Grafana showed about 28 GB total and 44% used.

## Automated backup

`/usr/local/bin/kuma-backup.sh`:

```bash
#!/bin/bash
cd /home/eng2026/kuma || exit 1
mkdir -p /home/eng2026/backups
docker compose stop
tar -czf /home/eng2026/backups/kuma-$(date +%F).tar.gz data
docker compose start
```

It runs from `kuma-backup.service`, triggered by `kuma-backup.timer` (`OnCalendar=daily`, `Persistent=true`).

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| SSH: `Connection refused` | SSH server was not accepting connections | Installed and enabled `openssh-server` |
| SSH and web page timed out | The server's IP address had changed | Checked the new address with `hostname -I` |
| Root disk 84% full | Half of the volume group was unallocated | Extended it with `lvextend -r` |

## Next steps

- Copy backups off the server.
- Set up alerts.
- Automate the setup with Ansible.
