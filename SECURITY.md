# Security policy

## Reporting a vulnerability

Please report security issues **privately** through GitHub's private
vulnerability reporting on this repository (Security tab → Report a
vulnerability). Do not open a public issue, and do not include secrets
or private code in your report.

Tell us: the version affected, what an attacker could do, and steps to
reproduce with your own test data.

## Supported versions

VerityCore is in closed beta preparation, with no public release yet
and beta applications not open yet. This repository is currently its
only official public channel. Once distribution begins, only the
latest release will be supported; always update before reporting.

## Known limitation: network egress

Network egress is not fully isolated in the current build. Agents you
configure typically call their providers over the network, and may be
able to reach the network depending on the agent and its configuration.
**Do not run evaluations on code or data that must never leave your
machine** until a release states otherwise.

## What VerityCore will never ask you to do

- Disable Windows security, antivirus, or SmartScreen.
- Paste tokens, passwords, or API keys into an issue.
- Download VerityCore from anywhere except the channel named in your
  beta invitation or this repository's Releases. No public release
  exists yet, so any public download offered today is not from us.
