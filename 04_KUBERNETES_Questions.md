# KUBERNETES Interview Questions & Answers - Junior DevOps Engineer
## (K8s Architecture, Pods, Deployments, Services, Ingress, EKS)

---

## SECTION 1: KUBERNETES FUNDAMENTALS

### Q1: What is Kubernetes and why do we need it?
**Answer:**
Kubernetes (K8s) is an open-source **container orchestration platform** originally developed by Google. It automates deployment, scaling, and management of containerized applications.

**Why Kubernetes?**
- **Auto-scaling** — Scale containers based on load
- **Self-healing** — Automatically restarts failed containers
- **Load balancing** — Distributes traffic across containers
- **Rolling updates** — Zero-downtime deployments
- **Service discovery** — Containers find each other automatically
- **Secret management** — Securely store sensitive data
- **Multi-cloud** — Runs on AWS, GCP, Azure, on-prem

**Docker vs Kubernetes:**
- Docker = **runs** containers on a single host
- Kubernetes = **orchestrates** containers across multiple hosts

---

### Q2: Explain Kubernetes Architecture.
**Answer:**

```
┌─────────────────────────────────────────────────┐
│                CONTROL PLANE (Master)             │
│                                                   │
│  ┌─────────────┐  ┌──────────────┐               │
│  │ API Server   │  │ etcd         │               │
│  │ (kube-api)   │  │ (key-value   │               │
│  │              │  │  store)      │               │
│  └──────┬───────┘  └──────────────┘               │
│         │                                         │
│  ┌──────┴───────┐  ┌──────────────┐               │
│  │ Scheduler     │  │ Controller   │               │
│  │ (assigns pods │  │ Manager      │               │
│  │  to nodes)    │  │ (maintains   │               │
│  └───────────────┘  │  desired     │               │
│                     │  state)      │               │
│                     └──────────────┘               │
│  ┌──────────────┐                                  │
│  │ Cloud         │                                  │
│  │ Controller    │ (if cloud-managed like EKS)     │
│  └──────────────┘                                  │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│                WORKER NODE 1                      │
│                                                   │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │  kubelet    │  │ kube-proxy │  │ Container  │ │
│  │ (agent,     │  │ (network   │  │ Runtime    │ │
│  │  ensures    │  │  rules,    │  │ (containerd│ │
│  │  pods run)  │  │  services) │  │  /CRI-O)   │ │
│  └─────┬──────┘  └────────────┘  └─────┬──────┘ │
│        │                               │         │
│  ┌─────┴───────────────────────────────┴──────┐  │
│  │  Pod 1        Pod 2        Pod 3           │  │
│  │  ┌────────┐  ┌────────┐  ┌────────┐       │  │
│  │  │nginx   │  │app     │  │redis   │       │  │
│  │  └────────┘  └────────┘  └────────┘       │  │
│  └────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

**Control Plane Components:**

| Component | Purpose |
|-----------|---------|
| **API Server** | Gateway to K8s; all communication goes through it |
| **etcd** | Key-value store holding all cluster data |
| **Scheduler** | Assigns pods to nodes based on resources |
| **Controller Manager** | Ensures desired state matches actual state |
| **Cloud Controller** | Integrates with cloud provider APIs |

**Worker Node Components:**

| Component | Purpose |
|-----------|---------|
| **kubelet** | Agent on each node; ensures containers are running |
| **kube-proxy** | Maintains network rules for pod communication |
| **Container Runtime** | Runs containers (containerd, CRI-O) |

---

### Q3: What is a Pod?
**Answer:**
A Pod is the **smallest deployable unit** in Kubernetes. It's a wrapper around one or more containers.

```yaml
# Simple Pod definition
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.25
      ports:
        - containerPort: 80
      resources:
        requests:
          memory: "64Mi"
          cpu: "250m"
        limits:
          memory: "128Mi"
          cpu: "500m"
```

**Key Facts:**
- Pods are **ephemeral** (temporary, can be killed/recreated)
- All containers in a pod share the same network (localhost) and storage
- Each pod gets its own **IP address**
- Usually **one container per pod** (sidecar pattern is exception)
- Never create pods directly — use Deployments

**Pod Lifecycle:**
```
Pending → Running → Succeeded/Failed
              │
              └── CrashLoopBackOff (if container keeps crashing)
```

---

### Q4: What is a Deployment?
**Answer:**
A Deployment manages the lifecycle of Pods — handles creation, scaling, and updates.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3                # Run 3 pod replicas
  selector:
    matchLabels:
      app: nginx             # Must match pod template labels
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1            # 1 extra pod during update
      maxUnavailable: 0      # 0 pods can be down during update
  template:                  # Pod template
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "200m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 3
```

**Deployment → ReplicaSet → Pods:**
```
Deployment (manages versions)
└── ReplicaSet v1 (maintains 3 replicas)
    ├── Pod 1
    ├── Pod 2
    └── Pod 3
```

---

### Q5: What are the deployment strategies in Kubernetes?
**Answer:**

| Strategy | Description | Downtime | Rollback |
|----------|-------------|----------|----------|
| **RollingUpdate** (default) | Gradually replace old pods | Zero | Easy |
| **Recreate** | Kill all old, create new | Yes | Manual |
| **Blue/Green** (manual) | Run both versions, switch traffic | Zero | Switch back |
| **Canary** (manual) | Send small % traffic to new version | Zero | Reduce to 0% |

```yaml
# Rolling Update (default)
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%          # Extra pods during update
      maxUnavailable: 25%    # Max pods that can be down

# Recreate (simpler, has downtime)
spec:
  strategy:
    type: Recreate
```

---

## SECTION 2: SERVICES & NETWORKING

### Q6: What is a Kubernetes Service?
**Answer:**
A Service provides a **stable endpoint** (IP + DNS name) to access a group of pods. Since pods are ephemeral and get new IPs, you need Services.

**Service Types:**

| Type | Description | Access From |
|------|-------------|------------|
| **ClusterIP** (default) | Internal cluster IP | Inside cluster only |
| **NodePort** | Port on each node (30000-32767) | External (Node IP:Port) |
| **LoadBalancer** | Cloud provider LB (ALB/NLB) | External (LB DNS) |
| **ExternalName** | DNS alias to external service | Inside cluster |

```yaml
# ClusterIP Service (internal)
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  type: ClusterIP
  selector:
    app: backend        # Matches pods with label app=backend
  ports:
    - port: 80          # Service port
      targetPort: 8080  # Container port

---
# NodePort Service (external - dev/testing)
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080   # Access via NodeIP:30080

---
# LoadBalancer Service (external - production)
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

**How Services find Pods:**
Services use **labels and selectors** to discover pods:
```
Service (selector: app=web)  →  finds all Pods with label app=web
```

---

### Q7: What is an Ingress?
**Answer:**
Ingress manages **external HTTP/HTTPS access** to services. It provides URL routing, SSL termination, and name-based virtual hosting.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - myapp.example.com
      secretName: tls-secret
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-svc
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-svc
                port:
                  number: 80
```

```
Internet → Ingress Controller (Nginx/ALB) → Ingress Rules → Services → Pods

                    myapp.example.com
                          │
                    ┌─────┴──────┐
                    │  Ingress   │
                    └─────┬──────┘
                /api      │      /
        ┌─────────┐    ┌─────────┐
        │ backend │    │frontend │
        │ service │    │service  │
        └────┬────┘    └────┬────┘
        ┌────┴────┐    ┌────┴────┐
        │ backend │    │frontend │
        │  pods   │    │  pods   │
        └─────────┘    └─────────┘
```

---

## SECTION 3: CONFIGURATION & STORAGE

### Q8: What are ConfigMaps and Secrets?
**Answer:**

**ConfigMap** — Stores non-sensitive configuration data:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_HOST: "db.example.com"
  DATABASE_PORT: "5432"
  APP_MODE: "production"
  nginx.conf: |
    server {
      listen 80;
      location / {
        proxy_pass http://backend:8080;
      }
    }
```

**Secret** — Stores sensitive data (base64 encoded):
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  DB_PASSWORD: cGFzc3dvcmQxMjM=    # base64 of "password123"
  API_KEY: bXlzZWNyZXRrZXk=         # base64 of "mysecretkey"
```

**Using in Pods:**
```yaml
spec:
  containers:
    - name: app
      image: myapp:1.0
      # As environment variables
      envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: app-secrets
      # Or individual keys
      env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: DATABASE_HOST
      # As mounted files
      volumeMounts:
        - name: config-volume
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf
  volumes:
    - name: config-volume
      configMap:
        name: app-config
```

---

### Q9: What are PersistentVolumes (PV) and PersistentVolumeClaims (PVC)?
**Answer:**

```
Cluster Admin creates PV → Developer creates PVC → Pod uses PVC
(available storage)        (request for storage)   (mount the volume)
```

```yaml
# PersistentVolume (cluster-level, created by admin)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce      # RWO: single node read-write
  storageClassName: gp2
  awsElasticBlockStore:
    volumeID: vol-1234567890
    fsType: ext4

---
# PersistentVolumeClaim (namespace-level, created by developer)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: gp2

---
# Pod using PVC
spec:
  containers:
    - name: app
      volumeMounts:
        - mountPath: /data
          name: storage
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: my-pvc
```

**Access Modes:**
- **ReadWriteOnce (RWO)** — Single node read-write
- **ReadOnlyMany (ROX)** — Multiple nodes read-only
- **ReadWriteMany (RWX)** — Multiple nodes read-write (e.g., EFS)

---

## SECTION 4: NAMESPACES & RBAC

### Q10: What are Namespaces?
**Answer:**
Namespaces provide **logical isolation** within a cluster. Like folders for K8s resources.

```bash
# Default namespaces
kubectl get namespaces
# default          — where resources go if no namespace specified
# kube-system      — K8s system components (DNS, proxy, etc.)
# kube-public      — Public resources
# kube-node-lease  — Node heartbeats

# Create namespace
kubectl create namespace development
kubectl create namespace production

# Deploy to specific namespace
kubectl apply -f deployment.yaml -n production

# Set default namespace
kubectl config set-context --current --namespace=production
```

**Use Cases:**
- Environment separation (dev, staging, prod)
- Team isolation
- Resource quotas per team

---

### Q11: What is RBAC?
**Answer:**
**RBAC (Role-Based Access Control)** controls who can do what in the cluster.

```
User/ServiceAccount → RoleBinding → Role → Permissions
```

```yaml
# Role (namespace-scoped permissions)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: development
  name: developer-role
rules:
  - apiGroups: ["", "apps"]
    resources: ["pods", "deployments", "services"]
    verbs: ["get", "list", "watch", "create", "update", "delete"]
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "list"]      # Read-only for secrets

---
# RoleBinding (binds Role to User)
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: development
subjects:
  - kind: User
    name: john
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer-role
  apiGroup: rbac.authorization.k8s.io
```

**Role vs ClusterRole:**
- **Role** — Namespace-scoped (access within one namespace)
- **ClusterRole** — Cluster-wide (across all namespaces)

---

## SECTION 5: KUBECTL COMMANDS

### Q12: Essential kubectl commands.
**Answer:**

```bash
# === CLUSTER INFO ===
kubectl cluster-info                    # Cluster details
kubectl get nodes                       # List nodes
kubectl get nodes -o wide               # Detailed node info
kubectl top nodes                       # Node resource usage
kubectl top pods                        # Pod resource usage

# === PODS ===
kubectl get pods                        # List pods
kubectl get pods -o wide                # With IP & node info
kubectl get pods -A                     # All namespaces
kubectl get pods -l app=nginx           # Filter by label
kubectl describe pod nginx-pod          # Detailed info
kubectl logs nginx-pod                  # View logs
kubectl logs nginx-pod -f               # Follow logs
kubectl logs nginx-pod -c sidecar       # Specific container
kubectl logs nginx-pod --previous       # Previous container (crash)
kubectl exec -it nginx-pod -- bash      # Shell into pod
kubectl port-forward pod/nginx 8080:80  # Forward port locally
kubectl delete pod nginx-pod            # Delete pod

# === DEPLOYMENTS ===
kubectl get deployments                 # List deployments
kubectl create deployment nginx --image=nginx:1.25
kubectl scale deployment nginx --replicas=5
kubectl set image deployment/nginx nginx=nginx:1.26   # Update image
kubectl rollout status deployment/nginx               # Watch rollout
kubectl rollout history deployment/nginx               # History
kubectl rollout undo deployment/nginx                  # Rollback
kubectl rollout undo deployment/nginx --to-revision=2  # Rollback to specific

# === SERVICES ===
kubectl get services                    # List services
kubectl expose deployment nginx --port=80 --type=LoadBalancer
kubectl get endpoints                   # See pod IPs behind service

# === CONFIG & SECRETS ===
kubectl get configmaps
kubectl get secrets
kubectl create configmap my-config --from-literal=KEY=VALUE
kubectl create secret generic my-secret --from-literal=PASSWORD=abc123

# === APPLY & DELETE ===
kubectl apply -f manifest.yaml          # Create/update resource
kubectl delete -f manifest.yaml         # Delete resource
kubectl apply -f ./manifests/           # Apply entire directory
kubectl diff -f manifest.yaml           # Preview changes

# === DEBUGGING ===
kubectl describe pod <name>             # Events, conditions
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl run debug --image=busybox -it --rm -- sh   # Temporary debug pod
```

---

## SECTION 6: PROBES & HEALTH CHECKS

### Q13: Explain Liveness, Readiness, and Startup probes.
**Answer:**

| Probe | Purpose | On Failure |
|-------|---------|------------|
| **Liveness** | Is the container still alive? | **Restart** container |
| **Readiness** | Is it ready to serve traffic? | **Remove** from Service endpoints |
| **Startup** | Has the app started successfully? | **Restart** (protects slow-starting apps) |

```yaml
spec:
  containers:
    - name: app
      image: myapp:1.0
      
      # Liveness Probe — restart if unhealthy
      livenessProbe:
        httpGet:
          path: /healthz
          port: 8080
        initialDelaySeconds: 15    # Wait before first check
        periodSeconds: 10          # Check every 10s
        failureThreshold: 3        # Restart after 3 failures
      
      # Readiness Probe — remove from LB if not ready
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 3
      
      # Startup Probe — for slow-starting apps
      startupProbe:
        httpGet:
          path: /healthz
          port: 8080
        failureThreshold: 30
        periodSeconds: 10          # 30 × 10s = 5 min to start
```

**Probe Types:**
```yaml
# HTTP GET
httpGet:
  path: /health
  port: 8080

# TCP Socket
tcpSocket:
  port: 3306

# Command
exec:
  command: ["cat", "/tmp/healthy"]
```

---

## SECTION 7: HELM

### Q14: What is Helm?
**Answer:**
Helm is a **package manager for Kubernetes** — like apt for Ubuntu or yum for RHEL.

- **Chart** = Package of K8s manifests (templates + values)
- **Release** = Installed instance of a chart
- **Repository** = Collection of charts

```bash
# Add repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Search for charts
helm search repo nginx

# Install a chart
helm install my-nginx bitnami/nginx
helm install my-nginx bitnami/nginx --values custom-values.yaml
helm install my-nginx bitnami/nginx --set replicaCount=3

# Manage releases
helm list                         # List installed releases
helm status my-nginx              # Release status
helm upgrade my-nginx bitnami/nginx --set replicaCount=5
helm rollback my-nginx 1          # Rollback to revision 1
helm uninstall my-nginx           # Delete release

# Create your own chart
helm create mychart               # Scaffold a chart
helm template mychart             # Render templates (dry-run)
helm install mychart ./mychart    # Install local chart
```

---

## SECTION 8: EKS (Elastic Kubernetes Service)

### Q15: What is EKS and how does it differ from self-managed K8s?
**Answer:**
EKS is **AWS-managed Kubernetes** — AWS manages the control plane (API server, etcd, etc.).

| Feature | EKS | Self-Managed |
|---------|-----|-------------|
| Control Plane | AWS manages | You manage |
| Updates | AWS handles | You handle |
| etcd | Managed by AWS | You backup/maintain |
| Cost | ~$0.10/hr per cluster + worker nodes | Only server costs |
| Integration | Native AWS (ALB, IAM, ECR, CloudWatch) | Manual setup |
| Worker Nodes | EC2, Fargate, or both | EC2 only |

```bash
# Create EKS cluster (using eksctl)
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --nodegroup-name workers \
  --node-type t3.medium \
  --nodes 3

# Connect kubectl
aws eks update-kubeconfig --name my-cluster --region us-east-1

# Verify
kubectl get nodes
```

---

## SECTION 9: SCENARIO-BASED QUESTIONS

### Q16: A pod is stuck in CrashLoopBackOff. How do you debug?
**Answer:**
```bash
# 1. Check pod status
kubectl get pods
# STATUS: CrashLoopBackOff

# 2. Describe pod (check events)
kubectl describe pod <name>
# Look at Events section, Reason, Message

# 3. Check logs
kubectl logs <pod-name>
kubectl logs <pod-name> --previous     # Logs from crashed container

# 4. Common causes:
# - Application error (bad code, missing config)
# - Missing environment variables
# - Missing secrets/configmaps
# - Image pull error (wrong image name/tag)
# - Insufficient resources (OOMKilled)
# - Failed health checks (liveness probe)
# - Permission problems

# 5. Debug interactively
kubectl run debug --image=<same-image> -it --rm -- sh
# Or override entrypoint
kubectl debug <pod-name> -it --image=busybox
```

### Q17: A pod is stuck in Pending state. Why?
**Answer:**
```bash
kubectl describe pod <name>
# Check Events section

# Common causes:
# 1. Insufficient resources — No node has enough CPU/memory
#    → Solution: Add nodes or reduce resource requests

# 2. No matching node — nodeSelector/affinity doesn't match any node
#    → Solution: Fix labels on nodes or selectors

# 3. PVC not bound — Storage not available
#    → Solution: Create PV or fix storage class

# 4. Image pull error — Can't download image
#    → Solution: Fix image name, add imagePullSecrets

# 5. Taints — Nodes have taints, pod lacks tolerations
#    → Solution: Add tolerations or remove taints
```

### Q18: How do you perform a zero-downtime deployment?
**Answer:**
```yaml
# 1. Use RollingUpdate strategy
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0     # Never take down existing pods

# 2. Configure readiness probes (critical!)
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5

# 3. Use preStop hook for graceful shutdown
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 15"]

# 4. Set terminationGracePeriodSeconds
spec:
  terminationGracePeriodSeconds: 30
```

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| Pod | Smallest unit, one or more containers |
| Deployment | Manages pod replicas, updates, rollbacks |
| Service | Stable endpoint (ClusterIP, NodePort, LoadBalancer) |
| Ingress | HTTP/HTTPS routing, SSL termination |
| ConfigMap | Non-sensitive config data |
| Secret | Sensitive data (base64 encoded) |
| PV/PVC | Persistent storage |
| Namespace | Logical isolation |
| RBAC | Access control (Role + RoleBinding) |
| Liveness Probe | Restart if unhealthy |
| Readiness Probe | Remove from LB if not ready |
| Helm | Package manager for K8s |
| EKS | AWS-managed Kubernetes |
| kubectl | K8s CLI tool |
| Labels/Selectors | How Services find Pods |

---
