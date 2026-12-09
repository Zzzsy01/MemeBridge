# MemeBridge Privacy Policy

English（[简体中文](privacy.md)）

Last updated: 2026-10-18

---

### Overview

MemeBridge is a local-first sticker/meme manager that runs entirely on your device. The developer operates **no server that collects user data**; there is no account system, no analytics, no telemetry, and no crash reporting. All user data (config, database, images, thumbnails, index) is stored **only on your own device**; sensitive fields such as cloud-sync passwords are encrypted at rest (AES/Fernet).

### Network connections

MemeBridge contacts GitHub and configured mirrors for updates. Cloud sync sends files directly to your FTP, S3, R2 or WebDAV server. Mobile QQ import can download ADB from googledownloads.cn, QQNT import can query uapis.cn for an account nickname, and contributor avatars are retrieved from contributor.starsfire.top. LAN and USB transfer data between your own devices.

### Clipboard and local files

MemeBridge accesses the clipboard for image import and copying, and reads user-selected files or supported local image caches.

### Plugins

Third-party plugins are user-installed; their behavior is the responsibility of their authors. Install only plugins you trust.

### Children

This application is not directed to children under 13 and collects no personal information.

### Contact

[Issues · Zzzsy01/MemeBridge](https://github.com/Zzzsy01/MemeBridge/issues)
