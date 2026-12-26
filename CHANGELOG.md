# 版本记录 / Release history

## v1.1.4

Windows／Ubuntu 本地修订包：将固定欧迈接口更新为 `https://api-cdn.omymodel.com/v1`，并在条目上加入通过系统默认浏览器访问 `https://api-cdn.omymodel.com` 的图标。点击访问不会切换接口。兼容读取旧固定接口库，保留密钥和订阅资料；已启用旧地址须确认切换后更新，自定义旧域名接口保持原样。macOS 原有签名、公证安装包保持不变。线上可下载文件以发行版实际附件为准。

Windows/Ubuntu local revision: update the fixed provider endpoint to `https://api-cdn.omymodel.com/v1` and add a visit icon that opens `https://api-cdn.omymodel.com` in the system default browser without switching endpoints. Old fixed-entry stores retain their saved keys and subscription credentials. Updating an active old address requires a confirmed switch; user-added old-domain endpoints remain unchanged. Existing signed and notarized macOS packages are unchanged. Available online downloads depend on the actual release attachments.

分发资料调整：运行截图改为透明圆角；国内版保留中文文件名，GitHub 通过完整中文附件标签和独立校验清单对应其规范化下载名；Windows、Ubuntu ZIP 仅包含正式程序，许可文本改为独立发行附件。macOS 安装包内容保持已公证版本，完整应用及签名票据不变。

Distribution updates: screenshots use transparent rounded corners; domestic files retain Chinese names, with full Chinese GitHub asset labels and a separate checksum list for normalized download names. Windows and Ubuntu ZIPs contain only the production executable, with license texts supplied as separate release attachments. macOS package content remains the notarized version, including the complete application and signature tickets.

公开发行基线。提供订阅与兼容接口切换、批量或单条本地会话接力、只切配置、本机凭据保护和中断恢复。此处记录当前公开版本，不推断此前私有版本的逐项变更。

Public distribution baseline: subscription/compatible-endpoint switching, batch or individual local-session relay, configuration-only switching, local credential protection, and interrupted-switch recovery. This records the current public version without inferring changes from earlier private builds.

macOS 国内版和海外版构建已完成 Developer ID 签名和 Apple 公证。应用与 DMG 已附加公证票据，ZIP 同步包含附加票据后的应用。签名、Gatekeeper 和安装包完整性验证已通过，最低系统版本仍待对应系统实机验证。

Both macOS editions have completed Developer ID signing and Apple notarization. The apps and DMGs include stapled notarization tickets, and ZIP packages contain the apps with their tickets attached. Signature, Gatekeeper, and package integrity checks have passed. Minimum OS versions still require testing on the corresponding systems.

平台安装包以发行版实际附件为准。各平台使用及验证限制见[中文使用指南](docs/USER_GUIDE.zh-CN.md)和 [English guide](docs/USER_GUIDE.en.md)。

Available platforms depend on the actual release assets. See the user guides for installation and validation limits.
