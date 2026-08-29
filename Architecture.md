# 架构说明

App 层只放视图，业务逻辑全部下沉到 `Packages/` 下的本地 Swift Package。每个模块可独立编译和测试，改动的影响面因此容易界定。

```
EhViewer-Apple/
├── ehviewer apple/              # 主 App：SwiftUI 视图层
├── EhDownloadWidget/            # 下载进度的灵动岛 / 实时活动
├── Packages/
│   ├── EhCore/
│   │   ├── EhModels/            # 数据模型、URL 构建器
│   │   ├── EhDatabase/          # GRDB 持久化
│   │   └── EhSettings/          # 全局配置、标签数据库、uconfig 同步
│   ├── EhNetwork/
│   │   ├── EhAPI/               # 请求引擎，对照 Android EhEngine
│   │   ├── EhCookie/            # Cookie 管理
│   │   └── EhDNS/               # 内置 hosts、域名前置、DoH
│   ├── EhParser/                # HTML / JSON 解析器
│   ├── EhSpider/                # 图片抓取与本地存储
│   ├── EhDownload/              # 下载队列
│   └── EhUI/                    # 复用组件
└── ehviewer apple.xcodeproj/
```

## 几个关键约定

### 网络请求一律走 EhAPI

不要在视图或 ViewModel 里直接用 `URLSession` 请求 E-Hentai。`EhAPI` 承载了域名前置回退、自定义 hosts、DoH 和 Cookie 注入——绕过它的请求在被 DNS 污染的网络下会直接失败。

阅读器早期版本就踩过这个坑：页面请求用裸 `URLSession` 直连，导致部分网络环境下 TLS 握手失败而图片加载不出来。

### 解析器与网络层分离

`EhParser` 只做「HTML 字符串 → 模型」的纯转换，不发请求、不碰状态。这样解析规则可以用保存下来的页面直接跑测试，不依赖网络。

E-Hentai 的页面结构会变，解析器是最容易腐坏的部分，测试覆盖尤其重要。

### 并发模型

项目开启了 Swift 6 严格并发。`DownloadManager`、`SpriteSheetCache`、`EhDNS` 等都是 actor。

写涉及 actor 的代码时注意**重入**：`await` 期间 actor 会让出，此前取得的索引、数组下标、快照都可能失效。下载管理曾因为跨 `await` 持有数组索引而在删除任务时越界闪退，现在改为全程按 `gid` 定位并用令牌校验。

### 视图层状态

用 `@Observable` 而非 `ObservableObject`。注意 `@Observable` 的粒度是属性级的——频繁写入的属性会触发所有读取它的视图重新求值。

阅读器的进度条曾因为滑块每移动一像素就写一次 `currentPage`，导致整个 ScrollView 与全部页视图重新求值而严重卡顿；现在拖动期间只更新本地 `@State`，松手才提交。

## 构建

```bash
git clone https://github.com/felixchaos/EhViewer-Apple.git
cd EhViewer-Apple
open "ehviewer apple.xcodeproj"
```

`.xcodeproj` 在仓库根目录，`ehviewer apple/` 是源码子目录，不含工程文件。

跑测试：

```bash
xcodebuild test -project "ehviewer apple.xcodeproj" -scheme "ehviewer apple" \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro'
```

## CI

| 流水线 | 触发 | 作用 |
|--------|------|------|
| `build.yml` | 每次 push | 编译校验 |
| `deploy_ios.yml` | 打 `v*` tag 或手动 | 产出可分发的 IPA |

发布流水线用 App Store Connect API 密钥做自动签名。**归档阶段不签名**（`CODE_SIGNING_ALLOWED=NO`），签名全部在 `-exportArchive` 完成——因为自动签名在归档阶段只做开发签名，指定 Distribution 会被判为冲突；而把签名设置全局传给 `xcodebuild` 又会下沉到 SPM 依赖，GRDB 会报 "does not support provisioning profiles"。这两条互斥，推迟签名是唯一同时绕开的做法。

macOS 分发包由本机的 `distribute_mac.sh` 产出，完成签名、公证、DMG 打包与票据植入。需要 `.env` 提供 `APPLE_ID` / `TEAM_ID` / `APP_SPECIFIC_PASSWORD`。

## 提交 PR 前

- iOS 和 macOS 两个目标都要能编译
- 测试要跑通
- 详见 [CONTRIBUTING.md](https://github.com/felixchaos/EhViewer-Apple/blob/main/CONTRIBUTING.md)
