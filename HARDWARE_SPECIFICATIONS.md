# DIY Thermostat - Hardware Specifications

## System Overview
- **Control Board**: ESP32-S3-Touch-LCD-3.5 (Waveshare)
- **Display**: 3.5" LCD Touch Screen (480x320)
- **Furnace**: Lennox with York Heat Pump + Propane Aux Heat
- **Switching**: 5x SSRs (Solid State Relays)
- **Sensors**: BME280 (Temperature, Humidity, Pressure)
- **Power**: LM2596HSV-5.0 buck converter (5V)
- **Protection**: SMBJ43CA on all SSR outputs

---

## Component Datasheets & Specifications

### 1. ESP32-S3-Touch-LCD-3.5 (Waveshare)
- **MCU**: ESP32-S3 Dual-Core 240MHz
- **Flash**: 16MB
- **PSRAM**: 8MB
- **GPIO Pins**: 45 total
- **Display Interface**: SPI
- **Touch Interface**: I2C (FT6236/FT6336U)
- **Camera**: Optional (not used in this project)
- **USB**: USB-C for programming/power

### 2. Solid State Relays (SSRs)

#### AQW212EH (Low Current)
- **Input**: 3-32VDC
- **Output**: 0.6-8A AC/DC
- **Datasheet**: [Link to datasheet]
- **Use Case**: Auxiliary heating control
- **Quantity**: 1-2 units

#### AQV252G (High Current)
- **Input**: 3-32VDC
- **Output**: 25A max AC (heat pump compressor)
- **Datasheet**: [Link to datasheet]
- **Use Case**: Heat pump and high-current loads
- **Quantity**: 2-3 units

### 3. SMBJ43CA Transil Protection
- **Peak Power**: 1500W
- **Bidirectional Protection**
- **Used**: One per SSR output for inductive load protection

### 4. BME280 Sensor
- **Interface**: I2C or SPI
- **Measurements**: Temperature, Humidity, Pressure
- **I2C Address**: 0x76 or 0x77 (selectable)
- **Accuracy**: ±1°C temperature, ±3% humidity

### 5. LM2596HSV-5.0 Buck Converter
- **Input**: 7-40V
- **Output**: Fixed 5V
- **Max Current**: 3A
- **Features**: Adjustable version available, thermal protection

---

## ESP32-S3-Touch-LCD-3.5 Pin Assignments

### Reserved Pins (DO NOT USE)
| Function | GPIO | Notes |
|----------|------|-------|
| LCD Clock (SCK) | 5 | Display SPI |
| LCD MOSI | 1 | Display SPI |
| LCD MISO | 2 | Display SPI |
| LCD DC/RS | 3 | Display SPI |
| LCD Backlight | 6 | PWM backlight control |
| Touch I2C SDA | 8 | I2C for touch controller |
| Touch I2C SCL | 7 | I2C for touch controller |
| Camera XCLK | 38 | Not used |
| Camera PCLK | 41 | Not used |
| Camera VSYNC | 17 | Not used |
| Camera HREF | 18 | Not used |
| Camera D0-D7 | 45,47,48,46,42,40,39,21 | Not used |
| BOOT Button | 0 | Boot/reset control |

### Available Pins for SSR Control (Safe to Use)
| GPIO | Function | Notes |
|------|----------|-------|
| **4** | SSR #1 - Heat Pump | 3.3V output (use voltage divider if needed) |
| **9** | SSR #2 - Auxiliary Heat | 3.3V output |
| **10** | SSR #3 - Furnace Fan | 3.3V output |
| **11** | SSR #4 - Cooling | 3.3V output |
| **12** | SSR #5 - System Enable | 3.3V output |
| **13** | Spare | Available |
| **14** | Spare | Available |
| **15** | Spare | Available |
| **16** | Spare | Available |
| **19** | Spare | Available |
| **20** | Spare | Available |
| **22** | Spare | Available |
| **23** | Spare | Available |
| **24** | Spare | Available |
| **25** | Spare | Available |
| **26-37** | Spare | Available |
| **43** | Spare | Available |
| **44** | Spare | Available |

---

## HVAC Control Requirements - 5 SSR Outputs

### System Overview
Your Lennox furnace with York heat pump requires the following control signals:

| SSR # | Function | Purpose | Input Voltage | Relay Type |
|-------|----------|---------|---------------|------------|
| 1 | **Heat Pump** | York heat pump compressor | 24-28V AC | AQV252G (25A) |
| 2 | **Auxiliary Heat** | Propane ignition/heating (aux) | 24-28V AC | AQW212EH or AQV252G |
| 3 | **Furnace Fan** | Blower motor control | 24V AC | AQW212EH (8A) |
| 4 | **Cooling** | AC cooling (if present) | 24-28V AC | AQW212EH or AQV252G |
| 5 | **System Enable** | Master switch (optional) | 24V AC | AQW212EH (8A) |

### Recommended GPIO Assignment
```
GPIO 4  → SSR #1 (Heat Pump)        [AQV252G]
GPIO 9  → SSR #2 (Auxiliary Heat)   [AQV252G]
GPIO 10 → SSR #3 (Furnace Fan)      [AQW212EH]
GPIO 11 → SSR #4 (Cooling)          [AQW212EH]
GPIO 12 → SSR #5 (System Enable)    [AQW212EH]
```

### Why These Pins?
- **GPIO 4-12**: Consecutive pins for easy organization
- **No ADC conflicts**: These are safe for digital I/O
- **No boot dependencies**: Won't interfere with ESP32-S3 boot sequence
- **No special functions**: Not used for SPI, I2C, or other interfaces
- **Sufficient buffer**: Distance from reserved display/touch pins

---

## Safety Considerations

### Voltage Levels
- **ESP32-S3 GPIO Output**: 3.3V @ ~40mA max per pin
- **SSR Input Requirement**: 3-32V DC (AQW212EH & AQV252G compatible with 3.3V)
- **No level shifting needed** for SSR inputs with 3.3V from GPIO

### Current Draw
- Each GPIO can source/sink ~40mA
- 5 SSRs at ~10mA each = ~50mA total (acceptable)
- Consider voltage regulator capacity from USB/power source

### Input Protection
- 100Ω resistor + 1μF capacitor on each GPIO SSR control line (RC filter)
- Prevents transient noise from SSR switching affecting GPIO

### Output Protection
- SMBJ43CA (TVS diode) on each SSR output terminal
- Protects against inductive kickback when SSRs switch
- Protects furnace/heat pump from voltage spikes

---

## BME280 Sensor Connection

### I2C Configuration (Recommended)
```
BME280 SDA → GPIO 8  (Touch I2C - Already available)
BME280 SCL → GPIO 7  (Touch I2C - Already available)
BME280 GND → GND
BME280 VCC → 3.3V
```

**Note**: Can share I2C bus with touch controller (different addresses)
- Touch Controller: 0x38
- BME280: 0x76 or 0x77 (selectable via ADDR pin)

### Pull-up Resistors
- I2C bus already has pull-ups for touch controller
- May need 2.2kΩ-10kΩ pull-ups if issues occur

---

## Power Budget

### Estimated Current Draw
| Component | Current | Notes |
|-----------|---------|-------|
| ESP32-S3 (idle) | ~10mA | Active WiFi can be ~80-150mA |
| LCD Display | ~50-100mA | Varies with brightness |
| Touch Controller | ~5mA | I2C operation |
| BME280 | ~1mA | Minimal draw |
| 5x SSR Control Lines | ~50mA | Approximate |
| **Total at 3.3V** | **~120mA** | Without SSR switching activity |

### 5V Power Supply Recommendation
- **LM2596HSV-5.0**: 3A max output
- **Input voltage**: 7-40V (use existing 12V/24V furnace supply?)
- **Provides**: 15W at 3A
- **Well above requirements**: System draws <500mA at 5V = 2.5W

---

## Breadboard Test Setup

### Phase 1: GPIO & SSR Control Verification
1. 5x GPIO pins controlled via simple on/off commands
2. Visual feedback LEDs on each SSR input
3. Verify SSR input voltage with multimeter
4. No furnace load connected yet

### Phase 2: Sensor Testing
1. BME280 on I2C bus
2. Display temperature/humidity on LCD
3. Verify I2C communication

### Phase 3: Integration Testing
1. Touch interface for mode/temperature selection
2. SSR control based on sensor readings
3. Simple heating/cooling logic

### Phase 4: Home Assistant Integration
1. WiFi connection
2. MQTT publishing of status
3. Home Assistant service calls for scheduling

---

## Bill of Materials (BOM)

| Qty | Component | Model | Purpose | Notes |
|-----|-----------|-------|---------|-------|
| 1 | ESP32-S3 Display | Waveshare ESP32-S3-Touch-LCD-3.5 | Main Controller | 3.5" LCD, 480x320 |
| 2 | SSR (High Current) | AQV252G | Heat pump, aux heat | 25A AC output |
| 2 | SSR (Low Current) | AQW212EH | Furnace fan, cooling | 8A AC output |
| 1 | Temperature Sensor | BME280 | Temp/Humidity/Pressure | I2C interface |
| 5 | TVS Diode | SMBJ43CA | Output protection | Per SSR output |
| 1 | Buck Converter | LM2596HSV-5.0 | 5V power supply | 3A max |
| 5 | Current Limiting Resistor | 100Ω | GPIO protection | 1/4W, 5% |
| 5 | Filter Capacitor | 1μF | GPIO RC filter | Ceramic or film |
| 2 | I2C Pull-up | 4.7kΩ | I2C bus | If needed |
| Various | Breadboard, Jumpers, Wire | - | Prototyping | - |

---

## References & Links

- [ESP32-S3 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- [Waveshare ESP32-S3-Touch-LCD-3.5 Documentation](https://www.waveshare.com)
- [AQW212EH Datasheet](https://www.aqv.com)
- [AQV252G Datasheet](https://www.aqv.com)
- [BME280 Datasheet](https://www.bosch-sensortec.com)
- [SMBJ43CA Datasheet](https://www.semtech.com)
- [LM2596 Datasheet](https://www.ti.com)

---

## Next Steps
1. Verify GPIO assignments with actual board
2. Create detailed schematic with pull-ups/protection
3. Set up breadboard test circuit
4. Write ESPHome YAML configuration
5. Test GPIO control via ESPHome
