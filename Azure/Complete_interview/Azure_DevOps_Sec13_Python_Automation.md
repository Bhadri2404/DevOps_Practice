# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 13: Python for DevOps Automation

> **High-priority section (32 questions).** Python scripting for automation + the **Azure SDK for Python** (azure-identity, azure-mgmt-*, azure-storage, etc.) — the practical automation the JD expects.
> **Format per question:** Definition → Explanation → Code/Example → One-line interview answer.
> 💡 You already script in Python and know **boto3** from AWS. The mindset is identical; the Azure SDK differs in two ways: **`azure-identity` for auth (DefaultAzureCredential)** and **separate `azure-mgmt-*` packages per service**. Bridge notes flag the boto3→Azure-SDK mapping.

---

## 📑 Table of Contents — Section 13

- [Q279. How do you authenticate to Azure from a Python script?](#q279)
- [Q280. What is DefaultAzureCredential, and why is it recommended?](#q280)
- [Q281. How is the Azure SDK for Python structured (mgmt vs data-plane libraries)?](#q281)
- [Q282. How do you list and manage resources with the azure-mgmt libraries?](#q282)
- [Q283. How do you upload and download blobs with azure-storage-blob?](#q283)
- [Q284. How do you read secrets from Key Vault in Python?](#q284)
- [Q285. How do you handle pagination in the Azure SDK?](#q285)
- [Q286. How do you implement retries and handle throttling (429) in Python?](#q286)
- [Q287. How do you structure error and exception handling in an automation script?](#q287)
- [Q288. How do you use environment variables and configuration safely in Python?](#q288)
- [Q289. How do you parse and manipulate JSON and YAML in Python?](#q289)
- [Q290. How do you make HTTP API calls with requests, including auth and retries?](#q290)
- [Q291. How do you call the Azure REST API directly when the SDK lacks a feature?](#q291)
- [Q292. How do you write an idempotent automation script?](#q292)
- [Q293. How do you implement logging in a Python automation script?](#q293)
- [Q294. What is the difference between synchronous and asynchronous Azure SDK clients?](#q294)
- [Q295. How do you process messages from a Storage Queue or Service Bus in Python?](#q295)
- [Q296. How do you write and deploy an Azure Function in Python?](#q296)
- [Q297. How do you manage Python dependencies and virtual environments for automation?](#q297)
- [Q298. How do you package a Python automation tool (CLI) for reuse?](#q298)
- [Q299. How do you parse command-line arguments with argparse?](#q299)
- [Q300. How do you write unit tests for a Python automation script?](#q300)
- [Q301. How do you mock Azure SDK calls in tests?](#q301)
- [Q302. How do you handle large data processing or file operations efficiently?](#q302)
- [Q303. How do you run shell commands from Python safely (subprocess)?](#q303)
- [Q304. How do you schedule a recurring Python automation job in Azure?](#q304)
- [Q305. How do you use managed identity from Python running on Azure compute?](#q305)
- [Q306. How do you query Azure Monitor / Log Analytics from Python?](#q306)
- [Q307. How do you work with Event Hubs in Python (send and consume)?](#q307)
- [Q308. How do you handle concurrency (threads vs async vs multiprocessing) for automation?](#q308)
- [Q309. Write a Python script to find and stop idle VMs across a subscription.](#q309)
- [Q310. How do you secure a Python automation script (secrets, least privilege, logging)?](#q310)

---

<a id="q279"></a>
## Q279. How do you authenticate to Azure from a Python script?

### 🔹 Definition
Use the **`azure-identity`** library — it provides **credential classes** (chiefly **`DefaultAzureCredential`**) that obtain an **Entra ID token** for the SDK clients, choosing the right auth method for the environment (managed identity in Azure, CLI/env locally).

### 🔹 How
```python
from azure.identity import DefaultAzureCredential
from azure.mgmt.resource import ResourceManagementClient

credential = DefaultAzureCredential()          # picks the right method automatically
client = ResourceManagementClient(credential, subscription_id="...")
```
- **`DefaultAzureCredential`** (recommended — Q280) tries, in order: **environment vars → managed identity → Azure CLI/VS Code/etc.** — so the **same code** runs locally and in Azure.
- Other credentials: `ManagedIdentityCredential`, `ClientSecretCredential` (SP), `AzureCliCredential`, `EnvironmentCredential` — for explicit control.

> 💡 **Use the azure-identity library — DefaultAzureCredential — which gets an Entra token and auto-selects the auth method (env vars → managed identity → Azure CLI), so one piece of code runs locally and in Azure. Pass the credential to any SDK client.**

> 💡 **boto3→Azure:** boto3 uses the default credential chain (env/instance profile/config) implicitly; Azure makes it explicit via `DefaultAzureCredential` passed to each client.

### 🔹 One-line interview answer
> *"I use the azure-identity library, specifically DefaultAzureCredential. It obtains an Entra ID token and automatically selects the right authentication method for the environment — environment variables, then managed identity, then the Azure CLI login — so the exact same code authenticates locally during development and with a managed identity in production, with no secrets in code. I create the credential once and pass it to any SDK client like ResourceManagementClient. For explicit control I can use ManagedIdentityCredential, ClientSecretCredential, or AzureCliCredential instead, but DefaultAzureCredential is my default. It's like boto3's credential chain, but Azure makes it explicit by passing the credential to each client."*

---

<a id="q280"></a>
## Q280. What is DefaultAzureCredential, and why is it recommended?

### 🔹 Definition
**`DefaultAzureCredential`** is a **chained credential** in `azure-identity` that **tries multiple authentication methods in order** and uses the **first that works** — giving **one credential that adapts** from local dev to production without code changes.

### 🔹 The chain (order it tries)
1. **Environment variables** (`AZURE_CLIENT_ID`/`SECRET`/`TENANT_ID` — a service principal)
2. **Workload Identity** (federated, e.g. AKS workload identity)
3. **Managed Identity** (when running on Azure compute — VM/App Service/AKS/Functions)
4. **Azure CLI** (`az login`) / **Azure PowerShell** / **VS Code** / Developer credentials

### 🔹 Why recommended
| Benefit | Why |
|---|---|
| **Same code everywhere** | Local dev uses your CLI login; prod uses managed identity — no `if` branches |
| **No secrets in code** | In Azure it uses **managed identity** (no credentials to store) |
| **Secure by default** | Promotes passwordless auth (Q305) |
| **Simple** | One line; the SDK handles the rest |

> 💡 **DefaultAzureCredential is a chained credential that tries env vars → workload/managed identity → Azure CLI, using the first that works — so one line of code authenticates locally (your az login) and in production (managed identity), with no secrets in code. That portability + passwordless default is why it's recommended.**

### 🔹 One-line interview answer
> *"DefaultAzureCredential is a chained credential in azure-identity that tries several authentication methods in order — environment variables for a service principal, then workload identity, then managed identity when running on Azure compute, then the local Azure CLI login — and uses the first that succeeds. It's recommended because the same single line of code works everywhere: locally it picks up my az login, and in production it uses the resource's managed identity with no secret stored in code at all. So I get portability across environments without conditional branches and passwordless, secure-by-default authentication, which is why it's the standard way to authenticate the Azure SDK in Python."*

---

<a id="q281"></a>
## Q281. How is the Azure SDK for Python structured (mgmt vs data-plane libraries)?

### 🔹 Definition
The Azure SDK for Python is split into **many per-service packages**, in two broad categories:
- **Management-plane (`azure-mgmt-*`)** — **create/configure/delete resources** (the control plane: resource groups, VMs, storage accounts). Maps to **ARM** operations.
- **Data-plane (service-specific)** — **work with the data inside** a resource (blobs, queue messages, secrets, events). E.g. `azure-storage-blob`, `azure-keyvault-secrets`, `azure-servicebus`, `azure-eventhub`.

### 🔹 Examples
| Package | Plane | Does |
|---|---|---|
| `azure-mgmt-resource` | Mgmt | Manage resource groups/deployments |
| `azure-mgmt-compute` | Mgmt | Manage VMs/VMSS |
| `azure-mgmt-storage` | Mgmt | Manage storage **accounts** |
| `azure-storage-blob` | Data | Read/write **blobs** |
| `azure-keyvault-secrets` | Data | Read/write **secrets** |
| `azure-servicebus` | Data | Send/receive **messages** |
| `azure-identity` | — | **Auth** (used by all) |

### 🔹 The distinction
- **Mgmt = manage the resource itself** (the box); **data = manage what's inside** (the contents). You often use **both**: `azure-mgmt-storage` to **create** a storage account, `azure-storage-blob` to **put objects** in it.

> 💡 **The SDK is per-service packages in two planes: management (azure-mgmt-*) to create/configure/delete resources (ARM control plane), and data-plane (azure-storage-blob, azure-keyvault-secrets, etc.) to work with the data inside them. azure-identity provides auth for all.** Mgmt = the box, data = the contents.

### 🔹 One-line interview answer
> *"It's split into many per-service packages across two planes. Management-plane packages, all named azure-mgmt-something, create, configure, and delete the resources themselves — azure-mgmt-compute for VMs, azure-mgmt-storage for storage accounts — and map to ARM control-plane operations. Data-plane packages work with the data inside a resource — azure-storage-blob for blobs, azure-keyvault-secrets for secrets, azure-servicebus for messages. The mental model is management manages the box, data-plane manages its contents, and I often use both: azure-mgmt-storage to create the account, then azure-storage-blob to put objects in it. azure-identity provides the authentication credential that all of them accept."*

---

<a id="q282"></a>
## Q282. How do you list and manage resources with the azure-mgmt libraries?

### 🔹 Definition
Instantiate the relevant **`azure-mgmt-*` client** with a **credential + subscription ID**, then call its **operation groups** (e.g. `.virtual_machines`, `.resource_groups`) to **list, get, create/update, and delete** resources.

### 🔹 How
```python
from azure.identity import DefaultAzureCredential
from azure.mgmt.compute import ComputeManagementClient

cred = DefaultAzureCredential()
compute = ComputeManagementClient(cred, subscription_id)

# LIST all VMs in the subscription
for vm in compute.virtual_machines.list_all():
    print(vm.name, vm.location)

# GET one
vm = compute.virtual_machines.get("my-rg", "my-vm")

# Long-running op (create/update/delete) returns a POLLER
poller = compute.virtual_machines.begin_power_off("my-rg", "my-vm")
poller.result()        # wait for completion
```

### 🔹 Key patterns
- **Operation groups** — `client.<resource>.<operation>` (`.virtual_machines.list_all()`).
- **Long-running operations** return a **`begin_*` poller** → call `.result()` to wait (create/update/delete are async on Azure).
- **Paging** — `list_*` returns an **iterable pager** (Q285).
- **Mgmt clients need the subscription ID**; data clients need the resource **endpoint/URL**.

> 💡 **Create the azure-mgmt-* client with a credential + subscription ID, then call operation groups like client.virtual_machines.list_all()/get()/begin_power_off(). List operations return pagers you iterate; create/update/delete are long-running begin_* operations returning a poller you .result() on.**

### 🔹 One-line interview answer
> *"I create the relevant azure-mgmt client — say ComputeManagementClient — with a DefaultAzureCredential and the subscription ID, then call its operation groups. Listing is client.virtual_machines.list_all, which returns an iterable pager I loop over; getting one is .get with the resource group and name. Create, update, and delete are long-running operations on Azure, so they're exposed as begin_ methods that return a poller — for example begin_power_off — and I call .result on it to wait for completion. So the pattern is client-dot-resource-dot-operation, remembering that management clients take the subscription ID while data-plane clients take the resource endpoint."*

---

<a id="q283"></a>
## Q283. How do you upload and download blobs with azure-storage-blob?

### 🔹 Definition
Use the **`azure-storage-blob`** data-plane library — create a **`BlobServiceClient`** (authenticated via `DefaultAzureCredential` against the account URL), get a **container/blob client**, and call **`upload_blob`** / **`download_blob`**.

### 🔹 How
```python
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient

cred = DefaultAzureCredential()
svc = BlobServiceClient(account_url="https://mystorage.blob.core.windows.net", credential=cred)

container = svc.get_container_client("data")

# UPLOAD
with open("local.csv", "rb") as f:
    container.upload_blob(name="reports/local.csv", data=f, overwrite=True)

# DOWNLOAD
blob = container.get_blob_client("reports/local.csv")
with open("downloaded.csv", "wb") as f:
    f.write(blob.download_blob().readall())

# LIST
for b in container.list_blobs(name_starts_with="reports/"):
    print(b.name, b.size)
```

### 🔹 Key points
- **Auth by Entra (`DefaultAzureCredential`)** — no account key needed (preferred; needs a data-plane RBAC role like **Storage Blob Data Contributor** — Q310).
- **`upload_blob(overwrite=True)`** to replace; stream large files (don't load into memory — Q302).
- For **large** uploads the SDK **chunks** automatically.

> 💡 **Create a BlobServiceClient with DefaultAzureCredential against the account URL, get a container client, and call upload_blob / download_blob / list_blobs. Prefer Entra auth (Storage Blob Data Contributor role) over account keys, and stream large files rather than loading them into memory.**

> 💡 **boto3→Azure:** `s3.upload_file`/`download_file` ≈ `container.upload_blob`/`blob.download_blob`.

### 🔹 One-line interview answer
> *"I use azure-storage-blob. I create a BlobServiceClient against the account URL with a DefaultAzureCredential — so Entra auth, no account key, just the Storage Blob Data Contributor role — then get a container client. Uploading is container.upload_blob with the blob name and a file stream and overwrite True; downloading is blob.download_blob().readall or streaming to a file; and listing is container.list_blobs, optionally with a name prefix. For large files I stream rather than read the whole thing into memory, and the SDK chunks big uploads automatically. It maps directly to boto3's upload_file and download_file on S3."*

---

<a id="q284"></a>
## Q284. How do you read secrets from Key Vault in Python?

### 🔹 Definition
Use the **`azure-keyvault-secrets`** data-plane library — create a **`SecretClient`** against the vault URL with `DefaultAzureCredential`, then call **`get_secret`** (the identity needs **Key Vault Secrets User** RBAC or a get access policy).

### 🔹 How
```python
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

cred = DefaultAzureCredential()
client = SecretClient(vault_url="https://myvault.vault.azure.net", credential=cred)

secret = client.get_secret("db-password")
print(secret.value)          # the secret value

# set / list
client.set_secret("api-key", "s3cr3t")
for prop in client.list_properties_of_secrets():
    print(prop.name)
```

### 🔹 Key points
- **Auth via managed identity** (in Azure) or CLI (local) through `DefaultAzureCredential` — **no secret to bootstrap another secret**.
- **RBAC:** identity needs **Key Vault Secrets User** (read) — least privilege (Q310).
- **Don't log** the value; fetch at runtime, don't hardcode.
- The pattern makes the app **pull secrets at runtime** (Q267) — secrets never in code/state.

> 💡 **Use azure-keyvault-secrets: create a SecretClient against the vault URL with DefaultAzureCredential, call get_secret(name).value. Auth via managed identity (Key Vault Secrets User role) so no bootstrap secret is needed, fetch at runtime, and never log the value.**

### 🔹 One-line interview answer
> *"I use the azure-keyvault-secrets library. I create a SecretClient against the vault URL with a DefaultAzureCredential, then call get_secret with the name and read its .value — and I can set_secret or list_properties_of_secrets too. The elegance is that the credential is a managed identity in Azure, so I'm using a passwordless identity to fetch secrets — there's no bootstrap secret to store. The identity needs only the Key Vault Secrets User role for least privilege. I fetch at runtime rather than hardcoding, and I never log the secret value. This is the pattern that keeps secrets out of code and Terraform state — the app pulls them from Key Vault when it runs."*

---

<a id="q285"></a>
## Q285. How do you handle pagination in the Azure SDK?

### 🔹 Definition
Azure SDK **list operations return an `ItemPaged` iterable** that **transparently handles pagination** — you simply **iterate** it and the SDK fetches pages behind the scenes. You rarely manage page tokens manually.

### 🔹 How
```python
# Simple: just iterate — pages fetched automatically
for vm in compute.virtual_machines.list_all():
    print(vm.name)

# Access raw pages if needed
pager = compute.virtual_machines.list_all()
for page in pager.by_page():
    for vm in page:
        print(vm.name)

# Async
async for blob in container.list_blobs():
    print(blob.name)
```

### 🔹 Key points
- **Default: iterate the result** — the SDK requests the **next page automatically** when you exhaust the current one. No manual `continuation_token` handling.
- **`.by_page()`** — iterate **page by page** (and access a **`continuation_token`** to resume later) when you need control (checkpointing, batch sizing).
- Works the same across services (blobs, resources, etc.); async clients use `async for`.

> 💡 **List operations return an ItemPaged iterable that auto-fetches pages — just iterate it, no manual page tokens. Use .by_page() for page-level control or a continuation_token to resume, and async for with async clients.**

> 💡 **boto3→Azure:** boto3 needs explicit paginators (`get_paginator`); the Azure SDK's pager is transparent on iteration.

### 🔹 One-line interview answer
> *"Azure SDK list operations return an ItemPaged iterable that handles pagination transparently — I just iterate it in a for loop and the SDK automatically fetches the next page when the current one is exhausted, so I never manage continuation tokens by hand for the common case. When I need control — page-level batching or checkpointing to resume later — I use .by_page to iterate page by page and can grab the continuation token. Async clients use async-for. It's cleaner than boto3, where I'd explicitly create a paginator; here the returned pager is just directly iterable."*

---

<a id="q286"></a>
## Q286. How do you implement retries and handle throttling (429) in Python?

### 🔹 Definition
The Azure SDK has **built-in automatic retries with exponential backoff** for transient errors (incl. **429 throttling** and 5xx), configurable per client. For custom/REST calls you add **your own retry with backoff** (e.g. `tenacity` or `urllib3 Retry`).

### 🔹 SDK built-in retries
```python
from azure.core.pipeline.policies import RetryPolicy
client = ComputeManagementClient(
    cred, subscription_id,
    retry_total=5,              # max retries
    retry_backoff_factor=2,     # exponential backoff
)
```
- The SDK **honors the `Retry-After` header** on **429** (waits the server-specified time) and retries 5xx/transient network errors automatically.

### 🔹 Custom retry (requests / REST)
```python
from tenacity import retry, wait_exponential, stop_after_attempt, retry_if_exception_type

@retry(wait=wait_exponential(multiplier=1, max=30),
       stop=stop_after_attempt(5),
       retry=retry_if_exception_type(TransientError))
def call_api():
    ...
```

### 🔹 Handling throttling (429) well
- **Respect `Retry-After`** (don't hammer).
- **Exponential backoff + jitter** to avoid thundering herd.
- **Reduce request rate / batch** if persistently throttled.
- **Idempotency** so retries are safe (Q292).

> 💡 **The Azure SDK retries transient errors (429/5xx) automatically with exponential backoff, honoring the Retry-After header — tune retry_total/backoff per client. For raw REST/requests, add exponential backoff + jitter (tenacity/urllib3 Retry), respect Retry-After, and keep operations idempotent so retries are safe.**

### 🔹 One-line interview answer
> *"The Azure SDK already retries transient failures automatically — including 429 throttling and 5xx errors — with exponential backoff, and it honors the Retry-After header on a 429 by waiting the time the server specifies. I just tune retry_total and the backoff factor per client if needed. For raw REST or requests calls where there's no built-in retry, I add my own exponential backoff with jitter using tenacity or urllib3's Retry, respect Retry-After rather than hammering, and if I'm persistently throttled I reduce the request rate or batch calls. And I make the operations idempotent so a retry can't cause duplicate side effects, which is what makes aggressive retrying safe."*

---

<a id="q287"></a>
## Q287. How do you structure error and exception handling in an automation script?

### 🔹 Definition
Catch **specific Azure SDK exceptions** (from `azure.core.exceptions`), handle **expected** failures gracefully, **fail fast** on unexpected ones, **log** with context, and set a **non-zero exit code** so the pipeline knows it failed.

### 🔹 Key Azure exceptions
| Exception | Means |
|---|---|
| `ResourceNotFoundError` | 404 — resource doesn't exist |
| `ResourceExistsError` | 409 — already exists |
| `HttpResponseError` | General HTTP error (check `.status_code`) |
| `ClientAuthenticationError` | Auth/token failure (403/401) |
| `ServiceRequestError` | Network/connection issue |

### 🔹 Pattern
```python
import sys, logging
from azure.core.exceptions import ResourceNotFoundError, HttpResponseError

log = logging.getLogger(__name__)

def main():
    try:
        vm = compute.virtual_machines.get(rg, name)
    except ResourceNotFoundError:
        log.warning("VM %s not found — skipping", name)   # expected, handle
        return
    except HttpResponseError as e:
        log.error("Azure error %s: %s", e.status_code, e.message)
        raise                                             # unexpected → propagate
    # ... work ...

if __name__ == "__main__":
    try:
        main()
    except Exception:
        log.exception("Automation failed")   # logs stack trace
        sys.exit(1)                           # non-zero → pipeline fails
```

### 🔹 Principles
- **Catch specific exceptions**, not bare `except:` — handle what you expect, let the rest surface.
- **Log with context** (`log.exception` includes the traceback).
- **Exit non-zero** on failure (pipelines/schedulers detect it).
- **Clean up / idempotent** — don't leave half-done state; safe to re-run (Q292).

> 💡 **Catch specific azure.core.exceptions (ResourceNotFoundError, HttpResponseError, ClientAuthenticationError), handle expected failures gracefully and re-raise unexpected ones, log with context (log.exception for tracebacks), and sys.exit(1) on failure so the pipeline detects it. Never bare-except.**

### 🔹 One-line interview answer
> *"I catch specific Azure exceptions from azure.core.exceptions rather than a bare except — ResourceNotFoundError for a 404 I can skip, HttpResponseError where I check the status code, ClientAuthenticationError for auth problems. I handle expected failures gracefully, like logging and skipping a VM that no longer exists, and I re-raise or let unexpected ones propagate rather than swallowing them. I log with context using log.exception so the traceback is captured, and at the top level I wrap main in a try that logs the failure and calls sys.exit with a non-zero code, so the pipeline or scheduler actually detects the failure. And I keep the script idempotent so a failed run is safe to re-run without leaving half-done state."*

---

<a id="q288"></a>
## Q288. How do you use environment variables and configuration safely in Python?

### 🔹 Definition
Read config from **environment variables** (`os.environ`) and/or config files, keep **secrets out of code**, **validate required values**, and provide sensible **defaults** — so the same script runs across environments by configuration, not code changes.

### 🔹 How
```python
import os
import sys

# Required — fail clearly if missing
try:
    SUBSCRIPTION_ID = os.environ["AZURE_SUBSCRIPTION_ID"]
except KeyError:
    sys.exit("AZURE_SUBSCRIPTION_ID is required")

# Optional with default
LOG_LEVEL = os.environ.get("LOG_LEVEL", "INFO")
BATCH_SIZE = int(os.environ.get("BATCH_SIZE", "50"))

# Local dev: load a .env file (NOT committed)
from dotenv import load_dotenv
load_dotenv()           # reads .env for local only
```

### 🔹 Best practices
| Practice | Why |
|---|---|
| **Secrets from Key Vault / CI secret store**, not env in code | Avoid leaking (Q284/Q310) |
| **`os.environ.get(key, default)`** for optional; **`os.environ[key]`** (or validate) for required | Fail fast on missing config |
| **`.env` for local only** (`python-dotenv`), **never commit it** | Local convenience, not prod |
| **Type-convert + validate** (`int(...)`, allowed values) | Avoid runtime surprises |
| **Pydantic `BaseSettings`** (optional) | Typed, validated config from env |

> 💡 **Read config from os.environ — os.environ[key] (validate) for required values so the script fails fast, .get(key, default) for optional — keep secrets in Key Vault/CI not code, use a non-committed .env for local dev only, and type-convert/validate values (or use pydantic BaseSettings).**

### 🔹 One-line interview answer
> *"I read configuration from environment variables with os.environ — using os.environ with a key for required values so the script fails fast with a clear message if one's missing, and os.environ.get with a default for optional ones, type-converting and validating as I go. Secrets don't go in code or plain env in the repo; they come from Key Vault at runtime or the CI secret store. For local development I use a non-committed .env file loaded with python-dotenv, never in production. For anything beyond a few settings I'll use pydantic's BaseSettings to get typed, validated config from the environment. The goal is the same script running across environments by configuration, not code changes."*

---

<a id="q289"></a>
## Q289. How do you parse and manipulate JSON and YAML in Python?

### 🔹 Definition
- **JSON** — the built-in **`json`** module (`json.load/loads`, `json.dump/dumps`).
- **YAML** — the **`PyYAML`** library (`yaml.safe_load`, `yaml.safe_dump`) — **always `safe_load`** (not `load`) to avoid arbitrary code execution.

### 🔹 How
```python
import json, yaml

# JSON
with open("config.json") as f:
    data = json.load(f)                 # file → dict
s = json.dumps(data, indent=2)          # dict → string (pretty)

# YAML
with open("values.yaml") as f:
    cfg = yaml.safe_load(f)             # file → dict  (SAFE)
y = yaml.safe_dump(cfg, default_flow_style=False)

# Both become Python dicts/lists — manipulate normally
image_tag = cfg["deployment"]["image"]["tag"]
cfg["replicas"] = 3
```

### 🔹 Key points
- **`yaml.safe_load`** — **never** `yaml.load` on untrusted input (can execute arbitrary Python).
- Both parse into **dicts/lists** → manipulate with normal Python, then dump back.
- **`json.dumps(..., indent=2, sort_keys=True)`** for readable output; `default=str` for non-serializable types (datetimes).
- For **round-tripping YAML preserving comments/order**, use **`ruamel.yaml`**.

> 💡 **json module for JSON (load/loads, dump/dumps); PyYAML for YAML with yaml.safe_load / safe_dump — always safe_load, never load, to avoid code execution. Both become dicts/lists to manipulate; use ruamel.yaml to round-trip YAML preserving comments.**

### 🔹 One-line interview answer
> *"For JSON I use the built-in json module — json.load and loads to parse, json.dump and dumps to serialize, with indent for readable output. For YAML I use PyYAML's yaml.safe_load and safe_dump — and I always use safe_load, never plain load, because load can execute arbitrary Python on untrusted input, which is a real security risk. Both parse into ordinary Python dicts and lists, so I manipulate them with normal indexing and then dump back out — common in DevOps for editing a Helm values file or a pipeline config. When I need to round-trip YAML while preserving comments and key order, I switch to ruamel.yaml."*

---

<a id="q290"></a>
## Q290. How do you make HTTP API calls with requests, including auth and retries?

### 🔹 Definition
Use the **`requests`** library for HTTP, with a **`Session`** for connection reuse + default headers, a mounted **`HTTPAdapter` with `Retry`** for automatic backoff, **auth headers** (bearer token), **timeouts**, and **`raise_for_status()`**.

### 🔹 How
```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

session = requests.Session()
retry = Retry(total=5, backoff_factor=1,
              status_forcelist=[429, 500, 502, 503, 504],
              respect_retry_after_header=True)
session.mount("https://", HTTPAdapter(max_retries=retry))

resp = session.get(
    "https://api.example.com/v1/items",
    headers={"Authorization": f"Bearer {token}"},
    timeout=30,                       # ALWAYS set a timeout
)
resp.raise_for_status()               # raise on 4xx/5xx
data = resp.json()
```

### 🔹 Key practices
| Practice | Why |
|---|---|
| **`Session`** | Reuses connections, shared headers — faster |
| **`Retry` adapter** | Auto-retry 429/5xx with backoff, respects Retry-After |
| **`timeout=`** always | Never hang forever on a stuck call |
| **`raise_for_status()`** | Turn HTTP errors into exceptions |
| **Bearer token** in header | `Authorization: Bearer <token>` (from Key Vault/credential) |
| **Don't log** tokens/secrets | Security |

> 💡 **Use a requests.Session with an HTTPAdapter + urllib3 Retry (429/5xx, backoff, respect Retry-After), always set a timeout, send the bearer token in the Authorization header, and call raise_for_status(). Session reuses connections; never log tokens.**

### 🔹 One-line interview answer
> *"I use the requests library with a Session for connection reuse and shared headers, and I mount an HTTPAdapter with a urllib3 Retry configured for exponential backoff on 429 and 5xx, respecting the Retry-After header. Every call gets an explicit timeout so it can never hang forever, auth goes in the Authorization header as a bearer token sourced from Key Vault or a credential, and I call raise_for_status to turn HTTP errors into exceptions I can handle. I parse the response with .json, and I'm careful never to log the token or secrets. That gives me resilient, secure API calls — the same retry-and-timeout discipline I apply to the Azure SDK."*

---

<a id="q291"></a>
## Q291. How do you call the Azure REST API directly when the SDK lacks a feature?

### 🔹 Definition
When the SDK doesn't expose a feature (new/preview API), **get an Entra token from `DefaultAzureCredential`** and call the **Azure REST API** directly with **`requests`**, passing the token as a **bearer header** and the correct **`api-version`**.

### 🔹 How
```python
import requests
from azure.identity import DefaultAzureCredential

cred = DefaultAzureCredential()
# Get a token for the ARM (management) audience
token = cred.get_token("https://management.azure.com/.default").token

url = ("https://management.azure.com/subscriptions/{sub}/resourceGroups/{rg}"
       "/providers/Microsoft.Some/preview/resource?api-version=2024-01-01-preview")

resp = requests.get(url, headers={"Authorization": f"Bearer {token}"}, timeout=30)
resp.raise_for_status()
data = resp.json()
```

### 🔹 Key points
- **Reuse the same credential** — `cred.get_token("<scope>/.default")` for the right **audience** (`https://management.azure.com/.default` for ARM, data-plane scopes for data APIs).
- **`api-version`** is **mandatory** on ARM REST calls — use the one from the docs.
- Add **retries/timeouts** (Q290) and handle **429/Retry-After**.
- Prefer the **SDK** when it has the feature; REST is the escape hatch for **preview/new** APIs.

> 💡 **Get an Entra token via DefaultAzureCredential.get_token('https://management.azure.com/.default'), then call the Azure REST endpoint with requests, passing the bearer token and the required api-version. Reuse the same credential, add retries/timeouts, and prefer the SDK when it covers the feature.**

### 🔹 One-line interview answer
> *"When the SDK doesn't expose something — usually a new or preview API — I call the Azure REST API directly. I reuse the same DefaultAzureCredential and call get_token with the right scope — management.azure.com/.default for the ARM control plane — to get a bearer token, then use requests to hit the REST endpoint with that token in the Authorization header and the required api-version query parameter, which ARM calls always need. I add the same retry and timeout discipline and handle 429 with Retry-After. It's an escape hatch, so I prefer the SDK whenever it covers the feature and only drop to REST for preview or newly-released capabilities the SDK hasn't caught up with."*

---

<a id="q292"></a>
## Q292. How do you write an idempotent automation script?

### 🔹 Definition
An **idempotent** script produces the **same end state** whether run **once or many times** — re-running it **doesn't duplicate, error, or cause side effects**. Essential for automation that may **retry** or run on a **schedule**.

### 🔹 How to achieve it
| Technique | How |
|---|---|
| **Check-then-act** | Query current state; only act if change is needed ("create if not exists", "stop if running") |
| **Declarative / upsert** | Use create-or-update operations (`begin_create_or_update`) that converge to desired state |
| **Guard side effects** | Don't blindly send/create; check for an existing record first |
| **Use stable identifiers** | Deterministic names/keys so re-runs target the same object |
| **Idempotency keys** | For external calls, pass a client-generated key so duplicates are deduped |
| **Safe on partial failure** | Re-running completes the rest without redoing done work (Q260) |

```python
# Check-then-act (idempotent "ensure stopped")
vm = compute.virtual_machines.instance_view(rg, name)
if is_running(vm):
    compute.virtual_machines.begin_power_off(rg, name).result()
# Running it again: already stopped → no-op, no error
```

### 🔹 Why it matters
- Automation gets **retried** (failures, schedules, pipelines) — idempotency makes retries **safe** (pairs with Q286 retries). Non-idempotent scripts cause **duplicates/errors** on re-run.

> 💡 **Idempotent = same end state no matter how many times it runs. Achieve it with check-then-act (only act if needed), create-or-update/upsert operations, stable identifiers, and idempotency keys for external calls — so retries and scheduled re-runs are safe and don't duplicate or error.**

### 🔹 One-line interview answer
> *"An idempotent script reaches the same end state whether it runs once or ten times, so re-running never duplicates work or errors. I achieve it mainly with check-then-act — query the current state and only act if a change is needed, like 'stop the VM only if it's running' so a second run is a safe no-op — and with declarative create-or-update operations that converge to the desired state rather than blindly creating. I use stable, deterministic identifiers so re-runs target the same objects, and idempotency keys for external API calls so duplicates get deduped. This matters because automation gets retried on failure and runs on schedules, and idempotency is exactly what makes those retries and re-runs safe."*

---

<a id="q293"></a>
## Q293. How do you implement logging in a Python automation script?

### 🔹 Definition
Use the standard **`logging`** module (not `print`) — configured with a **level, format, and handler** — so output is **structured, leveled, timestamped**, and routable to **stdout/files/Azure Monitor**.

### 🔹 How
```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)
log = logging.getLogger(__name__)

log.info("Starting cleanup of %d VMs", len(vms))
log.warning("VM %s not found, skipping", name)
try:
    ...
except Exception:
    log.exception("Failed processing %s", name)   # includes traceback
```

### 🔹 Best practices
| Practice | Why |
|---|---|
| **`logging` not `print`** | Levels, timestamps, routing, filtering |
| **Levels** (DEBUG/INFO/WARN/ERROR) | Control verbosity by env (Q288) |
| **`log.exception()`** in `except` | Captures the stack trace |
| **Structured/JSON logs** (prod) | Queryable in Log Analytics (`python-json-logger`) |
| **Don't log secrets** | Security (Q310) |
| **Correlation/context** | Include run ID / resource name for traceability |
| **Ship to Azure Monitor** | `OpenCensus`/`azure-monitor-opentelemetry` for App Insights |

> 💡 **Use the logging module (not print): configure level + format, get a named logger, log at appropriate levels, use log.exception in except for tracebacks, emit JSON logs for Log Analytics in prod, include context like run/resource IDs, and never log secrets.**

### 🔹 One-line interview answer
> *"I use the standard logging module, never print, because it gives me levels, timestamps, formatting, and routing. I configure a level and format once, get a named logger per module with getLogger(name), and log at appropriate levels — INFO for normal flow, WARNING for recoverable issues, ERROR for failures — controlling verbosity by environment variable. In except blocks I use log.exception, which captures the full traceback. In production I emit structured JSON logs so they're queryable in Log Analytics, include context like a run ID or resource name for traceability, and can ship them to Application Insights via the Azure Monitor OpenTelemetry exporter. And I'm careful never to log secrets or tokens."*

---

<a id="q294"></a>
## Q294. What is the difference between synchronous and asynchronous Azure SDK clients?

### 🔹 Definition
Most Azure SDK libraries ship **two client variants**:
- **Synchronous** (`azure.storage.blob.BlobServiceClient`) — **blocking** calls; simple, sequential.
- **Asynchronous** (`azure.storage.blob.aio.BlobServiceClient`) — **`async`/`await`**, non-blocking — for **high concurrency / I/O-bound** workloads (many simultaneous calls).

### 🔹 How they differ
```python
# Sync
client = BlobServiceClient(url, credential=cred)
blob = client.get_blob_client("c", "b").download_blob().readall()

# Async (note .aio, async/await)
from azure.storage.blob.aio import BlobServiceClient
async with BlobServiceClient(url, credential=cred) as client:
    blob = await client.get_blob_client("c", "b").download_blob()
    data = await blob.readall()
```
| | **Sync** | **Async (.aio)** |
|---|---|---|
| Style | Blocking, sequential | `async/await`, concurrent |
| Best for | Simple scripts, low volume | **Many concurrent I/O ops** (thousands of blobs/messages) |
| Complexity | Low | Higher (event loop, `asyncio`) |
| Import | `azure.x` | `azure.x.aio` |

### 🔹 When to use async
- **I/O-bound, high-concurrency** work — e.g. download/process **thousands of blobs** or handle **many messages/events** concurrently → async gives far better throughput without threads.
- For **simple sequential** automation, **sync is fine** (simpler).

> 💡 **SDK libraries offer sync clients (blocking, simple) and async clients under .aio (async/await, non-blocking). Use async for high-concurrency I/O-bound work — thousands of blobs or messages at once — for much better throughput; sync for simple sequential scripts.**

### 🔹 One-line interview answer
> *"Most Azure SDK libraries ship two client variants. The synchronous client makes blocking calls — simple and sequential, imported from the normal namespace. The asynchronous client lives under a dot-aio submodule and uses async and await for non-blocking I/O. The difference matters for I/O-bound, high-concurrency work: if I need to download and process thousands of blobs or handle many messages or events at once, the async client gives far better throughput on a single thread via the asyncio event loop, whereas doing that synchronously would be slow or need thread pools. For simple sequential automation, the sync client is perfectly fine and less complex, so I choose based on concurrency needs."*

---

<a id="q295"></a>
## Q295. How do you process messages from a Storage Queue or Service Bus in Python?

### 🔹 Definition
- **Storage Queue** — `azure-storage-queue`: **receive → process → delete** (visibility-timeout model — Q98).
- **Service Bus** — `azure-servicebus`: **Peek-Lock receive → process → complete** (or abandon/dead-letter — Q104/Q108).

### 🔹 Storage Queue
```python
from azure.storage.queue import QueueClient
q = QueueClient(account_url, "jobs", credential=cred)

msgs = q.receive_messages(max_messages=10, visibility_timeout=60)
for m in msgs:
    try:
        process(m.content)
        q.delete_message(m)          # delete ONLY after success
    except Exception:
        log.exception("will reappear after visibility timeout")  # not deleted → retried
```

### 🔹 Service Bus (Peek-Lock)
```python
from azure.servicebus import ServiceBusClient
with ServiceBusClient(fqdn, credential=cred) as sb:
    receiver = sb.get_queue_receiver("orders")        # Peek-Lock by default
    for msg in receiver:
        try:
            process(str(msg))
            receiver.complete_message(msg)            # success → remove
        except Exception:
            receiver.abandon_message(msg)             # back for retry (→ DLQ after max)
```

### 🔹 Key points
- **Delete/complete only after successful processing** — so a crash mid-processing → message **reappears/redelivered** (at-least-once — Q98/Q104).
- Service Bus: **`complete`/`abandon`/`dead_letter`**; poison messages auto-**DLQ** after max delivery (Q108).
- **Idempotent processing** (at-least-once → possible duplicates — Q292).

> 💡 **Storage Queue (azure-storage-queue): receive_messages, process, then delete_message only on success — failures reappear after the visibility timeout. Service Bus (azure-servicebus): Peek-Lock receive, then complete_message on success or abandon/dead_letter on failure (auto-DLQ after max). Process idempotently (at-least-once).**

### 🔹 One-line interview answer
> *"For Storage Queue I use azure-storage-queue: receive_messages with a max count and visibility timeout, process each, and call delete_message only after success — so if processing crashes, the message isn't deleted and reappears after the visibility timeout for retry. For Service Bus I use azure-servicebus in Peek-Lock mode: receive, process, then complete_message on success or abandon_message on failure to return it for retry, with poison messages auto-dead-lettered after the max delivery count. The critical rule in both is to acknowledge — delete or complete — only after successful processing, which gives at-least-once delivery, so I make the processing idempotent to handle the possible duplicate redelivery."*

---

<a id="q296"></a>
## Q296. How do you write and deploy an Azure Function in Python?

### 🔹 Definition
An **Azure Function** in Python is an **event-triggered serverless function** — defined with the **Python v2 programming model** (decorators on a `function_app.py`), with **triggers/bindings**, deployed via **Core Tools / CI/CD / zip deploy** (Q118/Q125).

### 🔹 Writing (v2 model)
```python
# function_app.py
import azure.functions as func
app = func.FunctionApp()

@app.timer_trigger(schedule="0 */5 * * * *", arg_name="timer", run_on_startup=False)
def cleanup(timer: func.TimerRequest) -> None:
    logging.info("Scheduled cleanup running")

@app.blob_trigger(arg_name="blob", path="uploads/{name}", connection="AzureWebJobsStorage")
def on_upload(blob: func.InputStream):
    logging.info("New blob: %s (%d bytes)", blob.name, blob.length)

@app.route(route="health")                      # HTTP trigger
def health(req: func.HttpRequest) -> func.HttpResponse:
    return func.HttpResponse("OK")
```

### 🔹 Deploying
| Method | How |
|---|---|
| **Core Tools** | `func azure functionapp publish <app-name>` |
| **CI/CD** | Azure DevOps/GitHub Actions → build + zip deploy |
| **Zip deploy / run-from-package** | Deploy the package; `WEBSITE_RUN_FROM_PACKAGE=1` |
| **IaC** | Terraform/Bicep provisions the Function App + plan |

### 🔹 Key points
- **`requirements.txt`** for deps (installed on deploy).
- **Triggers/bindings** via decorators (timer/blob/HTTP/queue/Event Grid — Q117).
- **Managed identity** for auth to other services (Q305); app settings for config.
- **Consumption plan** for scale-to-zero (watch cold starts — Q124), Premium/Dedicated for steady load.

> 💡 **Write with the Python v2 model — decorators (@app.timer_trigger/@app.blob_trigger/@app.route) on function_app.py with requirements.txt — and deploy via func publish, CI/CD zip deploy, or Terraform/Bicep. Use managed identity for auth and pick the plan (Consumption for scale-to-zero) by workload.**

### 🔹 One-line interview answer
> *"I use the Python v2 programming model — a function_app.py where each function is a decorated handler, like at-app-dot-timer-trigger for a schedule, blob_trigger for a new blob, or route for HTTP — with a requirements.txt for dependencies that's installed on deploy. Triggers and bindings wire it to events declaratively. I deploy with the Core Tools func publish for quick work, but in practice through a CI/CD pipeline that builds and zip-deploys, or provision the Function App with Terraform. I give the function a managed identity so it authenticates to Key Vault, Storage, and other services passwordlessly, keep config in app settings, and pick the plan by workload — Consumption for scale-to-zero accepting cold starts, Premium or Dedicated for steady low-latency load."*

---

<a id="q297"></a>
## Q297. How do you manage Python dependencies and virtual environments for automation?

### 🔹 Definition
Isolate each project's dependencies in a **virtual environment** and pin them in a **requirements file** (or a tool like **Poetry/uv**), so installs are **reproducible** and projects don't conflict.

### 🔹 How
```bash
# venv + pip
python -m venv .venv && source .venv/bin/activate
pip install azure-identity azure-mgmt-compute
pip freeze > requirements.txt        # pin exact versions
pip install -r requirements.txt      # reproduce elsewhere
```
### 🔹 Approaches
| Tool | Notes |
|---|---|
| **venv + pip + requirements.txt** | Standard, simple; `pip freeze` pins versions |
| **pip-tools** (`requirements.in`→`.txt`) | Separates direct deps from the pinned lock |
| **Poetry** / **uv** | Modern: dependency resolution + lock file (`poetry.lock`) + env management |
| **Docker** | Containerize for fully reproducible runtime (CI/automation) |

### 🔹 Best practices
- **Pin versions** (lock file / `pip freeze`) for reproducibility — not floating.
- **Separate venv per project** — no global installs / conflicts.
- **Commit the lock** (`requirements.txt`/`poetry.lock`); **don't commit `.venv`**.
- **Scan deps** (`pip-audit`/Dependabot) for vulnerabilities.
- In **CI/containers**, install from the pinned file for identical builds.

> 💡 **Isolate per project in a venv and pin dependencies in requirements.txt (pip freeze) or a lock file via Poetry/uv/pip-tools, so installs are reproducible. Commit the lock not the venv, scan deps for vulnerabilities, and in CI/Docker install from the pinned file.**

### 🔹 One-line interview answer
> *"I isolate each project in its own virtual environment — a venv — so dependencies don't conflict and nothing's installed globally, and I pin exact versions in a requirements file with pip freeze, or increasingly use Poetry or uv for proper dependency resolution with a lock file. I commit the requirements or lock file but never the venv itself, so anyone — including CI — can reproduce the exact environment with pip install -r. I scan dependencies for vulnerabilities with pip-audit or Dependabot, and for automation that must be fully reproducible I containerize with Docker, installing from the pinned file so the runtime is identical everywhere. The key principle is pinned, isolated, reproducible."*

---

<a id="q298"></a>
## Q298. How do you package a Python automation tool (CLI) for reuse?

### 🔹 Definition
Package the tool as an **installable Python package** with a defined **entry point** (console script), so it installs via **pip** and runs as a **command** — using modern **`pyproject.toml`** packaging.

### 🔹 How
```toml
# pyproject.toml
[project]
name = "azops-tools"
version = "1.0.0"
dependencies = ["azure-identity", "azure-mgmt-compute", "click"]

[project.scripts]
azops = "azops_tools.cli:main"      # `azops` command → main()

[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"
```
```bash
pip install .            # or: pip install -e .  (editable, for dev)
azops stop-idle-vms --rg my-rg      # now a real command
```

### 🔹 Key points
- **`pyproject.toml`** (modern) with **`[project.scripts]`** entry point → a **CLI command** on install.
- Structure as a **package** (`azops_tools/` with `__init__.py`, `cli.py`).
- Use **`click`** or **`argparse`** (Q299) for the CLI.
- **Distribute** via a **private package index** (Azure Artifacts feed) or Git install; **version** it.
- **`pip install -e .`** for editable local dev.

> 💡 **Package it with pyproject.toml defining dependencies and a [project.scripts] entry point so pip install creates a real CLI command; structure as a package, build the CLI with click/argparse, version it, and distribute via a private feed (Azure Artifacts) or Git. Use pip install -e . for dev.**

### 🔹 One-line interview answer
> *"I turn it into a proper installable package with a pyproject.toml that declares the dependencies and, crucially, a project.scripts entry point mapping a command name to a function — so pip install creates a real CLI command the team can just run, not a loose script. I structure the code as a package with an __init__ and a cli module, build the command interface with click or argparse, and version it. I distribute it through a private package feed like Azure Artifacts or a Git install so teammates pip-install it, and use pip install -e dot for editable local development. That makes the automation reusable, versioned, and installable rather than a copy-pasted script."*

---

<a id="q299"></a>
## Q299. How do you parse command-line arguments with argparse?

### 🔹 Definition
**`argparse`** is the standard-library module for building **command-line interfaces** — it defines **arguments/options**, parses `sys.argv`, **validates types**, generates **`--help`**, and supports **subcommands**.

### 🔹 How
```python
import argparse

parser = argparse.ArgumentParser(description="Azure VM automation")
parser.add_argument("--resource-group", "-g", required=True, help="Resource group")
parser.add_argument("--idle-hours", type=int, default=24, help="Idle threshold")
parser.add_argument("--dry-run", action="store_true", help="Preview only")

# subcommands
sub = parser.add_subparsers(dest="command", required=True)
stop = sub.add_parser("stop-idle")
stop.add_argument("--force", action="store_true")

args = parser.parse_args()
if args.dry_run:
    print(f"[dry-run] would act on {args.resource_group}")
```

### 🔹 Key features
| Feature | How |
|---|---|
| **Required/optional** | `required=True`; defaults via `default=` |
| **Type validation** | `type=int` (argparse converts + errors) |
| **Flags** | `action="store_true"` (e.g. `--dry-run`) |
| **Choices** | `choices=["dev","prod"]` |
| **Subcommands** | `add_subparsers()` (git-style `tool stop-idle`) |
| **Auto `--help`** | Generated from descriptions |

### 🔹 Best practices
- **`--dry-run`** flag for destructive automation (preview before acting — Q309).
- **Validate** inputs (types/choices); let argparse produce clear errors + help.
- For richer CLIs, **`click`** (decorator-based) is a popular alternative.

> 💡 **argparse (stdlib) defines arguments and options, validates types, auto-generates --help, and supports subcommands via add_subparsers. Use required/default, action='store_true' for flags like --dry-run, and choices for validation — or click for a richer decorator-based CLI.**

### 🔹 One-line interview answer
> *"I use argparse from the standard library. I create an ArgumentParser, add arguments with add_argument — marking some required, giving defaults, setting type=int so it validates and converts, action=store_true for boolean flags like --dry-run, and choices to restrict values — then call parse_args, which validates and auto-generates a --help. For a tool with multiple commands I use add_subparsers for a git-style interface like 'tool stop-idle'. I always include a --dry-run flag on destructive automation so I can preview before acting. For richer CLIs I'll reach for click, which is decorator-based, but argparse covers most automation needs with zero dependencies."*

---

<a id="q300"></a>
## Q300. How do you write unit tests for a Python automation script?

### 🔹 Definition
Write **unit tests with `pytest`** (or `unittest`) that test your **logic in isolation** — **mocking external calls** (Azure SDK, HTTP) so tests are **fast, deterministic, and don't touch real Azure** (Q301).

### 🔹 How
```python
# code: filters idle VMs (pure logic — easy to test)
def filter_idle(vms, idle_hours):
    return [vm for vm in vms if vm.idle_hours >= idle_hours]

# test_cleanup.py
import pytest
from cleanup import filter_idle

def test_filter_idle_returns_only_idle():
    vms = [FakeVM("a", 30), FakeVM("b", 2)]
    result = filter_idle(vms, idle_hours=24)
    assert [vm.name for vm in result] == ["a"]

def test_filter_idle_empty():
    assert filter_idle([], 24) == []
```

### 🔹 Best practices
| Practice | Why |
|---|---|
| **Separate logic from I/O** | Pure functions (filtering/decisions) are trivial to test; keep SDK calls thin |
| **Mock external calls** | No real Azure — use `unittest.mock`/`pytest` fixtures (Q301) |
| **pytest** | Simple asserts, fixtures, parametrize |
| **`@pytest.mark.parametrize`** | Many input/output cases concisely |
| **Test edge cases** | Empty input, errors, boundaries |
| **Run in CI** | On every PR (Q270) |
| **Coverage** | `pytest-cov` to track |

### 🔹 Key design point
- **Design for testability** — isolate the **decision logic** (pure functions) from the **side-effecting SDK calls**; test the logic directly and mock the SDK at the boundary.

> 💡 **Use pytest, separate pure decision logic from side-effecting SDK/HTTP calls so the logic is trivially testable, mock external calls (unittest.mock) so tests never touch real Azure, parametrize for many cases, cover edge cases, and run in CI with coverage.**

### 🔹 One-line interview answer
> *"I use pytest, and the key is designing for testability — I separate the pure decision logic, like filtering which VMs are idle, from the side-effecting SDK calls, so the logic is just a function I can test directly with simple asserts. I mock external calls with unittest.mock so tests are fast, deterministic, and never touch real Azure. I use parametrize to cover many input-output cases concisely, test edge cases like empty input and error conditions, track coverage with pytest-cov, and run the whole suite in CI on every PR. So the discipline is thin SDK boundaries, pure testable logic, and mocking at the edges."*

---

<a id="q301"></a>
## Q301. How do you mock Azure SDK calls in tests?

### 🔹 Definition
Use **`unittest.mock`** (`MagicMock`, `patch`) — or pytest's `mocker` fixture — to **replace the Azure SDK client/methods with fakes** that return canned data or raise specific exceptions, so tests **never call real Azure**.

### 🔹 How
```python
from unittest.mock import MagicMock, patch
from azure.core.exceptions import ResourceNotFoundError

# 1) Patch the client where it's USED
@patch("cleanup.ComputeManagementClient")
def test_stop_idle(mock_client_cls):
    mock_client = mock_client_cls.return_value
    mock_client.virtual_machines.list_all.return_value = [FakeVM("a", 30)]

    run_cleanup("sub-id")

    mock_client.virtual_machines.begin_power_off.assert_called_once_with("rg", "a")

# 2) Simulate an error path
def test_handles_missing_vm(mocker):
    client = mocker.MagicMock()
    client.virtual_machines.get.side_effect = ResourceNotFoundError("gone")
    # assert the code handles it gracefully
```

### 🔹 Key techniques
| Technique | Use |
|---|---|
| **`patch("module.Client")`** | Replace the SDK client **where imported/used** (not where defined) |
| **`.return_value`** | Set what a method returns (canned data) |
| **`.side_effect = Exception`** | Simulate **errors** (test exception handling) |
| **`.assert_called_with(...)`** | Verify the code **called the SDK correctly** |
| **`mocker` fixture** (`pytest-mock`) | Cleaner patching in pytest |

### 🔹 Principles
- **Patch where it's used**, not where it's defined (common gotcha).
- Mock **both success and failure** paths (return values + `side_effect`).
- **Assert interactions** (`assert_called_once_with`) to verify behavior, not just output.

> 💡 **Use unittest.mock patch/MagicMock (or pytest's mocker) to replace the SDK client where it's used — set .return_value for canned data, .side_effect for simulated errors, and assert_called_with to verify correct calls — so tests never hit real Azure and cover both success and failure paths.**

### 🔹 One-line interview answer
> *"I use unittest.mock — patch and MagicMock, or pytest's mocker fixture. I patch the Azure SDK client where it's used, not where it's defined, which is the classic gotcha, then set return_value on its methods to feed canned data like a fake list of VMs, and use side_effect to raise a specific exception like ResourceNotFoundError so I can test my error-handling paths. I also assert on the interactions — assert_called_once_with — to verify my code called the SDK correctly, for example that it powered off exactly the idle VM. That way tests are fast and deterministic, never touch real Azure, and cover both the success and failure paths."*

---

<a id="q302"></a>
## Q302. How do you handle large data processing or file operations efficiently?

### 🔹 Definition
Process data **incrementally / in streams** rather than loading everything into memory — using **generators, chunked reads, streaming SDK APIs, and batching** — so memory stays bounded regardless of data size.

### 🔹 Techniques
| Technique | How |
|---|---|
| **Stream, don't load** | Iterate a file/blob line-by-line or in chunks, not `read()` all |
| **Generators** | `yield` items so you process one at a time (lazy, O(1) memory) |
| **Chunked blob download/upload** | SDK streams; read in blocks |
| **Batching** | Process N at a time (DB writes, API calls) |
| **`pandas` chunksize** | `pd.read_csv(..., chunksize=10000)` for big CSVs |
| **Parallelism** | async / multiprocessing for CPU/IO-bound (Q308) |
| **Server-side filtering** | Query/filter at the source (Kusto/SQL) so less data transfers |

```python
# Stream a large blob line-by-line (bounded memory)
stream = blob.download_blob()
for chunk in stream.chunks():          # process block-by-block
    handle(chunk)

# Generator — lazy processing
def read_lines(path):
    with open(path) as f:
        for line in f:                 # one line at a time
            yield line.strip()
```

### 🔹 Principles
- **Bounded memory** — never load a whole large dataset if you can stream it.
- **Push work to the source** — filter/aggregate server-side (Kusto, SQL, blob query) to transfer less.
- **Parallelize** I/O-bound work (async) or CPU-bound work (multiprocessing) when throughput matters.

> 💡 **Stream/chunk instead of loading into memory — generators that yield, chunked blob/file reads, pandas chunksize, batching — so memory stays bounded. Filter server-side to transfer less, and parallelize with async (I/O) or multiprocessing (CPU) for throughput.**

### 🔹 One-line interview answer
> *"The core principle is bounded memory — stream and chunk instead of loading everything at once. I read files and blobs line-by-line or block-by-block rather than reading the whole thing, use generators that yield items so processing is lazy and memory stays constant, read big CSVs with pandas chunksize, and batch writes and API calls N at a time. I push work to the source where possible — filtering and aggregating server-side in Kusto or SQL so less data transfers in the first place. And when throughput is the bottleneck I parallelize: async for I/O-bound work like thousands of blob operations, or multiprocessing for CPU-bound work. So memory is bounded regardless of data size, and I scale with concurrency."*

---

<a id="q303"></a>
## Q303. How do you run shell commands from Python safely (subprocess)?

### 🔹 Definition
Use the **`subprocess`** module — **`subprocess.run`** with a **list of arguments** (never `shell=True` on untrusted input), **capture output**, **check the return code**, and **set a timeout**.

### 🔹 How (safe)
```python
import subprocess

result = subprocess.run(
    ["az", "vm", "list", "--resource-group", rg, "-o", "json"],  # LIST, not a string
    capture_output=True, text=True,
    check=True,            # raise CalledProcessError on non-zero exit
    timeout=60,            # don't hang forever
)
data = result.stdout
```

### 🔹 Safety rules
| Rule | Why |
|---|---|
| **Args as a list**, not a string | Avoids **shell injection** |
| **Avoid `shell=True`** (esp. with user input) | `shell=True` + interpolated input = injection risk |
| **`check=True`** | Raise on failure (catch `CalledProcessError`) |
| **`timeout=`** | Prevent hangs |
| **`capture_output=True, text=True`** | Get stdout/stderr as strings |
| **Validate/sanitize** any dynamic args | Defense in depth |

### 🔹 Better: use the SDK
- Prefer the **Azure SDK** over shelling out to `az` CLI when possible — native, testable, no subprocess parsing. Use `subprocess` for tools without a Python API (e.g. `kubectl`, `terraform`, custom binaries).

> 💡 **Use subprocess.run with args as a LIST (never shell=True on untrusted input — injection risk), check=True to raise on failure, capture_output + text for strings, and a timeout to prevent hangs. Prefer the Azure SDK over shelling to az; use subprocess for tools with no Python API.**

### 🔹 One-line interview answer
> *"I use subprocess.run, passing the command as a list of arguments rather than a single string, which avoids shell injection — and I avoid shell=True entirely, especially with any dynamic input. I set check=True so a non-zero exit raises CalledProcessError I can handle, capture_output with text=True to get stdout and stderr as strings, and a timeout so it can't hang forever. For anything with dynamic arguments I validate and sanitize them as defense in depth. But my first choice is the Azure SDK over shelling out to the az CLI — it's native, testable, and avoids parsing CLI output — so I reserve subprocess for tools that have no Python API, like kubectl or terraform."*

---

<a id="q304"></a>
## Q304. How do you schedule a recurring Python automation job in Azure?

### 🔹 Definition
Several Azure options to run Python on a schedule — chosen by **weight and context**:
| Option | Best for |
|---|---|
| **Timer-triggered Azure Function** | Lightweight, event/serverless, cron schedule (Q296) — the common pick |
| **Azure Automation runbook** (Python) | Ops/cloud automation, hybrid, built-in scheduling + managed identity |
| **Container Apps Job / ACI (scheduled)** | Containerized job on a schedule |
| **AKS CronJob** | If you already run Kubernetes |
| **Logic Apps + Function** | Low-code orchestration triggering a function |
| **Azure DevOps scheduled pipeline** | If it fits the CI/CD toolchain |

### 🔹 Example (Timer Function — most common)
```python
@app.timer_trigger(schedule="0 0 2 * * *", arg_name="t")  # 02:00 daily (NCRONTAB)
def nightly_cleanup(t: func.TimerRequest) -> None:
    run_cleanup()
```
- **NCRONTAB** schedule (6 fields incl. seconds).
- **Managed identity** for auth (Q305); **app settings** for config.

### 🔹 Choosing
- **Function (timer)** — lightweight, serverless, scale-to-zero → the default for a recurring script.
- **Automation runbook** — classic **cloud-ops** automation (start/stop VMs, patching) with native scheduling + hybrid worker.
- **AKS CronJob / Container Apps Job** — when containerized or K8s-native.

> 💡 **Use a timer-triggered Azure Function (NCRONTAB schedule) for a lightweight serverless recurring script — the common default — or an Azure Automation Python runbook for classic cloud-ops with built-in scheduling, or an AKS CronJob / Container Apps Job if containerized. Authenticate with managed identity.**

### 🔹 One-line interview answer
> *"The common default is a timer-triggered Azure Function with an NCRONTAB schedule — lightweight, serverless, scale-to-zero, and it authenticates with a managed identity. For classic cloud-operations automation like starting and stopping VMs or patching, I'd use an Azure Automation Python runbook, which has built-in scheduling and hybrid workers for on-prem reach. If the workload is containerized I'd use a Container Apps Job or an AKS CronJob, and if it fits the CI toolchain, a scheduled Azure DevOps pipeline. So I pick by weight and context — Function for a simple recurring script, Automation runbook for ops tasks, CronJob when I'm already on Kubernetes — always with managed identity for auth."*

---

<a id="q305"></a>
## Q305. How do you use managed identity from Python running on Azure compute?

### 🔹 Definition
When Python runs on **Azure compute** (VM, App Service, Functions, AKS, Container Apps) with a **managed identity** assigned, **`DefaultAzureCredential`** (or `ManagedIdentityCredential`) **automatically uses that identity** to get tokens — **no credentials in code**.

### 🔹 How
```python
from azure.identity import DefaultAzureCredential, ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient

# System-assigned (or default): just use DefaultAzureCredential
cred = DefaultAzureCredential()

# User-assigned: specify the client ID
cred = ManagedIdentityCredential(client_id="<user-assigned-mi-client-id>")

client = SecretClient("https://myvault.vault.azure.net", cred)
secret = client.get_secret("db-password")        # authenticated via the MI
```

### 🔹 Key points
| Point | Detail |
|---|---|
| **No secrets** | The platform injects tokens; nothing stored in code/config |
| **System vs user-assigned** | System = tied to the resource; user-assigned = standalone, specify `client_id` (Q182) |
| **RBAC** | Grant the MI the roles it needs (e.g. Key Vault Secrets User) — least privilege (Q310) |
| **Same code local→cloud** | `DefaultAzureCredential` uses CLI locally, MI in Azure (Q280) |
| **AKS** | Use **workload identity** (federated) — the modern AKS pattern (Q189) |

> 💡 **On Azure compute with a managed identity, DefaultAzureCredential (or ManagedIdentityCredential with client_id for user-assigned) automatically uses it to get tokens — no secrets in code. Grant the MI least-privilege RBAC; on AKS use workload identity.**

### 🔹 One-line interview answer
> *"When my Python runs on Azure compute that has a managed identity — a VM, App Service, Function, or AKS pod — DefaultAzureCredential automatically detects and uses that identity to get Entra tokens, so there are no credentials in code or config at all; the platform injects the token. For a system-assigned identity I just use DefaultAzureCredential; for a user-assigned one I pass its client ID to ManagedIdentityCredential. I grant the identity only the least-privilege RBAC roles it needs, like Key Vault Secrets User. And because DefaultAzureCredential falls back to my CLI login locally, the same code runs in both places. On AKS specifically, the modern pattern is workload identity, which federates the pod's service account to an Entra identity."*

---

<a id="q306"></a>
## Q306. How do you query Azure Monitor / Log Analytics from Python?

### 🔹 Definition
Use the **`azure-monitor-query`** library — **`LogsQueryClient`** to run **KQL (Kusto) queries** against a **Log Analytics workspace**, and **`MetricsQueryClient`** for platform metrics — authenticated with `DefaultAzureCredential`.

### 🔹 How
```python
from azure.identity import DefaultAzureCredential
from azure.monitor.query import LogsQueryClient
from datetime import timedelta

client = LogsQueryClient(DefaultAzureCredential())

query = """
AzureDiagnostics
| where TimeGenerated > ago(1h)
| where ResultType != 'Success'
| summarize count() by Resource
"""
resp = client.query_workspace(
    workspace_id="<workspace-id>",
    query=query,
    timespan=timedelta(hours=1),
)
for table in resp.tables:
    for row in table.rows:
        print(row)
```

### 🔹 Key points
- **KQL** is the query language (Q over logs — Q on metrics via `MetricsQueryClient`).
- **`query_workspace`** (Log Analytics) / **`query_resource`** (resource metrics).
- Auth via **`DefaultAzureCredential`**; identity needs **Log Analytics Reader** / **Monitoring Reader**.
- Use for **automated reporting, alerting logic, cost/usage analysis, pulling metrics into custom dashboards/scripts**.

> 💡 **Use azure-monitor-query: LogsQueryClient.query_workspace to run KQL against a Log Analytics workspace, MetricsQueryClient for platform metrics, authenticated with DefaultAzureCredential (Log Analytics/Monitoring Reader role). Iterate resp.tables/rows — for automated reporting, alerting, and usage analysis.**

### 🔹 One-line interview answer
> *"I use the azure-monitor-query library. For logs I create a LogsQueryClient with a DefaultAzureCredential and call query_workspace with the workspace ID, a KQL query, and a timespan, then iterate the result's tables and rows — for example summarizing non-success results by resource over the last hour. For platform metrics there's MetricsQueryClient with query_resource. The identity needs the Log Analytics Reader or Monitoring Reader role. I use this to automate reporting, build custom alerting logic, analyze cost and usage, or pull metrics into scripts and dashboards — it's how I programmatically get at the telemetry that's otherwise in the Portal."*

---

<a id="q307"></a>
## Q307. How do you work with Event Hubs in Python (send and consume)?

### 🔹 Definition
Use the **`azure-eventhub`** library — **`EventHubProducerClient`** to **send** events (batched), and **`EventHubConsumerClient`** to **consume**, with a **`BlobCheckpointStore`** (`azure-eventhub-checkpointstoreblob`) for **checkpointing** (Q59/Q66).

### 🔹 Sending
```python
from azure.identity import DefaultAzureCredential
from azure.eventhub import EventHubProducerClient, EventData

producer = EventHubProducerClient(
    fully_qualified_namespace="myns.servicebus.windows.net",
    eventhub_name="telemetry", credential=DefaultAzureCredential())

batch = producer.create_batch()
batch.add(EventData("event-1"))
batch.add(EventData("event-2"))
producer.send_batch(batch)          # efficient batched send
```

### 🔹 Consuming (with checkpointing)
```python
from azure.eventhub import EventHubConsumerClient
from azure.eventhub.extensions.checkpointstoreblob import BlobCheckpointStore

checkpoint = BlobCheckpointStore(blob_account_url, "checkpoints", credential=cred)
consumer = EventHubConsumerClient(
    fully_qualified_namespace="myns.servicebus.windows.net",
    eventhub_name="telemetry", consumer_group="$Default",
    checkpoint_store=checkpoint, credential=cred)

def on_event(ctx, event):
    process(event.body_as_str())
    ctx.update_checkpoint(event)     # commit progress → resume here on restart

consumer.receive(on_event=on_event)
```

### 🔹 Key points
- **Batch sends** (`create_batch`/`send_batch`) for throughput; **partition key** for ordering (Q58).
- **Checkpointing** (blob store) → consumers **resume from last committed offset** after restart; **one active reader per partition per consumer group** (Q57).
- **`DefaultAzureCredential`** (managed identity) — no connection string needed (Q62).
- Async variants under `.aio` for high throughput (Q294).

> 💡 **azure-eventhub: EventHubProducerClient with create_batch/send_batch to send (partition key for ordering), EventHubConsumerClient with a BlobCheckpointStore to consume and update_checkpoint so it resumes from the last offset on restart. Auth with managed identity; use async clients for high throughput.**

### 🔹 One-line interview answer
> *"I use the azure-eventhub library. To send, I create an EventHubProducerClient against the namespace with a DefaultAzureCredential, build a batch with create_batch, add EventData, and send_batch — batching for throughput, with a partition key when I need ordering. To consume, I create an EventHubConsumerClient with a consumer group and, importantly, a BlobCheckpointStore, and in my event handler I process the event then call update_checkpoint — so if the consumer restarts it resumes from the last committed offset rather than reprocessing everything, and there's one active reader per partition per consumer group. Auth is managed identity, no connection string, and for high throughput I use the async clients under the aio namespace. It's conceptually like consuming from Kinesis in AWS."*

---

<a id="q308"></a>
## Q308. How do you handle concurrency (threads vs async vs multiprocessing) for automation?

### 🔹 Definition
Choose the concurrency model by **what bounds the work**:
| Model | Best for | Why |
|---|---|---|
| **asyncio (async/await)** | **I/O-bound, high concurrency** (many API/network calls) | Single thread, event loop — thousands of concurrent I/O ops cheaply (Q294) |
| **Threads (`ThreadPoolExecutor`)** | **I/O-bound, moderate** / blocking libraries | Simple parallel I/O; GIL limits CPU work |
| **Multiprocessing (`ProcessPoolExecutor`)** | **CPU-bound** (heavy computation) | Separate processes bypass the **GIL** → true parallelism |

### 🔹 The deciding factor: I/O-bound vs CPU-bound
- **I/O-bound** (waiting on Azure APIs, network, disk) → **async** (best scale) or **threads** (simpler). The **GIL doesn't hurt** because threads release it during I/O.
- **CPU-bound** (data crunching, compression) → **multiprocessing** — the **GIL** prevents threads from parallelizing CPU work, so you need separate processes.

```python
from concurrent.futures import ThreadPoolExecutor
# I/O-bound: parallel API calls with threads (simple)
with ThreadPoolExecutor(max_workers=10) as ex:
    results = list(ex.map(get_vm_status, vm_names))
```

### 🔹 Practical guidance
- **Most DevOps automation is I/O-bound** (calling Azure) → **async** for large fan-out, **ThreadPoolExecutor** for simple moderate parallelism.
- **Reserve multiprocessing** for genuinely CPU-heavy work.
- Mind **rate limits/throttling** (Q286) when fanning out — cap concurrency.

> 💡 **Pick by bound: async (or threads) for I/O-bound work like many Azure API calls — the GIL doesn't hurt since I/O releases it; multiprocessing for CPU-bound work to bypass the GIL. Most DevOps automation is I/O-bound → async for big fan-out, ThreadPoolExecutor for simple parallelism — and cap concurrency to respect throttling.**

### 🔹 One-line interview answer
> *"I choose by what bounds the work. Most DevOps automation is I/O-bound — waiting on Azure API calls, network, disk — and for that I use asyncio for large fan-out because a single event loop handles thousands of concurrent I/O operations cheaply, or a ThreadPoolExecutor for simpler moderate parallelism; the GIL doesn't hurt there because threads release it during I/O. For genuinely CPU-bound work like heavy data crunching or compression, I use multiprocessing with a ProcessPoolExecutor, because the GIL prevents threads from parallelizing CPU work and separate processes get true parallelism. So async or threads for I/O, multiprocessing for CPU — and when I fan out across many Azure calls I cap the concurrency to respect throttling limits."*

---

<a id="q309"></a>
## Q309. Write a Python script to find and stop idle VMs across a subscription.

### 🔹 "How to answer in the interview"
A **coding + judgment** question. They want: the **right SDK usage**, a **dry-run** safety flag, **idempotency**, **error handling**, and sensible **idle criteria** (not just "stop everything"). Narrate the design, then the code.

### 🔹 Design
1. **Auth** with `DefaultAzureCredential`.
2. **List** VMs across the subscription (`list_all`).
3. **Determine "idle"** — ideally via a **metric** (avg CPU < threshold over N days from Azure Monitor — Q306); simplest heuristic shown with a tag/CPU check.
4. **Dry-run** by default; only stop with `--apply`.
5. **Idempotent** — skip VMs already deallocated; **deallocate** (not just stop) to save compute cost (Q29).
6. **Log + handle errors** per VM (one failure doesn't stop the rest).

### 🔹 Code
```python
import argparse, logging, sys
from datetime import timedelta
from azure.identity import DefaultAzureCredential
from azure.mgmt.compute import ComputeManagementClient
from azure.monitor.query import MetricsQueryClient
from azure.core.exceptions import HttpResponseError

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("idle-vms")

def avg_cpu(metrics, vm_id, hours):
    resp = metrics.query_resource(
        vm_id, metric_names=["Percentage CPU"],
        timespan=timedelta(hours=hours), granularity=timedelta(hours=1),
        aggregations=["Average"])
    vals = [d.average for m in resp.metrics for ts in m.timeseries
            for d in ts.data if d.average is not None]
    return sum(vals) / len(vals) if vals else 0.0

def main():
    p = argparse.ArgumentParser(description="Stop idle VMs in a subscription")
    p.add_argument("--subscription-id", required=True)
    p.add_argument("--cpu-threshold", type=float, default=5.0, help="avg %% CPU")
    p.add_argument("--window-hours", type=int, default=24)
    p.add_argument("--apply", action="store_true", help="actually deallocate (default: dry-run)")
    args = p.parse_args()

    cred = DefaultAzureCredential()
    compute = ComputeManagementClient(cred, args.subscription_id)
    metrics = MetricsQueryClient(cred)

    stopped = 0
    for vm in compute.virtual_machines.list_all():
        rg = vm.id.split("/")[4]
        try:
            # idempotent: skip if already deallocated
            iv = compute.virtual_machines.instance_view(rg, vm.name)
            power = next((s.code for s in iv.statuses if s.code.startswith("PowerState")), "")
            if "deallocated" in power:
                log.info("SKIP %s (already deallocated)", vm.name)
                continue

            cpu = avg_cpu(metrics, vm.id, args.window_hours)
            if cpu < args.cpu_threshold:
                if args.apply:
                    log.info("DEALLOCATE %s (avg CPU %.1f%%)", vm.name, cpu)
                    compute.virtual_machines.begin_deallocate(rg, vm.name).result()
                    stopped += 1
                else:
                    log.info("[dry-run] would deallocate %s (avg CPU %.1f%%)", vm.name, cpu)
            else:
                log.info("KEEP %s (avg CPU %.1f%%)", vm.name, cpu)
        except HttpResponseError as e:
            log.error("Error on %s: %s", vm.name, e.message)   # continue with the rest

    log.info("Done. %s %d VMs", "Deallocated" if args.apply else "[dry-run] would deallocate", stopped)

if __name__ == "__main__":
    try:
        main()
    except Exception:
        log.exception("Script failed")
        sys.exit(1)
```

### 🔹 Why this is a strong answer
- **Metric-based idle** (avg CPU over a window), not a guess.
- **Dry-run by default** (`--apply` to act) — safe for destructive automation.
- **Idempotent** (skips already-deallocated), **`begin_deallocate`** (saves cost vs stop — Q29).
- **Per-VM error handling** (one failure doesn't abort), **logging**, **non-zero exit** on fatal error.
- **Managed identity** ready (`DefaultAzureCredential`) + least-privilege RBAC.

> 💡 **Auth with DefaultAzureCredential, list_all VMs, judge idle by avg CPU over a window via MetricsQueryClient, default to dry-run with an --apply flag, skip already-deallocated VMs (idempotent), begin_deallocate to save cost, handle errors per-VM, and log + exit non-zero on failure.**

### 🔹 One-line interview answer
> *"I'd authenticate with DefaultAzureCredential, list all VMs in the subscription with list_all, and judge idle by average CPU over a window — say under 5% over 24 hours — queried from Azure Monitor via MetricsQueryClient rather than guessing. Critically I'd default to dry-run and require an --apply flag to actually act, since this is destructive. For each VM I check its power state and skip ones already deallocated so it's idempotent, then begin_deallocate — not just stop — so we stop paying for compute, catching errors per-VM so one failure doesn't abort the whole run, logging each decision, and exiting non-zero on a fatal error. That gives a safe, idempotent, metric-driven script that's ready to run under a managed identity with least-privilege RBAC."*

---

<a id="q310"></a>
## Q310. How do you secure a Python automation script (secrets, least privilege, logging)?

### 🔹 Definition
Secure automation across **identity, secrets, permissions, code, and output** — so it can't leak credentials, can't do more than needed, and leaves an auditable trail.

### 🔹 The security checklist
| Area | Practice |
|---|---|
| **Auth** | **Managed identity / `DefaultAzureCredential`** — no secrets in code (Q305); workload identity on AKS |
| **Secrets** | From **Key Vault at runtime** (Q284) or CI secret store — never hardcoded/committed |
| **Least privilege** | Grant the identity **only the RBAC roles/scope it needs** (Q195) — e.g. read-only where possible, specific RG not whole subscription |
| **No secret logging** | Never log tokens/keys/secret values; scrub sensitive fields (Q293) |
| **Input validation** | Validate args/config; avoid `shell=True`/injection (Q303); `yaml.safe_load` (Q289) |
| **Dependencies** | Pin + scan (`pip-audit`/Dependabot) for vulns (Q297) |
| **Dry-run + approvals** | Destructive actions behind `--apply`/approval (Q309) |
| **Audit** | Log actions with context (who/what/when); ship to Log Analytics (Q293/Q306) |
| **Transport** | HTTPS only; verify TLS (don't disable verification) |
| **Idempotency** | Safe to re-run (Q292) |

### 🔹 The priorities
1. **Passwordless identity** (managed identity) + **least-privilege RBAC** — the two biggest wins.
2. **Secrets only from Key Vault**, never in code/logs.
3. **Safe inputs + scanned deps**; **dry-run** destructive ops; **audit** everything.

> 💡 **Secure it end-to-end: managed identity (no secrets in code) with least-privilege RBAC, secrets from Key Vault at runtime never hardcoded, never log secrets, validate inputs and avoid shell injection, pin + scan dependencies, gate destructive actions behind dry-run/approval, and audit actions to Log Analytics over HTTPS.**

### 🔹 One-line interview answer
> *"I secure it across identity, secrets, permissions, code, and output. First, passwordless identity — the script runs under a managed identity via DefaultAzureCredential, so there are no secrets in code, and I grant that identity only the least-privilege RBAC it needs, scoped to a specific resource group rather than the whole subscription, read-only where possible. Secrets come from Key Vault at runtime, never hardcoded or committed, and I never log tokens or secret values. I validate inputs, avoid shell=True and use yaml.safe_load to prevent injection, and pin and scan dependencies for vulnerabilities. Destructive actions sit behind a dry-run and an approval, I audit every action with context to Log Analytics, use HTTPS with TLS verification on, and keep the script idempotent. The two biggest wins are managed identity and least-privilege RBAC."*

---
