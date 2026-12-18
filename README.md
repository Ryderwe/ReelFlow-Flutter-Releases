<div align="center">

<img src="assets/logo.png" width="112" height="112" alt="ReelFlow Logo" />

# ReelFlow

**跨平台液态玻璃风格媒体聚合播放器 · 纯空壳客户端**

<sub>Android · Android TV · AppleTV · iOS · iPadOS · macOS · Windows</sub>

<p>
  <a href="https://github.com/Ryderwe/ReelFlow-Flutter-Releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/Ryderwe/ReelFlow-Flutter-Releases?style=for-the-badge&logo=github&label=Latest%20Release&color=0ea5e9" alt="Latest Release" />
  </a>
  <a href="https://github.com/Ryderwe/ReelFlow-Flutter-Releases/releases">
    <img src="https://img.shields.io/github/downloads/Ryderwe/ReelFlow-Flutter-Releases/total?style=for-the-badge&logo=github&label=Total%20Downloads&color=10b981" alt="Total Downloads" />
  </a>
  <a href="https://github.com/Ryderwe/ReelFlow-Flutter-Releases/releases/latest">
    <img src="https://img.shields.io/github/downloads/Ryderwe/ReelFlow-Flutter-Releases/latest/total?style=for-the-badge&logo=icloud&label=Latest%20Downloads&color=6366f1" alt="Latest Downloads" />
  </a>
  <a href="https://github.com/Ryderwe/ReelFlow-Flutter-Releases/stargazers">
    <img src="https://img.shields.io/github/stars/Ryderwe/ReelFlow-Flutter-Releases?style=for-the-badge&logo=github&label=Stars&color=f59e0b" alt="GitHub Stars" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Ryderwe-ReelFlow-Flutter-Releases&label=Views&color=ec4899&style=for-the-badge" alt="Repository Views" />
</p>

<p>
  <a href="#-重要声明纯空壳客户端">重要声明</a> •
  <a href="#-软件简介">软件简介</a> •
  <a href="#-核心特性">核心特性</a> •
  <a href="#-下载与安装">下载与安装</a> •
  <a href="#-流量与下载统计">数据统计</a> •
  <a href="#-交流与反馈">交流反馈</a> •
  <a href="#-免责声明">免责声明</a>
</p>

</div>

---

## ⚠️ 重要声明：纯空壳客户端

> [!CAUTION]
> **ReelFlow 是一款纯空壳跨平台媒体播放器与扩展解析客户端，不涉及任何影视资源。**
>
> - **零内置资源**：本软件及本发布仓库**不包含、不内置、不提供、不托管、不索引、不分发**任何影视内容、视频流媒体、网盘链接或第三方站源。
> - **全本地运行**：软件仅在用户本地设备提供播放渲染与扩展脚本运行环境，所有媒体内容及数据源均需由用户**自行导入和配置**。
> - **合规使用**：本仓库仅作为客户端二进制安装包发布与更新频道。开发者无法控制或审核任何第三方源内容，请遵守当地法律法规并支持正版。

---

## 📖 软件简介

**ReelFlow** 是基于 Flutter 打造的跨平台媒体聚合播放客户端，全面覆盖 **Android（手机 / 平板 / TV）**、**iOS / iPadOS**、**macOS** 与 **Windows**。

应用采用现代 **Liquid Glass（液态玻璃）** 视觉风格，结合悬浮胶囊导航栏与全端自适应影院布局，旨在为用户提供流畅、克制、高度可定制的本地化媒体播放体验。软件内置多套专业级视频播放内核与跨平台扩展脚本运行时，只需接入您自行配置的合法数据源，即可在多设备间获得一致的高品质观影体验。

---

## ✨ 核心特性

### 🎨 现代视觉与全端自适应
- **液态玻璃美学**：支持亮色、暗色与跟随系统主题，悬浮标签栏、独立搜索入口与自适应环境色封面呈现沉浸式观影氛围。
- **多端原生布局**：手机端支持下拉搜索、底部导航长按/上拉快捷菜单；平板与桌面端自动切换侧边栏与宽屏影院布局；适配 Android TV 遥控器交互。

### 🔌 开放的纯空壳扩展生态
- **多格式源支持**：兼容猫源（JS / MD5 清单 / 本地 ZIP 包）、Android TVBox 订阅源、Python 源（本地文件、文件夹批量导入或在线直链）、JSON 订阅与 T4 接口。
- **统一配置与安全隔离**：内置「配置中心」统一管理订阅、站点开关与外部解析；地址凭据由系统安全存储加密保存，脚本运行于本地回环服务，隐私数据不上传。

### 🎬 多内核专业播放引擎
支持根据设备与片源特点灵活选择播放内核，**播放过程中可无缝切换内核并自动保留进度**：

| 平台 | 支持内核 | 核心亮点 |
| :--- | :--- | :--- |
| **Android** | `ExoPlayer (Media3)` / `MPV` / `IJKPlayer` | FFmpeg 软解 AC-3 / E-AC-3 / DTS / TrueHD 音轨；MPV + `libplacebo` 支持杜比视界映射；异常自动回退内核 |
| **iOS / iPadOS** | `AetherEngine` / `MPV (MPVKit)` | 原生高性能渲染，支持杜比视界（LibDovi）、MoltenVK 硬件加速与内置中文字体防乱码 |
| **macOS** | `AetherEngine` / `MPV (MPVKit)` | 原生 `AppKitView` 渲染、VideoToolbox 硬解、桌面快捷键、侧边选集栏与防休眠 |
| **Windows** | `MPV (libmpv)` | 优先 WGL + DXGI 共享纹理零拷贝渲染、WASAPI 音频输出、全套桌面快捷键支持 |

- **丰富播放能力**：悬浮画中画（PiP）、DLNA 投屏、进度条拖动实时预览、短剧模式（竖屏沉浸上下滑刷剧）、多音轨与内外挂字幕、自动跳过片头片尾、倍速手势与续播记忆。

### 💬 弹幕、影视资料与效率增强
- **沉浸式弹幕**：自动读取订阅自带弹幕，并支持外接兼容 DandanPlay API 的弹幕服务；支持花样弹幕、显示区域/字号/速度/透明度/屏蔽词自定义及云备份同步。
- **元信息与榜单**：内置豆瓣推荐榜单，配置自有 TMDB API Key / Token 后可自动匹配高清海报、剧照、分季分集、演职员与预告片自动播放。
- **多端协同**：支持跨站聚合搜索、Trakt 观影记录同步、网盘分享链接解析推送、AI 助手（支持 OpenAI Responses / Google Gemini 等）以及配置与片库云备份。

---

## 📥 下载与安装

<div align="center">

[![前往 Releases 下载最新版本](https://img.shields.io/badge/立即前往_Releases_下载最新版本-0ea5e9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ryderwe/ReelFlow-Flutter-Releases/releases/latest)

</div>

> [!TIP]
> 每个正式版本均随附 `SHA256SUMS.txt` 校验文件，下载完成后建议核对文件哈希值以确保安装包完整无篡改。

| 平台 | 最低系统要求 | 安装包文件名 | 选用建议 |
| :--- | :--- | :--- | :--- |
| **Android / TV** | Android 7.0 (API 24)+ | `*-android-arm64-v8a.apk`<br>`*-android-armeabi-v7a.apk`<br>`*-android-x86_64.apk` | 绝大多数手机/平板/盒子请选择 **`arm64-v8a`**；老旧 32 位设备选 `armeabi-v7a`；模拟器选 `x86_64` |
| **iOS / iPadOS** | iOS 16.0+ | `*-ios-unsigned.ipa` | 未签名安装包，需通过 AltStore、Sideloadly、TrollStore 等自签工具安装 |
| **macOS** | macOS 12.0+ | `*-macos-arm64.dmg`<br>`*-macos-x86_64.dmg` | Apple Silicon（M 系列芯片）选 **`arm64`**；Intel 芯片选 **`x86_64`** |
| **Windows** | Windows 10 / 11 (x64) | `*-windows-x64-setup.exe`<br>`*-windows-x64.zip` | 推荐使用 **`setup.exe`** 安装版；免安装绿色使用请选 **`zip`** 便携包 |

<details>
<summary><b>💡 macOS 首次打开提示「已损坏」或「无法验证开发者」？点此查看解决办法</b></summary>

由于开源/免费分发版本未经过 Apple 公证，macOS 可能会对下载的应用附加隔离属性。将 `ReelFlow.app` 拖入「应用程序」文件夹后，在终端执行以下命令即可正常打开：

```bash
sudo xattr -r -d com.apple.quarantine /Applications/ReelFlow.app
```

</details>

---

## 📊 流量与下载统计

> [!NOTE]
> 以下所有数据均由 GitHub API 与实时统计服务动态生成，自动随版本发布与访问量实时更新。

<div align="center">

### 实时数据看板

| 指标 | 实时统计 |
| :---: | :---: |
| **累计总下载量** | ![Total Downloads](https://img.shields.io/github/downloads/Ryderwe/ReelFlow-Flutter-Releases/total?style=flat-square&logo=github&label=All%20Releases&color=10b981) |
| **最新版本下载量** | ![Latest Downloads](https://img.shields.io/github/downloads/Ryderwe/ReelFlow-Flutter-Releases/latest/total?style=flat-square&logo=icloud&label=Latest%20Release&color=6366f1) |
| **仓库访问流量** | ![Page Views](https://komarev.com/ghpvc/?username=Ryderwe-ReelFlow-Flutter-Releases&label=Total%20Views&color=ec4899&style=flat-square) ![Visitors](https://visitor-badge.laobi.icu/badge?page_id=Ryderwe.ReelFlow-Flutter-Releases&left_text=Visitors&right_color=%230ea5e9) |
| **版本与活跃度** | ![Latest Version](https://img.shields.io/github/v/release/Ryderwe/ReelFlow-Flutter-Releases?style=flat-square&logo=github&label=Version&color=0ea5e9) ![Release Date](https://img.shields.io/github/release-date/Ryderwe/ReelFlow-Flutter-Releases?style=flat-square&label=Updated&color=0284c7) |
| **社区关注度** | ![Stars](https://img.shields.io/github/stars/Ryderwe/ReelFlow-Flutter-Releases?style=flat-square&logo=github&color=f59e0b) ![Forks](https://img.shields.io/github/forks/Ryderwe/ReelFlow-Flutter-Releases?style=flat-square&logo=github&color=8b5cf6) ![Issues](https://img.shields.io/github/issues/Ryderwe/ReelFlow-Flutter-Releases?style=flat-square&logo=github&color=ef4444) |

### Star 增长趋势

<a href="https://star-history.com/#Ryderwe/ReelFlow-Flutter-Releases&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ryderwe/reelflow-flutter-releases&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ryderwe/reelflow-flutter-releases&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ryderwe/reelflow-flutter-releases&type=Date" width="680" />
 </picture>
</a>

</div>

---

## 💬 交流与反馈

<div align="center">

[![Telegram 群组](https://img.shields.io/badge/Telegram-加入交流频道-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/reelflowNotify)
&nbsp;
[![QQ 交流群](https://img.shields.io/badge/QQ群-加入_ReelFlow_交流群-12B7F5?style=for-the-badge&logo=tencentqq&logoColor=white)](https://qm.qq.com/q/Kco6IhMusM)
&nbsp;
[![GitHub Issues](https://img.shields.io/badge/GitHub_Issues-问题反馈与建议-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ryderwe/ReelFlow-Flutter-Releases/issues)

</div>

> 反馈问题时，请尽量附带：**设备型号、操作系统版本、ReelFlow 版本号、所用播放内核及复现步骤**。  
> ⚠️ **请勿在 Issues 或交流群中发布、索取或讨论任何盗版影视源与侵权内容。**

---

## ⚖️ 免责声明

1. **纯空壳工具定位**：ReelFlow 仅是一款用于个人学习、技术研究与本地/合法媒体播放的跨平台空壳播放器软件。本软件及本仓库**不提供、不内置、不存储、不传输、不推荐任何影视资源或第三方站源**。
2. **第三方源责任自负**：用户自行导入的任何订阅地址、解析脚本（包括但不限于猫源、TVBox、Python 源、T4 接口及弹幕接口）均由对应第三方提供。第三方脚本在运行时可能享有应用进程内的文件与网络访问权限，**请仅导入您完全信任且合法合规的来源**。
3. **版权与法律合规**：请严格遵守您所在国家或地区的法律法规，尊重版权，支持正版内容。禁止将本软件用于任何违反法律法规或侵犯他人合法权益的用途。
4. **免责条款**：因使用本软件或接入第三方源所产生的任何直接或间接风险、法律责任与损失，均由使用者自行承担，开发者不承担任何责任。

---

<div align="center">
<sub>如果 ReelFlow 对你有帮助，欢迎点亮右上角的 ⭐ Star 支持一下！</sub>
</div>
