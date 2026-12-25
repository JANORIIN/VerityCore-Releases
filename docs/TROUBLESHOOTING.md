# Troubleshooting

> **Status: closed beta in preparation — no public release yet, and beta
> applications are not open yet. When they open, they will be announced
> in this repository, currently VerityCore's only official public
> channel.** There
> is no public release yet; this page is ready for accepted beta
> testers.

## The installer is blocked by SmartScreen
Verify the SHA-256 checksum first (see [Install](INSTALL.md)). Beta
signing status is stated with each release. Never disable Windows
security to proceed; follow only your beta invitation's instructions.

## My agent is not detected
Confirm the agent runs from a terminal, then re-open Agents and refresh.
VerityCore only offers agents it can actually verify.

## A run says "Not evaluated"
A required check could not run or evidence was incomplete. Open the run
in History to see which check is missing. If you believe evidence
existed, file a [wrong verdict report](../../../issues/new?template=wrong_verdict.yml).

## Evaluation cannot start
Check that the project is a Git repository with a clean, committed
baseline, and that no other evaluation is already running.

## Something else
Search [existing issues](../../../issues), then open a
[bug report](../../../issues/new?template=bug_report.yml) with your version,
Windows version, and steps to reproduce. Redact secrets and private code.
