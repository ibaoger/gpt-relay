# GPTRelay User Guide

[简体中文](USER_GUIDE.zh-CN.md) · [FAQ](FAQ.en.md) · [Privacy and local data](PRIVACY.md) · [Home](../README.md)

For V1.1.4. GPTRelay switches the local Codex configuration used by the ChatGPT desktop app and Codex CLI between subscription login and multiple relay endpoints. It can also prepare readable context from compatible local sessions for continuation. It does not switch accounts for ordinary browser chats.

GPTRelay is closed source and free to use. ChatGPT subscriptions, API requests, and third-party services may have their own charges.

## Download and install

Download the appropriate package from this repository's Releases page and fully extract ZIP files before running the application. The domestic and international editions have different filenames and the same functionality.

| Platform | Domestic edition | International edition |
| --- | --- | --- |
| Windows x64 | `GPT中转接力-Windows-x64.zip` | `gptrelay-windows-x64.zip` |
| Ubuntu x64 | `GPT中转接力-Ubuntu-x64.zip` | `gptrelay-ubuntu-x64.zip` |
| macOS Universal | `GPT中转接力-macos-universal.dmg` | `gptrelay-macos-universal.dmg` |

Domestic files and applications retain their Chinese names. Windows and Ubuntu ZIPs contain only the production executable. macOS ZIPs contain the complete `.app`. Read the user guide in this repository and retain the separate `LICENSE.txt` and `THIRD_PARTY_LICENSES.txt` release attachments.

Use `SHA256SUMS.txt` for original local and Gitee filenames. GitHub may normalize Chinese download filenames while asset labels show the complete Chinese names. For GitHub downloads, use `SHA256SUMS-GITHUB.txt` and check the mapping in the release notes.

### Windows

The target is Windows 10 or later on x64. The minimum OS version and all display scaling scenarios have not been verified on physical systems.

Extract the archive and run `GPTRelay.exe` or `GPT中转接力.exe`. For a demonstration, run the production program with `--demo`; it uses a temporary directory and fictional credentials. ZIPs no longer include a separate demo executable.

### Ubuntu

An x64 graphical desktop, GTK 3, libsecret-tools, an unlocked Secret Service keyring, and Chinese fonts are required. Compatibility with newer desktop environments needs separate verification. On Ubuntu environments using these package names, install the dependencies and run the international edition with:

```sh
sudo apt-get install libgtk-3-0 libsecret-tools gnome-keyring fonts-noto-cjk
chmod +x GPTRelay
./GPTRelay
```

For the domestic edition, replace `GPTRelay` with `GPT中转接力`. If the keyring is unavailable or locked, resolve that system issue before launching the app. Run `./GPTRelay --demo` or `./GPT中转接力 --demo` for a demonstration; no separate demo executable is needed.

### macOS

Open the DMG and drag `GPTRelay.app` or `GPT中转接力.app` into Applications. Both editions contain native Intel and Apple Silicon binaries. Build targets are macOS 10.12 for Intel and macOS 11.0 for Apple Silicon. Those minimum versions still require testing on the corresponding systems.

The current macOS builds are Developer ID signed and notarized by Apple. The apps and DMGs include stapled notarization tickets and have passed Gatekeeper checks. ZIP packages contain the apps with their tickets attached and can be extracted before moving the app into Applications. Check the actual release attachments for availability, then verify the download source and the SHA-256 checksum provided by the publisher.

The entire `.app` in the ZIP is the production application. Do not remove its resources, signature, or ticket files. Embedded instructions and screenshots remain a snapshot from that notarized build; consult this repository for current materials.

## First use

1. Open GPTRelay and review the detected configuration. If the ChatGPT desktop app is already signed in with a subscription account, you do not need to install Codex CLI or manually fill in missing configuration settings.
2. Enter an endpoint key or add your own endpoint. The built-in “欧迈平台” endpoint uses `https://api-cdn.omymodel.com/v1`. Its name, address, and position are fixed, and it cannot be deleted; you can enter or replace your own key. Its visit icon opens `https://api-cdn.omymodel.com` in your system default browser without selecting or switching endpoints. Other endpoints can be added, edited, and deleted, except that the active endpoint cannot be deleted.
3. Select a subscription account or endpoint. Saving an endpoint only saves its details; it does not apply a switch.
4. Wait for relevant tasks to finish and exit every ChatGPT desktop app, Codex CLI instance, and running task that shares the configuration directory. Click “应用切换” (Apply switch).
5. Review the session scope and preview below, then confirm.
6. Reopen your client and continue the original session. When no subscription credentials have been saved, sign in through the client after switching back. Saved tokens can also expire.

Configurations that explicitly select another provider or credential store may be rejected. Keep the message and review the configuration and supported scope. Switching changes the login method, provider, and endpoint address while preserving unrelated model, plugin, and MCP settings.

Old stores containing the built-in provider remain readable, with saved keys and subscription credentials preserved. If the client still uses `https://api.omymodel.net/v1`, inspection and preview do not rewrite its configuration. Select the built-in provider and confirm “应用切换” (Apply switch) to update the active address. User-added endpoints using the old domain are not replaced automatically.

## Choose the session scope

| Mode | Action and result |
| --- | --- |
| Batch continuation | “批量接力全部可用会话” (Continue all eligible sessions) is selected by default. Review the list of local sessions across projects in the selected Codex directory, then click “切换并批量接力” (Switch and continue in batch) |
| Configuration only | Clear the batch checkbox and leave the session unselected. This is the default when no local sessions exist |
| One session | Clear the batch checkbox, select a session from the dropdown, and review its text preview before confirming |

“接力” means a backup and local context update are planned. “已就绪” means no new records have appeared since the previous continuation. “跳过” means the file remains unchanged, with the first failing check shown. The batch list does not display every message; select a single session when you need to review its text.

Clearing the batch checkbox during scanning stops after the current file check finishes. Previews are read-only. A plan must be reviewed again after five minutes or when the configuration, session scope, or selected content changes.

## Scope and limitations

Continuation supports finished local sessions using the built-in `openai` provider and a compatible log structure, including main sessions, subagents, and approval review logs. Session IDs, working directories, and original records are preserved, and each log is handled independently. Archived or cloud-only chats are outside this scope. Account permissions are not transferred, and running tasks are not resumed automatically.

Readable history begins with the latest compacted history window and subsequent records supported by sampling information. The latest assistant reply, failed-turn input, unsent messages, and information available only in encrypted state are not guaranteed to enter the new active context. Some complete embedded image formats can be retained. Remote images, cloud attachments, and audio tool results have additional limitations; GPTRelay does not download cloud attachments or copy the working directory.

Different providers, unfinished tasks, incomplete records, unmatched tool results, and unknown log structures may stop or skip a session. A log including appended content is limited to 512 MiB, with at most 128 MiB of effective context. The target service may impose lower request, context, and image limits. Passing local checks does not guarantee that the target accepts a request or supports every client feature.

## Interrupted switching and recovery

Before changing a log, GPTRelay creates an adjacent `.jsonl.omy.bak` backup. There is one backup per log, replaced on a later change. Logs marked ready do not receive a new backup.

1. After an interruption, keep clients closed and reopen the same GPTRelay version or a compatible newer version so it can inspect the unfinished transaction first.
2. If an external modification or recovery failure is reported, preserve the configuration, authentication, endpoint store, `switch.enc`, affected logs, and backups with their directory relationships intact. Do not delete `switch.enc` or overwrite logs directly.
3. Report the redacted error and reproduction steps through this repository's Issues. Do not publicly upload those original files: they may contain keys, tokens, and complete conversations.

If manual restoration is necessary, first resolve the unfinished transaction, close clients, and save separate copies of the current log and backup before using a copy of the backup. Restoration removes session records added after that backup; it does not undo changes to files in the working directory. Moving protected recovery material to another computer does not make it recoverable there.

## Optional launch arguments

| Argument | Purpose |
| --- | --- |
| `--demo` | Demonstrate using a temporary directory and fictional credentials |
| `--status` | Print redacted configuration status; inspect it yourself before sharing |
| `--version` | Display the version |
| `--codex-home` | Explicitly select the Codex configuration directory |
| `--data-dir` | Explicitly select GPTRelay's private data directory |

The default Codex directory is `~/.codex`. Use the explicit argument for another `CODEX_HOME`. See [Privacy and local data](PRIVACY.md) for storage locations, credential protection, and sharing precautions.
