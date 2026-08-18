---
title: "MIFARE DESFire as NFC Forum Type 4 Tag"
standard: "NFC Forum Type 4 Tag Operation v2.0"
version: "2.4"
publisher: "NXP Semiconductors"
topic: "MIFARE DESFire EV1, NFC Forum Type 4 Tag, NDEF data mapping"
---

# MIFARE DESFire as NFC Forum Type 4 Tag

**Document:** AN11004 | **Version:** 2.4 | **Date:** 2013-05-22 | **Publisher:** NXP Semiconductors

---

## 1 Introduction

The NFC technology allows access to standard ISO 14443A card products such as the MIFARE family. A specification to store data for any kind of service and application is currently specified in the NFC Forum and it is called NFC Data Exchange Format (see [NDEF]). To store NDEF formatted data (also called NDEF data or NFC Forum data) inside current contactless card products a mapping model is required. The specification [NFCT4TV2] describes this mapping model and how the NFC Forum device manages a NFC Forum Type 4 Tag platform to store NFC Forum defined data.

The MIFARE DESFire EV1 card IC product (see [MFDESEV1]) is a contactless card currently available with 8 KB, 4 KB and 2 KB of EEPROM memory. The MIFARE DESFire EV1 supports high data rates of up to 848 kBit/s, a flexible file system with different file and access types including data integrity checks and encryption options. It supports an ISO/IEC 7816-4 compliant command (APDU, see [ISOIEC 7816-4]) handling of the native MIFARE DESFire EV1 commands as well as some ISO/IEC 7816-4 defined APDUs like SELECT FILE, READ BINARY and UPDATE BINARY.

This document specifies:

- how to identify a MIFARE DESFire EV1 card IC,
- how to format a MIFARE DESFire EV1 card IC as NFC Forum Type 4 Tag,
- how to use a MIFARE DESFire EV1 card IC as NFC Forum Type 4 Tag, and
- how to manage and exploit the additional features of the MIFARE DESFire EV1 card IC when operating as NFC Forum Type 4 Tag.

### 1.1 Implementation Guidelines

Implementers MAY decide to NOT implement all the possible features (procedures, states...) that this document specifies, but only the recommended ones that are needed to support [NFCT4TV2] using MIFARE DESFire EV1 card, and the ones required by implementers themselves or customer requirements.

It is RECOMMENDED to implement at least the features below to support [NFCT4TV2] using MIFARE DESFire EV1 card:

- the memory layout, and the relative card identification procedure, see chapter 2,
- the command set described in chapter 5,
- the basic states: INITIALISED, READ/WRITE, READ-ONLY, see chapter 6,
- the transitions from READ/WRITE to READ-ONLY, see section 6.4, and
- the formatting procedures, see section 6.5.

### 1.2 Applicable Documents

| Reference | Description |
|-----------|-------------|
| [ISOIEC 14443-3] | ISO/IEC 14443-3 Type A Identification Cards — Contactless Integrated circuit(s) cards — Proximity Cards — Part 3: Initialization and Anticollision |
| [ISOIEC 7816-4] | ISO/IEC 7816-4 Identification cards — Integrated circuit cards — Organization, security and commands for interchange |
| [NDEF] | "NFC Data Exchange Format (NDEF)", NFC Forum™, Technical Specification, May 2006 |
| [RFC2119] | S. Bradner, "Key words for use in RFCs to Indicate Requirement Levels", RFC 2119, Harvard University, March 1997 |
| [MFDESEV1] | "MF3ICD81 MIFARE DESFire", NXP Semiconductors, ID 1340xx, Product Data Sheet |
| [NFCT4TV2] | "NFC Forum Type 4 Tag Operation", NFC Forum™, version 2.0, Technical Specification, 2010 |

### 1.3 Convention and Notations

#### 1.3.1 Representation of Numbers

The following conventions and notations apply in this document unless otherwise stated.

Binary numbers are represented by strings of digits 0 and 1 shown with the most significant bit (msb) left and the least significant bit (lsb) right; "b" is added at the end. Example: `11110101b`

Hexadecimal numbers are represented using the numbers 0–9 and the characters A–F; an "h" is added at the end. The Most Significant Byte (MSB) is shown on the left, the Least Significant Byte (LSB) on the right. Example: `F5h`

Decimal numbers are represented as-is without any trailing character. Example: `245`

#### 1.3.2 Terms and Definition

According to the NDEF specification, data is represented in Network Byte Order (i.e. big endian). This means Most Significant Byte first and most significant bit first (MSB first, msb first).

Note that the MIFARE DESFire EV1 uses LSB first notation for APDU communication.

### 1.4 Special Word Usage

The key words "SHALL", "SHALL NOT", "REQUIRED", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" are used to signify the requirements in this document and are interpreted as described in [RFC2119].

### 1.5 Glossary

| Term | Definition |
|------|------------|
| 3DES | Triple Data Encryption Standard |
| APDU | Application Protocol Data Unit, see [ISOIEC 7816-4] |
| card | A MIFARE DESFire EV1 contactless card, see [MFDESEV1] |
| CC | Capability Container; stores control data for managing NFC Forum defined data inside the tag |
| ComSet | Common Settings, see [MFDESEV1] |
| DES | Data Encryption Standard |
| DESFire AID | DESFire Application IDentifier |
| DESFire FID | DESFire File IDentifier |
| EF | Elementary File, see [ISOIEC 7816-4] |
| FID | File IDentifier |
| FileNo | File Number |
| IEC | International Electrotechnical Commission |
| ISO | International Organization for Standardization |
| ISO FID | ISO File IDentifier |
| lsb | least significant bit |
| LSB | Least Significant Byte |
| mandatory NDEF File | The NDEF File indicated in the mandatory NDEF Message Control TLV present at offset `0007h` of the CC File |
| MLc | Maximum data Length C-APDU, see [NFCT4TV2] |
| MLe | Maximum data Length R-APDU, see [NFCT4TV2] |
| msb | most significant bit |
| MSB | Most Significant Byte |
| NDEF | NFC Data Exchange Format, see [NDEF] |
| NDEF File | EF that contains the NDEF data |
| NDEF Message | Data packet structured as specified by [NDEF] |
| NFC | Near Field Communication |
| NFC Forum | Standardization body |
| NFC Forum device | Reader device compliant to the NFC Forum |
| NLEN | NDEF length; length of the NDEF Message |
| PICC | Proximity Card according to ISO/IEC 14443; the MIFARE DESFire EV1 contactless card |
| Proprietary File | EF that contains the proprietary data |
| Proprietary File Control TLV | TLV block that contains control information of the Proprietary File |
| Reader | NFC Forum device able to operate a MIFARE DESFire EV1 card |
| RFU | Reserved for Future Use |
| SAK | Selective Acknowledge, see [ISOIEC 14443-3] |
| tag | A MIFARE DESFire EV1 contactless card, see [MFDESEV1] |
| TLV | Type Length Value block; data structure element to store different kinds of data |
| Type 4 Tag | Tag defined in the NFC Forum technical specification [NFCT4TV2] related to the MIFARE DESFire EV1 contactless card |
| UID | Unique IDentifier |
| UID0 | Byte 0 of the Unique IDentifier |

---

## 2 Memory Layout

The MIFARE DESFire EV1 memory layout is organized using a flexible file structure. Different applications and files of different sizes MAY be created on it.

The MIFARE DESFire EV1 is used as a container to store the NDEF data (see [NDEF]).

### 2.1 Mapping of NFC Forum Data Using MIFARE DESFire EV1

The mapping of NFC Forum data (e.g. NDEF Message) inside MIFARE DESFire EV1 SHALL be done by creating a specific application called the NDEF Tag Application.

The NDEF Tag Application SHALL contain the following files:

1. one NDEF File, and
2. one Capability Container (CC) file with ISO file identifier (ISO FID) equal to `E103h`.

The NDEF Tag Application MAY contain:

1. two or more NDEF Files, and
2. zero, one or more Proprietary Files.

The files described above SHALL be standard data files of the MIFARE DESFire EV1 (see [MFDESEV1]). The files SHALL be created to fit at least the size of the CC and the size of the NDEF data to be written into it.

In this specification the mandatory NDEF File is the NDEF File indicated in the mandatory NDEF Message Control TLV present at offset `0007h` of the CC File.

### 2.2 Card Identification Procedure

The card identification procedure is a set of commands and responses sent by the NFC Forum device to check if the counterpart contactless tag is a MIFARE DESFire EV1 and if it contains the NDEF Tag Application (see [NFCT4TV2]).

To perform the card identification procedure, the NFC Forum device SHALL:

1. Check the bit values in the Selective Acknowledge (SAK, see [ISOIEC 14443-3]) are set as below (ISO notation counts from 1 (lsb) to 8 (msb)):
   - bit 2 is equal to `0b`, and
   - bit 4 is equal to `0b`, and
   - bit 5 is equal to `0b`, and
   - bit 6 is equal to `1b`

2. Send the RATS Command successfully.

3. Send the MIFARE DESFire EV1 GetVersion command (using "Wrapping of Native DESFire APDUs", see section 9.7.4 of [MFDESEV1]) and retrieve the version and memory size:
   - a. If Software Major Version >= `0x01` and Software Storage Size == 2048 bytes → DESFire EV1 with 2 KB
   - b. If Software Major Version >= `0x01` and Software Storage Size == 4096 bytes → DESFire EV1 with 4 KB
   - c. If Software Major Version >= `0x01` and Software Storage Size == 8192 bytes → DESFire EV1 with 8 KB

If all previous steps complete successfully, the tag is a MIFARE DESFire EV1.

To check if the MIFARE DESFire EV1 contains the NDEF Tag Application, the NFC Forum device SHALL execute the NDEF Detection Procedure (see section 6.4.1 in [NFCT4TV2]):

1. If the NDEF Detection Procedure returns successfully, then the MIFARE DESFire EV1 contains the NDEF Tag Application compliant with Type 4 Tag Version 2.0.
2. If the NDEF Detection Procedure does not return successfully, then the MIFARE DESFire EV1 does not contain the NDEF Tag Application. The Formatting Procedures (see section 6.5) MAY be used.

The overall memory size retrieved using the GetVersion command SHALL be used by the NFC Forum device when creating files in the NDEF Tag Application, taking into account possible additional MIFARE DESFire EV1 applications and their files.

---

## 3 Read/Write Access

A MIFARE DESFire EV1 has different access conditions for accessing (see [MFDESEV1]):

- the MIFARE DESFire EV1 (PICC) itself,
- the applications, and
- the files of each application.

It is RECOMMENDED that the PICC master key and the application master key of the NDEF Tag Application are kept secret to avoid:

- formatting of the MIFARE DESFire EV1 (PICC),
- creation/deletion of applications,
- change of the PICC/application master key settings,
- creation/deletion of files, and
- change of file access rights.

To improve security, key diversification based on the unique identifier (UID) MAY be applied for the PICC master key and/or application master key. The DES or 3DES algorithm MAY be applied for key diversification to generate a unique master key per card based on the UID and the DES encryption key.

---

## 4 Framing / Transmission Handling

The framing and the transmission handling for MIFARE DESFire EV1 is specified in [NFCT4TV2].

---

## 5 Command Set

The command set described in this chapter SHALL be used to personalize the MIFARE DESFire EV1 as an NFC Forum Type 4 Tag (see [NFCT4TV2]).

The command set is based on ISO/IEC 7816-4 compliant APDUs (see section 5.1) and is divided into two groups. Section 5.3 highlights the relationship between the different File ID notations and codings.

### 5.1 NFC Forum Command Set

The NFC Forum command set is a subset of the ISO APDU commands defined in [ISOIEC 7816-4]. The following commands MUST be supported to read from or write to MIFARE DESFire EV1 the NFC Forum defined data (see [NFCT4TV2]):

- ISO/IEC 7816-4 UPDATE BINARY
- ISO/IEC 7816-4 READ BINARY
- ISO/IEC 7816-4 SELECT FILE

This Application Note also uses the "Wrapping of Native DESFire APDUs" (see section 9.7.4 of [MFDESEV1]) to encapsulate MIFARE DESFire EV1 native commands into the ISO APDU command structure (see section 5.2).

### 5.2 MIFARE DESFire EV1 Native Command Set

MIFARE DESFire EV1 supports a native command set (see [MFDESEV1]). The native commands SHALL be sent encapsulated inside the "Wrapping of Native DESFire APDUs" (see section 9.7.4 of [MFDESEV1]).

The following native commands are used in this document:

- MIFARE DESFire GetVersion
- MIFARE DESFire CreateApplication
- MIFARE DESFire CreateStdDataFile
- MIFARE DESFire ChangeFileSettings
- MIFARE DESFire Authenticate
- MIFARE DESFire ChangeKey
- MIFARE DESFire ChangeKeySettings
- MIFARE DESFire FormatPICC

The following commands MAY also be used:

- MIFARE DESFire WriteData
- MIFARE DESFire ReadData
- MIFARE DESFire SelectApplication

### 5.3 File Identifier Coding and Notation

The MIFARE DESFire EV1 native command set and the NFC Forum command set use different coding for the File Identifier and the Application Identifier. The native command set uses the DESFire file identifier (DESFire FID or DESFire File ID) and the DESFire application identifier (DESFire AID). The NFC Forum command set uses the ISO File Identifier (ISO FID or File ID) and the ISO Application Identifier (ISO AID or Application ID).

In the following chapters the DESFire FID and the ISO FID may be referred to simply as FID — the type is clear from context.

[MFDESEV1] calls FileNo the DESFire FID when it is used as a parameter in MIFARE DESFire native commands.

---

## 6 Life Cycle

The NDEF Tag Application can be in different states of a so-called life cycle. The state is reflected by the content and configuration settings of the NDEF Tag Application. The NDEF Tag Application SHALL be in only one state at a time.

The state of the NDEF Tag Application is also called: MIFARE DESFire state (in particular when the NDEF Tag Application is the only application of the DESFire tag) or Type 4 Tag platform state in [NFCT4TV2].

Each state has its own valid operations called transitions. An entry is a set of operations to prepare a MIFARE DESFire that does not contain the NDEF Tag Application into a specific state. The entries are also called formatting procedures (see section 6.5).

In this document two life cycles are presented:

- **The NFC Forum life cycle**: Shows the life cycle specified by [NFCT4TV2]. The transitions SHALL be implemented in the NFC Forum device to manage Type 4 Tag. MIFARE DESFire is fully compliant with the NFC Forum life cycle.
- **The MIFARE DESFire life cycle**: Shows the life cycle specified by the NFC Forum together with additional states, entries and transitions that make use of specific MIFARE DESFire features. These MAY be partially supported by an NFC Forum device according to specific requirements.

### 6.1 NFC Forum Life Cycle

The specification [NFCT4TV2] describes the life cycle from the NFC Forum perspective as a combination of states, transitions and entries. The three entries, one for each state, are briefly presented in [NFCT4TV2] and described in detail in section 6.5.

States: **INITIALISED** → **READ/WRITE** → **READ-ONLY**

### 6.2 MIFARE DESFire Life Cycle

The MIFARE DESFire MAY be in additional states beyond those specified in [NFCT4TV2]. These additional states together with entries and additional transitions create the MIFARE DESFire life cycle.

To guarantee compatibility with [NFCT4TV2], the DESFire READ/WRITE state and DESFire READ-ONLY state are seen by an NFC Forum device implementing only [NFCT4TV2] as READ/WRITE state and READ-ONLY state, respectively.

**Table 2. Relation between Type 4 Tag platform states and MIFARE DESFire states**

| Type 4 Tag platform state (NFC Forum device) | MIFARE DESFire state |
|----------------------------------------------|----------------------|
| READ/WRITE | DESFire READ/WRITE |
| READ-ONLY | DESFire READ-ONLY |

Overall in the MIFARE DESFire Life Cycle there are 5 states, 3 entries/formatting procedures and 8 transitions. It is not compulsory to support all states, entries and transitions.

During any formatting procedure or transition the MIFARE DESFire needs to be held close to the NFC Forum device to be continuously powered. It is up to the implementers to design recovery mechanisms in case of interruption or error during a formatting procedure or transition.

**Table 3. Comparative table between the different states**

| State | CC File Access / CommMode | Mandatory NDEF File Access / CommMode | NLEN | Non-mandatory NDEF / Proprietary File Access / CommMode |
|-------|---------------------------|---------------------------------------|------|---------------------------------------------------------|
| INITIALISED | `E000h` / Plain | `EEE0h` / Plain | `0000h` | Any |
| READ/WRITE | `E000h` / Plain | `EEE0h` / Plain | ≠ `0000h` | Any |
| READ-ONLY | `EFFFh` / Plain | `EFFFh` / Plain | ≠ `0000h` | `EFFFh` / Plain |
| DESFire READ/WRITE | `E000h` / Plain | `EEE0h` / Plain | ≠ `0000h` | Any[1] |
| DESFire READ-ONLY | `E000h` / Plain | `EFFFh` / Plain | ≠ `0000h` | Any[1] |

[1] "Any" means: the file access values and communication mode of non-mandatory NDEF Files and Proprietary Files MAY be any value defined by [MFDESEV1], and at least one file between them SHALL have a file access or communication mode (or both) different from `EEE0h` / Plain.

In [NFCT4TV2] the states INITIALISED, READ/WRITE and READ-ONLY are identified using the CC File (by checking the NDEF File write access condition field of the NDEF File Control TLV at offset `0007h`) and the NLEN field value. However, the NFC Forum device that implements either the DESFire READ/WRITE or DESFire READ-ONLY state (or both) SHALL identify those states using the NLEN field value and both the file access rights settings and the communication mode of each Proprietary File and each non-mandatory NDEF File. The NDEF File write access condition field of the mandatory NDEF File Control TLV is overridden by these parameters.

#### 6.2.1 Read/Write Access Condition Field Settings of the NDEF and Proprietary File Control TLV

The read and write access condition fields of the NDEF and Proprietary File Control TLVs SHALL be set as described in the following sub-sections.

A reader device SHALL ignore the Read Access Condition field of the NDEF and Proprietary File Control TLV when writing the relative file.

A reader device SHALL ignore the Write Access Condition field of the NDEF and Proprietary File Control TLV when reading the relative file.

##### 6.2.1.1 Write Access Condition Field — Mandatory NDEF File Control TLV

The write access condition field of the mandatory NDEF File Control TLV SHALL be set following Table 3.

##### 6.2.1.2 Read Access Condition Field — Mandatory NDEF File Control TLV

The read access condition field of the mandatory NDEF File Control TLV SHALL always be set to `00h`.

##### 6.2.1.3 Write Access Condition Field — Non-mandatory NDEF and Proprietary File Control TLVs

The write access condition field SHALL be set according to the DESFire access right coding (see section 8.3 of [MFDESEV1]) following these rules:

- If write access is set to "free" (Write Access and Read&Write Access == `Eh`): set the write access condition field to `00h`.
- If write access is set to "deny" (Write Access and Read&Write Access == `Fh`): set the write access condition field to `FFh`.
- Otherwise: set the field from msb to lsb as follows:

```
bit 7 (msb):  1b  (always)
bit 6:        RFU = 0b
bits 5-4:     CommMode (2 bits, see Table 4)
bits 3-0:     Key# (4 bits, key number of Write Access; Eh and Fh are RFU)
```

**Table 4. CommMode values**

| MIFARE DESFire Communication Mode | CommMode value |
|-----------------------------------|----------------|
| Plain | `00b` |
| Plain communication secured by DES/3K3DES/AES MACing | `01b` |
| RFU | `10b` |
| Fully DES/3DES/3K3DES/AES enciphered communication | `11b` |

It is RECOMMENDED that the "Read&Write Access" of all non-mandatory NDEF or Proprietary Files is set to "deny" (`Fh`).

##### 6.2.1.4 Read Access Condition Field — Non-mandatory NDEF and Proprietary File Control TLVs

The read access condition field SHALL be set according to the DESFire access right coding as follows:

- If read access is set to "free" (Read Access and Read&Write Access == `Eh`): set the read access condition field to `00h`.
- If read access is set to "deny" (Read Access and Read&Write Access == `Fh`): set the read access condition field to `FFh`.
- Otherwise: set the field from msb to lsb as follows:

```
bit 7 (msb):  1b  (always)
bits 6-4:     RFU = 0b (communication mode is derived from the write access condition field)
bits 3-0:     Key# (4 bits, key number of read access; Eh and Fh are RFU)
```

It is RECOMMENDED that the "Read&Write Access" of all non-mandatory NDEF or Proprietary Files is set to "deny" (`Fh`).

### 6.3 States

State identification is based on:

- the NLEN field value of the mandatory NDEF File,
- the settings of the file access rights of each Proprietary File and each non-mandatory NDEF File (DESFire specific, see section 8.3 of [MFDESEV1] and section 6.2.1), and
- the communication modes of each Proprietary File and non-mandatory NDEF File (DESFire specific, see section 8.2 of [MFDESEV1] and section 6.2.1).

Common settings applicable to all states (see [MFDESEV1]):

- PICC master key Settings SHALL require PICC master key authentication to execute CreateApplication and DeleteApplication; GetApplicationIDs and GetKeySettings are allowed without authentication.
- NDEF Tag Application master Key Settings SHALL require application master key authentication to execute CreateFile, DeleteFile, GetFileIDs, GetFileSettings and GetKeySettings commands.

#### 6.3.1 INITIALISED State

The INITIALISED state is the state where the mandatory NDEF File is empty (`NLEN = 0000h`).

In INITIALISED state:

- CC File has read access "free"; write access, read&write access, and change of access rights require authentication with Key 0 (NDEF Tag Application master key).
- Mandatory NDEF File, non-mandatory NDEF Files and Proprietary Files have read access "free", write access "free", read&write access "free"; change access rights field is set to `0h` (Key 0 required to change).
- Plain communication mode is applied for all files.
- NLEN field value of the mandatory NDEF File equals `0000h`.

#### 6.3.2 READ/WRITE State

The READ/WRITE state is the state where the mandatory NDEF File contains NDEF data (`NLEN ≠ 0000h`).

In READ/WRITE state the same configuration as INITIALISED state applies, except the NLEN field value of the mandatory NDEF File SHALL be different from `0000h`.

#### 6.3.3 READ-ONLY State

In READ-ONLY state the files of the NDEF Tag Application are read-only.

In READ-ONLY state:

- CC File has read access "free"; write access "deny", read&write access "deny", and change access rights "deny".
- All NDEF Files have read access "free"; write access "deny", read&write access "deny", and change access rights "deny".
- All Proprietary Files have read access "free"; write access "deny", read&write access "deny", and change access rights "deny".
- Plain communication mode is applied for all files.
- NLEN field value of the mandatory NDEF File SHALL be different from `0000h`.

Any transition from the READ-ONLY state SHOULD NOT be allowed (see chapter 9).

#### 6.3.4 DESFire READ/WRITE State

The DESFire READ/WRITE state is a special case of the READ/WRITE state. Particular settings of file access rights and communication mode identify this state (see section 6.2 and Table 3).

In DESFire READ/WRITE state:

- CC File has read access "free"; write access, read&write access, and change of access rights require authentication with Key 0.
- Mandatory NDEF File has read access "free", write access "free", read&write access "free"; change access rights field set to `0h`.
- Plain communication mode is applied for CC File and mandatory NDEF File.
- Each Proprietary File and each non-mandatory NDEF File MAY have any kind of access rights.
- Each Proprietary File and each non-mandatory NDEF File MAY have any kind of communication mode.
- NLEN field value of the mandatory NDEF File SHALL be different from `0000h`.

A reader that only implements [NFCT4TV2] sees this state as READ/WRITE state.

#### 6.3.5 DESFire READ-ONLY State

The DESFire READ-ONLY state is a special case of the READ-ONLY state. Particular settings of file access rights and communication mode identify this state (see section 6.2 and Table 3).

In DESFire READ-ONLY state:

- CC File has read access "free"; write access, read&write access, and change of access rights require authentication with Key 0.
- Mandatory NDEF File has read access "free"; write access "deny", read&write access "deny"; change access rights set to "deny".
- Plain communication mode is applied for CC File and mandatory NDEF File.
- Each Proprietary File and each non-mandatory NDEF File MAY have any kind of access rights.
- Each Proprietary File and each non-mandatory NDEF File MAY have any kind of communication mode.
- NLEN field value of the mandatory NDEF File SHALL be different from `0000h`.

A reader that only implements [NFCT4TV2] sees this state as READ-ONLY state.

### 6.4 State Changes/Transitions

#### 6.4.1 Transition from READ/WRITE to INITIALISED

This transition SHOULD NOT be implemented. It is described only for completeness.

It is assumed that the MIFARE DESFire is configured to allow this transition (e.g. CC File change access rights are not set to `Fh`). If needed, authentication with PICC master key or application master key MAY be done before a MIFARE DESFire native command.

Steps:

1. SelectApplication to select the NDEF Tag Application (AID depends on configuration).
2. Read the CC File from offset `0007h`. All NDEF/Proprietary Control TLV blocks SHALL be read using either ISO commands (SELECT FILE + READ BINARY) or native commands (DESFire ReadData).
3. All NDEF and Proprietary Files, apart from the NDEF File identified by the TLV block at offset `07h` in the CC File, SHALL be deleted using MIFARE DESFire DeleteFile.
4. The NLEN field of the NDEF File identified by the TLV block at offset `0007h` in the CC File SHALL be set to `0000h` using ISO commands (SELECT FILE + UPDATE BINARY) or native commands (DESFire WriteData).
5. The CCLEN field of the CC File SHALL be set to `000Fh`.

A FormatPICC command MAY be used together with the INITIALISED formatting procedure (section 6.5) to set the MIFARE DESFire in INITIALISED state. Note that FormatPICC also deletes non-NDEF Tag Application(s) and their files.

#### 6.4.2 Transition from READ/WRITE to READ-ONLY

It is assumed that the MIFARE DESFire is configured to allow this transition (e.g. NDEF File change access rights are not set to `Fh`).

Steps:

1. SelectApplication to select the NDEF Tag Application.
2. Update all NDEF File Control TLVs and Proprietary File Control TLVs in the CC File using ISO commands (SELECT FILE + UPDATE BINARY) or native commands (DESFire WriteData). The NDEF File write access condition fields and the Proprietary File write access condition fields SHALL all be set to `FFh`.
3. Send MIFARE DESFire ChangeFileSettings to make the CC File read-only:
   - FileNo (DESFire FID) = CC DESFire FID = `03h` (derived from ISO FID `E103h`).
   - Access Rights: read access = "free"; write access, read&write access, and change access rights = "deny".
   - CommSettings: plain communication (`00h`).

   If the FID of all NDEF and Proprietary Files is not available, send ISO/IEC 7816-4 READ BINARY or DESFire ReadData to read the CC File and extract the File Identifiers from the NDEF File Control TLVs and Proprietary File Control TLVs.

4. Send MIFARE DESFire ChangeFileSettings to make all NDEF Files and Proprietary Files read-only:
   - FileNo (DESFire FID) = DESFire FID of the NDEF or Proprietary File.
   - Access Rights: read access = "free"; write access, read&write access, and change access rights require authentication with the application master key.
   - CommSettings: plain communication (`00h`).

#### 6.4.3 Transition from READ/WRITE to DESFire READ/WRITE

This transition is defined as any command sequence that changes the access rights and communication mode settings of non-mandatory NDEF Files and Proprietary Files from the READ/WRITE state. The transition does not change the CC and mandatory NDEF File access rights or communication modes.

The transition MAY NOT be reversible (see section 6.4.4).

#### 6.4.4 Transition from DESFire READ/WRITE to READ/WRITE

This transition is defined as any command sequence that changes the settings of file access rights and communication modes of all NDEF Tag Application files to match the READ/WRITE state (see section 6.3.2).

The transition MAY NOT be possible. An example of a non-reversible case is when a non-mandatory NDEF File's change access rights is set to "deny" and its write access is also set to "deny".

#### 6.4.5 Transition from INITIALISED to DESFire READ/WRITE

This transition is a combination of two transitions in order:

1. The transition from INITIALISED to READ/WRITE defined by the NFC Forum (see [NFCT4TV2]), then
2. The transition from READ/WRITE to DESFire READ/WRITE (see section 6.4.3).

#### 6.4.6 Transition from READ/WRITE to DESFire READ-ONLY

Similar to the transition from READ/WRITE to READ-ONLY (see section 6.4.2) but applied only to the CC File and mandatory NDEF File.

Steps:

1. SelectApplication to select the NDEF Tag Application.
2. Update the NDEF File Control TLV of the CC File at offset `0007h` using ISO commands (SELECT FILE + UPDATE BINARY) or native commands (DESFire WriteData). The NDEF File write access condition field SHALL be set to `FFh`.
3. If the FID of the mandatory NDEF File is not available, send ISO/IEC 7816-4 READ BINARY or DESFire ReadData to read the CC File and extract the File Identifier from the NDEF File Control TLV at offset `0007h`.
4. Send MIFARE DESFire ChangeFileSettings to change the setting of the mandatory NDEF File:
   - FileNo (DESFire FID) = DESFire FID of the NDEF File (derived from its ISO FID).
   - Access Rights = `EFFFh`: read access = "free"; write access, read&write access, and change access rights require authentication with the application master key.
   - CommSettings = `00h`: plain communication.

In addition to this sequence, the commands to modify access settings or communication mode of the non-mandatory NDEF Files and Proprietary Files MAY be sent.

#### 6.4.7 Transition from DESFire READ/WRITE to DESFire READ-ONLY

Similar to the transition from READ/WRITE to READ-ONLY (see section 6.4.2) but applied only to the CC File and mandatory NDEF File.

Steps:

1. SelectApplication to select the NDEF Tag Application.
2. Update the NDEF File Control TLV of the CC File at offset `0007h` using ISO commands (SELECT FILE + UPDATE BINARY) or native commands (DESFire WriteData). The NDEF File write access condition field SHALL be set to `FFh`.
3. If the FID of the mandatory NDEF File is not available, send ISO/IEC 7816-4 READ BINARY or DESFire ReadData to read the CC File and extract the File Identifier from the NDEF File Control TLV.
4. Send MIFARE DESFire ChangeFileSettings to change the setting of the mandatory NDEF File:
   - FileNo (DESFire FID) = DESFire FID of the NDEF File (derived from its ISO FID).
   - Access Rights = `EFFFh`: read access = "free"; write access, read&write access, and change access rights require authentication with the application master key.
   - CommSettings = `00h`: plain communication.

In addition to this sequence, the commands to modify access settings or communication mode of the non-mandatory NDEF Files and Proprietary Files MAY be sent.

#### 6.4.8 Transition from DESFire READ-ONLY to READ-ONLY

This transition is defined as any command sequence that changes the settings of file access rights and communication modes of all NDEF Tag Application files to match the READ-ONLY state (see section 6.3.3).

The transition MAY NOT be possible. An example of a non-reversible case is when a non-mandatory NDEF File's change access rights is set to "deny" and its write access is set to "free".

### 6.5 Formatting Procedures for DESFire EV1 (2 KB, 4 KB or 8 KB)

The formatting procedures are sequences of commands encapsulated in the ISO/IEC 7816-4 message structure that SHOULD be used when the MIFARE DESFire does not contain the NDEF Tag Application. The formatting procedures MAY be used after the Card Identification Procedure (see section 2.2).

Using the formatting procedures the following SHALL be created:

- the NDEF Tag Application with ISO AID equal to `D2760000850101h`,
- the Capability Container (CC) file with ISO File Identifier (ISO FID) equal to `E103h`,
- the mandatory NDEF File with ISO FID in the range `E104h` to `E10Fh`, or equal to `E100h` or `E101h`.

> **Note:** The NFC Forum Device MUST NOT format or update a previously already formatted MIFARE DESFire EV1.

#### 6.5.1 INITIALISED Formatting Procedure

The NFC Forum device SHOULD use the INITIALISED formatting procedure to prepare the MIFARE DESFire to store NFC Forum defined data (e.g. NDEF Message) in INITIALISED state. After this procedure the MIFARE DESFire contains the NDEF Tag Application with two EF files: the Capability Container (CC) file and the NDEF File.

It is assumed that the MIFARE DESFire is configured to allow the INITIALISED formatting procedure (e.g. unmodified delivery state). If needed, authentication with PICC default master key or NDEF Tag Application master key MAY be done.

The INITIALISED formatting procedure MAY or MAY NOT include authentication. The procedure is composed of the following steps:

If authentication is NOT DONE, skip steps 1 and 2.

1. Send MIFARE DESFire SelectApplication with AID equal to `000000h` to select the PICC level.

2. Send MIFARE DESFire ChangeKeySettings to change the PICC master key settings:
   - CreateApplication and DeleteApplication commands are allowed with PICC master key authentication.
   - GetApplicationIDs and GetKeySettings are allowed.

3. Create the NDEF Tag Application by sending MIFARE DESFire CreateApplication (authentication with PICC master key MAY be needed):

   Common settings:

   - a. Application Identifier: AID SHALL be set to `EEEE10h` for DESFire MF3ICD40, or any value except `000000h` for other DESFire series. The default AID for other DESFire products is `000001h`.
   - b. KeySettings2:
     - NumOfKeys = `1h` (application stores up to one key; MAY be larger if required).
     - ISO/IEC 7816-4 File Identifier supported = `1b`.
     - Crypto method for the application = `00b` (DES or 3DES operation mode).
   - c. ISO File ID = `E110h`.
   - d. ISO 7816-4 DF name = `D2760000850101h`.

   KeySettings1 (both authenticated and unauthenticated cases):
   - e. CreateFile and DeleteFile commands are allowed with master key authentication.
   - GetFileIDs, GetFileSettings and GetKeySettings are allowed with key authentication.

4. Send MIFARE DESFire SelectApplication to select the previously created NDEF Tag Application.

5. Send MIFARE DESFire CreateStdDataFile to create the CC File (authentication with NDEF Tag Application master key MAY be needed):
   - a. FileNo = `01h` (DESFire FID of CC File).
   - b. ISO File ID = `E103h`.
   - c. FileSize >= `00000Fh` (minimum CC size with only the NDEF File Control TLV, see [NFCT4TV2]).
   - d. ComSet = `00h` (plain communication, no encryption).
   - e. If authentication is DONE: AccessRights = `E000h` (read access free; write, read&write, and change access rights require application master key authentication).
   - e. If authentication is NOT DONE: AccessRights = `EEEEh` (read, write, read&write, and change access rights all free).

6. Write the CC File fields using ISO commands (SELECT FILE + UPDATE BINARY) or native commands (DESFire WriteData):
   - a. CCLEN = `000Fh`.
   - b. Mapping Version = `20h` (major 2, minor 0 = version 2.0).
   - c. MLe = `003Ah` (maximum data size readable via ISO/IEC 7816-4 READ BINARY, see [MFDESEV1]).
   - d. MLc = `0034h` (maximum data size writable via ISO/IEC 7816-4 UPDATE BINARY, see [MFDESEV1]).
   - e. NDEF File Control TLV:
     - T field = value specified in [NFCT4TV2].
     - L field = `06h`.
     - V field: NDEF File Identifier (ISO FID) in range `E104h`–`E10Fh` or equal to `E100h` or `E101h`; Maximum NDEF File size (MAY be all available memory if MIFARE DESFire is only used for NDEF data); NDEF File read access condition = `00h`; NDEF File write access condition = `00h`.

7. Send MIFARE DESFire CreateStdDataFile to create the NDEF File (authentication with NDEF Tag Application master key MAY be needed):
   - a. FileNo = `02h` (DESFire FID of NDEF File).
   - b. ISO File ID = ISO FID defined in the NDEF File Control TLV.
   - c. FileSize = Maximum NDEF File size defined in the NDEF File Control TLV:
     - DESFire EV1 with 2 KB: maximum 2048 bytes.
     - DESFire EV1 with 4 KB: maximum ~4096 bytes.
     - DESFire EV1 with 8 KB: maximum ~7680 bytes.
   - d. ComSet = `00h` (plain communication, no encryption).
   - e. If authentication is DONE: AccessRights = `EEE0h` (read, write, and read&write access free; change access rights require application master key).
   - e. If authentication is NOT DONE: AccessRights = `EEEEh` (read, write, read&write, and change access rights all free).

8. Write the NDEF File fields using ISO commands (SELECT FILE + UPDATE BINARY) or native commands (DESFire WriteData):
   - a. NLEN = `0000h`.
   - b. NDEF Message field = empty.

#### 6.5.2 READ/WRITE Formatting Procedure

The READ/WRITE formatting procedure is a combination of the two procedures below, in order:

1. The INITIALISED formatting procedure (see section 6.5.1), then
2. The transition from INITIALISED to READ/WRITE (see [NFCT4TV2]).

---

## 7 Additional Features

This chapter describes additional features that the MIFARE DESFire MAY support. Even when implementing these features, the MIFARE DESFire formatted as Type 4 Tag SHALL remain compatible with [NFCT4TV2].

### 7.1 Several NDEF Files

An NDEF Tag Application MAY contain more than one NDEF File. When more than one NDEF File is present, the CC File contains more than one NDEF File Control TLV.

Up to 14 different NDEF Files MAY be contained inside the NDEF Tag Application with ISO FID in the range `E104h` to `E10Fh`, or equal to `E100h` or `E101h`. ISO FID `E103h` is used by the CC File. ISO FID `E102h` is reserved (see [NFCT4TV2]).

The ISO FID for NDEF Files and Proprietary Files SHALL be unique inside the MIFARE DESFire.

### 7.2 Several NDEF Messages and Proprietary Data Inside the Same NDEF File

An NDEF File inside an NDEF Tag Application MAY contain more than one NDEF Message and proprietary data.

For example, an NDEF Tag Application may have one NDEF File containing three NDEF Messages and a block of proprietary data between NDEF Message 2 and NDEF Message 3. Information about the additional NDEF Messages (i.e. NDEF Message 2 and NDEF Message 3) and the proprietary data block may be stored inside the first three NDEF records of NDEF Message 1.

The CC File and the NLEN field do not provide any information about NDEF Message 2, NDEF Message 3 or the proprietary data block. The NLEN field contains only the length of NDEF Message 1.

### 7.3 Proprietary Files

The technical specification [NFCT4TV2] provides the capability to define Proprietary Files that contain proprietary data using the Proprietary File Control TLV inside the CC File.

Up to 13 different Proprietary Files MAY be contained inside the NDEF Tag Application with ISO FID in the range `E104h` to `E10Fh`, or equal to `E100h` or `E101h`. ISO FID `E103h` is used by the CC File. ISO FID `E102h` is reserved (see [NFCT4TV2]).

The ISO FID of NDEF Files and Proprietary Files SHALL be unique inside the MIFARE DESFire.

---

## 8 Annex: Examples

In the examples below, each command and response is written in hexadecimal format. The top-left byte of each command and response is sent first.

The native MIFARE DESFire commands and responses are sent encapsulated inside the "case 4" ISO/IEC 7816-4 message structure (see section 3.13 of [MFDESEV1]).

### 8.1 Example of INITIALISED Formatting Procedure

This example shows how the INITIALISED Formatting Procedure (see section 6.5.1) may be implemented. As a precondition the MIFARE DESFire is formatted with the FormatPICC command, and the PICC master key settings values are equal to the default settings.

**Step 1.** MIFARE DESFire SelectApplication with AID = `000000h` (PICC level)

```
Command: 90 5A 00 00 03 00 00 00 00h
```

**Step 2.** MIFARE DESFire CreateApplication using the default AID `000001h`, key settings = `0Fh`, NumOfKeys = `01h`, File-ID = `10E1h`, DF-name = `D2760000850101`

```
Command: 90 CA 00 00 0E 01 00 00 0F 21 10 E1 D2 76 00 00 85 01 01 00h
```

**Step 3.** MIFARE DESFire SelectApplication (select the previously created application)

```
Command: 90 5A 00 00 03 01 00 00 00h
```

**Step 4.** MIFARE DESFire CreateStdDataFile with FileNo = `01h` (CC File DESFire FID), ISO FileID = `E103h`, ComSet = `00h`, AccessRights = `EEEEh`, FileSize >= `00000Fh`

```
Command: 90 CD 00 00 09 01 03 E1 00 00 E0 0F 00 00 00h
```

**Step 5.** MIFARE DESFire WriteData to write the CC File content with CCLEN = `000Fh`, Mapping Version = `20h`, MLe = `003Ah`, MLc = `0034h`, and NDEF File Control TLV: T=`04h`, L=`06h`, V=`E1 04` (NDEF ISO FID = `E104h`) `08 00` (NDEF File size = 2048 bytes) `00` (free read access) `00` (free write access)

```
Command: 90 3D 00 00 16 01 00 00 00 0F 00 00 00 0F 20 00 3A 00 34 04 06 E1 04 08 00 00 00 00h
```

**Step 6.** MIFARE DESFire CreateStdDataFile with FileNo = `02h` (NDEF File DESFire FID), ISO FileID = `E104h`, ComSet = `00h`, AccessRights = `EEE0h`, FileSize = `000800h` (2048 bytes)

```
Command: 90 CD 00 00 09 02 04 E1 00 E0 EE 00 08 00 00h
```

**Step 7.** MIFARE DESFire WriteData to write the NDEF File content with NLEN = `0000h` and no NDEF Message

```
Command: 90 3D 00 00 09 02 00 00 00 02 00 00 00 00 00h
```

### 8.2 MIFARE DESFire EV1 GetVersion Using Wrapping of Native DESFire APDUs

The Card Identification Procedure (see section 2.2) requires the MIFARE DESFire EV1 GetVersion command to retrieve the Software Major Version and the Software Storage Size.

Notation: `XX` = generic byte with no relevant meaning; `SW` = Software Major Version byte; `SS` = Software Storage Size code.

**GetVersion command 1**

```
Command:           90 60 00 00 00h
Expected Response: XX XX XX XX XX XX XX 91 AFh
```

**GetVersion command 2**

The Storage Size code (`SS`) indicates the storage size: `1Ah` = 8192 bytes, `18h` = 4096 bytes, `16h` = 2048 bytes.

```
Command:           90 AF 00 00 00h
Expected Response: XX XX XX SW XX SS XX 91 AFh
```

**GetVersion command 3**

```
Command:           90 AF 00 00 00h
Expected Response: XX XX XX XX XX XX XX XX XX XX XX XX XX 91 00h
```

---

## 9 Annex: READ-ONLY and DESFire READ-ONLY State Comment

In READ-ONLY and DESFire READ-ONLY state it is possible to perform the operations below using the PICC or NDEF Tag Application master key (see [MFDESEV1] for details). For this reason it is RECOMMENDED to keep both keys secret.

Permitted operations with prior PICC master key authentication:

- PICC Format,
- Create/DeleteApplication, and
- ChangeKeySettings.

Permitted operations with prior application master key authentication:

- Create/DeleteFile, and
- ChangeKeySettings.

The previous operations allow the change of state of the MIFARE DESFire even when it is in READ-ONLY or DESFire READ-ONLY state. For instance a formatted MIFARE DESFire can be re-initialized as NFC Forum Type 4 Tag using the FormatPICC command and the formatting procedure described in section 6.5.
