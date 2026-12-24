![ExtraHighEffort Labs presents ZCode ACP](assets/launch/banner.png)

# ZCode ACP

Use your **Z.ai Individual Coding Plan** in T3 Code on Windows x64. ZCode Desktop runs the coding agent. This local adapter connects it to T3 Code through the Agent Client Protocol (ACP). Z.ai runs the models remotely.

Manage a team of coding agents in T3 Code. Set request budgets, pause runaway loops and restore files from checkpoints. On a [verified runtime](#compatibility), assign work in parallel and run project checks after edits. [Try the budget demo](https://extrahigheffort-labs.github.io/zcode-acp/#demo) without signing in.

**[Get Windows Setup on GitHub Releases](https://github.com/ExtraHighEffort-Labs/zcode-acp/releases/latest)** · [Install](#install) · [Compatibility](#compatibility) · [Updates](#updates-and-rollback) · [Help and FAQ](HELP.md) · [Privacy](SECURITY.md) · [Release notes](CHANGELOG.md)

**New in v0.1.4** · Setup can use ZCode Desktop’s own runtime. ZCode loads while you type your first prompt. Before updating Desktop, [save a verified runtime](#compatibility) to keep advanced controls available.

Check the release tag before downloading. If a different version is listed, use its matching files and instructions. Setup is **unsigned**. [Verify your download](#verify-your-download) before running it.

> Z.ai [lists ZCode](https://docs.z.ai/devpack/tool/others) as supported. Coverage of this independent editor integration is unconfirmed. Review [plan terms](https://docs.z.ai/legal-agreement/subscription-terms) and check with Z.ai if unsure. Unsupported use can restrict plan benefits. Model requests use your plan allowance.

## Which download do I need?

| Release asset | Purpose |
| --- | --- |
| **`zcode-acp-0.1.4-win32-x64-Setup.exe`** | Recommended guided installer. It checks prerequisites and shows the one or two values to copy. |
| `zcode-acp-0.1.4-win32-x64.zip` | [Manual installation](#manual-installation) of the compiled adapter. Requires Node.js 24+ x64. |
| Matching `.sha256` file | Save the checksum for the exact Setup or ZIP you chose. |
| GitHub’s generated **Source code** ZIP or tar.gz | Archives of public documentation, artwork and notices. Neither installs the bridge. |

## Install

### 1. Prepare your PC

Install [ZCode Desktop](https://zcode.z.ai/en) and [T3 Code](https://github.com/pingdotgg/t3code) under the same Windows account. A separate [Node.js](https://nodejs.org/en/download) is optional. Setup uses Node.js 24 or later (x64) if it finds it in the default folders, and otherwise the runtime inside ZCode Desktop. Run T3 Code locally on that PC. In Desktop, sign in to Z.ai through OAuth and select **Individual Coding Plan**.

### Verify your download

Save Setup and its `.sha256` file together. Open PowerShell there. For the ZIP, replace the file assignment with `$file = "zcode-acp-0.1.4-win32-x64.zip"`. Run the entire block.

```powershell
& {
  $file = "zcode-acp-0.1.4-win32-x64-Setup.exe"
  $expected = (Get-Content -LiteralPath "$file.sha256" -Raw -ErrorAction Stop).Trim().Split(" ")[0]
  $actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256 -ErrorAction Stop).Hash
  if ($expected -notmatch '^[0-9a-f]{64}$' -or $actual -ne $expected) {
    throw "Checksum mismatch"
  }
  "SHA-256 matches"
}
```

Stop on any error. Compare against the hash on the release page. A checksum tests file integrity. It cannot verify publisher identity. Follow your organization’s software policy if Windows warns about an unknown publisher.

### 2. Run Setup

Open the verified Setup file. It checks the runtime, Desktop and sign-in locally. **Verify online** is optional and contacts Z.ai to check plan access and allowance. Choose **Stable**, review the automatic update option and click **Install ZCode ACP**.

![ZCode ACP 0.1.4 Setup with Node.js included in ZCode, Desktop compatible and Stable selected](assets/launch/setup.png)

*Captured with a synthetic test profile. “Included in ZCode” means Setup can use Desktop’s runtime. The sign-in check is local.*

Keep the last screen open for its copy buttons. It shows a **Command** and an **Argument**, or only a **Command** when it uses the runtime inside ZCode Desktop.

### 3. Add the provider to T3 Code

Open **Settings → Providers → Add provider → Show more → Local ACP command**. This uses the installed launcher directly. See [T3’s ACP guide](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/providers-acp.md).

| T3 Code field | What to enter |
| --- | --- |
| **Executable** | Paste Setup’s **Command**, the full path to `node.exe` or `zcode-acp.exe`. |
| **Arguments → Add argument** | If Setup shows an **Argument**, paste the entire path to `launch.mjs` as **one row**. Otherwise leave this empty. Keep spaces. Leave out quotes and shell variables. |
| **Variables** (environment) | Leave empty. Never paste credentials or API keys. |

Choose **Next**, set **Label** to **ZCode ACP** and select **Add instance**.

### 4. Check the connection

Open a new thread with the provider in a disposable project. Set [T3’s permissions](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/permission-modes.md) to **Supervised** and choose **Ask before changes** in the bridge. A more permissive client setting can approve requests automatically.

Run `/compatibility` and `/diagnose` separately. Check the runtime, sign-in and model list. “Not started” can be normal before a first model request. Local diagnostics cannot establish online entitlement.

## Usage and billing

- `/budget 10` allows ten more model authorizations in this thread. Check the balance with `/budget`. One prompt can trigger several calls through tool follow-ups, workers, retries or compaction. Failed attempts can count.
- Z.ai calculates actual allowance independently. `/quota` contacts Z.ai. The adapter has no pay-as-you-go API key fallback. Separate tools may have their own costs.
- Inspect routing with `/routing` and optional project memory with `/memory`. After a disconnect, check `/journal`, `/recover` and actual files before repeating any action.

## Compatibility

| Component | v0.1.4 |
| --- | --- |
| Windows | x64, per-user installation. Node.js 24 or later (x64) is optional. |
| ZCode Desktop | Advanced controls require the exact verified Windows x64 **4.2.0** CLI build. Version number alone is insufficient. Desktop 4.2.1 is not verified yet. |
| After a Desktop update | Open a conversation with this version on the verified build and leave it open for about a minute. It then saves a private copy (about 140 MB, with just over 1 GB free) and can keep using it. Each channel and plan saves its own. Without a copy, for example if Desktop updated before you installed v0.1.4, it runs in limited mode. |
| Other Desktop builds | A recognized catalog may permit **limited mode**. Advanced worker controls, automatic verification and replay protection are unavailable. Background work may use additional requests. An unrecognized catalog can block startup. |
| Account | Desktop OAuth and an eligible Z.ai individual plan. [BigModel](#bigmodel-preview) is an unconfirmed preview. The bridge recognizes Lite, Pro and Max quota responses. Generation requires verifiable entitlement and available allowance. |
| Models | GLM-5.4, GLM-5.3 and GLM-5.3-Flash, subject to Desktop’s catalog and plan access. |
| T3 Code | Local ACP command. Supports ACP v1 and v2 preview initialization. Client features vary by version. |

Rerun `/compatibility` after Desktop updates. `/compatibility installed` uses only Desktop’s own runtime and stops saving a copy. `/compatibility auto` turns both back on. Restart the provider afterwards. If a newer Desktop runtime upgrades a conversation database, the saved copy cannot open it.

ZCode starts in the background when you open a conversation, so it can load while you type. No plan check or model request is made until you use the conversation. An opened but unused conversation can hold about 0.4 GB of memory.

Only pin project notes you can send to Z.ai. Applying notes to prompts requires a verified runtime.

## BigModel preview

Z.ai is the default. This release can also use the **BigModel Individual Coding Plan** as a separate provider. It has **not been confirmed with a live BigModel account**.

1. Install the adapter first. Setup checks only a Z.ai sign-in and will not install while Desktop is signed in to BigModel. Run Setup while signed in to Z.ai, or use the [manual installation](#manual-installation).
2. Sign in to BigModel in ZCode Desktop and select its Individual Coding Plan. Check it with `node.exe $launcher --plan=bigmodel --check-plan`, using `$launcher` from [Updates](#updates-and-rollback). This generates nothing.
3. In T3 Code, add a second Local ACP command with the same values and one extra argument row, `--plan=bigmodel`.

Only the provider that matches the account signed in and selected in ZCode Desktop works. While Desktop is on BigModel, the Z.ai provider reports a sign-in error, and the reverse. Prompts and code from the BigModel provider go to `open.bigmodel.cn`. It has its own conversations and budgets, and it never switches to or falls back on Z.ai. Team, Start, off-peak and highspeed plans and API keys are not supported.

## Manual installation

This route needs Node.js 24 or later. Verify the Windows ZIP with its own checksum. In a fresh folder containing the ZIP, run this block in PowerShell.

```powershell
& {
  Expand-Archive -LiteralPath "zcode-acp-0.1.4-win32-x64.zip" -DestinationPath . -ErrorAction Stop
  node.exe ".\zcode-acp-0.1.4-win32-x64\install.mjs" stable
}
```

Use `commandPath` as **Executable** and the single `commandArgs` value as the argument. JSON escapes backslashes. Use literal paths with single backslashes in [T3 Code](#3-add-the-provider-to-t3-code).

## Updates and rollback

To upgrade, run the verified new Setup or ZIP installer for the same channel, or use the existing launcher to fetch the newer stable release. Keep your profile folders. The command in T3 Code stays the same. If the v0.1.2 updater cannot extract an archive in a temporary folder with non-ASCII characters, run the verified new Setup manually for the same channel. Upgrade v0.1.1 manually once. Restart the provider and check `--version` after updating.

Automatic updates are opt-in. At provider startup, the launcher can check GitHub at most once per day per channel. It verifies the release files and checks ACP startup before accepting an update. A failed startup check leaves the previous selection available. Releases have no separate publisher signature, so the updater relies on the hashes GitHub publishes. Stable and Development have separate histories but share the Desktop account and allowance.

Set this PowerShell variable first. Replace `stable` with `development` for a second installation. If Setup showed only a **Command**, set `$launcher = "$HOME\.zcode-acp\installs\stable\zcode-acp.exe"` and replace `node.exe $launcher` with `& $launcher` in each command.

```powershell
$launcher = "$HOME\.zcode-acp\installs\stable\launch.mjs"
```

| Goal | Run just this command |
| --- | --- |
| Check installed version | `node.exe $launcher --version` |
| Check without installing | `node.exe $launcher --check-update` |
| Install a newer release | `node.exe $launcher --update` |
| Enable daily checks and installation | `node.exe $launcher --auto-update on` |
| Disable automatic updates | `node.exe $launcher --auto-update off` |
| Return to the previous installed build | `node.exe $launcher --rollback` |

Rollback needs a previous build in that channel. It pauses automatic updates and switches code only. It cannot undo edits or restore a database. Versions before v0.1.4 need Node.js 24 or later and do not support BigModel, so a `--plan=bigmodel` provider stops working after such a rollback. See [removal and local data](SECURITY.md#remove-local-data).

## Troubleshooting and feedback

If v0.1.3 reported a missing catalog or a missing sign-in on a new PC, use this version. If Desktop is missing, install it for the current user and try again. A first install has no rollback target. Use the [local checks for your launcher](HELP.md#before-opening-a-thread). Use `/support preview` to inspect a local report before sharing anything.

See [troubleshooting](HELP.md) first. For ordinary problems, use the [public issue forms](https://github.com/ExtraHighEffort-Labs/zcode-acp/issues/new/choose). Keep secrets out of public issues. [Report vulnerabilities privately](SECURITY.md#report-a-security-concern).

## Credits and distribution

ExtraHighEffort Labs distributes compiled Windows builds separately from the private development repository. This independent project derives from [ZCode ACP Server](https://github.com/william0wang/zcode-acp). See the [Apache 2.0 license](LICENSE), [upstream attribution and changes](NOTICE) and [audio attribution](assets/licenses/deepseek-harness-acp.txt). ZCode Desktop and its models are supplied separately.
