# Mindreach · 巧手

**Give a computer back to someone who can no longer use their hands.**

And for the models: **Mindreach gives an agent a pair of hands.**

I have spent enough time around people whose bodies stopped cooperating — a stroke, a spinal injury, a hand that shakes, eyes that can no longer read a normal screen — to know one thing: the computer is not a luxury for them. It is their connection to family, to work, to the world. And when the hands stop working, that connection is taken away overnight, while everything on the desk stays exactly where it was.

Mindreach exists for that moment. You say one sentence, and it clicks, types, scrolls and opens windows for you — locally, on your own machine. No account. No cloud upload. No subscription. Nothing to prove, nothing to pay, nobody watching.

It was built for people who can't use a mouse every day, and it is free because the people who need it are already carrying enough.

## What it does

- **Say it once** — voice commands drive real clicks, typing, window switching and file operations, not a toy macro.
- **Works with what you already have** — plain Windows 10/11, no special hardware, no driver install.
- **Local first** — speech and screen understanding stay on the device; nothing leaves it unless you ask.
- **Low-vision friendly** — high-contrast themes, large text, screen-reader narration, keyboard-only paths.
- **Recoverable** — every action is logged and reversible; a single hotkey stops everything.
- **Honest about limits** — it is not magic; it fails out loud instead of pretending it worked.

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

The project stays free. If you want to keep it alive, [支持开发者 on 爱发电](https://afdian.com/a/lei13069937) — monthly tiers start at ¥5, one-off tips are pinned on top. Every backer gets a name on the in-app honour wall; tier colours and titles are described in the sponsor page.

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

