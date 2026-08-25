# ToolKnit Desktop

> 极简风格的本地文件工具箱 — 49 个工具，一个界面。

## 简介

ToolKnit Desktop 是一个面向 Windows 的本地文件工作台。它把 PDF、PPT、图像、音频、视频、文本处理和 AI 内容工作收拢到一套简洁可靠的工具体系里。

- **Local-first** — 文件留在本机，不上传任何数据
- **极简 UI** — Tkinter 风格界面，零装饰，功能即界面
- **49 个工具** — 覆盖 11 个分类，开箱即用
- **中英文切换** — 内置完整国际化

## 截图

简洁的侧栏导航 + 工具网格布局，点击工具即可进入操作界面。

## 快速开始

### 方式一：直接运行 exe

从 Release 下载 `toolknit-desktop.exe`，双击即可运行，无需安装。

### 方式二：从源码构建

**环境要求：**
- Windows 10/11
- Node.js 20.12.0+
- Rust stable（构建桌面端时需要）

```powershell
git clone https://github.com/hanhanpig3/toolknit-desktop-easyui.git
cd toolknit-desktop-easyui\toolknit-desktop
npm ci
npm run tauri build
```

产物位于 `src-tauri\target\release\toolknit-desktop.exe`。

### 开发模式

```powershell
cd toolknit-desktop
npm ci
npm run dev
```

打开 `http://127.0.0.1:3000`。

## 工具列表

| 分类 | 工具 |
|---|---|
| **PDF 工具** | 合并、拆分、转图像、旋转、加密、解密、压缩 |
| **PPT 工具** | 转 PDF、转图片、图片提取、文本提取、压缩、AI 大纲、AI 草稿 |
| **图像工具** | 格式转换、压缩、长图拼接、图标生成、配色提取 |
| **音频工具** | 格式转换、BPM 测速、音频提取、音频剪辑 |
| **视频工具** | 格式转换、高清单帧、截取 GIF |
| **文本工具** | 音视频转写、文本统计、文本格式化 |
| **计算器** | 体脂率、时间戳、房贷、利息、密码生成 |
| **AI 工具** | 文字润色、智能翻译、文档生成、表格生成 |
| **硬件工具** | 整机概览、CPU/内存、GPU、主板、存储、网络、电源 |
| **创意工具** | 打字测试 |
| **清理工具** | 大文件扫描清理 |

## 技术栈

- **前端**：原生 JS + Vite（无框架）
- **桌面容器**：Tauri 2.x（Rust + WebView2）
- **文档处理**：pdf-lib、pdfjs-dist、ExcelJS
- **AI**：DeepSeek / OpenAI 兼容 API
- **CLI/MCP**：Node.js，可作为 AI Agent 工具调用

## 项目结构

```
toolknit-desktop/
├── src/                  # 前端源码
│   ├── main.js           # 应用入口 + 工具注册表
│   ├── styles.css        # 样式
│   ├── i18n.js           # 国际化
│   ├── locales/          # 翻译文件
│   └── *-core.js         # 各工具业务逻辑
├── src-tauri/            # Rust 后端
├── cli/                  # CLI + MCP Server
├── shared/               # 前端与 CLI 共享模块
└── index.html            # 入口 HTML
```

## 开源协议

[Apache License 2.0](LICENSE)

## 致谢

本项目基于 [ZihangDong/toolknit-desktop](https://github.com/ZihangDong/toolknit-desktop) 进行 UI 重构开发，感谢原作者 [董子航 (Zihang Dong)](https://github.com/ZihangDong) 的开源贡献。
