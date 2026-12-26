# PDP-11/Hack board plan: DISKEmu64 V2, serial and Ethernet

2026-12-25 · Dan Werner

This plan covers two new boards, a serial interface and an Ethernet card, and new versions of the [DISKEmu64 v1.1-TH](https://github.com/danwerner21/DISKEmu64-v5-1a-TH) disk emulator card, which is the boot device for the [CPU V2-3TH](https://github.com/danwerner21/PDP-11-CPU-V2-3-TH). It is exploratory: no design files have been changed for it.

## Summary

The plan has two parts:

- **DISKEmu64 V2:** three board versions built on one shared Q-bus design: USB, CompactFlash and floppy. Tape is a firmware project on top of the USB board, not a fourth board.
- **Two new boards:** a serial card compatible with DEC's DLV11-J, and an Ethernet card compatible with DEC's DELQA.

| Board | Purpose | New hardware | Firmware work | Size |
|---|---|---|---|---|
| V2-USB | Convenient media, and a route to tape | CH376S USB host and USB-A socket; SD socket stays | New block driver | Small |
| V2-CF | Longest-lived media, simple wiring | CF socket replaces SD; no extra logic expected | New block driver on the shared data bus | Medium |
| V2-Floppy | Interchangeable media | WD37C65C controller, latch, 34-pin header; SD socket stays | Track and sector driver, formatting, media change | Large |
| Serial | Terminals and TU58 tape units | 4 × DC319, one CPLD, RS-232 converters | None; CPLD logic only | Small to medium |
| Ethernet | Networking with DEC's own drivers | DISKEmu64 design with a W5500 in place of SD | DELQA emulation | Large |

**The wear problem can be fixed today without a new board.** An industrial pSLC SD card fits the existing socket and carries a published endurance rating. V2 is then worth building for the media themselves, not as an urgent repair.

Recommended order: get the current SD board booting, fit an industrial card, prototype USB with a cheap module, then build V2-USB or V2-CF, and V2-Floppy last. The serial board does not depend on any of this and can be built at any time. The Ethernet board should wait until the disk card's DMA is proven.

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

The Q-bus side stays as it is on v1.1-TH: same CPLD designs, pinouts and register addresses. Once v1.1-TH boots, any later fault can be looked for on the storage side.

- **One storage driver interface.** Nearly all disk access already goes through three routines: read a block, write a block, and transfer several blocks. V2 adds start-up and media-change to that list, and each board supplies its own version.
- **The multi-block routine needs care.** It moves data straight between the card and Q-bus DMA, so each board needs its own.
- **Fewer Nano modifications.** The crystal pins are still needed as I/O, but the board layout should make every other change as simple as possible.
- **Fixes from v1.1-TH.** Collect anything found during its bring-up before starting a V2 layout.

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

- CF cards accept 5 V or 3.3 V. Running the card and Port C at 5 V removes the 3.3 V regulator, and the Nano keeps its R204 resistor and needs no VDDIO2 jumper.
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

A four-line serial card using the DC319s already in stock, compatible with DEC's DLV11-J (M8043). To software every line is a standard DL11, so terminals, printers and TU58 tape units need no special drivers.

**A TU58 may not need this board at all.** The second serial port on the CPU V2-3TH is already at 176500, vector 300, the first DL address after the console and the usual place for a TU58. A TU58 emulator is a program on a PC, so a 5 V USB-to-TTL serial cable should be enough, with no RS-232 converter. That port has not been tested yet, so trying it is the first step.

### Addresses

The CPU board's port takes the first of the DLV11-J's four addresses, so an exact DLV11-J at its factory setting would clash with it. The card therefore needs a jumper for its base address:

| Setting | Lines | Vectors | Use |
|---|---|---|---|
| Base 176510 (default) | 176510, 176520, 176530, 176540 | 310, 320, 330, 340 | With the CPU's own port, giving five lines in an unbroken run |
| Base 176500 | 176500, 176510, 176520, 176530 | 300, 310, 320, 330 | Exact DLV11-J layout; the CPU's port must be removed from its CPLD (`CONFIG_SLU`) |

The vector shown is for receive; transmit is 4 higher.

### Hardware

- **4 × DC319**, wired as on the CPU board, with three baud-rate jumpers per line. One 9.8304 MHz oscillator supplies the CPLD, which divides it by 16 for the 614.4 kHz baud clock.
- **One 84-pin CPLD, either an ATF1504AS or an ATF1508AS,** for the whole bus interface: address decoding, interrupts and vectors, the baud clock divider, and the data path between the bus and the DC319s. See the trial fit below.
- **RS-232 level converters:** 2 × MAX232 for four lines. RS-422 is not needed, because the TU58 will be an emulator.
- **Connectors:** four 10-pin headers with DEC's DLV11-J pinout, so original cables fit.
- **Bus grants:** the CPLD handles the interrupt grant. The card uses no DMA, so connect bus pin A12 directly to A17 to pass the DMA grant to the next card.
- Fully through-hole.

### CPLD choice

A trial version of the logic was run through the Atmel fitter on 2026-12-25. It has not been simulated or tried on hardware.

| Option | Pins used | Logic cells used | Result |
|---|---|---|---|
| One 84-pin ATF1504AS, no bus buffers | 61 of 64 | 62 of 64 | Fits, almost full |
| One 84-pin ATF1508AS, same pinout | 61 of 64 | 79 of 128 | Fits, with room for changes |
| One 84-pin ATF1504AS with two 74HCT245 bus buffers | 45 of 64 | 58 of 64 | Fits; frees pins but few cells |
| Two 44-pin ATF1504AS with two 74HCT245 bus buffers | 32 and 22 of 32 | 21 and 37 of 64 | Fits |

Pin counts include the four JTAG pins. One 44-pin ATF1504AS is not enough, because it has too few pins.

**Lay the board out for one 84-pin socket.** The ATF1504AS and ATF1508AS have the same power and JTAG pins, and the fitter accepted an identical signal pinout on both, so either chip can be fitted. Start with an ATF1508AS during development, because a small logic change could overflow the ATF1504AS. The two-chip version is the fallback if only 44-pin parts can be found.

There is no microcontroller and no firmware. The CPLD logic can start from the DC319 and interrupt sections of the CPU board's CPLD, which are proven for the console line.

### Limits

- **No modem control,** as on the real DLV11-J.
- **One interrupt per character.** This is fine for a few terminals and a TU58. For many busy lines, DEC's DHV11-type multiplexers are more efficient, but the DC319 can't imitate one. That would be a different, microcontroller-based card.

### Checks before layout

- [ ] Test the CPU board's second serial port, then a TU58 emulator on it
- [ ] Confirm from the DC319 data sheet the character formats it supports, and that it can send a break, which the TU58 uses for start-up
- [ ] Finish and simulate the CPLD design, then confirm it still fits both chips with the same locked pins
- [ ] Check the stock and price of the 84-pin chips; distributor listings disagree on whether the ATF1504AS-10JU84 is still made
- [ ] Copy the 10-pin connector pinout from the DLV11-J manual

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

## Order of work

### Storage

Each stage ends with a check that must pass before the next one starts.

1. **Finish v1.1-TH.** Check: RT-11 boots from SD and survives repeated writes.
2. **Fit an industrial SD card.** Check: the same boot, on the new card.
3. **Separate the storage driver** in the firmware, still using SD. Check: nothing changes for the PDP-11.
4. **Prototype USB** with a CH376S module on v1.1-TH. Check: RT-11 boots from a USB stick.
5. **Lay out V2-USB or V2-CF.** Check: all the V1 checkout steps pass on the new board.
6. **Prototype the floppy controller** on a breadboard. Check: it reads and writes a whole disk without errors.
7. **Lay out V2-Floppy.** Check: a disk written on it boots, and reads in another machine.
8. **Emulated tape, then a real tape drive.** Check: a backup restores correctly.

The main risk to the whole plan is stage 1: v1.1-TH has not booted yet, and every V2 board relies on its Q-bus side.

### Serial

1. **Test the CPU's second serial port,** then a TU58 emulator on it. Check: a tape directory reads without errors.
2. **Finish the CPLD design.** Check: it simulates correctly and fits both chips with the same locked pins.
3. **Lay out the board.** Check: all four lines run terminals at once, and a TU58 emulator works on one of them.

### Ethernet

This starts after storage stage 1.

1. **Prototype on a v1.1-TH card** with a W5500 module. Check: the card sends and receives frames from its own console.
2. **Emulate the DELQA registers and buffer lists.** Check: an operating system finds the card and enables it.
3. **Run real traffic.** Check: TCP/IP under 2.11BSD or RT-11, then DECnet under RSX.
4. **Lay out the board.** Check: the same tests pass on it.

The backplane has five slots. The CPU, one disk card, the serial card and the Ethernet card use four of them.

## Open decisions

- [ ] Is V2-USB or V2-CF laid out first? USB is less work and leads to tape; CF has the better-documented media.
- [ ] Must the boards stay fully through-hole? That decides between modules or adapters and surface-mount parts.
- [ ] Which floppy drives and disks matter: real RX50 and RX33 disks, or 3.5-inch disks between your own machines?
- [ ] Is emulated tape enough, or is there a USB tape drive to support?
- [ ] Are four more serial lines enough?
- [ ] Is TCP/IP the first goal for Ethernet, as assumed here for now, and under 2.11BSD or RT-11?
- [ ] Is Wi-Fi through an external bridge acceptable?

## Sources

Figures for v1.1-TH come from its own schematic, PCB, CPLD fitter reports and firmware.

- [Kingston Industrial SD datasheet](https://www.kingston.com/datasheets/SDIT_us.pdf): endurance and power-fail protection
- [Transcend CF220I datasheet](https://tw.transcend-info.com/products/images/modelpic/701/No3147_20150916_Datasheet_CF220I%20v1.2.pdf): CF endurance, supply voltage and modes
- [WCH CH375 datasheet](https://bitsavers.mirrorservice.org/components/wch/_dataSheets/CH375.PDF): sector commands of the closely related chip
- [Western Digital WD37C65C data book](https://bitsavers.mirrorservice.org/components/westernDigital/_dataBooks/1991_SystemLogic_Imaging_Storage/31_WD37C65C.pdf): data rates, clocks and package
- [SIMH PDP-11 I/O table](https://github.com/simh/simh/blob/master/PDP11/pdp11_io_lib.c): TMSCP, serial and Ethernet addresses and vectors
- [DLV11-J user's guide](https://archive.decromancer.ca/bitsavers.org/pdf/dec/qbus/EK-DLV1J-UG-001_DLV11-J_Users_Guide_Oct78.pdf) and [Computer History Wiki](https://gunkies.org/wiki/DLV11-J_asynchronous_serial_line_interface): addresses, vectors, speeds and connectors
- [DELQA notes](http://hampage.hu/dr/delqa.html): addresses and operating modes
- [SIMH DELQA model](https://github.com/simh/simh/blob/master/PDP11/pdp11_xq.c): registers, behaviour and operating system tests
- [DECnet-RSX manual](https://ftp.mirrorservice.org/sites/www.bitsavers.org/pdf/dec/decnet/decnetRSX/4.3_Oct87/AA-EB28B-TC_DECnet-RSX_Network_Management_Concepts_and_Procedures_Oct87.pdf) and [RT-11 TCP/IP package](https://ftp.trailing-edge.com/pub/rt11freewarev2/split/decus11/110939/rthtml/rtdoc.htm): supported Ethernet cards, seen only as search summaries
- [2.11BSD driver](https://www.tuhs.org/cgi-bin/utree.pl?file=2.11BSD/sys/pdpif/if_qe.c): `if_qe.c`
- [W5500 datasheet](https://docs.wiznet.io/img/products/w5500/W5500_ds_v110e.pdf): raw mode, memory and supply current

The CH376 datasheet itself could not be opened for this plan. CH376S statements are based on search summaries and the CH375, and must be checked against it before layout. The same goes for the DC319 data sheet. The notes on Wi-Fi addressing come from general knowledge and were not confirmed from a source.
