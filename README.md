<div align="center">

# ToolKnit Desktop

**本地文件工具箱 · 极简 · 可靠 · 49 个工具**

[![License](https://img.shields.io/badge/License-Apache%202.0-0f766e?style=flat-square)](LICENSE)
[![Tauri](https://img.shields.io/badge/Tauri-2.x-475569?style=flat-square)](https://tauri.app)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat-square&logo=windows&logoColor=white)]()
[![Version](https://img.shields.io/badge/Version-2.0.0-16a34a?style=flat-square)]()

</div>

---

ToolKnit Desktop 把 PDF、PPT、图像、音频、视频、文本处理和 AI 内容工作收拢到一套简洁可靠的工具体系里。

**Local-first** — 文件始终留在本机，不上传任何数据。

## 功能一览

<table>
<tr>
<td width="50%">

**PDF 工具**
- 合并 / 拆分 / 转图像
- 旋转 / 加密 / 解密
- 压缩

**PPT 工具**
- 转 PDF / 转图片
- 图片提取 / 文本提取
- 压缩 / AI 大纲 / AI 草稿

**图像工具**
- 格式转换 / 压缩
- 长图拼接 / 图标生成
- 配色提取

</td>
<td width="50%">

**音频工具**
- 格式转换 / BPM 测速
- 音频提取 / 音频剪辑

**视频工具**
- 格式转换 / 高清单帧
- 截取 GIF

**文本 & AI**
- 音视频转写 / 文本统计
- AI 润色 / 翻译 / 文档 / 表格

**更多**
- 计算器（体脂率、房贷、利息、密码）
- 硬件检测（CPU、GPU、存储、网络）
- 大文件清理 / 打字测试

</td>
</tr>
</table>

## 快速开始

### 下载使用

从 [Releases](https://github.com/hanhanpig3/toolknit-desktop-easyui/releases) 下载安装包，双击运行。

### 从源码构建

```bash
# 克隆仓库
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

## 项目结构

```
toolknit-desktop-easyui/
├── src/                  # 前端源码
│   ├── main.js           # 应用入口 · 工具注册表 · 通用渲染器
│   ├── styles.css        # 极简风格样式
│   ├── i18n.js           # 国际化（中/英）
│   ├── locales/          # 翻译文件
│   └── *-core.js         # 各工具业务逻辑
├── src-tauri/            # Rust 后端（Tauri）
├── cli/                  # CLI + MCP Server（AI Agent 工具）
├── shared/               # 前端与 CLI 共享模块
├── public/               # 静态资源
├── index.html            # 入口 HTML
├── package.json          # 依赖与脚本
├── vite.config.js        # Vite 构建配置
└── LICENSE               # Apache 2.0
```

## 技术栈

| 层 | 技术 |
|---|---|
| 前端 | 原生 JavaScript · Vite · 无框架 |
| 桌面容器 | Tauri 2.x（Rust + WebView2） |
| 文档处理 | pdf-lib · pdfjs-dist · ExcelJS · Chart.js |
| AI | DeepSeek / OpenAI 兼容 API |
| CLI / MCP | Node.js · JSON-RPC |

## 特性

- **极简 UI** — Tkinter 风格，零装饰，功能即界面
- **49 个工具** — 11 个分类，覆盖日常文件工作
- **中英文切换** — 内置完整国际化
- **通用渲染器** — JSON Schema 驱动，新增工具只需注册
- **CLI + MCP** — 可作为 AI Agent 工具调用

## 开源协议

[Apache License 2.0](LICENSE)

---

<div align="center">
<sub>基于 <a href="https://github.com/ZihangDong/toolknit-desktop">ZihangDong/toolknit-desktop</a> 开源项目构建</sub>
</div>
