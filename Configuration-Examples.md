# Configuration Examples

Ready-to-use configurations for common deployment scenarios. All examples are written for `/etc/dnsmasq.conf`.

---

## Full DNSSEC Validation (Recommended)

Resolves iteratively with full chain-of-trust validation. Signed domains receive the AD flag; bogus signatures return `SERVFAIL`.

```ini
# /etc/dnsmasq.conf — Full DNSSEC

forward-rootDNS
with-root-zone=/etc/dnsmasq/root.zone
no-resolv
no-hosts

# DNSSEC validation
dnssec
dnssec-check-unsigned
trust-anchor=.,20326,8,2,E06D44B80B8F1D39A95C0B0D7C65D08458E880409BBC683457104237C7F8EC8D
trust-anchor=.,38696,8,2,683D2D0ACB8C9B712A1948B27F741219298D0A450D612C483AF444A4C0FB2B16

# Cache sizing
cache-size=50000
deleg-cache-size=8192
```

**Use when:** Security and integrity are priorities. Enterprise deployments, security-sensitive networks.

---

## Maximum Performance (No DNSSEC)

Fastest possible resolution with DNSSEC records stripped from responses.

```ini
# /etc/dnsmasq.conf — Maximum Performance

forward-rootDNS
with-root-zone=/etc/dnsmasq/root.zone
wipe-dnssec

# Cache sizing
cache-size=50000
deleg-cache-size=8192
```

**Use when:** Performance is the priority, and the root zone is loaded from a trusted source. Reduces response size and processing overhead.

---

## Standard Iterative Resolution

Minimal configuration — resolves from root servers with built-in root server addresses.

```ini
# /etc/dnsmasq.conf — Standard Iterative

forward-rootDNS
cache-size=50000
```

**Use when:** Simple setup without a local root zone file. Good for getting started quickly.

---

## With CNAME Flattening

Clients see direct A/AAAA answers without any CNAME indirection.

```ini
# /etc/dnsmasq.conf — CNAME Flattening

forward-rootDNS
with-root-zone=/etc/dnsmasq/root.zone
cname-flattening

# Cache sizing
cache-size=50000
deleg-cache-size=8192
```

**Use when:** CDN-heavy environments where CNAME chains add unnecessary response size. Clients that don't handle long CNAME chains well.

---

## With CNAME Minimization

Collapse multi-hop CNAME chains to a single hop while keeping the final CNAME visible.

```ini
# /etc/dnsmasq.conf — CNAME Minimization

forward-rootDNS
with-root-zone=/etc/dnsmasq/root.zone
cname-minimization

# Cache sizing
cache-size=50000
deleg-cache-size=8192
```

**Use when:** You want shorter CNAME chains but still need the CNAME record visible to clients (e.g., for debugging or CDN visibility).

---

## With Custom Root Hints

Use a custom root hints file instead of built-in defaults.

```ini
# /etc/dnsmasq.conf — Custom Root Hints

forward-rootDNS
with-root-hints=/etc/dnsmasq/named.root
cache-size=50000
```

**Use when:** You maintain your own root hints file, or need to use specific root server addresses.

---

## Large-Scale Deployment (ISP / Enterprise)

High-capacity configuration for networks with many clients.

```ini
# /etc/dnsmasq.conf — Large Scale

forward-rootDNS
with-root-zone=/etc/dnsmasq/root.zone
no-resolv
no-hosts

# DNSSEC
dnssec
dnssec-check-unsigned
trust-anchor=.,20326,8,2,E06D44B80B8F1D39A95C0B0D7C65D08458E880409BBC683457104237C7F8EC8D
trust-anchor=.,38696,8,2,683D2D0ACB8C9B712A1948B27F741219298D0A450D612C483AF444A4C0FB2B16

# Large caches
cache-size=500000
deleg-cache-size=8192

# Higher async concurrency
iterative-async=3

# CNAME optimization
cname-flattening
```

**Use when:** ISP-scale deployments serving thousands of concurrent clients.

---

## Option Compatibility Matrix

| Option | Requires | Conflicts with |
|--------|----------|----------------|
| `--forward-rootDNS` | — | `--server=` (forwarder mode) |
| `--with-root-zone` | `--forward-rootDNS` | — |
| `--with-root-hints` | `--forward-rootDNS` | — |
| `--with-root-priming` | `--forward-rootDNS` | — |
| `--wipe-dnssec` | `--forward-rootDNS` | `--dnssec` |
| `--cname-flattening` | `--forward-rootDNS` | `--cname-minimization` |
| `--cname-minimization` | `--forward-rootDNS` | `--cname-flattening` |
| `--iterative-async` | `--forward-rootDNS` | `--all-servers` |
| `--all-servers` | `--server=` | `--forward-rootDNS` |
