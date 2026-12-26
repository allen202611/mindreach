# Mindreach · 巧手

**给 Agent 装一双巧手 —— 让你的 AI 真的会操作 Windows。**

你说一句话，它就在你的电脑上把活干完：认得按钮、填得了表、跑得完整套流程。

**Give your agent real hands on Windows.** Say one sentence and it finds the right button, fills the form, and finishes the whole job — on your own machine. One-time purchase, runs as often as you like, screen data never leaves your PC, and it works with legacy apps that have no API.

## 它能做什么

- **认得按钮，不靠坐标** —— 窗口挪了、分辨率变了、换了主题皮肤，照样点得准。
- **会动手** —— 点按、双击、右键、输中文、快捷键、滚动、拖拽、切窗口、导出文件。
- **干完整流程** —— 打开软件 → 登录 → 填表 → 导出，一串动作一次跑完，中途断了还能接着跑。
- **老软件也能用** —— 没有接口的 OA、ERP、政务客户端、财务软件、微信 / QQ，一样能自动化。
- **一次买断** —— 用一遍和用一万遍一个价，跑多少次都不再额外花钱；个人与非商业永久免费。
- **屏幕不出门** —— 画面与内容只留在本机，不上传云端。
- **敢交给它跑整夜** —— 四档安全模式、随时接手、全程留痕可回溯。
- **谁在用** —— 文员运营、老板算账、行动不便的人，动动嘴就把电脑上的活干完。

## What it does

- Finds the right control by meaning, not by pixel — it still clicks correctly after a window moves, a resolution changes or a theme is swapped.
- Clicks, types (including Chinese), fires shortcuts, scrolls, drags, switches windows and exports files.
- Runs a whole workflow end to end — open, sign in, fill the form, export — and picks up where it stopped if interrupted.
- Works with apps that have no API: legacy OA, ERP, government clients, accounting software, WeChat / QQ.
- One-time purchase: run it once or ten thousand times, the price is the same. Free for personal and non-commercial use.
- Screen contents stay on your machine; nothing is uploaded.
- Four safety modes, instant takeover, full audit trail — safe enough to leave running overnight.

## 谁适合用

- **文员、运营** —— 每天重复的填表、导数据、搬窗口，交给它跑。
- **老板、小团队** —— 不用给每个老系统都买接口，一次买断就把活干完。
- **行动不便的人** —— 动动嘴就能操作电脑，不用一下一下点鼠标。

## Download

Windows 10/11 · x64 · installers are published under [Releases](../../releases).

- **Full version (recommended)** — `Mindreach-Qiaoshou-Setup-0.19.3.exe` — desktop automation, tray guard, scheduler, background service.
- **Store (Lite) version** — Microsoft Store build, sandboxed, no admin rights, no background service. Search for *巧手 Mindreach* in the Store.

Check the `.sha256` file next to each installer before running it.
**If the GitHub download stalls (common from mainland China):** direct fetches of release assets frequently reset mid-transfer (measured here: `curl 55 Connection reset` / 443 timeouts). It is the route, not the file — prefix the asset URL with a mirror. Measured working, 42 MB in 18 s:

`https://ghfast.top/https://github.com/allen202611/mindreach/releases/download/v0.19.3/Mindreach-Qiaoshou-Setup-0.19.3.exe`

Backup mirror: 蓝奏云 `https://wwbkz.lanzout.com/iIqkX4kqfxuj` （提取码 `8bc2`）.

## Privacy

Short version: your data stays on your PC. Full policy: <https://allen202611.github.io/mindreach/privacy/>

## Why stars matter

A star here is not vanity — it is the only signal that tells an accessibility tester, a translator, or a maintainer that this project is worth their evening. If you know someone whose hands or eyes no longer cooperate, star the repo and pass it on. That is how the next person finds it.

## Help build it

You do not need to be a C++ veteran to be useful here:

- **Report what breaks** — open an issue with the screen reader you use, the app you tried, and what should have happened.
- **Test on real bodies** — try it with one hand, with tremor, with a magnifier, with NVDA or Narrator, and tell us the truth.
- **Translate** — interface strings, docs, Store listing text; every language lowers the wall.
- **Write docs and demo scripts** — people find this project by watching it work.
- **Send patches** — planner, UIA verb mapping, OCR fallback, safety rails; small, readable PRs are welcome.

Look for issues labelled `good first issue` and `help wanted`. If you are not sure where to start, open a discussion and say hello — I read everything.

## Sponsors

The project stays free for personal use. If you want to keep it alive, [支持开发者 on 爱发电](https://afdian.com/a/lei13069937) — monthly tiers start at ¥5, one-off tips are pinned on top. Every backer gets a name on the in-app honour wall; tier colours and titles are described in the sponsor page.

## License

Free for personal use. Source code is Apache-2.0 in [mindreach-core](https://github.com/allen202611/mindreach-core); documentation, assets and official builds are covered by [LICENSE](LICENSE).

---

## 配套：PwmVault 密码保险柜

Mindreach 让 Agent 有了手，[**PwmVault**](https://allen202611.github.io/pwmvault/) 让它有钥匙。

需要登录的站点，密码始终留在本地加密库里；Mindreach 拿到的只是一张**一次性票据**——哪个身份、填到哪个窗口、60 秒内、只能用一次，票据里没有一个字符的密码。
PwmVault 自己往目标窗口填一次，Mindreach 接着干活，两端独立安装、独立运行，任一方不存在都不影响另一方。

## Use it from an agent

MCP / CLI / Skill —— see **[integration.md](integration.md)** for the config, the six MCP tools, the safety modes and the error codes.

The skill file itself lives in the open-source repo: [SKILL.md](https://github.com/allen202611/mindreach-core/blob/main/SKILL.md).
