# Writing a Prism part

A part is a folder. Prism finds it by its `kind`:

```
<parts folder>/<kind>/
  part.json      definition (required)
  model.cir      SPICE subcircuit (required)
  behavior.js    behaviour module (optional)
```

Folders searched, first match wins: the project's `"partsDirs"` (relative to the
project file), then the parts inside the app
(`Prism.app/Contents/Resources/parts`, which are also good examples to copy from). No rebuild is needed to add a part.

## part.json

```json
{"schemaVersion": 1, "kind": "reed", "pins": ["1", "2"], "props": {"magnet": "far"}, "behavior": true}
```

- `kind` must match the folder name.
- `pins` are the names used in wires (`"door.1"`) and in the behaviour (`s.v("1")`).
- `props` are defaults. Any key on the project's part entry overrides them
  (`{"id": "door", "kind": "reed", "magnet": "near"}`); the behaviour reads `part.props`.
- `behavior`: `true` if there is a `behavior.js`; a name (`"logic"`) uses `<parts folder>/_shared/logic.js`, one module for several
  kinds (it can tell them apart by `part.kind`).
- `propOptions` (optional): for text props, the values the editor offers, `{"mode": ["voltage", "current"]}`; the default must be one of them.

### Drawing data (optional, for the editor)

```json
{"footprint": {"size": [5.1, 4.3], "pins": {"1": [0.85, 2.15], "2": [4.25, 2.15]}},
 "symbol": "generic",
 "controls": [{"prop": "lux", "type": "slider", "min": 0, "max": 2000, "scale": "log"}]}
```

These fields never change a simulation.

- `footprint`: the body box `size` `[w, h]` and one pad position `[x, y]` per pin (all pins,
  no others). Millimetres at rotation 0, origin at the top-left corner of the box; pads may
  lie outside it (axial leads). Without `footprint` the part is drawn automatically:
  - 1–2 pins: axial, body 7.6 × 2.5, pads 10.16 mm apart on its centre line;
  - 3–4 pins: one row (SIP) 2.54 mm apart, in `pins` order;
  - 5 or more: two rows 7.62 mm apart (DIP), ⌈n/2⌉ per row: the first half left to right
    along the bottom row, the rest right to left along the top row.
- `symbol`: a built-in symbol (`resistor`, `led`, `button`, `npn`, `battery`, `buzzer`,
  `capacitor`, `ldr`, `switch`, `generic`; default `generic`) or the name of an `.svg` file in the part folder, drawn
  inside the body box (the editor removes scripts from it).
- `controls`: inputs the editor offers during a run. Each is
  `{"prop", "type": "slider" | "toggle" | "hold" | "select" | "keys", "min"?, "max"?, "step"?, "scale"?, "options"?}`:
  a slider needs `min < max` and sends a number; its `scale` is `"linear"` (default) or `"log"`, which
  spreads a range over decades for wide ranges such as lux and needs `min >= 0` (the editor also has a
  number field next to it); a toggle sends `true`/`false`; a select needs
  `options`, a non-empty list of strings, and sends one of them
  (`{"prop": "magnet", "type": "select", "options": ["near", "far"]}`). Changing one sends the
  scenario step `{"part": {"id": <id>, "<prop>": value}}`, so `prop` is a name your
  `onScenario` reads.
- `model3d`: a 3D model for the 3D view, a `.glb` file inside the part folder given as a relative
  path with `/` (`"models/body.glb"`; no `..`, not absolute). Reserved: the 3D view does not load it
  yet and draws every part from its kind and footprint.
- `enclosure`: what a 3D-printed case needs from the part, `{"height": 15.1, "openings": [...], "defaultMode": "inside"}`.
  `height` (mm above the board, > 0) is optional; without it the 3D view's part height is used.
  `defaultMode` is optional: `inside` (default), `panel` or `external` (the part sits outside the case, e.g. a reed switch).
  Each opening is `{"name", "face", "at", "size", "shape", "kind"}`: `name` is unique in the part;
  `face` is `top`, `+x`, `-x`, `+y` or `-y`; `at` is the centre on that face in part-local mm (`top`: `[x, y]` as
  in `footprint`; a side face: `[position along the face, height above the board]`); `size` is `[w, h]` mm (both
  > 0; a circle uses `size[0]` as its diameter); `shape` is `circle` or `rect`; `kind` is `connector`, `sensor`,
  `light`, `control`, `vent` or `rf`. Built-in values come from the datasheets: LED 5 mm T-1 3/4, 6 x 6 tact switch
  plunger dia. 3.5, HC-SR501 dome dia. 23, HC-SR04 transducers dia. 16, DHT11 housing 12 x 15.5, WS2812 ring OD 44.5,
  12 mm buzzers, SS12D00 lever slot 4 x 2 (along its travel; lever 2 x 4 mm per the SS12D00 datasheet), HC-SR04 transducers at x = 9 and 36, y = 9, and for the XIAO ESP32-C3 the USB-C shell 9.0 x 3.2
  from the Seeed dimension drawing. Estimated, not from a datasheet: the HLK-LD2410 radar window 20 x 14 (the 22 x 16
  board less a 1 mm border, estimated from module photos, +-1 mm) and the DFPlayer Mini microSD slot 12 x 2.5 on the +x
  edge (card 11 x 1.0 plus clearance, estimated from module photos, +-1 mm).

- `bus`: for an I2C or SPI part, which pins are the bus, so that `onI2c` or `onSpi` is called:
  `{"type": "i2c", "sda": "sda", "scl": "scl", "addresses": ["0x23", "0x5c"], "defaultAddress": "0x23", "power": ["vcc", "gnd"], "minVolts": 2.4}`
  (the prop `addr` picks the address) or
  `{"type": "spi", "sck": "clk", "mosi": "din", "miso": "do", "cs": "cs", "power": ["vcc", "gnd"]}` (`miso` and `cs` are
  optional; `csActiveLow` is true unless given). Below `minVolts` (2.5 unless given) between the `power` pins the part does not answer.
- `kicad`: what KiCad netlist export writes for the part (파일 → KiCad로 내보내기, MCP `kicad_export`).
  `{"footprints": [{"footprint": "Library:Name", "pins": {"1": "vcc", "2": "gnd"}}], "value": {"prop": "ohms"}}`:
  one KiCad component per footprint (reference `<id>`, or `<id>_1`, `<id>_2`, … for several, e.g. a module on two
  headers); `pins` maps KiCad pad numbers to the part's pins (pins left out have no pad); `footprint` is optional
  (without it the component is exported with no footprint and listed for the user to assign in KiCad); `value` names
  the prop written as the component value (`4.7k`, `100n`), else the kind is written. `false` means the part has no
  body on a PCB (a load cell wired to its module) and is left out. Modules use KiCad's female header footprints
  (`PinSocket_1xNN`) with pads in `pins` order: check the order against your module's silkscreen before ordering a board.

A run ignores these fields. `prism parts` checks them: a bad one is reported under `errors`
and replaced by its default (automatic footprint, `generic`, no controls, no `model3d`, no `enclosure`, no `kicad`) in the listing;
a valid `model3d` is listed as written.

## prism parts

`prism parts [--project <file>]` prints the library as one JSON line: the built-in parts
(`resistor`, `led`, `button`, `npn`, `lipo`), then every part folder in search order (with the
project's `partsDirs` when `--project` is given; a kind found again later is hidden, as in a run).

```json
{"schemaVersion": 1,
 "boards": [{"kind": "xiao_esp32c3", "size": [21.0, 17.8], "pins": {"D0": [2.88, 16.52], "...": []},
             "aliases": {"GPIO2": "D0", "A0": "D0", "...": "..."}, "gpioWithoutPad": [0, 1, 11, "...", 19]}],
 "parts": [{"kind": "ldr", "pins": ["1", "2"], "props": {"lux": 100}, "footprint": {"...": "..."},
            "symbol": "generic", "controls": ["..."], "source": "/…/parts/ldr"}],
 "errors": [{"dir": "/…/parts/bad", "message": "…"}]}
```

- Parts: `source` is `"builtin"` or the part folder. Every part has a `footprint`
  (the automatic one when part.json has none).
- XIAO ESP32-C3 (21.0 × 17.8 mm) is drawn from the component side with its long edges
  horizontal and USB-C on the left: the bottom row is D0..D6 left to right, the top row 5V,
  GND, 3V3, D10, D9, D8, D7 left to right, each facing D0..D6; pads 2.54 mm apart, rows 15.24 mm apart. `BAT` (the battery pads on the
  back; minus is GND) is a point inside the outline.
- `aliases` maps the other names wires may use (`GPIOn`, `A0`–`A3`) to the pad, in upper case;
  pin names are case-insensitive (`d8` is `D8`). `gpioWithoutPad` lists GPIOs a wire may name
  (`GPIO12`) that have no header pad.

## model.cir

Exactly one subcircuit named like the kind, with one node per pin, in `pins` order:

```spice
* Reed switch: closed while a magnet is near
.subckt reed 1 2
rsw 1 2 1e12
.ends
```

Lines starting with `*` are comments. Element names inside the subcircuit are
what the behaviour changes with `part.set`. Use a 0 V voltage source (`vs p s 0`)
wherever the behaviour needs a current (`s.i("vs")`). Parts with a behaviour
are always solved by ngspice (never by the digital layer).

## behavior.js

```js
export default {
  init(part) {},              // once, before the first solve
  onScenario(part, step) {},  // scenario {"atS": 1, "part": {"id": "<id>", ...}} (step is that object)
  onSolve(part, s) {},        // after every circuit change, and after your own scenario steps and timers
  onPin(part, pin, level, t) {},  // firmware (or another part's `part.out`) drives a board pin on this part pin's net: level 0/1 on every write while
                                  // an output and when it becomes one (the latched level), -1 = released to input; t in µs
  onUart(part, pin, bytes) {},    // the firmware sent bytes on a UART whose TX pin is on this part pin's net
  onPwm(part, pin, hz, duty) {},  // a board pin on this part pin's signal path (or in its connected component) changed PWM: duty 0..1, hz 0 = PWM released
  onI2c(part, req) {},            // a transaction to this part's address: req {addr, dir: "read" | "write", data, rxLen, stop, repeatedStart};
                                  // return {ack: true, data: [...]}; nothing or no `ack` = NACK
  onSpi(part, req) {},            // a transfer while this part is selected: req {tx, mode, bitOrder, clockHz}; return {rx: [...]}
  onPixels(part, pin, bytes) {},  // WS2812 data (the bytes the RMT driver wrote) from a board pin on the signal path
};
```

| API | Meaning |
|---|---|
| `part.id`, `part.kind`, `part.props` | instance id, kind and properties |
| `part.set(element, value)` | change an element of the subcircuit (SI units: ohms, volts, amps); solved before the boards run again |
| `part.after(ms, fn)` | call `fn` after `ms` of **virtual** time |
| `part.emit(kind, fields)` | event log line `{"kind": kind, "part": id, ...fields}` |
| `part.now()` | virtual time in µs |
| `part.wave(pin, [[dt, level], …])` | play a digital waveform on the board pin wired to `pin`: each `dt` (µs) is the time since the previous edge (the first: since now); `level` 1, 0, or `null` = release; a new wave replaces the pin's edges from its first edge on; an empty wave does nothing |
| `part.out(pin, level)` | tell the other plug-in parts on `pin`'s signal path at once that it is now 0 or 1 (their `onPin`), or a PWM signal with this duty (their `onDuty(part, pin, duty)`), without waiting for a solve; change the circuit with `part.set` as well. At most 20000 signals per update, then `part_signal_loop` once |
| `part.pixels(pin, bytes)` | send WS2812 bytes on to the parts on `pin`'s signal path (their `onPixels`, with `true` as a third argument) |
| `part.uartWrite(pin, bytes)` | send bytes (plain array of integers 0–255; anything else throws) to the UART whose RX pin is on `pin`'s net; they arrive after their wire time at that UART's baud |
| `part.display({width, height, format, pixels, on, brightness})` | show a picture on the part; `pixels` are bytes, `format` is `"mono1"` (default) or `"matrix8x8"` |
| `part.tone(hz)` | sound this part as a square wave of `hz` (0 = stop) |
| `part.play(file, volume)` | play an `.mp3` (`volume` 0..1) from the part's `sdDir`; returns its length in ms, or -1 if the file is missing or the part has no `sdDir` |
| `part.stopSound()` | stop whatever this part is playing |
| `part.sdFiles` | array (a property, not a function): sorted names of the top-level `.mp3` files in `sdDir`, read when the part is loaded (empty without `sdDir`) |
| `s.v(pin)` | pin voltage to ground (V) |
| `s.high(pin, volts)` | share of the time the pin is above `volts`: 0 or 1, in between with PWM |
| `s.i(source)` | current through an inner voltage source (A, into its + terminal) |

Module-level variables are per part instance (each instance has its own JS runtime).
`part.set` changes made in `onSolve` cause another solve; at most 4 rounds per update.

## Microsecond waveforms

The circuit is solved at most once per 500 µs slice, too slow for single-wire sensors.
`part.wave` bypasses it: the board reads the waveform on an input pin at its own virtual
time (`digitalRead`, `pulseIn`, `micros()` loops). A part answering `onPin` reaches the
board within microseconds. A board pin set as an output ignores waveforms (the firmware
wins) and the log gets `pin_conflict {part, gpio}` once. A wave or UART write on a pin with
no board pin on its net gives `wave_unwired` / `uart_unwired` once. Bytes sent before the
firmware calls `begin` on that UART are lost, as on hardware.

## PWM, pixels and signal paths

Protocol signals (UART, WS2812 data, `part.wave`, `onPin`, `onPwm`) follow the **signal path**
of a part pin: the pin's own net, or the net on the far side of one built-in `resistor`
(up to 10 kΩ; for example a 330 Ω series resistor on a WS2812 data line, or 1 kΩ on a DFPlayer RX).
Rules: exactly one resistor, no chaining; the path never goes into or out of GND or the
3V3/5V/BAT rails (otherwise pull-ups would route a signal to every vcc and gnd pin). `onPin`
also stops at a resistor with a capacitor behind it: an RC delay follows the solved circuit.

`onPwm` is called when the PWM of a board pin on the path changes (LEDC, `analogWrite`,
`tone`). It also reaches every other plug-in part with a pin in the PWM pin's connected
component (nets joined through any parts, split at GND and the rails, as for PWM solving):
for example a passive buzzer between 5V and the collector of an NPN whose base the pin drives
through a resistor. Each part is called once per change, with its first pin in that
component (`pin` is the signal-path pin when there is one). Attaching and releasing a pin (`hz` 0) call only `onPwm`, never `onPin`. In `onSolve`
a PWM pin shows its **average** (`s.v`, `s.i`); duty and frequency come from `onPwm`. `onPixels` gets the bytes exactly as the firmware's RMT
`rmt_write_sample` wrote them.

## Sound

Every part has one sound: a new `tone` or `play` replaces the previous one. Each request is
logged as `sound {part, hz}`, `sound {part, file, ms, volume}` or `sound {part, stop: true}`,
whether or not a speaker is used, so the same seed gives the same log. The hub only plays
sound out loud with `prism run --audio` at speed 1; at any other speed it stays silent and
logs `audio_muted {reason: "speed"}` once (`reason: "device"` if the speaker cannot be opened).

`sdDir` is a part property: a path relative to the project file, or starting with `~`. An
absolute `sdDir` is refused (`part_error`, the behaviour is not loaded). Only the project's own
part entry can set it: an `sdDir` default in `part.json` is ignored. The `file` given to
`part.play` is normalised and must stay inside `sdDir`. `..`, absolute paths and symlinks
pointing out of it stop the behaviour with `part_error`, even if the module catches the
exception (the path is checked even when the part has no `sdDir`). Each file is read once per
part to measure its length; reading counts against the 50 ms call budget beyond 1 s per call. Only `.mp3` files
(any case) play. Tones made by toggling a pin with `digitalWrite` produce no sound; use
LEDC, `analogWrite` or `tone`.

## What model.cir may contain

Exactly one `.subckt … .ends` block with device lines (r, c, l, v, i, d, q, j, m, b, e, f, g, h),
`+` continuation lines, `.model` and `.param`. Everything else is refused when the part is
loaded — notably `.control` (ngspice would run it, including `shell`), `.include` and `.lib`.
`part.set` can change r, c, l, v and i elements.

## Sandbox

Each instance runs in its own QuickJS runtime with no module loader: there is no
`os`, `std`, file, network or process access, and `require` does not exist.
Limits: 16 MiB of memory and 50 ms of CPU time per call (time spent waiting while
other programs use the processor does not count, but a behaviour close to the limit may
still pass on a fast machine and fail on a slow one). `Math.random`
is seeded from the run seed and `Date` reports virtual time, so runs are reproducible.
Event kinds the hub uses (`damage`, `led`, `board_*`, `pin_*`, `pwm`, `pwm_approx`, `pwm_read`, `sound`, `audio_muted`, …) cannot be emitted,
and the fields `t`, `kind`, `board`, `part` are set by the log. A module that throws,
exceeds a limit or calls `part.set` with an unknown element is stopped and the
event log gets `part_error {part, message}`; the simulation continues.

## Built-in plug-in parts

| kind | pins | props / scenario | behaviour |
|---|---|---|---|
| `ldr` | `1`,`2` | `lux` (100) | R = 10 kΩ·(lux/10)^−0.7, lux ≥ 0.1 (also the `light` scenario step) |
| `reed` | `1`,`2` | `magnet`: `"near"`/`"far"` | closed 0.1 Ω while near |
| `slide` | `com`,`a`,`b` | `position`: `"a"`/`"b"` | SPDT |
| `pir` | `vcc`,`out`,`gnd` | `holdS` (2); step `{"motion": true}` | 3.3 V out for `holdS` after the last motion; needs ≥ 4.5 V on vcc (`pir_unpowered`) |
| `line` | `vcc`,`out`,`gnd` | `onLine` (false) | LOW over the line, else vcc |
| `buzzer` | `+`,`-` | — | active buzzer: 110 Ω load; `buzzer {on}` when > 5 mA; sounds a 2300 Hz tone while on |
| `buzzer_passive` | `+`,`-` | `type`: `"piezo"` (default, 1 MΩ) / `"magnetic"` (16 Ω) | tone at the PWM frequency while 0 < duty < 1 and the on-state voltage across it is ≥ 1.5 V; event `buzzer_tone {hz}` on change. On-state voltage is average/duty, exact only when the off state is 0 V across the buzzer. A 16 Ω magnetic buzzer straight on a GPIO overcurrents the pin (damage) |
| `ws2812_ring` | `vcc`,`din`,`gnd` | `count` (16), `order` (`"GRB"`) | real colours from `onPixels`; per LED 1 mA + 20 mA·(R+G+B)/255 on vcc; dark below 3.5 V (`ring_unpowered`, again after each power-up; losing power clears the colours and emits an all-dark `ring`, start-up does not); short data updates the first LEDs, extra is dropped; event `ring {colors}` on change; `ring_logic_level {vcc}` once when vcc > 4.7 V and data is 3.3 V |
| `dfplayer` | `vcc`,`rx`,`tx`,`gnd` | `sdDir` (none: every play gives -1), `volume` (30, 0..30) | DFPlayer Mini over UART 9600, real 10-byte frames; 20 mA idle, 20 + 80·volume/30 mA playing; silent below 3.2 V (`dfplayer_unpowered`) |
| `dht11` | `vcc`,`data`,`gnd` | `temperature` (25), `humidity` (50) | single-wire answer after a ≥ 18 ms LOW start; integer values; 5.1 kΩ pull-up |
| `hcsr04` | `vcc`,`trig`,`echo`,`gnd` | `distanceCm` (100) | ≥ 10 µs trig: echo HIGH `distanceCm`·58 µs after 250 µs; 38 ms outside 2–400 cm |
| `ld2410` | `vcc`,`tx`,`rx`,`gnd` | `state` (0 none, 1 moving, 2 still, 3 both), `moveCm`, `moveEnergy`, `stillCm`, `stillEnergy` | basic target frame on `tx` every 100 ms |
| `hx711` | `vcc`,`gnd`,`dt`,`sck`,`e+`,`e-`,`a+`,`a-`,`b+`,`b-` | — | circuit only: ~1.5 mA supply, E+ from vcc through 10 Ω, E− to ground, high-impedance A/B, DT, SCK; the serial protocol is not modelled |
| `load_cell` | `e+`,`e-`,`a+`,`a-` | `grams` (0, slider 0..1000), `capacityG` (1000) | 1 kΩ bridge, (A+ − A−)/E = 1 mV/V · grams/capacity |
| `ahct125` | `1oe`,`1a`,`1y`,`2oe`,`2a`,`2y`,`gnd`,`3y`,`3a`,`3oe`,`4y`,`4a`,`4oe`,`vcc` (DIP-14 order) | — | none: Y = vcc through 25 Ω while OE < 0.8 V and A > 2.0 V, else 0 V (a disabled output is modelled low, not high-impedance) |
| `capacitor`, `capacitor_polar` | `1`,`2` / `+`,`-` | `farads` (1e-7 / 1e-4) | charges and discharges over time in steps of 0.5 to 100 ms (backward Euler), so time constants from about 2 ms are right; faster ones settle within a step. Starts empty, except straight across a stiff supply (bypass capacitor): full. `cap_reversed` once below −1 V |

### I2C, SPI and other parts

| kind | what it does |
|---|---|
| `bh1750` | light sensor, I2C 0x23 or 0x5C; `lux` |
| `bme280` | temperature, humidity and pressure, I2C 0x76 or 0x77; `temperature`, `humidity`, `pressure` (hPa) |
| `mpu6050` | acceleration and rotation, I2C 0x68 or 0x69; `ax`, `ay`, `az` (g), `gx`, `gy`, `gz`, `temperature` |
| `ssd1306` | 128×64 OLED, I2C 0x3C or 0x3D; `color` |
| `mcp23017` | 16 more pins over I2C, 0x20 to 0x27; the bare chip, so the bus needs pull-ups |
| `max7219` | 8×8 LED matrix over SPI; `color` |
| `dht22` | as `dht11`, with tenths; `temperature`, `humidity` |
| `diode` | 1N4148 |
| `nmos` | 2N7000, conducts from about 1.6 V at the gate |
| `pot` | `ohms` (10 kΩ), `position` 0 to 1 |
| `joystick` | KY-023: `x`, `y` from -1 to 1, `pressed` |
| `rotary_encoder` | KY-040 with a push button: `position`, `pressed` |
| `relay` | module with one changeover contact; `activeLow` |
| `rgb_led` | common cathode; shows the colour from the three currents |
| `servo` | SG90: 544 to 2400 µs at about 50 Hz give 0 to 180° |
| `soil_moisture` | `ao` falls as `moisture` rises; `do` goes LOW from `threshold` on |

### Parts for general electronics

| kind | behaviour |
|---|---|
| `tmp36` | 0.5 V + 10 mV/°C (`temperature`), from 2.7 V |
| `flex_sensor`, `force_sensor`, `tilt_sensor` | `angle` 25 to 100 kΩ over 180°; `newtons` 10 kΩ at 1 N, open at 0; `tilted` opens the switch |
| `photodiode`, `ambient_light` | 0.05 µA/lux from k to a; 0.5 µA/lux from c to e (`lux`) |
| `gas_sensor` | MQ-2 module at 5 V, heater 150 mA; `ao` rises with log `ppm`, `do` low from `alarmPpm` |
| `ultrasonic_3pin` | trigger and echo on `sig` (PING))) type, 5 V), 58 µs per cm |
| `ir_receiver` | the remote's `key` as an NEC frame on `out` (address 0, usual 21-key codes: `1` 0x0C … ), repeats while held; `""` lets go |
| `keypad_4x4`, `dip_switch_4`, `dip_switch_6`, `dip_switch_dpst` | `key` joins row and column; `s1`… and `on` close their contacts |
| `light_bulb` | resistance of the hot filament (`volts`²/`watts`), blows above 1.5 × `volts` (`bulb_blown`) |
| `ws2812`, `ws2812_strip` | as `ws2812_ring`; the data after their own LEDs goes on out of `dout` |
| `seven_segment` | `common` cathode or anode; a segment lights above 0.3 mA and stays visible for 30 ms (multiplexing); warns above 30 mA |
| `seven_segment_clock` | HT16K33 at 0x70: digits at RAM 0, 2, 6, 8, colon bit 1 of RAM 4 (Adafruit backpack layout) |
| `lcd1602`, `lcd1602_i2c` | HD44780 with a 4 or 8 bit bus / behind a PCF8574 at 0x27; ASCII, 8 own characters, cursor, blink, shift. The parallel one shows nothing until `vo` is at least 2.5 V below `vcc`; the busy flag cannot be read |
| `dc_motor`, `gearmotor`, `dc_motor_encoder`, `vibration_motor` | a resistance; speed 1000, 33, 40 rpm per volt, or 100 % at 3 V. No inertia, back-EMF or inductive kick. Encoder: 44 pulses per turn (`pulsesPerRev`) on `a`, `b`, `a` first when forwards |
| `battery_9v`, `battery_aa`, `coin_cell`, `solar_cell` | a voltage behind 1.7 Ω, 0.2 Ω per cell (`count`), 15 Ω; solar: 5.5 V open, `milliamps` at `sun` 100 % |
| `power_supply` | `volts` up to `amps`, then constant current |
| `lm7805`, `ld1117v33` | 5 V / 3.3 V, 2 V / 1.1 V lost at least |
| `pnp`, `pmos`, `tip120`, `zener`, `inductor`, `relay_dpdt`, `optocoupler_4n35`, `opamp_741`, `l293d` | SPICE models; an inductor is only its winding resistance (the solution is DC); a relay closes at 70 % and opens at 20 % of `volts` |
| `lm393`, `lm339` | open-collector outputs: add a pull-up |
| `timer_555`, `timer_556` | comparators at ⅓ and ⅔ of `vcc`, flip-flop and discharge switch; the period follows the resistors and capacitors around it, up to about 200 Hz |
| `74hc00`, `02`, `04`, `08`, `10`, `11`, `14`, `20`, `21`, `27`, `32`, `73`, `74`, `75`, `86`, `93`, `132`, `283`, `595`, `4017` (each with `74hc` in front), `cd4511` | the chips' logic with real pin orders. Edges from firmware and from other logic chips count at full speed; edges that exist only in the solved circuit (a 555) at most one per 0.5 ms. A PWM input gives a plain gate the average output, also through several gates; clocked chips see no PWM |
| `pcf8574` | I2C port with weak pull-ups and `int`; address 0x20 (`addr`), or 0x20 to 0x27 from `a0` to `a2` once one of them is wired |
| `multimeter` | `mode` voltage (10 MΩ), current (0.1 Ω), resistance (3 V behind 10 kΩ, circuit without power); at most ten readings a second |
| `function_generator` | sine, square, triangle up to 200 Hz, `volts` peak to peak around `offset`, 50 Ω |
| `oscilloscope` | two channels against `gnd`, `msPerDiv` × 10, `voltsPerDiv` × 8; samples every 0.5 ms at best |
| `header_8`, `usb_a` | eight free pins; a 5 V supply |

A part shows a value on the canvas with the event `readout {text}` or `readout {value, unit, level?}`; an empty text clears it.

### DFPlayer details

Commands: `0x01` next, `0x02` previous, `0x03` track n (n-th top-level `.mp3` of `sdDir`, by name),
`0x06` volume, `0x0C` reset (answers `0x3F` after 1500 ms), `0x0D` resume, `0x0E` pause,
`0x0F` folder (`NN/NNN.mp3`), `0x12` mp3 folder (`mp3/NNNN.mp3`), `0x16` stop. A frame with the
ack bit gets an ACK after 20 ms. A finished track reports `0x3D` with the track number; a
missing file reports `0x40` `0x0006`. Anything else logs `dfplayer_unsupported {cmd}` once.
A bad frame is dropped up to the next `0x7E`. Events: `dfplayer_play {track, file}` (`file` is
null for a missing `0x03`/next/previous), `dfplayer_cmd {cmd, param}`.
Limits: resume restarts the file from the beginning (the finished report still arrives on
time); a volume change during playback applies to the next play; below 3.2 V playback stops
and nothing is reported when power returns.
