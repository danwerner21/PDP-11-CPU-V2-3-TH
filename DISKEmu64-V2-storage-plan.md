# PDP-11/Hack ecosystem plan: storage, serial, printer, Ethernet and more

2026-12-25, updated 2027-01-01 · Dan Werner

This plan covers three new bus boards (serial and printer, Ethernet, and general I/O), a larger boot ROM, two stand-alone units (a TU58 storage box and a terminal), more disk images, and new versions of the [DISKEmu64 v1.1-TH](https://github.com/danwerner21/DISKEmu64-v5-1a-TH) disk emulator card, which is the boot device for the [CPU V2-3TH](https://github.com/danwerner21/PDP-11-CPU-V2-3-TH). It is exploratory: no design files have been changed for it.

## Summary

The plan has three parts:

- **DISKEmu64 V2:** three board versions built on one shared Q-bus design: USB, CompactFlash and floppy. Tape is a firmware project on top of the USB board, not a fourth board.
- **Three new boards:** a serial card compatible with DEC's DLV11-J, with a parallel printer port compatible with DEC's LPV11, an Ethernet card compatible with DEC's DELQA, and a general I/O card compatible with DEC's DRV11.
- **Everything around them:** a larger boot ROM, a TU58 storage box, a VT100-style terminal, and XXDP and RSX-11M-PLUS disk images. None of these uses a bus slot.

| Board | Purpose | New hardware | Firmware work | Size |
|---|---|---|---|---|
| V2-USB | Convenient media, and a route to tape | CH376S USB host and USB-A socket; SD socket stays | New block driver | Small |
| V2-CF | Longest-lived media, simple wiring | CF socket replaces SD; no extra logic expected | New block driver on the shared data bus | Medium |
| V2-Floppy | Interchangeable media | WD37C65C controller, latch, 34-pin header; SD socket stays | Track and sector driver, formatting, media change | Large |
| Serial and printer | Terminals, TU58 tape units and a parallel printer | 4 × 6402 UART, one CPLD, bus buffers, RS-232 converters, printer latch and DB-25 | None; CPLD logic only | Medium |
| Ethernet | Networking with DEC's own drivers | DISKEmu64 design with a W5500 in place of SD | DELQA emulation | Large |
| General I/O | Switches, lights and home-made projects | CPLD, 16-bit input and output latches, headers | None; CPLD logic only | Small to medium |
| Boot ROM expansion | TU58 boot, clock set and read | None; CPLD change and new ROMs | ROM code | Small to medium |
| TU58 box | Small, removable serial storage | Microcontroller and SD socket | TU58 protocol | Small to medium |
| Terminal | Console without a PC | Raspberry Pi first, own hardware later | None at first | Small at first |
| XXDP and RSX-11M-PLUS images | Diagnostics, and another operating system | None | None | Small to medium |

**The wear problem can be fixed today without a new board.** An industrial pSLC SD card fits the existing socket and carries a published endurance rating. V2 is then worth building for the media themselves, not as an urgent repair.

**Next board: serial and printer.** Its CPLD design fits and passes simulation (2027-01-01), so it can go to schematic and layout. General I/O is a good second board for the same order. The boot ROM expansion waits until the current hardware tests are finished.

Recommended storage order: fit an industrial card in the current SD board, prototype USB with a cheap module, then build V2-USB or V2-CF, and V2-Floppy last. The serial board does not depend on any of this and can be built at any time. The Ethernet board and the V2 layouts no longer have to wait for the A16-A21 first-read fault: its cause was in the CPU board's CPLD, and `PDP11V23-08` fixes it (2027-01-01). All DMA cards should be used with `-08` or later.

## Media lifespan

The grade of the flash matters more than the connector. SD cards, USB sticks and CF cards all wear out through program/erase cycles, so an ordinary USB stick is not a step up from an ordinary SD card.

| Medium | Published endurance | Power-fail protection | Needs V2? |
|---|---|---|---|
| Industrial SD, pSLC ([Kingston SDIT](https://www.kingston.com/datasheets/SDIT_us.pdf), 8–64 GB) | 30,000 cycles; up to 1,920 TB written at the largest size | Yes | No |
| Industrial CF ([Transcend CF220I](https://tw.transcend-info.com/products/images/modelpic/701/No3147_20150916_Datasheet_CF220I%20v1.2.pdf)) | 5.5 to 354 TB written, rising with size | Optional on 8 and 16 GB | V2-CF |
| Consumer SD card or USB stick | Usually not published | Usually not stated | SD no, USB yes |
| USB SSD or hard disk | Depends on the model | Depends on the model | V2-USB |

A PDP-11 writes very little. Rewriting a whole 10 MB RL02 image 100 times a day is about 1 GB a day. At 30,000 cycles, an 8 GB card can take about 240 TB, which is centuries at that rate. Even if the card writes ten times more internally than it is sent, that is still over 60 years.

Sudden power loss during a write is therefore the more likely way to lose data. Prefer media with power-fail protection, and keep a copy of every disk image.

## What every DISKEmu64 V2 board shares

Only the storage side changes between the V2 boards:

```mermaid
flowchart LR
    subgraph core["Shared by all three boards"]
        direction TB
        bus["Q-bus connector<br/>Registers, interrupts and 22-bit DMA"]
        cpld["Two CPLDs<br/>U1: bus interface, 88% full<br/>U2: DMA control, half free"]
        nano["AVR128DB48 Curiosity Nano<br/>MSCP or RLV12 disk emulation<br/>One storage driver per board"]
        bus <--> cpld
        cpld <--> nano
    end
    nano --> usb["V2-USB<br/>CH376S host chip on the SPI port<br/>SD socket stays<br/>Later: USB tape, by firmware"]
    nano --> cf["V2-CF<br/>CF card in 8-bit True IDE mode<br/>Data on the AVR bus shared with the CPLDs<br/>Replaces the SD socket"]
    nano --> fd["V2-Floppy<br/>WD37C65C controller on the AVR bus<br/>34-pin Shugart-style drive cable<br/>SD socket stays, for copying images"]
```

The Q-bus side stays as it is on v1.1-TH: same CPLD designs and pinouts, plus more address choices (see [Several storage cards at once](#several-storage-cards-at-once)). Once v1.1-TH boots, any later fault can be looked for on the storage side.

- **One storage driver interface.** Nearly all disk access already goes through three routines: read a block, write a block, and transfer several blocks. V2 adds start-up and media-change to that list, and each board supplies its own version.
- **The multi-block routine needs care.** It moves data straight between the card and Q-bus DMA, so each board needs its own.
- **Fewer Nano modifications.** The crystal pins are still needed as I/O, but the board layout should make every other change as simple as possible.
- **Fixes from v1.1-TH.** Collect anything found during its bring-up before starting a V2 layout. The JTAG resistors on J3 are already on the v1.2-TH board (R6, R7, R11), so copy them. The Nano's position has not changed there.

### Controller and mounting

The Curiosity Nano fits the v1.1-TH card, but not well. **Before any new layout, either choose a different controller or reposition the Nano, and change how it is mounted.**

- **The outline was wrong.** The v1.1-TH footprint has the right holes (two rows of 28, 15.24 mm apart), but its outline is about 71.4 × 18.7 mm. The real Nano is 83.8 × 20.3 mm, so it sticks out about 6 mm further at each end.
- **What it runs into.** One end sits about 3 mm over the body of the DIN connector. The USB end reaches the pins of J3 (JTAG), with the USB plug and cable above J3.
- **Mounting.** The Nano stands on two rows of pin headers in sockets. A better way to mount it is still to be chosen.
- **If the Nano stays:** draw the footprint with the full outline and the space for the USB plug, and keep both clear of the bus and JTAG connectors.

### Several storage cards at once

**Every storage card must have a selectable address, so that several can share the bus.** This matters most for V2-Floppy, which will normally sit beside a hard disk card and not replace it.

The v1.1-TH card has two choices for each type of controller, set in its firmware:

| Controller | Primary | Alternate |
|---|---|---|
| MSCP | 172150 | 160334 |
| RLV12 | 174400 | 174420 |

So two MSCP cards can already share a bus, or one MSCP and one RLV12 card. USB, CF and floppy cards together would need three MSCP addresses.

- **At least four MSCP addresses.** Keep the two above and add two more. DEC put extra MSCP controllers in the floating address range, where the expected address depends on what else is fitted, so take the new ones from DEC's floating address rules.
- **Set the address with jumpers or a DIP switch,** and let the firmware show it. A setting stored only in the firmware can't be seen on the board, and two cards left at the same address would both answer.
- **MSCP needs no vector jumper.** The operating system gives each controller its vector at start-up. It must be different for each card. RLV12 vectors are fixed: 160 for primary, 170 for alternate.
- **The boot card stays at 172150.** The CPU's boot ROM looks for MSCP disks only there. Booting from a floppy on a second card would need a boot ROM change.
- **Unit numbers:** give every drive in the system its own number, even across cards, as some systems may expect it. The firmware must allow the first unit number to be set.
- **Each operating system must know about the extra controller.** This may need a setting or a new system build. The RSX-11M-PLUS image was generated with one MSCP controller, so a second needs another SYSGEN.
- **Keep each card's own boot ROM disabled,** because the CPU board answers at those addresses.

Checks before any V2 layout:

- [ ] Run two v1.1-TH cards together, one at 172150 and one at 160334, and copy files between them
- [ ] Confirm that U1, now 88% full, has room for the extra addresses and the address switch inputs
- [ ] Confirm the third and fourth addresses, and how RT-11, RSTS/E, 2.11BSD and RSX-11M-PLUS find a second controller

## V2-USB

This is the smallest change: a CH376S USB host chip shares the SPI port with the SD card. The CH341 is not suitable, because it makes the card look like a device to a PC and cannot host a flash drive.

### Hardware

| Signal | AVR pin | Note |
|---|---|---|
| SPI data and clock | PC4–PC6 | Shared with SD |
| SD select, detect, write protect | PC7, PC2, PC3 | As on v1.1-TH |
| USB chip select | PC0 | Free on v1.1-TH |
| USB chip interrupt | PC1 | Free on v1.1-TH |

- The CH376S runs from the board's 3.3 V supply, to match Port C.
- It comes in a surface-mount SOP-28 package. Use a ready-made module on headers to keep the board through-hole, or hand-solder the chip.
- The USB-A socket needs 5 V with a resettable fuse. A USB hard disk may need its own supply.

### Firmware

- Use the chip's sector commands, not its file commands, so the existing partition, FAT and image code keeps working. The closely related [CH375](https://bitsavers.mirrorservice.org/components/wch/_dataSheets/CH375.PDF) reads and writes 512-byte sectors this way, in 64-byte pieces.
- Accept only drives that report 512-byte sectors.
- Add a way to choose between SD and USB for each unit.

Speed should be similar to SD. The link is full-speed USB (12 Mbit/s), so roughly 1 MB/s is the ceiling; the SD port now runs at about 750 KB/s at best.

### Checks before layout

- [ ] Read a sector from a USB stick with a module wired to the v1.1-TH SD signals
- [ ] Confirm the module releases the shared data line when it is not selected
- [ ] Confirm 3.3 V operation and the usable SPI clock from the CH376 datasheet

## V2-CF

A CF card in 8-bit True IDE mode can be wired straight to the AVR, with no extra logic. Removing the SD socket frees all of Port C, which is exactly enough for the control signals.

### Hardware

| Signal | AVR pin | Note |
|---|---|---|
| Data D0–D7 | PD0–PD7 | Shared with the CPLDs |
| Address A0–A2 | PC0–PC2 | |
| Card select | PC3 | |
| Read and write strobes | PC4, PC5 | |
| Reset | PC6 | |
| Card detect | PC7 | |

- CF cards accept 5 V or 3.3 V. Running the card and Port C at 5 V removes the 3.3 V regulator, and the Nano keeps its VDDIO2 resistor (R100 on a Rev 2 Nano, R204 on the older one) and needs no VDDIO2 jumper.
- The CF socket is surface-mount with a fine pitch. A CF-to-40-pin-IDE adapter on a standard header is the through-hole alternative.

### Firmware

- Switch the card to 8-bit transfers at start-up with the Set Features command.
- Every card access must be protected from the Q-bus interrupt, which uses the same data pins. Keep each protected section to a single bus cycle, so the PDP-11 is not kept waiting.
- Partition, FAT and image handling stay the same.

### Checks before layout

- [ ] Confirm that the chosen card supports 8-bit mode, because not every card has to
- [ ] Check the card's output levels against the AVR's input thresholds at 5 V
- [ ] Confirm that both CPLDs release the data bus whenever the AVR is not reading them

## V2-Floppy

This is the largest job, and the only version that gives truly interchangeable media. The SD socket stays, so disks can be copied to and from image files.

### Media to support

| Format | Capacity | Drive | Status in firmware |
|---|---|---|---|
| RX50 | 800 blocks (400 KB) | 80-track 5.25-inch, one side | In the drive table |
| RX33 | 2,400 blocks (1.2 MB) | 80-track 5.25-inch, high density | To be added |
| 3.5-inch disk | To be chosen | Standard PC drive | Works for exchange between your own machines, not with DEC drives |

DEC's own MSCP controller supported RX50 and RX33, so operating systems should already know them. RX02 disks are out of scope: their recording format is specific to DEC.

### Hardware

- **Controller:** [WD37C65C](https://bitsavers.mirrorservice.org/components/westernDigital/_dataBooks/1991_SystemLogic_Imaging_Storage/31_WD37C65C.pdf) in a 40-pin DIP. It includes the data separator, drives the cable directly, and handles 250, 300 and 500 kbit/s. It is long out of production, so buy the chips before the layout.
- **Clocks:** 16 MHz, plus 9.6 MHz for 300 kbit/s. That rate is needed to read RX50 disks in a 1.2 MB PC drive.
- **Control signals:** a 74HCT574 latch loaded from the AVR data bus holds the slow signals. The strobes use PC0, PC1, PE0 and PE1. Chip outputs must go to Port E, because Port C runs at 3.3 V here.
- **Drive power:** a separate connector for 5 V, and 12 V for 5.25-inch drives.

### Firmware

- Seek, recalibrate, read, write, retry, motor control and formatting.
- A raw drive as a unit. Today every unit is an image file or a partition.
- Media change: tell the operating system that the disk is gone, or that a new one is ready.
- Console commands to copy a disk to an image, and an image to a disk.

Timing is the main risk. At 500 kbit/s a byte arrives every 16 µs, and the Q-bus interrupt must not delay the AVR longer than that. Reading a whole sector or track into AVR memory before any DMA avoids most of the conflict.

### Checks before layout

- [ ] Measure the longest Q-bus interrupt on a working v1.1-TH
- [ ] Run the floppy card beside a hard disk card, at a different address (see [Several storage cards at once](#several-storage-cards-at-once))
- [ ] Confirm the RX50 sector order and track skew, so disks work in real DEC drives
- [ ] Read a disk with the controller on a breadboard and the AVR alone

## Tape

Tape looks possible on V2-USB, but the CH376S does not support tape by itself. Its built-in commands are for disk-like devices with fixed sectors. A USB tape drive would have to be driven with the chip's low-level USB commands, and the tape commands written in our firmware. No example of this was found.

The PDP-11 side is separate work and is the same for real or emulated tape. DEC's TQK50 tape controller uses TMSCP, a close relative of the MSCP protocol already in the firmware. [SIMH](https://github.com/simh/simh/blob/master/PDP11/pdp11_io_lib.c) places it at 174500, vector 260.

Do it in two stages, so the first is useful on its own:

1. **Emulated tape.** Present a TK50 to the PDP-11 and keep each tape as an image file on SD, USB or CF. It needs no tape drive and works on any board that has file storage.
2. **Real USB tape drive.** Replace the image file with a USB drive on V2-USB.

Main unknowns:

- **U1 is 88% full.** Decoding a second controller address may not fit. The fallback is a tape-only firmware and CPLD version.
- **Record size.** Tape records vary in length and can be larger than the AVR's 16 KB of memory, so they must be passed through in pieces.
- **Streaming.** A real drive that is fed too slowly stops and repositions often, which is slow and wears the tape.
- **Drive support.** Each model needs testing, and the drive must use the standard USB storage protocol.

## Serial board

A four-line serial card, compatible with DEC's DLV11-J (M8043). To software every line is a standard DL11, so terminals, printers and TU58 tape units need no special drivers.

**UART choice (2027-01-01): 6402, not DC319.** DC319s are expensive and hard to find, and the nine in stock are better kept for the CPU V2-3TH and PDP11PC, which need two each. The 6402 is a plain 40-pin UART; the CPLD adds the DL11 registers around it.

**Design files:** `P:\SerialPrinter-TH`. Its README has the pin list, wiring and test results.

**A TU58 may not need this board at all.** The second serial port on the CPU V2-3TH is already at 176500, vector 300, the first DL address after the console and the usual place for a TU58. A TU58 emulator is a program on a PC, so a 5 V USB-to-TTL serial cable is enough, with no RS-232 converter. This was proven on 2026-12-27: RT-11 V5.7 booted over that port from tu58em on a Linux PC, and copied files between two tapes without errors.

### Addresses

The CPU board's port takes the first of the DLV11-J's four addresses, so an exact DLV11-J at its factory setting would clash with it. The card therefore needs a jumper for its base address:

| Setting | Lines | Vectors | Use |
|---|---|---|---|
| Base 176510 (default) | 176510, 176520, 176530, 176540 | 310, 320, 330, 340 | With the CPU's own port, giving five lines in an unbroken run |
| Base 176500 | 176500, 176510, 176520, 176530 | 300, 310, 320, 330 | Exact DLV11-J layout; the CPU's port must be removed from its CPLD (`CONFIG_SLU`) |

The vector shown is for receive; transmit is 4 higher.

### Hardware

- **4 × 6402 UART.** One 9.8304 MHz oscillator supplies the CPLD and a 74HC4040 divider, which gives 300 to 38400 baud by jumper.
- **2 × 74HCT244** put each UART's error flags on the bus.
- **One 84-pin ATF1508AS CPLD** for the whole bus interface: address decoding, the DL11 registers, interrupts and vectors, and the printer port. Two 74HCT245 buffers sit between it and the bus.
- **RS-232 level converters:** 2 × MAX232 for four lines. RS-422 is not needed, because the TU58 will be an emulator.
- **Connectors:** four 10-pin headers with DEC's DLV11-J pinout, so original cables fit.
- **Bus grants:** the CPLD handles the interrupt grant. The card uses no DMA, so connect bus pin A12 directly to A17 to pass the DMA grant to the next card.
- Fully through-hole.

### CPLD fit

The complete design, with four 6402s and the printer port, was fitted to one ATF1508AS on 2027-01-01. It uses 107 of 128 logic cells and leaves 5 pins free, with the pins locked. The ATF1504AS is too small.

The fitted logic passes simulation: every I/O address, all registers, all nine interrupts, false BSYNC edges, the printer, and random traffic on everything at once. It has not run on hardware.

There is no microcontroller and no firmware.

### Parallel printer port

The board also gets one parallel printer port, compatible with DEC's **LPV11**, the Q-bus version of the LP11. It is meant for the two printers on hand, an **Okidata ML320** and a **Panasonic KX-P2123**. Both are dot-matrix printers that print plain text sent to a parallel port.

| Item | Value |
|---|---|
| Status register | 177514 |
| Data register | 177516 |
| Interrupt vector | 200, on BIRQ4 |

The status register needs only three bits:

| Bit | Name | Meaning |
|---|---|---|
| 15 | Error | Printer off line, out of paper, switched off or not connected |
| 7 | Ready | The printer can take a character |
| 6 | Interrupt enable | Read and write; interrupt on ready or error |

Writing a character clears Ready. The board then sends the character, and sets Ready again when the printer is no longer busy. None of these addresses is used by the CPU board or the four serial lines.

**Connection to the printer:**

- **Connector:** a DB-25 socket with the PC printer-port pinout, so an ordinary PC printer cable fits.
- **Data:** a 74HCT574 latch, loaded by the CPLD, holds the character while the printer reads it. A jumper can hold data bit 7 low, for software that expects a 7-bit printer.
- **Strobe:** timed by the CPLD from the 9.8304 MHz oscillator. Allow about 1 µs each for data set-up, the strobe itself and data hold.
- **Status:** BUSY, paper out, select and fault come in through a 74HCT14 with pull-up resistors, arranged so that an unplugged cable reads as an error.
- **Printer reset:** through a jumper from the bus reset, because it also clears settings made on the printer.
- **Not supported:** reading data back from the printer (IEEE 1284 modes). Neither the LPV11 nor these uses need it.

**Effect on the CPLD:** the port is included in the fit above.

**Software:** RT-11, RSTS/E and 2.11BSD should all be able to use the port with their own LP11 driver. SIMH models the same registers as its `LPT` device, so each system's printer setup can be tried there before the board exists.

**Until the board is built,** a serial-to-parallel converter on the CPU's second serial port could drive either printer. Flow control must be agreed between the converter and the software, and the port is then not free for a TU58.

### Limits

- **No modem control,** as on the real DLV11-J.
- **One interrupt per character.** This is fine for a few terminals and a TU58. For many busy lines, DEC's DHV11-type multiplexers are more efficient, but this design can't imitate one. That would be a different, microcontroller-based card.

### Checks before layout

- [x] Test the CPU board's second serial port (passed 2026-12-27)
- [x] Test a TU58 emulator on it (RT-11 boots, reads and writes, 2026-12-27)
- [x] Choose the UART: 6402 (2027-01-01)
- [x] Finish and simulate the CPLD design with the printer port, and confirm that it fits with locked pins (2027-01-01)
- [x] Copy the 10-pin connector pinout, register bits and interrupt priority from the DLV11-J manual (2027-01-01)
- [x] Order the 6402s and check the data sheet: CDP6402CE. Timing is fine; the CPLD's control lines to them need pull-ups (2027-01-01)
- [ ] Get known-good ATF1508AS chips, and test the six pulled ones
- [ ] Check the strobe, BUSY and acknowledge timing in the ML320 and KX-P2123 manuals
- [ ] Check the status bits and the 7-bit or 8-bit data width against DEC's LPV11 manual; the bits above come from SIMH, which prints 7 bits
- [ ] Print a file from RT-11, RSTS/E and 2.11BSD in SIMH, and note whether each sends carriage return and line feed, so the printers' automatic line feed can be set to match

## Ethernet board

The best board to imitate is the **DELQA (M7516)**, including its DEQNA-compatible mode. It is DEC's own Q-bus Ethernet card, so the drivers already exist:

| System | Evidence of support |
|---|---|
| RSX-11M/M-PLUS with DECnet | DEQNA and DELQA are listed in DEC's DECnet-RSX manual |
| RT-11 | NQ handler, and a TCP/IP package written for the DEQNA/DELQA; a copy test ran on SIMH's version |
| RSTS/E 10.1 | Detects and enables SIMH's version |
| 2.11BSD | Includes a driver for this card family (`if_qe.c`) |

### Approach

Reuse the disk emulator design and swap the SD card for a **WIZnet W5500** Ethernet chip on the same SPI port. The rest of the card already does what a DELQA needs: registers answered by the AVR, 22-bit DMA, and an interrupt with a programmable vector.

| Part | Change from DISKEmu64 |
|---|---|
| U1 CPLD | Register addresses only: 174440 (alternate 174460) in place of the RLV12's. Both blocks are eight words, so the existing decoding fits |
| U2 CPLD | None expected |
| SD socket | Replaced by a W5500 module with its own network jack, on headers |
| AVR firmware | New DELQA emulation; the bus, DMA, console and settings code is reused |

The W5500 has a raw mode (MACRAW) that passes complete Ethernet frames, which DECnet and LAT need as well as TCP/IP. It also has 32 KB of packet memory, which helps the AVR's 16 KB.

### Why not an ESP32 first?

The ESP32 is attractive for Wi-Fi, but Wi-Fi is the difficult part:

- A Wi-Fi client can normally only send with its own hardware address. DECnet changes the card's address, so the ESP32 would have to reconnect using the new one, or translate addresses. Translation works for TCP/IP but not for DECnet.
- It would be a second processor with its own firmware, and it cannot answer the Q-bus directly, so the AVR and CPLDs would still be needed.

A wired card with a small Wi-Fi bridge on its network jack gives wireless TCP/IP with no extra development. An ESP32 module can still be tried later on the same SPI connector.

### Firmware

- Eight registers: station address, receive and transmit list addresses, vector, and control/status.
- Receive and transmit buffer lists in PDP-11 memory, read and updated by DMA.
- Setup packets, which tell the card which addresses to accept. The W5500 can only match one address, so the AVR must filter the rest itself.
- Internal loopback and self-test results, because some drivers check them at start-up.
- Left out at first: network boot, the diagnostic ROM and the faster DELQA-Plus mode.

SIMH's `pdp11_xq.c` is a complete working model of the card and the best reference alongside DEC's manual. Expect less than full 10 Mbit/s speed; the SPI port is the limit.

No existing DEQNA or DELQA replacement built on a W5500 or ESP32 was found in a short search.

### Checks before layout

- [ ] Prototype on a second v1.1-TH card, with a W5500 module wired to the SD signals and U1 reprogrammed
- [ ] Check whether any driver uses receive buffers that end on an odd byte, because the DMA logic only transfers whole words
- [ ] Confirm how quickly drivers expect the self-test and reset to finish
- [ ] Measure the supply current: the W5500 alone draws about 130 mA from the 3.3 V regulator

## Boot ROM expansion

The boot ROM chips hold 8K words, but the CPLD shows the CPU only two windows of 256 words, at 165000 and 173000. About 90 bytes are left. A third window at **166000–166777** gives room for new features.

### Effect on RAM and compatibility

- **No RAM is lost.** The window lies in the top 8 KB of the address space, which every PDP-11 reserves for devices. Usable RAM still ends at 17757777, just under 4 MB.
- **The existing entry points stay.** 165000 is still the menu and 173000 still boots the disk.
- **One limit:** no bus card can use addresses 166000–166777, because the CPU board would answer there itself. No device in SIMH's table of standard addresses is in that range, and none of the boards in this plan uses it.
- **Risk:** a program that searches the whole I/O page for devices would now find something there. The existing ROM windows already have the same effect.

### Features

- **TU58 boot** from the second serial port.
- **Set and read the time-of-year clock** from the menu. A test program that does both has already run on the CPU board.

### Starting the ROM stays a two-step process

The board still powers up in ODT, and nothing runs until it is told to. At the `@` prompt, enter `165000G` for the menu or `173000G` to boot the disk, as now. The CPLD's start-up setting does not change; its only change is the third window.

This also keeps the board easy to test: it reaches `@` by itself even with missing or faulty ROMs.

### Possible later feature: auto-boot

Auto-boot at power-on is not part of this expansion. If it is added later, make it a separate, optional CPLD version, so that the normal one still starts in ODT. It would start the ROM at 173000, and the code there would begin with a countdown that any key stops.

### Status and checks

- A trial compile of the third window fits the ATF1508AS with the same pins. It has not been tried on hardware.
- [ ] Write the new code and check that it fits in the extra 256 words
- [ ] Test in simulation, then on the CPU board: old entry points, RAM test, TU58 boot, clock, and that power-on still stops at `@`
- [ ] Build both ROM versions, for the CPU V2-3TH and PDP11PC

## TU58 storage box

A small stand-alone box that behaves like DEC's TU58 tape drive, with tape images on an SD card. The real TU58 was also a serial device, so this uses no bus slot: it plugs into the CPU's second serial port at 176500, or a line on the serial board.

Each tape holds only 256 KB and the link is slow. It suits moving files, small bootable tools and rescue work, not everyday storage.

1. **Start with a program on a Linux PC (working since 2026-12-27).** [tu58em](https://ak6dn.github.io/PDP-11/TU58/tu58em) serves tape images. [tu58fs](https://retrocmp.com/tools/tu58fs/259-tu58fs-overview) can also present a normal directory as an RT-11 or XXDP tape, which makes it an easy way to move files.
2. **Then build the box:** a microcontroller board with an SD socket, two drive units, and buttons or a small display to choose images.

**Design ready (2026-12-27). The PCBs and enclosure are due the week of 2027-01-04:** firmware, schematics, routed boards with gerbers, a printable case and instructions are in `P:\tu58pico`. Start with its README.

### Checks before layout

- [x] Test the CPU board's second serial port (passed 2026-12-27)
- [x] Read and write a tape from RT-11 with a PC emulator (passed 2026-12-27; the copied files match byte for byte)
- [x] Confirm that the port can send a BREAK, which the TU58 uses for start-up (passed 2026-12-27)
- [x] Use 5 V serial levels, or level shifters if the microcontroller runs at 3.3 V (the example schematic uses a 74AHCT125)
- [ ] Test the firmware on a real Pico with the display module and SD socket

## General I/O board

A card compatible with DEC's **DRV11**: 16 outputs, 16 inputs and two interrupt request lines, for switches, lights, relays and home-made projects. Programs drive it directly through three registers.

| Address | Register |
|---|---|
| 167770 | Control and status |
| 167772 | Output data |
| 167774 | Input data |

- **Interrupt vectors need a jumper.** The DRV11's usual vectors, 300 and 304, belong to the CPU's second serial port, and the serial board uses 310 to 344. Use 350 and 354 by default.
- **Hardware:** one CPLD, 74HCT574 latches for the outputs, 74HCT245 buffers for the inputs, and two 40-pin headers. Fully through-hole, with no firmware.
- **Protection:** series resistors on the inputs and outputs, because this card will be connected to experiments.

### Checks before layout

- [ ] Check the registers, handshake signals and connector pinout against the DRV11 manual
- [ ] Run a trial CPLD fit to choose the chip

## Terminal

A stand-alone VT100-style terminal, so that the system needs no PC. The aim is the look and movement of a real VT100, which the ESP32-based VGA terminals tried earlier did not give: the emulation was good, but the font and the smooth scroll were not.

### What makes a VT100 look right

| Feature | Real VT100 | Common small terminals |
|---|---|---|
| Character cell | 10 dots wide, 10 lines high; 800 × 240 dots in all | Often 8 dots wide, so the DEC font can't be shown properly |
| Dot stretching | Each dot is lengthened by one dot time, giving the solid, rounded strokes | Usually missing |
| Smooth scroll | At most 6 text lines a second, moving one scan line at a time | Often missing, or a delayed jump scroll |

Smooth scroll also needs XON/XOFF flow control, so that the computer waits while the screen moves.

[VersaTerm](https://github.com/dhansel/VersaTerm), a well-made Raspberry Pi Pico terminal, lists the same limits in its own readme: 8-dot characters and no true smooth scroll. Changing to another small board with ordinary terminal firmware would therefore not solve the problem.

### Approach

1. **Try the real VT100 firmware in simulation.** [terminal-simulator](https://github.com/larsbrinkhoff/terminal-simulator) runs DEC's own ROM code and character generator on Linux, and can connect straight to a serial port. This needs no new hardware.
2. **If it looks right, put it on a Raspberry Pi** with a monitor and a USB keyboard, as a dedicated terminal.
3. **Build custom hardware only if the Pi is not good enough.** An FPGA or a fast microcontroller would generate 800 dots by 480 lines at 60 Hz, showing each VT100 line twice, and move the picture one scan line per screen refresh.

### Checks

- [ ] Judge the font and smooth scroll of terminal-simulator on the Linux PC, at 60 Hz
- [ ] Check that BREAK, XON/XOFF and the SET-UP screen work with the CPU board
- [ ] Measure how long a Raspberry Pi takes to start, and whether it scrolls without tearing
- [ ] Use a USB serial adapter or level shifter: the CPU board's serial port is 5 V, and a Raspberry Pi's pins are 3.3 V only

## Disk images: XXDP and RSX-11M-PLUS

Both are software only. Build and boot them in SIMH first, like the existing RT-11, RSTS/E and 2.11BSD images.

- **XXDP** is DEC's diagnostic system, for testing the CPU, memory and each new card. Bitsavers has [RL02 images of versions 2.2 and 2.5](https://bitsavers.org/bits/DEC/pdp11/discimages/rl02/). Version 2.5 is newer, but users report that some tests are only on 2.2, so keep both. Some DEC tests expect exact DEC hardware, so a failure on a compatible board is not always a fault.
- **RSX-11M-PLUS** is DEC's multi-user real-time system. It makes good use of 4 MB, and its DECnet support suits the Ethernet board.

### Checks

- [ ] Boot XXDP in SIMH from a disk type that the disk card can emulate (RL02 or MSCP)
- [ ] Find out which XXDP tests suit a DCJ11, the memory, and the serial and disk controllers
- [x] Read the RSX-11M-PLUS licence terms. Mentec's hobbyist licence covers versions up to V3.0, on an emulator only, so it doesn't cover V4.6 or real hardware. Don't publish the image
- [x] Install RSX-11M-PLUS V4.6 to an RD54 image and boot it in SIMH as an 11/93 (done 2026-12-27)
- [x] Boot it on the hardware from the disk card (2027-01-01)

## Optional extras

These are not needed for a complete system, and are not in the order of work.

- **Bus test card:** an extender with test points, LEDs for the main bus signals, and jumpers that pass the grants through. Worth reconsidering if a new card proves hard to debug.
- **GPIB card (DEC's IBV11):** only useful with test instruments that have a GPIB port.

## Order of work

### Storage

Each stage ends with a check that must pass before the next one starts.

1. **Finish v1.1-TH.** RT-11, RSTS/E, 2.11BSD and RSX-11M-PLUS all boot and pass their first tests (2027-01-01). A 2.11BSD copy loop ran for about 8.5 hours with no errors reported. The A16-A21 first-read fault is fixed by `PDP11V23-08` on the CPU board; 2.11BSD and RT-11 pass with it, without the firmware workaround. Left: RSTS/E and RSX-11M-PLUS with `-08`.
2. **Fit an industrial SD card.** Check: the same boot, on the new card.
3. **Separate the storage driver** in the firmware, still using SD. Check: nothing changes for the PDP-11.
4. **Prototype USB** with a CH376S module on v1.1-TH. Check: RT-11 boots from a USB stick.
5. **Lay out V2-USB or V2-CF.** Check: all the V1 checkout steps pass on the new board.
6. **Prototype the floppy controller** on a breadboard. Check: it reads and writes a whole disk without errors.
7. **Lay out V2-Floppy.** Check: a disk written on it boots, and reads in another machine.
8. **Emulated tape, then a real tape drive.** Check: a backup restores correctly.

The A16-A21 first-read fault was the main risk to the V2 boards, because they all rely on the same Q-bus side. It is fixed in the CPU board's CPLD, and the Q-bus side of the card needs no change for it. Keep the firmware's extra DMA read in the V2 cards, for CPU boards with a CPLD older than `-08`.

One weakness remains on the CPU board: A16-A21 at the RAM are not driven during the data part of a DMA read. No failure is known. Decide on the U13 change before ordering new CPU boards (see "Known issues" in the [CPU V2-3TH readme](https://github.com/danwerner21/PDP-11-CPU-V2-3-TH)).

### Serial and printer

1. **Test a TU58 emulator on the CPU's second serial port.** Done 2026-12-27: RT-11 boots from tape and copies files without errors.
2. **Finish the CPLD design,** including the printer port. Done 2027-01-01: it simulates correctly and fits the ATF1508AS with locked pins.
3. **Lay out the board.** Check: all four lines run terminals at once, and a TU58 emulator works on one of them. Both printers print a long listing without lost characters, and taking the printer off line shows as an error.

### Ethernet

This starts after storage stage 1.

1. **Prototype on a v1.1-TH card** with a W5500 module. Check: the card sends and receives frames from its own console.
2. **Emulate the DELQA registers and buffer lists.** Check: an operating system finds the card and enables it.
3. **Run real traffic.** Check: TCP/IP under 2.11BSD or RT-11, then DECnet under RSX.
4. **Lay out the board.** Check: the same tests pass on it.

### General I/O

1. **Fit the CPLD design,** then lay out the board. Check: with outputs wired to inputs, every pattern reads back correctly and both interrupts work.

### No bus slot needed

These don't depend on each other, except that TU58 boot needs the larger ROM.

1. **TU58 emulator on a PC.** Done 2026-12-27: RT-11 boots from tape and copies files both ways without errors.
2. **Boot ROM expansion.** The TU58 boot code already works when typed in through ODT, in 84 words. No auto-boot: it still starts from ODT. Check: clock and TU58 boot work, and the old commands still do.
3. **XXDP image.** Check: it boots on the hardware and the CPU and memory tests pass.
4. **Terminal.** Check: the font and smooth scroll look right on the Linux PC before any hardware is bought.
5. **RSX-11M-PLUS image.** Done 2027-01-01: it boots on the hardware, and a full disk read shows no disk errors.
6. **TU58 box.** Check: it passes the same tests as the PC emulator.

### Slots

The backplane has five slots. The CPU, one disk card, the serial and printer card, the Ethernet card and the general I/O card fill all of them. PDP11PC has its CPU on the mainboard, so the same set of cards leaves one slot free.

Each extra storage card takes a slot. A second one, such as the floppy card, uses PDP11PC's free slot, but in the backplane it has to replace another card.

## Open decisions

- [ ] Which controller do the next cards use: the Curiosity Nano, repositioned, or a different one? And how is it mounted? See [Controller and mounting](#controller-and-mounting).
- [ ] Is V2-USB or V2-CF laid out first? USB is less work and leads to tape; CF has the better-documented media.
- [ ] Must the boards stay fully through-hole? That decides between modules or adapters and surface-mount parts.
- [ ] Which floppy drives and disks matter: real RX50 and RX33 disks, or 3.5-inch disks between your own machines?
- [ ] Is emulated tape enough, or is there a USB tape drive to support?
- [ ] Are four more serial lines enough?
- [x] Should the printer port stay on the serial board? Yes (2027-01-01)
- [ ] Is TCP/IP the first goal for Ethernet, as assumed here for now, and under 2.11BSD or RT-11?
- [ ] Is a Raspberry Pi acceptable for the terminal, given that it takes time to start, or should it be instant-on hardware?
- [ ] Is Wi-Fi through an external bridge acceptable?

## Sources

Figures for v1.1-TH come from its own schematic, PCB, CPLD fitter reports and firmware.

- [Kingston Industrial SD datasheet](https://www.kingston.com/datasheets/SDIT_us.pdf): endurance and power-fail protection
- [Transcend CF220I datasheet](https://tw.transcend-info.com/products/images/modelpic/701/No3147_20150916_Datasheet_CF220I%20v1.2.pdf): CF endurance, supply voltage and modes
- [WCH CH375 datasheet](https://bitsavers.mirrorservice.org/components/wch/_dataSheets/CH375.PDF): sector commands of the closely related chip
- [Western Digital WD37C65C data book](https://bitsavers.mirrorservice.org/components/westernDigital/_dataBooks/1991_SystemLogic_Imaging_Storage/31_WD37C65C.pdf): data rates, clocks and package
- [SIMH PDP-11 I/O table](https://github.com/simh/simh/blob/master/PDP11/pdp11_io_lib.c): TMSCP, serial and Ethernet addresses and vectors
- [DLV11-J user's guide](https://archive.decromancer.ca/bitsavers.org/pdf/dec/qbus/EK-DLV1J-UG-001_DLV11-J_Users_Guide_Oct78.pdf) and [Computer History Wiki](https://gunkies.org/wiki/DLV11-J_asynchronous_serial_line_interface): addresses, vectors, speeds and connectors
- [SIMH LP11/LPV11 model](https://github.com/simh/simh/blob/master/PDP11/pdp11_lp.c): printer registers, status bits and interrupts
- [NetBSD lp(4)](https://man.netbsd.org/vax/lp.4) and [CHARON-VAX manual](https://stromasys.atlassian.net/wiki/spaces/DocCHVAXv47W/pages/57574001/Specific+Controllers): printer address 177514; the second also gives vector 200 for the LPV11, seen only as a search summary
- [Okidata ML320 manual](https://www.manualslib.com/manual/696890/Okidata-Ml320.html?page=41): BUSY signal, seen only as a search summary
- [VT100 technical manual, chapter 4](https://vt100.net/docs/vt100-tm/chapter4.html) and [VT100 user guide](https://vt100.net/docs/vt100-ug/chapter3.html): character cell, dot stretching and smooth scroll speed
- [terminal-simulator](https://github.com/larsbrinkhoff/terminal-simulator) and [VersaTerm](https://github.com/dhansel/VersaTerm) readmes: terminal features and limits
- [tu58em](https://ak6dn.github.io/PDP-11/TU58/tu58em): TU58 emulator, source read and used on the hardware
- [tu58fs](https://retrocmp.com/tools/tu58fs/259-tu58fs-overview): TU58 emulator, seen only as a search summary
- [XXDP images on Bitsavers](https://bitsavers.org/bits/DEC/pdp11/discimages/rl02/) and [a discussion of the versions](https://classiccmp.org/mailman3/hyperkitty/list/test-drb@ccmp.vtda.org/message/2IR4OPQ7UUAELP5C5OXTTVKPU4NG747D): seen only as search summaries
- [DELQA notes](http://hampage.hu/dr/delqa.html): addresses and operating modes
- [SIMH DELQA model](https://github.com/simh/simh/blob/master/PDP11/pdp11_xq.c): registers, behaviour and operating system tests
- [DECnet-RSX manual](https://ftp.mirrorservice.org/sites/www.bitsavers.org/pdf/dec/decnet/decnetRSX/4.3_Oct87/AA-EB28B-TC_DECnet-RSX_Network_Management_Concepts_and_Procedures_Oct87.pdf) and [RT-11 TCP/IP package](https://ftp.trailing-edge.com/pub/rt11freewarev2/split/decus11/110939/rthtml/rtdoc.htm): supported Ethernet cards, seen only as search summaries
- [2.11BSD driver](https://www.tuhs.org/cgi-bin/utree.pl?file=2.11BSD/sys/pdpif/if_qe.c): `if_qe.c`
- [W5500 datasheet](https://docs.wiznet.io/img/products/w5500/W5500_ds_v110e.pdf): raw mode, memory and supply current

The CH376 datasheet itself could not be opened for this plan. CH376S statements are based on search summaries and the CH375, and must be checked against it before layout. The same goes for DEC's LPV11 manual and the KX-P2123 manual. The printer strobe timing is a typical value for Centronics ports, not taken from either printer's manual. The DRV11 addresses and vectors come from general knowledge and must be checked against its manual. The notes on Wi-Fi addressing come from general knowledge and were not confirmed from a source.
