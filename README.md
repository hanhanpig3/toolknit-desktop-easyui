<div align="center">

# ToolKnit Desktop

**本地文件工具箱 · 极简 · 可靠 · 49 个工具**

[![License](https://img.shields.io/badge/License-Apache%202.0-0f766e?style=flat-square)](LICENSE)
[![Tauri](https://img.shields.io/badge/Tauri-2.x-475569?style=flat-square)](https://tauri.app)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat-square&logo=windows&logoColor=white)]()
[![Version](https://img.shields.io/badge/Version-2.0.0-16a34a?style=flat-square)]()

</div>

---

## 项目说明

ToolKnit Desktop 是一个独立的本地文件工具箱项目。它把 PDF、PPT、图像、音频、视频、文本处理和 AI 内容工作收拢到一套简洁可靠的工具体系里。

**Local-first** — 文件始终留在本机，不上传任何数据。

### 项目渊源

本项目最初基于 [ZihangDong/toolknit-desktop](https://github.com/ZihangDong/toolknit-desktop)（T-Toolkit）进行 UI 重构。在重构过程中，项目逐步脱离了原始项目的架构和规范，形成了独立的技术方案和目录结构。

**当前状态：独立项目，不再依赖原始项目的更新节奏。**

原始项目中可用的部分（如业务逻辑模块 `*-core.js`）被保留并整合到新的架构中，但整体 UI、构建流程、目录组织均已重新设计。

---

## 目录结构

```
toolknit-desktop-easyui/        ← 项目根目录（直接克隆后的第一层）
├── src/                        # 前端源码
│   ├── main.js                 # 应用入口 · 工具注册表 · 通用渲染器
│   ├── styles.css              # 极简风格样式
│   ├── i18n.js                 # 国际化（中/英）
│   ├── locales/                # 翻译文件（zh.json / en.json）
│   └── *-core.js               # 各工具业务逻辑模块
├── src-tauri/                  # Rust 后端（Tauri 2.x）
│   ├── src/                    # Rust 源码
│   ├── resources/              # 系统工具（qpdf、whisper 等）
│   ├── icons/                  # 应用图标
│   └── tauri.conf.json         # Tauri 配置
├── cli/                        # CLI + MCP Server
├── shared/                     # 前端与 CLI 共享模块
├── public/                     # 静态资源（字体、图标）
├── index.html                  # 入口 HTML
├── package.json                # 依赖与脚本
├── vite.config.js              # Vite 构建配置
├── README.md                   # 本文件
├── CHANGELOG.md                # 更新日志
└── LICENSE                     # Apache 2.0
```

> **注意：** 克隆后源码直接在根目录下，没有嵌套的子文件夹。`npm ci` 和 `npm run dev` 直接在根目录执行即可。

---

## 功能一览

### PDF 工具
合并 · 拆分 · 转图像 · 旋转 · 加密 · 解密 · 压缩

### PPT 工具
转 PDF · 转图片 · 图片提取 · 文本提取 · 压缩 · AI 大纲 · AI 草稿

### 图像工具
格式转换 · 压缩 · 长图拼接 · 图标生成 · 配色提取

### 音频工具
格式转换 · BPM 测速 · 音频提取 · 音频剪辑

### 视频工具
格式转换 · 高清单帧 · 截取 GIF

### 文本 & AI
音视频转写 · 文本统计 · AI 润色 · AI 翻译 · AI 文档 · AI 表格

### 更多
计算器（体脂率、房贷、利息、密码）· 硬件检测（CPU、GPU、存储、网络）· 大文件清理 · 打字测试

---

## 快速开始

### 下载使用

从 [Releases](https://github.com/hanhanpig3/toolknit-desktop-easyui/releases) 下载安装包，双击运行。

### 从源码构建

```bash
# 克隆（根目录下直接是源码）
git clone https://github.com/hanhanpig3/toolknit-desktop-easyui.git
cd toolknit-desktop-easyui

# 安装依赖
npm ci

# 开发模式（浏览器预览）
npm run dev
# 打开 http://127.0.0.1:3000

# 构建桌面端（需要 Rust 工具链）
npm run tauri build
```

构建产物位于 `src-tauri/target/release/`。

---

## 技术栈

| 层 | 技术 |
|---|---|
| 前端 | 原生 JavaScript · Vite · 无框架 |
| 桌面容器 | Tauri 2.x（Rust + WebView2） |
| 文档处理 | pdf-lib · pdfjs-dist · ExcelJS · Chart.js |
| AI | DeepSeek / OpenAI 兼容 API |
| CLI / MCP | Node.js · JSON-RPC |

---

## 自定义开发

本项目的设计理念是**壳与逻辑分离**：

- **壳**（`index.html` + `styles.css` + `main.js`）提供界面框架和通用渲染器
- **逻辑**（`*-core.js`）是每个工具的独立业务模块

新增或修改工具时，只需关注对应的 `*-core.js` 文件和 `main.js` 中的 `registerTool()` 注册，UI 会自动生成。

---

## 开源协议

[Apache License 2.0](LICENSE)

---

<div align="center">
<sub>项目最初基于 <a href="https://github.com/ZihangDong/toolknit-desktop">ZihangDong/toolknit-desktop</a>（T-Toolkit）重构，现已独立发展。</sub>
</div>
