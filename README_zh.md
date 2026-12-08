<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <img src="assets/icon.png" alt="润色应用图标" width="96" />
</p>

<h1 align="center">润色 (Polish)</h1>

<p align="center">
  <strong>极简、纯粹、100% 纯端侧 AI 文字润色工具（iOS &amp; macOS）</strong><br />
  基于 Apple 原生 <code>FoundationModels</code>、SwiftUI 与 SwiftData 打造。
</p>

<p align="center">
  🌐 <a href="https://agent-app-store.github.io/polish/zh.html">中文宣传网站</a> · <a href="https://agent-app-store.github.io/polish/">English Website</a>
</p>

---

## 应用截图

<table>
  <tr>
    <td align="center" width="62%">
      <img src="assets/mac.png" alt="润色 macOS 端" width="100%" /><br />
      <sub><strong>macOS 端</strong> — 经典暖棕主题</sub>
    </td>
    <td align="center" width="38%">
      <img src="assets/iphone.png" alt="润色 iOS 端" width="260" /><br />
      <sub><strong>iOS 端</strong> — 复古红绿主题</sub>
    </td>
  </tr>
</table>

---

## 应用简介

**「润色」**是一款对标「Google 翻译」极简体验的日常文字润色工具。输入或粘贴日常文字，切换至 **「AI 润色」** 即可通过 Apple 原生端侧大模型离线完成润色，支持即时对比原文与一键拷贝，零云端上传、零多余干扰。

## 核心特性

- **100% 纯端侧离线隐私**：采用 Apple 原生 `FoundationModels`（`SystemLanguageModel` / `LanguageModelSession`）在本地推理，文字内容绝不离开设备。
- **极简交互闭环**：
  - 左下角：`原文` 态一键 **粘贴**，`AI 润色` 态一键 **拷贝**。
  - 右下角：**`原文 | AI 润色`** 双段胶囊瞬时切换对比。
  - 双端均采用舒适的两端对齐排版。
- **本地历史记录（SwiftData）**：自动保存每次润色记录，支持搜索、原文与润色结果对照查看、一键拷贝、载入主界面继续编辑或删除。
- **三项精简设置**：
  - **风格设定**（7 种）：默认、专业可靠、亲和友善、直言不讳、天马行空、高效务实、吐槽达人。
  - **润色级别**（3 档）：基本润色、中等润色、深度润色。
  - **主题方案**（6 套）：经典暖棕（默认）、浓情红豆、复古红绿、青碧素雅、深海蔚蓝、暖阳暖沙。
- **macOS 桌面效率增强**：菜单栏常驻入口（`MenuBarExtra`）与全套快捷键（`⌘↩` 润色、`⌘⇧C` 拷贝、`⌘Y` 历史、`⌘,` 设置）。
- **四国语言包**：完整内置简体中文（`润色`）、英文（`Polish`）、日文（`推敲`）、韩文（`다듬기`），默认自动跟随系统语言。

## 系统要求

- **iOS 端**：iOS 26.0 及以上，需支持并开启 Apple Intelligence 的设备。
- **macOS 端**：macOS 26.0 及以上，需搭载 Apple 芯片并开启 Apple Intelligence 的 Mac。
