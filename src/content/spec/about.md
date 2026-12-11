## 关于我

你好，我是 **LiaoKe**（GitHub: [@iliaoke](https://github.com/iliaoke)），目前是 **HUTB**（湖南工商大学）在读大学生，坐标长沙，一位热爱跨领域技术探索的 **Curious Technologist**。

平时喜欢折腾系统底层、网络架构、Serverless 服务、AI Agent 和各种实用小工具，也享受把折腾过程记录下来、给喜欢的开源项目提 PR 的成就感。

---

## 技术栈与折腾领域

### 📱 Android 与内核生态

- **Root 与内核补丁**：深入折腾 **Magisk / KernelSU / APatch**，熟悉它们的技术实现原理与差异，并积极参与上游开源社区开发（详见下方开源贡献）。
- **内核与系统编译**：折腾过 **GKI 内核编译与 Backport**、TWRP / Recovery 及类原生 ROM（LineageOS / crDroid / RisingOS 等）编译——不过本地 `32GB + 1TB` 的配置编译完整系统确实有点吃紧，经常在硬盘空间和报错之间反复横跳。
- **移动端应用开发**：使用 **Kotlin / Java**（结合 **Chaquopy** 在 Android 内嵌 Python 运行时）和 **Flutter (Dart)** 开发跨平台及原生 Android 应用。

### ☁️ Serverless、Cloudflare 与建站

- **静态博客与前端**：从 Hexo、Hugo 一路折腾到如今的 **Astro（Firefly）**，熟悉静态站点架构二开，重度依赖 **GitHub Actions** 做云端构建与内容自动化同步。
- **Cloudflare 全家桶重度玩家**：热衷于利用 **Workers / Pages / KV / D1 / R2 / Email Routing / GeoDNS** 搭建低成本无状态服务，近期折腾过：
  - 基于 Cloudflare Worker 的 **OKX / Binance C2C 价格监控与低价提醒**（Cron 定时抓取 + 实时汇率对比 + WxPusher / 邮件通知 + KV 去重）
  - **单域名国内外自动分流 + 优选 IP / 域名** 站点加速方案
  - **无限域名马甲邮箱**（Cloudflare Email Routing）
  - **GitHub OAuth 认证回调服务器**、**带上下文存储的 Telegram AI 聊天 Bot** 等

### 🤖 AI Agent、二进制与 Web 逆向

- **AI Agent 实践**：关注并实践 **MCP / Tool Calling** 与多端 **GUI Agent**（如基于 `AutoGLM` 封装手机端自动化 App，以及 `Page-Agent` 网页自动化改进）。
- **跨平台工具与逆向**：
  - 独立提取并重构了跨平台工具 [**AntiGravity-Unlocked**](https://github.com/iliaoke/AntiGravity-Unlocked)（纯 Node.js 实现，解析 Go `.gopclntab` 与 PE32+ / Mach-O / ELF64 二进制，覆盖 Windows 11、macOS 与 Linux / WSL2）。
  - 擅长前端 JS 逆向、SSE 流式接口抓包并重封装为标准 OpenAI 兼容 API（如 Orchids 接口逆向），以及油猴脚本开发（如头歌防复制粘贴破解）。

### 🌐 网络工程、软路由与自建服务

- **软路由与局域网架构**：熟练折腾 **OpenWrt / ImmortalWrt / RouterOS / iKuai**，掌握 **802.1Q VLAN 划分与单线复用**（光猫桥接下全网口可用）、DDNS、端口转发以及校园网多设备热点防检测（TTL / nftables）。
- **组网与自建服务**：熟悉异地 Mesh 组网（**WireGuard / Tailscale / ZeroTier / EasyTier**）、代理内核（**Mihomo / Sing-box**）、Nginx、Docker，并会用 **OBS + MediaMTX** 搭建不依赖公共平台的低延迟自用直播推流服务。

### 💻 编程语言与日常工具

- **编程语言**：`Python`（初三花一个月啃完语法书起步）、`JavaScript / TypeScript`（Node.js / Workers / 逆向脚本）、`Kotlin / Java`、`C / C++`（大学课程 + 底层折腾）、`Dart`、`Shell / Bash`。
- **系统与工具**：熟悉 UEFI 多系统引导（Windows / Linux / FydeOS / Android-x86），日常使用 Windows / Ubuntu / Debian / Arch / WSL；熟练使用 Git、pnpm / npm、VS Code / Cursor、Android Studio、Photoshop 等工具。

---

## 精选开源项目

| 项目仓库 | 技术栈 | 简介 |
| :--- | :--- | :--- |
| [**AntiGravity-Unlocked**](https://github.com/iliaoke/AntiGravity-Unlocked) | `JavaScript` `Node.js` `Cross-Platform` | 跨平台 Google Antigravity 全客户端地区限制解锁工具，支持 Windows 11、macOS 与 Linux / WSL2（覆盖桌面端、agy CLI、VSCode 扩展与 Remote SSH） |
| [**AutoGlm**](https://github.com/iliaoke/AutoGlm) | `Kotlin` `Chaquopy` `Python` `AI` | 通过 Chaquopy 将 Python AI GUI Agent 嵌入 Android 原生应用，实现手机端操控自动化 |
| [**page-agent**](https://github.com/iliaoke/page-agent) | `JavaScript` `Browser Agent` | 面向网页端交互与 DOM 自动化的浏览器 AI Agent 改进实践 |
| [**Download-Helper**](https://github.com/iliaoke/Download-Helper) | `GitHub Actions` `CI/CD` | 利用 GitHub Actions 云端网络环境下载高网络要求的大文件，自动分卷并发布至 Releases 中转下载 |
| [**KernelPatch-action**](https://github.com/iliaoke/KernelPatch-action) | `Python` `Kernel` `Actions` | 基于 GitHub Actions 的 Android 内核 / KernelPatch 自动化修补与构建工作流 |
| [**BlogWriter**](https://github.com/iliaoke/BlogWriter) | `Kotlin` `Android` `Blog` | 专为个人静态博客打造的移动端写作与发布客户端 |

---

## 开源社区贡献

很高兴能从单纯的“使用者”慢慢成长为可以回馈社区的贡献者，目前已向多个开源仓库合入 10+ 个 Pull Request，代表性贡献包括：

- [**bmax121/APatch**](https://github.com/bmax121/APatch)：完善越狱模式体验（[#1686](https://github.com/bmax121/APatch/pull/1686) 软重启自动加载 LKM 与系统模块初始化、[#1713](https://github.com/bmax121/APatch/pull/1713) 越狱模式 UI 与卸载选项优化）
- [**bmax121/KernelPatch**](https://github.com/bmax121/KernelPatch)：修复越狱模式软重启模块初始化失败（[#347](https://github.com/bmax121/KernelPatch/pull/347)）与 LKM `hook_runtime` trampoline 页 CFI 绕过问题（[#351](https://github.com/bmax121/KernelPatch/pull/351)）
- [**LSPosed/LSPrivilege**](https://github.com/LSPosed/LSPrivilege)：新增 APatch Root 管理器适配支持（[#988](https://github.com/LSPosed/LSPrivilege/pull/988)）
- [**walinejs/waline**](https://github.com/walinejs/waline)：修复服务端用户列表接口生成头像时的字段映射问题（[#3816](https://github.com/walinejs/waline/pull/3816)）
- [**SuperTurtleDev/gbl_root_canoe**](https://github.com/SuperTurtleDev/gbl_root_canoe)：APatch WebUI 适配、模块更新覆盖修复及一加 15T ABL 支持（[#44](https://github.com/SuperTurtleDev/gbl_root_canoe/pull/44)、[#83](https://github.com/SuperTurtleDev/gbl_root_canoe/pull/83)、[#86](https://github.com/SuperTurtleDev/gbl_root_canoe/pull/86)）
- [**maillab/cloud-mail**](https://github.com/maillab/cloud-mail) / [**mitschud/DirtyFrag**](https://github.com/mitschud/DirtyFrag) 等项目的功能扩展与适配 PR

---

## 日常爱好 & Web3

- 🎮 **游戏**：Steam 游戏与网络游戏杂食性玩家，什么类型都愿意尝试一点。
- 📖 **阅读**：喜欢看网络小说，不太看传统文学。
- 🪙 **Web3 / 加密金融**：对 Web3 与虚拟币金融有一定了解，也算是半个圈内人（平时偶尔会写点脚本监控行情和 C2C 报价）。
- ☁️ **折腾日常**：热衷于白嫖 Cloudflare、GitHub Actions 等免费云资源搭建各种奇奇怪怪但又确实好用的小玩意。

---

## 关于这个博客

最初是一时兴趣使然，现在主要用来记录生活感悟、开发日记、方案分析与踩坑总结。希望这些折腾记录不仅能帮未来的自己回顾，也能偶尔帮到搜到这里的同好。

---

## 未来的打算

目前还没有一个完全定死的规划（大概率不会考公，读研与否还在观望；如果能找到一份不错的工作，更倾向于毕业直接就业）。可以确定的是以后大体还是会走技术路线，现在正在不断实践和涉猎不同方向的过程中，慢慢寻找真正值得长期深研的领域。

---

## 待办事项

- [x] 个人博客移动端写作客户端（已完成 [BlogWriter](https://github.com/iliaoke/BlogWriter)）
- [x] APatch 越狱模式加载与模块功能完善
- [x] 基于 Cloudflare Worker 的 C2C 价格监控与低价提醒
- [ ] 一篇完整的 Android 类原生系统编译实战博客
- [ ] U 卡套利研究与总结

---

## 联系我

- **GitHub**：[github.com/iliaoke](https://github.com/iliaoke)
- **QQ**：[点击联系](https://qm.qq.com/q/cIB4E2ldFC)
- **Email**：`liaoke2007@gmail.com`
