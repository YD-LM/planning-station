<div align="center">

# 🗂️ 项目总规划工作台 · Planning Station (Public Edition)

**轻量、无依赖、隐私安全的静态作品集导航台与开源整理进度看板**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Responsive](https://img.shields.io/badge/Layout-Responsive-2EA043?style=flat-square)
![Zero Deps](https://img.shields.io/badge/Dependencies-Zero-6F42C1?style=flat-square)

</div>

> 将本地私有规划工具抽象为可公开展示的静态页面：**零构建、零后端、零外部 CDN、零私有数据**，用清晰的信息层级把全部 6 个公开项目、技术标签和迭代时间线集中呈现。

---

## 🖼️ 桌面端与移动端实拍预览

| 桌面端（1280px 全页） | 移动端（390px 响应式） |
| --- | --- |
| ![桌面端预览](assets/desktop-preview.png) | ![移动端预览](assets/mobile-preview.png) |

---

## ✨ 设计亮点

- **编辑室视觉语言**：暖纸底色（`#f7f6f1`）+ 克制色板 + 等宽标签 + 柔和阴影，突出信息层级而非视觉噪音。
- **真正零依赖**：单文件 [`index.html`](index.html) 即可直接双击运行或托管到 GitHub Pages。
- **无障碍与动效尊重**：适配 `prefers-reduced-motion` 与语义化 `aria-label`，在桌面 / 平板 / 手机三档断点下自适应排版。
- **隐私边界清晰**：仅公开项目名称、仓库链接与整理方法，不包含个人规划数据、账号凭证、本地数据库或聊天记录。

---

## 🛠️ 技术栈

`语义化 HTML5` · `现代 CSS Grid / Flexbox` · `响应式断点设计` · `prefers-reduced-motion` · `Playwright 截图验证` · `Git`

---

## 🚀 本地预览

直接用浏览器打开 [`index.html`](index.html)，或启动任意静态服务器：

```bash
python -m http.server 8080
# 打开 http://localhost:8080/
```

---

## 📁 目录结构

```text
.
├── index.html                 # 静态作品集规划工作台主页面
├── assets/
│   ├── desktop-preview.png    # 桌面端全页真实渲染截图
│   └── mobile-preview.png     # 移动端 390px 响应式截图
└── README.md
```

---

## 📝 迭代历程

| 时间 | 更新内容 |
| --- | --- |
| `2026-12-22` | 发布隐私安全版静态演示页，补充项目卡片、发布清单与说明文档 |
| `2026-12-23` | 补入「竞赛数学智能体 v6」（现展示全部 6 个公开项目），更新演进时间线与技术栈标签，并补充 Playwright 实拍桌面/移动端截图 |
