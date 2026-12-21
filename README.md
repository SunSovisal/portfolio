# sunsovisal.com

Personal portfolio of Sun Sovisal. A static site (`site/`) served by nginx on a home server, published through a Cloudflare Tunnel. No ports are open on the server.

```
site/                 the website (only this folder is served)
docker-compose.yml    nginx (web) + cloudflared (tunnel)
nginx.conf            sunsovisal.com, and www → sunsovisal.com
.env.example          copy to .env on the server and add the tunnel token
```

## Edit locally

Open `site/index.html` in a browser. Content lists (projects, certificates, skills) are near the end of the file.

## Server setup (once)

1. Cloudflare Zero Trust → Networks → Tunnels → Create a tunnel → Cloudflared, name it `portfolio`, copy the token.
2. On the server:
   ```bash
   git clone https://github.com/SunSovisal/portfolio.git ~/portfolio
   cd ~/portfolio && cp .env.example .env && nano .env && chmod 600 .env
   docker compose up -d
   docker compose ps                # web: healthy
   docker compose logs tunnel       # "Registered tunnel connection"
   ```
3. In the `portfolio` tunnel → Routes / Public hostnames:
   - `sunsovisal.com` → HTTP → `web:80`
   - `www.sunsovisal.com` → HTTP → `web:80`

## Updating

Push to `main`, then on the server:

```bash
cd ~/portfolio && git pull
```

nginx serves the new files straight away. After changing `nginx.conf` or `docker-compose.yml`, also run `docker compose up -d && docker compose exec web nginx -s reload`.

To deploy automatically on every push, add a cron job on the server (`crontab -e`):

```
*/5 * * * * cd ~/portfolio && git pull --ff-only -q
```
