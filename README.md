# gen-gateway

Caddy in front of everything GEN runs on the droplet. It is the only container with a
public port; the API, the website and the CMS are separate projects that it reaches over
the docker network `gen-gateway`.

| Hostname | Path | Goes to |
|---|---|---|
| the site's hostname | `/` | website (`gen-web:3000`) |
| | `/api/*` | accounts API (`gen-api:8000`) |
| | `/api/community/*` | community API (`gen-community:8000`) |
| | `/api/content/*` | content API (`gen-content:8000`) |
| | `/api/mentoring/*` | mentoring API (`gen-mentoring:8000`) |
| hostnames in `API_HOSTS` | the same, without `/api` | the APIs only |
| `CMS_HOST` | everything | Strapi (`gen-cms:1337`) |

## Run

```sh
cp .env.example .env      # set SITE_ADDRESS, API_HOSTS, CMS_HOST
docker compose up -d      # creates the gen-gateway network
```

Then start `gen-infra` (Postgres and Kafka) and the projects behind the gateway, each with
its own `docker compose up -d --build`. Start the gateway first: the others expect its
network to exist.

After editing `Caddyfile`: `docker compose exec gateway caddy reload --config /etc/caddy/Caddyfile`.
After editing `.env`: `docker compose up -d`.

A hostname whose project is not running answers 502 until it is.
