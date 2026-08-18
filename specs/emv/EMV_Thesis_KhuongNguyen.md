---
title: "EMV Thesis — Khuong An Nguyen"
authors: "Khuong An Nguyen"
topic: "EMV implementation thesis: protocol analysis, Java Card implementation, testing methodology"
---

# EMV Implementation Thesis

**Student**: Khuong An Nguyen
**Supervisor**: Professor Chris Mitchell
**Year**: 2009-2010
**Institution**: Royal Holloway, University of London

## 1. Introduction

### 1.1 Electronic payment

Electronic payment is now widely used across the globe as a new means of replacing old cash payment. Not only does electronic payment offer better security protection for transactions, but it also introduces a new concept of a payment system which allows merchants to personalise the financial environment. However, along with the introduction of an electronic payment system, criminals have adapted themselves to exploit the weaknesses of those systems. Information in magnetic stripe cards has been easily duplicated, cards forged without much effort. Thus, a new level of security for electronic payment was demanded which brought to attention the invention of the EMV standard. EMV has been implemented to enhance stronger protection for electronic payment transactions, introducing new combinations of hardware protection, as well as a sophisticated software mechanism to guarantee tamper-free resistance for credit and debit cards.

### 1.2 Scope of project

This project was designed to study the technologies inside EMV, and learn how EMV is implemented in real life. The project is concluded by the creation of the software reader which is capable of accessing and analysing information obtained from an actual EMV card.

### 1.3 Contents of report

- **Chapter 1: Introduction** - Motivation and chapter outline.
- **Chapter 2: Definitions and abbreviations** - Technical terms and abbreviations.
- **Chapter 3: Project overview** - Nature, components, objectives of the project.
- **Chapter 4: Background** - Smart card, EMV standard, Chip and PIN, file system structure, payment transaction, protection mechanisms.
- **Chapter 5: Command analysis** - APDU commands for terminal-ICC communication.
- **Chapter 6: EMV communication protocol construction** - Protocol to select payment application.
- **Chapter 7: High level design** - System functionalities, architecture, sequence diagrams, UI.
- **Chapter 8: Detailed design** - Low level Java pseudo code for each class.
- **Chapter 9: Software testing** - Black box, white box, integration, and system testing.
- **Chapter 10: Experimental results** - Survey results from real EMV cards (NatWest, HSBC, Abbey, Barclays, Thai, Vietnamese).
- **Chapter 11: Conclusion and future work** - Self-evaluation, difficulties, future plans.

## 2. Definitions and Abbreviations

### 2.1 Definitions

| Term | Definition |
|------|-----------|
| Byte | Unit of data information; one byte contains exactly eight bits |
| Command | A message sent from terminal to ICC and from ICC back to terminal |
| Compromise | When a system can no longer be trusted as the security system does not work properly |
| Certification Authority | A trusted third party who binds a user's identity to a public key by issuing a digital certification |
| Digital signature | Asymmetric cryptography application allowing receivers to check integrity of the message |
| Issuing bank | The bank which issues a credit/debit card to provide services to customers |
| Magnetic stripe | The black line at the back of a credit/debit card; encrypted information stored within three tracks |
| Padding | Adding bits at the end of data to increase length to expected length |
| PIN pad | Device allowing customer to enter their PIN physically (ten digit buttons plus ENTER, CLEAR, CANCEL) |
| Plaintext | A normal unencrypted text in ASCII format |
| Payment transaction | Process when money is debited from customer account and credited to merchant account, with security checks |
| RSA | Rivest-Shamir-Adleman cryptosystem involving a pair of public key and private key |
| Tag | An identification in hexadecimal form to represent a particular data object in smart card |
| Terminal | Combination of reader device and software reader to process exchanged information |
| Track 2 | The second flow of information on magnetic stripe card |
| Unattended terminal | Electronic merchant terminal which works through cardholder without card issuer representative |

### 2.2 Abbreviations

| Abbreviation | Full Form |
|-------------|-----------|
| ADF | Application Definition File |
| AEF | Application Elementary File |
| AFL | Application File Locator |
| AID | Application Identifier |
| AIP | Application Interchange Profile |
| APDU | Application Protocol Data Unit |
| ATR | Answer to Reset, a sequence returned when ICC is reset |
| CAM | Card Authentication Methods |
| CDA | Combined DDA/Application Cryptogram Generation |
| CVM | Cardholder Verification Methods |
| C-APDU | Command Application Protocol Data Unit (sent by Terminal to smart card) |
| DDA | Dynamic Data Authentication |
| DF | Dedicated File |
| EF | Elementary File |
| FCI | File Control Information |
| ICC | Integrated Circuit Card (smart card) |
| ISO | International Organisation for Standardisation |
| MF | Master File (special DF at top of EMV tree) |
| PCI | Payment Card Industry |
| PDOL | Processing Options Data Object List |
| POS | Point of Service (ATM, Cashpoint) |
| PIN | Personal Identification Number (four-digit number identifying cardholder) |
| PSE | Payment System Environment (folder grouping all payment applications) |
| R-APDU | Response Application Protocol Data Unit (returned by smart card in response to C-APDU) |
| RFU | Reserved for Future Use |
| SDA | Static Data Authentication |
| SFI | Short File Identifier |
| SW1 | Status Byte 1 (part of R-APDU showing status of C-APDU) |
| SW2 | Status Byte 2 (part of R-APDU showing status of C-APDU) |
| TLV | Tag Length Value |

## 3. Project Overview

### 3.1 Project nature

This project is the combination of hardware and software aspects. Since the hardware involved is pre-made, all discussions focus on how to make it function and combine it with the software system. Because of the nature of a theoretical analysis project, there are many discussions on how to analyse data obtained from a smart card and how to construct communication commands.

### 3.2 Project components

Three main parties:
1. **Software system** - Uses PC/SC framework, written in Java with JACCAL API
2. **Smart card reader** - Gemplus manufactured by Gemalto (any PC/SC compliant reader works)
3. **EMV Credit/Debit card** - The object possessing information that the software reader obtains and analyses

Supporting hardware: MSR206 magnetic stripe reader for comparing Track 2 information.

### 3.3 Project objectives

1. Understanding how merchant terminal communicates with ICC
2. A protocol of communication between EMV card and software system
3. Overview of CAMs and CVMs including descriptions, functionalities and their roles
4. Analysis of information retrieved from EMV Chip and PIN card
5. Process of plaintext offline PIN verification
6. Development of software implementing the above theories

### 3.4 Project development plan

Waterfall model with six stages:
1. Requirements analysis
2. Research
3. Modelling
4. Coding
5. Testing
6. Documenting

## 4. Background

### 4.1 EMV (Chip and PIN) Introduction

#### 4.1.1 Smart card introduction

Smart card is a plastic card (credit card sized or SIM card sized) also known as Chip card or ICC. Major security advantage over magnetic stripe: microprocessor protects sensitive information, internal structure is not public, and cryptographic functions (RSA, DES, Triple-DES) are supported.

Smart card lifecycle: Manufacturing -> Issuing (bank implements policy, PIN, certificates) -> Personalising (initialised with personal information)

Two types:
- **Contact card** - Must be inserted into reader; communication via eight contact points; power supplied by reader
- **Contactless card** - No reader required; communication through antenna; power from internal battery

ICC contact surface pins: Power, Reset, Check, Ground, Optional, I/O, Optional.

#### 4.1.2 EMV (Chip and PIN) introduction

ISO 7816 defines properties and physical appearance of every smart card. ISO 7816-4 specifies smart card organisation and six basic commands. EMV (Europay, MasterCard & VISA) is based on ISO 7816 and defines the logical and physical interface between merchant terminal and payment smartcard with enhanced security protections.

In the UK, EMV implementation is known as "Chip and PIN":
- **Chip** = microprocessor inside smart card (stores/protects information, proves card authenticity)
- **PIN** = four-digit number known only by cardholder (proves cardholder genuineness)

Benefits of Chip and PIN:
- Eliminates need for customer signature at POS
- Flexible electronic payment environment (issuers can write own applications)
- Decreases transaction processing time (authentication can be online or offline)

### 4.2 File system structure overview

#### 4.2.1 General smart card file system (ISO 7816-4)

Two file types forming a tree structure:
- **DF (Dedicated File)** - Like a folder; stores EFs and sub-DFs; accessed by FID (2 bytes) or AID (16 bytes)
- **EF (Elementary File)** - Stores card application information; cannot contain DFs
  - Internal EFs: used exclusively by ICC (cryptographic functions, PIN)
  - Working EFs: accessible by terminal; accessed by FID or SFI (5 bits, 1-30)

#### 4.2.2 EMV file system overview

Three EMV file types (adapted from ISO 7816-4):
- **ADF** (Application Definition File) - adapted from DF; contains AEFs but not DDFs; unique AID as index
- **DDF** (Directory Definition File) - adapted from DF; contains ADFs and other DDFs; unique AID as index
- **AEF** (Application Elementary File) - adapted from EF; accessed by SFI

Each ADF/DDF has an AFL (Application File Locator) as table of contents.

All EMV applications stored in one DDF folder: PSE with AID `1PAY.SYS.DDF01`.

### 4.3 EMV payment transaction

Terminal initiates transaction by sending special instructions (business environment, terminal restrictions) to ICC. Two modes:
- **Standard** - Terminal does not specify instructions; ICC sets up default transaction
- **Personalised** - Terminal sends PDOL (Processing Options Data Object List) with language, restrictions, etc.

PDOL structure:
- PDOL tag: `9F 38`
- Terminal type: `9F 35`
- Terminal capabilities: `9F 33`
- Terminal country code: `9F 1A`
- Merchant category code: `9F 15`
- Data field tag: `83`

### 4.4 Payment transaction protection mechanisms

Two protection mechanisms:
- **CAM (Card Authentication Methods)** - Proves presented card is authentic
- **CVM (Cardholder Verification Methods)** - Proves customer is genuine cardholder

#### 4.4.1 Card Authentication Methods

Two types: offline CAM and online CAM.

Offline CAM types (both based on digital signature):
- **SDA (Static Data Authentication)** - Only terminal performs cryptographic operations
- **DDA (Dynamic Data Authentication)** - Both terminal and ICC perform cryptographic operations

SDA data elements on ICC:
- Issuer Public Key Certificate (tag `90`)
- Certification Authority Public Key Index (tag `8F`)
- Issuer Public Key Exponent (tag `9F32`)
- Issuer Public Key Remainder (tag `92`)
- Signed Static Application Data (tag `93`)

DDA additional data elements:
- ICC Public Key Certificate (tag `9F46`)
- ICC Public Key Exponent (tag `9F47`)
- ICC Public Key Remainder (tag `9F48`)

#### 4.4.2 Cardholder Verification Methods

Eight CVM types:
1. No CVM required
2. Online Enciphered PIN verification
3. Enciphered offline PIN verification (RSA encrypted)
4. Plaintext offline PIN verification (sent clear to ICC)
5. Signature verification
6. Plaintext offline PIN + signature
7. Enciphered offline PIN + signature
8. Fail CVM processing

CVM list (tag `8E`) format:
- X (4 bytes): currency number set by Issuer
- Y (4 bytes): currency number set by Issuer
- Two-byte cardholder verification rules

First byte of CVM rule (6 rightmost bits):

| Bits b6-b1 | Method |
|------------|--------|
| 000000 | Fail CVM processing |
| 000001 | Plaintext PIN verification |
| 000010 | Enciphered online PIN verification |
| 000011 | Plaintext PIN + Signature |
| 000100 | Enciphered offline PIN verification |
| 000101 | Enciphered PIN + Signature |
| 011110 | Signature verification |
| 011111 | No CVM needed |

- Bit b8: RFU
- Bit b7: 0 = terminate if CVM fails; 1 = try next CVM

Second byte (condition codes):
- `00`: Always applied
- `01`: For cash/cash-back transactions
- `02`: For transactions without cash/cash-back
- `03`: Always if terminal supports this CVM
- `04`: Customer purchases with cash
- `05`: Transaction with cash-back

#### 4.4.3 Plaintext offline PIN verification

Most cost-effective verification method. PIN transferred openly from customer input to ICC without encryption. Advantage: network fluency and terminal cost saving. Drawback: lack of security (should only be used at unattended terminals like ATMs).

**Verification procedure:**
1. Customer enters 4-digit PIN via PIN pad
2. PIN sent unencrypted to ICC
3. ICC compares with reference PIN in internal memory
4. If correct: transaction proceeds
5. If incorrect: PIN Try Counter decreased by 1; if counter reaches zero, card is blocked

**Step-by-step process:**
1. Check bit 5 of first byte of AIP (if not zero, ICC supports CVM)
2. Check CVM list exists (tag `8E`)
3. Check second byte of cardholder verification rule (conditions met)
4. Check 6 rightmost bits of first byte = `000001` (plaintext offline PIN supported)
5. GET DATA command to retrieve PIN Try Counter (tag `9F 17`)
6. If SW = `90 00` and counter > 0, prompt for PIN
7. Encode PIN in PIN block format
8. Send VERIFY command to ICC
9. ICC responds: `90 00` = match; `63 Cx` = wrong (x = remaining tries); `69 83` = card blocked

**PIN block format:**

```
C  N  P  P  P  P  P/F  P/F  P/F  P/F  P/F  P/F  P/F  P/F  F  F
```

- C (Control): `0010` (2h)
- N (PIN length): `0100` to `1100` (4 to C hex)
- P (PIN digit): `0000` to `1001` (0-9)
- F (Filler): `1111` (Fh)
- PIN length: 4 to 12 digits

## 5. Command Analysis

### 5.1 Application Protocol Data Unit

#### 5.1.1 Command APDU (C-APDU)

Message sent by terminal to ICC. Structure:

| Header (4 bytes) | Body (variable) |
|---|---|
| CLA, INS, P1, P2 | Lc, Data field, Le |

- **CLA**: Command class
- **INS**: Command instruction
- **P1**: First parameter
- **P2**: Second parameter (usually instruction)
- **Lc** (1 or 3 bytes): Length of Data field
- **Data field**: String sent to ICC
- **Le** (0, 1, 2, or 3 bytes): Maximum response length expected

#### 5.1.2 Response APDU (R-APDU)

Reply from ICC to terminal. Structure:

| Body (Lr <= Le) | Trailer (2 bytes) |
|---|---|
| Data field | SW1, SW2 |

- **Data field**: String returned by ICC
- **SW1, SW2** (Status Word): Result of C-APDU command
  - `90 00` = successful
  - `6A 82` = unknown parameters

### 5.2 EMV commands

Sixteen ISO 7816-4 commands defined for EMV interaction. This project uses four ISO 7816-4 commands (overridden under EMV spec) plus one EMV-specific command:

#### 5.2.1 SELECT command

Performs application selection. ICC responds with FCI.

Example: Select PSE (`1PAY.SYS.DDF01`):

```
Header: CLA=00, INS=A4, P1=04 (select by name), P2=00 (first record)
Body:   Lc=0E, Data=31 50 41 59 2E 53 59 53 2E 44 44 46 30 31

Full C-APDU: 00 A4 04 00 0E 31 50 41 59 2E 53 59 53 2E 44 44 46 30 31
```

#### 5.2.2 READ RECORD command

Reads contents inside an application. Requires SELECT first.

```
CLA=00, INS=B2, P1=Record number, P2=SFI+mode, Lc=empty, Data=empty, Le=00
```

P2 structure (8 bits): bits b8-b4 = 5 rightmost bits of SFI; bits b3-b1 = mode:
- `100` = Read record P1
- `101` = Read all from P1 to end
- `110` = Read all from end to P1

Example (SFI=08h, read record 1): `00 B2 01 0C 00`

#### 5.2.3 GET DATA command

Obtains primitive data objects controlled by ICC (frequently updated, different from static records).

Example (PIN Try Counter):
```
CLA=80, INS=CA, P1 P2=9F 17 (PIN Try Counter), Le=00

C-APDU: 80 CA 9F 17 00
```

#### 5.2.4 VERIFY command

Initiates comparison of terminal-sent data with ICC reference data.

```
CLA=00, INS=20, P1=00, P2=data type, Lc=length, Data=data for comparison, Le=empty
```

#### 5.2.5 GET PROCESSING OPTIONS command

Initialises EMV transaction with ICC.

```
CLA=80, INS=A8, P1=00 (RFU), P2=00 (RFU), Lc=02, Data=83 00 (empty PDOL), Le=empty

C-APDU: 80 A8 00 00 02 83 00
```

### 5.3 Response command analysis

#### 5.3.1 Payment application R-APDU analysis

Example from NatWest MasterCard:
```
70 1A 61 18 4F 07 A0 00 00 00 04 10 10 50 0A 4D 41 53 54 45 52 43 41 52 44 87 01 01
```

Parsing:
- Tag `4F` (AID): length 07, value `A0 00 00 00 04 10 10`
- Tag `50` (Application label): length 0A (10 bytes), value `4D 41 53 54 45 52 43 41 52 44` = "MASTERCARD"
- Tag `87` (Application priority): length 01, value `01` (highest priority)

#### 5.3.2 GET PROCESSING OPTIONS R-APDU analysis

Response structure: `Tag 80 || Length || AIP (2 bytes) || AFL (n*4 bytes)`

AIP first byte bit analysis:
- Bit 7: SDA supported (1) or not (0)
- Bit 6: DDA supported (1) or not (0)
- Bit 5: CVM supported (1) or not (0)
- Bit 2: Combined DDA/cryptogram generation supported (1) or not (0)

AFL 4-byte groups:
- Byte 1: SFI
- Byte 2: First record number
- Byte 3: Last record number
- Byte 4: Number of records with offline data authentication

Example from NatWest MasterCard:
```
80 0A 5C 00 08 01 01 00 10 01 04 01
       AIP    AFL1          AFL2
```

AIP `5C` = `01011100`:
- Bit 7=1: SDA supported
- Bit 6=0: DDA not supported
- Bit 5=1: CVM supported
- Bit 2=0: Combined DDA not supported

AFL1 `08 01 01 00`: SFI=00001, records 1-1, no offline auth
AFL2 `10 01 04 01`: SFI=00010, records 1-4, first record has offline auth

#### 5.3.3 Cardholder verification R-APDU analysis

Example CVR list: `42 01 41 03 1E 03 02 03 1F 03`

Each CVR is 2 bytes (method + condition):
1. `42 01`: `01000010` -> `000010` = Enciphered online PIN; condition `01` = unattended cash
2. `41 03`: `01000001` -> `000001` = Plaintext offline PIN; condition `03` = if terminal supports
3. `1E 03`: `00011110` -> `011110` = Signature verification; condition `03` = if terminal supports

#### 5.3.4 Personalised information R-APDU analysis

Example:
```
70 36 5F 20 0E 4E 47 55 59 45 4E 2F 4B 48 55 4F 4E 47 20
57 13 54 54 ** ** ** ** 36 94 D1 00 22 01 15 79 20 09 01 89 1F ...
```

- Tag `5F 20` (Name on card): length 0E (14 bytes), ASCII = "NGUYEN/KHUONG"
- Tag `57` (Track 2 equivalent): Contains 16-digit card number, delimiter `D`, expiry date

## 6. EMV Communication Protocol Construction

### 6.1 Approach

Terminal uses exhaustive search starting with PSE (`1PAY.SYS.DDF01`) as it exists on most EMV cards.

### 6.2 Protocol algorithm

After ICC reset, terminal is at EMV Root Master File. Algorithm steps:

**Step 1: PSE confirmation and preparation**
```
SELECT PSE: 00 A4 04 00 0E 31 50 41 59 2E 53 59 53 2E 44 44 46 30 31
```
ICC replies `90 00` confirming PSE exists, providing SFI.

**Step 2: READ record inside**
```
READ RECORD: 00 B2 01 0C 00
```
ICC returns actual size (e.g., `6C 03`). Then read with correct size:
```
00 B2 01 0C 03
```
Repeat until `6A 83` (Record not found).

**Step 3: ADF process** - SELECT new ADF with its AID (recurse to Step 1)

**Step 4: DDF process** - SELECT new DDF with its SFI (recurse to Step 1)

This is a **Depth First Search (DFS)** algorithm - most efficient for traversing the EMV file system tree.

```java
Depth_First_Search_EMV(root MasterFile, integer index) {
    SELECT(root, index);
    READ_RECORD(root);
    while (Status_Word != '6A 83') {
        Save_Record(record);
        if (record == ADF)
            Depth_First_Search_EMV(record, AID);
        else if (record == DDF)
            Depth_First_Search_EMV(record, SFI);
    }
}
```

## 7. High Level Design

### 7.1 System functionalities

1. Smart card recognition
2. Payment application finding
3. CAM and CVM survey
4. Plaintext offline PIN verification application
5. Personalised information collecting
6. Report generation

### 7.2 General system architecture

```
Smart card reader <-> Computer running Windows OS
                         |
                     PC/SC framework
                         |
                     Smart card resource manager
                         |
                     Java API (JACCAL)
                         |
                     Software system
```

### 7.3 Hardware architecture

Smart card reader uses USB connector. ICC contact surface has: Power, Reset, Check, Ground, Optional, I/O, Optional. Half-duplex communication at I/O point.

### 7.4 Software system architecture

Flow: Card input -> Payment application -> Transaction initialisation -> Security protection -> Card authentication / Cardholder verification / Offline PIN verification -> Personalised information -> Report generation

### 7.5 Sequence diagram

Session lifecycle from EMV card insertion to completion.

### 7.6 User Interface

Six main interfaces:
1. **Card input** - Insert Card button, ATR display, card vendor tracing
2. **Payment application** - Locate, List all, Initiate transaction
3. **Card authentication** - Analyse button, SDA/DDA/cDDA data elements
4. **Cardholder verification** - Analyse button, method status and conditions
5. **Personalised information** - Get personalised data button
6. **Offline PIN verification** - ATM-style keypad (0-9, ENTER, CLEAR, CANCEL)

## 8. Detailed Design

### 8.1 Java programming

Software system utilises JACCAL Java APIs for PC/SC smart card communication.

### 8.2 Classes specification

#### 8.2.1 Card input class

```java
public class CardInput {
    public void createNewSession() {
        f = SessionFactory.getInstance();
        se = f.createSessions();
    }

    public ATR resetSmartcard() {
        for (int i = 0; i < se.length; i++) {
            Atr atr = se[i].open();
            atrValue = atr.toString();
        }
        return atrValue;
    }

    public void processATR(String atr) {
        // Looks up ATR sequence in smartcard_list.txt
        // to trace back card vendor
    }

    public void prepareConnection() {
        // Prepare connection between software and ICC
    }
}
```

#### 8.2.2 Payment application class

```java
public class PaymentApplication {
    public void locatePaymentApplication() {
        capdu = new ApduCmd("00 A4 04 00 0E 31 50 41 59 2E 53 59 53 2E 44 44 46 30 31");
        rapdu = se[0].execute(capdu);
        // If successful, read PSE content
        capdu = new ApduCmd("00 B2 01 0C 00");
        rapdu = se[0].execute(capdu);
        String size = NumUtil.hex2String(rapdu.getStatusWord().getSw2());
        capdu = new ApduCmd("00 B2 01 0C" + size);
        rapdu = se[0].execute(capdu);
        processApplication(rapdu.toString());
    }

    public int countNumberPaymentApplication() { /* ... */ }
    public paymentApplication[] listAllPaymentApplication() { /* ... */ }
}
```

#### 8.2.3 Transaction initialisation class

```java
public class TransactionInitialisation {
    public void selectPaymentApplication() {
        // Select application with highest priority
        capdu = new ApduCmd("00 A4 04 00 07" + AID);
        rapdu = se[0].execute(capdu);
        capdu = new ApduCmd("80 A8 00 00 02 83 00");
        rapdu = se[0].execute(capdu);
    }

    public boolean initiateTransaction() {
        if (rapdu.statusWord.isSuccess())
            transaction = true;
        else
            transaction = false;
        return transaction;
    }

    public void prepareTerminalAndICC() { /* ... */ }
}
```

#### 8.2.4 Security protection class

```java
public class SecurityProtection {
    public void checkSecurityStatus() {
        // Gather security information, check CVM list and AIP
    }
    public authenticationData extractAuthentication() { /* ... */ }
    public verificationData extractVerification() { /* ... */ }
}
```

#### 8.2.5 Card authentication class

```java
public class CardAuthentication {
    public void authenticationStatus() {
        int decimal = hexToDec(AIP);
        st = Integer.toBinaryString(decimal);
        while (st.length() < 8) st = "0" + st;
        if (st.charAt(1) == '1') SDA = true;
        if (st.charAt(2) == '1') DDA = true;
        if (st.charAt(6) == '1') cDDA = true;
    }

    public authenticationElement SDAElement() {
        // Retrieve: tag 8F (CA Public Key Index), tag 90 (Issuer PK Cert),
        //           tag 93 (Signed Static App Data), tag 92 (Issuer PK Remainder),
        //           tag 9F32 (Issuer PK Exponent)
    }

    public authenticationElement DDAElement() { /* ... */ }
    public authenticationElement cDDAElement() { /* ... */ }
}
```

#### 8.2.6 Cardholder verification class

```java
public class CardholderVerification {
    public void cardholderVerificationStatus() {
        // Get CVM list (tag 8E), ignore first 8 bytes (X and Y)
        // Parse each 2-byte CVR: first byte = method, second byte = condition
        // Map rule bits to verification methods
        // Map condition codes to descriptions
    }

    public cardholderVerificationMethod[] cardholderVerificationPriority() {
        // Returns ordered list of CVM methods
    }
}
```

#### 8.2.7 Plaintext offline PIN verification class

```java
public class PlaintextOfflinePINVerification {
    public int getPINTryCounter() {
        capdu = new ApduCmd("80 CA 9F 17 00");
        rapdu = se[0].execute(capdu);
        capdu = new ApduCmd("80 CA 9F 17 04");
        rapdu = se[0].execute(capdu);
        // Parse tag 9F17 to extract counter value
    }

    public boolean applyPINverification(String pin) {
        String command = "00 20 00 80 08 24" + pin;
        while (command.length() < 26) command += "F";
        capdu = new ApduCmd(command);
        rapdu = se[0].execute(capdu);
        // Check if response is "90 00"
    }

    public boolean checkVerificationCondition() { /* ... */ }
    public void updatePINstatus() { /* ... */ }
}
```

#### 8.2.8 Personalised information class

```java
public class PersonalisedInformation {
    public String nameOnCard() {
        // Tag 5F 20: parse length, extract hex, convert to ASCII
    }
    public String sixteenDigit() {
        // Tag 5A: extract 16 hex digits
    }
    public String BIC() {
        // Tag 5F 54
    }
    public String IBAN() {
        // Tag 5F 53
    }
}
```

#### 8.2.9 Report generation class

Generates user-readable text report. Sensitive information (card number, PIN) hidden with asterisks. Memory disposed after report generation for security.

#### 8.2.10 Graphical User Interface class

Inherits JFrame, JPanel, ActionListener from Java Swing library.

### 8.3 Data dictionary

- **PaymentApplication**: label, priority, preferred name, preferred language
- **AuthenticationData**: data for card authentication
- **VerificationData**: data for cardholder verification
- **DateFormat**: dd/mm/yy format
- **PINTryCounterObject**: ICC-specified number of PIN attempts allowed

### 8.4 Java algorithm

Depth First Search to traverse EMV file system tree:

```java
Depth_First_Search_EMV(root MasterFile, integer index) {
    SELECT(root, index);
    READ_RECORD(root);
    while (Status_Word != '6A 83') {
        Save_Record(record);
        if (record == ADF)
            Depth_First_Search_EMV(record, AID);
        else if (record == DDF)
            Depth_First_Search_EMV(record, SFI);
    }
}
```

## 9. Software Testing

### 9.1 Black box testing

Each test has Normal, Extreme, and Erroneous cases. All classes tested: Card input, Payment application, Transaction initialisation, Security protection, Card authentication, Cardholder verification, Plaintext offline PIN verification, Personalised information, Report generation.

All tests passed successfully.

### 9.2 White box testing

Three subtests per case:
- **Condition testing**: Verify all IF statement true/false values
- **Loop testing**: Verify loops run correct number of times
- **Logic testing**: Verify methods execute as intended

Key test results:
- ATR reset returns correct sequence for NatWest (`3B 6E 00 00 00 31 C0 71 C6 65 01 B0 01 03 37 83 90 00`)
- processATR correctly identifies "NatWest United Kingdom"
- locatePaymentApplication returns true for NatWest, false for Vietcombank (not EMV)
- cardholderVerificationPriority correctly returns ordered list
- PIN verification applies correct order (get counter first, then verify)

### 9.3 Integration testing

Bottom-up approach testing data flow between classes. Tests cover full workflow from card insertion through report generation. Notable failure: Vietcombank card not found (not an EMV card - expected behavior).

### 9.4 System testing

Verifies complete system against requirements. Key test cases:

| Test | Result |
|------|--------|
| Card vendor tracing (HSBC) | Successful |
| Card vendor tracing (Vietcombank) | Failure - not in smartcard_list |
| No card in reader | Successful - status unchanged |
| Operations before session | Failure - system crashes |
| Operations before transaction | Failure - system crashes |
| Cold-eject during procedure | Failure - unexpected behavior |
| Two wrong PINs | Successful - warns "one time left" |
| Three wrong PINs | Successful - card blocked |
| PIN after card blocked | Successful - refuses |
| CANCEL mid-transaction | Successful - terminates |
| CLEAR during PIN entry | Successful - resets |
| Too short/long PIN | Successful - rejected |

### 9.5 System testing failures analysis

1. **Vietcombank not recognized** - ATR not in smartcard_list.txt; fix: add to exception list
2. **Crash without session** - No ICC-software connection; fix: boolean flag on "Insert card" button
3. **Crash without transaction** - No EMV transaction initiated; fix: boolean flag on "Initiate transaction" button
4. **Cold-eject crash** - No indicator for ICC state; fix: add indicator flags for important operations (trade-off with performance)

## 10. Experimental Results

### 10.1 NatWest card survey

- ATR: `3B 6E 00 00 00 31 C0 71 C6 65 01 B0 01 03 37 83 90 00`
- Manufacturer: NatWest United Kingdom
- Payment application: SOLO (priority 01)
- Authentication: SDA supported; DDA and cDDA not supported
- Verification: Plaintext offline PIN, Enciphered online PIN, Signature, No CVM supported
- CVM priority: 1. Plaintext offline PIN, 2. Signature, 3. Enciphered online PIN, 4. No CVM
- Cardholder: MR K NGUYEN
- Card type: SOLO
- Digits: 6767\*\*\*\*1601\*\*\*\*
- Effective: 01/November/2007, Expires: 30/November/2010

### 10.2 HSBC card survey

- ATR: `3B 6E 00 00 00 31 C0 71 D6 65 94 E8 03 40 00 83 90 00`
- Manufacturer: HSBC United Kingdom
- Payment application: SOLO (priority 01)
- Authentication: SDA supported only
- Verification: Same as NatWest
- CVM priority: Same as NatWest
- Cardholder: SRICHAIYONGPANICH/N.MR
- Card type: SOLO
- Effective: 11/October/2008, Expires: 31/March/2010

### 10.3 Abbey (Santander) card survey

- ATR: `3B 6E 00 00 00 31 C0 65 54 B6 01 00 84 71 D6 8C 61 31`
- Manufacturer: Abbey United Kingdom
- Payment application: MASTERCARD (priority 01)
- Authentication: SDA supported only
- Verification: Same supported methods
- CVM priority: 1. Enciphered online PIN, 2. Plaintext offline PIN, 3. Signature, 4. No CVM
- Cardholder: MAMMERI/AMINA
- Card type: MasterCard
- Effective: 01/February/2007, Expires: 28/February/2010

### 10.4 Barclays card survey

- ATR: `3B 6E 00 00 00 31 C0 71 C6 65 01 B0 01 03 37 83 90 00`
- Manufacturer: Barclays United Kingdom
- Payment application: VISA DEBIT (priority 01)
- Authentication: SDA supported only
- CVM priority: 1. Enciphered online PIN, 2. Plaintext offline PIN, 3. Signature, 4. Enciphered online PIN, 5. No CVM
- Cardholder: TYE/LINDA
- Card type: VISA DEBIT
- Effective: 31/December/2008, Expires: 01/April/2012

### 10.5 Thai Bank of Ayudhya card survey

- ATR: `3B 6E 00 00 00 31 C0 71 86 65 01 78 01 27 34 83 90 00`
- Manufacturer: Cannot trace back
- Payment application: VISA CREDIT (priority 01)
- Authentication: SDA supported only
- Verification: Plaintext offline PIN NOT supported; Enciphered online PIN and Signature supported
- CVM priority: 1. Signature, 2. Enciphered online PIN, 3. No CVM
- Cardholder: MR.N/SRICHAIYONG
- Card type: VISA
- Effective: 01/August/2007, Expires: 21/August/2012

### 10.6 Vietnam Vietcombank card survey

- ATR: `3B 6D 00 00 80 31 80 65 B0 84 01 00 C8 83 00 90`
- Manufacturer: Cannot trace back
- **Not an EMV card** - No payment application, no authentication, no verification, no personalised information

### 10.7 Survey analysis

Key findings:
1. All UK EMV cards have only one payment application (label = card type)
2. All UK cards support both CAM and CVM, but only SDA (no DDA)
3. No UK cards support enciphered offline PIN; all support plaintext offline, enciphered online, and signature
4. Thai card: Only enciphered online PIN and signature (Thailand did not implement PIN facility yet)
5. Vietcombank: Not an EMV card at all

## 11. Conclusion and Future Work

### 11.1 Project self-evaluation

Three security objectives maintained throughout:
- **Confidentiality**: Sensitive information hidden by asterisks in reports
- **Integrity**: Data retrieved correctly; card protected from deliberate wrong PIN blocking
- **Availability**: Software system always accessible when needed

All six project objectives from Chapter 3.3 fully demonstrated.

### 11.2 Project difficulties and solutions

| Stage | Problem | Solution |
|-------|---------|----------|
| Requirements | Choosing programming language | Java chosen for library support and PC/SC access |
| Research | Lack of available resources (only 3 EMV books) | Used EMV specs directly, ISO 7816-4, online articles |
| Modelling | Deciding functionalities and design | CRC cards for object-oriented design |
| Coding | Making reader and card communicate | Multiple sources used for initial "hello world" |
| Testing | Collecting variety of UK cards; different bank organisations | Minor tweaks per bank; exception lists for ATR |
| Documenting | Organising ideas formally | Diary log maintained from day one |

### 11.3 Experience gained

- Independent research skills under supervisor guidance
- Information analysis (hexadecimal byte/bit level)
- Waterfall model software development
- Hardware-software integration
- Real-life EMV card experimentation
- Technical report writing

### 11.4 Future work

1. Obtain VISA/MasterCard public keys for certificate verification (only issued to banks)
2. Study EMV contactless cards (Barclays and Abbey recently issued them)
3. Create full secure working terminal with terminal risk management

## Appendix A: Software Manual

**Step 1: Hardware preparation**
- Connect PC/SC SmartCard Device via USB (auto-setup on Windows, no drivers needed)
- Insert EMV card into reader (contact surface facing reader)

**Step 2: Software preparation**
- Install Java Runtime Environment
- Install JACCAL (http://jaccal.sourceforge.net/)

**Step 3: Software execution**
- Execute EMVSoftwareReader Java class
- Card Input tab: Press "Insert Card" to begin session
- Payment Application tab: "Locate payment application", "List all", "Initiate transaction"
- Card Authentication / Cardholder Verification tabs: "Analyse" button
- PIN verification: Enter PIN via keypad or keyboard; ENTER to verify, CLEAR to reset, CANCEL to eject
- Personalised information tab: "Get personalised data"
- File menu: "Save report" to export

**Step 4: Software closing**
- Each new smart card requires a new session (manual "Insert Card" press)

## Appendix B: Full Source Code

### EMVSoftwareReader.java

Main application class implementing the EMV reader GUI with six tabs. Key methods:

- `EMVStart()` - Reset ICC, acquire ATR, identify card vendor
- `processApplication(String)` - Parse AID, label, priority from PSE response
- `getAFL(String)` - Extract AFL from GET PROCESSING OPTIONS response
- `processAFL(String)` - READ RECORD for each SFI
- `CAM_CVM_check(String)` - Analyse AIP bits for CAM/CVM support
- `CVManalyse()` - Parse CVM list (tag 8E) for all verification methods and priorities
- `getSDAdata()` / `getDDAdata()` - Extract authentication data elements by tag
- `getPersonalInformation(String)` - Extract name, digits, dates, BIC, IBAN
- `getCardType()` - Identify card brand from first digits (VISA, MasterCard, Amex, etc.)
- `generateReport()` - Write complete survey to text file

Utility methods: `hexToASCII()`, `hexToDec()`, `hexToBin()`, `sanitise()`, `display()`

### EMVPINVerification.java

Standalone PIN verification window with ATM-style keypad. Key methods:

- `PINProcess()` - Initialize ICC session, select PSE, get AID, select application, initiate transaction
- `getPINTryCounter()` - GET DATA for tag 9F17
- `verifyPIN(String)` - VERIFY command with PIN block format (`00 20 00 80 08 24` + PIN + padding)

PIN block construction: `24` prefix (control=2, length=4) + PIN digits + `F` padding to 8 bytes total.

## References

1. EMVCo, EMV 2008 ICC Specs Book 1 - Application Independent ICC to Terminal Interface, v4.2, June 2008
2. EMVCo, EMV 2008 ICC Specs Book 2 - Security and Key Management, v4.2, June 2008
3. EMVCo, EMV 2008 ICC Specs Book 3 - Application Specification, v4.2, June 2008
4. EMVCo, EMV 2008 ICC Specs Book 4 - Cardholder, Attendant, Acquirer Interface, v4.2, June 2008
5. Mitchell, C., IY2760/CS3760 Case Study 1: EMV, ISG Group, Royal Holloway
6. Radu, C., Implementing Electronic Card Payment Systems, Artech House, 2002
7. Chen, Z., A Programmer's Guide to Java Smart Cards, Prentice Hall, 2000
8. Buetler, I., Smart Card APDU Analysis, Black Hat USA 2008
9. Rousseau, L., smartcard_list.txt
10. Sheong, S., Getting information from an EMV Chip card with Java, 2006
11. Microsoft, Smartcard Resource Manager
12. Mayes, K., Smart Cards and RFIDs in the Modern World, ISG Group, Royal Holloway
13. EMVCo, EMV Card Personalization Specification, v1.1, July 2007
14. MasterCard Worldwide, Card Personalization Validation Guide, January 2009
15. Logic Group, Introduction to EMV Chip & PIN
16. Wikipedia, Bank card number
