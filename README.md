# 6-Digit Electronic Lottery Machine Using Sequential Logic

A pure-hardware **6-digit electronic lottery machine** designed and simulated in **Proteus 8 Professional (ISIS Schematic Capture)** and implemented on solderless breadboards. Built using standard **+5V TTL sequential and combinational logic**—no microcontrollers or firmware required.

![Proteus 8 Professional](https://img.shields.io/badge/Simulation-Proteus%208%20Professional-blue)
![Logic Family](https://img.shields.io/badge/Logic-+5V%20Standard%20TTL-green)
![Total Parts](https://img.shields.io/badge/BOM-67%20Parts-orange)

---

## Features

- **6-Digit Random Output (`000000`–`999999`):** Six independent decimal channels driven by a high-frequency **555 timer** clock.
- **Pure-Hardware Logic:** Uses discrete **74LS90** BCD decade counters, **7447** BCD-to-7-segment decoders, and gating/control logic (**74LS393**, **74LS08**, **74LS00**).
- **Audio Draw Alert:** Integrated NPN transistor driver (`Q3`) and active piezo buzzer (`BUZ1`) for audible confirmation during draw/latch events.
- **User Controls:** Hardware controls for **Start/Run**, **Stop/Latch**, and **Reset** (clears all six digits to `000000`).
- **Protected Display Stage:** Six common-anode 7-segment LED displays driven through forty-two **220 Ω** current-limiting resistors.

---

## System Architecture

```text
[+5V DC Supply] ──► [U1: 555 Clock] ──► [Control & Gating: U10 (74LS393), U15 (74LS08), U16 (74LS00)]
                                                      │                                      │
                        [Q3 NPN ──► BUZ1 Buzzer] ◄────┘                                      ▼
                    [6× 74LS90 BCD Counters] ──► [6× 7447 Decoders] ──► [42× 220 Ω] ──► [6× 7-Segment LEDs]

```
## 👤 Author
**Kenneth T. Parungao**  
- **Institution:** Southern Leyte State University  
- **Program:** Bachelor of Science in Computer Engineering (BSCpE)  
- **GitHub:** [@Alice20054](https://github.com/Alice20054)  
- **Repository:** [Lottery-Picker-Schematic-Proteus](https://github.com/Alice20054/Lottery-Picker-Schematic-Proteus)
