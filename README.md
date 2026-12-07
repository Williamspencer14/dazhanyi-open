# 搭展易（DaZhanYi）V12.07 · 开源版

- 仓库 / Repository：<https://github.com/Williamspencer14/dazhanyi-open>
- 在线演示（GitHub Pages）/ Live demo：<https://williamspencer14.github.io/dazhanyi-open/>

**一个 HTML 文件，用 Chrome 或 Safari 打开即可离线使用。** 无需安装、无需后端、无需外网 CDN。

- [中文说明](#中文说明)
- [English](#english)

---

## 中文说明

### 这是什么

**搭展易**（DaZhanYi）是一款面向**会展特装、会议舞美与室内展厅**的浏览器端离线 3D 空间工作台。它让不必先会 3ds Max 的平面设计与项目统筹，也能按真实毫米尺寸搭出可编辑的展台或会场方案，并导出效果图、尺寸/报馆相关图面、工程清单和常见 3D 文件。

技术要点：React + Three.js 实时渲染，带路径追踪精渲入口；工程状态主要保存在本地；提供 `window.DZY32` 扩展桥（注册模型 / 检查器 / 模板等）。本版本元数据为 `dzy-edition=employee-no-price-v1`（无内部报价与利润字段）。

自然语言排场、识图建 3D、报馆合规助手等 **Grok API 能力尚在计划中，本版本并未接入，不要写成已上线**。未配置任何 API 密钥时，核心 2D/3D 布局仍应可独立使用。

### 怎么用

- **在线演示**：直接打开 <https://williamspencer14.github.io/dazhanyi-open/>（单文件约 13 MB，首次加载需要一点时间）
- **离线使用**：下载本仓库根目录的 `index.html`，用 **Google Chrome** 或 **Safari** 双击打开，或放到本地静态服务后再打开
- 从「练习示例」模板开始改尺寸与物件

在线演示与 `index.html` 是同一个构建（SHA-256 `2bb308a4719d4e87110c60a8184077f2e6f90e9412bd6ee41907a808008c8de9`）。`THIRD_PARTY_LICENSES.md` 中提到的 `搭展易 V12.07 开源清洗稿.html` 即本仓库的 `index.html`。

界面默认语言为中文，本版本**不改变界面语言**。

工作台默认品牌占位是中性的「**示例公司**」，样板称为「**练习示例**」（例如「练习示例 · 6×6 特装半岛」）。这些不是真实客户，也不代表南京博东在界面里的商标露出。

### 许可与版权人

- 搭展易本项目代码，以及新制的中性占位图（见 `placeholders/`）：**Apache License 2.0**，全文见 `LICENSE`
- **著作权人（法定主体）**：Nanjing Bodon Information Technology Co., Ltd. / 南京博东信息科技有限公司（Copyright 2026）
- **界面默认品牌**与法定著作权人是分开的：界面用「示例公司」和「练习示例」，不要把默认样板理解成博东商标或真实项目
- 第三方字体、CC 署名模型和打包进单文件的开源库：必须同时遵守 `THIRD_PARTY_LICENSES.md`（含官方 LICENSE / 法律文本附录）

### 与旧工程的兼容说明

内部标识已从原来的品牌前缀改为中性前缀，例如 `bodonLayout` → `demoLayout`，模板 id `bodon-6x6-three` 等改为 `demo-6x6-three`。若本机已保存仍带旧 id 的工程文件，用本版本打开时**可能无法识别或无法按原模板校验**。演示请使用自带的练习示例新建工程。

### 仓库文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 离线单文件工作台（主交付，也是 GitHub Pages 首页） |
| `LICENSE` | Apache-2.0 |
| `THIRD_PARTY_LICENSES.md` | 第三方许可说明与官方全文附录 |
| `placeholders/` | 新制中性字标与屏幕占位 PNG |

### 明确不包含、也不要对外宣称的事项

- 不包含任何真实客户方案或客户数据
- 不包含博东 / BODON 商标图形与旧默认样板品牌文案（已替换为练习示例）
- 不要声称存在可访问的产品官网；不要把已失效或未恢复的域名写进对外材料
- 报馆相关功能只提供规则与尺寸方面的**辅助核对**，**不保证过审**，也不能替代报馆责任或结构/消防认证
- 不要把「开源插件生态」写成已经存在；它只是公开后的方向

---

## English

### What this is

**DaZhanYi** (搭展易) is an offline, browser-based 3D workbench for exhibition booths, conference staging, and indoor showrooms. Designers and coordinators who do not start from 3ds Max can still lay out a scheme in real millimetre units, then export presentation views, dimension / submittal-related drawings, a bill of items, and common 3D files.

It is built with React and Three.js (including a path-tracing render entry). Project state stays on the local machine. An extension bridge, `window.DZY32`, can register models, inspectors, and templates. This build is tagged `dzy-edition=employee-no-price-v1` (no internal pricing or margin fields).

**Grok API features** such as natural-language layout, image-to-3D, and a venue-submittal assistant are **planned only**. They are **not implemented** in this HTML build and must not be described as shipping. The core 2D/3D editor should work without any API key.

### How to use it

- **Live demo**: open <https://williamspencer14.github.io/dazhanyi-open/> (the single file is about 13 MB, so the first load takes a moment).
- **Offline**: download `index.html` from the repository root and open it in **Google Chrome** or **Safari** (double-click, or serve it from a local static server).
- Start from a **practice example** (“练习示例”) and edit sizes and objects.

The live demo and `index.html` are the same build (SHA-256 `2bb308a4719d4e87110c60a8184077f2e6f90e9412bd6ee41907a808008c8de9`). The file `搭展易 V12.07 开源清洗稿.html` referenced in `THIRD_PARTY_LICENSES.md` is this repository's `index.html`.

The UI language remains Chinese; the interface is not translated.

The default on-canvas brand placeholder is the neutral name **“示例公司” (Example Company)**. Stock layouts are labeled **“练习示例” (practice examples)**. These are not real clients.

### License and copyright holder

- Project code and the neutral placeholder artwork in `placeholders/`: **Apache License 2.0** (see `LICENSE`)
- **Copyright holder**: Nanjing Bodon Information Technology Co., Ltd. / 南京博东信息科技有限公司 (Copyright 2026)
- The **default UI brand** is deliberately separate from that legal copyright line: the workbench shows “示例公司” and “练习示例”, not a Bodon trademark or a live project identity
- Third-party fonts, CC-attributed models, and bundled open-source libraries are governed by `THIRD_PARTY_LICENSES.md` (including official license appendices). Those terms apply in addition to Apache-2.0.

### Compatibility with older project files

Internal identifiers were renamed, for example `bodonLayout` → `demoLayout`, and template ids such as `bodon-6x6-three` → `demo-6x6-three`. Saved projects that still use the old ids **may not load or validate** against this build. For demos, create a new project from the bundled practice examples.

### Files in this repository

| File | Description |
| --- | --- |
| `index.html` | Offline single-file workbench (main deliverable and the GitHub Pages root) |
| `LICENSE` | Apache-2.0 |
| `THIRD_PARTY_LICENSES.md` | Third-party notices and official full-text appendices |
| `placeholders/` | Neutral logo and screen placeholder PNGs |

### What this package does not include, and what not to claim

- No real client schemes and no customer records
- No Bodon / BODON trademark artwork and no old default branded template names (replaced by practice examples)
- Do not claim that an official product website is currently reachable, and do not list domains that are down or unrestored
- Venue-submittal tools only **help check** rules and dimensions; they **do not guarantee approval** and do not replace filing responsibility or structural / fire certification
- Do not describe an “open plugin ecosystem” as already existing; that is a direction after a public release
