# J1850VPW Transceiver with ESP32 Driver

This firmware drives a GM Class 2 (J1850 VPW) instrument cluster's fuel, speed, coolant temperature and PRNDL gauges from one rotary encoder. A 20x4 LCD on an I2C backpack at 0x27 shows each gauge's frame exactly as it went out on the bus. This project is useful for integration into ATech's 822FJ Instrument Panel Trainer, or for use as a stand-alone testing and calibration rig for 1999-2006 GM instrument cluster repairs (ie. the XC5/X15/X25 to X27 stepper motor replacement or VFD repair)

**Status:** Bench tests pass.  Test on 822FJ passed.  Waveform transition from active to passive is sufficiently square on unloaded and loaded bus.  Further circuit optimization is possible, see Transceiver Schematic and Bench Checks below.

## Prototype images

Prototype connected to DLC (12v pin 16, GND pin 4, J1850VPW pin 2).  LCD showing four data fields (Fuel level, Vehicle speed, Coolant temperature, PRNDL).  Header (Priority, destination, source), data, CRC:

<img src="images/Transceiver on perfboard.jpg" alt="Transceiver on perfboard" width="500">

Installed on the ATech 822FJ trainer, driving fuel level to 3/4, speed to 50mph, coolant temp to 190 and PRNDL to Drive:

<img src="images/Transceiver controlling IC.jpg" alt="Transceiver controlling gauges" width="500">

## Block Diagram

<img src="images/image_d01b4da9.jpg" alt="Block Diagram" width="500">

## Transceiver Schematic 

Current validated schematic:

<img src="images/image_c8e76138.jpg" alt="Updated transceiver schematic" width="500">

Old schematic without 2.2kΩ pulldown resistor:

<img src="images/transceiver schematic.png" alt="Schematic" width="500">

Optimized schematic.  Untested, but should work fine with fewer components:

<img src="images/image_57af0120.jpg" alt="Optimized schematic" width="500">

## How it is built

It uses both cores: one core does the VPW timing, the other does everything else.

- **Core 1, "vpw" task (priority 5):** scheduler, ramps and the library's bit-banged `send()`. Nothing else runs on this core, and no GPIO interrupt lands here, so only the FreeRTOS tick can interrupt a symbol.
- **Core 0, "ui" task:** encoder, button, LCD, serial console and received frames. It also owns the one shared GPIO interrupt service, which handles the encoder edges and the library's RX edges.
- The two tasks only share one struct, under one spinlock, and only to copy a few bytes. The bus core never touches Serial, I2C or the LCD.

**Why all GPIO interrupts end up on core 0:** Arduino installs a single GPIO interrupt service on whichever core calls `attachInterrupt()` first. The UI task does that first on core 0. ESP-IDF's `gpio_intr_enable()` and `gpio_isr_handler_add()` always enable on the service's core (checked in ESP-IDF 5.5.1's `gpio.c`; this build uses 5.5.5). So the detach and re-attach that `send()` does on core 1 every frame doesn't move the RX interrupt. The `stat` command prints which core the ISR actually ran on.

## Board and pins

Default env `s3_supermini` targets an ESP32-S3 Super Mini (ESP32-S3FH4R2). Env `s3_n16r8` targets a DevKitC-1 N16R8. Both use the same pins, all from GPIO 1-13, which both boards bring out. **Check them against your board's silkscreen.**

| Signal | GPIO | Note |
|---|---|---|
| VPW RX (from transceiver) | 4 | library sets INPUT_PULLUP |
| VPW TX (to transceiver) | 5 | held passive (HIGH) from the first line of `setup()` |
| Encoder A / B | 6 / 7 | internal pull-ups |
| Encoder push button | 10 | to GND, internal pull-up |
| LCD SDA / SCL | 8 / 9 | also the S3 Arduino defaults |

Pins it avoids: 0, 3, 45 and 46 (strapping), 19 and 20 (USB), 26-37 (flash and PSRAM), 43 and 44 (UART0), and 48 (RGB LED). A `static_assert` refuses those pins if you remap.

**The S3 is not 5 V tolerant.** Most PCF8574 backpacks pull SDA and SCL up to their own VCC. Either power the backpack from 3.3 V (contrast may need a tweak), or use a level shifter or remove the backpack's pull-ups.  Backpack powered from 5v, using level shifter.

Serial is the USB-C port (native USB CDC) at 115200. On the N16R8 board, use the port marked USB.

## Screen and controls

Each row is a marker column followed by the frame actually sent, CRC included, in uppercase hex with leading zeros:

```
 col 0   1-6       7   8 ...     space  CRC
  ' '    A88310          127A       B5        fuel   (15 columns)
  ' '    882911        020000       3B        speed  (17 columns)
  ' '    684910          104E       B5        temp   (100 F)
  ' '    68EA10          0A01       AE        PRNDL  (P)
```

The first group is priority, destination and source. Everything after the first space is data (message byte and value). The last group is the CRC. On the case, the priority/destination/source labels go under columns 1-6. Until a channel's first frame goes out, its row shows the frame about to be sent.

One encoder runs everything:

| State | Marker | Turn | Press |
|---|---|---|---|
| Passive | none | ignored | go to Select |
| Select | `>` blinking (400 ms) on one row | move between rows (wraps) | go to Edit |
| Edit | solid filled arrow on that row | change that row's value | back to Select |

After 10 seconds without a turn or press in Select or Edit, it goes back to Passive and the markers disappear. Change `idleTimeoutMs` in `UI_CFG`. The selected row is remembered for next time.

**What one click does in Edit.** Clockwise goes up. A "fast" click means one less than 40 ms after the last, or several in one pass.

| Row | Slow click | Fast click | Range | On the wire |
|---|---|---|---|---|
| Fuel | 2 raw counts | 8 | 0x00 (E) to 0xE2 (F) | raw byte. Only the five marks are known, so it steps raw |
| Speed | 1 mph | 5 mph | 0 to 120 mph | piecewise-linear through lookup table, so 25/45/65/85/100/120 come out exact. The 0 mph = 0x0000 point is assumed, not measured |
| Temp | 2 F | 10 F | 100 to 260 F | raw = degC + 40 (140 F = 0x64) |
| PRNDL | one gear | one gear | P R N D D3 D2 D1, stops at both ends | 01 02 03 09 08 07 06 |

Fuel and speed glide to a new value over 2 seconds, starting from the value last sent, so the needle never jumps. Temperature and gear follow the knob immediately. Turning only ever changes the value bytes. Header and message bytes are fixed.

## Bus schedule (unchanged from the classic build)

- **Repeat rates:** fuel, temp and PRNDL every 500 ms, speed every 200 ms. A channel that's ramping sends every 100 ms.
- **Heartbeat:** `E8 FF 10 03` (CRC B3) every second.
- **Spacing and order:** at least 10 ms between any two of our frames and 50 ms between repeats of the same frame. The most overdue frame goes first, and one frame goes per pass.
- **On a busy bus or lost arbitration:** retry after 15 ms.

## Serial console

- `stat`: each channel's knob value, target, raw value sent, last frame and ramp state. Also TX ok/busy/lost-arbitration/other counts, RX frame and error counts, and which core the GPIO ISR ran on.
- `hb on` / `hb off`: turn the heartbeat on or off.
- `beam on` / `beam off`: send one high-beam frame.
- `tx <hex>`: send one raw frame. Don't include the CRC, the library adds it. At least 2 and at most 11 bytes.
- `rx on` / `rx off`: print received frames.



## Bench checks, in order

1. ~~**Boot without the bus connected.** The serial log shows `VPW arbitration check delay 18 us`, `CRC self-test PASS`, `LCD at 0x27` and `bus task on core 1, UI on core 0`. The LCD shows four rows of hex. If the LCD isn't found, the log lists the addresses that did answer.~~
2. ~~**Knob and states.** Press once: a blinking `>` appears. Turn: it moves between rows. Press again: it changes to the solid arrow and turning changes the hex. Press: back to blinking. Wait 10 s: markers disappear. Then type `stat` and look for `GPIO ISR core=0`.~~
3. ~~**Idle TX level.** With the transceiver connected but the cluster unplugged, the TX pin should sit HIGH. Put the scope on the bus while the board resets: there should be no active pulse during boot.~~
4. ~~**Symbol timing.** Scope the bus while `hb on`. Short symbols should be 64 us (+/- about 15 is fine for receivers), long symbols 128 us, SOF 200 us, EOF 280 us or more. Do it again while spinning the knob and while `rx on` floods the console: the widths should not change.~~
5. ~~**Arbitration delay (18 us).** With only the trainer on the bus, `stat` should show `arbLost` staying at 0. If it climbs on the S3 alone, the S3's `digitalRead` path or the 3.3 V RX level is behaving differently from the classic board. Scope TX against RX at a passive edge before you raise it. ** arbLost counts up >10%, >70% when oscilloscope leads are on.  Likely caused by lack of pulldown when transitioning to passive when not connected to vehicle bus.  See 8 below.~~
6. ~~**Round trip.** Run the sniffer (or `rx on` on a second board) and check that each frame matches its LCD row byte for byte, CRC included.~~
7. ~~**Cluster.** Sweep each gauge through its full range, then compare 25/45/65/85/100/120 mph and 140 F against the bench table.~~
8. ~~Waveform shows rounding off on transition from active to passive.  This is likely causing arbitration loss to increment when bus is not loaded.  Recommend adding 2.2kΩ pull down on bus at transceiver.  If active voltage drops below 7V, raise to 3.3kΩ. If rounding still occurs, lower to 1kΩ.~~
9. Prototype passes all tests. Transceiver can be optimized by eliminating R11 and change R5 to 1.8kΩ and R7 to 390Ω. Not implemented, I'll leave the bodge in place!

## Build

```
pio run                 # Super Mini
pio run -e s3_n16r8     # DevKitC-1 N16R8
pio run -t upload       # flash (hold BOOT while plugging in if the port won't appear)
./test/host/run.sh      # host tests, no board needed
```

# Acknowledgments
Firmware design, code review and documentation were developed with Maya, an AI agent by Sesame.
