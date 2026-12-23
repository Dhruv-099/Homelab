# Reproducible Homelab Guide

This document shows how to reproduce the homelab stack from this repository on a compatible Linux host.

> This is the implementation guide. The main `README.md` is a proof-of-work overview of the homelab architecture and services.

---

## Prerequisites

- A Linux host with Docker and Docker Compose v2 installed (see [Host setup](#host-setup) for the non-Docker pieces).
- Git access to this repository.
- A local `.env` file created from `.env.example`.
- Optional but recommended: Portainer for visual management.

### Software
- Docker Engine
- Docker Compose v2 or Docker Compose plugin
- Git
- Optional: `docker compose` command or Portainer

---

## Clone the repository

```bash
git clone https://example.com/your/homelab.git
cd homelab
```

Replace the clone URL with your repository location.

---

## Configure environment variables

Copy the example env file and set local values.

```bash
cp .env.example .env
```

Edit `.env` and provide values for:

- service passwords
- admin tokens
- trusted domains
- data directory paths
- media directories

> Do not commit `.env` to version control. It is ignored by `.gitignore`.

### Link `.env` into each stack

Docker Compose only reads `.env` from the folder it runs in, so a single root `.env` is not picked up by `cd nextcloud && docker compose up -d`. Symlink it into every stack folder:

```bash
./scripts/link-env.sh
```

Re-run it after adding a new service folder. The symlinks are gitignored.

---

## Create the shared network

Every stack joins an external `homelab` Docker network. Create it once before starting anything:

```bash
docker network create homelab
```

---

## Launching services

Each service folder contains a `docker-compose.yml` file. Use one of these approaches.

### Option A: Bring up a specific stack

```bash
cd nextcloud
docker compose up -d
```

Use the same pattern for other services:
- `cd forgejo && docker compose up -d`
- `cd proxymanager && docker compose up -d`
- `cd scrutiny && docker compose up -d`

### Option B: Launch multiple stacks together

```bash
for d in nextcloud forgejo; do (cd "$d" && docker compose up -d); done
```

Run each stack from its own folder. Avoid merging several files with `docker compose -f a.yml -f b.yml`: that creates one combined project and resolves every relative path (`./data`, `./config`) against the first file's folder.

### Check service health

```bash
docker compose ps
docker compose logs -f <service>
```

---

## Recommended deployment order

1. `proxymanager` — Nginx Proxy Manager for routing
2. `portainer` — container management UI (see the first-run note below)
3. `vaultwarden` — passwords and secrets management
4. `nextcloud` — storage and collaboration
5. `forgejo` — Git hosting
6. `immich-setup` — photo management
7. `arr` — *arr suite, qBittorrent, Jellyseerr, FlareSolverr (creates `arr_network`)
8. `warp` — Cloudflare WARP proxy; must come after `arr` because it joins `arr_network`
9. `jellyfin`, `navidrome`, `kavita`, `openbooks` — media services
10. `beszel` — system and container metrics
11. `homelab-notifier` — Telegram alerts (runs two containers, `notifier` and `inbox`, sharing `data/alerts.db`); build with `docker compose up -d --build`
12. `watchtower` — after the notifier, since it posts update reports to the `inbox` (`WATCHTOWER_NOTIFICATION_URL`)
13. `scrutiny` — drive monitoring; for alerts add `config/scrutiny.yaml` with a `notify.urls` entry `generic://homelab-inbox:8000/scrutiny?template=json&disabletls=yes&contenttype=application/json`. SMART needs the real disks, so run the `scrutiny-collector-metrics` binary on the Proxmox host (cron every 6h) and point it at this hub
14. `vikunja`, `trillium`, `filebrowser` — tasks, notes, file management
    - `bookstack` is optional and not deployed in the live homelab (Trilium covers notes/docs). Deploy it the same way if you want a wiki.
15. `Kiwix`, `BentoPDF`, `OmniTools` — optional standalone utilities
16. `spiderfoot` — OSINT recon tool, LAN-only on **:5002**, built from source (see [Intranet services → SpiderFoot](#spiderfoot-5002))
17. `homarr` — dashboard on port **7575**; see [Intranet services → Homarr](#homarr-dashboard-7575) for the DB-mount trap, the PVE root-CA step and the service-side tweaks (arr `AllowedHosts`, Nextcloud `trusted_domains`) it depends on
18. `portfolio` — personal site on the apex `bobalhouse.co.in` + `www`, built from the separate website repo (see [Portfolio](#portfolio-apex--www)); seed its DB before the first start
19. Netbird — mesh VPN, deployed separately (not tracked in this repo; see NetBird docs)
20. `artex` — self-hosted pentest console, LAN-only on **:8787** (recording proxy :8788 loopback); pulls pinned GHCR `ghcr.io/baarai/artex*:0.7.1` images (`docker compose --profile build-only pull` also fetches the per-task worker + egress-proxy images), runner mounts the Docker socket; first visit to `/setup` needs the one-time token from `docker compose logs artex | grep "Setup token"`
21. `karakeep` — self-hosted bookmark-everything / read-later app, LAN-only on **:8097** (host 8097 → container 3000); pinned Karakeep `0.36.0` + Chrome `159.0.8154.112-r1` + Meilisearch `v1.55.0`; first user becomes admin, then **Settings → API Keys** for the browser extension
22. `actualbudget` — self-hosted personal finance / envelope budgeting, LAN-only on **:8095** (host 8095 → container 5006); pinned `actualbudget/actual-server:26.12.0`; set the server password and create a budget on first visit
23. `trackmyrupee` — India-first self-hosted personal finance dashboard, LAN-only on **:8098** (host 8098 → container 8000); pinned `omkarpathak27/trackmyrupee:sha-f022225`; shallow clone goes in `trackmyrupee/src/` (gitignored), `DEBUG=True` for the LAN HTTP trial, demo data via `setup_demo_user`

### Portainer first run

- The UI is HTTPS-only: open `https://<host>:9443` and accept the self-signed certificate.
- Create the admin user within about 5 minutes of the first start. Otherwise Portainer locks setup for security and shows a timeout page; fix it with `docker restart portainer` and try again.

---

## Host setup

Everything below lives on the host, outside Docker, so the compose files alone do not recreate it. Reference copies are in [`host/`](host/). Written for Ubuntu Server 26.04 LTS (upgraded in place from 24.04) with a normal user at uid/gid 1000.

### Packages

- Docker Engine from Docker's apt repo (`docker-ce`, `docker-compose-plugin`), plus `ntfs-3g`, `ufw`, `cloudflared`, `netbird` and `nodejs` (used by the check script).
- Third-party repos are deb822 files in [`host/apt/`](host/apt/). Copy them to `/etc/apt/sources.list.d/` and install each signing key at the `Signed-By` path inside the file.
- `do-release-upgrade` renames third-party `.list` files to `*.list.disabled` and does not migrate them. After a release upgrade, re-add the `.sources` files and run `apt update`, or these packages silently stop updating.

### Data drives

[`host/fstab.example`](host/fstab.example) mounts the ext4 data drive at `/mnt/storage-931gb` and the NTFS media drive at `/mnt/sdb1` (ntfs-3g, `uid=1000`, so only uid 1000 can write). Both use `nofail`, so a missing drive does not block boot; the compose files refuse to start containers when a data drive is not mounted.

### Firewall

Two layers, because Docker-published ports bypass ufw's `INPUT` rules:

1. **ufw** (default deny incoming) allows only SSH (22), DNS (53/55) and the AdGuard Home web UI (82) from the LAN (`192.168.1.0/24`), the VPN (`100.95.0.0/16`) and Docker networks (`172.16.0.0/12`). Docker-published ports (NPM admin :81, etc.) are governed by the `homelab-lockdown` `DOCKER-USER` chain below, not ufw.
2. **`homelab-lockdown.service`** ([`host/systemd/`](host/systemd/homelab-lockdown.service)) rewrites `DOCKER-USER` at every boot so published container ports accept only the LAN, the VPN and Docker bridges, and drop everything arriving on the physical NIC (`ens18`; change it if your interface differs).

```bash
sudo cp host/systemd/homelab-lockdown.service /etc/systemd/system/
sudo systemctl enable --now homelab-lockdown
sudo iptables -S DOCKER-USER   # verify: ends with "-i ens18 -j DROP"
```

Re-check `DOCKER-USER` after any Docker or kernel upgrade.

### Cloudflare Tunnel service

`cloudflared` runs as a systemd service with the tunnel credentials in `/etc/cloudflared/`. A drop-in ([`host/systemd/cloudflared-override.conf`](host/systemd/cloudflared-override.conf), installed as `/etc/systemd/system/cloudflared.service.d/override.conf`) raises the start timeout and starts it after Docker, so NPM is up before the first request arrives. Without the ordering, requests right after boot fail with "connection reset" on port 80.

### NetBird and AdGuard Home

NetBird (mesh VPN, `100.95.0.0/16`) and AdGuard Home (`/opt/AdGuardHome`, its own systemd unit) are installed on the host. AdGuard listens on the NetBird address and the LAN.

### Daily check

[`host/homelab-check.sh`](host/homelab-check.sh) runs from cron without sudo and logs to `~/bin/homelab-check.log`. It checks pending updates, ufw, `homelab-lockdown`, container and tunnel health, and that both data drives are mounted.

```bash
mkdir -p ~/bin && cp host/homelab-check.sh ~/bin/ && chmod +x ~/bin/homelab-check.sh
(crontab -l 2>/dev/null; echo '15 8 * * * /home/dhruv/bin/homelab-check.sh >/dev/null 2>&1') | crontab -
```

---

## Intranet services

This repository is built with internal services in mind. Use Nginx Proxy Manager and AdGuard Home to make the stack accessible on your LAN.

### Nginx Proxy Manager (NPM)

1. Deploy the `proxymanager` stack.
2. Open NPM at `http://<host>:81`.
3. Add a Proxy Host:
   - Domain Names: `service.local.example`
   - Scheme: `http`
   - Forward Hostname: `container_name` or host IP
   - Forward Port: service port (for example `80` or `3000`)
   - Enable Websockets if needed.
4. Optionally use SSL with a self-signed certificate for LAN-only traffic.

### AdGuard Home DNS rewrites

Add DNS rewrites so internal hostnames resolve to local IPs.

Example mappings:

- `nextcloud.local.example` → `192.168.1.10`
- `forgejo.local.example` → `192.168.1.11`
- `vaultwarden.local.example` → `192.168.1.12`

Make sure your LAN clients use AdGuard Home as their DNS resolver.

### Homarr dashboard (7575)

`homarr/docker-compose.yml` runs the dashboard with the Docker socket mounted read-only. Details that are easy to get wrong:

- **DB mount trap**: this build keeps its SQLite DB at `/appdata/db/db.sqlite` (`DB_URL`), so the stack bind-mounts `./data/appdata/db` there (plus `./data/appdata/redis` and `./data/appdata/trusted-certificates`). Do **not** mount anything at `/app/db` — the image bundles its DB migrations there, and any mount hides or stale-copies them (startup aborts with `Cannot find module '/app/db/migrations/sqlite/migrate.cjs'`, or board creation fails with `NOT NULL board.primary_color`).
- First-run wizard (`/init`) creates the admin account. For remote wiring, generate an admin API key in the UI and put it in the root `.env` as `HOMARR_API_KEY`; the same file carries `immich_api_key`, `Jellyfin_api_key` and the per-service credentials for qBittorrent, Navidrome, Nextcloud (app password), Trilium (ETAPI token), AdGuard and Proxmox.
- **Proxmox TLS**: the PVE integration needs the PVE root CA in `homarr/data/appdata/trusted-certificates/` (bind-mounted into the container), then `docker restart homarr`. Fetch it with any API token:
  ```bash
  curl -sk -H "Authorization: PVEAPIToken=root@pam!<tokenId>=<secret>" \
    https://<pve-ip>:8006/api2/json/nodes/<node>/certificates/info |
    jq -r '.data[] | select(.filename=="pve-root-ca.pem") | .pem' \
    > homarr/data/appdata/trusted-certificates/pve-root-ca.pem
  ```
  When adding the integration, the username secret is just `root` — the app appends `@<realm>` itself.
- **Service-side tweaks for container-name access**: the *arr apps each need their own Docker name in `AllowedHosts` inside `~/arr/config/<app>/config.xml` (Sonarr's list literally allowed `radarr` instead of `sonarr`; Prowlarr's was empty), and Nextcloud needs the name in `trusted_domains` (`docker exec -u www-data nextcloud php occ config:system:set trusted_domains 2 --value=nextcloud`). Integration URLs use `http://sonarr:8989` style hostnames; Jellyseerr's API key is at `main.apiKey` in its `settings.json` (the top-level `apiKey` is `null`).
- **Tile status pings** run from the Homarr container: local tiles ping container-name URLs (`http://beszel:8090`), because host-IP pings are blocked by the `DOCKER-USER` lockdown hairpin path for several published ports; the Cloudflare-exposed services ping their public `*.bobalhouse.co.in` URLs so their dot reflects the tunnel path. Any HTTP response counts as up.

### SpiderFoot (5002)

`spiderfoot/docker-compose.yml` — OSINT automation/recon (web UI). **LAN-only by decision, like Homarr**: the `homelab-lockdown` DOCKER-USER rules already restrict the published port to the LAN + VPN, and it must never be added to NPM or the tunnel (the open source UI has no authentication, and scan results / API keys are sensitive).

- **Built from source, not pulled**: there is no maintained official Docker Hub image (`spiderfoot/spiderfoot` is gone). `src/` is a shallow clone of `https://github.com/smicallef/spiderfoot` pinned to `0f815a203afebf05c98b605dba5cf0475a0ee5fd` (master tip, 2023-11-05) — newer than the Apr-2022 v4.0 release, whose scrapers are stale. `src/` is gitignored.
- **First deploy**:
  ```bash
  cd spiderfoot
  git clone --depth 1 https://github.com/smicallef/spiderfoot.git src
  git -C src checkout 0f815a203afebf05c98b605dba5cf0475a0ee5fd
  docker compose up -d --build
  ```
- **Ports**: host **5002** → container 5001 (SpiderFoot's default 5001 is taken by kavita).
- **Data**: named volume `spiderfoot_spiderfoot-data` (`/var/lib/docker/volumes/`) holds the SQLite DB with scans, settings and API keys. Matches upstream's compose convention; no bind mount (the image's non-root user avoids permission issues only with a volume).
- **Updates are manual** (Watchtower cannot update locally built images): `cd src && git fetch --depth 1 origin master && git checkout <new-sha>`, then `docker compose up -d --build`; record the SHA in the compose comments.
- **Optional auth**: the UI warns that authentication is disabled. To enable HTTP basic auth, put `username:password` lines in the volume's `passwd` file (`/var/lib/docker/volumes/spiderfoot_spiderfoot-data/_data/passwd`) and restart the container.
- **Health**: `curl -s -o /dev/null -w '%{http_code}' http://localhost:5002/` → `200`.

### Karakeep (8097)

`karakeep/docker-compose.yml` — self-hosted bookmark-everything / read-later app (upstream `karakeep-app/karakeep`, AGPL-3.0; pinned web `0.36.0`, chrome `159.0.8154.112-r1`, `getmeili/meilisearch:v1.55.0`). Three containers on the `homelab` network; host **:8097** → container **:3000**. **LAN-only by decision:** saved pages, notes and reading lists are personal data, so never add it to NPM or the Cloudflare Tunnel.

- **Containers:** `karakeep` (web + workers), `karakeep-meilisearch` (search index), `karakeep-chrome` (headless Chrome crawler/screenshots, ephemeral). Homarr app **Karakeep** opens `http://192.168.1.4:8097` and pings `http://karakeep:3000`; its section tile is in **Productivity & Tools** and the wall icon is in **Overview**.
- **First deploy:**
  ```bash
  ./scripts/link-env.sh
  mkdir -p karakeep/data/karakeep karakeep/data/meilisearch
  cd karakeep && docker compose up -d
  ```
- **First run:** open `http://192.168.1.4:8097` → **Create account**; the first user becomes admin. Email/password and the extension's API key live in the root `.env` (`KARAKEEP_ADMIN_EMAIL`, `KARAKEEP_ADMIN_PASSWORD`, `KARAKEEP_API_KEY`, `KARAKEEP_API_KEY_ID`). Create more keys under **Settings → API Keys**.
- **Data and backup:** `./data/karakeep/` holds SQLite (`db.sqlite`) and crawled assets; `./data/meilisearch/` holds the search index. Both are gitignored by `**/data/`; back up `./data`.
- **Updates:** all images are pinned and Watchtower is disabled (`com.centurylinklabs.watchtower.enable=false`; Karakeep runs DB migrations on startup). Back up `./data`, bump `KARAKEEP_VERSION` / `KARAKEEP_CHROME_VERSION` in the root `.env` (and the Meilisearch tag in `karakeep/docker-compose.yml`), then `cd karakeep && docker compose pull && docker compose up -d`.
- **Env:** `KARAKEEP_VERSION`, `KARAKEEP_CHROME_VERSION`, `KARAKEEP_PORT` (default `8097`), `KARAKEEP_DATA_DIR` (default `./data`), `KARAKEEP_URL` (default `http://192.168.1.4:8097`), `KARAKEEP_NEXTAUTH_SECRET`, `KARAKEEP_MEILI_MASTER_KEY`, optional `KARAKEEP_OPENAI_API_KEY` for AI tagging/summaries (off when unset).
- **Health:** `curl -sS http://127.0.0.1:8097/api/health` → `{"status":"ok","message":"Web app is working"}`; the web image's own healthcheck uses `wget --spider` on the same path. A test bookmark to `https://example.com` crawled successfully with the browser screenshot captured.

### Actual Budget (8095)

`actualbudget/docker-compose.yml` — self-hosted personal finance and envelope budgeting (upstream `actualbudget/actual`, MIT; pinned `actualbudget/actual-server:26.12.0`). One container on the `homelab` network; host **:8095** (loopback-only) → container **:5006**. **LAN-only by decision:** budget files and the server password hash are sensitive — never add it to the Cloudflare Tunnel. Deployed 2026-12-23 alongside TrackMyRupee for evaluation.

- **HTTPS is mandatory for the browser:** Actual needs `SharedArrayBuffer`, which requires a secure context; plain `http://192.168.1.4:8095` fails with "Actual requires access to SharedArrayBuffer". LAN access is via NPM proxy host #18 `actual.bobalhouse.co.in` → `http://actualbudget:5006` (certificate id 2, wildcard `*.bobalhouse.co.in`). DNS: Cloudflare DNS-only `A actual` → `192.168.1.4` (private IP, unreachable from the internet) plus AdGuard rewrite `actual.bobalhouse.co.in` → `192.168.1.4`. The server sends the COOP/COEP headers itself and NPM passes them through.

- **First deploy:**
  ```bash
  ./scripts/link-env.sh
  mkdir -p actualbudget/data
  cd actualbudget && docker compose up -d
  ```
- **First visit:** open `https://actual.bobalhouse.co.in` (NOT `http://192.168.1.4:8095`) → set a server password, then create a budget. No budget is pre-created.
- **Data and backup:** `./data` (gitignored by `**/data/`) is mounted at `/data` and holds `server-files/` (hashed server password, budget list, session token) and `user-files/` (budget blobs). Back up `./data`.
- **Updates:** the image tag is pinned and Watchtower is disabled (`com.centurylinklabs.watchtower.enable=false`). Back up `./data`, bump the tag in `actualbudget/docker-compose.yml`, then run `docker compose pull && docker compose up -d`.
- **Env:** `ACTUAL_PORT` (default `8095`, loopback-bound) and `ACTUAL_DATA_DIR` (default `./data`) in the root `.env`.
- **Health / Homarr:** `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:8095/` → `200`; the compose healthcheck runs `node src/scripts/health-check.js`. LAN check: `curl -I https://actual.bobalhouse.co.in/` → `200` with `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`. Homarr app **Actual Budget** opens `https://actual.bobalhouse.co.in` and pings `http://actualbudget:5006`; its section tile is in **Productivity & Tools** and the wall icon is in **Overview**.

### TrackMyRupee (8098)

`trackmyrupee/docker-compose.yml` — India-first self-hosted personal finance dashboard (upstream `OmkarPathak/TrackMyRupee`, AGPL-3.0; Django 5.2 + SQLite + HTMX; image `omkarpathak27/trackmyrupee:sha-f022225`). One container on the `homelab` network; host **:8098** → container **:8000**; runs as uid/gid 1000. **LAN-only by decision:** ledgers and net worth data live in the app DB — never add it to NPM or the Cloudflare Tunnel. Deployed 2026-12-23 alongside Actual Budget for evaluation.

- **Source clone:** upstream's compose bind-mounts the repo checkout at `/app`, so `./src` is a shallow clone of upstream (gitignored via `trackmyrupee/src/`). It holds the mounted source plus runtime `db.sqlite3`, `staticfiles/` and `media/`. HEAD must match the image's `sha-<short>` tag (`f0222257bcbff1b414f7bc106f29a5d2dc1e174d`).
- **First deploy:**
  ```bash
  ./scripts/link-env.sh
  git clone --depth 1 https://github.com/OmkarPathak/TrackMyRupee.git trackmyrupee/src
  cd trackmyrupee && docker compose up -d
  docker compose exec web python manage.py setup_demo_user   # optional read-only demo dataset
  ```
- **Evaluation config (important):** compose sets `DEBUG=True` + `LOG_LEVEL=WARNING` intentionally. With `DEBUG=False` upstream forces `SECURE_SSL_REDIRECT=True`, secure cookies and mandatory email verification (SMTP/Brevo not configured), which breaks plain-HTTP LAN access and signup. Flip to `DEBUG=False` behind HTTPS + email before any exposure.
- **First visit:** open `http://192.168.1.4:8098` → demo via `/demo/` (read-only sample data) or **Create Account**.
- **Data and backup:** `./src/db.sqlite3` (SQLite) and `./src/media/` — back up both. Upstream's Redis service was omitted; the app falls back to an in-memory cache.
- **Updates:** pinned + Watchtower disabled (`com.centurylinklabs.watchtower.enable=false`; migrations run at startup via `entrypoint.sh`). Back up `./src/db.sqlite3`, `git -C src pull`, pin the matching `sha-<short>` tag in the compose, then `docker compose pull && docker compose up -d`.
- **Env:** `TRACKMYRUPEE_PORT` (default `8098`) and `TRACKMYRUPEE_SECRET_KEY` (`openssl rand -hex 50`) in the root `.env`; compose passes `SECRET_KEY`, `DEBUG=True`, `USE_SQLITE=True`, `ALLOWED_HOSTS` (192.168.1.4,localhost,127.0.0.1,trackmyrupee), `CSRF_TRUSTED_ORIGINS` and `SITE_URL` (`http://192.168.1.4:8098`).
- **Health / Homarr:** `curl -sS http://127.0.0.1:8098/health/` → `{"status": "healthy", ...}`. Homarr app **TrackMyRupee** opens `http://192.168.1.4:8098` and pings `http://trackmyrupee:8000/health/`; its section tile is in **Productivity & Tools** and the wall icon is in **Overview**.

---

## Cloudflare / public access

Public traffic flows **Cloudflare → Cloudflare Tunnel → Nginx Proxy Manager (port 80) → container**. Cloudflare terminates TLS at its edge, so the NPM proxy hosts use plain HTTP and need no certificates.

### Step 1: Add a Proxy Host in Nginx Proxy Manager

1. Open NPM and go to **Proxy Hosts** → **Add Proxy Host**.
2. Configure:
   - Domain Names: `<subdomain.your-domain.com>`
   - Scheme: `http`
   - Forward Hostname: the **container name** (NPM shares the `homelab` network), e.g. `jellyfin`
   - Forward Port: the **container's internal port**, not the host port (e.g. Kavita is `5000`, not `5001`)
   - Websockets: `ON`, Block Common Exploits: `ON`
3. Leave the SSL tab empty and save.

**Do not enable Force SSL here.** cloudflared reaches NPM over plain HTTP, and the default `trust_forwarded_proto=0` makes NPM treat even HTTPS visitors as HTTP — Force SSL then redirects every request to itself in a loop. Enforce HTTPS at the edge instead: **SSL/TLS → Edge Certificates → Always Use HTTPS = On**.

### Step 2: Publish the hostname on the tunnel

**Dashboard-managed tunnel** (the tunnel's config lives in Cloudflare; this is what the live homelab uses):

1. Open Cloudflare **Zero Trust** → **Networks** → **Tunnels** → your tunnel → **Routes** → **Add a route** → **Published application** (older UI: **Public Hostname** → **Add a public hostname**).
2. Set the subdomain and domain (leave the subdomain **blank** for the apex), Type `HTTP`, URL `http://localhost:80`.
3. Save. Cloudflare creates the DNS record automatically — a proxied CNAME to `<tunnel-id>.cfargotunnel.com`, flattened at the apex. If a stale proxied `A`/`AAAA` record exists at the same name, delete it first or the route will not get its record.

In this mode `/etc/cloudflared/config.yml` ingress rules are **ignored**; only the dashboard list counts, and any other hostname gets a Cloudflare 404. `cloudflared tunnel route dns` creates the DNS record but not the published-application entry, so it is not enough on its own. The apex and `www` need **two separate routes**.

**Locally-managed tunnel** (alternative): add the hostname to `/etc/cloudflared/config.yml` before the catch-all, route DNS, and restart:

```yaml
ingress:
  - hostname: <subdomain.your-domain.com>
    service: http://localhost:80
  - service: http_status:404
```

```bash
cloudflared tunnel route dns <tunnel-name> <subdomain.your-domain.com>
sudo systemctl restart cloudflared
```

### What to expose

Expose user-facing apps only. Keep admin tools (Portainer, the *arr apps, qBittorrent, Filebrowser, Scrutiny, Beszel, the NPM admin UI) LAN-only and reach them remotely through the VPN (Netbird).

### Portfolio (apex + www)

The personal site is the only service on the **apex** domain: `https://bobalhouse.co.in` and `https://www.bobalhouse.co.in`.

- **Source:** the app lives in its own repo at `/home/dhruv/website/dhruv-bobal-portfolio` (not in this repo). `portfolio/docker-compose.yml` builds `portfolio:local` from `${PORTFOLIO_SRC}` (default `../../website/dhruv-bobal-portfolio`), so there is one source of truth and no duplicate checkout.
- **Env:** `PORTFOLIO_SECRET_KEY`, `PORTFOLIO_GOOGLE_CLIENT_ID`, `PORTFOLIO_GOOGLE_CLIENT_SECRET`, `PORTFOLIO_AUTHORIZED_EMAIL`, `PORTFOLIO_MEDIUM_USERNAME`, optional `PORTFOLIO_SRC` in the root `.env`. The compose file maps them to the app's unprefixed names and sets `HTTPS_ONLY=1`, `DATABASE_URL=sqlite:////data/portfolio.db`.
- **First deploy:**

  ```bash
  ./scripts/link-env.sh
  mkdir -p portfolio/data
  cp /home/dhruv/website/dhruv-bobal-portfolio/portfolio.db portfolio/data/
  cd portfolio && docker compose up -d --build
  ```

  The bind mount `./data:/data` keeps content edited through `/admin`; it is gitignored by `**/data/` and must be backed up separately.
- **NPM:** proxy host for `bobalhouse.co.in` + `www.bobalhouse.co.in` → `http://portfolio:8000`. No host port is published. Force SSL stays off (see the loop warning above).
- **Tunnel:** two dashboard **Published application** routes (apex and `www`), each `HTTP http://localhost:80`. The apex route creates the flattened CNAME and replaces any old proxied `A` record; MX/TXT/DKIM records are untouched.
- **OAuth:** Google client in project `941416528251`; authorized redirect URIs are `https://bobalhouse.co.in/auth/google` and `https://www.bobalhouse.co.in/auth/google`. The app builds the URI from the request, so HTTPS enforcement at Cloudflare is required.
- **Updates:** pull the website repo, then `cd portfolio && docker compose up -d --build`. Env-only changes need `docker compose up -d --force-recreate`; the DB volume is untouched.
- **HTTPS:** Cloudflare **Always Use HTTPS = On** (zone-wide). Confirmed the app receives `X-Forwarded-Proto: https` and redirects to `https://…/auth/google`.

---

## Security and secrets

- Use `.env` for secrets and do not commit it.
- See `SECURITY.md` for guidance on what belongs in repo files and what should stay private.
- Prefer environment variables or Docker secrets for production.

---

## Notes

- Paths such as `${MEDIA_DIR}`, `${NEXTCLOUD_DATA_DIR}` and `${KAVITA_BOOKS_DIR}` are configurable in `.env`.
- The repo is structured so each service can be deployed independently.
- If you want a smaller subset, deploy only the folders you need.
- **Root-owned folders:** Docker creates missing bind-mount folders as `root`. Images that run as a non-root user (e.g. Jellyseerr, Vikunja) then crash with `EACCES`/`permission denied`. Fix it once with
  `docker run --rm -v <host-folder>:/c alpine chown 1000:1000 /c` (use your `PUID:PGID`) and restart the container.
- **Beszel agent:** add the host in Beszel (**Add System**, port `45876`), copy the public key and token into `BESZEL_AGENT_KEY` / `BESZEL_AGENT_TOKEN`, then `cd beszel && docker compose up -d`. Extra data drives are configured with the `*_DRIVE_*` variables.
- **Beszel dial-out mode** (hub 0.21.2, verified 2026-11-24): with `KEY` + `TOKEN` + `HUB_URL` set, agents connect **to the hub** at `/api/beszel/agent-connect` and stream over that WebSocket — the hub never dials the agent. The agent's `:45876` SSH listener exists **only while it is disconnected**, so a "closed" probe on 45876 is normal and no inbound firewall rule is needed. The sole network requirement is agent → `http://192.168.1.4:8232`; a bare `curl` of that endpoint returning `400` means the path is healthy. An agent started before its **Add System** entry/token is saved logs one `401`, then retries every ~10 s. The hub persists stats to the system records about once a minute — judge health by ticking CPU values, not the status dot, which lags.
- **Beszel second system `spark`** (192.168.1.15, VM on the same PVE host, deployed 2026-11-24): the agent runs **on that VM** with `HUB_URL: http://192.168.1.4:8232` (the hub's LAN-published port — `localhost` would point at the VM itself). The `.4` Watchtower cannot manage it (a Watchtower only sees its own host's Docker daemon), so spark runs its own **label-scoped** Watchtower: it updates only containers labeled `com.centurylinklabs.watchtower.enable=true`, at 15:30 (staggered from `.4`'s 15:00), reporting through the same alert inbox at `generic+http://192.168.1.4:7440/watchtower?template=json`.
