# Heart PCB

A heart-shaped circuit board with 18 red LEDs that blink using an NE555 timer. Designed in KiCad and assembled by hand.

## Photos
![Assembled heart PCB](https://github.com/justinc018/heart-pcb/blob/main/Heart%20PCB.jpg)

![Heart PCB lit up](https://github.com/justinc018/heart-pcb/blob/main/ON%20heart%20PCB.jpg)

## Demo
[Watch the demo video](https://github.com/user-attachments/assets/96577780-173d-4ae9-ba7c-2b333369ce30)

## How it works
The NE555 is wired as an astable oscillator. C1 charges through R1 and R2 and discharges through R2, which sets the blink rate:

**Values:** R1 = 1 kΩ, R2 = 47.5 kΩ, C1 = 10 µF
| Quantity | Formula | Result |
|---|---|---|
| Charge time | 0.693 × (R1 + R2) × C1 | 0.33 s |
| Discharge time | 0.693 × R2 × C1 | 0.33 s |
| Time per blink | sum of both | 0.66 s |
| Frequency | 1 / time per blink | 1.5 Hz |

## Bill of materials
| Ref | Part | Part number | Qty |
|---|---|---|---|
| U1 | NE555P timer, DIP-8 | NE555P | 1 |
| U1 socket | 8-pin solder socket | ED90048-ND | 1 |
| R1, R3–R11 | 1 kΩ resistor, 1/4 W | 1.0XBK-ND | 10 |
| R2 | 47.5 kΩ resistor, 1/4 W | 47.5XBK-ND | 1 |
| C1 | 10 µF, 25 V radial capacitor | ECA-1EM100-JVP | 1 |
| C2 | 100 nF, 50 V ceramic | 1C20Z5U104M050B | 1 |
| C3 | 10 nF, 50 V ceramic | 1C20Z5U103M050B | 1 |
| D1–D18 | Ultra-bright red LED, 3 mm, 626 nm | HLMP-EG3H-VX0DD | 18 |
| J1 | Strip header (36-pin stock) | 78511-236 | 1 |
| Battery clip | 9 V battery clip | 232 | 1 |
| Battery | 9 V alkaline | PC1604 | 1 |
| SW1 | SPDT slide switch, 2.00 mm pitch | C&K OS102011MS2QN1 | 1 |

## Design and assembly
2-layer board, about 70 × 64 mm, with a ground pour on the back and three M3 mounting holes.

![Schematic](https://github.com/justinc018/heart-pcb/blob/main/Heart%20PCB%20Schematic.jpg)
![PCB layout](https://github.com/justinc018/heart-pcb/blob/main/Heart%20PCB%20Layout.jpg)

## Testing
Calculated blink period: 0.66 s (1.5 Hz)
Measured from video: 0.70 s (1.4 Hz), one cycle
Difference: about 6%, likely due to component tolerance
and timing resolution

https://github.com/user-attachments/assets/6ee67b8c-af56-43e7-a2a3-03f46d39b468



## What I learned
- How an NE555 astable circuit uses RC charging and discharging
  to set a blink rate.
- How to take a board from a KiCad schematic and layout to a
  soldered assembly.
- How to check a design against reality: I calculated a 0.66 s
  blink period and measured 0.70 s from video.
- Troubleshooting: four LEDs did not light. 

## Next revision
- **More secure battery connection:** replace the header connection
  with a locking connector or an on-board battery holder, so it
  can't pull loose.
- **Adjustable blink speed:** add a potentiometer with a knob in
  series with R2 to change the blink rate.
