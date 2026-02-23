# Command-Line Options

All options specific to the RootDNS edition. These can be used on the command line (`--option`) or in the configuration file (`option` without dashes).

---

## Core Options

### `--forward-rootDNS`

**Main switch.** Enables iterative resolution from root servers. Loads the 13 IANA root server addresses (A–M, IPv4 + IPv6). No `--server=` configuration needed.

```bash
dnsmasq --forward-rootDNS
```

> **Note:** When this option is active, dnsmasq operates as a full iterative resolver instead of a forwarder.

---

### `--with-root-hints=<path>`

Load root server addresses from a hints file instead of the built-in defaults. Uses the standard InterNIC [`named.root`](https://www.internic.net/domain/named.root) format.

```bash
dnsmasq --forward-rootDNS --with-root-hints=/etc/dnsmasq/named.root
```

Use this when you want to maintain your own root hints file or use a custom set of root servers.

---

### `--with-root-zone=<path>`

Pre-load the entire root zone into the delegation cache at startup. Eliminates root server queries entirely — every lookup starts directly at the TLD nameservers.

```bash
dnsmasq --forward-rootDNS --with-root-zone=/etc/dnsmasq/root.zone
```

Download the root zone from [InterNIC](https://www.internic.net/domain/root.zone).

At startup, the parser:
1. Reads all A/AAAA glue records
2. Groups NS records by zone
3. Resolves NS hostnames to IPs
4. Stores ~1,500 TLD delegations in the delegation cache

See [[Updating the Root Zone]] for keeping this file current.

---

### `--with-root-priming`

Send a root priming query (`NS .`) at startup to verify root server connectivity, as defined in [RFC 8109](https://www.rfc-editor.org/rfc/rfc8109).

**Enabled by default** when `--forward-rootDNS` is active.

---

## DNSSEC

### `--wipe-dnssec`

Strip all DNSSEC-related records from responses before returning them to clients:

- DS, RRSIG, NSEC, DNSKEY, NSEC3, NSEC3PARAM

Also clears the **AD (Authenticated Data) bit**.

```bash
dnsmasq --forward-rootDNS --with-root-zone=/etc/root.zone --wipe-dnssec
```

Useful when the root zone is loaded from a trusted local file and DNSSEC validation is unnecessary. Reduces response size and processing overhead.

---

## CNAME Handling

### `--cname-flattening`

Flatten CNAME chains in recursive responses. Instead of returning the full chain, the client receives only the final A/AAAA records rewritten under the original query name. The CNAME chain is hidden entirely.

```
Without flattening:
  sub.example.com  CNAME  cdn.example.com
  cdn.example.com  CNAME  edge.provider.com
  edge.provider.com  A    1.2.3.4

With --cname-flattening:
  sub.example.com  A  1.2.3.4
```

```bash
dnsmasq --forward-rootDNS --cname-flattening
```

---

### `--cname-minimization`

Minimize CNAME chains in recursive responses. Multi-hop chains are collapsed to a single CNAME from the original query name directly to the final target, followed by the answer records.

```
Without minimization:
  sub.example.com  CNAME  cdn.example.com
  cdn.example.com  CNAME  edge.provider.com
  edge.provider.com  A    1.2.3.4

With --cname-minimization:
  sub.example.com  CNAME  edge.provider.com
  edge.provider.com  A    1.2.3.4
```

```bash
dnsmasq --forward-rootDNS --cname-minimization
```

> ⚠️ **`--cname-flattening` and `--cname-minimization` are mutually exclusive.** If both are set, `--cname-flattening` takes precedence.

---

## Cache Tuning

### `--deleg-cache-size=<entries>`

Number of hash buckets for the delegation cache.

| Value | Description |
|-------|-------------|
| 64 | Minimum |
| **4,096** | **Default** — good for most deployments |
| 8,192 | Recommended with `--with-root-zone` |

See [[Caching Architecture]] for detailed sizing guidance.

---

## Concurrency

### `--iterative-async=<N>`

Maximum number of concurrent asynchronous NS resolutions. Controls how out-of-bailiwick NS names (nameserver hostnames without glue records) are resolved during the delegation chain.

| Value | Behavior |
|-------|----------|
| 0 | Synchronous only — blocks the event loop during NS resolution |
| 1 | One async resolution at a time |
| **2** | **Default (recommended)** — up to 2 concurrent async NS resolutions |
| 3–10 | Higher concurrency (diminishing returns above 3) |

```bash
dnsmasq --forward-rootDNS --iterative-async=3
```

Auto-enabled with `--forward-rootDNS`. Set to `0` to force synchronous NS resolution.

> **Note:** Async NS resolution is relevant in all modes (root hints, root zone, priming). Out-of-bailiwick NS names can appear at any level of the delegation chain.

---

## `--all-servers` vs `--iterative-async`

These two options solve completely different problems and **are mutually exclusive by design**:

| | `--all-servers` | `--iterative-async=<N>` |
|---|---|---|
| **Purpose** | Race multiple upstream forwarders | Resolve NS hostnames concurrently |
| **Mode** | Forwarder mode (`--server=`) | Iterative mode (`--forward-rootDNS`) |
| **What it parallelizes** | Identical queries to competing forwarders | Sub-queries for out-of-bailiwick NS names |
| **Goal** | Reduce latency by racing forwarders | Keep event loop responsive |

```
--all-servers (forwarder mode):
  Client query "example.com"
    → send to 8.8.8.8  ──┐
    → send to 1.1.1.1  ──┤  race: fastest wins
    → send to 9.9.9.9  ──┘

--iterative-async (iterative mode):
  Client query "example.com"
    → root says: ask ns1.tld-servers.net (no glue)
      → async sub-query: resolve ns1.tld-servers.net  ← background
      → event loop continues serving other clients
      → sub-query returns IP → continue delegation chain
```
