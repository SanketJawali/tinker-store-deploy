# TinkerStore — Load Testing & Performance Analysis

**Stack:** FastAPI · SQLAlchemy · Turso (libSQL) · Redis (cache-aside) · Docker Compose on EC2 t3.micro
**Tool:** `wrk`, against the live deployed instance over the public internet

## TL;DR

- **Cache is doing the heavy lifting.** At matched load (8 threads / 50 connections), cache-enabled throughput was **~320 req/s** vs. **~60 req/s** with cache disabled — a **~5x** difference.
- **The instance has a real ceiling.** Cache-enabled throughput plateaus around **~600 req/s** (listing endpoint) and **~810 req/s** (single-item endpoint) — pushing concurrency past that just adds latency and, eventually, timeouts/errors, not more completed work.
- **Fallback works as designed.** With Redis killed outright, the app never errored — it logged the failure and served correct data from the DB, confirmed by manual `curl` checks.
- **That resilience has a cost, and it's a flat one.** Cache-disabled throughput was ~60 req/s at **both** 50 and 100 connections — a sign the bottleneck is a fixed serial cost (per-request DB connection setup under `NullPool`), not something more concurrency would fix.
- **One crash, one open question.** A pooling-related panic (suspected libSQL, unconfirmed) forced a switch to `NullPool`, which fixed the crash but is the likely cause of the flat ~60 req/s ceiling above. Root cause is still under investigation.

---

## 1. Cache Enabled — Throughput & Latency

| Concurrency | `/api/product` (list) | `/api/product/{product_id}` (single) |
|---|---|---|
| t2/c10 | 118 req/s · p50 56ms · p99 180ms | 132–136 req/s · p50 ~48ms · p99 ~160–210ms |
| t8/c50 | 318–321 req/s · p50 172ms · p99 ~230ms | 414–421 req/s · p50 123ms · p99 ~220ms |
| t8/c100 | 485–520 req/s · p50 ~202ms · p99 255ms–788ms | 391–549 req/s · p50 ~218–252ms |
| t8/c200 | 499–601 req/s · p50 308–384ms · p99 435ms–1.30s | 544–779 req/s · p50 228–308ms · p99 434ms–1.17s |
| t8/c500 | 585–592 req/s · p50 ~670ms · p99 ~1.3s · **700+ timeouts** | 626–809 req/s · p50 ~631–666ms · p99 1.1–1.76s |
| t8/c1000 | *(not tested)* | 812–820 req/s · p50 ~1.16s · p99 ~1.94s · **2000+ read errors** |

**On payload shape:** the listing endpoint returns ~20 products per call (id, name, description, category, price, image URL), while the single-item endpoint returns one product but with a heavier schema (adds stock and reviews on top of the same fields). So the throughput gap isn't just "one item vs. many" — the list endpoint is serializing/transferring ~20x the records, while the single endpoint does one record but with review data attached (likely an extra query or join). Both point the same direction: the list endpoint carries more total work per request, consistent with its lower throughput ceiling.

**What this shows:** throughput scales cleanly with concurrency up to ~c200, then flattens hard — c500 delivers essentially the same throughput as c200 (listing) or c200/c500 for single-item, just at 2–3x the latency and with real timeouts/errors appearing. That's the classic queuing signature of a system that's hit its capacity ceiling: extra connections wait instead of completing faster. The single-item endpoint consistently out-throughputs the listing endpoint at every concurrency level (smaller payload, simpler query), and its ceiling sits meaningfully higher (~810 vs. ~600 req/s) — expected, given how much less work each request does.

## 2. The Crash, and Why NullPool

Under cache-disabled load at t8/c50, the server hit a **panic** and went down entirely — suspected (not confirmed) to originate in the `libsql` Rust client under concurrent pooled access. Investigation is ongoing.

**Mitigation:** switching SQLAlchemy to `NullPool` (a fresh DB connection per request/query, no reuse) stopped the crash. Server stayed up under the same load. Tradeoff: every DB-bound request now pays full connection-setup cost. Since cache-enabled reads rarely touch the DB at all, this pooling change is unlikely to have affected the cache-enabled numbers above — but that's an inference from the architecture, not something isolated and directly tested here.

## 3. Cache Disabled (NullPool) — `/api/product`

| Concurrency | Runs | Req/sec | p50 | p99 |
|---|---|---|---|---|
| t8/c50 | 5 | 59–63 req/s (tight cluster) | 680–724ms | 1.6–1.9s |
| t8/c100 | 3 | 58–63 req/s | 1.35–1.45s | ~2.0s (saturated) |

**The key finding:** throughput is *identical* at c50 and c100 — doubling connections bought nothing. That's not a concurrency problem, it's a **fixed serial bottleneck**: most likely the round-trip to open a brand-new connection to Turso for every single request under `NullPool`. Latency roughly doubles instead (680ms → 1.4s p50), meaning the extra connections just queue behind the same bottleneck rather than getting more done. Five repeated c50 runs landed within a tight 59–63 req/s band, and manual `curl` checks mid-test confirmed the responses were still correct — this is a reproducible ceiling, not noise.

## 4. Fault Tolerance — Confirmed

With Redis stopped, logs showed repeated `Redis get/set failed` warnings interleaved with `Cache miss - fetching from DB` — and `curl` checks during active load confirmed correct product data was still returned. **No errors surfaced to clients.** This directly validates the cache-aside design goal: Redis is treated as best-effort, not a hard dependency. (Note: this was only exercised at c50/c100 — fallback behavior at higher concurrency is untested.)

## 5. Bottom Line

The system behaves exactly as a cache-aside architecture should: **fast and scalable when the cache is healthy, slow but correct when it isn't.** The t3.micro instance has a real, repeatable throughput ceiling (~600–810 req/s depending on endpoint) reached around c200–c500, beyond which latency and errors climb instead of throughput. The cache-disabled path currently caps at a flat ~60 req/s — a cost of the `NullPool` mitigation, not a fundamental limit of database-only serving. Two open items before this can be called fully characterized: (1) root-causing the libSQL panic, and (2) re-measuring database-only throughput once pooling can be safely restored.
