# 安装与签名

## 先下载安装包

**➡️ [前往 Releases 下载最新版](https://github.com/felixchaos/EhViewer-Apple/releases/latest)**

| 平台 | 文件 | 系统要求 |
|------|------|----------|
| macOS | `EhViewer-Apple-x.y.z.dmg` | macOS 26+ |
| iPhone / iPad | `EhViewer-x.y.z.ipa` | iOS / iPadOS 26.2+ |

iPhone 和 iPad 用的是同一个通用包，不需要区分。

---

## macOS

双击 `.dmg` 挂载，把 App 拖进「应用程序」，完成。

安装包已用 Developer ID 签名并通过 Apple 公证，公证票据已植入安装包内，**断网也能正常安装**，不会出现「无法打开，因为无法验证开发者」。如果你遇到了这个提示，说明下载来源不是本仓库的 Releases 页面。

想自行验证：

```bash
spctl --assess -vv --type open --context context:primary-signature EhViewer-Apple-1.3.1.dmg
```

应输出 `accepted` 与 `source=Notarized Developer ID`。

---

## iPhone / iPad

**本项目不收集设备 UDID。** 签名在你自己的电脑上完成，用你自己的 Apple ID——设备信息不经过任何第三方。

### 准备一个 Apple ID

**➡️ [创建 Apple ID](https://account.apple.com/account)**

强烈建议**单独注册一个**用于签名，不要用你的主力账号。签名工具需要你的账号密码来向 Apple 申请开发证书。

如果这个 Apple ID 开启了双重认证（新账号默认开启），你**不能直接填登录密码**，需要生成一个专用密码：

**➡️ [生成 App 专用密码](https://account.apple.com/account/manage)** → 登录后找到「App 专用密码」→ 生成 → 记下形如 `xxxx-xxxx-xxxx-xxxx` 的字符串，**只显示一次**。

在签名工具里填这个专用密码，不是你的登录密码。这是最常见的卡点。

### 选一个签名工具

| 工具 | 下载 | 适合 |
|------|------|------|
| **Sideloadly** | **➡️ [sideloadly.io](https://sideloadly.io)** | 最简单。Windows / macOS 都有，接数据线一次搞定 |
| **AltStore Classic** | **➡️ [altstore.io](https://altstore.io)** | 装完可在设备上自助续签，不必每周接电脑 |
| **SideStore** | **➡️ [sidestore.io](https://sidestore.io)** | AltStore 的分支，续签不依赖电脑常驻 |

新手建议先用 Sideloadly——步骤最少，出问题也最容易判断。

### Sideloadly 步骤

1. 电脑上装好 [iTunes](https://www.apple.com/itunes/download/)（Windows 需要，macOS 不需要）
2. 装 [Sideloadly](https://sideloadly.io)
3. 数据线连接设备，设备上点「信任此电脑」
4. 把下载好的 `.ipa` 拖进 Sideloadly 窗口
5. 填 Apple ID 和上一步生成的专用密码
6. 点 **Start**，等待完成
7. 设备上：**设置 → 通用 → VPN 与设备管理** → 找到你的 Apple ID → **信任**

第 7 步不做的话，图标会装上但点开闪退。

### 有效期

| 账号类型 | 有效期 | 到期后 |
|----------|--------|--------|
| 免费 Apple ID | **7 天** | 重新签一次，App 数据不会丢 |
| 付费开发者账号（$99/年） | **1 年** | 同上 |

AltStore / SideStore 可以在设备上后台自动续签，装好之后基本不用管。

---

## 常见问题

### 重签会不会让功能残缺

不会。这是自签方案最常见的坑：免费 Apple ID 申请不到 App Group、推送、关联域名这类权限，签名工具会**直接剥离**它们，依赖这些权限的功能就此失效——很多 App 重签后设置丢失、扩展失灵都是这个原因。

本项目的 entitlements 只有 `application-identifier` 和 `team-identifier`，没有用到上述任何一项。下载进度的灵动岛显示走 ActivityKit，数据经 Live Activity 传递而非共享容器，重签后照常工作。

### 提示「无法安装」或「未受信任的开发者」

按顺序检查：

1. 系统版本是否 ≥ iOS 26.2（低于这个版本装上也会闪退）
2. 是否做了上面第 7 步的「信任」
3. 免费账号同时最多安装 3 个自签 App，超了要先删掉一个
4. 免费账号每 7 天有 App ID 配额，短时间反复重签多个 App 会撞上限，等配额恢复即可

### 提示 Apple ID 密码错误

多半是填了登录密码而不是 [App 专用密码](https://account.apple.com/account/manage)。

### 能不能不用电脑

第一次必须用电脑。装好 AltStore / SideStore 之后的续签可以在设备上完成。

### 我只有 Windows

没问题。Sideloadly 和 AltStore 都有 Windows 版本，签名全程在你的 Windows 电脑上完成。**只有从源码编译才需要 macOS。**

### 为什么不上架 App Store / TestFlight

内容形态不符合 App Store 审核指南，上架不可能通过。TestFlight 的外部测试同样需要 Beta 审核；内部测试虽然免审核，但测试者必须被加进开发者账号的团队成员（上限 100 人，且他们会获得账号后台访问权限），不适合公开分发。

### 安全提醒

请**只从本仓库的 [Releases 页面](https://github.com/felixchaos/EhViewer-Apple/releases/latest)下载**。

第三方转发的「已签名版本」无法验证来源——重签会完全剥离原始签名，你没有任何办法确认包里的代码没被改过。本项目登录状态由 E-Hentai 的会话 Cookie 承载，被篡改的客户端可以把它发到任何地方。
