# CLAUDE.md — ~/Homelab

Agent/LLM notes for this repo: a Docker Compose homelab where each service lives in its own folder with its own `docker-compose.yml`. Secrets live in the shared root `.env` (never commit it, never print it into chat — `.env.example` is the safe template). Most stacks join the external `homelab` Docker network; create it with `docker network create homelab` if missing. Some compose files add a dedicated internal network (e.g. `arr/` uses `arr_network`).

**Push convention (user preference, 2026-11-06): always double-push** — `git push origin main` **and** `git push forgejo main` over the SSH remotes. Do not push only to origin and rely on the Forgejo 8h mirror to catch up, and never embed the PAT into any git URL for these repos.

---

## 1. Mirroring GitHub repos into Forgejo

Forgejo serves `https://git.example.com` from `forgejo/docker-compose.yml`:
- HTTP API on host port **3000** (`http://localhost:3000/api/v1`)
- SSH on host port **222**
- Admin user: **`Dhruv-099`**
- Repo data lives on the storage drive (`FORGEJO_DATA_DIR=/mnt/storage-931gb/forgejo`); Postgres in the `forgejo_db` container.

### Credentials
- `~/.config/mirror.env` (mode 600) holds:
  - `FJ_TOKEN` — Forgejo access token, admin scope (`write:repository`, `write:organization`, `read:user`)
  - `GH_TOKEN` — GitHub classic PAT with `repo` scope (needed for private repos and starred list)
- Source it with `set -a; . ~/.config/mirror.env; set +a`. Never echo the values. Rotate in place with `sed -i 's/^GH_TOKEN=.*/GH_TOKEN=<new>/' ~/.config/mirror.env` (401s mean expired/revoked).

### How mirrors are created
Everything goes through `POST /api/v1/repos/migrate` with a JSON body:

```json
{
  "clone_addr": "https://github.com/<owner>/<repo>.git",
  "repo_name": "<repo_name>",
  "repo_owner": "Dhruv-099 | starred",
  "service": "git",
  "mirror": true,
  "mirror_interval": "8h0m0s",
  "private": true,
  "auth_username": "Dhruv-099",
  "auth_password": "<GH_TOKEN>"
}
```

Two classes of mirror:
1. **Own repos** → owner `Dhruv-099`, `private` copies the GitHub flag. Requires `auth_username`/`auth_password` with the PAT.
2. **Starred repos** → the **`starred` org**. Name = GitHub `full_name` with `/` → `-`, trailing `-` stripped, truncated to 90 chars (Forgejo rejects longer). Always public; no auth needed.

### Hard-won gotchas (from doing this for real)
- **Migration is synchronous** — the API call doesn't return until the clone finishes. Big repos (pytorch-sized) need `timeout`/curl `-m` up to **900–1800 s**. Parallelize with at most 2–3 workers via `ThreadPoolExecutor`; more just stacks timeouts.
- **`service: "github"` breaks for private repos** during migrate. Use `service: "git"` + `auth_username`/`auth_password` instead.
- **Private mirrors whose periodic sync fails** (log shows `Password for` / `SyncMirrors ... failed`): Forgejo didn't persist the credentials. Fix by embedding the PAT in the bare repo's remote, inside the container:
  ```
  docker exec -e T="$GH_TOKEN" forgejo sh -c \
    'git --git-dir=/data/git/repositories/<owner>/<name>.git config remote.origin.url \
     "https://Dhruv-099:${T}@github.com/<owner>/<repo>.git"'
  ```
- **Stuck rows:** a repo stuck mid-migration shows `status=1` with no row in the `mirror` table. Delete it via `DELETE /api/v1/repos/<owner>/<name>` and re-migrate. GitHub 404s (deleted/renamed star) will never converge — delete those rows for good.
- **409** on migrate = repo already exists; treat as skip, not error.

### Operations
- Force a sync now: `POST /api/v1/repos/<owner>/<repo>/mirror-sync`
- Health check (mirror count vs stuck rows) via the DB:
  ```
  docker exec forgejo_db psql -U forgejo -d forgejo -t -A -F' ' -c \
    "select u.lower_name, count(*) filter (where exists(select 1 from mirror m where m.repo_id=r.id)) ok, \
     count(*) filter (where r.status=1 and not exists(select 1 from mirror m where m.repo_id=r.id)) stuck, \
     count(*) total from repository r join \"user\" u on u.id=r.owner_id \
     where u.lower_name in ('dhruv-099','starred') group by 1;"
  ```
- Errors to watch for: `docker logs forgejo | grep -i 'SyncMirrors\|Password for'`

### Reverse direction (Forgejo → local disk backup)
`~/bin/forgejo-mirror.sh` clones/updates bare mirrors of **all Forgejo repos + everything starred on Forgejo** into `~/forgejo-mirror/<owner>/<repo>.git` (`git clone --mirror` over SSH port 222; re-running does `git remote update --prune`). It reads `FORGEJO_API` (default `http://localhost:3000/api/v1`) and needs a **`FORGEJO_TOKEN`** env var — bridge it from mirror.env:
```
set -a; . ~/.config/mirror.env; FORGEJO_TOKEN=$FJ_TOKEN; set +a; ~/bin/forgejo-mirror.sh
```

---

## 2. Navidrome pipeline

Navidrome (`navidrome/docker-compose.yml`, port **4533**) is the music streamer. It never talks to the download stack directly — the connection is purely a **shared filesystem path** on the media drive:

```
Prowlarr (9696)  ──indexers──▶  Lidarr (8686)  ──downloads──▶  qBittorrent (8090)
      arr_network   adds artists         /data/Downloads (torrents land here)
                                          │  Lidarr imports + renames
                                          ▼
              /mnt/sdb1/Media/Music   ◀── Lidarr root folder is /data/Music
                        ▲
                        │ read-only bind mount (NAVIDROME_MUSIC_DIR)
              Navidrome /music → scans every 1h (ND_SCANSCHEDULE)
```

Key wiring facts:
- `MEDIA_DIR=/mnt/sdb1/Media` is bind-mounted at **`/data`** inside radarr, sonarr, **lidarr**, bazarr, and qbittorrent. Music must therefore be imported to **`/data/Music`** = host `/mnt/sdb1/Media/Music`.
- Navidrome mounts that same Music folder at **`/music`, read-only** (`NAVIDROME_MUSIC_DIR`). App state lives in `navidrome/data/` (SQLite `navidrome.db`); nothing is stored in the library folder.
- Network topology: Lidarr/qBittorrent/Prowlarr sit on **both** `homelab` and `arr_network`; **Navidrome is only on `homelab`** — it does not and should not join `arr_network`.
- Music publish delay is at most the hourly scan plus the built-in file watcher, which picks up new folders within seconds. Lidarr's import is the only writer to `/data/Music` besides manual copies.
- Manual scan if ever needed: `docker exec navidrome /app/navidrome scan` (logs: `docker logs navidrome --since 5m | grep -i scanner`).

### Current pipeline state (details in `navidrome/REFERENCE.txt`)
- Library seed: **Nine Inch Nails – Ghosts I-IV** (36 tagged tracks, 320 kbps, CC-licensed) plus first pipeline downloads. Lidarr metadata config `writeAudioTags=sync` was applied via `PUT /api/v1/config/metadataProvider` (2026-10-30), so everything imported gets/keeps MusicBrainz tags.
- **Aurral (3001) is the orchestrator** (deployed 2026-10-30, onboarded 2026-11-06 via its API — admin `dhruv099`; password generated, not stored in docs). Lidarr is connected (`http://lidarr:8686` + API key from `~/arr/config/lidarr/config.xml`), Aurral's Downloads Folder is `/data/Music/_Aurral-Managed` (second root, visible to Navidrome). Source priority chain: slskd 10 → deemix 15 → Lidarr (albums) → yt-dlp 50. First request verified end-to-end (single track → yt-dlp source → tagged → Navidrome). Internet-facing since 2026-11-20 at `aurral.bobalhouse.co.in` (NPM proxy host #14 → `http://aurral:3001`; DNS CNAME via `cloudflared tunnel route dns` **plus** a dashboard Public Hostname — the tunnel is dashboard-managed, so route dns alone leaves the edge 404ing, see REPRODUCIBLE.md; Homarr tile href+ping switched to the public URL).
- **Scrobbling is live**: Navidrome → ListenBrainz, verified landing on account `Charlus099` (MetaBrainz SSO: `haradiancharlus@gmail.com`, also Aurral's MusicBrainz contact via `CONTACT_EMAIL` in the aurral compose — the settings-UI field for it is silently dropped).
- **deemix (6595)** is deployed and wired into Aurral (bitrate MP3-128) but **dormant**: Deezer has no Indian availability, account creation waits for the PIA/VPN day. ARL is a web-UI-only credential — never paste it into chat.
- **gluetun + slskd are scaffolded, not started** (`gluetun/`, `slskd/`): PIA env stubs commented in the root `.env`; slskd attaches via `network_mode: container:gluetun`. Locked rule — no Soulseek (or qBittorrent announce) traffic on the real IP; qBittorrent cutover steps are in gluetun's compose comments.
- **Prowlarr (9696):** Knaben + TPB are the music primaries; 1337x permanently off. The TV/movie indexers (EZTV/YTS/showRSS…) stay enabled — Radarr/Sonarr use them — with Prowlarr's built-in auto-recovery handling their flakiness.
- Non-goals unchanged: no Octo-Fiesta, no bulk YouTube tools (Aurral's yt-dlp is the approved path), no Usenet, nothing DRM/ToS-class beyond the user-approved deemix. Optional dead end skipped: Spotify dev-app fields in deemix — Aurral's native read-only Spotify OAuth playlist import covers it.
- Live TODO (as of 2026-11-06): PIA purchase → gluetun + qBittorrent cutover + slskd + Deezer/ARL day; rotate the leaked `GH_TOKEN` in `~/.config/mirror.env`. (Spotify extended-history import done by hand via the ListenBrainz UI, 2026-11-10; not yet visible in the public listen count at that time.)

---

## 3. Homarr (7575)

`homarr/docker-compose.yml` — dashboard; home board **"dashboard"**: 5 tabs (Overview / Media & Streaming / Downloads & Automation / Infrastructure & Monitoring / Productivity & Tools), 34 section tiles + a 45-icon container wall in Overview (11-column base layout; the `dockerContainers` stats table sits below it at base y=6-9), 10 widgets. 52 app entities, no duplicates (re-audited 2026-12-23, after adding Actual Budget + TrackMyRupee).

**Standing rule (user decision, 2026-11-30): every new service gets its own tile.** Recipe: `POST /api/apps` with `{name, iconUrl, href: LAN http://192.168.1.4:<host-port>, pingUrl: http://<container>:<container-port>}`, then `PUT /api/boards/{id}/content` adding **two** app items (client-generated ids, `options:{appId, openIn:"newTab", showTitle:true}`): a section tile at the next free cell in reading order + a wall icon in Overview. One entity serves both items when names match case-insensitively (qBittorrent, SpiderFoot). No `dashboard-icons` CDN icon exists for spiderfoot — its iconUrl is a logo inside the pinned source tree (`raw.githubusercontent.com/smicallef/spiderfoot/<pinned-sha>/spiderfoot/static/img/spiderfoot-icon.png`). Karakeep sits at Productivity base x=7,y=0 and Overview wall x=10,y=5 (mobile x=2,y=2 and x=0,y=21). Actual Budget reuses the old Paisa slot at Productivity base x=6,y=0 / Overview wall x=10,y=4 (mobile x=1,y=2 / x=2,y=16) with the dashboard-icons CDN icon `actual-budget.svg`; TrackMyRupee is at Productivity base x=8,y=0 / Overview wall x=10,y=6 (mobile x=0,y=3 / x=1,y=21) with its repo logo `raw.githubusercontent.com/OmkarPathak/TrackMyRupee/f0222257bcbff1b414f7bc106f29a5d2dc1e174d/static/img/logo.svg`. **16 integrations, all test-connection OK (2026-11-20)**: sonarr, radarr, lidarr, prowlarr, bazarr, jellyseerr, jellyfin, immich, beszel, scrutiny, qbittorrent, nextcloud, adGuardHome, proxmox, navidrome, trilium. Credentials live in the root `.env` (`HOMARR_API_KEY`, `immich_api_key`, `Jellyfin_api_key`, `QBIT_*`, `NAVIDROME_*`, `NEXTCLOUD_APP_*`, `TRILIUM_ETAPI_TOKEN`, `ADGUARD_*`, `PVE_*`); *arr/Jellyseerr/Bazarr API keys are readable from disk — `~/bin/homarr-keys.sh` prints them (terminal only).

LAN-only by decision (2026-11-20): Homarr is deliberately NOT exposed via the tunnel — do not add it to NPM/Cloudflare without the user changing their mind. Phone access is a Chrome shortcut over `http://<LAN IP>:7575`; Chrome only offers "Create shortcut" (not PWA install) on plain HTTP, which is accepted.

Hard-won facts (`:latest` tracks their **main** branch — re-verify after image updates):
- **DB persistence trap**: DB is at `/appdata/db/db.sqlite` (`DB_URL`), NOT `/app/db` — that holds the image's migrations; never mount it (host bind hides them → startup abort; seeded volume goes stale → `NOT NULL board.primary_color` on board creation). Compose bind-mounts `./data/appdata/{db,redis,trusted-certificates}`.
- **API**: REST subset (boards/apps CRUD, `PUT /api/boards/{id}/content`) + tRPC for the rest: `POST /api/trpc/<router>.<proc>`, body `{"json":{...}}`, header `ApiKey:`. Workhorses: `integration.create|delete|testConnection|all`, `board.getBoardByName|createBoard|setHomeBoard`, `GET /api/apps`, `DELETE /api/apps/{id}`. Supported integration kinds + their secret shapes are greppable inside the image (`grep -rhoE '<kind>:\{httpAuth:...' /app/apps/nextjs/.next/server/chunks/*.js`).
- `integration.create` input: `{name,url,kind,secrets:[{kind,value}...],attemptSearchEngineCreation:false}`. Kind quirks: **Proxmox** wants username **without** the realm (`root`, not `root@pam` — it builds `user@realm!token` itself), plus `tokenId`, `apiKey`, `realm`; **Trilium** a single `apiKey` = the full ETAPI `id_secret`; AdGuard/Navidrome/Nextcloud/qBittorrent are username+password (Nextcloud: an app password).
- **Board content PUT replaces everything** — omitted sections/items are deleted. Sections AND items need client-generated ids (zod says only "expected string" — that was the failure, not the union error shown first). App tiles reject `integrationIds` ("app does not support integrations") — integrations attach to **widgets** (`stats`, `dockerContainers`, `mediaServer`, `downloads`, `dnsHoleSummary`, `healthMonitoring`, `indexerManager`, …).
- **5-tab cap**: boards support at most 5 section tabs (`This board supports at most 5 main canvas tabs`, hard-coded) — the container wall lives inside Overview instead of its own tab. The `dockerContainers` widget needs `options.endpointIds:["socket:default"]` (empty list = blank widget; env id from tRPC `docker.getEndpoints`) — it renders as a rearrangeable table only, no icon mode.
- **Tile/ping convention**: status pings run server-side FROM the homarr container and any HTTP response (200/302/404) counts as up. Host-IP pings (`http://192.168.1.4:<port>`) FAIL for several published ports (DOCKER-USER lockdown hairpin path — beszel/scrutiny/filebrowser/portainer/NPM were unreachable while sonarr/qbit slipped through), so local tiles ping **container-name URLs** (`http://beszel:8090`, `http://scrutiny:8080`, `http://portainer:9000` HTTP not 9443, `http://proxymanager-app-1:81`) while their hrefs stay LAN. The 13 Cloudflare-exposed services use their public `*.bobalhouse.co.in` URL for BOTH href and ping, so their dot reflects the CF→tunnel→NPM→container path.
- **Wall-tile naming trap**: the wall was generated from CONTAINER names — apps whose container name differs from the app name get separate entities that also need URL updates (`immich_server`, `omni-tools`, `proxymanager-app-1` vs `Immich`/`OmniTools`/`Nginx Proxy Manager`). Re-running board scripts can orphan duplicate app entities; audit references in the sqlite DB first — `item.options` is superjson-wrapped (`{"json":{"appId":...}}`) and bookmarks widgets reference apps via `options.items` — before deleting (DELETE `/api/apps/{id}`).
- **DNS pinning**: after a target container restarts (new IP), the integration proxy can keep fetching the old IP (`EHOSTUNREACH`) — `docker restart homarr` clears it.
- Integration URL style: container names on `homelab` (`http://sonarr:8989`, `http://immich_server:2283`, `http://nextcloud:80`, `http://beszel:8090`, `http://scrutiny:8080`, `http://trilium:8080`); host services by IP — AdGuard `http://192.168.1.4:82`, PVE `https://192.168.1.201:8006`.
- **PVE TLS**: drop the root CA (fetched via the PVE API, see REPRODUCIBLE) into `data/appdata/trusted-certificates/` and restart Homarr. Providing the leaf cert does NOT work — node/OpenSSL refuses partial chains (`UNABLE_TO_VERIFY_LEAF_SIGNATURE`).
- **Side-effects of wiring, done on other stacks**: each *arr app's `AllowedHosts` (`~/arr/config/<app>/config.xml`) now includes its own Docker name (they were copy-paste broken); Nextcloud `trusted_domains` gained `nextcloud`; Jellyseerr got a working API key path documented (`main.apiKey`).
- **AdGuard Home is a host systemd service, not a container** (`/opt/AdGuardHome`): web UI `http://192.168.1.4:82` (also the NetBird IP :82), DNS `100.95.169.98:53` + port 55. The old "NPM admin (82)" note was wrong — NPM admin is :81.
- **Trilium token `oc`** was recovered from a prior opencode session transcript (`~/.local/share/opencode/opencode.db`, table `session_message`) after the UI-created value kept 401ing; it has since passed through chat/Homarr's DB — rotate via Trilium's ETAPI options when convenient and update `.env` + the integration.
- The root `.env` had CRLF line endings (Windows edit) and an unquoted spaced `BESZEL_AGENT_KEY` at one point, which breaks plain shell sourcing — normalized 2026-11-20 (LF, quoted). If it's edited from Windows again, read vars per-line (`grep -m1 '^VAR=' .env | cut -d= -f2- | tr -d '\r'`) before scripting against it.

---

## 4. Evaluated, not deployed: Sure (SureFinance)

Decision (2026-11-20): **hold off** — nothing deployed, no folder in this repo.

- **Paisa (removed 2026-12-23):** briefly deployed at `paisa/` (LAN-only :8095) and removed at user request — it was not the right fit. Stack/container, Homarr app + both tiles, env vars, docs and all ledger data/backups are deleted. **Replacement trial (2026-12-23):** Actual Budget (`actualbudget/`, :8095) and TrackMyRupee (`trackmyrupee/`, :8098) are both deployed LAN-only for side-by-side evaluation.
- What it is: self-hosted personal finance, community fork of the abandoned Maybe Finance (AGPL-3.0; Rails + Sidekiq + Postgres + Valkey, ~4 containers, ~350–512 MB RAM steady). Net worth, accounts, investments, monthly budgets, CSV/QIF import.
- Why held off: no Indian banks among its sync providers (Plaid US/EU, SimpleFIN US, Enable Banking EU, Akahu NZ, Up/Redbark AU, monobank UA…) → permanent CSV/manual entry; pre-1.0 (0.7.x), monthly-only budgets, balances-only mobile app.
- Revisit triggers: net-worth/investment dashboard wanted and CSV discipline is acceptable → Sure; if the real need is envelope budgeting → Actual Budget instead (2 containers, more mature).
- Gotchas already scouted, to save re-research: host port — 3000 is Forgejo, 3001 is Aurral, so publish on **3002**; behind NPM set both `RAILS_FORCE_SSL=true` and `RAILS_ASSUME_SSL=true` or Rails login redirects break; `SECRET_KEY_BASE` from `openssl rand -hex 64`, and rotating it later invalidates stored provider credentials; **pin the image tag and exclude from Watchtower** (pre-1.0 + DB migrations + financial data); put its Postgres on the backup path; Homarr has no Sure integration kind — app tile only.

---

## 5. Portfolio (bobalhouse.co.in)

Live since 2026-12-14 at **https://bobalhouse.co.in** and **https://www.bobalhouse.co.in**.

- **Source is outside this repo:** `/home/dhruv/website/dhruv-bobal-portfolio` (separate git repo, remote `origin` on GitHub). `portfolio/docker-compose.yml` only holds runtime config and builds `portfolio:local` from `${PORTFOLIO_SRC}` (default `../../website/dhruv-bobal-portfolio`). Update = pull that repo, then `cd portfolio && docker compose up -d --build`. Env changes need `up -d --force-recreate`.
- **Data:** bind mount `portfolio/data:/data` → `portfolio/data/portfolio.db` (seeded once from the repo's copy). It holds all `/admin` edits and is gitignored by `**/data/`; back it up separately. Runs as uid/gid 1000 so the DB stays editable without root.
- **Watchtower:** locally built image, so the container carries `com.centurylinklabs.watchtower.enable=false`.
- **Routing:** Cloudflare → tunnel `homelab` (dashboard-managed) → NPM host #15 → `http://portfolio:8000`. Both names need their own **Published application** route (`HTTP http://localhost:80`) in Zero Trust → Tunnels → Routes; the apex route creates the flattened CNAME. A stale proxied apex `A` record had to be deleted first; MX/TXT/DKIM are separate and untouched.
- **Force SSL loop trap:** cloudflared reaches NPM over HTTP, and the NPM hosts use `trust_forwarded_proto=0`. Enabling NPM Force SSL then redirects even HTTPS visitors forever. HTTPS is enforced with Cloudflare **Always Use HTTPS** instead; the app sees `X-Forwarded-Proto: https` and builds the correct `https://…/auth/google` redirect.
- **OAuth:** Google project `941416528251`, client "Web client 1". Redirect URIs must include both apex and www. Adding them can appear saved but still return `redirect_uri_mismatch` until Google propagates (minutes to hours); the quick diagnostic is that the old localhost URIs are accepted while the new ones are rejected. Admin is limited to `PORTFOLIO_AUTHORIZED_EMAIL`.

## 6. ARTEX (8787)

`artex/docker-compose.yml` — self-hosted autonomous pentest console (`ghcr.io/baarai/artex*:0.7.1`, upstream github.com/BaaRai/ARTEX, AGPL-3.0). Containers: `artex` (panel + API, `:8787` LAN-published, recording proxy `:8788` loopback), `artex-runner` (spawns a disposable `artex-worker` + `artex-egress-proxy` per task, mounts the Docker socket), `artex-postgres` (PG16, internal only). Joins the `homelab` network so Homarr pings `http://artex:8787/api/health`.

- **LAN-only by decision** (same call as SpiderFoot/Homarr): pentest console + findings/transcripts — never add to NPM or the Cloudflare tunnel.
- **First-run claim**: `http://192.168.1.4:8787/setup` asks for the one-time setup token printed to stderr at startup — `docker compose logs artex | grep "Setup token"`. It is re-printed every boot until an admin password is set.
- **LLM**: no key in `.env` yet; set `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` in the root `.env` (recreate `artex`, restart keeps old env) or in the UI. No tasks run without one.
- **Updates**: images are pinned to `0.7.1` and Watchtower is disabled on every container (label `com.centurylinklabs.watchtower.enable=false`; DB migrations) — bump the tag in all five services, `docker compose --profile build-only pull`, `docker compose up -d`.
- **Data**: `./data` (traffic index, task files, transcripts) and `./keys` (jwt.key, secret.key — gitignored) on the host; postgres in the `pgdata` volume. Secrets in root `.env`: `ARTEX_POSTGRES_PASSWORD`, `ARTEX_RUNNER_TOKEN`, `ARTEX_HOST_WORKSPACE_ROOT`, `ARTEX_HOST_AUDIT_ROOT`.
- **Health**: `curl -sS http://127.0.0.1:8787/api/health` → `{"ok":true}`; runner `:8789/v1/health` behind the bearer token.

---

## 7. Karakeep (8097)

`karakeep/docker-compose.yml` — self-hosted bookmark-everything / read-later app (upstream `karakeep-app/karakeep`, AGPL-3.0; pinned web `0.36.0`, chrome `159.0.8154.112-r1`, `getmeili/meilisearch:v1.55.0`). Three containers on `homelab`: `karakeep` (web + workers, host **:8097** → container **:3000**), `karakeep-meilisearch` (search index), `karakeep-chrome` (headless Chrome crawler; ephemeral). Homarr pings `http://karakeep:3000`.

- **LAN-only by decision:** saved pages, notes and reading lists are personal data — never add it to NPM or the Cloudflare Tunnel. The compose stack publishes only the web UI; Meilisearch and Chrome are internal.
- **Admin / credentials:** first user is admin — `haradiancharlus@gmail.com`, password `KARAKEEP_ADMIN_PASSWORD` in root `.env` (created 2026-12-23 via `/api/auth/sign-up/email`). API key for the Brave extension: `KARAKEEP_API_KEY` / `KARAKEEP_API_KEY_ID` in root `.env`, named `Brave extension`, minted through the same tRPC `apiKeys.exchange` endpoint the extension uses. Create/revoke more under **Settings → API Keys**.
- **Data/backup:** `./data/karakeep/` (SQLite + assets) and `./data/meilisearch/`, both gitignored via `**/data/`; back up `./data`.
- **Env/config:** `KARAKEEP_VERSION`, `KARAKEEP_CHROME_VERSION`, `KARAKEEP_PORT` (8097), `KARAKEEP_DATA_DIR` (`./data`), `KARAKEEP_URL` (`http://192.168.1.4:8097`), `KARAKEEP_NEXTAUTH_SECRET`, `KARAKEEP_MEILI_MASTER_KEY`; optional `KARAKEEP_OPENAI_API_KEY` (AI tagging off when unset). `DB_WAL_MODE=true`, `LOG_LEVEL=info`.
- **Updates:** pinned + Watchtower disabled (`com.centurylinklabs.watchtower.enable=false`; DB migrations run at startup). Back up `./data`, bump the tags in `.env` (and Meilisearch in compose), `cd karakeep && docker compose pull && docker compose up -d`.
- **Health / verification:** `curl -sS http://127.0.0.1:8097/api/health` → `{"status":"ok","message":"Web app is working"}` (image healthcheck uses `wget --spider`). Crawl verified 2026-12-23: `POST /api/v1/bookmarks` → `crawlStatus=success`, title extracted, Chrome screenshot asset stored.
- **Browser extension:** Chrome Web Store ID `kgcjekpmcjjogibpjebkhaanilehneje` (same extension for Brave). Settings live in `chrome.storage.sync` under key `settings`: `{address:"http://192.168.1.4:8097", apiKey, apiKeyId}`; default server in the extension is cloud.karakeep.com so the address must be changed to the LAN URL. Configured in Brave profile `Default` (2026-12-23).

---

## 8. Actual Budget (8095)

`actualbudget/docker-compose.yml` — self-hosted personal finance / envelope budgeting (upstream `actualbudget/actual`, MIT; pinned `actualbudget/actual-server:26.12.0`). One container `actualbudget` on `homelab`; host **:8095** → container **:5006**. Joins `homelab` so Homarr pings `http://actualbudget:5006`. Trial deployed 2026-12-23 alongside TrackMyRupee.

- **LAN-only + HTTPS (SharedArrayBuffer):** Actual's web UI requires `SharedArrayBuffer`, which browsers only expose in a secure context — plain `http://192.168.1.4:8095` shows "Fatal Error: Actual requires access to SharedArrayBuffer". The server already sends `Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: require-corp`; HTTPS is the missing piece. Host port 8095 is therefore bound to `127.0.0.1` only; LAN access goes through **NPM proxy host #18** `actual.bobalhouse.co.in` → `http://actualbudget:5006` (wildcard cert id 2 `*.bobalhouse.co.in`), backed by a Cloudflare DNS-only `A actual` → `192.168.1.4` record (private IP, unreachable from the internet) and an AdGuard rewrite `actual.bobalhouse.co.in` → `192.168.1.4`. Never add it to the Cloudflare tunnel.
- **First visit:** open `https://actual.bobalhouse.co.in` (NOT `http://192.168.1.4:8095`) → set a server password, then create a budget. No budget is pre-created.
- **Data/backup:** `./data` (gitignored via `**/data/`) → `/data`: `server-files/` (hashed server password, budget list, session token) and `user-files/` (budget blobs). Back up `./data`.
- **Updates:** pinned + Watchtower disabled (`com.centurylinklabs.watchtower.enable=false`). Back up `./data`, bump the tag in the compose, `cd actualbudget && docker compose pull && docker compose up -d`.
- **Env/config:** `ACTUAL_PORT` (default `8095`, loopback-bound) and `ACTUAL_DATA_DIR` (default `./data`) in root `.env`. Healthcheck: `node src/scripts/health-check.js`; host check: `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:8095/` → `200`; LAN check: `curl -I https://actual.bobalhouse.co.in/` → `200` with the two cross-origin isolation headers.
- **Homarr:** app **Actual Budget** opens `https://actual.bobalhouse.co.in`, pings `http://actualbudget:5006`, icon `https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/actual-budget.svg`; section tile in **Productivity & Tools** (base x=6,y=0) and wall icon in **Overview** (base x=10,y=4).

---

## 9. TrackMyRupee (8098)

`trackmyrupee/docker-compose.yml` — India-first self-hosted personal finance dashboard (upstream `OmkarPathak/TrackMyRupee`, AGPL-3.0; Django 5.2 + SQLite + HTMX; image `omkarpathak27/trackmyrupee:sha-f022225`). One container `trackmyrupee` on `homelab`; host **:8098** → container **:8000**; runs as uid/gid 1000. Joins `homelab` so Homarr pings `http://trackmyrupee:8000/health/`. Trial deployed 2026-12-23 alongside Actual Budget.

- **Source clone:** upstream's compose bind-mounts the repo checkout at `/app`, so `./src` is a shallow clone of upstream (gitignored via `trackmyrupee/src/`); it contains mounted source plus runtime `db.sqlite3`, `staticfiles/`, `media/`. Do not commit it. HEAD must match the image's `sha-<short>` tag (`f0222257bcbff1b414f7bc106f29a5d2dc1e174d`).
- **LAN-only:** bank ledgers and net worth live in `./src/db.sqlite3` — never add it to NPM or the Cloudflare Tunnel.
- **Evaluation config (important):** compose sets `DEBUG=True` + `LOG_LEVEL=WARNING` intentionally. With `DEBUG=False` upstream forces `SECURE_SSL_REDIRECT=True`, secure cookies and mandatory email verification (SMTP/Brevo not configured), which breaks plain-HTTP LAN access and signup. Flip to `DEBUG=False` behind HTTPS + email before any exposure.
- **First visit:** open `http://192.168.1.4:8098` → **demo** via `/demo/` (read-only sample data, seeded 2026-12-23 with `docker compose exec web python manage.py setup_demo_user`) or **Create Account**.
- **Data/backup:** `./src/db.sqlite3` (SQLite, ~2.2 MB after demo seed) and `./src/media/`; back up both. Redis from upstream's compose was omitted — the app falls back to an in-memory cache (fine for a single-user trial).
- **Updates:** pinned + Watchtower disabled (`com.centurylinklabs.watchtower.enable=false`; DB migrations run at startup via `entrypoint.sh`). Back up `./src/db.sqlite3`, `git -C src pull`, pin the matching `sha-<short>` tag in compose, `cd trackmyrupee && docker compose pull && docker compose up -d`. Re-run `setup_demo_user` if needed.
- **Env/config:** root `.env` holds `TRACKMYRUPEE_PORT` (8098) and `TRACKMYRUPEE_SECRET_KEY` (`openssl rand -hex 50`); compose passes `SECRET_KEY`, `DEBUG=True`, `USE_SQLITE=True`, `ALLOWED_HOSTS` (192.168.1.4,localhost,127.0.0.1,trackmyrupee), `CSRF_TRUSTED_ORIGINS` and `SITE_URL` (`http://192.168.1.4:8098`). Health: `curl -sS http://127.0.0.1:8098/health/` → `{"status": "healthy", ...}`.
- **Homarr:** app **TrackMyRupee** opens `http://192.168.1.4:8098`, pings `http://trackmyrupee:8000/health/`, icon `https://raw.githubusercontent.com/OmkarPathak/TrackMyRupee/f0222257bcbff1b414f7bc106f29a5d2dc1e174d/static/img/logo.svg`; section tile in **Productivity & Tools** (base x=8,y=0) and wall icon in **Overview** (base x=10,y=6).

---

## Anything else in this repo

- Pointers for humans: `README.md` (architecture + service inventory), `REPRODUCIBLE.md` (full redeploy guide), `SECURITY.md` (secrets/mounts policy).
- `Homelab/.env` is a symlink target for every service folder: `scripts/link-env.sh` creates per-folder `.env` symlinks like `forgejo/.env → ../.env`.
- `~/bin/homelab-check.sh` runs daily at 08:15 (user crontab) and writes `~/bin/homelab-check.log` — a host/drive/container audit.
- Alerting chain: Watchtower + Scrutiny webhooks → `homelab-notifier/inbox` (SQLite queue) → notifier → Telegram. If Telegram is down, alerts queue instead of dropping.
