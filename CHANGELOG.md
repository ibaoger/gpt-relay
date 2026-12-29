# 版本记录 / Release history

## v1.1.5

Windows／Ubuntu

- 增加中文与 English 即时切换。国内版首次默认中文，海外版首次默认 English，正常模式记住选择。
- 首次启动为第 0 天。第 0–9 天隐藏固定的欧迈平台条目，满 10 天（240 小时）后自动显示。联系方式移至两份 README 顶部。底部中央更新标语，右侧提供 GitHub 和 Gitee 项目仓库链接。
- 每个 ZIP 的 `GPTRelay/` 目录只包含主程序和 `LICENSE`。切换、接力、演示和恢复使用同一程序。第三方声明与许可另附 `THIRD_PARTY_LICENSES`。
- 提供 Windows、Ubuntu 安装包。macOS 新版待对应签名、公证记录核验。

Windows / Ubuntu

- Switch between Chinese and English instantly. The international edition starts in English and the domestic edition in Chinese. Normal mode remembers the selection.
- The first launch starts day 0. The built-in OMyModel endpoint is hidden on days 0–9 and appears on day 10, after 240 hours. Contact details moved to the top of both READMEs. The new footer links to GitHub and Gitee.
- Each ZIP contains just the application and `LICENSE` under `GPTRelay/`. Switching, session relay, demo mode and recovery share one executable. Third-party notices and license texts are in the separate `THIRD_PARTY_LICENSES` attachment.
- Windows and Ubuntu installers are provided. New macOS packages await verification against matching signing and notarization records.

## v1.1.4

名称与目录统一：中文“GPT中转接力”、英文“GPTRelay”；安装目录和默认私有数据目录均使用 `GPTRelay`。不读取或迁移旧名称目录。最新发布集包含四份 Windows／Ubuntu ZIP、四份 macOS Universal DMG／ZIP 和两份校验清单。

Unified names and directories: Chinese “GPT中转接力”, English “GPTRelay”; the installation directory and default private data directory both use `GPTRelay`. Old-name directories are not read or migrated. The latest release set contains four Windows/Ubuntu ZIPs, four macOS Universal DMG/ZIP files and two checksum lists.

Windows／Ubuntu 最新恢复修订：新增“恢复 / 确认可用…”及最近已确认目标的恢复入口。切换先显示“待验证”，用户在实际客户端收到完整回复后按客户端确认；恢复配置和配对认证，默认保留当前模型及 MCP 等无关设置，不回退会话。普通切换默认只切配置，会话接力需主动选择。修复文件占用时的认证回滚、损坏接口库下的确认点读取、GTK 主窗口和密钥环兼容。切换、恢复和演示全部集成在一个正式程序内，恢复界面及命令行使用 `--recovery`，不另发救援 ZIP。中文产品名为“GPT中转接力”，英文为“GPTRelay”；Windows／Ubuntu 程序名同步统一。本发行版另包含四份已签名、公证的 macOS Universal 安装文件；最低系统版本仍待对应系统实机验证。在线附件以发行版实际文件为准。

Latest Windows/Ubuntu recovery revision: adds “恢复 / 确认可用…” and restoration to the latest explicitly confirmed destination. Switches are initially awaiting validation; users confirm each client after a full reply. Recovery restores configuration and paired authentication, preserves the current model and unrelated settings such as MCP by default, and does not roll back sessions. Normal switches default to configuration only, with session continuation selected explicitly. Fixes authentication rollback when files are held open, confirmed-point loading with a damaged endpoint store, GTK window rendering and keyring compatibility. Switching, recovery and demonstration are built into one production executable; recovery uses `--recovery`, without separate rescue ZIPs. The Chinese product name is “GPT中转接力” and the English name is “GPTRelay”, including Windows/Ubuntu executable names. This release also includes four signed and notarized macOS Universal installers; minimum target OS versions still need runtime verification. Available online assets depend on the release's actual files.

Windows／Ubuntu 本地修订包：将固定欧迈接口更新为 `https://api-cdn.omymodel.com/v1`，并在条目上加入通过系统默认浏览器访问 `https://api-cdn.omymodel.com` 的图标。点击访问不会切换接口。兼容读取旧固定接口库，保留密钥和订阅资料；已启用旧地址须确认切换后更新，自定义旧域名接口保持原样。四份 macOS Universal 安装文件已完成签名和公证；最低目标系统版本仍待实机验证。线上可下载文件以发行版实际附件为准。

Windows/Ubuntu local revision: update the fixed provider endpoint to `https://api-cdn.omymodel.com/v1` and add a visit icon that opens `https://api-cdn.omymodel.com` in the system default browser without switching endpoints. Old fixed-entry stores retain their saved keys and subscription credentials. Updating an active old address requires a confirmed switch; user-added old-domain endpoints remain unchanged. The four macOS Universal installers are signed and notarized; minimum target OS versions still require runtime verification. Available online downloads depend on the actual release attachments.

分发资料调整：运行截图改为透明圆角；国内版保留中文文件名，GitHub 通过完整中文附件标签和独立校验清单对应其规范化下载名。Windows、Ubuntu ZIP 使用 `GPTRelay/` 安装目录，其下只含一个正式运行程序。软件使用授权和第三方声明及完整许可分别通过无扩展名的 `LICENSE`、`THIRD_PARTY_LICENSES` 独立发行附件提供，请下载并随程序一并保留。最新 macOS 安装包也加入当前发布集。

Distribution updates: screenshots use transparent rounded corners; domestic files retain Chinese names, with full Chinese GitHub asset labels and a separate checksum list for normalized download names. Each Windows and Ubuntu ZIP uses a `GPTRelay/` installation directory containing only one production executable. The software terms and third-party notices with complete license texts are provided in standalone `LICENSE` and `THIRD_PARTY_LICENSES` release attachments, respectively. Both filenames have no extension; download and retain both attachments with the software. The latest macOS installers are part of the current release set.

公开发行基线。提供订阅与兼容接口切换、批量或单条本地会话接力、只切配置、本机凭据保护和中断恢复。此处记录当前公开版本，不推断此前私有版本的逐项变更。

Public distribution baseline: subscription/compatible-endpoint switching, batch or individual local-session relay, configuration-only switching, local credential protection, and interrupted-switch recovery. This records the current public version without inferring changes from earlier private builds.

macOS 四份 Universal 安装文件已完成签名和公证；最低目标系统版本仍待对应系统实机验证。

The four macOS Universal installers are signed and notarized; minimum target OS versions still require runtime verification.

平台安装包以发行版实际附件为准。各平台使用及验证限制见[中文使用指南](docs/USER_GUIDE.zh-CN.md)和 [English guide](docs/USER_GUIDE.en.md)。

Available platforms depend on the actual release assets. See the user guides for installation and validation limits.
