# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 15: CI/CD and Azure DevOps Pipelines

> **⭐ High-priority section (30 questions).** Azure DevOps (Pipelines, Repos, Boards, Artifacts), pipeline-as-code (YAML), build/release, environments & approvals, service connections, and modern CI/CD patterns — core to the role.
> **Format per question:** Definition → Explanation → Example → One-line interview answer.
> 💡 You know CI/CD deeply from **Jenkins + AWS + Argo CD**. The concepts transfer 1:1; Azure DevOps differs mainly in naming (stages/jobs/steps, service connections, environments) and tight Entra/Azure integration. Bridge notes map Jenkins↔Azure DevOps.

---

## 📑 Table of Contents — Section 15

- [Q331. What is Azure DevOps, and what are its main services?](#q331)
- [Q332. What is the difference between classic (UI) pipelines and YAML pipelines?](#q332)
- [Q333. Explain the structure of a YAML pipeline (stages, jobs, steps, tasks).](#q333)
- [Q334. What are pipeline triggers (CI, PR, scheduled, pipeline-completion)?](#q334)
- [Q335. What are agents and agent pools (Microsoft-hosted vs self-hosted)?](#q335)
- [Q336. What are service connections, and how do you authenticate to Azure securely?](#q336)
- [Q337. How do you manage variables, variable groups and secrets in pipelines?](#q337)
- [Q338. What are environments, and how do approvals and checks work?](#q338)
- [Q339. How do you implement a multi-stage build → test → deploy pipeline?](#q339)
- [Q340. What are deployment strategies in Azure DevOps (runOnce, rolling, canary)?](#q340)
- [Q341. How do you implement blue-green and canary deployments?](#q341)
- [Q342. What are pipeline templates, and how do you reuse pipeline logic?](#q342)
- [Q343. What are artifacts, and how do you publish and consume them?](#q343)
- [Q344. What is Azure Artifacts, and how do you manage package feeds?](#q344)
- [Q345. How do you build and push container images in a pipeline?](#q345)
- [Q346. How do you deploy to AKS from a pipeline?](#q346)
- [Q347. How do you integrate Terraform into an Azure DevOps pipeline?](#q347)
- [Q348. How do you implement quality gates (tests, coverage, security scans)?](#q348)
- [Q349. How do you secure a CI/CD pipeline (secrets, least privilege, supply chain)?](#q349)
- [Q350. What is the difference between CI, CD (delivery) and CD (deployment)?](#q350)
- [Q351. How does Azure DevOps compare to GitHub Actions?](#q351)
- [Q352. What is GitOps, and how does Argo CD fit with Azure pipelines?](#q352)
- [Q353. How do you handle rollback in a deployment pipeline?](#q353)
- [Q354. How do you speed up slow pipelines (caching, parallelism, incremental)?](#q354)
- [Q355. How do you manage branching strategy and PR policies?](#q355)
- [Q356. How do you promote a build across Dev → QA → Prod?](#q356)
- [Q357. How do you implement approvals and manual intervention in a pipeline?](#q357)
- [Q358. How do you debug a failing pipeline?](#q358)
- [Q359. How do you handle database migrations in a deployment pipeline?](#q359)
- [Q360. Design a secure, production-grade CI/CD pipeline for a microservice on AKS.](#q360)

---

<a id="q331"></a>
## Q331. What is Azure DevOps, and what are its main services?

### 🔹 Definition
**Azure DevOps** is Microsoft's **end-to-end DevOps platform** — a suite of integrated services covering the whole software lifecycle from planning to deployment and packages.

### 🔹 The five services
| Service | Purpose |
|---|---|
| **Azure Repos** | **Git repositories** — source control, branches, PRs, branch policies |
| **Azure Pipelines** | **CI/CD** — build, test, deploy (YAML or classic), any language/platform |
| **Azure Boards** | **Work tracking** — backlogs, sprints, Kanban, work items (Agile/Scrum) |
| **Azure Test Plans** | **Test management** — manual + exploratory testing |
| **Azure Artifacts** | **Package management** — feeds for npm, NuGet, Maven, Python, universal |

### 🔹 Context
- Fully integrated (a PR in Repos links a Boards work item and triggers a Pipeline), with **Entra ID** auth and tight **Azure** integration.
- **Azure DevOps Services** (SaaS) vs **Azure DevOps Server** (self-hosted).
- Overlaps with **GitHub** (Microsoft owns both); many teams now mix (Repos+Pipelines, or GitHub+Actions — Q351).

> 💡 **Azure DevOps is Microsoft's end-to-end DevOps suite: Azure Repos (Git), Pipelines (CI/CD), Boards (work tracking), Test Plans (testing), and Artifacts (package feeds) — integrated, Entra-authenticated, with deep Azure integration. SaaS (Services) or self-hosted (Server).**

### 🔹 One-line interview answer
> *"Azure DevOps is Microsoft's end-to-end DevOps platform — five integrated services covering the whole lifecycle. Azure Repos is Git source control with branches, pull requests, and branch policies. Azure Pipelines is CI/CD — build, test, and deploy in YAML or the classic UI, for any language or platform. Azure Boards is Agile work tracking with backlogs, sprints, and Kanban. Azure Test Plans is test management. And Azure Artifacts is package management with feeds for npm, NuGet, Maven, and Python. They're tightly integrated — a pull request can link a Boards work item and trigger a pipeline — with Entra ID authentication and deep Azure integration. It comes as the SaaS Azure DevOps Services or the self-hosted Server, and it overlaps with GitHub since Microsoft owns both."*

---

<a id="q332"></a>
## Q332. What is the difference between classic (UI) pipelines and YAML pipelines?

### 🔹 Definition
- **Classic pipelines** — defined through a **visual UI/designer** in the Azure DevOps portal; configuration lives **in the service**, not the repo.
- **YAML pipelines** — defined as **code** in a YAML file (`azure-pipelines.yml`) **in the repo** — **pipeline-as-code**, the modern recommended approach.

### 🔹 The difference
| | **Classic (UI)** | **YAML** |
|---|---|---|
| Defined in | Portal UI designer | **YAML file in the repo** |
| Version-controlled | No (in the service) | **Yes** (with the code) |
| Review | No PR review of changes | **PR-reviewed** like code |
| Reuse | Task groups | **Templates** (Q342) |
| Branching | One definition | **Per-branch** (pipeline travels with the branch) |
| Status | Legacy (release UI still common) | **Recommended / modern** |

### 🔹 Why YAML wins
- **Pipeline-as-code** — versioned, reviewed, diffed, rolled back **with the application code**; reproducible; travels per-branch; reusable via templates. Classic is being phased toward YAML (though classic **release** pipelines are still seen for some CD).

> 💡 **Classic pipelines are defined in a portal UI with config stored in the service; YAML pipelines are defined as code in a repo file — pipeline-as-code that's versioned, PR-reviewed, reusable via templates, and travels per-branch. YAML is the modern recommended approach.**

### 🔹 One-line interview answer
> *"Classic pipelines are built in a visual UI designer in the portal, with the configuration stored in the service rather than the repo. YAML pipelines are defined as code in an azure-pipelines.yml file in the repository — pipeline-as-code. YAML is the modern, recommended approach because the pipeline is version-controlled alongside the application, so changes are PR-reviewed, diffed, and rolled back like any code; it travels per-branch, so a feature branch can test pipeline changes; and it's reusable through templates. Classic pipelines aren't version-controlled or reviewable and rely on task groups for reuse. So I default to YAML, though I still occasionally see classic release pipelines for some CD setups."*

---

<a id="q333"></a>
## Q333. Explain the structure of a YAML pipeline (stages, jobs, steps, tasks).

### 🔹 Definition
A YAML pipeline is a **hierarchy**: **Pipeline → Stages → Jobs → Steps (Tasks/scripts)** — each level a unit of organization and execution.

### 🔹 The hierarchy
| Level | What it is |
|---|---|
| **Pipeline** | The whole definition (one YAML file) |
| **Stage** | A major phase (Build, Test, Deploy) — can have **dependencies, approvals** |
| **Job** | A unit that runs on a **single agent**; jobs in a stage run **in parallel** by default |
| **Step** | A single action within a job — a **task** (prebuilt) or a **script** |
| **Task** | A prebuilt reusable step (e.g. `Docker@2`, `AzureCLI@2`) |

### 🔹 Example
```yaml
trigger: [main]
stages:
  - stage: Build
    jobs:
      - job: compile
        pool: { vmImage: ubuntu-latest }
        steps:
          - task: Docker@2             # a task
            inputs: { command: build, repository: myapp }
          - script: echo "done"        # a script step
  - stage: Deploy
    dependsOn: Build                   # stage dependency
    jobs:
      - deployment: deployProd         # a DEPLOYMENT job (targets an environment)
        environment: prod
        strategy: { runOnce: { deploy: { steps: [ ... ] } } }
```

### 🔹 Key points
- **Stages** run **sequentially by default** (control with `dependsOn`); **jobs** in a stage run **in parallel** (control with `dependsOn`); **steps** run **sequentially**.
- A **deployment job** (vs a regular job) targets an **environment** (approvals/history — Q338).
- Each **job** gets its **own agent/workspace** (fresh).

> 💡 **Hierarchy: Pipeline → Stages (major phases, with dependencies/approvals) → Jobs (run on one agent, parallel within a stage) → Steps (tasks or scripts, sequential). Stages run in order via dependsOn; a deployment job targets an environment for approvals and history.**

### 🔹 One-line interview answer
> *"A YAML pipeline is a four-level hierarchy. The pipeline is the whole file. Stages are major phases like Build, Test, and Deploy, and they can have dependencies and approval gates. Jobs live in a stage, each runs on a single agent with its own fresh workspace, and jobs in a stage run in parallel by default. Steps are the individual actions within a job, run sequentially, and each step is either a prebuilt task like Docker or AzureCLI, or an inline script. Stages run in order controlled by dependsOn, jobs parallelize unless I set dependsOn, and steps are always sequential. A special deployment job, rather than a regular job, targets an environment, which is what gives me approvals and deployment history."*

---

<a id="q334"></a>
## Q334. What are pipeline triggers (CI, PR, scheduled, pipeline-completion)?

### 🔹 Definition
**Triggers** define **what automatically starts a pipeline run**. Azure Pipelines has several types:
| Trigger | Fires when | Example |
|---|---|---|
| **CI trigger** (`trigger`) | A **push/commit** to specified branches/paths | Push to `main` → build |
| **PR trigger** (`pr`) | A **pull request** targets specified branches | PR to `main` → validation build |
| **Scheduled** (`schedules`) | On a **cron schedule** | Nightly build at 2am |
| **Pipeline-completion** (`resources.pipelines`) | Another **pipeline completes** | CI pipeline done → trigger CD pipeline |
| **Resource triggers** | A **container image / repo / package** changes | New base image → rebuild |

### 🔹 Examples
```yaml
trigger:                    # CI
  branches: { include: [main, release/*] }
  paths: { include: [src/*] }        # only when src changes

pr:                         # PR validation
  branches: { include: [main] }

schedules:                  # nightly
  - cron: "0 2 * * *"
    branches: { include: [main] }
    always: true
```

### 🔹 Key points
- **Path filters** — trigger only when relevant files change (monorepo efficiency).
- **PR triggers** for Azure Repos are configured via **branch policies** (build validation); for GitHub via the `pr` block.
- **Pipeline-completion** chains CI → CD.
- **`batch: true`** to batch rapid commits into one run.

> 💡 **Triggers start runs automatically: CI (push to branches/paths), PR (pull request validation), scheduled (cron, e.g. nightly), pipeline-completion (chain CI→CD), and resource triggers (image/repo change). Use path filters for monorepos and batch to coalesce rapid commits.**

### 🔹 One-line interview answer
> *"Triggers define what automatically starts a run. A CI trigger fires on a push to specified branches, and I add path filters so it only runs when relevant files change — important in a monorepo. A PR trigger runs a validation build when a pull request targets a branch; for Azure Repos that's configured through branch policies as build validation. Scheduled triggers run on a cron schedule, like a nightly build. Pipeline-completion triggers start one pipeline when another finishes, which is how I chain a CI pipeline into a separate CD pipeline. And resource triggers fire when a container image, repo, or package changes — like rebuilding on a new base image. I also use batch to coalesce rapid commits into a single run."*

---

<a id="q335"></a>
## Q335. What are agents and agent pools (Microsoft-hosted vs self-hosted)?

### 🔹 Definition
An **agent** is the **machine that runs pipeline jobs**. An **agent pool** is a **group of agents** a pipeline draws from. Two kinds:
- **Microsoft-hosted** — agents **managed by Microsoft**, fresh VM per job, preinstalled tools, no maintenance.
- **Self-hosted** — agents **you provision and manage** (VM/container/on-prem), full control.

### 🔹 Microsoft-hosted vs self-hosted
| | **Microsoft-hosted** | **Self-hosted** |
|---|---|---|
| Managed by | Microsoft | **You** |
| Freshness | **Clean VM per job** | Persistent (your setup) |
| Tools | Preinstalled (many images) | **You install** |
| Network | Public (Azure) | **Can reach private resources** (your VNet) |
| Caching | Limited (fresh each time) | **Persistent cache** (faster) |
| Cost/limits | Per-minute, parallel-job limits | Your infra cost |
| Use | Standard public builds | **Private networks, custom tools, long builds, caching** |

### 🔹 When self-hosted
- Jobs must reach **private resources** (private AKS, private DBs, on-prem) — no public access.
- **Custom/large toolchains**, **persistent caches** for speed, **specific OS/hardware**, or cost control at scale.
- Run as **VMs, containers, VMSS (scale-set agents)**, or on AKS.

> 💡 **An agent is the machine that runs jobs; an agent pool is a group of them. Microsoft-hosted agents are managed by Microsoft with a fresh VM and preinstalled tools per job (zero maintenance); self-hosted agents are ones you provision and manage — needed to reach private networks, use custom tools/caches, or control cost. Scale-set agents auto-scale self-hosted pools.**

> 💡 **Jenkins→Azure:** Agent pool ≈ Jenkins agents/nodes; self-hosted agent ≈ a Jenkins build node you manage.

### 🔹 One-line interview answer
> *"An agent is the machine that actually runs a pipeline job, and an agent pool is a group of agents a pipeline draws from. Microsoft-hosted agents are fully managed by Microsoft — you get a clean VM per job with a huge set of preinstalled tools and zero maintenance, which is great for standard public builds, though you're subject to per-minute limits and get no persistent cache. Self-hosted agents are ones I provision and manage — as VMs, containers, or scale-set agents that auto-scale — and I use them when jobs must reach private resources like a private AKS cluster or an on-prem database, when I need custom or heavy toolchains, persistent caching for speed, or cost control at scale. It maps directly to Jenkins build nodes."*

---

<a id="q336"></a>
## Q336. What are service connections, and how do you authenticate to Azure securely?

### 🔹 Definition
A **service connection** is a **stored, managed credential/identity** in Azure DevOps that lets pipelines **authenticate to external systems** — most importantly to **Azure** (an **Azure Resource Manager service connection**), but also container registries, Kubernetes, GitHub, etc.

### 🔹 Azure RM service connection — auth methods (best → acceptable)
| Method | How | Secret stored? |
|---|---|---|
| **Workload identity federation (OIDC)** (best) | Pipeline presents an **OIDC token** → Entra **federated credential** → short-lived token (Q188/Q245) | **No** |
| **Managed identity** (self-hosted agent) | Agent's managed identity | No |
| **Service principal + secret** (legacy) | SP client ID/secret stored in the connection | Yes (rotate) |

### 🔹 Securing it
- **Prefer workload identity federation** — **no stored secret**, short-lived tokens, nothing to leak/rotate. The modern default for Azure service connections.
- **Least privilege** — the SP/identity gets only the **RBAC roles/scope** it needs (specific subscription/RG — Q195).
- **Scope the connection** to specific **pipelines** (not shared org-wide); require **approval** to use in sensitive pipelines.
- **Don't** expose connection internals in logs.

> 💡 **A service connection is a managed credential in Azure DevOps for authenticating pipelines to Azure and other systems. For Azure, prefer an ARM service connection using workload identity federation (OIDC) — short-lived tokens, no stored secret — least-privileged RBAC, scoped to specific pipelines, over a legacy service-principal secret.**

### 🔹 One-line interview answer
> *"A service connection is a managed, stored identity in Azure DevOps that lets pipelines authenticate to external systems — most importantly an Azure Resource Manager connection for deploying to Azure, but also to container registries, Kubernetes, and GitHub. For authenticating to Azure, the modern and most secure method is workload identity federation using OIDC: the pipeline presents a signed token, an Entra federated credential trusts it and returns a short-lived Azure token, so there's no secret stored in the connection at all, nothing to leak or rotate. On self-hosted agents I can use a managed identity instead; a service principal with a stored secret is the legacy fallback. I secure it with least-privilege RBAC scoped to the specific subscription or resource group, scope the connection to specific pipelines rather than sharing it org-wide, and require approval for sensitive ones."*

---

<a id="q337"></a>
## Q337. How do you manage variables, variable groups and secrets in pipelines?

### 🔹 Definition
- **Variables** — key-values used in a pipeline (inline, at pipeline/stage/job scope).
- **Variable groups** — **reusable sets of variables shared across pipelines**, managed in the **Library**; can be **linked to Azure Key Vault**.
- **Secrets** — sensitive variables, **encrypted and masked** in logs (marked secret, or sourced from **Key Vault**).

### 🔹 How
```yaml
variables:
  - group: shared-config          # a variable GROUP from the Library
  - name: buildConfig             # an inline variable
    value: Release

steps:
  - script: echo $(buildConfig)   # use a variable
  - script: deploy --key $(apiKey)  # secret (masked in logs)
```

### 🔹 Secrets handling
| Mechanism | How |
|---|---|
| **Secret variable** | Marked **secret** in UI/group → **encrypted, masked** in logs; not decrypted into env unless mapped |
| **Key Vault-linked variable group** | Variables **pulled from Key Vault** at runtime (best — centralized, rotated, RBAC) |
| **Map secrets explicitly** | `env: { API_KEY: $(apiKey) }` to expose to a script (deliberate) |

### 🔹 Best practices
- **Secrets from Key Vault** (via a KV-linked variable group) — centralized, rotatable, RBAC'd, never in the repo (Q349).
- **Mask** secrets (never `echo` them); Azure DevOps auto-masks known secrets in logs.
- **Scope** variables appropriately; use **runtime parameters** for typed inputs.

> 💡 **Variables are key-values at pipeline/stage/job scope; variable groups are reusable variable sets in the Library, ideally linked to Key Vault so secrets are pulled at runtime; secret variables are encrypted and masked in logs. Prefer Key Vault-linked groups, never commit secrets, and don't echo them.**

### 🔹 One-line interview answer
> *"Variables are key-values I define inline or at pipeline, stage, or job scope. Variable groups are reusable sets of variables stored in the Library and shared across pipelines — and crucially they can be linked to Azure Key Vault, so the values are pulled from the vault at runtime. Secrets are sensitive variables that are encrypted and automatically masked in logs. My best practice is to source secrets from a Key Vault-linked variable group so they're centralized, rotatable, and RBAC-controlled, never committed to the repo, and only explicitly mapped into a script's environment when a step genuinely needs them. I never echo secrets, Azure DevOps masks known ones in logs anyway, and I scope variables tightly and use typed runtime parameters for inputs."*

---

<a id="q338"></a>
## Q338. What are environments, and how do approvals and checks work?

### 🔹 Definition
An **environment** in Azure Pipelines is a **named deployment target** (e.g. `dev`, `prod`) that a **deployment job** targets — giving **deployment history, traceability, and governance controls (approvals & checks)**.

### 🔹 What environments provide
| Feature | Benefit |
|---|---|
| **Deployment history** | What was deployed, when, by which run — per environment |
| **Approvals** | **Manual approval** required before a deployment proceeds |
| **Checks** | Automated gates: **branch control, business hours, invoke REST/Function, Azure Monitor alerts, required template, exclusive lock** |
| **Resources** | Can represent K8s namespaces / VMs for targeted deploys + health |
| **Security** | Who can deploy to this environment (RBAC) |

### 🔹 Approvals & checks
- **Approvals** — named **approvers** must **approve** before the deployment job runs (e.g. prod needs a lead's sign-off).
- **Checks** run **automatically** and must pass:
  - **Branch control** (only deploy from `main`), **business hours** (deploy windows), **Azure Monitor** (no active alerts), **Invoke REST/Function** (custom gate), **required template** (must use an approved pipeline template), **exclusive lock** (serialize deployments).

```yaml
jobs:
  - deployment: deployProd
    environment: prod          # approvals/checks attach to THIS environment
    strategy: { runOnce: { deploy: { steps: [...] } } }
```

> 💡 **An environment is a named deployment target a deployment job targets, giving deployment history, RBAC, and governance via approvals (named approvers must sign off) and checks (automated gates: branch control, business hours, Azure Monitor health, invoke REST/Function, exclusive lock). Attach approvals/checks to prod for controlled releases.**

### 🔹 One-line interview answer
> *"An environment is a named deployment target like dev or prod that a deployment job targets, and it gives me three things: deployment history showing what was deployed when and by which run, RBAC over who can deploy to it, and governance through approvals and checks. Approvals are manual gates — named approvers must sign off before the deployment proceeds, which I put on prod. Checks are automated gates that must pass — branch control so I only deploy from main, business-hours windows, an Azure Monitor check so I don't deploy while there's an active alert, invoke-REST or Function for a custom gate, a required-template check, and an exclusive lock to serialize deployments. So the environment is where I enforce controlled, auditable releases, especially for production."*

---

<a id="q339"></a>
## Q339. How do you implement a multi-stage build → test → deploy pipeline?

### 🔹 Definition
A **multi-stage YAML pipeline** splits the flow into **sequential stages** — typically **Build → Test → Deploy (per environment)** — each depending on the previous, with the deploy stages targeting **environments** with approvals.

### 🔹 Structure
```yaml
trigger: [main]
stages:
  - stage: Build
    jobs:
      - job: build
        steps:
          - script: docker build -t $(image):$(Build.BuildId) .
          - task: PublishPipelineArtifact@1       # pass artifact forward

  - stage: Test
    dependsOn: Build
    jobs:
      - job: test
        steps:
          - script: pytest --junitxml=results.xml
          - task: PublishTestResults@2

  - stage: Deploy_Dev
    dependsOn: Test
    jobs:
      - deployment: dev
        environment: dev
        strategy: { runOnce: { deploy: { steps: [ ... ] } } }

  - stage: Deploy_Prod
    dependsOn: Deploy_Dev
    jobs:
      - deployment: prod
        environment: prod        # ← approval gate here
        strategy: { runOnce: { deploy: { steps: [ ... ] } } }
```

### 🔹 Key points
- **Stages sequential** via `dependsOn`; a failing stage **stops** the pipeline.
- **Build once, deploy many** — build an **artifact/image once**, then **promote the same artifact** through environments (Q356).
- **Deploy stages target environments** → approvals/checks per env (prod gated — Q338).
- **Tests/quality gates** before deploy (Q348).

> 💡 **A multi-stage YAML pipeline chains Build → Test → Deploy_Dev → Deploy_Prod with dependsOn; build the artifact/image once in Build and promote the same one through environments, with deploy stages targeting environments so prod gets an approval gate. A failing stage halts the pipeline.**

### 🔹 One-line interview answer
> *"I use a multi-stage YAML pipeline with sequential stages linked by dependsOn — typically Build, Test, Deploy to Dev, then Deploy to Prod. The Build stage compiles and builds the container image once and publishes it as a pipeline artifact. The Test stage runs unit and integration tests and publishes results, and if it fails the pipeline stops. Then the deploy stages each target an environment — dev deploys automatically, and prod targets an environment with an approval gate so a lead signs off before release. The key principle is build once, deploy many: I build the image once and promote that exact same image through each environment rather than rebuilding, so what I tested is what ships. Quality gates and security scans sit before the deploy stages."*

---

<a id="q340"></a>
## Q340. What are deployment strategies in Azure DevOps (runOnce, rolling, canary)?

### 🔹 Definition
A **deployment job's `strategy`** defines **how** the deployment rolls out, with built-in lifecycle hooks (`preDeploy`, `deploy`, `routeTraffic`, `postRouteTraffic`, `on: { success, failure }`):
| Strategy | How it deploys |
|---|---|
| **`runOnce`** | Deploy **once**, straightforwardly (the simplest/default) |
| **`rolling`** | Replace instances in **batches** (e.g. 20% at a time) — gradual, limits blast radius |
| **`canary`** | Deploy to a **small subset first**, evaluate, then **increase** — safest for risk |

### 🔹 Example
```yaml
- deployment: web
  environment: prod
  strategy:
    canary:
      increments: [10, 50]        # 10% → 50% → 100%
      deploy:
        steps: [ ... ]
      postRouteTraffic:
        steps: [ ... ]            # run health checks between increments
      on:
        failure: { steps: [ ... ] }   # auto-rollback hook
```

### 🔹 The lifecycle hooks
- **`preDeploy`** → **`deploy`** → **`routeTraffic`** → **`postRouteTraffic`** → **`on.success`/`on.failure`** — so you can **health-check** and **roll back** at defined points.
- **`rolling`/`canary`** need appropriate **targets** (VMs/VMSS/K8s) to shift traffic incrementally.

> 💡 **A deployment job's strategy controls rollout: runOnce (deploy once, simplest), rolling (replace in batches to limit blast radius), canary (small subset first, then increase). All share lifecycle hooks — preDeploy, deploy, routeTraffic, postRouteTraffic, on.success/failure — for health checks and auto-rollback.**

### 🔹 One-line interview answer
> *"A deployment job's strategy controls how the rollout happens. runOnce deploys once, straightforwardly — the default. Rolling replaces instances in batches, say twenty percent at a time, so the blast radius is limited and the old version keeps serving during the update. Canary deploys to a small subset first — say ten percent — evaluates health, then increases to fifty and a hundred percent, which is the safest for risky changes. All three share the same lifecycle hooks — preDeploy, deploy, routeTraffic, postRouteTraffic, and on-success or on-failure — so between increments I can run health checks and, on failure, trigger an automatic rollback. Rolling and canary need targets that can shift traffic incrementally, like VMSS or Kubernetes."*

---

<a id="q341"></a>
## Q341. How do you implement blue-green and canary deployments?

### 🔹 Definition
- **Blue-green** — run **two identical environments** (blue=current, green=new); deploy to green, **test**, then **switch all traffic** to green at once. Instant cutover + instant rollback (switch back).
- **Canary** — route a **small % of traffic** to the new version, **monitor**, then **gradually increase** to 100%. Gradual risk exposure.

### 🔹 Implementing on Azure
| Platform | Blue-green | Canary |
|---|---|---|
| **App Service** | **Deployment slots** — deploy to staging slot, **swap** (Q119) | Slot + **% traffic routing** |
| **AKS** | Two deployments + switch Service/Ingress; or **Argo Rollouts** | **Argo Rollouts** / Ingress weights / service mesh (Istio/Linkerd) |
| **VMSS** | Two scale sets behind LB; switch | Rolling/weighted |
| **Front Door / App Gateway / Traffic Manager** | Switch backend | **Weighted routing** to shift % |
| **Pipeline** | Deploy to green env → health check → route traffic | `canary` strategy increments (Q340) |

### 🔹 Blue-green (App Service slots) flow
```
Deploy new version → STAGING slot → warm up + smoke test
   ↓ (all good)
SWAP staging ↔ production   # instant cutover, old version now in staging
   ↓ (problem?)
SWAP back                    # instant rollback
```

### 🔹 Key points
- **Blue-green:** instant cutover + rollback, but **2× resources** during deploy; great with **App Service slots**.
- **Canary:** least risk (gradual), needs **traffic-splitting** (Front Door weights, Ingress, Argo Rollouts, service mesh) + **monitoring** to auto-promote/rollback.
- **Health checks + metrics** drive promotion/rollback in both.

> 💡 **Blue-green: two identical environments, deploy to green, test, switch all traffic at once (App Service slot swap is the classic Azure way) — instant cutover and rollback. Canary: shift a small traffic % to the new version, monitor, gradually increase (Front Door weights, AKS Ingress/Argo Rollouts/service mesh) — gradual risk. Both driven by health checks.**

### 🔹 One-line interview answer
> *"Blue-green runs two identical environments — blue is current, green is the new version. I deploy to green, warm it up and smoke-test it, then switch all traffic to green at once, with instant rollback by switching back. On Azure the classic implementation is App Service deployment slots: deploy to a staging slot, test, then swap it with production, which is an instant cutover, and swap back if there's a problem. Canary instead routes a small percentage of traffic to the new version, monitors health and metrics, then gradually increases to a hundred percent — implemented with Front Door or App Gateway weighted routing, or on AKS with Argo Rollouts, Ingress weights, or a service mesh. Blue-green gives instant cutover at the cost of double resources during deploy; canary gives the lowest risk but needs traffic-splitting and good monitoring to auto-promote or roll back."*

---

<a id="q342"></a>
## Q342. What are pipeline templates, and how do you reuse pipeline logic?

### 🔹 Definition
**Templates** are **reusable YAML fragments** you **reference** from pipelines — for **stages, jobs, steps, or variables** — so common logic is **defined once and reused** across pipelines (the proper reuse mechanism, not YAML anchors — Q323).

### 🔹 Types of templates
| Template type | Reuses |
|---|---|
| **Step template** | A set of **steps** (e.g. build-and-test steps) |
| **Job template** | Whole **jobs** |
| **Stage template** | Whole **stages** |
| **Variable template** | Shared **variables** |

### 🔹 How
```yaml
# templates/build.yml
parameters:
  - name: buildConfig
    default: Release
steps:
  - script: dotnet build -c ${{ parameters.buildConfig }}

# azure-pipelines.yml — consume it
steps:
  - template: templates/build.yml      # reuse
    parameters:
      buildConfig: Debug
```

### 🔹 Key points
- **Parameters** make templates flexible (typed inputs, defaults).
- **Reuse across repos** — reference templates in **another repo** via `resources: repositories` → a **central pipeline library**.
- **Governance** — a **"required template" check** (Q338) can **force** pipelines to use an approved template (security/standards).
- **DRY + consistency** — one place to update build/deploy logic for many services.

> 💡 **Templates are reusable YAML fragments (step/job/stage/variable) referenced with template: and parameterized — defining pipeline logic once and reusing it across pipelines and even repos (a central library). Parameters make them flexible, and a required-template check can enforce their use for governance.**

> 💡 **Jenkins→Azure:** Templates ≈ Jenkins shared libraries.

### 🔹 One-line interview answer
> *"Templates are reusable YAML fragments I reference from pipelines — they can cover steps, jobs, stages, or variables — so I define common logic once and reuse it everywhere, which is the proper reuse mechanism rather than YAML anchors. I parameterize them with typed inputs and defaults so they're flexible, and I can host them in a central repo and reference them from many pipelines via a repository resource, giving me a shared pipeline library — the equivalent of Jenkins shared libraries. That keeps things DRY and consistent, so I update build or deploy logic in one place for all services. And for governance, a required-template check can force pipelines to use an approved template, which enforces security and organizational standards across teams."*

---

<a id="q343"></a>
## Q343. What are artifacts, and how do you publish and consume them?

### 🔹 Definition
A **pipeline artifact** is a **file/package produced by one stage and shared with later stages or runs** — e.g. a built binary, a container image reference, Terraform plan, test results. It lets you **build once and reuse** downstream.

### 🔹 Publish & consume
```yaml
# PUBLISH (in Build stage)
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: $(Build.ArtifactStagingDirectory)
    artifact: drop

# CONSUME (in a later deployment job — auto-downloaded, or explicit)
- task: DownloadPipelineArtifact@2
  inputs:
    artifact: drop
    path: $(Pipeline.Workspace)/drop
```

### 🔹 Key points
- **Pipeline artifacts** (`PublishPipelineArtifact`) — fast, for **passing build output between stages/jobs** within/across runs. **Deployment jobs auto-download** artifacts.
- **Build artifacts** (older) vs **pipeline artifacts** (newer, faster) — prefer pipeline artifacts.
- **Build once, deploy many** — publish the build output **once**, consume the **same artifact** in each deploy stage (Q339/Q356) → what you tested is what ships.
- **Container images** go to a **registry (ACR)** rather than as a file artifact; the pipeline passes the **image tag**.

> 💡 **A pipeline artifact is build output published by one stage and consumed by later stages/runs (PublishPipelineArtifact / DownloadPipelineArtifact; deployment jobs auto-download). It enables build-once-deploy-many — the same artifact flows through every environment. Container images live in a registry (ACR), not as file artifacts.**

### 🔹 One-line interview answer
> *"A pipeline artifact is a file or package one stage produces and shares with later stages or runs — a built binary, a Terraform plan, test results. I publish it with the PublishPipelineArtifact task from the Build stage, and consume it with DownloadPipelineArtifact downstream, though deployment jobs download artifacts automatically. The important principle is build-once-deploy-many: I publish the build output once and consume that exact same artifact in each deploy stage, so what I tested is precisely what ships to production, with no rebuild drift. For container images specifically, those go to a registry like ACR rather than being stored as a file artifact, and the pipeline just passes the image tag forward."*

---

<a id="q344"></a>
## Q344. What is Azure Artifacts, and how do you manage package feeds?

### 🔹 Definition
**Azure Artifacts** is Azure DevOps's **package management** service — hosting **feeds** for **npm, NuGet, Maven, Python (PyPI), and universal packages** — a private, versioned registry for your org's packages plus a proxy/cache for public ones.

### 🔹 What it does
| Capability | Detail |
|---|---|
| **Private feeds** | Host your org's internal packages (shared libs, the CLI from Q298) |
| **Upstream sources** | **Proxy/cache public registries** (npmjs, PyPI, NuGet.org) — resilience + control |
| **Versioning** | Semantic versions; immutable published versions |
| **Views** | `@local`, `@prerelease`, `@release` — promote packages through quality gates |
| **Permissions** | Feed-level RBAC (who can read/publish) |
| **Retention** | Clean up old versions |

### 🔹 How you use it in a pipeline
```yaml
# Authenticate + restore from the feed
- task: NuGetAuthenticate@1
- script: pip install mypackage --index-url $(feedUrl)   # (with auth)
# Publish a package to the feed
- script: twine upload --repository-url $(feedUrl) dist/*
```

### 🔹 Key points
- **Internal package sharing** — publish shared libraries/tools to a private feed, consume across teams (Q298).
- **Upstream sources** cache public packages → builds survive public-registry outages + you vet what's cached.
- **Views + promotion** → gate packages (e.g. only `@release` consumed by prod).
- **Security** — scan packages; feed RBAC; immutable versions.

> 💡 **Azure Artifacts is package management for npm/NuGet/Maven/Python/universal — private versioned feeds for internal packages plus upstream caching of public registries (resilience + control), with views (@prerelease/@release) for promotion, feed RBAC, and retention. Authenticate in the pipeline to restore/publish.**

### 🔹 One-line interview answer
> *"Azure Artifacts is Azure DevOps's package management — it hosts feeds for npm, NuGet, Maven, Python, and universal packages. I use it two ways: as a private registry for my org's internal packages, like shared libraries or the automation CLI we publish and consume across teams, and as an upstream proxy that caches public registries like PyPI and npmjs, so builds survive a public-registry outage and I control and vet what gets cached. I manage quality with views — local, prerelease, and release — promoting a package through them so, for example, only release-view packages are consumed by production. Feeds have RBAC for who can read or publish, retention policies to clean up old versions, and immutable published versions. In a pipeline I authenticate to the feed and then restore or publish packages as normal."*

---

<a id="q345"></a>
## Q345. How do you build and push container images in a pipeline?

### 🔹 Definition
Use the **Docker task** (or `az acr build`) to **build** the image and **push** it to **Azure Container Registry (ACR)**, authenticated via a **service connection / managed identity** — tagging with a traceable version (build ID / git SHA).

### 🔹 How
```yaml
# Option A: Docker task (build + push)
- task: Docker@2
  inputs:
    containerRegistry: 'acr-service-connection'   # ACR service connection
    repository: 'myapp'
    command: 'buildAndPush'
    Dockerfile: '**/Dockerfile'
    tags: |
      $(Build.BuildId)
      $(Build.SourceVersion)       # git SHA — traceable

# Option B: build ON ACR (no local Docker needed)
- task: AzureCLI@2
  inputs:
    azureSubscription: 'azure-oidc-connection'
    inlineScript: az acr build -r myacr -t myapp:$(Build.BuildId) .
```

### 🔹 Key points
- **Tag meaningfully** — build ID + **git SHA** (traceable), and/or semver; **avoid `latest`** in prod (not pinned).
- **`az acr build`** builds **server-side in ACR** — no Docker daemon on the agent (good for hosted agents).
- **Auth** — ACR **service connection** or **managed identity** (`AcrPush` role — least privilege).
- **Scan the image** (Defender for Containers / Trivy) before pushing/deploying (Q348).
- **Multi-stage Dockerfile** for small, secure images; **don't bake secrets** into layers.

> 💡 **Use the Docker@2 task buildAndPush (or az acr build to build server-side in ACR) to build and push to ACR, authenticated via a service connection/managed identity with the AcrPush role, tagged with the build ID and git SHA for traceability (not latest). Scan the image before deploy.**

### 🔹 One-line interview answer
> *"I use the Docker task with the buildAndPush command pointing at an ACR service connection, or az acr build to build server-side in ACR so the agent doesn't even need a Docker daemon — which is handy on Microsoft-hosted agents. I tag images meaningfully with the build ID and the git commit SHA so every image is traceable back to its source, and I avoid the latest tag in production because it isn't pinned. Authentication is through an ACR service connection or a managed identity with just the AcrPush role for least privilege. I use a multi-stage Dockerfile for a small, secure image and never bake secrets into layers, and I scan the image with Defender for Containers or Trivy before it's pushed or deployed."*

---

<a id="q346"></a>
## Q346. How do you deploy to AKS from a pipeline?

### 🔹 Definition
Deploy by **applying manifests / Helm charts to the cluster** from the pipeline — authenticated via a **Kubernetes service connection or Azure RM + `az aks get-credentials`** — using `kubectl`, **Helm**, or the **Kubernetes manifest task**, ideally targeting an **environment** with a Kubernetes resource.

### 🔹 How
```yaml
- deployment: deployAks
  environment: 'prod.my-namespace'      # K8s resource under an environment
  strategy:
    runOnce:
      deploy:
        steps:
          - task: KubernetesManifest@1
            inputs:
              action: deploy
              manifests: 'k8s/*.yaml'
              containers: 'myacr.azurecr.io/myapp:$(Build.BuildId)'
          # or Helm:
          - task: HelmDeploy@1
            inputs:
              command: upgrade
              chartType: FilePath
              chartPath: charts/myapp
              arguments: --set image.tag=$(Build.BuildId)
```

### 🔹 Key points
- **Auth:** a **Kubernetes service connection** (or Azure RM connection + `az aks get-credentials`); prefer **workload identity / managed identity**, least privilege (a scoped **Role/RoleBinding**, not cluster-admin).
- **Image tag** from the build (the exact tag you built — Q345), not `latest`.
- **Environments** with a **Kubernetes resource** give per-namespace **approvals, history, and health**.
- **GitOps alternative** — push the manifest change to Git and let **Argo CD** reconcile (Q352) — often preferred over pushing from the pipeline.
- **Private clusters** → **self-hosted agent** in the VNet (Q335).

> 💡 **Deploy to AKS with the KubernetesManifest or Helm task (or kubectl), authenticated via a Kubernetes service connection or az aks get-credentials — prefer workload identity with a scoped Role, not cluster-admin — deploying the exact built image tag, targeting an environment with a K8s resource for approvals/history. Or use GitOps (Argo CD) instead of pushing from the pipeline. Private clusters need a self-hosted agent.**

### 🔹 One-line interview answer
> *"I deploy with the Kubernetes manifest task or a Helm task — or kubectl — authenticated through a Kubernetes service connection or an Azure RM connection plus az aks get-credentials, preferring workload identity with a scoped Role and RoleBinding rather than cluster-admin for least privilege. I deploy the exact image tag I built, never latest, and target an environment with a Kubernetes resource so I get per-namespace approvals, deployment history, and health. For a private cluster I use a self-hosted agent inside the VNet. But my preferred pattern, which is actually my background, is GitOps: instead of the pipeline pushing to the cluster, the pipeline updates the image tag in a Git manifest repo and Argo CD reconciles it into the cluster — that's pull-based, auditable, and self-healing."*

---

<a id="q347"></a>
## Q347. How do you integrate Terraform into an Azure DevOps pipeline?

### 🔹 Definition
Run **Terraform stages (init → validate → plan → apply)** in the pipeline, with a **saved plan + approval gate** before apply, authenticated to Azure via **OIDC**, and remote state in **Azure Storage** (Q270/Q206).

### 🔹 Pipeline structure
```yaml
stages:
  - stage: Validate
    jobs:
      - job: validate
        steps:
          - script: terraform fmt -check && terraform validate
          - script: checkov -d .            # security scan

  - stage: Plan
    jobs:
      - job: plan
        steps:
          - task: AzureCLI@2               # OIDC auth
            inputs: { azureSubscription: 'oidc-conn', inlineScript: 'terraform init && terraform plan -out=tfplan' }
          - task: PublishPipelineArtifact@1  # publish tfplan

  - stage: Apply
    dependsOn: Plan
    jobs:
      - deployment: apply
        environment: prod                  # ← approval gate
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current        # get tfplan
                - script: terraform apply tfplan   # exact approved plan
```

### 🔹 Key points
- **OIDC service connection** → no stored secret (Q336/Q245).
- **Saved plan** (`-out=tfplan`) published as an artifact, applied **exactly** after approval (Q200/Q201).
- **Approval gate** on the prod **environment** before apply.
- **Remote state** (Azure Storage, locking — Q206/Q207); **separate state per env**.
- **Quality gates** (`fmt`, `validate`, `tflint`, `checkov`) before plan (Q269).
- Tasks: the **Terraform extension task** or `AzureCLI@2`/`Bash` running the CLI.

> 💡 **Stages: validate (fmt/validate/tflint/checkov) → plan -out=tfplan published as an artifact → apply tfplan behind an approval gate on the prod environment. Authenticate with an OIDC service connection (no secret), use remote state in Azure Storage with locking, and apply the exact approved plan.**

### 🔹 One-line interview answer
> *"I build a multi-stage pipeline: a Validate stage runs fmt-check, validate, tflint, and a checkov security scan; a Plan stage runs terraform init and plan with -out to save the plan, publishing it as a pipeline artifact; and an Apply stage, which is a deployment job targeting the prod environment so it hits an approval gate, downloads that saved plan and runs terraform apply on it — applying exactly the plan that was reviewed, with no recompute. I authenticate with an OIDC service connection so there's no stored secret, keep remote state in Azure Storage with locking and a separate state per environment, and run the quality gates before plan. For the Terraform commands I use the Terraform extension task or just the Azure CLI task running the CLI directly."*

---

<a id="q348"></a>
## Q348. How do you implement quality gates (tests, coverage, security scans)?

### 🔹 Definition
**Quality gates** are **automated checks that must pass** before code progresses — unit/integration **tests**, **code coverage** thresholds, **static analysis**, and **security scans** — failing the pipeline (or blocking a PR) if standards aren't met.

### 🔹 The gates
| Gate | Tool/Task | Blocks on |
|---|---|---|
| **Unit/integration tests** | `pytest`/`dotnet test` + `PublishTestResults@2` | Failing tests |
| **Code coverage** | `PublishCodeCoverageResults` + threshold | Coverage below threshold |
| **Static analysis / linting** | **SonarQube/SonarCloud**, linters | Code smells, bugs, below quality gate |
| **SAST** (code security) | SonarQube, CodeQL, Checkmarx | Vulnerabilities |
| **Dependency / SCA** | **Dependabot**, Snyk, OWASP Dependency-Check | Vulnerable dependencies |
| **IaC scan** | **checkov/tfsec** (Q269) | IaC misconfigurations |
| **Container scan** | **Trivy / Defender for Containers** | Image CVEs |
| **Secret scanning** | gitleaks, GitHub secret scanning | Committed secrets |

### 🔹 Where they run
- **On PRs** (branch policy / build validation) — block the **merge** until gates pass (Q355).
- **In the pipeline** — fail the build/stage so bad code can't deploy.
- **PR status checks** show pass/fail inline.

### 🔹 Best practice
- **Shift left** — run fast gates (lint, unit tests, SAST, secret scan) **on every PR**; heavier gates (integration, container/IaC scan, SonarQube quality gate) in the pipeline **before deploy**. **Fail fast**, surface results in the PR.

> 💡 **Quality gates are automated must-pass checks: tests + coverage thresholds, static analysis/SonarQube, SAST (CodeQL), dependency/SCA scans, IaC (checkov) and container (Trivy) scans, and secret scanning — run on PRs to block merge and in the pipeline to block deploy. Shift left: fast gates on every PR, fail fast.**

### 🔹 One-line interview answer
> *"Quality gates are automated checks that must pass before code progresses, and I wire them both into PR branch policies to block the merge and into the pipeline to block deploy. The gates are: unit and integration tests with results published and a coverage threshold; static analysis and a quality gate via SonarQube; SAST like CodeQL for code vulnerabilities; software composition analysis with Dependabot or Snyk for vulnerable dependencies; IaC scanning with checkov or tfsec; container image scanning with Trivy or Defender for Containers; and secret scanning with gitleaks. The principle is shift-left and fail-fast — run the fast gates like linting, unit tests, and secret scanning on every PR so problems surface inline before merge, and run the heavier integration, container, and IaC scans in the pipeline before deployment, so substandard or insecure code simply can't reach production."*

---

<a id="q349"></a>
## Q349. How do you secure a CI/CD pipeline (secrets, least privilege, supply chain)?

### 🔹 Definition
Secure the pipeline across **identity, secrets, permissions, supply chain, and the pipeline definition itself** — so it can't leak credentials, do more than needed, or ship tampered artifacts.

### 🔹 The security layers
| Layer | Practice |
|---|---|
| **Auth** | **OIDC / workload identity federation** service connections — no stored secrets (Q336/Q245) |
| **Secrets** | From **Key Vault**-linked variable groups; masked; never in repo/logs (Q337) |
| **Least privilege** | Service connection RBAC scoped to the **specific sub/RG**; feed/env RBAC; agent permissions minimal (Q195) |
| **Environment gates** | **Approvals + checks** on prod; branch control; **required template** (Q338) |
| **Supply chain** | **Scan deps/images/IaC** (Q348); pin versions; **verify artifact provenance** (SLSA/signing); use **upstream feeds** (Q344) |
| **Pipeline integrity** | Pipeline-as-code **PR-reviewed**; protect `main`; **required template** check; limit who edits service connections |
| **Agents** | Patch self-hosted agents; **ephemeral** (scale-set) agents reduce persistence of secrets; isolate |
| **Audit** | Pipeline run logs, approvals, and changes audited |

### 🔹 Supply-chain specifics
- **SCA + container + IaC scanning** gates (Q348); **sign images** (Notation/cosign) + **admission control** so only signed images deploy; **SBOM**; pin base images/dependencies; vet via **upstream feeds**.

### 🔹 Priorities
1. **OIDC (no secrets) + least-privilege** service connections.
2. **Secrets from Key Vault**, masked, never in repo.
3. **Approvals/checks** on prod; **PR-reviewed pipeline-as-code**.
4. **Scan the supply chain** (deps/images/IaC) + **sign/verify** artifacts.

> 💡 **Secure end-to-end: OIDC service connections (no stored secrets) with least-privilege RBAC; secrets from Key Vault, masked, never in repo; approvals/checks on prod environments; PR-reviewed pipeline-as-code with required-template checks; supply-chain scanning (SCA/container/IaC) plus image signing + admission control; ephemeral patched agents; and full audit.**

### 🔹 One-line interview answer
> *"I secure it in layers. Authentication uses OIDC workload-identity service connections so there are no stored secrets, scoped with least-privilege RBAC to the specific subscription or resource group. Secrets come from Key Vault-linked variable groups, are masked in logs, and never live in the repo. Production environments have approval and automated checks — branch control and a required-template check so pipelines must use an approved, reviewed template. The pipeline itself is pipeline-as-code, PR-reviewed, with main protected and tight control over who can edit service connections. For the supply chain I gate on dependency, container, and IaC scanning, pin versions, generate an SBOM, and sign images with cosign plus admission control so only signed images deploy. Self-hosted agents are patched and ideally ephemeral scale-set agents so secrets don't persist, and everything — runs, approvals, changes — is audited. The biggest wins are OIDC with least privilege and Key Vault secrets."*

---

<a id="q350"></a>
## Q350. What is the difference between CI, CD (delivery) and CD (deployment)?

### 🔹 Definition
| Term | Meaning |
|---|---|
| **CI — Continuous Integration** | Developers **merge code frequently**; each change is **automatically built and tested** → catch integration issues early |
| **CD — Continuous Delivery** | Every change that passes CI is **automatically prepared for release** (built, tested, deployed to staging) — **release to prod is a manual, one-click decision** |
| **CD — Continuous Deployment** | Goes further — every change that passes all gates is **automatically deployed to production**, **no manual step** |

### 🔹 The distinction
```
Continuous Integration  → build + test every merge (always automated)
Continuous Delivery     → always READY to deploy; prod release = manual approval (one click)
Continuous Deployment   → every passing change auto-deploys to prod (no manual gate)
```
- **Delivery vs Deployment** — the difference is the **final step to production**: **Delivery** keeps a **manual approval** gate before prod; **Deployment** **removes** it (fully automated to prod).

### 🔹 In practice
- **CI** — table stakes (build + test on every PR/merge).
- **Continuous Delivery** — common in enterprises (prod needs an **approval** — e.g. regulated/finance — Q338).
- **Continuous Deployment** — for mature teams with strong automated gates + progressive delivery (canary) + fast rollback.

> 💡 **CI = auto build + test every merge. Continuous Delivery = every passing change is always ready to release, but pushing to prod is a manual one-click approval. Continuous Deployment = every passing change auto-deploys to prod with no manual gate. The delivery/deployment difference is whether there's a manual approval before production.**

### 🔹 One-line interview answer
> *"Continuous Integration is developers merging frequently with every change automatically built and tested, so integration problems surface early — that's table stakes. Continuous Delivery means every change that passes CI is automatically prepared for release — built, tested, deployed to staging — so it's always ready to go, but the final push to production is a deliberate manual, one-click approval. Continuous Deployment goes one step further and removes that manual gate: every change that passes all the automated gates deploys straight to production with no human step. So the delivery-versus-deployment distinction is purely that last step — delivery keeps a manual approval before prod, which suits regulated environments, while deployment is fully automated to prod, which needs very strong automated gates, progressive delivery like canary, and fast rollback."*

---

<a id="q351"></a>
## Q351. How does Azure DevOps compare to GitHub Actions?

### 🔹 Definition
Both are **Microsoft-owned CI/CD platforms**, overlapping heavily. **Azure DevOps** is an **integrated DevOps suite** (Repos/Pipelines/Boards/Artifacts); **GitHub Actions** is **CI/CD built into GitHub**, driven by a huge community **marketplace**.

### 🔹 Comparison
| | **Azure DevOps Pipelines** | **GitHub Actions** |
|---|---|---|
| Part of | Azure DevOps suite | GitHub |
| Config | YAML (`azure-pipelines.yml`) | YAML (`.github/workflows/*.yml`) |
| Unit of reuse | **Templates** | **Reusable workflows + marketplace Actions** |
| Ecosystem | Marketplace tasks | **Huge Actions marketplace** |
| Governance | **Environments, approvals, checks** (mature) | Environments + approvals (growing) |
| Boards/Artifacts/Test | Integrated | Issues/Projects/Packages (GitHub equivalents) |
| Enterprise CD | Very mature (classic + YAML) | Rapidly maturing |

### 🔹 The take
- **Both are excellent**; Microsoft is converging them. **GitHub Actions** wins on **ecosystem/marketplace** and if you're already on GitHub; **Azure DevOps** wins on **mature enterprise CD governance** (environments/approvals/checks) and the **integrated suite** (Boards/Artifacts). Many orgs use **GitHub for code + Actions**, or **Repos + Pipelines** — and OIDC to Azure works the same in both.

> 💡 **Both Microsoft-owned YAML CI/CD. Azure DevOps is an integrated suite (Repos/Pipelines/Boards/Artifacts) with very mature enterprise CD governance (environments/approvals/checks); GitHub Actions is CI/CD in GitHub with a huge community marketplace and reusable workflows. Pick by ecosystem (Actions) vs integrated enterprise governance (Azure DevOps).**

### 🔹 One-line interview answer
> *"They're both Microsoft-owned YAML-based CI/CD and overlap a lot. Azure DevOps is a full integrated suite — Repos, Pipelines, Boards, Artifacts — with very mature enterprise CD governance through environments, approvals, and checks, and reuse via templates. GitHub Actions is CI/CD built into GitHub, with a huge community marketplace of prebuilt Actions and reusable workflows, which makes it fast to compose pipelines, and it's rapidly maturing its environments and approvals. So I'd lean GitHub Actions when the team's already on GitHub and values the marketplace ecosystem, and Azure DevOps when I want the integrated suite and the most mature enterprise CD governance. Microsoft is converging them, and either way OIDC federation to Azure works the same, so my deployment security pattern is identical."*

---

<a id="q352"></a>
## Q352. What is GitOps, and how does Argo CD fit with Azure pipelines?

### 🔹 Definition
**GitOps** is an operating model where **Git is the single source of truth for declarative infrastructure/app state**, and an **agent in the cluster continuously reconciles** the live state to match Git — **pull-based** deployment. **Argo CD** is the leading GitOps controller for Kubernetes.

### 🔹 How GitOps works (Argo CD)
```
Desired state (K8s manifests/Helm) in a Git repo
        ↓ (Argo CD watches the repo)
Argo CD CONTINUOUSLY RECONCILES cluster → Git
        ↓
Drift? → Argo CD corrects it (self-healing); Git change → auto-sync to cluster
```

### 🔹 How it fits with Azure pipelines (push vs pull)
- **CI (Azure Pipelines):** build, test, **build the image → push to ACR**, then **update the image tag in the Git manifest/Helm repo** (a commit/PR).
- **CD (Argo CD):** detects the Git change and **pulls/reconciles** it into the cluster — the pipeline **does not** `kubectl apply` to prod.
- So: **Pipelines do CI + update Git; Argo CD does CD by reconciling from Git.**

### 🔹 Why GitOps
| Benefit | Why |
|---|---|
| **Git = source of truth** | Full audit, history, PR review, easy rollback (`git revert`) |
| **Pull-based** | Cluster credentials stay **in-cluster** (pipeline needs no cluster admin) |
| **Self-healing** | Drift auto-corrected to match Git |
| **Declarative** | Desired state is versioned |

> 💡 **GitOps makes Git the single source of truth with an in-cluster agent (Argo CD) continuously reconciling the cluster to match Git — pull-based. With Azure Pipelines: CI builds/tests, pushes the image to ACR, and commits the new image tag to the Git manifest repo; Argo CD detects it and reconciles into the cluster — so the pipeline never needs cluster-admin. Benefits: audit, self-healing, easy git-revert rollback.**

### 🔹 One-line interview answer
> *"GitOps makes Git the single source of truth for declarative state, with an agent running inside the cluster — Argo CD, which is my background — continuously reconciling the live cluster to match Git, so it's pull-based rather than pushed. The way it fits with Azure Pipelines is a clean split: the pipeline does CI — build, test, push the image to ACR — and then commits the new image tag into the Git manifest or Helm repo, usually via a PR. Argo CD detects that Git change and reconciles it into the cluster; the pipeline never runs kubectl apply against production. The benefits are that Git gives full audit, history, PR review, and trivial rollback with git revert; it's self-healing since Argo corrects any drift back to Git; and it's more secure because cluster credentials stay in-cluster, so the pipeline needs no cluster-admin access."*

---

<a id="q353"></a>
## Q353. How do you handle rollback in a deployment pipeline?

### 🔹 Definition
Roll back by **redeploying the last known-good version** (or reverting the Git state in GitOps), ideally **fast and automated**, with the deployment strategy and artifact model making it cheap.

### 🔹 Rollback approaches
| Approach | How |
|---|---|
| **Redeploy previous artifact** | Deploy the **previous build/image tag** (kept because build-once — Q343) → fast |
| **Blue-green swap back** | **Swap the slot back** (App Service) — instant (Q341) |
| **Canary abort** | Stop increasing / route traffic back to the stable version (Q340) |
| **GitOps revert** | **`git revert`** the manifest change → Argo CD reconciles back (Q352) |
| **Kubernetes** | `kubectl rollout undo` / Helm `rollback` to the previous revision |
| **Database** | **Backward-compatible migrations** + restore/forward-fix (Q359) — DB rarely auto-rolls-back |

### 🔹 Making rollback easy
- **Immutable, versioned artifacts/images** — the previous version is always deployable (no rebuild).
- **Progressive delivery** (canary/blue-green) — detect issues **before** full rollout; **auto-rollback** on failed health checks (`on: failure` hook — Q340).
- **Health checks + monitoring** trigger the rollback decision (auto or manual).
- **Decouple DB changes** (backward-compatible) so app rollback doesn't break on schema.

### 🔹 The key principle
- **Roll forward to a known-good state fast** — because artifacts are immutable and versioned, rollback = **redeploy the previous tag** (or swap/revert), not a rebuild. **Automate it** on failed health checks.

> 💡 **Roll back by redeploying the previous immutable artifact/image tag (fast, no rebuild), swapping a blue-green slot back, aborting a canary, or git-reverting in GitOps (Argo CD reconciles) — kubectl rollout undo / Helm rollback on K8s. Automate rollback on failed health checks, and keep DB migrations backward-compatible so app rollback is safe.**

### 🔹 One-line interview answer
> *"Rollback is fast because artifacts are immutable and versioned — I just redeploy the previous image tag rather than rebuilding, since I build once and keep every version. With blue-green it's instant: swap the App Service slot back. With canary, I abort and route traffic back to the stable version. In GitOps, I git-revert the manifest change and Argo CD reconciles the cluster back; on raw Kubernetes it's kubectl rollout undo or a Helm rollback to the previous revision. I automate rollback on failed health checks using the deployment strategy's on-failure hook, so progressive delivery catches issues before a full rollout and reverts automatically. The one thing that doesn't auto-roll-back is the database, so I keep migrations backward-compatible — expand-contract — so rolling the app back doesn't break against the new schema."*

---

<a id="q354"></a>
## Q354. How do you speed up slow pipelines (caching, parallelism, incremental)?

### 🔹 Definition
Speed up by **doing less work and doing it in parallel** — **caching** dependencies/layers, **parallelizing** jobs, building **incrementally**, and **scoping** work to what changed.

### 🔹 Techniques
| Technique | How |
|---|---|
| **Dependency caching** | **`Cache@2` task** — cache npm/pip/NuGet/Maven, restore on next run (skip re-download) |
| **Docker layer caching** | Cache/reuse image layers (BuildKit, `--cache-from`, registry cache) |
| **Parallel jobs** | Run independent jobs **concurrently** (matrix strategy, multiple agents) |
| **Parallel tests** | Shard/`--split` tests across agents |
| **Path filters / monorepo** | **Only build what changed** (trigger paths, `dependsOn`, change detection) |
| **Incremental builds** | Build systems that cache outputs (Gradle/Bazel/turborepo) |
| **Faster agents** | Self-hosted with persistent cache / bigger VMs (Q335) |
| **Skip redundant steps** | Shallow git clone, skip unneeded stages, `az acr build` server-side |
| **Fail fast** | Run fast gates first so failures abort early |

### 🔹 Approach
1. **Measure** — find the slow stages (timeline/logs).
2. **Cache** the big time-sinks (deps, Docker layers).
3. **Parallelize** independent work (jobs/tests).
4. **Scope** to changes (path filters, incremental).
5. **Right-size agents** (self-hosted + cache for heavy builds).

> 💡 **Measure first, then: cache dependencies (Cache@2) and Docker layers, parallelize independent jobs and shard tests, use path filters/incremental builds to only build what changed, right-size agents (self-hosted with persistent cache), shallow-clone, and fail fast. Do less work, do it in parallel.**

### 🔹 One-line interview answer
> *"First I measure to find the slow stages from the timeline, then I attack the biggest time-sinks. Caching is usually the biggest win — the Cache task to restore npm, pip, or NuGet dependencies instead of re-downloading, and Docker layer caching with BuildKit or a registry cache so unchanged layers aren't rebuilt. Then parallelism — run independent jobs concurrently with a matrix strategy and shard tests across agents. Then scope the work: path filters and change detection so a monorepo only builds what actually changed, plus incremental build tools like Gradle or turborepo. I right-size agents, using self-hosted agents with a persistent cache for heavy builds, do shallow git clones, build server-side with az acr build, and order fast gates first so failures abort early. The theme is do less work and do it in parallel."*

---

<a id="q355"></a>
## Q355. How do you manage branching strategy and PR policies?

### 🔹 Definition
A **branching strategy** defines how branches are used for development/release, and **PR (branch) policies** enforce **quality and review** before merging to protected branches.

### 🔹 Common branching strategies
| Strategy | How | Best for |
|---|---|---|
| **Trunk-based** | Short-lived branches → merge to `main` frequently; feature flags | **CI/CD, fast delivery** (modern default) |
| **GitHub Flow** | `main` + short feature branches + PR | Simple, continuous deployment |
| **GitFlow** | `main` + `develop` + feature/release/hotfix branches | Scheduled releases (heavier) |
| **Release branches** | Branch per release for maintenance | Multiple supported versions |

### 🔹 PR / branch policies (Azure Repos)
| Policy | Enforces |
|---|---|
| **Require PR to merge** | No direct pushes to `main` |
| **Minimum reviewers** | N approvals before merge |
| **Build validation** | **CI must pass** (tests/scans — Q348) |
| **Linked work items** | Traceability to Boards |
| **Comment resolution** | All comments resolved |
| **Required reviewers / CODEOWNERS** | Specific teams must review (path-based) |
| **No self-approval / reset votes on new changes** | Integrity |
| **Merge strategy** | Squash/rebase for clean history |

### 🔹 Best practice
- **Trunk-based + short-lived branches + PRs** with **build validation + required reviewers** — fast, safe, reviewable. Protect `main`, gate with CI, use **feature flags** to merge incomplete work safely.

> 💡 **Use trunk-based development with short-lived feature branches and PRs (modern CI/CD default), protecting main with branch policies: require a PR, minimum reviewers, build validation (CI/tests/scans must pass), linked work items, comment resolution, and CODEOWNERS. Feature flags let you merge incomplete work safely.**

### 🔹 One-line interview answer
> *"I favor trunk-based development — short-lived feature branches merged to main frequently via pull requests, with feature flags to merge incomplete work safely — because it suits continuous delivery better than heavier models like GitFlow, which I'd only use for scheduled releases with multiple supported versions. Then I protect main with branch policies: require a PR so there are no direct pushes, a minimum number of reviewers, build validation so CI, tests, and security scans must pass before merge, linked Boards work items for traceability, required comment resolution, and CODEOWNERS so the right teams review path-specific changes. I reset approval votes when new changes are pushed and use squash merges for clean history. That combination keeps delivery fast while ensuring everything merged to main is reviewed, tested, and traceable."*

---

<a id="q356"></a>
## Q356. How do you promote a build across Dev → QA → Prod?

### 🔹 Definition
**Promotion** = taking the **same immutable artifact/image** that passed earlier environments and **deploying it to the next**, gated by **approvals**, rather than rebuilding per environment — so **what you tested is what ships**.

### 🔹 How
```
Build ONCE → artifact/image:tag  (e.g. git SHA)
   ↓ deploy to DEV   (auto)
   ↓ deploy to QA    (auto or approval; run integration/smoke tests)
   ↓ deploy to PROD  (approval gate on the prod environment)
   — same tag throughout; only config/secrets differ per env
```

### 🔹 Key principles
| Principle | How |
|---|---|
| **Build once, deploy many** | One artifact/image promoted through all envs (Q339/Q343) — no rebuild drift |
| **Config per environment** | Only **variables/secrets** differ (variable groups/Key Vault per env — Q337) |
| **Environments + approvals** | Each env is a pipeline **environment**; prod has an **approval gate** (Q338) |
| **Gates between envs** | Smoke/integration tests, health checks before promoting |
| **Traceability** | The **same tag** (git SHA) flows end-to-end — provable lineage |

### 🔹 Patterns
- **Multi-stage pipeline** — stages `Deploy_Dev → Deploy_QA → Deploy_Prod`, same artifact, prod gated (Q339).
- **GitOps** — promote by updating the image tag in the **next environment's manifest folder/overlay** (Q328/Q352).
- **Release views** (Azure Artifacts) for packages (Q344).

> 💡 **Promote the SAME immutable artifact/image (tagged by git SHA) through Dev→QA→Prod — build once, deploy many — with only config/secrets differing per environment, each env as a pipeline environment, and an approval gate on prod. Gate promotions with smoke/integration tests; the same tag end-to-end gives full traceability.**

### 🔹 One-line interview answer
> *"The core principle is build once, deploy many — I build the artifact or image a single time, tagged by the git SHA, and promote that exact same tag through Dev, QA, and Prod, so what I tested is literally what ships, with no rebuild drift. Only the configuration and secrets differ per environment, pulled from per-environment variable groups or Key Vault. Each environment is a pipeline environment: Dev deploys automatically, QA runs integration and smoke tests, and Prod has an approval gate so a lead signs off. Promotions between environments are gated on those tests and health checks. Because the same tag flows end-to-end, I have provable lineage from source commit to production. In my GitOps background, promotion is updating the image tag in the next environment's Kustomize overlay or manifest folder, and Argo CD reconciles it."*

---

<a id="q357"></a>
## Q357. How do you implement approvals and manual intervention in a pipeline?

### 🔹 Definition
- **Approvals** — a **governance gate** on an **environment**: named approvers must **approve** before a deployment job runs (Q338).
- **Manual intervention / manual validation** — a **pause inside the pipeline** where a human must **resume/reject** (e.g. "verify staging, then continue").

### 🔹 How
**Environment approvals (the main mechanism):**
```yaml
- deployment: deployProd
  environment: prod          # approvals/checks configured on the 'prod' environment
  strategy: { runOnce: { deploy: { steps: [...] } } }
```
- Configure **Approvals** on the `prod` environment (UI): approvers, timeout, instructions. The run **waits** at that deployment until approved.

**Manual validation step (pause mid-pipeline):**
```yaml
- job: waitForValidation
  pool: server            # agentless
  steps:
    - task: ManualValidation@0
      inputs:
        instructions: 'Verify staging looks good, then resume'
        onTimeout: 'reject'
```

### 🔹 Key points
- **Environment approvals** — the standard **pre-deployment** gate (who can approve, timeout, audited).
- **Manual validation (`ManualValidation@0`)** — an **agentless pause** for a human check **mid-flow** (not tied to an environment).
- **Checks** (branch control, business hours, Azure Monitor, invoke REST) complement approvals (Q338).
- All **audited** (who approved, when).

> 💡 **Approvals are configured on an environment — named approvers must sign off before the deployment job runs, with timeouts and audit. For a mid-pipeline human check, use the agentless ManualValidation task to pause until someone resumes or rejects. Combine with automated checks (branch control, business hours, Azure Monitor).**

### 🔹 One-line interview answer
> *"The main mechanism is environment approvals: I configure approvals on the environment a deployment job targets — naming the approvers, a timeout, and instructions — so when the pipeline reaches that deployment it pauses until an authorized person approves, and the whole thing is audited. That's my standard pre-production gate. For a human check in the middle of the flow that isn't tied to an environment — like 'verify staging looks right before continuing' — I use the agentless ManualValidation task, which pauses the run until someone resumes or rejects it, with a timeout action. I complement approvals with automated checks like branch control, business-hours windows, and an Azure Monitor check that blocks deploying during an active alert. So approvals gate the environment, manual validation pauses mid-pipeline, and checks add automated guardrails."*

---

<a id="q358"></a>
## Q358. How do you debug a failing pipeline?

### 🔹 "How to answer in the interview"
A **structured-troubleshooting** question — show a **methodical approach**, not random retries. **Read the error → isolate the step → reproduce → check the usual culprits → fix → verify.**

### 🔹 The debugging approach
**1. Read the failure**
- Open the run → find the **failed stage/job/step** → read the **step log** (the real error + exit code).

**2. Enable verbose logging if needed**
- Set **`system.debug: true`** (pipeline variable) → detailed diagnostic logs.

**3. Check the usual culprits**
| Symptom | Likely cause |
|---|---|
| **Auth/permission error** | Service connection expired / insufficient RBAC (Q336) |
| **"command not found" / tool missing** | Agent image lacks the tool (hosted) → install or use self-hosted (Q335) |
| **Variable/secret empty** | Variable group not linked / secret not mapped (Q337) |
| **Flaky/timeout** | Network, throttling, external dependency → retry / investigate |
| **Works locally, fails in CI** | Env difference (versions, env vars, paths, agent OS) |
| **Fails only on PR** | PR-trigger context / limited token scope |
| **Intermittent** | Race/parallelism/resource contention |

**4. Reproduce**
- Run **locally** (same commands/container), or re-run with debug, or on a **self-hosted agent** to inspect.

**5. Fix & verify**
- Fix root cause; re-run; add a **test/guard** so it doesn't regress.

### 🔹 Tips
- **Download logs / artifacts**; check **test result** tabs; **`system.debug`**; reproduce in the **same container image** the agent uses; check **recent changes** (pipeline YAML, deps, agent image updates).

> 💡 **Methodically: read the failed step's log and exit code, enable system.debug for detail, check the usual culprits (auth/RBAC, missing tool on the agent, empty variable/secret, flaky/timeout, env difference local-vs-CI), reproduce locally or on a self-hosted agent, fix the root cause, and add a guard. Check recent changes to YAML/deps/agent image.**

### 🔹 One-line interview answer
> *"I'm methodical rather than re-running blindly. First I open the run, find the failed stage, job, and step, and read that step's log for the actual error and exit code. If it's cryptic I set the system.debug variable to true for detailed diagnostic logs. Then I check the usual culprits: an auth or permission error usually means an expired service connection or insufficient RBAC; 'command not found' means the agent image lacks a tool, so I install it or use a self-hosted agent; an empty variable or secret means a variable group isn't linked or a secret isn't mapped; timeouts point to network, throttling, or a flaky external dependency; and 'works locally, fails in CI' is almost always an environment difference in versions, paths, or agent OS. I reproduce by running the same commands locally or in the same container image the agent uses, fix the root cause, re-run to verify, and add a test or guard so it doesn't regress — and I always check what changed recently in the YAML, dependencies, or agent image."*

---

<a id="q359"></a>
## Q359. How do you handle database migrations in a deployment pipeline?

### 🔹 Definition
Apply **schema/data changes** as a **versioned, automated, ordered** step in the pipeline, using a **migration tool**, with **backward-compatible** changes so app and DB can be deployed independently without downtime.

### 🔹 How
| Aspect | Practice |
|---|---|
| **Migration tool** | **Flyway, Liquibase, EF Core Migrations, Alembic (Python), Django migrations** — versioned, repeatable, tracked |
| **Versioned in Git** | Migration scripts live **with the code**, reviewed in PRs |
| **Run in the pipeline** | A **migration step** before/with the app deploy (ordered, idempotent, logged) |
| **Backward-compatible** | **Expand-contract** — add new columns/tables first (app works with old + new), migrate, then remove old later |
| **Zero-downtime** | DB change and app change are **decoupled** so either can roll back independently (Q353) |
| **Safety** | **Backup / snapshot** before; test on lower envs; **transactional** where possible; review destructive changes |
| **Secrets** | DB creds from **Key Vault** (Q337); least-privilege migration identity |

### 🔹 The expand-contract pattern (zero-downtime)
```
1. EXPAND  : add new column/table (nullable/defaulted) — old & new app both work
2. MIGRATE : backfill data; deploy app that uses the new schema
3. CONTRACT: later, remove the old column — once no app uses it
```

### 🔹 Key principle
- **Migrations are code** — versioned, reviewed, automated, ordered, and tracked by the tool. **Decouple schema from app** via **backward-compatible (expand-contract)** changes so deploys and rollbacks are **independent and zero-downtime**. **Back up first**; never hand-run ad hoc SQL in prod.

> 💡 **Treat migrations as versioned code run by a tool (Flyway/Liquibase/EF/Alembic) as an automated, ordered pipeline step, using backward-compatible expand-contract changes so app and schema deploy and roll back independently with zero downtime. Back up first, test on lower envs, use least-privilege DB creds from Key Vault.**

### 🔹 One-line interview answer
> *"I treat database migrations as versioned code, not ad hoc SQL. Migration scripts live in Git with the application, reviewed in PRs, and are applied by a tool like Flyway, Liquibase, EF Core Migrations, or Alembic that runs them in order, idempotently, and tracks which have been applied — as an automated step in the pipeline. The key to zero-downtime is backward-compatible, expand-contract changes: first I add the new column or table in a way that both the old and new app work, then deploy the app and backfill data, and only later, once nothing uses it, remove the old schema. That decouples schema from app so each can roll back independently. I back up or snapshot the database first, test migrations on lower environments, keep them transactional where possible, and the migration identity pulls least-privilege credentials from Key Vault. The principle is: migrations are code, and schema and app changes are decoupled and backward-compatible."*

---

<a id="q360"></a>
## Q360. Design a secure, production-grade CI/CD pipeline for a microservice on AKS.

### 🔹 "How to answer in the interview"
A **capstone design** question — show the **full flow with security and governance baked in**. Structure: **source → CI → quality/security gates → image → CD (GitOps) → progressive delivery → observability/rollback**, calling out **why** at each step. This is where your **real AKS + Argo CD + Azure DevOps** experience shines.

### 🔹 The design
```
┌── SOURCE (Azure Repos / GitHub) ─────────────────────────────┐
│  Trunk-based + PRs; branch policies: reviewers, build         │
│  validation, CODEOWNERS, linked work items                    │
└──────────────────────────────────────────────────────────────┘
        ↓ PR trigger
┌── CI (Azure Pipelines, YAML) ────────────────────────────────┐
│  fmt/lint → unit tests + coverage → SAST (CodeQL/Sonar)       │
│  → SCA (deps) → secret scan        ← fast gates, fail fast    │
└──────────────────────────────────────────────────────────────┘
        ↓ on merge to main
┌── BUILD IMAGE ───────────────────────────────────────────────┐
│  az acr build → ACR; tag = git SHA (immutable, traceable)     │
│  → Trivy/Defender image scan → SIGN (cosign)                  │
└──────────────────────────────────────────────────────────────┘
        ↓ commit new image tag to GitOps manifest repo (PR)
┌── CD (GitOps — Argo CD, pull-based) ─────────────────────────┐
│  Argo CD reconciles manifests/Helm into AKS                   │
│  Kustomize overlays per env (dev/qa/prod)                     │
│  Progressive delivery: Argo Rollouts canary + health checks   │
│  Admission control: only SIGNED images deploy                 │
└──────────────────────────────────────────────────────────────┘
        ↓ promote dev → qa → prod (same tag; prod = approval)
┌── OBSERVE & ROLLBACK ────────────────────────────────────────┐
│  Prometheus/Grafana + Azure Monitor; canary auto-rollback on  │
│  failed health; git revert = instant rollback                 │
└──────────────────────────────────────────────────────────────┘
```

### 🔹 Security & governance baked in
| Layer | Control |
|---|---|
| **Source** | Protected `main`, PR reviews, build validation, CODEOWNERS (Q355) |
| **Auth** | **OIDC** service connections (no secrets); **managed identity/workload identity** in AKS (Q336/Q189) |
| **Secrets** | **Key Vault** via CSI driver / External Secrets (Q329) — none in Git/pipeline |
| **Gates** | SAST, SCA, secret scan, IaC + **container scan**, coverage (Q348) |
| **Supply chain** | Immutable **SHA tags**, **image signing (cosign)** + **admission control**, SBOM (Q349) |
| **CD** | **GitOps pull-based** — cluster creds stay in-cluster; audit via Git (Q352) |
| **Progressive delivery** | **Canary (Argo Rollouts)** + health checks + **auto-rollback** (Q341/Q353) |
| **Least privilege** | Scoped RBAC everywhere (ACR AcrPush, AKS Role, service connection scope) |
| **Infra** | AKS + ACR + network provisioned by **Terraform** (Q347); private cluster + self-hosted agents if needed |
| **Observability** | Prometheus/Grafana + Azure Monitor/Container Insights; alerts drive rollback |

### 🔹 The narrative
1. **Source:** trunk-based, PRs gated by reviews + build validation.
2. **CI:** fast quality/security gates (lint, unit tests, SAST, SCA, secret scan) — fail fast on PRs.
3. **Build:** image built in ACR, tagged by **git SHA**, scanned, **signed**.
4. **CD (GitOps):** pipeline commits the new tag to the manifest repo; **Argo CD** reconciles into AKS — pull-based, no cluster creds in the pipeline.
5. **Promotion:** same immutable tag Dev → QA → Prod via Kustomize overlays; **prod gated by approval**.
6. **Progressive delivery:** **canary** with health checks; **auto-rollback** on failure; **git revert** for instant manual rollback.
7. **Security throughout:** OIDC, Key Vault, least-privilege RBAC, signed images + admission control.
8. **Observability:** Prometheus/Grafana + Azure Monitor; alerts trigger rollback.

> 💡 **Trunk-based + gated PRs → CI fast security gates (SAST/SCA/secret scan/coverage) → image built in ACR, SHA-tagged, scanned, signed → GitOps CD with Argo CD reconciling into AKS (pull-based, no cluster creds in pipeline) → same tag promoted dev→qa→prod with prod approval → canary + health checks + auto-rollback → OIDC/Key Vault/least-privilege/signed-image admission throughout, observed by Prometheus/Grafana + Azure Monitor.**

### 🔹 One-line interview answer
> *"I'd design it end-to-end with security and GitOps baked in. Source is trunk-based in Azure Repos or GitHub, with main protected by PR reviews, build validation, and CODEOWNERS. On a PR, CI runs fast fail-fast gates — lint, unit tests with coverage, SAST like CodeQL, software-composition analysis, and secret scanning. On merge, I build the image in ACR with az acr build, tag it immutably by git SHA for traceability, scan it with Trivy or Defender, and sign it with cosign. Then CD is GitOps, which is my background: the pipeline commits the new image tag to a manifest repo, and Argo CD reconciles it into AKS — pull-based, so cluster credentials never live in the pipeline and everything's auditable in Git. I promote the same immutable tag through Dev, QA, and Prod via Kustomize overlays, with prod behind an approval gate, and use Argo Rollouts for canary with health checks and automatic rollback, plus git revert for instant manual rollback. Security runs throughout — OIDC service connections with no stored secrets, Key Vault via the CSI driver, least-privilege RBAC everywhere, and admission control so only signed images deploy. The whole AKS, ACR, and network footprint is provisioned by Terraform, and it's observed with Prometheus, Grafana, and Azure Monitor, where alerts drive the rollback decision. So it's secure, governed, zero-downtime, and auditable."*

---
