# Fulu Viewer

[English](README.md) | [中文](README.zh-CN.md)

A fast, clean **Windows image viewer**.

Built with Avalonia / .NET 9. NativeAOT self-contained — quick to launch, light on resources, with support for mainstream formats, RAW, HDR, and Live Photos.

> This repository is for **binary distribution and feedback only**. It does **not** contain source code (closed-source, privately maintained).

**Homepage:** https://misoramelo.github.io/FuluViewer/

---

## Download

- **Latest release:** https://github.com/misoramelo/FuluViewer/releases/latest
- **All releases:** https://github.com/misoramelo/FuluViewer/releases

**Requirements:** Windows 10 / 11 · 64-bit · Self-contained — no .NET runtime install required

How to use: download the zip, extract it, then double-click `Fulu.exe`.

---

## Features

- **Instant startup** — NativeAOT build; cold start around 250–440ms (4–5× faster than a typical JIT build), with first-image priority decoding.
- **Broad format support** — Built-in JPEG / HEIC / JPEG XL / Camera RAW / PNG / APNG / GIF / WebP / TIFF decoding, plus in-folder video playback.
- **True HDR display** — Renders true highlights on HDR / EDR displays for Ultra HDR JPEG, Apple HDR HEIC, PQ/HLG HEIC, JPEG XL, and HDR PNG, with automatic SDR fallback.
- **Live Photos** — Supports iPhone Live Photos and Android Motion Photos. Displays the still frame by default; click the Live badge or press `L` to play motion.
- **Browse ZIP albums** — Open a ZIP as an album with no extracting required. Nested images work like a normal folder.
- **Slideshow mode** — Press `F5` to configure interval, transitions, loop/shuffle, auto fullscreen, and optional full video playback.
- **Crop & quick annotations** — Crop and annotate with rectangles, arrows, freehand brush, mosaic/blur, and text. Copy or export without modifying the original file.
- **Productive workflow** — Paste images directly from clipboard (`Ctrl+V`), live folder sync, always-on-top, star ratings & filtering, and "Open with" handoff for the current image or matching RAW file (e.g. Photoshop, Lightroom).
- **Clean & customizable** — Modern dark/light UI with custom theme pack support. Free closed-source software for personal use — no ads, no bundling.

---

## Preview

### Image view

![Fulu Viewer showing a single image](res/main.png)

### Gallery

![Fulu Viewer thumbnail gallery](res/gallery.jpg)

---

## Feedback & issues

Found a bug or have a suggestion?

- **GitHub Issues:** https://github.com/misoramelo/FuluViewer/issues/new
- **Email:** misoramelo@gmail.com

Please include: OS version, steps to reproduce, expected vs actual behavior, and screenshots if relevant.

---

## License / distribution

Fulu Viewer is free closed-source software · © 2026 · All rights reserved.

Source code is not open; binaries are distributed via [Releases](https://github.com/misoramelo/FuluViewer/releases).
