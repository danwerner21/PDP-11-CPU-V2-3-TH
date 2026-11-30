# PDP-11/Hack CPU V2-3 – Rev 03 board changes (through-hole / PLCC-84)

Goes with `PDP11V23-02.PLD` (CUPL revision 03). Reference designators U1–U19 are from the V2-3 schematic; new parts are marked NEW.

## 1. CPLD (U4)

- Replace the ATF1508AS-10AU100 (TQFP-100) with an **ATF1508AS-10JU84 (PLCC-84) in a through-hole PLCC socket**.
- In the CUPL file, pin numbers are left blank and `preassign = TRY`. Run the fitter first, copy the pin numbers from the `.fit` report into the PIN lines, set `preassign = KEEP`, and only then route the board.
- The design uses 62 signal pins plus 4 JTAG pins. The JTAG header J3 is unchanged.

## 2. Signals removed from the CPLD, and what replaces them

| Old CPLD signal | New connection |
|---|---|
| HALT (out), BRKIRQC (in) | NEW 3-pin jumper JPx: DCJ11 HALT (U3-9) ← DC319 BRK_IRQ (U7-33) **or** GND |
| IRQ1 (out), /BIRQ5 (in) | NEW 74HC00 gate A: both inputs ← /BIRQ5 (J1), output → DCJ11 IRQ1 (U3-11) |
| /BIRQ4 (in) | NEW 74HC00 gate B: inputs ← CPLD /ONBIRQ and /BIRQ4 (J1), output → DCJ11 IRQ0 (U3-10) |
| IRQ0 (out) | Renamed /ONBIRQ (active low, on-board DC319 requests only) → 74HC00 gate B |
| /BINIT (out, o.c.) | NEW 74LS38 gate: both inputs ← CPLD INIT, open-collector output → /BINIT (J1). Check that it can sink the termination current |
| TOYD (bidir) | DS1315 D (U15-6) and Q (U15-7) → **DAL8** directly |
| BATTOK (in) | Removed. JP8 and the BATT_OK/BATTOK net can be removed |
| /PFO (in), PWRF (out) | Removed. DCJ11 /PWRF (U3-6) → 1k pull-up to VCC. JP7 can be removed |
| /MISS (out) | Removed. DCJ11 /MISS (U3-28) → 1k pull-up to VCC |
| DAL13, DAL14, DAL15 | NEW 74HC126 gates 1–3: inputs = GND, enables = CPLD **DALOE**, outputs → DAL13/14/15 |
| (new) DALOE (out) | CPLD output, active high, to the 74HC126 enables |
| BA21 (out) | NEW 74HC126 gate 4: input = VCC, enable = CPLD **OEBUS**, output → BA21 (J1 c19) |
| DAL21 (in) | Removed from CPLD. DAL21 → **U16 D2** (pin 4), U16 Q2 (pin 17) → **A21** |
| (DMA A21) | BA21 → **U13 D5** (pin 7), U13 Q5 (pin 14) → **A21** (remove that D input's tie to GND) |
| CEL, CEU (out) | Replaced by a single **MEMCE** (active high) → 74HC138 G1 |

U16 and U13 already drive A16–A20 onto the local address bus, and A21 now joins them there. U16 drives the bus during CPU memory cycles (/OEX) and U13 during DMA (/OEDAL). This matches the existing A[16..21] bus label on sheet 1.

## 3. Memory (replaces U1, U2 – CY62167GN)

The memory is no longer battery-backed. Everything below runs from **VCC**, and the VMEM net goes away. The MAX807 is replaced by a DS1233 (see section 4). VBAT still backs up the DS1315 through JP1.

### Parts
- 8 × AS6C4008-55PCN (or -55PIN), 512K×8, DIP-32. These are RAM0L…RAM3H below.
- 1 × 74HC138: bank decoder.
- 2 × 74HC32: per-chip byte-lane chip enables.
- 100 nF decoupling capacitor at each chip.

### Bank decoder – 74HC138

| 138 pin | Connection |
|---|---|
| A (1) | **A4** |
| B (2) | **A21** |
| C (3) | GND |
| /G2A (4), /G2B (5) | GND |
| G1 (6) | CPLD **MEMCE** |
| Y0..Y3 | Bank 0..3 select (active low) |

Bank 0 = A21:A4 = 00, bank 1 = 01, bank 2 = 10, bank 3 = 11.

### Chip enables – 2 × 74HC32 (8 OR gates)

| Chip | /CE = |
|---|---|
| RAM0L | Y0 OR /LB |
| RAM0H | Y0 OR /UB |
| RAM1L | Y1 OR /LB |
| RAM1H | Y1 OR /UB |
| RAM2L | Y2 OR /LB |
| RAM2H | Y2 OR /UB |
| RAM3L | Y3 OR /LB |
| RAM3H | Y3 OR /UB |

### Common to all 8 SRAMs

The address mapping is the same as on the CY62167GN, minus A4 and A21, which now do the bank decoding. An SRAM doesn't care about the order of its address lines.

| AS6C4008 signal | Net | | AS6C4008 signal | Net |
|---|---|---|---|---|
| A0 | A16 | | A10 | A12 |
| A1 | A17 | | A11 | A6 |
| A2 | A20 | | A12 | A10 |
| A3 | A18 | | A13 | A7 |
| A4 | A1 | | A14 | A9 |
| A5 | A15 | | A15 | A8 |
| A6 | A2 | | A16 | A19 |
| A7 | A14 | | A17 | A3 |
| A8 | A11 | | A18 | A13 |
| A9 | A5 | | | |

- /OE ← /OE (CPLD), /WE ← /WE (CPLD), VCC ← VCC, VSS ← GND.
- Low-byte chips (RAMnL): DQ0–DQ7 ← DAL0–DAL7.
- High-byte chips (RAMnH): DQ0–DQ7 ← DAL8–DAL15.

Because the address and data lines can be scrambled freely, you can reassign them to suit the PCB routing.

## 4. Reset: DS1233 replaces the MAX807 (U18)

Without battery-backed RAM, all the MAX807 still did was power-on/brown-out reset and the manual reset input. A DS1233 (TO-92) does both.

| Connection | Net |
|---|---|
| DS1233 VCC | VCC, with a 100 nF capacitor to GND nearby |
| DS1233 GND | GND |
| DS1233 /RST | **/INIT** (DCJ11 U3-33), SW2 (other side to GND), bus /MR (J1, wire-OR, open collector) |
| 74HC00 gate C (spare in the IRQ 74HC00), both inputs ← /RST | **MR** (active high, to the UART sheet) |

- Use the **DS1233-5** (about 4.6 V threshold) if available. The -10 and -15 versions also work but trip lower.
- SW2 connects directly to /RST. The DS1233 debounces the button and stretches the reset pulse (about 350 ms).
- Confirm the TO-92 pinout in the DS1233 datasheet before making the footprint (believed to be 1 = /RST, 2 = VCC, 3 = GND).
- /RST is open-drain with a weak internal pull-up, so its rising edge is slow. If a clean edge is wanted on /INIT, buffer it through two Schmitt inverters (74HC14).
- The PF signal from the bus is no longer used.

**Removed with the MAX807:** U18, R22, R23 (PF divider), JP5 (PF/VCC), JP7 (PFO), JP8 (BOOT/BATTOK), R25, C7–C10 (VMEM), and the VMEM, BATTON, BATTOK and /CE1 nets.

## 5. New parts summary

| Qty | Part | Purpose |
|---|---|---|
| 8 | AS6C4008, DIP-32 | 4 MB SRAM |
| 1 | 74HC138 | bank decode |
| 2 | 74HC32 | byte-lane /CE |
| 1 | 74HC00 | IRQ0 / IRQ1 / MR inverter (1 gate spare) |
| 1 | DS1233-5, TO-92 | power-on / manual reset (replaces MAX807) |
| 1 | 100 nF | DS1233 decoupling |
| 1 | 74HC126 | DAL13–15 zero driver, BA21 driver |
| 1 | 74LS38 (or 2N7000 + gate) | /BINIT open-collector driver |
| 1 | 3-pin jumper | HALT source |
| 2 | 1k resistor | /PWRF and /MISS pull-ups |

Removed: U1, U2 (CY62167GN), U18 (MAX807), R22, R23, R25, JP5, JP7, JP8, C7–C10.

## 6. Things to verify

1. **DS1315 Q tri-state:** confirm in the datasheet that Q is high-impedance unless /CEI and /OE are both asserted. If it is, DAL8 needs no further change.
2. **AS6C4008 pinout:** take the DIP-32 pin numbers from the AS6C4008 datasheet. The tables above are by signal name on purpose.
3. **DCJ11 input polarities:** the CPLD declares /PWRF and /MISS as active-low pins (the schematic shows them with overbars). Confirm against the DCJ11 data sheet before fitting the pull-ups.
4. **Memory timing:** the chip-enable path now runs MEMCE → 74HC138 → 74HC32 → AS6C4008 /CE, adding roughly 25 ns. Check this against the non-stretched read at 18 MHz. If it's too slow, use 74AC138/74AC32.
5. **CPLD timing and fit:** after the first fit, check the fitter report for macrocell use and any `soft_buffer` warnings, now that DALOE is an output pin.