<html><head></head><body><h1>Building</h1>
<p>dnsmasq-Root can be built with a simple <code>make</code> for a standard build, or with platform-specific targets for full-featured builds.</p>
<hr>
<h2>Quick Build</h2>
<pre><code class="language-bash">make            # standard build, no external dependencies
make help       # show all available targets and flags
</code></pre>
<p>Binary output: <code>src/dnsmasq</code></p>
<hr>
<h2>Build Targets</h2>

Target | Description
-- | --
make | Standard build, no external dependencies
make debian | Debian/Ubuntu — all features (DNSSEC, DBus, IDN2, conntrack, nftset, Lua)
make debian-hardened | + FORTIFY_SOURCE, stack protector, PIE, full RELRO, LTO
make debian-native | + native CPU tuning
make freebsd | FreeBSD — all features (DNSSEC, DBus, IDN2, Lua)
make freebsd-hardened | + security hardening, LTO


<p>Recommended for production deployments.</p></body></html>