# Supported firmware API (PoC 1)

Target: ESP-IDF 4.4 / arduino-esp32 2.0.x on XIAO ESP32-C3. Anything not listed
fails the build with `not supported by the simulator: <symbol>` (or
`... header <path>`). Headers copied from the originals are in `runtime/vendor/`.

| Header | Supported |
|---|---|
| `Arduino.h` | `setup`/`loop`, `millis`, `micros`, `delay`, `delayMicroseconds` (blocking), `yield`, `pinMode`, `digitalRead`, `digitalWrite`, `pulseIn` (timed from part waveforms), `shiftOut`, `shiftIn` (reads levels the circuit has settled to, at most one new one per 0.5 ms), `attachInterrupt`, `attachInterruptArg`, `detachInterrupt`, `digitalPinToInterrupt` (`RISING`, `FALLING`, `CHANGE`, low and high level; Uno and Nano: D2 and D3 only), `random`, `randomSeed`, `map`, `min`/`max`, `String` and `Print`/`Stream` (original arduino-esp32 sources), `Serial` (USB CDC, to the event log) |
| `HardwareSerial.h` | `HardwareSerial(0/1)`: `begin`, `available`, `read`, `peek`, `write`, `print*`. Data goes to/from a UART part (`onUart`/`part.uartWrite`) on the `begin` pins' nets, e.g. a `dfplayer` part |
| `Esp.h` | `ESP.restart()`, `getFreeHeap`, `getChipModel`, `getChipCores`, `getCpuFreqMHz` (fixed values) |
| `WiFi.h` | `WiFi.mode`, `begin` (with `channel` and `bssid`), `disconnect`, `reconnect`, `status`, `isConnected`, `localIP`, `gatewayIP`, `subnetMask`, `macAddress`, `SSID`, `channel`, `RSSI`, `setAutoReconnect`, `setSleep`, `hostByName` (the hub's DNS, see below), and scanning: `scanNetworks` (all 2.0.17 arguments, sync or async), `scanComplete`, `scanDelete`, `SSID(i)`, `RSSI(i)`, `BSSID(i)`, `BSSIDstr(i)`, `channel(i)`, `encryptionType(i)`. Status codes and auto-reconnect follow 2.0.17; scanning and BSSIDs: see below |
| `WiFiUdp.h` | `begin`, `stop`, `beginPacket` (IP, dotted string or host name), `write`, `endPacket`, `parsePacket`, `available`, `read`, `peek`, `flush`, `remoteIP`, `remotePort` |
| `WiFiClient.h` | `connect` (IP, dotted string or host name, timeout ms), `write`, `print*`, `available`, `read`, `peek`, `stop`, `connected`, `setTimeout` (s; also the Stream read timeout, as in 2.0.17), `setNoDelay` |
| `WiFiClientSecure.h` | The 2.0.17 public API without TLS: plain bytes, logged as `https`. `connect` fails (0) unless `setInsecure`, `setCACert`, `setCACertBundle` or `setPreSharedKey` was called, as on the real board; certificates and keys are stored only. `verify` and `getFingerprintSHA256` return false; `getPeerCertificate` and `WiFiClientSecure(int socket)` are missing |
| `HTTPClient.h` | The real arduino-esp32 2.0.17 `HTTPClient` (`runtime/vendor/HTTPClient`, LGPL-2.1), so requests, headers, chunked responses and return codes (−1 connection refused / DNS failure, −11 read timeout, …) are the library's own |
| `esp_wifi.h` | `esp_wifi_set_ps`, `esp_wifi_get_ps`, `esp_wifi_get_mac`, `esp_wifi_set_csi_config`, `esp_wifi_set_csi_rx_cb`, `esp_wifi_set_csi`, `esp_wifi_set_promiscuous`, `esp_wifi_get_promiscuous`, `esp_wifi_set_promiscuous_filter`, `esp_wifi_get_promiscuous_filter` (stored only, see below; `WIFI_PROMIS_FILTER_MASK_*` from the original header; no `esp_wifi_set_promiscuous_rx_cb`) |
| `esp_now.h` | `esp_now_init`, `deinit`, `register_recv_cb` (4.4 signature), `unregister_recv_cb`, `add_peer`, `del_peer`, `is_peer_exist`, `send` (`ESP_ERR_ESPNOW_NOT_INIT`, `_ARG` for no data or more than 250 bytes, `_NOT_FOUND`, `_IF` when the peer's `ifidx` is not enabled by `WiFi.mode`, `_ARG` when the peer's non-zero `channel` is not the home channel: libespnow.a "Peer channel is not equal to the home channel, send fail!"), `add_peer` (`_ARG` for `channel` > 14 or an `ifidx` other than STA/AP), `esp_wifi_config_espnow_rate` (`ESP_ERR_WIFI_NOT_INIT` before `WiFi.mode`, `ESP_ERR_WIFI_IF` for an interface that is not STA/AP or not enabled by the mode, `ESP_ERR_INVALID_ARG` for a value outside `wifi_phy_rate_t`; the rate is stored, air time and CSI do not depend on it). The order of these checks and the codes not quoted from a header or library are assumptions (closed-source libraries) |
| `esp_timer.h` | `esp_timer_get_time` |
| `esp_system.h` | `esp_restart`, `esp_random` |
| `esp_err.h` | `ESP_ERROR_CHECK` (aborts → simulated reboot), `esp_err_to_name` (names of the generic, Wi-Fi and ESP-NOW codes the runtime returns; others `UNKNOWN ERROR`) |
| `freertos/*` | `xTaskCreate`, `xTaskCreatePinnedToCore`, `vTaskDelete(NULL)`, `vTaskDelay`, `vTaskDelayUntil`, `xTaskGetTickCount`, queues (`xQueueCreate`, `Send`, `SendToBack`, `SendFromISR`, `Receive`, `uxQueueMessagesWaiting`, `vQueueDelete`), semaphores (`Mutex`, `Binary`, `Counting`, `Take`, `Give`, `GiveFromISR`, `vSemaphoreDelete`), interrupts and critical sections as in the 2.0.17 C3 `portmacro.h`: `portDISABLE_INTERRUPTS`/`portENABLE_INTERRUPTS` (not nested), `portMUX_TYPE`, `portMUX_INITIALIZER_UNLOCKED`, `portMUX_INITIALIZE`, `portENTER_CRITICAL`/`portEXIT_CRITICAL` with `_ISR` and `_SAFE` variants, `taskENTER_CRITICAL`/`taskEXIT_CRITICAL` (+ `_ISR`), `vPortEnterCritical`/`vPortExitCritical` (nested; the mux is ignored on the single core). |
| `esp32-hal-ledc.h` | `ledcSetup`, `ledcWrite`, `ledcWriteTone`, `ledcWriteNote`, `ledcRead`, `ledcReadFreq`, `ledcAttachPin`, `ledcDetachPin`, `ledcChangeFrequency`, and from `Arduino.h` `analogWrite`, `analogWriteResolution`, `analogWriteFrequency`, `tone`, `noTone`, `setToneChannel` (signatures as in 2.0.17). C3 limits: 6 channels, 14 bits max, channels (0,1)(2,3)(4,5) share a timer (changing one's frequency changes its pair), `freq · 2^bits` must be ≤ 80 MHz; `ledcSetup` returns 0 with the original `log_e` message otherwise. `digitalWrite` on an attached pin has no effect; `pinMode` detaches |
| `driver/gpio.h` | `gpio_set_direction`, `gpio_set_pull_mode`, `gpio_set_level`, `gpio_get_level`, `gpio_reset_pin` |
| `driver/rmt.h` (legacy) | enough for WS2812 libraries: `rmt_config`, `rmt_driver_install/uninstall`, `rmt_get_counter_clock`, `rmt_translator_init`, `rmt_write_sample` (pixel bytes are logged), `rmt_wait_tx_done` |
| `mbedtls/md.h` | SHA-256 and HMAC-SHA-256: `mbedtls_md_*`, `mbedtls_md_hmac_*`, `mbedtls_md`, `mbedtls_md_hmac` |

### Wi-Fi scan and BSSID

`WiFi.scanNetworks(async, show_hidden, passive, max_ms_per_chan, channel, ssid, bssid)` follows
2.0.17 `WiFiScan.cpp`: a running scan returns `WIFI_SCAN_RUNNING`; the results come from the
hub's router (one access point: SSID, BSSID `02:52:50:00:00:01`, `router.channel`, the RSSI the
board hears it at, as for `wifi_connected`; `authmode` WPA2_PSK, WPA3_PSK or OPEN), present when
the router is on, 2.4 GHz, in range and on a scanned channel. The scan takes `max_ms_per_chan`
(2.0.17 passes it as `scan_time.active.max` with `active.min` 100, so an active scan stays at
least 100 ms, or as `scan_time.passive`; 0 = 120 ms active / 360 ms passive, assumed from the
ESP-IDF Wi-Fi guide) of virtual time on each scanned channel: one, or all 13 of ESP-IDF 4.4's
default country. A synchronous scan waits at most 10 s (`waitStatusBits(WIFI_SCAN_DONE_BIT,
10000)`) and then returns `WIFI_SCAN_FAILED` while the scan keeps running; `scanComplete` fails
after `max_ms_per_chan × 20` ms like 2.0.17. While the station is connecting (after
`WiFi.begin` or an auto-reconnect, until it is connected, `WiFi.disconnect` or a disconnect that
is not retried) a scan fails at once with `WIFI_SCAN_FAILED`, as `esp_wifi_scan_start` returns
`ESP_ERR_WIFI_STATE` ("wifi still connecting", `esp_wifi.h`). A new scan replaces one still
pending (after `scanComplete` gave up on it): only the newest scan's result is kept (assumption:
ESP-IDF aborts the older scan). Hidden SSIDs and other access points are not modelled. A board
whose station MAC, or soft-AP MAC (station + 1), is the router BSSID is a load error.

`WiFi.begin(ssid, pass, channel, bssid)`: with a BSSID only that access point is joined
(`wifi_sta_config_t.bssid_set`); another BSSID ends in `NO_AP_FOUND` after the 1 s scan, status
`WL_NO_SSID_AVAIL`. The channel only says where the driver's scan starts
(`wifi_sta_config_t.channel`, ESP-IDF 4.4: "scan starting from the specified channel"), so the
board joins the router on `router.channel` whatever channel was passed; firmware that requires
a channel checks `WiFi.channel()` itself.

### CSI and promiscuous mode (open leniency)

CSI is delivered for every ESP-NOW frame the board receives and for the router's beacons
(10 per second) once `esp_wifi_set_csi(true)` is on, with or without promiscuous mode, and at
any ESP-NOW PHY rate. Promiscuous mode and its filter are stored and read back only.

This is an **open leniency, pending hardware evidence**. The ESP-IDF 4.4 header wording is
ambiguous: `esp_wifi_set_csi` / `esp_wifi_set_csi_config` fail with `ESP_ERR_WIFI_NOT_STARTED`
"WiFi is not started by esp_wifi_start or promiscuous mode is not enabled". Espressif's esp-csi
`csi_recv` example enables promiscuous mode before CSI. It has been seen on the C3 that
promiscuous mode with `WIFI_PROMIS_FILTER_MASK_MGMT` was needed for CSI from another station's
ESP-NOW frames. An 802.11b frame (ESP-NOW's default 1 Mbps DSSS) has no L-LTF, yet yields CSI
here. Gating CSI on either would change the existing CSI fixtures and goldens, so it waits for a
measurement on the real board.

## Circuits

Built-in parts: `resistor` (`ohms`, `watts`), `led` (`color: "red"`), `button` (scenario `button`; `held: true`: pressed from the start, and a click in the app switches it),
`npn` (pins `b`,`c`,`e`), `lipo` (`mah`, `soc`; pins `+`,`-`).
Plug-in parts (`parts/`, see `docs/parts.md`): `ldr`, `reed`, `slide`, `pir`, `line`, `buzzer`, `buzzer_passive`, `dht11`, `hcsr04`, `ld2410`, `ws2812_ring`, `dfplayer`,
`bh1750`, `dht22`, `diode`, `joystick`, `mpu6050`, `nmos`, `pot`, `relay`, `rgb_led` (common cathode), `rotary_encoder`, `servo`, `soil_moisture`.
Board pins: `D0`–`D10`, `A0`–`A3`, `3V3`, `GND`, `5V`, `BAT`. Damaged parts: scenario `replace`.

Other board kinds (`boards[].kind`): `esp32_devkit` (DOIT ESP32 DevKit V1, 30 pins; pads `VIN`, `GND`, `GND2`,
`3V3`, `EN`, `VP`, `VN`, `D2`–`D35`, `RX0`/`TX0`, `RX2`/`TX2`, also `GPIOn` and `5V` = `VIN`), `esp32s3_devkit`,
`xiao_esp32s3`, `esp32c3_supermini`, `arduino_uno`, `arduino_nano` and `rpi_pico`. All of them run firmware.

Uno, Nano and Pico sketches are compiled for the same host runtime as the ESP32 ones, so this differs from the chips:

- `int` is 32 bits (16 on the ATmega328P); RAM and flash sizes are not limited.
- Registers (`PORTB`, `TCCR1A` …), `avr/io.h`, `avr/interrupt.h`, `EEPROM.h` and `analogReference` do not exist.
- `Servo.h` and `avr/pgmspace.h` are built in. ESP32-only headers such as `WiFi.h` compile here but not for the chip.
- The Uno and Nano GPIOs work at 5 V: HIGH from 3.0 V, LOW up to 1.5 V, pull-ups to 5 V, `analogRead` 0–1023 for
  0–5 V, `analogWrite` on pins 3, 5, 6, 9, 10 and 11 (at 1000 Hz, not 490/980 Hz). More than 3.6 V on a pin of a
  3.3 V board damages it.
- On the Uno, Nano and Pico, `analogRead(0)` is `analogRead(A0)`. The Pico reads 10 bits unless
  `analogReadResolution` says otherwise.

`esp32-hal-adc.h`: `analogRead`, `analogReadRaw`, `analogReadMilliVolts`, `analogReadResolution`
(GPIO0–5, 0–2500 mV).
Pins wired into a circuit are solved by ngspice: `digitalRead` returns the level
from the node voltage (≥ 2.475 V HIGH, ≤ 0.825 V LOW, otherwise or floating a
seeded random bit), and a read right after a pin change in the same slice waits
for the recompute. Pins not in the circuit behave as in PoC 1.

### PWM in circuits

A pin with 0 < duty < 1 is solved in two states (driven 3.3 V, driven 0 V) and the results are
averaged with the duty as weight: average LED current, plug-in `s.v`/`s.i`, battery discharge,
ADC, resistor power (D·V²/R). Damage uses the worst case: the on-state peak current for LEDs
and GPIO current ratings, and per-state voltage extremes for GPIO overvoltage. With n ≤ 3 PWM
pins in one connected component all 2^n states are solved (independent phases, weight = product
of duties); beyond 3 pins per component only all-on/all-off are solved with the mean duty and
the log gets `pwm_approx {pins: [{board, gpio}]}`. If all components together would need more
than 64 solves, the largest components collapse to all-on/all-off one at a time (each named in
its own `pwm_approx`; the others stay exact); only if that is not enough are all PWM pins solved
as one all-on/all-off group. Components
are split at GND and the 3V3/5V/BAT rails. `digitalRead`/`analogRead` on a PWM net use the
average voltage; the log gets `pwm_read {board, gpio}` once for each undriven pin on a PWM net
(the hub cannot see individual reads), meaning phase-level reads are not modelled. The PWM
itself is logged as `pwm`.

Known gap: `ledcSetup` returns the requested frequency and does not reject frequencies below
the divider minimum (about 76 Hz at 10 bits), which real hardware refuses.

Verified third-party libraries: Adafruit NeoPixel 1.12.x, DFRobotDFPlayerMini 1.0.6.

Internet (design 6c): host names resolve to fake addresses in 198.18.0.0/15, and TCP to any
address outside the router subnet is answered by the hub per `internet.rules` (events `dns` and
`internet_request`). Nothing leaves the Mac.

Not supported (selection): real TLS, MQTT, WebSocket, HTTP keep-alive, mDNS, Wi-Fi AP mode,
`esp_now_register_send_cb`, NVS, ESP-IDF `driver/ledc.h`, ADC, I2C, SPI, chip registers
(`soc/*.h`, `REG_WRITE`), ESP-IDF 5.x / arduino-esp32 3.x headers.
