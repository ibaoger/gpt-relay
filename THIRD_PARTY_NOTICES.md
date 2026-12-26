# 第三方软件声明 / Third-party notices

GPTRelay（GPT中转接力）的发行文件使用下列第三方组件。各组件的版权及许可由相应权利人保留。第三方许可证只适用于对应组件，不表示 GPTRelay 的专有源码已开放或获得第三方许可授权。

GPTRelay distribution files use the components below. Their respective owners retain their copyrights and license rights. These licenses apply to the corresponding third-party components; they do not license or disclose GPTRelay's proprietary source code.

| 组件 / Component | 用途 / Use | 随附许可 / Included license |
| --- | --- | --- |
| Go runtime and standard library | 各平台运行时 / Runtime on all platforms | [BSD-style license](licenses/Go-LICENSE.txt), [patent grant](licenses/Go-PATENTS.txt) |
| [BurntSushi/toml](https://github.com/BurntSushi/toml), v0.4.1 | 配置文件处理 / Configuration parsing | [MIT](licenses/BurntSushi-toml-LICENSE.txt) |
| [andlabs/ui](https://github.com/andlabs/ui) / [libui](https://github.com/andlabs/libui) | 平台 GUI 依赖；实际链接因平台而异 / Platform GUI dependencies; linkage varies by platform | [Supplied MIT license](licenses/andlabs-ui-libui-LICENSE.txt) |
| GCC runtime libraries, including libgcc / libstdc++ | Windows 静态运行库 / Windows static runtime support | [GPLv3](licenses/GCC-GPL-3.0.txt) with the [GCC Runtime Library Exception 3.1](licenses/GCC-RUNTIME-EXCEPTION.txt) |
| MinGW-w64 runtime | Windows 运行库 / Windows runtime support | [Full runtime notices](licenses/MinGW-w64-runtime-NOTICES.txt); referenced [LGPL 2.1](licenses/LGPL-2.1.txt) |
| winpthreads | Windows 工具链运行库告知 / Windows toolchain runtime notices | [MIT/BSD-style notices](licenses/winpthreads-NOTICES.txt) |

Windows 的 GCC 运行库使用随工具链提供的运行库例外；GPTRelay 本身的使用条件见仓库中的使用许可。仓库 `licenses/` 保留许可证全文和原始版权声明。Windows、Ubuntu 每个安装 ZIP 的 `GPTRelay/` 目录下只包含一个正式运行程序。发行版随附无扩展名的 `LICENSE` 和 `THIRD_PARTY_LICENSES` 独立附件，分别提供软件使用授权及本声明和全部第三方许可全文，请下载并随程序一并保留。macOS 国内版与海外版 Universal 安装包均已签名、公证，其内部许可保持原样；最低系统版本仍待实机验证。

The Windows GCC runtime libraries are accompanied by the toolchain's Runtime Library Exception. GPTRelay's own terms are stated separately in this repository. The repository's `licenses/` directory retains the complete license texts and original copyright notices. Each Windows and Ubuntu installer ZIP has a `GPTRelay/` directory containing only one production executable. The accompanying standalone `LICENSE` and `THIRD_PARTY_LICENSES` release attachments provide the software's usage terms and this notice with all third-party license texts, respectively. Both filenames have no extension; download and retain both attachments with the software. The macOS Universal editions are signed and notarized, and their internal licenses remain unchanged; minimum target OS versions still need runtime verification.

GTK、Secret Service / 系统密钥环、Windows 系统库及 macOS 系统框架由操作系统提供或由用户另行安装，不包含在此软件的发行包中；这些组件按各自的条款提供。此软件与 OpenAI、GitHub、Gitee 或上述第三方项目没有由本声明产生的隶属或背书关系。

GTK, Secret Service / system keyrings, Windows system libraries, and macOS system frameworks are supplied by the operating system or installed separately by the user; they are not bundled in these release packages. They remain subject to their own terms. This notice does not imply affiliation with or endorsement by OpenAI, GitHub, Gitee, or the third-party projects listed above.
