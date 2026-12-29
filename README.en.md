# GPTRelay · GPT中转接力

**Contact**　QQ 3518756208 · [Telegram @PiliPala1688](https://t.me/PiliPala1688)

[简体中文](README.md) · [User guide](docs/USER_GUIDE.en.md) · [FAQ](docs/FAQ.en.md) · [Support](SUPPORT.md)

Switch the local Codex configuration used by the ChatGPT desktop app and Codex CLI between subscription login and multiple relay endpoints, and prepare readable context from compatible local sessions for continuation.

**Free to use.** This repository provides product information, screenshots, release packages, and issue tracking, not the application source code. ChatGPT subscriptions, API usage, and third-party services may have separate charges. GPTRelay is an independent tool, not an official OpenAI product.

## Features

- Save multiple endpoints and switch between subscription and API login using your own keys.
- Continue eligible local sessions in batch or individually when selected, or switch configuration only.
- Retain readable history, tool results, and some embedded images from supported logs, including compatible main sessions and subagents.
- Protect saved endpoint credentials locally, back up sessions before changes, and check unfinished switches for recovery.
- Use **Recovery / Verify…** to confirm a working profile after a full reply in the client. You can later restore its configuration and authentication.

No account, subscription, or API credits are included.

## What's new in v1.1.5

- The international edition starts in English and the domestic edition in Chinese. Select **中文** or **English** at the bottom left to switch. Normal mode remembers your choice.
- The first launch starts day 0. The built-in OMyModel endpoint is hidden on days 0–9 and appears on day 10, after 240 hours. Use your ChatGPT subscription or choose **Add endpoint** to set up your own service.
- The **Repositories** icons at the bottom right open [GitHub](https://github.com/ibaoger/gpt-relay) and [Gitee](https://gitee.com/ibaoger/gpt-relay) in your default browser. Contact details are at the top of this page.

## v1.1.5 packages

The Windows and Ubuntu packages are in local preparation. They have not been uploaded. See the actual attachments on [GitHub Releases](https://github.com/ibaoger/gpt-relay/releases) or [Gitee Releases](https://gitee.com/ibaoger/gpt-relay/releases) for publicly available versions.

The editions have the same features and differ in filenames and initial language. Extract the ZIP and open the `GPTRelay/` directory. Automatically generated “Source code” archives contain only the public repository materials.

| Platform | Domestic edition | International edition |
| --- | --- | --- |
| Windows x64 | `GPT中转接力-Windows-x64.zip` | `GPTRelay-Windows-x64.zip` |
| Ubuntu x64 | `GPT中转接力-Ubuntu-x64.zip` | `GPTRelay-Ubuntu-x64.zip` |

The `GPTRelay/` directory in each ZIP contains exactly two files, the application and its `LICENSE` file. Keep the separate `THIRD_PARTY_LICENSES` attachment with the app for third-party notices and license texts.

The international executables are `GPTRelay.exe` and `GPTRelay`. The domestic equivalents are `GPT中转接力.exe` and `GPT中转接力`. Switching, session relay, recovery and demo mode are built in. If the main window will not open, launch the same executable with `--recovery`. See [recovery instructions](docs/USER_GUIDE.en.md#interrupted-switching-and-recovery).

<!-- MACOS_STATUS_START -->
The previous macOS signing and notarization records apply only to v1.1.4. No macOS v1.1.5 installer is included.
<!-- MACOS_STATUS_END -->

Windows targets Windows 10 or later on x64. Ubuntu requires GTK 3, libsecret-tools, and an unlocked system keyring. macOS uses a Universal application for Intel and Apple Silicon, targeting macOS 10.12 and 11.0 respectively. The minimum versions still require testing on the corresponding systems. See the [installation guide](docs/USER_GUIDE.en.md#download-and-install) for steps and limitations.

`SHA256SUMS.txt` uses the original local and Gitee filenames. GitHub may normalize Chinese download filenames; asset labels display the complete Chinese names. Use `SHA256SUMS-GITHUB.txt` for GitHub downloads and consult the release notes for the filename mapping.

## Quick start

1. Check the detected configuration. Choose a ChatGPT subscription or add an endpoint and enter your API key.
2. Wait for relevant tasks to finish, then exit every ChatGPT desktop app and Codex CLI instance sharing that configuration directory.
3. Review the destination before confirming the switch. By default, only the configuration changes. To relay sessions, choose one session or select the batch option. Check which history the target service may receive.
4. The new configuration initially awaits verification. Reopen the client, get a full reply and open **Recovery / Verify…** to confirm the client you tested. You may need to sign in again when returning to your subscription.

If you only use the signed-in ChatGPT desktop app, you do not need to install Codex CLI just for GPTRelay. See the [English user guide](docs/USER_GUIDE.en.md) for details.

## Interface reference

![GPTRelay v1.1.5 in English, Ubuntu demo mode](assets/screenshots/ubuntu-en.png)

[Windows archive screenshot](assets/screenshots/windows.png) · [macOS archive screenshot](assets/screenshots/macos.png). These earlier screens show the built-in endpoint and contact details. See [First use](docs/USER_GUIDE.en.md#first-use) for v1.1.5.

## Scope and data

Continuation covers finished local `openai` sessions with compatible log structures. It does not cover ordinary browser chats, archives, or cloud-only chats, and does not transfer account permissions. The latest reply, failed-turn messages, and information present only in encrypted state are not guaranteed to continue. Passing local checks does not guarantee that a target service accepts every request or supports every client feature.

The footer's “zero risk” slogan does not guarantee that switching is risk-free. Switching changes local files. Close affected clients and review the session scope before confirming. Repository links open external websites.

GPTRelay processes configuration and sessions locally. It does not call models, proxy requests, or listen on a port, and has no telemetry, connectivity checks, or automatic updates. When you resume through the client, the selected service may receive retained history, tool results, and images. Active authentication and session backups can still be plaintext protected by local user permissions. See [Privacy and local data](docs/PRIVACY.md).

Keep clients closed during switching and recovery. Use the recovery interface to inspect unfinished operations; do not delete `switch.enc` or `restore.enc` directly. Local restoration cannot resolve network failures, depleted credits, or invalid accounts. See the [FAQ](docs/FAQ.en.md) for further limitations and troubleshooting.

## Feedback and license

Ask questions, report bugs, or propose feature and documentation improvements through [GitHub Issues](https://github.com/ibaoger/gpt-relay/issues) or [Gitee Issues](https://gitee.com/ibaoger/gpt-relay/issues). Search existing reports first and include the version, environment, and redacted reproduction details. Do not upload keys, tokens, original authentication, complete conversations, backups, or recovery files. Link an existing report on the other platform when applicable.

The [closed-source free-use license](LICENSE) permits free downloading, installation, and execution for personal and commercial use. Third-party components retain their separate licenses; see [Third-party notices](THIRD_PARTY_NOTICES.md). You may share links to the official release pages.
