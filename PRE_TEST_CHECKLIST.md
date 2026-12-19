# Pre-Test Checklist - DIY Thermostat

Print this out or reference it when you're ready to test with hardware.

## ✅ Files Ready

- [x] `esphome_thermostat_test.yaml` - Main firmware
- [x] `HARDWARE_SPECIFICATIONS.md` - Pin assignments & specs
- [x] `README.md` - Full documentation
- [x] `GETTING_STARTED.md` - Setup guide
- [x] `PRE_TEST_CHECKLIST.md` - This checklist

## ⚡ Hardware Received Checklist

- [ ] ESP32-S3-Touch-LCD-3.5 arrives
- [ ] USB-C cable for programming
- [ ] Breadboard & jumper wires
- [ ] 2x AQV252G SSRs (high current)
- [ ] 2x AQW212EH SSRs (low current)
- [ ] 1x LM2596HSV-5.0 buck converter
- [ ] 1x BME280 sensor
- [ ] 5x SMBJ43CA TVS diodes
- [ ] 5x 100Ω resistors (GPIO protection)
- [ ] 5x 1μF capacitors (noise filtering)
- [ ] I2C pull-up resistors (optional)

## 🔧 Software Setup Checklist

- [ ] ESPHome installed: `pip install esphome`
- [ ] `secrets.yaml` created with WiFi credentials
- [ ] API key generated and added to `secrets.yaml`
- [ ] Can access `/home/bboyle/Media/Development/DIY-Thermostat/`

## 🔌 Hardware Assembly Checklist

### Power Supply
- [ ] LM2596 input voltage verified (7-40V)
- [ ] 5V output connected to breadboard 5V rail
- [ ] GND connected to breadboard GND rail

### Display Connections (SPI)
- [ ] GPIO 5 (CLK) → LCD Clock
- [ ] GPIO 1 (MOSI) → LCD MOSI
- [ ] GPIO 2 (MISO) → LCD MISO
- [ ] GPIO 3 (DC) → LCD DC/RS
- [ ] GPIO 6 → LCD Backlight
- [ ] GPIO 0 → LCD Reset

### Touch Interface (I2C)
- [ ] GPIO 7 (SCL) → Touch SCL
- [ ] GPIO 8 (SDA) → Touch SDA
- [ ] Touch interrupt (GPIO 16) connected if available
- [ ] FT6236 at I2C address 0x38

### SSR Control Pins (3.3V outputs)
- [ ] GPIO 4 → SSR #1 (Heat Pump) with 100Ω + 1μF
- [ ] GPIO 9 → SSR #2 (Aux Heat) with 100Ω + 1μF
- [ ] GPIO 10 → SSR #3 (Fan) with 100Ω + 1μF
- [ ] GPIO 11 → SSR #4 (Cooling) with 100Ω + 1μF
- [ ] GPIO 12 → SSR #5 (System Enable) with 100Ω + 1μF

### SSR Outputs
- [ ] SMBJ43CA TVS diode on each SSR output
- [ ] NO furnace connections during test (breadboard only)

### Sensor (BME280 on I2C)
- [ ] VCC → 3.3V
- [ ] GND → GND
- [ ] SDA → GPIO 8 (shared I2C)
- [ ] SCL → GPIO 7 (shared I2C)
- [ ] CSB → 3.3V (I2C mode)
- [ ] SDO → GND (address 0x76)

## 📋 Flashing Steps

1. [ ] Connect ESP32-S3 via USB-C to computer
2. [ ] Open terminal in project directory
3. [ ] Run: `esphome run esphome_thermostat_test.yaml`
4. [ ] Select Serial port when prompted
5. [ ] Monitor flashing progress (2-3 minutes)
6. [ ] Watch for "SUCCESS - Rebooting" message

## ✔️ Post-Flash Verification

### Display Check
- [ ] Title "HVAC Test Control" appears on screen
- [ ] All 5 mode buttons visible
- [ ] Heat Pump Invert toggle visible
- [ ] Display is readable (not inverted/garbage)

### Touch Input Check
- [ ] Can touch buttons (they should respond)
- [ ] Buttons highlight when pressed
- [ ] Touch doesn't cause freezing

### GPIO/SSR Control Check
Open logs: `esphome logs esphome_thermostat_test.yaml`

For each test, press the button and verify GPIO states:

#### Test HEATING Mode
- [ ] GPIO 4 = ON (Heat Pump)
- [ ] GPIO 10 = ON (Fan)
- [ ] GPIO 9 = OFF (Aux Heat)
- [ ] GPIO 11 = OFF (Cooling)
- [ ] Log shows: "HEATING mode active"

#### Test COOLING Mode
- [ ] GPIO 4 = ON (Heat Pump)
- [ ] GPIO 10 = ON (Fan)
- [ ] GPIO 11 = ON (Cooling)
- [ ] GPIO 9 = OFF (Aux Heat)
- [ ] Log shows: "COOLING mode active"

#### Test AUX HEAT Mode
- [ ] GPIO 9 = ON (Aux Heat)
- [ ] GPIO 10 = ON (Fan)
- [ ] GPIO 4 = OFF (Heat Pump)
- [ ] GPIO 11 = OFF (Cooling)
- [ ] Log shows: "AUX HEAT mode active"

#### Test FAN ONLY Mode
- [ ] GPIO 10 = ON (Fan only)
- [ ] GPIO 4 = OFF (Heat Pump)
- [ ] GPIO 9 = OFF (Aux Heat)
- [ ] GPIO 11 = OFF (Cooling)
- [ ] Log shows: "FAN ONLY mode active"

#### Test OFF Mode
- [ ] All GPIOs = OFF
- [ ] Log shows: "OFF mode active - all SSRs disabled"

### Safety Interlock Check
- [ ] Press HEATING + COOLING rapidly → Only one is ever ON
- [ ] No conflicting states in logs
- [ ] Hard interlocks working correctly

### Heat Pump Invert Toggle Check
- [ ] Press invert toggle
- [ ] Setting persists (view logs across reboot)
- [ ] Re-enter HEATING mode
- [ ] Log shows invert flag toggled
- [ ] GPIO 4 logic inverts as expected:
  - [ ] Normal (OFF): Heat pump active when GPIO=ON
  - [ ] Inverted (ON): Heat pump active when GPIO=OFF

### Sensor Check
- [ ] BME280 temperature displays on screen (or in logs)
- [ ] Humidity value appears
- [ ] Values change as room conditions change
- [ ] I2C communication working (no errors in logs)

## 🚀 If Everything Passes

- [ ] Document any quirks or adjustments needed
- [ ] Create notes for Phase 2 development
- [ ] Consider breadboard layout changes if needed
- [ ] Ready to advance to temperature-based control

## 🐛 If Issues Found

Document the following:
- [ ] Which component failed?
- [ ] What was the symptom?
- [ ] What did logs show?
- [ ] Hardware or software issue?

**Common fixes available in GETTING_STARTED.md**

## 📞 When Testing Fails

1. Check GETTING_STARTED.md troubleshooting section
2. Verify all connections with multimeter
3. Check ESPHome logs for error messages
4. Try reflashing firmware
5. Document exact error and reach out for support

---

**Status: Ready for Hardware Testing**
**Last Updated: December 18, 2026**
