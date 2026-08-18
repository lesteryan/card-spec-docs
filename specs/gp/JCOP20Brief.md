---
title: "JCOP 20 Brief"
publisher: "IBM/NXP"
topic: "JCOP 20 product brief: features, memory, supported algorithms, dual-interface"
---

# JCOP 20 Brief

JCOP is an IBM BlueZ implementation of JavaCard 2.1.1 and OpenPlatform 2.0.1, including refinements from Visa International Implementation Guides. All necessary clarifications from ISO 7816 and EMV 2000 are incorporated.

- **JCOP20**: Public-key (RSA) member of the JCOP family. Conforms to VOP Card Implementation Guide 2.1.2 Compact (August 2000).
- **JCOP20v2.0**: Compliant with Visa OpenPlatform Card Implementation Requirements Configuration 2 with PK, Version 2.0 (February 2002).

## Communications

### Supported Protocols

| Protocol | Notes |
|----------|-------|
| ISO 7816 T=1 direct convention | Default |
| ISO 7816 T=0 direct convention | |
| ISO 7816 T=1 inverse convention | |
| ISO 7816 T=0 inverse convention | |

Clock-stop feature available since JCOP20v2 (for power saving in mobile terminals).

### Supported Speeds

At the default clock rate of 3.57 MHz:

| Speed |
|-------|
| 9600 bit/sec (default) |
| 19200 bit/sec |
| 38400 bit/sec |
| 57600 bit/sec |
| 115200 bit/sec |

## Memory Availability

### EEPROM

#### Persistent Java Heap

Used for allocating persistent objects, applets, and storage of post-issuance loaded applet code (packages).

**Size**: 7 kB / 15 kB / 31 kB (depending on hardware, without custom ROM applets)

#### Transaction Buffer

Used to save data written transactionally (persistent byte/short stores, persistent parameters to `Util.arrayCopy`).

**Size**: 512 bytes

### RAM

#### Transient Java Heap

Used for allocating transient objects and arrays of type `CLEAR_ON_RESET` and `CLEAR_ON_DESELECT`.

**Size**: 615 bytes

#### APDU Buffer

Used to hold incoming and outgoing communications data.

**Size**: 261 bytes

#### Java Stack

Used to hold call parameters, local variables, and stack frames of the VM.

**Size**: 200 bytes

### ROM

24 kB / 56 kB free for applications (depending on hardware).

## Supported Optional Features

### JavaCard

#### Garbage Collection

Fully implemented. Deleted objects, applets, and packages are fully reclaimed; space can be reused after deletion.

#### Cryptographic Algorithms

JCOP20 supports on-card RSA key generation. The following JavaCard API constants are implemented:

**Ciphers:**

- `ALG_DES_CBC_NOPAD`
- `ALG_DES_CBC_ISO9797_M1`
- `ALG_DES_CBC_ISO9797_M2`
- `ALG_DES_ECB_NOPAD`
- `ALG_DES_ECB_ISO9797_M1`
- `ALG_DES_ECB_ISO9797_M2`
- `ALG_RSA_PKCS1`
- `ALG_RSA_NOPAD`

**Signatures:**

- `ALG_DES_MAC8_NOPAD`
- `ALG_DES_MAC8_ISO9797_M1`
- `ALG_DES_MAC8_ISO9797_M2`
- `ALG_RSA_SHA_ISO9796`
- `ALG_RSA_SHA_PKCS1`
- `ALG_RSA_MD5_PKCS1`

**MessageDigest:**

- `ALG_SHA`
- `ALG_MD5`

**RandomData:**

- `ALG_SECURE_RANDOM`

**Key Types:**

| Constant | Notes |
|----------|-------|
| `LENGTH_DES` | |
| `LENGTH_DES3_2KEY` | |
| `LENGTH_RSA_2048` | v2 only |
| `LENGTH_RSA_1024` | |
| `LENGTH_RSA_768` | |
| `LENGTH_RSA_512` | |
| `TYPE_DES_TRANSIENT_RESET` | |
| `TYPE_DES_TRANSIENT_DESELECT` | |
| `TYPE_DES` | |
| `TYPE_RSA_PUBLIC` | |
| `TYPE_RSA_PRIVATE` | Must be loaded with key material; on-card generation only for CRT format |
| `TYPE_RSA_CRT_PRIVATE` | |

All multiples of 32 bits are supported as valid RSA key lengths (e.g., 736 bits).

**KeyPair:**

- `ALG_RSA_CRT`

### OpenPlatform

#### Global PIN

Fully implemented: all described APDU and API interfaces for this feature are present.

## Supported Hardware

The identical JCOP mask runs on these platforms, automatically utilizing their resources (larger persistent Java heap, more ROM for ROMed applets).

### Philips P8WE5017

| Resource | Value |
|----------|-------|
| ROM | 64 kB (24 kB free for ROM'd applets via Custom Mask Process) |
| EEPROM | 16 kB |
| RAM | 2300 bytes |
| Coprocessors | Triple-DES, FameX RSA |

### Philips P8WE5033

| Resource | Value |
|----------|-------|
| ROM | 96 kB (56 kB free for ROM'd applets via Custom Mask Process) |
| EEPROM | 32 kB |
| RAM | 2300 bytes |
| Coprocessors | Triple-DES, FameX RSA |

### Philips P8WE5009

| Resource | Value |
|----------|-------|
| ROM | 96 kB (56 kB free for ROM'd applets via Custom Mask Process) |
| EEPROM | 8 kB |
| RAM | 2300 bytes |
| Coprocessors | Triple-DES, FameX RSA |

Custom Mask Process: applets may be submitted to Philips for ROM inclusion (max package size 16 kB). Available since JCOP20v2.

## Performance

Protocol: T=1 at 9600 bit/sec. Clock: 3.71 MHz. Timing measured between last APDU byte sent and first byte returned.

### General Operations

| Operation | msec |
|-----------|------|
| SELECT CardManager | 13.5 |
| INIT UPDATE CardManager | 45.0 |
| EXTERNAL AUTH CardManager | 28.1 |
| Install VisaCash | 458.3 |
| SELECT VisaCash | 14.3 |
| Initialize LOAD for VisaCash | 71.5 |
| Perform LOAD for VisaCash | 135.1 |
| Initialize PURCHASE for VisaCash | 19.3 |
| Perform PURCHASE for VisaCash | 137.6 |
| ReadBalance from VisaCash | 8.5 |
| SELECT VSDC | 51.1 |
| GenerateAC from VSDC | 212.3 |

### RSA Operations

PK operations are largely dominated by the FameX hardware speed. On-card key generation times are averages (random-based process).

| Operation | msec |
|-----------|------|
| Generate 1024-bit CRT key | ~5900 |
| 1024-bit CRT public key operation (F4) | — |
| 1024-bit CRT private key operation | — |

## References

| Ref | Document |
|-----|----------|
| [1] | Sun Microsystems: JavaCard 2.1.1 |
| [2] | Global Platform Consortium: OpenPlatform 2.0.1 |
