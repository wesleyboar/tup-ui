# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is the **TACC User Portal (TUP)** — an Nx monorepo with React frontends and a Django CMS backend. See `README.md` for the standard local dev setup sequence.

### Architecture

| Service | Port | How to Start |
|---|---|---|
| Django CMS + Postgres | 8000 | `npx nx serve tup-cms` (requires Docker) |
| tup-ui (React/Vite) | 3000 | `npx nx serve tup-ui` |

The React apps are embedded into Django CMS templates. Access the portal at `http://localhost:8000/portal/` (not port 3000 directly, which serves the raw Vite dev server).

### Docker requirement

The CMS backend runs via Docker Compose. Before serving tup-cms for the first time, you must:

1. Build the CMS image: `npx nx build tup-cms` (this also builds `tup-ui` and `tup-cms-react` as dependencies).
2. Serve it: `npx nx serve tup-cms` (starts Django + Postgres containers).
3. Run migrations once: `docker exec tup_cms python manage.py migrate`.

To stop containers: `npx nx down tup-cms`.

### Starting Docker daemon in Cloud VM

Docker must be started manually in the Cloud VM:

```
sudo dockerd &>/tmp/dockerd.log &
sleep 3
```

Also ensure the socket is accessible: `sudo chmod 666 /var/run/docker.sock`.

### Lint / Test / Build

- **Lint all**: `npx nx run-many --target=lint --all`
- **Test all**: `npx nx run-many --target=test --all` (uses Vitest + MSW mocks; no running services needed)
- **Format**: `npx nx format:write` (auto-fix formatting)
- **Build frontend**: `npx nx build tup-ui`

### External API dependency

All API calls go to `tup-services.tacc.utexas.edu` (authentication, projects, tickets, etc.). This is an external TACC service not included in this repo. Login/authenticated features require a valid TACC account.
