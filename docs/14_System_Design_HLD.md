# 14 · System Design (HLD)

**What the round tests:** can you take a vague prompt ("design WhatsApp"), drive the conversation, make reasonable **trade-offs**, and produce a design that scales and survives failures, while explaining **why**? At SDE 2 **you lead**: the interviewer should mostly listen and ask "what if…".

**Your unfair advantage:** you operated a real distributed pipeline with an SLA (telemetry), worked inside a distributed storage OS (OneFS), and shipped a production AI backend with cost controls (your extension). **Whenever a design touches ingestion, queues, object storage, search indexes, autoscaling or observability, use your real experience.**

> Day 13: Parts 1–3 + designs 1–6. Day 14: designs 7–21. Each design has a diagram: practise redrawing it from memory, then explaining it out loud in the order shown.

---

## Start here: system design in plain words

**What it is:** deciding **which big pieces** a software system needs (services, databases, caches, queues, storage), **how they connect**, and **why**, so it works for millions of users, survives failures, and stays affordable.
**Analogy:** designing a **city's infrastructure**, not a single house. Roads (networks), traffic lights (load balancers), warehouses (databases), corner shops (caches), postal service (queues), power backup (replication), and city planning for growth (scaling).

### The standard building blocks, assembled
```
                               ┌──────────┐
 Users (web/mobile) ──► DNS ──►│   CDN    │ static files, images, video served from edge locations
                               └────┬─────┘
                                    ▼
                         ┌────────────────────┐
                         │ Load balancer      │ spreads traffic, health checks, TLS
                         └─────────┬──────────┘
                                   ▼
                         ┌────────────────────┐
                         │ API gateway        │ auth, rate limiting, routing
                         └───┬───────┬────────┘
                ┌────────────┘       └─────────────┐
                ▼                                  ▼
       ┌────────────────┐                 ┌────────────────┐
       │ Service A      │ (many stateless │ Service B      │
       │ (users/orders) │  copies)        │ (search/feed)  │
       └──┬───────┬─────┘                 └──┬──────┬──────┘
          │       │ publish events            │      │
          ▼       ▼                           ▼      ▼
     ┌────────┐ ┌───────────────┐       ┌────────┐ ┌──────────────┐
     │ Cache  │ │ Queue / log   │──────►│ Workers│ │ Search index │
     │ (Redis)│ │ (Kafka/Rabbit)│       │ (async)│ │ (Elastic)    │
     └────────┘ └───────────────┘       └───┬────┘ └──────────────┘
          │                                 ▼
          ▼                          ┌──────────────┐
     ┌──────────────────────┐        │ Object store │ (files, media, Parquet)
     │ Database (primary +  │        └──────────────┘
     │ replicas; shards)    │
     └──────────────────────┘
 Cross-cutting: monitoring (metrics/logs/traces), config/secrets, CI/CD, security
```

### The questions every design answers

1. **What must it do?** (features) and **how well?** (users, latency, availability, consistency, cost)
2. **Where does the data live, and in what shape?** (SQL vs NoSQL vs object store vs search)
3. **How does it handle 10× traffic?** (stateless scale-out, caching, sharding, async queues)
4. **What happens when something breaks?** (replicas, retries, failover, graceful degradation)
5. **How do we know it's healthy?** (metrics, alerts, SLOs)

### Scaling, step by step (the story interviewers like to hear)
```
1 server (app + DB) → separate DB server → add a load balancer + several app servers (stateless)
→ add a cache → add DB read replicas → move static files to a CDN/object store
→ add queues for slow work → split into services → shard the database → multi-region
```

## System design course map (HLD here, LLD in file 05)
```
Fundamentals: requirements (functional/non-functional) · estimation · latency vs throughput · availability & nines · reliability · scalability
Building blocks: DNS · CDN · load balancers · reverse proxies · API gateways · app servers · caches · SQL/NoSQL · object storage
                 · search · queues/logs · stream processors · batch/analytics · coordination · ID generation · rate limiters
Data: modelling · choosing a database · replication · partitioning · consistency choices · indexing · caching strategies
Communication: REST/gRPC/GraphQL · sync vs async · webhooks · WebSockets/SSE · event-driven architecture
Reliability: redundancy · failover · retries/idempotency · circuit breakers · backpressure · graceful degradation · disaster recovery (RPO/RTO)
Operations: observability · deployment strategies · capacity planning · cost
Security: authN/authZ · encryption · secrets · rate limiting · DDoS protection
Practice: the 45-minute framework · 18 worked designs · deep-dive checklist · writing design docs
```

### Fundamentals in plain words

- **Latency** = how long one request takes (ms). **Throughput** = how many requests per second the system handles. A highway analogy: latency is how long one car takes to drive the route; throughput is how many cars pass per hour.
- **Availability** = the fraction of time the system works. Series components multiply (A and B both needed at 99.9% → 99.8%); **redundant** components improve it (two independent 99% replicas, either one enough → 1 − 0.01² = 99.99%).
- **Reliability** = it does the right thing (correct results, no data loss), not just "it's up".
- **Scalability** = handling more load by adding resources: **vertical** (bigger machine) or **horizontal** (more machines).
- **Disaster recovery tiers:** backup & restore (hours) → pilot light → warm standby → active-active multi-region (seconds), each costing more.

### Writing a design document (how real teams do system design)

1. **Context and problem**, 2. **Goals and non-goals**, 3. **Requirements** (functional, scale, SLOs), 4. **Proposed design** (diagrams, APIs, data model, flows), 5. **Alternatives considered** and why they were rejected, 6. **Failure modes and mitigations**, 7. **Security and privacy**, 8. **Rollout plan** (migration, feature flags, rollback), 9. **Monitoring** (metrics, alerts), 10. **Open questions**. Reviewers comment before anyone writes code.

## Part 1: The framework (45-minute round)

| Step | Time | What you do |
|---|---|---|
| 1. **Requirements** | 5 min | Functional (the 3–5 core features; say what's out of scope). Non-functional: scale, latency, availability vs consistency, durability, cost. **Ask questions.** |
| 2. **Estimates** | 3–5 min | Users, QPS (avg + peak), storage per day/year, bandwidth. Only to drive decisions ("this is write-heavy, so…"). |
| 3. **API** | 3 min | The main endpoints (REST) or events. |
| 4. **Data model** | 5 min | Entities, keys, which database and **why**. Access patterns drive the choice. |
| 5. **High-level design** | 10 min | Boxes: clients → LB/API gateway → services → cache → DB/queue/object store. Walk through the main flows. |
| 6. **Deep dives** | 15 min | The 2–3 hardest parts: scaling the hot path, consistency, failure handling, bottlenecks. Often the interviewer picks. |
| 7. **Wrap up** | 2 min | Bottlenecks, monitoring/alerts, what you'd do next, trade-offs you made. |

**Phrases that signal seniority:** "The trade-off here is…", "This is read-heavy (100:1), so I'll optimise reads with…", "For this data I'd accept eventual consistency because…", "The failure mode is…, so we add…", "I'd measure p99 latency and consumer lag, and alert on…".

## Part 2: Back-of-the-envelope cheat sheet

- 1 day ≈ **86,400 s ≈ 10⁵ s**. 1 month ≈ 2.5 × 10⁶ s.
- 1 million requests/day ≈ **12 QPS** average. Peak ≈ 2–5× average.
- 100 M DAU × 10 requests/day = 10⁹/day ≈ 12K QPS average.
- Sizes: char = 1 byte, int64 = 8 bytes, UUID = 16 bytes, a tweet-sized row ≈ 300 bytes–1 KB, an image ≈ 200 KB–2 MB, a minute of HD video ≈ 50–100 MB.
- Powers: 10³ KB, 10⁶ MB, 10⁹ GB, 10¹² TB, 10¹⁵ PB.
- **Latency numbers:** memory ~100 ns; SSD read ~100 µs; same-datacentre round trip ~0.5 ms; HDD seek ~10 ms; cross-continent ~150 ms.
- **Rough capacities:** one app server ≈ 1–10K simple requests/s; one well-indexed SQL DB ≈ thousands to ~10K+ simple queries/s; Redis ≈ 100K+ ops/s per node; one Kafka partition ≈ tens of MB/s.
- **Availability:** 99.9% ≈ 8.8 h downtime/year; 99.99% ≈ 53 min/year. Components in series multiply (0.999 × 0.999 = 0.998).

## Part 3: Building blocks (what each solves)

| Block | Solves | Notes |
|---|---|---|
| DNS + CDN | Locating services; serving static content near users | |
| Load balancer (L4/L7) | Spreading traffic, health checks, TLS termination | file 08 |
| API gateway | Auth, rate limiting, routing, request validation | file 15 |
| Stateless app servers | Horizontal scale | keep state out |
| Cache (Redis) | Fast reads, lower DB load | cache-aside, TTL, stampede protection (file 09) |
| SQL database | Transactions, relations, strong consistency | replicas for reads, sharding for writes |
| NoSQL (Cassandra/DynamoDB) | Massive writes, simple access patterns | partition key design |
| Object storage (S3/ECS) | Large blobs: images, video, files, Parquet | pre-signed URLs; metadata elsewhere |
| Search index (Elasticsearch) | Full-text search, flexible filters, aggregations | not the source of truth |
| Message queue / log (Kafka/RabbitMQ) | Async work, decoupling, buffering, fan-out | file 13 |
| Stream processing (Flink/Kafka Streams) | Real-time aggregation | |
| Batch / analytics (Spark, DuckDB, warehouse) | Reports, ML features | |
| Coordination (etcd/ZooKeeper) | Leader election, config, locks | file 12 |
| Observability stack | Metrics, logs, traces, alerts | file 18 |
| Rate limiter | Protect from abuse and overload | token bucket in Redis |
| ID generator | Unique IDs at scale | Snowflake: timestamp + machine ID + sequence (64-bit, time-sortable) |

---

## Part 3b: Two tools you'll use in every design

### A full estimation, worked (Twitter-like service)
```
DAU = 200 M; each user posts 0.5 tweets/day and reads 100 tweets/day
Writes: 200M × 0.5 = 100M/day ÷ 10⁵ s ≈ 1,000 writes/s (peak ~3,000)
Reads:  200M × 100 = 20B/day ÷ 10⁵ ≈ 200,000 reads/s → read-heavy (200:1) → cache feeds, fan-out
Storage: 100M tweets × 300 B ≈ 30 GB/day text → ~11 TB/year (+ replicas)
Media: 10% of tweets have a 500 KB image → 5 TB/day → object storage + CDN
Bandwidth out: 200K reads/s × ~1 KB ≈ 200 MB/s (text only; media served by the CDN)
```

### Choosing a database (decision guide)
```
Need multi-row ACID transactions / complex joins / strong consistency? ── yes ──► SQL (PostgreSQL/MySQL/Oracle)
  │ no
Huge write volume, simple access by key, scale-out? ── yes ──► Wide-column/KV (Cassandra, DynamoDB)
  │ no
Flexible nested documents, evolving schema? ── yes ──► Document (MongoDB)
Full-text search / log analytics? ──► Elasticsearch       Graph traversals? ──► Neo4j
Metrics/time series? ──► Prometheus/TimescaleDB         Blobs/files? ──► Object storage (+ metadata DB)
Semantic search for RAG? ──► vector index (pgvector, ES kNN, Oracle AI Vector Search)
Hot reads, sessions, counters? ──► Redis in front
```

---

## Part 4: Designs

**How every design below is laid out:** in one line → requirements → estimates → API → data model → **architecture diagram** → how it works step by step → deep dives → failures → what to say. In the interview, follow the same order: it *is* the 45-minute framework from Part 1.

**Reading the diagrams:** boxes are services or stores, `──►` is a request or data flow, numbers like ① ② show the order of steps, and a dotted note (`- - -`) is something that happens in the background.

| # | Design | Core idea to remember |
|---|---|---|
| 1 | URL shortener | ID → Base62 code; one cache lookup per redirect |
| 2 | Rate limiter | Token bucket in Redis, atomic Lua script |
| 3 | Notifications | Queue per channel and priority; idempotency keys |
| 4 | Chat | WebSocket gateways + session map + per-conversation order |
| 5 | News feed | Hybrid fan-out: push for most, pull for celebrities |
| 6 | Telemetry pipeline (yours) | Queue → workers scaled on lag → Parquet + metadata |
| 7 | Dropbox | Chunks + hashes; metadata separate from blocks |
| 8 | S3-like store | Metadata service + erasure-coded data nodes |
| 9 | Typeahead | Trie with precomputed top-K per prefix |
| 10 | Key-value store | Consistent hashing + quorum + LSM tree |
| 11 | Web crawler | Frontier with per-host politeness + dedup |
| 12 | Your extension at scale | One fetch per product, shared; cache LLM results |
| 13 | Payments | Idempotency + double-entry ledger + reconciliation |
| 14 | Video streaming | Transcode to segments + adaptive bitrate + CDN |
| 15 | Ride sharing | Geo-index of drivers + matching + trip state machine |
| 16 | Google Docs | Operation log + OT/CRDT + one session owner |
| 17 | Metrics monitoring | Time-series DB + label index + alert evaluator |
| 18 | Job scheduler | Durable store + leases + fencing tokens |
| 19 | NL-to-SQL analytics agent | Find metadata → write SQL → check → run as the user |
| 20 | Model registry and deployment | Immutable versions + aliases + canary + rollback |
| 21 | Ticket booking | Temporary seat hold with TTL + payment, no double booking |

---

### Design 1: URL shortener (TinyURL), the warm-up classic

**In one line:** turn a long URL into a short code, store `code → URL`, and make the redirect a single fast cache lookup.

**Requirements**

- **Functional:** create a short link (optional custom alias and expiry); redirect `short.ly/abc123` to the long URL; optional click analytics.
- **Non-functional:** redirect is the hot path, so p99 latency < 50 ms and very high availability (99.99%); links must never point to the wrong place; read-heavy (about 100 reads per write).
- **Out of scope:** user accounts UI, link editing.

**Estimates**
```
100 M new URLs/month ≈ 40 writes/s (peak ~120)
Reads 100× → ~4,000 redirects/s (peak ~12,000)
5 years ≈ 6 B URLs × ~500 B ≈ 3 TB  (+ replicas)
Code length: 62⁷ ≈ 3.5 trillion > 6 B → 7 Base62 characters is plenty
```

**API**

- `POST /api/v1/urls {longUrl, alias?, expiresAt?}` → `201 {shortUrl, code}`
- `GET /{code}` → `302 Location: <longUrl>` (or `404`, or `410 Gone` if expired)
- `DELETE /api/v1/urls/{code}` (owner only)

**Data model**
```
urls(code PK, long_url, user_id, created_at, expires_at)
index on user_id (list my links)
optional: index on hash(long_url) if the same URL should return the same code
```

**Architecture**
```
               ┌───────────────┐
  Client ─────►│ Load balancer │
               └───────┬───────┘
                       ▼
        ┌──────────────────────────────┐
        │ URL service (stateless, ×N)  │
        └──┬─────────────┬─────────┬───┘
   create  │ ①           │ redirect│ ④ click event (async)
           ▼             ▼ ②       ▼
 ┌──────────────┐  ┌───────────┐  ┌───────┐   ┌───────────┐   ┌───────────┐
 │ ID allocator │  │ Redis     │  │ Kafka ├──►│ Analytics ├──►│ OLAP store│
 │ (gives each  │  │ code→URL  │  └───────┘   │ workers   │   │ (counts)  │
 │ server a     │  └─────┬─────┘              └───────────┘   └───────────┘
 │ block of IDs)│        │ ③ miss
 └──────────────┘        ▼
                 ┌──────────────────────────┐
                 │ URL DB (KV store or      │
                 │ SQL sharded by code)     │
                 └──────────────────────────┘
```

**How it works**

1. **Create:** validate the URL (format, malware/spam check). If a custom alias is given, insert it with a **conditional insert** ("only if absent") so two people can't take it. Otherwise take the next number from the server's **ID block** (for example IDs 1,000,000–1,000,999 handed out by the allocator), Base62-encode it to a code, insert the row, return the short URL.
2. **Redirect:** look up the code in Redis. On a hit, return `302` at once.
3. **Cache miss:** read the DB, put the result in Redis with a TTL, then redirect. Codes that don't exist are cached too (**negative caching**) so scanners can't hammer the DB.
4. **Analytics:** the redirect only *emits* an event to Kafka; counting happens later. The redirect never waits for analytics.

**Deep dives**

| Code generation | How | Good | Bad |
|---|---|---|---|
| Counter + Base62 | Unique number → encode | No collisions, simple | Codes are guessable/sequential |
| Hash of URL (first 7 chars) | MD5/SHA → Base62 | Same URL → same code | Collisions: check and retry with a salt |
| Random 7 chars | Random → conditional insert | Not guessable | Rare retry on collision |
| Pre-generated keys | Offline key pool | Fast, no collisions | Extra service to run |

- **Not guessable but unique:** shuffle the counter with a reversible permutation (for example a small Feistel cipher) before Base62. Unique like a counter, looks random.
- **301 vs 302:** 301 is permanent, so browsers cache it (less load, but you lose clicks for analytics). 302 makes every click reach you.
- **Cache:** a small share of links gets most traffic, so a few GB of Redis gives a very high hit ratio. Cache-aside with TTL.
- **Sharding:** by hash of the code, so lookups go to exactly one shard.
- **Expiry:** check `expires_at` on read (lazy), plus a nightly job that deletes expired rows.

**Failures**

| What breaks | What happens |
|---|---|
| Redis down | Read from DB (slower); rate-limit to protect the DB |
| ID allocator down | Servers keep using their current block; blocks are large enough to last |
| A DB shard down | Replica takes over; creates for that shard wait briefly |
| Kafka down | Redirects still work; analytics events are buffered or dropped |

**Say in the interview:** "The redirect path is the product, so it's one cache lookup and never waits on analytics. I'd use a counter with blocks per server for uniqueness, shuffled if codes must not be guessable."

---

### Design 2: Distributed rate limiter

**In one line:** count requests per user (or key/IP) in a shared fast store, and reject with `429` when the limit is reached, in under a millisecond.

**Requirements**

- **Functional:** rules like "100 requests/minute per API key" or "5 logins/minute per IP"; different limits per endpoint and plan; tell clients how long to wait.
- **Non-functional:** < 1 ms added latency; correct across hundreds of API servers; the limiter itself must not take the API down.

**Estimates:** 1 M requests/s across the fleet → 1 M counter updates/s → a Redis **cluster** (one node does ~100K+ ops/s).

**API (what clients see)**

- Allowed: normal response + headers `X-RateLimit-Limit`, `X-RateLimit-Remaining`.
- Rejected: `429 Too Many Requests` + `Retry-After: 12`.

**Data model (in Redis)**
```
Token bucket per key:  rl:{apiKey}:{endpoint} → {tokens, last_refill_ms}   (TTL so idle keys disappear)
Rules (from config):   plan=free  → 100/min, burst 20
                       plan=pro   → 1000/min, burst 200
```

**Architecture**
```
                    ┌──────────────────────────────────────┐
 Client ──────────► │ API gateway / middleware             │
                    │  ① find rule for (key, endpoint)     │◄── Rules config service
                    │  ② run atomic check in Redis ────────┼──► ┌──────────────────┐
                    │  ③ allowed? forward : 429            │◄── │ Redis cluster    │
                    └─────────────┬────────────────────────┘    │ (counters/buckets│
                                  │ allowed                     │  sharded by key) │
                                  ▼                             └──────────────────┘
                         Backend services
   Fallback: if Redis is slow (>5 ms) → local in-memory limiter per gateway (approximate)
```

**How it works**

1. The gateway identifies the caller (API key, user ID or IP) and finds the matching rule.
2. It runs **one Lua script** in Redis: refill tokens for the time passed, take one if available, save, return the result. Lua runs atomically, so two servers can't both take the last token.
3. Allowed → forward. Not allowed → `429` with `Retry-After` (time until the next token).

**Algorithms compared**

| Algorithm | How | Good | Bad |
|---|---|---|---|
| Fixed window | Counter per minute | Simplest | 2× burst at window edges |
| Sliding log | Store every timestamp | Exact | Memory heavy |
| Sliding window counter | Weighted current + previous window | Smooth, small | Approximate |
| **Token bucket** | Tokens refill at a rate; each request takes one | Allows short bursts, small | Two numbers to tune |
| Leaky bucket | Queue drains at a fixed rate | Smooth output | Adds waiting |

**Deep dives**

- **Atomicity:** read-modify-write must be one step (Lua script, or `INCR` + `EXPIRE` for fixed windows).
- **Time:** use Redis's clock (`TIME`) inside the script, not each server's clock, so skew doesn't matter.
- **Redis Cluster:** keep all keys of one user on the same shard using hash tags (`rl:{user42}:...`).
- **Hot keys:** a few huge customers → local pre-limit in each gateway, then sync.
- **Layers:** per IP at the edge (DDoS), per API key at the gateway, per tenant for expensive work (LLM tokens, queries).
- **Multi-region:** separate limits per region is simpler than a global counter.

**Failures:** if Redis is down or slow, decide per API: **fail open** (allow; availability first, fine for reads) or **fail closed** (deny; protection first, fine for login or payments). Use a short timeout and a local fallback.

**Say in the interview:** "Token bucket in Redis via a Lua script, so the check is atomic and about a millisecond. If Redis fails, reads fail open and sensitive endpoints fail closed. In my extension the scarce resource was money, so besides per-install daily limits (for example 150 product matches a day) I had a monthly spend cap on OpenAI."

---

### Design 3: Notification system (email, SMS, push)

**In one line:** accept notification requests from many services, apply preferences and limits, and deliver through queues and channel workers with retries and no duplicates.

**Requirements**

- **Functional:** send email/SMS/push/in-app; user preferences and opt-out; templates; scheduled sends; delivery status.
- **Non-functional:** OTPs within seconds; marketing can be slower; no duplicates; survive provider outages.

**Estimates:** 10 M notifications/day ≈ 120/s average; a marketing campaign can burst to 10–50× → must buffer.

**API**

- `POST /v1/notifications {userId, type, channel?, templateId, data, idempotencyKey, sendAt?}` → `202 {notificationId}`
- `GET /v1/notifications/{id}` → status
- Provider webhook: `POST /v1/providers/{name}/events` (delivered, bounced, opened)

**Data model**
```
preferences(user_id, channel, type, enabled, quiet_hours, timezone)
templates(template_id, channel, locale, version, body)
notifications(id PK, idempotency_key UNIQUE, user_id, channel, status, attempts, created_at)
```

**Architecture**
```
 Services ──► ┌─────────────────────────────┐
 (orders,     │ Notification API            │ ① validate + idempotency check
  auth, ...)  │  ② preferences + quiet hours│◄── Preferences DB / cache
              │  ③ render template          │◄── Template service
              └──────────────┬──────────────┘
                             │ ④ enqueue by channel and priority
          ┌──────────────────┼──────────────────────┐
          ▼                  ▼                      ▼
  ┌──────────────┐  ┌────────────────┐    ┌────────────────┐
  │ otp.high     │  │ email.normal   │    │ push.normal    │   Kafka/RabbitMQ
  └──────┬───────┘  └───────┬────────┘    └───────┬────────┘
         ▼                  ▼                     ▼
   SMS workers        Email workers          Push workers      ⑤ send, retry with backoff
         ▼                  ▼                     ▼
     Twilio/…          SES/SendGrid          APNs / FCM         (failover to 2nd provider)
         └──────── delivery events ──► Status DB ◄── provider webhooks
   Failed after N tries ──► DLQ ──► alert            Scheduler ──► enqueues "sendAt" jobs
```

**How it works**

1. A service calls the API with an **idempotency key** (for example `order-123-shipped`). If the key was seen, return the earlier result: no second message.
2. Check the user's preferences, opt-outs and quiet hours (in the user's timezone).
3. Render the template with the data.
4. Put the job on the queue for that channel and priority. OTPs go to a high-priority queue with its own workers, so a marketing burst can't delay them.
5. Channel workers call the provider. On failure: retry with backoff; after N tries move to a dead-letter queue and alert. If one provider is down, switch to the backup.
6. Providers report delivery by webhook; update the status.

**Deep dives**

- **No duplicates:** at-least-once queues can redeliver, so workers check `status` before sending and the provider call carries the same idempotency key.
- **Priorities:** separate queues and worker pools, not one queue with priority flags.
- **Bulk campaigns:** a batch job expands the audience in chunks and enqueues gradually (throttled), respecting per-user limits.
- **Rate limits:** per user (no spam) and per provider (their API limits).
- **Compliance:** unsubscribe links, consent records, no marketing to opted-out users.

**Failures:** provider outage → failover provider; queue backlog → scale workers on lag; template error → fail fast, alert; webhook lost → poll provider status later.

**Say in the interview:** "Separate queues per channel and priority so an OTP never waits behind a campaign, idempotency keys end to end, and provider failover."

---

### Design 4: Chat system (WhatsApp)

**In one line:** each online user keeps a WebSocket to a gateway; a session map knows which gateway holds each user; messages are stored per conversation in order and pushed to the recipient.

**Requirements**

- **Functional:** 1:1 and group chat; sent/delivered/read receipts; online/last seen; offline delivery; history on new devices; media.
- **Non-functional:** low latency (< 200 ms delivery when both online); messages never lost; order kept within a conversation.

**Estimates**
```
500 M DAU × 40 messages/day = 20 B/day ≈ 230 K messages/s (peak ~700 K)
100 B each → 2 TB/day of text (media separately in object storage)
Concurrent connections: ~200 M; one gateway holds ~100 K–1 M → hundreds to thousands of gateways
```

**API**

- WebSocket frames: `send {clientMsgId, conversationId, body}`, `ack {messageId, status}`, `message {...}`, `presence {...}`
- REST: `GET /conversations/{id}/messages?after=<seq>` (sync history), `POST /media/upload-url`

**Data model**
```
messages(conversation_id, seq, message_id, sender_id, body, created_at)
   partition key = conversation_id, sorted by seq       (Cassandra/HBase/ScyllaDB)
conversations(conversation_id, type, members, last_seq)
device_cursor(user_id, device_id, conversation_id, last_delivered_seq, last_read_seq)
session (Redis): user_id → {gateway_id, device_id}, TTL refreshed by heartbeat
```

**Architecture**
```
 Sender app                                                  Recipient app
    │ WebSocket                                                   ▲ WebSocket
    ▼                                                             │
 ┌──────────────┐ ①  ┌───────────────┐ ② persist ┌──────────────────────┐
 │ Gateway A    ├───►│ Chat service  ├──────────►│ Message store        │
 └──────────────┘    │ (assigns seq) │           │ (partition by conv.) │
        ▲            └───┬───────┬───┘           └──────────────────────┘
        │ ③ "sent" ack   │       │ ④ where is recipient?
        └────────────────┘       ▼
                         ┌──────────────────┐
                         │ Session store    │ user → gateway
                         │ (Redis)          │
                         └────────┬─────────┘
               online ⑤a         │          ⑤b offline
          ┌──────────────────────┘                     └──────────────┐
          ▼                                                           ▼
   ┌──────────────┐ ──► recipient ──► "delivered" ack ──►     ┌──────────────────┐
   │ Gateway B    │      back to sender the same way          │ Push service     │
   └──────────────┘                                           │ (APNs/FCM)       │
                                                              └──────────────────┘
   Groups: chat service ──► Kafka ──► fan-out workers ──► each member's gateway or push
   Media: app ──► pre-signed URL ──► object storage; the message carries only the link
```

**How it works**

1. The sender's app sends the message with a **client message ID** over its WebSocket.
2. The chat service assigns the next **sequence number** for that conversation and stores the message. Only after it's stored does the sender get a "sent" tick.
3. It looks up the recipient in the session store.
4. **Online:** forward to the recipient's gateway, which pushes it down the WebSocket. The recipient's app acks → "delivered" tick goes back to the sender.
5. **Offline:** send a push notification. When the app reconnects, it asks for messages **after its last delivered seq** and gets everything missed.
6. Read receipts work the same way, as small messages.

**Deep dives**

- **Ordering:** a per-conversation sequence number (not timestamps, because clocks differ). Clients sort by it and spot gaps.
- **Duplicates:** the client retries if it doesn't see "sent"; the server ignores a repeated `clientMsgId`.
- **Groups:** small groups → write once, fan out to members; very large groups → fan-out through a queue, and members pull.
- **Presence:** heartbeat every ~30 s updates a TTL key; tell contacts only when they're looking (lazy), or the presence traffic explodes.
- **Multi-device:** a cursor per device, so each device syncs on its own.
- **End-to-end encryption:** messages are encrypted on the phone (Signal protocol); the server stores and routes ciphertext only.
- **Hot partitions:** a huge, busy group → split its partition by time bucket (`conversation_id + month`).

**Failures:** gateway crashes → apps reconnect through the load balancer to another gateway, re-register the session, and sync from their last seq; chat service retries are safe because of client message IDs; the store is replicated (quorum writes).

**Say in the interview:** "A message is acknowledged only after it's durably stored; delivery is at-least-once with client message IDs for dedup; and ordering is a per-conversation sequence, not wall-clock time."

---

### Design 5: News feed (Twitter / Instagram)

**In one line:** precompute each user's feed by pushing new post IDs to followers' caches, but pull posts from celebrities at read time.

**Requirements**

- **Functional:** post (text, media); follow; home feed in time or ranked order; infinite scroll.
- **Non-functional:** feed loads in < 200 ms; very read-heavy; a new post can take a few seconds to appear (eventual consistency is fine).

**Estimates:** use the worked example in Part 3b: ~1,000 posts/s and ~200,000 feed reads/s.

**API**

- `POST /v1/posts {text, mediaIds}` → `201 {postId}`
- `GET /v1/feed?cursor=<lastPostId>&limit=20` → posts + next cursor
- `POST /v1/users/{id}/follow`

**Data model**
```
posts(post_id PK (time-sortable Snowflake ID), author_id, text, media_urls, created_at)
follows(follower_id, followee_id)  + reverse index (followee → followers)
feed cache (Redis list): feed:{userId} → latest ~500 post IDs
post cache (Redis hash): post:{postId} → post data (for hydration)
```

**Architecture**
```
 WRITE PATH
 Author ──► Post service ──► ① Posts DB  +  media ──► object storage ──► CDN
                   │ ② "post created" event
                   ▼
               Kafka ──► Fan-out workers ──► ③ for each follower (not for celebrities):
                              │                  LPUSH feed:{follower} postId ; LTRIM 500
                              ▼                       │
                        Social graph DB          Redis feed caches

 READ PATH
 Reader ──► Feed service ──► ④ read feed:{reader} (precomputed IDs)
                   │          ⑤ + pull recent posts of followed celebrities
                   │          ⑥ merge + rank + filter (deleted, blocked)
                   └────────► ⑦ hydrate: multi-get post:{id} from post cache ──► response
```

**How it works**

1. A post is saved; media goes to object storage and is served through a CDN.
2. An event triggers fan-out workers.
3. For a normal author, workers push the new post ID into each follower's feed list (**fan-out on write**).
4. Reading a feed is then one Redis read of ready-made IDs.
5. Authors with millions of followers are **not** pushed; their recent posts are pulled at read time (**fan-out on read**) and merged.
6. The merged list is ranked and filtered, then the post details are fetched in one batch.

**Push vs pull**

| | Push (on write) | Pull (on read) | Hybrid |
|---|---|---|---|
| Read cost | Very low | High | Low |
| Write cost | High for big accounts | Low | Bounded |
| Freshness | Seconds | Instant | Seconds |
| Used for | Most users | Celebrities | **The real answer** |

**Deep dives**

- **Inactive users:** don't fan out to people who haven't logged in for months; build their feed when they return.
- **Pagination:** cursor = last post ID, never OFFSET (posts shift as new ones arrive).
- **Ranking:** candidate generation (from the feed list) → ranking model (likes, recency, relationships) → filtering.
- **Deletes:** filter on read (the ID may still be in caches); hydration skips missing posts.

**Failures:** fan-out backlog → feeds are a little late (fine); Redis feed lost → rebuild from the follow graph + posts; post cache miss → read the DB.

**Say in the interview:** "It's read-heavy at about 200 to 1, so I precompute feeds, but celebrities break push fan-out, so I use a hybrid with a follower threshold."

---

### Design 6: Telemetry / log ingestion pipeline ⭐ (YOUR OWN SYSTEM: lead with it)

**Prompt variants:** "Design a log ingestion system", "Design a metrics pipeline", "Design a system that processes device uploads within an SLA".

**In one line:** devices send log collections; workers scaled on queue lag extract and parse them into Parquet, store the files in object storage, and publish searchable metadata, all within a 5-minute SLA.

**Requirements**

- **Functional:** receive log collections (compressed archives, MBs each) from many products; extract; parse each log type with its own schema; write Parquet/JSON/XML; index metadata for search; tell downstream teams a collection is ready.
- **Non-functional:** each collection processed within **5 minutes**; bursty arrivals; new product lines added often; observable.

**Estimates (a practice example, not real Dell numbers)**
```
1 M collections/day ≈ 12/s average, ~36/s peak
60 s processing each → in-flight ≈ 36 × 60 ≈ 2,200 at peak
50 MB raw each → 50 TB/day in; Parquet ≈ 10% → ~5 TB/day out
```

**Interface**

- **In:** a "collection arrived" message on Kafka or RabbitMQ (payload or a pointer to the archive).
- **Out:** files in object storage, a document in the Elasticsearch metadata index, and a message on a Kafka "meta" topic.

**Data model (metadata document)**
```
{ systemId, productLine, startTime, endTime, processingTime, overallCollectionTime,
  collectionPath, parquetPath, status }
```

**Architecture (what we ran)**
```
 Products in the field
        │ collection-arrived event
        ▼
 ┌───────────────────────────┐
 │ Kafka / RabbitMQ          │
 └────────────┬──────────────┘
              ▼
 ┌──────────────────────────────────────────────────┐
 │ Processor workers on Kubernetes                  │
 │ autoscaled on queue lag                          │
 │ ① extract archive (if compressed)                │
 │ ② parse each log type with its pre-defined schema│
 │ ③ write Parquet / JSON / XML                     │
 └───┬────────────────────┬──────────────────────┬──┘
     ▼ ④                  ▼ ⑤                    ▼ ⑥
 Object storage      Elasticsearch          Kafka "meta" topic ──► API team queries
 (ECS: output        metadata index              the Parquet files
  files)                  │
                          └──► Grafana SLA dashboards (last 1h / 2h / 3h)
 RabbitMQ lag ──► Prometheus charts      Logs ──► Splunk / Kibana, alerts
 Failure: 3 retries in code → check the meta topic for the system ID → manual reprocess
```

**How it works**

1. A collection-arrived message lands on Kafka or RabbitMQ.
2. A worker takes it, downloads and extracts the archive if needed.
3. Each log type is parsed into rows using its own schema, then written as Parquet (or JSON/XML where required).
4. Output files go to object storage.
5. A metadata document goes to Elasticsearch, used for search and for the SLA dashboards.
6. The same metadata goes to a Kafka topic; the API team consumes it and queries the files.
7. Kubernetes scales the workers on queue lag (an autoscaler such as KEDA reads the backlog).

**Deep dives you can own**

- **Why scale on lag, not CPU:** the work is mostly downloading, extracting and writing, so CPU can stay low while the backlog grows. Lag is the work waiting, which is exactly SLA risk.
- **Duplicates:** for some product lines we ignored duplicate collections using a status field.
- **Claim check:** big files in object storage, small pointers and metadata in messages and the index.
- **Extensibility:** a new product line = a new parser with its schema (Strategy pattern).

**General improvements (say "I'd add", not "we had")**

- A dead-letter queue and an automatic **reconciliation job** instead of a manual check.
- **Manual uploads first:** a separate high-priority queue, because a person is waiting for those.
- **Autoscaling limits:** cap replicas at the partition count (extra consumers sit idle) and add a cooldown so scaling doesn't flap.
- **Per-stage time budgets** (download, extract, parse, write, publish) and p99, so a breach shows *where*.
- **Backpressure:** if storage slows, more workers make it worse; slow intake and keep urgent work flowing.
- Distributed tracing, and a schema registry.

**Failures (general practice):** acknowledge a message only after every write succeeds, so a crashed worker's message is redelivered; reprocessing is then safe because output paths and document IDs are fixed per collection; liveness probes restart stuck workers.

**Say in the interview:** "I ran this kind of pipeline: queue in, workers scaled on lag, Parquet to object storage, metadata to Elasticsearch and Kafka, with a five-minute SLA tracked in Grafana."

---

### Design 7: File storage and sync (Dropbox / Google Drive)

**In one line:** split files into chunks identified by their hash, upload only the chunks the server doesn't have, and keep file metadata separate from the chunk store.

**Requirements**

- **Functional:** upload/download any size; sync across devices; version history; sharing; resume interrupted uploads; offline edits.
- **Non-functional:** never lose data; efficient on slow networks; sync within seconds.

**Estimates:** 50 M users × 10 GB = 500 PB logical; dedup and compression cut physical storage a lot; most edits change a small part of a file.

**API**

- `POST /files/{path}/upload-session {chunkHashes[]}` → `{missingChunks[], uploadUrls[]}`
- `PUT <pre-signed URL>` (each missing chunk, straight to storage)
- `POST /files/{path}/commit {baseVersion, chunkHashes[]}` → `{version}` or `409 conflict`
- `GET /changes?cursor=…` (long poll) → changed files

**Data model**
```
files(file_id, owner_id, path, latest_version, deleted)
versions(file_id, version, chunk_hashes[], size, modified_by, created_at)
chunks(hash PK, storage_location, ref_count)
shares(file_id, user_id, permission)
```

**Architecture**
```
 ┌────────────── Client app ─────────────────┐
 │ watcher → chunker (4 MB) → hash (SHA-256) │
 │ local DB of synced state                  │
 └───┬──────────────────┬──────────────▲─────┘
     │ ① metadata       │ ③ chunks     │ ⑤ "file changed"
     ▼                  ▼              │
 ┌──────────────┐   ┌──────────────┐  ┌──────────────────┐
 │ Metadata API │   │ Object store │  │ Notification svc │
 │ ② "which     │   │ (chunks by   │  │ (long poll /     │
 │ chunks are   │   │  hash)       │  │  WebSocket)      │
 │ missing?"    │   └──────────────┘  └────────▲─────────┘
 │ ④ commit     │                              │
 └──────┬───────┘── change event ──► Kafka ────┘
        ▼
 ┌──────────────────────┐
 │ Metadata DB (SQL,    │  files, versions, chunks, shares
 │ sharded by owner)    │
 └──────────────────────┘
```

**How it works (upload and sync)**

1. The client notices a change, splits the file into chunks and hashes each.
2. It sends the hash list; the server replies with only the hashes it doesn't already have (**dedup**: a chunk seen before, by anyone, isn't uploaded again).
3. The client uploads the missing chunks straight to object storage using pre-signed URLs.
4. It **commits** a new version: one transaction that saves the chunk list. Only now does the new version exist.
5. Other devices get "file changed", download the new chunk list, and fetch only chunks they lack.

**Deep dives**

- **Fixed vs content-defined chunking:** inserting one byte at the start shifts every fixed-size chunk. Content-defined chunking (boundaries chosen by a rolling hash) keeps most chunks the same.
- **Conflicts:** commit includes `baseVersion`; if someone else committed first, `409` → keep both ("conflicted copy") or merge.
- **Resume:** chunks already uploaded don't need resending.
- **Garbage collection:** when versions expire, decrement chunk `ref_count`; delete chunks at zero (carefully, after a delay).
- **Security:** encryption at rest; dedup across users can leak "this file exists", so some systems dedup only per user.

**Failures:** upload interrupted → resume; commit fails → chunks are orphans, cleaned by GC; metadata DB is the source of truth and is replicated.

**Say in the interview:** "Metadata and data are separate: small transactional metadata in SQL, immutable chunks by hash in object storage. Hashes give me delta sync, dedup and integrity checks for free."

---

### Design 8: Object storage service (S3-like) ⭐ storage companies

**In one line:** a metadata service maps bucket+key to where the data lives; data is erasure-coded across independent failure domains; an object becomes visible only after its data is durable.

**Requirements**

- **Functional:** create bucket; PUT/GET/DELETE object; LIST by prefix; multipart upload; versioning.
- **Non-functional:** 11 nines durability; high availability; objects from bytes to TBs; read-after-write consistency.

**Estimates:** 100 PB, 100 B objects → average 1 MB; metadata ~1 KB per object = 100 TB of metadata, so metadata must be partitioned too.

**API:** `PUT /{bucket}/{key}`, `GET /{bucket}/{key}`, `DELETE ...`, `GET /{bucket}?prefix=logs/&continuation-token=…`, multipart: initiate → upload parts → complete.

**Data model**
```
buckets(bucket, owner, region, policy, versioning)
objects(bucket, key, version_id, size, etag(checksum), placement_id, created_at)   ← sorted by key for LIST
placements(placement_id, [node, disk, fragment#] × 14)                               ← e.g. 10 data + 4 parity
```

**Architecture**
```
 Client ──► ┌──────────────────────────┐
            │ Front-end / API layer    │ ① auth, request routing
            └──┬───────────────┬───────┘
               │ ② where to    │ ④ stream data
               ▼    write?     ▼
 ┌──────────────────────┐   ┌──────────────────────────────────────────┐
 │ Placement service    │   │ Data nodes (disks in racks / AZs)        │
 │ (cluster map, picks  │   │  ③ data split + erasure-coded:           │
 │  nodes across racks) │   │     10 data + 4 parity fragments         │
 └──────────────────────┘   │     spread over 14 failure domains       │
               │            └──────────────────────────────────────────┘
               ▼ ⑤ write metadata LAST
 ┌──────────────────────────────────────────┐
 │ Metadata service: partitioned by         │
 │ (bucket, key) range, each partition      │
 │ replicated with Raft                     │
 └──────────────────────────────────────────┘
 - - - Background: scrubber (verify checksums) · repair (rebuild lost fragments) · GC (orphans)
```

**How it works**

- **PUT:** stream in → split and encode → write fragments to the chosen nodes → once enough are durable, write the metadata entry → return `200`. Because metadata is last, nobody can see a half-written object.
- **GET:** read metadata → fetch any 10 of the 14 fragments (in parallel) → decode → stream out.
- **LIST:** a range scan on the metadata partition, sorted by key.
- **DELETE:** mark in metadata (or add a delete marker if versioned); fragments are freed later by GC.

**Deep dives**

- **Erasure coding vs replication:** 3 copies = 3× storage and survives 2 failures; 10+4 coding = 1.4× storage and survives 4. Small objects may use replication (coding overhead isn't worth it).
- **Durability:** fragments in independent failure domains (disk, node, rack, AZ), and **fast repair**: the shorter a fragment is missing, the lower the chance of more failures meanwhile.
- **Integrity:** checksum per fragment, verified on read and by a background scrubber.
- **Multipart:** large files upload in parallel parts; complete stitches them; abandoned uploads expire.
- **Hot keys/prefixes:** split metadata partitions automatically when one gets hot.

**Failures:** a disk dies → repair rebuilds its fragments elsewhere; a node is slow → read from other fragments; metadata leader dies → Raft elects another.

**Say in the interview:** "Metadata and data are separate services. Data is erasure-coded across failure domains, and metadata is written last, which gives read-after-write. I worked with Dell ECS object storage and OneFS, which also uses erasure-coded protection."

---

### Design 9: Search autocomplete (typeahead)

**In one line:** precompute the top suggestions for every prefix into an in-memory trie, rebuild it from query logs, and serve each keystroke in milliseconds.

**Requirements**

- **Functional:** top 5–10 completions per prefix, ranked by popularity; recent trends; filter offensive terms.
- **Non-functional:** < 100 ms end to end (users type fast); very high read rate; suggestions can be a few minutes or hours old.

**Estimates:** 10 M users × 10 searches × ~6 keystrokes = 600 M requests/day ≈ 7 K/s average; with debouncing, far fewer.

**API:** `GET /suggest?q=ora&lang=en` → `["oracle", "oracle cloud", ...]`

**Data model**
```
Trie node: { children, topK: [(query, score) × 10] }      ← precomputed per prefix
Aggregates: query_counts(query, window, count)            ← from logs, time-decayed
```

**Architecture**
```
 ONLINE
 Browser (debounce ~150 ms) ──► CDN / edge cache (popular prefixes)
                                   │ miss
                                   ▼
                        ┌──────────────────────────┐
                        │ Suggestion service       │  trie in memory,
                        │ (sharded by prefix)      │  O(prefix length) lookup
                        └──────────▲───────────────┘
                                   │ load new snapshot
 OFFLINE / NEAR-REAL-TIME          │
 Search logs ──► Kafka ──► Aggregator (Spark/Flink: counts, time decay, filters)
                                   ──► Trie builder ──► snapshot in object storage
```

**How it works**

1. Every search is logged to Kafka.
2. An aggregation job counts queries over time windows, giving recent ones more weight.
3. A builder creates a trie where **each node already stores its top 10**, filters bad terms, and saves a snapshot.
4. Suggestion servers load the new snapshot and swap it in.
5. A request walks down the trie by the prefix and returns that node's list: no searching at request time.

**Deep dives:** sharding by prefix range (beware "s" is far bigger than "x"; split by load); trending terms via a short-window stream path merged in; personalisation by mixing in the user's history on the client or a second lookup; typo tolerance is a separate fuzzy service.

**Failures:** a shard down → replicas; builder fails → keep serving the previous snapshot (stale is fine).

**Say in the interview:** "Do the work offline: each trie node stores its top-K, so serving is just walking the prefix."

---

### Design 10: Distributed key-value store / cache (Dynamo-style)

**In one line:** spread keys on a hash ring, replicate each key to N nodes, use read/write quorums for tunable consistency, and store data in an LSM tree.

**Requirements**

- **Functional:** `put(key, value)`, `get(key)`, `delete(key)`.
- **Non-functional:** always writable (highly available); scales by adding nodes; tunable consistency; low latency.

**Data model:** key → value + version (vector clock or timestamp).

**Architecture**
```
                     Hash ring (virtual nodes)
                 ┌─────── A ───────┐
               F                     B       key K hashes here ──► stored on
              │                       │      the next N=3 nodes: B, C, D
               E                     C
                 └─────── D ───────┘

 Client ──► Coordinator node (any node; knows the ring via gossip)
               │ write to B, C, D in parallel
               │ success when W=2 reply;  read from R=2, return newest
               ▼
 Each node's storage engine (LSM tree):
   write → commit log (WAL) → memtable (RAM) → flush to SSTable files → compaction
   read  → memtable → Bloom filters → SSTables
 - - - Gossip (membership, failure detection) · hinted handoff · Merkle-tree anti-entropy
```

**How it works**

1. **Partitioning:** hash the key onto the ring; walk clockwise to find the owner. Virtual nodes give each server many small ranges, so load spreads evenly and adding a node moves little data.
2. **Replication:** store on the next N distinct nodes.
3. **Quorums:** wait for W writes and R reads. If `R + W > N`, a read overlaps the latest write (for example N=3, W=2, R=2).
4. **Node down:** another node keeps the write with a hint and hands it back later (**hinted handoff**).
5. **Repair:** reads that see different versions fix the stale copy (**read repair**); background **Merkle trees** find and fix differences cheaply.
6. **Conflicts:** last-write-wins (simple, can lose an update) or vector clocks (keeps both, the app merges).

**LSM tree in one line:** append writes in memory and to a log, flush sorted files, merge them in the background; writes are fast, and Bloom filters keep reads fast.

**For a cache (Redis-like):** in memory, eviction (LRU/LFU), TTL, primary + replica for failover, hash slots for sharding.

**Failures:** node down → hinted handoff + quorum still met; network partition → stay available and reconcile later (AP), or reject writes without a quorum (CP), your choice per use case.

**Say in the interview:** "Consistent hashing for partitioning, N replicas with quorum, and an LSM engine. `R + W > N` is the knob between consistency and availability."

---

### Design 11: Web crawler

**In one line:** a URL frontier hands out URLs politely (per host), fetchers download pages, and dedup stops the crawler from repeating URLs or content.

**Requirements:** crawl 1 B pages/month; respect robots.txt and per-site rate; avoid duplicates and traps; store pages for indexing; revisit pages that change.

**Estimates:** 1 B pages/month ≈ 400 pages/s; 100 KB each → 100 TB/month.

**Data model**
```
frontier: priority queues + one queue per host (next_fetch_time)
seen_urls: Bloom filter + URL store (normalised URL → last_crawled, hash)
pages: object storage (raw HTML, compressed); metadata DB (url, status, fetched_at, content_hash)
```

**Architecture**
```
 Seed URLs
     ▼
 ┌──────────────────────────────────────────────┐
 │ URL frontier                                 │
 │  front queues: by priority (importance)      │
 │  back queues : one per host, with delays     │◄───────────────┐
 └──────────────────┬───────────────────────────┘                │
                    ▼ ①                                          │ ⑥ new URLs
 ┌──────────────────────────┐   robots.txt cache, DNS cache       │ (normalised,
 │ Fetchers (async, many)   │◄──────────────────────────          │  unseen only)
 └──────────┬───────────────┘                                     │
            ▼ ②                                                   │
 ┌──────────────────────────┐ ③ content seen? (SimHash) ──► drop  │
 │ Parser / link extractor  ├──────────────────────────────────────┤
 └──────────┬───────────────┘ ⑤ URL seen? (Bloom filter) ──► drop  │
            ▼ ④                                                    
 Object storage (pages) ──► Indexer
```

**How it works:** the frontier picks the next URL whose host is allowed now → fetch (check robots.txt, use cached DNS) → skip near-duplicate content → store the page → extract links → normalise and drop URLs already seen → add new ones to the frontier.

**Deep dives:** partition the frontier by **host hash** so one worker owns a host (politeness is easy); traps (endless calendars) → depth and per-host page limits; revisit important or fast-changing pages more often; checkpoint the frontier so a crash doesn't restart the crawl.

**Failures:** fetcher dies → its URLs return to the frontier after a timeout; site slow → back off that host only.

**Say in the interview:** "Politeness and dedup are the core: per-host queues with delays, a Bloom filter for URLs, and content fingerprints for near-duplicates."

---

### Design 12: Price tracker / AI shopping assistant at scale (YOUR extension, scaled up)

**Prompt:** "How would your extension work for 10 million users?"

**In one line:** stop doing work per user: fetch each product's price once for everyone, cache LLM analyses per product, and fan out price-drop events to watchers.

**Today:** the extension parses pages client-side; prices are stored locally in `chrome.storage.local`; a background alarm re-checks watched products; a FastAPI backend (on Render) calls OpenAI with per-install tokens, daily limits and a monthly spend cap.

**Architecture at scale**
```
 Extension (10 M users)
   │ ① analyse / chat / match          ▲ ⑦ price-drop notification
   ▼                                   │
 ┌──────────────────────────┐   ┌───────────────────────┐
 │ API gateway: install     │   │ Notification service  │
 │ token, quotas, spend cap │   └──────────▲────────────┘
 └───────┬──────────────────┘              │ ⑥ fan out to watchers
         ▼                                 │
 ┌──────────────────────┐ ② cache hit? ┌──────────────────────┐
 │ Analysis service     ├─────────────►│ Cache: product +     │
 │                      │◄─────────────┤ review-set hash      │
 └───────┬──────────────┘   miss       └──────────────────────┘
         ▼ ③ queue expensive work
   Kafka ──► LLM workers ──► LLM gateway (model routing, budget breaker) ──► OpenAI
                                                                           
 ┌──────────────────────┐ ④ one fetch per product ┌──────────────────────┐
 │ Price scheduler      ├────────────────────────►│ Fetchers + parsers   │
 │ (deduped watchlist)  │                         │ (JSON-LD → state →   │
 └──────────────────────┘                         │  DOM fallbacks)      │
                                                  └─────────┬────────────┘
                     ⑤ price history (time-series DB) ◄─────┘ + "price changed" event ──► Kafka
```

**How it works**

1. Users call the API with their install token; the gateway enforces quotas and the spend cap.
2. Most users look at popular products, so an analysis cached by **product + review-set hash** serves many people.
3. Misses go through a queue to LLM workers, using a cheaper model for simple tasks.
4. Watched products are deduplicated: 50,000 people watching one phone → **one** scheduled fetch.
5. Prices go to a time-series store; a change creates an event.
6. The notification service sends the drop to everyone watching.

**Deep dives:** scraping robustness (a daily canary per site layout, alerts on extraction failure rate); evals in CI before any model change; privacy (personal data stays on the device; only product URLs and review text are sent).

**Trade-off to state:** "Client-side parsing avoids server-side scraping costs and blocks, but a layout change breaks every client at once, so I need fast update rollout and server-side monitoring."

---

### Design 13: Payment system

**In one line:** every request has an idempotency key, every money movement is a balanced double-entry ledger record, and a daily reconciliation proves you match the payment provider.

**Requirements**

- **Functional:** pay, refund, check status; integrate payment providers (PSPs); notify merchants.
- **Non-functional:** **correctness above speed**: never double-charge, never lose money; full audit trail; strong consistency.

**API**

- `POST /v1/payments {amount, currency, orderId, method}` + header `Idempotency-Key` → `{paymentId, status}`
- `POST /v1/payments/{id}/refund {amount}`
- PSP webhook: `POST /v1/psp/events` (signature verified)

**Data model**
```
payments(payment_id, idempotency_key UNIQUE, order_id, amount, currency, status, psp_ref)
ledger_entries(entry_id, txn_id, account_id, debit, credit, created_at)   ← append-only
   rule: for each txn_id, total debits = total credits
outbox(event_id, payload, published)                                      ← same DB transaction
```

**Architecture**
```
 Client ──► ┌────────────────────────┐ ① seen this Idempotency-Key? → return stored result
            │ Payment API            │
            └──────────┬─────────────┘
                       ▼
            ┌────────────────────────┐  ② CREATED → AUTHORISED → CAPTURED → SETTLED
            │ Payment service        │     (or FAILED / REFUNDED)
            │ (state machine)        │
            └──┬──────────────┬──────┘
   ③ call PSP  │              │ ④ one DB transaction:
               ▼              ▼    payment status + ledger entries + outbox row
 ┌───────────────────┐  ┌───────────────────────────────┐
 │ PSP (Stripe,      │  │ Payments DB (SQL, ACID)       │
 │ Razorpay, bank)   │  └───────────────┬───────────────┘
 └───────┬───────────┘                  │ ⑤ outbox relay
         │ ⑥ webhook (async result)     ▼
         ▼                         Kafka ──► orders, notifications, analytics
   Webhook handler (verify signature, dedupe by event ID)
 - - - Nightly reconciliation: compare ledger vs PSP settlement report → flag mismatches
```

**How it works**

1. The API checks the idempotency key. A retry of the same request returns the first result: no double charge.
2. A payment moves through clear states; only valid transitions are allowed.
3. The service calls the PSP, passing its own idempotency key too.
4. Status, ledger entries and an outbox event are saved in **one transaction**.
5. A relay publishes outbox rows to Kafka, so "saved" and "announced" can't disagree.
6. Many PSP results arrive later by webhook: verify the signature, ignore duplicates, accept only valid state changes.
7. Every night, compare the ledger with the PSP's report.

**Deep dives**

- **Double-entry:** paying ₹500 is two rows: customer account −500, merchant account +500. Balances are sums of rows, never edited numbers.
- **Timeouts:** if the PSP times out, the payment is *unknown*, not failed. Query the PSP before retrying.
- **Card data:** use the PSP's tokenisation so card numbers never touch your system (smaller PCI-DSS scope).

**Failures:** PSP down → queue and retry, or route to a backup PSP; webhook lost → reconciliation or status polling catches it; DB failover → idempotency keys make retries safe.

**Say in the interview:** "Idempotency keys, a state machine, double-entry ledger, the outbox pattern, and reconciliation. In payments, correctness beats latency."

---

### Design 14: Video streaming (YouTube / Netflix)

**In one line:** upload once, transcode into many qualities split into short segments, serve them from a CDN, and let the player switch quality per segment.

**Requirements:** upload; process; watch on any device and network; resume; recommendations (high level). Smooth playback, low start time, huge read traffic.

**Estimates:** 500 hours uploaded per minute (YouTube scale); each stored in ~6 qualities; most traffic is from a small set of popular videos, so the **CDN** carries the load.

**Data model**
```
videos(video_id, owner_id, title, status, duration, created_at)
renditions(video_id, resolution, codec, manifest_path)
Segments in object storage: /videos/{id}/{720p}/seg_0001.ts …  + manifest.m3u8
```

**Architecture**
```
 UPLOAD
 Creator ──► ① pre-signed URL (resumable) ──► Object storage (raw video)
                                               │ ② "uploaded" event
                                               ▼
 ┌──────────────────────────────────────────────────────────────┐
 │ Transcoding pipeline (a DAG of workers)                      │
 │  ③ split into chunks → transcode in parallel                 │
 │     (1080p, 720p, 480p…, H.264/AV1) → thumbnails             │
 │  ④ package into HLS/DASH segments (2–10 s) + manifests       │
 └──────────────────────────────┬───────────────────────────────┘
                                ▼
                      Object storage (segments) ──► ⑤ CDN edges worldwide

 WATCH
 Viewer ──► API (metadata, auth, signed URLs) ──► ⑥ player gets the manifest from the CDN
        ◄── ⑦ downloads segments; picks quality per segment from measured bandwidth (ABR)
 View events ──► Kafka ──► view counts, watch history, recommendations
```

**How it works:** upload goes straight to storage; a pipeline splits and transcodes in parallel (so a 2-hour film doesn't take 2 hours); segments and manifests go to storage and the CDN; the player downloads a manifest, then segments, switching quality as the network changes (**adaptive bitrate**).

**Deep dives:** CDN hit ratio and pre-positioning popular content near users; transcoding cost (only encode rarely-watched videos in fewer qualities); resumable uploads; DRM and signed URLs; live streaming uses the same segments but with seconds of delay.

**Failures:** a transcoding task fails → retry that chunk only; CDN edge down → another edge; origin protected by the CDN's caching.

**Say in the interview:** "Segments plus manifests plus a CDN: the backend is mostly a transcoding pipeline and metadata, and the CDN serves almost all bytes."

---

### Design 15: Ride sharing (Uber / Ola)

**In one line:** drivers stream their location into a geo-index; a ride request finds nearby free drivers, offers the trip to one at a time, and a trip state machine tracks it to payment.

**Requirements**

- **Functional:** riders request rides; see nearby cars and ETA; match to a driver; live tracking; fare and payment.
- **Non-functional:** matching within seconds; a driver is never given two rides; location updates are frequent but each one is disposable.

**Estimates:** 1 M active drivers sending location every 4 s → 250 K updates/s (keep only the latest in memory).

**Data model**
```
driver_location (in memory/Redis): cell_id → set of driver IDs; driver_id → (lat, lng, status, updated_at)
trips(trip_id, rider_id, driver_id, status, pickup, drop, fare, created_at)   ← SQL
status: REQUESTED → DRIVER_ASSIGNED → ARRIVED → IN_PROGRESS → COMPLETED / CANCELLED
```

**Architecture**
```
 Driver app ──WS──► ┌──────────────────┐ ① location every 4 s
                    │ Location service ├──► Geo-index (Redis GEO / H3 cells)
                    └────────┬─────────┘──► Kafka (location stream: ETA, surge, analytics)
                             │
 Rider app ──► API ──► ┌─────▼────────────┐ ② find free drivers in nearby cells
                       │ Matching service │ ③ rank by ETA
                       └─────┬────────────┘ ④ offer to best driver (15 s timeout → next)
                             │ ⑤ driver accepts: compare-and-set status FREE → BUSY
                             ▼
                       ┌──────────────────┐
                       │ Trip service     │ state machine, SQL
                       └─────┬────────────┘
                             ▼ ⑥ live updates to both apps (WebSocket)
                       Pricing (surge by cell) · Payments on completion
```

**How it works:** drivers update their location; the city is split into cells (geohash or H3 hexagons) so "nearby" means "this cell and its neighbours"; matching ranks candidates by ETA and offers the ride; the accept is an atomic **compare-and-set** on the driver's status, so two rides can't win the same driver; the trip service tracks the trip and charges at the end.

**Deep dives:** surge = demand ÷ supply per cell; ETA uses road graphs, not straight lines; location data is kept briefly (only the latest matters for matching); shard by city/region because most traffic is local.

**Failures:** driver app disconnects → mark unavailable after missed heartbeats; matching service crash → request re-queued; payment fails → trip completed, payment retried.

**Say in the interview:** "A geo-index of cells for nearby search, and a compare-and-set on driver status so a driver can't be double-booked."

---

### Design 16: Collaborative document editing (Google Docs)

**In one line:** every edit is an operation; a session server for each document orders operations and transforms concurrent ones (OT), or clients merge with CRDTs; the operation log plus snapshots give history.

**Requirements:** many people edit the same document at once; everyone sees changes within ~100 ms; nobody's edit is lost; cursors and presence; version history; offline edits.

**Data model**
```
documents(doc_id, title, owner, latest_snapshot_version)
operations(doc_id, version, user_id, op, created_at)    ← append-only log
snapshots(doc_id, version, content)                      ← every ~100 ops
```

**Architecture**
```
 Editor A ──WS──┐                                  ┌──WS── Editor B
                ▼                                  ▼
          ┌────────────────────────────────────────────┐
          │ Collaboration service                      │
          │ one owner server per document              │
          │ ① receive op (based on version v)          │
          │ ② transform against ops since v (OT)       │
          │ ③ assign version v+1, broadcast to all     │
          └───────┬────────────────────────┬───────────┘
                  ▼ ④ append               ▼ presence, cursors (in memory)
          Operation log (DB)  ──► Snapshotter ──► Snapshots (object storage)
 Routing: doc_id ──► owner server (consistent hashing / lease in a coordinator)
```

**How it works:** A types "x" at position 5 while B deletes position 2. If the server applied A's insert at 5 unchanged, it would land one place too far right, because B's delete shifted the text. **OT transforms** A's operation to position 4. One server per document makes the order simple. **CRDTs** give each character a unique, ordered ID so any order of applying edits gives the same result: no central transform needed, good for offline/peer-to-peer, but more metadata.

**Deep dives:** snapshot + replay for loading big documents; offline edits are queued and transformed on reconnect; permissions checked per operation; comments as separate anchored objects.

**Failures:** the owner server dies → another server takes the lease, loads the latest snapshot + log, clients reconnect and resend unacknowledged ops.

**Say in the interview:** "Edits are operations, ordered by one owner per document and transformed with OT; CRDTs are the alternative when there's no central server."

---

### Design 17: Metrics monitoring and alerting system (Prometheus-like)

**In one line:** collect numeric samples with labels, store them compressed in a time-series database, query them over windows, and evaluate alert rules continuously.

**Requirements:** collect metrics from thousands of services; dashboards; alerts within a minute; keep 15 days at full detail, a year at lower detail.

**Estimates:** 10,000 hosts × 1,000 series × one sample per 15 s ≈ 670 K samples/s; ~1.5 bytes per sample after compression.

**Data model**
```
series = metric name + labels:  http_requests_total{service="api", status="500"}
sample = (timestamp, value)
Inverted index: label value → series IDs  (to find series fast)
Storage: 2-hour blocks of compressed chunks → older blocks downsampled → object storage
```

**Architecture**
```
 Services / exporters (/metrics) ◄── ① scrape every 15 s ── ┌──────────────────────┐
                                                            │ Collectors           │
                                                            │ (2 replicas = HA)    │
                                                            └──────────┬───────────┘
                                                                       ▼ ② append
                                            ┌─────────────────────────────────────────┐
                                            │ Time-series DB: WAL → in-memory head    │
                                            │ → compressed blocks; label index        │
                                            └───┬───────────────────────────┬─────────┘
                                                │ ③ queries                 │ ⑤ old blocks
                                                ▼                           ▼
                           Dashboards (Grafana) ◄── Query engine     Object storage (long-term,
                                                         ▲            downsampled: Thanos/Mimir)
                                                         │
                                  ④ Alert evaluator (rules every 30 s)
                                       ──► Alert manager (group, dedupe, silence, route)
                                       ──► PagerDuty / Slack / email
```

**How it works:** collectors pull (scrape) each target's metrics; samples are appended to a log and an in-memory head, then compressed into blocks; queries find series by labels and aggregate over time windows (for example error rate over 5 minutes); alert rules run on a timer; the alert manager groups related alerts so one incident isn't 500 pages.

**Deep dives:** **cardinality** (a label like `user_id` creates millions of series and kills the system: forbid it); pull vs push (pull knows when a target is down; push suits short jobs); retention tiers; SLO burn-rate alerts instead of raw thresholds.

**Failures:** one collector dies → the HA twin still scrapes; storage full → shorter retention; alert path monitored by a "dead man's switch" alert that should always fire.

**Say in the interview:** "Labels make it powerful and cardinality makes it fail, so I'd limit labels and alert on SLO burn rate."

---

### Design 18: Distributed job scheduler (compare with the OneFS Job Engine)

**In one line:** jobs live in a durable store; a leader-elected scheduler enqueues due jobs; workers lease them with heartbeats; fencing tokens stop a slow old worker from overwriting a newer run.

**Requirements:** run one-off and cron jobs; at-least-once; retries; priorities; see status and history; scale to millions of jobs per day; no single point of failure.

**Data model**
```
jobs(job_id, schedule (cron), payload, priority, max_attempts, timeout, owner)
runs(run_id, job_id, status, attempt, lease_owner, lease_expires_at, fencing_token, started_at, ended_at)
status: SCHEDULED → QUEUED → RUNNING → SUCCEEDED / FAILED / RETRYING / DEAD
```

**Architecture**
```
 Users / API ──► ┌───────────────────────────┐
                 │ Job API                   │──► Job store (SQL: jobs, runs)
                 └───────────────────────────┘          ▲
                                                        │ ① find due jobs
                 ┌───────────────────────────┐          │
                 │ Scheduler (leader elected │──────────┘
                 │ via etcd/ZooKeeper; a     │ ② create run + enqueue
                 │ standby takes over)       │──────────► Queue (by priority)
                 └───────────────────────────┘                 │
                                                                ▼ ③ lease (with token N)
                                        ┌────────────────────────────────────────┐
                                        │ Workers: heartbeat to extend the lease │
                                        │ ④ write result only if token == N      │
                                        └────────────────────────────────────────┘
   Lease expired (worker died) ──► run re-queued with token N+1 ──► another worker
   Failed max_attempts times ──► DEAD (dead-letter) ──► alert
```

**How it works:** only the **leader** scans for due jobs (so a job isn't scheduled twice); it records a run and enqueues it; a worker takes a **lease** for a time and keeps renewing it; if the worker dies, the lease expires and the run goes to another worker; each lease has a growing **fencing token**, and the store rejects results with an old token, so a "zombie" worker that wakes up late can't overwrite the new result.

**Deep dives:** jobs must be **idempotent** (at-least-once means they may run twice); priorities and fairness per tenant; missed schedules after downtime (run once now, or skip?); OneFS's Job Engine adds **impact policies** so maintenance jobs (rebalance, repair) don't starve customer I/O.

**Failures:** leader dies → a standby wins the election; queue down → scheduler retries enqueue; worker dies → lease expiry.

**Say in the interview:** "A leader schedules, workers lease, heartbeats extend leases, and fencing tokens make late workers harmless. Jobs must be idempotent."

---

### Design 19: Conversational analytics agent (natural language to SQL)

**In one line:** answer business questions by finding the right tables and definitions, generating SQL, checking it, running it read-only **as the user**, and letting code compute the numbers while the model explains them.

**Requirements**

- **Functional:** ask questions in plain English; follow-up questions; show the SQL, a chart and a written explanation; stream progress; thumbs up/down.
- **Non-functional:** correct numbers; users see only data they're allowed to; first progress within ~1 s; one tenant can't slow down others; every step traceable.

**Estimates:** 10,000 tenants, 200 K questions/day ≈ 2–3/s average; each run takes 5–30 s and several LLM calls, so the cost is in LLM tokens and query compute, not request count.

**API**

- `POST /v1/runs {conversationId, question}` + `Idempotency-Key` → `202 {runId}`
- `GET /v1/runs/{runId}/events` (Server-Sent Events: progress, SQL, rows, answer)
- `DELETE /v1/runs/{runId}` (cancel) · `POST /v1/runs/{runId}/feedback`

**Data model**
```
runs(run_id, tenant_id, user_id, conversation_id, status, created_at)
run_events(run_id, seq, type, data)                 ← lets a dropped stream resume
metadata(tenant_id, table, column, description, business_terms, embedding)
golden_questions(tenant_id, question, reference_sql)  ← for evaluation
feedback(run_id, rating, comment)
```

**Architecture**
```
 User ──► ┌──────────────────────────┐ ① verify token: user + tenant
          │ API gateway              │   rate limits per tenant
          └──────────┬───────────────┘
                     ▼
          ┌──────────────────────────┐ ② save run, return runId   ┌──────────────────┐
          │ Run service              ├───────────────────────────►│ Queue            │
          └──────────▲───────────────┘                            └────────┬─────────┘
                     │ ⑨ SSE events (resume with Last-Event-ID)            ▼
          ┌──────────┴───────────────┐                       ┌───────────────────────┐
          │ Event store              │◄──── progress ────────│ Agent workers         │
          └──────────────────────────┘                       │ ③ find tables/terms ──┼──► Metadata + vector index
                                                             │ ④ write SQL ──────────┼──► LLM gateway
                                                             │ ⑤ check SQL (parser)  │
                                                             │ ⑥ run read-only, AS   │
                                                             │   THE USER ───────────┼──► Query engine + row-level security
                                                             │ ⑦ compute numbers,    │
                                                             │   chart               │
                                                             │ ⑧ explain ────────────┼──► LLM gateway
                                                             └───────────────────────┘
 Traces for every step · Feedback ──► evaluation set ──► regression tests before releases
```

**How it works**

1. The gateway verifies the user and tenant from the token, never from the request body or prompt.
2. The run is saved and queued; the user gets a run ID and opens the event stream.
3. The agent finds the relevant tables, columns and business definitions (metadata search, by meaning and by keywords).
4. The LLM writes SQL using only that context.
5. A parser checks it: one SELECT, allowed tables only, a row limit. On an error, the agent repairs it at most twice.
6. The query runs **read-only with the user's identity**, so the database's row-level security applies.
7. Code computes totals and builds the chart; the model only explains the result ("code computes, the model narrates").
8. Every step is streamed and stored, so a reconnect continues where it stopped.

**Deep dives:** execution accuracy on a golden set as the main metric; clarifying questions when terms are ambiguous; caching metadata (safe) vs results (key must include tenant + permissions + data version); per-tenant quotas on tokens and query time; prompt injection handled by permissions, not by the prompt.

**Failures:** LLM provider slow → timeout, retry once, fall back to another model or a clear message; query too heavy → time limit and suggest a filter; worker dies → run resumes from saved events.

**Say in the interview:** "The two risks are a wrong number and a data leak. Code and the database produce every number, the query runs as the user, and I measure accuracy on a golden set before each release."

---

### Design 20: Model registry and deployment (MLOps)

**In one line:** store every trained model as an immutable version linked to the run that made it, point aliases like `champion` at versions, and deploy behind a stable endpoint with canary and instant rollback.

**Requirements**

- **Functional:** log experiments (parameters, metrics, files); register models; version, tag and alias them; deploy, update, roll back; monitor.
- **Non-functional:** a version never changes once created; rollback in seconds; full audit of who deployed what; tenant isolation.

**API (MLflow-style)**

- `POST /runs/create`, `POST /runs/log-metric`, `POST /registered-models/create`, `POST /model-versions/create`
- `POST /registered-models/alias {name, alias, version}`
- `POST /deployments {model, version, compute}` · `POST /deployments/{id}/rollback`

**Data model**
```
experiments(id, workspace_id, name) · runs(run_id, experiment_id, params, metrics, artifact_uri)
registered_models(name, workspace_id, description)
model_versions(name, version, run_id, artifact_uri, checksum, status)   ← immutable
aliases(name, alias, version)                                           ← "champion" → 7
deployments(id, endpoint, traffic: [{version: 7, weight: 95}, {version: 8, weight: 5}])
```

**Architecture**
```
 Notebook (MLflow client) ──► ┌───────────────────────────┐ ── metadata ──► SQL DB
                              │ Tracking + registry API   │                  (runs, versions,
                              │ (auth, workspace checks)  │                   aliases, audit)
                              └─────────────┬─────────────┘
                                            │ ① pre-signed URL
                                            ▼
                              Object storage (model files, checksums)

 Deploy ──► ┌───────────────────────────┐ ② validate: signature, scan, size, latency test
            │ Deployment controller     │ ③ start new version's pods, health check
            └─────────────┬─────────────┘ ④ shift traffic 5% → 25% → 100% (canary)
                          ▼
 Clients ──► Stable endpoint ──► Router ──► v7 pods (95%)
                                       └──► v8 pods (5%)
                          ▲
              Metrics (errors, latency, drift) ──► auto-rollback if worse
```

**How it works**

1. Training runs log parameters, metrics and files; large files go straight to object storage.
2. The best run is registered as a new **version** (immutable, with a checksum and a link to its run).
3. An alias (`champion`) points to the approved version; moving it is an audited action.
4. Deploying a version starts new pods, checks health, then shifts traffic gradually.
5. If errors or latency get worse, traffic goes back to the old version, which is still running or still stored. The endpoint address never changes, so clients don't notice.

**Deep dives:** two people moving the same alias → optimistic locking (version check); a model file can contain code (pickle), so scan and sandbox; serving must reload when an alias moves; drift monitoring triggers retraining; separate compute per deployment so one heavy model can't starve others.

**Failures:** upload half-finished → version stays "pending" until the checksum matches; new version bad → automatic rollback; registry down → serving keeps running the loaded model.

**Say in the interview:** "Versions are immutable, aliases are the movable pointers, the endpoint stays stable, and rollback is a traffic switch, not a rebuild."

---

### Design 21: Ticket booking (BookMyShow / IRCTC)

**In one line:** hold the chosen seats briefly with a time limit, take payment, then confirm; a seat can be held or booked by only one person at a time.

**Requirements**

- **Functional:** browse shows; see the seat map; select seats; pay; get a ticket; cancel.
- **Non-functional:** **never double-book a seat**; handle huge spikes when popular shows open; fair to users.

**Estimates:** a blockbuster opening: 1 M users trying for 50,000 seats in minutes → most requests must be absorbed before the database (waiting room, cached seat maps).

**API**

- `GET /shows/{id}/seats` → seat map (cached for a few seconds)
- `POST /holds {showId, seatIds}` → `{holdId, expiresAt}` or `409` (taken)
- `POST /bookings {holdId}` + payment → `{bookingId}`

**Data model**
```
shows(show_id, venue_id, start_time)
seats(show_id, seat_id, status: AVAILABLE | HELD | BOOKED, hold_id, hold_expires_at, version)
bookings(booking_id, user_id, show_id, seat_ids, payment_id, status)
```

**Architecture**
```
 Users ──► CDN (static pages) ──► ┌──────────────────────┐ ① queue users at peak
                                  │ Waiting room /       │
                                  │ rate limiter         │
                                  └──────────┬───────────┘
                                             ▼
                                  ┌──────────────────────┐ ② seat map from cache
                                  │ Booking service      │◄── Redis (seat map, short TTL)
                                  └──┬───────────────┬───┘
     ③ hold: one atomic update       │               │ ④ pay
     "AVAILABLE → HELD only if       ▼               ▼
      still available", 10 min TTL ┌──────────┐   ┌──────────────┐
                                   │ Seats DB │   │ Payment      │
                                   │ (SQL)    │   │ service      │
                                   └────▲─────┘   └──────┬───────┘
                                        │ ⑤ confirm HELD → BOOKED (same hold_id)
                                        └─────────────────┘
 - - - Expiry job: HELD past hold_expires_at → AVAILABLE again
```

**How it works**

1. At peak, a waiting room lets users in gradually.
2. The seat map is served from a cache (a few seconds stale is fine; the hold step is the real check).
3. Holding seats is one conditional update: `UPDATE seats SET status='HELD', hold_id=?, hold_expires_at=now()+10min WHERE show_id=? AND seat_id IN (…) AND status='AVAILABLE'`. If fewer rows changed than requested, release them and return `409`. All seats are held or none.
4. The user pays within the time limit.
5. Payment success turns `HELD` into `BOOKED` for that hold ID; if the hold expired first, refund.
6. An expiry job (or a check on read) frees holds that ran out.

**Deep dives:** optimistic (version/conditional update) vs pessimistic locking (`SELECT … FOR UPDATE`; simple but blocks at peak); Redis locks for holds are faster but the DB stays the source of truth; payment and booking in different services → a saga with compensation (refund if booking fails); fairness and bots → waiting room, captcha, per-user limits.

**Failures:** payment succeeds but the confirm fails → retry the confirm (idempotent by hold ID) or refund; booking service crash → holds expire on their own.

**Say in the interview:** "Seat state changes only with an atomic conditional update, holds expire on their own, and payment confirmation is idempotent by hold ID, so a seat can't be sold twice."

---

## Part 5: Deep-dive topics checklist (be ready for "what if…")

- **"What if traffic grows 10×?"** → find the bottleneck: stateless scale-out, cache, read replicas, shard, async via queues, CDN.
- **"What if this component dies?"** → replicas + failover, retries + idempotency, DLQ, graceful degradation.
- **"How do you keep the cache consistent?"** → TTL + invalidate on write; accept bounded staleness; versioned keys.
- **"Hot partition?"** → better key, salting, caching, splitting.
- **"Multi-region?"** → active-passive (simple) vs active-active (conflicts); data residency; latency-based routing.
- **"How do you monitor it?"** → golden signals (latency, traffic, errors, saturation) + business SLIs + consumer lag + alerts on SLO burn rate.
- **"How do you deploy safely?"** → canary/blue-green, feature flags, automatic rollback.
- **"Security?"** → authN/Z at the gateway, TLS everywhere, least privilege, secrets in a vault, rate limits, input validation.
- **"Cost?"** → caching, tiered storage, autoscaling to zero, right-sizing, LLM cost controls.

## Quick revision

- Framework: requirements → estimates → API → data model → HLD → deep dives → wrap-up. You lead.
- Numbers: 10⁵ s/day; 1 M/day ≈ 12 QPS; latency ladder; 99.9% ≈ 8.8 h/year.
- Building blocks + why each exists.
- Know cold: URL shortener, rate limiter, notifications, chat, news feed (hybrid fan-out), **telemetry pipeline (yours)**, Dropbox (chunking + dedup + metadata/block split), **S3-like store (EC + metadata service)**, typeahead (trie with top-K), Dynamo KV (consistent hashing + quorum + LSM), crawler (politeness + dedup), **your extension at scale**, payments (idempotency + ledger), video (segments + CDN), ride sharing (geo cells + compare-and-set), Docs (OT/CRDT), metrics (TSDB + cardinality), job scheduler (leases + fencing), **NL-to-SQL agent**, **model registry**, ticket booking (seat hold with TTL).
