# MemeBridge

MemeBridge 是 [OhMyMeme](https://github.com/OhMyMeme/OhMyMeme) 的非官方开源衍生项目。它把分散在 QQ、微信、抖音和小黑盒里的图片与动图整理到本地库，支持收藏、分组、标签、搜索、最近使用和批量整理。桌面端优先交付 Windows，保留 Linux 和 macOS 的构建入口。

## 下载与使用

从 [GitHub Releases](https://github.com/Zzzsy01/MemeBridge/releases) 下载 Windows 便携版。解压完整目录后运行 `MemeBridge.exe`。首次运行按界面提示选择存储位置和快捷键，Windows 使用 WebView2。安卓 APK 见 [MemeBridge Android](https://github.com/Zzzsy01/MemeBridge-Android/releases)。

将图片拖入主窗口，也可通过「导入」选文件或目录。目标客户端提供另存为时，可直接导入保存的 PNG、JPEG、GIF 或 WebP。按设置中的全局快捷键呼出面板并搜索，点击表情后在目标窗口手动粘贴或确认发送。需要保留动画时，右键可复制原图、导出原文件，Windows 也可把原文件拖入支持文件拖放的目标。

同网段可在桌面端设置开启局域网互联，然后由手机扫码连接。USB 与 FTP、S3、R2、WebDAV 同步也可在设置中配置。迁移原版数据前，先通过上游应用导出 ZIP，并在 MemeBridge 空库恢复后核对原文件和索引。

[四平台兼容性与验收](docs/COMPATIBILITY.md) · [架构](docs/ARCHITECTURE.md) · [路线图](docs/ROADMAP.md)

## 源码构建

推荐 Python 3.12、Node.js 24 和 Git。在虚拟环境执行 `python -m pip install -r requirements.txt`，随后运行 `npm ci`、`npm run build`、`python -m src`。Windows 打包与 FFmpeg 说明见 [贡献指南](CONTRIBUTING.md)。Linux/macOS 可从 GitHub Actions 手动触发打包。

抖音与小黑盒的评论区图片取决于客户端是否提供图片分享或另存入口，微信自定义收藏表情没有通用导出入口。目标应用对 GIF/WebP、系统分享和拖放的接收能力需要实测。

保留上游作者和贡献者的版权、[GPL-3.0](LICENSE) 与提交历史。
