# KubePulse Insights

**Operational visibility for Kubernetes health, workload costs, and resource
efficiency.**

KubePulse Insights is a Go service that gathers information from a Kubernetes
cluster and turns it into health reports, cost estimates, optimization
recommendations, and time-series alerts. Run it as a command-line report or as
a continuously running service with a JSON API and Prometheus metrics.

It is designed to complement `kubectl` and your monitoring stack—not replace
them. The project has no built-in web dashboard. Its reports and API provide
the data; use PowerShell, scripts, Prometheus, or Grafana to inspect and
visualize it.

## What it helps you answer

- **Is the cluster healthy?** Review node readiness, pod failures and restarts,
  stuck workloads, selected control-plane and network checks, and resource
  usage.
- **Where are resources going?** See estimated costs for nodes, running pods,
  and namespaces using configured pricing.
- **What should we investigate?** Find workloads that appear idle or
  over-provisioned, and optionally include network and storage signals.
- **What changed?** Record periodic snapshots and flag significant harmful
  changes; optionally publish anomaly events to RabbitMQ.
- **What did AWS charge?** With the optional AWS billing integration, compare
  actual AWS charges with the sampled cost of the nodes currently running.

## Capabilities

### Cluster health

Health reports cover:

- Node readiness and memory, disk, PID, and network pressure conditions.
- Pod phases, recent restarts, CrashLoopBackOff, and pods that have remained
  unable to start.
- Best-effort checks of the API server, common control-plane components,
  CoreDNS, CNI pods, service endpoints, and ingress controllers.
- Cluster CPU and memory usage when the Kubernetes Metrics Server is
  available.
- A heuristic health score from 0 to 100, issues, and suggested next steps.

Node and pod list failures stop report generation. Other checks are
best-effort: a failure is recorded in `checkErrors` while the remaining report
is produced. Storage utilization is not currently calculated by the cluster
health report.

### Cost estimates

The cost report presents estimates for nodes, running pods, and namespaces.
Pricing can come from AWS, Azure, GCP, or a static configuration.

**Estimates are not invoices.** Pod estimates are primarily based on resource
requests. Storage uses simplifying assumptions, and namespace totals are an
allocation estimate—not a charge supplied by the cloud provider. The current
cost report does not calculate network-transfer charges.

For actual AWS charge data, see [AWS billing reports](#optional-aws-billing).

### Resource optimization

The optimizer compares observed usage with Kubernetes resource requests and
limits. It can report idle or over-provisioned containers, pods, namespaces,
and nodes. If Prometheus provides the required metrics, it can also flag low
pod network throughput and under-used PVCs.

Recommendations do not resize workloads automatically. Cleanup suggestions
cover unreferenced ConfigMaps and old completed or failed pods. Cleanup is a
dry run by default; see [Cleanup safety](#cleanup-safety) before enabling
deletion.

### Anomalies and history

Each monitoring cycle records a snapshot of cluster health, CPU and memory
usage, node and pod counts, failed pods, crash loops, and API server latency.
A Z-score detector looks for significant changes in the harmful direction.

Snapshots use an in-memory ring buffer by default and are lost when the
process exits. PostgreSQL can be enabled for persistent metric history.
RabbitMQ publishing is optional; without a broker, anomaly events are logged.

### Reports, API, and metrics

Reports are available as **text, JSON, or HTML**. In continuous mode, the
service also exposes JSON endpoints and a Prometheus scrape endpoint. There is
no user interface bundled with the application.

## Architecture

```mermaid
flowchart LR
    K["Kubernetes API"] --> C["Collect health and workload data"]
    M["Metrics Server"] --> C
    P["Pricing providers"] --> E["Estimate costs"]
    C --> E
    C --> H["Health reports"]
    E --> R["Reports: text, JSON, HTML"]
    C --> S["Metric snapshots"]
    S --> A["Z-score anomaly detection"]
    A --> Q["RabbitMQ or application logs"]
    C --> O["Optimization analysis"]
    PM["Prometheus (optional)"] --> O
    C --> API["HTTP API and Prometheus metrics"]
    AWS["AWS Cost Explorer (optional)"] --> B["Actual AWS billing"]
    B --> DB["PostgreSQL"]
    S -. optional persistence .-> DB
```

The default pricing configuration is
[`configs/pricing-config.json`](configs/pricing-config.json). The executable
defaults to an in-memory time-series store; set `DATABASE_URL` to enable
PostgreSQL storage.

## Quick start

### Requirements

- Go 1.24 or later to build from source.
- Access to a Kubernetes cluster through in-cluster credentials or a
  kubeconfig file.
- Read access to the Kubernetes resources being checked.
- Metrics Server for live CPU and memory data and most optimizer checks.

PostgreSQL, RabbitMQ, Prometheus, and cloud pricing credentials are only needed
for their corresponding optional features.

### Build

```bash
go mod download
go build -o k8s-monitor ./cmd
```

On Windows PowerShell:

```powershell
go build -o k8s-monitor.exe .\cmd
```

The program tries in-cluster credentials first. When running locally, it
defaults to `~/.kube/config`; select another file with `--kubeconfig`.

### Run a report

```bash
# Cluster health
./k8s-monitor --one-shot --type health --format text

# Cost estimate written as JSON
./k8s-monitor --one-shot --type cost --format json --output cost-report.json

# Combined report written as HTML
./k8s-monitor --one-shot --type combined --format html --output cluster-report.html
```

On Windows, run `.\k8s-monitor.exe` in place of `./k8s-monitor`. Reports go to
standard output unless `--output` is provided. One-shot mode prints a report
and exits; it does not start the HTTP API.

### Run continuously

```bash
./k8s-monitor --interval 5m --metrics-port 8085
```

The service generates an initial report, repeats it on the configured
interval, and serves the API and metrics on port `8085` by default. Stop it
with Ctrl+C or SIGTERM.

## HTTP API

The API is available only while running in continuous mode. The default port
is `8085`.

| Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Current cluster health report |
| `GET /api/cost` | Estimated node, pod, and namespace costs |
| `GET /api/combined` | Health and cost report |
| `GET /api/optimizer` | Idle, over-provisioning, and cleanup analysis |
| `GET /api/cost/namespace?namespace=default` | Pod and namespace cost for one namespace |
| `GET /api/health/namespace?namespace=default` | Pod health and live usage for one namespace |
| `GET /api/history` | Stored metric snapshots |
| `GET /api/anomalies` | Anomalies detected in the recent snapshot window |
| `GET /api/cost/actual` | Optional AWS actual-billing report |
| `GET /api/cost/run-rate` | Optional current AWS node run rate |
| `GET /metrics` | Prometheus metrics |

Example requests in PowerShell:

```powershell
Invoke-RestMethod http://localhost:8085/api/health
Invoke-RestMethod http://localhost:8085/api/cost
Invoke-RestMethod "http://localhost:8085/api/health/namespace?namespace=default"
Invoke-RestMethod http://localhost:8085/api/optimizer
```

### Query parameters

- **History:** `cluster_id`, `start`, `end`, `limit`. Use RFC3339 timestamps
  for `start` and `end` together. Without a range, the endpoint returns the
  latest 100 snapshots by default.
- **Anomalies:** `cluster_id`.
- **Namespace endpoints:** `namespace` is required.
- **Optimizer:** supports `namespace`, `node`, `pod`, and `view`; boolean
  options `includeIdle`, `includeOverprovisioned`, `includeCleanup`,
  `dryRunCleanup`, `includeNetwork`, and `includeStorage`; and thresholds
  including `idleCpuPercent`, `idleMemoryPercent`, `overprovisionedFactor`,
  `headroomFactor`, `networkIdleBytesPerSec`, and `storageLowUtilPercent`.
- **Actual AWS costs:** `/api/cost/actual` accepts optional `from` and `to`
  dates in `YYYY-MM-DD` format.

The API has no built-in authentication. Keep it on a trusted network or put it
behind your own ingress, access-control, or authentication layer.
`CORS_ALLOWED_ORIGINS` controls browser cross-origin access; it does not
authenticate callers.

## Prometheus metrics

The `/metrics` endpoint exports:

| Metric | Labels | Description |
| --- | --- | --- |
| `k8s_monitor_report_duration_seconds` | `report_type`, `status` | Report generation duration |
| `k8s_monitor_report_total` | `report_type`, `status` | Number of report runs |
| `k8s_monitor_report_last_success_timestamp_seconds` | `report_type` | Last successful report time |

Enable pod-phase and namespace metrics with:

```bash
./k8s-monitor --enable-detailed-metrics --metrics-top-namespaces 10
```

This adds `k8s_monitor_pods_phase_total`,
`k8s_monitor_namespace_pods_phase_total`, and
`k8s_monitor_namespace_pods_total`. Only the top N namespaces are exposed;
remaining namespaces are grouped under `other` to limit metric cardinality.

## Pricing configuration

Set `source` in `configs/pricing-config.json` to select a pricing provider:

| Source | Provider |
| --- | --- |
| `static` | Instance prices from the configuration file |
| `aws` | AWS Pricing API |
| `azure` | Azure Retail Prices API |
| `gcp` | GCP Cloud Billing Catalog API |
| `auto` | Tries AWS, Azure, GCP, then static pricing |

The checked-in configuration selects AWS in `eu-north-1`. Use
`--pricing-config` to load a different file. Region multipliers apply to
static prices; live provider prices already reflect the selected region.
Pricing results are cached for six hours by default, and retry attempts and
backoff are configurable in the pricing file.

- AWS pricing uses the AWS SDK credential chain and needs permission to query
  the Pricing API.
- Azure retail pricing is public and does not require credentials.
- GCP pricing requires `K8S_MONITOR_GCP_API_KEY`.
- `CACHE_URL` enables the optional HTTP pricing cache.

If live pricing cannot be resolved, health reporting can continue, but cost
figures may be unavailable.

## Optional AWS billing

AWS billing reports show actual daily charges by category, month-to-date and
previous-month totals, a month-end forecast, and a comparison between billed
compute and the estimated cost of running nodes. This feature supports AWS
billing only; it is separate from the provider-based cost estimates above.

To enable it:

1. Configure PostgreSQL with `DATABASE_URL`.
2. Set `COST_ACTUALS=on`.
3. Configure AWS credentials with access to Cost Explorer, EC2 inventory, and
   the pricing requests used for the node run rate.
4. Run the application in continuous mode.

The service periodically syncs charges and samples the current node run rate.
Billing history is retained for year-over-year comparison. The API returns
`{"enabled":false}` when this feature is not active.

## Storage and integrations

| Setting | Effect |
| --- | --- |
| `DATABASE_URL` | Enables PostgreSQL-backed metric history and AWS billing storage |
| `RABBITMQ_URL` | Publishes anomaly events to RabbitMQ |
| `ANOMALY_RABBITMQ_EXCHANGE` | Overrides the default `k8s.anomalies` exchange |
| `PROMETHEUS_URL` | Enables optimizer network and storage queries |
| `CACHE_URL` | Enables the HTTP pricing cache |
| `CORS_ALLOWED_ORIGINS` | Comma-separated browser-origin allowlist |
| `K8S_MONITOR_GCP_API_KEY` | GCP Cloud Billing Catalog API key |
| `COST_ACTUALS` | Set to `on` to enable AWS actual-billing routes |

AWS credentials are loaded through the AWS SDK's standard credential chain.
Without `DATABASE_URL`, snapshots use the in-memory ring buffer, which retains
up to 1,000 points per cluster by default and loses them on process restart.

## Kubernetes deployment

Manifests are in [`deployment/`](deployment/). Create the `monitoring`
namespace if needed, replace the placeholder image in `deployment.yaml`, then
apply the resources:

```bash
kubectl create namespace monitoring
kubectl apply -f deployment/serviceaccount.yaml
kubectl apply -f deployment/clusterrole.yaml
kubectl apply -f deployment/clusterrolebinding.yaml
kubectl apply -f deployment/deployment.yaml
```

The deployment configures the service to listen on port `8080`. The repository
does not include a Kubernetes Service; to access it locally, use:

```bash
kubectl port-forward -n monitoring deployment/k8s-monitor 8080:8080
```

### Cleanup safety

Optimizer cleanup is a dry run by default. Setting `dryRunCleanup=false` on
`/api/optimizer` asks the application to perform deletions. The included
ClusterRole permits ConfigMap deletion; cleanup code also attempts to delete
old completed or failed pods. Review the code and RBAC, and grant only the
permissions required by your deployment before enabling deletion.

## Configuration reference

| Flag | Default | Description |
| --- | --- | --- |
| `--kubeconfig` | `~/.kube/config` | Kubeconfig path when running outside a cluster |
| `--pricing-config` | `configs/pricing-config.json` | Pricing configuration file |
| `--type` | `combined` | `health`, `cost`, or `combined` report |
| `--format` | `text` | `text`, `json`, or `html` output |
| `--output` | Standard output | Optional report file |
| `--one-shot` | `false` | Run once and exit |
| `--interval` | `60s` | Time between monitoring cycles |
| `--metrics-port` | `8085` | HTTP API and Prometheus port |
| `--metrics-read-header-timeout` | `5s` | HTTP read-header timeout |
| `--request-timeout` | `90s` | Report or API request timeout |
| `--shutdown-timeout` | `10s` | Graceful shutdown timeout |
| `--kube-qps` | `20` | Kubernetes client request rate |
| `--kube-burst` | `40` | Kubernetes client burst limit |
| `--enable-detailed-metrics` | `false` | Enable bounded pod and namespace metrics |
| `--metrics-top-namespaces` | `10` | Maximum namespaces in detailed metrics |
| `--detailed-metrics-interval` | `5m` | Detailed metrics collection interval |
| `--pricing-debug` | `false` | Enable pricing-provider debug logs |
| `--pricing-debug-log` | `pricing-debug.log` | Pricing debug log path |
| `--cluster-id` | Hostname | Cluster label for snapshots and anomalies |
| `--anomaly-window` | `60` | Snapshot window for anomaly detection |
| `--anomaly-z-threshold` | `2.5` | Z-score detection threshold |
| `--ring-buffer-capacity` | `1000` | In-memory snapshots retained per cluster |

## Development

Run tests and build the executable:

```bash
go test ./...
go build -o k8s-monitor ./cmd
```

For coverage:

```bash
go test -cover ./...
```

PostgreSQL integration tests require `TEST_DATABASE_URL` and are skipped when
it is unset. RabbitMQ reconnect integration tests require `RABBITMQ_TEST_URL`
and are skipped when it is unset.

The GitHub Actions workflow runs tests and builds the binary and container
image. On qualifying pushes, it can also open a GitOps update pull request;
that step requires a `GITOPS_TOKEN` secret. See
[`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Repository layout

| Directory | Responsibility |
| --- | --- |
| [`cmd/`](cmd/) | Entry point, CLI configuration, HTTP API, and billing routes |
| [`pkg/health/`](pkg/health/) | Cluster health checks |
| [`pkg/cost/`](pkg/cost/) | Node, pod, and namespace cost estimates |
| [`pkg/optimizer/`](pkg/optimizer/) | Resource analysis and cleanup recommendations |
| [`pkg/anomaly/`](pkg/anomaly/) | Time-series anomaly detection |
| [`pkg/reports/`](pkg/reports/) | Text, JSON, and HTML reports |
| [`internal/domain/`](internal/domain/) | Pricing domain types |
| [`internal/ports/`](internal/ports/) | Application interfaces |
| [`internal/app/`](internal/app/) | Pricing, reporting, and billing services |
| [`internal/adapters/`](internal/adapters/) | Cloud providers, storage, cache, and messaging adapters |
| [`configs/`](configs/) | Default pricing configuration |
| [`deployment/`](deployment/) | Kubernetes manifests |
| [`docs/`](docs/) | User and operations guides |

<details>
<summary>View the existing KubeOpera platform diagram</summary>

![High-level KubeOpera platform architecture](images/hla.png)

This image describes the broader KubeOpera platform context; not every
component shown is implemented in this repository.
</details>

There are no application UI screenshots because this project has no built-in
web UI.

See the [user guide](docs/USER_GUIDE.md) for a concise command reference and
the [operations guide](docs/OPS_GUIDE.md) for deployment guidance.
