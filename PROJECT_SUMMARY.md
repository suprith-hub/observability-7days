# Observability on Kubernetes: 7-Day Hands-On Project

A week-long, hands-on build of a full observability platform (**metrics, alerts, logs and traces**) on a real **Amazon EKS** cluster, following the [observability-zero-to-hero](https://github.com/iam-veeramalla/observability-zero-to-hero) series by Abhishek Veeramalla. The per-day folders hold the original tutorial material plus my fixes. This document is the summary of what I built, what broke, how I fixed it, and what I learned.

**Duration:** 9–17 Dec 2026 · **Cost:** about $70 of AWS credits · **Status:** cluster deleted and all AWS resources cleaned up

---

## 1. What I built

```
                        ┌──────────────── EKS cluster "observability" (us-east-1) ────────────────┐
                        │  2 × m7i-flex.large managed nodes (private subnets, NAT gateway)          │
                        │                                                                           │
  Browser ──ELB──▶ service-a (Node.js) ──HTTP──▶ service-b (Node.js)                                │
                        │      │ /metrics            │ spans                                        │
                        │      ▼                     ▼                                              │
  METRICS   Prometheus ◀── ServiceMonitor     Jaeger (tracing ns) ◀── OpenTelemetry SDK            │
            node-exporter (DaemonSet), kube-state-metrics                                         │
            Grafana dashboards · Alertmanager ──SMTP──▶ Gmail alerts                              │
                        │                                                                           │
  LOGS      Fluent Bit (DaemonSet, every node) ──▶ Elasticsearch (EBS-backed PVC) ──▶ Kibana       │
                        │                                                                           │
  OTEL      OpenTelemetry Demo (≈30 microservices) + OTel Collector + its own Jaeger/Grafana       │
                        └───────────────────────────────────────────────────────────────────────────┘
```

| Day | Topic | What I deployed and did |
|---|---|---|
| 1 | Observability concepts | Monitoring vs observability, the three pillars (metrics, logs, traces) |
| 2 | Prometheus and Grafana | Created the EKS cluster with `eksctl`, installed `kube-prometheus-stack` with Helm, explored the Prometheus, Grafana and Alertmanager UIs |
| 3 | PromQL | Queries, aggregations, `rate()`/`increase()`, label filtering |
| 4 | Instrumentation and alerting | Deployed two Node.js services exposing custom metrics (`prom-client`), a `ServiceMonitor` for scraping, `PrometheusRule` alerts, and `AlertmanagerConfig` routing to Gmail |
| 5 | Logging (EFK) | Elasticsearch, Fluent Bit and Kibana. Shipped every container's logs to Elasticsearch and searched them in Kibana |
| 6 | Distributed tracing | Jaeger with OpenTelemetry instrumentation in service-a and service-b. Traced a request across both services |
| 7 | OpenTelemetry | Installed the OpenTelemetry Demo (an astronomy shop of about 30 services) with the OTel Collector and explored end-to-end telemetry |

---

## 2. Problems I hit and how I fixed them

Getting things running took most of the learning. Each problem below was a real failure, with its root cause and fix.

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | Nodegroup creation timed out after 25 min | The AWS **Free plan** rejects `t3.medium` ("instance type is not eligible for Free Tier"). The ASG kept failing silently | Listed eligible types with `aws ec2 describe-instance-types --filters Name=free-tier-eligible,Values=true` and used **`m7i-flex.large`** (2 vCPU, 8 GB) |
| 2 | `ResourceNotFoundException: No cluster found` | CLI default region was `ap-southeast-2`, but the cluster was in `us-east-1` | Always pass `--region us-east-1`, or `export AWS_REGION=us-east-1` |
| 3 | `kubectl`: "executable aws failed … session expired" | `aws login` (browser sign-in) credentials are short-lived. kubectl gets its EKS token through the AWS CLI | Re-run `aws login`. For longer work, use an IAM user or SSO profile instead of root |
| 4 | Load balancer URL "not working" | Opened it with `https://`, but the Service only listens on port 80 | Use `http://` (no TLS listener on the ELB) |
| 5 | `kubectl apply -k` failed: "illegal base64 data" | `email-secrets.yml` still had the placeholder text | Created the Secret imperatively with `kubectl create secret generic mail-pass --from-literal=…` and kept the real password out of git |
| 6 | Same alert email every ~10 min | Alertmanager **re-notifies while an alert keeps firing** (`repeatInterval: 5m` plus `group_interval`). The rule `restarts_total > 2` stays true forever for a crash-looping pod | Deleted the crash-looping test pod. Lessons: use `increase(restarts[10m]) > 0` and a longer `repeatInterval` |
| 7 | Fluent Bit: `mapper_parsing_exception … kubernetes.labels.app` | Labels `app=x` and `app.kubernetes.io/name=y` collide in Elasticsearch, because dots mean nesting, so `app` is both text and an object | Added **`Replace_Dots On`** to the Fluent Bit `es` outputs |
| 8 | Kibana Discover empty ("Expand your time range") | The data view pointed at one dated index, `logstash-2026.12.14`. Fluent Bit writes a **new index per day** | Changed the data view to the wildcard **`logstash-*`** |
| 9 | `services "jaeger-query" not found` | Helm installed the newest chart, **jaeger 4.x (Jaeger v2)**: one all-in-one `jaeger` service. The tutorial assumed chart 3.x, with separate query and collector services, and its values file was ignored (in-memory storage) | Port-forward `svc/jaeger` on 16686. To match the tutorial, pin `--version 3.x` |
| 10 | service-a missing in Jaeger | App exported spans to `jaeger-collector.tracing:14268`, which doesn't exist in chart 4.x (DNS NXDOMAIN). Spans were dropped silently | Set `OTEL_EXPORTER_JAEGER_ENDPOINT=http://jaeger.tracing:14268/api/traces` |
| 11 | `/call-service-b` → "Error communicating with Service B" | Copy-paste bug: `deployment-svc-b.yml` used the **service-a image**, so "service-b" listened on 3001 with no `/hello` route | Switched to `abhishekf5/demoservice-b:v` |
| 12 | OTel Demo shop showed no products, and cart was missing from Jaeger | **10 pods Pending: "Insufficient memory"**. Both nodes were at 99% of their memory *requests* (not usage), so `product-catalog`, `flagd`, `checkout` and `payment` never started, and `shipping` waited on `flagd` | Uninstalled the day-5 logging stack, which freed about 4 GiB (Elasticsearch and Kibana requested 2 GiB each) |

---

## 3. Key learnings

### Kubernetes
- **Pod vs container:** a pod is the scheduling unit and wraps one or more containers that share an IP, volumes and a lifecycle. Sidecars (config reloaders, dashboard loaders) are why Grafana shows `3/3`.
- **DaemonSet:** one pod per node, used for per-node agents (node-exporter, Fluent Bit, kube-proxy, aws-node). It scales automatically with the nodes.
- **Scheduling uses resource *requests*, not actual usage.** Nodes can look half-idle in `kubectl top` but be "full" for the scheduler. `kubectl describe node` → *Allocated resources* shows the real limit.
- **Debug order that worked every time:** `get pods` → `describe pod` (events) → `logs` (incl. init containers) → check the Service's endpoints → test DNS and ports from inside the cluster with a throwaway `busybox` pod.
- **Service DNS** is `<service>.<namespace>`. A wrong name fails silently in many SDKs, so verify with `nslookup`.
- **Storage:** a PVC with StorageClass `gp2` creates an **EBS volume** dynamically. EBS is AZ-bound and RWO, and it keeps billing until deleted. Reclaim policy `Delete` removes it with the PVC.

### Metrics and alerting (Prometheus)
- Pull model: Prometheus scrapes `/metrics`. The Operator discovers targets through `ServiceMonitor` CRDs, which must carry the `release: monitoring` label and match the Service's labels and **named port**.
- Status → Targets is the first place to look when a metric is missing.
- Alertmanager doesn't "send once". It re-notifies every `repeatInterval` while the alert fires. Design rules on *change* (`increase`, `rate`), not on cumulative counters.

### Logging (EFK)
- Fluent Bit is a tiny C agent on every node. Logstash is a heavy JVM processing pipeline. My stack had **no Logstash**: the `logstash-YYYY.MM.DD` index names come from Fluent Bit's `Logstash_Format On`.
- Elasticsearch mappings are fixed per index, and field-type conflicts silently drop documents. Check the shipper's logs, not just the UI.
- Kibana data views should use wildcards (`logstash-*`) so daily indices roll in automatically.

### Tracing
- A trace is a tree of spans across services, linked by context propagated in HTTP headers. One request to `/call-service-b` showed spans from both services.
- **Chart major versions matter:** Jaeger v1 (chart 3.x) and v2 (chart 4.x) have different services, ports, API paths (`/api/v3/...`) and values schemas. Pin chart versions with `--version` to keep tutorials reproducible.
- Exporters usually fail silently when the endpoint is wrong. Validate the endpoint from inside the cluster.

### Helm
- A **Helm repository** is a chart catalogue (`helm repo add` → `helm repo update` → `helm install <release> <repo>/<chart>`). It's not a Git repo or an image registry.
- `helm list -A`, `helm history` and `helm upgrade -f values.yaml` were the day-to-day commands.

### AWS / EKS and cost
- The EKS control plane is **$0.10/hr even with zero nodes**. Nodes, a NAT gateway (from private node networking), ELBs and EBS add up to about $0.30–0.40/hr.
- The new AWS Free plan restricts instance types. Credits cover EKS, but you must choose eligible EC2 types.
- **Teardown order matters:** uninstall Helm releases and delete `LoadBalancer` Services and PVCs *before* `eksctl delete cluster`. Otherwise ELBs and EBS volumes can be orphaned and keep billing.
- Security hygiene: I used the root user for convenience. For anything real, use an IAM user or Identity Center profile, never root access keys, and keep secrets (SMTP app passwords, Elasticsearch passwords) out of git. In this repo they're replaced with `<PLACEHOLDERS>`.

---

## 4. Cost summary

| Resource | Rate | Notes |
|---|---|---|
| EKS control plane | $0.10/hr | Whole period |
| 2 × m7i-flex.large | about $0.19/hr | `t3.medium` blocked on the Free plan |
| NAT gateway | about $0.045/hr + data | From `--node-private-networking` |
| Classic ELBs (service-a, Kibana) | about $0.025/hr each | |
| EBS (2 × 20 GB root + 30 GB ES) | about $0.08/GB-month | |
| **Total for about 8 days** | **about $70** | Paid from $120 of credits |

---

## 5. Cleanup performed

1. `helm uninstall` for every release: otel-demo, jaeger, kube-prometheus-stack, plus elasticsearch, kibana and fluent-bit earlier.
2. Deleted the `LoadBalancer` Services (ELBs) and all PVCs (EBS volumes), then the namespaces.
3. `eksctl delete cluster --name observability --region us-east-1` (nodegroup, control plane, VPC, NAT gateway, IAM roles, CloudFormation stacks).
4. Verified no leftover EKS clusters, EC2 instances, EBS volumes, load balancers, NAT gateways, Elastic IPs or `eksctl-*` CloudFormation stacks.

---

## 6. Repo layout

| Path | Contents |
|---|---|
| `day-1` … `day-7/` | Tutorial notes, Helm values and manifests per day, with my fixes applied |
| `day-2/README.md` | My setup guide for EKS + kube-prometheus-stack, with cost and cleanup checklists |
| `day-4/kubernetes-manifest/` | service-a / service-b deployments (fixed image and Jaeger endpoint) |
| `day-4/application/` | Node.js source for the two demo services (metrics + tracing instrumentation) |
| `opensearch-stack/` | Alternative logging stack (OpenSearch) from the original series |
| `PROJECT_SUMMARY.md` | This document |

**Credits:** the tutorial content and demo apps are from [iam-veeramalla/observability-zero-to-hero](https://github.com/iam-veeramalla/observability-zero-to-hero). The OpenTelemetry Demo is from the [OpenTelemetry project](https://github.com/open-telemetry/opentelemetry-demo).
