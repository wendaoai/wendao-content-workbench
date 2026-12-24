<div align="center">

<img src="assets/fox-logo.webp" alt="Huwen Logo" width="88" />

# Huwen · 狐文

**Multi-Platform AI Writing, Viral Breakdown, De-AI Refinement, Smart Formatting & Visual/Video Creation Workbench**

A local-first desktop workbench for WeChat Official Accounts, Toutiao long-form articles, Weitoutiao, Xiaohongshu, Zhihu, and multi-account creators (macOS & Windows).

[简体中文](./README.md) | **English**

[![Latest Release](https://img.shields.io/github/v/release/wendaoai/wendao-content-workbench?label=Release&style=flat-square&color=167D8D)](https://github.com/wendaoai/wendao-content-workbench/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/wendaoai/wendao-content-workbench/total?label=Downloads&style=flat-square&color=07C160)](https://github.com/wendaoai/wendao-content-workbench/releases)
[![Stars](https://img.shields.io/github/stars/wendaoai/wendao-content-workbench?label=Stars&style=flat-square&color=D99428)](https://github.com/wendaoai/wendao-content-workbench/stargazers)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-2F363D?style=flat-square)](https://www.asfop.top/en/#download)
[![UI](https://img.shields.io/badge/UI-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-8B5CF6?style=flat-square)](./README.md)

[![GoFrame v2](https://img.shields.io/badge/GoFrame-v2-00ADD8?style=flat-square&logo=go&logoColor=white)](https://goframe.org/)
[![Wails v2](https://img.shields.io/badge/Wails-v2-DF0000?style=flat-square)](https://wails.io/)
[![React 19](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-Local%20Storage-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

[Official Website](https://www.asfop.top/en/#download) · [GitHub Releases](https://github.com/wendaoai/wendao-content-workbench/releases/latest) · [GitCode Releases](https://gitcode.com/wendao-ai/wendao-ai-updates/releases) · [Gitee Mirror](https://gitee.com/wendaoai/wendao-content-workbench/releases) · [All Features](https://www.asfop.top/en/features/) · [Changelog](https://www.asfop.top/en/updates/) · [Help Docs](https://ccnczqdy0ar6.feishu.cn/wiki/KcBAwnmFJiugFtkgIqlcccr3nPg) · [Issues](https://github.com/wendaoai/wendao-content-workbench/issues)

</div>

<br />

![Huwen v0.0.261 Creator Workbench showing platforms, writing skills, model selection, and saved topics](assets/screens/v261-en-home.webp)

> Screenshots on this page come from **v0.0.261** (with the AI Detection workspace from **v0.0.236**). Feature descriptions reflect the latest release and official desktop plugins.

[Workflow in English](https://www.asfop.top/en/#workflow) · [中文创作流程](https://www.asfop.top/#workflow)

---

## Why Huwen

| Pillar | Highlights |
| --- | --- |
| **Multi-Platform Creator Workflow** | Built for **WeChat Official Accounts (articles & image posts), Toutiao long-form articles, Weitoutiao, Xiaohongshu visual notes, Zhihu, Baijiahao, and Weibo reference workflows**, plus a configurable 19-platform Account Matrix. |
| **Local-First & Multi-Tab Desktop** | Native desktop app powered by Wails v2, GoFrame v2, React 19, and SQLite. Drafts, knowledge bases, version history, media assets, and canvas projects stay on your machine, with up to 8 concurrent workspace tabs in one window. |
| **Research, Breakdown & Series Intelligence** | Combine platform hotboards, RSS/Atom feeds, two-stage creator subscription inboxes (including WeRead sync for WeChat history), viral breakdowns, Series trend fission, and the official **Weitoutiao Viral Knowledge Base** plugin. |
| **Bring Your Own Models & Plugin Ecosystem** | Connect DeepSeek, OpenAI, Claude, Gemini, OpenRouter, or custom gateways directly—or install official v4 desktop plugins for cloud model providers, research feeds, search engines, theme packs, and external MCP tools. |

---

## End-to-End Content Workflow

| Step | Stage | What You Can Do |
| :---: | --- | --- |
| **01** | **Discover & Research** | Track platform hotboards, multi-source event radar, marketing calendars, RSS/Atom feeds, creator subscription inboxes, and multi-platform viral rankings. |
| **02** | **Draft & Reference** | Select WeChat, Toutiao long-form, Weitoutiao, or Xiaohongshu on the Home Composer; attach `@` knowledge base notes, images, and web search, or start a four-platform Reference Creation workflow (WeChat / Toutiao / Xiaohongshu / Weibo) or blank article. |
| **03** | **Title, Review & Refine** | Iterate headlines in the standalone **Title Studio**, run a configurable **Multi-Role Review Panel**, apply per-block De-AI refinement (*Expression Cleanup*, *Natural Expression*, *Deep De-AI*), and run Tencent Zhuque AI detection, content rule scans, and prohibited-word checks. |
| **04** | **Format & Visuals** | Preview 40+ WeChat themes (with LAN phone QR preview), branch into Xiaohongshu visual notes & Note Plans, knowledge cards, multi-page editable posters, and WeChat/Douyin sticker packs. |
| **05** | **Canvas & Video** | Organize visual assets, product marketing sets, and multi-version image nodes on Infinite Canvas; turn articles or PDF/PPTX documents into editable motion videos, edit multi-track timelines in Media Studio, or direct 3D scenes. |
| **06** | **Matrix & Handoff** | Manage multi-platform accounts with QR onboarding, schedule recurring drafts (`Asia/Shanghai`), push WeChat/Toutiao/Weitoutiao drafts, hand off via the Browser Publish Assistant, and track WeChat ad revenue. |

---

### 01 · Multi-Platform Writing, Reference Creation & Series Fission

Switch natively on the Home Composer between **WeChat Official Account articles/image posts, Toutiao long-form articles, Weitoutiao micro-posts, and Xiaohongshu notes**, automatically matching built-in writing and title skills (*Huwen General Writing*, *Huwen Toutiao Article*, *Huwen Weitoutiao*, and Toutiao/WeChat title skills)—or open a blank article without AI.

- **Context & Web Research**: Type `@` in the composer to search and attach local Knowledge Base and Reference Library note cards, batch-toggle images between AI vision reading and direct illustration, and enable web search (Alibaba Cloud, Bing, SearXNG, or Tencent Cloud Yuanbao plugin) with preserved citations.
- **Four-Platform Reference Workflows**: Import benchmark articles or posts from **WeChat, Toutiao, Xiaohongshu, Weibo, or Xiumi** to extract structure, visual styling, and source imagery for guided creation.
- **Series Workspace & Trend Fission**: Maintain per-series personas, writing/avoidance rules, entity dossiers, quote banks, and opening formulas. Batch-analyze benchmark hits in the background, compare hits against misses, and branch one trending topic into multiple ready-to-write angles.

> [AI Article Writing](https://www.asfop.top/en/features/ai-writing/) · [Series Writing](https://www.asfop.top/en/features/series-writing/) · [Creation Templates & Skills](https://www.asfop.top/en/features/creation-templates/)

![Huwen v0.0.261 article editor with the source on the left and live preview on the right](assets/screens/v261-en-editor.webp)

---

### 02 · Weitoutiao Viral Knowledge Base (Official Plugin)

Available via **Resource Market → Plugins** (`huwen.weitoutiao-kb`, v4 desktop plugin with background daemon), purpose-built for Weitoutiao and short-form creator workflows:

- **Multi-Platform Rankings & Auto-Collection Strategies**: Browse 5 ranking boards (Hot Topics, All-Platform Viral, Low-Follower Viral, Featured Picks, and Creator Rankings) across **Toutiao, Baijiahao, Weibo, Xiaohongshu, Bilibili, and Kuaishou**. Save filter presets as scheduled or smart-frequency strategies with deduplication and 72-hour observation-pool promotion.
- **9-Dimension Viral Breakdown & Continuous Learning**: Background queues dissect viral hits into structural skeletons, hook techniques, slot-based opening templates, structural templates, 3-stage **Event Handbooks** (outbreak / debate / follow-up), and niche profiles, with sampling QA and legacy database migration.
- **Smart Writing Workbench & Model Failover**: Auto-prepared daily topics, manual trend writing, article repurposing, one-click web research, Toutiao top-comment analysis, knowledge recipe matching, 3 draft styles, opening scoring with similarity warnings, fact verification, and one-click saving to Huwen Weitoutiao drafts. Splits fast/strong models with automatic multi-model fallback, cooldown recovery, token usage billing, and hot SQLite backups.

---

### 03 · Hotspots, Knowledge Base & Multi-Platform Creator Subscriptions

Aggregate platform hotboards (with niche, keyword, and exclusion filters), multi-source Event Radar with timelines and trend charts, marketing calendars, RSS/Atom feeds, Creation Canhot ranking imports, and the NewsBing plugin.

- **Unified Knowledge Base & Reference Library**: Browse by list, gallery, or timeline across nested personal folders and series libraries. Includes cross-library search dialogs, local folder sync, SQLite FTS5 hybrid search, optional vector semantic search/reranking, read-only IMA knowledge base binding, PDF page/OCR indexing, and on-demand local Whisper transcription for videos.
- **Creator Subscriptions & WeRead Sync**: Paste shared links or snippets from **WeChat, Toutiao, Xiaohongshu (with nested comments), Douyin, Bilibili, YouTube, and WeChat Channels** (via Yuanbao QR login). Follow creators in a two-stage subscription inbox (titles first, fetch full text or auto-breakdown on demand), and connect **WeRead via QR code** to sync historical WeChat Official Account articles with original/dark/plain-text reading modes.

> [Hotspots & Topic Discovery](https://www.asfop.top/en/features/topic-planning/) · [Assets & Knowledge Base](https://www.asfop.top/en/features/assets-knowledge/)

![Huwen v0.0.261 Trends and Topics showing section filters, reporting trends, and event clusters](assets/screens/v261-en-hotspots.webp)

---

### 04 · Title Studio, Multi-Role Review, De-AI Refinement & Compliance

- **Standalone Title Studio & Multi-Role Review Panel**: Refine titles across turns with platform-specific skills, or run a configurable review panel (reader, challenger, responder, chief editor) whose paragraph-anchored suggestions can be accepted, dismissed, or queried before saving as a new version.
- **Standalone AI Detection & Direct Polishing**: Paste text or import **TXT, Markdown, Word (DOCX), HTML, or text-layer PDF** to run Tencent Zhuque AI detection on demand—or run direct block/full-article polishing without detection first. Edit flagged segments in place, track per-block score deltas, and restore better versions if a rewrite rebounds.
- **Three Built-In De-AI Skills & Compliance Checks**: Combine *Expression Cleanup*, *Natural Expression*, and *Deep De-AI* for stubborn flagged paragraphs, alongside independent Quality Review, local Content Rule / Recommendation Risk checks with a manual pre-publish checklist, and local/third-party prohibited-word checks. Neither polishing nor detection guarantees fixed human rates.

> [Section Refinement](https://www.asfop.top/en/features/article-rewrite/) · [AI Content Detection](https://www.asfop.top/en/features/ai-detection/) · [Quality Review](https://www.asfop.top/en/features/quality-review/) · [Content Checks](https://www.asfop.top/en/features/content-checks/)

![Huwen v0.0.236 AI Detection and Section Refinement: segment inspection and per-block polishing](assets/screens/v236-en-ai-detection.webp)

![Huwen v0.0.261 Skill Management showing the built-in catalog, use filters, and skill details](assets/screens/v261-en-skills.webp)

---

### 05 · Smart Formatting, Xiaohongshu Visuals, Infinite Canvas & Video

- **WeChat Smart Formatting & Phone QR Preview**: Apply 40+ curated themes (including subtle paper textures and lightweight motion) or custom imported templates, compare multi-round random trios, fine-tune with AI, and scan a LAN QR code to preview formatted posts on your phone.
- **Xiaohongshu Notes, Editable Posters & Unified Layer Editor**: Turn drafts into Xiaohongshu visual notes via step-by-step **Note Plans**, use the Xiaohongshu Long-Text Layout plugin, or design knowledge cards, handwritten pages, and multi-page posters with editable text, images, charts, tables, QR codes, guides, and PNG/JPG/PDF/long-image/9-grid export.
- **Infinite Canvas & AI Image Studio**: Manage projects in a dual-pane gallery with multi-version image nodes, reusable workflow templates, physical-scale-aware Product / Model / Scene / Image Template asset libraries, AI stickers (WeChat & Douyin specs), HD wallpapers, and the **Image to Live Photo** plugin.
- **Video Creation, Document-to-Video & Media Studio**: Convert articles or **PDF/PPTX decks** (with scanned-page recognition and editable chart/flowchart shots) into native motion videos (sketch, sand-art, warm-gold cards, black-red fast cut, gold-line reveal) and refine storyboards on Infinite Canvas. Media Studio (Beta) adds multi-track timeline editing, AI upscaling, local Eagle search, consistent characters, authorized voice cloning, 3D Director Stage, and Infographic Series.

> [Smart Formatting](https://www.asfop.top/en/features/wechat-layout/) · [Xiaohongshu Visuals](https://www.asfop.top/en/features/xiaohongshu/) · [Infinite Canvas](https://www.asfop.top/en/features/canvas/) · [AI Image Studio](https://www.asfop.top/en/features/image-studio/) · [Layer Motion & Video](https://www.asfop.top/en/features/motion-graphics/)

![Huwen v0.0.261 Infinite Canvas project list organized by platform](assets/screens/v261-en-canvas-poster.webp)

![Huwen v0.0.261 Creation Hub showing the image prompt, reference image controls, and model selector](assets/screens/v261-en-image-gallery.webp)

---

### 06 · Account Matrix, Multi-Platform Handoff & Plugin Ecosystem

Manage accounts across a configurable **19-platform catalog** (WeChat Official Accounts, Toutiao, Xiaohongshu, Zhihu, Baijiahao, Weibo, Bilibili, Douyin, Kuaishou, WeChat Channels, CSDN, Juejin, and more) with Excel/clipboard batch import, WeChat public search, QR onboarding for **WeChat, Xiaohongshu, Toutiao, Zhihu, and Baijiahao**, scheduled draft creation (`Asia/Shanghai`), and WeChat traffic ad-revenue reports.

- **Draft Push & Browser Publish Assistant**: Push WeChat drafts via direct or relay channels with pre-push image compression; sign into Toutiao via QR to push Toutiao articles and Weitoutiao drafts; use the **Chrome / Edge / Firefox Publish Assistant** to fill editors for **WeChat, Toutiao long-form, Weitoutiao, Zhihu, and Xiaohongshu personal notes**, assist WeChat/Douyin sticker submission, and collect product info from Xiaohongshu/Taobao/Tmall/Pinduoduo. The extension never auto-logs in or clicks publish—final confirmation always stays with the author.
- **Desktop Plugins v4, Plugin Studio & MCP**: Install official plugins or local ZIPs for content workflows, cloud model channels (Qiniu, SiliconFlow, Alibaba Bailian, Tencent TokenHub, UCloud, Gemini Relay, Codex Relay, Agnes, Dots), Yuanbao web search, theme packs, and startup animations. Build and hot-reload custom plugins in **Plugin Studio** (or generate and test them via Companion chat), and connect external **MCP tools (MCP Client)**.

> [Account Matrix & Operations](https://www.asfop.top/en/features/account-operations/) · [Draft Push & Handoff](https://www.asfop.top/en/features/publishing/) · [Scheduled Creation](https://www.asfop.top/en/features/scheduled-writing/) · [Companion Assistant](https://www.asfop.top/en/features/companion/)

![Huwen v0.0.261 account matrix showing sample accounts, linked series, and sign-in status](assets/screens/v261-en-accounts.webp)

---

## More Capabilities

<details>
<summary><strong>Companion Assistant, Native Agent & Open Interfaces</strong></summary>

- **Docked Assistant & Companion Chat**: Search public web pages, inspect workspace knowledge and series context, create real drafts, mount writing skills with `@`, manage accounts/series, generate images and edit covers in the layer editor, create motion/cloud video tasks, and draft/test desktop plugins inside chat.
- **Native Agent & Open Interfaces**: Preview production plans, timeline edits, and expert critiques before applying; exposes HTTP, CLI, and MCP interfaces with resumable task receipts.

</details>

<details>
<summary><strong>Resource Market, On-Demand Engines & Local Utilities</strong></summary>

- **Content Library & Portable Bundles**: Scroll-paginated catalog of all articles, visual designs, canvases, HTML files, images, videos, and social copy with version history, Markdown/HTML export, and portable media project ZIPs.
- **Resource Market & On-Demand Engines**: Browse or download offline ZIP packs for prompts, writing skills, layout/image templates, fonts (Huwen ships without bundled fonts), audio, and Lottie animations. Heavy frontend/runtime engines (PDF parsing, canvas auto-layout, Mermaid, 3D Director Stage, Whisper) download on demand to keep the main installer compact.
- **Local Toolbox**: Unified Download Center, batch Smart Compression, ZIP/RAR/7z extraction, multi-tab workspace (up to 8 tabs), and Model Usage analytics.

> [Content Library](https://www.asfop.top/en/features/content-library/) · [Resource Market](https://www.asfop.top/en/features/resource-center/) · [Export & Download Center](https://www.asfop.top/en/features/export-download/)

</details>

---

## Quick Start

### 1. Download & Install

Visit the [Official Download Page](https://www.asfop.top/en/#download) or release mirrors to pick your OS and architecture:

| Platform | Architecture | Package | Installation |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon / Intel (x64) | `.dmg` | Open the DMG and drag **Huwen** into **Applications** |
| **Windows** | x64 (Intel / AMD) / ARM64 | `.exe` installer, `.msi`, or portable `.zip` | Run `.exe` / `.msi` (preserves user data on uninstall), or extract the portable `.zip` and launch `狐文.exe` |

- **Download Channels**: [Official Site](https://www.asfop.top/en/#download) · [GitHub Releases](https://github.com/wendaoai/wendao-content-workbench/releases/latest) · [GitCode Releases](https://gitcode.com/wendao-ai/wendao-ai-updates/releases) · [Gitee Releases](https://gitee.com/wendaoai/wendao-content-workbench/releases)
- **macOS First Launch Note**: If an unnotarized test build is blocked on first launch, open **System Settings → Privacy & Security**, locate Huwen, and click **Open Anyway**.

### 2. Configure AI Services

Open **Settings → AI Services** to connect DeepSeek, OpenAI, Claude, Gemini, OpenRouter, or compatible gateways—or install official cloud-provider model plugins from **Resource Market → Plugins**. Usage, quotas, and billing for models, search, media generation, and external detection follow each provider's terms.

> [Model & Desktop Settings](https://www.asfop.top/en/features/model-settings/)

![Huwen v0.0.261 AI Services showing default models, configured services, and official trials](assets/screens/v261-en-settings.webp)

### 3. Optional: Browser Publish Assistant

Available for **Chrome, Edge, and Firefox** with managed-directory auto-updates. Transfers titles, formatted bodies, covers, and images from Huwen into WeChat Official Account, Toutiao long-form, Weitoutiao, Zhihu, or Xiaohongshu editor pages, and assists WeChat/Douyin sticker submission and product capture.

> [Download Extension & Setup Guide](https://ccnczqdy0ar6.feishu.cn/wiki/H9Jmw1U0Oi9Ylik3jqCcbf9jnGd)

---

## Local Architecture & Privacy

```text
Wails v2 Native Desktop App
  ├── Embedded React 19 Bilingual UI (English / 简体中文)
  ├── Local GoFrame v2 / Go Backend Service + v4 Plugin Host
  └── Local SQLite Database & User Data Directory (content.db / backups / logs / outputs)
```

- **Local Storage**: Drafts, assets, version history, knowledge bases, and project files are stored in your system user data directory and persist across upgrades (backing up before major upgrades is still recommended).
- **External Request Boundary**: Data is sent to external providers only when you invoke a configured AI model, web search, third-party detection service, or publishing connector for that task.

---

## Feedback & License

- If Huwen helps your workflow, please consider giving us a **Star** on [GitHub](https://github.com/wendaoai/wendao-content-workbench).
- Report bugs or share suggestions in [GitHub Issues](https://github.com/wendaoai/wendao-content-workbench/issues). Include your OS, app version, and reproduction steps—**never upload API keys, account credentials, or private drafts**.
- Huwen is closed-source desktop software. This repository hosts public product documentation, release assets, and distribution metadata; application source code is not included. All rights to text, screenshots, and brand assets are reserved.

Copyright (c) 2026 Content Workbench. All rights reserved.
