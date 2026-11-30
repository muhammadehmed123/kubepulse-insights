# Kubernetes Monitor

Kubernetes Monitor is a Go-based Kubernetes monitoring and cost-optimization tool built for cluster operators who need a fast, repeatable view of workload health and estimated infrastructure spend. It checks cluster health, estimates workload and node costs, and surfaces resource-optimization opportunities — running either as a one-shot report or as a continuous service with a JSON API and Prometheus metrics.

It is not a Kubernetes dashboard, a billing system, or a replacement for a full observability stack — it's a focused diagnostic and cost-intelligence layer that fits alongside the tools you already use.

## What it provides

- **Cluster health reports** covering nodes, pods, control-plane indicators,
  network components, resource usage, and common workload problems.
- **Cost estimates** for nodes, running pods, and namespaces, using configured
  cloud or static pricing.
- **Optimization recommendations** for idle and over-provisioned resources,
  with optional network and storage signals from Prometheus.
- **Anomaly detection** over periodic cluster snapshots, with optional
  RabbitMQ publishing.
- **A JSON HTTP API** for health, cost, optimizer, history, and anomaly data.
- **Prometheus metrics** for report runs and, when enabled, pod and namespace
  counts.
- **Optional AWS billing reports** using AWS Cost Explorer and PostgreSQL.

The overview below groups the project's operator-facing capabilities: health
reporting, cost estimation, optimization, anomaly detection, API access,
Prometheus metrics, and optional AWS billing reconciliation.

![Kubernetes Monitor feature overview](feature-overview-diagram.svg)

## How it fits together

```mermaid
flowchart LR
    K8s["Kubernetes API"] --> HC["Health and cost collection"]
    MS["Metrics Server"] --> HC
    HC --> R["Reports: text, JSON, HTML"]
    HC --> API["HTTP API and Prometheus metrics"]
    HC --> TS["Time-series store"]
    TS --> AD["Z-score anomaly detector"]
    AD --> MQ["RabbitMQ, when configured"]
    P["AWS / Azure / GCP / static pricing"] --> HC
    PM["Prometheus, optional"] --> OP["Optimizer network and storage signals"]
    HC --> OP
    AWS["AWS Cost Explorer, optional"] --> BILL["Actual billing reports"]
    EC2["AWS EC2 pricing and inventory, optional"] --> BILL
    BILL --> PG["PostgreSQL"]
```

The architecture diagram follows data from the Kubernetes API, Metrics Server,
and pricing providers through collection and analysis to reports, API
responses, metrics, and alerts. Dashed integrations are optional: Prometheus
supplies optimizer signals, RabbitMQ receives anomaly events, and AWS Cost
Explorer provides actual billing data. PostgreSQL can persist snapshot and
billing history.

![Kubernetes Monitor architecture and data flow](architecture-flow-diagram.svg)

By default, snapshots are kept in an in-memory ring buffer. Set `DATABASE_URL`
to persist snapshots in PostgreSQL. Actual AWS billing also uses PostgreSQL.
RabbitMQ and Prometheus are optional integrations.

## Platform architecture image

The repository includes this high-level KubeOpera platform diagram. It shows a
broader platform context, not a component-by-component diagram of this
repository; this project implements the Kubernetes Monitor service, not every
platform feature shown.

![High-level KubeOpera platform architecture](images/hla.png)

There are no application UI screenshots in the repository. Kubernetes Monitor
does not include a built-in web dashboard; use its reports, API, or Prometheus
metrics instead.

## Requirements

- Go 1.24 or later to build from source.
- Access to a Kubernetes cluster, either through in-cluster credentials or a
  kubeconfig file.
- Read permissions for the Kubernetes resources the application checks.
- Metrics Server for live CPU and memory usage and for most optimizer checks.
- Optional services, depending on the features you enable:
  - PostgreSQL for persistent history and AWS billing data.
  - RabbitMQ for anomaly-event publishing.
  - Prometheus for optimizer network and storage signals.
  - Cloud credentials or API keys for live pricing and AWS billing.

## Build and run

Download dependencies and build the executable:

```bash
go mod download
go build -o k8s-monitor ./cmd
```

On Windows, use an `.exe` output name:

```powershell
go build -o k8s-monitor.exe .\cmd
```

The application first tries in-cluster Kubernetes credentials. When it is run
outside a cluster, it uses `~/.kube/config` by default. Pass `--kubeconfig` to
select another file.

### One-time reports

Run one check and exit:

```bash
./k8s-monitor --one-shot --type health --format text
./k8s-monitor --one-shot --type cost --format json --output cost-report.json
./k8s-monitor --one-shot --type combined --format html --output cluster-report.html
```

On Windows PowerShell, invoke the executable with `.\`:

```powershell
.\k8s-monitor.exe --one-shot --type combined --format text
```

The supported report types are `health`, `cost`, and `combined`. The supported
output formats are `text`, `json`, and `html`. If `--output` is omitted, the
report is written to standard output.

### Continuous monitoring

Run a report every five minutes and start the HTTP API and Prometheus endpoint:

```bash
./k8s-monitor --interval 5m --metrics-port 8085
```

The process runs an initial report, then repeats on the configured interval.
Use Ctrl+C or send SIGTERM for a graceful shutdown.

## HTTP API

The API is available while the application is running in continuous mode. Its
default port is `8085`.

| Method and path | Description |
| --- | --- |
| `GET /api/health` | Current cluster health report |
| `GET /api/cost` | Current estimated node, pod, and namespace costs |
| `GET /api/combined` | Health and estimated cost data together |
| `GET /api/optimizer` | Resource optimization report |
| `GET /api/cost/namespace?namespace=default` | Pod and namespace costs for one namespace |
| `GET /api/health/namespace?namespace=default` | Pod health and live usage for one namespace |
| `GET /api/history` | Stored metric snapshots |
| `GET /api/anomalies` | Anomalies detected from the recent snapshot window |
| `GET /api/cost/actual` | Optional AWS actual-billing report |
| `GET /api/cost/run-rate` | Optional current AWS node run rate |
| `GET /metrics` | Prometheus metrics |

Example requests from PowerShell:

```powershell
Invoke-RestMethod http://localhost:8085/api/health
Invoke-RestMethod "http://localhost:8085/api/health/namespace?namespace=default"
Invoke-RestMethod "http://localhost:8085/api/cost/namespace?namespace=default"
Invoke-RestMethod http://localhost:8085/api/optimizer
```

### API query options

- `/api/history` accepts `cluster_id`, `start`, `end`, and `limit`. `start` and
  `end` must both be RFC3339 timestamps when using a time range. Without a
  range, the endpoint returns the latest 100 snapshots by default.
- `/api/anomalies` accepts `cluster_id`.
- `/api/health/namespace` and `/api/cost/namespace` require `namespace`.
- `/api/optimizer` accepts `namespace`, `node`, `pod`, and `view` filters;
  `includeIdle`, `includeOverprovisioned`, `includeCleanup`,
  `dryRunCleanup`, `includeNetwork`, and `includeStorage` toggles; and
  thresholds such as `idleCpuPercent`, `idleMemoryPercent`,
  `overprovisionedFactor`, `headroomFactor`, `networkIdleBytesPerSec`, and
  `storageLowUtilPercent`.
- `/api/cost/actual` accepts optional `from` and `to` dates in `YYYY-MM-DD`
  format. This endpoint reports that billing is disabled unless actual billing
  has been configured.

The API does not provide user authentication. Keep it on a trusted network and
use your platform's ingress, network policy, or authentication layer if it must
be reachable by other users. `CORS_ALLOWED_ORIGINS` controls browser
cross-origin access; it is not an authentication mechanism.

## Prometheus metrics

The `/metrics` endpoint exports report-run metrics:

| Metric | Labels | Description |
| --- | --- | --- |
| `k8s_monitor_report_duration_seconds` | `report_type`, `status` | Report generation duration |
| `k8s_monitor_report_total` | `report_type`, `status` | Number of report runs |
| `k8s_monitor_report_last_success_timestamp_seconds` | `report_type` | Time of the last successful report |

Enable the detailed pod and namespace metrics with:

```bash
./k8s-monitor --enable-detailed-metrics --metrics-top-namespaces 10
```

The detailed metrics are:

- `k8s_monitor_pods_phase_total{phase}`
- `k8s_monitor_namespace_pods_phase_total{namespace,phase}`
- `k8s_monitor_namespace_pods_total{namespace}`

Namespace metrics are limited to the top N namespaces; remaining namespaces are
combined into an `other` series to keep label cardinality bounded.

## Health checks

Health reports include:

- Node count, readiness, and memory, disk, PID, and network pressure conditions.
- Pod phase counts, recent restarts, CrashLoopBackOff pods, and pods that have
  remained unable to start.
- Best-effort control-plane and network component checks.
- Cluster CPU and memory usage when Metrics Server data is available.
- A 0–100 health score and issues with suggested next steps.

Node and pod list failures prevent a meaningful report and return an error.
Some other checks are best-effort; when one fails, the report records the
problem in `checkErrors` and continues with the remaining results.

Storage usage in the cluster health report is currently not calculated. The
optimizer can report PVC utilization when the required Prometheus metrics are
available.

## Cost estimates and pricing

The estimated cost report groups costs by node, pod, and namespace. Node
estimates use the node's instance type and configured resource rates. Pod
estimates are based primarily on resource requests, then aggregated by
namespace.

These are **estimates, not the cloud provider's invoice**. The current cost
code uses simplifying assumptions for storage, and the namespace allocation
does not represent a provider-billed per-namespace charge. Use the optional
AWS billing integration when you need actual AWS charges.

The default pricing file is `configs/pricing-config.json`. Its `source` can be:

| Source | Behavior |
| --- | --- |
| `static` | Use configured instance-type prices |
| `aws` | Query the AWS Pricing API |
| `azure` | Query the public Azure Retail Prices API |
| `gcp` | Query the GCP Cloud Billing Catalog API |
| `auto` | Try AWS, Azure, GCP, then static pricing |

The checked-in configuration currently selects AWS and sets the AWS region to
`eu-north-1`. To use another source, edit the configuration or provide a
different file with `--pricing-config`. Region multipliers apply to static
prices; live provider prices already reflect the selected region.

For GCP, set `K8S_MONITOR_GCP_API_KEY`. AWS pricing uses the AWS SDK's standard
credential chain and requires suitable permission to query the Pricing API.
Azure retail pricing does not require credentials.

Pricing responses can be cached for the configured `cacheTtl` (six hours by
default). `CACHE_URL` enables the optional HTTP cache adapter. Provider retry
count and backoff are configurable under `retry`.

### Optional AWS actual-billing reports

Actual billing is separate from the regular estimates. To enable it:

1. Configure PostgreSQL with `DATABASE_URL`.
2. Set `COST_ACTUALS=on`.
3. Configure AWS credentials and permissions for the Cost Explorer, EC2
   inventory, and pricing requests.
4. Run Kubernetes Monitor in continuous mode.

The service stores daily AWS charges and samples the current node run rate. The
actual-billing API can return monthly and daily totals, categories, a
month-end forecast, and comparisons between estimated node costs and billed
compute. It retains up to 13 months of billing history. This feature currently
supports AWS billing data only.

## Anomaly detection and history

Each monitoring cycle records a cluster snapshot containing the health score,
CPU and memory usage, node and pod counts, failed pods, crash loops, and API
server latency. The Z-score detector checks for significant changes in the
harmful direction, rather than alerting on every unusual but harmless
fluctuation.

By default, snapshots are kept in a per-cluster in-memory ring buffer with a
capacity of 1,000 points. They are lost when the process exits. Set
`DATABASE_URL` to use PostgreSQL for persistent metric history.

If `RABBITMQ_URL` is set, detected events are published to the
`k8s.anomalies` topic exchange by default, using routing keys such as
`anomaly.high` and `anomaly.critical`. Set `ANOMALY_RABBITMQ_EXCHANGE` to use a
different exchange. If RabbitMQ is not configured, events are logged instead.

## Resource optimization and cleanup

The optimizer compares current usage with Kubernetes resource requests and
limits. It can identify:

- Containers, pods, namespaces, or nodes that appear idle.
- CPU or memory requests that are high compared with observed usage.
- Low network throughput and under-used PVCs when Prometheus has the relevant
  metrics.
- ConfigMaps not referenced by pods and old completed or failed pods as
  cleanup candidates.

Optimization results are recommendations; they do not automatically resize
workloads. Cleanup is a dry run by default. The API can be explicitly asked to
perform cleanup with `dryRunCleanup=false`; review the target resources and RBAC
before doing so. The included ClusterRole permits ConfigMap deletion, while
cleanup code also attempts to delete old terminal pods.

Set `PROMETHEUS_URL` to enable the optimizer's optional Prometheus queries.
The available results depend on the metrics your Prometheus installation
scrapes.

## Configuration reference

| Option | Default | Description |
| --- | --- | --- |
| `--kubeconfig` | `~/.kube/config` | Kubeconfig path when running outside a cluster |
| `--pricing-config` | `configs/pricing-config.json` | Pricing configuration file |
| `--type` | `combined` | Report type: `health`, `cost`, or `combined` |
| `--format` | `text` | Output format: `text`, `json`, or `html` |
| `--output` | Standard output | Optional report file path |
| `--one-shot` | `false` | Run one report and exit |
| `--interval` | `60s` | Time between monitoring cycles |
| `--metrics-port` | `8085` | HTTP API and Prometheus port |
| `--metrics-read-header-timeout` | `5s` | HTTP server read-header timeout |
| `--request-timeout` | `90s` | Timeout for a report cycle or API request |
| `--shutdown-timeout` | `10s` | Graceful HTTP server shutdown timeout |
| `--kube-qps` | `20` | Kubernetes client request rate |
| `--kube-burst` | `40` | Kubernetes client burst limit |
| `--enable-detailed-metrics` | `false` | Enable bounded pod and namespace metrics |
| `--metrics-top-namespaces` | `10` | Number of namespaces included in detailed metrics |
| `--detailed-metrics-interval` | `5m` | Detailed metrics collection interval |
| `--pricing-debug` | `false` | Enable pricing-provider debug logs |
| `--pricing-debug-log` | `pricing-debug.log` | Pricing debug log path |
| `--cluster-id` | Hostname | Cluster label stored with snapshots and anomalies |
| `--anomaly-window` | `60` | Snapshot window used for anomaly detection |
| `--anomaly-z-threshold` | `2.5` | Z-score threshold for anomaly detection |
| `--ring-buffer-capacity` | `1000` | In-memory snapshots retained per cluster |

PostgreSQL is enabled through `DATABASE_URL` rather than a command-line flag.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Enables PostgreSQL-backed metric history and billing storage |
| `COST_ACTUALS` | Set to `on` to enable optional AWS actual-billing reports |
| `RABBITMQ_URL` | Enables publishing anomaly events to RabbitMQ |
| `ANOMALY_RABBITMQ_EXCHANGE` | Overrides the default anomaly exchange |
| `CACHE_URL` | Enables the optional HTTP pricing cache |
| `CORS_ALLOWED_ORIGINS` | Comma-separated list of allowed browser origins |
| `PROMETHEUS_URL` | Prometheus endpoint used by optimizer network/storage checks |
| `K8S_MONITOR_GCP_API_KEY` | GCP Cloud Billing Catalog API key |

AWS credentials are loaded through the AWS SDK's standard credential chain.

## Kubernetes deployment

The manifests are in [`deployment/`](deployment/). They create a ServiceAccount,
ClusterRole, ClusterRoleBinding, and Deployment in the `monitoring` namespace.
Create that namespace first if it does not already exist:

```bash
kubectl create namespace monitoring
kubectl apply -f deployment/serviceaccount.yaml
kubectl apply -f deployment/clusterrole.yaml
kubectl apply -f deployment/clusterrolebinding.yaml
kubectl apply -f deployment/deployment.yaml
```

Before applying the Deployment, replace `your-registry/k8s-monitor:latest` in
`deployment/deployment.yaml` with the image you built and published. The
manifest sets the container port to `8080`, while the local executable defaults
to `8085`.

The repository does not include a Kubernetes Service manifest. To access the
API locally after deployment, for example:

```bash
kubectl port-forward -n monitoring deployment/k8s-monitor 8080:8080
```

The supplied RBAC is mostly read-only, but includes ConfigMap deletion for the
optional cleanup path. Review [`deployment/clusterrole.yaml`](deployment/clusterrole.yaml)
and use only the permissions your deployment requires.

## Development and tests

Run the unit and package tests with:

```bash
go test ./...
```

For coverage:

```bash
go test -cover ./...
```

PostgreSQL integration tests are skipped unless `TEST_DATABASE_URL` points to a
disposable test database. RabbitMQ reconnect integration tests are skipped
unless `RABBITMQ_TEST_URL` points to a test broker.

The GitHub Actions workflow runs tests and builds the binary. It also builds
container images for GitHub Container Registry and has an optional GitOps
deployment update that requires a `GITOPS_TOKEN` secret. See
[`.github/workflows/ci.yml`](.github/workflows/ci.yml) for the current workflow
configuration.

## Repository layout

| Path | Contents |
| --- | --- |
| [`cmd/`](cmd/) | Application entry point, HTTP API, configuration, and optional billing routes |
| [`pkg/health/`](pkg/health/) | Cluster health checks and health data types |
| [`pkg/cost/`](pkg/cost/) | Node, pod, and namespace cost calculations |
| [`pkg/optimizer/`](pkg/optimizer/) | Resource analysis, Prometheus signals, and cleanup recommendations |
| [`pkg/anomaly/`](pkg/anomaly/) | Time-series anomaly detection |
| [`pkg/reports/`](pkg/reports/) | Text, JSON, and HTML report generation |
| [`internal/domain/`](internal/domain/) | Pricing domain models |
| [`internal/ports/`](internal/ports/) | Interfaces for providers, storage, cache, health, and reports |
| [`internal/app/`](internal/app/) | Pricing, reporting, and billing application services |
| [`internal/adapters/`](internal/adapters/) | Cloud providers, PostgreSQL, cache, RabbitMQ, and adapters |
| [`configs/`](configs/) | Default pricing configuration |
| [`deployment/`](deployment/) | Kubernetes manifests |
| [`docs/`](docs/) | User and operations guides |

See the [user guide](docs/USER_GUIDE.md) for a shorter command reference and the
[operations guide](docs/OPS_GUIDE.md) for production deployment notes.

## License

This project is distributed under the Apache License 2.0. See
[`LICENSE`](LICENSE) for the full text.
