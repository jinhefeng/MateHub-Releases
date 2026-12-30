# MateHub · macOS & Windows

[官网 / Website](https://matehub.dev/) · [官网版本更新 / Official update list](https://matehub.dev/releases/) · [图文新手教程与版本说明 / Guides and release notes](docs/README.md) · [最新版 / Latest release](https://github.com/jinhefeng/MateHub-Releases/releases/latest) · [全部版本 / All releases](https://github.com/jinhefeng/MateHub-Releases/releases)

MateHub 是把你、你的 Mate 和自己创建的 AI 助手连接起来的桌面协作应用。这个公开仓库仅用于分发经过验收的安装包、公开图文教程和版本说明，不提供私有业务源码或 Server 安装包。

MateHub connects people, their personal Mate, and AI agents in a collaborative desktop workspace. This public repository distributes verified desktop packages, illustrated guides and release notes only. It does not distribute private source code or Server packages.

[插件下载 / Plugins](https://matehub.dev/plugins/) · [开发工具包 / SDK](https://matehub.dev/sdk/)

## 下载 / Download

| 平台 / Platform | 安装包 / Installer | 校验 / Checksum |
| --- | --- | --- |
| Mac Apple silicon · macOS 13+ · v1.7.0 | [macOS arm64 ZIP](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.7.0/MateHub-macOS-arm64.zip) | [SHA256SUMS](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.7.0/SHA256SUMS) |
| Windows 10/11 x64 · [v1.4.0](https://github.com/jinhefeng/MateHub-Releases/releases/tag/v1.4.0) | [Windows x64 ZIP](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-Windows-x64.zip) | [SHA256SUMS-Windows](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/SHA256SUMS-Windows) |

## 如何安装

1. 使用上述链接下载适合电脑的平台安装包，并核对同版 SHA-256。Mac 可运行 `shasum -a 256 MateHub-macOS-arm64.zip`，Windows PowerShell 可运行 `Get-FileHash MateHub-Windows-x64.zip -Algorithm SHA256`。
2. Mac：完整解压，将 MateHub.app 拖到「应用程序」。
3. Windows：完整解压目录，双击 MateHub.exe；不要单独取出 EXE。
4. Windows 请查看上表中的 v1.4.0。Mac 请查看[最新版发布说明](https://github.com/jinhefeng/MateHub-Releases/releases/latest)中的签名、公证、系统要求和已知限制。不要关闭系统安全保护。

## Installation

1. Download the right installer and verify the matching SHA-256. On macOS run `shasum -a 256 MateHub-macOS-arm64.zip`; on Windows PowerShell run `Get-FileHash MateHub-Windows-x64.zip -Algorithm SHA256`.
2. Mac: fully extract the ZIP, drag MateHub.app into Applications.
3. Windows: fully extract the directory and double-click MateHub.exe; keep its surrounding files.
4. See v1.4.0 above for Windows or the latest release notes for Mac. Check signing, notarization, system requirements and known limitations. Do not turn off system security.

## 新手教程与历史版本 / Guides and historical releases

打开[图文教程和版本说明索引](docs/README.md)，选择对应版本，按实际界面一步一步操作。旧版本资料及图像保留。当前官网教程入口：[matehub.dev/guide/](https://matehub.dev/guide/)。

Open the [illustrated documentation index](docs/README.md), select your version and follow the step-by-step instructions. Historical documentation and screenshots are preserved.

GitHub 自动生成的 **Source code** ZIP 仅包含公开说明、教程及配图（历史版本可能仅含 README），不含私有业务源码。 GitHub's **Source code** archives contain public documentation and screenshots only (older releases may contain only the README).
