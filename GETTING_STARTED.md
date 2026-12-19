# Getting Started - DIY Thermostat Test Setup

## When Your ESP32-S3 Arrives

### Quick Setup (5 minutes)

#### 1. Install ESPHome (if not already installed)
```bash
pip install esphome
```

#### 2. Create `secrets.yaml` File
In the `/home/bboyle/Media/Development/DIY-Thermostat/` directory, create a file named `secrets.yaml`:

```yaml
wifi_ssid: "YOUR_WIFI_NETWORK"
wifi_password: "YOUR_WIFI_PASSWORD"
api_key: "32-character-hex-key-here"
```

**To generate the API key:**
```bash
esphome secrets generate-key
```
This will output a 32-character key - copy and paste it into `secrets.yaml`

#### 3. Connect ESP32-S3 via USB-C
- Plug the USB-C cable into your computer and the ESP32-S3
- The device should appear as `/dev/ttyUSB0` or similar

#### 4. Flash the Firmware
```bash
cd /home/bboyle/Media/Development/DIY-Thermostat
esphome run esphome_thermostat_test.yaml
```

When prompted, select "Serial" and choose your USB port.

**First flash takes 2-3 minutes. Subsequent updates via WiFi are faster.**

### Hardware Breadboard Setup

Before powering on, verify your breadboard connections:

#### Power Connections
- ESP32-S3 GND → Breadboard GND rail
- LM2596 Output (5V) → Breadboard 5V rail
- Breadboard GND → SSR input GND (all 5)

#### Display & Touch (SPI + I2C)
```
ESP32-S3 GPIO 5   → LCD CLK
ESP32-S3 GPIO 1   → LCD MOSI
ESP32-S3 GPIO 2   → LCD MISO
ESP32-S3 GPIO 3   → LCD DC
ESP32-S3 GPIO 6   → LCD Backlight
ESP32-S3 GPIO 0   → LCD Reset

ESP32-S3 GPIO 7   → Touch SCL + BME280 SCL (I2C)
ESP32-S3 GPIO 8   → Touch SDA + BME280 SDA (I2C)
```

#### SSR Control Pins (3.3V logic outputs)
```
ESP32-S3 GPIO 4   → SSR #1 (Heat Pump)        [100Ω resistor + 1μF cap]
ESP32-S3 GPIO 9   → SSR #2 (Auxiliary Heat)   [100Ω resistor + 1μF cap]
ESP32-S3 GPIO 10  → SSR #3 (Furnace Fan)      [100Ω resistor + 1μF cap]
ESP32-S3 GPIO 11  → SSR #4 (Cooling)          [100Ω resistor + 1μF cap]
ESP32-S3 GPIO 12  → SSR #5 (System Enable)    [100Ω resistor + 1μF cap]
```

**Each control pin should have:**
- 100Ω current-limiting resistor between GPIO and SSR input
- 1μF capacitor to GND for noise filtering

#### SSR Output Protection
```
SSR Output → SMBJ43CA TVS diode → Furnace connection
```

Connect TVS diode across each SSR output (bidirectional protection).

#### BME280 Sensor
```
BME280 VCC     → 3.3V
BME280 GND     → GND
BME280 SDA     → GPIO 8 (shared I2C with touch)
BME280 SCL     → GPIO 7 (shared I2C with touch)
BME280 CSB     → 3.3V (I2C mode)
BME280 SDO     → GND (I2C address 0x76)
```

### Testing After Flash

1. **Display Check**
   - Should see "HVAC Test Control" title
   - Should see 5 mode buttons + invert toggle

2. **Touch Test**
   - Press HEATING button → Check logs, verify GPIO 4 and 10 are HIGH
   - Press COOLING button → Check logs, verify GPIO 4, 10, 11 are HIGH
   - Press AUX HEAT button → Check logs, verify GPIO 9 and 10 are HIGH
   - Press FAN ONLY button → Check logs, verify GPIO 10 is HIGH only
   - Press OFF button → Check logs, verify all GPIOs are LOW

3. **Invert Toggle Test**
   - Press invert toggle
   - Re-press a heating mode
   - Verify logic inverts correctly in logs

4. **Sensor Test**
   - BME280 should show temperature, humidity, pressure
   - If no reading, check I2C connection
   - Run: `esphome logs esphome_thermostat_test.yaml` to see debug output

5. **Safety Interlock Test**
   - Press HEATING + COOLING rapidly
   - Verify only one mode is ever active
   - Verify no "contradiction" in log output

### Monitoring Logs

While testing, keep the serial monitor open:
```bash
esphome logs esphome_thermostat_test.yaml
```

You'll see:
```
[20:30:45][I][gpio.output:023]: Set GPIO 4 state to ON
[20:30:45][I][gpio.output:023]: Set GPIO 10 state to ON
[20:30:45][I][gpio.output:023]: Set GPIO 11 state to OFF
[20:30:45][I][main:099]: HEATING mode active
```

### Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| "Serial port not found" | Check USB cable, try different USB port |
| Display shows garbage | Verify GPIO 1, 2, 3, 5, 6 connections |
| Touch doesn't work | Check GPIO 7, 8 (I2C), GPIO 16 (interrupt) |
| SSR not switching | Check GPIO voltage with multimeter (should be 3.3V) |
| BME280 not reading | Verify 0x76 address, check I2C pull-ups |
| WiFi won't connect | Verify SSID/password in secrets.yaml |

### File Reference

- **esphome_thermostat_test.yaml** - Main firmware configuration
- **HARDWARE_SPECIFICATIONS.md** - Detailed pin assignments & component specs
- **README.md** - Full project documentation
- **secrets.yaml** - Your WiFi credentials (you create this)

### Next Steps After Successful Testing

1. Document any issues found
2. Adjust GPIO assignments if needed
3. Move to Phase 2: Temperature-based control
4. Add Home Assistant integration
5. Design PCB layout

---

**Ready to test? Plug in that USB cable and let's go! 🚀**
