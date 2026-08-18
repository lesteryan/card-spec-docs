---
title: OpenPGP Smart Card Application Specification
standard: OpenPGP Card
version: "2.2"
publisher: OpenPGP Working Group (Achim Pietig)
topic: OpenPGP application on ISO smart card operating systems
---

# OpenPGP Smart Card Application Specification v2.2

## 1 Introduction

This functional specification describes the OpenPGP application based on the functionality of ISO smart card operating systems. In principle it defines the interface of the application between card and terminal, in this context the OpenPGP software with a standard card reader on PC/SC basis.

The solution takes care of:

- Use of international standards
- Avoiding of patents
- Free usage under GNU General Public License
- Independence from specific smart card operating systems (second source)
- Easy enhancement for future functionality
- International use

Consequently this specification does not deal with the description of the global commands and data fields of the card, the security functions generally provided by the card, any features that apply to more than one application, such as transmission protocols, nor with the description of the general mechanical and electrical characteristics of the card.

In particular, the specification provides a detailed description of the data objects directly related to the applications and their respective content formats. Contents of the application data are only prescribed if they represent a constant factor of the application.

Besides the definitions in this specification a card may support any other protocols, commands, data and variants. However, the OpenPGP application (e.g. GnuPG) should use only the defined features in this specification to be compatible to different implementations.

The encoding values mentioned in the specification are stated in hexadecimal form, unless otherwise indicated.

### 1.1 Definition of Abbreviations

| Abbreviation | Meaning |
|---|---|
| AC | Access Condition |
| AID | Application IDentifier |
| ATR | Answer To Reset |
| AUT | AUThentication |
| BCD | Binary Coded Decimal |
| CLA | CLAss byte |
| CRT | Control Reference Template |
| DEC | DECipher |
| DF | Dedicated File |
| DIR | DIRectory |
| DO | Data Object |
| DSI | Digital Signature Input |
| ECDSA | Elliptic Curve Digital Signature Algorithm |
| EF | Elementary File |
| FCI | File Control Information |
| FCP | File Control Parameter |
| FID | File IDentifier |
| INS | INStruction byte |
| LCS | Life Cycle Status |
| MF | Master File |
| OS | Operating System |
| PK | Public Key |
| PW | PassWord |
| RC | Resetting Code |
| RFU | Reserved for Future Use |
| RSA | Rivest-Shamir-Adleman |
| SE | Security Environment |
| SIG | SIGnature |
| SK | Secret Key |
| SM | Secure Messaging |
| SSC | Send Sequence Counter |
| URL | Uniform Resource Locator |
| UTF-8 | UCS Transformation Format 8 (compatible with 7-bit US-ASCII for characters < 80) |

## 2 General Requirements

The OpenPGP application is designed to run under several ISO-compatible card operating systems. The application can be developed on various chips and from different manufacturers. For all implementations, the following requirements should be fulfilled.

**Card:**

- The OpenPGP application does evaluate Historical bytes for 'Card capabilities'. For that reason the card shall provide a 'DO Historical bytes'.
- As single transmission protocol any ISO protocol is allowed. T=1 is preferred for cards with contacts (chaining support, extended length). The card may support different transmission protocols.
- High speed modes are requested (maximum as possible for the chip).
- Extended length (Lc and Le) fields are recommended. The card shall announce this feature in 'Card capabilities'. If Extended length is not supported, the card shall support command chaining and/or GET RESPONSE for large command/response data.

**Reader (informative):**

- A common driver (CCID, PC/SC or CT-API) shall be supported. The driver should be available for several platforms (e.g. Win32, Linux, Macintosh). T=1 and T=0 shall be supported for cards with contacts.
- High-Speed protocols should be supported.
- Extended length shall be supported.

### 2.1 Limitations in This Version

This version of the OpenPGP application has some restrictions in the terminal application and also in the card. The main reason is that actual cards and card readers do not support all requirements.

**Terminal application:**

- ECDSA and DSA are not supported (only RSA algorithm is used for all functions)

**Card:**

- High-Speed protocol may not be supported (terminal assumes standard values of ISO in that case)
- RSA is the only defined algorithm (minimum 1024 bit). EN 14890 recommends ECDSA as the preferred algorithm for signature cards in the future. RSA should be used as a fall-back algorithm. In a couple of years most smart cards will be available for ECDSA and it is highly recommended to add this algorithm to the OpenPGP specification (RFC 4880).

**Card reader:**

- High-Speed protocol may not be supported (terminal assumes standard values of ISO in that case).

## 3 Directory Structure

The following gives an overview of the directory and data objects which are relevant to the OpenPGP application. Security related data (e.g. keys, passwords) are stored in accordance to the used OS (files, data objects or other).

```
MF (Master File, 3F00)
├── EF DIR (Directory, 2F00)
└── DF OpenPGP (Directory with AID)
    ├── Local Passwords
    ├── Signature Counter
    ├── Secure messaging keys
    ├── Application DOs
    ├── Private Keys (Sig, Dec, Aut)
    ├── Fingerprints (Sig, Dec, Aut)
    └── Application DOs
```

## 4 Directory and Data Objects of the OpenPGP Application

The DF_OpenPGP directory and the data objects contained therein constitute the OpenPGP application. On the card several other applications may exist in specific Dedicated Files (DF). Because the application supports cards without Master File (MF), no data outside the OpenPGP application are addressed.

### 4.1 Data Files and Objects in the MF or Other DFs

The OpenPGP application uses its own set of data, including keys and passwords. No files/data in the MF or other DFs are needed for the application. However the operating system may store common data, like passwords, sharable in the card and use them for several applications.

#### 4.1.1 EF_DIR

This optional file under the MF (file identifier: `2F00`) may contain one or several application templates and/or application identifiers as defined in ISO/IEC 7816-4. The data file is not requested and evaluated by the OpenPGP application, but may be used to declare the application to 3rd parties. The following entries should be added in that case:

- Application Identifier (tag `4F`), only the significant values should be used (6 bytes = `D27600012401`)
- Application label (tag `50`), the application label should contain the following UTF-8 encoded text: OpenPGP

Example: An entry in EF_DIR is an application template (Tag `61`) in most cases. The template is stored in a record or is appended to a previous template in case of a binary structure of the EF_DIR. An entry has the content:

```
61 11 4F 06 D27600012401 50 07 'OpenPGP'
```

#### 4.1.2 DF_OpenPGP

The directory of the OpenPGP application is stored anywhere in the card. It has no fixed File Identifier (FID), so it is easy to integrate the application in any existing context. The FID (if needed) can be chosen by the card manufacturer or any other party. In the directory all data objects of the application are accessible. The OpenPGP application can be selected with a SELECT FILE command directly after a Reset of a card. The SELECT FILE command may return FCPs (File Control Parameter), but the OpenPGP application in the terminal will not evaluate them.

##### 4.1.2.1 Application Identifier (AID)

The OpenPGP application is selectable by a unique application identifier (see SELECT FILE). The AID has a length of 16 bytes (dec.) and is coded in the following way. The AID is unique for each card and it is recommended to integrate this value in certificates, e.g. for client/server authentication. The RID in the AID is registered by FSF Europe e.V.

| Field | Coding | Length (dec.) | Description |
|---|---|---|---|
| RID | `D2 76 00 01 24` | 5 | Registered application provider identifier (unique identification of FSFE), ISO 7816-5 |
| Application | xx | 1 | Indication of the application (OpenPGP) |
| Version | xx xx | 2 | Version number of the application |
| Manufacturer | xx xx | 2 | Unique code for the manufacturer of the application (card) |
| Serial number | xx xx xx xx | 4 | Unique serial number |
| RFU | `00 00` | 2 | Reserved for Future Use |

**Application** -- This value (1 byte binary) specifies the application. The following values are defined:

- `01` = OpenPGP application (standard)
- `02` = SmartChess
- All others = Reserved

**Version** -- The version number (2 bytes, BCD) gives information about the current status of the application. Examples: 1.0 = `01 00`, 2.1 = `02 01`, 11.7 = `11 07`.

**Manufacturer** -- To identify a card in open networks and for the purpose of Log-In, it is necessary to have unique application numbers. Every card manufacturer or personaliser has a unique address. This manufacturer identification is controlled by FSF Europe e.V. and given to every interested manufacturer for free. The 2 bytes are coded binary and the values `0000` and `FFFF` are reserved for test purposes.

**Serial Number** -- Each OpenPGP application on a card from a manufacturer/personaliser has a unique serial number. The number is 4 bytes long (binary) and has the format MSB..LSB. It should start with `00 00 00 01` for the first card.

### 4.2 User Verification in the OpenPGP Application

The OpenPGP application uses two local passwords for user verification, called PW (PW1 with 6 characters minimum and PW3 with 8 characters minimum). PW1 is also called user-password and PW3 admin-password. PW1 (user) is the password used for signing and decryption operations, PW3 (admin) is the security officer's password. PW1 is needed for everyday use of the card, while PW3 is used to manage the card.

The format of the PWs is UTF-8 (case sensitive), the maximum length supported by the card for each PW is declared in the 'PW maximum length' DO. Only the relevant bytes are used in the PW commands, no fillers or paddings are added. The storage of the PWs is dependent on the card OS, global PWs (used by other applications as well) may be used but mapped to the application as local. PW1 is used as access condition for the command PSO:CDS, PSO:DEC, INT-AUT, GET DATA and PUT DATA. The command PSO:CDS uses PW1 in a different mode than the other commands. The OpenPGP application uses PW3 as access condition for the commands RESET RETRY COUNTER, PUT DATA and GENERATE ASYMMETRIC KEY PAIR. All PWs use an error counter with an initial value of 3. This error counter is readable with GET DATA. After correctly verifying the PW, the access status of the corresponding PW remains valid up to a RESET of the card, a SELECT FILE to a different DF or an internal resetting by specific commands.

If the card is delivered without personalisation and/or PW letter, then a default content is assumed: PW1 = `"123456"` (6 bytes, `313233343536`); PW3 = `"12345678"` (8 bytes, `3132333435363738`). It is highly recommended that the card holder changes these values.

#### 4.2.1 Resetting Code

If, for example, the card is issued by an authority or company, the users will get a complete personalised card with keys and password. The user should be able to work with the card, but is not permitted to change card data like keys and DOs under control of the issuer. He must know his user-password (PW1), but is not aware of the admin-password (PW3). To reset PW1 in the case of a blocked error counter, a special Resetting Code (RC) is introduced. The issuer should give the RC to the user together with his password.

The Resetting Code has the same format as the password and is stored in a DO `RC`. The maximum length is announced in PW Status bytes, the minimum length is 8 bytes. The Resetting Code can be used within the command RESET RETRY COUNTER instead of the admin-password (PW3). It is only valid for resetting PW1. By default DO `RC` is empty and the related error counter is zero, so it cannot be used. The Resetting Code has an error counter with an initial value of 3. This error counter is readable with GET DATA. The DO `RC` can be set to any value with a PUT DATA command after correct verification of the admin-password (PW3), the error counter then is set to 3.

### 4.3 Data Objects (DO)

To keep the interface to terminals simple and for the reason to integrate the OpenPGP application in different card OS, all relevant data elements for the application are stored as data objects. Terminals can run the application only with the SELECT FILE, GET DATA, PUT DATA and cryptographic commands. Changing of any file identifier, short file identifier, file type or file structure has no influence on the terminal interface. DOs are stored in a TLV (Tag, Length, Value) format, whenever possible definitions of ISO (e.g. 7816-6) are used.

#### 4.3.1 DOs for GET DATA

The following DOs shall be supported by the GET DATA command. Simple DOs (S) return only the value with GET DATA. Constructed DOs (C) are returned including their tag and length.

| Tag | Type | Description |
|---|---|---|
| `4F` | S | Application identifier (AID), 16 bytes (ISO 7816-4) |
| `5E` | S | Login data, max. 254 bytes (binary, proprietary) |
| `5F50` | S | Uniform resource locator (URL, as defined in RFC 1738), up to 254 bytes |
| `5F52` | S | Historical bytes, up to 15 bytes, according to ISO 7816-4. Card capabilities shall be included. |
| `65` | C | Cardholder Related Data |
| `5B` | S | Name (up to 39 bytes, according to ISO/IEC 7501-1) |
| `5F2D` | S | Language preferences, max. 8 bytes (according to ISO 639) |
| `5F35` | S | Sex, 1 byte (according to ISO 5218) |
| `6E` | C | Application Related Data |
| `C0` | S | Extended capabilities, 10 bytes, Flag list |
| `C1` | S | Algorithm attributes signature (1 byte Algorithm ID per RFC 4880, further bytes depending on algorithm) |
| `C2` | S | Algorithm attributes decryption |
| `C3` | S | Algorithm attributes authentication |
| `C4` | S | PW Status Bytes (7 bytes, binary) |
| `C5` | S | Fingerprints (60 bytes, 20 bytes each for Sig, Dec, Aut) |
| `C6` | S | List of CA-Fingerprints (60 bytes, 20 bytes each) |
| `CD` | S | List of generation dates/times of public key pairs, 12 bytes binary (4 bytes Big Endian each for Sig, Dec, Aut; seconds since Jan 1, 1970) |
| `7A` | C | Security support template |
| `93` | S | Digital signature counter (3 bytes binary, ISO 7816-4) |
| `7F21` | C | Cardholder certificate (e.g. X.509 for the AUT-key) |

**PW Status Bytes (`C4`):**

- 1st byte: `00` = PW1 (no. 81) only valid for one PSO:CDS command; `01` = PW1 valid for several PSO:CDS commands
- 2nd byte: max. length of PW1 (user)
- 3rd byte: max. length of Resetting Code (RC) for PW1
- 4th byte: max. length of PW3 (admin)
- Bytes 5-7: Error counter of PW1, RC and PW3. If `00` then the corresponding PW/RC is blocked. Incorrect usage decrements the counter, correct verification sets to default value = `03`.

#### 4.3.2 DOs for PUT DATA

The following DOs are supported by the PUT DATA command:

| Tag | Description |
|---|---|
| `4D` | Extended Header list (used for key import), uses: `7F48` (Cardholder private key template), `5F48` (Cardholder private key) |
| `5B` | Name |
| `5E` | Login data |
| `5F2D` | Language preferences |
| `5F35` | Sex |
| `5F50` | Uniform resource locator (URL) |
| `7F21` | Cardholder certificate |
| `C1` | Algorithm attributes signature |
| `C2` | Algorithm attributes decryption |
| `C3` | Algorithm attributes authentication |
| `C4` | 1st PW Status Byte (1 byte binary): `00` = PW1 only valid for one PSO:CDS; `01` = PW1 valid for several |
| `C7` | Fingerprint (20 bytes) for signature key, format per RFC 4880 |
| `C8` | Fingerprint (20 bytes) for decryption key |
| `C9` | Fingerprint (20 bytes) for authentication key |
| `CA` | 1st CA-Fingerprint in list (20 bytes) |
| `CB` | 2nd CA-Fingerprint in list (20 bytes) |
| `CC` | 3rd CA-Fingerprint in list (20 bytes) |
| `CE` | Generation date/time of signature key (4 bytes Big Endian, format per RFC 4880) |
| `CF` | Generation date/time of decryption key (4 bytes Big Endian) |
| `D0` | Generation date/time of authentication key (4 bytes Big Endian) |
| `D1` | Optional SM-Key-ENC for cryptogram (24 bytes for Triple-DES, 16 bytes for AES) |
| `D2` | Optional SM-Key-MAC for cryptographic checksum (24 bytes for Triple-DES, 16 bytes for AES) |
| `D3` | Resetting Code, 0 or 8-xx bytes, binary |
| `D5` | Optional DO for PSO:DEC with AES (32 bytes for AES256, 16 bytes for AES128) |
| `F4` | Optional container for both SM keys (ENC and MAC) with Tags D1 and D2 |

#### 4.3.3 DOs in Detail

##### 4.3.3.1 Private Use

These optional DOs can be used by the card holder, administrator or any application for proprietary data (e.g. password list). The difference between the DOs are the access conditions. The presence of these DOs is announced in Extended capabilities.

##### 4.3.3.2 Name

This interindustry data element consists of up to 39 bytes, each byte is a character from ISO 8859-1 (Latin 1) alphabet. The data element consists of surname (e.g. family name and given name(s)) and forename(s) (including name suffix, e.g., Jr. and number). Each item is separated by a `<` filler character (`3C`), the family- and fore-name(s) are separated by two `<<` filler characters.

##### 4.3.3.3 Language Preferences

This data element consists of 1 to 4 pairs of bytes (e.g. 2 bytes or 6 bytes) with coding according to ISO 639-1, ASCII lower case (e.g. de = german; en = english; nl = dutch; fr = french). At least one entry (2 bytes) should be present, the first entry has highest priority.

##### 4.3.3.4 Sex

This data element of 1 byte (binary) represents the 'Sex' of a person according to ISO 5218:

| Value | Meaning |
|---|---|
| `31` | Male |
| `32` | Female |
| `39` | Not announced |

##### 4.3.3.5 Extended Capabilities

The Extended capabilities consists of 10 bytes with the following meaning:

**Byte 1 (flag table):**

| Bit | Meaning |
|---|---|
| b8 | Secure Messaging supported |
| b7 | Support for GET CHALLENGE |
| b6 | Support for Key Import |
| b5 | PW1 Status byte changeable (DO C4 available for PUT DATA) |
| b4 | Support for Private use DOs (`0101`-`0104`) |
| b3 | Algorithm attributes changeable with PUT DATA |
| b2 | RFU |
| b1 | RFU |

**Remaining bytes:**

| Byte | Description |
|---|---|
| 02 | Secure Messaging Algorithm: `00` = Triple-DES (168 bit), `01` = AES (128 bit) |
| 03-04 | Maximum length of a challenge (unsigned integer, MSB...LSB) |
| 05-06 | Maximum length of Cardholder Certificate (DO `7F21`) |
| 07-08 | Maximum length of command data |
| 09-0A | Maximum length of response data |

##### 4.3.3.6 Algorithm Attributes

This DO announces information related to the supported algorithm of the card. The terminal shall use this information for the key import functionality (if available).

The content of the DO is optionally changeable (announced in Extended capabilities) with PUT DATA. This is useful if the card supports several algorithms or different key length. The attributes can be changed independent for each key.

**RSA format:**

| Byte | Description |
|---|---|
| 01 | Algorithm ID (RFC 4880): `01` = RSA (Encrypt or Sign) |
| 02-03 | Length of modulus n in bit (e.g. 1024 bit = `0400`), binary |
| 04-05 | Length of public exponent e in bit (e.g. 32 bit = `0020`), binary |
| 06 | Format of private key: `00` = standard (e, p, q); `01` = standard with modulus (n); `02` = crt (Chinese Remainder Theorem); `03` = crt with modulus (n) |

##### 4.3.3.7 Private Key Template

If the card supports key import (see Extended Capabilities), the terms of the corresponding private key are coded in the following way. The key import uses a PUT DATA command with odd INS (`DB`) and an Extended header list (DO `4D`) as described in ISO 7816-8.

The DOs in the Extended Header list start with a Control Reference Template (CRT) of the referenced key:

- Digital signature: `B6 00` (Tag, Length)
- Confidentiality: `B8 00`
- Authentication: `A4 00`

Structure of the Extended Header list for RSA key import:

```
4D xx    Extended Header list
  B6|B8|A4 00    Control Reference Template
  7F48 xx        Cardholder private key template
    91 xx        Public exponent: e (standard and crt)
    92 xx        Prime1: p (standard and crt)
    93 xx        Prime2: q (standard and crt)
    94 xx        PQ: 1/q mod p (crt only)
    95 xx        DP1: d mod (p - 1) (crt only)
    96 xx        DQ1: d mod (q - 1) (crt only)
    97 xx        Modulus: n (optional for standard and crt)
  5F48 xx        Concatenation of key data as defined in DO 7F48
```

The card shall accept `65537` dec. (`10001`) as value for e.

#### 4.3.4 Length Field of DOs

According to ISO 7816-4 the length field in TLV-structures has the following format:

| Number of bytes | First byte | Second byte | Third byte | Value (dec.) |
|---|---|---|---|---|
| 1 | `00`-`7F` | -- | -- | 0-127 |
| 2 | `81` | `00`-`FF` | -- | 0-255 |
| 3 | `82` | `00`-`FF` | `00`-`FF` | 0-65535 |

## 5 Security Architecture

All commands and data of a smart card are under control of the security of the card operating system. ISO defines mechanisms, attributes (e.g. in FCP) and environments for security purposes. The OpenPGP application does not evaluate security related items of a card. This chapter is informative for the card developer and defines the access conditions for all commands and data objects of the application in a common way.

Private keys and passwords cannot be read from the card with any command or function. Commands and data have access conditions to be fulfilled.

**Access conditions for relevant commands:**

| Command | Access condition |
|---|---|
| SELECT FILE | Always |
| GET DATA | Various (depending on Data Objects) |
| VERIFY | Always (version >= 2.0) |
| CHANGE REFERENCE DATA | VERIFY of corresponding PW |
| RESET RETRY COUNTER | VERIFY of PW3 or Resetting Code |
| PUT DATA | Various (depending on Data Objects) |
| GENERATE ASYMMETRIC KEY PAIR | Always (read pub-key); VERIFY of PW3 (generate key-pair) |
| PSO: COMPUTE DIGITAL SIGNATURE | VERIFY of PW1 (No. 81) |
| PSO: DECIPHER | VERIFY of PW1 (No. 82) |
| INTERNAL AUTHENTICATE | VERIFY of PW1 (No. 82) |
| GET CHALLENGE | Always |
| TERMINATE DF | VERIFY of PW3 or Always if blocked |
| ACTIVATE FILE | Various |

**Access conditions for Data Objects:**

| Data Object | READ | WRITE |
|---|---|---|
| Private use (`0101`) | Always | Verify PW1 (No. 82) |
| Private use (`0102`) | Always | Verify PW3 |
| Private use (`0103`) | Verify PW1 | Verify PW1 (No. 82) |
| Private use (`0104`) | Verify PW3 | Verify PW3 |
| AID (`4F`) | Always | Personalisation only |
| Login data (`5E`) | Always | Verify PW3 |
| Name (`5B`) | Always | Verify PW3 |
| Language preference (`5F2D`) | Always | Verify PW3 |
| Sex (`5F35`) | Always | Verify PW3 |
| URL (`5F50`) | Always | Verify PW3 |
| Historical bytes (`5F52`) | Always | Personalisation only |
| Card holder private key (`5F48`) | Never | Verify PW3 |
| Cardholder certificate (`7F21`) | Always | Verify PW3 |
| DS-Counter (`93`) | Always | Internal Reset during key generation |
| Extended capabilities (`C0`) | Always | Personalisation only |
| Algorithm attributes (`C1`-`C3`) | Always | Verify PW3 |
| PW1 Status bytes (`C4`) | Always | Verify PW3 (only 1st byte changeable) |
| Fingerprints (`C5`, `C7`-`C9`) | Always | Verify PW3 |
| CA-Fingerprints (`C6`, `CA`-`CC`) | Always | Verify PW3 |
| Generation date/time (`CD`-`D0`) | Always | Verify PW3 |
| SM-Key-ENC (`D1`) | Never | Verify PW3 |
| SM-Key-MAC (`D2`) | Never | Verify PW3 |
| Resetting Code (`D3`) | Never | Verify PW3 |
| SM-Key-Container (`F4`) | Never | Verify PW3 |

In case that the card supports Secure Messaging, a correct command in SM mode is equivalent with reaching the access condition for PW3 (VERIFY PW3).

## 6 Historical Bytes

Historical bytes are part of the ATR (Answer To Reset) from a card, the 'format byte (T0)' indicates the presence of Historical bytes in bits 1-4, according to ISO 7816-3. An alternative way of reading Historical bytes is a special DO with the Tag `5F52`. The OpenPGP application uses this DO.

The DO 'Historical bytes' (`5F52`) can be read with the GET DATA command from within the OpenPGP card application.

The first Historical byte is the "category indicator byte". If the category indicator byte is set to `00`, `10` or `80`, then the format is according to ISO. The OpenPGP application assumes a category indicator byte set to `00`.

If the first Historical byte is set to `00`, then the remaining Historical bytes consist of optional consecutive COMPACT-TLV data objects followed by a mandatory status indicator (the last three bytes, not in TLV).

The COMPACT-TLV format has a Tag in the first nibble of a byte (bit 5-8) and a length in the second nibble (bit 1-4). For the OpenPGP application only a TL with `73` is relevant. It announces a DO 'Card capabilities' with 3 bytes.

The last 3 bytes of the Historical bytes are a status indicator byte and two processing status bytes SW1/SW2 (normally `9000`).

**Status indicator byte values:**

| Value | Meaning |
|---|---|
| `00` | No information given. Card does not offer life cycle management, commands TERMINATE DF and ACTIVATE FILE are not supported. |
| `03` | Initialisation state. OpenPGP application can be reset to default values with an ACTIVATE FILE command. |
| `05` | Operational state (activated). Card supports life cycle management, commands TERMINATE DF and ACTIVATE FILE are available. |

### 6.1 Card Capabilities

This interindustry data element consists of three software function tables (1 byte each) according to ISO 7816-4. For the OpenPGP application only the third table (byte 3) is relevant.

**Command chaining, length fields and logical channels (third byte):**

| Bit | Meaning |
|---|---|
| b8 | Command chaining |
| b5 | Extended Lc and Le fields |
| b4-b3 | Maximum number of logical channels |
| b2 | Logical channel number assignment |

## 7 Commands

The OpenPGP application is based on the functionality of ISO 7816-4, -8 and -9.

### 7.1 Usage of ISO Standard Commands

| Command | INS | P1/P2 | Comment |
|---|---|---|---|
| SELECT FILE | `A4` | `04 00` | AID = 1-16 Byte (partial AID is recommended) |
| GET DATA | `CA` | Tag | Fully supported for defined DOs |
| VERIFY | `20` | `00`/`FF` `81`/`82`/`83` | Local PW1 or PW3 |
| CHANGE REFERENCE DATA | `24` | `00 81`/`83` | Change of PW1 or PW3 |
| RESET RETRY COUNTER | `2C` | `00`/`02` `81` | Resets retry counter of PW1 and sets new value |
| PUT DATA | `DA`/`DB` | Tag/`3FFF` | Fully supported for defined DOs |
| GENERATE ASYMMETRIC KEY PAIR | `47` | `80`/`81` `00` | P1=80: Generation; P1=81: Reading of public key |
| PSO: COMPUTE DIGITAL SIGNATURE | `2A` | `9E 9A` | Hash or DigestInfo input, digital signature in response |
| PSO: DECIPHER | `2A` | `80 86` | Padding indicator + cryptogram input, plain data in response |
| INTERNAL AUTHENTICATE | `88` | `00 00` | Authentication input, signature in response |
| GET RESPONSE | `C0` | `00 00` | Used for long responses |
| GET CHALLENGE | `84` | `00 00` | Random number generation (optional) |
| TERMINATE DF | `E6` | `00 00` | Puts application into termination/initialisation state |
| ACTIVATE FILE | `44` | `00 00` | Resets all values to default |

### 7.2 Commands in Detail

#### 7.2.1 SELECT FILE

With this command the OpenPGP application in the terminal selects the corresponding application on the card. Only the significant bytes of the AID are presented in the command data.

| Field | Value |
|---|---|
| CLA | `00` |
| INS | `A4` |
| P1 | `04` |
| P2 | `00` |
| Lc | `06` |
| Data | `D2 76 00 01 24 01` |
| Le | `00` (optional) |
| Response | FCI or empty |

#### 7.2.2 VERIFY

The VERIFY command is used to check the correct password given in the command data and set an appropriate access status for the relevant password.

- P1 = `00` with password data: verifies the password
- P1 = `00` without data (Lc empty): returns actual access status (`9000` if verified, `63CX` with X = retries remaining)
- P1 = `FF` without data: resets the addressed password to status 'not verified'

PW1 with P2 = `81` sets the access conditions for PSO:CDS command only. PW1 with P2 = `82` sets the access condition for other functions.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `20` |
| P1 | `00`/`FF` |
| P2 | `81` (PW1) or `82` (PW1) or `83` (PW3) |
| Lc | xx (min. `06` for PW1, min. `08` for PW3, max. see DO `C4`) |
| Data | Corresponding PW or absent |
| Le | Empty |

#### 7.2.3 CHANGE REFERENCE DATA

With this command the passwords of the application can be changed. The actual PW is part of the command data and will be verified first by the card.

| Field | Value |
|---|---|
| CLA | `00`/`0C`/`10`/`1C` |
| INS | `24` |
| P1 | `00` |
| P2 | `81` (PW1) or `83` (PW3) |
| Data | Actual PW + New PW |

#### 7.2.4 RESET RETRY COUNTER

With this command the error counter and the value of PW1 can be reset. RESET RETRY COUNTER can be used after correct presentation of PW3 (P1 = `02`) or by presenting the Resetting Code (DO `D3`) in the command data (P1 = `00`).

| Field | Value |
|---|---|
| CLA | `00`/`0C`/`10`/`1C` |
| INS | `2C` |
| P1 | `00`/`02` |
| P2 | `81` (PW1) |
| Lc | xx (min. `06` for PW1) |
| Data | New PW (P1=`02`) or Resetting Code + New PW (P1=`00`) |

#### 7.2.5 GET DATA

With this command DOs can be read from the card. The Tag (simple or constructed) is given in P1/P2 (e.g. `5F50` for URL or `006E` for Application Related Data). For simple DOs only the value is in the response field. For constructed DOs all values returned are encapsulated with Tag/Length.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `CA` |
| P1 | xx (`00` if Tag has a length of only one byte) |
| P2 | xx (Tag) |
| Le | `00` |
| Response | Addressed data or DOs (maybe partially) |
| SW1-SW2 | `9000` or `61xx` or specific status bytes |

#### 7.2.6 PUT DATA

With this command DOs can be written to the card. For key import (ISO 7816-8) an Extended header list is supported with odd INS (`DB`), in that case P1/P2 has the value `3FFF`.

| Field | Value |
|---|---|
| CLA | `00`/`0C`/`10`/`1C` |
| INS | `DA`/`DB` |
| P1 | xx = `00` if Tag has length of one byte; `3F` for odd INS |
| P2 | xx (`FF` in case of odd INS) |
| Data | Addressed data or Extended header list |

An empty data field (Lc = 0) deletes the content of a DO with variable length but not the DO itself.

#### 7.2.7 GET RESPONSE

This command is needed under T=0 for some command cases and under any protocol for receiving long data that cannot be transmitted in one response.

| Field | Value |
|---|---|
| CLA | `00` |
| INS | `C0` |
| P1-P2 | `00 00` |
| Le | `00` (xx given in previous SW2) |
| SW1-SW2 | `9000` or `61xx` or specific status bytes |

#### 7.2.8 PSO: COMPUTE DIGITAL SIGNATURE

The hash value (ECDSA) or the DigestInfo is delivered in the data field of the command. The command is only possible after correct presentation of PW1 with No. 81. The command internally checks the PW1 Status byte DO (first byte); if the value is `00`, then the access condition (No. 81 of PW1) is reset and the PW has to be verified again.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `2A` |
| P1 | `9E` |
| P2 | `9A` |
| Lc | Length of subsequent data field |
| Data | Hash value or DigestInfo |
| Response | Digital signature |

**DSI format for RSA (PKCS #1 padding):**

```
00 | 01 | FF...FF | 00 | DigestInfo
     ^         ^        ^
 Block type    PS    Separator
```

In compliance with PKCS #1, the card checks that the DigestInfo is not longer than 40% of the length of the modulus.

**DSI for ECDSA:** The DSI consists of the hash value (20, 32 or 64 bytes). If the DSI is longer than the hash value, it is filled with leading zero bits by the card.

##### 7.2.8.1 Hash Algorithms

| Hash algorithm | Length of hash-code (dec.) |
|---|---|
| SHA-1 | 20 |
| RIPEMD-160 | 20 |
| SHA-224 | 28 |
| SHA-256 | 32 |
| SHA-384 | 48 |
| SHA-512 | 64 |

##### 7.2.8.2 DigestInfo for RSA

| Algorithm | OID | OID Hex |
|---|---|---|
| SHA-1 | 1.3.14.3.2.26 | `2B0E03021A` |
| RIPEMD-160 | 1.3.36.3.2.1 | `2B24030201` |
| SHA-224 | 2.16.840.1.101.3.4.2.4 | `608648016503040204` |
| SHA-256 | 2.16.840.1.101.3.4.2.1 | `608648016503040201` |
| SHA-384 | 2.16.840.1.101.3.4.2.2 | `608648016503040202` |
| SHA-512 | 2.16.840.1.101.3.4.2.3 | `608648016503040203` |

#### 7.2.9 PSO: DECIPHER

The command is used by the application as key decipherment service. The command can be used after correct presentation of PW1 (with No. 82) only.

For confidential document exchange: the key transport is organised by enciphering the content encryption key with the receiver's public key. The document enciphering is done with a symmetrical algorithm (e.g. AES). The card performs a key decryption applying the private key for decryption to the cryptogram.

By option the card supports the decryption of plain text with an AES-key stored in DO (`D5`).

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `2A` |
| P1 | `80` (Return plain value) |
| P2 | `86` (Enciphered data present) |
| Lc | Length of subsequent data field |
| Data | Padding indicator byte (`00` for RSA or `02` for AES) followed by cryptogram |
| Response | Plain data |

**RSA input format (PKCS#1):**

```
00 | 02 | Non-zero-random-bytes | 00 | Message
     ^            ^                  ^
 Block type       PS             Separator
```

**AES input:** Exactly 16 bytes after the padding indicator byte (`02`). A key shall be present in DO (`D5`).

#### 7.2.10 INTERNAL AUTHENTICATE

The INTERNAL AUTHENTICATE command can be used for Client/Server authentication. The input data shall be an Authentication Input (AI) compliant with PKCS#1, the card does an internal PKCS#1-padding and calculates a signature with the corresponding secret key for authentication. The command can be used after correct presentation of PW1 (with No. 82) only.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `88` |
| P1-P2 | `00 00` |
| Lc | Length of subsequent data field |
| Data | Authentication Input (AI). For RSA: Lc <= 0.4 * N (e.g. Lc <= 102 for 2048 bit modulus). For ECDSA: Hash value. |
| Response | Signature |

**PKCS#1 Padding for Authentication Input (RSA):**

```
00 | 01 | FF...FF | 00 | Authentication Input (AI)
```

The card calculates: sign(SKAut)[00 | 01 | PS | 00 | AI]

##### 7.2.10.1 Client/Server Authentication

This specification covers only the case where the card performs a digital signature computation applying the private key for authentication in an INTERNAL AUTHENTICATE command. The mechanism can be used with Secure Shell (SSH), PK Kerberos, SSL/TLS or WTLS. All these protocols use PKCS #1 padding format in the case of RSA.

If a process needs a certificate from the card that is not provided by OpenPGP (e.g. X.509), then it can be stored in the DO 'Cardholder certificate'.

#### 7.2.11 GENERATE ASYMMETRIC KEY PAIR

This command either initiates the generation and storing of an asymmetric key pair, or returns the public key of a previously generated/imported key pair. The card should use `65537` dec. (`10001`) as default value for e.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `47` |
| P1 | `80` = Generation of key pair; `81` = Reading of actual public key template |
| P2 | `00` |
| Data | CRT for relevant function |
| Response | Public key as a set of data objects |

**CRTs:** `B6 00` (Digital signature), `B8 00` (Confidentiality), `A4 00` (Authentication)

**Response DOs for RSA:**

```
7F49 xx    Set of public key data objects for RSA
  81 xx    Modulus (n)
  82 xx    Public exponent (e, e.g. 65537 dec.)
```

**Response DOs for ECDSA (not supported by OpenPGP yet):**

```
7F49 xx
  81 xx    Prime (p)
  82 xx    First coefficient (a)
  83 xx    Second coefficient (b)
  84 xx    Generator (PB)
  85 xx    Order (q)
  86 xx    Public key (PP = x * PB)
  87 xx    Co-factor
```

#### 7.2.12 GET CHALLENGE

This optional command generates a random number of the length given in Le. The maximum length is announced in Extended capabilities. The command is mandatory if the card supports Secure Messaging.

| Field | Value |
|---|---|
| CLA | `00` |
| INS | `84` |
| P1-P2 | `00 00` |
| Le | xx (`01`-`FF` for Short Le, `0001`-`FFFF` for Extended Le) |
| Response | Challenge with length xx |

#### 7.2.13 TERMINATE DF

This optional command sets the Life Cycle Status indicator to `03` and puts the card into initialisation state. No commands can be used except SELECT FILE (which returns status bytes `6285`). After a selection an ACTIVATE FILE command is possible.

The command is allowed after correct verification of PW3 or secure messaging (SM). If PW3 is blocked and SM is disabled, then TERMINATE can be used without access conditions.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `E6` |
| P1-P2 | `00 00` |

#### 7.2.14 ACTIVATE FILE

This optional command can be used to reset all values (DOs, Keys, PWs etc.) to their default values. The command has effect only if the life cycle status is in initialisation state (indicator byte = `03`). If used in operational state, it will end with `9000` but nothing will be changed.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `44` |
| P1-P2 | `00 00` |

### 7.3 Command Usage under Different I/O Protocols

For the OpenPGP application the T=1 protocol (ISO 7816-3) is recommended for cards with contacts. However other protocols are possible. The OpenPGP application is designed to run under every protocol (e.g. T=0, contactless). If contactless protocols (e.g. ISO 14443) are implemented, card and reader should support Secure Messaging to avoid data tracking 'over the air'.

### 7.4 Class Byte Definitions

| CLA | Meaning |
|---|---|
| `00` | Without SM (last or only command of a chain) |
| `0C` | With SM and header authentication (last or only command of a chain) |
| `10` | Without SM (command is not the last command of a chain) |
| `1C` | With SM and header authentication (command is not the last command of a chain) |

### 7.5 Secure Messaging

The OpenPGP application defines secure messaging with static keys in compliance with EN 14890. SM is optional and announced in Extended capabilities. SM is designed as a replacement of the Admin-PW (PW3) and can be used to change data objects online.

SM is defined for Triple-DES (168 bit key) or AES (128 bit key). The related keys are stored in DOs `D1` (SM Key-ENC) and `D2` (SM Key-MAC). By default the content is set to zero and SM will not work.

**SSC (Send Sequence Counter):** A command GET CHALLENGE with 8 bytes (3DES) or 16 bytes (AES) sets the SSC value in the card with the returned random. SSC is used for MACing only, encryption is done without SSC. `SSC + 1` is used for the next command APDU and `SSC + 2` for the response.

**Rules for SM usage:**

- For a command with even INS, command data is encrypted and capsulated in Tag `87` with padding indicator (`01`)
- For a command with odd INS, command data is encrypted and capsulated in Tag `85` without padding indicator
- Response data are encrypted and capsulated in Tag `87` with padding indicator (`01`)
- Commands with response have a protected Le-field (Tag `97`) in the command data
- Commands with response have a protected processing status (Tag `99`) in the response
- Commands without response have no processing status and/or MAC in the response field (SW1SW2 only)
- All SM-commands have at least an unencrypted MAC (Tag `8E`) in the command data field
- Encryption is done in CBC-Mode without SSC and with ICV = `00...00`
- MACing is done with SSC and ICV = `00...00`, for 3DES Retail-MAC-Mode and for AES CMAC-Mode

### 7.6 Logical Channels

The OpenPGP application does not use logical channels in this version. Channel number zero is assumed for all commands.

### 7.7 Command Chaining

If command data are too long for a single command, a card may provide command chaining (announced in card capabilities in the Historical bytes).

If chaining is used, the CLA is set to the appropriate value and the command data consist of the first block of the complete command data. The card stores the data block internally and waits for a follow-up command with the same INS/P1/P2. The length of a data field in a command with chaining bit should be equal to the maximum input buffer announced in Extended capabilities.

Chaining can be combined with Secure Messaging.

### 7.8 Life Cycle Management

ISO 7816 offers Life Cycle Status (LCS). A card can have a life cycle from 'creation state' to 'initialisation state' to 'operational state' (activated or deactivated) up to 'termination state'.

The solution for the OpenPGP application uses an application specific secondary state: the ACTIVATE FILE command resets all values in the card to their default values (user DOs empty, PWs to default values, keys/fingerprints empty etc.).

The transition is: operational state -> TERMINATE DF -> termination/initialisation state -> ACTIVATE FILE -> operational state (with default values).

This behaviour is optional and announced in the Life Cycle Status indicator in the Historical bytes.

### 7.9 Status Bytes

| SW1 | SW2 | Meaning |
|---|---|---|
| `61` | xx | Command correct, xx bytes available in response |
| `62` | `85` | Selected file in termination state |
| `63` | `CX` | Password not checked, X = number of further allowed retries |
| `65` | `81` | Memory failure |
| `67` | `00` | Wrong length (Lc and/or Le) |
| `68` | `81` | Logical channel not supported |
| `68` | `82` | Secure messaging not supported |
| `68` | `83` | Last command of the chain expected |
| `68` | `84` | Command chaining not supported |
| `69` | `82` | Security status not satisfied / PW wrong / PW not checked |
| `69` | `83` | Authentication method blocked / PW blocked (error counter zero) |
| `69` | `85` | Condition of use not satisfied |
| `69` | `87` | Expected SM data objects missing |
| `69` | `88` | SM data objects incorrect |
| `6A` | `80` | Incorrect parameters in the data field |
| `6A` | `82` | File or application not found |
| `6A` | `88` | Referenced data not found |
| `6B` | `00` | Wrong parameters P1-P2 |
| `6D` | `00` | Instruction (INS) not supported |
| `6E` | `00` | Class (CLA) not supported |
| `90` | `00` | Command correct |

## 8 Literature

- FprEN 419212-1, Application Interface for smart cards used as secure signature creation devices, Part 1: Basic services (2014)
- FprEN 419212-2, Application Interface for smart cards used as secure signature creation devices, Part 2: Additional services (2014)
- ISO/IEC 7816-3, Identification cards - Integrated circuit cards - Part 3: Cards with contacts: Electrical interface and transmission protocols (2006)
- ISO/IEC 7816-4, Identification cards - Integrated circuit cards - Part 4: Organization, security and commands for interchange (2013, TC1 2014)
- ISO/IEC 7816-6, Identification cards - Integrated circuit cards - Part 6: Interindustry data elements for interchange (2015)
- ISO/IEC 7816-8, Identification cards - Integrated circuit cards - Part 8: Commands for security operations (2015)
- ISO/IEC 7816-9, Identification cards - Integrated circuit cards - Part 9: Commands for card management (2004)
- PKCS #1 v2.1: RSA Encryption Standard (RSA Laboratories, 2002)
- RFC 4880: OpenPGP Message Format (The Internet Society, 2007)

## 9 Flow Charts

The communication scenarios illustrate some possibilities for the use of the OpenPGP application. Only a few functions are described; there are several additional functions available.

### 9.1 Application Selection

### 9.2 Compute Digital Signature

### 9.3 Decrypt Message

### 9.4 Generate Private Key

### 9.5 Client/Server Authentication
