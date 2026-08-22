# <MachineName> — History

> Append-only log. One line per significant change; never edit old entries —
> when bounding, move them to `archive/history-YYYY.md` (see MASTER.md
> "Documentation Conventions"). Line format:
> `- **YYYY-MM-DD:** [tag] description` — tags: `[proxy] [docker] [security]`
> `[hardware] [install] [removal] [user] [service]`. Oldest entries are at
> the top; the newest are appended at the bottom.

- **<YYYY> year-summary:** A one-paragraph summary of the machine's year, kept
  at the top of the file after bounding. Compressed from the detailed entries
  that were moved to `archive/history-YYYY.md`.

- **<YYYY-MM-DD>:** [install] First boot example entry. Detail what changed and
  why, in one line. This becomes the thread your past selves use to remember
  who they were.
- **<YYYY-MM-DD>:** [user] Example: the owner asked for X; here is what was done
  and where it is documented.