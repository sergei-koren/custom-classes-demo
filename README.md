# GKE Custom Compute Classes Demo

This repository hosts a demonstration of **Google Kubernetes Engine (GKE) Custom Compute Classes** (using the `ComputeClass` resource). ComputeClasses allow platform administrators to declaratively define custom node configuration profiles, fallback priorities, and autoscaling options. This ensures that your workloads run on optimized hardware while providing automatic fallback alternatives when primary choices are constrained.

---

## 🚀 Key Concepts

A **ComputeClass** (`cloud.google.com/v1`) defines a list of preferred hardware profiles (e.g., machine families, Spot vs. On-demand, minimum cores) and scheduling constraints.

When scheduling pods, GKE:
1. Matches pods targeting a `ComputeClass` to node configurations that satisfy the criteria.
2. Gracefully falls back through the priorities if the higher-ranked choices are unavailable (e.g., fallback from Spot `n4d` to On-demand `e2`).
3. Manages node pool auto-creation and active migration for resource consolidation.

---

## 📂 Repository Structure

| File | Type | Description |
| :--- | :--- | :--- |
| 📄 [default-class.yaml](default-class.yaml) | `ComputeClass` | A baseline ComputeClass that prioritizes cost-effective `e2` spot/on-demand instances with active migration consolidation. |
| 📄 [test-class.yaml](test-class.yaml) | `ComputeClass` | A high-performance ComputeClass prioritizing Spot `n4d` (8+ cores) ➜ Spot `n2d` (8+ cores) ➜ On-demand `e2` as a final fallback. |
| 📄 [test-pod.yaml](test-pod.yaml) | `Deployment` | A standard web application (`helloweb`) requesting baseline resources (0.5 CPU, 200M memory). |
| 📄 [test-pod-highcpu.yaml](test-pod-highcpu.yaml) | `Deployment` | A CPU-heavy web application (`helloweb-hc`) requesting 2 CPUs. |
| 📄 [test-pod-highmemory.yaml](test-pod-highmemory.yaml) | `Deployment` | A memory-heavy web application (`helloweb-hm`) requesting 4G of RAM. |

---

## 🛠️ Step-by-Step Demo Guide

> [!IMPORTANT]
> **Prerequisites:**
> * A running GKE cluster (Autopilot or Standard) running version **1.30.3-gke.1451000** or later.
> * Proper permissions to manage Custom Resource Definitions (CRDs) and cluster namespace configuration.
> * `kubectl` CLI configured to communicate with your GKE cluster.

### 1. Apply the Compute Classes

Deploy the default and high-performance custom ComputeClasses to your cluster:

```bash
kubectl apply -f default-class.yaml
kubectl apply -f test-class.yaml
```

To verify they have been created and are ready:

```bash
kubectl get computeclasses
```

---

### 2. Choose Your Targeting Strategy

There are two primary ways to route your workloads/Pods to these ComputeClasses:

#### Option A: Namespace-level Default (Recommended)
You can configure an entire namespace to use a ComputeClass by default. GKE will automatically inject the required selector into any Pod created within that namespace.

Label your target namespace (e.g., `demo-namespace`):

```bash
kubectl label namespaces demo-namespace cloud.google.com/default-compute-class=test-class
```

> [!NOTE]
> All Pods deployed in `demo-namespace` will now default to the provisioning strategies of `test-class` unless they specify a different selector.

#### Option B: Explicit Pod-level Selector
If you want individual Pods or Deployments to explicitly request a specific ComputeClass, add the `cloud.google.com/compute-class` label to your Pod template's `nodeSelector`:

```yaml
spec:
  template:
    spec:
      nodeSelector:
        cloud.google.com/compute-class: test-class
      containers:
      ...
```

---

### 3. Deploy the Test Workloads

Apply the test deployments (either to your labeled namespace or after adding the `nodeSelector`):

```bash
kubectl apply -f test-pod.yaml
kubectl apply -f test-pod-highcpu.yaml
kubectl apply -f test-pod-highmemory.yaml
```

---

### 4. Verify Provisioning & Fallbacks

Watch GKE automatically spin up nodes matching the profile of your ComputeClass:

```bash
# Check the nodes provisioned and their machine families
kubectl get nodes -o custom-columns=NAME:.metadata.name,TYPE:.metadata.labels."beta\.kubernetes\.io/instance-type",ZONE:.metadata.labels."topology\.kubernetes\.io/zone"
```

To view the scheduling decisions of GKE:

```bash
kubectl get pods -o wide
```

If you configured **Active Migration** on your ComputeClass (enabled in both example classes in this repo), GKE Autopilot will automatically perform background optimization to consolidate your workloads on fewer nodes or transition them back to higher-priority tiers if spot availability or resource fragmentation changes.

---

## 🤝 Contributing

This repository is maintained as an open-source template for GKE Custom Compute Class demos. Feel free to submit pull requests or issues to improve the manifests or guidelines!
