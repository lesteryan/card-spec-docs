---
title: "Tutorial: Programming JavaCards - Cryptographic Smart Cards"
standard: Java Card
version: N/A
publisher: CRoCS Research Group, Faculty of Informatics, Masaryk University
topic: Java Card applet development tutorial and smart card programming
---

# Tutorial: Programming JavaCards

**Author:** Petr Svenda (svenda@fi.muni.cz), Faculty of Informatics, Masaryk University

**Presented at:** SPACE 2015

**Resources:** http://crcs.cz/sc

## Introduction to Smart Cards

### Basic Types of Cards

- **Contactless "barcode":** Fixed identification string (RFID, < 5 cents)
- **Simple memory cards:** Small write memory (< 1KB) for data (~10 cents) - magnetic stripe, RFID
- **Memory cards with PIN protection:** Memory (< 5KB), simple protection logic (< $1)
- **Cryptographic smart cards:** Support for real cryptographic algorithms - Mifare Classic ($1), Mifare DESFire ($3)
- **User-programmable smart cards:** Java cards, .NET cards, MULTOS cards ($10-$30)

### Cryptographic Smart Card Hardware

- 8-32 bit processors @ 5-20MHz
- Persistent memory: 32-100kB (EEPROM)
- Volatile fast RAM: usually < 10kB
- Truly random number generator
- Cryptographic coprocessor (3DES, RSA-2048, ...)
- 8.8 billion units shipped in 2014 (ABI Research) - mostly telco, payment and loyalty

### Main Advantages

- High-level security (CC EAL4 and higher)
- Fast cryptographic coprocessor
- Programmable secure execution environment
- Secure memory and storage
- On-card asymmetric key generation
- High-quality and very fast RNG
- Possibility for secure remote card control

## Modes of Usage

### Smart Card Carries Fixed Information

Fixed information ID transmitted, no secure channel. Low cost but attacker can eavesdrop and clone chip.

### Smart Card as Secure Carrier

Key(s) stored on card, loaded to PC before encryption/signing/authentication, then erased. High speed usage possible (>> MB/sec), but attacker with PC access during operation can obtain the key.

### Smart Card as Encryption/Signing Device

PC sends data for encryption/signing. Key never leaves the card (personalized in secure environment, protected during transport and usage). Attacker must attack the smart card. Low speed encryption (~kB/sec) due to communication speed and limited card performance.

### Smart Card as Computational Device

PC sends input for application on smart card. Application code and keys never leave the card. Smart card can do complicated programmable actions and open secure channels to other entities. PC acts as transparent relay only.

### Smart Card as Root of Trust

Secure boot process, remote attestation. Smart card provides robust store with integrity. Application can verify before passing control (measured boot). Computer can authenticate with remote entity.

## Java Card Basics

### Main Standards

- **ISO 7816:** Card physical properties, physical layer communication protocol, packet format (APDU)
- **PC/SC, PKCS#11:** Standardized interface on host side
- **GlobalPlatform:** Remote card management interface, secure installation of applications
- **Java Card:** Open programming platform from Sun/Oracle, applets portable between cards

### JavaCard Specification (1996)

- Maintained by Oracle (originally Sun Microsystems)
- Cross-platform and cross-vendor applet interoperability
- Freely available specifications and development kits

Java Card applet: Java-like application uploaded to a smart card and executed by the Java Card Virtual Machine.

### Java Card Applets

- Written in restricted Java syntax (byte/short only, missing most Java objects)
- Compiled using standard Java compiler
- Converted using Java Card converter (checks bytecode restrictions, can be signed/encrypted)
- Uploaded and installed into smartcard, executed in JCVM
- Communication using APDU commands (small packets with header)

### JavaCard API Versions

**Java Card 2.1.x/2.2.x:**
- Widely supported
- Basic symmetric and asymmetric cryptography
- PIN, hash functions, random number generation
- Transactions, utility functions

**Java Card 2.2.2:**
- Last version from 2.x series
- Extended algorithm support
- Long "extended" APDUs, BigNumber support
- Biometric capability
- External memory usage, fast array manipulation methods

**Java Card 3.x:** Classic vs. Connected editions

## Developing JavaCard Apps

### APDU (Application Protocol Data Unit)

Basic logical communication datagram: header (5 bytes) + up to ~256 bytes of user data.

**Header format:**
- `CLA` - instruction class
- `INS` - instruction number
- `P1`, `P2` - optional parameters
- `Lc` - length of incoming data
- `Data` - user data
- `Le` - length of expected output data

### JC Development Process

1. Extend `javacard.framework.Applet`
2. Compile Java `*.class` (Java 1.3 binary format)
3. Convert `*.class` to `*.jar/cap` (Java Card Converter)
4. Upload `*.jar/cap` to smart card (GPPro/GPShell)
5. Install applet (GPPro/GPShell)
6. Write user Java app (`javax.smartcardio.*`)
7. Use applet on smart card (APDU)

### Quick Start

1. Get JavaCard smart card and reader (e.g., NXP JCOP J2A081 80K)
2. Install Java SDK and ant build environment
3. Download AppletPlayground project (https://github.com/martinpaljak/AppletPlayground)
4. Download GlobalPlatformPro uploader (https://github.com/martinpaljak/GlobalPlatformPro)

### Managing Applets

**Compile and convert:**
```
> ant toys
```

**List applets on card:**
```
> gp -list --verbose
```

Example output:
```
Auto-detected ISD AID: A000000003000000
Card reports SCP02 with version 255 keys
Master keys:
  ENC: Ver:0 ID:0 Type:DES3 Len:16 Value:404142434445464748494A4B4C4D4E4F
  MAC: Ver:0 ID:0 Type:DES3 Len:16 Value:404142434445464748494A4B4C4D4E4F
  KEK: Ver:0 ID:0 Type:DES3 Len:16 Value:404142434445464748494A4B4C4D4E4F
```

**Upload applet:**
```
> gp --install OpenPGPApplet.cap --verbose
```

**Communicate (send APDU):**
```
> gp --apdu B0541000 -d
A>> T=1 (4+0000) B0541000
A<< (0016+2) (32ms) 801D52307393AC0AB1CC242F6905B7C5 9000
```

**Delete applet:**
```
> gp --delete D27600012401 --deletedeps
```

### JavaCard Application Running Model

1. Uploaded package (application binary)
2. Installed applet from package (running application)
3. Applet runs until deleted from card
4. Applet suspended when power is lost: transient RAM data erased, persistent EEPROM data remains, currently executed method interrupted
5. When power resumed: unfinished transactions rolled back, applet continues with same persistent state, waits for new command
6. Applet deleted by service command

### OpenPlatform Package/Applet Upload

- Security domain selection
- Secure channel establishment with security domain
- Package upload (local in trusted environment, or remote with relayed secure channel)
- Applet installation (separate instance with unique AID, privileges and parameters passed, applet-specific installation data)

## Symmetric Crypto Applet

### Random Numbers

```java
// javacard.security.RandomData
// Two versions: ALG_SECURE_RANDOM (truly random), ALG_PSEUDO_RANDOM (usually same)

private RandomData m_rngRandom = null;
// CREATE RNG OBJECT
m_rngRandom = RandomData.getInstance(RandomData.ALG_SECURE_RANDOM);
// GENERATE RANDOM BLOCK WITH 16 BYTES
m_rngRandom.generateData(array, (short) 0, ARRAY_ONE_BLOCK_16B);
```

Very fast and high quality output; bottleneck is usually card-to-terminal link.

### Key Generation and Initialization

```java
// CREATE DES KEY OBJECT
DESKey m_desKey = (DESKey) KeyBuilder.buildKey(
    KeyBuilder.TYPE_DES, KeyBuilder.LENGTH_DES3_3KEY, false);

// Generate from RNG
m_rngRandom.generateData(array, (short) 0,
    (short) KeyBuilder.LENGTH_DES3_3KEY / 8);

// SET KEY VALUE
m_desKey.setKey(array, (short) 0);
```

### Symmetric Encryption

```java
// javacard.security.Cipher
// INIT CIPHER WITH KEY FOR ENCRYPT DIRECTION
m_encryptCipher.init(m_desKey, Cipher.MODE_ENCRYPT);

void Encrypt(APDU apdu) {
    byte[] apdubuf = apdu.getBuffer();
    short dataLen = apdu.setIncomingAndReceive();

    // CHECK EXPECTED LENGTH (MULTIPLY OF 64 bits)
    if ((dataLen % 8) != 0)
        ISOException.throwIt(SW_CIPHER_DATA_LENGTH_BAD);

    // ENCRYPT INCOMING BUFFER
    m_encryptCipher.doFinal(apdubuf, ISO7816.OFFSET_CDATA,
        dataLen, m_ramArray, (short) 0);

    // COPY ENCRYPTED DATA INTO OUTGOING BUFFER
    Util.arrayCopyNonAtomic(m_ramArray, (short) 0,
        apdubuf, ISO7816.OFFSET_CDATA, dataLen);

    // SEND OUTGOING BUFFER
    apdu.setOutgoingAndSend(ISO7816.OFFSET_CDATA, dataLen);
}
```

## Algorithms and Performance

### Algorithm Support Database

Resource: http://www.fi.muni.cz/~xsvenda/jcsupport.html (JCAlgTester project, 43+ cards tested)

Notes:
- Same hardware sells in several configurations (e.g., AES present but disabled)
- ATR alone is not sufficient identification (can be changed via service command)
- Certification reports (NIST FIPS 140) provide more details

### Supported Algorithms Summary

- **Always supported:** TRNG, 3DES, RSA-1024b, SHA-1, MD5, on-card key generation
- **Supported by newer cards:** AES-128/192/256, RSA-2048b, ECC
- **Usually supported by newer cards:** SHA2-256, EC-DH key agreement

## Best Practices

### Execution Speed Hints

**Memory management:**
- `new` allocates in EEPROM (persistent but slow) - do not use for temporary or sensitive data
- Use `JCSystem.getTransientByteArray()` for RAM buffer
- Local variables automatically in RAM
- Allocate all resources in constructor (executed only once during installation)

**Performance:**
- Use API algorithms and utility methods (much faster, uses cryptographic coprocessor)
- Garbage collection usually not available - do not use `new` except in constructor
- Keep Cipher or Signature objects initialized if possible (key initialization takes non-trivial time)
- Use copy-free style: `foo(byte[] buffer, short start_offset, short length)`
- Do not use recursion or frequent function calls (slow due to context overhead)
- Do not use OO design extensively (slow)

### Security Hints

**Data protection:**
- Use API algorithms/modes rather than your own (protected in cryptographic hardware, general-purpose processor leaks more information)
- Store session data in RAM (faster and more secure against power analysis; EEPROM limited to 10^5-10^6 rewrites)
- Never store keys and PINs in primitive arrays - use specialized objects like `OwnerPIN` and `Key` (better protected against power, fault and memory read-out attacks)
- Erase unused keys and sensitive arrays: use `Key.clearKey()` or overwrite with `RandomData.generate()`

**Transaction security:**
- Use transactions to ensure atomic operations (power supply can be interrupted mid-execution)
- Be aware of attacks by interrupted transactions (rollback attack)

**Side-channel resistance:**
- Do not use conditional jumps with sensitive data (branching is recognizable with power analysis)
- Allocate all resources in constructor (applet installation usually in trusted environment; prevents attacks based on limiting available resources)
- Use automata-based programming model (well defined states and transitions)

## Power Analysis

### Reverse Engineering Java Card Bytecode

Goal: obtain code back from smart card. Java Card defines around 140 bytecode instructions. The JVM fetches instructions and executes them. Power traces from an oscilloscope can reveal:
- Individual bytecode instruction boundaries
- Conditional jump paths (different power traces for different branches)

This means conditional jumps based on sensitive data (keys, internal state) can leak information through side-channel analysis.
