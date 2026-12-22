# 兔狲轻写（TusunWriter）公开版本发布与合规仓库

官方网站：<https://writer.bianjuziyuan.com/>  
隐私声明：<https://writer.bianjuziyuan.com/privacy.html>  
版权与开源合规：<https://writer.bianjuziyuan.com/legal.html>

> **无内购 · 免注册 · 无上传 · 无广告 · 永久免费**  
> 本仓库承载《兔狲轻写》静态官网与公开只读更新清单（macOS Sparkle / Windows 备用源 / Android 签名清单）。软件源码为闭源私有项目，所有对外分发的安装包均提供完整性哈希或签名校验。

---

## 一、当前正式版本与校验信息

| 平台 | 版本 | 更新清单 | 校验方式与 SHA-256 |
| --- | --- | --- | --- |
| **macOS 公证版** | `v0.8.6` (Build 18) | [`appcast.xml`](./appcast.xml) / [`latest.json`](./latest.json) | Apple 公证 + Sparkle 2 EdDSA<br>`9aa72490afb96a305a3f6c44e27b06d4976cee06d4a36f34dd416786c73ee9a8` |
| **Windows 安装版（x64）** | `v0.8.6` (Build 23) | [`latest-win.json`](./latest-win.json)（北京 TOS 主源 / 官网备用源） | HTTPS 白名单 + SHA-256<br>`17acf1277f69de29b181f1442459048847a6b18d65c1a4376cfe6278da220295` |
| **iOS / iPadOS** | `v1.0.1` | App Store 官方审核分发 | [App Store](https://apps.apple.com/app/id6841892290)（100% 离线零网络请求） |
| **Android 官网版（APK）** | `v1.0.0` (Build 4) | [`latest-android.json`](./latest-android.json) + [`.sig`](./latest-android.json.sig) | ECDSA P-256 验签 + 证书指纹<br>`24be2098efaccecf3e48def5c4a64de82548ae0063113270a9cad780e505b3af` |

---

## 二、版权、字体与开源合规摘要

- **版权归属**：© 2026 兔狲轻写团队（Foxlaoy Lab），保留所有权利。用户使用本软件创作的全部剧本、大纲与笔记，著作权 **100% 归用户本人所有**。
- **零商业字体捆绑**：全平台不内置、不再分发任何第三方商业字体，全部调用操作系统预装字体。
- **第三方开源组件致谢**：
  - **macOS**：Sparkle (MIT)、WhisperKit (MIT)、swift-transformers / swift-jinja / swift-argument-parser / swift-collections / swift-crypto / swift-asn1 (Apache 2.0)、yyjson (MIT)、OpenAI Whisper 模型 (MIT，按需本地下载)
  - **Windows**：Electron (MIT)、CodeMirror 6 (MIT)、Lucide Icons (ISC)、whisper.cpp (MIT，可选)、OpenAI Whisper 模型 (MIT，按需本地下载)
  - **iOS / iPadOS**：纯 Swift 与 Apple 原生框架，零第三方商业/广告/统计 SDK
  - **Android**：Kotlin Standard Library / AndroidX / Jetpack Compose & Material 3 / Material Icons (Apache 2.0)

- **设计灵感与开源社区致谢**：《兔狲轻写》全部代码与排版引擎均为独立构建，不包含下列项目源码；在极简纸墨美学与纯本地 Markdown 写作理念上，深受开源项目 [妙言（MiaoYan）](https://github.com/tw93/MiaoYan) 等优秀写作工具启发，特此致谢。

完整许可声明请参阅 [legal.html](https://writer.bianjuziyuan.com/legal.html)。

---

## 三、意见反馈与联系

- **反馈邮箱**：`foxlaoylab@gmail.com`（遇到导出或异常问题时，可附带应用内导出的脱敏诊断日志；日志不含剧本正文或文件名）
- **问题追踪与功能建议**：[GitHub Issues](https://github.com/foxmuldery/tusun-writer-releases/issues)
- **更新日志频道**：[Telegram `t.me/foxlaoytool`](https://t.me/foxlaoytool)
