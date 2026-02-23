<html><head></head><body><h1>How It Works</h1>
<p>When <code>--forward-rootDNS</code> is enabled, dnsmasq implements the <strong>iterative resolution algorithm</strong> defined in <a href="https://www.rfc-editor.org/rfc/rfc1034">RFC 1034 §5.3.3</a> instead of forwarding queries to an upstream resolver.</p>
<hr>
<h2>Resolution Flow</h2>
<h3>Step-by-Step: Resolving <code>www.example.com</code></h3>
<pre><code>1. Client asks dnsmasq: "What is the A record for www.example.com?"

2. dnsmasq queries a ROOT SERVER (e.g., a.root-servers.net):
   Q: www.example.com A?
   A: I don't know, but here are the .com TLD servers (NS referral + glue)

3. dnsmasq queries a .COM TLD SERVER (e.g., a.gtld-servers.net):
   Q: www.example.com A?
   A: I don't know, but here are the example.com nameservers (NS referral + glue)

4. dnsmasq queries the AUTHORITATIVE SERVER for example.com:
   Q: www.example.com A?
   A: www.example.com  A  93.184.216.34  ← final answer

5. dnsmasq caches:
   - The final answer (A record) → standard DNS cache
   - The delegation paths (.com → TLD servers, example.com → auth servers) → delegation cache

6. dnsmasq returns the answer to the client.
</code></pre>
<h3>Subsequent Queries</h3>
<p>Once the delegation cache is populated, subsequent queries skip earlier steps:</p>
<pre><code>Query for mail.example.com (delegation for example.com already cached):
  → Skip root server query
  → Skip .com TLD query
  → Go directly to example.com authoritative server
  → Answer in 1 round-trip instead of 3
</code></pre>
<hr>
<h2>Key Behaviors</h2>
<h3>RD and RA Bits</h3>
<ul>
<li><strong>Outgoing queries</strong> (from dnsmasq to authoritative servers): The <strong>RD (Recursion Desired) bit is cleared</strong> — dnsmasq tells authoritative servers "I'll handle recursion myself."</li>
<li><strong>Responses to clients</strong>: The <strong>RA (Recursion Available) bit is set</strong> — dnsmasq tells clients "I provide full recursive resolution."</li>
</ul>
<h3>Loop Protection</h3>
<p>The referral chain depth is limited to <strong>20 iterations</strong>. If the delegation chain exceeds this limit, dnsmasq returns <code>SERVFAIL</code> to prevent infinite loops caused by circular delegations.</p>
<h3>Out-of-Bailiwick NS Records</h3>
<p>When a referral contains NS hostnames without accompanying glue records (IP addresses), dnsmasq must resolve those NS hostnames in a separate sub-query before continuing the delegation chain. This is handled either synchronously or asynchronously depending on the <code>--iterative-async</code> setting. See [[Performance Optimizations]] for details.</p>
<hr>
<h2>With Pre-Loaded Root Zone</h2>
<p>When <code>--with-root-zone</code> is configured, the entire root zone (~1,500 TLD delegations) is loaded into the delegation cache at startup:</p>
<pre><code>Without root zone:
  Client → dnsmasq → Root Server → TLD Server → Auth Server → Answer
                      (1 extra round-trip)

With root zone:
  Client → dnsmasq → TLD Server → Auth Server → Answer
                      (root servers skipped entirely)
</code></pre>
<p>This eliminates the initial root server query for every new TLD, providing an immediate speed improvement for cold-cache scenarios.</p>
<hr>
<h2>Comparison: Forwarder vs. Iterative</h2>

Aspect | Forwarder Mode | Iterative Mode (RootDNS)
-- | -- | --
Resolution | Delegate to upstream (e.g., 8.8.8.8) | Resolve directly from root servers
Privacy | Upstream sees all your queries | Queries distributed across many servers
Censorship | Subject to upstream filtering | No single point of censorship
Latency (cold) | 1 round-trip to forwarder | 2–3 round-trips (root → TLD → auth)
Latency (warm) | 1 round-trip to forwarder | Often 1 round-trip (delegation cached)
Dependencies | Requires upstream availability | Self-sufficient

</body></html># How It Works

When `--forward-rootDNS` is enabled, dnsmasq implements the **iterative resolution algorithm** defined in [[RFC 1034 §5.3.3](https://www.rfc-editor.org/rfc/rfc1034)](https://www.rfc-editor.org/rfc/rfc1034) instead of forwarding queries to an upstream resolver.

---

## Resolution Flow

### Step-by-Step: Resolving `www.example.com`

```
1. Client asks dnsmasq: "What is the A record for www.example.com?"

2. dnsmasq queries a ROOT SERVER (e.g., a.root-servers.net):
   Q: www.example.com A?
   A: I don't know, but here are the .com TLD servers (NS referral + glue)

3. dnsmasq queries a .COM TLD SERVER (e.g., a.gtld-servers.net):
   Q: www.example.com A?
   A: I don't know, but here are the example.com nameservers (NS referral + glue)

4. dnsmasq queries the AUTHORITATIVE SERVER for example.com:
   Q: www.example.com A?
   A: www.example.com  A  93.184.216.34  ← final answer

5. dnsmasq caches:
   - The final answer (A record) → standard DNS cache
   - The delegation paths (.com → TLD servers, example.com → auth servers) → delegation cache

6. dnsmasq returns the answer to the client.
```

### Subsequent Queries

Once the delegation cache is populated, subsequent queries skip earlier steps:

```
Query for mail.example.com (delegation for example.com already cached):
  → Skip root server query
  → Skip .com TLD query
  → Go directly to example.com authoritative server
  → Answer in 1 round-trip instead of 3
```

---

## Key Behaviors

### RD and RA Bits

- **Outgoing queries** (from dnsmasq to authoritative servers): The **RD (Recursion Desired) bit is cleared** — dnsmasq tells authoritative servers "I'll handle recursion myself."
- **Responses to clients**: The **RA (Recursion Available) bit is set** — dnsmasq tells clients "I provide full recursive resolution."

### Loop Protection

The referral chain depth is limited to **20 iterations**. If the delegation chain exceeds this limit, dnsmasq returns `SERVFAIL` to prevent infinite loops caused by circular delegations.

### Out-of-Bailiwick NS Records

When a referral contains NS hostnames without accompanying glue records (IP addresses), dnsmasq must resolve those NS hostnames in a separate sub-query before continuing the delegation chain. This is handled either synchronously or asynchronously depending on the `--iterative-async` setting. See [[Performance Optimizations]] for details.

---

## With Pre-Loaded Root Zone

When `--with-root-zone` is configured, the entire root zone (~1,500 TLD delegations) is loaded into the delegation cache at startup:

```
Without root zone:
  Client → dnsmasq → Root Server → TLD Server → Auth Server → Answer
                      (1 extra round-trip)

With root zone:
  Client → dnsmasq → TLD Server → Auth Server → Answer
                      (root servers skipped entirely)
```

This eliminates the initial root server query for every new TLD, providing an immediate speed improvement for cold-cache scenarios.

---

## Comparison: Forwarder vs. Iterative

| Aspect | Forwarder Mode | Iterative Mode (RootDNS) |
|--------|---------------|--------------------------|
| **Resolution** | Delegate to upstream (e.g., 8.8.8.8) | Resolve directly from root servers |
| **Privacy** | Upstream sees all your queries | Queries distributed across many servers |
| **Censorship** | Subject to upstream filtering | No single point of censorship |
| **Latency (cold)** | 1 round-trip to forwarder | 2–3 round-trips (root → TLD → auth) |
| **Latency (warm)** | 1 round-trip to forwarder | Often 1 round-trip (delegation cached) |
| **Dependencies** | Requires upstream availability | Self-sufficient |