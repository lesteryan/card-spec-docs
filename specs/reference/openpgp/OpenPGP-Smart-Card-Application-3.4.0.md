---
title: "OpenPGP Smart Card Application"
standard: ISO 7816-4/8
version: "3.4.0"
publisher: OpenPGP Working Group (Achim Pietig)
topic:
  - smart card
  - OpenPGP
  - digital signature
  - decryption
  - authentication
  - key management
  - ISO 7816
  - APDU
---

# OpenPGP Smart Card Application Specification v3.4.0

## 1 Introduction

This functional specification describes the OpenPGP application based on the functionality of an ISO smart card operating system. In principle it defines the interface of the application between card and terminal, in this context the OpenPGP software with a standard card reader. The term "card" covers other designs like Token, Stick, Security Module, that use smart card compatible standards for implementation.

The solution takes care of:

- Use of international standards
- Avoiding of patents
- Free usage under GNU General Public License
- Independence from specific smart card operating systems (second source)
- Easy enhancement for future functionality
- International use

Consequently this specification does not deal with the description of the global commands and data fields of the card, the security functions generally provided by the card, any features that apply to more than one application, such as transmission protocols, nor with the description of the general mechanical and electrical characteristics of the card.

In particular, the specification provides a detailed description of the data objects directly related to the applications and their respective content formats. Contents of the application data are only prescribed if they represent a constant factor of the application. In addition all application relevant commands are defined in detail and the specific security functions.

Besides the definitions in this specification a card may support any other protocols, commands, data and variants. However, the OpenPGP application (e.g. GnuPG) should use only the defined features in this specification to be compatible to different implementations.

The encoding values mentioned in the specification are stated in hexadecimal form, unless otherwise indicated.

### 1.1 Definition of Abbreviations

| Abbreviation | Meaning |
|---|---|
| AC | Access Condition |
| AES | Advanced Encryption Standard |
| AID | Application Identifier |
| APDU | Application Protocol Data Unit |
| ATR | Answer To Reset |
| AUT | AUThentication |
| BCD | Binary Coded Decimal |
| CLA | CLAss byte |
| CP | Control Parameter |
| CRT | Control Reference Template |
| DEC | DECipher |
| dec. | Decimal |
| DF | Dedicated File |
| DIR | DIRectory |
| DO | Data Object |
| DSI | Digital Signature Input |
| ECDH | Elliptic Curve Diffie Hellman |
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
| UID | Unique card IDentifier |
| UIF | User Interaction Flag |
| URL | Uniform Resource Locator |
| UTF-8 | UCS Transformation Format 8 (compatible with 7-bit US-ASCII for all characters < 80) |
| VR | Virtual Root data object |

## 2 General Requirements

The OpenPGP application is designed to run under several ISO-compatible card operating systems. The application can be developed on various chips and by different manufacturers. For all implementations, the following requirements should be fulfilled.

**Card:**

- The OpenPGP application does evaluate Historical bytes for 'Card capabilities'. For that reason the card shall provide a 'DO Historical bytes' at application level.
- The OpenPGP application may evaluate "Extended length information". For that reason the card should provide the content as DO at application level.
- As single transmission protocol any ISO protocol is allowed. T=1 is preferred for cards with contacts (extended length, chaining for APDUs > max. command/response length). The card may support different transmission protocols.
- High speed modes are requested (maximum as possible for the chip).
- Extended length (Lc and Le) fields are recommended (at least 2048 bytes for a single APDU under T=1). The card shall announce this feature in 'Card capabilities'. If Extended length is not supported (T=0), the card should support command chaining and/or ENVELOPE/GET RESPONSE for large command/response data.
- Contactless cards should support random UID (Unique card Identifier) to avoid collecting user profiles.

**Reader (informative):**

- A common driver (CCID, PC/SC or CT-API) shall be supported. The driver should be available for several platforms (e.g. Win32/64, Linux, Macintosh). T=1 shall be supported for cards with contacts (T=0 optional).
- High-Speed protocols should be supported.
- Extended length should be supported with a minimum of 2048 bytes for APDUs for input and output.
- Under T=0 ENVELOPE and GET RESPONSE are required to transport long APDUs. Command chaining should be supported.

## 3 Data Structure

The following diagram gives an overview over files and data objects (DO) relevant for the OpenPGP application. Security related data (e.g. keys, passwords) are stored in accordance with the used OS (files, data objects or other).

## 4 Directory and Data Objects of the OpenPGP Application

The DF.OpenPGP directory and the data objects contained therein constitute the OpenPGP application. On the card several other applications may exist in specific Dedicated Files (DF).

### 4.1 Files and Objects under the MF

The OpenPGP application uses its own set of data, including keys and passwords. No files/data of the MF or other DFs are needed for the application. However the operating system may store common data, like passwords, shareable in the card and use them for several applications.

#### 4.1.1 EF.DIR

This optional file under the MF (file identifier: `2F00`) may contain one or several application templates and/or application identifiers as defined in ISO/IEC 7816-4. The data file is not requested and evaluated by the OpenPGP application, but may be used to declare the application to 3rd parties. The following entries should be added in that case:

- Application Identifier (tag `4F`), only the significant values should be used (6 bytes = `D27600012401`)
- Application label (tag `50`), the application label should contain the following UTF-8 encoded text: OpenPGP

An entry in EF.DIR is an application template (Tag `61`) in most cases. The template is stored in a record or is appended to a previous template in case of a binary structure of the EF.DIR. An entry has the content:

`61 11 4F 06 D27600012401 50 07 'OpenPGP'`

If the card indicates DO handling for EF.DIR, then it should support the GET DATA command for reading all DOs in the EF at once (`00CB 2F00 02 5C00 00`) directly after a reset.

#### 4.1.2 Historical bytes

In the Answer To Reset (ATR) of a card with contacts Historical bytes may be present. These bytes are available as DO (`5F52`) for all types of smart cards on application level also and are relevant only for the selected application in that case. In the OpenPGP card application the DO "Historical bytes" is available directly after SELECT as single DO or in between the "Application Related Data" (`6E`).

#### 4.1.3 EF.ATR/INFO

The optional file EF.ATR/INFO under the MF (file identifier: `2F01`) contains "Extended length information" for APDUs, if extended length is announced in the Historical bytes.

If the card supports additional hardware like buttons or fingerprint sensors for special user interaction EF.ATR/INFO should contain the General feature management DO (`7F74`) also. If no additional hardware is present this DO can be omitted.

If the card indicates DO handling for EF.ATR/INFO, then it should support the GET DATA command for reading all DOs in the EF at once (`00CB 2F01 02 5C00 00`) directly after a reset.

##### 4.1.3.1 Extended length information

In the OpenPGP card application the DO "Extended length information" (`7F66`) shall be available directly after SELECT as single DO and in between the "Application Related Data" (`6E`). The DO contains the following data objects:

```
7F66 08   Extended length information
  02 02   Maximum number of bytes in a command APDU
          Unsigned Integer, 2 bytes (MSB...LSB)
  02 02   Maximum number of bytes in a response APDU
          Unsigned Integer, 2 bytes
```

The maximum length of an APDU field means the total amount of bytes sent to or received from the card (including SM) in any command. If commands exceed the announced maximum length by definition, the card shall support chaining. If a response exceeds the maximum length (e.g. GET DATA), the card answers with status bytes `61xx` and the remaining data can be read with GET RESPONSE.

If Extended Length is not supported by a card or if the Extended Length information is not present, then a maximum length of 256 (dec.) bytes is assumed (short length). The card should support chaining for command and response if any defined commands have this requirement.

##### 4.1.3.2 General feature management

In the OpenPGP card application the optional DO "General feature management" (`7F74`) may be available directly after SELECT as single DO and in between the "Application Related Data" (`6E`). The DO announced additional hardware for user interaction, if present the User Interaction Flag (UIF) in the related DOs shall be evaluated.

The DO contains a data object with Tag `81` with the following content (first byte only):

| Bit | Meaning |
|---|---|
| 8 | Display (defined by ISO/IEC 7816-4) |
| 7 | Biometric input sensor (defined by ISO/IEC 7816-4) |
| 6 | Button |
| 5 | Keypad |
| 4 | LED |
| 3 | Loudspeaker |
| 2 | Microphone |
| 1 | Touchscreen |

Actual only the behaviour for Button is defined, e.g. `7F74 03 81 01 20` announces a button. ISO defines more bytes for additional features, they are not used by the OpenPGP card at the moment.

### 4.2 DF.OpenPGP

The directory of the OpenPGP application is stored anywhere in the card. It has no fixed File Identifier (FID), so it is easy to integrate the application in any existing context. The FID (if needed) can be chosen by the card manufacturer or any other party. The directory contains all data objects of the application. The OpenPGP application can be selected with a SELECT command directly after a Reset of a card. The SELECT command may return FCPs (File Control Parameter), but the OpenPGP application in the terminal do not need to evaluate them. A valid SELECT of an application directory sets the curConstructedDO pointer to the Virtual Root DO and adds all data objects in the application to the current template.

#### 4.2.1 Application Identifier (AID)

The OpenPGP application is selectable by a unique application identifier (see SELECT). The AID has a length of 16 bytes (dec.) and is coded in the following way. The AID is unique for each card and it is recommended to integrate this value in certificates, e.g. for client/server authentication. The RID in the AID is registered by FSF Europe e.V./GnuPG e.V.

| Field | Coding | Length (dec.) | Description |
|---|---|---|---|
| RID | `D2 76 00 01 24` | 5 | Registered application provider identifier (unique identification of FSFE), ISO 7816-5 |
| Application | xx | 1 | Indication of the application (OpenPGP) |
| Version | xx xx | 2 | Version number of the application (BCD) |
| Manufacturer | xx xx | 2 | Unique code for the manufacturer of the application (card) |
| Serial number | xx xx xx xx | 4 | Unique serial number |
| RFU | `00 00` | 2 | Reserved for Future Use |

**Application:** This value (1 byte binary) specifies the application. The following values are defined:

| Value | Meaning |
|---|---|
| `00` | Reserved |
| `01` | OpenPGP application (standard) |
| `02` | SmartChess |
| `03`-`FE` | Reserved |
| `FF` | Reserved |

**Version:** The version number (2 bytes, BCD) gives information about the current status of the application and shall correspond with the related specification. Examples:

| Version | Coding |
|---|---|
| 1.0 | `01 00` |
| 2.1 | `02 01` |
| 11.7 | `11 07` |

**Manufacturer:** To identify a card in open networks (e.g. key servers) and for the purpose of Log-In in local or open networks or to a single computer, it is necessary to have unique application numbers (related to a specific card). Every card manufacturer or personaliser has a unique address. This manufacturer identification is controlled by FSF Europe e.V. and given to every interested manufacturer for free. The 2 bytes are coded binary and the values `0000` and `FFFF` are reserved for test purposes.

**Serial Number:** Each OpenPGP application on a card from a manufacturer/personaliser has a unique serial number. The number is 4 bytes long (binary) and has the format MSB..LSB. It should start with `00 00 00 01` for the first card with an OpenPGP application of a manufacturer.

### 4.3 User Verification in the OpenPGP Application

The OpenPGP application uses two local passwords for user verification, called PW. PW1 is also called user-password and PW3 admin-password. PW1 (user) is the password used for signing and decryption operations, PW3 (admin) is the security officers password. PW1 is needed for everyday use of the card, while PW3 is used to manage the card.

The card checks length and format of the passwords. The storage of the PWs is dependent on the card OS, global PWs (used by other applications as well) may be used but mapped to the application as local. PW1 is used as access condition for the command PSO:CDS, PSO:DEC, INT-AUT, GET DATA and PUT DATA. The OpenPGP application uses PW3 as access condition for the commands RESET RETRY COUNTER, PUT DATA, GENERATE ASYMMETRIC KEY PAIR and TERMINATE DF. All PWs use an error counter with an initial value of 3. This error counter is readable with GET DATA. After correctly verifying the PW, the access status of the corresponding PW remains valid up to a RESET of the card, a SELECT to a different DF or an internal resetting by specific commands.

The command PSO:CDS uses PW1 in a different mode then the other commands, it is valid for one command only and has to be presented again for the next signature calculation, for that reason terminals and software should not cache the passwords of a card! This behaviour is defined in the 1st byte of the 'PW status' DO can be changed by the user by option (announced in Extended Capabilities), so that the password remains valid in the card up to a reset or changing the application. The other passwords are valid for the complete session by default.

#### 4.3.1 Standard format (UTF-8)

The format of the PWs is UTF-8 (case sensitive) by default. The format and maximum length for each PW (PW1 with 6 characters/digits minimum and PW3 with 8 characters/digits minimum) is declared in the 'PW status' DO. This format is then valid for all passwords and the resetting code. It is up to the terminal application to align the correct format between all passwords in the card.

If the card is delivered without personalisation and/or PW letter, then a default content is assumed (UTF-8): PW1 = `"123456"` (6 bytes, `313233343536`); PW3 = `"12345678"` (8 bytes, `3132333435363738`). After a card reset, these values are restored also.

It is highly recommended that the cardholder changes these default values!

#### 4.3.2 Key derived format

To avoid the transmission and internal storage of passwords in plain format, the card may support the KDF (Key Derived Function) functionality, it is announced in Extended Capabilities. If the corresponding bit signals the KDF format, then a KDF-DO (data object) shall be present in the card. It can be read with GET DATA and Tag `F9`. The KDF-DO may be empty (set to NONE) or has an invalid value, in that case the standard password format (UTF-8) is valid. If the KDF-DO has a valid content, all passwords and resetting codes in the card shall have a derived content (e.g. hash value calculated by GnuPG with the S2K-function from RFC 4880). It is up to the terminal application to align all PWs and the KDF-DO with correct values, the functionality is transparent to the card. The content of the KDF-DO is not evaluated by any card command, the functionality is handled completely by the terminal application.

If the KDF format is supported, the maximum length for all passwords in the PW status bytes should be at least 64 bytes, to be able to store a SHA512 hash value.

The KDF-DO has the following format:

```
F9 xx   Key Derivation Function for passwords and resetting code
  81 01   KDF algorithm byte:
            00 = NONE (not used)
            03 = KDF_ITERSALTED_S2K
  82 01   Hash algorithm byte:
            08 = SHA256
            0A = SHA512
  83 04   Iteration count (long integer)
  84 xx   Salt bytes for User password (PW1)
  85 xx   Salt bytes for Resetting Code of PW1
  86 xx   Salt bytes for Admin password (PW3)
  87 xx   Initial password hash for User-PW
  88 xx   Initial password hash for Admin-PW
```

An empty or non-valid KDF-DO should be presented by KDF algorithm byte set to NONE, all other Tags can be omitted, if present they should be evaluated. If KDF algorithm byte is set to NONE all PWs are assumed to have an UTF-8 content. When KDF algorithm byte is set to NONE, the KDF-DO can have the following content:

```
F9 03   Key Derivation Function
  81 01 00   (KDF algorithm byte = NONE)
```

Example for a valid KDF-DO:

```
F9 5E   Key Derivation Function
  81 01 03                            KDF_ITERSALTED_S2K
  82 01 08                            SHA256
  83 04 000186A0                      Iteration count (100000)
  84 08 3031323334353637              Salt for User PW
  85 08 1011121314151617              Salt for Resetting Code
  86 08 4142434445464748              Salt for Admin PW
  87 20 773784A602B6C81E3F092F4D7D00E17CC822D88F7360FCF2D2EF2D9D901F44B6
        ("123456" hashed with User salt, SHA256, 100000 iterations)
  88 20 2675D6164A0D4827D1D00C7EEA620D015C00030A1CAB38B4D0DD600B27DC9630
        ("12345678" hashed with Admin salt, SHA256, 100000 iterations)
```

#### 4.3.3 PIN block format 2

The card may support the PIN block format 2 (digits only, useful for class 2/3 readers with PIN pad), this is announced in Extended Capabilities. Several cards support this format only and with this enhancement it is possible to add the OpenPGP smart card application to such cards. The format and maximum length for each PW (PW1 with 6 digits minimum and PW3 with 8 digits minimum) is declared in the 'PW status' DO and the format (UTF-8 or PIN block format 2) can be changed by the user by option (announced in Extended Capabilities). If the card supports PIN block format 2 it shall check length and format of the passwords in the relevant commands. If this format is used, then it is valid for all passwords and the resetting code. It is up to the terminal application to align the correct format between all passwords in the card.

#### 4.3.4 Resetting Code

If, for example, the card is issued by an authority or company, the users will get a complete personalised card with keys and password. The user should be able to work with the card, but is not permitted to change card data like keys and DOs under control of the issuer. He shall know his user-password (PW1), but is not aware of the admin-password (PW3). To reset PW1 in the case of a blocked error counter, a special Resetting Code (RC) is introduced. The issuer should give the RC to the user together with his password.

The Resetting Code is stored in a DO `D3`. The maximum length is announced in PW status bytes, the minimum length is 8 characters or digits. The format is the same as for PW1, the admin can change the values (optional). The Resetting Code can be used within the command RESET RETRY COUNTER instead of the admin-password (PW3). It is only valid for resetting PW1. By default DO `D3` is empty and the related error counter is zero, so it cannot be used. The Resetting Code has an error counter with an initial value of 3. This error counter is readable with GET DATA. The DO `D3` can be set to any value with a PUT DATA command after correct verification of the admin-password (PW3), the error counter then is set to 3.

### 4.4 Data Objects (DO)

To keep the interface to terminals simple and for the reason to integrate the OpenPGP application in different card OS, all relevant data elements for the application are stored as data objects. Terminals can run the application only with the SELECT (DATA), GET (NEXT) DATA, PUT DATA and cryptographic commands. Changing of any file identifier, short file identifier, file type or file structure has no influence on the terminal interface. DOs are stored in a TLV (Tag, Length, Value) format, whenever possible definitions of ISO (e.g. 7816-6) are used. This application structure is in compliance with the latest additions of ISO 7816-4, where each DF may have a Virtual Root data object (Tag `7F70`) and any DO under this root may have its own access conditions. The OpenPGP card application does not use the DO `7F70` directly.

#### 4.4.1 DOs for GET DATA

The following DOs shall be supported by the GET (NEXT) DATA command. They can be accessed at least in the OpenPGP DF of the card. Simple DOs (S) return only the value with GET DATA. Constructed DOs (C) are returned including their tag and length.

| Tag | Length | Description |
|---|---|---|
| `4F` | 5-16 (dec.) | Full Application identifier (AID), ISO 7816-4 |
| `5E` | var. | Login data (binary, proprietary). Can be used to store any information used for the Log-In process in a client/server authentication (e.g. user name). Max length announced in Extended Capabilities. |
| `5F50` | var. | Uniform resource locator (URL, as defined in RFC 1738). Should contain a link to a set of public keys in OpenPGP format. Max length announced in Extended Capabilities. |
| `5F52` | 0-15 (dec.) | Historical bytes. Card service data and Card capabilities shall be included, mandatory for the OpenPGP application. |
| `65` | (C) | Cardholder Related Data |
| `5B` | 0-39 (dec.) | Name according to ISO/IEC 7501-1 |
| `5F2D` | 2-8 | Language preferences (according to ISO 639) |
| `5F35` | 1 | Sex (according to ISO 5218) |
| `6E` | (C) | Application Related Data |
| `4F` | 5-16 (dec.) | Application identifier (AID), ISO 7816-4 |
| `5F52` | 0-15 (dec.) | Historical bytes |
| `7F66` | 8 | Extended length information (ISO 7816-4) with maximum number of bytes for command and response |
| `7F74` | var. | General feature management (optional) |
| `C0` | 10 (dec.) | Extended Capabilities flag list |
| `C1` | var. | Algorithm attributes signature. 1 Byte Algorithm ID (RFC 4880/6637), further bytes depending on algorithm (e.g. length modulus and exponent) |
| `C2` | var. | Algorithm attributes decryption |
| `C3` | var. | Algorithm attributes authentication |
| `C4` | 7 | PW Status Bytes (see detail below) |
| `C5` | 60 (dec.) | Fingerprints (binary, 20 bytes each for Sig, Dec, Aut in that order). Zero bytes indicate a not defined private key. |
| `C6` | 60 (dec.) | List of CA-Fingerprints (binary, 20 bytes each). Zero bytes indicate a free entry. May be used to verify Public Keys from servers. |
| `CD` | 12 (dec.) | List of generation dates/times of key pairs, binary. 4 bytes Big Endian each for Sig, Dec and Aut. Seconds since Jan 1, 1970. Default `00000000`. |
| `DE` | 6-max. | Key Information (see detail below) |
| `D6` | 2 | User Interaction Flag (UIF) for PSO:CDS (optional) |
| `D7` | 2 | UIF for PSO:DEC (optional) |
| `D8` | 2 | UIF for PSO:AUT (optional) |
| `D9` | 2 | Reserved for UIF for Attestation key (Yubico) |
| `7A` | (C) | Security support template |
| `93` | 3 | Digital signature counter (binary, ISO 7816-4) |
| `7F21` | var. | Cardholder certificate (each for AUT, DEC and SIG). Max length announced in Extended Capabilities. Stored in order: AUT (1st), DEC (2nd), SIG (3rd). |
| `7F66` | 8 | Extended length information |
| `7F74` | var. | General feature management (optional) |
| `C4` | 7 | PW Status Bytes (binary) |
| `DA` | var. | Reserved for Algorithm attributes Attestation key (Yubico) |
| `DB` | 20 | Reserved for Fingerprint of Attestation key (Yubico) |
| `DC` | 20 | Reserved for CA-Fingerprint of Attestation key (Yubico) |
| `DD` | 4 | Reserved for generation date/time of Attestation key (Yubico) |
| `DE` | 6-max. | Key Information |
| `F9` | var. | KDF-DO, announced in Extended Capabilities (optional) |
| `FA` | var. | Algorithm Information - List of supported Algorithm attributes |
| `FB` | var. | Reserved for certificate used with secure messaging (e.g. SCP11b), optional |
| `FC` | var. | Reserved for an Attestation Certificate (Yubico), optional |

**PW Status Bytes (`C4`) detail:**

| Byte | Description |
|---|---|
| 1st | `00` = PW1 (no. 81) only valid for one PSO:CDS command; `01` = PW1 valid for several PSO:CDS commands |
| 2nd | Max length and format of PW1 (user). Bit 1-7 = max length; Bit 8: 0 = UTF-8 or derived password, 1 = PIN block format 2 |
| 3rd | Max length of Resetting Code (RC) for PW1 |
| 4th | Max length and format of PW3 (admin), same encoding as 2nd byte |
| 5th | Error counter of PW1. If `00` then PW1 is blocked. Default = `03`. |
| 6th | Error counter of RC. If `00` then RC is blocked. Default = `03`. |
| 7th | Error counter of PW3. If `00` then PW3 is blocked. Default = `03`. |

**Key Information (`DE`) detail:**

| Bytes | Description |
|---|---|
| 1-2 | Key-Ref. and Status of the signature key |
| 3-4 | Key-Ref. and Status of the decryption key |
| 5-6 | Key-Ref. and Status of the authentication key |
| 7+ | Key-Ref. and Status of additional keys (optional) |

Status byte values: `00` = Key not present; `01` = Key generated by the card; `02` = Key imported into the card.

**UIF DO format (D6, D7, D8):**

| Byte | Description |
|---|---|
| 1st | `00`: UIF disabled (default); `01`: UIF enabled; `02`: UIF permanently enabled (not changeable); `03`/`04`: Reserved for caching modes (Yubico) |
| 2nd | Content from General feature management (`20` for button/keypad) |

#### 4.4.2 DOs for PUT DATA

The following DOs are supported by the PUT DATA command. The content of possibly empty DOs can be deleted with PUT DATA and empty Lc (no data).

| Tag | Length | Access | Description |
|---|---|---|---|
| `4D` | var. | PW3 | Extended Header list (key import), uses `7F48` and `5F48` |
| `5B` | 0-39 (dec.) | PW3 | Name |
| `5E` | var. | PW3 | Login data |
| `5F2D` | 2-8 | PW3 | Language preferences |
| `5F35` | 1 | PW3 | Sex |
| `5F50` | var. | PW3 | Uniform resource locator (URL) |
| `7F21` | var. | PW3 | Cardholder certificate (AUT, DEC, SIG) |
| `C1` | var. | PW3 | Algorithm attributes signature |
| `C2` | var. | PW3 | Algorithm attributes decryption |
| `C3` | var. | PW3 | Algorithm attributes authentication |
| `C4` | 1 or 4 | PW3 | PW Status Byte(s) |
| `C7` | 16/32 (dec.) | PW3 | Fingerprint (binary) for signature key (RFC 4880) |
| `C8` | 16/32 (dec.) | PW3 | Fingerprint (binary) for decryption key |
| `C9` | 16/32 (dec.) | PW3 | Fingerprint (binary) for authentication key |
| `CA` | 16/32 (dec.) | PW3 | 1st CA-Fingerprint in list (binary) |
| `CB` | 16/32 (dec.) | PW3 | 2nd CA-Fingerprint in list (binary) |
| `CC` | 16/32 (dec.) | PW3 | 3rd CA-Fingerprint in list (binary) |
| `CE` | 4 | PW3 | Generation date/time of signature key (Big Endian, RFC 4880) |
| `CF` | 4 | PW3 | Generation date/time of decryption key (Big Endian) |
| `D0` | 4 | PW3 | Generation date/time of authentication key (Big Endian) |
| `D1` | 16/32 | PW3 | SM-Key-ENC for cryptogram (AES128/256) |
| `D2` | 16/32 | PW3 | SM-Key-MAC for cryptographic checksum (AES128/256) |
| `D3` | 0/8-xx | PW3 | Resetting Code (binary) |
| `D5` | 16/32 | PW3 | PSO:ENC/DEC with AES key |
| `D6` | 2 | PW3 | UIF for PSO:CDS (optional) |
| `D7` | 2 | PW3 | UIF for PSO:DEC (optional) |
| `D8` | 2 | PW3 | UIF for PSO:AUT (optional) |
| `D9` | 2 | PW3 | Reserved for UIF for Attestation key (Yubico) |
| `DA` | var. | PW3 | Reserved for Algorithm attributes Attestation key (Yubico) |
| `DB` | 20 (dec.) | PW3 | Reserved for Fingerprint of Attestation key (Yubico) |
| `DC` | 20 (dec.) | PW3 | Reserved for CA-Fingerprint of Attestation key (Yubico) |
| `DD` | 4 | PW3 | Reserved for generation date/time of Attestation key (Yubico) |
| `F4` | var. | PW3 | SM-Key-Container for both SM keys (ENC and MAC) with Tags D1 and D2 |
| `F9` | var. | PW3 | KDF-DO (optional) |
| `FB` | var. | PW3 | Reserved for certificate used with secure messaging (e.g. SCP11b), optional |
| `FC` | var. | PW3 | Reserved for an Attestation Certificate (Yubico), optional |

#### 4.4.3 DOs in Detail

##### 4.4.3.1 Application Related Data

This DO (`6E`) from ISO 7816-6 can be used to transmit several DOs of an application within one GET DATA command. The OpenPGP application defines a set of DOs that shall be available within this DO. Because some protocol information (e.g. extended length) is part of this DO, an implementation without chaining should limit the length of this DO to the maximum value for a short length APDU, optional DOs may be added to Application Related Data. After reading DO `6E` the external world can get other DOs missing in the response by sending further GET DATA commands with the related Tags.

##### 4.4.3.2 Private Use

These optional DOs can be used by the cardholder, administrator or any application for proprietary data (e.g. password list). The difference between the DOs are the access conditions. The presence and maximum length of the DOs is announced in Extended Capabilities.

##### 4.4.3.3 Name

This interindustry data element consists of 0 to 39 bytes, each byte is a character from ISO 8859-1 (Latin 1) alphabet. The data element consists of surname (e.g. family name and given name(s)) and forename(s) (including name suffix, e.g., Jr. and number). Each item is separated by a `<` filler character (`3C`), the family- and fore-name(s) are separated by two `<<` filler characters.

##### 4.4.3.4 Language Preferences

This data element consists of 1 to 4 pairs of bytes (e.g. 2 bytes or 6 bytes) with coding according to ISO 639-1, ASCII lower case (e.g. `de` = german; `en` = english; `nl` = dutch; `fr` = french). At least one entry (2 bytes) should be present, the first entry has highest priority.

##### 4.4.3.5 Sex

This data element of 1 byte (binary) represents the 'Sex' of a person according to ISO 5218:

| Value | Meaning |
|---|---|
| `31` | Male |
| `32` | Female |
| `39` | Not announced |

##### 4.4.3.6 User Interaction Flag

The optional feature User Interaction Flag adds a special behaviour to the related commands. If the flag is enabled (or permanently enabled) and a button or keypad is present, the related function will only run if a special button (on a keypad ENTER button) on the card or device is pressed by the user. This is a security function against viruses/trojans that try to call the functions on the card without knowledge of the user. The flags are evaluated by the card and can be changed by the cardholder with the admin password (optional). Cards may support a permanently enabling for a flag, in that case the value cannot be changed any more (except factory reset). If the user did not finish the action (abort, timeout) the card should answer with `SW1SW2` = `6600`.

##### 4.4.3.7 Extended Capabilities

The Extended Capabilities consists of 10 bytes (dec.) with the following meaning.

**Byte 1 — Feature flags (bit field):**

| Bit | Meaning |
|---|---|
| 8 | Secure Messaging supported |
| 7 | Support for GET CHALLENGE (max length in bytes 3-4) |
| 6 | Support for Key Import |
| 5 | PW Status changeable (DO `C4` available for PUT DATA) |
| 4 | Support for Private use DOs (`0101`-`0104`) |
| 3 | Algorithm attributes changeable with PUT DATA |
| 2 | PSO:DEC/ENC with AES |
| 1 | KDF-DO (`F9`) and related functionality available |

**Bytes 2-10:**

| Byte | Description |
|---|---|
| 2 | Secure Messaging Algorithm: `00` = no SM or proprietary; `01` = AES 128 bit; `02` = AES 256 bit; `03` = SCP11b |
| 3-4 | Maximum length of a challenge (unsigned integer, MSB...LSB). `0000` if GET CHALLENGE not supported. |
| 5-6 | Maximum length of Cardholder Certificates (DO `7F21`, each for AUT, DEC and SIG), unsigned integer. |
| 7-8 | Maximum length of special DOs (Private Use, Login data, URL, Algorithm attributes, KDF etc.), unsigned integer. |
| 9 | PIN block 2 format: `0` = not supported; `1` = supported |
| 10 | MSE command for key numbers 2 (DEC) and 3 (AUT): `0` = not supported; `1` = supported |

##### 4.4.3.8 Key Information

Keys that are generated inside of a card are never known in the external world and have a higher level of security, so it is useful to know whether a key is generated inside or imported into the card. This DO with Tag `DE` announces the actual Status of all keys in the application.

```
DE xx   Key Information
  xx xx   Key-Ref. and Status of signature key
  xx xx   Key-Ref. and Status of decryption key
  xx xx   Key-Ref. and Status of authentication key
  xx xx   Key-Ref. and Status of additional keys (optional)
```

Status byte values: `00` = Key not present; `01` = Key generated by the card; `02` = Key imported into the card.

Key-References are the default values without changing with a MSE command.

Because the answer of a card can be compromised on the transport channel, this information is only valid if the command and response pairs are transmitted with Secure Messaging.

##### 4.4.3.9 Algorithm Attributes

This DO announces information related to the supported algorithm of the card. The terminal shall use this information for the key import functionality (if available). The formats are used by the key generation in the card and are also related to the output format of the corresponding command.

The content of the DO is optionally changeable (announced in Extended Capabilities) with PUT DATA. This is useful if the card supports several algorithms or different key length. The attributes can be changed independent for each key, so it is possible for example to use different key length for signing and decrypting. A card should reject unsupported values. The supported values are manufacturer specific, all supported values for each key shall be announced in the DO Algorithm Information (`FA`).

If the attributes of an existing key are changed and do no longer match with the stored key, the card should delete this key internally or prevent it from usage.

**RSA:**

| Byte | Description |
|---|---|
| 1 | Algorithm ID (RFC 4880): `01` = RSA (Encrypt or Sign) |
| 2-3 | Length of modulus n in bit (e.g. 2048 = `0800`), binary |
| 4-5 | Length of public exponent e in bit (e.g. 32 = `0020`), binary |
| 6 | Import-Format of private key: `00` = standard (e, p, q); `01` = standard with modulus (n); `02` = crt (Chinese Remainder Theorem); `03` = crt with modulus (n) |

**ECDSA/ECDH:**

| Byte | Description |
|---|---|
| 1 | Algorithm ID (RFC 4880/6637): `13` = ECDSA for PSO:CDS and INT-AUT; `12` = ECDH for PSO:DEC |
| 2-xx | OID of relevant curve, binary (see annex) |
| last | Import-Format of private key (optional): absent = standard (private key only); `FF` = standard with public key |

##### 4.4.3.10 Supported algorithms

An OpenPGP smart card V3.0 or higher shall support the following algorithms:

**Mandatory:**

- RSA 2048 or higher for PSO:CDS, PSO:DEC and INTERNAL AUTHENTICATE

**Optional:**

- ECDSA 256 bit or higher for PSO:COMPUTE DIGITAL SIGNATURE and INTERNAL AUTHENTICATE
- ECDH 256 bit or higher for PSO:DECIPHER
- AES 128 bit or higher for Secure Messaging and/or PSO:DECIPHER/ENCIPHER

For ECDSA/ECDH the following curves are recommended (EN 419212):

The prime field curves from [ANSI X9.62], compliant with [FIPS-186-3]:

- `ansix9p256r1`
- `ansix9p384r1`
- `ansix9p521r1`

From [RFC5639]:

- `brainpoolP256r1`
- `brainpoolP384r1`
- `brainpoolP512r1`

At least one of these curves shall be supported if EC is available.

##### 4.4.3.11 Algorithm Information

If the Algorithm attributes (DO `C1`, `C2`, `C3`) are changeable and the card offers additional algorithms, the DO Algorithm Information (Tag `FA`) shall be present. It contains a list of all supported entries for each key.

```
FA xx   Algorithm Information
  C1 xx   Algorithm attributes for the signature key
  C1 xx   Alternative Algorithm attributes for the signature key
  C2 xx   Algorithm attributes for the decryption key
  C2 xx   Alternative Algorithm attributes for the decryption key
  C3 xx   Algorithm attributes for the authentication key
  C3 xx   Alternative Algorithm attributes for the authentication key
  xx xx   Additional Algorithm attributes for proprietary keys (optional)
```

##### 4.4.3.12 Private Key Template

If the card supports key import (see Extended Capabilities), the terms of the corresponding private key are coded in the following way. The key import uses a PUT DATA command with odd INS (`DB`) and an Extended header list (DO `4D`) as described in ISO 7816-8.

The DOs in the Extended Header list start with a Control Reference Template (CRT) of the referenced key:

| CRT | Key |
|---|---|
| `B6 00` or `B6 03 84 01 01` | Digital signature |
| `B8 00` or `B8 03 84 01 02` | Confidentiality |
| `A4 00` or `A4 03 84 01 03` | Authentication |

**Extended Header list for RSA:**

```
4D xx   Extended Header list for RSA
  B6/B8/A4  Control Reference Template: empty or 84 01 xx
  7F48 xx   Cardholder private key template
    91 xx     Public exponent: e       (standard and crt)
    92 xx     Prime1: p                (standard and crt)
    93 xx     Prime2: q                (standard and crt)
    94 xx     PQ: 1/q mod p            (crt only)
    95 xx     DP1: d mod (p - 1)       (crt only)
    96 xx     DQ1: d mod (q - 1)       (crt only)
    97 xx     Modulus: n               (optional for standard and crt)
  5F48 xx   Concatenation of key data as defined in DO 7F48
```

Some smart cards with RSA algorithm support only one coding for the Public Exponent (e.g. 65537 dec.). The card may reject an imported key if e does not match the internal requirements. But the card shall accept 65537 dec. (`010001`) as value for e.

The length of the key data shall match the values given in the DO 'Algorithm attributes' (`C1`-`C3`). E.g., if the Modulus n has a length of 2048 bit (dec.), then p and q have a fixed length of 1024 bits each.

**Extended Header list for ECDSA and ECDH:**

```
4D xx   Extended Header list for ECDSA/ECDH
  B6/B8/A4  Control Reference Template: empty or 84 01 xx
  7F48 xx   Cardholder private key template
    92 xx     Private key
    99 xx     Public key (optional)
  5F48 xx   Concatenation of key data as defined in DO 7F48
```

The private key for EC is always stored in big-endian format and zero-padded to the adjusted underlying field size (rounded up to nearest 8-bit boundary).

In case of a signature key (CRT `B6`), the card internally resets the signature counter to zero.

#### 4.4.4 Length Field of DOs

According to ISO 7816-4 the length field in TLV-structures has the following format:

| Number of bytes | First byte | Second byte | Third byte | Value (dec.) |
|---|---|---|---|---|
| 1 | `00`-`7F` | — | — | 0-127 |
| 2 | `81` | `00`-`FF` | — | 0-255 |
| 3 | `82` | `00`-`FF` | `00`-`FF` | 0-65535 |

## 5 Security Architecture

All commands and data of a smart card are under control of the security of the card operating system. ISO defines mechanisms, attributes (e.g. in FCP) and environments for security purposes. Because these features are quite complex and may differ from card to card (depending on mask developer), the OpenPGP application does not evaluate security related items of a card.

This chapter is informative for the card developer and defines the access conditions for all commands and data objects of the application in a common way. The described security features are mandatory for the card, but the coding or the way of implementation is up to the card developer, manufacturer or personaliser. Private keys and passwords shall not be readable from the card with any command or function. Commands and data have access conditions to be fulfilled.

READ is a synonym for all functions and commands that present data to the external world, WRITE is a synonym for all functions and commands that change data in the eeprom/flash of the chip. If constructed DOs are processed, the access conditions of each single DO shall be fulfilled.

**Access conditions for commands:**

| Command | Access Condition | Note |
|---|---|---|
| SELECT (DATA) | Always | — |
| GET (NEXT) DATA | Various | Depending on Data Objects |
| VERIFY | Always | — |
| CHANGE REFERENCE DATA | Always | — |
| RESET RETRY COUNTER | VERIFY of PW3 or Resetting Code | — |
| PUT DATA | Various | Depending on Data Objects |
| GENERATE ASYMMETRIC KEY PAIR | Always (read pub-key) / VERIFY of PW3 (generate key-pair) | — |
| PSO: COMPUTE DIGITAL SIGNATURE | VERIFY of PW1 | With PW no. 81 |
| PSO: ENCIPHER/DECIPHER | VERIFY of PW1 | With PW no. 82 |
| INTERNAL AUTHENTICATE | VERIFY of PW1 | With PW no. 82 |
| GET CHALLENGE | Always | — |
| MANAGE SECURITY ENVIRONMENT | Always | — |
| TERMINATE DF | VERIFY of PW3 or Always if PW3 is blocked | — |
| ACTIVATE FILE | Always | Has only effect if application is in termination state |

**Access conditions for Data Objects:**

| Data Object | READ | WRITE |
|---|---|---|
| Private use (`0101`) | Always | Verify PW1 (no. 82) |
| Private use (`0102`) | Always | Verify PW3 |
| Private use (`0103`) | Verify PW1 (no. 82) | Verify PW1 (no. 82) |
| Private use (`0104`) | Verify PW3 | Verify PW3 |
| AID (`4F`) | Always | During personalisation |
| Name (`5B`) | Always | Verify PW3 |
| Login data (`5E`) | Always | Verify PW3 |
| Language preference (`5F2D`) | Always | Verify PW3 |
| Sex (`5F35`) | Always | Verify PW3 |
| Cardholder private key (`5F48`) | Never | Verify PW3 |
| URL (`5F50`) | Always | Verify PW3 |
| Historical bytes (`5F52`) | Always | During personalisation |
| Cardholder Related Data (`65`) | Always | Verify PW3 (all sub-tags) |
| Security support template (`7A`) | Always | Internally set by related command |
| Cardholder certificates (`7F21`) | Always | Verify PW3 |
| Extended length information (`7F66`) | Always | During personalisation |
| General feature management (`7F74`) | Always | During personalisation |
| DS-Counter (`93`) | Always | Internal reset during key generation |
| Extended Capabilities (`C0`) | Always | During personalisation |
| Algorithm attributes (`C1`-`C3`, `DA`) | Always | Verify PW3 |
| PW Status bytes (`C4`) | Always | Verify PW3 (only 1st byte changeable, other bytes only during personalisation) |
| Fingerprints (`C5`, `C7`-`C9`, `DB`) | Always | Verify PW3 |
| CA-Fingerprints (`C6`, `CA`-`CC`, `DC`) | Always | Verify PW3 |
| Generation date/time (`CD`-`D0`, `DD`) | Always | Verify PW3 |
| SM-Key-ENC (`D1`) | Never | Verify PW3 |
| SM-Key-MAC (`D2`) | Never | Verify PW3 |
| Resetting Code (`D3`) | Never | Verify PW3 |
| AES-Key for PSO:ENC/DEC (`D5`) | Never | Verify PW3 |
| UIF PSO:CDS (`D6`) | Always | Verify PW3 |
| UIF PSO:DEC (`D7`) | Always | Verify PW3 |
| UIF PSO:AUT (`D8`) | Always | Verify PW3 |
| UIF Attestation (`D9`) | Always | Verify PW3 |
| Key Information (`DE`) | Always | Internally set by related command |
| SM-Key-Container (`F4`) | Never | Verify PW3 |
| KDF-DO (`F9`) | Always | Verify PW3 |
| Algorithm Information (`FA`) | Always | During personalisation (manufacturer) |
| SM certificate (`FB`) | Always | Verify PW3 |
| Attestation Certificate (`FC`) | Always | During personalisation (manufacturer) |

In case that the card supports Secure Messaging, a correct command in SM mode is equivalent with reaching the access condition for PW3 (Verify PW3).

**Key references:**

The application supports 3 private keys for the PSO commands:

| Key | Key-Ref | Command |
|---|---|---|
| Signature key (SIG-key) | `01` | PSO:COMPUTE DIGITAL SIGNATURE |
| Decryption key (DEC-key) | `02` | PSO:ENCIPHER/DECIPHER |
| Authentication key (AUT-key) | `03` | INTERNAL AUTHENTICATE |
| Attestation key (Yubico) | `81` | Reserved |

After selecting the application the keys are aligned with a special command as default. For some keys it is possible to be used with other commands by assigning them with the MANAGE SECURITY ENVIRONMENT (MSE) command (optional, announced in Extended Capabilities):

| Command | Default Key-Ref | Optional Key-Ref |
|---|---|---|
| PSO: COMPUTE DIGITAL SIGNATURE | `01` (SIG) | — |
| PSO: ENCIPHER/DECIPHER | `02` (DEC) | `03` (AUT) |
| INTERNAL AUTHENTICATE | `03` (AUT) | `02` (DEC) |

## 6 Historical Bytes

Historical bytes are part of the ATR (Answer To Reset) from a card with contacts. An alternative way of reading Historical bytes is a special DO with the Tag `5F52`. The OpenPGP application uses this DO. In the Historical bytes the presence of the DOs 'Card service data byte' and 'Card capabilities' are relevant. The DO is coded according to ISO 7816-4.

The DO 'Historical bytes' (`5F52`) is part of the "Application related data" and can be read with the GET DATA command from within the OpenPGP card application.

The first Historical byte is the "category indicator byte". If the category indicator byte is set to `00`, `10` or `80`, then the format is in accordance with ISO. The OpenPGP application assumes a category indicator byte set to `00`. The remaining Historical bytes consist of optional consecutive COMPACT-TLV data objects. The last 3 bytes are a status indicator byte and two processing status bytes SW1/SW2 (normally `9000`).

**Status indicator byte values:**

| Value | Meaning |
|---|---|
| `00` | No information given. Card does not offer life cycle management, commands TERMINATE DF and ACTIVATE FILE are not supported. |
| `03` | Initialisation state. OpenPGP application can be reset to default values with an ACTIVATE FILE command. |
| `05` | Operational state (activated). Card supports life cycle management, commands TERMINATE DF and ACTIVATE FILE are available. |

The COMPACT-TLV format has a Tag in the first nibble (bit 5-8) and a length in the second nibble (bit 1-4). For the OpenPGP application a TL with `73` is relevant (DO 'Card capabilities' with 3 bytes). A TL with `31` announces a DO 'Card service data' with 1 byte.

### 6.1 Card Capabilities (73)

This interindustry data element consists of three software function tables (1 byte each) according to ISO 7816-4. For the OpenPGP application only the third table (byte 3) is relevant.

**Command chaining, length fields and logical channels (third byte):**

| Bit | Meaning |
|---|---|
| 8 | Command chaining |
| 7 | Extended Lc and Le fields |
| 6 | Extended Length Information in EF.ATR/INFO |
| 5-4 | Logical channel number assignment |
| 3-1 | Maximum number of logical channels |

If Extended Length is announced in bit 7, then the DO "Extended length information" shall be present in the OpenPGP card application.

### 6.2 Card service data (31)

This interindustry data element consists of 1 byte according to ISO 7816-4.

| Bit | Meaning |
|---|---|
| 8 | Application Selection by full DF name (AID) |
| 7 | Application Selection by partial DF name |
| 6 | DOs available in EF.DIR |
| 5 | DOs available in EF.ATR/INFO |
| 4 | Should be set to 1 if Extended Length is supported |
| 3-1 | EF.DIR and EF.ATR/INFO access services by the GET DATA command (BER-TLV). Should be set to `010` if Extended Length is supported. |

Bit indicating Card with MF (`0`) or Card without MF (`1`).

## 7 Commands

The OpenPGP application is based on the functionality of ISO 7816-4, -8 and -9. The communication with a card is in an APDU format (Application Protocol Data Unit) called "Command-Response pair".

**APDU structure:**

| Field | Description | No. of bytes |
|---|---|---|
| CLA | Class byte | 1 |
| INS | Instruction byte | 1 |
| P1/P2 | Parameter bytes | 2 |
| Lc field | Absent for Nc=0, present for Nc>0 | 0, 1 or 3 |
| Command data field | Absent if Nc=0, string of Nc bytes if Nc>0 | Nc |
| Le field | Absent for Ne=0, present for Ne>0 | 0, 1, 2 or 3 |
| Response data field | Absent if Nr=0, string of Nr bytes if Nr>0 | Nr |
| Response trailer | Status bytes SW1-SW2 | 2 |

**APDU rules:**

- In any command APDU with Lc and Le fields, short and extended length fields shall not be combined.
- In a command APDU longer than 5 bytes, extended length is indicated by the first byte after P2 equal to `00`.
- Nc denotes the number of bytes in the command data field. If Lc is absent, Nc is zero.
- A short Lc field consists of one byte not set to `00` (1 to 255 dec.).
- An extended Lc field consists of three bytes: one byte set to `00` followed by two bytes not set to `0000` (1 to 65535 dec.).
- Ne denotes the maximum number of bytes expected in the response data field. If Le is absent, Ne is zero. If byte is `00`, Ne is 256 dec.
- A short Le field consists of one byte with any value.
- An extended Le field consists of either three bytes (one byte `00` + two bytes) if Lc is absent, or two bytes if extended Lc is present. If two bytes are `0000`, Ne is 65536 dec.
- Nr denotes the number of bytes in the response data field. Nr shall be less than or equal to Ne.

### 7.1 Usage of ISO Standard Commands

| Command | INS | P1 | P2 | Comment |
|---|---|---|---|---|
| SELECT | `A4` | `04` | `00` | AID = 1-16 Byte (partial AID is recommended) |
| SELECT DATA | `A5` | `01`/`02`/`03` | `04` | P1 = Occurrence number of DOs with same tag (DO `7F21`) |
| GET DATA | `CA` | xx | xx | Supported as defined for specified DOs |
| GET NEXT DATA | `CC` | xx | xx | Supported as defined for specified DOs |
| VERIFY | `20` | `00`/`FF` | `81`/`82`/`83` | Local PW1 or PW3 |
| CHANGE REFERENCE DATA | `24` | `00` | `81`/`83` | Change of PW1 or PW3 |
| RESET RETRY COUNTER | `2C` | `00`/`02` | `81` | Resets retry counter of PW1 and sets new value |
| PUT DATA | `DA`/`DB` | xx | xx | Supported as defined for specified DOs |
| GENERATE ASYMMETRIC KEY PAIR | `47` | `80`/`81` | `00` | P1=80: Generate key pair; P1=81: Read public key |
| PSO: COMPUTE DIGITAL SIGNATURE | `2A` | `9E` | `9A` | Input: hash (ELC) or DigestInfo (RSA) |
| PSO: DECIPHER | `2A` | `80` | `86` | Input: Padding indicator + cryptogram (RSA/AES); DO for ECDH |
| PSO: ENCIPHER | `2A` | `86` | `80` | Input: Plain data (multiple of 16 bytes) |
| INTERNAL AUTHENTICATE | `88` | `00` | `00` | Authentication input related to algorithm |
| GET RESPONSE | `C0` | `00` | `00` | Used under T=0 and for long DOs |
| GET CHALLENGE | `84` | `00` | `00` | Le defines length of random number |
| TERMINATE DF | `E6` | `00` | `00` | Puts application into termination state |
| ACTIVATE FILE | `44` | `00` | `00` | Resets all DOs to default values |
| MANAGE SECURITY ENVIRONMENT | `22` | `41` | `A4`/`B8` | Set private key for INT-AUT (A4) or PSO:DEC (B8). Optional. |

Reserved: Generate Attestation instruction `FB` (Yubico).

### 7.2 Commands in Detail

In all examples short Lc/Le is used. If the card provides extended Lc/Le then the terminal should extend the fields to a length of 2 or 3 bytes for data length >255 (dec.). Commands that should support Secure Messaging are marked with a Class byte of `0C`.

#### 7.2.1 SELECT

With this command the OpenPGP application in the terminal selects the corresponding application on the card. Only the significant bytes of the AID are presented in the command data. A valid SELECT sets the curConstructedDO pointer to the Virtual Root DO and adds all data objects in the application to the current template. The curDO pointer is undefined, so a following GET/PUT DATA command will always reference the first occurrence of a DO. The command sets all private keys (Key-Ref) to their default bindings.

| Field | Value |
|---|---|
| CLA | `00` |
| INS | `A4` |
| P1 | `04` |
| P2 | `00` |
| Lc | `06` |
| Data | `D2 76 00 01 24 01` |
| Le | `00` |
| Response | FCI or empty |

Example:

```
CLA INS P1 P2 Lc              Le
00  A4  04 00 06 D27600012401 00

Response:
6F1D 6215 8410D2760001240103030000000000F500008A0105 6404 5302BEDD 9000
```

#### 7.2.2 VERIFY

The VERIFY command is used to check the correct password given in the command data and set an appropriate access status for the relevant password.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `20` |
| P1 | `00`/`FF` |
| P2 | `81` (PW1) or `82` (PW1) or `83` (PW3) |
| Lc | xx (min. `06` for PW1, min. `08` for PW3, max see DO `C4`) for UTF-8; `08` for PIN block format 2. Absent for status check or Reset. |
| Data | Corresponding PW in correct format or absent |

**Behavior with P1=`00` and password data:** Verifies the addressed password. PW1 with P2=`81` sets access conditions for PSO:CDS only. PW1 with P2=`82` sets access condition for other functions and remains valid up to reset.

**Behavior with P1=`00` and no data (Lc empty):** Returns actual access status. If verified: `9000`. If not verified: `63CX` where X = retries remaining.

**Behavior with P1=`FF`:** Resets the addressed password to status 'not verified'. Lc shall be empty.

Example:

```
00 20 00 82 06 313233343536
```

#### 7.2.3 CHANGE REFERENCE DATA

With this command the passwords of the application can be changed. The actual PW is part of the command data and will be verified first by the card. The length of the existing password is known in the card, so that neither a delimiter nor padding is necessary for UTF-8 or derived passwords. The length of the new password: Lnew = Lc - Lold.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `24` |
| P1 | `00` |
| P2 | `81` (PW1) or `83` (PW3) |
| Data | Actual PW + New PW |

Length of new UTF-8/derived PW: min. 06 for PW1, min. 08 for PW3. For max length see DO `C4`. For PIN block format 2: two blocks (8 bytes each) concatenated.

Example:

```
00 24 00 81 0C 313233343536 363534333231
```

#### 7.2.4 RESET RETRY COUNTER

With this command the error counter and the value of PW1 can be reset. The new value is stored and the error counter is set to the default value (3). Can be used after correct verification of PW3 (P1=`02`) or by presenting the Resetting Code (P1=`00`).

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `2C` |
| P1 | `00`/`02` |
| P2 | `81` (PW1) |
| Lc | xx (min. `06` for PW1, max see DO `C4`) |
| Data | New PW (P1=`02`) or Resetting Code + New PW (P1=`00`) |

Example:

```
00 2C 00 81 0E 3132333435363738 313233343536
```

#### 7.2.5 SELECT DATA

With this command a DO in the current template can be selected. The command is needed to address DOs with several instances with the same Tag (e.g. `7F21`, Cardholder certificate). A successful command sets the curDO pointer to the addressed DO. Setting the first instance (P1=`00`) will work with every accessible DO, higher values only work for DOs with several instances.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `A5` |
| P1 | xx = Occurrence number to skip (`00`-`02` defined for OpenPGP) |
| P2 | `04` = First occurrence after skipping P1 occurrences with CP in response |
| Data | `60 xx` (General reference DO) containing `5C xx` (Tag list) with Tag of the DO |
| Response | Control Parameters (CP) or empty |

Examples:

```
' Select 1st occurrence of Cardholder certificate (AUT)
00 A5 00 04 06 60 04 5C 02 7F21 00

' Select 2nd occurrence of Cardholder certificate (DEC)
00 A5 01 04 06 60 04 5C 02 7F21 00

' Select 3rd occurrence of Cardholder certificate (SIG)
00 A5 02 04 06 60 04 5C 02 7F21 00
```

#### 7.2.6 GET DATA

With this command DOs can be read from the card. The Tag (simple or constructed) is given in P1/P2 (e.g. `5F50` for URL or `006E` for Application Related Data). For simple DOs only the value is in the response field. For constructed DOs all values are encapsulated with their Tag/Length.

If the DO is longer than the maximum supported length for a response, the card may answer with status bytes `61xx` and return only the first part. The terminal reads remaining data with GET RESPONSE and Le=`00`.

GET DATA with odd INS (`CB`) is used for reading data from EF.DIR and/or EF.ATR/INFO.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `CA`/`CB` |
| P1 | xx (`00` if Tag has length of one byte) |
| P2 | xx |
| Lc | Empty or `02` (odd INS) |
| Data | None or General Reference DO (odd INS) |
| Response | Addressed data or DOs (maybe partially) |
| SW1-SW2 | `9000` or `61xx` or specific status bytes |

Examples:

```
' Read Cardholder Related Data
00 CA 00 65 00
Response: 5B0B 546573743C3C5465737469 5F2D02 6465 5F3501 31 9000

' Read Cardholder certificate (extended Le)
00 CA 7F 21 000000
```

#### 7.2.7 GET NEXT DATA

With this command other instances of DOs with the same Tag can be read from the card. The command refers to the cardholder certificates (`7F21`) that have 3 occurrences.

Reading all certificates in sequence:

1. GET DATA with P1P2=`7F21` returns the 1st occurrence (AUT certificate)
2. GET NEXT DATA with P1P2=`7F21` returns the 2nd occurrence (DEC certificate)
3. GET NEXT DATA with P1P2=`7F21` returns the 3rd occurrence (SIG certificate)

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `CC` |
| P1 | `7F` |
| P2 | `21` |
| Response | Addressed DO |
| SW1-SW2 | `9000` or `61xx` or specific status bytes |

#### 7.2.8 PUT DATA

With this command DOs can be written to the card. The Tag is given in P1/P2. For simple DOs only the value is in the data field (without leading Tag/Length). The command can only be used after correct presentation of PW3 (except DO `0101` and DO `0103` after correct verification of PW1 with No. 82).

For key import in compliance with ISO 7816-8 an Extended header list is supported with an odd INS of the command. In that case P1/P2 has the value `3FFF`.

An empty data field (Lc absent) deletes the content of a DO with variable length, but not the DO itself.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `DA`/`DB` |
| P1 | xx = `00` if Tag has one byte; `3F` for odd INS |
| P2 | xx (`FF` for odd INS) |
| Lc | xx or empty |
| Data | Addressed data or Extended header list or empty |

Example:

```
' Write Name
00 DA 00 5B 0B 546573743C3C5465737469
```

#### 7.2.9 GET RESPONSE

This command is needed under T=0 for some command cases and under any protocol for receiving long data that cannot be transmitted in one response. After receiving status bytes `61xx`, the terminal should send GET RESPONSE with xx or `00` in Le.

| Field | Value |
|---|---|
| CLA | `00` |
| INS | `C0` |
| P1 | `00` |
| P2 | `00` |
| Le | `00` (xx given in previous SW2) |
| SW1-SW2 | `9000` or `61xx` or specific status bytes |

#### 7.2.10 PSO: COMPUTE DIGITAL SIGNATURE

The command for digital signature computation. The hash value (ECDSA) or the DigestInfo is delivered in the data field. Signature key as well as signature algorithm and the related DSI formats are implicitly selected. The command always uses the SIG-key (Key-Ref `01`).

The command is only possible after correct presentation of PW1 with No. 81. The command internally checks the PW1 Status byte DO (first byte): if the value is `00`, the access condition (No. 81 of PW1) is reset and the PW has to be verified again for the following command.

It is possible to use the command outside of the OpenPGP environment (e.g. S-MIME), for that reason it is possible to store a related certificate (Tag `7F21`) as 3rd occurrence into the card.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `2A` |
| P1 | `9E` |
| P2 | `9A` |
| Lc | Length of subsequent data field |
| Data | Hash value (ELC) or DigestInfo (RSA) |
| Response | Digital signature |

**DSI format for RSA (PKCS #1):**

The DSI is generated internally by the card:

| Field | Value |
|---|---|
| Start byte | `00` |
| Block type | `01` |
| Padding string (PS) | `FF...FF` (N-3-L bytes) |
| Separator | `00` |
| DigestInfo | L bytes |

The card checks that the DigestInfo in the command data field is not longer than 40% of the length of the modulus of the signature key.

**DSI for ECDSA:**

The DSI consists of the hash value (28, 32, 48 or 64 bytes, dec.). If the required DSI for the computation is longer than the hash value, then the DSI is filled with leading zero bits by the card.

Example (RSA with SHA-512):

```
00 2A 9E 9A 53
3051300D060960864801650304020305000440
BEE92930604C4533052389A321F206C5B11EF8D7CB2381F2B83BECFC40BA2570240D4FA11D2DD406AEF8E74AE60F586C9046A2797195861BE6F1E03FDAF5C28D
00
```

##### 7.2.10.1 Hash Algorithms

The following hash algorithms are supported by RFC 4880:

| Hash algorithm | Length of hash-code (dec.) |
|---|---|
| SHA-256 | 32 bytes |
| SHA-384 | 48 bytes |
| SHA-512 | 64 bytes |

##### 7.2.10.2 DigestInfo for RSA

**SHA-256:**

```
30 31 30 0D 06 09 608648016503040201 05 00 04 20 xx...xx
                  OID: {2.16.840.1.101.3.4.2.1}       hash-code
```

**SHA-384:**

```
30 41 30 0D 06 09 608648016503040202 05 00 04 30 xx...xx
                  OID: {2.16.840.1.101.3.4.2.2}       hash-code
```

**SHA-512:**

```
30 51 30 0D 06 09 608648016503040203 05 00 04 40 xx...xx
                  OID: {2.16.840.1.101.3.4.2.3}       hash-code
```

#### 7.2.11 PSO: DECIPHER

The command is used by the application as key decipherment service. The command can be used after correct presentation of PW1 (with No. 82) only.

For confidential document exchange:

- The key transport is organised by enciphering the content encryption key with the receiver's public key.
- The document enciphering is done with a symmetrical algorithm (e.g. AES).
- The card performs key decryption applying the private key for decryption to the cryptogram in the data field.

**RSA:** The command input (except padding indicator byte) shall be formatted according to PKCS#1 before encryption:

| Field | Value |
|---|---|
| Start byte | `00` |
| Block type | `02` |
| Padding string (PS) | Non-zero-random-bytes (N-3-L bytes, at least 8) |
| Separator | `00` |
| Message | L bytes |

The Padding indicator byte (`00`) and the encrypted message is given in the command data. The card decrypts, checks PKCS#1 padding conformance, and returns the plain text.

**ECDH:** The card supports partial decrypt only. Input is a cipher DO:

```
A6 xx   Cipher DO
  7F49 xx   Public Key DO
    86 xx     External Public Key (04 || x || y, uncompressed)
```

The card calculates the shared secret using ECDH. The shared secret is returned in the response.

**AES:** By option (announced in Extended Capabilities) the card supports decryption with an AES-key stored in DO (`D5`). Padding indicator byte (`02`) followed by encrypted data. CBC mode with ICV of zero bytes.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `2A` |
| P1 | `80` (Return plain value) |
| P2 | `86` (Enciphered data present) |
| Lc | Length of subsequent data field |
| Data | Padding indicator (`00` for RSA, `02` for AES) + cryptogram; or Cipher DO `A6` for ECDH |
| Response | Plain data (RSA/AES) / Shared secret (ECDH) |

The command can be used with the DEC-Key (Key-Ref `02`) or the AUT-key (Key-Ref `03`) if MSE is available.

#### 7.2.12 PSO: ENCIPHER

The optional command (announced in Extended Capabilities) can be used as encipherment service. Requires correct presentation of PW1 (with No. 82).

The command supports encryption with an AES-key stored in DO (`D5`). Input shall be a multiple of 16 bytes. CBC mode with ICV of zero bytes.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `2A` |
| P1 | `86` (Return enciphered data with Padding indicator) |
| P2 | `80` (Plain data present) |
| Lc | 16 or multiple of 16 |
| Data | Plain data |
| Response | Padding indicator byte (`02`) followed by cryptogram |

Example:

```
CLA INS P1 P2 Lc                                  Le
00  2A  86 80 10 00112233445566778899AABBCCDDEEFF 00

Response: 0262F679BE2BF0D931641E039CA3401BB2 9000
```

#### 7.2.13 INTERNAL AUTHENTICATE

The INTERNAL AUTHENTICATE command can be used for Client/Server authentication. The card provides this command for asymmetric algorithms. The input data shall be an Authentication Input (AI) compliant with PKCS#1 for RSA; for ECDSA the input is a hash value only. Requires correct presentation of PW1 (with No. 82).

The card checks in case of RSA that the AI is not longer than 40% of the modulus length.

**PKCS#1 Padding for RSA:**

| Field | Value |
|---|---|
| Start byte | `00` |
| Block type | `01` |
| Padding string (PS) | `FF...FF` (N-3-L bytes) |
| Separator | `00` |
| Authentication Input (AI) | L bytes |

The card calculates: sign(SKAut)[`00` | `01` | PS | `00` | AI] and returns the result.

**ECDSA:** The AI consists of the hash value (28, 32, 48 or 64 bytes). If required AI is longer than hash value, it is filled with leading zero bits.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `88` |
| P1 | `00` |
| P2 | `00` |
| Lc | Length of AI. For RSA: Lc <= 0.4*N (e.g. <=102 for 2048 bit). For ECDSA: hash value length. |
| Data | Authentication Input (AI) |
| Response | Signature |

The command can be used with the AUT-key (Key-Ref `03`) or the DEC-Key (Key-Ref `02`) if MSE is available.

Example:

```
00 88 00 00 0A 546573742D446174656E 00
```

##### 7.2.13.1 Client/Server Authentication

This specification covers only the case where the card performs a digital signature computation applying the private key for authentication in an INTERNAL AUTHENTICATE command. The mechanism can be used with Secure Shell (SSH), PK Kerberos, SSL/TLS or WTLS. All these protocols use PKCS #1 padding format in the case of RSA.

If a process needs a certificate from the card that is not provided by OpenPGP (e.g. x.509), then it can be stored in the DO 'Cardholder certificate' (`7F21` AUT) as 1st occurrence.

#### 7.2.14 GENERATE ASYMMETRIC KEY PAIR

This command either initiates the generation and storing of an asymmetric key pair, or returns the public key of a previously generated/imported key pair. The card should use 65537 dec. (`010001`) as default value for e. The command does not set the values of the corresponding fingerprint. Generation of a key pair for digital signature resets the signature counter to zero (`000000`).

Requires correct presentation of PW3 for key pair generation. Reading of a public key is always possible.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `47` |
| P1 | `80` = Generation of key pair; `81` = Reading of actual public key template |
| P2 | `00` |
| Lc | `02` or `05` |
| Data | CRT for relevant function |
| Response | Public key as a set of data objects |
| SW1-SW2 | `9000` or specific status bytes |

**CRTs (Control Reference Templates):**

| CRT | Key |
|---|---|
| `B6 00` or `B6 03 84 01 01` | Digital signature |
| `B8 00` or `B8 03 84 01 02` | Confidentiality |
| `A4 00` or `A4 03 84 01 03` | Authentication |

**Response DOs for RSA:**

```
7F49 xx   Set of public key data objects
  81 xx     Modulus (n)
  82 xx     Public exponent (e, e.g. 65537 dec.)
```

**Response DOs for ECDSA/ECDH:**

```
7F49 xx   Set of public key data objects
  86 xx     Public key (04 || x || y, uncompressed format)
```

Example:

```
00 47 80 00 000002 B600 0000

Response: 7F49 820109 81 820100 [modulus] 82 04 00010001 9000
```

#### 7.2.15 GET CHALLENGE

This optional command (announced in Extended Capabilities) generates a random number of the length given in Le. The maximum length is announced in Extended Capabilities. Mandatory if the card supports Secure Messaging.

| Field | Value |
|---|---|
| CLA | `00` |
| INS | `84` |
| P1 | `00` |
| P2 | `00` |
| Le | xx (`01`-`FF` for Short Le, `0001`-maximum for Extended Le) |
| Response | Challenge with length xx |

Example:

```
00 84 00 00 0A
Response: FBEA790A2107506F9430 9000
```

#### 7.2.16 TERMINATE DF

This optional command (announced in Life Cycle Status indicator in Historical bytes) sets the Life Cycle Status indicator to `03` and puts the card into initialisation state. No commands can be used except SELECT (which returns `6285`). After a Reset and new selection, ACTIVATE FILE is possible.

The command is allowed after correct verification of PW3 or SM. If PW3 is blocked or not accessible and SM is disabled, then TERMINATE can be used without access conditions.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `E6` |
| P1 | `00` |
| P2 | `00` |

Example: `00 E6 00 00`

#### 7.2.17 ACTIVATE FILE

This optional command (announced in Life Cycle Status indicator in Historical bytes) can be used to reset all values (DOs, Keys, PWs etc.) to their default values. The command has effect only if the life cycle status is in initialisation state (indicator `03`). If used in operational state, it returns `9000` but nothing changes (dummy command). Can be used directly after TERMINATE DF without resetting the card.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `44` |
| P1 | `00` |
| P2 | `00` |

Example: `00 44 00 00`

#### 7.2.18 MANAGE SECURITY ENVIRONMENT

This optional command (announced in Extended Capabilities) assigns a specific key to a command. After selecting the OpenPGP application the private keys are linked to defaults:

- Signature key (Key-Ref `01`) bound to PSO:COMPUTE DIGITAL SIGNATURE
- Decryption key (Key-Ref `02`) bound to PSO:DECIPHER
- Authentication key (Key-Ref `03`) bound to INTERNAL AUTHENTICATE

The DEC-key (Key-Ref `02`) can be assigned to INTERNAL AUTHENTICATE and the AUT-Key (Key-Ref `03`) can be linked to PSO:DECIPHER. The new assignment is valid until a new SET with MSE, card reset, or application select.

| Field | Value |
|---|---|
| CLA | `00`/`0C` |
| INS | `22` |
| P1 | `41` (SET for computation, decipherment, internal authentication and key agreement) |
| P2 | `A4` (Authentication) / `B8` (Confidentiality) |
| Data | `83 01 xx` (Reference for a secret key): xx = `02` for DEC-Key, `03` for AUT-Key |

Example:

```
00 22 41 A4 03 830102
```

### 7.3 Command Usage under Different I/O Protocols

For the OpenPGP application the T=1 protocol (ISO 7816-3) is recommended for cards with contacts. Other protocols are possible. The OpenPGP application is designed to run under every protocol (e.g. T=0, contactless). If contactless protocols (e.g. ISO 14443) are implemented, card and reader should support Secure Messaging (e.g. VERIFY) to avoid data tracking 'over the air'.

### 7.4 Class Byte Definitions

| CLA | Description |
|---|---|
| `00` | CLA without SM (last or only command of a chain) |
| `0C` | CLA with SM and header authentication (last or only command of a chain) |
| `10` | CLA without SM (command is not the last command of a chain) |
| `1C` | CLA with SM and header authentication (command is not the last command of a chain) |

### 7.5 Secure Messaging (SM)

The OpenPGP application defines secure messaging with static keys in this version and uses a variant of SM from EN 419212 with AES without Send Sequence Counter (CBC mode). Command data are encrypted first and then protected by a cryptogram. SM is optional and announced in Extended Capabilities.

SM is designed as a replacement of the Admin-PW (PW3) and can be used to change data objects online. It is highly recommended to use SM for security related commands (e.g. VERIFY) if the application runs in contactless mode.

SM is defined for AES with 128 or 256 bit. The related keys are stored in DOs 'SM Key-ENC' (`D1`) and 'SM Key-MAC' (`D2`). By default the content is empty and SM will not work. Keys can be set with PUT DATA after correct PW3 verification. A command with correct SM has the same access condition as VERIFY with PW3.

**Rules for SM usage:**

- For a command with even INS: command/response data is encrypted and capsulated in Tag `87` with padding indicator (`01`).
- For a command with odd INS: data is encrypted and capsulated in Tag `85` without padding indicator.
- Commands with response (Le not empty) have a protected Le-field (Tag `97`) in the command data.
- Commands with response have a protected processing status (Tag `99`) in the response.
- Commands without response (Case 3) have no processing status and/or MAC in the response field (SW1SW2 only).
- All SM-commands have at least an unencrypted MAC (Tag `8E`) in the command data field.
- A random number (RND) of 16 bytes is used as Initial Chaining Value (ICV). Before each SM command, the terminal shall read a RND with GET CHALLENGE (16 bytes). The last challenge is internally used as ICV and is valid for one command and the response only.
- Encryption is done first in CBC-Mode with ICV = RND.
- MACing is done on the encrypted data with ICV = RND in CMAC-Mode.

**SM key management:**

- If existing keys are replaced with PUT DATA, the card shall use the new values for the calculation of the response.
- Deletion of SM-keys should be done simultaneous with DO `F4`, otherwise SM functionality is undefined.
- A key is deleted by writing an empty data string with PUT DATA.

#### 7.5.1 Proprietary SM

The card or application may support other variants of Secure Messaging, indicated in Extended Capabilities with specific coding in the Class byte. The coding and usage are not part of this specification.

### 7.6 Logical Channels

The OpenPGP application does not use logical channels in this version. Channel number zero is assumed for all commands.

### 7.7 Command Chaining

If command data are too long for a single command (e.g. PSO:DEC with RSA 2048 and Short length only) a card may provide command chaining. The feature is announced in card capabilities in the Historical bytes.

If chaining is used, the CLA shall be set to the appropriate value and the command data consist of the first block. The card stores the data internally and waits for a follow-up command with the same INS/P1/P2. Execution occurs with the whole data from all previous commands when a command with no chaining bit in CLA is received.

The length of a data field in a command with chaining bit should be equal to the maximum input buffer announced in ATR/INFO. Chaining can be combined with Secure Messaging. For performance reasons chaining should be avoided.

### 7.8 Life Cycle Management

ISO 7816 offers no command directly to RESET a card, but it can be done with Life Cycle Status (LCS). A card can have a life cycle from 'creation state' to 'initialisation state' to 'operational state' (activated or deactivated) up to 'termination state'.

The solution for the OpenPGP application uses an application specific secondary state:

1. The ACTIVATE FILE command (related to a DF) resets all values to default (user DOs empty, PWs to default values, keys/fingerprints empty).
2. After termination, the OpenPGP application falls back to initialisation state, then can be renewed by ACTIVATE FILE.

This behaviour is optional and announced in the Life Cycle Status indicator in the Historical bytes.

### 7.9 Status Bytes

After a command the chip returns a pair of status bytes (return code). All codings of ISO 7816-4 are valid.

| SW1 | SW2 | Meaning |
|---|---|---|
| `61` | xx | Command correct, xx bytes available in response |
| `62` | `85` | Selected file or DO in termination state |
| `63` | `CX` | Password not checked, X = number of further allowed retries |
| `64` | `02`-`80` | Triggering by the card (`0E` = Out of Memory) |
| `65` | `81` | Memory failure |
| `66` | `00` | Security-related issues (reserved for UIF) |
| `67` | `00` | Wrong length (Lc and/or Le) |
| `68` | `81` | Logical channel not supported |
| `68` | `82` | Secure messaging not supported |
| `68` | `83` | Last command of the chain expected |
| `68` | `84` | Command chaining not supported |
| `69` | `82` | Security status not satisfied |
| `69` | `83` | PW wrong (Authentication method blocked) |
| `69` | `84` | PW not checked (command not allowed) |
| `69` | `85` | Condition of use not satisfied |
| `69` | `87` | Expected secure messaging DOs missing (e.g. SM-key) |
| `69` | `88` | SM data objects incorrect (e.g. wrong TLV-structure) |
| `6A` | `80` | Incorrect parameters in the command data field |
| `6A` | `82` | File or application not found |
| `6A` | `88` | Referenced data, reference data or DO not found |
| `6B` | `00` | Wrong parameters P1-P2 |
| `6D` | `00` | Instruction code (INS) not supported or invalid |
| `6E` | `00` | Class (CLA) not supported |
| `6F` | `00` | No precise diagnosis |
| `90` | `00` | Command correct |

## 8 Literature

- BSI (2019): BSI TR-02102-1, Cryptographic Mechanisms: Recommendations and Key Lengths
- EN 419212-1 (2017): Application Interface for Secure Elements for Electronic Identification, Authentication and Trusted Services, Part 1: Introduction and common definitions
- EN 419212-2 (2018): Part 2: Signature and Seal Services
- EN 419212-3 (2017): Part 3: Device Authentication Protocols
- EN 419212-4 (2018): Part 4: Privacy specific Protocols
- EN 419212-5 (2018): Part 5: Trusted eServices
- Fontaine, Arnaud (2016): Secure Messaging for OpenPGP card version 3.x
- gematik (2019): Einführung der Gesundheitskarte – Spezifikation des Card Operating System (COS), Version 3.12.0
- ISO/IEC 7816-3 (2006): Identification cards - Integrated circuit cards - Part 3: Cards with contacts: Electrical interface and transmission protocols
- ISO/IEC 7816-4 (2015): Identification cards - Integrated circuit cards - Part 4: Organization, security and commands for interchange
- ISO/IEC 7816-6: Identification cards - Integrated circuit cards - Part 6: Interindustry data elements for interchange
- ISO/IEC 7816-8: Identification cards - Integrated circuit cards - Part 8: Commands for security operations
- ISO/IEC 7816-9: Identification cards - Integrated circuit cards - Part 9: Commands for card management
- ISO 9564-1 (2017): Financial services, Personal Identification Number (PIN) management and security
- ISO/IEC 18328-3: Identification cards – ICC managed devices, Part 3: Organization, security and commands for interchange
- RSA Laboratories (2012): PKCS #1 v2.2: RSA Cryptography Standard
- RFC 4880 (2007): OpenPGP Message Format
- RFC 6637 (2012): Elliptic Curve Cryptography (ECC) in OpenPGP
- Yubico (2019): OpenPGP Attestation

## 9 Flow Charts

The communication scenarios illustrate some possibilities for the use of the OpenPGP application. Only a few functions are described. The data in the commands may not be complete and are informative only.

The application sequences apply to the application structure described in the specification and are made possible by the global commands provided to the card by the operating system, taking account of the security structure.

Standard return codes, header information and error events are not included for reasons of clarity. The scenarios are intended to clarify the essential mechanisms of the application and facilitate understanding. They are not intended to serve as the only basis for terminal program realisation.

### 9.1 Application Selection reading main DOs

1. SELECT application (`00 A4 04 00 06 D27600012401`)
2. GET DATA Application Related Data (`00 CA 00 6E 00`)
3. GET DATA Cardholder Related Data (`00 CA 00 65 00`)
4. GET DATA Security Support Template (`00 CA 00 7A 00`)

### 9.2 Reading optional Data objects

1. GET DATA URL (`00 CA 5F 50 00`)
2. GET DATA Login Data (`00 CA 00 5E 00`)
3. GET DATA Private Use DOs (`00 CA 01 01 00`, etc.)

### 9.3 Compute Digital Signature

1. VERIFY PW1 No. 81 (`00 20 00 81 xx [PW1]`)
2. PSO: COMPUTE DIGITAL SIGNATURE (`00 2A 9E 9A xx [DigestInfo/Hash] 00`)
3. Response: Digital signature

### 9.4 Decrypt Message

1. VERIFY PW1 No. 82 (`00 20 00 82 xx [PW1]`)
2. PSO: DECIPHER (`00 2A 80 86 xx [00 + Cryptogram] 00`)
3. Response: Plain text (content encryption key)

### 9.5 Generate Private Key

1. VERIFY PW3 (`00 20 00 83 xx [PW3]`)
2. GENERATE ASYMMETRIC KEY PAIR (`00 47 80 00 02 B600 0000`)
3. Response: Public key (DO `7F49`)
4. PUT DATA Fingerprint (`00 DA 00 C7 14 [fingerprint]`)
5. PUT DATA Generation date/time (`00 DA 00 CE 04 [timestamp]`)

### 9.6 Client/Server Authentication

1. VERIFY PW1 No. 82 (`00 20 00 82 xx [PW1]`)
2. INTERNAL AUTHENTICATE (`00 88 00 00 xx [AI] 00`)
3. Response: Signature

### 9.7 Storage of Cardholder Certificates

1. VERIFY PW3 (`00 20 00 83 xx [PW3]`)
2. SELECT DATA 1st occurrence (`00 A5 00 04 06 60 04 5C 02 7F21`)
3. PUT DATA Cardholder certificate AUT (`00 DA 7F 21 xx [certificate]`)
4. SELECT DATA 2nd occurrence (`00 A5 01 04 06 60 04 5C 02 7F21`)
5. PUT DATA Cardholder certificate DEC (`00 DA 7F 21 xx [certificate]`)
6. SELECT DATA 3rd occurrence (`00 A5 02 04 06 60 04 5C 02 7F21`)
7. PUT DATA Cardholder certificate SIG (`00 DA 7F 21 xx [certificate]`)

## 10 Domain Parameters of Supported Elliptic Curves

### ansix9p256r1

OID = `{1.2.840.10045.3.1.7}` = `2A8648CE3D030107`

Domain parameters from [ANSI X9.62], identical with [FIPS 186-4].

| Parameter | Value |
|---|---|
| p | `FFFFFFFF00000001000000000000000000000000FFFFFFFFFFFFFFFFFFFFFFFF` |
| a | `FFFFFFFF00000001000000000000000000000000FFFFFFFFFFFFFFFFFFFFFFFC` |
| b | `5AC635D8AA3A93E7B3EBBD55769886BC651D06B0CC53B0F63BCE3C3E27D2604B` |
| G (compressed) | `036B17D1F2E12C4247F8BCE6E563A440F277037D812DEB33A0F4A13945D898C296` |
| xg | `6B17D1F2E12C4247F8BCE6E563A440F277037D812DEB33A0F4A13945D898C296` |
| yg | `4FE342E2FE1A7F9B8EE7EB4A7C0F9E162BCE33576B315ECECBB6406837BF51F5` |
| n | `FFFFFFFF00000000FFFFFFFFFFFFFFFFBCE6FAADA7179E84F3B9CAC2FC632551` |

### ansix9p384r1

OID = `{1.3.132.0.34}` = `2B81040022`

| Parameter | Value |
|---|---|
| p | `FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFFFF0000000000000000FFFFFFFF` |
| a | `FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFFFF0000000000000000FFFFFFFC` |
| G (compressed) | `03AA87CA22BE8B05378EB1C71EF320AD746E1D3B628BA79B9859F741E082542A385502F25DBF55296C3A545E3872760AB7` |
| xg | `AA87CA22BE8B05378EB1C71EF320AD746E1D3B628BA79B9859F741E082542A385502F25DBF55296C3A545E3872760AB7` |
| yg | `3617DE4A96262C6F5D9E98BF9292DC29F8F41DBD289A147CE9DA3113B5F0B8C00A60B1CE1D7E819D7A431D7C90EA0E5F` |
| n | `FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFC7634D81F4372DDF581A0DB248B0A77AECEC196ACCC52973` |

### ansix9p521r1

OID = `{1.3.132.0.35}` = `2B81040023`

| Parameter | Value |
|---|---|
| p | `01FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF` |
| a | `01FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFC` |
| b | `0051953EB9618E1C9A1F929A21A0B68540EEA2DA725B99B315F3B8B489918EF109E156193951EC7E937B1652C0BD3BB1BF073573DF883D2C34F1EF451FD46B503F00` |
| G (compressed) | `0200C6858E06B70404E9CD9E3ECB662395B4429C648139053FB521F828AF606B4D3DBAA14B5E77EFE75928FE1DC127A2FFA8DE3348B3C1856A429BF97E7E31C2E5BD66` |
| xg | `000000C6858E06B70404E9CD9E3ECB662395B4429C648139053FB521F828AF606B4D3DBAA14B5E77EFE75928FE1DC127A2FFA8DE3348B3C1856A429BF97E7E31C2E5BD66` |
| yg | `0000011839296A789A3BC0045C8A5FB42C7D1BD998F54449579B446817AFBD17273E662C97EE72995EF42640C550B9013FAD0761353C7086A272C24088BE94769FD16650` |
| n | `01FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFA51868783BF2F966B7FCC0148F709A5D03BB5C9B8899C47AEBB6FB71E91386409` |

### brainpoolP256r1

OID = `{1.3.36.3.3.2.8.1.1.7}` = `2B2403030208010107`

Domain parameters from [RFC5639].

| Parameter | Value |
|---|---|
| p | `A9FB57DBA1EEA9BC3E660A909D838D726E3BF623D52620282013481D1F6E5377` |
| a | `7D5A0975FC2C3057EEF67530417AFFE7FB8055C126DC5C6CE94A4B44F330B5D9` |
| b | `26DC5C6CE94A4B44F330B5D9BBD77CBF958416295CF7E1CE6BCCDC18FF8C07B6` |
| xg | `8BD2AEB9CB7E57CB2C4B482FFC81B7AFB9DE27E1E3BD23C23A4453BD9ACE3262` |
| yg | `547EF835C3DAC4FD97F8461A14611DC9C27745132DED8E545C1D54C72F046997` |
| n | `A9FB57DBA1EEA9BC3E660A909D838D718C397AA3B561A6F7901E0E82974856A7` |

### brainpoolP384r1

OID = `{1.3.36.3.3.2.8.1.1.11}` = `2B240303020801010B`

| Parameter | Value |
|---|---|
| p | `8CB91E82A3386D280F5D6F7E50E641DF152F7109ED5456B412B1DA197FB71123ACD3A729901D1A71874700133107EC53` |
| a | `7BC382C63D8C150C3C72080ACE05AFA0C2BEA28E4FB22787139165EFBA91F90F8AA5814A503AD4EB04A8C7DD22CE2826` |
| b | `04A8C7DD22CE28268B39B55416F0447C2FB77DE107DCD2A62E880EA53EEB62D57CB4390295DBC9943AB78696FA504C11` |
| xg | `1D1C64F068CF45FFA2A63A81B7C13F6B8847A3E77EF14FE3DB7FCAFE0CBD10E8E826E03436D646AAEF87B2E247D4AF1E` |
| yg | `8ABE1D7520F9C2A45CB1EB8E95CFD55262B70B29FEEC5864E19C054FF99129280E46462117791811142820341263C5315` |
| n | `8CB91E82A3386D280F5D6F7E50E641DF152F7109ED5456B31F166E6CAC0425A7CF3AB6AF6B7FC3103B883202E9046565` |

### brainpoolP512r1

OID = `{1.3.36.3.3.2.8.1.1.13}` = `2B240303020801010D`

| Parameter | Value |
|---|---|
| p | `AADD9DB8DBE9C48B3FD4E6AE33C9FC07CB308DB3B3C9D20ED6639CCA703308717D4D9B009BC66842AECDA12AE6A380E62881FF2F2D82C68528AA6056583A48F3` |
| a | `7830A3318B603B89E2327145AC234CC594CBDD8D3DF91610A83441CAEA9863BC2DED5D5AA8253AA10A2EF1C98B9AC8B57F1117A72BF2C7B9E7C1AC4D77FC94CA` |
| b | `3DF91610A83441CAEA9863BC2DED5D5AA8253AA10A2EF1C98B9AC8B57F1117A72BF2C7B9E7C1AC4D77FC94CADC083E67984050B75EBAE5DD2809BD638016F723` |
| xg | `81AEE4BDD82ED9645A21322E9C4C6A9385ED9F70B5D916C1B43B62EEF4D0098EFF3B1F78E2D0D48D50D1687B93B97D5F7C6D5047406A5E688B352209BCB9F822` |
| yg | `7DDE385D566332ECC0EABFA9CF7822FDF209F70024A57B1AA000C55B881F8111B2DCDE494A5F485E5BCA4BD88A2763AED1CA2B2FA8F0540678CD1E0F3AD80892` |
| n | `AADD9DB8DBE9C48B3FD4E6AE33C9FC07CB308DB3B3C9D20ED6639CCA70330870553E5C414CA92619418661197FAC10471DB1D381085DDADDB58796829CA90069` |
