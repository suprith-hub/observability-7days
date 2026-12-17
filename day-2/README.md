# Day 2: Monitoring with Prometheus & Grafana on EKS

## Metrics vs Monitoring

Metrics are measurements or data points that tell you what is happening: steps walked per day, heart rate, outside temperature.

Monitoring is watching those metrics over time to understand what's normal, spot changes and detect problems.

## Prometheus

- Open-source monitoring and alerting toolkit, originally built at SoundCloud.
- Robust data model, powerful query language (PromQL), alerts based on time-series data.
- Runs on bare metal or in containers (Kubernetes).

## Prometheus Architecture

![Prometheus Architecture](images/prometheus-architecture.gif)

### Prometheus Server
Core of the system: scrapes metrics from targets, stores them in its TSDB, serves queries over an HTTP API.
- **Retrieval**: scrapes endpoints found via static config or service discovery.
- **TSDB**: time-series database for high-volume data.
- **HTTP Server**: API for PromQL queries, metadata and integrations.
- **Storage**: local HDD/SSD, in a time-series-optimized format.

### Service Discovery
Automatically finds scrape targets, which is crucial in dynamic environments like Kubernetes.
- **Kubernetes**: discovers services, pods and nodes via the Kubernetes API.
- **File SD**: reads static targets from files.

### Pushgateway
Exposes metrics from short-lived jobs (e.g. batch jobs) that can't be scraped directly. Jobs push to it and Prometheus scrapes it.

### Alertmanager
Deduplicates, groups and routes alerts to PagerDuty, email, Slack, etc.

### Exporters
Small apps that expose metrics from third-party systems in a Prometheus-scrapable format (Node Exporter, MySQL Exporter, ...).

### Prometheus Web UI
Explore metrics, run ad-hoc PromQL queries, basic visualization.

### Grafana
Dashboards and visualization on top of Prometheus.

### API Clients
Use the HTTP API to fetch data, query metrics and integrate with other systems.

---

# Installation & Configuration

## Cost Notes (running on EKS with credits)

EKS is **not free**; it bills hourly. Approx. cost for this setup:

| Item | Approx. cost |
|---|---|
| EKS control plane | $0.10/hr (~$16.80/week) |
| 2x m7i-flex.large nodes | ~$0.19/hr (~$32/week) |
| NAT gateway (from `--node-private-networking`) | ~$0.045/hr + data (~$8-10/week) |
| EBS volumes | ~$2-3/week |
| **Total, 24/7 for 7 days** | **~$60-65** |

Checklist:
- [ ] Set an AWS Budget alert (~$20-25) under Billing -> Budgets.
- [ ] Confirm credits under Billing -> Credits.
- [ ] Free plan blocks t3.medium ("not eligible for Free Tier"); use a free-tier-eligible type like m7i-flex.large (2 vCPU, 8 GB). List them: `aws ec2 describe-instance-types --filters Name=free-tier-eligible,Values=true`.
- [ ] Scale nodes to 0 when idle (control plane and NAT keep billing).
- [ ] **Always run the Clean Up step when done.**

Free alternative: `kind create cluster --name observability` locally, then start at Step 2.

## Step 1: Create EKS Cluster

### Prerequisites
- Install the AWS CLI: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
- Configure it with `aws configure`.
- Install eksctl: https://eksctl.io/installation/
- Install kubectl: https://kubernetes.io/docs/tasks/tools/

```bash
eksctl create cluster --name=observability \
                      --region=us-east-1 \
                      --zones=us-east-1a,us-east-1b \
                      --without-nodegroup
```
```bash
eksctl utils associate-iam-oidc-provider \
    --region us-east-1 \
    --cluster observability \
    --approve
```
```bash
eksctl create nodegroup --cluster=observability \
                        --region=us-east-1 \
                        --name=observability-ng-private \
                        --node-type=m7i-flex.large \
                        --nodes-min=2 \
                        --nodes-max=3 \
                        --node-volume-size=20 \
                        --managed \
                        --asg-access \
                        --external-dns-access \
                        --full-ecr-access \
                        --appmesh-access \
                        --alb-ingress-access \
                        --node-private-networking

# Update ~/.kube/config
aws eks update-kubeconfig --name observability
```

## Step 2: Install kube-prometheus-stack
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

## Step 3: Deploy the chart into namespace "monitoring"
```bash
kubectl create ns monitoring
```
```bash
cd day-2

helm install monitoring prometheus-community/kube-prometheus-stack \
-n monitoring \
-f ./custom_kube_prometheus_stack.yml
```

## Step 4: Verify the Installation
```bash
kubectl get all -n monitoring
```

**Prometheus UI**
```bash
kubectl port-forward service/prometheus-operated -n monitoring 9090:9090
```
On an EC2 instance or cloud VM, add `--address 0.0.0.0` and open `<instance-ip>:<port>`.

**Grafana UI**
- Default credentials: username `admin`, password `prom-operator` (set in `custom_kube_prometheus_stack.yml`).

If you didn't use the custom config, or the credentials don't work, read them from the secret:
```bash
kubectl get secret --namespace monitoring monitoring-grafana -o jsonpath='{.data.admin-user}' | base64 -d
```
```bash
kubectl get secret --namespace monitoring monitoring-grafana -o jsonpath='{.data.admin-password}' | base64 -d
```
Port-forward:
```bash
kubectl port-forward service/monitoring-grafana -n monitoring 8080:80
```

**Alertmanager UI**
```bash
kubectl port-forward service/alertmanager-operated -n monitoring 9093:9093
```

## Step 5: Clean Up
Uninstall the Helm release first, so EBS volumes and load balancers are removed:
```bash
helm uninstall monitoring --namespace monitoring
```
```bash
kubectl delete ns monitoring
```
Delete the cluster and everything else:
```bash
eksctl delete cluster --name observability
```

### Post-cleanup verification (avoid surprise charges)
- [ ] EC2 -> Volumes: no leftover EBS volumes
- [ ] EC2 -> Load Balancers: none left
- [ ] VPC -> NAT Gateways: none left (and release unused Elastic IPs)
- [ ] CloudFormation: no `eksctl-observability-*` stacks remain
- [ ] Billing -> Cost Explorer: costs flat the next day
