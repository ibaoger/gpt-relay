# 隐私与本地数据 / Privacy and Local Data

[中文使用指南](USER_GUIDE.zh-CN.md) · [English user guide](USER_GUIDE.en.md) · [首页 / Home](../README.md)

适用于 Windows／Ubuntu v1.1.5。

切换、接力与恢复均在同一主程序内，使用 `--recovery` 可直接进入恢复模式。macOS v1.1.4 的签名与公证记录仅适用于原版本。

## 软件自身的网络行为

GPT中转接力在本机处理配置与会话，不调用模型、不代理请求、不监听端口，没有统计上报、联网检测或自动更新。右下角“项目仓库”图标在点击后将公开仓库地址交给系统默认浏览器，浏览器会访问 GitHub 或 Gitee。底部的“零风险”是产品标语。切换会修改本地文件，请先核对目标和范围。

切换后重新打开客户端并继续对话时，客户端会与所选服务通信，目标服务可能收到保留的会话历史、工具参数与结果、可用内嵌图片及客户端自行附加的信息。数据范围取决于所选会话、客户端和服务行为。确认切换前请核对目标地址与会话范围。远程 HTTP 会触发明文传输提示；是否使用该接口由用户选择。

## 读取和修改的文件

默认 Codex 目录为 `~/.codex`，主要使用：

| 文件或目录 | 用途 |
| --- | --- |
| `config.toml` | 识别及切换登录方式、提供方与接口地址 |
| `auth.json` | 读取、保存及切换活动认证 |
| `sessions/` | 扫描兼容的本地会话；经确认后为选定日志创建备份并追加本地上下文 |
| `*.jsonl.GPTRelay.bak` | 会话改写前的明文备份，与原日志位于同一目录 |

其他 `CODEX_HOME` 需要通过 `--codex-home` 显式指定。软件不下载云附件，也不复制会话工作目录。

软件私有数据默认位于以下英文目录；不会自动读取或迁移旧名称目录。macOS 安装包使用下表所示的数据目录；目标系统版本仍须实机验证：

| 系统 | 路径 |
| --- | --- |
| Windows | `%LOCALAPPDATA%/GPTRelay` |
| macOS | `~/Library/Application Support/GPTRelay` |
| Linux | `$XDG_CONFIG_HOME/GPTRelay`，未设置时为 `~/.config/GPTRelay` |

可用 `--data-dir` 指定其他私有数据目录。 `language` 是本地界面偏好文件，只保存语言代号 `zh` 或 `en`，不含密钥或会话。使用同一目录的两个地区版本共享这一选择。`--demo` 不保存语言偏好。

`first-launch` 只记录首次打开正式主窗口或恢复窗口时的 UTC 时间。软件按本地时钟计算是否已满 240 小时，同一数据目录共享记录。演示模式和命令行查询不启动计时。显示欧迈平台条目不会联网。点击该条目的官网图标后，系统浏览器会访问 https://api-cdn.omymodel.com 。

## 凭据保护与保留

- `profiles.enc` 保存接口密钥和最近的订阅资料。Windows 使用当前用户的 DPAPI；macOS 和 Linux 使用认证加密，密钥由系统 Keychain 或 Secret Service 保存。
- `switch.enc` 保存受保护的未完成切换事务记录，用于中断恢复；成功完成后会清理。出现恢复问题时不要直接删除。
- `recovery/` 在本轮 Windows／Ubuntu 修订中加密保存初始状态、变更前备份和用户明确确认的配置／认证恢复点。恢复点与目录及系统用户绑定，可能包含历史密钥和订阅令牌；可从详细恢复入口明确清除恢复记录。
- `restore.enc` 保存未完成的配置恢复事务。会话冲突可能另存于 `session-conflicts/`，其中是加密的日志路径、长度及指纹信息，不包含会话正文或认证原文。遇到故障时保留相关目录。
- 确认可用由用户在客户端收到完整回复后执行，不会触发模型探测。配置恢复不扫描或还原会话、SQLite、项目文件与会话备份，默认保留无关配置。
- 活动 `auth.json`、原会话日志和 `.jsonl.GPTRelay.bak` 备份仍是明文，依靠本机用户权限限制访问。加密接口库不意味着所有客户端数据都已加密。
- 每条日志保留一份同名备份，再次改写时更新；“已就绪”的日志不更新备份。中断后生成的备份可能继续保留。
- 资料保护与当前系统用户及密钥环有关；直接复制到另一台电脑不等于可解密或恢复。

需要删除资料时，先关闭共用客户端，并让软件完成未完成事务的恢复。请先保留需要的备份，再按实际文件范围处理；本工具不会替你删除外部客户端的数据。

## 公开反馈前

GitHub 和 Gitee 的公开 Issues、附件及截图会被其他人查看。请先遮挡 API Key、访问令牌、邮箱、账号标识、个人路径、会话正文及工具输出。不要上传 `auth.json`、`profiles.enc`、`switch.enc`、`restore.enc`、`recovery/`、`session-conflicts/`、完整会话日志或备份。即使使用 `--status` 输出，也请先自行核对内容。

软件免费和界面展示文案不构成对账号、服务或数据处理风险的保证。选用的第三方服务如何处理收到的数据，应以其自身规则为准。

---

## English

For Windows and Ubuntu v1.1.5.

Switching, relay and recovery are built into the same executable. Use `--recovery` to open recovery directly. The previous macOS signing and notarization records apply only to v1.1.4.

### Network behavior

GPTRelay processes configuration and sessions locally. It does not call models, proxy requests or listen on a port. It has no telemetry, connectivity checks or automatic updates. Clicking a **Repositories** icon passes the public project URL to the default browser, which contacts GitHub or Gitee. The “zero risk” footer is a slogan. Switching changes local files, so review the destination and scope first.

When you reopen a client and resume a conversation after switching, the client communicates with the selected service. That service may receive retained conversation history, tool arguments and results, available embedded images, and information attached by the client. The scope depends on the selected sessions, client, and service. Review the destination and session scope before confirming. Remote HTTP endpoints trigger a plaintext transport warning; choosing to use such an endpoint is the user's decision.

### Files read or changed

The default Codex directory is `~/.codex`:

| File or directory | Purpose |
| --- | --- |
| `config.toml` | Detect and change login method, provider, and endpoint address |
| `auth.json` | Read, save, and switch active authentication |
| `sessions/` | Scan compatible local sessions; after confirmation, back up selected logs and append local context |
| `*.jsonl.GPTRelay.bak` | Plaintext backup adjacent to the original log, made before a change |

Use `--codex-home` explicitly for another `CODEX_HOME`. GPTRelay does not download cloud attachments or copy a session's working directory.

Default private application data locations use the English name below. Old-name directories are not automatically read or migrated. macOS packages use the data directory shown below; target OS support still needs runtime verification:

| System | Path |
| --- | --- |
| Windows | `%LOCALAPPDATA%/GPTRelay` |
| macOS | `~/Library/Application Support/GPTRelay` |
| Linux | `$XDG_CONFIG_HOME/GPTRelay`, or `~/.config/GPTRelay` when unset |

Use `--data-dir` to select another private data directory. The local `language` preference file stores only `zh` or `en` and contains no keys or session data. The two editions share this preference when they share the same directory. Demo mode does not save language preferences.

`first-launch` stores only the UTC time when you first open the main or recovery window outside demo mode. Both editions use the local clock and the same timestamp if they share a data directory. Demo mode and CLI queries do not start the timer. Showing OMyModel after 240 hours requires no network access. Clicking its website icon opens https://api-cdn.omymodel.com in your browser.

### Credential protection and retention

- `profiles.enc` stores endpoint keys and recent subscription credentials. Windows uses the current user's DPAPI. macOS and Linux use authenticated encryption, with a key held by Keychain or Secret Service.
- `switch.enc` holds a protected unfinished transaction for interrupted-switch recovery and is cleaned up after successful completion. Do not delete it directly when recovery has a problem.
- In this Windows/Ubuntu revision, `recovery/` encrypts original states, pre-change backups, and configuration/authentication points explicitly confirmed by the user. Points are bound to their directories and system user and may contain historical keys and subscription tokens. The detailed recovery interface can explicitly clear recovery records.
- `restore.enc` holds an unfinished configuration-restoration transaction. Session conflicts may be archived in `session-conflicts/` as encrypted paths, lengths and fingerprints, without conversation text or original authentication contents. Preserve these directories when investigating a failure.
- Confirmation follows a full reply observed by the user and does not probe a model. Configuration recovery does not scan or restore sessions, SQLite, project files, or session backups, and preserves unrelated configuration by default.
- The active `auth.json`, original session logs, and `.jsonl.GPTRelay.bak` backups remain plaintext, protected by local user permissions. An encrypted endpoint store does not mean all client data is encrypted.
- Each log has one named backup, replaced on a later change. Ready logs do not receive a new backup. Backups created during an interruption may remain afterward.
- Protection depends on the current system user and keyring. Copying material to another computer does not make it decryptable or recoverable there.

Before removing data, close shared clients and let unfinished transaction recovery complete. Preserve any backups you need and review the actual files involved. GPTRelay does not remove external client data on your behalf.

### Before posting a public report

Public GitHub and Gitee Issues, attachments, and screenshots are visible to others. Redact API keys, access tokens, email addresses, account identifiers, personal paths, conversation text, and tool output. Do not upload `auth.json`, `profiles.enc`, `switch.enc`, `restore.enc`, `recovery/`, `session-conflicts/`, complete session logs, or backups. Inspect even `--status` output yourself before sharing it.

Free use and display wording do not guarantee the absence of account, service, or data handling risks. Consult the selected third-party service's own rules for its handling of data it receives.
