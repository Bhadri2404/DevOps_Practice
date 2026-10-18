# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 16: Harness CI/CD Platform

> **JD-named platform (20 questions).** Harness is a modern **software-delivery platform** (CI, CD/GitOps, Feature Flags, Cloud Cost, Chaos, IaCM) known for **AI/ML-driven deployment verification** and **automated rollback**. It's likely newer to you, so every answer is grounded in your existing CI/CD + Argo CD + Azure DevOps knowledge.
> **Format per question:** Definition → Explanation → Example → One-line interview answer.
> 💡 **Bridge:** Harness pipelines ≈ Azure DevOps/Jenkins pipelines; Harness CD + GitOps ≈ Argo CD (Harness actually embeds Argo CD); Delegate ≈ a self-hosted agent/runner. Its *differentiators* are **Continuous Verification (AI/ML)**, **automated rollback**, and **built-in cost (CCM)**.

---

## 📑 Table of Contents — Section 16

- [Q361. What is Harness, and what are its main modules?](#q361)
- [Q362. What is the Harness platform hierarchy (Account → Org → Project)?](#q362)
- [Q363. What is a Harness Delegate, and how does it work?](#q363)
- [Q364. What are Connectors in Harness?](#q364)
- [Q365. How is a Harness pipeline structured (stages, steps, step groups)?](#q365)
- [Q366. What are Services, Environments and Infrastructure Definitions in Harness CD?](#q366)
- [Q367. How does Harness CI work (build infrastructure, steps, caching)?](#q367)
- [Q368. What deployment strategies does Harness support (rolling, canary, blue-green)?](#q368)
- [Q369. What is Continuous Verification (CV), and how does AI/ML-based verification work?](#q369)
- [Q370. How does automated rollback work in Harness?](#q370)
- [Q371. How does Harness GitOps work, and how does it relate to Argo CD?](#q371)
- [Q372. How does Harness manage secrets and secret managers?](#q372)
- [Q373. What are Triggers in Harness?](#q373)
- [Q374. What are Input Sets, Overlays and runtime inputs?](#q374)
- [Q375. What is Harness RBAC (roles, resource groups, principals)?](#q375)
- [Q376. What are Harness Feature Flags, and why use them?](#q376)
- [Q377. What is Harness Cloud Cost Management (CCM)?](#q377)
- [Q378. How do you implement approvals and governance (Policy as Code / OPA) in Harness?](#q378)
- [Q379. How do you deploy to AKS/Kubernetes with Harness?](#q379)
- [Q380. How does Harness compare to Azure DevOps / Argo CD, and when would you choose it?](#q380)

---

<a id="q361"></a>
## Q361. What is Harness, and what are its main modules?

### 🔹 Definition
**Harness** is a modern, **AI-native software-delivery platform** — a suite of modules covering CI, CD, GitOps, feature management, cost, and more — best known for **intelligent deployment verification** and **automated rollback** that reduce the risk of releases.

### 🔹 The main modules
| Module | Purpose |
|---|---|
| **CI** (Continuous Integration) | Build + test (container-native pipelines) |
| **CD & GitOps** | Deploy — traditional pipelines **and** GitOps (embedded Argo CD) |
| **Feature Flags (FF)** | Progressive feature rollout / toggles (Q376) |
| **Cloud Cost Management (CCM)** | Cost visibility + optimization/auto-stopping (Q377) |
| **Security Testing Orchestration (STO)** | Orchestrate security scanners in the pipeline |
| **Chaos Engineering** | Resilience testing |
| **IaCM** (Infrastructure as Code Management) | Manage Terraform/OpenTofu with governance |
| **SEI / IDP / CDB** | Engineering insights, internal developer portal, database DevOps |

### 🔹 What makes it distinctive
- **Continuous Verification** — **AI/ML analyzes metrics/logs** post-deploy to decide if a release is healthy, and **auto-rolls-back** if not (Q369/Q370).
- **Unified platform** (CI→CD→FF→cost→security in one), **Delegate-based** architecture (Q363), strong **governance (OPA policy-as-code)** (Q378).

> 💡 **Harness is an AI-native, unified software-delivery platform: modules for CI, CD & GitOps, Feature Flags, Cloud Cost Management, Security Testing Orchestration, Chaos, and IaCM. Its signatures are AI/ML Continuous Verification and automated rollback, a Delegate-based architecture, and OPA policy-as-code governance.**

### 🔹 One-line interview answer
> *"Harness is a modern, AI-native software-delivery platform — a unified suite of modules rather than a single tool. The core ones are CI for build and test, CD and GitOps for deployment including an embedded Argo CD, Feature Flags for progressive feature rollout, and Cloud Cost Management for cost visibility and optimization, plus Security Testing Orchestration, Chaos Engineering, and Infrastructure-as-Code Management. What makes it distinctive versus a classic pipeline tool is Continuous Verification — it uses AI and ML to analyze metrics and logs right after a deployment and automatically rolls back if the release looks unhealthy — along with its Delegate-based architecture and strong OPA policy-as-code governance. So it's conceptually like Azure DevOps plus Argo CD, but with intelligent verification, automated rollback, and cost built in."*

---

<a id="q362"></a>
## Q362. What is the Harness platform hierarchy (Account → Org → Project)?

### 🔹 Definition
Harness organizes everything in a **three-level hierarchy** — **Account → Organization → Project** — and resources (pipelines, connectors, secrets, services) can be **scoped** at any level, enabling **sharing** downward and **isolation** across teams.

### 🔹 The levels
| Level | Scope |
|---|---|
| **Account** | Top-level boundary (your Harness tenant) — account-wide settings, licensing, global resources |
| **Organization** | A **business unit / large group** — shared resources for its projects |
| **Project** | A **team/application** — pipelines, services, environments live here |

### 🔹 Resource scoping
- A **connector, secret, template, or service** can be defined at **account, org, or project** scope.
- **Higher-scope resources are inherited** by lower levels — e.g. an **account-level connector** (shared Azure connection) is usable by all projects; a **project-level secret** is private to that team.
- Enables **DRY sharing** (define common things once high up) + **isolation** (team-specific things stay in the project).

> 💡 **Harness hierarchy: Account → Organization → Project. Resources (connectors, secrets, templates, services) are scoped at any level and inherited downward — so shared things live at account/org scope and team-specific things in the project, giving reuse plus isolation.**

> 💡 **Bridge:** Like Azure's Management Group → Subscription → Resource Group, or HCP's Org → Project → Workspace — a scoping tree for sharing + isolation.

### 🔹 One-line interview answer
> *"Harness has a three-level hierarchy: Account at the top — your tenant with global settings and licensing — then Organization for a business unit or large group, then Project for a specific team or application, where the pipelines, services, and environments live. The key idea is that resources like connectors, secrets, templates, and services can be scoped at any of those levels and are inherited downward — so I define shared things like a common Azure connector or a standard pipeline template once at account or org scope and every project reuses them, while team-specific secrets stay at project scope for isolation. It's the same scoping-tree pattern as Azure's management groups, subscriptions, and resource groups, or HCP Terraform's org, project, and workspace — reuse plus isolation."*

---

<a id="q363"></a>
## Q363. What is a Harness Delegate, and how does it work?

### 🔹 Definition
A **Delegate** is a **lightweight worker (agent) you run inside your own environment** (Kubernetes/VM/Docker) that **executes Harness tasks** — connecting to your infrastructure, cloud, registries, and secret managers. It's how Harness (SaaS) reaches **your private resources** without inbound access.

### 🔹 How it works
```
Harness Manager (SaaS control plane)
   ↑ outbound-only connection (Delegate polls/connects out)
Delegate (runs in YOUR cluster/VNet)
   ↓ executes tasks with local access
Your AKS / Azure / registries / Key Vault / DBs
```
1. You **install the Delegate** (typically as a **K8s deployment**) in your environment.
2. It establishes an **outbound** connection to the Harness control plane (no inbound firewall holes).
3. When a pipeline needs to do something (deploy to AKS, read a secret, call an API), the **Manager assigns the task to a Delegate**, which **executes it locally** with access to private resources, and returns results.

### 🔹 Key points
- **Outbound-only** — Delegate initiates the connection; **no inbound ports** needed (secure).
- Runs where it needs **access** — in the **VNet/cluster** with private resources (private AKS, private DBs, Key Vault).
- **Delegate selectors/tags** route specific tasks to specific Delegates (e.g. a prod-network Delegate).
- **Scale/HA** — run multiple replicas; Delegates are **stateless workers**.

> 💡 **A Delegate is a lightweight worker you run in your own environment (usually a K8s deployment) that executes Harness tasks with local access to your private infra, connecting outbound-only to the SaaS control plane — so no inbound firewall access is needed. Selectors route tasks to specific Delegates; run multiple for HA.**

> 💡 **Bridge:** Delegate ≈ a self-hosted Azure DevOps agent or an HCP Terraform agent — a worker in your network, outbound-only, reaching private resources.

### 🔹 One-line interview answer
> *"A Delegate is a lightweight worker I run inside my own environment — usually as a Kubernetes deployment — that executes Harness tasks with local access to my infrastructure: deploying to AKS, reading from Key Vault, calling private APIs. The crucial thing is it connects outbound-only to the Harness SaaS control plane, so there are no inbound firewall holes — the Delegate polls out, and when a pipeline needs work done the Manager assigns the task to a Delegate that runs it locally and returns the result. I run it in the VNet or cluster that has the private resources, use Delegate selectors to route specific tasks to specific Delegates like a prod-network one, and run multiple replicas for high availability. It's exactly the same concept as a self-hosted Azure DevOps agent or an HCP Terraform agent — an outbound-only worker reaching private infrastructure."*

---

<a id="q364"></a>
## Q364. What are Connectors in Harness?

### 🔹 Definition
A **Connector** is a **configured, reusable integration to an external system** — a cloud provider, Git repo, container registry, secret manager, Kubernetes cluster, monitoring tool, etc. It stores **how to connect + authenticate**, and pipelines reference it instead of re-entering credentials.

### 🔹 Common connector types
| Category | Examples |
|---|---|
| **Cloud** | Azure, AWS, GCP |
| **Code repos** | GitHub, Azure Repos, GitLab, Bitbucket |
| **Artifact/registry** | ACR, Docker Hub, Nexus, Artifactory |
| **Kubernetes** | AKS/K8s cluster |
| **Secret managers** | Azure Key Vault, HashiCorp Vault, AWS SM (Q372) |
| **Monitoring (for CV)** | Prometheus, Azure Monitor, Datadog, App Dynamics (Q369) |
| **Ticketing/collab** | Jira, ServiceNow, Slack |

### 🔹 How it works
- A connector is **created once** (at account/org/project scope — Q362) with its **auth** (via a **Delegate** or platform), **tested**, then **referenced by name** in pipelines/services.
- **Auth** uses a **secret** (from a secret manager — Q372) or **managed identity/OIDC** — not hardcoded.
- **Connectivity mode:** through a **Delegate** (private resources) or directly from the platform.

> 💡 **A Connector is a reusable, named integration to an external system (cloud, Git, registry, K8s, secret manager, monitoring) storing how to connect and authenticate — created once at a chosen scope, tested, and referenced by pipelines, with auth via a secret or managed identity and connectivity through a Delegate for private resources.**

> 💡 **Bridge:** Connector ≈ an Azure DevOps **service connection** — a stored, reusable credentialed integration.

### 🔹 One-line interview answer
> *"A Connector is a reusable, named integration to an external system — a cloud provider like Azure, a Git repo, a container registry like ACR, a Kubernetes cluster, a secret manager like Key Vault, or a monitoring tool like Prometheus or Azure Monitor for verification. It stores how to connect and authenticate, so I configure it once at the account, org, or project scope, test it, and then reference it by name across pipelines and services instead of re-entering credentials. Auth comes from a secret in a secret manager or a managed identity rather than being hardcoded, and the connectivity mode is either through a Delegate for private resources or directly from the platform. It's essentially the same concept as an Azure DevOps service connection — a stored, reusable, credentialed integration."*

---

<a id="q365"></a>
## Q365. How is a Harness pipeline structured (stages, steps, step groups)?

### 🔹 Definition
A **Harness pipeline** is a sequence of **stages**, each containing **steps** (optionally grouped into **step groups**), defined in the UI or as **YAML** — conceptually the same **pipeline → stages → steps** model as Azure DevOps.

### 🔹 The structure
| Element | What it is |
|---|---|
| **Pipeline** | The whole workflow (CI + CD can be in one) |
| **Stage** | A phase — e.g. a **CI stage** (build), a **CD/Deploy stage**, an **Approval stage**, a **Custom stage** |
| **Step** | An action within a stage — run a script, deploy, verify, approve, etc. |
| **Step Group** | A **named group of steps** (can run in **parallel**, share settings, rollback as a unit) |

### 🔹 Stage types
- **CI stage** — build/test on build infrastructure (Q367).
- **CD / Deploy stage** — deploy a **Service** to an **Environment** (Q366) with a **strategy** (Q368) and **verification** (Q369).
- **Approval stage** — manual or Jira/ServiceNow approval (Q378).
- **Custom stage** — arbitrary steps (e.g. run Terraform, utilities).

### 🔹 Example (YAML, conceptual)
```yaml
pipeline:
  stages:
    - stage: { name: Build, type: CI, spec: { execution: { steps: [ ... ] } } }
    - stage:
        name: Deploy_Prod
        type: Deployment
        spec:
          service: { serviceRef: myapp }
          environment: { environmentRef: prod }
          execution:
            steps:
              - stepGroup: { name: canary, steps: [ ... ] }
              - step: { type: Verify, name: CV }     # Continuous Verification
          rollbackSteps: [ ... ]                      # auto-rollback (Q370)
```

> 💡 **A Harness pipeline is stages → steps (optionally in step groups), in UI or YAML. Stage types: CI (build), Deployment (Service→Environment with a strategy + verification), Approval, and Custom. Step groups bundle steps to run in parallel and roll back as a unit — same pipeline→stage→step model as Azure DevOps.**

### 🔹 One-line interview answer
> *"A Harness pipeline is structured as stages containing steps, with steps optionally bundled into step groups, defined either in the UI or as YAML — the same pipeline-to-stages-to-steps model as Azure DevOps. The stage types are a CI stage for build and test, a Deployment stage that deploys a Service to an Environment using a rollout strategy and verification, an Approval stage for manual or Jira/ServiceNow sign-off, and a Custom stage for arbitrary steps like running Terraform. A step is a single action — run a script, deploy, verify, approve — and a step group is a named set of steps that can run in parallel, share settings, and roll back as a unit. A nice feature is that CI and CD can live in one pipeline, and each Deployment stage has its own defined rollback steps."*

---

<a id="q366"></a>
## Q366. What are Services, Environments and Infrastructure Definitions in Harness CD?

### 🔹 Definition
The three CD abstractions that separate **what** you deploy, **where**, and **onto what**:
| Concept | Answers | Contains |
|---|---|---|
| **Service** | **What** are you deploying? | The app's **artifact** (image), **manifests/Helm**, config vars |
| **Environment** | **Where** (which logical env)? | A named target: **dev / qa / prod** + environment-level vars/overrides |
| **Infrastructure Definition** | **Onto what infra** (within the env)? | The concrete target: **AKS cluster + namespace**, VM, etc., via a Connector |

### 🔹 How they combine
```
Service (myapp: image + K8s manifests)
   deployed to
Environment (prod)
   onto
Infrastructure Definition (AKS "prod-cluster", namespace "myapp")
```
- **Decoupling** = **reuse**: the **same Service** deploys to **many Environments**; an **Environment** can hold **multiple Infrastructure Definitions**; **environment overrides** supply per-env config (like per-env values — Q328).
- **Services & Environments are versioned/reusable** across pipelines (define once, reference everywhere).

> 💡 **Service = what you deploy (artifact + manifests + config), Environment = where (dev/qa/prod + overrides), Infrastructure Definition = the concrete target within that env (AKS cluster + namespace, via a Connector). Decoupling them lets one Service deploy to many Environments with per-env overrides — reuse + clean promotion.**

### 🔹 One-line interview answer
> *"They're the three CD abstractions that separate what, where, and onto-what. A Service defines what I'm deploying — the artifact or image, the Kubernetes manifests or Helm chart, and config variables. An Environment defines where in a logical sense — dev, QA, or prod — with environment-level variables and overrides. And an Infrastructure Definition defines the concrete target within that environment — the actual AKS cluster and namespace, reached through a Connector. They combine so a Service deploys to an Environment onto an Infrastructure Definition. Decoupling them gives reuse: the same Service deploys to many Environments, each supplying its own overrides for per-environment config, which makes promotion from dev to QA to prod clean. Services and Environments are versioned and reusable across pipelines, so I define them once and reference them everywhere."*

---

<a id="q367"></a>
## Q367. How does Harness CI work (build infrastructure, steps, caching)?

### 🔹 Definition
**Harness CI** runs **container-native build pipelines** — each **step runs in a container** on a chosen **build infrastructure** — with features like **Harness Cloud** (hosted), **caching**, **test intelligence**, and parallelism.

### 🔹 How it works
| Element | Detail |
|---|---|
| **Build infrastructure** | Where CI runs: **Harness Cloud** (hosted runners), your **Kubernetes cluster** (via Delegate), or a **VM/local** |
| **Steps in containers** | Each step (build, test, scan) runs in its **own container image** — clean, reproducible |
| **Caching** | **Cache Intelligence** (hosted) / save-restore cache steps — speed up deps (Q354) |
| **Test Intelligence** | **Runs only the tests affected by the change** → faster test runs (an AI/ML differentiator) |
| **Parallelism / matrix** | Run steps/stages in parallel; looping strategies (matrix) |
| **Artifacts** | Build image → push to registry (ACR); pass to CD stage |

### 🔹 Build infrastructure options
- **Harness Cloud** — managed hosted runners (fast, zero-maintenance, like MS-hosted agents).
- **Self-hosted (K8s via Delegate)** — build in **your cluster** (private resources, custom tooling).

### 🔹 Key differentiator
- **Test Intelligence** — analyzes code changes and **runs only the relevant tests**, cutting CI time dramatically on large suites (vs always running everything).

> 💡 **Harness CI runs container-native pipelines where each step runs in its own container, on build infrastructure that's either Harness Cloud (hosted) or your own K8s cluster via a Delegate. It speeds builds with caching and Test Intelligence — running only the tests affected by a change — plus parallel/matrix execution, then pushes the image for the CD stage.**

### 🔹 One-line interview answer
> *"Harness CI runs container-native build pipelines, where each step — build, test, scan — runs in its own container image, which keeps builds clean and reproducible. The build infrastructure is either Harness Cloud, which is managed hosted runners like Microsoft-hosted agents, or my own Kubernetes cluster via a Delegate when I need private resources or custom tooling. It speeds builds with caching — Cache Intelligence on hosted, or save-and-restore cache steps — and with parallel and matrix execution. The standout feature is Test Intelligence: it analyzes the code change and runs only the tests actually affected, which cuts CI time dramatically on large test suites versus always running everything. The built image is pushed to a registry like ACR and handed to the CD stage."*

---

<a id="q368"></a>
## Q368. What deployment strategies does Harness support (rolling, canary, blue-green)?

### 🔹 Definition
Harness CD supports the standard **progressive delivery strategies**, each with built-in **phases, verification, and automated rollback**:
| Strategy | How |
|---|---|
| **Rolling** | Update instances **in batches** gradually (limits blast radius) |
| **Canary** | Deploy to a **small subset** first → **verify** → expand to 100% in phases |
| **Blue-Green** | Deploy to a **parallel (green) environment** → verify → **swap traffic** to it |
| **Basic** | Simple single-phase deploy (like runOnce) |

### 🔹 What makes Harness's version powerful
- **Canary/blue-green phases integrate Continuous Verification** (Q369) — after each phase, Harness **analyzes metrics/logs via ML** and **auto-rolls-back** if unhealthy (Q370) — before full rollout.
- **Phased canary** — e.g. 25% → verify → 50% → verify → 100%, each gated by verification.
- **Traffic shifting** via the platform (K8s, service mesh, ingress) + health checks.
- Strategies are **declarative** per Deployment stage; **rollback steps** auto-generated.

### 🔹 Example (canary intent)
```
Phase 1: deploy canary (25%) → Continuous Verification (ML on metrics)
   ↓ healthy?                    ↓ unhealthy → AUTO-ROLLBACK
Phase 2: 50% → verify → Phase 3: 100%
```

> 💡 **Harness supports rolling (batched), canary (subset → verify → expand in phases), blue-green (parallel green env → swap), and basic. Its edge is that each canary/blue-green phase runs Continuous Verification — ML analysis of metrics/logs — and auto-rolls-back on anomaly before full rollout.**

### 🔹 One-line interview answer
> *"Harness supports the standard progressive-delivery strategies — rolling, which updates instances in batches; canary, which deploys to a small subset first then expands in phases; blue-green, which deploys to a parallel green environment and swaps traffic; and basic for a simple single-phase deploy. What makes Harness's version powerful is that the canary and blue-green phases integrate Continuous Verification — after each phase, like 25 percent then 50 then 100, Harness uses ML to analyze metrics and logs against the baseline and automatically rolls back if it detects an anomaly, before the change ever reaches full rollout. So it's not just phased traffic shifting with health checks; it's intelligent, verified, auto-rolling-back progressive delivery, and the rollback steps are generated automatically for the Deployment stage."*

---

<a id="q369"></a>
## Q369. What is Continuous Verification (CV), and how does AI/ML-based verification work?

### 🔹 Definition
**Continuous Verification** is Harness's **signature capability**: after (or during) a deployment, it **automatically analyzes the new version's metrics, logs, and traces** using **ML** and **compares them to a baseline**, deciding **whether the release is healthy** — and **triggering automatic rollback if not** (Q370). It replaces manual "watch the dashboards after deploy."

### 🔹 How it works
```
Deploy new version (e.g. canary phase)
        ↓
CV pulls metrics/logs from APM/monitoring (via a Connector):
   Prometheus, Azure Monitor, Datadog, AppDynamics, New Relic, Splunk, ELK...
        ↓
ML compares new version vs BASELINE (previous version / canary vs primary):
   - error rate, latency, throughput, resource use
   - log anomalies / new error patterns
        ↓
Health verdict:  ✅ healthy → proceed   |   ❌ anomaly → AUTO-ROLLBACK
```

### 🔹 Key points
| Aspect | Detail |
|---|---|
| **Data sources** | **APM/monitoring Connectors** (Prometheus, Azure Monitor, Datadog, etc.) |
| **Baseline** | Compare canary **vs** primary, or new **vs** previous deployment |
| **ML analysis** | Detects **anomalies** in metrics + **unexpected log patterns** — not just static thresholds |
| **Outcome** | **Auto-approve** healthy, **auto-rollback** unhealthy → removes human guesswork |
| **Where** | A **Verify step** in a canary/blue-green/rolling phase |

### 🔹 Why it matters
- **Catches bad releases automatically** in minutes (regression in latency/errors) **before full rollout** — the core risk-reduction value prop. You configure the **metric sources + sensitivity**, and Harness does the analysis.

> 💡 **Continuous Verification auto-analyzes a new deployment's metrics, logs, and traces (pulled from APM Connectors like Prometheus/Azure Monitor/Datadog) with ML, comparing to a baseline (canary vs primary, or new vs previous) to detect anomalies in error rate/latency/logs — then auto-approves if healthy or auto-rolls-back if not. It replaces manually watching dashboards after a deploy.**

### 🔹 One-line interview answer
> *"Continuous Verification is Harness's signature feature. After or during a deployment — say a canary phase — it automatically pulls the new version's metrics, logs, and traces from my monitoring tools through a Connector, like Prometheus, Azure Monitor, Datadog, or AppDynamics, and uses ML to compare them to a baseline, either the canary versus the primary or the new version versus the previous one. Instead of static thresholds, the ML detects anomalies — a regression in error rate or latency, a drop in throughput, or unexpected new log patterns — and produces a health verdict: if it's healthy the deployment proceeds, and if it detects an anomaly it triggers automatic rollback. So it replaces the manual 'deploy and watch the dashboards for ten minutes' step with automated, intelligent verification that catches a bad release in minutes before it reaches full rollout — that's the core risk-reduction value."*

---

<a id="q370"></a>
## Q370. How does automated rollback work in Harness?

### 🔹 Definition
Harness **automatically reverts a deployment to the last stable version** when a step **fails** or **Continuous Verification detects an anomaly** — using **auto-generated rollback steps** tied to the deployment strategy, with **no manual intervention**.

### 🔹 How it works
```
Deployment stage runs (e.g. canary + Verify step)
        ↓
Failure OR CV anomaly detected
        ↓
Harness triggers the stage's ROLLBACK steps automatically:
   - redeploy the previous stable version / revert the canary
   - blue-green: route traffic back to blue
   - K8s: roll back to the prior ReplicaSet / Helm revision
        ↓
Back to last known-good; pipeline marked failed + notified
```

### 🔹 Key points
| Aspect | Detail |
|---|---|
| **Trigger** | A **step failure** or **CV verdict = unhealthy** (Q369) |
| **Rollback steps** | **Auto-generated** per strategy (rolling/canary/blue-green) — you can customize |
| **Mechanism** | Redeploy previous stable artifact, revert canary, blue-green traffic switch-back, K8s rollout undo |
| **Failure Strategy** | Configurable per step/stage — what to do on failure (rollback, retry, ignore, manual intervention) |
| **State** | Harness tracks the **last successful deployment** to revert to |

### 🔹 Why it matters
- **Reduces MTTR to near-zero** for bad releases — detection (CV) + reversion are **automatic**, so a regression is caught and undone in minutes without a human. Combined with **canary + CV**, bad changes rarely reach full production.

> 💡 **Harness auto-rolls-back when a step fails or Continuous Verification flags an anomaly — running the deployment strategy's auto-generated rollback steps (redeploy previous stable version / revert canary / blue-green switch-back / K8s rollout undo) with no human. Failure Strategies configure the response (rollback/retry/manual), making MTTR for bad releases near-zero.**

### 🔹 One-line interview answer
> *"Harness automatically reverts to the last stable version when a deployment step fails or Continuous Verification flags an anomaly — no manual intervention. Each Deployment stage has rollback steps that Harness auto-generates based on the strategy, and I can customize them: for a canary it reverts the canary, for blue-green it routes traffic back to blue, and for Kubernetes it rolls back to the prior ReplicaSet or Helm revision, redeploying the previous stable artifact. The response is governed by a configurable Failure Strategy per step or stage — rollback, retry, ignore, or pause for manual intervention — and Harness tracks the last successful deployment as the target to revert to. Combined with canary plus CV, this drives mean-time-to-recovery for a bad release down to minutes and mostly automatic, because detection and reversion both happen without a human in the loop."*

---

<a id="q371"></a>
## Q371. How does Harness GitOps work, and how does it relate to Argo CD?

### 🔹 Definition
**Harness GitOps** provides **pull-based, Git-as-source-of-truth Kubernetes delivery** — and it's **built on Argo CD**: Harness embeds/manages **Argo CD** under the hood, adding its platform layer (RBAC, pipelines, approvals, governance, verification) on top.

### 🔹 How it works
| Harness GitOps concept | What it is (≈ Argo CD) |
|---|---|
| **GitOps Agent** | A Harness-managed component in your cluster that runs **Argo CD** |
| **Application** | An **Argo CD Application** — maps a Git repo/path (manifests/Helm/Kustomize) to a cluster/namespace |
| **Cluster / Repository** | The target cluster and the source Git repo |
| **Sync** | **Reconciles** cluster state to Git (manual or auto, self-healing) — exactly Argo CD |

### 🔹 The relationship
- **Harness GitOps = Argo CD + Harness platform.** You get Argo CD's **pull-based reconciliation and self-healing**, **plus** Harness's **RBAC, pipeline orchestration, approvals, OPA policies, and Continuous Verification** around it.
- You can **bring your existing Argo CD** under Harness management or let Harness run the agent.
- **Two CD modes in Harness:** **pipeline-based CD** (push, Delegate deploys) **or** **GitOps** (pull, Argo CD reconciles) — pick per use case.

> 💡 **Harness GitOps is pull-based, Git-as-truth Kubernetes delivery built on Argo CD — a Harness-managed GitOps Agent runs Argo CD, with Applications mapping Git→cluster and sync/self-healing exactly like Argo CD, plus Harness's RBAC, approvals, OPA governance, and verification on top. Harness offers both pipeline-based (push) and GitOps (pull) CD.**

### 🔹 One-line interview answer
> *"Harness GitOps is pull-based, Git-as-source-of-truth Kubernetes delivery, and importantly it's built on Argo CD — which is my background, so it maps directly. A Harness-managed GitOps Agent runs Argo CD in my cluster, and I define Applications that map a Git repo and path of manifests, Helm, or Kustomize to a target cluster and namespace, with sync reconciling the cluster to Git and self-healing drift — exactly Argo CD behavior. What Harness adds on top is its platform layer: RBAC, pipeline orchestration, approvals, OPA policy governance, and Continuous Verification wrapped around the Argo CD core. I can even bring an existing Argo CD under Harness management. And Harness gives me both CD styles — pipeline-based push where a Delegate deploys, or GitOps pull where Argo CD reconciles — so I pick per use case. Because I already know Argo CD, adopting Harness GitOps is mostly learning the platform wrapper, not the engine."*

---

<a id="q372"></a>
## Q372. How does Harness manage secrets and secret managers?

### 🔹 Definition
Harness **never stores secret values in plaintext** — it integrates with **external secret managers** (Azure Key Vault, HashiCorp Vault, AWS Secrets Manager, GCP SM) via a **Connector**, **referencing** secrets at runtime, or uses the **built-in Harness Secret Manager** (encrypted) for smaller setups.

### 🔹 How it works
| Mechanism | Detail |
|---|---|
| **External secret manager** (best) | Connect **Azure Key Vault** (etc.); Harness **references** the secret — the value **stays in the vault**, fetched at runtime by the **Delegate** |
| **Built-in Harness Secret Manager** | Default encrypted store (good for getting started; prefer external for prod) |
| **Secret references** | Pipelines/connectors use `<+secrets.getValue("...")>` — never the raw value |
| **Scope** | Secrets scoped at account/org/project (Q362) |
| **Masking** | Secret values **masked in logs** |

### 🔹 Key points
- **Prefer an external manager** (Key Vault) so secrets live in **one governed place**, rotated/RBAC'd there — Harness only **references** them (Q329).
- The **Delegate** (in your network) does the actual **fetch** — secrets don't transit the SaaS unnecessarily.
- **Reference, don't copy** — connectors/pipelines point to the secret by reference; values masked in output.

> 💡 **Harness references secrets rather than storing values: connect an external secret manager (Azure Key Vault, Vault, AWS SM) via a Connector and the Delegate fetches the value at runtime (it stays in the vault), or use the built-in encrypted Harness Secret Manager. Secrets are scoped, referenced via expressions, and masked in logs — prefer external for prod.**

### 🔹 One-line interview answer
> *"Harness doesn't store secret values in plaintext — it references them. The best pattern is connecting an external secret manager like Azure Key Vault through a Connector, and Harness just references the secret while the actual value stays in the vault and is fetched at runtime by the Delegate running in my network, so secrets don't needlessly transit the SaaS. For smaller setups there's a built-in encrypted Harness Secret Manager, but for production I prefer the external vault so secrets live in one governed, rotated, RBAC-controlled place. Pipelines and connectors reference secrets via an expression rather than ever embedding the raw value, secrets are scoped at account, org, or project level, and the values are masked in logs. So it's the same principle I apply everywhere — reference from Key Vault, never copy or hardcode."*

---

<a id="q373"></a>
## Q373. What are Triggers in Harness?

### 🔹 Definition
**Triggers** automatically **start a pipeline** in response to an **event** — a Git push/PR, a new artifact/image, a schedule, or a manifest change — so pipelines run **on change** rather than manually.

### 🔹 Trigger types
| Trigger | Fires on |
|---|---|
| **Webhook / Git** | A **push or PR** to a connected repo (GitHub/Azure Repos/GitLab…) |
| **Artifact** | A **new image/artifact version** appears in a registry (e.g. new ACR tag) |
| **Manifest** | A **Helm chart/manifest** version changes |
| **Scheduled (cron)** | A **time schedule** |
| **Custom webhook** | A generic inbound webhook from any system |

### 🔹 How it works
- Define the trigger on a pipeline with its **event + conditions** (branch/tag/path filters, payload conditions).
- On the event, Harness **starts the pipeline**, often passing **payload data** (commit, tag) as **inputs** (Q374).
- **Artifact/manifest triggers** enable **CD-on-new-image** (classic CI-elsewhere → Harness-CD pattern).

> 💡 **Triggers auto-start a pipeline on an event: Git webhook (push/PR), new artifact/image in a registry, manifest change, a cron schedule, or a custom webhook — with branch/tag/path and payload conditions. Artifact triggers enable deploy-on-new-image; payload data flows in as runtime inputs.**

> 💡 **Bridge:** Same as Azure Pipelines triggers (CI/PR/scheduled/resource) — Q334.

### 🔹 One-line interview answer
> *"Triggers automatically start a Harness pipeline in response to an event, so pipelines run on change rather than being kicked off manually. The main types are a Git webhook trigger on a push or PR to a connected repo, an artifact trigger that fires when a new image version appears in a registry like ACR, a manifest trigger on a Helm chart change, a scheduled cron trigger, and a generic custom webhook. I configure each with conditions — branch, tag, or path filters and payload conditions — and when it fires, Harness starts the pipeline and passes payload data like the commit or image tag in as runtime inputs. The artifact trigger is especially useful for a deploy-on-new-image pattern where CI runs elsewhere and Harness handles CD. It's the same concept as Azure Pipelines' CI, PR, scheduled, and resource triggers."*

---

<a id="q374"></a>
## Q374. What are Input Sets, Overlays and runtime inputs?

### 🔹 Definition
A mechanism to **parameterize pipelines** and supply values at **runtime**:
- **Runtime inputs** — fields left as **`<+input>`** in the pipeline, **provided when it runs** (e.g. which image tag, which environment).
- **Input Set** — a **saved, reusable set of values** for those runtime inputs (e.g. "prod values").
- **Overlay** — a **combination of multiple Input Sets** applied together (compose reusable value sets).

### 🔹 How it works
```
Pipeline defines runtime inputs:   environment: <+input>   tag: <+input>
        ↓
Run the pipeline → supply values manually, OR apply an INPUT SET ("prod") 
        ↓
OVERLAY = combine Input Sets ("prod" + "high-replicas")
```

### 🔹 Why
| Feature | Benefit |
|---|---|
| **Runtime inputs** | One pipeline, many runs with different values (DRY — like pipeline **parameters**) |
| **Input Sets** | **Reusable named value presets** (per env/scenario) — no re-typing |
| **Overlays** | **Compose** multiple Input Sets for complex combinations |

> 💡 **Runtime inputs are pipeline fields left as <+input> and supplied at run time (DRY parameterization); an Input Set is a saved reusable preset of those values (e.g. 'prod'); an Overlay combines multiple Input Sets. Together they let one pipeline run many ways without duplication — like Azure Pipelines parameters + variable presets.**

### 🔹 One-line interview answer
> *"They're how Harness parameterizes pipelines and supplies values at runtime. Runtime inputs are fields I leave as a special input placeholder in the pipeline — like the environment or image tag — that get provided when the pipeline actually runs, so one pipeline definition serves many runs with different values. An Input Set is a saved, reusable preset of those values — for example a 'prod' Input Set with all the production values — so I don't re-type them each run. And an Overlay combines multiple Input Sets together, letting me compose reusable value sets for more complex combinations, like 'prod' plus 'high-replicas'. Together they keep pipelines DRY — one definition, many parameterized runs — which is conceptually the same as Azure Pipelines parameters plus reusable variable presets."*

---

<a id="q375"></a>
## Q375. What is Harness RBAC (roles, resource groups, principals)?

### 🔹 Definition
Harness **access control** combines **three elements** to decide **who can do what to which resources**:
- **Principal** — the **user, user group, or service account** being granted access.
- **Role** — a set of **permissions** (what actions: view/edit/execute/delete on resource types).
- **Resource Group** — a **scoped set of resources** the role applies to (specific projects, pipelines, environments, etc.).

### 🔹 How it combines
```
Role Binding = Principal  +  Role  +  Resource Group
   "Team A users"  can  "Pipeline Executor"  on  "Project X resources"
```
| Element | Example |
|---|---|
| **Principal** | A **user group** (mapped from **SSO/Entra** groups) |
| **Role** | Built-in (Admin, Pipeline Executor, Viewer) or **custom** (least privilege) |
| **Resource Group** | "all prod environments", "Project X pipelines", "specific connectors" |

### 🔹 Key points
- **Assign to user groups, not individuals** — mapped from **SSO (Entra ID)** for central management.
- **Scoped at account/org/project** (Q362) — a role binding applies within a scope.
- **Least privilege** via **custom roles + narrow resource groups** (e.g. deploy only to dev — Q195 principle).
- **Service accounts + API keys** for automation principals.

> 💡 **Harness RBAC = Principal (user/group/service account) + Role (permission set, built-in or custom) + Resource Group (scoped resources), bound together at account/org/project scope. Assign roles to SSO-mapped user groups with least-privilege custom roles and narrow resource groups — e.g. 'Team A can execute Project X pipelines but only deploy to dev.'**

### 🔹 One-line interview answer
> *"Harness RBAC combines three things into a role binding: a principal — a user, user group, or service account — a role, which is a set of permissions defining what actions are allowed on which resource types, and a resource group, which scopes exactly which resources the role applies to. So a binding reads like 'Team A users have the Pipeline Executor role on Project X's resources.' Best practice is to assign roles to user groups mapped from SSO like Entra ID rather than to individuals, so access is centrally managed, and to enforce least privilege with custom roles and narrow resource groups — for example letting a team execute a project's pipelines but only deploy to dev, not prod. Bindings apply within the account, org, or project scope, and service accounts with API keys cover automation. It's the same principal-plus-permission-plus-scope model I use with Azure RBAC."*

---

<a id="q376"></a>
## Q376. What are Harness Feature Flags, and why use them?

### 🔹 Definition
**Harness Feature Flags (FF)** is a **feature-management module** that lets you **turn features on/off at runtime** — for specific users/segments/environments — **without deploying code**. It **decouples deployment from release**.

### 🔹 Why use feature flags
| Benefit | How |
|---|---|
| **Decouple deploy from release** | Ship code **dark** (flag off), **release** by flipping the flag later — no redeploy |
| **Progressive rollout** | Enable for **1% → 10% → 100%** of users, or a segment (beta testers) |
| **Instant kill switch** | A bad feature → **turn the flag off immediately** (faster than a rollback/redeploy) |
| **Targeting** | Enable per **user, group, region, environment** (A/B tests, canary by user) |
| **Trunk-based dev** | Merge incomplete work behind a flag safely (Q355) |

### 🔹 How it works
```
Code: if (featureFlags.isEnabled("new-checkout", user)) { newPath() } else { oldPath() }
        ↓ (SDK evaluates the flag in real time from Harness FF)
Flip the flag in Harness → behavior changes instantly, no deploy
```
- SDKs for many languages; flag state served from Harness; **real-time** updates.
- **Governance** — approvals on flag changes, audit, scheduled flips.

> 💡 **Harness Feature Flags toggle features at runtime per user/segment/environment without deploying — decoupling deploy from release. Use them for progressive rollout (1%→100%), an instant kill switch for a bad feature, user/segment targeting and A/B tests, and merging incomplete work behind a flag for trunk-based development.**

### 🔹 One-line interview answer
> *"Harness Feature Flags is a feature-management module that lets me turn features on or off at runtime — for specific users, segments, or environments — without deploying code, so it decouples deployment from release. I use it for progressive rollout, enabling a feature for one percent of users, then ten, then everyone, or just for beta testers; as an instant kill switch, since flipping a flag off is far faster than a rollback or redeploy if a feature misbehaves; for targeting and A/B tests by user, region, or environment; and to support trunk-based development by merging incomplete work behind an off flag safely. In the code I wrap the feature in an is-enabled check that an SDK evaluates in real time against Harness, so flipping the flag changes behavior instantly with no deploy, and flag changes can have approvals and audit for governance. It's the classic 'ship dark, release later' capability."*

---

<a id="q377"></a>
## Q377. What is Harness Cloud Cost Management (CCM)?

### 🔹 Definition
**Harness Cloud Cost Management (CCM)** is the **FinOps module** — it gives **cost visibility, analysis, and optimization** across clouds (Azure/AWS/GCP) and Kubernetes, with features to **automatically reduce spend**.

### 🔹 Key capabilities
| Capability | What it does |
|---|---|
| **Cost visibility / Perspectives** | Break down and group cloud + **K8s cost** by team/app/namespace/label |
| **Cluster cost (K8s)** | Attribute AKS/cluster cost down to **workload/namespace** (idle vs used) |
| **AutoStopping** | **Automatically stop idle resources** (non-prod VMs/instances) and **restart on demand** → big savings (Q309 idea, automated) |
| **Recommendations** | Rightsizing (VMs, K8s requests/limits), commitment (reserved/savings plans) |
| **Budgets & anomalies** | Budgets, alerts, **anomaly detection** on spikes |
| **Governance** | Asset governance / policies to enforce cost rules |

### 🔹 The standout: AutoStopping
- **AutoStopping rules** put idle resources (dev VMs, instances) to sleep when not in use and **transparently restart** them on the next request (via a proxy/DNS) — cutting non-prod spend dramatically **without** developers managing it.

### 🔹 Why it matters
- **FinOps built into the delivery platform** — visibility (where money goes, incl. K8s), **actionable recommendations** (rightsizing), and **automated savings** (AutoStopping) in one place, tied to the teams/apps that own the cost.

> 💡 **Harness CCM is the FinOps module: cost visibility and Perspectives across cloud + Kubernetes (attributing K8s cost to namespaces/workloads), rightsizing and commitment recommendations, budgets with anomaly detection, and AutoStopping — which sleeps idle non-prod resources and transparently restarts them on demand for major savings.**

### 🔹 One-line interview answer
> *"Harness Cloud Cost Management is the FinOps module — it gives cost visibility and optimization across Azure, AWS, GCP, and Kubernetes. I get Perspectives to break down and group spend by team, app, or namespace, including attributing Kubernetes cluster cost down to the workload and namespace level, which is normally hard to see. It provides rightsizing recommendations for VMs and Kubernetes requests and limits, commitment recommendations for reserved instances or savings plans, and budgets with anomaly detection on spikes. The standout feature is AutoStopping, which automatically puts idle non-production resources to sleep and transparently restarts them on the next request via a proxy, cutting non-prod spend dramatically without developers having to manage it. So it's FinOps built right into the delivery platform — visibility, actionable recommendations, and automated savings tied to the teams that own the cost."*

---

<a id="q378"></a>
## Q378. How do you implement approvals and governance (Policy as Code / OPA) in Harness?

### 🔹 Definition
Harness enforces governance two ways:
- **Approvals** — **manual gates** (Harness UI approval, or **Jira/ServiceNow** integration) that pause a pipeline until approved.
- **Policy as Code** — **OPA (Open Policy Agent) policies in Rego** evaluated against pipelines/resources to **enforce rules automatically** (the Harness **Policy Engine**).

### 🔹 Approvals
| Type | How |
|---|---|
| **Manual (Harness) approval** | An **Approval stage/step** — named approvers/user groups must approve; timeout; inputs shown |
| **Jira / ServiceNow** | Gate on a **ticket** state (e.g. change request approved) — enterprise change management |
| **Custom** | Approve via API/webhook |

### 🔹 Policy as Code (OPA Policy Engine)
- Write **Rego policies** (e.g. "every deployment must have a verification step", "no deploy to prod without an approval", "only approved connectors", "required labels/limits").
- **Attach policies to events** (on pipeline save, on run) → evaluated automatically; **warn or block** (like Sentinel soft/hard — Q235).
- **Centralized governance** across all pipelines/projects — consistency + compliance.

### 🔹 Example policies
- "Pipelines **must include a Continuous Verification step**."
- "Prod deployments **require an approval stage**."
- "No container runs as **root** / images must come from **approved registries**."

> 💡 **Harness governance = Approvals (manual Harness approval stages, or Jira/ServiceNow ticket gates) + Policy as Code via the OPA Policy Engine — Rego policies evaluated on pipeline save/run that warn or block (e.g. 'prod needs an approval', 'must have a verify step', 'only approved registries'). Centralized, automated enforcement like Sentinel in Terraform.**

### 🔹 One-line interview answer
> *"Two complementary mechanisms. Approvals are manual gates — a Harness Approval stage where named approvers or user groups must sign off with a timeout, or an integration with Jira or ServiceNow so the pipeline waits on a change-request ticket being approved, which fits enterprise change management. Governance beyond that is Policy as Code through the OPA Policy Engine: I write Rego policies — like 'every prod deployment must have an approval stage', 'pipelines must include a Continuous Verification step', or 'images must come from approved registries and not run as root' — and attach them to events like pipeline save or run, where they're evaluated automatically and either warn or block, similar to Sentinel's soft and hard enforcement in Terraform. That gives centralized, automated, consistent governance across all projects and pipelines, rather than relying on each team to remember the rules."*

---

<a id="q379"></a>
## Q379. How do you deploy to AKS/Kubernetes with Harness?

### 🔹 Definition
Deploy to AKS via a **CD Deployment stage** — defining a **Service** (manifests/Helm + image), an **Environment** + **Infrastructure Definition** (the AKS cluster + namespace via a **Connector**), executed by a **Delegate** in/near the cluster, with a **strategy** (canary/blue-green) + **Continuous Verification** + **auto-rollback**. Or use **Harness GitOps** (Argo CD, pull-based).

### 🔹 Pipeline-based (push) flow
```
Service: myapp (K8s manifests / Helm, image from ACR)
Environment: prod  +  Infra Def: AKS "prod-cluster" / namespace "myapp" (via K8s/Azure Connector)
        ↓ (Delegate in the cluster executes)
Deployment stage: strategy = canary
   Phase 1 (25%) → Verify (CV: Prometheus/Azure Monitor) → healthy?
        ✅ → 50% → 100%      ❌ → AUTO-ROLLBACK
```

### 🔹 Key points
| Aspect | Detail |
|---|---|
| **Service** | K8s manifests, **Helm**, or **Kustomize**; image from **ACR** (via Connector) |
| **Infra** | **AKS cluster + namespace** via a Kubernetes or Azure Connector (Q364) |
| **Delegate** | Runs **in/near the cluster** (private AKS reachable — Q363) |
| **Strategy** | Rolling/**canary**/blue-green with phases (Q368) |
| **Verification** | **CV** after phases (Q369) → **auto-rollback** (Q370) |
| **Auth** | Connector via **managed identity/OIDC**; least-privilege K8s **Role** (not cluster-admin) |
| **GitOps option** | **Harness GitOps (Argo CD)** pull-based instead of push (Q371) |

> 💡 **Define a Service (Helm/manifests + ACR image), an Environment + Infrastructure Definition (AKS cluster + namespace via a Connector), and a Deployment stage with a canary/blue-green strategy + Continuous Verification + auto-rollback, executed by a Delegate in the cluster — or use Harness GitOps (Argo CD, pull-based). Auth via managed identity, least-privilege K8s Role.**

### 🔹 One-line interview answer
> *"The pipeline-based way: I define a Service with the Kubernetes manifests or Helm chart and the image from ACR, an Environment like prod, and an Infrastructure Definition pointing at the specific AKS cluster and namespace through a Kubernetes or Azure Connector. A Delegate running in or near the cluster executes the deployment — which also means it can reach a private AKS cluster. The Deployment stage uses a strategy like canary, and after each phase Continuous Verification analyzes metrics from Prometheus or Azure Monitor and auto-rolls-back if unhealthy before full rollout. Auth is via managed identity or OIDC with a least-privilege Kubernetes Role rather than cluster-admin. Alternatively, and closer to my background, I'd use Harness GitOps, which is Argo CD under the hood — the pipeline updates the manifest in Git and the GitOps Agent reconciles it into AKS, pull-based. So I'd choose push-with-CV for intelligent verified rollouts or GitOps-pull for the self-healing Argo model, both with least-privilege auth."*

---

<a id="q380"></a>
## Q380. How does Harness compare to Azure DevOps / Argo CD, and when would you choose it?

### 🔹 "How to answer in the interview"
A **judgment + honesty** question — especially since you're **stronger in Azure DevOps/Argo CD**. Acknowledge your existing tools, map Harness onto them, and frame Harness's **differentiators** (verification, auto-rollback, unified platform) with honest **trade-offs**.

### 🔹 The comparison
| Dimension | **Azure DevOps** | **Argo CD** | **Harness** |
|---|---|---|---|
| Scope | CI/CD + repos/boards/artifacts | **GitOps CD only** (K8s) | **Unified platform** (CI/CD/GitOps/FF/cost/security) |
| CD model | Pipeline (push) | **GitOps (pull)** | **Both** (pipeline + GitOps, embeds Argo CD) |
| Verification | Manual / custom gates | None built-in | **AI/ML Continuous Verification** ⭐ |
| Rollback | Manual / scripted | `git revert` reconcile | **Automated (on CV/failure)** ⭐ |
| Governance | Environments/approvals | RBAC | **OPA Policy-as-Code** + approvals |
| Cost | — | — | **Built-in CCM/FinOps** ⭐ |
| Feature flags | — | — | **Built-in FF** |

### 🔹 When to choose Harness
- **Want intelligent, low-risk deployments** — **Continuous Verification + automated rollback** materially reduce release risk/MTTR (its biggest value).
- **Want one unified platform** — CI, CD, GitOps, feature flags, cost, and security governance **in one tool** with consistent RBAC/policy — vs stitching Azure DevOps + Argo CD + separate FinOps/FF tools.
- **Strong governance needs** — centralized **OPA policy-as-code** across all delivery.
- **Already on Argo CD** — Harness **builds on it**, so you keep the model and gain the platform.

### 🔹 Honest trade-offs
- **Cost/licensing** (commercial platform vs open-source Argo CD / included Azure DevOps).
- **Another platform to learn/operate**; Azure DevOps + Argo CD may be **enough** for many teams.
- **Lock-in** considerations.

### 🔹 The recommendation
> *"If a team wants verified, auto-rolling-back deployments and a single governed platform spanning CI→CD→flags→cost, Harness is compelling — and since it's built on Argo CD, my GitOps experience transfers directly. If the team's happy with Azure DevOps + Argo CD and doesn't need CV/unified-platform/FinOps, that stack is perfectly good and cheaper. I'd pilot Harness on one service, prove the Continuous Verification + auto-rollback value, then expand."*

> 💡 **Azure DevOps = CI/CD suite (push); Argo CD = GitOps CD (pull); Harness = unified platform doing both (embeds Argo CD) plus AI/ML Continuous Verification, automated rollback, OPA governance, feature flags, and FinOps. Choose Harness for low-risk verified deployments and one governed platform; trade-offs are cost, another tool to run, and lock-in — pilot then expand.**

### 🔹 One-line interview answer
> *"I'd be honest that I'm stronger in Azure DevOps and Argo CD, and map Harness onto them. Azure DevOps is a CI/CD suite doing push-based pipelines; Argo CD is pull-based GitOps CD for Kubernetes; Harness is a unified platform that does both — it actually embeds Argo CD for its GitOps — and adds its real differentiators: AI/ML Continuous Verification that analyzes metrics after a deploy, automated rollback on anomaly, OPA policy-as-code governance, built-in feature flags, and built-in FinOps cost management. So I'd choose Harness when a team wants intelligent, low-risk deployments — CV plus auto-rollback genuinely cut release risk and MTTR — and wants one governed platform spanning CI, CD, flags, cost, and security rather than stitching several tools together. The honest trade-offs are licensing cost versus open-source Argo CD or included Azure DevOps, another platform to learn and operate, and some lock-in — so if a team is happy with Azure DevOps plus Argo CD and doesn't need verification or the unified platform, that stack is perfectly good and cheaper. My approach would be to pilot Harness on one service, prove the Continuous Verification and auto-rollback value, and expand from there — and because it's built on Argo CD, my GitOps experience transfers directly."*

---
