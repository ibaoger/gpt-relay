# Frequently Asked Questions

[简体中文](FAQ.zh-CN.md) · [User guide](USER_GUIDE.en.md) · [Home](../README.md)

## Is it free? Is the source code public?

GPTRelay is closed source and free to use. The public repository contains product information, screenshots, releases, and issue tracking. Free use does not make the software open source; consult the license distributed with the software for its terms. ChatGPT subscriptions, API usage, and other services may have separate charges.

## Is this an API relay service?

It is a local configuration and session continuation tool. It does not call models, proxy requests, or listen on a port. After switching, the local Codex feature in the ChatGPT desktop app or Codex CLI communicates with the selected service. It does not switch ordinary browser chat accounts and is not an official OpenAI product.

## Do I have to use the built-in provider?

You can add and use other compatible endpoints. The built-in “欧迈平台” endpoint is `https://api-cdn.omymodel.com/v1`. Its name, address, and position are fixed, and it cannot be deleted; you can enter or replace your own key. Its visit icon opens `https://api-cdn.omymodel.com` in your default browser without switching endpoints. Its presence does not include service credits. After saving an endpoint, select it and apply the switch.

Upgrading preserves the old fixed entry's saved key and subscription credentials. If the client still uses the old address, select the built-in provider and confirm the switch; opening GPTRelay alone does not replace the active configuration. User-added endpoints using the old domain remain unchanged.

## Do I need Codex CLI if I only use the ChatGPT desktop app?

You do not need to install the CLI just for this tool. With complete local subscription credentials, GPTRelay can recognize desktop configurations that omit some login settings. Configurations explicitly selecting another provider or credential store may be rejected.

## Can I switch while a task is running?

Wait for tasks to finish and close every client sharing the configuration directory. GPTRelay's application lock cannot stop clients from rewriting logs or refreshing authentication. Keep clients closed throughout switching and recovery.

## Can I switch the endpoint without processing sessions?

Yes. Clear “批量接力全部可用会话” (Continue all eligible sessions) and leave the session unselected. You can also select one session from the dropdown and preview it before continuation.

## Why are some sessions skipped?

Common reasons include a different provider, unfinished tasks, no completed turn, incomplete logs, unmatched tool calls and results, an unknown structure, or size limits. Compatibility is checked from the log structure, rather than granted by a fixed client version. Start with the reason shown in the list and run the checks again after resolving it.

## Will every word of an old conversation be transferred?

Complete transfer is not promised. Continuation uses the current readable compacted history and subsequent records supported by sampling information. It does not reconstruct discarded full history or information present only in encrypted state. The latest answer, failed-turn input, or unsent messages visible in the client may not enter the new active context. Archives, cloud-only chats, and cloud attachments are outside complete migration scope.

## Why does the target endpoint fail after local continuation succeeds?

Passing local checks does not establish that the target accepts the request, has available credits, or implements every client protocol. Review its model, request size, context, image, and protocol support. For example, `unsupported websocket event "response.interrupt"` concerns gateway support for that control event. GPTRelay does not rewrite the event, and simply enabling a WebSocket option does not guarantee support.

## Why do I need to sign in again after switching back to subscription?

You need to sign in through the client if no usable subscription credentials were saved or if saved tokens have expired. GPTRelay does not provide accounts, subscriptions, or credits, and does not transfer account permissions.

## Can I delete the recovery file and retry after a failed switch?

Do not delete `switch.enc` directly. Keep clients closed and reopen the same or a compatible newer version to let recovery run. If external changes or recovery failures are reported, preserve the state before reporting the redacted error. Restoring a log backup removes records created after that backup and does not undo working-file changes. See [the recovery instructions](USER_GUIDE.en.md#interrupted-switching-and-recovery).

## Are local data and keys uploaded?

GPTRelay has no telemetry, connectivity checks, or automatic updates, and does not make model requests. Keys and recent subscription credentials are protected using local credential mechanisms. The active `auth.json` and session backups are still plaintext files restricted by local user permissions. When you resume a conversation, the client may send retained history, tool results, and images to the selected service. See [Privacy and local data](PRIVACY.md).

## Does the “zero risk” wording in the window guarantee no risk?

No. That display wording does not guarantee account safety, service availability, compatibility, or risk-free data handling. Choose an endpoint you trust, review the session scope you will continue, and follow the relevant service rules.

## Where should I report a problem?

Open an Issue in the `gpt-relay` repository on GitHub or Gitee, using the available template. Include the app version, OS and architecture, client version, reproduction steps, expected and actual results, and redacted screenshots. Prefer one platform for the same report; link any existing report on the other platform. Do not submit API keys, tokens, original authentication files, full conversations, recovery files, or unredacted personal paths.
