# Azure Cloud / DevOps Engineer — Interview Solutions
## Section 4: Azure Event Hubs

> **⭐ Deep-prep section (explicitly JD-named).** Event Hubs is a high-throughput event-streaming platform — partitions, consumer groups, checkpoints, offsets, replay.
> **Format per question:** Definition → Explanation → Production example → Flowchart (where useful) → One-line interview answer.
> 💡 **AWS→Azure bridge:** Event Hubs ≈ **Amazon Kinesis Data Streams** (partitions ≈ shards, consumer groups ≈ KCL app, checkpoint/offset are the same ideas).

---

## 📑 Table of Contents — Section 4

- [Q56. What is Azure Event Hubs, and what problems does it solve?](#q56)
- [Q57. Difference between Event Hubs, Event Grid, Service Bus and Storage Queues?](#q57)
- [Q58. Explain Event Hubs namespace, event hub, partition, producer and consumer.](#q58)
- [Q59. What are Event Hubs consumer groups, and why are they required?](#q59)
- [Q60. How are events distributed across partitions?](#q60)
- [Q61. What is a partition key, and how does it affect event ordering?](#q61)
- [Q62. Difference between an event's sequence number and offset?](#q62)
- [Q63. How does checkpointing work in Event Hubs?](#q63)
- [Q64. What happens if a consumer crashes before saving its checkpoint?](#q64)
- [Q65. Can multiple applications consume the same events independently?](#q65)
- [Q66. How do you configure Event Hubs retention and event replay?](#q66)
- [Q67. What is Event Hubs Capture, and how does it integrate with Azure Storage?](#q67)
- [Q68. Difference between Event Hubs Basic, Standard, Premium and Dedicated tiers?](#q68)
- [Q69. How do throughput units and processing units affect capacity and scaling?](#q69)
- [Q70. How do you authenticate an Event Hubs producer or consumer using managed identity?](#q70)
- [Q71. How do you send and receive Event Hubs events using Python?](#q71)
- [Q72. How would you troubleshoot a consumer that is not receiving events?](#q72)
- [Q73. An Event Hub has growing consumer lag. How would you investigate?](#q73)
- [Q74. How would you handle duplicate events and ensure idempotent processing?](#q74)
- [Q75. Design an Event Hubs solution for real-time financial transaction telemetry.](#q75)

---

<a id="q56"></a>
## Q56. What is Azure Event Hubs, and what problems does it solve?

### 🔹 Definition
**Azure Event Hubs** is a **big-data event-streaming / ingestion platform** — it can ingest **millions of events per second** from many producers, buffer them durably, and let multiple consumers read them **at their own pace**. It's built for **high-throughput telemetry, logs, and event streams**.

### 🔹 What problems it solves
| Problem | How Event Hubs solves it |
|---|---|
| **Massive ingestion** | Absorbs millions of events/sec from thousands of producers |
| **Decoupling** | Producers and consumers are independent; a slow consumer doesn't block producers |
| **Buffering / back-pressure** | Durably stores a stream so consumers read at their own speed and catch up |
| **Replay** | Events stay for a retention period, so consumers can re-read/reprocess (not deleted on read) |
| **Multiple independent readers** | Consumer groups let different apps read the same stream independently |
| **Stream → analytics** | Feeds Stream Analytics, Databricks, Functions, Capture to storage |

### 🔹 The key idea (vs a queue)
Event Hubs is a **streaming log**, not a queue: events are **appended** and **retained**, read by **offset/position** (not removed on read). Many consumers can read the same events; you can **replay** from any point. (Contrast with Storage/Service Bus queues where a message is consumed once — Q57.)

> 💡 **Event Hubs = high-throughput, durable, replayable event stream** for ingesting millions of events/sec, decoupling producers from consumers. It's Azure's **Kinesis Data Streams / Kafka**.

### 🔹 Production example
A trading platform streams **real-time market + transaction telemetry** — millions of events/sec from many services — into **Event Hubs**. A fraud-detection consumer, a real-time dashboard consumer, and an archival-to-storage consumer all read the **same stream independently**, each at its own pace, with the ability to **replay** events for reprocessing (Q75).

### 🔹 One-line interview answer
> *"Event Hubs is Azure's big-data event-streaming and ingestion platform — it ingests millions of events per second from many producers, stores them durably as a replayable log, and lets multiple consumers read the same stream independently at their own pace. It solves massive ingestion, decoupling producers from consumers, buffering so a slow consumer doesn't block anyone, and replay since events aren't deleted on read. It's essentially Azure's equivalent of Amazon Kinesis or Kafka, used for high-throughput telemetry, logs, and transaction streams."*

---

<a id="q57"></a>
## Q57. What is the difference between Event Hubs, Event Grid, Service Bus and Storage Queues?

### 🔹 Definition
Four Azure messaging services for **different patterns** — a very common interview discriminator.

| Service | Pattern | Best for | Delivery |
|---|---|---|---|
| **Event Hubs** | **High-throughput event streaming** | Telemetry, logs, millions of events/sec, replay | **Pull**, partitioned log, retained & replayable |
| **Event Grid** | **Event routing / reactive pub-sub** | "Something happened" events (e.g. blob created) → trigger handlers | **Push**, filtered, near-real-time |
| **Service Bus** | **Enterprise messaging** (queues + topics) | Reliable business transactions, ordering, sessions, dead-letter | **Pull**, per-message, rich features |
| **Storage Queues** | **Simple, cheap queue** | Basic async decoupling, large backlog | **Pull**, per-message, minimal features |

### 🔹 The distinctions that matter
- **Event Hubs vs Service Bus:** Event Hubs is a **stream** (high volume, read by position, replayable, many readers); Service Bus is **discrete messages** (each processed once, rich delivery guarantees, ordering/sessions, dead-letter). Telemetry → Event Hubs; business transactions → Service Bus.
- **Event Grid vs Event Hubs:** Event Grid **pushes** small reactive events to handlers with filtering ("react to this event"); Event Hubs is a **pull-based high-volume stream** you process continuously. Event Grid = eventing; Event Hubs = streaming.
- **Storage Queue vs Service Bus Queue:** Storage Queue is simple/cheap, huge backlog, basic; Service Bus adds sessions, ordering (FIFO), dead-letter, duplicate detection, topics/subscriptions (Q97).

> 💡 **Event Hubs = streaming (high volume, replay). Event Grid = reactive event routing (push, filtered). Service Bus = enterprise messaging (reliable, ordered, dead-letter). Storage Queue = simple cheap queue.** Match the service to the pattern.

> 💡 **AWS→Azure bridge:** Event Hubs ≈ Kinesis; Event Grid ≈ EventBridge; Service Bus ≈ SQS (FIFO) + SNS topics; Storage Queue ≈ basic SQS.

### 🔹 Production example
A platform uses **all four**: **Event Hubs** for the high-volume transaction telemetry stream; **Event Grid** to react to a blob-created event and trigger a Function; **Service Bus** for reliable, ordered payment-instruction messages with dead-lettering; **Storage Queue** for simple background-job decoupling.

### 🔹 One-line interview answer
> *"They fit different patterns. Event Hubs is high-throughput event streaming — millions of events per second, read by position, retained and replayable, like Kinesis — for telemetry and logs. Event Grid is reactive event routing that pushes small filtered events to handlers, like EventBridge, for 'something happened' triggers. Service Bus is enterprise messaging with queues and topics, reliable per-message delivery, ordering, sessions, and dead-lettering, for business transactions. Storage Queue is a simple, cheap queue for basic async decoupling. So: streaming versus reactive eventing versus reliable enterprise messaging versus a basic queue."*

---

<a id="q58"></a>
## Q58. Explain Event Hubs namespace, event hub, partition, producer and consumer.

### 🔹 Definition
The core building blocks, top to bottom:
| Term | What it is |
|---|---|
| **Namespace** | The **management container** — a scoping/capacity boundary that holds one or more event hubs, with shared throughput and networking (like a Kafka cluster) |
| **Event hub** | A single **event stream** / topic within the namespace (like a Kafka topic) |
| **Partition** | An **ordered, append-only log segment** of the event hub; the unit of **parallelism and ordering**. An event hub has N partitions (fixed at creation) |
| **Producer** | A client that **sends** events into the hub (to a partition) |
| **Consumer** | A client that **reads** events from partitions (via a consumer group) |

### 🔹 How they relate
```
Namespace (capacity/boundary)
 └── Event Hub (a stream/topic)
      ├── Partition 0  [e1 e2 e3 ...]  ← ordered append-only
      ├── Partition 1  [e1 e2 ...]
      └── Partition N
Producers → write events (spread across partitions)
Consumers → read partitions (within a consumer group)
```
- **Partitions** give parallelism (more partitions = more parallel consumers) and **ordering within a partition** (Q60/Q61).
- **Partition count is set at creation** and (in most tiers) can't be reduced — size it up front.

> 💡 **Namespace = the cluster/boundary, event hub = a topic/stream, partition = an ordered log segment for parallelism + ordering, producer sends, consumer reads.** Partition count is fixed at creation — size it for your throughput.

> 💡 **AWS→Azure bridge:** Namespace ≈ a Kinesis/Kafka cluster; event hub ≈ a Kinesis stream / Kafka topic; partition ≈ a **shard**; producer/consumer are the same.

### 🔹 Production example
A `transactions` **event hub** with **32 partitions** in a Standard **namespace**. Payment services are **producers** writing events; a fraud-detection app and an analytics app are **consumers** reading across the 32 partitions in parallel — more partitions let the consumers scale out.

### 🔹 One-line interview answer
> *"The namespace is the management container and capacity boundary holding one or more event hubs, like a Kafka cluster. An event hub is a single event stream or topic within it. A partition is an ordered, append-only log segment of the hub — the unit of parallelism and of ordering, and the count is fixed at creation. Producers send events into the hub, spread across partitions, and consumers read from partitions within a consumer group. More partitions mean more parallel consumers. It maps directly to Kinesis — namespace is the cluster, event hub is the stream, partition is a shard."*

---

<a id="q59"></a>
## Q59. What are Event Hubs consumer groups, and why are they required?

### 🔹 Definition
A **consumer group** is a **named view (cursor) over the entire event hub** that lets a set of consumers read the stream **independently** of other consumer groups — each group has its **own position/offset** in each partition.

### 🔹 Why they're required
- They let **multiple independent applications** read the **same events** at **different speeds and positions**, without interfering.
- Each consumer group maintains its **own checkpoints/offsets** per partition — so the fraud app and the analytics app each track where *they* are, independently.
- Within one consumer group, **each partition is read by one active consumer** (for ordered, non-duplicated processing) — scaling out within a group means more consumers, each owning some partitions.

> 💡 **A consumer group = an independent cursor over the stream.** Different apps use different consumer groups to read the same events independently; within a group, one consumer owns a partition at a time. Always create a **dedicated consumer group per application** — never share.

### 🔹 Key rules
- **One partition → one active consumer within a group** (ownership); across groups, the same partition is read independently.
- Use a **separate consumer group per consuming app** (best practice) so they don't clash on ownership/checkpoints.
- There's a limit on consumer groups per hub (varies by tier).

> 💡 **AWS→Azure bridge:** A consumer group ≈ a **Kinesis application (KCL app)** with its own checkpoint table — different apps = different consumer groups.

### 🔹 Production example
The `transactions` hub has three consumer groups: `fraud`, `dashboard`, `archive`. Each reads **all** events independently with its own offsets — fraud processing being slow doesn't affect the dashboard. Within the `fraud` group, 32 consumers each own one of the 32 partitions for parallel, ordered processing.

### 🔹 One-line interview answer
> *"A consumer group is a named, independent cursor over the whole event hub — each group tracks its own position and checkpoints per partition. They're required so multiple applications can read the same events independently at their own pace without interfering: I give each consuming app its own consumer group, like fraud, dashboard, and archive, so one slow app doesn't affect the others. Within a single group, each partition is owned by one active consumer at a time for ordered, non-duplicated processing, and scaling out means more consumers sharing the partitions. It's the equivalent of separate Kinesis KCL applications."*

---

<a id="q60"></a>
## Q60. How are events distributed across partitions?

### 🔹 Definition
When a producer sends an event, it lands in **one partition**, chosen by one of three methods — this determines **ordering** and **load distribution**.

### 🔹 The three distribution methods
| Method | How the partition is chosen | Ordering | Use when |
|---|---|---|---|
| **Round-robin (default)** | Azure distributes events evenly across all partitions | No cross-event ordering | Max throughput, order doesn't matter |
| **Partition key** | Hash of a **partition key** → always the same partition for the same key | **Ordered per key** | Need ordering for related events (e.g. per account) |
| **Explicit partition ID** | Producer sends directly to a named partition | Ordered in that partition | Rare; you manage distribution manually |

### 🔹 How it works
- **No key (default):** events spread round-robin for **even load** and max throughput — but **no ordering guarantee** across events.
- **With a partition key** (Q61): Event Hubs **hashes the key** and routes all events with that key to the **same partition**, preserving **order per key** (e.g. all events for `account-123` stay ordered).
- **Ordering is only ever guaranteed within a single partition** — never across the whole hub.

> 💡 **Default = round-robin (even load, no ordering). Partition key = same key → same partition → ordered per key. Ordering is only within a partition, never across the hub.**

### 🔹 Production example
Transaction telemetry uses **`accountId` as the partition key** so all events for one account land on the same partition and stay **ordered** (critical for correct fraud sequencing). General metrics with no ordering need use the **default round-robin** for even throughput.

### 🔹 Flowchart
```mermaid
flowchart TD
    P[Producer sends event] --> Q{Partition key set?}
    Q -->|No| RR[Round-robin across partitions - even load, no ordering]
    Q -->|Yes| K[Hash key → same partition every time - ordered per key]
    Q -->|Explicit ID| EX[Direct to a named partition]
```

### 🔹 One-line interview answer
> *"An event lands in one partition chosen one of three ways. By default it's round-robin — events spread evenly for maximum throughput but with no ordering guarantee. If I set a partition key, Event Hubs hashes it so all events with the same key always go to the same partition, preserving order per key — like using accountId so all events for one account stay ordered. Or I can target an explicit partition ID, which is rare. The crucial point is ordering is only ever guaranteed within a single partition, never across the whole hub, so I use a partition key when related events must stay in order."*

---

<a id="q61"></a>
## Q61. What is a partition key, and how does it affect event ordering?

### 🔹 Definition
A **partition key** is a **value you attach to an event** (e.g. `accountId`, `deviceId`) that Event Hubs **hashes to pick a partition** — guaranteeing **all events with the same key go to the same partition**, and therefore stay in **order relative to each other**.

### 🔹 How it affects ordering
- Event Hubs only guarantees **ordering within a partition**.
- By routing all same-key events to one partition, the partition key gives you **per-key ordering** — events for `account-123` are processed in the order sent.
- Events with **different keys** may be in different partitions, so there's **no ordering between keys** (and that's fine — you usually only need order *within* an entity).

### 🔹 Trade-offs
| Consideration | Detail |
|---|---|
| **Ordering** | ✅ Guaranteed per key |
| **Hot partition risk** | A high-volume key (e.g. one huge account) can overload one partition → uneven load. Choose a key with good **cardinality/distribution** |
| **No key** | Round-robin, even load, but no ordering (Q60) |

> 💡 **Partition key = hash-routes same-key events to the same partition → per-key ordering.** Pick a key with good distribution (like accountId) to avoid a hot partition; ordering is per-key, not global.

> 💡 **AWS→Azure bridge:** Same as a **Kinesis partition key** → which shard an event goes to, giving per-key ordering.

### 🔹 Production example
Using **`accountId`** as the partition key ensures all transactions for an account are ordered (so the fraud engine sees them in sequence). But one whale account doing 90% of volume would create a **hot partition** — so for that case you'd combine the key with another dimension (e.g. `accountId + region`) to spread load while keeping meaningful ordering.

### 🔹 One-line interview answer
> *"A partition key is a value I attach to an event — like accountId — that Event Hubs hashes to always route same-key events to the same partition. Since ordering is only guaranteed within a partition, this gives me per-key ordering: all events for one account stay in the order I sent them. Events with different keys may be in different partitions, so there's no ordering between keys, which is usually fine. The risk is a high-volume key creating a hot partition and uneven load, so I choose a key with good distribution. It works exactly like a Kinesis partition key."*

---

<a id="q62"></a>
## Q62. What is the difference between an event's sequence number and offset?

### 🔹 Definition
Two per-event position markers **within a partition**:
- **Sequence number** — a **logical, monotonically increasing counter** per partition (1, 2, 3, …). Identifies an event's **logical position** in the partition.
- **Offset** — a **byte position / pointer** in the partition's stream marking **where** an event sits (used for seeking/resuming).

| | **Sequence number** | **Offset** |
|---|---|---|
| Meaning | Logical event index in the partition | Physical/byte position marker |
| Form | Incrementing integer | A pointer/token (byte offset) |
| Use | Detect gaps/order, compare positions | **Resume reading** from a point (checkpoint stores it) |
| Scope | Per partition | Per partition |

### 🔹 How they're used
- Both are **per-partition** (not global).
- **Checkpointing** (Q63) typically records the **offset** (and sequence number) of the last processed event, so a consumer **resumes from the right position** after a restart.
- You can also **start reading** from a given offset, sequence number, enqueued time, or "earliest/latest."

> 💡 **Sequence number = logical index (1,2,3…) of an event in its partition. Offset = the position pointer used to resume reading.** Both are per-partition; checkpoints store them so consumers restart from the right place.

> 💡 **AWS→Azure bridge:** Kinesis has an analogous **sequence number** per shard; the offset concept is like the Kinesis shard iterator position.

### 🔹 Production example
A consumer processes partition 0 up to **sequence number 5000 / offset X**, then **checkpoints** that position. On restart, it resumes reading **from that offset** — not from the beginning — so it neither re-reads everything nor skips events (Q63/Q64).

### 🔹 One-line interview answer
> *"Both are per-partition position markers. The sequence number is a logical, monotonically increasing index of an event within its partition — 1, 2, 3 — useful for detecting order or gaps. The offset is a position pointer, essentially a byte position, used to seek and resume reading from a specific point. When a consumer checkpoints, it records the offset and sequence number of the last processed event so that on restart it resumes from exactly that position rather than the beginning. Kinesis has the same sequence-number concept with the shard iterator as the offset equivalent."*

---

<a id="q63"></a>
## Q63. How does checkpointing work in Event Hubs?

### 🔹 Definition
**Checkpointing** is how a consumer **records its progress** (the offset/sequence number of the last successfully processed event) per partition, in a **durable checkpoint store** — so that if it restarts or a partition is reassigned, processing **resumes from the last checkpoint** instead of from the beginning.

### 🔹 How it works
1. The consumer uses the **Event Processor** (e.g. `EventHubConsumerClient` with a **`BlobCheckpointStore`**) — checkpoints are stored in an **Azure Blob container**.
2. As the consumer processes events, it periodically **writes a checkpoint** (offset + sequence number) for each partition it owns.
3. On **restart / rebalance**, the processor reads the last checkpoint and **resumes from that offset**.
4. The checkpoint store also coordinates **partition ownership** across multiple consumer instances (load balancing).

### 🔹 Key points
- **You choose when to checkpoint** — after each event (safe, more storage ops) or in **batches** (efficient, but risk reprocessing a batch on crash — Q64).
- Checkpointing is **per consumer group per partition** (each group tracks its own progress).
- The checkpoint store (Blob) must be **available and writable** (the processor needs access to it).

> 💡 **Checkpointing = the consumer records its last-processed offset per partition in a durable store (a Blob container) so it resumes from there after restart, not from the start.** It also coordinates partition ownership across consumer instances.

> 💡 **AWS→Azure bridge:** The Blob checkpoint store ≈ the **Kinesis KCL's DynamoDB lease/checkpoint table** — same role: track progress + coordinate shard/partition ownership.

### 🔹 Production example
A fraud consumer group uses `EventHubConsumerClient` + a `BlobCheckpointStore` pointing at a `checkpoints` Blob container. It processes events and checkpoints every N events. When a consumer instance crashes and another takes over the partition, it **reads the checkpoint and resumes** from the last processed offset — minimal reprocessing, no missed events.

### 🔹 Flowchart
```mermaid
flowchart TD
    C[Consumer processes events on partition 0] --> CP[Write checkpoint: offset/seq to Blob store]
    CP --> STORE[(Blob Checkpoint Store)]
    CRASH[Consumer restarts / partition reassigned] --> READ[Read last checkpoint from Blob]
    READ --> RESUME[Resume from that offset - not the beginning]
    STORE --> READ
```

### 🔹 One-line interview answer
> *"Checkpointing is how a consumer records its progress — the offset and sequence number of the last processed event per partition — in a durable store, usually an Azure Blob container via the Event Processor and a BlobCheckpointStore. As it processes, it periodically writes a checkpoint, and on restart or partition reassignment it reads the last checkpoint and resumes from that offset instead of the beginning. It's per consumer group per partition, and the same store coordinates partition ownership across consumer instances. It's the equivalent of the Kinesis KCL's DynamoDB lease table. I choose whether to checkpoint per event or per batch, trading safety against efficiency."*

---

<a id="q64"></a>
## Q64. What happens if a consumer crashes before saving its checkpoint?

### 🔹 Definition
If a consumer processes some events but **crashes before checkpointing** them, the last durable checkpoint is **older** than what was actually processed — so on restart (or when another instance takes over the partition), it **resumes from the old checkpoint** and **re-reads/reprocesses** the events since then.

### 🔹 What happens (step by step)
1. Consumer processes events up to seq 5100 but last checkpoint was at **5000**.
2. It crashes before checkpointing 5100.
3. Another instance (or the restarted one) takes over the partition, reads the checkpoint = **5000**, and **resumes from 5000**.
4. Events **5001–5100 are delivered again** → **reprocessed**.

### 🔹 The implication: at-least-once delivery
- Event Hubs gives **at-least-once** delivery → on crash, some events are **reprocessed** (duplicates possible), **not lost**.
- Therefore consumers **must be idempotent** (Q74) — processing the same event twice must be safe.

### 🔹 Mitigations
- **Checkpoint frequency** trade-off: checkpoint more often → fewer reprocessed events on crash, but more storage ops; less often → more efficient but larger reprocessing window.
- **Idempotent processing** (dedup by event ID / sequence number) is the real safeguard (Q74).

> 💡 **Crash before checkpoint → resume from the last checkpoint → those events are reprocessed, not lost (at-least-once).** The fix is **idempotent consumers**; tune checkpoint frequency to bound the reprocessing window.

### 🔹 Production example
A fraud consumer checkpoints every 500 events. It crashes after processing 300 un-checkpointed events → on recovery it reprocesses those 300. Because each event carries a unique `transactionId` and the consumer **dedupes** on it, reprocessing is harmless — no double-counting (Q74).

### 🔹 One-line interview answer
> *"The last durable checkpoint is older than what was actually processed, so on restart or partition takeover the consumer resumes from that older checkpoint and reprocesses the events since then — they're reprocessed, not lost, because Event Hubs is at-least-once. That means consumers must be idempotent: processing the same event twice has to be safe, usually by deduping on a unique event or transaction ID. I also tune checkpoint frequency — more often bounds the reprocessing window on a crash, less often is more efficient — but idempotency is the real safeguard."*

---

<a id="q65"></a>
## Q65. Can multiple applications consume the same events independently?

### 🔹 Definition
**Yes** — via **consumer groups**. Each application uses its **own consumer group**, which is an independent cursor over the stream with its own offsets/checkpoints, so every app reads **all the same events** without affecting the others.

### 🔹 How it works
- Create **one consumer group per application** (`fraud`, `dashboard`, `archive`).
- Each group **independently** reads the full stream at its **own pace and position** — events aren't "consumed/removed," they're retained and read by offset (Q56/Q59).
- A slow or failed app only affects **its own** consumer group's progress, never the others.

> 💡 **Yes — one consumer group per app = fully independent reads of the same stream.** This fan-out is a core Event Hubs strength (events are retained and read by position, not deleted on read), unlike a queue where a message is consumed once.

### 🔹 Contrast with queues
- In a **queue** (Storage/Service Bus), a message is typically **consumed once** by one receiver (competing consumers). To fan out to multiple apps you'd use **Service Bus topics/subscriptions** or **Event Grid**.
- In **Event Hubs**, the stream is **shared** — many consumer groups read the same events naturally.

> 💡 **AWS→Azure bridge:** Multiple consumer groups reading one stream ≈ multiple **Kinesis consumer applications** (or enhanced fan-out) on one stream.

### 🔹 Production example
The `transactions` hub feeds three independent apps via three consumer groups: **fraud detection** (real-time scoring), a **live dashboard**, and an **archive-to-storage** job. All three read every event; the archive job running slowly never delays fraud detection.

### 🔹 One-line interview answer
> *"Yes — using consumer groups. Each application gets its own consumer group, which is an independent cursor over the stream with its own offsets and checkpoints, so every app reads all the same events at its own pace without affecting the others. That works because Event Hubs retains events and reads them by position rather than deleting on read — so a slow archive job never blocks real-time fraud detection. It's the fan-out pattern, equivalent to multiple Kinesis consumer applications on one stream; a queue, by contrast, consumes each message once."*

---

<a id="q66"></a>
## Q66. How do you configure Event Hubs retention and event replay?

### 🔹 Definition
- **Retention** — how long Event Hubs **keeps events** in the stream before they expire. Within the retention window, events are **available to read/re-read**.
- **Event replay** — because events aren't deleted on read, a consumer can **re-read from an earlier position** (an offset, sequence number, or timestamp) to **reprocess** data — within the retention period.

### 🔹 How to configure / use
1. **Set retention** on the event hub:
   - **Standard:** 1–7 days.
   - **Premium/Dedicated:** up to 90 days (and **Capture** for permanent archive — Q67).
2. **Replay:** start a consumer from a chosen position:
   - `starting_position="-1"` (earliest), `"@latest"`, a specific **offset/sequence number**, or an **enqueued timestamp**.
   - Or reset a consumer group's checkpoint to an earlier offset to reprocess.
3. For **long-term / permanent** replay beyond retention, use **Capture** to Blob/ADLS and reprocess from storage.

> 💡 **Retention = how long events live (1–7 days Standard, up to 90 Premium). Replay = re-read from an earlier offset/sequence/timestamp within retention** (events aren't deleted on read). For beyond-retention replay, use Capture to storage.

### 🔹 Production example
The transaction hub retains **7 days**. When a bug in the fraud logic is fixed, the team **replays the last 3 days** by resetting the fraud consumer group to an offset / enqueued time 3 days back — reprocessing all events through the corrected logic. For audit/permanent reprocessing, **Capture** archives everything to ADLS for replay beyond 7 days.

### 🔹 One-line interview answer
> *"Retention is how long the event hub keeps events — one to seven days on Standard, up to 90 on Premium — and within that window events stay readable. Replay works because events aren't deleted on read: a consumer can start from an earlier position — the earliest offset, a specific sequence number, or an enqueued timestamp — or I reset a consumer group's checkpoint back to reprocess. So if I fix a bug in the fraud logic, I replay the last few days by resetting that consumer group's offset. For replay beyond the retention window, I use Capture to archive events to storage and reprocess from there."*

---

<a id="q67"></a>
## Q67. What is Event Hubs Capture, and how does it integrate with Azure Storage?

### 🔹 Definition
**Event Hubs Capture** is a built-in feature that **automatically writes the event stream to Azure Blob Storage or ADLS Gen2** in near-real-time, in **Apache Avro** format — giving you a **permanent, durable archive** of all events without writing any consumer code.

### 🔹 How it works
1. **Enable Capture** on the event hub, pointing at a **Blob/ADLS container**.
2. Set a **time window** (e.g. every 5 min) and/or **size window** (e.g. every 300 MB) — whichever comes first triggers a write.
3. Event Hubs automatically writes the events (per partition) as **Avro files** into a **time-partitioned folder path** (`.../namespace/hub/partition/year/month/day/hour/...`).
4. Downstream tools (Databricks, Synapse, batch jobs) read the Avro from storage for **analytics, long-term retention, and beyond-retention replay** (Q66).

### 🔹 Why use it
- **Permanent archive** beyond the hub's retention window (compliance/audit — critical in finance).
- **Analytics / batch** without impacting the live stream (read from storage, not the hub).
- **No code** — fully managed streaming-to-storage.

> 💡 **Capture = automatic, codeless streaming of the event hub to Blob/ADLS as Avro, in time/size windows** — for permanent archive, batch analytics, and replay beyond retention.

> 💡 **AWS→Azure bridge:** Capture ≈ **Kinesis Data Firehose delivering a Kinesis stream to S3** — managed stream-to-object-store archival.

### 🔹 Production example
The transaction hub has **Capture enabled to ADLS Gen2**, writing Avro every 5 minutes. This gives the bank a **permanent, immutable audit archive** of all transaction events (7-year retention via lifecycle + WORM), feeds **Databricks** for end-of-day analytics, and enables **replay beyond** the hub's 7-day retention — all without a consumer.

### 🔹 One-line interview answer
> *"Capture automatically streams the event hub to Azure Blob or ADLS Gen2 as Avro files, in near-real-time, with no consumer code. I enable it on the hub pointing at a container, set a time or size window like every five minutes or 300 MB, and Event Hubs writes the events into a time-partitioned folder structure. I use it for a permanent archive beyond the hub's retention window — important for compliance and audit in finance — for batch analytics in Databricks without touching the live stream, and for replay beyond retention. It's the equivalent of Kinesis Firehose delivering a stream to S3."*

---

<a id="q68"></a>
## Q68. What is the difference between Event Hubs Basic, Standard, Premium and Dedicated tiers?

### 🔹 Definition
Four pricing/capability tiers, from smallest to largest:
| Tier | Capacity model | Key features | Use for |
|---|---|---|---|
| **Basic** | Throughput Units (TU) | 1-day retention, **1 consumer group**, no Capture | Simple, low-volume ingestion |
| **Standard** | Throughput Units (TU) | 1–7 day retention, **20 consumer groups**, **Capture**, Kafka protocol | Most production workloads |
| **Premium** | **Processing Units (PU)** | Up to 90-day retention, better isolation, higher perf, private networking | High-throughput, demanding, multi-tenant isolation |
| **Dedicated** | **Capacity Units (CU)** — single-tenant cluster | Highest scale, full isolation, longest retention | Massive, mission-critical streaming |

### 🔹 The key differences
- **Capacity unit:** Basic/Standard use **Throughput Units (TU)**; Premium uses **Processing Units (PU)** (better resource isolation); Dedicated uses **Capacity Units (CU)** (a single-tenant cluster).
- **Consumer groups:** Basic = 1 (big limitation); Standard = 20; Premium/Dedicated = more.
- **Retention:** Basic = 1 day; Standard = 7; Premium/Dedicated = up to 90.
- **Capture:** Standard and up.
- **Isolation/scale:** Premium (resource isolation) and Dedicated (single-tenant, max scale) for demanding/regulated workloads.

> 💡 **Basic = minimal (1 day, 1 consumer group). Standard = most workloads (7-day, 20 groups, Capture). Premium = isolated/high-perf (PU-based, 90-day). Dedicated = single-tenant cluster at max scale.** Pick by throughput, retention, consumer groups, and isolation needs.

### 🔹 Production example
A bank's high-volume, multi-consumer transaction telemetry with 90-day retention and **network isolation** needs → **Premium** (PU-based, private endpoints, 90-day retention, multiple consumer groups). A small internal metrics stream → **Standard**. A massive, firmwide, single-tenant streaming backbone → **Dedicated**.

### 🔹 One-line interview answer
> *"They scale from Basic to Dedicated. Basic is minimal — one-day retention, a single consumer group, no Capture — for simple ingestion. Standard covers most production — up to seven-day retention, 20 consumer groups, Capture, and Kafka protocol support. Premium uses Processing Units for better resource isolation and higher performance, up to 90-day retention, and private networking, for demanding or regulated workloads. Dedicated is a single-tenant cluster using Capacity Units for the highest scale and full isolation. I pick based on throughput, retention, how many consumer groups I need, and isolation requirements — for finance that's usually Premium or Dedicated."*

---

<a id="q69"></a>
## Q69. How do throughput units and processing units affect capacity and scaling?

### 🔹 Definition
These are the **capacity units** that determine how much the namespace can ingest/egress:
- **Throughput Unit (TU)** — the capacity unit for **Basic/Standard**. **1 TU = ingress 1 MB/s or 1000 events/s, egress 2 MB/s.** You buy N TUs (shared across the namespace's hubs).
- **Processing Unit (PU)** — the capacity unit for **Premium** — a slice of **isolated CPU/memory** giving more predictable, higher performance (not a simple MB/s number).
- **(Capacity Unit (CU))** — for **Dedicated** — a whole single-tenant cluster's worth of capacity.

### 🔹 How they affect scaling
| Unit | Scaling behavior |
|---|---|
| **TU (Standard)** | Scale by **adding TUs** (up to the limit); **Auto-Inflate** can automatically increase TUs under load (scale up, not down automatically) |
| **PU (Premium)** | Scale by adding PUs — isolated, more consistent performance for bursty/high workloads |
| **CU (Dedicated)** | Scale the dedicated cluster's CUs for massive capacity |

Key points:
- **Exceeding your TUs → throttling** (ServerBusy) → add TUs or enable **Auto-Inflate**.
- TUs are **namespace-level** (shared by all hubs in it).
- **Partitions** affect **parallelism** (consumer scale); **TU/PU** affect **throughput** — both matter.

> 💡 **TU = throughput capacity for Standard (1 MB/s in, 2 MB/s out, 1000 events/s each); scale by adding TUs or Auto-Inflate. PU = isolated performance capacity for Premium.** Partitions govern consumer parallelism; TU/PU govern throughput — size both. Exceeding capacity throttles.

> 💡 **AWS→Azure bridge:** TU/PU are like **Kinesis shard capacity** (each shard = 1 MB/s in, 2 MB/s out) — though in Kinesis capacity is per-shard, whereas Event Hubs TUs are namespace-level and partitions are separate.

### 🔹 Production example
A Standard namespace ingesting ~5 MB/s needs **≥5 TUs**; under spikes, **Auto-Inflate** raises TUs automatically to avoid throttling. The hub also has **32 partitions** so 32 consumers can process in parallel — TUs handle throughput, partitions handle consumer parallelism. For a demanding, bursty workload needing isolation, they moved to **Premium with PUs**.

### 🔹 One-line interview answer
> *"Throughput Units are the capacity unit for Basic and Standard — one TU gives one megabyte per second or a thousand events per second of ingress and two megabytes per second egress, bought at the namespace level and shared across its hubs. I scale by adding TUs, and Auto-Inflate can raise them automatically under load; exceeding them causes throttling. Premium uses Processing Units instead — slices of isolated CPU and memory for more predictable high performance — and Dedicated uses Capacity Units for a single-tenant cluster. The key nuance is that TUs or PUs govern throughput while partitions govern consumer parallelism, so I size both. They're analogous to Kinesis shard capacity."*

---

<a id="q70"></a>
## Q70. How do you authenticate an Event Hubs producer or consumer using managed identity?

### 🔹 Definition
Authenticate to Event Hubs with **Microsoft Entra ID + a managed identity + RBAC** — token-based, **no connection strings / SAS keys** — the secure, recommended approach.

### 🔹 How it works
1. **Enable a managed identity** on the producer/consumer app (App Service/Function/VM/AKS — system- or user-assigned).
2. **Assign an Event Hubs data-plane RBAC role** to that identity, scoped to the namespace/hub:
   - **Azure Event Hubs Data Sender** (produce), **Data Receiver** (consume), or **Data Owner** (both).
3. The app uses **`DefaultAzureCredential`** (SDK) → gets an Entra token → connects to Event Hubs. **No keys.**

```python
from azure.identity import DefaultAzureCredential
from azure.eventhub import EventHubProducerClient
producer = EventHubProducerClient(
    fully_qualified_namespace="myns.servicebus.windows.net",
    eventhub_name="transactions",
    credential=DefaultAzureCredential())   # managed identity, no connection string
```

### 🔹 Why over connection strings/SAS
- **No secret to store/rotate/leak** — tokens are short-lived and auto-rotated.
- **Fine-grained RBAC** (sender vs receiver) and easy **revocation** (remove the role).
- Auditable via Entra sign-in logs.

> 💡 **Managed identity + Entra RBAC (Event Hubs Data Sender / Receiver / Owner) + DefaultAzureCredential = keyless auth.** Prefer it over the namespace connection string / SAS policy, which is a long-lived shared secret.

> 💡 **AWS→Azure bridge:** Same pattern as IRSA/instance-profile + IAM for Kinesis — token-based, no static keys.

### 🔹 Production example
A Function consuming the transaction hub uses its **system-assigned managed identity** granted **Azure Event Hubs Data Receiver** on the hub; producers (app services) get **Data Sender**. Code uses `DefaultAzureCredential` — no connection strings anywhere, roles scoped per app, fully auditable.

### 🔹 One-line interview answer
> *"I use a managed identity with Entra RBAC instead of connection strings. I enable a managed identity on the app, assign it the right Event Hubs data-plane role — Data Sender to produce, Data Receiver to consume, or Data Owner for both — scoped to the namespace or hub, and the app uses DefaultAzureCredential to get an Entra token and connect, with no keys anywhere. It's more secure than a SAS connection string because there's no long-lived shared secret to leak or rotate, the roles are fine-grained, and access is revocable and auditable. It's the same keyless pattern as IRSA with IAM for Kinesis."*

---

<a id="q71"></a>
## Q71. How do you send and receive Event Hubs events using Python?

### 🔹 Definition
Use the **`azure-eventhub`** SDK — `EventHubProducerClient` to **send**, `EventHubConsumerClient` to **receive** (with a `BlobCheckpointStore` for checkpointing) — authenticated via managed identity (Q70).

### 🔹 Send (producer)
```python
from azure.identity import DefaultAzureCredential
from azure.eventhub import EventHubProducerClient, EventData

producer = EventHubProducerClient(
    fully_qualified_namespace="myns.servicebus.windows.net",
    eventhub_name="transactions",
    credential=DefaultAzureCredential())

with producer:
    batch = producer.create_batch(partition_key="account-123")  # ordering per account
    batch.add(EventData('{"txn":1,"amount":500}'))
    batch.add(EventData('{"txn":2,"amount":750}'))
    producer.send_batch(batch)   # batching = higher throughput
```

### 🔹 Receive (consumer + checkpointing)
```python
from azure.identity import DefaultAzureCredential
from azure.eventhub import EventHubConsumerClient
from azure.eventhub.extensions.checkpointstoreblob import BlobCheckpointStore

checkpoint_store = BlobCheckpointStore(
    blob_account_url="https://acct.blob.core.windows.net",
    container_name="checkpoints",
    credential=DefaultAzureCredential())

consumer = EventHubConsumerClient(
    fully_qualified_namespace="myns.servicebus.windows.net",
    eventhub_name="transactions",
    consumer_group="fraud",
    checkpoint_store=checkpoint_store,
    credential=DefaultAzureCredential())

def on_event(ctx, event):
    process(event.body_as_str())      # your logic (idempotent!)
    ctx.update_checkpoint(event)      # checkpoint progress

with consumer:
    consumer.receive(on_event=on_event, starting_position="-1")  # "-1" = earliest
```

### 🔹 Best practices
- **Batch** sends for throughput; use a **partition key** for per-key ordering (Q61).
- **Checkpoint** via `BlobCheckpointStore` (Q63); make `process()` **idempotent** (Q74).
- **Managed identity** auth (no connection strings).
- Handle **retries/exceptions** (SDK retries transient errors).

> 💡 **Producer: `EventHubProducerClient` + batched `EventData` (+ partition key). Consumer: `EventHubConsumerClient` with a `BlobCheckpointStore`, `update_checkpoint` after processing, idempotent handler.** Auth via `DefaultAzureCredential`.

### 🔹 One-line interview answer
> *"I use the azure-eventhub SDK. To send, an EventHubProducerClient — I create a batch, optionally with a partition key for per-account ordering, add EventData, and send the batch for throughput. To receive, an EventHubConsumerClient with a consumer group and a BlobCheckpointStore, with an on_event handler that processes the event and then calls update_checkpoint so progress is saved. I authenticate both with DefaultAzureCredential via managed identity rather than connection strings, batch my sends, checkpoint after processing, and make the handler idempotent since delivery is at-least-once."*

---

<a id="q72"></a>
## Q72. How would you troubleshoot a consumer that is not receiving events?

### 🔹 Definition
A consumer runs but gets **no events**. The issue is in **connection/auth, the reading position, partition ownership, or the producer side** — work through them.

### 🔹 The checklist
1. **Are events actually being produced?** Check the hub's **incoming-messages metric** in Azure Monitor. If zero, it's a **producer** problem, not the consumer.
2. **Auth / connection:** does the consumer's identity have **Azure Event Hubs Data Receiver**? Can it reach the namespace (network/private endpoint/firewall)? Wrong namespace/hub/consumer-group name?
3. **Starting position:** is it reading from **`@latest`** when all events were sent **before** it started? → it sees nothing until *new* events arrive. For existing events, start from **earliest (`-1`)** or a timestamp.
4. **Checkpoint too far ahead:** a stale checkpoint past the available events → nothing new to read. Reset the checkpoint if needed.
5. **Partition ownership / consumer group:** is another instance in the **same consumer group** already owning all partitions (so this one idles)? Is it the **right consumer group**?
6. **Retention expiry:** events older than the retention window are gone (Q66).
7. **Checkpoint store access:** can the consumer read/write the **Blob checkpoint store**? Failure there can stall processing.

> 💡 Most common: **producing nothing (check the incoming metric first)**, **starting at @latest and missing earlier events**, **wrong consumer group/hub name**, or **missing Data Receiver role / network block**.

### 🔹 Flowchart
```mermaid
flowchart TD
    A[Consumer receives no events] --> B{Incoming-messages metric > 0?}
    B -->|No| P[Producer problem - not the consumer]
    B -->|Yes| C[Auth: Data Receiver role? network reachable?]
    C --> D[Starting position @latest vs earliest?]
    D --> E[Right consumer group + hub name?]
    E --> F[Partition ownership / stale checkpoint?]
    F --> G[Checkpoint store accessible? retention not expired?]
```

### 🔹 One-line interview answer
> *"First I check whether events are even being produced — the incoming-messages metric on the hub; if it's zero, it's a producer problem, not the consumer. Then auth and connectivity: does the consumer's identity have the Data Receiver role, can it reach the namespace through the firewall or private endpoint, and are the namespace, hub, and consumer-group names correct? A very common cause is starting at @latest when the events were sent before the consumer started, so it sees nothing until new events arrive — I'd start from earliest or a timestamp. I also check partition ownership within the consumer group, a stale checkpoint, retention expiry, and that the Blob checkpoint store is accessible."*

---

<a id="q73"></a>
## Q73. An Event Hub has a growing consumer lag. How would you investigate?

### 🔹 Definition
**Consumer lag** = events are arriving **faster than the consumer processes them**, so the gap between the latest event and the consumer's position **grows**. Left unchecked, consumers fall behind and (if beyond retention) **lose** events.

### 🔹 How to investigate & fix
1. **Confirm & measure the lag** — compare the **incoming rate** vs **outgoing/processed rate** (Azure Monitor metrics); the difference is the lag. Which partitions are lagging?
2. **Is the consumer under-scaled?** In a consumer group, **one consumer owns a partition at a time**, so **max parallelism = partition count**. If you have 8 consumers but 4 partitions, extra consumers idle. Fix: ensure **#consumers ≤ #partitions**, and if you're already at the partition count, you may need **more partitions** (set at creation — plan ahead).
3. **Is processing per event slow?** A slow downstream call (DB, API) per event throttles throughput → optimize the handler, batch, async, cache.
4. **Is the producer spiking?** Incoming rate jumped → scale consumers / throughput.
5. **Throughput Units** — is ingress throttled (need more TUs/PUs)?
6. **Checkpoint/processing errors** — stuck on a poison event, retrying forever? (Q74.)
7. **Resource limits** — consumer CPU/memory maxed → scale the consumer compute.

> 💡 The two biggest causes: **consumer parallelism capped by partition count** (can't scale past #partitions — size partitions up front) and **slow per-event processing** (optimize the handler / batch / async). Measure incoming vs processed rate to confirm and locate the lagging partitions.

### 🔹 How to answer in the interview
> Show you know the **partition-count ceiling on consumer parallelism** — that's the Event-Hubs-specific insight. Then the general SRE angle: measure incoming-vs-processed, check per-event processing speed, downstream bottlenecks, and scaling.

### 🔹 Production example
Fraud-consumer lag grew during a market spike. Metrics showed incoming >> processed on all partitions. The consumer group had only 4 consumers for 32 partitions → **scaled consumers to 32** (one per partition) and **optimized the per-event DB lookup** (added caching + async). Lag drained. For future headroom, the hub was created with enough partitions from the start.

### 🔹 One-line interview answer
> *"Consumer lag means events arrive faster than they're processed, so the gap grows and, past retention, events can be lost. I measure incoming rate versus processed rate in Azure Monitor to confirm it and find the lagging partitions. The two main causes are consumer parallelism being capped by partition count — within a consumer group only one consumer owns a partition at a time, so I can't scale past the number of partitions, which is why I size partitions up front — and slow per-event processing, often a slow downstream call, which I fix by optimizing, batching, or going async. I also check for producer spikes, throughput-unit throttling, and consumers stuck retrying a poison event, then scale consumers up to the partition count and scale the consumer compute."*

---

<a id="q74"></a>
## Q74. How would you handle duplicate events and ensure idempotent processing?

### 🔹 Definition
Event Hubs guarantees **at-least-once** delivery — so on retries, crashes-before-checkpoint (Q64), or rebalances, an event can be **delivered more than once**. **Idempotent processing** means handling the same event twice has **the same effect as once** — no double-charging, no duplicate records.

### 🔹 How to ensure idempotency
| Technique | How |
|---|---|
| **Unique event ID + dedup store** | Each event carries a unique ID (e.g. `transactionId`); before processing, check a **dedup store** (DB/Redis/table) — skip if already seen, record after processing |
| **Idempotent writes** | Use **upserts** keyed by the event ID (insert-or-update), so reprocessing overwrites rather than duplicates |
| **Conditional / optimistic concurrency** | Use the event's **sequence number** or an ETag so a re-applied event is a no-op |
| **Dedup window** | Track recently-processed IDs for a window (bounded memory/store) |
| **Design effects to be naturally idempotent** | E.g. "set balance to X" (idempotent) vs "add X to balance" (not) |

### 🔹 Why checkpoint strategy matters
- Checkpoint **after** successful processing (at-least-once); the window between process and checkpoint is where duplicates on crash come from (Q64) — **idempotency closes that gap**.

> 💡 **At-least-once means duplicates happen → make processing idempotent.** The standard way: a **unique event ID + a dedup store** (skip if seen), or **upserts/conditional writes** keyed by that ID. Prefer naturally idempotent operations.

### 🔹 Production example
Each transaction event has a unique **`transactionId`**. The fraud consumer, before acting, checks a **Redis dedup set** for that ID — if present, it skips (already processed); otherwise it processes and records the ID with a TTL. Writes to the ledger are **upserts keyed by transactionId**. So a reprocessed event after a crash (Q64) is harmless — no double-counting.

### 🔹 One-line interview answer
> *"Event Hubs is at-least-once, so duplicates happen on retries, crashes before checkpoint, or rebalances — the fix is idempotent processing, where handling an event twice has the same effect as once. The standard approach is a unique event ID like transactionId plus a dedup store: before processing I check whether I've seen the ID, skip if so, and record it after. I also use upserts or conditional writes keyed by that ID so a re-applied event overwrites rather than duplicates, and I prefer naturally idempotent operations like 'set to X' over 'add X'. That closes the gap between processing and checkpointing where duplicates come from."*

---

<a id="q75"></a>
## Q75. Design an Event Hubs solution for real-time financial transaction telemetry.

### 🔹 Definition
A **capstone design**: ingest high-volume financial transaction events in real time, process them for fraud/analytics/archive, with the **ordering, scale, security, resilience, and compliance** a bank needs.

### 🔹 The design (end to end)
1. **Ingestion — Event Hubs (Premium):** many services **produce** transaction events. Premium tier for high throughput, 90-day retention, PU-based isolation, and private networking.
2. **Partitioning:** enough **partitions** (e.g. 32) for consumer parallelism; **partition key = accountId** so each account's events stay **ordered** (Q61), with a distribution check to avoid hot partitions.
3. **Consumers (independent consumer groups):**
   - `fraud` — real-time scoring (scaled to partition count, idempotent).
   - `analytics` — Stream Analytics / Databricks for live dashboards.
   - `archive` — via **Capture** to ADLS Gen2 (no code).
4. **Checkpointing** — Blob checkpoint store per consumer group; **idempotent** processing (dedup by transactionId) since at-least-once (Q64/Q74).
5. **Capture → ADLS Gen2** — permanent **immutable (WORM) archive** for 7-year compliance + batch analytics + beyond-retention replay (Q67).
6. **Security:** **managed identity + Entra RBAC** (Data Sender/Receiver, no keys), **private endpoints** (no public access), **CMK** encryption.
7. **Resilience/DR:** Premium with zone redundancy; **geo-DR pairing** (namespace alias failover) for regional DR; producers buffer/retry if the hub is briefly unavailable (Q541).
8. **Monitoring:** Azure Monitor on **incoming vs outgoing rate, consumer lag, throttling, Capture failures** (Q419), alerts on lag/backlog.

### 🔹 How to answer in the interview
> Structure it as **ingest → partition/order → multiple consumer groups → checkpoint/idempotency → Capture archive → security → DR → monitoring**, and call out the **finance-specific** parts: ordering per account, WORM compliance archive, private networking + CMK, geo-DR, and lag monitoring. This hits the JD's Event Hubs + financial-services focus directly.

### 🔹 Flowchart
```mermaid
flowchart TD
    PROD[Transaction services - producers, managed identity] --> EH[Event Hubs Premium - 32 partitions, key=accountId]
    EH --> CG1[Consumer group: fraud - real-time, idempotent]
    EH --> CG2[Consumer group: analytics - Stream Analytics/Databricks]
    EH --> CAP[Capture → ADLS Gen2 - WORM archive, 7yr]
    CG1 & CG2 --> CP[(Blob checkpoint store)]
    CAP --> DBX[Batch analytics + replay beyond retention]
    MON[Azure Monitor: lag, throttling, Capture failures] -. alerts .- EH
    EH -. geo-DR pairing .-> DR[Paired region namespace]
```

### 🔹 One-line interview answer
> *"I'd ingest the transaction events into a Premium Event Hubs namespace for high throughput, 90-day retention, isolation, and private networking. I'd use enough partitions for consumer parallelism and set the partition key to accountId so each account's events stay ordered, checking distribution to avoid hot partitions. Multiple independent consumer groups read the same stream — a real-time fraud consumer scaled to the partition count and made idempotent, an analytics consumer feeding Stream Analytics or Databricks, and Capture archiving everything to ADLS Gen2 as an immutable WORM archive for seven-year compliance and beyond-retention replay. Security is managed identity with Entra RBAC, private endpoints, and customer-managed keys; resilience is zone redundancy plus geo-DR pairing with producer retry buffering; and I monitor incoming-versus-processed rate, consumer lag, throttling, and Capture failures with alerts. The finance-specific pieces are per-account ordering, the WORM compliance archive, private networking with CMK, and geo-DR."*

---
