---
layout: post
title: "云音（YunYin）开发记录：用 Jetpack Compose 打造一款高颜值网易云音乐第三方 Android 客户端"
date: 2026-12-18 00:15:00 +0800
categories: Android Kotlin JetpackCompose 项目记录
---

> 记录自研网易云音乐第三方 Android 客户端 **「云音」** 的架构设计、核心功能演进、G2 平滑圆角与液态玻璃 UI 打磨、系统播控与实时活动“上岛”适配，以及网易云接口踩坑总结。

---

## 一、项目概览

**云音** 是一款基于现代 Android 技术栈开发的网易云音乐第三方客户端，主打**纯净体验、现代质感与系统级生态融合**，完整覆盖在线播放、账号同步、个性推荐、离线下载以及锁屏/状态栏实时活动等核心场景。

- **开源仓库**：[PymBlog/music163](https://github.com/PymBlog/music163)
- **当前验证状态**：已完成第一至三阶段核心功能开发、全量 UI/UX 打磨及系统播控与实时活动上岛适配；通过全量编译与 21 项单元测试（含 `ShapesTest`），并在真机（OnePlus PLC110）与模拟器上完成安装启动验证，运行零崩溃。

### 核心技术栈

| 维度 | 技术选型 |
| :--- | :--- |
| **语言与 UI** | Kotlin、Jetpack Compose、Material 3、Haze（液态玻璃效果）、`Palette` 封面取色 |
| **音频与媒体会话** | AndroidX Media3（ExoPlayer + `SimpleCache` + `MediaSessionService`） |
| **数据存储与安全** | Room（支持增量迁移）、AES-256-GCM 加密本地 Cookie 存储 |
| **网络与图片** | Retrofit + OkHttp（拦截器 + 断点续传下载）、Coil 3 |
| **依赖注入** | Hilt |

---

## 二、核心功能一览

### 1. 完整的在线发现与播放链路
- **全维度搜索与发现**：支持单曲、专辑、歌手、歌单多维搜索与实时热搜；首页聚合推荐歌单、排行榜、新歌与最近播放；覆盖歌单、专辑、歌手、排行榜及评论详情页。
- **高可靠在线播放**：支持歌词同步与元信息过滤、统一播放队列与歌曲菜单、音频直链过期自动刷新（`StreamRefreshPolicy`），避免长时暂停或切歌后链接失效。
- **本地音乐管理**：基于 Room 持久化本地收藏、最近播放与本地歌单。

### 2. 账号安全同步与个性化推荐
- **安全登录与加密存储**：支持 WebView / Cookie 登录，登录凭据通过 `AES-256-GCM`（`SecureCookieCipher` + `CookieStore`）加密后持久化，不在日志或明文文件中暴露敏感信息。
- **云端双向同步**：支持云端歌单与红心曲目双向同步，并接入**每日推荐**与**私人 FM**。
- **VIP 体验优化**：当检测到已登录账号具备 VIP 权限时，自动屏蔽列表中的 `VIP / 无版权` 标识与整行变暗效果，保持视觉清爽。

### 3. 离线下载、播放缓存与听歌统计
- **断点续传离线下载**：基于 OkHttp 实现歌曲与 `.lrc` 歌词的断点续传下载与离线播放（`SongDownloadManager`）。
- **边听边缓存**：集成 ExoPlayer `SimpleCache`（`PlaybackCacheManager`），减少重复流量消耗。
- **单曲播放统计**：通过 Room `v2 → v3` 增量迁移新增 `song_play_stats` 表，自动记录每首歌的播放次数与累计收听时长，并在列表、歌曲菜单、最近播放及播放页中直观展示。

---

## 三、UI / UX 精细打磨亮点

除了把功能跑通，这次开发投入了大量精力在视觉一致性与交互质感上：

### 1. 全局 G2 平滑圆角与同心圆体系
为了消除传统圆角在视觉过渡上的生硬感与嵌套卡片“圆角打架”的问题，项目在 `ui/theme/Shapes.kt` 中重构了全局圆角规范：
- **三档收口**：全量移除散落各处的 `RoundedCornerShape`，统一收口为 `large = 28.dp`、`medium = 20.dp`、`small = 12.dp` 三档，以及主操作按钮专用的 `CircleShape`。
- **G2 超椭圆拟合**：自研基于三次贝塞尔曲线拟合的超椭圆 `SmoothRoundedCornerShape(smoothness = 0.6f)`，曲率过渡更柔和自然。
- **严格同心圆对齐**：通过 `innerRadius(outer, padding)` 严格计算并对齐「我的」页面、底栏、首页与详情页的嵌套同心圆角，同时统一 `16.dp` 内容左对齐，并修复外层圆角裁切标题文字的边界问题。

### 2. 液态玻璃底栏与多形态适配
- **竖屏 / 横屏自适应**：竖屏采用 3 Tab 底部导航（首页 / 搜索 / 我的），横屏自动切换为 `Navigation Rail` 并启用双列适配。
- **一体化玻璃容器**：将底部导航栏与迷你播放器压薄并合并为单一去高光液态玻璃容器，配合底栏选中胶囊的弹性回弹动画，操作跟手且层次分明。
- **轻量化去边框**：重构设置页为无边框同心平滑圆角分卡风格并防止按钮折行；列表去除冗余底色卡片、徽标下移、固定红心色；「我的」账号卡片去边框，底部弹窗底色全局统一。

### 3. 沉浸式播放页
- **封面取色与动态模糊**：引入 `androidx.palette:palette-ktx` 提取专辑封面主色生成渐变背景，并在 Android 12+ 设备上叠加高斯模糊效果。
- **高对比与沉浸交互**：采用局部白色高对比配色、状态栏图标反色自适应、点击空白区域沉浸显隐控件；同时完善了播放模式切换、队列弹窗，并修复了音频波形起点偏移问题。

---

## 四、系统播控与实时活动“上岛”

为了让第三方音乐客户端拥有接近原生甚至超越原生的系统级体验，云音完整接入了媒体会话与实时活动通知：

1. **Media3 系统级播控**
   - 基于 `MediaSessionService` 实现后台服务 `MusicPlaybackService`，通过 `ForwardingPlayer` 扩展自定义红心快捷操作。
   - 原生支持系统控制中心、锁屏界面、通知栏与蓝牙耳机/车载设备播控。
2. **Android 16/17 实时活动 & ColorOS 流体云双兼容上岛**
   - 实现 `MusicLiveActivityManager`，同时适配 Android 16/17 `POST_PROMOTED_NOTIFICATIONS`（`ProgressStyle` + `setRequestPromotedOngoing(true)`）与 ColorOS 流体云。
   - 在状态栏胶囊与展开卡片中实时展示**动态歌词、播放进度、专辑封面与播控按钮**，并支持在应用设置中随时开关。

---

## 五、项目目录与模块划分

整体代码遵循清晰的单一职责分层架构（包名 `top.pymstu.music`）：

```text
app/src/main/java/top/pymstu/music/
├── MainActivity.kt          # 应用入口、顶层导航容器（竖屏玻璃底栏 / 横屏 Rail）与悬浮迷你播放器
├── data/
│   ├── remote/              # 网易云接口定义（NetEaseApi）、DTO 映射与请求头/Cookie 拦截器
│   ├── local/               # AES-256-GCM 加密 Cookie 存储与 Room 数据库（Entities / DAOs）
│   ├── download/            # 离线歌曲与歌词断点续传下载管理、ExoPlayer SimpleCache 缓存管理
│   └── repository/          # 在线内容、本地数据与账号同步仓库层
├── player/                  # Media3 播放核心、直链刷新策略、MediaSessionService 及实时活动/流体云上岛管理
└── ui/
    ├── theme/               # 全局设计规范（Shapes.kt G2 平滑圆角与 innerRadius、Theme / Type / Color）
    ├── components/          # 共享 UI 组件
    └── ...                  # home / search / library / detail / toplist / player / auth / daily / fm / downloads / settings
```

---

## 六、开发踩坑与网易云接口备忘

在对接网易云音乐接口的过程中，记录了几个非常关键的坑，供后续维护和同类项目参考：

| 遇到的问题 | 原因与解决方案 |
| :--- | :--- |
| **CDN 403 循环** | 请求 `music.163.com` 域名时必须携带 `Cookie: os=pc; MUSIC_U=<token>`，缺少 `os=pc` 会直接触发 CDN 403 循环。 |
| **红心接口触发 `-460` 风控** | `/api/radio/like` 接口容易触发 `-460` 风控拦截，红心同步已改用 `/api/song/like?trackId=...&like=...`。 |
| **私人 FM 垃圾桶 404** | `/api/radio/trash*` 接口返回 404，已优雅降级为本地会话跳过。 |
| **凭据安全** | 严禁在代码仓库、提交记录或调试日志中明文记录用户的 `MUSIC_U` Cookie。 |

---

## 七、安装包下载（APK）

> **提示**：APK 安装包将在稍后上传并补充下载链接，敬请期待！

- **Android APK**：*（即将上传，敬请期待）*
- **源码仓库**：[https://github.com/PymBlog/music163](https://github.com/PymBlog/music163)

如果你对「云音」的功能、UI 细节或实时活动适配有任何建议，欢迎在 GitHub 提 Issue 或通过博客底部的联系方式交流。
