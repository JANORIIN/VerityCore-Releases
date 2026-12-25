# Install, update & uninstall

> **Status: closed beta in preparation — no public release yet, and beta
> applications are not open yet. When they open, they will be announced
> in this repository, currently VerityCore's only official public
> channel.** There
> is no release and no installer to download yet. The steps below
> describe how installation will work for accepted beta testers;
> until then, any VerityCore download offered anywhere is not from us.

## Before you install (accepted beta testers)

1. Download the installer **only** from this repository's Releases
   page, using the link in your invitation.
2. Verify the SHA-256 checksum published with the release:

   ```powershell
   Get-FileHash .\VerityCore-Setup.exe -Algorithm SHA256
   ```

   The value must match exactly. If it does not, delete the file and
   tell us via an [install problem issue](../../../issues/new?template=install_problem.yml).
3. Run the installer. It installs for your user account; administrator
   rights are not required for normal use.

## SmartScreen

The signing status of any beta build will be stated plainly with that
release, together with its SHA-256 checksum. If Windows SmartScreen
warns you, stop, verify the source and checksum, and follow only the
instructions in your beta invitation. **Never disable Windows security
features** to install VerityCore — if anything asks you to, stop and
report it.

## Update

Once releases exist, VerityCore will check for updates and verify the
update manifest before applying anything. You will also be able to
download a newer release manually and install it over the existing
version; your local data is kept.

## Uninstall

Windows Settings → Apps → VerityCore → Uninstall. Local evaluation
data remains in your user profile unless you delete it; the uninstaller
tells you where it is.

## Requirements

- Windows 10 or 11, 64-bit
- Git installed and available on PATH
- An AI coding agent you already use
