# Security policy

VerityCore evaluates AI agents that run code. We take reports about its isolation,
verification, update mechanism, and data handling seriously.

## Reporting a vulnerability

Please do **not** open a public issue for a security concern.

Use GitHub's private vulnerability reporting for this repository
(Security tab → Report a vulnerability) when available. If it is not
available, open an issue titled "Security contact request" with no technical
details, and JANORIN will provide a private channel.

Include: affected version, a description of the issue, steps to reproduce with
non-sensitive test data, and the impact you believe it has. Never include real
credentials or private customer code.

## Scope

- The VerityCore desktop application and its installer/updater.
- This repository's release artifacts and update feed.

Out of scope: vulnerabilities in third-party agents or model providers you
configure inside VerityCore (report those to their vendors), and issues that
require already-compromised local administrator access.

## Our commitments

- We acknowledge reports and keep you updated on remediation.
- Fixes ship through the signed update feed and are described in release notes.
- Known limitations are documented in the README rather than hidden.
