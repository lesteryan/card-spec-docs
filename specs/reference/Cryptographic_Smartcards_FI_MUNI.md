---
title: "Cryptographic Smart Cards: Multi-application Cryptographic Smart Cards and Their Practical Security"
standard: JavaCard, ISO 7816, GlobalPlatform
version: N/A
publisher: Masaryk University (FI MUNI)
topic: Smart card architecture, JavaCard development, power analysis attacks, malware
---

# Cryptographic Smart Cards

Multi-application cryptographic smart cards and their practical security

Petr Svenda (svenda@fi.muni.cz), Faculty of Informatics, Masaryk University

## Intro to Smart Cards

### Basic Types of (Smart) Cards

- **Contactless "barcode"** -- Fixed identification string (RFID, < 5 cents)
- **Simple memory cards** (magnetic stripe, RFID) -- Small write memory (< 1KB) for data (~10 cents)
- **Memory cards with PIN protection** -- Memory (< 5KB), simple protection logic (< $1)
- **Cryptographic smart cards** -- Support for real cryptographic algorithms; Mifare Classic ($1), Mifare DESFire ($3)
- **User-programmable smart cards** -- Java cards, .NET cards, MULTOS cards ($10-$30)

### Cryptographic Smart Cards

SC is quite powerful device:
- 8-32 bit processors @ 5-20MHz
- Persistent memory 32-100kB (EEPROM)
- Volatile fast RAM, usually << 10kB
- Truly random generator
- Cryptographic coprocessor (3DES, RSA-2048, ...)

8.05 billion units shipped in 2013 (ABI Research) -- mostly smart cards (telco, payment and loyalty).

### Smart Card Forms

- Many possible forms: ISO 7816 standard, SIM size, USB dongles, Java rings
- Contact(-less), hybrid/dual interface:
  - Contact physical interface
  - Contact-less interface: chip powered by current induced on antenna by reader
  - Hybrid card -- separate logics on single card
  - Dual interface -- same chip accessible contact and contactless

### Main Advantages of Crypto Smart Cards

- High-level of security (CC EAL4 and higher)
- Fast cryptographic coprocessor
- Programmable secure execution environment
- Secure memory and storage
- On-card asymmetric key generation
- High-quality and very fast RNG
- Possibility for secure remote card control

## Modes of Usage

### Smart Card Carries Fixed Information

- Fixed information ID transmitted, no secure channel
- Low cost solution (nothing "smart" needed)
- Problem: Attacker can eavesdrop and clone chip

### Smart Card as a Secure Carrier

- Key(s) stored on a card, loaded to a PC before encryption/signing/authentication, then erased
- High speed usage of key possible (>> MB/sec)
- Attacker with access to PC during operation will obtain the key (key protected for transport, but not during usage)

### Smart Card as Encryption/Signing Device

- PC just sends data for encryption/signing
- Key never leaves the card (personalized in secure environment, protected during transport and usage)
- Attacker must attack the smart card (or wait until card is inserted and PIN entered)
- Low speed encryption (~kB/sec) due to low communication speed / limited card performance

### Smart Card as Computational Device

- PC just sends input for application on smart card
- Application code and keys never leave the card
- Smart card can do complicated programmable actions
- Can open secure channels to other entity (secure server, trusted time service)
- PC acts as a transparent relay only (no access to data)
- Attacker must attack the smart card or input

### Smart Card as Root of Trust (TPM)

- Secure boot process, remote attestation
- Smart card provides robust store with integrity
- Application can verify before passing control (measured boot)
- Computer can authenticate with remote entity

### Smart Cards Are Used For

- SIM modules (GSM)
- On-card digital signatures (OpenPGP)
- Bank payment card (EMV standard)
- System authentication (PKCS#11, Radius)
- Operations authorizations (electronic banking)
- ePassports (ICAO BAC/EAC)
- Multimedia distribution (DRM)
- Secure storage and encryption device (certificates)
- Secure boot (TPM)

## Multi-Application Platforms

### Main Standards

- **ISO7816** -- card physical properties, physical layer communication protocol, packet format (APDU)
- **PC/SC, PKCS#11** -- standardized interface on host side, card can be proprietary
- **GlobalPlatform** -- remote card management interface, secure installation of applications

### Multi-Application Platform Types

- **MultOS** -- multi-language programming, native compilation; high security certifications, often bank cards
- **Java Card** -- open programming platform from Sun; applets portable between cards
- **Microsoft .NET for smartcards** -- similar to Java Card, relatively new; applications portable between cards

### PKCS#11

Standardized interface of security-related functions (vendor-specific library in OS, often paid; communication library to card via proprietary interface).

Functionality covers:
- Slot and token management
- Session management
- Management of objects in smartcard memory
- Encryption/decryption functions
- Message digest
- Creation/verification of digital signature
- Random number generation
- PIN management

### Old vs. Multi-Application Smart Cards

**Old:**
- One program only
- Stored persistently in ROM or EEPROM
- Written in machine code (chip specific)

**Multi-application:**
- Multiple applications at the same time
- Stored in EEPROM
- Written in high-level language
- Interpreted from bytecode
- Application can be later managed (remotely)

## Java Card Basics

### JavaCard Specification (1996)

- Maintained by Sun Microsystems (Oracle)
- Cross-platform and cross-vendor applet interoperability
- Freely available specifications and development kits
- Java Card applet is Java-like application uploaded to a smart card and executed by the Java Card Virtual Machine

### Java Card Applets

- Written in restricted Java syntax (byte/short only, missing most of Java objects)
- Compiled using standard Java compiler
- Converted using Java Card converter (check bytecode for restrictions, can be signed/encrypted)
- Uploaded and installed into smartcard, executed in JC Virtual Machine
- Communication using APDU commands (small packets with header)

### JavaCard API Versions

**Java Card 2.1.x/2.2.x:**
- Widely supported versions
- Basic symmetric and asymmetric cryptography algorithms
- PIN, hash functions, random number generation
- Transactions, utility functions

**Java Card 2.2.2:**
- Last version from 2.x series
- Significantly extended support for algorithms and new concepts
- Long "extended" APDUs, BigNumber support
- Biometric capability
- External memory usage, fast array manipulation methods

**JavaCard 3.x:**
- Two separate branches -- Classic and Connected edition
- Classic Edition: legacy version extended from JC 2.x, APDU-oriented communication
- Connected Edition: smart card perceived as web server (Servlet API), TCP/IP network capability, HTTP(s), TLS, supports Java 6 language features, move towards more powerful target devices

## Developing JavaCard Apps

### Necessary Tools

Several tool chains available:
- Commercial: RADIII, JCOPTools, G&D JCS Suite
- Free: Sun JC SDK, Eclipse JC plugin

### JC Development Process

1. Subclass `javacard.framework.Applet`
2. Compile Java to `*.class` (Java 1.3 binary format)
3. Convert `*.class` to `*.jar/cap` (Java Card Converter)
4. Upload `*.jar/cap` to smart card (GPShell)
5. Install applet (GPShell)
6. Write user Java app (`javax.smartcardio.*`)
7. Use applet on smart card (APDU)

### JavaCard Application Running Model

1. Uploaded package -- application binary
2. Installed applet from package -- running application
3. Applet is running until deleted from card
4. Applet is suspended when power is lost:
   - Transient data inside RAM are erased
   - Persistent data inside EEPROM remain
   - Currently executed method is interrupted
5. When power is resumed:
   - Unfinished transactions are rolled back
   - Applet continues to run with the same persistent state
   - Applet waits for new command
6. Applet is deleted by service command

## Algorithms and Performance

### Supported Algorithms for JavaCard Smart Cards

- Same hardware sells in several configurations (e.g., AES present but disabled, additional software libraries in later versions)
- ATR alone is not sufficient identification (hard to get product description just from ATR, ATR can be changed via service command)
- More details from certification reports like NIST FIPS 140

### JCAlgTester Project

Database and test application for determining supported algorithms: https://github.com/petrs/JCAlgTest

### Supported Algorithms Summary

- **Always supported:** TRNG, 3DES, RSA-1024b, SHA-1, MD5, on-card key generation
- **Supported by newer cards:** AES-128/196/256, RSA-2048b, ECC
- **Usually supported by newer cards:** SHA2-256, EC-DH key agreement

### Basic Crypto Performance

- DES, AES (one block): ~3-10ms
- SHA-1/SHA-2 (one block): ~3-6ms
- RandomData (16B): ~1-5ms

### Asymmetric Cryptography Performance

- RSA-2048b private key operation: ~80-200ms
- RSA-2048b public key operation: ~40-70ms
- RSA-2048b key pair generation: ~3-100sec (avg 20)
- ECC-193b key pair generation: ~50-600ms (stable)

### What If Algorithm Is Not Supported?

- JavaCard API is limited (and not all algorithms from standard are supported by particular card)
- Own implementation can be written (bytecode)
- Expect much lower performance (bytecode interpreted by JCVM)
- Expect lower resilience against attacks (side channel, fault induction)
- Still doable: see AES, SHA2-512, OAEP implementations at http://www.fi.muni.cz/~xsvenda/jcalgs

## Communication

### How to Communicate with Applets

Various existing tools for APDU sending (e.g., GPShell and `send_apdu` command).

Send APDU from own program:
- PC/SC standard (PC/SC-lite on Linux)
- `SCardxxx` Win32 API (`winscard.dll`)
- `javax.smartcardio.*` API for Java 6
- `android.nfc.*`

## Attacks

### Basic Types of Attacks

**Invasive:**
- Physical de-packaging, chip is often destroyed
- Reading microprobes, direct memory access
- Usually high cost attack, but eventually possible

**Semi-invasive:**
- Often de-packaging, but chip still works
- Optical fault induction, voltage peaks
- Often low cost

**Non-invasive:**
- Passive observation, chip not affected
- Timing and power analysis

**Application-level attacks:**
- Logical attacks, no physical access assumed

### Power Analysis Setup

Basic setup: Smart card reader + Oscilloscope + Inverse card connector + Probe + Resistor (20-80 ohm)

Advanced setup: Tested smartcard + External power supply + SCSAT04 measurement board

### Reverse Engineering Java Card Bytecode

Goal: obtain code back from smart card. JavaCard defines around 140 bytecode instructions. JVM fetches instruction and executes it. By observing power traces, individual bytecodes can be distinguished.

Example -- bytecode vs power trace:
```
getfield_a_this 0;
baload;
sconst_1;
srem;
bastore;
```
Corresponds to: `m_ram1[0] = (byte) (m_ram1[0] % 1);`

### Conditional Jumps

Conditional jumps may reveal sensitive info (keys, internal branches). Different branch paths produce distinguishable power traces.

### Analyzing API via Power Analysis

OpenPlatform Secure channel protocol (SCP'01) INIT_UPDATE operation can be analyzed via power traces.

## Application Attacks

Focus on logical attacks possible by "malware":
- No physical access to target card assumed, remote attacks
- Man-in-the-middle attacks
- Redirection of traffic, remote smart card access

Target applications:
- Banking app (login, transaction authorization)
- Resources protected by two-factor authentication (VPNs)
- DRM applications (user is attacker)
- Citizen ID cards (ID theft)

### Where to Log/Manipulate Communication

- Code inject application
- PC/SC (`winscard.dll`) -- load malicious DLL stub
- Virtual reader, change/inject new driver
- In-card logger
- SW USB sniffer
- HW USB sniffer
- Malicious reader firmware

### Writing Own winscard.dll (PC/SC)

Based on ApduView utility (by Fernandes). Stub DLL intercepts all `SCardTransmit()` calls and logs APDUs:

```
SCardTransmit (handle 0xEA010001)# apduCounter:0#
transmitted:00 a4 04 00 0a a0 00 00 00 28 80 10 30 01 ff
received:6a 81
```

Capabilities:
- Log all APDU sent via `SCardTransmit()`
- Log all `SCardXXX` function calls
- Manipulate incoming/outgoing APDUs (modify content, replay previous packets, simulate presence of smart card)
- Reorder smart card readers reported by system
- Add virtual reader and handle corresponding `SCardTransmit()`
- Redirect communication via socket to remote machine (remote smart card via TCP/IP)

## Attacks in the Wild

### German Banking Malware (2009)

- Two-factor authorization of transactions (chipTAN/cardTAN)
- Application code injection: modifies info about transaction and balance shown to user in browser, intercepts/modifies transaction data for signature by smart card
- Related: "The Fairy Tale of What You See Is What You Sign" (2001) -- importance of physical PIN-pad and display of transaction amount independently

### ZeuS Smartcard Support Module

- ZeuS Banking Trojan (2010, 2012)
- Analyzed by A. Matrosov, Group-IB and others
- Smart card controlled via PC/SC interface

### Win32/Spy.Ranbyus

- Analyzed by A. Matrosov
- Scans for available smart cards, info sent to C&C
- Uses PC/SC SmartCard API for scan
- Later redirects communication on USB level (FabulaTech USB for RD installed)

### Skimmers, PoS Hacks

- Manipulated PoS firmware
- Magnetic skimmer (+GSM)
- MitM: chip verified by signature

### JavaCard Applet Firewall Issues

Main defense for separation of multiple applets. Platform implementations differ, usually due to unclear and complex specification. If problem exists, it is out of developer's control.

Example vulnerability (dangling reference):
```java
short[] array1, array2; // persistent variables
short[] localArray = null; // local array
JCSystem.beginTransaction();
array1 = new short[1];
array2 = localArray = array1; // dangling reference!
JCSystem.abortTransaction();
```

Firewall Tester project (W. Mostowski) -- open and free tool to test the platform before selection: http://www.sos.cs.ru.nl/applications/smartcards/firewalltester/

### JavaCard Applet Firewall Bypass

A malicious JavaCard applet can potentially bypass the applet firewall to access data belonging to other applets on the same card, exploiting JCVM implementation flaws.
