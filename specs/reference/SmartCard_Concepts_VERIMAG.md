---
title: Smart Card Concepts
standard: ISO/IEC 7816
version: N/A
publisher: University of Limoges (Academic)
topic: Smart card hardware, standards, manufacturing, and OS concepts
---

# Smart Card Concepts

## Magnetic-Strip Cards

Defined by ISO 7811-2 (properties), -4 (coding), -5 (location of the magnetic stripes). Storage capacity 1000 bits.

| Feature | Track 1 | Track 2 | Track 3 |
|---------|---------|---------|---------|
| Amount of Data | 79 char | 40 char | 107 char |
| Data Coding | 6 bit alpha | 4 bit BCD | 4 bit BCD |
| Data density | 210 bpi | 75 bpi | 210 bpi |
| Writing | Not Allowed | Allowed | Allowed |

## What is a Smart Card?

A piece of silicon on a plastic body. A very secure way of storing a small amount of sensitive data.

## Smart Card Types

- Memory card: Simple, Protected, Dedicated
- Microprocessor card: Proprietary, Open (with Crypto Processor)

## Contact vs. Contactless

### Contact Cards

- Electrical connections between the chip and the module (wire bonding process)
- 8 contacts (`C1`-`C8`) but only 6 used (see ISO 7816-2)
- `C6` used as Vpp while EEPROM were not embedding charge pump
- Supply voltage 2.7V (SIM) to 5.5V (standard TTL) and clock provided by the reader

### Contactless Cards (NFC)

- No electrical connection (RFID technology), use of inductive coupling to supply power to the chip
- Need: modulator, demodulator, anti-collision mechanism, voltage regulator, reset generator and an aerial
- For data transfer all known digital modulation techniques can be used (ASK, FSK and PSK)
- Standards: close coupling ISO/IEC 10536 (3-5 MHz), proximity cards ISO/IEC 14443 (13.56 MHz) and Hand Free Cards ISO/IEC 15693
- Used for public transportation, ski pass, access control, payment with GSM

### Form Factor

- With contact: ISO 7810, 7816-1, 7816-2; USB
- Contactless: several standards
- Hybrids
- Buttons: iButton (1-wire), JavaRing
- Dongle (serial, parallel, USB, MMC)

## Microprocessor Architecture

Components: CPU, Co-processor, Security + Sleep Mode Logic, RAM, ROM, PROM, EEPROM, RNG, Interrupt Module, I/O.

Connections: Vcc, Ground, Reset, Clock, Vpp, I/O via Data Bus and Address Bus through Microcontact, Microchip, and Micromodule.

### Types of Memory

- **ROM**: CPU only, no access. Used for embedded Operating System.
- **EPROM**: Write once, read forever. Used for initialization area (e.g. lock bytes).
- **EEPROM**: Write, erase, read. Used to store applicative data or added functionalities.
- **RAM**: Write, erase, read. Used during power-on sessions only.

### New Non-Volatile Memories

**Flash EEPROM Memory:**

- Advantages: Same memory for Program and Data; Time to Market reduced for prototyping; Cell size ratio vs EEPROM is 1/3 smaller
- Disadvantages: Granularity 512x32 compared with 1-byte access; Erase time more important than EEPROM; Cell size larger than ROM

**FeRAM:**

- Advantages: Same memory for Program, Data, and computing area (RAM); Same access time for Read, Erase, and Write (same as DRAM); Cell size ratio vs EEPROM is 1/3 smaller
- Disadvantages: Technology under development

### Smart Card Memory Comparison

| Property | RAM | EEPROM | Flash | FeRAM |
|----------|-----|--------|-------|-------|
| Persistency | No | Yes | Yes | Yes |
| Read access | 0.1 us | 0.15 us | 0.15 us | 0.15 us |
| Write | 0.1 us | 10 us | 10 us | 0.4 us |
| Erase | - | 5 ms | 100 ms | - |
| Granularity | - | 4 bytes | 64 bytes | - |
| Cycles | Unlimited | 10^6 | - | - |

### Smart Card vs. PC

| Resource | Smart Card | PC | Ratio |
|----------|-----------|-----|-------|
| RAM | 1 KB | 128 MB | 130,000 |
| Storage | 64 KB | 6 GB | 100,000 |
| Baud rate | 192 kbits | 100 Mbits | ~500 |
| CPU Speed | 20 MIPS | 500 MIPS | 25 |

## ISO/IEC 7816 Standards

Integrated circuit cards with contacts:

- **ISO/IEC 7816-1**: Physical characteristics
- **ISO/IEC 7816-2**: Dimension and location of contacts
- **ISO/IEC 7816-3**: Electronic signals and transmission protocols
- **ISO/IEC 7816-4**: Inter-industry commands and file system
- **ISO/IEC 7816-5**: Registration system for applications in IC card
- **ISO/IEC 7816-6**: Inter-industry data elements
- **ISO/IEC 7816-7**: Inter-industry commands for Structured Card Query Language (SCQL)
- **ISO/IEC 7816-8**: Security architecture and related inter-industry commands

### ISO/IEC 7816-1 (7810)

Governs the physical characteristics of a smart card: 85 mm x 54 mm, thickness 0.76 mm.

### ISO/IEC 7816-2

Governs the dimension and location of the chip contacts:

| Pin | Function |
|-----|----------|
| 1 | Vcc |
| 2 | RST |
| 3 | CLK |
| 4 | RFU |
| 5 | GND |
| 6 | Vpp |
| 7 | I/O |
| 8 | RFU |

### ISO/IEC 7816-3

Electrical characteristics:
- Clock frequency 1 MHz to 5 MHz
- Communication speed

Transmission protocols:
- `T=0`, `T=1`, `T=CL` defined
- `T=14` reserved for proprietary protocols

Answer to Reset (ATR) and Protocol Type Selection (PTS):
- If several protocols supported or if parameters need to be adjusted
- Negotiable mode and specific mode

### Smart Card / Reader Exchange

The card NEVER initiates a communication with the reader.

Sequence:
1. Smart card introduction
2. Response to ATR
3. Protocol negotiation (PTS)
4. Negotiation answer (PTS)
5. Command APDU
6. Answer APDU
7. End of session

### Answer To Reset

Starts the smart card program. Data elements: `TS`-`T0`-`Tabcd`-`T1...k`-`TCK`

- `TS`: Byte coding convention (`3B` direct, `3F` inverse)
- `T0`: Format characters
- `Ta,b,c,d`: Interface characters
- `T1..Tk`: Historical characters to identify OS, version number of the ROM mask (can be omitted)
- `TCK`: XOR checksum from `T0` to the last byte before `TCK`

### Protocol Type Selection

- Needed only if the terminal wants to modify parameters
- If the card agrees, it sends the PTS back to the terminal
- Otherwise the terminal executes a reset (warm => protocol change)
- Only one PTS after the ATR

### Transmission Protocols

| Protocol | Meaning | Standard |
|----------|---------|----------|
| `T=0` | Asynchronous, half duplex, byte oriented | 7816-3 |
| `T=1` | Asynchronous, half duplex, block oriented | 7816-3 |
| `T=2` | Asynchronous, full duplex, block oriented (TBS) | 10536-4 |
| `T=14` | National functions | No ISO |

`T=0` most widely used (1989), `T=1` block oriented. `T=14` Japan and Germany.

**T=0 details:**
- Byte oriented, serial transmission (1 start bit, 8 bits data, 1 parity bit, 2 stop bits)
- Transmission error (parity only) 2 ETU mute ("0")

**T=1 details:**
- Block oriented. Header: NAD, PCB, LEN; Data: INF, CRC
- NAD: 3 bits destination address, 3 bits source address
- PCB defines the kind of block:
  - I (#block, more): numbered mod 2, more=1 means another block follows
  - R (#block, error): numbered mod 2, next expected block
  - S: specific command (RESYNC, IFS, ABORT, WTX)

## Application Protocol Data Unit (APDU)

Independence of application versus low layers. An APDU contains either a command message or a response message.

### Command APDU Syntax

| Field | Size | Description |
|-------|------|-------------|
| `CLA` | 1 byte | Class |
| `INS` | 1 byte | Instruction |
| `P1` | 1 byte | Parameter 1 |
| `P2` | 1 byte | Parameter 2 |
| `Lc` | 1 byte | Length of command data |
| Data | Lc bytes | Command data |
| `Le` | 1 byte | Expected length of the response |

`Lc` and `Le` are mutually exclusive in some cases.

### Response APDU Syntax

| Field | Size | Description |
|-------|------|-------------|
| Data | Le bytes | Response data |
| `SW1` | 1 byte | Status Word 1 |
| `SW2` | 1 byte | Status Word 2 |

### CLA Class Byte

| b7-b4 | b3 | b2 | b1-b0 | Meaning |
|--------|----|----|--------|---------|
| `0` | x | x | Logical channel number | Structure and coding compliant with 7816-4 |
| `8`,`9` | - | - | - | User specific codes |
| `A` | - | - | - | Structure and code defined in additional document |

- b3=0: No secure messaging
- b3=1 (not authentic): Secure messaging header not authentic
- b3=1 (authentic): Secure messaging header authentic

| Class | Application |
|-------|-------------|
| `80` | Electronic purse compliant with EN 1546-3 |
| `8x` | Credit card compliant with EMV-2 |
| `A0` | GSM compliant with prETS 300 608/GSM 11.11 |

### Four APDU Cases

- **Case 1**: Lc=0 and Le=0
- **Case 2**: Lc=0 and Le<>0 (Warning: Le=0 means 256 bytes expected)
- **Case 3**: Lc<>0 and Le=0
- **Case 4**: Lc<>0 and Le<>0

The difference between case 1 and 2 is made with the command, not at the protocol level.

For Case 4, response with `9F XX` requires a subsequent GET RESPONSE command (`A0 C0 ... XX`).

### Return Codes

`SW1 SW2` = `90 00`: command successful. `63 xx` or `65 xx` means EEPROM has been modified. More than 50 different return codes defined by standard.

| Category | SW1 SW2 |
|----------|---------|
| Normal processing | `90 00` |
| Bytes still available | `61 xx` |
| Warning (non-volatile unchanged) | `62 xx` |
| Warning (non-volatile changed) | `63 xx` |
| Execution error (non-volatile unchanged) | `64 xx` |
| Execution error (non-volatile changed) | `65 xx` |
| Checking error | `67 xx` to `6F xx` |

## ISO/IEC 7816-4 File System

- No user programs, no memory management, no parallelism
- Defines the file system: specifies contents of messages (commands, responses), structure of files and data
- Defines the security architecture: access methods to files and data, methods for secure messaging
- Also defines the filter mechanism

## Manufacturing Cycle

### Phase 1: Wafer to Module

1. **Wafer production**: Silicon wafer fabrication
2. **Testing**: Electrical test; defective chips marked with ink drop
3. **Sawing**: Cutting silicon wafer into individual chips
4. **Die Bonding**: Gluing the chip into the cavity on the film, ensuring proper physical and electrical connection
5. **Wire Bonding**: Electrically connecting the chip's bonding pads and the contacts on the micro module using gold wires
6. **Potting**: Protecting the chip and wires with a drop of epoxy resin for physical durability
7. **Grinding**: Grinding the micro module to proper thickness prior to embedding

### Phase 2: Card Body

1. **Card Moulding**: Injection of ABS plastic material to form the body
2. **Offset Printing**: Graphics printing
3. **Grinding**: Micro module cavity machined to specific dimensions

### Phase 3: Assembly and Personalization

1. **Embedding and Test**: Module inserted into card body
2. **Plug-In**: Cutting to plug-in format for mobile phones
3. **Pre-personalization**: Soft mask, card key, embedded number, card batch
4. **Personalization by issuer**: Fixed and derived data, private key, applets
5. **Distribution and Mailing**

## Smart Card Operating Systems

### Fundamentals

- Functions: manage the resources
- Program written in ROM code (no self-modifying techniques allowed)
- No changes possible once the chip is manufactured
- Smart Card OS must be reliable and robust
- Design considerations: persistence, closely coupled with hardware

### Historical Development

**Stage 1: Stand-alone applications**
- Mask your own code
- Pros: small footprint, complete control
- Cons: development in C and target assembly language, use emulators, mask lead time 2 months, bug fixes

**Stage 2: 7816-4 proprietary cards**
- File system with fixed set of APDU commands: read/write files, cryptographic primitives
- Pros: off-the-shelf product, cheaper
- Cons: not extensible, bug fixes

Example - READ BINARY (`P1`, `P2`, `Le`): CLA=`A0`, INS=`B0`, P1=offset high, P2=offset low.

### 7816-4 Based OS

- Data stored in file structures in EEPROM
- A file must be selected before any action
- Made of a header and a body
- Header stores access conditions and file structure
- For security reasons, header and body stored on different EEPROM pages

### Soft Masks

Extension of the hard mask:
- Often written in C, compiled and linked to libraries
- Can be downloaded in EEPROM if the card is not blocked
- Use cases: bug fixes, adding new functionalities, rewriting commands

### Limitations of 7816-4 OS

- Pros: cheap, easy to use, possible to insert new commands
- Cons: unable to execute code, frozen after personalization phase, data oriented

### Open Cards

Time to market could take one year if mask needs to be redeveloped. Smart card manufacturers developed generic smart cards with real operating systems, able to download applications during their life cycle.

**Developer perspective:**
- No need for smart card specialists
- Use general purpose programming language (C, Java, Visual Basic)
- Easier to integrate applications, more testing tools

**End-user perspective:**
- Several applications on a single card
- Possibility to load/unload applications when needed

### Java Card

- Embedded virtual machine
- Open standard (Java Card 2.2)
- Wide industry support (IBM, Visa, etc.)
- Reduction of development time

Applet development: Write code in Java, compile, debug (simulator), verify and convert (specific bytecode), load (personalization center, point of sale, or over the Internet).

### MULTOS

Based on the MEL (Multos Executable Language) interpreter:
- Operating system and memory firewalls
- Virtual Machine layer to provide abstraction
- Application Programming Interface (API)
- Application management including secure loading and deleting methods

See http://www.multos.com

### Basic Card

Based on the Basic language:
- DOS-like file system
- P-Code bytecode interpreter

- Pros: fits well for a small amount of cards
- Cons: not supported by major smart card manufacturers; proprietary code (http://www.zeitcontrol.de)

## Future: Smart Card Web Server

- Portable web server on a smart card
- Access to secrets stored in the card through a browser
- Uses USB port, TCP/IP protocol, data security through SSL
- Multi-threading, full garbage collection (Java Card 3.0)
