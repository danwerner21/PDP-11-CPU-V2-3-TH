# Modular PDP-11/Hack CPU V2-3TH — Through-Hole Revision

A through-hole, hand-solderable revision of the **Modular PDP-11/Hack CPU board V2-3**: a DCJ11-based PDP-11 single-board computer for the QBUS64 backplane.

## Attribution

This board is derived from the **PDP-11/Hack CPU board V2-3, designed by Peter Schranz (cbscpe)**. The architecture, the DCJ11 interface, the bus interface, the on-board I/O design, and the CPLD logic (`PDP11V23-01.PLD`) are his work. All credit for the original design belongs to him.

The through-hole revision (V2-3TH) was made by **Dan Werner**. It changes the packaging and component selection and makes the CPLD changes needed to fit a through-hole package. The board's function is unchanged.

The CPLD design file is licensed under the **GNU General Public License v3.0 or later**, as stated in the original source (Copyright (C) 2026 Peter Schranz). The modified file (`PDP11V23-02.PLD`) keeps the original copyright notice and license, and its header records the changes made. See `LICENSE` for the full GPL text.

> If you use or adapt this design, please keep this attribution and credit Peter Schranz's original PDP-11/Hack project.

## Features

- **CPU:** DEC DCJ11 (PDP-11 instruction set, 22-bit addressing)
- **Memory:** 4 MB static RAM (8 × AS6C4008, 512K × 8)
- **Boot ROM:** 2 × 28C64 EEPROM (16 KB), write-enable controlled by software
- **Serial:** two DLV11-compatible serial lines (2 × DC319), console and SLU
- **Line time clock:** KW11-L compatible, 50/60 Hz selectable
- **Time-of-year clock:** DS1315 with battery backup (the board identifies itself as an 11/93 when the TOY clock is fitted)
- **Power-up configuration and maintenance registers**
- **Glue logic:** one Atmel/Microchip ATF1508AS CPLD (PLCC-84, socketed, JTAG-programmable)
- **Bus:** QBUS64 (DIN 41612), including DMA and interrupts
- **Through-hole only:** every part can be hand-soldered

## Changes from the original V2-3

| Area | Original V2-3 | V2-3TH |
|---|---|---|
| CPLD | ATF1508AS TQFP-100 | ATF1508AS PLCC-84 in a socket (pin count reduced from 78 to 62, see below) |
| RAM | 2 × CY62167GN (TSOP/BGA), battery-backed | 8 × AS6C4008 (DIP-32), **not battery-backed** |
| RAM decode | In CPLD (CEL/CEU) | 74HCT138 bank decoder + 2 × 74LS32 byte-lane enables; CPLD provides a single MEMCE |
| Reset / supervisor | MAX807 (SOIC) | DS1233-5 (TO-92) |
| 3.3 V regulator | LM1117 (SOT-223) | LM1117T-3.3 (TO-220) |
| RTC | DS1315S (SOIC) | DS1315 (DIP-16) |
| Oscillator | SMD oscillator | Universal 14/8-pin DIP oscillator footprint |
| Passives | SMD | Through-hole |

### CPLD pin reduction

The PLCC-84 package has 64 usable I/O pins with JTAG enabled, but the original design used 78. These functions moved out of the CPLD into small standard logic chips, or were dropped because the RAM is no longer battery-backed:

| Removed from CPLD | Now handled by |
|---|---|
| HALT / BRKIRQC | Jumper J2 (DC319 break → HALT, or HALT held low) |
| IRQ1 = BIRQ5 | 74HCT00 gate |
| IRQ0 (BIRQ4 + on-board) | 74HCT00 gate: IRQ0 = NAND(/ONBIRQ, /BIRQ4) |
| /BINIT | 2 × 74LS38 open-collector gates in parallel, driven by INIT |
| TOYD | DS1315 D/Q connected directly to DAL8 |
| DAL13–15 | 74LS126 drives zeros when DALOE is active |
| BA21 / DAL21 | A21 latched in spare bits of the address latches; BA21 driven by a 74LS126 gate |
| CEL / CEU | Single MEMCE + external 74HCT138 decoder |
| MISS | Not needed with 4 MB fitted; pulled up |
| PWRF / PFO / BATTOK | Power-fail and battery-backed restart removed; PWRF pulled up |

The CPLD logic is unchanged apart from these changes and one fix: CONT is now asserted for memory writes and read-modify-write cycles across the full 4 MB (in the original Rev 02 file, accesses above 2 MB timed out).

## I/O map

| Device | Address (octal) | Vector |
|---|---|---|
| Console (DC319) | 177560–177566 | 060 / 064 |
| Serial line unit (DC319) | 176500–176506 | 300 / 304 |
| Line time clock (KW11-L) | 177546 | 100 |
| Time-of-year clock (DS1315) | 177526 | — |
| Maintenance register | 177750 | — |
| Boot ROM | 173000–173777, 165000–165777 | — |

At power-up the board starts in console ODT (power-up mode 01).

## Jumpers and headers

| Ref | Function |
|---|---|
| J2 | HALT source: 2–3 = DC319 BREAK halts the CPU; 1–2 = HALT disabled (held low) |
| JP7 | Remote reset: connect a normally-open switch (parallel to SW3) |
| SW3 | On-board reset button |
| JP1 | Connects the TOY clock battery to the bus VBAT line |
| JP2 | Line-clock source for the CPLD: on-board LTC or bus BEVENT |
| JP6 | Line-clock frequency: 50 Hz or 60 Hz |
| JP3 / JP4 | +5 V on the serial header for the SLU / console |
| J10 / J11 | Baud rate selection for the console / SLU |
| J3 | CPLD JTAG programming header (10-pin) |

## Building

### Notes on parts

- **DS1233:** use the **DS1233-5** (TO-92 pinout 1 = GND, 2 = RST, 3 = VCC). The DS1233**M** has a different pinout.
- **Oscillator (P14):** a full-size 14-pin can or a half-size 8-pin can. Fit the half-size part at the pin-1 end of the footprint.
- **ATF1508AS:** use the **ATF1508AS-10JU84** (PLCC-84) in a through-hole PLCC socket.
- **U20 must be a 74HCT00, not a 74HC00.** The bus lines are terminated to 3.3 V, which is below the HC logic-high threshold.

### Compiling the CPLD

The CPLD source is in `CPLD source/PDP11V23-02.PLD`. Compile it with WinCUPL:

```
cupl  PDP11V23-02.PLD            (or Run → Device Dependent Compile in WinCUPL)
fit1508 PDP11V23-02.tt2 -CUPL -dev P1508C84 -JTAG ON
```

Pins are locked (`preassign = KEEP`). Keep `-JTAG ON`, or the chip can't be reprogrammed in-circuit.

### Programming the CPLD

Program the ATF1508 in-circuit through J3, with the board powered from a bench 5 V supply (not in the backplane):

- **Microchip ATDH1150USB** (or a compatible cable) with ATMISP 7: create a one-device chain (ATF1508AS, Program/Verify), select the `.jed` file, and run it.
- **Generic JTAG adapter** (USB Blaster, FT232H) with OpenOCD: have ATMISP write an SVF file, then play it with OpenOCD's `svf` command.

## Bill of materials

Compiled from the V2-3TH Rev 1 schematic (2026-11-29). All parts are through-hole. Check quantities against your KiCad BOM export before ordering.

### Integrated circuits

| Qty | Reference | Part | Package | Notes |
|---|---|---|---|---|
| 1 | U3 | DCJ11 | DIP-60 | DEC J-11 CPU; socket recommended |
| 1 | U5 | ATF1508AS-10JU84 | PLCC-84 | In a through-hole PLCC-84 socket |
| 8 | U4, U24–U30 | AS6C4008-55PCN | DIP-32 (600 mil) | 512K × 8 SRAM |
| 2 | U1, U2 | KM28C64A (or AT28C64B) | DIP-28 (600 mil) | 8K × 8 EEPROM, boot ROM |
| 2 | U7, U8 | DC319 | DIP-40 | DLART, console and SLU |
| 1 | U15 | DS1315-5+ | DIP-16 | Time-of-year clock |
| 4 | U6, U13, U16, U19 | 74HCT574 | DIP-20 | Address latches |
| 2 | U10, U11 | 74HCT652 | DIP-24 | Bus transceivers |
| 1 | U23 | 74HCT138 | DIP-16 | RAM bank decoder |
| 1 | U20 | **74HCT00** | DIP-14 | Must be HCT, not HC |
| 1 | U21 | 74LS38 | DIP-14 | /BINIT open-collector driver |
| 1 | U22 | 74LS126 | DIP-14 | DAL13–15 / BA21 drivers |
| 2 | U31, U32 | 74LS32 | DIP-14 | RAM byte-lane enables |
| 1 | U34 | 74LS14 | DIP-14 | MR reset buffer |
| 1 | U17 | 74HC93 | DIP-14 | DC319 baud clock ÷8 |
| 1 | U33 | **DS1233-5** | TO-92 | Reset supervisor (not DS1233M) |
| 1 | U12 | LM1117T-3.3 | TO-220 | 3.3 V bus termination supply |

### Crystals and oscillators

| Qty | Reference | Part | Notes |
|---|---|---|---|
| 1 | Y1 | 18 MHz crystal | HC-49, DCJ11 clock |
| 1 | P14 | 4.9152 MHz oscillator | Full-size (14-pin) or half-size (8-pin) can; fit a half-size part at the pin-1 end |
| 1 | Y3 | 32.768 kHz crystal | Watch crystal for the DS1315 (6 pF load) |

### Capacitors

| Qty | Reference | Value | Notes |
|---|---|---|---|
| 38 | C3, C4, C6, C7, C11, C12, C14–C33, C46–C56, C59 | 100 nF | Ceramic, 0.1" pitch, decoupling |
| 13 | C13, C34–C45 | 4.7 µF | Ceramic or tantalum; C13 is the LM1117 output capacitor |
| 2 | C1, C2 | 68 pF | Ceramic, crystal load |
| 1 | C57 | 10 nF | Ceramic, reset filter |

### Resistors (1/4 W)

| Qty | Reference | Value | Notes |
|---|---|---|---|
| 13 | R6, R7, R9–R11, R13–R17, R19, R20, R28 | 120 Ω | Bus terminators to VDD (3.3 V) |
| 8 | R3, R4, R5, R12, R18, R21, R26, R27 | 1 kΩ | DCJ11 pull-ups/pull-downs |
| 2 | R2, R8 | 330 Ω | LED current limit |
| 1 | R1 | 1 MΩ | Crystal bias |

### LEDs, switches and battery

| Qty | Reference | Part | Notes |
|---|---|---|---|
| 2 | D1, D2 | LED, 3 or 5 mm | D1 = ODT indicator, D2 = power |
| 1 | SW3 | Tactile pushbutton, 6 mm | Reset |
| 1 | BT1 | Coin cell + through-hole holder | TOY clock backup; size depends on the holder footprint |

### Connectors and jumpers

| Qty | Reference | Part | Notes |
|---|---|---|---|
| 1 | J1 | DIN 41612 connector, rows a + c | QBUS64 bus connector |
| 1 | J3 | 2×5 pin header, 0.1" | CPLD JTAG |
| 1 | J13 | 2×4 pin header, 0.1" | Serial ports |
| 2 | J10, J11 | 2×3 pin header, 0.1" | Baud rate selection |
| 1 | J2 | 1×3 pin header, 0.1" | HALT source |
| 1 | JP7 | 1×2 pin header, 0.1" | Remote reset switch |
| — | — | Jumper shunts | For J2, J10 and J11 as configured |
| — | JP1, JP2, JP3, JP4, JP6 | Solder jumpers | PCB pads only, no part |

### Sockets and hardware

| Qty | Part | For |
|---|---|---|
| 1 | PLCC-84 through-hole socket | U5 (required) |
| 1 | DIP-60 socket | U3 (recommended) |
| 2 | DIP-40 socket | U7, U8 (recommended) |
| 2 | DIP-28 socket, 600 mil | U1, U2 (recommended, ROM updates) |
| 8 | DIP-32 socket, 600 mil | U4, U24–U30 (optional) |
| 2 | Card holder / ejector | H1, H2 |

## Credits

- **Original design, CPLD logic and PDP-11/Hack project:** Peter Schranz (cbscpe)
- **Through-hole revision (V2-3TH):** Dan Werner

## License

The CPLD design files are licensed under the GNU General Public License v3.0 or later. See `LICENSE`.