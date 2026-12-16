# v0.34：老周真的「说话」了

## 你听到的「只有滋滋声」是怎么回事
- v0.33 的 `radioVoice` 仍然只是**合成的含混音节**（锯齿波 + 共振峰，听不清字），而且它下面还垫着一层 `radioStatic` 底噪；两者 RMS 接近时，耳朵更容易先听到持续的「滋滋声」，话音就糊在底噪里了。等于「设计了一个假人声，但听起来没有人在说话」。
- 真正缺的是：**老周说中文台词**。

## v0.34 的做法：用浏览器自带的离线中文语音把台词读出来
- `Sound.radioSpeak(text)`：调用 `window.speechSynthesis`（系统/浏览器内置 TTS，**离线、零外部文件**），挑一个中文语音（`zh*`，优先 zh-CN），
  - `pitch = 0.7`（压低，像中年人）、`rate = 0.92`（放慢一点）、`volume = 1.0`
  - `speechSynthesis.cancel()` 后 `speak(utterance)`，并记录 `_radioUtter`（`onend` 时恢复 BGM）
- 播报顺序：开麦咔哒 →（gotList 先 **2 秒只有电流声**）→ **TTS 读台词** → 结束恢复 BGM（播放期间 BGM 压到 30%，最低 0.06）。
- **回退**：没有中文语音 / `speechSynthesis` 不可用 / `speak` 抛错 → 自动回退到合成电台话音；同时把回退话音调大（峰值 0.30–0.40，原 0.22–0.30）、把底噪压小（0.024，原 0.05），实测话音 RMS 0.015 vs 底噪 0.0048（约 3 倍），不再被底噪盖住。
- 若玩家在设置里关了音效（`Sound.enabled=false`）→ 既不 TTS 也不合成，静默。

## 验证（`v034.mjs` 6/6）
1. 语音接口就位（`radioSpeak` / `radioSpeakAvailable` / `radioVoice`）
2. **模拟有中文语音**（mock `getVoices() → zh-CN` + spy `speak`）：intro 由 TTS 读出原文 `03.7，听得见吗？…`，`lang=zh-CN`、`pitch=0.7`、`rate=0.92`、`volume=1`；`radioVoice` 未被调用（不叠假人声）
3. `gotList`：前 2 秒沉默期间**没有 TTS**（只有电流声文案），2 秒后 TTS 读出 `这名字……你从哪捡的？`
4. 没有中文语音（`getVoices() → []`）：`radioSpeakAvailable=false`、回退 `radioVoice` 被调用（时长=字数×0.14）、无 TTS
5. 回退话音 Analyser 实测 RMS：voice 0.0149 / 中段 0.0113，底噪 0.0048 → 明显大于底噪
6. `speak` 抛错 → 自动回退合成话音（不会「既没语音又没声音」）

环境备注：无头 Chrome 里 `speechSynthesis.getVoices()` 有时为 0（测试里用 mock 两种分支都覆盖了）；正常桌面 Chrome/Edge 在中文 Windows 上通常自带 zh-CN 语音（如 Microsoft Huihui / Yaoyao）。

## 回归
v031 11/11（已固定「回退分支」，避免环境有 TTS 时误判）、v033 6/6、narrative 13/13、tutorial021 29/29、v024 19/19；0 console 报错。

## 仍要你耳朵确认
- 刷新到 **v0.34** 后再打一局回大厅：应该先听到 2 秒电流声（若那句有 `silence`）或直接「咔哒」一声，然后一个**压低音调的中文男声**把台词读出来。
- 如果你那边仍是只有滋滋声：说明你的浏览器没有可用的中文语音（`window.speechSynthesis.getVoices().filter(v=>/^zh/i.test(v.lang))` 为空）→ 这时会走合成话音回退。请把浏览器名字/系统告诉我，我可以：改用英文/其它可用语音兜底，或直接把「回退话音」再调成更接近人声，或做成提示玩家在系统里安装中文语音包。
- 语音音色是系统 TTS（机器人味重是正常的）；如果觉得太出戏，也可以退回「只留电流声 + 文字」，你定。
