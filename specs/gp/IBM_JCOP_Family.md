---
title: "IBM JCOP Family"
publisher: "IBM/NXP"
topic: "JCOP chip family overview: JCOP 10/20/30/40, supported standards, GP versions, Java Card versions"
---

# IBM JCOP Family

IBM's GlobalPlatform Java Card implementation, available for licensing across the smart card value chain and across industries.

## Standards Compliance

- Java Card 2.1.1
- GlobalPlatform (OpenPlatform) 2.0.1'
- EMV & ISO 7816
- ISO 14443
- 3GPP 03.19 & 11.14

## Key Features

- RSA up to 2048 bits with on-card key generation
- Contact and contactless interface support
- 8-bit controller, 48 kB ROM minimum
- Custom Mask Process for ROM applet integration
- Automatic memory management (8-32 kB EEPROM)
- MD5 and SHA-1 hashing
- Garbage collection (full object/applet/package reclamation)

## JCOP Family Members

| Version | Description | Interface | RSA | GlobalPlatform | Java Card | Visa Approved |
|---------|-------------|-----------|-----|----------------|-----------|---------------|
| JCOP10 | DES-only | Contact | No | 2.0.1' | 2.1.1 | Level 3 |
| JCOP20 | Public-key (RSA) | Contact | Yes (2048) | 2.0.1' | 2.1.1 | Level 3 |
| JCOP30 | Dual-interface (contact + contactless) | Contact + ISO14443A | Yes (2048) | 2.0.1' | 2.1.1 | Level 3 |
| JCOP21sim | GSM SIM | Contact | Yes (2048) | 2.0.1' | 2.1.1 | - |
| JCOP21id | ID/FIPS | Contact | Yes (2048) | 2.0.1' | 2.1.1 | - |
| JCOP31bio | Biometry + dual-interface | Contact + ISO14443A | Yes (2048) | 2.0.1' | 2.1.1 | - |

## JCOP10 Technical Specifications

### Communications

**Supported protocols:**
- ISO 7816 T=1 direct convention (default)
- ISO 7816 T=0 direct convention
- ISO 7816 T=1 inverse convention
- ISO 7816 T=0 inverse convention

**Supported speeds** (at 3.57 MHz clock):
- 9600 bit/sec (default)
- 19200 bit/sec
- 38400 bit/sec
- 115200 bit/sec

### Memory

| Memory Type | Purpose | Size |
|-------------|---------|------|
| EEPROM (persistent Java heap) | Objects, applets, post-issuance packages | 15 kB / 31 kB |
| EEPROM (transaction buffer) | Transactional write journal | 512 bytes |
| RAM (transient Java heap) | CLEAR_ON_RESET / CLEAR_ON_DESELECT arrays | 651 bytes |
| RAM (APDU buffer) | Incoming/outgoing APDU data | 261 bytes |
| RAM (Java stack) | Call parameters, locals, stack frames | 200 bytes |
| ROM (free for applications) | Custom applets | 16 kB / 64 kB |

### Cryptographic Algorithms

**Ciphers:**
- ALG_DES_CBC_NOPAD
- ALG_DES_CBC_ISO9797_M1
- ALG_DES_CBC_ISO9797_M2
- ALG_DES_ECB_NOPAD
- ALG_DES_ECB_ISO9797_M1
- ALG_DES_ECB_ISO9797_M2

**Signatures:**
- ALG_DES_MAC8_NOPAD
- ALG_DES_MAC8_ISO9797_M1
- ALG_DES_MAC8_ISO9797_M2

**RandomData:**
- ALG_SECURE_RANDOM

**Key Types:**
- LENGTH_DES
- LENGTH_DES3_2KEY
- TYPE_DES_TRANSIENT_RESET
- TYPE_DES_TRANSIENT_DESELECT
- TYPE_DES

### Supported Hardware

| Chip | ROM | EEPROM | RAM | Coprocessor |
|------|-----|--------|-----|-------------|
| Philips P8WE6017 | 48 kB | 16 kB | 1300 bytes | Triple-DES |
| Philips P8WE6033 | 96 kB | 32 kB | 1300 bytes | Triple-DES |

### Performance (T=1 at 9600 bit/sec, 3.71 MHz)

| Operation | msec |
|-----------|------|
| SELECT CardManager | 15.1 |
| INIT UPDATE CardManager | 50.0 |
| EXTERNAL AUTH CardManager | 30.4 |
| Install VisaCash | 746.3 |
| SELECT VisaCash | 15.1 |
| Initialize LOAD for VisaCash | 77.5 |
| Perform LOAD for VisaCash | 147.6 |
| Initialize PURCHASE for VisaCash | 20.6 |
| Perform PURCHASE for VisaCash | 151.5 |
| ReadBalance from VisaCash | 8.9 |
| SELECT VSDC | 54.1 |
| GenerateAC (ARQC) from VSDC | 228.7 |

## JCOP20 Technical Specifications

### Communications

**Supported protocols:**
- ISO 7816 T=1 direct convention (default)
- ISO 7816 T=0 direct convention
- ISO 7816 T=1 inverse convention
- ISO 7816 T=0 inverse convention

**Supported speeds** (at 3.57 MHz clock):
- 9600 bit/sec (default)
- 19200 bit/sec
- 38400 bit/sec
- 57600 bit/sec
- 115200 bit/sec

### Memory

| Memory Type | Purpose | Size |
|-------------|---------|------|
| EEPROM (persistent Java heap) | Objects, applets, post-issuance packages | 7 kB / 15 kB / 31 kB |
| EEPROM (transaction buffer) | Transactional write journal | 512 bytes |
| RAM (transient Java heap) | CLEAR_ON_RESET / CLEAR_ON_DESELECT arrays | 615 bytes |
| RAM (APDU buffer) | Incoming/outgoing APDU data | 261 bytes |
| RAM (Java stack) | Call parameters, locals, stack frames | 200 bytes |
| ROM (free for applications) | Custom applets | 24 kB / 56 kB |

### Cryptographic Algorithms

**Ciphers:**
- ALG_DES_CBC_NOPAD
- ALG_DES_CBC_ISO9797_M1
- ALG_DES_CBC_ISO9797_M2
- ALG_DES_ECB_NOPAD
- ALG_DES_ECB_ISO9797_M1
- ALG_DES_ECB_ISO9797_M2
- ALG_RSA_PKCS1
- ALG_RSA_NOPAD

**Signatures:**
- ALG_DES_MAC8_NOPAD
- ALG_DES_MAC8_ISO9797_M1
- ALG_DES_MAC8_ISO9797_M2
- ALG_RSA_SHA_ISO9796
- ALG_RSA_SHA_PKCS1
- ALG_RSA_MD5_PKCS1

**MessageDigest:**
- ALG_SHA
- ALG_MD5

**RandomData:**
- ALG_SECURE_RANDOM

**Key Types:**
- LENGTH_DES
- LENGTH_DES3_2KEY
- LENGTH_RSA_2048 (v2 only)
- LENGTH_RSA_1024
- LENGTH_RSA_768
- LENGTH_RSA_512
- TYPE_DES_TRANSIENT_RESET
- TYPE_DES_TRANSIENT_DESELECT
- TYPE_DES
- TYPE_RSA_PUBLIC
- TYPE_RSA_CRT_PRIVATE

**KeyPair:**
- ALG_RSA_CRT

All multiples of 32 bits are supported as valid RSA key lengths (e.g. 736 bits).

### Supported Hardware

| Chip | ROM | EEPROM | RAM | Coprocessors |
|------|-----|--------|-----|--------------|
| Philips P8WE5009 | 64 kB | 8 kB | 2300 bytes | Triple-DES + FameX RSA |
| Philips P8WE5017 | 64 kB | 16 kB | 2300 bytes | Triple-DES + FameX RSA |
| Philips P8WE5033 | 96 kB | 32 kB | 2300 bytes | Triple-DES + FameX RSA |

### Performance (T=1 at 9600 bit/sec, 3.71 MHz)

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

**RSA Performance:**

| Operation | msec |
|-----------|------|
| Generate 1024-bit CRT key | ~5900 |
| 1024-bit CRT public key operation (F4) | - |
| 1024-bit CRT private key operation | - |

## JCOP30 Technical Specifications

### Communications

**Supported protocols:**
- ISO 7816 T=1 direct convention (default)
- ISO 7816 T=0 direct convention
- ISO 7816 T=1 inverse convention
- ISO 7816 T=0 inverse convention
- ISO 14443A T=CL (contactless)

**Contact speeds** (at 3.57 MHz clock):
- 9600 bit/sec (default)
- 19200 bit/sec
- 38400 bit/sec
- 57600 bit/sec
- 115200 bit/sec

**Contactless speeds:**
- 106 kbit/sec
- 212 kbit/sec
- 424 kbit/sec
- 848 kbit/sec

### Memory

| Memory Type | Purpose | Size |
|-------------|---------|------|
| EEPROM (persistent Java heap) | Objects, applets, post-issuance packages | 14 kB (v1: 13 kB) |
| EEPROM (transaction buffer) | Transactional write journal | 512 bytes |
| RAM (transient Java heap) | CLEAR_ON_RESET / CLEAR_ON_DESELECT arrays | 523 bytes |
| RAM (APDU buffer) | Incoming/outgoing APDU data | 261 bytes |
| RAM (Java stack) | Call parameters, locals, stack frames | 200 bytes |
| ROM (free for applications) | Custom applets | 24 kB |

### Cryptographic Algorithms

Same as JCOP20 (DES + RSA ciphers, signatures, SHA, MD5, RSA up to 2048 bits).

Additional: LENGTH_RSA_2048 available in JCOP30v2 only.

### APDU Protocol Detection

`APDU.getProtocol()` returns:
- `APDU.PROTOCOL_T0` (0) for T=0
- `APDU.PROTOCOL_T1` (1) for T=1
- Neither constant when T=CL is active

### Supported Hardware

| Chip | ROM | EEPROM | RAM | Coprocessors | Extra |
|------|-----|--------|-----|--------------|-------|
| Philips P8RF5016 | 64 kB | 16 kB | 2300 bytes | Triple-DES + FameX RSA | Mifare Standard Emulation (1 kB) |

### Performance (T=1 at 9600 bit/sec, 3.71 MHz)

| Operation | msec |
|-----------|------|
| SELECT CardManager | 7.6 |
| INIT UPDATE CardManager | 25.7 |
| EXTERNAL AUTH CardManager | 17.8 |
| Install VisaCash | 390.4 |
| SELECT VisaCash | 8.2 |
| Initialize LOAD for VisaCash | 38.7 |
| Perform LOAD for VisaCash | 83.2 |
| Initialize DEBIT for VisaCash | 10.8 |
| Perform DEBIT for VisaCash | 83.1 |
| ReadBalance from VisaCash | 4.8 |
| SELECT VSDC | 16.9 |
| GenerateAC from VSDC | 149.6 |

**RSA Performance:**

| Operation | msec |
|-----------|------|
| Generate 1024-bit CRT key | ~5000 |

## JCOP21sim Technical Specifications

GSM SIM member with WAP WIM capabilities.

### Additional Standards

- GSM 11.11 v8.0.3: SIM specification
- 3GPP TS 11.14 v8.5.0: SIM Application Toolkit
- 3GPP TS 03.19 v8.3.0: SIM API for Java Card
- GSM 03.40: SMS
- 3GPP TS 03.48 v8.8.0: Security Mechanisms for SIM Toolkit
- WAP-260-WIM: Wireless Identity Module
- WAP-261-WTLS: Wireless Transport Layer Security

### Communications

**Supported protocols:**
- ISO 7816 T=0 direct convention (default)
- ISO 7816 T=0 inverse convention

**Supported speeds** (at 3.57 MHz clock):
- 9600 bit/sec (default)
- 19200 bit/sec
- 38400 bit/sec
- 57600 bit/sec
- 115200 bit/sec

### Memory

| Memory Type | Purpose | Size |
|-------------|---------|------|
| EEPROM (persistent Java heap) | Objects, applets, post-issuance packages | 14 kB / 30 kB |
| EEPROM (transaction buffer) | Transactional write journal | 512 bytes |
| RAM (transient Java heap) | CLEAR_ON_RESET / CLEAR_ON_DESELECT arrays | 512 bytes |
| RAM (APDU buffer) | Incoming/outgoing APDU data | 261 bytes |
| RAM (Java stack) | Call parameters, locals, stack frames | 200 bytes |
| ROM (free for applications) | Custom applets | 0 / 32 kB |

### Cryptographic Algorithms

Same as JCOP20 (DES + RSA up to 2048 bits, SHA, MD5).

### GSM Features

- Full GSM SIM functionality (GSM 11.11, 3GPP TS 11.14)
- SIM Toolkit Java API (3GPP TS 03.19)
- Over-the-air Java application loading (3GPP TS 03.48)
- Remote file-system management
- COMP128 v1 and v2 authentication algorithms
- Multiple Security Domains and Mandated DAP verification

### WAP Features

- Built-in WAP 2.0 WIM application (optional)
- Application-level signatures
- WTLS security (1024-bit RSA)
- WTLS SHA-1 pseudo-random function

Can be configured as SIM-only or SWIM (SIM + WIM) card. Also configurable as EMV-compliant banking card when GSM/WAP not activated.

### Supported Hardware

| Chip | ROM | EEPROM | RAM | Coprocessors |
|------|-----|--------|-----|--------------|
| Philips P8WE5017 | 64 kB | 16 kB | 2300 bytes | Triple-DES + FameX RSA |
| Philips P8WE5033 | 96 kB | 32 kB | 2300 bytes | Triple-DES + FameX RSA |

## JCOP21id Technical Specifications

ID market member with FIPS 140-2 Level 3 compliance.

### Additional Standards

- FIPS PUB 140-2: Security Requirements for Cryptographic Modules
- PKCS#15 applet (built-in)

### Communications

**Supported protocols:**
- ISO 7816 T=1 direct convention (default)
- ISO 7816 T=0 direct convention
- ISO 7816 T=1 inverse convention
- ISO 7816 T=0 inverse convention

**Supported speeds** (at 3.57 MHz clock):
- 9600 bit/sec (default)
- 19200 bit/sec
- 38400 bit/sec
- 57600 bit/sec
- 115200 bit/sec

### Memory

| Memory Type | Purpose | Size |
|-------------|---------|------|
| EEPROM (persistent Java heap) | Objects, applets, post-issuance packages | 14 kB / 30 kB |
| EEPROM (transaction buffer) | Transactional write journal | 512 bytes |
| RAM (transient Java heap) | CLEAR_ON_RESET / CLEAR_ON_DESELECT arrays | 512 bytes |
| RAM (APDU buffer) | Incoming/outgoing APDU data | 261 bytes |
| RAM (Java stack) | Call parameters, locals, stack frames | 200 bytes |
| ROM (free for applications) | Beyond on-board FIPS applet | 8 kB / 40 kB |

### Cryptographic Algorithms

Same as JCOP20 (DES + RSA up to 2048 bits, SHA, MD5). Multiple Security Domains and Mandated DAP verification supported.

### Supported Hardware

| Chip | ROM | EEPROM | RAM | Coprocessors |
|------|-----|--------|-----|--------------|
| Philips P8WE5009 | 64 kB | 8 kB | 2300 bytes | Triple-DES + FameX RSA |
| Philips P8WE5017 | 64 kB | 16 kB | 2300 bytes | Triple-DES + FameX RSA |
| Philips P8WE5033 | 96 kB | 32 kB | 2300 bytes | Triple-DES + FameX RSA |

### Performance (T=1 at 9600 bit/sec, 4 MHz)

| Operation | msec |
|-----------|------|
| SELECT CardManager | 13.1 |
| INIT UPDATE CardManager | 40.1 |
| EXTERNAL AUTH CardManager | 27.8 |
| Install VisaCash | 522.4 |
| SELECT VisaCash | 14.5 |
| Initialize LOAD for VisaCash | 76.4 |
| Perform LOAD for VisaCash | 146.4 |
| Initialize PURCHASE for VisaCash | 21.3 |
| Perform PURCHASE for VisaCash | 155.1 |
| ReadBalance from VisaCash | 9.4 |
| SELECT VSDC | 17.2 |
| GenerateAC from VSDC | 203.9 |

**RSA Performance:**

| Operation | msec |
|-----------|------|
| Generate 1024-bit CRT key | ~3800 |
| Generate 2048-bit CRT key | ~62000 |

## JCOP31bio Technical Specifications

Biometry-enabled dual-interface member with fingerprint matching.

### Additional Standards

- JavaCard Forum Biometry API specification

### Communications

**Supported protocols:**
- ISO 7816 T=1 direct convention (default)
- ISO 7816 T=0 direct convention
- ISO 7816 T=1 inverse convention
- ISO 7816 T=0 inverse convention
- ISO 14443A T=CL (contactless)

**Contact speeds** (at 3.57 MHz clock):
- 9600 bit/sec (default)
- 19200 bit/sec
- 38400 bit/sec
- 57600 bit/sec
- 115200 bit/sec

**Contactless speeds:**
- 106 kbit/sec (default)
- 212 kbit/sec
- 424 kbit/sec

### Memory

| Memory Type | Purpose | Size |
|-------------|---------|------|
| EEPROM (persistent Java heap) | Objects, applets, packages (with 1 bio algorithm in EEPROM) | 13 kB |
| EEPROM (transaction buffer) | Transactional write journal | 512 bytes |
| RAM (transient Java heap) | CLEAR_ON_RESET / CLEAR_ON_DESELECT arrays | 523 bytes |
| RAM (APDU buffer) | Incoming/outgoing APDU data | 261 bytes |
| RAM (Java stack) | Call parameters, locals, stack frames | 200 bytes |
| ROM (free for applications) | Custom applets | 24 kB |

### Cryptographic Algorithms

Same as JCOP20 (DES + RSA up to 2048 bits, SHA, MD5). Multiple Security Domains and Mandated DAP verification supported.

### Biometry

Implements full JavaCard Forum Biometry API. Supported constant:
- `org.javacardforum.javacard.biometry.BioBuilder.FINGERPRINT`

### Supported Hardware

| Chip | ROM | EEPROM | RAM | Coprocessors | Extra |
|------|-----|--------|-----|--------------|-------|
| Philips P8RF5016 | 64 kB | 16 kB | 2300 bytes | Triple-DES + FameX RSA | Mifare Standard Emulation (1 kB) |

### Performance (T=1 at 9600 bit/sec, 4 MHz)

| Operation | msec |
|-----------|------|
| SELECT CardManager | 7.3 |
| INIT UPDATE CardManager | 27.2 |
| EXTERNAL AUTH CardManager | 17.4 |
| Install VisaCash | 359.7 |
| SELECT VisaCash | 8.8 |
| Initialize LOAD for VisaCash | 40.7 |
| Perform LOAD for VisaCash | 83.3 |
| Initialize DEBIT for VisaCash | 11.3 |
| Perform DEBIT for VisaCash | 91.5 |
| ReadBalance from VisaCash | 5.4 |
| SELECT VSDC | 9.5 |
| GenerateAC from VSDC | 133.5 |

**RSA Performance** (contactless / contact):

| Operation | msec |
|-----------|------|
| 1024-bit CRT public key operation (F4) | 24 / 18 |
| 1024-bit CRT private key operation | 309 / 163 |
| Generate 1024-bit CRT key | ~7900 / ~4200 |
| Generate 2048-bit CRT key | ~83000 / ~47000 |

## Memory Map Summary

Free memory available for applications per chip configuration:

| JCOP Version | Chip | Free EEPROM | Free ROM |
|--------------|------|-------------|----------|
| JCOP10 | P8WE6017 | 15 kB | 16 kB |
| JCOP10 | P8WE6033 | 31 kB | 64 kB |
| JCOP20 | P8WE5009 | 7 kB | 24 kB |
| JCOP20 | P8WE5017 | 15 kB | 24 kB |
| JCOP20 | P8WE5033 | 31 kB | 56 kB |
| JCOP30 | P8RF5016 | 14 kB | 24 kB |
| JCOP21sim | P8WE5017 | 15 kB | - |
| JCOP21sim | P8WE5033 | 31 kB | 32 kB |
| JCOP21id | P8WE5009 | 7 kB | 20 kB |
| JCOP21id | P8WE5017 | 15 kB | 20 kB |
| JCOP21id | P8WE5033 | 31 kB | 52 kB |
| JCOP31bio | P8RF5016 | 14 kB | 24 kB |

Note: Each single ROMed applet must not be larger than 16 kB.

## Custom Mask Process

IBM's technology to create transparent blends between JCOP versions and applet sets into a ROM mask. Benefits:
- Standard applets in ROM reduce EEPROM requirements
- Enables use of smaller (cheaper) EEPROM chips for high-volume rollouts
- Reduces card production time (no post-issuance applet loading needed)
- Base system fits in 32 kB ROM (smallest configuration)
- Full 2.5G GP JavaCard with SIM Toolkit + RSA + WIM fits in 64 kB ROM

## Certifications

- Visa approval Level 3: JCOP10, JCOP20, JCOP30
- All JavaCard compliance tests passed (all versions)
- All ETSI SIM Toolkit compliance tests passed (JCOP21sim)
- FIPS 140-2 Level 3: JCOP21id (cryptographic algorithms certified; full system with PKCS#15 scheduled)
- Common Criteria evaluation to industry-standard protection profiles
