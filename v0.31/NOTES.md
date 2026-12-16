# v0.31：修大厅 UI 错乱 + 电台真的有声音了

> 回应试玩反馈的两个问题：
> 1. 「v0.30 电台只有文字，没有声音」→ 新增合成电台音效（电流声 / 开麦咔哒 / 含混话音），不再依赖外部音频。
> 2. 「UI 怎么每次都有机会错乱（截图中大标题压住了顶栏）」→ 定位为大厅布局在大厅内容超高 / 窄窗 / 浏览器缩放时向上溢出，已修并加了 8 个视口的回归检查。

## 1. 电台真的有声音了（`Sound` 新增三个合成音效）

| 函数 | 声音 | 用在哪 |
|---|---|---|
| `Sound.radioStatic(dur)` | 带通噪声 + 5.2Hz 载波起伏的「空信号电流声」 | 带回名单后的 2 秒沉默（`gotList.silence=2.0`）→ `radioStatic(2)` |
| `Sound.radioSquelch()` | 短促噪声 + 一声低频「咚」= 开麦/收麦的咔哒 | 每句台词开始、沉默结束开口时 |
| `Sound.radioVoice(dur, seed)` | 带通噪声音节串：每 0.085–0.17s 一个音节、随机换气停顿、两个共振峰带通；**听不清字但听得出口型节奏**（类似 Undertale/动森的含混人声） | 每条台词开口：`radioVoice(字数 × 0.14 秒)`（夹 0.4–4.6s），下面垫一层 `radioStatic(≤1.4s)` 底噪 |

- 时间线：`gotList` → 开麦咔哒 → **2.0s 只有电流声（无话音）** → 再开麦咔哒 + 话音；`intro`/`metZhou` → 开麦咔哒 + 话音。
- 全部是 WebAudio 合成（无外部文件，保持单文件离线）；受 设置→音效 开关控制；`--mute-audio` 的自动化环境照常运行。
- 注意：浏览器要求先有用户手势（点击开始游戏）才有音频；正常流程没问题。

## 2. 大厅 UI 错乱：根因与修复

**根因**
- 桌面布局（>860px）：`.hall-main` 是 `display:flex; align-items:flex-end; min-height:0`，`.hall-side` / `.hall-zones` 高度不受限。内容一旦比 `hall-main` 高（v0.30 加了 `#radioSay` 电台横幅后更容易触发），`flex-end` 对齐会把内容**向上溢出**，直接压到顶栏（`hall-top`）——截图中「该出车了。」与「废土车手 · 市区搜刮」重叠就是这个。
- 窄窗/缩放（≤860px 手机布局）：`.hall-main{flex-direction:column; justify-content:flex-end; overflow-y:auto}` —— `flex-end` + 滚动容器是经典问题：内容超高时从顶部溢出、**滚不到最上面**，同样压住顶栏。浏览器缩放 125% 的 882px 窗口就是这种情况（CSS 视口 ≈706px）。
- 所以「每次都有机会错乱」= 取决于窗口高度/缩放 + 有没有电台横幅。

**修复（`style_v05.css` 末尾）**
- 桌面：`.hall-main{padding-top:10px}`；`.hall-side,.hall-zones{max-height:100%;overflow-y:auto;padding-right:4px}` → 内容超高时**栏内滚动**（细滚动条），永远不越出 hall-main，也不会上压顶栏。
- 窄窗（≤860px）：`.hall-main{justify-content:flex-start;align-items:stretch;overflow-y:auto;padding-top:8px}`；`.hall-zones{margin-top:auto}`（内容不够高时仍贴底，超高时从顶部开始可滚动）；子栏 `max-height:none;overflow:visible`（由整页滚动）。
- 不改任何 DOM 结构与视觉风格，只改溢出/滚动行为。

**验证（`v031.mjs` 11/11）**
- 8 个视口，且都先把电台横幅显示出来（内容最高的状态）：1440×900 / 1280×720 / 1100×700 / 900×640 / 882×767 / **706×614（≈ 882 窗 125% 缩放）** / 640×600 / 390×700
  - 顶栏与左右栏不重叠 ✓ 左右栏不越出 hall-main 顶部 ✓ 无横向滚动 ✓
  - 会在栏内滚动（side.scrollHeight > clientHeight 时 max-height 生效，如 1280×720：712>602）
- 截图：`test/shots/v031-706x614-hall.png`、`v031-1280x720-hall.png`
- 音效 3 项：函数就位 + AudioContext ready；gotList 的 2 秒内 `radioStatic(2)` 已放、`radioVoice` 未放，2 秒后开麦 + 话音（时长=字数×0.14）；intro 直接开麦+话音、无 2 秒电流声块。
- 回归：narrative 13/13、tutorial021 29/29、v029 7/7、v024 19/19、logic 全过。

## 3. 仍需人听/人看
- 听感：电流声 2 秒 + 含混话音是否符合「电台里的人」？音量是否合适（合成音量目前很轻：static 0.05、voice 0.07，受 SFX 音量控制）？如觉得「话音像杂音」可改成长一点/低一点，或只保留电流声 + 文字。
- 视觉：706×614 窄窗现在是把地图排在上面、左栏在下面滚动；如果你希望「窄窗仍先看到出发按钮」，下版可以把 hall-side 的 order 换回来。
