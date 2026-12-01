---
name: mingyuan-toastmasters-run-ppt
description: 把任意头马（Toastmasters）俱乐部的已确认会单或角色接龙，一键生成离线可投屏的中文 HTML 串场 PPT（1920×1080 固定舞台，键盘翻页）。全套内置官方 Toastmasters International 品牌 Logo，默认 classic 严格遵循《头马品牌手册 2025》蓝红灰白配色与安全留白，另含 midnight-gold、crimson-gala、pine-editorial 共 4 套视觉风格，单文件离线可用。
---

# 头马中文串场 PPT 生成助手（内置官方 Logo · 通用多风格版）

把任意头马俱乐部的已确认会单、角色接龙或流程表，生成一套**单文件、内置头马官方品牌 Logo、可离线双击投屏**的 1920×1080 中文 HTML 串场 PPT。

## 快速执行原则（务必遵守）

- **不要通读 `scripts/build_deck.py` 或 `assets/run-deck-starter.html` 源码**，也不用反复扫描整个目录。
- 只需对照 [examples/meeting.example.json](examples/meeting.example.json)（内置 `Super AI Lab头马俱乐部` 真实结构参考）和 [references/meeting-input-contract.md](references/meeting-input-contract.md) 构造本期 `meeting.json`，把俱乐部名、主题、时间、地点与角色全部替换为当前俱乐部的真实信息，直接运行下方 3 条命令即可完成生成与校验。

## 内置 4 套视觉风格（全套内置头马官方 Logo，默认符合 2025 品牌手册）

生成时通过 `--style <风格名>` 一键切换，全部为单文件离线 HTML（官方 Toastmasters International 彩色地球 Logo 已以高清晰度内嵌，满足手册 ≥72px 与安全留白规范）：

| 风格参数 | 中文名 | 适用场景 |
|---|---|---|
| `classic`（**默认 · 品牌手册合规版**） | 头马官方经典蓝红 | 常规中英文例会，严格采用《头马品牌手册 2025》Loyal Blue `#004165`、Blissful Blue `#006094`、True Maroon `#772432`、Cool Gray `#A9B2B1`、Happy Yellow `#F2DF74` 与纯净白底 |
| `crimson-gala` | 头马官方酒红典藏 | 演讲比赛、换届仪式、周年庆、联合大例会，采用品牌手册 Deep Maroon `#3B0104` → Rich Maroon `#781327` 渐变 |
| `midnight-gold` | 深蓝星夜鎏金（全暗色大屏） | 知识沙龙、读书会、AI / 职场成长主题例会，基于官方 Loyal Blue 深化大屏氛围 |
| `pine-editorial` | 深松绿书香纸感 | 明亮线下大屏、干货工作坊、极简清爽审美（保留官方 Logo 纯净白底呈现） |

如果用户没有指定风格，默认使用 `classic`（头马官方品牌规范版）；也可以在生成后按用户一句大白话（如“换成酒红典藏风格”）重新渲染。

## 工作流程

1. **构造 `meeting.json`**：
   - 参考 [examples/meeting.example.json](examples/meeting.example.json) 的字段格式，将用户的俱乐部名称、期数、主题、今日一词、日期星期、起止时间、地点与各环节填入 `meeting.json`。
   - **完整会单（带每项起止时间）**：严格按原会单起止时间与时长填写，不擅自改动。
   - **仅角色接龙（有总时间窗如 `19:30-21:30`，无每项具体分钟数）**：按头马常规时长（开场/致辞/宣言各 3-5 分钟、备稿按 4-6→7 分钟 / 5-7→8 分钟、即兴 20-25 分钟、茶歇 10 分钟、个评各 4 分钟、角色报告各 3-4 分钟、总评 12-15 分钟、颁奖闭会 8-10 分钟）自动排满连续闭合的时间轴，并在交付说明中标注“各环节时长为按标准自动排布，可随时微调”。
   - 若用户未指定 `meeting_manager`（会议经理），可省略该字段。
2. **校验会议 JSON**：
   ```bash
   python3 "<skill-dir>/scripts/validate_meeting.py" meeting.json
   ```
3. **生成单文件 HTML 串场 PPT**（`--style` 可选 `classic` / `crimson-gala` / `midnight-gold` / `pine-editorial`，默认 `classic`）：
   ```bash
   python3 "<skill-dir>/scripts/build_deck.py" meeting.json output/run-ppt.html --style classic --force
   ```
4. **结构与时间校验**：
   ```bash
   python3 "<skill-dir>/scripts/check_run_ppt.py" output/run-ppt.html --meeting meeting.json
   ```
5. **交付使用说明**：告知输出 HTML 文件路径、总页数、所用风格，说明浏览器双击离线可开、方向键 / 空格键翻页、按 `F` 全屏；每页正式环节均显示起止时间与时长，方便场控和主持人一眼对齐节奏。
