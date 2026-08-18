---
title: "JCOP 10 Brief"
publisher: "IBM/NXP"
topic: "JCOP 10 product brief: features, memory, supported algorithms, interfaces"
---

# JCOP 10 Brief

JCOP10 is an IBM BlueZ implementation of Java Card and Visa OpenPlatform specifications, designed for the Philips P5CT072 chip family. It is a DES-only entry-level Java Card OS.

## Compliance

| Version    | Specification                                                        |
|------------|----------------------------------------------------------------------|
| JCOP10v1   | VOP Card Implementation Guide 2.1.1 Compact (August 2000)           |
| JCOP10v2.0 | Visa OpenPlatform Card Implementation Requirements Config 1, v2.0 (February 2002) |

Incorporates clarifications from ISO 7816 and EMV 2000 as required by the base specifications.

## Communications

### Supported Protocols

- ISO 7816 T=1 direct convention (default)
- ISO 7816 T=0 direct convention
- ISO 7816 T=1 inverse convention
- ISO 7816 T=0 inverse convention

Clock-stop feature available since JCOP10v2 (for power saving in mobile terminals).

### Supported Speeds

At the default clock rate of 3.57 MHz:

| Speed          | Notes   |
|----------------|---------|
| 9600 bit/sec   | Default |
| 19200 bit/sec  |         |
| 38400 bit/sec  |         |
| 115200 bit/sec |         |

## Memory

### EEPROM

| Area               | Size                              | Purpose                                                    |
|--------------------|-----------------------------------|------------------------------------------------------------|
| Persistent Java heap | 15 kB / 31 kB*                  | Persistent objects, applets, post-issuance loaded packages  |
| Transaction buffer | 512 bytes                         | Transactional data (persistent byte/short stores, arrayCopy)|

### RAM

| Area               | Size      | Purpose                                              |
|--------------------|-----------|------------------------------------------------------|
| Transient Java heap | 651 bytes | Transient objects/arrays (CLEAR_ON_RESET / CLEAR_ON_DESELECT) |
| APDU buffer        | 261 bytes | Incoming/outgoing communication data                 |
| Java stack         | 200 bytes | Call parameters, local variables, VM stack frames    |

### ROM

16 kB / 64 kB* free for applications.

\* Depending on hardware configuration (see Supported Hardware section).

## Supported Optional Features

### Java Card

**Garbage Collection**: Fully implemented. Deleted objects, applets, and packages are fully reclaimed.

**Cryptographic Algorithms**:

| Category    | Constants                                                                 |
|-------------|---------------------------------------------------------------------------|
| Ciphers     | ALG_DES_CBC_NOPAD, ALG_DES_CBC_ISO9797_M1, ALG_DES_CBC_ISO9797_M2, ALG_DES_ECB_NOPAD, ALG_DES_ECB_ISO9797_M1, ALG_DES_ECB_ISO9797_M2 |
| Signatures  | ALG_DES_MAC8_NOPAD, ALG_DES_MAC8_ISO9797_M1, ALG_DES_MAC8_ISO9797_M2     |
| RandomData  | ALG_SECURE_RANDOM                                                         |
| Key Types   | LENGTH_DES, LENGTH_DES3_2KEY, TYPE_DES_TRANSIENT_RESET, TYPE_DES_TRANSIENT_DESELECT, TYPE_DES |

### OpenPlatform

**Global PIN**: Fully implemented (all APDU and API interfaces present).

## Supported Hardware

The same JCOP mask runs on both platforms, automatically utilizing available resources.

### Philips P8WE6017

| Resource  | Value                                        |
|-----------|----------------------------------------------|
| ROM       | 48 kB total (16 kB free for ROM'd applets)   |
| EEPROM    | 16 kB                                        |
| RAM       | 1300 bytes                                   |
| Crypto    | Triple-DES coprocessor                       |

### Philips P8WE6033

| Resource  | Value                                        |
|-----------|----------------------------------------------|
| ROM       | 96 kB total (64 kB free for ROM'd applets)   |
| EEPROM    | 32 kB                                        |
| RAM       | 1300 bytes                                   |
| Crypto    | Triple-DES coprocessor                       |

Custom Mask Process (ROM'd applets, max 16 kB package size) available since JCOP10v2.

## Performance

Conditions: T=1 protocol at 9600 bit/sec, chip clocked at 3.71 MHz. Timing measured between last APDU byte sent and first byte returned (excludes communication overhead).

| Operation                       | Time (ms) |
|---------------------------------|-----------|
| SELECT CardManager              | 15.1      |
| INITIALIZE UPDATE CardManager   | 50.0      |
| EXTERNAL AUTHENTICATE CardManager | 30.4    |
| Install VisaCash                | 746.3     |
| SELECT VisaCash                 | 15.1      |
| Initialize LOAD for VisaCash    | 77.5      |
| Perform LOAD for VisaCash       | 147.6     |
| Initialize PURCHASE for VisaCash | 20.6     |
| Perform PURCHASE for VisaCash   | 151.5     |
| ReadBalance from VisaCash       | 8.9       |
| SELECT VSDC                     | 54.1      |
| GenerateAC (ARQC) from VSDC    | 228.7     |

Note: SELECT timings exclude first SELECT to eliminate applet setup effects.

## References

- [1] Sun Microsystems: Java Card 2.1.1 — http://java.sun.com/products/javacard
- [2] Global Platform Consortium: OpenPlatform 2.0.1' — http://www.globalplatform.org/
