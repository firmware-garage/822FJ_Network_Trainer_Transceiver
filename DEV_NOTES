## The VPW library: what's in here and why

What the source on this machine shows:

- **`class2_sniffer`** has its own listen-only decoder. It uses edge timestamps in an IRAM interrupt, compensates for receiver release lag (25 us by default, adjustable with `skew`), and has no transmit code at all. It uses no library.
- **`sunfire_head_unit`** is a single-loop sketch with no VPW code.
- **The classic `cluster_trainer`** calls the matafonoff-style API, but it was only compile-checked against a stub. Its README says the patched library was never on this machine.
- **Your web-injector firmware** is now compared line by line, from github.com/firmware-garage/J1850VPW_Transceiver (fetched read-only on 9 Nov 2026, commit 635212f). The findings and what changed here are in the next section.

The library in `lib/J1850VPW_ESP32` is the latest VoodooMods ESP32 fork of matafonoff's library (commit e9fe8eb, December 2024). It has three small changes, listed in `lib/J1850VPW_ESP32/PATCHES.md`:

1. `PROPOGATION_DELAY` defaults to 18 us in `j1850vpw.h`, exactly as in your validated copy, and can still be set from `platformio.ini`.
2. The TX pin no longer drives the bus active at boot.
3. The architecture tag was fixed so PlatformIO accepts the library.

The timing, CRC, decoder and send loops were not changed.

**What a source review shows, before any bench test:**

- **CRC:** `send()` always appends the J1850 CRC-8 (poly 0x1D, init and final XOR 0xFF). The sketch passes payloads without the CRC. The host tests compare our CRC with the library's own `crc()`, copied verbatim, over 200,000 random frames: no mismatches.
- **Transmit:** it busy-waits on `micros()` using `digitalWrite`. The targets are 64 us and 128 us symbols, a 200 us SOF and a 280 us EOF. RX interrupts are detached during a send. On core 1 the only things left that can stretch a symbol are the tick interrupt and the occasional cross-core IPC.
- **Arbitration:** at each passive symbol it waits `PROPOGATION_DELAY` us, then checks that RX shows passive. If not, it stops with `J1850_ERR_ARBITRATION_LOST`. Upstream uses 10 us. This build uses **18 us**, the value your web-injector firmware runs on your real transceiver and the value you confirmed works. That leaves the last 46 us of each 64 us short passive symbol for the real check. Earlier versions of this port used 40, inferred from the sniffer's 25 us skew setting. Your validated hardware overrides that inference.
- **Bus idle:** before sending it waits up to `VPW_IDLE_WAIT_MS` (20 ms) for 300 us of idle. Otherwise it returns `J1850_ERR_BUS_IS_BUSY`, and the scheduler retries 15 ms later.
- **Receive:** decoding happens in the edge interrupt, on core 0 here. Frames go into a store that the library doesn't lock. The UI pops frames on the same core with that core's interrupts masked, which closes the race.
- **Known limits:** the library's RX interrupt (`__handleRnChange`) and `digitalRead`/`digitalWrite` are in flash, not IRAM (checked in the built ELF). That's only a problem if something writes flash while it runs, and this firmware has no Wi-Fi, NVS or OTA. Active level is one setting for both pins (default: LOW = active, which matches your sniffer's RX). Frames are capped at 12 bytes including the CRC.

## Compared with your validated firmware

Source: github.com/firmware-garage/J1850VPW_Transceiver, classic ESP32 (`esp32dev`), library in `lib/J1850VPW ESP32 Interface GM Class 2 Serial`.

**Library.** It's the same VoodooMods commit vendored here (e9fe8eb). Every file except `j1850vpw.h` and `j1850vpw.cpp` matches byte for byte apart from line endings. Your one change was to move `PROPOGATION_DELAY` into the header behind `#ifndef`, set it to 18, and comment out the old line in the .cpp, where a `(25)` is left. You made no IRAM_ATTR changes, no pin-handling changes, and no changes to symbol timings, `RX_ARBITRATION_TOL` (10) or the CRC. `send()` still appends the CRC.

**Core split.** Your firmware creates no tasks and pins nothing. `setup()` and `loop()` run in Arduino's loopTask (core 1, priority 1). `loop()` calls `server.handleClient()`, then `vpw.send()` when the web page sets a flag, then drains `tryGetReceivedFrame()`. The Wi-Fi and TCP/IP stack run on core 0, where ESP-IDF puts them by default. That's where the "timing on one core, web page on the other" comes from. The page handlers themselves run on core 1, between sends.

- **RX ISR:** attached by `vpw.init()` from `setup()`, so it lands on core 1, the same core as the transmit loop. The ISR isn't in IRAM (it's in `.flash.text` in your classic ELF too).
- **During TX:** the library only detaches the RX interrupt. There's no watchdog change, no `noInterrupts()`, and no critical section.
- **Between web page and bus:** a `volatile bool` and a 64-byte array in the same task. There's no queue. The library's unlocked 10-frame store is the only RX buffer.
- **Idle wait:** `vpw.send()` is called with the default timeout of -1, which skips the wait-for-idle and transmits immediately, relying on arbitration alone.

**Pins and polarity.** RX is GPIO 25 and TX is GPIO 26. `setActiveLevel()` is never called, so both pins run the library default: LOW = active. RX gets INPUT_PULLUP. At boot, `Pin()` writes TX LOW (active) for a moment before `init()` writes it HIGH (passive). Before `init()`, TX floats as an input.

**What carried over to this port:**

- **18 us arbitration delay** (was 40), in the library header the way you did it. `platformio.ini` sets 18 explicitly as well. The built `J1850VPW::send` loads 18 for both `delayMicroseconds` calls (checked in the S3 ELF).
- **Polarity:** unchanged, because it already matched. LOW = active on both pins, RX pulled up, TX idle HIGH.
- **Bus work on core 1, everything else on core 0:** this already matched.
- **CRC:** unchanged. The library appends it, and the sketch passes payloads without it.

**Where the port deliberately still differs:**

- **The RX ISR runs on core 0 here, not core 1.** On your firmware it shares core 1 with the transmit loop, but it's detached during every send, so it never competed with a symbol. Here the GPIO interrupt service also serves the encoder. Putting it on core 1 would put encoder edges on the bit-banging core in the middle of symbols. The library's frame store is still filled and emptied on one core, as in yours.
- **There's a dedicated bus task at priority 5** instead of a loopTask at priority 1. Your loop also ran the web server between sends. Here nothing else on core 1 can run during a frame.
- **There's a 20 ms idle wait before each send,** instead of none. The trainer sends periodically, so waiting for 300 us of idle is better manners on a live bus. The wait is the library's own code path, so set `VPW_IDLE_WAIT_MS` to -1 if you want your old behavior.
- **No boot glitch:** patch 2 stops the momentary active pulse on TX at boot, and `setup()` sets TX passive before anything else runs.

**What's classic-only and doesn't apply to the S3:**

- **GPIO 25 and 26:** they're fine on the classic chip, but on the S3, 26 to 32 are wired to in-package flash and PSRAM. The S3 pins stay 4 (RX) and 5 (TX).
- **Register access:** the library uses only `digitalRead` and `digitalWrite`, never raw registers, so there's no GPIO_IN_REG or GPIO_IN1_REG issue in it. This sketch's own fast reads already pick GPIO_IN1_REG for pins 32 and up.
- **Wi-Fi and web page:** not part of the cluster trainer. With Wi-Fi gone, so is the risk of flash writes stalling the flash-resident RX ISR.

  ## What has been tested

Software, on this machine:

- `pio run -e s3_supermini` and `pio run -e s3_n16r8`: both SUCCESS against the real vendored library. Arduino-ESP32 core 3.3.12 / ESP-IDF 5.5.5, pioarduino platform 55.03.312. No warnings from `src/`. The remaining warnings come from the upstream library's volatile style and the LCD library's `B0000` constants.
- In the ELF: `encoderIsr` and `onVpwError` are in IRAM, and `J1850VPW::send` and `init` are the real library code.
- `./test/host/run.sh`: 412 checks, 0 failed. They cover CRC vectors (neutral 94, heartbeat B3, high beam 5B/9B), the 200,000-frame match against the library's `crc()`, frame lengths (6 and 7), headers that never change, speed table points with monotonic round trips, temp and fuel steps and limits, gear order and end stops, exact LCD row text and widths, and every UI state change, including the timeout and `millis()` rollover.

- `J1850VPW::send` in the S3 ELF loads 18 for both `delayMicroseconds(PROPOGATION_DELAY)` calls.
- Your repo, built in a scratch copy for `esp32dev` with `esp_netif.h` added: SUCCESS on Arduino core 2.0.17 (espressif32 6.13.0) and 3.3.12. Its `send()` also loads 18. The cloned repo and `../cluster_trainer` were not modified.

Not tested: anything on the board, the bus or the LCD. 18 us is validated on your classic board and transceiver, not yet on the S3.
