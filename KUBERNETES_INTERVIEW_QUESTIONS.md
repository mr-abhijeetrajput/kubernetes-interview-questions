# Kubernetes Interview Questions - Complete Guide

<div align="center">
  <img src="https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.png" alt="Kubernetes Logo" width="300"/>
</div>

A comprehensive collection of **80 Kubernetes interview questions** with detailed answers, practical examples, and YAML configurations for DevOps and Site Reliability Engineering roles.

## Table of Contents

- [Basic Concepts (8 Questions)](#basic-concepts)
- [Kubernetes Architecture (8 Questions)](#kubernetes-architecture)
- [Pods and Workloads (8 Questions)](#pods-and-workloads)
- [Services and Networking (8 Questions)](#services-and-networking)
- [Storage and Volumes (8 Questions)](#storage-and-volumes)
- [Configuration Management (8 Questions)](#configuration-management)
- [Security (8 Questions)](#security)
- [Monitoring and Logging (8 Questions)](#monitoring-and-logging)
- [Advanced Topics (8 Questions)](#advanced-topics)
- [Practical Scenarios (8 Questions)](#practical-scenarios)

---

# Basic Concepts

## 1. What is Kubernetes and how does it differ from Docker?

### Answer:
Kubernetes is a container orchestration platform that automates deployment, scaling, and management of containerized applications. Docker is a containerization platform, while Kubernetes orchestrates containers.

### Key Differences:

| Aspect | Docker | Kubernetes |
|--------|--------|------------|
| **Purpose** | Containerization | Container Orchestration |
| **Scope** | Single host | Multi-host clusters |
| **Scaling** | Manual | Automatic |
| **Load Balancing** | Basic | Advanced with Services |
| **Self-healing** | No | Yes |
| **Storage** | Volumes | Persistent Volumes |

### Kubernetes Architecture:
```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                           Kubernetes Cluster                                        │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────────────┐    │
│  │                        Control Plane                                        │    │
│  │                                                                             │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │    │
│  │  │ API Server  │  │   etcd      │  │ Scheduler   │  │ Controller  │         │    │
│  │  │             │  │             │  │             │  │  Manager    │         │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘         │    │
│  └─────────────────────────────────────────────────────────────────────────────┘    │
│                                                                                     │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐                  │
│  │     Node 1      │    │     Node 2      │    │     Node 3      │                  │
│  │                 │    │                 │    │                 │                  │
│  │ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │                  │
│  │ │   kubelet   │ │    │ │   kubelet   │ │    │ │   kubelet   │ │                  │
│  │ │ kube-proxy  │ │    │ │ kube-proxy  │ │    │ │ kube-proxy  │ │                  │
│  │ │   runtime   │ │    │ │   runtime   │ │    │ │   runtime   │ │                  │
│  │ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │                  │
│  │                 │    │                 │    │                 │                  │
│  │ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │                  │
│  │ │    Pods     │ │    │ │    Pods     │ │    │ │    Pods     │ │                  │
│  │ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │                  │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘                  │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

### When to Use:
- **Docker**: Single-host applications, development, simple deployments
- **Kubernetes**: Multi-host clusters, production workloads, complex applications

## 2. Explain Kubernetes architecture and main components

### Answer:
Kubernetes follows a master-worker architecture with a control plane managing worker nodes.

### Control Plane Components:

#### 1. API Server (kube-apiserver)
- **Purpose**: Central management component, REST API endpoint
- **Functions**: Authentication, authorization, validation, admission control

```bash
# Check API server status
kubectl get componentstatuses
kubectl cluster-info
```

#### 2. etcd
- **Purpose**: Distributed key-value store for cluster state
- **Functions**: Stores all cluster data, configuration, secrets

```bash
# Check etcd health
kubectl get pods -n kube-system | grep etcd
```

#### 3. Scheduler (kube-scheduler)
- **Purpose**: Assigns pods to nodes
- **Functions**: Resource-aware scheduling, constraints, affinity rules

#### 4. Controller Manager (kube-controller-manager)
- **Purpose**: Runs controller processes
- **Functions**: Node controller, replication controller, endpoints controller

### Node Components:

#### 1. kubelet
- **Purpose**: Node agent that communicates with control plane
- **Functions**: Pod lifecycle management, health checks, resource reporting

#### 2. kube-proxy
- **Purpose**: Network proxy for Kubernetes services
- **Functions**: Load balancing, service discovery, network rules

#### 3. Container Runtime
- **Purpose**: Runs containers (Docker, containerd, CRI-O)
- **Functions**: Image management, container lifecycle

## 3. What is a Pod and why is it the smallest deployable unit?

### Answer:
A Pod is the smallest deployable unit in Kubernetes that can contain one or more containers sharing the same network and storage.

### Pod Characteristics:
- **Shared Network**: All containers share the same IP address and port space
- **Shared Storage**: Volumes can be mounted and shared between containers
- **Atomic Unit**: Pods are created, scheduled, and destroyed as a unit
- **Co-located**: Containers in a pod are always scheduled on the same node

### Pod Lifecycle:
```
Pending → Running → Succeeded/Failed
```

### Basic Pod YAML:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.21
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

### Multi-container Pod:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  - name: web
    image: nginx:1.21
    ports:
    - containerPort: 80
  - name: sidecar
    image: busybox
    command: ['sh', '-c', 'while true; do echo "Sidecar running"; sleep 30; done']
```

### Pod Management:
```bash
# Create pod
kubectl apply -f pod.yaml

# List pods
kubectl get pods

# Describe pod
kubectl describe pod nginx-pod

# Get pod logs
kubectl logs nginx-pod

# Execute command in pod
kubectl exec -it nginx-pod -- /bin/bash

# Delete pod
kubectl delete pod nginx-pod
```

## 4. How do you create and manage Kubernetes resources?

### Answer:
Kubernetes resources can be managed using kubectl commands and YAML manifests.

### Resource Management Methods:

#### 1. Imperative Commands
```bash
# Create deployment
kubectl create deployment nginx --image=nginx:1.21

# Expose deployment
kubectl expose deployment nginx --port=80 --type=ClusterIP

# Scale deployment
kubectl scale deployment nginx --replicas=3

# Update image
kubectl set image deployment/nginx nginx=nginx:1.22
```

#### 2. Declarative YAML
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

#### 3. Resource Management Commands
```bash
# Apply configuration
kubectl apply -f deployment.yaml

# Get resources
kubectl get deployments
kubectl get pods
kubectl get services

# Describe resources
kubectl describe deployment nginx-deployment

# Edit resources
kubectl edit deployment nginx-deployment

# Delete resources
kubectl delete -f deployment.yaml
kubectl delete deployment nginx-deployment
```

### Resource Types:
- **Workloads**: Pod, Deployment, StatefulSet, DaemonSet, Job, CronJob
- **Services**: Service, Ingress, NetworkPolicy
- **Config**: ConfigMap, Secret
- **Storage**: PersistentVolume, PersistentVolumeClaim, StorageClass

## 5. What are Kubernetes namespaces and when to use them?

### Answer:
Namespaces provide a way to divide cluster resources between multiple users, teams, or environments.

### Namespace Benefits:
- **Resource Isolation**: Separate resources by environment or team
- **Access Control**: RBAC can be applied per namespace
- **Resource Quotas**: Limit resource usage per namespace
- **DNS Scoping**: Services have namespace-scoped DNS names

### Default Namespaces:
```bash
# List namespaces
kubectl get namespaces

# Default namespaces:
# default - Default namespace for objects with no namespace
# kube-system - System components
# kube-public - Public resources
# kube-node-lease - Node heartbeat data
```

### Creating Namespaces:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: development
  labels:
    environment: dev
```

```bash
# Create namespace
kubectl create namespace development
kubectl apply -f namespace.yaml

# Set default namespace
kubectl config set-context --current --namespace=development

# Deploy to specific namespace
kubectl apply -f deployment.yaml -n development
```

### Resource Quotas:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: development
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "10"
    services: "5"
```

### When to Use Namespaces:
- **Multi-tenancy**: Different teams or projects
- **Environment separation**: dev, staging, production
- **Resource isolation**: Prevent resource conflicts
- **Access control**: Different permissions per namespace

## 6. Explain the difference between Deployment and ReplicaSet

### Answer:
Deployment manages ReplicaSets and provides declarative updates to pods, while ReplicaSet ensures a specified number of pod replicas are running.

### Relationship:
```
Deployment → ReplicaSet → Pods
```

### ReplicaSet:
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
```

### Deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
```

### Key Differences:

| Aspect | ReplicaSet | Deployment |
|--------|------------|------------|
| **Purpose** | Maintains pod replicas | Manages ReplicaSets |
| **Updates** | Manual replacement | Rolling updates |
| **Rollback** | Not supported | Automatic rollback |
| **History** | No version history | Maintains revision history |
| **Use Case** | Low-level control | Production deployments |

### Deployment Advantages:
```bash
# Rolling update
kubectl set image deployment/nginx-deployment nginx=nginx:1.22

# Check rollout status
kubectl rollout status deployment/nginx-deployment

# Rollback to previous version
kubectl rollout undo deployment/nginx-deployment

# View rollout history
kubectl rollout history deployment/nginx-deployment
```

## 7. What is a Kubernetes Service and its types?

### Answer:
A Service is an abstraction that defines a logical set of pods and a policy to access them, providing stable networking for dynamic pod environments.

### Service Types:

#### 1. ClusterIP (Default)
- **Purpose**: Internal cluster communication
- **Access**: Only within cluster
- **Use Case**: Internal microservices

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-clusterip
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

### Key Points:
- `sessionAffinity: ClientIP` for sticky sessions when needed.
- Check selectors and ports alignment; mismatches yield no endpoints.

#### 2. NodePort
- **Purpose**: External access via node IP
- **Access**: <NodeIP>:<NodePort>
- **Use Case**: Development, testing

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

#### 3. LoadBalancer
- **Purpose**: External access via cloud load balancer
- **Access**: External IP provided by cloud provider
- **Use Case**: Production external services

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

#### 4. ExternalName
- **Purpose**: Maps service to external DNS name
- **Access**: DNS CNAME record
- **Use Case**: External service integration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-service
spec:
  type: ExternalName
  externalName: api.example.com
```

### Service Discovery:
```bash
# DNS resolution within cluster
# <service-name>.<namespace>.svc.cluster.local
# Example: nginx-service.default.svc.cluster.local
```

## 8. How do you troubleshoot Kubernetes applications?

### Answer:
Kubernetes troubleshooting involves checking pods, services, logs, events, and resource usage.

### Troubleshooting Steps:

#### 1. Check Pod Status
```bash
# List pods with status
kubectl get pods -o wide

# Describe pod for events
kubectl describe pod <pod-name>

# Check pod logs
kubectl logs <pod-name>
kubectl logs <pod-name> -c <container-name>  # Multi-container pod
kubectl logs <pod-name> --previous  # Previous container logs
```

#### 2. Check Events
```bash
# Cluster events
kubectl get events --sort-by=.metadata.creationTimestamp

# Namespace events
kubectl get events -n <namespace>

# Pod-specific events
kubectl describe pod <pod-name>
```

#### 3. Resource Issues
```bash
# Check node resources
kubectl top nodes
kubectl describe node <node-name>

# Check pod resources
kubectl top pods
kubectl describe pod <pod-name>
```

#### 4. Network Troubleshooting
```bash
# Check services
kubectl get services
kubectl describe service <service-name>

# Test connectivity
kubectl exec -it <pod-name> -- nslookup <service-name>
kubectl exec -it <pod-name> -- curl <service-name>
```

#### 5. Common Issues and Solutions:

**Pod Stuck in Pending:**
```bash
# Check node resources
kubectl describe node

# Check pod events
kubectl describe pod <pod-name>

# Common causes: Resource constraints, node selector, taints
```

**Pod CrashLoopBackOff:**
```bash
# Check logs
kubectl logs <pod-name> --previous

# Check liveness/readiness probes
kubectl describe pod <pod-name>

# Common causes: Application errors, probe failures, resource limits
```

**Service Not Accessible:**
```bash
# Check service endpoints
kubectl get endpoints <service-name>

# Check pod labels and service selector
kubectl get pods --show-labels
kubectl describe service <service-name>
```
---

# Kubernetes Architecture

## 1. Explain the Kubernetes control plane components

### Answer:
The control plane keeps the cluster in the shape you asked for and makes decisions for the whole cluster. Main parts: API Server (front door), etcd (database), Scheduler (picks nodes), Controller Manager (keeps things on track), and sometimes a Cloud Controller Manager. In production, you run more than one of these for high availability.

### Components and Responsibilities:

#### 1) API Server (`kube-apiserver`)
- Front door for all requests; checks them and stores data in etcd
- Handles authn/authz, admission, and serves discovery

```bash
# Check API server endpoints and health
kubectl cluster-info
kubectl get --raw /livez
kubectl get --raw /readyz?verbose
```

#### 2) etcd
- Strongly consistent key-value store for all cluster state
- Needs a majority of members up; take backups and defragment often

```bash
# Confirm etcd pods on managed control planes
kubectl -n kube-system get pods -l component=etcd
```

#### 3) Scheduler (`kube-scheduler`)
- Assigns unscheduled Pods to Nodes based on constraints and scoring
- Considers resource requests/limits, topology, affinity/anti-affinity, taints/tolerations

#### 4) Controller Manager (`kube-controller-manager`)
- Runs small loops that fix drift between what you want and what exists
- Covers Deployments/ReplicaSets, Jobs/CronJobs, Nodes, and more

#### 5) Cloud Controller Manager (optional)
- Integrates with cloud provider APIs (load balancers, nodes, routes)

### HA Notes:
- Run multiple API servers behind a virtual IP or load balancer
- Run etcd as a multi-member cluster (odd count; 3 or 5)

### Key Points:
- **Declarative vs Reconciliation**: Emphasize desired state + controllers.
- **Where state lives**: Only etcd is source of truth.
- **Scaling control plane**: stateless API servers; stateful etcd.

### Pitfalls:
- Neglecting etcd backups/defrag → performance/data loss risk.
- Single control plane API behind single point of failure.

### Follow-ups:
- Compare kube-controller-manager vs custom operators.
- Explain admission control (mutating/validating) order.

---

## 2. What is etcd and its role in Kubernetes?

### Answer:
etcd is a distributed, strongly consistent key-value store that persists all Kubernetes cluster state (objects, configurations, leases). It forms a fault-tolerant storage cluster and uses the Raft consensus algorithm to ensure correctness under failures.

### Distributed Storage
- Runs as a cluster of members (prefer odd counts: 3 or 5) and tolerates failures as long as a majority (quorum) is available.
- Members should reside in independent failure domains with low-latency links; avoid cross-region clusters unless absolutely necessary.
- Only the API server should access etcd; isolate it from workload traffic and restrict network access.

### Consistency
- Uses Raft for leader election, log replication, and linearizable reads/writes.
- Writes require a quorum; reads can be served as linearizable (strong) or serializable (faster, potentially stale).
- Kubernetes relies on strong consistency for critical operations (admission, updates), so etcd health and latency directly impact API availability.

### Backup and Restore
- Take regular snapshots and test that you can restore them.
- Keep snapshots outside the cluster and encrypt them.
- Rotate certificates and defragment etcd regularly.
- When restoring, start with a clean data folder and correct member IDs.

### Operations and Best Practices:
- Use an odd number of members; ensure network reliability and low latency
- Regular backups, defragmentation, and certificate rotation
- Isolate etcd from workload traffic; restrict network access

```bash
# Back up etcd on a stacked control plane (example paths vary by distro)
ETCDCTL_API=3 \
etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /backup/etcd-$(date +%F).db

# Validate snapshot
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-YYYY-MM-DD.db
```

### Key Points:
- **Consistency**: Linearizable reads/writes; strong consistency over availability.
- **Quorum math**: Majority of N members required; prefer 3 or 5 nodes.
- **Latency sensitive**: Put members close; avoid cross-region unless needed.

### Pitfalls:
- No regular snapshot/restore drills; restores fail under pressure.
- Disk IO starvation (shared volumes) leads to cluster instability.

### Follow-ups:
- etcd compaction vs defragmentation differences.
- TLS cert rotation and client auth for kube-apiserver ↔ etcd.

---

## 3. How does the Kubernetes scheduler work?

### Answer:
The scheduler picks a Node for each pending Pod. First it filters out Nodes that do not fit (not enough CPU/memory, taints, rules). Then it scores the remaining Nodes and chooses the best one. Finally, it binds the Pod to that Node.

### Key Inputs:
- Pod specs: resource requests/limits, topology spread, affinity/anti-affinity
- Node conditions: free resources, taints/tolerations, topology, constraints
- Extensibility: scheduler profiles/plugins; priorities/preemption

```bash
# Inspect scheduling decisions via events
kubectl describe pod <pod>

# Example: demonstrate taints/tolerations
kubectl taint nodes <node> dedicated=workloads:NoSchedule
# Pod must specify a matching toleration to schedule on that node
```

```yaml
# Example: requiredDuringScheduling affinity
apiVersion: v1
kind: Pod
metadata:
  name: affinity-demo
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values: [us-east1-b]
  containers:
  - name: app
    image: nginx:1.25
```

### Key Points:
- **Phases**: Filter (predicates) → Score (priorities) → Bind.
- **Preemption**: Evicts lower-priority pods to schedule higher-priority ones.
- **Constraints**: Taints/tolerations, affinity/anti-affinity, topology spread.

### Pitfalls:
- Missing requests/limits causes noisy neighbor issues and poor scheduling.
- Overly strict affinity rules leading to unschedulable pods.

### Follow-ups:
- Custom scheduler profiles/plugins (v1.19+ framework).
- Priority classes and preemption tuning.

---

## 4. What are Kubernetes controllers and how do they work?

### Answer:
Controllers are small loops that compare what you asked for (spec) with what exists (status) and take steps to fix the difference. This is how Deployments create or remove Pods automatically to match your desired count.

### Examples:
- Deployment → manages ReplicaSets → manages Pods
- Job/CronJob → runs one-off/scheduled workloads
- StatefulSet → ordered, stable network identities and storage
- Node controller → tracks node heartbeats and readiness

```text
loop {
  desired = readSpec()
  observed = readStatus()
  diff = compare(desired, observed)
  if diff != empty { actToReduce(diff) }
  sleep(short_interval)
}
```

### Key Points:
- **Level-based loops**: Idempotent reconciliation; avoid edge-triggered assumptions.
- **Ownership/labels**: Owners set `ownerReferences`; selectors target labels.

### Pitfalls:
- Manually editing controlled fields (Deployment template) gets overwritten.
- Confusing status vs spec; only edit spec.

### Follow-ups:
- Operators: domain-specific controllers managing CRDs.
- Finalizers to orchestrate deletion workflows.

---

## 5. Explain the Kubernetes networking model

### Answer:
Kubernetes assumes a flat, routable Pod network: every Pod gets an IP, Pods can reach each other without NAT, and Nodes can reach Pods. CNI plugins implement this (e.g., Calico, Cilium, Flannel, Weave).

### Core Pieces:
- Pod networking via CNI
- Service virtual IPs exposed via kube-proxy (iptables/ipvs) or eBPF dataplanes
- Cluster DNS for service discovery

```text
Pod IPs: routable within the cluster
Service ClusterIP: stable virtual IP load-balancing to Pod endpoints
Ingress: HTTP(S) routing to Services (via Ingress Controller)
```

```bash
# Inspect service endpoints
kubectl get svc,ep -n <ns>

# Validate DNS inside a Pod
kubectl exec -it <pod> -- nslookup <service>.<ns>
```

### Key Points:
- **Assumptions**: Pod-to-Pod without NAT; Nodes ↔ Pods routable.
- **Abstractions**: Pod IP, Service VIP, Ingress routes L7.
- **Data plane**: iptables/ipvs/eBPF depending on CNI/kube-proxy mode.

### Pitfalls:
- Mismatched Service selectors → no endpoints.
- NodePort blocked by firewalls or cloud NACLs.

### Follow-ups:
- EndpointSlice vs Endpoints; topology-aware routing.
- Service types vs Gateway API vs Ingress.

---

## 6. How does Kubernetes handle high availability (HA)?

### Answer:
Kubernetes achieves HA with replicated control plane components, a multi-member etcd cluster, and resilient worker nodes. External load balancers or virtual IPs provide a stable API endpoint.

### Patterns:
- Control plane: 3 API servers behind a load balancer; 3 etcd members (or 5 for larger)
- etcd: odd quorum, separate failure domains; regular backups
- Nodes: PodDisruptionBudgets, anti-affinity, multiple replicas per workload

```bash
# Example: check control plane pods on self-hosted installations
kubectl -n kube-system get pods -o wide | grep -E 'kube-apiserver|kube-scheduler|controller-manager|etcd'
```

### Key Points:
- **Quorum**: etcd majority must be available for writes.
- **Spread**: Separate failure domains for control plane and etcd.
- **Workloads**: Use PDBs, multiple replicas, anti-affinity.

### Pitfalls:
- Single LB or VIP without redundancy.
- Skipping regular etcd snapshot verification.

### Follow-ups:
- Stacked vs external etcd topologies.
- Control plane upgrades with zero downtime.

---

## 7. What is the role of kubelet and kube-proxy?

### Answer:
#### kubelet
- Node agent; registers the Node, runs and monitors Pods/containers via the CRI, reports status, executes probes

#### kube-proxy
- Programs Service networking rules (iptables/ipvs) to load-balance traffic to Pod endpoints (or replaced by eBPF in some CNIs)

```bash
# Debugging on a node (permissions vary)
systemctl status kubelet
journalctl -u kubelet -e

# Observe proxy mode
kubectl -n kube-system get ds kube-proxy -o yaml | grep -i mode -n
```

### Key Points:
- **kubelet**: Executes PodSpecs via CRI, runs probes, reports status.
- **kube-proxy**: Programs Service load-balancing; may be replaced by eBPF dataplanes.

### Pitfalls:
- Disabling kube-proxy without an alternative dataplane.
- Incorrect probes causing restarts (CrashLoopBackOff).

### Follow-ups:
- CNI vs kube-proxy responsibilities.
- Static pods managed by kubelet on control plane nodes.

---

## 8. How do you secure Kubernetes cluster communication?

### Answer:
Use TLS for all control plane communications, enable RBAC, restrict anonymous access, encrypt Secrets at rest, implement NetworkPolicies, and rotate certificates/credentials.

### Practices and Examples:
- mTLS between components; use strong CA and short-lived certs
- RBAC: grant least privilege to users/service accounts
- Admission: use validating/mutating webhooks and Pod Security standards
- NetworkPolicies: restrict Pod-to-Pod and ingress/egress traffic
- Encrypt Secrets at rest via `EncryptionConfiguration`

```yaml
# Example: enable encryption at rest for Secrets
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: [secrets]
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <base64-encoded-32-byte-key>
  - identity: {}
```

```bash
# Validate RBAC for a user
kubectl auth can-i create deployments --as user@example.com -n dev

# List NetworkPolicies
kubectl get networkpolicies -A
```

### Key Points:
- **RBAC**: Default deny; grant least privilege.
- **TLS everywhere**: API server, etcd, webhook servers.
- **Secrets**: Encrypt at rest + restrict access; avoid plain env vars.

### Pitfalls:
- Anonymous/legacy auth left enabled.
- Wide role bindings (cluster-admin) to service accounts.

### Follow-ups:
- Pod Security levels (baseline/restricted) vs legacy PSP.
- Admission chains and policy engines (Gatekeeper/Kyverno).

---

# Pods and Workloads

## 1. How do you create and manage Pods effectively?

### Answer:
Pods are the atomic unit of scheduling. Use Deployments (or StatefulSets/DaemonSets) for lifecycle management; use resource requests/limits, probes, and labels/annotations for operability.

### Best Practices:
- Define resource requests/limits to enable fair scheduling and eviction protections
- Add readiness/liveness probes for health; prefer HTTP/TCP over exec when possible
- Use labels and annotations for selection and metadata

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
    app: web
spec:
  containers:
  - name: web
    image: nginx:1.25
    ports:
    - containerPort: 80
    resources:
      requests:
        cpu: "200m"
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 3
      periodSeconds: 5
    livenessProbe:
      tcpSocket:
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 10
```

```bash
kubectl apply -f pod.yaml
kubectl get pods -o wide
kubectl describe pod web-pod
kubectl logs web-pod
```

### Key Points:
- Requests/limits enable proper scheduling and autoscaling.
- Readiness vs Liveness: gate traffic vs restart crashed/unhealthy.
- Labels drive selection for Services, HPAs, and controllers.

### Pitfalls:
- No readiness probe → traffic sent to unready pods.
- Overcommitting memory without limits → OOMKills.

### Follow-ups:
- Startup probes for slow apps.
- PodPriorities and QoS classes (Guaranteed/Burstable/BestEffort).

---

## 2. What are init containers and sidecar patterns?

### Answer:
Init containers run to completion before app containers start; sidecars run alongside the main container to provide auxiliary features (e.g., logging, proxies).

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-sidecar-demo
spec:
  initContainers:
  - name: init-db
    image: busybox
    command: ['sh','-c','echo preparing... && sleep 3']
  containers:
  - name: app
    image: nginx:1.25
  - name: sidecar-log
    image: busybox
    command: ['sh','-c','tail -n+1 -F /var/log/app.log']
    volumeMounts:
    - name: logs
      mountPath: /var/log
  volumes:
  - name: logs
    emptyDir: {}
```

### Key Points:
- Init containers: strict ordering, run-to-completion setup tasks.
- Sidecars: shared volumes/network; avoid tight coupling when possible.

### Pitfalls:
- Sidecar termination prevents Pod termination (e.g., foreground processes).
- Long init container blocks readiness for entire Pod.

### Follow-ups:
- Distinguish ambassador/adapter/logging sidecar patterns.
- Alternatives: init jobs, preStop hooks, or externalized init.

---

## 3. Explain Deployment strategies in Kubernetes

### Answer:
Deployments support RollingUpdate by default; advanced strategies include Blue-Green and Canary (via multiple Deployments/Services or progressive delivery tools).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:1.25
        ports:
        - containerPort: 80
```

```bash
# Update image (rolling)
kubectl set image deployment/web-deployment web=nginx:1.25.3
kubectl rollout status deployment/web-deployment
kubectl rollout undo deployment/web-deployment
```

### Key Points:
- RollingUpdate default; tune surge/unavailable for SLOs.
- Blue-Green/Canary require traffic splitting (Services/Ingress) or tooling.

### Pitfalls:
- Ignoring readiness gates and probes → serving broken versions.
- Not using `maxUnavailable=0` for zero-downtime critical paths.

### Follow-ups:
- Progressive delivery with Argo Rollouts/Flagger.
- Partitioned rollouts for StatefulSets.

---

## 4. How do you implement horizontal pod autoscaling?

### Answer:
Use HPA to scale replicas based on metrics (CPU, memory, or custom). Ensure resource requests are set and metrics-server is installed.

```bash
# Example: CPU-based HPA targeting 70% utilization
kubectl autoscale deployment web-deployment --cpu-percent=70 --min=2 --max=10
kubectl get hpa
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### Key Points:
- HPA scales replicas; VPA adjusts resources; CA scales nodes.
- Needs requests set and metrics-server (or custom metrics API).

### Pitfalls:
- Using limits-only (no requests) → HPA cannot compute utilization.
- Rapid oscillations without stabilization windows.

### Follow-ups:
- HPA v2 multiple metrics (resource/external/custom).
- Using Prometheus Adapter for custom metrics.

---

## 5. What are DaemonSets and when to use them?

### Answer:
DaemonSets ensure a pod runs on all (or some) nodes. Use them for node-level agents such as log shippers, monitoring exporters, or CNI components.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      containers:
      - name: exporter
        image: quay.io/prometheus/node-exporter:v1.7.0
```

### Key Points:
- Runs one Pod per Node (or per selected Nodes via node selectors/taints).
- Use for agents: CNI, log shippers, monitoring, storage drivers.

### Pitfalls:
- Forgetting tolerations for control-plane/tainted nodes when needed.
- Not setting resource requests → node pressure from agents.

### Follow-ups:
- Update strategies for DaemonSet (OnDelete vs RollingUpdate).
- Using `hostNetwork`, `hostPID`, and security implications.

---

## 6. How do you handle stateful applications with StatefulSets?

### Answer:
StatefulSets provide stable identities, ordered rollout, and stable storage via volumeClaimTemplates. Pair with a Headless Service for stable network names.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: "db"
  replicas: 3
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: postgres
        image: postgres:15
        ports:
        - containerPort: 5432
        volumeMounts:
        - mountPath: /var/lib/postgresql/data
          name: data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None
  selector:
    app: db
  ports:
  - port: 5432
```

### Key Points:
- Stable DNS: `<name>-<ordinal>.<service>` for peer discovery.
- Ordered ops: `orderedReady` guarantees sequence on rollout.
- Storage: `volumeClaimTemplates` bind PVs per replica.

### Pitfalls:
- Deleting PVCs on scale-down loses data if not backed up.
- Using `RollingUpdate` without partitioning on critical DBs.

### Follow-ups:
- Readiness gates and PodManagementPolicy.
- Backup/restore strategies and volume expansion.

---

## 7. What are Jobs and CronJobs in Kubernetes?

### Answer:
Jobs run tasks to completion; CronJobs schedule Jobs periodically using cron syntax.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-once
spec:
  template:
    spec:
      restartPolicy: OnFailure
      containers:
      - name: work
        image: busybox
        command: ['sh','-c','echo run && sleep 5']
```

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly
spec:
  schedule: "0 1 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: work
            image: busybox
            command: ['sh','-c','date; echo hello']
```

### Key Points:
- Jobs: completions/parallelism control; backoffLimit for retries.
- CronJobs: time-based scheduling, `concurrencyPolicy` and `startingDeadlineSeconds`.

### Pitfalls:
- No history limits → controller stores many old Jobs.
- Overlapping CronJobs without `concurrencyPolicy: Forbid`.

### Follow-ups:
- Suspend/resume CronJobs.
- TTL controller for finished Jobs.

---

## 8. How do you implement pod disruption budgets?

### Answer:
PodDisruptionBudgets (PDBs) limit the number of pods that can be voluntarily disrupted, protecting availability during maintenance events like node drain or rolling updates.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

```bash
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl get pdb
```

### Key Points:
- Use `minAvailable` or `maxUnavailable` to protect availability.
- PDBs affect voluntary disruptions (drain, upgrades), not crashes.

### Pitfalls:
- Setting `minAvailable` equal to replicas makes drain impossible.
- Forgetting to set PDBs for critical services.

### Follow-ups:
- Interplay with surge during rollouts.
- Using `PodTopologySpread` + PDB for resilience.

---

# Services and Networking

## 1. Explain Kubernetes Service types and use cases

### Answer:
Services provide a stable virtual IP and DNS name that front a changing set of Pod IPs. The kube-proxy or eBPF dataplane programs rules so traffic to a Service is load-balanced to ready endpoints. Choose the Service type by the traffic direction and exposure you need: internal-only, node-level, or externally via a provider load balancer.

### Types and Use Cases (Intermediate)
- ClusterIP (default): in-cluster access for microservices.
- NodePort: expose on each Node at a static port; handy for labs/tests.
- LoadBalancer: cloud LB provisioning for external traffic to a Service.
- ExternalName: DNS CNAME to an external hostname; no proxying.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-clusterip
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

```bash
kubectl get svc web-clusterip -o wide
kubectl get endpoints web-clusterip
```

---

## 2. How does Kubernetes DNS work?

### Answer:
Cluster DNS (CoreDNS) watches the API for Services/EndpointSlices and serves DNS records that map names to cluster IPs and Pod IPs. Services resolve to a stable ClusterIP, while headless Services (`clusterIP: None`) return A records per Pod for direct addressing and stateful discovery. Search domains allow short names to resolve within the current namespace.

### Key Points (Intermediate)
- CoreDNS watches Services/EndpointSlices and serves DNS.
- Search domains simplify short names; client resolver matters.

```bash
kubectl -n kube-system get deploy coredns
kubectl exec -it deploy/web-deployment -- nslookup web-clusterip
kubectl exec -it deploy/web-deployment -- getent hosts web-clusterip
```

### Key Points:
- Headless Service (`clusterIP: None`) returns Pod A records for direct discovery.
- Search domains (`svc.cluster.local`) influence short-name lookups.

---

## 3. What is an Ingress and how does it work?

### Answer:
Ingress is an L7 routing resource that describes how external HTTP(S) traffic reaches in-cluster Services. An Ingress Controller (e.g., NGINX, HAProxy, cloud ALB) watches Ingress objects and programs a reverse proxy/load balancer accordingly. It supports host- and path-based routing, TLS termination via Secrets, rewrites, and advanced features via controller-specific annotations.

### Key Points (Advanced)
- Ingress vs IngressClass; Controller-specific annotations.
- TLS secrets for termination; rewrite and path handling nuances.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
  - hosts: ["app.example.com"]
    secretName: web-tls
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-clusterip
            port:
              number: 80
```

---

## 4. How do you implement network policies?

### Answer:
NetworkPolicies are firewall rules at the Pod level that constrain allowed L3/L4 traffic. Once a Pod is selected by any policy, it becomes isolated and only traffic explicitly allowed by policies is permitted. Policies match via namespace and Pod labels, specify ingress/egress directions and ports, and require a policy-capable CNI (e.g., Calico, Cilium) to enforce them.

### Key Points (Advanced)
- Default allow until a policy selects a Pod; then default deny unless allowed.
- Specify ingress/egress, namespaces, labels, ports, IPBlocks.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          env: prod
      podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

```bash
kubectl describe networkpolicy -n prod allow-frontend-to-backend
```

### Key Points:
- Policies are additive; a Pod selected by any restrictive policy becomes isolated.
- Require a policy-capable CNI; some CNIs differ in egress support.

---

## 5. What are the different CNI plugins and their differences?

### Answer:
CNI implements Pod networking: assigning Pod IPs, wiring routes, and sometimes enforcing policies and service LB. Plugins differ in dataplane (iptables/IPVS/eBPF), features (policy, BGP, L7), and operational complexity.

### Key Points (Expert)
- Calico: policy + routing; supports eBPF dataplane and BGP.
- Cilium: eBPF-first; advanced L7 policies, visibility, and service LB.
- Flannel: simple overlay (VXLAN/host-gw); minimal features.
- Weave Net: mesh overlay; easy setup, moderate features.

```bash
kubectl get nodes -o wide   # check PodCIDR assignments
kubectl -n kube-system get pods -l k8s-app=kube-proxy
```

---

## 6. How do you troubleshoot networking issues?

### Answer:
Troubleshoot from name resolution to connectivity to policy and node path. First confirm DNS resolution, then verify Service endpoints, then test Pod-to-Pod routing, and finally review NetworkPolicy and CNI states. Use exec from inside Pods to mirror real traffic paths.

### Key Points (Advanced)
- Check Endpoints/EndpointSlices; validate selectors and labels.
- Exec into a Pod and test DNS (nslookup) and HTTP (curl).
- Inspect NetworkPolicies; confirm CNI enforcement.

```bash
kubectl get svc,ep,endpointslice -A | head -n 20
kubectl get netpol -A
kubectl exec -it <pod> -- nslookup <svc>.<ns>
kubectl exec -it <pod> -- curl -sS http://<svc>.<ns>
```

---

## 7. What is service mesh and how does it integrate with K8s?

### Answer:
A service mesh adds uniform traffic management, security (mTLS), and telemetry without changing app code. Sidecar-based meshes (Istio, Linkerd) inject proxies per Pod; emerging ambient modes reduce sidecars. Mesh CRDs configure routing, timeouts/retries, and identity-based authZ across Services.

### Key Points (Expert)
- mTLS by default, traffic shifting, circuit breaking, telemetry.
- CRDs (VirtualService, DestinationRule in Istio) to control routing.

```bash
# Example (Istio installed): list mesh-enabled namespaces
kubectl get ns -L istio-injection
```

---

## 8. How do you implement external traffic management?

### Answer:
Combine L4 exposure (Service type LoadBalancer) with L7 routing (Ingress or Gateway API) to control external traffic. Terminate TLS at the edge, define host/path rules, and tune health checks, timeouts, and headers per provider/controller. Gateway API standardizes roles (`GatewayClass`, `Gateway`, `HTTPRoute`) for portability.

### Key Points (Advanced)
- Gateway API: `GatewayClass`, `Gateway`, `HTTPRoute` as next-gen Ingress.
- Cloud provider LB annotations for health checks, timeouts, and TLS.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
spec:
  parentRefs:
  - name: public-gateway
  hostnames: ["app.example.com"]
  rules:
  - backendRefs:
    - name: web-clusterip
      port: 80
```

```bash
kubectl get gatewayclass
kubectl get gateways
kubectl get httproutes
```

---

# Storage and Volumes

## 1. Explain Kubernetes storage concepts

### Answer:
Kubernetes abstracts storage with Volumes (attached to Pods), PersistentVolumes (PV), PersistentVolumeClaims (PVC), and StorageClasses. Volumes provide data mounts; PV/PVC decouple user requests from backing storage; StorageClasses enable dynamic provisioning.

### Key Points (Intermediate)
- Volume lifecycle is tied to the Pod; PV/PVC persist beyond Pod restarts.
- AccessModes: ReadWriteOnce (RWO), ReadOnlyMany (ROX), ReadWriteMany (RWX).
- ReclaimPolicy: Retain/Delete (Recycle deprecated). Retain preserves data after PVC deletion.

---

## 2. How do you implement persistent storage?

### Answer:
Create a PVC and mount it in a Pod. With a StorageClass, the PVC dynamically provisions storage through a CSI driver (EBS/PD/Azure Disk/NFS), otherwise it binds to a matching static PV.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-claim
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 10Gi
  storageClassName: gp2
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: uses-pvc
spec:
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-claim
  containers:
  - name: app
    image: nginx:1.25
    volumeMounts:
    - name: data
      mountPath: /var/www/data
```

---

## 3. What are storage classes and how do they work?

### Answer:
StorageClasses define classes of storage and parameters for dynamic provisioning via a provisioner (CSI). PVCs referencing a class are provisioned with those parameters.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "6000"
  throughput: "250"
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

---

## 4. How do you handle storage in StatefulSets?

### Answer:
Use `volumeClaimTemplates` so each Pod gets its own PVC (and PV). Combine with a Headless Service to provide stable DNS for peer discovery.

```yaml
volumeClaimTemplates:
- metadata:
    name: data
  spec:
    accessModes: ["ReadWriteOnce"]
    resources:
      requests:
        storage: 20Gi
    storageClassName: fast-ssd
```

---

## 5. What are the different volume types in Kubernetes?

### Answer:
Common volume types include `emptyDir`, `hostPath` (avoid in production), `configMap`, `secret`, `persistentVolumeClaim`, and CSI-backed volumes (e.g., EBS/PD/Azure Disk/NFS). Choose based on durability, performance, and sharing.

### Key Points (Intermediate)
- `emptyDir`: scratch space; lifetime = Pod.
- `hostPath`: couples to node filesystem; security risk; use CSI where possible.
- `secret`: backed by tmpfs; always readOnly; for sensitive data.

---

## 6. How do you backup and restore Kubernetes storage?

### Answer:
Use CSI snapshots (VolumeSnapshot), app-aware backups, and etcd snapshots for control plane state. Tools like Velero orchestrate backups, retention, and restores across clusters/clouds.

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: csi-snap
driver: ebs.csi.aws.com
deletionPolicy: Delete
---
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: data-snap
spec:
  volumeSnapshotClassName: csi-snap
  source:
    persistentVolumeClaimName: data-claim
```

---

## 7. What is Container Storage Interface (CSI)?

### Answer:
CSI standardizes how Kubernetes integrates with storage systems. CSI drivers implement create/delete volume, attach/detach, mount/unmount, resize, and snapshots, enabling portable dynamic provisioning across vendors.

### Key Points (Expert)
- Replaces in-tree plugins; decouples release cycles; supports snapshots/expansion where implemented.

---

## 8. How do you optimize storage performance?

### Answer:
Pick the right class (SSD vs HDD), size IOPS/throughput, enable `WaitForFirstConsumer` for zone-aware placement, and use RWX backends (e.g., NFS/FSx) for shared write access. Monitor I/O and latency via exporters.

```bash
kubectl get sc
kubectl describe pvc data-claim
```

---

# Configuration Management

## 1. How do you manage configuration with ConfigMaps?

### Answer:
ConfigMaps store non-sensitive settings (key-value pairs or files) and let you keep configuration out of the image. You can expose them as env vars or mounted files.

### Key Points (Intermediate)
- Update without rebuilds; rollout when apps watch files or on pod restart
- Use `immutable: true` for safety and performance when configs are stable

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: info
  app.yaml: |
    featureX: true
```

```yaml
env:
- name: LOG_LEVEL
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: LOG_LEVEL
volumeMounts:
- name: cfg
  mountPath: /etc/app
volumes:
- name: cfg
  configMap:
    name: app-config
```

---

## 2. What are Secrets and how do you secure them?

### Answer:
Secrets hold sensitive data (passwords, tokens). They are base64-encoded in the API but should be encrypted at rest and tightly controlled with RBAC. Mount as volumes or use env vars (volumes are safer).

### Key Points (Advanced)
- Enable encryption at rest; prefer volume mounts; restrict access with RBAC
- Consider external secret stores and controllers for rotation

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: cGFzc3dvcmQ=
```

---

## 3. How do you implement environment-specific configurations?

### Answer:
Use separate namespaces and ConfigMaps/Secrets per environment, or templatize with Helm/Kustomize. Keep values in version control and apply via CI/CD.

```bash
kubectl apply -k overlays/staging
kubectl apply -k overlays/prod
```

---

## 4. What is Helm and how does it help with deployments?

### Answer:
Helm packages Kubernetes apps as charts with templates and values. It simplifies installs, upgrades, and rollbacks and supports per-environment values.

```bash
helm install web ./chart -f values-prod.yaml
helm upgrade web ./chart -f values-prod.yaml
helm rollback web 1
```

---

## 5. How do you handle application secrets securely?

### Answer:
Use external secret managers (e.g., AWS Secrets Manager, HashiCorp Vault) with an external-secrets controller to sync into Kubernetes Secrets. Enforce RBAC and audit access.

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-db
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws
    kind: SecretStore
  target:
    name: db-secret
  data:
  - secretKey: password
    remoteRef:
      key: prod/db/password
```

---

## 6. What are admission controllers and how do they work?

### Answer:
Admission controllers are plugins that run on the API server to validate or mutate requests before they are stored. Use them to enforce policies (e.g., required labels, image registries).

### Key Points (Expert)
- Mutating runs first, then Validating; webhooks are called with object contents
- Use to block privileged Pods or inject sidecars/defaults

---

## 7. How do you implement GitOps with Kubernetes?

### Answer:
Use tools like Argo CD or Flux to sync cluster state from a Git repo. Changes are reviewed and merged in Git, then applied automatically to the cluster.

```bash
argocd app create web --repo https://git/repo.git \
  --path k8s/web --dest-namespace prod --dest-server https://kubernetes.default.svc
argocd app sync web
```

---

## 8. What are operators and how do you create them?

### Answer:
Operators are custom controllers that automate complex app operations using CustomResourceDefinitions (CRDs). They encode runbooks (backup, scale, upgrade).

### Key Points (Expert)
- CRDs define new APIs; controllers reconcile them
- Built with Operator SDK, Kubebuilder, or frameworks like Kopf

---

# Security

## 1. How do you implement RBAC in Kubernetes?

### Answer:
RBAC lets you control who can do what in the cluster. You create Roles/ClusterRoles with permissions and bind them to users/service accounts. Prefer namespace Roles for app teams and ClusterRoles only when cluster-wide access is truly needed. Create one service account per app and bind only the verbs/resources it needs.

### Key Points (Advanced)
- Principle of least privilege; prefer namespace-scoped Roles where possible
- Use service accounts per workload; avoid using default SA; rotate tokens
- Group users via an IdP (OIDC) and bind groups to roles

```bash
# Quick check of effective rights for a given identity
kubectl auth can-i get pods --as user@example.com -n prod
```

---

## 2. What are Pod Security Standards (PSS) and how do you use them?

### Answer:
PSS define baseline security levels (privileged, baseline, restricted). Use the built-in Pod Security Admission controller to enforce them per-namespace. Start with `warn`/`audit` to see violations, then move to `enforce=restricted` for production.

```bash
kubectl label namespace prod pod-security.kubernetes.io/enforce=restricted
kubectl label namespace prod pod-security.kubernetes.io/audit=restricted
kubectl label namespace prod pod-security.kubernetes.io/warn=restricted
```

### Key Points (Advanced)
- Restricted: runAsNonRoot, no privilege escalation, minimal capabilities, hostPath blocked
- Keep base images non-root; make rootfs read-only and write to mounted volumes

---

## 3. How do you secure container images?

### Answer:
Use minimal base images, pin digest (`@sha256:`), scan images in CI and in registry, and sign images (e.g., Cosign). Enforce policies to only allow trusted registries/tags and disallow `:latest`.

```
cosign sign --key cosign.key registry.example.com/app@sha256:...
cosign verify --key cosign.pub registry.example.com/app@sha256:...
```

```yaml
# Policy idea: allow only signed images from approved registries (Gatekeeper/Kyverno style)
```

### Key Points
- Integrate image scanning (e.g., Trivy, Grype, or Clair) in CI/CD
- Use private registries and enable authentication
- Use Admission Controllers (OPA/Kyverno) to block unscanned or unsigned images
- Regularly update base images and patch CVEs

---

## 4. What is network security in Kubernetes?

### Answer:
Use NetworkPolicies to default-deny traffic, then allow only the necessary communication paths. Define both ingress and egress rules. Protect external exposure with Ingress/Gateway policies and cloud security groups. For sensitive apps, use service mesh for encryption in transit.

```yaml
# Allow backend to talk to DB on 5432 and deny everything else
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-db
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 5432
```

### Key Points
- Policies are additive; once selected, Pods are isolated unless rules allow traffic
- Validate with an ephemeral test Pod and curl/nslookup
- Use Egress rules to restrict internet access for Pods

---

## 5. How do you implement secrets management?

### Answer:
Encrypt at rest, restrict with RBAC, prefer volume mounts over environment variables, and rotate through external stores. Avoid printing secrets in logs or terminals. For applications, read secrets from files, not env vars, when possible.

```yaml
# Encryption at rest (apiserver config excerpt)
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: ["secrets"]
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <base64-encoded-32-byte-key>
  - identity: {}
```

### Key Points
- Use external secret stores (e.g., HashiCorp Vault, AWS Secrets Manager, or External Secrets Operator)
- Enable at-rest and in-transit encryption
- Periodically rotate secrets and enforce short TTLs
- Avoid embedding secrets in Git or Helm values

---

## 6. What are security contexts and how do you use them?

### Answer:
Security contexts define Pod- or container-level permissions like user/group IDs, privilege escalation, and filesystem access. Use them to enforce least privilege and harden runtime behavior.
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  runAsGroup: 1000
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

### Key Points
- Use `seccompProfile: { type: RuntimeDefault }`; enable AppArmor or SELinux if supported
- Avoid hostPID/IPC/Network; avoid privileged=true
- Validate compliance using kubectl describe pod or kubectl get pod -o yaml
---

## 7. How do you audit Kubernetes cluster activities?

### Answer:
Enable audit logging with a clear policy that captures create/update/patch/delete on key resources.Ship logs to a SIEM or log aggregator (e.g., Elasticsearch, Loki, or Splunk). Alert on sensitive actions (e.g., Role/RoleBinding changes, Secret access, privileged Pod creations).

```yaml
# Example audit policy excerpt; tune per compliance
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
- level: Metadata
  verbs: ["create","update","patch","delete"]
  resources:
  - group: "*"
    resources: ["*"]
```

```bash
kubectl get --raw /metrics | head -n 20   # sanity checks; use proper log shipping for audits
```
### Key Points
- Capture impersonation and privileged user actions
- Store audit logs in tamper-proof storage (e.g., CloudTrail, S3 with immutability)
- Integrate with Falco or KubeArmor for runtime detection
- Regularly review audit trails for anomalies
---

## 8. What are the Kubernetes security best practices?

### Answer:
- Least privilege RBAC; separate service accounts per app; short-lived tokens
- Enforce restricted Pod Security; use security contexts and seccomp
- Scan and sign images; restrict registries; avoid :latest
- NetworkPolicies with default deny; enable mTLS where needed
- Encrypt Secrets at rest; use external managers for rotation; avoid env vars
- Keep control plane/nodes patched; restrict admin access;
- Back up etcd and test restores

---

# Monitoring and Logging

## 1. How do you monitor Kubernetes clusters?
**Answer:**  
Kubernetes monitoring is typically done using **Prometheus** and **Grafana**.  
- **Prometheus** scrapes metrics from kubelets, API servers, and applications via `/metrics` endpoints.  
- **Grafana** visualizes these metrics in dashboards.  
- Use **kube-state-metrics** to expose cluster state metrics and **node-exporter** for node-level data.  
- You can monitor both **control plane** and **application-level metrics** such as CPU, memory, pod status, and request latency.  


**Commands:**  
```bash
kubectl get --raw "/metrics" | head
```

---

## 2. What is the difference between metrics and logs?
**Answer:**  
- **Metrics:** Quantitative time-series data (e.g., CPU %, request latency). Best for monitoring trends and alerting.  
- **Logs:** Qualitative event-based data (e.g., container crashes, errors). Best for debugging.  
Metrics are lightweight and used for real-time monitoring, while logs are verbose and used for post-event analysis.  

**Example:**  
Metrics tell you CPU is 95%; logs tell you *why*.  


---

## 3. How do you implement centralized logging?
**Answer:**  
Centralized logging aggregates logs from all containers and nodes into a single system.  
Common implementation:  
- **Fluentd / Fluent Bit**: Collect logs from stdout/stderr and forward to a log store.  
- **Elasticsearch**: Stores and indexes logs.  
- **Kibana**: Visualizes and queries logs.  

Alternative: **Loki + Grafana** (lightweight, Prometheus-style logging).  

**Architecture:**  
Pod Logs → Fluent Bit → Elasticsearch → Kibana  

---

## 4. What are Kubernetes events and how do you use them?
**Answer:**  
Kubernetes events are objects that record what’s happening inside the cluster (e.g., pod scheduling, container restarts).  
They help with **debugging** and **troubleshooting** issues.  

**Types:**
- Normal: Scheduled, pulled images, started containers.
- Warning: Failed scheduling, OOMKilled, crash loops.

**Usage:**  
```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```
or  
```bash
kubectl describe pod <pod-name>
```

You can forward events to external monitoring systems for better visibility.


---

## 5. How do you set up alerting for Kubernetes?
**Answer:**  
Alerting is usually set up using **Prometheus AlertManager**.  
Steps:  
1. Define alerting rules in Prometheus (`alerts.yml`).  
2. Configure **AlertManager** to route alerts (Slack, Email, PagerDuty).  
3. Link alerts to **SLOs** (e.g., 99.9% availability, latency < 500ms).  

**Example Rule:**  
```yaml
groups:
  - name: node.rules
    rules:
      - alert: HighNodeCPU
        expr: instance:node_cpu_utilisation:rate5m > 0.9
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
```


---

## 6. What is distributed tracing in Kubernetes?
**Answer:**  
**Distributed tracing** tracks requests as they flow across multiple microservices.  
- **OpenTelemetry** provides SDKs and agents to collect trace data.  
- **Jaeger** visualizes traces to identify latency or bottlenecks.  
It helps identify slow APIs and dependency issues.  

**Setup:**  
Applications → OpenTelemetry Collector → Jaeger Backend  


---

## 7. How do you monitor application performance?
**Answer:**  
Use **APM (Application Performance Monitoring)** tools such as **Datadog, New Relic, or Dynatrace**.  
Additionally:  
- Expose **custom metrics** (latency, throughput, error rate).  
- Define **SLIs** and monitor them against **SLOs**.  
- Use dashboards for real-time visualization.  

**Example Custom Metric:**  
```python
from prometheus_client import start_http_server, Summary

REQUEST_TIME = Summary('request_processing_seconds', 'Time spent processing request')

@REQUEST_TIME.time()
def process_request():
    # your logic
    pass
```


---

## 8. What are the observability best practices?
**Answer:**  
Observability combines **Metrics, Logs, and Traces (Three Pillars)**.  
Best practices include:  
- Define **Golden Signals**: Latency, Traffic, Errors, Saturation.  
- Use **SLO-driven alerting** to reduce noise.  
- Store data efficiently and manage retention.  
- Integrate tracing with metrics/logs for correlation.  
- Continuously review dashboards for actionable insights.  


---