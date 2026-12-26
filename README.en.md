# GPTRelay · GPT中转接力

[简体中文](README.md) · [User guide](docs/USER_GUIDE.en.md) · [FAQ](docs/FAQ.en.md) · [Support](SUPPORT.md)

Switch the local Codex configuration used by the ChatGPT desktop app and Codex CLI between subscription login and multiple relay endpoints, and prepare readable context from compatible local sessions for continuation.

**Free to use.** This repository provides product information, screenshots, release packages, and issue tracking, not the application source code. ChatGPT subscriptions, API usage, and third-party services may have separate charges. GPTRelay is an independent tool, not an official OpenAI product.

## Features

- Save multiple endpoints and switch between subscription and API login using your own keys.
- Continue eligible local sessions in batch or individually when selected, or switch configuration only.
- Retain readable history, tool results, and some embedded images from supported logs, including compatible main sessions and subagents.
- Protect saved endpoint credentials locally, back up sessions before changes, and check unfinished switches for recovery.
- The latest Windows/Ubuntu revision adds “恢复 / 确认可用…” (Recovery / Confirm usable). After a full client reply, explicitly confirm a recovery point and restore its configuration and authentication when needed.

No account, subscription, or API credits are included.

The built-in “欧迈平台” endpoint is `https://api-cdn.omymodel.com/v1`. Its visit icon opens the [provider website](https://api-cdn.omymodel.com) in your default browser without switching endpoints. See the [user guide](docs/USER_GUIDE.en.md#first-use) for old-address upgrades and credential preservation.

## Download V1.1.4

[GitHub release](https://github.com/ibaoger/gpt-relay/releases/tag/v1.1.4) · [Gitee release](https://gitee.com/ibaoger/gpt-relay/releases/tag/v1.1.4)

Download the appropriate release attachment and fully extract each ZIP and open its `GPTRelay/` directory before running. The domestic and international editions have the same functionality, with different application and package names. Automatically generated “Source code” archives contain only these public repository materials; they are neither the application source nor an installer.

| Platform | Domestic edition | International edition |
| --- | --- | --- |
| Windows x64 | `GPT中转接力-Windows-x64.zip` | `GPTRelay-Windows-x64.zip` |
| Ubuntu x64 | `GPT中转接力-Ubuntu-x64.zip` | `GPTRelay-Ubuntu-x64.zip` |
| macOS Universal | Rebuild, signing and notarization pending | Not included in this revision |

Domestic release files and applications retain their Chinese names. The English product name is `GPTRelay`. Each Windows and Ubuntu ZIP uses a `GPTRelay/` top-level directory containing exactly two files: the executable and `LICENSE`. The license combines the software terms, third-party notices and complete license texts. Keep both files together. The release also provides standalone `LICENSE` and `THIRD_PARTY_LICENSES` attachments, both without filename extensions. User documentation is maintained in this repository.

Each Windows/Ubuntu package contains one production executable with switching, recovery and demonstration built in. If the main interface cannot open, run the same executable with `--recovery`; no extra tool is required. See [recovery instructions](docs/USER_GUIDE.en.md#interrupted-switching-and-recovery). International executables are `GPTRelay.exe` and `GPTRelay`; domestic executables are `GPT中转接力.exe` and `GPT中转接力`. The macOS source and universal installers use the app names for their respective regions.

<!-- MACOS_STATUS_START -->
Both macOS editions have completed Developer ID signing and Apple notarization. The apps and DMGs include stapled notarization tickets and have passed Gatekeeper checks. ZIP packages contain the apps with their tickets attached. Available downloads depend on the actual files attached to each platform's release.
<!-- MACOS_STATUS_END -->

Windows targets Windows 10 or later on x64. Ubuntu requires GTK 3, libsecret-tools, and an unlocked system keyring. macOS uses a Universal application for Intel and Apple Silicon, targeting macOS 10.12 and 11.0 respectively. The minimum versions still require testing on the corresponding systems. See the [installation guide](docs/USER_GUIDE.en.md#download-and-install) for steps and limitations.

`SHA256SUMS.txt` uses the original local and Gitee filenames. GitHub may normalize Chinese download filenames; asset labels display the complete Chinese names. Use `SHA256SUMS-GITHUB.txt` for GitHub downloads and consult the release notes for the filename mapping. This repository contains the current instructions and screenshots.

## Quick start

1. Open the app, review the detected configuration, and enter an endpoint key or select subscription login.
2. Wait for relevant tasks to finish, then exit every ChatGPT desktop app and Codex CLI instance sharing that configuration directory.
3. Click “应用切换” (Apply switch) and review the destination. The latest Windows/Ubuntu revision defaults to configuration only. To continue sessions, explicitly select batch or individual continuation and review the outgoing scope.
4. A completed switch is initially marked “待验证” (Awaiting validation). Reopen the client, receive a full reply, then explicitly confirm the client in “恢复 / 确认可用…” to create a confirmed usable point. Subscription login may require signing in again.

If you only use the signed-in ChatGPT desktop app, you do not need to install Codex CLI just for GPTRelay. See the [English user guide](docs/USER_GUIDE.en.md) for details.

## Screenshots

The screenshots below show earlier development builds. Current names, endpoint addresses and recovery controls are described in this guide and provided by the latest installers.

### Windows (historical interface reference)

![GPTRelay running on Windows](assets/screenshots/windows.png)

### macOS (historical interface reference)

![GPTRelay running on macOS](assets/screenshots/macos.png)

## Scope and data

Continuation covers finished local `openai` sessions with compatible log structures. It does not cover ordinary browser chats, archives, or cloud-only chats, and does not transfer account permissions. The latest reply, failed-turn messages, and information present only in encrypted state are not guaranteed to continue. Passing local checks does not guarantee that a target service accepts every request or supports every client feature.

GPTRelay processes configuration and sessions locally. It does not call models, proxy requests, or listen on a port, and has no telemetry, connectivity checks, or automatic updates. When you resume through the client, the selected service may receive retained history, tool results, and images. Active authentication and session backups can still be plaintext protected by local user permissions. See [Privacy and local data](docs/PRIVACY.md).

Keep clients closed during switching and recovery. Use the recovery interface to inspect unfinished operations; do not delete `switch.enc` or `restore.enc` directly. Local restoration cannot resolve network failures, depleted credits, or invalid accounts. See the [FAQ](docs/FAQ.en.md) for further limitations and troubleshooting.

## Feedback and license

Ask questions, report bugs, or propose feature and documentation improvements through [GitHub Issues](https://github.com/ibaoger/gpt-relay/issues) or [Gitee Issues](https://gitee.com/ibaoger/gpt-relay/issues). Search existing reports first and include the version, environment, and redacted reproduction details. Do not upload keys, tokens, original authentication, complete conversations, backups, or recovery files. Link an existing report on the other platform when applicable.

The [closed-source free-use license](LICENSE) permits free downloading, installation, and execution for personal and commercial use. Third-party components retain their separate licenses; see [Third-party notices](THIRD_PARTY_NOTICES.md). You may share links to the official release pages.
