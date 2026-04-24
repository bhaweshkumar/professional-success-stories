---
marp: true
theme: default
paginate: true
---

# AWS Messaging & Compute
## SNS, SQS, Lambda Best Practices

**Configuration Deep Dive for Production**

---

# Agenda

1. **SQS Visibility Timeout** — The 6× Rule
2. **Batch Size Calculation** — Formula & Example
3. **DLQ & Retry Strategy** — maxReceiveCount
4. **Queue Configuration** — Long Polling, Retention, Delays
5. **Failure Handling** — Partial Batches & Poison Pills
6. **Performance Testing** — Load Test Setup
7. **Key Takeaways**

---
# Lambda Timeout Constraints

**Hard Limits:**
- **Maximum Lambda timeout: 15 minutes (900 seconds)**
- Cannot be increased beyond this limit
- Applies to all Lambda functions regardless of region or account

**If 15 min isn't enough:**
1. **Step Functions** — orchestrate multiple Lambda invocations (up to 1 year)
2. **ECS/Fargate** — for long-running processes (hours/days)
3. **Batch jobs** — AWS Batch for compute-intensive workloads
4. **Break into smaller chunks** — process in stages, store intermediate state in S3/DynamoDB

**For SQS → Lambda:**
- Most message processing should complete in seconds to low minutes
- If approaching 15 min, consider architectural changes
- Visibility timeout can be up to **12 hours** (43,200 seconds)

---

# The Critical Rule: Visibility Timeout ≥ 6× Lambda Timeout

```mermaid
sequenceDiagram
  autonumber
  participant SQS as SQS Queue
  participant L1 as Lambda A
  participant L2 as Lambda B

  SQS->>L1: Deliver M1 (V starts)
  SQS->>L2: Deliver M2
  
  Note over L1: M1 fails near Tλ
  L1-->>SQS: Return M1 (still invisible)
  
  Note over SQS: V keeps M1 invisible
  SQS-xL2: Blocked from picking M1
  
  SQS->>L1: Retry M1
  L1->>L1: Success
  L1-->>SQS: Delete M1
```

**Why 6×?** Covers retries + cold starts + jitter without duplicate pickup.

---

# Visibility Timeout Formula

```
V ≥ max(6 × Tλ, R × Tλ + W + S)
```

**Where:**
- `Tλ` = Lambda timeout (seconds) — **max 900s (15 min)**
- `R` = Max retry attempts (2–3)
- `W` = Batching window (0–5s)
- `S` = Startup safety (5–10s)

**Example:** 
- Lambda timeout = 900s (15 min, max allowed)
- `V ≥ 6 × 900 = 5400s` (90 minutes)

---

# What Happens if V = Tλ? ⚠️

```mermaid
sequenceDiagram
  participant SQS
  participant L1 as Lambda Instance 1
  participant L2 as Lambda Instance 2
  
  SQS->>L1: M1 (V=900s, Tλ=900s)
  Note over L1: Processing M1
  Note over L1: Times out at 900s (fails)
  L1--xSQS: Lambda killed, no delete
  Note over SQS: V expires at 900s
  Note over SQS: M1 visible immediately
  SQS->>L2: M1 picked up instantly (no backoff)
  Note over L2: Processing M1 attempt #2
  Note over L2: Same issue, times out at 900s
  L2--xSQS: Lambda killed, no delete
  Note over SQS: Rapid retry loop continues
  SQS->>L1: M1 picked again (attempt #3)
  Note over L1,L2: HOT LOOP - NO BREATHING ROOM
```

**Why This Breaks:**
- `V = Tλ = 900s`: Message becomes visible the instant Lambda times out
- No gap for backoff, jitter, or cold start delays
- Message immediately picked up by any available Lambda (could be new instance or same warm container)
- Rapid retry loop: fail → visible → retry → fail → visible...
- **ReceiveCount increments fast** → hits maxReceiveCount quickly → DLQ

**Real Problem:**
- Not "duplicate processing by same instance"
- **Zero retry spacing** → tight loop exhausts retries in minutes instead of hours
- No time for transient issues (downstream recovery, network blips) to resolve
- Wastes Lambda invocations on doomed retries

---

# Concurrency vs Visibility Timeout

```mermaid
flowchart LR
  Q[SQS Queue<br/>Messages: M1, M2, M3]
  L1[Lambda 1<br/>Processing M1]
  L2[Lambda 2<br/>Processing M2]
  L3[Lambda 3<br/>Processing M3]
  
  Q -- V protects M1 --> L1
  Q -- V protects M2 --> L2
  Q -- V protects M3 --> L3
  
  Note[Visibility timeout = per-message isolation<br/>Concurrency = throughput across different messages]
  
  style Q fill:#bbdefb
  style L1 fill:#c8e6c9
  style L2 fill:#c8e6c9
  style L3 fill:#c8e6c9
  style Note fill:#fff9c4
```

**Key:** Long V doesn't block other messages; it isolates retry chains.

---

# Batch Size Calculation

```mermaid
flowchart LR
  Tm[Tm = 30s<br/>per message]
  Tl[Tl = 900s<br/>Lambda timeout]
  M[M = 0.2<br/>20% safety margin]
  
  Step1[Usable Time<br/>900 × 0.8<br/>= 720s]
  Step2[Batch Size<br/>720 ÷ 30<br/>= 24 messages]

  Tl --> Step1
  M --> Step1
  Step1 --> Step2
  Tm --> Step2

  classDef input fill:#e3f2fd,stroke:#64b5f6;
  classDef calc fill:#fff9c4,stroke:#fbc02d;
  classDef result fill:#c8e6c9,stroke:#81c784;
  
  class Tm,Tl,M input;
  class Step1 calc;
  class Step2 result;
```

**Formula:** `Batch Size ≤ (Tl × (1 - M)) / Tm`

---

# Understanding Percentiles vs Average

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2E86AB, #A23B72, #F18F01"
---
xychart-beta
  title "10 Messages Processing Times (Real Traffic)"
  x-axis "Message Number" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
  y-axis "Processing Time (seconds)" 0 --> 35
  line "Actual Times" [5, 3, 4, 6, 28, 4, 7, 5, 6, 4]
  line "Average (7.2s)" [7.2, 7.2, 7.2, 7.2, 7.2, 7.2, 7.2, 7.2, 7.2, 7.2]
  line "p95 (7s)" [7, 7, 7, 7, 7, 7, 7, 7, 7, 7]
  line "p99 (28s)" [28, 28, 28, 28, 28, 28, 28, 28, 28, 28]
```

**10 Messages:** 3s, 4s, 4s, 4s, 5s, 5s, 6s, 6s, 7s, **28s** (1 outlier)

**Average = 7.2s** — Skewed by 28s outlier!
- ❌ Most messages (90%) finish in 3-7s, but avg says 7.2s
- ❌ Batch size calc: (900s × 0.8) / 7.2s = 100 messages ❌ Too many!

**p95 = 7s** — 95% of messages complete below this (9 out of 10)
- ✅ Reflects typical behavior (3-7s range)
- ✅ Batch size calc: (900s × 0.8) / 7s = 102 messages ✅ Accurate

**p99 = 28s** — Catches the slowest 1% (1 out of 10 here)
- ⚠️ Use for max timeout or DLQ investigation, not batch sizing

**Why p95 for Tm?** Prevents over-provisioning and batch size errors from outliers.

---

# How to Get Avg Message Time (Tm)?

### CloudWatch Logs Insights Query

```sql
fields @timestamp, @message
| filter @message like /processing message/
| parse @message "processing message * took *ms" as messageId, durationMs
| stats avg(durationMs) as avgMs, 
        percentile(durationMs, 95) as p95,
        percentile(durationMs, 99) as p99
```

### Custom CloudWatch Metrics

```python
cloudwatch.put_metric_data(
  Namespace='SQS/Lambda',
  MetricData=[{
    'MetricName': 'MessagesProcessed',
    'Value': len(batch)
  }]
)
# Metric Math: Lambda Duration / MessagesProcessed
```

**Use p95 or p99, not average!**

---

# DLQ & maxReceiveCount

```mermaid
flowchart LR
  M1((Message))
  C[Consumer]
  R1[Receive #1<br/>Original]
  R2[Receive #2<br/>Retry 1]
  R3[Receive #3<br/>Retry 2]
  DLQ[(DLQ)]

  M1 --> R1 --> C
  C -- Fail --> M1
  M1 --> R2 --> C
  C -- Fail --> M1
  M1 --> R3 --> C
  C -- Fail --> DLQ

  classDef warn fill:#ffe0b2,stroke:#ffb74d;
  classDef err fill:#ffcdd2,stroke:#e57373;
  class R1,R2 warn;
  class R3,DLQ err;
```

**For 3 retries:** Set `maxReceiveCount = 4` (1 initial + 3 retries).

---

# Queue Configuration Essentials

| Setting | Recommended | Why |
|---------|-------------|-----|
| `receive_message_wait_time_seconds` | 10–20s | Long polling reduces cost |
| `message_retention_period` | 3–7 days | Post-incident investigation |
| `delivery_delay` | 0–300s | Smooth bursty traffic |
| `maximum_message_size` | 256 KB | Use S3 pointer for larger |

### Long Polling Benefit

```mermaid
flowchart LR
  C[Consumer] -->|Wait 20s| Q{Message?}
  Q -- Yes --> R[Return message]
  Q -- No --> E[Empty response]
  
  style C fill:#e3f2fd
  style R fill:#c8e6c9
  style E fill:#ffe0b2
```

Reduces empty receives by ~90%.

---

# Failure Handling Flow (Explained)

```mermaid
flowchart LR
  L[Lambda<br/>30 items in batch]
  PF[10 items failed]
  RBF[report_batch_item_failures<br/>Return failed IDs]
  BB[bisect_batch_on_function_error<br/>Split batch on crash]
  ESM[Event Source Mapping<br/>Retry logic]
  DLQ[(DLQ<br/>After maxReceiveCount)]

  L --> PF
  PF --> RBF
  PF --> BB
  RBF -->|Retry 10 failed only| ESM
  BB -->|Split & retry smaller batches| ESM
  PF -->|ReceiveCount ≥ 4| DLQ

  classDef warn fill:#ffe0b2;
  classDef err fill:#ffcdd2;
  class PF warn;
  class DLQ err;
```

**Config:** Enable RBF + BB in ESM; set DLQ on source queue with `maxReceiveCount = 4`

---

## Lambda Event Source Mapping Settings

| Setting | Purpose | Value |
|---------|---------|-------|
| `batch_size` | Messages per invocation | Calc: (Tl × 0.8) / Tm |
| `maximum_batching_window_in_seconds` | Accumulation delay | 0–5s (latency) or 10–30s (cost) |
| `maximum_concurrency` | Cap Lambda scaling | Set to protect downstream |
| `bisect_batch_on_function_error` | Poison pill isolation | `true` |
| `report_batch_item_failures` | Partial retry | `true` |

---

### 1. Event Source Mapping (ESM)
**What:** The "bridge" connecting SQS queue to Lambda function
**Where:** AWS Console → Lambda → Function → Triggers → SQS

```yaml
# Terraform example
resource "aws_lambda_event_source_mapping" "sqs_trigger" {
  event_source_arn = aws_sqs_queue.my_queue.arn
  function_name    = aws_lambda_function.processor.arn
  batch_size       = 10
  enabled          = true
  
  function_response_types            = ["ReportBatchItemFailures"]  # ← RBF
  bisect_batch_on_function_error     = true                         # ← BB
}
```

---

### 2(a). report_batch_item_failures (RBF)
**What:** Tells Lambda to return partial failures instead of all-or-nothing
**Why:** If 1 out of 10 messages fails, only retry that 1 (not all 10)

**Lambda must return:**
```python
return {
  "batchItemFailures": [
    {"itemIdentifier": message['messageId']}  # Failed message ID
  ]
}
```

**Config:** Set `function_response_types = ["ReportBatchItemFailures"]` in ESM

**Important:** Only the **10 failed messages return to queue** (not mixed into new batch)

---

### 2(b). RBF Retry Behavior: Separate Batch

```mermaid
sequenceDiagram
  participant SQS
  participant Lambda
  
  SQS->>Lambda: Batch 1: M1-M30 (30 messages)
  Note over Lambda: Process batch
  Note over Lambda: M5, M12, M23 fail (3 failures)
  Lambda->>SQS: Return batchItemFailures: [M5, M12, M23]
  
  Note over SQS: M1-M4, M6-M11, M13-M22, M24-M30<br/>deleted (27 successful)
  Note over SQS: M5, M12, M23 return to queue<br/>(visibility timeout restarts)
  
  SQS->>Lambda: Batch 2: M31-M60 (30 NEW messages)
  Note over Lambda: Processing new batch
  
  Note over SQS: After visibility timeout
  SQS->>Lambda: Batch 3: M5, M12, M23 (3 RETRY messages)
  Note over Lambda: Retry failed messages separately
```

**Key:** Failed messages retry **separately**, not mixed with new messages.

---

### 3. bisect_batch_on_function_error (BB)
**What:** Auto-split batches when Lambda crashes/times out
**Why:** Isolate poison pill messages (1 bad message shouldn't block 9 good ones)

**How it works:**
- Batch of 10 fails → ESM splits into 2 batches of 5
- If one batch of 5 still fails → split into 2 batches of 2-3
- Continues until bad message isolated or batch size = 1

**Config:** Set `bisect_batch_on_function_error = true` in Event Source Mapping

---

### 4. Dead Letter Queue (DLQ)
**What:** Separate SQS queue for messages that exceed `maxReceiveCount`
**Why:** Isolate poison pills for investigation without blocking main queue

**Setup:**
1. Create separate SQS queue: `my-queue-dlq`
2. Set DLQ on **source queue** (not Lambda):

```yaml
# Terraform example
resource "aws_sqs_queue" "dlq" {
  name = "my-queue-dlq"
}

resource "aws_sqs_queue" "main" {
  name = "my-queue"
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq.arn
    maxReceiveCount     = 4  # 1 original + 3 retries
  })
}
```

---

# Performance Testing Strategy

### Test Scenarios

| Scenario | Message Rate | Batch Size | Concurrency | Duration | **Goal** |
|----------|--------------|------------|-------------|----------|----------|
| **Baseline** | 100 msg/s | 10 | 5 | 10 min | Normal operations benchmark |
| **Peak Load** | 500 msg/s | 20 | 25 | 5 min | Business hour peak capacity |
| **Spike** | 2000 msg/s | 10 | 100 | 2 min | Traffic burst (campaign/event) |
| **Soak** | 200 msg/s | 10 | 10 | 60 min | Memory leaks, connection exhaustion |
| **Failure** | 50 msg/s (10% bad) | 10 | 5 | 10 min | DLQ flow, partial retry behavior |

---

## Why These Test Parameters?

### 1. Baseline (100 msg/s, Concurrency=5)
- **Establishes:** Normal steady-state performance metrics (p95 latency, Lambda duration, queue depth)
- **Why Low Concurrency?** Represents typical off-peak traffic; validates single Lambda can handle 20 msg/s (100/5)

### 2. Peak Load (500 msg/s, Concurrency=25, Batch=20)
- **Establishes:** System capacity during business hours (5× baseline)
- **Why Higher Concurrency?** 5× baseline (5 → 25); each Lambda still processes 20 msg/s (500/25)
- **Why Larger Batch?** Reduces Lambda invocations (2× batch size), tests batch processing limits

### 3. Spike (2000 msg/s, Concurrency=100, Batch=10)
- **Establishes:** Burst resilience (marketing campaign, breaking news)
- **Why Max Concurrency?** 20× baseline (5 → 100); each Lambda processes 20 msg/s (2000/100)
- **Why Small Batch?** Keep batch=10 same as baseline for consistent per-batch processing time
- **Why Short Duration?** Spikes are temporary; validate quick scale-up/scale-down
- **Note:** Requires Lambda reserved concurrency ≥100 or account limit check

---

## Why These Test Parameters? (2)

### 4. Soak (200 msg/s, Concurrency=10, 60 min)
- **Establishes:** Resource stability over time
- **Why Long Duration?** Detects memory leaks, connection pool exhaustion, gradual performance degradation
- **Why Moderate Load?** Sustained above-baseline traffic (not peak) to stress system continuously
- **What to Watch:** Memory growth, DB connection leaks, downstream API rate limits

### 5. Failure (50 msg/s with 10% bad, Concurrency=5)
- **Establishes:** Error handling, DLQ flow, partial retry correctness
- **Why Low Throughput?** Focus on failure behavior, not throughput
- **Why 10% Bad Messages?** Validates `report_batch_item_failures` isolates poison pills
- **What to Watch:** DLQ message count, ReceiveCount increments, bisect behavior

---

# Concurrency Logic Explained

```mermaid
flowchart TD
  Baseline[Baseline: 5 instances<br/>100 msg/s ÷ 5 = 20 msg/s per Lambda]
  Peak[Peak: 25 instances<br/>500 msg/s ÷ 25 = 20 msg/s per Lambda]
  Spike[Spike: 100 instances<br/>2000 msg/s ÷ 100 = 20 msg/s per Lambda]
  
  Baseline --> Note1[Each Lambda: 20 msg/s ÷ 10 batch = 2 batches/s]
  Peak --> Note2[Each Lambda: 20 msg/s ÷ 20 batch = 1 batch/s]
  Spike --> Note3[Each Lambda: 20 msg/s ÷ 10 batch = 2 batches/s]
  
  Note1 --> Insight1[Normal load, normal batch]
  Note2 --> Insight2[Same load, larger batches → fewer invocations]
  Note3 --> Insight3[Same per-Lambda load but 20× total throughput]
  
  style Baseline fill:#c8e6c9
  style Peak fill:#ffe0b2
  style Spike fill:#ffcdd2
```

**Key:** Concurrency scales proportionally (5→25→100) to maintain **constant 20 msg/s per Lambda**.

---

# Performance Baselines to Capture

| Metric | Target | Your Baseline |
|--------|--------|---------------|
| End-to-end latency (p95) | < 5s | _____ |
| Lambda duration (p95) | < 80% of timeout | _____ |
| Lambda error rate | < 1% | _____ |
| SQS queue depth (max) | < 1000 | _____ |
| DLQ message count | 0 | _____ |
| Downstream latency (p95) | < 500ms | _____ |

### Key Observations
- Cold starts spike on first invocations
- Memory growth over time (soak test)
- Visibility timeout races under error load

---

# CloudWatch Alarms — Must Have

### SQS Alarms
- `ApproximateNumberOfMessagesVisible` > threshold
- `AgeOfOldestMessage` approaching retention
- `ApproximateNumberOfMessagesNotVisible` unexpected spike
- **DLQ message count > 0**

### Lambda Alarms
- Concurrency utilization > 80%
- Throttles > 0
- Error percentage > 1%
- Duration approaching timeout

---

# Idempotency: Why & How

**Why Needed?**
- Standard SQS provides **at-least-once delivery** (can deliver duplicates)
- Visibility timeout races, network retries, Lambda retries can cause reprocessing
- **Without idempotency:** Duplicate charges, double inventory deduction, repeated emails

**Where to Implement?**
1. **Before external side effects** (DB writes, API calls, payments)
2. **At message processing entry point** (Lambda handler start)

---

# Idempotency Strategies

### 1. Idempotency Key in Database
**Pattern:** Store unique message ID before processing

```python
import boto3
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('IdempotencyStore')

def process_message(message):
    message_id = message['messageId']
    
    # Check if already processed
    response = table.get_item(Key={'MessageId': message_id})
    if 'Item' in response:
        print(f"Duplicate: {message_id} already processed")
        return  # Skip processing
    
    # Store idempotency key with TTL (e.g., 7 days)
    table.put_item(Item={
        'MessageId': message_id,
        'ProcessedAt': int(time.time()),
        'TTL': int(time.time()) + 604800  # 7 days
    })
    
    # Process message (DB write, API call, etc.)
    process_business_logic(message)
```

**Where:** DynamoDB table with `MessageId` as partition key + TTL enabled

---

# Idempotency Strategies (2)

### 2. Conditional Writes (Database-Level)
**Pattern:** Use database constraints to prevent duplicates

```python
# PostgreSQL example with unique constraint
def process_order(order_id, amount):
    try:
        cursor.execute("""
            INSERT INTO orders (order_id, amount, status, created_at)
            VALUES (%s, %s, 'processed', NOW())
        """, (order_id, amount))
        conn.commit()
    except psycopg2.IntegrityError:
        # Duplicate order_id - already processed
        print(f"Duplicate order: {order_id}")
        conn.rollback()
        return  # Idempotent - no double processing
```

**Where:** Database table with `UNIQUE` constraint on business key (order_id, transaction_id, etc.)

---

# Idempotency Strategies (3)

### 3. AWS Lambda Powertools Idempotency
**Pattern:** Built-in decorator with DynamoDB persistence

```python
from aws_lambda_powertools.utilities.idempotency import (
    IdempotencyConfig, DynamoDBPersistenceLayer, idempotent
)

persistence_layer = DynamoDBPersistenceLayer(table_name="IdempotencyTable")
config = IdempotencyConfig(expires_after_seconds=3600)  # 1 hour TTL

@idempotent(config=config, persistence_store=persistence_layer)
def process_payment(payment_data):
    # This function runs only once per unique payment_data
    charge_customer(payment_data['customer_id'], payment_data['amount'])
    send_receipt(payment_data['email'])
    return {"status": "success"}

def lambda_handler(event, context):
    for record in event['Records']:
        message = json.loads(record['body'])
        process_payment(message)  # Automatic deduplication
```

**Where:** Lambda function with DynamoDB table (auto-created or specify existing)

**Docs:** https://docs.powertools.aws.dev/lambda/python/latest/utilities/idempotency/

---

# Idempotency Best Practices

| Practice | Why |
|----------|-----|
| **Use SQS MessageId** | Built-in unique identifier per message |
| **Add TTL to idempotency store** | Prevent unbounded table growth (7-14 days) |
| **Idempotency key = business key** | Use order_id, transaction_id (not just MessageId) |
| **Check before side effects** | DB writes, payments, emails, external APIs |
| **Handle check failures gracefully** | Network errors during check → retry safely |
| **Consider FIFO queues** | Exactly-once processing + ordering (300 msg/s limit) |

### Idempotency Key Sources (in order of preference)
1. **Business key** (order_id, transaction_id) — best for end-to-end deduplication
2. **SQS MessageId** — unique per message, covers SQS-level duplicates
3. **Hash of message body** — for messages without unique IDs

---

# Architecture Anti-Patterns ⚠️

| ❌ Anti-Pattern | ✅ Good Pattern |
|----------------|----------------|
| `V < Tλ` or `V = Tλ` | `V ≥ 6 × Tλ` |
| Large batch + slow processing | Right-size batch with margin |
| No DLQ or no DLQ alarms | DLQ + alarms + isolation |
| Redrive all without triage | Throttled redrive + validation |
| Unbounded Lambda concurrency | `maximum_concurrency` cap |
| No idempotency | Idempotency keys/checks (DynamoDB or DB constraints) |

---

# Key Takeaways

1. **Visibility Timeout = 6× Lambda Timeout** — Non-negotiable for avoiding duplicates.
2. **Batch Size Formula:** `(Tl × 0.8) / Tm` — Use p95 message time, not average.
3. **maxReceiveCount = 1 + retries** — For 3 retries, set to 4.
4. **Enable Partial Retries** — `report_batch_item_failures` + `bisect_batch_on_function_error`.
5. **DLQ Alarms Must Exist** — Silent failures are production killers.
6. **Load Test Before Production** — Baseline → Peak → Spike → Soak.
7. **Idempotency Always** — Standard SQS can deliver duplicates.

---

# Resources & Next Steps

### Tools
- **CloudWatch Logs Insights** — Query per-message timing
- **CloudWatch Dashboards** — Real-time monitoring
- **X-Ray** — End-to-end tracing
- **AWS Lambda Powertools** — Structured logging & metrics

### Testing
- Run baseline load test (100 msg/s, 10 min)
- Establish p95/p99 baselines for all metrics
- Schedule weekly soak tests

### Configuration Review Checklist
- [ ] Visibility timeout ≥ 6× Lambda timeout
- [ ] Batch size validated with formula
- [ ] DLQ + alarms configured
- [ ] `report_batch_item_failures` enabled
- [ ] Load test completed

---

# Detailed Throughput Calculation

```
Throughput = (Batch Size × Concurrency) / Avg Processing Time

Example:
- Batch Size = 20
- Concurrency = 10 Lambda instances
- Avg processing time per message = 2s

Throughput = (20 × 10) / 2 = 100 messages/second
```

**Constraints:**
- Lambda account concurrency limit (default 1000)
- Downstream throttling (DB connections, API rate limits)
- SQS FIFO limit: 300 msg/s per API action

---

# S3 Pointer Pattern for Large Messages

```mermaid
flowchart LR
  P[Producer] -->|10 MB payload| S3[(S3 Bucket)]
  P -->|Pointer: s3://bucket/key| Q[SQS]
  C[Consumer] --> Q
  C -->|Fetch by key| S3
  C --> D[Process]
  
  style S3 fill:#e1bee7
  style Q fill:#bbdefb
  style C fill:#c5e1a5
```

**Pattern:** Store payload in S3, send reference in SQS (< 256 KB).
