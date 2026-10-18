# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 10: Terraform Fundamentals, State and Commands

> **⭐ Very-high-priority section (30 questions).** Terraform core, state, backends, commands, drift, meta-arguments, lifecycle — Azure-focused.
> **Format per question:** Definition → Explanation → Example → Flowchart (where useful) → One-line interview answer.
> 💡 You're strong in Terraform from AWS — the engine is identical; only the **azurerm provider + Azure Storage backend** differ. Bridge notes flag the Azure specifics.

---

## 📑 Table of Contents — Section 10

- [Q196. What is Terraform, and how does it differ from Azure ARM templates and Bicep?](#q196)
- [Q197. Explain Terraform providers, resources, data sources, variables, outputs and modules.](#q197)
- [Q198. What happens internally when you run terraform init?](#q198)
- [Q199. Difference between terraform validate, plan and apply?](#q199)
- [Q200. Difference between terraform plan and terraform plan -out=tfplan?](#q200)
- [Q201. How do you apply a previously saved Terraform plan?](#q201)
- [Q202. What is Terraform state, and why is it required?](#q202)
- [Q203. What information is stored in a Terraform state file?](#q203)
- [Q204. What are the security risks of Terraform state files?](#q204)
- [Q205. Difference between local and remote Terraform state?](#q205)
- [Q206. How do you configure an Azure Storage Account as a Terraform backend?](#q206)
- [Q207. How does Terraform state locking work with the AzureRM backend?](#q207)
- [Q208. How do you prevent two engineers from modifying the same state simultaneously?](#q208)
- [Q209. What happens if an engineer force-unlocks a state file while another apply is running?](#q209)
- [Q210. What is terraform refresh, and the modern role of refresh-only planning?](#q210)
- [Q211. How does Terraform identify configuration drift?](#q211)
- [Q212. Difference between terraform plan -refresh-only and a normal plan?](#q212)
- [Q213. Difference between count and for_each?](#q213)
- [Q214. When do you use for_each with maps versus sets?](#q214)
- [Q215. Explain depends_on and Terraform's implicit dependencies.](#q215)
- [Q216. Differences between local-exec, remote-exec and native Terraform resources?](#q216)
- [Q217. Difference between null_resource and terraform_data?](#q217)
- [Q218. How do you handle sensitive variables and Terraform outputs?](#q218)
- [Q219. Difference between terraform.tfvars, environment variables and variable defaults?](#q219)
- [Q220. How do you manage input variables across Dev, QA and Production?](#q220)
- [Q221. What are provider aliases, and how can they manage multiple Azure subscriptions?](#q221)
- [Q222. How do you identify all variables and outputs declared inside Terraform modules?](#q222)
- [Q223. How do you share outputs between Terraform modules?](#q223)
- [Q224. What are moved blocks, and when would you use them?](#q224)
- [Q225. How do you implement lifecycle rules: prevent_destroy, ignore_changes and create_before_destroy?](#q225)

---

<a id="q196"></a>
## Q196. What is Terraform, and how does it differ from Azure ARM templates and Bicep?

### 🔹 Definition
**Terraform** is a **declarative, multi-cloud Infrastructure-as-Code tool** (HashiCorp, HCL) that provisions infrastructure via providers, tracking real resources in **state**. **ARM templates** (JSON) and **Bicep** (a cleaner DSL that compiles to ARM) are **Azure-native** IaC — Azure-only, **stateless** (ARM tracks deployments server-side).

| | **Terraform** | **ARM templates** | **Bicep** |
|---|---|---|---|
| Scope | **Multi-cloud** | Azure only | Azure only |
| Language | HCL | JSON (verbose) | Clean DSL → compiles to ARM |
| State | **You manage** (state file) | No state file (ARM tracks server-side) | Same as ARM |
| Ecosystem | Huge provider/module registry | Azure-native | Azure-native, day-one features |
| Plan/preview | `terraform plan` | What-if | `what-if` |

> 💡 **Terraform = multi-cloud, HCL, explicit state, huge module ecosystem. ARM/Bicep = Azure-native, no state file, day-one Azure feature support (Bicep is the modern, readable ARM).** Choose Terraform for multi-cloud and ecosystem; Bicep for pure-Azure with latest features.

### 🔹 One-line interview answer
> *"Terraform is a declarative, multi-cloud IaC tool using HCL, provisioning via providers and tracking resources in an explicit state file, with a huge module and provider ecosystem. ARM templates are Azure's native JSON IaC with no state file — ARM tracks deployments server-side — and Bicep is a clean DSL that compiles to ARM, far more readable, also Azure-only. So Terraform wins for multi-cloud and ecosystem and carries my skills across clouds; Bicep is the modern choice for pure-Azure work with day-one feature support. The engine I know from AWS is identical — only the azurerm provider and Azure Storage backend differ."*

---

<a id="q197"></a>
## Q197. Explain Terraform providers, resources, data sources, variables, outputs and modules.

### 🔹 Definition
The **core Terraform building blocks**:
| Concept | What it is |
|---|---|
| **Provider** | Plugin to a platform's API (`azurerm`, `azuread`, `aws`) — supplies resources + does CRUD |
| **Resource** | A managed infrastructure object (`azurerm_storage_account`) — Terraform creates/updates/deletes it |
| **Data source** | **Reads** existing infra without managing it (`data.azurerm_resource_group`) — look up, don't own |
| **Variable** | **Input** to parameterize config (`var.location`) |
| **Output** | **Exported value** from a config/module (`output.storage_id`) — for reference/sharing |
| **Module** | A **reusable package** of resources with inputs/outputs — like a function |

### 🔹 How they fit
- **Providers** connect to Azure; **resources** declare what to create; **data sources** read existing things; **variables** parameterize; **outputs** expose results; **modules** package it all for reuse.

> 💡 **Provider = plugin to the API; resource = a managed object; data source = read existing infra; variable = input; output = exported value; module = a reusable package of resources with inputs/outputs.** The same concepts across all clouds.

### 🔹 One-line interview answer
> *"A provider is a plugin to a platform's API, like azurerm, that supplies resource types and does the CRUD. A resource is a managed object Terraform creates and tracks, like a storage account. A data source reads existing infrastructure without managing it — a lookup. Variables are inputs that parameterize the config, outputs are exported values for reference or sharing between configs and modules, and a module is a reusable package of resources with its own inputs and outputs, like a function for infrastructure. These are the same across every cloud — only the provider changes."*

---

<a id="q198"></a>
## Q198. What happens internally when you run terraform init?

### 🔹 Definition
`terraform init` **initializes the working directory** — it's the first command you run, preparing everything Terraform needs before plan/apply.

### 🔹 What it does
1. **Initializes the backend** — configures where **state** lives (e.g. Azure Storage backend) and, if migrating, offers to **move existing state** to it (Q206).
2. **Downloads providers** — reads `required_providers`, downloads the **provider plugins** (e.g. `azurerm`) into `.terraform/`, and records exact versions in the **`.terraform.lock.hcl`** lock file.
3. **Downloads modules** — fetches any referenced **modules** (local/registry/Git) into `.terraform/modules`.
4. **Sets up the backend state** reference so subsequent commands use it.

### 🔹 Key points
- **Run it:** first time, after adding/changing providers/modules, or changing the backend.
- The **lock file** (`.terraform.lock.hcl`) pins provider versions for reproducible builds — commit it.
- Idempotent; `-upgrade` re-evaluates provider/module versions.

> 💡 **terraform init initializes the backend (where state lives), downloads provider plugins and modules, and writes the dependency lock file.** It's the prerequisite for plan/apply; re-run it when providers, modules, or the backend change.

### 🔹 One-line interview answer
> *"terraform init initializes the working directory — it configures the backend where state lives, offering to migrate existing state if the backend changed; downloads the provider plugins named in required_providers into the .terraform folder and pins their versions in the .terraform.lock.hcl lock file; and downloads any referenced modules. It's the first command I run and I re-run it whenever providers, modules, or the backend change. I commit the lock file so provider versions are reproducible, and use init -upgrade to deliberately bump versions."*

---

<a id="q199"></a>
## Q199. What is the difference between terraform validate, plan and apply?

### 🔹 Definition
Three stages of the Terraform workflow:
| Command | Does | Touches infra? |
|---|---|---|
| **`validate`** | Checks the config is **syntactically valid + internally consistent** (types, references) — no API calls | No |
| **`plan`** | **Compares desired config vs current state/real infra** → shows what will be **added/changed/destroyed** (a preview/diff) | No (reads only) |
| **`apply`** | **Executes** the plan → actually **creates/updates/deletes** resources, updates state | **Yes** |

### 🔹 The flow
```
validate  → is the code valid? (offline)
   ↓
plan      → what will change? (preview, read-only)
   ↓
apply     → make the changes (and update state)
```
- **validate** = catch errors early (CI, pre-commit).
- **plan** = review the diff before acting (the safety gate — approve this).
- **apply** = perform the changes.

> 💡 **validate checks the code is valid (offline); plan previews what will change by diffing config against state/real infra (read-only); apply executes the changes and updates state.** validate early, plan to review, apply to act.

### 🔹 One-line interview answer
> *"terraform validate checks the configuration is syntactically valid and internally consistent — types and references — without any API calls, so I run it early in CI. terraform plan compares the desired config against the current state and real infrastructure and shows exactly what will be added, changed, or destroyed — a read-only preview, which is the safety gate to review and approve. terraform apply executes those changes, creating, updating, or deleting resources, and updates the state. So validate early, plan to review the diff, apply to act."*

---

<a id="q200"></a>
## Q200. What is the difference between terraform plan and terraform plan -out=tfplan?

### 🔹 Definition
- **`terraform plan`** — computes and **displays** the plan (the diff) but **doesn't save** it; the result is just shown.
- **`terraform plan -out=tfplan`** — computes the plan and **saves it to a file** (`tfplan`) that can be **applied exactly later** with `terraform apply tfplan` — guaranteeing the applied changes are **precisely what was reviewed**.

### 🔹 Why the saved plan matters
- A plain `plan` then `apply` **recomputes** the plan at apply time — infra could have **changed in between**, so apply might do something slightly different.
- A **saved plan** (`-out`) is a **frozen, exact** set of actions — `apply tfplan` does **exactly** those, nothing recomputed. Critical for **CI/CD approval gates**: plan in one stage (reviewed/approved), apply the **same** plan in the next.

> 💡 **plan just shows the diff; plan -out=tfplan saves it so apply tfplan executes exactly that reviewed plan, with no recompute.** Essential for pipelines where the reviewed plan must equal the applied plan.

### 🔹 Production example
A CI/CD pipeline: a **Plan** stage runs `terraform plan -out=tfplan` and publishes it for **approval**; after approval, the **Apply** stage runs `terraform apply tfplan` — so prod gets **exactly** the approved changes, not a freshly recomputed plan (Q201, Q239 in TF Enterprise).

### 🔹 One-line interview answer
> *"Plain terraform plan computes and displays the diff but doesn't save it, so a later apply recomputes the plan and could act on infrastructure that changed in between. terraform plan -out=tfplan saves the plan to a file, and terraform apply tfplan then executes exactly that frozen plan with no recompute — guaranteeing the applied changes are precisely what was reviewed. That's essential in CI/CD approval gates: I plan and save in one stage for review, then apply the same saved plan after approval, so production gets exactly the approved changes."*

---

<a id="q201"></a>
## Q201. How do you apply a previously saved Terraform plan?

### 🔹 Definition
Run **`terraform apply <planfile>`** — passing the saved plan file (from `plan -out`) as the argument. Terraform executes **exactly** that plan with **no further prompt** and **no recompute**.

### 🔹 How
```bash
terraform plan -out=tfplan        # save the reviewed plan
# (approval gate in CI/CD)
terraform apply tfplan            # apply exactly that saved plan
```
- `apply tfplan` **does not re-prompt** for approval (the plan is already decided) and **does not recompute** — it runs the frozen actions.
- The plan file is **binary + environment-specific** (tied to that state/config version) — treat it as a short-lived artifact passed between pipeline stages.

> 💡 **`terraform apply tfplan` applies the saved plan exactly — no recompute, no prompt.** Save with `plan -out` in one pipeline stage, apply the same file after approval in the next — so reviewed equals applied.

### 🔹 Production example
The pipeline's **Plan** stage publishes `tfplan` as an artifact → manual **approval** → the **Apply** stage downloads it and runs `terraform apply tfplan`, deploying exactly the reviewed changes to prod.

### 🔹 One-line interview answer
> *"I run terraform apply and pass the saved plan file — terraform apply tfplan — which executes exactly that plan with no recompute and no approval prompt, since the plan is already decided. I save it with plan -out in one pipeline stage, publish it as an artifact for review and approval, then apply the same file in the next stage, so what's applied is precisely what was reviewed. The plan file is a short-lived, environment-specific artifact tied to that state and config version."*

---

<a id="q202"></a>
## Q202. What is Terraform state, and why is it required?

### 🔹 Definition
**Terraform state** is a file (`terraform.tfstate`) that **records the mapping between your configuration and the real resources Terraform manages** — resource IDs, attributes, metadata, and dependencies. It's how Terraform knows **what already exists**.

### 🔹 Why it's required
| Reason | Why |
|---|---|
| **Maps config → real resources** | Links `azurerm_storage_account.x` to the actual Azure resource ID |
| **Enables diffing** | `plan` compares desired config vs state to compute the delta |
| **Tracks metadata/dependencies** | Ordering, resource attributes, relationships |
| **Performance** | Caches attributes so it doesn't query everything every time |
| **Collaboration** | Shared remote state = the team's single source of truth |

Without state, Terraform couldn't tell what it already created vs what's new — every plan would be ambiguous.

> 💡 **State maps your config to the real resources Terraform manages (IDs, attributes, dependencies), so it knows what exists and can compute the diff on plan.** It's required for diffing, dependency tracking, and team collaboration via shared remote state.

### 🔹 One-line interview answer
> *"Terraform state is a file that records the mapping between my configuration and the real resources Terraform manages — their IDs, attributes, metadata, and dependencies. It's required because that's how Terraform knows what already exists: on plan it diffs the desired config against the state to compute what to add, change, or destroy. It also tracks dependencies and ordering, caches attributes for performance, and, when stored remotely, gives the team a shared single source of truth. Without state, Terraform couldn't distinguish what it already created from what's new."*

---

<a id="q203"></a>
## Q203. What information is stored in a Terraform state file?

### 🔹 Definition
The state file (JSON) stores everything Terraform needs to map and manage resources:
| Stored | Detail |
|---|---|
| **Resource mappings** | Each managed resource's **Azure resource ID** + its config address |
| **Resource attributes** | All attribute values (incl. computed ones like IPs, keys) |
| **Dependencies** | The resource dependency graph / ordering |
| **Metadata** | Terraform version, serial number, lineage |
| **Outputs** | Output values |
| **Sensitive data** | **Secrets/keys/passwords** that resources expose (⚠️ in plaintext — Q204) |

### 🔹 The critical point
- State can contain **sensitive values in plaintext** — e.g. a storage account key, a DB admin password, a generated secret — because Terraform stores all attributes. This is the main **security risk** (Q204) and why state must be **encrypted + access-controlled**.

> 💡 **State stores resource-to-real-ID mappings, all attribute values (including computed and sensitive ones like keys/passwords in plaintext), dependencies, outputs, and metadata.** The plaintext secrets are why state must be encrypted and locked down.

### 🔹 One-line interview answer
> *"The state file stores the mapping of each managed resource to its real Azure resource ID, all its attribute values including computed ones like IP addresses and access keys, the dependency graph, outputs, and metadata like the Terraform version and serial. Crucially, it can contain sensitive values in plaintext — storage account keys, database passwords, generated secrets — because Terraform records all attributes. That's the main reason state must be stored in an encrypted, access-controlled remote backend rather than in Git or on a laptop."*

---

<a id="q204"></a>
## Q204. What are the security risks of Terraform state files?

### 🔹 Definition
State files are **sensitive artifacts** — they can expose secrets and, if tampered with, corrupt your infrastructure management. The risks center on **confidentiality, integrity, and access**.

### 🔹 The risks & mitigations
| Risk | Why | Mitigation |
|---|---|---|
| **Plaintext secrets** | State stores keys/passwords in clear (Q203) | **Encrypt at rest** (Azure Storage SSE/CMK); never commit to Git |
| **Unauthorized access** | Anyone with the state can read secrets + infra layout | **RBAC/scoped access** on the backend; private endpoint |
| **In Git / laptops** | Leaks secrets, no locking, drift | **Remote backend only** (Azure Storage), not local/VCS |
| **No encryption in transit** | Interception | HTTPS to the backend (default) |
| **Tampering / corruption** | Bad state → wrong plan/destroy | **Versioning** (restore), **locking** (Q207), limited write access |
| **Accidental exposure in logs/outputs** | Sensitive outputs printed | Mark variables/outputs **`sensitive = true`** (Q218) |

### 🔹 The secure baseline
- **Remote backend** (Azure Storage) with **encryption (SSE/CMK)**, **blob versioning** (recovery), **RBAC + private endpoint**, **state locking**, and **no state in Git**. Mark sensitive outputs. (For true secrets, prefer **Key Vault + managed identity** so they're not in state at all.)

> 💡 **State's risks: plaintext secrets, unauthorized access, Git exposure, and tampering. Mitigate with a remote encrypted backend (Azure Storage + SSE/CMK), RBAC + private endpoint, versioning, locking, never in Git, and sensitive outputs marked sensitive.** Keep real secrets in Key Vault, out of state.

### 🔹 One-line interview answer
> *"State files are sensitive because they store secrets like keys and passwords in plaintext and the full resource layout, and tampering can corrupt how Terraform manages infrastructure. So the risks are confidentiality — exposed secrets, especially if committed to Git — unauthorized access, and integrity from corruption. I mitigate with a remote backend in Azure Storage encrypted at rest with SSE or a customer-managed key, RBAC-scoped access behind a private endpoint, blob versioning for recovery, state locking, and never putting state in Git. I mark sensitive outputs as sensitive, and for real secrets I use Key Vault with managed identity so they never land in state at all."*

---

<a id="q205"></a>
## Q205. What is the difference between local and remote Terraform state?

### 🔹 Definition
- **Local state** — `terraform.tfstate` on your **local disk**. Default, simple, but **single-user, unshared, unlocked, unprotected**.
- **Remote state** — stored in a **remote backend** (e.g. **Azure Storage**) — **shared, locked, encrypted, versioned** — for teams and production.

| | **Local state** | **Remote state** |
|---|---|---|
| Location | Your disk | Azure Storage (or TF Cloud, etc.) |
| Sharing | No (single user) | **Yes** (team source of truth) |
| Locking | No | **Yes** (prevents concurrent corruption) |
| Encryption/versioning | No | **Yes** |
| Use | Quick experiments | **Teams / production** |

> 💡 **Local state = on your disk, single-user, no locking or protection (experiments only). Remote state = in a backend like Azure Storage — shared, locked, encrypted, versioned — required for teams and production.**

### 🔹 One-line interview answer
> *"Local state is the terraform.tfstate file on my disk — the default, fine for a quick personal experiment, but it's single-user with no sharing, locking, encryption, or backup. Remote state stores it in a backend like Azure Storage, giving the team a shared single source of truth with state locking to prevent concurrent corruption, encryption at rest, and versioning for recovery. For anything beyond a throwaway test — any team or production work — I always use remote state."*

---

<a id="q206"></a>
## Q206. How do you configure an Azure Storage Account as a Terraform backend?

### 🔹 Definition
Configure the **`azurerm` backend** to store state in an **Azure Storage blob container** — the standard remote backend for Azure, giving shared, locked, encrypted, versioned state.

### 🔹 How (steps)
1. **Pre-create** (bootstrap) the backend infra: a **resource group**, a **storage account** (with **blob versioning** + encryption), and a **blob container** for state.
2. **Configure the backend** in Terraform:
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstateprod"
    container_name       = "tfstate"
    key                  = "prod/network.tfstate"   # the blob path/name
  }
}
```
3. **Authenticate** — the backend authenticates via Azure CLI, a service principal, **managed identity**, or **`use_azuread_auth = true`** (Entra, no storage key — preferred).
4. **`terraform init`** → initializes the backend (migrating any existing local state).

### 🔹 Best practices
- **Separate `key`** (state blob) per environment/component (`prod/network`, `dev/app`) — state isolation (Q220).
- **Entra auth (`use_azuread_auth`)** over the storage account key.
- **Blob versioning** on (recovery — Q256), **encryption (CMK)**, **private endpoint**, **RBAC**, **locking** (native via blob lease — Q207).

> 💡 **Use the azurerm backend pointing at a resource group + storage account + container + a key (the state blob path); authenticate with Entra (use_azuread_auth) not the storage key; enable versioning, encryption, and a private endpoint.** One key per environment/component for isolation.

### 🔹 One-line interview answer
> *"I pre-create the backend infrastructure — a resource group, a storage account with blob versioning and encryption, and a container for state — then configure the azurerm backend block with the resource group, storage account, container, and a key that's the state blob's path, using a distinct key per environment and component for state isolation. I authenticate with Entra via use_azuread_auth rather than the storage account key, so there's no key to leak, and run terraform init to initialize and migrate state. I enable blob versioning for recovery, customer-managed-key encryption, a private endpoint, and RBAC, and locking comes natively from the blob lease."*

---

<a id="q207"></a>
## Q207. How does Terraform state locking work with the AzureRM backend?

### 🔹 Definition
**State locking** prevents **concurrent operations** from corrupting the state. With the **azurerm backend**, Terraform uses the **state blob's native lease** — it acquires a **blob lease** on the state file during a `plan`/`apply`, so only **one operation can write at a time**.

### 🔹 How it works
1. On `apply` (or `plan` that writes), Terraform **acquires a lease** on the state blob.
2. A **second concurrent** operation **can't acquire the lease** → it **waits or fails** with a **"state blob is already locked"** error (showing who holds it).
3. When the first operation finishes, the lease is **released** → the next can proceed.

### 🔹 Key points
- **Built-in** to the azurerm backend — **no separate lock table needed** (unlike AWS S3's old DynamoDB requirement; this is native via the blob lease).
- `-lock-timeout=5m` to **wait** instead of fail.
- **Never** `-lock=false` in prod (that's how corruption happens).
- `terraform force-unlock <id>` to clear a **stale** lock (only when sure no apply is running — Q209).

> 💡 **The azurerm backend locks state via the state blob's native lease — one operation writes at a time; a concurrent one waits or errors with 'blob is already locked'.** No separate lock table (unlike AWS/DynamoDB); use -lock-timeout to wait, never -lock=false in prod.

> 💡 **AWS→Azure bridge:** Unlike AWS (S3 + a DynamoDB lock table, though newer TF has S3 native locking), the **azurerm backend locks natively via the blob lease** — nothing extra to provision.

### 🔹 One-line interview answer
> *"With the azurerm backend, locking is native — Terraform acquires a lease on the state blob during a plan or apply, so only one operation can write at a time. A second concurrent operation can't get the lease and either waits or fails with a 'state blob is already locked' error that names who holds it, and the lease releases when the first finishes. It's built in, so unlike AWS where you traditionally needed a DynamoDB lock table, there's nothing extra to provision. I use lock-timeout to wait rather than fail, never disable locking in production, and only force-unlock a genuinely stale lock when I'm sure no apply is running."*

---

<a id="q208"></a>
## Q208. How do you prevent two engineers from modifying the same state simultaneously?

### 🔹 Definition
Prevent **concurrent applies** corrupting state using **state locking** (Q207) plus **process discipline** (running applies through CI, not laptops).

### 🔹 How
1. **Remote backend with locking** (azurerm blob lease) — the first `apply` **locks** the state; the second **waits/fails** until it's released (Q207). This is the core safeguard.
2. **Run applies only in CI/CD** — a single, **serialized** pipeline is the one path that applies, so engineers don't race from their machines.
3. **`-lock-timeout`** — let a second run **wait** for the lock rather than fail.
4. **State isolation** — separate state per environment/component (Q220) reduces contention.
5. **Never `-lock=false`** in prod.

> 💡 **State locking (native blob lease in the azurerm backend) makes the second concurrent apply wait or fail — and running applies only through a single CI/CD pipeline serializes them so engineers never race.** Add lock-timeout to wait; never disable locking.

### 🔹 Production example
State is in an azurerm backend (locking on). Only the **CI/CD pipeline** runs `apply` (engineers run `plan` locally but not `apply`), so applies are serialized. If two pipeline runs overlap, the lock makes the second **wait** (`-lock-timeout=10m`). No corruption.

### 🔹 One-line interview answer
> *"State locking is the core safeguard — with the azurerm backend the first apply takes a lease on the state blob and a second concurrent apply waits or fails until it's released, so they can't corrupt each other. On top of that I run applies only through a single CI/CD pipeline rather than from laptops, which serializes them so engineers never race — they run plan locally but the pipeline is the one path that applies. I use lock-timeout so a second run waits instead of failing, isolate state per environment to reduce contention, and never disable locking in production."*

---

<a id="q209"></a>
## Q209. What happens if an engineer force-unlocks a state file while another apply is running?

### 🔹 Definition
`terraform force-unlock <lock-id>` **manually releases** the state lock. If you do this **while another apply is genuinely running**, you remove the protection — allowing a **second apply to run concurrently**, which can cause **state corruption and infrastructure inconsistency**.

### 🔹 What can go wrong
1. Apply A holds the lock and is **mid-write** to state/real infra.
2. You **force-unlock** → the lock is gone.
3. Apply B starts, reads **stale state**, and **both write** concurrently → **race condition**:
   - **Corrupted state** (interleaved writes, lost updates).
   - **Duplicate or conflicting resource operations** (both try to create/modify the same resource).
   - **Drift** between state and reality.
4. Recovery may require **restoring a previous state version** (Q256) and reconciling.

### 🔹 When force-unlock IS appropriate
- Only for a **stale lock** — an apply that **crashed/was killed** and left the lock behind (no process actually running). Confirm **no apply is in progress** first, and use the **exact lock ID**.

> 💡 **force-unlock while an apply is actually running removes the protection → concurrent applies → state corruption, conflicting operations, and drift.** Only force-unlock a genuinely stale lock from a crashed run, after confirming nothing is running; otherwise restore a prior state version to recover.

### 🔹 One-line interview answer
> *"Force-unlock manually releases the state lock, so doing it while another apply is genuinely running removes the protection and lets a second apply run concurrently. That causes a race: both read and write state and real infrastructure at once, leading to corrupted state from interleaved writes, conflicting or duplicate resource operations, and drift between state and reality — and recovery often means restoring a previous state version and reconciling. Force-unlock is only appropriate for a stale lock left by a crashed or killed apply, after I've confirmed no apply is actually in progress, using the exact lock ID."*

---

<a id="q210"></a>
## Q210. What is terraform refresh, and the modern role of refresh-only planning?

### 🔹 Definition
- **`terraform refresh`** (legacy) — **updates the state** to match the **real infrastructure** (reconciles state with what actually exists), **without changing config or infra**. **Deprecated as a standalone auto-mutating command** because silently rewriting state is risky.
- **Refresh-only planning** (`terraform plan -refresh-only` / `apply -refresh-only`) — the **modern, safe** way: it **shows the drift** between state and reality and lets you **review and approve** updating the state to match — no config changes applied.

### 🔹 The modern role
- Instead of the old `refresh` silently mutating state, you run **`terraform plan -refresh-only`** to **see** what has drifted (manual changes in the portal, etc.), then **`apply -refresh-only`** to **accept** those into state **with review** (Q212).
- Normal `plan`/`apply` **also refresh** automatically before diffing (so you rarely need it explicitly), but `-refresh-only` is for **reconciling state to reality without touching config**.

> 💡 **terraform refresh updates state to match real infra; it's deprecated as a silent auto-command. The modern approach is plan/apply -refresh-only, which shows drift and lets you review and approve syncing state to reality — without applying config changes.** Normal plan/apply refresh automatically anyway.

### 🔹 Production example
Someone changed a resource in the Portal. Instead of `terraform refresh` silently absorbing it, the team runs **`terraform plan -refresh-only`** to **see** the drift, decides whether the manual change should be kept (→ `apply -refresh-only` to record it in state) or reverted (→ normal `apply` to restore config) (Q211/Q257).

### 🔹 One-line interview answer
> *"terraform refresh updates the state to match the real infrastructure without changing config or resources, but it's deprecated as a standalone command because silently rewriting state is risky. The modern approach is refresh-only planning — terraform plan -refresh-only shows me the drift between state and reality, and apply -refresh-only lets me review and approve syncing state to match, without applying any config changes. Normal plan and apply already refresh automatically before diffing, so I rarely refresh explicitly, but refresh-only is the safe, reviewable way to reconcile state with reality after out-of-band changes."*

---

<a id="q211"></a>
## Q211. How does Terraform identify configuration drift?

### 🔹 Definition
**Drift** is when the **real infrastructure differs from the Terraform state/config** — usually from **manual changes** (Portal/CLI) outside Terraform. Terraform identifies it by **refreshing state against reality and diffing**.

### 🔹 How Terraform detects it
1. On **`plan`** (or `plan -refresh-only`), Terraform **queries the real resources** (refresh) and compares their actual attributes to what's recorded in **state**.
2. Any **difference** = drift → shown in the plan (e.g. "this attribute changed outside Terraform").
3. `plan` then shows what it would do to **bring reality back to the config** (revert the drift), or `-refresh-only` shows the drift to **accept into state**.

### 🔹 How you handle it (Q257)
- **Drift was wrong** → `terraform apply` to re-assert the config (revert).
- **Drift should stay** → update the config to match, or `apply -refresh-only` to record it in state.
- **Detect continuously** — scheduled `plan` in CI, **drift detection** (TF Cloud/Enterprise), or Azure Policy/Defender.

> 💡 **Terraform detects drift by refreshing state against real infrastructure and diffing on plan — any attribute that changed outside Terraform shows up.** I then either re-apply to revert it or update the config / refresh-only to accept it, and detect it continuously with scheduled plans.

### 🔹 Production example
A security group rule was added in the Portal. The next **`terraform plan`** refreshed and showed the extra rule as drift (config would remove it). Since it was unauthorized, `apply` reverted it; a **scheduled CI plan** now flags drift automatically, and Portal write access was restricted.

### 🔹 One-line interview answer
> *"Terraform detects drift by refreshing state against the real infrastructure and diffing on plan — it queries each resource's actual attributes, compares them to what's in state, and any difference from an out-of-band change like a Portal edit shows up as drift. The plan then shows what it would do to bring reality back to the config. I handle it by applying to revert if the change was wrong, or updating the config or doing a refresh-only apply to accept it if it should stay. I detect it continuously with a scheduled plan in CI or Terraform Cloud's drift detection, and prevent it by restricting Portal write access."*

---

<a id="q212"></a>
## Q212. What is the difference between terraform plan -refresh-only and a normal plan?

### 🔹 Definition
- **Normal `terraform plan`** — refreshes state, then **diffs against your config** → shows changes needed to make **reality match the config** (it will propose reverting drift and applying config changes).
- **`terraform plan -refresh-only`** — only **diffs state against reality** → shows **drift** and proposes updating **state to match reality** — it does **NOT** propose any config-driven changes.

| | **Normal plan** | **-refresh-only plan** |
|---|---|---|
| Compares | Config ↔ real infra (via state) | **State ↔ real infra only** |
| Proposes | Changes to make infra match **config** | Updating **state** to match **reality** |
| Config changes | Yes (applies your config) | **No** (never touches config intent) |
| Use | Deploy/update infra | **See/accept drift** without reverting it |

### 🔹 The distinction
- **Normal plan** says "here's what I'll change to enforce your code" (including reverting drift).
- **Refresh-only** says "here's how reality has drifted from state — do you want state to record that?" (no enforcement of config).

> 💡 **Normal plan diffs config against reality and proposes making infra match the config (reverting drift). Refresh-only diffs state against reality and proposes updating state to match reality — accepting drift, without applying any config changes.**

### 🔹 Production example
After a manual Portal change: **`plan -refresh-only`** shows the drift and lets the team **accept** it into state (if the change was legitimate) **without** Terraform reverting it. A **normal plan** would instead propose **reverting** the manual change to match the config.

### 🔹 One-line interview answer
> *"A normal plan refreshes and then diffs my configuration against reality, proposing whatever changes make the infrastructure match my code — including reverting any drift. A refresh-only plan diffs only the state against reality and proposes updating the state to match what actually exists, accepting drift, without applying any config-driven changes. So normal plan enforces my config and would revert a manual change, while refresh-only just records drift into state without reverting it — which I use when a legitimate out-of-band change should be adopted rather than undone."*

---

<a id="q213"></a>
## Q213. What is the difference between count and for_each?

### 🔹 Definition
Both create multiple instances of a resource, indexed differently:
- **`count`** — creates **N copies indexed by number** (`[0]`, `[1]`, …).
- **`for_each`** — creates copies **indexed by a key** from a **map or set** (stable string keys).

### 🔹 The key difference (and why it matters)
- **`count`** ties instances to **position** — removing a middle item **shifts all later indexes**, so Terraform **destroys/recreates** resources it shouldn't.
- **`for_each`** ties instances to **stable keys** — adding/removing one affects **only that one**.

| | **count** | **for_each** |
|---|---|---|
| Index by | Number (position) | Map/set **key** (stable) |
| Remove middle item | Shifts indexes → **churn** | Only that item removed |
| Best for | Fixed N identical copies; on/off toggle | Named/distinct items that change over time |

> 💡 **count indexes by number (position-tied — removing a middle item shifts and recreates later ones); for_each indexes by a stable map/set key (add/remove affects only that one).** Use for_each for named things that change; count for a fixed number of identical copies or `count = var.enabled ? 1 : 0`.

> 💡 This is **identical to the AWS Terraform question** — same engine.

### 🔹 Production example
Creating resource groups for `["app", "data", "shared"]`: with **`count`**, removing "data" shifts "shared" and recreates it; with **`for_each`** keyed by name, removing "data" touches only "data". So `for_each` for named sets, `count` for "give me 3 identical things" or an enable toggle.

### 🔹 One-line interview answer
> *"count creates N copies indexed by number, so instances are tied to position — removing a middle element shifts every later index and Terraform destroys and recreates resources it shouldn't. for_each creates copies indexed by a stable key from a map or set, so adding or removing one only affects that one. I use for_each for anything named or that changes over time, like resources per environment or per name, and count only for a fixed number of identical copies or a simple enable toggle with count equals var.enabled ternary. It's the same behavior across clouds."*

---

<a id="q214"></a>
## Q214. When do you use for_each with maps versus sets?

### 🔹 Definition
`for_each` accepts a **map** or a **set of strings** — choose based on whether each instance needs **just a key** or **a key plus associated values**.

### 🔹 Map vs set
| Use a **set of strings** when… | Use a **map** when… |
|---|---|
| Each instance only needs its **key/name** | Each instance needs a **key + per-item attributes** |
| e.g. `toset(["app","data","shared"])` → RGs by name | e.g. a map of name → `{location, sku}` → configure each differently |
| `each.key` = `each.value` (same) | `each.key` = the key, `each.value` = the object of attributes |

```hcl
# Set: just names
resource "azurerm_resource_group" "rg" {
  for_each = toset(["app", "data", "shared"])
  name     = "rg-${each.key}"
  location = "eastus"
}

# Map: name → attributes
variable "vms" { type = map(object({ size = string, zone = string })) }
resource "azurerm_linux_virtual_machine" "vm" {
  for_each = var.vms
  name     = each.key
  size     = each.value.size          # per-item config
  zone     = each.value.zone
}
```

> 💡 **Use a set of strings when each instance only needs its name (each.key = each.value); use a map when each instance needs per-item attributes (each.key is the name, each.value is the object of settings).** Map = keyed items with distinct config.

### 🔹 One-line interview answer
> *"for_each takes either a map or a set of strings. I use a set of strings when each instance only needs a key or name — like creating resource groups named app, data, and shared — where each.key and each.value are the same. I use a map when each instance needs a key plus its own attributes — like a map of VM name to an object of size and zone — so each.key is the name and each.value is the object I use to configure each one differently. So: set for name-only, map for keyed items with distinct per-item configuration."*

---

<a id="q215"></a>
## Q215. Explain depends_on and Terraform's implicit dependencies.

### 🔹 Definition
Terraform builds a **dependency graph** to order resource operations. Dependencies come two ways:
- **Implicit** — when one resource **references another's attribute** (`subnet_id = azurerm_subnet.x.id`), Terraform **automatically** knows x must exist first.
- **Explicit (`depends_on`)** — a **manual** ordering you declare when there's a real dependency but **no attribute reference** for Terraform to infer it.

### 🔹 How it works
- Terraform parses all references → builds a **DAG** → creates independent resources **in parallel**, dependent ones **in order**; destroys in reverse.
- **Prefer implicit** (via references) — automatic and accurate.
- **`depends_on`** only for **hidden** dependencies — e.g. an app needs a role assignment to exist first but doesn't reference it.

> 💡 **Implicit dependencies come automatically from referencing another resource's attribute; depends_on is a manual override for a real dependency Terraform can't infer from references.** Prefer implicit; use depends_on only for hidden ordering.

> 💡 Same as the AWS Terraform question — identical engine.

### 🔹 Production example
A VM references `azurerm_subnet.app.id` → **implicit** dependency (subnet built first, automatically). But the VM also needs a **role assignment** to exist before it's useful, and doesn't reference it → add `depends_on = [azurerm_role_assignment.vm]` so Terraform orders it.

### 🔹 One-line interview answer
> *"Terraform builds a dependency graph to order operations. Most dependencies are implicit — when a resource references another's attribute, like a VM using a subnet's ID, Terraform automatically knows the subnet must come first. depends_on is a manual override for a real dependency that has no attribute reference for Terraform to infer, like a resource needing a role assignment to exist first without referencing it. Terraform creates independent resources in parallel and dependent ones in order, destroying in reverse. I rely on implicit dependencies and only reach for depends_on for hidden ordering."*

---

<a id="q216"></a>
## Q216. What is the difference between local-exec, remote-exec and native Terraform resources?

### 🔹 Definition
- **Native Terraform resources** — managed objects provisioned via the **provider API** (`azurerm_*`), fully tracked in state, idempotent. **The preferred way.**
- **`local-exec` provisioner** — runs a **command on the machine running Terraform** (the CI agent/laptop) after a resource is created.
- **`remote-exec` provisioner** — runs a **command on the created remote resource** (e.g. SSH/WinRM into a VM) after creation.

| | **Native resource** | **local-exec** | **remote-exec** |
|---|---|---|---|
| Runs via | Provider API | Local machine (Terraform host) | The remote resource (SSH/WinRM) |
| State-tracked / idempotent | **Yes** | No (runs as a side effect) | No |
| Use | Everything possible | A local script after create (last resort) | Config inside a VM (last resort) |

### 🔹 The guidance
- **Prefer native resources** — declarative, idempotent, tracked. Provisioners are an **escape hatch of last resort** (HashiCorp's own guidance): they're **not idempotent**, run only on create/destroy, and break the declarative model.
- For VM config, prefer **cloud-init / VM extensions** (Q25) over `remote-exec`; for local actions, prefer a **native resource or a data source**.

> 💡 **Native resources (via the provider API) are declarative, idempotent, and state-tracked — always prefer them. local-exec runs a command on the Terraform host; remote-exec runs one on the created resource — both are non-idempotent last-resort provisioners.** Use cloud-init/extensions instead of remote-exec.

### 🔹 One-line interview answer
> *"Native Terraform resources are managed objects provisioned through the provider API, fully tracked in state, declarative, and idempotent — the preferred way to do everything possible. local-exec is a provisioner that runs a command on the machine running Terraform, and remote-exec runs a command on the created resource over SSH or WinRM. Both provisioners are non-idempotent escape hatches that run only on create or destroy and break the declarative model, so HashiCorp and I treat them as a last resort. For configuring a VM I use cloud-init or a VM extension instead of remote-exec, and for local actions a native resource or data source."*

---

<a id="q217"></a>
## Q217. What is the difference between null_resource and terraform_data?

### 🔹 Definition
Both are **resources that do nothing on their own** but act as a **hook for provisioners or to trigger actions on input changes**:
- **`null_resource`** (older) — a placeholder resource (from the `null` provider) with `triggers` + provisioners; needs the **external `null` provider**.
- **`terraform_data`** (newer, TF 1.4+) — a **built-in** replacement for `null_resource` — same purpose (triggers, provisioners, storing a value) but **no external provider** needed and can **store data** via `input`/`output`.

| | **null_resource** | **terraform_data** |
|---|---|---|
| Provider | External `null` provider | **Built-in** (no provider) |
| Purpose | Trigger provisioners / actions on `triggers` change | Same + **store a value** (`input`→`output`) |
| Status | Older | **Modern replacement** |

### 🔹 When used
- As a **trigger** to re-run a provisioner when an input changes (`triggers`/`triggers_replace`).
- To **store/pass a value** through state (`terraform_data` with `input`).
- **Prefer `terraform_data`** now — no extra provider, built-in.

> 💡 **Both are do-nothing resources used as hooks for provisioners or to trigger on input changes. terraform_data is the modern, built-in replacement for null_resource — no external provider, and it can also store a value.** Use terraform_data on TF 1.4+.

### 🔹 One-line interview answer
> *"Both are resources that don't create infrastructure themselves but act as a hook — to run provisioners or trigger an action when an input changes via triggers. null_resource is the older one and needs the external null provider. terraform_data, introduced in Terraform 1.4, is the built-in replacement — same purpose with no external provider, and it can also store a value through its input and output. So I use terraform_data now for triggering provisioners or passing a value through state, and reserve null_resource for older codebases."*

---

<a id="q218"></a>
## Q218. How do you handle sensitive variables and Terraform outputs?

### 🔹 Definition
Protect secrets so they're **not exposed in plan/apply output, logs, or state (as far as possible)** — using **`sensitive = true`**, secure variable sources, and keeping real secrets in **Key Vault**.

### 🔹 How
| Mechanism | What it does |
|---|---|
| **`sensitive = true`** on a variable | Redacts it in `plan`/`apply` CLI output (shows `(sensitive)`) |
| **`sensitive = true`** on an output | Redacts it from output display (and warns if exposed) |
| **Secure variable sources** | Pass secrets via **env vars (`TF_VAR_x`)**, a **vault/Key Vault data source**, or CI secret store — **not** committed tfvars |
| **Key Vault data source** | `data.azurerm_key_vault_secret` to pull a secret at plan time (still lands in state — see caveat) |
| **Don't commit secrets** | No secrets in `.tfvars` in Git |
| **Protect state** | Encrypt + lock down the backend (Q204) — since secrets still land in **state** |

### 🔹 The caveat
- `sensitive = true` **only redacts CLI output** — the value **still goes into state in plaintext** (Q203/Q204). So the real protection is **securing state** (encryption/RBAC) and, best of all, **not putting secrets through Terraform** — have the app fetch from **Key Vault via managed identity** at runtime instead.

> 💡 **Mark sensitive variables and outputs `sensitive = true` to redact them from CLI output, source secrets from env vars or Key Vault not committed tfvars, and secure the state backend — because sensitive still lands in state in plaintext.** Best practice: keep real secrets out of Terraform; fetch them at runtime from Key Vault with managed identity.

### 🔹 One-line interview answer
> *"I mark sensitive variables and outputs with sensitive = true, which redacts them from plan and apply output so they don't print or leak into logs. I source secrets securely — through environment variables like TF_VAR, a Key Vault data source, or the CI secret store — never committed tfvars in Git. The important caveat is that sensitive only redacts CLI output; the value still lands in state in plaintext, so the real protection is securing the state backend with encryption and RBAC. Best of all, I keep genuine secrets out of Terraform entirely and have the application fetch them at runtime from Key Vault via managed identity."*

---

<a id="q219"></a>
## Q219. What is the difference between terraform.tfvars, environment variables and variable defaults?

### 🔹 Definition
Three ways to supply variable values, with a **precedence order**:
- **Variable `default`** — a fallback value in the `variable` block; used if nothing else sets it. **Lowest priority.**
- **`terraform.tfvars` / `*.auto.tfvars`** — a file of variable values (auto-loaded); the common way to set per-environment values.
- **Environment variables (`TF_VAR_name`)** — set a variable via the environment; good for **secrets/CI**.

### 🔹 Precedence (highest wins)
1. **`-var` / `-var-file`** on the CLI (explicit) — highest.
2. **`*.auto.tfvars`** (alphabetical), then **`terraform.tfvars`**.
3. **Environment variables** (`TF_VAR_x`).
4. **Variable `default`** — lowest.

(Exact ordering: CLI `-var`/`-var-file` > `.auto.tfvars`/`terraform.tfvars` > `TF_VAR_` env > default.)

| Source | Use | Priority |
|---|---|---|
| `default` | Fallback | Lowest |
| `TF_VAR_x` env | **Secrets, CI injection** | Low-mid |
| `terraform.tfvars` | Per-env config values | Mid |
| `-var` / `-var-file` | Explicit per-run | Highest |

> 💡 **default = fallback in the variable block (lowest); terraform.tfvars = a file of values (auto-loaded, for per-env config); TF_VAR_ env vars = supply values via environment (good for secrets/CI). Precedence: CLI -var/-var-file > tfvars > env > default.**

### 🔹 Production example
`default` for optional knobs; **`prod.tfvars`** for environment sizing (`-var-file=prod.tfvars`); **`TF_VAR_db_password`** env var injected by the CI secret store for the secret — so config is in tfvars, secrets in env, sensible defaults as fallback.

### 🔹 One-line interview answer
> *"A variable default is the fallback in the variable block, used if nothing else sets the value — lowest priority. terraform.tfvars, and auto.tfvars files, are value files that Terraform auto-loads, the usual way to set per-environment config. TF_VAR-prefixed environment variables supply values through the environment, which I use for secrets and CI injection. The precedence, highest first, is CLI -var or -var-file, then the tfvars files, then TF_VAR env vars, then the default. So I keep config in tfvars, secrets in env vars from the CI secret store, and sensible defaults as fallback."*

---

<a id="q220"></a>
## Q220. How do you manage input variables across Dev, QA and Production?

### 🔹 Definition
Keep the **same Terraform code** but supply **per-environment values and isolated state** — so dev/QA/prod differ only in inputs, not logic.

### 🔹 The approaches
| Approach | How |
|---|---|
| **Per-env tfvars files** | `dev.tfvars`, `qa.tfvars`, `prod.tfvars` → `-var-file=prod.tfvars`; same code, different values |
| **Directory per env + shared modules** | `environments/{dev,qa,prod}` each calling shared **modules**, each with its own **backend (state key)** and tfvars |
| **Workspaces** | `terraform workspace` switches state; same config — simpler but same backend (easier to mis-target) |
| **TF Enterprise variable sets** | Per-workspace variables / variable sets (Q240) |

### 🔹 Best practice
- **Shared modules + thin per-env configs** with **separate state per environment** (different backend `key`) — so a dev apply **physically can't** touch prod (Q206).
- **Secrets per env** via env vars/Key Vault, not committed.

> 💡 **Same code, per-environment tfvars + isolated state per environment (separate backend key, or directory-per-env calling shared modules). Prefer separate state over workspaces for strong prod isolation.** Secrets per env via env/Key Vault.

> 💡 **AWS→Azure bridge:** Same pattern you used in AWS — shared modules + per-env tfvars + isolated state.

### 🔹 Production example
`modules/` (reusable) + `environments/{dev,qa,prod}` each with its own `backend.tf` (distinct state key `prod/app.tfstate`) and `prod.tfvars` (prod = larger SKUs, multi-AZ). The module code is identical; only inputs and state differ. CI picks the env folder/tfvars.

### 🔹 One-line interview answer
> *"I keep the code in shared modules and make each environment a thin caller with its own tfvars and, crucially, its own isolated state through a separate backend key — so a dev apply physically can't touch prod. Dev, QA, and prod differ only in input values like SKU sizes and multi-AZ, passed via per-environment tfvars files or directory-per-environment configs. Workspaces are an option but share a backend and are easier to mis-target, so I prefer separate state for strong prod isolation. Secrets come per environment from env vars or Key Vault, never committed. It's the same pattern I used in AWS."*

---

<a id="q221"></a>
## Q221. What are provider aliases, and how can they manage multiple Azure subscriptions?

### 🔹 Definition
A **provider alias** lets you configure **multiple instances of the same provider** in one Terraform config — each pointing at a **different subscription (or tenant)** — and choose which one a resource/module uses. This is how one config deploys across **multiple Azure subscriptions**.

### 🔹 How
```hcl
# Default provider → subscription A
provider "azurerm" {
  features {}
  subscription_id = var.sub_a
}
# Aliased provider → subscription B
provider "azurerm" {
  alias           = "subB"
  features {}
  subscription_id = var.sub_b
}

resource "azurerm_resource_group" "b" {
  provider = azurerm.subB     # created in subscription B
  name     = "rg-b"
  location = "eastus"
}
```
- For **modules**, pass providers explicitly: `providers = { azurerm = azurerm.subB }`.
- Each aliased provider can authenticate with its own **subscription/tenant** (and identity).

> 💡 **A provider alias is a second configured instance of the azurerm provider pointing at a different subscription or tenant; set provider = azurerm.<alias> on a resource, or pass providers into a module, to deploy across multiple subscriptions from one config.**

> 💡 Same concept as AWS provider aliases (your AWS Q70) — multi-account/region.

### 🔹 Production example
A single config deploys a shared resource in the **connectivity subscription** (default provider) and app resources in the **workload subscription** (aliased `azurerm.workload`) — e.g. a private DNS zone in connectivity linked to a VNet in the workload sub — all in one apply, across two subscriptions.

### 🔹 One-line interview answer
> *"A provider alias is a second configured instance of the same provider — I define an azurerm provider block with an alias pointing at a different subscription or tenant, then set provider = azurerm.alias on a resource, or pass the providers into a module explicitly. That's how one Terraform config deploys across multiple Azure subscriptions in a single apply — for example a shared resource in the connectivity subscription and app resources in the workload subscription — each aliased provider authenticating to its own subscription. It's the same concept as AWS provider aliases for multi-account and multi-region."*

---

<a id="q222"></a>
## Q222. How do you identify all variables and outputs declared inside Terraform modules?

### 🔹 Definition
Discover a module's **interface** — its input **variables** and **outputs** — programmatically rather than reading the HCL by hand, especially across many modules.

### 🔹 How
| Tool | What it gives |
|---|---|
| **`terraform-docs`** | Generates a **table/markdown/JSON** of every input and output per module — the standard answer |
| **`terraform output -json`** | The actual output values of a state (post-apply) |
| **`terraform show -json`** / providers schema | Machine-readable config/state for scripting |
| **Simple parse** | grep/`hcl2json` over `variable`/`output` blocks for a quick list |

```bash
terraform-docs markdown table ./modules/network    # inputs + outputs table
terraform-docs json ./modules/network              # JSON for tooling
```

### 🔹 Best practice
- Run **`terraform-docs`** in CI to **auto-generate a README** per module (inputs/outputs table) — so the interface is always documented; loop it over all modules for a catalog.

> 💡 **Use terraform-docs to generate a table or JSON of every input variable and output per module (and auto-generate module READMEs in CI); terraform output -json for actual output values.** It's the standard way to surface a module's interface without reading HCL.

> 💡 Same as your AWS Q63 — identical tooling.

### 🔹 One-line interview answer
> *"I use terraform-docs — point it at a module and it outputs a table or JSON of every input variable and output, which I run in CI to auto-generate a README per module so the interface is always documented, and loop it over all modules for a catalog. For actual output values of a deployed state I use terraform output -json, and for deeper programmatic needs terraform show -json. So nobody has to read the HCL to know a module's inputs and outputs — it's the same tooling I used on AWS."*

---

<a id="q223"></a>
## Q223. How do you share outputs between Terraform modules?

### 🔹 Definition
Pass values between modules two ways, depending on whether they're in the **same configuration** or **separate states**:
- **Same config** — a module's **`output`** is referenced as **`module.<name>.<output>`** and passed as an **input** to another module.
- **Separate states/configs** — use the **`terraform_remote_state`** data source to **read another config's outputs** from its state.

### 🔹 How each works
**Same configuration:**
```hcl
module "network" { source = "./modules/network" ... }   # outputs subnet_id
module "app" {
  source    = "./modules/app"
  subnet_id = module.network.subnet_id    # consume the output
}
```
**Across configurations (separate state):**
```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"
  config  = { resource_group_name=..., storage_account_name=..., container_name=..., key="network.tfstate" }
}
# use data.terraform_remote_state.network.outputs.subnet_id
```

> 💡 **Within one config, reference module outputs as module.name.output and pass them as inputs. Across separate states, use the terraform_remote_state data source to read another configuration's outputs.** Mark shared outputs as outputs explicitly.

### 🔹 Production example
A **network** module outputs `subnet_id`/`vnet_id`; the **app** module consumes `module.network.subnet_id`. Separately, the **app state** reads the **network state's** outputs via `terraform_remote_state` (since network and app are managed as **separate states** for isolation — Q220).

### 🔹 One-line interview answer
> *"Within one configuration, a module declares an output and the parent references it as module.name.output and passes it as an input to another module — like a network module outputting a subnet ID that the app module consumes. Across separate configurations or states, I use the terraform_remote_state data source to read another config's outputs from its backend — for example the app state reading the network state's subnet and VNet IDs. I keep network and app as separate states for isolation, so remote state is how they share values."*

---

<a id="q224"></a>
## Q224. What are moved blocks, and when would you use them?

### 🔹 Definition
A **`moved` block** declares that a resource's **address changed** (renamed, or moved into/between modules) so Terraform treats it as the **same resource** and **updates its address in state** — **instead of destroying the old and creating a new one**.

### 🔹 How it works
```hcl
moved {
  from = azurerm_storage_account.old
  to   = module.storage.azurerm_storage_account.this
}
```
- `terraform plan` then shows a **move** (address change), **not** destroy + create.
- It's **declarative** (in code, reviewable in a PR) — the modern alternative to the imperative `terraform state mv`.

### 🔹 When to use it
- **Renaming** a resource.
- **Moving a resource into a module** (or between modules) during refactoring.
- **Restructuring** config without recreating infrastructure — critical for **stateful resources** (DBs, storage) where recreation = data loss/downtime (Q262).

> 💡 **A moved block declares a resource's address changed (rename or move into/between modules) so Terraform updates state instead of destroy+recreate — declarative and reviewable, the modern alternative to terraform state mv.** Essential when refactoring stateful resources.

> 💡 Same as your AWS Q69.

### 🔹 Production example
Refactoring `azurerm_storage_account.main` into a new `storage` module: a **`moved` block** makes `plan` show a clean **move**, so `apply` just updates the state address — the storage account keeps running, no recreation. Without it, Terraform would destroy and recreate it (data loss).

### 🔹 One-line interview answer
> *"A moved block declares that a resource's address changed — because I renamed it or moved it into or between modules — so Terraform treats it as the same resource and just updates its address in state, instead of destroying the old one and creating a new one. It's declarative and reviewable in a PR, the modern alternative to the imperative terraform state mv. I use it whenever I refactor configuration — renaming or modularizing — especially for stateful resources like databases or storage where recreation would mean data loss, so plan shows a clean move rather than a destroy and create."*

---

<a id="q225"></a>
## Q225. How do you implement lifecycle rules: prevent_destroy, ignore_changes and create_before_destroy?

### 🔹 Definition
The **`lifecycle`** meta-argument block customizes how Terraform treats a resource's create/update/destroy behavior:
| Rule | What it does |
|---|---|
| **`prevent_destroy`** | **Blocks destroy** of the resource — `apply`/`destroy` **errors** if it would be deleted. A safety guard for critical/stateful resources |
| **`ignore_changes`** | Terraform **ignores changes** to specified attributes (doesn't revert them) — for values changed outside TF that you accept |
| **`create_before_destroy`** | On replacement, **create the new resource first, then destroy the old** — avoids a downtime gap |

### 🔹 How each is used
```hcl
resource "azurerm_mssql_database" "db" {
  # ...
  lifecycle {
    prevent_destroy       = true                 # never let TF delete the prod DB
    ignore_changes        = [tags["last-scanned"]]  # ignore an externally-updated tag
    create_before_destroy = true                 # replace without a downtime gap
  }
}
```
- **`prevent_destroy`** — on **prod databases/storage** so an accidental plan can't delete them (Q259).
- **`ignore_changes`** — when something **outside Terraform** legitimately changes an attribute (e.g. an autoscaler sets instance count, a tag set by policy) and you don't want TF reverting it.
- **`create_before_destroy`** — for resources that must be **replaced** without downtime (new up before old down).

> 💡 **lifecycle: prevent_destroy blocks deletion (guard critical/stateful resources), ignore_changes stops Terraform reverting externally-managed attributes, create_before_destroy makes a replacement build the new resource before destroying the old (no downtime gap).**

### 🔹 Production example
A prod SQL database has **`prevent_destroy = true`** (so a bad plan can't delete it — Q259), **`ignore_changes`** on a tag that a compliance system updates, and a load-balanced VM uses **`create_before_destroy`** so replacements come up before the old is removed — no downtime.

### 🔹 One-line interview answer
> *"The lifecycle block customizes create, update, and destroy behavior. prevent_destroy blocks deletion — Terraform errors if a plan would destroy that resource — which I put on critical stateful resources like production databases and storage so an accidental change can't delete them. ignore_changes tells Terraform to ignore changes to specific attributes, so it won't revert something legitimately managed outside Terraform, like an autoscaler-set count or a policy-set tag. And create_before_destroy makes a replacement create the new resource before destroying the old one, avoiding a downtime gap. So prevent_destroy guards, ignore_changes tolerates external changes, and create_before_destroy replaces without downtime."*

---
