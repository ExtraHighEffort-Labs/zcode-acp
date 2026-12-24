# Security and privacy

## Report a security concern

Sign in to GitHub and [report a vulnerability privately](https://github.com/ExtraHighEffort-Labs/zcode-acp/security/advisories/new). You can also open [Security advisories](https://github.com/ExtraHighEffort-Labs/zcode-acp/security/advisories) and select **Report a vulnerability**. If you cannot access the private form, wait for a confidential route before disclosing details. Never use a public issue for a vulnerability.

Include the affected bridge version and channel, Windows and Desktop versions, the impact, and the smallest safe steps that reproduce it in a disposable project. An edited error message or a short example using invented data is enough.

Exclude credentials, cookies, account identifiers, raw logs, project paths, private code, conversation exports, screenshots containing personal details and profile folders. If a credential may have leaked, use the account provider’s tools to secure the account. Do not send the credential as evidence.

### Supported versions

Security fixes target the [latest published Windows x64 release](https://github.com/ExtraHighEffort-Labs/zcode-acp/releases/latest). Check its version before upgrading. Reports about older builds or a local candidate are welcome. Include the exact version and avoid repeating a harmful action to confirm it.

## Before you install

Use the versioned Windows assets from [ExtraHighEffort Labs releases](https://github.com/ExtraHighEffort-Labs/zcode-acp/releases). The v0.1.4 installer is **unsigned**. [Checking SHA-256](README.md#verify-your-download) detects a mismatch with the published hash. It cannot identify the publisher or protect against someone replacing both files and their hashes. Follow Windows and organizational trust guidance.

Use a trusted Node.js installation, or the runtime inside ZCode Desktop that Setup selects when Node.js is absent. Keep the bridge, its data and the Desktop installation on a trusted local disk under your own Windows user. Avoid shared writable folders. The updater trusts the public release repository, checks the release assets, hashes and package contents, then tests ACP startup. That test cannot prove that a particular account or project will work. See [updates and rollback](README.md#updates-and-rollback).

## What leaves your PC

- **Z.ai** handles account and quota checks and remote model inference. The bridge uses the existing ZCode Desktop sign-in and temporary authorization for the selected individual plan. Leave T3 Code’s Variables empty. Do not pass credentials as arguments or environment overrides. There is no pay-as-you-go fallback.
- The provider also accepts `--plan=bigmodel`, an unconfirmed preview for the BigModel Individual Coding Plan. That provider reads the BigModel sign-in from ZCode Desktop, sends account checks to `bigmodel.cn` and sends prompts, code and tool results to `open.bigmodel.cn`. Its data stays in `%USERPROFILE%\.zcode-acp\bigmodel-individual`, or `bigmodel-individual-development` for the Development channel. Z.ai remains the default and one provider never uses both.
- Setup’s **Verify online** option and the `/quota` command contact Z.ai. Model requests consume plan allowance and may include messages, project instructions, code, pinned notes, worker context and tool results. Only work with data you can share with the provider.
- **ZCode’s official plugin tools**, when used, contact `zcode.z.ai` with your ZCode session and the sign-in token of the selected plan. This also applies to a BigModel provider.
- **GitHub** receives release requests during manual checks and downloads or when you opt into background updates. Those checks do not require GitHub login or Z.ai credentials.
- **Tools and MCP servers** can read files, change data or contact external services. Review project instructions and enabled integrations. Choose **Supervised** in T3 and **Ask before changes** in the bridge for first use. Some reads can proceed without a prompt. More permissive client settings can automatically approve operations. A local request budget does not constrain unrelated tools.

## Local records and reports

Stable uses `%USERPROFILE%\.zcode-acp\individual`. Development uses `%USERPROFILE%\.zcode-acp\individual-development`. A BigModel provider uses `bigmodel-individual` or `bigmodel-individual-development` in the same place. Each profile has its own preferences, logs and session records. Both share the Desktop account and allowance. Records may contain plaintext messages, file contents, paths, tool results, optional project memory and checkpoint data. New isolated Git worktrees live in the channel’s worktrees folder. Review them with Git before removing the profile. Existing worktrees stay in their original locations. Protect backups as carefully as project files.

In a thread, `/support preview` displays a report. Inspect it first. Run `/support` to save a JSON file in the profile’s `support` folder. The report contains runtime versions, selected controls, usage counters and recent error categories. Standalone `--support` saves only runtime information. Reports omit raw messages, credentials, paths, account identifiers and logs. Saving does not upload anything. Review the actual saved file before sharing a short relevant excerpt.

Version 0.1.4 can keep a `runtime` folder in the profile with an unmodified copy of the ZCode CLI (about 140 MB), used if a later Desktop build is not verified yet, and a `compile-cache` folder with compiled ZCode code. Neither holds conversations or credentials. Opening a conversation starts ZCode early and makes one anonymous feature lookup to `zcode.z.ai`. No account request is made until you use the conversation.

## Remove local data

1. Stop work, remove the local provider from T3 Code and close processes using that installation. Preserve any records you need in a private backup.
2. To remove **only the software**, move `%USERPROFILE%\.zcode-acp\installs\stable` or `installs\development` to a private backup location. This removes that channel’s launcher and rollback builds from their normal location.
3. To erase a channel’s local bridge history as well, first confirm the correct profile path above. Removing that profile also removes its conversations, controls, reports, project memory and checkpoints. Delete only the selected profile and any backup copies you no longer need. To remove just a report, delete only the matching JSON file.
4. Leave ZCode Desktop’s own data and other channels alone. T3 Code, Desktop, external tools and Z.ai manage their own records. Removing local bridge files does not retract sent data or undo workspace changes.
