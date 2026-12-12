# CloudOps Sentinel — GitOps Repository

This repository contains the Kubernetes desired state and monitoring configuration for CloudOps Sentinel. It is the deployment source of truth consumed by Argo CD.

The application source and CI workflow live in the [main repository](https://github.com/Dilsh4n/CloudOps-Sentinel). The AWS infrastructure foundation lives in the [infrastructure repository](https://github.com/Dilsh4n/CloudOps-Sentinel-infra).

> **Current environment:** The manifests have been applied to a local K3s cluster running in a Fedora Server VM. Argo CD automated sync and self-heal are enabled. The AWS deployment is not yet provisioned.

## Responsibilities

- Define the CloudOps Sentinel API Deployment and Service.
- Bootstrap Argo CD `Application` resources for the API, Prometheus, Grafana, dashboards, and alert rules.
- Install Prometheus and Grafana using their upstream Helm charts with repository-managed values.
- Store Grafana dashboards and alert rules as files in Git.
- Use Kustomize ConfigMap generators to package dashboard JSON and alert provisioning YAML.
- Allow Argo CD to reconcile the cluster to the configuration stored on the `main` branch.

This repository does not currently contain a separate GitHub Actions CI workflow. The application repository's workflow updates the application image digest here after a successful main-branch image publication.

## Delivery and deployment flow

```mermaid
flowchart TD
    DEV[Developer changes application code] --> PR[Pull request to application main]
    PR --> CI[Application GitHub Actions]
    CI --> GATE{Quality, compatibility, container and gate pass?}
    GATE -->|No| FIX[Fix the change; no image is published]
    FIX --> PR
    GATE -->|Yes| MERGE[Merge to application main]
    MERGE --> BUILD[Build and push image to GHCR]
    BUILD --> DIGEST[Capture image digest]
    DIGEST --> BOT[Automation updates apps/sentinel-api/deployment.yaml]
    BOT --> COMMIT[Bot commits and pushes to GitOps main]
    COMMIT --> ARGO[Argo CD detects Git change]
    ARGO --> SYNC[Argo CD syncs desired state]
    SYNC --> ROLL[Deployment performs rolling update]
    ROLL --> READY[Readiness and liveness probes check /health]
```

The key separation is:

1. The application repository validates and packages software.
2. GHCR stores the published container image.
3. This repository declares which image digest and Kubernetes configuration should be running.
4. Argo CD reconciles the cluster from the GitOps repository.

## Application repository CI: exact workflow

The pipeline is defined in [`CloudOps-Sentinel/.github/workflows/ci.yaml`](https://github.com/Dilsh4n/CloudOps-Sentinel/blob/main/.github/workflows/ci.yaml). The workflow runs for:

- `pull_request` targeting `main`.
- `push` to `main`.

It uses Python `3.14`. The main quality and container jobs run on `ubuntu-24.04`. The compatibility matrix runs on `ubuntu-22.04` and `ubuntu-24.04`.

### Job sequence

| Job | Runs when | What it does | Required result |
|---|---|---|---|
| `quality` | PR and push to `main` | Installs `requirements-pinned.txt` and runs `scripts/check_ci.sh`. | `success` |
| `Compatibility` | PR and push to `main` | Runs pytest on Ubuntu 22.04 and 24.04; uploads a JUnit XML report from each matrix job. | Both matrix entries must succeed. |
| `container` | After `quality` and compatibility | Builds the Docker image locally, starts it, and retries `GET /health` until it succeeds or the retry window expires. | `success` |
| `gate` | After all three validation jobs | Evaluates each upstream job result and exits non-zero if any result is not `success`. | `success` |
| `publish` | Push to `main` only, after `gate` | Authenticates to GHCR, builds the production image for `linux/amd64`, pushes tags, and exports the image digest. | `success` before GitOps update can run. |
| `update-gitops` | Push to `main` only, after `publish` | Checks out this repository, validates the digest, updates the API Deployment image, and commits/pushes the change to GitOps `main`. | `success` for automated deployment handoff. |

### Detailed validation checks

The `quality` job runs `bash scripts/check_ci.sh`. That script uses `set -euo pipefail` and performs the following checks in order:

| Check | Command | What must pass |
|---|---|---|
| Bash syntax | `bash -n scripts/*.sh` | Every shell script parses successfully. |
| Python compilation | `python -m compileall -q app scripts` | The application and operational scripts compile without syntax errors. |
| Linting | `python -m ruff check app scripts tests` | Ruff reports no lint violations. |
| Automated tests | `python -m pytest -q` | All pytest tests pass. |

The compatibility matrix independently runs `python -m pytest -q --junitxml=reports/pytest.xml` on Ubuntu 22.04 and 24.04. The report upload uses `if: always()` and a seven-day retention period, so a test report can still be inspected after a failed test job.

The container validation job depends on both the quality job and the complete compatibility matrix. It:

1. Sets up Docker Buildx.
2. Builds the Dockerfile with `push: false` and loads the image into the local Docker daemon.
3. Starts the container with port `127.0.0.1:8000` mapped to container port `8000`.
4. Polls `http://127.0.0.1:8000/health` for up to 20 attempts, sleeping two seconds between attempts.
5. Prints container logs on failure and always removes the temporary container.

The final `gate` job uses `if: always()` so it can evaluate upstream results even when an earlier job fails. It explicitly checks that `quality`, `compatibility`, and `container` each have a result of `success`. A skipped, cancelled, or failed upstream job causes the gate to fail.

### What must pass before a pull request is merge-ready?

For the workflow to report a successful PR validation:

- Bash syntax validation must pass.
- Python compilation must pass.
- Ruff linting must pass.
- The complete pytest suite must pass in the primary quality job.
- The pytest suite must pass on both Ubuntu matrix runners.
- The Docker image must build successfully.
- The temporary container must start and answer `/health` successfully.
- The final CI Gate must report success.

**Important distinction:** a successful workflow creates green status checks, but the workflow YAML does not itself configure GitHub branch protection. To make these checks mandatory for merging, configure a branch protection rule or repository ruleset for `main` that requires pull requests and the final CI Gate status check. The actual merge restrictions depend on the repository's GitHub settings.

The `publish` and `update-gitops` jobs do not run for a `pull_request` event. A PR does not publish an image and does not change the deployment manifest.

### What happens after the pull request is merged?

A merge that updates the application repository's `main` branch creates a `push` event. The workflow runs its validation pipeline again for that push. Only if the final CI Gate succeeds does publication proceed.

The `publish` job:

- Logs in to `ghcr.io` using the workflow's `GITHUB_TOKEN` with `packages: write` permission.
- Builds for `linux/amd64`.
- Publishes the `latest` tag and a commit-SHA tag (generated by `docker/metadata-action`).
- Captures the immutable SHA-256 digest from the build-and-push action.
- Exposes the digest as the `image_digest` job output.

The deployable artifact is the GHCR image. The image built during the PR container-validation job is only a local CI image; it is not pushed. The JUnit XML files are diagnostic workflow artifacts and are retained for seven days; they are not deployable application artifacts.

### GitOps update automation

After image publication, `update-gitops` checks out `Dilsh4n/cloudops-sentinel-gitops` at `main` using the `GITOPS_REPO_TOKEN` Actions secret. A Python step validates the digest against the expected `sha256:` plus 64 lowercase hexadecimal characters format. It then updates the single container image reference in:

```text
apps/sentinel-api/deployment.yaml
```

The deployment image is set to the digest-pinned form:

```text
ghcr.io/dilsh4n/cloudops-sentinel@sha256:<published-digest>
```

The workflow configures the GitHub Actions bot identity, commits the manifest change using a message similar to `deploy: sentinel-api <application-commit>`, and pushes the commit directly to GitOps `main`.

**Current workflow limitation:** the automated GitOps update is a direct bot push to `main`; it does not create a GitOps pull request. Therefore, the application PR goes through the application CI gate, but the automated manifest update does not currently pass through a separate GitOps PR review/check gate. A future improvement is to open a GitOps PR, validate the manifest, and merge it only after GitOps-specific checks pass.

### Required GitHub configuration

| Setting | Purpose |
|---|---|
| `GITOPS_REPO_TOKEN` | Actions secret used by the application workflow to write the deployment digest update to the GitOps repository. Use a narrowly scoped token with access only to the required repository and Contents read/write permission. |
| `GITHUB_TOKEN` | Automatically provided workflow token used for GHCR authentication. The publish job grants `packages: write`; other jobs use restricted permissions. |
| Main branch ruleset | Recommended: require pull requests and the final CI Gate status check before merging application changes. |

Do not store registry credentials or personal access tokens in repository files. Do not print secrets to workflow logs. Review token scope and expiry periodically.

## Argo CD application model

Argo CD is installed in the Kubernetes cluster. The manifests under `bootstrap/argocd/` define the Argo CD `Application` resources that connect the Git repository or Helm chart repositories to their destinations in the cluster.

The first-time bootstrap requires the Argo CD CRDs and controllers to be installed. The CloudOps namespace is created from the namespace manifest; the monitoring Applications use `CreateNamespace=true` where configured.

```bash
kubectl apply -f bootstrap/namespaces/cloudops.yaml
kubectl apply -f bootstrap/argocd/
```

These commands apply the project namespace and the Application objects; they do not install Argo CD itself. Argo CD must already be installed and available in the cluster.

### Argo CD Applications

| Application | Source | Destination | Sync behavior |
|---|---|---|---|
| `sentinal-api` | This Git repository, `apps/sentinel-api` on `main` | `cloudops` namespace | Automated sync enabled; self-heal enabled; pruning disabled; empty sync disallowed. |
| `prometheus` | Prometheus Community Helm repository, chart `prometheus` version `29.47.2` | `monitoring` namespace | Automated sync and self-heal enabled; pruning disabled; namespace creation enabled. |
| `grafana` | Grafana Community Helm repository, chart `grafana` version `14.4.1` | `monitoring` namespace | Automated sync and self-heal enabled; pruning enabled; namespace creation enabled. |
| `grafana-dashboards` | This Git repository, `monitoring/grafana-dashboards` | `monitoring` namespace | Automated sync, self-heal, and pruning enabled. |
| `grafana-alerts` | This Git repository, `monitoring/grafana-alerts` | `monitoring` namespace | Automated sync, self-heal, and pruning enabled. |

`selfHeal` allows Argo CD to correct supported live-resource drift. `prune` controls whether resources removed from Git are deleted from the cluster. The API and Prometheus Applications currently have pruning disabled; Grafana and the dashboard/alert Applications have pruning enabled.

## Kubernetes application resources

The API manifests are under `apps/sentinel-api/`:

- `deployment.yaml` defines a one-replica Deployment named `sentinal-api` in the `cloudops` namespace.
- The Deployment uses a RollingUpdate strategy with `maxSurge: 1` and `maxUnavailable: 0`, a five-second minimum readiness period, a 120-second progress deadline, and a three-revision history limit.
- The container image is pinned to a GHCR digest. The workflow updates this field after publishing an image.
- The container exposes port `8000` and has CPU/memory requests and limits.
- Readiness and liveness probes call `/health`.
- `service.yaml` defines a ClusterIP Service on port `80` targeting port `8000` and includes Prometheus scrape annotations for `/metrics`.

There is no Ingress or public LoadBalancer Service in the current manifests. The API is cluster-internal in the current local deployment.

## Prometheus configuration

Prometheus is installed from the Prometheus Community Helm chart. The current chart values configure:

| Setting | Value |
|---|---|
| Scrape interval | `30s` |
| Data retention | `24h` |
| Retention size | `1GB` |
| Persistent volume | Enabled, `2Gi` |
| Service type | `ClusterIP` |
| CPU request / limit | `150m` / `600m` |
| Memory request / limit | `256Mi` / `768Mi` |
| Node Exporter | Enabled |
| Alertmanager | Disabled |
| Pushgateway | Disabled |
| kube-state-metrics | Disabled |

Node Exporter exposes host-level metrics for the Kubernetes node. The API Service annotations advertise the application's `/metrics` endpoint for scraping.

## Grafana provisioning through GitOps

Grafana is installed from the Grafana Community Helm chart. It uses the Prometheus server as its default data source:

```text
http://prometheus-server.monitoring.svc.cluster.local:80
```

Grafana persistence is enabled with a `2Gi` PVC using the `local-path` StorageClass. The chart is configured to read its administrator credentials from an existing Kubernetes Secret named `grafana-admin-credentials`, using keys `admin-user` and `admin-password`. That Secret is a prerequisite and is intentionally not committed to this repository; it must be created securely in the `monitoring` namespace before Grafana can use it.

### Dashboard provisioning

Dashboard JSON files are stored in:

```text
monitoring/grafana-dashboards/
├── api-overview.json
├── linux-overview.json
└── kustomization.yaml
```

The Kustomize file uses `configMapGenerator` to create ConfigMaps from the JSON files. `generatorOptions.disableNameSuffixHash: true` keeps the ConfigMap names stable. A `grafana_dashboard: "1"` label identifies the generated ConfigMaps to the Grafana dashboard sidecar.

The Grafana chart configures the dashboard sidecar to:

- Watch ConfigMaps labelled `grafana_dashboard=1`.
- Search the `monitoring` namespace.
- Disallow UI updates through the provisioned dashboard provider (`allowUiUpdates: false`).

When a dashboard JSON change is committed and Argo CD syncs it, Kustomize rebuilds the ConfigMap. The sidecar detects the labelled ConfigMap and provisions the dashboard into Grafana. The JSON in Git remains the source of truth.

Current dashboards:

| Dashboard | Panels / signals |
|---|---|
| Linux overview | Memory use, CPU use, network receive/transmit rate for the configured interface, host uptime, and root filesystem use. |
| API overview | HTTP requests per second, HTTP 5xx error percentage, p95 request latency, and requests grouped by API route. |

### Alert-rule provisioning

Alert definitions are stored in:

```text
monitoring/grafana-alerts/alerts.yaml
monitoring/grafana-alerts/kustomization.yaml
```

Kustomize creates a ConfigMap from `alerts.yaml` and adds the `grafana_alert: "1"` label. The Grafana chart's alert sidecar watches ConfigMaps with that label in the `monitoring` namespace. When Argo CD updates the ConfigMap, the sidecar loads the Grafana-managed alert provisioning file.

Current alert rules are:

| Rule | PromQL signal | Threshold | Pending duration | Severity |
|---|---|---:|---:|---|
| High CPU | CPU utilization derived from `node_cpu_seconds_total` idle rate | Greater than 85% | 5 minutes | Warning |
| High memory | Used memory derived from `node_memory_MemAvailable_bytes` and `node_memory_MemTotal_bytes` | Greater than 90% | 5 minutes | Warning |
| Root disk high | Root filesystem usage derived from `node_filesystem_avail_bytes` and `node_filesystem_size_bytes` | Greater than 85% | 5 minutes | Warning |

The rules are evaluated at a 30-second interval. The current configuration sets no-data and execution-error states explicitly. These are Grafana-managed alert rules; the Prometheus Helm configuration has `alertmanager.enabled: false`. The repository does not yet configure a real external contact point/notification destination (the current notification receiver reference is `empty`), so provisioning a rule should not be confused with completing end-to-end alert delivery.

## Repository structure

```text
cloudops-sentinel-gitops/
├── apps/
│   └── sentinel-api/
│       ├── deployment.yaml
│       └── service.yaml
├── bootstrap/
│   ├── argocd/
│   │   ├── grafana-alerts.yaml
│   │   ├── grafana-dashboard.yaml
│   │   ├── grafana.yaml
│   │   ├── prometheus.yaml
│   │   └── sentinel-api.yaml
│   └── namespaces/
│       └── cloudops.yaml
└── monitoring/
    ├── grafana-alerts/
    │   ├── alerts.yaml
    │   └── kustomization.yaml
    └── grafana-dashboards/
        ├── api-overview.json
        ├── linux-overview.json
        └── kustomization.yaml
```

## Operational commands

### Check Kubernetes resources

```bash
kubectl get applications -n argocd
kubectl get pods -n cloudops
kubectl get deployment,service -n cloudops
kubectl get pods -n monitoring
kubectl get pvc -n monitoring
```

### Inspect provisioned ConfigMaps

```bash
kubectl get configmaps -n monitoring -l grafana_dashboard="1"
kubectl get configmaps -n monitoring -l grafana_alert="1"
```

### Inspect Argo CD reconciliation

```bash
argocd app get sentinal-api
argocd app get prometheus
argocd app get grafana
argocd app get grafana-dashboards
argocd app get grafana-alerts
```

To inspect controller logs:

```bash
kubectl logs -n argocd deployment/argocd-application-controller
```

To inspect Grafana sidecars, first list the Grafana pods and containers, then select the dashboard or alert sidecar container:

```bash
kubectl get pods -n monitoring
kubectl describe pod -n monitoring <grafana-pod-name>
```

## Making changes safely

### Update the application image

Do not normally edit the image digest manually. Push an application change through the main repository's PR workflow. After a successful merge and main-branch publication, the workflow updates `apps/sentinel-api/deployment.yaml` with the published digest.

### Update a dashboard

1. Edit the relevant JSON file in `monitoring/grafana-dashboards/`.
2. Keep the filename listed under `configMapGenerator.files` in `kustomization.yaml`.
3. Validate the JSON locally (for example, with `python -m json.tool <file>`).
4. Commit and push the change to GitOps `main` using the current repository workflow.
5. Confirm that the Argo CD Application is Synced/Healthy and the Grafana dashboard sidecar has loaded the ConfigMap.

### Update an alert rule

1. Edit `monitoring/grafana-alerts/alerts.yaml` using Grafana file provisioning format.
2. Preserve the `grafana_alert: "1"` label generated by Kustomize.
3. Review the PromQL expression, threshold, pending duration, labels, and no-data/error behavior.
4. Commit the change and confirm Argo CD reconciliation and sidecar provisioning.
5. Separately verify contact-point and notification-policy configuration before expecting an external notification.

## Current limitations and planned improvements

- Add a GitOps-specific PR workflow that validates YAML, Kustomize output, Kubernetes schemas, and policy/security constraints.
- Change the application workflow's GitOps update from a direct push to a bot-created pull request with review and merge protection.
- Configure `main` branch protection/rulesets for both repositories.
- Add a real Grafana contact point and notification policy, or choose and deploy an Alertmanager-based notification architecture.
- Add secret provisioning through a suitable secret manager or external-secret workflow; the Grafana admin Secret is currently a separately managed prerequisite.
- Add TLS, ingress, and access-control configuration when the cluster is exposed outside the local lab.
- Expand Node Exporter coverage and implement the planned Python host agent/fleet model for external Linux servers.
- Review `prune` policies and resource deletion behavior before applying the manifests to a production cluster.
- Add environment overlays or separate Argo CD Applications for dev/staging/prod when more than one cluster/environment is introduced.

## Security and operations notes

- Store `GITOPS_REPO_TOKEN` as an Actions secret and scope it to the GitOps repository with only the permissions needed to update the deployment manifest.
- Do not commit Kubernetes Secret values, personal access tokens, AWS credentials, kubeconfigs, or Terraform state.
- Review workflow logs and remove any debugging that could print credential material; secret masking is not a substitute for avoiding secret output.
- Use digest-pinned container images for repeatable deployment.
- Treat the GitOps `main` branch as the declarative source of truth. Manual cluster edits can be reverted by Argo CD self-heal.
- Understand the `prune` setting for each Application before deleting or renaming resources in Git.

## Related repositories

- [Application source and CI/CD](https://github.com/Dilsh4n/CloudOps-Sentinel)
- [Terraform infrastructure](https://github.com/Dilsh4n/CloudOps-Sentinel-infra)
