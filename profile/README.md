<div align="center">

<img src="https://raw.githubusercontent.com/OrzMC/.github/main/assets/OrzMC.png" width="140" alt="OrzMC logo">

# 🇨🇳 OrzMC

围绕 **PaperMC 生态**的 Minecraft 社区服务器开源组织——插件 / 部署 / 客户端 / 运维四件事都在自己的仓库里做，
代码全部开源，面向**玩家**与**开发者**开放。

[🌐 官网](https://orzmc.jokerhub.cn) · [Modrinth](https://modrinth.com/organization/orzmc) · [Hangar](https://hangar.papermc.io/OrzMC) · [🧃 Homebrew Tap](https://github.com/OrzMC/homebrew-core) · [𝕏 @OrzMC666](https://x.com/OrzMC666)

[![GitHub Stars](https://img.shields.io/github/stars/OrzMC/OrzMC?style=flat-square&label=GitHub%20Stars&color=blue)](https://github.com/OrzMC/OrzMC)
![PaperMC](https://img.shields.io/badge/PaperMC-26.3-FAAE2A?style=flat-square)
![Java](https://img.shields.io/badge/Java-25-orange?style=flat-square)
![license](https://img.shields.io/badge/license-Apache--2.0%20%7C%20MIT%20%7C%20GPL--3.0-blue?style=flat-square)
[![PyPI](https://img.shields.io/pypi/v/orzmc-app?style=flat-square&label=PyPI)](https://pypi.org/project/orzmc-app/)

</div>

## 🧩 组件生态

```
玩家端      OrzMCApp（macOS / iOS） · OrzWebMC（浏览器 Eaglercraft 入口）
  ▼
网络层      OrzMCProxy —— FRP 三网中转，解决跨运营商延迟 / 拒连
  ▼
服务器核心  PaperMC 26.3 + OrzMCPlugin（权限链 / 白名单 / 机器人 / 传送门）· RealTime（现实时间）
  ▼ 运维
运维工具    orzmc CLI · OrzMCAdmin（AI 运维技能） · OrzMCDeploy（Docker）
            OrzMCBackup（世界优化 / 备份） · homebrew-core（brew tap orzmc/core）
  ▼
站点社区    OrzMCSite（Hugo 官网）
```

## 📦 项目总览

主仓库 **OrzMC** 是产品伞：**23 个子模块**锁定一套可复现的产品组合，伞级只放文档、运维脚本与合规文案；
代码改动发生在各子仓库里。

<details>
<summary>展开全部 23 个子模块 + 组织内配套仓库（语言 / 许可 / 获取）</summary>

| 分类 | 项目 | 一句话说明 | 语言 | 许可 | 获取 |
|---|---|---|---|---|---|
| 主仓库 | **OrzMC** | All-in-One 产品伞，23 个子模块的统一入口 | Shell | Apache-2.0 | [GitHub](https://github.com/OrzMC/OrzMC) |
| 插件 | **OrzMCPlugin** | Paper/Folia 服务器核心管理：权限链与审核、白名单、QQ/Telegram/Discord/飞书/微信机器人、跨服传送门、TNT 防护、世界维护、自升级 | Java 25 | GPL-3.0 | [Hangar](https://hangar.papermc.io/OrzMC/OrzMC) · [Modrinth](https://modrinth.com/plugin/orzmc) |
| 插件 | **RealTime** | 时区感知的现实时间服务 + 讲台数字钟，Paper/Folia 双端 | Java | MIT | [Hangar](https://hangar.papermc.io/OrzMC/RealTime) · [Modrinth](https://modrinth.com/project/pRGtDpaD) |
| 插件 | **PluginTemplate** | Agent 友好的可复用 Paper 插件模板（多模块 / 质量门禁 / 三平台发版） | Java 25 | MIT | [repo](https://github.com/OrzMC/PluginTemplate) |
| 插件 | GetMeHome | `/home` 家的传送 | Java | MIT | [repo](https://github.com/OrzMC/GetMeHome) |
| 插件 | DeathChest | 死亡掉落箱子 | Java | MIT | [repo](https://github.com/OrzMC/death-chest) |
| 插件 | EzShops | 商店（直接用上游官方版，不再维护 fork） | Java | MIT | [repo](https://github.com/ez-plugins/EzShops) |
| 插件 | LoginSecurity | 登录认证（上游 lenis0012 分支） | Java | Apache-2.0 | [repo](https://github.com/OrzMC/LoginSecurity) |
| CLI/工具 | **orzmc**（OrzPythonMC） | 客户端启动 / 服务端一键部署；**唯一对外分发**的 CLI 实现 | Python | Apache-2.0 | [PyPI](https://pypi.org/project/orzmc-app/) |
| CLI/工具 | **OrzMCBackup** | 世界优化 / 备份单仓：`spec/` 语言无关规范 + `java/`（Kotlin CLI + Maven Central 库）+ `rust/`（CLI/lib）+ `upstream/thanos`（上游只读参考） | Kotlin · Rust | Apache-2.0 | [GitHub](https://github.com/OrzMC/OrzMCBackup) · [Maven Central](https://central.sonatype.com/artifact/io.github.wangzhizhou/backup-core) |
| CLI/工具 | rust-thanos | 上面 `rust/` 实现的 Homebrew 安装入口 | Rust | Apache-2.0 | `brew install orzmc/core/rust-thanos` |
| CLI/工具 | **OrzMCAdmin** | AI 运维技能仓：三端运维 / 插件构建 / 性能诊断 / 基岩支持，可单独 clone 复用 | Python | MIT | [repo](https://github.com/OrzMC/OrzMCAdmin) |
| CLI/工具 | homebrew-core | 组织 Homebrew tap（`brew tap orzmc/core`），Formula 由各项目发布流水线渲染 | Ruby | — | [repo](https://github.com/OrzMC/homebrew-core) |
| 部署/网络 | **OrzMCDeploy** | Docker Compose 平台层：MCSManager / EasyBot / MariaDB / Gatus（可选 WebMC），实例交给面板管 | Shell | MIT | [repo](https://github.com/OrzMC/OrzMCDeploy) |
| 部署/网络 | **OrzMCProxy** | FRP 跨网中转，解决电信家宽下联通 / 移动玩家高延迟与拒连 | Shell | MIT | [repo](https://github.com/OrzMC/OrzMCProxy) |
| 客户端/应用 | **OrzMCApp** | macOS / iOS 启动器（SwiftUI），远程托管支持 Exaroton 与 MCSManager 面板 | Swift | Apache-2.0 | [repo](https://github.com/OrzMC/OrzMCApp) |
| 客户端/应用 | **OrzMCKit** | Swift 引擎（`Game`/`Fabric`）+ `orzmc` CLI；与 Python 同步迭代但**不对外分发**（Release 为 pre-release） | Swift | Apache-2.0 | [repo](https://github.com/OrzMC/OrzMCKit) |
| 客户端/应用 | OrzWebMC | 自托管 Web 客户端入口（Kotlin + Ktor）：深链 + 外嵌，发布物零客户端文件 | Kotlin | Apache-2.0 | [repo](https://github.com/OrzMC/OrzWebMC) |
| Swift 库 | MojangAPI · PaperMC · ExarotonAPI · MCSManagerAPI | Mojang 元数据、Paper/Hangar 下载、Exaroton、MCSManager 面板 API 客户端（app 与 CLI 的依赖） | Swift | Apache-2.0 / MIT | 见 [OrzMC](https://github.com/OrzMC/OrzMC) 的 `swift/lib/` |
| 站点/社区 | **OrzMCSite** | Hugo 官网（服务器实时状态、玩家手册、公示） | HTML | MIT | [官网](https://orzmc.jokerhub.cn) |
| 伞内内容 | scripts/ · skins/ · docs/ | 运维脚本 / 玩家皮肤 / 合规与跨仓方案文档 | Shell | — | 见 [OrzMC](https://github.com/OrzMC/OrzMC) |
| 历史 | OrzMCTool | 2020 年的服务器查询原型，已停止维护（仅存档） | Swift | Apache-2.0 | [repo](https://github.com/OrzMC/OrzMCTool) |

> 上表之外，产品伞还包含 2 个外部组织依赖（`swift/lib/OrzSwiftKit`、`swift/lib/OrzAppUpdater`，均属 [OrzGeeker](https://github.com/OrzGeeker)）
> 与 `profile`（本组织主页仓库）——三者合计构成本仓库记录的 **23 个子模块**。

</details>

## 🎮 玩家 · 👨‍💻 开发者

**玩家进服**：加入玩家群 → 提交游戏 ID 申请白名单 → 审核通过 → 进服（强制白名单）；
服务器地址、实时状态与社群入口见 [官网](https://orzmc.jokerhub.cn)。进服后用 `/register` 注册，
`/guide` 打开新手书、`/menu` 打开服务器菜单；不想装客户端可直接在浏览器里玩（Eaglercraft，同服同账号）。

**开发者贡献**：从 [OrzMC](https://github.com/OrzMC/OrzMC) 开始 —— 代码改子模块、父仓库只 bump 指针。
技术栈 Java / Kotlin / Rust / Python / Swift / Shell。提交前请看组织的
[CONTRIBUTING](https://github.com/OrzMC/.github/blob/main/CONTRIBUTING.md)，
新手可以从各仓库的 `good first issue` 入手。

## 💖 支持我们

核心功能永久免费，捐赠与返佣全部用于覆盖服务器与开发成本，资金去向公开透明。

[❤️ 爱发电捐赠](https://ifdian.net/a/orzmc) · [☁️ 腾讯云返佣](https://curl.qcloud.com/yc9gf7MY) · [☁️ 阿里云返佣](https://www.aliyun.com/product/ecs?userCode=uqebe1h3)

---

## 🔗 相关组织

- [**OrzGeeker**](https://github.com/OrzGeeker) — 🎵 芯片音乐（KeyGen / Chiptune）与 🛠️ Swift 工具链
  （[OrzSwiftKit](https://github.com/OrzGeeker/OrzSwiftKit) / [OrzAppUpdater](https://github.com/OrzGeeker/OrzAppUpdater) 是 `OrzMCApp` 的依赖）
- [**EasyIndie**](https://github.com/EasyIndie) — 🤖 AI 时代一人公司（OPC）基础设施建设

---

> **NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
>
> OrzMC 是独立的社区开源项目，与 Mojang / Microsoft 无隶属、赞助或背书关系，对本项目负责；
> “Minecraft”名称、品牌与素材的一切权利归 Mojang / Microsoft 所有。
>
> 联系：[GitHub 组织](https://github.com/OrzMC) ｜ 隐私政策：https://orzmc.jokerhub.cn/privacy/
