# DIY Thermostat Project - ESP32-S3 with Heat Pump Control

## 🙏 Credits & Inspiration

**Inspired by:** [Smart Thermostat DIY Project](https://www.youtube.com/watch?v=jybWkeViPYw&t=514s) - YouTube Tutorial

**Main Developer:** Claude (AI Assistant) - Firmware design, hardware specification, and project architecture

**Project Lead:** bhboyle - Hardware selection, project planning, and system integration

---

## Project Overview
A Home Assistant-integrated thermostat for controlling a Lennox furnace with York heat pump and propane auxiliary heating. This project uses an ESP32-S3-Touch-LCD-3.5 for display/control and ESPHome for firmware management.

## Current Status: Phase 1 - Initial Development (Testing Configuration)

### Completed ✅
1. **Hardware Specifications** (`HARDWARE_SPECIFICATIONS.md`)
   - Component datasheets and specifications
   - ESP32-S3-Touch-LCD-3.5 pinout analysis
   - Safe GPIO pin assignments for SSR control
   - Power budget calculations
   - Bill of materials

2. **Test Code Planning**
   - 5 HVAC modes (Heating, Cooling, Aux Heat, Fan Only, Off)
   - Interlock logic preventing simultaneous modes
   - Heat pump invert toggle for signaling flexibility
   - LVGL-based touch UI design

3. **ESPHome Configuration** (`esphome_thermostat_test.yaml`)
   - Display and touch interface setup
   - 5 SSR control pins with mode scripts
   - BME280 temperature/humidity sensor integration
   - Heat pump invert functionality
   - Safety interlocks
   - Persistent storage for settings

## Hardware Components

### Main Controller
- **ESP32-S3-Touch-LCD-3.5** (Waveshare)
  - 3.5" LCD Display (480x320)
  - Touch input (FT6236)
  - Dual-core 240MHz processor
  - 16MB Flash, 8MB PSRAM

### SSR Control Modules
- **AQV252G** - High current (25A) for heat pump, auxiliary heat
- **AQW212EH** - Low current (8A) for furnace fan, cooling

### Sensors
- **BME280** - Temperature, humidity, pressure (I2C)

### Power Supply
- **LM2596HSV-5.0** - 5V buck converter (3A max)

### Protection
- **SMBJ43CA** TVS diodes on all SSR outputs

## GPIO Pin Assignments

| GPIO | Function | SSR Type | Purpose |
|------|----------|----------|---------|
| 4 | Heat Pump | AQV252G | Heat pump compressor |
| 9 | Auxiliary Heat | AQV252G | Propane ignition/heating |
| 10 | Furnace Fan | AQW212EH | Blower motor |
| 11 | Cooling | AQW212EH | AC cooling |
| 12 | System Enable | AQW212EH | Master control (future) |

**Reserved Pins (DO NOT USE)**
- GPIO 1-3, 5-6: Display (SPI)
- GPIO 7-8: Touch/Sensors (I2C)
- GPIO 0: BOOT button

## Files in This Project

```
DIY-Thermostat/
├── README.md                           (This file)
├── HARDWARE_SPECIFICATIONS.md          (Component specs & pinout)
├── esphome_thermostat_test.yaml        (Test firmware configuration)
└── secrets.yaml                        (Create this before flashing)
```

## Ready to Test? Here's What You Need:

### 1. Create `secrets.yaml`
```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
api_key: "YOUR_API_ENCRYPTION_KEY"  # Generate with: esphome secrets generate-key
```

### 2. Install ESPHome (if needed)
```bash
pip install esphome
```

### 3. Flash to ESP32-S3
```bash
cd /home/bboyle/Media/Development/DIY-Thermostat
esphome run esphome_thermostat_test.yaml
```

### 4. Test Procedure
1. **Power on** - System starts in OFF mode
2. **Verify Display** - LVGL UI should show 5 mode buttons + invert toggle
3. **Test Touch** - Press each mode button and verify:
   - Correct SSR pins light up
   - Other modes turn off (interlock works)
   - Log messages show mode changes
4. **Test Invert Toggle** - Toggle heat pump invert and verify:
   - Setting persists across reboots
   - Mode re-applies with new invert logic
5. **Test Sensor** - Verify BME280 temperature reading displays correctly
6. **Monitor Logs** - Watch esphome logs for any errors

## HVAC Control Logic

### Mode: OFF
- All SSRs OFF
- Safe shutdown state

### Mode: HEATING
- Heat Pump: ON (inverted: OFF)
- Auxiliary Heat: OFF
- Fan: ON
- Cooling: OFF (hard interlock)

### Mode: COOLING
- Heat Pump: ON (inverted: OFF)
- Auxiliary Heat: OFF (hard interlock)
- Fan: ON
- Cooling: ON

### Mode: AUX HEAT
- Heat Pump: OFF
- Auxiliary Heat: ON
- Fan: ON
- Cooling: OFF (hard interlock)

### Mode: FAN ONLY
- Heat Pump: OFF
- Auxiliary Heat: OFF
- Fan: ON
- Cooling: OFF

## Heat Pump Invert Toggle

**Normal Mode (Invert = OFF)**
- Heating: Heat pump GPIO = ON
- Cooling: Heat pump GPIO = OFF

**Inverted Mode (Invert = ON)**
- Heating: Heat pump GPIO = OFF
- Cooling: Heat pump GPIO = ON

This allows testing different heat pump signaling without changing hardware.

## Next Steps (After Testing)

1. **Phase 2: Sensor Integration**
   - Add temperature setpoint adjustment via touch
   - Display current temp vs setpoint
   - Implement simple temperature-based control

2. **Phase 3: Home Assistant Integration**
   - Connect via WiFi
   - Expose climate entity to Home Assistant
   - Integrate with daily scheduling

3. **Phase 4: PCB Design**
   - Design custom circuit board
   - Add terminal blocks for furnace connections
   - Add power supply onboard
   - Design 3D-printed enclosure

4. **Phase 5: Production Build**
   - Order PCB
   - Assemble hardware
   - Final testing with furnace system

## Troubleshooting

### Display Not Showing
- Verify GPIO 5, 1, 2, 3 are connected correctly to LCD
- Check backlight on GPIO 6
- Ensure ILI9488 driver is correct

### Touch Not Working
- Verify I2C connection (GPIO 7, 8)
- Confirm FT6236 address (0x38)
- Check interrupt pin GPIO 16

### SSRs Not Switching
- Verify GPIO 4, 9, 10, 11, 12 have 3.3V when on
- Check SSR input voltage with multimeter
- Verify no conflicts with other GPIO functions

### BME280 Not Reading
- Verify I2C address (0x76 or 0x77)
- Check SDA/SCL pull-ups
- Confirm I2C bus not overloaded

## Resources

- [ESPHome Documentation](https://esphome.io/)
- [ESP32-S3 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- [LVGL Documentation](https://docs.lvgl.io/)
- [Home Assistant Integration](https://www.home-assistant.io/)

## Notes for Future Development

- GPIO 12 (System Enable) reserved for future safety interlock
- Touch interface expandable for temperature adjustment
- Climate entity included but not fully configured yet
- Configuration supports both normal and inverted heat pump signaling
- All settings persist across power cycles

---

**Last Updated:** December 18, 2026
**Status:** Ready for hardware testing
**Next Action:** Flash firmware to ESP32-S3 when hardware arrives
