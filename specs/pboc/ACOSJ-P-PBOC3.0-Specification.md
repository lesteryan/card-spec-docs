---
title: "ACOSJ-P PBOC 3.0 Specification"
publisher: "ACS (Advanced Card Systems)"
topic: "ACOSJ-P JavaCard chip PBOC 3.0 implementation: supported features, APDU commands, file structure"
---

# ACOSJ-P PBOC 3.0 Specification

## Product Overview

ACOSJ-P is a Java Card platform product supporting PBOC 3.0 debit/credit (DC) and electronic cash (EC/qPBOC) applications.

### ACOSJ-P Product Forms

- **Contact Interface**: Full-sized card module
- **Contactless Interface**: Full-sized card
- **Combi Interface** (Contact + Contactless): Full-sized card

## What is PBOC 3.0?

### Development Process of the PBOC Standard

- Released PBOC 1.0
- Released PBOC 2.0: Credit and Debit Series
- Released PBOC 2.0 (2010): Credit and Debit (low-value payment)
- Released PBOC 3.0: Increased focus on industrial collaboration and application innovation; Credit and Debit (low-value payment)

### Content of PBOC 3.0

17 Parts in Total:

- Obsolete: 3 parts
- Revised: 10 parts
- Supplemented: 4 parts

### PBOC 3.0 Function Classification

#### Basic Functions

- Standard debit/credit
- Low-value payment based on standard debit/credit
- Contactless IC card payment

Note: PBOC 3.0 added the cash load log function, contactless transaction log function, new version FDDA, etc.

#### Extended Functions

- Contactless low-value payment application
- Dual-currency electronic cash (EC) application
- Enhanced security algorithm
- IC card Internet terminal

### Main Functions Upgraded in PBOC 3.0

Specifications revised or abolished based on the original version, to improve the IC card transaction process, resolve problems that occurred in financial IC card applications, adapt to international development trends, and keep pace with international norms.

| Part | Description |
|------|-------------|
| Parts 1-13 | Original version (revised/abolished) |
| Part 14 | Comprehensive application based on contactless low-value payment application |
| Part 15 | Electronic cash dual-currency payment |
| Part 16 | IC card internet terminal |
| Part 17 | Enhanced debit/credit security |

- Part 14: Supplemented to meet requirements of applying financial IC card in public services like bus, subway, high-speed railway, etc.
- Part 15: Supplemented to meet the requirements of domestic cardholders for payments with financial IC cards in Hong Kong and Macau.
- Part 16: Supplemented to realize the integration of financial IC card application with internet payment, mobile payment, and other innovative payments.
- Part 17: Supplemented to realize domesticization of cards and terminal cipher algorithms, ensure the security of financial transactions, and achieve independence and controllability.

## What is DC?

The PBOC debit/credit (DC) application is rooted in EMV 2000. The application realizes offline/online payment at POS terminals and cash withdrawal transactions at ATM terminals by:

- Using the format of PKI digital certificates
- Realizing the asymmetric algorithm through "public key pair"
- Adopting static and dynamic data authentication
- Referring to different parameter settings in the card and the terminal

### Standard DC Transaction Process and Types

- **Online Process**: Standard debit/credit transaction with online authorization
- **Offline Process**: Standard debit/credit transaction with offline authorization

## What is EC and QPBOC?

### Concepts Related to Low-value Payment

| Type | Interface |
|------|-----------|
| Low-value payment based on standard debit/credit (EC) | Combi (Contact + Contactless) |
| Low-value payment based on quick debit/credit (QPBOC) | Contactless |
| Standard debit/credit | Contact |

### What is EC?

The concept of EC is defined in PBOC Part 13: Low-value payment specifications based on debit/credit application. EC is a low-value payment application that can be used in offline transactions.

To complete low-value EC offline payment transactions, data elements such as EC Balance, EC Balance Upper Limit, EC Single Transaction Limit, and EC Reset Threshold are added on the basis of the original DC application.

### What is QPBOC?

QPBOC is described in PBOC Part 12: Contactless integrated circuit card payment specification. In a nutshell, QPBOC is a combination of the PBOC DC application with improved transaction speed and the EC small-value payment application.

In aspects of transaction process handling, encryption algorithm implementation, and authentication data selection, QPBOC is greatly different from the standard DC application and the low-value payment EC application developed on the basis of the standard DC application. The main difference is the QPBOC process is simplified to speed up the transaction handling of the contactless interface.

## Product Features

### Common Features

- Same chip supports all interfaces (contact, combi, contactless)

### Compliance and Certifications

- Java Card 3.0.4
- Global Platform 2.2.1
- Mapping Guidelines 1.0.1
- CC EAL5+ (chip level)
- EMVCo (chip level)
- Passed PBOC 3.0 authentication of Bank Card Test Center (BCTC)
- Full support for DC/EC/QPBOC defined in PBOC 3.0

### Cryptographic Features

- DES/3DES
- RSA (up to 2048 bits)
- HASH: SHA1, SHA224, SHA256, SHA384, SHA512
- SM2/SM3/SM4

### Interface Specifications

#### Combi Interface

- 12 KB EEPROM
- Compliance with ISO 7816 Parts 1-4
- Compliance with ISO 14443 Type A standard
- T=0 protocol
- T=1 protocol
- Protocol T=CL (for contactless interface)

#### Contact Interface

- 12 KB EEPROM
- Compliance with ISO 7816 Parts 1-4
- T=0 protocol
- T=1 protocol

#### Contactless Interface

- 12 KB EEPROM
- Compliance with ISO 14443 Type A standard
- Protocol T=CL (for contactless interface)

## Technical Specifications

| Feature | Specification |
|---------|--------------|
| Interface | Combi / Contact / Contactless |
| Communication Speed | 9.6 - 625 kbps (Contact), 106 - 848 kbps (Contactless) |
| EEPROM | 12 KB |
| RSA | 768 to 2048 bits |
| DES/3DES | 56/112-bits |
| HASH | SHA1, SHA224, SHA256, SHA384, SHA512 |
| SM2/SM3/SM4 | Supported |
| PBOC | 3.0 |
| Java Card Classic | v3.0.4 |
| Global Platform | v2.2.1 |
| ISO 7816 | Parts 1/2/3/4, T=0/T=1 |
| ISO 14443 | Type A Only |
| Security Certification | CC EAL5+ (chip level) |

## Product Application

ACOSJ-P application areas:

### Bank Card Related Applications

- e-Payment
- Loyalty Card
- ATM Transactions
- Prepaid Card

### Third Party Payment Related Applications

- Low-value Payment
- Bank Card
- Citizen Card
- Payment of Utility Bills
