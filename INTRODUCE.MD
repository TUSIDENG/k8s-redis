Setting up Redis on Kubernetes involves more than just launching a container; because Redis is stateful, it requires a **StatefulSet**, a **Headless Service** for stable networking, and **Persistent Volumes** to prevent data loss.

Depending on your needs, you can set it up **manually** (for learning/customization) or via **Helm** (standard for production).

---

## Method 1: Manual Setup (Manifests)

This approach provides full visibility into how Kubernetes manages the database state.

### 1. Storage & Persistence

Create a `PersistentVolumeClaim` (PVC). This ensures that if a Redis pod crashes, its data is waiting on the disk when it restarts.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi

```

### 2. Headless Service

Redis requires a "Headless" service (`clusterIP: None`). This allows the pods to have individual DNS names (e.g., `redis-0.redis-service`) so they can find each other for replication.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-service
spec:
  clusterIP: None
  selector:
    app: redis
  ports:
    - port: 6379
      targetPort: 6379

```

### 3. StatefulSet

Use a `StatefulSet` instead of a `Deployment`. This gives each pod a stable hostname (redis-0, redis-1) and ensures they attach to the correct storage.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  serviceName: "redis-service"
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7.0-alpine
        ports:
        - containerPort: 6379
        volumeMounts:
        - name: data
          mountPath: /data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 5Gi

```

---

## Method 2: Production Setup (using Helm)

For production environments, the **Bitnami Redis Chart** is the industry standard. It handles replication, passwords, and Sentinel (High Availability) automatically.

1. **Add the repository:**
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

```


2. **Install Redis:**

```bash
    helm install my-redis bitnami/redis \
      --set architecture=replication \
      --set auth.password=YourSecurePassword
    ```

---

## 4. Post-Deployment Verification
Once applied, verify your setup:

*   **Check Pods:** `kubectl get pods -l app=redis`
*   **Access the CLI:** 
    ```bash
    kubectl exec -it redis-0 -- redis-cli
    ```
*   **Test Persistence:** Set a key (`set mykey "hello"`), delete the pod, and verify the key still exists once the pod restarts.

### Production Tips:
*   **Resources:** Always set `resources.requests` and `limits` to prevent Redis from being killed by the OOM (Out Of Memory) Killer.
*   **Security:** Never run Redis without a password. In Kubernetes, store this in a **Secret** and inject it as an environment variable.
*   **Anti-Affinity:** If running multiple replicas, use `podAntiAffinity` to ensure masters and replicas aren't scheduled on the same physical node.

Are you planning to use Redis as a simple cache or as a High-Availability cluster with Sentinel?

```