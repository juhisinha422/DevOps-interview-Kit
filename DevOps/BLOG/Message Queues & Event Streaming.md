# Message Queues & Event Streaming: Notes

## Index

1. [Message Queues](#1-message-queues)
2. [Kafka](#2-kafka)
3. [RabbitMQ](#3-rabbitmq)
4. [Producers and Consumers](#4-producers-and-consumers)
5. [Pub/Sub Architecture](#5-pubsub-architecture)
6. [Event-Driven Architecture](#6-event-driven-architecture)
7. [Event Streaming](#7-event-streaming)
8. [Dead Letter Queues](#8-dead-letter-queues-dlq)
9. [Message Ordering](#9-message-ordering)
10. [Message Deduplication](#10-message-deduplication)
11. [At-Most-Once Delivery](#11-at-most-once-delivery)
12. [At-Least-Once Delivery](#12-at-least-once-delivery)
13. [Exactly-Once Semantics](#13-exactly-once-semantics)
14. [Backpressure](#14-backpressure)
15. [Consumer Groups](#15-consumer-groups)
16. [Message Acknowledgements](#16-message-acknowledgements)
17. [Event Replay](#17-event-replay)
- [Quick Revision](#quick-revision)

---

## 1. Message Queues

**Message queue** ek middleman hai jo ek service ka message store karta hai, jab tak doosri service use process na kar le.

```
Producer ──► [ m3 | m2 | m1 ] ──► Consumer
                   Queue
```

**Kyun use karte hain?**
- **Decoupling:** sender ko receiver ka address ya status jaanne ki zaroorat nahi.
- **Async processing:** user ko turant response, heavy kaam (email, video encoding) baad me.
- **Load leveling:** traffic spike queue me jama ho jata hai, consumer apni speed se process karta hai.
- **Reliability:** consumer down ho to bhi message bacha rehta hai (agar durability configured hai).
- **Scaling:** zyada load par consumers badha do.

**Trade-offs:** extra infrastructure, eventual consistency, duplicates handle karne padte hain, debugging mushkil hoti hai.

**Examples:** RabbitMQ, Amazon SQS, ActiveMQ, Azure Service Bus. (Kafka ek distributed log hai, jo queue jaisa use-case bhi handle karta hai.)

---

## 2. Kafka

**Apache Kafka** ek distributed, append-only **commit log** hai, jo high-throughput event streaming ke liye bana hai.

### Core concepts

| Term | Matlab |
|---|---|
| **Broker** | Kafka server |
| **Cluster** | Brokers ka group |
| **Topic** | Messages ki category, jaise `orders` |
| **Partition** | Topic ka ek ordered log; parallelism ki unit |
| **Offset** | Partition ke andar message ka sequence number |
| **Replica** | Partition ki copy (fault tolerance) |
| **Leader / Follower** | Writes leader par jate hain, followers copy karte hain |
| **ISR** | In-Sync Replicas: jo leader ke saath up to date hain |
| **KRaft** | Kafka ka apna Raft-based metadata system; Kafka 4.0 se ZooKeeper hata diya gaya |

```
Topic: orders
  Partition 0: [0][1][2][3][4] ─► append
  Partition 1: [0][1][2]       ─► append
  Partition 2: [0][1][2][3]    ─► append
```

### Important baatein
- Message read karne par **delete nahi hota**. Wo **retention** policy (time ya size) tak rehta hai.
- **Log compaction:** har key ki latest value rakhi jati hai (purani values baad me clean hoti hain).
- Consumers **pull** karte hain.
- Common durable setup: `replication.factor=3`, `min.insync.replicas=2`, `acks=all`.
- Naye versions me **Share Groups** bhi hain, jo queue jaisi consumption dete hain (Kafka 4.2 se production-ready).

**Use cases:** activity tracking, log aggregation, real-time analytics, CDC (Change Data Capture), event sourcing.

---

## 3. RabbitMQ

**RabbitMQ** ek traditional **message broker** hai. AMQP iska main protocol hai. Iski strength **flexible routing** hai.

```
Producer ──► Exchange ──(binding)──► Queue ──► Consumer
```

Producer queue me direct nahi, **exchange** ko publish karta hai. Exchange bindings ke hisaab se message route karta hai.

### Exchange types

| Type | Routing |
|---|---|
| **Direct** | Routing key exact match |
| **Topic** | Pattern match: `*` = ek word, `#` = zero ya zyada words |
| **Fanout** | Saari bound queues ko |
| **Headers** | Message headers ke basis par |

### Features
- **Durable queue + persistent message:** broker restart par bhi message bachta hai.
- **Publisher confirms:** broker producer ko batata hai ki message accept ho gaya.
- **Prefetch (QoS):** ek consumer ko kitne unacked messages milein.
- **Quorum queues:** Raft-based replicated queues, high availability ke liye recommended.
- **Streams:** log-style queue jisme replay possible hai.
- TTL, priority, delivery limit, dead-letter exchange.

### Kafka vs RabbitMQ

| Point | Kafka | RabbitMQ |
|---|---|---|
| Model | Distributed log | Message broker / queue |
| Delivery | Consumer pull karta hai | Mostly broker push karta hai |
| Read ke baad | Retention tak rehta hai | Ack ke baad delete (streams alag hain) |
| Replay | Native | Sirf streams me |
| Routing | Simple (topic + key) | Bahut flexible |
| Ordering | Per partition | Per queue (conditions ke saath) |
| Best for | Event streaming, bahut high throughput | Task queues, complex routing |

---

## 4. Producers and Consumers

- **Producer:** message bhejta hai.
- **Consumer:** message receive karke process karta hai.

```python
# Kafka (confluent-kafka)
from confluent_kafka import Producer, Consumer

p = Producer({"bootstrap.servers": "localhost:9092", "acks": "all"})
p.produce("orders", key="user-42", value="order created")
p.flush()

c = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "billing",
    "auto.offset.reset": "earliest",
    "enable.auto.commit": False,
})
c.subscribe(["orders"])

while True:
    msg = c.poll(1.0)
    if msg is None or msg.error():
        continue
    process(msg.value())                      # apna business logic
    c.commit(message=msg, asynchronous=False) # process ke baad commit
```

**Producer settings:** `acks` (`0`, `1`, `all`), retries, batching (`linger.ms`, `batch.size`), compression, partition key.

**Consumer concerns:** error handling, retries, idempotency, offset commit ya ack, graceful shutdown.

---

## 5. Pub/Sub Architecture

**Publisher** message ko ek **topic** par publish karta hai, aur **har subscriber** ko uski copy milti hai.

```
                     ┌──► Email Service
Publisher ──► Topic ─┼──► Analytics Service
                     └──► Inventory Service
```

| | Point-to-Point (Queue) | Pub/Sub (Topic) |
|---|---|---|
| Message kisko | Ek consumer ko | Har subscriber ko |
| Use | Task distribution | Event broadcast |

- Publisher ko subscribers ka pata nahi hota, isliye naya subscriber bina publisher badle add ho sakta hai.
- **Durable subscription:** offline subscriber ko baad me messages milte hain. Non-durable me miss ho jate hain.
- Kafka me: **alag consumer groups** = pub/sub, **same group** = queue.
- **Examples:** Kafka, Google Pub/Sub, Amazon SNS, Redis Pub/Sub (messages persist nahi karta), RabbitMQ fanout.

---

## 6. Event-Driven Architecture

**EDA** me services **events** ke through communicate karti hain. Event = "kuch ho chuka hai", jaise `OrderPlaced`.

- **Command:** "ye karo" (`CreateInvoice`), ek specific handler.
- **Event:** "ye hua" (`OrderPlaced`), jitne chahein listeners.

```
Order Service ──OrderPlaced──► Broker ──► Payment ──PaymentDone──► Broker ──► Shipping
```

### Common patterns

| Pattern | Idea |
|---|---|
| **Event Notification** | Chhota event (ID), details API se lao |
| **Event-Carried State Transfer** | Event me poora zaroori data |
| **Event Sourcing** | State ki jagah saare events store karo; state unse banti hai |
| **CQRS** | Read aur write models alag |
| **Saga** | Distributed transaction = local steps + compensating actions |
| **Outbox** | DB update aur event ko ek hi DB transaction me save karo, phir publish karo |

**Saga styles:** *Choreography* (services events sunkar khud react karti hain) aur *Orchestration* (ek central coordinator steps chalata hai).

**Pros:** loose coupling, independent scaling, naye features add karna aasan.
**Cons:** eventual consistency, tracing mushkil (correlation ID use karo), schema versioning zaroori.

---

## 7. Event Streaming

Events ka **continuous flow** jo capture, store aur real-time me process hota hai.

```
Sources ──► Event Stream (Kafka) ──► Stream Processor ──► DB / Dashboard / Alerts
```

- **Tools:** Kafka Streams, Apache Flink, Spark Structured Streaming.
- **Stateless ops:** filter, map. **Stateful ops:** count, aggregate, join.

### Windows

| Window | Behaviour |
|---|---|
| **Tumbling** | Fixed size, overlap nahi |
| **Hopping / Sliding** | Overlap ho sakta hai |
| **Session** | Activity gap ke basis par |

- **Event time:** event kab hua. **Processing time:** system ne kab process kiya.
- **Watermark:** late events ka kitna wait karna hai, uska andaza.
- **Use cases:** fraud detection, live metrics, recommendations, IoT.

---

## 8. Dead Letter Queues (DLQ)

Jo message baar-baar **process fail** ho, use alag queue ya topic me daal dete hain, taaki wo baaki messages ko block na kare.

```
Main Queue ──► Consumer ──(fail, retries khatam)──► DLQ ──► inspect / fix / redrive
```

**Kab DLQ me jata hai?**
- Max retries cross ho gayi
- Invalid format ya schema (**poison message**)
- TTL expire ho gaya
- Queue length limit cross ho gayi

**RabbitMQ:** `x-dead-letter-exchange` argument ya policy. Message tab dead-letter hota hai jab `reject`/`nack` with `requeue=false` ho, TTL expire ho, length limit cross ho, ya delivery limit cross ho.

**Kafka:** core broker me consumer ke liye automatic DLQ nahi hota. Application khud `orders.DLT` jaise topic me publish karti hai. Kafka Connect (sink connectors) aur Spring Kafka me built-in support hai.

**Best practices:**
- Retry me **exponential backoff + jitter** lagao.
- Transient error (timeout) ko retry karo, permanent error (bad data) ko seedha DLQ.
- Error reason, original topic aur timestamp saath me store karo.
- DLQ par **alert** lagao, warna wo kabristan ban jata hai.

---

## 9. Message Ordering

Messages usi order me process hon jisme bheje gaye.

- **Global ordering:** sab kuch ek order me. Iske liye ek partition aur ek consumer chahiye, isliye scale nahi karta.
- **Per-key ordering:** ek entity ke messages order me. Practical solution yahi hai.

```
key = order_id
order-1: Created → Paid → Shipped   ─► Partition 0
order-2: Created → Cancelled        ─► Partition 1
```

**Order kab tootta hai?**
- Ek queue par multiple consumers parallel chal rahe hon
- Failed message requeue ya retry topic me jaye
- Consumer ke andar multithreading
- Partitions badhane se key-to-partition mapping badal jaye
- Producer retries bina idempotence ke

**Solutions:** partition key, idempotent producer, sequence/version number check, RabbitMQ me Single Active Consumer.

---

## 10. Message Deduplication

Same message dobara aa sakta hai (retry, crash, rebalance). **Deduplication** ensure karta hai ki uska effect ek hi baar ho.

**Techniques:**
1. **Unique message ID** + processed IDs ka store (DB ya Redis with TTL)
2. **DB unique constraint**
3. **Idempotent operations:** `SET status='PAID'` safe hai, `balance = balance + 100` safe nahi
4. **Version check:** purana version aaye to ignore
5. **Broker level:** Kafka idempotent producer; SQS FIFO (5 minute dedup window)

```sql
BEGIN;
INSERT INTO processed_messages (message_id) VALUES ('evt-123')
ON CONFLICT DO NOTHING;
-- Agar 1 row insert hui tabhi business update chalao
UPDATE accounts SET balance = balance + 100 WHERE id = 42;
COMMIT;
```

> Upar wali condition application code me check karni hai. Dedup record aur business update **same transaction** me hone chahiye.

---

## 11. At-Most-Once Delivery

Message **0 ya 1 baar** deliver hota hai. Duplicate nahi, lekin **loss ho sakta hai**.

```
Receive ──► Ack/Commit ──► Process ✗ crash  →  message lost
```

- Process karne se **pehle** ack/commit.
- Producer: `acks=0` ya no retries.
- RabbitMQ: auto ack.
- **Use:** metrics, logs, sensor readings, jahan thoda loss chalta hai.

---

## 12. At-Least-Once Delivery

Message **1 ya zyada baar** deliver hota hai. Loss se bachata hai, lekin **duplicates possible**.

```
Receive ──► Process ──► ✗ crash before ack  →  redelivery  →  dobara process
```

- Process karne ke **baad** ack/commit.
- Producer retries + `acks=all`.
- Consumer **idempotent** hona chahiye.
- Sabse common choice.

---

## 13. Exactly-Once Semantics

Har message ka **effect exactly ek baar** ho. Distributed systems me network par "exactly-once delivery" guarantee karna practically possible nahi, isliye ise aise samjho:

> **At-least-once delivery + idempotent/transactional processing = effectively once**

### Kafka me
- **Idempotent producer** (`enable.idempotence=true`): retry se duplicate write nahi hota.
- **Transactions** (`transactional.id`): output messages aur consumer offsets atomically commit hote hain.
- **Consumer:** `isolation.level=read_committed`.
- **Kafka Streams:** `processing.guarantee=exactly_once_v2`.

**Limitation:** ye guarantee **Kafka-to-Kafka** flow ke liye hai. External DB, email ya payment API ke liye idempotency key, outbox/inbox pattern, ya offset ko result ke saath same DB me store karna padta hai.

---

## 14. Backpressure

Jab producer **tez** ho aur consumer **dheema**, to slow side upar wali side par pressure signal karti hai. Warna queue badhti rehti hai aur memory/disk bhar sakti hai.

**Symptoms:** queue depth ya **consumer lag** badhna, latency badhna, out-of-memory.

**Strategies:**

| Strategy | Kaise |
|---|---|
| Pull-based consumption | Consumer jitna sambhal sake utna le |
| Prefetch limit | RabbitMQ `basic.qos` |
| Batch control / pause | Kafka `max.poll.records`, `pause()` / `resume()` |
| Scale out | Consumers (aur partitions) badhao |
| Rate limiting | Producer ko throttle karo |
| Bounded buffer | Full hone par block ya reject |
| Load shedding | Kam important messages drop karo |

RabbitMQ memory/disk alarm par publishers ko block bhi karta hai.

---

## 15. Consumer Groups

Same `group.id` wale consumers milkar ek topic ke partitions **baant** lete hain.

```
Topic (4 partitions)        Group "billing"        Group "analytics"
  P0, P1          ───────►  Consumer A             Consumer X (P0-P3)
  P2, P3          ───────►  Consumer B
```

- Ek group me ek partition **ek hi consumer** ko milta hai.
- Consumers partitions se zyada hon to extra **idle** rehte hain.
- Alag groups independently saare messages padhte hain.
- **Rebalancing:** consumer join/leave ya partition change par assignment badalta hai. Cooperative rebalancing aur naya consumer group protocol (Kafka 4.0) disruption kam karte hain.
- Bahut slow processing (`max.poll.interval.ms` se zyada) par consumer group se bahar ho jata hai.
- **Lag** = latest offset − committed offset.

> Share Groups me ek partition ke records multiple consumers me baant sakte hain, aur har record ka alag ack hota hai. Wahan strict ordering ki umeed mat rakho.

RabbitMQ me similar pattern: **competing consumers** (ek queue par kai consumers).

---

## 16. Message Acknowledgements

**Ack** = confirmation ki message safely receive ya process ho gaya.

### Producer side

| Kafka `acks` | Matlab | Trade-off |
|---|---|---|
| `0` | Wait nahi | Fastest, loss possible |
| `1` | Sirf leader ne likha | Leader fail hua to loss possible |
| `all` | Saare in-sync replicas | Safest, thoda slow |

RabbitMQ me iske liye **publisher confirms** hain.

### Consumer side
- **Kafka:** offset commit (auto ya manual). Commit = "yahan tak ho gaya", har message ka alag ack nahi (classic consumer groups me).
- **RabbitMQ:**
  - `basic.ack`: success
  - `basic.nack` / `basic.reject`: fail; `requeue=true/false`
  - Ack se pehle consumer disconnect ho to message redeliver hota hai

⚠️ `requeue=true` bina limit ke **infinite loop** bana sakta hai. Delivery limit aur DLQ use karo.

---

## 17. Event Replay

Stored events ko **dobara process** karna.

**Kab chahiye?**
- Bug fix ke baad data sahi karna
- Nayi service ko purana data dena
- Read model ya cache rebuild karna
- Debugging aur audit

**Kafka me offset reset:**

```bash
# Group ke consumers band hone chahiye
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group billing --topic orders \
  --reset-offsets --to-datetime 2027-01-01T00:00:00.000 \
  --execute
```

Pehle `--dry-run` se check karo.

**Dhyan rakho:**
- Sirf retention ke andar ka data replay hoga (compacted topic me purani values nahi milengi).
- Side effects (email, payment) dobara trigger na hon: idempotency ya replay mode use karo.
- Purane event schemas naye code se compatible hone chahiye.
- Traditional queue me ack ke baad message delete ho jata hai, isliye replay nahi hota.

---

## Quick Revision

| Concept | One-liner |
|---|---|
| Message Queue | Async buffer between services |
| Kafka | Distributed, replayable log |
| RabbitMQ | Smart routing wala broker |
| Producer / Consumer | Bhejne wala / process karne wala |
| Pub/Sub | Ek message, har subscriber ko |
| EDA | Events par react karne wala design |
| Event Streaming | Continuous real-time data flow |
| DLQ | Failed messages ki alag jagah |
| Ordering | Usually per partition/key |
| Deduplication | Repeat ka effect ek hi baar |
| At-most-once | Loss possible, duplicate nahi |
| At-least-once | Loss se bachav, duplicate possible |
| Exactly-once | Effect ek baar (idempotency + transactions) |
| Backpressure | Slow consumer ke hisaab se flow control |
| Consumer Group | Partitions ka bantwara |
| Ack | "Mil gaya / ho gaya" ka confirmation |
| Replay | Purane events dobara chalana |

### Common interview questions
1. **Kafka aur RabbitMQ me kab kya?** Replay aur high throughput ke liye Kafka; task queue aur complex routing ke liye RabbitMQ.
2. **Duplicates kaise handle karoge?** Unique ID + idempotent consumer.
3. **Ordering aur scaling dono kaise?** Partition key se per-entity ordering.
4. **Consumer lag badh raha hai, kya karoge?** Processing profile karo, consumers/partitions badhao, batching tune karo.
5. **DB update aur event publish atomically kaise?** Outbox pattern.
