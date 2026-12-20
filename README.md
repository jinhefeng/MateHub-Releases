# MateHub for macOS

[MateHub 官网](https://matehub.dev/) · [下载最新版 / Latest release](https://github.com/jinhefeng/MateHub-Releases/releases/latest) · [全部版本 / All releases](https://github.com/jinhefeng/MateHub-Releases/releases)

MateHub 是一款支持人与 AI 助手协作的 Mac 桌面应用。这个仓库仅用于分发安装包和版本说明。

## 下载与安装

1. 打开[版本列表](https://github.com/jinhefeng/MateHub-Releases/releases)，查看系统要求、签名和公证状态。
2. 在 **Assets** 下选择 `MateHub-…-macOS-arm64.zip`。此包适用于 Apple 芯片的 Mac。GitHub 自动生成的 **Source code** 压缩包只含仓库说明。
3. 可将 `SHA256SUMS` 与 ZIP 下载到同一目录，运行 `shasum -a 256 -c SHA256SUMS` 核对文件完整性。
4. 解压后将 `MateHub.app` 拖到「应用程序」。未获 Apple 公证的版本可能被 macOS 拦截，请留意版本说明。

## Download and install

Open [Releases](https://github.com/jinhefeng/MateHub-Releases/releases) and check the system requirements and signing status. For Apple silicon Macs, download the **MateHub** ZIP under **Assets**. The automatic **Source code** archives contain only the repository documentation.

To verify the download, save `SHA256SUMS` in the same folder as the ZIP and run `shasum -a 256 -c SHA256SUMS`. Extract the ZIP and move `MateHub.app` to Applications. macOS may block builds that have not been notarized by Apple.
