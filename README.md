# XL4015-BuckConverter-5A-PCB

XL4015-based 5A step-down (buck) DC-DC converter module PCB. Designed in KiCad with full Gerber manufacturing files and datasheets. Adjustable output voltage with high efficiency.

## Features

- XL4015 high-efficiency PWM buck converter IC
- Input: 8V–36V DC
- Output: 1.25V–32V DC (adjustable via potentiometer)
- Maximum output current: 5A continuous
- High efficiency: up to 96%
- Short circuit and thermal protection
- 2-layer PCB with Gerbers ready for manufacturing
- Full datasheet package included

## Hardware Used

| Component | Description |
|-----------|-------------|
| XL4015 | 5A 180kHz step-down DC-DC converter |
| Inductor (68µH) | Power storage element |
| Schottky diode (SS54) | Freewheeling diode |
| Electrolytic capacitors | Input/output filtering |
| 10kΩ potentiometer | Output voltage adjustment |
| Feedback resistors | Voltage divider for VOUT |

## Software Used

- KiCad 7/8 (PCB + Schematic design)

## PCB Preview

See `images/XL4015-DC-DC-Buck-Converter-Schematic.png` for reference schematic.
See `Buck-Converter-Module-Gerber-File/` for manufacturing files.

## Folder Structure

```
XL 4015/
├── README.md
├── .gitignore
├── XL4015-DC-DC-Buck-          KiCad project (.pro, .sch, .pcb)
│   Converter-Schematic/
├── Buck-Converter-Module-       Gerber files for manufacturing
│   Gerber-File/
├── docs/                        Datasheets (XL4015, application note)
└── images/                      Reference schematics and screenshots
```

## Setup Instructions

1. Open `XL4015-DC-DC-Buck-Converter-Schematic/XL4015-DC-DC-Buck-Converter-Schematic.kicad_pro` in KiCad
2. Review schematic for component values
3. Submit `Buck-Converter-Module-Gerber-File/` to PCB manufacturer
4. Solder all SMD components (use hot air rework for XL4015 HSOP-8)
5. Power up with 12V input, adjust potentiometer for desired output voltage
6. Verify output with multimeter before connecting load

## Manufacturing Files

| File | Location |
|------|----------|
| Top copper | `Buck-Converter-Module-Gerber-File/copper_top.gbr` |
| Bottom copper | `Buck-Converter-Module-Gerber-File/copper_bottom.gbr` |
| Solder mask top | `Buck-Converter-Module-Gerber-File/soldermask_top.gbr` |
| Solder mask bot | `Buck-Converter-Module-Gerber-File/soldermask_bottom.gbr` |
| Profile | `Buck-Converter-Module-Gerber-File/profile.gbr` |

## Datasheets

| Document | Location |
|----------|----------|
| XL4015 5A Datasheet | `docs/XL4015-5A-PS (1).pdf` |
| XL4015 Module Datasheet | `docs/XL4015-DC-DC-Module-Datasheet.pdf` |
| Build Guide | `docs/How to Build XL4015 DC DC Buck Converter Module.pdf` |

## Future Improvements

- [ ] Add digital display for output voltage/current readout
- [ ] Add USB-C output port (5V regulated branch)
- [ ] Add current limiting potentiometer
- [ ] Design a 10A version using XL4016
- [ ] Add thermal shutdown LED indicator

## License

MIT License — see LICENSE file for details.

## Author

**ANJAN GANAPATHY K**
Builder | AI + Software + Hardware

GitHub: [ajvizganapathy-pixel](https://github.com/ajvizganapathy-pixel)
