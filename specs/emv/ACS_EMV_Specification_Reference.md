---
title: "ACS EMV Specification Reference"
publisher: "ACS (Advanced Card Systems)"
topic: "ACS EMV reader implementation: supported tags, terminal configuration, transaction processing"
---

# ACS EMV Specification Reference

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

## EMV Versions 1 & 2

Divided into 3 parts:

- Part 1: Electromechanical Characteristics, Logical Interface & Transmission Protocol
- Part 2: Data Elements & Commands
- Part 3: Transaction Processing

## EMV '96

### IC Card Specification

- Part 1: Electromechanical Characteristics, Logical Interface & Transmission Protocol
- Part 2: Data Elements & Commands
- Part 3: Application Selection
- Part 4: Security Aspects

### IC Card Terminal Specification

- Part 1: General Requirements
- Part 2: Software Architecture
- Part 3: Cardholder, Attendant and Acquirer Interface IC Card Terminal Specification

### IC Card Application Specification

## EMV 2000

- Book 1: Application Independent ICC to Terminal Interface Requirement
- Book 2: Security and Key Management
- Book 3: Application Specification
- Book 4: Cardholder, Attendant and Acquirer Interface Requirements

### Book 1: Application Independent ICC to Terminal Interface Requirement

- Part 1: Electromechanical characteristics, logical interfaces & transmission protocol equivalent to ISO-7816 parts 1, 2 and 3
- Part 2: File Commands and Application Selection

### Book 2: Security & Key Management

- Static & Dynamic Authentication
- PIN Encipherment & Verification
- Application Cryptogram & Issuer Authentication
- Secured Messaging
- CA PK Management Principles & Policies
- Terminal Security & Key Management Requirements

### Book 3: Application Specification

- Part 1: Data Elements & Commands
- Part 2: Debit and Credit Application Specification
  - Files for financial transaction interchange
  - Transaction flow
  - Generate AC coding
  - Functions used in transaction processing

### Book 4: Cardholder, Attendant & Acquirer Interface Requirements

- Part 1: General Requirements
  - Terminal types & capabilities
  - Functional requirements
  - Physical characteristics
  - Security requirements
- Part 2: Software Architecture
- Part 3: Cardholder, Attendant and Acquirer Interface

## EMV Specifications: Objectives

- Universal Acceptance of Chip Debit / Credit Card
- Ensure that payment functions are performed consistently & securely at the point of transaction
- Define minimum functionalities to support International interoperability

## EMV Concepts

Offline risk management decision taken by:
- Terminal (acquirer)
- Card (issuer)

3 possible outcomes:
- Offline approval of transaction
- Online approval of transaction
- Denial of transaction

Card decision made according to Risk Management Rules defined by the issuer.

EMV is a "toolbox." Each issuer is free to decide on the rules on:
- Security
- Risk management
- Implementation

Each acquirer is free to decide on his own risk management parameters.

### Offline Example

Risk Management Rules: Online if transaction > $40, or every 3 offline transactions.

1. Cardholder: "I want to make a $20 transaction - OK?"
2. Card: "Yes. This is the signature."

### Rejected Offline Example

Risk Management Rules: Online if transaction > $40, or every 3 offline transactions.

1. Cardholder: "I want to make a $30 offline transaction - OK?"
2. Card: "No. Please ask my issuer bank."
3. Terminal to Issuer: "Is a $30 online transaction OK?"
4. Issuer: "OK."
5. Terminal to Cardholder: "Your bank says OK..."
6. Card: "Here is your signature."

### Online Example

Risk Management Rules: Online if transaction > $40, or every 3 offline transactions.

1. Cardholder: "I want to make a $100 online transaction - OK?"
2. Card: "Yes. Please ask my issuer bank."
3. Terminal to Issuer: "Is a $100 online transaction OK?"
4. Issuer: "OK."
5. Terminal to Cardholder: "Your bank says OK."
6. Card: "Here is your signature."

## Transaction Types

### Offline Transaction

- Authorization Controls
- Cardholder Verification
- Offline Data Authentication
- TC generation

Flow: Store -> Acquirer -> VisaNet -> Issuer

Data sent: Transaction Certificate (TC), New Data

### Online Transaction

- Authorization Controls
- Cardholder Verification
- Offline Data Authentication
- ARQC generation (for online request)
- ARPC validation (for online response)
- TC generation (for clearing)

Data sent upstream: Authorization Request Cryptogram, New Data/Results of offline risk management
Data sent downstream: Authorization Response Cryptogram, New Data, Post-Issuance Updates
Data for clearing: Transaction Certificate, New Data

## EMV Specification Coverage

Specified by EMV:
- Data Authorization
- Data Collection
- Transaction Storage
- Risk Management
- Cryptography of transaction

Not specified by EMV:
- Communication Protocol
- Transaction Flow & Data Interface
- Interface & Data
- Personalization

## Terminal Coverage

EMV specifies:
- Transaction Sequence
- Interface
- Specific Functions

Europay, Mastercard or Visa Requirements:
- Acquirer Parameters
- Transaction Log
- Communication Protocol
- Parameters
- Authorization Format

## EMV Terminal Transaction Flow

1. Application Selection
2. Initiate Application
3. Read Application Data
4. Static / Dynamic Data Authentication
5. Processing Restriction
6. Cardholder Verification
7. Terminal Risk Management
8. Terminal Action Analysis
9. Decision: On / Offline?
   - Online -> Online Processing & Issuer Authentication
   - Offline -> Card Action Analysis
10. Script Processing
11. Completion

## Transaction Functional Blocks

- Application Selection
- Card Authentication
- Cardholder Identification
- Authorization / Acceptance of Transaction
- Script Processing

## Application Selection

The terminal identifies available applications on the card and selects one based on mutual support and priority:

1. Terminal asks: "What applications do you have?"
2. Card responds with list of supported applications
3. Terminal selects based on: mutual support, priority order, or cardholder choice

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
- Offline authorization reduces fraud and lower costs
- The issuer may establish default online / offline modes depending on the product or account

The offline default may trigger the online mode based on:
- Reaching a preset limit to the offline activity (time / amount limit)
- First time use
- Type of transaction (e.g., cashback)
- Conditions at the POS (e.g., PINpad failure)

### Usage Controls

The chip manages card use based on conditions at the point of transaction using parameters and the processing power of the chip.

- Geographic: Restrict to domestic / international
- Transaction: Restrict usage to local goods & services, ATM, goods & services for international transactions, etc.
- Inactive or expired accounts: Force online or decline transaction
- Ceiling value of cash or cashback transaction
- Maximum transaction amounts allowed
- Restricted usage based on merchant type or terminal type

### Authentication

The chip enables a set of risk management tools, which combat fraud involving cryptology & logical comparison between the transaction and card data, to verify the legitimacy of the card and the host.

- Offline data authentication to prevent fraudulent or altered data
- Online card authentication to detect counterfeited card
- Issuer authentication for dynamic data update
- Transaction certificate to provide information confirming that actual steps and processes are performed by the card, the terminal and the merchant during a given transaction

Risk management tools control fraud & provide information that ensure integrity of card transactions.

### Dynamic Data Update

Data inside the chip can be updated at the POS without reissuing the card, thus providing convenience to both the cardholder and issuer, and enhancing risk control.

- Blocking an application or the entire card
- Unblocking an application or the entire card
- Resetting the PIN-try counter
- Changing the upper consecutive offline limit
- Changing the lower consecutive offline limit

### Exception Handling

- **On-line inoperative**: The issuer can designate in the card a maximum number of offline transactions when the online processing is no longer operative.
- **PIN-try limit exceeded**: The issuer has the ability to allow more tries under certain circumstances.
- **Terminal fault**: Merchants can accept transactions using magnetic stripe.
- **Network fault**: The processor is allowed to edit the transaction.

This feature provides issuers with greater flexibility to customize payment services on the basis of their risk assessment.

### Multiple Function

- The chip can store information about multiple functions
- The chip can communicate with various devices to allow the selection of different applications at the point of transaction
- The magnetic stripe can provide access to other services (e.g., ATM)
- It is possible to use the chip for other applications (e.g., loyalty, electronic purse, membership card, etc.)

## Card Authentication Issues

- Problem of an international environment (e.g., problem of sharing secrets)
- Authenticating a Taiwanese EMV card, for instance, in a Japanese terminal
- No direct link established between the card issuer and the terminal application
- Public key cryptography as a solution to this problem

## Static/Dynamic Data Authentication

Public key cryptography (RSA) requires a public/private key pair to be generated by the payment scheme and the issuer.

- The owner of the private key is the only one who can sign the message
- The public key is known to everyone, and hence able to authenticate the author of the message

### Static Data Authentication (SDA)

**Key Distribution:**

| Entity | Private Key | Public Key |
|--------|-------------|------------|
| Payment Scheme | Ss(scheme) | Ps(scheme) - Distributed to acquirer, stored in terminal |
| Issuer | Si(issuer) - Used to create digital signature of card | Pi(issuer) - Certified with Ss |

**Step 1: Certification of Pi**

The payment organization acts as a certification authority. The payment organization's Ss is used to certify the issuer's Pi.

**Step 2: Personalization**

The issuer certifies the card. The issuer stores the result (SDA) in the card.

**Step 3: Authentication**

- The terminal verifies the Pi certificate to ensure issuer authenticity
- The terminal then verifies the data certificate to ensure card authenticity
- The proof of card authenticity is static

### Dynamic Data Authentication (DDA)

**Key Distribution:**

| Entity | Private Key | Public Key |
|--------|-------------|------------|
| Payment Scheme | Ss(scheme) | Ps(scheme) - Distributed to acquirer, stored in terminal |
| Issuer | Si(issuer) | Pi(issuer) - Certified with Ss |
| ICC (Card) | Sic(ICC) | Pic(ICC) - Certified with Si |

Process:
- Payment organization certifies the issuer
- The issuer certifies the card
- The card dynamically proves its authenticity to the terminal

### SDA vs DDA Comparison

**SDA stores:**
- A certificate for issuer authentication
- A digital signature for card authentication

**DDA stores:**
- A certificate for issuer authentication
- A certificate for card authentication
- Dynamic generation of signature for authentication

DDA requires RSA calculation which needs a smart card with a cryptographic co-processor. The time to produce a digital signature (1024 bits) is approximately 800 ms.

## Cardholder Verification

- The issuer defines a method and the conditions for identification
- The terminal executes according to the agreed methods and conditions
- Confirmation of holder identity (photo) & acceptance of the transaction (signature panel) occurs
- Offline PIN verification is done by comparing it with the PIN in the chip
- Encrypted online PIN verification is done by the host
- The PIN is optional and dependent on issuer market requirements, merchant segments and terminal types
- The chip stores and processes issuer instructions on which CVMs are to be used in different situations
- This process enhances security and improves issuer control

### Cardholder Verification Example

CVM List priority:
1. PIN Online if the transaction is cash
2. Otherwise, PIN offline if the transaction < $50
3. Otherwise, paper signature if the PIN offline is incorrect

### Offline Cardholder Identification

**Plain PIN:**
- Terminal sends: Verify PIN 1234
- Card checks: PIN 1234 = Card PIN?
- Card responds: PIN OK!

**Ciphered PIN:**
- Terminal ciphers: 1234 -> #$&@
- Terminal sends: Verify PIN "#$&@"
- Card deciphers: #$&@ -> 1234, checks against Card PIN
- Card responds: PIN OK!

## Transaction Authorization/Validation

- Acquirer Risk Management
- Terminal's Decision
- Card's Decision
- Issuer Risk Management

### Acquirer Risk Management

Terminal risk management is defined by the acquirer. It consists of:

- **Checking floor limit**: compare with the transaction amount
- **Random transaction selection**: to perform transaction online
- **Velocity checking**: after a number of consecutive offline transactions, the transaction should go online depending on consecutive limits, cumulative total, international limits, dual currency amount and limits

### Terminal Decision

Analyze the result of previous functions:
- Card authentication result
- Cardholder identification result
- Acquirer risk management result

Based on the result, a joint acquirer-issuer decision is made.

### Terminal Action Analysis

| Decision | Cryptogram Generated |
|----------|---------------------|
| Rejected (Terminal/Issuer Reject) | Application Authentication Cryptogram (AAC) |
| Approved Online (Terminal/Issuer Online approve) | Authorization Request Cryptogram (ARQC) |
| Approved Offline | Transaction Certificate (TC) |

### Card Action Analysis

The card performs its own risk management (not specified by EMV) and makes the final decision:

- Card can reject the transaction (overriding terminal's offline/online decision)
- Card can accept an ONLINE transaction
- Card can accept an OFFLINE transaction

### Issuer Risk Management

Performed by the Generate AC Command. Issuer decides its own rules.

Examples of possible rules:
- Counting total consecutive number of offline transactions
- Counting total consecutive amount of offline transactions
- Incorrect identification of cardholder
- Verification of previous transaction
- And more

Generate AC determines: Online, Offline, or Rejected. The specific rules are not specified by EMV.

## Script Processing Mechanism

Allows issuer to be in contact with their cards during online transactions. Independence of country and acquirer.

Capabilities:
- Change card parameters
- Blocking and unblocking of application
- Direct link between the card & the issuer

## EMV Card Application

EMV defines the framework. Europay, Mastercard or Visa requirements define:
- IAC
- AID
- Card Risk Management
- Cryptography
- Card personalisation

## EMV '96 Specifications Structure

### ICC Specifications for Payment Systems

- Part 1: Electromechanical Characteristics, Logical Interface and Transmission Protocols
- Part 2: Data Elements and Commands
- Part 3: Application Selection
- Part 4: Security Aspects

### ICC Terminal Specification for Payment Systems

- Part 1: General Requirements
- Part 2: Software Architecture
- Part 3: Cardholder, Attendant & Acquirer Interface

### ICC Application Specification for Payment Systems

## Card Specification

### Part 1 (Prerequisite: ISO-7816 1,2,3)

- Essentially the EMV implementation of ISO-7816 parts 1, 2, 3
- Defines Answer To Reset (ATR) characters
- Requires a warm reset if ATR is different
- Possible migration from proprietary/national system to co-exist with EMV without modification of existing systems (e.g., Taiwan FISC, Singapore CashCard)
- Allows the card to support either the T=0 or T=1 protocol
- Does not require Vpp

### Part 2 (Prerequisite: ISO-7816-4,6)

- Defines all data objects (more than 100)
- Data objects are in TLV format
- Can be a primitive data object (e.g., TLV) or a constructed data object (TL(TLV)..(TLV))
- Defines the range of the SFI (file name) to be used
- Defines the EMV command set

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

## Application Selection Process

1. Terminal cold reset card; if not an EMV card, warm reset
2. SELECT PSE DDF name = `1PAY.SYS.DDF01`
3. Read FCI using Get Response
4. Read DIR EF SFI using READ RECORD
5. Read supported applications using READ RECORD & match supported applications
6. Select the highest priority application supported by the terminal using the SELECT command on the ADF

## Data Elements for Financial Transaction

ICC data objects are stored in:
- Fixed sized records
- Variable size records

All objects are in TLV format.

**Primitive data object:** Tag (1 or 2 bytes) | Length (1 byte) | Value

**Constructed data object:** TL (TLV)(TLV) ... (TLV)

The value field of a constructed object (TLV)(TLV) ... (TLV) is called a template.

### Tag Structure

- Primitive object tag: 0x, 4x, 5x, 8x, 9x, Cx, Dx
- Constructed object tag: 2x, 3x, 6x, 7x, Ax, Bx, Ex, Fx
- 2-byte tag: odd F (e.g., 7Fxx, 9Fxx)
- Tag is always within the range of 1F to 7F

### Examples of Data Objects

| Tag | Length | Value |
|-----|--------|-------|
| 5F24 | | Application Expiry Date |
| 5A | | Application Primary Account Number |
| 8C | Variable | Card Risk Management Data Object List 1 |
| 8D | Variable | Card Risk Management Data Object List 2 |

The above are mandatory data objects.

### Static Data Authentication Objects

| Tag | Length | Value |
|-----|--------|-------|
| 8F | | Certification Authority Public Key Index |
| 90 | 40-128 | Issuer Public Key Certificate |
| 93 | 40-128 | Signed Application Data |
| 92 | 1-34 | Issuer Public Key (Remainder) |
| 9F32 | 1-32 | Issuer Public Key (Exponent) |

## Record Data Object

- Record in SFI 1-10 must be in BER-TLV
- SFI 1 to 10 is governed by the EMV specification
- SFI 11 to 20 is proprietary data of payment systems
- SFI 21 to 30 is proprietary data of the issuer
- The tag of a record data object is 70, indicating that it is a constructed data object
- The Application File Locator (AFL) indicates files & records used for transaction processing

### Data Object Existence

| Code | Meaning |
|------|---------|
| M | Mandatory, must be present to allow terminal transaction processing |
| R | Required, terminal should not terminate transaction if not received |
| C | Conditional, necessary under certain conditions |
| O | Optional, necessary under certain conditions |

R and C are defined by Visa in the VSDC Requirements for Common Personalization document.

## IC Card Structure

| Abbreviation | Full Name | Description |
|-------------|-----------|-------------|
| MF | Master File | Equivalent to root directory |
| DF | Dedicated File | Equivalent to sub-directory |
| EF | Elementary File | Equivalent to a data file; also called AEF or Application EF |
| DIR File | Directory File | EF containing a list of applications supported by the card |
| DDF | Directory Definition File | |
| ADF | Application Definition File | Contains a list of AEFs for this application |

## EMV Card Organization

```
MF (3F00)
 +-- DDF (1PAY.SYS.DDF01)
      |-- FCI of PSE
      |-- DIR EF (SFI)
      |     +-- FCI of DIR EF
      |
      +-- VSDC ADF (A000000003000)
      |    |-- Cardholder Data EF,01
      |    |-- Application Data EF,02
      |    |-- Authentication Data EF,03
      |    +-- etc.
      |
      +-- EPURSE ADF (ADF_NAME)
```

PSE is usually also the MF.

## DIR EF

An EF residing inside a DDF. SFI must be between 1 to 10, where value is in DDF FCI. Used in the Application Selection process. Each entry is a record of the Application Template (tag 61). An Application Template is a constructed object.

| Tag | Length | Value | Presence |
|-----|--------|-------|----------|
| 4F | 5-16 | ADF name (AID) | Mandatory |
| 50 | 1-16 | Application Label | Mandatory |
| 9F12 | 1-16 | Application Preferred Name | Optional |
| 87 | 1 | Application Priority | Optional |

### DIR EF Content Structure

```
70h (template proprietary to this application)
 +-- 61h (application template)
      |-- 4Fh: AID of Application, 5 to 16 bytes (M)
      |         e.g. A0000000031010 01 = Visa Credit
      |              A0000000031010 02 = Visa Debit
      |-- 50h: Application Label, up to 16 bytes (M)
      |-- 9F12h: Application Preferred Name, up to 16 bytes (O)
      |-- 87h: Application Priority Indicator, 1 byte (O)
      +-- 73h: Directory Discretionary Template
           +-- CEh: EFID of application's DF, 2 bytes (O)
```

## DDF (Directory Definition File)

- Implemented as a DF inside the card
- Mandatory to have the `1PAY.SYS.DDF01` DDF (the Payment System Environment / PSE)
- Get Response after Select DDF returns the FCI template
- A template is a constructed data object
- One implementation of FCI uses a transparent EF inside the DF to store the Get Response content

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

### Other DDF FCI

| Tag | Value | Presence |
|-----|-------|----------|
| 6F | FCI Template | Mandatory |
| 84 | DF Name | Mandatory |
| A5 | FCI Proprietary Template | Mandatory |
| 88 | SFI of DIR EF | Mandatory |
| BF0C | FCI Issuer Discretionary Data | Optional |

## ADF (Application Definition File)

- Implemented as a DF inside the card
- Can have many ADFs, with one ADF per application (e.g., Credit Card, Electronic Purse, etc.)
- Each ADF entry can be found in the DIR EF of the `1PAY.SYS.DDF01`

The Application Priority byte indicates:
- Application selected without holder's confirmation
- Application selected with holder's confirmation
- The priority of the selection from 1 (highest) to 15 or none
- Catered for RFU (reserved for future use)

### ADF FCI

| Tag | Value | Presence |
|-----|-------|----------|
| 6F | FCI Template | Mandatory |
| 84 | DF Name | Mandatory |
| A5 | FCI Proprietary Template | Mandatory |
| 87 | Application Priority Indicator | Mandatory |
| 9F38 | Processing Options Data Object List | Optional |
| BF0C | FCI Issuer Discretionary Data | Optional |

## Files for Financial Transaction Interchange

EMV specifications only define:
- The structure
- The commands to access files
- Data objects

The issuer will map the appropriate data objects to files (SFI 1-10) according to their needs, BUT in compliance with the rules:
- Linear FREE READ, but may be a conditional UPDATE
- Each record is limited to 254 bytes, including tag & length
- Each record is a constructed data object, tag 70

AFL defines the file & record required for application processing, a response from Get Processing Options.

## Data Files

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

## VEE - Visa Easy Entry

Quick, easy and cost-effective implementation of ICC programs. Infrastructure supporting future ICC products.

Features:
- Multiple applications
- Global interoperability
- Co-existence with non-Visa programs
- Avoidance of confusion

Technical details:
- Complies with ICC Specification Part 1
- Complies with ICC Specification Part 3 - Application Selection
- Supports a card file with 1 record (Track 2 data, Track 1 - Cardholder name and track 1 discretionary data)
- Complies with the EMV data coding scheme
- Processes transactions using a message format identical to the current magnetic transaction
- No longer in use

## VSDC Card

- Can be a native card (conventional chip operating system powered type of card)
- Can also be a Global Platform Java Card

### Data Preparation before Personalization

- Issuer public key certificate, remainder, exponent
- Signed static application data
- Uniquely Derived Key (derived from PAN and protected by Key for card authentication)
- MAC Derived Key
- ENC Derived Key
- Offline PIN

### 3 Alternatives for VSDC

1. **Quick Start** data elements in VSDC
2. **Jump Start** data elements in VSDC
3. **Full** data elements in VSDC

**What QuickStart Cannot Do:**
- Velocity Checking
- Static Data Authentication
- Dynamic Data Authentication
- Script Processing
- Offline PIN
- Offline

**What Jump Start Cannot Do:**
- Velocity Checking
- Dynamic Data Authentication
- Script Processing
- Offline PIN
- Offline

### Data Elements in VSDC

- Magnetic Stripe Image (MSI)
- Authorization Control (AuthC)
- Static Data Authentication (SDA)
- Dynamic Data Authentication (DDA)
- Online Card / Issuer Authentication (CAM / IAuth)
- Issuer Script for Post Issuance Update (IS)

### Possible VSDC Templates

| # | Template |
|---|----------|
| 1 | Magnetic Stripe Image |
| 2 | Authorization Control |
| 3 | Enhanced Cardholder Verification Method (PIN) |
| 4 | Offline Static Data Authentication (SDA) |
| 5 | Online Card and Issuer Authentication (CAM) |
| 6 | SDA, Offline PIN, and Authorization Controls |
| 7 | SDA, Offline PIN and CAM |
| 8 | SDA, Offline PIN, CAM, and Authorization Controls |
| 9 | SDA, CAM, and Authorization Controls |
| 10 | Offline Dynamic Data Authentication (DDA) |
| 11 | Post Issuance Updates (Issuer Script - IS) |

## Application Interchange Profile (AIP)

Card indicates processing capabilities. Returns via Get Response after Get Processing Options APDU.

Returned data format: Tag 80, L=var, AIP (2 bytes), AFL (n*4 bytes)

### AIP Bit Definitions

| Byte | Bit | Meaning |
|------|-----|---------|
| 1 | 8-1 | RFU |
| 2 | 4 | Terminal Risk Management |
| 2 | 3 | Issuer Authentication |
| 2 | 2-1 | RFU |

### VSDC Template & AIP Mapping

| Template | SDA | DDA | Cardholder Verification | Terminal Risk Management | Issuer Authentication |
|----------|-----|-----|------------------------|-------------------------|----------------------|
| 1. MSI | 0 | 0 | 0 | 0 | 0 |
| 2. Authorization Control | 0 | 0 | 0 | 0 | 0 |
| 3. Enhanced CVM (PIN) | 0 | 0 | 0 | 0 | 0 |
| 4. SDA | 1 | 0 | 0 | 0 | 0 |
| 5. Online Card & Issuer Auth (CAM) | 0 | 0 | 0 | 0 | 1 |
| 6. SDA, Offline PIN & Authorization | 1 | 0 | 0 | 0 | 0 |
| 7. SDA, Offline & CAM | 1 | 0 | 0 | 0 | 1 |
| 8. SDA, Offline, CAM & Auth Control | 1 | 0 | 0 | 0 | 1 |
| 9. SDA, CAM & Auth Control | 1 | 0 | 0 | 0 | 1 |
| 10. DDA | 0 | 1 | 0 | 0 | 0 |
| 11. Post Issuance Update (IS) | 0 | 0 | 0 | 0 | 0 |

## Application File Locator (AFL)

Each AFL is a 4-byte pointer:

| Byte | Meaning |
|------|---------|
| 1st | SFI |
| 2nd | Record number of first record (r1) to be read |
| 3rd | Record number of last record (r2) to be read |
| 4th | Number of consecutive records involved in the SDA starting from r1 |
