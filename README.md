# ZCode ACP

Use a **Z.ai Individual Coding Plan** in T3 Code through your signed-in ZCode Desktop installation. The bridge runs locally on Windows x64.

[Download the latest release](https://github.com/ExtraHighEffort-Labs/zcode-acp/releases/latest) · [Report a problem](https://github.com/ExtraHighEffort-Labs/zcode-acp/issues/new/choose) · [Release notes](CHANGELOG.md)

## Install

1. Install [Node.js 24 or later](https://nodejs.org/en/download) for Windows x64, [ZCode Desktop](https://zcode.z.ai/en) and [T3 Code](https://github.com/pingdotgg/t3code). In ZCode Desktop sign in with OAuth and select your individual Z.ai plan.
2. Download the **Setup.exe** asset and its matching **.sha256** file from Releases. Check the checksum as described below. This build is unsigned. Follow your organization's software policy if Windows warns about an unknown publisher.
3. Run Setup. It checks your local installation. **Verify online** optionally contacts Z.ai to check the plan and allowance. Choose **Stable**, then click **Install ZCode ACP**. Use the two copy buttons on the next screen.
4. In T3 Code open **Settings → Providers → Add provider → Show more → Local ACP command**. Use the command path and the single argument exactly as shown. Leave the environment empty. Name the provider **ZCode ACP**. See the [T3 provider guide](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-acp.md).
5. Start a new thread with the provider. Run `/compatibility` and `/diagnose` first. Try your first prompt in a disposable project with **Ask before changes** enabled. Model prompts and worker requests consume plan allowance.

The installer is per-user. The versioned Windows ZIP includes the compiled bridge and its dependencies for manual installation. GitHub’s automatically generated source archives contain only this distribution repository.

### Manual installation and verification

Download the ZIP and the matching checksum into a new folder. To check an installer instead, set `$file` to its exact file name and run the first three lines. Compare against the release page before running anything.

```powershell
$file = "zcode-acp-0.1.2-win32-x64.zip"
$expected = (Get-Content -Raw "$file.sha256").Split(" ")[0]
if ((Get-FileHash $file -Algorithm SHA256).Hash -ne $expected) { throw "Checksum mismatch" }
Expand-Archive -LiteralPath $file -DestinationPath .
node.exe ".\zcode-acp-0.1.2-win32-x64\install.mjs" stable
```

### Updates and rollback

Opt in during setup to check for a newer stable GitHub release on provider startup at most once per day. The update runs in the background. It checks the published asset hashes, the release version, the package contents and ACP startup. Restart the provider to use a successful update. A failed startup restores the previous selection. You can also use PowerShell.

```powershell
$launcher = "$HOME\.zcode-acp\installs\stable\launch.mjs"
node.exe $launcher --check-update
node.exe $launcher --update
node.exe $launcher --auto-update off
node.exe $launcher --rollback
```

Run only the command you need. Use `--auto-update on` to re-enable automatic updates. Rollback needs a previous build in that channel. It pauses automatic updates and changes the selected code only. It does not restore project files or databases.

### Compatibility

| Component | Support |
| --- | --- |
| Host | Windows x64 with Node.js 24 or later |
| ZCode Desktop | 4.2.0 Windows x64 with verified CLI fingerprint |
| Other Desktop builds | Limited mode when the official model catalog is compatible. Advanced controls stay disabled until verified. |
| Account | Z.ai Individual Coding Plan with Desktop OAuth |
| T3 Code | Local ACP command, ACP v1 and v2 initialization tested |

After updating Desktop, run `/compatibility` again. If the catalog or account cannot be verified, the provider stops. In limited mode, avoid relying on advanced worker restrictions, automatic verification or replay protection. Use the standard approval prompts.

## Troubleshooting and feedback

- `/budget 10` sets a conversation request limit. Local limits are separate from actual Z.ai credits.
- `/journal` shows recent operations. Check actual files or external effects after a disconnect before allowing a repeat.
- `/support preview` shows the local support report. `/support` saves JSON locally. Review it before attaching it to an issue. Use `node.exe $launcher --doctor` or `node.exe $launcher --support` for command-line diagnostics.
- Use the [public issue form](https://github.com/ExtraHighEffort-Labs/zcode-acp/issues/new/choose) for reproducible defects. Keep private projects, credentials, account details and raw logs out of public issues. See [security and privacy](SECURITY.md).

This independent distribution includes software derived from [ZCode ACP Server](https://github.com/william0wang/zcode-acp). See [NOTICE](NOTICE) and [LICENSE](LICENSE).
