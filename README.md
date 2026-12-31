# DomeDuet

> DomeDuet 是一个基于 Electron 的桌面应用。  
> 项目原名 DomeAI，早期版本使用 WinUI 3 / .NET 构建，现已迁移到 Electron 架构。

[![Status](https://img.shields.io/badge/status-alpha-orange)](#)
[![Electron](https://img.shields.io/badge/Electron-Desktop-blue)](#)
[![License](https://img.shields.io/badge/license-MIT-green)](#)

## 简介

DomeDuet 是面向 `<目标用户>` 的 `<应用类型>` 桌面应用，提供：

- `<核心功能 1>`
- `<核心功能 2>`
- `<核心功能 3>`

DomeDuet 原名 DomeAI。项目最初基于 WinUI 3 架构开发，为了获得更好的跨平台能力、UI 迭代效率和 Web 生态复用能力，现已迁移到 Electron。

> 当前版本处于 `<alpha / beta / 开发中>` 阶段，功能和接口可能继续调整。

## 为什么从 WinUI 3 迁移到 Electron

迁移不是单纯的技术替换，主要考虑如下：

| 维度 | WinUI 3 版本 | Electron 版本 |
|---|---|---|
| 平台 | 主要面向 Windows | 可扩展到 Windows / macOS / Linux |
| UI 技术 | XAML + C# | HTML / CSS / TypeScript |
| 生态 | .NET / Windows App SDK | Node.js / Web 前端生态 |
| 迭代效率 | 原生体验好，但 UI 复用有限 | 前端组件化、调试和迭代更快 |
| 发布方式 | MSIX / Windows 安装包 | electron-builder / electron-forge |
| 代价 | Windows 原生集成强 | 包体和内存占用更高，需要额外注意安全边界 |

更详细的迁移记录见：

- [`docs/migration-winui3-to-electron.md`](docs/migration-winui3-to-electron.md)

## 当前状态

- 项目名称：DomeDuet
- 旧名称：DomeAI
- 当前架构：Electron + `<TypeScript / React / Vue / ...>`
- 支持平台：`Windows` / `macOS` / `Linux`（按实际填写）
- 当前阶段：`Alpha`
- 迁移状态：`主体功能已迁移 / 部分功能迁移中 / 旧版已冻结`

### 迁移进度

| 模块 | WinUI 3 旧实现 | Electron 新实现 | 状态 |
|---|---|---|---|
| 主窗口 | XAML Window | BrowserWindow | 已完成 |
| 设置页 | XAML Page | `<React/Vue 页面>` | 已完成 |
| 本地文件访问 | .NET API | Electron main process + IPC | 进行中 |
| 自动更新 | MSIX / 自定义 | electron-updater | 计划中 |
| 系统托盘 | WinUI / Windows API | Tray API | 计划中 |

## 技术栈

- Electron
- TypeScript
- `<React / Vue / Svelte>`
- `<状态管理库>`
- `<构建工具：Vite / Webpack / electron-vite>`
- `<打包工具：electron-builder / electron-forge>`
- `<测试：Vitest / Playwright>`

## 架构概览

DomeDuet 采用 Electron 常见的主进程 / 渲染进程 / preload 分离架构：

```text
┌──────────────────────────────┐
│         Renderer             │
│  UI / 页面 / 状态管理         │
└──────────────┬───────────────┘
               │ IPC
┌──────────────▼───────────────┐
│          Preload             │
│  暴露受控 API，隔离 Node      │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│        Main Process          │
│ 窗口 / 文件 / 系统 / 更新     │
└──────────────────────────────┘
