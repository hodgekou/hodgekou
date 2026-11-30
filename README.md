<h1 align="center">Hi, I'm hodgekou 👋</h1>

<p align="center">
  I build small, focused, open-source tools for macOS, Windows and personal knowledge workflows.<br>
  做一些小而专注的开源工具：macOS / Windows 效率工具 · 个人知识管理
</p>

---

## 🛠 Open-source projects

<table>
<tr>
<td width="120" align="center" valign="top">
  <a href="https://github.com/hodgekou/keyfari"><img src="https://raw.githubusercontent.com/hodgekou/keyfari/main/site/icon.png" width="96" alt="Keyfari"></a>
</td>
<td valign="top">

### [Keyfari](https://github.com/hodgekou/keyfari) — the keyboard instead of the mouse

Keyboard-driven navigation for macOS and Windows. Press <kbd>⌘</kbd><kbd>⇧</kbd><kbd>Space</kbd> on a Mac or <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>Space</kbd> on Windows, letter labels appear on every button, link and menu item across all displays — type a label to click it. A free, open-source alternative to Vimac and Homerow, with find-by-name, keyboard scrolling, on-device OCR for text inside images, and Mission Control window picking on macOS.

键盘代替鼠标：输入标签即可点击 Mac 和 Windows 上任意按钮、链接和菜单。

**macOS**

```sh
brew install --cask hodgekou/keyfari/keyfari
```

**Windows** (preview) — download `Keyfari-win-x64-Setup.exe` (or `-arm64-` for Arm PCs) from the newest **Keyfari for Windows** release on the [releases page](https://github.com/hodgekou/keyfari/releases).

<a href="https://github.com/hodgekou/keyfari/releases/latest"><img alt="macOS release" src="https://img.shields.io/github/v/release/hodgekou/keyfari?filter=v*&label=macOS&logo=apple&logoColor=white"></a>
<a href="https://github.com/hodgekou/keyfari/releases"><img alt="Windows release" src="https://img.shields.io/github/v/release/hodgekou/keyfari?include_prereleases&filter=windows-v*&label=Windows"></a>
<a href="https://github.com/hodgekou/keyfari/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/hodgekou/keyfari?style=flat"></a>
<img alt="Swift" src="https://img.shields.io/badge/Swift-macOS%2014%2B-F05138?logo=swift&logoColor=white">
<img alt="C#" src="https://img.shields.io/badge/C%23-Windows%2010%2B-512BD4?logo=dotnet&logoColor=white">
<img alt="License" src="https://img.shields.io/github/license/hodgekou/keyfari?cacheSeconds=86400">
· [Website](https://hodgekou.github.io/keyfari/)

</td>
</tr>
<tr>
<td width="120" align="center" valign="top">
  <a href="https://github.com/hodgekou/doorman"><img src="https://raw.githubusercontent.com/hodgekou/doorman/main/docs/assets/icon-256.png" width="96" alt="Doorman"></a>
</td>
<td valign="top">

### [Doorman](https://github.com/hodgekou/doorman) — walk away, and your Mac locks itself

A lightweight menu bar app that uses the Bluetooth signal of the Apple Watch or iPhone you carry. Walk away and the Mac locks after a 5-second countdown; keep typing and it never will. Nothing to install on your watch or phone, never touches your password, no data uploaded.

离开工位，Mac 自动锁屏：基于 Apple Watch / iPhone 蓝牙信号的菜单栏小工具。

```sh
curl -fsSL https://raw.githubusercontent.com/hodgekou/doorman/main/install.sh | bash
```

<a href="https://github.com/hodgekou/doorman/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/hodgekou/doorman"></a>
<a href="https://github.com/hodgekou/doorman/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/hodgekou/doorman?style=flat"></a>
<img alt="Swift" src="https://img.shields.io/badge/Swift-macOS%2013%2B-F05138?logo=swift&logoColor=white">
<img alt="License" src="https://img.shields.io/github/license/hodgekou/doorman?cacheSeconds=86400">
· [Website](https://hodgekou.github.io/doorman/)

</td>
</tr>
<tr>
<td width="120" align="center" valign="top">
  <a href="https://github.com/hodgekou/gitdiff"><img src="https://raw.githubusercontent.com/hodgekou/gitdiff/main/src-tauri/icons/128x128%402x.png" width="96" alt="GitDiff"></a>
</td>
<td valign="top">

### [GitDiff](https://github.com/hodgekou/gitdiff) — a git client with a commit graph you can actually follow

A lightweight desktop git client for macOS and Windows. History is drawn as a clean commit graph made only of horizontal and vertical lines, diffs open side by side or unified, and you can stage a whole file, a hunk or just the lines you select. Branches, remotes, tags and stashes sit in the sidebar, and every repository gets its own terminal.

轻量的桌面 Git 客户端：提交图只有横线和竖线，一眼就能看懂；可以按文件、按块或按选中的行暂存。

**macOS**

```sh
curl -fsSL https://raw.githubusercontent.com/hodgekou/gitdiff/main/scripts/install.sh | bash
```

**Windows** (x64), in PowerShell:

```powershell
irm https://raw.githubusercontent.com/hodgekou/gitdiff/main/scripts/install.ps1 | iex
```

<a href="https://github.com/hodgekou/gitdiff/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/hodgekou/gitdiff"></a>
<a href="https://github.com/hodgekou/gitdiff/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/hodgekou/gitdiff?style=flat"></a>
<img alt="Platforms" src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-lightgrey">
<img alt="License" src="https://img.shields.io/github/license/hodgekou/gitdiff?cacheSeconds=86400">

</td>
</tr>
<tr>
<td width="120" align="center" valign="top">
  <a href="https://github.com/hodgekou/weread2notion-AI"><img src="https://raw.githubusercontent.com/hodgekou/weread2notion-AI/main/asset/weread2notion-social-preview.png" width="110" alt="WeRead2Notion AI"></a>
</td>
<td valign="top">

### [WeRead2Notion AI](https://github.com/hodgekou/weread2notion-AI) — 微信读书 → Notion 自动同步

把微信读书的书架、阅读状态、阅读时长、划线、笔记和日/周/月/年阅读统计同步到原生 Notion 模板（含 Notion Charts 仪表盘）。GitHub Actions 每天自动运行，无需服务器。

Sync your WeRead (微信读书) shelf, progress, highlights, notes and reading stats into a native Notion dashboard — daily via GitHub Actions, no server needed.

<a href="https://github.com/hodgekou/weread2notion-AI/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/hodgekou/weread2notion-AI"></a>
<a href="https://github.com/hodgekou/weread2notion-AI/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/hodgekou/weread2notion-AI?style=flat"></a>
<img alt="Python" src="https://img.shields.io/badge/Python-GitHub%20Actions-3776AB?logo=python&logoColor=white">
<img alt="License" src="https://img.shields.io/github/license/hodgekou/weread2notion-AI?cacheSeconds=86400">
· [使用指南](https://hodgekou.github.io/weread2notion-AI/guide.html) · [Notion 模板](https://app.notion.com/p/wph/Template-3a329affe5af800b8581f98b71e948fb)

</td>
</tr>
</table>

---

<p align="center">
  Feedback and contributions are welcome — open an issue on any of the projects above. ⭐ Star them if they help you!
</p>
