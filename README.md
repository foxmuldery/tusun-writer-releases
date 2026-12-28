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
| **macOS 公证版** | `v0.8.7` (Build 19) | [`appcast.xml`](./appcast.xml) / [`latest.json`](./latest.json) | Apple 公证 + Sparkle 2 EdDSA<br>`1fc9f104c31a192ad0e5ea0cc26ea1a8c3afee199fe9c91d3f4a38aa8ffed5e4` |
| **Windows 安装版（x64）** | `v0.8.7` (Build 24) | [`latest-win.json`](./latest-win.json)（北京 TOS 主源 / 官网备用源） | HTTPS 白名单 + SHA-256<br>`e41c0f7baf9c0fc1bc6a29fa4ee4ded667c223a5f7630353b478f589fb13aeb1` |
| **iOS / iPadOS** | `v1.0.1` | App Store 官方审核分发 | [App Store](https://apps.apple.com/app/id6841892290)（100% 离线零网络请求） |
| **Android 官网版（APK）** | `v1.0.1` (Build 5) | [`latest-android.json`](./latest-android.json) + [`.sig`](./latest-android.json.sig) | ECDSA P-256 验签 + 证书指纹<br>`31f86abcfbf4ab80049e12c5b6241ea3e200ff805c4c114429bcd73087216be1` |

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


## 2026-12-28 更新日志

- **macOS 0.8.7（19）** 导出前会提醒你检查可能随正文交付的行内 // 备注。笔记模式的预览与导出内容保持一致。PDF 分页时尽量把角色名、语气提示和首行对白放在同一页。Word 导出减少角色名和语气提示被拆页的情况。
- **Android 1.0.1（5）** 重新打开文稿时记住光标和滚动位置，长剧本跳场更准确。编辑外部文稿会保留本机恢复副本，保存前后核对原件。导出前提醒检查行内 // 备注，改善 PDF 长段落和对白分页。口述需要 Android 12 或更高版本及可用的设备端识别服务，否则请使用键盘。
- **Windows 0.8.7（24）** 保存前检查原件是否已被其他程序修改，写入后再次核对。导出时避免覆盖原稿，并提醒检查行内 // 备注。PDF 和 Word 导出减少角色名或语气提示在段落中间跨页的情况。
