# Frequently Asked Questions

[简体中文](FAQ.zh-CN.md) · [User guide](USER_GUIDE.en.md) · [Home](../README.md)

## Is it free? Is the source code public?

GPTRelay is closed source and free to use. The public repository contains product information, screenshots, releases, and issue tracking. Free use does not make the software open source; consult the license distributed with the software for its terms. ChatGPT subscriptions, API usage, and other services may have separate charges.

## Is this an API relay service?

It is a local configuration and session continuation tool. It does not call models, proxy requests, or listen on a port. After switching, the local Codex feature in the ChatGPT desktop app or Codex CLI communicates with the selected service. It does not switch ordinary browser chat accounts and is not an official OpenAI product.

## Where can I change the language?

Select **中文** or **English** at the bottom left of the idle main window. The international edition starts in English and the domestic edition in Chinese. Normal mode saves your choice in the `language` file in the app data directory. Demo mode forgets it on exit. The two repository buttons at the bottom right open external websites in your default browser.

## Why is the built-in endpoint missing?

The first launch starts day 0. The built-in OMyModel endpoint is hidden on days 0–9 and appears on day 10, after 240 hours. Time while the app is closed counts. Restarting, changing languages or switching editions with the same data directory preserves the original start time. Use your ChatGPT subscription or choose **Add endpoint** and enter your service URL and API key. After saving an endpoint, select it and confirm the switch.

## Do I need Codex CLI if I only use the ChatGPT desktop app?

You do not need to install the CLI just for this tool. With complete local subscription credentials, GPTRelay can recognize desktop configurations that omit some login settings. Configurations explicitly selecting another provider or credential store may be rejected.

## Can I switch while a task is running?

Wait for tasks to finish and close every client sharing the configuration directory. GPTRelay's application lock cannot stop clients from rewriting logs or refreshing authentication. Keep clients closed throughout switching and recovery.

## Can I switch the endpoint without processing sessions?

Yes. Configuration only is the default. Leave **Relay all available sessions** unchecked and do not select a session. Choose batch relay or one session only when needed and review before confirming.

## Why are some sessions skipped?

Common reasons include a different provider, unfinished tasks, no completed turn, incomplete logs, unmatched tool calls and results, an unknown structure, or size limits. Compatibility is checked from the log structure, rather than granted by a fixed client version. Start with the reason shown in the list and run the checks again after resolving it.

## Will every word of an old conversation be transferred?

Complete transfer is not promised. Continuation uses the current readable compacted history and subsequent records supported by sampling information. It does not reconstruct discarded full history or information present only in encrypted state. The latest answer, failed-turn input, or unsent messages visible in the client may not enter the new active context. Archives, cloud-only chats, and cloud attachments are outside complete migration scope.

## Why does the target endpoint fail after local continuation succeeds?

Passing local checks does not establish that the target accepts the request, has available credits, or implements every client protocol. Review its model, request size, context, image, and protocol support. For example, `unsupported websocket event "response.interrupt"` concerns gateway support for that control event. GPTRelay does not rewrite the event, and simply enabling a WebSocket option does not guarantee support.

## Why do I need to sign in again after switching back to subscription?

You need to sign in through the client if no usable subscription credentials were saved or if saved tokens have expired. GPTRelay does not provide accounts, subscriptions, or credits, and does not transfer account permissions.

## Can I delete the recovery file and retry after a failed switch?

Do not delete `switch.enc`, `restore.enc`, or `recovery/` directly. Keep clients closed and use the recovery interface to repair unfinished operations. If external changes or recovery failures are reported, preserve the state before reporting the redacted error. Configuration recovery does not roll back sessions. Manually restoring a log backup removes records created after it without undoing working-file changes. See [the recovery instructions](USER_GUIDE.en.md#interrupted-switching-and-recovery).

## What do “Awaiting validation” and “Restore last usable” mean?

The latest Windows/Ubuntu revision checks local files without requesting a model. A switch initially shows that it needs verification. After receiving a full reply in the actual client, explicitly confirm that client in **Recovery / Verify…**. “Restore last usable” can then use a confirmed destination; pre-change backups and the original state are not automatically considered usable. Recovery mainly restores login settings, provider, address and paired authentication, preserves the current model and unrelated settings by default, and does not scan or roll back sessions. Network, credit and account issues still require the respective service.

## How can I recover if the main app will not open?

For Windows and Ubuntu, run the same production executable with `--recovery`, such as `.\GPTRelay.exe --recovery` or `./GPTRelay --recovery`. No extra tool is needed. Add `--status` to query; restore actions preview by default and write only with `--yes`. The original user, data directory and system encryption key are still required. See [arguments and examples](USER_GUIDE.en.md#when-the-main-application-cannot-start).

## Are local data and keys uploaded?

The “zero risk” footer is a slogan. Check your destination and selected sessions and keep backups. GPTRelay has no telemetry, connectivity checks, or automatic updates, and does not make model requests. Keys and recent subscription credentials are protected using local credential mechanisms. The active `auth.json` and session backups are still plaintext files restricted by local user permissions. When you resume a conversation, the client may send retained history, tool results, and images to the selected service. See [Privacy and local data](PRIVACY.md).

## Does local recovery guarantee that an account or endpoint works?

No. Local recovery checks files and authentication state, not account validity, credits, network connectivity or service behavior. Choose an endpoint you trust, review the session scope you will continue, and follow the relevant service rules.

## Where should I report a problem?

Open an Issue in the `gpt-relay` repository on GitHub or Gitee, using the available template. Include the app version, OS and architecture, client version, reproduction steps, expected and actual results, and redacted screenshots. Prefer one platform for the same report; link any existing report on the other platform. Do not submit API keys, tokens, original authentication files, full conversations, recovery files, or unredacted personal paths.
