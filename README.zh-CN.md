# Fulu Viewer

[English](README.md) | [中文](README.zh-CN.md)

轻快、清爽的 **Windows 图片查看器**。

基于 Avalonia / .NET 9 打造，NativeAOT 自包含，启动快、占用小，支持主流图片、RAW、HDR 与实况照片。

> 本仓库**仅用于分发成品与收集反馈**，**不含源码**（源码为闭源，私有维护）。

**主页：** https://misoramelo.github.io/FuluViewer/zh/

---

## 下载

- **最新版：** https://github.com/misoramelo/FuluViewer/releases/latest
- **全部版本：** https://github.com/misoramelo/FuluViewer/releases

**运行环境：** Windows 10 / 11 · 64 位 · 自包含，无需安装 .NET 运行时

使用说明：下载 zip 后解压，双击 `Fulu.exe` 即可运行。

---

## 功能

- **极速启动** — NativeAOT 编译，冷启动约 250–440ms，是普通 JIT 版的 4–5 倍快；首图优先解码，打开即看。
- **全格式支持** — 内置 JPEG / HEIC / JPEG XL / 相机 RAW / PNG / APNG / GIF / WebP / TIFF 等解码，并支持同目录视频播放。
- **HDR 真实高光** — 支持在 HDR / EDR 显示器上呈现 Ultra HDR JPEG、Apple HDR HEIC、PQ/HLG HEIC、JPEG XL 与 HDR PNG 的真实高光，SDR 屏幕自动回退。
- **实况照片（Live）** — 支持查看 iPhone Live Photo 与 Android Motion Photo，默认显示静帧，点击实况按钮或按 `L` 播放动态画面。
- **直接浏览 ZIP** — 把 ZIP 当相册打开，无需解压；嵌套图片也能像普通文件夹一样浏览。
- **幻灯片播放** — 按 `F5` 启动，支持自定义切换间隔、过渡动效、循环/随机、自动全屏，并可选择包含视频完整播放。
- **裁剪与轻量标注** — 内置裁剪与悬浮标注工具（矩形、箭头、画笔、马赛克/模糊、文字），一键复制或另存导出且不改动原图。
- **高效看图体验** — 支持 `Ctrl+V` 剪贴板直接看图、文件夹变更实时同步、窗口置顶、星标收藏与筛选，以及将当前图片或同名 RAW 转交 Photoshop / Lightroom 等外部程序打开。
- **清爽可定制** — 现代深色/浅色界面，支持自定义主题包；免费闭源软件，无广告无捆绑。

---

## 界面预览

### 单图浏览

![Fulu Viewer 单图浏览](res/main.png)

### 缩略图画廊

![Fulu Viewer 缩略图画廊](res/gallery.jpg)

---

## 反馈与问题

遇到问题或有建议？

- **GitHub Issues：** https://github.com/misoramelo/FuluViewer/issues/new
- **邮件：** misoramelo@gmail.com

提交时请尽量包含：系统版本、操作步骤、预期与实际表现、相关截图。

---

## 说明

Fulu Viewer 为闭源免费软件 · © 2026 · 保留所有权利。

源码不开源，成品通过 [Release](https://github.com/misoramelo/FuluViewer/releases) 分发。
