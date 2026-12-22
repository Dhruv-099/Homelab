**Security & Privacy for this repository**

- Never commit real secrets (passwords, tokens, private domain names) into the repository.
- Use the provided `.env.example` as a template. Copy it to `.env` and fill in real secrets locally.
- `.env` is listed in `.gitignore` and will not be committed.
- For production use consider Docker secrets or an external secrets manager instead of `.env` files.
- Do not commit persistent data directories (database files, uploaded media). They are ignored by `.gitignore`.
- Replace host-specific absolute paths (e.g., `/mnt/...`) with env variables when sharing these files.

How to use:

1. Copy `.env.example` to `.env`:

```bash
cp .env.example .env
# Edit .env and add real values
```

2. Link it into each stack and start the services you need — see `REPRODUCIBLE.md`:

```bash
./scripts/link-env.sh
cd <service> && docker compose up -d
```

## Known high-privilege mounts

- **Filebrowser** (FileBrowser Quantum) mounts the two data drives read-write, not the whole host, so a compromised login can't reach `~/.ssh` or the stack `.env` files. Keep it LAN/VPN-only (never expose it through Cloudflare Tunnel) and change the generated admin password at first login. The original File Browser project was archived on 2026-09-01 and gets no security fixes; don't switch back to the `filebrowser/filebrowser` image.
- **Portainer** and **Watchtower** mount `/var/run/docker.sock`, which is effectively root on the host.
- **Scrutiny** runs privileged with `/dev` mounted for S.M.A.R.T. access.
- **ARTEX runner** (`artex-runner`) mounts `/var/run/docker.sock` — it spawns one disposable worker container per task. The console (`artex`, LAN-only :8787) drives offensive tooling and stores findings/transcripts: never expose it via NPM or the Cloudflare Tunnel, and keep `artex/keys/` (JWT + secrets-at-rest keys) private and out of git.
- **Paisa** (`paisa/data/`) stores full bank/credit-card ledgers and is root-owned on the host. Its built-in password protects only the UI, so treat the data directory as sensitive, back it up encrypted, and keep the stack LAN/VPN-only — never expose it via NPM or the Cloudflare Tunnel.
- **Karakeep** (`karakeep/data/`) stores the account database, every saved page/note and crawled assets, and its headless Chrome crawler renders arbitrary web pages. Keep the stack LAN/VPN-only — never expose it via NPM or the Cloudflare Tunnel; back up `karakeep/data/` encrypted. Admin password and the extension API key live in the root `.env` (`KARAKEEP_ADMIN_PASSWORD`, `KARAKEEP_API_KEY`); it does not mount the Docker socket.
