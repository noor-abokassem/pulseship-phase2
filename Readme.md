# PulseShip — Containerized Full-Stack Package Tracking Platform (Phase 2)

PulseShip is a three-tier package tracking web application containerized and orchestrated using **Podman** and **Podman Compose**, backed by **MongoDB Atlas**.

## 1. Architecture & Container Images

| Service | Technology | Published Image (`Docker Hub`) | Port Mapping | Role | 
| :--- | :--- | :--- | :--- | :--- | 
| **Frontend** | React, Vite, Nginx (`nginx:alpine`) | `docker.io/nooreldien/pulseship-frontend:v1.0` | `3000:80` | Serves the React SPA and reverse-proxies `/api/` traffic to `backend:8000` with dynamic Podman DNS resolution. | 
| **Backend** | Python 3.12 (`python:3.12-slim`), FastAPI, Uvicorn, PyMongo | `docker.io/nooreldien/pulseship-backend:v1.0` | `8000:8000` | REST API, authentication & sessions, origin middleware validation, health checks, and MongoDB Atlas integration. | 
| **Database** | Alpine Linux (`alpine:3.21`) + MongoDB config | `docker.io/nooreldien/pulseship-database:v1.0` | `27017:27017` | Lightweight database configuration and persistent volume companion container (`mongod.conf` + `/data/db` mount) while MongoDB Atlas hosts live data. | 

### Repository Structure

```text
PulseShip/
├── backend/                  # FastAPI application, Containerfile, .containerignore, requirements.txt
├── frontend/                 # React/Vite SPA, multi-stage Containerfile, nginx.conf.template, .containerignore
├── Database/                 # Database Containerfile, mongod.conf, .containerignore
├── compose.yaml              # Approach 2: Multi-container Podman Compose orchestration
├── run_manual.sh             # Approach 1: Placeholder script for standalone Podman execution (to be populated)
├── .gitignore                # Excludes .env, virtualenvs, node_modules, dist, and OS artifacts
└── README.md                 # Complete project documentation and execution guide
```

## 2. Prerequisites

* **Podman** (`podman --version`) and **Podman Compose** (`podman compose version`)
* A **MongoDB Atlas** cluster connection string (`MONGODB_URI`)
* **Git** (for cloning or pushing updates to GitHub)

## 3. Environment & Secrets Configuration

Create `backend/.env` locally (never commit this file to Git; it is ignored by `.gitignore` and excluded from container builds by `.containerignore`):

```env
MONGODB_URI=mongodb+srv://<USERNAME>:<ENCODED_PASSWORD>@<YOUR_CLUSTER_HOST>/?retryWrites=true&w=majority
MONGODB_DATABASE=PulseShip
SESSION_SECRET=replace_with_a_strong_random_secret
SESSION_HTTPS_ONLY=false
SESSION_MAX_AGE=28800
PUBLIC_ORIGIN=http://localhost:3000
API_ORIGIN=http://localhost:8000
```

### Podman Secrets & Named Volumes

* **Podman Secrets** (for standalone Podman runs):
  * `pulseship_mongodb_uri` — stores `MONGODB_URI`
  * `pulseship_session_secret` — stores `SESSION_SECRET`
* **Named Podman Volumes** (used across container deployments):
  * `pulseship-db-data` — mounted at `/data/db` on `database`
  * `pulseship-app-data` — mounted at `/opt/app/data` on `backend`

## 4. Building & Pushing Images to Docker Hub

Prebuilt images are already published on Docker Hub under `docker.io/nooreldien/`. To rebuild and push updates manually:

```bash
# 1. Build all three images
podman build -t docker.io/nooreldien/pulseship-backend:v1.0 ./backend
podman build -t docker.io/nooreldien/pulseship-frontend:v1.0 ./frontend
podman build -t docker.io/nooreldien/pulseship-database:v1.0 ./Database

# 2. Authenticate with Docker Hub
podman login docker.io

# 3. Push all three images
podman push docker.io/nooreldien/pulseship-backend:v1.0
podman push docker.io/nooreldien/pulseship-frontend:v1.0
podman push docker.io/nooreldien/pulseship-database:v1.0
```

## 5. Approach 2 — Running With Podman Compose

`compose.yaml` defines all three services (`database`, `backend`, `frontend`), creates the `pulseship-net` bridge network, configures ports and environment variables via `./backend/.env`, and mounts persistent named volumes (`pulseship-db-data`, `pulseship-app-data`).

### Start the Stack

```bash
# Start all three services in detached mode
podman compose up -d

# Check container status and port mappings
podman compose ps

# Follow container logs
podman compose logs -f
```

### Stop & Clean Up

```bash
# Stop and remove containers and network (preserves named volumes)
podman compose down

# Stop and remove containers, network, and named volumes
podman compose down -v
```

## 6. Approach 1 — Running Without Compose (Manual Podman CLI)

> **Note:** `run_manual.sh` is currently left empty as a placeholder and will be populated later. In the meantime, you can run the standalone `podman` CLI commands below manually *(make sure Compose is stopped first via `podman compose down` so ports `3000`, `8000`, and `27017` are free)*.

```bash
# 1. Create custom bridge network and persistent volumes
podman network create pulseship-manual-net
podman volume create pulseship-db-data
podman volume create pulseship-app-data

# 2. Create Podman secrets
printf '%s' "<YOUR_MONGODB_URI>" | podman secret create pulseship_mongodb_uri -
printf '%s' "<YOUR_SESSION_SECRET>" | podman secret create pulseship_session_secret -

# 3. Start Database container
podman run -d \
  --name pulseship-db-manual \
  --network pulseship-manual-net \
  -p 27017:27017 \
  -e MONGO_INITDB_DATABASE=PulseShip \
  -v pulseship-db-data:/data/db \
  docker.io/nooreldien/pulseship-database:v1.0

# 4. Start Backend container
podman run -d \
  --name pulseship-backend-manual \
  --network pulseship-manual-net \
  -p 8000:8000 \
  --env-file ./backend/.env \
  --secret pulseship_mongodb_uri,type=mount \
  --secret pulseship_session_secret,type=mount \
  -v pulseship-app-data:/opt/app/data \
  docker.io/nooreldien/pulseship-backend:v1.0

# 5. Start Frontend container
podman run -d \
  --name pulseship-frontend-manual \
  --network pulseship-manual-net \
  -p 3000:80 \
  -e APP_ENV=production \
  docker.io/nooreldien/pulseship-frontend:v1.0
```

### Clean Up Manual Containers

```bash
podman rm -f pulseship-frontend-manual pulseship-backend-manual pulseship-db-manual
podman network rm pulseship-manual-net
```

## 7. Verification & Health Checks

Once the stack is running:

* **Frontend Web Application:** <http://localhost:3000>
* **Backend Liveness Endpoint:**
  ```bash
  curl -i http://localhost:8000/health/live
  ```
* **Backend Readiness Endpoint (MongoDB Atlas Connectivity):**
  ```bash
  curl -i http://localhost:8000/health/ready
  ```
* **Inspect Persistent Volumes & Secrets:**
  ```bash
  podman volume ls
  podman secret ls
  ```
