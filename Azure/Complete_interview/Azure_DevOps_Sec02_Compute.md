# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 2: Azure Compute Services

> **Format per question:** Definition → Explanation → Production example → Flowchart (where useful) → One-line interview answer. Scenario questions add a **"How to answer in the interview"** box.
> 💡 **AWS→Azure bridge notes** map Azure concepts to AWS/EKS where helpful.

---

## 📑 Table of Contents — Section 2

- [Q16. What are Azure Virtual Machines, and how do they work?](#q16)
- [Q17. Difference between Azure VMs, VM Scale Sets, App Service, Container Apps and Azure Functions?](#q17)
- [Q18. How do you select the appropriate VM size for CPU-intensive or memory-intensive workloads?](#q18)
- [Q19. Difference between Azure managed disks, temporary disks and ephemeral OS disks?](#q19)
- [Q20. Difference between a VM availability set and an availability zone?](#q20)
- [Q21. How does Virtual Machine Scale Sets autoscaling work?](#q21)
- [Q22. How do you configure scaling rules based on CPU, memory or custom metrics?](#q22)
- [Q23. How do you securely connect to a private Azure VM without exposing SSH or RDP to the internet?](#q23)
- [Q24. What is Azure Bastion, and when would you use it?](#q24)
- [Q25. How do Azure VM extensions and cloud-init work?](#q25)
- [Q26. How would you create a reusable VM image using Azure Compute Gallery?](#q26)
- [Q27. What is the difference between stopping a VM and deallocating it?](#q27)
- [Q28. How would you troubleshoot a VM that is running but cannot be accessed?](#q28)
- [Q29. An Azure VM reports 100% CPU utilization. How would you investigate?](#q29)
- [Q30. How do you collect memory and disk utilization metrics from an Azure VM?](#q30)
- [Q31. How do you configure Azure VM backup and recovery?](#q31)
- [Q32. How do you troubleshoot VM boot failures using Boot Diagnostics and Serial Console?](#q32)
- [Q33. How would you migrate a production VM to a different size with minimal disruption?](#q33)
- [Q34. How do Azure Spot VMs work, and what are their limitations?](#q34)
- [Q35. How would you automate deployment of 50 VMs using Terraform and Python?](#q35)

---

<a id="q16"></a>
## Q16. What are Azure Virtual Machines, and how do they work?

### 🔹 Definition
An **Azure Virtual Machine (VM)** is an **IaaS compute resource** — an on-demand virtual server running on Azure's hypervisors. You pick an **OS image**, a **size** (CPU/memory), **disks**, and **networking**, and you manage the OS and app while Azure manages the physical hardware.

### 🔹 How it works (the building blocks)
A VM is never just "a VM" — it's composed of linked resources:
| Component | Role |
|---|---|
| **Image** | OS + preinstalled software it boots from (Marketplace or custom) |
| **Size (SKU)** | CPU/memory/family, e.g. `Standard_D4s_v5` |
| **OS + data disks** | **Managed Disks** (persistent block storage) |
| **NIC** | Network interface in a **subnet**, with **NSG** (firewall) |
| **Public/Private IP** | Connectivity |
| **Managed identity** | AWS-keyless access to other Azure services |
| **Extensions / cloud-init** | Bootstrap/config at boot (Q25) |

It lives in a **resource group**, in a **VNet/subnet**, and you reach it via SSH/RDP (ideally Bastion, Q24) or run workloads on it.

> 💡 **AWS→Azure bridge:** Azure VM ≈ EC2 instance. Image ≈ AMI, Managed Disk ≈ EBS, NSG ≈ security group, VM size ≈ instance type, managed identity ≈ instance profile/IRSA.

### 🔹 Production example
A bank runs a legacy trading app on a `Standard_D8s_v5` VM: custom image, Premium SSD managed disks, a NIC in a private subnet with an NSG allowing only app ports from the load balancer, a system-assigned managed identity to read secrets from Key Vault, and cloud-init to install the agent at boot.

### 🔹 One-line interview answer
> *"An Azure VM is an IaaS virtual server on Azure's hypervisors — I choose an OS image, a size for CPU and memory, managed disks, and networking, and I manage the OS and app while Azure manages the hardware. It's composed of linked resources: the image it boots from, managed disks, a NIC in a subnet with an NSG, optionally a managed identity for keyless access to other services, and extensions or cloud-init for bootstrap. It's essentially Azure's EC2 — image is the AMI, managed disk is EBS, NSG is the security group."*

---

<a id="q17"></a>
## Q17. What is the difference between Azure VMs, Virtual Machine Scale Sets, App Service, Container Apps and Azure Functions?

### 🔹 Definition
Five Azure compute options, from **most control/most ops** to **most managed/least ops**:

| Service | What it is | Model | Best for |
|---|---|---|---|
| **Virtual Machines** | Single IaaS server(s) you manage | IaaS | Full OS control, legacy, stateful apps |
| **VM Scale Sets (VMSS)** | A **group of identical VMs** that **autoscale** | IaaS | Scalable VM fleets behind a load balancer |
| **App Service** | Managed platform to host **web apps/APIs** | PaaS | Web apps/APIs without managing servers |
| **Container Apps** | Managed **serverless containers** (on K8s/KEDA under the hood) | PaaS/serverless | Microservices/containers without managing K8s |
| **Azure Functions** | **Event-driven serverless functions** | Serverless (FaaS) | Short, event-triggered tasks; scale-to-zero |

### 🔹 How to choose
```
Need full OS control / legacy?        → VM
Need a scalable fleet of identical VMs? → VMSS
Hosting a web app/API, want PaaS?      → App Service
Running containers, don't want K8s ops? → Container Apps
Event-driven, short-lived, pay-per-run? → Functions
```

> 💡 **VM = one server. VMSS = autoscaling server fleet. App Service = managed web host. Container Apps = serverless containers. Functions = event-driven FaaS.** Control decreases, managed-ness increases down the list.

> 💡 **AWS→Azure bridge:** VM ≈ EC2; VMSS ≈ EC2 Auto Scaling Group; App Service ≈ Elastic Beanstalk/App Runner; Container Apps ≈ ECS Fargate / App Runner; Functions ≈ Lambda.

### 🔹 Production example
A platform: a **Function** triggered by Blob upload does quick validation (scale-to-zero, pay-per-run); the main **API on App Service** (managed, deployment slots); **containerized microservices on Container Apps** (serverless, no AKS ops); a legacy batch engine on a **VMSS** (autoscaling VMs); and a single legacy licensing server on a **VM** (full OS control).

### 🔹 Flowchart
```mermaid
flowchart TD
    A[Workload] --> B{Full OS control / legacy?}
    B -->|Yes, single| VM[Virtual Machine]
    B -->|Yes, scalable fleet| VMSS[VM Scale Set]
    B -->|No| C{Containers?}
    C -->|Yes, no K8s ops| CA[Container Apps]
    C -->|No, web app/API| AS[App Service]
    C -->|Event-driven, short| FN[Functions]
```

### 🔹 One-line interview answer
> *"They range from most control to most managed. A VM is a single IaaS server I fully manage. A VM Scale Set is an autoscaling fleet of identical VMs behind a load balancer — like an AWS Auto Scaling Group. App Service is a managed PaaS web host for apps and APIs. Container Apps is serverless containers on managed Kubernetes and KEDA, so I run containers without operating a cluster. And Functions is event-driven serverless that scales to zero and bills per run, like Lambda. I pick based on how much OS and infrastructure control I actually need."*

---

<a id="q18"></a>
## Q18. How do you select the appropriate VM size for CPU-intensive or memory-intensive workloads?

### 🔹 Definition
Azure VM sizes are grouped into **families** optimized for different bottlenecks — you match the family to the workload's dominant need, then right-size.

### 🔹 The families (what the letters mean)
| Family | Optimized for | Example | Use for |
|---|---|---|---|
| **B** | Burstable (cheap, variable) | `B2s` | Dev/test, low/variable load |
| **D** (Dv5/Dsv5) | **General purpose** (balanced) | `D4s_v5` | Web/app servers, most workloads |
| **F** (Fsv2) | **Compute-optimized** (high CPU) | `F8s_v2` | CPU-bound: batch, analytics, gaming |
| **E** (Esv5) | **Memory-optimized** (high RAM) | `E8s_v5` | In-memory DBs, caches, large datasets |
| **M** | Massive memory | `M128s` | SAP HANA, huge in-memory |
| **L** (Lsv3) | **Storage-optimized** (high disk IOPS) | `L8s_v3` | NoSQL, data warehouses |
| **N** (NC/ND) | **GPU** | `NC6s_v3` | ML training/inference, rendering |

### 🔹 How to select
1. **Profile the workload** — CPU-bound, memory-bound, disk-I/O-bound, or GPU?
2. **Match the family** — CPU-intensive → **F** (compute-optimized); memory-intensive → **E** (memory-optimized); balanced → **D**.
3. **Right-size with data** — use Azure Monitor metrics / Azure Advisor to pick the size; avoid over-provisioning.
4. **Consider cost** — B-series for variable, Reserved/Savings for steady (Q506), Spot for fault-tolerant (Q34).

> 💡 **CPU-intensive → F-series (compute-optimized). Memory-intensive → E-series (memory-optimized). Balanced → D-series.** Profile first, then right-size with metrics.

> 💡 **AWS→Azure bridge:** D ≈ `m`, F ≈ `c`, E ≈ `r`, L ≈ `i`, N ≈ `p`/`g`, B ≈ `t` burstable. Same families-by-bottleneck idea as EC2.

### 🔹 Production example
A CPU-heavy risk-calculation batch job → **F-series** (`F16s_v2`) for the high vCPU:price ratio. An in-memory caching tier → **E-series** (`E16s_v5`) for RAM. A general API tier → **D-series**. Azure Advisor flags over-provisioned VMs to right-size down and save.

### 🔹 One-line interview answer
> *"I match the VM family to the workload's bottleneck, then right-size with metrics. CPU-intensive goes on the F-series, which is compute-optimized; memory-intensive on the E-series, memory-optimized; balanced workloads on the general-purpose D-series; storage-heavy on L; and GPU work on the N-series. I profile the workload first, use Azure Monitor and Advisor to pick and right-size the SKU rather than over-provisioning, and consider B-series for variable load and Spot or Reserved pricing for cost. It's the same family-by-bottleneck logic as EC2 — D maps to m, F to c, E to r."*

---

<a id="q19"></a>
## Q19. What is the difference between Azure managed disks, temporary disks and ephemeral OS disks?

### 🔹 Definition
Three kinds of VM disk with very different **persistence**:
- **Managed disk** — **persistent** block storage managed by Azure (OS or data disk). Survives VM stop/deallocate/restart. Backed by durable storage, replicated.
- **Temporary disk** — a **local, non-persistent** disk on the physical host (the `D:`/`/dev/sdb` "temp" drive). **Data is LOST** on deallocate/host change. For scratch/pagefile only.
- **Ephemeral OS disk** — the **OS disk stored on local host storage** (not remote managed storage) — **non-persistent**, fast, free, but **lost** on deallocate/reimage. For **stateless** VMs where the OS is disposable.

> 💡 **Managed = persistent & durable. Temporary = scratch, lost on deallocate. Ephemeral OS = disposable fast OS disk for stateless VMs.**

### 🔹 Comparison
| | **Managed disk** | **Temporary disk** | **Ephemeral OS disk** |
|---|---|---|---|
| Persists? | ✅ Yes | ❌ No (scratch) | ❌ No (reset on reimage) |
| Where | Remote managed storage | Local host SSD | Local host SSD |
| Cost | Charged | Free (included) | Free (no storage cost) |
| Use | OS + data you keep | Pagefile, temp, cache | Stateless VMs/VMSS, fast reimage |

### 🔹 Managed disk tiers (bonus)
Standard HDD → Standard SSD → **Premium SSD** → **Ultra Disk** (highest IOPS/throughput) — pick by IOPS/latency needs.

> 💡 **AWS→Azure bridge:** Managed disk ≈ EBS; temporary disk ≈ EC2 instance store (ephemeral); ephemeral OS disk ≈ an instance-store-backed root volume.

### 🔹 Production example
A stateless web VMSS uses **ephemeral OS disks** (fast reimage, no storage cost — the OS is disposable, config comes from cloud-init), with the app writing only to **managed data disks** for anything persistent, and the **temporary disk** for a swap file. A stateful database VM uses a **Premium SSD managed OS + data disks** so nothing is lost on deallocate.

### 🔹 One-line interview answer
> *"Managed disks are persistent, durable block storage — OS and data disks that survive stop, deallocate, and restart, like EBS. The temporary disk is a local host SSD for scratch like pagefiles, and its data is lost on deallocate, like an EC2 instance store. An ephemeral OS disk puts the OS disk on local host storage — fast and free but non-persistent, reset on reimage — so it's for stateless VMs and scale sets where the OS is disposable and config comes from cloud-init. I keep anything persistent on managed data disks."*

---

<a id="q20"></a>
## Q20. What is the difference between a VM availability set and an availability zone?

### 🔹 Definition
Two mechanisms for VM high availability at **different scopes**:
- **Availability Set** — protects against **failures within a single data center**. Azure spreads the VMs across **fault domains** (separate racks/power/network) and **update domains** (patched at different times) **inside one data center**.
- **Availability Zone** — protects against a **whole data-center failure**. VMs are spread across **physically separate data centers (zones)** within the region.

> 💡 **Availability Set = resilience within one datacenter (racks/updates). Availability Zone = resilience across datacenters.** Zones are the stronger protection.

### 🔹 Comparison
| | **Availability Set** | **Availability Zone** |
|---|---|---|
| Protects against | Rack/hardware failure + update reboots **within a DC** | Entire **data-center** failure |
| Mechanism | Fault domains + update domains | Physically separate DCs |
| SLA | ~99.95% | ~99.99% (across zones) |
| Scope | Single data center | Multiple DCs in a region |

### 🔹 Key points
- **Fault domain** = isolated hardware (power/network/rack) → protects against a rack failure.
- **Update domain** = group rebooted together during maintenance → ensures not all VMs reboot at once.
- **Zones are preferred** for the highest availability; availability sets are older/for when zones aren't available.
- You generally **can't combine both** on the same VMs — choose zones for stronger HA.

> 💡 **AWS→Azure bridge:** An **availability zone** is the same concept as an AWS AZ. An **availability set** (fault/update domains in one DC) has **no direct AWS equivalent** — it's intra-datacenter spreading.

### 🔹 Production example
A critical API: deploy the VMs **across 3 availability zones** (survives a DC outage, 99.99% SLA). A less-critical internal tool where the region lacks zones: use an **availability set** with ≥2 fault domains so a rack failure or a maintenance reboot doesn't take all instances down at once.

### 🔹 One-line interview answer
> *"An availability set protects against failures within a single data center — Azure spreads the VMs across fault domains, which are separate racks with independent power and network, and update domains, which are rebooted at different times during maintenance, so a rack failure or a patch reboot never takes everything down. An availability zone protects against an entire data-center failure by spreading VMs across physically separate data centers in the region, giving a higher SLA. Zones are the stronger choice and the same concept as AWS AZs; the availability set is intra-datacenter spreading with no direct AWS equivalent."*

---

<a id="q21"></a>
## Q21. How does Virtual Machine Scale Sets autoscaling work?

### 🔹 Definition
A **VM Scale Set (VMSS)** manages a group of **identical VMs** and can **automatically add/remove instances** based on demand (autoscale), keeping the right capacity behind a load balancer.

### 🔹 How autoscaling works
1. **A scale set** defines a VM template (image, size) + instance count.
2. **Autoscale rules** watch a **metric** (CPU %, memory, queue length, custom) over a time window.
3. **Scale-out rule** — when the metric exceeds a threshold (e.g. avg CPU > 75% for 10 min) → **add N instances**.
4. **Scale-in rule** — when it drops below a threshold (e.g. CPU < 25%) → **remove N instances**.
5. **Min/max bounds** cap the range; a **cool-down** period prevents flapping.
6. New instances boot from the image + cloud-init/extensions and join the load balancer automatically.

### 🔹 Scaling modes
- **Metric-based** (reactive) — scale on CPU/memory/custom metrics.
- **Scheduled** — scale on a time pattern (e.g. up at 9am, down at 7pm) for predictable load.
- Combine both (schedule baseline + metric safety net).

> 💡 **VMSS autoscale = rules on a metric with min/max bounds and cool-down; scale-out adds instances past a high threshold, scale-in removes them below a low one.** Scheduled scaling handles predictable patterns.

> 💡 **AWS→Azure bridge:** VMSS ≈ EC2 Auto Scaling Group; autoscale rules ≈ target-tracking/step scaling policies; scheduled scaling is the same idea as Q8 in the AWS bank.

### 🔹 Production example
A web tier VMSS: min 3, max 20, scale-out +3 when avg CPU > 70% for 10 min, scale-in −1 when CPU < 30% for 15 min, 5-min cool-down — plus a **scheduled** scale to 10 instances at 8:30am for the morning rush. New VMs boot from the image, run cloud-init, and auto-register with the load balancer.

### 🔹 Flowchart
```mermaid
flowchart TD
    M[Metric: CPU/memory/custom] --> R{Threshold?}
    R -->|High e.g. >75%| OUT[Scale out: add instances]
    R -->|Low e.g. <25%| IN[Scale in: remove instances]
    OUT --> B[Bounds: respect min/max + cool-down]
    IN --> B
    SCHED[Scheduled rule] -.-> OUT
```

### 🔹 One-line interview answer
> *"A VM Scale Set manages a fleet of identical VMs and autoscales them on rules. I define a metric like average CPU, a scale-out rule to add instances when it exceeds a threshold for a window, a scale-in rule to remove them when it drops, min and max bounds, and a cool-down to prevent flapping. New instances boot from the image with cloud-init and auto-join the load balancer. I can also use scheduled scaling for predictable patterns, like scaling up before the morning rush, often combined with metric-based rules as a safety net. It's Azure's equivalent of an EC2 Auto Scaling Group."*

---

<a id="q22"></a>
## Q22. How do you configure scaling rules based on CPU, memory or custom metrics?

### 🔹 Definition
Autoscale rules are defined on a **VMSS (or App Service plan)** as **metric → condition → action**, using **Azure Monitor** metrics. CPU is built-in; memory and custom metrics need the right metric source.

### 🔹 How to configure each
| Metric | Source | Note |
|---|---|---|
| **CPU %** | Built-in VMSS/host metric (`Percentage CPU`) | Works out of the box |
| **Memory** | Needs the **Azure Monitor Agent** / guest metrics — memory isn't a host metric, it's **inside the OS** | Install AMA + Data Collection Rule to emit `Available Memory` |
| **Custom** | **Application Insights custom metrics** or a metric you push (e.g. queue length, requests/sec) | Scale on app-level signals |
| **Queue-based** | Storage Queue / Service Bus message count | Scale workers on backlog |

A rule specifies: metric, aggregation (avg/max), **threshold**, **duration** (time window), **operator**, and **action** (increase/decrease by count or percent), plus **cool-down**.

> 💡 Key gotcha (same as AWS): **CPU is a host metric and works immediately, but memory lives inside the guest OS — you need the Azure Monitor Agent with a Data Collection Rule to scale on memory.** Custom/app metrics come from App Insights.

### 🔹 Example (conceptual / CLI)
```bash
# Scale out when avg CPU > 75% over 10 min
az monitor autoscale rule create \
  --resource-group rg --autoscale-name vmss-autoscale \
  --condition "Percentage CPU > 75 avg 10m" --scale out 3

# Scale in when avg CPU < 25%
az monitor autoscale rule create ... \
  --condition "Percentage CPU < 25 avg 10m" --scale in 1
```

### 🔹 Production example
A worker VMSS scales on **Storage Queue length** (a custom/queue metric): +2 instances when messages > 1000, −1 when < 100 — so it scales with actual backlog, not just CPU. Memory-based scaling for a cache tier required installing the **Azure Monitor Agent + DCR** to expose the guest memory metric first.

### 🔹 One-line interview answer
> *"Autoscale rules are metric, condition, and action on the scale set via Azure Monitor. CPU percentage is a built-in host metric that works immediately. Memory is the gotcha — it lives inside the guest OS, so I install the Azure Monitor Agent with a Data Collection Rule to emit available-memory before I can scale on it, the same issue as needing the CloudWatch agent in AWS. Custom metrics come from Application Insights or ones I push, like queue length for scaling workers on backlog. Each rule sets the metric, aggregation, threshold, duration, action, and a cool-down to prevent flapping."*

---

<a id="q23"></a>
## Q23. How do you securely connect to a private Azure VM without exposing SSH or RDP to the internet?

### 🔹 Definition
A private VM (no public IP, or you don't want open 22/3389) still needs admin access. The goal: **no inbound SSH/RDP from the internet**, access controlled by identity and logged.

### 🔹 The options (best first)
| Method | How | Why good |
|---|---|---|
| **Azure Bastion** (preferred) | Managed jump service; browser/CLI SSH/RDP over TLS to the private IP | **No public IP on the VM, no open 22/3389**, RBAC-controlled, logged (Q24) |
| **Just-in-Time (JIT) VM access** | Defender for Cloud opens the port only for a requested window to a specific IP | Port closed by default, time-boxed |
| **Bastion + private only** | VM has no public IP at all | Smallest attack surface |
| **VPN / ExpressRoute** | Reach the private IP over a private connection | For on-prem admins |
| **Azure Arc / Run Command / SSM-like** | Run commands without a session | No interactive session needed |

> 💡 The modern answer is **Azure Bastion** — SSH/RDP to the private IP through a managed, TLS, RBAC-controlled, logged service, with **no public IP and no inbound 22/3389 on the VM**. This is Azure's equivalent of AWS SSM Session Manager / bastion done right.

### 🔹 Production example
Prod VMs have **no public IP**; admins connect via **Azure Bastion** (RBAC-gated, every session logged), and the NSG allows 22/3389 **only from the Bastion subnet**, never the internet. For rare direct needs, **JIT access** opens the port for 1 hour to the requester's IP only.

### 🔹 Flowchart
```mermaid
flowchart TD
    ADMIN[Admin via browser/CLI] -->|TLS, RBAC| BAS[Azure Bastion - in VNet]
    BAS -->|SSH/RDP to private IP| VM[Private VM - no public IP]
    NSG[NSG allows 22/3389 only from Bastion subnet] -. protects .- VM
    LOG[Logs every session] -.- BAS
```

### 🔹 One-line interview answer
> *"I use Azure Bastion — a managed jump service that gives browser or CLI SSH and RDP to the VM's private IP over TLS, so the VM needs no public IP and no inbound 22 or 3389 from the internet, access is RBAC-controlled, and sessions are logged. The NSG then allows those ports only from the Bastion subnet. For occasional direct access I'd use Just-in-Time VM access from Defender for Cloud, which opens the port only for a time-boxed window to a specific IP. It's the Azure equivalent of doing bastion or SSM Session Manager properly."*

---

<a id="q24"></a>
## Q24. What is Azure Bastion, and when would you use it?

### 🔹 Definition
**Azure Bastion** is a **fully managed PaaS jump host** deployed inside your VNet that provides **secure SSH/RDP to your VMs over TLS directly in the browser (or via CLI)** — without the VMs having public IPs and without exposing 22/3389 to the internet.

### 🔹 How it works
1. You deploy Bastion into a dedicated **`AzureBastionSubnet`** in your VNet.
2. An admin connects through the **Azure Portal (browser)** or native client/CLI.
3. Bastion connects over the **private network** to the VM's **private IP** using SSH/RDP.
4. The session rides over **TLS (443)** — no public IP or open management ports on the VM.
5. Access is gated by **RBAC**; sessions can be logged/audited.

### 🔹 When to use it
- You need **admin access to private VMs** but can't/won't expose SSH/RDP publicly.
- You want **no public IPs** on VMs (smaller attack surface, compliance).
- You want **centralized, RBAC-controlled, auditable** access instead of per-VM bastion hosts you maintain.

> 💡 **Bastion = managed, browser-based SSH/RDP to private VMs over TLS, no public IP, no open 22/3389, RBAC-gated.** Use it instead of a self-managed jump box or public management ports.

> 💡 **AWS→Azure bridge:** Bastion ≈ a managed version of an AWS bastion host, closest in spirit to **SSM Session Manager** (no open ports, IAM/RBAC-controlled, logged).

### 🔹 Production example
A regulated environment forbids public IPs on VMs. **Azure Bastion** in the hub VNet lets admins RDP/SSH to any spoke VM through the Portal over TLS, RBAC-restricted to the ops team, with session logging for audit — replacing a fleet of self-managed, internet-exposed jump boxes.

### 🔹 One-line interview answer
> *"Azure Bastion is a managed PaaS jump host inside your VNet that gives secure SSH and RDP to your VMs' private IPs over TLS, right in the browser or via CLI, with no public IP on the VMs and no open 22 or 3389. I deploy it into a dedicated AzureBastionSubnet, access is RBAC-gated and auditable, and it rides over 443. I use it whenever I need admin access to private VMs without exposing management ports or maintaining my own jump boxes — it's the managed, SSM-Session-Manager-style way to do it on Azure."*

---

<a id="q25"></a>
## Q25. How do Azure VM extensions and cloud-init work?

### 🔹 Definition
Two mechanisms to **configure/bootstrap a VM automatically** rather than manually:
- **VM extensions** — small **agents Azure installs and runs on the VM** post-deployment to do configuration/management tasks (install software, run scripts, onboard to monitoring, etc.). Managed via ARM/Terraform.
- **cloud-init** — the industry-standard **first-boot bootstrap** for **Linux** VMs: you pass a cloud-init config (YAML) that runs on first boot to install packages, write files, run commands.

> 💡 **Extensions = Azure-managed agents that run config tasks on the VM (any time, Windows/Linux). cloud-init = Linux first-boot bootstrap passed at creation.** Both automate setup instead of manual SSH.

### 🔹 Common VM extensions
| Extension | Does |
|---|---|
| **Custom Script Extension** | Downloads & runs a script (install app, configure) |
| **Azure Monitor Agent** | Collects logs/metrics (Q30) |
| **DSC / Desired State** | Enforce config state |
| **Dependency/Defender agents** | Security & mapping |
| **Key Vault extension** | Pull certs/secrets to the VM |

### 🔹 How each is used
- **cloud-init** (Linux): pass `--custom-data cloud-init.yaml` at `az vm create` / in Terraform `custom_data` — runs **once on first boot**.
- **Extensions**: declared in ARM/Terraform (`azurerm_virtual_machine_extension`) — run after provisioning, can be updated later.

> 💡 **AWS→Azure bridge:** cloud-init works the same on EC2 (`user_data`). Custom Script Extension ≈ running a bootstrap script. Azure Monitor Agent extension ≈ installing the CloudWatch agent.

### 🔹 Production example
A VMSS uses **cloud-init** to install the app runtime and write config on first boot (stateless, fast), plus the **Azure Monitor Agent extension** for metrics/logs and the **Custom Script Extension** to register with a config system. All declared in Terraform so every instance self-configures identically.

### 🔹 One-line interview answer
> *"Both automate VM setup instead of manual SSH. cloud-init is the Linux first-boot bootstrap — I pass a YAML config as custom data at creation and it installs packages, writes files, and runs commands once on first boot, exactly like EC2 user_data. VM extensions are Azure-managed agents that run configuration or management tasks on the VM after provisioning and can be updated later — like the Custom Script Extension to run a script, the Azure Monitor Agent for metrics and logs, or the Key Vault extension for certs. I declare both in Terraform so every VM self-configures identically."*

---

<a id="q26"></a>
## Q26. How would you create a reusable VM image using Azure Compute Gallery?

### 🔹 Definition
**Azure Compute Gallery** (formerly Shared Image Gallery) is a service for **building, versioning, replicating, and sharing custom VM images** at scale — so you deploy VMs/VMSS from a standardized "golden image" across regions and subscriptions.

### 🔹 How it works
1. **Build a configured VM** (install software, harden, patch) — or build the image automatically with **Azure VM Image Builder**.
2. **Capture it as an image** → publish to a **Compute Gallery** as an **image definition** + **image version** (versioned, e.g. `1.0.0`).
3. **Replicate** the version to the **regions** you deploy in (for fast, local provisioning + HA).
4. **Share** via RBAC across subscriptions/tenants.
5. **Deploy** VMs/VMSS from the gallery image version (Terraform/CLI reference the image ID).
6. **New versions** = rebuild (patched) → publish a new version → roll forward.

### 🔹 Why use it
- **Consistency** — every VM starts from the same hardened, patched golden image.
- **Versioning + rollback** — pin or roll back image versions.
- **Multi-region replication** — fast provisioning everywhere.
- **Scale** — VMSS instances all come from one image.

> 💡 **Compute Gallery = versioned, multi-region, shareable golden VM images.** Build → publish a version → replicate → deploy; rebuild regularly for patching.

> 💡 **AWS→Azure bridge:** A Compute Gallery **image version** ≈ an **AMI**, and the gallery ≈ AMI sharing + regional copies. **Azure VM Image Builder** ≈ **EC2 Image Builder** (Q241 in the AWS bank).

### 🔹 Production example
A platform team builds a hardened, CIS-benchmarked base image with **VM Image Builder** monthly, publishes it to a **Compute Gallery**, replicates to West/North Europe, and shares it org-wide via RBAC. All VMSS and VMs deploy from that versioned image (referenced in Terraform) — consistent, patched, and rollback-able.

### 🔹 Flowchart
```mermaid
flowchart TD
    A[Build + harden VM / VM Image Builder] --> B[Capture as image version e.g. 1.0.0]
    B --> GAL[Publish to Azure Compute Gallery]
    GAL --> REP[Replicate to regions]
    GAL --> SHARE[Share via RBAC across subscriptions]
    REP --> DEP[Deploy VMs/VMSS from image version - Terraform]
    PATCH[Monthly rebuild patched] -.-> B
```

### 🔹 One-line interview answer
> *"Azure Compute Gallery lets me build, version, replicate, and share golden VM images at scale. I build and harden a VM — or automate it with Azure VM Image Builder — capture it as a versioned image definition and version in the gallery, replicate that version to the regions I deploy in, and share it across subscriptions via RBAC. Then VMs and scale sets deploy from the image version, referenced in Terraform, so everything starts from the same patched, consistent image, and I rebuild monthly to roll patches forward with version rollback available. The image version is essentially Azure's AMI."*

---

<a id="q27"></a>
## Q27. What is the difference between stopping a VM and deallocating it?

### 🔹 Definition
A crucial **billing** distinction:
- **Stopped (but allocated)** — the OS is shut down but the VM **still holds its allocated compute resources** on the host. **You are still billed for compute.**
- **Deallocated** — the VM is stopped **and released** from the host; its compute resources are freed. **You are NOT billed for compute** (you still pay for disks + static public IP).

> 💡 **Stopped ≠ free. Only "Deallocated" stops compute charges.** "Stop" from inside the OS leaves it allocated and billing; "Stop" from the Portal/CLI deallocates it.

### 🔹 The nuance
| State | Compute billed? | Disks billed? | Notes |
|---|---|---|---|
| **Running** | ✅ | ✅ | Normal |
| **Stopped (allocated)** | ✅ **Yes** | ✅ | e.g. `shutdown` inside the OS |
| **Deallocated** | ❌ **No** | ✅ | `az vm deallocate` / Portal "Stop" |

- **Deallocating can change** the VM's **dynamic public IP** and **temporary disk data is lost** (Q19).
- Portal/CLI "Stop" **deallocates**; a guest-OS shutdown only **stops** (still billed) — a classic cost surprise.

> 💡 **AWS→Azure bridge:** Azure "deallocated" ≈ AWS "stopped" (no compute charge, disks persist). Azure "stopped (allocated)" has no clean AWS equivalent — it's the OS-off-but-still-billing trap.

### 🔹 Production example
A team "stopped" dev VMs from inside the OS to save cost — but the bill didn't drop because they were still **allocated**. Switching to **`az vm deallocate`** (or the Portal Stop) actually released the compute and cut the cost. An automation runbook now **deallocates** dev VMs after hours (Q325 equivalent).

### 🔹 One-line interview answer
> *"Stopping a VM from inside the guest OS leaves it allocated on the host, so you're still billed for compute — that's the trap. Deallocating, via the Portal Stop button or az vm deallocate, releases the compute back to Azure so you stop paying for compute, though you still pay for the disks and any static public IP. Deallocating can also change a dynamic public IP and wipes the temporary disk. So to actually save money on idle VMs I deallocate them, not just shut down the OS — Azure deallocated is the equivalent of AWS stopped."*

---

<a id="q28"></a>
## Q28. How would you troubleshoot a VM that is running but cannot be accessed?

### 🔹 Definition
The VM shows **Running** but you can't SSH/RDP or reach its app. Since it's running, the issue is **networking, the guest OS/service, or auth** — not the VM's power state.

### 🔹 The checklist (layer by layer)
1. **Network path — NSG/firewall:** does the **NSG** (on NIC *and* subnet) allow the port (22/3389/app) from your source? Use **Network Watcher → IP flow verify** and **effective security rules** (Q167). Most common cause.
2. **Routing:** is a **route table/UDR** sending traffic somewhere wrong (e.g. forced tunnel to an appliance that drops it)? Check **effective routes** (Q146 analog).
3. **Public IP / connectivity:** does it have the expected public IP (or are you coming via Bastion/VPN)? Did a **deallocate change the IP** (Q27)?
4. **Guest OS / service:** is the OS healthy and the service listening? Check **Boot Diagnostics** screenshot + **Serial Console** (Q32); is the app bound to the right port, firewall inside the OS (iptables/Windows Firewall)?
5. **DNS:** resolving the name to the right IP? (Q165 analog.)
6. **Identity/auth:** wrong key/credentials, expired password, account locked.
7. **Tools:** **Network Watcher Connection Troubleshoot / Connection Monitor** tests the path end-to-end.

> 💡 "Running but unreachable" is almost always **NSG rules** or a **routing/UDR** problem (network), or the **service not listening / OS firewall** (guest). Network Watcher's IP-flow-verify + effective rules pinpoints the network side fast; Serial Console/Boot Diagnostics the OS side.

### 🔹 Flowchart
```mermaid
flowchart TD
    A[VM running but unreachable] --> B[NSG: IP flow verify + effective security rules]
    B -->|blocked| F1[Fix NSG rule]
    B -->|allowed| C[Route table / UDR correct?]
    C -->|wrong| F2[Fix UDR]
    C -->|ok| D[Guest OS: Boot Diagnostics + Serial Console]
    D --> E[Service listening? OS firewall? DNS? creds?]
```

### 🔹 One-line interview answer
> *"Since it's running, it's networking, the guest OS, or auth. I check the NSG first — on both the NIC and subnet — with Network Watcher's IP flow verify and effective security rules, since a blocking rule is the usual cause. Then routing, in case a UDR sends traffic to an appliance that drops it, and whether the public IP is what I expect, since a deallocate can change it. On the guest side I use Boot Diagnostics and Serial Console to confirm the OS is healthy, the service is listening, and the OS firewall isn't blocking, plus DNS and credentials. Network Watcher Connection Troubleshoot tests the whole path end to end."*

---

<a id="q29"></a>
## Q29. An Azure VM reports 100% CPU utilization. How would you investigate?

### 🔹 Definition
The VM's CPU is pegged, degrading the app. You need to find **which process/cause** and relieve it.

### 🔹 The investigation
1. **Confirm & scope** — Azure Monitor **Percentage CPU** metric: how long, how high, which times? Correlate with a deploy/traffic spike.
2. **Find the process inside the OS:**
   - Linux: `top`/`htop` (sort by CPU), `ps aux --sort=-%cpu | head`.
   - Windows: Task Manager / `Get-Process | Sort CPU`.
   - If you can't log in, use **Serial Console** / **Run Command** to execute diagnostics.
3. **Classify the cause:**
   | Cause | Sign |
   |---|---|
   | Legitimate load | Traffic up; app process busy → scale up/out |
   | Runaway process / bug | One process pegged; infinite loop/leak |
   | Undersized VM | Consistently high under normal load |
   | External (crypto-mining malware) | Unknown process; check Defender |
4. **Relieve:** scale up (bigger SKU) or out (VMSS), fix the app, or kill the runaway process.
5. **Prevent:** autoscale rules, alerts on CPU > 80% (Q416), right-size.

> 💡 Metric confirms *how bad*; `top`/Task Manager (via Serial Console/Run Command if locked out) finds *which process*; then classify legitimate-load vs runaway-vs-undersized and relieve accordingly.

### 🔹 Production example
A VM hit 100% CPU for an hour. Azure Monitor showed the spike started after a deploy; **Run Command** ran `top`, revealing a stuck app worker in an infinite loop after a bad config. Rolling back the config fixed it; an **alert on CPU > 80% for 10 min** was added so it's caught earlier. Where it was genuine load, the fix was moving the tier to a VMSS with autoscale.

### 🔹 One-line interview answer
> *"I confirm scope with the Azure Monitor Percentage CPU metric — how long, how high, and whether it correlates with a deploy or traffic spike — then find the process inside the OS with top or Task Manager, using Serial Console or Run Command if I'm locked out. Then I classify it: genuine load means scale up or out, a single pegged process means a runaway bug to fix or kill, consistently high under normal load means the VM is undersized, and an unknown process means I check Defender for malware. I relieve it accordingly and add a CPU alert and autoscale to catch it earlier next time."*

---

<a id="q30"></a>
## Q30. How do you collect memory and disk utilization metrics from an Azure VM?

### 🔹 Definition
By default Azure's **host metrics** give you CPU, disk IOPS/throughput, and network — but **NOT guest memory or guest disk-space usage**, because those live **inside the OS**. To get memory and disk-free %, you install the **Azure Monitor Agent (AMA)** with a **Data Collection Rule (DCR)**.

### 🔹 How it works
1. **Install the Azure Monitor Agent** (extension) on the VM.
2. **Create a Data Collection Rule (DCR)** specifying which **performance counters** to collect — e.g. `Memory\Available MBytes`, `LogicalDisk\% Free Space` (Windows) or `Memory`/`Filesystem` counters (Linux).
3. **Associate** the DCR with the VM(s).
4. Metrics flow to a **Log Analytics workspace** (and/or Azure Monitor Metrics).
5. **Query/alert** on them (KQL in Log Analytics, or metric alerts) and build dashboards.

> 💡 **The gotcha (same as AWS):** CPU/disk-I/O/network are host metrics available out of the box; **memory and disk-space-free are guest metrics needing the Azure Monitor Agent + a Data Collection Rule** — just like needing the CloudWatch Agent for memory on EC2.

### 🔹 Production example
To alert on memory on a fleet of VMs: deploy the **Azure Monitor Agent** via policy, a **DCR** collecting `Available Memory` and `% Free Space`, associated with all VMs → metrics land in Log Analytics → a metric alert fires when free memory < 10% or disk free < 15%. All provisioned via Terraform so new VMs auto-onboard.

### 🔹 One-line interview answer
> *"Host metrics give me CPU, disk I/O, and network out of the box, but memory and disk-free-space live inside the guest OS, so I need the Azure Monitor Agent. I install the agent as an extension, create a Data Collection Rule specifying the performance counters — available memory and percent free space — associate it with the VMs, and the metrics flow to a Log Analytics workspace where I query with KQL, alert, and dashboard them. It's the same pattern as needing the CloudWatch agent for memory on EC2, and I'd roll the agent and DCR out via policy or Terraform so VMs auto-onboard."*

---

<a id="q31"></a>
## Q31. How do you configure Azure VM backup and recovery?

### 🔹 Definition
**Azure Backup** (via a **Recovery Services vault**) provides managed, application-consistent **backup and restore** of VMs — scheduled snapshots of the VM's disks retained per policy, with point-in-time restore.

### 🔹 How to configure
1. **Create a Recovery Services vault** (regional).
2. **Define a backup policy** — frequency (daily), **retention** (daily/weekly/monthly/yearly), and backup window.
3. **Enable backup** on the VM(s) (Portal/CLI/Policy at scale).
4. Azure installs the backup extension; backups are **application-consistent** (uses VSS on Windows / pre-post scripts on Linux) and stored in the vault.
5. **Restore options:** restore the whole VM, restore disks, or **file-level recovery** (mount the recovery point and copy individual files).
6. **Governance/scale** — assign backup via **Azure Policy** so all VMs are protected; monitor backup jobs/alerts.

### 🔹 Key points
- **Application-consistent** backups ensure the app/DB is in a restorable state (not just crash-consistent).
- **Cross-region restore** (if the vault is GRS) for DR.
- **Soft delete** on backups protects against accidental/malicious deletion.
- Pair with **disk snapshots** for quick ad-hoc points.

> 💡 **Recovery Services vault + backup policy (frequency + retention) + enable on VMs; restore whole VM, disks, or individual files; enforce at scale with Policy and use GRS for cross-region DR.**

> 💡 **AWS→Azure bridge:** Azure Backup / Recovery Services vault ≈ **AWS Backup**; a recovery point ≈ an EBS snapshot set, but application-consistent and policy-managed.

### 🔹 Production example
All prod VMs are backed up via a **Recovery Services vault**: daily app-consistent backups, 30 daily + 12 monthly + 7 yearly retention, GRS for cross-region restore, soft delete on. Backup is enforced by an **Azure Policy** so any new VM is auto-protected. A corrupted config was recovered via **file-level restore** without restoring the whole VM.

### 🔹 One-line interview answer
> *"I use Azure Backup with a Recovery Services vault. I create the vault, define a backup policy with frequency and retention — daily with tiered daily, monthly, and yearly retention — and enable it on the VMs, which Azure does with application-consistent backups using VSS or pre-post scripts. Restore options are the whole VM, individual disks, or file-level recovery. I enforce backup across the fleet with Azure Policy so new VMs are auto-protected, use a GRS vault for cross-region DR, and enable soft delete to guard the backups themselves. It's Azure's equivalent of AWS Backup."*

---

<a id="q32"></a>
## Q32. How do you troubleshoot VM boot failures using Boot Diagnostics and Serial Console?

### 🔹 Definition
When a VM won't boot or is unreachable, two tools let you see **inside the boot process** without network access:
- **Boot Diagnostics** — captures a **screenshot of the VM console** and **serial/boot logs** to a storage account, so you can *see* where boot hangs/fails.
- **Serial Console** — an **interactive text console** connected to the VM's serial port — you can log in and run commands **even with no network**, to fix the OS.

### 🔹 How you use them
1. **Boot Diagnostics (look first):** view the **screenshot** — is it at a GRUB error, kernel panic, "waiting for device," Windows recovery, fsck prompt? Read the **boot log** for the failing step.
2. **Serial Console (fix):** connect interactively (needs Boot Diagnostics enabled) → log in → repair:
   - Linux: fix `/etc/fstab` (bad mount hanging boot), GRUB, kernel, run `fsck`, check disk-full.
   - Windows: access recovery, disable a bad driver/service.
3. **Common boot failures:** corrupted/misconfigured **fstab**, failed disk mount, disk full (no space to boot), bad kernel/driver update, GRUB corruption, pending Windows update loop.

> 💡 **Boot Diagnostics = see the console screenshot + boot log (diagnose). Serial Console = interactive OS access with no network (fix).** Enable Boot Diagnostics first; it's the prerequisite for Serial Console.

### 🔹 Production example
A Linux VM stopped booting after an edit to `/etc/fstab`. **Boot Diagnostics** screenshot showed it stuck "waiting for a device" (a bad mount entry). Via **Serial Console**, the engineer logged in (emergency mode), commented out the bad fstab line, and rebooted — fixed, no need to rebuild. For a full-disk boot failure, Serial Console cleared space to let it boot.

### 🔹 Flowchart
```mermaid
flowchart TD
    A[VM won't boot / unreachable] --> B[Boot Diagnostics: screenshot + boot log]
    B --> C{What's it stuck on?}
    C -->|fstab/mount/fsck| D[Serial Console: fix fstab / run fsck]
    C -->|GRUB/kernel| E[Serial Console: repair GRUB / boot old kernel]
    C -->|disk full| F[Serial Console: free space]
    C -->|Windows update/driver| G[Serial Console: recovery / disable driver]
```

### 🔹 One-line interview answer
> *"Boot Diagnostics captures a screenshot of the VM console plus the boot log to a storage account, so I can see exactly where boot hangs — a GRUB error, kernel panic, an fstab mount waiting for a device, or a Windows recovery loop. Serial Console then gives me an interactive text console to the VM over its serial port with no network needed, so I can log in and actually fix it — comment out a bad fstab line, run fsck, repair GRUB, or free a full disk. I enable Boot Diagnostics first since it's the prerequisite, diagnose from the screenshot, then fix via Serial Console — usually avoiding a rebuild."*

---

<a id="q33"></a>
## Q33. How would you migrate a production VM to a different size with minimal disruption?

### 🔹 Definition
Resizing a VM (to a bigger/smaller or different family SKU) requires a **restart** and causes brief downtime — the goal is to do it **safely with minimal disruption**, ideally behind redundancy.

### 🔹 The approaches
**1. In-place resize (simplest, brief downtime):**
1. **Verify the target size is available** in the VM's region/zone (and same family supports it without redeploy; a different family may require deallocate).
2. **Schedule a maintenance window**; notify stakeholders.
3. **Snapshot/backup** the disks first (rollback safety).
4. **Resize** (Portal/CLI `az vm resize`) — the VM **restarts** (seconds-to-minutes downtime). Some size changes need **deallocate → resize → start**.
5. **Validate** the app post-resize.

**2. Zero-downtime via redundancy (preferred for critical apps):**
- If the VM is behind a **load balancer with multiple instances / VMSS**, resize **one instance at a time** (drain → resize → re-add) so the service stays up — true rolling resize.
- Or **blue-green**: stand up a new VM at the new size, test, switch traffic, retire the old.

> 💡 In-place resize needs a restart (brief downtime) — mitigate with a **maintenance window + disk snapshot for rollback**. For **minimal/zero** disruption, resize **behind a load balancer/VMSS one instance at a time**, or do blue-green.

### 🔹 How to answer in the interview
> Show you know resize = restart, so you **protect production**: snapshot for rollback, maintenance window, and — the senior move — **use redundancy (LB/VMSS, one instance at a time, or blue-green)** so users see no downtime. Mentioning "verify the target SKU is available in the region/zone" shows real-world experience.

### 🔹 Production example
A single prod VM needed a bigger SKU: snapshot disks → maintenance window → `az vm deallocate`/resize/start → validate (≈3 min downtime). For the customer-facing tier (a VMSS behind a load balancer), instances were resized **one at a time** — drain from the LB, resize, re-add — so the service stayed fully up.

### 🔹 One-line interview answer
> *"Resizing requires a restart, so for a single VM I verify the target SKU is available in the region and zone, schedule a maintenance window, snapshot the disks for rollback, then resize — which restarts it for a brief downtime, sometimes needing a deallocate first — and validate the app. For a critical service I avoid downtime by using redundancy: if it's behind a load balancer or in a scale set, I resize one instance at a time, draining it from the LB, resizing, and re-adding, or I do blue-green with a new VM at the new size and switch traffic. The key is protecting production with a snapshot and doing it behind redundancy."*

---

<a id="q34"></a>
## Q34. How do Azure Spot VMs work, and what are their limitations?

### 🔹 Definition
**Azure Spot VMs** let you use Azure's **spare capacity at a steep discount (up to ~90%)**, but Azure can **evict (reclaim) them with 30 seconds' notice** when it needs the capacity back or the price exceeds your max. **Interruptible** compute.

### 🔹 How it works
- You deploy a VM/VMSS with **Spot priority**, an **eviction policy** (Deallocate or Delete), and optionally a **max price** you'll pay.
- Azure runs it on spare capacity at the discount.
- When capacity is needed or price exceeds your cap → **eviction** with a **30-second warning** (via Scheduled Events metadata).
- You design the workload to **tolerate eviction** (checkpoint, requeue, retry).

### 🔹 Limitations
| Limitation | Detail |
|---|---|
| **Eviction anytime** | 30s notice; not for stateful/always-on critical workloads |
| **No SLA** | Capacity not guaranteed |
| **Variable availability** | May not get capacity in a region/size when tight |
| **Not all sizes** | Some SKUs/B-series not eligible |
| **Not for** | Databases, stateful servers, anything that can't be interrupted |

> 💡 **Spot = up to ~90% off spare capacity, but evictable in 30 seconds — for fault-tolerant, stateless, interruptible work only** (batch, CI runners, stateless workers). No SLA.

> 💡 **AWS→Azure bridge:** Azure Spot VMs ≈ **AWS Spot Instances** (same model; AWS gives 2-min notice, Azure 30s).

### 🔹 Production example
A nightly risk-batch and a pool of stateless CI build agents run on **Spot VMSS** (eviction policy Deallocate) — ~80% cheaper; if evicted, the batch checkpoints and resumes, and CI jobs just retry. Critical always-on tiers stay on regular (or Reserved) VMs. A mix of Spot + a small On-Demand baseline gives resilience.

### 🔹 One-line interview answer
> *"Spot VMs use Azure's spare capacity at up to about 90% off, but Azure can evict them with 30 seconds' notice when it needs the capacity back or the price exceeds my max, so there's no SLA. I set an eviction policy and optional max price, and design the workload to tolerate eviction — checkpoint and requeue. The limitations are that eviction can happen anytime, capacity isn't guaranteed, and some sizes aren't eligible, so it's only for fault-tolerant, stateless, interruptible work like batch jobs and CI runners — never databases or stateful servers. It's the same model as AWS Spot, just with a 30-second warning instead of two minutes."*

---

<a id="q35"></a>
## Q35. How would you automate deployment of 50 VMs using Terraform and Python?

### 🔹 Definition
Provision 50 VMs **repeatably and at scale** — Terraform declares the infrastructure (using `count`/`for_each` or a VMSS), and Python handles orchestration, input generation, or post-deploy tasks.

### 🔹 The approach

**Terraform (the provisioning):**
- Prefer a **VM Scale Set** if the 50 VMs are identical (one resource, built-in scaling) — simplest.
- If they must be distinct VMs, use **`for_each` over a map** (not `count`) so each is keyed/stable (Q213):
```hcl
variable "vms" { type = map(object({ size = string, zone = string })) }

resource "azurerm_linux_virtual_machine" "vm" {
  for_each            = var.vms
  name                = each.key
  size                = each.value.size
  zone                = each.value.zone
  resource_group_name = azurerm_resource_group.rg.name
  # ... NIC, image, managed identity, cloud-init ...
}
```
- Drive the 50 from a **variable file / generated map**; use **cloud-init** for consistent bootstrap; a **Compute Gallery image** for the golden image.

**Python (the orchestration / glue):**
- **Generate** the `tfvars`/map for 50 VMs (names, sizes, zones) from a CSV/config — avoids hand-writing 50 entries.
- **Orchestrate** Terraform (`subprocess` to run `init/plan/apply`) in a pipeline, or use the **Azure SDK** (`azure-mgmt-compute`) for post-deploy actions: verify power state, tag, run health checks, start/stop on schedule.
- **Validate & report** — list the created VMs, check they're running, export a report.

> 💡 **Use a VMSS if identical; otherwise Terraform `for_each` over a generated map, with cloud-init + a gallery image. Python generates the inputs and orchestrates Terraform/validates via the Azure SDK.** Keep state remote (Azure Storage backend) and run it through CI.

### 🔹 Production example
50 app VMs across 3 zones: Python reads a CSV of VM specs → generates `vms.auto.tfvars.json` (a map) → runs `terraform apply` (remote state in Azure Storage, via the CI pipeline). Terraform creates them via `for_each` from a Compute Gallery image with cloud-init. Python then uses `azure-mgmt-compute` to confirm all 50 are **running**, applies tags, and emails a report.

### 🔹 Flowchart
```mermaid
flowchart TD
    CSV[CSV/config of 50 VM specs] --> PY1[Python: generate tfvars map]
    PY1 --> TF[Terraform for_each: 50 VMs + cloud-init + gallery image]
    TF --> STATE[(Remote state: Azure Storage)]
    TF --> AZ[50 VMs provisioned]
    AZ --> PY2[Python + Azure SDK: verify running, tag, report]
```

### 🔹 One-line interview answer
> *"If the 50 VMs are identical I'd use a VM Scale Set — one resource with built-in scaling. If they're distinct, Terraform with for_each over a map so each VM is keyed and stable, driven by a variable file, using cloud-init for bootstrap and a Compute Gallery golden image, with remote state in an Azure Storage backend and run through CI. Python does the glue: it generates the tfvars map for 50 VMs from a CSV so I'm not hand-writing them, orchestrates terraform init-plan-apply, and then uses the Azure SDK, azure-mgmt-compute, to verify all 50 are running, tag them, and produce a report. Terraform declares the infrastructure; Python generates inputs and handles orchestration and validation."*

---
