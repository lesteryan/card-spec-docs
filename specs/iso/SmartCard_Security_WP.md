---
title: "What Makes a Smart Card Secure?"
standard: ISO/IEC 7816, ISO/IEC 14443
version: "2012"
publisher: Smart Card Alliance
topic: Smart card security features including hardware, software, and cryptographic protections
---

# What Makes a Smart Card Secure?

## Executive Summary

Smart card-enabled applications are becoming more prevalent in many of today's businesses. The financial payments industry has moved to smart cards. The majority of regional financial organizations worldwide have mandated that financial credit and debit cards must be smart card-enabled by a specified date. There has been rapid acceptance of contactless smart card technology for fast, convenient and secure credit and debit payment. The United States Federal government has adopted smart card technology for its major credentialing initiatives: the Department of Defense Common Access Card, the Department of State electronic passport, and HSPD-12 identity credentials for all Federal government employees.

Smart cards are portable, personal security devices that can:
- Securely carry sensitive information
- Enable secure transactions
- Validate an individual's identity within a secure system
- Verify that an information requestor is authorized to access the information on the card

A smart card includes an embedded secure integrated circuit (IC) that can be either a secure microcontroller with internal memory or a secure memory IC alone. The card connects to a reader with direct physical contact or with a remote contactless radio frequency (RF) interface. With an embedded microcontroller, smart cards have built-in tamper resistance and the unique ability to securely store large amounts of data, carry out on-card functions (e.g., encryption and digital signatures), and interact intelligently with a smart card reader.

Security mechanisms are typically implemented at the card, OS, software, and system levels, providing layers of security. The government and financial payments industries have led the way in establishing security evaluation and certification programs using trusted third party labs to empirically verify that specific threats are prevented to a defined level of effectiveness.

## Secure Integrated Circuits and Smart Cards

### Secure Memory ICs

Memory ICs are used for smart card applications that need data storage with minimal requirements for data protection. They use non-volatile memory (NVM), typically EPROM (write-once) or EEPROM (up to 500,000 changes).

Every secure memory IC is identified by a unique serial number. Optional fields include authentication logic, counter logic, error counter, data, and secret codes or keys.

Security for memory cards is managed by static logic allowing execution of symmetric cryptographic algorithms with key lengths of up to 128 bits. In the simplest designs, secure memory ICs have logic that prevents writing or erasing data. More complex designs also restrict memory read access.

### Secure Microcontrollers

Secure microcontrollers consist of non-volatile memory, user memory, RAM, ROM, and an I/O unit. They are programmed to execute applications dynamically and may have a cryptographic engine for asymmetric and/or symmetric algorithms.

Program code (the OS) is written into ROM during IC manufacturing. Data and application codes are stored in NVM (EPROM, EEPROM, flash memory, or FRAM), modifiable under OS control after manufacturing.

Key feature: **dynamic active security**. If a user or system cannot successfully authenticate to the microcontroller, the stored data cannot be retrieved. The card can process internal data securely and output calculated results to a terminal.

On-chip security features:
- External clock frequency and voltage monitoring
- Memory access rights controlled by memory management and protection unit
- Active shield layer detecting probe attempts
- Random current noise on idle buses (bus confusion)
- Built-in sensors triggering security reset and RAM overwrite
- Current scrambling engine with true random number generator and random wait states (protecting against power and timing analyses)

### Protection of Sensitive Data

A secure smart card product must protect:
- **Confidentiality**: All sensitive data kept confidential (controlling access to IC memory)
- **Integrity**: Integrity of all sensitive data, code, and security functions maintained
- **Availability**: Required data always available, security functions always controlled and accessible

### Standards for Smart Cards

Contact secure ICs comply with ISO/IEC 7816:
- **Part 1**: Physical characteristics (X-rays, UV light, electromagnetic fields, static fields, ambient temperature)
- **Part 2**: Dimensions and location of contacts (number, function, position)
- **Part 3**: Electronic signals and transmission protocols

Contactless secure ICs comply with ISO/IEC 14443:
- **Part 1**: Physical characteristics
- **Part 2**: Radio frequency power and signal interface
- **Part 3**: Initialization and anti-collision (Type A and Type B modulations)
- **Part 4**: Transmission protocol (data block exchange, chaining, waiting time extension, multi-activation)

## Secure Microcontroller IC Attacks and Countermeasures

Acceptable security exists when the cost of a successful attack is an order of magnitude higher than the potential profit.

### Types of Attackers

- **Amateur**: Curious individuals ("see if it can be done")
- **Expert**: Scientific institutions and universities studying the technology
- **Professional**: Attack for financial reward or to obtain sensitive data

### Types of Attacks

**Fault attacks**: Alter IC internal workings to induce errors that reveal information. Countered by sensors controlling IC operation and redundant logical operations. If manipulated outside sensor parameters, the IC goes into alarm mode or prevents operation completely.

**Side-channel attacks**: Based on information from physical implementation (timing, power consumption, electromagnetic leaks, sound). Require considerable technical knowledge. Countermeasures:
- Random wait state insertion
- Bus confusion and memory encryption
- Continuous check of random characteristics
- Current scrambling/stabilizing
- Voltage regulation
- Dual bus rails

**Invasive attacks** (hardware attacks): Microprobing, focused ion beam (FIB), reverse engineering, circuit modification. Countermeasures:
- Flexible memory encryption (user memory, RAM, ROM)
- Memory management unit preventing cross-application access
- Active shielding
- Small IC geometry (0.22 um maximum feature size)
- Bus confusion and encryption
- Continuous random characteristic checking
- Proprietary timing and IC layout

### Secure Microcontroller Architecture

Security components:

- **Programmable active shield**: Covers entire IC with signal layers detecting probing attempts
- **Sensors**: Low/high frequency internal clock sensors, external clock sensors/filters, external/internal voltage sensors, temperature sensors, peak voltage sensors, glitch sensors, light sensors
- **Internal timing circuitry**: Inaccessible, used for cryptographic and security operations
- **CPU**: Proprietary timing making operations difficult to determine
- **Memory Management Unit (MMU)**: Hardware firewall preventing applets from accessing chip resources (valuable for multi-application platforms)
- **Memory/bus encryption module (ENCRPT)**: Encrypts stored data using keys in ROM/RAM/NVM with proprietary symmetric algorithm; RAM bus re-encrypted after each chip reset
- **Crypto coprocessors**: Execute 3DES, AES, RSA, ECC; offload from CPU with hardware security countermeasures
- **DES module**: Performs DES and Triple DES calculations
- **CRC module**: Verifies data integrity (standardized in ISO/IEC 7816 for contact, ISO/IEC 14443 for contactless)
- **Non-volatile memory encryption**: Data encrypted to prevent clear text extraction
- **Data bus encryption**: All data and addresses transmitted on bus are encrypted/scrambled
- **True Random Number Generator (RNG)**: Basis of cryptographic protocols; used for DPA/SPA hardening; creates random false wait states; protects keys in mutual authentication and encryption
- **Current masking device**: Scrambles current consumption via dummy memory access operations

### Secure Microcontroller Operating System

The OS is embedded in ROM during manufacturing. It defines program operations and includes software security features. Up to 50 percent of OS code may support security features. The software developer must know the IC architecture to optimize security module operation.

## Smart Card Interfaces and the Impact on Security

Four elements required for communication:
1. Power source
2. Clock signal transmission
3. Data transfer to the secure IC
4. Data transfer from the secure IC

### Contact Smart Card

Protocol interface: ISO/IEC 7816-3. Physical connections: ISO/IEC 7816-2. Card inserted into reader for physical connection between module and contact wiper pads.

### Contactless Smart Card

No physical connections. Power generated from reader RF field via inductive coupling in the antenna coil. The module has only two external contacts connected to an embedded antenna coil.

Data transfer managed by ISO/IEC 14443 protocols. Security features and data protection are exactly the same as contact smart cards -- only the data transfer method differs.

Power significantly decreases with distance. Communication limit for most secure microcontrollers: 2-4 inches (5-10 cm). NFC technology follows ISO/ECMA/ETSI standards and is compliant with ISO/IEC 14443.

### Dual-Interface Smart Card

Has both contact and contactless interfaces. Uses both ISO/IEC 7816 and ISO/IEC 14443 protocols. Example use case: transit card requiring contactless for fast throughput at turnstiles and contact for reloading at ATMs.

Hybrid cards (separate ICs for each mode) are an earlier solution now largely superseded by true dual-interface products.

### Security Implications of Different Interfaces

A contactless card is inherently as secure as a contact card -- the same security features are designed into both. Research concludes that "contactless technology is not fundamentally more vulnerable than contact technology."

Dual-interface ICs must be designed so one mode cannot leak information to the other. Some applications prevent simultaneous operation, though dual operation does not necessarily pose a threat if specified at design stage.

Contactless-specific attacks:
- **Eavesdropping**: Attacker listens using an alternative reader
- **Unwanted activation**: Attacker activates card without owner's knowledge
- **Denial of service**: Attacker interferes with RF transmissions
- **Man in the middle**: Fake reader captures data, relays via UHF link to fake card communicating with genuine reader

All thwarted with strong authentication and dynamic cryptography.

## Hardware Cryptographic Security vs. Software Security

Applying keys in software on open platforms (PCs, servers) leaves them open to reverse engineering. Adding secure hardware provides a means to deploy, protect, and apply root system keys within a secured environment.

System keys protected within a secure microcontroller can derive temporary session keys deployed in higher-capability host systems. This builds a chain of trust upon root keys guarded in the secure microcontroller but implemented at the processing speed of modern computing platforms.

The combination must balance:
- Communication bus speeds
- Processing capacity
- Key use/deployment

Examples:
- **Financial POS**: Secure Access Module (SAM) processes all transaction cryptography (SDA/DDA) using on-board DES/RSA crypto-coprocessors
- **Pay TV**: Smart card manages root system keys; bulk encryption runs in software on the host set-top box

Cryptographic algorithm options range from symmetric (DES, 3DES, AES) to asymmetric (RSA, ECC), selected based on application requirements.

## Layers of Security in Smart Card Implementations

### Security Overview

No single mechanism provides complete security. The objective: ensure time and effort to compromise a system yield no gain to the attacker. Countermeasures must incorporate hardware, software, and system security features ("layers of security").

Design principles:
- Accessing one IC's memory must not reveal master keys used throughout the system
- Breaking one card must not enable breaking many cards
- Multiple cryptographic keys can be changed at random or defined intervals
- OS can accept secure software downloads for new security features
- Back-office system can control suite of security features

### Security and Contactless Payments

Security measures at the card level:
- Each card has a unique built-in secret key using 128-bit encryption
- Generates unique card verification value (CVV/CVC) or cryptogram per transaction
- No two cards share the same key; key never transmitted
- Cardholder's name not exchanged between card and terminal
- Some cards use alternate numbers not usable for other payment types

Security measures at the system level:
- Payment networks detect and reject reuse of transaction information
- Online authorization, risk management, and fraud detection systems

### Security and EMV Payments

EMV smart cards implement security features beyond magnetic stripe:

**Card authentication** (terminal verifies card is genuine):
- Static Data Authentication (SDA)
- Dynamic Data Authentication (DDA)
- Combined DDA/Application Cryptogram Generation (CDA)

**Cardholder verification**: PIN confirms valid cardholder is present.

**Transaction authorization controls**:
- IC can be locked by online issuer message
- 1-in-N counters limit offline transactions
- Value counters track cumulative spend between online authorizations
- Card decides itself whether to go online (not relying on merchant floor limits)

**Fraud prevention**: Eliminates lost/stolen card fraud, cards-not-received fraud, and counterfeit card fraud. Card authenticated offline using issuer-programmed encrypted algorithm. PIN validation with retry counters that block the card.

**Online mutual authentication (OMA)**: Authorization Request Cryptogram (ARQC) and Authorization Response Cryptogram (ARPC).

EMV allows issuers to use scripts to modify data elements (PIN, risk parameters) on the card during online transactions.

### Other Smart Card Implementations

- **ePassports**: ICAO defines MRTD specifications; issuing countries implement their chosen security levels
- **Transit**: Contactless smart cards for automatic fare collection; security determined by issuing transit authority
- **U.S. Federal government**: FIPS 201 PIV cards (dual-interface) for physical and logical access, certified under FIPS 140-2
- **GlobalPlatform**: Specifications for open and interoperable infrastructure for smart cards, enabling cross-industry application loading, management, key management, and deployment

Additional authentication factors (PIN, biometric) further bind cardholder to card.

## Security Evaluations and Certifications

Standardized evaluations use trusted third party labs to verify that specific threats are prevented to a defined level of effectiveness. Measures include expertise, time, and cost of equipment required for attack. Results are published without disclosing specific countermeasures.

### Proprietary versus ISO Standardized Evaluations

**Standardized layered approach**: IC evaluated first, then OS/mask, then application/applet. Each step reuses prior certification. Example:
1. IC receives CC EAL5+ certification
2. OS/mask built per IC manufacturer specification, receives CC EAL4+
3. Application verified on certified IC+OS

**Proprietary approach**: Must verify each end product entirely. Changes require full resubmission. Significantly more costly.

### FIPS 140-2 and 140-3 for Cryptographic Modules

FIPS 140-2 is the U.S. government security standard for cryptographic modules (IC + OS + application software). It specifies best practices for implementing cryptographic algorithms, handling key material and data buffers, and working with the operating system.

Areas covered: module specification, ports and interfaces, roles/services/authentication, finite state model, physical security, operational environment, cryptographic key management, EMI/EMC, self-tests, design assurance, mitigation of other attacks.

**Four security levels:**

| Level | Requirements |
|-------|-------------|
| 1 | Production-grade components, obvious security functions, single-user mode |
| 2 | Physical tamper-evidence, role-based authentication, validated hardware and OS |
| 3 | Physical tamper-resistance, identity-based authentication, physical/logical interface separation |
| 4 | Much more onerous physical security, robust environmental attack defense |

Most smart cards certified to Level 2 or Level 3 via the Cryptographic Module Validation Program (CMVP).

FIPS 140-3 (proposed revision): Five security levels, separate software security section, non-invasive attack mitigation at higher levels, public security parameters concept, deferred self-tests, and strengthened authentication/integrity testing.

### ISO/IEC 15408 -- Common Criteria

Common Criteria (CC) is an internationally approved security evaluation framework (recognized by 14 countries) for secure ICs, smart card operating systems, and application software.

#### Protection Profiles

A protection profile defines standard security requirements for a specific product type. More than 25 profiles exist for smart card components.

Key profiles:
- **Security IC Platform Protection Profile** (CC-PP-0035-2007): Established by Eurosmart; used for both contact and contactless smart cards
- **Java Card Protection Profile**: Four sub-profiles covering runtime environment, virtual machine, API framework, and on-card installer
- **MULTOS**: Evaluated against SCSUG Smart Card Protection Profile v2.0

#### Evaluation Assurance Levels

Seven levels (EAL1-EAL7) measuring depth of engineering review. The EAL does not indicate actual security capabilities but stipulates the level of evidence reviewed. Most smart card components currently certified to EAL4+ and moving to EAL5+.

#### Certification Process

1. Vendor specifies Security Target (ST): product overview, threats, security feature implementation, protection profile conformity at specified EAL
2. Accredited testing laboratory evaluates the product
3. Successful evaluation results in official certification against specific protection profile at specific EAL

#### FIPS 140-2 Compared to Common Criteria

| Aspect | FIPS 140-2 | Common Criteria |
|--------|-----------|-----------------|
| Scope | Single cryptographic module | Security target vs. protection profile |
| Approach | Conformance tests, 4 levels | Evaluation of claims, 7 EALs |
| Composability | No composite approach | Composite evaluations supported |
| Applicability | Single product | Broad range of products |

A CC certificate cannot substitute for a FIPS 140 certificate. The four FIPS levels do not map directly to CC EALs.

### Industry Evaluations

#### FIPS 201 for Application Software

HSPD-12 mandated a standard for Federal employee/contractor identification. NIST published FIPS 201 (PIV). The PIV card is a dual-interface smart card for physical and logical access. All cryptographic functions must be FIPS 140-2/140-3 certified.

NIST Personal Identity Verification Program (NPIVP) validates PIV middleware and card application compliance with SP 800-73-1. The GSA FIPS 201 Evaluation Program ensures product/service compliance.

#### EMVCo Security Evaluations

EMVCo Security Evaluation Working Group (SEWG) evaluates all EMV-based contact and contactless smart card ICs and Common Payment Application (CPA) implementations. Individual payment brands (American Express, Discover, JCB, MasterCard, Visa) evaluate their own applications.

**IC Security Evaluation**: Evaluates IC product security against known attack methods. Performed by external laboratories, funded by product provider. Considers design, development, and delivery process security.

**CPA Smart Card Security Evaluation**: Evaluates how OS and payment applications follow security guidelines and build upon IC/OS security.

**Certification Process**: Provides "high" level of assurance per "Application of Attack Potential to Smartcards" (JIL). Balances black-box and white-box testing. Output: EMVCo Compliance Certificate with unique approval path number and evaluation date.

#### Other Payment Brand Evaluations

Payment brands have specific evaluations for their unique applications (both magnetic stripe and smart card). Proprietary debit/stored value card issuers typically require CC evaluation prior to issuance.

### Operating System Evaluation

Card operating systems are independently evaluated:
- **Proprietary OS**: Most major manufacturers have CC and/or FIPS 140-2 certifications
- **Java Card**: Java Card Protection Profile (four sub-profiles for runtime, VM, API, installer)
- **MULTOS**: Standard security assurance target; some implementations achieved ITSEC E6 (equivalent to CC EAL7)

### Comparison of Security Evaluations

| Evaluation | IC | OS | OS+Application | Scope |
|-----------|----|----|----------------|-------|
| FIPS 140-2/140-3 | - | - | Yes | U.S. government; cryptographic module |
| FIPS 201 | - | - | Yes | U.S. government |
| Common Criteria (ISO 15408) | Yes | Yes | Yes | Cross industry |
| EMVCo | Yes | Yes | Yes | Payments industry |
| Payment Brands | - | - | Yes | Payments industry |

## Conclusions

Security is a core element of any payment and identity system; a properly-designed system is not dependent on the security of any single component. No single security mechanism provides complete security.

Smart card technology provides security at multiple levels:
- Secure microcontrollers with hardware security features thwart attackers
- On-card cryptographic functions authenticate card, cardholder, reader, and system
- Contact and contactless interfaces with increasingly powerful processors
- Wide range of memory options and flexible cryptographic algorithm implementations
- Established evaluation and certification programs provide confidence in security

By placing a secure smart card in the hands of the user, organizations can implement a layered security architecture that addresses the expected risk of security breaches and implements an end-to-end chain of trust.

## Glossary

| Term | Definition |
|------|-----------|
| AES | Advanced Encryption Standard (Rijndael). Block cipher adopted by U.S. government |
| Asymmetric keys | Public key and private key pair for complementary operations |
| Asymmetric cryptography | Uses public and private operations where deriving private from public is computationally infeasible |
| Attacks | Techniques to compromise smart card IC security |
| Biometric | Measurable physical characteristic or behavioral trait for identity verification |
| CC | Common Criteria. International security evaluation framework |
| Contact smart card | Connects via direct physical contact (ISO/IEC 7816) |
| Contactless smart card | Communicates via radio frequency interface |
| DDA | Dynamic Data Authentication (EMV) |
| DES | Data Encryption Standard |
| DPA | Differential Power Analysis |
| Dual-interface card | Single chip with both contact and contactless interfaces |
| ECC | Elliptic Curve Cryptography |
| EEPROM | Electrically erasable programmable read-only memory (up to 100,000+ changes) |
| EAL | Evaluation Assurance Level (Common Criteria) |
| EMV | Europay MasterCard Visa specifications |
| EMVCo | Organization managing EMV IC Card Specifications for Payment Systems |
| Encryption | Translating information into code readable only with the key |
| ePassport | Travel document with ISO/IEC 14443 IC chip |
| EPROM | Erasable programmable read-only memory (write-once) |
| Fault attack | Alters IC internals to induce operational errors |
| FIPS | Federal Information Processing Standard |
| FIPS 140-2/3 | Security Requirements for Cryptographic Modules |
| FIPS 201 | Personal Identity Verification of Federal Employees and Contractors |
| Flash memory | EEPROM erased and programmed in large blocks |
| FRAM | Ferroelectric RAM (fast, low power, 100 trillion+ cycles) |
| Hybrid card | Two separate chips (contact and contactless), not interconnected |
| Invasive attacks | Hardware attacks using probing, FIB, reverse engineering |
| ISO/IEC 7816 | Standard for smart cards with contacts and command set |
| ISO/IEC 14443 | Standard for contactless proximity cards (<10 cm, 13.56 MHz) |
| Key | Value used with cryptographic algorithm to encrypt/decrypt |
| MCU | Microcontroller (CPU + RAM + ROM + I/O + timers) |
| Multi-application card | Runs multiple applications on single card |
| NFC | Near Field Communication (ISO/IEC 18092, 10-20 cm, compatible with ISO 14443) |
| NIST | National Institute of Standards and Technology |
| NVM | Non-volatile memory (retains data without power) |
| PIN | Personal identification number |
| PIV card | Personal Identity Verification card (FIPS 201) |
| Protection profile | Standard security requirements for CC evaluation |
| RAM | Random access memory (volatile) |
| Reader | Device communicating with card/token |
| ROM | Read-only memory |
| RSA | Public/private key encryption (Rivest, Shamir, Adleman) |
| SDA | Static Data Authentication (EMV) |
| Side-channel attacks | Based on physical implementation information (timing, power, EM) |
| Smart card | Device with embedded secure IC (microcontroller or memory), contact or contactless |
| SPA | Simple Power Analysis |
| Symmetric cryptography | Same secret key for both originator and recipient operations |
| Triple DES (3DES) | DES cipher applied three times |
