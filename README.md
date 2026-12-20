# MateHub for macOS

[MateHub 官网](https://matehub.dev/) · [下载最新版 / Download for Mac](https://github.com/jinhefeng/MateHub-Releases/releases/latest/download/MateHub-macOS-arm64.zip) · [版本说明 / Release notes](https://github.com/jinhefeng/MateHub-Releases/releases/latest) · [全部版本 / All releases](https://github.com/jinhefeng/MateHub-Releases/releases)

MateHub 是一款支持人与 AI 助手协作的 Mac 桌面应用。这个仓库仅用于分发安装包和版本说明。

## 下载与安装

1. [下载最新版 ZIP](https://github.com/jinhefeng/MateHub-Releases/releases/latest/download/MateHub-macOS-arm64.zip)，适用于搭载 Apple 芯片、运行 macOS 13 或更高版本的 Mac。
2. 在[版本说明](https://github.com/jinhefeng/MateHub-Releases/releases/latest)查看签名和公证状态。macOS 可能会阻止打开未经 Apple 公证的版本。
3. 解压 ZIP，将 `MateHub.app` 拖到「应用程序」。

要校验文件，请在下载目录运行 `shasum -a 256 MateHub-macOS-arm64.zip`，将输出的哈希值与同一版本的 `SHA256SUMS` 中的哈希值对比。0.26.40 的清单使用原文件名 `MateHub-0.26.40-96-macOS-arm64.zip`，两个 ZIP 的内容相同。

GitHub 自动生成的 **Source code** 压缩包只含仓库说明。

## Download and install

1. [Download the latest ZIP](https://github.com/jinhefeng/MateHub-Releases/releases/latest/download/MateHub-macOS-arm64.zip) for a Mac with Apple silicon running macOS 13 or later.
2. Check the [release notes](https://github.com/jinhefeng/MateHub-Releases/releases/latest) for signing and notarization details. macOS may block builds that Apple has not notarized.
3. Unzip the file and drag `MateHub.app` to Applications.

To verify the download, run `shasum -a 256 MateHub-macOS-arm64.zip` in the download folder. Compare the hash with the one in `SHA256SUMS` for the same release. For 0.26.40 the checksum lists the original filename, `MateHub-0.26.40-96-macOS-arm64.zip`. Both ZIP files are identical.

GitHub’s **Source code** archives contain only this README.
