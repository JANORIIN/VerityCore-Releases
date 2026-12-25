# Closed beta status

> **Closed beta in preparation — no public release yet, and beta
> applications are not open yet.**

This repository, `JANORIIN/VerityCore-Releases`, is currently
VerityCore's **only official public channel**. Status, documentation,
feedback, and — when they exist — releases all live here. There is no
official website, download mirror, or application form operating today.

## What this means today

- There is **nothing to download or install yet**. This repository's
  Releases page has no installer.
- **Beta applications are not open yet.** There is no form to fill in
  and no address to apply to today.
- When applications open, they will be **announced in this
  repository**, with the exact application path and requirements
  stated in that announcement.
- Anyone offering a VerityCore download, beta place, or application
  form anywhere else today is not us.

## Following along

- **Watch this repository** on GitHub to be notified of announcements
  and releases.
- Join [Discussions](../../../discussions) to ask questions and follow
  development.
- Please do **not** post an email address, secrets, tokens, passwords,
  or private code in a public issue or discussion.

## What the closed beta will require

- Windows 10 or 11 (64-bit) — the planned first platform.
- A Git repository to evaluate.
- An AI coding agent you already use. Claude Code is the first
  qualification target; no adapter is qualified yet, and beta testers
  should expect to start there rather than with the full adapter list.

Accepted testers will be told exactly where to get their build and how
to verify its SHA-256 checksum before installing. The signing status of
any beta build will be stated plainly with that release. Never disable
Windows security features to install VerityCore.

## Known limitations, plainly

- **Network egress is not fully isolated** in the current build:
  agents may be able to reach the network depending on the agent and
  its configuration. **Do not run evaluations on code or data that
  must never leave your machine** until a release states otherwise.
- **Independent verification starts advisory** — an extra signal next
  to the verdict that by itself neither accepts nor rejects a run —
  until its accuracy is measured on known-outcome tasks.
- Missing evidence is reported as *not evaluated*, never as a pass.
