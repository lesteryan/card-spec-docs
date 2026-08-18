---
title: Smartcard ISO 7816 Protocols
standard: ISO/IEC 7816
version: N/A
publisher: Radboud University Nijmegen (Academic)
topic: ISO 7816 smart card communication protocols and APDU structure
---

# Smartcard ISO 7816 Protocols

## ISO 7816 Standard Overview

- **7816-1**: Physical characteristics
- **7816-2**: Dimension and size of contacts
- **7816-3**: Electronic signals and transmission protocols (defines voltage and current requirements)
- **7816-4**: Inter-industry commands (standard set of commands)
- **7816-5**: Numbering system for application identifiers (AIDs)
- **7816-6** through **7816-15**: Additional parts

For contactless (proximity) cards: ISO 14443. Additional application-level specs for bank cards (EMV), SIM cards, e-passports, e-driving licenses, etc.

## Contact Cards (ISO 7816-2)

| Pin | Function |
|-----|----------|
| 1 | Vcc |
| 2 | Clock |
| 3 | Reset |
| 4 | RFU (Reserved for Future Use) |
| 5 | Ground |
| 6 | Vpp |
| 7 | I/O |
| 8 | RFU (Reserved for Future Use) |

- Vcc originally 5V, now also 3V or 1.8V
- Vpp: higher voltage for writing to EEPROM, no longer used as it introduces security weakness
- Clock originally 3.57 MHz or 4.92 MHz
- I/O speeds in order of >100 Kbit/s
- `C4` and `C8` can be used for USB 2.0 up to 12 Mbit/s
- `C6` can be used for Single Wire Protocol (SWP) to connect SIM card to the phone's NFC antenna

## Communication with Terminals

Master-Slave communication:
- Terminal (aka CAD, card acceptance device) is master
- Smartcard is slave

The terminal takes the initiative; the smartcard cannot initiate actions.

For SIM cards a polling mechanism was used to overcome this limitation: the handset regularly polls the SIM card to ask if it wants to do something.

## The Terminal Problem

No I/O between user and card -- no display, no keyboard. I/O via external devices means those devices must be trusted.

Some experimental cards exist with displays, keyboards, or fingerprint readers.

## Card Activation (ISO 7816-3)

1. Terminal activates card: earth, voltage, clock, reset
2. Card responds with ATR (Answer To Reset):
   - Max 33 bytes, usually much less (for speed)
   - Must be sent between 400 and 40,000 clock cycles
   - Obligatory info about the protocol used:
     - `T=0` byte-oriented
     - `T=1` block-oriented
   - Supported baud rate for I/O
   - Usually some manufacturer info (ID of OS and version number of ROM mask)
   - Obligatory last byte XOR checksum

## APDU Communication (ISO 7816-4)

All subsequent communication via APDUs (Application Protocol Data Units), which are sequences of bytes in a particular format.

1. Terminal sends command APDU
2. Card replies with response APDU

### Command APDU

| Field | Description | Required |
|-------|-------------|----------|
| `CLA` | Class byte | Obligatory |
| `INS` | Instruction byte | Obligatory |
| `P1` | Parameter 1 | Obligatory |
| `P2` | Parameter 2 | Obligatory |
| `Lc` | Length of data block | Optional |
| Data | Lc bytes of data | Optional |
| `Le` | Length of expected response | Optional |

### Response APDU

| Field | Description | Required |
|-------|-------------|----------|
| Data | Le bytes of data | Optional |
| `SW1` | Status word byte 1 | Obligatory |
| `SW2` | Status word byte 2 | Obligatory |

### APDU Coding Conventions

Conventions for some `CLA` and `INS` bytes are given in ISO 7816-4.

Status word `SW1 SW2` conventions:

| Category | Values |
|----------|--------|
| Normal processing | `61xx`, `9000` |
| Warning processing | `62xx`, `63xx` |
| Execution error | `64xx`, `65xx` |
| Coding error | `67xx` to `6Fxx` |

## ISO 7816 Standard Commands

ISO 7816-4 standardises some functionality and associated commands for:
- A file system
- PIN codes
- Building blocks for authentication protocols

These commands are not mandatory but provide inspiration. The aim was to standardise basic functionality so that applications can be created by configuring standard functionality rather than "real" programming.

Other standards for more specific functionality:
- **EMV** for banking cards
- **GSM 11.11** and its superset EN 726-3 for SIM cards
- **ICAO** (United Nations) specs for e-passport
- **ISO 18013** for e-driving license

## PIN Verification

VERIFY command for PIN code verification (aka CHV = Card Holder Verification).

ISO 7816-4 defines: instruction byte (`INS`) for VERIFY is `20`, class byte (`CLA`) is `00`.

## Authentication Protocols

ISO 7816-4 defines standard instructions for authentication using challenge-response.

### Authentication of Card by Terminal

**INTERNAL AUTHENTICATE**
- Arguments: random, algorithm, key number
- Card returns: `enc(key, random)`

### Authentication of Terminal by Card

**GET CHALLENGE**
- Card returns: random number

**EXTERNAL AUTHENTICATE**
- Arguments: `enc(key, random)`, algorithm, key number

### Mutual Authentication

**GET CHIP NUMBER**
- Card returns: chip number

**GET CHALLENGE**
- Card returns: smart card random (`s_rnd`)

**MUTUAL AUTHENTICATE**
- Arguments: key, terminal random, `s_rnd`, chip number, algorithm
- Card returns: `enc(key, terminal_random || s_rnd)`

## Future Directions

The ISO 7816 protocol stems from the 1980s. Slow speed and small size of APDUs can be a bottleneck.

- Faster communication speeds wanted (e.g. USB 2.0)
- More modern protocols wanted (e.g. experimental JavaCard 3.0 with HTTPS support)
