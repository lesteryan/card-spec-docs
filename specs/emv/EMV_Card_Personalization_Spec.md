---
title: "EMV Card Personalization Specification"
standard: EMV
version: "1.0"
publisher: EMVCo
topic: Card personalization procedures and data requirements for EMV payment cards
---

# EMV Card Personalization Specification

## 1. Purpose

Card personalization is one of the major cost components in the production of EMV
cards. This specification standardizes the EMV card personalization process with
the objective of reducing the cost of personalization thus facilitating the migration to
chip.

In today’s environment, there are numerous methods of personalizing EMV cards
and many vendors providing the systems to personalize these cards.  Each time a
native card is developed, or a new application released, issuers and personalization
vendors are obliged to expend significant time and money to develop the
corresponding personalization process.  In addition, these cards are typically
personalized using proprietary commands, often making it difficult for card issuers
to source cards from alternative suppliers or bureaus.

This specification standardizes EMV card personalization leading to faster, more
efficient and more economical solutions. It offers benefits which include: lower set up
costs, faster time to market, greater choice of supplier (card and personalization
bureau) and an enhanced ability to switch suppliers.

Scope

## 2. Scope

In this specification, card personalization means the use of data personalization
commands that are sent to a card that already contains the basic EMV application.
This is sometimes referred to as “on-card” personalization. The specification does not
cover cards where an application load file is personalized before being loaded onto
the card.

In terms of the lifecycle of the card, card personalization is assumed to take place
after pre-personalization (see Definitions) and prior to card issuance. However non-
EMV applications may well use the same personalization process as defined in this
specification. Other card personalization activities – embossing, magnetic stripe
encoding and the personalization of non-EMV IC applications – are not covered.

In terms of the lifecycle of the personalization data, card personalization is assumed
to be defined in terms of two interfaces – the interface between the data preparation
system and the personalization device, and the interface between the
personalization device and the IC.  The interface between the card issuer and the
data preparation system is not covered.  These terms are described in the
Definitions section below.

Card
Manufacturer

Personalization Bureau

Cardholder

Personalization
device

Data
Preparation

Issuer data

Issuer

It is assumed that personalization commands are principally handled by the
application, rather than at card level. Some dialogue between card and
personalization device may occur at card level before the application is selected, e.g.
to identify the card issuer.

Audience

## 3. Audience

There are three intended audiences for this document:

1.  Designers of EMV applications

This audience will use this document as one of the inputs to their design
process.  The areas that are impacted by this document are:
•  Design of the file and data structure for the EMV application on the IC

card.

•  Design and processing of the personalization commands.

2.  Designers of Personalization Device systems

This audience will use this document as a specification for part of the design
for their processing, in particular the input and output interfaces.

3.  Designers of Data Preparation systems

This audience will use this document as a specification for part of the design
for their processing, in particular the output interface.

Normative References

## 4. Normative References

The following documents are referenced in this specification:

EMV2000 Version 4.0
December 1, 2000

Integrated Circuit Card Specification for Payment Systems
Book 1 – Application Independent ICC to Terminal Interface
Requirements

EMV2000 Version 4.0
December 1, 2000

Integrated Circuit Card Specification for Payment Systems
Book 2 – Security and Key Management

EMV2000 Version 4.0
December 1, 2000

Integrated Circuit Card Specification for Payment Systems
Book 3 – Application Specification

GlobalPlatform Load
and Personalization
Interface Specification
V1.0: 2003

GlobalPlatform
Systems Profiles
Specification
V1.0: 2003

ISO/IEC 7816-3:1997

GlobalPlatform Load and Personalization Interface
Specification V1.0: 2003

GlobalPlatform Systems Profiles Specification - V1.0: 2003

Identification cards - Integrated circuit(s) cards with
contacts - Part 3: Electronic signals and transmission
protocols

ISO/IEC 7816-4:1995

Identification cards - Integrated circuit(s) cards with
contacts - Part 4, Inter-industry commands for interchange

ISO/IEC 7816-5:1994

Identification cards - Integrated circuit(s) cards with
contacts - Part 5, Numbering system and registration
procedure for application identifiers

ISO/IEC 7816-6:1996

Identification cards - Integrated circuit(s) cards with
contacts - Part 6, Inter-industry data elements

ISO/IEC 9564-1:2002

Banking – Personal Identification Number (PIN) – Part 1-
Basic principles and requirements for online PIN handling in
ATM and POS systems

ISO/IEC 9797-1:1999

Information Technology – Security Techniques – Message
Authentication Codes – Part 1: Mechanisms using a block
cipher

ISO/IEC 10116:1997

Information Technology – Modes of Operation of an n-bit
block cipher algorithm

Definitions

## 5. Definitions

The following terms are used in this specification.

Application – An application resident in an EMV card.

Application Command – For this document specifically, an APDU command
acceptable to an application after the personalization process has been completed,
and the application selected.

Card – An IC payment card as defined by a payment system.

Card Personalization – The personalization of application data within a card,
using personalization commands.

Data Preparation – The process of preparing and formatting data, ready for
sending to a personalization device.

Payment System – For the purposes of this specification, MasterCard
International, or Visa International Service Association.

Personalization – The personalization of application data to enable a card to be
used by a cardholder.

Personalization Command – A command sent to a selected EMV application in
order to personalize application data.

Personalization Device – A device that accepts data from a data preparation
system, and sends personalization commands to a card.

Pre-personalization – The initialization of card data prior to personalization.

Abbreviations and Notations

## 6. Abbreviations and Notations

The following abbreviations and notations are used in this specification. Additional
abbreviations can be found at the end of this specification in chapter 6.

AID

Application Identifier

ASCII

American Standard Code for Information Interchange

ATR

Answer-to-Reset

BER

BIN

CA

CAD

CBC

CDA

CLA

Basic Encoding Rules

Bank Identification Number

Certification Authority

Card Acceptance Device

Cipher Block Chaining

Combined DDA Application Cryptogram Generation Authentication

Class Byte

C-MAC

Command Message Authentication Code

CPLC

Card Production Life Cycle

CRN

CRT

CSN

DDA

DES

DGI

ECB

EMV

FCI

HSM

Card and Application Management System (CAMS) Reference Number

Chinese Remainder Theorem

Chip Serial Number

Dynamic Data Authentication

Data Encryption Standard

Data Grouping Identifier

Electronic Code Book

Europay, MasterCard and Visa

File Control Information

Hardware Security Module

IC

ICC

ICV

ID

IEC

IIN

INS

ISO

IV

Abbreviations and Notations

Integrated Circuit

Integrated Circuit Card

Initial Chaining Vector

Identifier

International Electrotechnical Commission

Issuer Identification Number

Instruction Byte

International Organization for Standardization

Initialization Vector

KMC

DES Master Key for Personalization Session Keys

LSB

M/O

MAC

MIC

MSB

PAN

PDI

PIN

PK

Least Significant Byte

Mandatory or Optional

Message Authentication Code

Module Identifier Code

Most Significant Byte

Application Primary Account Number

Personalization Device Instructions

Personal Identification Number

Public Key

RFU

Reserved for Future Use (values to be ignored)

R-MAC

Response Message Authentication Code

RSA

SDA

SFI

SKU

Rivest, Shamir and Adleman (Cryptographic
Algorithm)

Static Data Authentication

Short File Identifier

Personalization Session Key

SHA

TK

TLV

var.

Abbreviations and Notations

Secure Hash Algorithm

Transport Key

Tag, Length, Value

Variable

The following notations apply:

Hexadecimal Notation
Values expressed in hexadecimal form are enclosed in single quotes (e.g., ‘_’).  For
example, 27509 decimal is expressed in hexadecimal as ‘6B75’.

Letters used to express constant hexadecimal values are always upper case (‘A’ - ‘F’).
Where lower case is used, the letters have a different meaning explained in the text.

Binary Notation
Values expressed in binary form are followed by a lower case “b”.  For example, ‘08’
hexadecimal is expressed in binary as 00001000b (most significant bit first).

Operators and Functions

∧

∨

:=

( ) or [ ]

B1 B2

[B1 B2]

encrypt( )[ ]

decrypt( )[ ]

DES( )[ ]

DES-1( )[ ]

Logical AND.

Logical OR.

Assignment (of a value to a variable).

Ordered set (of data elements).

Concatenation of bytes B1 (the most significant byte) and B2 (the least
significant byte).

Value of the concatenation of bytes B1 and B2.

The data in the square brackets is encrypted using the key in the normal
brackets.

The data in the square brackets is decrypted using the key in the normal
brackets.

The data in the square brackets is encrypted using DES encryption and the
key in the normal brackets.

The data in the square brackets is decrypted using DES decryption and the
key in the normal brackets.

Abbreviations and Notations

DES3( )[ ]

DES3-1( )[ ]

sign( )[ ]

verify( )[ ]

SHA( )

The data in the square brackets is encrypted using triple DES encryption
and the key in the normal brackets.  Triple DES consists of encrypting an 8-
byte plaintext block X to an 8 byte ciphertext block Y using a double length
(16 byte) secret key K = (KL || KR) where KL and KR are DES keys.  This is
done as follows:
Y := DES3(K)[X]   := DES(KL)[DES-1(KR)[DES(KL)[X]]]

The encryption process is illustrated in section 5.6.1.1.

The data in the square brackets is decrypted using triple DES decryption
and the key in the normal brackets.  Triple DES consists of decrypting an 8-
byte plaintext block X to an 8 byte ciphertext block Y using a double length
(16 byte) secret key K = (KL || KR) where KL and KR are DES keys.  This is
done as follows:

X := DES3-1(K)[Y] := DES-1(KL)[DES(KR)[DES-1(KL)[Y]]]

The data in the square brackets is signed using the key in the normal
brackets.

The data in the square brackets is verified using the key in the normal
brackets.

The results of applying the SHA-1 hash algorithm to the data in the normal
brackets.

XOR

Exclusive OR

Requirement Numbering
Requirements are highlighted by both being indented and numbered with a four
digit reference namely, section, subsection and requirement number. All
requirements in this specification are therefore uniquely numbered with the number
appearing next to each requirement. This convention is adopted to allow test
specifications to be conveniently developed.

A requirement can have different numbers in different versions of the specifications.
Hence, all references to a requirement must include the version of the document as
well as the requirement’s number.

Document Word Usage
The following words are used often in this document and have specific meanings:
•

“Shall” or “Must”
Defines a product or system capability that is required, compelled and
mandatory.
“Should”
Defines a product or system capability that is highly recommended.
“May”
Defines a product or system capability that is optional.

•

•

xiv

Abbreviations and Notations

THIS PAGE LEFT INTENTIONALLY BLANK

1

Card Personalization Data Processing

## 1  Card Personalization Data Processing

### 1.1  Overview of the Process

Within a personalization bureau environment the processing of Personalization
Device Instructions (PDI) and IC card personalization data processing requires the
following three functional steps:

1.  Data preparation
2.  Personalization device set-up and processing
3.  IC card application processing.

Each of these steps, together with the two interfaces (1 to 2, 2 to 3), is briefly
described below and discussed in detail in subsequent chapters.

An overview diagram of the complete EMV Card Personalization process appears in
Annex B.

Data Preparation

Data preparation is the process that creates the data that is to be placed in an IC
card application during card personalization.  Some of the data created may be the
same across all cards in a batch; other data may vary by card.  Some data, such as
keys, may be secret and may need to be encrypted at all times during the
personalization process.

Data preparation may be a single process or it may require interaction between
multiple systems.

Much of the definition of data preparation is application specific.  This document
focuses on the data preparation processes that are commonly used for EMV cards
and a description of these is given in Chapter 2.

Data Preparation-Personalization Device Interface

The output of the data preparation process is a file of personalization data, which is
passed to the personalization device.  The format of the file records is shown in
Table 7.

The data preparation system must protect the completed personalization data file
for integrity and authenticity (e.g. MAC or signed hash). For examples of
implementation, see GlobalPlatform Load and Personalization Interface
Specification.

2

Card Personalization Data Processing

Personalization Device

The personalization device is the terminal that acts on Personalization Device
Instruction data to control how personalization data is selected and then sent to the
IC card application.  For most IC card personalization processes this device must
have access to a security module (HSM) to establish and operate a secure channel
between the personalization device on the one hand and the application on an IC
card on the other. The secure channel services consist of MAC verification/
generation e.g. on commands sent to the application, and decryption and re-
encryption of secret data e.g. PIN values.  Personalization device processing is
described in Chapter 3.

Personalization Device-ICC Interface

The personalization device sends a series of personalization commands to the ICC.
The personalization command flow is shown in Figure 5.

The IC Card Application

The IC card application receives the personalization data from the personalization
device and stores it in its assigned location, for use when the EMV card application
becomes operational.

## Section 4.1 describes the processing requirements for an EMV card application that
must be performed prior to the start of personalization.  The actual processing of the
EMV card prior to personalization (pre-personalization) is outside the scope of this
specification.  However it is assumed that the EMV card application will have secure
messaging keys established for personalization prior to the start of the
personalization process.

### 1.2  The Infrastructure of Card Personalization

The personalization process described in this document is designed to facilitate the
personalization of the EMV application on IC cards.  It creates a personalization
infrastructure that allows for upgrades to EMV applications without requiring a
change to the personalization device processing, and one that can also be extended to
other applications in a generic way.

The personalization infrastructure consists of:

•  Standard security between the personalization device and the IC card.  This is

summarized in section 1.3.

•  Standard commands for sending personalization data to the IC card application.

These are summarized in section 1.4.

•  A standard record format for the personalization data sent to the personalization

device.  This is summarized in section 1.5.

3

Card Personalization Data Processing

### 1.3  Secure Messaging

At the beginning of processing by the personalization device, a secure channel is
established between the personalization device and the IC card EMV application.
The commands used to establish this secure channel are the INITIALIZE UPDATE
command and the EXTERNAL AUTHENTICATE command.  These commands are
described in sections 3.2.3 and 3.2.4 respectively.

Two derived keys on the IC card are used during the establishment of the secure
channel.  These are the KENC, used to generate a session key SKUENC which is in
turn used to create and validate authentication cryptograms, and the KMAC, used to
generate a session key SKUMAC which is in turn used to MAC the EXTERNAL
AUTHENTICATE command.  Both of these keys are derived from the same master key,
the KMC.  The IC card provides the personalization device with the identifiers of the
KMC and the derivation data used to create the derived keys.  The identification of
the KMC is described in section 3.1.  The creation of derived keys is described in
section 4.1.  Once a secure channel is established, personalization data can be sent
to the IC card application. Based on the security level set in the EXTERNAL
AUTHENTICATE command, the SKUENC may also be used to encrypt the command
data field, and the SKUMAC to produce the Command Message Authentication Code
(C-MAC).

### 1.4  The STORE DATA Command

The STORE DATA command is used to send personalization data to the card
application; it is described in detail in section 3.2.5.

In order to reduce personalization time, the data preparation process organizes the
personalization data to be sent to an EMV card application by the personalization
device into data groupings.  A Data Grouping Identifier (DGI) identifies each data
grouping.  The IC card application uses the DGI to determine how the data grouping
is to be processed after it is received from the personalization device.  Much of the
data for an application is organized into records within the application when the
application is designed.  Where this is the case, the easiest way to create data
groupings for an application is to make each record in the application a data
grouping.  The principles of data grouping are described in section 2.2.  The
personalization devices parse the input record and create a STORE DATA command
for each data grouping or group of data groupings (see section 2.4.5) in the input
record.

4

Card Personalization Data Processing

Some data groupings will contain data that must be kept secret during transmission
from the personalization device to the card application; this can be done using a
secret key known on either side of this interface. In this case an additional derived
key (KDEK) on the IC card is used to generate a session key SKUDEK. The KDEK is
derived from the same master key (KMC) as the KENC and KMAC. The IC card
provides the personalization device with the identifiers of the KMC and the
derivation data used to create the derived key.  The SKUDEK, described in section 5.2
may be used for this encryption. In addition to this requirement for security, the
secure messaging described in section 1.3 provides the option for two additional
security features: the C-MAC and command data field encryption for all subsequent
STORE DATA commands.

### 1.5  The Common Personalization Record Format

The common personalization approach requires a common personalization record
format.  This record format is described in section 2.6.  This format has been
developed to support the personalization of one or more applications on a single IC
card.

The overall card personalization process normally consists of a series of processing
modules that perform personalization tasks (e.g. embossing and magnetic stripe
encoding).  Each processing module uses data from the input record for a card to
perform its task for that card.  In the format defined in this document, the data for a
processing module is identified by a Module Identifier Code (MIC).  Each MIC is
followed by the data to be processed for that processing module.  Many processing
modules also require a length field that specifies the length of the data for that
processing module.  The input for the personalization process for non IC card
application data is defined in documentation provided by the personalizer, however,
the basic structure of the most commonly used personalization record format allows
all types of personalization data to be included in the same file.

There will be a MIC that identifies data to be placed on an IC card. The exact MIC
used for personalization data must be established between the data preparation
processing system(s) and the personalization device processing system(s).  In Figure
1, which shows the organization of personalization data for the IC card module,
MIC2 is used to represent the IC card personalization data.  MIC1 and MIC3
indicate non-ICC personalization data.

5

Card Personalization Data Processing

Figure 1 – Overview of IC Card Personalization Data Format

The header portion of this record contains information that is common to all IC card
applications to be personalized.  Header information is described in section 2 Table
7.

An overview of the format of the data for each application is shown in Figure 2.

Figure 2 – Overview of Personalization Data for an IC Card Application

header

data for chip
card appl 1

data for chip
card appl 2

data for chip
card appl 3

data for
perso device

data to be
logged

data to be sent to
IC Application

•  data for personalization device

The first part of the data for an IC card application is data that provides
processing information to the personalization device.  This data consists of the
AID for the application, the identifier of the Transport Key (TK) used to encrypt
secret data in the record for the application (see section 6.36), processing steps
and processing instructions for the personalization device.  The creation of
personalization device instructions is described in section 2.4.

6

Card Personalization Data Processing

•  data to be logged

The second part of the data for an IC card application is the data to be logged for
that application.  However, the personalization device is not aware of what data
is contained in the data groupings.  Therefore, data that must be logged must be
sent to the personalization device in a manner that indicates that this is data
that must be logged.  The data preparation process for the application must
perform this task and instruct the personalization device.  The data to be logged
may be a duplicate copy of some of the data to be sent to the IC card application.
See section 2.5 for additional information.

•  data to be sent to the IC application

The data to be sent to the IC card application is in the third part of the data for
an IC card application.  This data consists of one or more data groupings with a
Data Grouping Identifier (DGI) and a length field.  See section 2.2 for additional
information on the format and creation of this data.

A complete description of the format for the personalization data for an IC card
application is given in section 2.6.

7

Data Preparation

2  Data Preparation

The data preparation process creates the Personalization Data Instruction (PDI)
data that is used to direct the personalization process and also the application data
that is used to personalize the EMV IC card application. Whatever is produced by
the data preparation process must be transported securely to the personalization
device itself (unless it is created in an HSM attached to the personalization device).
Any secret data created by the data preparation process remotely from the
personalization device must therefore be encrypted before transmission and all data
files generated remotely from the personalization device must be protected by a
Message Authentication Code (MAC) before transmission.

The data preparation process has five steps:

1.  Creating personalization data.
2.  Combining personalization data into data groupings.
3.  Creating personalization instructions.
4.  Creating data to be logged for the application.
5.  Creating the input file to the personalization device.

### 2.1  Creating Personalization Data

The EMV application developer must determine what data is to be placed in the
application at personalization time, and must determine the source of the data.  In
some cases a single data preparation process will create all of the data.  In other
cases, the data will come from multiple sources.  The data falls into three categories:

1.  Issuer Master Keys and Data
2.  Application Keys and Certificates
3.  Application Data

#### 2.1.1 Issuer Master Keys and Data

EMV personalization cannot take place unless the card issuer creates master keys
and other specific data.  The master keys are used in two ways, firstly to support
secure transmission of personalization data and secondly to create application-level
data for personalization of an EMV application. Some of the data may be used to
manage the personalization process and some will be placed on the card during
personalization.

Other processes may also use one or more of the master keys used by the
personalization process.  In this circumstance, a method of importing or exporting
master keys to allow appropriate data sharing between processes will be required.

8

Data Preparation

Prior to the personalization process the KMCID, key version number, KEYDATA and
the corresponding relevant keys, must be placed onto the card. KMCID and key
version number are used to access the issuer personalization master key (KMC) in
order to derive the card unique static keys using diversification data (KEYDATA).

The 6 byte KMCID (e.g. IIN left justified padded with 1111b per nibble) concatenated
with the 4 byte CSN (least significant bytes) form the key diversification data that
must be placed in tag ‘CF’. This same data must be used to form the response to the
INITIALIZE UPDATE command.

Table 1 – Data Content for tag ‘CF’

Data Element

KEYDATA

Description

Key derivation data:
- KMCID (6 bytes)
- CSN (4 bytes)

Length  Format

Binary

#### 2.1.2 EMV Application Keys and Certificates

For EMV applications an issuer RSA key pair must be generated and certified by the
Payment System Certification Authority, for use in SDA and DDA/CDA.

Application level symmetric DES secret keys for transaction certificate generation
etc. must be created during data preparation.  In most cases such keys are derived
from appropriate issuer master keys.

If public key technology (DDA/CDA) is supported in the card, then a card level EMV
application RSA key pair must be generated and certified by the issuer.  A second
application RSA key pair may be required for PIN decipherment.  The issuer
certificate(s) corresponding to the issuer private key used to certify the application
public key(s) must also be stored in the application.

#### 2.1.3 Application Data

Application data will fall into two categories. It may be common across all IC cards
for an issuer (e.g. the identifier of the issuer) or it may be unique to the IC card (e.g.
the PAN of a debit/credit application).

9

Data Preparation

### 2.2  Creation of Data Groupings

After the personalization data for the IC card application has been created, it must
be placed into the correct data grouping.

The design of the data groupings plays a key part of the personalization process.
The application designer will have created default file and record definitions.

In general, a data grouping should be a record for the application.  As all of the data
in a grouping will be sent to the IC card application in a single command, having a
data grouping based on a record will reduce the processing required by the IC card
application.

The following requirements and guidelines shall be used when creating data
groupings:

1.  All data elements to be sent to the IC card during the personalization process

must be placed in a data grouping.

2.  DES keys must be placed in a data grouping that consists of only DES keys.

More than one data grouping of DES keys may be created.

3.  For ease of IC card management, most, if not all, of the content of each data
grouping should be identical to the content of a record for the application.
4.  When assigning identifiers for data groupings, use of a combination of the

SFI and the record number is recommended.

5.  There are benefits from grouping all fixed length data elements together, and

placing all variable length data elements into another data grouping.

6.  It is recommended that the length of data in a data grouping does not exceed

237 bytes.

7.  Application designers do not usually place data elements that are only used
by internal IC card application processing in records.  However, these data
elements must be placed in one or more DGIs.  It is recommended that these
DGIs contain only data elements used exclusively for internal IC card
application processing.

8.  If an application contains information in its FCI (the response to the SELECT
command) that is dependent on the personalization data, one or more data
groupings must be created for the FCI data.

9.  Data grouping identifier (DGI) ‘9F66’ is reserved for sending card production

life cycle (CPLC) data to the IC card (rather than the application) and must
not be used as a DGI by the EMV application.

10. Data grouping identifiers (DGIs) ‘7FF0’ through ‘7FFE’ are reserved for

application-independent personalization processing and must not be used as
a DGI by the EMV application.

11. The number of data groupings should be minimized to improve performance

during the personalization process.

10

Data Preparation

12. If the data grouping is to be encrypted and the data is a DES key or PIN

Block data, no padding is required.  Otherwise all data must be padded. Such
padding is accomplished by appending a ‘80’, followed by 0-7 bytes of ‘00’. The
length of the data part of the data grouping must be a multiple of 8-bytes.

13. The Key Check Value for any DES key will be computed by encrypting 8

bytes of ‘00’ using ECB 3DES with the key concerned.  The Key Check Value
is defined in section 6.15.

14. It is recommended that the data preparation system generate the Reference
PIN Block according to ISO 9564-1 format 1.  The card application must
reformat the PIN Block if necessary.

15. The first two or three bytes of any SFI record will consist of the template tag

‘70’ and the length of the remaining record data.

16. The data within a DGI with a leftmost byte of the identifier in the range of
‘80’ to ‘8F’ is always encrypted. Nevertheless, encrypted data may also be
included in a DGI outside this range.

The DGI must be coded on two bytes in binary format, followed by a length indicator
coded as follows:

o  On 1-byte in binary format if the length of data is from ‘00’ to ‘FE’ (0 to

254 bytes).

o  On 3-byte with the first byte set to ‘FF’ followed by 2 bytes in binary
format from ‘0000’ to ‘FFFE’ (0 to 65 534), e.g. ‘FF01AF’ indicates a
length of 431 bytes.

### 2.3  Completion of Personalization

If specific data needs to be sent to the IC card application at the end of the
personalization process, this can be indicated to the Personalization Device by using
a special Data Grouping Identifier (‘7FFF’) that will be included in the last STORE
DATA command.  The contents of this DGI are shown in Table 2.

Table 2 – Data Content for DGI ‘7FFF’

Data Element
DGI
Length

Description
‘7FFF’
Length of data
Data

Length

1 or 3
var.

Format
Binary
Binary
var.

This DGI can in turn be used as the command body of a final STORE DATA command
issued in the personalization of the EMV application. The DGI ‘7FFF’ is not
mandatory.

Independently of the DGIs (including ‘7FFF’), the personalization device shall set b8
of the P1 parameter in the last STORE DATA command to 1b to indicate the
completion of personalization for the application.

11

Data Preparation

#### 2.3.1 Multiple Transport Key Capability

It is also possible to encrypt secret data per application under different Transport
Keys while the data is being transferred from the data preparation system to the
personalization device.  See Table 8 for an explanation of this process.  The usual
reason for having multiple TKs would be to encrypt PINs under a PEK (PIN
Encryption Key) and encrypt other secret data under a different Transport Key.
This use of multiple TKs allows separation between true KEKs (Key Encryption
Keys), PEKs and DEKs (Data Encryption Keys).

### 2.4  Processing Steps and Personalization Device

Instructions

A processing step (PS) describes what action is to be performed by the
personalization device. For EMV cards the only action to be performed is
personalization based on DGIs within the ICC data field.  The value of the ACT field
(see Table 10) within the PS data element (see Table 7 section 3a.2) for this step
must be set to ’0F’.

The personalization device instructions are special instructions that are created
during the data preparation process and are used by the personalization device
during the personalization process.  The personalization device instructions are not
sent to the card.

The personalization device instructions for personalization are:

Order – The order in which data groupings must be sent to the IC card application
is specified in this instruction.

Version Control – As IC card applications are modified and different versions of
their specifications are created, the required data groupings for the application may
change.  Data groupings that vary by application version, and which may be rejected
by the IC card application without causing the personalization process to terminate
with an error, are specified in this instruction.

Encryption – Data groupings that must be decrypted and re-encrypted by the
personalization device are specified in this instruction.

Random Number – If a random number is required for any processing of this
application, the random number in this field must be used.

Group – Any set of data groupings that must be sent to the IC card application
within one STORE DATA command is specified with this instruction.

Security Level – The expected security level of the secure channel to be established
between the personalization device and the IC card application.

12

Data Preparation

Update CPLC – This is used if the personalization device is required to generate
the DGI ‘9F66’ with the appropriate CPLC data and send it to the card within one
STORE DATA command.

The personalization device instructions for personalization must be placed in a PDI
field within the processing step.

#### 2.4.1 Order that Data must be sent to the IC Card

In general, the data for an IC card application should be organized into data
groupings in a manner that allows the data groupings to be sent to the IC card
application in any order. However, there may be applications where it is not possible
to organize data in this manner. To inform the Personalization Device of these
situations, the ORDER field in the PDI field (see Table 11) must be created.  The
contents of the ORDER field are shown in Table 3. If a DGI is part of a group of
DGIs (See section 2.4.5) then only the first DGI listed for that group should be
included in this ORDER field. Multiple data grouping orders may be created. It is
also possible to indicate to the personalization device the order in which the DGI or
a group of DGIs is to be sent to the IC application.  A DGI can only occur once within
the value fields of all ORDER statements taken together.

If the orders of STORE DATA command are set to ‘00’ for Order #1 and Order #n then
there is no requirement that Order #1 must be sent to the IC card before Order #n.

The DGI entries must be concatenated together without separators.  For example, if
DGIs ‘0101’ and ‘0019’ were the DGIs in Order # 1, they would be coded ‘01010019’.
When a DGI is part of a set of GROUPed DGIs, for example DGI ‘0129’ is part of
GROUP ‘02080129’ and should be sent to the IC application after DGI ‘0101’ then
the Order #n should be ‘01010208’.

Table 3 – Data Content for the Field ORDER

Data Element

Order #1

Order of STORE DATA
command for Order #1

Length

Order of DGIs

Description

‘01’

‘00’ order does not matter
‘01’ must be placed in the first
STORE DATA command
‘02’ must be placed in the second
STORE DATA command
‘nn’ must be placed in the ‘nn’th
STORE DATA command
‘FF’ must be placed in the last
STORE DATA command

Length of Order#1

List of DGIs in Order #1

…

Length  Format

Binary

Binary

Binary

var.

Binary

13

Data Preparation

Data Element

Order #n

Order of STORE DATA
command for Order #n

Length  Format

Binary

Binary

Description

‘nn’

‘00’ order does not matter
‘01’ must be placed in the first
STORE DATA command
‘02’ must be placed in the second
STORE DATA command
‘nn’ must be placed in the ‘nn’th
STORE DATA command
‘FF’ must be placed in the last
STORE DATA command

Length

Order of DGIs

Length of Order #n

List of DGIs in Order #n

Binary

var.

Binary

#### 2.4.2 Support for Migration to New Versions

The data preparation process does not necessarily know the version of the
application it is creating data for.  Given that applications will reject all unknown
DGIs with error responses, migrating application versions will require
synchronization between the data preparation process and the personalization
process.  This is undesirable.  In order to ease migration between new versions, one
approach would be to produce personalization data that is a superset of the
personalization data for all possible application versions.  By itself this does not
completely ease migration problems, it is necessary to inform the personalization
device of such a transition process so that it can detect allowed rejections.  The
version control field (VERCNTL) in the IC Card Application Data (see Table 11) is
the mechanism to signal to the personalization device what are acceptable
rejections.  The contents of the VERCNTL field are shown in Table 4.  If a DGI is
listed in VERCNTL field and the response from the IC card application is ‘6A88’
(considered a rejection of a data grouping), the personalization process must not be
aborted.

Table 4 – Data Contents for the Version Control Field VERCNTL

Description

Data
Element
List of DGIs  List of data grouping identifiers that may be

Length

Format

var.

Binary

rejected without error.

The DGI entries must be concatenated together without separators.  For example, if
DGIs ‘0101’ and ‘0029’ may be rejected without error, they would be coded
‘01010029’.

14

Data Preparation

#### 2.4.3 Encrypted Data Groupings

To inform the personalization device of data groupings that must be encrypted, the
ENC field in the IC Card Application Data (see Table 11) must be created.  All of the
data, not just the secret data, in the data grouping is encrypted.  The DGI and the
length field for the data grouping are not encrypted.  The contents of the ENC field
are shown in Table 5.

The specifications for the encryption process appropriate to a given data grouping for
the IC card application must match the equivalent encryption process, either in the
data preparation process or in a local process associated with the personalization
device.

Normally the encryption process of the card application mirrors that of the data
preparation process. Since the encryption process for the EMV application is in ECB
mode (if the FORMATTK ‘00’ is used), the encryption of the prepared data must also
be done in ECB mode. In this case the personalization device decrypts the DGI in
ECB mode using the Transport Key before re-encrypting it in ECB mode under the
card SKUDEK.

Table 5 – Data Content for the Field ENC

Data
Element
DGI #1

Encryption
type
DGI #n

Encryption
type

Description

Length

Format

The identifier of the first data grouping to be
encrypted
Type of encryption needed ’11’ – to be
encrypted using SKUDEK in ECB mode
The identifier of the nth data grouping to be
encrypted
Type of encryption needed ’11’ – to be
encrypted using SKUDEK in ECB mode

Binary

Binary

Binary

Binary

#### 2.4.4 PIN Block Format and Random Numbers

Between the data preparation system and the personalization system the simple
encryption of secret data is sometimes insufficient for protecting the exchanged data.
If the encrypted data is not sufficiently diverse (e.g. a PIN-block having only PIN-
digits as variations), a random number can be used to XOR the secret data before
encryption. To inform the personalization device that the random number is to be
used for processing of this application, the RANDOM field in the IC Card
Application Data (see Table 7) is the mechanism that must be used.

15

Data Preparation

The use of this random number mechanism must be indicated by the setting of
TYPETK .  In particular the TYPETK in Table 9 takes a value of “TK using RANDOM
field and XOR operation” (b7=1, b6=0) as described in section 6 Table 23.  In this
case the secret data must be XORed with the random number prior to encryption
and after decryption.

If the RANDOM field is shorter than the data to be XORed, the data to be XORed
must be divided into blocks the length of the RANDOM field.  If the final block is
shorter than the RANDOM field, the leftmost bytes of the RANDOM field must be
used to XOR the short block.

The random number to use is contained in the RANDOM field as shown in Table 7.

If ISO 9564-1 format 1 is used to transport the PIN block, the use of the above
random number method to diversify the PIN block during transportation is
unnecessary.  In this case, if the PIN block format stored within the card application
is different from ISO 9564-1 format 1, the IC application must reformat the PIN
block (e.g. to the format defined in the EMV VERIFY command).

#### 2.4.5 Grouping of DGIs

DGIs may be grouped using the GROUP mechanism described below.
Personalization devices must not group DGIs within a single STORE DATA command
without a GROUP field within the Processing Device Instruction specifying the DGIs
to be applied jointly.  Where a STORE DATA command is to process multiple DGIs,
DGIs within a group shall be concatenated in the same order indicated in the
GROUP field.

The DGI entries must be concatenated without separators.  For example, if DGIs
‘0208’ and ‘0029’ were the Grouped DGIs in GROUP # 1, they would be coded
‘02080029’. The Personalization Device must set the STORE DATA command with
DGI ‘0208’ followed by DGI ‘0029’ (including identifier, length and content of each
DGI).

16

Data Preparation

Table 6 – Data Content for the Field GROUP

Data Element
Group #1

Length

List and order of DGIs for Group
#1

Group #n

Length

‘01’

Description  Length  Format
Binary

Length of Group #1

Binary

List of DGIs in Group #1

var.

Binary

…

‘nn’

Length of Order #n

Binary

Binary

List and order of DGIs for Group
#n

List of DGIs in Group #n

var.

Binary

### 2.5  Creation of Personalization Log Data

Issuers may need data from the personalization process to be logged.  However, the
personalization device is not aware of what data is contained in the data groupings.
Therefore, data that must be logged must be sent to the personalization device in a
manner that indicates that this is data that must be logged.  The personalization
device must handle the logging of data that the personalization device is aware of,
such as personalization date.  To inform the personalization device of application
data that must be logged, the LOGDATA field in the IC Card Application Data (see
Table 7) must be created.  The data contained in this field usually duplicates some of
the data in the data groupings to be sent to the IC card application.  This is the
actual data to be logged; it is not a list of DGIs.

One example of the possible contents of LOGDATA would be all of the
personalization data for the application.  In that case, the contents of LOGDATA
and ICCDATA (see Table 7) would be the same.  Another example would be to only
include an identifier of the card/cardholder for the application in LOGDATA.  For a
credit/debit application, this could be just the PAN.

### 2.6  Data Preparation-Personalization Device Interface

Format

This section describes the format for sending EMV card application data to the
personalization device.

The record format allows card management data for personalization as well as
functions other than personalization to be included in the file.  These functions are
referred to in this document as processing steps.  Examples of other types of card
management data are load or install application.

17

Data Preparation

Table 7 provides the details of the format for the EMV card application data.

Sections 1 and 2 of the data format provide the details for the data that is common
to all IC card applications.  Section 3 provides the details of the data for the first IC
card application (the EMV application); there must be as many section 3s as the
value of COUNTAID. They must be presented in the same order as in the list of AIDs
in section 2 of Table 7.

The data for an application has four parts.  These are identified as a, b, c and d in
sections 3 and 4 of Table 7.

The first part (a) is processing data for the personalization device for the IC card
application.  This part of the data is subdivided into parts “a1” and “a2”.

The second part (b) is the data for the IC card application to be logged by the
personalization device.

The third part (c) is the data to be sent to the IC card application.

The fourth part (d) is the MAC related information for the IC card application data.

Table 7 – IC Card Application Data sent to the Personalization Device

Section  Data

Description

Length Format

Element

MIC
(Module
Identifier
Code)

LCCA

An identifier that specifies that this is data for
an IC card application(s).  This field matches
current personalization standards for
identifying the type of data that follows.  The
length and values of this field are established
when the personalization device is configured
and is fixed format and length thereafter.

Length of the IC card application data - includes
all of sections 2 and 3 below.  This is coded as
ASCII-represented decimal digits, padded at the
most significant end by zeros (ASCII “30”).

1 - 7

ASCII

ASCII

18

Data Preparation

Section  Data

Description

Length  Format

Element

VNL

LDATA

LHDR

LCRN

CRN

Version number of this layout - shall be  “02.1”

Length from LHDR to the end of the last
application’s MACINP inclusive

Length of the header data for IC card
applications.  The length of the data from the
byte immediately following this length field up
to and including the AID for application #n

Length of the CRN, this field may be zero
meaning no CRN present

ASCII

Binary

Binary

Binary

Shall be unique per record - see GlobalPlatform
Load and Personalization Interface Specification

var.

Binary

Collator (see GlobalPlatform Load and
Personalization Interface Specification) Status:

‘00’ – Not Applicable
‘01’ – request for collation
‘02’ – request for collation and collation data
‘03’ – collation data only
‘04’ – collation complete

Number of Profile Identifiers IDVC see
GlobalPlatform Load and Personalization
Interface Specification, ‘00’ means no Profile ID
present

Length of IDVC

Identifier(s) of the first card profile (see
GlobalPlatform Systems Profiles Specification)

…

Length of IDVC

Identifier(s) of the nth card profile

STATUSCOLL

NUMBERPID

LIDVC1

IDVC1

LIDVCn

IDVCn

COUNTAID

Number of Application IDs

ASCII

Binary

Binary

var.

Binary

Binary

var.

Binary

Binary

Binary

LAID1

AID1

LAIDN

AIDN

LAPPL

Length of the AID for application #1

Application ID#1 in its correct relative position

var.

Binary

…

Length of the AID for application #n

Binary

Application ID n in its correct relative position

var.

Binary

Length of the data for IC card application #1.
The length of the data from the byte
immediately following this length field to and
including the MAC for application #1

Binary

19

Data Preparation

Section  Data

Description

Element

LPDD1

LAID

AID

LTK

3a.1

Length of the non-script driven personalization
device data for application #1.  The length of the
data from the byte immediately following this
length field up to but not including the field
L PDD2 for application #1

Length of the AID for application #1

AID for application #1

Length of the two TK fields that follow. Set to
‘0D’ if FORMATTK = `00`

FORMATTK

The format of the TK fields that follow.  See
Table 8.

TKDATA

See Table 8.

LPDD2

Length of the second part of the personalization
device data for application #1.  The length of the
data from the byte immediately following this
length field up to but not including the length
field for LOGDATA for application #1

3a.2

LIDOWNER

Length of IDOWNER field

IDOWNER

LPS

PS

The identifier of the owner of the specifications
for this application

Length of processing steps (PS)

Processing steps for application #1.  See Table
10.

Length Format

Binary

Binary

5 to 16  Binary

Binary

Binary

var.

Binary

Binary

Binary

var.

Binary

Binary

var.

Binary

3b

LLOGDATA

Length of LOGDATA  – if there is no data to be
logged, this field must be ‘0000’

Binary

LOGDATA

See section 2.5 for a description of this field.

var.

Binary

LICCDATA

3c

Length of the data for application #1 to be sent
to the IC card. The length of the data from the
byte immediately following this length field to
but not including the length field for MAC data
for application #1

Binary

ICC Data

The data for application #1 to be sent to the IC
card (see Figure 3)

var.

Binary

3d

LMACDATA

Length of the MACkey and MACINP for
application #1. If this field is ‘00’ the data has
not been MACed.  If this field is ‘0C’, a single
length MACkey has been used.  If this field is
‘14’, a double length MACkey has been used

Binary

20

Data Preparation

Section  Data

Description

Length  Format

Element

MACkey

MACINP

Key used to compute the MAC for the data for
application #1.  For FORMATTK = ‘00’ this key is
encrypted under the TK listed in the TKDATA
field.  For all other values of FORMATTK, this
key is encrypted under the TK marked for
MACkey encryption

MAC of the data for application #1.  The
leftmost bytes of the computed MAC are used;
the MAC is computed using the fields starting
with the length of IC card application #1 up to
but not including the key used to compute the
MAC for the data in application #1; the MAC is
computed with encrypted data still encrypted

0 or 16  Binary

0 or 4  Binary

Table 8 – FORMATTK Codes and Associated Data

LTK
‘0D’

FORMATTK
‘00’

‘00’ to ‘FF’

‘01’

Description of TKDATA
The identifier of the Transport Key (TK) used to
encrypt secret data for the application.  This field has
two parts, the first 4 bytes are the Issuer ID (the
issuer BIN/IIN left justified and padded, if necessary,
with 1111b per nibble), the last 8 bytes are the version
identifier of the TK
See Table 9

Table 9 – Layout of TKDATA for FORMATTK ‘01’

Field
For entry #1
IDTK #1

TYPETK #1

CMODE for
TK #1

Description

The identifier of the Transport Key (TK) used
to encrypt secret data for the application.  This
field has two parts, the first 4 bytes are the
Issuer ID (the issuer BIN/IIN left justified and
padded, if necessary, with 1111b per nibble),
the last 8 bytes are the version identifier of the
TK
See
Table 23
Algorithm associated with the TK to encrypt
the secret data.  ‘11’ indicates ECB

Length

Format

Binary

See
Table 23
Binary

21

Data Preparation

Field
Number of
DGIs for TK
#1
DGIs for TK
#1

For entry #n
IDTK #n

TYPETK #n

CMODE for
TK #n
Number of
DGIs for TK
#n
DGIs for TK
#n

Description
The number of DGIs in the following list.

Length

Format
Binary

A list of the DGIs encrypted under this TK.
There are no delimiters in this string.  If a TK
encrypts DGIs ‘9101’ and ‘9104’, this list would
be coded ‘91019104’

…

The identifier of the Transport Key (TK) used
to encrypt secret data for the application.  This
field has two parts, the first 4 bytes are the
Issuer ID (the issuer BIN left justified/IIN and
padded, as necessary, with 1111b per nibble),
the last 8 bytes are the version identifier of the
TK
See
Table 23
Algorithm associated with the TK to encrypt
the secret data.  ‘11’ indicates ECB
The number of DGIs in the following list.

A list of the DGIs encrypted under this TK.
There are no delimiters in this string.  If a TK
encrypts DGIs ‘9101’ and ‘9104’, this list would
be coded ‘91019104’

var.

Binary

Binary

See
Table 23
Binary

Binary

var.

Binary

Table 10 – Layout of Processing Steps Field

Field

LS1

ACTS1

REQS1

TAGS1

Description

Length  Format

Length of the information for processing step #1

Action to be performed in processing step #1. The
action depends on the ICC Data format:

`0F`: DGI in the ICC Data field

Processing step #1 mandatory (‘01’) or optional
(‘00’)  For example if the action is “initialize” and
the application is already initialized, a setting of
mandatory says re-initialize, a setting of optional
says do not re-initialize

TAG of the data within the ICC data field where
the Processing Step #1 must apply.
‘EF’ for personalization data

Binary

Binary

Binary

Binary

22

Field

LPDI

PDI S1

Data Preparation

Description

Length  Format

Length of the Processing Device Instructions

Processing Device Instructions for Processing
Step #1. Currently only defined for the
personalization step. See Table 11.

var.

Binary

Binary

LPOINTER

Length of the POINTER

POINTERS1  RFU

Binary

var.

Binary

LSn

Length of the information for processing step #n

…

ACTSn

REQSn

TAGSn

Action to be performed in processing step #n.
The action depends on the ICC Data format:
`0F`: DGI in the ICC Data field

Processing step #n mandatory (‘01’) or optional
(‘00’). For example if the action is “initialize” and
the application is already initialized, a setting of
mandatory says re-initialize, a setting of optional
means do not re-initialize

Tag of the data within the ICC data field where
the Processing Step #n must apply.
‘EF’ for personalization data

LPDI

Length of the Processing Device Instructions

PDI Sn

Processing Device Instructions for Processing
Step #n. Currently only defined for the
personalization step.   See Table 11.

var.

Binary

Binary

Binary

Binary

Binary

Binary

LPOINTER

Length of the POINTER

POINTERSn  RFU

The ICC Data Field

Binary

var.

Binary

The data in the ICC Data field has been “tagged” to allow it to contain data for other
processing steps and personalization data.  The format is shown in Figure 3.

Figure 3 – Layout of ICC Data Portion of Record (Section 3c of Table 5)

Tag of step
#1 data            Length of
                        step #1 data       Value of
                                                  step #1 data

Tag of step
#2 data            Length of
                        step #2 data       Value of
                                                  step #2 data

Tag of step
#n data            Length of
                        step #n data       Value of
                                                  step #n data

If personalization is step #2 of the processing steps, Figure 4 shows how the value
portion for step #2 is expanded into the data layout for personalization data.
Personalization data will be identified by tag ‘EF’. The length field for this tag is
BER-TLV encoded. The data for this tag is the data groupings for the IC application.

23

Data Preparation

Figure 4 – Formatting of Personalization Data within ICC Data Portion of
Record

Tag of step
#1 dat a

 Length of
 step #1 dat a        Value of
                                                   step #1 dat a

Tag of step
#2 dat a

 Length of
 step #2 dat a       Value of
                                              step #2 dat a

Tag of step
#n data

 Length of
 step #n data        Value of
                                              step #n  data

DGI of data
group #1          Length of
data
 data
 group #1 dat a        Value of
                                                group  #1 data
data

DGI of data
group #2          Length of
data
 data
 group #2 dat a        Value of
                                                group  #2 data
data

DGI of data
group #n         Length of
data
 data
 group #n data        Value of
                                                 group  #n dat a
data

If the data to be sent to the IC card is to be encrypted based on the ENC field (see
section 2.4.3), only the value portion of the data grouping is encrypted.  The DGI and
the length field are not encrypted.

The PDI Field
The data in the personalization device instruction (PDI) field may be part of each
processing step field. It also contains instructions for the processing step.  The
contents of the field for the personalization processing step are shown in Table 11

Table 11 – Personalization Device Instructions for the Personalization
Processing Step

Field
LORDER

ORDER
LVERCNTL

VERCNTL
LENC

ENC
LRANDOM

RANDOM

LGROUP

GROUP
SECLEV

UPDATECPLC

Description
Length of ORDER  – if no order is required for
data groupings, this field is ‘0000’
See section 2.4.1 for a description of this field
Length of VERCNTL  – if there is no version
control required, this field is ‘0000’
See section 2.4.2 for a description of this field
Length of ENC – if there is no data to be
encrypted, this field is ‘0000’
See section 2.4.3 for a description of this field
Length of RANDOM –if there is no random
number, this field is ‘0000’
See section 2.4.4 and Table 23 for a description
of this field
Length of GROUP – if there is no grouped
DGIs, this field is ‘0000’
See section 2.4.5 for a description of this field
Security level for secure messaging. See Table
17 for a description of this field
‘00’ means no update – If other values, see
requirement for specific applications

Length   Format
Binary

var.

var.

var.

Binary
Binary

Binary
Binary

Binary
Binary

var.

Binary

Binary

var.

Binary
Binary

Binary

24

Data Preparation

THIS PAGE LEFT INTENTIONALLY BLANK

25

Personalization Device-ICC Interface

## 3  Personalization Device-ICC Interface

The processing flow of messages across the interface is shown in Figure 5.  The
personalization device activates the IC card (Reset) and the IC card responds with
Answer To Reset (ATR). At this point protocol selection and a warm reset may be
used to allow more efficient communications to speed up personalization.

The SELECT command is used, with the AID retrieved from the input data, to select
the application to be personalized.

The INITIALIZE UPDATE command provides the IC card with a personalization device
random number to be used as part of cryptogram creation.  The IC card responds
with:

•  A card-maintained sequence counter to be used as part of the session key

derivation.

•  A card challenge to be used as part of cryptogram creation.
•  A card cryptogram that the personalization device will use to authenticate the IC

card.

•  An identifier and a version number of the KMC and the derivation data for the

KENC, KDEK and KMAC.

•  The Secure Channel Protocol identifier.

The personalization device authenticates itself to the IC card application via the
EXTERNAL AUTHENTICATE command by providing a host cryptogram for the IC card
application to authenticate.  The level of security to be used in subsequent
commands is also specified in the EXTERNAL AUTHENTICATE command.

The application is personalized using one or more STORE DATA commands.
Personalization is completed with a last STORE DATA command that usually
concludes the personalization process for the application.

If there are more applications to be personalized, then the next AID is retrieved
from the input data and the process described above is repeated with a new SELECT
command.

After personalization is complete for all applications, subject to payment system
rules, the personalization data for the card production life cycle (CPLC) data may be
placed on the IC card.

26

Personalization Device-ICC Interface

### 3.1  Key Management

##### 3.1.1.1  The personalization device and the entity that loads the KENC, the KMAC and
the KDEK to the IC card application prior to personalization, share the KMC.
Personalization device processing must be able to identify the KMC in the
personalization device key storage by an issuer identifier and a version
number.  The identifiers of the KMC for use with a specific IC card will be
retrieved from the IC card itself (see Table 14).

##### 3.1.1.2  The TK must be used without modification.  The KMC must be used to

create card static derived keys which must in turn be used to create session
keys for communicating with the IC card application (see section 5.2).

### 3.2  Processing Flow

##### 3.2.1.1  The personalization device must read an IC Card Application Data record

(see Table 7) for each IC card to be personalized, and reset the IC card.

##### 3.2.1.2  For each IC card application to be personalized, the TK identified in the

input record (IDTK) must be retrieved from the key storage.

##### 3.2.1.3  If present, data grouping ‘7FFF’ must be retrieved from the input record

and must be used as the data to be sent to the IC card application with the
last STORE DATA command.

##### 3.2.1.4  The AID of each application to be personalized must be retrieved from the

data record for the IC card (see Table 7).

##### 3.2.1.5  A series of STORE DATA commands are sent to the IC card application,

followed by a final STORE DATA command.

##### 3.2.1.6  The card, the application and the personalization device must be compatible

with the interface requirements defined in EMV2000 Book 1.

##### 3.2.1.7  The personalization device must use the information contained within the

Answer to Reset (for example negotiable mode) to determine the card
capabilities as a basis for choosing a mode of operation to minimize
personalization time.

Figure 5 summarizes the flow of commands and responses that must occur between
the personalization device and the IC card.

27

Personalization Device-ICC Interface

Figure 5 – Personalization Command Flow

Personalization
Device

  IC
Card

Commands repeated for
each application to be
personalized

Command repeated for
each block of data to be
inserted into card

Reset

ATR

SELECT

FCI

INITIALIZE  UPDATE

Key information and card challenge

EXTERNAL AUTHENTICATE

OK

 STORE DATA

OK

Last STORE DATA

OK

#### 3.2.2 SELECT Command

The SELECT command is used to select each IC card application to be personalized.
Application selection is described in EMV 2000 Book 1.

The SELECT command will be issued once for each IC card application to be
personalized.

##### 3.2.2.1  The SELECT command must be coded according to EMV 2000 Book 1.  There
are no application-dependent status conditions associated with this
command.

##### 3.2.2.2  The AID in the SELECT command is obtained from section 3a.1 of the input

data record for the application (see Table 7).

##### 3.2.2.3  The response to the SELECT command is not used to direct processing by the

personalization device.  The data in the FCI (the response to the SELECT
command) may be added or changed during the personalization process.

28

Personalization Device-ICC Interface

#### 3.2.3 INITIALIZE UPDATE Command

The INITIALIZE UPDATE command is the first command issued to the IC card after
the personalization device selects the application.  INITIALIZE UPDATE is used to
establish the Secure Channel Session to be used during personalization.  The data to
perform mutual authentication is exchanged.  The identifier and version number for
the KMC and the data to be used to derive the KENC, the KMAC and the KDEK for the
application are also returned.

The INITIALIZE UPDATE command will be issued once for each IC card application to
be personalized.

##### 3.2.3.1  The INITIALIZE UPDATE command must be coded as shown in Table 12.

RTERM is generated by the personalization device.  The response to a
successful INITIALIZE UPDATE command is shown in Table 13.  There are no
unique status conditions for INITIALIZE UPDATE.  All status conditions are
defined in ISO/IEC 7816-3.

Table 12 – INITIALIZE UPDATE Command Coding

Field
CLA
INS
P1
P2
Lc
Host
challenge
(RTERM)
Le

Content
‘80’
‘50’
‘00’
‘00’
‘08’
Random number used
in host and card
cryptogram generation
‘00’

Length

Table 13 – Response to INITIALIZE UPDATE command

Field
KEYDATA (See Table 14)
Version number of the master key (KMC)
Identifier for Secure Channel Protocol
(ALGSCP = ‘02’)
Sequence Counter
Card challenge (RCARD)
Card cryptogram
SW1 SW2

Length

29

Personalization Device-ICC Interface

Table 14 – Initial Contents of KEYDATA

Field
Identifier of the KMC (e.g. IIN/BIN left
justified padded with 1111b per nibble)
Chip Serial Number (CSN)

Length

Format
BCD

Binary

##### 3.2.3.2  KEYDATA is a data element available to each IC card application.  Its

initial value should be coded as shown in Table 14.

##### 3.2.3.3  The identifier of the KMC is part of the response data to the INITIALIZE
UPDATE command and it facilitates locating the issuer’s KMC.

##### 3.2.3.4  The first 6 bytes of KEYDATA returned from the INITIALIZE UPDATE

command are used to identify the master key for secure messaging (KMC).
The six least significant bytes of KEYDATA are used as key diversification
data.  The personalization device must use the KMC and KEYDATA to
generate the KENC, the KMAC and the KDEK for this IC card, as defined in
section 4.1.  These keys must have been placed in the IC card prior to the
start of the personalization process.

##### 3.2.3.5  Subsequent processing must use the identifier for Secure Channel Protocol

(ALGSCP) in the response to the INITIALIZE UPDATE command to determine
how to create MACs and when to create session keys.

The session keys must be calculated during processing of the INITIALIZE
UPDATE response using data from the IC card.  The session keys must be
calculated as described in section 5.2.

##### 3.2.3.6  The personalization device must verify the card cryptogram in the response

to the INITIALIZE UPDATE command by generating a duplicate cryptogram
and comparing it to the value returned in the response.  The card
cryptogram is a MAC created as described in section 5.3.1 using key
SKUENC and data that varies by ALGSCP.  The data to be MACed is = RTERM
(8 bytes)|| Sequence Counter (2 bytes) || RCARD (6 bytes). If the card
cryptogram does not verify correctly, personalization processing must be
terminated and a log of the process written, as described in section 3.4.

30

Personalization Device-ICC Interface

#### 3.2.4 EXTERNAL AUTHENTICATE Command

The EXTERNAL AUTHENTICATE command follows the INITIALIZE UPDATE command
and is used to authenticate the personalization device to the IC card application.

The EXTERNAL AUTHENTICATE command will be issued once for each application to
be personalized.

##### 3.2.4.1  The EXTERNAL AUTHENTICATE command must be coded as shown in Table
15.  The host cryptogram is calculated by the personalization device.  The
response to the EXTERNAL AUTHENTICATE commands consists only of SW1
SW2.  Table 16 lists status conditions that may occur, in addition to the
general ones listed in ISO/IEC 7816-3.

Table 15 – EXTERNAL AUTHENTICATE Command Coding

Field
CLA
INS
P1

P2
Lc

Content
‘84’
‘82’
Security Level  - see Table

‘00’
‘10’
Host cryptogram
C-MAC

Length

Table 16 – Status Conditions for EXTERNAL AUTHENTICATE Command

SW1
‘69’
‘63’

SW2
`82`
`00`

Meaning
MAC failed verification
Authentication of host
cryptogram failed

##### 3.2.4.2  The security level is determined by the SECLEV field within the PDI.

##### 3.2.4.3  Table 17 applies to all commands following the EXTERNAL AUTHENTICATE

command.  The security level does not apply to the EXTERNAL
AUTHENTICATE command.

31

Personalization Device-ICC Interface

Table 17 – Security Level (P1)

b8  b7  b6  b5  b4  b3  b2  b1  Description

## 1  MAC

No security

Encryption and MAC

No security – All subsequent commands received by the IC card application
will not include any security, i.e. no C-MAC and no encryption of the entire
command data string by the SKUENC.

MAC – All subsequent commands received by the IC card application must
contain a C-MAC.

Encryption and MAC - All subsequent commands received by the IC card
application will include a C-MAC and the command data field will be
encrypted by the SKUENC.

Note that the encryption specified in the EXTERNAL AUTHENTICATE
command does not impact the security specified by the value of P1 in the
STORE DATA command (see section 3.2.5).  If both the EXTERNAL
AUTHENTICATE command and the STORE DATA command specify encryption,
the data is encrypted twice.

##### 3.2.4.4  The host cryptogram must be created by generating a MAC as described in
section 5.3.1 using SKUENC.  The data to be MACed is = Sequence Counter
(2 bytes)|| RCARD (6 bytes)|| RTERM (8 bytes). The IC card must verify the
host cryptogram by generating a duplicate cryptogram and comparing it to
the value received in the command data field.

##### 3.2.4.5  The C-MAC must be calculated by the personalization device and verified by

the IC card as described in section 5.3.2.

##### 3.2.4.6  If the EXTERNAL AUTHENTICATE command is successful, the sequence

counter shall be incremented by 1 and processing must continue with one or
more STORE DATA commands.

32

Personalization Device-ICC Interface

#### 3.2.5 STORE DATA Command

The STORE DATA command is used to personalize the EMV applications.  There will
be one STORE DATA command for each data grouping in the record from the data
preparation process, although not necessarily one data grouping per single STORE
DATA command – multiple DGIs may be sent in one STORE DATA command, as
directed by a GROUP Personalization Device Instruction.  This version of the STORE
DATA command requires a secure channel to be established.  A security level of ‘00’
may be specified.  The DGIs and data groupings used by the STORE DATA command
are dependent on the data in the input record.  Field ENC in the input record lists
the identifiers of data groupings that must be encrypted.

##### 3.2.5.1  The CLA byte of the STORE DATA command must be consistent with the

security level of secure messaging set in EXTERNAL AUTHENTICATE
command (CLA = ‘80’ if security level = ‘00’, otherwise CLA = ‘84’).

##### 3.2.5.2  The version of the STORE DATA command used to personalize the IC card

applications must be coded as shown in Table 18.  One or more triplets
(DGI, Length, Data body) may be sent.  The response to the STORE DATA
consists usually of SW1 SW2.  Table 20 lists the status conditions that may
occur in addition to those specified in ISO/IEC 7816-3.

Table 18 – STORE DATA Command Coding for application personalization
data

Content
‘80’ or ‘84’
‘E2’
See Table 19
Sequence Number
Length of command data
Identifier of first data to be stored

Field
CLA
INS
P1
P2
Lc
DGI1
Length1  Length of first data grouping
Data1
DGIi
Lengthi
Datai
C-MAC

First data to be stored
Identifier of i’th data to be stored
Length of i’th data grouping
i’th data to be stored
Present if CLA = ‘84’

Length

1 or 3

1 or 3
var.

1 or 3
var.
0 or 8

33

Personalization Device-ICC Interface

Table 19 – Coding of P1 in STORE DATA Command

b8  b7

b6  b5-b1

Meaning

Last STORE DATA command indicator

       Last STORE DATA command

       Not the last STORE DATA command

Encryption indicators:

       All DGIs encrypted under SKUDEK

       No DGI is encrypted1

       Application dependent2

       RFU

xxxxx  RFU3

Table 20 – Status conditions for STORE DATA command

SW1
‘6A’
‘6A’

SW2  Meaning
‘88’
‘80’

Referenced data not found
Unrecognized DGI

##### 3.2.5.3  If the card implements extended APDU command data lengths as in ISO

7816-4 (indicated in the third software function of the card capabilities
of the Answer To Reset historical bytes), then the DGI or grouped DGIs
must be sent to the IC application in one STORE DATA command, as
indicated by the GROUP instruction.

##### 3.2.5.4  If the card does NOT implement extended APDU command data length

and the final length of an intended STORE DATA command data field
(data grouping(s) and possible MAC) would be more that 255 bytes, then
the DGI or grouped DGIs must be sent to the card in multiple STORE
DATA commands as follows:

•  The first APDU contains a STORE DATA command according to

Table 18, truncated at the maximum allowable length (Lc equals
255 bytes including possible MAC).

•  The subsequent APDU contains a STORE DATA command with any
remaining data as command data, possibly again truncated at the
maximum allowable length (Lc less than or equal to 255 bytes
including possible MAC).

1 The IC application may ignore or override this value to protect itself against intrusion.  For example, the
application must reject a clear text DGI if it expects to receive it always encrypted.
2 For example, this bit can be set to indicate that some but not all of the DGI data is encrypted.
3 RFU values are ignored by the IC application.

34

Personalization Device-ICC Interface

##### 3.2.5.5  The application is responsible for managing any DGI data that spans more

than one STORE DATA command.  For the first STORE DATA command, the
application will use the length of the last (or only) DGI, and the actual
length of the DGI data, to determine whether a subsequent STORE DATA
command is expected.  For subsequent STORE DATA commands, the
application concatenates the segments of data until the total length of the
data equals the DGI length in the first STORE DATA command.  Any
inconsistency between the total length of the data segments in the STORE
DATA commands, and the DGI length, shall cause an SW1SW2 of ‘6A80’ to
be returned by the card.

##### 3.2.5.6  The personalization device must set P2 to ‘00’ for the first STORE DATA

command sent to the IC card application. The personalization device must
then increment the value of P2 by 1 for each subsequent STORE DATA
command.

##### 3.2.5.7  If the FORMATTK field in the input record is set to ‘00’ and a DGI is listed in

the ENC field in the input record, the TK identified in the input record
must be used to decrypt the data created by the data preparation process.
After the input data is decrypted as described in section 3.2.5.8, it must be
re-encrypted prior to sending it to the IC card as described in section
3.2.5.12.  Only the data portion of the data grouping is encrypted.  The DGI
and length field are not encrypted.

##### 3.2.5.8  If the FORMATTK field in the input record is set to ‘00’ and the encryption

type for the DGI listed in field ENC is ‘11’, decryption of data by the
personalization device must be done in ECB mode. This mode is illustrated
in section 5.5.1.   Triple DES (as presented in section 5.5.1.3) is used to
decrypt each block.

##### 3.2.5.9  If the FORMATTK field in the input record is set to ‘01’ and a DGI is listed in

the “DGIs for TK” field (as shown in Table 9) in the input record, the TK
identified in the input record must be used to decrypt the data created by
the data preparation process as described in section 3.2.5.10.  If the same
DGI is listed in the ENC field in the input record, after the input data is
decrypted, it must be re-encrypted prior to sending it to the IC card as
described in section 3.2.5.12.  Only the data portion of the data grouping is
encrypted.  The DGI and length field are not encrypted.

##### 3.2.5.10 If the FORMATTK field in the input record is set to ‘01’ and the CMODE
field (as shown in Table 9) is set to ‘11’, decryption of data by the
personalization device must be done in ECB mode. This mode is illustrated
in section 5.5.1.   Triple DES (as presented in section 5.5.1.3) is used to
decrypt each block.

##### 3.2.5.11 If a DGI is listed in the ENC field in the input record, after the input data is

decrypted, it must be re-encrypted prior to sending it to the IC card as
described in section 3.2.5.12.  Only the data portion of the data grouping is
encrypted.  The DGI and length field are not encrypted.

35

Personalization Device-ICC Interface

##### 3.2.5.12 If the encryption type for the DGI listed in field ENC is ‘11’, the

personalization device uses the session key SKUDEK to encrypt the data.
Encryption must be done in ECB mode.  This mode is illustrated in section
5.4.1.  Triple DES (as presented in section 5.4.1.3) is used to encrypt each
block.

##### 3.2.5.13 If all DGIs within STORE DATA command are encrypted the personalization
device must set b7 of P1 to 1, and b6 of P1 to 1.  Based on this setting of P1,
the IC card must use session key SKUDEK to decrypt each individual DGI
data in ECB mode.  This mode is illustrated in section 5.5.1.   Triple DES
(as presented in section 5.5.1.3) is used to decrypt each block.

##### 3.2.5.14 If some DGIs within STORE DATA command are encrypted the

personalization device must set b7 of P1 to 0, and b6 of P1 to 1.  Based on
this setting of P1 the IC application must have the knowledge of which
DGIs are encrypted. The IC card must use session key SKUDEK to decrypt
the each individual encrypted DGI data in ECB mode.  This mode is
illustrated in section 5.5.1.   Triple DES (as presented in section 5.5.1.3) is
used to decrypt each block.

##### 3.2.5.15 If the security level in the EXTERNAL AUTHENTICATE command specified

MACing, the C-MAC must be calculated by the personalization device using
SKUMAC and verified by the IC card as described in section 5.3.2.  The
padding is not sent to the IC card.

##### 3.2.5.16 If the security level in the EXTERNAL AUTHENTICATE command specified
MACing and encryption, the C-MAC must be calculated by the
personalization device using SKUMAC and the command data field must be
encrypted as described in section 5.4.2 using SKUENC. The IC card must
decrypt the command data field as described in section 5.5.2 and verify the
C-MAC as described in section 5.3.2.

##### 3.2.5.17 If the SW1 SW2 that is returned by the IC card is ‘6A88’, the input data

record for the IC card application must be checked for the presence of the
field VERCNTL.  If the Data Grouping Identifier (DGI) that was rejected by
the IC card is listed in field VERCNTL, normal processing must continue
and the C-MAC must be saved to be used as the initial chain vector (ICV)
for the next C-MAC i.e. it is prepended to the next command data body, and
it is this modified command data body that is MACed, using an IV of eight
‘00’ bytes.  If the data grouping DGI is not listed in field VERCNTL,
personalization processing of the IC card application must be ended.  The IC
card must be rejected and an error log entry written as described in section
3.4.

36

Personalization Device-ICC Interface

#### 3.2.6 Last STORE DATA Command

##### 3.2.6.1  Last STORE DATA command is indicated to the IC card application by the

setting of bit 8 of P1 to 1b by the personalization device.

##### 3.2.6.2  Data grouping ‘7FFF’, if present, must be retrieved from the input record

and must be used as the data to be sent to the IC card application with the
last STORE DATA command. The ORDER field within PDI may override this
rule.

##### 3.2.6.3  If the IC card application being personalized uses DGI ‘7FFF’, there may be

additional status conditions that are specific to the application.

### 3.3  Command Responses

All responses to commands, whether successfully processed or not, include two
status bytes, SW1 and SW2. SW1 and SW2 are one byte long each as defined in
ISO/IEC 7816-3.

Beside specific behavior defined for each command in section 3.2 when a
personalization device receives an SW1SW2 code different from ’9000’, ’6A88’, ‘61xx’
or ‘67xx’; it shall abort the personalization process for the application if recovery is
not possible.

### 3.4  Personalization Log Creation

At the end of the personalization process for an IC card application, a log of the
personalization process for that IC card application must be created.  At the end of
the entire process an audit file containing the logs of the personalization processes
for all IC card applications must be created.  The format of the data in the log for
each IC card is shown in Table 21.

37

Personalization Device-ICC Interface

Table 21 – Contents of Personalization Log

Field

Content

SEQNO
DTHR

IDTERM
LKMCID
KMCID
LCRN
CRN
CSN

LAID
AID
VERKEY

SW1 SW2

STATUS
LLOGDATA

Sequence number of card personalized
Date and time of personalization -
YYMMDDHHMMSS
Identifier of the personalization device
Length of KMCID
Identifier of the personalization master key
Length of CRN
CRN
Chip Serial Number (IC Serial Number from
KEYDATA returned by application #1)
Length of the AID of the 1st application
AID of the 1st application personalized
Version Number of the master update key (KMC)
returned in response to INITIALIZE UPDATE for
first application
The status condition returned from the last step
of the personalization process for the first
application.
‘00’ personalization successful
Length of the field LOGDATA for the first
application

Lengt
h

Format

Binary
BCD

var.

var.

Binary
Binary
Binary
Binary
Binary
Binary

Binary
5-16  Binary
Binary

Binary

Binary
Binary

LOGDATA  Data from data preparation to be logged for the

var.

Binary

first application

…

LAID
AID
VERKEY

SW1 SW2

STATUS
LLOGDATA

Length of the AID for the nth application
AID of the nth application personalized
Version Number of the master update key (KMC)
returned in response to INITIALIZE UPDATE for nth
application
The status condition returned from the last step
of the personalization process for the nth
application.
‘00’ personalization successful
Length of the field LOGDATA for the nth
application

Binary
5-16  Binary
Binary

Binary

Binary
Binary

LOGDATA  Data from data preparation to be logged for the

var.

Binary

nth application

##### 3.4.1.1  The personalization log must include the identifier of the personalization

bureau in the header record.

An example of the complete structure of the log file including a header record is
specified in GlobalPlatform Load and Personalization Interface Specification.

38

Personalization Device-ICC Interface

THIS PAGE LEFT INTENTIONALLY BLANK

39

IC Card Personalization Processing

## 4  IC Card Personalization Processing

IC card personalization processing is preceded by a preparation or pre-
personalization process.  This preparation is described here in order to establish the
data that is assumed to be present in the ICC prior to personalization.

### 4.1  Preparation for Personalization (Pre-Personalization)

Prior to personalization the ICC must be enabled/activated, the basic EMV
application loaded, and the file and data structure established.  In addition certain
data must be placed onto the IC card.  In some cases this data applies to the entire
card (e.g. KMCID).  In some cases, this data only applies to a single application (e.g.
the AID).

##### 4.1.1.1  Unless the card is capable of dynamically building files and records and

initializing them to binary zeros, files must have been built with space
allocated for the data described in the specifications for the IC card
application and the space must be initialized to binary zeros.

##### 4.1.1.2  Each application must be selectable by its AID.

##### 4.1.1.3  If the File Control Information (FCI) for the application is not to be
personalized, it must be created prior to personalization.

##### 4.1.1.4  KEYDATA must be set as shown in Table 14.  KEYDATA is composed of

KMCID and Chip Serial Number (CSN). KMCID is the identifier of the
master personalization key to be supplied by the card issuer or the
personalizer.  The length of KMCID is 6 bytes. The CSN is rightmost 4 bytes
of the physical identifier of the card.

##### 4.1.1.5  The version number of the personalization master key (KMC) used to

generate the initial personalization keys (the KENC, the KMAC and the KDEK)
for each application must be on the IC card.

##### 4.1.1.6  A derived key (KENC) must be generated for each IC card and placed into the
application.  This key is used to generate the card cryptogram and to verify
the host cryptogram. This key is also used to decrypt the STORE DATA
command data field in CBC mode if the security level of secure messaging
requires the command data field to be encrypted.

The KENC is a 16 byte (112 bits plus parity) DES key.

The KENC will be derived in the following way: KENC := DES3(KMC)[Six least
significant bytes of the KEYDATA || ’F0’ || ‘01’ ]|| DES3(KMC)[ Six least
significant bytes of the KEYDATA || ‘0F’ || ‘01’].

40

IC Card Personalization Processing

##### 4.1.1.7  A derived key (KMAC) must be generated for each IC card and placed into the

card.  This key is used to verify the C-MAC for the EXTERNAL
AUTHENTICATE command and also to verify the C-MAC for the STORE DATA
command(s) if the security level of secure messaging requires a MAC of the
command data.

The KMAC is a 16 byte (112 bits plus parity) DES key

The KMAC will be derived in the following way: KMAC := DES3(KMC)[ Six
least significant bytes of the KEYDATA  || ’F0’ || ‘02’ ]|| DES3(KMC)[ Six
least significant bytes of the KEYDATA || ‘0F’ || ‘02’].

##### 4.1.1.8  A derived key (KDEK) must be generated for each IC card and placed into the

card.  This key is used to decrypt in ECB mode secret data received in the
STORE DATA command.

The KDEK is a 16 byte (112 bits plus parity) DES key.

The KDEK will be derived in the following way: KDEK := DES3(KMC)[ Six
least significant bytes of the KEYDATA || ’F0’ || ‘03’ ]|| DES3(KMC)[ Six
least significant bytes of the KEYDATA || ‘0F’ || ‘03’].

##### 4.1.1.9  The sequence counter to be returned in the response to the INITIALIZE

UPDATE command must be initialized to ‘0001’.

### 4.2  Personalization Requirements

#### 4.2.1 IC Card Requirements

##### 4.2.1.1  The application to be personalized must be on a card conforming to EMV

2000 Book 1 Part I and must use the Application Selection process specified
in EMV 2000 Book 1 Part II.

#### 4.2.2 Command Support

##### 4.2.2.1  Each IC card application that supports this specification must support the

personalization commands described in section 3.2:
- SELECT
- INITIALIZE UPDATE
- EXTERNAL AUTHENTICATE
- STORE DATA

41

IC Card Personalization Processing

##### 4.2.2.2  Each IC card application must maintain a sequence counter that can be

returned in the response to the INITIALIZE UPDATE command.  This counter
must be incremented by 1 after each successful EXTERNAL AUTHENTICATE
command.

##### 4.2.2.3  If the IC card application does not recognize the DGI in the STORE DATA

command, it must respond with an SW1 SW2 of ‘6A88’.

#### 4.2.3 Secure Messaging

Secure messaging shall be required by all applications for the following
personalization commands:

•  EXTERNAL AUTHENTICATE command (see section 3.2.4)
•  STORE DATA command if indicated by the security level of the EXTERNAL

AUTHENTICATE command (see section 3.2.5)

##### 4.2.3.1  Commands requiring a MAC shall include an 8 byte C-MAC that must be

verified by the IC card prior to accepting the command.  If the C-MAC fails
to verify successfully, the IC card must reject the command with SW1 SW2
= ‘6982’ and the secure channel session is terminated.

##### 4.2.3.2  To verify a C-MAC, the IC card must generate a duplicate C-MAC and

compare it with the C-MAC included in the command data.  The C-MAC
must be calculated as described in section 5.3.2.

##### 4.2.3.3  If the C-MAC is verified, the IC card application must retain the C-MAC

from each command to be concatenated to the beginning of the next APDU
for the computation of the next C-MAC.  The C-MAC must be retained for a
command even if the response to the command is not ‘9000’.

##### 4.2.3.4  The IC card application must be able to decrypt data as specified in section

5.5.

42

IC Card Personalization Processing

THIS PAGE LEFT INTENTIONALLY BLANK

43

Cryptography for Personalization

## 5  Cryptography for Personalization

### 5.1  Key Zones

Two key zones exist in the personalization process.  There is a key zone between the
data preparation processes and the personalization device.  There is also a key zone
between the personalization device and the IC card.  These two key zones are shown
in Figure 6.

Figure 6 –Personalization Key Zones

Data
Prep

Perso
Device

IC
Card

One or more Transport
Keys (TK) to encrypt
secret data grouping
values

Derived personalization keys
by application derived from a
master personalization key
(KMC) shared by the card
supplier and the personalizer

The purpose of having two key zones is to enable the data preparation process to be
independent of the type of IC card, as far as possible.

### 5.2  Session Keys

DES session keys are generated every time a secure channel is initiated. These
session keys may be used for subsequent commands if secure messaging is required.
Up to three session keys may be generated, namely SKUENC, SKUMAC, and SKUDEK.

##### 5.2.1.1  All encryption, decryption and MACing in commands that are sent to the IC
card must be performed using session keys (SKUENC, SKUMAC, and SKUDEK).

##### 5.2.1.2  Session keys must be calculated using the triple DES algorithm presented

in section 5.4.1.3 and the base keys KENC, KMAC, and KDEK to produce
SKUENC, SKUMAC, and SKUDEK respectively.

The session keys must be calculated in CBC mode as specified in section
5.4.2 and the data in Table 22.  Padding is not added prior to encryption.
The 16 bytes of derivation data, when encrypted, will result in a 16-byte
double length key.

44

Cryptography for Personalization

Table 22 – Derivation Data for Session Keys

Session Key
SKUENC

IC Card Key
KENC

SKUMAC

KMAC

SKUDEK

KDEK

Derivation Data
’0182’ || sequence counter ||
‘000000000000000000000000’
’0101’ || sequence counter ||
‘000000000000000000000000’
’0181’ || sequence counter ||
‘000000000000000000000000’

The session keys must be calculated for each IC card application during
processing of the INITIALIZE UPDATE command using a sequence counter
provided by the IC card.  See section 3.2.3 for specifications for the
INITIALIZE UPDATE command.

These session keys are used for all cryptography for personalizing the IC
card application until the completion of the last STORE DATA command.  See
section 3.2.5 for specifications for the last STORE DATA command.

### 5.3  MACs

The personalization process creates MACs for three purposes:

1.  During the IC personalization process (INITIALIZE UPDATE command and

EXTERNAL AUTHENTICATE command) the IC card returns a MAC (the card
cryptogram) and the personalization device sends a MAC (the host
cryptogram) to the IC card.  The IC card and the personalization device
authenticate each other using these cryptograms.

2.  The EXTERNAL AUTHENTICATE command requires a C-MAC to be sent from
the personalization device to the IC card.  Based on the security level set in
the EXTERNAL AUTHENTICATE command, each STORE DATA command may
require a C-MAC. The C-MACs ensure the integrity of the personalization
data and because each C-MAC incorporates the C-MAC from the previous
command (including the C-MAC from the EXTERNAL AUTHENTICATE
command) as the first block to compute the next MAC, they also ensure that
all the personalization data is sent to the IC card and in the correct order.
3.  All data sent from the data preparation process to the personalization device
must be MACed to ensure the integrity of the personalization data file.

The process of creating the MACs listed in 1 above is described in section 5.3.1.

The process of creating the MACs listed in 2 above is described in section 5.3.2.

The process of creating the MACs listed in 3 above is described in section 5.3.3.

45

Cryptography for Personalization

#### 5.3.1 MACs for Personalization Cryptograms

##### 5.3.1.1  Input to the MAC is first padded to the right with ‘80’.  The result is padded
to the right with up to 7 bytes of ‘00’ to make the result 8 bytes long.  This is
defined in ISO/IEC 9797-1, as padding method 2.

5.3.1.2  The full triple DES MAC is as defined in ISO 9797-1 as MAC Algorithm 1

with output transformation 1, without truncation, and with triple DES
taking the place of the block cipher.

##### 5.3.1.3  All 64 bits of the final output block are used as the MAC created for

personalization cryptograms.

##### 5.3.1.4  Verification of a cryptogram must be performed by computing a MAC based

on the same parameters (and key) and then comparing the result with the
cryptogram received.

#### 5.3.2 C-MAC for Secure Messaging

Secure messaging is required for the following personalization command:

•  EXTERNAL AUTHENTICATE (see section 3.2.4)

Based on the security level set in the EXTERNAL AUTHENTICATE command, secure
messaging may also be required for the following personalization command:

•  STORE DATA (see section 3.2.5)

##### 5.3.2.1  Commands using secure messaging must include an 8 byte C-MAC created
by the personalization device and verified by the IC card prior to accepting
the command.  If the command C-MAC fails to verify successfully, the IC
card must reject the command with SW1 SW2 = ‘6982’ and close the secure
channel.

Note: To avoid confusion with the MAC function defined in 5.3.1, C-MAC is
used as the name of the function used to generate a secure message MAC and
as the name of the secure message MAC.

46

Cryptography for Personalization

##### 5.3.2.2  The C-MAC must be calculated as follows:

1.  Concatenate the command header (CLA INS P1 P2 Lc) with the

command data (excluding the C-MAC itself).

The command header must be modified as follows:

•  The value of Lc in the data to compute the C-MAC must reflect the
presence of the C-MAC in the command data, i.e. Lc = Lc + 8.

•  The class byte shall be modified to indicate that this APDU

includes secure messaging. This is achieved by setting bit 3 of the
class byte. For all the commands defined in this specification, the
class byte of commands that contain C-MAC will be `84`.
If both the STORE DATA command and the security level of the
EXTERNAL AUTHENTICATE command specify encryption, the
encryption required by the STORE DATA command will be done
before the C-MAC is computed and the EXTERNAL AUTHENTICATE
encryption will be done after the C-MAC is computed.
The specific rules are:

•

•  Data groupings that are sent to the IC card with a P1 setting in
the STORE DATA command indicate that the data is encrypted
under the SKUDEK  before the C-MAC is computed.
If the security level in the EXTERNAL AUTHENTICATE command
indicates that both encryption and MACing are used, the C-MAC
must be created on the original command data (includes data
encrypted under SKUDEK) then the APDU command data field is
encrypted under SKUENC.

2.  Prepend the C-MAC computed for the previous command and

validated by the card  to the left of the data requiring the MAC. If the
IC card rejects a STORE DATA command with a DGI that is listed in
field VERCNTL (see section 2.4.2), processing must continue.  The
personalization device and the IC card must keep any C-MAC that has
been validated by the IC card to use as the first block of data for a
subsequent C-MAC generation.

3.  Append a byte of ‘80’ to the right of the data selected.
4.

If the resultant data block length is a multiple of 8, no further padding
is required.  Otherwise, append up to 7 bytes of ‘00’ until the length is
a multiple of 8.  Divide the block into 8-byte blocks with the leftmost 8
bytes (binary zeroes or C-MAC from previous command) being block 1.

5.  An Initialization Vector (IV) of all zeros is always used.
6.  C-MAC is computed as defined in section 5.3.2.3, using SKUMAC as the

key.

47

Cryptography for Personalization

##### 5.3.2.3  The process of generating a C-MAC is performed with single DES plus final
triple DES MAC according to ISO 9797-1 as MAC Algorithm 3 with output
transformation 3, without truncation, and with DES taking the place of the
block cipher. This is also known as the “Retail MAC” and is shown in Figure
7.

Both the personalization device and the IC card must create the C-MAC.
The IC card verifies the C-MAC by comparing the C-MAC it creates to the
C-MAC in the command.  Both the personalization device and the IC card
must also save the verified C-MAC to be used as the first block in the next
C-MAC creation or verification.

#### 5.3.3 MAC for integrity of the personalization data file

Integrity and authenticity are required for all data sent from the data preparation
process to the personalizer to ensure the integrity of the personalization data file.

##### 5.3.3.1  For each application the input to the MAC is the data within section 3 of the
Table 7 excluding the field MACINP (LAPPL includes the length for field
MACINP).

##### 5.3.3.2  Input to the MAC is first padded to the right with ‘80’.  The result is padded
to the right with up to 7 bytes of ‘00’ (possibly none) to make the input data
a multiple of 8-byte blocks.

##### 5.3.3.3  The process of generating a MAC using MACkey must be performed in
single DES plus final triple DES MAC according to ISO 9797-1 as MAC
Algorithm 3 with output transformation 3, without truncation, and with
DES taking the place of the block cipher. This is also known as the Retail
MAC and presented in Figure 7 (with no MAC from previous message).

##### 5.3.3.4  The leftmost 32 bits of the final output block are used as the MAC created

during data preparation process.

Both the data preparation system and the personalization system must
create the MAC.  The personalization system must compare the MAC it
creates to the MAC in the field MACINP within the personalization data file
to verify it.

##### 5.3.3.5  Once the input to an application has been verified, subsequent processing

must ensure that the same input is delivered to the application without
alteration or addition.

48

Cryptography for Personalization

Figure 7 – C-MAC and MAC Computation

Procedure: SMAC Compution

Note: In this diagram,
DES indicates single DES encryption,
DES-1 indicates single DES decryption,
SKL is the leftmost bytes of the session key,
SKR is the rightmost bytes of the session key

Start

Data:= MAC of the previous
Message (if exists) ||
Command Header ||
Command Data      ||
`80`

Concatenate `00` to right of
data

No

Data multiple
of 8 bytes?

Initialization Vector (IV)
Initialization Vector (IV)
always = 0
always = 0

Y
e
s

n:=1;
I1:=leftmost 8
bytes of data

I1

O1:= DES(SKL)[I1]

More data?

No

On:= DES-1(SKR)[On]

Y
e
s

n:=n+1;
Dn:= next 8 bytes
of data

SMAC:= DES(SKL)[On]

In:= On-1 XOR Dn

End

On:= DES(SKL)[In]

49

Cryptography for Personalization

### 5.4  Encryption

This section describes the encryption of secret data during personalization.

After personalization, confidential or secret data may be exchanged between a
terminal and an IC card application.  For example, a PIN may be changed between a
terminal and an IC card during an online transaction.  This section does not apply to
encryption of secret data after personalization.  Post personalization encryption is
covered in application specific documents.

#### 5.4.1 Encryption Using ECB mode

##### 5.4.1.1  The data preparation function must encrypt DES and RSA keys and secret
data e.g. PIN Block, with Triple DES in ECB mode using a Transport Key.

##### 5.4.1.2  The personalization device must encrypt keys and secret data with Triple

DES in ECB mode using the session key SKUDEK.

##### 5.4.1.3  Triple DES in ECB mode, as defined in ISO 10116, is used.

#### 5.4.2 Encryption Using CBC Mode

##### 5.4.2.1  If the security level set in EXTERNAL AUTHENTICATE command requires

MAC and encryption, the personalization device must encrypt the APDU
command data field in CBC mode using the session key SKUENC after the
MAC has been computed.

##### 5.4.2.2  Input to the encryption process is first padded to the right with ‘80’. The

result is padded to the right with up to 7 bytes of ‘00’ (possibly none) to
make the input data a multiple of 8-byte blocks.

##### 5.4.2.3  Encryption of data must be done in Triple DES in CBC mode, as defined in
ISO 10116 with an Initial Vector equal to '00 00 00 00 00 00 00 00'.

### 5.5  Decryption

The personalization device must decrypt secret data encrypted by the data
preparation process.  This secret data will then be re-encrypted prior to sending to
the IC card. The IC card should decrypt the secret data prior to storing it for future
use.  This section describes the decryption of secret data during personalization.

50

Cryptography for Personalization

#### 5.5.1 Decryption Using ECB Mode

##### 5.5.1.1  The personalization device must use the TK identified in the input record
for the decryption of secret data (prior to re-encryption under SKUDEK by
the personalization device).

##### 5.5.1.2  The IC card must use SKUDEK for decryption of encrypted data grouping

values.

##### 5.5.1.3  Triple DES in ECB mode, as defined in ISO 10116, is used.

#### 5.5.2 Decryption Using CBC Mode

##### 5.5.2.1  The SKUENC must be used for decryption done by the IC card.

##### 5.5.2.2  Decryption of data must be done with Triple DES in CBC mode, as defined

in ISO 10116 with an Initial Vector equal to '00 00 00 00 00 00 00 00'.

Padding should be removed after decryption by the IC card.  The IC card
determines the length of the padding by searching the decrypted data
stream from the rightmost byte.  The first ‘80’ found is the start of the
padding.

### 5.6  Triple DES Calculations

##### 5.6.1.1  Triple DES uses a compound operation of DES encryption and decryption.
DES and triple DES are defined in ISO/IEC 10116.  Triple DES, as used in
this specification, uses keying option 2 as defined in ISO/IEC 10116.

51

Personalization Data Elements

## 6  Personalization Data Elements

The data elements are presented in alphabetical sequence of abbreviated name.

### 6.1  ACT (Action to be Performed)

Purpose:
Format:
Content:

Identifier for the action to be performed in a processing step.
1 byte binary
A value of ‘0F’ is used for the personalization step.  See the
appropriate platform reference for other values.

### 6.2  AID (Application Identifier)

Reference:
Purpose:

Format:
Content:

ISO/IEC 7816-5
Identifier for the application.  Used during Application Selection as
defined in EMV 2000 Book 1.
5-16 bytes
RID || PIX where the RID is the five-byte global registered identifier
as specified in ISO/IEC 7816–5 and the PIX (0–11 bytes) is at the
discretion of the owner of the RID.

### 6.3  ALGSCP (Algorithm for Secure Channel Protocol)

Purpose:

Format:
Content:

Identifies the Secure Channel Protocol that is implemented on the IC
card
1 byte, binary
 ‘02’ – session keys are generated and MACs are generated and
validated as described in this specification.

### 6.4  C-MAC

A C-MAC is generated by an off-card entity and applied across the full
APDU command being transmitted to the card including the header
and the data field in the command message. It does not include Le.

Purpose:

Format:
Content:

To protect the integrity of a command individually and within an
ordered  sequence of commands sent to the card during a secure
channel session
8 bytes, binary
var.

### 6.5  CMODE (Chaining Mode)

Purpose:
Format:
Content:

Identifies the chaining mode to use to decrypt the related DGI
1 byte, binary
‘11’ – ECB mode as described in section 5.5.1.

52

Personalization Data Elements

### 6.6  CSN (Chip Serial Number)

Purpose:

Format:

To uniquely identify each chip from a specific chip/card
manufacturer.
Binary, variable.

### 6.7  DTHR (Date and Time)

Purpose:
Format:

The date and time in YYMMDDHHMMSS format
BCD, 6 bytes.

### 6.8  ENC (Encryption Personalization Instructions)

Purpose:

Format:

To specify the data groupings that must be encrypted.  See section
2.4.3
Binary, variable.

6.9

IDTK (Identifier of the Transport Key)

Purpose:

Format:
Content:

Identifier of the key used to encrypt secret data sent from the data
preparation process to the personalization device.
Binary, 12 bytes
See Table 7

### 6.10  IDOWNER (Identifier of the Application Specification Owner)

Purpose:
Format:
Content:

Used to identify the owner of the specifications for this application.
Binary, variable
It is recommended that the RID of the owner of the specifications for
the application be used in the coding of this field.

### 6.11  IDTERM (Identifier of the Personalization Device)

Purpose:
Format:

Identifies the device used to personalize an IC card.
Binary, 4 bytes.

### 6.12  KENC (DES Key for Creating Personalization Session Key for

Confidentiality and Authentication Cryptogram)

Purpose:

Format:
Notes:

This DES key is created prior to the start of the personalization
process and is used by the personalization process to create the
session key SKUENC.
Binary, 16 bytes
Must be generated with odd parity.

53

Personalization Data Elements

### 6.13  KDEK (DES Key for Creating Personalization Session Key for Key and

PIN Encryption)

Purpose:

Format:
Notes:

This DES key is created prior to the start of the personalization
process and is used by the personalization process to create the
session key SKUDEK.
Binary, 16 bytes
Must be generated with odd parity.

### 6.14  KMAC (DES Key for Creating Personalization Session Key for MACs)

Purpose:

Format:
Notes:

This DES key is created prior to the start of the personalization
process and is used by the personalization process to create the
session key SKUMAC.
Binary, 16 bytes
Must be generated with odd parity.

### 6.15  Key Check Value

Purpose:

Format:
Contents:

The data is used to prove that a card/processor has access to a
specific DES key value.
Binary, 3 bytes
The three leftmost bytes of the result of encrypting eight bytes of
zeros by the DES key concerned.

### 6.16  KEYDATA (Derivation Data for Initial Update Keys)

Purpose:
Format:
Contents:

The data used to derive the KDEK, KMAC and the KENC from the KMC.
Binary, 10 bytes
See Table 14

### 6.17  KMC (DES Master Key for Personalization Session Keys)

Purpose:

Format:
Notes:

This DES key is used for generating derived keys to generate MACs
and encrypt and decrypt DES keys and secret data during
personalization (KENC, KMAC and KDEK).
Binary, 16 bytes
Must be generated with odd parity.

54

Personalization Data Elements

### 6.18  KMCID (Identifier of the Master Key for Personalization)

Purpose:

Format:

Data required by the personalization device for identification of the
Master Key for personalization.  This field is used to determine
which KMC is to be used to derive the keys for secure messaging.
This data must be placed in the IC card prior to personalization, and
must be retrievable from the KEYDATA returned from the
INITIALIZE UPDATE command prior to the explicit selection of an
application.
This field will normally contain the card issuer BIN/IIN (left justified
padded with 1111b per nibble).  However, if the personalization
device is at a personalization bureau that uses an identifier for card
issuers other than a BIN/IIN, that identifier may be used in this
field.
If a card issuer has multiple card suppliers and uses different KMCs
for each card supplier, this field may contain an identifier of the card
supplier as well as the identifier of the card issuer.
The KMCID is used as input data to derive the card static keys (KENC,
KMAC, KDEK).
The rightmost 2 bytes are used as input data to generate the session
keys (SKUENC, SKUMAC, SKUDEK).
Binary, 6 bytes

### 6.19  L (Length of Data)

Purpose:
Format:
Remarks:

The length of data that follows.
Binary, variable
Length and content depend upon usage

### 6.20  LCCA (Length of IC Card Application Data)

Purpose:
Format:

The length of the data for IC card application(s).
ASCII decimal digits, padded at the most significant end by ASCII
zeros (“30”), 7 bytes

### 6.21  LOGDATA (Data Logging Personalization Instructions)

Purpose:

Format:

To specify the data that must be logged by the personalization
process.  See section 2.5.
Binary, variable.

### 6.22  MACINP (MAC of All Data for an Application)

Purpose:

Format:

A MAC created over all of the data for an IC card application as
described in section 5.3.3.  MACINP is the 4 leftmost bytes of the
created MAC.
Binary, 4 bytes

55

Personalization Data Elements

### 6.23  MACkey (MAC Key)

Purpose:

Format:

The DES key used to create MACINP.  This key should be uniquely
created for the data for each application on each IC card.
Binary, 16 bytes

### 6.24  MIC (Module Identifier Code)

Purpose:

Format:

An identifier that specifies that this is data for IC card application(s).
The length and values of this field are established when the
personalization device is configured.
ASCII, variable, 1 to 7 bytes

### 6.25  ORDER (Data Grouping Order Personalization Instructions)

Purpose:

Format:

To specify the order in which data groupings must be sent to the IC
card.  See section 2.4.1.
Binary, variable.

### 6.26  POINTER (Additional Pointer to Personalization Data or Instructions)

Purpose:

Format:

A pointer to additional data or instructions for the personalization
process.  A separate pointer is available for each processing step.
The usage of this field is outside the scope of this specification.  It is
envisioned that is will be set based on agreements between data
preparation systems and personalization device systems.
Binary, variable

### 6.27  RCARD (Random Number from the IC Card)

Purpose:

Format:

A random number generated by the IC card or the IC card
application.  Used in the creation of the host and card cryptograms.
Binary, 6 bytes

### 6.28  RTERM (Random Number from the Personalization Device)

Purpose:

Format:

A random number generated by the personalization device.  Used in
the creation of the host and card cryptograms.
Binary, 8 bytes

### 6.29  RANDOM (Random Number)

Purpose:

Format:
Content:

Used during encryption and decryption of secret data encrypted with
a TK
Binary, variable – 8 bytes recommended
A random number to be used during personalization processing

56

Personalization Data Elements

### 6.30  REQ (Required or Optional Action)

Purpose:

Format:
Content:

Indicates whether the action to be performed in a processing step is
required or optional.  If a processing step is required, it must be done,
even if it has been done before.  If a processing step is optional, it
must not be re-done if it has been done before.
1 byte binary
‘00’ is optional, ‘01’ is required

### 6.31  SEQNO (Sequence Number)

Purpose:

Format:

The sequence number of a personalized IC card in a run of IC cards
personalized.  The first card has sequence number 1, the second,
number 2, etc.
Binary, 3 bytes

### 6.32  SKUENC (Personalization Session Key for confidentiality and

authentication cryptogram)

Purpose:

Format:
Content:
Remarks:

This DES key is created during the personalization process and is
used to create cryptograms and may be used to encrypt and decrypt
secret data in CBC mode.
Binary, 16 bytes
Derived as described in section 5.2.
Parity convention not required

### 6.33  SKUDEK (Personalization Session Key for Key and PIN Encryption)

Purpose:

Format:
Content:
Remarks:

This DES key is created during the personalization process and is
used to encrypt and decrypt secret data in ECB mode.
Binary, 16 bytes
Derived as described in section 5.2.
Parity convention not required

### 6.34  SKUMAC (Personalization Session Key for MACing)

Purpose:

Format:
Content:
Remarks:

This DES key is created during the personalization process and is
used when secure MACing is required to create C-MACs.
Binary, 16 bytes
Derived as described in section 5.2.
Parity convention not required

57

Personalization Data Elements

### 6.35  TAG (Identifier of Data for a Processing Step)

Purpose:

Format:
Content:

Identifier for the data in ICC Data in the input record to be used in a
processing step.
Binary, variable
A BER TLV encoded tag.  A value of ‘EF’ is used for the
personalization step.  See the appropriate platform reference for
other values.

### 6.36  TK (Transport Key)

Purpose:

Format:
Remarks:

A DES key used to encrypt other key values for transmission
between the data preparation function and the personalization
device.
Binary, 16 bytes
This key is not related to the KDEK and the SKUDEK used to encrypt
secret data sent to an IC card.

### 6.37  TYPETK (Indicator of Use(s) of Transport Key)

Purpose:
Format:
Content:

To identify the uses of a Transport Key
Binary, 1 byte
Provides information on what the TK encrypts and the encryption
algorithm used.  See Table 23.
If a TK is a general purpose TK with an encryption algorithm (b7 and
b6) = 01b, then the TK encrypts secret data as described in section 5.4.
If a TK is indicated by an encryption method (b7 and b6) of 10b, then
the secret data is XORed with the RANDOM number for this
application before encryption (by the data preparation system) and
after decryption (by the personalization system).

Table 23 – Coding of TYPETK

b8

b7

b6

b5

b4

b3

b2

b1  Meaning

  KEK for MACkey encryption
  KEK not used for MACkey encryption
  KEK used for MACkey encryption

Encryption algorithm

  General purpose TK

TK using RANDOM field and XOR
operation
RFU
RFU
RFU

x  RFU for Proprietary Implementations

58

Personalization Data Elements

### 6.38  VERCNTL (Version Control Personalization Instructions)

Purpose:

Format:

To specify the data groupings that may be rejected by the IC card
without error.  See section 2.4.2.
Binary, variable.

### 6.39  VNL (Version Number of Layout)

Purpose:

Format:
Content:

The version number of the layout of the file from the data
preparation process to the personalization device.
Binary or ASCII, 4 bytes
”02.1” (ASCII) is defined for this specification

## Annex A. Common EMV Data Groupings

A.1  Introduction

This Annex defines DGIs for use in the personalization of EMV card applications
that are common between payment systems.  The first group of common DGIs is
linked to the main EMV payment application.  The second group of DGIs is
linked to the Payment System Environment (PSE) application.

A.2  Common DGIs for EMV Payment Applications

The recommended common data groupings for EMV payment applications are
defined below.

Table 1 – Data Grouping Identifiers for Payment Applications

DGI

Data Content
DES keys – Table 2

Function
CAM*
/ Issuer Auth/
Issuer Script

Encrypt  External Access
None
Yes

DES Key Check Values – Table 3
Offline PIN Block - Table 4

Offline PIN

No
Yes

801n**  Duplicate Offline PIN Block -

Offline PIN

Yes

Table 5
PIN Related Data - Table 6

901n**  Duplicate PIN Related Data -

Table 7
ICC Private Key (DDA/PIN
Encipherment)- Table 8
ICC PIN Encipherment Private
Key - Table 9
ICC Modulus (DDA/PIN
Encipherment) - Table 10
ICC Modulus PIN Encipherment
– Table 11
CRT constant DDA/PIN
Encipherment - Table 12
CRT constant DDA/PIN
Encipherment - Table 12
CRT constant DDA/PIN
Encipherment - Table 12
CRT constant DDA/PIN
Encipherment - Table 12

No

PIN Try
Limit/Counter
PIN Try
Limit/Counter
DDA/PIN
Encipher
PIN Encipher  Yes

Yes

No

DDA/PIN
Encipher
PIN Encipher  Yes

Yes

DDA/PIN
Encipher
DDA/PIN
Encipher
DDA/PIN
Encipher
DDA/PIN
Encipher

Yes

None

Yes

None

Yes

None

Yes

None

None
PIN CHANGE/
UNBLOCK
Same as above

GET DATA,
PUT DATA
Same as above

None

None

None

None

60


DGI

Data Content
CRT constant DDA/PIN
Encipherment - Table 12
CRT constant PIN Encipherment
- Table 13
CRT constant PIN Encipherment
- Table 13
CRT constant PIN Encipherment
- Table 13
CRT constant PIN Encipherment
- Table 13
CRT constant PIN Encipherment
- Table 13
SELECT Response Data - Table

GPO Response Data - Table 15

91nn**  Duplicate GPO Response Data -

Table 16

Function
DDA/PIN
Encipher
PIN Encipher  Yes

Encrypt External Access
None
Yes

None

PIN Encipher  Yes

None

PIN Encipher  Yes

None

PIN Encipher  Yes

None

PIN Encipher  Yes

None

-

-

-

No

No

No

SELECT

GET
PROCESSING
OPTIONS
GET
PROCESSING
OPTIONS

NOTE:  * Card Authentication Method

** Indicates store in last record(s) in the file, because it is a duplicate data element

The requirement column titled “Req.”, in the following tables of data elements
for each DGI, lists the requirements for each data element:
M (Mandatory) indicates that the data element must be present.
C (Conditional) indicates that the data element is necessary under certain
conditions.
O (Optional) indicates that the data element is optional

Table 2 – Data Content for DGI ‘8000’

Req.
C

Data Element

Tag
N/A  Unique Derivation Key (UDK)

Message Authentication (MAC) DEA
Key
Data Encipherment DEA Key (ENC)

Encrypt
SKUDEK

Length

Table 3 – Data Content for DGI ‘9000’

Req.
O

Tag
N/A

Data Element
Key Check Values for card keys
UDK, MAC UDK and ENC UDK

Length
3-9

Encrypt
N/A

Table 4 – Data Content for DGI ‘8010’

Req.
C

Tag


Data Element
Reference PIN Block
(see section 2.4.4)

Length

Encrypt
SKUDEK

61


Table 5 – Data Content for DGI ‘801n’

Req.
C

Tag


Data Element
Duplicate Reference PIN Block
(see section 2.4.4)

Table 6 – Data Content for DGI ‘9010’

Length

Encrypt
SKUDEK

Req.
C
C

Tag



Data Element
PIN Try Counter (Tag ‘9F17’)
PIN Try Limit

Length

Encrypt
N/A
N/A

Table 7 – Data Content for DGI ‘901n’

Req.
C

Tag


C



Data Element
Duplicate PIN Try Counter (Tag
‘9F17’)
Duplicate PIN Try Limit

Length

Encrypt
N/A

N/A

To support DDA (and also PIN Encipherment using the same key), personalize
either DGIs ‘8101’ ICC Private Key and ‘8103’ Modulus, or ‘8201’ to ‘8205’ CRT
(Chinese Remainder Theorem) constants.
Additionally, to support a separate key for PIN Encipherment, personalize either
DGIs ‘8102’ and ‘8104’, or ‘8301’ to ‘8305’.

Table 8 – Data Content for DGI ‘8101’

Req.
C

Tag
N/A

Data Element
ICC Private Key (DDA / PIN
Encipherment) Exponent

Table 9 – Data Content for DGI ‘8102’

Req.
C

Tag
N/A

Data Element
ICC Private Key (PIN
Encipherment) Exponent

Table 10 – Data Content for DGI ‘8103’

Req.
C

Tag
N/A

Data Element
ICC Key (DDA / PIN
Encipherment) Modulus

Table 11 – Data Content for DGI ‘8104’

Req.
C

Tag
N/A

Data Element
ICC Key (PIN Encipherment)
Modulus

Length
var.

Encrypt
SKUDEK

Length
var.

Encrypt
SKUDEK

Length
var.

Encrypt
SKUDEK

Length
var.

Encrypt
SKUDEK

62


Table 12 – Data Content for DGI ‘8201’ through ‘8205’

Req.
C

Tag
N/A

Data Element
CRT constant CA

Length
var.

Encrypt
SKUDEK

C

C

C

C

N/A

CRT constant CD1

var.

SKUDEK

N/A

CRT constant CD2

var.

SKUDEK

N/A

CRT constant CP

var.

SKUDEK

N/A

CRT constant CQ

var.

SKUDEK

Table 13 – Data Content for DGI ‘8301’ through ‘8305’

Req.
C

Tag
N/A

Data Element
CRT constant CA

Length
var.

Encrypt
SKUDEK

C

C

C

C

N/A

CRT constant CD1

var.

SKUDEK

N/A

CRT constant CD2

var.

SKUDEK

N/A

CRT constant CP

var.

SKUDEK

N/A

CRT constant CQ

var.

SKUDEK

Table 14 – Data Content for DGI ‘9102’

Req.
M
M
C
C

O
C
O
O

Tag
A5
    50
    87
   9F38

  5F2D
  9F11
  9F12
  BF0C

Data Element
FCI Proprietary Template
      Application Label
      Application Priority Indicator
      Processing Option Data
      Object List (PDOL)
      Language Preference
      Issuer Code Table Index
     Application Preferred Name
     FCI Issuer Discretionary
     Data

Length
var.
1-16

var.

2-8

1-16
var.

Encrypt

N/A
N/A
N/A

N/A
N/A
N/A
N/A

Table 15 – Data Content for DGI ‘9104’

Req.
C

Tag

C

Data Element
Application Interchange Profile
(AIP)
Application File Locator (AFL)

Length

Encrypt
N/A

var.

N/A

63


Table 16 – Data Content for DGI ‘91nn’

Req.
C

Tag

C

Data Element
Duplicate Application Interchange
Profile (AIP)
Duplicate Application File Locator
(AFL)

Length

Encrypt
N/A

var.

N/A

A.3  Common DGIs for EMV PSE

The recommended data groupings for the EMV Payment System Environment (PSE)
application are defined below.

Table 17 - Data Grouping Identifiers for PSE

Data Content
DGI
01nn  Record Data - Table 18

Select PSE Response
Data - Table 19

Function  Encrypt External Access
-
-

READ RECORD
SELECT

No
No

Table 18 - Data Content for DGI ‘01nn’

Req.  Tag
M

Data Element
Record Template

Table 19 - Data Content for DGI ‘9102’

Length
var.

Encrypt
N/A

Req.  Tag
M
M

A5
   88

O
C
O

   5F2D
   9F11
   BF0C

Data Element
FCI Proprietary Template
     SFI of the directory
     elementary file
     Language Preference
     Issuer Code Table Index
     FCI Issuer Discretionary Data

Length  Encrypt

var.

2-8

var.

N/A
N/A

N/A
N/A
N/A

64


THIS PAGE LEFT INTENTIONALLY BLANK

65

## Annex B – Overview of EMV Card Personalization

## Annex B. Overview of EMV Card Personalization

         Data Preparation System

              Personalization Device

                       IC Card

Data to be stored:

Application Provi
Master Keys

KMC TK

Data Groupings

DGI1
DGI2
DGI3
…
DGIn

RFU

If FORMATtk=’00’, TKID is
used.
If FORMATtk=’01’, the
following data and layout
are used:

IDTK
TYPETK
CMODE for TK
Number of DGIs
List of DGIs

‘11’:to be encrypted
using SKUDEK in ECB
mode

FORMATTK

FORMATTK
TKDATA

Creation of

Personalization
Device Instructions:

ORDER

ORDER#1
Len ORDER#1
List of DGIs

VERCNTL

List of DGIs

DGI ID
ENC Type

ENC

RANDOM

GROUP

SECLEV

UPDATECPLC

Creation of Personalization Log Data
LOGDATA

Format of the input record (ICC Data)

DGI   L   V

DGI   L   V

Format of records sent to the Personalization Device

MIC   L   IC Card AP Data

VNL  Data for 1st  AP for 2nd AP…

Data for            Data     Data to be     MAC
Perso Device   for log   sent to card

Data to be stored:

KMC TK

Data to be stored:

Ver. of KMC
KEYDATA
KENC, KDEK, KMAC

Areas for card data storage
Initial sequence counter 0001
KMCID      FCI

Personalization Device Processing:

 IC Card Processing:

RESET

SELECT

ATR

FCI

IINITIALIZE UPDATE

Random number to be used as part of cryptogram

The application is selected in
compliance with EMV

Generation of SKUENC
Generation of card cryptogram

Responses to INITIALIZE UPDATE:
KEYDATA(KMCID, IC serial number), Version number of KMC, ALGSCP(=’02’),
Sequence counter, Rcard, Card cryptogram

KENC, KDEK, KMAC  generation
The subsequent generation of MAC and session
keys depend on ALGSCP.
Authentication of card cryptogram using SKUENC
Generation of host cryptogram

EXTERNAL
AUTHENTICATE

Security Level, Host Cryptogram, SMAC

OK

Authentication of C-MAC
Authentication of host cryptogram
If verification OK update of
sequence counter

Decrypting DGIs specified by ENC with TK
specified by FORMATTK.
Re-encrypting the DGIs by means specified by
ENC using  SKUDEK.

STORE DATA
(command repeated
for each data block)

 P1 (encrypted using SKUDEK/ not encrypted),
Sequence number, DGI, C-MAC

OK

 P1 (last STORE DATA indicator, encrypted using
SKUDEK/ not encrypted), Sequence number, DGI, C-MAC

Last
STORE

OK

Authentication of C-MAC
Storage of decrypted data specified
by ENC

Authentication of C-MAC
Storage of data
