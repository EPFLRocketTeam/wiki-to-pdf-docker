# wiki-to-pdf-docker
Webapp to convert wiki.js pages into pdf pages, with custom styling and options. Works out of the box with Docker.

![Current Wiki to PDF interface](image.png)

## Go-only Quickstart

This repository now runs in Go-only mode for the app/API runtime.

### Start with Docker

```sh
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build web-go redis
```

Open the app at http://127.0.0.1:8000.

### Production deployment (Dokploy)

Production is deployed by Dokploy from `docker-compose.yml`. Push a commit to
the GitHub branch configured for the Dokploy application (`main` in the current
setup); Dokploy automatically builds and deploys that revision. No manual
production `docker compose` command is needed.

Dokploy routes public traffic to the `web-go` service on its internal port
`8000`. Keep the production Compose configuration using `expose: 8000`; do not
add a host `ports:` mapping for `web-go`. See the
[Dokploy gateway runbook](docs/dokploy-gateway-runbook.md) for deployment
routing and troubleshooting details.

### Start locally (Go) + Redis in Docker

```sh
./scripts/run_hybrid_local.sh
```

### Run smoke checks

```sh
./scripts/run_compare_contract.sh
```

Artifacts are written to `artifacts/`.
