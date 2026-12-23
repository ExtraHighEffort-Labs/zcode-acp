# ZCode ACP releases

## 0.1.3

[Install and verify](README.md#install) · [Upgrade or roll back](README.md#updates-and-rollback) · [Compatibility](README.md#compatibility) · [Private security reporting](SECURITY.md#report-a-security-concern)

- Complete local commands in T3 Code without leaving a thread stuck on Working.
- Detect Desktop account changes even when file timestamps stay the same. Block updates when TLS verification is disabled.
- Handle Windows update extraction paths containing non-ASCII characters.
- Check Desktop prerequisites before changing the installation. Test the incoming launcher before selecting it. A first install no longer claims to have restored a nonexistent version.
- Preserve update choices by channel. Check the Desktop catalog again before authorizing model requests. Reject invalid settings without quoting their contents.
- Strengthen package checks and include the missing upstream modification notice in the compiled launcher resolver.
- Include an archive-local Windows executable for compatibility testing. Use Setup or the manual ZIP instructions to configure T3 Code. This release does not establish registry availability.

The Windows x64 installer is unsigned. Download the matching SHA-256 file and compare the hash. Upgrade v0.1.2 in the same channel and restart the provider. Existing launcher paths stay the same.

## 0.1.2

[Windows release](https://github.com/ExtraHighEffort-Labs/zcode-acp/releases/tag/v0.1.2) · [Installation and checksums](README.md#install) · [Compatibility](README.md#compatibility) · [Help](HELP.md)

First public Windows x64 distribution. Download **Setup.exe** and its matching checksum. The installer is unsigned. If you prefer PowerShell, use the versioned Windows ZIP and ZIP checksum. The GitHub source archives contain the public documentation and notices.

### Setup

- Check Node.js, ZCode Desktop and sign-in locally, then copy the two fields for T3 Code. The installer supports keyboard navigation and reduced motion.
- Choose separate Stable and Development installations. Both use the same Desktop sign-in.
- Opt into daily background update checks. Each installation verifies the package and checks ACP startup. A failed startup check restores the previous selection.
- Upgrading from 0.1.1 requires a manual install once. Restart the provider after updating.

### In a thread

- Set a local request budget, inspect routing, enable optional project memory or review interrupted actions.
- Check the Desktop runtime and see a limited-mode warning on unverified builds.
- Preview a support report before choosing what to share.

### Requirements

Windows x64, x64 Node.js 24 or newer, T3 Code and ZCode Desktop with a Z.ai Individual Coding Plan. The launcher checks SQLite transaction support before starting the agent. Advanced controls require the verified Desktop 4.2.0 runtime. Model requests use your plan allowance.
