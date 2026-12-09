# 桌面架构

Python 管理托盘、全局热键与系统剪贴板，pywebview 承载 Vue 3 界面，由 Bottle 在回环地址提供静态资源。JsApi 管理导入和复制，SettingsApi 管理应用设置、备份与连接。

每个用户的数据仍使用 SQLite WAL、cache 和 thumbnails。MemeBridge 的配置与库位于 Windows 的 `%APPDATA%/MemeBridge` 和 `%LOCALAPPDATA%/MemeBridge`，macOS 和 Linux 沿用系统目录选择。导入按 SHA-256 去重，使用完整哈希命名缩略图。局域网握手、USB、云端 manifest 与备份继续复用上游协议。
