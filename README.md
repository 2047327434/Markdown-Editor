# ✨ Markdown 编辑器

一款基于 **Glassmorphism（玻璃态）** 设计风格的在线 Markdown 编辑器，单文件即可运行，无需后端依赖。

![预览图](https://img.shields.io/badge/状态-已完成-brightgreen) ![license](https://img.shields.io/badge/license-MIT-blue) ![html](https://img.shields.io/badge/单文件-HTML-orange)

## 🖼 预览

> 采用 iOS 26 风格的毛玻璃界面，配合动态渐变背景光球，沉浸式写作体验。

## 🎯 功能特性

| 功能 | 说明 |
|------|------|
| 📝 实时预览 | 左右分栏，编辑即渲染，所见即所得 |
| 🎨 玻璃态 UI | 毛玻璃面板 + 动态渐变背景光球 |
| 🔧 丰富工具栏 | 标题 / 加粗 / 斜体 / 删除线 / 代码 / 列表 / 任务 / 引用 / 链接 / 图片 / 表格等 |
| ⌨️ 键盘快捷键 | `Ctrl+B` 加粗 / `Ctrl+I` 斜体 / `Ctrl+S` 保存 / `Ctrl+P` 预览 / `Tab` 缩进 |
| 👁 三种视图 | 分栏视图 / 纯编辑 / 纯预览，一键切换 |
| 📤 多格式导出 | 支持导出为 `.md` / `.html` / `.txt` |
| 📊 实时统计 | 字符数、行数、字数（中英文混合统计） |
| 💾 自动保存 | 内容自动存储到 localStorage，刷新不丢失 |
| 🔄 同步滚动 | 编辑区与预览区滚动联动 |
| 🎨 代码高亮 | 基于 highlight.js，支持多语言语法高亮 |

## 🚀 使用方式

1. 下载 `markdown-editor.html`
2. 用浏览器直接打开即可使用

> 无需安装任何依赖，无需服务器，双击即用。

## ⌨️ 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + B` | 加粗 |
| `Ctrl + I` | 斜体 |
| `Ctrl + S` | 保存到本地 |
| `Ctrl + P` | 切换预览模式 |
| `Tab` | 插入缩进 |

## 🛠 技术栈

- **HTML5 + CSS3 + JavaScript** — 纯原生，零框架依赖
- [Marked.js](https://github.com/markedjs/marked) — Markdown 解析
- [highlight.js](https://github.com/highlightjs/highlight.js) — 代码语法高亮
- Google Fonts — Inter + JetBrains Mono

## 📂 项目结构

```
Markdown-Editor/
└── markdown-editor.html   # 单文件，包含全部代码
```

## 📄 License

MIT License © 2026
