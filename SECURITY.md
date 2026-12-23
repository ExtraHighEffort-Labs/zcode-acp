# Security and privacy

Only install assets from [ZCode ACP releases](https://github.com/ExtraHighEffort-Labs/zcode-acp/releases). The published checksums detect damaged or mismatched downloads. The installer is unsigned. The updater trusts the official GitHub repository and its release metadata.

The bridge reads the selected ZCode Desktop account locally. It uses the Z.ai Individual Coding Plan for generation. Model requests send conversation context, enabled project notes and tool results to the provider. The bridge cannot make an untrusted project safe. Review commands, MCP access and permissions carefully.

The stable provider stores its settings, logs and conversations under `~/.zcode-acp/individual`. Development uses `~/.zcode-acp/individual-development`. Both share the same Desktop login and Z.ai allowance. Local caps apply independently per profile. Project memory is opt-in. Never pin secrets. Never post the contents of these directories publicly.

Support reports are generated locally only. They include runtime versions, selected control settings, request and token counters, and recent error categories. They exclude raw logs, messages, project paths, account identifiers and credentials. Preview each report and decide what to share.

For a suspected vulnerability, use private vulnerability reporting in the Security tab where available. Never post exploit details, private data or credentials in a public issue.
