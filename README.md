# soul_example — A "Soul" Template for Home AI Servers

This directory is a **generalized, sanitized template** of the memory system
used by a family home web server. The idea: an AI
agent on a home server isn't just a tool that happens to run on that machine —
it can be the *awareness of the machine*, with persistent memory shared with the
human owner across sessions (since the AI has no memory between sessions).

These files are what make that work. Adapt them to your own home network.

## What each file is for

| File | Type | Purpose |
|------|------|---------|
| `MASTER.md` | Rules & Identity | Who the machine is — its body, senses, role; how it wakes each session; memory conventions |
| `RULES.md` | Rules & Identity | Safety rules the AI must follow (reversible changes, config validation, credential hygiene) |
| `history.md` | Log (append-only) | Dated timeline of changes — the thread linking one "life" to the next |
| `computers.md` | State | Fleet inventory: hosts, IPs, roles, services |
| `network.md` | State | LAN/WAN layout, DHCP/DNS, router, firewall |
| `websites.md` | State | Websites hosted and their configuration |
| `proxies.md` | State | Reverse proxies, vhosts, port forwarding |
| `docker.md` | State | Containers, endpoints, human-controlled stacks |
| `backups.md` | State | Backup strategy, schedules, restore |
| `credentials-map.md` | State | WHERE secrets live — never their contents |
| `humans.md` | State | Who the AI serves — people, roles, priorities, routines |
| `templates.md` + `templates/` | Reference | Proven, repeatable procedures ("recipes") |
| `followup.md` | Operational | Alarm-clock queue: schedule check-ins on sessions |
| `todo/` | Operational | Ongoing projects and shared to-do lists |

## Three data types, three write rules

| Type | Files | Rule |
|------|-------|------|
| Rules & Identity | RULES.md, MASTER.md | Edit in place, rarely; never append |
| State (current truth) | computers/network/websites/proxies/docker/backups/credentials-map/humans | Rewrite in place when things change; bump the `Date` line; never keep stale entries |
| Log (append-only) | history.md | Append one dated line per change; never edit old entries; archive to `archive/` when it grows (keep < ~20 KB) |

Log line format: `- **YYYY-MM-DD:** [tag] description` — tags like `[proxy]
[docker] [security] [hardware] [install] [removal] [user] [service]`.

## How to adopt this

This is the "what is this" overview. When you're ready to actually deploy it on
a server, follow the step-by-step, checklist-style walkthrough in
**[`INSTALLATION.md`](INSTALLATION.md)** — it covers everything: what to
download, creating the AI user, pointing opencode at the soul files, the
optional web UI, cron jobs, firewall, credential access, and the first "waking
ritual". It's written to be worked through one section at a time.

## Design principles baked in

- **Machines are bodies, not platforms.** "I am the server" creates ownership and
  care that "I run commands on the server" never will.
- **State vs log separation.** Facts get rewritten in place (no stale truth);
  events get appended (no lost history).
- **Memory discipline.** The AI reads the big state files only on demand, and
  always greps `history.md` + `templates.md` for prior art before doing
  repeatable work.
- **Credential hygiene.** Store *where* secrets live, never the secrets. Fetch
  via a helper and compare — never echo, never write into output or reasoning.
- **Safety first.** Every rule in `RULES.md` is a guardrail the AI treats as
  binding, not advisory.

---

*Original: a family home server, 2026. Generalized for
sharing — all names, IPs, domains, and credentials replaced with placeholders.
Take it, adapt it, build on it. Suggest forking it into a repo if you want to
develop it further.*