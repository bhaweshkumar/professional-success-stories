# Problem Statement
I am going to have a webinar tomorrow to cover what all configurations everyone should focus when working with SNS, SQS, Lambda, ECS, cloud watch alarm, logs, in a scenario where they have SQS queues and DLQs, topics to receive dlq failed messages. lambda timeouts, batch processing of messages and its complexities. how to calculate batch size for each lambda instance given time to process a single message and more. 

Here is a **sharp, comprehensive, webinar-ready checklist** covering every nitty-gritty configuration your audience *must* know when working with **SNS → SQS → Lambda**, **DLQs**, **batching**, **timeouts**, **ECS consumers**, **CloudWatch alarms**, and **observability**.

Use this as your **talking blueprint**.

---

# ✅ **AWS Messaging & Compute Webinar — Full Coverage Checklist**

## **1. SNS (Simple Notification Service)**

### **Core Configuration**

* Topic type: Standard vs FIFO — impact on ordering, throughput, deduplication.
* Delivery retries to SQS — retry policy, exponential backoff.
* Message attributes vs body — when to use what.
* Raw message delivery settings for SQS.
* Access policies: Allow only specific producers (least privilege).

### **Operational Nitty-Gritty**

* Fan-out patterns and pitfalls.
* Message filtering using attributes — reduces wasted Lambda/SQS cost.
* Observability: SNS Delivery status logging (success/failure logs).
* Dead-letter delivery to SQS for failed notifications.

---

# ✅ **2. SQS (Main Queues + DLQs)**

## **Queue Type Selection**

* Standard vs FIFO — deciding based on ordering + throughput + duplicate constraints.
* Visibility timeout vs Lambda timeout — correct multiplier (≥ 6× Lambda timeout).

#### Why ≥ 6× Lambda Timeout?

- **Retry headroom**: SQS must keep a message invisible long enough for all potential Lambda retries and cold starts without releasing it to other consumers.
- **Batch processing variability**: Larger batches increase variance; you need cushion for slow items and partial-batch retries.
- **Network/jitter safety**: Account for transient latencies, VPC cold starts, init code, and downstream throttling backoff.

#### Recommended Formula

- Let `Tλ` = Lambda timeout (seconds)
- Let `W` = max batching window (`maximum_batching_window_in_seconds`)
- Let `R` = max retry attempts considered (commonly 2–3 transient retries)
- Let `S` = startup/cold-start safety (5–10 seconds)

Visibility Timeout `V` ≥ `max( 6 × Tλ , R × Tλ + W + S )`

Most teams are safe with `V = 6 × Tλ` for queue triggers.

#### Quick Examples

- Example A: `Tλ=30s`, `W=0`, `R=2`, `S=5s` → `6×30=180s` → set `V=180–240s`.
- Example B: `Tλ=60s`, batching window `W=5s` → `6×60=360s` → set `V≈360–420s`.

#### Pitfalls If V < Tλ (or too close)

- Duplicate processing: Message reappears while function still runs; second instance picks it up.
- Message storms: Many duplicates raise concurrency, cost, and DLQ inflow.
- Poison pill amplification: Partial failures plus early visibility cause repeated retries.

#### Pitfalls If V Is Too Large

- Slow redrive: Failed items stay blocked longer; DLQ detection delayed.
- Operational blind spots: Long invisibility hides stuck consumers; rely on alarms for “not visible” count.

#### Tuning Guidance

- Start with `V=6×Tλ`; verify with CloudWatch metrics: Duration, Errors, Throttles, Not Visible, Oldest Message Age.
- If using `bisect_batch_on_function_error` and `report_batch_item_failures`, increase `V` to accommodate additional handler work.
- Keep `message_retention_period` comfortably above `V` (e.g., days vs minutes) to allow investigation.
- For long-running downstream calls, prefer smaller `Tλ` + chunked batches instead of inflating `V`.

#### FIFO vs Standard Nuances

- FIFO queues with high `parallelization_factor` can still re-deliver if `V` is short; maintain the same `≥6×` rule.
- Standard queues may allow out-of-order duplicates; a short `V` worsens duplication; use idempotency keys.

#### Operational Checklist

- Set alarm on `ApproximateNumberOfMessagesNotVisible` increasing unexpectedly.
- Set alarm on `AgeOfOldestMessage` approaching `message_retention_period`.
- Document `V` rationale alongside Lambda `Tλ`, batch size, and concurrency caps.

#### Simple Explanation with Example

- Think of SQS visibility timeout as a “do not disturb” tag on a message while your Lambda works on it.
- If the tag expires too soon, another Lambda can grab the same message and you get duplicates.

Example:

- Your Lambda timeout is `Tλ = 30s`.
- Sometimes a cold start or a slow downstream call makes a run take close to 30s; occasionally it retries once.
- If visibility timeout were `60s`, two back-to-back attempts (e.g., 25s + 25s) could still let the message become visible in between and be picked up again.
- By setting visibility to `≥ 6 × 30s = 180s`, you give enough room for:
  - One slow attempt (~30–60s),
  - A retry attempt (~30–60s),
  - Extra cushion for cold start/init and network hiccups (~10–20s),
  - Batch variability (one slow item in the batch).

In plain words: make the SQS invisibility window much longer than a single Lambda run, so even with slow runs and a retry, the message stays “reserved” and won’t leak to other consumers.

#### Common Misconception: Sum of per-message times

- Visibility timeout is tied to the **Lambda invocation duration**, not the sum of each message’s processing time.
- If your batch size is 5 and each message is ~30s, you don’t set `V = 30 × 5 = 150s` because messages are processed within one invocation whose total runtime is bounded by `Tλ`.
- You set `V` based on how long the **invocation** can reasonably run (including cold start, init, batch handling, and possible retry), then add cushion.

Correct way to think about it:

- Choose a Lambda timeout `Tλ` that safely covers processing the whole batch.
- Set `Visibility Timeout V ≥ 6 × Tλ` (or use `max(6×Tλ, R×Tλ + W + S)`).
- Ensure your handler either processes messages sequentially or in parallel within that single invocation without exceeding `Tλ`.

Why not “30s × batch_size”?

- Lambda will not exceed `Tλ`; if per-message estimates would push beyond `Tλ`, reduce batch size or increase memory/CPU, rather than stretching visibility based on summed estimates.
- Summing per-message times ignores cold starts, retries, and variability; the `≥6×` rule addresses all of these across the invocation.

Practical tip:

- If the estimated batch runtime approaches `Tλ`, either lower batch size or raise `Tλ`, then re-derive `V` using the `≥6×` guidance.
- Always implement idempotency so duplicated deliveries (which can still happen in Standard SQS) do not cause side effects.

#### Worked Example: Utilize Full 15 Minutes

Given:

- Batch size `B = 10`
- Per-message time `Tₘ = 30s`
- Retries considered `R = 3`
- Startup safety `S = 0s`
- Target Lambda timeout `Tλ = 900s` (15 minutes)

1) Can one invocation process the batch within 900s?

- Sequential handling: one attempt runtime ≈ `B × Tₘ = 10 × 30s = 300s` → fits well under 900s.
- Even with moderate parallelism, ensure total work stays under `Tλ`.

2) Derive Visibility Timeout `V`:

- Use `V ≥ max(6 × Tλ, R × Tλ + W + S)`; with `W=0`, `S=0` → `V ≥ max(5400s, 2700s)` → `V ≥ 5400s` (90 minutes).
- Rationale: Covers a slow attempt and subsequent retries without the message becoming visible to other consumers.

3) Event Source Mapping suggestions:

- Keep `maximum_batching_window_in_seconds (W)` small (e.g., `0–5s`) if latency matters; larger windows reduce cost but add delay.
- Consider `maximum_concurrency` caps to protect downstreams; compute throughput: `Throughput ≈ (B × Concurrency) / Tₘ`.

4) If you truly expect worst-case attempts to approach the full 900s:

- Prefer reducing batch size (e.g., `B=5`) or optimizing per-message time via higher memory/CPU rather than cutting visibility below the `≥6×` rule.
- Maintain idempotency so any Standard SQS redeliveries are safe.

Summary settings for this case:

- `Tλ = 900s`
- `Batch size B = 10` (sequential gives ~300s per attempt)
- `V ≥ 5400s` (90 minutes)
- `W = 0–5s` depending on latency/cost goals
- Alarms: Not Visible count, Oldest Message Age, Lambda Duration/Errors/Throttles

#### Concurrency vs Visibility Timeout (How They Work Together)

- Visibility timeout is per-message isolation: it prevents the **same** message from being picked up by multiple Lambdas at the same time.
- Concurrency is for throughput: many Lambdas should process **different** messages concurrently. You scale concurrency to increase total messages processed, not to reprocess the same one.
- If `V` is short, the message can reappear while the first invocation is still working or retrying → two Lambdas handle the same payload → duplicates and side effects.
- Keep `V` long (≥6× `Tλ`) so retries of a given message occur serially, while other concurrent Lambdas keep working on other messages.

Operational tips:

- Use `maximum_concurrency` on the event source mapping to cap per-queue consumption.
- For FIFO, respect `message group ID`: concurrency happens across groups; messages in the same group are ordered and processed one at a time.
- Always implement idempotency keys so, even with Standard SQS duplicates, your side effects remain safe.

#### Single-Concurrency Scenario (maximum_concurrency = 1)

- With only one concurrent consumer, the queue processes messages strictly one at a time from that mapping’s perspective.
- The ≥6× rule still matters: if `V` expires right after a timeout, the same single consumer will immediately pick the message again, potentially causing rapid reprocessing loops and long backlog churn.
- Longer `V` ensures retries are paced (with backoff) rather than instant re-pick, giving downstreams time to recover and avoiding hot-looping on a poison pill.
- Combine with DLQ policies: set `maxReceiveCount` appropriately so repeated failures move to DLQ instead of looping endlessly.
- Alarms: watch `AgeOfOldestMessage` and DLQ inflow; single concurrency makes backlog growth more visible.

#### Diagram: Concurrency with Per-Message Visibility

```mermaid
sequenceDiagram
  autonumber
  participant SQS as SQS Queue
  participant L1 as Lambda A (invocation 1)
  participant L2 as Lambda B (invocation 2)
  participant L3 as Lambda C (invocation 3)

  Note over SQS: Messages: M1, M2, M3, M4, ...

  SQS->>L1: Deliver M1 (set V for M1)
  SQS->>L2: Deliver M2 (set V for M2)
  SQS->>L3: Deliver M3 (set V for M3)

  par Different messages processed concurrently
    L1->>L1: Process M1 (batch work)
    L2->>L2: Process M2 (batch work)
    L3->>L3: Process M3 (batch work)
  end

  Note over L1: M1 fails near Tλ
  L1-->>SQS: Return M1 (still invisible due to V)
  SQS->>L1: Retry M1 (same consumer or next invocation)

  Note over SQS: V keeps M1 invisible
  SQS-xL2: Prevent M1 delivery to L2 during V
  SQS-xL3: Prevent M1 delivery to L3 during V

  L1->>L1: Retry succeeds for M1
  L1-->>SQS: Delete M1 (ack)

  Note over SQS: Other messages continue flowing to L2/L3
```

Key:
- `V` = Visibility timeout per message; prevents parallel pickup of the same message.
- Concurrency = multiple Lambdas consume different messages at the same time.
- Retries for a single message occur serially while `V` is active.

#### What If `V = Tλ` (e.g., 900s)?

- Risk window: If the function hits its timeout, the message can reappear as soon as `V` expires. With `V = Tλ`, that expiry can coincide with the end of the first attempt, so another Lambda (L2/L3) may immediately pick the same message.
- Duplicate pickup: That’s why a short/close `V` causes duplicate processing and message storms under load.
- Safer setting: Keep `V ≥ 6 × Tλ` so the message stays invisible well beyond the first attempt, covering cold start, handler cleanup, and additional retries without being exposed to other consumers.

Retry note:

- “Same consumer or next invocation” means: the retry happens as a new Lambda invocation. It may land on the same worker container (warm) or a different one; either way, SQS should keep the message invisible until that retry is scheduled. A longer `V` ensures only one retry chain handles the message at a time.



## **Main Queue Configurations**

* `receive_message_wait_time_seconds` — long polling vs cost.

  When to use:
  - Set to `10–20s` to reduce empty receives and costs in low/medium traffic.
  - Use `0–2s` for ultra-low latency needs (accept higher request count/cost).

  How it works:
  - Long polling keeps the receive call open until a message arrives or timeout expires, cutting down on polling churn.

  Diagram:
  ```mermaid
  flowchart LR
    A[Queue Consumer calls ReceiveMessage] -->|Wait up to 20s| B{Message arrives in Queue?}
    B -- Yes --> C[Return messages to Queue Consumer]
    B -- No after 20s --> D[Return empty response to Queue Consumer]
    style A fill:#e3f2fd,stroke:#64b5f6
    style C fill:#c8e6c9,stroke:#81c784
    style D fill:#ffe0b2,stroke:#ffb74d
  ```

* `message_retention_period` — optimizing for troubleshooting vs cost.

  When to use:
  - Set to `3–7 days` in production to allow post‑incident investigation and controlled redrive.
  - Lower (e.g., `1–2 days`) for high‑volume queues where storage cost matters and incidents are rare.

  How it works:
  - Messages not deleted within the retention window expire automatically; longer retention helps audits and DLQ processing.

  Diagram:
  ```mermaid
  timeline
    title Message Lifecycle with Retention
    section Processing
      T0 : Message enqueued
      T1 : Picked by consumer
      T2 : Deleted on success
    section Troubleshooting
      T0..Tn : If not deleted, retained up to N days
      Expire : Auto removal after retention window
  ```

* `delivery_delay` — when delaying processing is useful.

  When to use:
  - Apply `5–300s` delay to smooth bursty producer traffic or give downstreams time to scale up.
  - Use delay for scheduled activation of messages that should not be processed immediately.

  How it works:
  - New messages become visible only after the delay period; existing messages are unaffected.

  Diagram:
  ```mermaid
  sequenceDiagram
    autonumber
    participant P as Producer
    participant Q as SQS (Delay=120s)
    participant C as Consumer
    P->>Q: Send M
    Note over Q: M is delayed (not visible) for 120s
    Q-->>C: After 120s, M becomes visible
    C->>Q: Receive M
    C-->>Q: Delete M
  ```

* `maximum_message_size` considerations.

  When to use:
  - Default limit is 256 KB. For larger payloads, store content in S3 and place a pointer (URL/key) in SQS.
  - Use gzip + base64 to shrink JSON payloads that are near the limit.

  How it works:
  - Oversized messages are rejected; pattern is “S3 object + SQS reference,” with consumer fetching the object.

  Diagram:
  ```mermaid
  flowchart LR
    P[Producer] -->|Large payload| S3[(S3Object)]
    P -->|Pointer key_or_url| Q[SQS]
    C[Consumer] --> Q
    C -->|Fetch by key| S3
    C -->|Process| R[Downstream]
    style S3 fill:#e1bee7,stroke:#ab47bc
    style Q fill:#bbdefb,stroke:#64b5f6
    style C fill:#c5e1a5,stroke:#9ccc65
  ```

## **DLQ Best Practices**

* Set `maxReceiveCount` properly: how to calculate it.
* Understand failure cycle:
  *Message → Main Queue → Consumer fails repeatedly → DLQ*.
* DLQ isolation — separate alarms, dashboards, processors.
* DLQ redrive considerations: throttling risks, poison pill handling.
* Retries setup as = 2

#### Diagram: maxReceiveCount → DLQ Flow

```mermaid
flowchart LR
  subgraph Main[SQS Main Queue]
    M1((Message))
  end
  C[Lambda/ECS Consumer]
  R1[Receive #1 - Original Attempt]
  R2[Receive #2 - First Retry]
  R3[Receive #3 - Second Retry]
  DLQ[(DLQ)]

  M1 --> R1 --> C
  C -- Fail --> M1
  M1 --> R2 --> C
  C -- Fail --> M1
  M1 --> R3 --> C
  C -- Fail --> DLQ

  classDef ok fill:#c8e6c9,stroke:#81c784;
  classDef warn fill:#ffe0b2,stroke:#ffb74d;
  classDef err fill:#ffcdd2,stroke:#e57373;
  class R1 warn;
  class R2 warn;
  class R3 err;
  class DLQ err;
```

Explanation:
- `maxReceiveCount = 3` in this example: after three failed receives, the message is moved to DLQ.
- Each failure increments the receive count; once the threshold is reached, SQS no longer returns the message to the main queue.
- Tune `maxReceiveCount` based on expected transient error recovery window and handler backoff.

Guidance:
- If handler uses exponential backoff, fewer receives (e.g., 3–5) are often enough.
- For slow downstream recovery, allow more receives but cap visibility and add alarms to avoid backlog storms.
- Always triage DLQ with throttled redrive and poison pill detection.

#### What must happen for “three retries done” (maxReceiveCount=3)?

- Redrive policy is configured on the main queue with a DLQ and `maxReceiveCount` set appropriately.
- The consumer fails to delete the message on three separate receives (e.g., throws error, or uses `report_batch_item_failures` to mark the item failed).
- After each failure, visibility timeout expires (or the invocation ends) and the message becomes visible again, gets received again, and the receive count increments.
- ReceiveCount semantics: it includes the initial pickup. So “3 retries” means 1 initial receive + 3 more = 4 total receives.
- Therefore, set `maxReceiveCount = 4` if you want up to 3 retries before DLQ.

Monitoring cues:
- CloudWatch “ReceiveMessage” count increases alongside errors; DLQ message count > 0 indicates threshold reached.
- Track per-message attempts via logs (message ID) to confirm 3 failed receives before DLQ.

## **Message Size & Compression**

* Use gzip + base64 for large messages to avoid hitting 256 KB limit.

---

# ✅ **3. Lambda Consumers**

## **Core Configurations**

* Timeout selection based on:
  `message_processing_time × batch_size × safety_factor`
* Memory settings and CPU allocation effect.
* Reserved concurrency to protect downstream systems.
* Provisioned concurrency for predictable workloads.

## **Batch Size Calculation (Most Requested Section)**

### Inputs required:

* Avg processing time per message (Tₘ)
* Lambda timeout (Tₗ)
* Safety margin (M = 10–20%)
* Formula:
  **Batch Size ≤ (Tₗ × (1 – M)) / Tₘ**

### Example:

* Message takes 200ms
* Lambda timeout 30s
  → 30 × 0.8 = 24
  → 24 / 0.2 = **120 messages max**

### Also cover:

* Partial batch failures — when only subset is retried.
* SQS report of batch item failures.
* Impact of high batch size on:

  * cold starts
  * memory usage
  * retry volume
  * DLQ overflow risk

### Diagram 1: Batch Size Calculation (Worked Example)

**Safety Margin (M)**: 10–20% of Lambda timeout — buffer to ensure handler completes before timeout kills it.

```mermaid
flowchart LR
  Tm[Tm = 30s<br/>per message time]
  Tl[Tl = 900s<br/>Lambda timeout]
  M[M = 0.2<br/>Safety margin 20%]
  
  Step1[Usable Time<br/>= Tl * 1 minus M<br/>= 900 * 0.8<br/>= 720s]
  Step2[Batch Size<br/>= Usable Time / Tm<br/>= 720 / 30<br/>= 24 messages]

  Tl -- multiply --> Step1
  M  -- subtract from 1 --> Step1
  Step1 -- divide by Tm --> Step2
  Tm -- used in division --> Step2

  classDef input fill:#e3f2fd,stroke:#64b5f6;
  classDef calc fill:#fff9c4,stroke:#fbc02d;
  classDef result fill:#c8e6c9,stroke:#81c784;
  
  class Tm,Tl,M input;
  class Step1 calc;
  class Step2 result;
```

**Result**: With 30s per message and 900s timeout (20% safety margin), you can safely batch up to **24 messages**.

---

### How to Determine Average Processing Time per Message (Tₘ)

#### Method 1: CloudWatch Logs Insights Query

Run this query against your Lambda function's log group to extract per-message timing:

```
fields @timestamp, @message
| filter @message like /processing message/
| parse @message "processing message * took *ms" as messageId, durationMs
| stats avg(durationMs) as avgMs, percentile(durationMs, 50) as p50, percentile(durationMs, 95) as p95
```

**Prerequisites**:
- Your Lambda handler must log per-message duration, e.g.,
  ```python
  logger.info(f"processing message {msg_id} took {elapsed_ms}ms")
  ```

**Interpretation**:
- Use `p95` (95th percentile) as `Tₘ` for safety, rather than `avgMs`.
- `p50` gives median; `p95` accounts for slow outliers.

#### Method 2: CloudWatch Metrics Math (Lambda Duration ÷ Batch Size)

- Publish custom metrics from your handler:
  ```python
  cloudwatch.put_metric_data(
    Namespace='SQS/Lambda',
    MetricData=[{
      'MetricName': 'MessagesProcessed',
      'Value': len(batch),
      'Unit': 'Count'
    }]
  )
  ```
- In CloudWatch, create a metric math expression:
  ```
  m1 = Lambda Duration (ms)
  m2 = MessagesProcessed (count)
  Tₘ = m1 / m2
  ```
- Graph `Tₘ` over time and use `p95` or `max` statistic.

#### Method 3: X-Ray Subsegments

- Wrap per-message processing in X-Ray subsegments:
  ```python
  subsegment = xray_recorder.begin_subsegment('process_message')
  # ... process message ...
  xray_recorder.end_subsegment()
  ```
- Query X-Ray traces to aggregate subsegment durations and compute percentiles.

#### Recommended Approach

- Start with Method 2 (custom metrics) for ongoing monitoring.
- Use Method 1 (Logs Insights) for ad-hoc analysis and debugging.
- Use `p95` or `p99` of per-message time as `Tₘ` to handle variability and avoid timeout risk.

---

### Diagram 2: Timeout Interaction

```mermaid
sequenceDiagram
  autonumber
  participant ESM as EventSourceMapping
  participant L as Lambda
  participant SQS as SQS

  SQS->>ESM: Deliver batch
  ESM->>L: Invoke with batch
  Note over L: Work must finish before Tl
  alt Completes within Tl
    L-->>SQS: Delete messages
  else Exceeds Tl
    L-->>SQS: No delete (timeout)
    Note over SQS: Messages remain/increase receive count
  end
```

### Diagram 3: Failure Handling

```mermaid
flowchart LR
  L[Lambda Invocation]
  PF[Partial failures]
  RBF[report_batch_item_failures]
  BB[bisect_batch_on_function_error]
  ESM[Event Source Mapping]
  DLQ[(DLQ)]

  L -->|10 items failed out of 30 batch| PF
  PF --> RBF
  PF --> BB
  RBF -->|Retry 10 failed items only| ESM
  BB  -->|Split batch and retry| ESM
  PF -->|ReceiveCount >= maxReceiveCount| DLQ

  classDef warn fill:#ffe0b2,stroke:#ffb74d;
  classDef err fill:#ffcdd2,stroke:#e57373;
  class PF warn;
  class DLQ err;
```

Notes:
- Pick `Batch Size` so processing completes within `Tl` with margin `M`.
- Use `report_batch_item_failures` to retry only failed messages.
- Enable `bisect_batch_on_function_error` to isolate poison pills.
- Watch memory and duration; high batch sizes can raise cold starts, memory use, retry volume, and DLQ inflow.

## **Lambda Event Source Mapping Specific Settings**

* `maximum_batching_window_in_seconds` — batch accumulation delay.
* `parallelization_factor` — parallelism per shard (FIFO only).
* `maximum_concurrency` — cap Lambda scaling for consuming queues.
* `bisect_batch_on_function_error` — binary search for poison pills.
* `report_batch_item_failures` — fine-grained message retries.

---

# ✅ **4. ECS Consumers (If using ECS instead of Lambda)**

### **Scaling Considerations**

* ECS Service auto-scaling based on SQS ApproximateNumberOfMessages.
* Container CPU & memory shaping for message throughput.
* Horizontal scaling vs vertical scaling based on message complexity.

### **Operational Concerns**

* Long polling handling within containers.
* Graceful shutdown to avoid message loss.
* Idempotency handling — always required.

### **ECS + SQS Pitfalls**

* Over-consuming causing DB throttling.
* Under-consuming causing backlog explosions.

---

# ✅ **5. CloudWatch Alarms (Critical for Production)**

## **For SQS**

* Queue length (ApproximateNumberOfMessagesVisible)
* Age of oldest message — backlog indication
* Number of messages not visible — stuck consumers
* DLQ message count > 0

## **For Lambda**

* Concurrency utilization
* Throttles
* Errors & Error percentage
* Duration (run time increasing → scaling or performance issues)
* Iterator Age (for stream/queue sources)

## **For ECS**

* CPU/memory high
* Task count drifting from desired count

---

# ✅ **6. CloudWatch Logs & Observability Setup**

## **Lambda Logs**

* Enable structured JSON logging
* Capture:

  * Message IDs
  * Retry count
  * Processing time per message
  * Batch metrics

## **SQS Monitoring Dashboards**

* Queue depth over time
* DLQ inflow rate
* Success vs failure patterns

## **Tracing**

* Use X-Ray or OpenTelemetry for:

  * End-to-end tracing (SNS → SQS → Lambda/ECS → downstream)
  * Identifying hotspots

---

# ✅ **7. Failure Handling Patterns**

## **Poison Pill Messages**

* Detect via repeated failures.
* Use `bisect_batch_on_function_error` to isolate.
* Move to DLQ → manual or automated processing.

## **Redrive Best Practices**

* Throttle redrive to avoid reintroducing traffic spikes.
* Validate messages before reprocessing.
* Consider temporary sandbox queue for triage.

---

# ✅ **8. Throughput & Scaling Math**

## **Lambda SQS Throughput Formula**

Throughput = `(Batch Size × Concurrency) / Avg Processing Time`

### You should teach:

* How to calculate how many Lambda instances are needed.
* How batch size amplifies throughput.
* How visibility timeout forces retry delays.

## **SQS Producer Throughput**

* SNS → SQS fan-out rate.
* Producer throttling rules.
* FIFO throughput limits (300 msg/s per API action).

---

# ✅ **9. Performance & Load Testing**

## **Why Load Test Your SNS → SQS → Lambda Flow**

- Validate batch size, timeout, and visibility timeout configurations under real load.
- Identify bottlenecks (consumer throttling, downstream DB limits, memory exhaustion).
- Establish baseline performance metrics for capacity planning and incident response.

## **Load Testing Setup Criteria**

### **1. Define Test Scenarios**

| Scenario | Goal | Message Rate | Batch Size | Concurrency | Duration |
|----------|------|--------------|------------|-------------|----------|
| Baseline | Verify steady-state | 100 msg/s | 10 | 5 | 10 min |
| Peak Load | Simulate daily peak | 500 msg/s | 20 | 20 | 5 min |
| Spike | Test burst handling | 2000 msg/s | 10 | 50 | 2 min |
| Soak | Detect memory leaks | 200 msg/s | 10 | 10 | 60 min |
| Failure | Poison pill + retries | 50 msg/s (10% bad) | 10 | 5 | 10 min |

### **2. Component-Level Load Tests**

#### **SNS → SQS (Producer Flow)**

- **Tool**: `aws sns publish` in loop or custom producer script.
- **Metrics to capture**:
  - SNS `NumberOfMessagesPublished`
  - SNS `NumberOfNotificationsFailed`
  - SQS `NumberOfMessagesSent`
  - End-to-end latency (publish → visible in queue)
- **Target**: Confirm fan-out rate matches expected throughput; no delivery failures.

#### **SQS → Lambda (Consumer Flow)**

- **Tool**: Load SQS queue with pre-generated messages; monitor Lambda.
- **Metrics to capture**:
  - Lambda `Invocations`, `Duration`, `Errors`, `Throttles`, `ConcurrentExecutions`
  - SQS `ApproximateNumberOfMessagesVisible`, `ApproximateAgeOfOldestMessage`, `ApproximateNumberOfMessagesNotVisible`
  - DLQ message count
- **Target**: Verify batch processing stays under timeout; no unexpected DLQ inflow.

#### **Lambda → Downstream (e.g., DB, API)**

- **Tool**: Invoke Lambda with synthetic batches; track downstream calls.
- **Metrics to capture**:
  - Downstream latency (p50, p95, p99)
  - Error rates (4xx, 5xx)
  - Connection pool exhaustion, throttling
- **Target**: Ensure downstream can handle `(Batch Size × Concurrency)` write rate.

### **3. Establish Performance Baselines**

Run baseline scenario (100 msg/s, 10 min) and record:

| Metric | Target | Baseline Value |
|--------|--------|----------------|
| End-to-end latency (p95) | < 5s | _____ |
| Lambda duration (p95) | < 80% of timeout | _____ |
| Lambda error rate | < 1% | _____ |
| SQS queue depth (max) | < 1000 | _____ |
| DLQ message count | 0 | _____ |
| Downstream latency (p95) | < 500ms | _____ |

### **4. Ramp-Up Strategy**

- Start at 10% of target load; verify metrics stable.
- Increase by 25% every 5 minutes until target or failure.
- Monitor alarms continuously; stop if error rate exceeds threshold.

### **5. Key Observations During Load Test**

- **Cold starts**: First few invocations show higher duration; track init time separately.
- **Memory growth**: Watch Lambda max memory used; adjust if approaching limit.
- **Visibility timeout races**: If `ApproximateNumberOfMessagesNotVisible` spikes with errors, increase `V`.
- **Throttling**: Lambda throttles indicate concurrency cap hit; raise reserved concurrency or optimize handler.
- **DLQ inflow**: Non-zero DLQ during normal load means poison pills or transient errors; investigate logs.

### **6. Tools for Load Testing**

- **SNS/SQS producers**: Custom scripts using AWS SDK (Python `boto3`, Node `aws-sdk`).
- **Artillery** or **Locust**: HTTP-based load for API Gateway → SNS triggers.
- **AWS Lambda Powertools**: Built-in tracing and metrics for observability.
- **CloudWatch Dashboards**: Real-time monitoring during test.
- **X-Ray**: Trace end-to-end latency and identify slow subsegments.

### **7. Post-Test Analysis Checklist**

- [ ] Review CloudWatch Logs Insights for errors and slow messages.
- [ ] Compare p95/p99 latencies against baselines; flag regressions.
- [ ] Check DLQ for any unexpected messages; analyze message IDs.
- [ ] Validate alarms fired correctly (if thresholds breached).
- [ ] Document findings: bottlenecks, configuration changes, next steps.

### **8. Continuous Performance Testing**

- **Pre-deployment**: Run smoke test (10% load, 2 min) in staging.
- **Post-deployment**: Run baseline test in production; compare to historical baselines.
- **Scheduled**: Weekly soak tests to catch slow memory leaks or drift.

---

# ✅ **10. Cost Optimization Gotchas**

## **Lambda**

* High batch window reduces cost but increases latency.
* CPU-bound workloads = increase memory for speed.

## **SQS**

* Free tier = 1M requests but includes receive calls.
* Long polling reduces cost dramatically.

## **SNS**

* High fan-out → increased SQS costs.

## **CloudWatch Logs**

* Use log retention policies (7/14/30 days).

---

# ✅ **10. Architecture Patterns & Anti-Patterns**

### **Good Patterns**

* Dead-letter isolation
* Message filtering at SNS
* Fine-grained message retries
* Idempotent consumers
* Controlled concurrency using reserved concurrency

### **Anti-Patterns**

* Setting visibility timeout < Lambda timeout
* Large batch sizes with slow message processing
* No DLQ or DLQ with no alarms
* Redrive everything without triage
* Lambda with unbounded concurrency downstreaming to DB

---

# ✅ **11. Live Demo Topics (If you want to include)**

* Publish failing & successful messages.
* Watch them move from:
  SNS → SQS → Lambda → DLQ.
* Turn on `report_batch_item_failures` and show partial retry.
* Change batch size live and show impact.
* Show CloudWatch alarms triggering on DLQ messages.

---

# ✅ **12. Final Takeaways for Audience**

* **Tune SQS + Lambda as a system**, not individual services.
* **Batch size + timeout** are the two most important levers.
* **DLQ alarms must exist**, otherwise errors hide silently.
* **Visibility timeout mistakes cause message storms.**
* **Always test failure handling**, not just success flows.

---

If you want, I can now create:

✅ A **slide deck outline (15–20 slides)**
✅ A **one-page cheat sheet** for attendees
✅ A **live demo script**
✅ A **diagram (Mermaid/PlantUML)** of full architecture

Just tell me what you need!
