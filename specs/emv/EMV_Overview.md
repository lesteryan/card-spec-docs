---
title: "EMV Overview"
publisher: "EMVCo"
topic: "EMV technology overview: chip card basics, transaction flow summary, security features, global deployment"
---

# EMV Overview

## EMV Specification History

| Date | Version |
|------|---------|
| May 1994 | Version 1.0 EMV Part 1 |
| Aug 1994 | Version 1.0 EMV Part 2 |
| Oct 1994 | Version 1.0 EMV Part 3 |
| Jun 1995 | Version 2.0 EMV |
| Jun 1996 | Version 3.0 EMV'96 |
| May 1998 | Version 3.1.1 |
| Dec 2000 | EMV2000 (Version 4.0) |

## EMV Versions 1 and 2

Divided into 3 parts:

- Part 1: Electromechanical Characteristics, Logical Interface and Transmission Protocol
- Part 2: Data Elements and Commands
- Part 3: Transaction Processing

## EMV '96

### IC Card Specification

- Part 1: Electromechanical Characteristics, Logical Interface and Transmission Protocol
- Part 2: Data Elements and Commands
- Part 3: Application Selection
- Part 4: Security Aspects

### IC Card Terminal Specification

- Part 1: General Requirements
- Part 2: Software Architecture
- Part 3: Cardholder, Attendant and Acquirer Interface

### IC Card Application Specification

(Single document)

## EMV 2000

### Book 1: Application Independent ICC to Terminal Interface Requirement

- Part 1: Electromechanical characteristics, logical interfaces and transmission protocol (equivalent to ISO-7816 parts 1, 2 and 3)
- Part 2: File Commands and Application Selection

### Book 2: Security and Key Management

- Static and Dynamic Authentication
- PIN Encipherment and Verification
- Application Cryptogram and Issuer Authentication
- Secured Messaging
- CA Public Key Management Principles and Policies
- Terminal Security and Key Management Requirements

### Book 3: Application Specification

- Part 1: Data Elements and Commands
- Part 2: Debit and Credit Application Specification
  - Files for financial transaction interchange
  - Transaction flow
  - Generate AC coding
  - Functions used in transaction processing

### Book 4: Cardholder, Attendant and Acquirer Interface Requirements

- Part 1: General Requirements
  - Terminal types and capabilities
  - Functional requirements
  - Physical characteristics
  - Security requirements
- Part 2: Software Architecture
- Part 3: Cardholder, Attendant and Acquirer Interface

## EMV Card Layering

The EMV card architecture layers from bottom to top:

1. **ISO 7816** - Physical and electrical interface standard
2. **EMV Specs** - Core EMV specification
3. **Issuer Requirements** (VIS 1.4 / M/Chip) - Payment scheme-specific requirements

## EMV Specifications: Objectives

- Universal acceptance of chip debit/credit cards
- Ensure that payment functions are performed consistently and securely at the point of transaction
- Define minimum functionalities to support international interoperability

## EMV Concepts

### Offline Risk Management

Offline risk management decisions are taken by:

- Terminal (acquirer)
- Card (issuer)

Three possible outcomes:

1. Offline approval of transaction
2. Online approval of transaction
3. Denial of transaction

Card decisions are made according to Risk Management Rules defined by the issuer.

### EMV as a Toolbox

EMV is a "toolbox." Each issuer is free to decide on the rules for:

- Security
- Risk management
- Implementation

Each acquirer is free to decide on his own risk management parameters.

### Example: Offline Approval

Given risk management rules: "Online if transaction > $40" and "Online every 3 offline transactions":

1. Cardholder requests a $20 transaction
2. Card approves offline and provides a signature (transaction certificate)

### Example: Rejected Offline, Approved Online

Given the same rules:

1. Cardholder requests a $30 offline transaction
2. Card says "No, please ask my issuer bank"
3. Terminal sends online request to issuer
4. Issuer approves
5. Terminal informs cardholder of approval
6. Card provides signature

### Example: Online Transaction

Given the same rules:

1. Cardholder requests a $100 transaction
2. Card says "Yes, but please ask my issuer bank" (amount exceeds $40 limit)
3. Terminal sends online request to issuer
4. Issuer approves
5. Terminal informs cardholder of approval
6. Card provides signature

## Transaction Types

### Offline Transaction

Steps performed:

1. Authorization Controls
2. Cardholder Verification
3. Offline Data Authentication
4. TC (Transaction Certificate) generation

Flow: Card -> Terminal -> Store -> Acquirer -> Network -> Issuer (TC + new data sent at clearing)

### Online Transaction

Steps performed:

1. Authorization Controls
2. Cardholder Verification
3. Offline Data Authentication
4. ARQC generation (for online request)
5. ARPC validation (for online response)
6. TC generation (for clearing)

Flow:
- To issuer: Authorization Request Cryptogram + new data/results of offline risk management
- From issuer: Authorization Response Cryptogram + new data + post-issuance updates
- At clearing: Transaction Certificate + new data

## EMV Specification Coverage

**Specified by EMV:**

- Data authorization
- Transaction flow and data
- Risk management
- Cryptography of transaction

**Not specified by EMV:**

- Data collection
- Transaction storage
- Communication protocol
- Personalization
- Interface (physical)

## Terminal Coverage

**Specified by EMV:**

- Transaction sequence
- Interface
- Specific functions

**Defined by Europay, Mastercard or Visa:**

- Acquirer parameters
- Transaction log
- Communication protocol
- Parameters
- Authorization format

## EMV Terminal Transaction Flow

The terminal transaction flow proceeds through these stages:

1. Application Selection
2. Initiate Application
3. Read Application Data
4. Static/Dynamic Data Authentication
5. Processing Restriction
6. Cardholder Verification
7. Terminal Risk Management
8. Terminal Action Analysis
9. Decision: Online or Offline?
   - **Online path**: Online Processing and Issuer Authentication -> Script Processing -> Completion
   - **Offline path**: Card Action Analysis -> Completion

## Transaction Functional Blocks

1. Application Selection
2. Card Authentication
3. Cardholder Identification
4. Authorization / Acceptance of Transaction
5. Script Processing

## Application Selection

The terminal negotiates with the card to select a mutually supported application:

- Terminal asks card what applications it supports
- Card responds with its application list
- Terminal selects based on: mutual support, priority settings, or cardholder choice

### Application Selection Process

1. Terminal cold resets card; if not an EMV card, warm reset
2. SELECT PSE DDF name = `1PAY.SYS.DDF01`
3. Read FCI using Get Response
4. Read DIR EF SFI using READ RECORD
5. Read supported applications using READ RECORD and match supported applications
6. Select the highest priority application supported by the terminal using the SELECT command on the ADF

## EMV Card Capabilities

- Authorization Controls
- Cardholder Verification Methods
- Usage Controls
- Authentication
- Dynamic Data Updates
- Exception Handling
- Multiple Functions

### Authorization Controls

Issuer-defined authorization parameters are based on the risk associated with the transaction type or the POS environment (e.g., online authorization, purchase limit and offline transaction counters).

- The chip authorizes the offline transaction
- Offline authorization reduces fraud and lowers costs
- The issuer may establish default online/offline modes depending on the product or account

The offline default may trigger the online mode based on:

- Reaching a preset limit to the offline activity (time/amount limit)
- First time use
- Type of transaction (e.g., cashback)
- Conditions at the POS (e.g., PINpad failure)

### Usage Controls

The chip manages card use based on conditions at the point of transaction using parameters and the processing power of the chip:

- **Geographic**: Restrict to domestic/international
- **Transaction**: Restrict usage to local goods and services, ATM, goods and services for international transactions, etc.
- **Inactive or expired accounts**: Force online or decline transaction
- **Ceiling value** of cash or cashback transaction
- **Maximum transaction amounts** allowed
- **Restricted usage** based on merchant type or terminal type

### Authentication

The chip enables risk management tools using cryptology and logical comparison between transaction and card data to verify the legitimacy of the card and the host:

- Offline data authentication to prevent fraudulent or altered data
- Online card authentication to detect counterfeited cards
- Issuer authentication for dynamic data update
- Transaction certificate to provide information confirming that actual steps and processes are performed by the card, the terminal and the merchant during a given transaction

### Dynamic Data Update

Data inside the chip can be updated at the POS without reissuing the card:

- Blocking an application or the entire card
- Unblocking an application or the entire card
- Resetting the PIN-try counter
- Changing the upper consecutive offline limit
- Changing the lower consecutive offline limit

### Exception Handling

- **Online inoperative**: The issuer can designate in the card a maximum number of offline transactions when the online processing is no longer operative.
- **PIN-try limit exceeded**: The issuer has the ability to allow more tries under certain circumstances.
- **Terminal fault**: Merchants can accept transactions using magnetic stripe.
- **Network fault**: The processor is allowed to edit the transaction.

### Multiple Functions

- The chip can store information about multiple functions
- The chip can communicate with various devices to allow the selection of different applications at the point of transaction
- The magnetic stripe can provide access to other services (e.g., ATM)
- It is possible to use the chip for other applications (e.g., loyalty, electronic purse, membership card)

## Card Authentication

### The Problem

In an international environment, there is no direct link between the card issuer and the terminal application (e.g., authenticating a Taiwanese EMV card in a Japanese terminal). Public key cryptography solves this problem.

### Static Data Authentication (SDA)

Uses RSA public key cryptography. Three steps:

**Step 1 - Certification of Issuer Public Key:**

- Payment scheme generates key pair: private key Ss(scheme), public key Ps(scheme)
- Issuer generates key pair: private key Si(issuer), public key Pi(issuer)
- Payment scheme certifies Pi using Ss
- Ps is distributed to acquirers and stored in terminals

**Step 2 - Personalization:**

- The issuer uses Si to create a digital signature of the card's static data
- The signed data and Pi certificate are stored in the card

**Step 3 - Authentication at Terminal:**

- Terminal uses Ps to verify the Pi certificate (ensures issuer authenticity)
- Terminal uses Pi to verify the data signature (ensures card authenticity)
- The proof of card authenticity is static (same signature every time)

### Dynamic Data Authentication (DDA)

Adds a card-level key pair on top of SDA:

- Payment organization certifies the issuer (Pi certified with Ss)
- The issuer certifies the card (Pic certified with Si)
- The card dynamically proves its authenticity to the terminal using its private key Sic

**Key difference from SDA:**

| | SDA | DDA |
|---|---|---|
| Storage | Certificate for issuer auth + digital signature for card auth | Certificate for issuer auth + certificate for card auth |
| Signature | Static (stored at personalization) | Dynamic (generated per transaction) |
| Hardware | No crypto co-processor needed | Requires RSA crypto co-processor |

DDA RSA calculation (1024 bits) takes approximately 800 ms.

## Cardholder Verification

The issuer defines a method and the conditions for identification. The terminal executes according to the agreed methods and conditions.

Methods include:

- Confirmation of holder identity (photo) and acceptance of the transaction (signature panel)
- Offline PIN verification (comparing with PIN in the chip)
- Encrypted online PIN verification (done by the host)

The PIN is optional and dependent on issuer market requirements, merchant segments and terminal types. The chip stores and processes issuer instructions on which CVMs are to be used in different situations.

### CVM List Example

Priority order: "PIN online if cash, else PIN offline if < $50, else Signature"

- PIN Online if the transaction is cash
- Otherwise, PIN offline if the transaction < $50
- Otherwise, paper signature if the PIN offline is incorrect

### Offline PIN Verification

Two modes:

- **Plaintext**: Terminal sends `VERIFY PIN 1234` -> Card compares with stored PIN
- **Enciphered**: Terminal encrypts PIN, sends `VERIFY PIN "#$&@"` -> Card deciphers and compares

## Transaction Authorization/Validation

Four components:

1. Acquirer Risk Management
2. Terminal's Decision
3. Card's Decision
4. Issuer Risk Management

### Acquirer Risk Management

Terminal risk management is defined by the acquirer. It consists of:

- **Floor limit checking**: Compare with the transaction amount
- **Random transaction selection**: To perform transaction online
- **Velocity checking**: After a number of consecutive offline transactions, the transaction should go online depending on consecutive limits, cumulative total, international limits, dual currency amount and limits

### Terminal Decision

Analyzes the result of previous functions:

- Card authentication result
- Cardholder identification result
- Acquirer risk management result

Based on the result, a joint acquirer-issuer decision is made.

### Terminal Action Analysis

Three possible outcomes:

| Condition | Result | Cryptogram Generated |
|-----------|--------|---------------------|
| Terminal/Issuer rejects | Rejected | AAC (Application Authentication Cryptogram) |
| Terminal/Issuer wants online | Approved Online | ARQC (Authorization Request Cryptogram) |
| Terminal approves offline | Approved Offline | TC (Transaction Certificate) |

### Card Action Analysis

The card performs its own risk management (not specified by EMV) and makes the final decision. The card can override the terminal's decision:

- Terminal requests offline -> Card may reject or force online
- Terminal requests online -> Card may reject
- Terminal rejects -> Transaction rejected

### Issuer Risk Management

Performed by the Generate AC command. Issuer decides its own rules. Examples:

- Counting total consecutive number of offline transactions
- Counting total consecutive amount of offline transactions
- Incorrect identification of cardholder
- Verification of previous transaction

The Generate AC command determines: Online, Offline, or Rejected. The specific risk management logic is not specified by EMV.

## Script Processing

### Mechanism

Allows issuer to be in direct contact with their cards during online transactions, independent of country and acquirer.

Capabilities:

- Change card parameters
- Blocking and unblocking of applications
- Other post-issuance updates

## EMV Card Commands

| INS Code | Command |
|----------|---------|
| 8x 1E | Application Block |
| 8x 18 | Application Unblock |
| 8x 16 | Card Block |
| 0x 82 | External Authentication |
| 8x AE | Generate Application Cryptogram |
| 0x 84 | Get Challenge (added in EMV2000) |
| 8x CA | Get Data |
| 8x A8 | Get Processing Options |
| 0x 88 | Internal Authentication |
| 8x 24 | PIN Change / Unblock |
| 0x B2 | Read Record |
| 0x A4 | Select |
| 0x 20 | Verify |
| 8xDx, 8xEx, 9xxx, Exxx | Reserved |

## Data Elements for Financial Transaction

ICC data objects are stored in fixed-size or variable-size records. All objects are in TLV (Tag-Length-Value) format.

**Primitive data object:**

```
Tag (1 or 2 bytes) | Length (1 byte) | Value
```

**Constructed data object:**

```
TL (TLV)(TLV) . . . (TLV)
```

The value field of a constructed object is called a template.

### Tag Structure

- Primitive object tag: 0x, 4x, 5x, 8x, 9x, Cx, Dx
- Constructed object tag: 2x, 3x, 6x, 7x, Ax, Bx, Ex, Fx
- 2-byte tag: indicated by odd F in first byte (e.g., 7Fxx, 9Fxx)
- Tag second byte is always within the range of 1F to 7F

### Examples of Data Objects

| Tag | Length | Value |
|-----|--------|-------|
| 5F24 | 3 | Application Expiry Date |
| 5A | Variable | Application Primary Account Number |
| 8C | Variable | Card Risk Management Data Object List 1 |
| 8D | Variable | Card Risk Management Data Object List 2 |

These are mandatory data objects.

### Static Data Authentication Objects

| Tag | Length | Value |
|-----|--------|-------|
| 8F | 1 | Certification Authority Public Key Index |
| 90 | 40-128 | Issuer Public Key Certificate |
| 93 | 40-128 | Signed Application Data |
| 92 | 1-34 | Issuer Public Key (Remainder) |
| 9F32 | 1-32 | Issuer Public Key (Exponent) |

### Record Data Object

- Records in SFI 1-10 must be in BER-TLV
- SFI 1 to 10: governed by the EMV specification
- SFI 11 to 20: proprietary data of payment systems
- SFI 21 to 30: proprietary data of the issuer
- The tag of a record data object is 70 (constructed data object)
- The Application File Locator (AFL) indicates files and records used for transaction processing

### Data Object Existence

| Code | Meaning |
|------|---------|
| M | Mandatory - must be present to allow terminal transaction processing |
| R | Required - terminal should not terminate transaction if not received |
| C | Conditional - necessary under certain conditions |
| O | Optional - necessary under certain conditions |

R and C are defined by Visa in the VSDC Requirements for Common Personalization document.

## IC Card File Structure

| Abbreviation | Full Name | Description |
|------|-----------|-------------|
| MF | Master File | Equivalent to root directory |
| DF | Dedicated File | Equivalent to sub-directory |
| EF | Elementary File | Equivalent to a data file (also called AEF or Application EF) |
| DIR File | Directory File | EF containing a list of applications supported by the card |
| DDF | Directory Definition File | Contains directory structure |
| ADF | Application Definition File | Contains a list of AEFs for an application |

### EMV Card Organization

```
MF (3F00)
 +-- DDF: 1PAY.SYS.DDF01 (PSE)
      |-- FCI of PSE
      |-- DIR EF (SFI)
      |    +-- FCI of DIR EF
      |
      +-- VSDC ADF (A000000003000)
      |    |-- Cardholder Data EF (SFI 01)
      |    |-- Application Data EF (SFI 02)
      |    +-- Authentication Data EF (SFI 03)
      |
      +-- EPURSE ADF (ADF_NAME)
```

PSE is usually also the MF.

### DIR EF

An EF residing inside a DDF. SFI must be between 1 to 10, where value is in DDF FCI. Used in the Application Selection process. Each entry is a record of the Application Template (tag 61).

Application Template contents:

| Tag | Length | Value | Presence |
|-----|--------|-------|----------|
| 4F | 5-16 | ADF name (AID) | Mandatory |
| 50 | 1-16 | Application Label | Mandatory |
| 9F12 | 1-16 | Application Preferred Name | Optional |
| 87 | 1 | Application Priority Indicator | Optional |

Example AIDs:

- `A0000000031010 01` = Visa Credit
- `A0000000031010 02` = Visa Debit

### DIR EF Record Structure

```
70h (template) -> 61h (application template) -> [4Fh (AID) + 50h (label) + 9F12h (preferred name) + 87h (priority) + 73h/CEh (EFID)]
```

- Tag 70h: template proprietary to this application
- Tag 61h: application template

### DDF (Directory Definition File)

- Implemented as a DF inside the card
- Mandatory to have the `1PAY.SYS.DDF01` DDF (Payment System Environment / PSE)
- Get Response after Select DDF returns the FCI template (a constructed data object)

### PSE DDF FCI

| Tag | Value | Presence |
|-----|-------|----------|
| 6F | FCI Template | Mandatory |
| 84 | DF Name | Mandatory |
| A5 | FCI Proprietary Template | Mandatory |
| 88 | SFI of DIR EF | Mandatory |
| 5F2D | Language Preference | Optional |
| 9F11 | Issuer Code Table Index | Optional |
| 9F3B | Application Reference Currency | Optional |
| BF0C | FCI Issuer Discretionary Data | Optional |

### ADF (Application Definition File)

- Implemented as a DF inside the card
- Can have many ADFs, with one ADF per application (e.g., Credit Card, Electronic Purse)
- Each ADF entry can be found in the DIR EF of `1PAY.SYS.DDF01`

Application Priority byte indicates:

- Application selected without holder's confirmation
- Application selected with holder's confirmation
- Priority of the selection from 1 (highest) to 15
- Reserved for future use (RFU) bits

### ADF FCI

| Tag | Value | Presence |
|-----|-------|----------|
| 6F | FCI Template | Mandatory |
| 84 | DF Name | Mandatory |
| A5 | FCI Proprietary Template | Mandatory |
| 87 | Application Priority Indicator | Mandatory |
| 9F38 | Processing Options Data Object List (PDOL) | Optional |
| BF0C | FCI Issuer Discretionary Data | Optional |

## Files for Financial Transaction Interchange

EMV specifications only define:

- The structure
- The commands to access files
- Data objects

Rules:

- The issuer maps appropriate data objects to files (SFI 1-10) according to their needs
- Linear free READ, but may be a conditional UPDATE
- Each record is limited to 254 bytes, including tag and length
- Each record is a constructed data object, tag 70
- AFL defines the file and record required for application processing (response from Get Processing Options)

### Cardholder-related Data File

| Tag | Value | Presence |
|-----|-------|----------|
| 5F24 | Application Expiry Date | M |
| 5A | Application PAN | M |
| 5F25 | Application Effective Date | O |
| 5F34 | Application PAN Sequence Number | O |
| 5F20 | Cardholder Name | O |
| 9F0B | Cardholder Name Extended | O |
| 5F28 | Issuer Country Code | O |
| 5F30 | Service Code | O |
| 9F1F | Track 1 Discretionary Data | O |
| 57 | Track 2 Equivalent Data | O |
| 9F20 | Track 2 Discretionary Data | O |

### Application-related Data File

| Tag | Value | Presence |
|-----|-------|----------|
| 8C | Card Risk Management Data Object List 1 | M |
| 8D | Card Risk Management Data Object List 2 | M |
| 9F05 | Application Discretionary Data | O |
| 9F07 | Application Usage Control | O |
| 9F08 | Application Version Number | O |
| 9F14 | Lower Consecutive Offline Limit | O |
| 9F23 | Upper Consecutive Offline Limit | O |
| 8E | Cardholder Verification Method List | O |
| 9F0D | Issuer Action Code - Default | O |
| 9F0E | Issuer Action Code - Denial | O |
| 9F0F | Issuer Action Code - Online | O |
| 9F42 | Application Currency Code | O |
| 9F44 | Application Currency Component | O |
| 9F4A | Static Data Authentication Tag List | O |

### Static Data Authentication Data File

| Tag | Value | Presence |
|-----|-------|----------|
| 8F | Certification Authority Public Key Index | M |
| 90 | Certified Issuer Public Key | M |
| 93 | Signed Application Data | M |
| 92 | Issuer Public Key Remainder | O |

## Application Interchange Profile (AIP)

Card indicates processing capabilities via AIP. Returned via Get Response after Get Processing Options APDU.

Response format: `Tag 80, L=var, AIP (2 bytes), AFL (n*4 bytes)`

### AIP Bit Definitions

| Byte | Bit | Meaning |
|------|-----|---------|
| 1 | 7 | SDA supported |
| 1 | 6 | DDA supported |
| 1 | 5 | Cardholder Verification supported |
| 2 | 4 | Terminal Risk Management |
| 2 | 3 | Issuer Authentication |
| 2 | 2-1 | RFU |
| 1 | 8-1 | RFU |

## Application File Locator (AFL)

Each AFL is a 4-byte pointer:

| Byte | Meaning |
|------|---------|
| 1 | SFI (Short File Identifier) |
| 2 | Record number of first record (r1) to be read |
| 3 | Record number of last record (r2) to be read |
| 4 | Number of consecutive records involved in SDA starting from r1 |

## VSDC (Visa Smart Debit/Credit)

### VEE - Visa Easy Entry

Quick, easy and cost-effective implementation of ICC programs. Provides infrastructure supporting future ICC products:

- Multiple applications
- Global interoperability
- Co-existence with non-Visa programs

VEE characteristics:

- Complies with ICC Specification Part 1
- Complies with ICC Specification Part 3 (Application Selection)
- Supports a card file with 1 record (Track 2 data, Track 1 cardholder name and discretionary data)
- Complies with the EMV data coding scheme
- Processes transactions using a message format identical to the current magnetic transaction
- No longer in use

### VSDC Card

Can be a native card (conventional chip operating system) or a Global Platform Java Card.

### Data Preparation before Personalization

- Issuer public key certificate, remainder, exponent
- Signed static application data
- Uniquely Derived Key (derived from PAN, protected by Key for card authentication)
- MAC Derived Key
- ENC Derived Key
- Offline PIN

### 3 Alternatives for VSDC

| Alternative | Cannot Do |
|-------------|-----------|
| Quick Start | Velocity checking, SDA, DDA, script processing, offline PIN, offline |
| Jump Start | Velocity checking, DDA, script processing, offline PIN, offline |
| Full VSDC | (Full capabilities) |

### Data Elements in VSDC

- MSI: Magnetic Stripe Image
- AuthC: Authorization Control
- SDA: Static Data Authentication
- DDA: Dynamic Data Authentication
- CAM/IAuth: Online Card / Issuer Authentication
- IS: Issuer Script for Post Issuance Update

### VSDC Templates

| # | Template | SDA | DDA | CVM | Terminal Risk Mgmt | Issuer Auth |
|---|----------|-----|-----|-----|-------------------|-------------|
| 1 | Magnetic Stripe Image | - | - | - | - | - |
| 2 | Authorization Control | - | - | - | - | - |
| 3 | Enhanced CVM (PIN) | - | - | Yes | - | - |
| 4 | SDA | Yes | - | - | - | - |
| 5 | Online Card and Issuer Auth (CAM) | - | - | - | - | Yes |
| 6 | SDA, Offline PIN and Authorization | Yes | - | Yes | Yes | - |
| 7 | SDA, Offline PIN and CAM | Yes | - | Yes | - | Yes |
| 8 | SDA, Offline PIN, CAM and Auth Control | Yes | - | Yes | Yes | Yes |
| 9 | SDA, CAM and Auth Control | Yes | - | - | Yes | Yes |
| 10 | Offline DDA | - | Yes | - | - | - |
| 11 | Post Issuance Update (IS) | - | - | - | - | Yes |
