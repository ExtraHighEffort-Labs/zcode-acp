# Setup help

[Install](README.md#install) · [Check compatibility](README.md#compatibility) · [Updates](README.md#updates-and-rollback) · [FAQ](#faq) · [Report a problem](#report-a-problem)

## Before opening a thread

Pick the PowerShell block that matches Setup’s final screen. These checks run locally without starting a coding task. For Development, replace `stable` with `development`.

**Only a Command** · Desktop’s runtime

```powershell
$launcher = "$HOME\.zcode-acp\installs\stable\zcode-acp.exe"
& $launcher --version
& $launcher --doctor
& $launcher --compatibility
```

**Command and Argument** · Separate Node.js

```powershell
$launcher = "$HOME\.zcode-acp\installs\stable\launch.mjs"
node.exe $launcher --version
node.exe $launcher --doctor
node.exe $launcher --compatibility
```

If Node.js is missing from your PATH, use the full path from Setup, for example `& "C:\Program Files\nodejs\node.exe" $launcher --doctor`.

## Troubleshooting

| Symptom | Next step |
| --- | --- |
| Windows reports an unknown publisher | v0.1.4 is unsigned. [Compare the SHA-256 hash](README.md#verify-your-download). Stop if your policy requires a signature or you do not trust the download. |
| Setup asks for Node.js | Setup normally uses the runtime inside ZCode Desktop when Node.js is absent. If this Desktop cannot provide it, install x64 Node.js 24 or later. Run `node.exe -p "process.version + ' ' + process.arch"`. Choose the correct `node.exe` in Setup and select **Check again**. |
| v0.1.3 reported a missing model catalog or sign-in on a new PC | Install v0.1.4. Earlier versions looked in the wrong folder for official Desktop packages and expected a setting that a first Desktop 4.2 installation does not have. |
| Setup cannot find ZCode Desktop | Install Desktop under the current Windows user, open it and sign in. The bridge needs the bundled CLI and model catalog. A separate CLI installation is insufficient. |
| Setup cannot verify sign-in | In Desktop, select Z.ai, the Individual Coding Plan and OAuth. Setup checks only a Z.ai sign-in. See the [BigModel preview](README.md#bigmodel-preview) for that account. Recheck with `--doctor`. **Verify online** makes a separate request to Z.ai. Never paste an API key into T3 to fix a login error. |
| T3 cannot launch the provider | Check that T3 runs under the same user. Run the matching command from above with `--print-config` instead of `--version`. Use the executable path, then the launcher path as one separate argument if one is printed. A path containing spaces stays in one field. |
| Desktop says 4.2.0 but the bridge reports limited mode | The bridge checks the bundled CLI fingerprint. Run `/compatibility`. Keep standard approval prompts and review interrupted work by hand. After a Desktop update, a copy saved by v0.1.4 can keep the full controls. See [compatibility](README.md#compatibility). Share the version and status in a compatibility report. |
| A model is missing | Compare `--doctor` with the [supported list](README.md#compatibility). The bridge only offers permitted models present in the installed catalog. |
| A request is blocked | Run `/budget` to check the local balance. Run `/quota` to check Z.ai online. If provider allowance is exhausted, wait for the provider’s reset. Raising a local limit cannot restore plan allowance. |
| I expected to see an approval | Stop if needed and inspect the working tree. Check [T3 thread permissions](https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md) and the agent’s own mode. Choose **Supervised** in T3 and **Ask before changes** in the bridge. Some read operations can still proceed. |
| A thread stopped halfway through a change | Check `/diagnose`, `/journal` and `/recover`. Inspect your working tree and any external changes before resubmitting. A disconnected client can miss a successful operation. |
| An update did not take effect | Restart the provider. Check `--version` and `--check-update`. If GitHub is unavailable, use the [release page](https://github.com/ExtraHighEffort-Labs/zcode-acp/releases/latest) when service returns. |
| The installation is busy or was interrupted | Close other installers and wait for any update to finish. Check the existing launcher with `--version`. If needed, rerun the verified installer in the same channel. Avoid deleting the profile. |
| The installation cannot write files | Check free space and that your Windows account can write to both the download location and its own profile. Use a fresh local folder. Avoid shared folders, links or junctions in the installation path. |
| A verification fails | Stop and download both files from the same release. Compare hashes again. Never disable Windows security or continue with mismatched bytes. |
| Offline or unable to verify your plan | Setup can check a saved sign-in locally. A local check cannot confirm current access. Retry online when connected. Sign in again in Desktop if authorization expired. No model runs offline. |
| A new build fails | An unsuccessful startup check keeps the old selection available. For later failures, see [manual rollback](README.md#updates-and-rollback). A first installation has no earlier version to select. |

## First install warning

Setup checks for Desktop before installing. Resolve the prerequisite shown, then run Setup again. If you are using the ZIP, extract a fresh copy to a short, writable path before retrying.

In v0.1.2, a failed manual ZIP install can say “Restored the previous installation” even on a new machine. For example, if ZCode Desktop is missing, the startup check fails. On a first install there is no previous launcher to restore. Verify that Desktop is installed for this user. The manual ZIP also needs x64 Node.js 24 or newer. Open PowerShell in the [extracted folder](README.md#manual-installation) containing `install.mjs`. Run `node.exe .\install.mjs stable` again, then confirm the installed launcher responds to `--version` before adding it to T3.

## FAQ

### What does ACP do?

The Agent Client Protocol lets T3 Code start and talk to the local bridge. ZCode runs the agent using Desktop’s bundled runtime and the selected account. Z.ai hosts model inference. T3 Code provides the thread, model picker and approval interface.

### Do I need an API key? Will this spend credits?

No API key is needed. This adapter uses your signed-in Individual Coding Plan and has no pay-as-you-go fallback. Model requests consume plan allowance, including work a worker does on your behalf. [Z.ai’s plan terms](https://docs.z.ai/legal-agreement/subscription-terms) and [usage policy](https://docs.z.ai/devpack/usage-policy) govern account access. Check that this client is permitted before using your subscription. Separate tools you connect can have their own costs.

### Are ten requests the same as ten prompts?

A single prompt can result in several calls. See [Z.ai’s plan FAQ](https://docs.z.ai/devpack/faq) for current quota rules. `/budget 10` replaces this conversation’s remaining local balance with ten authorizations. The lead, workers, retries and context compaction share it. A request can count even if it fails. `/budget` shows the balance. The cap cannot control spending by an external service.

### What is the difference between Stable and Development?

Choose Stable for everyday use. Development is a second installation with a separate launcher, sessions and settings. It shares the same Desktop account and provider allowance. Automatic updates check the public stable release in either channel.

### Can I keep project decisions between conversations?

Project memory is opt-in. Applying notes to prompts requires the verified Desktop runtime. Run `/memory` to inspect it. Only pin information you are comfortable sending to the model. See [what can leave the machine](SECURITY.md#what-leaves-your-pc).

### Can I build the app from the GitHub source ZIP?

This is a distribution repository. GitHub’s source archives contain the public files in this repository. Use the versioned Windows release assets to install the compiled application.

## Remove the provider

Stop active work and remove the local provider instance in T3 Code. For a reversible removal, close T3 Code. In File Explorer, move just the Stable installation folder to a backup location. Its path is `%USERPROFILE%\.zcode-acp\installs\stable`. This moves the Stable builds and rollback selection together. The Development channel has its own `installs\development` folder.

Preserve `%USERPROFILE%\.zcode-acp\individual` and `individual-development` (and `bigmodel-individual` if you used that preview) for your settings and conversation data. Keep backups before making changes. To erase profile records as well, review [local data removal](SECURITY.md#remove-local-data). Leave ZCode Desktop’s own folders alone. Each app manages its own history.

## Report a problem

1. Try reproducing the behavior in a disposable folder. Record the bridge, Desktop and T3 Code versions, the channel and the step that failed. Include the Node.js version or “Included in ZCode” as shown by Setup.
2. In a thread, run `/support preview`. If you need a copy, `/support` saves a local JSON report. Without a thread, use the matching command above with `--support` for a smaller runtime report.
3. Review any information you plan to share. Include only relevant, safe details in a [public report](https://github.com/ExtraHighEffort-Labs/zcode-acp/issues/new/choose). Never post raw logs, private file paths, account information or credentials. Use [private reporting guidance](SECURITY.md#report-a-security-concern) for a suspected vulnerability.

### T3 Code shows Needs attention

Verify that Desktop is installed for the same Windows user. Sign in, select your individual plan and refresh the local provider. Restart T3 Code if the warning persists. If an older thread stays on Working after a local diagnostic, check the version, update to the verified fixed build when published, restart the provider and try a fresh thread.
