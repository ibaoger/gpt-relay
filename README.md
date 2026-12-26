# GPT中转接力 · GPTRelay

[English](README.en.md) · [使用指南](docs/USER_GUIDE.zh-CN.md) · [常见问题](docs/FAQ.zh-CN.md) · [问题反馈](SUPPORT.md)

在 ChatGPT 桌面端的本地 Codex 功能、Codex CLI 的订阅登录与多个中转接口之间切换，并为兼容的本地会话接续可读上下文。

**软件完全免费。** 本仓库提供软件说明、截图、发行包和问题反馈，不提供软件源码。ChatGPT 订阅、API 调用及第三方服务的费用另计。GPTRelay 是独立工具，不是 OpenAI 官方产品。

## 功能

- 保存多个接口，切换订阅登录与接口登录；可使用自己的密钥。
- 默认批量扫描可接力的本地会话，也可只切换配置，或预览后接力一条会话。
- 在支持的日志中保留可读历史、工具结果和部分内嵌图片，支持兼容的主会话与子代理。
- 在本机保护保存的接口凭据，改写会话前创建备份，并检查未完成切换以便恢复。

软件不附送账号、订阅或 API 额度。

固定“欧迈平台”接口为 `https://api-cdn.omymodel.com/v1`。条目上的访问图标通过系统默认浏览器打开 [欧迈平台官网](https://api-cdn.omymodel.com)，不会切换接口。旧地址升级及凭据保留规则见[使用指南](docs/USER_GUIDE.zh-CN.md#第一次使用)。

## 下载 V1.1.4

[GitHub 发行版](https://github.com/ibaoger/gpt-relay/releases/tag/v1.1.4) · [Gitee 发行版](https://gitee.com/ibaoger/gpt-relay/releases/tag/v1.1.4)

从发行版附件下载对应文件，完整解压 ZIP 后运行。国内版与海外版功能相同，应用和文件名称不同。仓库页面自动生成的“Source code”压缩包只是这些公开资料，不是软件源码，也不是安装包。

| 平台 | 国内版文件 | 海外版文件 |
| --- | --- | --- |
| Windows x64 | `GPT中转接力-Windows-x64.zip` | `gptrelay-windows-x64.zip` |
| Ubuntu x64 | `GPT中转接力-Ubuntu-x64.zip` | `gptrelay-ubuntu-x64.zip` |
| macOS Universal（状态见下文） | `GPT中转接力-macos-universal.dmg` | `gptrelay-macos-universal.dmg` |

国内版发行文件和包内程序均保留中文名称。Windows、Ubuntu ZIP 只含正式程序，macOS ZIP 只含完整 `.app`。使用说明在仓库中维护；请同时保留发行版提供的 `LICENSE.txt` 和 `THIRD_PARTY_LICENSES.txt`。

<!-- MACOS_STATUS_START -->
macOS 国内版和海外版构建均已完成 Developer ID 签名和 Apple 公证。应用与 DMG 已附加公证票据，并通过 Gatekeeper 验证，ZIP 内含已附加票据的应用。可下载文件以各平台发行版的实际附件为准。
<!-- MACOS_STATUS_END -->

Windows 系统目标为 Windows 10 及以上 x64。Ubuntu 需要 GTK 3、libsecret-tools 和已解锁的系统密钥环。macOS 为 Intel 与 Apple Silicon 通用应用，构建目标分别为 macOS 10.12 和 11.0，最低版本仍待对应系统实机验证。安装步骤和限制见[使用指南](docs/USER_GUIDE.zh-CN.md#下载安装)。

发行版随附 `SHA256SUMS.txt`，按本地及 Gitee 的原文件名校验。GitHub 可能规范化中文下载文件名，附件标签会显示完整中文名称；从 GitHub 下载时使用 `SHA256SUMS-GITHUB.txt`，具体名称映射见发行说明。macOS 也提供同一基础名称的 `.zip` 格式；已公证应用内的资料保留构建时快照，最新说明与截图以本仓库为准。

## 快速开始

1. 打开软件，核对当前配置，填写目标接口密钥或选择订阅登录。
2. 等所有相关任务结束，退出共用配置目录的 ChatGPT 桌面端和 Codex CLI。
3. 点击“应用切换”，核对目标与会话清单。保留默认批量接力，或取消勾选后选择单条会话／仅切换配置。
4. 确认完成后重新打开客户端，在原会话继续。切回订阅时，可能需要在客户端重新登录。

只使用已登录的 ChatGPT 桌面端时，无需为本工具额外安装 Codex CLI。详细操作见[中文使用指南](docs/USER_GUIDE.zh-CN.md)。

## 运行截图

### Windows

![GPT中转接力 Windows 运行界面](assets/screenshots/windows.png)

### macOS

![GPT中转接力 macOS 运行界面](assets/screenshots/macos.png)

## 使用范围与数据

接力针对结构兼容且任务已结束的本地 `openai` 会话，不包含普通网页聊天、归档或仅存云端的聊天，不迁移账号权限。最近回答、失败轮消息和仅存于加密状态的信息不保证延续。本地接力通过也不保证目标服务支持全部请求或客户端功能。

软件在本机处理配置与会话，不调用模型、不代理请求、不监听端口，没有统计上报、联网检测或自动更新。重新打开客户端续聊时，所选服务可能收到保留的历史、工具结果和图片。活动认证文件和会话备份仍可能是本机权限保护下的明文。详情见[隐私与本地数据](docs/PRIVACY.md)。

切换或恢复期间保持客户端关闭。遇到中断，先重新打开软件检查恢复，不要直接删除 `switch.enc`。界面中的“零风险”属于展示文案，不构成账号、服务或数据风险保证。更多边界与处理方法见[常见问题](docs/FAQ.zh-CN.md)。

## 反馈与许可

在 [GitHub Issues](https://github.com/ibaoger/gpt-relay/issues) 或 [Gitee Issues](https://gitee.com/ibaoger/gpt-relay/issues) 提问、报告问题或提出功能与文档建议。请先搜索已有问题，附版本、环境和脱敏复现信息；不要上传密钥、令牌、原始认证、完整会话、备份或恢复文件。同一问题在另一平台已有报告时，请附原链接。

软件按[闭源免费使用许可](LICENSE.txt)提供，允许个人和商业场景免费下载安装运行。第三方组件按各自许可提供，见[第三方声明](THIRD_PARTY_NOTICES.md)。分享时可以直接转发官方发行版链接。
