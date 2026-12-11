# WF-Pixelizer Skill

<p align="center">
  <a href="#english">English</a> ·
  <a href="#中文">中文</a> ·
  <a href="#日本語">日本語</a>
</p>

An **Agent Skill** that converts any character illustration, photo, or text description into an authentic **World Flipper (世界弹射物语 / ワールドフリッパー)** ultra-low-resolution front-view chibi pixel sprite — powered by a structured 5-layer pixel protocol and a **zero-dependency Python 3** rendering engine (no diffusion or image-generation models required).

Web Studio & Gallery: **[https://wf-pixelized.fenx.work/](https://wf-pixelized.fenx.work/)**

---

## English

### Features

- **Authentic World Flipper Style**: Distilled from 490 official character `neutral` sprites (golden `7×3` face template, `3 → 5 → 7` A-shape chibi torso, strictly 1–2 row legs, 4-neighbor `#000000` rounded outline, and classic ground shadow).
- **Zero-Dependency Python 3 Engine**: `scripts/wf_pixel_engine.py` uses only the Python 3 standard library — no `pip install` needed.
- **No Image Generation Models**: Authors editable 5-layer Palette+Grid JSON directly and renders pixel-exact assets deterministically.
- **Seamless Web Studio Integration**: Exports a `.wfpixel` workspace file that you can load at **[https://wf-pixelized.fenx.work/](https://wf-pixelized.fenx.work/)** to fine-tune pixels/layers or share to the Gallery.

### Compatible Agents

Works with **Claude Code**, **Codex**, **Antigravity**, **Cursor**, and any other tool supporting the Agent Skills standard.

### Installation

#### 1. Ask your AI Agent (Recommended)

Paste this prompt directly into your agent:

```text
Install the wf-pixelizer skill from https://github.com/fenxer/wf-pixelizer-skill (folder: skills/wf-pixelizer) into my skills directory.
```

#### 2. Install via CLI

```bash
npx skills add fenxer/wf-pixelizer-skill
```

#### 3. Manual Installation

Clone or download this repository and copy `skills/wf-pixelizer/` into your skills folder:

- **Project workspace**: `.agents/skills/wf-pixelizer/` or `.claude/skills/wf-pixelizer/`
- **Global (personal)**: `~/.agents/skills/wf-pixelizer/` or `~/.claude/skills/wf-pixelizer/`

### Outputs per Character

| File | Description |
| :--- | :--- |
| `<name>.wfpixel` | Portable workspace archive — load at [wf-pixelized.fenx.work](https://wf-pixelized.fenx.work/) to edit or share |
| `<name>.json` | Editable 5-layer pure-content Palette+Grid source JSON |
| `<name>_neutral_1x.png` | Native 1× pixel sprite (transparent RGBA) |
| `<name>_neutral_x16.png` | Crisp 16× nearest-neighbor HD PNG |
| `<name>_neutral.svg` | Native 1px-unit crisp vector SVG |
| `<name>_idle_x16.gif` | 2-frame idle breathing animation (`420ms/frame`) |
| `<name>_walk_x16.gif` | 4-frame authentic `walk_front` cycle (`120ms/frame`) |
| `<name>_sheet_x16.png` | Visual QA contact sheet (neutral + walk frames + idle + 5 layers) |

### Quick Start Prompt

```text
Use wf-pixelizer to turn this character into a World Flipper chibi pixel sprite with idle and walk GIFs.
```

---

## 中文

### 特性介绍

- **纯正弹射世界像素风**：基于 490 个官方角色 `neutral` 精灵量化提炼（黄金 `7×3` 面部、`3 → 5 → 7` A 字形 Q 版躯干、严格 1–2 行短腿、4-邻域纯黑 `#000000` 圆角描边与经典脚底阴影）。
- **纯 Python 3 零依赖引擎**：`scripts/wf_pixel_engine.py` 仅使用 Python 3 标准库，无需安装任何第三方依赖。
- **不依赖生图模型**：通过结构化 5 层纯内容 Palette+Grid JSON + 确定性代码渲染，彻底避免像素不对齐与脏像素。
- **无缝衔接在线工坊**：自动产出 `.wfpixel` 工程文件，可直接在 **[https://wf-pixelized.fenx.work/](https://wf-pixelized.fenx.work/)** 点击「载入」继续像素精修或发布到画廊分享。

### 适配工具

适配 **Claude Code**、**Codex**、**Antigravity**、**Cursor** 等支持 Agent Skills 标准的 AI 工具。

### 安装方式

#### 1. 让你的 AI Agent 一句话安装（推荐）

直接复制到你的 Agent 对话框发送：

```text
请帮我从 https://github.com/fenxer/wf-pixelizer-skill 安装 wf-pixelizer skill（目录：skills/wf-pixelizer）到我的 skills 目录。
```

#### 2. 通过 CLI 一键安装

```bash
npx skills add fenxer/wf-pixelizer-skill
```

#### 3. 手动安装

克隆或下载本仓库，将 `skills/wf-pixelizer/` 文件夹复制到你的 skills 目录：

- **当前项目级**：`.agents/skills/wf-pixelizer/` 或 `.claude/skills/wf-pixelizer/`
- **本机全局**：`~/.agents/skills/wf-pixelizer/` 或 `~/.claude/skills/wf-pixelizer/`

### 单个角色完整产出

| 文件 | 说明 |
| :--- | :--- |
| `<name>.wfpixel` | 完整工作区工程文件，可在 [wf-pixelized.fenx.work](https://wf-pixelized.fenx.work/) 载入继续编辑和分享 |
| `<name>.json` | 可编辑的 5 层纯内容 Palette+Grid 源码 |
| `<name>_neutral_1x.png` | 原生 1× 透明背景像素图 |
| `<name>_neutral_x16.png` | 16× 最近邻无损高清 PNG |
| `<name>_neutral.svg` | 1px 原生单位矢量 SVG |
| `<name>_idle_x16.gif` | 2 帧待机呼吸动图（`420ms/帧`） |
| `<name>_walk_x16.gif` | 4 帧正视行走动图（`120ms/帧`） |
| `<name>_sheet_x16.png` | QA 质检对比图（静帧 + 行走 4 帧 + 待机帧 + 5 个语义图层拆解） |

### 安装后这样触发

```text
用 wf-pixelizer 把这个角色转成弹射世界像素小人，并生成待机和行走 GIF。
```

---

## 日本語

### 特徴

- **本格的なワーフリ風ドット絵**：公式 490 キャラクターの `neutral` ドット絵から抽出したデザイン規約（黄金の `7×3` 顔テンプレート、`3 → 5 → 7` の A ライン体型、1〜2 行のミニ脚部、4 近傍 `#000000` 丸角アウトライン、足元シャドウ）を再現。
- **依存関係ゼロの Python 3 エンジン**：`scripts/wf_pixel_engine.py` は Python 3 標準ライブラリのみで動作し、追加パッケージは不要です。
- **画像生成モデル不使用**：編集可能な 5 レイヤー Palette+Grid JSON を直接生成し、決定論的スクリプトでピクセル単位の正確なドット絵を出力します。
- **Web スタジオと連携**：生成される `.wfpixel` ファイルを **[https://wf-pixelized.fenx.work/](https://wf-pixelized.fenx.work/)** に読み込むことで、ドットの手直しやギャラリーへの共有ができます。

### 対応エージェント

**Claude Code**、**Codex**、**Antigravity**、**Cursor** など Agent Skills に対応した各種ツールで利用できます。

### インストール方法

#### 1. お使いの AI エージェントに任せる（おすすめ）

次のプロンプトをそのままエージェントに送信してください：

```text
https://github.com/fenxer/wf-pixelizer-skill の wf-pixelizer スキル（パス：skills/wf-pixelizer）を私の skills ディレクトリにインストールしてください。
```

#### 2. CLI でインストール

```bash
npx skills add fenxer/wf-pixelizer-skill
```

#### 3. 手動インストール

このリポジトリをダウンロードまたはクローンし、`skills/wf-pixelizer/` フォルダを以下のディレクトリに配置してください：

- **プロジェクト単位**：`.agents/skills/wf-pixelizer/` または `.claude/skills/wf-pixelizer/`
- **グローバル（個人）**：`~/.agents/skills/wf-pixelizer/` または `~/.claude/skills/wf-pixelizer/`

### 出力ファイル一覧

| ファイル | 内容 |
| :--- | :--- |
| `<name>.wfpixel` | [wf-pixelized.fenx.work](https://wf-pixelized.fenx.work/) で読み込んで編集・共有できるプロジェクトファイル |
| `<name>.json` | 編集可能な 5 レイヤー Palette+Grid ソース JSON |
| `<name>_neutral_1x.png` | 等倍（1×）透過 PNG |
| `<name>_neutral_x16.png` | 16× ニアレストネイバー高解像度 PNG |
| `<name>_neutral.svg` | 1px 単位のベクター SVG |
| `<name>_idle_x16.gif` | 2 フレーム待機アニメーション GIF（`420ms/フレーム`） |
| `<name>_walk_x16.gif` | 4 フレーム正面歩行アニメーション GIF（`120ms/フレーム`） |
| `<name>_sheet_x16.png` | QA 比較シート（静止 + 歩行 4 フレーム + 待機 + 5 レイヤー分解） |

### 使い方の例

```text
wf-pixelizer を使ってこのキャラをワールドフリッパー風ドット絵にし、待機・歩行 GIF も作って。
```

---

## License

[MIT](./LICENSE) © 2026 fenx
