# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 12: Terraform Troubleshooting, Migration and Production

> **⭐ High-priority section (26 questions).** The real-world Terraform skills: state surgery (import/mv/rm), taint/replace, debugging failed applies, backend recovery, large-state performance, module versioning, and production-grade patterns.
> **Format per question:** Definition → Explanation → Example → Flowchart (where useful) → One-line interview answer.
> 💡 This is where your AWS production experience shines — the commands and failure modes are **identical**; only the azurerm resources and the Azure Storage backend differ.

---

## 📑 Table of Contents — Section 12

- [Q253. How do you import existing Azure resources into Terraform state?](#q253)
- [Q254. What is the import block, and how does it differ from terraform import?](#q254)
- [Q255. How do you remove a resource from state without destroying it?](#q255)
- [Q256. How do you recover from a corrupted or lost state file?](#q256)
- [Q257. How do you handle configuration drift in production?](#q257)
- [Q258. What is the difference between terraform taint and terraform apply -replace?](#q258)
- [Q259. How do you safely destroy resources and protect critical ones?](#q259)
- [Q260. An apply failed halfway — how do you recover a partially-applied state?](#q260)
- [Q261. How do you debug Terraform with TF_LOG and provider logs?](#q261)
- [Q262. How do you refactor resources into modules without recreating them?](#q262)
- [Q263. How do you manage Terraform and provider version constraints?](#q263)
- [Q264. What is the dependency lock file, and how do you manage it?](#q264)
- [Q265. How do you handle large state files and improve plan/apply performance?](#q265)
- [Q266. What is the -target flag, and why should it be used sparingly?](#q266)
- [Q267. How do you manage secrets in Terraform with Azure Key Vault?](#q267)
- [Q268. How do you structure a Terraform repository for multiple environments and teams?](#q268)
- [Q269. How do you test Terraform code (validate, fmt, tflint, checkov, terraform test)?](#q269)
- [Q270. How do you implement a Terraform CI/CD pipeline with plan approval?](#q270)
- [Q271. How do you handle provider authentication in CI/CD securely?](#q271)
- [Q272. What are common causes of 'resource already exists' errors and how do you fix them?](#q272)
- [Q273. How do you handle a resource that must be replaced without downtime?](#q273)
- [Q274. How do you roll back a bad Terraform change?](#q274)
- [Q275. How do you migrate resources between state files or workspaces?](#q275)
- [Q276. How do you handle count/for_each changes that cause unwanted resource recreation?](#q276)
- [Q277. How do you upgrade the azurerm provider across a major version safely?](#q277)
- [Q278. Walk through diagnosing a Terraform apply that is stuck or extremely slow.](#q278)

---

<a id="q253"></a>
## Q253. How do you import existing Azure resources into Terraform state?

### 🔹 Definition
**Importing** brings a resource that **already exists in Azure** (created manually or by another tool) **under Terraform management** by recording it in **state** — so Terraform stops treating it as "not mine" and starts managing it. Import **does not create** anything; it **maps** existing infra → a config address.

### 🔹 Two ways
- **`terraform import <address> <azure-resource-id>`** (CLI, imperative) — one resource at a time.
- **`import {}` block** (TF 1.5+, declarative) — in config, reviewable, plan-driven (Q254).

### 🔹 The workflow (CLI)
1. **Write the resource block** in config (matching the existing resource).
2. **Import:** `terraform import azurerm_storage_account.main /subscriptions/<id>/resourceGroups/rg/providers/Microsoft.Storage/storageAccounts/stname` → state now references it.
3. **`terraform plan`** → ideally **no changes**; if it shows diffs, **adjust your config** to match the real resource's attributes until plan is clean.
4. Repeat for dependencies; commit.

### 🔹 Key points
- You need the **full Azure resource ID** (from Portal/CLI: `az resource show --ids`).
- Import **only writes state** — the **config must be written by you** (CLI import doesn't generate it; the import block can generate config — Q254).
- Goal: a **clean plan** after import (config matches reality).

> 💡 **Import maps an existing Azure resource into state (it doesn't create anything) via terraform import <address> <resource-id> or an import block; you write the matching config, then plan until it shows no changes.** You need the full Azure resource ID.

### 🔹 Production example
A storage account was created manually in an incident. To manage it in Terraform: write the `azurerm_storage_account` block, `terraform import` it with its resource ID, then iterate on the config until `plan` is clean — now it's version-controlled and governed.

### 🔹 One-line interview answer
> *"Importing brings an already-existing Azure resource under Terraform management by recording it in state — it doesn't create anything, it maps existing infrastructure to a config address. I write the matching resource block, then either run terraform import with the resource's address and its full Azure resource ID, or use a declarative import block. Then I run plan, which should show no changes — if it shows diffs, I adjust my config to match the real resource's attributes until the plan is clean. The CLI import only writes state, so I write the config myself, and the goal is a clean plan proving config matches reality."*

---

<a id="q254"></a>
## Q254. What is the import block, and how does it differ from terraform import?

### 🔹 Definition
The **`import {}` block** (Terraform **1.5+**) is the **declarative, config-driven** way to import — you declare the import **in your configuration**, and `plan`/`apply` perform it. It differs from the **imperative `terraform import` CLI command**, which runs **outside** the plan and only writes state.

### 🔹 How it works
```hcl
import {
  to = azurerm_storage_account.main
  id = "/subscriptions/.../storageAccounts/stname"
}
# with the matching resource block (or let TF generate config)
resource "azurerm_storage_account" "main" { ... }
```
- `terraform plan -generate-config-out=gen.tf` can **auto-generate** the resource config from the real resource — then you refine it.
- `terraform apply` performs the import as **part of the run**.

### 🔹 Import block vs CLI import
| | **`import` block** | **`terraform import` CLI** |
|---|---|---|
| Style | **Declarative** (in config) | Imperative (one-off command) |
| Reviewable | **Yes** (in a PR, planned) | No (runs out-of-band) |
| Config generation | **Yes** (`-generate-config-out`) | No (you write config manually) |
| Bulk | Multiple blocks in one apply | One at a time |
| Since | TF 1.5 | Always |

> 💡 **The import block (TF 1.5+) is declarative config-driven import — reviewable in a PR, planned, can auto-generate config, supports bulk — whereas terraform import is an imperative one-off CLI command that runs outside the plan and only writes state.** Prefer the block on modern Terraform.

### 🔹 One-line interview answer
> *"The import block, from Terraform 1.5, is the declarative way to import — I declare the import in config with a to address and the resource id, and plan and apply perform it as part of the run. It differs from the imperative terraform import CLI command, which runs out-of-band and only writes state. The block is reviewable in a PR, it's planned so I see exactly what will happen, I can auto-generate the resource config with generate-config-out and then refine it, and I can bulk-import several resources in one apply. So on modern Terraform I prefer the import block; the CLI command is the older one-at-a-time approach where I write all the config by hand."*

---

<a id="q255"></a>
## Q255. How do you remove a resource from state without destroying it?

### 🔹 Definition
Use **`terraform state rm <address>`** — it **removes the resource from Terraform's state** so Terraform **forgets** it, but the **real Azure resource keeps running**. Terraform no longer manages it (won't update or destroy it).

### 🔹 When you'd do this
- **Hand off** a resource to another team/state (remove here, import there — Q275).
- **Stop managing** something via Terraform (keep it, but outside IaC).
- **Fix state** after a resource was deleted out-of-band or imported wrongly.
- Before a **refactor/migration** where the resource moves states.

### 🔹 How
```bash
terraform state rm azurerm_storage_account.old
# → removed from state; the storage account still exists in Azure
terraform plan   # Terraform now sees it as "not managed" (won't touch it)
```
- ⚠️ After `state rm`, a `plan` with the block **still present** would try to **create a new one** (Terraform thinks it doesn't exist) — so also **remove the config block** (or you intended to re-import elsewhere).

> 💡 **terraform state rm removes a resource from state so Terraform forgets it while the real Azure resource keeps running — for handing off, un-managing, or fixing state. Remove the config block too, or Terraform will try to recreate it on the next plan.**

### 🔹 One-line interview answer
> *"I use terraform state rm with the resource address — it removes the resource from state so Terraform forgets it, but the real Azure resource keeps running untouched; Terraform just no longer manages it. I do this to hand a resource off to another team's state, to stop managing something via IaC while keeping it, or to fix state after an out-of-band change. The important follow-up is that after state rm, if the config block is still there, the next plan thinks the resource doesn't exist and tries to create a new one — so I also remove the config block, unless I'm re-importing it into another state as part of a migration."*

---

<a id="q256"></a>
## Q256. How do you recover from a corrupted or lost state file?

### 🔹 Definition
Recover using **backups and versioning** of the state — restore a **previous good version** — and, if none exists, **rebuild state** by **importing** resources. Prevention (versioned remote backend) is most of the answer.

### 🔹 Recovery options (best → worst)
| Situation | Recovery |
|---|---|
| **Remote backend with versioning** (Azure Storage blob versioning) | **Restore the previous blob version** — the primary, clean recovery |
| **Terraform backups** | Terraform writes `terraform.tfstate.backup`; restore it |
| **HCP/TFE** | Roll back to a **prior state version** in the UI (Q247) |
| **No backup at all** | **Rebuild**: write config + **import** every resource (Q253) — slow but recovers management |

### 🔹 The steps (versioned backend)
1. **Stop all applies** (lock/communicate) to avoid making it worse.
2. **Identify** the last good state version (Azure Storage blob **versioning** / soft delete).
3. **Restore** that version as the current state blob.
4. **`terraform plan`** → verify **no unexpected changes** (state matches reality).
5. Investigate the **root cause** (bad force-unlock, concurrent apply — Q209).

### 🔹 Prevention (the real answer)
- **Remote backend + blob versioning + soft delete** (Azure Storage), **locking**, **RBAC**, **no manual edits**, **CI-only applies** — so corruption is recoverable and rare.

> 💡 **Restore a previous good version from the versioned remote backend (Azure Storage blob versioning) or Terraform's .backup, or roll back a state version in HCP; if there's no backup, rebuild state by importing every resource. Prevent it with a versioned, locked remote backend and CI-only applies.**

### 🔹 One-line interview answer
> *"The clean recovery is to restore a previous good version, which is why I keep state in a remote backend with blob versioning and soft delete. I stop all applies first to avoid making it worse, identify the last good state version, restore it as the current blob, then run plan to verify it matches reality with no unexpected changes, and investigate the root cause like a bad force-unlock or concurrent apply. Terraform also writes a tfstate.backup locally, and HCP lets me roll back a state version in the UI. If there were genuinely no backup, I'd rebuild state by writing config and importing every resource — slow but it recovers management. Mostly, though, this is a prevention story: versioned, locked remote backend with CI-only applies."*

---

<a id="q257"></a>
## Q257. How do you handle configuration drift in production?

### 🔹 Definition
Handle drift (real infra diverging from state/config — Q211) by **detecting** it, **deciding** whether the change should stay or be reverted, and **reconciling** — plus **preventing** future drift.

### 🔹 The handling flow
```
Detect drift (scheduled plan / HCP health assessment / refresh-only)
        ↓
Investigate: who/what changed it, and should it stay?
        ↓
┌─ Unauthorized/wrong ──→ terraform apply (revert to config)
├─ Legitimate, keep ────→ update config to match (codify it) OR apply -refresh-only (record in state)
└─ Emergency fix ───────→ codify it in config ASAP so IaC stays source of truth
        ↓
Prevent: restrict Portal write access, enforce change via PR, continuous drift detection
```

### 🔹 Key practices
- **Detect continuously** — scheduled `terraform plan` in CI, or **HCP drift detection** (Q247).
- **Decide deliberately** — not all drift is bad (an emergency hotfix may be legitimate → **codify it**, don't just revert).
- **Reconcile** — revert via `apply`, or adopt via config update / `apply -refresh-only` (Q212).
- **Prevent** — lock down **manual access** (RBAC/PIM), require changes via **PR + pipeline**, use **deny Azure Policy** to block config changes.

> 💡 **Detect drift continuously (scheduled plan / HCP health checks), decide whether it should stay — revert unauthorized changes with apply, codify legitimate ones into config or apply -refresh-only — and prevent it by restricting manual Portal access and forcing changes through PR + pipeline.**

### 🔹 Production example
Scheduled nightly `terraform plan` flags that an NSG rule was added in the Portal. It was an unauthorized change → `apply` reverts it; Portal write access is then restricted via **PIM** so changes must go through the pipeline. A separate, legitimate emergency scale-up is instead **codified** into the config so Terraform stays the source of truth.

### 🔹 One-line interview answer
> *"I handle drift in three steps — detect, decide, reconcile — plus prevent. I detect continuously with a scheduled terraform plan in CI or HCP's drift detection rather than waiting for the next change. Then I decide deliberately, because not all drift is bad: an unauthorized or wrong change I revert with apply to re-assert the config, but a legitimate emergency hotfix I codify into the config so IaC stays the source of truth, or record with apply -refresh-only. And I prevent recurrence by locking down manual Portal write access with RBAC and PIM, requiring changes through PR and pipeline, and using deny Azure Policies. So drift becomes visible, decided, and reconciled, not silently accumulating."*

---

<a id="q258"></a>
## Q258. What is the difference between terraform taint and terraform apply -replace?

### 🔹 Definition
Both force a resource to be **destroyed and recreated** on the next apply:
- **`terraform taint <address>`** (legacy, **deprecated**) — **marks** a resource as tainted in state; the **next apply** replaces it. Mutates state immediately, no plan preview.
- **`terraform apply -replace=<address>`** (modern) — tells **this plan/apply** to replace that resource — **shown in the plan**, no separate state mutation step.

### 🔹 Why `-replace` is preferred
| | `taint` (deprecated) | `-replace` (modern) |
|---|---|---|
| How | Marks state now, apply later | Replacement is part of the plan/apply |
| Preview | No (you don't see it until apply) | **Yes (in the plan)** |
| State mutation | Immediate side effect | None separate |
| Status | **Deprecated** | **Recommended** |

- `-replace` is **safer** — you **see** the replacement in `terraform plan -replace=...` **before** applying, and there's no lingering state side effect.

### 🔹 When you'd replace
- A resource is in a **bad/corrupt runtime state** (not a config issue) — e.g. a VM that needs rebuilding, a resource that drifted internally — and you want Terraform to **recreate** it cleanly.

> 💡 **Both force destroy-and-recreate, but terraform taint is deprecated — it mutates state immediately with no preview. Use terraform apply -replace=<address> (or plan -replace), which makes the replacement part of the plan so you see it before applying, with no separate state side effect.**

### 🔹 One-line interview answer
> *"Both force a resource to be destroyed and recreated on the next apply. terraform taint is the legacy, now-deprecated way — it immediately marks the resource tainted in state and the next apply replaces it, but you don't see it in a plan first. terraform apply -replace, with the resource address, is the modern approach: the replacement is part of this plan and apply, so I can run plan -replace to see exactly what will be destroyed and recreated before committing, with no separate state mutation. So I use -replace — it's safer and previewable — when a resource is in a bad runtime state and I want Terraform to rebuild it cleanly, rather than taint."*

---

<a id="q259"></a>
## Q259. How do you safely destroy resources and protect critical ones?

### 🔹 Definition
Destroy safely by **scoping** what's destroyed, **reviewing the plan**, and **protecting critical/stateful resources** with guards (`prevent_destroy`, state isolation, backups) so an accidental `destroy` can't wipe production data.

### 🔹 Safe-destroy practices
| Practice | How |
|---|---|
| **`prevent_destroy`** | `lifecycle { prevent_destroy = true }` on prod DBs/storage → destroy **errors out** (Q225) |
| **Review `terraform plan -destroy`** | **Always** preview exactly what will be destroyed before `destroy` |
| **State isolation** | Separate state per env/component → `destroy` in dev **can't** touch prod (Q268) |
| **`-target` for scope** | Destroy only a specific resource, not everything (sparingly — Q266) |
| **Azure resource locks** | `CanNotDelete` locks on critical resources (defense beyond Terraform) |
| **Backups** | DB/storage backups + state versioning before any destroy |
| **RBAC / approvals** | Only pipeline + approval can run destroy in prod |

### 🔹 The flow
```
terraform plan -destroy       # review EXACTLY what dies
   ↓ (critical resources guarded by prevent_destroy + Azure locks)
approval (prod)
   ↓
terraform destroy  (scoped, from pipeline)
```

> 💡 **Guard critical/stateful resources with lifecycle prevent_destroy and Azure CanNotDelete locks, isolate state per environment so a dev destroy can't reach prod, always review terraform plan -destroy, scope with -target when needed, keep backups, and gate prod destroys behind RBAC + approval.**

### 🔹 Production example
Prod SQL DB + storage have **`prevent_destroy = true`** and **CanNotDelete** locks. Dev and prod are **separate states**, so tearing down a dev environment can't affect prod. Any destroy runs from the **pipeline** after reviewing `plan -destroy` and an **approval**; backups + state versioning exist as the safety net.

### 🔹 One-line interview answer
> *"I scope it, review it, and guard the critical resources. Critical stateful resources like production databases and storage get lifecycle prevent_destroy, so a destroy errors out rather than deleting them, plus Azure CanNotDelete locks as defense beyond Terraform. I isolate state per environment so tearing down dev physically can't touch prod. Before any destroy I review terraform plan -destroy to see exactly what will be removed, scope it with -target when I only mean one resource, and keep database backups and state versioning as a safety net. And in production, destroy only runs from the pipeline behind RBAC and an approval — never ad hoc from a laptop."*

---

<a id="q260"></a>
## Q260. An apply failed halfway — how do you recover a partially-applied state?

### 🔹 Definition
A **partial apply** happens when `apply` creates some resources then **fails** on a later one (API error, timeout, dependency). Terraform **records what it did** in state, so recovery is about **reconciling state with reality** and **re-running** — not starting over.

### 🔹 Recovery flow
```
1. Read the error → which resource failed and why
2. terraform plan → see current state vs config (what's done, what's left)
3. Fix the root cause (quota, perms, dependency, bad config)
4. terraform apply → completes the remaining resources (Terraform is idempotent)
5. If state is inconsistent with reality → reconcile (import / state rm / refresh)
```

### 🔹 Key points
- **Terraform persists state incrementally** — resources created before the failure are **already in state**, so a **re-apply continues** from where it stopped (it won't recreate what succeeded). This is the normal, safe path.
- **If a resource was created in Azure but NOT recorded** (rare — crash before state write) → `plan` wants to **create it again** and you may hit "already exists" (Q272) → **import** it, then continue.
- **If a resource is half-created/bad** → `-replace` it (Q258).
- **Check the lock** — a crashed apply may leave a **stale lock** → `force-unlock` only if truly nothing is running (Q209).
- Never blindly `destroy` to "clean up" prod.

> 💡 **Terraform persists state incrementally, so read the error, fix the root cause, and re-apply — it continues from where it failed without recreating what succeeded. Reconcile edge cases: import a resource created-but-not-recorded, -replace a half-created one, and clear a stale lock if the apply crashed.**

### 🔹 One-line interview answer
> *"Terraform persists state incrementally, so a half-finished apply isn't a disaster — the resources created before the failure are already in state. I read the error to see which resource failed and why, run plan to see what's done and what's left, fix the root cause — a quota, permission, dependency, or config issue — and re-apply, which continues from where it stopped without recreating what succeeded, because Terraform is idempotent. The edge cases I reconcile: if a resource was created in Azure but a crash prevented it being recorded, plan tries to recreate it and I hit 'already exists', so I import it; if one is half-created and bad, I -replace it; and if the apply crashed it may have left a stale lock to force-unlock carefully. I never just destroy to clean up prod."*

---

<a id="q261"></a>
## Q261. How do you debug Terraform with TF_LOG and provider logs?

### 🔹 Definition
**`TF_LOG`** is an environment variable that enables **detailed Terraform + provider logging** — including the **API requests/responses** the provider makes to Azure — so you can see **exactly** what Terraform is doing and where it fails.

### 🔹 How to use it
| Setting | Effect |
|---|---|
| `TF_LOG=TRACE` | Most verbose (everything) |
| `TF_LOG=DEBUG` | Detailed (common for debugging) |
| `TF_LOG=INFO` / `WARN` / `ERROR` | Less verbose |
| `TF_LOG_PATH=tf.log` | **Write logs to a file** |
| `TF_LOG_PROVIDER=DEBUG` | Provider-only logs (just the azurerm API calls) |

```bash
export TF_LOG=DEBUG
export TF_LOG_PATH=./terraform-debug.log
terraform apply
# inspect the Azure API requests/responses, auth, retries in the log
```

### 🔹 What it reveals
- The **actual Azure API calls** (method, URL, body) + **responses/errors** — e.g. a **403** (perms), **429** (throttling), **409** (conflict), auth token issues, retry behavior.
- **Where** in the graph it hangs/fails.

### 🔹 When
- A **cryptic provider error**, an apply that **hangs**, **auth** problems, or suspected **API throttling** — `TF_LOG=DEBUG` + `TF_LOG_PATH` shows the raw interaction. **Turn it off** afterward (verbose + may log sensitive data).

> 💡 **Set TF_LOG (TRACE/DEBUG) and TF_LOG_PATH to capture detailed logs including the raw Azure API requests, responses, auth, and retries — revealing 403/429/409 errors and where a run hangs. Use TF_LOG_PROVIDER for provider-only logs; turn it off afterward as it's verbose and may expose secrets.**

### 🔹 One-line interview answer
> *"I set the TF_LOG environment variable — DEBUG or TRACE for the most detail — and TF_LOG_PATH to write it to a file, then re-run the command. That captures the raw Azure API requests and responses the azurerm provider makes — the method, URL, status, and body — so I can see exactly where and why it fails: a 403 for permissions, a 429 for throttling, a 409 conflict, an auth token problem, or where the graph hangs. TF_LOG_PROVIDER narrows it to just the provider's API calls. I use it for cryptic provider errors, hangs, or auth issues, and I always turn it off afterward because it's very verbose and can log sensitive data."*

---

<a id="q262"></a>
## Q262. How do you refactor resources into modules without recreating them?

### 🔹 Definition
Use **`moved` blocks** (Q224) — declare that each resource's **address changed** (from the root into the module's new address) so Terraform **updates state addresses** instead of **destroy + recreate**.

### 🔹 How
1. **Create the module** and move the resource definitions into it.
2. Add **`moved` blocks** mapping old → new addresses:
```hcl
moved {
  from = azurerm_storage_account.main
  to   = module.storage.azurerm_storage_account.this
}
```
3. **`terraform plan`** → shows **moves** (address changes), **not** destroy/create.
4. **`terraform apply`** → state addresses updated; **no resource recreated**.

### 🔹 Alternatives / notes
- **`moved` blocks** are the modern, **declarative, PR-reviewable** way — preferred.
- **`terraform state mv`** is the older **imperative** CLI equivalent (one at a time, no PR trail).
- **Critical for stateful resources** (DBs/storage) — recreation = **data loss/downtime** (Q224/Q273).
- Verify the **plan shows moves only** before applying.

> 💡 **Add moved blocks mapping each resource's old root address to its new module address, so plan shows moves — not destroy/create — and apply just updates state addresses with no recreation. It's the declarative, reviewable alternative to terraform state mv, essential for stateful resources.**

### 🔹 One-line interview answer
> *"I use moved blocks. When I refactor resources into a module, their addresses change from the root to the module's address, and without telling Terraform it would destroy the old and create new ones — catastrophic for a stateful resource like a database. So I add a moved block for each, mapping the old address to the new module address, run plan, and confirm it shows moves rather than destroy-and-create, then apply, which just updates the state addresses with nothing recreated. Moved blocks are declarative and reviewable in a PR, which I prefer over the older imperative terraform state mv command, and I always verify the plan is moves-only before applying."*

---

<a id="q263"></a>
## Q263. How do you manage Terraform and provider version constraints?

### 🔹 Definition
Pin **which versions** of Terraform and providers a config uses, via **`required_version`** (Terraform core) and **`required_providers`** (each provider), so builds are **reproducible** and upgrades are **deliberate**.

### 🔹 How
```hcl
terraform {
  required_version = ">= 1.6, < 2.0"       # Terraform core
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.100"                   # allow 3.100.x, not 4.x
    }
  }
}
```
### 🔹 Constraint operators
| Operator | Meaning |
|---|---|
| `= 3.100.0` | Exact |
| `>= 3.100` | Minimum |
| `~> 3.100` | **Pessimistic** — allow patch within 3.100.x (≥3.100, <3.101... actually <3.(100+1) depending) |
| `~> 3.0` | Allow 3.x, not 4.x |
| `>= 3.1, < 4.0` | Range |

### 🔹 Best practices
- **`~>`** (pessimistic) to get **patches/minors safely** but **block major** (breaking) versions.
- The **`.terraform.lock.hcl`** lock file pins the **exact** resolved version + hashes (Q264) — commit it.
- Upgrade **deliberately** (`init -upgrade`), test, review the **provider changelog** for a major bump (Q277).

> 💡 **Use required_version for Terraform core and required_providers with version constraints for each provider; prefer ~> (pessimistic) to allow safe patches/minors but block breaking majors, and commit the .terraform.lock.hcl lock file for exact reproducible versions.** Upgrade deliberately.

### 🔹 One-line interview answer
> *"I pin versions in the terraform block — required_version for Terraform core and required_providers with a version constraint for each provider like azurerm. I prefer the pessimistic operator, tilde-greater-than, so I get safe patches and minor updates automatically but block a breaking major version — for example tilde-greater-than 3.100 allows 3.100.x but not 3.101 or 4.x. On top of that, the .terraform.lock.hcl lock file records the exact resolved version and hashes, and I commit it so every environment and CI run uses identical providers. Upgrades are then deliberate — I bump the constraint, run init -upgrade, review the provider changelog especially for a major version, and test before rolling out."*

---

<a id="q264"></a>
## Q264. What is the dependency lock file, and how do you manage it?

### 🔹 Definition
**`.terraform.lock.hcl`** is Terraform's **dependency lock file** — it records the **exact provider versions and their checksums (hashes)** that `init` resolved, so **every run uses identical providers**. It locks **providers** (not modules).

### 🔹 How it works
- Created/updated by **`terraform init`**; records each provider's **resolved version** + **hashes** for multiple platforms.
- On later `init`, Terraform **uses the locked versions** (within your constraints) and **verifies checksums** — ensuring **reproducibility** + **integrity** (detects a tampered provider).
- **Commit it to Git** — so CI, teammates, and prod all get the **same** providers.

### 🔹 Managing it
| Action | Command |
|---|---|
| Update to newest allowed versions | `terraform init -upgrade` |
| Add hashes for more platforms (e.g. Linux CI from a Mac) | `terraform providers lock -platform=linux_amd64 ...` |
| Review changes | It's in the PR diff — review version bumps |

> 💡 **.terraform.lock.hcl records the exact provider versions and checksums init resolved, so every run uses identical, verified providers — reproducibility and integrity. Commit it; update with init -upgrade; add multi-platform hashes with terraform providers lock for CI.** It locks providers, not modules.

### 🔹 Production example
A Mac dev commits the lock file but CI runs on **Linux** → add Linux hashes with `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64`, so both get verified providers and CI doesn't fail on a missing hash.

### 🔹 One-line interview answer
> *"The .terraform.lock.hcl dependency lock file records the exact provider versions and their checksums that terraform init resolved, so every subsequent run uses identical providers and verifies their integrity against the recorded hashes. I commit it to Git so my teammates, CI, and production all get the same providers — that's the reproducibility guarantee. I update it deliberately with terraform init -upgrade when I want newer versions within my constraints, and because hashes are platform-specific I add multi-platform hashes with terraform providers lock when, say, I develop on a Mac but CI runs on Linux. It locks providers, not modules, and version bumps show up in the PR diff for review."*

---

<a id="q265"></a>
## Q265. How do you handle large state files and improve plan/apply performance?

### 🔹 Definition
A **large monolithic state** makes `plan`/`apply` **slow** (Terraform refreshes every resource) and **risky** (one state, big blast radius). The fix is **splitting state** + a few **performance flags**.

### 🔹 Strategies
| Strategy | How it helps |
|---|---|
| **Split state** (most important) | Break one giant config into **multiple smaller states** by layer/component (network, data, app) — each plans fast, smaller blast radius |
| **`-target`** (temporary) | Limit an operation to specific resources (sparingly — Q266) |
| **`-refresh=false`** / `-refresh-only` | Skip the (slow) refresh when you know state is current |
| **`-parallelism=N`** | Tune concurrent operations (default 10) |
| **Reduce data sources** | Excess `data` lookups add API calls each plan |
| **Remote backend** close to runners | Reduce latency |
| **Clean state** | Remove orphaned/unneeded resources |

### 🔹 The real fix
- **State splitting** by lifecycle/ownership (separate root modules/workspaces, shared via `terraform_remote_state`/`tfe_outputs`) — Q232/Q268. A huge single state is the root problem; smaller states plan in seconds and limit risk.

> 💡 **Split a large monolithic state into smaller per-layer states (network/data/app) — the main fix: faster plans, smaller blast radius — and tune with -refresh=false when safe, -parallelism, fewer data sources, and -target sparingly. Share values across states via remote state.**

### 🔹 Production example
A single state with 800 resources took many minutes per plan. Splitting into **network / shared-services / per-app** states (linked via `terraform_remote_state`) cut each plan to seconds and meant an app change couldn't risk the network — faster **and** safer.

### 🔹 One-line interview answer
> *"The main fix is splitting the state. A large monolithic state is slow because Terraform refreshes every resource each plan, and it's risky because one state has a huge blast radius. So I break the config into multiple smaller states by layer and ownership — network, shared services, per-app — each of which plans in seconds and limits risk, and I share values between them with terraform_remote_state or tfe_outputs. On top of that I tune performance: skip the refresh with -refresh=false when I know state is current, adjust -parallelism, cut unnecessary data-source lookups, and use -target only sparingly. I once took an 800-resource state from minutes-per-plan down to seconds this way, and it was safer too."*

---

<a id="q266"></a>
## Q266. What is the -target flag, and why should it be used sparingly?

### 🔹 Definition
**`-target=<address>`** limits a `plan`/`apply` to **only the specified resource(s)** (and their dependencies) — Terraform operates on **just that subset** instead of the whole config.

### 🔹 Why it exists / legitimate uses
- **Recovery / debugging** — apply just one resource to get past a specific failure.
- **Breaking a dependency cycle** during a tricky refactor.
- **Targeted fix** in an emergency.

### 🔹 Why use it sparingly
| Risk | Why |
|---|---|
| **Partial/inconsistent state** | You apply part of the config → state no longer reflects the **full** desired config |
| **Hidden drift** | Untargeted resources aren't reconciled → silent divergence |
| **Masks real problems** | Using `-target` to "make it work" hides a config/dependency issue you should fix |
| **Not for routine use** | HashiCorp explicitly says it's for **exceptional** situations |

- After using `-target`, always run a **full `plan`/`apply`** to **reconverge** the whole config.

> 💡 **-target limits plan/apply to specific resources plus their dependencies — legitimate for recovery, debugging, or breaking a cycle, but use sparingly: it creates partial/inconsistent state and can mask real problems. Always follow with a full plan/apply to reconverge.**

### 🔹 One-line interview answer
> *"The -target flag limits a plan or apply to just the specified resources and their dependencies, rather than the whole config. It's legitimate for recovery — applying one resource to get past a specific failure — for breaking a dependency cycle during a refactor, or for an emergency targeted fix. But I use it sparingly because it produces partial, inconsistent state: the rest of the config isn't reconciled, so drift can hide silently, and leaning on it to 'make things work' masks a real config or dependency problem I should fix properly. HashiCorp flags it as exceptional-use only, so whenever I do use it, I follow up with a full plan and apply to reconverge the entire configuration."*

---

<a id="q267"></a>
## Q267. How do you manage secrets in Terraform with Azure Key Vault?

### 🔹 Definition
Keep secrets **out of Terraform code and state as much as possible** by sourcing them from **Azure Key Vault** — either **referenced at runtime by the app** (best) or **read via a Key Vault data source** at plan time (with the caveat it lands in state).

### 🔹 The patterns (best → acceptable)
| Pattern | How | Secret in state? |
|---|---|---|
| **App reads KV at runtime** (best) | Terraform provisions KV + grants the app a **managed identity**; the app fetches the secret itself at runtime | **No** |
| **KV reference (App Service/AKS)** | Config points to a KV **reference**; platform resolves it | No |
| **Data source at plan time** | `data.azurerm_key_vault_secret` reads it for use in another resource | **Yes (plaintext)** ⚠️ |
| **Generate + store** | Terraform generates a secret (e.g. random_password) and **writes it to KV** | Yes (in state) ⚠️ |

### 🔹 Key practices
- **Never hardcode** secrets or commit them in tfvars.
- Prefer the app fetching from KV via **managed identity** (Q182) so Terraform never handles the secret.
- If you must read via **data source**, remember it's in **state** → **secure the backend** (Q204) and mark outputs **sensitive** (Q218).
- Terraform **manages the Key Vault + access (RBAC/policies)** as infra; the **secret values** ideally live and stay in KV.

> 💡 **Keep secrets out of Terraform: have the app fetch from Key Vault at runtime via managed identity (Terraform only provisions KV + access) — so no secret in state. A Key Vault data source works but lands the secret in state in plaintext, so secure the backend and mark outputs sensitive.**

### 🔹 One-line interview answer
> *"My goal is to keep secrets out of Terraform code and state. The best pattern is that Terraform provisions the Key Vault and grants the application a managed identity with access, and the app fetches the secret itself at runtime — so Terraform never touches the secret value and it's never in state; App Service and AKS can also use Key Vault references the platform resolves. If I genuinely need a secret at plan time, I read it with the azurerm_key_vault_secret data source, but the caveat is it then lands in state in plaintext, so I secure the backend with encryption and RBAC and mark any output sensitive. I never hardcode secrets or commit them in tfvars — Terraform manages the vault and access policies, and the secret values live and stay in Key Vault."*

---

<a id="q268"></a>
## Q268. How do you structure a Terraform repository for multiple environments and teams?

### 🔹 Definition
Structure for **reusable modules + thin per-environment configs + isolated state + clear ownership** — so code is DRY, environments are safely separated, and teams own their areas.

### 🔹 A proven layout
```
repo/
├── modules/                    # reusable, versioned building blocks
│   ├── network/
│   ├── storage/
│   └── aks/
├── environments/               # thin per-env configs (call modules)
│   ├── dev/      (backend.tf → dev state, dev.tfvars)
│   ├── qa/
│   └── prod/     (backend.tf → prod state, prod.tfvars)
└── .github|azure-pipelines/    # CI/CD
```
### 🔹 Principles
| Principle | Why |
|---|---|
| **Shared modules** | DRY — same code across envs; versioned (private registry — Q240) |
| **Thin env configs** | Each env = module calls + its own **tfvars** + **backend (separate state key)** |
| **Isolated state per env** | Dev apply **can't** touch prod (Q220/Q259) |
| **Split by layer/component** | network / platform / app as separate states (blast radius, Q265) |
| **Team ownership** | **CODEOWNERS** / separate repos or dirs per team; RBAC on state |
| **Promotion** | Same module version promoted dev→qa→prod via tfvars/pipeline |

### 🔹 Variations
- **Directory-per-env** (above) — explicit, strong isolation (common for prod).
- **Workspaces** — one config, many states — simpler but weaker isolation.
- **TFE/HCP** — workspaces per env/component + projects for team RBAC (Q246).

> 💡 **Reusable versioned modules + thin per-environment configs (each with its own tfvars and separate backend/state) + state split by layer, with CODEOWNERS/RBAC for team ownership and promotion of the same module version dev→qa→prod. Directory-per-env for strong prod isolation.**

### 🔹 One-line interview answer
> *"I separate reusable modules from thin per-environment configs. A modules folder holds versioned building blocks — network, storage, AKS — and an environments folder has a thin config per environment that just calls those modules with its own tfvars and, crucially, its own backend pointing at a separate state, so a dev apply physically can't touch prod. I split state by layer too — network, platform, app — to limit blast radius. Team ownership comes from CODEOWNERS or separate directories and RBAC on each state. And I promote the same module version from dev to QA to prod through tfvars and the pipeline, so environments differ only in inputs, not code. I prefer directory-per-environment over workspaces for strong production isolation, and in HCP that maps to workspaces per component with projects for team RBAC."*

---

<a id="q269"></a>
## Q269. How do you test Terraform code (validate, fmt, tflint, checkov, terraform test)?

### 🔹 Definition
A **layered testing/quality pipeline** for Terraform — from formatting and syntax up to policy scanning and real functional tests:
| Tool | Checks |
|---|---|
| **`terraform fmt -check`** | **Formatting** / style consistency |
| **`terraform validate`** | **Syntax + internal consistency** (types, refs) — offline |
| **`tflint`** | **Linting** — provider-specific best practices, deprecated syntax, invalid instance types, naming |
| **`checkov` / `tfsec` / `trivy`** | **Security/compliance scanning** — misconfigs (public storage, open NSG, no encryption) |
| **`terraform test`** (1.6+) | **Native functional tests** — apply in a sandbox, assert on outputs/behavior, tear down |
| **`terratest`** (Go) | Heavier **integration tests** — deploy real infra, assert, destroy |

### 🔹 The layered flow (fast → thorough)
```
fmt -check → validate → tflint → checkov/tfsec → terraform test → (terratest)
(seconds, every commit) ──────────────────────→ (minutes, deeper)
```
- **Pre-commit + CI** run fmt/validate/tflint/checkov on **every PR** (fast feedback, policy gate).
- **`terraform test`** validates modules **functionally** (spin up in a test subscription, assert outputs, destroy).

> 💡 **Layer it: fmt -check (format), validate (syntax), tflint (lint/best-practice), checkov or tfsec (security/compliance scan), and terraform test (native functional tests that apply, assert, and tear down) — fast checks on every PR, functional tests for modules.**

### 🔹 One-line interview answer
> *"I test in layers, fast to thorough. terraform fmt -check enforces formatting, terraform validate checks syntax and internal consistency offline, and tflint catches provider-specific best-practice issues like deprecated syntax or invalid SKUs. Then a security scanner — checkov, tfsec, or trivy — flags misconfigurations like public storage, open NSGs, or missing encryption as a policy gate. For functional testing I use terraform test, native since 1.6, which applies the config in a sandbox subscription, asserts on outputs and behavior, and tears it down, with terratest in Go for heavier integration tests. The fast checks — fmt, validate, tflint, checkov — run in pre-commit and on every PR for quick feedback, and the functional tests validate modules before they're published."*

---

<a id="q270"></a>
## Q270. How do you implement a Terraform CI/CD pipeline with plan approval?

### 🔹 Definition
A pipeline that runs the **quality checks, a saved plan, a manual approval gate, then applies the approved plan** — so production changes are **reviewed and exactly what gets applied**.

### 🔹 The pipeline stages
```
1. Validate   : fmt -check, validate, tflint, checkov        (fast quality gate)
2. Plan       : terraform plan -out=tfplan → publish as artifact
3. Review     : post plan summary; MANUAL APPROVAL gate (prod)
4. Apply      : terraform apply tfplan   (exactly the approved plan)
```

### 🔹 Key practices
- **Saved plan** (`-out=tfplan`) → **apply the same artifact** after approval (Q200/Q201) — reviewed == applied.
- **Manual approval** for **prod** (environments/approval gates in Azure DevOps/GitHub Environments); dev may auto-apply.
- **OIDC auth** (no stored secret — Q271/Q245), **remote state + locking**, **separate state per env**.
- **PR integration** — speculative `plan` posted on the PR; apply only on merge.
- **Security scan** gates before plan; **policy (OPA/Sentinel)** on the plan.

### 🔹 Production example (Azure DevOps / GitHub Actions)
PR → `validate + checkov + plan` posted as a **PR check**. On merge to `main` → **Plan** stage saves `tfplan` → **GitHub Environment / Azure DevOps approval** → **Apply** stage runs `apply tfplan` to prod via **OIDC**. Dev stage auto-applies for speed.

> 💡 **Stages: quality gate (fmt/validate/tflint/checkov) → plan -out=tfplan saved as an artifact → manual approval for prod → apply tfplan (the exact approved plan). Use OIDC auth, remote state with locking, per-env state, and PR speculative plans.**

### 🔹 One-line interview answer
> *"My pipeline has four stages. First a quality gate — fmt check, validate, tflint, and a checkov security scan — fails fast on a bad PR. Then a Plan stage runs terraform plan -out=tfplan and publishes that plan as an artifact. Then a manual approval gate for production, using GitHub Environments or Azure DevOps approvals, where a reviewer sees the plan summary. Finally an Apply stage runs terraform apply tfplan — the exact saved plan — so what's applied is precisely what was approved. I authenticate with OIDC so there's no stored secret, use remote state with locking and a separate state per environment, and on PRs I post a speculative plan as a check and only apply on merge. Dev can auto-apply for speed; prod always goes through the approval gate."*

---

<a id="q271"></a>
## Q271. How do you handle provider authentication in CI/CD securely?

### 🔹 Definition
Authenticate the pipeline to Azure **without storing long-lived secrets** — using **OIDC / workload identity federation** (short-lived tokens), falling back to a **managed identity** on self-hosted runners, and only last **a service principal secret** in a secret store.

### 🔹 The options (best → acceptable)
| Method | How | Secret stored? |
|---|---|---|
| **OIDC / workload identity federation** (best) | Pipeline presents a signed OIDC token → Entra **federated credential** → short-lived Azure token (Q188/Q245) | **No** |
| **Managed identity** (self-hosted runner) | Runner VM/container has a managed identity; Terraform uses it | **No** |
| **Service principal + secret** (last resort) | Client ID/secret in the **CI secret store** (e.g. GitHub Secrets, Azure DevOps variable groups/Key Vault) | Yes (minimize) |

### 🔹 Best practices
- **Prefer OIDC** — no secret to leak or rotate; scoped to specific repo/branch/workspace via the **subject claim**.
- **Least-privilege** the identity (only the roles/subscriptions it needs — Q195).
- **Never** hardcode creds in code/tfvars; never echo them in logs.
- If using a secret, store it in the **CI secret store / Key Vault**, rotate it, and scope it.

> 💡 **Use OIDC / workload identity federation so the pipeline gets short-lived Azure tokens with no stored secret — scoped by the subject claim to the repo/branch — or a managed identity on self-hosted runners; only fall back to a service-principal secret in the CI secret store, least-privileged and rotated.**

### 🔹 One-line interview answer
> *"I avoid long-lived secrets. The best method is OIDC — workload identity federation: the pipeline presents a signed OIDC token, an Entra federated credential trusts it and returns a short-lived Azure token scoped by the subject claim to that specific repo and branch, so there's no secret to store, leak, or rotate. On self-hosted runners I can instead use a managed identity on the runner itself. Only as a last resort do I use a service principal with a client secret, kept in the CI secret store or Key Vault, scoped least-privilege and rotated. Whatever the method, the identity gets only the roles and subscriptions it needs, and credentials are never hardcoded in tfvars or echoed in logs."*

---

<a id="q272"></a>
## Q272. What are common causes of 'resource already exists' errors and how do you fix them?

### 🔹 Definition
A **"resource already exists"** (often an Azure **409 Conflict**) error on `apply` means Terraform tried to **create** a resource that **already exists in Azure** but is **not in Terraform's state** — a **state/reality mismatch**.

### 🔹 Common causes
| Cause | Why |
|---|---|
| **Resource created outside Terraform** | Someone made it in the Portal/CLI; Terraform doesn't know → tries to create it | 
| **Resource not imported** | Migrating to IaC without importing existing resources (Q253) |
| **State lost/not updated** | A crash before state write, or a reverted/corrupted state (Q256/Q260) |
| **Name collision** | A globally-unique name (storage account, etc.) already taken by another resource |
| **Duplicate apply / lost state** | Applied, state didn't persist → re-apply tries again |

### 🔹 The fixes
1. **Import** the existing resource into state (`terraform import` / import block — Q253) → Terraform now manages it; re-`plan` clean.
2. If it's a **true name collision** (different resource owns the name) → **rename** your resource.
3. If **state was lost** → **restore** the state version (Q256), then re-apply.
4. Confirm with **`terraform plan`** that it shows **no create** for that resource afterward.

> 💡 **It means Terraform tried to create a resource that already exists in Azure but isn't in state — usually because it was made outside Terraform or never imported. Fix by importing it into state (then plan clean), renaming on a true name collision, or restoring lost state.**

### 🔹 One-line interview answer
> *"That error, usually an Azure 409 conflict, means Terraform tried to create a resource that already exists in Azure but isn't in its state — a state-versus-reality mismatch. The common causes are a resource created manually in the Portal, migrating to IaC without importing existing resources, lost or reverted state after a crash, or a globally-unique name collision. The main fix is to import the existing resource into state so Terraform manages it, then run plan and confirm it no longer wants to create it. If it's a genuine name collision where another resource owns the name, I rename mine; and if state was simply lost, I restore the state version from the versioned backend and re-apply."*

---

<a id="q273"></a>
## Q273. How do you handle a resource that must be replaced without downtime?

### 🔹 Definition
Use **`create_before_destroy`** (Q225) so Terraform **creates the replacement first**, cuts over, **then destroys the old** — eliminating the downtime gap of the default **destroy-then-create** order.

### 🔹 How
```hcl
resource "azurerm_linux_virtual_machine" "app" {
  # ...
  lifecycle {
    create_before_destroy = true
  }
}
```
- Default replacement = **destroy old → create new** (a **gap** with no resource).
- `create_before_destroy` = **create new → (traffic shifts) → destroy old** (no gap).

### 🔹 Important considerations
| Consideration | Note |
|---|---|
| **Unique names/constraints** | New must coexist with old briefly → avoid hard **name clashes** (use name prefixes / let Azure generate) |
| **Behind a load balancer** | New instance joins the LB/VMSS pool before old leaves → seamless |
| **Stateful resources** | Data must be **migrated/replicated** first — `create_before_destroy` alone doesn't move data (prefer not replacing; use `moved`/in-place if possible — Q262) |
| **DNS/endpoints** | Cut over DNS/traffic to the new before removing old |

### 🔹 Broader patterns
- **Blue-green / slots** (App Service deployment slots — Q119) or **VMSS rolling upgrades** for zero-downtime at the platform level — often better than resource replacement.

> 💡 **Set lifecycle create_before_destroy so Terraform builds the new resource and cuts over before destroying the old — no downtime gap. Watch for name clashes (use prefixes), put it behind an LB/VMSS for seamless cutover, and migrate data first for stateful resources; or use slots/rolling upgrades at the platform level.**

### 🔹 One-line interview answer
> *"I set lifecycle create_before_destroy on the resource. By default a replacement destroys the old resource then creates the new one, leaving a downtime gap; create_before_destroy flips that — Terraform builds the new resource, traffic cuts over, then it destroys the old, so there's no gap. The things to watch are name collisions, since the two coexist briefly, so I use name prefixes or let Azure generate names; putting the resource behind a load balancer or VMSS so the new instance joins the pool before the old leaves; and stateful resources, where I must migrate or replicate data first because this doesn't move data. Often the cleaner answer is zero-downtime at the platform level — App Service deployment slots for blue-green, or VMSS rolling upgrades — rather than replacing the resource at all."*

---

<a id="q274"></a>
## Q274. How do you roll back a bad Terraform change?

### 🔹 Definition
"Rolling back" Terraform means **re-applying the previous known-good configuration** (Terraform is declarative — you converge to whatever the code says), combined with **state recovery** if the state was affected and **data backups** for stateful resources.

### 🔹 The rollback approaches
| Situation | Rollback |
|---|---|
| **Bad config applied** | **Revert the Git commit** to the last good config → `plan` → `apply` (converges back) |
| **State corrupted/wrong** | **Restore the previous state version** (Azure blob versioning / HCP state rollback — Q256) |
| **Data loss (stateful)** | **Restore from backup** (DB PITR, storage snapshot) — Terraform can't undo data deletion |
| **Partial/failed apply** | Fix + re-apply or `-replace` (Q260) |

### 🔹 The key reality
- Terraform **has no "undo" button** — you **roll forward to the previous good state** by **reverting the code** and re-applying. So:
  - **Git revert → apply** is the normal rollback (declarative convergence).
  - But **destructive changes** (a dropped DB) **can't** be rolled back by Terraform — that's why **`prevent_destroy`** + **backups** matter (Q259).
- In a **pipeline**, rollback = **re-run with the previous commit/plan** (and the approval gate catches bad changes before they apply — Q270).

> 💡 **Terraform has no undo — you roll back by reverting the config in Git and re-applying to converge to the last good state, restoring a previous state version if state was affected, and restoring from backup for any data loss. Prevention (plan review, prevent_destroy, backups) is key since destructive changes can't be auto-undone.**

### 🔹 One-line interview answer
> *"Terraform has no undo button — it's declarative, so I roll back by reverting the configuration in Git to the last known-good commit and re-applying, which converges the infrastructure back. If the state itself was corrupted, I restore the previous state version from the versioned backend or HCP's state rollback. The critical caveat is data loss: if a bad change dropped a database or deleted storage, Terraform can't bring the data back, so I restore from a backup — point-in-time restore or a snapshot — which is exactly why I guard stateful resources with prevent_destroy and keep backups. In a pipeline, rollback is just re-running with the previous commit or plan, and the plan-approval gate is really what stops most bad changes before they ever apply."*

---

<a id="q275"></a>
## Q275. How do you migrate resources between state files or workspaces?

### 🔹 Definition
Move resources from **one state to another** (e.g. splitting a monolith, re-org by team) using **`terraform state mv`** with the **`-state-out`** option, or the modern **`moved` blocks** across configs — so the resource is **re-homed without destroy/recreate**.

### 🔹 Methods
| Method | How |
|---|---|
| **`terraform state mv -state-out`** | Move a resource's state entry **from source state → target state file** directly |
| **`state rm` + `import`** | **Remove** from source state (resource keeps running — Q255), then **import** into target state (Q253) |
| **`moved` blocks** (same/related config) | Declarative address moves (within/across modules — Q262/Q224) |
| **HCP: move workspaces** | Use state manipulation / the API to re-home between workspaces |

### 🔹 The safe flow (state rm + import — robust across backends)
```
1. Back up BOTH state files (versioning)
2. In SOURCE: terraform state rm <addr>   # forgets it; real resource untouched
3. Remove the resource block from source config
4. In TARGET: write the resource block
5. In TARGET: terraform import <addr> <azure-resource-id>
6. plan BOTH → both show NO changes (clean re-home)
```

### 🔹 Cautions
- **Back up both states** first.
- Verify **both** configs `plan` clean afterward (nothing wants to create/destroy).
- **Stateful resources** — this re-homes **management**, not data; the **real resource keeps running** throughout (no recreation) — which is the whole point.

> 💡 **Re-home resources with terraform state mv -state-out, or the robust state rm (source) + import (target) pattern, or moved blocks for same-config moves — the real resource keeps running, only its management moves. Back up both states and confirm both plan clean.**

### 🔹 One-line interview answer
> *"I move the resource's management between states without recreating it. The most robust, backend-agnostic way is: back up both state files, run terraform state rm in the source state — which makes Terraform forget it while the real Azure resource keeps running — remove its block from the source config, then write the block in the target config and terraform import it there with its resource ID. Then I plan both configs and confirm each shows no changes, proving a clean re-home. There's also terraform state mv with -state-out to move the entry directly, and moved blocks for moves within related configs. The key point is the real resource runs untouched throughout — only its management moves — which is exactly why I do this when splitting a monolithic state or re-organizing by team."*

---

<a id="q276"></a>
## Q276. How do you handle count/for_each changes that cause unwanted resource recreation?

### 🔹 Definition
When you change a **`count`** list or a **`for_each`** collection, Terraform may **recreate resources** because their **addresses change** — especially with `count` (index-based). The fix is **stable keys (`for_each`)** and, when needed, **`moved` blocks** to re-map addresses.

### 🔹 The problem
- **`count`** indexes by **position** (`[0]`, `[1]`...). Removing/inserting a **middle** element **shifts indexes** → Terraform sees `[1]` now holding what was `[2]` → **destroys/recreates** (Q213).
- **`for_each`** indexes by **key**; changing a **key** (not just a value) also re-addresses that instance → recreation of that one.

### 🔹 The fixes
| Fix | How |
|---|---|
| **Prefer `for_each` over `count`** | Stable string keys → add/remove affects only that item, no index shift (Q213) |
| **Stable keys** | Key `for_each` by a **stable identifier** (name), not something that changes |
| **`moved` blocks** | Re-map old address → new address so Terraform **moves**, not recreates (e.g. migrating `count`→`for_each`): `moved { from = aws[0] to = aws["app"] }` |
| **Review the plan** | Always check whether the plan says **move** vs **destroy/create** before applying |

### 🔹 Production example
Migrating a resource from `count` to `for_each`: without help, Terraform would destroy all and recreate keyed. Adding **`moved` blocks** mapping `resource[0] → resource["app"]`, `resource[1] → resource["data"]` makes `plan` show **moves** — **no recreation**.

> 💡 **count's index-based addressing recreates resources when a middle item shifts; prefer for_each with stable keys so add/remove affects only that item, and use moved blocks to re-map addresses (e.g. migrating count→for_each) so the plan shows moves, not destroy/create. Always review the plan.**

### 🔹 One-line interview answer
> *"The root cause is addressing. count indexes by position, so removing or inserting a middle element shifts every later index and Terraform destroys and recreates resources it shouldn't. So my first fix is to prefer for_each with stable string keys — like keying by name — so adding or removing one item only affects that item, with no index shift. When I must change things, or migrate from count to for_each, I add moved blocks that re-map the old address to the new one, which makes the plan show moves instead of destroy-and-create. And I always review the plan to confirm it says move, not recreate, before applying — especially for stateful resources where recreation means data loss."*

---

<a id="q277"></a>
## Q277. How do you upgrade the azurerm provider across a major version safely?

### 🔹 Definition
A **major version** bump (e.g. azurerm **3.x → 4.x**) can include **breaking changes** (renamed/removed attributes, changed defaults, split resources). Upgrade **deliberately and incrementally**, testing in **lower environments** first.

### 🔹 The safe upgrade process
```
1. Read the provider CHANGELOG / upgrade guide for the major version (breaking changes)
2. Update the version constraint (e.g. "~> 4.0"); terraform init -upgrade
3. Run terraform plan in DEV → review carefully for:
   - unexpected destroy/recreate, renamed attributes, new required fields
4. Fix the config for breaking changes (rename attrs, adjust blocks)
5. Apply in DEV → validate; then promote QA → PROD
6. Commit the updated .terraform.lock.hcl
```

### 🔹 Key practices
- **Upgrade one major at a time** (3→4, not 3→5) — don't skip.
- **CHANGELOG / upgrade guide first** — HashiCorp documents breaking changes + migration steps.
- **Plan in dev and scrutinize** — watch for **destroy/recreate** (a renamed resource can look like a replacement — use `moved`/`import` to avoid recreation).
- **Lock file** — commit the new `.terraform.lock.hcl`; add multi-platform hashes (Q264).
- **State backup** before applying.
- Pin with **`~>`** so you control the next bump (Q263).

> 💡 **Read the changelog/upgrade guide, bump the constraint one major at a time, init -upgrade, then plan in DEV and scrutinize for destroy/recreate and renamed/required attributes — fix config, apply dev→qa→prod, and commit the updated lock file. Back up state first; one major at a time.**

### 🔹 One-line interview answer
> *"A major azurerm bump can carry breaking changes — renamed or removed attributes, new required fields, changed defaults — so I upgrade deliberately. First I read the provider changelog and upgrade guide for that major version to know the breaking changes and migration steps. Then I bump the constraint one major at a time, run terraform init -upgrade, and run plan in dev, scrutinizing it for anything unexpected — especially destroy-and-recreate, which a renamed resource can trigger, and where I'd use moved or import to avoid recreation. I fix the config for the breaking changes, apply in dev and validate, then promote through QA to prod, backing up state first and committing the updated lock file. I never skip majors or let it float — I pin with the pessimistic operator so I control when the next bump happens."*

---

<a id="q278"></a>
## Q278. Walk through diagnosing a Terraform apply that is stuck or extremely slow.

### 🔹 "How to answer in the interview"
This is a **structured-troubleshooting** question — they want a **methodical diagnosis**, not one guess. Narrate: **observe → isolate the stage → check the usual culprits → prove it with logs → fix.**

### 🔹 The diagnosis walkthrough
**1. Observe — what exactly is slow/stuck?**
- Which **stage**: init, refresh, plan, or apply? Is it **one resource** hanging or **everything** slow?

**2. Enable detailed logs (the key tool)**
- `TF_LOG=DEBUG TF_LOG_PATH=tf.log` (Q261) → see the **Azure API calls** and where it **blocks/retries**.

**3. Check the usual culprits**
| Symptom | Likely cause | Check/Fix |
|---|---|---|
| **Slow refresh/plan overall** | **Large monolithic state** (refreshes everything) | **Split state** (Q265); `-refresh=false` if safe |
| **Hanging on one resource** | Azure op genuinely slow (VMSS/AKS/DB provisioning), or **waiting on a dependency** | Check that resource's state in the **Portal/Activity log**; some ops just take minutes |
| **Repeated retries in logs** | **API throttling (429)** | Reduce `-parallelism`, back off; logs show 429s |
| **Auth pauses** | Token/identity issues | Logs show auth calls; check creds/OIDC |
| **Stuck acquiring lock** | **State lock** held (another run / stale) | "state locked" msg → wait, or `force-unlock` if stale (Q209) |
| **Network** | Backend/provider latency, private endpoint DNS | Check connectivity to backend/Azure |
| **Provisioners** | `remote-exec`/`local-exec` blocking | Avoid provisioners (Q216); check the script |

**4. Prove it with the logs**
- The `TF_LOG` output shows the **exact API call** it's stuck on, **retry/429** patterns, or the **dependency** it's waiting for.

**5. Fix + prevent**
- Split state, tune parallelism, remove provisioners, fix throttling/auth; for genuinely long Azure ops, that's expected (don't kill it mid-apply — risks partial state, Q260).

> 💡 **Methodically: identify the stage (init/refresh/plan/apply), turn on TF_LOG=DEBUG to see the Azure API calls and where it blocks, then check the usual culprits — large state (split it), API throttling 429 (lower parallelism), a stale state lock, auth pauses, or a genuinely slow Azure op — and prove it with the logs before fixing. Don't kill a running apply (partial state).**

### 🔹 One-line interview answer
> *"I'd be methodical. First observe which stage is slow — init, refresh, plan, or apply — and whether it's one resource hanging or everything slow. Then the key tool: set TF_LOG=DEBUG with TF_LOG_PATH to capture the Azure API calls and see exactly where it blocks or retries. Then I check the usual culprits: overall slow refresh and plan usually means a large monolithic state refreshing everything, which I fix by splitting state or skipping refresh when safe; repeated retries in the logs mean API throttling with 429s, so I lower parallelism; stuck acquiring a lock means a held or stale state lock, which I wait out or force-unlock only if truly stale; auth pauses show as auth calls in the logs; and a single resource hanging is often just a genuinely slow Azure provisioning op like AKS or a database, which I verify in the Portal activity log. I prove the cause with the logs before fixing, and I never kill a running apply because that risks a partial state."*

---
