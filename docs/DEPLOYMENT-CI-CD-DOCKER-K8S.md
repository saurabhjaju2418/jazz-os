# Deploy Jazz OS — plain English guide

## 1. Run it on your own computer with Docker
1. Install Docker Desktop.
2. In this repo folder run: `docker compose up --build`
3. Open http://localhost:8080

## 2. Run it on Kubernetes (local, free)
1. Install kind or minikube and kubectl.
2. Build the image: `docker build -t jazz-os:latest .`
3. Load it into kind: `kind load docker-image jazz-os:latest`
4. Apply: `kubectl apply -f k8s/`
5. Open: `kubectl port-forward svc/jazz-os 8080:80` then http://localhost:8080

## 3. Put it live on the internet (free)
- Frontend: Cloudflare Pages, connect this GitHub repo, output folder = repo root for the static preview.
- Backend (when added): Render free web service, Docker, health check `/actuator/health` or `/health`.
- Add this repo to the Cloudflare Workers and Pages GitHub App, or deployments will silently stay old.

## 4. CI/CD
- `ci-ready/ci.yml` is the ready workflow. Copy it once into `.github/workflows/ci.yml` in the GitHub web UI (the app cannot push workflow files), then every push runs build + checks.
- CD: Cloudflare Pages auto-deploys on push to `main` once connected.

## 5. Rollback
- Cloudflare Pages: Deployments tab, pick the previous deployment, Rollback.
- Kubernetes: `kubectl rollout undo deployment/jazz-os`

## 6. Verify checklist
- Page loads, glass UI visible, no console errors.
- Language picker and Dark/System/Day theme work.
- Gem selector tints the glass.
- Phone view: no sideways scrolling.
