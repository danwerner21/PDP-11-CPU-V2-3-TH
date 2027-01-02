# Modular PDP-11/Hack CPU V2-3TH — Through-Hole Revision

A through-hole, hand-solderable revision of the **Modular PDP-11/Hack CPU board V2-3**: a DCJ11-based PDP-11 single-board computer for the QBUS64 backplane.

![PDP-11](images/pdp11.jpg)

## Attribution

This board is derived from the **PDP-11/Hack CPU board V2-3, designed by Peter Schranz (cbscpe)**. The architecture, the DCJ11 interface, the bus interface, the on-board I/O design, and the CPLD logic (`PDP11V23-01.PLD`) are his work. All credit for the original design belongs to him.

The through-hole revision (V2-3TH) was made by **Dan Werner**. It changes the packaging and component selection and makes the CPLD changes needed to fit a through-hole package. The board's function is unchanged.

The CPLD design file is licensed under the **GNU General Public License v3.0 or later**, as stated in the original source (Copyright (C) 2026 Peter Schranz). The modified files (`PDP11V23-02.PLD` and later) keep the original copyright notice and license. The file header records the changes made for the through-hole board; the later changes are described under "Compiling the CPLD". See `LICENSE` for the full GPL text.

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
| J3 | CPLD JTAG programming header (10-pin). Before PCB V1.2 the JTAG inputs have no resistors: see "V1.0 and V1.1 boards: TCK, TMS and TDI" under Known issues |

## Building

### Notes on parts

- **DS1233:** use the **DS1233-5** (TO-92 pinout 1 = GND, 2 = RST, 3 = VCC). The DS1233**M** has a different pinout.
- **C57 (reset capacitor):** fit **470 pF**. The schematics and boards before V1.2 say 0.01 uF, which is wrong. Anything from 220 pF to 1 nF works. The DS1233 only pulls reset high through a weak internal resistor (about 5k), so a larger capacitor makes reset rise slowly and the DCJ11 starts unreliably. On the first board a 100 nF part (marked 104) was fitted by mistake and only 6 of 20 resets reached ODT; with 470 pF, 20 of 20 did.
- **Oscillator (P14):** a full-size 14-pin can or a half-size 8-pin can. Fit the half-size part at the pin-1 end of the footprint.
- **ATF1508AS:** use the **ATF1508AS-10JU84** (PLCC-84) in a through-hole PLCC socket.
- **U20 must be a 74HCT00, not a 74HC00.** The bus lines are terminated to 3.3 V, which is below the HC logic-high threshold.

### Compiling the CPLD

The current CPLD source is `CPLD source/PDP11V23-08.PLD`. Compile it with WinCUPL:

```
cupl  PDP11V23-08.PLD            (or Run → Device Dependent Compile in WinCUPL)
fit1508 PDP11V23-08.tt2 -CUPL -dev P1508C84 -JTAG ON
```

| File | Difference |
|---|---|
| `PDP11V23-02` | First through-hole version |
| `PDP11V23-03` | DV ends with SCTL when the CPU reads its power-up setup word, so the data is still valid when DV ends, as the DCJ11 manual requires. The pins are the same |
| `PDP11V23-04` | **Trial, not yet run on a board.** Finishes memory reads while the cache is bypassed or cache misses are forced. The pins are the same. See below |
| `PDP11V23-05` | `-03` plus a filter on BSACK, needed for reliable DMA. The pins are the same. Has the memory write fault described below |
| `PDP11V23-06` | **Trial, not yet run on a board.** `-04` plus the same BSACK filter. Has the memory write fault described below |
| `PDP11V23-07` | `-05` plus a fix for writes that the CPU has cancelled. The pins are the same. Has the DMA address fault described below |
| `PDP11V23-08` | **Use this one.** `-07` plus a fix for DMA reads from the wrong address. The pins are the same. See below |

The board has run with `-02`, `-03`, `-05`, `-07` and `-08`. `-03` was made while looking for the cause of unreliable resets, but it did not cure them: the cause was C57 (see "Notes on parts"). The comment header inside `-02` and `-03` says "Revision 03", so go by the file name.

**Why `-05`:** in the earlier versions, the CPU ended a DMA transfer as soon as it saw BSACK false for a single clock. When a disk card drives many address lines low at once, noise can cause that, and the card then waits forever for a reply. The result was disk errors, `?MON-F-Inv chan` and wrong data in RT-11. In `-05`, BSACK must be false for three clocks. With the disk card's `burst` test, writes to 177766 failed about once in 12 passes before the change, and not once in 262,144 passes after it. Use `-05` or later with any card that uses DMA.

**Why `-07`:** when a program writes to memory it may not use, the DCJ11 cancels the write and traps. The DCJ11 User's Guide says such a reference must not be completed by the system interface. In all earlier versions the write still reached RAM. In a test program on the CPU V2-3TH, 11 of 13 kinds of forbidden write trapped correctly but changed memory anyway. 2.11BSD relies on such traps to enlarge a program's stack, and its programs crashed. In `-07`, WE also needs ABORT to be inactive. All 13 writes are now blocked, and the crashes are gone. `-04` and `-06` do not have this fix yet.

**Why `-08`:** during DMA, U13 passes address bits A16–A21 from the bus to the RAM. The CPLD turns U13 off when it sees BDIN, and keeps it off until the end of the cycle. Earlier versions accepted BDIN even before BSYNC. The likely trigger is a short noise pulse on BDIN while the disk card pulls many address lines low at once; the pulse itself has not been measured. U13 then turned off too early, and the RAM was read with the new A0–A15 but the old A16–A21. The disk card's replies to the CPU went to the wrong place in memory. In `-08`, BDIN counts only after BSYNC has been present for a full clock. In a test on the CPU V2-3TH with the disk card firmware's workaround turned off, `-07` lost 52 replies in about 22,000 disk reads, and `-08` lost none in 44,800. The first DMA write after power-on, which could be lost before, was right in three of three tries.

**When to use `-06`:** keep `-08` unless a program needs the change that was first made in `-04`. `-06` does not have the `-07` and `-08` fixes, so don't use it with 2.11BSD. With `-02`, `-03`, `-05`, `-07` and `-08`, every memory read times out while the cache control register (17777746) has bit 9 (bypass) or bits 2 or 3 (force miss) set. The same should happen for a page whose descriptor has bit 15 (bypass) set. The signs are:

- `?` for every RAM address in ODT.
- A program that hangs as soon as it writes to 17777746. The memory test `MEMX` V1.41 does this, because it writes `14`.

`-04` adds one term to CONT, which ends such a read after 8 clocks. It is used only when no DMA was granted in that cycle. In simulation of the compiled logic, ordinary cycles are identical to `-03`, forced-miss reads finish without a time-out, and no DMA is cut short. The simulation does not prove the timing on a real board.

`-06` was compiled and fitted with the same pins, but has not been simulated or run.

To try it, make an SVF from `PDP11V23-06.jed` with ATMISP 7 and program it as described below. Then, in ODT, write `14` to 17777746 and read a few RAM addresses: they must show data, not `?`. Write `0` back, then repeat the checkout steps. To go back, play `PDP11V23-08.SVF`.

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
6. Right-click the empty area, choose **Add Xilinx Device**, and select `CPLD source/PDP11V23-08.SVF`. (`PDP11V23-07.SVF`, `PDP11V23-05.SVF`, `PDP11V23-03.SVF` and `PDP11V23.SVF`, which holds `-02`, are older versions without all the fixes.)
7. Right-click the SVF and choose **Execute XSVF/SVF**. The file erases, programs and verifies the chip, and must end with `Play svf succeeded`. The delays in the file alone take 12 seconds, and a good run took 18.

**V1.0 and V1.1 boards: remove the jumper on J3 pins 1–2 before programming, and put it back afterwards** (see "V1.0 and V1.1 boards: TCK, TMS and TDI" under Known issues). V1.2 boards don't need the jumper.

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

| Version | Silkscreen label | Fabrication files | U17 | Resistors on J3 |
|---|---|---|---|---|
| V1.0 | **v1.1.0**, 11/29/2026 | `hardware/gerberV1.zip` | Wrong footprint, needs the workaround below | None, needs the jumper |
| V1.1 | **v1.1.1**, 12/25/2026 | `hardware/gerberV1.1.zip` | Corrected | None, needs the jumper |
| V1.2 | **v1.2**, 12/31/2026 | `hardware/gerberV1.2.zip` | Corrected | R22, R23, R24 |

Go by the label printed on the board: the board marked v1.1.0 is the **first** version. V1.2 adds three resistors to the JTAG header and corrects the printed value of C57. Nothing else changed between the versions. **Order new boards from `gerberV1.2.zip`,** but first decide on the U13 change described under "Known issues". V1.2 passes the KiCad design checks, but has not been built yet.

## Known issues

- **V1.0 boards only (marked v1.1.0): U17 (74HC93) has the wrong footprint.** That PCB has a 10-pin footprint for this 14-pin part, and its ÷8 output is not connected, so the DC319s get no baud clock. Workaround: leave U17 off the board and wire a 614.4 kHz oscillator (4.9152 MHz ÷ 8) to the net joining U7 pin 32 and U8 pin 32. V1.1 and later boards have the correct 14-pin footprint: fit U17 and the 4.9152 MHz oscillator (P14) as normal.
- **All boards: the CPU can power up with its cache bypass set.** The cache control register (17777746) reads `001000` after power-on. The CPLD (`-02`, `-03`, `-05`, `-07` and `-08`) can't finish memory reads in that state, so every RAM location shows `?` in ODT. Clear the register once after each power-on, as described below. The boot ROM does this itself.
- **V1.0 and V1.1 boards: TCK, TMS and TDI on J3 float when no programmer is connected.** There are no resistors on them. Noise can then clock the CPLD's JTAG logic, which can take its pins away from the design until the next power-off. This was proven on the disk card, which has the same circuit. Workaround: with the power off, fit a jumper on **J3 pins 1–2** (TCK to GND). Never put it on pins 3–4. Remove it before programming. Or solder a 4.7 kΩ resistor between pins 1 and 2 on the back of the board; it can stay there while you program. V1.2 boards have the permanent fix: 4.7 kΩ from TCK to GND (R24), and 10 kΩ from TMS (R23) and from TDI (R22) to VCC.
- **All boards: A16–A21 at the RAM are not driven during the data part of a DMA read.** U13 passes these address bits from the bus to the RAM. Its output enable (pin 1) is on `/OEDAL`, together with the data bus drivers U10 and U11, and `/OEDAL` has to go off while the RAM sends its data. The lines then hold their level only by their own capacitance. This is a separate matter from the fault that `-08` fixes, and `-08` does not change it.
  - **Effect:** no failure is known. 2.11BSD wrote a 164 KB file to disk in each of more than 6,000 copy loops, which the disk card reads from RAM by DMA, and no compare error was reported. Other RAM or latch chips, or a noisier system, could have less margin. The sign would be wrong data on the disk while the disk card's `errors` counters stay at 0.
  - **Existing boards:** leave them as they are.
  - **Planned for the next PCB, not built or tested:** move U13 pin 1 from `/OEDAL` to U5 pin 80, which is unused, and have the CPLD drive that pin low during DMA (`OEXD = DMAACT`, with `PIN 80 = !OEXD`). A trial build of this, `-08` plus that one output, fits the CPLD with all other pins unchanged, but it has not been run and is not in this repository. A solder jumper at U13 pin 1 that can select `/OEDAL` again would give a way back.
  - **A board with this change must not run `-08` or older,** unless such a jumper is set to `/OEDAL`: nothing would drive U13 pin 1. The new CPLD version should also work on boards without the change.
  - **If an existing board ever needs it:** the same change can be made with a wire. If U13 is in a socket, bend its pin 1 out and solder the wire to it. If it is soldered in, cut the single track to pin 1 on the component side. Program the new CPLD version first.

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
 ___ ___  ___     _ _   _____ ___  ___
| _ \   \| _ \___/ / | / / __| _ )/ __|
|  _/ |) |  _/___| | |/ /\__ \ _ \ (__
|_| |___/|_|     |_|_/_/ |___/___/\___|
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

The boot ROM has been written for the [DISKEmu64 v1.1-TH](https://github.com/danwerner21/DISKEmu64-v5-1a-TH) disk emulator card. Put it in the next slot along the grant chain (see "Backplane slot and bus grants"). Bring that card up by following its own readme, then press `0` to boot DU0. "Building disk images" below explains how to make a bootable image. Leave the card's own boot ROM disabled, because this board always answers at 173000–173777 itself.

| Boot message | Meaning |
|---|---|
| ` no device <address>` | Nothing answered at the controller's address |
| ` timeout <SA>` | The controller answered but did not finish in time (about 20 seconds) |
| ` error <SA>` | The controller reported an error in its SA register |
| ` status <code>` | The disk command failed with this MSCP status, for example because no disk is attached |
| ` not bootable` | The disk was read, but block 0 holds no boot code |

### Halting a program with BREAK

With J2 on **2–3**, a BREAK from the console terminal halts the CPU: it prints the address where it stopped, and the `@` prompt returns. Type `P` to continue the program. A BREAK does nothing with J2 on 1–2. Position 1–2 is safer in everyday use, because unplugging the serial cable can look like a BREAK.

In minicom, BREAK is Ctrl-A, then F. If that does nothing, send one from a second Linux terminal while minicom stays open, using the port that minicom uses:

```
sudo python3 -c "
import os,fcntl,time
f=os.open('/dev/ttyUSB0',os.O_RDWR|os.O_NOCTTY|os.O_NONBLOCK)
fcntl.ioctl(f,0x5427); time.sleep(0.5); fcntl.ioctl(f,0x5428)"
```

If this halts the CPU, the board is fine and the terminal program isn't sending the BREAK.

### Troubleshooting

| Problem | Check |
|---|---|
| No `@` prompt | The 614.4 kHz baud clock at pin 32 of U7 (on a V1.0 board, see Known issues), the J10 rate, and transmit and receive swapped at J13 |
| Reset or power-on only sometimes reaches `@` | C57 must be 470 pF, not 100 nF (marked 104). On a scope, U3 pin 33 should rise to 5 V within about 10 µs when reset ends |
| BREAK does nothing | J2 on 2–3, then "Halting a program with BREAK" above |
| `?` when reading RAM, but 17777750 reads correctly | 17777746 must be `000000` (step 3) |
| A program hangs when it changes 17777746 | It forces cache misses or bypasses the cache, which only `-04` and `-06` are meant to handle. See "When to use `-06`" above |
| Low bytes right, high bytes wrong | U32 (74LS32). At the `@` prompt all the RAM chip selects should be above 3 V. An output stuck low keeps one RAM chip selected all the time |
| Low bytes wrong, high bytes right | The same check on U31 |
| Correct in ODT, but programs stop at their first address | J2 is open: fit it on 1–2 |
| A card's registers can be read, but its DMA or interrupts fail | The grant chain: slot order, no empty slots, and JP3 and JP4 on the backplane |
| Disk errors, `?MON-F-Inv chan`, or wrong data from a DMA card | The CPLD must hold `-05` or later (`-08` is best). On V1.0 and V1.1 boards, the jumper must be on J3 pins 1–2. Then run the disk card's `burst` test |
| 2.11BSD programs crash with `IOT trap` or `Bus error` | The CPLD must hold `-07` or later (`-08` is best), and the disk card firmware must be `v2.0.0-TH-D11` or later |
| `shutdown` in 2.11BSD only prints its usage message | The kernel needs the patch. See "2.11BSD kernel patch for the DCJ11" below |
| `165000/` in ODT shows random values | That address is RAM. Use `17765000/` |

### Status

As of 2026-12-27, steps 1 to 9 have been completed on a V1.0 board, with the U17 workaround, `PDP11V23-03` in the CPLD at that time, and 470 pF for C57. All the boot ROM menu checks that need no disk pass (`T`, `0` and `O`), 20 of 20 resets and 10 of 10 power-ons reached ODT, and BREAK halts the CPU. No V1.1 or V1.2 board has been tested yet, so U17 and P14 have not been proven as the baud clock source. The time-of-year clock can be set and read with a small test program. The second serial line passes a loopback test of data, BREAK and both interrupts. RT-11 V5.7 boots, reads and writes over that line from a TU58 tape emulator ([tu58em](https://github.com/AK6DN/tu58em)) on a Linux PC, and files copied between two tapes match the original byte for byte. The boot program for this is typed in through ODT; it is not in the boot ROM. XXDP V2.5 boots the same way: its multiply test passes, and the `MEMX` memory test completed a pass over 3,840 KB of RAM with no errors, after a one-instruction patch for the cache limitation described under "When to use `-06`".

As of 2026-12-30, RT-11 V5.7 also boots from the DISKEmu64 card (step 10). With `PDP11V23-05` in the CPLD and the J3 jumper on both boards, five of five power-cycled boots were clean, and comparing a large file with itself found no differences. Three more boots with the card firmware of that day (`v2.0.0-TH-D8`) were also clean.

As of 2026-12-31, 2.11BSD also runs from the disk card, with `PDP11V23-07`, card firmware `v2.0.0-TH-D11` and the changed kernel. It goes multi-user, checksums of its program files are right, 50 copies of the kernel file compared equal, and `shutdown -h now` stops it properly. RT-11 passes with the same setup: a 3.5 MB file was copied twice, and the copies still matched the original after a power cycle.

As of 2027-01-01, RSTS/E and RSX-11M-PLUS also boot and pass their first tests from the disk card, with `PDP11V23-07`. A 2.11BSD loop that copies the kernel file and compares the copy ran for about 8.5 hours (5,384 passes) with no errors reported. With `PDP11V23-08` and the disk card firmware's address workaround turned off, 2.11BSD passed 631 more loops, and RT-11 copied a 3.5 MB file twice without differences. RSTS/E and RSX-11M-PLUS have not been run with `-08` yet.

## Building disk images

The easiest way to get an operating system onto the [DISKEmu64](https://github.com/danwerner21/DISKEmu64-v5-1a-TH) card is to install it on a disk image in the [SIMH](https://github.com/simh/simh) PDP-11 emulator, check that it boots there, and copy the image to the SD card.

| System | Status |
|---|---|
| RT-11 V5.7 | These steps were used to build an image. It boots in SIMH 3.9, and from the disk card on a real CPU V2-3TH |
| RSTS/E V10.1 | These steps were used to build an image, and it boots in SIMH 3.9. Not yet tried on the real hardware |
| 2.11BSD, patch level 500 | These steps were used to build an image. It boots in SIMH 3.9, and from the disk card on a real CPU V2-3TH |

RT-11 and RSTS/E are licensed software. Read the terms that come with the kit, and don't publish the images.

### Image size

The card recognizes a drive by the **size of the image file**, and rejects other sizes with `not a standard disk image`. These instructions use an RD54, which must be exactly **159,334,400 bytes**. The disk card readme lists the other sizes.

SIMH can leave a new image shorter than that, and version 4 can add 512 bytes to the end. Quit SIMH, then set the size. In Windows PowerShell (use the full path):

```
$f=[IO.File]::Open('C:\pdp\rt11.dsk','Open','ReadWrite'); $f.SetLength(159334400); $f.Close()
```

On Linux:

```
truncate -s 159334400 rt11.dsk
```

### RT-11 V5.7

You need the RT-11 CD image, [RT11DV50.ISO.zip](http://pdp-11.classiccmp.org/RT-11/dists/RT11DV50.ISO.zip), and SIMH. The [SIMH 3.9 release](https://github.com/simh/simh/releases/tag/v3.9-0) includes a Windows program.

**1. Boot the CD.** Copy the ISO file to `cd.dsk`, because the steps below write to it. Save this as `build.ini` and run `pdp11 build.ini`:

```
set cpu 11/93 4M
set rq0 rd54
set rq1 rd54
attach rq0 cd.dsk
attach rq1 rt11.dsk
boot rq0
```

The CD starts an older version, V5.3. V5.7 is on its third partition, which only boots as part of the whole CD image.

**2. Start V5.7 and map DU7 to the new disk.** The second `BOOT` is needed for the `SET` to take effect:

```
BOOT DU2:
SET DU7: UNIT=1,PART=0
BOOT DU2:
```

**3. Copy the system.** Check with `SHOW DEV:DU` that DU7 is on unit 1, then enter:

```
INITIALIZE/NOQUERY DU7:
COPY/SYSTEM/NOLOG DU2:*.SYS DU7:*.*
COPY/SYSTEM/NOLOG DU2:*.SAV,DU2:*.REL,DU2:*.COM,DU2:*.TXT,DU2:*.SML,DU2:*.OBJ DU7:*.*
COPY/SYSTEM/NOLOG DU2:*.MAC,DU2:*.FOR,DU2:*.BAS,DU2:*.MLB,DU2:*.ANS,DU2:*.MAP DU7:*.*
COPY/SYSTEM/NOLOG DU2:*.DEC,DU2:*.BOT,DU2:*.IMG,DU2:*.IDX,DU2:*.FNT,DU2:*.DSK DU7:*.*
COPY/SYSTEM/NOLOG DU2:*.AI,DU2:*.MM,DU2:*.MS,DU2:*.MT,DU2:*.MU,DU2:*.TSK DU7:*.*
COPY/SYSTEM/NOLOG DU2:*.EXE DU7:*.*
COPY/BOOT DU7:RT11XM.SYS DU7:
DIR/SUMMARY DU7:
```

The summary should show 229 files. Copying `*.*` in one step fails, because the CD directory contains entries that aren't valid file names.

**4. Set the size.** Press Ctrl-E, enter `quit`, and set `rt11.dsk` to 159,334,400 bytes as shown above.

**5. Boot the new disk alone.** Save this as `test.ini` and run it. It leaves out the tape drive, which the real machine doesn't have:

```
set cpu 11/93 4M
set tq disable
set rq0 rd54
attach rq0 rt11.dsk
boot rq0
```

Then put DU7 back to its normal setting and prepare the rest of the disk:

```
SET DU7: UNIT=0,PART=7
BOOT DU0:
INITIALIZE/NOQUERY DU1:
INITIALIZE/NOQUERY DU2:
INITIALIZE/NOQUERY DU3:
INITIALIZE/NOQUERY DU4:
```

DU0 to DU3 are 32 MB each, and DU4 is about 24 MB. The disk starts the XM monitor, which uses all 4 MB of memory. `BOOT DU0:RT11FB` starts the simpler FB monitor.

Quit SIMH and check the file size once more before copying the image to the SD card.

### RSTS/E V10.1

You need the installation tape image, [rstse_v10_1_install_sep10_1992.tap.bz2](http://ftp.trailing-edge.com/pub/rsts_dists/rstse_v10_1_install_sep10_1992.tap.bz2), and SIMH 3.9. Unpack the tape with `bunzip2` or 7-Zip.

**1. Boot the tape.** Save this as `build.ini` and run `pdp11 build.ini`. The tape must be attached read-only (`-r`):

```
set cpu 11/93 4M
set rl disable
set rx disable
set dz disable
set xq disable
set lpt disable
set ts disable
set rq0 rd54
set tq0 locked
attach rq0 rstse.dsk
attach -r tq0 rstse_v10_1_install_sep10_1992.tap
boot tq0
```

**2. Answer the questions.** Press Enter to accept the default for everything except these:

| Question | Answer |
|---|---|
| `Disk?` | `DU0` |
| `Pack ID?` | `RSTSE` |
| `Proceed (Y or N)?` | `Y` |
| `New password:` (asked twice) | A password for the system account [1,2] |
| `Matrices ?` (BASIC-PLUS) | `Y`, which adds the `MAT` statements |

The defaults build a monitor that supports the disk card and the second serial port, and install all the system packages. This takes a few minutes.

**3. Start it and shut it down.** Accept the defaults to start the new monitor. At `User:`, enter `1,2` and the password, then press Enter at `Job number to attach to?`. Shut down with:

```
RUN $SHUTUP
```

Enter `0` for the minutes, and accept the other defaults. When `Start timesharing?` or `Today's date?` appears, the disk is safe to stop. Always shut down this way before turning the power off.

**4. Set the size.** Press Ctrl-E, enter `quit`, and set `rstse.dsk` to 159,334,400 bytes as shown above.

**5. Boot the new disk alone.** Work on a copy. The second serial port is included here to match the real machine:

```
set cpu 11/73 4M
set rl disable
set rx disable
set dz disable
set xq disable
set lpt disable
set ts disable
set tq disable
set dli enable
set dli lines=1
set rq0 rd54
attach rq0 test.dsk
boot rq0
```

An 11/73 has no clock that RSTS/E can read, so it asks for the date (`26-DEC-26`) and time (`18:20`) at each start. `SHOW DEVICES` should list the disk as `DU0` and the second serial port as `KB1`, with CSR 776500.

### 2.11BSD (patch level 500)

You need the installation tape image, [PL500.tap.bz2](https://www.tuhs.org/Archive/Distributions/UCB/2BSD/2.11BSD_patch500/PL500.tap.bz2), and SIMH 3.9. Unpack the tape with `bunzip2` or 7-Zip. The [setup guide](https://www.tuhs.org/Archive/Distributions/UCB/2BSD/2.11BSD_patch500/PL500setup.pdf) explains each step in more detail.

**1. Boot the tape.** Save this as `build.ini` and run `pdp11 build.ini`:

```
set cpu 11/93 4M
set rl disable
set rx disable
set dz disable
set xq disable
set lpt disable
set ts disable
set dli enable
set dli lines=1
set rq0 rd54
set tq0 locked
attach rq0 bsd211.dsk
attach -r tq0 PL500.tap
boot tq0
```

**2. Label the disk.** At the `:` prompt, enter `tms(0,1)`, then `ra(0,0)` for the disk, and `y` at `Proceed?`. The menus act on single keys, without Enter:

1. `D` creates a default label, and `m` modifies it.
2. `g`, `c`, `1221`, `q` sets the number of cylinders.
3. `p` opens the partition menu. For each partition, press `s` and its letter, then `o` for the offset, `s` for the size, `t` for the type, and `q`:

   | Partition | Offset | Size | Type | Use |
   |---|---|---|---|---|
   | `a` | 0 | 20400 | `2.11BSD` | Root |
   | `b` | 20400 | 16830 | `swap` | Swap |
   | `c` | 0 | 311200 | `unused` | Whole disk |
   | `g` | 37230 | 273970 | `2.11BSD` | `/usr` |

4. `n`, `7` sets the number of partitions.
5. `q`, `q`, `w`, `q` writes the label and exits.

**3. Create and load the root file system.** Enter `tms(0,2)`, then `ra(0,0)`, and accept the defaults. Next enter `tms(0,3)`, then `tms(0,5)` for the tape and `ra(0,0)` for the disk, and press Enter. Then start UNIX with `ra(0,0)unix`.

**4. Install the boot block and load `/usr`.** At the `#` prompt, set the date in the form `yymmddhhmm`, and enter the rest one line at a time:

```
date 2612261820
disklabel -r -B ra0
cd /dev; rm *mt*; ./MAKEDEV tu0; sync
newfs ra0g
mount /dev/ra0g /usr
umask 22; cd /usr
mt rew
mt -f /dev/rmt12 fsf 6
tar xpbf 20 /dev/rmt12
mkdir src; cd src
mt -f /dev/rmt12 fsf
tar xpbf 20 /dev/rmt12
mt -f /dev/rmt12 fsf
tar xpbf 20 /dev/rmt12
cd /; chmod 755 / /usr /usr/src /usr/src/sys
echo "/dev/ra0a / ufs rw 1 1" >/etc/fstab
echo "/dev/ra0b none swap sw 0 0" >>/etc/fstab
echo "/dev/ra0g /usr ufs rw 1 2" >>/etc/fstab
```

**5. Add the second serial port.** The standard kernel supports only the console, so build one with `NKL` set to 2. The original is kept as `/genunix`:

```
cp -p /unix /genunix
cd /sys/conf
sed "s/^NKL.*/NKL 2/" <GENERIC >PDP11HACK
./config PDP11HACK
cd ../sys
sed "s/((nt - 1) << 8)/(nt << 8)/" <kern_mman.c >k.n; cp k.n kern_mman.c; rm k.n
cd ../PDP11HACK; make all
cp unix /unix; chmod 644 /unix
cd /etc
sed "s/^# cn/cn/" dtab >dtab.n; cp dtab.n dtab; rm dtab.n
sed "/^ttyl1/s/off secure/on secure/" ttys >ttys.n; cp ttys.n ttys; rm ttys.n
```

The `sed` line that changes `kern_mman.c` is needed for the real board. See "2.11BSD kernel patch for the DCJ11" below.

**6. Set the host name.** In `/etc/rc.conf`, change `rc_configured` to `YES`, and remove the `# ` in front of the `hostname` line. Replace the name with your own.

**7. Stop and set the size.** Enter `cd /; sync; umount /usr; sync; halt`. Press Ctrl-E, enter `quit`, and set `bsd211.dsk` to 159,334,400 bytes as shown above.

**8. Boot the new disk alone.** Work on a copy, using the same settings as in step 5 of RSTS/E.

- Press Enter at the `:` prompt to load UNIX, which starts in single-user mode at the `#` prompt. Set the date, then press Ctrl-D to go multi-user.
- Log in as `root`. There is no password until you set one with `passwd`.
- The startup messages should include `cn 1 csr 176500 vector 300 attached`, which is the second serial port, `/dev/ttyl1`.
- Always shut down with `shutdown -h now` before turning the power off, and wait for `halting`.

If the new kernel doesn't start, enter `ra(0,0)genunix` at the `:` prompt to use the original.

### 2.11BSD kernel patch for the DCJ11

Every 2.11BSD image used on the real board needs this patch. It is part of step 5 above. This section describes it in full, for images that were made in another way.

**Symptom:** `shutdown` only prints its usage message. Without the patch it failed 128 times out of 128 on the real board, although the same image works in SIMH. Other programs can fail in the same way.

**Cause:**

1. The DCJ11 reads ahead past the last instruction of a program and hits the end of its code area. It ignores that error, as its manual says, but still records it in MMR0. This freezes MMR1 and MMR2.
2. When the program's stack grows next, the kernel reads the restart address from MMR2. It gets the old address and restarts the program at the wrong instruction.

This was found by reading the kernel's saved copies of the three registers after a failure. No earlier report of it was found. Only programs whose last code word is executed are affected.

**Fix:** make the code area one 64-byte block longer than the program, so that reading ahead stays inside it. A program whose code ends exactly on an 8 KB boundary is not covered.

**In the source** (`estabur()` in `/usr/src/sys/sys/kern_mman.c`), change this line and build a new kernel:

```
before:  *dp++ = ((nt - 1) << 8) | xrw | TX;
after:   *dp++ = (nt << 8) | xrw | TX;
```

**In a finished kernel,** without building a new one. The addresses are right for the patch level 500 `GENERIC` kernel, and for one built as in step 5 but without the source change. Log in as `root` and save a copy first:

```
mount /usr                  (only in single-user mode)
cp /unix /unix.old
adb -w /unix
```

Enter these lines in `adb`:

```
014602?i
014604?w 0
014602?i
$q
```

The first line must show `add     $0177400,r0`. **If it shows anything else, enter `$q` and don't change anything:** the kernel is a different one, so use the source change. After the change the same line shows `add     $0,r0`. Then check the file:

```
cmp -l /unix /unix.old
```

It must print exactly one line, `6582   0 377`. Enter `sync` and `halt`, and boot again. To test it, enter `/sbin/shutdown -k +200`, which only pretends to shut down: it should print `Shutdown at` and a time. If the patched kernel doesn't start, enter `ra(0,0)unix.old` at the `:` prompt.

### Copying to the SD card

Prepare the card as described in step 4 of the disk card readme: an MBR partition table and a FAT32 partition of type `0B`. Copy the image to the root directory with a short name such as `RT11.DSK`, and add a text file called `MSCP.INI`:

```
[MSCP]
attach unit0 rt11.dsk
```

One card can hold several images. Change the `attach` line to choose the system. Keep a master copy of each image on another computer, and shut RSTS/E or 2.11BSD down properly before turning the power off.

## Bill of materials

Checked against the schematic for PCB V1.1 (2026-12-25), with the changes for V1.2 (2026-12-31). All parts are through-hole. Check quantities against your KiCad BOM export before ordering.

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
| 1 | C57 | **470 pF** (marked 471) | Ceramic, reset filter. Boards before V1.2 are marked 0.01 uF; see "Notes on parts" |

### Resistors (1/4 W)

| Qty | Reference | Value | Notes |
|---|---|---|---|
| 13 | R6, R7, R9–R11, R13–R17, R19, R20, R28 | 120 Ω | Bus terminators to VDD (3.3 V) |
| 8 | R3, R4, R5, R12, R18, R21, R26, R27 | 1 kΩ | DCJ11 pull-ups/pull-downs |
| 2 | R2, R8 | 330 Ω | LED current limit |
| 2 | R22, R23 | 10 kΩ | JTAG pull-ups for TDI and TMS, V1.2 boards only |
| 1 | R24 | 4.7 kΩ | JTAG pull-down for TCK, V1.2 boards only |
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