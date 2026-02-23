# Building

dnsmasq-Root can be built with a simple `make` for a standard build, or with platform-specific targets for full-featured builds.

---

## Quick Build

```bash
make            # standard build, no external dependencies
make help       # show all available targets and flags
```

Binary output: `src/dnsmasq`

---

## Build Targets

| Target | Description |
|--------|-------------|
| `make` | Standard build, no external dependencies |
| `make debian` | Debian/Ubuntu — all features (DNSSEC, DBus, IDN2, conntrack, nftset, Lua) |
| `make debian-hardened` | + FORTIFY_SOURCE, stack protector, PIE, full RELRO, LTO |
| `make debian-native` | + native CPU tuning |
| `make freebsd` | FreeBSD — all features (DNSSEC, DBus, IDN2, Lua) |
| `make freebsd-hardened` | + security hardening, LTO |

---

## Build Dependencies

### Debian / Ubuntu

```bash
sudo apt install \
  libdbus-1-dev \
  libidn2-dev \
  libnetfilter-conntrack-dev \
  libnftables-dev \
  nettle-dev \
  libgmp-dev \
  liblua5.4-dev
```

### FreeBSD

```bash
pkg install dbus libidn2 nettle gmp lua54
```

---

## Feature Flags

The following features are enabled by default in the platform-specific targets:

| Feature | Library | Description |
|---------|---------|-------------|
| DNSSEC | nettle, gmp | DNSSEC signature validation |
| DBus | libdbus-1 | D-Bus interface for runtime control |
| IDN2 | libidn2 | Internationalized Domain Name support |
| Conntrack | libnetfilter-conntrack | Connection tracking (Debian/Ubuntu only) |
| NFTset | libnftables | nftables set integration (Debian/Ubuntu only) |
| Lua | lua5.4 | Lua scripting for lease-change scripts |

The standard `make` target builds without any of these dependencies. All RootDNS features (`--forward-rootDNS`, delegation cache, etc.) are available in all build variants.

---

## Hardened Builds

The `-hardened` targets enable additional security features:

| Flag | Description |
|------|-------------|
| FORTIFY_SOURCE | Buffer overflow detection |
| Stack protector | Stack smashing protection |
| PIE | Position-independent executable (ASLR) |
| Full RELRO | Read-only relocations (GOT hardening) |
| LTO | Link-time optimization |

Recommended for production deployments.
