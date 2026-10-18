# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 25: Hands-On — Azure CLI, kubectl, Terraform, Python, Bash

> **High-priority section (25 questions).** Practical "write the command / write the config / what does this do / debug this" exercises — the hands-on round. Az CLI, kubectl, Terraform, Python, and Bash.
> **Format per question:** Task → Command/code → Explanation → key points.
> 💡 These test that you can actually *do* the work, not just describe it. Answers give the real commands/snippets with brief explanations. Everything here maps to your existing CLI fluency (AWS CLI→az, kubectl is identical).

---

## 📑 Table of Contents — Section 25

### Azure CLI
- [Q566. Log in and set the active subscription with Azure CLI.](#q566)
- [Q567. Create a resource group and a storage account via CLI.](#q567)
- [Q568. List all VMs in a subscription and filter with a JMESPath query.](#q568)
- [Q569. Create an AKS cluster and get its credentials.](#q569)
- [Q570. Assign an RBAC role to a user/service principal at a scope.](#q570)
- [Q571. Create a service principal / set up OIDC federation for CI/CD.](#q571)

### kubectl
- [Q572. Inspect a failing pod (describe, logs, events).](#q572)
- [Q573. Scale a deployment and check rollout status.](#q573)
- [Q574. Exec into a pod and debug networking.](#q574)
- [Q575. Create a secret from Key Vault and mount it (or from literal).](#q575)
- [Q576. Drain a node for maintenance.](#q576)

### Terraform
- [Q577. Write a Terraform resource for an Azure resource group + storage account.](#q577)
- [Q578. Write a reusable module with variables and outputs.](#q578)
- [Q579. Use for_each to create multiple resources from a map.](#q579)
- [Q580. Configure the azurerm backend and provider with OIDC.](#q580)
- [Q581. Import an existing resource and write a moved block.](#q581)
- [Q582. What does this Terraform snippet do / fix the bug?](#q582)

### Python
- [Q583. Write a Python script to list and tag all untagged resources.](#q583)
- [Q584. Write a function to retry an API call with exponential backoff.](#q584)
- [Q585. Parse a JSON/YAML config and validate required fields.](#q585)
- [Q586. Read a secret from Key Vault and call an API with it.](#q586)
- [Q587. What does this Python snippet output / fix the bug?](#q587)

### Bash
- [Q588. Write a Bash script to find and delete files older than N days.](#q588)
- [Q589. Write a one-liner to find the top memory-consuming processes / grep logs.](#q589)
- [Q590. Write a health-check loop that retries until a service is up.](#q590)

---

<a id="q566"></a>
## Q566. Log in and set the active subscription with Azure CLI.

### 🔹 Commands
```bash
# Interactive login (browser)
az login
# Non-interactive (service principal) — CI/CD
az login --service-principal -u <app-id> -p <secret-or-cert> --tenant <tenant-id>
# Managed identity (on Azure compute)
az login --identity

# List subscriptions
az account list --output table
# Set the active subscription
az account set --subscription "<subscription-name-or-id>"
# Verify
az account show --output table
```

### 🔹 Key points
- **`az login`** — browser (interactive), **SP** (`--service-principal`) for automation, **`--identity`** for managed identity on Azure compute (no creds — preferred).
- **`az account set --subscription`** — switch the active subscription (multi-sub environments).
- **`-o table/json/tsv`** — output formatting; **`--query`** for JMESPath filtering (Q568).
- **Prefer OIDC/managed identity** over SP secrets in CI/CD (Q571).

> 💡 **az login (browser interactive, --service-principal for automation, --identity for managed identity on Azure compute), then az account set --subscription to pick the active one, and az account show to verify. Use -o table for readable output. Prefer managed identity/OIDC over SP secrets.**

### 🔹 One-line interview answer
> *"I log in with az login — interactively via browser for local work, with --service-principal and an app ID, secret or cert, and tenant for automation, or --identity to use a managed identity when running on Azure compute, which is my preference since there's no credential to manage. Then I set the active subscription with az account set --subscription, since most environments have several, list them with az account list -o table, and verify with az account show. I use -o table for readable output and the --query flag for JMESPath filtering. In CI/CD I'd prefer OIDC federation over a service-principal secret so there's nothing stored."*

---

<a id="q567"></a>
## Q567. Create a resource group and a storage account via CLI.

### 🔹 Commands
```bash
# Resource group
az group create --name rg-demo --location eastus

# Storage account (name must be globally unique, 3-24 lowercase alphanumeric)
az storage account create \
  --name stdemo$RANDOM \
  --resource-group rg-demo \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2 \
  --min-tls-version TLS1_2 \
  --allow-blob-public-access false        # secure default

# Create a blob container (using Entra auth)
az storage container create \
  --name data \
  --account-name <storage-account-name> \
  --auth-mode login
```

### 🔹 Key points
- **`az group create`** — RG is the deployment/management container (name + location).
- **Storage account** — **globally-unique name** (lowercase alphanumeric, 3–24), **SKU** (redundancy — `Standard_LRS`/`ZRS`/`GRS`), **kind** (`StorageV2`).
- **Secure defaults:** `--min-tls-version TLS1_2`, `--allow-blob-public-access false`.
- **`--auth-mode login`** — use **Entra** auth (not account key) for data operations.

> 💡 **az group create --name --location for the RG, then az storage account create with a globally-unique name, --sku for redundancy, --kind StorageV2, and secure defaults (--min-tls-version TLS1_2, --allow-blob-public-access false). Create containers with --auth-mode login for Entra auth over account keys.**

### 🔹 One-line interview answer
> *"I create the resource group with az group create giving a name and location, since the RG is the management container. Then az storage account create with a globally-unique lowercase-alphanumeric name of 3 to 24 characters, the SKU for redundancy like Standard_LRS or ZRS, kind StorageV2, and I always set secure defaults — minimum TLS 1.2 and disabling public blob access. For containers I use az storage container create with --auth-mode login so it uses my Entra identity rather than the account key. In practice I'd do this through Terraform, but the CLI is how I'd do it ad hoc or in a script."*

---

<a id="q568"></a>
## Q568. List all VMs in a subscription and filter with a JMESPath query.

### 🔹 Commands
```bash
# All VMs, as a table
az vm list --output table

# Just names + resource groups (JMESPath projection)
az vm list --query "[].{Name:name, RG:resourceGroup, Location:location}" -o table

# Filter: only running VMs (needs instance view / -d for power state)
az vm list -d --query "[?powerState=='VM running'].name" -o tsv

# Filter by location + project fields
az vm list --query "[?location=='eastus'].{Name:name, Size:hardwareProfile.vmSize}" -o table

# Count VMs
az vm list --query "length(@)"
```

### 🔹 Key points
- **`--query`** uses **JMESPath** (Q326) — `[]` iterate, `{}` project into objects, `[?...]` filter.
- **`-d` / `--show-details`** — include **power state** (running/deallocated) for filtering.
- **`-o table/tsv/json`** — `tsv` is great for scripting (pipe to other tools).
- **`length(@)`** — count.

> 💡 **az vm list with --query (JMESPath): [] iterate, {Name:name, RG:resourceGroup} project, [?powerState=='VM running'] filter (needs -d for power state). Use -o table for readability, -o tsv for scripting, and length(@) to count. JMESPath filters CLI output without piping to jq.**

### 🔹 One-line interview answer
> *"I use az vm list with the --query flag, which takes a JMESPath expression. For a readable list I'd project the fields I care about — query bracket-bracket then curly-brace Name colon name, RG colon resourceGroup — piped to -o table. To filter, say only running VMs, I add -d for show-details to include the power state, then a filter expression like question-mark powerState equals 'VM running', selecting the name, output as tsv for scripting. JMESPath lets me filter and project right in the CLI without piping to jq — bracket-bracket to iterate, curly braces to project, question-mark for filters, and length-at to count. That's the same JMESPath the AWS CLI uses."*

---

<a id="q569"></a>
## Q569. Create an AKS cluster and get its credentials.

### 🔹 Commands
```bash
# Create an AKS cluster (production-ish defaults)
az aks create \
  --resource-group rg-demo \
  --name aks-demo \
  --node-count 3 \
  --node-vm-size Standard_DS2_v2 \
  --enable-cluster-autoscaler --min-count 3 --max-count 10 \
  --zones 1 2 3 \                          # multi-AZ HA
  --network-plugin azure \                 # Azure CNI (or azure --network-plugin-mode overlay)
  --enable-managed-identity \              # managed identity
  --enable-addons monitoring \             # Container Insights
  --generate-ssh-keys

# Get credentials (merges into ~/.kube/config)
az aks get-credentials --resource-group rg-demo --name aks-demo

# Verify
kubectl get nodes
```

### 🔹 Key points
- **`az aks create`** — key flags: `--node-count`, **autoscaler** (`--enable-cluster-autoscaler --min/max-count`), **`--zones`** (multi-AZ HA), `--network-plugin` (Q493), **`--enable-managed-identity`**, **`--enable-addons monitoring`** (Container Insights — Q507).
- **`az aks get-credentials`** — **merges kubeconfig** → `kubectl` works against the cluster.
- **Production:** add `--enable-private-cluster` (Q500), `--network-plugin azure --network-plugin-mode overlay` (Q493), Entra integration, workload identity.

> 💡 **az aks create with --node-count, cluster autoscaler (--enable-cluster-autoscaler --min/max-count), --zones for multi-AZ, --network-plugin azure, --enable-managed-identity, and --enable-addons monitoring; then az aks get-credentials merges the kubeconfig so kubectl works. For prod add --enable-private-cluster, CNI overlay, and Entra/workload identity.**

### 🔹 One-line interview answer
> *"I create the cluster with az aks create, specifying the node count, VM size, the cluster autoscaler with min and max counts, --zones 1 2 3 for multi-AZ high availability, --network-plugin azure for Azure CNI, --enable-managed-identity, and --enable-addons monitoring to turn on Container Insights. Then az aks get-credentials merges the cluster's kubeconfig into my local config so kubectl immediately works against it, which I verify with kubectl get nodes. For production I'd add --enable-private-cluster for a private API server, the CNI overlay network mode, and Entra integration with workload identity. In reality I'd provision all of this with Terraform, but that's the CLI equivalent."*

---

<a id="q570"></a>
## Q570. Assign an RBAC role to a user/service principal at a scope.

### 🔹 Commands
```bash
# Assign a built-in role to a user at a resource-group scope
az role assignment create \
  --assignee user@contoso.com \
  --role "Contributor" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-demo

# Assign to a service principal (by app/object ID) at a specific resource scope (least privilege)
az role assignment create \
  --assignee <sp-app-id> \
  --role "Storage Blob Data Contributor" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-demo/providers/Microsoft.Storage/storageAccounts/stdemo

# List assignments at a scope
az role assignment list --scope <scope> -o table
```

### 🔹 Key points
- **`az role assignment create`** — **`--assignee`** (user UPN / SP app ID / group), **`--role`** (built-in or custom), **`--scope`** (management group / subscription / RG / resource).
- **Least privilege** — assign the **narrowest role** at the **narrowest scope** (a specific resource/RG, not the subscription; a data role like *Storage Blob Data Contributor*, not *Owner*) — Q195.
- **Scope format:** full resource ID.

> 💡 **az role assignment create --assignee (user/SP/group) --role (built-in like 'Storage Blob Data Contributor' or custom) --scope (the resource ID — management group/subscription/RG/resource). Least privilege: narrowest role at the narrowest scope, not Owner on the subscription.**

### 🔹 One-line interview answer
> *"I use az role assignment create with three key parameters: --assignee, which is the user's UPN, a service principal's app or object ID, or a group; --role, a built-in role like Contributor or a data-plane role like Storage Blob Data Contributor, or a custom role; and --scope, the full resource ID defining where it applies — a management group, subscription, resource group, or individual resource. The principle I always apply is least privilege: the narrowest role at the narrowest scope, so a service principal gets Storage Blob Data Contributor on one specific storage account rather than Owner on the whole subscription. I can list existing assignments at a scope with az role assignment list to audit who has what."*

---

<a id="q571"></a>
## Q571. Create a service principal / set up OIDC federation for CI/CD.

### 🔹 Commands
```bash
# Option A: SP with a secret (legacy — avoid if possible)
az ad sp create-for-rbac --name sp-cicd \
  --role Contributor \
  --scopes /subscriptions/<sub-id>/resourceGroups/rg-demo
# → outputs appId, password, tenant (store securely)

# Option B (PREFERRED): OIDC / workload identity federation (no secret)
# 1. Create an app registration + SP
az ad app create --display-name app-cicd
APP_ID=$(az ad app list --display-name app-cicd --query "[0].appId" -o tsv)
az ad sp create --id $APP_ID

# 2. Add a FEDERATED credential trusting the CI provider (e.g. GitHub Actions)
az ad app federated-credential create --id $APP_ID --parameters '{
  "name": "github-main",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:myorg/myrepo:ref:refs/heads/main",
  "audiences": ["api://AzureADTokenExchange"]
}'

# 3. Assign least-privilege RBAC to the SP (Q570)
az role assignment create --assignee $APP_ID --role Contributor --scope <scope>
```

### 🔹 Key points
- **Prefer OIDC federation** — **no stored secret**: the CI provider (GitHub/Azure DevOps) presents a **signed OIDC token**, a **federated credential** trusts its **issuer + subject** (scoped to repo/branch), exchanged for a **short-lived Azure token** (Q188/Q245/Q336).
- **`az ad sp create-for-rbac`** — quick SP **with a secret** (legacy; rotate; store in Key Vault).
- **Least-privilege RBAC** on the SP (Q570).

> 💡 **Prefer OIDC/workload-identity federation (no secret): create an app registration + SP, add a federated credential trusting the CI provider's issuer + a subject scoped to repo/branch, and assign least-privilege RBAC — the CI pipeline then gets short-lived Azure tokens with nothing stored. az ad sp create-for-rbac makes a secret-based SP (legacy — rotate, keep in Key Vault).**

### 🔹 One-line interview answer
> *"The legacy way is az ad sp create-for-rbac, which creates a service principal with a client secret and a role at a scope — but I avoid storing secrets, so I prefer OIDC workload-identity federation. For that I create an app registration and service principal, then add a federated credential with az ad app federated-credential create that trusts the CI provider's issuer — for GitHub Actions that's token.actions.githubusercontent.com — and a subject scoped to the specific repo and branch, like repo colon org slash repo colon ref colon refs slash heads slash main. Then I assign least-privilege RBAC to the SP. The result is the pipeline presents a signed OIDC token, Azure's federated credential trusts it and hands back a short-lived token, so there's no secret stored anywhere to leak or rotate. If I did have to use a secret, I'd keep it in Key Vault and rotate it."*

---

<a id="q572"></a>
## Q572. Inspect a failing pod (describe, logs, events).

### 🔹 Commands
```bash
# See pod status (look for CrashLoopBackOff / Pending / ImagePullBackOff)
kubectl get pods -n myns
kubectl get pods -n myns -o wide            # + node, IP

# Describe — the EVENTS section is the #1 diagnostic
kubectl describe pod <pod> -n myns

# Logs
kubectl logs <pod> -n myns                  # current container
kubectl logs <pod> -n myns --previous       # CRASHED container (CrashLoop!)
kubectl logs <pod> -n myns -c <container>   # specific container (multi-container)
kubectl logs -f <pod> -n myns               # follow (stream)

# Cluster events (sorted)
kubectl get events -n myns --sort-by='.lastTimestamp'
```

### 🔹 Key points
- **`kubectl describe pod`** → the **Events** section usually **names the cause** (scheduling, image pull, OOM — Q511).
- **`kubectl logs --previous`** → logs from the **crashed** container (essential for **CrashLoopBackOff**).
- **`-c`** for a specific container; **`-f`** to stream; **`get events`** for cluster-level.

> 💡 **kubectl get pods to see status, kubectl describe pod to read the Events section (the #1 diagnostic — names scheduling/pull/OOM causes), kubectl logs for app logs with --previous for the crashed container (key for CrashLoopBackOff), -c for a specific container, -f to stream, and kubectl get events --sort-by for cluster events.**

### 🔹 One-line interview answer
> *"My first move is kubectl get pods to see the status — CrashLoopBackOff, Pending, ImagePullBackOff. Then the two essential commands: kubectl describe pod, where the Events section at the bottom usually names the exact cause, like insufficient resources, an image-pull auth failure, or an OOMKill; and kubectl logs, critically with --previous to get the logs from the crashed container instance, which is what you need for a CrashLoopBackOff since the current container may not have started. For multi-container pods I add -c to target a container, -f to stream live, and kubectl get events --sort-by lastTimestamp for the cluster-level picture. Describe-events plus logs-previous solve the vast majority of pod failures."*

---

<a id="q573"></a>
## Q573. Scale a deployment and check rollout status.

### 🔹 Commands
```bash
# Scale replicas
kubectl scale deployment myapp -n myns --replicas=5

# Update the image (triggers a rolling update)
kubectl set image deployment/myapp myapp=myacr.azurecr.io/myapp:v2 -n myns

# Watch the rollout
kubectl rollout status deployment/myapp -n myns

# History + rollback
kubectl rollout history deployment/myapp -n myns
kubectl rollout undo deployment/myapp -n myns                  # previous revision
kubectl rollout undo deployment/myapp -n myns --to-revision=3  # specific

# Autoscale (HPA)
kubectl autoscale deployment myapp -n myns --min=3 --max=10 --cpu-percent=70
```

### 🔹 Key points
- **`kubectl scale --replicas`** — manual scale; **`kubectl autoscale`** → **HPA** (Q495).
- **`kubectl set image`** → triggers a **rolling update** (Q506); **`rollout status`** watches it.
- **`rollout undo`** → **rollback** (revision history — Q506).
- Declaratively I'd edit the manifest + `kubectl apply` (GitOps) rather than imperative commands.

> 💡 **kubectl scale --replicas=N to scale manually (or kubectl autoscale for HPA), kubectl set image to trigger a rolling update, kubectl rollout status to watch it, and kubectl rollout undo (optionally --to-revision) to roll back using the revision history. Declaratively, edit the manifest and kubectl apply (GitOps).**

### 🔹 One-line interview answer
> *"To scale manually it's kubectl scale deployment with --replicas, and for auto-scaling kubectl autoscale to create an HPA with min, max, and a CPU target. To deploy a new version I use kubectl set image, which triggers a rolling update, and I watch it with kubectl rollout status. If something's wrong, kubectl rollout history shows the revisions and kubectl rollout undo rolls back to the previous one, or I target a specific revision with --to-revision. That said, these imperative commands are what I'd use for a quick fix or demo — in practice I manage deployments declaratively by editing the manifest and running kubectl apply, or through GitOps where I commit the change and Argo CD reconciles it."*

---

<a id="q574"></a>
## Q574. Exec into a pod and debug networking.

### 🔹 Commands
```bash
# Exec an interactive shell
kubectl exec -it <pod> -n myns -- /bin/sh      # or /bin/bash

# One-off command
kubectl exec <pod> -n myns -- env
kubectl exec <pod> -n myns -- nslookup my-service    # DNS (CoreDNS)
kubectl exec <pod> -n myns -- curl -v http://my-service:8080/health   # connectivity

# Check the Service + endpoints (is the selector matching pods?)
kubectl get svc my-service -n myns
kubectl get endpoints my-service -n myns       # EMPTY = selector mismatch (Q512)

# Ephemeral debug container (distroless pods / no shell)
kubectl debug <pod> -n myns -it --image=nicolaka/netshoot

# Port-forward to test locally
kubectl port-forward svc/my-service -n myns 8080:8080
```

### 🔹 Key points
- **`kubectl exec -it … -- /bin/sh`** → shell in the pod; run **`nslookup`** (DNS/CoreDNS) + **`curl`** (connectivity) to debug networking (Q512).
- **`kubectl get endpoints`** → **empty = Service selector doesn't match pod labels** (the #1 Service bug).
- **`kubectl debug`** → **ephemeral container** (e.g. `netshoot`) for **distroless** pods with no shell/tools.
- **`kubectl port-forward`** → test a service from your machine.

> 💡 **kubectl exec -it -- /bin/sh for a shell, then nslookup (DNS/CoreDNS) and curl (connectivity) to debug networking from inside. Check kubectl get endpoints (empty = Service selector mismatch, the #1 bug). Use kubectl debug with netshoot for distroless pods, and kubectl port-forward to test a service locally.**

### 🔹 One-line interview answer
> *"I exec in with kubectl exec -it, the pod name, then dash-dash slash-bin-slash-sh for a shell, and from inside I run nslookup against a service name to test DNS and CoreDNS, and curl to test connectivity to a service's port and health endpoint. Alongside that I check kubectl get endpoints on the Service — if it's empty, the Service's selector doesn't match the pod labels, which is the single most common Service bug. For distroless pods with no shell or tools, I use kubectl debug with an ephemeral netshoot container that has all the networking tools. And kubectl port-forward lets me test a service from my own machine. So exec plus nslookup and curl from inside, endpoints to check the selector, debug for toolless pods."*

---

<a id="q575"></a>
## Q575. Create a secret from Key Vault and mount it (or from literal).

### 🔹 Commands / manifests
```bash
# Quick: create a K8s secret from literals (dev/demo — base64, not encrypted!)
kubectl create secret generic db-secret -n myns \
  --from-literal=username=admin \
  --from-literal=password='s3cr3t'

# From a file
kubectl create secret generic tls-secret -n myns \
  --from-file=cert.pem --from-file=key.pem
```
```yaml
# PRODUCTION: Key Vault via Secrets Store CSI driver + Workload Identity (Q499)
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata: { name: kv-secrets, namespace: myns }
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    useVMManagedIdentity: "false"
    clientID: "<workload-identity-client-id>"
    keyvaultName: "mykv"
    objects: |
      array:
        - |
          objectName: db-password
          objectType: secret
    tenantId: "<tenant-id>"
---
# Pod mounts the CSI volume → secrets appear as files
# volumes: - name: secrets; csi: { driver: secrets-store.csi.k8s.io; ... secretProviderClass: kv-secrets }
```

### 🔹 Key points
- **`kubectl create secret generic --from-literal/--from-file`** — quick, but **base64 ≠ encryption**; **don't commit** to Git (Q509).
- **Production:** **Key Vault Secrets Store CSI driver + Workload Identity** → mount KV secrets as files, **no secret in the manifest/Git**, auto-rotated (Q499).
- **`--dry-run=client -o yaml`** to generate a manifest without applying.

> 💡 **kubectl create secret generic --from-literal or --from-file for a quick secret (but base64, not encryption — don't commit to Git). In production use the Key Vault Secrets Store CSI driver with a SecretProviderClass and Workload Identity so pods mount KV secrets as files with nothing in the manifest, auto-rotated.**

### 🔹 One-line interview answer
> *"For a quick secret I use kubectl create secret generic with --from-literal for key-value pairs or --from-file for certs, and I can add --dry-run=client -o yaml to generate the manifest. But I'd stress that a Kubernetes Secret is only base64-encoded, not encrypted, so I never commit those manifests to Git. In production I use the Azure Key Vault Secrets Store CSI driver with a SecretProviderClass that references the vault and the specific secrets, authenticated by Workload Identity, and the pod mounts a CSI volume so the secrets appear as files fetched directly from Key Vault — nothing secret lives in the manifest or Git, and the CSI driver supports auto-rotation. So literal secrets for dev, Key Vault CSI for production."*

---

<a id="q576"></a>
## Q576. Drain a node for maintenance.

### 🔹 Commands
```bash
# 1. Cordon — mark unschedulable (no NEW pods land here)
kubectl cordon <node>

# 2. Drain — evict existing pods (reschedule elsewhere), respecting PDBs
kubectl drain <node> \
  --ignore-daemonsets \            # daemonset pods can't move; ignore them
  --delete-emptydir-data \         # allow evicting pods with emptyDir
  --grace-period=60 \
  --timeout=5m

# ... perform maintenance / upgrade ...

# 3. Uncordon — make schedulable again
kubectl uncordon <node>
```

### 🔹 Key points
- **`cordon`** → node **unschedulable** (no new pods), existing keep running.
- **`drain`** → **evicts** existing pods (they reschedule onto other nodes), **respecting PodDisruptionBudgets** (Q504) — so it **blocks/waits** if draining would violate a PDB (protecting availability).
- **`--ignore-daemonsets`** (DaemonSet pods are node-bound), **`--delete-emptydir-data`** (acknowledge emptyDir loss).
- **`uncordon`** when done → schedulable again.
- This is exactly what **AKS node upgrades** do automatically (Q496).

> 💡 **kubectl cordon to mark the node unschedulable, kubectl drain --ignore-daemonsets --delete-emptydir-data to evict existing pods (rescheduled elsewhere, respecting PodDisruptionBudgets so it waits rather than breaking availability), do the maintenance, then kubectl uncordon to make it schedulable again. This is what AKS node upgrades do automatically.**

### 🔹 One-line interview answer
> *"It's a three-step process. First kubectl cordon marks the node unschedulable so no new pods land on it, while existing pods keep running. Then kubectl drain evicts the existing pods so they reschedule onto other nodes, and crucially it respects PodDisruptionBudgets — so if draining would take too many replicas of an app down, it waits rather than breaking availability. I pass --ignore-daemonsets because DaemonSet pods are node-bound and can't move, and --delete-emptydir-data to acknowledge that pods using emptyDir will lose that data. I do the maintenance or upgrade, then kubectl uncordon to make the node schedulable again. This is exactly the cordon-drain-replace cycle that AKS performs automatically during a rolling node upgrade, which is why multi-replica apps with PDBs get zero-downtime upgrades."*

---

<a id="q577"></a>
## Q577. Write a Terraform resource for an Azure resource group + storage account.

### 🔹 Terraform
```hcl
terraform {
  required_providers {
    azurerm = { source = "hashicorp/azurerm", version = "~> 3.100" }
  }
}
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "main" {
  name     = "rg-demo"
  location = "eastus"
  tags     = { environment = "dev", managed_by = "terraform" }
}

resource "azurerm_storage_account" "main" {
  name                            = "stdemo${random_string.suffix.result}"  # globally unique
  resource_group_name             = azurerm_resource_group.main.name          # implicit dependency
  location                        = azurerm_resource_group.main.location
  account_tier                    = "Standard"
  account_replication_type        = "LRS"
  min_tls_version                 = "TLS1_2"       # secure
  allow_nested_items_to_be_public = false          # no public blobs
  tags                            = azurerm_resource_group.main.tags
}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
}

output "storage_account_name" {
  value = azurerm_storage_account.main.name
}
```

### 🔹 Key points
- **`provider "azurerm" { features {} }`** — the `features {}` block is **required**.
- **Implicit dependency** — the storage account references `azurerm_resource_group.main.name` → Terraform creates the RG first (Q215).
- **Globally-unique name** — `random_string` suffix.
- **Secure defaults** — `min_tls_version`, `allow_nested_items_to_be_public = false`.
- **`~>` version pin** (Q263), **tags**, **output**.

> 💡 **azurerm provider with the required features {} block, an azurerm_resource_group, and an azurerm_storage_account referencing the RG's name (implicit dependency so the RG is created first), with a random_string suffix for the globally-unique name, secure defaults (min_tls_version TLS1_2, no public blobs), tags, a pinned provider version (~>), and an output.**

### 🔹 One-line interview answer
> *"I'd declare the azurerm provider with the required features block and a pinned version using the pessimistic operator, then an azurerm_resource_group with a name, location, and tags, and an azurerm_storage_account that references the resource group's name and location — that reference creates an implicit dependency so Terraform provisions the RG first. Because storage account names are globally unique, I append a random_string suffix. I set secure defaults — min_tls_version TLS1_2 and allow_nested_items_to_be_public false — apply consistent tags, and expose the name as an output. That's the idiomatic pattern: pinned provider, implicit dependencies via references, unique naming, secure defaults, and outputs."*

---

<a id="q578"></a>
## Q578. Write a reusable module with variables and outputs.

### 🔹 Terraform
```hcl
# modules/storage/variables.tf
variable "name_prefix"  { type = string }
variable "resource_group_name" { type = string }
variable "location"     { type = string }
variable "replication"  { type = string, default = "LRS" }
variable "tags"         { type = map(string), default = {} }

# modules/storage/main.tf
resource "azurerm_storage_account" "this" {
  name                     = "${var.name_prefix}${random_string.s.result}"
  resource_group_name      = var.resource_group_name
  location                 = var.location
  account_tier             = "Standard"
  account_replication_type = var.replication
  min_tls_version          = "TLS1_2"
  tags                     = var.tags
}
resource "random_string" "s" { length = 6; special = false; upper = false }

# modules/storage/outputs.tf
output "id"   { value = azurerm_storage_account.this.id }
output "name" { value = azurerm_storage_account.this.name }

# ── Root module consumes it ──
module "app_storage" {
  source              = "./modules/storage"
  name_prefix         = "stapp"
  resource_group_name = azurerm_resource_group.main.name
  location            = "eastus"
  replication         = "ZRS"
  tags                = { env = "prod" }
}
# use: module.app_storage.id
```

### 🔹 Key points
- **Module = reusable package** — `variables.tf` (**inputs**), `main.tf` (resources), `outputs.tf` (**outputs**) — Q197/Q223.
- **Variables** with **types + defaults**; **outputs** expose values to the caller (`module.app_storage.id`).
- **`source`** points to the module (local path / registry / Git); **version** for registry modules.
- **Reuse** — same module, different inputs per environment (Q220).

> 💡 **A module is a reusable package: variables.tf for typed inputs (with defaults), main.tf for resources, outputs.tf for exposed values. The root consumes it with a module block giving source + input values, and references its outputs as module.name.output. Same module, different inputs per environment — DRY.**

### 🔹 One-line interview answer
> *"A module is a reusable package of resources with its own inputs and outputs, so I structure it as three files: variables.tf declaring typed input variables with sensible defaults, main.tf with the resources that use those variables, and outputs.tf exposing values the caller needs, like the resource ID and name. The root module then consumes it with a module block giving the source — a local path, a registry reference, or Git — and the input values, and references its outputs as module dot name dot output. The point is reuse: I call the same storage module from dev, QA, and prod with different inputs like replication type and tags, which keeps everything DRY. For registry modules I'd also pin a version. It's exactly like writing a function — defined inputs, logic, and return values."*

---

<a id="q579"></a>
## Q579. Use for_each to create multiple resources from a map.

### 🔹 Terraform
```hcl
variable "resource_groups" {
  type = map(object({
    location = string
    tags     = map(string)
  }))
  default = {
    app    = { location = "eastus",     tags = { tier = "app" } }
    data   = { location = "eastus",     tags = { tier = "data" } }
    shared = { location = "westeurope", tags = { tier = "shared" } }
  }
}

resource "azurerm_resource_group" "rg" {
  for_each = var.resource_groups          # iterate the map

  name     = "rg-${each.key}"             # each.key = "app" / "data" / "shared"
  location = each.value.location          # each.value = the object
  tags     = each.value.tags
}

# Reference a specific one:  azurerm_resource_group.rg["app"].id
# All IDs:                   [for k, v in azurerm_resource_group.rg : v.id]
```

### 🔹 Key points
- **`for_each` over a map** — **`each.key`** = the map key, **`each.value`** = the value (here an object) — Q213/Q214.
- **Stable keys** → adding/removing one item affects **only that one** (vs `count`'s index-shift churn — Q213/Q276).
- **Reference** a specific instance by key: `resource.name["key"]`.
- Use a **set of strings** when you only need the key; a **map** when each needs attributes (Q214).

> 💡 **for_each over a map: each.key is the map key (becomes part of the name), each.value is the value (an object with per-item attributes like location and tags). Stable keys mean adding/removing one item only affects that one, unlike count's index-shift churn. Reference a specific instance as resource.name["key"].**

### 🔹 One-line interview answer
> *"I define a map variable — say resource group name to an object of location and tags — then use for_each equals that map on the resource. Inside, each.key is the map key, which I use in the name like rg-dollar-each.key, and each.value is the object, so I pull each.value.location and each.value.tags. The big advantage over count is stable keys: because each instance is keyed by its map key rather than a numeric index, adding or removing one entry only affects that one resource, whereas count would shift all the later indexes and recreate resources. I reference a specific instance by its key, like the resource name with bracket-quote-app-quote, and I can build a list of all IDs with a for expression. I use a set of strings when I only need the name, and a map when each instance needs its own attributes."*

---

<a id="q580"></a>
## Q580. Configure the azurerm backend and provider with OIDC.

### 🔹 Terraform
```hcl
terraform {
  required_version = ">= 1.6"
  required_providers {
    azurerm = { source = "hashicorp/azurerm", version = "~> 3.100" }
  }
  # Remote state in Azure Storage, Entra (OIDC) auth — no storage key
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstateprod"
    container_name       = "tfstate"
    key                  = "prod/app.tfstate"
    use_oidc             = true
    use_azuread_auth     = true          # Entra auth to the storage (no key)
  }
}

provider "azurerm" {
  features {}
  use_oidc = true                        # OIDC to authenticate to Azure
  # client_id, tenant_id, subscription_id via env (ARM_*) in CI
}
```
```yaml
# In CI (GitHub Actions): request an OIDC token + set ARM_* env
permissions: { id-token: write, contents: read }
env:
  ARM_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
  ARM_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
  ARM_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
  ARM_USE_OIDC: "true"
```

### 🔹 Key points
- **`backend "azurerm"`** — remote state in a **storage account** (RG + account + container + **key** = state blob path), one key per env/component (Q206).
- **`use_oidc = true` + `use_azuread_auth = true`** — **OIDC/Entra** auth (no stored secret, no storage key) — Q245/Q336.
- **Provider `use_oidc = true`** + **`ARM_*` env vars** (client/tenant/sub IDs, `ARM_USE_OIDC`) set by CI; the **federated credential** (Q571) does the token exchange.
- **`required_version`** + pinned provider.

> 💡 **backend "azurerm" with RG + storage account + container + key (state blob path, one per env), using use_oidc + use_azuread_auth for secret-less Entra auth; provider with features {} and use_oidc; CI sets ARM_CLIENT_ID/TENANT_ID/SUBSCRIPTION_ID + ARM_USE_OIDC and requests an id-token, with a federated credential doing the exchange — no stored secret or storage key.**

### 🔹 One-line interview answer
> *"The backend azurerm block points at the remote state — the resource group, storage account, container, and a key that's the state blob's path, using a distinct key per environment and component. I set use_oidc and use_azuread_auth to true so it authenticates to the storage with Entra via OIDC rather than a storage account key, so there's no key to leak. The azurerm provider block has the required features block and use_oidc true, and in CI I set the ARM_CLIENT_ID, ARM_TENANT_ID, ARM_SUBSCRIPTION_ID, and ARM_USE_OIDC environment variables and grant the id-token write permission so the pipeline can request an OIDC token. The federated credential I set up on the app registration then does the token exchange, giving a short-lived Azure token — so the whole flow is secret-less: no service-principal secret and no storage key anywhere. I also pin required_version and the provider version."*

---

<a id="q581"></a>
## Q581. Import an existing resource and write a moved block.

### 🔹 Terraform
```hcl
# ── IMPORT an existing resource into state ──
# Option A: import block (TF 1.5+, declarative)
import {
  to = azurerm_storage_account.main
  id = "/subscriptions/<sub>/resourceGroups/rg-demo/providers/Microsoft.Storage/storageAccounts/stexisting"
}
resource "azurerm_storage_account" "main" {
  # ... config matching the real resource (plan until clean) ...
}
# then: terraform plan   → should show import + NO changes
#       terraform apply  → records it in state
#   (or generate config:  terraform plan -generate-config-out=gen.tf)

# Option B: CLI
# terraform import azurerm_storage_account.main "/subscriptions/.../storageAccounts/stexisting"

# ── MOVED block: resource address changed (rename / into a module) ──
moved {
  from = azurerm_storage_account.old
  to   = module.storage.azurerm_storage_account.this
}
# plan shows a MOVE (not destroy+create) → apply just updates the state address
```

### 🔹 Key points
- **Import** (Q253/Q254) — bring an **existing** resource under management: **`import` block** (declarative, TF 1.5+, can `-generate-config-out`) or **`terraform import` CLI**; write matching config → **plan until clean** (no changes).
- **`moved` block** (Q224/Q262) — declare an **address change** (rename / into a module) → plan shows a **move, not destroy+create** → **no recreation** (critical for stateful resources).
- Both are **declarative + PR-reviewable** (vs imperative CLI).

> 💡 **Import: an import block (to = address, id = Azure resource ID; TF 1.5+, can -generate-config-out) or terraform import CLI brings an existing resource into state — write matching config and plan until clean. moved block: declares an address change (rename or move into a module) so plan shows a move not destroy+create — no recreation, essential for stateful resources. Both declarative and PR-reviewable.**

### 🔹 One-line interview answer
> *"To import an existing resource, on modern Terraform I use the declarative import block — specifying to equals the resource address and id equals the full Azure resource ID — alongside a matching resource block, and I can even auto-generate that config with plan -generate-config-out. Then I run plan, which should show the import with no changes, and apply records it in state; the older way is the terraform import CLI command. The goal is a clean plan proving config matches reality. For a moved block, I use it when a resource's address changes — I renamed it or moved it into a module — declaring from the old address to the new one, so plan shows a move rather than a destroy and create, meaning Terraform just updates the state address with no recreation. That's essential for stateful resources like storage or databases where recreation means data loss. Both are declarative and reviewable in a PR, which I prefer over the imperative state commands."*

---

<a id="q582"></a>
## Q582. What does this Terraform snippet do / fix the bug?

### 🔹 The snippet (a common buggy example)
```hcl
resource "azurerm_subnet" "subnets" {
  count                = length(var.subnet_names)
  name                 = var.subnet_names[count.index]
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [var.subnet_cidrs[count.index]]
}
```

### 🔹 What it does + the bug
- **What:** creates **one subnet per name** in `var.subnet_names`, using `count` indexed by position, pulling the matching CIDR from `var.subnet_cidrs` by the same index.
- **The bug / risk:** **`count` is index-based** — if someone **removes or reorders** an entry in `subnet_names` (e.g. deletes the middle one), **all later subnets shift index** → Terraform **destroys and recreates** them (and if a subnet has resources, that's disruptive) — the classic `count` pitfall (Q213/Q276). It also silently breaks if `subnet_names` and `subnet_cidrs` **lengths/order mismatch**.

### 🔹 The fix: use `for_each` with a map
```hcl
variable "subnets" {
  type = map(string)          # name → CIDR
  default = {
    app  = "10.0.1.0/24"
    data = "10.0.2.0/24"
  }
}
resource "azurerm_subnet" "subnets" {
  for_each             = var.subnets           # stable keys!
  name                 = each.key
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [each.value]
}
```

### 🔹 Key points
- **The fix:** **`for_each` with a map** (name→CIDR) → **stable keys** → removing/reordering one subnet **only affects that one** (no index-shift churn), and **name↔CIDR stay paired** (no index-mismatch bug).
- This is the **canonical `count`→`for_each` refactor** (Q213/Q276) — and migrating would use **`moved` blocks** to avoid recreation (Q581).

> 💡 **The snippet creates one subnet per name with count (index-based), with two bugs: removing/reordering a name shifts indexes and destroys/recreates later subnets (the count pitfall), and parallel name/CIDR lists can mismatch. Fix: use for_each over a map of name→CIDR — stable keys mean adding/removing one only affects that one, and name and CIDR stay paired. Migrate with moved blocks to avoid recreation.**

### 🔹 One-line interview answer
> *"This creates one subnet per name in the subnet_names list using count, pulling the matching CIDR from a parallel subnet_cidrs list by the same index. The bug is the classic count pitfall: count is index-based, so if anyone removes or reorders an entry in subnet_names — say deletes the middle subnet — every later subnet's index shifts, and Terraform destroys and recreates them, which is disruptive for a subnet with resources attached. It also silently breaks if the two parallel lists get out of sync in length or order. The fix is to use for_each over a single map of subnet name to CIDR instead — then each.key is the name and each.value is the CIDR, the keys are stable so removing or reordering one subnet only affects that one with no index-shift churn, and the name and CIDR are paired together so they can't mismatch. That's the canonical count-to-for_each refactor, and if I were migrating existing state I'd add moved blocks so the subnets aren't destroyed and recreated in the process."*

---

<a id="q583"></a>
## Q583. Write a Python script to list and tag all untagged resources.

### 🔹 Python
```python
import logging
from azure.identity import DefaultAzureCredential
from azure.mgmt.resource import ResourceManagementClient

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("tagger")

REQUIRED_TAGS = {"managed_by": "automation", "environment": "unknown"}

def tag_untagged(subscription_id: str, apply: bool = False):
    cred = DefaultAzureCredential()
    client = ResourceManagementClient(cred, subscription_id)

    tagged = 0
    for r in client.resources.list():                      # paged iterable (auto-paginates)
        if not r.tags:                                     # untagged
            if apply:
                new_tags = {**REQUIRED_TAGS}
                client.resources.begin_update_by_id(
                    r.id, api_version="2021-04-01",
                    parameters={"tags": new_tags},
                ).result()
                log.info("TAGGED %s", r.name)
                tagged += 1
            else:
                log.info("[dry-run] would tag %s (%s)", r.name, r.type)
    log.info("Done. %s %d resources", "Tagged" if apply else "[dry-run] would tag", tagged)

if __name__ == "__main__":
    import argparse, sys
    p = argparse.ArgumentParser()
    p.add_argument("--subscription-id", required=True)
    p.add_argument("--apply", action="store_true")   # default: dry-run
    args = p.parse_args()
    try:
        tag_untagged(args.subscription_id, args.apply)
    except Exception:
        log.exception("Failed"); sys.exit(1)
```

### 🔹 Key points
- **`DefaultAzureCredential`** (managed identity/OIDC — Q280), **`ResourceManagementClient`** (Q282).
- **`client.resources.list()`** — **auto-paginating** iterable (Q285).
- **Dry-run by default** (`--apply` to act) — **safe for mutating automation** (Q299/Q309).
- **`begin_update_by_id(...).result()`** — long-running op poller (Q282).
- **Logging + error handling + non-zero exit** (Q287/Q293).

> 💡 **DefaultAzureCredential + ResourceManagementClient, iterate client.resources.list() (auto-paginating), find resources with no tags, and tag them with begin_update_by_id().result() — but DRY-RUN by default with an --apply flag (safe mutating automation), plus logging, error handling, and non-zero exit. Idempotent: re-running skips already-tagged resources.**

### 🔹 One-line interview answer
> *"I authenticate with DefaultAzureCredential, create a ResourceManagementClient, and iterate client.resources.list, which is an auto-paginating iterable so I don't manage page tokens. For each resource with no tags, I apply a set of required tags with begin_update_by_id, calling .result to wait for the long-running operation. Critically, I default to dry-run and require an --apply flag to actually mutate, since this changes resources, and I log each decision, handle errors, and exit non-zero on failure so a pipeline detects it. It's naturally idempotent because re-running skips resources that already have tags. In a real org I'd prefer enforcing tags with Azure Policy, which can auto-apply or inherit tags, but this script is the right tool for a one-off remediation of existing untagged resources."*

---

<a id="q584"></a>
## Q584. Write a function to retry an API call with exponential backoff.

### 🔹 Python
```python
import time, random, logging
log = logging.getLogger(__name__)

class TransientError(Exception): pass

def retry_with_backoff(func, max_attempts=5, base_delay=1.0, max_delay=30.0):
    """Retry func() on transient errors with exponential backoff + jitter."""
    for attempt in range(1, max_attempts + 1):
        try:
            return func()
        except TransientError as e:
            if attempt == max_attempts:
                log.error("Failed after %d attempts: %s", attempt, e)
                raise
            delay = min(base_delay * (2 ** (attempt - 1)), max_delay)
            delay += random.uniform(0, delay * 0.1)        # jitter
            log.warning("Attempt %d failed (%s); retrying in %.1fs", attempt, e, delay)
            time.sleep(delay)

# Usage
# result = retry_with_backoff(lambda: call_api(), max_attempts=5)
```
```python
# Or with the `tenacity` library (preferred in practice)
from tenacity import retry, wait_exponential, stop_after_attempt, retry_if_exception_type
@retry(wait=wait_exponential(multiplier=1, max=30),
       stop=stop_after_attempt(5),
       retry=retry_if_exception_type(TransientError))
def call_api(): ...
```

### 🔹 Key points
- **Exponential backoff** — delay = `base * 2^(attempt-1)`, capped at `max_delay` (Q286).
- **Jitter** — add randomness → avoid **thundering herd** (synchronized retries).
- **Only retry transient errors** (429/5xx/network — not 4xx client errors); **re-raise** on the last attempt.
- **Respect `Retry-After`** on 429 if present.
- **In practice:** use **`tenacity`** (or the SDK's built-in retries — Q286) rather than hand-rolling.

> 💡 **Retry with exponential backoff: delay = base × 2^(attempt-1) capped at a max, plus random jitter to avoid thundering herd, retrying only transient errors (429/5xx/network, not client 4xx), re-raising on the final attempt, and respecting Retry-After. In practice use the tenacity library or the SDK's built-in retries rather than hand-rolling.**

### 🔹 One-line interview answer
> *"The core idea is to retry only transient failures — 429s, 5xx, network errors, not client 4xx errors — with a delay that grows exponentially, base times two to the power of the attempt number, capped at a maximum, plus random jitter so that many clients don't retry in lockstep and cause a thundering herd. I loop up to a max number of attempts, sleep the computed backoff between tries, and re-raise the exception on the final attempt so the caller knows it ultimately failed. I'd also respect a Retry-After header on a 429 if the server sends one. In practice, though, I wouldn't hand-roll this — I'd use the tenacity library with its wait_exponential, stop_after_attempt, and retry_if_exception_type decorators, or rely on the Azure SDK's built-in retry policy, which already does exponential backoff and honors Retry-After. Hand-rolling is really for understanding or for a raw requests call."*

---

<a id="q585"></a>
## Q585. Parse a JSON/YAML config and validate required fields.

### 🔹 Python
```python
import json, yaml, sys

REQUIRED = ["name", "environment", "replicas"]

def load_config(path: str) -> dict:
    with open(path) as f:
        if path.endswith((".yaml", ".yml")):
            return yaml.safe_load(f)          # SAFE load (not yaml.load!)
        return json.load(f)

def validate(cfg: dict):
    missing = [k for k in REQUIRED if k not in cfg]
    if missing:
        raise ValueError(f"Missing required fields: {missing}")
    if not isinstance(cfg["replicas"], int) or cfg["replicas"] < 1:
        raise ValueError("replicas must be a positive integer")
    return cfg

if __name__ == "__main__":
    try:
        cfg = validate(load_config(sys.argv[1]))
        print(f"Config valid: {cfg['name']} ({cfg['environment']})")
    except (ValueError, yaml.YAMLError, json.JSONDecodeError, FileNotFoundError) as e:
        print(f"Config error: {e}", file=sys.stderr)
        sys.exit(1)
```
```python
# For richer validation, use pydantic or jsonschema:
from pydantic import BaseModel, field_validator
class Config(BaseModel):
    name: str
    environment: str
    replicas: int
    @field_validator("replicas")
    @classmethod
    def positive(cls, v):
        if v < 1: raise ValueError("replicas must be >= 1")
        return v
# Config(**load_config(path))   # validates types + rules automatically
```

### 🔹 Key points
- **`yaml.safe_load`** — **never `yaml.load`** (arbitrary code execution — Q289).
- **Validate** — **required fields present** + **type/value checks**; **fail fast** with a clear error + non-zero exit.
- **Catch specific exceptions** (parse errors, validation, missing file).
- **Better: `pydantic`** (typed models + validators) or **`jsonschema`** (schema) for robust validation (Q325).

> 💡 **Load JSON with json.load, YAML with yaml.safe_load (never yaml.load — code-execution risk), then validate required fields are present and type/value-correct, failing fast with a clear error and non-zero exit, catching specific parse/validation exceptions. For robust validation use pydantic (typed models + validators) or jsonschema.**

### 🔹 One-line interview answer
> *"I load JSON with json.load and YAML with yaml.safe_load — always safe_load, never plain yaml.load, because load can execute arbitrary code on untrusted input. Then I validate: check the required fields are all present, and do type and value checks like replicas being a positive integer, failing fast with a clear error message and a non-zero exit code so a pipeline catches it, while catching the specific exceptions — missing file, parse errors, and my own validation errors. For anything beyond a few fields I'd use pydantic, defining a typed model with field validators so types and rules are enforced automatically when I instantiate it, or jsonschema to validate against a declared schema — both are far more robust than hand-written checks and give good error messages."*

---

<a id="q586"></a>
## Q586. Read a secret from Key Vault and call an API with it.

### 🔹 Python
```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

def get_secret(vault_url: str, name: str) -> str:
    cred = DefaultAzureCredential()                       # managed identity / CLI
    client = SecretClient(vault_url=vault_url, credential=cred)
    return client.get_secret(name).value                  # fetched at runtime

def call_api(url: str, token: str) -> dict:
    session = requests.Session()
    retry = Retry(total=5, backoff_factor=1,
                  status_forcelist=[429, 500, 502, 503, 504],
                  respect_retry_after_header=True)
    session.mount("https://", HTTPAdapter(max_retries=retry))
    resp = session.get(url,
                       headers={"Authorization": f"Bearer {token}"},
                       timeout=30)                         # ALWAYS set timeout
    resp.raise_for_status()
    return resp.json()

if __name__ == "__main__":
    api_key = get_secret("https://mykv.vault.azure.net", "api-key")
    data = call_api("https://api.example.com/v1/data", api_key)
    print(data)
```

### 🔹 Key points
- **`DefaultAzureCredential` + `SecretClient.get_secret().value`** — fetch the secret **at runtime** from Key Vault, **passwordlessly** (managed identity — Q284/Q499).
- **`requests.Session` + `Retry` adapter** — retries on 429/5xx with backoff, respects Retry-After (Q290).
- **`timeout=` always**; **`raise_for_status()`**; **bearer token** in header.
- **Never log the secret/token**; secret never hardcoded (Q310).

> 💡 **Use DefaultAzureCredential + SecretClient.get_secret().value to fetch the secret from Key Vault at runtime passwordlessly (no hardcoded secret), then call the API with a requests.Session + Retry adapter (429/5xx backoff, respect Retry-After), always a timeout, raise_for_status, and the bearer token in the Authorization header — never logging the secret.**

### 🔹 One-line interview answer
> *"I fetch the secret at runtime from Key Vault using DefaultAzureCredential and a SecretClient, calling get_secret and reading its value — so the authentication is passwordless via managed identity and the secret is never hardcoded or in the repo. Then I call the API with a requests Session that has an HTTPAdapter mounted with a urllib3 Retry configured for exponential backoff on 429 and 5xx, respecting the Retry-After header, I always set an explicit timeout so it can't hang, pass the secret as a bearer token in the Authorization header, and call raise_for_status to turn HTTP errors into exceptions. Critically I never log the secret or the token. So it's the secure, resilient pattern: fetch from Key Vault passwordlessly at runtime, call with retries and a timeout, and keep the secret out of code and logs."*

---

<a id="q587"></a>
## Q587. What does this Python snippet output / fix the bug?

### 🔹 The snippet (a classic bug)
```python
funcs = []
for i in range(3):
    funcs.append(lambda: i)
print([f() for f in funcs])
```

### 🔹 What it outputs + the bug
- **Outputs:** `[2, 2, 2]` — **not** `[0, 1, 2]` as many expect.
- **The bug:** the lambda **captures the variable `i` by reference, not its value** — all three lambdas close over the **same `i`**, which is **`2`** by the time they're called (after the loop ends). This is the classic **late-binding closure** pitfall.

### 🔹 The fix: bind the current value
```python
# Fix A: default-argument binds the value at definition time
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])        # → [0, 1, 2]

# Fix B: a factory function
def make(i): return lambda: i
funcs = [make(i) for i in range(3)]   # → [0, 1, 2]
```

### 🔹 A second common one (mutable default argument)
```python
def add(item, items=[]):      # BUG: mutable default shared across calls!
    items.append(item); return items
print(add(1)); print(add(2))  # → [1]  then  [1, 2]  (not [2]!)
# Fix:
def add(item, items=None):
    if items is None: items = []
    items.append(item); return items
```

### 🔹 Key points
- **Late-binding closures** — lambdas in a loop capture the **variable**, not its value → use a **default arg** (`lambda i=i`) or a **factory** to bind the current value.
- **Mutable default arguments** (`def f(x=[])`) — the default is **created once and shared** across calls → use **`None`** + create inside.
- These are the two **classic Python gotchas** interviewers love.

> 💡 **The loop-lambda snippet outputs [2, 2, 2], not [0, 1, 2], because the lambdas capture the variable i by reference (late binding) and i is 2 after the loop — fix with a default arg (lambda i=i) or a factory function. The other classic gotcha is a mutable default argument (def f(x=[])) being created once and shared across calls — fix with None and create the list inside.**

### 🔹 One-line interview answer
> *"This outputs [2, 2, 2], not [0, 1, 2] as people expect, and it's the classic late-binding closure bug: each lambda captures the variable i by reference rather than its value at the time, so all three close over the same i, which is 2 after the loop finishes, by the time they're actually called. The fix is to bind the current value — either with a default argument, lambda i equals i, which captures the value at definition time, or with a factory function that takes i as a parameter. The other gotcha in the same family is a mutable default argument, like def f with items equals an empty list — that list is created once when the function is defined and shared across all calls, so it accumulates; the fix is to default to None and create a fresh list inside the function. These two — late-binding closures and mutable default arguments — are the classic Python traps, and recognizing them quickly is what the question is really testing."*

---

<a id="q588"></a>
## Q588. Write a Bash script to find and delete files older than N days.

### 🔹 Bash
```bash
#!/usr/bin/env bash
set -euo pipefail                          # safe: exit on error, unset var, pipe failure

DIR="${1:?Usage: $0 <dir> <days> [--apply]}"
DAYS="${2:?Usage: $0 <dir> <days> [--apply]}"
APPLY="${3:-}"

if [[ "$APPLY" == "--apply" ]]; then
    echo "Deleting files older than $DAYS days in $DIR"
    find "$DIR" -type f -mtime +"$DAYS" -print -delete
else
    echo "[dry-run] files older than $DAYS days in $DIR (use --apply to delete):"
    find "$DIR" -type f -mtime +"$DAYS" -print
fi
```

### 🔹 Key points
- **`set -euo pipefail`** — **safe scripting**: exit on error (`-e`), error on unset vars (`-u`), fail on pipe errors (`-o pipefail`).
- **`find … -type f -mtime +N`** — files (`-type f`) modified **more than N days ago** (`-mtime +N`).
- **`-delete`** (or `-print` for dry-run) — **dry-run by default, `--apply` to delete** (safe for destructive ops).
- **`${1:?msg}`** — require the arg (fail with a usage message if missing); **quote variables** (`"$DIR"`) to handle spaces.

> 💡 **Use set -euo pipefail for safe scripting, find "$DIR" -type f -mtime +N to match files older than N days, and -delete to remove them — but dry-run (-print only) by default with an --apply flag, since it's destructive. Require args with ${1:?usage}, quote all variables, and echo what it's doing.**

### 🔹 One-line interview answer
> *"I'd start with set -euo pipefail for safe scripting — exit on any error, error on unset variables, and catch failures in pipes. The core is find, the directory, -type f to match only files, and -mtime plus N to match files modified more than N days ago, then -delete to remove them. But because deletion is destructive, I default to dry-run — just -print to list what would be deleted — and require an explicit --apply flag to actually delete, mirroring how I handle destructive automation everywhere. I require the arguments with the dollar-brace-colon-question-mark syntax so it fails with a usage message if they're missing, I quote all the variables so paths with spaces work, and I echo what it's doing. For a scheduled cleanup I'd run this via cron or an Azure Automation runbook, and I'd be careful the directory argument is validated so I never accidentally run it against the wrong path."*

---

<a id="q589"></a>
## Q589. Write a one-liner to find the top memory-consuming processes / grep logs.

### 🔹 Commands
```bash
# Top 10 processes by memory
ps aux --sort=-%mem | head -n 11            # (header + 10)

# Top 10 by CPU
ps aux --sort=-%cpu | head -n 11

# Memory via a cleaner view
ps -eo pid,ppid,%mem,%cpu,comm --sort=-%mem | head

# ── Log analysis one-liners ──
# Count occurrences of ERROR per hour
grep ERROR app.log | awk '{print $1, $2}' | cut -d: -f1 | sort | uniq -c

# Top 10 IPs hitting a web log
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# Tail + filter live
tail -f app.log | grep --line-buffered -i "error\|exception"

# Count 5xx responses
awk '$9 ~ /^5/ {count++} END {print count}' access.log
```

### 🔹 Key points
- **`ps aux --sort=-%mem | head`** — top memory consumers (`-` = descending); `--sort=-%cpu` for CPU.
- **`sort | uniq -c | sort -rn | head`** — the classic **"count and rank"** pipeline (top IPs/errors/etc.).
- **`grep | awk | cut`** — filter → extract fields → process.
- **`tail -f | grep --line-buffered`** — live log monitoring.
- **`awk '$9 ~ /pattern/'`** — field-based filtering (e.g. HTTP status).

> 💡 **ps aux --sort=-%mem | head for top memory processes (--sort=-%cpu for CPU). For logs: the classic sort | uniq -c | sort -rn | head counts and ranks (top IPs/errors); grep | awk | cut filters and extracts fields; tail -f | grep --line-buffered monitors live; and awk '$9 ~ /^5/' does field-based filtering like HTTP 5xx.**

### 🔹 One-line interview answer
> *"For top memory consumers it's ps aux --sort=-%mem piped to head — the minus sign makes it descending — and --sort=-%cpu for CPU, or a cleaner ps -eo with selected columns. For log analysis, the pipeline I reach for most is sort, uniq -c, sort -rn, head — that counts occurrences and ranks them, so for a web log, awk to pull the first field for the IP, then that pipeline, gives me the top IPs by request count. I use grep to filter, awk to extract or do field-based conditions like awk dollar-nine matches caret-five to count HTTP 5xx responses, and cut to split fields. For live monitoring it's tail -f piped to grep with --line-buffered so filtering happens in real time. These text-processing pipelines are bread-and-butter for quick incident triage before I'd reach for a proper log platform like Log Analytics with KQL."*

---

<a id="q590"></a>
## Q590. Write a health-check loop that retries until a service is up.

### 🔹 Bash
```bash
#!/usr/bin/env bash
set -euo pipefail

URL="${1:?Usage: $0 <url> [max_attempts] [delay]}"
MAX="${2:-30}"
DELAY="${3:-5}"

echo "Waiting for $URL to be healthy..."
for ((i=1; i<=MAX; i++)); do
    if curl -sf --max-time 5 "$URL" >/dev/null 2>&1; then
        echo "✅ $URL is UP (attempt $i)"
        exit 0
    fi
    echo "Attempt $i/$MAX failed; retrying in ${DELAY}s..."
    sleep "$DELAY"
done

echo "❌ $URL did not become healthy after $MAX attempts" >&2
exit 1
```

### 🔹 Key points
- **`curl -sf --max-time 5`** — **`-s`** silent, **`-f`** fail on HTTP errors (non-2xx → non-zero exit), **`--max-time`** per-request timeout.
- **Bounded loop** — **`MAX` attempts** with a **`DELAY`** → don't loop forever; **exit non-zero** on failure (so CI/scripts detect it).
- **Common use:** wait for a service/dependency to be ready in **CI/CD, startup scripts, smoke tests** (e.g. after a deploy).
- Add **exponential backoff** (increasing delay) for a smarter version.

> 💡 **Loop up to MAX attempts calling curl -sf --max-time (silent, fail-on-error, per-request timeout), exiting 0 on success and non-zero after exhausting attempts (so CI detects failure), sleeping DELAY between tries. Bounded — never infinite. Used to wait for a service/dependency to be ready in CI/CD, startup, or smoke tests; add exponential backoff for a smarter version.**

### 🔹 One-line interview answer
> *"I loop up to a bounded maximum number of attempts, calling curl with -s for silent, -f so it returns a non-zero exit on any non-2xx HTTP response, and --max-time for a per-request timeout. On success I echo that it's up and exit zero; between failed attempts I sleep a configurable delay and retry; and if I exhaust all attempts I print an error to stderr and exit non-zero, which is important so a CI pipeline or calling script detects the failure rather than hanging or passing silently. The loop is always bounded — never infinite. I use this constantly to wait for a service or dependency to become ready — after a deployment as a smoke test, in startup scripts, or in CI before running integration tests. For a smarter version I'd add exponential backoff so the delay grows between attempts rather than being fixed, the same backoff principle I apply to API retries."*

---
