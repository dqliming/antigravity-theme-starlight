<div align="center">

# ✦ 星穹主题 · Starlight (`antigravity-theme-starlight`)

**Google Antigravity `2.42.0+` 官方原生 `/theme` 插件 · 原生轻量版**

> **📌 项目归属说明**：本仓库不是独立新坑，而是主力开源项目 **[`antigravity-starlight-suite`（反重力 · 星穹整合套件）](https://github.com/dqliming/antigravity-starlight-suite)** 针对 Antigravity `2.42.0+` 官方原生主题插件体系打包的 **「官方原生轻量版」**。
>
> **同样 MIT 开源免费**：想要**全屏通透玻璃、DSH 逐段气泡、60fps 动态星空 & 星爆巨彗星、动态输入栏微缩景观 & 五幕小动画、6 态猫娘桌宠、`Antigravity, GO!!!` 开机动画、简体中文汉化**，请直接前往满血主力仓库 👉 **[`dqliming/antigravity-starlight-suite`](https://github.com/dqliming/antigravity-starlight-suite)**！

[![Parent Repo](https://img.shields.io/badge/主力满血仓-antigravity--starlight--suite-8b5cf6.svg)](https://github.com/dqliming/antigravity-starlight-suite)
[![Antigravity](https://img.shields.io/badge/Antigravity-%E2%89%A52.42.0_官方原生插件-38bdf8.svg)](#3-秒安装指南)
[![Zero CDP](https://img.shields.io/badge/运行方式-零_CDP_·_纯声明式_JSON-10b981.svg)](#官方原生轻量版-vs-满血主力版)
[![License: MIT](https://img.shields.io/badge/License-MIT_(仅原创代码)-7c5cff.svg)](./LICENSE)

简体中文 | [English](./README.en.md)

</div>

---

## 🖼️ 内置双风格净空母版壁纸（源自 `v0.3.3` 定稿）

成对注册同一名称 **`Starlight`**，随 Antigravity 深色 / 浅色外观自动切换，全项色板通过 WCAG AA 对比度校验（暗版正文 `16.4:1` / 浅版 `14.8:1`），附带完整星穹紫金 Prism 代码语法高亮：

| 🌌 暗紫星海（深邃丝绒星轨 × 香槟金） | 🌸 浅紫星海（冰瓷晨云简约清爽风） |
| :---: | :---: |
| ![暗紫星海母版预览](./assets/starlight-dark.webp) | ![浅紫星海母版预览](./assets/starlight-light.webp) |

---

## ⚖️ 官方原生轻量版 vs 满血主力版

受限于 Antigravity 官方 `/theme` 纯声明式格式（禁止 JS 与动态交互），本仓库仅提供静态配色、代码高亮与官方原生壁纸槽位；**完整美学体验均位于同作者 MIT 开源主力仓**：

| 特性维度 | 本仓 · 官方原生轻量版 (`antigravity-theme-starlight`) | 👉 满血主力版 ([`antigravity-starlight-suite`](https://github.com/dqliming/antigravity-starlight-suite)) |
| :--- | :---: | :---: |
| **安装门槛** | 极简（仅放入 `plugins/` 点 `Apply`，零 CDP、零启动器） | 一键脚本 / Windows GUI 图形安装器（100% 零侵入官方文件） |
| **开源免费（MIT）** | ✅ 完全免费 | ✅ 同样 MIT 完全免费 |
| **双风格净空壁纸 & 紫金配色** | ✅ 支持（受官方居中裁切与首页底部淡出限制） | ✅ 全屏通透贯通 + 锁定右对齐人物不裁脸 + 透明度/磨砂自由调 |
| **Prism 紫金代码高亮** | ✅ 原生内置 | ✅ 完整支持 |
| **DSH 逐段玻璃磨砂气泡** | ❌ 官方不支持 | ✅ 完整支持（含自动入夜与内置浏览器智能挖孔） |
| **60fps 动态星空 & 星爆巨彗星** | ❌ 官方不支持 | ✅ 柔和 / 璀璨 / 星爆 / 观赏片场四档 + 3D 螺旋流星雨 |
| **动态星穹输入栏 & 五幕小动画** | ❌ 官方不支持 | ✅ 星轨月台 × 紫雾星山 + 发送传书 + 8 境活气象 + 一键小动画 |
| **6 态猫娘桌宠 & 开机动画** | ❌ 官方不支持 | ✅ 110+ 句洗牌语录 6 态桌宠 + `Antigravity, GO!!!` 火箭开屏 |
| **简体中文汉化 & 思考力度条** | ❌ 官方不支持 | ✅ 可选内置简体中文汉化 + 思考力度条 |

---

## ⚡ 3 秒安装指南

**前置要求**：本机 Antigravity 桌面客户端版本 **`≥ 2.42.0`**。

### 方式 1：一行命令（推荐）

**macOS / Linux：**
```bash
git clone https://github.com/dqliming/antigravity-theme-starlight.git ~/.gemini/config/plugins/antigravity-theme-starlight
```

**Windows (PowerShell)：**
```powershell
git clone https://github.com/dqliming/antigravity-theme-starlight.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-theme-starlight"
```

### 方式 2：直接下载压缩包（无需 Git）
前往本仓库 **[Releases](https://github.com/dqliming/antigravity-theme-starlight/releases)** 下载最新 `.zip`，解压整个文件夹到：
- macOS / Linux：`~/.gemini/config/plugins/antigravity-theme-starlight/`
- Windows：`%USERPROFILE%\.gemini\config\plugins\antigravity-theme-starlight\`

### 启用与恢复默认
1. **启用主题**：打开 Antigravity → 左侧栏 **Plugins（插件）→ Installed（已安装）** → 点开 **`星穹主题 · Starlight`** → 在 **Themes（主题）** 下找到 **`Starlight`** 点击右侧 **`Apply（应用）`**（如未立刻刷新列表，重启一次客户端即可）。
2. **随时恢复官方默认**：点左下角 **Settings（设置）→ Appearance（外观）→ Preset（预设）**，将下拉框选回 **`Default Light / 默认浅色`**（或深色模式下的 **`Default Dark / 默认深色`**）；也可直接在插件页点击 **Disable / Uninstall** 一键卸除。

> **提示**：请勿同时启用本插件壁纸与完整版 CDP 套件的壁纸层；如需使用满血完整版，请先将官方预设切回默认皮肤，再前往 **[`antigravity-starlight-suite`](https://github.com/dqliming/antigravity-starlight-suite)** 安装完整套件。

---

## 📜 协议与版权说明

- 本仓库主题配置与原创文件采用 **[MIT License](./LICENSE)** 开源。
- 角色立绘与壁纸美术资产为非商业同人作品，详见 **[`NOTICE.md`](./NOTICE.md)**，严禁任何形式的商用或收费倒卖。
