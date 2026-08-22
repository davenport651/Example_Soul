# Websites — Hosted sites and their configuration

> State file — current truth, not a history. Update entries in place when
> things change and bump the `Date` line; move retired facts to `history.md`.

All sites are <webserver, e.g. Apache> vhosts on <machine> (`<ip>`). <Describe
TLS approach — e.g. Let's Encrypt webroot certs, auto-renew; how the :80 port is
used for ACME + redirects.>

| Domain | DNS | Status | vhost |
|--------|-----|--------|-------|
| `<domain>` | <DNS record/status> | <status: live/maintenance/pending> → <target> | `<vhost conf>` |
| `<domain>` | <DNS> | <status> (notes: webroot path, owner, cert) | `<vhost conf>` |

Notes:
- <per-site caveats, retired domains, pending decisions>
- <fail2ban / protection per site, honeypots>