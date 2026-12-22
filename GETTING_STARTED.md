# Getting Started - Bench Test

This guide takes the board from unboxing to a verified bench test of all five modes. Pin numbers, wiring diagrams and part values are in [HARDWARE_SPECIFICATIONS.md](HARDWARE_SPECIFICATIONS.md).

> **Bench test only.** The firmware has a compressor minimum off-time but no temperature control or minimum run-time yet. Do not connect it to the furnace or heat pump. Use LEDs or a multimeter on the relay outputs instead.

> **About the 5-minute wait:** after boot, and whenever the compressor (Y) turns off, Y cannot turn on again for 5 minutes. The screen shows `Y: wait 4:59` counting down. To make bench testing quicker you can temporarily set `compressor_min_off_s: "30"` near the top of the YAML. **Set it back to `"300"` before the board is ever connected to the heat pump.**

---

## 1. Parts Checklist

- [ ] Waveshare ESP32-S3-Touch-LCD-3.5 and a USB-C data cable
- [ ] 2 × AQV252G, 1 × AQW212EH
- [ ] 4 × 330 Ω and 4 × 10 kΩ resistors
- [ ] BME280 breakout
- [ ] VL53L4CX breakout (optional; **not** the VL53L4CD)
- [ ] Breadboard and jumper wires
- [ ] For testing the outputs: a 5-24 V DC bench supply plus 4 LEDs with resistors, or a multimeter in continuity mode

Not needed for the bench test: the TVS diodes, rectifier and LM2596. USB-C powers the board.

## 2. Software Setup

1. Install ESPHome (a recent version, 2025 or later):
   ```bash
   pip install esphome
   ```
2. Create your secrets file from the template:
   ```bash
   cp secrets.yaml.example secrets.yaml
   ```
3. Fill in `wifi_ssid` and `wifi_password`, and generate an API encryption key:
   ```bash
   openssl rand -base64 32
   ```
   Paste the output (44 characters ending in `=`) as `api_key`.
4. Check the configuration before connecting hardware:
   ```bash
   esphome config esphome_thermostat_test.yaml
   ```
   It should end with `Configuration is valid!`. A warning that GPIO3 is a strapping pin is expected; the board wires the display to it.

> **No VL53L4CX yet?** In `esphome_thermostat_test.yaml`, comment out both the `packages:` line and the `proximity_wake:` line below it. Otherwise the log reports the missing sensor, although everything else still works.

## 3. First Flash (display only)

Flash before wiring anything, so any display or touch problem is not confused with wiring.

1. Connect the board by USB-C.
2. Run:
   ```bash
   esphome run esphome_thermostat_test.yaml
   ```
   Choose the serial port when asked (`/dev/ttyACM0` on Linux). The first build takes several minutes; after that, updates can go over Wi-Fi.
3. Check:
   - [ ] The screen shows "HVAC Bench Test" in landscape.
   - [ ] Six buttons: HEAT, COOL, AUX HEAT, FAN, OFF, O/B.
   - [ ] "Mode: OFF" and all outputs "off".
   - [ ] Touching a button responds where you touch it. If touches land mirrored or rotated, see Troubleshooting.

## 4. Wire the Bench Circuit

See the header pinout and relay circuits in [HARDWARE_SPECIFICATIONS.md](HARDWARE_SPECIFICATIONS.md). **Unplug USB while wiring.**

### Relay inputs
- [ ] J8-16 (IO17) → 330 Ω → AQV252G #2 (U5) LED: **O/B**
- [ ] J8-18 (IO18) → 330 Ω → AQV252G #1 (U4) LED: **Y**
- [ ] J8-5 (IO21) → 330 Ω → AQW212EH (U3) ch 1 LED: **G**
- [ ] J8-7 (IO38) → 330 Ω → AQW212EH (U3) ch 2 LED: **W1**
- [ ] 10 kΩ from each LED anode (the relay side of the 330 Ω) to GND
- [ ] All LED cathodes to GND (J8-3 or J8-4)

### Relay outputs (test load)
- [ ] Each relay output in series with an LED + resistor across a bench supply, or leave open and check with a multimeter in continuity mode
- [ ] **No furnace or heat pump connections**

### BME280
- [ ] VCC → J8-31 (3.3 V), GND → J8-29
- [ ] SCL → J8-26, SDA → J8-28
- [ ] SDO → GND (address 0x76)

### VL53L4CX (optional)
- [ ] VIN → J8-32 (3.3 V), GND → J8-30
- [ ] SCL → J8-26, SDA → J8-28 (shared with the BME280)
- [ ] XSHUT and GPIO1 left unconnected
- [ ] Sensor facing out, with nothing within about 1 m in front of it

### Camera connector
- [ ] Empty. Its pins are shared with the relay outputs.

## 5. Bench Test

Plug USB back in and open the log:
```bash
esphome logs esphome_thermostat_test.yaml
```
Each change logs a line like:
```
[W][hvac]: Compressor start delayed 287 s (minimum off-time)
[I][hvac]: HEAT (heat pump) | O/B: ON   Y: ON   G: ON   W1: off
```

Make sure the O/B button shows **B** (the default, matching the ecobee's "energized on heat" setting), then press each mode and confirm the relays match this table. In HEAT and COOL, Y shows `wait m:ss` first and turns ON when the countdown ends:

| Press | Y | O/B | G | W1 | Screen / log |
|-------|---|-----|---|----|--------------|
| HEAT | ON | **ON** | ON | off | `HEAT (heat pump)` |
| COOL | ON | off | ON | off | `COOL` |
| AUX HEAT | off | off | off | ON | `AUX HEAT (propane)` |
| FAN | off | off | ON | off | `FAN` |
| OFF | off | off | off | off | `OFF` |

- [ ] HEAT matches
- [ ] COOL matches
- [ ] AUX HEAT matches
- [ ] FAN matches
- [ ] OFF matches

### O/B setting
- [ ] Press HEAT, then press O/B. The button reads **O/B: O**, the log says `O (energized in COOL)`, and O/B turns **off** while still in HEAT.
- [ ] Press COOL: O/B is now **ON**.
- [ ] Reboot (press the reset button, or unplug and replug USB): the button still reads **O/B: O** and the mode is **OFF**.
- [ ] Press O/B again to return to **B**, the setting this house uses (from the ecobee: reversing valve energized on heat).

### Compressor protection
- [ ] Right after boot, press HEAT: G and O/B switch immediately, and Y shows a countdown, then turns ON.
- [ ] With Y ON in HEAT, press COOL: Y turns off at once, O/B changes, and Y waits a full off-time before turning ON.
- [ ] With Y ON, press FAN and then HEAT again: Y waits a full off-time.
- [ ] While Y is waiting, press OFF: the countdown is cancelled and Y stays off.
- [ ] With Y ON, press HEAT again: Y stays ON with no new wait.

### Interlocks
- [ ] Switch quickly between HEAT, AUX HEAT, COOL, AUX HEAT. Y and W1 are never ON together.
- [ ] After every reboot or power cycle, all four outputs are off.
- [ ] `compressor_min_off_s` is back to `"300"` if you lowered it.

### Sensor
- [ ] Temperature and humidity appear at the top of the screen within 10 s.
- [ ] Breathing on the sensor raises the humidity.
- [ ] At boot, the I2C scan in the log lists 0x76 along with the board's own devices (0x18, 0x20, 0x34, 0x38, 0x51, 0x6B).

### Screen timeout and wake
- [ ] Leave the screen untouched for 60 s: the backlight turns off.
- [ ] Touch the dark screen on a mode button: the screen wakes and the mode does **not** change.
- [ ] With the VL53L4CX fitted: walk away for over 60 s, then come back. The screen wakes when you're about 1 m away and stays on while you stand there.
- [ ] With the VL53L4CX fitted: the I2C scan in the log also lists 0x29.

### Home Assistant (optional)
- [ ] The device is discovered in Settings → Devices & Services. It shows Temperature, Humidity, Pressure, Backlight, "HVAC Test Mode" and, with the VL53L4CX, "Someone at Thermostat". The relay outputs are deliberately not exposed, so the interlocks cannot be bypassed.

## 6. Troubleshooting

| Problem | Check |
|---------|-------|
| No serial port | Try another cable (many USB-C cables are charge-only). Hold BOOT while plugging in to force download mode. |
| Screen stays black | Backlight is GPIO6. Check the log for display or `pca9554` errors; the LCD reset goes through the TCA9554 expander at 0x20. |
| Colours inverted (white background) | Change `invert_colors` to `false` in the `display:` section. |
| Touch mirrored or rotated | Add `transform:` (`swap_xy`, `mirror_x`, `mirror_y`) under `touchscreen:`, or change `rotation` under `lvgl:`. |
| Relay never switches | Measure the GPIO: 3.3 V when ON. Then check the LED orientation and the 330 Ω resistor. |
| Relay always on | A missing 10 kΩ pull-down, or the LED cathode is not connected to GND. |
| On 24 VAC, a meter reads several volts (even 20 V+) on an output that is OFF | Usually "ghost voltage": microamps leaking through the cable's capacitance and the PhotoMOS/TVS off-state leakage (about 1 µA), shown as voltage because a digital meter's input is so high-impedance. It is harmless and cannot pull in a contactor or trip a furnace input. Confirm with a meter's LoZ mode or a 10 kΩ resistor across the probes: it should drop to near 0 V. If it stays high under that load, check the relay and wiring. |
| BME280 missing from the I2C scan | Wiring to J8-26/28, power on 3.3 V, and the SDO level (0x76 vs 0x77). |
| Screen won't stay on / wakes by itself | Check what the VL53L4CX sees within 1 m (a wall, shelf or reflective window). Adjust `wake_distance_m` in `proximity_wake.yaml`. |
| VL53L4CX not found (0x29 missing) | Wiring and 3.3 V power. Make sure the part is a VL53L4**CX**. |
| Wi-Fi won't connect | SSID and password in `secrets.yaml`; the ESP32 supports 2.4 GHz only. |

## 7. When the Bench Test Passes

- Record any changes you made (touch transform, colour inversion) in the firmware.
- Add photos to `Images/` and a schematic to `Schematic/`.
- Continue with Phase 2 in the [README](README.md). Temperature control and a compressor minimum run-time come before any connection to live equipment.
