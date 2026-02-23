# Updating the Root Zone

When using `--with-root-zone`, the root zone file should be updated periodically to reflect changes in TLD delegations, nameserver addresses, and DNSSEC key rollovers.

---

## Download Source

The official root zone file is maintained by InterNIC:

```
https://www.internic.net/domain/root.zone
```

---

## Manual Update

```bash
curl -o /etc/dnsmasq/root.zone https://www.internic.net/domain/root.zone
systemctl restart dnsmasq    # Linux
service dnsmasq restart      # FreeBSD
```

---

## Automated Update (Cron)

### Linux (systemd)

```bash
# /etc/cron.weekly/update-root-zone
#!/bin/sh
curl -sf -o /tmp/root.zone https://www.internic.net/domain/root.zone \
  && mv /tmp/root.zone /etc/dnsmasq/root.zone \
  && systemctl restart dnsmasq
```

```bash
chmod +x /etc/cron.weekly/update-root-zone
```

### FreeBSD

```bash
# /etc/periodic/weekly/500.update-root-zone
#!/bin/sh
curl -sf -o /tmp/root.zone https://www.internic.net/domain/root.zone \
  && mv /tmp/root.zone /etc/dnsmasq/root.zone \
  && service dnsmasq restart
```

```bash
chmod +x /etc/periodic/weekly/500.update-root-zone
```

---

## Update Frequency

| Frequency | Recommendation |
|-----------|---------------|
| **Weekly** | **Recommended** — balances freshness with stability |
| Daily | Possible, but changes are infrequent |
| Monthly | Acceptable for low-change environments |

The root zone changes infrequently (new TLDs, nameserver IP changes, DNSSEC key rollovers), but weekly updates ensure you stay current without unnecessary overhead.

---

## Verification

After downloading, verify the file is valid:

```bash
# Check file size (should be ~2–3 MB)
ls -la /etc/dnsmasq/root.zone

# Check that it contains the SOA record
head -5 /etc/dnsmasq/root.zone

# Check NS record count (~1,500 TLDs expected)
grep -c "IN\s*NS" /etc/dnsmasq/root.zone
```

---

## Root Hints File

If you're using `--with-root-hints` instead of `--with-root-zone`, the hints file can be updated similarly:

```bash
curl -o /etc/dnsmasq/named.root https://www.internic.net/domain/named.root
```

The root hints file is much smaller (~3 KB) and changes even less frequently than the root zone.
