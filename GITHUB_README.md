# DIY Smart Thermostat with ESPHome & Home Assistant

A complete open-source smart thermostat project for controlling a Lennox furnace with York heat pump and propane auxiliary heating. Built with ESP32-S3, ESPHome, and integrated with Home Assistant.

## 🙏 Credits & Inspiration

**Inspired by:** [Smart Thermostat DIY Project](https://www.youtube.com/watch?v=jybWkeViPYw&t=514s) - YouTube Tutorial

**Main Developer:** Claude (AI Assistant) - Firmware design, hardware specification, and project architecture

**Project Lead:** bhboyle - Hardware selection, project planning, and system integration

## Features

### Current (Phase 1 - Testing)
- ✅ **5 HVAC Modes** - Heating, Cooling, Auxiliary Heat, Fan Only, Off
- ✅ **Hard Interlocks** - Prevents simultaneous heating/cooling
- ✅ **Heat Pump Invert Toggle** - Support for different heat pump signaling
- ✅ **Touch Interface** - 3.5" LCD with LVGL-based UI
- ✅ **Temperature Monitoring** - BME280 sensor for temp/humidity/pressure
- ✅ **GPIO Control** - 5 SSR outputs for HVAC switching
- ✅ **Persistent Settings** - Survives power cycles

### Planned (Phase 2+)
- 🔲 Hysteresis/Deadband control
- 🔲 Minimum/Maximum run time protection
- 🔲 Auxiliary heat delay (cost optimization)
- 🔲 Compressor cool-down protection
- 🔲 Fan delay for comfort
- 🔲 Sensor failure detection
- 🔲 Emergency heat override
- 🔲 Differential setpoint control
- 🔲 System status logging & diagnostics
- 🔲 Home Assistant climate entity with scheduling
- 🔲 Custom PCB design

## Hardware

### Main Components
- **ESP32-S3-Touch-LCD-3.5** - Waveshare display controller (3.5" 480x320 LCD, touch input)
- **5x Solid State Relays** - AQV252G (25A) & AQW212EH (8A) for HVAC switching
- **BME280** - Temperature, humidity, pressure sensor
- **LM2596HSV-5.0** - 5V power supply buck converter
- **SMBJ43CA** - TVS diodes for output protection

### GPIO Pin Assignment
| GPIO | Function | SSR Type |
|------|----------|----------|
| 4 | Heat Pump | AQV252G (25A) |
| 9 | Auxiliary Heat | AQV252G (25A) |
| 10 | Furnace Fan | AQW212EH (8A) |
| 11 | Cooling | AQW212EH (8A) |
| 12 | System Enable | AQW212EH (8A) |

**Reserved Pins:**
- GPIO 1-3, 5-6: Display (SPI)
- GPIO 7-8: Touch/Sensors (I2C)
- GPIO 0: BOOT button

See `HARDWARE_SPECIFICATIONS.md` for complete details.

## Quick Start

### Prerequisites
- ESP32-S3-Touch-LCD-3.5 board
- USB-C cable for programming
- ESPHome installed: `pip install esphome`
- WiFi network credentials

### Setup (5 minutes)

1. **Clone this repository**
```bash
git clone https://github.com/yourusername/DIY-Thermostat.git
cd DIY-Thermostat
```

2. **Create `secrets.yaml`** with your credentials
```bash
cp secrets.yaml.example secrets.yaml
# Edit secrets.yaml with your WiFi SSID, password, and API key
```

**To generate API key:**
```bash
esphome secrets generate-key
```

3. **Connect ESP32-S3 via USB-C and flash**
```bash
esphome run esphome_thermostat_test.yaml
```

4. **Monitor the device**
```bash
esphome logs esphome_thermostat_test.yaml
```

5. **Test the hardware** using the provided checklist in `PRE_TEST_CHECKLIST.md`

## Documentation

- **[HARDWARE_SPECIFICATIONS.md](HARDWARE_SPECIFICATIONS.md)** - Complete hardware specs, pinouts, BOM, and datasheets
- **[README.md](README.md)** - Full project documentation and architecture
- **[GETTING_STARTED.md](GETTING_STARTED.md)** - Detailed setup and flashing instructions
- **[PRE_TEST_CHECKLIST.md](PRE_TEST_CHECKLIST.md)** - Hardware verification checklist

## Project Structure

```
DIY-Thermostat/
├── esphome_thermostat_test.yaml      # Test firmware (Phase 1)
├── HARDWARE_SPECIFICATIONS.md         # Component specs & pinouts
├── README.md                          # Full documentation
├── GETTING_STARTED.md                 # Setup guide
├── PRE_TEST_CHECKLIST.md              # Testing checklist
├── secrets.yaml                       # Credentials (not in git)
├── .gitignore                         # Git ignore rules
└── docs/                              # Additional documentation
    └── [Future phases & schematics]
```

## Firmware Features

### Phase 1: Test Configuration
- LVGL touch UI with 5 mode buttons
- Real-time GPIO control
- Heat pump invert toggle
- BME280 sensor reading
- Mode interlock logic
- Debug logging

### HVAC Control Logic

**Modes (Mutually Exclusive):**
- **OFF** - All SSRs disabled
- **HEATING** - Heat pump ON, fan ON
- **COOLING** - Heat pump ON, cooling ON, fan ON
- **AUX HEAT** - Propane heating ON, fan ON
- **FAN ONLY** - Fan ON, all heating/cooling OFF

**Heat Pump Invert Toggle:**
- **Normal**: Heat pump active when GPIO = ON
- **Inverted**: Heat pump active when GPIO = OFF

## Safety Features

✅ **Hard Interlocks** - Prevents simultaneous heating/cooling
✅ **Mode Protection** - Each mode has specific GPIO states
✅ **Persistent Settings** - Settings survive power cycles
✅ **Debug Logging** - Full logging for troubleshooting

**Future Safety Features (Phase 2):**
- Hysteresis control to prevent rapid cycling
- Compressor cool-down delays
- Auxiliary heat engagement delay
- Sensor failure detection
- Emergency heat override

## Home Assistant Integration

Currently tested with:
- Home Assistant 2024.12+
- ESPHome 2024.12+

**Future Integration:**
- Native climate entity
- Schedule automation
- Energy usage monitoring
- Diagnostic logging

## Troubleshooting

### Display Issues
- Verify GPIO 5, 1, 2, 3 connections (SPI)
- Check backlight on GPIO 6
- Ensure correct ILI9488 driver

### Touch Not Working
- Verify I2C on GPIO 7, 8
- Check FT6236 at address 0x38
- Confirm interrupt on GPIO 16

### SSR Not Switching
- Verify GPIO outputs with multimeter (should be 3.3V when on)
- Check SSR input voltage specifications
- Review GPIO assignment in YAML

### Sensor Not Reading
- Verify I2C address: 0x76 or 0x77 (check SDO pin)
- Check pull-up resistors
- Confirm SDA/SCL on GPIO 7/8

See `GETTING_STARTED.md` for more troubleshooting tips.

## Development Phases

### Phase 1: Testing ✅ CURRENT
- Basic GPIO control
- Touch interface
- Sensor verification
- Hardware validation

### Phase 2: Safety Features 🔄 NEXT
- Temperature-based control
- Deadband/hysteresis
- Run time protections
- Delay logic

### Phase 3: Integration
- Home Assistant climate entity
- Scheduling via Home Assistant
- Status reporting
- Diagnostics

### Phase 4: Production
- Custom PCB design
- Manufacturing files
- 3D-printed enclosure
- Final assembly guide

## Contributing

This is an open-source project! Feel free to:
- Report issues and bugs
- Suggest improvements
- Submit pull requests
- Share your builds and modifications

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

- **Issues**: Report bugs and request features on GitHub Issues
- **Discussions**: Share ideas and get help on GitHub Discussions
- **Documentation**: Check the docs/ folder for detailed guides

## Acknowledgments

- [ESPHome](https://esphome.io/) - Firmware framework
- [Home Assistant](https://www.home-assistant.io/) - Home automation platform
- [LVGL](https://lvgl.io/) - Graphics library
- Waveshare for the excellent ESP32-S3-Touch-LCD-3.5 board

## Roadmap

- [x] Hardware selection & specification
- [x] GPIO pin assignment & safety validation
- [x] ESPHome test firmware (Phase 1)
- [ ] Hardware breadboard testing & verification
- [ ] Temperature-based control logic (Phase 2)
- [ ] Home Assistant integration (Phase 3)
- [ ] Custom PCB design (Phase 4)
- [ ] Manufacturing & assembly guide
- [ ] Production-ready firmware

---

**Status:** Phase 1 - Test Configuration Ready
**Last Updated:** December 18, 2026
**Maintained By:** [Your Name]

For questions or collaboration, feel free to open an issue or discussion!
