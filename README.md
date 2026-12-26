# AltCrew — Combined Frontend and Backend

This folder combines the two supplied projects without merging their dependencies or source trees:

- `frontend/` — Expo / React Native TypeScript application.
- `backend/` — Node.js / Express TypeScript API, database and infrastructure files.

The frontend and backend keep separate `package.json` and lock files. Install dependencies separately in each folder.

## Open in VS Code

Open the `AltCrew-Merged` folder in VS Code.

## Frontend

In a terminal:

```powershell
cd frontend
npm install
npm run start
```

For a web preview:

```powershell
npm run web
```

## Backend

The backend uses PostgreSQL and includes a Docker Compose development setup (PostgreSQL, MinIO and API).

From the `backend` folder, create the local development environment file:

```powershell
Copy-Item infra/env/dev.env.example .env
```

Then start the development stack (Docker Desktop must be running):

```powershell
docker compose -f infra/docker/docker-compose.dev.yml --env-file infra/env/dev.env up --build --watch
```

The backend API is configured for port `4000`. Its health endpoint is:

```text
http://localhost:4000/api/health
```

To stop the stack, run the following from `backend`:

```powershell
docker compose -f infra/docker/docker-compose.dev.yml --env-file infra/env/dev.env down
```

## Frontend-to-backend connection

The frontend API client is designed to use `EXPO_PUBLIC_API_URL` when supplied and otherwise selects a development URL. The backend listens on port `4000`.

For a physical phone, `localhost` refers to the phone itself, not your computer. Set `EXPO_PUBLIC_API_URL` to your computer's LAN IP address, for example:

```text
EXPO_PUBLIC_API_URL=http://192.168.1.10:4000
```

Use your actual computer LAN IP and ensure the phone and computer are on the same network. Do not commit local `.env` files or real credentials.

## Type checks

Frontend:

```powershell
cd frontend
npm test
```

Backend (in a separate terminal):

```powershell
cd backend
npm install
npm test
```

These `test` scripts run TypeScript type-checking (`tsc --noEmit`); they are not a complete automated functional test suite.

## Notes

- The supplied projects were placed side by side; their source files were not rewritten.
- The backend development environment example contains local development credentials. Keep real secrets out of GitHub.
- Review API endpoint paths and device network configuration when validating full frontend/backend integration.
