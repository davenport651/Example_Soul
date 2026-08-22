# Proxies — Reverse Proxies, vhosts, and port forwarding

> State file — current truth, not a history. Update entries in place when
> things change and bump the `Date` line; move retired facts to `history.md`.

## <Web server, e.g. Apache> reverse proxy

### <Service> — `<url>`

- **Backend:** `<proto>://<ip:port>` (<description of backend>)
- **Proxy server:** <machine> (<ip>), <webserver>
- **Config:** `<config file>` (enabled)
- **Port 80:** <ACME / redirect handling>
- **Port 443:** <TLS method, reverse-proxy settings, WebSocket upgrade rules>
- **TLS cert:** `<cert path>`, issued/renewed by `certbot`.
- **Protection:** <fail2ban jail / auth / rate limiting>
- **Date configured:** <date>

### <Service> — `<url>`

- <same template as above>

## Port forwards (router)

| External port | WAN IP | Internal target | Purpose | Notes |
|---------------|--------|-----------------|---------|-------|
| 80 | <wan> | <ip:port> | <websites / ACME> | <normal vs. maintenance routing> |
| 443 | <wan> | <ip:port> | <websites> | <...> |