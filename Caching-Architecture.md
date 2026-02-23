# Caching Architecture

dnsmasq-Root uses **two independent caches** that work together to minimize network queries during iterative resolution.

---

## Overview

```
                    ┌─────────────────────────┐
                    │     Standard DNS Cache   │
  Client query ───→ │  (final A/AAAA/MX/...)   │ ──→ Cache hit? Return immediately.
                    └────────────┬────────────┘
                                 │ Cache miss
                                 ▼
                    ┌─────────────────────────┐
                    │    Delegation Cache      │
                    │  (NS paths per zone)     │ ──→ Delegation known? Skip to auth server.
                    └────────────┬────────────┘
                                 │ No delegation
                                 ▼
                    Start iterative resolution
                    from root / TLD servers
```

---

## Standard DNS Cache (`--cache-size`)

The existing dnsmasq answer cache stores **final resolved records** — A, AAAA, MX, CNAME, TXT, and other record types. When a cached answer exists and its TTL has not expired, no network query is needed.

### Sizing Guide

| `--cache-size` | Approx. RAM | Use Case |
|----------------|-------------|----------|
| 150 (default) | ~0.5 MB | Minimal / testing |
| 10,000 | ~2 MB | Small home network |
| **50,000** | **~10 MB** | **Recommended with `--forward-rootDNS`** |
| 500,000 | ~100 MB | Large network / ISP |
| 5,000,000 (max) | ~1 GB | Hard limit |

Each entry uses approximately **100–200 bytes** on average.

> **Note:** The `>10,000` warning is suppressed when `--forward-rootDNS` is active, since larger caches are beneficial for iterative resolution.

---

## Delegation Cache (`--deleg-cache-size`)

A **new cache** introduced by the RootDNS edition. It stores **NS delegation paths** — which nameservers are authoritative for which zones, along with their resolved IP addresses.

### What It Stores

```
Zone             Nameserver IPs
─────────────    ──────────────────────────────────
"com"         →  {192.5.6.30, 192.33.14.30, ...}
"example.com" →  {ns1.example.com → 93.184.216.34,
                  ns2.example.com → 93.184.216.35}
```

### How It Helps

A query for `mail.example.com` can skip both the root and `.com` TLD lookups if the `example.com` delegation is already cached:

```
Without delegation cache:
  root → .com TLD → example.com auth → answer  (3 round-trips)

With delegation cache (example.com cached):
  example.com auth → answer  (1 round-trip)
```

### Sizing Guide

| `--deleg-cache-size` | Approx. RAM | Notes |
|----------------------|-------------|-------|
| 64 (minimum) | ~0.1 MB | Small, many hash collisions |
| **4,096 (default)** | **~5.5 MB** | **Good for most deployments** |
| 8,192 | ~11 MB | Recommended with `--with-root-zone` |

Each entry supports up to **13 NS addresses** and uses approximately **1.4 KB**.

### TTL Behavior

- **Dynamic entries** (learned from referral responses): Use the TTL from the referral NS records, honoring the authoritative server's intended cache duration.
- **Pre-loaded entries** (from `--with-root-zone`): Use the TTL from the zone file, capped at **7 days**.

### With `--with-root-zone`

When the root zone is pre-loaded at startup, approximately **~1,500 TLD delegations** are inserted into the delegation cache (~2.1 MB regardless of bucket count). These entries are immediately available, eliminating root server queries from the first request.

---

## Cache Interaction

The two caches complement each other:

1. **Standard cache hit** → Return answer immediately, no network I/O.
2. **Standard cache miss, delegation cache hit** → Skip to the known authoritative server, resolve in 1 round-trip.
3. **Both caches miss** → Full iterative resolution from root (or TLD if root zone is loaded). Both caches are populated as a result.

### Example: First query for `www.example.com`

| Step | Action | Cache Effect |
|------|--------|-------------|
| 1 | Query root for `www.example.com` | — |
| 2 | Root refers to `.com` TLD servers | Delegation cache: `.com` → TLD IPs |
| 3 | Query `.com` TLD | — |
| 4 | TLD refers to `example.com` auth servers | Delegation cache: `example.com` → auth IPs |
| 5 | Query `example.com` auth server | — |
| 6 | Receive `www.example.com A 93.184.216.34` | Standard cache: `www.example.com` → A record |

### Example: Subsequent query for `mail.example.com`

| Step | Action | Cache Effect |
|------|--------|-------------|
| 1 | Standard cache: miss | — |
| 2 | Delegation cache: `example.com` → hit! | Skip root + TLD |
| 3 | Query `example.com` auth server directly | — |
| 4 | Receive `mail.example.com A 93.184.216.40` | Standard cache: `mail.example.com` → A record |

**Result:** 1 round-trip instead of 3.
