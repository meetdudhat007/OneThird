# OneThird

## Docker Setup

Run the OneThird Next.js application in a production container using Docker Desktop and Docker Compose.

### Prerequisites

- Docker Desktop
- Docker Compose (included with Docker Desktop)

### Starting the application

```bash
docker compose up --build
```

### Accessing the application

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Stopping the application

```bash
docker compose down
```

### Viewing logs

```bash
docker compose logs -f
```

### Rebuilding the application

```bash
docker compose up --build -d
```

### Docker Files Overview

- **`Dockerfile`**: Multi-stage build using `node:22-alpine` (dependencies via `npm ci`, Next.js standalone production build, and a minimal non-root runtime image serving `server.js` on port `3000`).
- **`docker-compose.yml`**: Defines the `onethird` service (`onethird-app`), builds from `Dockerfile`, maps port `3000:3000`, sets production environment variables, and configures `restart: unless-stopped`.
- **`.dockerignore`**: Excludes `node_modules`, `.next`, `.git`, logs, local `.env*` files, and Docker configuration files from the build context to keep builds fast and clean.
