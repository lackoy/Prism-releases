# Scenario Tests (`prism test`)

`prism test` runs declarative scenario tests (`.prism-test.json`) headlessly against a Prism project on the deterministic virtual clock. Assertions are evaluated in a streaming fashion inside the hub run loop on every `EventLog` event and every electrical `Outcome` (never relying on 50 ms UI snapshots or wall-clock timing).

Inside the app, the **시험** tab runs the same files. On the command line `prism` is
`/Applications/Prism.app/Contents/MacOS/prism`. Each example project of the app holds a test file.

## CLI

```sh
prism test <file_or_dir>... \
  [--project <path>] \
  [--base-dir <dir>] \
  [--seed <u64>] \
  [--format human|json] \
  [--junit <path>] \
  [--filter <substr>] \
  [--wall-timeout <s>] \
  [--keep-run-dir]
```

- Passing a directory discovers `*.prism-test.json` recursively in alphabetical order.
- `--project <path>`: overrides the `project` field in the test file.
- `--base-dir <dir>`: resolves project-relative paths (`firmware`/`sketch`, `partsDirs`, `hostPc.server.cwd`) against `<dir>` instead of the project file's parent directory (used when running temporary `.prsm` containers).
- `--seed <u64>`: overrides the deterministic RNG seed.
- `--format human` (default): concise terminal pass/fail summary with failure details.
- `--format json`: writes only the JSON report to stdout (serial echo and build output are redirected to stderr).
- `--junit <path>`: writes a JUnit XML report for CI integration.
- `--filter <substr>`: runs only cases whose `name` contains `<substr>`.
- `--wall-timeout <s>`: overrides `wallTimeoutS` per case (default `60`).
- `--keep-run-dir`: preserves the temporary run directory after execution (deleted automatically by default).

### Exit Codes

| Code | Meaning |
|---|---|
| `0` | All cases and assertions passed |
| `1` | One or more assertions failed |
| `2` | Build failure, `firmware_stuck`, ngspice error, wall-clock timeout, or other simulation error |
| `3` | Test/project file syntax or validation error, path containment violation, or invalid CLI arguments |
| `130` | Interrupted by `Ctrl-C` / `SIGTERM` |

## File Format (`.prism-test.json`)

```json
{
  "schemaVersion": 1,
  "name": "Button turns LED on safely",
  "project": "led_button.prsm",
  "seed": 42,
  "durationS": 4.0,
  "steps": [
    { "atS": 1.0, "button": { "id": "sw1", "pressed": true } },
    { "atMs": 2500, "button": { "id": "sw1", "pressed": false } }
  ],
  "assertions": [
    {
      "id": "led_on",
      "name": "LED turns on within 3s",
      "afterS": 1.0,
      "withinS": 3.0,
      "mode": "eventually",
      "part": { "id": "d1", "on": true }
    },
    {
      "id": "led_current",
      "mode": "always",
      "part": { "id": "d1", "currentMa": { "max": 20 } }
    },
    { "id": "safe", "noDamage": true },
    { "id": "serial_ok", "afterS": 1.0, "withinS": 3.0, "serial": { "board": "b", "contains": "LED ON" } }
  ]
}
```

### Top-Level Fields

- `schemaVersion` (required): must be `1`.
- `name` (required): non-empty string.
- `project` (optional): relative path to `.prsm` or `.json` project file. Must stay within the test file's directory (or `--base-dir`); `..` escapes, absolute paths, and escaping symlinks are rejected. Can be overridden with `--project`.
- `seed` (optional `u64`): defaults to the project's `seed` (or `0`).
- `durationS` (required for single-case): virtual duration in seconds (`0 < durationS <= 600`).
- `wallTimeoutS` (optional, default `60`): per-case wall-clock safety timeout in seconds.
- `mergeProjectScenario` (optional, default `false`): when `false`, test `steps` replace the project's `scenario`.
- `failFast` (optional, default `false`): stops a case early as soon as any assertion definitively fails.
- Single-case (`steps[]`, `assertions[]`) **or** multi-case (`cases: [{ name, seed?, durationS, steps?, assertions, mergeProjectScenario?, failFast? }]`), mutually exclusive. Multi-case tests build each board's firmware once and start fresh board processes and circuits for each case.

### Steps

Each step specifies **either** `atS` (finite seconds `>= 0`) **or** `atMs` (integer milliseconds), never both, plus one or more standard scenario actions (`button`, `light`, `part`, `replace`, `pin`, `routerPower`). All identifiers must match `^[A-Za-z0-9_]+$`, all numbers must be finite, and forbidden fields (`sdDir`, `partsDirs`, `hostPc`) are rejected.

### Assertions

Each assertion has:
- `id`: unique identifier within the case matching `^[A-Za-z0-9_]+$`.
- `name` (optional): human-readable label (defaults to `id`).
- Time selector:
  - Point-in-time: `atS` or `atMs` (mutually exclusive; valid for `pin`, `part`, `net`).
  - Window: `afterS` + `withinS`, `afterS`, `withinS`, or `between: [fromS, toS]`. Omitting all selects `[0, durationS]`.
- `mode`: `"eventually"`, `"always"`, or `"never"` (omitted for `atS`/`atMs` point checks and `count` checks). Defaults: `always` for `noDamage`/`noWarnings`, `eventually` otherwise.
- Exactly one assertion kind:

| Kind | Fields | Checks |
|---|---|---|
| `pin` | `board`, `pin`, optional `level` (`0\|1\|null`), `mode`, `voltageV`, `currentMa`, `pwmDuty`, `pwmHz` | Board GPIO logical, electrical, and PWM state |
| `part` | `id`, optional `on`, `currentMa`, `voltageV`, `powerMw`, `pinCurrentMa: {pin, min?, max?}`, `soc` | Circuit part electrical values and on/off state |
| `net` | `terminal` (`"<id>.<pin>"`) or `net`, `voltageV` | Voltage of the net containing the terminal or net name |
| `serial` | `board`, optional `contains`, `regex`, `equals`, `count` | Board `serial` log lines |
| `event` | `kind`, optional `board`, `part`, `match` (`{key: value}`), `count` | Any hub `EventLog` event |
| `i2c` | `board`, `addr` (`"0x3C"`), optional `dir` (`"read"`/`"write"`), `txHexPrefix`, `rxHexPrefix`, `status`, `count` | I2C transactions of the board |
| `spi` | `board`, optional `part` (the selected one), `txHexPrefix`, `rxHexPrefix`, `count` | SPI transfers of the board |
| `display` | `part`, optional `on`, `litPixels`, `region: {x, y, w, h, litPixels}`, `sha256` | Picture of an OLED or LED matrix |
| `noDamage` | `true` or `{ids?: [...]}` | Zero matching `damage` events |
| `noWarnings` | `true` or `{allow?: [...]}` | Zero non-allowed warning events (`overcurrent_warning`, `pin_floating`, `pin_undefined`, `pin_conflict`, `ring_logic_level`, `wave_unwired`, `uart_unwired`, `scenario_error`, `part_error`, `elec_error`) |

Numeric ranges `{min?, max?}` are closed intervals (`min <= x <= max`) with finite bounds.

## JSON Report Schema

`prism test --format json` outputs:

```json
{
  "ok": true,
  "seed": 42,
  "deterministic": true,
  "summary": {
    "cases": 1,
    "passed": 1,
    "failed": 0,
    "errors": 0,
    "durationVirtualS": 4.0,
    "durationWallMs": 310
  },
  "build": {
    "b": { "ok": true, "abiWarnings": [], "durationMs": 210 }
  },
  "cases": [
    {
      "name": "Button turns LED on safely",
      "ok": true,
      "endReason": "finished",
      "assertions": [
        { "id": "led_on", "status": "pass", "matchedAtS": 1.0005 }
      ]
    }
  ]
}
```

- `diagnostics` (`damaged`, `warnings`, `tailSerial`, `relevantEvents`) is attached **only to failing cases** and capped at 20 items per list (20 serial lines per board).
- On build failure, `build.<board>.errors` (capped at 20 lines) and optional `unsupportedSymbol` are populated, `cases` is `[]`, and exit code is `2`.
- Without a manual `hostPc` (a `hostPc` without `hostPc.server`), two runs with the same seed produce identical JSON reports apart from wall-clock fields (`durationWallMs`, `build.<board>.durationMs`). With a manual `hostPc`, `deterministic` is `false` and speed is locked to `1`.

## Board Process Resource Limits (`rlimit`)

Board process resource limits (POSIX `setrlimit`) are **off by default** for `prism run` and `prism serve` (so long-running interactive or max-speed sessions are never killed by `SIGXCPU`), and **enabled automatically by `prism test`**. Environment overrides apply in all modes (`run`, `serve`, and `test`).

| Limit | `prism run` / `prism serve` default | `prism test` default | Env Override (`0` disables) | Enforced on macOS |
|---|---|---|---|---|
| `RLIMIT_CPU` | Off | `ceil(wallTimeoutS) + 15` s | `PRISM_BOARD_RLIMIT_CPU_S` | Yes (`SIGXCPU` terminates runaway CPU-bound firmware) |
| `RLIMIT_FSIZE` | Off | `64` MiB | `PRISM_BOARD_RLIMIT_FSIZE_MB` | Yes (caps file writes without affecting mmap'd IPC) |
| `RLIMIT_AS` / `RLIMIT_DATA` | Not set | Not set | — | Intentionally **not** set on macOS: XNU does not reliably enforce them, and `RLIMIT_AS` can break shared-memory (`mmap`) IPC mappings and dynamic loader reservations |
