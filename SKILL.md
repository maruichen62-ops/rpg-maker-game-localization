---
name: rpg-maker-game-localization
description: "把本地游戏（尤其是 RPG Maker MZ/MV/NW.js）的日文/外文文本做成简体中文补丁且不破坏存档时使用。覆盖 XOR hex 数据解码、文本抽取、人工+本地 LLM 分层翻译、控制码保留、字体/标题图替换、备份与恢复、启动校验。"
---

# RPG Maker / 本地游戏汉化工作流

## 适用场景
- 用户想把本地游戏（RPG Maker MZ/MV、NW.js，或类似数据驱动的视觉小说）的日文/外文文本替换为中文。
- 要求游戏能正常启动、剧情/UI 可读、**不改存档读写逻辑**、可回滚。
- 也适用于其他引擎的类似需求：先确认文本资源格式，再套用“抽取→翻译→回写→校验→备份”的流程。

## 核心原则
1. **先备份，再改任何文件**。至少备份 `data/`、`tsv/`（如有）、`fonts/`、标题图片、`package.json`、`index.html`、相关 `js/plugins/*.js`、`save/`。
2. **只替换显示文本，不改事件结构、脚本逻辑、存档格式和存档路径**。
3. **保留控制码**：`[n]`、`\n`、`\c[...]`、`\v[...]`、`\i[...]`、`\j[...]`、`\z[...]`、`\d[...]`、`%1`、`{!}`、`{}`、`{?}`、`GLOS{...}` 等。控制码丢失会导致换行/颜色/变量显示异常。
4. **可回滚**：交付 `恢复原版.bat` / `restore.ps1`，只恢复文本/字体/图片/启动配置，不覆盖 `save`。
5. **质量分层**：UI/系统/术语/人名人工校对；大段剧情用本地 LLM 初翻，并明确告知用户这是机翻初版。

## 步骤

### 1. 识别引擎和文本位置
- 看根目录：`package.json`、`index.html`、`js/rmmz_*.js`、`js/plugins/*.js`、`data/`、`tsv/`、`fonts/`、`save/`、`img/titles1/`。
- RPG Maker MZ 常见文本：
  - `data/Map*.json`、`data/CommonEvents.json`：事件命令 code 401/405 的 `parameters[0]`。
  - `data/System.json`、`Actors.json`、`Classes.json`、`Skills.json`、`Items.json`、`States.json` 等：名称、描述、消息、术语。
  - `tsv/*.tsv`：`$Line.tsv`、`Action.tsv`、`Mission.tsv`、`Choices.tsv`、`Notice.tsv`、`Tips.tsv`、`$Glossary.tsv`、`$Narrative.tsv` 等。
- 先搜索解码函数，例如 `CrocoMgr.decryptHexText`、`TsvParser.decrypt`、`0x927B`、`XOR_KEY`，确认是否 XOR hex。

### 2. 解码数据格式
- 很多 RPG Maker 作品把数据库和 TSV 存成 **4 位十六进制字符流**，每个码元与 `0x927B` 做 XOR：
  - 解码：`chr(int(s[i:i+4],16) ^ 0x927B)`。
  - 编码：`f"{ord(c) ^ 0x927B:04x}"`。
- 地图 `Map*.json` 通常是普通 UTF-8 JSON；数据库 `System.json` 等常是 XOR hex。**不要用 `Get-Content` 直接看数据库 JSON**。
- 用 Python 先解码到分析目录，确认能 `json.loads`；保留原始备份。
- TSV 可能是“一个逻辑行对应一个物理行”的结构；解析 CRLF 时注意行号映射（分析副本可能把行号翻倍）。

### 3. 抽取文本条目
- 建立 `items.json`，每条包含：
  - `id`（如 `map:Map011.json:events.1.pages.1.list.59.parameters.0`）
  - `kind`：`map` / `common` / `db` / `tsv`
  - `file`、`row`、`col`、`path`（JSON 路径）
  - `jp`、`en`（如有）
- 地图事件遍历 `events[ei].pages[pi].list[ci]`，取 `code in (401, 405)` 的 `parameters[0]`。
- 数据库按字段取：`name`、`description`、`message1..4`、`terms.*` 等。
- TSV 取 `JP` 列（以及可选 `EN` 列）；保留原始行号/列名。
- 把连续 Show Text 按 `(map, event, page)` 或公共事件组合成 `groups.json`，每组保存 `item_ids` 与 `lines`，用于上下文翻译和统一断行。
- 先人工翻译：界面、系统术语、菜单、属性、道具/技能/状态名、角色名、术语表、叙事说明。建立 `name_map.json` 统一译名。

### 4. 翻译策略
- 人工部分：约 300–600 条 UI/系统/术语/专名，优先保证一致性。
- 批量部分：用本地 Sakura 类轻小说翻译模型（GGUF + llama.cpp）。
  - 质量优先：Sakura 7B（如 `Sakura-7B-Qwen2.5-v1.0-IQ4_XS`）。RTX 4060 Laptop Vulkan 下约 13 tok/s，14k 条会很久。
  - 速度优先：Sakura 1.5B（`Sakura-1.5B-Qwen2.5-v1.0-fp16`），约 3 组/秒；适合上万条剧情。
  - 可用 `llama-server.exe -m <model.gguf> -dev Vulkan1 -ngl 99 -c 4096 -np 1 --host 127.0.0.1 --port 8080 -fa on`，Python 用 `requests` 调 `/completion`。
  - 单 slot 通常比多 slot 吞吐更稳；先 benchmark 再决定。
- 提示词模板（Sakura v1.0）：
  - system：`你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文，并联系上下文正确使用人称代词，不擅自添加原文中没有的代词。`
  - user 有术语表：`根据以下术语表（可以为空）：\n<src->dst>\n将下面的日文文本根据对应关系和备注翻译成中文：<text>`
  - user 无术语表：`将下面的日文文本翻译成中文：<text>`
  - 结束符：`<|im_end|>`。
- 术语表：只放当前文本中出现的专名；避免长术语表挤占上下文。
- 断点续跑：每 10 条把结果写入 JSON；重启时跳过已有 ID。
- 分组翻译后，若模型合并/拆分行：
  - 输出行数等于组行数：按行分配。
  - 不等：用标点优先的 `split_text(zh, n)` 按字符数切分；切不出时把全文放第一行，其余用全角空格 `　` 占位，避免残留日文。
  - 不要用空字符串作为译文；回写脚本可能把空字符串当缺失而跳过。

### 5. 控制码处理
- `[n]`：TSV/部分消息中的换行。翻译前可替换成真实 `\n`，输出再换回 `[n]`；若数量不一致，按标点切分/合并到与原文相同的 `[n]` 数量。
- `\c[...]`、`\i[...]`、`\j[...]`、`\z[...]`、`\d[...]`、`\v[...]`、`\n`：尽量保留；Sakura 通常能保留 `\c`/`\n`，但可能丢 `\v`/`\z`/`\d`。丢失时人工补回，或用后处理恢复。
- `%1`、`%name`：变量占位符。Sakura 有时会丢 `%3`/`\G`；涉及战斗/状态消息时最好人工翻译或加校验。
- `{!}`、`{}`、`{?}`：消息强调/问号控制码。Sakura 常丢 `{!}`，`{?}` 可能被截断；保留前缀，必要时人工补回。
- `GLOS{...}`：动态术语占位符，必须原样保留（包括逗号后的空格）。
- 校验：对每条比较源文和译文的 `[n]`、`\c[...]`、`%...`、`{...}` 计数；把差异列出人工修。
- 不要把 `・` 留在中文里；可统一替换为 `·`（避免校验器误判日文假名）。

### 6. 回写
- 用 Python 写回，保持原编码：
  - 普通 UTF-8 JSON：`json.dumps(obj, ensure_ascii=False, separators=(",", ":"))`。
  - XOR hex JSON/TSV：先 `json.dumps`/拼行，再逐字符 XOR 成 4 位 hex。
- TSV 写回时保持原始列数、行尾、`\t` 分隔；译文中的 `\t` 替换为空格，`\n` 转成 `[n]`（按该 TSV 的约定）。
- 地图 JSON 只改 `parameters[0]`；不要重排事件或增删命令。
- 数据库只改目标字段；不要改 `System.json` 的启动地图、变量、开关等逻辑字段。
- 应用前备份；应用后检查 `missing`/`errors`，目标是 `missing 0, errors 0`。

### 7. 字体
- 原日文字体常缺简体字形（如 `GenJyuuGothic`、`SourceHanSansJP`、`MogaHMin`、`PTSerif`）。
- 用支持简体中文的字体替换 `fonts/` 下对应文件（如 Windows 自带 `Deng.ttf`/`Dengb.ttf`，或 Noto Sans SC）。保持文件名不变。
- 启动后检查 `document.fonts.check` 和游戏字体加载状态；截图确认中文不是方块。
- 若个别字仍缺，换更全的字体（如思源黑体/微软雅黑）并复测。

### 8. 标题画面和窗口标题
- 标题图通常是 `img/titles1/*.png_`，RPGMV 加密格式：前 16 字节头 + 图片字节，图片前 16 字节与 `encryptionKey` 做 XOR。
  - 解密：`body = file[16:]; for i in range(16): body[i] ^= key[i]`。
  - 加密：先 XOR 前 16 字节，再拼回 16 字节头。
- 用 Pillow 在标题图上覆盖中文 Logo，保持原图尺寸/位置；重新加密后覆盖，先备份原图。
- 窗口标题可能不在 `package.json`/`index.html`，而在插件常量里。搜索 `document.title`、`gameTitle`、`Ver`；RPG Maker 常见覆盖点是 `Croco.Core.gameTitle`（插件 minified JS）。只改标题常量，不要改游戏逻辑。
- 若改 `js/plugins/000.js`，把该文件加入备份/恢复脚本。

### 9. 启动校验
- 开发期可在 `package.json` 的 `chromium-args` 临时加 `--remote-debugging-port=9223` 及防遮挡参数；**最终交付前恢复原始 `chromium-args`**。
- 用 CDP 检查：
  - `SceneManager._scene.constructor.name`
  - `document.title`、`$dataSystem.gameTitle`
  - `$dataMap.events[...].pages[...].list[...].parameters[0]`
  - 字体 `document.fonts.check('25px <font>')`
  - `document.visibilityState`
- 截一张剧情对话图，确认中文正常显示、窗口不溢出。
- 不要为了让游戏启动而长期保留调试参数；不要把测试存档留给用户。

### 10. 存档安全
- 补丁只改文本/字体/图片/标题常量，不改 `save/`，不改存档序列化。
- 测试启动前备份 `save/`；如果游戏自身在测试中更新了 `global.rmmzsave` / `file1.rmmzsave`，不要盲目覆盖用户当前进度。
- 交付时说明：补丁不写存档；测试可能让游戏自身更新元数据；原始存档备份在 `save_original/`。
- 恢复脚本默认不覆盖 `save/`。

### 11. 交付物
- `汉化备份/`：原始 `data`、`tsv`、`fonts`、`img`、`js/plugins/000.js`、`package.json`、`index.html`、`save_original`。
- `恢复原版.bat` + `restore.ps1`（ASCII-only 或 UTF-8 BOM；PowerShell 5.1 对无 BOM 中文会解析失败）。
- `中文汉化说明.txt`：范围、启动方式、存档说明、质量说明、恢复方式、已知限制。
- `翻译源文件/`：`items.json`、`translations_final.json`、术语表、人工覆盖 JSON、应用/校验脚本。
- 清理大模型、venv、下载包、临时截图；不要把几 GB 的 GGUF 留在游戏目录。

## 常见坑
- PowerShell 输出中文乱码：用 Python 写 UTF-8 文件再读，或设置 `PYTHONIOENCODING=utf-8`。
- `Get-Content data\System.json` 失败：数据库是 XOR hex，不是 JSON。
- TSV 行号错位：分析副本 CRLF 导致行号翻倍；用 `row // 2` 或统一行尾。
- 地图 JSON 被当成数据库 XOR 写回：`Map*.json` 普通 UTF-8，数据库 XOR hex，先判断。
- 1.5B 模型会把 `{?}` 截成 `{?`，或丢 `\c[0]`/`\c[1]`；必须校验并人工补。
- 7B 模型可能把两行合并成一行；按组翻译后要按原行数切分或占位。
- 空字符串译文被回写脚本当缺失；用全角空格占位。
- 多 slot llama-server 不一定更快；先 `llama-bench` 或单 slot 实测。
- 不要覆盖原始文件；不要覆盖用户当前 save；不要留下 llama-server/测试窗口。

## 成本参考（本类项目）
- 约 1.4 万条、17 万日文字符、13 万中文字符：
  - 本地翻译模型推理量约 120–160 万 token（prompt + output 估算，取决于分词器和术语表长度）；本地推理，无 API 费用。
  - Agent 会话 token 取决于轮次和工具输出；精确值看 DSH usage/日志，不要凭空报账单。
  - 7B 全量可能 3 小时以上；1.5B 约 40 分钟（RTX 4060 Vulkan 实测 3 组/秒左右）。
