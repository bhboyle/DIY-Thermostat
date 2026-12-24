# Design Decisions

What was chosen and why, so the reasoning isn't lost. Details and part numbers live in [HARDWARE_SPECIFICATIONS.md](HARDWARE_SPECIFICATIONS.md). Add a line whenever something is decided, and move items out of "Still to decide" when they are settled. The KiCad schematic in `Schematic/DIY-Thermostat/` is the reference for connections and reference designators (U3, J5 and so on); the docs follow it.

## Still to decide

- **Paper-check J7 before ordering the PCB.** Print the layout at 1:1, hold the Waveshare board over it as it will sit (screen up, socket down) and confirm its 5V pin lands on the "5V" silkscreen label. Repeat with the real board before first power-up.
- **Confirm the clearance under the Waveshare board.** The tallest parts under it are now about 10.5 mm (C1/C4/C5). Measure the Waveshare socket height when the board arrives and choose the J7 header so the gap clears them.
- **Move the display driver from `ili9xxx` to `mipi_spi`.** ESPHome deprecates `ili9xxx` and will remove it in 2027.5. Do it once the board arrives, so colour inversion and rotation can be checked on the real screen.
- **PCB layout.** First pass done and DRC clean; still in development and untested.
- **Housing.** Captures the board with built-in standoffs and side hold-downs (no mounting holes on the PCB). Designed after the bench test.

## Decided

### System and wiring

| Decision | Why |
|---|---|
| Terminals: R, C, Y, O/B, G, W1 (AUX) | Standard heat pump thermostat wiring with propane backup (dual fuel). |
| Aux heat is called **W1 (AUX)**, not W2 | The existing ecobee has the propane furnace wire on W1. Matching the label avoids mix-ups when swapping thermostats. W2/AUX/E is only a naming convention; the wire goes to the furnace's W/W1 terminal either way. |
| O/B is one output with an O/B toggle in firmware, defaulting to **B** (energized in heat) | There is one reversing valve wire. The ecobee in this house is set to B, even though most York heat pumps use O, so the default follows the working ecobee. The toggle covers the other case without rewiring, and the setting survives reboots. |
| Connect by terminal name, not wire colour | This house's colours are non-standard: orange = Y1, blue = O/B. The full colour map is in HARDWARE_SPECIFICATIONS.md under "Existing wiring in this house". |
| Y and W1 are never on together | Dual-fuel interlock: running the furnace with the heat pump on causes very high refrigerant pressure. Enforced in firmware, including a final check just before Y turns on. |
| Compressor protection: 5-minute minimum off-time, and O/B changes stop the compressor first | Protects the compressor from short-cycling and the reversing valve from switching under pressure. |
| Relay outputs are not exposed to Home Assistant | So the safety logic cannot be bypassed from outside. |
| System always boots in OFF | A reboot never starts the equipment on its own. |

### Board and pins

| Decision | Why |
|---|---|
| Outputs on GPIO 17 (O/B), 18 (Y), 21 (G), 38 (W1) | The original pins (4, 9, 10, 11, 12) are used on this board by the display, SD card and audio, and are not on the header. These are free on header J8. |
| Screen turns off after 60 s and wakes on touch | Saves power and backlight life. |
| Optional VL53L4CX proximity sensor wakes the screen | The screen comes on as someone approaches. VL53L4CX instead of VL53L4CD because ESPHome supports it and it has a longer range. Optional: remove two lines in the YAML if it isn't fitted. |

### Relays and protection

| Decision | Why |
|---|---|
| Panasonic PhotoMOS: AQV252G for Y (U4) and O/B (U5), AQW212EH for G and W1 (U3) | Solid-state, silent, optically isolated, 60 V. Sized by what each wire drives: Y and O/B go to the outdoor unit's contactor and reversing valve coils (a few hundred mA plus inrush), so they get the 2.5 A parts. G and W1 are inputs on the furnace control board (well under 0.1 A), so they share the dual 0.5 A part. The first version had W1 on an AQV252G and O/B on the AQW212EH, which put the reversing valve coil at the small relay's limit. |
| Relays take R from before fuse F1 | F1 then protects only the electronics, so the 1 A fuse doesn't carry every coil current and blow on start-up surges. Control-wire shorts are caught by the furnace's own 3-5 A fuse, as with commercial thermostats. R and output traces sized for 3 A. |
| WAGO layout: J3 = R, C; J5 = O/B, Y; J6 = G, W1; J4 = spare | Power on its own block; outdoor-unit wires together; furnace wires together. Terminal names go on the silkscreen. |
| 330 Ω LED resistor per relay | About 6 mA LED current: reliably on, well within the GPIO limit. |
| 10 kΩ pull-down on each relay input, at the LED anode (relay side of the 330 Ω) | Keeps every relay off while the ESP32 boots, resets, is flashed or is disconnected. |
| SMBJ43CA TVS across each relay output and across the 24 VAC input (after F1) | Absorbs coil switch-off spikes and fast spikes on the supply line. The input TVS sits after F1 because TVS diodes usually fail short; F1 then opens instead of the furnace's fuse. |
| Fuse F1: Littelfuse 0466001.NR (1 A, very fast-acting, 1206) | Opens long before the furnace's fuse, so a thermostat fault can't take the furnace down. A resettable fuse (PTC) trips too slowly; a 5 × 20 mm glass fuse is too big. |
| No MOV (varistor) | A MOV sized for 24 VAC clamps around 90 V, above the 60 V rating of the relays and regulator. The furnace transformer already isolates the circuit from mains surges. |

### Power supply

| Decision | Why |
|---|---|
| 24 VAC → bridge → LM2596**HVS**-5.0 → 5 V into header VBUS | Rectified 24 VAC reaches about 40 V; the standard LM2596 is limited to 40 V, the HV version to about 57-60 V. |
| Full-bridge rectifier (D1, DF06S), not half-wave | Lower ripple, and the board is only updated over OTA once installed, so USB is never connected on the wall. Because GND is not C, never connect USB from an earthed computer while the board runs on 24 VAC from a furnace (or bench transformer) with a grounded secondary; see "USB and ground" in HARDWARE_SPECIFICATIONS.md. |
| Discrete regulator on the PCB, not a module | Full control of part ratings. Values from the LM2596 datasheet. |
| Input: 3 × 100 µF / 63 V SMD electrolytics (C1, C4, C5: EEE-FK1J101P) plus a 2.2 µF / 100 V ceramic (C3) at U2's VIN | Replaced one 680 µF can (18 × 20 mm), which wouldn't fit under the display. C3 handles the fast switching current, so the electrolytics only smooth the 120 Hz ripple, and 300 µF is plenty (worst-case input stays above about 25 V; U2 needs about 8 V). 63 V kept because the input can reach about 40-44 V; no 63 V part reaches 220-300 µF at 10 mm tall, hence three. 0.35 Ω each is fine on the input, and the ESR damps power-up ringing with C3. |
| Output: 2 × 220 µF / 16 V SMD electrolytics (C2, C6: EEE-FK1C221P, 8 × 6.2 mm) | Replaced one 10 × 12.5 mm can, for height. Aluminium electrolytic because the LM2596 needs some output ESR to stay stable, so not ceramic or polymer. Two in parallel give about 0.13 Ω (about 40 mV ripple) and 440 µF, inside the datasheet's 82-820 µF range. |
| Hand-solder footprints for the SMD cans (`libs/Mine/`) | KiCad's CP_Elec footprints with pads extended outward for an iron; inner pad gaps match the stock footprints. |
| L1 100 µH (Bourns SRP7050WA-101M) | From the datasheet's inductor chart at 40 V input and 1 A load. Larger than the common 33 µH, which cuts ripple to about a third so the 220 µF output capacitor runs cool. Shielded, metal-alloy core, 2 A saturation. |
| D3 60 V Schottky (B360-13-F) | Must withstand the full input voltage. The 1N5822/1N5824 in many LM2596 circuits are only 40 V/30 V parts. |
| Optional D8 (B360-13-F, not in the schematic yet) in the 5 V feed to VBUS | Allows plugging in USB with the 24 VAC supply connected, without back-feeding the computer. Costs about 0.4 V (VBUS ≈ 4.6 V); confirm on the bench. |

### Build and tools

| Decision | Why |
|---|---|
| Mixed build: 1206 passives, SMB/SMC diodes, TO-263 regulator, DIP relays | Compact board that can still be hand-soldered; relays can be socketed for bench testing. |
| WAGO 2060-1452 terminals for field wiring | Your choice for field wiring (push-in terminals). Four 2-pole blocks give 8 positions for 6 wires. |
| KiCad for schematic and PCB, files kept in this repo | Design files stay local and under version control. Custom symbols and footprints live in `Schematic/DIY-Thermostat/libs/`. |
| J7: male 2 × 16 header with a mirrored footprint (`PinHeader_2x16_P2.54mm_Vertical_Mirrored`) | The Waveshare board has a female socket on its back and mounts face-down onto this PCB. Seen from above, that puts its pin 1 (BAT) in the right column, the mirror image of KiCad's standard header, and a mirror can't be fixed by rotating. Pins are numbered odd/even across each row, as on the Waveshare header. Silkscreen marks "1 BAT" and "5V". |
| L1: custom footprint `L_Bourns_SRP7050WA_HandSolder` | No footprint exists from Bourns, SnapMagic or Ultra Librarian. Built from the datasheet's recommended layout (3.0 × 3.5 mm pads, 3.0 mm gap), with each pad extended 1 mm outward so the iron can reach the pad and the side terminal. |
| MIT License | |
