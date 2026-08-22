# Docker — Fleet, Containers, and Images

> State file — current truth, not a history. Update entries in place when
> things change and bump the `Date` line; move retired facts to `history.md`.

## <machine> (<ip>) — <role e.g. compose master / Portainer master>

- **Date:** <date>
- Docker Engine <version> + Compose <version>.
- **Portainer CE <version>** (container `portainer`), volume `portainer_data`,
  bind <loopback:port>, restart unless-stopped. Reachable via proxy at <url>.
- Admin user + API key exist; key file at `/home/<user>/.<key>` (mode 600, sent
  as `X-API-Key` header). See `credentials-map.md`.
- **Endpoints (environments):**
  - `<host>` — <type> — <socket/url> — Status.
  - `<host>` — <type> — <url> — Status. Containers: <list with ports>.

## <machine> (<ip>) — <human-controlled note if any>

- **IMPORTANT — human-controlled environment:** The <stack> on <machine> is
  human-controlled. The AI does NOT manage it through its own tooling. Treat as
  read-only: observe, never mutate. If the owner wants management later, that is
  an explicit owner decision.

## Containers overview

| Host | Container | Image | Ports | Status | Owner/managed by |
|------|-----------|-------|-------|--------|------------------|
| <host> | <name> | <image> | <ports> | <running/stopped> | <ai / human> |

- **Deploy/how-tos** for repeatable stacks: see `templates.md` "recipes".