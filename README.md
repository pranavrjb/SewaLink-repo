<div align="center">

# 🔗 SewaLink

### A full-stack local-services marketplace, containerized, shipped through CI/CD, and orchestrated on Kubernetes & AWS.

![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Manifests-326CE5?logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
![AWS ECR](https://img.shields.io/badge/AWS-ECR%20%7C%20ALB%20%7C%20ECS-FF9900?logo=amazonaws&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse_Proxy-009639?logo=nginx&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7.0-47A248?logo=mongodb&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)

</div>

---

## 📌 About

**SewaLink** connects customers with local service providers (plumbing, electrical, cleaning, HVAC, tutoring, healthcare and more). Users browse and book services, providers manage listings and bookings, and admins oversee the platform, with real-time notifications over WebSockets.

> This README focuses on the **DevOps and infrastructure** side of the project: how the app is containerized, built, delivered and deployed.

---

## 🛠️ DevOps Highlights

| Area | What was implemented |
|---|---|
| 🐳 **Containerization** | Multi-stage Dockerfiles for both the React frontend and Node.js backend on `node:20-alpine` |
| 🧩 **Orchestration (local)** | `docker-compose.yml` running frontend, backend and MongoDB with a persistent named volume |
| ☸️ **Kubernetes** | Deployments + NodePort Services for frontend and backend, laid out per-component under `k8s/` |
| 🚀 **CI/CD** | GitHub Actions pipeline that builds both images and pushes them to **Amazon ECR** on every push to `main` |
| ☁️ **AWS** | ECR for the image registry, Application Load Balancer (ALB) in `ap-southeast-1` in front of the API, ECS rollout steps prepared in the pipeline |
| 🌐 **Reverse proxy** | Nginx serves the SPA (with history-fallback routing) and proxies `/api/` to the backend ALB with forwarded headers |
| ❤️ **Health checks** | Backend exposes `/health`, ready for ALB target groups and Kubernetes probes |
| 🔐 **Secrets in CI** | AWS credentials, region and ECR repo URIs injected through GitHub Actions secrets |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U([👤 User Browser]) -->|HTTP :80| N

    subgraph FE["Frontend container"]
        N["Nginx<br/>serves React build<br/>proxies /api/"]
    end

    N -->|"/api/*"| ALB["AWS Application<br/>Load Balancer"]
    ALB --> BE

    subgraph BE["Backend container (Node 20)"]
        API["Express API :5000<br/>JWT · Helmet · Socket.IO"]
    end

    API --> DB[("MongoDB")]
    API -.->|media| C[(Cloudinary)]
```

### CI/CD Pipeline

```mermaid
flowchart LR
    A["git push<br/>to main"] --> B["GitHub Actions<br/>ubuntu-latest"]
    B --> C["Checkout"]
    C --> D["Configure AWS<br/>credentials"]
    D --> E["Login to<br/>Amazon ECR"]
    E --> F["Build & push<br/>frontend image"]
    F --> G["Build & push<br/>backend image"]
    G --> H["Amazon ECR"]
    H -.->|"ECS force-new-deployment<br/>(prepared in workflow)"| I["ECS Services"]
```

---

## 📁 DevOps-Related Structure

```
SewaLink-repo/
├── .github/
│   └── workflows/
│       └── deploy.yml            # CI/CD: build + push images to ECR
├── backend/
│   ├── dockerfile                # Multi-stage Node.js image
│   └── server.js                 # Exposes /health, binds 0.0.0.0:5000
├── frontend/
│   ├── Dockerfile                # Multi-stage: Vite build → Nginx
│   ├── default.conf              # Nginx SPA routing + /api reverse proxy
│   └── .dockerignore
├── k8s/
│   ├── backend/                  # Deployment + NodePort Service
│   ├── frontend/                 # Deployment + NodePort Service
│   └── database/                 # StatefulSet + Service (scaffolded)
└── docker-compose.yml            # Local multi-container environment
```

---

## 🐳 Docker

### Frontend: build, then serve with Nginx

The frontend uses a **two-stage build**. Stage one compiles the Vite/React app with `npm ci` for reproducible installs; stage two copies only the static `dist/` output into a lightweight `nginx:alpine` image. No Node toolchain or source code ships to production.

```dockerfile
FROM node:20-alpine AS build-frontend   # build stage
...
FROM nginx:alpine                        # runtime stage (static files only)
COPY --from=build-frontend /app/dist /usr/share/nginx/html
```

### Backend: slim Node.js runtime

The backend image also uses a multi-stage build on `node:20-alpine`, installing dependencies with `npm ci` and exposing port `5000`.

### Build context hygiene

A `.dockerignore` keeps `node_modules`, `dist`, `.git` and `.env` out of the build context, which gives faster builds, smaller layers and no accidental secret leakage.

---

## 🧩 Docker Compose (Local Stack)

Spin up the whole platform with one command:

```bash
docker compose up --build
```

| Service | Container | Port | Notes |
|---|---|---|---|
| `frontend` | `frontend` | `80` | Nginx + React build |
| `backend` | `backend` | `5000` | Express API + Socket.IO |
| `mongo` | `mongo` | `27018 → 27017` | MongoDB 7.0, data persisted in `mongo_data` volume |

All services use `restart: always` and a dependency order (`mongo → backend → frontend`).

> 💡 Provide `MONGO_URI` and `JWT_SECRET` via a local `.env` file or your shell. Never commit real credentials.

---

## ☸️ Kubernetes

Manifests are organized per component under `k8s/`:

| Component | Resource | Exposure |
|---|---|---|
| Backend | `Deployment` (`sewalink-backend-deployment`) + `Service` | NodePort **30005** → container `5000` |
| Frontend | `Deployment` (`sewalink-frontend-deployment`) + `Service` | NodePort **30006** → container `80` |
| Database | `StatefulSet` + `Service` | Scaffolded for in-cluster MongoDB |

Images are pulled from Docker Hub (`pranavrjb12/sewalink-backend:v1`, `pranavrjb12/sewalink-frontend:v1`).

### Deploy to a local cluster (Minikube / kind)

```bash
kubectl apply -f k8s/backend/
kubectl apply -f k8s/frontend/

kubectl get pods,svc
minikube service sewalink-frontend-service --url   # if using Minikube
```

---

## 🚀 CI/CD with GitHub Actions

Workflow: [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). It triggers on every push to `main`.

**Pipeline stages**

1. **Checkout** the source
2. **Authenticate to AWS** using `aws-actions/configure-aws-credentials`
3. **Log in to Amazon ECR**
4. **Build, tag and push** the frontend image
5. **Build, tag and push** the backend image
6. **ECS redeploy** via `aws ecs update-service --force-new-deployment` (written and ready to enable)

**Required repository secrets**

| Secret | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS auth |
| `AWS_SECRET_ACCESS_KEY` | AWS auth |
| `AWS_REGION` | Target region |
| `ECR_FRONTEND_REPO` | Frontend ECR repository URI |
| `ECR_BACKEND_REPO` | Backend ECR repository URI |
| `ECS_CLUSTER`, `ECS_FRONTEND_SERVICE`, `ECS_BACKEND_SERVICE` | For the ECS rollout step |

---

## ☁️ AWS Deployment

- **Amazon ECR**: private registries for frontend and backend images
- **Application Load Balancer** (`ap-southeast-1`): fronts the backend API; Nginx forwards `/api/` traffic to it
- **Amazon ECS**: service update commands are prepared in the pipeline for rolling out new image versions
- **AWS CLI v2** is used for registry and service operations

---

## 🌐 Nginx Reverse Proxy

`frontend/default.conf` handles two jobs in a single container:

```nginx
location /      { try_files $uri /index.html; }      # SPA client-side routing
location /api/  { proxy_pass <backend ALB>; ... }    # API reverse proxy
```

Forwarded headers (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`) are set so the backend sees real client information.

---

## ❤️ Observability Hooks

- `GET /health` returns `{"status":"ok"}`, which can be used for **ALB target group health checks**, **Kubernetes liveness/readiness probes** and uptime monitors
- Structured connection and lifecycle logging for MongoDB and Socket.IO events, ready to ship to CloudWatch or a log aggregator

---

## 🧰 Application Stack

| Layer | Tech |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query |
| Backend | Node.js 20, Express, Mongoose, JWT, Helmet, express-rate-limit, Socket.IO |
| Database | MongoDB 7 |
| Media | Cloudinary |

**Core features:** authentication & role-based access (user / provider / admin), service catalog with search and categories, booking lifecycle, reviews & ratings, real-time notifications, and an admin dashboard with analytics.

---

## ▶️ Getting Started

```bash
# 1. Clone
git clone https://github.com/pranavrjb/SewaLink-repo.git
cd SewaLink-repo

# 2. Configure environment (backend)
cat > backend/.env <<'EOF'
PORT=5000
MONGO_URI=<your-mongodb-connection-string>
JWT_SECRET=<a-long-random-secret>
FRONTEND_URL=http://localhost
EOF

# 3. Run everything
docker compose up --build
```

- Frontend: http://localhost
- API: http://localhost:5000
- Health: http://localhost:5000/health

**Without Docker** (dev mode):

```bash
cd backend  && npm ci && npm run dev     # API on :5000
cd frontend && npm ci && npm run dev     # UI on :8080 (proxies /api to :5000)
```

---

## 🗺️ DevOps Roadmap

- [ ] Enable the ECS `update-service` steps for fully automated rollouts
- [ ] Tag images with the commit SHA instead of only `latest`
- [ ] Add lint/test and image-scan stages before the push step
- [ ] Move all credentials to Kubernetes Secrets / AWS Secrets Manager
- [ ] Add liveness/readiness probes and resource limits to Kubernetes Deployments
- [ ] Complete the MongoDB `StatefulSet` with a PersistentVolumeClaim
- [ ] Add an Ingress controller with TLS
- [ ] Infrastructure as Code with Terraform
- [ ] Monitoring with Prometheus + Grafana

---

## 👤 Author

**Pranav**, [@pranavrjb](https://github.com/pranavrjb)

---

<div align="center">

⭐ If you found this useful, consider starring the repo!

</div>
