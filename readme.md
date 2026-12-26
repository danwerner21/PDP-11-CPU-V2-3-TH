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

At power-up the board starts in console ODT (power-up mode 01). The boot ROM is started from there: see "Bring-up and checkout".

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
- **Xilinx Platform Cable USB II (DLC10)** with iMPACT: play the same SVF file, as described below. This method has been used to program and verify this board.

#### Using a Xilinx DLC10

Connect the DLC10 to J3 with its flying leads (its 2 mm ribbon cable does not fit J3). Go by the signal names printed on the lead adapter:

| DLC10 lead | J3 pin |
|---|---|
| VREF | 4 (VCC, required) |
| GND | 2 or 10 |
| TCK | 1 |
| TDO | 3 |
| TMS | 5 |
| TDI | 9 |

Leave the other leads unconnected. The cable does not power the board. Its LED turns green when it sees the board's 5 V supply on VREF.

1. If iMPACT runs in the ISE 14.7 VirtualBox VM, shut the VM down and select the **USB 2.0 (OHCI + EHCI)** controller in its USB settings. With the USB 1.1 controller the chip was detected, but programming failed partway through with `write cmd failed` errors.
2. Start the VM, then plug in the DLC10. It disconnects and reconnects a few times while its firmware loads. `lsusb` in the VM should then show `03fd:0008`.
3. In iMPACT, open **Boundary Scan** and run **Initialize Chain**. It should find exactly one unknown, non-Xilinx device. Cancel the prompt for a BSDL file.
4. Set the TCK speed to 750 kHz in **Output → Cable Setup**.
5. Select the unknown device and remove it with the red X in the toolbar.
6. Right-click the empty area, choose **Add Xilinx Device**, and select `CPLD source/PDP11V23.SVF`.
7. Right-click the SVF and choose **Execute XSVF/SVF**. The file erases, programs and verifies the chip, and must end with `Play svf succeeded`. The delays in the file alone take 12 seconds, and a good run took 18.

If the CPLD source changes, export a new SVF from the new `.jed` file with ATMISP 7 first.

| Problem | Likely cause |
|---|---|
| iMPACT reports 30 or more UNKNOWN devices | TDO reads as a constant 0: a wiring or socket fault, or a CPLD that does not respond to JTAG |
| VirtualBox says the cable is busy, or can't attach it | Unplug the DLC10 until its LED goes dark, then plug it back in with the VM running |
| `write cmd failed` during programming | USB connection fault: check that the VM uses the USB 2.0 controller, re-plug the cable, and run the SVF again |

## Backplane slot and bus grants

Put this board in **slot U9** of the [QBUS64 backplane](https://github.com/danwerner21/QBUS64-TH), the slot furthest from the power connector. Put the other cards in U10, U11 and so on, with no gaps. In any other slot, backplane jumpers JP3 and JP4 must be closed. The backplane readme explains the grant chain in full.

This board is the start of both grant chains:

| Signal | Pin | Driven when |
|---|---|---|
| BDMGO | A17 | A card has requested DMA (BDMR) and the CPU reaches a cycle it can give up. It is held until a card answers with BSACK |
| BIAKO | C16 | The CPU acknowledges an interrupt, and neither of the on-board serial lines claims it |

The board does not connect the grant inputs (A12 and C11), so it can't sit in the middle of a chain.

- **Interrupt priority:** the on-board serial lines come first, then the cards in chain order. BIRQ4 and BIRQ5 are supported. BIRQ6 is not connected to the CPU.
- **Mixed levels:** both levels share one grant, so a card on BIRQ5 should be closer to the CPU than cards on BIRQ4.
- **An unanswered grant does not stop the CPU for good.** The CPLD ends the cycle after about 13 µs. The request is still there, so the CPU will grant it again and again: the disk waits, or the system runs very slowly or appears stuck. This is based on the CPLD source and has not been tested.

## PCB versions

| Version | Silkscreen label | Fabrication files | U17 |
|---|---|---|---|
| V1.0 | **v1.1.0**, 11/29/2026 | `hardware/gerberV1.zip` | Wrong footprint, needs the workaround below |
| V1.1 | **v1.1.1**, 12/25/2026 | `hardware/gerberV1.1.zip` | Corrected |

Go by the label printed on the board: the board marked v1.1.0 is the **first** version. No other parts or connections changed between the two. Order new boards from `gerberV1.1.zip`.

## Known issues

- **V1.0 boards only (marked v1.1.0): U17 (74HC93) has the wrong footprint.** That PCB has a 10-pin footprint for this 14-pin part, and its ÷8 output is not connected, so the DC319s get no baud clock. Workaround: leave U17 off the board and wire a 614.4 kHz oscillator (4.9152 MHz ÷ 8) to the net joining U7 pin 32 and U8 pin 32. V1.1 boards have the correct 14-pin footprint: fit U17 and the 4.9152 MHz oscillator (P14) as normal.
- **All boards: the CPU can power up with its cache bypass set.** The cache control register (17777746) reads `001000` after power-on. The CPLD can't finish memory reads in that state, so every RAM location shows `?` in ODT. Clear the register once after each power-on, as described below. The boot ROM does this itself.

## Bring-up and checkout

Work through the steps in order: each one relies on the ones before it. All numbers are octal unless marked otherwise.

You need a bench 5 V supply, a multimeter, a serial terminal (a TTL-level USB adapter will do), and an EEPROM programmer for the 28C64s. A scope helps if something goes wrong.

### 1. Before the first power-up

1. Program the CPLD (see above).
2. Fit J2 on **1–2**, so that a serial break can't halt the CPU. With J2 open, the HALT input floats and programs don't run.
3. Leave the boot ROMs (U1, U2) out. They aren't needed until step 6.
4. Connect the terminal to the console pins of J13, and set it to the rate selected on J10:

| J13 pin | Signal |
|---|---|
| 1, 2 | GND |
| 3 | Console transmit (to the terminal's RX) |
| 5 | Console receive (from the terminal's TX) |
| 4 / 6 | Second serial line, transmit / receive |

### 2. Console ODT

Apply power. Check for 5 V at the chips, then look for the `@` prompt on the terminal. D1 lights as soon as power is applied, so it does not show that ODT is running.

In ODT, type an address followed by `/` to read a location. Then type a new value and press Enter to change it, or press Enter alone to leave it. Press Line Feed (Ctrl-J) instead of Enter to open the next location.

Read the maintenance register:

```
@17777750/000123
```

This shows that the CPU, the console and the CPLD are working.

> `/` takes a full 22-bit address, so I/O page registers need the leading `17`: `17777750`, not `177750`. `G` takes a 16-bit address.

### 3. Cache control register

```
@17777746/001000 0
@17777746/000000
```

If it reads anything other than `000000`, write `0`. The value survives a reset with SW3, but not a power cycle.

### 4. RAM

Address bits A4 and A21 select one of four chip pairs. Write a different value to each of these addresses **first**, then read them all back:

| Address | Low byte | High byte |
|---|---|---|
| 1000 | U4 | U27 |
| 1020 | U24 | U28 |
| 10001000 | U25 | U29 |
| 10001020 | U26 | U30 |

Reading a location straight after writing it proves little, because a chip that is wrongly selected can still look correct.

### 5. Running a program

This program prints `A` continuously. Enter it at 1000:

| Address | Value |
|---|---|
| 1000 | 105737 |
| 1002 | 177564 |
| 1004 | 100375 |
| 1006 | 112737 |
| 1010 | 000101 |
| 1012 | 177566 |
| 1014 | 000771 |

Start it with `1000G` and stop it with SW3. If ODT returns at once with `001000`, the HALT input is active: check J2.

### 6. Boot ROM

The boot ROM is in `software/bootrom`. Program the two 28C64s, selecting the exact part in the programmer software, and verify them:

| Socket | File |
|---|---|
| U1 (low byte) | `U1-low.bin` |
| U2 (high byte) | `U2-high.bin` |

Fit them with the power off, then check in ODT:

```
@17765000/005037
@17773000/005000
```

`017412` and `000012` mean that U1 and U2 are swapped.

Start the menu:

```
@165000G
PDP-11/Hack V2-3TH
0-3=DU L=DL T=RAM O=ODT>
```

| Key | Action |
|---|---|
| `0`–`3` | Boot that DU unit (MSCP controller at 172150) |
| `L` | Boot DL0 (RL11/RLV12 controller at 174400) |
| `T` | RAM test |
| `O` | Halt to ODT; the address printed is where the ROM halted. `P` returns to the menu |

`173000G` boots DU0 directly. The board always starts in ODT, so one of these commands is needed after power-on.

To change the ROM, edit `boot.mac` and run `perl mkrom.pl boot.mac`. It writes new `.bin` files and a listing.

### 7. Full RAM test

Press `T` in the menu. Each `.` is one good pass over all the RAM above the first 8 KB. Any key ends the test after the current pass. Let it run for at least 10 passes.

On an error it halts to ODT. R2 to R4 then hold the test-window address, the expected value and the actual value. R1 holds the block: the physical address is R1 × 100 + (R2 − 140000).

`software/memtest-cr.odt` is the same kind of test in a form that can be sent to ODT from a terminal, for use without the ROMs. Start it with `1000G`.

### 8. Line clock

Bit 7 of 17777546 is set by each clock tick and stays set until the register is written, so repeated `000200` readings are normal. To see the clock run, enter this at 1000 and start it with `1000G`:

```
012701 000074 005037 177546 105737 177546
100375 077106 112737 000056 177566 000764
```

It prints a `.` every 60 (decimal) ticks: once a second with JP6 set to 60 Hz. For 50 Hz, use `000062` as the second word. Stop it with SW3.

### 9. Boot without a disk controller

With no disk controller fitted, press `0` in the menu:

```
0-3=DU L=DL T=RAM O=ODT> 0 no device 172150
```

The menu should then return. This shows that the CPU recovers when nothing answers on the bus, and completes the checkout of the board on its own.

### 10. Boot from disk

The boot ROM has been written for the [DISKEmu64 v1.1-TH](https://github.com/danwerner21/DISKEmu64-v5-1a-TH) disk emulator card. Put it in the next slot along the grant chain (see "Backplane slot and bus grants"). Bring that card up by following its own readme, then press `0` to boot DU0. Leave the card's own boot ROM disabled, because this board always answers at 173000–173777 itself.

| Boot message | Meaning |
|---|---|
| ` no device <address>` | Nothing answered at the controller's address |
| ` timeout <SA>` | The controller answered but did not finish in time (about 20 seconds) |
| ` error <SA>` | The controller reported an error in its SA register |
| ` status <code>` | The disk command failed with this MSCP status, for example because no disk is attached |
| ` not bootable` | The disk was read, but block 0 holds no boot code |

### Troubleshooting

| Problem | Check |
|---|---|
| No `@` prompt | The 614.4 kHz baud clock at pin 32 of U7 (on a V1.0 board, see Known issues), the J10 rate, and transmit and receive swapped at J13 |
| `?` when reading RAM, but 17777750 reads correctly | 17777746 must be `000000` (step 3) |
| Low bytes right, high bytes wrong | U32 (74LS32). At the `@` prompt all the RAM chip selects should be above 3 V. An output stuck low keeps one RAM chip selected all the time |
| Low bytes wrong, high bytes right | The same check on U31 |
| Correct in ODT, but programs stop at their first address | J2 is open: fit it on 1–2 |
| A card's registers can be read, but its DMA or interrupts fail | The grant chain: slot order, no empty slots, and JP3 and JP4 on the backplane |
| `165000/` in ODT shows random values | That address is RAM. Use `17765000/` |

### Status

Steps 1 to 7 and step 9 have been completed on a V1.0 board, with the U17 workaround. The V1.1 board has not been tested yet, so U17 and P14 have not been proven as the baud clock source. The line clock sets its bit in ODT, but a run of the step 8 program has not been recorded. Booting from disk (step 10), the second serial line and the time-of-year clock have not been tested yet.

## Bill of materials

Checked against the schematic for PCB V1.1 (2026-12-25). All parts are through-hole. Check quantities against your KiCad BOM export before ordering.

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
| 1 | U17 | 74HC93 | DIP-14 | DC319 baud clock ÷8. Leave out on V1.0 boards, see Known issues |
| 1 | U33 | **DS1233-5** | TO-92 | Reset supervisor (not DS1233M) |
| 1 | U12 | LM1117T-3.3 | TO-220 | 3.3 V bus termination supply |

### Crystals and oscillators

| Qty | Reference | Part | Notes |
|---|---|---|---|
| 1 | Y1 | 18 MHz crystal | HC-49, DCJ11 clock |
| 1 | P14 | 4.9152 MHz oscillator | Full-size (14-pin) or half-size (8-pin) can; fit a half-size part at the pin-1 end. On V1.0 boards, see Known issues |
| 1 | Y3 | 32.768 kHz crystal | Watch crystal for the DS1315 (6 pF load) |

### Capacitors

| Qty | Reference | Value | Notes |
|---|---|---|---|
| 31 | C3, C6, C7, C14, C16–C18, C20, C23, C25–C33, C46–C56, C58, C59 | 100 nF | Ceramic, 0.1" pitch, decoupling |
| 11 | C34–C40, C42–C45 | 4.7 µF | Ceramic or tantalum |
| 1 | C13 | 10 µF | Tantalum, LM1117 output capacitor |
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
| 1 | U9 | DIN 41612 connector, rows a + c | QBUS64 bus connector |
| 1 | J3 | 2×5 IDC box header, 0.1", right angle | CPLD JTAG |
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