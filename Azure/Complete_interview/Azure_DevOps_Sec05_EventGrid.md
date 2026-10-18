# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 5: Azure Event Grid and Event Subscriptions

> **⭐ Deep-prep section (explicitly JD-named).** Note: "Event Subscription" can mean an **Event Grid event subscription** OR a **Service Bus topic subscription** — prepare both (Service Bus subscriptions are in Section 6 / Q114).
> **Format per question:** Definition → Explanation → Production example → Flowchart (where useful) → One-line interview answer.
> 💡 **AWS→Azure bridge:** Event Grid ≈ **Amazon EventBridge** (event routing, filtering, push to handlers).

---

## 📑 Table of Contents — Section 5

- [Q76. What is Azure Event Grid, and how does it work?](#q76)
- [Q77. What is an Event Grid topic?](#q77)
- [Q78. Difference between system topics, custom topics and Event Grid domains?](#q78)
- [Q79. What is an Event Grid event subscription?](#q79)
- [Q80. How do you create an event subscription for Blob Storage creation events?](#q80)
- [Q81. How do you configure Event Grid event-type, subject and advanced filters?](#q81)
- [Q82. What are the supported Event Grid event handlers?](#q82)
- [Q83. How would you trigger an Azure Function when a new file is uploaded to Blob Storage?](#q83)
- [Q84. Difference between Event Grid push delivery and Event Hubs pull-based consumption?](#q84)
- [Q85. How does Event Grid webhook endpoint validation work?](#q85)
- [Q86. How do Event Grid retries and retry policies work?](#q86)
- [Q87. What happens when an Event Grid subscriber is unavailable?](#q87)
- [Q88. How do you configure dead-lettering for undelivered Event Grid events?](#q88)
- [Q89. What delivery guarantees does Event Grid provide, and is event ordering guaranteed?](#q89)
- [Q90. How do you securely deliver Event Grid events using managed identity?](#q90)
- [Q91. How do you troubleshoot Event Grid events that are published but never reach the subscriber?](#q91)
- [Q92. How do you monitor delivery failures and dead-lettered events?](#q92)
- [Q93. How would you avoid processing the same event multiple times?](#q93)
- [Q94. How do you provision Event Grid topics and event subscriptions using Terraform?](#q94)
- [Q95. Design a workflow: Blob uploads trigger event subscriptions, queues and Python processing services.](#q95)

---

<a id="q76"></a>
## Q76. What is Azure Event Grid, and how does it work?

### 🔹 Definition
**Azure Event Grid** is a **fully managed event-routing (pub/sub) service** — it takes **discrete "something happened" events** from sources (Azure services or your apps), **filters** them, and **pushes** them to **subscribers (handlers)** in near-real-time. It's for **reactive, event-driven** architectures.

### 🔹 How it works
1. An **event source** emits an event (e.g. "blob created", "resource deleted", a custom app event).
2. The event goes to an **Event Grid topic** (system/custom/domain — Q78).
3. **Event subscriptions** on that topic **filter** which events they want and define a **handler** (Q79/Q82).
4. Event Grid **pushes** matching events to each subscriber, with **retries + dead-lettering** on failure (Q86/Q88).

### 🔹 Key characteristics
- **Push-based** — Event Grid pushes to handlers (you don't poll); near-real-time.
- **Reactive events**, not a data stream — small notifications ("X happened"), high scale, low latency.
- **Massive fan-out** — one event → many subscribers.
- **Serverless & pay-per-event**.

> 💡 **Event Grid = managed pub/sub event routing: sources emit events → topics → filtered event subscriptions → pushed to handlers, with retries and dead-lettering.** It's reactive eventing (not streaming like Event Hubs, not a queue). Azure's **EventBridge**.

### 🔹 Production example
A document platform: a **blob-created** event (file uploaded) is routed by Event Grid to an **event subscription** that triggers an **Azure Function** to process the file — no polling, near-instant. Another subscription on the same event notifies an audit Logic App. One event, fanned out, pushed reactively.

### 🔹 One-line interview answer
> *"Event Grid is Azure's managed event-routing pub/sub service. A source emits a discrete 'something happened' event — like a blob being created — it goes to a topic, event subscriptions filter which events they want and define a handler, and Event Grid pushes matching events to those handlers in near-real-time, with built-in retries and dead-lettering. It's push-based and reactive, for high-scale, low-latency event notifications with fan-out to many subscribers — not a data stream like Event Hubs or a queue. It's essentially Azure's EventBridge."*

---

<a id="q77"></a>
## Q77. What is an Event Grid topic?

### 🔹 Definition
An **Event Grid topic** is the **endpoint events are sent to** — the "channel" that receives events from a source and to which **event subscriptions** attach to receive filtered copies. It's the routing hub between publishers and subscribers.

### 🔹 How it fits
```
Event source → [ Topic ] → Event Subscription(s) → Handler(s)
```
- Publishers **send** events to a topic.
- **Subscribers** create **event subscriptions** on the topic to receive (filtered) events.
- One topic can have **many subscriptions** (fan-out).

There are **three kinds** of topic (Q78): **system topics** (built-in from Azure services), **custom topics** (your own app events), and **domains** (many topics managed together at scale).

> 💡 **A topic is the endpoint events are published to and that subscriptions attach to** — the pub/sub channel in the middle. System, custom, or domain depending on the source and scale.

### 🔹 Production example
A **custom topic** `order-events` receives events your app publishes ("OrderPlaced", "OrderShipped"); multiple **event subscriptions** on it route "OrderPlaced" to a fulfillment Function and "OrderShipped" to a notification service. A **system topic** on a storage account receives its blob events automatically (Q78/Q80).

### 🔹 One-line interview answer
> *"An Event Grid topic is the endpoint events are published to and that event subscriptions attach to — the pub/sub channel between publishers and subscribers. A source sends events to the topic, and one or more event subscriptions on it receive filtered copies and route them to handlers, so a single topic can fan out to many subscribers. There are three kinds: system topics for built-in Azure-service events, custom topics for my own application events, and domains for managing many topics at scale."*

---

<a id="q78"></a>
## Q78. What is the difference between system topics, custom topics and Event Grid domains?

### 🔹 Definition
Three topic types for different sources/scales:
| Type | Source of events | Use for |
|---|---|---|
| **System topic** | **Built-in Azure services** (Storage, Resource Groups, Key Vault, etc.) emit events automatically | Reacting to Azure platform events (e.g. blob created, resource deleted) |
| **Custom topic** | **Your own application** publishes events to it | App-generated business events |
| **Domain** | A **management container for many topics** (thousands) with a shared endpoint + per-topic authorization | Multi-tenant / large-scale eventing (e.g. one topic per customer) |

### 🔹 The distinctions
- **System topic** — you don't create the event schema; Azure services publish their native events (e.g. `Microsoft.Storage.BlobCreated`). You just subscribe.
- **Custom topic** — you **create** the topic and **publish your own events** to its endpoint (your app is the source).
- **Domain** — groups **many custom topics** behind **one endpoint** with **per-topic access control and subscriptions** — for scale (publishing to thousands of topics, e.g. per-tenant) without managing each separately.

> 💡 **System topic = Azure-service events (you subscribe). Custom topic = your app's events (you publish). Domain = a scalable container for thousands of topics with per-topic auth** (multi-tenant).

### 🔹 Production example
- **System topic** on a storage account → react to `BlobCreated` (Q80).
- **Custom topic** `payments` → the payment app publishes `PaymentProcessed` events for other services.
- **Domain** `tenant-events` → one topic per client tenant, each with its own subscriptions and access control, all behind one domain endpoint — scales to thousands of tenants.

### 🔹 One-line interview answer
> *"A system topic carries events that Azure services emit automatically, like a storage account's blob-created event — I just subscribe to them. A custom topic is one I create and my own application publishes events to, for business events. A domain is a management container for many topics, up to thousands, behind one endpoint with per-topic authorization and subscriptions — it's for multi-tenant or large-scale eventing, like one topic per customer, without managing each topic individually. So: Azure-service events, my app's events, and a scalable multi-topic container."*

---

<a id="q79"></a>
## Q79. What is an Event Grid event subscription?

### 🔹 Definition
An **event subscription** defines **which events** from a topic you want (via **filters**) and **where to deliver them** (the **handler/endpoint**), plus delivery settings (retry, dead-letter, auth). It's the **routing rule** connecting a topic to a handler.

### 🔹 What it configures
| Part | What it sets |
|---|---|
| **Source topic** | Which topic's events it listens to |
| **Filters** | Event type, subject prefix/suffix, advanced (property) filters (Q81) |
| **Endpoint / handler** | Where to push matching events (Function, Webhook, Service Bus, Storage Queue, Event Hubs…) (Q82) |
| **Retry policy** | Max attempts, TTL (Q86) |
| **Dead-letter** | Where undelivered events go (Q88) |
| **Delivery auth** | Managed identity delivery (Q90) |

### 🔹 Key points
- A topic can have **many subscriptions**, each with its own filters and handler → **fan-out + selective routing**.
- Only events **matching the filter** are delivered to that subscription.

> 💡 **An event subscription = a routing rule on a topic: filter (which events) + handler (where to send) + delivery settings (retry, dead-letter, auth).** Many subscriptions per topic give filtered fan-out.

### 🔹 Production example
On a storage **system topic**, one event subscription filters **`BlobCreated` with subject prefix `/documents/`** and delivers to a **Function**; another filters `BlobDeleted` and delivers to an audit **Service Bus queue**. Each is an independent routing rule with its own retry and dead-letter config.

### 🔹 One-line interview answer
> *"An event subscription is the routing rule that connects a topic to a handler. It defines which events I want through filters — event type, subject prefix or suffix, and advanced property filters — where to deliver them, like a Function, webhook, Service Bus, or Storage Queue, and the delivery settings: retry policy, dead-lettering, and managed-identity auth. A topic can have many subscriptions, each with its own filter and handler, which gives selective fan-out — only events matching a subscription's filter are pushed to its handler."*

---

<a id="q80"></a>
## Q80. How do you create an event subscription for Blob Storage creation events?

### 🔹 Definition
Subscribe to the storage account's **system topic** for **`Microsoft.Storage.BlobCreated`** events, filter to the blobs you care about, and route them to a handler (Function/Queue/etc.).

### 🔹 How (steps)
1. **Enable the system topic** for the storage account (Event Grid auto-creates one for storage events, or you create it).
2. **Create an event subscription** on it with:
   - **Event type filter:** `Microsoft.Storage.BlobCreated` (and/or `BlobDeleted`).
   - **Subject filter:** e.g. subject **begins with** `/blobServices/default/containers/documents/` to scope to one container, **ends with** `.pdf` to scope by extension (Q81).
   - **Endpoint:** the handler (Function, Storage Queue, Service Bus, Webhook).
   - Retry + dead-letter config.

```bash
az eventgrid event-subscription create \
  --name blob-to-func \
  --source-resource-id "/subscriptions/.../storageAccounts/acct" \
  --endpoint-type azurefunction \
  --endpoint "/subscriptions/.../functions/ProcessBlob" \
  --included-event-types Microsoft.Storage.BlobCreated \
  --subject-begins-with "/blobServices/default/containers/documents/" \
  --subject-ends-with ".pdf"
```

> 💡 **Storage account → system topic → event subscription filtering `BlobCreated` by subject (container/extension) → handler.** Use **event-type + subject filters** so you only get the blobs you want.

> 💡 **AWS→Azure bridge:** This is the equivalent of an **S3 event notification → Lambda/SQS** (`s3:ObjectCreated:*`), routed through Event Grid.

### 🔹 Production example
A document pipeline subscribes to **`BlobCreated`** on the uploads storage account, subject **begins with `/.../containers/incoming/`** and **ends with `.pdf`**, delivering to a **Storage Queue** that a Python worker drains (Q95) — so only PDF uploads to the `incoming` container trigger processing.

### 🔹 One-line interview answer
> *"I use the storage account's Event Grid system topic and create an event subscription filtering for the Microsoft.Storage.BlobCreated event type, scoped with a subject filter — begins-with for a specific container like /containers/documents/ and ends-with for an extension like .pdf — and point it at a handler such as a Function or a Storage Queue, with retry and dead-letter settings. That way only the blobs I care about trigger processing. It's the Azure equivalent of an S3 ObjectCreated notification to Lambda or SQS."*

---

<a id="q81"></a>
## Q81. How do you configure Event Grid event-type, subject and advanced filters?

### 🔹 Definition
Event Grid lets a subscription receive **only matching events** via three filter mechanisms — so you don't push every event to every handler.

### 🔹 The three filter types
| Filter | Matches on | Example |
|---|---|---|
| **Event type** | The event's `eventType` | `Microsoft.Storage.BlobCreated` only |
| **Subject** | The event's `subject` string (prefix/suffix) | begins-with `/containers/docs/`, ends-with `.pdf` |
| **Advanced filters** | **Any event property** with operators (string/number/bool) | `data.contentLength > 1048576`, `data.api StringIn [PutBlob]` |

### 🔹 How each works
- **Event-type filter** (`includedEventTypes`) — simplest; only the listed event types pass.
- **Subject filter** (`subjectBeginsWith` / `subjectEndsWith`) — cheap string prefix/suffix match on the subject (container path, extension).
- **Advanced filters** — rich conditions on event fields using operators (`NumberGreaterThan`, `StringContains`, `StringIn`, `BoolEquals`, etc.) — up to a limit per subscription.

> 💡 **Event-type filter = which event kinds; subject filter = cheap prefix/suffix on the subject (path/extension); advanced filters = rich conditions on any property with operators.** Combine them to deliver only exactly the events a handler needs.

### 🔹 Production example
A subscription delivers only **large PDF uploads to the `incoming` container**: event type `BlobCreated`, subject **begins-with** `/containers/incoming/` and **ends-with** `.pdf`, **advanced filter** `data.contentLength NumberGreaterThan 1048576` (>1 MB). Small files and other containers/types never reach the handler.

### 🔹 One-line interview answer
> *"There are three. The event-type filter restricts to specific event kinds, like only BlobCreated. The subject filter does a cheap prefix or suffix match on the event's subject string — begins-with a container path, ends-with a file extension. And advanced filters let me match on any event property with operators — numeric, string, or boolean — like contentLength greater than a megabyte or the API being PutBlob. I combine them so a subscription only receives exactly the events its handler needs, for example only large PDF uploads to one container, which avoids pushing irrelevant events."*

---

<a id="q82"></a>
## Q82. What are the supported Event Grid event handlers?

### 🔹 Definition
A **handler (endpoint)** is **where Event Grid delivers** matching events. Event Grid supports both **Azure-native handlers** and **external webhooks**.

### 🔹 The supported handlers
| Handler | Use |
|---|---|
| **Azure Functions** | Run serverless code on each event (most common) |
| **Webhook (HTTP endpoint)** | Any HTTPS endpoint (your API, Logic Apps, external) — needs validation (Q85) |
| **Storage Queue** | Durable buffer; a worker drains it at its own pace |
| **Service Bus (queue/topic)** | Reliable enterprise messaging / ordered / dead-letter |
| **Event Hubs** | Stream events into a high-throughput pipeline |
| **Relay Hybrid Connections** | Deliver to on-prem/behind-firewall endpoints |
| **Azure Automation / Logic Apps** | Workflow/runbook automation |

### 🔹 How to choose
- **Function** — react with code, serverless.
- **Storage Queue / Service Bus** — **decouple + buffer** so the processor works at its own pace and events aren't lost if it's down (more resilient than a direct webhook — Q87).
- **Webhook** — integrate an external/custom endpoint.
- **Event Hubs** — fan into a streaming pipeline.

> 💡 **Handlers: Functions, Webhooks, Storage Queue, Service Bus, Event Hubs, Hybrid Connections, Logic Apps/Automation.** Deliver to a **queue** (Storage/Service Bus) when you want buffering + resilience; to a **Function/webhook** for direct reactive processing.

### 🔹 Production example
Blob-created events go to a **Storage Queue** handler (not directly to the Function) so uploads are **buffered** — a Python worker drains the queue at its own pace, and if the worker is down, events wait safely in the queue instead of being retried/dead-lettered (Q95). A separate audit subscription delivers to a **Service Bus** queue.

### 🔹 One-line interview answer
> *"Event Grid delivers to Azure Functions, webhooks for any HTTPS endpoint, Storage Queues, Service Bus queues and topics, Event Hubs, Relay Hybrid Connections for on-prem endpoints, and Logic Apps or Automation runbooks. I choose a Function or webhook for direct reactive processing, but I often deliver to a Storage Queue or Service Bus instead when I want buffering and resilience — the processor drains at its own pace and events wait safely if it's down, rather than relying on Event Grid retries. Event Hubs as a handler fans events into a streaming pipeline."*

---

<a id="q83"></a>
## Q83. How would you trigger an Azure Function when a new file is uploaded to Blob Storage?

### 🔹 Definition
Run a Function automatically on each blob upload. There are **two mechanisms** — the modern, scalable one is **Event Grid → Function**.

### 🔹 The options
| Option | How | Best for |
|---|---|---|
| **Event Grid trigger** (recommended) | Storage system topic → event subscription (`BlobCreated`) → **Event Grid-triggered Function** | **Scalable, near-instant, reliable** — event-driven push |
| **Blob trigger (polling)** | The Function's built-in **Blob trigger** polls the container for new blobs | Simple, but **polling → latency + doesn't scale well** for high volume |
| **Event Grid → Queue → Function** | Event → Storage Queue → Queue-triggered Function | **Most resilient** — buffering + retry + poison handling (Q95) |

### 🔹 The recommended flow (Event Grid)
1. Enable the storage **system topic**.
2. Create an **event subscription** filtering `BlobCreated` (+ subject filters, Q80) → endpoint = the **Function** (Event Grid trigger binding).
3. On upload, Event Grid **pushes** the event → the Function runs with the blob metadata (URL), reads the blob, processes it.

> 💡 **Use the Event Grid trigger (push), not the legacy polling Blob trigger** — it's near-instant, scalable, and reliable. For high resilience, insert a **Storage Queue** between Event Grid and the Function so uploads are buffered.

> 💡 **AWS→Azure bridge:** Event Grid → Function ≈ **S3 event notification → Lambda**.

### 🔹 Production example
A document-processing pipeline: **Event Grid subscription** on `BlobCreated` (subject = `/incoming/`, `.pdf`) → **Storage Queue** → **Queue-triggered Function** that validates and processes the PDF. The queue buffers bursts and gives poison-message handling; the Function scales with the backlog (Q95).

### 🔹 One-line interview answer
> *"The modern way is Event Grid: I enable the storage account's system topic, create an event subscription filtering BlobCreated with subject filters for the container and extension, and point it at an Event Grid-triggered Function, so on upload Event Grid pushes the event and the Function runs near-instantly with the blob URL. I avoid the legacy polling Blob trigger because it adds latency and doesn't scale for high volume. For resilience I usually put a Storage Queue between Event Grid and the Function so uploads are buffered, bursts are absorbed, and I get poison-message handling. It's the equivalent of S3 notifications to Lambda."*

---

<a id="q84"></a>
## Q84. What is the difference between Event Grid push delivery and Event Hubs pull-based consumption?

### 🔹 Definition
A fundamental architectural difference:
- **Event Grid = push** — Event Grid **actively delivers** each event to the subscriber's endpoint (HTTP POST / Azure handler). The subscriber doesn't ask; it **receives**.
- **Event Hubs = pull** — consumers **poll/read** events from partitions at **their own pace**, tracking their position with offsets/checkpoints.

| | **Event Grid (push)** | **Event Hubs (pull)** |
|---|---|---|
| Delivery | Event Grid pushes to handler | Consumer reads/polls |
| Pace | Driven by Event Grid (with retries) | Driven by consumer |
| Model | Reactive eventing (discrete events) | Streaming (high-volume continuous) |
| Replay | No (fire-and-forget; dead-letter on fail) | **Yes** (retained, re-read by offset) |
| Volume | High event count, small events | Very high throughput streaming |
| Backpressure | Handler must keep up (or 503 → retry) | Consumer naturally paces itself |

### 🔹 The implication
- **Push (Event Grid):** great for **reactive** triggers; the handler must be **available and fast** or events retry/dead-letter. No replay.
- **Pull (Event Hubs):** great for **high-volume streams** and **replay**; consumers control the pace and can fall behind then catch up (lag, Q73).

> 💡 **Event Grid pushes discrete events to handlers (reactive, no replay); Event Hubs lets consumers pull from a retained stream at their own pace (streaming, replayable).** Push = react now; pull = process a stream on your terms.

> 💡 **AWS→Azure bridge:** Event Grid push ≈ EventBridge → Lambda (push); Event Hubs pull ≈ Kinesis consumer polling shards.

### 🔹 Production example
A **blob-created** event (reactive, one-off) → **Event Grid push** to a Function. High-volume **transaction telemetry** (continuous stream, needs replay) → **Event Hubs pull** by consumer groups. Different patterns → different services.

### 🔹 One-line interview answer
> *"Event Grid is push-based — it actively delivers each event to the subscriber's endpoint and the handler must be available, with retries and dead-lettering on failure and no replay. Event Hubs is pull-based — consumers read events from partitions at their own pace, tracking position with offsets, so they can fall behind and catch up, and events are retained and replayable. So Event Grid is reactive eventing for discrete 'something happened' triggers, while Event Hubs is high-volume streaming you process on your own terms. Push to react now, pull to process a replayable stream — like EventBridge-to-Lambda versus a Kinesis consumer."*

---

<a id="q85"></a>
## Q85. How does Event Grid webhook endpoint validation work?

### 🔹 Definition
When you subscribe a **custom webhook (HTTP endpoint)**, Event Grid requires a **validation handshake** to **prove you own/control the endpoint** — preventing attackers from flooding arbitrary URLs with events. (Azure-native handlers like Functions/Queues skip this; it's for webhooks.)

### 🔹 How it works (the handshake)
1. On subscription creation, Event Grid sends a **`SubscriptionValidationEvent`** to the endpoint, containing a **`validationCode`**.
2. The endpoint must **echo the code back** to prove ownership, in one of two ways:
   - **Synchronous:** return the `validationCode` in the HTTP response body (`{ "validationResponse": "<code>" }`).
   - **Manual / async:** do a GET to the provided **`validationUrl`** within the TTL (for endpoints that can't respond synchronously).
3. Event Grid confirms → the subscription becomes active and starts delivering real events.

> 💡 **Event Grid sends a validation event with a code; your webhook must echo it back (in the response body or by calling the validationUrl) to prove ownership before any events flow.** Azure-native handlers (Functions, Queues) are auto-validated.

### 🔹 Why it exists
Security: stops someone creating a subscription that **bombards a third-party URL** with events (you must control the endpoint). CloudEvents/webhook endpoints handle this via the SDK automatically.

### 🔹 Production example
A custom API subscribes to order events. On creation, Event Grid POSTs a `SubscriptionValidationEvent`; the API detects that event type and **returns the validationCode** in its response. Validation passes, the subscription activates, and real events start flowing. (A Function endpoint would have had this handled automatically.)

### 🔹 One-line interview answer
> *"For custom webhook endpoints, Event Grid does a validation handshake to prove you control the endpoint before sending events — this stops anyone from pointing a subscription at an arbitrary URL and flooding it. On subscription creation, Event Grid sends a SubscriptionValidationEvent containing a validation code, and the endpoint must echo that code back — either synchronously in the HTTP response body as a validationResponse, or by calling the provided validationUrl asynchronously. Once echoed, the subscription activates and real events flow. Azure-native handlers like Functions and Storage Queues are validated automatically, so this only applies to webhooks."*

---

<a id="q86"></a>
## Q86. How do Event Grid retries and retry policies work?

### 🔹 Definition
If a handler **doesn't acknowledge** an event (non-2xx response, timeout, or unavailable), Event Grid **retries delivery** with **exponential backoff** for a configurable period — and **dead-letters** the event if it still can't deliver (Q88).

### 🔹 How it works
1. Event Grid delivers; the handler must return **HTTP 200/202** (success) within the timeout.
2. **Non-success / timeout / 5xx** → Event Grid **retries** with **exponential backoff + jitter** (e.g. staggered over seconds→minutes→hours).
3. **Retry policy** controls the limits:
   - **Max delivery attempts** (default ~30).
   - **Event time-to-live (TTL)** (default **24 hours**) — stop retrying after this.
4. When **max attempts or TTL** is reached → the event is **dropped or dead-lettered** (if a dead-letter destination is configured — Q88).

### 🔹 Status-code behavior
- **2xx** = success (done).
- **400/413 (bad request/too large)** = **no retry** (permanent failure → dead-letter).
- **503/timeout/other 5xx** = **retry with backoff**.
- **429** = retry per Retry-After.

> 💡 **Non-2xx/timeout → exponential-backoff retries up to the max attempts (~30) or TTL (default 24h); then drop or dead-letter.** Some 4xx are permanent (no retry). Configure max attempts + TTL + a dead-letter destination.

### 🔹 Production example
A subscription to a Function has **max attempts 30, TTL 24h**, and a **dead-letter Blob container**. During a 10-minute Function outage, Event Grid retries with backoff and delivers once the Function recovers — no loss. An event that keeps failing past 24h lands in the dead-letter container for inspection (Q88/Q92).

### 🔹 One-line interview answer
> *"If a handler doesn't acknowledge an event with a 2xx within the timeout — because it's down, times out, or returns a 5xx — Event Grid retries with exponential backoff and jitter. The retry policy sets the limits: a max number of delivery attempts, around 30 by default, and an event time-to-live, 24 hours by default, after which it stops. Some 4xx responses like bad request are treated as permanent and aren't retried. When attempts or TTL are exhausted, the event is dropped, or dead-lettered if I've configured a dead-letter destination — which I always do so nothing is silently lost."*

---

<a id="q87"></a>
## Q87. What happens when an Event Grid subscriber is unavailable?

### 🔹 Definition
If the subscriber (handler) is **down or failing**, Event Grid **doesn't lose the event immediately** — it **retries with backoff** (Q86) over the TTL window, and if it still can't deliver, **dead-letters** the event (if configured) or drops it.

### 🔹 The sequence
1. Delivery fails (subscriber unavailable / non-2xx / timeout).
2. Event Grid **retries with exponential backoff** for up to the **max attempts / TTL (default 24h)**.
3. If the subscriber **recovers within the window** → the event is delivered (no loss).
4. If it **never recovers** within TTL/attempts → the event is **dead-lettered** to the configured storage (or **dropped** if no dead-letter is set).

### 🔹 How to make this resilient
- **Always configure dead-lettering** so undeliverable events aren't lost (Q88).
- **Deliver to a durable buffer (Storage Queue / Service Bus)** instead of a direct webhook/Function — then the queue holds events safely regardless of processor availability (far more resilient than relying on retries — Q82/Q95).
- **Monitor** delivery-failure/dead-letter metrics and alert (Q92).

> 💡 **Subscriber down → Event Grid retries with backoff over the TTL (default 24h); recovers in time = delivered, otherwise dead-lettered or dropped.** For real resilience, deliver to a **queue** (so events wait safely) and **always set a dead-letter destination**.

### 🔹 Production example
A Function handler was down for 20 minutes during a deploy. Event Grid retried with backoff and delivered all events once it recovered — no loss (within the 24h TTL). For a longer-outage risk, the team switched the subscription to deliver to a **Storage Queue** (events buffer indefinitely) with the Function draining it, plus a **dead-letter container** and an alert on dead-letter count.

### 🔹 One-line interview answer
> *"Event Grid doesn't lose it immediately — it retries delivery with exponential backoff over the retry policy's window, up to the max attempts or the time-to-live, 24 hours by default. If the subscriber recovers within that window, the event is delivered with no loss; if it never recovers, the event is dead-lettered to configured storage, or dropped if no dead-letter is set. So I always configure a dead-letter destination, and for real resilience I deliver to a durable buffer like a Storage Queue or Service Bus instead of a direct Function, so events wait safely regardless of how long the processor is down, with alerts on delivery failures."*

---

<a id="q88"></a>
## Q88. How do you configure dead-lettering for undelivered Event Grid events?

### 🔹 Definition
**Dead-lettering** sends events that **couldn't be delivered** (after exhausting retries/TTL, or permanent failures) to a **designated Azure Storage Blob container** instead of dropping them — so you can **inspect, diagnose, and reprocess** them.

### 🔹 How to configure
1. **Create a Blob container** for dead-lettered events.
2. On the **event subscription**, set the **dead-letter destination** to that container (and grant Event Grid access — via managed identity, Q90).
3. When delivery fails past **max attempts / TTL**, or on a **permanent failure** (e.g. 400/413), Event Grid writes the event (with failure metadata) to the container.

```bash
az eventgrid event-subscription create ... \
  --deadletter-endpoint "/subscriptions/.../storageAccounts/acct/blobServices/default/containers/deadletter"
```

### 🔹 What you do with dead-lettered events
- **Inspect** them (the blob includes the event + `deadLetterReason` / delivery-attempt info).
- **Fix** the handler / root cause.
- **Reprocess** — re-publish them or run a job to replay from the dead-letter container.
- **Alert** on dead-letter count so you know when it happens (Q92).

> 💡 **Dead-lettering = undeliverable events go to a Blob container (not dropped), with failure metadata, so you can inspect and reprocess.** Always configure it + alert on the dead-letter count — otherwise failed events are silently lost.

> 💡 **AWS→Azure bridge:** Event Grid dead-letter to Blob ≈ an **SNS/EventBridge dead-letter queue (DLQ)** — same safety-net concept.

### 🔹 Production example
Every subscription has a **dead-letter Blob container** + an **alert** on dead-letter blob count > 0. When a handler bug caused permanent failures, the events landed in the container with a `deadLetterReason`; after fixing the bug, a replay job re-published them — zero data loss.

### 🔹 One-line interview answer
> *"Dead-lettering routes events that can't be delivered — after exhausting retries and the TTL, or on a permanent failure — to a designated Blob container instead of dropping them. I create the container, set it as the dead-letter destination on the event subscription, and grant Event Grid access via managed identity. The dead-lettered blob includes the event plus a deadLetterReason and attempt metadata, so I can inspect the failure, fix the root cause, and reprocess by replaying from the container. I always configure it and alert on the dead-letter count, otherwise failed events are silently lost — it's the equivalent of an SNS dead-letter queue."*

---

<a id="q89"></a>
## Q89. What delivery guarantees does Event Grid provide, and is event ordering guaranteed?

### 🔹 Definition
- **Delivery guarantee: at-least-once.** Event Grid guarantees each event is delivered **at least once** to each subscription (with retries + dead-letter) — but **duplicates are possible** (Q93).
- **Ordering: NOT guaranteed.** Event Grid does **not** guarantee events arrive in the order they were published.

### 🔹 The implications
| Property | Event Grid | Implication |
|---|---|---|
| **Delivery** | At-least-once | Handlers must be **idempotent** (dedupe — Q93) |
| **Ordering** | **Not guaranteed** | Don't rely on order; include timestamps/sequence in the event if order matters, and handle out-of-order |
| **Duplicates** | Possible | Dedupe by event ID |

### 🔹 What to do about it
- **Idempotent handlers** — dedupe on the event's **`id`** (every Event Grid event has a unique `id`) so a duplicate is a no-op (Q93).
- **If you need ordering** — Event Grid isn't the tool; use **Service Bus with sessions** (ordered) or **Event Hubs with a partition key** (ordered per key). Or embed a timestamp/version in the event and resolve order in the handler.

> 💡 **Event Grid = at-least-once delivery (expect duplicates → be idempotent), and NO ordering guarantee.** If you need ordering, use Service Bus sessions or Event Hubs partition keys instead.

### 🔹 Production example
A blob-processing handler dedupes on the **event `id`** (idempotent) because at-least-once means occasional duplicates. For a workflow that **required ordered** state transitions, the team moved that part to **Service Bus with sessions** (FIFO per session) rather than relying on Event Grid.

### 🔹 One-line interview answer
> *"Event Grid guarantees at-least-once delivery per subscription, with retries and dead-lettering, but that means duplicates are possible, so handlers must be idempotent — I dedupe on the event's unique id. It does not guarantee ordering — events can arrive out of the order they were published. So if ordering matters, Event Grid is the wrong tool and I'd use Service Bus with sessions for FIFO or Event Hubs with a partition key for per-key ordering, or embed a timestamp or version in the event and resolve order in the handler."*

---

<a id="q90"></a>
## Q90. How do you securely deliver Event Grid events using managed identity?

### 🔹 Definition
Configure the **topic/system-topic/domain** with a **managed identity**, and use it to **authenticate delivery** to handlers (and to the dead-letter storage) — so delivery is **token-based (Entra)**, not relying on keys/SAS in the endpoint URL.

### 🔹 How it works
1. **Enable a managed identity** (system- or user-assigned) on the **Event Grid topic/system topic/domain**.
2. **Grant that identity RBAC** on the destination:
   - e.g. **Azure Event Hubs Data Sender** (to deliver to Event Hubs), **Service Bus Data Sender** (to a queue/topic), **Storage Queue Data Message Sender**, **Storage Blob Data Contributor** (for dead-letter container).
3. **Configure the event subscription** to **use the managed identity** for delivery (and dead-lettering) to that destination.
4. Event Grid now authenticates to the handler with an **Entra token** — no keys in URLs.

> 💡 **Enable a managed identity on the topic, grant it the destination's data-plane sender role, and set the subscription to deliver using that identity** — token-based delivery to Event Hubs/Service Bus/Storage/dead-letter, no keys or SAS in the endpoint.

> 💡 Supported for **Azure-native handlers** (Event Hubs, Service Bus, Storage Queue) and dead-letter storage. (Custom webhooks typically use validation + their own auth, Q85.)

### 🔹 Production example
A system topic delivers blob events to a **Service Bus queue** using the topic's **system-assigned managed identity**, granted **Azure Service Bus Data Sender** on the queue — and dead-letters to a Blob container using the same identity with **Storage Blob Data Contributor**. No SAS keys anywhere; access is RBAC-scoped and revocable.

### 🔹 One-line interview answer
> *"I enable a managed identity on the Event Grid topic or system topic, grant that identity the destination's data-plane sender role — like Event Hubs Data Sender, Service Bus Data Sender, or Storage Queue Data Message Sender, and Storage Blob Data Contributor for the dead-letter container — and configure the event subscription to deliver using that managed identity. Then Event Grid authenticates to the handler with an Entra token instead of keys or SAS in the URL, so delivery is keyless, RBAC-scoped, and revocable. It's supported for the Azure-native handlers and dead-letter storage."*

---

<a id="q91"></a>
## Q91. How do you troubleshoot Event Grid events that are published but never reach the subscriber?

### 🔹 Definition
Events are published, but the handler never gets them. The break is in **the subscription filter, delivery/auth, the handler, or they're being dead-lettered** — work through it with metrics.

### 🔹 The checklist
1. **Check Event Grid metrics** (the fastest signal): **Published** vs **Delivered** vs **Delivery Failed** vs **Dead-lettered** counts on the topic/subscription. This immediately tells you *where* it breaks.
2. **Filter mismatch** (very common): does the event actually **match the subscription's filters** (event type, subject prefix/suffix, advanced)? A too-strict filter silently excludes it. Test by loosening the filter.
3. **Delivery failing / retrying:** high **Delivery Failed** → handler returning non-2xx, down, timing out, or **auth failing** (managed identity lacks the sender role, Q90) → check the handler logs + retry/dead-letter.
4. **Dead-lettered:** high **Dead-lettered** → events exhausted retries; inspect the **dead-letter container** for the `deadLetterReason` (Q88/Q92).
5. **Webhook validation** (custom endpoints): subscription stuck/unvalidated because the handshake failed (Q85).
6. **Network:** handler behind a firewall/private endpoint Event Grid can't reach.
7. **Wrong topic/subscription** or events sent to a different topic than subscribed.

> 💡 **Start with the Published-vs-Delivered-vs-Failed-vs-Dead-lettered metrics** — they localize it instantly. The top causes: **a filter that doesn't match**, **delivery auth/handler failure**, **webhook validation not completed**, or events **dead-lettered**.

### 🔹 Flowchart
```mermaid
flowchart TD
    A[Events published, never received] --> B[Event Grid metrics: Published vs Delivered vs Failed vs Dead-lettered]
    B -->|Published but not Delivered, no Failed| C[Filter mismatch - loosen/verify filters]
    B -->|Delivery Failed high| D[Handler down/non-2xx or auth role missing]
    B -->|Dead-lettered high| E[Inspect dead-letter container reason]
    B -->|Subscription unvalidated| F[Webhook validation handshake failed]
    D --> G[Check network/private endpoint reachability]
```

### 🔹 One-line interview answer
> *"I start with the Event Grid metrics — Published versus Delivered versus Delivery Failed versus Dead-lettered on the subscription — because that localizes it instantly. If events are published but not delivered with no failures, it's almost always a filter mismatch, so I verify the event type, subject, and advanced filters and loosen them to test. High Delivery Failed means the handler is down, returning non-2xx, timing out, or the delivery identity lacks the sender role. High Dead-lettered means retries were exhausted, so I inspect the dead-letter container for the reason. For custom webhooks I check the validation handshake completed, and for private handlers I check network reachability."*

---

<a id="q92"></a>
## Q92. How do you monitor delivery failures and dead-lettered events?

### 🔹 Definition
Monitor Event Grid's **delivery health** via **Azure Monitor metrics + diagnostic logs + alerts**, and watch the **dead-letter container**, so you catch undelivered events proactively.

### 🔹 What to monitor and how
| Signal | Where | Alert on |
|---|---|---|
| **Delivery Failed Count** | Event Grid metric (per subscription) | > 0 / rising |
| **Dead-Lettered Count** | Event Grid metric | **> 0** (events being lost to dead-letter) |
| **Delivery latency** | Metric | High latency |
| **Matched / Delivered / Dropped** | Metrics | Drops, mismatches |
| **Dead-letter blobs** | The dead-letter **Blob container** | New blobs appearing (+ read `deadLetterReason`) |
| **Diagnostic logs** | Route Event Grid **diagnostic settings → Log Analytics** for detailed delivery/failure logs (KQL) |

### 🔹 How to set it up
1. **Enable diagnostic settings** on the topic/subscription → **Log Analytics** (delivery success/failure logs).
2. **Metric alerts** on **Dead-Lettered Count > 0** and **Delivery Failed Count** → **action group** (email/Teams/PagerDuty).
3. Optionally an **Event Grid subscription or Function on the dead-letter container** (BlobCreated) to alert/auto-triage when a dead-letter blob lands.
4. **Dashboards/workbooks** for delivery health.

> 💡 **Alert on Dead-Lettered Count > 0 and Delivery Failed Count via Azure Monitor metric alerts, route diagnostic logs to Log Analytics for KQL, and watch the dead-letter container.** Proactive alerting means failed events never sit unnoticed.

### 🔹 Production example
Every subscription has a **metric alert on Dead-Lettered Count > 0** → action group to the on-call channel, and **diagnostic logs → Log Analytics** so a KQL query can list recent delivery failures with reasons. A **Function triggered by BlobCreated on the dead-letter container** posts an alert and captures the event for replay — so dead-lettered events are caught and reprocessed within minutes.

### 🔹 One-line interview answer
> *"I use Azure Monitor metrics, diagnostic logs, and alerts. The key metrics per subscription are Delivery Failed Count and Dead-Lettered Count — I set metric alerts on dead-lettered greater than zero and on rising delivery failures, wired to an action group for the on-call channel. I route Event Grid diagnostic settings to Log Analytics so I can query delivery failures and reasons with KQL, and I watch the dead-letter Blob container — often with a Function triggered on BlobCreated there to alert and capture events for replay. That way undelivered or dead-lettered events are caught proactively and reprocessed, never sitting unnoticed."*

---

<a id="q93"></a>
## Q93. How would you avoid processing the same event multiple times?

### 🔹 Definition
Because Event Grid is **at-least-once** (Q89), the same event can be delivered **more than once** (retries, etc.). Avoiding double-processing = **idempotent handlers** that **dedupe on the event's unique ID**.

### 🔹 How to ensure idempotency
Every Event Grid event has a unique **`id`** (and `eventTime`). Use it:
| Technique | How |
|---|---|
| **Dedup store** | Before processing, check if the event **`id`** is in a **dedup store** (Redis/Table/DB); skip if seen, record after processing |
| **Idempotent writes** | **Upsert** keyed by the event `id` / business key → reprocessing overwrites, not duplicates |
| **Conditional operations** | Use ETag/optimistic concurrency so a re-applied event is a no-op |
| **Naturally idempotent effects** | Design the action so doing it twice = doing it once ("set state" not "increment") |

### 🔹 Why
- At-least-once + no ordering (Q89) → duplicates and out-of-order are normal → the handler must tolerate both.
- Dedup by `id` is the standard, simplest safeguard.

> 💡 **Event Grid is at-least-once → dedupe on the event's unique `id` in a dedup store, or use upserts/conditional writes keyed by it, or make the effect naturally idempotent.** Same pattern as Event Hubs idempotency (Q74).

### 🔹 Production example
A blob-processing Function checks the event **`id`** against a **Table Storage dedup table** — if present, it returns immediately (already processed); otherwise it processes the blob and records the `id` with a TTL. Writes to the results store are **upserts keyed by the blob path**, so even a missed dedup can't create duplicates.

### 🔹 One-line interview answer
> *"Event Grid is at-least-once, so the same event can arrive more than once — I make handlers idempotent by deduping on the event's unique id. Before processing, I check the id against a dedup store like Redis or Table Storage, skip if I've seen it, and record it after processing. I also use upserts or conditional writes keyed by the event id or a business key so reprocessing overwrites rather than duplicates, and I prefer naturally idempotent operations like setting state over incrementing. It's the same idempotency pattern as Event Hubs — dedupe by a unique identifier."*

---

<a id="q94"></a>
## Q94. How do you provision Event Grid topics and event subscriptions using Terraform?

### 🔹 Definition
Use the **`azurerm`** provider's Event Grid resources to declare topics/system topics and their event subscriptions as code — repeatable, versioned, reviewable.

### 🔹 The key resources
| Resource | For |
|---|---|
| `azurerm_eventgrid_topic` | A **custom topic** |
| `azurerm_eventgrid_system_topic` | A **system topic** (e.g. on a storage account) |
| `azurerm_eventgrid_domain` | A **domain** |
| `azurerm_eventgrid_event_subscription` / `azurerm_eventgrid_system_topic_event_subscription` | An **event subscription** (filters + handler + retry + dead-letter) |

### 🔹 Example (storage blob events → Storage Queue, with dead-letter)
```hcl
resource "azurerm_eventgrid_system_topic" "blob" {
  name                   = "docs-storage-topic"
  resource_group_name    = azurerm_resource_group.rg.name
  location               = azurerm_resource_group.rg.location
  source_arm_resource_id = azurerm_storage_account.docs.id
  topic_type             = "Microsoft.Storage.StorageAccounts"
  identity { type = "SystemAssigned" }     # managed identity for keyless delivery (Q90)
}

resource "azurerm_eventgrid_system_topic_event_subscription" "to_queue" {
  name                = "blobcreated-to-queue"
  system_topic        = azurerm_eventgrid_system_topic.blob.name
  resource_group_name = azurerm_resource_group.rg.name

  included_event_types = ["Microsoft.Storage.BlobCreated"]
  subject_filter {
    subject_begins_with = "/blobServices/default/containers/incoming/"
    subject_ends_with   = ".pdf"
  }
  storage_queue_endpoint {
    storage_account_id = azurerm_storage_account.docs.id
    queue_name         = azurerm_storage_queue.incoming.name
  }
  retry_policy { max_delivery_attempts = 30, event_time_to_live = 1440 }
  dead_letter_identity { type = "SystemAssigned" }
  storage_blob_dead_letter_destination {
    storage_account_id          = azurerm_storage_account.docs.id
    storage_blob_container_name = azurerm_storage_container.deadletter.name
  }
}
```

> 💡 **`azurerm_eventgrid_system_topic` (or `_topic`) + `azurerm_eventgrid_*_event_subscription` with filters, handler endpoint, retry_policy, and dead-letter — plus a managed identity for keyless delivery.** All versioned and reviewable in Terraform.

### 🔹 Production example
The blob-processing pipeline (Q95) is fully in Terraform: system topic on the storage account, an event subscription filtering `BlobCreated` PDFs in `/incoming/` → Storage Queue, with retry policy + dead-letter container + managed-identity delivery — deployed per environment via the CI pipeline with remote state.

### 🔹 One-line interview answer
> *"I use the azurerm Event Grid resources: azurerm_eventgrid_topic or _system_topic for the topic, and azurerm_eventgrid_event_subscription or the system-topic variant for the subscription, where I declare the included event types, subject and advanced filters, the handler endpoint like a Storage Queue or Function, the retry policy, and the dead-letter destination — plus a managed identity on the topic for keyless delivery. So the whole eventing pipeline, including filters and dead-lettering, is versioned, reviewable code, deployed per environment through CI with remote state."*

---

<a id="q95"></a>
## Q95. Design a workflow where Blob Storage uploads trigger event subscriptions, queues and Python processing services.

### 🔹 Definition
A **capstone event-driven design**: a file uploaded to Blob Storage automatically flows through Event Grid → a queue → Python processing, resiliently and at scale. (This directly mirrors the JD's "document processing" scenario.)

### 🔹 The design (end to end)
1. **Upload** → a file lands in a Blob container (`incoming`).
2. **Event Grid system topic** on the storage account emits **`BlobCreated`**.
3. **Event subscription** filters (`BlobCreated`, subject `/incoming/`, `.pdf`) → delivers to a **Storage Queue** (buffer) — **not** directly to the processor, for resilience (Q82/Q87).
   - **Dead-letter container** + managed-identity delivery (Q88/Q90).
4. **Python processing service** (a **Queue-triggered Azure Function** or a worker/Container App) drains the queue:
   - Reads the blob (via managed identity), validates, processes (extract/transform), writes results to storage/DB, records status.
   - **Idempotent** (dedupe by blob path / event id — Q93).
   - **Poison-message handling** — after N failed dequeues, move to a **poison queue** (Q101) for inspection.
5. **Scaling** — the Function/worker scales with **queue length** (KEDA/consumption plan) to absorb bursts.
6. **Observability** — Azure Monitor on queue length, dead-letter count, Function failures/retries; alerts on backlog (Q92/Q420).
7. **Security** — managed identity everywhere (no keys), private endpoints, CMK.

### 🔹 Why the queue in the middle
- **Buffering** — absorbs upload bursts; processor works at its own pace.
- **Resilience** — if the processor is down, events wait safely in the queue (not lost to Event Grid retries/dead-letter).
- **Poison handling + scaling** — queue depth drives autoscaling; bad messages go to a poison queue.

### 🔹 How to answer in the interview
> Emphasize **why a queue sits between Event Grid and the processor** (buffering, resilience, poison handling, autoscale) — that's the senior insight. Then idempotency, dead-lettering, managed-identity security, and monitoring. It maps cleanly to **S3 → EventBridge/SNS → SQS → Lambda** from your AWS experience.

### 🔹 Flowchart
```mermaid
flowchart TD
    UP[File uploaded to Blob /incoming/] --> ST[Event Grid system topic]
    ST --> ES[Event subscription: BlobCreated, .pdf filter]
    ES --> Q[(Storage Queue - buffer)]
    ES -. undeliverable .-> DL[(Dead-letter Blob container)]
    Q --> FN[Python Queue-triggered Function / worker - idempotent]
    FN --> OUT[Process: read blob, validate, write results/DB]
    FN -. repeated failures .-> PQ[(Poison queue)]
    MON[Azure Monitor: queue length, dead-letter, failures] -. alerts .- Q
```

### 🔹 One-line interview answer
> *"On upload, the storage account's Event Grid system topic emits a BlobCreated event; an event subscription filters it — say PDFs in the incoming container — and delivers to a Storage Queue rather than directly to the processor, with a dead-letter container and managed-identity delivery. A Python queue-triggered Function or worker drains the queue, reads the blob via managed identity, validates and processes it, writes results, and is idempotent by deduping on the blob path. The queue in the middle is the key design choice — it buffers upload bursts, keeps events safe if the processor is down, drives autoscaling by queue depth, and gives poison-message handling. I secure it with managed identities and private endpoints and monitor queue length, dead-letter count, and failures with alerts. It's the Azure equivalent of S3 to SNS or EventBridge to SQS to Lambda."*

---
