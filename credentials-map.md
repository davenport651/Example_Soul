# Credentials Map

This file records WHERE secrets live — never the secrets themselves.

## Rules for this file and all AI usage

- **Never emit credential contents** (usernames, passwords, API tokens, private keys, secret URLs) in output or in internal reasoning. Refer only to locations/labels. Assume AI output — including reasoning — may be scraped or used for training data. Verify values by comparison and report pass/fail or masked form only. (See `RULES.md`.)
- **Human-controlled domains:** credentials belonging to human-controlled systems (see `docker.md`) are not managed by the AI. See those files.

## Accounts

- **<ai user> (system user):** Login password generated on <date>; given to the owner to store in their password manager (vault). Not stored on this machine — the AI never needs it thanks to passwordless sudo.
- **<ai user> web service:** credentials in `/home/<user>/.<service>.env` (mode 600). Never inline.
- **<owner> (owner):** Human account; root sudo requires the owner's password.

## Secrets in config files

- **<api credentials>:** Stored in <location> (mode 600), used by <service>. Revocable by the owner anytime.
- **Vault access (password manager):** App token in `/home/<user>/.<cred>` (mode 600, format `user:token`). **Scope note:** tokens may reach more than the intended app after a misconfiguration — treat the blast radius conservatively. Helper script `/home/<user>/.bin/pwget LABEL` fetches an entry via the vault's API. Free of credentials itself.
- **<service DB creds>:** DB user/password/root + salts (mode 600) for containers on <host>. Old/leaked creds must never be reused.

## What NOT to do

- Never write a plaintext secret into `history.md`, `MASTER.md`, `RULES.md`, or
  any state file. If a secret rotates, record WHERE the new value lives — not
  the value.