---
title: "EMV '96 Integrated Circuit Card Specification for Payment Systems"
standard: EMV
version: "3.0"
publisher: Europay/MasterCard/Visa
topic: ICC specifications for payment systems including terminal and card application requirements
---

## Part I

-  Electromechanical Characteristics, Logical Interface, and

Transmission Protocols

-  Data Elements and Commands

## Part II
Part III -  Application Selection
Part IV -  Security Aspects

Part 1 defines electromechanical characteristics, logical interface, and transmission
protocols as they apply to the exchange of information between an ICC and a
terminal.  In particular it covers:

•  Mechanical characteristics, voltage levels, and signal parameters as they apply to

both ICCs and terminals.

•  An overview of the card session.

•  Establishment of communication between the ICC and the terminal by means of

the answer to reset.

•  Character- and block-oriented asynchronous transmission protocols.

Part II defines data elements and commands as they apply to the exchange of
information between an ICC and a terminal.  In particular it covers:

•  Data elements for financial interchange and their mapping onto data objects.

•  Structure and referencing of files.

•  Structure and coding of messages between the ICC and the terminal to achieve

application level functions.

Part III defines the application selection process from the standpoint of both the
card and the terminal.  The logical structure of data and files within the card that is
required for the process is specified, as is the terminal logic using the card
structure.

Part IV defines the security aspects of the processes specified in this specification.
In particular it covers:

ICC Card Specification for Payment Systems

•  Static data authentication.

•  Dynamic data authentication.

•  Secure messaging.

This specification does not cover the details of Transaction Certificate generation by
the ICC, the internal implementation in the ICC, its security architecture, and its
personalisation.

This specification is based on the ISO/IEC 7816 series of standards and should be
read in conjunction with those standards.  However, if any of the provisions or
definitions in this specification differ from those standards, the provisions herein
shall take precedence.

This specification is intended for a target audience that includes manufacturers of
ICCs and terminals, system designers in payment systems, and financial institution
staff responsible for implementing financial applications in ICCs.

ICC Card Specification for Payment Systems

2.  Normative References

The following standards contain provisions that are referenced in this specification.

Europay,
Master Card, and
Visa (EMV): June 30,

Europay,
Master Card, and
Visa (EMV): June 30,

Integrated Circuit Card Application Specification for
Payment Systems

Integrated Circuit Card Terminal Specification for Payment
Systems

FIPS Pub 180-1:1995

Secure Hash Standard

IEC 512-2:1979

Specifications for electromechanical components for
electromechanical equipment - Part 2:  Contact resistance
tests, insulation tests, and voltage stress tests.

ISO 639:1988

Codes for the representation of names and languages

ISO 3166:1993

Codes for the representation of names of countries

ISO 4217:1990

Codes for the representation of currencies and funds

ISO/IEC 7811-1:1992

Identification cards - Recording technique - Part 1:
Embossing

ISO/IEC 7811-3:1992

Identification cards - Recording technique - Part 3:  Location
of embossed characters on ID-1 cards

ISO/IEC 7813:1990

Identification cards - Financial transaction cards

ISO 7816-1:1987

Identification cards - Integrated circuit(s) cards with contacts
- Part 1: Physical characteristics

ISO 7816-2:1988

Identification cards - Integrated circuit(s) cards with contacts
- Part 2: Dimensions and location of contacts

ISO/IEC 7816-3:1989

Identification cards - Integrated circuit(s) cards with contacts
- Part 3: Electronic signals and transmission protocols

ISO/IEC 7816-3:1992

Identification cards - Integrated circuit(s) cards with contacts
- Part 3, Amendment 1: Protocol type T=1, asynchronous half
duplex block transmission protocol

ICC Card Specification for Payment Systems

ISO/IEC 7816-3:1994

Identification cards - Integrated circuit(s) cards with contacts
- Part 3, Amendment 2: Protocol type selection (Draft
International Standard)

ISO/IEC 7816-4:1995

Identification cards - Integrated circuit(s) cards with contacts
- Part 4, Inter-industry commands for interchange

ISO/IEC 7816-5:1994

Identification cards - Integrated circuit(s) cards with contacts
- Part 5: Numbering system and registration procedure for
application identifiers

ISO/IEC 7816-6:1995

Identification cards - Integrated circuit(s) cards with contacts
- Part 6: Inter-industry data elements (Draft International
Standard)

ISO 8731-1:1987

Banking - Approved algorithms for message authentication -
Part 1: DEA

ISO 8372:1987

Information processing - Modes of operation for a 64-bit block
cipher algorithm

ISO/IEC 8825:1990

Information technology - Open systems interconnection -
Specification of basic encoding rules for abstract syntax
notation one (ASN.1)

ISO 8583:1987

Bank card originated messages - Interchange message
specifications - Content for financial transactions

ISO 8583:1993

Financial transaction card originated messages - Interchange
message specifications

ISO 8859:1987

Information processing - 8-bit single-byte coded graphic
character sets

ISO/IEC CD 9796-2:

Information technology - Security techniques - Digital
signature scheme giving message recovery - Part 2:
Mechanism using a hash function

ISO/IEC 9797:1993

Information technology - Security techniques - Data integrity
mechanism using a cryptographic check function employing a
block cipher algorithm

ISO/IEC 10116: 1993

Information technology - Modes of operation of an n-bit block
cipher algorithm

ISO/IEC CD 10118-3:

Information technology - Security techniques - Hash functions
- Part 3: Dedicated hash functions

ICC Card Specification for Payment Systems

ISO/IEC 10373:1993

Identification cards - Test methods

xiv

ICC Card Specification for Payment Systems

3.  Definitions

The following terms are used in this specification.

Application - The application protocol between the card and the terminal and its
related set of data.

Asymmetric Cryptographic Technique - A cryptographic technique that uses
two related transformations, a public transformation (defined by the public key) and
a private transformation (defined by the private key).  The two transformation have
the property that, given the public transformation, it is computationally infeasible
to derive the private transformation.

Block - A succession of characters comprising two or three fields defined as
prologue field, information field, and epilogue field.

Byte - 8 bits.

Card - A payment card as defined by a payment system.

Certification Authority - Trusted third party that establishes a proof that links a
public key and other relevant information to its owner.

Ciphertext - Enciphered information.

Cold Reset - The reset of the ICC that occurs when the supply voltage (VCC) and
other signals to the ICC are raised from the inactive state and the reset (RST)
signal is applied.

Command - A message sent by the terminal to the ICC that initiates an action and
solicits a response from the ICC.

Concatenation - Two elements are concatenated by appending the bytes from the
second element to the end of the first.  Bytes from each element are represented in
the resulting string in the same sequence in which they were presented to the
terminal by the ICC, that is, most significant byte first.  Within each byte bits are
ordered from most significant bit to least significant.  A list of elements or objects
may be concatenated by concatenating the first pair to form a new element, using
that as the first element to concatenate with the next in the list, and so on.

Contact - A conducting element ensuring galvanic continuity between integrated
circuit(s) and external interfacing equipment.

Cryptogram - Result of a cryptographic operation.

Cryptographic Algorithm - An algorithm that transforms data in order to hide or
reveal its information content.

ICC Card Specification for Payment Systems

Data Integrity - The property that data has not been altered or destroyed in an
unauthorised manner

Decipherment - The reversal of a corresponding encipherment

Digital Signature - An asymmetric cryptographic transformation of data that
allows the recipient of the data to prove the origin and integrity of the data, and
protect the sender and the recipient of the data against forgery by third parties, and
the sender against forgery by the recipient.

Embossing - Characters raised in relief from the front surface of a card.

Encipherment - The reversible transformation of data by a cryptographic
algorithm to produce ciphertext.

Epilogue Field - The final field of a block.  It contains the error detection code
(EDC) byte(s).

Financial Transaction - The act between a cardholder and a merchant or acquirer
that results in the exchange of goods or services against payment.

Function - A process accomplished by one or more commands and resultant actions
that are used to perform all or part of a transaction.

Guardtime - The minimum time between the trailing edge of the parity bit of a
character and the leading edge of the start bit of the following character sent in the
same direction.

Hash Function - A function that maps strings of bits to fixed-length strings of bits,
satisfying the following two properties:

•

•

It is computationally infeasible to find for a given output an input which
maps to this output.

It is computationally infeasible to find for a given input a second input
that maps to the same output.

Additionally, if the hash function is required to be collision-resistant, it must also
satisfy the following property:

•

It is computationally infeasible to find any two distinct inputs that map
to the same output.

Hash Result - The string of bits that is the output of a hash function.

Inactive - The supply voltage (VCC) and other signals to the ICC are in the inactive
state when they are at a potential of 0.4 V or less with respect to ground (GND).

ICC Card Specification for Payment Systems

Integrated Circuit(s) - Electronic component(s) designed to perform processing
and/or memory functions.

Integrated Circuit(s) Card - A card into which one or more integrated circuits are
inserted to perform processing and memory functions.

Integrated Circuit Module - The sub-assembly embedded into the ICC
comprising the IC, the IC carrier, bonding wires, and contacts.

Interface Device - That part of a terminal into which the ICC is inserted,
including such mechanical and electrical devices that may be considered part of it.

Key - A sequence of symbols that controls the operation of a cryptographic
transformation.

Magnetic Stripe - The stripe containing magnetically encoded information.

Message - A string of bytes sent by the terminal to the card or vice versa, excluding
transmission-control characters.

Message Authentication Code - A symmetric cryptographic transformation of
data that protects the sender and the recipient of the data against forgery by third
parties.

Nibble - The four most significant or least significant bits of a byte.

Padding - Appending extra bits to either side of a data string.

Path - Concatenation of file identifiers without delimitation.

Payment System - For the purposes of this specification, Europay International
S.A., Master Card International Incorporated, or Visa International Service
Association.

Payment Systems Environment - The set of logical conditions established within
the ICC when a payment system application conforming to this specification has
been selected, or when a directory definition file (DDF) used for payment system
application purposes has been selected.

Plaintext - Unenciphered information.

Private Key - That key of an entity’s asymmetric key pair that should only be used
by that entity.  In the case of a digital signature scheme, the private key defines the
signature function.

Prologue Field - The first field of a block.  It contains subfields for node address
(AD), protocol control byte (PCB), and length (LEN).

ICC Card Specification for Payment Systems

Public Key - That key of an entity’s asymmetric key pair that can be made public.
In the case of a digital signature scheme, the public key defines the verification
function.

Public Key Certificate - The public key information of an entity signed by the
certification authority and thereby rendered unforgeable.

Redundancy - Any information that is known and can be checked.

Response - A message returned by the ICC to the terminal after the processing of a
command message received by the ICC.

Secret Key - A key used with symmetric cryptographic techniques and usable only
by a set of specified entities.

Script - A command or a string of commands transmitted by the issuer to the
terminal for the purpose of being sent serially to the ICC as commands.

State H - Voltage high on a signal line.  May indicate a logic one or logic zero
depending on the logic convention used with the ICC.

State L - Voltage low on a signal line.  May indicate a logic one or logic zero
depending on the logic convention used with the ICC.

Symmetric Cryptographic Technique - A cryptographic technique that uses the
same secret key for both the originator’s and recipient’s transformation. Without
knowledge of the secret key, it is computationally infeasible to compute either the
originator’s or the recipient’s transformation.

T=0 - Character-oriented asynchronous half duplex transmission protocol.

T=1 - Block-oriented asynchronous half duplex transmission protocol.

Template - A grouping of data objects based upon their location within application
structures that gives the context within which the data objects are to be interpreted.
The template is given a name (a tag) which is used to reference the context and is
also used as the tag for a constructed data object within which the data objects may
appear in the value field.

Terminal - The device used in conjunction with the ICC at the point of transaction
to perform a financial transaction.  It incorporates the interface device and may also
include other components and interfaces such as host communications.

Warm Reset - The reset that occurs when the reset (RST) signal is applied to the
ICC while the clock (CLK) and supply voltage (VCC) lines are maintained in their
active state.

ICC Card Specification for Payment Systems

4.  Abbreviations and Notations

The following abbreviations and notations are used in this specification.

AAC

AAR

AC

ACK

ADF

AEF

AFL

AID

an

ans

APDU

ARPC

ARQC

ASN

ATC

ATR

b

BER

BGT

BWI

BWT

C

Application Authentication Cryptogram

Application Authorisation Referral

Application Cryptogram

Acknowledgement

Application Definition File

Application Elementary File

Application File Locator

Application Identifier

Alphanumeric

Alphanumeric Special

Application Protocol Data Unit

Authorisation Response Cryptogram

Authorisation Request Cryptogram

Abstract Syntax Notation

Application Transaction Counter

Answer to Reset

Binary

Basic Encoding Rules

Block Guard Time

Block Waiting Time Integer

Block Waiting Time

Celsius or Centigrade

C-APDU

Command APDU

ICC Card Specification for Payment Systems

xix

CBC

CD

Cipher Block Chaining

Committee Draft

CDOL

Card Risk Management Data Object List

CIN

CLA

CLK

cn

Input Capacitance

Class Byte of the Command Message

Clock

Compressed Numeric

C-TPDU

Command TPDU

CVM

CWI

CWT

DAD

DC

DDF

Cardholder Verification Method

Character Waiting Time Integer

Character Waiting Time

Destination Node Address

Direct Current

Directory Definition File

DDOL

Dynamic Data Authentication Data Object List

DES

DF

DIR

DIS

ECB

EDC

EF

etu

FCI

f

Data Encryption Standard

Dedicated File

Directory

Draft International Standard

Electronic Code Book

Error Detection Code

Elementary File

Elementary Time Unit

File Control Information

Frequency

xx

FIPS

GND

hex.

ICC Card Specification for Payment Systems

Federal Information Processing Standard

Ground

Hexadecimal

HHMM

Hours, Minutes

HHMMSS

Hours, Minutes, Seconds

I-block

Information Block

IC

ICC

IEC

IFD

IFS

IFSC

IFSD

IFSI

IIH

IIL

INF

INS

I/O

IOH

IOL

ISO

KM

KS

kW

Integrated Circuit

Integrated Circuit Card

International Electrotechnical Commission

Interface Device

Information Field Size

Information Field Size for the ICC

Information Field Size for the Terminal

Information Field Size Integer

High Level Input Current

Low Level Input Current

Information Field

Instruction Byte of Command Message

Input/Output

High Level Output Current

Low Level Output Current

International Organisation for Standardisation

Master Key

Session Key

Kilohm

ICC Card Specification for Payment Systems

xxi

Lc

lcm

LDD

Le

Licc

LEN

Lr

LRC

M

m m

mA

MAC

max.

MF

MHz

min.

mm

mW

m/s

m A

m s

N

n

Exact Length of Data Sent by the TAL in a Case 3 or 4 Command

Least Common Multiple

Length of the ICC Dynamic Data

Maximum Length of Data Expected by the TAL in Response to a Case
2 or 4 Command

Exact Length of Data Available in the ICC to be Returned in Response
to the Case 2 or 4 Command Received by the ICC

Length

Length of Response Data Field

Longitudinal Redundancy Check

Mandatory

Micrometre

Milliampere

Message Authentication Code

Maximum

Master File

Megahertz

Minimum

Millimetre

Milliohm

Meters per Second

Microampere

Microsecond

Newton

Numeric

NAD

Node Address

xxii

ICC Card Specification for Payment Systems

NAK

Negative Acknowledgment

nAs

NCA

NI

NIC

ns

O

P1

P2

P3

PAN

PCA

PCB

Nanoampere-second

Length of the Certification Authority Public Key Modulus

Length of the Issuer Public Key Modulus

Length of the ICC Public Key Modulus

Nanosecond

Optional

Parameter 1

Parameter 2

Parameter 3

Primary Account Number

Certification Authority Public Key

Protocol Control Byte

PDOL

Processing Options Data Object List

pF

PI

PIC

PIN

PSA

PSE

PTS

Picofarad

Issuer Public Key

ICC Public Key

Personal Identification Number

Payment System Application

Payment System Environment

Protocol Type Selection

R-APDU

Response APDU

R-block

Receive Ready Block

RFU

RID

Reserved for Future Use

Registered Application Provider Identifier

ICC Card Specification for Payment Systems

xxiii

RSA

RST

Rivest, Shamir, Adleman

Reset

R-TPDU

Response TPDU

SAD

Source Node Address

S-block

Supervisory Block

SCA

SI

SIC

SFI

SHA

SW1

SW2

TAL

TC

TCK

Certification Authority Private Key

Issuer Private Key

ICC Private Key

Short File Identifier

Secure Hash Algorithm

Status Word One

Status Word Two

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

tR

TTL

TVR

V

var.

VCC

Rise Time Between 10% and 90% of Signal Amplitude

Terminal Transport Layer

Terminal Verification Results

Volt

Variable

Voltage Measured on VCC Contact

xxiv

VCC

VIH

VIL

VOH

VOL

VPP

WI

ICC Card Specification for Payment Systems

Supply Voltage

High Level Input Voltage

Low Level Input Voltage

High Level Output Voltage

Low Level Output Voltage

Programming Voltage

Waiting Time Integer

WTX

Waiting Time Extension

YYMMDD

Year, Month, Day

The following notations apply:

 ‘0’ to ‘9’ and ‘A’ to ‘F’ 16 hexadecimal digits

#

[...]

A := B

A = B

Number

Optional part

A is assigned the value of B

Value of A is equal to the value of B

A ”  B mod n

Integers A and B are congruent modulo the integer n, that is,
there exists an integer d such that

(A - B) = dn

A mod n

abs(n)

The reduction of the integer A modulo the integer n, that is,
the unique integer 0 £  r < n for which there exists an integer d
such that

A = dn + r

Absolute value of an integer n defined as n if n ‡  0, and as - n if
n < 0

Y := ALG(K)[X]

Encipherment of a 64-bit data block X with a 64-bit block
cipher as specified in Annex E1 using a secret key K

ICC Card Specification for Payment Systems

xxv

X = ALG-1(K)[Y]

Decipherment of a 64-bit data block Y with a 64-bit block
cipher as specified in Annex E1 using a secret key K

Y := Sign (SK)[X]

The signing of a data block X with an asymmetric reversible
algorithm as specified in Annex E2, using the private key SK

X = Recover(PK)[Y]

The recovery of the data block X with an asymmetric reversible
algorithm as specified in Annex E2, using the public key PK

C := (A || B)

The concatenation of an n-bit number A and an m-bit number
B, which is defined as C = 2m A + B.

H := Hash[MSG]

Hashing of a message MSG of arbitrary length using an 80-bit
hash function

lcm(a, b)

Least common multiple of two integers a and b

|n|

(X | n)

Length of an integer n in bits

The Jacobi symbol of an integer X with respect to an integer
n = pq consisting of the product of two primes p and q, and
which is defined as follows.  Define

J := (X(p-1)/2 mod p)(X(q-1)/2 mod q)

If J = 1 or J = (pq – p – q + 1), then (X ‰
Otherwise, (X ‰
 n) := -1.

 n) := 1.

Note that the Jacobi symbol can efficiently be computed
without the prime factors of n (for example, see Informative
Reference [5] in Annex G).

xx

Any value

xxvi

ICC Card Specification for Payment Systems

## Part I

Electromechanical Characteristics,
Logical Interface, and Transmission
Protocols

Part I - Electromechanical Characteristics and Protocols

I-1

1.  Electromechanical Interface

This section covers the electrical and mechanical characteristics of the ICC and the
terminal.  ICC and terminal specifications differ to allow a safety margin to prevent
damage to the ICC.

The ICC characteristics defined herein are based on the ISO/IEC 7816 series of
standards with some small variations.

### 1.1  Mechanical Characteristics of the ICC

This section describes the physical characteristics, contact assignment, and
mechanical strength of the ICC.

#### 1.1.1  Physical Characteristics

Except as otherwise specified herein, the ICC shall comply with the physical
characteristics for ICCs as defined in ISO 7816-1.  The ICC shall also comply with
the additional characteristics defined in ISO 7816-1 as related to ultra-violet light,
X-rays, surface profile of the contacts, mechanical strength, electromagnetic
characteristics, and static electricity and shall continue to function correctly
electrically under the conditions defined therein.

##### 1.1.1.1  Module Height

The highest point on the IC module surface shall not be greater than 0.05mm above
the plane of the card surface.

The lowest point on the IC module surface shall not be greater than 0.10mm below
the plane of the card surface.

#### 1.1.2  Dimensions and Location of Contacts

The dimensions and location of each of the contacts shall comply with Figure 2 of
ISO 7816-2, with the contacts on the front of the card.

The location of the contacts relative to embossing and/or magnetic stripe shall be as
shown in Figure I-1:

I-2

Part I - Electromechanical Characteristics and Protocols

Magnetic
Stripe
(Back of Card)

Mandatory
Contacts
Optional
Contacts

Embossing
Area

Front of Card

Figure I-1 - Location of Contacts

#### 1.1.3  Contact Assignment

The assignment of the ICC contacts shall be as defined in ISO 7816-2 and is shown
in Table I-1:

C1
C2
C3

Supply voltage (VCC)
Reset (RST)
Clock (CLK)

C5
C6
C7

Ground (GND)
Not used1
Input/output (I/O)

Table I-1 - ICC Contact Assignment

C4 and C8 are not used and need not be physically present.  C6 is not used and need
not be physically present; if present, it shall be electrically isolated 2 from the
integrated circuit (IC) itself and other contacts on the ICC.

### 1.2  Electrical Characteristics of the ICC

This section describes the electrical characteristics of the signals as measured at the
ICC contacts.

#### 1.2.1  Measurement Conventions

All measurements are made at the point of contact between the ICC and the
interface device (IFD) contacts and are defined with respect to the GND contact over
an ambient temperature range 0°  C to 50°  C.

All currents flowing into the ICC are considered positive.

1 Defined in ISO/IEC 7816 as programming voltage (VPP).
2 Electrically isolated means that the resistance measured between C6 and any oth er contact shall be
‡ 10MW

 with an applied voltage of 5V DC.

Part I - Electromechanical Characteristics and Protocols

I-3

Note:  The temperature range limits are dictated primarily by the thermal characteristics of polyvinyl
chloride (that is used for the majority of cards that are embossed) rather than by constraints imposed
by the characteristics of the IC.

#### 1.2.2  Input/Output (I/O)

This contact is used as an input (reception mode) to receive data from the terminal
or as an output (transmission mode) to transmit data to the terminal.  During
operation, the ICC and the terminal shall not both be in transmit mode.  In the
event that this condition occurs, the state (voltage level) of the I/O contact is
indeterminate and no damage shall occur to the ICC.

##### 1.2.2.1  Reception Mode

When in reception mode, and with the supply voltage (VCC) in the range specified
in section I-1.2.6, the ICC shall correctly interpret signals from the terminal having
the characteristics shown in Table I-2:

Symbol
VIH
VIL
tR and tF

Minimum Maximum Unit
0.7 x VCC

VCC
0.8

V

V

-

1.0

µs

Table I-2 - Electrical Characteristics of I/O for ICC Reception

Note:  The ICC shall not be damaged by overshoot or undershoot on the I/O line in the range
–0.3 V to VCC + 0.3 V.

##### 1.2.2.2  Transmission Mode

When in transmission mode, the ICC shall send data to the terminal with the
characteristics shown in Table I-3:

Symbol
VOH
VOL
tR and tF

Conditions
–20 µA < IOH < 0, VCC = min.
0 < IOL < 1 mA, VCC = min.
CIN (terminal) = 30 pF max.

Minimum Maximum Unit
0.7 x VCC

VCC
0.4

V

V

-

1.0

µs

Table I-3 - Electrical Characteristics of I/O for ICC Transmission

Unless transmitting, the ICC shall set its I/O line driver to reception mode.  There
is no requirement for the ICC to have any current source capability from I/O.

#### 1.2.3  Programming Voltage (VPP)

The ICC shall not require VPP (see note in section I-1.3.3).

I-4

Part I - Electromechanical Characteristics and Protocols

#### 1.2.4  Clock (CLK)

With VCC in the range specified in section I-1.2.6, the ICC shall operate correctly
with a CLK signal having the characteristics shown in Table I-4:

Symbol
VIH
VIL
tR and tF

Conditions

Minimum Maximum Unit
VCC – 0.7

VCC
0.5

V

V

VCC = min. to max.

-

9% of clock
period

µs

Table I-4 - Electrical Characteristics of CLK to ICC

Note:  The ICC shall not be damaged by overshoot or undershoot on the CLK line in the range
–0.3 V to VCC + 0.3 V.

The ICC shall operate correctly with a CLK duty cycle of between 44% and 56% of
the period during stable operation.

The ICC shall operate correctly with a CLK frequency in the range 1 MHz to 5 MHz.

Note:  Frequency shall be maintained by the terminal to within  –  1% of that used during the answer to
reset throughout the card session.

#### 1.2.5  Reset (RST)

With VCC in the range specified in section I-1.2.6, the ICC shall correctly interpret
a RST signal having the characteristics shown in Table I-5:

Symbol
VIH
VIL
tR and tF

Conditions

Minimum Maximum Unit
VCC –  0.7

VCC
0.6

V

V

VCC = min. to max.

-

1.0

µs

Table I-5 - Electrical Characteristics of RST to ICC

Note:  The ICC shall not be damaged by overshoot or undershoot on the RST line in the range
–0.3 V to VCC + 0.3 V.

The ICC shall answer to reset asynchronously using active low reset.

#### 1.2.6  Supply Voltage (VCC)

The ICC shall operate correctly with a supply voltage VCC of 5 V –  0.5 V DC and
have a maximum current requirement of 50 mA when operating at any frequency
within the range specified in section I-1.2.4.

Part I - Electromechanical Characteristics and Protocols

I-5

Note:  It is strongly recommended that the current consumption of ICCs is maintained at as low a
value as possible, since the maximum current consumption allowable for the ICC may be reduced in
future versions of this specification.  Issuers of ICCs bearing multisector applications should ensure
that the IC used has a current requirement compatible with all terminals (from all sectors) in which
the ICC might be used.

#### 1.2.7  Contact Resistance

The contact resistance as measured across a pair of clean ICC and clean nominal
IFD contacts shall be less than 500 mW
 throughout the design life of an ICC (see
ISO/IEC 10373 for test method).

Note:  A nominal IFD contact may be taken as a minimum of 1.25 m m of gold over 5.00 m m of nickel.

### 1.3  Mechanical Characteristics of the Terminal

This section describes the mechanical characteristics of the terminal interface
device.

#### 1.3.1  Interface Device

The IFD into which the ICC is inserted shall be capable of accepting ICCs having
the following characteristics:

•  Physical characteristics compliant with ISO 7816-1

•  Contacts on the front, in the position compliant with Figure 2 of ISO 7816-2

•  Embossing compliant with ISO/IEC 7811-1 and 3

Location guides and clamps (if used) shall cause no damage to ICCs, particularly in
the areas of the magnetic stripe, signature panel, embossing, and hologram.

Note:  As a general principle, an ICC should be accessible to the cardholder at all times.  Where the
ICC is drawn into the IFD, a mechanism should exist to return the ICC to the cardholder in the event
of a failure (for example, loss of power).

#### 1.3.2  Contact Forces

The force exerted by any one IFD contact on the corresponding ICC contact shall be
in the range 0.2 N to 0.6 N.

#### 1.3.3  Contact Assignment

The assignment of the IFD contacts shall be as shown in Table I-6:

I-6

Part I - Electromechanical Characteristics and Protocols

C1
C2
C3

VCC
RST
CLK

C5
C6
C7

GND
Not used3
I/O

Table I-6 - IFD Contact Assignment

C4 and C8 are not used and need not be physically present.  C6 shall be electrically
isolated4.

Note:  If connected in existing terminals, C6 shall be maintained at a potential between GND and
1.05 x VCC throughout the card session.  Keeping C6 isolated in new terminals facilitates its use for
other purposes if so defined in future versions of this specification.

### 1.4  Electrical Characteristics of the Terminal

This section describes the electrical characteristics of the signals as measured at the
IFD contacts.

#### 1.4.1  Measurement Conventions

All measurements are made at the point of contact between the ICC and the IFD
contacts and are defined with respect to GND contact over an ambient temperature
range 0°  C to 50°  C.

All currents flowing out of the terminal are considered positive.

#### 1.4.2  Input/Output (I/O)

This contact is used as an output (transmission mode) to transmit data to the ICC
or as an input (reception mode) to receive data from the ICC.  During operation, the
terminal and the ICC shall not both be in transmit mode.  In the event that this
condition occurs, the state (voltage level) of the contact is indeterminate and no
damage shall occur to the terminal.

When both the terminal and the ICC are in reception mode, the contact shall be in
the high state.  To achieve this, the terminal shall incorporate a pull-up resistor to
VCC, or other device.  The terminal shall not pull I/O high unless VCC is powered
and stable within the tolerances specified in section I-1.4.6.  See the contact
activation sequence specified in section I-2.1.2.

The terminal shall limit the current flowing into or out of the I/O contact to – 5 mA
at all times.

3 Defined in ISO/IEC 7816 as programming voltage (VPP).
4 Electrically isolated means that the resistance measured between C6 and any other contact shall be
‡ 10MW

 with an applied voltage of 5V DC.

Part I - Electromechanical Characteristics and Protocols

I-7

##### 1.4.2.1  Transmission Mode

When in transmission mode, the terminal shall send data to the ICC with the
characteristics shown in Table I-7:

Conditions

Minimum Maximum Unit

- 20 µA < IOH < 20 µA, VCC = min. 0.8 x VCC

- 1 mA < IOL < 0, VCC = min.
CIN(ICC) = 30 pF max.

-

VCC
0.3

0.8

- 0.25

VCC + 0.25

V

V

µs

V

Symbol
VOH
VOL
tR and tF
Overshoot
and
Undershoot

Table I-7 - Electrical Characteristics of I/O for Terminal Transmission

Unless transmitting, the terminal shall set its I/O line driver to reception mode.

##### 1.4.2.2  Reception Mode

When in reception mode, the terminal shall correctly interpret signals from the ICC
having the characteristics shown in Table I-8:

Symbol
VIH
VIL
tR and tF

Minimum Maximum Unit
0.6 x VCC

VCC
0.5

V

V

-

1.2

µs

Table I-8 - Electrical Characteristics of I/O for Terminal Reception

#### 1.4.3  Programming Voltage (VPP)

The terminal shall not generate a VPP (see section I-1.3.3).

#### 1.4.4  Clock (CLK)

The terminal shall generate a CLK signal having the characteristics shown in Table
I-9:

I-8

Part I - Electromechanical Characteristics and Protocols

Symbol

Conditions

Minimu
m

Maximum Unit

VOH
VOL
tR and tF

Overshoot
and
Undershoot

0 < IOH < 50 µA, VCC = min. VCC – 0.5
- 50 µA < IOL < 0, VCC = min.
CIN(ICC) = 30 pF max.

-

- 0.25

VCC
0.4

8% of
clock
period
VCC +
0.25

V

V

µs

V

Table I-9 - Electrical Characteristics of CLK from Terminal

Duty cycle shall be between 45% and 55% of the period during stable operation.

Frequency shall be in the range 1 MHz to 5 MHz and shall not change by more than
–  1% throughout a card session (see section I-2).

#### 1.4.5  Reset (RST)

The terminal shall generate a RST signal having the characteristics shown in Table
I-10:

Conditions
0 < IOH < 50 µA, VCC = min.
- 50 µA < IOL < 0, VCC = min.
CIN(ICC) = 30 pF max.

Symbol
VOH
VOL
tR and tF
Overshoot
and
Undershoot

Minimum Maximum Unit
VCC - 0.5

VCC
0.4

V

V

-

- 0.25

0.8

VCC +
0.25

µs

V

Table I-10 - Electrical Characteristics of RST from Terminal

#### 1.4.6  Supply Voltage (VCC)

The terminal shall generate a VCC of 5 V –  0.4 V DC and shall be capable of
delivering  steady state output current in the range 0 to 55 mA whilst maintaining
VCC within these tolerances.  The terminal shall contain protection circuitry to
prevent damage occurring to it in the event of fault conditions such as a short
circuit to GND or VCC.  This supply shall be protected from transients and surges
caused by internal operation of the terminal and from external interference
introduced via power leads, communications links, etc.

During normal operation of an ICC, current pulses cause voltage transients on VCC
as measured at the ICC contacts.  The power supply shall be able to counteract

Part I - Electromechanical Characteristics and Protocols

I-9

transients in the current consumption of the ICC up to a maximum charge of 40 nAs
with no more than 400 ns duration and a maximum amplitude of 100 mA, ensuring
that VCC remains within the range specified.

Note:  Terminals may be designed to be capable of delivering more than 55  mA if required, but it is
recommended that terminals limit the steady state current that can be delivered to a maximum of
200 mA.

#### 1.4.7  Contact Resistance

The contact resistance as measured across a pair of clean IFD and clean nominal
ICC contacts shall be less than 500 mW
ISO/IEC 10373 for test method).

 throughout the design life of a terminal (see

Note:  A nominal ICC contact may be taken as 1.25 m m of gold over 5.00 m m of nickel.

#### 1.4.8  Short Circuit Resilience

The terminal shall be capable of sustaining a short circuit of any duration between
any or all contacts without suffering damage or malfunction, for example, if a metal
plate or an ICC with a metallic surface is inserted.

#### 1.4.9  Powering and Depowering of Terminal with ICC in Place

If the terminal is powered on or off with an ICC in place no spurious signals or
power perturbations shall appear at the interface contacts.  Contact activation and
deactivation sequences and timings, as described in sections I-2.1.2 and I-2.1.5
respectively shall be respected.

I-10

Part I - Electromechanical Characteristics and Protocols

2.  Card Session

This section describes all stages involved in a card session from insertion of the ICC
into the IFD through the execution of the transaction to the removal of the ICC from
the IFD.

### 2.1  Normal Card Session

This section describes the processes involved in the execution of a normal
transaction.

#### 2.1.1  Stages of a Card Session

A card session is comprised of the following stages:

1.  Insertion of the ICC into the IFD and connection and activation of the contacts.

2.  Reset of the ICC and establishment of communication between the terminal and

the ICC.

3.  Execution of the transaction(s).

4.  Deactivation of the contacts and removal of the ICC.

#### 2.1.2  ICC Insertion and Contact Activation Sequence

On insertion of the ICC into the IFD, the terminal shall ensure that all signal
contacts are in state L with values of VOL as defined in section I-1.4 and that VCC is
0.4 V or less before any contacts are physically made.  The IFD shall be able to
detect when the ICC is seated to within ±0.5 mm of the nominally correct position5
in the direction of insertion/withdrawal.  When the IFD detects that the ICC is
seated within this tolerance, and when all contacts have been physically made, the
contacts shall be activated as follows (see Figure I-2):

•  RST shall be maintained by the terminal in state L throughout the activation

sequence.

•  Following establishment of the physical contacts but prior to activation of I/O or

CLK, VCC shall be powered.

•  Following verification by the terminal that VCC is stable and within the limits
defined in section I-1.4.6, the terminal shall set its I/O line driver to reception
mode and shall provide CLK with a suitable and stable clock as defined in section
I-1.4.4.  The I/O line driver in the terminal may be set to reception mode prior to

5 The ‘nominally correct position’ is when the centres of the IFD contacts are exactly over the centres of
the ICC contacts located as specified in ISO 7816-2.

Part I - Electromechanical Characteristics and Protocols

I-11

application of the clock but shall be set to reception mode no later than 200 clock
cycles after application of the clock.

Note:  The terminal may verify the state of Vcc by measurement, by waiting sufficient time for it to
stabilise according to the design of the terminal, or otherwise.  The  state of the I/O line after the
terminal has set its I/O line driver to reception mode is dependent upon the state of the I/O line driver
in the ICC (see section I-2.1.3.1).

VCC

RST

CLK

I/O

Indeterminate

200cycles

Cardinserted
here

Figure I-2 - Contact Activation Sequence

#### 2.1.3  ICC Reset

The ICC shall answer to reset asynchronously using active low reset.

The means of transportation of the answer to reset (ATR) are described in section I-
3 and its contents are described in sections I-4.2 and I-4.3.

##### 2.1.3.1  Cold Reset

Following activation of the contacts according to section I-2.1.2, the terminal shall
initiate a cold reset and obtain an ATR from the ICC as follows (see Figure I-3):

•  The terminal shall apply CLK at a notional time T0.

•  Within a maximum of 200 clock cycles following T0, the ICC shall set its I/O line
driver to reception mode.  Since the terminal shall also have set its I/O line
driver to reception mode within this period, the I/O line is guaranteed to be in
state H no later than 200 clock cycles following time T0.

•  The terminal shall maintain RST in state L through time T0 and for a period of
between 40,000 and 45,000 clock cycles following time T0 to time T1, when it
shall set RST to state H.

•  The answer to reset on I/O from the ICC shall begin between 400 and 40,000

clock cycles after time T1 (time t1 in Figure I-3).

•

If the answer to reset from the ICC does not begin within this time, the terminal
shall initiate the deactivation sequence described in section I-2.1.5.

I-12

Part I - Electromechanical Characteristics and Protocols

VCC

RST

CLK

I/O

Indeterminate

200cycles

T0

t1

Answer to Reset

T1

Figure I-3 - Cold Reset Sequence

##### 2.1.3.2  Warm Reset

If the ATR received following a cold reset as described in section I-2.1.3.1 does not
conform to the specification in section I-4, the terminal shall initiate a warm reset
and obtain an ATR from the ICC as follows (see Figure I-4):

•  A warm reset shall start at a notional time T0’, at which time the terminal shall

set RST to state L.

•  The terminal shall maintain VCC and CLK stable and within the limits defined

in sections I-1.4.4 and I-1.4.6 throughout the warm reset sequence.

•  Within a maximum of 200 clock cycles following T0’, the ICC and terminal shall
set their I/O line drivers to reception mode.  The I/O line therefore is guaranteed
to be in state H no later than 200 clock cycles following time T0’.

•  The terminal shall maintain RST in state L from time T0’ for a period of

between 40,000 and 45,000 clock cycles following time T0’ to time T1’, when it
shall set RST to state H.

•  The answer to reset on I/O from the ICC shall begin between 400 and 40,000

clock cycles after time T1’ (time t1’ in Figure I-4).

•

If the answer to reset from the ICC does not begin within this time, the terminal
shall initiate the deactivation sequence described in section I-2.1.5.

VCC

RST

CLK

I/O

Indeterminate

200cycles

T0’

t1’

Answer to Reset

T1’

Figure I-4 - Warm Reset Sequence

Part I - Electromechanical Characteristics and Protocols

I-13

#### 2.1.4  Execution of a Transaction

Selection of the application in the ICC and the subsequent exchange of information
between the ICC and the terminal necessary to perform a transaction are described
in Part III of this specification, and in the ICC Application Specification for
Payment Systems.

#### 2.1.5  Contact Deactivation Sequence

As the final step in the card session, upon normal or abnormal termination of the
transaction (including withdrawal of the ICC from the IFD during a card session),
the terminal shall deactivate the IFD contacts as follows (see Figure I-5):

•  The terminal shall initiate the deactivation sequence by setting RST to state L.

•  Following the setting of RST to state L but prior to depowering VCC, the

terminal shall set CLK and I/O to state L.

•  Following the setting of RST, CLK, and I/O to state L but prior to physical

disconnection of the IFD contacts, the terminal shall depower VCC.  VCC shall be
0.4 V or less prior to physical disconnection of the IFD contacts.

VCC

RST

CLK

I/O

Indeterminate

Cardremoved
here

Figure I-5 - Contact Deactivation Sequence

### 2.2  Abnormal Termination of Transaction Process

If an ICC is prematurely removed from a terminal during execution of a transaction
at speeds of up to 1 m/s, the terminal shall be capable of sensing the movement of
the ICC relative to the IFD contacts, and of deactivating all IFD contacts in the
manner described in section I-2.1.5 before the relative movement exceeds 1 mm.  No
electrical or mechanical damage shall be caused to the ICC under these conditions.

Note:  For ‘sliding carriage’ type IFDs, it may be possible for the terminal to sense the movement of
the ICC/IFD contact sub-assembly relative to the main body of the IFD.  In this event, it is not
mandatory to be able to sense the movement of the ICC relative to the IFD contacts, but deactivation
of the contacts shall be complete before any electrical contact is broken between the ICC and IFD.

I-14

Part I - Electromechanical Characteristics and Protocols

3.  Physical Transportation of Characters

During the transaction process, data is passed bidirectionally between the terminal
and the ICC over the I/O line in an asynchronous half duplex manner.  A clock
signal is provided to the ICC by the terminal, and this shall be used to control the
timing of this exchange.  The mechanism of exchanging bits and characters is
described below.  It applies during the answer to reset and is also used by both
transmission protocols as described in section I-5.

### 3.1  Bit Duration

The bit duration used on the I/O line is defined as an elementary time unit (etu).  A
linear relationship exists between the etu on the I/O line and CLK frequency (f).

During the answer to reset, the bit duration is known as the initial etu, and is given
by the following equation:

initial etu

=

f

 seconds, where f is in Hertz

Following the answer to reset (and establishment of the global parameters F and D,
see section I-4), the bit duration is known as the current etu, and is given by the
following equation:

current etu

=

F
f
D

 seconds, where f is in Hertz

Note:  For the basic answer(s) to reset described in this specification, only values of F  = 372 and D = 1

are supported.  Thus the initial and current etus are the same and are given by

f

.  In the following

sections of this specification where etu is referred to, it is current etu that is meant unless otherwise
specified.

Throughout the card session, f shall be in the range 1 MHz to 5 MHz.

### 3.2  Character Frame

Data is passed over the I/O line in a character frame as described below.  The
convention used is specified in the initial character (TS) transmitted by the ICC in
the ATR (see section I-4.3.1).

Prior to transmission of a character, the I/O line shall be in state H.

A character consists of 10 consecutive bits (see Figure I-6):

•  1 start bit in state L

Part I - Electromechanical Characteristics and Protocols

I-15

•  8 bits, which comprise the data byte

•  1 even parity checking bit

The start bit is detected by the receiving end by periodically sampling the I/O line.
The sampling time shall be less than or equal to 0.2 etu.

The number of logic ones in a character shall be even.  The 8 bits of data and the
parity bit itself are included in this check but not the start bit.

The time origin is fixed as midway between the last observation of state H and the
first observation of state L.  The existence of a start bit shall be verified within
0.7 etu.  Subsequent bits shall be received at intervals of (n + 0.5 ± 0.2) etu (n being
the rank of the bit).  The start bit is bit 1.

Within a character, the time from the leading edge of the start bit to the trailing
edge of the nth bit is (n ± 0.2) etu.

The interval between the leading edges of the start bits of two consecutive
characters is comprised of the character duration (10 ± 0.2) etu, plus a guardtime.
Under error free transmission, during the guardtime both the ICC and the terminal
shall be in reception mode (I/O line in state H).  For T=0 only, if the ICC or terminal
as receiver detects a parity error in a character just received, it shall set I/O to state
L to indicate the error to the sender (see section I-5.2.3)

I/O

H

L

Start

Parity

Start

8 data bits

Guardtime

10 –  0.2 etu
Character Duration

Figure I-6 - Character Frame

At the terminal transport layer (TTL), data shall always be passed over the I/O line
most significant (m.s.) byte first.  The order of  bits within a byte (that is, whether
the least significant (l.s.) or m.s. bit is transferred first) is specified in character TS
returned in the answer to reset (see section I-4.3).

I-16

Part I - Electromechanical Characteristics and Protocols

4.  Answer to Reset

After being reset by the terminal as described in section I-2.1.3, the ICC answers
with a string of bytes known as the ATR.  These bytes convey information to the
terminal that defines certain characteristics of the communication to be established
between the ICC and the terminal.  The method of transporting these bytes, and
their meaning, is described below.

Note:  In sections I-4 and I-5, the m.s. bit of a character refers to bit b8 and the l.s. bit refers to bit b1.
A value in inverted commas is coded in hexadecimal notation, for example, ‘3F’.

### 4.1  Physical Transportation of Characters Returned at
Answer to Reset

This section describes the structure and timing of the characters returned at the
answer to reset.

The bit duration is defined in section I-3.1, and the character frame is defined in
section I-3.2.

During the answer to reset, the minimum interval between the leading edges of the
start bits of two consecutive characters shall be 12 initial etus, and the maximum
interval between the leading edges of the start bits of two consecutive characters
shall be 9600 initial etus.

The ICC shall transmit all the characters to be returned during an answer to reset
(warm or cold) within 19,200 initial etus6.  This time is measured between the
leading edge of the start bit of the first character (TS) and 12 initial etus after the
leading edge of the start bit of the last character.

### 4.2  Characters Returned by ICC at Answer to Reset

The number and coding of the characters returned by the ICC at the answer to reset
varies depending upon the transmission protocol(s) and the values of the
transmission control parameters supported.  This section describes two basic
answers to reset, one for ICCs supporting T=0 only and the other for ICCs
supporting T=1 only.  It defines the characters to be returned and the allowable
ranges of values for the transmission control parameters.  ICCs returning one of the
two answers to reset described here are assured correct operation and
interoperability in terminals conforming to this specification.

For proprietary reasons ICCs may optionally support more than one transmission
protocol.  Terminals shall support such ICCs provided that a negotiable mode
response is returned by the ICC and that the first offered protocol is either T=0 or

## 6  The maximum time allowed for the answer to reset varies according to clock frequency, since the
period represented by an etu is frequency dependent (see section 3.1).

Part I - Electromechanical Characteristics and Protocols

I-17

T=1, and shall continue the card session using the first offered protocol.  Support for
a mechanism in the terminal to select other than the first offered protocol is not
mandatory.

Also for proprietary reasons ICCs may optionally support other values of the
transmission control parameters at the issuer’s discretion.  However, such support
is considered outside the scope of this specification and such ICCs may be rejected
at terminals conforming to this specification, which need not have the corresponding
additional proprietary functionality required to support the ICC.

The characters returned by the ICC at the answer to reset for the two basic answers
to reset are shown in Tables I-11 and I-12.  The characters are shown in the order in
which they are sent by the ICC, that is, TS first.

If protocol type T=0 only is supported (character-oriented asynchronous
transmission protocol), the characters returned shall be as shown in Table I-11:

Character
TS
T0

TB1
TC1

Value
‘3B’ or ‘3F’
‘6x’

‘00’
‘00’ to ‘FF’

Remarks

Indicates direct or inverse convention
TB1 and TC1 present; x indicates the number of
historical bytes present
VPP not required
Indicates the amount of extra guardtime required.
Value ‘FF’ has a special meaning (see section I-
4.3.3.3)

Table I-11 - Basic ATR for T=0 Only

I-18

Part I - Electromechanical Characteristics and Protocols

If protocol type T=1 only is supported (block-oriented asynchronous transmission
protocol), the characters returned shall be as shown in Table I-12:

Character
TS
T0

TB1
TC1

TD1
TD2

TA3

TB3

TCK

Value
‘3B’ or ‘3F’
‘Ex’

‘00’
‘00’ to ‘FF’

‘81’
‘31’

‘10’ to ‘FE’

Remarks

Indicates direct or inverse convention
TB1 to TD1 present; x indicates the number of
historical bytes present
VPP not required
Indicates amount of extra guardtime required.
Value ‘FF’ has special meaning - see section I-
4.3.3.3
TA2 to TC2 absent; TD2 present; T=1 to be used
TA3 and TB3 present; TC3 and TD3 absent; T=1
to be used
Returns IFSI, which indicates initial value for
information field size for the ICC and IFSC of 16-
254 bytes
BWI = 0 to 4
CWI = 0 to 5

m.s. nibble ‘0’ to ‘4;’
l.s. nibble ‘0’ to ‘5’
See section I-4.3.5 Check character

Table I-12 - Basic ATR for T=1 Only

### 4.3  Character Definitions

This section provides detailed descriptions of the characters that may be returned at
the answer to reset.  The presence or absence of a character, and the allowable
range of values it may take (if present) if it is to conform to one of the basic ATRs is
indicated by ‘basic response’ in the description of each character.  The description of
a basic response (even though indicated by ‘shall’) is not intended to preclude the
use of other values of the characters, nor the omission/inclusion of a character at the
issuer’s discretion.  For example, the ICC may return additional characters if it
supports more than one transmission protocol (see section I-5).  However, only ICCs
returning a basic ATR, or an ATR supported by the minimum required terminal
functionality described below, are guaranteed to be supported correctly in
interchange.

Terminals conforming to this specification are only required (as a minimum) to
support the basic ATRs described here together with any additional requirements
specified in ‘terminal behaviour’.  Terminals may thus reject an ICC not returning
an ATR supported by this required functionality.  However, terminals may, in
addition, be capable of correctly interpreting an ATR that does not conform to this
specification but that is returned by an ICC for proprietary (for example, national)
use.  Such terminal functionality is not mandatory and is beyond the scope of this
specification.  As a general principle, a terminal should not reject an ICC returning
a non basic ATR if it is able to function correctly with the ATR that was returned.

Part I - Electromechanical Characteristics and Protocols

I-19

The maximum number of characters returned in the answer to reset (including the
historical bytes but not including TS) shall be 32.

In the following descriptions, if it is indicated that a terminal shall reject an ICC, it
means that the terminal shall issue a warm reset if applicable, or terminate the
card session by deactivating the ICC contacts.  Terminals shall be capable of
checking the parity of characters returned in the answer to reset, but not
necessarily as they are received.

#### 4.3.1  TS - Initial Character

TS performs two functions.  It provides a known bit pattern to the terminal to
facilitate bit synchronisation, and it indicates the logic convention to be used for the
interpretation of the subsequent characters.

Using inverse logic convention, a low state L on the I/O line is equivalent to a logic
one, and the m.s. bit of the data byte is the first bit sent after the start bit.  Using
direct logic convention, a high state H on the I/O line is equivalent to a logic one,
and the l.s. bit of the data byte is the first bit sent after the start bit.  The first four
bits LHHL are used for bit synchronisation.

Basic responses:  The ICC shall return TS with one of two values:

•

•

(H)LHHLLLLLLH - inverse convention, value ‘3F’

(H)LHHLHHHLLH - direct convention, value ‘3B’

Terminal behaviour: The terminal shall be capable of supporting both inverse and
direct convention and shall accept ICCs returning TS having a value of either ‘3B’ or
‘3F’.  An ICC returning any other value of TS shall be rejected.

Note:  It is strongly recommended that a value of ‘3B’ is returned by the ICC since a value of ‘3F’ may
not be supported in future versions of this specification.

4.3.2  T0 - Format Character

T0 is comprised of two parts.  The m.s. nibble (b5-b8) is used to indicate whether the
subsequent characters TA1 to TD1 are present.  Bits b5-b8 are set to the logic one
state to indicate the presence of TA1 to TD1, respectively.  The l.s. nibble (b1-b4)
indicates the number of optional historical bytes present (0 to 15).  (See Table I-13
for the basic response coding of character T0.)

Basic responses:  The ICC returns T0 = ‘6x’ if T=0 only is to be used, indicating that
characters TB1 and TC1 are present.  The ICC returns T0 = ‘Ex’ if T=1 only is to be
used, indicating that characters TB1 to TD1 are present.  The value of ‘x’ represents
the number of optional historical bytes to be returned.

I-20

Part I - Electromechanical Characteristics and Protocols

Terminal behaviour:  The terminal shall not reject an ICC returning any value for
T0 provided that the value returned correctly indicates and is consistent with the
interface characters TA1 to TD1 and historical bytes actually returned

T=0 only
T=1 only

b8

b7

b6

b5

b4

b3

b2

b1

Table I-13 - Basic Response Coding of Character T0

#### 4.3.3  TA1 to TC3 - Interface Characters

TA1 to TC3 convey information that shall be used during exchanges between the
terminal and the ICC subsequent to the answer to reset.  They indicate the values
of the transmission control parameters F, D, I, P, and N, and the IFSC, block
waiting time integer (BWI), and character waiting time integer (CWI) applicable to
T=1 as defined in ISO/IEC 7816-3.  The information contained in TA1 to TC1 and
TC2 shall apply to all subsequent exchanges irrespective of the protocol type to be
used.

4.3.3.1  TA1

TA1 conveys the values of FI and DI where:

•  FI is used to determine the value of F, the clock rate conversion factor, which
may be used to modify the frequency of the clock provided by the terminal
subsequent to the answer to reset

•  DI is used to determine the value of D, the bit rate adjustment factor, which may

be used to adjust the bit duration used subsequent to the answer to reset

See section I-3.1 for calculation of the bit duration subsequent to the answer to reset
(current etu).

Default values of FI = 1 and DI = 1 indicating values of F = 372 and D = 1,
respectively, shall be used during the answer to reset.

Basic response:  The ICC shall not return TA1 and thus the default values of
F = 372 and D = 1 shall continue be used during all subsequent exchanges.

Terminal behaviour:  The terminal shall not reject an ICC returning TA1 = ‘11’
(provided that bit b5 of T0 is set to 1) and shall continue to use the values of F  = 372
and D = 1 during all subsequent exchanges.

Note:  It is strongly recommended that new terminals shall be capable of correctly interpreting the l.s.
nibble of TA1 if it is returned (that codes the bit rate adjustment factor D), and of correctly
implementing values of D of 1, 2, or 4.  Future versions of this specification may support other values

Part I - Electromechanical Characteristics and Protocols

I-21

of D to improve data transfer rates between the TTL and ICC and a protocol type selection (PTS)
mechanism for selecting the value to be used.

4.3.3.2  TB1

TB1 conveys the values of PI1 and II where:

•  PI1 is specified in bits b1 to b5 and is used to determine the value of the

programming voltage P required by the ICC.  PI1 = 0 indicates that VPP is not
connected in the ICC.

•  II is specified in bits b6 and b7 and is used to determine the maximum

programming current I  required by the ICC.  This parameter is not used if PI1 =
0.

•  Bit 8 is not used and shall be set to logic zero.

Basic response:  The ICC shall return TB1 = ‘00’, indicating that VPP is not
connected in the ICC.

Terminal behaviour:  The terminal shall not reject an ICC returning TB1 of any
value provided b6 of T0 is set to 1, or an ICC not returning TB1 provided b6 of T0 is
set to 0, but shall not generate a VPP and shall continue the card session as though
TB1 = ‘00’ had been returned.

Note:  Existing terminals may maintain V PP in the idle state (see section I-1.3.3).

The basic response coding of character TB1 is shown in Table I-14:

b8

b7

b6

b5

b4

b3

b2

b1

Table I-14 - Basic Response Coding of Character TB1

4.3.3.3  TC1

TC1 conveys the value of N, where N is used to indicate the extra guardtime that
shall be added to the minimum duration between the leading edges of the start bits
of two consecutive characters for subsequent exchanges from the terminal to the
ICC.  N is binary coded over bits b1-b8 of TC1, and its value represents the number
of etus to be added as extra guardtime.  It may take any value between 0 and 255.
N = 255 has a special meaning and indicates that the minimum delay between the
start leading edges of two consecutive characters shall be reduced to 12 etus if T=0
is to be used, or 11 etus if T=1 is to be used.

Note:  TC1 applies only to the timing between two consecutive characters sent from the terminal to the
ICC.  It does not apply to the timing between consecutive characters sent from the ICC to the terminal,

I-22

Part I - Electromechanical Characteristics and Protocols

nor does it apply to the timing between two characters sent in opposite directions.  See sections I -
5.2.2.1 and I-5.2.4.2.2.

If the value of TC1 is in the range ‘00’ to ‘FE’, between 0 and 254 etus of extra
guardtime shall be added to the minimum character to character duration, which
for subsequent transmissions shall be between 12 and 266 etus.

If the value of TC1 = ‘FF’ the minimum character to character duration for
subsequent transmissions shall be 12 etus if T=0 is to be used, or 11 etus if T=1 is to
be used.

Basic response:  The ICC shall return TC1 with a value in the range ‘00’ to ‘FF’.

Terminal behaviour:  The terminal shall not reject an ICC not returning TC1
(provided that b7 of T0 is set to 0), but if it accepts such an ICC it shall continue the
card session as though TC1 = ‘00’ had been returned.

The basic response coding of character TC1 is shown in Table I-15:

b8

b7

b6

b5

b4

b3

b2

b1

Table I-15 - Basic Response Coding of Character TC1

Note:  It is strongly recommended that the value of TC1 be set to the minimum acceptable for the ICC.
Large values of TC1 lead to very slow communication between the terminal  and the ICC, and thus
lengthy transaction times.

4.3.3.4  TD1

TD1 indicates whether any further interface bytes are to be transmitted and
information concerning the protocol type(s) where:

•  The m.s. nibble is used to indicate whether the characters TA2 to TD2 are

present.  These bits (b5-b8) are set to the logic one state to indicate the presence
of TA2 to TD2 respectively.

•  The l.s. nibble provides information concerning the protocol type(s) to be used for

subsequent exchanges.

Basic responses:  The ICC shall not return TD1 if T=0 only is to be used, and
protocol type T=0 shall be used as a default for all subsequent transmissions.  The
ICC shall return TD1 = ‘81’ if T=1 only is to be used, indicating that TD2 is present
and that protocol type T=1 shall be used for all subsequent transmissions.

Terminal behaviour:  The terminal shall not reject an ICC returning a TD1 with the
m.s. nibble having any value (provided that the value returned correctly indicates
and is consistent with the interface characters TA2 to TD2 actually returned), and

Part I - Electromechanical Characteristics and Protocols

I-23

the l.s. nibble having a value of ‘0’ or ‘1’.  The terminal shall reject an ICC returning
other values of TD1.

The basic response coding of character TD1 is shown in Table I-16:

b8

b7

b6

b5

b4

b3

b2

b1

T=1

Table I-16 - Basic Response Coding of Character TD1

4.3.3.5  TA2

The presence or absence of TA2 indicates whether the ICC is operating in specific
mode or negotiable mode respectively.

Basic response:  The ICC shall not return TA2; the absence of TA2 indicates the
negotiable mode of operation.

Terminal behaviour:  The terminal shall not reject an ICC returning TA2 providing
that it is able to support the exact conditions indicated by the ICC in the answer to
reset, and immediately uses those conditions.

4.3.3.6  TB2

TB2 conveys PI2 that is used to determine the value of programming voltage P
required by the ICC.  When present it overrides the value indicated by PI1 returned
in TB1.

Basic response:  The ICC shall not return TB2.

Terminal behaviour:  The terminal shall not reject an ICC returning TB2 but shall
not generate VPP irrespective of whether TB2 is returned or not, or what its value is
if it is returned.

Note:  Existing terminals may maintain V PP in the idle state (see section I-1.3.3).

4.3.3.7  TC2

TC2 is specific to protocol type T=0 and conveys the work waiting time integer (WI)
that is used to determine the maximum interval between the start leading edge of
any character sent by the ICC and the start leading edge of the previous character
sent either by the ICC or the terminal (the work waiting time).  The work waiting
time is given by 960 x D x WI.

Basic response:  The ICC shall not return TC2 and a default value of WI = 10 shall
be used during subsequent communication.

Terminal behaviour:  The terminal shall not reject an ICC returning TC2 = 10.

I-24

Part I - Electromechanical Characteristics and Protocols

4.3.3.8  TD2

TD2 indicates whether any further interface bytes are to be transmitted and the
protocol type to be used for subsequent transmissions, where:

•  The m.s. nibble is used to indicate whether the characters TA3 to TD3 are

present.  These bits (b5-b8) are set to the logic one state to indicate the presence
of TA3 to TD3, respectively.

•  The l.s. nibble indicates the protocol type to be used for subsequent exchanges.  It

shall take the value ‘1’ as T=1 is to be used.

Basic responses:  The ICC shall not return TD2 if T=0 is to be used, and the protocol
type T=0 shall be used as a default for all subsequent transmissions.  The ICC shall
return TD2 = ‘31’ if T=1 is to be used, indicating that TA3 and TB3 are present and
that protocol type T=1 shall be used for all subsequent transmissions.

Terminal behaviour:  The terminal shall not reject an ICC returning TD2 with the
m.s. nibble having any value (provided that the value returned correctly indicates
and is consistent with the interface characters TA3 to TD3 actually returned), and
the l.s. nibble having a value of ‘1’, or ‘E’.  The terminal shall reject an ICC
returning other values of TD2.

The basic response coding of character TD2 is shown in Table I-17:

b8

b7

b6

b5

b4

b3

b2

b1

T=1

Table I-17 - Basic Response Coding of Character TD2

4.3.3.9  TA3

TA3 returns the information field size integer for the ICC ( IFSI), which determines
the IFSC, and specifies the maximum length of the information field (INF) of blocks
that can be received by the card.  It represents the length of IFSC in bytes and may
take any value between ‘01’ and ‘FE’.  Values of ‘00’ and ‘FF’ are reserved for future
use.

Basic response:  The ICC shall return TA3 with a value in the range ‘10’ to ‘FE’ if
T=1 is to be used indicating an initial IFSC in the range 16 to 254 bytes.

Terminal behaviour:  The terminal shall not reject an ICC not returning TA3
(provided that b5 of TD2 is set to 0), but if it accepts such an ICC it shall continue
the card session using a value of ‘20’ for TA3.  The terminal shall reject an ICC
returning TA3 having a value in the range ‘00’ to ‘0F’ or a value of ‘FF’.

The basic response coding of character TA3 is shown in Table I-18:

Part I - Electromechanical Characteristics and Protocols

I-25

b8

b7

b6

b5

b4

b3

b2

b1

T=1

‘00’ to ‘0F’ and ‘FF’ not allowed

Table I-18 - Basic Response Coding of Character TA3

4.3.3.10  TB3

TB3 indicates the values of the CWI and the BWI used to compute the CWT and
BWT respectively.  TB3 is comprised of two parts.  The l.s. nibble (b1-b4) is used to
indicate the value of CWI, whilst the m.s. nibble (b5-b8) is used to indicate the value
of BWI.

Basic response:  The ICC shall return TB3 with the l.s. nibble in the range ‘0’ to ‘5’,
and the m.s. nibble in the range ‘0’ to ‘4’ if T=1 is to be used, indicating values of 0 to
5 for CWI and 0 to 4 for BWI.

The basic response coding of character TB3 is shown in Table I-19:

b8

T=1

b6

b5

b2
b7
y
xxx is in the range 000 to 100
yyy is in the range 000 to 101

b4

b3
y

b1
y

Table I-19 - Basic Response Coding of Character TB3

4.3.3.11  TC3

TC3 indicates the type of block error detection code to be used.  The type of code to
be used is indicated in b1, and b2 to b8 are not used.

Basic response: The ICC shall not return TC3 indicating longitudinal redundancy
check (LRC) as the error code to be used.

#### 4.3.4  TCK - Check Character

TCK has a value that allows the integrity of the data sent in the ATR to be checked.
The value of TCK is such that the exclusive-ORing of all bytes from T0 to TCK
inclusive is null.

Basic responses:  The ICC shall not return TCK if T=0 only is to be used.  In all
other cases TCK shall be returned by the ICC.

Terminal behaviour:  The terminal shall reject an ICC returning TCK if T=0 only is
to be used, or an ICC not returning TCK in all other cases.  The terminal shall be
able to evaluate TCK if it is returned.

I-26

Part I - Electromechanical Characteristics and Protocols

Note:  The description of basic responses and terminal behaviour for TCK apply only to ICCs
supporting T=0 and/or T=1.  If for proprietary reasons T=14 is to be supported by an ICC, requirements
with respect to TCK are dependent upon the specification of the protocol and are beyond the scope of
this specification.

### 4.4  Sequence and Conformance of Answer to Reset

Following activation of the ICC contacts as described in section I-2.1.2 the terminal
shall initiate a cold reset as described in section I-2.1.3.1.

•

•

•

•

•

If the bytes returned by the ICC in answer to the cold reset do not conform to
sections I-4.2 and I-4.3, or the ATR from the ICC is not complete within 19,200
initial etus as described in section I-4.1, the terminal shall not immediately
abort the card session but shall issue a warm reset as described in section I-
2.1.3.2.

If the answer to the cold reset does conform to this specification and is returned
within 19,200 initial etus, the terminal shall proceed with the card session using
the parameters returned.

If a warm reset is initiated by the terminal as described above and the bytes
returned by the ICC in answer to the warm reset do not conform to sections I-4.2
and I-4.3, or the ATR from the ICC is not complete within 19,200 initial etus as
described in section I-4.1, the terminal shall abort the card session by
deactivating the ICC contacts in the sequence described in section I-2.1.5.

If the answer to the warm reset does conform to this specification and is
returned within 19,200 initial etus, the terminal shall proceed with the card
session using the parameters returned.

If during the answer to either a cold reset or a warm reset the time between the
leading edges of the start bits of two consecutive characters returned by the ICC
exceeds 9,600 initial etus, the terminal shall abort the card session by
deactivating the ICC contacts in the sequence described in section I-2.1.5.

### 4.5  Answer to Reset - Flow at the Terminal

Figure I-7 illustrates an example of the process of an ICC returning an ATR to the
terminal and the checks performed by the terminal to ensure conformance to section
I-4.

Part I - Electromechanical Characteristics and Protocols

I-27

Start

Set Case = 1
(See Note 1)

Cold Reset

Are TCK
(if present) and
parity OK?

No

ABORT
(see Note 3)

Note 1:
’Case’ is a process variable used to indicate
whether a cold or warm reset is operative.
Case = 1 for a cold reset, and Case = 2
for a warm reset.

Warm Reset

Set Case = 2

Yes

Note 2:
If the process aborts at this
point, the ICC may be a non
financial sector card acceptable
in this terminal by business
agreement.  The terminal should
be primed to accept the card by
special processing prior to its
insertion.  This could be done by
including a special button on the
terminal.  Processing would then
be proprietary.

Yes

Is ATR OK?

No

Is Case = 1?

No

ABORT
(see Note 2)

Note 3:
If the process aborts at this
point, reset of the ICC may
be retried following removal
of the card from the
terminal and undertaking
corrective action as
required.  An appropriate
message should be
displayed on the terminal.

Yes

Continue using parameters
determined above
OR
see Note 4

ATR is OK if:
The parameters and structure of the ATR
returned by the ICC conform
to the requirements of section 8
OR
a proprietary ATR is recognised

Note 4:
A proprietary transaction session beyond
the scope of this specification may be
initiated at this point by using a protocol
type selection procedure.

Figure I-7 - ATR - Example Flow at the Terminal

I-28

Part I - Electromechanical Characteristics and Protocols

5.  Transmission Protocols

This section defines the structure and processing of commands initiated by the
terminal for transmission control and for specific control in asynchronous half
duplex transmission protocols.

Two types of protocol are defined, character protocol (T=0) and block protocol (T=1).
ICCs shall support either protocol T=0 or protocol T=1.  Terminals shall support
both protocol T=0 and T=1. The protocol to be used for subsequent communication
between the ICC and terminal is indicated in TD1, and shall be T=0 or T=1.  If TD1
is absent in the ATR, T=0 is assumed.  The protocol indicated by the ICC applies
immediately after the answer to reset, as there is no PTS procedure.  Other
parameters provided in the ATR and relevant to a specific protocol are defined in
the respective parts of this section.

The protocols are defined according to the following layering model:

•  Physical layer, which describes the exchanges of bits and is common to both

protocols.

•  Data link layer, which includes the following sub-definitions:

-  Character frame, defining the exchanges of characters common to both

protocols.

-  Character protocol T=0, defining the exchange of characters specific to

T=0.

-  Error detection and correction specific to T=0.

-  Block protocol T=1, defining the exchanges of blocks specific to T=1.

-  Error detection and correction specific to T=1.

•  Transport layer, which defines the transmission of application-oriented messages

as specific to each protocol.

•  Application layer, which defines the exchange of messages according to an

application protocol that is common to both transmission protocols.

### 5.1  Physical Layer

Both protocols T=0 and T=1 use the physical layer and character frame as defined
in section I-3.

Part I - Electromechanical Characteristics and Protocols

I-29

### 5.2  Data Link Layer

This section describes the timing, specific options, and error handling for protocols
T=0 and T=1.

#### 5.2.1  Character Frame

The character frame as defined in section I-3.2 applies to all messages exchanged
between the ICC and the terminal.

#### 5.2.2  Character Protocol T=0

##### 5.2.2.1  Specific Options - Character Timing for T=0

The minimum interval between the leading edges of the start bits of two consecutive
characters sent by the terminal to the ICC shall be between 12 and 266 etus as
indicated by the value of TC1 returned at the answer to reset (see sections I-4.2 and
I-4.3).

The minimum interval between the leading edges of the start bits of two consecutive
characters sent by the ICC to the terminal shall be 12 etus

The maximum interval between the start leading edge of any character sent by the
ICC and the start leading edge of the previous character sent either by the ICC or
the terminal (the work waiting time) shall not exceed 960 x D x WI = 9600 etus.
(The bit rate conversion factor, D, shall have a default value of 1.  WI shall have a
default value of 10 as TC2 is not returned in the ATR.)

The minimum interval between the leading edges of the start bits of two consecutive
characters sent in opposite directions shall be 16 etus.

Note:  The minimum interval between the leading edges of the start bits of two consecutive characters
sent by the terminal to the ICC is always governed by the value of TC1, and may be less than the
minimum interval of 16 etus allowed between two characters sent in opposite directions.

##### 5.2.2.2  Command Header

A command is always initiated by the terminal application layer (TAL) which sends
an instruction via the TTL to the ICC in the form of a five byte header called the
command header.  The command header is comprised of five consecutive bytes,
CLA, INS, P1, P2, and P3, where:

•  CLA is the command class.

•  INS is the instruction code.

•  P1 and P2 contain additional instruction specific parameters.

I-30

Part I - Electromechanical Characteristics and Protocols

•  P3 indicates either the length of data to be sent with the command to the ICC, or
the maximum length of data expected in the response from the ICC, depending
on the coding of INS.

These bytes together with any data to be sent with the command constitute the
command transport protocol data unit (C-TPDU) for T=0.  The mapping of the
command application protocol data unit (C-APDU) onto the C-TPDU is described in
section I-5.3.

The TTL transmits the five-byte header to the ICC and waits for a procedure byte.

##### 5.2.2.3  Procedure Byte

Following reception of a command header by the ICC, the ICC shall return a
procedure byte to the TTL.

The procedure byte indicates to the TTL what action it shall take next.  The coding
of the byte and the action that shall be taken by the TTL is shown in Table I-20.

Procedure Byte Value

Action

(i)

Equal to INS byte

(ii)

Equal to complement of
INS byte ( INS )

(iii)

 ‘60’

(iv)

‘6x’ or ‘9x’ except ‘60’
(procedure byte or status
word SW1)

All remaining data bytes shall be transferred by
the TTL, or the TTL shall be ready to receive all
remaining data bytes from the ICC

Next data byte shall be transferred by the TTL,
or the TTL shall be ready to receive the next data
byte from the ICC

TTL shall provide additional work waiting time
as defined in this section

TTL shall wait for a further procedure byte or
status word SW2

Table I-20 - Terminal Response to Procedure Byte

In cases (i), (ii), and (iii), after the action has taken place the TTL shall wait for
another procedure byte.

In case (iv), after the second procedure byte or status word SW2 has been received,
the TTL shall proceed as follows:

•  If the procedure byte is ‘61’, the TTL shall send a GET RESPONSE command

header to the ICC with a maximum length of ‘xx’, where ‘xx’ is the value of SW2.

•  If the procedure byte is ‘6C’, the TTL shall immediately resend the previous

command header to the ICC using a length of ‘xx’, where ‘xx’ is the value of SW2.

Part I - Electromechanical Characteristics and Protocols

I-31

•  If the procedure byte is ‘6x’ (except ‘60’, ‘61’, and ‘6C’) or ‘9x’ (that is, status), the
TTL shall return the status words (together with any appropriate data - see
section I-5.3.1) to the TAL in the response APDU (R-APDU) and await a further
C-APDU.

Both the TTL and ICC shall know implicitly at any point during exchange of
commands and data between the TTL and the ICC what the direction of data flow is
and whether it is the TTL or the ICC that is driving the I/O line.

##### 5.2.2.4  Transportation of C-APDUs

A C-APDU containing only command data to be sent to the ICC, or only expecting
data in response from the ICC (cases 2 and 3 in section I-5.4), is mapped without
change onto a T=0 C-TPDU.  A C-APDU that contains and expects no data, or a
C-APDU that requires data transmission to and from the ICC (cases 1 and 4 in
section I-5.4) is translated according to the rules defined in section I-5.3 for
transportation by a C-TPDU for T=0.

#### 5.2.3  Error Detection and Correction for T=0

This procedure is mandatory for T=0 but does not apply during the answer to reset.

If a character is not received correctly or is received correctly but with incorrect
parity, the receiver shall indicate an error by setting the I/O line to state L at time
(10.5 ± 0.2) etus following the leading edge of the start bit of the character for a
minimum of 1 etu and a maximum of 2 etus.

The transmitter shall test the I/O line (11 ± 0.2) etus after the leading edge of the
start bit of a character was sent, and assumes that the character was correctly
received if the I/O line is in state H.

If the transmitter detects an error, it shall repeat the disputed character after a
delay of at least 2 etus following detection of the error.  The transmitter shall repeat
the same disputed character a maximum of three more times.

#### 5.2.4  Block Protocol T=1

The protocol consists of blocks transmitted between the TAL and the ICC to convey
command and R-APDUs and transmission control information (for example,
acknowledgment).

The data link layer block frame structure, specific options of the protocol, and
protocol operations (including error handling) are defined below.

##### 5.2.4.1  Block Frame Structure

The character frame as defined in section I-3.2 applies.  Character by character
parity checking is not mandatory for T=1.

I-32

Part I - Electromechanical Characteristics and Protocols

The block is structured as follows (see Table I-21):

•  Mandatory prologue field

•  Optional information field

•  Mandatory epilogue field

Node
Address
(NAD)
1 byte

Prologue Field
Protocol
Control Byte
(PCB)
1 byte

Length
(LEN)

Information Field Epilogue Field
APDU or Control
Information (INF)

Error
Detection
Code (EDC)
1 byte

1 byte

0-254 bytes

Table I-21 - Structure of a Block

##### 5.2.4.1.1  Prologue Field

The prologue field consists of three mandatory bytes:

•  Node address to identify source and intended destination of the block and to

provide VPP state control

•  Protocol control byte to control data transmission

•  Length of the optional information field

##### 5.2.4.1.1.1  Node Address

Bits b1-b3 of NAD indicate the source node address (SAD) of the block, whilst bits
b5 -b7 indicate the intended destination node address (DAD) of the block.  Bits
b4 and b87 are unused and shall be set to 0.

The use of node addressing by a terminal is optional, but ICCs using protocol type
T=1 shall support node addressing as described in this section.  The following rules
apply:

•  If node addressing is not to be used, the SAD and DAD in the first block sent by

the terminal to the ICC shall both be set to zero.

•  If node addressing is to be used, the SAD and DAD in the first block sent by the
terminal to the ICC shall have different values (one of which may be zero).

•  If node addressing is used, the NAD in the first valid I-block or S-block received
by the ICC during a card session shall establish the terminal and ICC node

7 Defined in ISO/IEC 7816 as VPP control.  A value of 0 indicates that VPP shall be maintained in the
idle state.

Part I - Electromechanical Characteristics and Protocols

I-33

addresses to be used throughout the card session.  Any subsequent block sent
from the terminal to the ICC during the same card session shall use the same
NAD.  The node addresses thus established shall apply to blocks of all types.

•  Any block sent from the ICC to the terminal during a card session shall use the
node addresses established in the first block sent from the terminal to the ICC
during that session. (Note that the source and destination addresses used in
blocks sent from the terminal to the ICC become the destination and source
addresses respectively in blocks sent from the ICC to the terminal)

•  If during the card session the ICC receives a block with a NAD different to that
established  at  the  start  of  the  card  session,  it  shall  respond  with  an  R-block  to
the DAD established at the start of the session

##### 5.2.4.1.1.2  Protocol Control Byte

The PCB codes the type of block.  There are three types of blocks defined as follows:

•

Information block (I-block) used to convey APDUs.

•  Receive-ready block (R-block) used to convey acknowledgments (ACK or NAK).

•  Supervisory block (S-block) used to exchange control information.

The coding of the PCB depends on its type and is defined in Tables I-22 to I-24.

b8
b7
b6

Sequence number
Chaining (more data)
b5-b1 Reserved for future use (RFU)

Table I-22 - Coding of the PCB of an I-block

b8
b7
b6
b5
b4-b1

Sequence number
0 = Error free
1 = EDC and/or parity error
2 = Other error(s)
Other values RFU

Table I-23 - Coding of the PCB of an R-block

I-34

Part I - Electromechanical Characteristics and Protocols

b8
b7
b6

b5-b1

0 = Request
1 = Response
0 = Resynchronisation request
1 = Information field size request
2 = Abort request
3 = Extension of BWT request
4 = VPP error8
Other values RFU

Table I-24 - Coding of the PCB of a S-block

##### 5.2.4.1.1.3  Length

The LEN codes the length of the INF part of the block.  It ranges from 1 to 254.

Note:  This specification does not support I-blocks with LEN = 0.

##### 5.2.4.1.2  Information Field

The INF is conditional.  When present in an I-block, it conveys application data.
When present in a S-block, it conveys control information.  An R-block shall not
contain an INF.

##### 5.2.4.1.3  Epilogue Field

The Epilogue Field contains the EDC of the transmitted block.  A block is invalid
when a parity error and/or an EDC error occurs.  This specification only supports
the LRC as EDC.  The LRC is one byte in length and is calculated as the exclusive-
OR of all the bytes starting with the NAD and including the last byte of INF, if
present.

Note:  TCi (i > 2), which indicates the type of error detection code to be used, is not returned by the
ICC in the ATR.  The normal default of the LRC is thus used for the EDC.

##### 5.2.4.1.4  Block Numbering

I-blocks are numbered using a modulo-2 number coded on one bit.  The numbering
system is maintained independently at the ICC and the terminal as senders.  The
value of the number starts with zero for the first I-block sent after the answer to
reset by a sender and is incremented by one after sending each I-block.  The number
is reset to zero by the sender after resynchronisation.

R-blocks are numbered using a modulo-2 number coded on one bit.  When used to
acknowledge an I-block during chaining, the R-block carries the number of the next

8 Not used by ICCs and terminals conforming to this specification.

Part I - Electromechanical Characteristics and Protocols

I-35

expected I-block.  When used to request the repetition of a block the R-block carries
the number of the received block.
A S-block carries no number.

##### 5.2.4.2  Specific Options

This section defines the information field sizes and timings to be used with protocol
type T=1.

##### 5.2.4.2.1  Information Field Sizes

The IFSC is the maximum length of the information field of blocks that can be
received by the ICC, and is defined as follows.  At the answer to reset the IFSI is
returned by the ICC in TA3 indicating the size of the IFSC that can be
accommodated by the ICC.  IFSI may take values in the range ‘10’ to ‘FE’ that code
values for IFSC in the range 16 to 254 bytes.  The maximum block size that can be
received by the ICC is therefore  (IFSC + 3 + 1) bytes including the prologue and
epilogue fields.  The size established during the answer to reset shall be used
throughout the rest of the card session or until a new value is negotiated by the ICC
by sending a S(IFS request) block to the terminal.

The information field size for the terminal (IFSD) is the maximum length of the
information field of blocks that can be received by the terminal. The initial size
immediately following the answer to reset shall be 32 bytes, and this size shall be
used throughout the rest of the card session or until a new value is negotiated by
the terminal by sending a S(IFS request) block to the ICC.

Note:  In order to avoid slow ICC to terminal communications, it is strongly recommended that the
terminal supports an IFSD of 254 bytes.

##### 5.2.4.2.2  Timing for T=1

The minimum interval between the leading edges of the start bits of two consecutive
characters sent by the terminal to the ICC shall be between 11 and 266 etus as
indicated by the value of TC1 returned at the answer to reset (see sections I-4.2 and
I-4.3).

The minimum interval between the leading edges of the start bits of two consecutive
characters sent by the ICC to the terminal shall be 11 etus

The maximum interval between the leading edges of the start bits of two
consecutive characters in the same block (the CWT shall not exceed (2CWI + 11) etus.
The CWI shall have a value of 0 to 5 as described in section I-4.3.3.6, and thus CWT
lies in the range 12 to 43 etus.

The maximum interval between the leading edge of the start bit of the last
character that gave the right to send to the ICC and the leading edge of the start bit
of the first character sent by the ICC (the BWT) shall not exceed

I-36

Part I - Electromechanical Characteristics and Protocols

{(2BWI x 960) + 11} etus.  The BWI shall have a value in the range 0 to 4 as described
in section I-4.3.3.6, and thus BWT lies in the range 971 to 15,371 etus.

The minimum interval between the leading edges of the start bits of two consecutive
characters sent in opposite directions (the block guard time, BGT) shall be 22 etus.

Note:  In general, for values of FI and DI other than 1, BWT is c alculated using the formula:

BWT

=

BWI

D

F

÷ +

etu

##### 5.2.4.3  Error Free Operation

The protocol rules for error free operation are as follows:

•  The first block transmitted after the answer to reset shall be sent by the

terminal to the ICC and shall be either an I-block or a S-block.

•

•

•

If the terminal wishes to change the size of the IFSD from the initial value of 32
bytes, it shall send a S(IFS request) block to the ICC.  The PCB of the S(IFS
request) block shall have the value ‘C1’ indicating a request to change the IFSD.
The INF field shall contain a byte the value of which indicates the size in bytes
of the requested new IFSD.  This byte shall have a value in the range ‘20’ to ‘FE’.
The ICC shall return a S(IFS response) block to the terminal acknowledging the
change to the size of the IFSD.  The PCB of the S(IFS response) block sent in
response shall have the value ‘E1’, and the INF field shall have the same value
as the INF field of the block requesting the change.

If the ICC wishes to change the size of the IFSC from the initial value indicated
at the answer to reset, it shall send a S(IFS request) block to the terminal.  The
PCB of the S(IFS request) block shall have the value ‘C1’ indicating a request to
change the IFSC.  The INF field shall contain a byte the value of which indicates
the size in bytes of the requested new IFSC.  This byte shall have a value in the
range ‘10’ to ‘FE’.  The terminal shall return a S(IFS response) block to the ICC
acknowledging the change to the size of the IFSC.  The PCB of the S(IFS
response block sent in response shall have the value ‘E1’, and the INF field shall
have the same value as the INF field of the block requesting the change.
If node addressing is to be used, the SAD and DAD in the first block transmitted
by the terminal shall be set to the values to be used throughout the rest of the
card session.  If node addressing is not to be used the SAD and DAD in the first
block transmitted by the terminal shall be set to zero.

•  During the card session, only blocks as defined in this section shall be

exchanged.  The half duplex block protocol consists of transmitting blocks
alternately by the terminal and the ICC.  When the sender has transmitted a
complete block, the sender switches to the receiving state.

·
·
æ
Ł
ç

ł
æ
Ł
ç

ł
÷

Part I - Electromechanical Characteristics and Protocols

I-37

•  When the receiver has received the number of characters in accordance with the

value of LEN and the EDC, the receiver gains the right to send.

•  The receiver shall acknowledge an I-block transmitted by the sender.  The
acknowledgment is indicated in the sequence number of the I-block, or the
R-block if chaining is in use (except the last block in a chain), that the receiver
returns to the sender.

•  An I-block is considered by the sender to be acknowledged when the sequence

number of the I-block received in response differs from the sequence number of
the previously received I-block.  If no I-block was previously received, the
sequence number of the I-block sent in response shall be 0.

•  During chaining, an I-block is considered by the sender to be acknowledged
when the sequence number of the R-block sent in response differs from the
sequence number of the I-block being acknowledged.

•

If the ICC requires more than the BWT to process the previously received
I-block, it sends a waiting time extension request S(WTX request) block, where
the INF contains the one-byte binary integer multiplier of the BWT value
requested.  The terminal shall acknowledge by sending a waiting time extension
response S(WTX response) block with the same value in the INF.  The time
allocated starts at the leading edge of the last character of the S(WTX response)
block.

•  S-blocks are only used in pairs.  A S(request) block is always followed by a

S(response) block.

When synchronisation as outlined above is lost, the procedure described in section I-
5.2.5 shall apply.

##### 5.2.4.4  Chaining

When the sender has to transmit data of length greater than IFSC or IFSD bytes, it
shall divide it into several consecutive I-blocks.  The transmission of these multiple
I-blocks is achieved using the chaining function described below.

The chaining of I-blocks is controlled by b6 of the PCB.  The coding of b6 is as
follows:

•  b6 = 0

Last block of the chain

•  b6 = 1

Subsequent block follows

Any I-block with b6 = 1 shall be acknowledged by an R-block according to section I-
5.2.4.1.

I-38

Part I - Electromechanical Characteristics and Protocols

The last block of the chain with b6 = 0 shall be acknowledged by either an I-block if
correctly received, or an R-block if incorrectly received.

##### 5.2.4.4.1  Rules for Chaining

The ICC and the TTL shall support chaining, and chaining is only possible in one
direction at a time.  The following rules for chaining apply:

•  When the terminal is the receiver, the terminal shall accept a sequence of

chained I-blocks sent from the ICC of length £  IFSD bytes per block.

•  When the terminal is the receiver, the terminal shall reject an I-block sent by the
ICC of length > IFSD using an R-block with bits b4-b1 of the PCB having a value
of ‘2’ (see Table I-23).

•  When the ICC is the receiver, the ICC shall accept a sequence of chained I-blocks

sent from the terminal of length £  IFSC bytes per block.

•  When the ICC is the receiver, the ICC shall reject an I-block sent by the terminal
of length > IFSC using an R-block with bits b4-b1 of the PCB having a value of ‘2’
(see Table I-23).

•  When the ICC is the sender, the ICC shall send chained I-blocks of length £  IFSD

bytes per block.

•  When the terminal is the sender, the terminal shall send chained I-blocks of

length £  IFSC bytes per block.

##### 5.2.4.4.2  Construction of Chained Blocks

C-APDUs are transported from the TTL to the ICC in the INF field of I-blocks (see
section I-5.3.2).  If a C-APDU is too large to fit in one block, it is chained over
several as illustrated in the following example.

Block(1)

CLA INS P1 P2

Lc

Data

Block(2)

Block(n)

Data

Data

Data

Data

Le

Data

Data

If the data and status returned by the ICC is too large to fit in one block, it may also
be chained over several I-blocks as follows.

Part I - Electromechanical Characteristics and Protocols

I-39

Block(1)

Block(2)

Block(n)

Data

Data

Data

Data

Data

Data

Data

Data

SW1 SW2

Note:  The above examples are for a case 4 command and show only the INF fields of the chained
blocks.  Each block also has a prologue and epilogue field.   All chained blocks shall contain an INF field
having a length in the range 1 to IFSD bytes if the ICC is the sender or 1 to IFSC bytes if the terminal
is the sender.

#### 5.2.5  Error Detection and Correction for T=1

The following errors shall be detected by the TTL:

•  Transmission error (incorrect parity and/or an EDC error) or BWT time-out.

Note:  While character parity errors may be detected on a character by character basis, character
repetition shall not be implemented when using T=1.

•  Loss of synchronisation (under run or overrun of the number of characters).

•  Protocol error (infringement of the rules of the protocol).

•  Abort request for a chain of blocks.

Error recovery is attempted in the following manner.

The TTL shall attempt error recovery by trying the following techniques in the
order shown.

1.  Retransmission of blocks

2.  Deactivation of the ICC contacts

The ICC shall attempt error recovery by trying the following techniques in the order
shown.

1.  Retransmission of blocks

2.  Become unresponsive

##### 5.2.5.1  Protocol Rules for Error Handling

The following rules apply for error handling and correction.  In each case where a
R-block is sent, the l.s. nibble shall be set to an appropriate value as defined in
Table I-23.

I-40

Part I - Electromechanical Characteristics and Protocols

•  If the first block received by the ICC after the answer to reset is invalid, it shall

return an R-block to the TTL with b5 = 0 and NAD = 0.

•  If there is no response from the ICC to any block sent by the TTL within time

BWT, the TTL shall terminate the card session by deactivating the ICC contacts.

•  If an invalid block is received in response to an I-block, the sender shall transmit

a R-block with b5 set to the number of the expected I-block.

•  If an invalid block is received in response to a R-block, the sender shall

retransmit the R-block.

•  If a S(... response) block is not received in response to a S(... request) block, the

sender shall retransmit the S(... request) block.

•  If an invalid block is received in response to a S(... response) block, the sender

shall transmit a R-block with b5 set to the number of the next expected I-block.

•  If the TTL has sent a block a maximum of three times in succession, or the ICC
has sent a block a maximum of twice in succession without obtaining a valid
response, the TTL shall terminate the card session by deactivating the ICC
contacts.

  Note:  Resynchronisation is not required by this specification.  If for proprietary reasons the

terminal supports resynchronisation, it may attempt this by sending a S(RESYNCH request) to try
to obtain a valid response (a S(RESYNCH response)) from the ICC before terminating the card
session.

•  If under run or overrun is detected by the receiver, it shall wait CWT or BWT,

whichever is the greater, before transmitting.

•  The ICC shall send a S(IFS request) block a maximum of three times in

succession in an attempt to obtain a valid S(IFS response) from the TTL.  After
three unsuccessful attempts, it shall remain in receive mode.

•  A S(ABORT request) shall not be sent by the TTL.  If the TTL receives a
S(ABORT request) from the ICC, it shall terminate the card session by
deactivating the ICC contacts.

  Note:  Transaction abortion is not required by this specification.  If an ICC or terminal supports
abortion for proprietary reasons it may issue a S(ABORT request), but note that it will receive an
invalid response if the receiver does not also support abortion.  In this event the card session will be
terminated according to the rules above.  If a terminal optionally supporting abortion receives a
S(ABORT request) from an ICC it may return a S(ABORT response) rather than terminating the
card session.

Part I - Electromechanical Characteristics and Protocols

I-41

### 5.3  Terminal Transport Layer (TTL)

This section describes the mechanism by which command and response APDUs are
transported between the terminal and the ICC.  APDUs are command or response
messages, and since both command and response messages may contain data the
TTL shall be capable of managing the four cases defined in section I-5.4.  The
construction of C-APDUs and R-APDUs are described in sections I-5.4.1 and I-5.4.2,
respectively.

The C-APDU is passed from the TAL to the TTL where it is mapped in a manner
appropriate to the transmission protocol to be used before being sent to the ICC.
Following processing of the command by the ICC, data (if present) and status are
returned by the ICC to the TTL, which maps it onto the R-APDU.

#### 5.3.1  Transport of APDUs by T=0

This section describes the mapping of C-APDUs and R-APDUs, the mechanism for
exchange of data between the TTL and the ICC, and the use of the GET RESPONSE
command for retrieval of data from the ICC when case 2 or 4 commands are used.

##### 5.3.1.1  Mapping of C-APDUs and R-APDUs and Data Exchange

The mapping of the C-APDU onto the T=0 command header is dependent upon the
case of the command.  The mapping of the data (if present) and status returned by
the ICC onto the R-APDU is dependent upon the length of the data returned.

Procedure bytes SW1 SW2 = ‘61xx’ and SW1 SW2 = ‘6Cxx’ are returned by the ICC
to control exchanges between the TTL and the ICC, and should never be returned to
the TAL.  Command processing in the ICC is not complete if it has returned
procedure bytes SW1 SW2 = ‘61xx’ or SW1 SW2 = ‘6Cxx’.

Normal status on completion of processing a command is indicated if the ICC
returns status words SW1 SW2 = ‘9000’ to the TTL.  Any other value of status
words returned by the ICC indicates that the ICC has terminated processing of the
command, and that the processing was unsuccessful for the reasons indicated in the
status bytes.  The TTL shall discontinue processing of a command on receipt of any
status words (but not on receipt of procedure bytes ‘61xx’ and ‘6Cxx’) from the ICC,
irrespective of whether they indicate a normal, warning, or error condition.

The following descriptions of the mapping of data and status returned by the ICC
onto the R-APDU apply only after the ICC has completed processing of the
command, successfully or otherwise, and all data (if present) has been returned by
the ICC under the control of ‘61xx’ and ‘6Cxx’ procedure bytes.  Detailed use of the
INS,  INS , and ‘60’ procedure bytes is not described.

I-42

Part I - Electromechanical Characteristics and Protocols

##### 5.3.1.1.1  Case 1

The C-APDU header is mapped onto the first four bytes of the T=0 command
header, and P3 of the T=0 command header is set to ‘00’.

The flow of the exchange is as follows:

1.  The TTL sends the T=0 command header to the ICC.

2.  The ICC returns status words to the TTL.

See Annex A section A2 for details of the exchanges between the TTL and the ICC.

The status words returned to the TTL from the ICC after completion of processing
of the command are mapped onto the mandatory trailer of the R-APDU without
change.

Note:  The ICC shall analyse the T=0 command header to determine whether this is a case 1 command
or a case 2 command requesting response data of maximum length.

##### 5.3.1.1.2  Case 2

The C-APDU header is mapped onto the first four bytes of the T=0 command
header, and length byte ‘Le’ from the conditional body of the C-APDU is mapped
onto P3 of the T=0 command header.

Note:  All case 2 commands issued according to this specification shall have Le set to ‘00’; see Part II of
this specification.

The flow of the exchange is as follows:

1.  The TTL sends the T=0 command header to the ICC.

2.  Under the control of procedure bytes, the ICC returns data and status (or, under
abnormal processing, status only) to the TTL.

Note:  Under the control of ‘61xx’ and ‘6Cxx’ procedure bytes returned by the ICC, the TTL may be
required to resend the T=0 command header and use the GET  RESPONSE command in order to
retrieve the data from the ICC.

See Annex A, section A3, for details of the exchanges between the TTL and the ICC,
including use of the ‘61xx’ and ‘6Cxx’ procedure bytes.

The data (if present) and status returned to the TTL from the ICC after completion
of processing of the command are mapped onto the R-APDU as follows:

(i) If Le ‡  Licc, the data returned is mapped onto the conditional body of the
R-TPDU, and the status returned is mapped onto the mandatory trailer of the
R-APDU without change.

Part I - Electromechanical Characteristics and Protocols

I-43

(ii) If Le < Licc, the first Le bytes of the data returned are mapped onto the
conditional body of the R-TPDU, and the status returned is mapped onto the
mandatory trailer of the R-APDU without change.

Note:  Since all case 2 commands issued according to this specification shall have Le set to ‘00’, case
(ii) should not occur and is for information only.

##### 5.3.1.1.3  Case 3

The C-APDU header is mapped onto the first four bytes of the T=0 command
header, and length byte ‘Lc’ from the conditional body of the C-APDU is mapped
onto P3 of the T=0 command header.

The flow of the exchange is as follows:

1.  The TTL sends the T=0 command header to the ICC.

2.  If the ICC returns a procedure byte other than status, the data portion of the

conditional body of the C-APDU is sent by the TTL to the ICC under the control
of the procedure bytes returned by the ICC.

OR

If the ICC returns status words SW1 SW2, the TTL discontinues processing of
the command.

3.  If processing was not discontinued in step 2, the ICC returns its status upon

completion of processing the command.

See Annex A, section A4, for details of the exchanges between the TTL and the ICC.

The status words returned to the TTL from the ICC after completion of processing
of the command, or the status words returned by the ICC that caused the TTL to
discontinue processing of the command, are mapped onto the R-APDU without
change.

##### 5.3.1.1.4  Case 4

The C-APDU header is mapped onto the first four bytes of the T=0 command
header, and length byte ‘Lc’ from the conditional body of the C-APDU is mapped
onto P3 of the T=0 command header.

Note:  All case 4 commands issued according to this specification shall have Le set to ‘00’ in the
C-APDU; see Part II of this specification.

Flow of the exchange:

1.  The TTL sends the T=0 command header to the ICC.

I-44

Part I - Electromechanical Characteristics and Protocols

2.  If the ICC returns a procedure byte other than status, the data portion of the

conditional body of the C-APDU is sent by the TTL to the ICC under the control
of procedure bytes returned by the ICC

OR

If the ICC returns status words SW1 SW2, the TTL discontinues processing of
the command.

3.  If processing was not discontinued in step 2, the ICC shall return procedure bytes
‘61xx’ to the TTL requesting the TTL to issue a GET RESPONSE command to
retrieve the data from the ICC. The ICC shall not return status words SW1 SW2
= ‘9000’ at this stage of processing the command.  The TTL shall send a
GET RESPONSE command to the ICC to retrieve the data referred to, and a
value less than or equal to the value contained in the ‘xx’ byte of ‘61xx’ procedure
bytes returned by the ICC is assigned to the length byte of the GET RESPONSE
command.  The GET RESPONSE command is then treated as a case 2 command
above.  The ICC returns data and status (or, under abnormal processing, status
only) to the TTL under the control of procedure bytes.

See Annex A section A5 for details of the exchanges between the TTL and the ICC,
including use of the ‘61xx’ and ‘6Cxx’ procedure bytes.

The data (if present) and status words returned to the TTL from the ICC after
completion of processing of the command, or the status words returned by the ICC
that caused the TTL to discontinue processing of the command, are mapped onto the
R-APDU as follows:

(i) If Le ‡  Licc, the data returned is mapped onto the conditional body of the
R-TPDU, and the status returned is mapped onto the mandatory trailer of the
R-APDU without change.

(ii) If Le < Licc, the first Le bytes of the data returned are mapped onto the
conditional body of the R-TPDU, and the status returned is mapped onto the
mandatory trailer of the R-APDU without change.

Note:  Since all case 4 commands issued according to this specification shall have Le set to ‘00’, case
(ii) should not occur and is for information only.

##### 5.3.1.2  Use of Procedure Bytes ‘61xx’ and ‘6Cxx’

Procedure bytes ‘61xx’ and ‘6Cxx’ are returned by the ICC to the TTL to indicate to
it the manner in which it should retrieve the data requested by the command
currently being processed.  These procedure bytes are only used when processing
case 2 and 4 commands using T=0.

Part I - Electromechanical Characteristics and Protocols

I-45

Procedure bytes ‘61xx’ instruct the TTL to issue a GET RESPONSE command to the
ICC.  P3 of the GET RESPONSE command header is set to £  ‘xx’.

Procedure bytes ‘6Cxx’ instruct the TTL to immediately resend the previous
command header setting P3 = ‘xx’

Usage of these procedure bytes during error free processing with case 2 and 4
commands is as follows.  In the case of an error, the ICC may return status words
indicating error or warning conditions instead of the ‘61xx’ or ‘6Cxx’ response.

##### 5.3.1.2.1  Case 2 Commands

If the ICC receives a case 2 command header and Le „  Licc, it shall return
procedure bytes ‘6CLicc’ (or status words indicating a warning or error condition,
but not SW1 SW2 = ‘9000’) instructing the TTL to immediately resend the command
header with P3 = Licc.

Note:  These are also valid responses to a GET  RESPONSE command.

If the ICC receives a case 2 command header and Le = Licc, it may either return the
requested data and associated status under the control of procedure bytes, or return
procedure bytes ‘61xx’ (or status words indicating a warning or error condition, but
not SW1 SW2 = ‘9000’) instructing the TTL to issue a GET RESPONSE command
with a maximum length of ‘xx’.

##### 5.3.1.2.2  Case 4 Commands

If the ICC receives a case 4 command, after processing the data sent with the
command-APDU, it shall return status ‘61xx’ (or status words indicating a warning
or error condition, but not SW1 SW2 = ‘9000’) instructing the TTL to issue a
GET RESPONSE command with a maximum length of ‘xx’.

The GET RESPONSE command so issued is then treated as described in section I-
5.3.1.2.1 for case 2 commands.

##### 5.3.1.3  GET RESPONSE Command

The GET RESPONSE command is issued by the TTL to obtain from the ICC the
data corresponding to the Le byte of Case 2 and 4 C-APDUs.  It is employed only
when the T=0 protocol type is in use.

The structure of the command message is shown in Table I-25:

I-46

Part I - Electromechanical Characteristics and Protocols

CLA
INS
P1
P2
Le

‘00’
‘C0’
‘00’
‘00’
Maximum length of data expected

Table I-25 - Structure of Command Message

Following normal processing, the ICC returns status words SW1 SW2 = ‘9000’ and
Licc bytes of data.

In the event that an error condition occurs, the coding of the error status words
(SW1 SW2) is shown in Table I-26:

SW1
‘64’
‘67’
‘6A’

SW2
‘00’
‘00’
‘86’

Meaning

GET RESPONSE failed
Length field incorrect
P1 P2 „  ‘00’

Table I-26 - GET RESPONSE Error Conditions

#### 5.3.2  Transportation of APDUs by T=1

The C-APDU is sent from the TAL to the TTL.  The TTL maps the C-APDU onto the
INF field of an I-block without change, and sends the I-block to the ICC.

Response data (if present) and status is returned from the ICC to the TTL in the
INF field of an I-block.  The contents of the INF field of the I-block are mapped onto
the R-APDU without change and returned to the TAL.

Note:  C-APDUs and response data/status may be chained over the INF fields of multiple blocks if
required.

### 5.4  Application Layer

The application protocol consists of an ordered set of exchanges between the TAL
and the TTL.  Application protocols are defined in subsequent parts of this
specification.

Each step in an application layer exchange consists of a command-response pair,
where the TAL sends a command to the ICC via the TTL, and the ICC processes it
and sends a response via the TTL to the TAL.  Each specific command has a specific
response.  An APDU is defined as a command message or a response message.

Both command and response messages may contain data.  Thus, four cases shall be
managed by the transmission protocols via the TTL, as shown in Table I-27:

Part I - Electromechanical Characteristics and Protocols

I-47

Case

Command Data

Response Data

Absent

Absent

Present

Present

Absent

Present

Absent

Present

Table I-27 - Definition of Cases for Data in APDUs

Note:  When secure messaging is used only case 3 and case 4 commands exist since data (as a
minimum, the MAC) is always sent to the ICC.  When using secure messaging, case 1 commands will
become case 3, and case 2 commands will become case 4.

5.4.1  C-APDU

The C-APDU consists of a mandatory header of four consecutive bytes denoted CLA,
INS, P1, and P2, followed by a conditional body of variable length.

These mandatory header bytes are defined as follows:

•  CLA:  Instruction class; may take any value except ‘FF’.

•

INS:  Instruction code within the instruction class.  The INS is only valid if the
l.s. bit is 0, and the m.s. nibble is neither ‘6’ nor ‘9’.

•  P1, P2:  Reference bytes completing the INS.

Note:  The full coding of the headers for each command is covered in Part II of this specification.

The conditional body consists of a string of bytes defined as follows:

•  1 byte, denoted by Lc, defining the number of data bytes to be sent in the

C-APDU.  The value of Lc may range from 1 to 255.

•  String of bytes sent as the data field of the C-APDU, the number of bytes sent

being as defined by Lc.

•  1 byte, denoted by Le, indicating the maximum number of data bytes expected in
the R-APDU.  The value of Le may range from 0 to 255; if Le = 0, the maximum
number of bytes expected in the response is 256.

Note:  The full coding of the data field of the conditional body for each command is covered in Part II of
this specification.

Four cases of C-APDU structure are possible as defined in Table I-28:

I-48

Part I - Electromechanical Characteristics and Protocols

Case

Structure

CLA INS P1 P2

CLA INS P1 P2 Le

CLA INS P1 P2 Lc Data

CLA INS P1 P2 Lc Data Le

 Table I-28 - Cases of C-APDUs

5.4.2  R-APDU

The R-APDU is a string of bytes consisting of a conditional body followed by a
mandatory trailer of two bytes denoted SW1 SW2.
The conditional body is a string of data bytes with a maximum length as defined by
Le in the C-APDU.

The mandatory trailer indicates the status of the ICC after processing the
command.

The coding of SW1 SW2 shall obey the following rules:

•  The m.s. nibble of SW1 shall be ‘6’ or ‘9’.

•  A value of ‘60’ for SW1 is forbidden.

•  A value of ‘61’ or ‘6C’ for SW1 shall be treated as an error.

•  Following normal processing of a command, SW1 SW2 shall have the value

‘9000’.

•  When the m.s. nibble of SW1 is ‘9’, and the l.s. nibble is not ‘0’, the status

expressed is application dependent.

•  When the m.s. nibble of SW1 is ‘6’ and the l.s. nibble is not ‘0’, the meaning of

SW1 is application independent.

Other values of SW1 (in the ranges ‘6x’ and ‘9X’, except those values specified above)
and SW2 are defined in Part II of this specification.

## Part II

Data Elements and Commands

Part II - Data Elements and Commands

II-1

1.  Data Elements and Files

An application in the ICC includes a set of items of information.  These items of
information may be accessible to the terminal after a successful application
selection (see Part III of this specification).

An item of information is called a data element.  A data element is the smallest
piece of information that may be identified by a name, a description of logical
content, a format, and a coding.

### 1.1  Data Elements Associated with Financial
Transaction Interchange

The data element directory defined in Annex B, Table B-1 includes those data
elements that may be used for financial transaction interchange.  Data elements not
specified in Annex B, Table B-1, are outside the scope of these specifications.

### 1.2  Data Objects

A data object consists of a tag, a length, and a value.  A tag uniquely identifies a
data object within the environment of an application.  The length is the length of
the value field of the data object.  The value of a data object may consist either of a
data element or of one or more data objects.  When a data object encapsulates a data
element, it is called a primitive data object.  When a data object encapsulates one or
more data objects, it is called a constructed data object.  Specific tags are assigned
to the constructed data objects with a specific meaning in the environment of an
application according to this specification.  The value field of such constructed data
objects is a context-specific template.  Rules for the coding of context-specific data
objects and templates are given in Annex C.

Table B-1 in Annex B describes the mapping of data elements onto data objects and
the mapping of data objects into templates when applicable.

Records are templates containing one or more primitive and/or constructed data
objects.

The mapping of data objects into records is left to the discretion of the issuer and
the manner in which data elements are to be used is described in the ICC
Application Specification for Payment Systems.

#### 1.2.1  Classes of Data Objects

Identification and coding of different classes of data objects are defined in Annex C.
The tag definitions specified in that annex are according to ISO/IEC 8825 and
ISO/IEC 7816 series and apply to applications conforming to this specification.

II-2

Part II - Data Elements and Commands

### 1.3  Files

The data objects contained in data files accessible from the ICC are stored in
templates called records.  The file structure and referencing method depend on the
purpose of the file.  Structures and referencing methods are described in the
following sections.  The layout of the data files accessible from the ICC is left to the
discretion of the issuer except for the directory files described in the following
section.

#### 1.3.1  File Structure

The file organisation applying to this specification is deduced from and complies
with the basic organisations as defined in ISO/IEC 7816-4.

This part describes the file structure of the applications conforming to this
specification, named Payment System Applications (PSA).  Other applications
conforming to ISO/IEC 7816-4 but not necessarily conforming to this specification
may also be present in the ICC.  They may be managed by the commands defined in
this specification.

The path to the set of PSA in the ICC is enabled by explicitly selecting the Payment
System Environment (PSE).  A successful selection of the PSE gives access to the
directory structure as described in section II-1.3.1.4.  The application selection
process is described in Part III of this specification.

The PSA related files are seen from the terminal as a tree structure accessible
through a directory structure.  Every branch of the tree is an application definition
file (ADF).  An ADF is the entry point to one or more application elementary files
(AEFs).  An ADF and its related data files are seen as being on the same branch of
the tree.

##### 1.3.1.1  Application Definition Files

The tree structure of ADFs:

•  Enables the attachment of data files to an application.

•  Ensures the separation between applications.

•  Allows access to the logical structure of an application by its selection.

An ADF is seen from the terminal as a file containing only data objects
encapsulated in its file control information (FCI) as shown in Table II-55.

Part II - Data Elements and Commands

II-3

##### 1.3.1.2  Application Elementary Files

An AEF contains one or more primitive Basic Encoding Rules - Tag Length Value
(BER-TLV) data objects grouped into constructed BER-TLV templates (records)
according to Annex C.  After selecting the application, an AEF is only referred to by
its short file identifier (SFI) as described in section II-1.3.2.

A data file referred to in this specification consists of a sequence of records
addressed by record number.  The data files referred to by a SFI only contain data
not interpreted by the card, that is, the data is not used by the card in its internal
processes.  This file structure is defined as linear.  It can be either linear fixed or
linear variable according to ISO/IEC 7816-4.  The choice is left to the issuer and
does not impact the reading of the file according to this specification.

##### 1.3.1.3  Mapping of Files Onto ISO/IEC 7816-4 File Structure

The following mapping onto ISO/IEC 7816-4 applies:

•  A dedicated file (DF) as defined in ISO/IEC 7816-4, containing a FCI is mapped
onto the ADF.  It may give access to elementary files and DFs.  The DF at the
highest level of the card is the master file (MF).

•  An elementary file (EF) as defined in ISO/IEC 7816-4, containing a set of records
is mapped onto the AEF.  An EF is never used as an entry point to another file.

If DFs are embedded, retrieval of the attached EF is transparent to this
specification.

##### 1.3.1.4  Directory Structure

The ICC shall maintain a directory structure for the list of applications within the
PSE that the issuer wants to be selected by a directory.  The directory structure
consists of a mandatory payment system directory file (DIR file) and optional
additional directories introduced by directory definition files (DDF) as described in
this section.

The directory structure allows for the retrieval of an application using its
Application Identifier (AID) or the retrieval of a group of applications using the first
n-bytes of their AID as DDF name.

The presence of the DIR file shall be coded in the response message to the selection
of the PSE (see the SELECT command).

The DIR file is an AEF (in other words, an EF with a record structure according to
this specification) including the following data objects according to ISO/IEC 7816-5:

•  One or more Application Templates (tag ‘61’) as described in Part III of this

specification.

II-4

Part II - Data Elements and Commands

•  Other data objects may be present within a Directory Discretionary Template
(tag ‘73’).  The data objects contained in this template are outside the scope of
this specification.

Directories other than the payment system directory are optional within an ICC,
but there is no defined limit to the number of such directories that may exist.  Each
such directory is located by a directory SFI data object contained in the FCI of each
DDF.

#### 1.3.2  File Referencing

A file may be referred to by a name or a SFI depending on its type.

##### 1.3.2.1  Referencing by Name

Any ADF or DDF in the card is referenced by its DF name.  A DF name for an ADF
corresponds to the AID.  Each DF name shall be unique within a given card.

##### 1.3.2.2  Referencing by SFI

SFIs are used for the selection of AEFs.  Any AEF within a given application is
referenced by a SFI coded on 5 bits in the range 1 to 30.  The coding of the SFI is
described in every command that uses it.

The structure of a SFI is according to Table II-1:

Value
1-10
11-20
21-30

Meaning

Governed by this specification
Payment system specific
Issuer specific

Table II-1 - Structure of SFI

A SFI shall be unique within an application.  The coding of SFIs within the range 1
to 10 is used to address AEFs governed by this specification.

### 1.4  Rules for Using a Data Object List (DOL)

In several instances, the terminal is asked to build a flexible list of data elements to
be passed to the card under the card’s direction.  To minimise processing within the
ICC, such a list is generally not TLV encoded but is a single constructed field built
by concatenating several data elements together.  Since the elements of the
constructed field are not TLV encoded, it is imperative that the ICC know the
format of this field when the data is received.  This is achieved by including a Data
Object List (DOL) in the ICC, specifying the format of the data to be included in the
constructed field.  DOLs currently used in this specification include the PDOL used
with the GET PROCESSING OPTIONS command, CDOL1 and CDOL2 used with

Part II - Data Elements and Commands

II-5

the GENERATE AC command, the TDOL used to generate a TC Hash Value, and
the DDOL used with the INTERNAL AUTHENTICATE command.  This section
describes the rules for constructing a field using a DOL supplied by the card.

A DOL is a concatenated list of entries, with each entry representing a single data
element to be included in the constructed field.  The format of each entry is a one- or
two-byte tag identifying the desired data object, followed by a one-byte length,
representing the number of bytes the field shall occupy in the command data.  Only
tags representing primitive data objects defined in Annex B shall be used in DOLs.

The terminal shall complete the following steps to build the constructed field:

1.

2.

Read the DOL from the ICC.

Concatenate together all data elements listed in the DOL.  The following
rules apply to the creation of this concatenation:

a)

b)

c)

d)

If the tag of any data object identified in the DOL is unknown to the
terminal or represents a constructed data object, the terminal shall
provide a data element with the length specified and a value of all
hexadecimal zeroes.

If a data object is in the list and is meaningful to the terminal but
represents optional static data that is absent from the ICC, the
portion of the command field representing the data object shall be
filled with hexadecimal zeroes.

If the length specified in the DOL entry is less than the length of the
actual data object, the leftmost bytes of the data element shall be
truncated if the data object has numeric (n) format, or the rightmost
bytes of the data shall be truncated for any other format.  If the
length specified is greater than the actual data, the actual data shall
be padded with leading hexadecimal zeroes if the data has numeric
format, with hexadecimal FF’s if the data has compressed numeric
(cn) format, or with trailing hexadecimal zeroes for any other format.

If a data object is in the list and is meaningful to the terminal but
represents data that is not applicable to the current transaction, the
portion of the command field representing the data object shall be
filled with hexadecimal zeroes.

The completed list of data elements shall be concatenated in the sequence in which
the corresponding data objects appear in the DOL.

II-6

Part II - Data Elements and Commands

2.  Commands for Financial Transaction

### 2.1  Message Structure

Messages are transported between the terminal and the card according to the
transmission protocol selected at the ATR (see Part I of this specification).  The
terminal and the card shall also implement the physical, data link, and transport
layers as defined in Part I.

To run an application, an additional layer called application protocol is implemented
in the terminal.  It includes steps consisting of sending a command to the card,
processing it in the card, and sending back the ICC response to the command.  All
commands and responses referred to in this part and further parts of this
specification, are defined at the application layer.

The command message sent from the application layer and the response message
returned by the card to the application layer are called Application Protocol Data
Units (APDU).  A specific response corresponds to a specific command.  These are
referred to as APDU command-response pairs.  In an APDU command-response
pair, the command message and the response message may contain data.

This section describes the structure and coding of the APDU command-response
pairs necessary to the application protocols defined in this specification.  Post-
issuance commands defined in this section are optional.  All other commands shall
be implemented as required by specific applications.

#### 2.1.1  Command APDU Format

The command APDU consists of a mandatory header of four bytes followed by a
conditional body of variable length, as shown in Figure II-1:

CLA

INS

P1

P2

    Mandatory Header ﬁ

Lc

Data
Le
           Conditional Body             ﬁ

Figure II-1 - Command APDU Structure

The number of data bytes sent in the command APDU is denoted by Lc (length of
command data field).

The maximum number of data bytes expected in the response APDU is denoted by
Le (length of expected data).  When Le is present and contains the value zero, the
maximum number of data bytes (256) is requested.  When required in a command
message, Le shall always be set to ‘00’.

The content of a command APDU message is as shown in Table II-2:

‹
‹

Part II - Data Elements and Commands

II-7

Description

Code
CLA Class of instruction
INS
P1
P2
Lc

Instruction code
Instruction parameter 1
Instruction parameter 2
Number of bytes present in command data field

Data String of data bytes sent in command (= Lc)

Le Maximum number of data bytes expected in data

field of response

Table II-2 - Command APDU Content

Length

0 or 1
var.
0 or 1

The different cases of command APDU structure are described in Part I of this
specification.

#### 2.1.2  Response APDU Format

The response APDU format consists of a conditional body of variable length followed
by a mandatory trailer of two bytes, as shown in Figure II-2:

Data
             Body          ﬁ

SW1

SW2

  Trailer  ﬁ

Figure II-2 - Response APDU Structure

The data field of a response APDU is an object structured as defined in Annex C.
The detailed coding of the objects is provided with the commands described in
subsequent sub-clauses.

The number of data bytes received in the response APDU is denoted by Lr (length of
response data field).  Lr is not returned by the transport layer.  The application
layer may rely on the object oriented structure of the response message data field to
calculate Lr if needed.

The trailer codes on two bytes the processing state of the command as returned by
the transport layer.

The content of a response APDU message is as shown in Table II-3:

Code
Data
SW1 Command processing status
SW2 Command processing qualifier

Description

String of data bytes received in response (= Lr)

Length
var.

Table II-3 - Response APDU Content

‹
‹
II-8

Part II - Data Elements and Commands

#### 2.1.3  Command-Response APDU Conventions

In an APDU command-response pair, both the command message and the response
message may contain data, thus resulting in four cases, as shown in Table II-4:

Case Command Data Response Data

Absent
Absent
Present
Present

Absent
Present
Absent
Present

Table II-4 - Data Within an APDU Command-Response Pair

These four cases are handled by the transmission protocol selected at the ATR
according to Part I of this specification.

### 2.2  Coding Conventions

This section defines the coding of the header and the body of the messages
(command and response).

#### 2.2.1  Coding of the Class Byte

The most significant nibble of the class byte codes the type of command as shown
in Table II-5:

Hex.
‘0’
‘8’
Any other
value

Meaning
Inter-industry command
Proprietary to this specification
Outside the scope of this specification

Table II-5 - Most Significant Nibble of the Class Byte

A command proprietary to this specification is introduced by the most significant
nibble of the class byte set to ‘8’, in other words, the structure of the command and
response messages is according to ISO/IEC 7816-4, the coding of the messages is
defined within the context of the PSE.

The least significant nibble of the class byte codes secure messaging and logical
channel mechanisms, according to ISO/IEC 7816-4.

#### 2.2.2  Coding of the Instruction Byte

The INS byte of a command is structured according to Part I of this specification.
The coding of INS and its relationship to CLA as shown in Table II-6 applies:

Part II - Data Elements and Commands

II-9

Meaning

CLA INS
‘8x’
‘8x’
‘8x’
‘0x’
‘8x’
‘8x’
‘8x’
‘0x’
‘8x’

‘1E’ APPLICATION BLOCK
‘18’ APPLICATION UNBLOCK
‘16’ CARD BLOCK
‘82’ EXTERNAL AUTHENTICATE
‘AE’ GENERATE APPLICATION CRYPTOGRAM
‘CA’ GET DATA
‘A8’ GET PROCESSING OPTIONS
‘88’
INTERNAL AUTHENTICATE
‘1A’ PERSONAL IDENTIFICATION NUMBER (PIN)

CHANGE/UNBLOCK

‘0x’
‘0x’
‘0x’

‘B2’ READ RECORD
‘A4’ SELECT
‘20’ VERIFY

Table II-6 - Coding of the Instruction Byte

Note:  Additional INS codes may be assigned in the future in the PSE context using the class ‘8x’.  It is
strongly recommended not to define proprietary commands in the class ‘8x’ when they are to be used in
the PSE context, so that collision is avoided.

#### 2.2.3  Coding of Parameter Bytes

The parameter bytes P1 P2 may have any value.  If not used, a parameter byte has
the value ‘00’.

#### 2.2.4  Coding of Data Field Bytes

When present, an APDU command message data field consists of a string of data
elements.

When present, an APDU response data field consists of a data object or a string of
data objects encapsulated in a template according to Annex C.

#### 2.2.5  Coding of the Status Words

The status words SW1 SW2 are returned by the transport layer to the application
layer in any response message and denote the processing state of the command.
The coding of the status words is structured according to Figure II-3:

II-10

Part II - Data Elements and Commands

SW1  SW2

Process Completed

Process Aborted

Normal

Warning

Execution

Checking

‘61xx’
‘9000’

‘62xx’

‘63xx’

‘64xx’

‘65xx’

‘67xx’ to
‘6Fxx’

Figure II-3 - Structural Scheme of Status Words

Coding of SW1 SW2 is as shown in Table II-7:

SW1 SW2

Meaning
Normal processing

‘90’

‘00’

Process completed (any other value for SW2 is RFU)

Warning processing

‘62’
‘63’

‘xx’
‘xx’

State of nonvolatile memory unchanged (see Table II-8)
State of nonvolatile memory changed (see Table II-9)

‘64’

‘00’

‘65’

‘xx’

Execution errors
State of nonvolatile memory unchanged (any other value for SW2 is
RFU)
State of nonvolatile memory changed (see Table II-10)

Checking errors

‘67’
‘68’
‘69’
‘6A’
‘6D’
‘6E’
‘6F’

‘00’ Wrong length
Function in CLA not supported (see Table II-11)
‘xx’
‘xx’
Command not allowed (see Table II-12)
‘xx’ Wrong parameter(s) P1 P2 (see Table II-13)
Instruction code not supported or invalid
‘00’
Class not supported
‘00’
‘00’ No precise diagnosis

Table II-7 - Coding of SW1 SW2

The following values of SW1 SW2 are described in Part I of this specification as they
apply to the TPDU and are not returned to the APDU:

•

•

‘61xx’:  SW2 indicates the number of response bytes still available.

‘6Cxx’:  Wrong length Le, SW2 indicates the exact length.

SW1 = ‘6x’ or ‘90’ denotes a normal, warning, or error condition coded according to
ISO/IEC 7816-4.

Part II - Data Elements and Commands

II-11

Other values of SW1 returned by the ICC are not supported by Part II.

Table II-8 to Table II-13 give the range of values for SW2 relevant to this
specification.  Other values of SW2 may be returned by the ICC.  In this case, only
the meaning of SW1 is taken to interpret the normal, warning, or error condition.

Meaning

SW2
‘00’ No information provided
‘81’
‘83’
‘84’

Part of returned data may be corrupted
Selected file invalidated
FCI not formatted according to P2

Table II-8 - Coding of SW2 When SW1 = ‘62’

SW2
‘00’ No information given
‘Cx’ Counter provided by ‘x’ (valued from 0 to 15)

Meaning

Table II-9 - Coding of SW2 When SW1 = ‘63’

SW2
‘00’ No information given
‘81’ Memory failure

Meaning

Table II-10 - Coding of SW2 When SW1 = ‘65’

SW2
‘00’ No information given
‘81’
‘82’

Logical channel not supported
Secure messaging not supported

Meaning

Table II-11 - Coding of SW2 When SW1 = ‘68’

Meaning

Security status not satisfied

SW2
‘00’ No information given
‘81’ Command incompatible with file organisation
‘82’
‘83’ Authentication method blocked
‘84’ Referenced data invalidated
‘85’ Conditions of use not satisfied
‘87’
‘88’

Secure messaging data object missing
Secure messaging data object incorrect

Table II-12 - Coding of SW2 When SW1 = ‘69’

II-12

Part II - Data Elements and Commands

Meaning

Incorrect parameters in the data field
Function not supported
File not found

SW2
‘00’ No information given
‘80’
‘81’
‘82’
‘83’ Record not found
Lc inconsistent with TLV structure
‘85’
Incorrect parameters P1 P2
‘86’
‘87’
Lc inconsistent with P1 P2
‘88’ Referenced data not found

Table II-13 - Coding of SW2 When SW1 = ‘6A’

#### 2.2.6  Coding of RFU Data

The coding of data (bits and bytes) indicated as RFU in the tables in this part of the
specification shall be set to zero.

### 2.3  Logical Channels

A logical channel establishes and maintains the link between an application in the
terminal and an application in the card.

A card may support more than one logical channel but only the basic logical channel
is supported by this specification.  This limits to one the number of concurrent
applications according to this specification.

### 2.4  Commands

This section describes the following APDU command-response pairs:

•  APPLICATION BLOCK (post-issuance command)
•  APPLICATION UNBLOCK (post-issuance command)
•  CARD BLOCK (post-issuance command)
•  EXTERNAL AUTHENTICATE
•  GENERATE APPLICATION CRYPTOGRAM
•  GET DATA
•  GET PROCESSING OPTIONS
•  INTERNAL AUTHENTICATE
•  PIN CHANGE/UNBLOCK (post-issuance command)
•  READ RECORD
•  SELECT
•  VERIFY

The post-issuance commands shall only be sent using script processing (see the ICC
Application Specification for Payment Systems) and secure messaging as specified in
Part IV of this specification.

Part II - Data Elements and Commands

II-13

#### 2.4.1  APPLICATION BLOCK Command-Response APDUs

##### 2.4.1.1  Definition and Scope

The APPLICATION BLOCK command is a post-issuance command that invalidates
the currently selected application.

Following the successful completion of an APPLICATION BLOCK command:

•  An invalidated application shall return the status words ‘Selected file
invalidated’ (SW1 SW2 = ‘6283’) in response to a SELECT command.

•  An invalidated application shall return only an AAC in response to a

GENERATE AC command.

•  An invalidated application shall return the status words ‘Referenced data

invalidated’ (SW1 SW2 = ‘6984’) in response to an EXTERNAL
AUTHENTICATE or INTERNAL AUTHENTICATE command.

##### 2.4.1.2  Command Message

The APPLICATION BLOCK command message is coded according to Table II-14:

Code
CLA

INS
P1
P2
Lc

Value
‘8C’ or ‘84’; coding according to the secure messaging
specified in Part IV of this specification
‘1E’
‘00’; all other values are RFU
‘00’; all other values are RFU
Number of data bytes

Data Message Authentication Code (MAC) data

component; coding according to the secure messaging
specified in Part IV of this specification
Not present

Le

Table II-14 - APPLICATION BLOCK Command Message

##### 2.4.1.3  Data Field Sent in the Command Message

The data field of the command message contains the MAC data component coded
according to the secure messaging format specified in Part IV of this specification.

##### 2.4.1.4  Data Field Returned in the Response Message

The data field of the response message is not present.

II-14

Part II - Data Elements and Commands

##### 2.4.1.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’, independent whether the
application was already invalidated or not.

The warning conditions shown in Table II-15 may be returned by the ICC :

SW1
‘62’
‘62’
‘62’

SW2

Meaning
‘00’ No information provided
‘81’
‘83’

Part of returned data may be corrupted
Selected file invalidated

Table II-15 - APPLICATION BLOCK Warning Conditions

The error conditions shown in Table II-16 may be returned by the ICC:

Meaning

State of nonvolatile memory unchanged

SW1 SW2
‘00’
‘64’
‘81’ Memory failure
‘65’
‘82’
‘69’
‘84’
‘69’
‘87’
‘69’
‘88’
‘69’
‘86’
‘6A’
‘88’
‘6A’

Security status not satisfied
Referenced data invalidated
Secure messaging data object missing
Secure messaging data object incorrect
Incorrect parameters P1 P2
Referenced data not found

Table II-16 -  APPLICATION BLOCK Error Conditions

#### 2.4.2  APPLICATION UNBLOCK Command-Response APDUs

##### 2.4.2.1  Definition and Scope

The APPLICATION UNBLOCK command is a post-issuance command that
rehabilitates the currently selected application.

Following the successful completion of an APPLICATION UNBLOCK command, the
restrictions imposed by the APPLICATION BLOCK command on the responses to
the SELECT, GENERATE AC, EXTERNAL AUTHENTICATE and INTERNAL
AUTHENTICATE commands are removed.

##### 2.4.2.2  Command Message

The APPLICATION UNBLOCK command message is coded according to Table II-
17.

Part II - Data Elements and Commands

II-15

Code
CLA

INS
P1
P2
Lc

Value

‘8C’ or ‘84’; coding according to the secure messaging
specified in Part IV of this specification
‘18’
‘00’; all other values are RFU
‘00’; all other values are RFU
Number of data bytes

Data MAC data component; coding according to the secure

messaging specified in Part IV of this specification
Not present

Le

Table II-17 - APPLICATION UNBLOCK Command Message

##### 2.4.2.3  Data Field Sent in the Command Message

The data field of the command message contains the MAC data component coded
according to the secure messaging format specified in Part IV of this specification.

##### 2.4.2.4  Data Field Returned in the Response Message

The data field of the response message is not present.

##### 2.4.2.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’, independent whether the
application was invalidated or not.

The warning conditions shown in Table II-18 may be returned by the ICC:

SW1
‘62’
‘62’
‘65’

SW2

Meaning
‘00’ No information provided
‘81’
‘81’ Memory failure

Part of returned data may be corrupted

Table II-18 - APPLICATION UNBLOCK Warning Conditions

The error conditions shown in Table II-19 may be returned by the ICC:

II-16

Part II - Data Elements and Commands

Meaning

State of nonvolatile memory unchanged

SW1 SW2
‘00’
‘64’
‘81’ Memory failure
‘65’
‘82’
‘69’
‘84’
‘69’
‘87’
‘69’
‘88’
‘69’
‘86’
‘6A’
‘88’
‘6A’

Security status not satisfied
Referenced data invalidated
Secure messaging data object missing
Secure messaging data object incorrect
Incorrect parameters P1 P2
Referenced data not found

Table II-19 - APPLICATION UNBLOCK Error Conditions

#### 2.4.3  CARD BLOCK Command-Response APDUs

##### 2.4.3.1  Definition and Scope

The CARD BLOCK command is a post-issuance command that permanently
disables all applications in the ICC.

Following the successful completion of a CARD BLOCK command, all subsequent
SELECT commands shall return the status words ‘Function not supported’ (SW1
SW2 = ‘6A81’) and perform no other action.

##### 2.4.3.2  Command Message

The CARD BLOCK command message is coded according to Table II-20.

Code
CLA

INS
P1
P2
Lc

Value
‘8C’ or ‘84’; coding according to the secure messaging
specified in Part IV of this specification
‘16’
‘00’; all other values are RFU
‘00’; all other values are RFU
Number of data bytes

Data MAC data component; coding according to the secure

messaging specified in Part IV of this specification
Not present

Le

Table II-20 - CARD BLOCK Command Message

##### 2.4.3.3  Data Field Sent in the Command Message

The data field of the command message contains the MAC data component coded
according to the secure messaging format specified in Part IV of this specification.

Part II - Data Elements and Commands

II-17

##### 2.4.3.4  Data Field Returned in the Response Message

The data field of the response message is not present.

##### 2.4.3.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’, independent of whether
the card was already blocked or not.

The warning conditions shown in Table II-21 may be returned by the ICC:

SW1
‘62’
‘62’

Meaning
SW2
‘00’ No information provided
‘81’

Part of returned data may be corrupted

Table II-21 - CARD BLOCK Warning Conditions

The error conditions shown in Table II-22 may be returned by the ICC:

Meaning

State of nonvolatile memory unchanged

SW1 SW2
‘00’
‘64’
‘81’ Memory failure
‘65’
‘82’
‘69’
‘84’
‘69’
‘87’
‘69’
‘88’
‘69’
‘86’
‘6A’
‘88’
‘6A’

Security status not satisfied
Referenced data invalidated
Secure messaging data object missing
Secure messaging data object incorrect
Incorrect parameters P1 P2
Referenced data not found

Table II-22 - CARD BLOCK Error Conditions

#### 2.4.4  EXTERNAL AUTHENTICATE Command-Response APDUs

##### 2.4.4.1  Definition and Scope

The EXTERNAL AUTHENTICATE command asks the application in the ICC to
verify a cryptogram.

The response from the ICC consists of returning the processing state of the
command.

##### 2.4.4.2  Command Message

The EXTERNAL AUTHENTICATE command message is coded according to Table
II-23:

II-18

Part II - Data Elements and Commands

Code
CLA
INS
P1
P2
Lc
Data
Le

Value

‘00’
‘82’
‘00’
‘00’
8-16
Issuer Authentication Data
Not present

Table II-23 - EXTERNAL AUTHENTICATE Command Message

The reference of the algorithm (P1) of the EXTERNAL AUTHENTICATE command
is coded ‘00’, which means that no information is given.  The reference of the
algorithm is known either before issuing the command or is provided in the data
field.

##### 2.4.4.3  Data Field Sent in the Command Message

The data field of the command message contains the value field of tag ‘91’ coded as
follows:

•  Mandatory first 8 bytes containing the cryptogram.

•  Optional additional 1-8 bytes are proprietary.

##### 2.4.4.4  Data Field Returned in the Response Message

The data field of the response message is not present.

##### 2.4.4.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’.

The warning condition shown in Table II-24 may be returned by the ICC:

SW1
‘63’

SW2
‘00’

Meaning

Authentication failed

Table II-24 - EXTERNAL AUTHENTICATE Warning Conditions

The error conditions shown in Table II-25 may be returned by the ICC:

Part II - Data Elements and Commands

II-19

Meaning

State of nonvolatile memory unchanged
Lc incorrect

SW1 SW2
‘00’
‘64’
‘00’
‘67’
‘83’ Authentication method blocked
‘69’
‘85’ Condition of use not satisfied
‘69’
‘86’
‘6A’

Incorrect parameters P1 P2

Table II-25 - EXTERNAL AUTHENTICATE Error Conditions

#### 2.4.5  GENERATE APPLICATION CRYPTOGRAM Command-

Response APDUs

##### 2.4.5.1  Definition and Scope

The GENERATE AC command sends transaction-related data to the ICC, which
computes and returns a cryptogram.  This cryptogram shall either be an Application
Cryptogram (AC) as specified in this specification or a proprietary cryptogram. In
both cases, the cryptogram shall be of a type specified in Table II-26 (for more
details, see the ICC Application Specification for Payment Systems).

Type

Application Authentication
Cryptogram (AAC)
Application Authorisation Referral
(AAR)
Authorisation Request Cryptogram
(ARQC)
Transaction Certificate
(TC)

Meaning
Transaction declined

Referral requested by the card

Online authorisation requested

Transaction approved

Table II-26 - GENERATE AC Cryptogram Types

The cryptogram returned by the ICC may differ from that requested in the
command message according to an internal process in the ICC (as described in the
ICC Application Specification for Payment Systems).

##### 2.4.5.2  Command Message

The GENERATE AC command message is coded according to Table II-27:

II-20

Part II - Data Elements and Commands

Code
CLA
INS
P1

P2
Lc
Data
Le

Value

‘80’
‘AE’
Reference control parameter
(see Table II-28)
‘00’
var.
Transaction-related data
‘00’

Table II-27 - GENERATE AC Command Message

The reference control parameter of the GENERATE AC command is coded as shown
in Table II-28:

b8

b7

b6

b5

b4

b3

b2

b1

Meaning

AAC
TC
ARQC
RFU
RFU

Table II-28 - GENERATE AC Reference Control Parameter

##### 2.4.5.3  Data Field Sent in the Command Message

The content of the data field of the command message is coded according to the
rules for the data object list as defined in the ICC Application Specification for
Payment Systems.

##### 2.4.5.4  Data Field Returned in the Response Message

The data field of the response message consists of a BER-TLV coded data object.
The coding of the data object shall be according to one of the following two formats.

•  Format 1:  The data object returned in the response message is a primitive data
object with tag equal to ‘80’.  The value field consists of the concatenation without
delimiters (tag and length) of the value fields of the data objects specified in
Table II-29:

Value

Cryptogram Information Data
Application Transaction Counter (ATC)
Application Cryptogram (AC)
Issuer Application Data

Presence
M
M
M
O

Table II-29 - Format 1 GENERATE AC Response Message Data Field

Part II - Data Elements and Commands

II-21

•  Format 2:  The data object returned in the response message is a constructed

data object with tag equal to ‘79’.  The value field may contain several BER-TLV
coded objects, but shall always include the Cryptogram Information Data, the
Application Transaction Counter and the cryptogram computed by the ICC
(either an AC or a proprietary cryptogram).  The utilization and interpretation of
proprietary data objects which may be included in this response message are
outside the scope of these specifications.

For both formats, the Cryptogram Information Data returned by the GENERATE
AC response message is coded according to Table II-30:

b8

b7

b6

b5

b4

b3

b2

b1

Meaning

AAC
TC
ARQC
AAR
RFU
No advice required
Advice required
Reason/advice/referral code

0 No information given

x Other values RFU

Service not allowed
PIN Try Limit exceeded
Issuer authentication failed

Table II-30 - Coding of Cryptogram Information Data

##### 2.4.5.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’.

The warning condition shown in Table II-31 may be returned by the ICC:

SW1 SW2
‘62’

‘81’

Meaning
Part of returned data may be corrupted

Table II-31 - GENERATE AC Warning Condition

The error conditions shown in Table II-32 may be returned by the ICC:

II-22

Part II - Data Elements and Commands

SW1 SW2
‘00’
‘64’
‘00’
‘67’
‘82’
‘68’
‘85’
‘69’
‘80’
‘6A’
‘86’
‘6A’

Meaning

State of nonvolatile memory unchanged
Lc incorrect or Le not present
Secure messaging not supported
Conditions of use not satisfied
Incorrect parameters in the data field
Incorrect parameters P1 P2

Table II-32 - GENERATE AC Error Conditions

#### 2.4.6  GET DATA Command-Response APDUs

##### 2.4.6.1  Definition and Scope

The GET DATA command is used to retrieve a primitive data object not
encapsulated in a record within the current application.

The usage of the GET DATA command in this specification is limited to the
retrieval of the primitive data objects ATC (tag ‘9F36’), Last Online ATC Register
(tag ‘9F13’), or PIN Try Counter (tag ‘9F17’) defined in Annex B, Table B-1 that are
interpreted by the application in the ICC.

##### 2.4.6.2  Command Message

The GET DATA command message is coded according to Table II-33:

Code
CLA
INS
P1 P2
Lc
Data
Le

Value

‘80’
‘CA’
‘9F36’, ‘9F13’, or ‘9F17’
Not present
Not present
‘00’

Table II-33 - GET DATA Command Message

##### 2.4.6.3  Data Field Sent in the Command Message

The data field of the command message is not present.

##### 2.4.6.4  Data Field Returned in the Response Message

The data field of the response message contains the primitive data object referred to
in P1 P2 of the command message (in other words, including its tag and its length).

Part II - Data Elements and Commands

II-23

##### 2.4.6.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’.

The warning condition shown in Table II-34 may be returned by the ICC:

SW1 SW2
‘81’
‘62’

Meaning
Part of the returned data may be corrupted

Table II-34 - GET DATA Warning Condition

The error conditions shown in Table II-35 may be returned by the ICC:

SW1
‘64’
‘67’
‘69’
‘6A’
‘6A’
‘6D’
‘6E’

Meaning

State of nonvolatile memory unchanged

SW2
‘00’
‘00’ Wrong length (Le field not present)
Conditions of use not satisfied
‘85’
Function not supported
‘81’
Data object not found
‘88’
Instruction code not supported or invalid
‘00’
Class not supported
‘00’

Table II-35 - GET DATA Error Conditions

#### 2.4.7  GET PROCESSING OPTIONS Command-Response APDUs

##### 2.4.7.1  Definition and Scope

The GET PROCESSING OPTIONS command initiates the transaction within the
ICC.

The response from the ICC consists of returning the Application Interchange Profile
(AIP) and the Application File Locator (AFL).

##### 2.4.7.2  Command Message

The GET PROCESSING OPTIONS command message is coded according to Table
II-36:

II-24

Part II - Data Elements and Commands

Code
CLA
INS
P1
P2
Lc
Data

Le

Value

‘80’
‘A8’
‘00’; all other values are RFU
‘00’; all other values are RFU
var.
Processing Options Data Object
List (PDOL) related data
‘00’

Table II-36 - GET PROCESSING OPTIONS Command Message

##### 2.4.7.3  Data Field Sent in the Command Message

The data field of the command message is a data object coded according to the
Processing Options Data Object List (PDOL) provided by the ICC, as defined in the
ICC Application Specification for Payment Systems, and is introduced by the tag
‘83’.  When the data object list is not provided by the ICC, the length field of the
template is set to zero.  Otherwise, the length field of the template is the total
length of the value fields of the data objects transmitted to the ICC.

##### 2.4.7.4  Data Field Returned in the Response Message

The data field of the response message consists of a BER-TLV coded data object.
The coding of the data object shall be according to one of the following two formats.

•  Format 1:  The data object returned in the response message is a primitive data
object with tag equal to ‘80’.  The value field consists of the concatenation without
delimiters (tag and length) of the value fields of the Application Interchange
Profile (AIP) and the Application File Locator (AFL).  The coding of the data
object returned in the response message is shown in Table II-37:

‘80’

Length

Application Interchange Profile

AFL

Table II-37 - Format 1 GET PROCESSING OPTIONS Response Message Data Field

•  Format 2:  The data object returned in the response message is a constructed

data object with tag equal to ‘79’.  The value field may contain several BER-TLV
coded objects, but shall always include the AIP and the AFL.  The utilization and
interpretation of proprietary data objects which may be included in this response
message are outside the scope of these specifications.

The AIP specifies the application functions that are supported by the application in
the ICC and is coded according to the ICC Application Specification for Payment
Systems.

Part II - Data Elements and Commands

II-25

The AFL consists of the list without delimiters of files and related records that shall
be read according to the ICC Application Specification for Payment Systems for the
currently selected application.

##### 2.4.7.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’.

The warning condition shown in Table II-38 may be returned by the ICC:

SW1 SW2
‘81’
‘62’

Meaning
Part of returned data may be corrupted

Table II-38 - GET PROCESSING OPTIONS Warning Condition

The error conditions shown in Table II-39 may be returned by the ICC:

State of nonvolatile memory unchanged

SW1 SW2
‘00’
‘64’
‘00’ Wrong length (Le field not present)
‘67’
Conditions of use not satisfied
‘85’
‘69’
Function not supported
‘81’
‘6A’

Meaning

Table II-39 - GET PROCESSING OPTIONS Error Conditions

#### 2.4.8  INTERNAL AUTHENTICATE Command-Response APDUs

##### 2.4.8.1  Definition and Scope

The INTERNAL AUTHENTICATE command initiates the computation of the
Signed Dynamic Application Data by the card using the challenge data sent from
the IFD and data and a relevant secret key stored in the card.

The response from the ICC consists of returning the Signed Dynamic Application
Data to the terminal.

##### 2.4.8.2  Command Message

The INTERNAL AUTHENTICATE command message is coded according to Table
II-40:

II-26

Part II - Data Elements and Commands

Code
CLA
INS
P1
P2
Lc
Data
Le

Value

‘00’
‘88’
‘00’
‘00’
Length of authentication-related data
Authentication-related data
‘00’

Table II-40 - INTERNAL AUTHENTICATE Command Message

The reference of the algorithm (P1) of the INTERNAL AUTHENTICATE command
is coded ‘00’, which means that no information is given.  The reference of the
algorithm is known either before issuing the command or is provided in the data
field.

##### 2.4.8.3  Data Field Sent in the Command Message

The data field of the command message contains the authentication-related data
proprietary to an application.  It is coded according to the Dynamic Data
Authentication Data Object List (DDOL) as defined in Part IV of this specification.

##### 2.4.8.4  Data Field Returned in the Response Message

The data field of the response message consists of a BER-TLV coded data object.
The coding of the data object shall be according to one of the following two formats.

•  Format 1:  The data object returned in the response message is a primitive data
object with tag equal to ‘80’.  The value field consists of the value field of the
Signed Dynamic Application Data as specified in Part IV of this specification.

•  Format 2:  The data object returned in the response message is a constructed

data object with tag equal to ‘79’.  The value field may contain several BER-TLV
coded objects, but shall always include the Signed Dynamic Application Data as
specified in Part IV of this specification.  The utilization and interpretation of
proprietary data objects which may be included in this response message are
outside the scope of these specifications.

##### 2.4.8.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’’.

The warning condition shown in Table II-41 may be returned by the ICC:

SW1 SW2
‘62’

‘81’ Returned data may be corrupted

Meaning

Table II-41 - INTERNAL AUTHENTICATE Warning Conditions

Part II - Data Elements and Commands

II-27

The error conditions shown in Table II-42 may be returned by the ICC:

SW1 SW2
‘00’
‘64’
‘00’
‘67’
‘82’
‘68’
‘85’
‘69’
‘80’
‘6A’
‘86’
‘6A’

Meaning
State of nonvolatile memory unchanged
Le field not present
Secure messaging not supported
Conditions of use not satisfied
Incorrect parameters in data field
Incorrect parameters P1 P2

Table II-42 - INTERNAL AUTHENTICATE Error Conditions

#### 2.4.9  PIN CHANGE/UNBLOCK Command-Response APDUs

##### 2.4.9.1  Definition and Scope

The PIN CHANGE/UNBLOCK command is a post-issuance command.  Its purpose
is to provide the issuer the capability either to unblock the PIN or to change a PIN
and simultaneously unblock the PIN.

Upon successful completion of the PIN CHANGE/UNBLOCK command, the card
shall perform the following functions:

•  The value of the PIN Try Counter shall be reset to the value of the PIN Try

Limit.

•

If requested, the value of the reference PIN shall be set to the new PIN value.

The PIN data transmitted in the command, if present, shall be enciphered for
confidentiality.

##### 2.4.9.2  Command Message

The PIN CHANGE/UNBLOCK command message is coded according to Table II-43.

II-28

Part II - Data Elements and Commands

Code
CLA

INS
P1
P2
Lc
Data

Le

Value

‘8C’ or ‘84’; coding according to the secure
messaging specified in Part IV of this
specification
‘24’
‘00’
‘00’, ‘01’, or ‘02’
Number of data bytes
Enciphered PIN data component, if present,
and MAC data component; coding according to
the secure messaging specified in Part IV of
this specification
Not present

Table II-43 - PIN CHANGE/UNBLOCK Command Message

P2:

If P2 is equal to ‘00’, the PIN is unblocked and the PIN Try Counter is reset
to the PIN Try Limit.  There is no PIN update.

If P2 is equal to ‘01’, the current PIN is used in the update process, the PIN
is updated to the new PIN value, and the PIN Try Counter is reset to the
value of the PIN Try Limit.

If P2 is equal to ‘02’, the PIN is updated to the new PIN, and the PIN Try
Counter is reset to the value of the PIN Try Limit.

If P2 is equal to ‘00’, the Lc shall include the length of the MAC data component.

If P2 is equal to ‘01’ or ‘02’, the Lc shall include the length of the PIN data
component and the MAC data component.

##### 2.4.9.3  Data Field Sent in the Command Message

The data field of the command message contains the PIN data component, if
present, followed by the MAC data component coded according to the secure
messaging format specified in Part IV of this specification.

##### 2.4.9.4  Data Field Returned in the Response Message

The data field of the response message is not present.

##### 2.4.9.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’.

The warning conditions shown in Table II-44 may be returned by the ICC:

Part II - Data Elements and Commands

II-29

SW1 SW2
‘62’
‘62’

‘00’ No information provided
‘81’

Data may be corrupted

Meaning

Table II-44 - PIN CHANGE/UNBLOCK Warning Condition

The error conditions shown in Table II-45 may be returned by the ICC:

SW1
‘64’
‘65’
‘69’
‘69’
‘69’
‘69’
‘6A’
‘6A’

Meaning
State of nonvolatile memory unchanged

SW2
‘00’
‘81’ Memory failure
‘82’
‘84’
‘87’
‘88’
‘86’
‘88’

Security status not satisfied
Referenced data invalidated
Secure messaging data object missing
Secure messaging data object incorrect
Incorrect parameters P1 P2
Referenced data not found

Table II-45 - PIN CHANGE/UNBLOCK Error Conditions

#### 2.4.10  READ RECORD Command-Response APDUs

##### 2.4.10.1  Definition and Scope

The READ RECORD command reads a file record in a linear file.

The response from the ICC consists of returning the record.

##### 2.4.10.2  Command Message

The READ RECORD command message is coded according to Table II-46:

Value

Code
CLA
INS
P1
P2

‘00’
‘B2’
Record number
Reference control parameter (see
Table II-47)
Not present
Data Not present
‘00’

Le

Lc

Table II-46 - READ RECORD Command Message

Table II-47 defines the reference control parameter of the command message:

II-30

Part II - Data Elements and Commands

b8 b7 b6 b5 b4 b3 b2 b1

Meaning

SFI
P1 is a record number

Table II-47 - READ RECORD Command Reference Control Parameter

##### 2.4.10.3  Data Field Sent in the Command Message

The data field of the command message is not present.

##### 2.4.10.4  Data Field Returned in the Response Message

The data field of the response message of any successful READ RECORD command
contains the record read. For SFIs in the range 1-10, the record is a BER-TLV
constructed data object as defined in Annex C and coded as shown in Table II-48:

 ‘70’

Length

Record Template

Table II-48 - READ RECORD Response Message Data Field

The response message to READ RECORD for SFIs outside the range 1-10 is outside
the scope of this specification.

##### 2.4.10.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’.

The warning condition shown in Table II-49 may be returned by the ICC:

SW1 SW2
‘81’
‘62’

Meaning
Part of returned data may be corrupted

Table II-49 - READ RECORD Warning Conditions

The error conditions shown in Table II-50 may be returned by the ICC:

Meaning

State of nonvolatile memory unchanged

SW1 SW2
‘00’
‘64’
‘00’ Wrong length (Le field not present)
‘67’
‘81’
‘69’
‘81’
‘6A’
‘82’
‘6A’
‘83’
‘6A’

Command incompatible with file organisation
Function not supported
File not found
Record not found

Table II-50 - READ RECORD Error Conditions

Part II - Data Elements and Commands

II-31

#### 2.4.11  SELECT Command-Response APDUs

##### 2.4.11.1  Definition and Scope

The SELECT command is used to select the ICC PSE, DDF, or ADF corresponding
to the submitted file name or AID.  The selection of an application is described in
Part III of this specification.

A successful execution of the command sets the path to the PSE, DDF, or ADF.

Subsequent commands apply to AEFs associated to the selected PSE, DDF, or ADF
using SFIs.

The response from the ICC consists of returning the FCI.

##### 2.4.11.2  Command Message

The SELECT command message is coded according to Table II-51:

Code
CLA
INS
P1

P2
Lc
Data
Le

Value

‘00’
‘A4’
Reference control parameter (see
Table II-52)
‘00’
‘05’-‘10’
File name
‘00’

Table II-51 - SELECT Command Message

Table II-52 defines the reference control parameter of the SELECT command
message:

b8 b7 b6 b5 b4 b3 b2 b1

Meaning

Select by name

Table II-52 - SELECT Command Reference Control Parameter

##### 2.4.11.3  Data Field Sent in the Command Message

The data field of the command message contains the PSE name or the DF name or
the AID to be selected.

II-32

Part II - Data Elements and Commands

##### 2.4.11.4  Data Field Returned in the Response Message

The data field of the response message contains the FCI specific to the selected PSE,
DDF, or ADF.  The tags defined in Table II-53 to Table II-55 apply to this
specification.  Additional tags returned in the FCI that are not described in this
specification shall be ignored.

Table II-53 defines the FCI returned by a successful selection of the PSE:

Tag
‘6F’
‘84’
‘A5’
‘88’
‘5F2D’
‘9F11’
‘BF0C’

Value

FCI Template
DF Name
FCI Proprietary Template
SFI of the directory elementary file
Language Preference
Issuer Code Table Index
FCI Issuer Discretionary Data

Presence
M
M
M
M
O
O
O

Table II-53 - SELECT Response Message Data Field (FCI) of the PSE

Table II-54 defines the FCI returned by a successful selection of a DDF:

Tag
‘6F’
‘84’
‘A5’
‘88’
‘BF0C’

Value

FCI Template
DF Name
FCI Proprietary Template
SFI of the directory elementary file
FCI Issuer Discretionary Data

Presence
M
M
M
M
O

Table II-54 - SELECT Response Message Data Field (FCI) of a DDF

Table II-55 defines the FCI returned by a successful selection of an ADF:

Tag
‘6F’
‘84’
‘A5’
‘87’
‘9F38’
‘BF0C’

Value

FCI Template
DF Name
FCI Proprietary Template
Application Priority Indicator
PDOL
FCI Issuer Discretionary Data

Presence
M
M
M
O
O
O

Table II-55 - SELECT Response Message Data Field (FCI) of an ADF

##### 2.4.11.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’.

Part II - Data Elements and Commands

II-33

The warning condition shown in Table II-56 may be returned by the ICC:

SW1 SW2
‘83’
‘62’
‘84’
‘62’

Meaning
Selected file invalidated
FCI not formatted according to P2

Table II-56 - SELECT Warning Condition

The error conditions shown in Table II-57 may be returned by the ICC:

SW1
‘64’
‘6A’
‘6A’
‘6A’
‘67’

SW2
‘00’
‘81’
‘82’
‘86’
‘00’

Meaning
State nonvolatile memory unchanged
Function not supported
File not found
Incorrect parameters P1 P2
Lc inconsistent with P1 P2

Table II-57 - SELECT Error Conditions

Note:  SW1 SW2 = ‘6A82’ shall be used to indicate there are no more files matching the partial name
when the card supports the partial name selection process.

#### 2.4.12  VERIFY Command-Response APDUs

##### 2.4.12.1  Definition and Scope

The VERIFY command initiates in the ICC the comparison of the Transaction PIN
Data sent in the data field of the command with the reference PIN data associated
with the application.  The manner in which the comparison is performed is
proprietary to the application in the ICC.

The VERIFY command applies when the Cardholder Verification Method (CVM)
chosen from the CVM List is an offline PIN, as described in the ICC Application
Specification for Payment Systems.

##### 2.4.12.2  Command Message

The VERIFY command message is coded according to Table II-58:

II-34

Part II - Data Elements and Commands

Code
CLA
INS
P1
P2
Lc
Data
Le

Value

‘00’
‘20’
‘00’
‘00’
var.
Transaction PIN Data
Not present

Table II-58 - VERIFY Command Message

P2 = ‘00’ indicates that no particular qualifier is used.  The processing of the
VERIFY command in the ICC should know how to find the PIN data
unambiguously.

##### 2.4.12.3  Data Field Sent in the Command Message

The data field of the command message contains the value field of tag ‘99’.

##### 2.4.12.4  Data Field Returned in the Response Message

The data field of the response message is not present.

##### 2.4.12.5  Processing State Returned in the Response Message

A successful execution of the command is coded by ‘9000’.

When for the currently selected application the comparison between the
Transaction PIN Data and the reference PIN data performed by the VERIFY
command fails, the ICC shall return SW2 = ‘Cx’, where ‘x’ represents the number of
retries still possible.  When the card returns ‘C0’, no more retries are left, and the
CVM shall be blocked.  Any subsequent VERIFY command applied in the context of
that application shall then fail with SW1 SW2 = ‘6983’.

The warning condition shown in Table II-59 may be returned by the ICC:

SW1
‘63’

SW2
‘Cx’ Verification failed, ‘x’ indicates the

Meaning

number of further retries allowed

Table II-59 - VERIFY Warning Condition

The error conditions shown in Table II-60 may be returned by the ICC:

Part II - Data Elements and Commands

II-35

SW1
‘64’
‘69’
‘69’
‘6A’
‘6A’

SW2
‘00’
‘83’
‘84’
‘86’
‘88’

Meaning
State of nonvolatile memory unchanged
Authentication method (PIN) blocked
Referenced data invalidated
Incorrect parameters P1 P2
Referenced data not found

Table II-60 - VERIFY Error Conditions

II-36

Part II - Data Elements and Commands

## Part III

Application Selection

Part III - Application Selection

III-1

1.  Application Selection

This section describes the application selection process from the standpoint of both
the card and the terminal.  The logical structure of data and files within the card
that are required for the process is specified, after which the terminal logic using
the card structure is described.

The application selection process described in this section is the process by which
the terminal uses data in the ICC according to protocols defined herein to determine
which payment system application is to be run for a transaction.  The process is
described in two steps:

1.  Create a list of applications that are mutually supported by the card and the

terminal.

2.  Select the application to be run from the list generated by step 1.

It is the intent of this section to describe the necessary information in the card and
two terminal selection algorithms that yields the correct results.  Other terminal
selection algorithms that yield the same results are permitted in place of the
selection algorithms described here.

Application selection is always the first application function performed.

A payment system application is comprised of the following:

•  A set of files in the ICC providing data customised by the issuer.

•  Data in the terminal provided by the acquirer or the merchant.

•  An application protocol agreed upon by both the ICC and the terminal.

Applications are uniquely identified by AIDs conforming to ISO/IEC 7816-5 (see
section III-1.1).

The techniques chosen by the payment systems and described herein are designed
to meet the following key objectives:

•  Ability to work with ICCs with a wide range of capabilities.

•  Ability for terminals with a wide range of capabilities to work with all ICCs
supporting payment system applications according to this specification.

•  Conformance with ISO standards.

•  Ability of ICCs to support multiple applications, not all of which need to be

payment system applications.

III-2

Part III - Application Selection

•  As far as possible, provide the capability for applications conforming with this

specification to co-reside on cards with presently existing applications.

•  Minimum overhead in storage and processing.

•  Ability for the issuer to optimise the selection process.

The set of data that the ICC contains in support of a given application is defined by an
ADF selected by the terminal using a SELECT command and an AFL returned by the
ICC in response to a GET PROCESSING OPTIONS command.

### 1.1  Coding of Payment System Application Identifier

The structure of the AID is according to ISO/IEC 7816-5 and consists of two parts:

1.  A Registered Application Provider Identifier (RID) of 5 bytes, unique to an

application provider and assigned according to ISO/IEC 7816-5.

2.  An optional field assigned by the application provider of up to 11 bytes.  This

field is known as a Proprietary Application Identifier Extension (PIX) and may
contain any 0-11 byte value specified by the provider.  The meaning of this field
is defined only for the specific RID and need not be unique across different RIDs.

Additional ADFs defined under the control of other application providers may be
present in the ICC but shall avoid duplicating the range of RIDs assigned to
payment systems.  Compliance with ISO/IEC 7816-5 shall assure this avoidance.

### 1.2  Structure of the Payment Systems Environment

The Payment Systems Environment begins with a Directory Definition File (DDF)
given the name ‘1PAY.SYS.DDF01’.  The presence of this DDF is mandatory.  This
DDF is mapped onto a DF within the card, which may or may not be the MF.  As
with all DDFs, this DDF shall contain a Payment Systems Directory.  The FCI of
this DDF shall contain at least the information defined for all DDFs in Part II, and,
optionally, the Language Preference (tag ‘5F2D’) and the Issuer Code Table Index
(tag ‘9F11’).

The directory attached to this initial DDF contains entries for ADFs that are
formatted according to this specification, although the applications defined by those
ADFs may or may not conform to this specification.  The directory may also contain
entries for other Payment System’s DDFs, which shall conform to this specification.

The directory is not required to have entries for all DDFs and ADFs in the card, and
following the chain of DDFs may not reveal all applications supported by the card.
However, only applications that are revealed by following the chain of DDFs
beginning with the initial directory can be assured of international interoperability.

Part III - Application Selection

III-3

See Annex D for examples of the internal logic structure of an ICC.

### 1.3  Coding of a Payment System’s Directory

A Payment System’s Directory (hereafter referred to as simply a directory) is a linear
file identified by an SFI in the range 1 to 10.  The SFI for the directory is contained in
the FCI of the DDF to which the directory is attached.  The directory is read using the
READ RECORD command as defined in Part II of this specification.  A record may
have several entries, but a single entry shall always be encapsulated in a single record.

Each entry in a Payment Systems directory is an Application Template (tag ‘61’) and
shall contain the information according to Table III-1, Table III-2, and Table III-3:

Tag
‘9D’
‘52’
‘73’

Length
5-16
var.
var.

Value

DDF Name
Command to Perform (see section III-1.4)
Directory Discretionary Template

Table III-1 -  DDF Directory Entry Format

Tag
‘4F’
‘50’
‘9F12’
‘87’

Length
5-16
1-16
1-16

‘52’
‘73’

var.
var.

Value

ADF Name (AID)
Application Label
Application Preferred Name
Application Priority Indicator (see Table
III-3)
Command to Perform (see section III-1.4)
Directory Discretionary Template

Table III-2 -  DDF Directory Entry Format

Presence
M
O
O9

Presence
M
M
O
O

O
O9

b7-b5

b4-b1

b8

xxx

xxxx
(except
0000)

Definition
Application cannot be selected without
confirmation of cardholder
Application may be selected without
confirmation of cardholder
RFU
No priority assigned
Order in which the application is to be listed
or selected, ranging from 1-15, with 1 being
highest priority

Table III-3 -  DDF Directory Entry Format

9 Other data objects not relevant to this specification may appear in this constructed data object.

III-4

Part III - Application Selection

### 1.4  Use of Command to Perform in a Directory Entry

A directory entry is always associated with a single unique DF within the ICC.  In
the absence of a Command to Perform in a directory entry, selection of the
particular DF associated with the entry shall be performed by using a SELECT
command as described in Part II, using the ADF or DDF name from the directory
entry as a file name.  Some ICCs, however, may interpret the SELECT command
ambiguously, such as an ICC supporting partial DF names where the name in an
entry might be interpreted as the partial name of another DF within the card.

The Command to Perform is provided as a mechanism the ICC may use to
unambiguously select the correct DF, that is, the one associated with the directory
entry.  The Command to Perform may be a SELECT command of a different form
than ‘select by name’ (such as a select by path or a select by file identifier) or any
other command that results in selecting the correct DF and returning the FCI.
When this command to perform data object is present, the terminal shall use it in
place of the select-by-name to select the associated DF.  The specific command to be
used in the Command to Perform is outside the scope of this specification.

### 1.5  Coding of Other Directories

Directories other than the initial directory are optional within the Payment Systems
Environment, but there is no defined limit to the number of such directories that
may exist.  Each such directory is located by a Directory SFI data object contained
in the FCI of each DDF.  The Directory SFI contains the SFI to be used in the READ
RECORD commands for reading the directory.  The SFI shall be valid for reading
the directory when the DDF containing the directory is the current file selected.

A Directory SFI data object shall appear within the proprietary data field of the FCI
of a DDF (the FCI Proprietary Template).  A DDF shall contain at most one
directory, and therefore the SFI data object shall appear only once within the FCI.

Except for the initial directory, all entries in a directory shall be for ADFs or DDFs
beginning with the name of the DDF containing the directory.  All directories,
including the initial directory, have the same format, as described in section III-1.3.

### 1.6  Application Selection in the Terminal

The terminal shall maintain a list of applications supported by the terminal and
their AIDs.  This section describes two procedures for determining which of those
applications is to be run.  One procedure is intended for a terminal supporting only
a few applications, while the other is intended for a terminal supporting a large
number of applications.

Part III - Application Selection

III-5

#### 1.6.1  Explicit Selection of Terminal Supported Applications

If the number of applications supported by a terminal is small, the terminal may
simply issue a SELECT command for each application in turn.  If the SELECT
command is successful (SW1 SW2 = ‘9000’), the terminal verifies the correct
application selection by comparing the AID of the supported application with the
file name contained in the FCI of the selected file.  If they match, the application is
supported by the ICC.  If the supported application matches the beginning of the
name of the returned file, but the file name is longer than that of the supported
application, the terminal reissues the same SELECT command and re-verifies the
application selection.  If the ICC returns SW1 SW2 other than ‘9000’, or if the ICC
returns SW1 SW2 = ‘9000’ but the AID does not match the file name or the
beginning of the file name in the ICC, the card does not support the application.

Once all applications supported by the terminal have been selected the list of
mutually supported applications is known.  The terminal shall then select the
specific application to be run.  The process for this selection is described in section
III-1.6.3.

Explicit selection of all applications supported by the terminal is intended for
terminals that support only a minimal set of applications and that do not supply a
list of potential applications to the cardholder.  This procedure does not provide for
the terminal to access the Application Label or the Application Preferred Name,
which exist only in the directory.

#### 1.6.2  Use of the Payment Systems Directories

Alternatively, a terminal supporting a larger number of applications may use the
directory (or directories) to determine the applications supported by the card.  The
directory structure in the card shall be designed so that the process described
herein reveals the appropriate applications to the terminal.  The steps the terminal
takes to correctly use the directories shall be as follows:

1.  The terminal begins with an explicit selection of the Payment Systems

Environment using a SELECT command as described in Part II and a file name
of ‘1PAY.SYS.DDF01’.  This establishes the payment systems environment and
makes the initial directory accessible.

2.  The terminal reads all the records in the directory beginning with record

number 1 and continuing with successive records until the card returns SW1
SW2 = ‘6A83’, which indicates that the record number requested does not exist.
If the card returns SW1 SW2 = ‘6A83’ in response to a READ RECORD for
record number 1, no directory entries exist, and step 6 (below) applies.

3.  If the name of an ADF in the directory matches one of the applications

supported by the terminal, the application joins the ‘candidate list’ for final
application selection.

III-6

Part III - Application Selection

4.  If an entry appears in the directory for a DDF and the DDF name matches the
start of at least one AID supported by the terminal (for example, a DDF name
1234 would match a supported AID = 12345678), the terminal selects the DDF
indicated.  If the entry contains a ‘Command to Perform’, the selection is done
using the command which is the value portion of the Command to Perform.  If
the Command to Perform is not present in this entry, the terminal issues a
SELECT command using the DDF Name.  Using the Directory SFI from the FCI
of the selected DDF, the directory is read and processed according to rule 3, after
which the terminal continues processing the previous directory.

5.  When the terminal completes the list in the first directory, all ADFs that can be

found by this procedure have been determined.  The search is complete.

6.  The terminal may know other ways to find proprietary applications within the
card (for example, specific selection by AID for local or non-payment system
applications), but this is outside the scope of this specification.

#### 1.6.3  Selecting the Application to be Run

Once the terminal determines the list of mutually supported applications, it shall
determine the single application to be run.  This shall be performed using one of the
following methods:

1.  If there are no mutually supported applications, the transaction is terminated.

2.  If there is only one mutually supported application, the terminal checks b8 of
the Application Priority Indicator for that application.  If b8 = ‘0’, the terminal
selects the application.  If b8 = ‘1’ and the terminal provides for confirmation by
the cardholder, the terminal requests confirmation and selects the application if
the cardholder approves.  If the terminal does not provide for confirmation by
the cardholder, or if the terminal requests confirmation and the cardholder does
not approve, the terminal terminates the transaction.

3.  Displaying the list and offering the selection to the cardholder.  This is the

preferred method.

If a list is presented to the cardholder, it shall be in priority sequence, with the
highest priority application listed first.  If there is no priority sequence specified
in the card, the list should be in the order in which the applications were
encountered in the card, unless the terminal has its own preferred order.  The
same applies where duplicate priorities are assigned to multiple applications or
individual entries are missing the Application Priority Indicator; that is, in this
case, the terminal may use its own preferred order or display the duplicate
priority or nonprioritised applications in the order encountered in the card.

4.  The terminal may select the application without cardholder assistance.  In this
case, the terminal shall select the highest priority application from the list of
mutually supported applications, except that if the terminal does not provide for

Part III - Application Selection

III-7

confirmation of the selected application, applications prohibiting such selection
(b8 = ‘1’ in the Application Priority Indicator) shall be excluded from possible
selection.

Once the application to be run is determined by the terminal or by the cardholder,
the application shall be selected.  If the directory entry associated with the
application specifies a Command to Perform, the terminal uses the value field as
the command to select the appropriate application.  If the Command to Perform is
not present, a SELECT command coded according to Part II shall be issued by the
terminal for the application.  Whichever command is used, if the command returns
other than ‘9000’ in SW1 SW2, the application shall be removed from the candidate
list and application selection shall resume by redisplaying the list to the cardholder
without the application, or by selecting the next higher priority application.  The
terminal shall inform the cardholder of the action taken, if appropriate.

III-8

Part III - Application Selection

## Part IV

Security Aspects

Part IV - Security Aspects

IV-1

1.  Static Data Authentication

Static data authentication is performed by the terminal using a digital signature
based on public key techniques to confirm the legitimacy of critical ICC-resident
static data identified by the AFL.  This detects unauthorised alteration of data after
personalisation.

Static data authentication requires the existence of a certification authority, which
is a highly secure cryptographic facility that ‘signs’ the issuer’s public keys.  Every
terminal conforming to this specification shall contain the appropriate certification
authority's public key(s) for every application recognised by the terminal.  This
specification permits multiple AIDs to share the same ‘set’ of certification authority
public keys.  The relationship between the data and the cryptographic keys is shown
in Figure IV-1.

Issuer

Certification Authority

Private Key
(Issuer)
SI

Public Key
(Issuer)
PI

Private Key
(CA)
SCA

Public Key
(CA)
PCA

PI certified
with SCA

Acquirer

Distributed to Acquirer
(Resides in Terminal)

IC Card

Communication between IC Card and Terminal

IC Terminal

Card provides to terminal :
- PI  certified by Certification Authority
- Card data with digital signature

Terminal :
- Uses PCA  to verify that the Issuer’s PI

was certified by the CA

- Uses PI to verify the digital signature

of the card data

Figure IV-1 - Diagram of Static Data Authentication

ICCs that support static data authentication shall contain the following data
elements:

•  Certification Authority Public Key Index:  This one-byte data element contains a
binary number that indicates which of the application’s certification authority
public keys and its associated algorithm that reside in the terminal is to be used
with this ICC.

IV-2

Part IV - Security Aspects

•

Issuer Public Key Certificate:  This variable-length data element is provided by
the appropriate certification authority to the card issuer.  When the terminal
verifies this data element, it authenticates the Issuer Public Key plus additional
data as described in section IV-1.3.

•  Signed Static Application Data:  A variable-length data element generated by

the issuer using the private key that corresponds to the public key authenticated
in the Issuer Public Key Certificate.  It is a digital signature covering critical
ICC-resident static data elements, as described in section IV-1.4.

•

•

Issuer Public Key Remainder:  A variable length data element.  Its presence in
the ICC is optional.  See section IV-1.1 for further explanation.

Issuer Public Key Exponent:  A variable length data element provided by the
issuer.  See section IV-1.1 for further explanation.

To support static data authentication, each terminal shall be able to store multiple
certification authority public keys and shall associate with each such key the key-
related information to be used with the key (so that terminals can in the future
support multiple algorithms and allow an evolutionary transition from one to
another).  The terminal shall be able to locate any such key (and the key-related
information) given the RID and Certification Authority Public Key Index as
provided by the ICC.

Static data authentication shall use a reversible algorithm as specified in Annex
E2.1 and Annex F2.  Section IV-1.1 contains an overview of the keys and certificates
involved in the static data authentication process, and sections IV-1.2 to IV-1.4
specify the three main steps in the process, namely

•  Retrieval of the Certification Authority Public Key by the terminal.

•  Retrieval of the Issuer Public Key by the terminal.

•  Verification of the Signed Static Application Data by the terminal.

### 1.1  Keys and Certificates

To support static data authentication, an ICC shall contain the Signed Static
Application Data, which is signed with the Issuer Private Key.  The Issuer Public
Key shall be stored on the ICC with a public key certificate.

The bit length of all moduli shall be a multiple of 8, the leftmost bit of its leftmost
byte being 1.  All lengths are given in bytes.

The signature scheme specified in Annex E2.1 is applied to the data specified in
Table IV-1 using the Certification Authority Private Key SCA in order to obtain the
Issuer Public Key Certificate.

Part IV - Security Aspects

IV-3

The public key pair of the certification authority has a public key modulus of N CA
bytes, where NCA £  248.

The signature scheme specified in Annex E2.1 is applied to the data specified in
Table IV-2 using the Issuer Private Key SI in order to obtain the Signed Static
Application Data.

The public key pair of the issuer has an Issuer Public Key Modulus of N I bytes,
where NI < 248 and NI < NCA.  If NI > (NCA -  36), the Issuer Public Key Modulus is
split into two parts, namely one part consisting of the N CA -  36 most significant
bytes of the modulus (the Leftmost Digits of the Issuer Public Key) and a second
part consisting of the remaining NI -  (NCA -  36) least significant bytes of the
modulus (the Issuer Public Key Remainder).

All the information necessary for static data authentication is specified in Table IV-
3 and stored in the ICC.  With the exception of the RID, which can be obtained from
the AID, this information may be retrieved with the READ RECORD command.  If
any of this data is missing, static data authentication has failed.

IV-4

Part IV - Security Aspects

Field Name
Certificate Format
Issuer
Identification
Number
Certificate
Expiration Date
Certificate Serial
Number

Hash Algorithm
Indicator

Issuer Public Key
Algorithm
Indicator
Issuer Public Key
Length
Issuer Public Key
Exponent Length
Issuer Public Key
or Leftmost Digits
of the Issuer Public
Key

Length

NCA –

Issuer Public Key
Remainder

0 or NI
– NCA
+ 36

Issuer Public Key
Exponent

1 to
NI/4

Description

Hex. value ‘02’
Leftmost 3-8 digits from the Primary
Account Number (PAN) (padded to the
right with hex. ‘F’s)
MMYY after which this certificate is
invalid
Binary number unique to this
certificate assigned by the certification
authority
Identifies the hash algorithm used to
produce the Hash Result in the digital
signature scheme10
Identifies the digital signature
algorithm to be used with the Issuer
Public Key10
Identifies the length of the Issuer
Public Key Modulus in bytes
Identifies the length of the Issuer
Public Key Exponent in bytes
If NI £  NCA – 36, this field consists of
the full Issuer Public Key padded to
the right with NCA – 36 – NI bytes of
value ‘BB’

If NI > NCA – 36, this field consists of
the NCA – 36 most significant bytes of
the Issuer Public Key11
This field is only present if NI > NCA –
36 and consists of the NI – NCA + 36
least significant bytes of the Issuer
Public Key.
Issuer Public Key Exponent

Format
b
cn 8

n 4

b

b

b

b

b

b

b

b

Table IV-1 - Issuer Public Key Data to be Signed by the Certification Authority
(i.e., input to the hash algorithm)

10 See Annex F for specific values assigned to approved algorithms.
11 As can be seen in Annex E2.1, N CA -  22 bytes of the data signed are retrieved from the signature.
Since the length of the first through the eighth data elements in  Table IV-1 is 14 bytes, there are NCA -
22 -  14 = NCA -  36 bytes remaining in the signature to store the Issuer Public Key Modulus.

Part IV - Security Aspects

IV-5

Field Name

Signed Data
Format
Hash Algorithm
Indicator

Data
Authentication
Code
Pad Pattern

Static Data to be
Authenticated

Length

Description

Hex. value ‘03’

Format
b

Identifies the hash algorithm used to
produce the Hash Result in the digital
signature scheme10
Issuer-assigned code

NI -  26

var.

Pad pattern consisting of NI -  26
bytes of value ‘BB’12
Static data to be authenticated as
specified in the ICC Application
Specification for Payment Systems

b

b

b

-

Table IV-2 - Static Application Data to be Signed by the Issuer
 (i.e., input to the hash algorithm)

Tag
-
‘8F’
‘90’
‘92’

‘9F32’
‘93’
-

Length

NCA
NI – NCA
+ 36
1 to NI/4
NI
var.

Value
Registered Application Provider Identifier (RID)
Certification Authority Public Key Index
Issuer Public Key Certificate
Issuer Public Key Remainder, if present

Format
b
b
b
b

Issuer Public Key Exponent
Signed Static Application Data
Static data to be authenticated as specified in the
ICC Application Specification for Payment
Systems

b
b
-

Table IV-3 - Data Objects Required for Static Data Authentication

### 1.2  Retrieval of the Certification Authority Public Key

The terminal reads the Certification Authority Public Key Index.  Using this index
and the RID, the terminal shall identify and retrieve the terminal-stored
Certification Authority Public Key Modulus and Exponent and the associated key-
related information, and the corresponding algorithm to be used.  If the terminal
does not have the key stored associated with this index and RID, static data
authentication has failed.

12 As can be seen in Annex E2.1, N I -  22 bytes of the data signed are retrieved from the signature.
Since the first through the third data elements in Table IV-2 total 4 bytes, there are NI -  22 -  4 = NI -
26 bytes left for the data to be stored in the signature.

IV-6

Part IV - Security Aspects

### 1.3  Retrieval of the Issuer Public Key

1.  If the Issuer Public Key Certificate has a length different from the length of the
Certification Authority Public Key Modulus obtained in the previous section,
static data authentication has failed.

2.  In order to obtain the recovered data specified in Table IV-4, apply the recovery
function specified in Annex E2.1 to the Issuer Public Key Certificate using the
Certification Authority Public Key in conjunction the corresponding algorithm.  If
the Recovered Data Trailer is not equal to ‘BC’, static data authentication has
failed.

Field Name
Recovered Data
Header
Certificate Format
Issuer Identification
Number
Certificate
Expiration Date
Certificate Serial
Number

Hash Algorithm
Indicator

Issuer Public Key
Algorithm Indicator

Issuer Public Key
Length
Issuer Public Key
Exponent Length
Issuer Public Key or
Leftmost Digits of
the Issuer Public
Key

Hash Result

Recovered Data
Trailer

Length

Description

Hex. value ‘6A’

NCA -

Hex. value ‘02’
Leftmost 3-8 digits from the PAN
(padded to the right with hex. ‘F’s)
MMYY after which this certificate is
invalid
Binary number unique to this
certificate assigned by the
certification authority
Identifies the hash algorithm used to
produce the Hash Result in the
digital signature scheme10
Identifies the digital signature
algorithm to be used with the Issuer
Public Key10
Identifies the length of the Issuer
Public Key Modulus in bytes
Identifies the length of the Issuer
Public Key Exponent in bytes
If NI £  NCA -  36, this field consists of
the full Issuer Public Key padded to
the right with NCA – 36 – NI bytes of
value ‘BB’

If NI > NCA – 36, this field consists of
the NCA – 36 most significant bytes
of the Issuer Public Key11
Hash of the Issuer Public Key and
its related information
Hex. value ‘BC’

Format
b

b
cn 8

n 4

b

b

b

b

b

b

b

b

Table IV-4 - Format of the Data Recovered from the Issuer Public Key Certificate

Part IV - Security Aspects

IV-7

3.  Check the Recovered Data Header.  If it is not ‘6A’, static data authentication has

failed.

4.  Check the Certificate Format.  If it is not ‘02’, static data authentication has

failed.

5.  Concatenate from left to right the second to the tenth data elements in Table IV-
4 (that is, Certificate Format through Issuer Public Key or Leftmost Digits of the
Issuer Public Key), followed by the Issuer Public Key Remainder (if present) and
finally the Issuer Public Key Exponent.

6.  Apply the indicated hash algorithm (derived from the Hash Algorithm Indicator)
to the result of the concatenation of the previous step to produce the hash result.

7.  Compare the calculated hash result from the previous step with the recovered
Hash Result.  If they are not the same, static data authentication has failed.

8.  Verify that the Issuer Identification Number matches the leftmost 3-8 PAN digits

(allowing for the possible padding of the Issuer Identification Number with
hexadecimal ‘F’s).  If not, static data authentication has failed.

9.  Verify that the last day of the month specified in the Certificate Expiration Date
is equal to or later than today's date.  If the Certificate Expiration Date is earlier
than today's date, the certificate has expired, in which case static data
authentication has failed.

10. Verify that the concatenation of RID, Certification Authority Public Key Index,
and Certificate Serial Number is valid.  If not, static data authentication has
failed13.

11. If the Issuer Public Key Algorithm Indicator is not recognised, static data

authentication has failed.

12. If all the checks above are correct, concatenate the Leftmost Digits of the Issuer
Public Key and the Issuer Public Key Remainder (if present) to obtain the Issuer
Public Key Modulus, and continue with the next steps for the verification of the
Signed Static Application Data.

### 1.4  Verification of the Signed Static Application Data

1.  If the Signed Static Application Data has a length different from the length of the

Issuer Public Key Modulus, static data authentication has failed.

2.  In order to obtain the Recovered Data specified in Table IV-5, apply the recovery
function specified in Annex E2.1 on the Signed Static Application Data using the

13 This step is optional and is to allow the revocation of the Issuer Public Key Certificate against a list
that may be kept by the terminal.

IV-8

Part IV - Security Aspects

Issuer Public Key in conjunction the corresponding algorithm.  If the Recovered
Data Trailer is not equal to ‘BC’, static data authentication has failed.

Field Name
Recovered Data
Header
Signed Data
Format
Hash Algorithm
Indicator

Data
Authentication
Code
Pad Pattern

Hash Result

Recovered Data
Trailer

Length

Description

Hex. value ‘6A’

Hex. value ‘03’

Identifies the hash algorithm used to
produce the Hash Result in the digital
signature scheme10
Issuer-assigned code

NI – 26

Pad pattern consisting of NI -  26 bytes
of value ‘BB’12
Hash of the Static Application Data to
be authenticated
Hex. value ‘BC’

Format
b

b

b

b

b

b

b

Table IV-5 - Format of the Data Recovered from the Signed Static Application Data

3.  Check the Recovered Data Header.  If it is not ‘6A’, static data authentication has

failed.

4.  Check the Signed Data Format.  If it is not ‘03’, static data authentication has

failed.

5.  Concatenate from left to right the second to the fifth data elements in Table IV-5
(that is, Signed Data Format through Pad Pattern), followed by the static data to
be authenticated as specified in the ICC Application Specification for Payment
Systems.

6.  Apply the indicated hash algorithm (derived from the Hash Algorithm Indicator)
to the result of the concatenation of the previous step to produce the hash result.

7.  Compare the calculated hash result from the previous step with the recovered
Hash Result.  If they are not the same, static data authentication has failed.

If all of the above steps were executed successfully, static data authentication was
successful.

Part IV - Security Aspects

IV-9

2.  Dynamic Data Authentication

Dynamic data authentication is performed by the terminal using a digital signature
based on public key techniques to authenticate the ICC, and confirm the legitimacy
of critical ICC-resident data identified by the ICC dynamic data and data received
from the terminal identified by the Dynamic Data Authentication Data Object List
(DDOL).  This precludes the counterfeiting of any such card.

Dynamic data authentication requires the existence of a certification authority, a
highly secure cryptographic facility that ‘signs’ the Issuer’s Public Keys.  Every
terminal conforming to this specification shall contain the appropriate certification
authority's public key(s) for every application recognised by the terminal.  This
specification permits multiple AIDs to share the same ‘set’ of certification authority
public keys.  The relationship between the data and the cryptographic keys is shown
in Figure IV-2.

Issuer

Issuer

Certification Authority

Acquirer

Private Key
(IC Card)
SIC

Public Key
(IC Card)
PIC

Private Key
(Issuer)
SI

Public Key
(Issuer)
PI

Private Key
(CA)
SCA

Public Key
(CA)
PCA

Distributed to Acquirer
(Resides in Terminal)

PIC certified
with SI

PI certified
with SCA

IC Card

Communication between IC Card and Terminal

IC Terminal

Card provides to terminal :
- PIC  certified by Issuer
- PI  certified by Certfication Authority
- Card and terminal dynamic data with digital signature

Terminal :
- Uses PCA  to verify that the Issuer’s PI

was certified by the CA

- Uses PI  to verify that the Card’s PIC

was certified  by  the Issuer

- Uses PIC to verify the digital signature

of the card data

Figure IV-2 - Diagram of Dynamic Data Authentication

ICCs that support dynamic data authentication shall contain the following data
elements:

•  Certification Authority Public Key Index:  This one-byte data element contains a
binary number that indicates which of the application’s certification authority

IV-10

Part IV - Security Aspects

public keys and its associated algorithm that reside in the terminal is to be used
with this ICC.

Issuer Public Key Certificate:  This variable-length data element is provided by
the appropriate certification authority to the card issuer.  When the terminal
verifies this data element, it authenticates the Issuer Public Key plus additional
data as described in section IV-2.3.

ICC Public Key Certificate:  This variable-length data element is provided by the
issuer to the ICC.  When the terminal verifies this data element, it
authenticates the ICC Public Key plus additional data as described in section
IV-2.4.

Issuer Public Key Remainder:  A variable-length data element.  See section IV-
2.1 for further explanation.

Issuer Public Key Exponent:  A variable-length data element provided by the
issuer. See section IV-2.1 for further explanation.

ICC Public Key Remainder:  A variable-length data element.  See section IV-2.1
for further explanation.

ICC Public Key Exponent:  A variable-length data element provided by the
issuer.  See section IV-2.1 for further explanation.

ICC Private Key:  An ICC internal variable-length data element used to
generate the Signed Dynamic Application Data as described in section IV-2.5.

•

•

•

•

•

•

•

ICCs that support dynamic data authentication shall generate the following data
element:

•  Signed Dynamic Application Data:  A variable-length data element generated by
the ICC using the private key that corresponds to the public key authenticated
in the ICC Public Key Certificate.  It is a digital signature covering critical ICC-
resident and terminal data elements, as described in section IV-2.5.

To support dynamic data authentication, each terminal shall be able to store
multiple certification authority public keys and shall associate with each such key
the key-related information to be used with the key (so that terminals can in the
future support multiple algorithms and allow an evolutionary transition from one to
another).  The terminal shall be able to locate any such key (and key-related
information) given the RID and Certification Authority Public Key Index as
provided by the ICC.

Dynamic data authentication shall use a reversible algorithm as specified in Annex
E2.1 and Annex F2.  Section IV-2.1 contains an overview of the keys and certificates
involved in the dynamic data authentication process, and sections IV-2.3 to IV-2.6
specify the five main steps in the process, namely

Part IV - Security Aspects

IV-11

•  Retrieval of the Certification Authority Public Key by the terminal.

•  Retrieval of the Issuer Public Key by the terminal.

•  Retrieval of the IC Public Key by the terminal.

•  Dynamic signature generation by the ICC.

•  Dynamic signature verification by the terminal.

### 2.1  Keys and Certificates

To support dynamic data authentication, an ICC shall own its own unique public
key pair consisting of a private signature key and the corresponding public
verification key.  The ICC Public Key shall be stored on the ICC in a public key
certificate.

More precisely, a three-layer public key certification scheme is used.  Each ICC
Public Key is certified by its issuer, and the certification authority certifies the
Issuer Public Key.  This implies that, for the verification of an ICC signature, the
terminal first needs to verify two certificates in order to retrieve and authenticate
the ICC Public Key, which is then employed to verify the ICC’s dynamic signature.

The bit length of all moduli shall be a multiple of 8, the leftmost bit of its leftmost
byte being 1.  All lengths are given in bytes.

The signature scheme specified in Annex E2.1 is applied on the data in Table IV-6
and on the data in Table IV-7 using the Certification Authority Private Key SCA and
the Issuer Private Key SI in order to obtain the Issuer Public Key Certificate and
ICC Public Key Certificate, respectively.

The public key pair of the certification authority has a Certification Authority
Public Key Modulus of NCA bytes, where NCA £  248.

The public key pair of the issuer has a Public Key Modulus of N I bytes, where NI <
248 and NI < NCA.  If NI > (NCA – 36), the Issuer Public Key Modulus is divided into
two parts, one part consisting of the NCA – 36 most significant bytes of the modulus
(the Leftmost Digits of the Issuer Public Key) and a second part consisting of the
remaining NI -  (NCA – 36) least significant bytes of the modulus (the Issuer Public
Key Remainder).

The public key pair of the ICC has an ICC Public Key Modulus of NIC bytes, where
NIC £  128 and NIC < NI.  If NIC > (NI – 42), the ICC Public Key Modulus is divided
into two parts, one part consisting of the N I – 42 most significant bytes of the
modulus (the Leftmost Digits of the ICC Public Key) and a second part consisting of

IV-12

Part IV - Security Aspects

the remaining NIC – (NI – 42) least significant bytes of the modulus (the ICC Public
Key Remainder).

To execute dynamic data authentication, the terminal shall first retrieve and
authenticate the ICC Public Key (this process is called ICC Public Key
authentication).  All the information necessary for ICC Public Key authentication is
specified in Table IV-8 and stored in the ICC.  With the exception of the RID, which
can be obtained from the AID, this information may be retrieved with the READ
RECORD command. If any of this data is missing, dynamic data authentication has
failed.

Field Name

Certificate Format
Issuer Identification
Number
Certificate
Expiration Date
Certificate Serial
Number

Hash Algorithm
Indicator

Issuer Public Key
Algorithm Indicator

Issuer Public Key
Length
Issuer Public Key
Exponent Length
Issuer Public Key or
Leftmost Digits of
the Issuer Public
Key

Length

NCA –

Issuer Public Key
Remainder

Issuer Public Key
Exponent

0 or NI
– NCA
+ 36

1 to
NI/4

Description

Hex. value ‘02’
Leftmost 3-8 digits from the PAN
(padded to the right with hex. ‘F’s)
MMYY after which this certificate is
invalid
Binary number unique to this
certificate assigned by the
certification authority
Identifies the hash algorithm used to
produce the Hash Result in the
digital signature scheme10
Identifies the digital signature
algorithm to be used with the Issuer
Public Key 10
Identifies the length of the Issuer
Public Key Modulus in bytes
Identifies the length of the Issuer
Public Key Exponent in bytes
If NI £  NCA – 36, this field consists of
the full Issuer Public Key padded to
the right with NCA – 36 – NI bytes of
value ‘BB’

If NI > NCA – 36, this field consists of
the NCA – 36 most significant bytes
of the Issuer Public Key 11
This field is only present if NI > NCA
– 36 and consists of the NI – NCA +
36 least significant bytes of the
Issuer Public Key
Issuer Public Key Exponent

Format
b
cn 8

n 4

b

b

b

b

b

b

b

b

Table IV-6 - Issuer Public Key Data to be Signed by the Certification Authority
(i.e., input to the hash algorithm)

Part IV - Security Aspects

IV-13

Field Name

Certificate Format
Application PAN

Length

Certificate
Expiration Date
Certificate Serial
Number
Hash Algorithm
Indicator

ICC Public Key
Algorithm Indicator

ICC Public Key
Length
ICC Public Key
Exponent Length
ICC Public Key or
Leftmost Digits of
the ICC Public Key

ICC Public Key
Remainder

ICC Public Key
Exponent
Static Data to be
Authenticated

NI – 42

0 or
NIC –
NI + 42

1 to
NIC/4
var.

Description

Hex. value ‘04’
PAN (padded to the right with hex.
‘F’s)
MMYY after which this certificate is
invalid
Binary number unique to this
certificate assigned by the issuer
Identifies the hash algorithm used to
produce the Hash Result in the
digital signature scheme10
Identifies the digital signature
algorithm to be used with the ICC
Public Key10
Identifies the length of the ICC
Public Key Modulus in bytes
Identifies the length of the ICC
Public Key Exponent in bytes
If NIC £  NI –42, this field consists of
the full ICC Public Key padded to
the right with NI – 42 – NIC bytes of
value ‘BB’

If NIC > NI – 42, this field consists of
the NI – 42 most significant bytes of
the ICC Public Key 14
This field is only present if NIC > NI
– 42 and consists of the NI – NCA +
42 least significant bytes of the ICC
Public Key
ICC Public Key Exponent

Static data to be authenticated as
specified in the ICC Application
Specification for Payment Systems

Table IV-7 -  ICC Public Key Data to be Signed by the Issuer
(i.e., input to the hash algorithm)

Format
b
cn 20

n 4

b

b

b

b

b

b

b

b

b

14 As can be seen in Annex E2.1, N I -  22 bytes of the data signed are retrieved from the signature.
Since the first through the eighth data elements in  Table IV-7 total 20 bytes, there are NI -  22 -  20 =
NI -  42 bytes left for the data to be stored in the signature.

IV-14

Part IV - Security Aspects

Tag
-
‘8F’
‘90’
‘92’

‘9F32’
‘9F46’
‘9F48’

‘9F47’
-

Length

NCA
NI – NCA +

1 to NI/4
NI
NIC – NI +

1 to NIC/4
var.

Value
Registered Application Provider Identifier (RID)
Certification Authority Public Key Index
Issuer Public Key Certificate
Issuer Public Key Remainder, if present

Format
b
b
b
b

Issuer Public Key Exponent
ICC Public Key Certificate
ICC Public Key Remainder, if present

ICC Public Key Exponent
Static data to be authenticated as specified in
the ICC Application Specification for Payment
Systems

b
b
b

b
-

Table IV-8 - Data Objects Required for Public Key Authentication for Dynamic
Authentication

### 2.2  Retrieval of the Certification Authority Public Key

The terminal reads the Certification Authority Public Key Index.  Using this index
and the RID, the terminal can identify and retrieve the terminal-stored
Certification Authority Public Key Modulus and Exponent and the associated key-
related information, and the corresponding algorithm to be used.  If the terminal
does not have the key stored associated with this index and RID, dynamic data
authentication has failed.

### 2.3  Retrieval of the Issuer Public Key

1.  If the Issuer Public Key Certificate has a length different from the length of the
Certification Authority Public Key Modulus obtained in the previous section,
dynamic data authentication has failed.

2.  In order to obtain the recovered data specified in Table IV-9, apply the recovery
function specified in Annex E2.1 on the Issuer Public Key Certificate using the
Certification Authority Public Key in conjunction the corresponding algorithm.  If
the Recovered Data Trailer is not equal to ‘BC’, dynamic data authentication has
failed.

Part IV - Security Aspects

IV-15

Field Name
Recovered Data
Header
Certificate Format
Issuer Identification
Number
Certificate
Expiration Date
Certificate Serial
Number

Hash Algorithm
Indicator

Issuer Public Key
Algorithm Indicator

Issuer Public Key
Length
Issuer Public Key
Exponent Length
Issuer Public Key or
Leftmost Digits of
the Issuer Public
Key

Hash Result

Recovered Data
Trailer

Length

Description

Hex. value ‘6A’

NCA –

Hex. value ‘02’
Leftmost 3-8 digits from the PAN
(padded to the right with hex. ‘F’s)
MMYY after which this certificate is
invalid
Binary number unique to this
certificate assigned by the
certification authority
Identifies the hash algorithm used to
produce the Hash Result in the
digital signature scheme10
Identifies the digital signature
algorithm to be used with the Issuer
Public Key10
Identifies the length of the Issuer
Public Key Modulus in bytes
Identifies the length of the Issuer
Public Key Exponent in bytes
If NI £  NCA – 36, this field consists of
the full Issuer Public Key padded to
the right with NCA – 36 – NI bytes of
value ‘BB’

If NI > NCA – 36, this field consists of
the NCA – 36 most significant bytes
of the Issuer Public Key11
Hash of the Issuer Public Key and
its related information
Hex. value ‘BC’

Format
b

b
cn 8

n 4

b

b

b

b

b

b

b

b

Table IV-9 - Format of the Data Recovered from the Issuer Public Key Certificate

3.  Check the Recovered Data Header.  If it is not ‘6A’, dynamic data authentication

has failed.

4.  Check the Certificate Format.  If it is not ‘02’, dynamic data authentication has

failed.

5.  Concatenate from left to right the second to the tenth data elements in Table IV-
9 (that is, Certificate Format through Issuer Public Key or Leftmost Digits of the
Issuer Public Key), followed by the Issuer Public Key Remainder (if present) and
finally the Issuer Public Key Exponent.

IV-16

Part IV - Security Aspects

6.  Apply the indicated hash algorithm (derived from the Hash Algorithm Indicator)
to the result of the concatenation of the previous step to produce the hash result.

7.  Compare the calculated hash result from the previous step with the recovered

Hash Result.  If they are not the same, dynamic data authentication has failed.

8.  Verify that the Issuer Identification Number matches the leftmost 3-8 PAN digits

(allowing for the possible padding of the Issuer Identification Number with
hexadecimal ‘F’s).  If not, dynamic data authentication has failed.

9.  Verify that the last day of the month specified in the Certificate Expiration Date
is equal to or later than today's date.  If the Certificate Expiration Date is earlier
than today's date, the certificate has expired, in which case dynamic data
authentication has failed.

10. Verify that the concatenation of RID, Certification Public Key Index, and

Certificate Serial Number is valid.  If not, dynamic data authentication has
failed13.

11. If the Issuer Public Key Algorithm Indicator is not recognised, dynamic data

authentication has failed.

12. If all the checks above are correct, concatenate the Leftmost Digits of the Issuer
Public Key and the Issuer Public Key Remainder (if present) to obtain the Issuer
Public Key Modulus, and continue with the next steps for the retrieval of the ICC
Public Key.

### 2.4  Retrieval of the ICC Public Key

1.  If the ICC Public Key Certificate has a length different from the length of the
Issuer Public Key Modulus obtained in the previous section, dynamic data
authentication has failed.

2.  In order to obtain the recovered data specified in Table IV-10, apply the recovery
function specified in Annex E2.1 on the ICC Public Key Certificate using the
Issuer Public Key in conjunction the corresponding algorithm.  If the Recovered
Data Trailer is not equal to ‘BC’, dynamic data authentication has failed.

Part IV - Security Aspects

IV-17

Field Name
Recovered Data
Header
Certificate Format
Application PAN

Length

Certificate
Expiration Date
Certificate Serial
Number
Hash Algorithm
Indicator

ICC Public Key
Algorithm Indicator

ICC Public Key
Length
ICC Public Key
Exponent Length
ICC Public Key or
Leftmost Digits of
the ICC Public Key

NI – 42

Description

Hex. value ‘6A’

Hex. value ‘04’
PAN (padded to the right with hex.
‘F’s
MMYY after which this certificate is
invalid
Binary number unique to this
certificate assigned by the issuer
Identifies the hash algorithm used to
produce the Hash Result in the
digital signature scheme10
Identifies the digital signature
algorithm to be used with the ICC
Public Key10
Identifies the length of the ICC
Public Key Modulus in bytes
Identifies the length of the ICC
Public Key Exponent in bytes
If NIC £  NI – 42, this field consists of
the full ICC Public Key padded to
the right with NI – 42 – NIC bytes of
value ‘BB’14

If NIC > NI – 42, this field consists of
the NI -  42 most significant bytes of
the ICC Public Key
Hash of the ICC Public Key and its
related information
Hex. value ‘BC’

Hash Result

Recovered Data
Trailer

Format
b

b
cn 20

n 4

b

b

b

b

b

b

b

b

Table IV-10 - Format of the Data Recovered from the ICC Public Key Certificate

3.  Check the Recovered Data Header.  If it is not ‘6A’, dynamic data authentication

has failed.

4.  Check the Certificate Format.  If it is not ‘04’, dynamic data authentication has

failed.

5.  Concatenate from left to right the second to the tenth data elements in Table IV-
10 (that is, Certificate Format through ICC Public Key or Leftmost Digits of the
ICC Public Key), followed by the ICC Public Key Remainder (if present), the ICC
Public Key Exponent and finally the static data to be authenticated specified in
the ICC Application Specification for Payment Systems.

IV-18

Part IV - Security Aspects

6.  Apply the indicated hash algorithm (derived from the Hash Algorithm Indicator)
to the result of the concatenation of the previous step to produce the hash result.

7.  Compare the calculated hash result from the previous step with the recovered

Hash Result.  If they are not the same, dynamic data authentication has failed.

8.  Check if the recovered PAN is equal to the Application PAN, read from the ICC.

If not, dynamic data authentication has failed.

9.  Verify that the last day of the month specified in the Certificate Expiration Date
is equal to or later than today’s date.  If not, dynamic data authentication has
failed.

10. If the ICC Public Key Algorithm Indicator is not recognised, dynamic data

authentication has failed.

11. If all the checks above are correct, concatenate the Leftmost Digits of the ICC
Public Key and the ICC Public Key Remainder (if present) to obtain the ICC
Public Key Modulus, and continue with the actual dynamic data authentication
described in the two sections below.

### 2.5  Dynamic Signature Generation

1.  After successfully retrieving the ICC Public Key as described above, the terminal
issues an INTERNAL AUTHENTICATE command including the concatenation of
the data elements specified by the DDOL according to the rules specified in Part
II of this specification.

  The ICC may contain the DDOL, but there shall be a default DDOL in the
terminal, specified by the payment system, for use in case the DDOL is not
present in the ICC.

It is mandatory that the DDOL contains the Unpredictable Number generated by
the terminal (tag ‘9F37’, 4 bytes binary).

If any of the following cases occur, dynamic data authentication has failed.

•  Both the ICC and the terminal do not contain a DDOL.

•  The DDOL in the ICC does not include the Unpredictable Number.

•  The ICC does not contain a DDOL and the default DDOL in the terminal

does not include the Unpredictable Number.

2.  The ICC generates a digital signature as described in Annex E2.1 on the data

specified in Table IV-11 using its ICC Private Key SIC in conjunction the
corresponding algorithm.  The result is called the Signed Dynamic Application
Data.

Part IV - Security Aspects

IV-19

Field Name

Signed Data
Format
Hash Algorithm
Indicator
ICC Dynamic
Data Length
ICC Dynamic
Data
Pad Pattern

Terminal
Dynamic Data

Length

LDD

NIC –
LDD – 25
var.

Description

Hex. value ‘05’

Format
b

Identifies the hash algorithm used to
produce the Hash Result1
Identifies the length LDD of the ICC
dynamic data in bytes
Dynamic data generated by and/or
stored in the ICC
(NIC – LDD – 25) padding bytes of value
‘BB’15
Concatenation of the data elements
specified by the DDOL

b

b

-

b

-

Table IV-11 - Dynamic Application Data to be Signed
(i.e., input to the hash algorithm)

The length LDD of the ICC Dynamic Data satisfies 0 £  LDD £  NIC -  25.

In addition to those specified in Table IV-8, the data objects necessary for dynamic
data authentication are specified in Table IV-12.

Tag
‘9F4B’
‘9F49’

Length
NIC
var.

Value
Signed Dynamic Application Data
DDOL

Format
b

Table IV-12 - Additional Data Objects Required for Dynamic Signature Generation
and Verification

### 2.6  Dynamic Signature Verification

1.  If the Signed Dynamic Application Data has a length different from the length of

the ICC Public Key Modulus, dynamic data authentication has failed.

2.  To obtain the recovered data specified in Table IV-13, apply the recovery function
specified in Annex E2.1 on the Signed Dynamic Application Data using the ICC
Public Key in conjunction the corresponding algorithm.  If the Recovered Data
Trailer is not equal to ‘BC’, dynamic data authentication has failed.

15 As can be seen in Annex E2.1, N I -  22 bytes of the data signed is recovered from the signature.  Since
the length of the first three data elements in  Table IV-11 is three bytes, there are NI -  22 -  3 = NI -  25
bytes remaining for the data to be stored in the signature.

IV-20

Part IV - Security Aspects

Field Name
Recovered Data
Header
Signed Data
Format
Hash Algorithm
Indicator

ICC Dynamic
Data Length
ICC Dynamic
Data
Pad Pattern

Hash Result

Recovered Data
Trailer

Length

LDD

NIC –
LDD – 25

Description

Hex. value ‘6A’

Hex. value ‘05’

Identifies the hash algorithm used to
produce the Hash Result in the digital
signature scheme10
Identifies the length of the ICC
dynamic data in bytes
Dynamic data generated by and/or
stored in the ICC
(NIC – LDD – 25) padding bytes of value
‘BB’15
Hash of the Dynamic Application Data
and its related information
Hex. value ‘BC’

Format
b

b

b

b

-

b

b

b

Table IV-13 - Format of the Data Recovered from the Signed Dynamic Application
Data

3.  Check the Recovered Data Header. If it is not ‘6A’, dynamic data authentication

has failed.

4.  Check the Signed Data Format.  If it is not ‘05’, dynamic data authentication has

failed.

5.  Concatenate from left to right the second to the sixth data elements in Table IV-

13 (that is, Signed Data Format through Pad Pattern), followed by the data
elements specified by the DDOL.

6.  Apply the indicated hash algorithm (derived from the Hash Algorithm Indicator)
to the result of the concatenation of the previous step to produce the hash result.

7.  Compare the calculated hash result from the previous step with the recovered

Hash Result.  If they are not the same, dynamic data authentication has failed.

If all the above steps were executed successfully, dynamic data authentication was
successful.

Part IV - Security Aspects

IV-21

3.  Secure Messaging

The objectives of secure messaging are to ensure data confidentiality, data integrity
and authentication of the sender.  Data integrity and issuer authentication are
achieved using a MAC.  Data confidentiality is achieved using encipherment of the
data field.

### 3.1  Secure Messaging Format

Secure messaging shall be according to one of the following two formats.

•  Format 1:  Secure messaging format according to ISO 7816-4, section 5.6, where
the data field of the affected command uses BER-TLV encoding and encoding
rules of ASN.1/ISO 8825 apply strictly.  This is explicitly specified in the lowest
significant nibble of the class byte of the command, which is set to ‘C’.  This also
implies that the command header is always integrated in MAC calculation.

•  Format 2:  Secure messaging format where the data field of the affected

command does not use BER-TLV encoding for secure messaging, but may use it
for other purposes.  In this case, the data objects contained in the data field and
corresponding lengths of these data objects shall be known by the sender of a
command using secure messaging and known by the currently selected
application. In compliance with ISO 7816-4,  secure messaging according to
Format 2 is explicitly specified in the lowest significant nibble of the class byte of
the command, which is set to ‘4’.

### 3.2  Secure Messaging for Integrity and Authentication

#### 3.2.1  Command Data Field

##### 3.2.1.1  Format 1

The data field of the command is composed of the following TLV data objects as
shown in Figure IV-3.

•  The command data to be signed, if present.

If the command data field is BER-TLV encoded, it shall either not belong to the
context-specific class (the tag shall not lie in the range ‘80’ to ‘BF’) or shall have
an odd tag (note that this may be a constructed data object).

If the command data field is not BER-TLV encoded, it shall be encapsulated with
the template ‘81’.

•  The second data object is the MAC.  Its tag is ‘8E’, and its length shall be in the

range of four to eight bytes.

IV-22

Part IV - Security Aspects

Tag 1 Length 1

T

L

Value 1
Value
(L bytes)

Tag 2 Length 2
‘04’-‘08’
‘8E’

Value 2
MAC (4-8 bytes)

Figure IV-3 - Format 1 Command Data Field for Secure Messaging for Integrity and
Authentication

##### 3.2.1.2  Format 2

The data elements (including the MAC) contained in the data field and the
corresponding lengths shall be known by the sender of a command using secure
messaging and known by the currently selected application.  The MAC is not BER-
TLV coded and shall always be the last data element in the data field and its length
shall be in the range of 4 to 8 bytes (see Figure IV-4).

Value 1
Command data (if present)

Value 2
MAC  (4-8 bytes)

Figure IV-4 - Format 2 Command Data Field for Secure Messaging for Integrity and
Authentication

#### 3.2.2  MAC Session Key Derivation

The first step of the MAC generation for secure messaging for integrity consists of
deriving a unique MAC Session Key from the ICC’s unique MAC Master Key as
described in Annex E1.3.

#### 3.2.3  MAC Computation

The MAC is computed by applying the mechanism described in Annex E1.2 with the
MAC Session Key derived as described in section IV-3.2.2  to the message to be
protected.

If secure messaging is according to Format 1, the message to be protected shall be
constructed from the header of the command APDU (CLA INS P1 P2) and the
command data (if present) according to the rules specified in ISO 7816-4, Section
5.6.

If secure messaging is according to Format 2, the message to be protected shall be
constructed according to the payment scheme proprietary specifications.  It shall
however always contain the header of the command APDU and the command data
(if present).

In all cases, if the MAC used for secure messaging has been specified as having a
length less than 8 bytes, the MAC is obtained by taking the leftmost (most
significant) bytes from the 8-byte result of the calculation described above.

Part IV - Security Aspects

IV-23

### 3.3  Secure Messaging for Confidentiality

#### 3.3.1  Command Data Field

##### 3.3.1.1  Format 1

The format of an enciphered data object in a command data field is shown in Figure
IV-5.

Tag
T

Length
L

Value
Cryptogram (enciphered data)

Figure IV-5 - Format 1 Enciphered Data Object in a Command Data Field

Depending on the plaintext data to be enciphered, ISO 7816-4 specifies the tag to be
allocated to the resulting cryptogram.  An odd tag shall be used if the object is to be
integrated in the computation of a MAC; an even tag shall be used otherwise.

##### 3.3.1.2  Format 2

Data encipherment is applied to the full plaintext command data field with the
exception of a MAC, if present, and concatenated on the left with the length in bytes
of the plaintext data enciphered (see Figure IV-6).

Length
Length of the plaintext data

Value1

Value2

Cryptogram (enciphered data) MAC (if present)

Figure IV-6 - Format 2 Command Data Field for Secure Messaging for
Confidentiality

#### 3.3.2  Encipherment Session Key Derivation

The first step of the encipherment/decipherment for secure messaging for
confidentiality consists of deriving a unique Encipherment Session Key from the
ICC’s unique Encipherment Master Key as described in Annex E1.3.

#### 3.3.3  Encipherment/Decipherment

Encipherment/decipherment of the plain/enciphered command data field takes place
according to the mechanism described in Annex E1.1 with the Encipherment
Session Key derived as described in the section IV-3.3.2.

IV-24

Part IV - Security Aspects

Annexes

Annex A - Examples of Exchanges Using T=0

A-1

Annex A - Examples of Exchanges Using T=0

The following examples illustrate exchanges of data and procedure bytes between
the TTL and ICC.

Note the following:

•  The use of procedure bytes ‘60’ and  INS  is not illustrated.

•  [Data(x)] means x bytes of data.

•  D(n) is the length of data that the ICC wishes to transfer to the TTL during the

next (nth) transfer of data during processing of the current command.

•  Case 2 and 4 commands have Le = ‘00’ requesting 256 bytes of data from the ICC.

The examples in sections A1 to A4 illustrate typical exchanges using case 1 to 4
commands.  The examples in sections A5 and A6 illustrate the more extensive use of
procedure byte ‘61xx’ when used with case 2 and 4 commands.  The example in
section A7 illustrates a warning condition with a case 4 command.

A1.  Case 1 Command

A C-APDU of {CLA INS P1 P2} is passed from the TAL to the TTL.

TTL

ICC

[CLA INS P1 P2 00] 

 90 00

A R-APDU of {90 00} is returned from the TTL to the TAL

A2.  Case 2 Command

A C-APDU of {CLA INS P1 P2 00} (Le = ‘00’) is passed from the TAL to the TTL.

Le = Licc

TTL

ICC

[CLA INS P1 P2 00] 

 INS [Data(Licc)] 90 00

A R-APDU of {[Data(Licc)] 90 00} is returned from the TTL to the TAL.  It is
recommended that the TTL checks that the length of data (Licc) actually received
from the ICC is equal to 256 bytes.



A-2

Annex A - Examples of Exchanges Using T=0

Le > Licc

TTL

ICC

[CLA INS P1 P2 00] 

[CLA INS P1 P2 Licc] 

 6C Licc

 INS [Data(Licc)] 90 00

A R-APDU of {[Data(Licc)] 90 00} is returned from the TTL to the TAL.  It is
recommended that the TTL checks that the length of data actually received from the
ICC is equal to the length (Licc) indicated by the ICC in the ‘6CLicc’ response.

A3.  Case 3 Command

A C-APDU of {CLA INS P1 P2 Lc [Data(Lc)]} is passed from the TAL to the TTL.

TTL

ICC

[CLA INS P1 P2 Lc] 

[Data(Lc)] 

 INS

 90 00

A R-APDU of {90 00} is returned from the TTL to the TAL.

A4.  Case 4 Command

A C-APDU of {CLA INS P1 P2 Lc [Data Lc] 00} (Le = ‘00’) is passed from the TAL to
the TTL.

Le ‡  Licc

TTL

ICC

[CLA INS P1 P2 Lc] 

[Data(Lc)] 

[00 C0 00 00 Licc] 

 [INS]

 61 Licc

 C0 [Data(Licc)] 90 00

A R-APDU of {[Data(Licc)] 90 00} is returned from the TTL to the TAL.  Note that
the length of data indicated in ‘xx’ in the ‘61xx’ response is assumed to be the actual
length (Licc) of the data available in the ICC in response to this command.









Annex A - Examples of Exchanges Using T=0

A-3

A5.  Case 2 Commands Using the ‘61’ and ‘6C’

Procedure Bytes

A C-APDU of {CLA INS P1 P2 00} (Le = ‘00’) is passed from the TAL to the TTL.

Le = Licc

TTL

ICC

[CLA INS P1 P2 00] 

[00 C0 00 00 D1] 

Repeat as required

[00 C0 00 00 Dn] 

 61 D1

 C0 [Data(D1)] 61 D2

Repeat as required

 C0 [Data(Dn)] 90 00

A R-APDU of {[Data(D1+D2+...+Dn)] 90 00} is returned from the TTL to the TAL.
Note that (D1+D2+...+Dn) should equal Licc.  It is recommended that the TTL
checks that the length of data (D1+D2+...+Dn) actually received from the ICC is
equal to 256 bytes.

Le > Licc

TTL

ICC

[CLA INS P1 P2 00] 

[CLA INS P1 P2 Licc] 

[00 C0 00 00 D1] 

[00 C0 00 00 D2] 

Repeat as required

[00 C0 00 00 Dn] 

 6C Licc

 61 D1

 C0 [Data(D1)] 61 D2

 C0 [Data(D2)] 61 D3

Repeat as required

 C0 [Data(Dn)] 90 00

A R-APDU of {[Data(D1+D2+...+Dn)] 90 00} is returned from the TTL to the TAL.
Note that (D1+D2+...+Dn) should equal Licc.  It is recommended that the TTL
checks that the length of data (D1+D2+...+Dn) actually received from the ICC is
equal to the length (Licc) indicated by the ICC in the ‘6CLicc’ response.









A-4

Annex A - Examples of Exchanges Using T=0

A6.  Case 4 Command Using the ‘61’ Procedure Byte

A C-APDU of {CLA INS P1 P2 Lc [Data Lc] 00} (Le = ‘00’) is passed from the TAL to
the TTL.

Le ‡  Licc

TTL

ICC

[CLA INS P1 P2 Lc] 

[Data(Lc)] 

[00 C0 00 00 D1] 

[00 C0 00 00 D2] 

Repeat as required

[00 C0 00 00 Dn] 

 [INS]

 61 D1

 C0 [Data(D1)] 61 D2

 C0 [Data(D2)] 61 D3

Repeat as required

 C0 [Data(Dn)] 90 00

A R-APDU of {[Data(D1+D2+...+Dn)] 90 00} is returned from the TTL to the TAL.
Note that (D1+D2+...+Dn) should equal Licc, but that the TTL is unable to check
the length of data received since the actual length of data in the ICC (Licc) has
never been indicated to it.

A7. Case 4 Command  with Warning Condition

A C-APDU of {CLA INS P1 P2 Lc [Data Lc] 00} (Le = ‘00’) is passed from the TAL to
the TTL.

Le ‡  Licc

TTL

ICC

[CLA INS P1 P2 Lc] 

[Data(Lc)] 

[00 C0 00 00 Licc] 

 [INS]

 61 Licc

 C0 [Data(Licc)] 62 xx (or 63

xx)

A R-APDU of {[Data(Licc)] 62 xx (or 63 xx)} is returned from the TTL to the TAL
containing any data returned together with the warning status words.  Note that










Annex A - Examples of Exchanges Using T=0

A-5

the ICC may return status words indicating an error or warning condition earlier on
in the processing of the command (for example after [Data(Lc)] was received from
the TTL).  The TTL shall discontinue processing of the command on receipt of any
status words from the ICC (whether normal, warning, or error), and return any
data received together with the status to the TAL in the R-APDU.

A-6

Annex A - Examples of Exchanges Using T=0

Annex B - Data Elements Table

B-1

Annex B - Data Elements Table

Table B-1 defines those data elements that may be used for financial transaction interchange and their mapping onto data
objects and files.

Source
Terminal

Format
n 6-11

Template
-

Tag
‘9F01’

Length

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
Amount, Other
(Binary)
Amount, Other
(Numeric)
Amount,
Reference
Currency
Application
Cryptogram
Application
Currency Code
Application
Currency
Exponent
Application
Discretionary
Data

Description

Uniquely identifies the acquirer within each payment
system
Indicates the data input and output capabilities of the
terminal

Authorised amount of the transaction (excluding
adjustments)

Authorised amount of the transaction (excluding
adjustments)

Secondary amount associated with the transaction
representing a cashback amount
Secondary amount associated with the transaction
representing a cashback amount
Authorised amount expressed in the reference currency

Cryptogram returned by the ICC in response of the
GENERATE AC command
Indicates the currency in which the account is managed
according to ISO 4217
Indicates the implied position of the decimal point from the
right of the account represented according to ISO 4217

Issuer or payment system specified data relating to the
application

Terminal

Terminal

b

b

Terminal

n 12

Terminal

b

Terminal

n 12

b

b

n 3

n 1

Terminal

ICC

ICC

ICC

ICC

-

-

-

-

-

-

‘9F40’

‘81’

‘9F02’

‘9F04’

‘9F03’

‘9F3A’

‘79’ or ‘80’

‘9F26’

‘70’ or ‘79’

‘9F42’

‘70’ or ‘79’

‘9F44’

b

‘70’ or ‘79’

‘9F05’

1-32

B-2

Annex B - Data Elements Table

Name
Application
Effective Date
Application
Expiration Date
Application File
Locator (AFL)
Application
Identifier (AID)
Application
Identifier (AID)
Application
Interchange
Profile
Application
Label
Application
Preferred Name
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

Date from which the application may be used

Description

Date after which application expires

Indicates the location (SFI, range of records) of the AEFs
related to a given application
Identifies the application as described in ISO/IEC 7816-5

Source
ICC

ICC

ICC

ICC

Identifies the application as described in ISO/IEC 7816-5

Terminal

Indicates the capabilities of the card to support specific
functions in the application

Mnemonic associated with the AID according to ISO/IEC
7816-5
Preferred mnemonic associated with the AID

Valid cardholder account number

Identifies and differentiates cards with the same PAN

ICC

ICC

ICC

ICC

ICC

Format
n 6
YYMMDD
n 6
YYMMDD
var.

b

b

b

an 1-16

an 1-16

cn
var. up to

n 2

Template
‘70’ or ‘79’

Tag
‘5F25’

Length

‘70’ or ‘79’

‘5F24’

‘79’ or ‘80’

‘94’

var. up
to 252
5-16

‘4F’

‘9F06’

5-16

‘61’

-

‘79’ or ‘80’

‘82’

‘61’

‘61’

‘50’

1-16

‘9F12’

1-16

‘70’ or ‘79’

‘5A’

var. up
to 10

‘70’ or ‘79’

‘5F34’

Indicates the priority of a given application or group of
applications in a directory

ICC

b

‘61’ or ‘A5’

‘87’

1-4 currency codes used between the terminal and the ICC
when the Transaction Currency Code is different from the
Application Currency Code; each code is 3 digits according
to ISO 4217

ICC

n 3

‘70’ or ‘79’

‘9F3B’

2-8

Annex B - Data Elements Table

B-3

Name
Application
Reference
Currency
Exponent
Application
Template
Application
Transaction
Counter (ATC)
Application
Usage Control
Application
Version Number
Application
Version Number
Authorisation
Code
Authorisation
Response Code
Card Risk
Management
Data Object List
1 (CDOL1)
Card Risk
Management
Data Object List
2 (CDOL2)
Cardholder
Name
Cardholder
Name Extended

Description
Indicates the implied position of the decimal point from the
right of the amount, for each of the 1-4 reference currencies
represented according to ISO 4217

Contains one or more data objects relevant to an
application directory entry according to ISO/IEC 7816-5
Counter maintained by the application in the ICC
(incrementing the ATC is managed by the ICC)

Indicates issuer's specified restrictions on the geographic
usage and services allowed for the application
Version number assigned by the payment system for the
application
Version number assigned by the payment system for the
application
Value generated by the issuer for an approved transaction

Code that defines the disposition of a message

List of data objects (tag and length) to be passed to the ICC
in the first GENERATE AC command

Source
ICC

Format
n 1

Template
‘70 or 79’

Tag
‘9F43’

Length
1-4

ICC

ICC

ICC

ICC

Terminal

Issuer

Issuer/
Terminal
ICC

b

b

b

b

b

an 6

an 2

‘70’ or ‘79’

‘61’

‘79’ or ‘80’

‘9F36’

var. up
to 252

‘70’ or ‘79’

‘9F07’

‘70’ or ‘79’

‘9F08’

-

-

-

‘9F09’

‘89’

‘8A’

an

‘70’ or ‘79’

‘8C’

List of data objects (tag and length) to be passed to the ICC
in the second GENERATE AC command

ICC

an

‘70’ or ‘79’

‘8D’

Indicates cardholder name according to ISO 7813

Indicates the whole cardholder name when greater than 26
characters using the same coding convention as in ISO

ICC

ICC

ans 2-26

‘70’ or ‘79’

‘5F20’

2-26

ans 27-45

‘70’ or ‘79’

‘9F0B’

27-45

var. up
to 252

var. up
to 252

B-4

Annex B - Data Elements Table

Name
Cardholder
Verification
Method (CVM)
List
Cardholder
Verification
Method (CVM)
Results
Certification
Authority Public
Key Index
Certification
Authority Public
Key Index
Command
Template
Command to
Perform

Cryptogram
Information
Data
Data
Authentication
Code
Dedicated File
(DF) Name
Directory
Definition File
(DDF) Name
Directory
Discretionary
Template

Description

Identifies a method of verification of the cardholder
supported by the application

Source
ICC

Format
b

Template
‘70’ or ‘79’

Tag
‘8E’

Length
var. up
to 252

Indicates the results of the last CVM performed

Terminal

Identifies the certification authority's public key in
conjunction with the RID

Identifies the certification authority's public key in
conjunction with the RID

ICC

Terminal

Identifies the data field of a command message

Terminal

Series of bytes to be delivered by the terminal to the ICC as
a command APDU for the purpose of selecting either a
DDF or an ADF.
Indicates the type of cryptogram and the actions to be
performed by the terminal

Issuer assigned code to be captured by the terminal

Identifies the name of the DF as described in ISO/IEC
7816-4
Identifies the name of a DF associated with a directory

ICC

ICC

ICC

ICC

ICC

b

b

b

b

b

b

b

b

b

-

‘9F34’

‘70’ or ‘79’

‘8F’

-

‘9F22’

‘61’

‘83’

‘52’

var.

var. up
to 239

‘79’ or ‘80’

‘9F27’

‘9F45’

‘6F’

‘61’

‘84’

5-16

‘9D’

5-16

Issuer discretionary part of the directory according to
ISO/IEC 7816-5

ICC

var.

‘61’

‘73’

var. up
to 252

Annex B - Data Elements Table

Description
List of data objects (tag and length) to be passed to the ICC
in the INTERNAL AUTHENTICATE command

Source
ICC

Format
an

Template
‘70’ or ‘79’

Tag
‘9F49’

Issuer discretionary part of the FCI

ICC

var.

‘A5’

‘BF0C’

B-5

Length
up to

var. up
to 222

Identifies the data object proprietary to this specification in
the FCI template according to ISO/IEC 7816-4

ICC

var.

‘6F’

‘A5’

var.

Identifies the FCI template according to ISO/IEC 7816-4

ICC

var.

-

‘6F’

var. up
to 252

ICC Public Key certified by the issuer

ICC Public Key Exponent used for the verification of the
Signed Dynamic Application Data

Remaining digits of the ICC Public Key Modulus

ICC

ICC

ICC

b

b

b

‘70’ or ‘79’

‘9F46’

NI

‘70’ or ‘79’

‘9F47’

1 to
NIC/4

‘70’ or ‘79’

‘9F48’ NIC -  NI

+ 42

Unique and permanent serial number assigned to the IFD
by the manufacturer

Terminal

an 8

-

‘9F1E’

Name

Dynamic Data
Authentication
Data Object List
(DDOL)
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
Integrated
Circuit Card
(ICC) Public Key
Certificate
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

B-6

Annex B - Data Elements Table

Name

Issuer Action
Code - Default

Issuer Action
Code - Denial
Issuer Action
Code - Online
Issuer
Application Data
Issuer
Authentication
Data
Issuer Code
Table Index
Issuer Country
Code
Issuer Public
Key Certificate
Issuer Public
Key Exponent
Issuer Public
Key Remainder

Issuer Script
Command
Issuer Script
Identifier
Issuer Script
Template 1
Issuer Script
Template 2

Description
Specifies the issuer’s conditions that cause a transaction to
be rejected if it might have been approved online, but the
terminal is unable to process the transaction online
Specifies the issuer's conditions that cause the denial of a
transaction without attempt to go online
Specifies the issuer's conditions that cause a transaction to
be transmitted online
Contains proprietary application data for transmission to
the issuer in an online transaction
Data sent to the ICC for online issuer authentication

Indicates the code table according to ISO 8859 for
displaying the Application Preferred Name
Indicates the country of the issuer according to ISO 3166

Issuer public key certified by a certification authority

Issuer public key exponent used for the verification of the
Signed Static Application Data
Remaining digits of the Issuer Public Key Modulus

Contains a command for transmission to the ICC

Identification of the Issuer Script

Contains proprietary issuer data for transmission to the
ICC before the second GENERATE AC command
Contains proprietary issuer data for transmission to the
ICC after the second GENERATE AC command

Source
ICC

Format
b

Template
‘70’ or ‘79’

Tag
‘9F0D’

Length

ICC

ICC

ICC

Issuer

ICC

ICC

ICC

ICC

ICC

Issuer

Issuer

Issuer

Issuer

b

b

b

b

n 2

n 3

b

b

b

b

b

b

b

‘70’ or ‘79’

‘9F0E’

‘70’ or ‘79’

‘9F0F’

‘79’ or ‘80’

‘BF10’

-

‘91’

var. up
to 32
8-16

‘A5’

‘9F11’

‘70’ or ‘79’

‘5F28’

‘70’ or ‘79’

‘90’

NCA

‘70’ or ‘79’

‘9F32’

‘70’ or ‘79’

‘92’

‘71’ or ‘72’

‘86’

‘71’ or ‘72’

‘9F18’

-

-

‘71’

‘72’

1 to
NI/4
NI -
NCA +

var. up
to 261

var.

var.

Annex B - Data Elements Table

B-7

Name

Language
Preference

Last Online
Application
Transaction
Counter (ATC)
Register
Lower
Consecutive
Offline Limit
Merchant
Category Code

Merchant
Identifier
Personal
Identification
Number (PIN)
Try Counter
Point-of-Service
(POS) Entry
Mode
Processing
Options Data
Object List
(PDOL)
Response
Message
Template
Format 1

Description

1-4 languages stored in order of preference, each
represented by 2 alphabetical characters according to ISO

ATC value of the last transaction that went online

Issuer-specified preference for the maximum number of
consecutive offline transactions for this ICC application
allowed in a terminal with online capability
Classifies the type of business being done by the merchant,
represented according to ISO 8583:1993 for Card Acceptor
Business Code
When concatenated with the Acquirer Identifier, uniquely
identifies a given merchant
Number of PIN tries remaining

Indicates the method by which the PAN was entered,
according to the first two digits of the ISO 8583:1987 POS
Entry Mode
Contains a list of terminal resident data objects (tags and
lengths) needed by the ICC in processing the GET
PROCESSING OPTIONS command

Source
ICC

Format
an 2

Template
‘A5’

Tag
‘5F2D’

Length
2-8

ICC

ICC

b

b

Terminal

n 4

Terminal

ans 15

ICC

b

Terminal

n 2

-

‘9F13’

‘70’ or ‘79’

‘9F14’

-

-

-

-

‘9F15’

‘9F16’

‘9F17’

‘9F39’

ICC

b

‘A5’

‘9F38’

var.

Contains the data objects (without tags and lengths)
returned by the ICC in response to a command

ICC

var.

‘80’

var.

B-8

Annex B - Data Elements Table

Name

Response
Message
Template
Format 2
Service Code
Short File
Identifier (SFI)
Signed Dynamic
Application Data
Signed Static
Application Data
Static Data
Authentication
Tag List
Terminal
Capabilities
Terminal
Country Code
Terminal Floor
Limit
Terminal
Identification
Terminal Risk
Management
Data
Terminal Type

Terminal
Verification
Results
Track 1
Discretionary
Data

Description
Contains the data objects (with tags and lengths) returned
by the ICC in response to a command

Source
ICC

Format
var.

Template

Tag
‘79’

Length
var.

n 3
b

‘70’ or ‘79’
‘A5’

‘5F30’
‘88’

Service code as defined on tracks 1 and 2
Identifies the SFI to be used in the commands related to a
given AEF
Digital signature on critical application parameters for
dynamic data authentication
Digital signature on critical application parameters for
static data authentication
List of tags of primitive data objects defined in this
specification whose value fields are to be included in the
Signed Static or Dynamic Application Data
Indicates the card data input, CVM, and security
capabilities of the terminal
Indicates the country of the terminal, represented
according to ISO 3166
Indicates the floor limit in the terminal in conjunction with
the AID
Designates the unique location of a terminal at a merchant

Application-specific value used by the card for risk
management purposes

ICC
ICC

ICC

ICC

ICC

Terminal

Terminal

Terminal

b

b

--

b

n 3

b

Terminal

an 8

Terminal

b

Indicates the environment of the terminal, its
communications capability, and its operational control
Status of the different functions as seen from the terminal

Terminal

Terminal

n 2

b

-

‘9F4B’

NIC

‘70’ or ‘79’

‘93’

NI

‘70’ or ‘79’

‘9F4A’

var.

-

-

-

-

-

-

‘9F33’

‘9F1A’

‘9F1B’

‘9F1C’

‘9F1D’

1-8

‘9F35’

‘95’

Discretionary part of track 1 according to ISO/IEC 7813

ICC

ans

‘70’ or ‘79’

‘9F1F’

var.

Annex B - Data Elements Table

B-9

Name

Track 2
Discretionary
Data
Track 2
Equivalent Data

Transaction
Certificate Data
Object List
(TDOL)
Transaction
Certificate (TC)
Hash Value
Transaction
Currency Code
Transaction
Currency
Exponent
Transaction
Date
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
Exponent

Discretionary part of track 2 according to ISO/IEC 7813

Description

Source
ICC

Format
cn

Template
‘70’ or ‘79’

Tag
‘9F20’

Length
var.

Contains the data elements of the track 2 according to
ISO/IEC 7813, excluding start sentinel, end sentinel, and
LRC
List of data objects (tag and length) to be used by the
terminal in generating the TC Hash Value

ICC

var. up to
cn 37

‘70’ or ‘79’

‘57’

ICC

var.

‘70’ or ‘79’

‘97’

var. up
to 19

var. up
to 252

Result of a hash function specified in Annex F3 of this
specification

Terminal

b

Indicates the currency code of the transaction according to
ISO 4217
Indicates the implied position of the decimal point from the
right of the transaction amount represented according to
ISO 4217
Local date that the transaction was authorised

Data entered by the cardholder for the purpose of the PIN
verification

Terminal

Terminal

n 3

n 1

Terminal

Terminal

n 6
YYMMDD
cn

Code defining the common currency used by the terminal
in case the Transaction Currency Code is different from the
Application Currency Code
Indicates the implied position of the decimal point from the
right of the transaction amount, with the Transaction
Reference Currency Code represented according to ISO

Terminal

n 3

Terminal

n 1

-

-

-

-

-

-

-

‘98’

‘5F2A’

‘5F36’

‘9A’

‘99’

‘9F3C’

‘9F3D’

2-6

B-10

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
Unpredictable
Number
Upper
Consecutive
Offline Limit

Annex B - Data Elements Table

Description
Counter maintained by the terminal that is incremented by
one for each transaction

Source
Terminal

Format
n 4-8

Template
-

Tag
‘9F41’

Length
2-4

Indicates the functions performed in a transaction

Terminal

b

Local time that the transaction was authorised

Indicates the type of financial transaction, represented by
the first two digits of ISO 8583:1987 Processing Code
Value to provide variability and uniqueness to the
generation of a cryptogram
Issuer-specified preference for the maximum number of
consecutive offline transactions for this ICC application
allowed in a terminal without online capability

Terminal

Terminal

Terminal

ICC

n 6
HHMMSS
n 2

b

b

Table B-1 - Data Elements Dictionary

-

-

-

-

‘9B’

‘9F21’

‘9C’

‘9F37’

‘70’ or ‘79’

‘9F23’

When the length defined for the data object is greater than the length of the actual data, the following rules apply:

•  A data element in format n is right justified and padded with leading hexadecimal zeroes

•  A data element in format cn is left justified and padded with trailing hexadecimal ‘F’s

•  A data element in format an is left justified and padded with trailing hexadecimal zeroes

•  A data element in format ans is left justified and padded with trailing hexadecimal zeroes

When data is moved from one entity to another (for example, card to terminal), it shall always be passed in order from high
order to low order, regardless of how it is internally stored.  The same rule applies when concatenating data.

Note:  Data that can occur in template ‘70’ or ‘79’ can never occur in both.

Annex B - Data Elements Table

B-11

The tags allocated to the data elements are according to Table B-2:

Name

Application Identifier (AID)
Application Label
Command to Perform
Track 2 Equivalent Data
Application Primary Account Number (PAN)
Cardholder Name
Application Expiration Date
Application Effective Date
Issuer Country Code
Transaction Currency Code
Language Preference
Service Code
Application Primary Account Number (PAN) Sequence
Number
Transaction Currency Exponent
Application Template
File Control Information (FCI) Template
Application Elementary File (AEF) Data Template
Issuer Script Template 1
Issuer Script Template 2
Directory Discretionary Template
Response Message Template Format 2
Response Message Template Format 1
Amount, Authorised (Binary)
Application Interchange Profile
Command Template
Dedicated File (DF) Name
Issuer Script Command
Application Priority Indicator
Short File Identifier (SFI)
Authorisation Code
Authorisation Response Code
Card Risk Management Data Object List 1 (CDOL1)
Card Risk Management Data Object List 2 (CDOL2)
Cardholder Verification Method (CVM) List
Certification Authority Public Key Index
Issuer Public Key Certificate
Issuer Authentication Data
Issuer Public Key Remainder
Signed Static Application Data
Application File Locator (AFL)
Terminal Verification Results
Transaction Certificate Data Object List (TDOL)
Transaction Certificate (TC) Hash Value
Transaction Personal Identification Number (PIN) Data
Transaction Date

Template
‘61’
‘61’
‘61’
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’

‘A5’
‘70’ or ‘79’
‘70’ or ‘79’

‘70’ or ‘79’

‘61’

‘79’ or ‘80’

‘6F’
‘71’ or ‘72’
‘61’ or ‘A5’
‘A5’

‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’

‘70’ or ‘79’
‘70’ or ‘79’
‘79’ or ‘80’

‘70’ or ‘79’

Tag
‘4F’
‘50’
‘52’
‘57’
‘5A’
‘5F20’
‘5F24’
‘5F25’
‘5F28’
‘5F2A’
‘5F2D’
‘5F30’
‘5F34’

‘5F36’
‘61’
‘6F’
‘70’
‘71’
‘72’
‘73’
‘79’
‘80’
‘81’
‘82’
‘83’
‘84’
‘86’
‘87’
‘88’
‘89’
‘8A’
‘8C’
‘8D’
‘8E’
‘8F’
‘90’
‘91’
‘92’
‘93’
‘94’
‘95’
‘97’
‘98’
‘99’
‘9A’

-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
B-12

Annex B - Data Elements Table

Name
Transaction Status Information
Transaction Type
Directory Definition File (DDF) Name
Acquirer Identifier
Amount, Authorised (Numeric)
Amount, Other (Numeric)
Amount, Other (Binary)
Application Discretionary Data
Application Identifier (AID)
Application Usage Control
Application Version Number
Application Version Number
Cardholder Name -Extended
Issuer Action Code - Default
Issuer Action Code - Denial
Issuer Action Code - Online
Issuer Code Table Index
Application Preferred Name
Last Online Application Transaction Counter (ATC)
Register
Lower Consecutive Offline Limit
Merchant Category Code
Merchant Identifier
Personal Identification Number (PIN) Try Counter
Issuer Script Identifier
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
Issuer Public Key Exponent
Terminal Capabilities
Cardholder Verification Method (CVM) Results
Terminal Type
Application Transaction Counter (ATC)
Unpredictable Number
Processing Options Data Object List (PDOL)
Point-of-Service (POS) Entry Mode
Amount, Reference Currency
Application Reference Currency
Transaction Reference Currency

Template

‘61’

‘70’ or ‘79’

‘70’ or ‘79’
‘70’ or ‘79’

‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
‘A5’
‘61’

‘70’ or ‘79’

‘71’ or ‘72’

‘70’ or ‘79’
‘70’ or ‘79’

‘70’ or ‘79’
‘79’ or ‘80’
‘79’ or ‘80’
‘70’ or ‘79’

‘79’ or ‘80’

‘A5’

‘70’ or ‘79’

Tag
‘9B’
‘9C’
‘9D’
‘9F01’
‘9F02’
‘9F03’
‘9F04’
‘9F05’
‘9F06’
‘9F07’
‘9F08’
‘9F09’
‘9F0B’
‘9F0D’
‘9F0E’
‘9F0F’
‘9F11’
‘9F12’
‘9F13’

‘9F14’
‘9F15’
‘9F16’
‘9F17’
‘9F18’
‘9F1A’
‘9F1B’
‘9F1C’
‘9F1D’
‘9F1E’
‘9F1F’
‘9F20’
‘9F21’
‘9F22’
‘9F23’
‘9F26’
‘9F27’
‘9F32’
‘9F33’
‘9F34’
‘9F35’
‘9F36’
‘9F37’
‘9F38’
‘9F39’
‘9F3A’
‘9F3B’
‘9F3C’

-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-
-

Annex B - Data Elements Table

B-13

Name

Template

Transaction Reference Currency Exponent
Additional Terminal Capabilities
Transaction Sequence Counter
Application Currency Code
Application Reference Currency Exponent
Application Currency Exponent
Data Authentication Code
ICC Public Key Certificate
ICC Public Key Exponent
ICC Public Key Remainder
Dynamic Data Object List (DDOL)
Static Data Authentication Tag List
Signed Dynamic Application Data
File Control Information (FCI) Proprietary Template
File Control Information (FCI) Issuer Discretionary Data
Issuer Application Data

‘70’ or ‘79’
‘70’ or ‘79’
-
-
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
‘70’ or ‘79’
-
-
‘6F’
‘A5’
‘79’ or ‘80’

Tag
‘9F3D’
‘9F40’
‘9F41’
‘9F42’
‘9F43’
‘9F44’
‘9F45’
‘9F46’
‘9F47’
‘9F48’
‘9F49’
‘9F4A’
‘9F4B’
‘A5’
‘BF0C’
‘BF10’

Table B-2 - Data Elements Tags

-
-
-
B-14

Annex B - Data Elements Table

June 30, 1995

Annex C - Data Objects

C-1

Annex C - Data Objects

C1.  Coding of BER-TLV Data Objects

As defined in ISO/IEC 8825, a BER-TLV data object consists of 2-3 consecutive
fields:

•  The tag field (T) consists of one or more consecutive bytes.  It codes a class, a

type, and a number (see Table C-1).  The tag field of the data objects described in
this specification is coded on one or two bytes.

•  The length field (L) consists of one or more consecutive bytes.  It codes the length

of the following field.  The length field of the data objects described in this
specification is coded on one, two, or three bytes.

•  The value field (V) codes the value of the data object.  If L = ‘00’, the value field is

not present.

A BER-TLV data object belongs to one of the following two categories:

•  A primitive data object where the value field contains a data element for

financial transaction interchange.

•  A constructed data object where the value field contains one or more primitive
data objects. The value field of a constructed data object is called a template.

The coding of BER-TLV data objects is defined for as follows.

C1.1  Coding of the Tag Field of BER-TLV Data Objects

The first byte of the tag field of a BER-TLV data object is according to Table C-1:

b8

b7

b6

b5

b4

b3

b2

b1

Meaning

Universal class
Application class
Context-specific class
Private class
Primitive data object
Constructed data object
See subsequent bytes
Tag number

0 Not used

Any other value > 0

Table C-1 - Tag Field Structure (First Byte) BER-TLV

According to ISO/IEC 8825, Table C-2 defines the coding rules of the subsequent
bytes of a BER-TLV tag when tag numbers > 31 are used.

C-2

Annex C - Data Objects

b8

b7

b6

b5

b4

b3

b2

b1

Meaning

Any value > 0

Another byte follows
Last tag byte
(Part of) tag number

Table C-2 - Tag Field Structure (Subsequent Bytes) BER-TLV

The coding of the tag field of a BER-TLV data object is according to the following
rules:

•  The following application class templates defined in ISO/IEC 7816 apply:  ‘61’

and ‘6F.’

•  The following range of application class templates is defined in Part II: ‘70’ to
‘7F’.  The meaning is then specific to the context of an application according to
this specification.

•  The application class data objects defined in ISO/IEC 7816 and described in Part

II are used according to  the ISO/IEC 7816 definition.

•  Context-specific class data objects are defined in the context of the template in

which they appear.

•  The coding of primitive context-specific class data objects in the ranges ‘80’ to ‘9E’

and ‘9F01’ to ‘9F4F’ is reserved for this specification.

•  The coding of primitive context-specific class data objects in the range ‘9F50’ to

‘9F7F’ is reserved for the payment systems.

•  The coding of primitive and constructed private class data objects is left to the

discretion of the issuer.

Note:  The coding of the context-specific class function objects encapsulated in the template ‘76’
overlaps the coding of context-specific class data objects defined in this specification.

C1.2  Coding of the Length Field of BER-TLV Data Objects

The coding of the length field is as follows.

When bit b8 of the most significant byte of the length field is set to 0, the length
field consists of only one byte.  Bits b7 to b1 code the number of bytes of the value
field.  The length field is within the range 1 to 127.

When bit b8 of the most significant byte of the length field is set to 1, the
subsequent bits b7 to b1 of the most significant byte code the number of subsequent
bytes in the length field.  The subsequent bytes code an integer  representing the
number of bytes in the value field.  For example, three bytes are necessary to
express up to 65,535 bytes in the value field.

June 30, 1995

Annex C - Data Objects

C-3

C1.3  Coding of the Value Field of Data Objects

A data element is the value field (V) of a primitive BER-TLV data object.  A data
element is the smallest data field that receives an identifier (a tag).

A primitive data object is structured according to Table C-3:

Tag (T)

Length (L)

Value (V)

Table C-3 - Primitive BER-TLV Data Object (Data Element)

A constructed BER-TLV data object consists of one or more BER-TLV primitive data
objects.  A record is the value field of a constructed SIMPLE-TLV data object.  A
constructed data object is structured according to Table C-4:

Tag
(T)

Length
(L)

Primitive BER-TLV
data object number 1

...

Primitive BER-TLV
data object number n

Table C-4 - Constructed Data Object

C-4

Annex C - Data Objects

Annex D - Examples of Directory Structures

D-1

Annex D - Examples of Directory Structures

D1.  Examples of Directory Structures

Examples shown in this annex are intended to illustrate some possible logical ICC
file structures.  Hierarchies of directory structures are shown, but there is no
implication as to the file hierarchies as defined by ISO.

Figure D-1 illustrates a single application card with only a single level directory.  In
this example, the MF (with file identification of ‘3F00’, as defined by ISO 7816-4)
acts as the only DDF in the card.  The MF shall be given the unique payment
systems name assigned to the first level DDF as defined in section III-1.2, and the
FCI of the MF shall contain the SFI data object.  Even though there is only a single
application, the directory is mandatory, and conforms to this specification.

‘DIR A’ in this example may or may not be the ISO DIR file, but it shall conform to
this specification, including the requirement that it has an SFI in the range 1 to 10.
The ISO DIR file has a file identifier of ‘2F00’, which may imply that the SFI is not
in the correct range.

MF

DIR  A

ADF

EF

EF

Figure D-1 -  Simplest Card Structure Single Application

Figure D-2 gives an example of a multi-application card with a single directory.  In
this example, the root file (MF) does not support an application complying with this
specification, and no restrictions are placed on the function of the MF.  According to
ISO 7816-4, a DIR file may be present, but is not used by the application selection
algorithm defined in Part III.  Also note that the directory does not have entries for
all ADFs (ADF2 to ADF5), as ADF5 is omitted.  ADF5 can be selected only by a
terminal that ‘knows’ ADF5 may exist in the card.  The manner in which the
terminal finds ADF5 is outside the scope of this specification.

D-2

Annex D - Examples of Directory Structures

MF

DDF1

DIR  A

ADF 2

EF

EF

ADF 3

ADF 4

ADF 5

EF

EF

EF

EF

EF

Figure D-2 - Single Level Directory

Figure D-3 is an example of a multi-application card with an n level directory
structure.  The first level directory (‘DIR A’) has entries for 2 ADFs - ADF3 and
ADF4 -  and a single DDF -  DDF2.  The directory attached to DDF2 (‘DIR B’) has
entries for two ADFs -  ADF21 and ADF22 -  and a single DDF -  DDF6.  DDF5 has
no entry in the root directory and can be found only by a terminal that ‘knows’ of the
existence of DDF5.  The manner in which the terminal finds and selects DDF5 is
outside the scope of this specification, but the directory attached to DF5 (‘DIR C’)
may conform to this specification, and, if found by the terminal, may lead the
terminal to ADFs such as DF51, DF52, and DF53.  DIR D, attached to DDF6, is a
third level directory and points to four files (not shown), which may be either ADFs
or more DDFs.

MF

DDF1

DIR  A

DDF 2

ADF 3

ADF 4

DDF 5

DIR  C

DIR  B

EF

EF

EF

ADF 21

ADF 22

DDF6

DIR  D

EF

EF

ADF 51

ADF 52

ADF 53

EF

EF

EF

EF

Figure D-3 - Third Level Directory

Annex E - Security Mechanisms

E-1

Annex E - Security Mechanisms

E1.  Symmetric Mechanisms

E1.1  Encipherment

The encipherment mechanisms for secure messaging for confidentiality uses a 64-
bit block cipher ALG either in Electronic Codebook (ECB) Mode or in Cipher Block
Chaining (CBC) mode.

Encipherment of a message MSG of arbitrary length with Encipherment Session
Key KS takes place in the following steps.

1.  Padding and Blocking

•  If the message MSG has a length that is not a multiple of 8 bytes, add a
‘80’ byte to the right of MSG, and then add the smallest number of ‘00’
bytes to the right such that the length of resulting message MSG := (MSG
|| ‘80’ || ‘00’ || ‘00’ || . . . || ‘00’) is a multiple of 8 bytes.

•  If the message MSG has a length that is a multiple of 8 bytes, the following
two cases can occur depending on pre-defined rules (see Part IV of this
specification).

- No padding takes place: MSG := MSG.

- MSG is padded to the right with the 8-byte block

(‘80’ || ‘00’ || ‘00’ ||‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’)

to obtain MSG.

  MSG is then divided into 8-byte blocks X1, X2, . . . , Xk.

2.  Cryptogram Computation

  ECB Mode

  Encipher the blocks X1, X2, . . . , Xk into the 8-byte blocks Y1, Y2, . . . , Yk with the
block cipher algorithm in ECB mode using the Encipherment Session Key KS.
Hence compute for i = 1, 2, . . .  , k:

  Yi := ALG(KS)[Xi].

E-2

Annex E - Security Mechanisms

  CBC Mode

  Encipher the blocks X1, X2, . . . , Xk into the 8-byte blocks Y1, Y2, . . . , Yk with the
block cipher algorithm in CBC mode using the Encipherment Session Key KS.
Hence compute for i = 1, 2, . . .  , k:

  Yi := ALG(KS)[Xi ¯

 Yi-1],

    with initial value Y0 := (‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’).

Notation:

Y := (Y1 || Y2 || . . . || Yk) = ENC(KS)[MSG].

Decipherment is as follows.

1.  Cryptogram Decipherment

  ECB Mode

  Compute for i = 1, 2, . . .  , k:

  Xi := ALG-1(KS)[Yi ].

  CBC Mode

  Compute for i = 1, 2, . . .  , k:

  Xi := ALG-1(KS)[Yi ] ¯

 Yi-1,

  with initial value Y0 := (‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’).

2.  To obtain the original message MSG, concatenate the blocks X1, X2, . . . , Xk and if
padding has been used (see above) remove the trailing (‘80’ || ‘00’ || ‘00’ || . . .
|| ‘00’) byte-string from the last block X k.

Notation:

M = DEC(KS)[Y].

E1.2  Message Authentication Code

The computation of an s-byte MAC (4 £  s £  8) is according to ISO/IEC 9797 using a
64-bit block cipher ALG in CBC mode.  More precisely, the computation of a MAC S
over a message MSG consisting of an arbitrary number of bytes with a MAC
Session Key KS takes place in the following steps.

1.  Padding and Blocking

  Pad the message M according to ISO 7816-4 (which is equivalent to method 2 of
ISO/IEC 9797), hence add a mandatory ‘80’ byte to the right of MSG, and then
dd the smallest number of ‘00’ bytes to the right such that the length of resulting

Annex E - Security Mechanisms

E-3

message MSG := (MSG || ‘80’ || ‘00’ || ‘00’ || . . . || ‘00’) is a multiple of 8
bytes.

  MSG is then divided into 8-byte blocks X1, X2, . . . , Xk.

2.  MAC Session Key

  The MAC Session Key KS either consists of only a leftmost key block K S = KSL or
the concatenation of a leftmost and a rightmost key block K S = (KSL || KSR).

3.  Cryptogram Computation

  Process the 8-byte blocks X1, X2, . . . , Xk with the block cipher in CBC mode

using the leftmost MAC Session Key block KSL:

  Hi := ALG(KSL)[Xi ¯

 Hi-1], for i = 1, 2, . . . , k.

  with initial value H0 := (‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’ || ‘00’).

•  Compute the 8 byte block Hk+1 in one of the following two ways.  According

to the main process of ISO/IEC 9797:

  Hk+1  := Hk.

•  According to Optional Process 1 of ISO/IEC 9797:

  Hk+1  := ALG(KSL)[ALG-1(KSR)[Hk]].

The MAC S is then equal to the s most significant bytes of H k+1.

E1.3  Session Key Derivation

Session keys KS for secure messaging for integrity and confidentiality are derived
from unique Master Keys KM using diversification data R provided by the receiving
entity, hence

KS := F(KM)[R].

To prevent replay attacks, the diversification data R should either be unpredictable,
or at least different for each session key derivation.

The only requirement for the diversification function F is that the number of
possible outputs of the function is sufficiently large and uniformly distributed to
prevent an exhaustive key search on the session key.

E-4

Annex E - Security Mechanisms

E2.  Asymmetric Mechanisms

E2.1  Digital Signature Scheme Giving Message Recovery

This section describes the digital signature scheme giving message recovery using a
hash function according to ISO/IEC CD 9796-2.  The main features of the scheme
are the following.

•  Adding of redundancy in the signature by applying a hash function to the data to

be signed.

•  Adding of a header and trailer byte in order to obtain a unique recovery
procedure and to prevent certain attacks as described in the informative
reference [2] in Annex G.

E2.1.1  Algorithms

The digital signature scheme uses the following two types of algorithms.

•  A reversible asymmetric algorithm consisting of a signing function Sign(SK)[ ]

depending on a Private Key SK and a recovery function Recover(PK)[ ] depending
on a Public Key PK.  Both functions map N-byte numbers onto N-byte numbers
and have the property that

Recover(PK)[Sign(SK)[X]] = X,

for any N-byte number X.

•  A hashing algorithm Hash[ ] that maps a message of arbitrary length onto an

20-byte hash code.

E2.1.2  Signature Generation

The computation of a signature S on a message MSG consisting of an arbitrary
number L of bytes takes place in the following way.

CASE 1:  The length L of the message to be signed is at most N -  22 bytes

1.  Compute the 20-byte hash value H := Hash[MSG] of the message MSG.

2.  Define the (N – 21 – L)-byte block B as follows:

  B := ‘4A’ if L = N – 22,

  B := (‘4B’ || ‘BB’ || ‘BB’ || . . . || ‘BB’ || ‘BA’) if L < N – 22.

3.  Define the byte E := ‘BC’.

Annex E - Security Mechanisms

E-5

4.  Define the N-byte block X as the concatenation of the blocks B, MSG, H and E,

hence

  X := (B || MSG || H || E).

5.  The digital signature is then defined as the N-byte number

S := Sign(SK)[X].

CASE 2:  The length L of the message to be signed is larger than N -  22 bytes

1.  Compute the 20-byte hash value H := Hash[MSG] of the message M.

2.  Split MSG into two parts MSG =(MSG 1 || MSG2), where MSG1 consists of the N
– 22 leftmost (most significant bytes) of MSG and MSG 2 of the remaining (least
significant) L – N + 22 bytes of MSG.

3.  Define the byte B := ‘6A’.

4.  Define the byte E := ‘BC’.

5.  Define the N-byte block X as the concatenation of the blocks B, MSG 1, H and E,

hence

  X := (B || MSG1 || H || E).

6.  The digital signature S is then defined as the N-byte number

S := Sign(SK)[X].

E2.1.3  Signature Verification

Signature verification takes place in the following way.

CASE 1:  The length L of the message signed is at most N – 22 bytes

1.  Check whether the digital signature S consists of N bytes.

2.  Retrieve the N-byte number X from the digital signature S:

  X = Recover(PK)[S].

3.  Partition X as X = (B || MSG || H || E), where

-  B = ‘4A’ or B is a leading byte-string of the form (‘4B’ || ‘BB’ || ‘BB’ || . . . ||

‘BB’ || ‘BA’).  If none of these cases occur, the signature is rejected.

-  H is 20 bytes long.

E-6

Annex E - Security Mechanisms

-  E is one byte long.
-  MSG consists of the remaining bytes.

4.  Check whether the byte E is equal to ‘BC’.

5.  Check whether H = Hash[MSG].

If and only if these checks are correct is the message accepted as genuine.

CASE 2:  The length L of the message signed is larger than N – 22 bytes

1.  Check whether the digital signature S consists of N bytes.

2.  Retrieve the N-byte number X from the digital signature S:

  X = Recover(PK)[S].

3.  Partition X as X= (B || MSG1 || H || E), where

-  B is one byte long.
-  H is 20 bytes long.
-  E is one byte long.

-  MSG1 consists of the remaining N – 22 bytes.

4.  Check whether the byte B is equal to ‘6A’.

5.  Check whether the byte E is equal to ‘BC’.

6.  Compute MSG = (MSG1 || MSG2) and check whether H = Hash[MSG].

If and only if these checks are correct is the message accepted as genuine.

Annex F - Approved Cryptographic Algorithms

F-1

Annex F - Approved Cryptographic Algorithms

F1.  Symmetric Algorithms

F1.1  Data Encryption Standard (DES)

This 64-bit block cipher is the approved algorithm for secure messaging and is
standardised in ISO 8731-1, ISO 8372, and ISO/IEC 10116.  More precisely, both
the single DES encipherment and the triple DES encipherment versions described
below are approved to be used in the encipherment and MAC mechanisms described
in Annex E.

Triple DES encipherment involves enciphering an 8-byte plaintext block in an 8-
byte ciphertext block with a double-length (16-byte) secret key K = (K L || KR) as
follows:

Y = DES(KL)[DES-1(KR)[DES(KL)[X]]].

Decipherment takes place as follows:

X = DES-1(KL)[DES(KR)[DES-1(KL)[Y]]].

F2.  Asymmetric Algorithms

F2.1  RSA Algorithm

This reversible algorithm is the approved algorithm for static and dynamic data
authentication and is used to this aim in the digital signature scheme described in
Annex E (see ISO/IEC CD 9796-2 and the informative reference [4] in Annex G).
Both odd and even public key exponents are allowed.

The algorithm produces a digital signature whose length equals the size of the
modulus used.  The mandatory upper bounds for the size of the modulus are
specified in Table F-1.

Description
Certification Authority Public Key Modulus
Issuer Public Key Modulus
ICC Public Key Modulus

Max. Length
248 bytes
247 bytes
128 bytes

Table F-1 - Mandatory Upper Bound for the Size in Bytes of the Moduli

Furthermore, the length NCA of the Certification Authority Public Key Modulus, the
length NI of the Issuer Public Key Modulus, and the length NIC of the ICC Public
Key Modulus shall satisfy NIC < NI < NCA.

F-2

Annex F - Approved Cryptographic Algorithms

In the choice of the lengths of the public key moduli, one should take into account
the life-time of the keys compared to the expected progress in factoring during that
life-time.  The ranges (upper and lower bounds) for the key lengths mandated by
each of the payment systems are specified in their corresponding proprietary
specifications.

The length of the Issuer Public Key Exponent and the ICC Public Key Exponent is
determined by the issuer.  These exponents may be pre-agreed fixed numbers such
as 2, 3, or 216 + 1, but the length shall not exceed one-fourth of the length of the size
of the corresponding moduli.

The Public Key Algorithm Indicator for this digital signature algorithm shall be
coded as hexadecimal ‘01’.

The keys and signing and recovery functions for the RSA algorithm are specified
below.  The cases for an odd and even public key exponent are considered
separately.  Furthermore, minimum requirements for the key generation process
are specified.

F2.1.1  Odd Public Key Exponent

F2.1.1.1  Keys

The private key SK of the RSA digital signature scheme with an odd public key
exponent e consists of two prime numbers p and q such that p – 1 and q – 1 are co-
prime to e and a private exponent d such that

ed ”  1 mod (p – 1)(q – 1).

The corresponding public key PK consists of the public key modulus n = pq and the
public key exponent e.

F2.1.1.2  Signing Function

The signing function for RSA with an odd public key exponent is defined as

  S = Sign(SK)[X] := Xd mod n, 0 < X < n,

where X is the data to be signed and S the corresponding digital signature.

F2.1.1.3  Recovery Function

The recovery function for RSA with an odd public key exponent is equal to

X = Recover(PK)[S] := Se

 mod n.

Annex F - Approved Cryptographic Algorithms

F-3

F2.1.2  Even Public Key Exponent

F2.1.2.1  Keys

The private key SK of the RSA digital signature scheme with an even public key
exponent consists of two prime numbers p and q such that p ”  3 mod 8 and q ”  7
mod 8 and a private exponent d such that

ed ”  1 mod  1

2 lcm(p – 1, q – 1).

Note that the special case e = 2 is better known as the Rabin variant of RSA (see
reference [3] in Annex G).  In that case, the private exponent is equal to

d = (pq – p – q + 5)/8.

The corresponding public key PK consists of the public key modulus n = pq and the
public key exponent e.

F2.1.2.2  Signing Function

The signing function for RSA with an even public key exponent is defined as

S = Sign(SK)[X] := Xd mod n, if the Jacobi symbol (X | n) = 1,

S = Sign(SK)[X] := (X/2)d mod n, if the Jacobi symbol (X | n) = -1,

where X is the data to be signed and S the corresponding digital signature.

The data block X is a nonnegative integer less than n with the additional property
that its least significant byte is equal to ‘BC’.  This is to ensure that the recovery
process is unique.  Note that this is always the case when RSA is used in the digital
signature scheme described in Annex E2.1.

F2.1.2.3  Recovery Function

The recovery function for RSA with an even public key exponent is as follows.

1.  Compute Y := Se mod n.

2.  The recovered data is obtained by one of the following cases.

(a) If the least significant byte of Y is equal to ‘BC’, X := Y.

(b) If the least significant byte of 2Y is equal ‘BC’, X := 2Y.

(c) If the least significant byte of n – Y is equal to ‘BC’, X := n – Y.

(d) If the least significant byte of 2(n – Y) is equal to ‘BC’, X := 2(n – Y).

F-4

Annex F - Approved Cryptographic Algorithms

If none of these cases occur, the signature shall be rejected.

F2.1.3  Key Generation

The main requirements on an RSA key pair are related to ensuring that the
modulus is a hard integer, which is an integer that cannot be factored by efficient
special purpose factoring algorithms.

F2.1.3.1  General Requirements

The prime factors p and q of the public key modulus n and the public key exponent e
shall satisfy the following conditions.

•  p and q are primes of the same length (|p| = |q| = |n| / 2).

•  p and q are not too close together (in other words, abs(p – q) ‡  2128).

•  All of p – 1, q – 1, p + 1, and q + 1 each have a prime factor (r p, rq, sp, and sq,

respectively) of length at least 128 bits.

•  The multiplicative order of the public exponent e modulo the least common

multiple lcm(p – 1, q – 1) of p – 1 and q – 1 shall be large.  This holds if r p – 1 and
rq – 1 each have a prime factor tp respectively tq with |tp · tq| ‡  80 bits, and such
that

(

r

p

)
1 / t

p

e

1 mod r   and   e
p

(

r
q

)
1 / t

q

1 mod r
q

.

F2.1.3.2  Additional Requirements for Odd Public Key Exponent

If e is odd, p, q, and e shall satisfy the following additional conditions.

•  Both p and q are equal to 3 mod 4.

•  Both p – 1 and q – 1 are co-prime to e.

F2.1.3.3  Additional Requirements for Even Public Key Exponent

If e is even, p and q shall satisfy the following additional conditions.

•  p is equal to 3 mod 8 .

•  q is equal to 7 modulo 8.

F2.1.3.4  Key Generation Methods

There are several methods to generate RSA keys that satisfy the requirements
specified above (for additional information, see reference [1] in Annex G).  All these

-
-
„
„

Annex F - Approved Cryptographic Algorithms

F-5

methods assume the use of a strong random number generator.  This may either be
a cryptographically secure pseudo-random generator with a highly random seed of
at least 80 bits of entropy or a suitable hardware random generator.

F3.  Hashing Algorithms

F3.1  Secure Hash Algorithm (SHA-1)

This algorithm is standardised as FIPS 180-1.16  SHA-1 takes as input messages of
arbitrary length and produces a 20-byte hash value.

The Hash Algorithm Indicator for this hashing algorithm shall be coded as
hexadecimal ‘01’.

16 SHA-1 is also being standardised in ISO/IEC CD 10118-3.

F-6

Annex F - Approved Cryptographic Algorithms

Annex G - Informative References

G-1

Annex G - Informative References

1.  A. Bosselaers and B. Preneel (eds.), Integrity Primitives for Secure Information
Systems, Final Report of the RACE Integrity Primitives Evaluation (RIPE,
RACE R1040), LNCS 1007, Springer-Verlag, 1995.

2.  L. Guillou, J.-J. Quisquater, M. Walker, P. Landrock, and C. Shaer, ‘Precautions

taken against various potential attacks in ISO/IEC 9796,’ Advances in
Cryptology – Proceedings of Eurocrypt’90, LNCS 473, I. B. Dåmgard Ed.,
Springer-Verlag, 1991, pp. 465-473.

3.  M. O. Rabin, Digitalized Signatures and Public-Key Functions as Intractable as

Factorization, Massachusetts Institute of Technology Technical Report
MIT/LCS/TR-212, 1979.

4.  R. L. Rivest, A. Shamir, and L. Adleman, ‘A method for obtaining digital

signatures and public key cryptosystems,’ Communications of the ACM, vol. 21,
1978, pp. 120-126.

5.  G. J. Simmons Ed., Contemporary Cryptology:  The Science of Information

Integrity, IEEE Press, Piscataway, N.J., 1992.
