# References

## RFCs

| RFC | Title | Relevance |
|-----|-------|-----------|
| [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) | Domain Names: Concepts and Facilities | §5.3.3 defines the iterative resolution algorithm implemented by RootDNS |
| [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035) | Domain Names: Implementation and Specification | Wire format, message structure, compression |
| [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033) | DNS Security Introduction and Requirements | DNSSEC overview and requirements |
| [RFC 4034](https://www.rfc-editor.org/rfc/rfc4034) | Resource Records for DNS Security Extensions | DNSKEY, RRSIG, NSEC, DS record types |
| [RFC 4035](https://www.rfc-editor.org/rfc/rfc4035) | Protocol Modifications for DNSSEC | Validation and chain-of-trust procedures |
| [RFC 8109](https://www.rfc-editor.org/rfc/rfc8109) | Initializing a DNS Resolver with Priming Queries | Root priming (`NS .`) at startup |
| [RFC 7816](https://www.rfc-editor.org/rfc/rfc7816) | DNS Query Name Minimisation | QNAME minimization to improve privacy |

## Root Server Resources

| Resource | URL |
|----------|-----|
| IANA Root Servers | https://www.iana.org/domains/root/servers |
| InterNIC Root Zone | https://www.internic.net/domain/root.zone |
| InterNIC Root Hints | https://www.internic.net/domain/named.root |
| Root Server Technical Operations | https://root-servers.org |

## dnsmasq

| Resource | URL |
|----------|-----|
| dnsmasq Homepage | http://www.thekelleys.org.uk/dnsmasq/doc.html |
| dnsmasq Man Page | http://www.thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html |
| dnsmasq Git Repository | http://thekelleys.org.uk/gitweb/?p=dnsmasq.git |

## DNSSEC Trust Anchors

The current root zone DNSSEC trust anchors used in the configuration examples:

```
KSK 20326 (active):
  trust-anchor=.,20326,8,2,E06D44B80B8F1D39A95C0B0D7C65D08458E880409BBC683457104237C7F8EC8D

KSK 38696 (standby):
  trust-anchor=.,38696,8,2,683D2D0ACB8C9B712A1948B27F741219298D0A450D612C483AF444A4C0FB2B16
```

These can be verified at [IANA DNSSEC](https://www.iana.org/dnssec/files).
