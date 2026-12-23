# DIY Thermostat - ESP32-S3 Touchscreen for a Dual-Fuel Heat Pump

Inspired by a Designing Good Ideas Youtube video for his project. https://www.youtube.com/watch?v=jybWkeViPYw&t=8s

A Home Assistant-integrated touchscreen thermostat for a **Lennox propane furnace with a York heat pump** (a dual-fuel system), built on the Waveshare ESP32-S3-Touch-LCD-3.5 and ESPHome.

> **Work in progress.** The KiCad schematic and PCB in `Schematic/` are in active development and **have not been built or tested**. Don't order boards from them yet. The housing will be designed once the hardware has been tested on the bench.

## Credits & Inspiration

**Inspired by:** [Smart Thermostat DIY Project](https://www.youtube.com/watch?v=jybWkeViPYw&t=514s) - YouTube tutorial

**Main Developer:** Claude (AI assistant) - firmware design, hardware specification and project architecture

**Project Lead:** bhboyle - hardware selection, project planning and system integration

---

## Status: Phase 1 - Bench Test (hardware not yet tested)

The test firmware (`esphome_thermostat_test.yaml`) passes `esphome config` but has **not yet run on the hardware**. It lets you drive each HVAC output from the touchscreen so you can check the wiring, relays and interlocks on the bench. It does not control temperature yet, and it must not be connected to the furnace or heat pump (see Phase 2).

The schematic and PCB layout (`Schematic/DIY-Thermostat/`) are a first pass: the schematic passes ERC and the layout passes DRC, but no board has been made, and parts (for example C1 and C2, for height) may still change.

## How It Works

The thermostat switches the furnace's 24 VAC control wires with solid-state relays, just like a commercial thermostat:

| GPIO | Terminal | Function |
|------|----------|----------|
| 17 | **O/B** | Heat pump reversing valve: selects heating or cooling. Its polarity is a setting (**O** = energized in cooling, **B** = energized in heating) so either wiring works. |
| 18 | **Y** | Compressor call (heat pump runs, in heating or cooling) |
| 21 | **G** | Indoor blower |
| 38 | **W1 (AUX)** | Auxiliary heat: the propane furnace |
| 39 | n/a | Spare |

| Mode | Outputs on |
|------|-----------|
| HEAT | Y, G, O/B in heat position |
| COOL | Y, G, O/B in cool position |
| AUX HEAT | W1 only (heat pump off; the furnace runs its own blower) |
| FAN | G |
| OFF | none |

Safety rules in the firmware:
- **Compressor minimum off-time (5 min):** once Y turns off, it stays off for at least 5 minutes, including after a reboot or power cut. The screen shows a countdown.
- The reversing valve only changes while the compressor is off, so switching between HEAT and COOL always waits out the off-time.
- The compressor (Y) and the propane furnace (W1) are never on together.
- The system always starts in OFF; only the O/B setting is remembered across reboots.

## Hardware

| Part | Role |
|------|------|
| Waveshare ESP32-S3-Touch-LCD-3.5 | Controller: 3.5" 320×480 ST7796 display, FT6336 touch, ESP32-S3 with 16 MB flash and 8 MB PSRAM |
| Panasonic AQV252G, AQW212EH | PhotoMOS solid-state relays (60 V, optically isolated) |
| BME280 | Room temperature and humidity |
| VL53L4CX (optional) | Proximity sensor: wakes the screen when someone walks up |
| LM2596HVS-5.0 + bridge rectifier | 5 V supply from the furnace's 24 VAC |
| SMBJ43CA, Littelfuse 0466001.NR | Surge protection on the input and relay outputs; 1 A input fuse |

Full pinout, wiring, power design and bill of materials: **[HARDWARE_SPECIFICATIONS.md](HARDWARE_SPECIFICATIONS.md)**

Why each design choice was made, and what is still undecided: **[DESIGN_DECISIONS.md](DESIGN_DECISIONS.md)**

## Getting Started

Flashing, bench wiring and the test checklist: **[GETTING_STARTED.md](GETTING_STARTED.md)**

In short:
```bash
pip install esphome
cp secrets.yaml.example secrets.yaml   # then fill it in
esphome run esphome_thermostat_test.yaml
```

## Project Files

```
DIY-Thermostat/
├── README.md                     Overview (this file)
├── HARDWARE_SPECIFICATIONS.md    Pinout, wiring, power, BOM
├── GETTING_STARTED.md            Flashing and bench-test checklist
├── DESIGN_DECISIONS.md           Why things were chosen; open questions
├── esphome_thermostat_test.yaml  Phase 1 test firmware
├── proximity_wake.yaml           Optional VL53L4CX screen-wake add-on
├── secrets.yaml.example          Template for secrets.yaml (which is not committed)
├── LICENSE                       MIT License
├── Images/                       Photos and screenshots
└── Schematic/                    KiCad schematic and PCB (in development, untested)
```

## Roadmap

**Phase 1 - Bench test** (current)
- [x] Board pinout checked against the Waveshare schematic
- [x] Test firmware with five modes, O/B setting and interlocks
- [x] Compressor minimum off-time and safe reversing-valve changes
- [x] Screen timeout with touch wake, plus optional wake-on-approach (VL53L4CX)
- [ ] Bench test passes on real hardware

**Phase 2 - Thermostat control** (required before connecting to the furnace)
- [ ] Setpoint and hysteresis using ESPHome's `thermostat` climate component
- [ ] Compressor minimum run-time (the minimum off-time is already in place)
- [ ] Dual-fuel changeover: heat pump above a balance-point temperature, propane below it
- [ ] Sensor failure detection (fail to OFF)

**Phase 3 - Home Assistant**
- [ ] Climate entity with schedules and setpoints from Home Assistant
- [ ] Outdoor temperature for the dual-fuel changeover

**Phase 4 - Permanent build**
- [x] Schematic (KiCad) with WAGO 2060 wiring terminals, rectifier and power supply: first pass, ERC clean
- [ ] PCB layout: first pass done and DRC clean, still in active development
- [ ] First boards built and tested
- [ ] 3D-printed wall enclosure with a ventilated sensor area

## Resources

- [ESPHome](https://esphome.io/): [LVGL](https://esphome.io/components/lvgl/), [Thermostat climate](https://esphome.io/components/climate/thermostat/)
- [Waveshare ESP32-S3-Touch-LCD-3.5 wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-3.5)
- [Home Assistant](https://www.home-assistant.io/)

## License

[MIT](LICENSE). This project switches HVAC equipment: build and use it at your own risk, and follow your local electrical codes.
