While Kubernetes has some basic "built-in" visibility, it is usually not enough for a database like Redis. To get deep insights (like cache hit rates or memory fragmentation), you will almost certainly want to install **Prometheus**.

Here is how the monitoring landscape breaks down between the native features and the Prometheus stack.

---

## 1. Native Kubernetes Monitoring (The "Basics")

Kubernetes comes with a **Resource Metrics Pipeline** (via `metrics-server`).

* **What it shows:** CPU and Memory usage of the Pod.
* **How to see it:** Run `kubectl top pod redis-0`.
* **The limitation:** This only tells you if the *container* is heavy. It doesn't know what is happening *inside* Redis. It won't tell you if your Redis keys are expiring or if your memory is full of fragmented data.

---

## 2. Prometheus + Redis Exporter (The "Pro" Way)

Since Redis doesn't speak "Prometheus" natively, you use a **Redis Exporter**. This is a small helper container (often run as a "sidecar" inside the same pod) that translates Redis internal stats into a format Prometheus understands.

### Why you need Prometheus for Redis:

* **Cache Hit Ratio:** Are your applications actually finding data in Redis, or are they missing and hitting the main database?
* **Connected Clients:** Is a "rogue" app opening 10,000 connections and slowing everything down?
* **Evictions:** Is Redis deleting old data because it ran out of room? (Crucial for stability).
* **Command Latency:** How many milliseconds is it taking for Redis to respond to a `GET` or `SET`?

---

## 3. How to Set It Up

If you followed the **Helm** method from earlier, adding monitoring is a one-line change.

### Step A: Update your Helm Install

If using the Bitnami chart, you can enable the exporter automatically:

```bash
helm upgrade my-redis bitnami/redis \
  --set metrics.enabled=true \
  --set metrics.serviceMonitor.enabled=true

```

*(Note: `serviceMonitor.enabled=true` requires you to have the **Prometheus Operator** installed in your cluster).*

### Step B: The Manual Way (Sidecar)

If you aren't using Helm, you add the `oliver006/redis_exporter` image to your `StatefulSet` YAML as a second container:

```yaml
containers:
  - name: redis
    image: redis:7.0
  - name: redis-exporter
    image: oliver006/redis_exporter:latest
    ports:
      - containerPort: 9121

```

---

## Summary: K8s vs. K3s Differences

* **Standard K8s:** You usually install the full "Kube-Prometheus-Stack." It’s powerful but can consume **1GB+ of RAM** just for the monitoring tools.
* **K3s:** Because K3s is often on smaller hardware, people use "Lightweight Prometheus" or **VictoriaMetrics**. K3s does not include a dashboard by default, so you will still need to install a monitoring stack to see your Redis health.

**A Quick Tip:** If you're just starting out and don't want to manage a massive Prometheus database, you can use **Grafana Cloud** or **Datadog**—they provide an agent that "scrapes" your Redis pod and sends the data to their cloud so it doesn't eat up your local RAM.

Are you running this on a local machine (like Docker Desktop/Minikube) or on a cloud server?