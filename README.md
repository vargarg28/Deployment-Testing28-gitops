# OpenShift Deployment Testing

Small FastAPI app used to validate the GitHub Actions → Artifactory → Argo CD → OpenShift Emerald deployment path.

## Endpoints

- `/` – HTML page with a "Hello World" button
- `/health/live`, `/health/ready` (and `/healthz`) – probe endpoints (`{"status": "ok"}`)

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

## Repository layout

```text
app.py, templates/, requirements.txt   Application
Containerfile, .containerignore        Image build
gitops/charts/app/                     Helm chart (Deployment, Service, Route, NetworkPolicies, ConfigMap, Secret, SA, HPA)
gitops/deploy/{dev,test,prod}_values.yaml   Per-environment values
gitops/applications/argocd/            Argo CD Application manifests (dev/test/prod)
.github/workflows/                     build-and-push, secrets-scan, codeql, dependency-review
docs/deployment.md                     Deployment flow, network policy, platform-team checklist
```

## Deployment flow

```text
push to main → GitHub Actions: build → Trivy scan → push to Artifactory → bump gitops/deploy/dev_values.yaml
             → shared Argo CD syncs gitops/charts/app to be808f-dev
```

GitHub Actions never connects to the cluster. See [docs/deployment.md](docs/deployment.md) for details,
placeholders (`<ARTIFACTORY_REPO>`, `<ARGOCD_PROJECT>`, `<PROXY_HOST>`, `<PROXY_PORT>`) and what is still needed from the platform team.

## Validate the chart

```bash
helm lint gitops/charts/app -f gitops/deploy/dev_values.yaml
helm template hello-world-app gitops/charts/app -f gitops/deploy/dev_values.yaml
```
