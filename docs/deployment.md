# Deployment notes: OpenShift Emerald via Argo CD

## Flow

1. Push to `main` runs `.github/workflows/build-and-push.yml`: builds the image, Trivy scan (fails on fixable HIGH/CRITICAL), pushes `artifacts.developer.gov.bc.ca/<ARTIFACTORY_REPO>/hello-world-app:<short-sha>`.
2. The workflow commits the new tag to `gitops/deploy/dev_values.yaml` (git only; GitHub Actions cannot reach the cluster API).
3. Shared Argo CD syncs `gitops/charts/app` with `gitops/deploy/<env>_values.yaml` into `be808f-<env>`.
4. Test promotion: open a PR copying the validated tag into `test_values.yaml`, merge, then manually sync the test Application (manual sync is an ISB requirement for test and prod; only dev auto-syncs).
5. Prod: push a semver tag (e.g. `v1.0.0`). The workflow builds the image with that tag and opens a PR updating `prod_values.yaml`. A reviewer merges it, then syncs the prod Application (manual sync). Enable branch protection on `main` and the repo setting "Allow GitHub Actions to create and approve pull requests".

Deviation from the ISB template: the template uses `develop`/`test`/`main` branches with separate image tags per branch. This small app uses `main` for dev, a PR for test, and a semver tag for prod. The Datree check (`policy-enforcement.yaml`) renders all three environments on every PR.

Label note: the template's Datree policy expects `environment` of `dev|test|prod` (used here), while the `bc-gov-emerald` skill's Conftest gate expects `development|test|production`. Confirm with the platform team which applies.

## Platform constraints encoded in the chart

| Constraint | Chart handling |
|---|---|
| Default-deny ingress/egress (only DNS 5353, registry 5000, API 6443 allowed) | `networkpolicies.yaml`: ingress from `openshift-ingress` on 8080; optional egress to proxy |
| DataClass pod label required | `dataClass` value → pod label `DataClass` (default `Low`) |
| Non-Low routes need AVI annotation | Route gets `aviinfrasetting.ako.vmware.com/name: dataclass-<medium\|high>` automatically |
| No direct internet egress | Enable `networkPolicy.egressProxy` with `<PROXY_HOST>`/`<PROXY_PORT>`; app must use the proxy (e.g. `HTTPS_PROXY` via `config`) |
| Restricted SCC | Non-root, no privilege escalation, drop ALL caps, seccomp RuntimeDefault |
| Policy gate required labels (`bc-gov-emerald` skill) | Pod labels `owner`, `environment` (`dev`/`test`/`prod`, from the env values) and `Internet-Ingress: DENY`; set `owner` in `values.yaml` |
| Edge-terminated Routes need a frontend label or approval | Route carries `app.kubernetes.io/component: frontend` |

Note: the official Emerald guide (digital.gov.bc.ca, "Guide for Emerald teams", updated 2025-10-28) says a Route with no annotation defaults to Low with a private IP, and that `aviinfrasetting.ako.vmware.com/name` is only needed for `dataclass-medium|high|public`. This matches the chart (no annotation for `Low`) and your working test. The "`dataclass-low` has no VIP" remark in the template analysis and the `bc-gov-devops` skill (2026-02-23 observation) conflicts with it; if a `Low` route ever fails to respond, set `dataClass: Medium` in the values and the chart sets the label and the matching annotation together.

Defaults: requests 50m/64Mi, limits 200m/128Mi, probes `GET /health/live` and `/health/ready` on 8080 (`/healthz` is also served), `imagePullPolicy: Always`, pull secret `artifactory-pull-secret`, Route edge TLS with HTTP→HTTPS redirect.

Create the pull secret once per namespace (never commit it):

```
oc -n be808f-<env> create secret docker-registry artifactory-pull-secret \
  --docker-server=artifacts.developer.gov.bc.ca \
  --docker-username=<ARTIFACTORY_USERNAME> --docker-password=<ARTIFACTORY_PASSWORD>
```

Not implemented (not needed for this small app): the `ag-helm` library chart, PriorityClass (Polaris check), Vault/External Secrets (the chart's Secret is optional and shape-only), the Copilot review workflow.

## GitHub configuration needed

- Secrets: `ARTIFACTORY_USERNAME`, `ARTIFACTORY_PASSWORD`
- Variable: `ARTIFACTORY_REPO` (value for `<ARTIFACTORY_REPO>`)
- Replace `<ARTIFACTORY_REPO>` in `gitops/charts/app/values.yaml` and `<ARGOCD_PROJECT>` in `gitops/applications/argocd/*.yaml`.

## Still needed from the platform team

- [ ] Artifactory repository path and a service account (approval via `#devops-artifactory`, `docker-local` repo created, service account added as Developer); the pull secret above must exist in each namespace
- [ ] Argo CD AppProject name (`<ARGOCD_PROJECT>`), permission for it to read this repo, destination namespaces be808f-dev/test/prod
- [ ] Forward proxy: the official guide documents the proxy URL, port 8080 and two proxy IPs, and says most pods inherit proxy settings automatically. Fill `<PROXY_HOST>`/`<PROXY_PORT>` from that guide only if the app needs egress; new destinations are requested in the Teams channel OpenShift-howto-emerald (FQDN only, up to a week)
- [ ] Confirmation of the DataClass for this app and the matching AVI setting
- [ ] Route hostname conventions / DNS for test and prod
- [ ] Resource quota limits for test and prod
- [ ] Whether the repo may commit directly to `main` for the dev tag bump (branch protection) or a bot PR is required
- [ ] Prod sync/approval process
