# TalkLens
Human-centered AI conversation analysis
# 🧭 随身商业调研与痛点挖掘助手 | Field Business Discovery & Pain-Point Mining Assistant

[中文说明](#-中文说明) | [English Documentation](#-english-documentation)

---

## 🇨🇳 中文说明

### 📖 项目简介
**随身商业调研与痛点挖掘助手**是一款专为 AI 创业者、独立开发者、商业顾问及线下业务拓展人员设计的轻量级单文件 Web 应用（零依赖、纯前端 HTML + JS）。

在推动 AI 落地实体经济的过程中，最大的障碍往往不是技术本身，而是**信息不对称**——懂技术的人不熟悉传统行业的真实工作流，而线下商户老板又很难直接用“AI 语言”描述自己的业务痛点。本工具利用大语言模型（Gemini API），输入任意行业、产品或具体门店名称，即可瞬间生成一套**带“行业黑话”且直击业务痛点的四阶段现场沟通话术**，并内置本地化调研知识库，帮你把每一次进店交流沉淀为独家商业数据资产。

### ✨ 核心功能
- **🌐 中英双语一键切换**：支持中文与英文界面、预设案例、AI 生成话术及导出文档的无缝切换，同时适配国内线下商业调研与海外市场考察。
- **🎯 四阶段实战沟通话术生成**：
  1. **破冰与建立信任**：用接地气的行业黑话切入，快速消除老板防备心。
  2. **核心业务流程深挖**：聚焦“获客 -> 报价 -> 采购/库存 -> 交付/售后”中的高频重复人工环节。
  3. **隐性痛点与成本探测**：挖掘老板每天耗费大量时间却习以为常的“隐性失血点”。
  4. **AI 提效切入与试探**：将技术方案翻译成“省人工、少出错、多回头客”的大白话试探合作意向。
- **🔍 “听什么信号”实战提示**：每道问题均附带观察要点，帮你在老板的抱怨和原话中精准识别真实付费痛点（区分“伪痛点”与“强痛点”）。
- **🗂️ 本地调研知识库（Local Knowledge Base）**：
  - 现场记录店铺名称、老板原话、核心痛点与 AI 切入评估；
  - 所有数据默认存储在浏览器本地（`localStorage`），隐私安全、无需后端服务器；
  - 支持按行业关键词检索，并一键导出为 **Markdown** 或 **JSON** 报告。
- **⚡ 零部署与开箱即用**：内置 **演示模式（Demo Sample）** 无需 API Key 即可体验完整流程；配置个人 Gemini API Key 后即可解锁无限次实时生成。

### 🚀 快速开始

#### 方式一：在线直接访问（推荐）
直接打开本项目部署的 GitHub Pages 链接即可在手机或电脑浏览器中使用：
> `https://anecdote2assembler.github.io/TalkLens/`

#### 方式二：本地下载运行
1. 下载本仓库中的 `index.html` 文件到本地电脑或手机。
2. 直接双击用任意现代浏览器（Chrome、Safari、Edge 等）打开即可运行，无需安装 Node.js、Python 或任何构建工具。

#### 🔑 配置 Gemini API Key
1. 访问 [Google AI Studio](https://aistudio.google.com/apikey) 免费获取你的 Gemini API Key。
2. 打开本网页，点击右上角的 **`API & GitHub`** 按钮。
3. 粘贴你的 API Key 并点击保存（Key 仅保存在你当前设备的浏览器本地存储中，不会上传至任何第三方服务器）。

---

## 🇺🇸 English Documentation

### 📖 Overview
**Field Business Discovery & Pain-Point Mining Assistant** is a lightweight, zero-dependency, single-file web application (`index.html`) designed for AI builders, indie hackers, consultants, and business developers exploring real-world AI adoption opportunities.

Bridging the gap between AI capabilities and traditional brick-and-mortar businesses starts with asking the right questions. When stepping into an unfamiliar industry, generic questions often lead to dead ends. Powered by the Gemini API, this tool takes any industry, product, or specific shop type and generates a **4-stage, jargon-savvy field interview guide**—complete with "listening signals" to help you uncover genuine operational bottlenecks—alongside an offline-first **Field Knowledge Base** to capture and organize insights on the go.

### ✨ Key Features
- **🌐 Seamless Bilingual Toggle (EN / 中文)**: Switch the entire UI, sample presets, AI prompt generation, and exported reports between English and Chinese with a single click.
- **🎯 4-Stage Field Interview Framework**:
  1. **Ice-Breaking & Rapport**: Industry-specific openers that build instant credibility with shop owners.
  2. **Workflow & Bottleneck Deep-Dive**: Probing repetitive manual tasks across customer acquisition, quoting, inventory, and fulfillment.
  3. **Hidden Pain & Cost Discovery**: Uncovering silent time-sinks and margin leaks owners have grown accustomed to.
  4. **AI Solution Pitch & Validation**: Translating AI workflows into plain business outcomes (saving labor, reducing errors, boosting repeat orders).
- **🔍 Actionable "Listening Signals"**: Every generated question includes cues on what verbal or operational signals to watch for so you can separate "nice-to-have" complaints from urgent, high-value pain points.
- **🗂️ Offline-First Field Knowledge Base**:
  - Log shop profiles, direct quotes from owners, core pain points, and potential AI entry points right after your visit;
  - Data persists locally in your browser via `localStorage` with zero external database required;
  - Search/filter recorded insights and export your entire research database to **Markdown** or **JSON**.
- **⚡ Zero-Build Single-File Architecture**: Includes an instant **Demo Sample Mode** for zero-setup previews, and supports Bring-Your-Own-Key (BYOK) for unlimited live AI generation.

### 🚀 Quick Start

#### Option 1: Live Web App (GitHub Pages)
Open the hosted web app directly on your mobile phone or desktop browser:
> `https://anecdote2assembler.github.io/TalkLens/`

#### Option 2: Run Locally
1. Download `index.html` from this repository.
2. Open it directly in any modern browser (Chrome, Safari, Edge, etc.)—no servers, build steps, or dependencies needed.

#### 🔑 Setting Up Your Gemini API Key
1. Get a free Gemini API Key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Open the app and click the **`API & GitHub`** button in the top-right header.
3. Paste your API Key and save it (stored strictly in your browser's `localStorage` and never sent anywhere except Google's Gemini API endpoint).

---

## 🛠️ Tech Stack / 技术栈
- **Frontend**: Vanilla HTML5, CSS3 (Tailwind CSS via CDN), Vanilla JavaScript (ES6+)
- **AI Engine**: Google Gemini API (`gemini-3-flash-preview` / `gemini-2.5-flash`)
- **Storage**: Browser `localStorage` (Offline-capable persistence + JSON/Markdown export)

## 📄 License / 开源协议
MIT License — Free to use, modify, and distribute for personal or commercial research.
null
