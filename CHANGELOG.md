# ZCode ACP releases

## 0.1.3

[Windows release and checksums](https://github.com/ExtraHighEffort-Labs/zcode-acp/releases/tag/v0.1.3)

- Complete local commands in T3 Code without leaving a thread stuck on Working.
- Detect Desktop account changes even when file timestamps stay the same. Block updates when TLS verification is disabled.
- Handle Windows update extraction paths containing non-ASCII characters.
- Check Desktop prerequisites before changing the installation. Test the incoming launcher before selecting it. A first install no longer claims to have restored a nonexistent version.
- Preserve update choices by channel. Check the Desktop catalog again before authorizing model requests. Reject invalid settings without quoting their contents.
- Strengthen package checks and include the missing upstream modification notice in the compiled launcher resolver.
- Include an archive-local Windows executable for compatibility testing. Use Setup or the manual ZIP instructions to configure T3 Code. This release does not establish registry availability.

The Windows x64 installer is unsigned. Download the matching SHA-256 file and compare the hash. Upgrade v0.1.2 in the same channel and restart the provider. Existing launcher paths stay the same.

## 0.1.2

First public Windows x64 distribution.

- Two-step Windows installer with local checks, keyboard controls, reduced motion and copy buttons for T3 Code.
- Optional daily update checks, verified downloads and rollback on startup failure.
- Tested Desktop compatibility matrix and limited-mode warnings.
- Local support reports with a preview before sharing.
- Separate stable and development channels, opt-in project memory, model routing, request limits and interrupted-action recovery.
- The launcher checks SQLite transaction support before starting a session.

This release requires Node.js 24+ and a Z.ai Individual Coding Plan. The Windows installer is unsigned.
