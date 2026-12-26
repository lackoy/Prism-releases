# `prism mcp`: unified MCP server for Prism

`prism mcp` is a single MCP server on stdio (JSON-RPC 2.0, one message per line) that exposes **19 Prism tools**—circuit reading, simulation, firmware builds, scenario tests, circuit editing, and 3D-printable case design—through one registration.

Each tool call is forwarded as one JSON line (`{"id", "server": "prism", "tool", "args"}`) over the owner-only unix socket opened by the running Prism app, and the app's reply is returned as the `tools/call` result. Every edit is recorded in the app's `History` as one undo step (`⌘Z`).

Golden tool schema (19 tools): `docs/mcp-tools.json`.

---

## Setup (one registration)

### Recommended: one-click connect in the Prism app

1. Open the Prism app and choose **파일 → AI 연결 → Claude Code에 연결**.
2. Review the allowed edit scopes (**회로 편집**, **케이스 편집**) and click **지금 연결**.
3. Start a new Claude Code session.

Clicking **지금 연결** automatically removes legacy `prism-viewer` / `prism-agent` entries if present, registers a single `prism` entry (`--scope user`), and never touches other MCP servers.

### Manual: Claude Code CLI

```sh
# Packaged app:
claude mcp add --scope user prism -- /Applications/Prism.app/Contents/MacOS/prism mcp

# Dev build:
cargo build -p simhub
claude mcp add --scope user prism -- <repo>/target/debug/prism mcp
```

### Manual: Claude Desktop (`~/Library/Application Support/Claude/claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "prism": {
      "command": "/Applications/Prism.app/Contents/MacOS/prism",
      "args": ["mcp"]
    }
  }
}
```

The Prism app must be running with a project open (for headless scenario testing without the app, use `prism test <file>`). The socket path is `~/Library/Application Support/Prism/mcp.sock` (override: `PRISM_MCP_SOCK` in both the app and `prism mcp`). When the app is not running, tool calls return an `isError` result guiding the user to open Prism (or use `prism test`), and `prism mcp` stays alive.

---

## Permission model & scopes

Prism has no per-call approval popup: your MCP client (Claude Code, Claude Desktop) handles per-call user consent. Inside Prism, you control connection access and edit scopes without restarting or re-registering:

- **파일 → AI 연결 → AI 연결 허용** (master switch, default **ON**, remembered):
  - Turning it **OFF** immediately closes all open AI connections and refuses new ones (your edit scope choices stay remembered).
  - While **ON**, **보기·실행·시험** (all 14 read, build, simulation, and test tools) is **always included**.
- **Edit scope checkboxes** (both default **ON**, remembered in `localStorage`, synced between **파일 → AI 연결** and the **Claude Code에 연결** window):
  - **회로 편집** (`circuitEdit`): enables `circuit_edit`, `kicad_export`.
  - **케이스 편집** (`caseEdit`): enables `enclosure_edit`, `enclosure_export`.
  - `project_save` is allowed whenever **either** `회로 편집` or `케이스 편집` is ON, and refused when both are OFF.
- **Immediate effect:** `tools/list` always lists all 19 tools. Turning a scope OFF takes effect on the very next tool call without reconnecting—a refused call returns a plain Korean `isError` telling you which setting to turn on in Prism.
- **Status badge:** The bottom-left badge shows `AI 연결됨 · 끊기` (or `AI 연결됨 (보기 전용) · 끊기` when both edit scopes are OFF). Clicking **끊기** drops current connections once.

### Execution, undo, timeouts, and safety

- **Atomic undo:** `circuit_edit` and every case edit apply as one undo step (`⌘Z`). Circuit edits are refused while a simulation is `running`, `paused`, or `building`.
- **Unsaved changes:** `sim_control` (start), `fw_build`, and `sim_test` work even with unsaved edits by writing the in-memory project into a `0600` temp `.prsm` in `$TMPDIR` with `--base-dir` (deleted right after load; never modifies the project file until `project_save`).
- **Background `sim_test`:** Runs `prism test --format json` in a separate hub process (`AI 시험 중` badge) without interfering with an active simulation in the app.
- **Timeouts:** Default 30 s (`PRISM_MCP_TIMEOUT_MS` overrides). `fw_build`, `sim_control`, and `sim_test` default to 120 s; `enclosure_get` defaults to 60 s. JSON-RPC batches (arrays) are not supported.
- **Security:** Owner-only `0600` unix socket in a `0700` folder with `getpeereid` peer UID check; strict ID/range validation; `partsDirs`/`sdDir`/`hostPc` cannot be modified via MCP; file paths are canonicalized and confined to the project folder (`<project>/cases/` for case I/O). Serial output is passed through as printed by firmware.
- **Threat model:** the socket admits any process running as your user, with no token. A token would have to live in a file that the same user can read, so it would not stop such a process. The guard against unwanted use is the app's **AI 연결 허용** switch (on by default; turn it off when no AI should connect) and the **AI 연결됨 · 끊기** badge, which shows and ends every connection. Other users on the Mac cannot connect.

---

## Tools (19 total)

Some tools cover several operations: `action` (or `view` in `sim_log`) picks one, and each uses only its own arguments.

### 보기 · 실행 · 시험 (14, always included while `AI 연결 허용` is ON)

| Tool | What it does |
| --- | --- |
| `project_info` | Open project path, `dirty` flag, boards (name, kind, power, firmware, `case`), network/scenario presence. |
| `parts_list` | Installed parts and boards (`kind`, `pins`, default `props`, `controls`); no internal file paths. |
| `circuit_summary` | Boards, parts with representative values, nets as terminal lists, actual `wires` (`<id>.<pin>` or `@<id>`), and `junctions`. |
| `circuit_view` | 2D circuit PNG (1024 px); `board` crops, `highlight` marks parts or nets, `live` adds the run layer. |
| `fw_build` | Builds one board or all firmware boards; returns per-board `{ok, errors[], abiWarnings[], warnings[], durationMs, unsupportedSymbol?}`. |
| `sim_control` | `action`: `start` (`speed`, `durationS` ≤ 600, `paused`, `seed`; unsaved changes run from a temp file), `pause`, `resume`, `step` (a paused run, by `us` ≤ 10 s), `stop`. The same run shown in the app, labelled `AI가 시작함`. |
| `sim_input` | Live scenario step (`button`, `light`, `part`, `replace`, `pin`, `routerPower`); run-only, never saved. |
| `sim_state` | Run state, virtual time, speed, builds, last end reason, and `values`: pins, net voltages, part currents, damage (`board`, `parts` filters; `null` before a run, `stale` after it). |
| `sim_wait` | Waits `seconds` (≤ 60 virtual) or `until` an event (`kind`, `board`, `text`); ≤ 20 s wall; returns immediately when paused. |
| `sim_log` | `view`: `events` (default; incl. serial, from the cursor `since`; `kinds`, `board`, `limit` ≤ 1000), `timeline` (compressed pin/part transitions; `pins`, `parts`, `fromUs`, `toUs`), `bus` (I2C/SPI transactions; `protocol`, `addr`, `part`, `afterSeq`, `limit` ≤ 200). |
| `display_read` | An OLED or LED matrix: `stats`, `ascii` or `png`. |
| `sim_test` | Runs a `.prism-test.json` `file` (inside the project folder) or inline `scenario` in a background `prism test` process and returns the structured JSON report. |
| `enclosure_get` | Board case (placement, params, ops) and its check report (`ok`, `summary`, `failures`, `warnings`, `findings`, body bounds); `enclosure: null` without a case. `include`: `parts` (part geometry: size, height, openings, connected ids), `profiles` (print tolerance profiles). |
| `enclosure_render` | PNG render: `view` (`iso`/`top`/`front`/`side`/`section`), `lid` (`on`/`off`/`exploded`). |

Run logs shown to the AI (`sim_log`, `sim_wait`) include Wi-Fi SSIDs and TCP host/port of firmware connections; passwords and secrets are never shown.

### 회로 편집 (`circuitEdit`, 2)

| Tool | What it does |
| --- | --- |
| `circuit_edit` | `action`: `apply` (default): an atomic batch of 1–100 `ops` (`add_part`, `remove_part`, `set_part_prop`, `add_board`, `remove_board`, `set_board`, `move`, `rotate`, `add_wire`, `remove_wire`, `remove_junction`, `rename`, `set_network`) as one undo step; `undo` (`⌘Z`) or `redo` (`⇧⌘Z`): one history step, returns `canUndo`, `canRedo`, and the updated `circuit_summary`. |
| `kicad_export` | Writes the circuit as a KiCad netlist to `kicad/<project>.net` in the project folder (overwrites; saved project needed). Returns `path`, counts, and the parts/pins KiCad needs attention for: `noFootprint`, `skipped`, `pinsWithoutPad`. Same as 파일 → KiCad로 내보내기. |

### 케이스 편집 (`caseEdit`, 2)

| Tool | What it does |
| --- | --- |
| `enclosure_edit` | One undo step per call; auto ops are regenerated. `action`: see below. |
| `enclosure_export` | Print-oriented 3MF or STL into `<project>/cases/`. Refused when the check has errors, unless `allowErrors: true`. |

| `enclosure_edit` action | Arguments |
| --- | --- |
| `create` | New case with default placement (`params?`, `replace?`). |
| `place` | Partial placement update: `parts {id: {mode, at, rot, face}}`. |
| `set_params` | Partial `params`: `wall`, `floor`, `clearance`, `fit`, `cornerR`, `lid` (`snap`/`screw`), `bed`. |
| `set_profile` | Apply a print tolerance profile (`profileId`) and snapshot its values into the project. |
| `add_ops` | Add `ops` (`cutout`, `hole`, `subtract`, `add`, `boss`, `vent`, `mount`, `text`); each accepted or rejected on its own. |
| `update_op` | Change `fields` of one user op by `id`. |
| `remove_ops` | Remove ops by `ids` (a removed auto op stays hidden until `restore_auto`). |
| `restore_auto` | Restore hidden auto ops (`keys?`; omit for all). |

### 편집 공통 (`circuitEdit || caseEdit`, 1)

| Tool | What it does |
| --- | --- |
| `project_save` | Saves the open project to its existing path (refused if no path or if both edit scopes are OFF). |

---

## Case frame

**Case frame:** Millimetres. `x` right, `y` down (as in the editor), `z` up; origin at top-left corner of interior floor. Face coordinates `[u, v]`: `top` `[x, y]`; `±x` `[y, z]`; `±y` `[x, z]`. Panel parts: `at` is `[position along wall, height above floor]`.

---

## Migrating from `prism-viewer` / `prism-agent`

Previously, Prism registered three separate servers (`prism`, `prism-viewer`, `prism-agent`). They are now unified into `prism` (`prism mcp`):

- **Claude Code:** Open **파일 → AI 연결 → Claude Code에 연결** in Prism and click **지금 연결** (or run `claude mcp remove --scope user prism-viewer && claude mcp remove --scope user prism-agent` manually).
- **Claude Desktop:** Remove `"prism-viewer"` and `"prism-agent"` from `claude_desktop_config.json`, keeping only `"prism"`.
- **Transitional aliases:** `prism mcp viewer` and `prism mcp agent` still work during the transition—they print a deprecation notice to `stderr` and run the same unified 19-tool `prism` server with your in-app scopes.

## Tool names before 0.1.0

The 40 earlier tools are now 19. A session that was open during the update still has the old names: start a new one.

| Earlier | Now |
| --- | --- |
| `prism_status` | `project_info` |
| `circuit_undo`, `circuit_redo` | `circuit_edit` with `action` |
| `sim_start`, `sim_pause`, `sim_resume`, `sim_step`, `sim_stop` | `sim_control` with `action` |
| `sim_status` | `sim_state` |
| `sim_timeline`, `sim_bus_log` | `sim_log` with `view` |
| `circuit_get`, `enclosure_check`, `enclosure_profiles` | `enclosure_get` (with `include`) |
| `enclosure_create`, `enclosure_place`, `enclosure_set_params`, `enclosure_set_profile`, `enclosure_add_ops`, `enclosure_update_op`, `enclosure_remove_ops`, `enclosure_restore_auto` | `enclosure_edit` with `action` |
| `enclosure_export_print` | `enclosure_export` |
