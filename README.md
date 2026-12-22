# GISFY Full-Stack Task Platform

Full-stack containerized platform built with:
- **Frontend:** React (Vite) served by Nginx on port `3000` (multi-stage Docker build)
- **Backend:** Node.js + Express REST API on port `5000` (multi-stage Docker build)
- **Database:** PostgreSQL `16-alpine` on port `5432` with persistent volume storage
- **Orchestration:** Kubernetes manifests (namespace, secret, PVC, services, rolling updates, readiness/liveness probes, NGINX Ingress)
- **CI/CD:** GitHub Actions workflow (`.github/workflows/ci-cd.yml`)

## Ports
| Service | Port |
| --- | --- |
| React Frontend (Nginx) | `3000` |
| Node.js Backend API | `5000` |
| PostgreSQL | `5432` |

## Run Locally with Docker Compose
```bash
cd fullstack-app
docker compose up --build
```
- Frontend: `http://localhost:3000`
- Backend health check: `http://localhost:5000/api/health`
- Tasks API: `http://localhost:5000/api/tasks`

## Deploy to Kubernetes
```bash
export ECR_REGISTRY=<account-id>.dkr.ecr.ap-south-1.amazonaws.com

kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/postgres-secret.yaml
kubectl apply -f k8s/postgres-pvc.yaml
kubectl apply -f k8s/postgres.yaml
envsubst < k8s/backend.yaml | kubectl apply -f -
envsubst < k8s/frontend.yaml | kubectl apply -f -
kubectl apply -f k8s/ingress.yaml

kubectl get pods,svc,pvc,ingress -n gisfy-app
```

## Notes
- Replace `POSTGRES_PASSWORD` in `k8s/postgres-secret.yaml` before deploying to production.
- Add `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in GitHub repository Secrets for `.github/workflows/ci-cd.yml`.
- Create ECR repositories `gisfy-backend` and `gisfy-frontend` (or update the workflow image names to match your existing ECR repo).
