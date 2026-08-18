---
title: "GlobalPlatform Card Specification - ISO Framework"
standard: "GPC_SPE_093"
version: "1.0"
publisher: "GlobalPlatform"
topic: "ISO 7816 framework for GlobalPlatform card management"
---

# GlobalPlatform Card Specification - ISO Framework

## 1  Introduction
This document proposes a framework based on the GlobalPlatform Card Specification [GPCS] that is
([7816-4]), and
compliant with
ISO/IEC 24727-2 ([24727-2]). In this specification, card content operations are protected by the Secure
Channel Protocol `'03'` as defined in GPCS Amendment D [Amd D]. Further precisions on the usage of this protocol are given in this document.

ISO specifications

ISO/IEC 7816-13

ISO/IEC 7816-4

([7816-13]),

This specification describes the ISO Security Domain (ISO-SD), which is a specific implementation of
Security Domain that is compatible with the latest ISO specifications. In particular, an ISO-SD shall support an alternative set of commands, compatible with [7816-13], giving access to card content management,
Secure Channel initiation, and personalization functions.

### 1.1 Audience

This document is intended primarily for card manufacturers and application developers developing
GlobalPlatform card implementations.

It is assumed that the reader is familiar with smart cards and smart card production, and in particular familiar with [GPCS].

### 1.3 References

Standard / Specification Description

Ref

Table 1-1: Normative References

GlobalPlatform Card
Specification

GPCS Amendment D

[GPCS]

Secure Channel Protocol 03 – GlobalPlatform Card
Specification v 2.2 – Amendment D, v1.1, September 2009

[Amd D]

ISO/IEC 7816-3: 2006

Identification cards – Integrated circuit cards – Part 3: Cards with contacts – Electrical interface and transmission protocols

[7816-3]

ISO/IEC 7816-4: 2013

Identification cards – Integrated circuit cards – Part 4:
Organization, security and commands for interchange

ISO/IEC 7816-6: 2004

Identification cards – Integrated circuit cards – Part 6:
Interindustry data elements for interchange

ISO/IEC 7816-13: 2007

Identification cards – Integrated circuit cards – Part 13:
Commands for application management in a multi-application environment

[7816-4]

[7816-6]

[7816-13]

Standard / Specification Description

ISO/IEC 8825-1: 2008

Information technology – ASN.1 encoding rules: Specification of Basic Encoding Rules (BER), Canonical Encoding Rules
(CER) and Distinguished Encoding Rules (DER)

Ref

[8825-1]

ISO/IEC 24727-2: 2008

Identification cards – Integrated circuit card programming interfaces – Part 2: Generic card interface

[24727-2]

GICS part 1 v0.90 and
part 2 v0.23

Generic Identity Command Set (Specification from INCITS
B10.12 part 1 & part 2)

FIPS PUB 186-3

Digital Signature Standard (DSS)

[GICS]

[FIPS]

NIST SP 800-38B

Recommendation for Block Cipher Modes of Operation: The
CMAC Mode for Authentication

[SP800-38b]

RFC 5639

Elliptic Curve Cryptography (ECC) Brainpool Standard Curves and Curve Generation

[5639]

### 1.4 Terminology and Definitions

Selected technical terms used in this document are included in Table 1-2. Additional technical terms are defined in [GPCS].

Term

Definition

Table 1-2: Terminology and Definitions

Application Dedicated File
(ADF)

A structure hosting a Control Parameter Template and an application.

The application could implement the Generic Identity Command Set specification [GICS].

Reference Data Qualifier

Term used in [7816-4] for the Object Identifier of a Security Object (that is, a Key Identifier). In this specification, the Reference Data Qualifier is the
second byte of the Security Object Number.

### 1.5 Abbreviations and Notations

Hexadecimal values are enclosed in straight single quotation marks (example: `'0F'`).

Selected abbreviations used in this document are included in Table 1-3. Additional abbreviations are defined in [GPCS].

Abbreviation / Notation Meaning

Table 1-3: Abbreviations and Notations

ACD

ADF

AES

AID

AM

AMB

AMF

AMR

APDU

BER-TLV

C_DECRYPTION

C_MAC

CBC

CCD

CIN

CLA

CLF

CP

CRT

DF

DO

ECC

EF

ELF

Application Capability Descriptor

Application Dedicated File

Advanced Encryption Standard

Application Identifier

AID is used in Java Card specifications and most GlobalPlatform specifications.

Application Dedicated File Name, used in this specification and ISO specifications, is equivalent.

Authorized Management (GlobalPlatform privilege)

Access Mode Byte

Access Mode Field

APPLICATION MANAGEMENT REQUEST command

Application Protocol Data Unit

Basic Encoding Rules – Tag Length Value

The Secure Channel’s Security Level indicator value specifying that the data field of each APDU command is required to be encrypted.

The Secure Channel’s Security Level indicator value specifying that a MAC is required for each APDU command.

Cipher Block Chaining

Card Capability Descriptor

Card Identification Number

CLAss Byte

ContactLess Frontend

Control Parameters

Control Reference Template

Dedicated File

Data Object

Elliptic Curve Cryptography

Elementary File

Elementary Load File

Abbreviation / Notation Meaning

FCI

FMD

GICS

IIN

File Control Information

File Management Data

Generic Identity Command Set, as defined in GICS part 1 and part 2 ([GICS])

Issuer Identification Number

INCITS

InterNational Committee for Information Technology Standards

INS

ISD

ISO

INStruction Byte

Issuer Security Domain

International Organization for Standardization

ISO-SD

ISO Security Domain

KDF

Lc

Le

Len

MAC

MF

N/A

OID

Key Derivation Function

Exact length of command data in a case 3 or case 4 command

Maximum length of data expected in response to a case 2 or case 4 command

Length

Message Authentication Code

Master File

Not Applicable

Object IDentifier

R_ENCRYPTION

Response Encryption

R_MAC

Response MAC

SCB

SCP

SE

SEID

SIM

SM

SPT

SSD

SWP/HCI

S-ENC

S-MAC

S-RMAC

T=0

T=1

Security Condition Byte

Secure Channel Protocol

Security Environment

Security Environment ID

Subscriber Identity Module

Secure Messaging

Security Parameter Template

Supplementary Security Domain

Single Wire Protocol/Host Controller Interface

Secure Channel command and response encryption key

Secure Channel C-MAC session key

Secure Channel R-MAC session key

Character-oriented asynchronous half duplex transmission protocol

Block-oriented asynchronous half duplex transmission protocol

Abbreviation / Notation Meaning

T=CL

TLV

USB

Var

Transmission protocol defined in ISO 14443-4 for contactless cards

Tag Length Value

Universal Serial Bus

Variable

### 1.6 Revision History

Table 1-4: Revision History

Date

Version

Description

March 2014

### 1.0 Initial release

## 2 General Definitions

### 2.1 Class Byte (CLA)

In order to support the ISO command chaining mechanism, bit 5 of the CLASS byte (CLA) is defined according to Table 2-1.

Table 2-1: CLA Byte Coding

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

–

–

–

–

–

–

–

–

–

–

x(*)

x(*)

x(*)

x(*)

x(*) Command is last or only command of a chain

x(*) Command is not the last command of a chain

x(*) No secure messaging

x(*) Secure messaging with authenticated command header

(See [7816-4] § 5.4.1.)

(*) Bit 2 and bit 1 define the logical channel used to transmit the command to an application.

### 2.2 Instruction Byte (INS)

As defined in [7816-4] § 5.5, in the inter-industry class, bit 1 of INS indicates a data field format as follows:

•

•

If bit 1 is set to 0 (even INS code), then no indication is provided.

If bit 1 is set to 1 (odd INS code), then BER-TLV encoding shall apply.

### 2.3 Cryptographic Mechanism Reference Values

The reference values listed in Table 2-2 are used in the Security Object Number, the GENERAL
AUTHENTICATE command, and Control Parameters of keys and ADFs.

All cryptographic mechanisms are not mandatory and some may be not supported by the card.

Reference Value

Cryptographic Algorithm Mode

Table 2-2: Cryptographic Mechanism Reference

`'00'`

`'01'`

`'03'`

`'04'`

`'06'`

`'07'`

3 Key Triple DES – ECB

2 Key Triple DES – ECB

3 Key Triple DES – ECB

3 Key Triple DES – CBC

RSA 1024 bit modulus, 65,537 ≤ exponent ≤ 2864 – 1

RSA 2048 bit modulus, 65,537≤ exponent ≤ 21824 – 1

`'08'` or `'09'`

`'0A'` or `'0B'`

`'0C'` or `'0D'`

AES-128

AES-192

AES-256

`'0E'`

`'11'`

`'14'`

`'15'`

`'20'`

`'21'`

`'22'`

`'23'`

`'24'`

`'25'`

`'26'`

`'27'`

`'28'`

`'29'`

`'2A'`

`'2B'`

`'2C'`

`'2D'`

ECC: Curve P-224 as defined in [FIPS]

ECC: Curve P-256 as defined in [FIPS]

ECC: Curve P-384 as defined in [FIPS]

ECC: Curve P-521 as defined in [FIPS]

Key Establishment using Symmetric Key (internal authenticate)

Key Establishment using Symmetric Key (mutual authenticate)

Key Establishment using Symmetric Key (mutual authenticate and data integrity)

Key Establishment using Symmetric Key based on SCP `'03'`

RSA Key Transport

Key Establishment using RSA Key Pair

Key Establishment using an ECC Key Pair, Diffie-Hellman

Opacity with Zero Key Management

Key Establishment using Opacity with Full Secrecy

Opacity with Zero Key Management – Fast

Opacity with Full Secrecy – Strong Key Transport

Opacity with Full Secrecy – Strong Security

Opacity with Full Secrecy – Very Strong Key Transport

Opacity with Full Secrecy – Very Strong Security

### 2.4 Security Object Number

A Security Object Number is used to reference a Security Object. In this specification, Security Objects are intended to represent a key.

A Security Object Number is composed of two bytes:

• The first byte includes the reference value (from Table 2-2) that identifies the Key Algorithm.

• The second byte corresponds to the Reference Data Qualifier that identifies the Security Object itself.

The Security Object Number is contained in tag `'83'` that belongs to the Security Parameter Template
(tag `'AD'`).

### 2.5 Dynamic Authentication Data Objects (Tag `'7C'`)

The Dynamic Authentication Data Objects template is used in the GENERAL AUTHENTICATE command data field.

Tag

`'7C'`

Table 2-3: Dynamic Authentication Data Objects (Tag `'7C'`)

Length

Value

Var

Template that includes information such as key input information, host challenge, card challenge, response cryptogram, etc.

### 2.6 Security Level Encoding

is used in the template Key Input Information in the GENERAL
The Security Level Encoding
AUTHENTICATE APDU command. It is used to define the security level requested by the host during establishment of the secure messaging session.

The security level for the secure channel protocol shall be coded as a bitmap on one byte, as defined in
Table 2-4.

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

Table 2-4: Security Level Encoding

0 ANY AUTHENTICATED (no secure messaging expected)

AUTHENTICATED (no secure messaging expected)

1 C_MAC

1 C_DECRYPTION & C_MAC

1 R_MAC & C_MAC

1 C_DECRYPTION & C_MAC & R_MAC

1 R_ENCRYPTION & R_MAC & C_MAC & C_DECRYPTION

### 2.7 Secure Channel Protocol Option

The Secure Channel Protocol Option is used in the template Key Output Information in the GENERAL
AUTHENTICATE APDU response. It is used to indicate to the host, during establishment of the secure messaging session, the features supported by the card.

In Secure Channel Protocol `'03'` the “i” parameter shall be coded as a bitmap on one byte, as defined in
Table 2-5.

Table 2-5: Secure Channel Protocol Option

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

–

–

–

–

–

–

–

0 Random card challenge

0 Pseudo-random card challenge

0 No R_MAC/R_ENCRYPTION support

0 R_MAC support / no R_ENCRYPTION support

0 R_MAC/R_ENCRYPTION support

The Secure Channel Protocol Option (SCP Option) supported by the ISO-SD is defined during installation of the ISO-SD.

### 2.8 Minimum Security Level Encoding

The Minimum Security Level is used in the template Key Output Information in the GENERAL
AUTHENTICATE APDU command. It is used to define the minimum security level requested by the card during establishment of the secure messaging session.

This parameter shall be coded as a bitmap on one byte, as defined in Table 2-6.

Table 2-6: Minimum Security Level Encoding

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

–

–

–

–

–

–

–

–

–

1 C_MAC is required

– C_DECRYPTION is required

– R_MAC is required

– R_ENCRYPTION is required

0 No Secure Messaging required

### 2.9 Card/Host Challenge (Tag `'81'`)

The Card/Host Challenge is used in the template Dynamic Authentication Data Objects in the GENERAL
AUTHENTICATE APDU command.

A Card/Host Challenge is one or more random or pseudo random numbers or byte sequences to be used in the GENERAL AUTHENTICATE APDU command during establishment of the secure messaging session.

The Card/Host Challenge data shall be formatted as defined in Table 2-7.

Table 2-7: Card/Host Challenge TLV (Tag `'81'`)

Tag

`'81'`

Length

Value

Var

Card/Host Challenge

### 2.10 Response Cryptogram (Tag `'82'`)

A response cryptogram is a sequence of bytes encoding a response step in an authentication protocol.

A response cryptogram is used in the GENERAL AUTHENTICATE APDU command during establishment of the secure messaging session.

The response cryptogram is formatted as defined in Table 2-8.

Table 2-8: Response Cryptogram TLV (Tag `'82'`)

Tag

`'82'`

Length

Value

Var

Response cryptogram

### 2.11 Key Input Information (Tag `'88'`)

The Key Input Information is used in the GENERAL AUTHENTICATE APDU command during establishment of the secure messaging session. It defines the Security Objects and the security level that shall be used for
establishment of the secure messaging session.

Key Input Information is formatted as defined in Table 2-9.

Tag

`'88'`

Table 2-9: Key Input Information TLV (Tag `'88'`)

Length

Value

Bytes 1-2: Key File ID that corresponds to the Static MAC as defined in P1/P2 of the
INITIALIZE UPDATE APDU command for SCP `'03'`

Byte 3: The security level requested by the host, encoded as described in Table 2-4

### 2.12 Key Output Information (Tag `'88'`)

The Key Output Information is used in the GENERAL AUTHENTICATE APDU command during establishment of the secure messaging session. It defines the Secure Channel Protocol and the minimum
security level required by the card.

Key Output Information is formatted as defined in Table 2-10.

Table 2-10: Key Output Information TLV (Tag `'88'`)

Tag

`'88'`

Length

Value Description

2 or 3

`'03'`

Byte 1: Secure Channel Protocol

Byte 2: SCP Option, as defined in Table 2-5

Byte 3: Optional: The minimum security level required by the card, as defined in Table 2-6

If not defined, this value is assumed to be `'00'`, meaning that no secure messaging is expected.

### 2.13 Sequence Counter (Tag `'89'`)

The Sequence Counter (if present) is used in the template Dynamic Authentication Data Objects in the
GENERAL AUTHENTICATE APDU command.

If defines the Sequence Counter used for Pseudo Random computation.

The Sequence Counter for Secure Channel Protocol `'03'` is formatted as defined in Table 2-11.

Table 2-11: Sequence Counter TLV (Tag `'89'`)

Tag

`'89'`

Length

Value

Sequence Counter

### 2.14 Physical Interface Encoding (Tag `'91'`)

The Physical Interface Encoding is used in the Security Attribute Template.

It defines the physical interface to which the access conditions shall apply.

The physical interface shall be coded as a bitmap on one byte, as defined in Table 2-12.

Table 2-12: Physical Interface Encoding (Tag `'91'`)

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

X

–

–

–

X

–

–

–

X

–

–

–

X

–

–

–

–

–

–

–

–

–

–

–

–

–

– RFU

– USB Interface

– Contactless Interface1

1 Contact Interface

### 2.15 Security Parameter Template (Tag `'AD'`) for Application Dedicated

File (ADF)

The Security Parameter Template (tag `'AD'`) is used inside the Application Dedicated File (ADF) Control
Parameter Data Object (tag `'62'`) to define key storage.

When tag `'8C'` is used in Security Attribute Template, tag `'AD'` is not used and shall not be present.

Table 2-13: Security Parameter Template (Tag `'AD'`) for ADF

Tag

`'AD'`

Length

Description

Security Parameter Template

Tag

Len Description

`'80'`

Sequence Number. This value will be used in Security Condition
Byte (SCB).

`'83'`

Security Object Number for key, as described in section 2.4

### 2.16 Card Diversification Data (Tag `'85'`)

The Card Diversification Data is formatted as defined in Table 2-14.

Table 2-14: Card Diversification Data TLV (Tag `'85'`)

Tag

`'85'`

Length

Value

Card Diversification Data

The Card Diversification Data is data typically used by a backend system to derive the card static keys.

1 Contactless Interface corresponds to communication with a Contactless integrated circuit card compliant with

ISO/IEC 14443.

### 2.17 Card Data Template (Tag `'66'`)

The Card Data Template is a collection of Data Objects identifying the card, its state, and its applications for the purpose of managing or synchronizing the card from a Card Management System. (See [7816-6]
table 10.)

Table 2-15: Card Data Template (Tag `'66'`)

Tag

`'66'`

Length

Description

Presence

Var

Card Data Template: the content of this template is issuer dependent Mandatory

### 2.18 Security Attribute (Tag `'A3'`)

#### 2.18.1 Description

The Security Attributes are defined inside the Control Parameters (CP). They define access rules applying to the actions (APDU commands) supported by the object for one or more physical interfaces.

The Security Attribute Template (see Table 2-16) shall be used to specify Security Attributes for one or all physical interfaces. To specify different Security Attributes for different physical interfaces, the Security
Attribute Template may contain several Physical Interface Type tags, each with an associated Security
Attribute tag.

Template `'A3'` shall contain at most one data object `'91'`.

•

If template `'A3'` contains a data object `'91'`:

o It shall be the first DO in the template.
o All occurrences of data object `'9C'` or `'8C'` shall apply to interfaces identified in the data object `'91'`.
If data object `'91'` is absent, then the security attributes contained in data object `'A3'` apply to all interfaces.

•

Table 2-16: Security Attribute Template (Tag `'A3'`)

Tag

`'A3'`

Length

Description

Var

Security Attribute Template

Tag

Len

Description

`'91'`

Physical Interface Type

`'9C'`

Var

Security Attribute in Compact Format,
SPT oriented (see section 2.18.2)

`'8C'`

Var

Security Attribute in Compact Format,
SE oriented

`'5C'`

This empty tag (L=0) indicates that the security rules shall apply to all Data
Objects

`'A3'`

Var

Security Attribute Template

`'91'`

Physical Interface Type

`'9C'`

Var

Security Attribute in Compact Format,
SPT oriented (see section 2.18.2)

`'8C'`

Var

Security Attribute in Compact Format,
SE oriented

Presence

Optional

Presence

Optional

Conditional – required
for each occurrence of
tag `'91'`.

Tag `'9C'` and tag `'8C'`
are mutually exclusive.

Mandatory

Optional

Optional

Conditional – required
for each occurrence of
tag `'91'`.

Tag `'9C'` and tag `'8C'`
are mutually exclusive.

`'5C'`

Security rules shall apply to all Data
Objects

Mandatory

#### 2.18.2 Security Attribute in Compact Format (Tag `'9C'`)

The Security Attribute in Compact Format allows specification of one or more access rules. Each access rule is composed of an Access Mode Field (AMF) that specifies the commands to which the access rule applies,
followed by one or more Security Condition Bytes (SCB). The SCB provides information on the conditions under which a command can be executed. Exactly one SCB shall be present for each command specified in
the AMF and SCBs shall appear in the same order as the command bits in the AMF (i.e. from most significant bit to least significant bit).

Several access rules (hence several SCBs) may be specified for the same command.

•

If at least one of the SCBs specified for a specific command contains the “All Conditions” indicator, then the command shall be executed only if all the conditions specified for that command (by the
different SCBs) have been satisfied (i.e. logical AND).

• Otherwise (i.e. the “All Conditions” indicator is never present for that command), then the command shall be executed if at least one of the conditions specified for that command (by the different SCBs)
has been satisfied (i.e. logical OR).

Table 2-17: Security Attribute in Compact Format (Tag `'9C'`)

Tag

`'9C'`

Length

Description

Presence

Var

Security Attribute in Compact Format

Access Rule #1 AMF#1 Access Mode Field #1 (see

Mandatory

section 2.18.3)

Concatenation of Security Condition
Bytes (one per command specified in the AMF) (see section 2.18.4)

SCB

…

SCB

…

…

…

Access Rule #n AMF#n Access Mode Field #n (see

Optional

section 2.18.3)

Concatenation of Security Condition
Bytes (one per command specified in the AMF) (see section 2.18.4)

SCB

…

SCB

Note: Access conditions defined by SCBs shall be enforced as soon as the ADF enters the OPERATIONAL life cycle state.

#### 2.18.3 Access Mode Field

The Access Mode Field (AMF) specifies one or more Access Mode Bytes (AMB). In this version of the specification, the AMF shall contain three bytes. The first byte of the AMF shall always be `'00'`, indicating the
presence of several AMBs in the AMF (i.e. second and third bytes). The encoding of the second and third bytes is described in the following tables.

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

Table 2-18: Access Mode Field (Second Byte)

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

– Another byte follows in the AMF

– Bits b6 to b1 according to [7816-4] Table 22

– RFU

– ACTIVATE ADF

– DEACTIVATE ADF

1 DELETE FILE

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

Table 2-19: Access Mode Field (Third Byte)

–

–

–

–

–

–

–

Last byte of the AMF

Bit 6 to bit 1 are proprietary2

CREATE DATA

DELETE DATA

APPLICATION MANAGEMENT REQUEST

REMOVE APPLICATION

PUT DATA

1 GET DATA

2 This table is proprietary because of the CREATE DATA and DELETE DATA commands. These commands are under

validation for a new version of ISO 7816-9.

#### 2.18.4 Security Condition Byte

The Security Condition Byte (SCB) format is common to all files and is described in Table 2-20 ([7816-4]
Table 30).

Table 2-20: Security Condition Byte

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

–

–

–

–

0 No specific condition

The command shall be rejected

0 No reference to a Security Environment

Under tag `'8C'`

SEID

–

–

–

–

Not all equal

Under tag `'9C'`

Sequence Number of the Security
Parameter Template `'AD'` from 1 to 14

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

–

1 RFU

– At least one condition

– All conditions

– Secure Messaging is required (at least)

– External Authentication is required (at least)

– User authentication (i.e. Cardholder Verification) is required

Bits 8 to 5 indicate the required security conditions. If not all equal, bits 4 to 1 identify a Security Environment and the mechanisms defined in the Security Environment shall be used according to the indications in bits 7
to 5 for command protection and / or external authentication and / or user authentication.

•

•

If bit 8 is set to 1, then all the conditions set in bits 7 to 5 shall be satisfied.

If bit 8 is set to 0, then at least one of the conditions set in bits 7 to 5 shall be satisfied.

### 2.19 Security Environment (Tag `'7B'`)

A Security Environment is an object created within the ISO-SD.

This object is used to reference one or more Security Object(s).

Table 2-21: Security Environment Template (Tag `'7B'`)

Tag

`'7B'`

Length

Description

Var

Security Environment Template

Tag

Len Description

Presence

Mandatory

Presence

`'80'`

Security Environment Identifier (from `'01'` to `'0E'`)

Mandatory

`'A4'`

Var

Authentication

`'A6'`

Var

Key Agreement

`'AA'`

Var

Hashing

`'B4'`

Var

Cryptographic Checksum

`'B6'`

Var

Digital signature

`'B8'`

Var

Confidentiality

Optional

Optional

Optional

Optional

Optional

Optional

Note: Access conditions shall be enforced as soon as the ADF enters the OPERATIONAL life cycle state.

### 2.20 Security Objects

Security Objects can be created and maintained as autonomous objects within the ISO-SD, and they can be directly referenced through the card communication interfaces.

Security Objects define their own access rules and do not inherit access control rules of an object they may be nested in. These Security Objects could be placed anywhere in an application. Each of these objects
shall have a Control Parameter Template (tag `'62'`) which defines its characteristics and use.

A Security Object is an object that is used to store a cryptographic key. In addition, a Security Object can store a reference to another Security Object (see section 3.7). The purpose of Security Objects is to support
access control and authentication. It shall not be possible for off-card entities to retrieve the content of
Security Objects. In this version of the specification, Security Objects are used for Secure Channel Protocol
`'03'`, but their usage may be extended in a future version.

There shall be exactly one Security Attribute associated with each Security Object and this attribute shall be described using the Security Parameter Template (tag `'AD'`) within the Control Parameters.

Each Security Object shall be identified by a unique 2-byte Security Object Number (tag `'83'` within tag `'AD'`).
Moreover, the assigned value of each Security Object Number shall not conflict with any File Identifier value since Security Objects and files share the same namespace.

The Security Object is referenced in the GET DATA, PUT DATA, and GENERAL AUTHENTICATE commands.

The Security Object Security Parameter Template does not change when a key value is updated. However, if the new key requires different properties, the Security Object must first be deleted and a new key Security
Object created with the correct attributes.

Table 2-22: Control Parameter Template for Security Objects (Tag `'62'`)

Tag Len Description

`'62'` Var Control Parameter Template

Len Description

Tag
`'A3'` Var Security Attributes for DO (to set access control rule for PUT DATA and GET DATA at OPERATIONAL
ACTIVATED STATE) – see Table 2-16.

Presence

Mandatory

Mandatory

`'AD'` Var Security Parameter Template for Security Objects

Mandatory

Tag

Len Description

`'82'`

Var Security Object (password/reference

Optionally supported

data type) number

`'86'`

Var Key usage constraints indicator

Optionally supported

`'91'`

`'93'`

Var Maximum number of tries of an authentication procedure

Var Remaining number of tries of an authentication procedure

Optionally supported

Optionally supported

`'7B'`

Var A list of CRTs to further define the

Optional

usage properties for the Security Object
(See section 2.23.)

`'80'`

`'83'`

`'8A'`

`'95'`

`'97'`

Sequence Number between `'01'` and `'0E'` inclusive

Mandatory

Security Object Number
(Key Algorithm||Reference Data
Qualifier) (See section 2.4)

Conditional

ISO Life Cycle State byte of the specific object (read only)

Conditional

Maximum usage counter (binary coding) Conditional

Remaining usage counter (binary coding)

Conditional

`'A0'`

Var Security Attribute Extension for

authentication objects

Conditional – mutually
exclusive with Tags
`'A1'`, `'A4'`, and `'A5'`

Tag Len Description

`'A3'` Var Security Attribute Template Mandatory

Tag

Len Description

`'A1'`

Var Security Attribute Extension for private

keys

Conditional – mutually
exclusive with Tags
`'A0'`, `'A4'`, and `'A5'`

Tag Len Description

`'A3'` Var Security Attribute Template Mandatory

Tag Len Description

Presence

Tag

Len Description

`'A4'`

Var Security Attribute Extension for secret

keys

Conditional – mutually
exclusive with Tags
`'A0'`, `'A1'`, and `'A5'`

Tag Len Description

`'A3'` Var Security Attribute Template Mandatory

Tag

Len Description

`'A5'`

Var Security Attribute Extension for private

Diffie-Hellman keys

Conditional – mutually
exclusive with Tags
`'A0'`, `'A1'`, and `'A4'`

Tag Len Description

`'A3'` Var Security Attribute Template Mandatory

Tag

`'AF'`

Len Description
Var Proprietary Information
Tag Len Description

`'5C'` 3

5 F || Reference Data
Qualifier || Cryptographic
Mechanism Value

Optional

Mandatory

### 2.21 Card Management Capabilities

The Card Management Capabilities are defined in a template `'80'`. It describes the allowed transitions for card content management.

This value is defined inside the Control Parameters (CP) of the ADF.

Template `'80'` is composed of two bytes, each of which shall be coded as a bitmap, as defined in the following tables.

Table 2-23: Card Management Capabilities Byte 1

b8 b7 b6 b5 b4 b3 b2 b1 Supported Life Cycle State Transition

Creation to Initialization

Initialization to Operational Activated

Creation to Operational Activated

  Operational Activated to Operational Deactivated

  Operational Deactivated to Operational Activated

Table 2-24: Card Management Capabilities Byte 2

b8 b7 b6 b5 b4 b3 b2 b1 Supported Life Cycle State Transition

Initialization to Creation

  Operational Activated to Creation or Operational

Deactivated to Creation

### 2.22 Reserved File Identifier Values

File Identifiers are used to reference files. The File Identifier values listed in Table 2-25 are reserved by
[7816-4] and shall not be used by any files within an ISO-SD hierarchy:

Reserved File Identifier Value

Meaning

Table 2-25: Reserved File Identifier Values

'00 00'

'00 4D'

'2F 00'

'2F 01'

'3F 00'

'3F FF'

'FF FF'

Current file

Extended header data list

EF.DIR

EF.ATR/INFO

Master file

File from the current context

Current template

### 2.23 Control Reference Template

In [7816-4], the security architecture is shared across secure messaging, authentication (EXTERNAL /
INTERNAL / GENERAL AUTHENTICATE, USER AUTHENTICATION), and general cryptographic services
(PERFORM SECURITY OPERATION). The central concept is the Control Reference Template (CRT).

A CRT is a structure that holds an association of:

• A function (defined by the CRT tag)

• A cryptographic mechanism (reference into a list at DF level)

• A key reference (secret or public reference to unspecified storage)

• Management data such as initialization vectors, or counters

The structure of a CRT is defined in [7816-4], Table 54. The ISO Framework shall contain only templates with tags listed in Table 2-26.

Table 2-26: Templates Permitted in ISO-SD CRT

Tag

`'A4'`

`'A6'`

`'AA'`

`'B4'`

`'B6'`

`'B8'`

Description

Authentication (AT)

Key Agreement (KAT)

Hashing (HT)

Cryptographic Checksum (CCT)

Digital Signature (DST)

Confidentiality (CT)

ISO Security Domain (ISO-SD)

### 3.1 Introduction

The ISO Framework will be supported by a specific variant of Security Domains referred to as ISO Security
Domains (ISO-SDs). Installation of ISO-SDs is out of the scope of this document and may be described in a specific configuration. ISO-SDs shall support ISO commands as defined in this specification.

An ISO-SD may store:

• Global Objects that may be retrieved by the ISO-SD itself and its associated Applications

• Local Objects that may only be accessed by the ISO-SD itself

• Security Objects (local or global) such as cryptographic keys that may be used to open a Secure

Channel session

• Global Data Objects (BER-TLV) that may be used to store global information

• Local Data Objects (BER-TLV) that may be used to store specific information

Each ISO-SD shall support one or more Application Dedicated Files (ADFs).

An ADF is a structure hosting a Control Parameter Template and the application itself. The application could implement the Generic Identity Command Set specification [GICS].

The content of the application in an ADF is out of scope of this specification and only the Control Parameter
Template is described in this document.

The ISO-SD is intended to support only one level of ADF.

The ISO-SD could be any of the following:

•

the ISD

• an independent SSD with Authorized Management privilege (if supported by the card)

• an SSD that belongs to a GlobalPlatform Application (ISD or SSD)

### 3.2 Examples of ISO-SD Structure

3.2.1 Example 1: ISO-SD Is the ISD

This is the easiest use case where no GlobalPlatform hierarchy could be created:

Figure 3-1: Example ISO-SD Structure: ISO-SD is ISD

ISO FRAMEWORK

ISO-SSD is ISD

Global
Security
Objects

Local
Security
Objects

Global Data
Objects

Local Data
Objects

Application
Dedicated
File 1

...

...

Application
Dedicated
File N

SSD

NOT
SUPPORTED

ISO-SSD

NOT
SUPPORTED

#### 3.2.2 Example 2: A GlobalPlatform Structure with an ISO Structure

This is an example where a GlobalPlatform and an ISO structure coexist on the smart card:

Figure 3-2: Example of a Complex ISO-SD Structure

GlobalPlatform

ISD

SSD

Application

 ISO Framework

ISO-SD

Global
Security
Objects

Local
Security
Objects

Global Data
Objects

Local Data
Objects

Application
Dedicated
File 1

...

...

Application
Dedicated
File N

SSD

NOT
SUPPORTED

NOT
SUPPORTED

ISO-SD

#### 3.2.3 Example 3: ISO-SD Has AM Privilege

This is a use case where ISO-SD has the Authorized Management Privilege and manages its own structure.

In this example, a GlobalPlatform and an ISO structure coexist on the smart card

Figure 3-3: Example of an ISO-SD Structure with AM

ISO FRAMEWORK

GLOBALPLATFORM

ISO-SSD with AM privilege

Global
Security
Objects

Local
Security
Objects

Global Data
Objects

Local Data
Objects

Application
Dedicated
File 1

...

...

Application
Dedicated
File N

SSD

NOT
SUPPORTED

ISO-SSD

NOT
SUPPORTED

ISD

SSD

Application

### 3.3 Discovery Mechanism for ISO-SD

The ISO-SD shall expose at its interface some global and some local objects in order to facilitate the integration of a card supporting the ISO-SD command set with ISO/IEC 24727 middleware.

#### 3.3.1 Global Data Objects

The ISO-SD shall provide a mechanism to access the following global Data Objects:

• An ISO/IEC 24727-2 Card Capability Descriptor (CCD) (Tag '7F 62')

• An EF.ATR/INFO

• An EF.DIR

The content of global Data Objects can be retrieved from any card application within the ISO-SD hierarchy, by using the GET DATA command, regardless of the currently selected EF or ADF. Retrieving a global Data
Object content does not modify the Validity Area of the current selected ADF.

As a global object is seen by the complete ISO-SD hierarchy, no other elementary file within any application that belongs to the ISO-SD hierarchy shall have the same file ID as a global object.

3.3.1.1

Card Capability Descriptor (Tag '7F 62')

The Card Capability Descriptor (CCD) is retrievable by the GET DATA command with P1-P2 = '3F FF' and command data field containing '5C 02 7F 62'.

The content of the CCD is defined by [24727-2] and for the ISO-SD, the value shall be as described in
Table 3-1.

Table 3-1: Card Capability Descriptor for ISO-SD (Tag '7F 62')

Tag

Length

Name

Description

'7F 62'

Var

CCD

See [24727-2] section 6.1.

Tag

`'80'`

Len Name Value Description

PRO

`'00'`

`'A0'`

Var

SAID

Profile of [24727-2] with which this CCD complies.

Sequence of `'4F'` Data Objects containing Application Dedicated
File Names of card applications

Presence

Mandatory

Presence

Mandatory

Mandatory

3.3.1.2

EF.ATR/INFO Content Description

This standard supports the ISO EF.ATR/INFO file that indicates operating characteristics of the card.

The EF.ATR/INFO may be called EF.ATR in contact card standards or specifications, and may be called
EF.INFO in contactless card standards or specifications.

The contents of the EF.ATR/INFO can be freely retrieved by using a GET DATA command with
P1-P2 = '2F 01' and a command data field of '5C 00' ('00 CB 2F 01 02 5C 00'). The response data field for the GET DATA command is the concatenation of all Data Objects (DO) which are present in EF.ATR/INFO.
It contains the BER-TLV content of the EF.ATR/INFO.

The minimum content of the EF.ATR/INFO is listed in Table 3-2.

Tag

`'43'`

Table 3-2: EF.ATR/INFO Data Object Content

Length

Description

Value

Meaning

Card Service
Data

`'F4'` or `'F5'`

b8 = 1: Card-Application selection by full DF name

b7 = 1: Card-Application selection by partial name

b6 = 1: BER-TLV DO Present in EF.DIR

b5 = 1: BER-TLV DO present in EF.ATR/INFO

b4 = 0: READ BINARY not available to access

EF.ATR/INFO and EF.DIR

b3 = 1: EF.DIR and EF.ATR/INFO access service

by GET DATA command (TLV structure)

b2 = 0: READ RECORD not available to access

EF.ATR/INFO and EF.DIR

b1 = 0: Card with MF 3
b1 = 1: Card without MF

`'47'`

Card Capabilities

See [7816-4] § 12.1.1.9 for the complete definition.

`'08'`

`'01'`

Byte 1: Selection Method

b4 = 1: Implicit DF selection

Byte 2: Data Coding Byte Method

b4 b3 b2 b1 = 0001: Data unit size is 1 byte

Byte 3: Miscellaneous

`'C0'`

b8 = 1: Command chaining is supported

b7 = 1: Extended Lc and Le fields are supported

`'46'`

Var

'7F 62' Var

'5F 52' Var

Pre-issuing DO
Information

Card Capability
Descriptor

ATR Historical
Bytes

variable

b6 = 0

b4 = 0: Logical channel number assignment by

the interface device

b3 b2 b1 from 000 to 100:

a maximum of four Logical channels could be supported

Data Object Information in ASCII to identify the card manufacturer and the product

Data Objects in the CCD shall in accordance with
Table 14 of [24727-2].

The historical bytes (string of up to 15 bytes, as defined in ISO/IEC 7816-3) indicate operating
characteristics of the card. When a card answers to reset, the Answer-to-Reset may contain
historical bytes.

Tag '7F 66' may optionally be used in EF.ATR to indicate the maximum input/output buffer size when using extended length. In this case, this shall be indicated in ATR historical bytes accordingly (3rd software function
table).

3 Support for the MF remains out of the scope of this document.

3.3.1.3

EF.DIR Tag Content Description

This standard supports the ISO EF.DIR file that lists the Application Dedicated File Names present in the
ISO-SD hierarchy.

The EF.DIR shall contain only the ISO-SD hierarchy information.

Its content is constructed automatically by the ISO-SD and updated whenever a new application is created or deleted.

The content of EF.DIR can be retrieved without any authentication or secure messaging by using a
GET DATA command that has P1-P2 = '2F 00' and a command data field of '5C 00'.

The response data field of the GET DATA command contains the concatenation of all Application Templates.

#### 3.3.2 Local Data Objects

The ISO-SD shall expose at its interface:

• A Card Management Service Template (Tag '7F 64')

• A Card Data Template (Tag `'66'`)

• An Application Template (Tag `'61'`)

• Control Parameters accessible by a GET DATA command (Tag `'62'`)

• An ISO/IEC 24727-2 Application Capability Descriptor (ACD) (Tag '7F 63')

3.3.2.1

Card Management Service Template (Tag '7F 64')

The Card Management Service Template is a collection of Data Objects describing the card management application capabilities.

This template shall be accessible from the ISO-SD with a GET DATA command.

For retrieval, a GET DATA command with P1-P2 = '3F FF', Lc = `'04'`, and Data = '5C 02 7F 64' shall return the mandatory Card Management Service Template in the response data field when the card manager
application is selected.

In the scope of this document, the Card Management Service Template shall be as defined in Table 3-3.

Table 3-3: Card Management Service Template for ISO-SD (Tag '7F 64')

Tag

Length Name

'7F 64' Var

Card Management Service Template

Tag

Len

Name

Description

`'80'`

Card
Management
Capabilities

`'81'`

Var

Card
Management
Scheme

Capabilities supported by the ISO-SD, as defined in section 2.21

See:
• section 4.5.1, APPLICATION

MANAGEMENT REQUEST (AMR)
Command

• section 4.5.3, REMOVE

APPLICATION Command

• section 4.5.4, ACTIVATE FILE (ADF)

Command

• section 4.5.5, DEACTIVATE FILE

(ADF) Command

Card management scheme name and version: Object Identifier value (see
ISO/IEC 8825-1 [8825-1]) indicating the scheme name and version (major and
minor) used to manage the card and its applications

See section 3.3.2.2.

Presence

Mandatory

Presence

Mandatory

Mandatory

`'82'`

Var

Card
Identification
Scheme

Card identification scheme indicator:
Object Identifier value (see [8825-1])
indicating the scheme used to identify the card uniquely

See section 3.3.2.4.

Mandatory

`'4F'`

Var

ISO-SD
application
AID

Application Dedicated File Name
(that is, AID) used to select the ISO-SD

Mandatory

3.3.2.2

Card Management Scheme (Tag `'81'`)

In compliance with [7816-13], a card management scheme is defined.

The Card Management Scheme is unique, fixed, and refers to the card management scheme of a GICS card.

The Card Management Scheme is specified by an OID value within the Data Object (tag `'81'`) of the Card
Management Service Template (tag '7F 64').

The Object Identifier (OID) referencing the collection of objects defined in this standard is:

ISO-SD-management-scheme-OID ::={ ISO-SD OID (see chapter 3.3.2.4) parameter (2) }

3.3.2.3

Card Data for ISO-SD (Tag `'66'`)

The Card Data Template is a collection of Data Objects identifying the card, its state, and its applications for the purpose of managing or synchronizing the card from a Card Management System.

The Card Data shall be returned by the card in response to a GET DATA command with P1-P2 = '3F FF' and command data field containing '5C 01 66'.

Table 3-4: Card Data Template for ISO-SD (Tag `'66'`)

Tag

`'66'`

Length

Name

Var

Card Data

Tag

Len Description

`'45'`

Var

Card Issuer Data

Presence

Mandatory

Presence

Mandatory

This card reference value is used to uniquely identify the card. Its format is referenced by the Card
Identification Scheme OID.

3.3.2.4

Card Identification Scheme (Tag `'82'`)

In compliance with [7816-13], a Card Identification Scheme is defined.

The Card Identification Scheme is unique, fixed, and refers to the location, access method, syntax, and semantic rules that specify interoperable card identification.

The Card Identification Scheme is specified by an OID value within the Data Object (tag `'82'`) of the Card
Management Service Template (tag '7F 64').

The Object Identifier (OID) referencing the collection of objects defined in this standard is:

ISO-SD OID ::={ iso (1) member-body (2) country-USA (840) incits (114402) incits-committee-identifier
(21012) grouping (2) }

ISO-SD-identification-scheme-OID::={ ISO-SD OID parameter (1) }

According to the Card Identification Scheme, the value of the Card Issuer Data Object (tag `'45'`) in the Card
Data Template contains interoperable identification information. The value shall be determined by the card issuer to uniquely identify a card in the context of operation. The format is the concatenation of the Issuer
Identification Number (IIN – 6 bytes) and the Card Identification Number (CIN – 10 bytes). The method to produce unique values for the IIN and CIN is outside the scope of this specification.

3.3.2.5

Application Template (Tag `'61'`)

The Application Template (tag `'61'`) allows retrieving the characteristics of any application that belongs to the
ISO-SD hierarchy or of the ISO-SD itself. It may be accessed as the FCI response to the SELECT command
APDU with P1-P2 = '04 00'.

The value shall be as defined in Table 3-5.

Table 3-5: Application Template for ISO-SD (Tag `'61'`)

Tag

Length Description

`'61'`

Var

Application Template

Tag

Len

Description

`'4F'`

Var

ADF Name (that is, AID) of the ISO-SD

`'79'`

Var

Coexistent tag allocation authority template

3.3.2.6

Control Parameters (CP) (Tag `'62'`)

The Control Parameters of the ISO-SD application indicate the Security Attributes relative to Card
Application Management Commands.

The value shall be returned by the card in response to a GET DATA command with P1-P2 = '3F FF' and command data field containing '5C 01 62'.

The value shall be as defined in Table 3-6.

Table 3-6: Control Parameter Template for ISO-SD Application (Tag `'62'`)

Tag

Length Description

`'62'`

Var

Control Parameter Template

Tag

Len

Value Description

`'82'`

`'84'`

`'38'`

ADF File

Var

ADF Name (that is, AID) of the ISO-SD

`'8A'`

ISO Life Cycle State (This attribute is read only and shall not be present during the CP creation. It can only be read when
retrieving the Control Parameters.)

`'A3'`

Var

Security Attribute Template

Tag Len Description

`'91'`

Physical interface definition

`'9C'` Var Security Attribute in Compact Format (see

section 2.18.2)

`'5C'`

This empty tag (length equal to 0) indicates that the security rules shall apply to all Data Objects
in the base template to which tag `'62'` belongs.

Tag

Len

Value Description

`'A3'`

Var

Tag `'A3'` may be present several times.

3.3.2.7

Application Capability Descriptor (Tag '7F 63')

See section 4.3.

### 3.4 Life Cycle State

Table 3-7 shows how the life cycle states of an ISO-SD and an ADF (and allowed transitions) are mapped onto those described in [GPCS].

Table 3-7: Life Cycle Mapping between ISO and GlobalPlatform for ISO-SD

ISO Value

ISO State

GlobalPlatform State

GlobalPlatform Value

`'01'`

`'03'`

`'05'`

`'04'`

Creation

Initialization

INSTALLED

SELECTABLE

Operational Activated

PERSONALIZED

`'03'`

`'07'`

`'0F'`

Operational Deactivated

LOCKED

bit 8 set to one

When the ISO-SD is in the SELECTABLE state, the ISO-SD shall support the ISO APDU commands defined in this specification. Support for other commands (e.g. with GlobalPlatform CLASS byte) is out of scope of
this specification.

When the ISO-SD is in the PERSONALIZED state or LOCKED state, the ISO-SD shall support only the
ISO-SD APDU commands defined in this specification.

The ISO Life Cycle State encoding shall be used within ISO-SD APDU commands and responses.

Figure 3-4: Life Cycle State Transitions for ISO-SD

INSTALL for Install and Make Selectable

Loaded

INSTALL for Install

Creation

DELETE

INSTALL for Make Selectable

ISO APDU:
REMOVE
APPLICATION
P1=`'06'`

ISO APDU:
REMOVE
APPLICATION
P1=`'06'`

Initialization

PUT KEY, SET STATUS

Operational
Activated

ISO APDU:
ACTIVATE
FILE (ADF)

ISO APDU:
DEACTIVATE
FILE (ADF)

Operational
Deactivated

ELF life cycle state

Application life cycle state

### 3.5 Elementary Files and Dedicated Files

ISO-SD does not support EF or DF management; however, any ADF present in the ISO-SD hierarchy could support EF or DF features if needed.

### 3.6 Data Objects

Two types of Data Objects exist: those that have control parameters and those that do not.

• Data Objects that do not have control parameters belong to an EF or ADF and they inherit the security

properties of the EF or ADF in which they belong, as discussed in section 3.5.

• Data Objects that have control parameters are called Security Objects. See section 2.20.

### 3.7 Key Management

For the ISO-SD, each key is managed in a Security Object.

A Security Object can contain only one key, but because three static keys are needed for SCP `'03'` authentication, a Security Object is able, by using tag `'AF'` in its Control Parameter Template (tag `'62'`), to
reference another Security Object.

Figure 3-5 illustrates the reference mechanism.

Figure 3-5: Key Management

Key File

CP

MAC Key Value

reference

Key File

CP

ENC Key Value

reference

Key File

CP

reference

NULL

KEK Key Value

For SCP `'03'`, the command GENERAL AUTHENTICATE will always reference the MAC Key. Others keys can be found by using internal reference inside the Control Parameters (CP) of the MAC Key.

### 3.8 ISO-SD APDU Commands

#### 3.8.1 Introduction

This section describes the ISO APDUs supported by the ISO-SD.

Table 3-8 lists the ISO-SD APDUs and the corresponding GlobalPlatform APDUs.

Table 3-8: Mapping Between ISO-SD APDUs and GlobalPlatform APDUs

ISO-SD APDU Description

GlobalPlatform APDU Description

GET DATA

GET DATA

PUT DATA (data management)

STORE DATA TLV

PUT DATA (key)

STORE DATA for keys

GENERAL AUTHENTICATE

INITIALIZE UPDATE

EXTERNAL AUTHENTICATE

CREATE DATA 4

DELETE DATA 4

N/A

N/A

APPLICATION MANAGEMENT
REQUEST

INSTALL [for load]

INSTALL [for install]

INSTALL [for install and make selectable]

LOAD APPLICATION

REMOVE APPLICATION

LOAD

DELETE

ISO-SD APDU
Described in:

section 3.8.2

section 3.8.3

section 3.8.4

section 3.8.5

section 3.8.6

section 3.8.7

section 4.5.1

section 4.5.2

section 4.5.3

ACTIVATE FILE

SET STATUS to unlock applications

section 4.5.4

DEACTIVATE FILE

SET STATUS to lock applications

section 4.5.5

4 The CREATE DATA and DELETE DATA commands are under validation for a new version of ISO 7816-9.

#### 3.8.2 GET DATA Command

3.8.2.1

Description

The GET DATA command retrieves Data Object(s) from the ISO-SD (see section 3.3).

3.8.2.2

Condition of Usage

There is no specific security condition to be able to use this command.

3.8.2.3

APDU Command

CLA

INS

P1 – P2

Table 3-9: GET DATA Command

See section 2.1.

`'CB'`

One of the following:
•
• File Identifier

'3F FF' for the current selected ADF

Lc

Variable

Command Data Field

Data Object tag listed in Table 3-10

Le

Response Data Field

Variable

Variable

3.8.2.4

Command Data Field

When the P1-P2 is equal to '3F FF', the command data field may be composed of any one of the values listed in Table 3-10.

Command Data Field

Meaning

Table 3-10: GET DATA Command Data Field

'5C 02 7F 62'

'5C 02 7F 63'

'5C 02 7F 64'

'5C 01 66'

'5C 01 62'

Return Card Capability Descriptor

Return Application Capability Descriptor

Return Card Management Service Template

Return Card Data Template

Return Control Parameters of the Security Object identified by P1-P2

When the P1-P2 is not equal to '3F FF', the command data field may be composed of the tag `'5C'`.

The length of this tag could be either `'00'`, to get the complete object content of the file pointed to by P1-P2, or variable. In that case, the tag `'5C'` contains the data object to read.

Example:

The APDU `'00'` `'CB'` `'2F'` `'01'` `'04'` `'5C'` `'02'` `'5F'` `'52'` reads the historical bytes value defined in template '5F 52' contained in the EF ATR whose identifier is '2F 01'.

3.8.2.5

Status Word

SW1 SW2

Description

Table 3-11: GET DATA Status Word

'62 81'

'67 00'

'69 82'

'69 85'

'6A 80'

'6A 82'

'90 00'

Part of returned data may be corrupted

Wrong length

Security condition not satisfied

Conditions of use not satisfied

Incorrect parameters in the command data field

Data Object not found

Successful execution

#### 3.8.3 PUT DATA (Data Management) Command

3.8.3.1

Description

The PUT DATA command can be used for data loading.

It can be used to personalize the Card Capability Descriptor, Application Capability Descriptor, Card
Management Service Template, or Card Data Template, and for Data Object management.

It corresponds to the STORE DATA command.

3.8.3.2

Condition of Usage

This command shall be performed within a secure channel. That is, prior to issuing this command, an authentication shall be performed on the ISO-SD with the command GENERAL AUTHENTICATE.

3.8.3.3

APDU Command

Table 3-12: PUT DATA (Data Management) Command

CLA

INS

P1 – P2

See section 2.1.

`'DB'`

One of the following:
•
•

the File Identifier

'3F FF' for the selected file

Lc

Data field length

Command Data Field

Command data field (BER-TLV), see Table 3-13

Le

Response Data Field

`'00'`

None

3.8.3.4

Command Data Field

Table 3-13: PUT DATA (Data Management) Command Data Field

Tag

`'5C'`

`'53'`

Length

Value

Var

Var

Tag of the Data Object to create or modify

If present, new value to be assigned to the Data Object

Presence

Mandatory

Optional

If omitted:
•

If the Data Object does not exist, a Data Object with empty value is created.

•

If the Data Object exists, it shall be deleted. In other words, an existing Data Object can be deleted by issuing a PUT DATA of
that Data Object with no value; i.e. with an object BER-TLV length set to zero.

Only one Data Object may be created, updated, or deleted at a time.

3.8.3.5

Status Word

Table 3-14: PUT DATA (Data Management) Status Word

SW1 SW2

Description

'65 81'

'67 00'

'69 82'

'69 85'

'6A 80'

'6A 84'

'6A 85'

'90 00'

Memory failure

Wrong length

Security status not satisfied

Conditions of use not satisfied

Incorrect parameters in the command data field

Not enough memory space

Lc inconsistent with TLV structure

Successful execution

#### 3.8.4 PUT DATA Key Command

3.8.4.1

Description

The PUT DATA command can be used for key loading or update.

It corresponds to the GlobalPlatform PUT KEY command.

The corresponding Security Object shall be created before pushing a value.

3.8.4.2

Condition of Usage

This command shall be performed inside a secure channel. That is, prior to issuing this command, an authentication shall be performed on the ISO-SD with the command GENERAL AUTHENTICATE.

3.8.4.3

APDU Command

Table 3-15: PUT DATA (Key) Command

CLA

INS

P1

P2

Lc

See section 2.1.

`'DB'`

`'3F'`

`'FF'`

Data field length

Command Data Field

Command data field (BER-TLV), see Table 3-16

Le

Not present

Response Data Field

None

3.8.4.4

Command Data Field

Table 3-16: PUT DATA (Key) Command Data Field

Tag

`'5C'`

Length

Value

`'5F'` || Reference Data Qualifier of the key ||
Cryptographic Mechanism Reference Values

Presence

Mandatory

`'87'`

Var

Ciphered Key Data

Present for symmetric key only

Key Component Type || Encryption Indicator
Byte || Ciphered Key Data

Present for asymmetric public key only

Key Component Type || Ciphered Key Data

`'8E'`

Key Check Value: Three leftmost bytes of the result of encrypting sixteen consecutive bytes
of `'01'` with the plaintext key

The Key Component Type is defined as shown in Table 3-17.

Present for asymmetric private
key only

Present for symmetric key only

Key Component Type

Description

Table 3-17: Key Component Type in Tag `'87'`

`'82'`

`'81'`

`'90'`

`'92'`

`'93'`

`'94'`

`'95'`

`'96'`

`'86'`

`'90'`

RSA Public key – Public exponent e component

RSA Public key – Public modulus N component

RSA Private key – Private exponent d component

RSA Private key – Chinese Remainder P component

RSA Private key – Chinese Remainder Q component

RSA Private key – Chinese Remainder PQ component

RSA Private key – Chinese Remainder DP1 component

RSA Private key – Chinese Remainder DQ1 component

Q public Key – ECC ('04||X||Y')

D private key – ECC

As creating or updating a public key component could be considered a non-sensitive operation, the encryption of the key component is optional and is indicated by using the encryption indicator byte.

The Encryption Indicator Byte is `'00'` for clear mode and `'01'` for encrypted mode. For padding, the byte string
'80 00 00 … 00' is appended to the key value. The padding is applied only when the key length is not a multiple of the encryption block size.

If Data Object `'87'` is too long for a single command, then command chaining shall apply; the value field of the Data Object is the concatenation of the command data fields.

The keys are imported encrypted in the command data field. The encryption is performed according to the
Sensitive Data Encryption algorithm as described in [Amd D] section 6.2.8.

3.8.4.5

Status Word

Table 3-18: PUT DATA (Key) Status Word

SW1 SW2

Description

'67 00'

'69 82'

'69 85'

'6A 81'

'6A 84'

'6A 85'

'90 00'

Wrong length

Security status not satisfied

Conditions of use not satisfied

Function not supported

Not enough memory space in the file

Lc inconsistent with TLV structure

Successful execution

#### 3.8.5 GENERAL AUTHENTICATE Command

3.8.5.1

Description

The GENERAL AUTHENTICATE command is used to establish a Secure Channel session, according to
Secure Channel Protocol `'03'` described in GPCS Amendment D [Amd D].

This command replaces both the INITIALIZE UPDATE and EXTERNAL AUTHENTICATE commands described in [Amd D] and therefore shall be issued twice to achieve mutual authentication and establish a
Secure Channel session. Although the encoding differs between the two occurrences of the GENERAL
AUTHENTICATE command, the same information can be retrieved from either occurrence, and the protocol steps and algorithms remain the same.

3.8.5.2

Condition of Usage

There is no specific security condition to be able to use this command.

When the sequence of this command is correctly issued, the host is considered as AUTHENTICATED, otherwise, the security status is modified to ANY_AUTHENTICATED.

When the sequence of this command is not correctly issued, the security status is modified to not
ANY_AUTHENTICATED.

(See [GPCS] section 10.6, Security Level.)

3.8.5.3

APDU Command

CLA

INS

P1

P2

Lc

Table 3-19: GENERAL AUTHENTICATE Command

See section 2.1.

`'87'`

Cryptographic Mechanism Reference value. See Table 2-2 on page 15.

Reference Data Qualifier (or `'00'` if the information is to be retrieved from the command data field)

Conditional

Command Data Field

Dynamic Authentication Data Objects: Data related to the authentication protocol. See section 3.8.5.5.

Le

Conditional

Response Data Field

Dynamic Authentication Data Objects: Data related to the authentication protocol. See section 3.8.5.5.

3.8.5.4

Reference Control Parameter P2: Reference Data Qualifier Value

If the value of P2 is `'00'`, then no information is provided by P2 and the actual Reference Data Qualifier value may be retrieved from the BER-TLV structure of the command data field.

Otherwise, P2 defines the Reference Data Qualifier.

3.8.5.5

Command Data Field and Response Data Field

The command data field shall include a Dynamic Authentication Data Objects template (tag `'7C'`) containing one or more of the following Data Objects:

• Host Challenge (length is 8 bytes)

• Response Cryptogram (length is 8 bytes)

• Key Input Information

The response data field shall include a Dynamic Authentication Data Objects template (tag `'7C'`) containing one or more of the following Data Objects:

• Key Output Information

• Card Diversification Data

• Card Challenge (length is 8 bytes)

• Response Cryptogram (length is 8 bytes)

• Sequence Counter, included if and only if pseudo-random mode is used for SCP `'03'`

Table 3-20: GENERAL AUTHENTICATE Command Data Field and Response Data Field

CLA

INS

P1

`'00'`

`'87'`

`'27'`

P2

`'00'`

Command Data Field

Response Data Field

{ Dynamic Authentication Data
Objects ({Key Input Information}-
{Host Challenge})}

{ Dynamic Authentication Data
Objects ({Card Diversification
Data}-{Key Output Information}-
{Card Challenge}-{Response
Cryptogram}-{Sequence
Counter})}

`'0C'`

`'87'`

Security
level

`'00'`

{ Dynamic Authentication Data
Objects ({Response
Cryptogram})}

Figure 3-6: Session Key Establishment Using SCP `'03'`

Interface Device

Smart Card

Select Key Version
Generate Host Challenge

GENERAL AUTHENTICATE #1
CLA=`'00'`
Host challenge
Key version

Obtain
session
keys

Reception of the command

• Compute session keys
• Verify card response

cryptogram

• Generate Host response

cryptogram

• Apply CMAC to the

command

Card Diversification data
Card challenge
Card cryptogram
Key output information (Sequence counter, Minimum Security level
required by the card)

GENERAL AUTHENTICATE #2
CLA=`'0C'`
Host cryptogram
Select security level

Verify response protection

(RMAC depending on SM level)
+
SW1 SW2

Reception of the command

• Compute Card challenge
and Sequence Counter
• Compute session keys
• Compute card response

Reception of the command

• Check command CMAC
• Verify Host response

cryptogram

• Check security level
• Set security level
• Apply response SM

protection

During the opening of a secure channel session, if the security level requested by the host in the GENERAL
AUTHENTICATE #2 command does not satisfy the minimum security level requested by the card, the authentication is rejected by the ISO-SD and the secure channel is not opened.

3.8.5.6

Status Word

Table 3-21: GENERAL AUTHENTICATE Status Word

SW1 SW2

Description

'63 00'

'69 82'

'69 83'

'69 85'

'6A 80'

'6A 86'

'6A 88'

'90 00'

Verification failed, no information given

Security status not satisfied

Authentication method blocked

Conditions of use not satisfied

Incorrect parameter in command data field

Incorrect parameters P1-P2

Reference data not found

Successful execution

#### 3.8.6 CREATE DATA Command

3.8.6.1

Description

The CREATE DATA command is used to create Data Objects with control parameters.

This command shall be used to personalize the ISO-SD to create Security Objects. Once the Security Object has been created, its value is manageable by the PUT DATA command.

The CREATE DATA command places the Data Object immediately under the Application DF.

The Data Object created by the command is not selected.

Note: The CREATE DATA command is a new command defined by a new version of ISO/IEC 7816-9 that is still under validation.

3.8.6.2

Condition of Usage

The CREATE DATA command shall not execute unless the security condition associated with the access mode CREATE DATA in the Security Attribute of the currently selected ADF evaluates to TRUE with respect
to the current security status.

3.8.6.3

APDU Command

CLA

INS

P1

P2

Lc

Table 3-22: CREATE DATA Command

See section 2.1.

`'D5'`

`'00'`

`'00'`

Var

Command Data Field

Control Parameter Template (tag `'62'`) of the Data Object

Le

`'00'`

Response Data Field

Absent

3.8.6.4

Command Data Field

The command data field shall be a Control Parameter Template (tag `'62'`) containing only Data Objects described in the Control Parameters for Security Objects (see Table 2-22 on page 28).

3.8.6.5

Status Word

SW1 SW2

Description

Table 3-23: CREATE DATA Status Word

'65 81'

'67 00'

'69 82'

'69 85'

'6A 80'

'6A 86'

'6A 89'

'90 00'

Memory failure

Wrong length

Security status not satisfied

Conditions of use not satisfied

Incorrect parameters in the command data field

Incorrect P1-P2

Data object already exists

Successful execution

#### 3.8.7 DELETE DATA Command

3.8.7.1

Description

The DELETE DATA command is used for Data Object deletion.

The command may be used to delete Security Objects.

Note: The DELETE DATA command is a new command defined by a new version of ISO/IEC 7816-9 that is still under validation.

3.8.7.2

Condition of Usage

The DELETE DATA command shall not execute unless the security condition associated with the access mode DELETE DATA in the Security Attribute of the currently selected ADF evaluates to TRUE with respect
to the current security status.

3.8.7.3

APDU Command

CLA

INS

P1

P2

Lc

Table 3-24: DELETE DATA Command

See section 2.1.

`'EE'`

`'00'`

`'00'`

Var

Command Data Field

Data Object Identifier

Le

`'00'`

Response Data Field

Absent

3.8.7.4

Command Data Field

The command data field is composed of the Data Object Identifier.

3.8.7.5

Status Word

Table 3-25: DELETE DATA Status Word

SW1 SW2

Description

'67 00'

'69 82'

'69 85'

'6A 82'

'6A 86'

'90 00'

Wrong length

Security status not satisfied

Conditions of use not satisfied

Data Object not found

Incorrect P1-P2

Successful execution

### 3.9 Secure Messaging

This section describes how to apply SCP `'03'` secure messaging over APDU commands.

The secure messaging is a mechanism to protect input and output data transmission in integrity and in confidentiality. The security level of the SCP `'03'` session defines the required input and output protection.
This security level is defined by the GENERAL AUTHENTICATE command in the template dynamic authentication data objects.

Bit three (b3) and four (b4) in the CLASS byte of the command shall be set to one to indicate that input and output secure messaging is present.

When bit five (b5) is also set to one (i.e. command chaining is used), secure messaging shall be applied to the entire message before command fragmentation for data transportation (see section 3.10.5).

A data field in Secure Messaging Format shall be constructed as described in the following sections.

#### 3.9.1 Secure Message Data Objects

When secure messaging is present, it shall be managed in BER-TLV format as defined in [7816-4] Table 49.

Only data objects with tags listed in Table 3-26 shall be used to construct data objects in a data field in
Secure Messaging format.

Tag

`'81'`

`'87'`

`'8E'`

`'97'`

`'99'`

Table 3-26: Secure Message Data Objects

Description

Plain value not encoded in BER-TLV

Cryptogram (padding-content indicator followed by cryptogram not BER-TLV encoded)

Cryptographic checksum

Le

Status word

#### 3.9.2 Secure Messaging Format

3.9.2.1

Abbreviations Used in this Section

• PB = Variable padding bytes for block authentication ([7816-4] 10.2.3.1)

• PI = Cryptogram Padding Indicator ([7816-4] 10.2.2, value always `'01'`)

• C-MAC = Command-MAC

• R-MAC = Response-MAC

3.9.2.2

Computation Rules

• Comply with [7816-4] 10.2.3.1

• Not encapsulated header is permitted provided CLA is set to:

o `'0C'` (Last or Single command)
o `'1C'` (First or Intermediate command in a chain)

• The initial MAC chaining value shall be set to '00000000000000000000000000000000'

• MAC chaining value is defined in [Amd D] in section 6.2.4 for C-MAC, section 6.2.5 for R-MAC.

• MAC shall be computed as specified for CMAC in NIST SP 800-38B ([SP800-38b])

3.9.2.3

Command MAC without Confidentiality

Figure 3-7 describes how to compute the C-MAC and how to format the APDU command.

Figure 3-7: Command MAC without Confidentiality

PB: Padding Bytes: '80 .. 00' {12 bytes}

MAC Chaining Value (16 bytes)

CLA=
`'0C'`

INS P1 P2

PB

`'81'`

Lc

Command Data Field (Length: Lc)

`'97'`

Le
Length

Le

Padding:
'80 ... 00'

SM SPECIFICATION FOR C-MAC ONLY

S-MAC

CMAC
(SP 800-
38 B)

MAC Chaining Value

8 most significant Bytes

CLA=
`'0C'`

INS P1 P2

Lc'

`'81'`

Lc

Command Data Field (Length: Lc)

`'97'`

Le
Length

Le

`'8E'`

L:8

C-MAC

3.9.2.4

Command MAC with Confidentiality

Figure 3-8 describes how to compute the C-MAC and C-ENC, and how to format the APDU command.

Figure 3-8: Command MAC with Confidentiality

CLA=
`'0C'`

INS P1 P2

Lc

Command Data Field (Length: Lc)

Command Data Field (Length: Lc)

Padding:
'80 ... 00'

PI: Padding Indicator:

PI=`'01'`: Padding = '80 ... 00'

S-ENC

ENC

ICV

PB: Padding Bytes: '80 ... 00' {12 bytes}

MAC Chaining Value (16 bytes)

CLA=
`'0C'`

INS P1 P2

PB

`'87'`

Lcc
+1

PI

Ciphered Command Data Field
(Length: Lcc -8 – padding length)

`'97'`

Le
Length

'Le'

Padding:
'80 ... 00'

SM SPECIFICATION FOR C-MAC AND C-ENC

S-MAC

CMAC
(SP 800-
38 B)

MAC Chaining Value

8 most significant bytes

CLA=
`'0C'`

INS P1 P2

Lc'

`'87'`

Lcc
+1

PI

Ciphered Command Data Field
(Length: Lc)

`'97'`

Le
Length

Le

`'8E'`

L:8

C-MAC

3.9.2.5

Response MAC without Confidentiality

Figure 3-9 describes how to compute the R-MAC and how to format the APDU command.

Figure 3-9: Response MAC without Confidentiality

MAC Chaining Value (16 bytes)

`'81'`

Lr

Response Data Field

`'99'`

L:`'02'`

Status Words

Padding:
'80 ... 00'

SM SPECIFICATION FOR R-MAC

S-RMAC

CMAC
(SP 800-
38 B)

CMAC result (16 bytes)

8 most significant Bytes

`'81'`

Lr

Response Data Field (Length: L)

`'99'`

L:`'02'`

Status Words

`'8E'`

L:8

R-MAC

'SW1-SW2'
Processing
status

3.9.2.6

Response MAC with Confidentiality

Figure 3-10 describes how to compute the R-MAC and R-ENC, and how to format the APDU command.

Figure 3-10: Response MAC with Confidentiality

Response Data Field (Length: Lc)

Response Data Field (Length: Lc)

Padding:
'80 ... 00'

PI: Padding Indicator:

PI=`'01'`: Padding = '80 ... 00'

S-ENC

ENC

ICV

MAC Chaining Value (16 bytes)

`'87'`

L+1

PI

Encrypted Response Data Field
(Length: L)

`'99'`

L:`'02'`

Status Words

Padding:
'80 ... 00'

SM SPECIFICATION FOR R-MAC AND R-ENC

S-RMAC

CMAC
(SP 800-
38 B)

CMAC result (16 bytes)

8 most significant Bytes

`'87'`

L+1

PI

Encrypted Response Data Field
(Length: L)

`'99'`

L:`'02'`

Status Words

`'8E'`

L:8

R-MAC

'SW1-SW2'
Processing
status

##### 3.9.2.7 MAC Chaining Mechanism

The MAC chaining mechanism is described in Figure 6-3 of [Amd D].

### 3.10 Command Chaining

This section describes how command chaining may be used to convey long command and response data fields.

Command chaining shall be indicated by setting bit 5 of the CLASS byte of an APDU command. Response chaining shall be managed using the Status Word '61 xx' and the GET RESPONSE command.

#### 3.10.1 GET RESPONSE Command

The GET RESPONSE command shall be managed both at the Operating System level as an ISO 7816-4
APDU command and as an application command to manage output chaining and data transmission, as described below.

T=0

In T=0, the first '61 xx' Status Word shall be seen as a protocol Status Word, directly sent by the Operating
System, to complete a case 2 or a case 4 command.

The associated GET RESPONSE command is also managed by the Operating System, and the application neither receives nor manages this APDU.

The next '61 xx' Status Word shall be managed by the application and the associated GET RESPONSE command is an application command.

T=1 and T=CL

The T=1 and T=CL protocols don’t need a '61 xx' Status Word to send the first part of the data, so each
'61 xx' Status Word shall be sent by the application, and GET RESPONSE commands are received and managed by the application.

#### 3.10.2 Input Chaining (T=0 & T=1)

The input chaining is defined by using bit 5 of the CLASS byte.

Figure 3-11: Input Command Chaining (T=0 & T=1) for Short APDUs

All data to transmit to the card

Data (part 1) Data (part 2)

...

Data (part n)

255 bytes block

<=255 bytes block

HOST

Command header
(CLA with bit 5 raised,
INS, P1, P2, Licc)

Data in (part 1)

Command header
(CLA with bit 5 raised,
INS, P1, P2, Licc)

Data in (part 2)

...

Command header
(CLA with bit 5 not raised,
INS, P1, P2, Licc)

Data in (part n)

CARD

'90 00'

'90 00'

'90 00'

#### 3.10.3 Output Chaining T=0

The output command chaining is managed using the Status Word '61 xx' and the GET RESPONSE command.

Figure 3-12: Output Command Chaining Example T=0 for Short APDUs

All data to be retrieved from the card

Data (part 1)

Data (part 2)

...

Data (part n)

256 bytes block

<=256 bytes block

HOST

CARD

Command header
(CLA with bit 5 not raised,
INS, P1, P2, Le)

GET RESPONSE
command

GET RESPONSE
command

Data in (part 1)

'61 00'

Data in (part 2)

'61 00'

...

Data in (part n)

'90 00'

#### 3.10.4 Output Chaining T=1

The output command chaining is managed by the Status Word '61 xx' and the GET RESPONSE command.

Figure 3-13: Output Command Chaining Example T=1 for Short APDUs

All data to be retrieved from the card

Data (part 1)

Data (part 2)

...

Data (part n)

256 bytes block

<=256 bytes block

HOST

CARD

Command header
(CLA with bit 5 not raised,
INS, P1, P2, Le)

GET RESPONSE Command
Header
(application command)

GET RESPONSE Command
Header
(application command)

Data in
(part 1)

'61 00'

Data in
(part 2)

'61 00'

...

Data in
(part n)

'90 00'

#### 3.10.5 Secure Messaging and Command Chaining

##### 3.10.5.1 General Mechanism

When input or output command chaining is used, the secure messaging is computed on the entire message before command fragmentation for data transportation.

Figure 3-14: Secure Messaging Computation

Data to Transmit

Add Secure Messaging

PREPARATION
OF DATA

Cipher(data)

CMAC or
RMAC

Split for transmission

Block 1

Block 2

...

Block n

##### 3.10.5.2 T=0, Case 1, with C_MAC, C_DECRYPTION, R_MAC, and R_ENC

Figure 3-15: Secure Messaging and Command Chaining in T=0, Case 1

Command Header
(CLA, INS, P1, P2, Lc)
(bit 4 and bit 3 set to one for secure messaging in class)

Host

CMAC

GET RESPONSE Command
Header
(protocol command not
processed by the application)

Card

Process the command

'61 xx'

RMAC

'90 00'

##### 3.10.5.3 T=0, Case 2, with C_MAC, C_DECRYPTION, R_MAC, and R_ENC

Figure 3-16: Secure Messaging and Command Chaining in T=0, Case 2

Command Header
(CLA, INS, P1, P2, Lc)
(bit 4 and bit 3 set to one for secure messaging in class)

Host

CMAC

GET RESPONSE
Command Header
(protocol command not processed by the application)

GET RESPONSE
Command Header
(application command)

...

GET RESPONSE
Command Header
(application command)

Card

Process the command

'61 xx'

Data Out
Block 1

'61 xx'

Data Out
Block 2

'61 xx'

Data Out
Block n
with RMAC

'90 00'

##### 3.10.5.4 T=0, Case 3, with C_MAC, C_DECRYPTION, R_MAC, and R_ENC

Figure 3-17: Secure Messaging and Command Chaining in T=0, Case 3

Command Header
(CLA, INS, P1, P2, Lc)
(bit 5 set for chaining and
bit 4 and bit 3 set to one for secure messaging in class)

Host

Data In
 Block 1

...

Command Header
(CLA, INS, P1, P2, Lc)
(bit 5 not set for end of chaining and bit 4 and bit 3 set to one for
secure messaging in class)

Data In
Block n
with CMAC

GET RESPONSE Command Header
(protocol command not processed by the application)

Card

Process the command

'90 00'

Process the command

'61 xx'

RMAC

'90 00'

##### 3.10.5.5 T=0, Case 4, with C_MAC, C_DECRYPTION, R_MAC, and R_ENC

Figure 3-18: Secure Messaging and Command Chaining in T=0, Case 4

Command Header
(CLA, INS, P1, P2, Lc)
(bit 5 set for chaining and
bit 4 and bit 3 set to one for secure messaging in class)

Host

Data In
 Block 1

Command Header
(CLA, INS, P1, P2, Lc)
(bit 5 not set for end of chaining and bit 4 and bit 3 set to one for
secure messaging in class)

Data In
Block N
with CMAC

GET RESPONSE Command Header
(protocol command not processed by the application)

GET RESPONSE Command Header
(application command)

GET RESPONSE Command Header
(application command)

Card

Process the command

'90 00'

Process the command

'61 xx'

Data Out
Block 1

'61 xx'

Data Out
Block 2

'61 xx'

Data Out
Block n
with RMAC

'90 00'

...

...

##### 3.10.5.6 T=1, Case 1, with C_MAC, C_DECRYPTION, R_MAC, and R_ENC

Figure 3-19: Secure Messaging and Command Chaining in T=1, Case 1

Host

Card

Command Header
(CLA, INS, P1, P2, Lc)
(bit 4 and bit 3 set to one for secure messaging in class)

CMAC

Le

Process the command

RMAC

90 00

##### 3.10.5.7 T=1, Case 2, with C_MAC, C_DECRYPTION, R_MAC, and R_ENC

Figure 3-20: Secure Messaging and Command Chaining in T=1, Case 2

Command Header
(CLA, INS, P1, P2, Lc)
(bit 4 and bit 3 set to one for secure messaging in class)

Host

Card

CMAC

Le

Process the command

GET RESPONSE Command Header
(application command)

...

GET RESPONSE Command Header
(application command)

Data Out
Block 1

'61 xx'

Data Out
Block 2

'61 xx'

Data Out
Block n
with RMAC

'90 00'

##### 3.10.5.8 T=1, Case 3, with C_MAC, C_DECRYPTION, R_MAC, and R_ENC

Figure 3-21: Secure Messaging and Command Chaining in T=1, Case 3

Host

Card

Command Header
(CLA, INS, P1, P2, Lc)
(bit 5 set for chaining and
bit 4 and bit 3 set to one for
secure messaging in class)

Data In
 Block 1

Command Header
(CLA, INS, P1, P2, Lc)
(bit 5 not set for end of
chaining and
bit 4 and bit 3 set to one for
secure messaging in class)

Data In
 Block n with
CMAC

Le

...

Process the command

'90 00'

Process the command

RMAC

'90 00'

##### 3.10.5.9 T=1, Case 4, with C_MAC, C_DECRYPTION, R_MAC, and R_ENC

Figure 3-22: Secure Messaging and Command Chaining in T=1, Case 4

Host

Card

Command Header
(CLA, INS, P1, P2, Lc)
(bit 5 set for chaining and
bit 4 and bit 3 set to one for secure messaging in class)

Data In
 Block 1

Command Header
(CLA, INS, P1, P2, Lc)
(bit 5 not set for end of chaining and bit 4 and bit 3 set to one for secure
messaging in class)

Data In
 Block n
with CMAC

Le

GET RESPONSE Command Header
(application command)

GET RESPONSE Command Header
(application command)

...

...

Process the command

'90 00'

Process the command

Data Out
Block 1

'61 xx'

Data Out
Block 2

'61 xx'

Data Out
Block n with
RMAC

'90 00'

## 4 Applications and Card Content Management

### 4.1 Introduction

Card content management commands are used to load, install, and remove applications on the card.

These operations shall be performed only by the ISO-SD.

Card content management commands shall be accepted only if the ISO-SD has been successfully authenticated.

### 4.2 Application Dedicated File Template

An ADF is a structure hosting an application on the ISO-SD hierarchy. An ADF shall be defined as a named structure that contains control parameters, BER-TLV objects, Security Objects, and elementary files.

The Control Parameter Template (tag `'62'`) associated with an application ADF shall contain Data Objects with tags listed in Table 4-1.

Table 4-1: Control Parameter Template for ADF

Tag

Length Description

`'62'`

Var

Control Parameter Template

Tag

Len

Description

`'82'`

`'84'`

`'87'`

File Descriptor Byte

5-16 Application Dedicated File Name

Identifier of an EF containing an extension of the File
Control Information

Presence

Mandatory

Mandatory

Mandatory

Optional

`'8A'`

ISO Life Cycle Status byte (read only attribute)

Mandatory

`'A3'`

Var

Security Attribute Template

Optional

Tag

Len

Description

`'91'`

Physical Interface Byte

Mandatory

`'9C'`

Var

Security Attribute in Compact Format

Mandatory

Tag

Len

Description

`'AC'`

Var

Cryptographic Mechanism Identifier Template

Optional

Tag

Len

Description

`'80'`

Cryptographic Mechanism Reference
(See Table 2-2.)

Mandatory

The File Descriptor Byte for an ADF shall be `'38'`.

Each card application is identified by its Application Dedicated File Name.

An Application Dedicated File Name corresponds to an Application Identifier (AID) for Java Card and
GlobalPlatform specifications.

A card that supports the ISO-SD command set has at least one and possibly several ADF.

Only one level of application is allowed in an ISO-SD hierarchy.

An ADF can be selected only by its Application Dedicated File Name, which can be discovered by using
EF.DIR.

The files rooted at an ADF shall contain all the Data Objects encoding the data elements of the application.

Application Data Objects are stored in the ADF or in the EFs under the ADF. Files are readable using an odd instruction (INS) byte form of the GET DATA command.

The cryptographic mechanisms available for use when an ADF is currently selected shall be described in the
Cryptographic Mechanism Identifier Template (tag `'AC'`) in the Control Parameter Template (tag `'62'`) of the ADF.

### 4.3 Application Capability Descriptor (Tag '7F 63')

To facilitate the integration of a card supporting the ISO-SD command set with ISO/IEC 24727 middleware, the Application Capability Descriptor (ACD) is retrievable from each application in the ISO-SD hierarchy.

The ACD Data Object shall be stored at the ADF level.

The ACD of a selected card application can be retrieved at any time with a GET DATA command with
P1-P2 = '3F FF' and a command data field that contains '5C 02 7F 63'.

The content of the ACD is defined by [24727-2] and no optional tag is used in this template for the ISO-SD.

Table 4-2: Application Capability Descriptor for ISO-SD (Tag '7F 63')

Tag

Length

Name

Description

Presence

'7F 63' Variable Application Capability Descriptor

See [24727-2], section 6.1.

Mandatory

### 4.4 Application Life Cycle State

Figure 4-1: Application Life Cycle State Transitions

Creation

AMR P1=`'04'`

Initialization

AMR P1=`'08'`

Operational
Activated

DEACTIVATE
FILE (ADF)

Operational
Deactivated

REMOVE
APPLICATION
P1=`'02'`

REMOVE
APPLICATION
P1=`'06'`

REMOVE
APPLICATION
P1=`'06'`

ACTIVATE
FILE (ADF)

Note: All these transitions shall be performed by the ISSD

ELF life cycle state

Application life cycle state

Table 4-3 shows the mapping between ISO states and GlobalPlatform states.

Table 4-3: Life Cycle Mapping Between ISO and GlobalPlatform for Applications

GlobalPlatform State

GlobalPlatform Value

ISO State
Creation(1)

Initialization

ISO Value

`'01'`

`'03'`

`'05'`

`'04'`

Operational Activated

Application specific state(2)(3)

LOADED but not yet INSTALLED

SELECTABLE

`'01'`

`'07'`

`'0F'`

Operational Deactivated

LOCKED

bit 8 set to one

(1) The Creation state is not exposed at the interface level. It is an abstract state.

(2) The ISO-SD is able to perform the transition of an application from selectable to an application specific

state `'0F'`.

(3) Any application specific state value shall be mapped onto the Operational Activated ISO state.

### 4.5 ISO-SD APDU Commands for Card Content Management

Table 3-8 on page 46 provides a mapping between the ISO APDUs and the GlobalPlatform APDUs. This section describes the following ISO-SD APDU commands:

• Application Management Request Command

• Load Application Command

• Remove Application Command

• Activate File (ADF) Command

• Deactivate File (ADF) Command

The remaining ISO-SD commands are described in section 3.8.

#### 4.5.1 APPLICATION MANAGEMENT REQUEST (AMR) Command

4.5.1.1

Description

The APPLICATION MANAGEMENT REQUEST command executes the life cycle transition procedure for an application. The ISO-SD application verifies the application management request information present in the
command data field. This command may be followed by the LOAD APPLICATION command.

4.5.1.2

Condition of Usage

This command shall be issued in a secure channel. That is, prior to issuing this command, an authentication shall be performed on the ISO-SD with the command GENERAL AUTHENTICATE.

4.5.1.3

APDU Command

Table 4-4: APPLICATION MANAGEMENT REQUEST (AMR) Command

CLA

INS

P1

P2

Lc

See section 2.1.

`'40'`

Application Life Cycle Status Control P1

`'00'` (No Information Given)

Variable

Command Data Field

Application management request information

Le

Variable

Response Data Field

Additional information

4.5.1.4

Reference Control Parameter P1: Application Life Cycle Status Control

Table 4-5: APPLICATION MANAGEMENT REQUEST P1

b8 b7 b6 b5 b4 b3 b2 b1 Description

Mapping to
GlobalPlatform Command

Transition from application
nonexistent to Creation state

INSTALL [for load]
(P1=`'02'`) + LOAD

Transition from Creation state
to Initialization state

INSTALL [for install and
make selectable] (P1=`'0C'`)

Transition from application
nonexistent to Initialization
state

INSTALL [for load, install
and make selectable] +
LOAD

Transition from Initialization
state to Operational Activated
state

Transition from Creation state
to Operational Activated state

Transition from application
nonexistent to Operational
Activated state

SET STATUS (P1=`'40'`,
P2=`'0F'`)

INSTALL [for install and
make selectable] (P1=`'0C'`)
+ SET STATUS (P1=`'40'`,
P2=`'0F'`)

INSTALL [for load, install
and make selectable] +
LOAD + SET STATUS
(P1=`'40'`, P2=`'0F'`)

Note: According to GlobalPlatform, SET STATUS P2=`'0F'` shall be performed by an application and not by a
Security Domain.

4.5.1.5

Reference Control Parameter P2

P2 shall be equal to `'00'`, which indicates “No information given” (defined in [7816-13]).

4.5.1.6

Command Data Field

The command data field includes the Data Objects listed in Table 4-6.

Table 4-6: APPLICATION MANAGEMENT REQUEST Command Data Field

Tag

`'61'`

Len

Var

Value

Application Template

This value is application dependent.

Presence

Tag

`'4F'`

Len

Value

Presence

5-16 Application AID

Mandatory for:
• Transition from Creation state

to Initialization state

• Transition from application
nonexistent to Initialization
state

• Transition from Creation state to Operational Activated state

• Transition from Initialization

state to Operational Activated
state

• Transition from application
nonexistent to Operational
Activated state

`'62'`

Var

Control Parameter (CP) Template

Mandatory if P1=`'0C'` or P1=`'04'`

This value is application dependent.

`'64'`

Var

File Management Data (FMD)

Mandatory if P1=`'0C'` or P1=`'04'`

These values are application dependent.

Tag

Len

Value

Presence

Mandatory if P1=`'0C'` or P1=`'04'`

'7F 69'

Var

Identity of Executable Module
AID

Note: The Executable Module
AID is composed of the
Elementary Load File AID plus
two bytes for Executable
Module version (Major and
Minor).

`'53'`

Var

Discretionary Data that contains the Executable Load File AID.

Optional. If not present, an implicit
ELF AID shall be used

'7F 3D' Var

One or more signature data blocks

Tag

`'9E'`

Len

Value

Var

Token (for computation
description, see [GPCS]
section C.4)

Conditional

Presence

Conditional

Tags `'61'`, `'62'`, and `'64'` may contain additional tags that are application dependent.

4.5.1.7

Response Data Field

Table 4-7: APPLICATION MANAGEMENT REQUEST Response Data Field

Length

Data Element

1-2

Length of Receipt (`'00'` – `'7F'` or '81 80' – '81 FF')

Variable

Receipt (for computation description, see [GPCS] section C.5)

Presence

Mandatory

Conditional

4.5.1.8

Status Word

Table 4-8: APPLICATION MANAGEMENT REQUEST Status Word

SW1 SW2

Description

'69 82'

'69 85'

'90 00'

Security status not satisfied

Conditions of use not satisfied

Successful execution

#### 4.5.2 LOAD APPLICATION Command

4.5.2.1

Description

The LOAD APPLICATION command transfers an application to the card.

This command is optional and not all smart card are mandated to support it.

An application may be partitioned into multiple components and each component may be partitioned into multiple blocks for transmission to the card. Each LOAD APPLICATION command transfers one block to the
card.

An APPLICATION MANAGEMENT REQUEST command shall immediately precede the first LOAD
APPLICATION command.

The target application name is specified in the preceding APPLICATION MANAGEMENT REQUEST.

Memory resource assignment and setting of the application life cycle state to an appropriate value is done on the basis of information provided by the sequence of LOAD APPLICATION commands.

4.5.2.2

Condition of Usage

An APPLICATION MANAGEMENT REQUEST command with P1=`'02'` (Transition from application nonexistent to Creation state) shall be issued immediately before the first LOAD APPLICATION command.

That means that this command shall be issued in a secure channel. That is, prior to issuing this command, an authentication shall be performed on the ISO-SD with the command GENERAL AUTHENTICATE.

4.5.2.3

APDU Command

Table 4-9: LOAD APPLICATION Command

CLA

INS

P1

P2

Lc

See section 2.1.

`'EA'`

`'00'`

`'00'`

Variable (number of bytes in the command data field)

Command Data Field

Load Block

Le

Variable

Response Data Field

Additional information

4.5.2.4

Reference Control Parameters P1 P2

P1 and P2 shall be equal to `'00'`.

An Elementary Load File (ELF) may be partitioned into multiple components and each component may be partitioned into multiple blocks for transmission to the card. Each LOAD APPLICATION command transfers
one block to the card.

In that case, it is not possible to send each block of the elementary load file in a random order and bit 5 of the CLASS byte is used as for regular command chaining mechanism.

In case of a bad loading, the loading is aborted.

In case of reception of a command in between two LOAD APPLICATION commands, the loading is aborted.

If loading is aborted, then the card shall not keep any information/data of the previous LOAD APPLICATION command and the memory shall be recovered.

4.5.2.5

Command Data Field

LOAD APPLICATION includes a Load Block in the data field, with length specified by Lc.

Table 4-10: LOAD APPLICATION Command Data Field

Tag

`'C4'`

Length

Value

Var

Elementary Load File

'7F 3D' Var

One or more signature data blocks

Tag

Len

Value

`'9E'`

Var

Load Token (for computation description, see
[GPCS] section C.4)

4.5.2.6

Response Data Field

Table 4-11: LOAD APPLICATION Response Data Field

Length

Data Element

1-2

Var

Length of Receipt (`'00'` – `'7F'` or '81 80' – '81 FF')

Receipt (for computation description, see [GPCS] section C.5)

Presence

Mandatory

Conditional

Presence

Conditional

Presence

Mandatory

Conditional

If the LOAD APPLICATION command does not contain the last block in the sequence, a single byte of `'00'` shall be returned indicating that no additional data is present.

For a LOAD APPLICATION command containing the last block in the sequence being issued to a Security
Domain with the Delegated Management privilege, the data field may contain the confirmation of the load procedure.

4.5.2.7

Status Word

Table 4-12: LOAD APPLICATION Status Word

SW1 SW2

Description

'65 81'

'69 82'

'69 85'

'6A 84'

'90 00'

Memory failure

Security status not satisfied

Conditions of use not satisfied

Memory full

Successful execution

#### 4.5.3 REMOVE APPLICATION Command

4.5.3.1

Description

The REMOVE APPLICATION command shall delete an application.

The card manager application (ISO-SD) shall be selected and verifies the application removing information, when present in the command data field.

The resources supporting the application may be reclaimed.

4.5.3.2

Condition of Usage

This command shall be issued in a secure channel. That is, prior to issuing this command, an authentication shall be performed on the ISO-SD with the command GENERAL AUTHENTICATE.

4.5.3.3

APDU Command

CLA

INS

P1

P2

Lc

Table 4-13: REMOVE APPLICATION Command

See section 2.1.

`'EC'`

Removing state control, see Table 4-14

`'00'`

Variable (number of bytes in the command data field)

Command Data Field

Application removing information

Le

Variable

Response Data Field

Additional information

4.5.3.4

Reference Control Parameter P1

b8 b7 b6 b5 b4 b3 b2 b1 Description

Table 4-14: REMOVE APPLICATION P1

Transition from Creation state to Application Removed state

Transition from Initialization state to Creation state

Transition from Initialization state to Application Removed state

Transition from Operational (Activated or Deactivated) state to Creation state

Transition from Operational (Activated or Deactivated) state to Application Removed state

4.5.3.5

Command Data Field

Table 4-15: REMOVE APPLICATION Command Data Field

Tag

`'4F'`

Length

Value

Var

AID of the application to be removed

'7F 3D' Var

Digital signature

Tag

Len

Value

`'9E'`

Var

Delete Token (for computation description, see [GPCS] section C.4)

4.5.3.6

Response Data Field

Table 4-16: REMOVE APPLICATION Response Data Field

Length

Data Element

1-2

Var

Length of Receipt (`'00'` – `'7F'` or '81 80' – '81 FF')

Receipt (for computation description, see [GPCS] section C.5)

4.5.3.7

Status Word

Table 4-17: REMOVE APPLICATION Status Word

SW1 SW2

Description

'69 85'

'6A 88'

'90 00'

Conditions of use not satisfied

Application not found

Successful execution

Presence

Mandatory

Conditional

Presence

Conditional

Presence

Mandatory

Conditional

#### 4.5.4 ACTIVATE FILE (ADF) Command

4.5.4.1

Description

The ACTIVATE FILE command activates the ADF specified in the command data field.

It is the equivalent of a SET STATUS command sent to unlock an application.

4.5.4.2

Condition of Usage

This command shall be performed inside a secure channel. That is, prior to issuing this command, an authentication shall be performed on the ISO-SD with the command GENERAL AUTHENTICATE.

4.5.4.3

APDU Command

Table 4-18: ACTIVATE FILE Command

CLA

INS

P1

P2

Lc

See section 2.1.

`'44'`

`'04'` (ADF)

`'00'`

Variable (number of bytes in the command data field)

Command Data Field

Application Dedicated File Name

Le

Variable

Response Data Field

Additional information

4.5.4.4

Command Data Field

Table 4-19: ACTIVATE FILE Command Data Field

P1 Value

Command Data Field Meaning

`'04'`

ADF Name

4.5.4.5

Response Data Field

Table 4-20: ACTIVATE FILE Response Data Field

Length

Data Element

1-2

Var

Length of Receipt (`'00'` – `'7F'` or '81 80' – '81 FF')

Receipt (for computation description, see [GPCS] section C.5)

Presence

Mandatory

Conditional

4.5.4.6

Status Word

Table 4-21: ACTIVATE FILE Status Word

SW1 SW2

Description

'64 00'

'69 82'

'90 00'

Execution error

Security status not satisfied

Successful execution

#### 4.5.5 DEACTIVATE FILE (ADF) Command

4.5.5.1

Description

The DEACTIVATE FILE command deactivates the ADF specified in the command data field.

It is the equivalent of a SET STATUS command sent to lock an application.

4.5.5.2

Condition of Usage

This command shall be performed inside a secure channel. That is, prior to issuing this command, an authentication shall be performed on the ISO-SD with the command GENERAL AUTHENTICATE.

4.5.5.3

APDU Command

Table 4-22: DEACTIVATE FILE Command

CLA

INS

P1

P2

Lc

See section 2.1.

`'04'`

`'04'` (ADF)

`'00'`

Variable (number of bytes in the command data field)

Command Data Field

Application Dedicated File Name

Le

Response Data Field

`'00'`

None

4.5.5.4

Command Data Field

Table 4-23: DEACTIVATE FILE Command Data Field

P1 Value

Command Data Field Meaning

`'04'`

Application Dedicated File Name

4.5.5.5

Status Word

Table 4-24: DEACTIVATE FILE Status Word

SW1 SW2

Description

'69 82'

'6A 80'

'90 00'

Security status not satisfied

Incorrect parameters in the command data field

Successful execution

### 4.6 SELECT (ISD) Command

#### 4.6.1 Description

The SELECT command as defined in Table 4-25 is used to select the Issuer Security Domain.

This command is directly interpreted by the OPEN that selects the corresponding application.

#### 4.6.2 Condition of Usage

The access condition associated with this command is Always. That is, nothing is necessary prior to using this command.

#### 4.6.3 APDU Command

Table 4-25: SELECT ISD Command

CLA

INS

P1

P2

Lc

`'00'` to `'03'`

`'A4'`

`'04'`

`'00'`

Not present

Command Data Field

Empty

Le

`'00'`

Response Data Field

Data requested in P2, as described in Table 4-28

#### 4.6.4 Status Word

Table 4-26: SELECT ISD Status Word

SW1 SW2

Description

'62 83'

'90 00'

The card is locked

Successful execution

### 4.7 SELECT (Application Dedicated File) Command

#### 4.7.1 Description

The SELECT command as defined in Table 4-27 shall be processed by the OPEN and shall be used to select an ADF or an ISO-SD.

#### 4.7.2 Condition of Usage

The access condition associated with this command is Always. That is, nothing is necessary prior to using this command.

#### 4.7.3 APDU Command

Table 4-27: SELECT ADF Command

CLA

INS

P1

P2

Lc

`'00'` to `'03'`

`'A4'`

`'04'`

See Table 4-28.

Var

Command Data Field

Application Dedicated File Name

Le

`'00'`

Response Data Field

Data requested in P2, as described in Table 4-28

Table 4-28: SELECT ADF P2

b8 b7 b6 b5 b4 b3 b2 b1 Meaning

x

0 Return data formatted according to [7816-4]
§ 11.1.1 that corresponds to File Control
Information Template

Support

Mandatory

x

x

x

x

x

x

x

0 Return the Control Parameter (CP) Template

Optional

0 Return the File Management Data (FMD)

0 No response data field

0 Select first or only occurrence

0 Select next occurrence

Optional

Optional

Optional

Optional

The Application is required to provide the requested data to the OPEN. The OPEN will forward it in the response of the SELECT command.

#### 4.7.4 Status Word

Table 4-29: SELECT ADF Status Word

SW1 SW2

Description

'6A 81'

'6A 82'

'90 00'

Function not supported (e.g. the card is locked)

Selected application not found

Successful execution

## Annex A Use Cases Example

A.1 SCP `'03'` Key Loading

A.1.1 Context

The ISO-SD is installed and selected.

A secure channel is open with SCP `'03'` in Clear Mode.

The Key value pushed is equal to '11223344556677889911223344556600'.

The current Key Encryption Key value is '99887766554422113366554477889966'.

The Key that is updated is an AES 128 bit ECB key with a Reference Data Qualifier equal to `'9A'`.

A.1.2 APDU Description

Update an AES key with a PUT KEY APDU command.

Table A-1: PUT DATA Key Example with Field Description

Class

Ins P1 P2 Licc Command Data Field

Le Response
Data Field

SW

`'00'`

`'DB'`

`'3F'`

`'FF'`

'xx'

{ `'5C'` `'03'` `'5F9A08'` }

`'00'` None

'90 00'

{ `'87'` `'10'`
'6E74B2BB6DDBF85080B98B332925299F' }

{ `'8E'` `'03'` `'CDAC4D'` }

A.2 Application Installation

A.2.1 Context

The ISO-SD is installed and selected.

A secure channel is open with SCP `'03'` in Clear Mode.

The application installed is in an Executable Load File whose identifier is `'1122334455'`.

The corresponding Executable Module is `'112233445566'`.

The application instance identifier is `'11223344556677'`.

The application is installed with access right for PUT DATA and GET DATA commands set to always for contact interface.

The application is installed with access right for PUT DATA and GET DATA commands set to never for contactless interface.

A.2.2 APDU Description

Class

Ins P1

P2

Licc Command Data Field

Table A-2: Application Installation Description

`'00'`

`'40'`

`'04'`
(transition
from
Creation to
Initialization
state)

`'00'`

`'41'`

{ `'61'` `'09'` { `'4F'` `'07'`
`'11223344556677'` } }

{ `'62'` `'22'` { `'82'` `'01'` `'38'` } { `'84'` `'07'`
`'11223344556677'` } { `'A3'` `'09'`
{ `'91'` `'01'` `'01'` } { `'9C'` `'04'` `'80'` `'03'`
`'00'` `'00'` } } { `'A3'` `'09'` { `'91'` `'01'` `'02'` }
{ `'9C'` `'04'` `'80'` `'03'` `'FF'` `'FF'` } } }

{ `'64'` `'10'` { `'7F49'` `'06'`
`'112233445566'` } { `'53'` `'05'`
`'1122334455'` } }

Le Response
Data Field

SW

`'00'` None

'90 00'

A.3 Open SCP `'03'` Secure Channel with Mutual Authentication

A.3.1 Context

The ISO-SD is installed and selected.

The ISO-SD supports the SCP `'03'` secure protocol with pseudo random computation.

The ISO-SD does not support the R Secure Messaging (R_MAC and R_ENCRYPTION)

The authentication is performed with the Key 9B and with a security level requested of MAC and
ENCRYPTION.

The minimum security level requested by the ISO-SD is C_MAC.

The 9B Key sequence counter is equal to `'000105'`.

The ISO-SD diversification data is equal to '00112233445566778899AABBCCDDEEFF'.

The ISO-SD card Challenge is equal to `'1213141516171819'`.

The Host Challenge is equal to `'9192939495969798'`.

The Host and Card Response Cryptogram are equal to 'xxxxxxxxxxxxxxxx'.

A.3.2 APDU Description

Here is the description of the first GENERAL AUTHENTICATE command to open an SCP `'03'` secure channel:

Table A-3: GENERAL AUTHENTICATE Command #1 Example with Field Description

Class

Ins P1

P2

Licc Command
Data Field

Le Response Data Field

SW

`'00'`

`'87'` Crypto-
graphic
algorithm
reference

`'11'`

Reference
Data
Qualifier

'90 00'

`'13'`

{ `'7C'` (L) { `'88'`
(L) Key Input
Information }
{ `'81'` `'08'`
Host
Challenge } }

{ `'7C'` (L) { `'85'`-`'0A'` Card
Diversification Data }
{ `'88'` (L) Key Output
Information } { `'81'` `'08'` Card
Challenge } { `'82'` `'08'`
Response Cryptogram }
{ `'89'` `'03'` Sequence
Counter } }

Here is the description of the second GENERAL AUTHENTICATE command:

Table A-4: GENERAL AUTHENTICATE Command #2 Example with Field Description

Class

Ins P1

P2 Licc Command Data Field

Le

Response
Data Field

SW

`'0C'`

`'87'` Cryptographic

`'00'`

`'17'`

algorithm reference

{ `'81'` `'0B'` { `'7C'` {`'82'` `'08'`
Response Cryptogram } } }
{ `'8E'` `'08'` C-MAC value }

`'00'` None

'90 00'
