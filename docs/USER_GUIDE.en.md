# GPTRelay User Guide

[简体中文](USER_GUIDE.zh-CN.md) · [FAQ](FAQ.en.md) · [Privacy and local data](PRIVACY.md) · [Home](../README.md)

For V1.1.4. GPTRelay switches the local Codex configuration used by the ChatGPT desktop app and Codex CLI between subscription login and multiple relay endpoints. It can also prepare readable context from compatible local sessions for continuation. It does not switch accounts for ordinary browser chats.

GPTRelay is closed source and free to use. ChatGPT subscriptions, API requests, and third-party services may have their own charges.

The recovery interface and configuration-only default below apply to this Windows/Ubuntu revision. This release also includes signed and notarized macOS Universal DMG/ZIP packages; minimum OS support and runtime compatibility still need testing on the corresponding Macs.

## Download and install

Download the appropriate package from this repository's Releases page and fully extract ZIP files before running the application. The domestic and international editions have different filenames and the same functionality.

| Platform | Domestic edition | International edition |
| --- | --- | --- |
| Windows x64 | `GPT中转接力-Windows-x64.zip` | `GPTRelay-Windows-x64.zip` |
| Ubuntu x64 | `GPT中转接力-Ubuntu-x64.zip` | `GPTRelay-Ubuntu-x64.zip` |
| macOS Universal | New build, signing and notarization pending | Not included |

Domestic files and applications retain their Chinese names. The English name is `GPTRelay`. Each Windows and Ubuntu ZIP contains a `GPTRelay/` directory with exactly two files: the executable and `LICENSE`. The license combines the software terms, third-party notices and complete license texts. Keep the directory and both files together; no separate license download is needed.

Use `SHA256SUMS.txt` for original local and Gitee filenames. GitHub may normalize Chinese download filenames while asset labels show the complete Chinese names. For GitHub downloads, use `SHA256SUMS-GITHUB.txt` and check the mapping in the release notes.

### Windows

The target is Windows 10 or later on x64. The minimum OS version and all display scaling scenarios have not been verified on physical systems.

Fully extract the archive, enter `GPTRelay/`, and run `GPTRelay.exe` or `GPT中转接力.exe`. The directory can be placed at an English installation path such as `%LOCALAPPDATA%/Programs/GPTRelay`. For a demonstration, run the production program with `--demo`; it uses a temporary directory and fictional credentials. ZIPs no longer include a separate demo executable.

### Ubuntu

An x64 graphical desktop, GTK 3, libsecret-tools, an unlocked Secret Service keyring, and Chinese fonts are required. Compatibility with newer desktop environments needs separate verification. On Ubuntu environments using these package names, install the dependencies and run the international edition with:

```sh
sudo apt-get install libgtk-3-0 libsecret-tools gnome-keyring fonts-noto-cjk
cd GPTRelay
chmod +x GPTRelay
./GPTRelay
```

For the domestic edition, replace only the executable name `GPTRelay` with `GPT中转接力`; keep the installation directory named `GPTRelay`. If the keyring is unavailable or locked, resolve that system issue before launching the app. Run `./GPTRelay --demo` or `./GPT中转接力 --demo` for a demonstration; no separate demo executable is needed.

### macOS

This revision does not include a macOS installer. Both future editions use the English physical application directory `GPTRelay.app`; drag that app into Applications when installing. Menus and the interface display “GPT中转接力” or “GPTRelay” according to the edition. The source uses unified product names and English installation/data directories, but a new Mac build, signing, notarization and runtime verification are required before publication. Historical packages do not establish the behavior of this revision.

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
| Batch continuation | Explicitly select “批量接力全部可用会话” (Continue all eligible sessions). Review local sessions across projects, then click “切换并批量接力” (Switch and continue in batch) |
| Configuration only | The latest Windows/Ubuntu default: leave batch unchecked and do not select a session |
| One session | Leave batch unchecked, select a session from the dropdown, and review its text preview before confirming |

“接力” means a backup and local context update are planned. “已就绪” means no new records have appeared since the previous continuation. “跳过” means the file remains unchanged, with the first failing check shown. The batch list does not display every message; select a single session when you need to review its text.

Clearing the batch checkbox during scanning stops after the current file check finishes. Previews are read-only. A plan must be reviewed again after five minutes or when the configuration, session scope, or selected content changes.

## Scope and limitations

Continuation supports finished local sessions using the built-in `openai` provider and a compatible log structure, including main sessions, subagents, and approval review logs. Session IDs, working directories, and original records are preserved, and each log is handled independently. Archived or cloud-only chats are outside this scope. Account permissions are not transferred, and running tasks are not resumed automatically.

Readable history begins with the latest compacted history window and subsequent records supported by sampling information. The latest assistant reply, failed-turn input, unsent messages, and information available only in encrypted state are not guaranteed to enter the new active context. Some complete embedded image formats can be retained. Remote images, cloud attachments, and audio tool results have additional limitations; GPTRelay does not download cloud attachments or copy the working directory.

Different providers, unfinished tasks, incomplete records, unmatched tool results, and unknown log structures may stop or skip a session. A log including appended content is limited to 512 MiB, with at most 128 MiB of effective context. The target service may impose lower request, context, and image limits. Passing local checks does not guarantee that the target accepts a request or supports every client feature.

## Interrupted switching and recovery

The latest Windows/Ubuntu revision marks a locally completed switch “待验证” (Awaiting validation). After receiving a full reply in the ChatGPT desktop app or Codex CLI, open “恢复 / 确认可用…” (Recovery / Confirm usable), review the destination, and confirm the client you tested. Confirmations are recorded separately for each client. A successful file switch, original state, or pre-change backup is not automatically a confirmed usable point.

“恢复上次可用 · 目标” (Restore last usable · destination) points to the latest confirmed destination. Normal file-authentication states can be restored directly. Use the detailed recovery interface when there is no confirmed point, login is required, the destination changed, or the entire TOML file would be replaced. Restoration preserves the current model, MCP, plugins, projects, approval and sandbox settings by default. A different confirmed model can be explicitly included in the detailed preview; replacing damaged TOML in full requires additional confirmation.

Recovery handles configuration and authentication. It does not scan or restore sessions, SQLite, project files, or session backups. Session continuation is a separate choice during a normal switch. An explicit profile, custom provider, conflicting credential settings, or unrecognized external changes may block recovery; follow the reported reason.

### When the main application cannot start

Windows/Ubuntu recovery is built into the same production executable. Use the startup error page to open recovery, or launch it from a terminal. For the international Windows edition:

```powershell
.\GPTRelay.exe --recovery
.\GPTRelay.exe --recovery --status
.\GPTRelay.exe --recovery --restore-last-good
.\GPTRelay.exe --recovery --restore-last-good --yes
```

For the domestic edition, use `GPT中转接力.exe`. On Ubuntu, use `./GPTRelay --recovery` or `./GPT中转接力 --recovery` with the same query or restore arguments; run `chmod +x` on that main executable if permissions are missing. No separate recovery package or companion executable is needed.

Opening the recovery interface only displays the target and impact. CLI restore commands preview by default and write only with explicit `--yes`. Recovery needs the original system user, application data directory, and system encryption key. Unlock the keyring when required, and do not apply another computer's recovery records. For non-default directories, supply the same `--codex-home` and `--data-dir` as normal mode. Exit clients sharing the configuration before any write. Local restoration cannot resolve network failures, depleted credits, invalid accounts, or a lost system encryption key. The recovery commands here apply to Windows/Ubuntu; macOS runtime behavior still needs verification on target systems.

### Interrupted operations and session backups

Before changing a log, GPTRelay creates an adjacent `.jsonl.GPTRelay.bak` backup. There is one backup per log, replaced on a later change. Logs marked ready do not receive a new backup.

1. After an interruption, keep clients closed and reopen the same GPTRelay version or a compatible newer version so it can inspect the unfinished transaction first.
2. Use “修复未完成操作” (Repair unfinished operation) first. If an external modification or recovery failure is reported, preserve configuration, authentication, the endpoint store, `switch.enc`, `restore.enc`, `recovery/`, affected logs and backups with their directory relationships intact. Do not delete recovery files or overwrite logs directly.
3. Report the redacted error and reproduction steps through this repository's Issues. Do not publicly upload those original files: they may contain keys, tokens, and complete conversations.

If manual restoration is necessary, first resolve the unfinished transaction, close clients, and save separate copies of the current log and backup before using a copy of the backup. Restoration removes session records added after that backup; it does not undo changes to files in the working directory. Moving protected recovery material to another computer does not make it recoverable there.

## Optional launch arguments

| Argument | Purpose |
| --- | --- |
| `--demo` | Demonstrate using a temporary directory and fictional credentials |
| `--status` | Print redacted configuration status; inspect it yourself before sharing |
| `--recovery` | Windows/Ubuntu: open built-in recovery; add `--status` to query, or a restore action to preview |
| `--version` | Display the version |
| `--codex-home` | Explicitly select the Codex configuration directory |
| `--data-dir` | Explicitly select GPTRelay's private data directory |

The default Codex directory is `~/.codex`. Use the explicit argument for another `CODEX_HOME`. See [Privacy and local data](PRIVACY.md) for storage locations, credential protection, and sharing precautions.
