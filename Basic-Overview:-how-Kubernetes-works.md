### Basic Overview of Kubernetes
Kubernetes is an open-source platform for managing containerized applications at scale. It automates deployment, scaling, and management of applications using the following key concepts:

- Cluster: A set of machines (nodes) where Kubernetes runs your workloads.
- Nodes: Machines (physical/virtual) that run your application containers.
- Pods: The smallest deployable unit in Kubernetes, which can contain one or more containers.
- API Server: Acts as the control plane, exposing the Kubernetes API to interact with the cluster.

---

### How Kubernetes Works
1. Declarative Configuration: You define your desired application state in YAML or JSON files.
2. Scheduler: Assigns Pods to Nodes based on resource availability and constraints.
3. Controller Manager: Monitors the current state and ensures it matches the desired state by making adjustments.
4. Kubelet: Agent running on each Node to manage containerized applications.

---

### Provisioning Pods
Pods are defined using YAML files and deployed using the `kubectl` command-line tool. Example of a Pod definition:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example-pod
spec:
  containers:
  - name: app-container
    image: nginx
    ports:
    - containerPort: 80
```

To provision this Pod:
```bash
kubectl apply -f pod-definition.yaml
```

---

### Core Kubernetes APIs
Kubernetes provides various API groups for managing resources:
1. **Core API (v1)**:
   - Pods, Services, ConfigMaps, Secrets
2. **Apps/v1**:
   - Deployments, StatefulSets, DaemonSets
3. **Batch/v1**:
   - Jobs, CronJobs
4. **Networking.k8s.io/v1**:
   - Ingress, NetworkPolicies

---

### **Common kubectl Commands**
- **View cluster resources**:  
  ```bash
  kubectl get pods
  kubectl get nodes
  ```
- **Describe resources**:  
  ```bash
  kubectl describe pod <pod-name>
  ```
- **Delete resources**:  
  ```bash
  kubectl delete pod <pod-name>
  ```
