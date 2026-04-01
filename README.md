# NghiPad

![NghiPad Assembly](images/assembly.png)

A custom 3x3 macro pad featuring a rotary encoder, OLED display, and RGB underglow — powered by a Seeed XIAO RP2040. Designed in KiCad with a 3D-printed case.

## Features

- 9 mechanical key switches (MX-compatible) in a 3x3 grid
- Rotary encoder with push button (EC11)
- 0.91" SSD1306 OLED display (128x32, I2C)
- 2x SK6812MINI-E RGB underglow LEDs
- Seeed XIAO RP2040 microcontroller
- QMK firmware support
- 3D-printed case (top plate, switch plate, and base)

## Images

### Schematic

![Schematic](images/schematic.png)

### PCB Layout

![PCB Layout](images/pcb-layout.png)

### Case Design

| Top Plate | Switch Plate | Base |
|:-:|:-:|:-:|
| ![Top](images/case-top.png) | ![Plate](images/switch-plate.png) | ![Base](images/case-bottom.png) |

## Bill of Materials

| Ref | Component | Quantity | Notes |
|-----|-----------|----------|-------|
| U2 | Seeed XIAO RP2040 | 1 | Microcontroller |
| SW1–SW9 | MX-compatible key switches | 9 | Cherry MX / Gateron / etc. |
| SW17 | EC11 rotary encoder | 1 | With push button |
| D1–D9 | 1N4148 diode | 9 | Through-hole |
| D10–D11 | SK6812MINI-E | 2 | RGB LED, reverse-mount |
| O1 | SSD1306 OLED module (0.91", 128x32) | 1 | 4-pin I2C |
| — | MX-compatible keycaps | 9 | 1u |
| — | 3D-printed case | 1 set | Top plate, switch plate, base |
| — | M2 screws + heat-set inserts | 4 | For case assembly |

## Pin Mapping (XIAO RP2040)

| Function | GPIO | XIAO Pin |
|----------|------|----------|
| Column 0 | GP26 | Pin 1 |
| Column 1 | GP27 | Pin 2 |
| Column 2 | GP28 | Pin 3 |
| Row 0 | GP1 | Pin 8 |
| Row 1 | GP2 | Pin 9 |
| Row 2 | GP4 | Pin 10 |
| Encoder A | GP29 | Pin 4 |
| Encoder B | GP0 | Pin 7 |
| OLED SDA | GP6 | Pin 5 |
| OLED SCL | GP7 | Pin 6 |
| RGB Data | GP3 | Pin 11 |

## Firmware

This pad runs [QMK Firmware](https://qmk.fm/). The firmware source lives in:

```
qmk_firmware/keyboards/nghipad/
```

Build and flash:

```bash
make nghipad:default
make nghipad:default:flash
```

## Files

| File | Description |
|------|-------------|
| `MacroPad.kicad_pro` | KiCad project file |
| `MacroPad.kicad_sch` | Schematic |
| `MacroPad.kicad_pcb` | PCB layout |
| `MacroPad.stl` | 3D-printable case model |
| `images/` | Project photos and renders |

## License

This project is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
