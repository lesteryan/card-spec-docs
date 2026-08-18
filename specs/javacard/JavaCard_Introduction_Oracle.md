---
title: Java Card Platform Introduction
publisher: Oracle
topic: Java Card platform architecture, ecosystem, and deployment
---

# Java Card Platform

## Core Characteristics

### Compact Virtual Machine

Low footprint Split VM. Hardware-agnostic content. Applications can be loaded or removed after issuance.

### Certifiable Design

Products certified at Common Criteria EAL 5 and above. Protection Profile available. Applications can be certified. Platform can be certified.

### Application Firewall

Allowing Secure Multi-Application and Multi-Tenancy with low memory consumption. Applications isolation (firewall, controlled sharing).

### Open Platform

Public specification and SDK. Community support through Oracle and Java Card forum. Multi applications.

### Compliance

TCK enabling compatibility across products and implementations. Align with standards (GlobalPlatform, ETSI, 3GPP, GSMA, ISO).

### IoT Extensions

Introduced in Version 3.1. Security Service APIs. GPIO, SPI, ISO support.

## Role of Platform Components

### JC Runtime Environment

- Defines runtime behavior
  - Application model and lifecycle
  - Memory model
- Enforces security model
  - Isolation of applications and sharing

### JC Virtual Machine

- Loads code
- Executes code
- Controls the access to resources

### JC Application Programming Interface

- Defines Application framework
- Provide I/O communication means
- Cryptography and security framework
  - Symmetric and asymmetric crypto
  - Keys, PIN codes, certificates
  - Biometry

## Java Card VM Technology

### Off-card

- Class loading, linking and name resolution
- Bytecode verification, optimization and conversion

### On-card

- Bytecode execution and security enforcement

### CAP (.cap) File

- Contain executable code and can be downloaded and installed onto a Java Card enabled device
- Output of the Converter tool
- Verified off-card by the off-card verifier tool

### Export (.exp) File

- Public facade of a package in a CAP file
- Contains public API information
- Used by the converter tool for linking
- Used by the verifier tool for verification

## Java Card VM and Applet Lifetime

- The Java Card VM runs forever.
- VM only stops temporarily when power is removed.
- VM starts again and recovers its previous object heap from persistent storage when the card is next powered up.
- Applet's life starts when it is properly installed and registered with the system registry.
- Applet's life ends when it is removed from the system registry.

## Memory Model

### ROM

Used for platform code.

### Persistent Memory (Flash/EEPROM)

- All objects are by default created in persistent memory
- All persistent objects persist across CAD sessions
- Transaction mechanism for atomicity

### Transient Memory (RAM)

- Partitioned into Clear-On-Deselect, Clear-On-Reset and Stack space
- Transient objects have their headers in persistent memory and data in RAM
- Not transacted

## Java Language Subset

### Supported

- Small primitive data types: boolean, byte, short, int (optional)
- One-dimensional arrays
- Objects
- Packages, classes, interfaces, and exceptions
- Java object-oriented features such as inheritance, virtual methods etc.
- Optional object deletion

### Unsupported

- Large primitive data types: long, double, float
- Characters and strings
- Multidimensional arrays
- Dynamic Class Loading
- Security Manager
- Finalization
- Threads
- Cloning
- Varargs
- Keywords (native, synchronized, transient, volatile, strictfp, enum, assert)

## Application Isolation (Firewall)

- Firewalls partition the Java Card platform's object system into separate protected object spaces called contexts
- Object access only allowed within the same context
- Access across firewall (different context) allowed through special mechanisms

## Comprehensive API

### Application Framework

`java.lang`, `java.io`, `javacard.framework`

- Application lifecycle
- Memory and transaction management, Sharing
- I/O protocols - ISO 7816 based protocols

### Cryptographic Framework

`javacard.security`, `javacardx.crypto`

- Random number generation
- Message Digest
- Symmetric and Asymmetric cryptography for Encryption, Decryption, Signature, Verification
  - AES, SM4, HMAC, multiple modes (ECB, CBC, CFB, CTR, XTS) and multiple paddings
  - RSA, DSA, Elliptic Curves (Brainpool, SECP, curve25519, curve448, FRP256v1, SM2)
- Key Agreement (DH, XDH) and Key Generation (RSA, DSA, ECC)

### Security Framework

`javacard.security`, `javacardx.security`

- Keys and PIN codes management
- Integrity and CRC
- Security assertions

### Biometry

`javacardx.biometry`, `javacardx.biometry1toN`

- Enrollment of biometric templates and verification of biometric data

### Big Numbers Operations

`javacardx.framework.math`

- Arithmetic operations on big numbers

### ASN.1 TLV Structures Handling

`javacardx.framework.tlv`

- Parsing of BER TLV structures

### System Time Management

`javacardx.framework.time`

- Manage system uptime and perform operations on time durations

### Certificate Management

`javacardx.security.cert`

- Parsing and storage of X.509 certificates

### Pseudo Random Functions and Key Derivation Functions

`javacardx.security.derivation`

- KDF schemes (NIST SP800-108, ANSI X9.63, ICAO, IEEE1363) and PRF (TLS 1.1 and 1.2)

### Monotonic Counter

`javacardx.security.util`

- Secure implementation of monotonic counters for anti-replay

### Extended I/O

`javacardx.framework.nio`, `javacardx.framework.event`, `javacardx.external`

- Event framework and I/O buffer management

## APDU Based Communication

Command APDU flows from Host through CAD to JCRE on Card. Response APDU flows back from Card to Host.

## Java Card 3.1 Key Features (Jan 2019 Release)

### Java Card Platform

- Large Application support (optional)
- Simplified Library Deployment (optional)
- Extensible I/O Model (optional)
- Security Services APIs (optional)
- New Crypto Extensions (optional)
- Static Resources for Applications
- Optimized Array Management
- Backward Compatibility
- Improved API Upgrade Mechanism

### Java Card Development Kit

- Implements 3.1 Specification
- New tools / emulator packaging
- Documentation Improvements

### Java Card TCK

- Compliance with 3.1 Specification
- Continued test coverage enhancements

## Building a Java Card Solution

### Java Card Platform (Oracle)

Oracle delivers Java Card Platform specifications, test suites and reference implementation code for the Java Card runtime and APIs.

### Java Card Products (Licensees)

Java Card licensees implement the specifications in software or hardware products, certify and sell to end users (device OEMs, IoT solutions vendors, MNOs).

### Java Card Content (Security Service Providers)

Security Service Providers develop applications against the specifications, using the Oracle SDK or 3rd party tools, and deploy on Java Card Products.

## Typical Secure Hardware

- **SIM card / smart-card / tag / token / ePassport** - Removable Secure Element: standalone secure microcontroller plugged into host device
- **Embedded Secure Element** - Separate chip soldered in host device
- **Integrated Secure Element** - Part of the design of a chip

## Java Card in IoT

Key value propositions:

- **Edge Security on Any Hardware** - IoT Security Services with a choice of hardware options
- **Connectivity + Security** - Security and SIM applications into one security device
- **Programmable and Extensible** - New IoT services can be added using standard-based Java tools
- **Renewable Security** - Updatability ensures always-current device security

## Resources

- Java Card Platform Specification 3.1 - Latest release of the Java Card specification and the reference for Java Card products.
- Java Card Development Kit Tools - Used to convert and verify Java Card applications. Compatible with versions 3.1, 3.0.5 and 3.0.4.
- Java Card Development Kit Simulator - Includes a simulation component and Eclipse plug-in. Combined with the Tools, it provides a complete, stand-alone development environment.

URL: https://www.oracle.com/technetwork/java/javacard
