# EhViewer-Apple

用 SwiftUI 重写的 [E-Hentai](https://e-hentai.org) / [ExHentai](https://exhentai.org) 画廊客户端，支持 iPhone、iPad 和 Mac。

功能与交互对齐 Android 端的 [EhViewer_CN_SXJ](https://github.com/xiaojieonly/Ehviewer_CN_SXJ)，网络层、解析器、下载引擎均为对照其实现重写，而非套壳。

## 从这里开始

| | |
|---|---|
| **[安装与签名](Installation)** | 怎么装到 iPhone / iPad / Mac，含签名工具直达链接与常见卡点 |
| **[路线图](Roadmap)** | 在做什么、不会做什么 |
| **[架构说明](Architecture)** | 代码怎么组织的，想改代码先看这个 |

**➡️ [下载最新版](https://github.com/felixchaos/EhViewer-Apple/releases/latest)**

## 几件先说清楚的事

- **没有 TestFlight，也不会上架 App Store。** 内容形态不符合审核指南，不要等邀请。
- **不收集设备 UDID。** iOS 端用你自己的 Apple ID 自签安装，设备信息不经过任何第三方。
- **当前界面是过渡性的。** 未来会重做，见[路线图](Roadmap)。
- **只从 [Releases](https://github.com/felixchaos/EhViewer-Apple/releases/latest) 下载。** 第三方转发的重签版本无法验证来源。

## 系统要求

| 平台 | 版本 |
|------|------|
| iOS / iPadOS | 26.2+ |
| macOS | 26+ |

要求较高是因为代码大量使用 Swift 6 严格并发与 iOS 26 的 SwiftUI API。降低最低版本需要成规模重写，没有计划。

## 反馈

- **Bug 与功能建议** → [Issues](https://github.com/felixchaos/EhViewer-Apple/issues)，请附设备型号、系统版本、复现步骤；网络问题请说明代理方式
- **安全问题** → 不要开公开 issue，走[私密漏洞报告](https://github.com/felixchaos/EhViewer-Apple/security/advisories/new)，详见[安全策略](https://github.com/felixchaos/EhViewer-Apple/blob/main/SECURITY.md)
