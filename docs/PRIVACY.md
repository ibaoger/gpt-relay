# 隐私与本地数据 / Privacy and Local Data

[中文使用指南](USER_GUIDE.zh-CN.md) · [English user guide](USER_GUIDE.en.md) · [首页 / Home](../README.md)

适用于 V1.1.4。以下说明描述软件当前的数据处理行为。

## 软件自身的网络行为

GPT中转接力不调用模型、不代理请求、不监听端口，没有统计上报、联网检测或自动更新。内置接口地址的存在，不表示软件会向该地址自动发送请求。

切换后重新打开客户端并继续对话时，客户端会与所选服务通信，目标服务可能收到保留的会话历史、工具参数与结果、可用内嵌图片及客户端自行附加的信息。数据范围取决于所选会话、客户端和服务行为。确认切换前请核对目标地址与会话范围。远程 HTTP 会触发明文传输提示；是否使用该接口由用户选择。

## 读取和修改的文件

默认 Codex 目录为 `~/.codex`，主要使用：

| 文件或目录 | 用途 |
| --- | --- |
| `config.toml` | 识别及切换登录方式、提供方与接口地址 |
| `auth.json` | 读取、保存及切换活动认证 |
| `sessions/` | 扫描兼容的本地会话；经确认后为选定日志创建备份并追加本地上下文 |
| `*.jsonl.omy.bak` | 会话改写前的明文备份，与原日志位于同一目录 |

其他 `CODEX_HOME` 需要通过 `--codex-home` 显式指定。软件不下载云附件，也不复制会话工作目录。

软件私有数据默认位于：

| 系统 | 路径 |
| --- | --- |
| Windows | `%LOCALAPPDATA%/OMyRelay` |
| macOS | `~/Library/Application Support/OMyRelay` |
| Linux | `$XDG_CONFIG_HOME/OMyRelay`，未设置时为 `~/.config/OMyRelay` |

可用 `--data-dir` 指定其他私有数据目录。

## 凭据保护与保留

- `profiles.enc` 保存接口密钥和最近的订阅资料。Windows 使用当前用户的 DPAPI；macOS 和 Linux 使用认证加密，密钥由系统 Keychain 或 Secret Service 保存。
- `switch.enc` 保存受保护的未完成切换事务记录，用于中断恢复；成功完成后会清理。出现恢复问题时不要直接删除。
- 活动 `auth.json`、原会话日志和 `.jsonl.omy.bak` 备份仍是明文，依靠本机用户权限限制访问。加密接口库不意味着所有客户端数据都已加密。
- 每条日志保留一份同名备份，再次改写时更新；“已就绪”的日志不更新备份。中断后生成的备份可能继续保留。
- 资料保护与当前系统用户及密钥环有关；直接复制到另一台电脑不等于可解密或恢复。

需要删除资料时，先关闭共用客户端，并让软件完成未完成事务的恢复。请先保留需要的备份，再按实际文件范围处理；本工具不会替你删除外部客户端的数据。

## 公开反馈前

GitHub 和 Gitee 的公开 Issues、附件及截图会被其他人查看。请先遮挡 API Key、访问令牌、邮箱、账号标识、个人路径、会话正文及工具输出。不要上传 `auth.json`、`profiles.enc`、`switch.enc`、完整会话日志或备份。即使使用 `--status` 输出，也请先自行核对内容。

软件免费和界面展示文案不构成对账号、服务或数据处理风险的保证。选用的第三方服务如何处理收到的数据，应以其自身规则为准。

---

## English

For V1.1.4. This document describes the application's current data handling.

### Network behavior

GPTRelay does not call models, proxy requests, or listen on a port. It has no telemetry, connectivity checks, or automatic updates. A built-in endpoint address does not mean that GPTRelay sends requests to it automatically.

When you reopen a client and resume a conversation after switching, the client communicates with the selected service. That service may receive retained conversation history, tool arguments and results, available embedded images, and information attached by the client. The scope depends on the selected sessions, client, and service. Review the destination and session scope before confirming. Remote HTTP endpoints trigger a plaintext transport warning; choosing to use such an endpoint is the user's decision.

### Files read or changed

The default Codex directory is `~/.codex`:

| File or directory | Purpose |
| --- | --- |
| `config.toml` | Detect and change login method, provider, and endpoint address |
| `auth.json` | Read, save, and switch active authentication |
| `sessions/` | Scan compatible local sessions; after confirmation, back up selected logs and append local context |
| `*.jsonl.omy.bak` | Plaintext backup adjacent to the original log, made before a change |

Use `--codex-home` explicitly for another `CODEX_HOME`. GPTRelay does not download cloud attachments or copy a session's working directory.

Default private application data locations:

| System | Path |
| --- | --- |
| Windows | `%LOCALAPPDATA%/OMyRelay` |
| macOS | `~/Library/Application Support/OMyRelay` |
| Linux | `$XDG_CONFIG_HOME/OMyRelay`, or `~/.config/OMyRelay` when unset |

Use `--data-dir` to select another private data directory.

### Credential protection and retention

- `profiles.enc` stores endpoint keys and recent subscription credentials. Windows uses the current user's DPAPI. macOS and Linux use authenticated encryption, with a key held by Keychain or Secret Service.
- `switch.enc` holds a protected unfinished transaction for interrupted-switch recovery and is cleaned up after successful completion. Do not delete it directly when recovery has a problem.
- The active `auth.json`, original session logs, and `.jsonl.omy.bak` backups remain plaintext, protected by local user permissions. An encrypted endpoint store does not mean all client data is encrypted.
- Each log has one named backup, replaced on a later change. Ready logs do not receive a new backup. Backups created during an interruption may remain afterward.
- Protection depends on the current system user and keyring. Copying material to another computer does not make it decryptable or recoverable there.

Before removing data, close shared clients and let unfinished transaction recovery complete. Preserve any backups you need and review the actual files involved. GPTRelay does not remove external client data on your behalf.

### Before posting a public report

Public GitHub and Gitee Issues, attachments, and screenshots are visible to others. Redact API keys, access tokens, email addresses, account identifiers, personal paths, conversation text, and tool output. Do not upload `auth.json`, `profiles.enc`, `switch.enc`, complete session logs, or backups. Inspect even `--status` output yourself before sharing it.

Free use and display wording do not guarantee the absence of account, service, or data handling risks. Consult the selected third-party service's own rules for its handling of data it receives.
