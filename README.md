# RPG Maker Game Localization

**Fast, save-safe Japanese → Simplified Chinese localization for RPG Maker MZ/MV/NW.js games.**

An [Agent Skill](https://skills.sh/) that takes a coding agent through the whole job: decode the game's data, extract every display string, translate with a manual glossary + local LLM, write the text back without breaking control codes, replace the missing-glyph fonts and title art, verify the game, and leave a one-click rollback.

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-RPG%20Maker%20Localization-9b7cff)](https://github.com/maruichen62-ops/rpg-maker-game-localization)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/demo-landing%20page-7c3aed)](https://maruichen62-ops.github.io/rpg-maker-game-localization/)

> Built from a real localization run: **14,609 strings**, **68 data/TSV files**, **0 save files modified**, **0 missing / 0 errors** in the final apply report.

## Why this skill exists

Japanese RPG Maker games are full of text that never leaves the game data: event `Show Text` commands, database names and descriptions, TSV dialogue, mission and tips tables. Traditional patching is slow because every one of those formats has its own encoding, path, and control-code rules.

This skill turns that into a repeatable agent workflow:

- **Decode first, translate second.** RPG Maker MZ databases and TSV tables are often XOR-hex encoded (`0x927B`), while map JSON is plain UTF-8. The skill tells the agent how to detect both and never corrupt the wrong file.
- **Manual for the things that matter.** UI, system terms, class/skill/item names, and character names are translated and reviewed by hand.
- **Local LLM for the volume.** Sakura 7B for TSV/database text and Sakura 1.5B for map/common-event story text, with a glossary prompt and resumable JSON output.
- **Control codes are part of the text.** `[n]`, `\c[...]`, `\v[...]`, `%1`, `{!}`, `{?}`, `GLOS{...}` are preserved and validated, not translated away.
- **Save-safe by construction.** The skill never changes `save/`, save serialization, event structure, or game logic. It only replaces display text, fonts, title art, and title constants.
- **Reversible.** Every run produces a backup folder and a restore script that leaves saves untouched.

## Install

```bash
npx skills add maruichen62-ops/rpg-maker-game-localization
```

Or clone this repository and copy `SKILL.md` into your agent's skills directory.

Works with Agent Skills-compatible clients (Claude Code, Cursor, Codex, GitHub Copilot, Windsurf, Gemini, Cline, OpenCode, and other skills.sh-compatible agents).

## Use

Open the game folder with your coding agent and say:

```text
Use rpg-maker-game-localization to translate this RPG Maker MZ game into Simplified Chinese.
Keep saves untouched. Back up every original file and give me a restore script.
```

Or simply:

```text
把这个日本 RPG 游戏汉化成简体中文，不要动存档。
```

The skill drives the agent through:

1. **Recon** — identify RPG Maker MZ/MV/NW.js, `package.json`, `data/`, `tsv/`, `fonts/`, `save/`.
2. **Decode & extract** — XOR-hex JSON/TSV and plain map JSON; collect every display string with a stable ID.
3. **Translate** — manual UI/glossary layer + local Sakura LLM for the bulk; preserve and validate control codes.
4. **Write back** — original encoding, original file structure, original event commands; only text changes.
5. **Fonts & title** — replace missing-glyph fonts; redraw the title image; update the window title constant.
6. **Verify** — launch with a temporary debug port, check `$dataMap` text, `document.title`, fonts, and a screenshot; remove debug flags.
7. **Deliver** — backup folder, restore script, README, translation source JSON, cleanup of models and temporary files.

## Real-world result

| Metric | Value |
|---|---:|
| Display strings translated | 14,609 |
| Data/TSV files rewritten | 68 |
| Missing / errors in apply report | 0 / 0 |
| Save files modified by the patch | 0 |
| Story draft time on an RTX 4060 Laptop | ~40 minutes |
| Local translation model inference | ~1.2–1.6M tokens (local, no API fee) |

The UI/system/glossary layer is hand-translated. The story layer is an **AI first draft** — readable, consistent in names, and honest about not being a human-grade translation.

## Safety model

- **No save writes.** The skill never edits `save/` or the save serialization code. If a test launch makes the game update its own save metadata, the agent is told to preserve the user's current progress and keep the original save in `save_original/`.
- **No game-logic edits.** Only display fields are replaced. Event commands are not added, removed, or reordered.
- **Backups before changes.** `data/`, `tsv/`, `fonts/`, title art, `package.json`, `index.html`, and the title constant in `js/plugins/000.js` are all backed up.
- **Restore script.** `恢复原版.bat` / `restore.ps1` restores text, fonts, title art, and startup config; it does not overwrite saves.
- **Temporary debug flags are removed.** The final `package.json` keeps the original `chromium-args`; no remote-debugging port is left behind.

## What it is not

- Not a one-click `.exe` patcher. It is an **agent skill** that tells a coding agent how to do the job safely.
- Not a translation API. Bulk translation runs locally with Sakura GGUF models; you need a GPU (or patience).
- Not human-quality localization. The story is a machine first draft; expect awkward lines, occasional mistranslations, and some English title/UI art left untouched.
- Not a bypass for game protection or DRM. It works on the game's own data files.

## Under the hood

The skill captures the hard-won details:

- RPG Maker MZ database/TSV XOR-hex encoding (`0x927B`) vs. plain `Map*.json`.
- Event command `401`/`405` text extraction and database field paths.
- Sakura v1.0 prompt format, glossary injection, `[n]`/`\c[...]`/`%1`/`{!}`/`{?}`/`GLOS{...}` handling.
- Why 7B is better for TSV/DB but 1.5B is needed for a full map story on a laptop GPU.
- Group translation, line-count repair, and empty-line handling.
- Font replacement, RPGMV title-image encryption, and the `Croco.Core.gameTitle` window-title constant.
- CDP verification, save preservation, and cleanup.

See [SKILL.md](SKILL.md) for the full workflow.

## Repository layout

```text
.
├── SKILL.md              # The agent skill (main deliverable)
├── README.md             # This file
├── LICENSE               # MIT
├── docs/
│   ├── index.html        # Landing page (GitHub Pages)
│   ├── og.svg            # Social preview
│   ├── favicon.svg
│   └── .nojekyll
└── examples/
    └── sakura-prompt.md  # Copy-ready Sakura prompt format
```

## Contributing

Issues and pull requests are welcome — especially:

- support for other engines or RPG Maker variants,
- better control-code validation,
- translation memory / glossary packs,
- reports from real games where the workflow needed a new trick.

Please keep the skill honest: safety first, backups always, and no claims of human-quality machine translation.

## License

[MIT](LICENSE). Use it, fork it, adapt it, ship it.

---

## 中文简介

**把日本 RPG Maker 游戏快速汉化成简体中文，同时不碰存档。**

这是一个 Agent Skill，不是一键补丁器。它会引导编码 Agent 完成：

1. 识别 RPG Maker MZ/MV/NW.js 游戏结构；
2. 解码 `data/`、`tsv/` 里的 XOR `0x927B` 十六进制文本；
3. 抽取地图事件 401/405、数据库字段、TSV 对话；
4. 人工翻译 UI/系统/术语/人名，本地 Sakura LLM 批量翻译剧情；
5. 保留并校验 `[n]`、`\c[...]`、`%1`、`{!}`、`{?}`、`GLOS{...}` 等控制码；
6. 回写文本、替换缺字字体、重绘标题图、修改窗口标题；
7. 启动验证，产出备份和恢复脚本，清理模型和临时文件。

**实测结果：** 14,609 条文本、68 个文件、缺失 0 / 错误 0；补丁不改 `save/`。界面/系统/术语为人工校对，剧情为 AI 初翻，不是人工精翻。

安装：

```bash
npx skills add maruichen62-ops/rpg-maker-game-localization
```

然后对 Agent 说：

```text
用 rpg-maker-game-localization 技能把这个游戏汉化成简体中文，不要动存档。
```

安全原则：只改显示文本、字体、标题图和窗口标题；不改事件结构、脚本逻辑和存档格式；修改前备份，交付恢复脚本。
