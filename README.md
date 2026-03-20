# Andreas Lang

Official web presence for Andreas Lang, hosted under Echological.fm.

## Live Site

`echological.fm/andreaslang/`

## Structure

```
.
├── index.html      # Main site (single-page, no build step)
├── deploy.sh       # Deployment script
└── README.md
```

No build process — pure HTML/CSS/JS.

## Deployment

Hosted as a sub-path of Echological.fm, served by Caddy via Docker on the VPS.

To deploy:

```bash
./deploy.sh
```

This copies `index.html` to `~/services/echological-fm/site/andreaslang/` and reloads Caddy.

### Infrastructure

- **Reverse proxy / HTTPS:** Caddy (Docker container)
- **Caddy config:** `~/services/caddy/Caddyfile` (served by the `echological.fm` file_server block)
- **Docker Compose:** `~/services/docker-compose.yml`
- **Site files:** `~/services/echological-fm/site/andreaslang/`

## Local Development

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
