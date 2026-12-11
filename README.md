# vps-infrastructure

[![Lint](https://github.com/kamiltrela/vps-infrastructure/actions/workflows/lint.yml/badge.svg)](https://github.com/kamiltrela/vps-infrastructure/actions/workflows/lint.yml)

Live dashboard at **[grafana.kamiltrela.com](https://grafana.kamiltrela.com)**.

Everything that sets up and runs the Ubuntu 24.04 VPS behind **kamiltrela.com**: server hardening, Docker, a Caddy reverse proxy with automatic HTTPS, and the deploy pipeline every app repo uses.

## How it fits together

```
          Internet
              │  80 / 443
        ┌─────▼─────┐
        │   Caddy   │  automatic Let's Encrypt certs, one block per subdomain
        └─────┬─────┘
              │  Docker network "web"
   ┌──────────┼───────────┬──────────────┐
portfolio   status     helpdesk       logs     grafana   (one compose project per app,
                                                         in /opt/apps/<repo-name>)
```

- **Ansible** (`ansible/`) provisions the server: admin user, SSH keys only, no root login, UFW firewall (22/80/443), fail2ban, unattended security upgrades, 2 GB swap, Docker Engine with log rotation, a `deploy` user, and Caddy.
- **Caddy** (`caddy/sites/*.caddy`) has one file per site. Adding an app means adding a file and re-running Ansible.
- **Monitoring** (`monitoring/`) runs Prometheus, node-exporter, cAdvisor and Grafana. Ansible installs it to `/opt/monitoring`. The dashboard is public and read-only at https://grafana.kamiltrela.com.
- **Deploys** (`templates/deploy.yml`) run in each app repo's GitHub Actions: build an image, push it to GHCR, SSH in as `deploy`, `docker compose pull && up -d`, then smoke-test the health URL.

## First-time setup

On your laptop:

```bash
pip install ansible-core
cd ansible
ansible-galaxy collection install -r requirements.yml

# Inventory: points at the VPS
cp inventory.example.ini inventory.ini

# Deploy key: GitHub Actions uses this to reach the server
ssh-keygen -t ed25519 -f files/deploy_key -C "github-actions-deploy" -N ""
```

Check `group_vars/vps.yml` (admin username, path to your own public key, timezone), then:

```bash
ansible-playbook site.yml
```

The first run connects as `root`. It turns root login off at the end, so change `ansible_user` in `inventory.ini` to your admin user for later runs. **Before the first run, make sure your public key works for root**, or you'll lock yourself out.

Then point DNS at the VPS: `A` records for `kamiltrela.com`, `www`, and each app subdomain (or a wildcard `*.kamiltrela.com`). Caddy gets certificates on its own once DNS resolves.

> **Using Cloudflare?** Set these records to "DNS only" (grey cloud), or set SSL/TLS mode to **Full (strict)**. With the proxy on and SSL set to "Flexible", Cloudflare talks to the server over HTTP, Caddy redirects it to HTTPS, and browsers get a redirect loop.

## Adding an app

1. In the app repo, add a `Dockerfile`, a `compose.yml` based on `templates/compose.example.yml`, and `.github/workflows/deploy.yml` from `templates/deploy.yml`.
2. Add repo secrets `VPS_HOST`, `VPS_SSH_KEY` (contents of `ansible/files/deploy_key`), and `VPS_KNOWN_HOSTS` (`ssh-keyscan kamiltrela.com`). Add the variable `DEPLOY_ENABLED=true` and, optionally, `HEALTHCHECK_URL`.
3. Here, copy `caddy/sites/_example-app.caddy.disabled` to `<app>.caddy`, set the subdomain and container, and run `ansible-playbook site.yml`.
4. Push to `main` in the app repo.

## Monitoring

```
node-exporter (host) ──┐
cAdvisor (containers) ─┼──► Prometheus (15s scrape, 15 days) ──► Grafana ──► grafana.kamiltrela.com
Caddy :2020/metrics ───┘
```

- **Host**: CPU, memory, swap, disk, network and load from node-exporter. It runs in the host network namespace so it sees the real network interface. UFW only lets the `monitoring` Docker subnet reach port 9100.
- **Containers**: CPU, memory and network per container from cAdvisor.
- **Websites**: requests, status codes, p95 response time and bandwidth per site from Caddy's built-in metrics (`metrics { per_host }`). Caddy serves them on port 2020 inside the `web` network, and that port isn't published.
- **Grafana**: anonymous visitors get the Viewer role. The dashboard (`monitoring/grafana/dashboards/server.json`) and the data source are provisioned from files, so the server holds no hand-made config. The admin password is generated on your machine on the first run and saved to `ansible/files/grafana_admin_password` (git-ignored).
- **CI** starts the whole stack with a test Caddy, sends traffic through it, and checks that every target is up and that the dashboard's queries return data.

## Memory budget (4 GB RAM)

| Service | Limit |
|---|---|
| Caddy | ~50 MB |
| Portfolio (Next.js) | 256 MB |
| Uptime monitor + Postgres | 512 MB + 256 MB |
| Helpdesk (.NET + SQLite) | 384 MB |
| Log explorer | 512 MB |
| Prometheus + Grafana | 256 MB + 192 MB |
| node-exporter + cAdvisor | 48 MB + 160 MB |

That leaves about 1.5 GB for the OS and spikes, with 2 GB swap as a buffer. Images are built in GitHub Actions, never on the server.

## Part of kamiltrela.com

Every project runs on one self-managed VPS. The others:

- **Portfolio**: [kamiltrela.com](https://kamiltrela.com) · [source](https://github.com/kamiltrela/portfolio)
- **Uptime monitor**: [status.kamiltrela.com](https://status.kamiltrela.com) · [source](https://github.com/kamiltrela/uptime-monitor)
- **Helpdesk**: [helpdesk.kamiltrela.com](https://helpdesk.kamiltrela.com) · [source](https://github.com/kamiltrela/helpdesk)
- **Log explorer**: [logs.kamiltrela.com](https://logs.kamiltrela.com) · [source](https://github.com/kamiltrela/log-explorer)
