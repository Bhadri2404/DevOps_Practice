# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 22: Azure Kubernetes Service (AKS) Deep-Dive

> **⭐ High-priority section (25 questions).** Dedicated AKS/Kubernetes depth — architecture, networking (CNI), ingress, scaling, upgrades, storage, node pools, identity, GitOps, and troubleshooting.
> **Format per question:** Definition → Explanation → Example → One-line interview answer.
> 💡 You're strong in **Kubernetes (EKS/Docker/Argo CD)** — the K8s engine is identical; AKS specifics are the **managed control plane, Azure CNI, Entra/workload identity, and Azure-native add-ons**. Bridge notes map EKS→AKS.

---

## 📑 Table of Contents — Section 22

- [Q491. What is AKS, and what does Azure manage vs what do you manage?](#q491)
- [Q492. What are node pools (system vs user), and how do you use them?](#q492)
- [Q493. What are the AKS networking models (kubenet vs Azure CNI vs CNI Overlay)?](#q493)
- [Q494. How does ingress work in AKS (Ingress controllers, App Gateway Ingress, Gateway API)?](#q494)
- [Q495. How does pod and cluster autoscaling work (HPA, VPA, Cluster Autoscaler, KEDA)?](#q495)
- [Q496. How do you handle AKS upgrades (cluster and node) with zero downtime?](#q496)
- [Q497. How does persistent storage work in AKS (CSI, StorageClasses, Disk vs Files)?](#q497)
- [Q498. How do you manage identity and access in AKS (Entra RBAC, Workload Identity)?](#q498)
- [Q499. How do you access Key Vault secrets from AKS pods?](#q499)
- [Q500. What is a private AKS cluster, and when do you use it?](#q500)
- [Q501. How do you implement network policies and pod-to-pod security?](#q501)
- [Q502. How do requests, limits and QoS classes work?](#q502)
- [Q503. How do you schedule pods (node selectors, affinity, taints/tolerations)?](#q503)
- [Q504. How do you ensure high availability in AKS (zones, PDBs, multi-replica)?](#q504)
- [Q505. How do liveness, readiness and startup probes work?](#q505)
- [Q506. How do you do rolling updates and rollbacks of a deployment?](#q506)
- [Q507. How do you monitor and log an AKS cluster?](#q507)
- [Q508. How do you implement GitOps for AKS (Argo CD / Flux)?](#q508)
- [Q509. How do you manage configuration and secrets (ConfigMaps, Secrets, external)?](#q509)
- [Q510. How do you package and deploy apps with Helm?](#q510)
- [Q511. How do you troubleshoot a pod stuck in Pending / CrashLoopBackOff / ImagePullBackOff?](#q511)
- [Q512. How do you troubleshoot a Service that isn't reachable?](#q512)
- [Q513. How do you optimize AKS reliability and cost together?](#q513)
- [Q514. What is a service mesh, and when would you use one on AKS?](#q514)
- [Q515. Design a production-grade AKS platform.](#q515)

---

<a id="q491"></a>
## Q491. What is AKS, and what does Azure manage vs what do you manage?

### 🔹 Definition
**Azure Kubernetes Service (AKS)** is Azure's **managed Kubernetes** offering — Azure **operates the control plane** (for free), while **you manage the worker nodes and your workloads**. It removes the operational burden of running Kubernetes masters.

### 🔹 Azure-managed vs you-managed
| Azure manages | You manage |
|---|---|
| **Control plane** (API server, etcd, scheduler, controller manager) — **HA, patched, free** | **Node pools** (worker VMs) — sizing, scaling, upgrades (you trigger) |
| Control-plane **availability + upgrades** (you choose when) | **Your workloads** (deployments, services, configs) |
| Core system components | **Networking choice, ingress, storage, identity config** |
| | **Scaling policies, security posture, monitoring setup** |

### 🔹 The split
- **Control plane = Azure's** — you don't see/pay for the masters; Azure keeps them **HA and patched** (you trigger version upgrades).
- **Data plane (nodes) + everything you deploy = yours** — node pools, workloads, networking, storage, identity, scaling, security.
- **Shared responsibility** (Q466) applied to K8s — Azure runs the "Kubernetes service", you run your **cluster config + apps**.

> 💡 **AKS is managed Kubernetes: Azure operates the control plane (API server, etcd, scheduler) — HA, patched, free — while you manage the worker node pools, your workloads, and the cluster config (networking, ingress, storage, identity, scaling, security). You trigger upgrades; Azure handles control-plane availability. It's shared responsibility applied to Kubernetes.**

> 💡 **EKS→AKS:** Same split as EKS (AWS manages the control plane, you manage nodes/workloads) — AKS control plane is free (EKS charges per cluster/hour).

### 🔹 One-line interview answer
> *"AKS is Azure's managed Kubernetes service — Azure operates the control plane, meaning the API server, etcd, scheduler, and controller manager, keeping it highly available and patched, and it's free; you only pay for the worker nodes. What I manage is the data plane and everything I deploy: the node pools — their VM sizing, scaling, and triggering upgrades — plus my workloads, and the cluster configuration like networking model, ingress, storage, identity, scaling policies, security posture, and monitoring. So the split is control plane equals Azure's responsibility, nodes and workloads and config equal mine. It's essentially the shared responsibility model applied to Kubernetes — Azure runs the Kubernetes service, I run my cluster's config and apps. It's the same division as EKS on AWS, where AWS runs the control plane and I run the nodes, except the AKS control plane is free whereas EKS charges per cluster-hour."*

---

<a id="q492"></a>
## Q492. What are node pools (system vs user), and how do you use them?

### 🔹 Definition
A **node pool** is a **group of nodes (VMs) of the same configuration** within an AKS cluster. AKS has two types:
- **System node pool** — hosts **critical system pods** (CoreDNS, metrics-server, etc.) — at least one required.
- **User node pool** — hosts **your application workloads**.

### 🔹 Why multiple node pools
| Use | How |
|---|---|
| **Separate system from apps** | System pool for cluster services, user pools for apps → isolation/stability |
| **Different VM sizes** | A pool of **GPU** nodes, a pool of **memory-optimized**, a pool of **general-purpose** → match workloads |
| **Spot node pools** | A **spot** pool for fault-tolerant/batch (cheap — Q485) |
| **Isolation** | Separate pools per team/workload (+ **taints** to pin workloads — Q503) |
| **Scaling independently** | Each pool **autoscales** independently |
| **OS/arch** | Linux + Windows pools; ARM pools |

### 🔹 How you use them
- **System pool:** small, stable, runs critical add-ons (can taint `CriticalAddonsOnly` to keep apps off it).
- **User pools:** sized/scaled per workload type; use **spot** for interruptible, **GPU** for ML, etc.
- **Taints/tolerations + node selectors/affinity** to **pin workloads** to the right pool (Q503).

> 💡 **A node pool is a group of same-config nodes. System node pools host critical cluster services (CoreDNS, metrics-server — at least one required); user node pools host your apps. Use multiple pools to separate system from apps, mix VM sizes (GPU/memory-optimized/spot/general), scale independently, and isolate workloads — pinning with taints/tolerations and node affinity.**

### 🔹 One-line interview answer
> *"A node pool is a group of nodes — VMs — of the same configuration within an AKS cluster, and there are two types. A system node pool hosts the critical cluster system pods like CoreDNS and metrics-server, and at least one is required. User node pools host my application workloads. I use multiple node pools for several reasons: to separate system services from apps for stability, to mix VM sizes — a GPU pool for ML, a memory-optimized pool, a general-purpose pool — matching each to its workload, to run a spot node pool for fault-tolerant or batch workloads at a steep discount, to isolate workloads per team, and because each pool autoscales independently. I keep the system pool small and stable, often tainting it CriticalAddonsOnly so apps don't land on it, and I pin workloads to the right user pool using taints and tolerations plus node selectors or node affinity. I can also have Linux and Windows pools or ARM-based pools."*

---

<a id="q493"></a>
## Q493. What are the AKS networking models (kubenet vs Azure CNI vs CNI Overlay)?

### 🔹 Definition
AKS networking models determine **how pods get IP addresses and connectivity**:
- **kubenet** (legacy) — pods get IPs from a **separate pod CIDR** (not the VNet); **NAT** to reach the VNet. **IP-efficient**, but pods **not directly on the VNet**.
- **Azure CNI** — pods get **real VNet IPs** (from the subnet) → **directly routable** in the VNet, but **consumes VNet IPs** heavily.
- **Azure CNI Overlay** — pods get IPs from an **overlay** pod CIDR (not the VNet) → **VNet-IP-efficient like kubenet** but with **CNI performance/features** → the **modern recommended** model.

### 🔹 Comparison
| | **kubenet** | **Azure CNI** | **Azure CNI Overlay** |
|---|---|---|---|
| Pod IP | Separate pod CIDR (NAT) | **VNet subnet IP** (real) | Overlay CIDR |
| VNet IP usage | **Low** | **High** (every pod uses a VNet IP) | **Low** (overlay) |
| Pod directly routable in VNet | No | **Yes** | No (via node) |
| Performance | NAT overhead | **Native** | Near-native |
| Status | Legacy | For **direct VNet integration** needs | **Recommended default** |

### 🔹 When to use which
- **Azure CNI Overlay** — the **modern default**: scales to large clusters **without exhausting VNet IPs**, good performance. Use unless you need pods directly on the VNet.
- **Azure CNI (non-overlay)** — when pods must be **directly addressable in the VNet** (e.g. certain integrations, Windows, legacy needs) — plan **IP capacity** carefully (pods consume subnet IPs).
- **kubenet** — **legacy**, avoid for new clusters.
- **Cilium (Azure CNI powered by Cilium)** — **eBPF** dataplane for performance + network policy (Q501).

> 💡 **AKS networking: kubenet (legacy — pods on a separate NATed CIDR, IP-efficient but not VNet-routable), Azure CNI (pods get real VNet subnet IPs — directly routable but IP-hungry), and Azure CNI Overlay (overlay pod CIDR — VNet-IP-efficient like kubenet with CNI performance — the recommended default). Use Overlay unless pods must be directly VNet-addressable; Cilium adds an eBPF dataplane.**

> 💡 **EKS→AKS:** Azure CNI (VNet IPs) ≈ the AWS VPC CNI (pods get VPC IPs); CNI Overlay ≈ overlay networking to avoid IP exhaustion.

### 🔹 One-line interview answer
> *"AKS networking models decide how pods get IPs and connectivity. kubenet is the legacy model — pods get IPs from a separate pod CIDR and NAT to reach the VNet, so it's IP-efficient but pods aren't directly routable on the VNet and there's NAT overhead. Azure CNI gives each pod a real IP from the VNet subnet, so pods are directly routable with native performance, but it consumes VNet IPs heavily — every pod uses a subnet IP, so you must plan IP capacity carefully. Azure CNI Overlay is the modern recommended default — pods get IPs from an overlay CIDR rather than the VNet, so it's VNet-IP-efficient like kubenet but keeps CNI performance and features, which lets it scale to large clusters without exhausting VNet address space. So I'd default to CNI Overlay, use non-overlay Azure CNI only when pods must be directly addressable on the VNet for a specific integration, and avoid kubenet for new clusters. There's also Azure CNI powered by Cilium, which adds an eBPF dataplane for better performance and network-policy enforcement. It maps to AWS where the VPC CNI gives pods VPC IPs and overlay modes avoid IP exhaustion."*

---

<a id="q494"></a>
## Q494. How does ingress work in AKS (Ingress controllers, App Gateway Ingress, Gateway API)?

### 🔹 Definition
**Ingress** manages **external HTTP/HTTPS access to services in the cluster** — routing (host/path-based), TLS termination, and load balancing — via an **Ingress resource** interpreted by an **Ingress controller** (the actual proxy). AKS offers several controller options.

### 🔹 The options
| Option | What |
|---|---|
| **NGINX Ingress controller** | Popular **in-cluster** proxy; flexible, widely used (deploy via Helm or the **AKS app-routing add-on**) |
| **Application Gateway Ingress Controller (AGIC)** | Uses **Azure App Gateway** as the ingress (L7 + **WAF**) — Azure-managed LB outside the cluster (Q151/Q155) |
| **Gateway API** | The **modern successor** to Ingress — richer, role-oriented API (e.g. App Gateway for Containers, NGINX Gateway Fabric) |
| **Managed NGINX (app routing add-on)** | AKS-managed NGINX ingress |

### 🔹 How it works
```
Internet → [Ingress controller / App Gateway] (TLS term, routing)
   → routes by HOST/PATH → Service (ClusterIP) → Pods
```
- An **Ingress resource** declares **rules** (host/path → service); the **controller** implements them (one external IP/LB for many services).
- **TLS** termination (certs, often from **Key Vault** / cert-manager).

### 🔹 Choosing
- **NGINX** — flexible, portable, feature-rich; **in-cluster** (you run it). The common default.
- **AGIC / App Gateway for Containers** — want **Azure-managed L7 + WAF** at the edge, offloaded from the cluster → security + integration.
- **Gateway API** — **modern standard** (replacing Ingress) — more expressive routing, multi-team; adopt for new setups.

> 💡 **Ingress manages external HTTP/S access — an Ingress (or Gateway API) resource declares host/path routing + TLS, implemented by an Ingress controller. Options: NGINX (flexible in-cluster proxy, common default), Application Gateway Ingress Controller / App Gateway for Containers (Azure-managed L7 + WAF at the edge), and the modern Gateway API (richer successor to Ingress). One external LB fronts many services.**

### 🔹 One-line interview answer
> *"Ingress manages external HTTP and HTTPS access to services in the cluster — host and path-based routing, TLS termination, and load balancing — through an Ingress resource that declares the rules and an Ingress controller that actually implements them as a proxy, so one external IP fronts many services. In AKS the main options are: the NGINX Ingress controller, a flexible, feature-rich in-cluster proxy that's the common default, deployable via Helm or the AKS app-routing add-on; the Application Gateway Ingress Controller, or the newer App Gateway for Containers, which uses Azure Application Gateway as the ingress so I get Azure-managed layer-7 load balancing and a WAF at the edge, offloaded from the cluster; and the Gateway API, which is the modern successor to Ingress with a richer, role-oriented, more expressive routing model. TLS certs often come from Key Vault or cert-manager. I'd pick NGINX for flexibility and portability, App Gateway when I want managed L7 plus WAF security at the edge, and Gateway API for new setups since it's the emerging standard replacing Ingress."*

---

<a id="q495"></a>
## Q495. How does pod and cluster autoscaling work (HPA, VPA, Cluster Autoscaler, KEDA)?

### 🔹 Definition
AKS autoscales at **two levels** — **pods** (how many/large) and **nodes** (cluster capacity) — with several mechanisms that work together.

### 🔹 The autoscalers
| Autoscaler | Scales | On |
|---|---|---|
| **HPA** (Horizontal Pod Autoscaler) | **Pod replica count** (out/in) | CPU/memory or **custom/external metrics** |
| **VPA** (Vertical Pod Autoscaler) | **Pod requests/limits** (bigger/smaller) | Actual usage (recommend or auto) |
| **Cluster Autoscaler** | **Node count** (add/remove nodes) | **Pending pods** (can't schedule) / underutilized nodes |
| **KEDA** (Kubernetes Event-Driven Autoscaling) | **Pod count** (incl. **to zero**) | **Event sources** (queue length, Kafka/Event Hubs lag, etc.) |
| **Node Autoprovisioning (NAP/Karpenter)** | Provisions **optimal node types** | Pending pods' needs |

### 🔹 How they work together
```
Load ↑ → HPA adds pod replicas → pods Pending (no room)
        → Cluster Autoscaler adds NODES → pods schedule
Load ↓ → HPA removes pods → nodes underutilized
        → Cluster Autoscaler removes NODES
KEDA: scale pods on EVENTS (queue depth) — even 0→N→0 (serverless-like)
VPA: right-size each pod's requests (vertical)
```

### 🔹 Key points
- **HPA = more pods; VPA = bigger pods; Cluster Autoscaler = more nodes.** HPA + Cluster Autoscaler are the **core pair** (pods scale, then nodes follow).
- **KEDA** — **event-driven** scaling (queue/Event Hubs lag) + **scale-to-zero** → great for **workers/async** (your Event Hubs/queue consumers).
- **VPA + HPA** together carefully (don't both scale on CPU); VPA often in **recommend** mode.
- Pods scale fast; **nodes slower** (VM provisioning) — spot/overprovisioning can help latency.

> 💡 **Two levels: pods and nodes. HPA scales pod replica count (CPU/mem/custom metrics), VPA right-sizes pod requests/limits, Cluster Autoscaler adds/removes nodes based on pending/underutilized pods, and KEDA scales pods on event sources (queue/Event Hubs lag) including to zero. HPA + Cluster Autoscaler are the core pair — pods scale, nodes follow; KEDA for event-driven/scale-to-zero workers.**

### 🔹 One-line interview answer
> *"AKS autoscales at two levels — pods and nodes — with several mechanisms. The Horizontal Pod Autoscaler scales the pod replica count out and in based on CPU, memory, or custom and external metrics. The Vertical Pod Autoscaler right-sizes each pod's requests and limits based on actual usage, often run in recommend mode. The Cluster Autoscaler scales the node count — it adds nodes when pods are stuck Pending because there's no room, and removes underutilized nodes. And KEDA, Kubernetes Event-Driven Autoscaling, scales pods based on event sources like queue length or Event Hubs consumer lag, including scaling all the way to zero. The core pair is HPA plus Cluster Autoscaler working together: load rises, HPA adds pods, they go Pending, the Cluster Autoscaler adds nodes to fit them, and the reverse on the way down. KEDA is what I'd use for event-driven async workers — like the Event Hubs or queue consumers in my background — because it scales on backlog and down to zero. One thing to watch is that pods scale in seconds but nodes are slower because VMs take time to provision, so spot pools or slight overprovisioning help with scale-up latency."*

---

<a id="q496"></a>
## Q496. How do you handle AKS upgrades (cluster and node) with zero downtime?

### 🔹 Definition
AKS upgrades happen at **two layers** — the **control plane** (Kubernetes version, Azure-managed) and the **node pools** (node OS + kubelet version) — done in a **rolling, surge** fashion to keep workloads running.

### 🔹 The upgrade process
| Layer | How |
|---|---|
| **Control plane** | Upgrade the **cluster's K8s version** (you trigger; Azure performs, HA — brief API blips only) |
| **Node pools** | **Rolling node upgrade** — **cordon + drain** each node, replace with a new-version node (surge), reschedule pods |
| **Order** | Control plane **first**, then node pools (nodes can't be newer than control plane; skew rules) |

### 🔹 Zero-downtime rolling node upgrade
```
For each node (respecting max surge):
  1. Add a NEW node (surge) on the new version
  2. CORDON the old node (no new pods)
  3. DRAIN it — evict pods (respecting PodDisruptionBudgets — Q504)
  4. Pods reschedule onto new/other nodes
  5. Remove the old node
→ repeat; app stays up if multi-replica + PDBs
```

### 🔹 Keys to zero downtime
| Lever | Why |
|---|---|
| **Multiple replicas** | So draining one node doesn't take the app down |
| **PodDisruptionBudgets (PDBs)** | Limit how many pods can be down during drain (Q504) |
| **`max surge`** | Add N extra new nodes during upgrade (faster + capacity maintained) |
| **Readiness probes** | New pods only get traffic when ready (Q505) |
| **Multi-AZ** | Survive zone issues during upgrade |
| **Test in non-prod first** | Validate the version |
| **Node image upgrades** | Regular **node OS/security** updates (separate from K8s version); **auto-upgrade channels** |

### 🔹 Key points
- **Control plane first, then nodes**, respecting **version skew**.
- **Rolling + surge + cordon/drain** keeps workloads up **if** apps are **multi-replica with PDBs + readiness probes**.
- **Auto-upgrade channels** (patch/stable) + **maintenance windows** automate it safely; **node image auto-upgrade** for OS/security patches.

> 💡 **AKS upgrades in two layers: control plane (K8s version, Azure-managed, HA) first, then node pools via rolling surge upgrade — add a new-version node, cordon + drain the old (respecting PodDisruptionBudgets), reschedule pods, remove old. Zero downtime needs multi-replica apps + PDBs + readiness probes + max-surge + multi-AZ. Use auto-upgrade channels + maintenance windows and node-image auto-upgrade for OS patches.**

### 🔹 One-line interview answer
> *"AKS upgrades happen at two layers, and the order matters: the control plane — the Kubernetes version, which Azure performs and keeps HA with only brief API blips — goes first, then the node pools, because nodes can't be newer than the control plane under the version-skew rules. The node upgrade is a rolling surge process: AKS adds a new node on the target version, cordons the old node so no new pods land, drains it by evicting pods while respecting PodDisruptionBudgets, lets those pods reschedule onto new or other nodes, then removes the old node, repeating across the pool. The keys to zero downtime are that apps run multiple replicas so draining one node doesn't take them down, PodDisruptionBudgets cap how many pods can be unavailable during drain, readiness probes ensure new pods only receive traffic when actually ready, max-surge adds extra nodes to maintain capacity and speed, and spreading across availability zones survives zone issues. I validate the version in non-prod first. Separately from the Kubernetes version, I keep node OS and security patched via node-image auto-upgrade, and I automate the whole thing safely with auto-upgrade channels like patch or stable plus maintenance windows."*

---

<a id="q497"></a>
## Q497. How does persistent storage work in AKS (CSI, StorageClasses, Disk vs Files)?

### 🔹 Definition
AKS provides **persistent storage** to pods via the **CSI (Container Storage Interface)** drivers for Azure storage, abstracted through **StorageClasses, PersistentVolumeClaims (PVCs), and PersistentVolumes (PVs)** — the standard Kubernetes storage model backed by Azure Disk, Files, or Blob.

### 🔹 The model
```
Pod → PVC (claim: size + StorageClass) → PV (actual volume) → Azure storage (Disk/Files/Blob)
        ↑ StorageClass defines HOW the PV is provisioned (dynamically)
```

### 🔹 The backing options (CSI drivers)
| Option | Type | Best for |
|---|---|---|
| **Azure Disk** | **Block**, **ReadWriteOnce** (one node) | **Single-pod** stateful (databases, per-pod data) — high performance |
| **Azure Files** | **SMB/NFS file share**, **ReadWriteMany** (many nodes) | **Shared** access across pods (shared config/content) |
| **Azure Blob** | Object (blobfuse/NFS) | Large unstructured / data-lake access |

### 🔹 Key concepts
| Concept | Role |
|---|---|
| **CSI drivers** | Azure Disk/Files/Blob CSI drivers (managed) provision + attach storage |
| **StorageClass** | Defines provisioner, SKU (Premium/Standard SSD), reclaim policy → **dynamic provisioning** |
| **PVC** | A pod's **request** for storage (size + class) |
| **PV** | The **actual** provisioned volume (bound to the PVC) |
| **Access modes** | **RWO** (Disk — one node) vs **RWX** (Files — many) |
| **StatefulSets** | Stable identity + **per-pod PVCs** (volumeClaimTemplates) for stateful apps |

### 🔹 Key point
- **Disk = block, RWO, one pod** (databases/high-perf); **Files = shared, RWX, many pods** (shared data). **StorageClass → dynamic PV provisioning**, **PVC = the claim**. Use **StatefulSets** for stateful apps (stable identity + per-pod disks). Pick **Premium SSD** for performance, right reclaim policy to avoid data loss.

> 💡 **AKS persistent storage uses CSI drivers (Azure Disk/Files/Blob) via the K8s model: a StorageClass defines how volumes are dynamically provisioned, a PVC is a pod's claim, a PV is the actual volume. Azure Disk = block, ReadWriteOnce (single-pod, databases, high-perf); Azure Files = SMB/NFS, ReadWriteMany (shared across pods). Use StatefulSets with per-pod PVCs for stateful apps; choose Premium SSD and a safe reclaim policy.**

### 🔹 One-line interview answer
> *"AKS provides persistent storage through CSI drivers for Azure storage, using the standard Kubernetes model: a StorageClass defines how volumes are dynamically provisioned — the provisioner, the SKU like Premium SSD, and the reclaim policy — a PersistentVolumeClaim is a pod's request for storage of a given size and class, and that binds to a PersistentVolume, the actual Azure-backed volume. The main backing options are Azure Disk, which is block storage with ReadWriteOnce access, so it attaches to one node at a time and is ideal for single-pod stateful workloads like databases with high performance; Azure Files, an SMB or NFS share with ReadWriteMany access, so many pods across nodes can share it, good for shared config or content; and Azure Blob for large unstructured or data-lake access. For stateful applications I use StatefulSets with volumeClaimTemplates, which give each pod a stable identity and its own persistent disk. The practical choices are picking Premium SSD when I need performance and setting the right reclaim policy so a deleted PVC doesn't accidentally destroy data."*

---

<a id="q498"></a>
## Q498. How do you manage identity and access in AKS (Entra RBAC, Workload Identity)?

### 🔹 Definition
AKS identity spans **two directions**:
- **User → cluster access** — authenticate users/admins to the cluster via **Entra ID**, authorize with **Kubernetes RBAC** (or **Azure RBAC for Kubernetes**).
- **Pod → Azure access** — let pods authenticate to **Azure resources** (Key Vault, Storage) via **Workload Identity** (federated, no secrets).

### 🔹 User → cluster
| Mechanism | Role |
|---|---|
| **Entra ID integration** | Users authenticate to the cluster with their **Entra identity** (SSO, MFA, Conditional Access) |
| **Kubernetes RBAC** | **Roles/RoleBindings** map Entra users/groups → K8s permissions (namespace-scoped least privilege) |
| **Azure RBAC for Kubernetes** | Manage K8s access via **Azure RBAC roles** instead of/alongside native K8s RBAC |
| **Local accounts disabled** | Disable the cluster admin cert → **force Entra auth** (secure) |

### 🔹 Pod → Azure (Workload Identity)
- **Microsoft Entra Workload ID** (the modern pattern, replacing pod-managed-identity) — a pod's **Kubernetes service account** is **federated** to an **Entra identity** → the pod gets **short-lived Azure tokens** to access Key Vault/Storage/etc. **No secrets** (Q189/Q305).
```
Pod (K8s ServiceAccount) ⇄ federated credential ⇄ Entra managed identity
   → short-lived token → Azure resource (Key Vault, Storage)
```

### 🔹 Key points
- **Entra + K8s/Azure RBAC** for **who can do what in the cluster** (SSO, MFA, least-privilege namespaces, **disable local accounts**).
- **Workload Identity** for **pods → Azure** — **federated, passwordless** (no stored secrets, no pod-identity sidecar).
- **Least privilege** everywhere — scoped RBAC roles, scoped workload identities (Q195).

> 💡 **AKS identity has two directions: user→cluster uses Entra ID integration for authentication (SSO/MFA) with Kubernetes RBAC or Azure RBAC for Kubernetes for authorization (disable local accounts to force Entra), and pod→Azure uses Microsoft Entra Workload Identity — the pod's K8s service account is federated to an Entra identity for short-lived Azure tokens with no stored secrets. Least privilege on both.**

### 🔹 One-line interview answer
> *"AKS identity works in two directions. First, user-to-cluster access: I integrate the cluster with Entra ID so users and admins authenticate with their Entra identity, getting SSO, MFA, and Conditional Access, and I authorize them with Kubernetes RBAC — Roles and RoleBindings mapping Entra users or groups to namespace-scoped permissions — or with Azure RBAC for Kubernetes to manage access through Azure roles. I disable the cluster's local admin accounts so everyone is forced through Entra, which is the secure default. Second, pod-to-Azure access: I use Microsoft Entra Workload Identity, the modern pattern that replaced pod-managed identity — a pod's Kubernetes service account is federated to an Entra managed identity, so the pod gets short-lived Azure tokens to reach Key Vault, Storage, or other resources with no stored secrets and no sidecar. Least privilege applies in both directions — scoped RBAC roles for users and scoped workload identities for pods. So it's Entra plus RBAC for who can do what in the cluster, and Workload Identity for passwordless pod access to Azure."*

---

<a id="q499"></a>
## Q499. How do you access Key Vault secrets from AKS pods?

### 🔹 Definition
Use the **Azure Key Vault Secrets Store CSI driver** (or the **External Secrets Operator**) combined with **Workload Identity** — so pods **mount Key Vault secrets as files/volumes** (or sync to K8s Secrets) **at runtime**, authenticated **passwordlessly** — no secrets in manifests.

### 🔹 How (Secrets Store CSI driver)
```
Pod ← mounts a CSI volume ← Secrets Store CSI driver + Azure KV provider
   → authenticates via WORKLOAD IDENTITY (pod's SA → Entra identity)
   → fetches secrets from Key Vault → mounted as files in the pod
   (optionally SYNCS to a K8s Secret for env vars)
```
1. Enable the **Key Vault Secrets Store CSI driver** add-on on AKS.
2. **Workload Identity** on the pod's service account (Q498) → KV access (RBAC: **Key Vault Secrets User**).
3. A **SecretProviderClass** declares which Key Vault secrets to mount.
4. The pod **mounts** the secrets as a **volume** (files) — fetched at runtime, rotated.

### 🔹 Why this way
| Benefit | Why |
|---|---|
| **No secrets in manifests/Git** | Secrets stay in **Key Vault**, mounted at runtime (Q329) |
| **Passwordless auth** | **Workload Identity** (no stored cred to reach KV) |
| **Rotation** | Secrets **refresh** (CSI auto-rotation) → short-lived |
| **Centralized** | One governed store (KV), RBAC, audit (Q472) |

### 🔹 Alternatives
- **External Secrets Operator** — syncs KV → K8s Secrets (similar goal).
- **Avoid:** plaintext K8s Secrets committed to Git (base64 ≠ encryption — Q329).

> 💡 **Use the Azure Key Vault Secrets Store CSI driver (or External Secrets Operator) with Workload Identity: a SecretProviderClass declares which Key Vault secrets to mount, the pod authenticates passwordlessly via its federated service account (Key Vault Secrets User role), and secrets are mounted as files at runtime (optionally synced to a K8s Secret), with auto-rotation — so no secrets live in manifests or Git.**

### 🔹 One-line interview answer
> *"I use the Azure Key Vault Secrets Store CSI driver together with Workload Identity, so pods get Key Vault secrets at runtime with no secrets in manifests or Git. I enable the CSI driver add-on on AKS, set up Workload Identity on the pod's service account federated to an Entra identity that has the Key Vault Secrets User role, and define a SecretProviderClass declaring which Key Vault secrets to pull. The pod then mounts those secrets as a CSI volume — they appear as files fetched directly from Key Vault at runtime — and I can optionally sync them to a Kubernetes Secret if I need them as environment variables. The benefits are that secrets stay centralized in Key Vault with RBAC and audit, authentication is passwordless through Workload Identity so there's no bootstrap credential, and the CSI driver supports auto-rotation so secrets stay fresh. An alternative is the External Secrets Operator, which syncs Key Vault into Kubernetes Secrets. What I avoid is committing plaintext Kubernetes Secret manifests to Git, since base64 is encoding, not encryption."*

---

<a id="q500"></a>
## Q500. What is a private AKS cluster, and when do you use it?

### 🔹 Definition
A **private AKS cluster** has its **API server exposed only via a private endpoint** inside your VNet (a private IP) — **no public API endpoint** — so cluster management traffic stays **entirely within your private network**.

### 🔹 How it works
```
Normal AKS:  kubectl → PUBLIC API server endpoint (over internet, Entra-auth)
Private AKS: kubectl → PRIVATE endpoint (private IP in VNet, via private DNS)
   → reachable only from the VNet / peered networks / VPN / ExpressRoute / jumpbox
```
- The **API server** gets a **private endpoint** + **private DNS zone**; **no public FQDN**.
- Access requires being **on the network** (VNet, peered, VPN/ExpressRoute, bastion/jumpbox, or a **self-hosted CI agent** in the VNet).

### 🔹 When to use it
| Driver | Why |
|---|---|
| **Security / no public exposure** | API server **not reachable from the internet** → smaller attack surface |
| **Compliance / regulated** | Finance/gov requiring **no public endpoints** |
| **Network isolation** | Everything on the **private network** (with private endpoints for ACR/KV too) |
| **Enterprise policy** | "No public IPs" mandates |

### 🔹 Trade-offs / considerations
- **Access complexity** — `kubectl`, **CI/CD**, and admins must reach the **private endpoint** (self-hosted agents in the VNet, VPN, bastion, `az aks command invoke`).
- **Private DNS** setup (resolve the private API FQDN).
- Pair with **private endpoints** for **ACR, Key Vault, Storage** → fully private cluster.

### 🔹 Key point
- **Private cluster = API server on a private endpoint only (no public)** → used for **security, compliance, and network isolation**. The cost is **access complexity** (CI/CD + admins need VNet reachability — self-hosted agents, VPN, bastion), and you pair it with **private endpoints for ACR/KV** for an end-to-end private setup.

> 💡 **A private AKS cluster exposes its API server only via a private endpoint in your VNet (no public endpoint), so management traffic stays private — reachable only from the VNet, peered networks, VPN/ExpressRoute, or a jumpbox/self-hosted agent. Use it for security (no internet exposure), compliance, and network isolation; the trade-off is access complexity for kubectl and CI/CD, and you pair it with private endpoints for ACR/Key Vault.**

### 🔹 One-line interview answer
> *"A private AKS cluster has its API server exposed only through a private endpoint inside your VNet — a private IP with a private DNS zone — and no public API endpoint at all, so all cluster-management traffic stays within your private network. With a normal cluster, kubectl hits a public API endpoint over the internet, authenticated by Entra; with a private cluster, kubectl reaches a private IP, so you have to be on the network — the VNet, a peered network, VPN or ExpressRoute, a bastion or jumpbox, or a self-hosted CI agent in the VNet, or use az aks command invoke. I use it when there's a requirement for no public exposure of the control plane — for security to shrink the attack surface, for compliance in regulated environments like finance, or for strict network isolation. The trade-off is access complexity: kubectl, admins, and crucially CI/CD pipelines all need VNet reachability, which usually means self-hosted pipeline agents inside the VNet, plus private DNS setup. And I pair it with private endpoints for ACR, Key Vault, and Storage so the whole cluster is end-to-end private."*

---

<a id="q501"></a>
## Q501. How do you implement network policies and pod-to-pod security?

### 🔹 Definition
**Network Policies** are Kubernetes resources that **control traffic between pods** (and to/from external endpoints) — defining **which pods can talk to which** — providing **micro-segmentation** inside the cluster (default K8s networking is **flat/open**).

### 🔹 How it works
- By default, **all pods can talk to all pods** (flat network).
- A **NetworkPolicy** selects pods (by label) and specifies **allowed ingress/egress** → once a pod is selected, **everything not allowed is denied** (default-deny for that pod).
```yaml
# deny all ingress to 'db' pods except from 'api' pods
kind: NetworkPolicy
spec:
  podSelector: { matchLabels: { app: db } }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: { matchLabels: { app: api } }
```

### 🔹 Implementation on AKS
| Option | Notes |
|---|---|
| **Azure Network Policy** | Azure's native network-policy engine |
| **Calico** | Popular, feature-rich policy engine |
| **Cilium (Azure CNI powered by Cilium)** | **eBPF**-based — performant policies + L7 |
- Enable a **network-policy engine** at cluster creation (it's not on by default).

### 🔹 Best practices
- **Default-deny** baseline — deny all, then **explicitly allow** needed flows (least privilege, Zero Trust — Q469).
- **Segment by tier** — e.g. only `api` → `db`, only `ingress` → `api`.
- **Egress control** — restrict pod **egress** (to external/other namespaces) too.
- Combine with **namespaces** (isolation boundary), **Cilium L7** for app-aware policy, and cluster-level controls (Q473).

### 🔹 Key point
- K8s is **flat by default** (all pods talk) — **Network Policies add micro-segmentation**: **default-deny + explicit allow** by pod labels/namespaces, controlling **ingress and egress**. Enable a **policy engine** (Azure/Calico/Cilium), segment by tier, and restrict egress — the in-cluster expression of **Zero Trust**.

> 💡 **Network Policies control pod-to-pod (and external) traffic by label/namespace — micro-segmentation, since K8s networking is flat/open by default. Selecting a pod makes it default-deny except what's allowed. Enable a policy engine on AKS (Azure Network Policy, Calico, or Cilium/eBPF), apply a default-deny baseline with explicit allows, segment by tier, and control egress — the in-cluster Zero Trust.**

### 🔹 One-line interview answer
> *"Network Policies are Kubernetes resources that control traffic between pods and to and from external endpoints, defining which pods can talk to which — they add micro-segmentation inside the cluster, which matters because Kubernetes networking is flat and open by default, meaning any pod can reach any pod. A NetworkPolicy selects pods by label and specifies allowed ingress and egress, and once a pod is selected, anything not explicitly allowed is denied — so it becomes default-deny for that pod. On AKS I enable a network-policy engine at cluster creation, since it's not on by default — the options are Azure's native Network Policy, Calico, or Cilium, which is eBPF-based and gives performant policies plus layer-7 awareness. My best practice is a default-deny baseline, then explicitly allowing only the flows I need — for example only the api pods can reach the db pods, and only the ingress can reach the api — segmenting by tier, and controlling egress too, not just ingress. Combined with namespaces as isolation boundaries, this is really the in-cluster expression of Zero Trust least-privilege networking."*

---

<a id="q502"></a>
## Q502. How do requests, limits and QoS classes work?

### 🔹 Definition
- **Requests** — the **guaranteed** resources (CPU/memory) a pod needs; the **scheduler** uses them to **place** pods (reserves capacity).
- **Limits** — the **maximum** resources a pod can use; the **runtime enforces** them (CPU **throttled**, memory **OOM-killed** if exceeded).
- **QoS class** — Kubernetes **assigns a Quality-of-Service class** based on requests/limits, affecting **eviction priority** under pressure.

### 🔹 Requests vs limits
| | **Request** | **Limit** |
|---|---|---|
| Meaning | **Guaranteed minimum** (reserved) | **Hard maximum** (capped) |
| Used by | **Scheduler** (placement) | **Runtime** (enforcement) |
| Exceed CPU | — | **Throttled** |
| Exceed memory | — | **OOMKilled** |

### 🔹 QoS classes (from requests/limits)
| QoS class | Condition | Eviction |
|---|---|---|
| **Guaranteed** | requests **==** limits (both set, equal) | **Last** to be evicted (highest priority) |
| **Burstable** | requests **<** limits (or only requests set) | Middle |
| **BestEffort** | **no** requests/limits | **First** evicted (lowest priority) |

### 🔹 Key points
- **Set requests** so the scheduler places pods correctly (too high = waste/over-provision — Q487; too low = contention/overcommit).
- **Set limits** to cap (prevent a pod starving others), but **careful with memory limits** (OOMKill) and **CPU limits** (throttling).
- **QoS** drives **eviction order** under node pressure — **Guaranteed** (requests==limits) survives longest; **BestEffort** dies first.
- **Right-sizing requests/limits** is key for **cost + reliability** (Q487).

> 💡 **Requests = guaranteed resources the scheduler reserves to place a pod; limits = hard max the runtime enforces (CPU throttled, memory OOMKilled over limit). QoS class derives from them: Guaranteed (requests==limits, evicted last), Burstable (requests<limits), BestEffort (none set, evicted first). Right-size requests for correct scheduling and cost; set limits to cap, carefully with memory.**

### 🔹 One-line interview answer
> *"Requests are the resources a pod is guaranteed — the scheduler uses them to decide placement and reserves that capacity on a node. Limits are the maximum a pod can use, enforced by the runtime: if a container exceeds its CPU limit it's throttled, and if it exceeds its memory limit it's OOM-killed. From the combination, Kubernetes assigns a Quality-of-Service class that drives eviction priority under node pressure: Guaranteed, where requests equal limits, is evicted last; Burstable, where requests are below limits or only requests are set, is in the middle; and BestEffort, with no requests or limits, is evicted first. The practical points are to set requests accurately so pods are scheduled correctly — too high wastes capacity and over-provisions, too low causes contention — and to set limits to stop one pod starving others, being especially careful with memory limits because exceeding them OOM-kills the pod, and aware that CPU limits cause throttling. Getting requests and limits right is central to both cost and reliability, and it's exactly what the Vertical Pod Autoscaler helps tune."*

---

<a id="q503"></a>
## Q503. How do you schedule pods (node selectors, affinity, taints/tolerations)?

### 🔹 Definition
Kubernetes scheduling controls on **which nodes pods land**, using several mechanisms that **attract** or **repel** pods:
| Mechanism | Does |
|---|---|
| **nodeSelector** | Simple: pod runs **only on nodes with matching labels** |
| **Node affinity** | Richer node selection — **required** (hard) or **preferred** (soft) rules, operators |
| **Pod affinity / anti-affinity** | Place pods **near / away from other pods** (co-locate / spread) |
| **Taints + Tolerations** | A node **taint repels** pods unless the pod **tolerates** it → **reserve nodes** |

### 🔹 Attract vs repel
- **nodeSelector / node affinity** — pod **chooses** nodes (attract: "run me on GPU nodes").
- **Taints/tolerations** — node **repels** pods (reserve: "only GPU workloads on this GPU pool"); a taint on the node + matching toleration on the pod.
- **Pod affinity/anti-affinity** — relative to **other pods** (co-locate related; **spread** replicas for HA — anti-affinity).

### 🔹 Common uses
```
GPU pool:  node taint "gpu=true:NoSchedule" + pod toleration + nodeSelector → only GPU pods land
HA spread: podAntiAffinity → spread replicas across nodes/zones (Q504)
System pool: taint "CriticalAddonsOnly" → keep app pods off (Q492)
Spot pool: taint spot nodes → only tolerant (interruptible) workloads
```

### 🔹 Key points
- **Taints/tolerations = reserve nodes** (node repels unless tolerated) — for **dedicated pools** (GPU, spot, system).
- **Node affinity/selector = target nodes** (pod attracts) — "run on this pool/zone/SKU".
- **Pod anti-affinity = spread** replicas (HA — don't put all on one node/zone).
- Combine: **taint** a pool + **toleration + affinity** on the workload to **pin** it there.

> 💡 **Pod scheduling: nodeSelector/node affinity attract a pod to nodes with matching labels (required or preferred); taints + tolerations repel pods from a node unless they tolerate it (reserve dedicated pools — GPU/spot/system); pod affinity/anti-affinity place pods relative to other pods (co-locate, or spread replicas for HA). Pin a workload to a pool by tainting it + adding a matching toleration and affinity.**

### 🔹 One-line interview answer
> *"Kubernetes scheduling controls which nodes pods land on, with mechanisms that either attract or repel. nodeSelector is the simple one — a pod runs only on nodes with matching labels. Node affinity is the richer version, with required hard rules or preferred soft rules and operators, to target a specific pool, zone, or SKU. Pod affinity and anti-affinity place pods relative to other pods — affinity to co-locate related pods, anti-affinity to spread replicas across nodes and zones for high availability. And taints and tolerations work the other way: a taint on a node repels pods unless the pod carries a matching toleration, which lets me reserve nodes. The common pattern is combining them to pin a workload to a dedicated pool — I taint a GPU or spot or system node pool, then give the right workloads a matching toleration plus node affinity so only they land there. So taints-and-tolerations reserve nodes, node affinity and selectors target nodes, and pod anti-affinity spreads replicas for resilience."*

---

<a id="q504"></a>
## Q504. How do you ensure high availability in AKS (zones, PDBs, multi-replica)?

### 🔹 Definition
HA in AKS means the application **survives node, zone, and upgrade disruptions** — achieved by **running multiple replicas, spreading them across availability zones, and protecting them during disruptions with PodDisruptionBudgets**.

### 🔹 The HA levers
| Lever | How |
|---|---|
| **Multiple replicas** | Run **≥2–3 replicas** (Deployment) → survive a pod/node loss |
| **Availability Zones** | **Node pools across AZs** + **spread pods across zones** (topology spread / anti-affinity) → survive a zone outage |
| **PodDisruptionBudget (PDB)** | Limit how many replicas can be **voluntarily** down (drain/upgrade) → **maintain minimum availability** (Q496) |
| **Pod anti-affinity / topology spread** | **Spread replicas** across nodes/zones (don't cluster on one — Q503) |
| **Readiness probes** | Only route to **healthy** pods (Q505) |
| **Multiple node pools / AZ** | Node-level + zone-level redundancy |
| **Control-plane SLA** | **Uptime SLA** for the API server (paid) |
| **Cluster Autoscaler** | Replace failed capacity |

### 🔹 How they combine
```
≥3 replicas  +  spread across 3 AZs (topology spread)  +  PDB (minAvailable: 2)
   → survives a node failure, a zone outage, AND rolling upgrades
   with readiness probes ensuring traffic only hits healthy pods
```

### 🔹 Key points
- **Multi-replica + zone spread** = survive **node and zone** failures.
- **PDB** = survive **voluntary disruptions** (upgrades/drains) without dropping below a minimum (Q496).
- **Topology spread/anti-affinity** = actually **distribute** replicas (not all on one node/zone).
- **Readiness probes** = don't send traffic to unhealthy/starting pods.
- **Uptime SLA** for the control plane if you need the guarantee.

> 💡 **AKS HA: run multiple replicas, spread them across availability zones (topology spread constraints / anti-affinity so they don't cluster), protect them during drains/upgrades with PodDisruptionBudgets (minAvailable), and use readiness probes so traffic only hits healthy pods — surviving node failures, zone outages, and rolling upgrades. Add the control-plane Uptime SLA and Cluster Autoscaler for capacity recovery.**

### 🔹 One-line interview answer
> *"High availability in AKS means the application survives node, zone, and upgrade disruptions, and I achieve it by layering several things. First, run multiple replicas — at least two or three — so losing a pod or node doesn't take the app down. Second, spread those replicas across availability zones using node pools in multiple AZs plus topology spread constraints or pod anti-affinity, so they don't all cluster on one node or zone, which lets the app survive a full zone outage. Third, protect them during voluntary disruptions like node drains and upgrades with a PodDisruptionBudget that sets a minimum available, so an upgrade can't take too many replicas down at once. Fourth, readiness probes so traffic only routes to healthy, ready pods. The combination — say three replicas across three zones with a PDB of minAvailable two and readiness probes — survives a node failure, a zone outage, and rolling upgrades simultaneously. I'd also enable the control-plane Uptime SLA if I need the API-server guarantee, and the Cluster Autoscaler recovers lost capacity automatically."*

---

<a id="q505"></a>
## Q505. How do liveness, readiness and startup probes work?

### 🔹 Definition
**Probes** are health checks Kubernetes runs on a container to decide its state:
| Probe | Checks | Action on failure |
|---|---|---|
| **Liveness** | Is the container **alive/healthy**? | **Restart** the container |
| **Readiness** | Is the container **ready to serve traffic**? | **Remove from Service endpoints** (stop sending traffic) — no restart |
| **Startup** | Has the app **finished starting**? | Hold off liveness/readiness until startup succeeds (for slow-starting apps) |

### 🔹 How each behaves
- **Liveness** fails → **restart** the container (recover from a deadlock/hung state).
- **Readiness** fails → **stop routing traffic** to it (but keep it running) — e.g. a dependency is temporarily down, or the pod is still warming up.
- **Startup** → for **slow-starting** apps: liveness/readiness **don't run until startup passes** (prevents a slow app being killed by liveness prematurely).

### 🔹 Probe types
- **HTTP GET** (`/healthz`), **TCP socket**, **exec** command, **gRPC**.

### 🔹 Best practices
| Practice | Why |
|---|---|
| **Separate liveness vs readiness logic** | Liveness = "am I broken (restart me)"; readiness = "can I serve now" — **don't make liveness depend on external deps** (a down dependency shouldn't restart-loop you) |
| **Readiness checks dependencies** | So traffic stops if a dependency is unavailable (Q402) |
| **Startup probe for slow apps** | Avoid premature liveness kills |
| **Tune thresholds/timeouts** | Avoid flapping |

### 🔹 Key point
- **Liveness = restart if broken; readiness = stop traffic if not ready (no restart); startup = give slow apps time before the others run.** The key subtlety: **don't let liveness depend on external dependencies** (that causes restart loops — use readiness for that), and **readiness controls traffic** so unhealthy/starting pods are taken out of rotation (critical for zero-downtime deploys — Q496/Q506).

> 💡 **Liveness probe → restart the container if it's broken (hung/deadlocked); readiness probe → remove it from Service endpoints (stop traffic) if not ready, without restarting; startup probe → delay liveness/readiness for slow-starting apps so they aren't killed prematurely. Keep liveness independent of external deps (or you get restart loops); readiness should check deps and gate traffic — key for zero-downtime rollouts.**

### 🔹 One-line interview answer
> *"Probes are the health checks Kubernetes runs on a container. The liveness probe checks whether the container is alive and healthy, and if it fails, Kubernetes restarts the container — so it recovers from a hung or deadlocked state. The readiness probe checks whether the container is ready to serve traffic, and if it fails, Kubernetes removes the pod from the Service's endpoints so no traffic is routed to it, but it does not restart it — which is right for when a pod is still warming up or a dependency is temporarily unavailable. The startup probe is for slow-starting apps: liveness and readiness don't run until the startup probe succeeds, which prevents a slow app from being prematurely killed by the liveness probe. They can be HTTP, TCP, exec, or gRPC checks. The key subtlety is to keep liveness independent of external dependencies — if liveness depends on a database being up, a database blip restart-loops all your pods, so dependency checks belong in readiness instead. And readiness is what makes zero-downtime rollouts work, because new pods only receive traffic once they're actually ready."*

---

<a id="q506"></a>
## Q506. How do you do rolling updates and rollbacks of a deployment?

### 🔹 Definition
A **rolling update** gradually **replaces old pods with new ones** (a new image/config) **without downtime** — the default **Deployment** strategy. A **rollback** reverts to a **previous known-good revision**.

### 🔹 Rolling update
```
Deployment update (new image) → RollingUpdate strategy:
  gradually create new-version pods + terminate old ones
  controlled by maxSurge (extra new pods) + maxUnavailable (how many can be down)
  readiness probes gate: new pods get traffic only when READY
→ zero downtime (if multi-replica + probes)
```
- **`strategy: RollingUpdate`** with **`maxSurge`** (how many **extra** new pods) and **`maxUnavailable`** (how many old can be **down**) — tune the pace/safety.
- **Readiness probes** ensure a new pod **receives traffic only when ready** (Q505) — so a broken new version doesn't serve.
- **`Recreate`** strategy = kill all old, then create new (downtime) — only when versions can't coexist.

### 🔹 Rollback
```bash
kubectl rollout status deployment/myapp     # watch the rollout
kubectl rollout undo deployment/myapp        # roll back to the previous revision
kubectl rollout undo deployment/myapp --to-revision=3   # specific revision
kubectl rollout history deployment/myapp     # see revisions
```
- Kubernetes keeps a **revision history** → **`rollout undo`** reverts fast (redeploy the previous ReplicaSet).
- In **GitOps** (Argo CD), rollback = **`git revert`** → reconcile (Q508).

### 🔹 Key points
- **RollingUpdate + readiness probes + maxSurge/maxUnavailable** = **zero-downtime** deploys (new pods proven ready before old removed).
- **Rollback** via **`kubectl rollout undo`** (revision history) or **git revert** in GitOps — fast because the previous version is known.
- **Progressive delivery** (canary/blue-green) via **Argo Rollouts / service mesh** for safer rollouts (Q458/Q514).

> 💡 **A Deployment's RollingUpdate strategy gradually replaces old pods with new, controlled by maxSurge (extra new) and maxUnavailable (how many down), with readiness probes gating traffic so a broken version never serves — zero downtime with multi-replica. Rollback via kubectl rollout undo (revision history) or git revert in GitOps. Use Argo Rollouts/mesh for canary/blue-green.**

### 🔹 One-line interview answer
> *"A rolling update is the default Deployment strategy — it gradually replaces old pods with new ones carrying the new image or config, without downtime. It's controlled by maxSurge, how many extra new pods can be created, and maxUnavailable, how many old pods can be down at once, so I tune the pace and safety. Crucially, readiness probes gate it — a new pod only starts receiving traffic once it's actually ready — so a broken new version never serves users, and with multiple replicas that gives true zero downtime. There's also a Recreate strategy that kills all old pods then creates new ones, which has downtime and I only use when versions can't coexist. For rollback, Kubernetes keeps a revision history, so kubectl rollout undo reverts fast to the previous ReplicaSet, or I can target a specific revision, and rollout history shows them. In my GitOps setup with Argo CD, rollback is simply a git revert that Argo reconciles. And for safer, progressive rollouts — canary or blue-green with automated analysis — I'd use Argo Rollouts or a service mesh rather than a plain rolling update."*

---

<a id="q507"></a>
## Q507. How do you monitor and log an AKS cluster?

### 🔹 Definition
Monitor AKS across **cluster/infrastructure, workloads, and applications** using **Container Insights (logs + metrics), Azure Managed Prometheus (metrics), Azure Managed Grafana (dashboards)**, and **App Insights/OpenTelemetry** for app telemetry (ties to Sec 17).

### 🔹 The stack (recap from Q390)
| Signal | Tooling |
|---|---|
| **Container logs + inventory** | **Container Insights** (`ama-logs`) → **Log Analytics** (KQL) |
| **Metrics** (cluster + app) | **Azure Managed Prometheus** (`ama-metrics`, ServiceMonitors) → **PromQL** |
| **Dashboards** | **Azure Managed Grafana** (PromQL + KQL) + Container Insights blade |
| **App traces/APM** | **App Insights / OpenTelemetry** (distributed tracing — Q393) |
| **Control-plane logs** | **Diagnostic settings** → Log Analytics |
| **Alerts** | **Prometheus alerts + metric/log alerts** → action groups (Q391/Q392) |

### 🔹 What to watch (K8s-specific)
| Level | Signals |
|---|---|
| **Cluster/nodes** | Node CPU/memory/disk, node ready status, capacity/allocatable (USE — Q397) |
| **Kubernetes** | Pod restarts, **CrashLoopBackOff**, pending pods, deployment health, PV usage |
| **Workloads** | Per-pod CPU/mem vs requests/limits, HPA activity |
| **App** | RED (rate/errors/duration) + traces (Q382) |
| **Events** | **K8s events** (OOMKills, evictions, scheduling failures) |

### 🔹 Key points
- **Container Insights (logs) + Managed Prometheus (metrics) + Managed Grafana (dashboards)** = the **AKS-native observability stack** (your Prometheus/Grafana skills apply — Q388/Q389).
- **App-level** via **OpenTelemetry → App Insights** (traces).
- **Alert** on node/pod health, restarts, saturation, SLOs; watch **K8s events** for OOMKills/evictions.
- **Everything as IaC** + dashboards as code.

> 💡 **Monitor AKS with Container Insights (container logs + inventory → Log Analytics/KQL), Azure Managed Prometheus (cluster + app metrics via ServiceMonitors → PromQL), Azure Managed Grafana (dashboards), and App Insights/OpenTelemetry for app traces, plus diagnostic settings for control-plane logs. Watch node USE, pod restarts/CrashLoops/pending, HPA activity, K8s events (OOMKills/evictions), and app RED — alerting on health and SLOs.**

### 🔹 One-line interview answer
> *"I monitor AKS across infrastructure, workloads, and applications with the Azure-native stack, which maps directly to my Prometheus and Grafana experience. Container Insights, via the agent, ships container logs and pod and node inventory to Log Analytics where I query with KQL, and the Azure Managed Prometheus add-on scrapes cluster metrics — kube-state-metrics, node-exporter, cAdvisor — and app metrics via ServiceMonitors, queried with PromQL. I visualize both in Azure Managed Grafana alongside the Container Insights blade, instrument apps with OpenTelemetry into Application Insights for distributed tracing, and enable diagnostic settings for control-plane logs. The Kubernetes-specific things I watch are node USE signals like CPU, memory, and disk and node-ready status; pod health — restarts, CrashLoopBackOff, pending pods, deployment health, and persistent-volume usage; per-pod usage against requests and limits plus HPA activity; Kubernetes events for OOMKills, evictions, and scheduling failures; and application RED metrics with traces. I alert on node and pod health, restart rates, saturation, and SLO breaches, routed to action groups, and I manage the monitoring config and dashboards as code."*

---

<a id="q508"></a>
## Q508. How do you implement GitOps for AKS (Argo CD / Flux)?

### 🔹 Definition
**GitOps** makes **Git the single source of truth** for the cluster's desired state, with an **in-cluster operator continuously reconciling** the live cluster to match Git — **pull-based** delivery. **Argo CD** and **Flux** are the leading operators (Flux is also the **AKS GitOps add-on**).

### 🔹 How it works (recap from Q352)
```
Desired state (manifests/Helm/Kustomize) in Git
   ↓ Argo CD / Flux (in-cluster) watches the repo
CONTINUOUSLY RECONCILES cluster → Git (self-healing)
   Git change → auto-sync to cluster; drift → corrected
```

### 🔹 Argo CD vs Flux
| | **Argo CD** | **Flux** |
|---|---|---|
| Style | **UI-rich**, Application CRDs | **Lightweight, CLI/GitOps-toolkit**, modular |
| AKS | Deploy yourself (Helm) | **Native AKS GitOps add-on** (Microsoft-supported) |
| Both | Pull-based reconcile, Helm/Kustomize, self-healing, multi-cluster | Same core model |

### 🔹 The CI/CD split (recap)
- **CI (pipeline):** build/test → **push image to ACR** → **update the image tag in the Git manifest repo** (PR).
- **CD (GitOps):** **Argo CD/Flux reconciles** the Git change into the cluster — **pipeline never `kubectl apply`s to prod**.

### 🔹 Benefits
| Benefit | Why |
|---|---|
| **Git = source of truth** | Audit, history, PR review, **git-revert rollback** |
| **Pull-based** | Cluster creds **stay in-cluster** (pipeline needs no cluster-admin) — more secure |
| **Self-healing** | Drift auto-corrected to match Git |
| **Declarative + consistent** | Multi-cluster, reproducible |

### 🔹 Key point
- **GitOps (Argo CD/Flux) = Git as truth + in-cluster pull-based reconciliation + self-healing.** Pipeline does CI and **commits the manifest/image-tag change**; the operator reconciles it — giving **audit, easy rollback (git revert), security (no external cluster creds), and drift correction**. This is **your background** (Argo CD).

> 💡 **GitOps for AKS: Git holds the desired state (manifests/Helm/Kustomize) and an in-cluster operator — Argo CD or Flux (the latter is the native AKS GitOps add-on) — continuously reconciles the cluster to match Git, pull-based and self-healing. CI builds + commits the image tag to Git; the operator deploys. Benefits: Git as audited source of truth, git-revert rollback, cluster creds stay in-cluster, and automatic drift correction.**

### 🔹 One-line interview answer
> *"GitOps makes Git the single source of truth for the cluster's desired state, with an in-cluster operator continuously reconciling the live cluster to match Git — it's pull-based and self-healing, and it's my background with Argo CD. The desired state — manifests, Helm, or Kustomize — lives in Git, and Argo CD or Flux, running in the cluster, watches the repo and reconciles any difference, auto-syncing Git changes into the cluster and correcting drift back to Git. Flux is actually available as the native, Microsoft-supported AKS GitOps add-on, while Argo CD I'd deploy via Helm and it has a richer UI with Application CRDs — both share the same core model. The clean split with CI/CD is that the pipeline does CI — build, test, push the image to ACR — and then commits the new image tag into the Git manifest repo via a PR, and the GitOps operator reconciles that into the cluster, so the pipeline never runs kubectl apply against production. The benefits are that Git gives full audit, history, and PR review with trivial rollback by git revert; it's pull-based so cluster credentials stay in-cluster and the pipeline needs no cluster-admin, which is more secure; and it's self-healing against drift."*

---

<a id="q509"></a>
## Q509. How do you manage configuration and secrets (ConfigMaps, Secrets, external)?

### 🔹 Definition
- **ConfigMap** — stores **non-sensitive configuration** (key-values, files) injected into pods as **env vars or mounted files**.
- **Secret** — stores **sensitive data** (passwords, tokens, certs) — **base64-encoded, not encrypted** by default (⚠️).
- **External secrets** — the **secure approach**: keep real secrets in **Key Vault**, inject via **CSI driver / External Secrets Operator** (Q499).

### 🔹 The options
| Mechanism | For | Security |
|---|---|---|
| **ConfigMap** | Non-sensitive config | Fine (not secret) |
| **Kubernetes Secret** | Sensitive data | **base64 only — NOT encryption**; enable **etcd encryption at rest** + RBAC; **don't commit to Git** |
| **Key Vault + CSI driver / ESO** | Real secrets (best) | **Centralized, encrypted, rotated, Workload Identity** (Q499) |
| **Sealed Secrets / SOPS** | Secrets that must be in Git (GitOps) | **Encrypted** in Git, decrypted in-cluster (Q329) |

### 🔹 Best practices
- **ConfigMaps** for non-sensitive config (inject as env/files); **decouple config from image** (12-factor).
- **Secrets:** remember **base64 ≠ encryption** → enable **encryption at rest for etcd**, lock down **RBAC**, and **never commit** Secret manifests to Git.
- **Prefer external secrets** — **Key Vault + CSI driver + Workload Identity** so real secrets live in KV (centralized, rotated, passwordless) — the production pattern.
- **GitOps + secrets** — use **Sealed Secrets/SOPS** (encrypted in Git) or **External Secrets** (reference KV) — not plaintext.

### 🔹 Key point
- **ConfigMap = non-sensitive config; Secret = sensitive but only base64** (so encrypt etcd + RBAC + keep out of Git); **the real answer is external secrets** — **Key Vault via the CSI driver + Workload Identity** — so secrets are **centralized, encrypted, rotated, and passwordless**, never in manifests (Q499/Q472).

> 💡 **ConfigMaps hold non-sensitive config (env/files, decoupled from the image); Kubernetes Secrets hold sensitive data but are only base64-encoded, not encrypted — so enable etcd encryption at rest, lock down RBAC, and never commit them to Git. The production pattern is external secrets: Key Vault via the Secrets Store CSI driver + Workload Identity (centralized, encrypted, rotated, passwordless), or Sealed Secrets/SOPS for GitOps.**

### 🔹 One-line interview answer
> *"ConfigMaps store non-sensitive configuration as key-values or files, injected into pods as environment variables or mounted files, which keeps config decoupled from the image per twelve-factor principles. Kubernetes Secrets store sensitive data like passwords and tokens, but the critical caveat is they're only base64-encoded, not encrypted — so if I use native Secrets I enable encryption at rest for etcd, lock down RBAC tightly, and never commit Secret manifests to Git. But the real production answer is external secrets: keep the actual secrets in Azure Key Vault and inject them via the Secrets Store CSI driver with Workload Identity, so they're centralized, encrypted, rotated, and accessed passwordlessly, never living in a manifest. And when I'm doing GitOps where a manifest must be in Git, I use Sealed Secrets or SOPS so the secret is encrypted in Git and decrypted in-cluster, or the External Secrets Operator to reference Key Vault — never plaintext. So ConfigMaps for non-sensitive config, and for secrets, strongly prefer Key Vault with the CSI driver over native Kubernetes Secrets."*

---

<a id="q510"></a>
## Q510. How do you package and deploy apps with Helm?

### 🔹 Definition
**Helm** is the **package manager for Kubernetes** — it packages an app's manifests into a **chart** (templated, versioned, reusable), with **values** for configuration, so you **install/upgrade/rollback** an app as a single unit across environments.

### 🔹 Core concepts
| Concept | Role |
|---|---|
| **Chart** | A **package** of templated K8s manifests + metadata (`Chart.yaml`) |
| **Templates** | Manifests with **Go templating** (`{{ .Values.x }}`) → parameterized |
| **values.yaml** | **Default config**; override per env (`-f values-prod.yaml` / `--set`) |
| **Release** | An **installed instance** of a chart (named, versioned, revisioned) |
| **Repository** | Where charts are hosted (incl. **OCI/ACR**) |

### 🔹 How you use it
```bash
helm install myapp ./chart -f values-prod.yaml     # install
helm upgrade myapp ./chart -f values-prod.yaml --set image.tag=v2   # upgrade
helm rollback myapp 1                               # rollback to revision 1
helm list                                           # releases
```

### 🔹 Why Helm (for DevOps)
| Benefit | Why |
|---|---|
| **Templating + values** | **One chart, many environments** (per-env values — Q328) — DRY |
| **Versioned releases** | **Upgrade/rollback** as a unit (release revisions) |
| **Reuse** | **Public/private charts** (ingress-nginx, prometheus) — don't reinvent |
| **Packaging** | Ship your app as a **versioned chart** (in ACR/OCI) |
| **CI/CD + GitOps** | `helm upgrade` in pipelines; **Argo CD/Flux render Helm** (Q508) |

### 🔹 Helm vs Kustomize
- **Helm** — **templating + packaging + release lifecycle** (versioned, rollback, repos); best for **distributing/parameterizing** apps.
- **Kustomize** — **overlay/patch** base manifests (no templating); simpler for **env overrides**. Often **combined** (Helm for packaging, Kustomize/values for env).

> 💡 **Helm is Kubernetes' package manager: a chart packages templated manifests + a values.yaml for config, installed as a versioned release you can upgrade and roll back. Use per-env values files for one-chart-many-environments (DRY), reuse public/private charts, ship your app as a versioned chart in ACR/OCI, and drive it from CI/CD or GitOps (Argo CD/Flux render Helm). Helm = templating + packaging + release lifecycle; Kustomize = overlays.**

### 🔹 One-line interview answer
> *"Helm is the package manager for Kubernetes — it packages an application's manifests into a chart, which is templated, versioned, and reusable, with a values file for configuration, so I install, upgrade, and roll back the whole app as a single unit. A chart is the package with Go-templated manifests, values.yaml holds the defaults which I override per environment with a values-prod file or --set, and an installed instance is a release with revision history. In practice I helm install or upgrade with the right values file and image tag, and helm rollback reverts to a previous revision. The DevOps value is big: one chart serves many environments through per-environment values files, keeping things DRY; releases are versioned so upgrade and rollback are clean; I reuse public charts like ingress-nginx and prometheus rather than reinventing; I ship my own app as a versioned chart in ACR as an OCI artifact; and it drives from CI/CD with helm upgrade or from GitOps, since Argo CD and Flux can render Helm charts. Compared to Kustomize, Helm is templating plus packaging plus release lifecycle while Kustomize is overlay patching — I often combine them, Helm for packaging and values or Kustomize for environment overrides."*

---

<a id="q511"></a>
## Q511. How do you troubleshoot a pod stuck in Pending / CrashLoopBackOff / ImagePullBackOff?

### 🔹 "How to answer in the interview"
A **classic K8s troubleshooting** question — show you **know what each state means and the diagnostic steps**. Narrate: **describe the pod → read events/logs → identify the specific cause → fix.**

### 🔹 The three states & causes
| State | Means | Common causes |
|---|---|---|
| **Pending** | Pod **can't be scheduled** onto a node | **Insufficient resources** (CPU/mem — no node fits requests), **node selector/affinity/taint** mismatch, **no nodes** (autoscaler scaling), **unbound PVC** |
| **CrashLoopBackOff** | Container **starts then crashes repeatedly** | **App error on startup** (bad config/missing env/secret), **failing liveness probe**, **OOMKilled** (memory limit), missing dependency, bad command |
| **ImagePullBackOff / ErrImagePull** | Can't **pull the image** | **Wrong image name/tag**, **registry auth failure** (ACR pull perms/imagePullSecret), image doesn't exist, **network/private registry** unreachable |

### 🔹 The diagnostic flow
```
kubectl describe pod <pod>     → EVENTS (the #1 source: scheduling, pull, OOM reasons)
kubectl logs <pod>             → app logs (crash reason)
kubectl logs <pod> --previous  → logs from the CRASHED container (CrashLoop)
kubectl get events             → cluster events
```

### 🔹 Fixes by state
- **Pending:** check `describe` events → **add capacity** (scale nodes/Cluster Autoscaler), **fix requests** (too high), **fix nodeSelector/taint** mismatch (Q503), **fix unbound PVC** (StorageClass — Q497).
- **CrashLoopBackOff:** `kubectl logs --previous` → fix **app error/config/missing secret**; check **memory limit (OOMKilled)** → raise limit (Q502); check **liveness probe** (too aggressive — Q505).
- **ImagePullBackOff:** verify **image name/tag**, fix **registry auth** (ACR role / managed identity / imagePullSecret), check **registry reachability** (private endpoint).

### 🔹 Key point
- **`kubectl describe pod` (events) + `kubectl logs --previous` are the core tools.** **Pending = scheduling** (resources/affinity/PVC), **CrashLoopBackOff = app/config/OOM/probe** (check previous logs), **ImagePullBackOff = image name/auth/registry**. Read events first — they usually **name the exact cause**.

> 💡 **Pending = can't schedule (insufficient resources, node selector/taint mismatch, unbound PVC) → describe events, add capacity/fix requests. CrashLoopBackOff = container crashes repeatedly (app error, bad config/missing secret, OOMKilled, bad liveness probe) → kubectl logs --previous. ImagePullBackOff = can't pull image (wrong tag, ACR auth, registry unreachable) → fix image/auth. kubectl describe pod (events) + logs --previous are the core tools; events usually name the cause.**

### 🔹 One-line interview answer
> *"My first two commands are always kubectl describe pod, to read the events which usually name the exact cause, and kubectl logs, with --previous to see the crashed container's logs. Pending means the pod can't be scheduled — the common causes are insufficient CPU or memory so no node fits its requests, a nodeSelector, affinity, or taint mismatch, no available nodes while the autoscaler is still scaling, or an unbound PersistentVolumeClaim — and I fix it by adding node capacity, correcting over-high requests, fixing the scheduling constraints, or sorting out the PVC's StorageClass. CrashLoopBackOff means the container starts then crashes repeatedly — usually an app error on startup like bad config or a missing env var or secret, an OOMKill from hitting the memory limit, a too-aggressive liveness probe, or a bad command — and kubectl logs --previous shows me the crash reason, then I fix the config, raise the memory limit, or relax the probe. ImagePullBackOff means it can't pull the image — a wrong image name or tag, registry authentication failure like missing ACR pull permissions or imagePullSecret, or the private registry being unreachable — and I fix the image reference, the registry auth via managed identity or role assignment, or the network path. The key is reading the describe events first, because they almost always point straight at the cause."*

---

<a id="q512"></a>
## Q512. How do you troubleshoot a Service that isn't reachable?

### 🔹 "How to answer in the interview"
A **network-troubleshooting** question — show a **systematic path** from pod to Service to ingress to external. Narrate: **are the pods healthy → is the Service selecting them → is DNS/networking working → is ingress/LB configured.**

### 🔹 The troubleshooting layers (inside-out)
```
1. PODS healthy?        kubectl get pods → Running + READY (probes passing — Q505)
2. SERVICE → pods?      kubectl get endpoints <svc> → are there ENDPOINTS?
                         (empty = selector doesn't match pod labels!)
3. DNS working?         from a pod: nslookup <svc>  (CoreDNS)
4. Reach from in-cluster? kubectl exec → curl <svc>:<port>
5. NETWORK POLICY?      a policy blocking the traffic? (Q501)
6. INGRESS / LB?        ingress rules, controller, external IP, TLS, health probes (Q494)
7. EXTERNAL?            NSG/firewall, DNS, public IP
```

### 🔹 Common causes by layer
| Layer | Cause |
|---|---|
| **Pods** | Not Running/Ready (CrashLoop, failing readiness — Q511/Q505) |
| **Service endpoints** | **Selector labels don't match pod labels** → **no endpoints** (the #1 cause); wrong `targetPort` |
| **DNS** | CoreDNS issue; wrong service name/namespace (FQDN) |
| **Network policy** | A **default-deny / policy blocking** the traffic (Q501) |
| **Ingress** | Wrong host/path rule, controller down, no external IP, TLS/cert issue, backend health probe failing (Q494) |
| **External** | **NSG/firewall** blocking, LB health probe failing, DNS not pointing to the ingress IP |

### 🔹 Key points
- **Check endpoints first** — `kubectl get endpoints` — **empty endpoints = Service selector doesn't match pod labels** (by far the most common cause) or pods not Ready.
- **Work inside-out** — pods → Service/endpoints → DNS → in-cluster reachability → network policy → ingress → external (NSG/firewall/DNS).
- **`kubectl exec … curl`** to test from **inside** the cluster isolates in-cluster vs ingress/external.
- **Port mismatches** (`port` vs `targetPort` vs containerPort) are a classic trap.

> 💡 **Troubleshoot an unreachable Service inside-out: are pods Running + Ready (probes)? Does the Service have endpoints (kubectl get endpoints — empty means the selector doesn't match pod labels, the #1 cause)? Does DNS resolve (CoreDNS)? Can you curl it from inside a pod? Is a NetworkPolicy blocking it? Then ingress (rules/controller/IP/TLS/health probe) and external (NSG/firewall/DNS). Check endpoints and port mappings first.**

### 🔹 One-line interview answer
> *"I work inside-out, from the pods to the outside world. First, are the pods actually Running and Ready — if readiness probes are failing, they're pulled from the Service, so that's often it. Second, and this is the number-one cause, I run kubectl get endpoints on the Service: if there are no endpoints, the Service's selector labels don't match the pods' labels, or the pods aren't Ready — an empty endpoints list is the classic bug. I also check the port mapping, since a mismatch between the Service port, targetPort, and the container port is a common trap. Third, DNS — from inside a pod I nslookup the service name to check CoreDNS and that I'm using the right name and namespace. Fourth, I kubectl exec into a pod and curl the Service directly to isolate whether the problem is in-cluster or at the ingress and external layer. Fifth, I check whether a NetworkPolicy is blocking the traffic, especially with a default-deny baseline. Then for external access I check the ingress — the host and path rules, that the controller is running, there's an external IP, TLS and certs are valid, and the backend health probe is passing — and finally the external path: NSG or firewall rules, the load-balancer health probe, and that DNS points to the ingress IP. But I always check endpoints and port mappings first, because that's where the problem usually is."*

---

<a id="q513"></a>
## Q513. How do you optimize AKS reliability and cost together?

### 🔹 Definition
Balance **reliability** (HA, headroom) against **cost** (efficiency, no waste) — they can **conflict** (more replicas/headroom = more reliable but costlier), so you optimize for **right-sized reliability at minimal cost** rather than one at the other's expense.

### 🔹 Levers that serve BOTH
| Lever | Reliability | Cost |
|---|---|---|
| **Right-size requests/limits** | Correct scheduling, no OOM/throttle | No over-provisioning (Q502/Q487) |
| **HPA + Cluster Autoscaler** | Scale up for load (reliable under demand) | Scale down when idle (cheap) |
| **Spot node pools (for tolerant workloads)** | (with PDB + fallback) | Big savings (Q485) |
| **Multi-AZ + PDB + anti-affinity** | **HA** (zone/node survival) | Minimal extra cost |
| **Scale-to-zero (non-prod/batch, KEDA)** | — | Pay only when running |
| **Node-pool tiering** | Critical on stable, batch on spot | Match cost to criticality |

### 🔹 The balance (where they tension)
- **Replicas/headroom:** more = reliable but costlier → **right-size** (enough for HA + burst, not excess); use **autoscaling** so headroom is **elastic** not static.
- **Spot:** cheap but **interruptible** → use for **fault-tolerant** workloads **with PDBs + an on-demand fallback pool**, not critical stateful.
- **Multi-AZ:** small cost for big reliability — **worth it for prod**.

### 🔹 The approach
1. **Right-size** everything (pods + nodes) — eliminates waste **and** prevents OOM/contention (both goals).
2. **Autoscale** (HPA + Cluster Autoscaler + KEDA) — **elastic**: reliable under load, cheap when idle.
3. **Spot for tolerant, on-demand for critical** (mixed node pools) — cost **without** sacrificing critical reliability.
4. **Multi-AZ + PDB + anti-affinity** for HA (cheap insurance).
5. **Scale-to-zero** non-prod/batch.
6. **Monitor both** — SLOs (reliability) + cost per namespace (Q487/Q507).

### 🔹 Key point
- **Many levers serve both** (right-sizing, autoscaling) — eliminate waste **while** meeting demand. Where they **tension** (replicas, spot, headroom), **right-size for adequate HA elastically** (autoscale, not static over-provisioning) and **tier by criticality** (spot for tolerant, on-demand/multi-AZ for critical). **Optimize for reliability-per-dollar**, monitored on **both** SLOs and cost.

> 💡 **Optimize AKS reliability and cost together: right-sizing (pods+nodes) and autoscaling (HPA + Cluster Autoscaler + KEDA) serve both — eliminate waste while meeting demand elastically. Where they tension, right-size for adequate HA rather than static over-provisioning, tier by criticality (spot for fault-tolerant with PDBs + on-demand fallback, on-demand + multi-AZ for critical), scale non-prod to zero, and monitor both SLOs and per-namespace cost. Optimize reliability-per-dollar.**

### 🔹 One-line interview answer
> *"Reliability and cost can conflict — more replicas and headroom are more reliable but cost more — so I optimize for adequate reliability at minimal cost rather than trading one for the other, and I lean on the many levers that serve both. Right-sizing pods and nodes is the big one: accurate requests and limits eliminate over-provisioning waste while also preventing OOM-kills and contention, so it helps cost and reliability at once. Autoscaling — HPA, Cluster Autoscaler, and KEDA — makes headroom elastic rather than static, so I'm reliable under load and cheap when idle. Where they genuinely tension, I tier by criticality: spot node pools for fault-tolerant and batch workloads, but always with PodDisruptionBudgets and an on-demand fallback pool, while critical and stateful workloads run on on-demand nodes spread across availability zones. Multi-AZ with PDBs and anti-affinity is cheap insurance for big reliability gains, and I scale non-prod and batch to zero. Finally I monitor both sides — SLOs and error budgets for reliability, and per-namespace cost for efficiency — so I'm explicitly optimizing reliability-per-dollar, not maximizing either in isolation."*

---

<a id="q514"></a>
## Q514. What is a service mesh, and when would you use one on AKS?

### 🔹 Definition
A **service mesh** is an **infrastructure layer that manages service-to-service communication** — adding **traffic management, security (mTLS), and observability** to microservices **transparently** (via **sidecar proxies** or eBPF), **without changing app code**.

### 🔹 What it provides
| Capability | Detail |
|---|---|
| **Traffic management** | **Fine-grained routing**, **canary/blue-green**, retries, timeouts, circuit breaking, load balancing |
| **Security** | **Automatic mTLS** (encrypt + authenticate service-to-service), authz policies |
| **Observability** | **Automatic metrics, traces, logs** for all service-to-service traffic (golden signals) |
| **Resilience** | Retries, timeouts, circuit breakers, fault injection |

### 🔹 How it works
```
Each pod gets a SIDECAR proxy (Envoy) — or eBPF (Cilium) —
  all service traffic flows THROUGH the mesh proxies
  → mesh applies mTLS, routing, retries, telemetry transparently
Control plane (Istio/Linkerd) configures the proxies
```

### 🔹 Options on AKS
- **Istio** (the **AKS Istio-based add-on** — managed), **Linkerd**, **Open Service Mesh** (retired), **Cilium Service Mesh** (eBPF).

### 🔹 When to use one (and when NOT)
| Use when | Avoid when |
|---|---|
| **Many microservices** needing **mTLS, fine-grained traffic control, uniform observability** | **Few services** — overkill |
| **Zero-trust** service-to-service (mTLS everywhere) | Simpler needs met by **ingress + app libraries** |
| **Advanced progressive delivery** (canary by %, mirroring) | The **added complexity/overhead** isn't justified |
| **Consistent resilience** (retries/circuit-breaking) without app code | Small teams/clusters |

### 🔹 Key point
- A service mesh adds **mTLS, advanced traffic management, and uniform observability** to service-to-service comms **transparently** (sidecars/eBPF) — **use it when you have many microservices needing zero-trust mTLS, fine-grained/progressive traffic control, and consistent telemetry**, but it adds **complexity + overhead**, so **don't adopt it for a handful of services** where ingress + libraries suffice.

> 💡 **A service mesh (Istio/Linkerd/Cilium) is an infrastructure layer managing service-to-service comms via sidecar proxies or eBPF — adding automatic mTLS, fine-grained traffic management (canary/retries/circuit-breaking), and uniform observability transparently, no app code change. Use it for many microservices needing zero-trust mTLS, progressive delivery, and consistent telemetry; avoid it for a few services where the complexity and overhead aren't justified.**

### 🔹 One-line interview answer
> *"A service mesh is an infrastructure layer that manages service-to-service communication, adding traffic management, security, and observability to microservices transparently — without changing application code — usually via sidecar proxies like Envoy injected into each pod, or increasingly an eBPF dataplane. It gives me automatic mutual TLS to encrypt and authenticate service-to-service traffic, fine-grained traffic management like percentage-based canary, blue-green, retries, timeouts, and circuit breaking, and automatic metrics, traces, and logs for all internal traffic — uniform golden-signal observability. On AKS the main options are the managed Istio-based add-on, Linkerd, and Cilium Service Mesh. I'd use one when I have many microservices that need zero-trust mTLS everywhere, advanced progressive delivery like traffic mirroring and weighted canaries, and consistent resilience and telemetry without baking it into every app. But it adds real complexity and per-request overhead, so I wouldn't adopt it for just a handful of services where an ingress controller plus app-level libraries already cover the need — a mesh is a 'many microservices at scale' tool, not a default."*

---

<a id="q515"></a>
## Q515. Design a production-grade AKS platform.

### 🔹 "How to answer in the interview"
A **capstone design** pulling together **everything** — networking, security, scaling, HA, GitOps, observability, cost — into a **production platform**. This is your **core strength**; structure it as a **platform** (cluster + workloads + delivery + security + observability + cost), all **IaC**.

### 🔹 The design
```
┌── CLUSTER FOUNDATION (IaC — Terraform) ──────────────────────┐
│  PRIVATE AKS cluster · Azure CNI Overlay · multi-AZ           │
│  Node pools: system (tainted) + user (on-demand) + SPOT       │
│  + GPU (if needed) · Cluster Autoscaler per pool              │
│  Entra-integrated RBAC · local accounts disabled · Uptime SLA │
└───────────────────────────────────────────────────────────────┘
        ↓
┌── SECURITY ──────────────────────────────────────────────────┐
│  Workload Identity (pod→Azure, no secrets) · Key Vault CSI    │
│  Network Policies (default-deny) · private endpoints (ACR/KV) │
│  Defender for Containers · signed images + admission control  │
│  Pod Security (Azure Policy) · WAF ingress                    │
└───────────────────────────────────────────────────────────────┘
        ↓
┌── NETWORKING + INGRESS ──────────────────────────────────────┐
│  Hub-spoke · ingress (App Gateway+WAF / NGINX) · TLS from KV  │
│  (optional) service mesh (Istio) for mTLS + traffic mgmt      │
└───────────────────────────────────────────────────────────────┘
        ↓
┌── SCALING + HA ──────────────────────────────────────────────┐
│  HPA + Cluster Autoscaler + KEDA (event-driven) ·             │
│  multi-replica + multi-AZ + PDBs + anti-affinity ·            │
│  readiness/liveness/startup probes · right-sized req/limits   │
└───────────────────────────────────────────────────────────────┘
        ↓
┌── DELIVERY (GitOps) ─────────────────────────────────────────┐
│  CI → image to ACR (scanned+signed) → commit tag to Git →     │
│  Argo CD/Flux reconciles · Helm/Kustomize · Argo Rollouts     │
│  (canary) · progressive delivery (Sec 15/16)                  │
└───────────────────────────────────────────────────────────────┘
        ↓
┌── OBSERVABILITY + COST ──────────────────────────────────────┐
│  Managed Prometheus + Grafana + Container Insights +          │
│  OpenTelemetry/App Insights · SLOs/alerts · cost: spot +      │
│  scale-to-zero + right-sizing + namespace cost attribution    │
└───────────────────────────────────────────────────────────────┘
```

### 🔹 The narrative (by layer)
1. **Cluster foundation (IaC):** a **private AKS cluster** with **Azure CNI Overlay**, **multi-AZ**, **Entra-integrated RBAC** with **local accounts disabled**, **Uptime SLA**; node pools = **system (tainted)** + **user on-demand** + **spot** (+ **GPU** if needed), each with **Cluster Autoscaler** — all **Terraform** (Q491–493/500).
2. **Security:** **Workload Identity** (pod→Azure, no secrets), **Key Vault CSI** for secrets, **default-deny Network Policies**, **private endpoints** for ACR/KV, **Defender for Containers**, **signed images + admission control**, **Pod Security via Azure Policy**, **WAF ingress** (Q474/498/499/501).
3. **Networking + ingress:** **hub-spoke**, **ingress** (App Gateway + WAF or NGINX) with **TLS from Key Vault**; optional **Istio service mesh** for **mTLS + traffic management** if many microservices (Q494/514).
4. **Scaling + HA:** **HPA + Cluster Autoscaler + KEDA**; **multi-replica across AZs + PDBs + anti-affinity**; **readiness/liveness/startup probes**; **right-sized requests/limits** (Q495/502/504/505).
5. **Delivery (GitOps):** **CI builds → scanned+signed image to ACR → commit tag to Git → Argo CD/Flux reconciles**; **Helm/Kustomize**; **Argo Rollouts** for **canary** (Q508/510, Sec 15).
6. **Observability + cost:** **Managed Prometheus + Grafana + Container Insights + OpenTelemetry/App Insights**; **SLOs + alerts**; **cost** via **spot + scale-to-zero + right-sizing + namespace cost attribution** (Q507/513, Sec 17/21).

### 🔹 Why it's strong
- A **complete production platform**: **private + multi-AZ + autoscaled** cluster, **defense-in-depth security** (Workload Identity, Network Policies, Defender, signed images), **HA** (multi-AZ/PDB/probes), **GitOps delivery** with **progressive rollout**, **full observability** (Prometheus/Grafana/traces), and **cost optimization** (spot/scale-to-zero/right-sizing) — **all as IaC** — showcasing **your K8s + GitOps + SRE strengths**.

> 💡 **Production AKS platform (all IaC): private multi-AZ cluster, Azure CNI Overlay, system/user/spot node pools with autoscaling, Entra RBAC (local accounts off); security — Workload Identity, Key Vault CSI, default-deny Network Policies, private endpoints, Defender for Containers, signed images + admission control, Pod Security; ingress (App Gateway+WAF) + optional Istio mTLS; HPA+CA+KEDA scaling, multi-replica/PDB/anti-affinity/probes for HA; GitOps delivery (Argo CD/Flux + Helm, Argo Rollouts canary); observability (Managed Prometheus/Grafana/Container Insights/OTel) + SLOs; cost (spot/scale-to-zero/right-sizing/namespace attribution).**

### 🔹 One-line interview answer
> *"I'd design it as a complete platform across six layers, all defined as Terraform. The cluster foundation is a private AKS cluster with Azure CNI Overlay for IP-efficient networking, spread across availability zones, Entra-integrated RBAC with local accounts disabled, and the Uptime SLA — with node pools for system workloads tainted off, on-demand user workloads, a spot pool for fault-tolerant work, and GPU if needed, each with the Cluster Autoscaler. Security is defense in depth: Workload Identity so pods reach Azure passwordlessly, Key Vault via the CSI driver for secrets, default-deny Network Policies for micro-segmentation, private endpoints for ACR and Key Vault, Defender for Containers for posture and runtime threats, signed images with admission control so only trusted images run, Pod Security enforced through Azure Policy, and a WAF on the ingress. Networking is hub-spoke with an Application Gateway ingress plus WAF terminating TLS from Key Vault, and an optional Istio service mesh for mTLS and fine-grained traffic management if there are many microservices. For scaling and HA, HPA plus Cluster Autoscaler plus KEDA for event-driven workloads, multiple replicas spread across zones with PodDisruptionBudgets and anti-affinity, proper readiness, liveness, and startup probes, and right-sized requests and limits. Delivery is GitOps, which is my background — CI builds, scans, and signs the image to ACR and commits the tag to Git, and Argo CD or Flux reconciles it into the cluster using Helm or Kustomize, with Argo Rollouts for canary progressive delivery. And observability and cost: Managed Prometheus, Grafana, Container Insights, and OpenTelemetry into App Insights with SLO-based alerting, and cost optimized through spot pools, scale-to-zero for non-prod, right-sizing, and per-namespace cost attribution. So it's private, multi-AZ, autoscaled, defense-in-depth secured, HA, GitOps-delivered, fully observable, and cost-optimized — entirely as infrastructure as code."*

---
