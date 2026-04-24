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

#### What If `V = Tλ` (e.g., 900s)?

- Risk window: If the function hits its timeout, the message can reappear as soon as `V` expires. With `V = Tλ`, that expiry can coincide with the end of the first attempt, so another Lambda (L2/L3) may immediately pick the same message.
- Duplicate pickup: That’s why a short/close `V` causes duplicate processing and message storms under load.
- Safer setting: Keep `V ≥ 6 × Tλ` so the message stays invisible well beyond the first attempt, covering cold start, handler cleanup, and additional retries without being exposed to other consumers.

Retry note:

- “Same consumer or next invocation” means: the retry happens as a new Lambda invocation. It may land on the same worker container (warm) or a different one; either way, SQS should keep the message invisible until that retry is scheduled. A longer `V` ensures only one retry chain handles the message at a time.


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