# DIY Thermostat - Hardware Specifications

This is the single reference for pin assignments, wiring and parts. Other documents link here instead of repeating it.

## System Overview

| Item | Part |
|------|------|
| Controller | Waveshare ESP32-S3-Touch-LCD-3.5 (display, touch and I/O on one board) |
| HVAC equipment | Lennox furnace (propane) with York heat pump: a "dual fuel" system |
| Switching | Panasonic PhotoMOS solid-state relays (AQV252G, AQW212EH) |
| Room sensor | BME280 (temperature, humidity, pressure) on I2C |
| Proximity sensor (optional) | ST VL53L4CX time-of-flight sensor on I2C: wakes the screen when someone approaches |
| Power | 24 VAC from the furnace transformer → bridge rectifier → LM2596HVS-5.0 buck converter (5 V) |
| Protection | 1 A very fast-acting fuse in R; SMBJ43CA bidirectional TVS diodes across the 24 VAC input and each relay output |

---

## How a Heat Pump Thermostat Works

A thermostat does not switch heavy loads. It connects the furnace's 24 VAC **R** wire to individual control wires; the furnace and outdoor unit then switch their own motors and contactors. Each control wire is a relay or contactor coil drawing well under 1 A.

| Terminal | Name | What it does |
|----------|------|--------------|
| **R** | 24 VAC hot | Supply from the furnace transformer. Common side of every relay output. |
| **C** | 24 VAC common | Return side of the transformer. Needed to power the thermostat. |
| **Y** | Compressor call | Starts the heat pump compressor (outdoor unit). Used in both heating and cooling. |
| **O/B** | Reversing valve | Selects heat or cool for the heat pump. **O** = energized in cooling (Lennox, York, Carrier, Trane and most brands). **B** = energized in heating (Rheem/Ruud and some others). |
| **G** | Fan | Runs the indoor blower. |
| **W1 (AUX)** | Auxiliary heat | Calls the propane furnace. Heat pump thermostats often label this W2, AUX or E; this house's ecobee has it on W1, so this design uses W1 to match the existing wire. It goes to the furnace's W/W1 terminal. |

**O versus B is a setting, not a separate output.** There is one reversing valve wire, and the firmware has an O/B toggle to match the equipment. Most York heat pumps use **O**, but the ecobee in this house is set to **B (energized on heat)**, so the firmware defaults to **B**. If heating and cooling ever come out swapped, flip the toggle.

### Existing wiring in this house (confirmed 2026-12-21)

Taken from the ecobee wall plate and the furnace control board. **The colours are not the standard ones** (orange is normally O/B and blue is often C), so connect by terminal name, not by colour.

| Wire colour | ecobee terminal | Furnace end | This thermostat |
|---|---|---|---|
| Red | Rc | R | **R** |
| Grey | C | C | **C** |
| Orange | Y1 | Y1 | **Y** |
| Green | G/PEK | G | **G** |
| White | W1 | W1 | **W1 (AUX)** |
| Blue | OB | Spliced through to the outdoor unit (not on the furnace board) | **O/B** |

Not used at the ecobee: Rh, Y2, W2, ACC. The red and grey wires' furnace terminals are assumed to be R and C; check them before install. Photograph the wiring before swapping thermostats.

**Dual-fuel interlock:** the compressor (Y) and the propane furnace (W1) must never run at the same time. Running the furnace with the heat pump on puts the heat pump coil downstream of the furnace and causes very high refrigerant pressure.

---

## ESP32-S3-Touch-LCD-3.5 Board

Source: Waveshare's ESP32-S3-Touch-LCD-3.5 schematic and demo code.

| Item | Detail |
|------|--------|
| MCU | ESP32-S3R8, dual-core 240 MHz, Wi-Fi + BLE |
| Flash | 16 MB (W25Q128) |
| PSRAM | 8 MB **octal** (this uses GPIO33-37) |
| Display | 3.5" 320 × 480 IPS, **ST7796** controller, SPI |
| Touch | **FT6336** capacitive, I2C address 0x38 |
| I/O expander | TCA9554 at 0x20: LCD reset, touch interrupt, SD chip-select, and others |
| Other on-board I2C | AXP2101 power manager (0x34), PCF85063 RTC (0x51), QMI8658 IMU (0x6B), ES8311 audio codec (0x18) |
| Power input | USB-C, or 5 V into the header **VBUS** pin (J8 pin 2); 3.7 V Li-ion battery connector |

### GPIOs already used on the board (do not use)

| GPIO | Used by |
|------|---------|
| 0 | BOOT button / strapping pin (also on header) |
| 1, 2, 3, 5 | LCD SPI: MOSI, MISO, DC, SCLK |
| 4 | LCD (QSPI data 3), not on header |
| 6 | LCD backlight |
| 7, 8 | Shared I2C bus: SCL, SDA (touch, RTC, IMU, power manager, codec, expander) |
| 9, 10, 11 | microSD card (also on header as MISO/MOSI/SCLK) |
| 12, 13, 14, 15, 16 | ES8311 audio codec (I2S) |
| 19, 20 | USB D− / D+ |
| 26-32 | SPI flash (internal) |
| 33-37 | Octal PSRAM (internal) |
| 43, 44 | UART0 TX/RX (on header, used for serial logging) |
| 45, 46 | Strapping pins: avoid |

GPIOs 22-25 do not exist on the ESP32-S3.

### Header J8 (2 × 16, 2.54 mm)

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | VBAT | 2 | **VBUS (5 V in)** |
| 3 | GND | 4 | GND |
| 5 | **IO21 → G (fan)** | 6 | USB_N |
| 7 | **IO38 → W1 (AUX heat)** | 8 | USB_P |
| 9 | **IO39 (spare)** | 10 | ESP_SCLK (IO11) |
| 11 | IO40 | 12 | ESP_MOSI (IO10) |
| 13 | IO41 | 14 | ESP_MISO (IO9) |
| 15 | IO42 | 16 | **IO17 → O/B (reversing valve)** |
| 17 | IO45 (strapping) | 18 | **IO18 → Y (compressor)** |
| 19 | IO46 (strapping) | 20 | IO0 (BOOT) |
| 21 | IO47 | 22 | ESP_EN (RST) |
| 23 | IO48 | 24 | PWRON |
| 25 | ESP_TXD (IO43) | 26 | **ESP_SCL (IO7) → BME280, VL53L4CX** |
| 27 | ESP_RXD (IO44) | 28 | **ESP_SDA (IO8) → BME280, VL53L4CX** |
| 29 | GND | 30 | GND |
| 31 | VCC3V3 | 32 | VCC3V3 |

IO17, 18, 21 and 38-48 are shared with the camera connector. **Leave the camera connector empty.**

Source: Waveshare's header pinout image, saved as `Images/ESP32-S3-Touch-LCD-3.5-HEADER.PINOUT.jpg` (identical for the 3.5 and 3.5B boards). The image labels pins 10, 12 and 14 as plain GPIO 11, 10 and 9, but on this board they also connect to the SD card slot, so leave them unused.

---

## Pin Assignments

| GPIO | Header pin | Terminal | Function | Relay |
|------|-----------|----------|----------|-------|
| 17 | J8-16 | **O/B** | Reversing valve (heat/cool select, O/B setting in firmware) | U5: AQV252G |
| 18 | J8-18 | **Y** | Compressor call | U4: AQV252G |
| 21 | J8-5 | **G** | Indoor blower | U3: AQW212EH ch 1 |
| 38 | J8-7 | **W1 (AUX)** | Auxiliary heat (propane furnace) | U3: AQW212EH ch 2 |
| 39 | J8-9 | n/a | Spare / reserved (e.g. second-stage compressor or humidifier) | n/a |
| 40, 41, 42, 47, 48 | J8 | n/a | Further spares | n/a |

### Output states by mode

"ON" means the relay is closed (R connected to that terminal).

| Mode | Y | O/B (O wiring) | O/B (B wiring) | G | W1 |
|------|---|----------------|----------------|---|----|
| OFF | off | off | off | off | off |
| HEAT (heat pump) | ON | off | ON | ON | off |
| COOL | ON | ON | off | ON | off |
| AUX HEAT (propane) | off | off | off | off | ON |
| FAN | off | off | off | ON | off |

In AUX HEAT, G stays off because a gas or propane furnace runs its own blower, with a delay, once the heat exchanger is warm. Turning on G at the same time would blow cold air first.

---

## Relays (Panasonic PhotoMOS)

PhotoMOS relays are optically isolated MOSFET switches. The input is an **LED**, not a logic input with a voltage range. It needs a series resistor to set the current. The output switches AC or DC.

Check every value below against the Panasonic datasheet for the exact part suffix you bought.

| | AQV252G | AQW212EH |
|---|---------|----------|
| Channels | 1 (1 Form A) | 2 (2 Form A) |
| Load voltage | 60 V peak (AC/DC) | 60 V peak (AC/DC) |
| Load current | about 2.5 A | about 0.5 A per channel |
| Input | LED, about 1.3 V forward | LED, about 1.3 V forward |
| Used for | Y (U4) and O/B (U5): the outdoor unit's contactor and reversing valve coils, which draw a few hundred mA plus a larger inrush | G and W1 (U3): inputs on the furnace control board, well under 0.1 A |

24 VAC is 34 V peak; at a 28 VAC high line it is about 40 V peak. That is inside the 60 V rating.

### Input circuit (each channel)

```
GPIO ──[ 330 Ω ]──┬──► LED anode
                  │    LED cathode ── GND
                [10 kΩ]
                  │
                 GND          (pull-down: keeps the relay off while the ESP32 boots)
```

The pull-down sits on the relay side of the 330 Ω resistor, right at the LED anode. It takes only about 0.13 mA from the LED current, and it holds the LED off even if the trace from the ESP32 picks up noise.

330 Ω gives about 6 mA ((3.3 V − 1.3 V) / 330 Ω), comfortably above the relay's turn-on current and well within the GPIO limit. Do not put a capacitor on the LED input; it only slows switching.

### Output circuit (each channel)

```
R (24 VAC) ──┬── relay output ──┬── Y / O/B / G / W1 terminal
             └──── SMBJ43CA ────┘
```

The relays take R from the terminal side of fuse F1, before the fuse. F1 protects only the electronics; a short on a control wire is caught by the furnace's own 3-5 A fuse, as with any commercial thermostat. Size the R and relay output traces for 3 A.

The SMBJ43CA (43 V stand-off, bidirectional) sits across the relay output and absorbs the voltage spike when a coil switches off. Its clamping voltage at high surge current (about 69 V) is above the 60 V relay rating, so it handles normal coil kickback but not a large external surge. Either choose a TVS with a lower clamping voltage or add an RC snubber if that becomes a concern.

---

## Power

The furnace supplies **24 VAC**. The buck converter needs DC.

```
R ──[ F1: 0466001.NR, 1 A ]──┬──► bridge rectifier ──► C1/C4/C5 3 × 100 µF / 63 V + C3 2.2 µF ──► U2 LM2596HVS-5.0 ──► C2/C6 2 × 220 µF / 16 V ──► 5 V ──► J8 pin 2 (VBUS)
                             │                                                                          GND ─► J8 pin 3/4
                         SMBJ43CA
                             │
C ───────────────────────────┴──►
```

### Input protection
- **Fuse F1: Littelfuse 0466001.NR** (1206 size, 1 A, very fast-acting, 63 V). If the board shorts, F1 opens within milliseconds, long before the furnace control board's own 3-5 A fuse reacts, so a fault in the thermostat cannot take the furnace down. 1 A rather than 0.5 A gives margin for the inrush current of the 300 µF of input capacitors at power-up. Confirm on the bench that it survives repeated power-ups. It is soldered in, so it must be replaced after it blows.
- **D2, SMBJ43CA across R and C** (after the fuse, before the rectifier) absorbs fast spikes on the 24 VAC line. It must be after F1: TVS diodes usually fail short, and F1 then opens instead of the furnace's fuse.
- **The input capacitors** (C1/C4/C5 and C3) soak up short spikes before they reach the LM2596.
- **No varistor (MOV):** one sized for 24 VAC clamps at about 90 V, above the 60 V limit of the LM2596HVS and the PhotoMOS relays. The furnace transformer already isolates the circuit from mains surges.

### Regulator components

The values follow the typical application circuit in the LM2596 datasheet for the fixed 5 V version. If you use a ready-made LM2596HVS module, it already has these parts on board; check that its capacitors are rated for at least 63 V (some cheap "HV" modules use 35 V or 50 V parts).

| Part | Value | Notes |
|------|-------|-------|
| C1, C4, C5 | 3 × 100 µF, 63 V SMD electrolytic: **Panasonic EEE-FK1J101P** (FK series; 10 × 10.2 mm, 105 °C; 300 mA ripple at 120 Hz, 0.35 Ω max at 100 kHz) | Rectifier smoothing (bulk), 300 µF total. 63 V because an unloaded 24 VAC transformer can measure 28-30 VAC, which rectifies to about 40 V peak; 50 V parts would run at 80-90 % of their rating. Three low-profile cans replace one 680 µF can (18 × 20 mm) so everything fits under the display. Their moderate ESR also damps ringing between C3 and the supply wiring at power-up. Footprint `mine:CP_Elec_10x10.5_Handsolder` (pads extended for an iron). |
| C3 | 2.2 µF, **100 V**, X7R ceramic, 1206 | High-frequency input capacitor, right at U2's VIN pin, with a short ground path to U2's tab. Takes the regulator's 150 kHz current pulses so the electrolytics only do bulk smoothing. 100 V because ceramics lose much of their capacitance under DC bias; it still gives about 1 µF at 35 V. |
| C2, C6 | 2 × 220 µF, 16 V SMD electrolytic: **Panasonic EEE-FK1C221P** (FK series; 8 × 6.2 mm, 105 °C; 300 mA ripple at 100 kHz, 0.26 Ω max) | Output capacitors, 440 µF total (within the datasheet's 82-820 µF range). The regulator's control loop depends on the output capacitor's ESR, so use aluminium electrolytics, not ceramic or polymer. Two in parallel halve the ESR (about 0.13 Ω). Footprint `mine:CP_Elec_8x6.2_HandSolder`. |
| L1 | 100 µH, saturation current ≥ 1.5 A, low DC resistance: **Bourns SRP7050WA-101M** (shielded, metal-alloy core; 2 A saturation, 0.357 Ω max) | From the datasheet's 5 V inductor selection chart at 40 V maximum input and 1 A load. The larger inductance keeps ripple current low at the high input voltage, so the output capacitors run well within their rating. |
| D3 | Schottky, 60 V, ≥ 3 A: **Diodes Inc B360-13-F** (SMC) | Must withstand the full input voltage. The 1N5822/1N5824 shown in many LM2596 circuits are only 40 V/30 V parts and are not suitable here. |

Ripple checks (estimates; confirm with a scope on the bench):
- **Input:** at roughly 0.1 A drawn from the rectified supply (400 mA at 5 V, converted down), 300 µF ripples by about 0.1 A ÷ (120 Hz × 300 µF) ≈ 2.8 V. Even at low line (about 29 V peak) and a 0.5 A load, the input stays above about 25 V, far above the 8 V or so the regulator needs.
- **Output:** with 100 µH at 40 V input and 150 kHz, inductor ripple is about 0.3 A peak-to-peak. The output capacitors share about 0.1 A RMS (each rated 300 mA), and the 5 V rail ripples by about 0.3 A × 0.13 Ω ≈ 0.04 V peak-to-peak.
- **Height:** the tallest power part is now about 10.5 mm (C1/C4/C5), to fit the roughly 11 mm gap under the Waveshare board with a standard header. Confirm the socket height when the board arrives.

### Notes

- Rectified 24-28 VAC is about 33-40 V DC. The **LM2596HVS** (high-voltage version) accepts up to 60 V input. The standard LM2596 is limited to 40 V and is not suitable.
- The **C wire** must be present at the thermostat location to power it.
- **Do not plug in USB-C to a computer while the 5 V supply is connected to VBUS.** Both feed the same VBUS net and would back-feed the computer's USB port. Disconnect the 5 V supply when flashing, or add a Schottky diode (D8, B360-13-F; not in the schematic yet) in series with the 5 V feed. D8 drops about 0.4 V, so VBUS sees about 4.6 V, which the board accepts.

### USB and ground (important once installed)

The bridge rectifier means the board's GND is **not** the same as C. Many furnaces tie C to chassis ground. If C is grounded and a USB cable connects the board to an earthed computer (a desktop PC) while it runs from 24 VAC, one bridge diode is bypassed and the transformer is shorted every other half-cycle; F1 should blow. When installed, use a laptop on battery or a USB isolator. On the bench this only matters if the bench transformer's secondary is grounded. A half-wave rectifier (GND = C) would avoid it; see DESIGN_DECISIONS.md.

### Power budget (5 V)

| Load | Typical current |
|------|-----------------|
| ESP32-S3 with Wi-Fi | 100-250 mA (peaks during transmit) |
| LCD and backlight | 50-100 mA |
| Relay LEDs (4 × 6 mA, from 3.3 V) | 24 mA |
| BME280, touch | < 5 mA |
| **Total** | **≈ 400 mA**, well within the LM2596's 3 A |

---

## BME280 Sensor

| BME280 | Board |
|--------|-------|
| VCC | J8 pin 31 (3.3 V) |
| GND | J8 pin 29 |
| SCL | J8 pin 26 (IO7) |
| SDA | J8 pin 28 (IO8) |
| SDO | GND → address 0x76 (3.3 V → 0x77) |
| CSB | 3.3 V (selects I2C; many breakout boards do this already) |

The board already has I2C pull-ups. Mount the BME280 away from the board and the buck converter, with ventilation; otherwise it will read several degrees high.

---

## VL53L4CX Proximity Sensor (optional)

Turns the backlight on when someone comes within about 1 m of the thermostat. Without it, the screen wakes on touch and turns off after 60 s idle.

| VL53L4CX breakout | Board |
|-------------------|-------|
| VIN | J8 pin 32 (3.3 V) |
| GND | J8 pin 30 |
| SCL | J8 pin 26 (IO7), shared with the BME280 |
| SDA | J8 pin 28 (IO8), shared with the BME280 |
| XSHUT, GPIO1 | Leave unconnected (not used) |

- **I2C address 0x29.** This doesn't clash with anything on the board. Only one VL53-series sensor can be on the bus unless each gets a separate shutdown pin.
- **Buy the VL53L4CX, not the VL53L4CD.** ESPHome has a built-in `vl53l4cx` component but none for the VL53L4CD.
- **Bus speed:** enabling the sensor raises the I2C bus to 400 kHz. Every device on this bus is rated for 400 kHz.
- **Mounting:** the sensor looks straight out through a narrow cone (about 18°). In an enclosure it needs a small opening or an IR-transparent window directly over it. A cover window reflects some light back into the sensor ("crosstalk"), which can cause false close readings, so keep the window thin and as close to the sensor as possible.
- **Firmware:** `proximity_wake.yaml`, included from the main YAML under `packages:`. The wake distance is `wake_distance_m` (default 1.0 m).

---

## Bill of Materials

| Qty | Part | Purpose | Notes |
|-----|------|---------|-------|
| 1 | Waveshare ESP32-S3-Touch-LCD-3.5 | Controller and display | |
| 2 | Panasonic AQV252G | U4: Y, U5: O/B | DIP-6 through-hole; socket for bench testing |
| 1 | Panasonic AQW212EH | U3: G (ch 1) and W1 (ch 2) | DIP-8 through-hole; two channels |
| 1 | BME280 breakout | J1: room temperature, humidity | I2C. Match J1's pin order to the breakout you buy |
| 1 | VL53L4CX breakout (optional) | J2: wake screen on approach | I2C, 0x29. Not the VL53L4CD |
| 5 | Littelfuse SMBJ43CA | D2: across the 24 VAC input; D4-D7: across each relay output | SMB (DO-214AA) |
| 1 | Littelfuse 0466001.NR | F1: input fuse (1 A, very fast-acting, 63 V) | 1206 SMD |
| 4 | Yageo RC1206FR-07330RL (330 Ω) | R3, R5, R7, R8: relay LED current | 1206, 1 %, 1/4 W; any equivalent is fine |
| 4 | Yageo RC1206FR-0710KL (10 kΩ) | R4, R6, R9, R10: pull-downs on relay inputs | 1206, 1 %; any equivalent is fine |
| 1 | onsemi DF06S | D1: bridge rectifier, 24 VAC → DC | 600 V, 1.5 A, 4-SDIP SMD. The Diodes Inc DF06S is 1 A with a different footprint; check the maker |
| 3 | Panasonic EEE-FK1J101P (100 µF, 63 V) | C1, C4, C5: rectifier smoothing | SMD can, 10 × 10.2 mm |
| 1 | 2.2 µF, 100 V, X7R, 1206 ceramic | C3: regulator input, at U2's VIN pin | Any maker; must be 100 V |
| 2 | Panasonic EEE-FK1C221P (220 µF, 16 V) | C2, C6: regulator output | SMD can, 8 × 6.2 mm |
| 1 | UMW LM2596HVS-5.0 | U2: 5 V buck regulator | TO-263-5. Must be the HV version (TI makes only the 40 V LM2596). A module already includes its own capacitors, inductor and diode |
| 1 | Bourns SRP7050WA-101M (100 µH) | L1: regulator inductor | Shielded, 2 A saturation, 0.357 Ω max; discrete build only |
| 1 | Diodes Inc B360-13-F (60 V, 3 A Schottky) | D3: regulator catch diode | SMC; discrete build only |
| 1 | Diodes Inc B360-13-F (optional) | D8: USB back-feed protection in the 5 V feed to VBUS (not in the schematic) | Lets USB be plugged in with the 24 VAC supply connected |
| 4 | WAGO 2060-1452 | J3: R, C; J5: O/B, Y; J6: G, W1; J4: spare | PCB terminal blocks |
| 1 | 2 × 16 male pin header, 2.54 mm | J7: mates with the female socket J8 on the back of the Waveshare board | Uses a mirrored footprint (pin 1 in the right column seen from above); see DESIGN_DECISIONS.md |
| - | Breadboard, jumper wires | Prototyping | |

---

## Datasheets

- [Waveshare ESP32-S3-Touch-LCD-3.5 wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-3.5) (includes the schematic and demo code)
- [ESP32-S3 datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- Panasonic PhotoMOS AQV252G and AQW212EH: search the part number on [industry.panasonic.com](https://industry.panasonic.com)
- [ST VL53L4CX](https://www.st.com/en/imaging-and-photonics-solutions/vl53l4cx.html)
- [Bosch BME280](https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280/)
- [TI LM2596](https://www.ti.com/product/LM2596)
- Littelfuse 0466001.NR fuse: search the part number on [littelfuse.com](https://www.littelfuse.com)
- SMBJ43CA: made by several manufacturers (e.g. Littelfuse, Vishay); use the datasheet for the brand you bought
