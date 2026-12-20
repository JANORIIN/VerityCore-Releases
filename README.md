<p align="center">
  <img src="assets/banner.png" alt="VerityCore — Evidence before trust. Evaluate AI coding agents on your own repository and get a verdict backed by evidence you can inspect. By JANORIN." width="100%">
</p>

<p align="center">
  <strong>A trusted platform for evaluating AI coding agents' work.</strong><br>
  Run repeatable tasks from your own repository, verify the result independently,<br>
  and get a verdict backed by evidence — not a score you take on faith.
</p>

<p align="center">
  <a href="https://github.com/JANORIIN/VerityCore-Releases/releases/latest"><strong>Download for Windows</strong></a>
  ·
  <a href="#how-verification-works">How verification works</a>
  ·
  <a href="#feedback">Give feedback</a>
  ·
  <a href="#limitations">Limitations</a>
</p>


> [!IMPORTANT]
> **VerityCore is in early access with a small group of invited users.** This repository is its public home for release notes and feedback. The source code is proprietary and is not published here. Expect rough edges — and please tell us about them. That is exactly what this page is for.

## What VerityCore does

Public leaderboards cannot tell you whether an agent can be trusted with *your* code. VerityCore answers that locally, with evidence:

- **Evaluates agents on your repository** — repeatable tasks with acceptance criteria, run in an isolated workspace pinned to a known revision. Your source repository is never modified by an evaluation.
- **Verifies independently** — the agent's own claim of success is never the verdict. Acceptance and regression checks run separately, and the patch is replayed on a clean revision before a verdict is recorded.
- **Records evidence, not just outcomes** — what ran, what passed, what failed, how long it took, and what it cost where provider prices are known.
- **Compares agents fairly** — the same task, the same criteria, the same verification, across the agents and models you configure. VerityCore is vendor-neutral: it evaluates agents, it does not sell one.
- **Keeps data local-first** — projects, tasks, runs, and evidence live on your machine. Agent credentials stay with each agent's own tooling.

<p align="center">
  <img src="assets/overview.png" alt="VerityCore overview: assurance status with measured facts and recent verdicts" width="100%">
  <br><em>Assurance status first — verdicts, evidence, and qualification status, with denominators. Product UI with sample data.</em>
</p>

Built for engineering teams adopting more than one coding agent, platform teams deciding where agent autonomy is safe to widen, and anyone who has to justify an agent decision to a reviewer with evidence instead of anecdotes.

## How verification works

1. **Baseline gate** — before an agent runs, the task's checks must behave as expected on the untouched revision. A task that cannot fail cannot prove anything.
2. **Isolated run** — the agent works in an isolated workspace at a pinned revision, under the boundaries shown in Settings → Security &amp; isolation.
3. **Independent checks** — acceptance criteria and regression checks are evaluated separately, so "did the new thing" and "broke the old thing" are never blurred into one number.
4. **Pristine replay** — the patch is replayed onto a clean revision and re-verified. A result that only works inside the agent's own workspace does not pass.
5. **Verdict with evidence** — accepted, not accepted, or no verdict, each with the run report behind it. "No verdict" is a first-class outcome: when evidence is insufficient, VerityCore says so instead of guessing.

<p align="center">
  <img src="assets/new-evaluation.png" alt="Starting a new evaluation: project, task, and agent configuration" width="100%">
  <br><em>Starting an evaluation: project, task with acceptance criteria, agent configuration. Product UI with sample data.</em>
</p>

## Download and install

1. **Download** the latest installer for Windows (64-bit) from [Releases](https://github.com/JANORIIN/VerityCore-Releases/releases/latest). macOS and Linux builds are not available yet.
2. **Verify** the download against the SHA-256 checksum published with each release.
3. **Install** and start your first evaluation. Updates are checked against this repository's releases, and the app verifies the update feed's signature before downloading — if verification fails, the update is refused.

> [!WARNING]
> The installer may not yet carry a commercial code-signing certificate, so Windows SmartScreen may warn on first run. Only proceed if you downloaded from this repository and the checksum matches. Release notes will say so plainly until signing is in place.

## Trust and boundaries, stated plainly

<p align="center">
  <img src="assets/settings-trust.png" alt="Settings: Security and isolation boundaries are always visible" width="100%">
  <br><em>Security &amp; isolation settings are always visible, never collapsed or hidden. Product UI with sample data.</em>
</p>

- Isolation boundaries and their limits are shown in the app, in Settings → Security &amp; isolation. Read them before running agents on sensitive code.
- Worktree isolation is **not** an operating-system sandbox, and the app says so where you choose it.
- Verdicts describe the tasks and checks that actually ran. VerityCore does not certify an agent as generally "safe" or "qualified" beyond the evidence recorded.

## Limitations

- **Early-access software.** Features, formats, and verdict semantics may change between releases. Release notes call out breaking changes.
- **Windows only** for now.
- **Network egress is not fully isolated** in the current release: agents may be able to reach the network depending on the agent and its configuration. Do not run evaluations on code or data that must never leave your machine until a release states otherwise.
- **No qualification claim without evidence.** Readiness indicators in the app are not qualifications. An agent is only as proven as the recorded verdicts behind it.
- **Costs are estimates** where shown, computed from the price table you configure; your provider's invoice is the source of truth.

## Feedback

Until a dedicated website exists, GitHub is VerityCore's home — downloads, release notes, and your voice.

| | |
|---|---|
| 🐛 **Found a bug?** | [Open a bug report](https://github.com/JANORIIN/VerityCore-Releases/issues/new?template=bug-report.yml) |
| 💬 **Tried it?** | [Share feedback](https://github.com/JANORIIN/VerityCore-Releases/issues/new?template=feedback.yml) — what worked, what confused you, what would make you trust a verdict more |
| ✨ **Missing something?** | [Request a feature](https://github.com/JANORIIN/VerityCore-Releases/issues/new?template=feature-request.yml) |
| 🔒 **Security concern?** | Do not open a public issue — see [SECURITY.md](SECURITY.md) |

Include your VerityCore version, Windows version, and steps to reproduce. **Never paste API keys, tokens, or private code into an issue.**

## FAQ

<details>
<summary><strong>Is VerityCore open source?</strong></summary>

No. VerityCore is proprietary software by JANORIN. This repository contains downloads, documentation, and feedback channels only.
</details>

<details>
<summary><strong>Does my code leave my machine?</strong></summary>

Evaluations run locally. However, the agents you configure typically call their providers' models over the network, and the current release does not fully isolate network egress (see [Limitations](#limitations)). What an agent sends to its provider is governed by that provider.
</details>

<details>
<summary><strong>Which agents can it evaluate?</strong></summary>

Agents are configured through adapters in the app; the supported set grows over time and is listed in the app and release notes.
</details>

<details>
<summary><strong>Why "no verdict" instead of a score?</strong></summary>

Because a confident number built on insufficient evidence is worse than an honest "we don't know yet." Verdicts in VerityCore are backed by checks that actually ran.
</details>

<details>
<summary><strong>How do I get access?</strong></summary>

VerityCore is currently available to a small group of invited users while it is proven on real repositories. Watch this repository for release notes and wider availability.
</details>

## License

VerityCore is proprietary software. All rights reserved. Downloading or using VerityCore does not grant any right to copy, modify, redistribute, or reverse-engineer it, except as expressly permitted by JANORIN in writing or by applicable law. Full terms accompany the installer.

---

<p align="center">
  <strong>VerityCore</strong> — evidence before trust.<br>
  by <strong>JANORIN</strong>
</p>
