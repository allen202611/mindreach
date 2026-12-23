# Hook Mindreach up to your agent（把巧手接给模型当手和眼）

Mindreach gives an agent **a pair of hands**（给 Agent 装一双巧手）: an **execution layer** for Windows that it reads the screen structure, clicks by meaning, types, keys, scrolls, and keeps an auditable trace. The brain stays outside — any model or agent can drive it.

巧手是执行层：看懂屏幕 + 动手 + 留证据；不做业务判断，大脑由外部模型负责。

Three ways to connect. Pick one.

---

## A. MCP — any client that speaks MCP

```json
{
  "mcpServers": {
    "qiaoshou": {
      "command": "C:\\Apps\\Mindreach\\.venv\\Scripts\\python.exe",
      "args": ["-X", "utf8", "-m", "dp.mcp_server"],
      "env": { "PYTHONIOENCODING": "utf-8" }
    }
  }
}
```

Six tools are published:

| tool | what it does |
|---|---|
| `peek` | read the control tree of the foreground window (cheap, text) |
| `shot` | screenshot to a file, returns the path |
| `click` | click by control name / aid / ref, or by coordinates |
| `type` | send text |
| `press_key` | send key combos (`CTRL+S`, `ALT+TAB`) |
| `scroll` | wheel by dx/dy |

Action tools are gated by the safety mode: in `dry-run` they all return `GATE_DENIED` and nothing is clicked.

## B. CLI — works with anything that can run a command

```powershell
cd C:\Apps\Mindreach
.\qiaoshou.cmd info
.\qiaoshou.cmd peek --style blocks
.\qiaoshou.cmd elements
.\qiaoshou.cmd shot --width 1280
.\qiaoshou.cmd control click --name 保存
.\qiaoshou.cmd control type --text 你好
.\qiaoshou.cmd control key --keys CTRL+S
.\qiaoshou.cmd find --text 提交
.\qiaoshou.cmd script --lines "open notepad|wait 2|type 你好" --mode drive
```

Every command returns a JSON envelope: `{"ok":true,"cmd":...,"data":{...}}` or `{"ok":false,"code":...,"msg":...}`.
**Dry-run first, then run for real** — that is the intended usage.

## C. Skill — for clients that read a skill file

The repo ships [`SKILL.md`](https://github.com/allen202611/mindreach-core/blob/main/SKILL.md): when to use, the MCP config, the full CLI surface, the four safety modes, the error codes, and the hard boundaries. Drop it into your agent's skill directory.

---

## Safety modes

| mode | behaviour |
|---|---|
| `dry-run` | annotate only, never act (default) |
| `guide` | highlight the target, wait for a human click |
| `background` | act inside the target window, try not to steal focus |
| `drive` | actually act (including coordinate clicks) |

Switch with `.\qiaoshou.cmd mode drive`. If a human touches the keyboard or mouse, Mindreach **yields** (`HUMAN_TOOK_OVER`) — that is by design, not a bug.

## Error codes you will actually see

| code | meaning |
|---|---|
| `NO_TARGET` | the landing point is not inside the target window (covered / focus moved) |
| `GATE_DENIED` | current safety mode forbids the action |
| `HUMAN_TOOK_OVER` | human input detected, Mindreach backed off |
| `NEEDS_ELEVATION` | needs administrator (UAC click-through, service install) |
| `LICENSE_REQUIRED` | org-shaped capability (batch, audit export, cloud model) |

## Boundaries (part of the contract)

- runs on the local machine only; screenshots are not uploaded, credentials inside window text are not read;
- no built-in business judgement — it will not decide whether to send, pay or delete;
- desktop UI automation cannot run on a locked or inactive session (Windows limitation);
- no screen streaming, no remote keyboard/mouse.

---

Source: [allen202611/mindreach-core](https://github.com/allen202611/mindreach-core)
