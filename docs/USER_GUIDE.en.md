# GPTRelay User Guide

[简体中文](USER_GUIDE.zh-CN.md) · [FAQ](FAQ.en.md) · [Privacy and local data](PRIVACY.md) · [Home](../README.md)

For Windows and Ubuntu v1.1.5. GPTRelay switches the local Codex configuration used by the ChatGPT desktop app and Codex CLI between subscription login and multiple relay endpoints. It can also prepare readable context from compatible local sessions for continuation. It does not switch accounts for ordinary browser chats.

GPTRelay is closed source and free to use. ChatGPT subscriptions, API requests, and third-party services may have their own charges.

This version is being prepared locally and has not been uploaded. See the versions and attachments listed on [GitHub](https://github.com/ibaoger/gpt-relay/releases) or [Gitee](https://gitee.com/ibaoger/gpt-relay/releases) for publicly available downloads.

## Download and install

Extract the entire ZIP and open the `GPTRelay/` directory. The two editions have the same features and differ in filenames and initial language.

| Platform | Domestic edition | International edition |
| --- | --- | --- |
| Windows x64 | `GPT中转接力-Windows-x64.zip` | `GPTRelay-Windows-x64.zip` |
| Ubuntu x64 | `GPT中转接力-Ubuntu-x64.zip` | `GPTRelay-Ubuntu-x64.zip` |

Each ZIP contains exactly two files in `GPTRelay/`, the app and its `LICENSE`. Keep the separate `THIRD_PARTY_LICENSES` attachment with the app for third-party notices and license texts.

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

No macOS installer is included in v1.1.5. The notarized v1.1.4 applications retain their previous interface and documentation.

## First use

1. Open GPTRelay and review the detected configuration. If the ChatGPT desktop app is already signed in with a subscription account, you do not need to install Codex CLI or manually fill in missing configuration settings.
2. Choose **Add endpoint**, enter a name, base URL and your own API key, then save. The first launch starts day 0. The built-in OMyModel endpoint is hidden on days 0–9 and appears on day 10, after 240 hours. Its appearance leaves your current configuration unchanged. Click its website icon to open the [OMyModel site](https://api-cdn.omymodel.com) in your default browser. You can edit or delete custom endpoints, except that you cannot delete the active endpoint.
3. Select a subscription account or endpoint. Saving an endpoint only saves its details; it does not apply a switch.
4. Wait for tasks to finish. Exit all instances of ChatGPT Desktop and Codex CLI sharing the configuration directory before applying the switch.
5. Review the session scope and preview below, then confirm.
6. Reopen your client and continue the original session. When no subscription credentials have been saved, sign in through the client after switching back. Saved tokens can also expire.

Configurations that explicitly select another provider or credential store may be rejected. Keep the message and review the configuration and supported scope. Switching changes the login method, provider, and endpoint address while preserving unrelated model, plugin, and MCP settings.

## Language and repositories

The international edition starts in English and the domestic edition in Chinese. With the main window idle, select **中文** or **English** at the bottom left. The interface changes immediately. Normal mode saves `zh` or `en` in the `language` file under the [app data directory](PRIVACY.md). Both editions sharing this directory use that preference next time. In `--demo` the change lasts only for that demo. Your endpoint names, URLs and session content stay unchanged.

The **Repositories** icons at the bottom right open [GitHub](https://github.com/ibaoger/gpt-relay) and [Gitee](https://gitee.com/ibaoger/gpt-relay) in your default browser. Opening a link leaves the current configuration unchanged. Contact details are at the top of the [home page](../README.en.md).

The “zero risk” footer is a slogan. Switching can change local configuration and selected session files. Review the endpoint and session scope before confirming. The service may receive retained history when you resume in the client.

## Choose the session scope

| Mode | Action and result |
| --- | --- |
| Batch relay | Select **Relay all available sessions**, review the list across projects and click **Switch and relay all** |
| Configuration only | The default. Leave batch relay unchecked and do not select a session |
| One session | Leave batch relay unchecked, select one session from the list, review the text preview and choose **Switch and relay** |

A session marked for relay will receive a backup and local context update. A ready session has no new records since the previous relay. Skipped files remain unchanged, and the first failing check explains why. Select a single session to see its text.

Clearing the batch checkbox during scanning stops after the current file check finishes. Previews are read-only. A plan must be reviewed again after five minutes or when the configuration, session scope, or selected content changes.

## Scope and limitations

Continuation supports finished local sessions using the built-in `openai` provider and a compatible log structure, including main sessions, subagents, and approval review logs. Session IDs, working directories, and original records are preserved, and each log is handled independently. Archived or cloud-only chats are outside this scope. Account permissions are not transferred, and running tasks are not resumed automatically.

Readable history begins with the latest compacted history window and subsequent records supported by sampling information. The latest assistant reply, failed-turn input, unsent messages, and information available only in encrypted state are not guaranteed to enter the new active context. Some complete embedded image formats can be retained. Remote images, cloud attachments, and audio tool results have additional limitations; GPTRelay does not download cloud attachments or copy the working directory.

Different providers, unfinished tasks, incomplete records, unmatched tool results, and unknown log structures may stop or skip a session. A log including appended content is limited to 512 MiB, with at most 128 MiB of effective context. The target service may impose lower request, context, and image limits. Passing local checks does not guarantee that the target accepts a request or supports every client feature.

## Interrupted switching and recovery

A successful local switch still needs verification. After receiving a full reply in ChatGPT Desktop or Codex CLI, open **Recovery / Verify…**, review the destination and confirm the client you tested. Confirmations are recorded separately for each client. An original state or pre-change backup does not automatically count as a working recovery point.

The quick restore button points to the latest confirmed destination. Normal file-authentication states can be restored directly. Use the detailed recovery interface when there is no confirmed point, login is required, the destination changed, or the entire TOML file would be replaced. Restoration preserves the current model, MCP, plugins, projects, approval and sandbox settings by default. A different confirmed model can be explicitly included in the detailed preview; replacing damaged TOML in full requires additional confirmation.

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
2. Use the option to repair the unfinished operation first. If an external modification or recovery failure is reported, preserve configuration, authentication, the endpoint store, `switch.enc`, `restore.enc`, `recovery/`, affected logs and backups with their directory relationships intact. Do not delete recovery files or overwrite logs directly.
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
