# Deployment notes: OpenShift Emerald via Argo CD

This is the minimum needed to run on Emerald. Extra checks (CodeQL, dependency review, secret scanning, Datree, Helm CI, Dependabot) and automated tag bumps / prod PRs were removed on purpose and can be added back over time.

## Process

1. **Platform setup (one time)**
   - Create a `GitOpsTeam` in `be808f-tools` (needs someone with tools access). The operator creates `bcgov-c/tenant-gitops-be808f` and the Argo CD projects `be808f` and `be808f-nonprod`.
   - Create an `ArtifactoryProject`, a Docker repo, and an `ArtifactoryServiceAccount` in each namespace the pods run in (Archeobot creates the pull secret there). Add the service account to the Artifactory project as Developer.
2. **App repo**: push to `main` runs `.github/workflows/build-and-push.yml` (build, Trivy scan, push to `artifacts.developer.gov.bc.ca/<ARTIFACTORY_REPO>/hello-world-app:<short-sha>`). It never touches the cluster.
3. **Gitops repo**: copy `gitops/` into `tenant-gitops-be808f` (Argo CD can only read that repo). Set `image.tag` in `deploy/<env>_values.yaml` to the pushed tag by hand (automation can come later).
4. **Argo CD** syncs the chart into `be808f-<env>`. Dev auto-syncs; test and prod are manual. Argo CD polls every 3 minutes (no webhook on Emerald).

## Platform constraints encoded in the chart

| Constraint | Chart handling |
|---|---|
| Default-deny ingress/egress | `networkpolicies.yaml`: ingress from `openshift-ingress` on 8080; optional egress to proxy |
| DataClass pod label required | `dataClass` value → pod label `DataClass` (default `Low`) |
| Non-Low routes need AVI annotation | Route gets `aviinfrasetting.ako.vmware.com/name: dataclass-<medium\|high>` automatically; none for Low (guide: default is Low) |
| No direct internet egress | `networkPolicy.egressProxy` with `<PROXY_HOST>`/`<PROXY_PORT>` (guide: `swpxkam.gov.bc.ca`, 8080); off by default since the app makes no outbound calls |
| Restricted SCC | Non-root, no privilege escalation, drop ALL caps, seccomp RuntimeDefault |

Defaults: requests 50m/64Mi, limits 200m/128Mi, probes `/health/live` and `/health/ready` on 8080, `imagePullPolicy: Always`, Route edge TLS with HTTP→HTTPS redirect.

## Values to fill in

- GitHub secrets `ARTIFACTORY_USERNAME`, `ARTIFACTORY_PASSWORD`; variable `ARTIFACTORY_REPO`
- `image.repository` (`<ARTIFACTORY_REPO>`) and `owner: REPLACE_ME` in `gitops/charts/app/values.yaml`
- `pullSecrets` in `values.yaml`: the name of the secret Archeobot creates
- `project: be808f` and the Application namespace in `gitops/applications/argocd/*.yaml`; repo URL becomes the tenant-gitops repo

## Still to confirm with the platform team

- [ ] `owner` and `environment` label values and whether any policy check applies
- [ ] DataClass for this app
- [ ] Whether `artifacts.developer.gov.bc.ca` is reachable from the namespace without proxy changes
- [ ] Route hostname conventions for test and prod; quotas for test and prod
- [ ] Prod sync/approval process
