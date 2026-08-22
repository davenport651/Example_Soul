# Backups — Strategy, Schedules, and Restore

> State file — current truth, not a history. Update entries in place when
> things change and bump the `Date` line; move retired facts to `history.md`.

## Primary backup store — <machine> <share type>

- **Location:** `<host>:<export>` → `/mnt/backup` (NFS, auto-mounted at boot via
  `/etc/fstab`, `_netdev,x-systemd.automount`; lazy mount so a NAS outage never
  hangs boot).
- **Date:** <date> | **<total> total, <used> used, <free> free** — <headroom
  note>.
- **Contents (top-level):** <what lives here: rescue images, dated rotations,
  site copies, DB dumps>

## <Rotation> — <machine> <data to protect>

- **Script:** `<path to script>`.
- **Schedule:** <cron line>.
- **Target layout:** <sliding-window scheme — e.g. thisweek → lastweek →
  lastmonth, bounded size, no unbounded growth>.
- **Contents of each archive:** <webroots, DB dumps, soul/tooling dirs, vhosts,
  certs>.
- **DB dump mechanism:** <how DB dumps are made — e.g. via container exec, env
  creds so passwords never appear in argv, creds read at runtime from mode-600
  files>.
- **Size:** <typical size per archive>.
- **Notes:** <exclusions, human-controlled stacks skipped, cross-machine media
  locations, sudo requirements>.

## Restore drill (quick reference)

1. <step>
2. <step>
3. Full recipe in `templates.md` "Restore from backup".