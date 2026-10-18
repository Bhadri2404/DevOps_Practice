# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 11: Terraform Enterprise and HCP Terraform

> **⭐⭐ Highest-priority section (27 questions).** Terraform Enterprise / HCP Terraform (Terraform Cloud) is **explicitly named in the JD** — workspaces, VCS-driven runs, Sentinel policy-as-code, run tasks, agents, private registry, variable sets, remote state, no-code modules.
> **Format per question:** Definition → Explanation → Example → Flowchart (where useful) → One-line interview answer.
> 💡 **Naming:** *HCP Terraform* is the new name for *Terraform Cloud* (SaaS). *Terraform Enterprise (TFE)* is the **self-hosted** version. They share the same concepts; I'll say "TFE/HCP" where both apply.
> 💡 You already use open-source Terraform + a storage backend + CI/CD. TFE/HCP is that **plus** a managed state/run platform, policy enforcement, and governance on top — the leap is **governance and collaboration**, not the HCL.

---

## 📑 Table of Contents — Section 11

- [Q226. What is HCP Terraform (Terraform Cloud), and how does it differ from open-source Terraform?](#q226)
- [Q227. What is Terraform Enterprise, and when would an organization choose it over HCP Terraform?](#q227)
- [Q228. What is a workspace in HCP Terraform, and how does it differ from a CLI workspace?](#q228)
- [Q229. What are the three workspace workflows: VCS-driven, CLI-driven and API-driven?](#q229)
- [Q230. How does the VCS-driven workflow trigger plans and applies?](#q230)
- [Q231. How does remote state and remote execution work in HCP Terraform?](#q231)
- [Q232. How do you reference another workspace's state (tfe_outputs / remote state)?](#q232)
- [Q233. What are workspace variables and variable sets, and how are secrets handled?](#q233)
- [Q234. What is Sentinel, and how does policy-as-code enforce governance?](#q234)
- [Q235. What are the Sentinel enforcement levels: advisory, soft-mandatory and hard-mandatory?](#q235)
- [Q236. What is OPA support in HCP Terraform, and how does it compare to Sentinel?](#q236)
- [Q237. What are run tasks, and how do they integrate external tools into a run?](#q237)
- [Q238. What is the HCP Terraform run lifecycle (plan → policy check → cost estimation → apply)?](#q238)
- [Q239. How do approvals and apply gates work in a run?](#q239)
- [Q240. What is the private module registry, and how do you publish and consume modules?](#q240)
- [Q241. What are no-code modules and self-service provisioning?](#q241)
- [Q242. What are HCP Terraform agents, and when are they required?](#q242)
- [Q243. How does cost estimation work in HCP Terraform?](#q243)
- [Q244. How do teams, organizations and SSO control access in TFE/HCP?](#q244)
- [Q245. How do you authenticate Terraform runs to Azure from TFE/HCP (dynamic credentials / OIDC)?](#q245)
- [Q246. What are project-level and workspace-level RBAC in HCP Terraform?](#q246)
- [Q247. How does drift detection and continuous validation work in HCP Terraform?](#q247)
- [Q248. How do you integrate HCP Terraform with Azure DevOps or GitHub pipelines?](#q248)
- [Q249. How do you migrate open-source Terraform state into HCP Terraform?](#q249)
- [Q250. What are workspace run triggers, and how do you chain workspaces?](#q250)
- [Q251. How do you audit and troubleshoot a failed run in TFE/HCP?](#q251)
- [Q252. You are stronger in open-source Terraform — how would you justify adopting HCP Terraform to a team?](#q252)

---

<a id="q226"></a>
## Q226. What is HCP Terraform (Terraform Cloud), and how does it differ from open-source Terraform?

### 🔹 Definition
**HCP Terraform** (formerly **Terraform Cloud**) is HashiCorp's **SaaS platform** that runs Terraform for you — it adds **managed remote state, remote run execution, collaboration, policy-as-code, a private registry, and governance** on top of the same open-source Terraform engine (HCL is unchanged).

### 🔹 What it adds over open-source (OSS) Terraform
| Capability | OSS Terraform | HCP Terraform |
|---|---|---|
| **State** | You host a backend (e.g. Azure Storage) | **Managed, encrypted, versioned, locked** state built-in |
| **Execution** | You run plan/apply (laptop/CI) | **Remote runs** on HCP's infra, consistent + logged |
| **Collaboration** | You build it (PRs, CI) | **Workspaces, run UI, approvals, comments** |
| **Policy** | You add OPA/conftest in CI | **Sentinel / OPA** policy-as-code, enforced in the run |
| **Registry** | Public registry / Git | **Private module registry** |
| **Secrets/vars** | CI secret store | **Workspace variables + variable sets** |
| **Cost** | Third-party (Infracost) | Built-in **cost estimation** |

### 🔹 The point
- Same **HCL and engine**; HCP Terraform is the **platform** around it — so teams get **governance, consistency, and collaboration** without building it all in CI.

> 💡 **HCP Terraform (ex-Terraform Cloud) is HashiCorp's SaaS that runs Terraform for you — managed remote state, remote execution, workspaces/approvals, Sentinel/OPA policy-as-code, a private registry, variable sets, and cost estimation — on the same unchanged HCL engine.** It's the governance-and-collaboration platform around Terraform.

### 🔹 One-line interview answer
> *"HCP Terraform, formerly Terraform Cloud, is HashiCorp's SaaS platform that runs Terraform for you. The HCL and engine are identical to open-source — what it adds is the platform around it: managed remote state that's encrypted, versioned, and locked; remote run execution that's consistent and fully logged; workspaces with a run UI and approval gates; Sentinel or OPA policy-as-code enforced inside the run; a private module registry; workspace variables and variable sets for config and secrets; and built-in cost estimation. So where I'd build state, runs, policy, and approvals myself in CI with open-source, HCP gives me governance, consistency, and collaboration out of the box."*

---

<a id="q227"></a>
## Q227. What is Terraform Enterprise, and when would an organization choose it over HCP Terraform?

### 🔹 Definition
**Terraform Enterprise (TFE)** is the **self-hosted / self-managed** version of HCP Terraform — the **same platform and features**, but **you run it inside your own environment** (your network/cloud), rather than HashiCorp's SaaS.

### 🔹 When you choose TFE over HCP Terraform
| Driver | Why TFE (self-hosted) |
|---|---|
| **Data residency / sovereignty** | State, runs, and data must stay **within your network/region** (regulatory) |
| **Air-gapped / isolated networks** | No egress to SaaS; everything on-prem/private |
| **Strict compliance** | Finance/gov require full control of the platform and its data |
| **Network isolation** | Runs must reach **private-only** resources with no public exposure |
| **Full control** | Own the upgrade cycle, backups, infra |

- **HCP Terraform** (SaaS) wins on **no infra to run, auto-upgraded, faster to start**. **TFE** wins when **regulation/isolation** demands self-hosting.

> 💡 **Terraform Enterprise is the self-hosted version of the same platform — you run it in your own environment. Choose it over HCP (SaaS) for data residency/sovereignty, air-gapped or isolated networks, and strict compliance where state and runs must stay inside your boundary.** Otherwise HCP's SaaS is less to operate.

### 🔹 Production example
A regulated bank runs **Terraform Enterprise** inside its private network so **state (which can contain secrets) never leaves its boundary** and runs can reach **private-only** Azure resources — meeting data-residency and isolation rules that SaaS couldn't.

### 🔹 One-line interview answer
> *"Terraform Enterprise is the self-hosted version of HCP Terraform — the same platform and features, but I run it inside my own network or cloud instead of HashiCorp's SaaS. An organization chooses it over HCP for data residency and sovereignty where state and run data must stay within a region or network, for air-gapped or isolated environments with no SaaS egress, and for strict compliance in finance or government that demands full control of the platform. HCP SaaS is less to operate and auto-upgraded, so I'd default to it unless regulation or network isolation forces self-hosting — which in a regulated bank, where state can hold secrets and must never leave the boundary, it often does."*

---

<a id="q228"></a>
## Q228. What is a workspace in HCP Terraform, and how does it differ from a CLI workspace?

### 🔹 Definition
These are **two different things with the same name**:
- **HCP Terraform workspace** — a **top-level managed container** for a distinct deployment: its **own state, variables, run history, and settings**. Roughly "one state + its config + its runs." This is the real unit of work in HCP.
- **CLI workspace** (open-source `terraform workspace`) — just **multiple named states within one backend/config** on the CLI. A lightweight way to have, say, dev/prod states for the **same config**.

| | **HCP workspace** | **CLI workspace** |
|---|---|---|
| What it is | Managed container: state + vars + runs + settings | Just alternate **named states** in one backend |
| Isolation | Strong (separate everything) | Weak (same backend/config, only state differs) |
| Variables/RBAC/runs | Yes (full platform) | No |
| Use | The unit of deployment in HCP | Quick multi-env states for one config (OSS) |

### 🔹 The confusion to avoid
- They are **not the same concept**. HCP workspaces are **full managed environments**; CLI workspaces are just **state namespaces**. HashiCorp recommends **separate HCP workspaces** per environment/component rather than relying on CLI workspaces.

> 💡 **An HCP workspace is a full managed container — its own state, variables, run history, and settings — the unit of deployment. A CLI workspace is just multiple named states in one backend/config. Same word, different scope: HCP = managed environment, CLI = state namespace.**

### 🔹 One-line interview answer
> *"They share a name but are different things. An HCP Terraform workspace is a top-level managed container for one deployment — it has its own state, variables, run history, and settings, so it's effectively one state plus its config and runs, and it's the real unit of work with RBAC and policy. A CLI workspace, the open-source terraform workspace command, is just multiple named states within a single backend and config — a lightweight way to keep separate dev and prod states for the same config. So HCP workspaces are full managed environments with strong isolation, while CLI workspaces are only state namespaces — and HashiCorp recommends separate HCP workspaces per environment rather than leaning on CLI workspaces."*

---

<a id="q229"></a>
## Q229. What are the three workspace workflows: VCS-driven, CLI-driven and API-driven?

### 🔹 Definition
Three ways an HCP Terraform workspace can be **triggered to run**:
| Workflow | Trigger | Use |
|---|---|---|
| **VCS-driven** | A **commit/PR** to a connected Git repo auto-starts a run | **GitOps** — the default, most common; code is the source of truth |
| **CLI-driven** | `terraform plan/apply` from the **CLI** executes **remotely** in HCP (`cloud {}` block) | Local dev experience + remote execution/state |
| **API-driven** | An **external system** uploads a config and triggers runs via the **API** | Custom pipelines, tooling integration |

### 🔹 How each works
- **VCS-driven** — connect the workspace to a repo; a push to the tracked branch → **plan** (and apply on merge, per settings). Fully GitOps.
- **CLI-driven** — add a `cloud {}`/`backend "remote"` block; `terraform apply` runs **on HCP** (remote state + remote execution) while you drive from your terminal.
- **API-driven** — a pipeline packages the config and calls the **runs API** to create runs — for bespoke integrations.

> 💡 **VCS-driven: a Git commit/PR auto-triggers runs (GitOps, the default). CLI-driven: you run terraform from your terminal but execution and state are remote in HCP. API-driven: an external system uploads config and triggers runs via the API (custom pipelines).**

### 🔹 One-line interview answer
> *"HCP Terraform workspaces run three ways. VCS-driven connects the workspace to a Git repo so a commit or PR auto-triggers a plan, and a merge triggers apply — that's the GitOps default and the most common. CLI-driven uses a cloud block so I run terraform plan and apply from my terminal but execution and state happen remotely in HCP — local experience, remote execution. API-driven lets an external system package the config and trigger runs through the runs API, for custom pipelines and tooling. I'd default to VCS-driven for governance, and use CLI-driven for faster local iteration."*

---

<a id="q230"></a>
## Q230. How does the VCS-driven workflow trigger plans and applies?

### 🔹 Definition
In the **VCS-driven workflow**, the HCP workspace is **connected to a Git repository**; changes to the tracked branch/path **automatically trigger runs**, giving a full **GitOps** flow with PR integration.

### 🔹 The flow
```
PR opened / commit pushed to tracked branch
        ↓
HCP auto-starts a PLAN (speculative plan on the PR)
        ↓
Plan result + policy checks posted back as PR status/checks
        ↓
PR reviewed & merged to main
        ↓
HCP starts a run → PLAN → (approval gate) → APPLY
        ↓
State updated; run logged
```
- **Speculative plans** run on **PRs** (plan-only, shown as a status check) — reviewers see the impact before merge.
- On **merge to the tracked branch**, HCP runs a real **plan → apply** (apply may be **auto** or **manually approved** per workspace settings — Q239).
- **Working directory / trigger paths** scope which changes trigger which workspace (monorepo support).

> 💡 **The workspace is linked to a Git repo: a PR triggers a speculative plan shown as a PR check, and a merge to the tracked branch triggers a real plan then apply (auto or gated). Trigger paths scope monorepos.** Pure GitOps — Git is the trigger and source of truth.

### 🔹 Production example
A platform repo: opening a PR runs a **speculative plan** + **Sentinel checks**, posted as a **GitHub/Azure DevOps check** so reviewers see exactly what changes and whether it passes policy. On **merge**, HCP runs **plan → approval → apply** to prod. No one runs Terraform locally for prod.

### 🔹 One-line interview answer
> *"The workspace is connected to a Git repo, so Git drives everything. When a PR is opened, HCP runs a speculative plan — plan-only — and posts the result and policy-check status back onto the PR as a check, so reviewers see the impact and whether it passes Sentinel before merging. When the PR merges to the tracked branch, HCP starts a real run: plan, then an approval gate if configured, then apply, and the state updates. Trigger paths scope which directories trigger which workspace for monorepos. It's pure GitOps — Git is both the trigger and the source of truth, and nobody runs Terraform locally for production."*

---

<a id="q231"></a>
## Q231. How does remote state and remote execution work in HCP Terraform?

### 🔹 Definition
- **Remote state** — HCP **stores and manages the state** for each workspace: **encrypted, versioned, locked**, with access control — no backend to host yourself.
- **Remote execution** — Terraform **runs (plan/apply) execute on HCP's infrastructure** (not your laptop/CI), in a consistent environment, with **streamed logs** and **run history**.

### 🔹 How it works
- Each **workspace** has its **own managed state** (versioned — you can view/rollback; locked during runs).
- A run spins up on HCP: it **fetches the config** (from VCS/CLI/API), runs **plan**, (policy checks/cost), then **apply** — all **server-side**, logs streamed to the UI.
- **Execution modes:** **Remote** (default — HCP runs it), **Local** (HCP stores state only, you execute), or **Agent** (self-hosted agent executes — Q242).
- Variables come from **workspace variables/variable sets** (Q233); credentials via **dynamic credentials/OIDC** (Q245).

> 💡 **HCP manages each workspace's state (encrypted, versioned, locked) so there's no backend to run, and runs execute remotely on HCP's infra with streamed logs and history. Execution modes: Remote (default), Local (state-only), or Agent (self-hosted executor).**

### 🔹 One-line interview answer
> *"HCP manages each workspace's state for me — encrypted, versioned so I can view and roll back, and locked during runs — so there's no backend to host or secure myself. And runs execute remotely on HCP's infrastructure rather than my laptop or CI: a run fetches the config, runs plan, policy checks and cost estimation, then apply, all server-side with logs streamed to the UI and full run history. There are three execution modes — Remote, the default where HCP runs it; Local, where HCP only stores state and I execute; and Agent, where a self-hosted agent runs it to reach private networks. Variables come from workspace variables and credentials from dynamic OIDC."*

---

<a id="q232"></a>
## Q232. How do you reference another workspace's state (tfe_outputs / remote state)?

### 🔹 Definition
Share outputs **between HCP workspaces** two ways:
- **`tfe_outputs` data source** (recommended in HCP) — reads another **workspace's outputs** directly, respecting HCP access controls.
- **`terraform_remote_state`** with the **remote backend** — the classic data source pointed at the other workspace.

### 🔹 How
```hcl
# Recommended: tfe_outputs data source
data "tfe_outputs" "network" {
  organization = "my-org"
  workspace    = "network-prod"
}
# use: data.tfe_outputs.network.values.subnet_id

# Or classic remote_state
data "terraform_remote_state" "network" {
  backend = "remote"
  config  = { organization = "my-org", workspaces = { name = "network-prod" } }
}
```
- Only the other workspace's **declared outputs** are exposed; **access is governed** by HCP permissions (the consuming workspace must be allowed).
- Enables a **layered architecture** — network workspace → app workspace consumes its subnet/VNet IDs (Q250 run triggers chain them).

> 💡 **Use the tfe_outputs data source (HCP-native, access-controlled) or terraform_remote_state with the remote backend to read another workspace's declared outputs — enabling a layered network→app architecture across workspaces.**

### 🔹 One-line interview answer
> *"I reference another HCP workspace's outputs with the tfe_outputs data source, which is the HCP-native way and respects workspace access controls, or the classic terraform_remote_state data source pointed at the remote backend. Either exposes only the other workspace's declared outputs — for example a network workspace's subnet and VNet IDs that an app workspace consumes — and HCP governs whether the consuming workspace is allowed to read them. That's how I build a layered architecture across workspaces, often chained with run triggers so the app workspace re-runs when the network outputs change."*

---

<a id="q233"></a>
## Q233. What are workspace variables and variable sets, and how are secrets handled?

### 🔹 Definition
- **Workspace variables** — values scoped to **one workspace**, of two kinds: **Terraform variables** (map to `var.*`) and **environment variables** (e.g. provider creds). Each can be marked **sensitive**.
- **Variable sets** — **reusable collections** of variables **applied across many workspaces** (or all, or a project) — define once, share everywhere (e.g. common Azure auth, tags).

### 🔹 How secrets are handled
- Mark a variable **Sensitive** → HCP **write-only / encrypted at rest**, **never displayed** in the UI or logs, and **redacted**.
- **Better: dynamic credentials (OIDC)** for cloud auth (Q245) — **no stored secret** at all; HCP gets a short-lived token per run.
- **Or Vault** integration for secret injection.

| | Workspace variable | Variable set |
|---|---|---|
| Scope | One workspace | Many workspaces / project / global |
| Use | Per-env values | Shared config/creds across workspaces |
| Secrets | `sensitive` (encrypted, hidden) | Same; or prefer OIDC/Vault |

> 💡 **Workspace variables are Terraform or env values scoped to one workspace (sensitive ones encrypted and hidden); variable sets are reusable variable collections shared across many workspaces. For secrets, mark sensitive, but prefer dynamic OIDC credentials so no secret is stored at all.**

### 🔹 One-line interview answer
> *"Workspace variables are values scoped to a single workspace — either Terraform variables that map to var references, or environment variables like provider credentials — and each can be marked sensitive, which encrypts it at rest and hides it from the UI and logs. Variable sets are reusable collections of variables applied across many workspaces, a project, or globally, so I define common things like standard tags or auth once and share them. For secrets I mark variables sensitive, but the better pattern is dynamic credentials via OIDC so no long-lived secret is stored at all — HCP gets a short-lived token per run — or Vault integration for injection."*

---

<a id="q234"></a>
## Q234. What is Sentinel, and how does policy-as-code enforce governance?

### 🔹 Definition
**Sentinel** is HashiCorp's **policy-as-code framework** embedded in TFE/HCP — it lets you write **policies (rules)** that are **automatically evaluated against a plan** during a run, **enforcing governance** (security, compliance, cost, standards) **before apply**.

### 🔹 How it enforces governance
1. Policies are written in the **Sentinel language** and grouped into **policy sets** attached to workspaces/projects.
2. During a run, **after plan**, HCP evaluates the policies against the **plan output, state, config, and cost** (via `tfplan`, `tfstate`, `tfconfig`, `tfrun` imports).
3. Based on **enforcement level** (Q235), a failing policy can **warn** or **block the apply**.

### 🔹 What policies enforce (examples)
- **Security:** "no storage account with public blob access", "all resources must use private endpoints."
- **Standards:** "every resource must have `cost-center` + `environment` tags."
- **Cost:** "block if monthly cost increase > $X" (uses cost estimation — Q243).
- **Allowed regions/SKUs:** "only `eastus`/`westeurope`", "no oversized VMs."

> 💡 **Sentinel is policy-as-code in TFE/HCP: rules evaluated automatically against the plan (and state/config/cost) after plan and before apply, enforcing security, tagging, cost, and allowed-SKU/region standards — a failing policy can block the apply.** Governance guardrails in the run itself.

### 🔹 Production example
A Sentinel policy set enforces: **required tags** on every resource, **no public network access** on storage/DBs, **only approved regions**, and **cost increase capped**. A PR that adds a public-facing storage account **fails the policy check** and **cannot apply** — caught automatically, not in manual review.

### 🔹 One-line interview answer
> *"Sentinel is HashiCorp's policy-as-code framework embedded in Terraform Enterprise and HCP. I write policies in the Sentinel language, group them into policy sets, and attach them to workspaces, and during a run — after plan, before apply — HCP automatically evaluates them against the plan output, state, config, and cost. Depending on the enforcement level, a failing policy warns or blocks the apply. So I enforce governance as guardrails inside the run: required tags, no public network access on storage or databases, only approved regions and SKUs, and cost caps. A PR that violates a policy fails the check and can't apply — governance is automated, not left to manual review."*

---

<a id="q235"></a>
## Q235. What are the Sentinel enforcement levels: advisory, soft-mandatory and hard-mandatory?

### 🔹 Definition
Each Sentinel policy has an **enforcement level** controlling what happens when it **fails**:
| Level | On failure | Override? |
|---|---|---|
| **Advisory** | **Warns** only — logs the failure, run **continues** | N/A (non-blocking) |
| **Soft-mandatory** | **Blocks** the apply — but an **authorized user can override** | Yes (with permission, logged) |
| **Hard-mandatory** | **Blocks** the apply — **no override** possible | No |

### 🔹 How to choose
- **Advisory** — guidance/best-practice nudges ("prefer tag X") where you want visibility, not enforcement.
- **Soft-mandatory** — important rules that occasionally need a **justified exception** (an admin can override, and it's **audited**).
- **Hard-mandatory** — **non-negotiable** rules (security/compliance — "never allow public storage") that **must never** be bypassed.

> 💡 **Advisory = warn only, run continues; soft-mandatory = blocks but an authorized user can override (logged); hard-mandatory = blocks with no override.** Advisory for nudges, soft for rules with justified exceptions, hard for non-negotiable security/compliance.

### 🔹 Production example
"Must have tags" = **soft-mandatory** (a lead can override for an exception, audited); "no public blob access" and "approved regions only" = **hard-mandatory** (never bypassable); "prefer newer VM SKU" = **advisory** (just a warning).

### 🔹 One-line interview answer
> *"Sentinel has three enforcement levels for when a policy fails. Advisory just warns and the run continues — for best-practice nudges where I want visibility, not blocking. Soft-mandatory blocks the apply but an authorized user can override it, and the override is logged — for important rules that occasionally need a justified, audited exception. Hard-mandatory blocks the apply with no override possible — for non-negotiable security and compliance rules like never allowing public storage access or only approved regions. So I set tagging as soft-mandatory, public-access and region restrictions as hard-mandatory, and style preferences as advisory."*

---

<a id="q236"></a>
## Q236. What is OPA support in HCP Terraform, and how does it compare to Sentinel?

### 🔹 Definition
HCP Terraform also supports **OPA (Open Policy Agent)** policies written in **Rego** as an **alternative to Sentinel** for policy-as-code — evaluated against the plan during a run, same enforcement concept.

### 🔹 Sentinel vs OPA
| | **Sentinel** | **OPA (Rego)** |
|---|---|---|
| Vendor | HashiCorp (proprietary) | **CNCF open-source**, cross-tool |
| Language | Sentinel | **Rego** |
| Reuse | HashiCorp ecosystem | **Same policies across K8s, CI, APIs** (Gatekeeper, conftest) |
| Enforcement in HCP | advisory/soft/hard | **advisory / mandatory** |
| Maturity in TF | Deep, first-class | Supported, growing |

### 🔹 When to choose which
- **Sentinel** — if you're all-in on HashiCorp and want the richest Terraform-native policy tooling and cost imports.
- **OPA** — if you **already use OPA/Rego** org-wide (Kubernetes Gatekeeper, conftest in CI) and want **one policy language** across everything.

> 💡 **HCP supports OPA (Rego) policies as an alternative to Sentinel — same idea, evaluated against the plan with enforcement levels. Sentinel is HashiCorp-native and richest for Terraform; OPA/Rego is CNCF open-source and lets you reuse one policy language across Kubernetes, CI, and Terraform.**

### 🔹 One-line interview answer
> *"HCP Terraform supports OPA — Open Policy Agent — policies written in Rego as an alternative to Sentinel. It's the same concept: policies evaluated against the plan during a run with advisory or mandatory enforcement. The difference is Sentinel is HashiCorp's proprietary language, first-class and richest within Terraform including cost imports, while OPA and Rego are CNCF open-source and cross-tool — the same policy language I'd use in Kubernetes with Gatekeeper or in CI with conftest. So I'd pick Sentinel for the deepest Terraform-native experience, and OPA if the org already standardizes on Rego and wants one policy language everywhere."*

---

<a id="q237"></a>
## Q237. What are run tasks, and how do they integrate external tools into a run?

### 🔹 Definition
**Run tasks** let HCP Terraform **call out to an external service** at defined **stages of a run** (e.g. after plan, before apply) — the external tool evaluates the run and **returns pass/fail**, which can **gate** the run. They integrate third-party **security, cost, and compliance** tools directly into the Terraform workflow.

### 🔹 How they work
1. Configure a run task pointing at an **external service's endpoint** (a webhook contract).
2. Attach it to a workspace at a **stage** — **pre-plan**, **post-plan**, or **pre-apply**.
3. During the run, HCP **sends the run data** to the service; the service **analyzes** and returns **passed/failed** (+ a message/URL).
4. On a **mandatory** run task, a **failure blocks** the run (advisory = warn).

### 🔹 Common integrations
- **Security scanning** (Snyk, Wiz, Bridgecrew, Tenable) — scan the plan for misconfig/vulns.
- **Cost** (Infracost) — detailed cost policy.
- **Compliance / CMDB** checks.

> 💡 **Run tasks call an external service at a run stage (post-plan / pre-apply); the service analyzes the run and returns pass/fail, and a mandatory one gates the run — integrating security scanners, cost tools, and compliance checks directly into the Terraform workflow.**

### 🔹 Production example
A **post-plan run task** sends the plan to a **security scanner** (e.g. Wiz/Snyk); if it finds a critical misconfiguration (public DB, open NSG), the task **fails** and the run **can't apply** — so security scanning is enforced automatically inside every run, alongside Sentinel.

### 🔹 One-line interview answer
> *"Run tasks let HCP Terraform call out to an external service at defined stages of a run — pre-plan, post-plan, or pre-apply. HCP sends the run data to the service's webhook, the service analyzes it and returns pass or fail with a message, and if the run task is mandatory a failure blocks the run. That's how I integrate third-party tools directly into the workflow — a post-plan security scanner like Snyk or Wiz that fails the run on a critical misconfiguration, a cost tool like Infracost, or a compliance check. So alongside Sentinel's policy-as-code, run tasks bring external security and cost gating into every run automatically."*

---

<a id="q238"></a>
## Q238. What is the HCP Terraform run lifecycle (plan → policy check → cost estimation → apply)?

### 🔹 Definition
A **run** in HCP Terraform proceeds through a **defined sequence of stages**, each a gate before the next:
```
1. Pending / Queued
2. PLAN            → compute the diff
3. Cost estimation → estimate $ impact (if enabled)
4. Policy check    → Sentinel/OPA + run tasks evaluated against the plan
5. Apply gate      → auto-apply OR wait for manual approval
6. APPLY           → execute changes, update state
7. Completed       → logged, state versioned
```

### 🔹 The stages
1. **Plan** — Terraform computes the plan remotely.
2. **Cost estimation** — estimates monthly cost delta (Q243).
3. **Policy check** — **Sentinel/OPA policies** and **run tasks** run against the plan; a hard-mandatory failure **stops** here (Q235/Q237).
4. **Apply gate** — **auto-apply** (if configured) or **await approval** (Q239).
5. **Apply** — executes, updates the managed state (versioned).
- Each stage's **logs** are streamed and retained for audit.

> 💡 **Run stages: plan → cost estimation → policy check (Sentinel/OPA + run tasks) → apply gate (auto or manual approval) → apply → done. Each is a gate; a hard-mandatory policy failure stops before apply.** Fully logged and state-versioned.

### 🔹 One-line interview answer
> *"An HCP run moves through defined stages, each a gate. First plan computes the diff remotely. Then cost estimation estimates the monthly cost impact. Then the policy check runs Sentinel or OPA policies and any run tasks against the plan — a hard-mandatory failure stops the run here before anything changes. Next is the apply gate, which either auto-applies or waits for manual approval depending on the workspace. Then apply executes the changes and updates the versioned managed state, and the run completes. Every stage's logs are streamed and retained, so there's a full audit trail from plan through policy to apply."*

---

<a id="q239"></a>
## Q239. How do approvals and apply gates work in a run?

### 🔹 Definition
An **apply gate** is the point after plan + policy checks where a run **either applies automatically or waits for a human to approve** — HCP's built-in **change-approval control**.

### 🔹 How it works
| Setting | Behavior |
|---|---|
| **Manual apply** (default) | Run **pauses** after plan/policy; an authorized user **reviews the plan + policy + cost** and clicks **Confirm & Apply** (or discards) |
| **Auto apply** | Run **applies automatically** once plan + policy pass — for low-risk/dev workspaces |
| **Soft-mandatory override** | If a soft policy failed, an authorized user can **override** (logged) then apply (Q235) |

- The approver sees the **full plan output**, **policy results**, and **cost estimate** before deciding — an informed gate.
- **RBAC** controls **who can apply** (Q246); approvals are **audited**.
- Combine with **VCS-driven** so prod requires both a **merged PR** and an **apply approval**.

> 💡 **After plan and policy checks, the run hits the apply gate: manual-apply pauses for an authorized user to review the plan, policy results, and cost and confirm, while auto-apply proceeds for low-risk workspaces. RBAC controls who can approve, and approvals are audited.**

### 🔹 Production example
Prod workspace = **manual apply**; after a merged PR triggers plan + Sentinel + cost, the run **waits**; a platform lead reviews everything and clicks **Confirm & Apply**. Dev workspace = **auto apply** for speed. Who can approve prod is restricted by **RBAC**, and every approval is in the **audit log**.

### 🔹 One-line interview answer
> *"After plan and the policy checks, a run reaches the apply gate. With manual apply — the default for production — the run pauses and an authorized user reviews the full plan output, the Sentinel or OPA policy results, and the cost estimate, then clicks Confirm and Apply or discards it. With auto apply, it proceeds automatically once plan and policy pass, which I use for low-risk dev workspaces. If a soft-mandatory policy failed, an authorized user can override it, logged, before applying. RBAC controls who can approve, and every approval is audited — so for prod I combine a required merged PR with a restricted, audited apply approval."*

---

<a id="q240"></a>
## Q240. What is the private module registry, and how do you publish and consume modules?

### 🔹 Definition
The **private module registry** in TFE/HCP is an **internal, versioned catalog** of your organization's **reusable Terraform modules** — like the public registry but **private**, with **versioning, documentation, and discoverability** for the whole org.

### 🔹 Publishing
- Connect a **VCS repo** (named `terraform-<provider>-<name>`) to the registry.
- **Git tags** (semver, e.g. `v1.2.0`) become **module versions** automatically.
- The registry renders **inputs/outputs/README** (from terraform-docs — Q222) and examples.

### 🔹 Consuming
```hcl
module "network" {
  source  = "app.terraform.io/my-org/network/azurerm"   # private registry
  version = "~> 1.2"
  # inputs...
}
```
- Teams **discover** approved modules in the UI, pin **versions**, and get **consistent, governed** building blocks.

### 🔹 Why it matters
- **Standardization + reuse** — everyone uses the same vetted network/storage/AKS modules; **versioned** so upgrades are controlled; pairs with **Sentinel** (enforce "use only registry modules") and **no-code modules** (Q241).

> 💡 **The private module registry is your org's internal, versioned catalog of reusable modules — publish by connecting a VCS repo where Git semver tags become versions, consume via source = app.terraform.io/org/name/provider with a version constraint. It standardizes and governs infrastructure building blocks across teams.**

### 🔹 One-line interview answer
> *"The private module registry is an internal, versioned catalog of my organization's reusable Terraform modules — the public registry experience but private and governed. I publish by connecting a VCS repo named terraform-provider-name, and Git semver tags automatically become module versions, with inputs, outputs, and README rendered in the UI. Teams consume them with a source pointing at app.terraform.io slash org slash module slash provider and a version constraint, so they discover approved modules and pin versions. It gives standardization and controlled reuse — everyone builds from the same vetted network, storage, and AKS modules — and pairs with Sentinel to enforce using only registry modules and with no-code modules for self-service."*

---

<a id="q241"></a>
## Q241. What are no-code modules and self-service provisioning?

### 🔹 Definition
**No-code modules** let users **provision infrastructure from a registry module through the HCP UI — without writing any Terraform**. An admin designates a registry module as **no-code**; users fill in a **form** of inputs and HCP **creates a workspace and deploys** it — true **self-service provisioning**.

### 🔹 How it works
1. A platform team publishes a **vetted module** to the private registry and marks it **no-code enabled**, pre-setting/variable-izing inputs.
2. A developer picks it in the UI, fills in a **simple form** (e.g. app name, size, environment).
3. HCP **auto-creates a workspace**, injects variables, and runs **plan → policy → apply** — governed by **Sentinel** throughout.
4. The developer gets infrastructure **without touching HCL**.

### 🔹 Why it matters
- **Self-service for app teams** + **guardrails for platform teams** — devs provision quickly from a **menu of approved, policy-compliant** building blocks; platform keeps control via the module + Sentinel. A core **platform-engineering** pattern.

> 💡 **No-code modules let users provision a vetted registry module through a UI form with no HCL — HCP auto-creates a workspace and runs plan→policy→apply. It's governed self-service: app teams get a menu of approved building blocks, platform teams keep control via the module and Sentinel.**

### 🔹 One-line interview answer
> *"No-code modules let users provision infrastructure from a registry module entirely through the HCP UI, without writing any Terraform. A platform team publishes a vetted module and marks it no-code; a developer picks it, fills in a simple form like app name, size, and environment; and HCP automatically creates a workspace, injects the variables, and runs plan, policy checks, and apply — all governed by Sentinel. It's the platform-engineering pattern of governed self-service: app teams provision quickly from a menu of approved, policy-compliant building blocks, while the platform team keeps control through the module definition and policies. Developers get speed, the org keeps guardrails."*

---

<a id="q242"></a>
## Q242. What are HCP Terraform agents, and when are they required?

### 🔹 Definition
**HCP Terraform agents** are **lightweight self-hosted workers** you run **inside your own network** that execute Terraform runs on behalf of HCP — used when runs must reach **private, isolated infrastructure** that HCP's SaaS runners **can't** reach directly.

### 🔹 How it works
- You deploy the **agent** (a container/VM) inside your **private network** (e.g. a VNet with access to private resources).
- The agent **polls HCP** (outbound only) for runs assigned to **Agent execution mode** workspaces.
- When a run is queued, the **agent executes** plan/apply **locally in your network** — reaching **private endpoints, private AKS, on-prem** — and streams results back to HCP.

### 🔹 When required
- **Private-only infrastructure** — Terraform must talk to resources with **no public endpoint** (private AKS API, private databases, private App Service) that SaaS runners can't reach.
- **Network isolation / firewalls** — the environment only allows **outbound** connections (the agent polls out; no inbound needed).
- (TFE self-hosted can also use agents for scale/isolation.)

> 💡 **HCP agents are self-hosted workers inside your network that poll HCP (outbound-only) and execute runs locally — required when runs must reach private, no-public-endpoint infrastructure (private AKS, private DBs) that HCP's SaaS runners can't.** Agent execution mode, not Remote.

### 🔹 Production example
A workspace manages resources behind **private endpoints** (private AKS API server, private SQL). HCP's shared runners can't reach them, so the workspace uses **Agent mode**; an **agent deployed in the VNet** executes runs with private connectivity — no public exposure, only outbound polling through the firewall.

### 🔹 One-line interview answer
> *"HCP Terraform agents are lightweight self-hosted workers I run inside my own network that execute runs on behalf of HCP. The agent polls HCP outbound-only for runs assigned to Agent-mode workspaces, then executes plan and apply locally in my network and streams results back. They're required when runs must reach private infrastructure with no public endpoint — a private AKS API server, private databases, private App Service — that HCP's SaaS runners can't reach, or when the environment only allows outbound connections. So for a workspace managing resources behind private endpoints, I deploy an agent in the VNet and set the workspace to Agent execution mode instead of Remote."*

---

<a id="q243"></a>
## Q243. How does cost estimation work in HCP Terraform?

### 🔹 Definition
**Cost estimation** in HCP Terraform **estimates the monthly cost of the resources in a plan** and the **cost delta** of the change — shown in the run **before apply**, and usable in **Sentinel policies** to **gate on cost**.

### 🔹 How it works
1. After **plan**, HCP identifies the **supported resources** being created/changed/destroyed.
2. It computes an **estimated monthly cost** and the **delta** (increase/decrease) vs current.
3. The estimate is displayed in the **run UI** (per-resource + total).
4. **Sentinel can read the estimate** (`tfrun`/cost import) to **enforce cost policies** — e.g. "block if monthly increase > $500" (soft/hard-mandatory — Q234).

### 🔹 Caveats
- **Estimate**, not a bill — based on list prices for **supported resource types**; doesn't capture every discount/usage nuance.
- Great for **catching cost surprises** (an oversized VM/SKU) **before** apply and enforcing **budget guardrails**.

> 💡 **After plan, HCP estimates the monthly cost and the delta of the change, shows it in the run before apply, and lets Sentinel gate on it — e.g. block a cost increase over a threshold. It's a list-price estimate for supported resources, used to catch cost surprises and enforce budget guardrails.**

### 🔹 One-line interview answer
> *"After the plan stage, HCP Terraform estimates the monthly cost of the resources being created, changed, or destroyed and shows the cost delta versus current, right in the run UI before apply. Crucially, Sentinel can read that estimate, so I can write a policy that blocks or warns if the monthly cost increase exceeds a threshold — a budget guardrail enforced automatically. It's a list-price estimate for supported resource types, not an exact bill, so it won't capture every discount, but it's excellent for catching a cost surprise like an oversized VM SKU before it's applied and keeping spend within policy."*

---

<a id="q244"></a>
## Q244. How do teams, organizations and SSO control access in TFE/HCP?

### 🔹 Definition
TFE/HCP organizes access in a hierarchy — **Organization → Teams → Users** — with **SSO** for identity and **team permissions** mapped to workspaces/projects for **RBAC**.

### 🔹 The model
| Level | Role |
|---|---|
| **Organization** | Top-level boundary — owns workspaces, projects, registry, policies, billing |
| **Teams** | Groups of users; **permissions are assigned to teams**, not individuals |
| **Users** | Members of teams |
| **SSO** | **SAML/OIDC** integration (e.g. Entra ID) — users sign in via the IdP; **team membership can be mapped from IdP groups** |

### 🔹 How access is controlled
- **Team permissions** grant access to **workspaces/projects** at levels like **read / plan / write / admin** (Q246).
- **SSO (Entra ID)** centralizes authentication + **MFA/Conditional Access**; **group-to-team mapping** auto-assigns permissions by directory group.
- **Org owners** manage everything; least privilege via scoped team grants.

> 💡 **Hierarchy: Organization → Teams → Users. Permissions attach to teams (read/plan/write/admin on workspaces/projects), and SSO via SAML/OIDC (e.g. Entra ID) centralizes sign-in with IdP-group-to-team mapping for automatic RBAC.** Least privilege through scoped team grants.

### 🔹 One-line interview answer
> *"Access is a hierarchy: an organization is the top-level boundary owning workspaces, projects, the registry, policies, and billing; teams are groups of users that permissions attach to — never individuals directly; and users belong to teams. SSO via SAML or OIDC, typically Entra ID, centralizes authentication with MFA and Conditional Access, and I map IdP groups to HCP teams so directory membership automatically grants the right permissions. Those team permissions scope access to workspaces and projects at levels like read, plan, write, or admin, so I enforce least privilege through scoped team grants rather than per-user access."*

---

<a id="q245"></a>
## Q245. How do you authenticate Terraform runs to Azure from TFE/HCP (dynamic credentials / OIDC)?

### 🔹 Definition
The **modern, secret-less** way: **dynamic credentials via OIDC (workload identity federation)** — HCP presents a **signed OIDC token** to **Entra ID**, which **federates** it to a **service principal/managed identity**, returning a **short-lived Azure token** for that run. **No stored client secret.**

### 🔹 How it works
```
HCP run starts
   ↓ HCP issues a signed OIDC token (identifying org/workspace/run)
Entra ID app registration has a FEDERATED CREDENTIAL trusting HCP's issuer + subject
   ↓ token exchanged → short-lived Azure access token
Terraform (azurerm) uses it → run authenticated, no secret
```
1. Register an **Entra app/service principal**; add a **federated identity credential** trusting HCP's **issuer** and the **subject** (org:workspace:run-phase).
2. Set the workspace env vars (`TFC_AZURE_PROVIDER_AUTH=true`, client/tenant/sub IDs).
3. Each run gets a **fresh, short-lived token** — nothing long-lived to leak or rotate.

### 🔹 Why it's better than a stored secret
- **No client secret stored** in HCP (nothing to leak/rotate).
- **Short-lived, per-run** tokens; **scoped** to specific workspaces via the subject claim.
- Same **workload identity federation** concept as Q188 (GitHub Actions → Azure).

> 💡 **Use dynamic credentials via OIDC/workload identity federation: HCP presents a signed OIDC token, an Entra federated credential trusts HCP's issuer+subject and exchanges it for a short-lived Azure token per run — no stored secret to leak or rotate.** Fall back to a service principal secret only if OIDC isn't possible.

### 🔹 One-line interview answer
> *"The modern way is dynamic credentials via OIDC — workload identity federation. I register an Entra app and add a federated identity credential that trusts HCP's OIDC issuer and a subject identifying the org, workspace, and run phase. I set the workspace env vars to enable Azure provider auth with the client, tenant, and subscription IDs. Then each run, HCP presents a signed OIDC token, Entra federates it and returns a short-lived Azure token scoped to that workspace, and the azurerm provider uses it — with no client secret stored in HCP at all, nothing long-lived to leak or rotate. It's the same federation concept as GitHub Actions to Azure. I'd only fall back to a stored service principal secret if OIDC weren't an option."*

---

<a id="q246"></a>
## Q246. What are project-level and workspace-level RBAC in HCP Terraform?

### 🔹 Definition
HCP Terraform has **two scopes of RBAC**:
- **Workspace-level permissions** — grant a team access to a **specific workspace** (read / plan / write / admin, or custom).
- **Project-level permissions** — a **project** groups related workspaces; granting a team a **project role** applies across **all workspaces in that project** at once.

### 🔹 The permission levels
| Level | Can… |
|---|---|
| **Read** | View workspace, state, runs |
| **Plan** | Queue **plans** (speculative), comment |
| **Write** | Queue **applies**, manage variables, states |
| **Admin** | Manage settings, permissions, delete |
| **Custom** | Fine-grained à la carte permissions |

### 🔹 Projects vs workspaces
- **Projects** = organizational grouping (e.g. "Payments team") → assign a team **write** on the whole project instead of per-workspace → **scales RBAC** and keeps teams **scoped to their own** workspaces.
- Combine with **teams + SSO group mapping** (Q244) for least privilege.

> 💡 **Workspace-level RBAC grants a team read/plan/write/admin on one workspace; project-level RBAC applies a role across all workspaces in a project at once — so you scope a team to its project and scale permissions instead of granting per-workspace.** Levels: read < plan < write < admin.

### 🔹 One-line interview answer
> *"HCP Terraform has RBAC at two scopes. Workspace-level permissions grant a team access to a specific workspace at a level like read — view state and runs; plan — queue speculative plans; write — queue applies and manage variables; or admin — manage settings and permissions. Project-level permissions use projects to group related workspaces, so granting a team a role on a project applies it across every workspace in that project at once. That lets me scope a team like Payments to its own project and scale permissions instead of granting workspace by workspace, and combined with teams and SSO group mapping it gives clean least-privilege access."*

---

<a id="q247"></a>
## Q247. How does drift detection and continuous validation work in HCP Terraform?

### 🔹 Definition
**Health assessments** in HCP Terraform run **periodically and automatically** to check two things:
- **Drift detection** — does the **real infrastructure still match the state**? (out-of-band changes — Q211).
- **Continuous validation** — do the workspace's **assertions/preconditions (checks)** still **hold** over time? (e.g. "certificate not expired", "endpoint reachable").

### 🔹 How it works
1. Enable **health assessments** on a workspace (requires the right tier).
2. HCP periodically runs a **refresh-only–style check** against real infra → flags **drift** (which resources changed outside Terraform).
3. It also evaluates **`check` blocks / custom conditions** → **continuous validation** results.
4. Results show in the UI (drifted/healthy) and can **alert** — so you learn about drift/failed assertions **without waiting for the next apply**.

### 🔹 Why it matters
- **Proactive** — catch manual changes and degraded conditions **continuously**, not just when someone next runs a plan. Pair with **notifications** to alert the team.

> 💡 **HCP health assessments periodically check drift (real infra vs state) and run continuous validation of check-block assertions (cert expiry, reachability) — flagging drift and failed conditions in the UI with alerts, proactively, between applies.**

### 🔹 One-line interview answer
> *"HCP runs health assessments on a workspace periodically and automatically, covering two things. Drift detection does a refresh-style check of the real infrastructure against the state and flags which resources changed out-of-band — so I learn about a manual Portal change without waiting for the next plan. Continuous validation evaluates the workspace's check blocks and custom conditions over time — assertions like a certificate not being expired or an endpoint being reachable — and reports pass or fail. Both show in the UI as drifted or healthy and can trigger notifications, so the team is alerted proactively between applies rather than discovering problems at the next run."*

---

<a id="q248"></a>
## Q248. How do you integrate HCP Terraform with Azure DevOps or GitHub pipelines?

### 🔹 Definition
Two integration patterns, depending on who **executes** the run:
- **VCS-driven (HCP executes)** — connect the **repo** to the workspace; PRs/merges trigger runs **in HCP** (Q230). The pipeline is mostly the Git workflow + PR checks.
- **CLI/API-driven from the pipeline (HCP executes remotely)** — the **Azure DevOps / GitHub Actions pipeline** calls Terraform with the **`cloud {}`** block (or the API / **tfe-provider**), so the pipeline orchestrates but **execution + state stay in HCP**.

### 🔹 How each works
**VCS-driven:** Connect GitHub/Azure DevOps repo to the HCP workspace → PR = speculative plan posted as a **PR check** → merge = plan/apply in HCP. Minimal pipeline YAML.

**Pipeline-driven:**
```hcl
terraform { cloud { organization = "my-org"; workspaces { name = "app-prod" } } }
```
- The CI stage runs `terraform init/plan/apply` → executes **remotely in HCP** (remote state + policy + run UI) while the pipeline handles **build/test/other stages** and **approvals**.
- Auth via **dynamic OIDC** (Q245); use the **official Terraform tasks/actions**.

> 💡 **Either connect the repo to the workspace so HCP runs on PR/merge (VCS-driven, PR checks), or drive Terraform from the Azure DevOps/GitHub pipeline with a cloud block so the pipeline orchestrates while execution, state, and policy stay in HCP. Authenticate with dynamic OIDC.**

### 🔹 One-line interview answer
> *"Two patterns depending on who executes. VCS-driven: I connect the GitHub or Azure DevOps repo to the HCP workspace, so a PR triggers a speculative plan posted as a PR check and a merge triggers plan and apply inside HCP — the pipeline is really just the Git workflow. Pipeline-driven: the Azure DevOps or GitHub Actions pipeline runs terraform init, plan, and apply with a cloud block, so the pipeline orchestrates build, test, and approval stages while execution, remote state, and policy enforcement all stay in HCP. I authenticate with dynamic OIDC so there's no stored secret, and use the official Terraform tasks or actions. I'd choose VCS-driven for pure IaC repos and pipeline-driven when Terraform is one stage in a larger build-and-deploy pipeline."*

---

<a id="q249"></a>
## Q249. How do you migrate open-source Terraform state into HCP Terraform?

### 🔹 Definition
Migrate by **re-pointing the backend** from your current one (e.g. Azure Storage) to the **HCP `cloud` block** and letting `terraform init` **push the existing state** into the new HCP workspace — **no resource recreation**, just the state's new home.

### 🔹 Steps
1. **Create the workspace** in HCP (CLI-driven / API, matching your config).
2. **Replace the backend** in config with the **cloud block**:
```hcl
terraform {
  cloud {
    organization = "my-org"
    workspaces { name = "network-prod" }
  }
}
```
3. **`terraform init`** → Terraform detects the backend change and **prompts to migrate state** → confirm → state is **uploaded to the HCP workspace**.
4. **Set variables/credentials** in the workspace (vars, OIDC — Q233/Q245).
5. **Run a plan** → should show **no changes** (state migrated cleanly; just a new backend).

### 🔹 Cautions
- **Back up the state** first (the old backend's versioned blob — Q256).
- Expect **"no changes"** on the first plan — if not, investigate drift/config mismatch before applying.
- Migrate **one workspace at a time**; set up **VCS connection** after.

> 💡 **Swap the backend for the cloud block, run terraform init and confirm the state-migration prompt (uploads existing state to the HCP workspace — no recreation), set workspace variables/OIDC, then plan to confirm no changes. Back up state first and migrate one workspace at a time.**

### 🔹 One-line interview answer
> *"I re-point the backend. First I create the target workspace in HCP, then replace my existing backend block — say Azure Storage — with the cloud block naming the org and workspace. Running terraform init detects the backend change and prompts to migrate the state, which uploads my existing state into the HCP workspace with no resource recreation — it's just the state's new home. Then I set the workspace variables and dynamic OIDC credentials, and run a plan, which should show no changes if it migrated cleanly. I always back up the state from the old versioned backend first, expect a clean no-changes plan and investigate if I don't get one, and migrate one workspace at a time before wiring up the VCS connection."*

---

<a id="q250"></a>
## Q250. What are workspace run triggers, and how do you chain workspaces?

### 🔹 Definition
**Run triggers** let one workspace **automatically start a run when another workspace completes a successful apply** — so you **chain workspaces** in a dependency order (e.g. **network → app**).

### 🔹 How it works
1. Configure workspace **B** (app) with a **run trigger** sourced from workspace **A** (network).
2. When **A applies** successfully (e.g. creates/updates the VNet/subnets), it **automatically queues a run in B**.
3. B reads A's **outputs** (via `tfe_outputs` — Q232) and applies with the latest upstream values.

### 🔹 Why chain workspaces
- **Layered architecture** — split infra into **separate workspaces** by lifecycle/ownership (network, platform, app) for isolation + independent RBAC, then **chain** them so an upstream change **propagates** downstream automatically.
- Keeps each workspace small/focused while maintaining **cross-workspace ordering**.

> 💡 **A run trigger auto-starts a workspace's run when an upstream workspace's apply succeeds — chaining workspaces (network → app) so upstream changes propagate downstream, with the downstream reading upstream outputs via tfe_outputs.** Enables a layered, isolated multi-workspace architecture.

### 🔹 Production example
**`network-prod`** (VNet/subnets) → run trigger → **`app-prod`** (consumes subnet IDs via `tfe_outputs`). When network changes a subnet and applies, **app-prod auto-runs** to pick up the new values — keeping the layered design in sync without manual coordination.

### 🔹 One-line interview answer
> *"Run triggers let one workspace automatically start a run when another workspace finishes a successful apply, so I can chain workspaces in dependency order. I configure the downstream workspace — say app — with a run trigger sourced from the upstream — network — so when network applies a change like a new subnet, it auto-queues a run in app, which reads network's outputs via tfe_outputs and applies with the latest values. I use this for a layered architecture: splitting infrastructure into separate workspaces by lifecycle and ownership — network, platform, app — for isolation and independent RBAC, then chaining them so an upstream change propagates downstream automatically without manual coordination."*

---

<a id="q251"></a>
## Q251. How do you audit and troubleshoot a failed run in TFE/HCP?

### 🔹 Definition
Use the **run's detailed logs and stage results** in the HCP UI (plus the **audit trail**) to find **where** and **why** a run failed, then fix and re-run.

### 🔹 Troubleshooting flow
1. **Open the run** → see which **stage failed**: plan, cost, **policy check**, run task, or **apply**.
2. **Read the stage logs** (streamed/retained):
   - **Plan failed** → HCL/provider/auth error (check config, variables, **credentials/OIDC** — Q245).
   - **Policy failed** → which **Sentinel/OPA policy** and why (fix config or get an override for soft-mandatory — Q235).
   - **Run task failed** → external scanner/cost result (Q237).
   - **Apply failed** → Azure API error (quota, conflict, dependency) — fix and re-apply; state may be **partially applied** (check state).
3. **Variables** — confirm workspace vars/variable sets and **sensitive** values are set correctly.
4. **Re-run** after fix; use **state versions** to recover if apply left a bad state (Q256).

### 🔹 Audit
- **Audit logs** (org-level, TFE/HCP) record **who triggered/approved** runs, variable changes, and permission changes — for compliance and post-incident review.

> 💡 **Open the run, see which stage failed (plan/policy/run-task/apply), read that stage's retained logs for the exact error — HCL/auth for plan, the named policy for Sentinel, the Azure API error for apply — fix variables/config/credentials and re-run, using state versions to recover. Org audit logs show who did what.**

### 🔹 One-line interview answer
> *"I open the run and look at which stage failed — plan, cost, policy check, run task, or apply — then read that stage's retained logs for the exact error. A plan failure is usually HCL, provider, or authentication, so I check config, variables, and the OIDC credentials. A policy failure names the Sentinel or OPA rule and why, so I fix the config or get an audited override if it's soft-mandatory. A run-task failure shows the external scanner's result. An apply failure is an Azure API error like a quota, conflict, or dependency, and since state may be partially applied I check the state and can roll back to a prior state version. Then I fix and re-run. For the who-and-when, the org audit logs record who triggered and approved runs and changed variables or permissions, which I use for compliance and post-incident review."*

---

<a id="q252"></a>
## Q252. You are stronger in open-source Terraform — how would you justify adopting HCP Terraform to a team?

### 🔹 "How to answer in the interview"
This probes **judgment + change leadership** (and is honest about your background). Acknowledge OSS strength, then frame HCP as **governance/collaboration you'd otherwise build yourself** — with trade-offs. Structure: **what we already do in OSS → what HCP adds → trade-offs → recommendation.**

### 🔹 The justification
**Where open-source already works:**
> *"With open-source Terraform we already have a solid setup — remote state in Azure Storage with locking, modules, CI/CD running plan/apply with approvals, and policy via conftest. So I wouldn't adopt HCP just for novelty."*

**What HCP adds that we'd otherwise hand-build:**
| Need | OSS (we build it) | HCP (built-in) |
|---|---|---|
| State | Host + secure Azure Storage backend | Managed, versioned, locked |
| Runs | CI pipelines we maintain | Remote runs, run UI, history |
| Policy | conftest/OPA wired into CI | **Sentinel/OPA enforced in the run** |
| Secrets/auth | CI secret store | Variable sets + **dynamic OIDC** |
| Reuse | Git modules | **Private registry + no-code self-service** |
| Drift/cost | Scripts/Infracost | **Health assessments + cost estimation** |
| Audit/RBAC | Piece together | **Teams/SSO/audit built-in** |

**The case:**
> *"HCP's value is governance, collaboration, and self-service out of the box — Sentinel policy enforcement, a private registry with no-code modules so app teams self-serve within guardrails, drift detection, cost estimation, and audit/RBAC with SSO. As we scale to many teams and workspaces, maintaining all that ourselves in CI becomes a burden; HCP standardizes it."*

**Trade-offs (honesty):**
> *"The trade-offs are cost (it's licensed), and for a regulated environment we'd likely need Terraform Enterprise self-hosted for data residency. For a small team, OSS + good CI may be enough. So I'd recommend HCP/TFE when we have multiple teams needing governed self-service and policy enforcement — and I'd pilot it on one team, prove the Sentinel + registry value, then expand."*

> 💡 **Acknowledge OSS already covers the basics; frame HCP as the governance/collaboration/self-service layer you'd otherwise hand-build (Sentinel, private registry + no-code, drift/cost, SSO/audit) — worth it at multi-team scale. Be honest about cost and that regulated orgs need self-hosted TFE. Recommend a pilot.**

### 🔹 One-line interview answer
> *"I'd be honest that open-source Terraform already gives us a lot — remote state in Azure Storage with locking, modules, CI running plan and apply with approvals, and OPA in CI — so I wouldn't adopt HCP for novelty. Its value is the governance, collaboration, and self-service layer we'd otherwise build and maintain ourselves: Sentinel or OPA policy enforced inside every run, a private module registry with no-code modules so app teams self-serve within guardrails, built-in drift detection and cost estimation, and teams, SSO, and audit logging. As we scale to many teams and workspaces, hand-building all that in CI becomes a burden, and HCP standardizes it with dynamic OIDC so there's no stored secret. The trade-offs are the license cost and that a regulated environment likely needs self-hosted Terraform Enterprise for data residency — so for a small team good CI may suffice. I'd recommend piloting it on one team to prove the Sentinel and registry value, then expanding."*

---
