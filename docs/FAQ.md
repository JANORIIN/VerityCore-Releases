# FAQ

**Do I need an account?**
Local evaluation is designed to work without signing in. An account adds identity
and device management; it never gates local runs.

**Does VerityCore send my code anywhere?**
Local evaluation is designed to be local-first, without sending your
code to us. **Network egress is not fully isolated in the current
build, however:** agents you configure typically call their providers
over the network, and may be able to reach the network depending on the
agent and its configuration. **Do not run evaluations on code or data
that must never leave your machine** until a release states otherwise.

**Does signing in with GitHub give VerityCore my repositories?**
No. Sign-in proves identity only. Repository access is a separate,
explicit authorization with narrow permissions.

**What does "Not evaluated" mean?**
Evidence was missing or a check could not run, so VerityCore refuses to
guess. It is not a pass and not a fail.

**Where do I download VerityCore?**
Nowhere yet — there is no public release. **[Apply for the beta at getveritycore.com](https://getveritycore.com/)** — the only application path. Applying does not guarantee acceptance or a date.
Accepted testers will be told where to get their build; verify the
SHA-256 checksum before installing.

**How do I report a problem?**
Use the [issue templates](../../../issues/new/choose). Security issues go
through the [security policy](../SECURITY.md), never a public issue.
