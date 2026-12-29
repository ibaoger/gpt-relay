# GPT中转接力 · GPTRelay

**联系作者**　QQ 3518756208 · [Telegram @PiliPala1688](https://t.me/PiliPala1688)

[English](README.en.md) · [使用指南](docs/USER_GUIDE.zh-CN.md) · [常见问题](docs/FAQ.zh-CN.md) · [问题反馈](SUPPORT.md)

在 ChatGPT 桌面端的本地 Codex 功能、Codex CLI 的订阅登录与多个中转接口之间切换，并为兼容的本地会话接续可读上下文。

**软件完全免费。** 本仓库提供软件说明、截图、发行包和问题反馈，不提供软件源码。ChatGPT 订阅、API 调用及第三方服务的费用另计。GPTRelay 是独立工具，不是 OpenAI 官方产品。

## 功能

- 保存多个接口，切换订阅登录与接口登录；可使用自己的密钥。
- 按需扫描并接力兼容的本地会话，支持批量、单条及只切换配置。
- 在支持的日志中保留可读历史、工具结果和部分内嵌图片，支持兼容的主会话与子代理。
- 在本机保护保存的接口凭据，改写会话前创建备份，并检查未完成切换以便恢复。
- 切换后在“恢复 / 确认可用…”中确认收到完整回复的客户端，日后可按需恢复上次已确认的配置与认证。

软件不附送账号、订阅或 API 额度。

## v1.1.5 界面变化

- 国内版首次默认中文，海外版首次默认 English。在主界面左下角点 **English** 或 **中文** 即可切换，正常模式会记住选择。
- 首次启动为第 0 天。第 0–9 天隐藏固定的欧迈平台条目，满 10 天（240 小时）后自动显示。选择订阅账号，或通过“新增接口”添加和管理自己的接口。
- 右下角“项目仓库”的两个图标分别通过默认浏览器打开 [GitHub](https://github.com/ibaoger/gpt-relay) 和 [Gitee](https://gitee.com/ibaoger/gpt-relay)。联系方式见本页顶部。

## v1.1.5 安装包

目前仅在本地准备 Windows 和 Ubuntu 安装包，尚未上传。公开下载请以 [GitHub 发行版](https://github.com/ibaoger/gpt-relay/releases) 或 [Gitee 发行版](https://gitee.com/ibaoger/gpt-relay/releases) 的实际附件为准。

两版功能相同，文件名与默认界面语言不同。请完整解压 ZIP，进入 `GPTRelay/` 目录运行。仓库自动生成的 “Source code” 压缩包只包含公开资料。

| 平台 | 国内版文件 | 海外版文件 |
| --- | --- | --- |
| Windows x64 | `GPT中转接力-Windows-x64.zip` | `GPTRelay-Windows-x64.zip` |
| Ubuntu x64 | `GPT中转接力-Ubuntu-x64.zip` | `GPTRelay-Ubuntu-x64.zip` |

每个 ZIP 的 `GPTRelay/` 目录下只有两个文件，即一个主程序和无扩展名的 `LICENSE`。第三方声明与许可全文由独立附件 `THIRD_PARTY_LICENSES` 提供，请随程序保留。

国内版主程序为 `GPT中转接力.exe`／`GPT中转接力`，海外版为 `GPTRelay.exe`／`GPTRelay`。切换、会话接力、恢复和演示均内置。主界面无法打开时，对同一个程序使用 `--recovery`，详见[恢复说明](docs/USER_GUIDE.zh-CN.md#切换中断与恢复)。

<!-- MACOS_STATUS_START -->
macOS v1.1.4 的签名与公证记录仅适用于原版本。当前没有 v1.1.5 的 macOS 安装包。
<!-- MACOS_STATUS_END -->

Windows 系统目标为 Windows 10 及以上 x64。Ubuntu 需要 GTK 3、libsecret-tools 和已解锁的系统密钥环。macOS 为 Intel 与 Apple Silicon 通用应用，构建目标分别为 macOS 10.12 和 11.0，最低版本仍待对应系统实机验证。安装步骤和限制见[使用指南](docs/USER_GUIDE.zh-CN.md#下载安装)。

校验清单  `SHA256SUMS.txt`，按本地及 Gitee 的原文件名校验。GitHub 可能规范化中文下载文件名，附件标签会显示完整中文名称；从 GitHub 下载时使用 `SHA256SUMS-GITHUB.txt`，具体名称映射见发行说明。

## 快速开始

1. 打开软件，核对当前配置，选择订阅账号或新增接口并填写自己的密钥。
2. 等所有相关任务结束，退出共用配置目录的 ChatGPT 桌面端和 Codex CLI。
3. 点击“应用切换”，核对目标。v1.1.5 默认只切换配置；需要接力时主动勾选批量或选择单条会话，核对外发范围后确认。
4. 切换完成先显示“待验证”。重新打开客户端，收到完整回复后，在“恢复 / 确认可用…”中按客户端明确确认，才会建立已确认可用点。切回订阅时可能需重新登录。

只使用已登录的 ChatGPT 桌面端时，无需为本工具额外安装 Codex CLI。详细操作见[中文使用指南](docs/USER_GUIDE.zh-CN.md)。

## 界面参考

![v1.1.5 中文界面，Ubuntu 演示模式](assets/screenshots/ubuntu-zh-CN.png)

[Windows 历史截图](assets/screenshots/windows.png) · [macOS 历史截图](assets/screenshots/macos.png)。旧截图中的联系方式已移至本页顶部，固定条目从第 10 天开始显示，当前操作见[使用指南](docs/USER_GUIDE.zh-CN.md#第一次使用)。

## 使用范围与数据

接力针对结构兼容且任务已结束的本地 `openai` 会话，不包含普通网页聊天、归档或仅存云端的聊天，不迁移账号权限。最近回答、失败轮消息和仅存于加密状态的信息不保证延续。本地接力通过也不保证目标服务支持全部请求或客户端功能。

底部的“不联网 · 零风险 · GPT套餐和中转站之间无缝继续会话”是产品标语。切换会修改本地文件，请先退出相关客户端并核对接力范围。点击“项目仓库”会打开外部网页。

软件在本机处理配置与会话，不调用模型、不代理请求、不监听端口，没有统计上报、联网检测或自动更新。重新打开客户端续聊时，所选服务可能收到保留的历史、工具结果和图片。活动认证文件和会话备份仍可能是本机权限保护下的明文。详情见[隐私与本地数据](docs/PRIVACY.md)。

切换或恢复期间保持客户端关闭。遇到中断，先使用恢复入口检查未完成操作，不要直接删除 `switch.enc` 或 `restore.enc`。本地恢复不能解决网络、额度或账号有效性问题。更多边界与处理方法见[常见问题](docs/FAQ.zh-CN.md)。

## 反馈与许可

在 [GitHub Issues](https://github.com/ibaoger/gpt-relay/issues) 或 [Gitee Issues](https://gitee.com/ibaoger/gpt-relay/issues) 提问、报告问题或提出功能与文档建议。请先搜索已有问题，附版本、环境和脱敏复现信息；不要上传密钥、令牌、原始认证、完整会话、备份或恢复文件。同一问题在另一平台已有报告时，请附原链接。

软件按[闭源免费使用许可](LICENSE)提供，允许个人和商业场景免费下载安装运行。第三方组件按各自许可提供，见[第三方声明](THIRD_PARTY_NOTICES.md)。分享时可以直接转发官方发行版链接。
