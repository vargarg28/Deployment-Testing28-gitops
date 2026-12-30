# Deployment notes: OpenShift Emerald via Argo CD

## Flow

1. Push to `main` runs `.github/workflows/build-and-push.yml`: builds the image, Trivy scan (fails on fixable HIGH/CRITICAL), pushes `artifacts.developer.gov.bc.ca/<ARTIFACTORY_REPO>/hello-world-app:<short-sha>`.
2. The workflow commits the new tag to `gitops/deploy/dev_values.yaml` (git only; GitHub Actions cannot reach the cluster API).
3. Shared Argo CD syncs `gitops/charts/app` with `gitops/deploy/<env>_values.yaml` into `be808f-<env>`.
4. Test promotion: open a PR copying the validated tag into `test_values.yaml`.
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

Note: the Emerald skill says a Route with `dataclass-low` has no VIP. This chart omits the AVI annotation for `Low` (matching the working test deployment). If a `Low` route does not respond, switch `dataClass` to `Medium`.

Defaults: requests 50m/64Mi, limits 200m/128Mi, probes `GET /healthz` on 8080, Route edge TLS with HTTP→HTTPS redirect.

## GitHub configuration needed

- Secrets: `ARTIFACTORY_USERNAME`, `ARTIFACTORY_PASSWORD`
- Variable: `ARTIFACTORY_REPO` (value for `<ARTIFACTORY_REPO>`)
- Replace `<ARTIFACTORY_REPO>` in `gitops/charts/app/values.yaml` and `<ARGOCD_PROJECT>` in `gitops/applications/argocd/*.yaml`.

## Still needed from the platform team

- [ ] Artifactory repository path and a service account (and whether an image pull secret is required in the cluster)
- [ ] Argo CD AppProject name (`<ARGOCD_PROJECT>`), permission for it to read this repo, destination namespaces be808f-dev/test/prod
- [ ] Forward proxy host(s) and port (`<PROXY_HOST>`, `<PROXY_PORT>`) and allowlist process
- [ ] Confirmation of the DataClass for this app and the matching AVI setting
- [ ] Route hostname conventions / DNS for test and prod
- [ ] Resource quota limits for test and prod
- [ ] Whether the repo may commit directly to `main` for the dev tag bump (branch protection) or a bot PR is required
- [ ] Prod sync/approval process
