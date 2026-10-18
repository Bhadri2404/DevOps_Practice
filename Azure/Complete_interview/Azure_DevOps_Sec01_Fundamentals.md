# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 1: Azure Cloud Fundamentals and Architecture

> **Role:** Azure Cloud / DevOps Engineer (5+ yrs) | **Round:** Technical + Client
> **Format per question:** Definition → Explanation → Production example → Flowchart (where useful) → One-line interview answer. Scenario/managerial questions add a **"How to answer in the interview"** box.
> 💡 **AWS→Azure bridge notes** appear where an Azure concept maps to something you already know from AWS/EKS/Terraform.

---

## 📑 Table of Contents — Section 1

- [Q1. What is Microsoft Azure, and what are its main cloud service models: IaaS, PaaS and SaaS?](#q1)
- [Q2. What is the difference between an Azure tenant, management group, subscription and resource group?](#q2)
- [Q3. How does the Azure resource hierarchy work?](#q3)
- [Q4. What is Azure Resource Manager (ARM), and how does it provision resources?](#q4)
- [Q5. What is the difference between Azure regions, availability zones and region pairs?](#q5)
- [Q6. How would you design a highly available Azure application across availability zones?](#q6)
- [Q7. What is the difference between an Azure resource provider and a resource type?](#q7)
- [Q8. How do you organize Azure subscriptions for development, QA and production?](#q8)
- [Q9. What are Azure tags, and how are they used for governance and cost allocation?](#q9)
- [Q10. What are Azure quotas, limits and regional service restrictions?](#q10)
- [Q11. How do you troubleshoot an Azure resource deployment blocked by a subscription quota?](#q11)
- [Q12. What is an Azure landing zone, and why is it important in enterprise environments?](#q12)
- [Q13. How does Azure Policy differ from Azure RBAC?](#q13)
- [Q14. What are the main differences between AWS and Azure for IAM, networking, compute and storage?](#q14)
- [Q15. How would you identify the Azure services used by an unfamiliar application?](#q15)

---

<a id="q1"></a>
## Q1. What is Microsoft Azure, and what are its main cloud service models: IaaS, PaaS and SaaS?

### 🔹 Definition
**Microsoft Azure** is Microsoft's public cloud platform — a global network of data centers offering on-demand compute, storage, networking, databases, AI, and hundreds of managed services, billed pay-as-you-go. The **three service models** describe *how much Azure manages vs you*:

- **IaaS (Infrastructure as a Service)** — you rent raw infrastructure (VMs, disks, networks); **you** manage the OS, runtime, and app. Most control, most responsibility.
- **PaaS (Platform as a Service)** — you deploy your app/code; **Azure** manages the OS, runtime, patching, scaling. You focus on the app.
- **SaaS (Software as a Service)** — you just **use** finished software over the internet; the provider manages everything.

> 💡 **Pizza analogy:** IaaS = you get the kitchen (bring your own ingredients), PaaS = you get the oven + base (you add toppings), SaaS = pizza delivered. More up the stack = less you manage.

### 🔹 Explanation (the shared-responsibility split)
The key idea is the **shared responsibility model** — as you move IaaS → PaaS → SaaS, responsibility shifts from you to Microsoft:

| Layer | IaaS | PaaS | SaaS |
|---|---|---|---|
| Data & access | **You** | **You** | **You** |
| Application | **You** | **You** | Provider |
| Runtime / OS | **You** | Provider | Provider |
| Virtualization / hardware / network | Provider | Provider | Provider |

### 🔹 Examples (Azure services per model)
| Model | Azure examples | Use when |
|---|---|---|
| **IaaS** | **Virtual Machines**, Managed Disks, Virtual Networks | You need full OS control, lift-and-shift, legacy apps |
| **PaaS** | **App Service**, **Azure Functions**, Azure SQL Database, **Event Hubs** | You want to ship code without managing servers |
| **SaaS** | Microsoft 365, Dynamics 365 | You just consume the software |

> 💡 **AWS→Azure bridge:** IaaS VMs ≈ EC2; App Service ≈ Elastic Beanstalk/App Runner; Azure Functions ≈ Lambda; Azure SQL ≈ RDS. The service-model concept is identical across clouds.

### 🔹 Production example
A bank modernizing an app: the legacy core on **VMs (IaaS)** for OS control, new microservices on **App Service / Functions (PaaS)** so the team ships code without patching servers, and the team collaborates in **Microsoft 365 (SaaS)**. Choosing the right model per workload balances control vs operational burden.

### 🔹 Flowchart — choosing a model
```mermaid
flowchart TD
    A[New workload] --> B{Need full OS control / legacy app?}
    B -->|Yes| C[IaaS - VMs]
    B -->|No| D{Want to just deploy code, no server mgmt?}
    D -->|Yes| E[PaaS - App Service / Functions]
    D -->|No, just use software| F[SaaS - M365, etc.]
```

### 🔹 One-line interview answer
> *"Azure is Microsoft's public cloud offering on-demand compute, storage, networking, and managed services. The three models differ by how much the provider manages: IaaS gives raw infrastructure like VMs where I manage the OS and app — similar to EC2; PaaS like App Service or Functions manages the OS and runtime so I just deploy code — like Lambda or Beanstalk; and SaaS is finished software I just consume, like Microsoft 365. It's the shared-responsibility model — the further up the stack, the less I manage."*

---

<a id="q2"></a>
## Q2. What is the difference between an Azure tenant, management group, subscription and resource group?

### 🔹 Definition
These are the **four levels of Azure's organizational hierarchy**, from top to bottom:

- **Tenant** — your organization's identity boundary, backed by **Microsoft Entra ID** (formerly Azure AD). One tenant = one organization's directory of users, groups, and apps.
- **Management group** — a container to **group subscriptions** for applying governance (policies, RBAC) at scale across many subscriptions.
- **Subscription** — a **billing + access boundary**; resources are created inside it, and it's the unit of cost, quotas, and limits.
- **Resource group** — a **logical container for related resources** (a VM + its disk + NIC + NSG) that share a lifecycle.

> 💡 **Think nested boxes:** Tenant (the whole org identity) → Management groups (policy grouping) → Subscriptions (billing/access) → Resource groups (related resources) → Resources (the actual VM, storage, etc.).

### 🔹 Explanation (what each is really for)
| Level | Primary purpose | Scope of control |
|---|---|---|
| **Tenant** | Identity (who can log in) | The entire organization |
| **Management group** | Apply Policy/RBAC to **many subscriptions** at once | A tree of subscriptions |
| **Subscription** | **Billing**, quotas, limits, access boundary | All resources within it |
| **Resource group** | Group resources by **lifecycle/app**; delete together | Resources inside it |

Key points interviewers probe:
- A **tenant can contain many subscriptions**; a subscription belongs to **one** tenant.
- **Policy/RBAC assigned at a management group or subscription is inherited** downward (to resource groups and resources).
- A **resource lives in exactly one resource group**; deleting the RG deletes everything in it.

### 🔹 Example (enterprise layout)
```
Tenant: contoso.onmicrosoft.com (Entra ID)
 └── Management Group: "Production"
      ├── Subscription: prod-payments   → RG: rg-payments-app, RG: rg-payments-data
      └── Subscription: prod-reporting   → RG: rg-reporting
 └── Management Group: "NonProd"
      ├── Subscription: dev              → RG: rg-dev-app
      └── Subscription: qa               → RG: rg-qa-app
```
A Policy set on "Production" (e.g. "only EU regions", "encryption required") **automatically applies** to every subscription and resource group under it.

> 💡 **AWS→Azure bridge:** Azure **Tenant** ≈ AWS Organization's identity (but tied to Entra ID); **Management group** ≈ AWS OU; **Subscription** ≈ AWS account (billing/isolation boundary); **Resource group** has **no direct AWS equivalent** — it's a lifecycle grouping (closest is a CloudFormation stack's grouping or tags). This RG concept is the one genuinely new idea coming from AWS.

### 🔹 Flowchart — the hierarchy & inheritance
```mermaid
flowchart TD
    T[Tenant - Entra ID identity] --> MG[Management Group]
    MG --> S1[Subscription: Prod]
    MG --> S2[Subscription: Dev]
    S1 --> RG1[Resource Group: payments-app]
    S1 --> RG2[Resource Group: payments-data]
    RG1 --> R1[VM + disk + NIC + NSG]
    MG -. Policy & RBAC inherited downward .-> R1
```

### 🔹 One-line interview answer
> *"They're the four levels of Azure's hierarchy. A tenant is the organization's identity boundary backed by Entra ID. Management groups group subscriptions so I can apply Policy and RBAC across many at once, inherited downward. A subscription is the billing, quota, and access boundary where resources live — roughly like an AWS account. And a resource group is a logical container for related resources sharing a lifecycle, so deleting the group deletes them together. Coming from AWS, the resource group is the new concept — management group maps to an OU and subscription to an account."*

---

<a id="q3"></a>
## Q3. How does the Azure resource hierarchy work?

### 🔹 Definition
The Azure resource hierarchy is the **top-to-bottom chain of scopes** at which you can assign **governance (Azure Policy) and access (RBAC)**, with **inheritance** flowing downward:

**Management Group → Subscription → Resource Group → Resource.**

Each level is a **scope**; anything assigned at a higher scope is **inherited** by everything beneath it.

### 🔹 Explanation (why inheritance matters)
- Assign a Policy/role **once at a high scope** and it applies to everything below — you don't repeat it per resource.
- **More specific scopes add to (and can't remove) inherited allows** — RBAC is additive; an explicit **Deny** (Azure deny assignment / Policy deny) can block.
- **Management groups** sit above subscriptions (up to 6 levels deep, under a single **root** management group) — ideal for org-wide guardrails.

| Scope | You assign here… |
|---|---|
| **Management group** | Org-wide guardrails (allowed regions, required tags) across many subscriptions |
| **Subscription** | Per-environment controls (prod vs dev), budgets |
| **Resource group** | App-level access (a team owns one RG) |
| **Resource** | Fine-grained, one-off access to a single resource |

### 🔹 Production example
A platform team assigns "allowed regions = EU only" and "require CostCenter tag" at the **root/Production management group** → every subscription and RG inherits it automatically. An app team gets **Contributor on just their resource group** → they manage their app but can't touch others. One VM gets a **Reader** role for an auditor at the **resource** scope.

### 🔹 Flowchart
```mermaid
flowchart TD
    ROOT[Root Management Group] --> MG[MG: Production]
    MG --> SUB[Subscription]
    SUB --> RG[Resource Group]
    RG --> RES[Resource: VM / Storage]
    ROOT -. Policy + RBAC inherited .-> RES
```

### 🔹 One-line interview answer
> *"It's a four-level chain of scopes — management group, subscription, resource group, resource — where Policy and RBAC assigned at any level are inherited by everything below it. So I set org-wide guardrails like allowed regions at a management group once and every subscription inherits them, give a team Contributor on just their resource group, and grant one-off access at a single resource. RBAC is additive and inherited downward, which is how you govern at scale without repeating assignments."*

---

<a id="q4"></a>
## Q4. What is Azure Resource Manager (ARM), and how does it provision resources?

### 🔹 Definition
**Azure Resource Manager (ARM)** is the **deployment and management layer** of Azure — the single control-plane API that **every** request goes through, whether from the Portal, CLI, PowerShell, SDKs, or Terraform. It authenticates/authorizes the request, then creates/updates/deletes resources.

> 💡 ARM is the "front door" of Azure — **all tools ultimately call the ARM API.**

### 🔹 How it provisions resources
1. A request comes in (Portal/CLI/Terraform) → hits the **ARM endpoint**.
2. ARM **authenticates** (Entra ID token) and **authorizes** (RBAC) the caller.
3. ARM evaluates **Azure Policy** (deny/modify) on the request.
4. ARM routes the request to the correct **resource provider** (e.g. `Microsoft.Compute` for a VM — see Q7).
5. The provider provisions the resource; ARM tracks it as part of a **deployment**.
6. **ARM templates** (JSON) / **Bicep** declare resources **declaratively** and ARM reconciles them idempotently (re-deploying the same template makes no change if nothing differs).

### 🔹 Key features
- **Declarative & idempotent** — describe desired state; ARM figures out the changes.
- **Dependency handling** — ARM orders resource creation by declared dependencies.
- **Consistent control plane** — same auth, RBAC, Policy, tagging regardless of tool.

> 💡 **AWS→Azure bridge:** ARM ≈ the AWS control plane + **CloudFormation** combined. ARM templates/Bicep ≈ CloudFormation templates. Terraform's `azurerm` provider calls the **ARM API** underneath — just like the `aws` provider calls AWS APIs.

### 🔹 Production example
A Terraform `azurerm` deployment of a VM + VNet + storage: Terraform sends each resource to the **ARM API**, which authenticates via Entra, checks RBAC and Policy (e.g. "region must be EU"), routes to `Microsoft.Compute`/`Microsoft.Network`/`Microsoft.Storage` providers, and provisions them in dependency order — the same control plane the Portal uses.

### 🔹 Flowchart
```mermaid
flowchart TD
    TOOL[Portal / CLI / Terraform] --> ARM[Azure Resource Manager API]
    ARM --> AUTH[AuthN - Entra token + AuthZ - RBAC]
    AUTH --> POL[Azure Policy evaluation]
    POL --> RP[Resource Provider: Microsoft.Compute etc.]
    RP --> RES[Resource created/updated]
```

### 🔹 One-line interview answer
> *"ARM is Azure's control-plane layer — the single API that every tool, Portal, CLI, or Terraform, goes through. A request hits ARM, which authenticates via Entra ID, authorizes with RBAC, evaluates Azure Policy, then routes it to the right resource provider like Microsoft.Compute to provision the resource. ARM templates and Bicep let me declare resources declaratively and idempotently, with dependency ordering handled automatically. It's essentially Azure's control plane plus CloudFormation combined, and the Terraform azurerm provider calls ARM underneath."*

---

<a id="q5"></a>
## Q5. What is the difference between Azure regions, availability zones and region pairs?

### 🔹 Definition
Three levels of Azure's **physical geography**, each giving a different kind of resilience:

- **Region** — a geographic area containing one or more data centers (e.g. `East US`, `West Europe`). Where you deploy resources.
- **Availability Zone (AZ)** — a **physically separate data center** within a region (independent power, cooling, network). A region has **3 AZs**. Protects against a **single-datacenter failure**.
- **Region pair** — two regions in the same geography **paired by Azure** (e.g. East US ↔ West US) for **disaster recovery**; some services replicate across the pair, and Azure updates/recovers them sequentially (not both at once).

> 💡 **Zone = survive a data-center failure (within a region). Region pair = survive a whole-region disaster.**

### 🔹 Comparison
| | **Region** | **Availability Zone** | **Region Pair** |
|---|---|---|---|
| What | A geographic area | A separate DC within a region | Two linked regions |
| Protects against | — | One DC/zone failure | Whole-region outage |
| Distance | — | Same metro (low latency) | Hundreds of km apart |
| Use | Where you deploy | Intra-region HA | Cross-region DR |

### 🔹 Key points
- Deploy across **≥2–3 AZs** for high availability within a region (Q6).
- Use the **region pair** for DR (GRS storage replicates to the pair; failover region).
- Not every region has AZs (though most major ones do).

> 💡 **AWS→Azure bridge:** Azure Region ≈ AWS Region; Azure Availability Zone ≈ AWS AZ (same concept); Azure **region pair** ≈ roughly an AWS DR region, but Azure *predefines* the pairing and sequences updates/recovery across it.

### 🔹 Production example
A banking app deploys its App Service + VMSS + Azure SQL across **3 availability zones** in `West Europe` (survives a DC fire/power loss with no downtime), and uses **GRS storage + a standby in the paired region** (`North Europe`) for **DR** if the whole West Europe region goes down.

### 🔹 Flowchart
```mermaid
flowchart TD
    GEO[Geography: Europe] --> R1[Region: West Europe]
    GEO --> R2[Region: North Europe - paired]
    R1 --> AZ1[AZ 1] & AZ2[AZ 2] & AZ3[AZ 3]
    R1 -. region pair replication / DR .-> R2
```

### 🔹 One-line interview answer
> *"A region is a geographic area of data centers where I deploy. An availability zone is a physically separate data center within a region — each region has three — and spreading across zones protects me from a single data-center failure. A region pair is two regions Azure links within a geography for disaster recovery, hundreds of kilometers apart, where some services replicate and Azure sequences updates and recovery across the pair. So zones give intra-region HA and the region pair gives cross-region DR — the same idea as AWS AZs and a DR region, except Azure predefines the pairing."*

---

<a id="q6"></a>
## Q6. How would you design a highly available Azure application across availability zones?

### 🔹 Definition
Spread **every tier** of the app across **multiple availability zones** in a region so that losing one zone (data center) causes **no downtime** — the surviving zones keep serving.

### 🔹 The design (tier by tier)
1. **Entry / load balancing** — a **zone-redundant** Standard Load Balancer or Application Gateway (spans all zones) in front.
2. **Compute** — **VM Scale Set** or **AKS** with instances **spread across 3 zones** (zone-balanced), or **App Service** on a zone-redundant plan; enough instances for N+1 so losing a zone keeps capacity.
3. **Data** — **zone-redundant** services: Azure SQL (zone-redundant config), **ZRS storage** (replicates across 3 zones), Cosmos DB. Managed DBs handle zonal failover automatically.
4. **Stateless app tier** — keep state in the DB/cache, not on instances, so any zone can serve any request.
5. **Autoscale** with headroom so surviving zones absorb load when one drops.

> 💡 Two keys: **spread every layer across zones (LB, compute, data)** and **use zone-redundant managed services + enough replicas (N+1)** so a zone loss is absorbed.

### 🔹 Production example
A payments API: **zone-redundant Application Gateway** → **VMSS/AKS across zones 1-2-3** → **Azure SQL zone-redundant** + **ZRS blob storage**. A zone outage removes ~1/3 of instances and possibly the SQL primary; the gateway routes to healthy zones, SQL fails over to a zonal replica, autoscale backfills — users see no interruption.

### 🔹 Flowchart
```mermaid
flowchart TD
    USERS[Users] --> AGW[Zone-redundant App Gateway / LB]
    AGW --> Z1[Compute AZ1] & Z2[Compute AZ2] & Z3[Compute AZ3]
    Z1 & Z2 & Z3 --> SQL[(Azure SQL - zone-redundant)]
    Z1 & Z2 & Z3 --> ST[(ZRS Storage - 3 zones)]
```

### 🔹 One-line interview answer
> *"I spread every tier across the region's three availability zones and use zone-redundant managed services. A zone-redundant load balancer or Application Gateway in front, compute on a VM Scale Set or AKS balanced across zones with N+1 capacity, and zone-redundant data — Azure SQL in zone-redundant config plus ZRS storage. The app tier stays stateless with state in the DB or cache, and autoscale has headroom so when a zone fails the load balancer shifts traffic to the survivors, the database fails over automatically, and users see no downtime."*

---

<a id="q7"></a>
## Q7. What is the difference between an Azure resource provider and a resource type?

### 🔹 Definition
- **Resource provider** — a **service namespace** in Azure that supplies a set of resources and operations, named `Microsoft.<Service>` (e.g. `Microsoft.Compute`, `Microsoft.Storage`, `Microsoft.Network`). It's the backend service that actually creates/manages those resources via ARM.
- **Resource type** — a **specific kind of resource** *within* a provider, written `provider/type` (e.g. `Microsoft.Compute/virtualMachines`, `Microsoft.Storage/storageAccounts`).

> 💡 **Provider = the service (the family); resource type = the specific thing it makes.** `Microsoft.Compute` is the provider; `virtualMachines` is a type under it.

### 🔹 Explanation
- You reference resource types in ARM/Bicep/Terraform (`resource "azurerm_virtual_machine"` maps to `Microsoft.Compute/virtualMachines`).
- A provider must be **registered** on a subscription before you can create its resources — a common gotcha: a deployment fails with *"resource provider not registered"* until you run `az provider register --namespace Microsoft.Xyz`.

| Term | Example | Meaning |
|---|---|---|
| **Resource provider** | `Microsoft.Compute` | The compute service namespace |
| **Resource type** | `Microsoft.Compute/virtualMachines` | VMs specifically |
| **Resource type** | `Microsoft.Storage/storageAccounts` | Storage accounts |

### 🔹 Production example
A Terraform apply fails: *"The subscription is not registered to use namespace 'Microsoft.EventHub'."* Fix: register the provider (`az provider register --namespace Microsoft.EventHub`), then re-apply — the `Microsoft.EventHub/namespaces` resource type now deploys. In a fresh subscription you often pre-register the providers your IaC needs.

### 🔹 One-line interview answer
> *"A resource provider is a service namespace like Microsoft.Compute or Microsoft.Storage that supplies a family of resources and the operations on them through ARM. A resource type is a specific resource within a provider, written provider-slash-type, like Microsoft.Compute/virtualMachines. The practical gotcha is that a provider must be registered on the subscription first — otherwise a deployment fails with 'resource provider not registered,' which I fix with az provider register before re-applying."*

---

<a id="q8"></a>
## Q8. How do you organize Azure subscriptions for development, QA and production?

### 🔹 Definition
Use **separate subscriptions per environment** (dev, QA, prod), grouped under **management groups**, so environments are isolated for **blast radius, access, cost, and policy** — the enterprise best practice.

### 🔹 Why separate subscriptions (not just resource groups)
| Benefit | How separate subscriptions help |
|---|---|
| **Isolation / blast radius** | A dev mistake can't touch prod; subscription is a hard boundary |
| **Access control** | Grant devs Contributor on dev, Reader on prod — per subscription |
| **Cost** | Clear per-environment billing and budgets |
| **Policy** | Stricter Policy on prod (locks, allowed SKUs) via its management group |
| **Quotas/limits** | Each env gets its own quotas (no noisy-neighbor) |

### 🔹 The structure
```
Root MG
 ├── MG: NonProd  → Sub: dev, Sub: qa     (relaxed policy, devs have Contributor)
 └── MG: Prod     → Sub: prod             (strict policy, locks, limited access, approvals)
```
- **Management groups** apply environment-appropriate Policy/RBAC to each tier.
- Consistent **naming + tags** (env, cost center, owner) across all.
- Deploy identically via **IaC (Terraform)** with per-environment variable files.

> 💡 **AWS→Azure bridge:** This mirrors the AWS "account per environment under OUs" pattern exactly — Azure subscription per env under management groups = AWS account per env under OUs.

### 🔹 Production example
`dev` and `qa` subscriptions under a **NonProd** management group (devs get Contributor, relaxed policy); `prod` under a **Prod** management group (strict Policy — only approved regions/SKUs, resource locks, break-glass-only write access, deployment approvals). Terraform deploys the same modules to each with `dev.tfvars` / `prod.tfvars`.

### 🔹 One-line interview answer
> *"I use a separate subscription per environment — dev, QA, prod — grouped under management groups, because a subscription is a hard isolation boundary for blast radius, access, cost, quotas, and policy. NonProd subscriptions sit under a NonProd management group with relaxed policy and Contributor for devs, while prod sits under a Prod management group with strict policy, resource locks, limited write access, and deployment approvals. It's the same pattern as account-per-environment under OUs in AWS, and I deploy identically with Terraform using per-environment variable files."*

---

<a id="q9"></a>
## Q9. What are Azure tags, and how are they used for governance and cost allocation?

### 🔹 Definition
**Tags** are **key-value metadata** you attach to resources, resource groups, and subscriptions (e.g. `Environment=Prod`, `CostCenter=1234`, `Owner=payments-team`). They don't affect how a resource runs — they're for **organizing, governing, and allocating cost**.

### 🔹 What they're used for
| Use | How |
|---|---|
| **Cost allocation** | Cost Management groups/filters spend by tag (e.g. cost per `CostCenter` or `Project`) — showback/chargeback |
| **Governance** | **Azure Policy** can **require** mandatory tags (deny untagged resources) or **inherit** tags from the RG |
| **Operations** | Automation targets resources by tag (e.g. "stop all VMs tagged `AutoShutdown=true`") |
| **Ownership/search** | Find who owns a resource, filter inventory |

### 🔹 Key points
- Tags on a **resource group are NOT automatically inherited** by its resources — you enforce inheritance with an **Azure Policy** (`modify`/`append` effect) if you want that.
- There are **limits** (50 tags per resource).
- Enforce consistency with **Policy** so nothing is deployed untagged.

> 💡 **AWS→Azure bridge:** Azure tags work like AWS tags — same key-value idea for cost allocation and automation. The twist: in Azure, RG→resource tag inheritance isn't automatic; you drive it with Azure Policy.

### 🔹 Production example
A bank enforces `CostCenter`, `Environment`, and `Owner` on every resource via a **Policy with a deny effect** on untagged resources, plus an **inherit-from-RG Policy**. Cost Management then reports monthly spend per `CostCenter` for chargeback, and an automation runbook stops all VMs tagged `Environment=Dev` after hours ([ties to cost optimization]).

### 🔹 One-line interview answer
> *"Tags are key-value metadata on resources, resource groups, and subscriptions — like Environment, CostCenter, Owner — used for cost allocation, governance, and automation. Cost Management groups spend by tag for showback or chargeback, Azure Policy can require mandatory tags with a deny effect or inherit them from the resource group, and automation can target resources by tag like stopping all dev VMs after hours. They're like AWS tags, with the one difference that RG-to-resource inheritance isn't automatic — I enforce it with Azure Policy."*

---

<a id="q10"></a>
## Q10. What are Azure quotas, limits and regional service restrictions?

### 🔹 Definition
- **Quotas** — the **maximum amount of a resource** you can provision in a scope, often per **region per subscription** (e.g. "total vCPUs of a VM family in East US"). Many are **soft limits** you can request to increase.
- **Limits** — service **constraints**, some **soft** (raisable via support) and some **hard** (fixed by Azure, can't change).
- **Regional service restrictions** — **not every service/SKU/VM size is available in every region**; some are region-specific or capacity-constrained.

> 💡 **Quota = how much you're allowed (often raisable). Hard limit = a fixed ceiling. Regional restriction = whether the service/SKU even exists in that region.**

### 🔹 Why it matters
- A deployment can **fail at scale** because you hit a vCPU quota, a public-IP quota, a storage-account-per-subscription limit, etc.
- Planning a region requires checking the **service/SKU is offered there** (e.g. a specific GPU VM or AZ support).

### 🔹 How you work with them
- **Check** current usage/quota (`az vm list-usage`, Portal → Usage + quotas).
- **Request increases** for soft limits via a support/quota request.
- **Design** around hard limits (spread across subscriptions/regions).

### 🔹 Production example
Scaling a VMSS to 200 instances fails partway: *"Operation could not be completed as it results in exceeding approved vCPU quota."* You check `az vm list-usage`, request a quota increase for that VM family in the region, and it proceeds. (Full troubleshooting in Q11.)

### 🔹 One-line interview answer
> *"Quotas are the maximum amount of a resource I can provision, usually per region per subscription — like total vCPUs of a VM family — and many are soft limits I can request to raise. Limits are service constraints, some soft and raisable, some hard and fixed by Azure. Regional service restrictions mean not every service, SKU, or VM size is available in every region. So at scale a deployment can fail on a quota, and I check usage with az vm list-usage, request an increase for soft limits, and design around hard limits by spreading across subscriptions or regions."*

---

<a id="q11"></a>
## Q11. How do you troubleshoot an Azure resource deployment blocked by a subscription quota?

### 🔹 Definition
A deployment fails because it would exceed a **quota** (e.g. vCPUs, public IPs, storage accounts) in that region/subscription. The error usually says *"exceeding approved quota"* / `QuotaExceeded`.

### 🔹 The steps
1. **Read the error** — it names the quota (vCPU family, public IP count, etc.) and the region.
2. **Check current usage vs limit:**
   ```bash
   az vm list-usage --location eastus -o table        # vCPU/VM quotas
   az network list-usages --location eastus -o table   # network quotas
   ```
   (Portal → Subscription → **Usage + quotas** shows all.)
3. **Decide the fix:**
   | Situation | Action |
   |---|---|
   | Soft quota, legitimately need more | **Request a quota increase** (Portal "Request increase" / support ticket) — often auto-approved quickly |
   | Hit a hard limit | **Redesign** — spread across regions/subscriptions, or use a different SKU |
   | Wasteful usage | **Free capacity** — delete unused resources (idle VMs, orphaned IPs) |
4. **Re-deploy** once quota is raised/freed.
5. **Prevent** — monitor quota usage, request headroom before large rollouts.

> 💡 Most quota blocks are **soft limits** → request an increase (fast). Confirm with `az vm list-usage` which one, in which region.

### 🔹 Production example
A 50-VM Terraform rollout fails at VM #30: `QuotaExceeded` on the `Standard_Dsv3` family in West Europe. `az vm list-usage` shows 60/64 vCPUs used. The team requests a vCPU increase for that family (approved in minutes), re-runs `terraform apply`, and it completes. For next time, they pre-request headroom before big deployments.

### 🔹 Flowchart
```mermaid
flowchart TD
    A[Deployment fails: QuotaExceeded] --> B[Read error: which quota + region]
    B --> C[az vm list-usage / network list-usages]
    C --> D{Soft or hard limit?}
    D -->|Soft| E[Request quota increase]
    D -->|Hard| F[Redesign: spread regions/subs or change SKU]
    D -->|Wasteful| G[Delete unused resources to free capacity]
    E --> H[Re-deploy]
    F --> H
    G --> H
```

### 🔹 One-line interview answer
> *"I read the error to see which quota and region it is, then check usage against the limit with az vm list-usage or the Usage + quotas blade. If it's a soft limit and the need is legitimate, I request an increase, which is usually approved quickly; if it's a hard limit, I redesign by spreading across regions or subscriptions or changing SKU; and if usage is wasteful, I free capacity by deleting idle resources. Then I re-deploy, and for big rollouts I pre-request headroom so it doesn't block mid-deployment."*

---

<a id="q12"></a>
## Q12. What is an Azure landing zone, and why is it important in enterprise environments?

### 🔹 Definition
An **Azure landing zone** is a **pre-configured, governed, scalable foundation** for your cloud environment — a standard setup of management groups, subscriptions, networking, identity, security, and policy, built to best practices (per the **Cloud Adoption Framework**) — so new workloads land in a **ready, compliant** environment rather than an ad-hoc one.

> 💡 A landing zone is the **"paved road" foundation** — identity, networking, governance, and guardrails set up once, so every new app deploys into a secure, consistent base.

### 🔹 What it includes
| Area | What's pre-set |
|---|---|
| **Management group hierarchy** | Prod/NonProd/Platform structure with inherited Policy |
| **Subscriptions** | Platform (identity, connectivity, management) + application landing zones |
| **Networking** | Hub-and-spoke VNets, firewall, DNS, connectivity (ExpressRoute/VPN) |
| **Identity** | Entra ID, RBAC model, PIM |
| **Governance** | Azure Policy guardrails (allowed regions, encryption, tags) |
| **Security/monitoring** | Defender for Cloud, Log Analytics, diagnostic settings |

### 🔹 Why it matters in enterprises
- **Consistency & compliance** — every workload inherits the same guardrails (critical in regulated/financial environments).
- **Speed** — teams deploy into a ready foundation instead of reinventing networking/security each time.
- **Scale** — adding a new app = adding a subscription/spoke, not rebuilding the base.
- **Separation** — platform (shared) vs application landing zones.

> 💡 **AWS→Azure bridge:** An Azure landing zone ≈ the **AWS Landing Zone / Control Tower** concept — a governed multi-account/subscription foundation with guardrails, networking, and identity baked in.

### 🔹 Production example
A bank's platform team builds an **Azure landing zone**: management groups with EU-only + encryption + tagging policies, a **hub VNet** with Azure Firewall and ExpressRoute to on-prem, centralized Log Analytics and Defender for Cloud, and an Entra RBAC/PIM model. Each new application team gets a **spoke subscription** that inherits all guardrails — compliant from day one.

### 🔹 One-line interview answer
> *"A landing zone is a pre-configured, governed foundation for Azure — the management group hierarchy, subscriptions, hub-and-spoke networking, identity, security, and Policy guardrails set up once to Cloud Adoption Framework best practices, so new workloads land in a secure, compliant, ready environment. In an enterprise, especially a regulated one, it matters because every workload inherits the same guardrails for consistency and compliance, teams deploy fast into a ready base instead of reinventing networking and security, and scaling is just adding a spoke subscription. It's essentially Azure's equivalent of AWS Control Tower."*

---

<a id="q13"></a>
## Q13. How does Azure Policy differ from Azure RBAC?

### 🔹 Definition
They control **two different things**:
- **Azure RBAC (Role-Based Access Control)** — controls **who can do what** (which identities can perform which actions on which resources). It's about **permissions/access**.
- **Azure Policy** — controls **what resources are allowed to be and how they're configured** (e.g. "no public storage", "only EU regions", "encryption required"). It's about **compliance/configuration**, regardless of who's acting.

> 💡 **RBAC = can this *person* do this action? Policy = is this *resource/configuration* allowed?** RBAC governs identities; Policy governs resource state.

### 🔹 Comparison
| | **Azure RBAC** | **Azure Policy** |
|---|---|---|
| Question | Who can do what? | What's allowed / how must it be configured? |
| Governs | Identities & actions | Resource properties & compliance |
| Example | "Dev team = Contributor on rg-dev" | "All storage must deny public access" |
| Effect | Allow/deny an **action** | Audit / Deny / Modify / DeployIfNotExists (Q492) |
| Works together? | Yes — complementary | Yes — complementary |

### 🔹 They work together (not either/or)
- **RBAC** lets a user *attempt* to create a VM.
- **Policy** then checks the VM's config — e.g. denies it if it's in a disallowed region or missing a required tag — **even if RBAC allowed the action**.
- So a user can have Contributor (RBAC) but still be blocked by Policy from deploying a non-compliant resource.

### 🔹 Production example
A developer has **Contributor** on the dev RG (RBAC allows them to create resources). They try to create a **public storage account** → **Azure Policy** with a **deny** effect blocks it because "public network access must be disabled," regardless of their Contributor rights. RBAC said "you may act"; Policy said "but not that configuration."

### 🔹 One-line interview answer
> *"RBAC controls who can do what — which identities can perform which actions, so it's about permissions. Azure Policy controls what resources are allowed to be and how they must be configured — like no public storage or EU regions only — so it's about compliance, regardless of who's acting. They're complementary: RBAC might let a developer create a resource, but Policy can still deny it if the configuration is non-compliant. So RBAC governs identities and actions, Policy governs resource state."*

---

<a id="q14"></a>
## Q14. What are the main differences between AWS and Azure for IAM, networking, compute and storage?

### 🔹 Definition
A **service-mapping** question — especially relevant if you're AWS-strong moving to Azure. The concepts are largely the same; the **names and a few models** differ.

### 🔹 The mapping
| Area | **AWS** | **Azure** | Notes on differences |
|---|---|---|---|
| **Identity** | IAM (users, roles, policies) | **Microsoft Entra ID** + **Azure RBAC** | Azure splits *identity* (Entra ID) from *resource access* (RBAC); IAM roles ≈ RBAC roles; instance profile ≈ **managed identity** |
| **Org/accounts** | Organizations, OUs, accounts | **Management groups, subscriptions** | Subscription ≈ account; MG ≈ OU; plus the extra **resource group** layer |
| **Networking** | VPC, subnets, SG, NACL, route tables, IGW/NAT | **VNet, subnets, NSG, ASG, route tables (UDR), NAT Gateway** | NSG ≈ SG+NACL combined (stateful); no separate NACL; **VNet peering** ≈ VPC peering |
| **Private access** | VPC endpoints / PrivateLink | **Private Endpoint / Private Link, Service Endpoints** | Similar; Azure adds service endpoints |
| **Compute (VM)** | EC2, ASG, AMI | **Virtual Machines, VM Scale Sets, Image (Compute Gallery)** | VMSS ≈ ASG; Compute Gallery image ≈ AMI |
| **PaaS compute** | Beanstalk, App Runner, Lambda, ECS/EKS | **App Service, Functions, Container Apps, AKS** | Functions ≈ Lambda; AKS ≈ EKS |
| **Storage (object)** | S3 | **Blob Storage** (in a Storage Account) | S3 bucket ≈ blob container; Azure groups services in a **storage account** |
| **Block / file** | EBS, EFS | **Managed Disks, Azure Files** | |
| **Messaging** | SQS, SNS, Kinesis, EventBridge | **Storage Queues/Service Bus, Event Hubs, Event Grid** | Kinesis ≈ Event Hubs; EventBridge ≈ Event Grid; SQS ≈ Storage/Service Bus Queues |
| **IaC (native)** | CloudFormation | **ARM templates / Bicep** | Terraform works on both |
| **Monitoring** | CloudWatch | **Azure Monitor + Log Analytics + App Insights** | KQL instead of Logs Insights |

> 💡 The big conceptual differences coming from AWS: (1) **identity is split** into Entra ID (who you are) + RBAC (what you can touch); (2) the extra **resource group** layer; (3) **NSG is stateful and replaces both SG and NACL**; (4) object storage lives **inside a storage account** rather than standalone buckets.

### 🔹 How to answer in the interview
> This question (and **Q580**) is your chance to **turn AWS depth into a strength**: show you understand cloud *concepts* deeply and just map names. Lead with "the fundamentals are the same, the naming and a few models differ," then give 3-4 crisp mappings. It signals you'll ramp on Azure fast.

### 🔹 One-line interview answer
> *"The fundamentals are the same across both clouds; the names and a few models differ. For identity, AWS IAM becomes Entra ID plus Azure RBAC — Azure splits who you are from what you can access, and an instance profile becomes a managed identity. Networking: VPC becomes VNet, and the NSG is stateful and covers what SG and NACL do together. Compute: EC2 and ASG become VMs and VM Scale Sets, Lambda becomes Functions, EKS becomes AKS. Storage: S3 becomes Blob Storage inside a storage account. Messaging: Kinesis is Event Hubs, EventBridge is Event Grid, SQS is Storage or Service Bus queues. And CloudFormation becomes ARM or Bicep, though Terraform works on both — which is how I'd carry my IaC skills straight over."*

---

<a id="q15"></a>
## Q15. How would you identify the Azure services used by an unfamiliar application?

### 🔹 Definition
You've inherited an app and need to **discover its Azure footprint** — which resources it uses, how they connect, and its dependencies — before you can support or change it.

### 🔹 How to investigate
1. **Resource inventory** — list everything in the relevant resource groups/subscription:
   ```bash
   az resource list --output table
   az resource list --resource-group rg-app --output table
   ```
   Or **Azure Resource Graph** (KQL across subscriptions) for a fast, filtered inventory:
   ```kusto
   Resources | where resourceGroup == "rg-app" | project name, type, location
   ```
2. **Resource groups & tags** — RGs/tags (`Application`, `Owner`) usually group an app's resources.
3. **Dependencies / topology** — **Application Insights Application Map** (if instrumented) shows services + dependencies; **Network Watcher topology** shows networking; check App Service / Function **configuration** (connection strings, app settings) for what it calls (SQL, Storage, Event Hubs, Key Vault).
4. **IaC** — if it's Terraform/Bicep, the **code is the source of truth** for resources + wiring.
5. **Diagnostic settings / Monitor** — what it logs and where reveals dependencies.
6. **Cost analysis** — Cost Management by RG/tag shows which services cost money (hence are used).

> 💡 Start with **`az resource list` / Resource Graph** for the inventory, then **App Insights Application Map + the app's config/connection strings** for how it's wired, and the **IaC** if it exists.

### 🔹 Production example
Inheriting a payments service: `az resource list -g rg-payments` shows App Service + Azure SQL + Storage + Event Hubs + Key Vault. The **App Insights Application Map** reveals it calls SQL and an external API; the App Service **app settings** show a Key Vault reference and an Event Hubs connection; the Terraform repo confirms the full topology. Now you can support it confidently.

### 🔹 Flowchart
```mermaid
flowchart TD
    A[Unfamiliar app] --> B[Inventory: az resource list / Resource Graph]
    B --> C[Group by resource group + tags]
    C --> D[Dependencies: App Insights Application Map + Network Watcher]
    D --> E[App config: connection strings, Key Vault refs, settings]
    E --> F[IaC repo if present = source of truth]
    F --> G[Full picture: services + wiring]
```

### 🔹 One-line interview answer
> *"I start with an inventory — az resource list or Azure Resource Graph across the resource groups and subscription, grouped by resource group and tags, which usually scopes an app. Then I map dependencies with the Application Insights Application Map and Network Watcher topology, and read the app's configuration — connection strings, app settings, Key Vault references — to see what it calls, like SQL, Storage, or Event Hubs. If there's Terraform or Bicep, that code is the source of truth. Cost analysis by resource group also confirms which services are actually in use."*

---
