# PulseShip — Containerized Full-Stack Package Tracking Platform (Phase 2 & Phase 3)

PulseShip is a three-tier package tracking web application backed by **MongoDB Atlas**, orchestrated locally with **Podman** and **Podman Compose** in **Phase 2**, and deployed to **Red Hat OpenShift** with **Source-to-Image (S2I)**, **Tekton Pipelines & Triggers**, and **OpenClaw** in-cluster operations in **Phase 3**.

### Project Phases Overview

- **Phase 2 — Local Containerization & Orchestration (Podman & Podman Compose):** Packages the React/Vite frontend, FastAPI backend, and database configuration container with `Containerfile` builds, named volumes, Podman secrets, manual CLI commands, and `compose.yaml` for local development and testing.
- **Phase 3 — Cloud-Native OpenShift Deployment & CI/CD (Red Hat Developer Sandbox):** Deploys the application to Red Hat OpenShift using S2I and non-root `Containerfile` builds (`GID 0` on port `8080`), `ConfigMap`/`Secret` injection, HTTP liveness and readiness probes, a public HTTPS `Route`, sanitized `openshift/` manifests, and path-filtered **Tekton Pipelines & Triggers** for automated Git-push deployments.

## 1. Architecture & Container Images

| Service | Technology | Published Image (`Docker Hub`) | Port Mapping | Role | 
| :--- | :--- | :--- | :--- | :--- | 
| **Frontend** | React, Vite, Nginx (`nginx:alpine`) | `docker.io/nooreldien/pulseship-frontend:v1.0` | `3000:8080` | Serves the React SPA and reverse-proxies `/api/` traffic to `backend:8000` (listens on `8080` as non-root). | 
| **Backend** | Python 3.12 (`python:3.12-slim`), FastAPI, Uvicorn, PyMongo | `docker.io/nooreldien/pulseship-backend:v1.0` | `8000:8000` | REST API, authentication & sessions, origin middleware validation, health checks, and MongoDB Atlas integration. | 
| **Database** | Alpine Linux (`alpine:3.21`) + MongoDB config | `docker.io/nooreldien/pulseship-database:v1.0` | `27017:27017` | Lightweight database configuration and persistent volume companion container (`mongod.conf` + `/data/db` mount) while MongoDB Atlas hosts live data. | 

### Repository Structure

```text
PulseShip/
├── backend/                  # FastAPI application, Containerfile, .containerignore, requirements.txt
├── frontend/                 # React/Vite SPA, multi-stage Containerfile (port 8080), nginx.conf.template, .containerignore
├── Database/                 # Database Containerfile, mongod.conf, .containerignore
├── openshift/                # Phase 3: Sanitized OpenShift manifests (Deployments, Services, Route, Tekton Pipeline & Triggers)
├── compose.yaml              # Approach 2: Multi-container Podman Compose orchestration
├── run_manual.sh             # Approach 1: Placeholder script for standalone Podman execution (to be populated)
├── .gitignore                # Excludes .env, virtualenvs, node_modules, dist, and OS artifacts
└── README.md                 # Complete project documentation and execution guide
```

## 2. Prerequisites

- **Podman** (`podman --version`) and **Podman Compose** (`podman compose version`)
- **OpenShift CLI** (`oc version`) and a **Red Hat Developer Sandbox** project (for Phase 3)
- A **MongoDB Atlas** cluster connection string (`MONGODB_URI`)
- **Git** (for cloning or pushing updates to GitHub)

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

- **Podman Secrets** (for standalone Podman runs):
  - `pulseship_mongodb_uri` — stores `MONGODB_URI`
  - `pulseship_session_secret` — stores `SESSION_SECRET`
- **Named Podman Volumes** (used across container deployments):
  - `pulseship-db-data` — mounted at `/data/db` on `database`
  - `pulseship-app-data` — mounted at `/opt/app/data` on `backend`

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
  -p 3000:8080 \
  -e APP_ENV=production \
  docker.io/nooreldien/pulseship-frontend:v1.0
```

### Clean Up Manual Containers

```bash
podman rm -f pulseship-frontend-manual pulseship-backend-manual pulseship-db-manual
podman network rm pulseship-manual-net
```

## 7. Verification, Demo Accounts & Health Checks

Once the stack is running (locally at <http://localhost:3000> or on OpenShift):

### Demo Test Accounts

Use any of the following seeded test accounts to explore role-based workflows in the UI:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `noor.admin@pulseship.com` | `nooradmin` |
| **Courier** | `noor.courier@pulseship.com` | `noorcourier` |
| **User** | `noor.user@pulseship.com` | `nooruser` |

### Health Endpoints & Volume Inspection

- **Frontend Web Application:** <http://localhost:3000>
- **Backend Liveness Endpoint:**
  ```bash
  curl -i http://localhost:8000/health/live
  ```
- **Backend Readiness Endpoint (MongoDB Atlas Connectivity):**
  ```bash
  curl -i http://localhost:8000/health/ready
  ```
- **Inspect Persistent Volumes & Secrets:**
  ```bash
  podman volume ls
  podman secret ls
  ```

## 8. Phase 3 — Red Hat OpenShift Deployment & Tekton CI/CD

Phase 3 takes PulseShip from local Podman containers to a cloud-native deployment on **Red Hat OpenShift (Developer Sandbox)** with automated builds, health probes, public HTTPS routing, and webhook-driven CI/CD triggers.

### Live Route & Sanitized Manifests (`openshift/`)

- **Public OpenShift Route:** <https://pulseship-crt-20236109-dev.apps.rm2.thpm.p1.openshiftapps.com>
- **`openshift/configmap-and-secret-template.yaml`:** Non-secret `ConfigMap` (`pulseship-config`) and placeholder `Secret` template (`pulseship-secrets` for `MONGODB_URI` and `SESSION_SECRET`).
- **`openshift/backend.yaml`:** FastAPI `Deployment` and `Service` on port `8000` (Python S2I image, Uvicorn startup, and `/health/live` readiness and liveness probes).
- **`openshift/frontend.yaml`:** Non-root Nginx `Deployment` (`GID 0` on port `8080` with `/` probes), `Service` (`80 -> 8080`), and edge-terminated HTTPS `Route`.
- **`openshift/pipeline.yaml`:** Parameterized Tekton `Pipeline` (`pulseship-deploy-pipeline`) that triggers `oc start-build`, waits for `oc rollout status`, and checks service health.
- **`openshift/triggers.yaml`:** Tekton `EventListener`, `TriggerBinding`, and `TriggerTemplate`s with GitHub HMAC signature validation and CEL path filters (`frontend/` vs. `backend/`) for automatic deployments on push to `main`.

### Deploying & Configuring Auto-Triggers (`oc` CLI)

```bash
# 1. Create ConfigMap, App Secret, and GitHub Webhook Secret (do not commit real secrets)
oc create configmap pulseship-config \
  --from-literal=MONGODB_DATABASE=PulseShip \
  --from-literal=SESSION_HTTPS_ONLY=false \
  --from-literal=SESSION_MAX_AGE=28800 \
  --from-literal=PUBLIC_ORIGIN=[https://pulseship-crt-20236109-dev.apps.rm2.thpm.p1.openshiftapps.com](https://pulseship-crt-20236109-dev.apps.rm2.thpm.p1.openshiftapps.com)

oc create secret generic pulseship-secrets \
  --from-literal=MONGODB_URI="<YOUR_MONGODB_ATLAS_URI>" \
  --from-literal=SESSION_SECRET="<YOUR_SESSION_SECRET>"

oc create secret generic pulseship-github-webhook-secret \
  --from-literal=secretToken="<YOUR_GITHUB_WEBHOOK_SECRET>"

# 2. Apply OpenShift manifests, Tekton Pipeline, and Tekton Triggers
oc apply -f openshift/backend.yaml
oc apply -f openshift/frontend.yaml
oc apply -f openshift/pipeline.yaml
oc apply -f openshift/triggers.yaml

# 3. Expose the EventListener publicly for GitHub Webhooks
oc create route edge pulseship-github-webhook \
  --service=el-pulseship-github-listener \
  --port=8080

# 4. Trigger a manual PipelineRun anytime (or push changes to backend/ or frontend/ on main)
oc create -f - <<'EOF'
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  generateName: pulseship-backend-run-
spec:
  pipelineRef:
    name: pulseship-deploy-pipeline
  params:
    - name: component
      value: backend
    - name: health-url
      value: http://backend:8000/health/live
EOF
```

### Key OpenShift & Operations Notes

- **Path-Filtered Auto-Deployments:** GitHub push events to `main` are validated via `pulseship-github-webhook-secret` and filtered with CEL expressions so commits modifying `frontend/` redeploy `frontend`, commits modifying `backend/` redeploy `backend`, and docs-only updates do not trigger redundant builds.
- **Non-Root Nginx Alignment:** `frontend/Containerfile` and `frontend/nginx.conf.template` run on port `8080` with `GID 0` permissions and `/tmp/nginx.pid` so OpenShift's restricted non-root UID runs without privilege escalation.
- **In-Cluster AI Assistance:** **OpenClaw** in the Developer Sandbox assisted with inspecting Pod logs, verifying Route/port alignment, and validating manifests.