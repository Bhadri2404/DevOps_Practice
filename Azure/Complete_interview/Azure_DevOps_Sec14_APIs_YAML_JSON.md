# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 14: APIs, YAML and JSON

> **20 questions.** REST API concepts, consuming/designing APIs, and the YAML/JSON that pipelines, IaC, and Kubernetes manifests are built from — the everyday data-format and integration fluency a DevOps engineer needs.
> **Format per question:** Definition → Explanation → Example → One-line interview answer.
> 💡 These are mostly format/protocol fundamentals — concise, high-confidence answers are what interviewers want here.

---

## 📑 Table of Contents — Section 14

- [Q311. What is a REST API, and what are its core principles?](#q311)
- [Q312. What are the main HTTP methods and their semantics (GET/POST/PUT/PATCH/DELETE)?](#q312)
- [Q313. What do the common HTTP status code families mean?](#q313)
- [Q314. What is the difference between PUT and PATCH, and which is idempotent?](#q314)
- [Q315. How do you authenticate to APIs (API keys, OAuth2, bearer tokens, mTLS)?](#q315)
- [Q316. What is the difference between synchronous REST, webhooks, and async APIs?](#q316)
- [Q317. What is OpenAPI/Swagger, and how is it used?](#q317)
- [Q318. How do you handle API versioning?](#q318)
- [Q319. How do you handle rate limiting and pagination when consuming an API?](#q319)
- [Q320. What is the difference between REST, GraphQL and gRPC?](#q320)
- [Q321. What is YAML, and what are its key syntax rules?](#q321)
- [Q322. What are common YAML pitfalls (indentation, types, the Norway problem)?](#q322)
- [Q323. What are YAML anchors, aliases and merge keys?](#q323)
- [Q324. What is JSON, and how does it differ from YAML?](#q324)
- [Q325. How do you validate YAML and JSON against a schema?](#q325)
- [Q326. How do you query and transform JSON (jq, JMESPath)?](#q326)
- [Q327. How is YAML used in Azure DevOps pipelines and Kubernetes manifests?](#q327)
- [Q328. How do you handle multi-document YAML and environment-specific overrides?](#q328)
- [Q329. How do you manage secrets in YAML/JSON configuration safely?](#q329)
- [Q330. How do you debug a malformed YAML or JSON file?](#q330)

---

<a id="q311"></a>
## Q311. What is a REST API, and what are its core principles?

### 🔹 Definition
A **REST API** (Representational State Transfer) is an architectural style for web APIs where **resources** (identified by **URLs**) are manipulated using **standard HTTP methods**, exchanging **representations** (usually JSON) in a **stateless** client-server model.

### 🔹 Core principles
| Principle | Meaning |
|---|---|
| **Resource-based** | Everything is a **resource** with a **URI** (`/vms/123`) |
| **HTTP methods** | Standard verbs map to actions (GET/POST/PUT/PATCH/DELETE — Q312) |
| **Stateless** | Each request carries **all context** (no server session) — scalable |
| **Client-server** | Separation of concerns (UI vs data) |
| **Uniform interface** | Consistent, predictable conventions |
| **Representations** | Resources exchanged as **JSON** (or XML) |
| **Cacheable** | Responses can be cached (GET) |
| **HATEOAS** (ideal) | Responses include links to related actions (often partial in practice) |

### 🔹 Example
```
GET    /api/v1/vms          → list VMs
GET    /api/v1/vms/123      → get VM 123
POST   /api/v1/vms          → create a VM
DELETE /api/v1/vms/123      → delete VM 123
```

> 💡 **REST = resources identified by URLs, manipulated with standard HTTP methods, exchanging JSON representations, in a stateless client-server model with a uniform, cacheable interface. Statelessness is the key scalability property — each request is self-contained.**

### 🔹 One-line interview answer
> *"REST — Representational State Transfer — is an architectural style where everything is a resource identified by a URL, and you manipulate those resources with standard HTTP methods, exchanging representations, usually JSON. Its core principles are being resource-based with clean URIs, using the standard HTTP verbs consistently, and above all being stateless — each request carries all the context it needs with no server-side session, which is what makes REST horizontally scalable. It's also client-server separated, has a uniform predictable interface, and GET responses are cacheable. So a VMs API would be GET slash vms to list, GET slash vms slash id to fetch one, POST to create, DELETE to remove — predictable verbs on resource URLs."*

---

<a id="q312"></a>
## Q312. What are the main HTTP methods and their semantics (GET/POST/PUT/PATCH/DELETE)?

### 🔹 Definition
HTTP methods (verbs) define the **action** on a resource, each with defined **semantics** around **safety** (no side effects) and **idempotency** (same result if repeated).

### 🔹 The methods
| Method | Action | Safe? | Idempotent? |
|---|---|---|---|
| **GET** | **Read** a resource | ✅ Yes | ✅ Yes |
| **POST** | **Create** (or non-idempotent action) | ❌ No | ❌ **No** (repeat → duplicates) |
| **PUT** | **Replace** / create at a known URI (full update) | ❌ No | ✅ **Yes** |
| **PATCH** | **Partial update** | ❌ No | ⚠️ Not necessarily |
| **DELETE** | **Remove** a resource | ❌ No | ✅ Yes (deleting again = still gone) |

### 🔹 Key semantics
- **Safe** = no state change (only **GET**, HEAD, OPTIONS) — safe to cache/prefetch.
- **Idempotent** = calling N times = same end state as calling once (**GET, PUT, DELETE**; **not POST**).
- **POST isn't idempotent** → repeating creates duplicates (use idempotency keys — Q292/Q314).

> 💡 **GET reads (safe + idempotent), POST creates (neither — repeats duplicate), PUT replaces (idempotent), PATCH partially updates (not necessarily idempotent), DELETE removes (idempotent). Safe = no side effects; idempotent = repeating gives the same end state.**

### 🔹 One-line interview answer
> *"GET reads a resource and is both safe — no side effects — and idempotent. POST creates a resource or triggers an action and is neither safe nor idempotent, so repeating it creates duplicates, which is why you need idempotency keys for safe retries. PUT replaces a resource at a known URI as a full update and is idempotent — doing it twice leaves the same state. PATCH is a partial update and isn't necessarily idempotent. DELETE removes a resource and is idempotent, since deleting something already gone leaves it gone. The two properties that matter are safe — no state change, so only GET — and idempotent — repeating gives the same end state, which holds for GET, PUT, and DELETE but not POST."*

---

<a id="q313"></a>
## Q313. What do the common HTTP status code families mean?

### 🔹 Definition
HTTP status codes are **3-digit codes** grouped into **five families** by first digit, telling the client the **outcome** of a request.

### 🔹 The families
| Family | Meaning | Common codes |
|---|---|---|
| **1xx** Informational | Request received, continuing | 100 Continue |
| **2xx** Success | Request succeeded | **200** OK, **201** Created, **202** Accepted, **204** No Content |
| **3xx** Redirection | Further action needed | 301 Moved, 302 Found, **304** Not Modified |
| **4xx** Client error | **The caller's fault** | **400** Bad Request, **401** Unauthorized, **403** Forbidden, **404** Not Found, **409** Conflict, **429** Too Many Requests |
| **5xx** Server error | **The server's fault** | **500** Internal Error, **502** Bad Gateway, **503** Unavailable, **504** Gateway Timeout |

### 🔹 The ones you handle most (DevOps)
- **401 vs 403** — 401 = **not authenticated** (no/bad token); 403 = **authenticated but not authorized** (no permission).
- **429** — **throttling** → back off, respect `Retry-After` (Q286).
- **409** — **conflict** (e.g. resource already exists — Q272).
- **5xx** — **transient server errors** → retry with backoff.

> 💡 **1xx info, 2xx success, 3xx redirect, 4xx client error (your fault — 400/401/403/404/409/429), 5xx server error (their fault — 500/502/503/504). Key distinctions: 401 = not authenticated vs 403 = not authorized; 429 = throttled (back off); 5xx = retry transient.**

### 🔹 One-line interview answer
> *"They're grouped by first digit into five families. 1xx is informational, 2xx is success — 200 OK, 201 Created, 204 No Content. 3xx is redirection, like 304 Not Modified. 4xx is a client error, the caller's fault — 400 Bad Request, 401, 403, 404, 409 Conflict, 429 Too Many Requests. And 5xx is a server error, the server's fault — 500, 502, 503, 504. The distinctions I handle most as a DevOps engineer are 401 versus 403 — 401 means not authenticated, a missing or bad token, while 403 means authenticated but not authorized, no permission — 429 meaning throttled so I back off respecting Retry-After, 409 meaning a conflict like already-exists, and 5xx being transient so I retry with backoff."*

---

<a id="q314"></a>
## Q314. What is the difference between PUT and PATCH, and which is idempotent?

### 🔹 Definition
- **PUT** — **replaces the entire resource** with the payload (full update); if you omit a field, it's typically **cleared/reset**. **Idempotent**.
- **PATCH** — **partially updates** only the fields in the payload (merge); other fields **unchanged**. **Not necessarily idempotent**.

### 🔹 The difference
```
Resource: {name: "vm1", size: "large", tags: {env: "prod"}}

PUT /vms/1  {name: "vm1", size: "small"}
   → {name: "vm1", size: "small"}           # tags GONE (full replace)

PATCH /vms/1  {size: "small"}
   → {name: "vm1", size: "small", tags: {env: "prod"}}   # only size changed
```

### 🔹 Idempotency
- **PUT is idempotent** — replacing with the same payload repeatedly → same end state.
- **PATCH may not be** — depends on the operation (e.g. a PATCH that says "increment counter by 1" is **not** idempotent; a PATCH setting a field to a value **is**). The spec doesn't guarantee it.

> 💡 **PUT replaces the whole resource (omitted fields reset) and is idempotent; PATCH updates only the fields sent (a merge) and isn't necessarily idempotent — an incrementing PATCH repeated changes state each time, while a set-field PATCH is idempotent. Use PUT for full replace, PATCH for partial updates.**

### 🔹 One-line interview answer
> *"PUT replaces the entire resource with the payload — it's a full update, so if I omit a field it typically gets cleared — whereas PATCH applies a partial update, merging only the fields I send and leaving the rest unchanged. On idempotency: PUT is idempotent, because replacing with the same body repeatedly gives the same end state. PATCH isn't necessarily idempotent — it depends on the operation; a PATCH that sets a field to a specific value is idempotent, but a PATCH that says 'increment the counter by one' changes state every time it's applied, so it's not. So I use PUT when I'm replacing the whole resource and PATCH for targeted partial changes."*

---

<a id="q315"></a>
## Q315. How do you authenticate to APIs (API keys, OAuth2, bearer tokens, mTLS)?

### 🔹 Definition
API authentication proves **who** is calling. Common mechanisms, roughly weakest → strongest:
| Method | How | Notes |
|---|---|---|
| **API key** | A static key in a header/query (`X-API-Key`) | Simple; weak (static, no scope/expiry) — treat as a secret |
| **Basic auth** | `Authorization: Basic base64(user:pass)` | Legacy; only over HTTPS |
| **Bearer token (JWT)** | `Authorization: Bearer <token>` | Short-lived signed token; the common modern way |
| **OAuth2 / OIDC** | Token obtained via an **authorization flow** from an IdP (Entra ID) | Standard for delegated/service auth; scopes + expiry |
| **mTLS** | **Mutual TLS** — client + server present certificates | Strongest; both sides verified (zero-trust, service-to-service) |

### 🔹 OAuth2 (the standard for cloud)
- A **client** gets an **access token** from an **authorization server** (Entra ID) — e.g. **client credentials flow** for service-to-service, **auth code flow** for users.
- The token is a **short-lived, scoped JWT** sent as a **bearer** header; the API **validates** its signature/claims.
- This is how **Azure APIs** work (Entra token → bearer — Q291) and the basis of **managed identity** (Q305).

### 🔹 DevOps guidance
- Prefer **OAuth2/OIDC with short-lived tokens** (or **managed identity**) over static **API keys**.
- **mTLS** for high-security service-to-service.
- Keep keys/secrets in **Key Vault**, never in code (Q329).

> 💡 **API keys (static, weak), Basic (legacy), bearer/JWT tokens (modern common), OAuth2/OIDC (standard — short-lived scoped tokens from an IdP like Entra, the basis of managed identity), and mTLS (strongest, mutual certs). Prefer OAuth2/managed identity over static keys; keep secrets in Key Vault.**

### 🔹 One-line interview answer
> *"The options run from weak to strong. An API key is a static secret in a header — simple but weak, no scope or expiry. Basic auth is legacy and only acceptable over HTTPS. A bearer token, usually a JWT in the Authorization header, is the common modern approach — short-lived and signed. OAuth2 with OIDC is the standard for cloud: the client gets a short-lived, scoped access token from an identity provider like Entra ID — client-credentials flow for service-to-service, auth-code for users — and the API validates its signature and claims. That's exactly how Azure APIs and managed identity work. And mTLS, mutual TLS where both client and server present certificates, is the strongest for zero-trust service-to-service. I prefer OAuth2 or managed identity over static keys, and keep any keys or secrets in Key Vault, never in code."*

---

<a id="q316"></a>
## Q316. What is the difference between synchronous REST, webhooks, and async APIs?

### 🔹 Definition
Three interaction patterns by **who initiates and when the result arrives**:
- **Synchronous REST** — client **calls and waits** for the response in the same request (request → response).
- **Webhook** — the server **calls you back** at a URL you registered when an event happens (**reverse** direction — "don't call us, we'll call you").
- **Async API (polling / callback)** — a long operation returns **202 Accepted** + a way to **check status later** (poll an operation URL, or get a callback) rather than blocking.

### 🔹 How each works
| Pattern | Flow | Best for |
|---|---|---|
| **Sync REST** | Request → wait → response | Fast operations with an immediate result |
| **Webhook** | You register a URL → server POSTs you on an event | **Event notifications** (CI build done, payment received) — no polling |
| **Async (202 + poll)** | Request → 202 + status URL → poll until done | **Long-running** operations (provisioning, large jobs) |

### 🔹 Examples
- **Sync:** `GET /vms/123` — immediate.
- **Webhook:** GitHub POSTs your endpoint when a PR is opened; Event Grid delivers to a webhook (Q82).
- **Async:** Azure ARM create returns **202** + an `Azure-AsyncOperation` URL you poll (the SDK's **pollers** — Q282).

> 💡 **Sync REST: call and wait for the response. Webhook: you register a URL and the server calls you back on an event (reverse direction, no polling). Async API: a long operation returns 202 + a status URL you poll (or a callback). Sync for fast results, webhooks for event notifications, async for long-running work.**

### 🔹 One-line interview answer
> *"They differ by who initiates and when the result arrives. Synchronous REST is the normal request-response — the client calls and waits for the answer in the same request, good for fast operations. A webhook reverses the direction: I register a URL with the server, and it calls me back by POSTing to that URL when an event happens — 'don't call us, we'll call you' — which is how GitHub notifies me of a PR or Event Grid delivers events, avoiding polling. An async API handles long-running work: the call returns 202 Accepted plus a status URL, and I poll that until it's done rather than blocking — which is exactly what Azure ARM does for provisioning and what the SDK's pollers wrap. So sync for immediate results, webhooks for event notifications, async for long operations."*

---

<a id="q317"></a>
## Q317. What is OpenAPI/Swagger, and how is it used?

### 🔹 Definition
**OpenAPI** (formerly **Swagger**) is a **standard, language-agnostic specification** for describing a REST API — its **endpoints, methods, parameters, request/response schemas, and auth** — in a single **YAML/JSON** document. **Swagger** is the tooling ecosystem around it.

### 🔹 What it describes
- **Paths/operations** (`/vms` → GET/POST…), **parameters**, **request/response bodies** (schemas), **status codes**, **auth schemes**, **models**.

### 🔹 How it's used
| Use | How |
|---|---|
| **Documentation** | **Swagger UI** renders interactive, browsable docs from the spec |
| **Code generation** | **Generate client SDKs and server stubs** in many languages (swagger-codegen/openapi-generator) |
| **Contract-first design** | Design the spec first → agree the contract → implement both sides to it |
| **Validation/testing** | Validate requests/responses against the schema; mock servers |
| **API gateways** | **Import into APIM** (Azure API Management) to configure the API (Q130) |

### 🔹 Example (snippet)
```yaml
openapi: 3.0.0
paths:
  /vms/{id}:
    get:
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string }
      responses:
        '200':
          content:
            application/json:
              schema: { $ref: '#/components/schemas/VM' }
```

> 💡 **OpenAPI (ex-Swagger) is a standard YAML/JSON spec describing a REST API's endpoints, parameters, schemas, and auth — used for interactive docs (Swagger UI), client/server code generation, contract-first design, request/response validation, and importing into API gateways like Azure APIM.**

### 🔹 One-line interview answer
> *"OpenAPI, formerly called Swagger, is a standard, language-agnostic specification for describing a REST API in a single YAML or JSON document — its paths and methods, parameters, request and response schemas, status codes, and auth schemes. Swagger is the tooling around it. I use it several ways: Swagger UI renders interactive, browsable documentation straight from the spec; openapi-generator produces client SDKs and server stubs in many languages so teams don't hand-write them; it enables contract-first design where you agree the spec before implementing; it validates requests and responses against the schema and can spin up mock servers; and in Azure I import an OpenAPI spec into API Management to configure the gateway. So it's the single source of truth for an API's contract."*

---

<a id="q318"></a>
## Q318. How do you handle API versioning?

### 🔹 Definition
**API versioning** lets you evolve an API with **breaking changes** without breaking existing clients — by exposing **multiple versions** and letting clients choose. Several strategies:

### 🔹 Strategies
| Strategy | Example | Notes |
|---|---|---|
| **URI path** | `/api/v1/vms`, `/api/v2/vms` | Most common, explicit, easy to route/cache |
| **Query parameter** | `/api/vms?api-version=2024-01-01` | **Azure's approach** (date-based `api-version`) |
| **Header** | `Accept: application/vnd.myapi.v2+json` | Clean URLs, less visible/cacheable |
| **Content negotiation** | Media type versioning | Advanced |

### 🔹 Best practices
- **Version from day one** (even `v1`) — easier than retrofitting.
- **Semantic clarity** — bump the version only for **breaking** changes; add non-breaking fields without a new version.
- **Deprecation policy** — support old versions for a window, communicate sunset dates, use **deprecation headers**.
- **Azure** uses **date-based `api-version`** query params (Q291) — every ARM call specifies one.

> 💡 **Version to evolve without breaking clients: URI path (/v1/, most common), query param (Azure's date-based api-version), or header. Version from day one, bump only for breaking changes, and have a deprecation policy with a support window and sunset communication.**

### 🔹 One-line interview answer
> *"API versioning lets me make breaking changes without breaking existing clients, by exposing multiple versions they choose from. The common strategies are URI path versioning like slash v1 slash vms, which is explicit and easy to route and cache; a query parameter, which is Azure's approach with its date-based api-version that every ARM call specifies; or a header using content negotiation for cleaner URLs. Best practices are to version from day one even if it's just v1, bump the version only for breaking changes while adding non-breaking fields in place, and run a clear deprecation policy — support old versions for a defined window, send deprecation headers, and communicate sunset dates so clients can migrate."*

---

<a id="q319"></a>
## Q319. How do you handle rate limiting and pagination when consuming an API?

### 🔹 Definition
- **Rate limiting** — APIs cap requests per time window; exceeding it returns **429 Too Many Requests**. Handle by **backing off** and respecting **`Retry-After`**.
- **Pagination** — large result sets are split into **pages**; you fetch them iteratively via **page tokens / links / offsets**.

### 🔹 Handling rate limits
- **Respect `Retry-After`** on a 429 (wait the specified time).
- **Exponential backoff + jitter** (Q286); **cap concurrency** when fanning out.
- **Stay under the limit** proactively — client-side throttling, batching.
- Watch headers like `X-RateLimit-Remaining` / `X-RateLimit-Reset`.

### 🔹 Handling pagination
| Style | How to page |
|---|---|
| **Cursor / continuation token** | Response gives `nextToken`; pass it to the next call until none (Azure's style) |
| **`Link` header** (RFC 5988) | Follow `rel="next"` until absent (GitHub) |
| **Offset/limit** | `?offset=100&limit=50` — increment offset |
| **Page number** | `?page=2` |

```python
# Cursor-based loop
items, token = [], None
while True:
    resp = get("/items", params={"continuationToken": token})
    items += resp["items"]
    token = resp.get("nextToken")
    if not token:
        break
```

> 💡 **Rate limits: respect Retry-After on 429, use exponential backoff + jitter, cap concurrency, and stay under the limit proactively. Pagination: loop following the continuation token / Link rel=next / offset until there are no more pages. SDKs often handle both automatically (Q285/Q286).**

### 🔹 One-line interview answer
> *"For rate limiting, when I hit a 429 I respect the Retry-After header and wait the time it specifies, back off exponentially with jitter rather than hammering, and cap my concurrency when fanning out across many calls — and I watch rate-limit headers like X-RateLimit-Remaining to stay under the limit proactively. For pagination, I loop: most APIs give a continuation or next token in the response that I pass to the next call until there's none left, or they use a Link header with rel=next, or offset-and-limit, or page numbers. So I keep fetching pages until exhausted. Good SDKs, including the Azure SDK, handle both of these automatically — transparent pagers and built-in retry — so I only hand-roll it for raw REST calls."*

---

<a id="q320"></a>
## Q320. What is the difference between REST, GraphQL and gRPC?

### 🔹 Definition
Three API paradigms with different trade-offs:
| | **REST** | **GraphQL** | **gRPC** |
|---|---|---|---|
| Style | Resources + HTTP verbs | **Query language** — client asks for exactly the fields it wants | **RPC** — call remote methods |
| Transport/format | HTTP + **JSON** | HTTP + JSON (single endpoint) | **HTTP/2 + Protocol Buffers** (binary) |
| Data fetching | Fixed endpoints (may over/under-fetch) | **Client-specified** (no over/under-fetch) | Defined methods |
| Contract | OpenAPI (optional) | **Schema** (typed) | **`.proto`** (strongly typed) |
| Best for | Public/standard web APIs | Flexible client-driven data (mobile/frontend) | **High-performance internal microservices** |
| Streaming | Limited | Subscriptions | **First-class bidirectional streaming** |

### 🔹 The trade-offs
- **REST** — simple, universal, cacheable, huge ecosystem; but can **over-fetch** (too much data) or **under-fetch** (need many calls).
- **GraphQL** — client gets **exactly** what it asks for in **one request**; great for varied frontends; more complex caching/server logic.
- **gRPC** — **fast, compact (binary), strongly typed, streaming** over HTTP/2; ideal **service-to-service**; not browser-native (needs a proxy), less human-readable.

> 💡 **REST = resources + HTTP verbs + JSON, simple and universal but can over/under-fetch. GraphQL = a query language where the client requests exactly the fields it needs in one call, flexible for frontends. gRPC = binary RPC over HTTP/2 with Protobuf, fast and strongly typed, ideal for internal microservices and streaming.**

### 🔹 One-line interview answer
> *"REST is resources and HTTP verbs exchanging JSON — simple, universal, cacheable, with a huge ecosystem — but it can over-fetch, returning more than you need, or under-fetch, needing several calls. GraphQL is a query language with a typed schema where the client asks for exactly the fields it wants in a single request against one endpoint, which is great for varied frontends and mobile, at the cost of more complex server logic and caching. gRPC is remote procedure calls over HTTP/2 using Protocol Buffers — a compact binary format — so it's fast, strongly typed via proto files, and supports bidirectional streaming, making it ideal for high-performance internal microservice-to-microservice communication, though it's not browser-native. So I'd pick REST for public web APIs, GraphQL for flexible client-driven data, and gRPC for internal low-latency service communication."*

---

<a id="q321"></a>
## Q321. What is YAML, and what are its key syntax rules?

### 🔹 Definition
**YAML** ("YAML Ain't Markup Language") is a **human-readable data-serialization format** — a superset of JSON — used widely for **configuration** (Kubernetes, Azure DevOps/GitHub pipelines, Ansible, Docker Compose). It represents the same data structures as JSON (maps, lists, scalars) but with **indentation-based, less noisy** syntax.

### 🔹 Key syntax rules
| Rule | Detail |
|---|---|
| **Indentation = structure** | **Spaces only, never tabs**; consistent indent defines nesting |
| **Key-value (maps)** | `key: value` |
| **Lists** | `- item` (dash + space) |
| **Nesting** | Indent children under the parent |
| **Scalars** | strings, numbers, booleans, null (`~`/`null`) |
| **Strings** | Usually unquoted; quote to force string or when special chars (`:`/`#`) |
| **Comments** | `# comment` |
| **Multi-line strings** | `|` (literal, keeps newlines), `>` (folded, joins lines) |
| **Documents** | `---` separates multiple docs in one file (Q328) |

### 🔹 Example
```yaml
name: my-app
replicas: 3
enabled: true
ports:
  - 80
  - 443
config:
  env: prod
  description: |
    multi-line
    literal block
```

> 💡 **YAML is a human-readable data-serialization format (superset of JSON) for config — Kubernetes, pipelines, Ansible. Rules: indentation (spaces only, no tabs) defines structure, key: value for maps, - item for lists, # for comments, | and > for multi-line strings, --- to separate documents.**

### 🔹 One-line interview answer
> *"YAML is a human-readable data-serialization format, actually a superset of JSON, used everywhere for configuration — Kubernetes manifests, Azure DevOps and GitHub pipelines, Ansible, Docker Compose. It represents the same structures as JSON — maps, lists, scalars — but with cleaner indentation-based syntax. The key rules: indentation defines the structure and must be spaces, never tabs; maps are key colon value; lists are dash-space item; nesting is by indenting children under the parent; comments start with hash; multi-line strings use pipe for literal keeping newlines or greater-than for folded; and three dashes separate multiple documents in one file. Its readability is why it won for config, but that indentation sensitivity is also its main source of bugs."*

---

<a id="q322"></a>
## Q322. What are common YAML pitfalls (indentation, types, the Norway problem)?

### 🔹 Definition
YAML's flexibility creates **subtle bugs** — mostly around **indentation**, **implicit type coercion**, and **ambiguous unquoted values**.

### 🔹 The common pitfalls
| Pitfall | Problem | Fix |
|---|---|---|
| **Tabs vs spaces** | Tabs are **invalid** → parse error | **Spaces only**; configure editor |
| **Inconsistent indentation** | Wrong nesting / silent misparse | Consistent indent (2 spaces) |
| **The "Norway problem"** | `NO`, `no`, `yes`, `on`, `off` parse as **booleans** → country code `NO` becomes `false` | **Quote** them: `"NO"` |
| **Numbers as strings / octal** | `version: 1.10` → float `1.1`; `08` invalid octal; leading-zero/phone numbers mangled | **Quote** to keep as string: `"1.10"` |
| **`null` surprises** | empty value, `~`, `null`, `Null` all = null | Be explicit |
| **Unquoted special chars** | `:`, `#`, `@`, leading `-` break parsing | Quote the value |
| **Duplicate keys** | Last one silently wins | Lint/validate |
| **Floating-point / large ints** | Precision loss | Quote |

### 🔹 The Norway problem (classic example)
```yaml
countries:
  - NO    # ⚠️ parses as boolean false, not "Norway"!
  - SE
# Fix:
  - "NO"  # quoted → string
```

> 💡 **YAML pitfalls: tabs (invalid — spaces only), inconsistent indentation (silent misparse), the Norway problem (NO/yes/on/off coerced to booleans — quote them), numbers mangled (1.10→1.1, leading zeros — quote to keep as string), null surprises, and unquoted special chars. The fix is usually: quote ambiguous values and lint.**

### 🔹 One-line interview answer
> *"YAML's flexibility creates subtle bugs. First, tabs are invalid — it must be spaces — and inconsistent indentation silently misparses the structure. The famous one is the Norway problem: unquoted NO, yes, on, off get coerced to booleans, so a country code NO becomes false — the fix is to quote them. Numbers get mangled too: 1.10 becomes the float 1.1, leading zeros like 08 break as invalid octal, and phone numbers lose precision, so I quote anything that must stay a string. There are also null surprises where empty, tilde, and null all mean null, unquoted special characters like colons and hashes breaking parsing, and duplicate keys where the last silently wins. The general defense is: quote ambiguous values, be consistent with two-space indentation, and lint or schema-validate the file."*

---

<a id="q323"></a>
## Q323. What are YAML anchors, aliases and merge keys?

### 🔹 Definition
YAML's **DRY features** for reusing content within a document:
- **Anchor (`&name`)** — **marks** a node to be reused.
- **Alias (`*name`)** — **references** (reuses) an anchored node.
- **Merge key (`<<`)** — **merges** an anchored map into another (inheritance/override).

### 🔹 Example
```yaml
# Anchor a reusable block
defaults: &defaults
  region: eastus
  retries: 3
  timeout: 30

prod:
  <<: *defaults        # merge in defaults
  region: westeurope   # override one value
  # → region: westeurope, retries: 3, timeout: 30

dev:
  <<: *defaults        # reuse defaults as-is
  retries: 1
```

### 🔹 Use & caveats
- **Use:** reduce duplication of common config blocks (env defaults, shared settings).
- **Merge key `<<`** overlays the anchor's map; **explicit keys override** merged ones.
- **Caveats:** only **within the same document**; **not all parsers support merge keys** (e.g. some Kubernetes/strict parsers ignore or reject `<<`) — so don't rely on them where the consumer doesn't support them. For pipelines, prefer **templates** (Q327) over anchors for reuse across files.

> 💡 **Anchor (&name) marks a reusable node, alias (*name) references it, and the merge key (<<) merges an anchored map in with explicit keys overriding — YAML's DRY features for reusing config blocks. Caveats: same-document only, and not all parsers (some K8s/strict ones) support merge keys.**

### 🔹 One-line interview answer
> *"They're YAML's DRY features for reusing content within a document. An anchor, ampersand-name, marks a node for reuse; an alias, asterisk-name, references that anchored node elsewhere; and the merge key, double-less-than, merges an anchored map into another so you get inheritance with explicit keys overriding the merged ones. So I can define a defaults block once with an anchor and merge it into prod and dev, overriding just the values that differ. The caveats are that anchors and aliases only work within the same document, and crucially not all parsers support the merge key — some strict or Kubernetes parsers ignore or reject it — so I don't rely on it where the consumer doesn't support it, and for reuse across pipeline files I use templates instead."*

---

<a id="q324"></a>
## Q324. What is JSON, and how does it differ from YAML?

### 🔹 Definition
**JSON** (JavaScript Object Notation) is a **lightweight, text-based data-interchange format** using **objects `{}`, arrays `[]`, and scalars** — the dominant format for **APIs and data exchange**. YAML is a **superset of JSON** aimed at **human-readable config**.

### 🔹 JSON vs YAML
| | **JSON** | **YAML** |
|---|---|---|
| Syntax | Braces/brackets, quotes, commas | Indentation, minimal punctuation |
| Readability | Less (verbose, punctuation) | **More** (clean) |
| Comments | **No** (not supported) | **Yes** (`#`) |
| Use | **APIs, data interchange**, machine-to-machine | **Config** (K8s, pipelines), human-edited |
| Data types | strings, numbers, bool, null, obj, array | Same + more (dates, multi-line, anchors) |
| Strictness | Strict (easy to parse, fewer surprises) | Flexible (but pitfalls — Q322) |
| Relationship | — | **Superset of JSON** (valid JSON is valid YAML) |

### 🔹 When to use which
- **JSON** — **API payloads, config consumed by machines**, where strictness + ubiquity matter (every language parses it). No comments.
- **YAML** — **human-authored config** (readable, commentable) — K8s, CI/CD, Ansible.

> 💡 **JSON is a strict, lightweight data-interchange format (objects/arrays/scalars, no comments) dominant for APIs; YAML is a human-readable superset of JSON for config, with comments and cleaner syntax but parsing pitfalls. JSON for machine interchange, YAML for human-edited config. Valid JSON is valid YAML.**

### 🔹 One-line interview answer
> *"JSON — JavaScript Object Notation — is a lightweight, strict, text-based format using objects in braces, arrays in brackets, and scalars, and it's the dominant format for API payloads and machine-to-machine data interchange because every language parses it and there are few surprises. YAML is a superset of JSON aimed at humans: it uses indentation and minimal punctuation, so it's more readable, and crucially it supports comments, which JSON doesn't. The trade-off is YAML's flexibility brings pitfalls like the Norway problem and type coercion, while JSON's strictness makes it predictable. So I use JSON for API bodies and machine-consumed config, and YAML for human-authored config like Kubernetes manifests and pipeline definitions. And since YAML is a superset, any valid JSON is also valid YAML."*

---

<a id="q325"></a>
## Q325. How do you validate YAML and JSON against a schema?

### 🔹 Definition
Validate structure/types/required fields against a **schema** so malformed config is caught **early** (before deploy), rather than failing at runtime. **JSON Schema** is the standard — and because YAML maps to the same data model, it validates YAML too.

### 🔹 How
| Tool | Validates |
|---|---|
| **JSON Schema** (+ validators like `ajv`, Python `jsonschema`) | JSON (and YAML parsed to data) against a declared schema |
| **`yamllint`** | YAML **style/syntax** (indentation, duplicates, line length) — not semantics |
| **`kubeval` / `kubeconform`** | K8s manifests against the **Kubernetes schema** |
| **`check-jsonschema`** (pre-commit) | YAML/JSON (GitHub Actions, Azure Pipelines) against known schemas |
| **IDE schema** (VS Code + `yaml-language-server`) | Live validation + autocomplete from a schema |
| **OpenAPI** | Validate API request/response bodies against the spec (Q317) |

```python
import json, yaml, jsonschema
schema = json.load(open("schema.json"))
data = yaml.safe_load(open("config.yaml"))
jsonschema.validate(data, schema)     # raises on invalid
```

### 🔹 Best practice
- **Validate in CI / pre-commit** — catch bad config before merge/deploy.
- **IDE schemas** give live feedback (e.g. `# yaml-language-server: $schema=...`).
- For K8s, **kubeconform** in the pipeline; for pipelines, the editor's built-in schema.

> 💡 **Use JSON Schema with a validator (jsonschema/ajv) — it validates both JSON and YAML (same data model) against declared structure/types/required fields; yamllint for YAML style, kubeconform for K8s manifests. Run it in CI/pre-commit and wire schemas into the IDE to catch malformed config before deploy.**

### 🔹 One-line interview answer
> *"The standard is JSON Schema, and because YAML parses to the same data model, a JSON Schema validates YAML too. I declare the expected structure, types, and required fields in a schema, then validate with a library like Python's jsonschema or ajv — in Python I just safe_load the YAML and call jsonschema.validate, which raises on anything invalid. For YAML style specifically — indentation, duplicate keys, line length — I use yamllint, and for Kubernetes manifests I use kubeconform or kubeval against the K8s schema. I run all of this in CI or pre-commit so malformed config is caught before merge, and I wire schemas into VS Code with the YAML language server so I get live validation and autocomplete while editing. The goal is to fail at edit or build time, not at deploy time."*

---

<a id="q326"></a>
## Q326. How do you query and transform JSON (jq, JMESPath)?

### 🔹 Definition
- **`jq`** — a powerful **command-line JSON processor** — filter, map, transform, and reshape JSON with its own expression language. Ubiquitous in shell/CI.
- **JMESPath** — a **JSON query language** built into the **Azure CLI** (`--query`) and AWS CLI — select/filter/project fields.

### 🔹 jq (shell)
```bash
# extract a field
echo '{"name":"vm1","size":"large"}' | jq '.name'           # "vm1"
# filter an array + project
cat vms.json | jq '.[] | select(.powerState=="running") | .name'
# transform into a new shape
jq '{id: .id, env: .tags.environment}' vm.json
```

### 🔹 JMESPath (Azure CLI `--query`)
```bash
# list running VM names
az vm list --query "[?powerState=='VM running'].name" -o tsv
# project fields into objects
az vm list --query "[].{Name:name, RG:resourceGroup}" -o table
```

### 🔹 When to use which
| | **jq** | **JMESPath** |
|---|---|---|
| Where | Any shell/pipeline (processes any JSON) | Built into **Azure/AWS CLI `--query`** |
| Power | Very powerful (full transform language) | Good for select/filter/project |
| Use | Reshape JSON from any source in CI | Filter CLI output **without** piping to jq |

> 💡 **jq is a powerful CLI JSON processor for filtering, projecting, and reshaping any JSON in shell/CI; JMESPath is the query language built into the Azure CLI's --query (and AWS CLI) to filter and project command output directly. Use --query for CLI output, jq for arbitrary JSON transformation.**

### 🔹 One-line interview answer
> *"Two main tools. jq is a powerful command-line JSON processor — I pipe any JSON into it to extract fields, filter arrays with select, and reshape data into new structures, which is everywhere in shell scripts and CI. JMESPath is the query language built right into the Azure CLI's --query flag, and the AWS CLI's, so I can filter and project command output without piping to jq — for example az vm list --query to get just the names of running VMs, or project name and resource group into a table. So my rule of thumb is: use --query with JMESPath to slice CLI output directly, and reach for jq when I'm transforming arbitrary JSON from any source or need its fuller transformation power."*

---

<a id="q327"></a>
## Q327. How is YAML used in Azure DevOps pipelines and Kubernetes manifests?

### 🔹 Definition
YAML is the **declarative definition language** for both:
- **Azure DevOps / GitHub pipelines** — a YAML file (`azure-pipelines.yml`) defines **stages, jobs, steps, triggers, variables** — pipeline-as-code in the repo.
- **Kubernetes manifests** — YAML files define **resources** (Deployment, Service, ConfigMap…) declaratively; `kubectl apply` reconciles them.

### 🔹 Azure DevOps pipeline (structure)
```yaml
trigger: [main]
variables:
  image: myapp
stages:
  - stage: Build
    jobs:
      - job: build
        steps:
          - task: Docker@2
            inputs: { command: build, repository: $(image) }
  - stage: Deploy
    jobs:
      - deployment: deploy
        environment: prod          # approval gate attaches here
        strategy: { runOnce: { deploy: { steps: [ ... ] } } }
```
- **Reuse:** **templates** (`template: build.yml`) + parameters (not anchors — Q323); **variable groups** (Key Vault-backed).

### 🔹 Kubernetes manifest (structure)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: myapp }
spec:
  replicas: 3
  selector: { matchLabels: { app: myapp } }
  template:
    metadata: { labels: { app: myapp } }
    spec:
      containers:
        - name: myapp
          image: myacr.azurecr.io/myapp:v1
          ports: [ { containerPort: 8080 } ]
```
- **Every K8s object**: `apiVersion`, `kind`, `metadata`, `spec`. Managed with **kubectl/Helm/Kustomize/Argo CD** (your GitOps stack).

### 🔹 Key points
- **Declarative** — describe desired state, the system reconciles.
- **Reuse:** pipeline **templates**; K8s **Helm/Kustomize** for env overrides (Q328).
- **Validate** (yamllint/kubeconform) and keep **secrets out** (Key Vault / sealed secrets — Q329).

> 💡 **YAML defines Azure DevOps pipelines (stages/jobs/steps/triggers, reused via templates + variable groups) and Kubernetes manifests (apiVersion/kind/metadata/spec, applied with kubectl/Helm/Argo CD) — both declarative pipeline-/config-as-code. Reuse via templates and Helm/Kustomize; validate and keep secrets external.**

### 🔹 One-line interview answer
> *"In Azure DevOps, YAML is pipeline-as-code — an azure-pipelines.yml defines triggers, stages, jobs, steps, and variables, with deployment jobs targeting environments where approval gates attach, and I reuse logic with templates and parameters rather than YAML anchors, pulling secrets from Key Vault-backed variable groups. In Kubernetes, YAML manifests declare resources — every object has apiVersion, kind, metadata, and spec — like a Deployment with replicas and a container image, applied declaratively with kubectl, Helm, or Argo CD in a GitOps flow, which is my stack. Both are declarative: I describe the desired state and the system reconciles to it. I handle environment differences with pipeline templates and Helm or Kustomize overlays, validate with yamllint and kubeconform, and keep secrets out of the YAML entirely."*

---

<a id="q328"></a>
## Q328. How do you handle multi-document YAML and environment-specific overrides?

### 🔹 Definition
- **Multi-document YAML** — multiple YAML documents in **one file**, separated by **`---`** (common for bundling several K8s resources).
- **Environment-specific overrides** — keep a **common base** and layer **per-environment differences** (dev/qa/prod) using **Kustomize, Helm values, or templating** — not copy-pasted files.

### 🔹 Multi-document YAML
```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: cfg }
---                              # document separator
apiVersion: apps/v1
kind: Deployment
metadata: { name: myapp }
```
- `kubectl apply -f file.yaml` applies **all** documents; in Python, **`yaml.safe_load_all`** iterates them.

### 🔹 Environment overrides (tools)
| Tool | How |
|---|---|
| **Kustomize** | A **base** + per-env **overlays** that patch it (`kustomize build overlays/prod`) — no templating |
| **Helm** | A chart + **`values-{env}.yaml`** → `helm install -f values-prod.yaml` |
| **Pipeline templates + params** | Azure DevOps templates with per-env parameters/variable groups |
| **Terraform tfvars** | Per-env `.tfvars` (Q220) for IaC |

### 🔹 Best practice
- **DRY base + thin overrides** — define common config once; each env overlays only its **differences** (replicas, SKU, endpoints). Avoids drift between near-duplicate files.

> 💡 **Multi-document YAML: separate documents with --- in one file (kubectl applies all; yaml.safe_load_all in Python). Environment overrides: keep a common base and layer per-env differences with Kustomize overlays, Helm values-{env} files, or pipeline templates — DRY base + thin overrides, not copy-pasted files.**

### 🔹 One-line interview answer
> *"Multi-document YAML is several documents in one file separated by three dashes — common for bundling related Kubernetes resources — and kubectl apply applies all of them, while in Python yaml.safe_load_all iterates them. For environment-specific overrides, the principle is a DRY common base plus thin per-environment layers, never copy-pasted near-duplicate files. In Kubernetes I use Kustomize with a base and per-env overlays that patch just the differences, or Helm with a values-prod and values-dev file. In pipelines I use templates with per-environment parameters and variable groups, and in Terraform per-environment tfvars. Each environment overlays only what differs — replicas, SKU, endpoints — which avoids the drift you get from maintaining parallel full copies."*

---

<a id="q329"></a>
## Q329. How do you manage secrets in YAML/JSON configuration safely?

### 🔹 Definition
**Never store plaintext secrets in YAML/JSON config in Git.** Keep secrets in a **secret manager** (Key Vault) and **inject them at deploy/runtime**, or encrypt them if they must live in the repo.

### 🔹 The approaches
| Approach | How |
|---|---|
| **External secret store** (best) | Secrets in **Key Vault**; config holds only a **reference**; injected at runtime (app/managed identity — Q284/Q305) |
| **CI/CD secret store** | **Variable groups / pipeline secrets / GitHub Secrets** injected at deploy; config has placeholders |
| **K8s: external secrets** | **Secrets Store CSI driver** / **External Secrets Operator** mounts Key Vault secrets as K8s secrets/volumes |
| **Encrypted-in-repo** | **SOPS** / **Sealed Secrets** — encrypt the secret so the file is safe in Git, decrypt at deploy |
| **Placeholder substitution** | Config has `${DB_PASSWORD}`; the pipeline substitutes from the secret store |

### 🔹 What NOT to do
- ❌ Plaintext secrets in `values.yaml`, `appsettings.json`, a committed `.env`, or a K8s `Secret` manifest (base64 is **not** encryption).
- ❌ Secrets in pipeline YAML in clear.

### 🔹 Best practice
- **Key Vault + managed identity** so the app/pipeline **pulls secrets at runtime** — nothing sensitive in Git or config. For GitOps where the manifest must be in Git, use **Sealed Secrets/SOPS** (encrypted) or the **External Secrets Operator** (reference only).

> 💡 **Never put plaintext secrets in YAML/JSON in Git. Keep them in Key Vault and inject at runtime via managed identity (or CI variable groups/GitHub Secrets); in K8s use the Secrets Store CSI driver / External Secrets Operator; and if a secret must live in the repo (GitOps), encrypt it with SOPS or Sealed Secrets. base64 in a K8s Secret is not encryption.**

### 🔹 One-line interview answer
> *"The rule is never plaintext secrets in YAML or JSON in Git. The best approach is an external secret store — secrets live in Key Vault, the config holds only a reference, and the app pulls them at runtime via managed identity, so nothing sensitive is ever in the repo. For pipelines I inject from variable groups or GitHub Secrets into placeholders at deploy time. In Kubernetes I use the Secrets Store CSI driver or the External Secrets Operator to mount Key Vault secrets rather than committing a Secret manifest — and I stress that base64 in a K8s Secret is encoding, not encryption. For GitOps where a manifest genuinely must be in Git, I encrypt the secret with SOPS or Sealed Secrets so the committed file is safe and it's decrypted at deploy. So: externalize by default, encrypt if it must be in Git, never plaintext."*

---

<a id="q330"></a>
## Q330. How do you debug a malformed YAML or JSON file?

### 🔹 Definition
Find and fix **syntax/structure errors** using **linters, validators, parsers, and formatters** — rather than eyeballing — then confirm it parses and matches its schema.

### 🔹 The debugging steps
```
1. Read the parser error — it gives a LINE/COLUMN and reason
2. Lint/validate the syntax (yamllint / jq / a JSON parser)
3. Check the usual culprits (indentation, quoting, brackets)
4. Format/pretty-print to reveal structure
5. Validate against the schema (Q325) for semantic errors
```

### 🔹 Tools & checks
| Tool | Use |
|---|---|
| **`yamllint file.yaml`** | YAML syntax + style (indentation, duplicates, tabs) |
| **`jq . file.json`** | Parse + pretty-print JSON (errors on invalid, shows where) |
| **`python -c "import yaml,sys;yaml.safe_load(open('f.yaml'))"`** | Confirm it parses; prints the error+location |
| **`python -m json.tool file.json`** | Validate + pretty-print JSON |
| **IDE / yaml-language-server** | Inline errors + schema validation live |
| **`kubeconform`/schema validate** | Semantic validity (Q325) |

### 🔹 Common culprits (from Q322)
- **YAML:** tabs, inconsistent indentation, unquoted special chars (`:`/`#`), the Norway/type-coercion issues, duplicate keys, bad multi-line blocks.
- **JSON:** trailing commas, missing/extra brackets/braces, unquoted keys, single quotes (JSON needs double), comments (JSON has none).

> 💡 **Start with the parser's line/column error, then lint/validate (yamllint, jq ., python json.tool), check the usual culprits — YAML: tabs/indentation/quoting; JSON: trailing commas, brackets, double-quotes — pretty-print to see structure, and schema-validate for semantic errors. Use the IDE's live validation to catch it while editing.**

### 🔹 One-line interview answer
> *"I don't eyeball it — I use tooling. First I read the parser's error, which gives a line and column and a reason. Then I lint and validate: yamllint for YAML syntax and style like indentation, tabs, and duplicate keys, and jq dot or python -m json.tool for JSON, which both parse, pretty-print, and point at where it breaks. Then I check the usual culprits — for YAML, tabs versus spaces, inconsistent indentation, unquoted special characters, and type-coercion like the Norway problem; for JSON, trailing commas, mismatched brackets, single instead of double quotes, and stray comments which JSON doesn't allow. Pretty-printing reveals the real structure, and finally I schema-validate for semantic errors beyond syntax. Best of all, I wire the schema into VS Code with the YAML language server so I catch these live while editing rather than at deploy time."*

---
