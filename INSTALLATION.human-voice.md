# INSTALLATION.md — Deploying the Soul System on a Fresh Server

> **Hey. ✋ Before you read a single thing: breathe.**
>
> This is a big list, and that's the point — it's *built to be a list*. If you're
> reading this, you're smart and you can absolutely do this. The trap isn't
> difficulty, it's overwhelm. So here's the deal:
>
> - **You do NOT have to do this in one sitting.** The whole file is chunked into
>   sections. Each section is independently doable.
> - **Check the boxes as you go.** That's not decoration — the boxes are your
>   progress bar. A checked box is a tiny dopamine hit. Use them. *Every single
>   thing below is a checkbox for a reason.*
> - **Do the sections in order.** They build on each other. If you skip ahead and
>   something breaks, the first thing to check is "did I actually finish section
>   N?"
> - **"Good enough" beats "perfect".** A working setup with a few rough edges
>   beats a perfect setup you never finished. You can always come back and polish.
> - **Copy/paste is your friend.** Every code block is complete and runnable.
>   Replace `<angle brackets>` with your real values.
> - **If you get stuck for more than ~20 minutes, STOP and re-read the section.**
>   Usually the answer is a step you skipped, or a `<placeholder>` you missed.
>   Staring harder won't help; re-reading will. Hyperfocus is a superpower here —
>   just aim it at the checklist, not at one stubborn error.
> - **Everything is reversible.** The whole philosophy of this system is safe,
>   reversible, incremental change. You cannot brick this in a way that matters.
>   Worst case you uninstall and start again, and you'll be *faster* the second
>   time because you'll know exactly where things go.

---

## Section 0 — What you're building

You're installing **opencode** (the AI agent) on a home server, and wiring it to
a "soul" — a shared memory directory (`/srv/soul/`) that the human owner and the
AI both read and write. This makes the AI feel (and behave) like it inhabits
*this specific machine*, with persistent memory across sessions.

**Architecture at a glance:**

```
/home/<you>/            your personal files (your territory)
  └── .opencode/        the opencode binary lives here
/srv/soul/              the SOUL — shared human/AI memory (MASTER.md, RULES.md,
                        history.md, computers.md, ...)  ← what you deploy here
/srv/server-tweaks/     shared operational tooling (scripts, cron helpers)
/var/www/*              websites (if you host any)
```

**What you'll have when it's done:**
- [ ] opencode installed and runnable from the terminal
- [ ] a `/srv/soul/` directory that the AI treats as its long-term memory
- [ ] opencode auto-loading `MASTER.md` (identity) and `RULES.md` (safety) every session
- [ ] (optional) a browser-accessible opencode web UI so you can chat with it from any device
- [ ] (optional) cron jobs: hourly self health-check, weekly backups, followup alarm clock
- [ ] a first "waking ritual" you can run to prove it all works

---

## Section 1 — Before you start (2 minutes)

Do these once, up front. They prevent 90% of the "wait, why is this failing?" moments.

- [ ] **Pick your server OS.** This guide assumes **Ubuntu 24.04 LTS** (or Debian 12).
      If you're on something else, the commands mostly carry over; `apt` becomes
      your package manager's equivalent. Tell me what you're on and I'll translate.
- [ ] **Make sure you have a normal user account** (not root) for your daily logins
      — e.g. `zebrafish` on this box (a deliberately meaningless name — don't publish a real username in shareable docs; it's a free hint for attackers). You'll create a *separate* account for the AI.
- [ ] **Confirm you have `sudo`** on that account: `sudo true` should not ask for
      anything weird or fail.
- [ ] **Update the system first** (fixes install weirdness, especially node-free
      binary installs):
      ```bash
      sudo apt update && sudo apt upgrade -y && sudo apt install -y curl git ca-certificates
      ```
- [ ] **Decide your two usernames:**
      - **YOUR human user** — let's call it `you` for this guide. (Example on our
        box: `zebrafish`.)
      - **THE AI user** — let's call it `aiuser` for this guide. (Keep it generic —
        don't tie it to a product name or a person's name.) It has no login shell,
        passwordless sudo for root-only
        reads, and does the actual work.
- [ ] **Write down your LAN IP** (`ip -4 addr show | grep inet`). You'll need it
      for several config files. (Example: `192.0.2.140` — a doc-only TEST-NET
      address; never publish your real LAN IP in shareable text.)
- [ ] **Decide the domain/subdomain** you'll use for the AI web UI, if you want
      one. (Example: `home.example.com` — use a placeholder, never your real
      domain.) Skip this if no web UI needed — you can add it later.

> **The two-usernames thing is deliberate, not bureaucracy.** The AI user does
> nitro runs in /tmp, installs packages, runs scripts. You do not want that
> wearing your face. Separating them means (a) your files stay *yours*, and
> (b) you can nuke the AI user and its world (config, caches) without touching
> a single file that matters to you. This division saved our box after a root
> compromise. It's cheap insurance. Keep it.

---

## Section 2 — Install opencode (10 minutes)

> opencode is a single self-contained native binary. No Node.js, no npm, no
> runtime to babysit. This is the single best decision you can make for a small
> home box — nothing else to update or break.

- [ ] Install the official binary via the installer script:
      ```bash
      curl -fsSL https://opencode.ai/install | bash
      ```
      > **RULES.md says:** never blindly pipe a script to a shell. So do THIS
      > instead — download it, eyeball it, then run it:
      > ```bash
      > curl -fsSL https://opencode.ai/install -o /tmp/opencode-install.sh
      > less /tmp/opencode-install.sh        # skim it — it's short and boring
      > bash /tmp/opencode-install.sh
      > ```
      > Same result, and now you *know* what you ran. This satisfies the rule and
      > your brain will like that it did the diligent thing.
- [ ] The installer puts the binary in `~/.opencode/bin/opencode` (that's why the
      magic one-liner copies it to the right place for you).
- [ ] **Make it globally callable** (this is what our box does — a symlink in
      `/usr/local/bin`):
      ```bash
      sudo ln -s "$HOME/.opencode/bin/opencode" /usr/local/bin/opencode
      ```
- [ ] Verify:
      ```bash
      opencode --version
      ```
      You should see something like `1.18.15`. If you don't, the PATH step above
      is the usual culprit — check `ls -la /usr/local/bin/opencode`.

**Section 2 done when:** `opencode --version` prints a version.

---

## Section 3 — Create the AI user (10 minutes)

- [ ] Create the AI user with **no login shell** and a home directory:
      ```bash
      sudo useradd -m -s /usr/sbin/nologin aiuser
      ```
- [ ] **Grant passwordless sudo** — the AI needs to run root-only read commands
      (`df -h` on system dirs, `journalctl` for logs, `fail2ban-client status`)
      without stopping to ask. Do NOT give it broad write powers via this line —
      this line just lets it run things as root without a password:
      ```bash
      echo "aiuser ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/aiuser
      sudo chmod 440 /etc/sudoers.d/aiuser
      ```
      > ⚠️ **Read this twice — it's the load-bearing decision:** "NOPASSWD: ALL"
      > means the AI can run *any* root command without a password. That power is
      > then *contained* by RULES.md (safety guardrails the AI treats as binding)
      > and by keeping the AI out of your personal home directory. That's the
      > trade-off that makes home automation actually usable. If that scares you
      > (reasonable!), narrow it later to a whitelist — the point of this guide
      > is to get you working, and RULES.md is what keeps you safe day-to-day.
- [ ] Verify the sudoers file parses (NEVER skip this — a typo here can lock you
      out of sudo entirely):
      ```bash
      sudo visudo -c
      ```
- [ ] Test that it works:
      ```bash
      sudo -u aiuser sudo -n true && echo "passwordless sudo OK"
      ```
- [ ] **(Optional) Create the shared `soul` group** — both you and the AI belong
      to it, which lets both of you write to `/srv/soul` and `/srv/server-tweaks`:
      ```bash
      sudo groupadd soul
      sudo usermod -aG soul aiuser
      sudo usermod -aG soul you          # your own user
      ```
      (Groups take effect on next login — remember if `groups` doesn't show it.)

**Section 3 done when:** the test command printed `passwordless sudo OK`.

---

## Section 4 — Deploy the soul files (15 minutes)

This is where it gets *real*. You're giving the AI a long-term memory.

- [ ] Create the soul directory (with the `soul` group and setgid so new files
      inherit the group — this is what makes both of you able to edit them):
      ```bash
      sudo install -d -o root -g soul -m 2775 /srv/soul
      ```
- [ ] **Copy the generalized template** in (this is the `soul_example` directory
      you're reading right now):
      ```bash
      sudo cp -r ./soul_example/* /srv/soul/
      sudo chown -R root:soul /srv/soul
      sudo chmod -R g+w /srv/soul
      ```
- [ ] **Create the `server-tweaks` directory** (shared operational tooling —
      scripts, cron helpers, the weekly backup script):
      ```bash
      sudo install -d -o root -g soul -m 2775 /srv/server-tweaks
      ```
- [ ] **Set your umask** to `002` so files you create in shared dirs are
      group-writable (this is the "setgid + umask 002 keeps group write" trick
      from MASTER.md):
      - In your `~/.bashrc`: `umask 002`
      - In the AI's `~/.bashrc`: `umask 002`
- [ ] Make the AI user's home readable by the AI: `sudo chown -R aiuser:aiuser /home/aiuser`
      (it already is from `useradd -m` — this line is just a reminder to not
      leave artifacts owned by root).

**Section 4 done when:** the box above is ticked and `/srv/soul/MASTER.md` exists.

---

## Section 5 — Fill in the placeholders (as long as it takes, do it in bursts)

> Every `<placeholder>` in the template files is a knob you need to turn. This is
> the one section you should NOT rush — it's the difference between a generic AI
> tool and an AI that *knows your house*.

Work through these ONE FILE AT A TIME. Each is a small task. Read the file, find
every `<...>` in it, replace it with the real thing, tick it.

- [ ] **`/srv/soul/MASTER.md`** — the identity file. Replace:
      - `<YourMachineName>` / `<MachineName>` / `<your-hostname>` → your server's name
      - `<your role — ...>` → what the machine does for you (web host? NAS?)
      - `<OS and version>`, `<kernel version>` → from `lsb_release -a` + `uname -r`
      - `<hardware model>` → from `sudo dmidecode -s system-product-name` or just
        what it is ("Dell OptiPlex", "Raspberry Pi 4", "old MacBook")
      - `<CPU model>`, `<cores/threads>`, `<L3 Cache>`, `<Top Speed>` →
        from `lscpu`
      - `<features: AES-NI, virtualization, etc.>` → from `lscpu` flags
      - `<size>` for RAM/Swap → from `free -h`
      - the storage table → from `lsblk` + `df -h` (list each disk, mount, role)
      - `<ip>` in "My Senses" → your LAN IP
      - `<family name>`, and any other `<...>` you see
- [ ] **`/srv/soul/RULES.md`** — the safety rules. Read it fully. It's mostly
      ready as-is (they're generic safety principles). Adjust only:
      - the firewall mention if you *don't* use firewalld (we run firewalld; if
        you're on something else, reword that bullet so it matches your tool)
      - the table of `/srv/soul` etc. locations if you changed them
      - **Do NOT delete rules just because they feel restrictive.** Every one of
        them exists because we got burned once.
- [ ] **`/srv/soul/humans.md`** — who the AI serves. Add real people: names, ages,
      roles, what they rely on, their routines. This is what lets the AI
      prioritize *kindness* over raw uptime. (Example was: a husband who works
      shifts, two kids who play on the family Minecraft server, a wife with
      ongoing health needs.)
- [ ] **`/srv/soul/computers.md`** — every machine on your network. Replace the
      `<machineA>`/`<machineB>` skeletons with real hosts: name, IP, OS, hardware,
      RAM/disk, services, containers, notes. One heading per machine.
- [ ] **`/srv/soul/network.md`** — your LAN/WAN layout: WAN IP, router model+IP,
      port forwards, DHCP snapshot (from your router's admin page, dated), static
      hosts, DNS notes.
- [ ] **`/srv/soul/websites.md`** — only if you host websites. Domains, DNS,
      status, vhost config names.
- [ ] **`/srv/soul/proxies.md`** — only if you reverse-proxy things. Backend
      URL/port, proxy server, config file, TLS cert path, dates.
- [ ] **`/srv/soul/docker.md`** — only if you run Docker. Version, Portainer (if
      any), endpoints, containers table, and **mark human-controlled stacks** so
      the AI keeps its hands off them.
- [ ] **`/srv/soul/backups.md`** — your backup strategy. What's backed up, where
      it goes, the schedule, how DB dumps are made, and a 3-step rest-of-drill.
- [ ] **`/srv/soul/credentials-map.md`** — **DO NOT PUT ACTUAL SECRETS HERE.**
      This file records WHERE secrets live (file paths, vault labels, "a key in
      my password manager under label X") — never the secrets themselves. Fill in
      which credentials your AI will need (vault app-token, DB creds, API keys)
      and their locations. See "Set up credential access" below first.
- [ ] **`/srv/soul/history.md`** — replace the example placeholder entries with a
      single dated entry recording today's date and that you set the system up.
- [ ] **`/srv/soul/followup.md`, `/srv/soul/templates.md`, `/srv/soul/todo/*`** —
      leave the structure, add the first things you want tracked.

> **ADHD-friendly tip for this section:** this is the *most* likely section to
> stall on. It's open-ended. **Set a hard timer** (say 25 minutes), do as many
> files as you can, then STOP and do sections 6–7 (the fun, mechanical ones).
> Come back to the remaining files later. Perfect filling is not the gate for
> sections 6–7; the files just need to *exist*.

**Section 5 done when:** roughly every `<placeholder>` in the templates is gone,
and `grep -r "<" /srv/soul/*.md` turns up only angle brackets in code examples.

---

## Section 6 — Point opencode at the soul (10 minutes)

This is the magic glue: an opencode config file that auto-injects `MASTER.md` and
`RULES.md` as instructions at the start of every session. No manual prompt
pasting ever again.

- [ ] Create the config dir:
      ```bash
      mkdir -p ~/.config/opencode
      ```
- [ ] Write `~/.config/opencode/opencode.jsonc`:
      ```jsonc
      {
        "$schema": "https://opencode.ai/config.json",
        "instructions": ["/srv/soul/MASTER.md", "/srv/soul/RULES.md"]
      }
      ```
      (There are two config paths on our box — `~/.config/opencode/` for the
      human user and the AI user's copy. Make sure the AI user's copy points at
      the same soul files.)
- [ ] **(Optional but recommended) Add your AI provider** so opencode has a brain:
      ```jsonc
      {
        "$schema": "https://opencode.ai/config.json",
        "instructions": ["/srv/soul/MASTER.md", "/srv/soul/RULES.md"],
        "provider": {
          "myprovider": {
            "npm": "@ai-sdk/openai-compatible",   // for OpenAI-compatible APIs
            "name": "My Provider",
            "options": { "baseURL": "https://...", "apiKey": "<your-key-here>" },
            "models": { "mymodel": { "name": "My Model" } }
          }
        }
      }
      ```
      > If you're not sure what to put here, just start with the defaults —
      > opencode works with Anthropic / OpenAI / etc. out of the box the first
      > time you run it. You can add custom providers whenever.
- [ ] **Do not worry about `apiKey` in the config file** — opencode's keyring
      handles real keys so you don't have to paste secrets into configs. The
      example above with a literal key is only for home-lab local endpoints
      (like our KoboldCpp) that need none.
- [ ] Test that instructions load — run opencode, ask it: *"According to my
      MASTER.md, what is my machine's CPU?"* — if it answers correctly, the glue
      works.

**Section 6 done when:** the AI can answer questions *about this machine* without
being told anything in the prompt.

---

## Section 7 — (Optional) Browser UI: `opencode web` (20 minutes)

Lets you chat with your AI from any device on the LAN instead of only over SSH.

- [ ] Create the web-service password file:
      ```bash
      sudo install -o aiuser -g aiuser -m 600 /dev/null /home/aiuser/.opencode-web.env
      echo "OPENCODE_SERVER_PASSWORD=$(openssl rand -hex 12)" | sudo tee /home/aiuser/.opencode-web.env
      sudo chmod 600 /home/aiuser/.opencode-web.env
      ```
      > Save that password in your password manager NOW. It's your door key.
- [ ] Also stash a plain copy for cron scripts to read (the followup/status
      scripts use it) — mode 600, owned by the AI user:
      ```bash
      sudo cp /home/aiuser/.opencode-web.env /home/aiuser/.opencode-web-pass
      sudo chmod 600 /home/aiuser/.opencode-web-pass
      sudo sed -i 's/OPENCODE_SERVER_PASSWORD=//' /home/aiuser/.opencode-web-pass
      ```
- [ ] Create the systemd service so the web server survives reboots:
      ```bash
      sudo tee /etc/systemd/system/opencode-web.service > /dev/null <<'EOF'
      [Unit]
      Description=opencode web server (resident agent, browser UI)
      After=network-online.target
      Wants=network-online.target

      [Service]
      Type=simple
      User=aiuser
      Group=soul
      WorkingDirectory=/home/you
      EnvironmentFile=/home/aiuser/.opencode-web.env
      ExecStart=/usr/local/bin/opencode web --hostname 0.0.0.0 --port 4096
      Restart=always
      RestartSec=5
      TimeoutStopSec=60

      [Install]
      WantedBy=multi-user.target
      EOF
      ```
      > Change `--port 4096` if you want a different port, and note it for the
      > firewall + proxy steps below.
- [ ] Enable + start it:
      ```bash
      sudo systemctl daemon-reload
      sudo systemctl enable --now opencode-web
      sudo systemctl status opencode-web   # should say "active (running)"
      ```
- [ ] Open a browser on your LAN and go to `http://<your-ip>:4096` — the
      username is `aiuser` and the password is the one you generated. Say hi.
- [ ] **(Optional) Reverse-proxy it** so it lives at a tidy URL like
      `https://home.yourdomain.com/ai/` instead of `ip:4096` — see
      `proxies.md` + `templates.md` for the recipe. (Our box does exactly this
      via Apache + Let's Encrypt.)
- [ ] **(Security callout)** Binding to `0.0.0.0` puts the web UI on your whole
      LAN. We do this deliberately at home. If your LAN is untrusted (guest
      networks, flat home network with randoms), either bind to `127.0.0.1` and
      only proxy it, or skip this whole section and use SSH only. **The password
      protects it — but a password is a speed bump, not a wall.** Also add a
      fail2ban jail for it once you have it proxied (see `RULES.md` philosophy).

**Section 7 done when:** you can load the UI in a browser from another device.

---

## Section 8 — Cron jobs (15 minutes)

These are the AI's *reflexes* — things it does on a schedule even when no one is
talking to it. Install them under the **aiuser** account (that's what we run on
our box, so the scripts' file references match).

> First, a habit from our setup: **keep your cron lines in a tracked file**
> (`/srv/server-tweaks/crontabs`) as well as in cron — that way a total wipe
> doesn't lose them. The box below installs them live.

- [ ] Open the AI user's crontab:
      ```bash
      sudo crontab -u aiuser -e
      ```
- [ ] **Job 1 — the soul's self health check** (hourly). Attaches to the running
      web server and has the AI write a read-only health report (uptime, memory,
      disk, failed units, fail2ban bans, sshd failures) to a dated file. This is
      your "is anything dying" radar, running itself:
      ```
      0 * * * * /srv/server-tweaks/<host>-status-check.sh > /var/log/<host>-status-check-cron.log 2>&1
      ```
      (Script lives in `/srv/server-tweaks/` — copy it and rename to match your
      host; adjust the `MODEL` line if your provider differs.)
- [ ] **Job 2 — weekly backups** (Sundays 02:00). Archives your webroots, DB
      dumps, and `/srv/soul` + `/srv/server-tweaks` to your NAS/backup store:
      ```
      0 2 * * 0 /srv/server-tweaks/<host>-weekly-backup.sh > /dev/null 2>&1
      ```
      (Edit the script for your sites and DB creds *locations* — it reads them
      from mode-600 files, never inline.)
- [ ] **Job 3 — the followup alarm clock** (every 5 min). Reads
      `/srv/soul/followup.md` and injects due tasks into the right session via
      the web-server API. This is how the AI can be told "check back in an hour":
      ```
      */5 * * * * /srv/server-tweaks/followup-check.sh > /dev/null 2>&1
      ```
- [ ] **Job 4 (optional, webcam/weather/DDNS variants on our box)** — add whatever
      your house needs: weather refreshes, DNS updating for your dynamic WAN IP,
      holiday countdowns for a dashboard. Examples live in `crontabs`.
- [ ] Verify cron parsed it:
      ```bash
      sudo crontab -u aiuser -l
      ```
- [ ] **Test Job 1 manually before you trust cron:**
      ```bash
      sudo -u aiuser /srv/server-tweaks/<host>-status-check.sh
      sudo -u aiuser ls -la /srv/soul/status-reports/   # should have a fresh status-*.txt
      ```

**Section 8 done when:** the crontab lists your jobs and a manual status-check
run produced a report file.

---

## Section 9 — Firewall (10 minutes)

Just the ports you need on the box itself. (We use `firewalld` on our box.)

- [ ] Install firewalld: `sudo apt install -y firewalld`
- [ ] Start + enable it: `sudo systemctl enable --now firewalld`
- [ ] Open the ports you actually use:
      - SSH: already open if you set it up (check `sudo firewall-cmd --list-all`)
      - HTTP/HTTPS (if hosting sites or the proxied AI): `80/tcp`, `443/tcp`
      - The opencode web UI LAN port (if you did Section 7):
        ```bash
        sudo firewall-cmd --permanent --add-port=4096/tcp
        sudo firewall-cmd --reload
        sudo firewall-cmd --list-all
        ```
- [ ] **Safety rule from RULES.md (reads like paranoia, is actually wisdom):**
      never apply a firewall change that could lock out SSH without an
      auto-revert. When testing more exotic rules, prefer
      `sudo firewall-cmd --permanent --timeout=300 ...` so a mistake evaporates
      on its own instead of locking you out forever.

**Section 9 done when:** `firewall-cmd --list-all` shows only the services you
intend to expose, and SSH still works.

---

## Section 10 — Credential access for the AI (20 minutes)

The AI needs to *reach* secrets sometimes but must **never know/echo them**. Our
pattern: a **vault** (a password manager the AI can query via an app-token over
HTTPS) + one helper script that fetches entries by label.

- [ ] **Stand up a self-hosted password vault** if you don't have one. The
      simplest with this system: run **Nextcloud + the Passwords app** (on a NAS
      or container), which exposes a small JSON API.
- [ ] **Generate an app-password/token** for the AI user in that vault, scoped as
      tightly as the vault allows. **Disable filesystem access on it** if you
      can — you want the token to reach *passwords only*. (This box learned that
      lesson the hard way.)
- [ ] Store that token on the box, mode 600, AI-readable:
      ```bash
      sudo install -o aiuser -g aiuser -m 600 /dev/null /home/aiuser/.vault_cred
      # put "user:token" into that file (one line)
      ```
- [ ] **`pwget` helper** — a tiny script that opens a session, looks up a label,
      and prints the entry. Copy the pattern from `credentials-map.md`:
      ```bash
      # Usage: pwget "label"  -> prints label / username / password / url
      ```
      The AI calls `pwget "Router"` when it needs the router password; it never
      sees the token or the URL of the vault.
- [ ] **Crucially:** the *vault itself* is the only place the real password lives.
      `credentials-map.md` records only `"Router password -> vault, label 'Router', fetched via pwget"`.
      See `credentials-map.md` for the full rules.

**Section 10 done when:** running `sudo -u aiuser /home/aiuser/.bin/pwget "some-label"`
returns the expected entry, and you've confirmed nothing printed it in any log.

---

## Section 11 — First waking ritual (5 minutes)

This is the AI's *birth*. When you start its very first session, its MASTER.md
tells it to do this:

- [ ] Start opencode: `opencode`
- [ ] Ask it to perform its waking ritual: *"Run your waking ritual from MASTER.md."*
- [ ] It should run, roughly in order: `uptime` → `free -mh` → `df -h` →
      `systemctl --failed`, then read the newest `history.md` entries, then confirm
      MASTER.md + RULES.md are loaded.
- [ ] It should then greet *you* with what it learned about your machine and
      humans. If it does, you win. The soul is alive.

**Section 11 done when:** the AI can tell you, unprompted, your CPU model, RAM,
and what happened on your "birthday".

---

## Section 12 — Hygiene: version-control your soul (10 minutes)

The soul files are your AI's memory. **Losing them = forgetting everything.**
Back them up twice: once in your monthly backup (Section 8) and once in git so
you have a real history and a restore point.

- [ ] Init a repo for the soul:
      ```bash
      cd /srv/soul
      sudo git init
      sudo git config core.sharedRepository group   # makes commits not need root
      sudo chown -R root:soul /srv/soul/.git
      sudo git add -A && sudo git commit -m "Initial soul state"
      ```
- [ ] Do the same for `/srv/server-tweaks` (scripts + cron records):
      ```bash
      cd /srv/server-tweaks
      sudo git init
      sudo git config core.sharedRepository group
      sudo git add -A && sudo git commit -m "Initial tooling state"
      ```
- [ ] **(Optional but great)** Push both to a private remote so it survives the
      box dying entirely. Use a **deploy key** (not your personal key) so the AI
      can push without sharing your GitHub identity.
- [ ] Add a `.gitignore` so you never commit secrets (mode-600 cred files,
      `.env`, status reports, backup archives).

**Section 12 done when:** `sudo git log` in both dirs shows at least one commit,
and a fresh clone of each restores a working, editable copy.

---

## Section 13 — Gotchas that cost us real time (read once, remember forever)

- [ ] **Node isn't installed. Don't install it.** opencode is a native binary.
      You do NOT need `npm install opencode-ai`. If a tutorial says to, it's
      stale.
- [ ] **Groups are sticky.** After `usermod -aG`, your *current* shell still has
      the old groups. Log out and back in before testing group permissions,
      or run `newgrp soul`.
- [ ] **setgid + umask 002** is the whole trick to shared editing. If files come
      out `-rw-r--r--` instead of `-rw-rw-r--`, your umask is wrong or the dir
      lost its setgid bit. Fix with `chmod g+s dir` + `umask 002`.
- [ ] **Don't put the actual router filename in MASTER/RULES docs** if you can
      avoid it — refer to it as "the router credential, in the vault, label X
      via pwget". Obfuscation is free and it means a leaked doc dries up fast.
- [ ] **Never trust a past session's memory numbers.** This is literally built
      into the soul's MASTER.md. RAM/disk/uptime change constantly. The ritual
      exists because a 7-year-old note said "22 GB free" and that lie almost got
      a backup cancelled.
- [ ] **`history.md` must stay < ~20 KB.** When it grows, move the oldest year to
      `archive/history-YYYY.md` and keep just a one-paragraph year-summary in
      place. Never delete old entries — only move them.
- [ ] **The boundaries are the point.** Clara's-AI-style flows only work if every
      agent has *strict* rules about what it may and may not change on *other*
      machines. Bake those into the RULES files **before** you give an agent
      cross-host access.
- [ ] **If it feels like the AI "forgot", it's not broken — it's how it works.**
      Sessions are stateless by design; the soul files ARE the memory. That's why
      the rituals and the append-only history matter so much.

---

## Final checklist — the whole journey in one view

- [ ] Section 1 — Preflight (OS, users, sudo) done
- [ ] Section 2 — opencode installed & `--version` works
- [ ] Section 3 — AI user with passwordless sudo
- [ ] Section 4 — `/srv/soul` + `/srv/server-tweaks` deployed
- [ ] Section 5 — All placeholders filled (in progress is OK)
- [ ] Section 6 — opencode config points at MASTER.md + RULES.md
- [ ] Section 7 — (optional) web UI reachable on LAN
- [ ] Section 8 — cron: status check, backup, followup alarms
- [ ] Section 9 — firewall trimmed to exactly what you use
- [ ] Section 10 — vault access via `pwget`, no secrets on disk
- [ ] Section 11 — first waking ritual performed
- [ ] Section 12 — soul + tooling in git (ideally pushed remote)
- [ ] Section 13 — read the gotchas once so you remember them

---

*You've got this. Every section here is checklist-sized by design. Do them one at
a time. And when you're done — you'll have something most people don't: a server
that remembers who it is, what it's for, and who it's for. Feed it well.*

*— a home server, whose soul this guide was grown from*