# Guestbook with Prometheus & Grafana Monitoring
4IR Solutions Guestbook Monitoring Project [ Richard Ajayi ]

This project extends the [Pulumi Python Guestbook (components)](https://github.com/pulumi/examples/tree/master/kubernetes-py-guestbook/components) with Prometheus and Grafana.

## Prerequisites

- [Pulumi](https://www.pulumi.com/docs/install/) 3.x
- Python 3.9+
- `kubectl` configured for your Kubernetes cluster (EKS, minikube, etc.)

## Instructions to Deploy the Application

### 1. Install dependencies

```bash
cd eks-guestbook-monitoring
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure and create a stack

```bash
pulumi stack init dev

# Set true only when using minikube
pulumi config set isMinikube false
```

### 3. Deploy

```bash
pulumi up
```

This deploys:

- **Guestbook** — `frontend` (3 replicas), `redis-leader`, `redis-replica`
- **Monitoring** — Prometheus and Grafana via the `kube-prometheus-stack` Helm chart
- **ServiceMonitors** — Prometheus scrapes Redis backend metrics
- **Grafana dashboard** — Guestbook Monitoring (CPU, memory, Redis health)

First deploy takes ~5–10 minutes.

### 4. Access the Guestbook UI

```bash
pulumi stack output frontend_ip
```

Open the URL in your browser. On macOS:

```bash
open http://$(pulumi stack output frontend_ip)
```

**minikube:** use `kubectl port-forward svc/frontend 8080:80` and open http://localhost:8080

## Grafana Access URL and Admin Credentials

| Setting | Value |
|---------|-------|
| **URL** | Run the command below after deploy (~1 min for LoadBalancer) |
| **Username** | `admin` |
| **Password** | `admin` |

```bash
# Grafana URL
kubectl get svc -n monitoring kube-prometheus-stack-grafana \
  -o jsonpath='http://{.status.loadBalancer.ingress[0].hostname}'
echo ""

# Credentials (also available as Pulumi outputs)
pulumi stack output grafana_admin_user
pulumi stack output grafana_admin_password
```

## How to Verify Guestbook Metrics Are Being Scraped by Prometheus

### Step 1 — Confirm workloads are running

```bash
kubectl get pods -n monitoring
kubectl get servicemonitor -n monitoring
kubectl get pods -l app=frontend
kubectl get pods -l app=redis-leader
```

You should see ServiceMonitors named `redis-leader` and `redis-replica` in the `monitoring` namespace.

### Step 2 — Check Prometheus scrape targets

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090
```

Open http://localhost:9090/targets and confirm **redis-leader** and **redis-replica** endpoints are **UP**.

### Step 3 — Query metrics in Prometheus

In the Prometheus UI (**Graph** tab), run:

```promql
# Backend (Redis) — scraped via ServiceMonitor
redis_up

# Frontend resource usage — collected automatically
rate(container_cpu_usage_seconds_total{pod=~"frontend-.*", container="frontend"}[5m])
container_memory_working_set_bytes{pod=~"frontend-.*", container="frontend"}
```

`redis_up` should return `1` for healthy Redis instances. CPU and memory queries should return data for frontend pods.

### Step 4 — Confirm in Grafana (optional)

1. Open the Grafana URL from above
2. Login with `admin` / `admin`
3. Go to **Dashboards** → **Guestbook Monitoring**

## Project Structure

```
├── __main__.py              # Entry point
├── service_deployment.py    # Guestbook ServiceDeployment component
├── monitoring.py            # Helm chart, ServiceMonitors, dashboard
├── dashboards/              # Grafana dashboard JSON
├── Pulumi.yaml
└── requirements.txt
```

## Cleanup

```bash
pulumi destroy
```

## References

- [Pulumi Python Guestbook (components)](https://github.com/pulumi/examples/tree/master/kubernetes-py-guestbook/components)
- [kube-prometheus-stack Helm chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
