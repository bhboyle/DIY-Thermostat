# Design Decisions

What was chosen and why, so the reasoning isn't lost. Details and part numbers live in [HARDWARE_SPECIFICATIONS.md](HARDWARE_SPECIFICATIONS.md). Add a line whenever something is decided, and move items out of "Still to decide" when they are settled.

## Still to decide

- **Where the relays take R from: before or after fuse F1.** After F1, the fuse also protects shorted control wires, but the 1 A fuse carries every coil current at once and may blow on start-up surges. Before F1 (the leaning), F1 protects only the electronics, the furnace's own 3-5 A fuse protects the control wires as it does with any commercial thermostat, and the relay output traces must be sized for 3 A.
- **Which WAGO position gets which wire.** Suggested: J1 = R, C; J2 = Y, O/B; J3 = G, W1; J4 = two spares. Terminal names go on the silkscreen.
- **Move the display driver from `ili9xxx` to `mipi_spi`.** ESPHome deprecates `ili9xxx` and will remove it in 2027.5. Do it once the board arrives, so colour inversion and rotation can be checked on the real screen.
- **Housing and PCB layout.** On hold until the hardware arrives and has been tested on the bench.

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
| Panasonic PhotoMOS: AQV252G for Y and W1, AQW212EH for O/B and G | Solid-state, silent, optically isolated, 60 V. Y and W1 get the 2.5 A parts for contactor inrush; O/B and G get the dual 0.5 A part. |
| 330 Ω LED resistor per relay | About 6 mA LED current: reliably on, well within the GPIO limit. |
| 10 kΩ pull-down on each relay input | Keeps every relay off while the ESP32 boots, resets, is flashed or is disconnected. Place it near the relay. |
| SMBJ43CA TVS across each relay output and across the 24 VAC input | Absorbs coil switch-off spikes and fast spikes on the supply line. |
| Fuse F1: Littelfuse 0466001.NR (1 A, very fast-acting, 1206) | Opens long before the furnace's fuse, so a thermostat fault can't take the furnace down. A resettable fuse (PTC) trips too slowly; a 5 × 20 mm glass fuse is too big. |
| No MOV (varistor) | A MOV sized for 24 VAC clamps around 90 V, above the 60 V rating of the relays and regulator. The furnace transformer already isolates the circuit from mains surges. |

### Power supply

| Decision | Why |
|---|---|
| 24 VAC → bridge → LM2596**HVS**-5.0 → 5 V into header VBUS | Rectified 24 VAC reaches about 40 V; the standard LM2596 is limited to 40 V, the HV version to about 57-60 V. |
| Discrete regulator on the PCB, not a module | Full control of part ratings. Values from the LM2596 datasheet. |
| C_in 680 µF / 63 V (ELXZ630ELL681MM20S) | Datasheet value. Doubles as the rectifier smoothing capacitor. 63 V because an unloaded transformer can push the input to about 40 V. It's tall; the housing will allow for it. |
| C_out 220 µF / 16 V low-ESR electrolytic (EGXL160ELL221MJC5S) | Datasheet value. The regulator needs some ESR to stay stable, so not ceramic or polymer. 400 mA ripple rating, 0.17 Ω. |
| L1 100 µH (Bourns SRP7050WA-101M) | From the datasheet's inductor chart at 40 V input and 1 A load. Larger than the common 33 µH, which cuts ripple to about a third so the 220 µF output capacitor runs cool. Shielded, metal-alloy core, 2 A saturation. |
| D1 60 V Schottky (B360-13-F) | Must withstand the full input voltage. The 1N5822/1N5824 in many LM2596 circuits are only 40 V/30 V parts. |
| Optional D2 (B360-13-F) in the 5 V feed to VBUS | Allows plugging in USB with the 24 VAC supply connected, without back-feeding the computer. Costs about 0.4 V (VBUS ≈ 4.6 V); confirm on the bench. |

### Build and tools

| Decision | Why |
|---|---|
| Mixed build: 1206 passives, SMB/SMC diodes, TO-263 regulator, DIP relays | Compact board that can still be hand-soldered; relays can be socketed for bench testing. |
| WAGO 2060-1452 terminals for field wiring | Your choice for field wiring (push-in terminals). Four 2-pole blocks give 8 positions for 6 wires. |
| KiCad for schematic and PCB, files kept in this repo | Design files stay local and under version control. |
| MIT License | |
