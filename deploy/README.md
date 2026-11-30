# Deploying clipvault.namka.cloud

The landing page is plain static files in `site/` (no build step). It reads the latest
published GitHub release in the browser to fill in the download buttons, so a new release
updates the page without a redeploy.

The DNS A record for `clipvault.namka.cloud` already points at the VPS.

## First time

```bash
# On the VPS
cd /root && git clone https://github.com/AliMora83/ClipVault.git clipvault
```

1. Mount `/root/clipvault/site` into the `najia-nginx` container as `/var/www/clipvault`
   (read-only) in its compose file, the same way the other namka.cloud sites are mounted.
2. Copy `deploy/nginx-clipvault.conf` into the container's `conf.d`. Match the certificate
   paths and the ACME web root to the smartpress block.
3. Issue the certificate the same way the other subdomains got theirs, e.g.
   `certbot certonly --webroot -w /var/www/certbot -d clipvault.namka.cloud`.
4. `docker compose up -d najia-nginx && docker exec najia-nginx nginx -s reload`

## Updating the page

```bash
cd /root/clipvault && git pull
```

No reload needed for content changes.

## Embedding

`alimora.namka.cloud` shows this page in an iframe on the ClipVault project page. The
`frame-ancestors` header in the nginx block is what allows that; keep both origins in it.
