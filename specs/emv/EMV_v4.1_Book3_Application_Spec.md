---
title: "EMV v4.1 Book 3 — Application Specification"
version: "4.1"
date: "2004-06"
publisher: "EMVCo"
topic: "EMV 4.1 application spec: transaction flow, data elements, TLV, card/terminal action analysis"
---

# EMV v4.1 Book 3 — Application Specification


## Part I — General


## 1  Scope

This document, the Integrated Circuit Card Specifications for Payment Systems -
Book 3, Application Specification defines the terminal and integrated circuit card
(ICC) procedures necessary to effect a payment system transaction in an international interchange environment.

The Integrated Circuit Card Specifications for Payment Systems includes the following additional documents, all available on http://www.emvco.com:
•  Book 1 - Application Independent ICC to Terminal Interface Requirements
•  Book 2 - Security and Key Management
•  Book 4 - Cardholder, Attendant, and Acquirer Interface Requirements

### 1.1  Changes in Version 4.1

This release incorporates all relevant Specification Update Bulletins, Application
Notes, amendments, etc. published up to the date of this release.

The Revision Log at the beginning of the Book provides additional detail about changes to this specification.

### 1.2  Structure

Book 3 consists of the following parts:

- **Part I** — General

- **Part II** — Data Elements and Commands

- **Part III** — Debit and Credit Application Specification

- **Part IV** — Annexes

- **Part V** — Common Core Definitions

Part I includes this introduction, as well as data applicable to all Books:
normative references, definitions, abbreviations, notations, data element format convention, and terminology.

Part II describes data elements and files as well as commands for financial transaction.


Part III specifies the debit and credit application functions including:
•  Transaction flow (the sequence of events and the commands issued to the

card)

•  Exception processing
•  Definition of data elements and commands as they apply to the exchange of

information between an ICC and a terminal. In particular,

  -  Structure and referencing of files

  -  The usage of commands between the ICC and the terminal to achieve

application level functions.

The functions described are those necessary to ensure that payment system cards conforming to this specification can perform a set of core functions in terminals conforming to this specification. Application functions unique to individual payment systems and those functions not performed in interchange are not described, but are not precluded.

Part IV includes a complete data elements dictionary, rules for BER-TLV data objects, instructions for coding of specific data elements, and transaction log information. It discusses TVR and TSI bit settings following script processing, and Status Words returned in response to an EXTERNAL AUTHENTICATE command.

Part V defines an optional extension to be used when implementing a card complying to the Common Core Definitions (CCD).

The Book also includes a revision log and an index.

This specification does not address clearing and settlement or any transactions where the ICC is not present.

### 1.3  Underlying Standards

This specification is based on the ISO/IEC 7816 series of standards and should be read in conjunction with those standards. However, if any of the provisions or definitions in this specification differ from those standards, the provisions herein shall take precedence.

### 1.4  Audience

This specification is intended for use by manufacturers of ICCs and terminals, system designers in payment systems, and financial institution staff responsible for implementing financial applications in ICCs.

## 2  Normative References

The following standards contain provisions that are referenced in these specifications. The latest version shall apply unless a publication date is explicitly stated.

FIPS 180-2

ISO 639-1

ISO 3166

ISO 4217

ISO/IEC 7811-1

ISO/IEC 7811-3

Secure Hash Standard

Codes for the representation of names of languages – Part 1: Alpha-2 Code

Note: This standard is updated continuously by ISO.
Additions/changes to ISO 639-1:1988: Codes for the
Representation of Names of Languages are available on:
http://lcweb.loc.gov/standards/iso639-2/codechanges.html

Codes for the representation of names of countries and their subdivisions

Codes for the representation of currencies and funds

Identification cards – Recording technique –
Part 1: Embossing

Identification cards – Recording technique –
Part 3: Location of embossed characters on ID-1 cards

ISO/IEC 7813

Identification cards – Financial transaction cards

ISO/IEC 7816-1

ISO/IEC 7816-2

ISO/IEC 7816-3

Identification cards – Integrated circuit(s) cards with contacts – Part 1: Physical characteristics

Information technology – Identification cards –
Integrated circuit(s) cards with contacts – Part 2:
Dimensions and location of contacts

Information technology – Identification Cards –
Integrated circuit(s) cards with contacts – Part 3:
Electronic signals and transmission protocols

ISO/IEC 7816-4

ISO/IEC 7816-5

ISO/IEC 7816-6

ISO 8583:1987

ISO 8583:1993

ISO/IEC 8825-1

Information technology - Identification cards –
Integrated circuit(s) cards with contacts – Part 4:
Interindustry commands for interchange

Identification cards – Integrated circuit(s) cards with contacts – Part 5: Numbering system and registration procedure for application identifiers

Identification cards – Integrated circuit(s) cards with contacts – Part 6: Interindustry data elements

Bank card originated messages – Interchange message specifications – Content for financial transactions

Financial transaction card originated messages –
Interchange message specifications

Information technology – ASN.1 encoding rules:
Specification of Basic Encoding Rules (BER),
Canonical Encoding Rules (CER) and
Distinguished Encoding Rules (DER)

ISO/IEC 8859

Information processing – 8-bit single-byte coded graphic character sets

ISO 9362

ISO 9564-1

ISO 9564-3

ISO/IEC 9796-2:2002

ISO/IEC 9797-1

Banking – Banking telecommunication messages –
Bank identifier codes

Banking – PIN management and security – Part 1:
Basic principles and requirements for online PIN handling in ATM and POS systems

Banking – PIN management and security – Part 3:
Requirements for offline PIN handling in ATM and POS systems

Information technology – Security techniques –
Digital signature schemes giving message recovery
– Part 2: Integer factorization based mechanisms

Information technology – Security techniques –
Message Authentication Codes - Part 1:
Mechanisms using a block cipher

ISO/IEC 10116

ISO/IEC 10118-3

Information technology – Security techniques –
Modes of operation for an n-bit block cipher

Information technology – Security techniques –
Hash-functions – Part 3: Dedicated hash-functions

ISO/IEC 10373

Identification cards – Test methods

ISO 11568-2:1994

Banking – Key management (retail) – Part 2: Key management techniques for symmetric ciphers

ISO 13491-1

ISO 13616

ISO 16609

Banking – Secure cryptographic devices (retail) –
Part 1: Concepts, requirements and evaluation methods

Banking and related financial services –
International bank account number (IBAN)

Banking – Requirements for message authentication using symmetric techniques

## 3  Definitions

 The following terms are used in one or more books of these specifications.

Accelerated
Revocation

Application

Application
Authentication
Cryptogram

Application
Authorisation
Referral

Application
Cryptogram

A key revocation performed on a date sooner than the published key expiry date.

The application protocol between the card and the terminal and its related set of data.

An Application Cryptogram generated when declining a transaction

An Application Cryptogram generated when requesting an authorisation referral

A cryptogram generated by the card in response to a
GENERATE AC command. See also:
•  Application Authentication Cryptogram
•  Application Authorisation Referral
•  Authorisation Request Cryptogram
•  Transaction Certificate

Authorisation
Request Cryptogram

An Application Cryptogram generated when requesting online authorisation

Authorisation
Response
Cryptogram

Asymmetric
Cryptographic
Technique

A cryptogram generated by the issuer in response to an Authorisation Request Cryptogram.

A cryptographic technique that uses two related transformations, a public transformation (defined by the public key) and a private transformation (defined by the private key). The two transformations have the property that, given the public transformation, it is computationally infeasible to derive the private transformation.

Authentication

The provision of assurance of the claimed identity of an entity or of data origin.

Block

Byte

Card

Certificate

A succession of characters comprising two or three fields defined as prologue field, information field, and epilogue field.

8 bits.

A payment card as defined by a payment system.

The public key and identity of an entity together with some other information, rendered unforgeable by signing with the private key of the certification authority which issued that certificate.

Certification
Authority

Trusted third party that establishes a proof that links a public key and other relevant information to its owner.

Ciphertext

Enciphered information.

Cold Reset

Combined
DDA/Application
Cryptogram
Generation

Command

The reset of the ICC that occurs when the supply voltage (VCC) and other signals to the ICC are raised from the inactive state and the reset (RST) signal is applied.

A form of offline dynamic data authentication.

A message sent by the terminal to the ICC that initiates an action and solicits a response from the
ICC.

Compromise

The breaching of secrecy or security.

Concatenation

Two elements are concatenated by appending the bytes from the second element to the end of the first.
Bytes from each element are represented in the resulting string in the same sequence in which they were presented to the terminal by the ICC, that is, most significant byte first. Within each byte bits are ordered from most significant bit to least significant.
A list of elements or objects may be concatenated by concatenating the first pair to form a new element, using that as the first element to concatenate with the next in the list, and so on.

Contact

A conducting element ensuring galvanic continuity between integrated circuit(s) and external interfacing equipment.

Cryptogram

Result of a cryptographic operation.

Cryptographic
Algorithm

An algorithm that transforms data in order to hide or reveal its information content.

Data Integrity

The property that data has not been altered or destroyed in an unauthorised manner.

Deactivation
Sequence

The deactivation sequence defined in section 6.1.5 of
Book 1.

Decipherment

The reversal of a corresponding encipherment.

Digital Signature

Dynamic Data
Authentication

Embossing

An asymmetric cryptographic transformation of data that allows the recipient of the data to prove the origin and integrity of the data, and protect the sender and the recipient of the data against forgery by third parties, and the sender against forgery by the recipient.

A form of offline dynamic data authentication

Characters raised in relief from the front surface of a card.

Encipherment

The reversible transformation of data by a cryptographic algorithm to produce ciphertext.

Epilogue Field

The final field of a block. It contains the error detection code (EDC) byte(s).

Exclusive-OR

Binary addition with no carry, giving the following values:

0 + 0 = 0
0 + 1 = 1
1 + 0 = 1
1 + 1 = 0

Financial
Transaction

The act between a cardholder and a merchant or acquirer that results in the exchange of goods or services against payment.

Function

Guardtime

Hash Function

A process accomplished by one or more commands and resultant actions that are used to perform all or part of a transaction.

The minimum time between the trailing edge of the parity bit of a character and the leading edge of the start bit of the following character sent in the same direction.

A function that maps strings of bits to fixed-length strings of bits, satisfying the following two properties:

•

•

It is computationally infeasible to find for a given output an input which maps to this output.

It is computationally infeasible to find for a given input a second input that maps to the same output.

Additionally, if the hash function is required to be collision-resistant, it must also satisfy the following property:

•

It is computationally infeasible to find any two distinct inputs that map to the same output.

Hash Result

The string of bits that is the output of a hash function.

Inactive

The supply voltage (VCC) and other signals to the ICC are in the inactive state when they are at a potential of 0.4 V or less with respect to ground (GND).

Integrated Circuit
Module

The sub-assembly embedded into the ICC comprising the IC, the IC carrier, bonding wires, and contacts.

Integrated Circuit(s)   Electronic component(s) designed to perform

processing and/or memory functions.

Integrated Circuit(s)
Card

A card into which one or more integrated circuits are inserted to perform processing and memory functions.

Interface Device

That part of a terminal into which the ICC is inserted, including such mechanical and electrical devices as may be considered part of it.

Issuer Action Code

Any of the following, which reflect the issuer-selected action to be taken upon analysis of the TVR:

Kernel

•
•
•

Issuer Action Code - Default
Issuer Action Code - Denial
Issuer Action Code - Online

The set of functions required to be present on every terminal implementing a specific interpreter. The kernel contains device drivers, interface routines, security and control functions, and the software for translating from the virtual machine language to the language used by the real machine. In other words, the kernel is the implementation of the virtual machine on a specific real machine.

Key

A sequence of symbols that controls the operation of a cryptographic transformation.

Key Expiry Date

The date after which a signature made with a particular key is no longer valid. Issuer certificates signed by the key must expire on or before this date.
Keys may be removed from terminals after this date has passed.

Key Introduction

The process of generating, distributing, and beginning use of a key pair.

Key Life Cycle

All phases of key management, from planning and generation, through revocation, destruction, and archiving.

Key Replacement

The simultaneous revocation of a key and introduction of a key to replaced the revoked one.

Key Revocation

The key management process of withdrawing a key from service and dealing with the legacy of its use.
Key revocation can be as scheduled or accelerated.

Key Revocation Date  The date after which no legitimate cards still in use

should contain certificates signed by this key, and therefore the date after which this key can be deleted from terminals. For a planned revocation the Key
Revocation Date is the same as the key expiry date.

Key Withdrawal

The process of removing a key from service as part of its revocation.

Keypad

Library

Arrangement of numeric, command, and, where required, function and/or alphanumeric keys laid out in a specific manner.

A set of high-level software functions with a published interface, providing general support for terminal programs and/or applications.

Logical Compromise  The compromise of a key through application of improved cryptanalytic techniques, increases in computing power, or combination of the two.

Magnetic Stripe

The stripe containing magnetically encoded information.

Message

A string of bytes sent by the terminal to the card or vice versa, excluding transmission-control characters.

Message
Authentication Code

A symmetric cryptographic transformation of data that protects the sender and the recipient of the data against forgery by third parties.

Nibble

The four most significant or least significant bits of a byte.

Padding

Appending extra bits to either side of a data string.

Path

Concatenation of file identifiers without delimitation.

Payment System
Environment

Physical
Compromise

The set of logical conditions established within the
ICC when a payment system application conforming to this specification has been selected, or when a
Directory Definition File (DDF) used for payment system application purposes has been selected.

The compromise of a key resulting from the fact that it has not been securely guarded, or a hardware security module has been stolen or accessed by unauthorised persons.

PIN Pad

Arrangement of numeric and command keys to be used for personal identification number (PIN) entry.

Plaintext

Unenciphered information.

Planned Revocation  A key revocation performed as scheduled by the

published key expiry date.

Potential
Compromise

Private Key

A condition where cryptanalytic techniques and/or computing power has advanced to the point that compromise of a key of a certain length is feasible or even likely.

That key of an entity’s asymmetric key pair that should only be used by that entity. In the case of a digital signature scheme, the private key defines the signature function.

Prologue Field

The first field of a block. It contains subfields for node address (NAD), protocol control byte (PCB), and length (LEN).

Public Key

Public Key
Certificate

Response

Script

That key of an entity’s asymmetric key pair that can be made public. In the case of a digital signature scheme, the public key defines the verification function.

The public key information of an entity signed by the certification authority and thereby rendered unforgeable.

A message returned by the ICC to the terminal after the processing of a command message received by the
ICC.

A command or a string of commands transmitted by the issuer to the terminal for the purpose of being sent serially to the ICC as commands.

Secret Key

A key used with symmetric cryptographic techniques and usable only by a set of specified entities.

Signal Amplitude

The difference between the high and low voltages of a signal.

Signal
Perturbations

Abnormalities occurring on a signal during normal operation such as undershoot/overshoot, electrical noise, ripple, spikes, crosstalk, etc. Random perturbations introduced from external sources are beyond the scope of this specification.

Socket

An execution vector defined at a particular point in an application and assigned a unique number for reference.

State H

State L

Static Data
Authentication

Symmetric
Cryptographic
Technique

T=0

T=1

Template

Terminal

Terminal Action
Code

Terminate Card
Session

Terminate
Transaction

Voltage high on a signal line. May indicate a logic one or logic zero depending on the logic convention used with the ICC.

Voltage low on a signal line. May indicate a logic one or logic zero depending on the logic convention used with the ICC.

Offline static data authentication

A cryptographic technique that uses the same secret key for both the originator’s and recipient’s transformation. Without knowledge of the secret key, it is computationally infeasible to compute either the originator’s or the recipient’s transformation.

Character-oriented asynchronous half duplex transmission protocol.

Block-oriented asynchronous half duplex transmission protocol.

Value field of a constructed data object, defined to give a logical grouping of data objects.

The device used in conjunction with the ICC at the point of transaction to perform a financial transaction.
The terminal incorporates the interface device and may also include other components and interfaces such as host communications.

Any of the following, which reflect the acquirer-selected action to be taken upon analysis of the TVR:
•  Terminal Action Code - Default
•  Terminal Action Code - Denial
•  Terminal Action Code - Online

End the card session by deactivating the IFD contacts according to section 6.1.5 of Book 1, and displaying a message indicating that the ICC cannot be used to complete the transaction

Stop the current application and deactivate the card.

Transaction

An action taken by a terminal at the user’s request.
For a POS terminal, a transaction might be payment for goods, etc. A transaction selects among one or more applications as part of its processing flow.

Transaction
Certificate

An Application Cryptogram generated when accepting a transaction

Virtual Machine

A theoretical microprocessor architecture that forms the basis for writing application programs in a specific interpreter software implementation.

Warm Reset

The reset that occurs when the reset (RST) signal is applied to the ICC while the clock (CLK) and supply voltage (VCC) lines are maintained in their active state.

## 4  Abbreviations, Notations, Conventions, and Terminology

#### 4.1  Abbreviations


µA

µm

µs

a

AAC

AAR

AC

ACK

ADF

AEF

AFL

AID

AIP

an

ans

  Microampere

  Micrometre

  Microsecond

  Alphabetic (see section 4.3, Data Element Format Convention)

  Application Authentication Cryptogram

  Application Authorisation Referral

  Application Cryptogram

  Acknowledgment

  Application Definition File

  Application Elementary File

  Application File Locator

  Application Identifier

  Application Interchange Profile

  Alphanumeric (see section 4.3)

  Alphanumeric Special (see section 4.3)

APDU

  Application Protocol Data Unit

API

ARC

  Application Program Interface

  Authorisation Response Code

ARPC

  Authorisation Response Cryptogram

ARQC

  Authorisation Request Cryptogram

ASI

  Application Selection Indicator

### 4.1  Abbreviations

ASN

ATC

  Abstract Syntax Notation

  Application Transaction Counter

ATM

  Automated Teller Machine

ATR

AUC

b

BCD

BER

BIC

BGT

BWI

  Answer to Reset

  Application Usage Control

  Binary (see section 4.3)

  Binary Coded Decimal

  Basic Encoding Rules (defined in ISO/IEC 8825-1)

  Bank Identifier Code

  Block Guardtime

  Block Waiting Time Integer

BWT

  Block Waiting Time

C

  Celsius or Centigrade

CAD

  Card Accepting Device

C-APDU

  Command APDU

CBC

CCD

CCI

CDA

  Cipher Block Chaining

---
**Common Core Definitions**

  Common Core Identifier

  Combined DDA/Application Cryptogram Generation

CDOL

  Card Risk Management Data Object List

CID

CIN

CLA

CLK

cn

CPU

CSU

  Cryptogram Information Data

Input Capacitance

  Class Byte of the Command Message

  Clock

  Compressed Numeric (see section 4.3)

  Central Processing Unit

  Card Status Update

C-TPDU

  Command TPDU


CV

CVM

CVR

  Cryptogram Version

  Cardholder Verification Method

  Card Verification Results

CV Rule

  Cardholder Verification Rule

CWI

CWT

D

DAD

DC

DDA

DDF

  Character Waiting Time Integer

  Character Waiting Time

  Bit Rate Adjustment Factor

  Destination Node Address

  Direct Current

  Dynamic Data Authentication

  Directory Definition File

DDOL

  Dynamic Data Authentication Data Object List

DES

DF

DIR

DOL

ECB

EDC

EF

EN

etu

f

FC

FCI

FIPS

GND

GP

Hex

  Data Encryption Standard

  Dedicated File

  Directory

  Data Object List

  Electronic Code Book

  Error Detection Code

  Elementary File

  European Norm

  Elementary Time Unit

Frequency

Format Code

File Control Information

Federal Information Processing Standard

  Ground

  Grandparent key for session key generation

  Hexadecimal


HHMMSS

  Hours, Minutes, Seconds

I/O

IAC

IAD

IBAN

I-block

IC

ICC

ICC

IEC

IFD

IFS

IFSC

IFSD

IFSI

IIN

IK

INF

INS

IOH

IOL

ISO

IV

KM

KS

L

l.s.

Input/Output

Issuer Action Code (Denial, Default, Online)

Issuer Application Data

International Bank Account Number

Information Block

Integrated Circuit

Integrated Circuit(s) Card

  Current drawn from VCC

International Electrotechnical Commission

Interface Device

Information Field Size

Information Field Size for the ICC

Information Field Size for the Terminal

Information Field Size Integer

Issuer Identification Number

Intermediate Key for session key generation

Information Field

Instruction Byte of Command Message

  High Level Output Current

Low Level Output Current

International Organization for Standardization

Initial Vector for session key generation

  Master Key

Session Key

Length

Least Significant


Lc

  Exact Length of Data Sent by the TAL in a Case 3 or 4

Command

LCOL

Lower Consecutive Offline Limit

LDD

Le

LEN

Licc

Lr

LRC

M

mΩ

MΩ

m.s.

m/s

mA

MAC

max.

MF

MHz

min.

MK

mm

Length of the ICC Dynamic Data

  Maximum Length of Data Expected by the TAL in Response to

a Case 2 or 4 Command

Length

  Exact Length of Data Available or Remaining in the ICC (as
Determined by the ICC) to be Returned in Response to the
Case 2 or 4 Command Received by the ICC

Length of Response Data Field

Longitudinal Redundancy Check

  Mandatory

  Milliohm

  Megohm

  Most Significant

  Meters per Second

  Milliampere

  Message Authentication Code

  Maximum

  Master File

  Megahertz

  Minimum

ICC Master Key for session key generation

  Millimetre

MMDD

  Month, Day

MMYY

  Month, Year

N

n

  Newton

  Numeric (see section 4.3)


NAD

NAK

nAs

NCA

NF

NI

NIC

NPE

ns

O

O/S

P

P1

P2

P3

PAN

PC

PCA

PCB

  Node Address

  Negative Acknowledgment

  Nanoampere-second

Length of the Certification Authority Public Key Modulus

  Norme Française

Length of the Issuer Public Key Modulus

Length of the ICC Public Key Modulus

Length of the ICC PIN Encipherment Public Key Modulus

  Nanosecond

  Optional

  Operating System

Parent key for session key generation

Parameter 1

Parameter 2

Parameter 3

Primary Account Number

Personal Computer

  Certification Authority Public Key

Protocol Control Byte

PDOL

Processing Options Data Object List

pF

PI

PIC

PIN

PIX

POS

pos.

PSE

Picofarad

Issuer Public Key

ICC Public Key

Personal Identification Number

Proprietary Application Identifier Extension

Point of Service

Position

Payment System Environment


PTS

Protocol Type Selection

R-APDU

  Response APDU

R-block

  Receive Ready Block

RFU

RID

RSA

RST

SAD

  Reserved for Future Use

  Registered Application Provider Identifier

  Rivest, Shamir, Adleman Algorithm

  Reset

Source Node Address

S-block

Supervisory Block

SCA

SDA

SFI

  Certification Authority Private Key

Static Data Authentication

Short File Identifier

SHA-1

Secure Hash Algorithm 1

SI

SIC

SK

SW1

SW2

TAC

TAL

TC

TCK

Issuer Private Key

ICC Private Key

Session Key for session key generation

Status Byte One

Status Byte Two

Terminal Action Code(s) (Default, Denial, Online)

Terminal Application Layer

Transaction Certificate

  Check Character

TDOL

Transaction Certificate Data Object List

tF

TLV

Fall Time Between 90% and 10% of Signal Amplitude

Tag Length Value

TPDU

Transport Protocol Data Unit

  Rise Time Between 10% and 90% of Signal Amplitude

Initial Character

tR

TS


TSI

TTL

TVR

Transaction Status Information

Terminal Transport Layer

Terminal Verification Results

UCOL

  Upper Consecutive Offline Limit

UL

V

var.

VCC

VCC

VIH

VIL

VOH

VOL

VPP

VPP

WI

WTX

WWT

  Underwriters Laboratories Incorporated

  Volt

  Variable (see section 4.3)

  Voltage Measured on VCC Contact

Supply Voltage

  High Level Input Voltage

Low Level Input Voltage

  High Level Output Voltage

Low Level Output Voltage

Programming Voltage

  Voltage Measured on VPP contact

  Waiting Time Integer

  Waiting Time Extension

  Work Waiting Time

YYMM

  Year, Month

YYMMDD

  Year, Month, Day


#### 4.2  Notations


'0' to '9' and 'A' to 'F'  16 hexadecimal characters

xx

A := B

A = B

A ≡ B mod n

A mod n

A / n

Any value

A is assigned the value of B

Value of A is equal to the value of B

Integers A and B are congruent modulo the integer n, that is, there exists an integer d such that

(A – B) = dn

The reduction of the integer A modulo the integer n, that is, the unique integer r, 0 ≤ r < n, for which there exists an integer d such that

A = dn + r

The integer division of A by n, that is, the unique integer d for which there exists an integer r, 0 ≤ r < n, such that

A = dn + r

b-ary representation
(x0, x1, . . . , xn-1) of
X

For a positive integer b, the representation of a nonnegative integer X in the base b:

X = x0bn-1 + x1bn-2 + . . . + xn-2b + xn-1

for the unique integers x0, x1, …, x(n-1) and n satisfying n > 0 and 0 ≤ xi < b for i=0 to n-1

Y := ALG(K)[X]

Encipherment of a data block X with a block cipher as specified in Annex A1 of Book 2, using a secret key K

X = ALG-1(K)[Y]

Decipherment of a data block Y with a block cipher as specified in Annex A1 of Book 2, using a secret key K

Y := Sign (SK)[X]

The signing of a data block X with an asymmetric reversible algorithm as specified in Annex A2 of Book 2, using the private key SK

### 4.2  Notations

X = Recover(PK)[Y]

The recovery of the data block X with an asymmetric reversible algorithm as specified in Annex A2 of Book 2, using the public key PK

C := (A || B)

The concatenation of an n-bit number A and an m-bit number B, which is defined as C = 2m A + B.

Leftmost

Rightmost

Applies to a sequence of bits, bytes, or digits and used interchangeably with the term “most significant”. If
C = (A || B) as above, then A is the leftmost n bits of C.

Applies to a sequence of bits, bytes, or digits and used interchangeably with the term “least significant”. If
C = (A || B) as above, then B is the rightmost m bits of C.

H := Hash[MSG]

Hashing of a message MSG of arbitrary length using a
160-bit hash function

X ⊕ Y

The symbol '⊕' denotes bit-wise exclusive-OR and is defined as follows:
X ⊕ Y

The bit-wise exclusive-OR of the data blocks
X and Y. If one data block is shorter than the other, then it is first padded to the left with sufficient binary zeros to make it the same length as the other.


#### 4.3  Data Element Format Conventions


The EMV specifications use the following data element formats:

a

an

ans

Alphabetic data elements contain a single character per byte.  The permitted characters are alphabetic only (a to z and A to Z, upper and lower case).

Alphanumeric data elements contain a single character per byte. The permitted characters are alphabetic (a to z and A to Z, upper and lower case) and numeric (0 to 9).

Alphanumeric Special data elements contain a single character per byte.
The permitted characters and their coding are shown in the Common
Character Set table in Annex B of Book 4.

There is one exception: The permitted characters for Application
Preferred Name are the non-control characters defined in the
ISO/IEC 8859 part designated in the Issuer Code Table Index associated with the Application Preferred Name.

b

These data elements consist of either unsigned binary numbers or bit combinations that are defined elsewhere in the specification.

Binary example: The Application Transaction Counter (ATC) is defined as “b” with a length of two bytes. An ATC value of 19 is stored as Hex
'00 13'.

Bit combination example: Processing Options Data Object List (PDOL)
is defined as “b” with the format shown in section 5.4.

cn

Compressed numeric data elements consist of two numeric digits
(having values in the range Hex '0'–'9') per byte. These data elements are left justified and padded with trailing hexadecimal 'F's.

Example: The Application Primary Account Number (PAN) is defined as
“cn” with a length of up to ten bytes. A value of 1234567890123 may be stored in the Application PAN as Hex '12 34 56 78 90 12 3F FF' with a length of 8.

n

Numeric data elements consist of two numeric digits (having values in the range Hex '0' – '9') per byte. These digits are right justified and padded with leading hexadecimal zeroes. Other specifications sometimes refer to this data format as Binary Coded Decimal (“BCD”) or unsigned packed.

Example: Amount, Authorised (Numeric) is defined as “n 12” with a length of six bytes. A value of 12345 is stored in Amount, Authorised
(Numeric) as Hex '00 00 00 01 23 45'.

### 4.3  Data Element Format Conventions

var.

Variable data elements are variable length and may contain any bit combination. Additional information on the formats of specific variable data elements is available elsewhere.

### 4.4  Terminology

#### 4.4  Terminology


proprietary

Not defined in this specification and/or outside the scope of this specification

shall

should

Denotes a mandatory requirement

Denotes a recommendation


## Part II — Data Elements and Commands


## 5  Data Elements and Files

An application in the Integrated Circuit Card (ICC) includes a set of items of information. These items of information may be accessible to the terminal after a successful application selection (see section 12 of Book 1).

An item of information is called a data element. A data element is the smallest piece of information that may be identified by a name, a description of logical content, a format, and a coding.

#### 5.1  Data Elements Associated with Financial Transaction Interchange


The data elements dictionary defined in Annex A includes those data elements that may be used for financial transaction interchange. Data elements not specified in Annex A are outside the scope of these specifications.

Any additional data element transmitted in the response to the SELECT command (for example, O/S Manufacturer proprietary data) is placed in the field
“FCI Issuer Discretionary Data” (tag 'BF0C').

### 5.2  Data Objects

#### 5.2  Data Objects


A data object consists of a tag, a length, and a value. A tag uniquely identifies a data object within the environment of an application. The length is the length of the value field of the data object. The value field of a data object may consist of either a single data element or one or more data objects. When a data object encapsulates a single data element, it is called a primitive data object. When a data object encapsulates one or more data objects, it is called a constructed data object. Specific tags are assigned to the constructed data objects with a specific meaning in the environment of an application according to this specification. The value field of such constructed data objects is a context-specific template. Rules for the coding of context-specific data objects and templates are given in Annex B.

Upon receipt, the terminal shall parse all the data elements following the rules described in Annex B. The retrieved value fields of the data elements shall be stored in the terminal buffer for possible later use in the application.

The terminal shall be capable of correctly interpreting Tag Length Value (TLV)
data objects with a length field coded '00' as defined in ISO/IEC 7816. This situation can occur when a data element is personalised on a card without an actual value field. A data element with length '00' shall be treated as not present.
The data element length indicated in Annex A reflects the length of the data elements when actually present on the card.

Annex A describes the mapping of data elements onto data objects and the mapping of data objects into templates when applicable.

Records are templates containing one or more primitive and/or constructed data objects.

The mapping of data objects into records is left to the discretion of the issuer. The manner in which data elements are to be used is described in Part III.

Annex B defines the tags that are reserved by this specification for EMVCo, the payment systems, and issuers. All ICC applications conforming to this specification shall comply with this coding and allocation scheme in accordance with ISO/IEC 7816-6.

##### 5.2.1  Classes of Data Objects


Identification and coding of different classes of data objects are defined in Annex
B. The tag definitions specified in that annex are according to ISO/IEC 8825 and the ISO/IEC 7816 series and apply to applications conforming to this specification.

5.3 Files

#### 5.3  Files


The data objects contained in data files accessible from the ICC are stored in records. The file structure and referencing method depend on the purpose of the file. The following sections describe structures and referencing methods. The layout of the data files accessible from the ICC is left to the discretion of the issuer except for the directory files described in the following section.

##### 5.3.1  Application Elementary Files


An Application Elementary File (AEF) in the range 1-10, contains one or more primitive Basic Encoding Rules - TLV (BER-TLV) data objects grouped into constructed BER-TLV data objects (records) according to Annex B. After selecting the application, an AEF in the range 1-10 is referred to only by its SFI as described in section 5.3.2.2.

A data file referred to in this specification consists of a sequence of records addressed by record number. The data files referred to by SFIs in the range 1-10 contain only data not interpreted by the card, that is, data that is not used by the card in its internal processes. This file structure is defined as linear. It can be either linear fixed or linear variable according to ISO/IEC 7816-4. The choice is left to the issuer and does not affect the reading of the file according to this specification.

##### 5.3.2  File Referencing


A file may be referred to by a name or a SFI depending on its type.

###### 5.3.2.1  Referencing by Name


Any Application Definition File (ADF) or Directory Definition File (DDF) in the card is referenced by its Dedicated File (DF) name. A DF name for an ADF corresponds to the Application Identifier (AID) or contains the AID as the beginning of the DF name. Each DF name shall be unique within a given card.


###### 5.3.2.2  Referencing by SFI


SFIs are used for the selection of AEFs. Any AEF within a given application is referenced by a SFI coded on 5 bits in the range 1 to 30. The coding of the SFI is described in every command that uses it.

Table 1 describes the assignment of SFIs for an EMV application:

Value

Meaning

1-10

Governed by this specification

11-20

Payment system-specific

21-30

Issuer-specific

Table 1:  Structure of SFI

A SFI shall be unique within an application. The coding of SFIs within the range
1 to 10 is used to address AEFs governed by this specification.

#### 5.4  Rules for Using a Data Object List (DOL)


In several instances, the terminal is asked to build a flexible list of data elements to be passed to the card under the card’s direction. To minimise processing within the ICC, such a list is not TLV encoded but is a single constructed field built by concatenating several data elements together. Since the elements of the constructed field are not TLV encoded, it is imperative that the ICC knows the format of this field when the data is received. This is achieved by including a
Data Object List (DOL) in the ICC, specifying the format of the data to be included in the constructed field. DOLs currently used in this specification include:

•

•

•

•

the Processing Options Data Object List (PDOL) used with the GET
PROCESSING OPTIONS command

the Card Risk Management Data Object Lists (CDOL1 and CDOL2) used with the GENERATE APPLICATION CRYPTOGRAM (AC) command

the Transaction Certificate Data Object List (TDOL) used to generate a TC
Hash Value

the Dynamic Data Authentication Data Object List (DDOL) used with the
INTERNAL AUTHENTICATE command

This section describes the rules for constructing a field using a DOL supplied by the card.


A DOL is a concatenated list of entries, with each entry representing a single data element to be included in the constructed field. The format of each entry is a one- or two-byte tag identifying the desired data object, followed by a one-byte length which represents the number of bytes the field shall occupy in the command data. Only tags representing primitive data objects constructed according to Annex B shall be used in DOLs.

The terminal shall complete the following steps to build the constructed field:

1.  Read the DOL from the ICC.

2.  Concatenate all data elements listed in the DOL. The following rules apply to

this concatenation:

a.  If the tag of any data object identified in the DOL is unknown to the terminal or represents a constructed data object, the terminal shall provide a data element with the length specified and a value of all hexadecimal zeroes.

b.  If a data object is in the list and is meaningful to the terminal but

represents optional static data that is absent from the ICC, the portion of the command field representing the data object shall be filled with hexadecimal zeroes.

c.  If the length specified in the DOL entry is less than the length of the actual data object, the leftmost bytes of the data element shall be truncated if the data object has numeric (n 1) format, or the rightmost bytes of the data shall be truncated for any other format.

d.  If the length specified in the DOL entry is greater than the length of the

actual data, the actual data shall be padded:

  -  with leading hexadecimal zeroes if the data has numeric format

  -  with trailing hexadecimal ‘FF’s if the data has compressed numeric

(cn 1) format

  -  with trailing hexadecimal zeroes for any other format (an or ans 1)

e.  If a data object is in the list and is meaningful to the terminal but

represents data that is not applicable to the current transaction, the portion of the command field representing the data object shall be filled with hexadecimal zeroes.

The completed list of data elements shall be concatenated in the sequence in which the corresponding data objects appear in the DOL.

1 See section 4.3 Data Element Format Convention.

### 5.4  Rules for Using a Data Object List (DOL)

## 6  Commands for Financial Transaction

#### 6.1  Command APDU Format


The command Application Protocol Data Unit (APDU) consists of a mandatory header of four bytes followed by a conditional body of variable length, as shown in
Figure 1:

CLA

INS

P1

P2

Lc

Data

Le

←  Mandatory Header 2  →  ←           Conditional Body            →

Figure 1:  Command APDU Structure

The number of data bytes sent in the command APDU (C-APDU) is denoted by
Lc (length of command data field).

The maximum number of data bytes expected in the response APDU is denoted by length of expected data (Le). When Le is present and contains the value zero, the maximum number of available data bytes (up to 256) is expected. When required in a command message, Le shall always be set to '00'.

2 CLA = Class Byte of the Command Message

INS = Instruction Byte of Command Message

P1 = Parameter 1

P2 = Parameter 2

### 6.2  Response APDU Format

#### 6.2  Response APDU Format


The response APDU format consists of a conditional body of variable length followed by a mandatory trailer of two bytes, as shown in Figure 2:

Data

SW1

SW2

←          Body          →

←  Trailer  →

Figure 2:  Response APDU Structure

The data field of a response APDU is an object structured as defined in Annex B.
The detailed coding of the objects is provided with the commands described in subsequent sub-clauses.

#### 6.3  Coding Conventions


This section defines the coding of the header and the body of the messages
(command and response).

##### 6.3.1  Coding of the Class Byte


The most significant nibble of the class byte indicates the type of command as shown in Table 2:

Hex

'0'

'8'

Meaning

Inter-industry command

Proprietary to this specification

Any other value  Outside the scope of this specification

Table 2:  Most Significant Nibble of the Class Byte

A command proprietary to this specification is introduced by the most significant nibble of the class byte set to 8; in other words, the structure of the command and response messages is according to ISO/IEC 7816-4, and the coding of the messages is defined within the context of these specifications.

The least significant nibble of the class byte indicates secure messaging and logical channel mechanisms, according to ISO/IEC 7816-4.

### 6.3  Coding Conventions

##### 6.3.2  Coding of the Instruction Byte


The INS byte of a command is structured according to Book 1 section 9.4.1.
Table 3 indicates the coding of INS and its relationship to CLA:

CLA

INS

Meaning

'8x'

'1E'  APPLICATION BLOCK

'8x'

'18'  APPLICATION UNBLOCK

'8x'

'16'  CARD BLOCK

'0x'

'82'  EXTERNAL AUTHENTICATE

'8x'

'AE'  GENERATE APPLICATION CRYPTOGRAM

'0x'

'84'  GET CHALLENGE

'8x'

'CA'  GET DATA

'8x'

'A8'  GET PROCESSING OPTIONS

'0x'

'88'

INTERNAL AUTHENTICATE

'8x'

'24'  PERSONAL IDENTIFICATION NUMBER (PIN)

CHANGE/UNBLOCK

'0x'

'B2'  READ RECORD

'0x'

'A4'  SELECT

'0x'

'20'  VERIFY

'8x'

'Dx'  RFU for the payment systems

'8x'

'Ex'  RFU for the payment systems

'9x'

'xx'  RFU for manufacturers for proprietary INS coding

'Ex'

'xx'  RFU for issuers for proprietary INS coding

Table 3:  Coding of the Instruction Byte

Note:  Additional INS codes may be assigned in the future by EMVCo using class '8x'. It is strongly recommended that application providers not define proprietary commands in class '8x' when they are to be used in the context of these specifications, so that collision is avoided.

##### 6.3.3  Coding of Parameter Bytes


The parameter bytes P1 P2 may have any value. If not used, a parameter byte has the value '00'.


##### 6.3.4  Coding of Data Field Bytes


When present, a command APDU message data field consists of a string of data elements.

When present, a response APDU message data field consists of a data object or a string of data objects encapsulated in a template according to Annex B.

##### 6.3.5  Coding of the Status Bytes


The status bytes SW1 SW2 are returned by the transport layer to the application layer in any response message and denote the processing state of the command.
The coding of the status words is structured as illustrated in Figure 3:

SW1 SW2

Process Completed

Process Aborted

Normal

Warning

Execution

Checking

'61xx'
'9000'

'62xx'

'63xx'

'64xx'

'65xx'

'67xx' to
'6Fxx'

Figure 3:  Structural Scheme of Status Bytes


SW1  SW2

Meaning

Normal processing

'90'

'00'  Process completed (any other value for SW2 is RFU)

Warning processing

'62'

'63'

'63'

'69'

'69'

'69'

'6A'

'6A'

'6A'

'6A'

'83'  State of non-volatile memory unchanged; selected file invalidated

'00'  State of non-volatile memory changed; authentication failed

'Cx'  State of non-volatile memory changed; counter provided by 'x'

(from 0-15)

Checking errors

'83'  Command not allowed; authentication method blocked

'84'  Command not allowed; referenced data invalidated

'85'  Command not allowed; conditions of use not satisfied

'81'  Wrong parameter(s) P1 P2; function not supported

'82'  Wrong parameter(s) P1 P2; file not found

'83'  Wrong parameter(s) P1 P2; record not found

'88'  Referenced data (data objects) not found

Table 4:  Coding of Status Bytes SW1 SW2

The following values of SW1 SW2 are described in Part II of Book 1 as they apply to the Transport Protocol Data Unit (TPDU) and are not returned to the APDU:

•

•

'61xx': SW2 indicates the number of response bytes still available.

'6Cxx': Wrong length Le, SW2 indicates the exact length.

SW1 = '6x' or '90' denotes a normal, warning, or error condition coded according to ISO/IEC 7816-4.

Other values of SW1 returned by the ICC are not supported by Book 1, Part II.


Table 5 shows the coding of the SW1 SW2 status bytes which this specification
requires to be returned in response to specific conditions. The card may generate status bytes not listed in this table for error and warning conditions not specified in Part III.

/

K
C
O
L
B
N
U
E
G
N
A
H
C
N
P

I

I

M
A
R
G
O
T
P
Y
R
C
N
O
T
A
C
I
L
P
P
A
E
T
A
R
E
N
E
G

I

E
T
A
C
T
N
E
H
T
U
A
L
A
N
R
E
T
X
E

X

E
G
N
E
L
L
A
H
C
T
E
G

A
T
A
D
T
E
G

K
C
O
L
B
N
U
N
O
T
A
C
I
L
P
P
A

I

K
C
O
L
B
N
O
T
A
C
I
L
P
P
A

I

K
C
O
L
B
D
R
A
C

I

I

S
N
O
T
P
O
G
N
S
S
E
C
O
R
P
T
E
G

I

E
T
A
C
T
N
E
H
T
U
A
L
A
N
R
E
T
N

I

X

X

X

X

X

SW1  SW2

'62'

'83'

'63'

'00'

'63'

'Cx'

'69'

'83'

'69'

'84'

'69'

'85'

'6A'

'81'

'6A'

'82'

'6A'

'83'

'6A'

'88'

D
R
O
C
E
R
D
A
E
R

X

I

Y
F
R
E
V

X

X

X

T
C
E
L
E
S

X

X

X

Table 5:  Allocation of Status Bytes

The following convention is used in the table:

X  =  Allowed response code, for which a dedicated action shall be taken or which has a special meaning for an EMV compliant application. The meaning of the action is explained in section 10.

### 6.4  Logical Channels

When using transmission protocol T=1, for all commands having Le = '00', the successful execution of the command is indicated by SW1 SW2 = '90 00' or '61 La'.
However, for readability, both response codes are referenced throughout the text as '90 00' only.

If during transaction processing as described in Part III, the card returns a value for SW1 SW2 other than those specified in Table 5, and no other action is indicated elsewhere in these specifications, the transaction shall be terminated.
For example, if the application reads records in a file that contains four records and, in response to the READ RECORD command for record 5, the card returns
SW1 SW2 = '6400' instead of SW1 SW2 = '6A83', then the transaction would be terminated.

If during the processing of the GET DATA command, defined in section 6.5.7, the card returns an error condition, the terminal shall proceed as indicated in section 10.6.3 (for terminal velocity checking) or in section 6.3.4.1 of Book 4 (for cardholder verification processing).

If during the processing of an issuer script command, as defined in section 10.10, the card returns a warning condition (SW1 SW2 = '62XX' or '63xx'), the terminal shall continue with the next command from the Issuer Script (if any).

For the EXTERNAL AUTHENTICATE command, SW1 SW2 = '6300' means
‘Authentication Failed’.

##### 6.3.6  Coding of RFU Data


The coding of data (bits and bytes) indicated as RFU and marked as 'x' in the tables of the specifications shall be set to zero unless otherwise stated.

To allow for migration and support of new functionality, the ICC and the terminal shall not verify the data indicated as RFU.

#### 6.4  Logical Channels


A logical channel establishes and maintains the link between an application in the terminal and an application in the card.

A card may support more than one logical channel but only the basic logical channel is supported by this specification. This limits to one the number of concurrent applications according to this specification.


#### 6.5  Commands


This section describes the following APDU command-response pairs:
•  APPLICATION BLOCK (post-issuance command)
•  APPLICATION UNBLOCK (post-issuance command)
•  CARD BLOCK (post-issuance command)
•  EXTERNAL AUTHENTICATE
•  GENERATE APPLICATION CRYPTOGRAM
•  GET CHALLENGE
•  GET DATA
•  GET PROCESSING OPTIONS
•
INTERNAL AUTHENTICATE
•  PIN CHANGE/UNBLOCK (post-issuance command)
•  READ RECORD
•  VERIFY

The post-issuance commands shall only be sent using script processing (see section 10.10) and secure messaging as specified in Book 2.


##### 6.5.1  APPLICATION BLOCK Command-Response APDUs


###### 6.5.1.1  Definition and Scope


The APPLICATION BLOCK command is a post-issuance command that invalidates the currently selected application.

Following the successful completion of an APPLICATION BLOCK command:
•  An invalidated application shall return the status bytes SW1 SW2 = '6283'

(‘Selected file invalidated’) in response to a SELECT command.

•  An invalidated application shall return only an Application Authentication
Cryptogram (AAC) as AC in response to a GENERATE AC command.

###### 6.5.1.2  Command Message


The APPLICATION BLOCK command message is coded as shown in Table 6:

Code

CLA

Value

'8C' or '84'; coding according to the secure messaging specified in Book 2

INS

'1E'

P1

P2

Lc

'00'; all other values are RFU

'00'; all other values are RFU

Number of data bytes

Data  Message Authentication Code (MAC) data

component; coding according to the secure messaging specified in Book 2

Le

Not present

Table 6:  APPLICATION BLOCK Command Message

###### 6.5.1.3  Data Field Sent in the Command Message


The data field of the command message contains the MAC data component coded according to the secure messaging format specified in Book 2.

###### 6.5.1.4  Data Field Returned in the Response Message


No data field is returned in the response message.


###### 6.5.1.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command, whether the application was already invalidated or not.

##### 6.5.2  APPLICATION UNBLOCK Command-Response APDUs


###### 6.5.2.1  Definition and Scope


The APPLICATION UNBLOCK command is a post-issuance command that rehabilitates the currently selected application.

Following the successful completion of an APPLICATION UNBLOCK command, the restrictions imposed by the APPLICATION BLOCK command are removed.

###### 6.5.2.2  Command Message


The APPLICATION UNBLOCK command message is coded as shown in Table 7.

Code

CLA

Value

'8C' or '84'; coding according to the secure messaging specified in Book 2

INS

'18'

P1

P2

Lc

'00'; all other values are RFU

'00'; all other values are RFU

Number of data bytes

Data  MAC data component; coding according to the secure

messaging specified in Book 2

Le

Not present

Table 7:  APPLICATION UNBLOCK Command Message

###### 6.5.2.3  Data Field Sent in the Command Message


The data field of the command message contains the MAC data component coded according to the secure messaging format specified in Book 2.

###### 6.5.2.4  Data Field Returned in the Response Message


No data field is returned in the response message.

###### 6.5.2.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command, whether the application was previously invalidated or not.


##### 6.5.3  CARD BLOCK Command-Response APDUs


###### 6.5.3.1  Definition and Scope


The CARD BLOCK command is a post-issuance command that permanently disables all applications in the ICC.

The CARD BLOCK command shall disable all applications in the ICC, including applications that may be selected implicitly.

Following the successful completion of a CARD BLOCK command, all subsequent
SELECT commands shall return the status bytes SW1 SW2 = '6A81' (‘Function not supported’) and perform no other action.

###### 6.5.3.2  Command Message


The CARD BLOCK command message is coded as shown in Table 8.

Code

CLA

Value

'8C' or '84'; coding according to the secure messaging specified in Book 2

INS

'16'

P1

P2

Lc

'00'; all other values are RFU

'00'; all other values are RFU

Number of data bytes

Data  MAC data component; coding according to the secure

messaging specified in Book 2

Le

Not present

Table 8:  CARD BLOCK Command Message

###### 6.5.3.3  Data Field Sent in the Command Message


The data field of the command message contains the MAC data component coded according to the secure messaging format specified in Book 2.

###### 6.5.3.4  Data Field Returned in the Response Message


No data field is returned in the response message.


###### 6.5.3.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command, whether the card was already blocked or not.

##### 6.5.4  EXTERNAL AUTHENTICATE Command-Response APDUs


###### 6.5.4.1  Definition and Scope


The EXTERNAL AUTHENTICATE command asks the application in the ICC to verify a cryptogram.

The ICC returns the processing state of the command.

###### 6.5.4.2  Command Message


The EXTERNAL AUTHENTICATE command message is coded as shown in
Table 9:

Value

Code

CLA

INS

P1

P2

Lc

'00'

'82'

'00'

'00'

8-16

Data

Issuer Authentication Data

Le

Not present

Table 9:  EXTERNAL AUTHENTICATE Command Message

The reference of the algorithm (P1) of the EXTERNAL AUTHENTICATE command is coded '00', which means that no information is given. The reference of the algorithm either is known before issuing the command or is provided in the data field.

###### 6.5.4.3  Data Field Sent in the Command Message


The data field of the command message contains the value field of tag '91' coded as follows:
•  mandatory first 8 bytes containing the cryptogram
•  optional additional 1-8 bytes are proprietary

###### 6.5.4.4  Data Field Returned in the Response Message


No data field is returned in the response message.


###### 6.5.4.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command.

'6300' indicates ‘Issuer authentication failed’.

For further information, see Annex F.

##### 6.5.5  GENERATE APPLICATION CRYPTOGRAM Command-Response APDUs


###### 6.5.5.1  Definition and Scope


The GENERATE AC command sends transaction-related data to the ICC, which computes and returns a cryptogram. This cryptogram shall either be an
Application Cryptogram (AC) as specified in this specification or a proprietary cryptogram. In both cases, the cryptogram shall be of a type specified in Table 10
(for more details, see section 9).

This command is also used when performing the Combined DDA/Application
Cryptogram Generation (CDA) function as described in Book 2 section 6.

Type

Abbreviation

Meaning

Application Authentication
Cryptogram

AAC

Transaction declined

Application Authorisation Referral

AAR

Authorisation Request Cryptogram

ARQC

Referral requested by the card

Online authorisation requested

Transaction Certificate

TC

Transaction approved

Table 10:  GENERATE AC Cryptogram Types

The cryptogram returned by the ICC may differ from that requested in the command message according to an internal process in the ICC (as described in section 9).


###### 6.5.5.2  Command Message


The GENERATE AC command message is coded as shown in Table 11:

Code

CLA

'80'

INS

'AE'

Value

P1

P2

Lc

Reference control parameter (see Table 12)

'00'

Var.

Data  Transaction-related data

Le

'00'

Table 11:  GENERATE AC Command Message

The reference control parameter of the GENERATE AC command is coded as shown in Table 12:

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

AAC

TC

ARQC

RFU

RFU

CDA signature not requested

CDA signature requested

x

x

x

x  RFU

Table 12:  GENERATE AC Reference Control Parameter

###### 6.5.5.3  Data Field Sent in the Command Message


The content of the data field of the command message is coded according to the rules for the data object list as defined in section 5.4.


###### 6.5.5.4  Data Field Returned in the Response Message


The data field of the response message consists of a BER-TLV coded data object.
The coding of the data object shall be according to one of the following two formats.
•  Format 1:  The data object returned in the response message is a primitive

data object with tag equal to '80'. The value field consists of the concatenation without delimiters (tag and length) of the value fields of the data objects specified in Table 13:

Value

Presence

Cryptogram Information Data (CID)

Application Transaction Counter (ATC)

Application Cryptogram (AC)

Issuer Application Data (IAD)

M

M

M

O

Table 13:  Format 1 GENERATE AC Response Message Data Field

•  Format 2:  The data object returned in the response message is a constructed
data object with tag equal to '77'. The value field may contain several BER-
TLV coded objects, but shall always include the Cryptogram Information
Data, the Application Transaction Counter, and the cryptogram computed by the ICC (either an AC or a proprietary cryptogram). The utilisation and interpretation of proprietary data objects which may be included in this response message are outside the scope of these specifications.

Format 2 shall be used if the response is being returned in a signature as specified for the CDA function described in section 6.6 of Book 2. The required data elements for the response are shown in the appropriate tables in that section.


For both formats, the Cryptogram Information Data returned by the
GENERATE AC response message is coded as shown in Table 14:

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

AAC

TC

ARQC

AAR

x

x

Payment System-specific cryptogram

  No advice required

Advice required

x

x

x

x  Reason/advice/referral code

x

No information given

Service not allowed

PIN Try Limit exceeded

Issuer authentication failed

Other values RFU

Table 14:  Coding of Cryptogram Information Data

###### 6.5.5.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command.


##### 6.5.6  GET CHALLENGE Command-Response APDUs


###### 6.5.6.1  Definition and Scope


The GET CHALLENGE command is used to obtain an unpredictable number from the ICC for use in a security-related procedure.

The challenge shall be valid only for the next issued command.

###### 6.5.6.2  Command Message


The GET CHALLENGE command message is coded as shown in Table 15:

Value

Code

CLA

'00'

INS

P1

P2

Lc

'84'

'00'

'00'

Not present

Data  Not present

Le

'00'

Table 15:  GET CHALLENGE Command Message

###### 6.5.6.3  Data Field Sent in the Command Message


No data field is returned in the response message.

###### 6.5.6.4  Data Field Returned in the Response Message


The data field of the response message contains an 8-byte unpredictable number generated by the ICC.

###### 6.5.6.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command.


##### 6.5.7  GET DATA Command-Response APDUs


###### 6.5.7.1  Definition and Scope


The GET DATA command is used to retrieve a primitive data object not encapsulated in a record within the current application.

The usage of the GET DATA command in this specification is limited to the retrieval of the following primitive data objects that are defined in Annex A and interpreted by the application in the ICC:
•  ATC (tag '9F36')
•  Last Online ATC Register (tag '9F13')
•  PIN Try Counter (tag '9F17')
•  Log Format (tag '9F4F')

###### 6.5.7.2  Command Message


The GET DATA command message is coded as shown in Table 16:

Code

CLA

'80'

INS

'CA'

Value

P1 P2

'9F36', '9F13', '9F17', or '9F4F'

Lc

Not present

Data

Not present

Le

'00'

Table 16:  GET DATA Command Message

###### 6.5.7.3  Data Field Sent in the Command Message


No data field is returned in the response message.

###### 6.5.7.4  Data Field Returned in the Response Message


The data field of the response message contains the primitive data object referred to in P1 P2 of the command message (in other words, including its tag and its length).


###### 6.5.7.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command.

##### 6.5.8  GET PROCESSING OPTIONS Command-Response APDUs


###### 6.5.8.1  Definition and Scope


The GET PROCESSING OPTIONS command initiates the transaction within the
ICC.

The ICC returns the Application Interchange Profile (AIP) and the Application
File Locator (AFL).

###### 6.5.8.2  Command Message


The GET PROCESSING OPTIONS command message is coded as shown in
Table 17:

Code

Value

CLA

'80'

INS

'A8'

P1

P2

Lc

'00'; all other values are RFU

'00'; all other values are RFU

var.

Data  Processing Options Data Object List

(PDOL) related data

Le

'00'

Table 17:  GET PROCESSING OPTIONS Command Message

###### 6.5.8.3  Data Field Sent in the Command Message


The data field of the command message is a data object coded according to the
PDOL provided by the ICC, as defined in section 5.4, and is introduced by the tag
'83'. When the data object list is not provided by the ICC, the terminal sets the length field of the template to zero. Otherwise, the length field of the template is the total length of the value fields of the data objects transmitted to the ICC.


###### 6.5.8.4  Data Field Returned in the Response Message


The data field of the response message consists of a BER-TLV coded data object.
The coding of the data object shall be according to one of the following two formats.
•  Format 1:  The data object returned in the response message is a primitive

data object with tag equal to '80'. The value field consists of the concatenation without delimiters (tag and length) of the value fields of the AIP and the AFL.
The coding of the data object returned in the response message is shown in
Figure 4:

'80'  Length  Application Interchange

Profile

Application File
Locator

Figure 4:  Format 1 GET PROCESSING OPTIONS Response Message Data Field

•  Format 2:  The data object returned in the response message is a constructed
data object with tag equal to '77'. The value field may contain several BER-
TLV coded objects, but shall always include the AIP and the AFL. The utilisation and interpretation of proprietary data objects which may be included in this response message are outside the scope of these specifications.

The AIP specifies the application functions that are supported by the application in the ICC and is coded according to Part III.

The AFL consists of the list, without delimiters, of files and related records for the currently selected application that shall be read according to section 10.2.

###### 6.5.8.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command.


##### 6.5.9  INTERNAL AUTHENTICATE Command-Response APDUs


###### 6.5.9.1  Definition and Scope


The INTERNAL AUTHENTICATE command initiates the computation of the
Signed Dynamic Application Data by the card using:

•

•

the challenge data sent from the terminal and

ICC data and

•  a relevant private key stored in the card.

The ICC returns the Signed Dynamic Application Data to the terminal.

###### 6.5.9.2  Command Message


The INTERNAL AUTHENTICATE command message is coded as shown in
Table 18:

Code

CLA

'00'

Value

INS

P1

P2

Lc

'88'

'00'

'00'

Length of authentication-related data

Data  Authentication-related data

Le

'00'

Table 18:  INTERNAL AUTHENTICATE Command Message

The reference of the algorithm (P1) of the INTERNAL AUTHENTICATE command is coded '00', which means that no information is given. The reference of the algorithm either is known before issuing the command or is provided in the data field.

###### 6.5.9.3  Data Field Sent in the Command Message


The data field of the command message contains the authentication-related data proprietary to an application. It is coded according to the DDOL as defined in
Book 2.


###### 6.5.9.4  Data Field Returned in the Response Message


The data field of the response message consists of a BER-TLV coded data object.
The coding of the data object shall be according to one of the following two formats.
•  Format 1:  The data object returned in the response message is a primitive
data object with tag equal to '80'. The value field consists of the value field of the Signed Dynamic Application Data as specified in Book 2.

•  Format 2:  The data object returned in the response message is a constructed
data object with tag equal to '77'. The value field may contain several BER-
TLV coded objects, but shall always include the Signed Dynamic Application
Data as specified in Book 2. The utilisation and interpretation of proprietary data objects which may be included in this response message are outside the scope of these specifications.

Note: To ensure that the INTERNAL AUTHENTICATE response data length is within the 256 byte limit, the length of the Signed Dynamic Application Data plus the length of the TLV encoded optional data (if present) shall remain within the limits as specified in
Book 2 Annex D.

###### 6.5.9.5  Processing State Returned in the Response Message


'9000' indicates a successful execution of the command.


#### 6.5.10  PIN CHANGE/UNBLOCK Command-Response APDUs

##### 6.5.10.1  Definition and Scope

The PIN CHANGE/UNBLOCK command is a post-issuance command. Its purpose is to provide the issuer the capability either to unblock the PIN or to simultaneously change and unblock the reference PIN.

Upon successful completion of the PIN CHANGE/UNBLOCK command, the card shall perform the following functions:
•  The value of the PIN Try Counter shall be reset to the value of the PIN Try

Limit.

•

If requested, the value of the reference PIN shall be set to the new PIN value.

If PIN data is transmitted in the command it shall be enciphered for confidentiality.

Note: The reference PIN, which is stored within the card, is the one that is associated with the application and which the card uses to check the Transaction PIN Data transmitted within the VERIFY command.


##### 6.5.10.2  Command Message

The PIN CHANGE/UNBLOCK command message is coded as shown in Table 19.

Code

CLA

INS

P1

P2

Lc

Value

'8C' or '84'; coding according to the secure messaging specified in Book 2

'24'

'00'

'00', '01', or '02'

Number of data bytes

Data  Enciphered PIN data component, if present,

and MAC data component; coding according to the secure messaging specified in Book 2

Le

Not present

Table 19:  PIN CHANGE/UNBLOCK Command Message

P2:

If P2 is equal to '00', the reference PIN is unblocked and the PIN Try
Counter is reset to the PIN Try Limit. There is no PIN update, since the
PIN CHANGE/UNBLOCK command does not contain a new PIN value.

The usage of P2 equal to '01' or '02' is reserved for payment systems.

Any other value of P2 allowing PIN unblocking and/or PIN changing is out of the scope of this specification and shall be described for each payment system individually.

##### 6.5.10.3  Data Field Sent in the Command Message

The data field of the command message contains the PIN data component, if present, followed by the MAC data component coded according to the secure messaging format specified in Book 2.

##### 6.5.10.4  Data Field Returned in the Response Message

No data field is returned in the response message.

##### 6.5.10.5  Processing State Returned in the Response Message

'9000' indicates a successful execution of the command.


#### 6.5.11  READ RECORD Command-Response APDUs

##### 6.5.11.1  Definition and Scope

The READ RECORD command reads a file record in a linear file.

The response from the ICC consists of returning the record.

##### 6.5.11.2  Command Message

The READ RECORD command message is coded as shown in Table 20:

Code

CLA

'00'

INS

'B2'

Value

P1

P2

Lc

Record number

Reference control parameter (see Table 21)

Not present

Data  Not present

Le

'00'

Table 20:  READ RECORD Command Message

Table 21 defines the reference control parameter of the command message:

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

SFI

0  P1 is a record number

Table 21:  READ RECORD Command Reference Control Parameter

##### 6.5.11.3  Data Field Sent in the Command Message

No data field is returned in the response message.


##### 6.5.11.4  Data Field Returned in the Response Message

The data field of the response message of any successful READ RECORD command contains the record read. For SFIs in the range 1-10, the record is a
BER-TLV constructed data object as defined in Annex B and coded as shown in
Figure 5:

'70'

Length

Record Template

Figure 5:  READ RECORD Response Message Data Field

The response message to READ RECORD for SFIs in the range 11-30 is outside the scope of this specification, except as specified in section 10.3 and in Annex D.

##### 6.5.11.5  Processing State Returned in the Response Message

'9000' indicates a successful execution of the command.


#### 6.5.12  VERIFY Command-Response APDUs

##### 6.5.12.1  Definition and Scope

The VERIFY command initiates in the ICC the comparison of the Transaction
PIN Data sent in the data field of the command with the reference PIN data associated with the application. The manner in which the comparison is performed is proprietary to the application in the ICC.

The VERIFY command applies when the Cardholder Verification Method (CVM)
chosen from the CVM List is an offline PIN, as described in section 10.5.

##### 6.5.12.2  Command Message

The VERIFY command message is coded as shown in Table 22:

Code

CLA

'00'

Value

INS

P1

P2

Lc

'20'

'00'

Qualifier of the reference data (see Table 23)

Var.

Data  Transaction PIN Data

Le

Not present

Table 22:  VERIFY Command Message


Table 23 defines the qualifier of the reference data (P2):

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

0  As defined in ISO/IEC 7816-4 3

0  Plaintext PIN, format as defined below

x  RFU for this specification

0  Enciphered PIN, format as defined in

Book 2

x  RFU for this specification

x  RFU for the individual payment

systems

x  RFU for the issuer

Table 23:  VERIFY Command qualifier of reference data (P2)

The processing of the VERIFY command in the ICC will be defined in combination with the CVM rules as specified in section 10.5.

3 The value of P2 = ‘00’ is not used by this specification.


The plaintext offline PIN block shall be formatted as follows:

C  N  P  P  P  P  P/F  P/F  P/F  P/F  P/F  P/F  P/F  P/F  F  F

where:

Name

Value

C  Control field

4 bit binary number with value of 0010 (Hex '2')

N  PIN length

P

PIN digit

4 bit binary number with permissible values of 0100 to
1100 (Hex '4' to 'C')

4 bit binary number with permissible values of 0000 to
1001 (Hex '0' to '9')

P/F  PIN/filler

Determined by PIN length

F

Filler

4 bit binary number with a value of 1111 (Hex 'F')

Table 24:  Plaintext Offline PIN Block Format

P2 = '00' indicates that no particular qualifier is used. The processing of the
VERIFY command in the ICC should know how to find the PIN data unambiguously.

##### 6.5.12.3  Data Field Sent in the Command Message

The data field of the command message contains the value field of tag '99'.

##### 6.5.12.4  Data Field Returned in the Response Message

No data field is returned in the response message.

##### 6.5.12.5  Processing State Returned in the Response Message

'9000' indicates a successful execution of the command.

When for the currently selected application the comparison between the
Transaction PIN Data and the reference PIN data performed by the VERIFY command fails, the ICC shall return SW2 = 'Cx', where 'x' represents the number of retries still possible. When the card returns 'C0', no more retries are left, and the CVM shall be blocked. Any subsequent VERIFY command applied in the context of that application shall then fail with SW1 SW2 = '6983'.

### 6.5  Commands


## Part III — Debit and Credit


## 7  Files for Financial Transaction Interchange

The description of the file structure and commands for accessing the files is found in Part III of Book 1 (for application selection) and Part II of this book (for the application elementary files). The definition of each of the data objects is defined in Annex A.

### 7.1  Mapping Data Objects

The payment system or issuer will map the appropriate data objects to files according to their needs, subject to the following restrictions:
•  All files accessible using the READ RECORD command as defined in this
specification containing data objects defined in this specification shall use
SFIs in the range 1 to 10. These files:

  -  Shall be linear files readable using the READ RECORD command as

described in this specification.

  -  May contain multiple records. Each record is limited to 254 bytes,

including tag and length.

  -  Each record shall be coded as a constructed data object. The tag of the

constructed data object shall be '70' indicating a template proprietary to this specification, and the length field shall contain the total length of the encapsulated data objects.

  -  Shall contain only data objects defined in this specification and coded in

accordance with the BER-TLV described in Annex B.

  -  May have access conditions to be satisfied for updates, but must be

readable unconditionally.

•  Files with SFIs in the range 11 to 20 are reserved for proprietary data to be

specified by the individual payment systems.

•  Files with SFIs in the range 21 to 30 are reserved for proprietary data to be

specified by the issuer.


•  The AFL determines the files and records to be used for processing a

transaction. The use of the AFL is described in section 10.2. The data objects listed in Table 25 are used by the offline data authentication algorithm and, when present, should be located in the first record referenced by the AFL.4

Tag

'8F'

'90'

Value

Certification Authority Public Key Index

Issuer Public Key Certificate

Table 25:  Data Objects Used by the Offline Data Authentication Algorithm

Additional information may be found in complementary payment system documentation.


Table 26 lists the data objects that must be present in the ICC in files read using
the READ RECORD command. All other data objects defined in this specification to be resident in such files in the card are optional.

Tag

Value

Presence

'5F24'

Application Expiration Date

'5A'

'8C'

'8D'

Application Primary Account Number
(PAN)

Card Risk Management Data Object List 1

Card Risk Management Data Object List 2

M

M

M

M

Table 26:  Mandatory Data Objects

Table 27 lists the data objects that must be present if the ICC supports offline
static data authentication (SDA). Table 28 lists the data objects that must be present if the ICC supports offline dynamic data authentication (DDA and/or
CDA).5  Offline data authentication is required to support offline transactions but is optional in cards that support only online transactions.

4 This allows the terminal to optionally perform the hashing necessary for data authentication in parallel with reading and parsing of data for other purposes.

5 The exception may be that the Issuer Public Key Remainder or the ICC Public Key
Remainder could be absent. This is because if the public key modulus can be recovered in its entirety from the public key certificate there is no need for a remainder.

### 7.2  Mandatory Data Objects

Tag

'8F'

'90'

'93'

'92'

Value

Certification Authority Public Key Index

Issuer Public Key Certificate

Signed Static Application Data

Issuer Public Key Remainder

'9F32'

Issuer Public Key Exponent

Table 27:  Data Required for SDA

Tag

'8F'

'90'

'92'

Value

Certification Authority Public Key Index

Issuer Public Key Certificate

Issuer Public Key Remainder

'9F32'

Issuer Public Key Exponent

'9F46'

ICC Public Key Certificate

'9F47'

ICC Public Key Exponent

'9F48'

ICC Public Key Remainder

'9F49'

Dynamic Data Authentication Data Object
List (DDOL) 6

Table 28:  Data Required for DDA and/or CDA

6 In case the DDOL is not present in the card, the Default DDOL shall be used in stead.

### 7.3  Data Retrievable by GET DATA Command

#### 7.3  Data Retrievable by GET DATA Command


Data objects listed in Table 29 are not retrievable by the READ RECORD command but are retrieved by the terminal using the GET DATA command as described in this specification.

Of the objects listed here, only the Application Transaction Counter (ATC) is a mandatory data object, and it can be retrieved by either the GET DATA command or in the response to a GENERATE AC command. The terminal retrieves the ATC via the GET DATA command only if the ICC contains the
Lower Consecutive Offline Limit (LCOL) and Upper Consecutive Offline Limit
(UCOL) data objects. If the issuer does not wish terminal velocity checking to be performed and omits these data objects, the ICC does not need to support the
GET DATA command, unless the card supports retrieval of the PIN Try Counter or the Log Format using GET DATA.

Tag

Value

Presence

'9F36'  Application Transaction Counter (ATC)

'9F17'

PIN Try Counter

'9F13'

Last Online ATC Register

'9F4F'

Log Format

M

O

O

O

Table 29:  Data Objects Retrievable by GET DATA Command

#### 7.4  Data Retrievable by GET PROCESSING OPTIONS


Data objects listed in Table 30 are not retrievable by the READ RECORD command but are retrieved by the terminal using the GET PROCESSING
OPTIONS command as described in section 6.5.8. Table 30 defines the data returned, not the format of the response; section 6.5.8.4 describes the format of the data when returned by the GET PROCESSING OPTIONS command.

Tag

'82'

'94'

Value

Presence

Application Interchange Profile

Application File Locator

M

M

Table 30:  Data Retrievable by GET PROCESSING OPTIONS


#### 7.5  Erroneous or Missing Data in the ICC


Data objects in the card are classified in section 7.2 as either mandatory or optional. However, some optional data objects must be present to support optional functions selected by the issuer or must be present to avoid inconsistencies if other related data objects are present.

When any mandatory data object is missing, the terminal terminates the transaction. When an optional data object is required because of the existence of other data objects or to support functions that must be performed due to the setting of bits in the Application Interchange Profile, the terminal shall set the
‘ICC data missing’ indicator in the Terminal Verification Results (TVR) to 1.

Table 31 summarises the conditions under which this bit should be set to 1.
If none of the conditions in Table 31 applies, the terminal shall set the bit to 0.
The setting of this bit is in addition to any other actions specified in other sections of this Book.

It is up to the issuer to ensure that data in the card is of the correct format, and no format checking other than that specifically defined is mandated on the part of the terminal. However, if in the course of normal processing the terminal recognises that data is incorrectly formatted, the terminal shall terminate the transaction unless otherwise specified in these specifications. This rule includes
(but is not limited to):
•  Constructed data objects that do not parse correctly.
•  Dates that are out of range (for example, months that are not in the range

1 to 12).

•  Other data that must be in a specific range of values but are not.
•  Multiple occurrences of a data object that should only appear once.
•  An AFL with no entries.
•  An AFL entry with invalid syntax, that is, any one or more of the following:

  -  An SFI of 0 or 31.
  -  A starting record number of 0.
  -  An ending record number less than the starting record number

(byte 3 < byte 2).

  -  Number of records participating in offline data authentication greater

than the number of records (byte 4 > byte 3 - byte 2 + 1).

### 7.5  Erroneous or Missing Data in the ICC

Name

Tag

‘ICC Data Missing’ Shall Be Set If ...

Application
Transaction Counter
(ATC)

Cardholder
Verification Method
(CVM) List

Certification
Authority Public
Key Index

Issuer Public Key
Certificate

'9F36'  ATC is not returned by GET DATA command

'8E'

'8F'

'90'

and both Lower and Upper Consecutive Offline
Limit data objects are present

Not present and AIP indicates that cardholder verification is supported

Not present and AIP indicates any form of offline data authentication is supported (SDA, DDA or
CDA)

Not present and AIP indicates any form of offline data authentication is supported (SDA, DDA or
CDA)

Issuer Public Key
Exponent

'9F32'  Not present and AIP indicates any form of offline

data authentication is supported (SDA, DDA or
CDA)

Issuer Public Key
Remainder

'92'

Not present and AIP indicates any form of offline data authentication is supported (SDA, DDA or
CDA) and the ‘length of the Issuer Public Key’, as recovered from the Issuer Public Key
Certificate, indicates that there was insufficient space for the entire Issuer’s Public Key in the certificate

Last Online
Application
Transaction Counter
(ATC) Register

Signed Static
Application Data

ICC Public Key
Certificate

ICC Public Key
Exponent

ICC Public Key
Remainder

'9F13'  Last Online ATC Register is not returned by

GET DATA command and both Lower and
Upper Consecutive Offline Limits are present

'93'

Not present and AIP indicates SDA supported

'9F46'  Not present and AIP indicates DDA or CDA

supported

'9F47'  Not present and AIP indicates DDA or CDA is

supported

'9F48'  Not present and AIP indicates DDA or CDA is

supported and the ‘length of the ICC Public Key’, as recovered from the ICC Public Key
Certificate, indicates that there was insufficient space for the entire ICC’s Public Key in the certificate

Table 31:  ICC Data Missing Indicator Setting

## 8  Transaction Flow

The Application Interchange Profile specifies the application functions that are supported by the card. The terminal shall attempt to execute only those functions that the ICC supports. The functions shall be performed according to the
Conditions of Execution as specified in section 10.

Book 1 describes all functionality outside the application layer, including the selection of the application. The functions described here begin after application selection has taken place.

The remainder of this book deals with the terminal-to-ICC dialogue on the level of the application logical functions. Section 8.2 describes a possible transaction flow.

#### 8.1  Exception Handling


Exceptions to normal processing are described in this Book for specific status codes returned in the status bytes (SW1, SW2) or for missing data. Unless otherwise specified in these specifications, any SW1 SW2 returned by the transport layer to the application layer other than '9000', '63Cx', or '6283' shall cause termination of the transaction.7  This requirement applies throughout these specifications except for the Application Selection process described in
Book 1.

#### 8.2  Example Flowchart


The flowchart in Figure 6 gives an example of a transaction flow that may be used by a terminal for a normal purchase transaction. This flowchart is only an example, and the order of processing may differ from that given here. All restrictions on the order of processing are provided in section 10.

7 Other actions may be taken by prior agreement but are outside the scope of this specification.

### 8.2  Example Flowchart

Initiate
Application

Read
Application
Data

Data
Authentication

In this example, Terminal
Risk Management is performed in parallel with other functions.

Terminal Risk
Management

Processing
Restrictions

Cardholder
Verification

Terminal
Action Analysis

Card Action
Analysis

Online /
Offline
Decision

Offline

Completion

Online

Online
Processing &
Issuer
Authentication

Script
Processing

Figure 6:  Transaction Flow Example


#### 8.3  Additional Functions


Provision has been made in this specification for additional functions beyond those described here. Such additional functions may be:

•

future additions to this specification

•  proprietary functions implemented by local or national agreement or by the

individual payment systems

The Application Interchange Profile indicates the functions supported in the ICC according to this specification. Most of the bits in this data object are reserved for future use (RFU). When a new function is added, a bit in the Application
Interchange Profile will be allocated to indicate support for the new function, and this specification will be updated to specify the new function and where it fits into the transaction flow.

Proprietary functions may be added to the terminal and the ICC application as long as they do not interfere with processing of terminals and ICCs not implementing the function. For example, offline dynamic data authentication based on symmetric keys may be added at local option. Such proprietary functions, while not described in this specification, are not precluded, as long as the functions specified herein continue to be supported for all ICCs, including those not implementing the proprietary functions.

### 8.3  Additional Functions

## 9  GENERATE AC Command Coding

The GENERATE AC command format and response codes are described fully in section 6.5.5. This section describes how the various options and data elements are used in transaction processing. Figure 7 and Figure 8 depict the interaction between the terminal decisions, ICC decisions, issuer approval, the GENERATE
AC command, and the possible ICC responses. Figure 7 describes the overall flow; Figure 8 provides the additional logic for referral transactions.

The complete transaction flow is not shown in these charts, only the GENERATE
AC commands, responses, and associated decisions.

Earlier
Processing

Terminal
Decision

Online

Approve
Offline

Reject
Offline

Terminal requests AAC

Terminal requests ARQC

Terminal requests TC

Refer

Online

Card decision

Offline

Refer

Approve

Reject

Card responds with AAR

Card responds with TC

Card responds with AAC

Referral
Processing
(See next figure)

Card responds with AAC

Reject

Card decision

Online

Card responds with ARQC

No

Completed
Online?

Approve

Yes

Reject

Authorisation
Response
Code

Approve

Terminal requests TC

Card responds with
TC or AAC

TAC/IAC-
Default

Reject

Terminal requests AAC

Card responds with
AAC

Figure 7:  Use of GENERATE AC Options


Card initiates referral processing

External procedures may take effect. See payment systems documentation.

Offline

Terminal supplies
Authorisation
Response Code

Terminal selects option

Online

Using AAR as ARQC, go online

Approve

Online
Authorisation
Response
Code

Reject

Request AAC

Reject

Terminal requests AAC

Authorisation
Response
Code

Approve

Terminal requests TC

Reject

Card
Option

Approve

Card responds with
AAC

Card responds with
TC

Card responds with
AAC

Figure 8:  Use of GENERATE AC with Referrals

### 9.1  Command Parameters

#### 9.1  Command Parameters


The GENERATE AC command parameters provide three different options to the terminal:
•  Request for the generation of a TC
•  Request for the generation of an ARQC
•  Request for the generation of an AAC

#### 9.2  Command Data


The data field of the GENERATE AC command is not TLV encoded, so it is imperative that the ICC knows the format of this data when the command is received. This is achieved by allowing the ICC to specify the format of the data to be included in the GENERATE AC command using a Card Risk Management
Data Object List (CDOL).

##### 9.2.1  Card Risk Management Data


The CDOL is a data object in the ICC that provides to the terminal a list of data objects that must be passed from the terminal to the ICC in the GENERATE AC command. There shall be two CDOLs in the ICC, referred to as CDOL1 (tag '8C')
and CDOL2 (tag '8D'). CDOL1 is used with the first GENERATE AC command, and CDOL2 is used with the second GENERATE AC command (if used). The terminal uses the appropriate CDOL and the rules specified in section 5.4 to build the appropriate data field for the command. It is the responsibility of the terminal to ensure that current data is used in building the GENERATE AC command. To this end, the command data should be built immediately prior to issuing the GENERATE AC command.


##### 9.2.2  Transaction Certificate Data


A CDOL may request a TC Hash Value to be included in the command data of a
GENERATE AC command. The TDOL is a data object that provides to the terminal a list of data objects to be used in generating the TC Hash Value. The
ICC may contain the TDOL, but there may be a default TDOL in the terminal, specified by the payment system, for use in case the TDOL is not present in the
ICC. To create the hash value, the terminal shall use the TDOL (if present) or the default TDOL to create the appropriate value for input to the hash algorithm, applying the rules specified in section 5.4. If the default TDOL is used, the terminal shall set the ‘Default TDOL used’ bit in the TVR to 1. If a default TDOL is required but is not present in the terminal, a default TDOL with no data objects in the list shall be assumed. If this event occurs, since the default TDOL was not used, the terminal shall not set the ‘Default TDOL Used’ bit in the TVR to 1.

If the terminal issues a second GENERATE AC command during the processing of a transaction, the terminal shall ensure that the data provided in the TC Hash
Value is current at the time the command is issued.

#### 9.3  Command Use


Either one or two GENERATE AC commands are issued during the processing of a transaction according to this specification.

The ICC shall respond to the first GENERATE AC command with any of the following:
•  TC
•  ARQC
•  AAR
•  AAC

The ICC shall respond to a second GENERATE AC command with either a TC or an AAC.

The possible responses listed above are in hierarchical order, with a TC being the highest and an AAC being the lowest. The terminal may request a TC, an ARQC, or an AAC. If the ICC responds with a cryptogram at a higher level, this indicates a logic error in the ICC. If this occurs after the first GENERATE AC command in a transaction, the transaction shall be terminated. If it occurs after the second GENERATE AC command, all processing for the transaction has been completed, and the cryptogram returned shall be treated as an AAC.

If the ICC response is an approval (TC) or online authorisation request (ARQC)
and the ‘CDA signature requested’ bit in the GENERATE AC command is 1, the
ICC shall return the GENERATE AC response in a public key signature as specified in Book 2 section 6.6.

### 9.3  Command Use

##### 9.3.1  GENERATE AC (First Issuance)


The terminal completes its online/offline decision process with a GENERATE AC command (see section 6.5.5). The form of the command depends upon the decision made by the terminal:

•

•

•

If the terminal decides the transaction might be completed offline, it requests a TC from the ICC. The ICC shall reply with a TC, an ARQC, an AAR, or an
AAC, depending upon its own analysis of the transaction.

If the terminal decides the transaction should go online, it requests an ARQC from the ICC. The ICC shall reply with an ARQC, an AAR, or an AAC.

If the terminal decides to reject the transaction, it requests an AAC from the
ICC. The ICC shall reply with an AAC.

If the ICC responds with a TC or an AAC, the terminal completes the transaction offline.

If the ICC responds with an AAR, the terminal either provides an Authorisation
Response Code and proceeds to the completion function or uses the AAR to go online. See Figure 8 for referral processing logic.

If the ICC responds with an ARQC, the terminal attempts to go online, sending an authorisation request message to the issuer. Included in the authorisation request message is the ARQC for online card authentication.

##### 9.3.2  GENERATE AC (Second Issuance)


Whether the terminal receives an authorisation response message as a result of online processing or an approval or rejection by using the Issuer Action Code -
Default, it completes the transaction by requesting either a TC (in the case an approval was obtained) or an AAC (in case the issuer’s instruction is to reject the transaction) from the ICC. If a TC was requested, the ICC shall reply with either a TC or an AAC. If an AAC was requested, the card shall reply with an AAC.

The ICC shall permit at most two GENERATE AC commands in a transaction. If the terminal issues more than two, the third and all succeeding GENERATE AC commands shall end with SW1 SW2 = '6985', and no cryptogram shall be returned.

## 10  Functions Used in Transaction Processing

The following sections shall be read in conjunction with Book 4, Part II, which may contain additional terminal-specific requirements.

#### 10.1  Initiate Application Processing


Purpose:

The Initiate Application Processing function:

•

informs the ICC that the processing of a new transaction is beginning
•  provides to the ICC the terminal-related information about the transaction
•  obtains from the ICC the Application Interchange Profile and a list of files

that contain the ICC data to be used in processing the transaction

•  determines whether the transaction is allowed

Conditions of Execution:

The terminal shall always execute this function.

Sequence of Execution:

This is the first function performed after Application Selection.

Description:

The terminal shall set all bits in the Transaction Status Information (TSI) and the Terminal Verification Results (TVR) to 0.8

The PDOL is a list of tags and lengths of terminal-resident data elements needed by the ICC in processing the GET PROCESSING OPTIONS command. Only data elements identified in this specification as having the terminal as the source of the data may be referenced in the PDOL.

If the PDOL does not exist, the GET PROCESSING OPTIONS command uses a command data field of '8300', indicating that the length of the value field in the command data is zero.

8 There may be some exceptions in the timing for this. For example, these bits could be set to 0 at the completion of the previous transaction or prior to application selection of this transaction. The intent here is that the processing steps as described in the
Application Specification presume the bits have been initialised to 0.

### 10.1  Initiate Application Processing

If the PDOL exists, the terminal extracts the PDOL from the FCI of the ADF and uses it to create a concatenated list of data elements without tags or lengths. The rules specified in section 5.4 apply to processing of the PDOL. If an amount field
(either Amount, Authorised or Amount, Other) is referenced in the PDOL and the terminal is unable to provide the amount at this point in transaction processing, the amount field in the data element list shall be filled with hexadecimal zeroes.

The terminal issues the GET PROCESSING OPTIONS command using either the command data field of '8300' (if there was no PDOL in the ICC) or a data object constructed with a tag of '83' and the appropriate length according to
BER-TLV encoding rules and a value field that is the concatenated list of data elements resulting from processing the PDOL. The card returns either:
•  The Application Interchange Profile, the Application File Locator (identifying
the files and records containing the data to be used for the transaction), and status SW1 SW2 = '9000', or

•  Status SW1 SW2 = '6985' (‘Conditions of use not satisfied’), indicating that

the transaction cannot be performed with this application.

The format of the response message is given in section 6.5.8.

If the status words '6985' are returned, the terminal shall eliminate the current application from consideration and return to the Application Selection function to select another application.


Purpose:

Data contained in files in the ICC are required by the terminal to perform the various functions used in transaction processing as described in this section. The terminal must read this data from the ICC.

Conditions of Execution:

The terminal shall always execute this function.

Sequence of Execution:

The Read Application Data function is performed immediately following the
Initiate Application Processing function.

Description:

The terminal shall read the files and records indicated in the AFL using the
READ RECORD command identifying the file by its SFI. If an error prevents the terminal from reading data from the ICC, the transaction shall be terminated
(see section 8.1).

The AFL is a list identifying the files and records to be used in the processing of a transaction. The terminal is to read only the records named in the AFL. Each element of the list corresponds to a file to be read and is structured as follows:
•  The five most significant bits of the first byte indicate the SFI. The three least

significant bits of the first byte shall be set to zero.

•  The second byte indicates the first (or only) record number to be read for that

SFI. The second byte shall never be set to zero.

•  The third byte indicates the last record number to be read for that SFI. Its

value is either greater than or equal to the second byte. When the third byte is greater than the second byte, all the records ranging from the record number in the second byte to and including the record number in the third byte shall be read for that SFI. When the third byte is equal to the second byte, only the record number coded in the second byte shall be read for that
SFI.

•  The fourth byte indicates the number of records involved in offline data

authentication starting with the record number coded in the second byte. The fourth byte may range from zero to the value of the third byte less the value of the second byte plus 1.

### 10.2  Read Application Data

The terminal shall process each entry in the AFL from left to right. A READ
RECORD command as described in section 6.5.11 shall be issued for each record between the starting record number and the ending record number, inclusively.
Any SW1 SW2 other than '9000' passed to the application layer as a result of reading any record shall cause the transaction to be terminated. Records specified in the AFL to be included in offline data authentication shall be processed as described in section 10.3.

The terminal shall store all recognised data objects read, whether mandatory or optional, for later use in the transaction processing. Data objects that are not recognised by the terminal (that is, their tags are unknown by the terminal) shall not be stored, but records containing such data objects may still participate in their entirety in offline data authentication, depending upon the coding of the
AFL.9

All mandatory data objects shall be present in the card. If any mandatory data objects are not present, the terminal shall terminate the transaction.

Redundant primitive data objects are not permitted. If the terminal encounters more than one occurrence of a single primitive data object while reading data from the ICC, the transaction shall be terminated.

Proprietary data files may or may not conform to this specification. Records in proprietary files may be represented in the AFL and may participate in offline data authentication if they are readable without conditions by the READ
RECORD command coded according to this specification. Otherwise, the reading and processing of proprietary files is beyond the scope of this specification.

9 Payment system-specific tags are interpreted within the context of the application RID.
Issuer-specific tags are interpreted within the context of the Issuer Identification Number
(as defined in ISO/IEC 7812-1). Additionally, to satisfy business requirements such as proprietary domestic processing, multiple issuers may agree on the definition of a private class tag. Such tags may be interpreted in the context of other data such as Issuer
Country Code.


Purpose:

Offline data authentication is performed as specified in Book 2. This specification describes how it is determined whether offline data authentication will be performed, what kind of authentication will be performed, and how the success or failure of authentication affects the transaction flow and data recorded in the
TVR and TSI.

Conditions of Execution:

Availability of data in the ICC to support offline data authentication is optional;
its presence is indicated in the Application Interchange Profile. If both the terminal and the ICC support offline data authentication, the terminal shall perform this function. Depending on the capabilities of the card and the terminal,
SDA or DDA or CDA is performed.

If both of the following are true, the terminal shall perform CDA as specified in
Book 2:
•  The Application Interchange Profile indicates that the card supports CDA.
•  The terminal supports CDA.

If all of the following are true, the terminal shall perform DDA as specified in
Book 2:
•  The Application Interchange Profile indicates that the card supports DDA.
•  The terminal supports DDA.
•  Either the card or terminal (or both) does not support CDA.

If all of the following are true, the terminal shall perform SDA as specified in this specification:
•  The Application Interchange Profile indicates that the card supports SDA.
•  The terminal supports SDA.
•  Either the card or the terminal (or both) does not support DDA.
•  Either the card or terminal (or both) does not support CDA.

If neither SDA nor DDA nor CDA is performed, the terminal shall set the ‘Offline data authentication was not performed’ bit in the TVR to 1.

Sequence of Execution:

The terminal shall perform offline data authentication in any order after Read
Application Data but before completion of the terminal action analysis.


Description:

SDA authenticates static data put into the card by the issuer. DDA and CDA authenticate ICC-resident data, data from the terminal, and the card itself.

Input to the authentication process is formed from the records identified by the
AFL, followed by the data elements identified by the optional Static Data
Authentication Tag List (tag '9F4A').

Only those records identified in the AFL as participating in offline data authentication are to be processed. Records are processed in the same sequence in which they appear within AFL entries. The records identified by a single AFL entry are to be processed in record number sequence. The first record begins the input for the authentication process, and each succeeding record is concatenated at the end of the previous record.

The records read for offline data authentication shall be TLV-coded with tag equal to '70'.

The data from each record to be included in the offline data authentication input depends upon the SFI of the file from which the record was read.
•  For files with SFI in the range 1 to 10, the record tag ('70') and the record
length are excluded from the offline data authentication process. All other data in the data field of the response to the READ RECORD command
(excluding SW1 SW2) is included.

•  For files with SFI in the range 11 to 30, the record tag ('70') and the record

length are not excluded from the offline data authentication process. Thus all data in the data field of the response to the READ RECORD command
(excluding SW1 SW2) is included.

If the records read for offline data authentication are not TLV-coded with tag equal to '70' then offline data authentication shall be considered to have been performed and to have failed; that is, the terminal shall set the ‘Offline data authentication was performed’ bit in the TSI to 1, and shall set the appropriate
‘SDA failed’ or ‘DDA failed’ or ‘CDA failed’ bit in the TVR.

The bytes of the record are included in the concatenation in the order in which they appear in the command response.

After all records identified by the AFL have been processed, the Static Data
Authentication Tag List is processed, if it exists. If the Static Data
Authentication Tag List exists, it shall contain only the tag for the Application
Interchange Profile. The tag must represent the AIP available in the current application. The value field of the AIP is to be concatenated to the current end of the input string. The tag and length of the AIP are not included in the concatenation.

### 10.3  Offline Data Authentication

Building of the input list for offline data authentication is considered the first step in the offline data authentication process. If the input cannot be built because of a violation of one of the above rules but offline data authentication should be performed according to the ‘Conditions of Execution’ above, offline data authentication shall be considered to have been performed and to have failed;
that is, the terminal shall set the ‘Offline data authentication was performed’ bit in the TSI to 1 and shall set the appropriate ‘SDA failed’ or ‘DDA failed’ or ‘CDA failed’ bit in the TVR.

See Book 2 for additional steps to be performed for offline data authentication.

If SDA is performed but is unsuccessful, the ‘SDA failed’ bit in the TVR shall be set to 1; otherwise it shall be set to 0.

If DDA is performed but is unsuccessful, the ‘DDA failed’ bit in the TVR shall be set to 1; otherwise it shall be set to 0.

If CDA is performed but is unsuccessful, the ‘CDA failed’ bit in the TVR shall be set to 1; otherwise it shall be set to 0.

Upon completion of the offline data authentication function, the terminal shall set the ‘Offline data authentication was performed’ bit in the TSI to 1.


Purpose:

The purpose of the Processing Restrictions function is to determine the degree of compatibility of the application in the terminal with the application in the ICC and to make any necessary adjustments, including possible rejection of the transaction.

Conditions of Execution:

The terminal shall always execute this function.

Sequence of Execution:

Functions described here may be performed at any time after Read Application
Data and prior to completion of the terminal action analysis.

Description:

The Processing Restrictions function comprises the following compatibility checks:
•  Application Version Number
•  Application Usage Control
•  Application Effective/Expiration Dates Checking

#### 10.4.1  Application Version Number

The application within both the terminal and the ICC shall maintain an
Application Version Number assigned by the payment system. The terminal shall use the version number in the ICC to ensure compatibility. If the Application
Version Number is not present in the ICC, the terminal shall presume the terminal and ICC application versions are compatible, and transaction processing shall continue. If the Application Version Number is present in the
ICC, it shall be compared to the Application Version Number maintained in the terminal. If they are different, the terminal shall set the ‘ICC and terminal have different application versions’ bit in the TVR to 1.


#### 10.4.2  Application Usage Control

The Application Usage Control indicates restrictions limiting the application geographically or to certain types of transactions. If this data object is present, the terminal shall make the following checks:

•

•

If the transaction is being conducted at an ATM, the ‘Valid at ATMs’ bit must be on in Application Usage Control.

If the transaction is not being conducted at an ATM, the ‘Valid at terminals other than ATMs’ bit must be on in Application Usage Control.

If the Application Usage Control and Issuer Country Code are both present in the
ICC, the terminal shall make the checks described in Table 32.

If:

and if
Issuer Country Code:

then the following bit must be set to 1 in
Application Usage Control:

Transaction Type indicates cash transaction

Transaction Type indicates purchase of goods

Transaction Type indicates purchase of services

matches
Terminal Country Code

‘Valid for domestic cash transactions’

does not match
Terminal Country Code

‘Valid for international cash transactions’

matches
Terminal Country Code

does not match
Terminal Country Code

matches
Terminal Country Code

does not match
Terminal Country Code

‘Valid for domestic goods’

‘Valid for international goods’

‘Valid for domestic services’

‘Valid for international services’

transaction has a cashback amount

matches
Terminal Country Code

‘Domestic cashback allowed’

does not match
Terminal Country Code

‘International cashback allowed’

Table 32: Terminal Action Regarding Application Usage Control

If any of the above tests fail, the terminal shall set the ‘Requested service not allowed for card product’ bit in the TVR to 1.

### 10.4  Processing Restrictions

#### 10.4.3  Application Effective/Expiration Dates Checking

If the Application Effective Date is present in the ICC, the terminal shall check that the current date is greater than or equal to the Application Effective Date. If it is not, the terminal shall set the ‘Application not yet effective’ bit in the TVR to 1.

The terminal shall check that the current date is less than or equal to the
Application Expiration Date. If it is not, the terminal shall set the ‘Expired application’ bit in the TVR to 1.


Purpose:

Cardholder verification is performed to ensure that the person presenting the
ICC is the person to whom the application in the card was issued.

Conditions of Execution:

Ability of the ICC to support at least one cardholder verification method is indicated in the Application Interchange Profile, as shown in Annex C1. If this bit is set to 1, the terminal shall use the cardholder verification related data in the ICC to determine whether one of the issuer-specified cardholder verification methods (CVMs) shall be executed. This process is described below.

Sequence of Execution:

This function may be performed any time after Read Application Data and before completion of the terminal action analysis.

Description:

The CVM List (tag '8E') is a composite data object consisting of the following:

1.  An amount field (4 bytes, binary format), referred to as ‘X’ in Table 40:  CVM
Condition Codes. ‘X’ is expressed in the Application Currency Code with implicit decimal point. For example, 123 (hexadecimal '7B') represents £1.23 when the currency code is '826'.

2.  A second amount field (4 bytes, binary format), referred to as ‘Y’ in Table 40.

‘Y’ is expressed in Application Currency Code with implicit decimal point. For example, 123 (hexadecimal '7B') represents £1.23 when the currency code is
'826'.

3.  A variable-length list of two-byte data elements called Cardholder

Verification Rules (CV Rules). Each CV Rule describes a CVM and the conditions under which that CVM should be applied (see Annex C3).

If the CVM List is not present in the ICC, the terminal shall terminate cardholder verification without setting the ‘Cardholder verification was performed’ bit in the TSI.

If the CVM List is present in the ICC, the terminal shall process each rule in the order in which it appears in the list according to the following specifications.
Cardholder verification is completed when any one CVM is successfully performed or when the list is exhausted.


If any of the following is true:

•

the conditions expressed in the second byte of a CV Rule are not satisfied, or
•  data required by the condition (for example, the Application Currency Code or

Amount, Authorised) is not present, or

•

the CVM Condition Code is outside the range of codes understood by the terminal (which might occur if the terminal application program is at a different version level than the ICC application),

…then the terminal shall bypass the rule and proceed to the next. If there are no more CV Rules in the list, cardholder verification has not been successful, and the terminal shall set the ‘Cardholder verification was not successful’ bit in the
TVR to 1.

If the conditions expressed in the second byte of a CV Rule are satisfied, the terminal shall attempt to perform the CVM if the CVM code is one of those listed in Annex C3 or is otherwise understood by the terminal. If the conditions expressed in the second byte of a CV Rule are satisfied, but the CVM is not among those listed and is not understood by the terminal, the terminal shall set the ‘Unrecognised CVM’ bit in the TVR to 1.

If, following the above process, the CVM to be performed is the CVM method ‘Fail
CVM processing’, then the terminal shall set the ‘Cardholder verification was not successful’ bit in the TVR to 1.

If the CVM is performed successfully, cardholder verification is complete and successful. Otherwise, the terminal shall then examine b7 of byte 1 of the CVM field. If b7 is set to 1, processing continues with the next CV Rule, if one is present. If b7 is set to 0, or there are no more CV Rules in the list, the terminal shall set the ‘Cardholder verification was not successful’ bit in the TVR to 1 and cardholder verification is complete.

When cardholder verification is completed, the terminal shall set the ‘Cardholder verification was performed’ bit in the TSI to 1.


#### 10.5.1  Offline PIN Processing

This section applies to the verification by the ICC of a plaintext or enciphered
PIN presented by the terminal.

If an offline PIN is the selected CVM as determined by the above process, offline
PIN processing may not be successfully performed for any one of the following reasons:
•  The terminal does not support offline PIN.10  In this case, the terminal shall

set the ‘PIN entry required and PIN pad not present or not working’ bit in the
TVR to 1.

•  The terminal supports offline PIN, but the PIN pad is malfunctioning. In this
case, the terminal shall set the ‘PIN entry required and PIN pad not present or not working’ bit in the TVR to 1.

•  The terminal bypassed PIN entry at the direction of either the merchant or

the cardholder.11  In this case, the terminal shall set the ‘PIN entry required,
PIN pad present, but PIN was not entered’ bit in the TVR to 1. The terminal shall consider this CVM unsuccessful, shall not set the CVM Results, and shall continue cardholder verification processing in accordance with the card’s
CVM List.

•  The PIN is blocked upon initial use of the VERIFY command (the ICC returns
SW1 SW2 = '6983' or '6984' in response to the VERIFY command). In this case, the terminal shall set the ‘PIN Try Limit exceeded’ bit in the TVR to 1.

•  The number of remaining PIN tries is reduced to zero (indicated by an

SW1 SW2 of '63C0' in the response to the VERIFY command). In this case, the terminal shall set the ‘PIN Try Limit exceeded’ bit in the TVR to 1.

The only case in which offline PIN processing is considered successful is when the ICC returns an SW1 SW2 of '9000' in response to the VERIFY command.

10 This means that the terminal does not support either offline plaintext PIN verification or offline enciphered PIN verification. If the terminal supports at least one of these functions, it is considered to support offline PIN for the purposes of setting the TVR bits.

11 Especially for a new cardholder or during conversion to PINs, it is likely that a cardholder will realize that he or she does not know the PIN. In this case, it is better to bypass PIN processing with an indication to the issuer of the circumstances than it is to either terminate the transaction or try numbers until the PIN try count is exhausted. If the transaction goes online, the issuer can decide whether to accept the transaction without the PIN.

### 10.5  Cardholder Verification

#### 10.5.2  Online PIN Processing

If online PIN processing is a required CVM as determined by the above process, the processing may not be successfully performed for any one of the following reasons:
•  The terminal does not support online PIN. In this case, the terminal shall set
the ‘PIN entry required and PIN pad not present or not working’ bit in the
TVR to 1.

•  The terminal supports online PIN, but the PIN pad is malfunctioning. In this
case, the terminal shall set the ‘PIN entry required and PIN pad not present or not working’ bit in the TVR to 1.

•  The terminal bypassed PIN entry at the direction of either the merchant or
the cardholder. In this case, the terminal shall set the ‘PIN entry required,
PIN pad present, but PIN was not entered’ bit in the TVR to 1.

If the online PIN is successfully entered, the terminal shall set the ‘Online PIN entered’ bit in the TVR to 1. In this case, cardholder verification is considered successful and complete.

#### 10.5.3  Signature Processing

If a (paper) signature is a required CVM as determined by the above process, the terminal shall determine success based upon the terminal’s capability to support the signature process (see complementary payment systems documentation for additional information). If the terminal is able to support signature, the process is considered successful, and cardholder verification is complete.

#### 10.5.4  Combination CVMs

Some CVMs require multiple verification methods (for example, offline PIN plus signature). For these CVMs, all methods in the CVM must be successful for cardholder verification to be considered successful.


Purpose:

Terminal risk management is that portion of risk management performed by the terminal to protect the acquirer, issuer, and system from fraud. It provides positive issuer authorisation for high-value transactions and ensures that transactions initiated from ICCs go online periodically to protect against threats that might be undetectable in an offline environment. The result of terminal risk management is the setting of appropriate bits in the TVR.

Conditions of Execution:

Terminal risk management shall be performed if the ‘Terminal risk management is to be performed ’ bit in the Application Interchange Profile is set to 1. Random transaction selection need not be performed by a terminal with no online capability. If terminal risk management is not performed, sections 10.6.1 through
10.6.3 do not apply.

Note: To better control local risk management, terminals may perform terminal risk management even when the ‘Terminal risk management is to be performed’ bit in the
Application Interchange Profile is set to 0.

Sequence of Execution:

Terminal risk management may be performed at any time after Read Application
Data but before issuing the first GENERATE AC command.

Description:

Terminal risk management consists of:
•  Floor limit checking
•  Random transaction selection
•  Velocity checking

Upon completion of terminal risk management, the terminal shall set the
‘Terminal risk management was performed’ bit in the TSI to 1.


#### 10.6.1  Floor Limits

To prevent split sales, the terminal may have a transaction log of approved transactions stored in the terminal consisting of at least the Application PAN and transaction amount and possibly the Application PAN Sequence Number and
Transaction Date. The number of transactions to be stored and maintenance of the log are outside the scope of this specification, although to prevent split sales the number of transactions stored may be quite small.

During terminal risk management floor limit checking, the terminal checks the transaction log (if available) to determine if there is a log entry with the same
Application PAN, and, optionally, the same Application PAN Sequence Number.
If there are several log entries with the same PAN, the terminal selects the most recent entry. The terminal adds the Amount, Authorised for the current transaction to the amount stored in the log for that PAN to determine if the sum exceeds the Terminal Floor Limit. If the sum is greater than or equal to the
Terminal Floor Limit, the terminal shall set the ‘Transaction exceeds floor limit’ bit in the TVR to 1.

If the terminal does not have a transaction log available or if there is no log entry with the same PAN, the Amount, Authorised is compared to the appropriate floor limit. If the amount authorised is equal to or greater than the floor limit, the terminal sets the ‘Transaction exceeds floor limit’ bit to 1 in the TVR.

#### 10.6.2  Random Transaction Selection

For each application the relevant payment system specifies, in addition to the floor limit:

•

‘Target Percentage to be Used for Random Selection’ (in the range of 0 to 99)

•  Threshold Value for Biased Random Selection (which must be zero or a

positive number less than the floor limit)

•

‘Maximum Target Percentage to be Used for Biased Random Selection’ (also in the range of 0 to 99 but at least as high as the previous ‘Target Percentage to be Used for Random Selection’). This is the desired percentage of transactions ‘just below’ the floor limit that will be selected by this algorithm.

Any transaction with a transaction amount less than the Threshold Value for
Biased Random Selection will be subject to selection at random without further regard for the value of the transaction. The terminal shall generate a random number in the range of 1 to 99. If this random number is less than or equal to the
‘Target Percentage to be used for Random Selection’, the transaction shall be selected.


Any transaction with a transaction amount equal to or greater than the
Threshold Value for Biased Random Selection but less than the floor limit will be subject to selection with bias toward sending higher value transactions online more frequently (biased random selection). For these transactions, the terminal shall compare its generated random number against a Transaction Target
Percent, which is a linear interpolation of the target percentages provided by the payment system (‘Target Percentage to be used for Random Selection’ and
‘Maximum Target Percentage to be used for Biased Random Selection’).12  If the random number is less than or equal to the Transaction Target Percent, the transaction shall be selected.

Figure 9 illustrates the probability of selection as a function of the transaction amount:

n o i t c e e
S

l

f

o y t i l i

b a b o r

P

Biased
Selection
Threshold

Floor
Limit

Figure 9:  Random Transaction Selection Example

If the transaction is selected through the process described in this section, the terminal shall set the ‘Transaction selected randomly for online processing’ bit in the TVR to 1.

12 The Transaction Target Percent is calculated as follows:

In t er pola t ion fa ct or

=

Am ou n t , Au t h or ised

−

Th r esh old Va lu e

F loor Lim it

−

Th r esh old Va lu e

Tr a nsa ct ion Ta r get  P ercent   =   Ma ximum  Ta rget  P ercent   -  Ta rget  P ercent

(

(

)

×

 In t erpola t ion  fact or

)

+

Tar get P ercent

### 10.6  Terminal Risk Management

#### 10.6.3  Velocity Checking

If both the Lower Consecutive Offline Limit (tag '9F14') and Upper Consecutive
Offline Limit (tag '9F23') exist, the terminal shall perform velocity checking as described in this section.13 If either of these data objects is not present in the ICC application, the terminal shall skip this section.

The ATC and Last Online ATC Register shall be read from the ICC using
GET DATA commands. If either of the required data objects is not returned by the ICC in response to the GET DATA command, or if the value of the ATC is less than or equal to the value in the Last Online ATC Register, the terminal shall:
•  Set both the ‘Lower consecutive offline limit exceeded’ and the ‘Upper

consecutive offline limit exceeded’ bits in the TVR to 1.

•  Not set the ‘New card’ indicator in the TVR unless the Last Online ATC

Register is returned and equals zero.
•  End velocity checking for this transaction.

If the required data objects are available, the terminal shall compare the difference between the ATC and the Last Online ATC Register with the Lower
Consecutive Offline Limit to see if the limit has been exceeded. If the difference is equal to the Lower Consecutive Offline Limit, this means that the limit has not yet been exceeded. If the limit has been exceeded, the terminal shall set the
‘Lower consecutive offline limit exceeded’ bit in the TVR to 1 and also compare the difference with the Upper Consecutive Offline Limit to see if the upper limit has been exceeded. If it has, the terminal shall set the ‘Upper consecutive offline limit exceeded’ bit in the TVR to 1.

The terminal shall also check the Last Online ATC Register for a zero value. If it is zero, the terminal shall set the ‘New card’ bit in the TVR to 1.

13 The purpose of velocity checking is to allow an issuer to request that, after a certain number of consecutive offline transactions (the Lower Consecutive Offline Limit), transactions should be completed online. However, if the terminal is incapable of going online, transactions may still be completed offline until a second (Upper Consecutive
Offline Limit) limit is reached. After the upper limit is reached, the recommendation of the issuer might be to reject any transaction that cannot be completed online. Once a transaction has been completed online with successful issuer authentication, the count begins anew, so that transactions may be processed offline until the lower limit is again reached.


Purpose:

Once terminal risk management and application functions related to a normal offline transaction have been completed, the terminal makes the first decision as to whether the transaction should be approved offline, declined offline, or transmitted online.

•

•

•

If the outcome of this decision process is to proceed offline, the terminal issues a GENERATE AC command to ask the ICC to return a TC.

If the outcome of the decision is to go online, the terminal issues a
GENERATE AC command to ask the ICC for an Authorisation Request
Cryptogram (ARQC).

If the decision is to reject the transaction, the terminal issues a GENERATE
AC to ask for an Application Authentication Cryptogram (AAC).

An offline decision made here is not final. If the terminal asks for a TC from the
ICC, the ICC, as a result of card risk management, may return an ARQC or AAC.

Conditions of Execution:

The terminal action analysis function is always performed.

Sequence of Execution:

The terminal action analysis function is performed after terminal risk management and cardholder and/or merchant transaction data entry has been completed. It shall be performed prior to the first use of the GENERATE AC command.

The Issuer Action Code - Default and Terminal Action Code - Default processing described below shall also be performed after online processing is attempted in the case where the terminal was unable to process the transaction online.

The terminal action analysis function may be executed at several places during a transaction to eliminate the need for unnecessary processing. If any processing results in the setting of a bit in the TVR (for example, failure of cardholder verification), it may be desirable to perform this function immediately to determine whether the transaction should be rejected offline based upon the issuer’s parameters in the ICC or the acquirer’s parameters in the terminal.
Recognition of such a decision early in processing may allow the terminal to avoid prolonging a transaction that will ultimately be rejected. Multiple execution of this decision process is optional on the part of the terminal.


Description:

The terminal shall make a preliminary decision to reject the transaction, complete it online, or complete it offline based upon the TVR, issuer action preferences, and acquirer action preferences according to the method described in this section.

The ICC contains (optionally) three data elements to reflect the issuer’s selected action to be taken based upon the content of the TVR. Each of the three data elements has defaults specified here in case any of these data elements are absent from the ICC. The three data elements are:

•

•

•

Issuer Action Code - Denial

Issuer Action Code - Online

Issuer Action Code - Default

Collectively, these three data objects are termed the Issuer Action Codes. The purpose of each is described in this section. The format of each is identical and mirrors the TVR. Each has one bit corresponding to each bit in the TVR, and the
Issuer Action Code (IAC) bit specifies an action to be taken if the corresponding bit in the TVR is set to 1. Thus, the size and format of each of the Issuer Action
Codes is identical to the TVR.

Similarly, the terminal may contain three data elements to reflect the acquirer’s selected action to be taken based upon the content of the TVR. These data elements are:
•  Terminal Action Code - Denial
•  Terminal Action Code - Online
•  Terminal Action Code - Default

Collectively, these three data objects are termed the Terminal Action Codes. The purpose of each is described in this section. The format of each is identical and mirrors the TVR. Each has one bit corresponding to each bit in the TVR, and the
Terminal Action Code (TAC) bit specifies an action to be taken if the corresponding bit in the TVR is set to 1. Thus, the size and format of each of the
Terminal Action Codes is identical to the TVR and to the Issuer Action Codes.

The existence of each of the Terminal Action Codes is optional. In the absence of any Terminal Action Code, a default value consisting of all bits set to 0 is to be used in its place. However, it is strongly recommended that as a minimum, the
Terminal Action Code - Online and Terminal Action Code - Default should be included with the bits corresponding to ‘Offline data authentication was not performed’, and either ‘SDA failed’, or ‘DDA failed’ or ‘CDA failed’ set to 1.14

14 This protects against a fraudulent card with all the bits in the Issuer Action Code set to
0. Without this protection, such a card could be created with no possibility of going online or declining transactions. All transactions would be approved offline.


Processing of the action codes is done in pairs, that is, the Issuer Action Code -
Denial is processed together with the Terminal Action Code - Denial, the Issuer
Action Code - Online is processed together with the Terminal Action Code -
Online, and the Issuer Action Code - Default is processed together with the
Terminal Action Code - Default. Processing of the action codes shall be performed in the order specified here.

If the Issuer Action Code - Denial does not exist, a default value with all bits set to 0 is to be used. Together, the Issuer Action Code - Denial and the Terminal
Action Code - Denial specify the conditions that cause denial of a transaction without attempting to go online. If either data object exists, the terminal shall inspect each bit in the TVR. For each bit in the TVR that has a value of 1, the terminal shall check the corresponding bits in the Issuer Action Code - Denial and the Terminal Action Code - Denial. If the corresponding bit in either of the action codes is set to 1, it indicates that the issuer or the acquirer wishes the transaction to be rejected offline. In this case, the terminal shall issue a
GENERATE AC command to request an AAC from the ICC. This AAC may be presented to the issuer to prove card presence during this transaction, but details of handling a rejected transaction are outside the scope of this specification.

If the Issuer Action Code - Online is not present, a default value with all bits set to 1 shall be used in its place. Together, the Issuer Action Code - Online and the
Terminal Action Code - Online specify the conditions that cause a transaction to be completed online. These data objects are meaningful only for terminals capable of online processing. Offline-only terminals may skip this test and proceed to checking the Issuer Action Code - Default and Terminal Action Code -
Default, described below. For a terminal capable of online processing, if the terminal has not already decided to reject the transaction as described above, the terminal shall inspect each bit in the TVR. For each bit in the TVR that has a value of 1, the terminal shall check the corresponding bits in both the Issuer
Action Code - Online and the Terminal Action Code - Online. If the bit in either of the action codes is set to 1, the terminal shall complete transaction processing online and shall issue a GENERATE AC command requesting an ARQC from the
ICC.

### 10.7  Terminal Action Analysis

If the Issuer Action Code - Default does not exist, a default value with all bits set to 1 shall be used in its place. Together, the Issuer Action Code - Default and the
Terminal Action Code - Default specify the conditions that cause the transaction to be rejected if it might have been approved online but the terminal is for any reason unable to process the transaction online. The Issuer Action Code - Default and the Terminal Action Code - Default are used only if the Issuer Action Code -
Online and the Terminal Action Code - Online were not used (for example, in case of an offline-only terminal) or indicated a desire on the part of the issuer or the acquirer to process the transaction online but the terminal was unable to go online. If the terminal has not already rejected the transaction and the terminal is for any reason unable to process the transaction online, the terminal shall use this code to determine whether to approve or reject the transaction offline. If any bit in Issuer Action Code - Default or the Terminal Action Code - Default and the corresponding bit in the TVR are both set to 1, the transaction shall be rejected and the terminal shall request an AAC to complete processing. If no such condition appears, the transaction may be approved offline, and a GENERATE
AC command shall be issued to the ICC requesting a TC.

If CDA is to be performed (as described in section 10.3), the terminal shall set the bit for ‘CDA signature Requested’ in the GENERATE AC command to 1.


Purpose:

An ICC may perform its own risk management to protect the issuer from fraud or excessive credit risk. Details of card risk management algorithms within the ICC are specific to the issuer and are outside the scope of this specification, but as a result of the risk management process, an ICC may decide to complete a transaction online or offline or request a referral or reject the transaction. The
ICC may also decide that an advice message should be sent to the issuer to inform the issuer of an exceptional condition.

Conditions of Execution:

The card online/offline decision is specified by its response to the GENERATE AC command. Therefore, this section applies to all transactions. Whether the ICC performs any risk management tests is transparent to the terminal and outside the scope of this specification.

Sequence of Execution:

The card action analysis process is performed when the terminal issues the
GENERATE AC command for a given transaction.

Description:

The result of risk management performed by the ICC is a decision for one of the following actions to be taken by the terminal:
•  Approve the transaction offline. This option is available to the ICC only if the
terminal has made a preliminary decision to complete the transaction offline, as described in section 10.7.
•  Complete the transaction online.
•  Request a referral.
•  Reject the transaction.

The decision by the ICC is made known to the terminal by returning a TC, an
ARQC, an AAR, or an AAC to the terminal in response to a GENERATE AC command, as described in section 6.5.5.

Upon the completion of the card action analysis function, the terminal shall set the ‘Card risk management was performed’ bit in the TSI to 1.

### 10.8  Card Action Analysis

#### 10.8.1  Terminal Messages for an AAC

An AAC returned by the card indicates either a rejection of the specific transaction or a restriction that disallows use of the card in the environment of the transaction (for example, the card application may be restricted only to specific merchant categories). In both cases, the card disapproves the transaction, but the terminal may choose to display different messages in the two cases. The card may optionally distinguish the cases by the use of the code returned in the
Cryptogram Information Data (see the GENERATE AC command in section 6.5.5). If an AAC is returned with b3-b1 = '001' in the Cryptogram
Information Data, the AAC was returned due to card restrictions.

#### 10.8.2  Advice Messages

The issuer may wish for an advice message, separate from either an authorisation request or a clearing message, to be sent in certain exception cases.
(Currently, the only identified such case is ‘PIN Try Limit exceeded’, but allowance has been made for the addition of other cases later; see Table 14).

If b4 of the Cryptogram Information Data is 1, the terminal shall format and send an advice message. Further information may be found in complementary payment system documentation and in Book 4.


Purpose:

Online processing is performed to ensure that the issuer can review and authorise or reject transactions that are outside acceptable limits of risk defined by the issuer, the payment system, or the acquirer.

Conditions of Execution:

Online processing shall be performed if the ICC returns an ARQC in response to the first GENERATE AC command for the transaction.

Sequence of Execution:

The online processing function is performed when the terminal receives an ARQC in response to the first GENERATE AC command.

Description:

In general, online processing is the same as online processing of magnetic stripe transactions and is not described here. This section is limited to the additional online processing provided in an ICC environment that is not available in a magnetic stripe environment.

The ARQC may be sent in the authorisation request message.15  The authorisation response message from the issuer may contain the Issuer
Authentication Data (tag '91'). If the Issuer Authentication Data is received in the authorisation response message and the Application Interchange Profile indicates that the ICC supports issuer authentication, the Issuer Authentication
Data shall be sent to the ICC in the EXTERNAL AUTHENTICATE command. If the ICC responds with SW1 SW2 other than '9000', the terminal shall set the
‘Issuer authentication failed’ bit in the TVR to 1.

15 Actions performed by the acquirer or issuer systems are outside the scope of this specification. However, an explanation of what is expected to take place at the issuer may be useful for clarity. The ARQC is a cryptogram generated by the card from transaction data using an issuer key stored in the card and known at the issuer authorisation system.
The issuer uses this key to authenticate the ARQC and thereby authenticate the card.
This process is termed ‘online card authentication’ or simply ‘card authentication’.

Subsequent to card authentication, the issuer may generate a cryptogram on selected

data included in the authorisation response or already known to the card. This cryptogram is sent to the terminal in the authorisation response as part of the Issuer
Authentication Data. The terminal provides the Issuer Authentication Data to the ICC in the EXTERNAL AUTHENTICATE command or the second GENERATE AC command, as described in Part I. The ICC may use the Issuer Authentication Data to authenticate that the response message originated from the issuer.

### 10.9  Online Processing

If the Issuer Authentication Data is received but the Application Interchange
Profile indicates that the ICC does not support issuer authentication, this indicates that the ICC has combined the issuer authentication function with the
GENERATE AC command. In this case, or if no Issuer Authentication Data is received, the terminal shall not execute the EXTERNAL AUTHENTICATE command.

The ICC shall permit at most one EXTERNAL AUTHENTICATE command in a transaction. If the terminal issues more than one, the second and all succeeding
EXTERNAL AUTHENTICATE commands shall end with SW1 SW2 = '6985'.

Upon completion of online processing, if the EXTERNAL AUTHENTICATE command was sent to the card by the terminal, the terminal shall set the ‘Issuer authentication was performed’ bit in the TSI to 1.

Note:  Annex F provides additional information about status words to be returned in response to an EXTERNAL AUTHENTICATE command.


Purpose:

An issuer may provide command scripts to be delivered to the ICC by the terminal to perform functions that are not necessarily relevant to the current transaction but are important for the continued functioning of the application in the ICC. Multiple scripts may be provided with an authorisation response, and each may contain any number of Issuer Script Commands. Script processing is provided to allow for functions that are outside the scope of this specification but are nonetheless necessary.16

A script may contain Issuer Script Commands not known to the terminal, but the terminal shall deliver each command to the ICC individually according to this specification.

Conditions of Execution:

None.

Sequence of Execution:

Two separate script tags are available for use by the issuer. Issuer scripts with tag '71' shall be processed prior to issuing the final GENERATE AC command.
Issuer scripts with tag '72' shall be processed after issuing the final
GENERATE AC command.

16 An example might be unblocking of an offline PIN, which might be done differently by various issuers or payment systems.

### 10.10  Issuer-to-Card Script Processing

Description:

An Issuer Script is a constructed data object (tag '71' or '72') containing
(optionally) a Script Identifier and a sequence of Issuer Script Command APDUs to be delivered serially to the ICC. The Script Identifier is optional and is not interpreted by the terminal; it is meaningful only to the issuer. Figure 10 and
Figure 11 illustrate an Issuer Script containing a Script Identifier and three commands.

T

L

T

L

Script ID

Commands

'71' or
'72'

L(∑data, including Script
ID, tags, and lengths)

'9F18'

'04'

Identifier
(4 bytes)

(see Figure 11)

Figure 10:  Issuer Script Format

T1

L1

V1

T2

L2

V2

T3

L3

V3

'86'  L(V1)  Command

'86'  L(V2)  Command

'86'  L(V3)  Command

Figure 11:  Issuer Script Command Format (Shown with Three Commands)

It is possible for multiple Issuer Scripts to be delivered with a single authorisation response. The terminal shall process each Issuer Script in the sequence in which it appears in the authorisation response according to the following rules:

•

Issuer Script Commands shall be separated using the BER-TLV coding of the data objects defining the commands (tag '86').

•  Each command shall be delivered to the ICC as a command APDU in the

sequence in which it appeared in the Issuer Script.

•  The terminal shall examine only SW1 in the response APDU and perform one

of the following actions:

  -  If SW1 indicates either normal processing or a ‘warning’ according to the conventions described in this specification, the terminal shall continue with the next command from the Issuer Script (if any).

  -  If SW1 indicates an ‘error’ condition, the processing of the Issuer Script

shall be terminated.


If an Issuer Script is processed, the terminal shall set the ‘Script processing was performed’ bit in the TSI to 1. If an error occurred in processing a script, the terminal shall set to 1 either the ‘Script processing failed before final
GENERATE AC’ in the TVR if the identifying tag of the failing script was '71' or the ‘Script processing failed after final GENERATE AC’ in the TVR if the tag was '72'.

Note: Annex E discusses TVR and TSI bit settings following script processing.

### 10.11  Completion

Purpose:

The completion function closes processing of a transaction.

Conditions of Execution:

The terminal always performs this function unless the transaction is terminated prematurely by error processing.

Sequence of Execution:

The completion function is always the last function in the transaction processing.
(Script processing may be performed after the completion function.)

Description:

The ICC indicates willingness to complete transaction processing by returning either a TC or an AAC to either the first or second GENERATE AC command issued by the terminal. If the terminal decides to go online, completion shall be done when the second GENERATE AC command is issued.

If the terminal is to perform CDA (as described in section 10.3), the terminal shall set the ‘CDA signature requested’ bit in the GENERATE AC command to 1.

See section 9 for additional information on the use of the GENERATE AC command.


## Part IV — Annexes


Annex A

Data Elements Dictionary

Table 33 defines those data elements that may be used for financial transaction interchange and their mapping onto data
objects and files. Table 34 lists the data elements in tag sequence.

The characters used in the “Format” column are described in section 4.3, Data Element Format Convention.

A1  Data Elements by Name

Name

Acquirer
Identifier

Additional
Terminal
Capabilities

Amount,
Authorised
(Binary)

Amount,
Authorised
(Numeric)

Description

Source

Format

Template

Tag

Length

Uniquely identifies the acquirer within each payment system

Terminal

n 6-11

Indicates the data input and output capabilities of the terminal

Authorised amount of the transaction
(excluding adjustments)

Authorised amount of the transaction
(excluding adjustments)

Terminal

Terminal

b

b

—

—

'9F01'

'9F40'

—

'81'

Terminal

n 12

—

'9F02'

Table 33:  Data Elements Dictionary

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Amount, Other
(Binary)

Secondary amount associated with the transaction representing a cashback amount

Terminal

b

Amount, Other
(Numeric)

Secondary amount associated with the transaction representing a cashback amount

Terminal

n 12

Amount,
Reference
Currency

Authorised amount expressed in the reference currency

Terminal

Application
Cryptogram

Cryptogram returned by the ICC in response of the GENERATE AC command

ICC

b

b

—

—

—

'9F04'

'9F03'

'9F3A'

'77' or '80'

'9F26'

Application
Currency Code

Indicates the currency in which the account is managed according to ISO 4217

ICC

n 3

'70' or '77'

'9F42'

ICC

n 1

'70' or '77'

'9F44'

Indicates the implied position of the decimal point from the right of the amount represented according to ISO 4217

Issuer or payment system specified data relating to the application

ICC

b

'70' or '77'

'9F05'

1-32

Date from which the application may be used

ICC

n 6

'70' or '77'

'5F25'

YYMMDD

Date after which application expires

ICC

n 6

'70' or '77'

'5F24'

YYMMDD

Application
Currency
Exponent

Application
Discretionary
Data

Application
Effective Date

Application
Expiration Date

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Application File
Locator (AFL)

Indicates the location (SFI, range of records) of the AEFs related to a given application

ICC

var.

'77' or '80'

'94'

var. up to 252

Application
Identifier (AID) – card

Application
Identifier (AID) – terminal

Application
Interchange
Profile

Application
Label

Application
Preferred Name

Identifies the application as described in
ISO/IEC 7816-5

ICC

Identifies the application as described in
ISO/IEC 7816-5

Terminal

Indicates the capabilities of the card to support specific functions in the application

Mnemonic associated with the AID according to ISO/IEC 7816-5

ICC

ICC

'61'

'4F'

5-16

—

'9F06'

5-16

'77' or '80'

'82'

'61' or 'A5'

'50'

1-16

b

b

b

ans with the special character limited to space

Preferred mnemonic associated with the AID

ICC

ans

'61' or 'A5'

'9F12'

1-16

A1 Data Elements by Name

Application
Primary Account
Number (PAN)

Application
Primary Account
Number (PAN)
Sequence
Number

Application
Priority
Indicator

Application
Reference
Currency

Application
Reference
Currency
Exponent

Name

Description

Source

Format

Template

Valid cardholder account number

ICC

'70' or '77'

cn var. up to

Tag

'5A'

Length

var. up to 10

Identifies and differentiates cards with the same PAN

ICC

n 2

'70' or '77'

'5F34'

Indicates the priority of a given application or group of applications in a directory

ICC

b

'61' or 'A5'

'87'

1-4 currency codes used between the terminal and the ICC when the Transaction Currency
Code is different from the Application
Currency Code; each code is 3 digits according to ISO 4217

Indicates the implied position of the decimal point from the right of the amount, for each of the 1-4 reference currencies represented according to ISO 4217

ICC

n 3

'70' or '77'

'9F3B'

2-8

ICC

n 1

'70' or '77'

'9F43'

1-4

A1 Data Elements by Name

Description

Source

Format

Template

Tag

Length

Name

Application
Selection
Indicator

Application
Template

Application
Transaction
Counter (ATC)

Application
Usage Control

For an application in the ICC to be supported by an application in the terminal, the
Application Selection Indicator indicates whether the associated AID in the terminal must match the AID in the card exactly, including the length of the AID, or only up to the length of the AID in the terminal

There is only one Application Selection
Indicator per AID supported by the terminal

Contains one or more data objects relevant to an application directory entry according to
ISO/IEC 7816-5

Counter maintained by the application in the
ICC (incrementing the ATC is managed by the
ICC)

Indicates issuer’s specified restrictions on the geographic usage and services allowed for the application

—

—

See format

Terminal

At the discretion of the terminal.
The data is not sent across the interface

ICC

ICC

ICC

ICC

b

b

b

b

b

'70'

'61'

var. up to 252

'77' or '80'

'9F36'

'70' or '77'

'9F07'

'70' or '77'

'9F08'

—

'9F09'

Application
Version Number

Version number assigned by the payment system for the application

Application
Version Number

Version number assigned by the payment system for the application

Terminal

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Authorisation
Code

Value generated by the authorisation authority for an approved transaction

Issuer

As defined by the
Payment
Systems

an 2

—

'89'

—

—

'8A'

—

4 or 8

Authorisation
Response Code

Authorisation
Response
Cryptogram
(ARPC)

Code that defines the disposition of a message

Issuer/
Terminal

Cryptogram generated by the issuer and used by the card to verify that the response came from the issuer.

Issuer

b

Bank Identifier
Code (BIC)

Uniquely identifies a bank as defined in ISO
9362.

ICC

var.

'BF0C' or
'73'

'5F54'

8 or 11

Card Risk
Management
Data Object
List 1 (CDOL1)

Card Risk
Management
Data Object
List 2 (CDOL2)

List of data objects (tag and length) to be passed to the ICC in the first GENERATE AC command

List of data objects (tag and length) to be passed to the ICC in the second GENERATE
AC command

ICC

b

'70' or '77'

'8C'

ICC

b

'70' or '77'

'8D'

var. up to 252

var. up to 252

A1 Data Elements by Name

Name

Card Status
Update (CSU)

Description

Source

Format

Template

Tag

Length

Contains data sent to the ICC to indicate whether the issuer approves or declines the transaction, and to initiate actions specified by the issuer. Transmitted to the card in Issuer
Authentication Data.

Issuer

b

—

—

Cardholder
Name

Indicates cardholder name according to
ISO 7813

Cardholder
Name Extended

Indicates the whole cardholder name when greater than 26 characters using the same coding convention as in ISO 7813

ICC

ans 2-26

'70' or '77'

'5F20'

2-26

ICC

ans 27-45

'70' or '77'

'9F0B'

27-45

Cardholder
Verification
Method (CVM)
List

Cardholder
Verification
Method (CVM)
Results

Identifies a method of verification of the cardholder supported by the application

ICC

b

'70' or '77'

'8E'

var. up to 252

Indicates the results of the last CVM performed

Terminal

b

—

'9F34'

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Certification
Authority Public
Key Check Sum

Certification
Authority Public
Key Exponent

Certification
Authority Public
Key Index

Certification
Authority Public
Key Index

Certification
Authority Public
Key Modulus

Command
Template

Cryptogram
Information
Data

A check value calculated on the concatenation of all parts of the Certification Authority
Public Key (RID, Certification Authority Public
Key Index, Certification Authority Public Key
Modulus, Certification Authority Public Key
Exponent) using SHA-1

Terminal

b

—

—

Value of the exponent part of the Certification
Authority Public Key

Terminal

Identifies the certification authority’s public key in conjunction with the RID

ICC

Identifies the certification authority’s public key in conjunction with the RID

Terminal

Value of the modulus part of the Certification
Authority Public Key

Terminal

Identifies the data field of a command message  Terminal

Indicates the type of cryptogram and the actions to be performed by the terminal

ICC

b

b

b

b

b

b

—

—

1 or 3

'70' or '77'

'8F'

—

'9F22'

—

—

NCA
(up to
248)

—

'83'

var.

'77' or '80'

'9F27'

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Data
Authentication
Code

An issuer assigned value that is retained by the terminal during the verification process of the Signed Static Application Data

Dedicated File
(DF) Name

Identifies the name of the DF as described in
ISO/IEC 7816-4

ICC

ICC

DDOL to be used for constructing the
INTERNAL AUTHENTICATE command if the
DDOL in the card is not present

Terminal

b

b

b

—

'9F45'

'6F'

'84'

5-16

—

—

var.

TDOL to be used for generating the TC Hash
Value if the TDOL in the card is not present

Terminal

b

—

—

var.

Identifies the name of a DF associated with a directory

ICC

b

'61'

'9D'

5-16

Issuer discretionary part of the directory according to ISO/IEC 7816-5

ICC

var.

'61'

'73'

var. up to 252

Default Dynamic
Data
Authentication
Data Object List
(DDOL)

Default
Transaction
Certificate Data
Object List
(TDOL)

Directory
Definition File
(DDF) Name

Directory
Discretionary
Template

A1 Data Elements by Name

Name

Dynamic Data
Authentication
Data Object List
(DDOL)

Enciphered
Personal
Identification
Number (PIN)
Data

File Control
Information
(FCI) Issuer
Discretionary
Data

File Control
Information
(FCI)
Proprietary
Template

File Control
Information
(FCI) Template

Description

Source

Format

Template

Tag

Length

List of data objects (tag and length) to be passed to the ICC in the INTERNAL
AUTHENTICATE command

ICC

b

'70' or '77'

'9F49'

up to

Transaction PIN enciphered at the PIN pad for online verification or for offline verification if the PIN pad and IFD are not a single integrated device

Terminal

b

—

—

Issuer discretionary part of the FCI

ICC

var.

'A5'

'BF0C'

var. up to 222

Identifies the data object proprietary to this specification in the FCI template according to
ISO/IEC 7816-4

ICC

var.

'6F'

'A5'

var.

Identifies the FCI template according to
ISO/IEC 7816-4

ICC

var.

—

'6F'

var. up to 252

ICC Dynamic
Number

Time-variant number generated by the ICC, to be captured by the terminal

ICC

b

—

'9F4C'

2-8

A1 Data Elements by Name

Name

Integrated
Circuit Card
(ICC) PIN
Encipherment
Public Key
Certificate

Integrated
Circuit Card
(ICC) PIN
Encipherment
Public Key
Exponent

Integrated
Circuit Card
(ICC) PIN
Encipherment
Public Key
Remainder

Integrated
Circuit Card
(ICC) Public Key
Certificate

Description

Source

Format

Template

Tag

Length

ICC PIN Encipherment Public Key certified by the issuer

ICC

b

'70' or '77'

'9F2D'

NI

ICC PIN Encipherment Public Key Exponent used for PIN encipherment

ICC

b

'70' or '77'

'9F2E'

1 or 3

Remaining digits of the ICC PIN
Encipherment Public Key Modulus

ICC

b

'70' or '77'

'9F2F'  NPE −
NI + 42

ICC Public Key certified by the issuer

ICC

b

'70' or '77'

'9F46'

NI

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Integrated
Circuit Card
(ICC) Public Key
Exponent

Integrated
Circuit Card
(ICC) Public Key
Remainder

Interface Device
(IFD) Serial
Number

ICC Public Key Exponent used for the verification of the Signed Dynamic Application
Data

ICC

b

'70' or '77'

'9F47'

1 to 3

Remaining digits of the ICC Public Key
Modulus

ICC

b

'70' or '77'

'9F48'

NIC −
NI + 42

Unique and permanent serial number assigned to the IFD by the manufacturer

Terminal

an 8

—

'9F1E'

International
Bank Account
Number (IBAN)

Uniquely identifies the account of a customer at a financial institution as defined in ISO
13616.

Issuer Action
Code - Default

Specifies the issuer’s conditions that cause a transaction to be rejected if it might have been approved online, but the terminal is unable to process the transaction online

Issuer Action
Code - Denial

Specifies the issuer’s conditions that cause the denial of a transaction without attempt to go online

Issuer Action
Code - Online

Specifies the issuer’s conditions that cause a transaction to be transmitted online

ICC

var.

'BF0C' or
'73'

'5F53'  Var. up

to 34

ICC

b

'70' or '77'

'9F0D'

ICC

ICC

b

b

'70' or '77'

'9F0E'

'70' or '77'

'9F0F'

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Issuer
Application Data

Contains proprietary application data for transmission to the issuer in an online transaction

Issuer
Authentication
Data

Issuer Code
Table Index

Data sent to the ICC for online issuer authentication

Indicates the code table according to
ISO/IEC 8859 for displaying the Application
Preferred Name

Issuer Country
Code

Indicates the country of the issuer according to
ISO 3166

Issuer Country
Code (alpha2 format)

Issuer Country
Code (alpha3 format)

Issuer
Identification
Number (IIN)

Indicates the country of the issuer as defined in ISO 3166 (using a 2 character alphabetic code)

Indicates the country of the issuer as defined in ISO 3166 (using a 3 character alphabetic code)

The number that identifies the major industry and the card issuer and that forms the first part of the Primary Account Number (PAN)

ICC

Issuer

b

b

'77' or '80'

'9F10'

var. up to 32

—

'91'

8-16

ICC

n 2

'A5'

'9F11'

ICC

n 3

'70' or '77'

'5F28'

ICC

a 2

'BF0C' or
'73'

'5F55'

ICC

a 3

'BF0C' or
'73'

'5F56'

ICC

n 6

'BF0C' or
'73'

'42'

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Issuer Public
Key Certificate

Issuer public key certified by a certification authority

Issuer Public
Key Exponent

Issuer public key exponent used for the verification of the Signed Static Application
Data and the ICC Public Key Certificate

Issuer Public
Key Remainder

Remaining digits of the Issuer Public Key
Modulus

Issuer Script
Command

Issuer Script
Identifier

Issuer Script
Results

Issuer Script
Template 1

Issuer Script
Template 2

Issuer URL

Contains a command for transmission to the
ICC

Identification of the Issuer Script

Indicates the result of the terminal script processing

Terminal

Contains proprietary issuer data for transmission to the ICC before the second
GENERATE AC command

Contains proprietary issuer data for transmission to the ICC after the second
GENERATE AC command

Issuer

Issuer

ICC

ICC

ICC

Issuer

Issuer

b

b

b

b

b

b

b

b

'70' or '77'

'90'

NCA

'70' or '77'

'9F32'

1 to 3

'70' or '77'

'92'

'71' or '72'

'86'

NI −
NCA +

var. up to 261

'71' or '72'

'9F18'

—

—

—

var.

'71'

var.

—

'72'

var.

The URL provides the location of the Issuer’s
Library Server on the Internet.

ICC

ans

'BF0C' or
'73'

'5F50'

var.

A1 Data Elements by Name

Name

Language
Preference

Last Online
Application
Transaction
Counter (ATC)
Register

Log Entry

Log Format

Lower
Consecutive
Offline Limit

Description

Source

Format

Template

Tag

Length

1-4 languages stored in order of preference, each represented by 2 alphabetical characters according to ISO 639

Note: EMVCo strongly recommends that cards be personalised with data element '5F2D' coded in lowercase, but that terminals accept the data element whether it is coded in upper or lower case.

ATC value of the last transaction that went online

Provides the SFI of the Transaction Log file and its number of records

List (in tag and length format) of data objects representing the logged data elements that are passed to the terminal when a transaction log record is read

Issuer-specified preference for the maximum number of consecutive offline transactions for this ICC application allowed in a terminal with online capability

ICC

an 2

'A5'

'5F2D'

2-8

ICC

b

—

'9F13'

ICC

ICC

b

b

'BF0C' or
'73'

'9F4D'

—

'9F4F'

var.

ICC

b

'70' or '77'

'9F14'

A1 Data Elements by Name

Name

Maximum
Target
Percentage to be used for Biased
Random
Selection

Merchant
Category Code

Description

Source

Format

Template

Tag

Length

Value used in terminal risk management for random transaction selection

Terminal

—

—

—

—

Classifies the type of business being done by the merchant, represented according to
ISO 8583:1993 for Card Acceptor Business
Code

Terminal

n 4

—

'9F15'

Merchant
Identifier

When concatenated with the Acquirer
Identifier, uniquely identifies a given merchant

Terminal

ans 15

Merchant Name and Location

Indicates the name and location of the merchant

Message Type

Indicates whether the batch data capture record is a financial record or advice

Personal
Identification
Number (PIN)
Pad Secret Key

Secret key of a symmetric algorithm used by the PIN pad to encipher the PIN and by the card reader to decipher the PIN if the PIN pad and card reader are not integrated

Terminal

ans

Terminal

n 2

Terminal

—

—

—

—

—

'9F16'

'9F4E'

var.

—

—

—

Personal
Identification
Number (PIN)
Try Counter

Number of PIN tries remaining

ICC

b

—

'9F17'

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Point-of-Service
(POS) Entry
Mode

Indicates the method by which the PAN was entered, according to the first two digits of the
ISO 8583:1987 POS Entry Mode

Processing
Options Data
Object List
(PDOL)

Contains a list of terminal resident data objects (tags and lengths) needed by the ICC in processing the GET PROCESSING OPTIONS command

Proprietary
Authentication
Data

Contains issuer data for transmission to the card in the Issuer Authentication Data of an online transaction.17

Response
Message
Template
Format 1

Response
Message
Template
Format 2

Contains the data objects (without tags and lengths) returned by the ICC in response to a command

Contains the data objects (with tags and lengths) returned by the ICC in response to a command

Terminal

n 2

—

'9F39'

ICC

Issuer

b

b

'A5'

'9F38'

var.

—

—

var. up to 8

ICC

var.

—

'80'

var.

ICC

var.

—

'77'

var.

Service Code

Service code as defined in ISO/IEC 7813 for track 1 and track 2

ICC

n 3

'70' or '77'

'5F30'

17 For a cryptogram defined by the Common Core Definitions with a Cryptogram Version of '4', the Proprietary Authentication Data element shall be 0 bytes long. The only Cryptogram Version currently defined for the Common Core Definitions is '4'.

A1 Data Elements by Name

Description

Source

Format

Template

Tag

Length

Name

Short File
Identifier (SFI)

Identifies the SFI to be used in the commands related to a given AEF or DDF. The SFI data object is a binary field with the three high order bits set to zero.

Signed Dynamic
Application Data

Digital signature on critical application parameters for DDA or CDA

Signed Static
Application Data

Digital signature on critical application parameters for SDA

Static Data
Authentication
Tag List

List of tags of primitive data objects defined in this specification whose value fields are to be included in the Signed Static or Dynamic
Application Data

ICC

ICC

ICC

b

b

b

'A5'

'88'

—

'9F4B'

NIC

'70' or '77'

'93'

NI

ICC

—

'70' or '77'

'9F4A'

var.

Target
Percentage to be
Used for Random
Selection

Value used in terminal risk management for random transaction selection

Terminal

—

—

—

—

A1 Data Elements by Name

Name

Terminal Action
Code - Default

Description

Source

Format

Template

Tag

Length

Specifies the acquirer’s conditions that cause a transaction to be rejected if it might have been approved online, but the terminal is unable to process the transaction online

Terminal

b

—

—

Terminal Action
Code - Denial

Specifies the acquirer’s conditions that cause the denial of a transaction without attempt to go online

Terminal

Terminal Action
Code - Online

Specifies the acquirer’s conditions that cause a transaction to be transmitted online

Terminal

Terminal
Capabilities

Indicates the card data input, CVM, and security capabilities of the terminal

Terminal

b

b

b

Terminal
Country Code

Indicates the country of the terminal, represented according to ISO 3166

Terminal

n 3

Terminal Floor
Limit

Indicates the floor limit in the terminal in conjunction with the AID

Terminal

b

Terminal
Identification

Designates the unique location of a terminal at a merchant

Terminal

an 8

—

—

—

'9F33'

'9F1A'

'9F1B'

'9F1C'

—

—

—

—

—

—

Terminal Risk
Management
Data

Terminal Type

Application-specific value used by the card for risk management purposes

Terminal

b

'9F1D'

1-8

Indicates the environment of the terminal, its communications capability, and its operational control

Terminal

n 2

—

'9F35'

A1 Data Elements by Name

Name

Terminal
Verification
Results

Threshold Value for Biased
Random
Selection

Track 1
Discretionary
Data

Track 2
Discretionary
Data

Description

Source

Format

Template

Tag

Length

Status of the different functions as seen from the terminal

Terminal

b

—

'95'

Value used in terminal risk management for random transaction selection

Terminal

—

—

—

—

Discretionary part of track 1 according to
ISO/IEC 7813

Discretionary part of track 2 according to
ISO/IEC 7813

ICC

ans

'70' or '77'

'9F1F'

var.

ICC

cn

'70' or '77'

'9F20'

var.

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Track 2
Equivalent Data

Contains the data elements of track 2 according to ISO/IEC 7813, excluding start sentinel, end sentinel, and Longitudinal
Redundancy Check (LRC), as follows:

Primary Account Number

Field Separator (Hex 'D')

Expiration Date (YYMM)

Service Code

Discretionary Data (defined by individual payment systems)

Pad with one Hex 'F' if needed to ensure whole bytes

ICC

b

'70' or '77'

'57'

var. up to 19

n, var. up to 19

b

n 4

n 3

n, var.

b

Transaction
Amount

Clearing amount of the transaction, including tips and other adjustments

Terminal

n 12

—

—

Transaction
Certificate Data
Object List
(TDOL)

Transaction
Certificate (TC)
Hash Value

List of data objects (tag and length) to be used by the terminal in generating the TC Hash
Value

ICC

b

'70' or '77'

'97'

var. up to 252

Result of a hash function specified in Book 2,
Annex B3.1

Terminal

b

—

'98'

A1 Data Elements by Name

Name

Description

Source

Format

Template

Tag

Length

Transaction
Currency Code

Indicates the currency code of the transaction according to ISO 4217

Terminal

n 3

Transaction
Currency
Exponent

Indicates the implied position of the decimal point from the right of the transaction amount represented according to ISO 4217

Terminal

n 1

Transaction Date  Local date that the transaction was authorised  Terminal

n 6

Data entered by the cardholder for the purpose of the PIN verification

Terminal

b

YYMMDD

—

—

—

—

'5F2A'

'5F36'

'9A'

'99'

var.

Transaction
Personal
Identification
Number (PIN)
Data

Transaction
Reference
Currency Code

Transaction
Reference
Currency
Conversion

Transaction
Reference
Currency
Exponent

Code defining the common currency used by the terminal in case the Transaction Currency
Code is different from the Application
Currency Code

Factor used in the conversion from the
Transaction Currency Code to the Transaction
Reference Currency Code

Indicates the implied position of the decimal point from the right of the transaction amount, with the Transaction Reference Currency Code represented according to ISO 4217

Terminal

n 3

—

'9F3C'

Terminal

n 8

—

—

Terminal

n 1

—

'9F3D'

A1 Data Elements by Name

Name

Transaction
Sequence
Counter

Transaction
Status
Information

Transaction
Time

Transaction
Type

Description

Source

Format

Template

Tag

Length

Counter maintained by the terminal that is incremented by one for each transaction

Terminal

n 4-8

—

'9F41'

2-4

Indicates the functions performed in a transaction

Terminal

b

—

'9B'

Local time that the transaction was authorised  Terminal

n 6

—

'9F21'

Indicates the type of financial transaction, represented by the first two digits of
ISO 8583:1987 Processing Code

HHMMSS

Terminal

n 2

—

'9C'

Unpredictable
Number

Value to provide variability and uniqueness to the generation of a cryptogram

Terminal

Upper
Consecutive
Offline Limit

Issuer-specified preference for the maximum number of consecutive offline transactions for this ICC application allowed in a terminal without online capability

ICC

b

b

—

'9F37'

'70' or '77'

'9F23'

A1 Data Elements by Name

When the length defined for the data object is greater than the length of the actual data, the following rules apply:
•  A data element in format n is right justified and padded with leading hexadecimal zeroes.
•  A data element in format cn is left justified and padded with trailing hexadecimal 'F's.
•  A data element in format a, an, or ans is left justified and padded with trailing hexadecimal zeroes.

When data is moved from one entity to another (for example, card to terminal), it shall always be passed in order from high order to low order, regardless of how it is internally stored. The same rule applies when concatenating data.

Note:  Data that can occur in template '70' or '77' can never occur in both.

A2 Data Elements by Tag

A2  Data Elements by Tag

Name

Issuer Identification Number (IIN)

Application Identifier (AID) - card

Application Label

Track 2 Equivalent Data

Application Primary Account Number (PAN)

Cardholder Name

Application Expiration Date

Application Effective Date

Issuer Country Code

Transaction Currency Code

Language Preference

Service Code

Application Primary Account Number (PAN)
Sequence Number

Transaction Currency Exponent

Issuer URL

Template

'BF0C' or '73'

'61'

'61' or 'A5'

'70' or '77'

'70' or '77'

Tag

'42'

'4F'

'50'

'57'

'5A'

'70' or '77'

'5F20'

'70' or '77'

'5F24'

'70' or '77'

'5F25'

'70' or '77'

'5F28'

—

'A5'

'5F2A'

'5F2D'

'70' or '77'

'5F30'

'70' or '77'

'5F34'

—

'5F36'

'BF0C' or '73'

'5F50'

International Bank Account Number (IBAN)

'BF0C' or '73'

'5F53'

Bank Identifier Code (BIC)

'BF0C' or '73'

'5F54'

Issuer Country Code (alpha2 format)

'BF0C' or '73'

'5F55'

Issuer Country Code (alpha3 format)

'BF0C' or '73'

'5F56'

Application Template

File Control Information (FCI) Template

'70' or '77'

—

'61'

'6F'

Table 34:  Data Elements Tags

A2 Data Elements by Tag

Name

Template

Tag

Issuer Script Template 1

Issuer Script Template 2

Directory Discretionary Template

Response Message Template Format 2

Response Message Template Format 1

Amount, Authorised (Binary)

—

—

'61'

—

—

—

Application Interchange Profile

'77' or '80'

Command Template

Dedicated File (DF) Name

Issuer Script Command

Application Priority Indicator

Short File Identifier (SFI)

Authorisation Code

Authorisation Response Code

—

'6F'

'71' or '72'

'61' or 'A5'

'A5'

—

—

Card Risk Management Data Object List 1 (CDOL1)

'70' or '77'

Card Risk Management Data Object List 2 (CDOL2)

'70' or '77'

Cardholder Verification Method (CVM) List

Certification Authority Public Key Index

Issuer Public Key Certificate

Issuer Authentication Data

Issuer Public Key Remainder

Signed Static Application Data

Application File Locator (AFL)

Terminal Verification Results

'70' or '77'

'70' or '77'

'70' or '77'

—

'70' or '77'

'70' or '77'

'77' or '80'

—

Transaction Certificate Data Object List (TDOL)

'70' or '77'

Transaction Certificate (TC) Hash Value

Transaction Personal Identification Number (PIN)
Data

—

—

'71'

'72'

'73'

'77'

'80'

'81'

'82'

'83'

'84'

'86'

'87'

'88'

'89'

'8A'

'8C'

'8D'

'8E'

'8F'

'90'

'91'

'92'

'93'

'94'

'95'

'97'

'98'

'99'

A2 Data Elements by Tag

Name

Template

Transaction Date

Transaction Status Information

Transaction Type

Directory Definition File (DDF) Name

Acquirer Identifier

Amount, Authorised (Numeric)

Amount, Other (Numeric)

Amount, Other (Binary)

Application Discretionary Data

Application Identifier (AID) - terminal

Application Usage Control

Application Version Number

Application Version Number

Cardholder Name Extended

Issuer Action Code - Default

Issuer Action Code - Denial

Issuer Action Code - Online

Issuer Application Data

Issuer Code Table Index

Application Preferred Name

Last Online Application Transaction Counter (ATC)
Register

—

—

—

'61'

—

—

—

—

Tag

'9A'

'9B'

'9C'

'9D'

'9F01'

'9F02'

'9F03'

'9F04'

'70' or '77'

'9F05'

—

'9F06'

'70' or '77'

'9F07'

'70' or '77'

'9F08'

—

'9F09'

'70' or '77'

'9F0B'

'70' or '77'

'9F0D'

'70' or '77'

'9F0E'

'70' or '77'

'9F0F'

'77' or '80'

'9F10'

'A5'

'9F11'

'61' or 'A5'

'9F12'

—

'9F13'

Lower Consecutive Offline Limit

'70' or '77'

'9F14'

Merchant Category Code

Merchant Identifier

Personal Identification Number (PIN) Try Counter

—

—

—

'9F15'

'9F16'

'9F17'

Issuer Script Identifier

'71' or '72'

'9F18'

A2 Data Elements by Tag

Name

Template

Tag

Terminal Country Code

Terminal Floor Limit

Terminal Identification

Terminal Risk Management Data

Interface Device (IFD) Serial Number

Track 1 Discretionary Data

Track 2 Discretionary Data

Transaction Time

Certification Authority Public Key Index

Upper Consecutive Offline Limit

Application Cryptogram

Cryptogram Information Data

—

—

—

—

—

'9F1A'

'9F1B'

'9F1C'

'9F1D'

'9F1E'

'70' or '77'

'9F1F'

'70' or '77'

'9F20'

—

—

'9F21'

'9F22'

'70' or '77'

'9F23'

'77' or '80'

'9F26'

'77' or '80'

'9F27'

ICC PIN Encipherment Public Key Certificate

'70' or '77'

'9F2D'

ICC PIN Encipherment Public Key Exponent

'70' or '77'

'9F2E'

ICC PIN Encipherment Public Key Remainder

'70' or '77'

'9F2F'

Issuer Public Key Exponent

'70' or '77'

'9F32'

Terminal Capabilities

Cardholder Verification Method (CVM) Results

Terminal Type

—

—

—

'9F33'

'9F34'

'9F35'

Application Transaction Counter (ATC)

'77' or '80'

'9F36'

Unpredictable Number

Processing Options Data Object List (PDOL)

Point-of-Service (POS) Entry Mode

Amount, Reference Currency

—

'A5'

—

—

'9F37'

'9F38'

'9F39'

'9F3A'

Application Reference Currency

'70' or '77'

'9F3B'

Transaction Reference Currency Code

Transaction Reference Currency Exponent

Additional Terminal Capabilities

Transaction Sequence Counter

—

—

—

—

'9F3C'

'9F3D'

'9F40'

'9F41'

A2 Data Elements by Tag

Name

Application Currency Code

Template

Tag

'70' or '77'

'9F42'

Application Reference Currency Exponent

'70' or '77'

'9F43'

Application Currency Exponent

Data Authentication Code

ICC Public Key Certificate

ICC Public Key Exponent

ICC Public Key Remainder

Dynamic Data Authentication Data Object List
(DDOL)

'70' or '77'

'9F44'

—

'9F45'

'70' or '77'

'9F46'

'70' or '77'

'9F47'

'70' or '77'

'9F48'

'70' or '77'

'9F49'

Static Data Authentication Tag List

'70' or '77'

'9F4A'

Signed Dynamic Application Data

ICC Dynamic Number

Log Entry

Merchant Name and Location

Log Format

File Control Information (FCI) Proprietary Template

File Control Information (FCI) Issuer Discretionary
Data

—

—

'9F4B'

'9F4C'

'BF0C' or '73'

'9F4D'

—

—

'6F'

'A5'

'9F4E'

'9F4F'

'A5'

'BF0C'

A2 Data Elements by Tag

Annex B

Rules for BER-TLV Data Objects

As defined in ISO/IEC 8825, a BER-TLV data object consists of 2-3 consecutive fields:
•  The tag field (T) consists of one or more consecutive bytes. It indicates a class,

a type, and a number (see Table 35). The tag field of the data objects described in this specification is coded on one or two bytes.

•  The length field (L) consists of one or more consecutive bytes. It indicates the
length of the following field. The length field of the data objects described in this specification is coded on one or two bytes.

•  The value field (V) indicates the value of the data object. If L = '00', the value

field is not present.

A BER-TLV data object belongs to one of the following two categories:
•  A primitive data object where the value field contains a data element for

financial transaction interchange.

•  A constructed data object where the value field contains one or more primitive
or constructed data objects. The value field of a constructed data object is called a template.

The coding of BER-TLV data objects is defined as follows.

B1 Coding of the Tag Field of BER-TLV Data Objects

B1  Coding of the Tag Field of BER-TLV Data

Objects

Table 35 describes the first byte of the tag field of a BER-TLV data object:

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

  Universal class

Application class

Context-specific class

Private class

Primitive data object

Constructed data object

1  See subsequent bytes

Any other value <31

Tag number

Table 35:  Tag Field Structure (First Byte) BER-TLV

According to ISO/IEC 8825, Table 36 defines the coding rules of the subsequent bytes of a BER-TLV tag when tag numbers ≥ 31 are used (that is, bits b5 - b1 of the first byte equal '11111').

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

Another byte follows

Last tag byte

Any value > 0

(Part of) tag number

Table 36:  Tag Field Structure (Subsequent Bytes) BER-TLV

Before, between, or after TLV-coded data objects, '00' or 'FF' bytes without any meaning may occur (for example, due to erased or modified TLV-coded data objects).

B2 Coding of the Length Field of BER-TLV Data Objects

The tag field of a BER-TLV data object is coded according to the following rules:
•  The following application class templates defined in ISO/IEC 7816 apply:

'61' and '6F'.

•  The following range of application class templates is defined in Part II:  '70' to
'7F'. The meaning is then specific to the context of an application according to this specification. Tags '78', '79', '7D', and '7E' are defined in ISO/IEC 7816-6 and are not used in this specification.

•  The application class data objects defined in ISO/IEC 7816 and described in

Part II are used according to the ISO/IEC 7816 definition.

•  Context-specific class data objects are defined in the context of this
specification or in the context of the template in which they appear.

•  The coding of primitive context-specific class data objects in the ranges '80' to

'9E' and '9F00' to '9F4F' is reserved for this specification.

•  The coding of primitive context-specific class data objects in the range '9F50'

to '9F7F' is reserved for the payment systems.

•  The coding of primitive and constructed private class data objects is left to the

discretion of the issuer.

B2  Coding of the Length Field of BER-TLV Data

Objects

When bit b8 of the most significant byte of the length field is set to 0, the length field consists of only one byte. Bits b7 to b1 code the number of bytes of the value field. The length field is within the range 1 to 127.

When bit b8 of the most significant byte of the length field is set to 1, the subsequent bits b7 to b1 of the most significant byte code the number of subsequent bytes in the length field. The subsequent bytes code an integer representing the number of bytes in the value field. Two bytes are necessary to express up to 255 bytes in the value field.

B3 Coding of the Value Field of Data Objects

B3  Coding of the Value Field of Data Objects

A data element is the value field (V) of a primitive BER-TLV data object. A data element is the smallest data field that receives an identifier (a tag).

A primitive data object is structured as illustrated in Figure 12:

Tag (T)

Length (L)

Value (V)

Figure 12:  Primitive BER-TLV Data Object (Data Element)

A constructed BER-TLV data object consists of a tag, a length, and a value field composed of one or more BER-TLV data objects. A record in an AEF governed by this specification is a constructed BER-TLV data object. A constructed data object is structured as illustrated in Figure 13:

Tag
(T)

Length
(L)

Primitive or constructed
BER-TLV data object number 1

...

Primitive or constructed
BER-TLV data object number n

Figure 13:  Constructed BER-TLV Data Object

Annex C

Coding of Data Elements Used in

Transaction Processing

This annex provides the coding for dynamic card data elements and specific data elements used to control the transaction flow in the terminal or to record the status of processing for the transaction. In the tables:
•  A ‘1’ means that if that bit has the value 1, the corresponding ‘Meaning’

applies.

•  An ‘x’ means that the bit does not apply.

Data (bytes or bits) indicated as RFU shall be set to 0.

C1 Application Interchange Profile

C1  Application Interchange Profile

AIP Byte 1 (Leftmost)

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  RFU

x

SDA supported

x  DDA supported

x  Cardholder verification is

supported

x  Terminal risk management is to

be performed

x

Issuer authentication is supported 18

x  RFU

1  CDA supported

AIP Byte 2 (Rightmost)

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  RFU

x  RFU

x  RFU

x  RFU

x  RFU

x  RFU

x  RFU

0  RFU

Table 37:  Application Interchange Profile

18 When this bit is set to 1, Issuer Authentication using the EXTERNAL
AUTHENTICATE command is supported

C2 Application Usage Control

C2  Application Usage Control

Application Usage Control Byte 1 (Leftmost)

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  Valid for domestic cash

transactions

x  Valid for international cash

transactions

x  Valid for domestic goods

x  Valid for international goods

x  Valid for domestic services

x  Valid for international services

x  Valid at ATMs

1  Valid at terminals other than

ATMs

Application Usage Control Byte 2 (Rightmost)

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  Domestic cashback allowed

x

International cashback allowed

x  RFU

x  RFU

x  RFU

x  RFU

x  RFU

0  RFU

Table 38:  Application Usage Control

C3 Cardholder Verification Rule Format

C3  Cardholder Verification Rule Format

CV Rule Byte 1 (Leftmost):  Cardholder Verification Method (CVM) Codes

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

RFU

Fail cardholder verification if this
CVM is unsuccessful

Apply succeeding CV Rule if this
CVM is unsuccessful

0  Fail CVM processing

1  Plaintext PIN verification

performed by ICC

0  Enciphered PIN verified online

performed by ICC and signature
(paper)

0  Enciphered PIN verification

performed by ICC

1  Enciphered PIN verification

performed by ICC and signature
(paper)

x  Values in the range 000110-011101 reserved for future use by this specification

0  Signature (paper)

1  No CVM required

x  Values in the range 100000-101111

reserved for use by the individual payment systems

x

x

x

x  Values in the range 110000-111110 reserved for use by the issuer

1  This value is not available for use

Table 39:  CVM Codes

C3 Cardholder Verification Rule Format

CV Rule Byte 2 (Rightmost):  Cardholder Verification Method (CVM) Condition
Codes

Value

Meaning

'00'

'01'

'02'

'03'

'04'

'05'

'06'

'07'

'08'

Always

If unattended cash

If not unattended cash and not manual cash and not purchase with cashback

If terminal supports the CVM 19

If manual cash

If purchase with cashback

If transaction is in the application currency 20 and is under X value (see section 10.5 for a discussion of “X”)

If transaction is in the application currency and is over X value

If transaction is in the application currency and is under Y value
(see section 10.5 for a discussion of “Y”)

'09'

If transaction is in the application currency and is over Y value

'0A' - '7F'  RFU

'80' - 'FF'  Reserved for use by individual payment systems

Table 40:  CVM Condition Codes

Note: For Condition Codes '01', '04', and '05', please refer to EMVCo General Bulletin
No. 14 - Migration Schedule for New CVM Condition Codes.

19 In the case of offline PIN CVM, this means ‘If offline PIN pad present’. In the case of online PIN CVM, this means ‘If online PIN pad present’.

20 That is, Transaction Currency Code = Application Currency Code.

C4 Issuer Code Table Index

C4

Issuer Code Table Index

Value

Refers to

'01'

'02'

'03'

'04'

'05'

'06'

'07'

'08'

'09'

'10'

Part 1 of ISO/IEC 8859

Part 2 of ISO/IEC 8859

Part 3 of ISO/IEC 8859

Part 4 of ISO/IEC 8859

Part 5 of ISO/IEC 8859

Part 6 of ISO/IEC 8859

Part 7 of ISO/IEC 8859

Part 8 of ISO/IEC 8859

Part 9 of ISO/IEC 8859

Part 10 of ISO/IEC 8859

Table 41:  Issuer Code Table Index

C5 Terminal Verification Results

C5  Terminal Verification Results

TVR Byte 1: (Leftmost)

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  Offline data authentication was not

performed

SDA failed

ICC data missing

x

x

x  Card appears on terminal exception

file 21

x  DDA failed

x  CDA failed

x  RFU

0  RFU

TVR Byte 2:

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

ICC and terminal have different application versions

x  Expired application

x  Application not yet effective

x  Requested service not allowed for

card product

x  New card

x  RFU

x  RFU

0  RFU

Table 42:  Terminal Verification Results

21 There is no requirement in this specification for an exception file, but it is recognised that some terminals may have this capability.

C5 Terminal Verification Results

TVR Byte 3:

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  Cardholder verification was not

successful

x  Unrecognised CVM

x  PIN Try Limit exceeded

x  PIN entry required and PIN pad not present or not working

x  PIN entry required, PIN pad

present, but PIN was not entered

x  Online PIN entered

x  RFU

0  RFU

TVR Byte 4:

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  Transaction exceeds floor limit

x  Lower consecutive offline limit

exceeded

x  Upper consecutive offline limit

exceeded

x  Transaction selected randomly for

online processing

x  Merchant forced transaction online

x  RFU

x  RFU

0  RFU

C5 Terminal Verification Results

TVR Byte 5 (Rightmost):

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  Default TDOL used

x

x

x

Issuer authentication failed

Script processing failed before final
GENERATE AC

Script processing failed after final
GENERATE AC

x  RFU

x  RFU

x  RFU

0  RFU

C6 Transaction Status Information

C6  Transaction Status Information

TSI Byte 1 (Leftmost):

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  Offline data authentication was

performed

x  Cardholder verification was

performed

x  Card risk management was

performed

x

Issuer authentication was performed

x  Terminal risk management was

performed

x

Script processing was performed

x  RFU

0  RFU

TSI Byte 2 (Rightmost):

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x

x  RFU

x  RFU

x  RFU

x  RFU

x  RFU

x  RFU

x  RFU

0  RFU

Table 43:  Transaction Status Information

Annex D

Transaction Log Information

D1  Purpose

Provide support for accessing a transaction log file by special devices.

D2  Conditions of Execution

This optional function is intended to be executed by special devices.

D3  Sequence of Execution

This function may be executed after Application Selection.

D4 Description

D4  Description

To get the Transaction Log information, the two following data elements are used: Log Entry and Log Format.

Table 44 describes the format of the Log Entry data element (tag '9F4D'):

Byte  Format  Length

Value

b

b

SFI containing the cyclic transaction log file

Maximum number of records in the transaction log file

Table 44:  Log Entry

Devices that read the transaction log use the Log Entry data element to determine the location (SFI) and the maximum number of transaction log records.

The SFI shall be in the range 11 to 30.

The Transaction Log records shall be accessible using the READ RECORD command as specified in section 6.5.11. The file is a cyclic file as defined in
ISO/IEC 7816-4. Record #1 is the most recent transaction. Record #2 is the next prior transaction, etc.

The Transaction Log records shall not be designated in the Application File
Locator. Each record is a concatenation of the values identified in the Log Format data element. The records in the file shall not contain the Application
Elementary File (AEF) Data Template (tag '70').

The Log Format and the Transaction Log records shall remain accessible when the application is blocked.

To read the transaction log information, the special device uses the following steps:
•  Perform Application Selection and retrieve the Log Entry data element

located in the FCI Issuer Discretionary Data. If the Log Entry data element is not present, the application does not support the Transaction Log function.

•

•

Issue a GET DATA command to retrieve the Log Format data element.

Issue READ RECORD commands to read the Transaction Log records.

D5 Example

D5  Example

Note that the following data elements are shown for example purposes only.

A Log Entry data element equal to '0F14' indicates that the transaction log file is located in SFI 15 ('0F') and contains a maximum of 20 records ('14').

A Log Format data element equal to '9A039F21035F2A029F02069F4E149F3602'
indicates that the transaction log records have the following content:

Data Content

Transaction Date

Transaction Time

Transaction Currency Code

Amount, Authorised

Merchant Name and Location

Application Transaction Counter

Tag

'9A'

'9F21'

'5F2A'

'9F02'

'9F4E'

'9F36'

Length

Table 45:  Example of Log Format

In Table 45, lengths and tags are shown for clarity. They do not appear in the log record which is the concatenation of values (no TLV coding).

Data elements listed in the Log Format may come from the terminal and the card. Terminal data elements such as Merchant Name and Location might have been passed to the card in the PDOL or CDOL data.

D5 Example

Annex E

TVR and TSI Bit Settings Following

Script Processing

Four possible scenarios can occur when processing a script. These scenarios are described below, together with the expected results in terms of the setting of the appropriate TVR bits, the TSI bit, and the Issuer Script Results.

In the following descriptions:

•

•

“TVR bits” refers to TVR byte 5 bit 6 and bit 5 (depending on whether it is a tag '71' and/or tag '72' script) as defined in Table 42.

“TSI bit” refers to TSI byte 1 bit 3 as defined in Table 43.

The Issuer Script Results are defined in Book 4, Annex A5.

E1  Scenarios

Scenario 1

A script is received, it parses correctly, the commands are sent to the card, and the card returns '9000', '62xx', or '63xx' to all commands received.

In this scenario the terminal:
•  shall set the TSI bit
•  shall not set the TVR bits
•  shall set the first byte of the Issuer Script Results to '2x', ‘Script processing

successful’.

E1 Scenarios

Scenario 2

A script is received, it parses correctly, the commands are sent to the card, but the card does not return '9000', '62xx', or '63xx' to one of the commands received.

In this scenario the terminal:
•  shall set the TSI bit
•  shall set the appropriate TVR bit(s)
•  shall set the first byte of the Issuer Script Results to '1x', ‘Script processing

failed’

•  shall send no further commands from that script to the card, even if they

exist.

Scenario 3

A script is received, it does not parse correctly, and so no commands are sent to the card.

In this scenario the terminal:
•  shall set the TSI bit
•  shall set the appropriate TVR bit(s)
•  shall set the first byte of the Issuer Script Results to '00', ‘Script not

performed’.

Scenario 4

No script is received. In this scenario the terminal shall set neither the TSI bit nor the TVR bit(s).

In this event there will be no Issuer Script Results.

E2 Additional Information

E2  Additional Information

It is possible, but not recommended, that commands may be sent to the card ‘on the fly’ as a script is parsed. In this event:

•

•

If a parsing error occurs before any commands are sent to the card, the terminal shall set the first byte of the Issuer Script Results to '00' and shall set the appropriate TVR bits and the TSI bit.

If a parsing error occurs after any command has been sent to the card, the terminal shall set the first byte of the Issuer Script Results to '1x', and shall set the appropriate TVR bits and the TSI bit.

If more than one script is received, the terminal:
•  shall set the TSI bit
•  shall set the TVR bit(s) (as described in Scenarios 2 and 3) if any error occurs
•  shall set the Issuer Script Results as described in Scenarios 1 through 3 for

each script on a script-by-script basis

•  shall process all Issuer scripts

E2 Additional Information

Annex F

Status Words Returned in

EXTERNAL AUTHENTICATE

The terminal shall issue an EXTERNAL AUTHENTICATE command to the card only if the card indicates in byte 1 bit 3 of the AIP that it supports issuer authentication using the EXTERNAL AUTHENTICATE command.

The terminal shall issue only one EXTERNAL AUTHENTICATE command to the card during a transaction. As stated in section 10.9, there is a complementary card requirement to this which states that the card shall return status '6985',
‘Command Not Supported’, to the second and any subsequent EXTERNAL
AUTHENTICATE commands received during the transaction.

Table 46 explains various status values the terminal may receive in response to
the (first) EXTERNAL AUTHENTICATE command issued to the card, and the action the terminal shall take as a result.

Status

Explanation

Terminal Action

'9000'

Issuer authentication was successful.

The terminal shall continue with the transaction.

'6300' or any other status except '6985'
and '9000'

'6985'

Issuer authentication failed.

The terminal shall set the ‘Issuer authentication failed’ bit in the
TVR to 1, and continue with the transaction.

Issuer authentication failed and the card is in an error state (it has indicated in the AIP that it supports EXTERNAL
AUTHENTICATE, but in the status returned that it does not).

This condition should never occur;
in the event that it does, the behaviour of the terminal is indeterminate and it shall either terminate the transaction OR set the ‘Issuer authentication failed’ bit in the TVR to 1, and continue with the transaction.

Table 46:  Terminal Action After (First) EXTERNAL AUTHENTICATE Response

Annex F   Status Words Returned in EXTERNAL AUTHENTICATE


## Part V — Common Core Definitions


Introduction

This Part describes an optional extension to this Book, to be used when implementing the Common Core Definitions (CCD).

These Common Core Definitions specify a minimum common set of card application implementation options, card application behaviours, and data element definitions sufficient to accomplish an EMV transaction. Terminals certified to be compliant with the existing EMV Specifications will, without change, accept cards implemented according to the Common Core Definitions, since the Common Core Definitions are supported within the existing EMV requirements.

To be compliant with the Common Core Definitions, an implementation shall implement all the additional requirements in the Common Core Definitions Parts of all affected Books.

Changed and Added Sections

Each section heading below refers to the section in this Book to which the additional requirements apply, or introduces new sections where required. The text defines requirements for a common core implementation, in addition to the requirements already specified in the referenced section of EMV.

---
**Common Core Definitions**

Part II - Data Elements and Commands

## 6  Commands for Financial Transaction

### 6.2  Response APDU Format

For the following commands used during transaction processing, the body of the response APDU is a constructed data object with tag equal to '77' of which the value field may contain one or more BER-TLV coded data objects.
•  GENERATE AC
•  GET PROCESSING OPTIONS
•
INTERNAL AUTHENTICATE

Tag

Value

'77'  Response Message Template Format 2

Table CCD 1:  Body of Response APDU Structure

### 6.5  Commands

#### 6.5.4  EXTERNAL AUTHENTICATE Command-Response APDUs

##### 6.5.4.1  Definition and Scope

The CCD-compliant application shall support issuer authentication using the second GENERATE AC command. The CCD-compliant application shall indicate that the EXTERNAL AUTHENTICATE command is not supported in EMV applications by setting bit 3 in byte 1 of the AIP to 0.

#### 6.5.5  GENERATE APPLICATION CRYPTOGRAM Command-Response
APDUs

##### 6.5.5.1  Definition and Scope

The CCD-compliant application shall not generate an Application Authorization
Referral (AAR) cryptogram type. The CCD-compliant application shall support issuer authentication using the second GENERATE AC command.

##### 6.5.5.3  Data Field Sent in the Command Message

CDOL2 shall include tag '91' (Issuer Authentication Data). In the  Common Core
Definitions Version 4.1, the length of the Issuer Authentication Data element shall be 8 bytes (as specified in section 8.2.2 of Book 2).

##### 6.5.5.4  Data Field Returned in the Response Message

The response message shall be a BER-TLV coded constructed data object introduced by tag '77' and contains only the data shown in Table CCD 2.

Tag

Value

'9F27'

Cryptogram Information Data

'9F36'

Application Transaction Counter

'9F26'

Application Cryptogram

'9F10'

Issuer Application Data

Table CCD 2:  Format 2 GENERATE AC Response Message Data Field

The required data elements for the response returned in an envelope as specified for the CDA feature (described in section 6.6 of Book 2) are shown in Book 2
Table CCD 1 and Table CCD 2.

The Cryptogram Information Data returned in the GENERATE AC response message is coded according to Table CCD 3:

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

0  0

0  1

1  0

1  1

  AAC

  TC

  ARQC

  RFU

  0  0

  Payment System-specific cryptogram

  No advice required

  0  0  0  No information given

Table CCD 3:  Coding of Cryptogram Information Data

#### 6.5.8  GET PROCESSING OPTIONS Command-Response APDUs

##### 6.5.8.2  Command Message

The CCD-compliant application shall not preclude support for PDOL.

##### 6.5.8.4  Data Field Returned in the Response Message

The response message shall be a BER-TLV coded constructed data object introduced by tag '77' and contains only the data shown in Table CCD 4.

Tag

'82'

'94'

Value

Application Interchange Profile

Application File Locator

Table CCD 4:  Format 2 GET PROCESSING OPTIONS Response Message Data
Field

#### 6.5.9  INTERNAL AUTHENTICATE Command-Response APDUs

##### 6.5.9.4  Data Field Returned in the Response Message

The response message shall be a BER-TLV coded constructed data object introduced by tag '77' and contains only the data shown in Table CCD 5.

Tag

Value

'9F4B'  Signed Dynamic Application Data

Table CCD 5:  Format 2 Internal Authenticate Response Message Data Field

Part III - Debit and Credit Application
Specification

## 7  Files for Financial Transaction Interchange

### 7.3  Data Retrievable by GET DATA Command

The ICC shall support the GET DATA command for retrieval of the primitive data object with tag '9F17' (PIN Try Counter).

## 9  GENERATE AC Command Coding

### 9.2  Command Data

#### 9.2.2  Transaction Certificate Data

The CCD-compliant application shall not contain a TDOL. The CCD-compliant application shall not request the terminal to generate a TC Hash Value (that is, tag '97' shall not be included in CDOL1 or CDOL2).

The following Section 9.2.3 applies to a CCD-compliant application.

#### 9.2.3  Common Core Definitions Card Verification Results

In response to the GENERATE AC command and as part of the Issuer
Application Data, the CCD-compliant application shall return the Card
Verification Results (CVR). The CVR includes information for the issuer regarding the results of Card Risk Management processing and application processing. The format of the CVR for a CCD-compliant application is specified in
CCD Annex C7.3.

##### 9.2.3.1  Options Related to Setting/Resetting of Counters and Indicators

The issuer shall have the option of specifying whether a new card is required to set the ‘Go Online on Next Transaction Was Set’ bit.

The issuer shall have the option of specifying whether the CCD-compliant application requires issuer authentication for completion of an online transaction to be considered successful.

If the CCD-compliant application does not require issuer authentication for completion of an online transaction to be considered successful, the issuer shall have the option of specifying whether the CCD-compliant application requires issuer authentication for resetting the count of script commands processed with secure messaging and all the following non-velocity-checking indicators:

•

Issuer Authentication Failed

•  Last Online Transaction Not Completed
•

Issuer Script Processing Failed

•  Go Online on Next Transaction Was Set

If the CCD-compliant application does not require issuer authentication for completion of an online transaction to be considered successful, the issuer shall have the option of specifying whether the CCD-compliant application requires issuer authentication for resetting the velocity-checking offline transaction count(s) and cumulative offline amount(s).

The issuer shall have the option of indicating whether the application shall use the ‘Update Counters’ bits in the CSU to update the velocity-checking count(s)
and cumulative amount(s) associated with the offline transaction limits referred to in bits b8 - b5 of byte 3 of the CVR, if the ‘CSU Created by Proxy for the Issuer’ bit in the CSU is set to 1.

If the ‘CSU Created by Proxy for the Issuer’ bit is set to 1 in the CSU, and if the issuer specifies that ‘Update Counters’ shall not be used, then the issuer shall have the option of indicating whether the application:
•  shall not update the offline counters
•  shall set the offline counters to zero
•  shall set the offline counters to the upper offline limits
•  shall add the transaction to the offline counter(s)

##### 9.2.3.2  Setting and Resetting of Bits in the CVR

The following describes the conditions under which each bit in the CVR of a
Common Core Definitions card is set or reset.

Application Cryptogram Type Returned in Second GENERATE AC

In the first GENERATE AC response, these bits shall be set to Second
GENERATE AC Not Requested.

In the second GENERATE AC response, these bits shall be set to the value of bits b8 – b7 of the Cryptogram Information Data returned in the response to the second GENERATE AC command of the current transaction (AAC or TC).

Application Cryptogram Type Returned in First GENERATE AC

In both the first and second GENERATE AC response, these bits shall be set to the value of bits b8 – b7 of the Cryptogram Information Data returned in the response to the first GENERATE AC command of the current transaction (AAC,
TC, or ARQC).

CDA Performed

In both the first and second GENERATE AC response, this bit shall be set if and only if Signed Dynamic Data is returned in the response to the GENERATE AC command of the current transaction.

Offline DDA Performed

In both the first and second GENERATE AC response, this bit shall be set if and only if Signed Dynamic Application Data is returned in the response to the
INTERNAL AUTHENTICATE command of the current transaction.

Issuer Authentication Not Performed

In the second GENERATE AC response, this bit shall be set if and only if the
CCD-compliant application did not receive Issuer Authentication Data. This may be the case either if the transaction was unable to go online or if the issuer did not provide Issuer Authentication Data in the response message.

In the first GENERATE AC response, this bit shall be set to the value it had in the most recent second GENERATE AC response sent by the CCD-compliant application.

Issuer Authentication Failed

This bit shall be set in the GENERATE AC response if and only if issuer authentication was performed and failed. In the first GENERATE AC response, it indicates issuer authentication failed in a previous online transaction. In the second GENERATE AC response, it indicates either that issuer authentication failed in the current transaction, or that issuer authentication failed in a previous transaction and the bit was not reset.

Once set, this bit shall remain set until either:

•

issuer authentication is successful, or
•  all of the following conditions are true:

  -  the transaction successfully went online (that is, the Authorisation
Response Code does not indicate that the terminal was unable to go online),

  -  issuer authentication was not performed,

  -  the CCD-compliant application does not require issuer authentication for completion of an online transaction to be considered successful, and

  -  the CCD-compliant application does not require issuer authentication for

resetting of non-velocity-checking indicators and counts.

Low Order Nibble of PIN Try Counter

In both the first and second GENERATE AC response, these bits shall be set to the value of the low-order nibble (bits b4-b1) of the PIN Try Counter.

Offline PIN Verification Performed

In both the first and second GENERATE AC response, this bit shall be set if and only if Offline PIN Verification has been performed (successfully or unsuccessfully) on the current transaction.

Offline PIN Verification Performed and PIN Not Successfully Verified

In both the first and second GENERATE AC response, this bit shall be set if and only if Offline PIN Verification has been performed on the current transaction and the PIN was not successfully verified during processing of the current transaction.

PIN Try Limit Exceeded

In both the first and second GENERATE AC response, this bit shall be set if and only if the PIN Try Counter is zero.

Last Online Transaction Not Completed

This bit shall be set in the first GENERATE AC response if and only if in the previous transaction, the CCD-compliant application requested to go online and the transaction was not completed (that is, the second GENERATE AC command was not received).

Once set, this bit shall remain set until either:

•

issuer authentication is successful, or
•  all of the following conditions are true:

  -  the transaction successfully went online (that is, the Authorisation
Response Code does not indicate that the terminal was unable to go online),

  -  issuer authentication was not performed,

  -  the CCD-compliant application does not require issuer authentication for completion of an online transaction to be considered successful, and

  -  the CCD-compliant application does not require issuer authentication for

resetting of non-velocity-checking indicators and counts.

Lower Offline Transaction Count Limit Exceeded

In both the first and second GENERATE AC response, this bit shall be set if the
CCD-compliant application has exceeded an issuer-specified lower limit for the number of transactions approved offline. This bit may represent the condition of multiple counters. At the least, all transactions approved offline whose amounts were not cumulated shall be included in at least one transaction count. This bit may also be set under additional conditions specified by the issuer.

Upper Offline Transaction Count Limit Exceeded

In both the first and second GENERATE AC response, this bit shall be set if the
CCD-compliant application has exceeded an issuer-specified upper limit for the number of transactions approved offline. This bit may represent the condition of multiple counters. At the least, all transactions approved offline whose amounts were not cumulated shall be included in at least one transaction count. This bit may also be set under additional conditions specified by the issuer.

Lower Cumulative Offline Amount Limit Exceeded

In both the first and second GENERATE AC response, this bit shall be set if the
CCD-compliant application has exceeded an issuer-specified lower limit for cumulative amounts approved offline. This bit may represent the condition of multiple counters. At the least, all domestic transactions approved offline shall be included in at least one cumulative amount. This bit may also be set under additional conditions specified by the issuer.

Upper Cumulative Offline Amount Limit Exceeded

In both the first and second GENERATE AC response, this bit shall be set if the
CCD-compliant application has exceeded an issuer-specified upper limit for cumulative amounts approved offline. This bit may represent the condition of multiple counters. At the least, all domestic transactions approved offline shall be included in at least one cumulative amount. This bit may also be set under additional conditions specified by the issuer.

Issuer-discretionary bit 1 – Issuer-discretionary bit 4:

These bits are set in the first and second GENERATE AC response at the discretion of the issuer. The meaning of these bits is defined by the issuer and is outside the scope of this specification.

Number of Issuer Script Commands Containing Secure Messaging Processed

In the first and second GENERATE AC response, these bits shall be set to the number of commands processed with secure messaging.

Issuer Script Processing Failed

In both the first and second GENERATE AC response, this bit shall be set if and only if processing of a command with secure messaging failed.

Once set, this bit shall remain set until either:

•

issuer authentication is successful, or
•  all of the following conditions are true:

  -  the transaction successfully went online (that is, the Authorisation
Response Code does not indicate that the terminal was unable to go online),

  -  issuer authentication was not performed

  -  the CCD-compliant application does not require issuer authentication for completion of an online transaction to be considered successful, and

  -  the CCD-compliant application does not require issuer authentication for

resetting of non-velocity-checking indicators and counts.

Offline Data Authentication Failed on Previous Transaction

In both the first and second GENERATE AC response, this bit shall be set if and only if, in the TVR returned during the previous transaction, any of the following bits was set:
•  SDA Failed
•  DDA Failed
•  CDA Failed

Once set, this bit shall remain set until a transaction either successfully went online or was approved offline.

Go Online on Next Transaction Was Set

In both the first and second GENERATE AC response, this bit shall be set if and only if the ‘Set Go Online on Next Transaction’ bit of the last successfully recovered CSU was set, or it is a new card and the issuer has specified that a new card is required to set the ‘Go Online on Next Transaction Was Set’ bit.

Once set, this bit shall remain set until either:

•

issuer authentication is successful, or
•  all of the following conditions are true:

  -  the transaction successfully went online (that is, the Authorisation
Response Code does not indicate that the terminal was unable to go online),

  -  issuer authentication was not performed,

  -  the CCD-compliant application does not require issuer authentication for completion of an online transaction to be considered successful, and

  -  the CCD-compliant application does not require issuer authentication for

resetting of non-velocity-checking indicators and counts.

Unable to go Online

This bit shall be set in the second GENERATE AC response if and only if the
Authorization Response Code, tag '8A', returned from the terminal indicates the terminal was unable to go online (set to 'Y3' or 'Z3').

##### 9.2.3.3  Mandatory Actions Due to CVR Bit Settings

This section provides a list of mandatory actions that shall be taken by the
CCD-compliant application, and issuer-configurable options that shall be supported by the CCD-compliant application.

Issuer Authentication Not Performed

The issuer shall have the option of specifying that if this bit is set, the
CCD-compliant application shall force transactions at online-capable terminals to go online.

The issuer shall have the option of specifying that if this bit is set, and either the transaction occurs at an offline-only terminal or the terminal is unable to go online, whether the CCD-compliant application shall:
•  accept the transaction, or
•  decline the transaction.

Issuer Authentication Failed

The issuer shall have the option of specifying that if this bit is set, the
CCD-compliant application shall force transactions at online-capable terminals to go online.

The issuer shall have the option of specifying that if this bit is set, and either the transaction occurs at an offline-only terminal or the terminal is unable to go online, whether the CCD-compliant application shall:
•  accept the transaction, or
•  decline the transaction.

PIN Try Limit Exceeded

The issuer shall have the option of specifying that if this bit is set, the
CCD-compliant application shall decline the transaction offline.

The issuer shall have the option of specifying that if this bit is set, the
CCD-compliant application shall force transactions at online-capable terminals to go online.

The issuer shall have the option of specifying that if this bit is set, and either the transaction occurs at an offline-only terminal or the terminal is unable to go online, whether the CCD-compliant application shall:
•  accept the transaction, or
•  decline the transaction.

The ICC shall not block the application or the card due to this bit being set.

Last Online Transaction Not Completed

If this bit is set, the CCD-compliant application shall force the transaction at online-capable terminals to go online.

The issuer shall have the option of specifying that if this bit is set, and either the transaction occurs at an offline-only terminal or the terminal is unable to go online, whether the CCD-compliant application shall:
•  accept the transaction, or
•  decline the transaction.

Lower Offline Transaction Count Limit Exceeded

If this bit is set in the first GENERATE AC response, the CCD-compliant application shall force the transaction at online-capable terminals to go online.

Upper Offline Transaction Count Limit Exceeded

If this bit is set and either the transaction occurs at an offline-only terminal or the terminal is unable to go online, the CCD-compliant application shall decline the transaction. However, the issuer shall have the option of allowing the
CCD-compliant application to override this decline for a transaction at Terminal
Type 26.

Lower Cumulative Offline Amount Limit Exceeded

If this bit is set in the first GENERATE AC response, the CCD-compliant application shall force the transaction at online-capable terminals to go online.

Upper Cumulative Offline Amount Limit Exceeded

If this bit is set and either the transaction occurs at an offline-only terminal or the terminal is unable to go online, the CCD-compliant application shall decline the transaction. However, the issuer shall have the option of allowing the
CCD-compliant application to override this decline for a transaction at Terminal
Type 26.

Issuer Script Processing Failed

The issuer shall have the option of specifying that if this bit is set, the
CCD-compliant application shall force transactions at online-capable terminals to go online.

Go Online on Next Transaction Was Set

The issuer shall have the option of specifying that if this bit is set, and either the transaction occurs at an offline-only terminal or the terminal is unable to go online, whether the CCD-compliant application shall:
•  accept the transaction, or
•  decline the transaction.

### 9.3  Command Use

The CCD-compliant application shall respond to the first GENERATE AC with any of the following cryptogram types:
•  TC
•  ARQC
•  AAC

The CCD-compliant application shall not respond to the first GENERATE AC command with an AAR.

The CCD-compliant application shall respond to the second GENERATE AC (if applicable) with either of the following cryptogram types:
•  TC
•  AAC

#### 9.3.1  GENERATE AC (First Issuance)

The CCD-compliant application shall not respond with an AAR.

## 10  Functions Used in Transaction Processing

### 10.5  Cardholder Verification

The CCD-compliant application shall support Cardholder Verification. It shall indicate this by setting the Application Interchange Profile byte 1, bit 5 to 1.

### 10.6  Terminal Risk Management

#### 10.6.3  Velocity Checking

The CCD-compliant application shall not request the terminal to perform velocity checking. The CCD-compliant application shall not deliver the Lower
Consecutive Offline Limit (tag '9F14') and Upper Consecutive Offline Limit (tag
'9F23') data elements to the terminal.

### 10.8  Card Action Analysis

The CCD-compliant application shall not request a referral.

The CCD-compliant application shall not request that the terminal send an advice message to the issuer.

#### 10.8.1  Terminal Messages for an AAC

The CCD-compliant application shall set bits b3-b1 of the CID to '000' in the
GENERATE AC command response.

#### 10.8.2  Advice Messages

The CCD-compliant application shall not request the terminal to send an advice message. Bit b4 of the Cryptogram Information Data shall be set to 0.

### 10.10  Issuer-to-Card Script Processing

An issuer shall send no more than one issuer script template in an authorization response message. The script template may contain multiple commands. The script template may be tag '71' or tag '72'.

### 10.11  Completion

The following Section 10.11.1 applies to a CCD-compliant application.

#### 10.11.1  Additional Completion Actions for a CCD-Compliant Application

##### 10.11.1.1  Actions Taken by CCD-compliant Application After Issuer
Authentication is Successful

After issuer authentication is successful, if the ‘CSU Created by Proxy for the
Issuer’ bit in the CSU is set to 1, and if the issuer specifies that ‘Update
Counters’ shall not be used, then the following shall govern the behaviour of velocity-checking counters and cumulative amounts associated with the offline transaction limits referred to in bits b8-b5 of byte 3 of the CVR:

•

•

•

•

If the issuer specifies that the application shall not update the offline counters, no offline counter or cumulative amount is modified.

If the issuer specifies that the application shall set the offline counters to zero, the application will reset all the offline counters and cumulative amounts to zero. By doing so, the issuer allows the application to accept offline transactions, up to the offline limits.

If the issuer specifies that the application shall set the offline counters to the upper offline limits, the offline counters and cumulative amounts will be set to their respective upper limits.

If the issuer specifies that the application shall add the transaction to the offline counter(s), the transaction will be included in the offline counters or cumulative amounts as if it were an offline transaction.

This section describes the actions to be taken by the CCD-compliant application due to the setting of each bit in the CSU after issuer authentication is successful..

Issuer Approves Online Transaction

If ‘Issuer Approves Online Transaction’ is set and the terminal requests a TC, the application shall approve the transaction by returning a TC.

If ‘Issuer Approves Online Transaction’ is not set, the application shall decline the transaction by returning an AAC.

Card Block

If ‘Card Block’ is set, all applications in the ICC shall be permanently disabled, including applications that may be selected implicitly. For all subsequent
SELECT commands the card shall return the status bytes ‘Function not supported’ (SW1-SW2 = '6A81') and perform no other action.

Application Block

If ‘Application Block’ is set, the currently selected application shall be invalidated. An invalidated application shall return the status bytes ‘Selected file invalidated’ (SW1-SW2 = '6283') in response to a SELECT command and return only an AAC in response to the GENERATE AC command.

Update PIN Try Counter

If ‘Update PIN Try Counter’ is set, the application shall update the PIN Try
Counter (PTC) with the value contained in bits b4-b1 of byte 1 of the CSU. If the
PIN is blocked, updating the value of the PTC with a non-zero value unblocks the
PIN. Updating the value of the PTC with a zero value blocks the PIN.

If ‘Update PIN Try Counter’ is not set, no update of the PTC shall be performed by the application.

The value contained in bits b4-b1 of byte 1 of the CSU shall never be interpreted by the application.

Set Go Online on Next Transaction

If ‘Set Go Online on Next Transaction’ is set, the application shall force subsequent transactions at online-capable terminals to go online (that is, the
CCD-compliant application shall return an ARQC in response to the first
GENERATE AC command if a TC or an ARQC is requested). The application shall continue to try to go online at online-capable terminals until either issuer authentication is successful, or the transaction successfully went online and the application does not require issuer authentication for completion of an online transaction to be considered successful.

Update Counters

‘Update Counters’ (bits b2-b1 of byte 2 of the CSU) govern the behaviour of velocity-checking counters and cumulative amounts associated with the offline transaction limits referred to in bits b8-b5 of byte 3 of the CVR if either of the following is true:

•

•

the ‘CSU Created by Proxy for the Issuer’ bit in the CSU is set to 0

the issuer specifies that the application shall use the ‘Update Counters’ bits in the CSU to update the velocity-checking count(s) and cumulative amount(s) regardless of the bit setting for ‘CSU Created by Proxy for the
Issuer’

If ‘Update Counters’ is set to ‘Do Not Update Offline Counters’, no offline counter or cumulative amount shall be modified.

If ‘Update Counters’ is set to ‘Reset Offline Counters to Zero’, the application shall reset all the offline counters and cumulative amounts to zero. By doing so, the issuer allows the application to accept offline transactions, up to the offline limits.

If ‘Update Counters’ is set to ‘Set Offline Counters to Upper Offline Limits’, the application shall set the offline counters and cumulative amounts to their respective upper limits.

If ‘Update Counters’ is set to ‘Add Transaction to Offline Counters’, the application shall include the transaction in the offline counters or cumulative amounts as if it were an offline transaction.

##### 10.11.1.2  Other Completion Actions

After the transaction successfully went online (that is, the Authorisation
Response Code does not indicate that the terminal was unable to go online), the
CCD-compliant application shall reset to zero the count of script commands processed with secure messaging if either of the following conditions is true:

•

issuer authentication is successful, or
•  all of the following conditions are true:

  -  issuer authentication was not performed,

  -  the CCD-compliant application does not require issuer authentication for completion of an online transaction to be considered successful, and

  -  the CCD-compliant application does not require issuer authentication for

resetting of non-velocity checking indicators and counts.

After the transaction successfully went online (that is, the Authorisation
Response Code does not indicate that the terminal was unable to go online), the
CCD-compliant application shall reset to zero the velocity-checking offline transaction count(s) and cumulative offline amount(s) if all of the following are true:

•

•

•

•

the terminal requested a TC,

issuer authentication was not performed,

the CCD-compliant application does not require issuer authentication for completion of an online transaction to be considered successful, and

the CCD-compliant application does not require issuer authentication for resetting of velocity-checking counters.

After the transaction successfully went online (that is, the Authorisation
Response Code does not indicate that the terminal was unable to go online), the
CCD-compliant application shall approve the transaction if all of the following conditions are true:

•

the terminal requested a TC, and

•  one of the following is true:

  -  issuer authentication is successful and the ‘Issuer Approves Online

Transaction’ bit of the recovered CSU is set to 1, or

  -  issuer authentication was not performed and the CCD-compliant

application does not require issuer authentication for completion of an online transaction to be considered successful.

If issuer authentication was performed and failed, the CCD-compliant application shall decline the transaction.

Part IV - Annexes

For the data elements shown in Table CCD 6:

•

•

If the source is ‘Terminal’, the data element shall not be included in any DOL used by a CCD-compliant application.

If the source is ‘ICC’, the data element shall not be identified in the AFL of a
CCD-compliant application.

Data Element Name

Tag

Source

Amount, Reference Currency

'9F3A'

Terminal

Application Reference Currency

Application Reference Currency Exponent

Default Dynamic Data Authentication Data
Object List (DDOL)

'9F3B'

'9F43'

ICC

ICC

—

Terminal

Transaction Certificate (TC) Hash Value

'98'

Terminal

Lower Consecutive Offline Limit

Upper Consecutive Offline Limit

'9F14'

'9F23'

ICC

ICC

Table CCD 6:  Data Elements Not Used by a CCD-Compliant Application

Table CCD 7 lists data elements (in addition to those defined in Annex A) that
are defined within the context of the Common Core Definitions.

Name

Description

Source Format  Template  Tag Length

ICC

b

—

—

ICC

b

—

—

ICC

b

—

—

ICC

b

—

—

Card
Verification
Results (CVR)

Common Core
Identifier
(CCI)

Derivation
Key Index
(DKI)

Issuer
Discretionary
Data

Contains data sent to the issuer indicating exception conditions that occurred during the current and previous transactions.
Transmitted to the terminal in Issuer
Application Data as specified in Table CCD 9.

Data sent to the issuer identifying the format of the Issuer Application
Data and the method for calculating the Application
Cryptogram. Transmitted to the terminal in Issuer
Application Data as specified in Table CCD 9.
Contains the following:

Format Code (FC)

Cryptogram Version
(CV)

Data sent to the issuer identifying the issuer’s derivation key for deriving the card’s ICC Master
Keys. Transmitted to the terminal in Issuer
Application Data as specified in Table CCD 9.

Contains issuer proprietary application data for transmission to the issuer in an online transaction. Transmitted to the terminal in Issuer
Application Data as specified in Table CCD 9.

Table CCD 7:  Additional Data Elements Defined for CCD

Annex C   Coding of Data Elements Used in
Transaction Processing

Please add the following sections after Annex C.6.

C7  Issuer Application Data for a Common Core Definitions-
Compliant Application

The CCD-compliant application shall have an Issuer Application Data (IAD) field of fixed length, 32 bytes long, with the following attributes:
•  Byte 1 shall be set to '0F'.
•  Byte 2 shall be the Common Core Identifier (CCI).
•  Byte 17 shall be set to '0F'.

C7.1   Common Core Identifier

The CCI shall identify the format of the IAD, and the Cryptogram Version (CV).
Values in the range '00' to '9F' are reserved to avoid conflict with legacy
Cryptogram Version Numbers.

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

  Common Core IAD Format Code (FC).

CCD Version 4.1 IAD Format (= ‘A’)

x

x

x

x  Common Core Cryptogram Version (CV)

CCD Version 4.1 Cryptogram Version
(= ‘4’)

Table CCD 8:  Common Core Identifier

Bits b8 - b5 of the CCI shall indicate the Format Code (FC). Values in the range
'A' - 'F' shall indicate a CCD-specified IAD format (all values RFU by EMVCo for
CCD).

Bits b4 - b1 of the CCI shall indicate the Cryptogram Version (CV) for the
Application Cryptogram. The CV indicates:
•  The cryptogram input data and key derivation method the CCD-compliant

application uses to generate the Application Cryptogram.

•  The cryptogram input data (including CSU coding), key derivation method,
and ARPC method the CCD-compliant application expects the issuer to use when generating the Authorisation Response Cryptogram.

Values in the range '4' - 'F' shall indicate a CCD-specified cryptogram algorithm and data set (all values RFU by EMVCo for CCD). Values in the range '0' - '3'
shall indicate a proprietary cryptogram algorithm. When using the CV range
'0' - '3', applications are not CCD-compliant.

C7.2   Issuer Application Data for Format Code ‘A’

The format and coding of the IAD with a Format Code of ‘A’ shall be as shown in
Table CCD 9:

Byte(s)

Contents

Description

Length Indicator  Length of EMVCo-defined data in IAD. Set to '0F'.

CCI

DKI

Common Core Identifier

Derivation Key Index

4-8

CVR

Card Verification Results (see section C7.3)

9-16

Counters

Contents are at the discretion of the Payment
System.

Length Indicator  Length of Issuer Discretionary Data field in IAD.

18-32

Issuer
Discretionary
Data

Set to '0F'.

Contents are at the discretion of the issuer.

Table CCD 9:  Issuer Application Data for Format Code ‘A’

C7.3   Card Verification Results

The coding of the CVR for a Common Core IAD Format Code of value ‘A’ shall be as shown in Table CCD 10.

CVR Byte 1

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

Application Cryptogram Type Returned in
Second GENERATE AC

AAC

TC

Second GENERATE AC Not Requested

RFU

Application Cryptogram Type Returned in
First GENERATE AC

AAC

TC

ARQC

RFU

  CDA Performed

  Offline DDA Performed

Issuer Authentication Not Performed

Issuer Authentication Failed

CVR Byte 2

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

Low Order Nibble of PIN Try Counter

  Offline PIN Verification Performed

Offline PIN Verification Performed and
PIN Not Successfully Verified

PIN Try Limit Exceeded

1  Last Online Transaction Not Completed

Table CCD 10:  Card Verification Results for Format Code ‘A’

CVR Byte 3

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

Lower Offline Transaction Count Limit
Exceeded

Upper Offline Transaction Count Limit
Exceeded

Lower Cumulative Offline Amount Limit
Exceeded

Upper Cumulative Offline Amount Limit
Exceeded

Issuer-discretionary bit 1

Issuer-discretionary bit 2

Issuer-discretionary bit 3

Issuer-discretionary bit 4

CVR Byte 4

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

Number of Issuer Script Commands
Containing Secure Messaging Processed

Issuer Script Processing Failed

Offline Data Authentication Failed on
Previous Transaction

  Go Online on Next Transaction Was Set

1  Unable to go Online

CVR Byte 5

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

0  RFU

C8   Card Status Update for a Common Core Definitions-
Compliant Application

The Issuer Authentication Data shall include a Card Status Update (CSU) of fixed length, 4 bytes long. The coding of the CSU is shown in Table CCD 11.

CSU Byte 1

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

  RFU

x

x

x

x  PIN Try Counter

CSU Byte 2

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

Issuer Approves Online Transaction

  Card Block

  Application Block

  Update PIN Try Counter

  Set Go Online on Next Transaction

  CSU Created by Proxy for the Issuer

x

x  Update Counters

Do Not Update Offline Counters

Set Offline Counters to Upper Offline
Limits

Reset Offline Counters to Zero

Add Transaction to Offline Counter

Note: The ‘CSU Created by Proxy for the Issuer’ bit shall be set in the CSU if and only if the CSU is generated by a proxy for the Issuer.

Table CCD 11:  Card Status Update for Cryptogram Version ‘4’

CSU Byte 3

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

0  RFU

CSU Byte 4

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

x

x

x

Issuer-Discretionary

If the CCD-compliant application supports transaction logging, it shall be supported using the method specified in Annex D.

