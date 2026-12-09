# 上游基线

桌面采用 [OhMyMeme dev](https://github.com/OhMyMeme/OhMyMeme/tree/5abe8bbfacbdbd5cf135c6d5113a912bd03cfaa7) 的 `5abe8bbfacbdbd5cf135c6d5113a912bd03cfaa7`，包含 macOS 原生剪贴板和热键用例修复。最新稳定版 [0.7.2](https://github.com/OhMyMeme/OhMyMeme/releases/tag/0.7.2) 与 main 对应 `831d6fa863dc4eef14dedbd4b98afff774468c86`。

已检查上游 #103（macOS 快捷键）、#116（macOS 剪贴板）及 #77（安全软件误报）。原项目前端经 `npm ci`、`npm run build` 构建成功。未修改版的首轮 Windows Python 依赖安装在下载 botocore 时遇到网络超时及文件锁。

Android 与三个参考项目的版本、维护及许可证记录见 [Android 上游记录](https://github.com/Zzzsy01/MemeBridge-Android/blob/main/docs/UPSTREAM.md)。
