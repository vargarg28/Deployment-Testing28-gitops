# OpenShift Deployment Testing

Small FastAPI app used to validate the GitHub Actions → Artifactory → Argo CD → OpenShift Emerald deployment path.

## Endpoints

- `/` – HTML page with a "Hello World" button
- `/healthz`, `/health/live`, `/health/ready` – probe endpoints (`{"status": "ok"}`)

## Run locally

```bash
pip install -r requirements.txt
uvicorn app:app --reload          # http://localhost:8000
```

## Container

```bash
podman build -f Containerfile -t hello-world-app .
podman run -p 8080:8080 hello-world-app    # http://localhost:8080
```

The image runs as a non-root user (UID 1001, group 0) on port 8080.

## Layout

```text
app.py, templates/, requirements.txt   Application
Containerfile, .containerignore        Image build
.github/workflows/build-and-push.yml   Build, Trivy scan, push to Artifactory (main only)
gitops/                                Helm chart, per-env values and Argo CD apps (to be moved to the tenant-gitops repo)
docs/deployment.md                     Deployment process and open items
```

See [docs/deployment.md](docs/deployment.md).
