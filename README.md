<div align="center">

![VerityCore — Know what your agents actually proved](assets/hero-banner.svg)

### Know what your agents actually proved.

**Independent evaluation for AI coding agents, by JANORIN.**
Your agent says "done." VerityCore checks whether it actually proved it.

**This repository is currently VerityCore's only official public channel.**
[Closed beta status](#availability) · [Discussions](../../discussions)

[![Closed beta in preparation](https://img.shields.io/badge/Closed%20beta-in%20preparation-d29922?style=for-the-badge&logo=github)](#availability)
[![Report a bug](https://img.shields.io/badge/Report%20a%20bug-Issues-d73a49?style=for-the-badge&logo=github)](../../issues/new/choose)
[![Discussions](https://img.shields.io/badge/Ask-Discussions-1f6feb?style=for-the-badge&logo=github)](../../discussions)

<sub>Windows 10/11 (planned first platform) · Local-first by design · Closed beta in preparation — no public release yet</sub>

</div>

---

## The problem

AI coding agents finish a task and tell you everything passed. That is a
**claim**, not evidence. The agent graded its own homework — in its own
environment, against checks it could see, and sometimes change.

## The VerityCore answer

VerityCore is designed to run the agent under controlled conditions, then
verify the result **independently of the agent**: against a recorded
baseline, with acceptance and regression checks outside the agent's
control, a pristine patch replay, and evidence you can audit.

| | Agent's own report | VerityCore verdict |
|---|---|---|
| Who checks? | The agent itself | Independent checks, outside agent control |
| Baseline | Whatever the agent remembers | Recorded before anything runs |
| Missing evidence | Quietly ignored | **Not evaluated** — never a silent pass |
| Result | "Trust me, done." | Pass / Fail / Not evaluated, with evidence |

## How it works

| Step | What happens |
|---|---|
| **1. Baseline** | Your repository state is recorded before anything runs. |
| **2. Isolated run** | The agent works inside an isolated environment with explicit permissions. |
| **3. Independent checks** | Acceptance and regression tests run outside the agent's control, and the patch is replayed on a pristine checkout. |
| **4. Evidence** | Every run produces auditable evidence bound to its identity. |
| **5. Verdict** | Pass, fail, or *not evaluated* — a result that fails the checks or does not reproduce in replay does not pass, and missing evidence stays missing. |

> **Execution ≠ acceptance ≠ security assurance.** VerityCore separates
> what ran, what passed, and what was proven.

## See it

| Evaluate | Agents |
|---|---|
| ![New evaluation](assets/evaluate.svg) | ![Agents](assets/agents.svg) |

| History & verdicts | Overview |
|---|---|
| ![History](assets/history.svg) | ![Overview](assets/overview.svg) |

| Settings & isolation boundaries | |
|---|---|
| ![Settings — current defaults, including the honest note that a Git worktree is not a security sandbox](assets/settings.svg) | |

<sub>Screenshots show sample data for illustration — projects, runs, and
figures are not real qualified results. An agent shown as detected or
"Ready" is not the same as qualified: qualification requires passing the
full protocol inside isolation.</sub>

## Availability

> **Closed beta in preparation — no public release yet.** There is no
> public download yet, and this repository's Releases page has no
> installer.
>
> **Beta applications are not open yet.** When they open, they will be
> announced in this repository — currently VerityCore's only official
> public channel. Watch this repository for that announcement, or join
> [Discussions](../../discussions) to follow along and ask questions.
> Please do not post an email address, secrets, or private code in a
> public issue or discussion. See [Closed beta status](docs/BETA.md).
>
> Accepted testers will be told exactly where to get their build and how
> to verify its SHA-256 checksum. Anyone offering a VerityCore download
> anywhere else today is not us.

**Planned system requirements**

- Windows 10 or 11 (64-bit)
- A Git repository to evaluate
- An AI coding agent you already use

## What VerityCore is — and is not

- It **is** an independent evaluation layer: it checks an agent's work
  under controlled conditions and issues a verdict tied to evidence.
- It is **not** a coding agent, not an in-editor code-review tool, and
  not a replacement for your project's own tests.

## Independent verification, in preparation

Beyond project tests, VerityCore is building verification criteria
derived from the task description itself, sealed before the agent runs
and hidden from it, so a weakened project test can be flagged rather
than quietly trusted. This layer starts advisory and only becomes a
binding gate after its accuracy is measured on known-outcome tasks.
**Advisory means** the signal is shown alongside the verdict as an extra
warning; by itself it neither accepts nor rejects a run.

That does not soften the binding checks. The verdict rests on the
recorded evidence of the checks that actually ran — baseline,
independent acceptance/regression checks, and pristine patch replay. A
result that fails those checks, or whose replay does not reproduce, does
not pass; when that evidence is missing, the result is *not evaluated*,
never a silent pass. The advisory signal adds a warning on top of that
verdict — it does not replace it in either direction.

## Principles

- **Local-first by design.** Local evaluation is designed to work
  without an account and without sending your code to us.
- **Fail closed.** If evidence is missing or a check cannot run, the
  result is *not evaluated* — never a silent pass.
- **Identity ≠ repository access.** GitHub sign-in proves identity only;
  repository permissions are always a separate, explicit grant.
- **No mock success.** Unavailable providers and unfinished integrations
  are shown honestly, never faked.

## Feedback — we read everything

| I want to… | Go to |
|---|---|
| Report a bug | [New bug report](../../issues/new?template=bug_report.yml) |
| Challenge a verdict I think is wrong | [Wrong verdict report](../../issues/new?template=wrong_verdict.yml) |
| Report an install or update problem | [Install problem](../../issues/new?template=install_problem.yml) |
| Request a feature | [Feature request](../../issues/new?template=feature_request.yml) |
| Ask a question or discuss | [Discussions](../../discussions) |
| Report a security issue privately | [Security policy](SECURITY.md) — please do **not** open a public issue |

**Never paste secrets, tokens, passwords, or private code into an
issue.** Redact first; describe the shape of the problem instead.

## FAQ

<details>
<summary><b>Can I download VerityCore today?</b></summary>

No public download exists yet, and beta applications are not open yet.
When they open, they will be announced in this repository. Watch this
repository, or join [Discussions](../../discussions) to follow along.

</details>

<details>
<summary><b>Does VerityCore send my code to the cloud?</b></summary>

Local evaluation is designed to be local-first: without an account and
without sending your code to us. **Network egress is not fully isolated
in the current build, however:** agents you configure typically call
their providers over the network, and may be able to reach the network
depending on the agent and its configuration. **Do not run evaluations
on code or data that must never leave your machine** until a release
states otherwise.

</details>

<details>
<summary><b>What does "Not evaluated" mean?</b></summary>

It means the evidence needed for a verdict was missing or a check could
not run. VerityCore never converts missing evidence into a pass.

</details>

<details>
<summary><b>Which agent adapters are in preparation?</b></summary>

No adapter is qualified yet. Claude Code is the first qualification
target; beta testers should expect to start there, not with the full
list. VerityCore is designed to be vendor-neutral, with 18 named local
adapters in preparation: Claude Code, Codex CLI, GitHub Copilot CLI,
Cursor Agent CLI, Google Antigravity CLI, Cline CLI, Aider, Gemini CLI,
Pi Coding Agent, Grok Build CLI, Qwen Code CLI, Factory Droid CLI,
Devin CLI, Kilo Code CLI, Amp CLI, Kiro CLI, ZCode CLI, and OpenCode CLI. **In preparation — not yet qualified:**
an adapter is only presented as qualified after it passes the full
qualification protocol inside isolation.

</details>

<details>
<summary><b>Is this open source?</b></summary>

No. This repository contains documentation and feedback channels only —
the application source is not published here.

</details>

## Documentation

- [Closed beta status](docs/BETA.md)
- [Install, update & uninstall](docs/INSTALL.md)
- [Getting started](docs/GETTING-STARTED.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [FAQ](docs/FAQ.md)
- [Support](SUPPORT.md)
- [Changelog](CHANGELOG.md)

## Limitations, plainly

- **Windows first.** Windows 10/11 (64-bit) is the planned first
  platform; macOS and Linux are not available yet.
- **Adapters are not yet qualified.** Detection is not qualification.
  Claude Code is the first qualification target.
- **Network egress is not fully isolated** in the current build: agents
  may be able to reach the network depending on the agent and its
  configuration. **Do not run evaluations on code or data that must
  never leave your machine** until a release states otherwise.
- **Independent verification starts advisory** — shown as an extra
  signal, not a binding accept/reject gate — until its accuracy is
  measured on known-outcome tasks.
- **No public release yet**, so there is nothing to install today.

## Official channel

This repository, `JANORIIN/VerityCore-Releases`, is currently
VerityCore's **only official public channel**: status, documentation,
feedback, and — when they exist — releases all live here. There is no
official website, download mirror, or application form operating today.
Treat any other download source, and any page claiming otherwise, as
not us.

## Status

**Closed beta in preparation — no public release yet, and beta
applications are not open yet.** When applications open, they will be
announced in this repository. Public availability
follows the beta gates: qualified real-agent runs, an audited installer
payload, and a stated signing status with SHA-256 verification.

---

<div align="center">
<sub>VerityCore by JANORIN · Know what your agents actually proved.</sub>
</div>
