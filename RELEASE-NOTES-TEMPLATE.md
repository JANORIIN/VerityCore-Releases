# VerityCore <version>

> Closed beta build for accepted testers. There is no public release
> until a release here says so plainly.

## Download
- Installer: `VerityCore-Setup-<version>.exe`
- SHA-256: `<checksum>` — verify it before installing; if it does not
  match exactly, delete the file and report it.
- Windows 10/11, 64-bit.
- Signing status: <state plainly whether this build is code-signed>.
  If Windows SmartScreen warns, stop, verify the source and checksum,
  and follow only the instructions in your beta invitation. Never
  disable Windows security features to install VerityCore.

## Highlights
-

## Changes
-

## Fixes
-

## Agent adapters
- Qualified in this build: <list only adapters that passed the full
  qualification protocol inside isolation, or "none yet">.
- In preparation — not yet qualified: <list>. Detection is not
  qualification.

## Known limitations
- Early-access software; formats and verdict semantics may change.
- **Network egress is not fully isolated in this build.** Agents may
  be able to reach the network depending on the agent and its
  configuration. **Do not evaluate code or data that must never leave
  your machine** until a release states otherwise.
- Independent verification is advisory in this build — shown as an
  extra signal, not a binding accept/reject gate — until its accuracy
  is measured on known-outcome tasks.
- Verdicts cover only the tasks and checks that actually ran; missing
  evidence is reported as *not evaluated*, never as a pass.

## Feedback
Bugs, wrong verdicts, and feature requests:
https://github.com/JANORIIN/VerityCore-Releases/issues
Beta status and announcements: https://github.com/JANORIIN/VerityCore-Releases

— JANORIN
