# NFC Business Card PCB

## Images

| Front | Back |
|---|---|
| ![PCB Front](./assets/PCB_Front.png) | ![PCB Back](./assets/PCB_Back.png) |

| PCB Layout | Schematic |
|---|---|
| ![PCB Design](./assets/PCB_Design.png) | ![Schematic](./assets/Schematic.png) |

## Bill of Materials
 
| Qty | Designator | Part | Value |
|:---:|:---:|---|:---:|
| 1 | U1 | NXP NT3H2111W0FHKH — NFC tag IC | — |
| 1 | C1 | Capacitor | 220nF |
| 1 | R1 | Resistor | 47Ω |
| 1 | D1 | LED | — |
 
Full machine-readable BOM: [`bom.csv`](./bom.csv)
 
## Project Files
 
- `NFC-business-card-PCB.kicad_pro` — KiCad project file
- `NFC-business-card-PCB.kicad_sch` — Schematic
- `NFC-business-card-PCB.kicad_pcb` — PCB layout (with antenna)
- `libraries/` — Custom footprints and symbols (NFC antenna, NXP SOT902-3 footprint)
- `NFC_business_card_PCB.zip` — Packaged project archive
 
## What It Can Do
 
Tap the card on a phone → the phone's NFC prompt pops up → it opens whatever was written to the chip, e.g. a link to your website or your WiFi credentials.
