# snownico0722/PaperTodo

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/snownico0722/PaperTodo)

> A minimalist Windows desktop sticky note tool. It puts a few quiet, usable, and unobtrusive sheets of paper on your desktop. Native WPF, with support for to-dos and Markdown.——极简 Windows 桌面便签工具。让桌面上有几张安静、可用、不会打扰人的纸。WPF 原生，支持待办与 Markdown。

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Edge-collapsing sticky notes for Windows |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 3.0k |
| 🍴 **Forks** | 155 |
| 🐞 **Open issues + PRs** | [46](https://github.com/snownico0722/PaperTodo/issues) |
| 💻 **Languages** | C# 92% · C 5% · JavaScript 1% · HTML 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `avalonedit` `csharp` `markdown` `minimalist` `notes` `todo` `windows` `wpf` `desktop` `note-taking` `productivity` `sticky-notes` |
| 🕒 **Last activity** | 2026-12-19 (yesterday) |
| 📅 **Created** | 2026-05-27 |
| 📦 **Latest release** | [v3.40](https://github.com/snownico0722/PaperTodo/releases/tag/v3.40) — 2026-10-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.6 MB |

## 📦 Recent releases

### [v4.0.0-beta2](https://github.com/snownico0722/PaperTodo/releases/tag/v4.0.0-beta2) — PaperTodo v4.0.0-beta2 _(pre-release)_
<sub>2026-11-18 · 1mo ago</sub>

> 这是一个测试版，可能存在很多问题、bug。
> This is a beta version; it may contain many issues and bugs.
> <details>
> <summary>简体中文更新日志</summary>
> **多工作区**
> - **多工作区管理与切换**：支持最多创建 5 个独立工作区，各工作区的纸片、图片与插件状态独立存储。
> …

### [v3.40](https://github.com/snownico0722/PaperTodo/releases/tag/v3.40) — PaperTodo v3.40
<sub>2026-10-20 · 2mo ago</sub>

> **纸片与胶囊**
> - **快捷关闭纸片**：展开的纸片支持 Ctrl+W 或标题栏中键关闭。
> - **「主胶囊缩短」选项**：高级设置新增该选项（默认关闭），开启后主胶囊仅显示展开/收起箭头并缩窄宽度。
> - 开启“再次点击收回”后，关联待办的纸片也可通过再次点击关联的图标再次点击隐藏。
> - 关闭普通胶囊、贴边胶囊或主胶囊后，仍保留各队列已调好的高度，仅在恢复默认设置时重置。
> - 从胶囊展开纸片时先激活窗口；若展开途中切到其他程序，动画结束不再抢回焦点，原最大化纸片会在下次激活时恢复。
> …

### [v4.0.0-beta1](https://github.com/snownico0722/PaperTodo/releases/tag/v4.0.0-beta1) — PaperTodo v4.0.0-beta1 _(pre-release)_
<sub>2026-09-15 · 3mo ago</sub>

> 这是一个测试版，可能存在很多问题、bug。
> This is a beta version; it may contain many issues and bugs.
> <details>
> <summary>简体中文更新日志</summary>
> **边缘预览与胶囊**
> - **边缘实时预览**：鼠标悬停在边缘胶囊即可浏览和操作内容，无需打开完整纸片即可即时浏览内容。
> …

### [v3.31](https://github.com/snownico0722/PaperTodo/releases/tag/v3.31) — PaperTodo v3.31
<sub>2026-08-30 · 3mo ago</sub>

> <details>
> <summary>简体中文更新日志</summary>
> **bug修复和优化**
> - **修复快捷键页恢复默认设置**：点击“恢复本页默认”后，“区分小键盘数字键”会正确恢复为默认关闭，主键盘数字与小键盘数字继续混合响应。
> - **修复 Markdown 标题内行内样式字形**：标题中的斜体、删除线和下划线会保留标题原有的粗体与自定义粗体字形，不再只保留标题字号。
> - **高级设置视觉区分**：开启高级设置后，高级选项会以轻微染色背景与边框分组显示，更容易与常用设置区分。
> …

### [v3.3](https://github.com/snownico0722/PaperTodo/releases/tag/v3.3) — PaperTodo v3.3
<sub>2026-08-23 · 4mo ago</sub>

> <details>
> <summary>简体中文更新日志</summary>
> **待办与快启**
> - **文件/文件夹快启**：待办项支持直接拖入本地文件或文件夹作为快启路径，可直接打开、打开所在位置或解除关联，路径失效时会有明显提示；快启路径与纸片关联互斥。
> - **关联任意纸片**：待办关联由仅支持笔记扩展为支持关联任意纸片（待办纸或笔记纸），无缝兼容已有笔记关联数据。
> - **已完成自动置底**：待办新增“已完成自动置底”选项，勾选完成后自动移到已完成区域末尾，取消完成时移回未完成区域末尾（开启自动清除时暂不触发）。
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [合并 #502：精简贴边胶囊的延迟预览与鼠标捕获处理](https://github.com/snownico0722/PaperTodo/commit/083d4af17484553238245f9c2dfd21cfd4fa61e2) | snownico0722 |
| 2026-12-19 | [refactor(edge): 延迟预览只替换已有胶囊内容，复用鼠标捕获释放逻辑 [ci]](https://github.com/snownico0722/PaperTodo/commit/36ad1a01e3e10a591d5e97629904149586e7ce88) | snownico0722 |
| 2026-12-19 | [合并 #501：修复切换工作区后残留贴边胶囊及点击崩溃](https://github.com/snownico0722/PaperTodo/commit/7e2311f2daa94ff4ae23f4ca832617a793883fb6) | snownico0722 |
| 2026-12-19 | [fix(edge): 工作区切换时停止旧胶囊重排并排除关闭中的纸片 [ci]](https://github.com/snownico0722/PaperTodo/commit/ec2f82c80d4223b01b6ae9e56899d4636ab96512) | snownico0722 |
| 2026-12-19 | [fix(edge): 阻止已关闭纸片继续响应胶囊输入或重建幽灵胶囊](https://github.com/snownico0722/PaperTodo/commit/0cbabeb1b46446f5166136c10be2f15d3fa560ad) | two-ade |
| 2026-12-15 | [清理普通胶囊主题颜色专项回归测试](https://github.com/snownico0722/PaperTodo/commit/5cd7269de7c079dd0cfd00f1f69c6e21db8a5fae) | snownico0722 |
| 2026-12-15 | [Merge pull request #498 from hhelibeb/fix/collapsed-capsule-theme-bru…](https://github.com/snownico0722/PaperTodo/commit/55aee0b7841f0e4dc52f8b2efe55f7be033d0ade) | snownico0722 |
| 2026-12-13 | [修复普通折叠胶囊切换主题后标题与关闭图标未刷新颜色](https://github.com/snownico0722/PaperTodo/commit/f897b8bb2cc28ccbe8ef8ab24a983f8096d6d279) | hhelibeb |
| 2026-12-12 | [优化专注计时器，支持长按加减时长、修复迷你视图贴边并默认完成关联待办 (#497)](https://github.com/snownico0722/PaperTodo/commit/232d29f72dbd01c4e11a511dd4970d29820269cb) | snownico0722 |
| 2026-12-02 | [升级 PaperTodo 的 Hosting、Markdig、MCP 和 WebView2 SDK (#491)](https://github.com/snownico0722/PaperTodo/commit/15d4ae80a106e12e604babd66620f02102c5ad4c) | snownico0722 |

[See all commits ↗](https://github.com/snownico0722/PaperTodo/commits)

## ⬇️ Get it

```bash
git clone https://github.com/snownico0722/PaperTodo.git
```
