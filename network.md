# Network — LAN, WAN, DNS, Firewall

> State file — current truth, not a history. Update entries in place and bump the
> `Date` line; move retired facts to `history.md`. Device/IP details live here;
> fleet hosts get full entries in `computers.md`. Per-domain DNS + port forwards
> are in `websites.md` / `proxies.md`.

## WAN / internet edge

- **WAN IP:** <ip> (residential, dynamic — note how DDNS is handled)
- **Router:** <model> at <ip>. Notes on admin access method (see `templates.md`).
- **Port forwards:** <list of forwards and their targets>
- **LAN:** <subnet>. DHCP scope served by <router>.

## DHCP / device map

Re-fetch rather than trust a stale snapshot for current state. Record the last
snapshot date here.

| IP | Hostname | MAC | Notes |
|----|----------|-----|-------|
| .<x> | <name> | <mac> | <role> |
| .<x> | <this machine> | <mac> | this box |

## Static / known hosts (not DHCP)

| IP | Host | MAC(s) | Notes |
|----|------|--------|-------|
| .<x> | <host> | <mac> | <role> |

## Other known devices (from router devicelist; not currently leased)

- **<device name>** (<mac>) — <notes>

## DNS

- <per-domain records, DDNS, local DNS setup, resover configuration>
- dynamic domains only resolve on devices configured with
  the right DNS; local-DNS plans...

## Firewall

- <firewall system in use>
- <zones / rules / services allowed>