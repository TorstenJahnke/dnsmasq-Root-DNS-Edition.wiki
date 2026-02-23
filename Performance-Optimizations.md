# Performance Optimizations

Several optimizations in the RootDNS edition reduce latency and improve throughput for iterative resolution.

---

## TTL from Referral NS Records

The delegation cache stores entries with the **actual TTL from NS referral responses** instead of a fixed default.

**Why this matters:**
- Popular TLD delegations (e.g., `.com`, `.net`) typically have long TTLs → stay cached longer
- Stale entries expire naturally based on the authoritative server's intent
- No need for manual TTL tuning

**Behavior:**
- Dynamic entries (learned during resolution): TTL from the NS referral response
- Pre-loaded entries (from `--with-root-zone`): TTL from the zone file, capped at 7 days

---

## CNAME Additional Section Shortcut

When following CNAME chains, the resolver checks if the referral response already contains the target A/AAAA records in its **Additional section**.

```
Normal CNAME resolution:
  1. Query example.com → CNAME cdn.provider.com
  2. Start new delegation chain for cdn.provider.com  ← extra round-trips
  3. Resolve cdn.provider.com → A 1.2.3.4

With Additional Section shortcut:
  1. Query example.com → CNAME cdn.provider.com
     Additional section already contains: cdn.provider.com A 1.2.3.4  ← use directly
  2. Done — no extra round-trips needed
```

This optimization is especially effective for **CDN patterns** where authoritative servers proactively include the resolved CNAME target in the Additional section.

---

## Async NS Resolution

When the iterative resolver encounters **out-of-bailiwick NS names** — nameserver hostnames without accompanying glue records (IP addresses) — it must resolve those names before continuing the delegation chain.

### The Problem

```
Delegation referral:
  example.com NS → ns1.other-domain.com  (no glue — IP unknown)

Before continuing, dnsmasq must resolve ns1.other-domain.com
This is a completely separate DNS lookup (a sub-query)
```

### Synchronous (default before RootDNS, or `--iterative-async=0`)

```
Client A query ──→ need ns1.other-domain.com IP
                   │
                   ├── BLOCKING: resolve ns1.other-domain.com
                   │   (event loop frozen — no other clients served)
                   │
                   ←── got IP, continue delegation
```

### Asynchronous (`--iterative-async=2`, default with RootDNS)

```
Client A query ──→ need ns1.other-domain.com IP
                   │
                   ├── dispatch async sub-query
                   │
                   ├── event loop continues:
                   │   ├── serve Client B query
                   │   ├── serve Client C query
                   │   └── ...
                   │
                   ←── async result arrives, continue Client A's delegation
```

### Tuning

| `--iterative-async` | Behavior | Recommendation |
|---------------------|----------|----------------|
| 0 | Synchronous — blocks event loop | Only for debugging |
| 1 | One async resolution at a time | Minimal overhead |
| **2** | **Up to 2 concurrent** | **Default — recommended** |
| 3–10 | Higher concurrency | Diminishing returns above 3 |

> **Note:** Out-of-bailiwick NS names can appear at any level of the delegation chain, not just at the root level. Async resolution is relevant in all modes (root hints, root zone, priming).

---

## Combined Effect

With all optimizations active and a warm delegation cache, a typical query flow looks like:

```
Cold cache (first query to a new domain):
  root → TLD → auth → answer                        ~60–150 ms

Warm delegation cache (subsequent queries in same zone):
  auth → answer                                      ~10–30 ms

Warm DNS cache (repeated query):
  cache hit → answer                                 <1 ms
```

Compared to a traditional forwarder setup:

```
Forwarder (always):
  dnsmasq → forwarder → answer                       ~20–80 ms
```

Once the delegation cache is populated, iterative resolution is often **faster** than using a forwarder because it goes directly to the authoritative server without an intermediary.
