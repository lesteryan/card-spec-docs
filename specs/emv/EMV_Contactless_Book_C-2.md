---
title: "EMV Contactless Book C-2 — Kernel 2 (Mastercard PayPass)"
version: "2.6"
publisher: "EMVCo"
topic: "Mastercard PayPass contactless kernel: MagStripe mode, EMV mode, torn transaction, CVM processing"
---

# EMV Contactless Book C-2 — Kernel 2 (Mastercard PayPass)

## 1 Using This Manual

### 1.1  Purpose

This document, EMV Contactless Specifications for Payment Systems, Book C-2 –
Kernel 2 Specification, should be read in conjunction with:

  EMV Contactless Specifications for Payment Systems, Book A – Architecture and

General Requirements, hereafter referred to as [EMV Book A], and

  EMV Contactless Specifications for Payment Systems, Book B – Entry Point

Specification, hereafter referred to as [EMV Book B].

This document defines the behaviour of the Kernel used in combination with cards supporting a MasterCard brand or cards having a Kernel Identifier indicating
Kernel 2, as defined in [EMV Book B].

The Kernel requirements cover both EMV mode and mag-stripe mode contactless transactions.

### 1.2  Audience

This specification is intended for use by manufacturers of contactless readers and terminals. It may also be of interest to manufacturers of contactless cards and to
financial institution staff responsible for implementing financial applications in contactless cards.


### 1.3  Overview


This volume includes the following chapters and annexes.

  Chapter 1 contains general information that helps the reader understand and use

this specification.

  Chapter 2 introduces the model that is the basis for the architecture of the POS
System. It describes the two logical components, Terminal and Reader, and the interaction between the two. It focuses on the Reader functionality, which is
modelled as the coexistence of different processes – the Kernel being one of these processes.

  Chapter 3 gives an overview of the features supported by Kernel 2 as well as its

configuration options.

  Chapter 4 describes the organization of the Kernel data; it distinguishes between

the TLV Database, working variables, and it defines the key terms used for describing the access to and manipulation of data.

  Chapter 5 defines the commands and responses exchanged between the Kernel

and the Card during the course of a transaction.

  Chapters 6 and 7 describe the processing of the Kernel, represented by a series

of state transformations and procedure calls.

  Chapter 8 describes the security algorithms used during transaction processing.

  Annex A gives the dictionary of data objects supported by the Kernel.

  Annex B contains examples of Data Exchange functionality.

  Annex C describes techniques to optimize offline CAM operations.

  Annex D describes the state machine.

  Annex E is the list of abbreviations used in this specification.


### 1.4  Related Information

The following references are used in this document. The latest version applies unless a publication date is explicitly stated.

Reference

[EMV Book 1]

[EMV Book 2]

[EMV Book 3]

[EMV Book 4]

Document Title

Integrated Circuit Card Specifications for Payment Systems –
Book 1, Application Independent ICC to Terminal Interface
Requirements, Version 4.3, November 2011

Integrated Circuit Card Specifications for Payment Systems –
Book 2, Security and Key Management, Version 4.3,

Integrated Circuit Card Specifications for Payment Systems –
Book 3, Application Specification, Version 4.3, November

Integrated Circuit Card Specifications for Payment Systems –
Book 4, Cardholder, Attendant, and Acquirer Interface
Requirements, Version 4.3, November 2011

[EMV Book A]

EMV Contactless Specifications for Payment Systems,
Book A – Architecture and General Requirements,
Version 2.5

[EMV Book B]

EMV Contactless Specifications for Payment Systems,
Book B – Entry Point Specification, Version 2.5

[EMV Book D]

EMV Contactless Specifications for Payment Systems, EMV
Contactless Communication Protocol Specification,
Version 2.5

[ISO 639-1]

Codes for the representation of names of languages – Part 1:
Alpha-2 Code

[ISO 3166-1]

Codes for the representation of names of countries and their subdivisions – Part 1: Country codes

[ISO 4217]

Codes for the representation of currencies and funds

[ISO/IEC 7813]

Information technology — Identification cards — Financial transaction cards


Reference

[ISO/IEC 7816-4]


Document Title

Identification cards — Integrated circuit(s) cards with contacts
— Part 4: Organization, security and commands for interchange

[ISO/IEC 7816-5]  Registration of application providers

[ISO 8583:1987]

Financial transaction card originated messages – Interchange message specifications

[ISO 8583:1993]

Financial transaction card originated messages – Interchange message specifications

[ISO/IEC 8825-1]

Specification of Basic Encoding Rules (BER), Canonical
Encoding Rules (CER) and Distinguished Encoding Rules
(DER)

[ISO/IEC 8859]

Information technology – 8-bit single-byte coded graphic character sets

[ISO 14443-4]

Identification cards — Contactless integrated circuit(s) cards
— Proximity cards — Part 4: Transmission protocol

[ISO 18031:2005]

Information technology – Security techniques – Random bit generation

[NIST SP800-22A]  A statistical test suite for random and pseudorandom number
generators for cryptographic algorithms


### 1.5  Terminology

This section discusses the following terms, which have specialized meanings in this specification:


#### 1.5.1 Card

The Card, as used in these specifications, is a consumer device supporting contactless transactions.

#### 1.5.2 POS System

The POS System is the collective term given to the payment infrastructure present at the merchant. It is made up of the Terminal and Reader.

#### 1.5.3 Reader

The Reader is the device that supports the Kernel(s) and provides the contactless interface used by the Card. Although this can be an integral part of the POS System,
it is considered in this specification as a separate logical entity.


#### 1.5.4 Terminal


The Terminal is the device that connects to the authorization and/or clearing network and that together with the Reader makes up the POS System. The Terminal and the
Reader may exist in a single integrated device, but are considered separate logical entities in this document.

#### 1.5.5 Kernel

The Kernel contains interface routines, security and control functions, and logic to manage a set of commands and responses to retrieve the necessary data from the
Card to complete a transaction. The Kernel processing covers the interaction with the
Card between the selection of the card application (excluded) and processing of the outcome of the transaction (excluded).

#### 1.5.6 EMV Mode

“EMV mode” describes an operating mode of the POS System that indicates that this particular acceptance environment and acceptance rules support chip infrastructure.
It is typically used in conjunction with the term “transaction” (i.e. EMV mode transaction) to indicate contactless payment using a full chip infrastructure carrying
EMV minimum data.

#### 1.5.7  Mag-Stripe Mode

“Mag-stripe mode” describes an operating mode of the POS System that indicates that this particular acceptance environment and acceptance rules support magnetic
stripe infrastructure. It is typically used in conjunction with the term “transaction” (i.e.
mag-stripe mode transaction) to indicate contactless payment based on Track 1 and/or Track 2 Data obtained from the Card.

#### 1.5.8 Combination

A Combination is the combination of an AID and a Kernel ID.

#### 1.5.9 Queue

A Queue is a buffer that stores events to be processed. The events are stored in the order received.


#### 1.5.10  Signal


A Signal is an asynchronous event that is placed in a Queue and handled in a FIFO manner. A Signal can convey data as parameters, and the data provided in this way
is used in the processing of the Signal.

If a Signal is timed – say with a timer value T – then there is a delay of (T x 100) milliseconds associated with the processing of the next Signal on the Queue. By
default, Signals have a timer value of zero.

Processes generating events may have different priorities due to hardware or software constraints. As a result, the order in which events are put on the Queue of a
Process may be different than the order in which the events were created.

In particular, Signals from Terminal-originated events may have lower priority and putting them on a Queue may be deferred until after the queuing of an expected
Card-related Signal.

Low level processes that manage I/O and generate events have higher priority than high level processes (e.g. Process S and Process K). So if these low level processes
have events pending, they will push these events on the Queue of high level processes before the high level processes can start processing and pushing events
on the Queues of other (high level) processes.

Putting Signals on Queues cannot be postponed indefinitely, and no Signal must be lost. (Additional information is provided in section 6.1.)

#### 1.5.11  Process

A Process is a logical component within a Reader that has one or more Queues to receive Signals. The processing of Signals, in combination with the data they carry,
may then generate other Signals to be sent. Processing continues until all the
Queues of a Process are empty, or until the Process terminates.

#### 1.5.12  Configuration Option

A configuration option allows activation or deactivation of the Kernel software behind the option. The configuration option may change the execution path of the software
but does not change the software itself. A configuration option is set in the Kernel database. The impact is therefore at the level of an AID and a transaction type;
different AIDs may have a different setting for the same configuration option and hence have a different execution path.


### 1.6  Notations


This section discusses notational conventions used in this specification:


#### 1.6.1 Application States

This document specifies the Kernel processing as a state machine that is triggered by Signals that cause state transitions. The application states of the Kernel are
written in a specific format to distinguish them from the text:

state

Example:

GOTO s4 – waiting for EMV read record response


#### 1.6.2 Requirements

To describe the state machine of the Kernel, this document uses a combination of flow diagrams and textual description.

Figure 1.1 shows the symbols used in the flow diagrams.

Figure 1.1—Symbols Used in Transaction Flow Diagrams


Procedure startProcedure returnYesNodecisiontaskcomplex taskprocedureXconnectorsYesNocomplex decisionX – statestateProcedureXsignal receivedACTCA(GPO)signal sent


The combination of the flow diagrams and the corresponding textual descriptions constitute the requirements on the Kernel behaviour:

  Each diagram in this specification has a unique label.

  Each symbol in a diagram has a unique identifier that is the concatenation of the

diagram label with the symbol number.

  The textual description corresponding to the symbol in a diagram starts with the

identifier of the symbol.

The flow diagrams are read from top to bottom and define the order of execution of the processing steps. The textual description specifies the behaviour of the individual
steps but bears no information on the order of execution.


Using the convention defined above, an example of a requirement is given in
Figure 1.2 in combination with the textual description below:

Figure 1.2—Example of Symbol Notation and Textual Description

S14.24
nUN' := (nUN + 5) modulo 10

In this case:

  S14 is the label of the diagram.

  S14.24 is the unique identifier of one of the symbols.

  The textual description is that given following the symbol S14.24 and in this case

it is nUN'  := (nUN  + 5) modulo 10.

The combination of the above constitutes a unique requirement that can be referred to as S14.24.

The requirements relate to the behaviour of the Kernel but leave flexibility in the actual implementation. The implementation must behave in a way that is
indistinguishable from the behaviour specified in this document. Indistinguishable means that it creates the output as predicted by this specification for a given input.
There is no requirement that the implementation realize the behaviour through a state machine as described in this document.


```
[Flowchart fragment]
  Decision: ‘Offline PIN Successful’ in PCII set?
    Yes → nUN’ := (nUN + 5) modulo 1024 [S14.2]
    No  → [continue]
```


#### 1.6.3 Hexadecimal Notation

Values expressed in hexadecimal form are enclosed in straight single quotes.

For example, 27509 decimal is expressed in hexadecimal as '6B75'.

#### 1.6.4 Binary Notation

Values expressed in binary form are followed by the letter b.

For example, '08' hexadecimal is expressed in binary as 00001000b.

#### 1.6.5 Decimal Notation

Values expressed in decimal form are not enclosed in single quotes.

For example, '0B' hexadecimal is expressed in decimal as 11.

#### 1.6.6 Data Object Notation

Data objects used for this specification are written in a specific font to distinguish them from the text:

Data Object Name

Example:

Application File Locator

Pre-Gen AC Put Data Status

To refer to a sub-element of a data object (i.e. a specific bit, set of bits, or byte of a multi-byte data object), the following notational convention is used:



If the sub-element is defined in the data dictionary (Annex A), with each possible value of the sub-element having a name, then the following conventions apply:

  The reference to the sub-element is 'Name of Sub-element' in Data Object

Name.

  The reference to the value is VALUE OF SUB-ELEMENT.

Examples:





'OD-CVM verification successful' in POS Cardholder Interaction
Information refers to bit 5 of byte 2 in POS Cardholder Interaction
Information.

'CVM' in Outcome Parameter Set  := ONLINE PIN means the same as
“bits 4 to 1 of byte 4 of Outcome Parameter Set are set to 0010b”.


  Alternatively, an index may be used to identify a sub-element of a data object. In

this case the following notational conventions apply:

  To refer to a specific byte of a multi-byte data object, a byte index is used

within brackets (i.e. [ ]).

For example, Terminal Verification Results[2] represents byte 2 of
Terminal Verification Results. The first byte (leftmost or most significant) of a data object has index 1.

  To refer to a specific bit of a single byte multi-bit data object, a bit index is

used within brackets [ ].

For example, Cryptogram Information Data[7] represents the 7th bit of the
Cryptogram Information Data. The first bit (rightmost or least significant) of a data object has index 1.

  To refer to a specific bit of a multi-byte data object, a byte index and a bit

index are used within brackets (i.e. [ ][ ]).

For example, Terminal Verification Results[2][4] represents bit 4 of byte 2 of the Terminal Verification Results.

  Ranges of bytes are expressed with the x:y notational convention:

For example, Terminal Verification Results[1:4] represents bytes 1, 2, 3, and 4 of the Terminal Verification Results.

  Ranges of bits are expressed with the y:x notational convention:

For example, Cryptogram Information Data[5:1] represents bits 5, 4, 3, 2, and 1 of the Cryptogram Information Data.

#### 1.6.7 C-APDU Notational Convention

C-APDUs are written in a specific format to distinguish them from the text:

COMMAND

Example:

GET PROCESSING OPTIONS


#### 1.6.8 Other Notational Conventions

Notations for processing data and managing memory are described in Table 1.1.

Table 1.1—Other Notational Conventions

Symbol

Meaning

Example

SET

A specific bit in a data object is set to the value 1b

SET 'CDA failed' in Terminal
Verification Results

CLEAR

A specific bit in a data object is set to the value 0b

A specific value is assigned to a data object or to a
sub-element of a data object

This notation is used for both the logical and bitwise OR
operation. Its meaning is therefore context-specific.

CLEAR 'Cardholder verification was
not successful' in Terminal
Verification Results

'Status' in Outcome Parameter Set
:= END APPLICATION

Bitwise AND and OR:

IF [((Terminal Action Code – Online
OR Issuer Action Code – Online)
AND Terminal Verification Results)
= '0000000000']

This notation is used for both the logical and bitwise AND
operation. Its meaning is therefore context-specific.

Logical AND:

IF [IsNotEmptyList(Data To Send)
AND IsEmptyList(Tags To Read
Yet)]

This notation is used for the logical negation operation.

IF [NOT
ParseAndStoreCardResponse(TLV)]

Two binary data objects are concatenated.

A := 'AB34'

B := A || 'FFFF'

means that B is assigned the value
'AB34FFFF'

:=

OR

AND

NOT

||


Symbol

Meaning

Example

IF
THEN
ELSE

This textual description is used to specify decision logic,
using the following syntax:

IF T

THEN

ELSE

GOTO X

GOTO Y

ENDIF

where T is a statement resulting in true or false and X
and Y are symbol identifiers.

A GOTO statement is used to indicate the next step in the
following two instances:

  A decision diamond

containing a test whose outcome determines
subsequent processing

  An off-page reference to another flow diagram

The reduction of the integer A modulo the integer n, that is,
the unique integer r, 0 ≤ r < n,
for which there exists an integer d such that
A = dn + r

The integer division of A by n, that is, the unique integer d
for which there exists an integer r, 0 ≤ r < n, such that
A = dn  + r

GOTO

A mod n

A div n

IF Amount, Authorized (Numeric) >
Reader CVM Required Limit

THEN

ELSE

GOTO S456.E25

GOTO S456.E26

ENDIF

54 mod 16 = 6

54 div 16 = 3


Symbol

Meaning

Example

X ⊕ Y

The bit-wise exclusive-OR of the data blocks X and Y. If
one data block is shorter than the other then it is first
padded to the left with sufficient binary zeros to
make it the same length as the other.

'11001100' ⊕ '10101010' =
'01100110'

'1110' ⊕ '101010' =
'001110' ⊕ '101010' =
'100100'

A :=
ALG(K)[X]

Encipherment of a data block
X with a block cipher (ALG) using a secret key K.

T := AES(K)[M]

Typical values for ALG are
AES, DES, TDES, AES-1,
DES-1, and TDES-1.


## 2 General Architecture

### 2.1 Introduction

As described in [EMV Book A], the general architecture of a POS System consists of a Terminal and a Reader, where the terms Terminal and Reader refer to a separation
in responsibility and functionality between two logical entities.

This document starts from this general architecture, as illustrated in the left hand side of Figure 2.1, then zooms in on the Reader. Figure 2.1 shows how the Reader
functionality is allocated to different processes: Process M(ain), Process D(isplay),
Process S(elect), Process P(CD), and Process K(ernel).

Zooming in further on Process K, Figure 2.1 illustrates the two components of the
Kernel: the Kernel software, modelled as a state machine, and the Kernel database, consisting of a number of separate datasets.

Figure 2.1—General Architecture

The Reader model presented in this document is slightly different from the model that is described in [EMV Book A] and [EMV Book B], as functionality is partitioned
differently.


[EMV Book A] partitions the functionality between the POS System, the Entry Point,
and the Kernel in a specific manner but the partitioning is not prescriptive. It is easy to see how the Kernel maps onto Process K and how the other processes can be
mapped into the POS System and the Entry Point. The difference lies mainly in the functionality that is allocated to the Entry Point.

In [EMV Book B], the Entry Point has some but not complete control of the electromagnetic field and handles the outcome of the Kernel. This functionality falls
under Process M in this document.

This difference in partitioning has no impact on the Kernel requirements – which is the purpose of this document – and has no impact on the implementation of Reader,
Terminal, or POS System.

There is no requirement to create devices that use the architecture and the partitioning as laid out in this document, as equally there is no requirement in
[EMV Book A] on the partitioning.

The only requirements in this document apply to the Kernel and these requirements define the externally-observable behaviour, independent of the internal organization
of the Reader.

Section 2.2 describes one way of partitioning the functionality between Terminal and
Reader, and the Terminal-Reader interaction that results from such a partitioning.
This interaction is described as a set of services that the Terminal can request from the Reader and vice versa. Service requests are modelled as Signals.

Section 2.3 describes how the Reader functionality is allocated to five processes that together ensure the Reader functionality. Each Process has its own Queue(s) and
communicates with the other processes through Signals.

Section 2.4 describes how each of the processes is configured and controlled and describes the role of the Reader database, consisting of multiple datasets for the
different processes.

Chapter 3 and onwards then focuses on the Kernel as one of the processes, modelled to run independently of the other processes (concurrent operation) and
described as a state machine. It sources its data from the Kernel database, consisting of a number of separate datasets.

None of the sections in Chapter 2 or Chapter 3 contains requirements on the Kernel
(or the POS System); the information in these sections is relevant for understanding the different steps of a transaction and the services that may be requested from the
Kernel.


### 2.2  POS System

The physical architecture of the POS System can be any of the following:

  Fully integrated Terminal:  All functionality is included in a single device.



Intelligent Reader:  The Reader handles most of the contactless transaction processing, passing the results for completion by the Terminal.

  Combination of Terminal and transparent Reader:  The Reader provides

communication with the Card, whilst Kernels and other processes are in the
Terminal.

The design described in this document is based on a physical architecture that is along the lines of an intelligent Reader; however it is not intended to be prescriptive.

The logical partitioning of the overall functionality of the POS System between
Terminal and Reader is illustrated in Figure 2.2. The dialogue between Terminal and
Reader is modelled as service requests, with Signals being used as vehicle for communicating these requests.

Figure 2.2—POS System Logical Architecture

The combination of Table 2.1 and Table 2.2 describes the overall functionality of the
POS System:  Table 2.1 lists functionality covered by the Terminal and Table 2.2 lists the functionality allocated to the Reader. The distribution of responsibility between
Terminal and Reader laid out in Table 2.1 and Table 2.2 is in line with the physical architecture described in this document.


The distribution of functionality between Terminal and Reader described in this specification is not intended to be prescriptive nor is the coding of the Signals
prescriptive. The following rules however should be observed in regard of the specification:

  Whenever the Terminal – Reader interface uses a tagged data object of which

the tag is coded on three bytes (for example 'DF8106' – Data Needed), this data object may be coded and conveyed by the actual communications mechanism in
any appropriate manner. There are no requirements on the format or coding of such data object and any format or coding that achieves the same overall result is
acceptable.

  When the Terminal – Reader interface uses a tagged data object of which the tag is coded on a single byte (for example '5A' – Application PAN) or is coded on two
bytes (for example '9F02' – Amount, Authorized (Numeric)), this data object must be exchanged unaltered between the Terminal and the Reader. Neither its coding
nor its format can be changed.


Table 2.1—Terminal Functionality

Functionality

Explanation

Business logic to determine the transaction amount and
transaction type

In most cases, the transaction amount is determined prior to the transaction or is a fixed
amount.

Online authorization and transaction logging

In some cases the transaction amount may be determined or changed during the course of the
transaction, based on information recovered from the Card.

The transaction may need to be authorized online.
The Terminal sends the online authorization request to the issuer. Upon completion of the
transaction, it stores the clearing record and prepares the batch file for submission to the
acquirer.

The authorization request and clearing record include different data depending on whether the
transaction was completed in mag-stripe mode or
EMV mode.

Data storage logic to analyze the content of the data read
from the Card and update it

This logic includes the security checks to verify the integrity and authenticity of the data stored on
the Card as well as controlling access to the data.

The detail of the content of the data to be stored on the Card is outside the scope of this document
and will vary from one operator to the other. This document places no specific requirements on the
structure of the data, and the Card and Reader are completely unaware of and unaffected by its
structure.

Service provisioning or goods dispensing

The customer receives a service or physical goods in exchange of payment.


Table 2.2—Reader Functionality

Functionality

Explanation

Communication with the Card  This includes the protocol for the contactless

User Interface

Selection of the Card application and identification
of the Kernel

interface as defined by [EMV Book D] and the exchange of APDUs as defined in
[ISO/IEC 7816-4].

This includes the displaying of a message, a
(LED/Audio) status, and optionally a language indicator and the duration for which the message
should be shown.

The message may include an amount or balance and currency code or currency symbol.

This functionality includes:

  building the candidate list and identifying the application with the highest priority from the
candidate list

  selecting this application and identifying which

Kernel should process it

Collection of (authenticated) payment data from the Card
to populate an authorization and/or clearing record

Having completed the interaction with the Card, the Reader returns the necessary data for the
Terminal to create an authorization or clearing message.

Management of Data
Exchanges between Kernel and Terminal

Data Exchange provides a flexible communication mechanism between Terminal and Kernel.

It allows the Kernel to send tagged data to and request data from the Terminal. It allows the
Terminal to exercise a level of control on the
Kernel by virtue of its ability to:

  update the current transaction data



request tagged data from the Reader and
Card

  have tagged data written on the Card

Processing of the outcome provided by the Kernel

The Kernel indicates whether a transaction is approved offline, declined offline, authorized
online, or if another action is required.


Functionality

Explanation

Configuration and control of the above

The different processing blocks within the Reader need to be configured, activated, and deactivated
as a function of the transaction type, the AID, and the Kernel that has been selected.

#### 2.2.1 Simple Payment Transaction

For the logical partitioning described in this document, a simple payment transaction requires only the exchange of two Signals between Terminal and Reader, as
illustrated in Figure 2.3. These Signals are referred to as an ACT(ivate) and
OUT(come).

Figure 2.3—Simple Payment Transaction

  The ACT Signal is used to activate the Reader and contains parameters such as the transaction amount and the transaction type. In some cases, the ACT Signal
may not be needed and the Reader may be configured such that a contactless transaction starts automatically after the previous transaction has completed. This
configuration parameter is referred to as “Autorun” and it can have value “Yes” or
“No”:





If the value of Autorun is “No”, then the Reader activates the field and starts polling for a card upon receipt of the ACT Signal.

If the value of Autorun is “Yes”, then the Reader attempts a transaction as soon as the previous transaction is completed and the Card is removed
from the field. The transaction starts when a Card is detected in the field.

  The OUT Signal indicates the outcome of the transaction. It contains a subset of

the Outcome from the Kernel. The notions of Outcome and the Outcome
Parameter Set are described in [EMV Book A]. From the Outcome Parameter
Set, the relevant information for the Terminal is the following:


  The status of the transaction (Approved, Online Request, Declined, or

End Application)

  The CVM option to be applied by the Terminal (Online PIN, Confirmation

Code Verified, Obtain Signature, No CVM, or N/A)

  The need for printing a receipt (Yes or N/A)

  The presence of a data record used for authorization and/or clearing

(Yes or No)

  The presence of discretionary data (Yes or No)

#### 2.2.2  More Complex Transaction

Figure 2.3 shows only the basic service that a Terminal can request from a Reader
and the two key Signals that go with it. In reality, the list of services can be more elaborate and Table 2.3 provides a more comprehensive (but not necessarily
exhaustive) list. For each of the services, a corresponding Signal is indicated in the column on the right.

Table 2.3—Terminal-Reader Service Requests

Terminal-to-Reader Interaction

Corresponding Signal

Update the Reader’s TLV Database

Query the Reader’s TLV Database

Start a transaction

Stop a transaction

UPD(ate)

QUERY

ACT(ivate)

STOP

Abort a transaction in case of error or anomaly

ABORT

Display a message

Provide data needed for a transaction in progress and indicate to the Reader to continue processing the
transaction or request additional data from the Reader

MSG

DET

The UPD and the QUERY Signal include a mechanism to uniquely identify the database being accessed, as the Reader may have several TLV datasets for
managing different Kernels, different AIDs, and different transaction types. One way of doing this is by including a database identifier.


When relevant, the Reader provides data back to the Terminal or simply acknowledges the Signal. For each Signal containing a service request, the
corresponding Signal – if there is one – is indicated in Table 2.4.

Table 2.4—Responses from the Reader

Terminal
Signal

Corresponding
Reader Signal

UPD

None

Comment

QUERY

QUERY_REPLY  Contains the TLV encoded data object

requested.

ACT

OUT

Contains the result of the transaction, including the transaction status, data record, and
potentially discretionary data.

STOP

STOP_ACK

ABORT

None

MSG

None

May trigger the OUT Signal linked to the ACT
Signal

DET

None

May trigger a subsequent DEK Signal

More complex transactions, for example transactions involving data storage, may use the Data Exchange (DE) mechanism as a flexible means of exchanging information
between the Terminal and the Reader. A Data Exchange Signal sent by the Reader is referred to as DEK (= Data Exchange Kernel); a Data Exchange Signal from the
Terminal is referred to as DET (= Data Exchange Terminal).

Annex B contains some use cases of what can be supported using a single
DEK/DET exchange.


Figure 2.4—Complex Transaction

Using the Data Exchange mechanism, the Reader (and the Kernel in particular) can request a service from the Terminal (e.g. if extra data are needed to complete a
transaction) by sending a Data Exchange from Reader (DEK) Signal. If the Terminal is able to service the request, it returns a Data Exchange from Terminal (DET) Signal
with the requested data.

The DEK Signal has to identify the database being used and needs a means of managing the session. One means of doing so is to use a database identifier and a
session identifier:



Including a database identifier gives the semantic meaning to the tags as the meaning of tags can vary with the Kernel and Kernel database that is used for a
particular transaction.

  A session identifier ensures that each DET Signal refers back to the DEK Signal that initiated the session. The session identifier can be managed as part of the
underlying communications methods used by an implementation.

For similar reasons, the Terminal should include both the database identifier and the session identifier or their equivalent in the DET Signal so that the Reader (and the
Kernel in particular) can check that the database identifier and session identifier in the DET Signal match those sent in the DEK Signal and ignore the DET Signal if this
is not the case.


### 2.3  Reader Processes

As illustrated in Figure 2.5, the Reader is modelled as a set of Processes and each
Process runs independently of the other processes. The role of the Reader database is explained in section 2.4.

Figure 2.5—Reader Logical Architecture

The different processes are listed in Table 2.5.

Table 2.5—Reader Processes

Process

Responsibility

Process P(CD)

Management of the contactless interface

Process D(isplay)  Management of the user interface

Process S(election)  Selection of the Card Application and Kernel

Process K(ernel)

Process M(ain)

Interaction with the Card once the application has been selected, covering the payment and data storage transaction
flow specific to Kernel 2

Overall control and sequencing of the different processes.
As part of this role, it is also responsible for the configuration and activation of the Kernel and the processing of its
outcome.

Process M is also responsible for initiating the housekeeping within the Kernel.


The remainder of this section introduces the functionality and configuration of the different processes.

#### 2.3.1 Process P

Process P implements the functionality described in [EMV Book D] and [ISO 7816-4] and manages the access to the Card as illustrated in Figure 2.6.

Figure 2.6—Process P

Process P provides the services listed in Table 2.6 to the other processes. The column on the right indicates the corresponding Signal to call the service. Process P
may require a different set of configuration data (in the ACT Signal) to select the polling loop, if more than one polling loop is supported.


Table 2.6—Services from Process P

Services

Corresponding Signal

Generate a reset, activate the field and start the polling loop as described in [EMV Book D]
until one or more Cards are found.

ACT

CA(C-APDU)

Send a C-APDU to the Card and return either
an R-APDU or an error indication. The parameter to the Signal is the command to be
sent to the Card

Manage the card removal, either by removing the field immediately or going through the
removal sequence with or without a message prompt to the customer.

Unless instructed to remove the field immediately, report back when the Card has
been removed.

The different options are listed below:

  Remove the field immediately

STOP(Abort)

  Perform card removal as described in

STOP(CloseSession)

[EMV Book D] and indicate when the Card
has been removed.

  Perform card removal as described in

STOP(CloseSessionCardCheck)

[EMV Book D], request the cardholder to
remove the Card if it is still in the field, and indicate when the Card has been removed.


Process P responds to the service requests as indicated in Table 2.7.

Table 2.7—Responses from Process P

Signal In

Signal Out

Comment

ACT

L1RSP(code)

L1 response, with code as one of the following:

  Collision detected, if more than one Card has

been found

  Card detected, if a single Card has been found

CA

RA(R-APDU)

If there is no L1 error, the RA Signal contains the
R-APDU sent back in response to a C-APDU.

L1RSP(code)

If there is an L1 error, L1RSP is returned with code as one of the following:

  Error – Timeout; an L1 timeout has occurred

  Error – Protocol; an L1 protocol error has

occurred

  Error – Transmission; any other error

STOP

L1RSP(code)

L1 response, with code as “Card removed”, where the STOP was one of the CloseSession options
listed in Table 2.6.

As can be seen in Table 2.7, the functionality described in [EMV Book D] is supported through the Signals ACT, STOP, and L1RSP; the [ISO 7816-4] protocol is
supported through the Signals CA and RA.

Activation and closure of the card communications is performed by Process M and is done by sending of the Signals ACT and STOP respectively:

  The ACT Signal causes Process P to put the field on, and start the polling

sequence and the card activation as described in [EMV Book A]. If the field was already on when the ACT Signal was received, it is reset first and any
communication that was in progress is terminated. Once the field is on again,
Process P continues to search for a Card until one or more are found, unless stopped by a STOP (or another ACT) Signal.


  The STOP Signal may have one of the following as a parameter: “Abort”,

“CloseSession”, or “CloseSessionCardCheck”:







“Abort” makes Process P drop the field and stop current processing.

“CloseSession” starts the removal sequence and returns a Signal
L1RSP(Card Removed) when the Card has been removed.

“CloseSessionCardCheck” includes a request to check for Card presence.
If the Card is still present, then it causes a “Please Remove Card” message to be displayed as part of the removal sequence and returns
L1RSP(Card Removed) when the Card has been removed. If the Card has been removed already, then no message is displayed and an
L1RSP(Card Removed) is returned immediately.

Process P sends the C-APDU included in the CA Signal to the Card and responds with either:

  an RA Signal containing the R-APDU or SW12 returned by the Card, or

  an L1RSP Signal that includes an L1 event such as a timeout, transmission error,

or protocol error.

As part of processing L1 events, Process P hides some of the low level processing from the other processes by adding context to the low level information. A timeout in
the half-duplex protocol is reported (in an L1RSP Signal) as an error, i.e. “Error- timeout”, but a timeout that occurs after the removal sequence has been initiated is
reported as “Card removed”.


#### 2.3.2 Process D

Process D manages the User Interface Requests as defined in [EMV Book A] and displays a message and/or a status.

As illustrated in Figure 2.7, a MSG Signal is used as a carrier of the User Interface
Request Data. Process D may receive MSG Signals from any other Process.

Figure 2.7—Process D

The STOP Signal clears the display immediately and flushes all pending messages.

The MSG and STOP Signals are not acknowledged.

The User Interface Request Data can include a message identifier, a status, a hold time, a language preference, and a balance or amount to be displayed.

For more information on the User Interface Request Data, please refer to section 7.1 of [EMV Book A].

For displaying messages and/or indicating status, Process D needs the following configuration data:

  default language



the currency symbol to display for each currency code and the number of minor units for that currency code

  a number of message strings in the default language and potentially other

languages

  a number of status identifiers (and the corresponding audio and LED Signals)

The status identifiers and message identifiers are defined in section 9.2 and section 9.4 respectively of [EMV Book A].


#### 2.3.3 Process S


Process S manages the application and Kernel selection as described in
[EMV Book B]. Upon activation, it returns the selected application and Kernel (in the
form of the AID and the Kernel ID respectively) in an OUT Signal, as illustrated in
Figure 2.8.

Figure 2.8—Process S

Process S provides the services listed in Table 2.8, with the corresponding Signal to call each service in the right column. For each transaction, Process S is initialized (by
Process M) with a list of Combinations {AID – Kernel ID}.


Table 2.8—Services from Process S

Services

Corresponding Signal

Build the candidate list (by sending a SELECT PPSE), sort the entries by priority, and select the application
with the highest priority from this list (by sending a
SELECT AID).

ACT(A) or ACT(B)1

Remove the top level entry from the candidate list and,
if there is still an eligible entry in the candidate list (i.e.
the candidate list is not empty), select the (new) top level entry (by sending a SELECT AID).

ACT(C)1

Stop processing.

STOP

Process S responds to the service requests as indicated in Table 2.9.

Table 2.9—Responses from Process S

Signal In

Signal Out

Comment

ACT

OUT

Includes the selected Combination {AID – Kernel ID}, the File Control Information Template of the selected
DF Name, and the SW12 returned by the Card.

STOP

OUT

1  The parameters A, B, and C refer to Start A, Start B, and Start C in [EMV Book B],

Chapter 3; as Kernel 2 does not use the results of the pre-processing, Start A and Start B – or ACT(A) and ACT(B) – are equivalent.

Kernel 2 does not use Start D.


Some features from [EMV Book B] are not relevant for Kernel 2.

Kernel 2 does not use the results of pre-processing as described in Chapter 3 of
[EMV Book B]. The checks of the Amount, Authorized (Numeric) against the different
limits2 are delegated to Kernel 2. Therefore, the following two points should be observed:

  For every Reader Combination {AID – Kernel ID} with Kernel ID indicating

Kernel 2, Entry Point Configuration Data, as defined in Table 5-2 of
[EMV Book A], must not be present.

  As a result, Entry Point Pre-Processing Indicators as described in Table 5-3 of
[EMV Book A] contain no meaningful information and shall not be part of the
Kernel database. In particular the copy of TTQ (see Table 5-3 and Table 5-4 of
[EMV Book A]) shall not be part of the Kernel database as tag '9F66' has a
different meaning for Kernel 2. For more information on the Kernel database, see section 3.3.

As a side effect, AIDs running on Kernel 2 may be included in the candidate list and be selected anticipating a high value transaction (i.e. above the Reader CVM
Required Limit) while the cardholder device only allows low value transactions
(i.e. below or equal to the Reader CVM Required Limit). This condition is picked up by Kernel 2, which then requests the next AID from the candidate list to be selected
by means of an Outcome of Select Next.

Table 2.10 gives the File Control Information Template expected in response to a
successful selection of a Card application matching Kernel 2. It contains application-specific information such as Application Label, Application Preferred
Name, etc. and can contain payment system tags such as Third Party Data.

2  Reader Contactless Transaction Limit, Reader CVM Required Limit, and Reader

Contactless Floor Limit


Table 2.10—Select Response Message Data Field of a Card Application

Tag

Value

Presence

'6F'

File Control Information Template

'84'

DF Name (AID)

'A5'

File Control Information Proprietary Template

'50'

'87'

Application Label

Application Priority Indicator

'5F2D'

Language Preference

'9F38'

PDOL

'9F11'

Issuer Code Table Index

'9F12'

Application Preferred Name

'BF0C'

File Control Information Issuer
Discretionary Data

'9F6E'

Third Party Data

'XXXX'  One or more additional data

objects from application provider, Issuer, or ICC supplier

M

M

M3

O

O

O

O

O

O

O

O

O

The expected Status Words returned by the Card application for the SELECT command are listed in Table 2.11.

Table 2.11—Status Bytes for Select Command

SW1  SW2

Meaning

'62'

'83'

Selected file invalidated

'67'

'00'  Wrong length

'6A'

'81'

Function not supported

'6A'

'82'

File not found

'6A'

'86'

Incorrect parameters P1-P2

'90'

'00'

Normal processing

3  The File Control Information Proprietary Template may be empty. In this case the length

must be set to zero.


#### 2.3.4 Process K


The Reader may support multiple Kernels but only one Kernel will execute at a time.
The Kernel that is activated depends on the information returned by Process S, which may in turn depend on data retrieved from the Card.

For each transaction, Process K is initialized with a Kernel-specific dataset. Within the different available datasets, the value of the data objects may vary depending on
the selected AID and the transaction type. More information on the initialization of the
Kernel-specific dataset is provided in section 2.4.

The database for each Kernel can be different and the data items are specific to the
Kernel; a payment system or private tag can have a different meaning for different
Kernels.

Once the Kernel is selected and configured, it executes as Process K. Using the services of Process P as an intermediary, Process K manages the interaction with
the Card application beyond application selection. Upon completion, Process K sends its results to Process M in an OUT Signal and then terminates.

For the remainder of the document, it is assumed that Kernel 2 is selected. More detail on the configuration and initialization of Kernel 2 is provided in section 3.2.

As part of its interaction with the Card, Kernel 2:

  checks the compatibility between the Kernel settings and the Card settings; these

checks include both business (for example transaction type, domestic or international acceptance) and technical (for example versioning) aspects,



reads and writes the necessary payment and non-payment related data,

  determines the need for cardholder verification and the method to be used,

  performs risk management, resulting in the decision to approve/decline the

transaction offline or seek online authorization,



requests messages to be displayed depending on the details of the transaction,

  authenticates data, if and when relevant,



informs Process M of the transaction outcome through the OUT Signal.

From the viewpoint of the Reader and depending on the configuration options chosen, Kernel 2 can provide three services (see Figure 2.9):

  Through its interaction with the Card, it creates a transaction record for

authorization and/or clearing.




It performs house-keeping by removing torn transactions from the Torn
Transaction Log that have aged off without having been recovered. The Torn
Transaction Log is the repository in which the Kernel stores information on torn transactions. More information on torn transactions and the Torn Transaction Log
is provided in section 3.7.



It can interact with the Terminal directly for Data Exchange.

In addition, the Kernel may be instructed to cancel a transaction in progress.

Seen from the Terminal (and again depending on the configuration options chosen),
Kernel 2 allows reading and writing data from and to the Card.

Figure 2.9 illustrates the different services provided by Kernel 2 and separates the
Signals exchanged between the Kernel and the other Reader processes from the
Signals exchanged with the Terminal.

Figure 2.9—Process K

The different services are listed in Table 2.12, with the corresponding Signal to call the service indicated in the right column. Only Process M or the Terminal request
these services from Process K.


Table 2.12—Services from Process K

Services

Corresponding Signal

Return an authorization or clearing record.

ACT(Data)

As a minimum, “Data” includes the File
Control Information Template received from the Card in the response to the
SELECT command.

Stop processing

Clean up the Torn Transaction Log by removing torn transactions that were
not recovered and that have been aged off the log.

STOP

CLEAN

Return data from the Kernel database or from the Card.

DET(Data)

Write data to the Kernel database or to the Card.

Process K responds to the incoming service request with an outgoing Signal as described in Table 2.13.

The CLEAN Signal indicates to the Kernel that housekeeping must be performed. As a result of the housekeeping, aged-off transactions are sent to the Terminal.

The CLEAN Signal is always acknowledged with one or more OUT Signals. Each
OUT Signal, except for the last, includes in the Discretionary Data a torn transaction that was aged off the log – if there is any. For the last OUT Signal in response to the
CLEAN Signal, the Discretionary Data is always empty to indicate the sequence of
OUT Signals is finished.

The situation for the DET Signal is somewhat different. Within a transaction, the
Terminal can only send one or more DET Signals after receiving a DEK Signal4. So a
DET Signal is as much a response to a DEK Signal as it is a request to the Kernel.

The DEK Signal is sent only if the Kernel has data for the Terminal or needs data from the Terminal. The DEK and DET Signal are exchanged as part of the Data
Exchange mechanism.

4  As it needs to have received (an equivalent of) the database identifier and the session

identifier


Table 2.13—Responses from Process K

Signal In

Signal Out

Comment

ACT

OUT

The OUT Signal includes



the Outcome, including the Outcome Parameter
Set

  Data Record – if any

  Discretionary Data

  User Interface Request Data – if any

STOP

OUT

CLEAN

OUT

Includes the aged off transactions in the
Discretionary Data, if there are any.

DET

n/a

DEK or n/a  The DEK Signal can be used to request additional

DEK

data to be provided in a subsequent DET Signal, as well as to provide data that was requested via a
configuration setting or a previous DET Signal.

The DEK Signal contains





the Data Needed data object, which is the list of tags of data items that the Kernel needs from the
Terminal

the Data To Send data object, which is the list of tags with data values that the Terminal has
requested

The list of Outcomes and the corresponding Outcome Parameter Set is defined in
[EMV Book A]. The Kernel 2 specific instantiation of the Outcomes and the
corresponding Outcome Parameter Set are defined in the data dictionary (Annex A).


#### 2.3.5 Process M


Process M is responsible for coordinating the other processes. Process M has two different roles:





It coordinates the processes to perform a transaction.

It gives Process K the opportunity to perform housekeeping on a regular basis when it is not performing a transaction.

The housekeeping sequence is initiated in Kernel 2 by a CLEAN Signal (instead of an ACT Signal) immediately after start-up. The configuration of Kernel 2 is not
relevant during housekeeping. If the OUT Signal from the Kernel includes any torn transactions that were aged off the log, then Process M sends these to the
Terminal in an OUT Signal. The Terminal can then log these transactions for customer care – as customers may complain that their card was debited and that
they did not receive the service. The information can also be used to build statistics and monitor suspicious transactions, where a torn transaction was
provoked intentionally with the intention of committing fraud and the Card was
then not represented.

The remainder of this section focuses on the coordination that is needed to perform a transaction. The overall process is illustrated in Figure 2.10:

1.  Process M receives the ACT Signal from the Terminal.

2.  Process M starts Process P by sending it an ACT Signal to start polling for

cards as described in [EMV Book D].

3.  Process M requests Process D to display the READY message (through a

MSG Signal).

4.  Upon receipt of the Signal L1RSP(Card detected) from Process P, Process M

activates Process S by sending it an ACT(A or B) Signal, to indicate that this is the first attempt at the transaction. When Process S completes
successfully, it responds with an OUT Signal with the selected Combination
{AID – Kernel ID}, the File Control Information Template of the selected DF
Name, and the SW12 returned by the Card.

5.  Based on this information, Process M then configures Process K for the specific Transaction Type and AID, using a Kernel-specific dataset, and
sends it an ACT Signal containing transactional data (such as the Amount,
Authorized (Numeric) and the File Control Information Template received in the response to the SELECT command). When Process K completes, it
returns an OUT Signal to Process M, including the Outcome Parameter Set,
Discretionary Data, and Data Record, if any.


6.  Process M analyzes the 'Status' in Outcome Parameter Set and executes the instructions encoded in the other fields of the Outcome Parameter Set. As
required, Process M instructs Process P with the Signal STOP(CloseSession) to perform the removal sequence. It may also use a
STOP(CloseSessionCardCheck) Signal to prompt the cardholder to remove the Card if it is still in the field. Alternatively it may send an ACT Signal to
Process S to select the next application on the Card.

7.  Process M passes a subset of the Outcome Parameter Set, the Data Record,

and the Discretionary Data to the Terminal in the OUT Signal.

8.  If the transaction is processed online, the Reader should receive a MSG

Signal from the Terminal to indicate whether the transaction was approved or declined.

9.  Optionally, upon receipt of the STOP Signal, Process M ensures that the

Card is removed from the Reader. It sends a
STOP(CloseSessionCardCheck) Signal to Process P. When Process P returns an L1RSP(Card Removed) Signal, Process M acknowledges the
STOP Signal from the Terminal by sending it a STOP_ACK Signal.

10. If the Reader is configured in Autorun mode, Process M then reactivates the polling sequence (through an ACT Signal to Process P) and displays the
READY message by going back to step 2 above. Alternatively, it displays the
IDLE message by signalling Process D and goes dormant until it receives an
ACT Signal again (see step 1).


Figure 2.10—Process M


#### 2.3.6 Inter-Process Communication

Not illustrated in Figure 2.10 is the communication between the different processes.
As an example:

  Through CA Signals, Process S and Process K request Process P to pass

commands (C-APDUs) to the Card and get the Card response (R-APDU) back in an RA Signal. If no response is received from the Card or if the response
contains an error, Process P returns an L1RSP Signal, with an indication of the error.

  Through a MSG Signal, Process K requests Process D to update the display.

The inter-process communication is shown on the right hand side of Figure 2.11.

Figure 2.11—Inter-Process Communication


### 2.4  The Reader Database

As indicated in Figure 2.5, the Reader maintains a database that is divided into datasets.

A dataset can contain either persistent data or transient data:

  For a dataset that contains persistent data, its content persists over several

transactions.

  A dataset that contains transient data is created at the beginning of a transaction

as a copy of a dataset with persistent data and populated with transaction-specific data. Its content



is used to initialize one of the Processes,

  can be updated as part of transaction processing by the Process or as a

result of an ACT or DET5 Signal,

  does not persist beyond the transaction in progress.

An overview of the different persistent datasets is given in Figure 2.12, with additional details in Table 2.14.

5  Only for Process K


Figure 2.12—Reader Database – Persistent Datasets


TLVdatabaseTLVdatabaseKernelKernelRefundAID1AID2…AIDn-1AIDnKernel 1√Kernel 2√Kernel 3√√Kernel 4√Purchase with cashback-AID1AID2…AIDn-1AIDnKernel 1√Kernel 2√Kernel 3√√Kernel 4√Reader databaseProcess PProcess KProcess DOne data set per protocol configuration settingOne data set with the generic data and the transaction types supportedOne data set per supported languageProcess SOne data set per supported transaction typeOne set per AID and per supported transaction typePurchaseAID1AID2…AIDn-1AIDnKernel 1 √Kernel 2√Kernel 3√√Kernel 4√TLV DatabaseCA Public KeysCertification Revocation ListScratch PadKernel 1Kernel 2Kernel 3Kernel 4One setOne set per RIDProcess M


Table 2.14—Reader Databases

Process

Persistent

Transient

Process M  One dataset, including generic data and the

different transaction types supported.

Examples of generic data are Interface
Device Serial Number, Terminal Country
Code, Transaction Currency Code, and
Transaction Currency Exponent.

Examples of transaction types are purchase, purchase with cashback, and refund.

Process P  One or more datasets, one for each protocol configuration setting. Each dataset contains
(part of) the configuration settings as defined in Annex A of [EMV Book D].

A copy of one of the datasets, once the
polling loop has been decided.

Process D  Multiple datasets for Process D, one for each supported language. Each dataset
contains the message strings behind the message identifiers.

A copy of one of the datasets, once the
language has been selected.

Process S  Multiple datasets for Process S, one dataset per transaction type. Each dataset contains
a list of Combinations {AID – Kernel ID} – see Table 2.15.

A copy of the list of
Combinations relevant for the
selected transaction type.


Process

Persistent

Transient

Process K  Multiple Kernel-specific datasets for

Process K.

Each Kernel-specific dataset includes different subsets.

For Kernel 2, see Table 2.16.

A copy of (one or more subsets of) one
of the persistent
Kernel-specific datasets, relevant for
the selected transaction type and
AID.

This copy, in combination with
generic data and one or more persistent
data subsets, then constitutes the Kernel
database. More information on the
Kernel database is provided in section
3.3.

If the transaction type has not been indicated by the Terminal in the ACT Signal then a configurable default transaction type is used.

For Process S, a persistent dataset with the list of Combinations relevant for a specific transaction type can be represented as in Table 2.15. For this particular
example, the list of Combinations would be: {AID1 – Kernel 1}, {AID2 – Kernel 2},
{AID2 – Kernel 4}, …, {AIDn-1 – Kernel 3}, and {AIDn – Kernel 3}.

Table 2.15—Persistent Dataset Process S (per Transaction Type)

AID1

AID2

Transaction Type
…

AIDn-1

AIDn

√

Kernel 1

Kernel 2

Kernel 3

Kernel 4

√

√

√

√

For each entry marked ‘√’ in Table 2.15 (and per Transaction Type), there is a
Kernel-specific persistent dataset with values that differ per AID and Transaction
Type.


For Kernel 2, the persistent dataset consists of the subsets given in Table 2.16.
Updates to the datasets are exceptional and, except for the scratch pad, happen outside transaction processing.

Subset

The TLV
Database

Table 2.16—Persistent Dataset Kernel 2

Purpose

Contains the TLV-encoded data objects relevant to a transaction. The values of the TLV-encoded data objects do not
vary per transaction.

The list of CA public keys

Information linked to the CA public keys, including the index, modulus, and exponent.

CA public keys can be shared between AIDs that have the same
RID and sharing can be done across Kernels.

The Reader should be able to store the information for at least six keys per RID.

The
Certification
Revocation List

A list of Issuer Public Key Certificates that payment systems have revoked for each RID supported by the Kernel. Note that
as for the list of CA public keys, entries in the Certification
Revocation List may be shared between Kernels where Kernels support the same RID.

The scratch pad  This piece of memory can be used by the Kernel to store and

retrieve information across different transactions. The organization of this memory is Kernel-specific and the role of
Process M is limited to making the memory available to
Process K. It does not need to be non-volatile memory
(i.e. memory that holds its content without power being applied) and data of the scratch pad may be lost in case of power failure
of the Reader.

Kernel 2 may use it to store the Torn Transaction Log or to keep track of the number of (consecutive) torn transactions. When
used for this purpose, the torn transactions from cards with different AIDs can be grouped in a single Torn Transaction Log.


## 3 Reader Process K — Kernel Processing

### 3.1 Introduction

This chapter zooms in on the different features of Kernel 2.

Section 3.2 describes the configuration options of Kernel 2.

Section 3.3 gives an overview of the Kernel 2 database.

Sections 3.4 through 3.10 provide more details on the functionality of Kernel 2, as summarized in Table 3.1.

Function

Transaction modes

Table 3.1—Kernel Functionality

Comment

Section

The Kernel supports two transaction modes:

Section 3.4

  Mag-stripe mode, resulting in mag-stripe– like data to be submitted for authorization

  EMV mode, resulting in EMV-like data to be submitted for authorization and/or clearing

Data Exchange

The Kernel uses the Data Exchange mechanism as a means of communicating
directly with the Terminal.

Section 3.5

It allows the Kernel to send tagged data to and request data from the Terminal through the
DEK Signal.

It also allows the Terminal to exercise a level of control on the Reader through the DET Signal
by virtue of its ability to:

  update the Kernel database



request tagged data from the Kernel database

  have tagged data written to the Card


Function

Data storage

Recovery of torn transactions

Mobile CVM

Card balance reading

Comment

Data storage is an extension of the regular transaction flow such that the Card can be used
as a scratch pad or mini data store with simple write and read functionality.

Two types of data storage are supported for
EMV mode transactions:

  Standalone Data Storage (SDS)



Integrated Data Storage (IDS)

Data storage does not apply for mag-stripe mode transactions.

The customer may remove the Card from the field of a Reader before the transaction has
completed. If the Card is presented again, the
Kernel supports a mechanism to retrieve the missing data and provide a data record for
authorization and/or clearing.

Torn transaction recovery does not apply for mag-stripe mode transactions.

Transactions involving mobile phones are different from standard card transactions as the
phone can be used to authenticate the cardholder.

For this purpose, the Kernel distinguishes between a cardholder device that delegates the
CVM processing to the Terminal and a cardholder device that can perform cardholder
verification itself. For the latter, the Kernel applies a different Reader Contactless
Transaction Limit and it delegates the CVM processing to the cardholder device.

The Kernel is capable of recognizing a Card that offers access to its (offline) balance and
can read it before the transaction is completed, after the transaction is completed, or both. The
results are then made available to the Terminal and put on display.

Section

Section 3.6

Section 3.7

Section 3.8

Section 3.9


Function

Comment

Relay
Resistance
Protocol

The Kernel supports the Relay Resistance
Protocol to protect against relay attacks.

Section

Section 3.10

### 3.2  Kernel Configuration Options

Not all the features listed in Table 3.1 have to be activated in each deployment of
Kernel 2. Certain features can be deactivated through the Kernel configuration.

Kernel 2 supports seven configuration options.

The different configuration options are listed in Table 3.2, as well as the method to activate a particular option. If the condition for activation is not satisfied, the option is
de-activated.

Configuration
Options

IDS

EMV mode only

Mag-stripe mode only

Table 3.2—Kernel Configuration Options

Description

Activation

The Kernel supports
IDS.

Through the data object DS Requested
Operator ID and DSVN Term

If DS Requested Operator ID is present
(even with a length of zero) and DSVN
Term is present with a length different from zero, then IDS is supported.

Through the setting of 'Mag-stripe mode contactless transactions not supported' in
Kernel Configuration

Through the setting of 'EMV mode contactless transactions not supported' in
Kernel Configuration

The Kernel only supports the EMV
mode transaction flow and does not
support mag-stripe mode flow.

The Reader only supports the
mag-stripe mode transaction flow and
does not support the
EMV mode transaction flow.


Configuration
Options

Balance reading and
display

Torn transaction
recovery

On device cardholder
verification

Relay resistance
protocol

Description

Activation

If the Card indicates support for balance
reading, then the
Kernel may read the balance before or
after the GENERATE
AC and send the information to
Process D for display.

The Kernel tracks torn transactions and
tries to recover them
if transaction recovery is supported
by the Card.

Through the data objects Balance Read
Before Gen AC and Balance Read After
Gen AC.

If one or both of these tags is present
(with a length of zero), then the specified balance reading is supported.

Through the number of entries possible in the torn transaction log, indicated by the
value of data object Max Number of Torn
Transaction Log Records

If Max Number of Torn Transaction Log
Records is present and set to a value different from zero, then torn transaction
recovery is supported.

The Kernel supports on device cardholder
verification

Through the setting of 'On device cardholder verification supported' in
Kernel Configuration

The Kernel supports the relay resistance
protocol

Through the setting of 'Relay resistance protocol supported' in Kernel
Configuration

All the above configuration options for the Kernel are set at the level of the AID and the transaction type and are part of the TLV Database in the persistent dataset of
Kernel 2.


### 3.3  The Kernel Database

The Kernel database as introduced in section 2.4 is the list of data items used by the
Kernel during the processing of a transaction. Part of it may be held in volatile memory as its lifetime is limited to a single transaction.

When the Kernel processing starts, the Kernel database is already initiated with:

  The portion of the persistent dataset of Kernel 2 for a specific AID (or RID) that includes the list of CA public keys, the Certification Revocation List, and the
scratch pad (see Table 2.16);

  A transient copy of the TLV Database for a specific AID and transaction type (see

Table 2.16).

Within the TLV Database, entries may exist with zero length. A copy of the generic data is also included in the TLV Database. Figure 3.1 illustrates how the Kernel
database that drives the state machine is constructed from the persistent dataset and a transient copy of the TLV Database.

Figure 3.1—Kernel Database

Note that the Kernel database as it is initialized by Process M does not include
internal data objects of the Kernel, such as CVM Results or Terminal Verification
Results. These data objects are initialized by the Kernel itself.

In addition to the Kernel database, the Kernel receives transaction data items in the
ACT Signal. These data items originate from the (Terminal) ACT Signal and from the
OUT Signal of the application and Kernel selection process (Process S). These data items with their volatile values are added to the database as well.

During transaction processing, the Kernel may receive events from Process M, the
Card, and the Terminal. This input, together with the Kernel’s progression through the transaction processing, causes further updates to the Kernel database.


TLVdatabaseKernelKernelKernelProcess KTLV DatabaseCA Public KeysCertification Revocation ListScratch PadKernel 1Kernel 2Kernel 3Kernel 4 Transient copyKernel database, for a specific Kernel, AID, transaction type, and a specific transactionState 1State 3State 4Kernel database=Kernel 2Transient TLV DatabaseState 2


While performing a transaction, the Kernel ensures that updates to the Kernel database are done only by the authorized ‘source’ (origin) of the data item. For this
purpose, data items are put in different categories and the category determines the
Signal – and therefore source – that can update data objects within a category.

The different categories and corresponding Signals are illustrated in Table 3.3.

Table 3.3—Kernel Database Categories

Data Category

Signal

Terminal sourced data object – configuration data   n/a

Terminal sourced data object – transaction data

DET, ACT

Kernel defined value or internal data object

n/a

Card sourced data object

RA6

Value can only be changed as part of Kernel processing

6  The File Control Information Template is received in an ACT Signal but is treated as an RA

as that is how it was delivered to Process S.


### 3.4  Mag-Stripe Mode and EMV Mode

#### 3.4.1 Overall Transaction Flow

Upon receipt of an ACT Signal, the Kernel initiates the transaction on the Card through a GET PROCESSING OPTIONS command.

Based on the response from the Card, in particular the Application Interchange
Profile, the Kernel continues with either a mag-stripe mode or an EMV mode transaction. In both cases, the Kernel reads data record(s) from the Card (through
one or more READ RECORD commands). Then the Kernel requests the Card to generate a cryptogram, which is then included in the Data Record.

Once all the data from the Card, including the cryptogram, are retrieved, the Kernel indicates that the Card can be removed.

The Kernel completes the transaction by preparing the remainder of the Data
Record, the Outcome Parameter Set information, and Discretionary Data (as defined in [EMV Book A]). For an EMV mode transaction, the Data Record contains EMV-like
data; for a mag-stripe mode transaction, it contains mag-stripe–like data. The Kernel returns the above data to the main process (Process M) and this concludes the
transaction for the Kernel, which then terminates execution.

The remainder of this section highlights the difference in transaction flow between mag-stripe mode and EMV mode transactions.

#### 3.4.2  Mag-Stripe Mode

For a mag-stripe mode transaction, after the GET PROCESSING OPTIONS command, the Kernel continues with the following steps:

1.  It reads the data records from the Card, containing Track 1 Data and Track 2
Data, together with instruction on how to populate the discretionary data.

2.  It issues the COMPUTE CRYPTOGRAPHIC CHECKSUM command,

including Unpredictable Number (Numeric) to the Card, requesting the Card to return a CVC3 cryptogram, calculated over Unpredictable Number
(Numeric).

3.  It populates the Track 2 Data with the Unpredictable Number (Numeric), the

Application Transaction Counter, and CVC3 (Track2).

4.  If Track 1 Data is present, it populates the Track 1 Data with the

Unpredictable Number (Numeric), the Application Transaction Counter, and
CVC3 (Track1).


5.  It sets nUN equal to the (meaningful) length of the Unpredictable Number

(Numeric) and populates Track 2 Data and (if present) Track 1 Data with this value.

6.  It requests the transaction to be sent online.

#### 3.4.3 EMV Mode

For an EMV mode transaction, after the GET PROCESSING OPTIONS command, the Kernel continues with the following steps:

1.  It determines which form of Offline Data Authentication to perform.

2.  It reads the data records of the Card (using READ RECORD commands). If the same transaction involving the same Card is recognized in the Kernel’s
internal log of torn transactions, then an attempt is made to recover the transaction – see section 3.7.

3.  It performs Terminal Risk Management and Terminal Action Analysis, and

selects a cardholder verification method for the transaction.

4.  It requests an Application Cryptogram from the Card by issuing a GENERATE

AC command. If a response is not received from the Card, the Kernel considers the transaction as “torn”, and stores the transaction details in its
internal log of torn transactions, before terminating – see section 3.7.

5.  It performs Offline Data Authentication as appropriate.


### 3.5  Data Exchange

#### 3.5.1 Introduction

Terminal and Kernel can communicate through the Data Exchange mechanism.

The Kernel can send tagged data to and request data from the Terminal through the
DEK Signal.

The Terminal can control the Kernel through the DET Signal by virtue of its ability to:

  update the current transaction database of the Kernel



request tagged data from the Kernel or from the Card

  manage the transaction flow pace by withholding necessary data (so that the
Kernel asks for it) or providing these data earlier than needed to avoid delays.

#### 3.5.2 Sending Data

As part of its configuration or through an ACT or DET Signal, the Kernel has a data object (Tags To Read) containing the tags (and lengths) of the data objects to be
sent to the Terminal. If a tag refers to card data, this data is retrieved through READ
RECORD commands – as part of reading the records listed in the Application File
Locator – or through a GET DATA command7. Note that this list excludes the IDS data which is sent automatically if IDS is activated in the Kernel.

When the Kernel has completed the (currently outstanding) requests from the
Terminal, it sends the data to the Terminal via a DEK Signal.

The information in the DEK Signal may trigger the Terminal to send another list of data to read (DET Signal). This list is then appended to the original list and may
result in another set of GET DATA commands if the request includes tags referring to card data.

The Kernel uses a buffer, called Tags To Read Yet, to accumulate the different read requests included in Tags To Read.

Data To Send is another buffer, accumulating the multiple data that the Kernel has
for the Terminal. It is populated with TLV data retrieved in response to Tags To Read
Yet processing.

The process continues until all records have been read and there are no more data objects in the list that need to be read using a GET DATA command.

7  The Kernel has a list of data objects that are read using GET DATA; all other data objects are read using READ RECORD commands. Note that no files or records other than those
listed in the Application File Locator are read.


#### 3.5.3 Requesting Data

If one of the following data objects is present in the Kernel database with the length of the value field set to zero, then the Kernel sends a DEK Signal to request the
value of the data object:

  Tags To Read

  Tags To Write Before Gen AC

  Tags To Write After Gen AC

  Proceed To First Write Flag

The last three data objects are relevant for data storage and are discussed in section 3.6.

In more general terms, the Kernel applies the following rules for Terminal sourced data objects (as opposed to Kernel and Card sourced data objects):

1.  If the Kernel database contains a Terminal sourced data object that has

length of zero and if this data object is needed during the transaction, then the
Kernel requests this data object in a DEK Signal by including its tag in Data
Needed.

The data object can be needed during the transaction for two reasons:

  The Kernel needs it for its own processing, e.g. Amount, Authorized

(Numeric).

  The Card requests it in a DOL, e.g. Merchant Custom Data.

2.  If the data object is not present in the Kernel database, it is not requested

from the Terminal. This condition applies only if the Kernel does not need this data object for its own processing. When this data object is requested by the
Card in a DOL, it is zero filled in the data of the corresponding command.

3.  If the data object is present with length different from zero, it is not requested from the Terminal. It is sent to the Card when requested in a DOL and normal
padding and truncation rules apply.

By putting a Terminal sourced data object or one or more of the data objects listed above in the database with a zero length, the Terminal deliberately withholds the
data so that the Kernel specifically asks for it, thereby giving the Terminal the ability to pace the transaction flow and change the value of transaction data, based on
information received during the transaction flow.

As indicated above, the Kernel uses a buffer, called Data Needed, to accumulate tags that the Kernel needs from the Terminal. It is populated with a list of tags. In a
similar manner, if IDS is being used, the Kernel uses DEK Signals to request the data that it needs to complete the transaction.


The Terminal may send multiple DET Signals, each DET Signal containing a Tags To
Write Before Gen AC or Tags To Write After Gen AC data object. The Kernel manages these DET Signals through two buffers: Tags To Write Yet Before Gen AC
and Tags To Write Yet After Gen AC. These buffers are used to accumulate the TLV data objects included in Tags To Write Before Gen AC tag and Tags To Write After
Gen AC tag respectively.


### 3.6  Data Storage

#### 3.6.1 Introduction

Data storage is an extension of the regular EMV mode transaction flow such that the
Card can be used as a scratch pad or mini data store with simple write and read functionality. Data storage does not apply for mag-stripe mode transactions.

Two types of data storage are possible: Standalone Data Storage (SDS) or
Integrated Data Storage (IDS).

The following characteristics are common to both types of data storage:

1.  They rely on the Data Exchange mechanism as described in section 3.5 and

without this mechanism, data storage cannot be supported.

2.  All data are read from the Card before any data are written. To make sure the reading process is completed and that the Terminal has received all required
data, the Kernel checks whether it can move to the writing stage.

This check is referred to as the “chokepoint” and uses the Proceed To First
Write Flag data object, as introduced in section 3.5.3.

The Proceed To First Write Flag may take one of the following values:

  When Proceed To First Write Flag is absent, the Kernel can move to the

writing phase of the transaction.

  When Proceed To First Write Flag has length zero, the Kernel requests a value for the Proceed To First Write Flag from the Terminal. It waits until
the Terminal provides this value before moving to the writing phase.

  When Proceed To First Write Flag has value zero, the Kernel waits until the Terminal provides a value different from zero before moving to the
writing phase.

  When Proceed To First Write Flag has a value different from zero, the

Kernel can move to the writing phase of the transaction.

The Kernel may support one or both data storage methods and is configured accordingly. However, the use of data storage by the Kernel in a given transaction is
conditional on the Card’s indication of support for data storage. The Card support for
SDS and IDS is indicated in the response to the SELECT AID command. The File
Control Information Template may contain the Application Capabilities Information data object which, if present, indicates the support provided for SDS and IDS.


#### 3.6.2 Standalone Data Storage

SDS uses dedicated commands (GET DATA, PUT DATA) for explicit reading and writing of data. It introduces a range of payment system tags ('9F70' to '9F79') for the
reading and writing of non-payment data, so that they can be included in Tags To
Read, Tags To Write Before Gen AC, or Tags To Write After Gen AC (see section 3.5). The whole range is freely readable using the GET DATA command.

Writing is done using a PUT DATA command without secure messaging, for tags
'9F75' to '9F79'. Writing to the tags '9F70' to '9F74' requires secure messaging and is outside the scope of this specification.

The length of the data is variable. The maximum length is implementation specific, and is between 32 and 192 bytes. If present, the Application Capabilities Information
from the Card indicates the configuration of the SDS tags. The relevant coding is described in the data dictionary (Annex A).

Writing can be done before and after the GENERATE AC, hence two lists to distinguish between data objects to be written to the Card before and those to be
written afterwards. This distinction is indicated by the list names: Tags To Write
Before Gen AC and Tags To Write After Gen AC.

Each list is TLV coded, containing Tag, Length as well as Value of the data to write.
The lists may be part of the Kernel configuration, or may be communicated to the
Kernel during the transaction using Data Exchanges, via a DET Signal.

Once the Kernel has the go-ahead to move to writing, it may send one or more PUT
DATA commands to the Card, each command containing one data object from the first list (Tags To Write Before Gen AC) and in the order as they are in this list. Once
all data from this first list are sent to the Card, the Kernel sends the GENERATE AC command.

After the GENERATE AC command, the Kernel then repeats this process for the second list (Tags To Write After Gen AC).


#### 3.6.3 Integrated Data Storage

IDS builds the reading and writing functions into existing payment commands (GET
PROCESSING OPTIONS and GENERATE AC). The command-response sequence exchanged between the Card and Kernel is therefore unchanged from a normal
purchase transaction. It also addresses the security mechanisms of those exchanges.

This section describes the overall transaction flow and the security design.

IDS: Overall Transaction Flow

Support for IDS in the transaction flow can be summarized as follows:

1.  Process S selects the application. If the Card supports IDS, this is indicated in the Card’s response and the PDOL includes the tag of the operator identifier.
The Card’s response is included in the ACT Signal activating the Kernel, and is therefore part of the current transaction database of the Kernel.

2.  The operator’s slot is selected through the inclusion of the operator identifier in the GET PROCESSING OPTIONS command data as part of the PDOL
Related Data.

3.  If a slot is currently present for this identifier, the Card returns the contents of the slot in its response to the GET PROCESSING OPTIONS command
together with slot management data. If it is not present, the Card indicates whether a new slot is available for allocation to this identifier. As well as the
normal Application Interchange Profile and Application File Locator data objects, the GET PROCESSING OPTIONS response (using Format 2)
returns8, if available, the following:





the non-payment data (DS ODS Card)

the type of data (DS Slot Management Control)

  a hash of the transaction context calculated by the Card when data was

written to the Card in a previous transaction (DS Summary 1)

  an indication of which type of data (volatile or permanent) may be stored

(DS Slot Availability)

8  Although not relevant to the reading of the data, note that the GET PROCESSING

OPTIONS response also includes a card challenge (DS Unpredictable Number). This is part of the IDS security mechanism.


4.  The information on the slot data is passed to the Terminal (DEK Signal), which can then decide to update the data or allocate a new slot, as
appropriate for the particular transaction. The Terminal passes this information to the Kernel (DET Signal) and the Kernel sends the new data to
the Card appended to the end of the CDOL1 data in the GENERATE AC command.

For this purpose, the Card supports a (single) DSDOL, applicable for the
GENERATE AC command. DSDOL is read through the READ RECORD command, in a record present in the Application File Locator. The Kernel
appends the (non-payment data) data objects listed in the DSDOL in the order as indicated in the DSDOL and with the lengths as indicated in DSDOL
(except for the last element which may be shorter). Except for the last tag in
DSDOL, all tags are handled according to the rules specified in section 5.4 of
[EMV Book 3]. The last tag indicated in DSDOL is appended with the length
defined in the TLV Database and no padding is applied if the length specified in the DSDOL entry is greater than the actual length of the data object in the
Kernel database.

The data objects that are included in the DSDOL tags list are:

  The type of data (DS ODS Info)

  The result of a one-way function, to set a new access control (DS Digest

H)

  The input to a one-way function, to get access control (DS Input (Card))

  The non-payment data envelope (DS ODS Term)

5.  Including the additional data in the GENERATE AC command may influence the outcome of the transaction and does not automatically result in a data
update or a slot allocation. Whether data will be written to the Card and the outcome of the transaction depends on four elements:

  The type of application cryptogram (i.e. TC, ARQC, or AAC) proposed by

the Terminal in the DS AC Type

  The type of application cryptogram resulting from the Kernel (Terminal)

risk management and action analysis, indicated in AC Type

  The settings in DS ODS Info For Reader sent by the Terminal

  The type of Application Cryptogram generated by the Card, as reported in

Cryptogram Information Data – see step 6


The algorithm is described below and assumes there is an order amongst the different application cryptograms TC, ARQC, and AAC, with TC being the
highest and AAC being the lowest (i.e. TC > ARQC > AAC). The algorithm is as follows:

The Kernel compares its AC Type to the Terminal’s DS AC Type.



If the Kernel AC Type is higher, then the Kernel sets its AC Type equal to the DS AC Type, and the Kernel includes the IDS data in the GENERATE
AC command data. For example, if the Terminal requests an ARQC in
DS AC Type and the Kernel’s risk management decision results in a TC in
AC Type, then the Kernel sets its AC Type to ARQC, which is lower.



If the Kernel AC Type is lower, then:



If DS ODS Info For Reader indicates that the IDS data can be used for
AC Type, then the Kernel includes the IDS data in the GENERATE AC command data.

  Otherwise:



If DS ODS Info For Reader indicates that the transaction may continue without IDS data in the GENERATE AC command data
then the Kernel sends the GENERATE AC without IDS data.

  Otherwise, the Kernel terminates the transaction and returns an

OUT Signal.

6.  If the IDS data are included in GENERATE AC command data, then the Card may or may not write the data. If the data is written, then the Card confirms to
the Kernel that the slot has been allocated and that the new data has been updated. If there is an error with the data or if the type of Application
Cryptogram generated by the Card is different from that requested by the
Kernel, then the Card does not store the data. In any case, the Card response includes an authenticated hash of the transaction context of the initial data
read (DS Summary 2) as well as a hash of the transaction context of the resulting data (DS Summary 3).

7.  If the response to the GENERATE AC command indicates that the data were not written, the Kernel checks DS ODS Info For Reader on whether the
transaction should be continued or not.


IDS: Security Design

The security design is based on the following assumptions and mechanisms.

Assumptions

The service is provided based on the data read (DS ODS Card) and is conditional on the data being authentic. If the data cannot be authenticated, then the service will not
be provided.

The Terminal has a cryptographic method to add a MAC to the data that it stores in the data written to the Card to ensure that a third party has not tampered with the
data.

If the Terminal wants to protect the data against skimming and replay, the operator uses the security mechanisms as proposed in this specification.

Mechanisms

The security is built on a combination of the proprietary mechanisms implemented in the Terminal, hashes over the transaction data – called Summaries – and strong
offline card authentication using public key cryptography.

The basic principle behind the Summaries is illustrated in Figure 3.2.

Figure 3.2—Summaries – Basic Principle


There is a Summary for the data read and for the data written.

The Summary is a data item that is:

  Computed independently by both the Card (= DS Summary 3) and the Terminal

at each write operation

  Computed as a one-way function on the identity of the Card and transaction

critical data

  Used by the Terminal as input into the (proprietary) security mechanism for

protecting its data (= DS ODS Term)

  Returned by the Card to the Terminal next time the data is read (= DS ODS Card,

DS Summary 1)



Included in the CDA signature of the transaction to authenticate the Summaries

Because DS Summary 1 is returned outside of the CDA signature (and therefore not authenticated), the Card returns the data object in the CDA signature as well, where
it is then referred to as DS Summary 2.

DS ODS Card and DS Summary 1 (as well as other data) are returned by the Card and passed to the Terminal. The Terminal validates the authenticity and integrity of
DS ODS Card, using a proprietary mechanism in combination with DS Summary 1.

Assuming that DS Summary 1 is authentic (which will be confirmed through DS
Summary 2), the Terminal calculates a Summary over the new transaction data and updates DS ODS Card, which then becomes DS ODS Term. DS ODS Term is sent
to the Kernel, which passes it on to the Card.

If the Card updates the slot data with DS ODS Term, it calculates a new Summary, taking the existing Summary as input, and stores this new Summary with the slot
data. If for some reason the slot data are not updated, no new Summary is calculated and the Summary stored with the slot data does not change.

The Summary stored with the slot data is returned by the Card as DS Summary 3.

For the Kernel it is simple to see whether the slot update was successful or not:  If the value of DS Summary 3 is different from the value of DS Summary 1 (and hence
DS Summary 2), then the slot data has been updated.

Wedge attacks are detected as both the Card and Reader independently hash critical data into these Summaries. Both of the Summaries calculated by the Card (DS
Summary 2 and DS Summary 3) are included in the CDA signature as part of the
ICC Dynamic Data. The Kernel will detect tampering with the communication between Terminal and Card when it compares DS Summary 2 with DS Summary 1
and DS Summary 3 with DS Summary 2.


Copying and cloning is prevented through inclusion of an authenticated Card identifier (DS ID) and a Card challenge (DS Unpredictable Number) in the Summary,
in combination with the operator’s proprietary mechanism for generating a MAC from the data.

For write control, the security is built on a one-way function. At personalization, the
Card stores the result of a one-way function over the DS Input (Card) data item, which must match the digest that protects the write access to the slot in the Card.
Together with the new data, the Terminal provides a new digest (DS Digest H) to fit the newly written data (DS ODS Term).


### 3.7  Torn Transaction Recovery

#### 3.7.1 Introduction

The customer may remove the Card from the field of a Reader before the transaction has completed. The generic term used for this is “tearing”, resulting in a “torn
transaction”. In case of a torn transaction, the Kernel invites the cardholder to present the Card again.

If the Card maintains an offline balance (for example if the Card implements a prepaid or preauthorized product), this balance may have been decremented and a
second presentment should not decrement the balance again.

In a similar manner, data read from the Card may have been updated and written to the Card. Presenting the Card again should not cause another update to occur.

For this reason, a new mechanism has been specified that allows the data from a torn transaction to be recovered without impacting the counters on the Card or the
data written to the Card.

#### 3.7.2 Recovery Mechanism

The principle of transaction recovery is simple; if the Kernel failed to receive a response to a GENERATE AC command, it may ask for it again with the RECOVER
AC command. If the Card had not advanced so far in its transaction as to update its counters and create the response, then it responds by telling the Kernel that it cannot
recover (there is nothing to recover) and a new transaction may safely be performed.
This new transaction does not require starting the complete transaction again; the
Kernel may continue with the GENERATE AC command.

In order to perform transaction recovery, the Kernel maintains:

  a Torn Transaction Log (for each AID or set of AIDs), stored in the scratch pad

(see section 2.4), and

  an indication of the depth of the log file (Max Number of Torn Transaction Log

Records) provided by the Reader.

In combination with Process M, the Kernel implements specific functionality to maintain the Torn Transaction Log, including protection against unauthorized access
and periodic house-keeping to purge old entries.

Support for transaction recovery by the Kernel is indicated by Max Number of Torn
Transaction Log Records. In most cases, the Max Number of Torn Transaction Log
Records can be set to one; for specialized, high-throughput Readers, it can be set to a small number such as two or three.


Support for transaction recovery by the Card is indicated by the presence, with a length greater than zero, of the DRDOL. Absence of the DRDOL, or the presence of
a zero-length DRDOL,  indicates that the Card does not support the RECOVER AC command. In this case, an entry in the Torn Transaction Log is not created and if the
Card is presented again, the Kernel continues as if it were a new transaction.

#### 3.7.3 Transaction Flow

The normal transaction flow is modified in three ways:







logging a torn transaction,

identifying a torn transaction, and

recovering a torn transaction.

Logging a Torn Transaction

The starting state is an empty list of torn transactions. There are two conditions to be fulfilled for a torn transaction to be logged:

  The Card data includes the DRDOL, with a length greater than zero.

  A tear occurs during the GENERATE AC command.

If the transaction fails due to a timeout, transmission, or protocol error in the
GENERATE AC command and the Card data includes a DRDOL, with a length greater than zero, then a new record is added to the Torn Transaction Log. This
record includes the Application PAN and the Application PAN Sequence Number, as well as other transaction data including that indicated by CDOL1 and DRDOL. If
adding this new record to the log means that an old record is displaced, then the old record is sent to the Terminal (as part of the Discretionary Data in an OUT Signal).

Identifying a Torn Transaction

When the records have been read from the Card and the Application PAN and
Application PAN Sequence Number are known, the Kernel checks the Torn
Transaction Log for a matching entry (i.e. an entry with the same PAN and PAN
Sequence Number).

If there is a matching entry, transaction recovery is attempted by sending a
RECOVER AC command to the Card. Otherwise, the Kernel simply continues with normal transaction processing.

If recovery of a previous transaction was attempted but failed, then the Kernel continues with normal transaction processing at the same point.


Recovering a Torn Transaction

The Kernel populates the RECOVER AC command data with the data identified by the Card in its DRDOL, following the rules that apply for any DOL.

Recovery is done using the following steps:

1.  From the Torn Transaction Log, together with the other data listed in DRDOL,

the Kernel recovers the DRDOL Related Data for the torn transaction recovery attempt and sends a RECOVER AC command to the Card.

2.  If the RECOVER AC command times out or if there is a protocol error, then

another recovery may be attempted.

3.  If however a response is obtained with SW1SW2 = '9000', this is then a

confirmation that the Card had processed the GENERATE AC command in the torn transaction. In this case, the Kernel restores the transaction context
from the Torn Transaction Log and processing continues as per a response to a GENERATE AC command, with the additional step of removing the entry
from the Torn Transaction Log.

4.  A response with SW12 ≠ '9000' indicates that the Card had not processed the

GENERATE AC command in the torn transaction. The Kernel sends a
GENERATE AC command. If there is a valid response to this GENERATE AC command (other than timeout or protocol error) then the entry is removed
from the Torn Transaction Log and a consistency check9 is performed. If the consistency check fails, or if the response to the GENERATE AC command is
not valid, then no new entry is created in the Torn Transaction Log.

9  If the value of DS Summary 1 of the torn transaction (i.e. DS Summary 1 received in the
GET PROCESSING OPTIONS of the torn transaction) does not match DS Summary 1 of the current transaction, then this is an error.


### 3.8  Mobile Transactions

#### 3.8.1 Introduction

Transactions involving mobile phones are different from standard card transactions as the phone can be used to authenticate the cardholder.

For this purpose, the Kernel is able to distinguish between a cardholder device that delegates the CVM processing to the Terminal and a cardholder device that can
perform cardholder verification itself. For ease of reference, the latter are often referred to as phones, as this is the most common form factor that supports this
functionality. Yet, the distinction between the two types of devices is independent of the form factor and is based on the Application Interchange Profile.

If the Kernel is configured not to support on device cardholder verification or if the cardholder device does not indicate support for on device cardholder verification,
then the Kernel performs CVM processing based on the CVM List for an EMV mode transaction, and delegates the CVM processing to the Terminal for a mag-stripe
mode transaction.

If on device cardholder verification is supported by both the Kernel and the cardholder device, then the Kernel delegates the CVM processing to the phone and
ignores the CVM List, if present. The Kernel proceeds as follows:





It sets the Reader Contactless Transaction Limit to the applicable limit for phones.

If the transaction amount exceeds the Reader CVM Required Limit, then the
Kernel informs the phone that the transaction amount exceeds the Reader CVM
Required Limit, expecting the phone to perform CVM processing.

#### 3.8.2  Mobile Mag-Stripe Mode Transactions

For the support of mobile mag-stripe mode transactions, the Kernel has two mobile specific data objects:

1.  The Mobile Support Indicator, indicating that the Kernel supports mobile and

that a particular transaction requires CVM

2.  A Reader Contactless Transaction Limit (On–device CVM) for phones (as

opposed to a Reader Contactless Transaction Limit (No On–device CVM) for cards)


The Kernel also recognizes one additional Card data object, the POS Cardholder
Interaction Information. When returned by the Card, the POS Cardholder Interaction
Information indicates whether:

  On-device cardholder verification has been completed successfully.

  The context is conflicting, meaning the cardholder device detected a discrepancy between the data used for a first tap and the data used for a second tap, the first
and second tap being both part of the same transaction.

  The application is activated, and if not, how to remedy this and activate the

application.

  A button push or On-device cardholder verification (e.g. PIN entry) is required.

  The limits are exceeded or not.

The Kernel checks the Amount, Authorized (Numeric) against the Reader
Contactless Transaction Limit and returns an OUT Signal if the transaction amount is greater than this limit. The OUT Signal includes a Status value of Select Next, to
request that the next AID from the candidate list should be selected.

The Kernel then checks whether the transaction amount exceeds the Reader CVM
Required Limit and, if so, updates the Mobile Support Indicator accordingly.

The Mobile Support Indicator is then included in the data of the COMPUTE
CRYPTOGRAPHIC CHECKSUM command, as part of the data requested in the
UDOL.

The response to the COMPUTE CRYPTOGRAPHIC CHECKSUM command includes dynamic CVC3 (Track2) and the POS Cardholder Interaction Information
indicates that CVM has been performed.

For step 5 of section 3.4.2, the Kernel uses a different value for nUN. The Kernel offsets the (meaningful) length of the Unpredictable Number (Numeric) by 5 (i.e. nUN
+ 5) and uses it to populate Track 2 Data and (if present) Track 1 Data.

Offsetting nUN informs the issuer that CVM was required for this transaction and that
CVM processing was delegated to the phone. The issuer verifies whether the CVM processing was correct by checking the correctness of the CVC3 data.

If the COMPUTE CRYPTOGRAPHIC CHECKSUM does not return the CVC3
(Track2) data object, the transaction is declined and the Reader uses POS
Cardholder Interaction Information to inform the customer of the corrective action to take.


#### 3.8.3  Mobile EMV Mode Transactions

For the support of mobile EMV mode transactions, the Kernel uses the Reader
Contactless Transaction Limit for phones, the Kernel Configuration and the POS
Cardholder Interaction Information as they were introduced in section 3.8.2.

As for a mobile mag-stripe mode transaction, the Kernel checks the Application
Interchange Profile and Kernel Configuration data objects and sets the Reader
Contactless Transaction Limit either equal to the value for phones or to the value used for cards.

If a device identifies itself as one that defers cardholder verification to the device,
then CDA is to be used in the GENERATE AC command to avoid fraud.

The Kernel checks the Amount, Authorized (Numeric) against the Reader
Contactless Transaction Limit and returns an OUT Signal if the transaction amount is greater than this limit. The OUT Signal includes a Status value of Select Next, to
request that the next AID from the candidate list should be selected.

The Kernel then checks the transaction amount against the Reader CVM Required
Limit.

If the transaction amount is equal to or below the Reader CVM Required Limit, then cardholder verification is not required. If the transaction amount is greater than the
limit, then the Kernel sets the CVM Results to indicate that on-device cardholder verification was performed (by the ICC) successfully.

The CVM Results are included in the GENERATE AC command, as part of the data requested by CDOL1.

Once the response to the GENERATE AC command has been received, the Kernel performs offline card authentication.

The response to the GENERATE AC may include the POS Cardholder Interaction
Information. The Kernel uses this in the case of a decline, to inform the customer to take corrective action.


### 3.9  Balance Reading

#### 3.9.1 Introduction

A Card may have an offline balance, and some products require the balance to be read and made available to the customer, either on a receipt or on a display. Not all
cards support balance reading and those that do explicitly indicate it in the
Application Capabilities Information.

#### 3.9.2 Reading

If balance reading is required as a configuration option then Balance Read Before
Gen AC or Balance Read After Gen AC or both are present in the Kernel database.
Note that if the data item is not zero length on initialization, the initial value will be
overwritten when the actual balance is read from the card. These tags may also be included on a per transaction basis as part of the Kernel activation (ACT Signal) or
using the Data Exchange mechanism (DEK/DET).

If balance reading is not required, both tags are absent from the Kernel database for the duration of the transaction.

#### 3.9.3 Display and Receipt

If the Balance Read After Gen AC is successfully read and the transaction is approved offline, then it is included in the User Interface Request Data in the OUT
Signal to be acted upon as the outcome is processed.

If both Balance Read Before Gen AC and Balance Read After Gen AC are present in the Kernel database, then both data objects will be included in the Discretionary Data
but only one balance will be displayed and this will be Balance Read After Gen AC, assuming that it was read without error.


### 3.10  Relay Resistance Protocol

#### 3.10.1 Introduction

A relay attack is where a fraudulent terminal is used to mislead an unsuspecting cardholder into transacting, where the actual transaction is relayed via a fraudulent
Card (or simulator) to the authentic terminal of an unsuspecting merchant. It may also be that a fraudulent reader is used without the cardholder being aware of the
transaction.

#### 3.10.2  Protocol

The relay resistance protocol works as follows:

1.  A bit in Application Interchange Profile is used to tell the Reader that the Card supports the relay resistance protocol.  A bit in Kernel Configuration is used to
configure the support of the relay resistance protocol by the Reader.

2.  The Reader invokes the relay resistance protocol if both the Card and Reader

support it.  In this case it sends a timed C-APDU (EXCHANGE RELAY
RESISTANCE DATA) to the Card with a random number (Terminal Relay
Resistance Entropy).  The Card responds with a random number (Device Relay
Resistance Entropy) and timing estimates (Min Time For Processing Relay
Resistance APDU, Max Time For Processing Relay Resistance APDU and
Device Estimated Transmission Time For Relay Resistance R-APDU).

3.  If the timings determined by the Reader exceed the maximum limit computed, the
Reader will try again in case there was a communication error or in case other processing on the device interrupted the EXCHANGE RELAY RESISTANCE
DATA command processing.  The Reader will execute up to two retries.

4.  Terminal Verification Results are used to permit the Reader to be configured

through the Terminal Action Codes to decline or send transactions online in the event that timings are outside the limits computed.

5.  The relay resistance protocol relies on CDA.  The timings returned by the Card in the EXCHANGE RELAY RESISTANCE DATA are also included in the Signed
Dynamic Application Data returned in the response to the GENERATE AC command.
If a transaction is completed without CDA, then the Reader cannot trust the outcome of the relay resistance protocol.  In case the transaction is not declined
offline, additional data is included in the online message (in Track 2 Equivalent
Data) so that the issuer host may perform the checks.

6.  The Terminal Relay Resistance Entropy is the same as the Unpredictable

Number.  In the event of retries, new values for the Unpredictable Number are computed.


7.  The Reader considers a transaction OK if the processing time determined from

the measured time is within the window stated by the Card (i.e. Max Time For
Processing Relay Resistance APDU and Min Time For Processing Relay
Resistance APDU)  In addition some tolerance is given by the reader in the form of a grace period below and above the window defined by the Card (Minimum
Relay Resistance Grace Period and Maximum Relay Resistance Grace Period).
The Reader has an accuracy threshold (Relay Resistance Accuracy Threshold) that indicates whether the measured time is greater than a reader permitted limit.
Another accuracy threshold (Relay Resistance Transmission Time Mismatch
Threshold) considers the mismatch of the Card communication time.


## 4 Data Organization

This chapter defines the data organization of the Kernel. The following topics are included: TLV Database, Working Variables, List Handling, Torn Transaction Log, Configuration Data, Lists of Data Objects in OUT, and Data Object Format.

### 4.1 TLV Database

#### 4.1.1 Principles

The Kernel maintains a TLV Database to store all the TLV encoded data objects.

This TLV Database is instantiated at the time of instantiation of the Kernel with an initial set of data objects. This is a copy of the persistent Kernel-specific dataset that
is relevant for the selected transaction type and AID. It will be updated during the processing of the transaction.

The TLV Database is updated using information received from a number of sources:
at start-up from the Reader, with data from the Card, with data from the Terminal, and with data that results from the Kernel’s own processing.

A data object is known by the Kernel if its tag is listed in the data dictionary of Annex
A. Other data objects with proprietary tags not listed in the data dictionary may be present in the database at the time of instantiation.

A data object is considered to be present if its tag appears in the TLV Database
(length may be zero).

A data object is empty if it is present and its length is zero. A data object is not empty
if it is present and its length is greater than zero.

Data objects in the TLV Database have a name, a tag, a length, and a value; for example:

Name:

Tag:

Length:

Value:

Amount, Authorized (Numeric)

'9F02'


'000000002345'

The index to access data objects in the TLV Database is the tag. The list of tags known by the Kernel is fixed and is defined by the tags of the TLV encoded data
objects in the data dictionary.

The name of the TLV encoded data object is also used to represent the value field.
The following example initializes the value field of the Terminal Verification Results to zero:

Terminal Verification Results  := '0000000000'



#### 4.1.2 Access Conditions

Data objects in the TLV Database are assigned access conditions as described in
Table 4.1.

Access
Condition

ACT/DET

RA

Table 4.1—Access Conditions

Description

These data objects are transaction related data objects sent to the
Kernel by the Terminal with the ACT and DET Signals. They may also be present in the TLV Database when the Kernel is
instantiated.

Proprietary data objects (i.e. data objects with tags not listed in the data dictionary of Annex A) can be updated with the ACT and DET
Signals if, and only if, their length at instantiation is different from zero.

These data objects are transaction related data objects sent to the
Kernel by the Card with the RA Signal. Proprietary data objects can be updated with the RA Signal if, and only if, their length at
instantiation is equal to zero.

An exception is data objects contained in the File Control
Information Template which are passed to the Kernel with the ACT
Signal, but which have the RA access condition assigned.

K

All data objects in the TLV Database can be updated by the Kernel.
Every data object has the K (Kernel) access condition assigned.

All data objects can be read by the Card (via a DOL) and by the Terminal (via Tags
To Read).



#### 4.1.3 Services


Services available to interrogate and manipulate the TLV Database are the following:

Boolean  IsKnown(T)

Returns TRUE if tag T is defined in the data dictionary of the Kernel as defined in
Annex A.

Boolean  IsPresent(T)

Returns TRUE if the TLV Database includes a data object with tag T.

Note that the length of the data object may be zero.

Note also that proprietary data objects that are not known can be present if they
have been provided in the TLV Database at Kernel instantiation. In this case the
IsKnown() service returns FALSE and the IsPresent() service returns TRUE.

Boolean  IsNotPresent(T)

Returns TRUE if the TLV Database does not include a data object with tag T.

Boolean  IsNotEmpty(T)

Returns TRUE if all of the following are true:

  The TLV Database includes a data object with tag T.

  The length of the data object is different from zero.

Boolean  IsEmpty(T)

Returns TRUE if all the following are true:

  The TLV Database includes a data object with tag T.

  The length of the data object is zero.

T  TagOf(DataObjectName)

Returns the tag of the data object with name DataObjectName.

Initialize(T)

Initializes the data object with tag T with a zero length. After initialization the data
object is present in the TLV Database.

DataObject  GetTLV(T)

Retrieves the TLV encoded data object with tag T from the TLV Database.
Returns NULL if the TLV Database does not include a data object with tag T.


### 4.1 TLV Database

Length  GetLength(T)

Retrieves from the TLV Database the length in bytes of the data object with tag T.
Returns NULL if the TLV Database does not include a data object with tag T.

Boolean  ParseAndStoreCardResponse(TLV String)

TLV Encoding Error := FALSE

Parse TLV String according the Basic Encoding Rules in [ISO/IEC 8825-1] and set TLV Encoding Error to TRUE if parsing error.

If TLV String is not a single constructed or primitive data object then set TLV
Encoding Error to TRUE.

IF  [TLV Encoding Error]
THEN

Return FALSE

ELSE

FOR every primitive TLV in TLV String
{

IF [NOT (IsKnown(T) AND

class of T is Private class10 AND
NOT update conditions of T include RA Signal )]

THEN
IF
THEN
IF

[IsKnown(T)]

[(IsNotPresent(T) OR IsEmpty(T))
AND update conditions of T include RA Signal
AND
L is within the range specified by Length field of the data object with tag T in the data dictionary in Annex A
AND
TLV is included in the correct template (if any) within
TLV String11
]

THEN

10 As defined in Annex B of [EMV Book 3], the tag is Private class if bits b7 and b8 of the first

byte of the tag are both set to 1b.

11 Data objects must be included in the correct template as indicated in the data dictionary in
Annex A. Data objects for which no template is indicated ("–") must not be returned in a template from the card.


### 4.1 TLV Database


Store LV in the TLV Database for tag T

ELSE

Return FALSE

ENDIF

ELSE
IF
THEN
IF

[IsPresent(T)]

[IsEmpty(T) AND update conditions of T include RA
Signal]

Store LV in the TLV Database for tag T

THEN

ELSE

Return FALSE

ENDIF

ENDIF

ENDIF

ENDIF

}
Return TRUE

ENDIF


### 4.1 TLV Database

UpdateWithDetData(Terminal Sent Data)

Copies all incoming data (Terminal Sent Data) to the Kernel TLV Database if update conditions allow.

Note that individual data objects contained within lists in Terminal Sent Data are
not stored in the database.

FOR every TLV in Terminal Sent Data
{

IF

[(IsKnown(T) OR IsPresent(T)) AND
update conditions of T include DET Signal]

THEN

Store LV in the TLV Database for tag T

ENDIF

}
IF  [Terminal Sent Data includes Tags To Read]
THEN

AddListToList(Tags To Read, Tags To Read Yet)

ENDIF
IF  [Terminal Sent Data includes Tags To Write Before Gen AC]
THEN

AddListToList(Tags To Write Before Gen AC, Tags To Write Yet Before Gen
AC)
ENDIF
IF  [Terminal Sent Data includes Tags To Write After Gen AC]
THEN

AddListToList(Tags To Write After Gen AC, Tags To Write Yet After Gen AC)

ENDIF


### 4.1 TLV Database


#### 4.1.4 DOL Handling

TLV encoded data objects moved from the Kernel to the Card are identified by a DOL sent to the Kernel by the Card.

DOLs used in this specification are processed as follows:

  DRDOL, CDOL1, PDOL, and UDOL

DOL handling must be performed according to the rules specified in section 5.4 of
[EMV Book 3].

  DSDOL

All entries except the last must be handled according to the rules specified in section 5.4 of [EMV Book 3].

The last entry in DSDOL must be handled according to the rules specified in section 5.4 of [EMV Book 3], unless the length specified in this entry is greater
than the actual length of the data object in the TLV Database. In this case, no padding must be applied and the value must be appended with the length defined
in the TLV Database.

Note that tags in a DOL that exist in the TLV Database with zero length are still
handled according the rules specified in section 5.4 of [EMV Book 3], but in addition any such data objects get requested from the Terminal before the chokepoint so that
the Terminal is afforded the opportunity to furnish a value for these data objects.



### 4.2  Working Variables

The Kernel makes use of a number of working variables that are not stored in the
TLV Database. They are managed by the Kernel in an implementation specific way.

Working variables can be:

  Local

The lifetime of local working variables is limited to the state transition process or procedure in which they are defined. These data objects do not appear in the
data dictionary.

  Global

The lifetime of global working variables is the same as the lifetime of the Kernel process. Global working variables are listed in the data dictionary without a tag.

These data objects are managed by the Kernel itself.

Global working variables can only be read and written by internal processing of the Kernel.




### 4.3  List Handling

Data is passed between the Kernel and other entities within Signals. The data within the Signals contain a list of tags, in order to request data, or a list of data objects in
response to a request.

Each list has a unique name, and acts as a container for a collection of ListItems. A
ListItem is a single element in a List. A ListItem is a tag in a list of tags or a data object in a list of data objects.

The following lists of tags are supported:

  Tags To Read

  Tags To Read Yet

  Data Needed

The following lists of TLV encoded data objects are supported:

  Tags To Write After Gen AC

  Tags To Write Before Gen AC

  Tags To Write Yet After Gen AC

  Tags To Write Yet Before Gen AC

  Data To Send

  Data Record

  Discretionary Data

  Torn Record

The following methods are used to manipulate lists.

Initialize(List)

Initializes a List. This creates the List structure if it does not exist, and initializes
its contents to be empty, i.e. the List contains no ListItems. This method can be called at any time during the operation of the Kernel in order to clear and reset a
list.

AddToList(ListItem, List)

If ListItem is not included in List, then adds ListItem to the end of List.

Updates ListItem if it is already included in the List.

RemoveFromList(ListItem, List)

Removes ListItem from the List if ListItem is present in List. Ignores otherwise.


AddListToList(List1, List2)

### 4.3 List Handling

Adds the ListItems in List1 that are not yet included in List2 to the end of List2.

Updates ListItems that are already included in List2.

ListItem  GetAndRemoveFromList(List)

Removes and returns the first ListItem from List. Returns NULL if List is empty.

T  GetNextGetDataTagFromList(List)

Removes and returns the first tag from a list of tags that is categorized as being available from the Card using a GET DATA command.

If no tag is found, NULL is returned.

Boolean  IsEmptyList(List)

Returns TRUE if List contains no ListItems.

Boolean  IsNotEmptyList(List)

Returns TRUE if List contains ListItems.




### 4.4  Torn Transaction Log

The Torn Transaction Log is a log of the latest torn transactions. The maximum number of records in the Torn Transaction Log is defined by the configuration
parameter Max Number of Torn Transaction Log Records. If Max Number of Torn
Transaction Log Records is zero, then transaction recovery is not supported.

A record in the Torn Transaction Log is a list of data objects. Every record in the Torn
Transaction Log is a constructed TLV encoded data object with tag 'FF8101' and contains the primitive data objects as shown in Table 4.2, if they are present and not
empty in the transaction.

Table 4.2—Torn Transaction Log Record

Data Object

Amount, Authorized (Numeric)

Amount, Other (Numeric)

Application PAN

Application PAN Sequence Number

Balance Read Before Gen AC

CDOL1 Related Data

CVM Results

DRDOL Related Data

DS Summary 1

IDS Status

Interface Device Serial Number

PDOL Related Data

Reference Control Parameter

Terminal Capabilities

Terminal Country Code

Terminal Type

Terminal Verification Results

Transaction Category Code

Transaction Currency Code

Transaction Date


### 4.4 Torn Transaction Log

Data Object

Transaction Time

Transaction Type

Unpredictable Number

Terminal Relay Resistance Entropy

Device Relay Resistance Entropy

Min Time For Processing Relay Resistance APDU

Max Time For Processing Relay Resistance APDU

Device Estimated Transmission Time For Relay Resistance R-APDU

Measured Relay Resistance Processing Time

RRP Counter

A Torn Transaction Log record includes the data objects included in the Data Record as well as data objects requested by DOLs. It is likely that this will lead to duplication.
Memory usage can be optimised by only storing the DOL-related data that is not already stored, provided that the DOL-related data is reconstructed correctly when
required.

The Torn Transaction Log is located in the scratch pad provided to the Kernel at instantiation and is managed by the Kernel. Depending on the implementation, it may
be that the Torn Transaction Log does not exist the first time the Kernel is executed.
In this case, an empty Torn Transaction Log must be created.

If the Torn Transaction Log already contains Max Number of Torn Transaction Log
Records records and a new record is added, then the oldest record must be overwritten.

Records in the Torn Transaction Log are ordered with the most recently created record first. It is possible for there to be two records in the Torn Transaction Log for
the same Card but in this case the most recent record must be found first.




### 4.5  Configuration Data

At the time of instantiation of the Kernel the data objects listed in this section are initialized.

#### 4.5.1 Configuration Data – TLV Database

Configuration data objects in the TLV Database should receive a value at instantiation of the Kernel.

The data objects listed in Table 4.3 are the configuration data objects that must be present for the Kernel to work properly. If these data objects are not present at
instantiation, a default value must be stored in the TLV Database.

Table 4.3—Configuration Data in TLV Database that Require Default Value

Data Object

Additional Terminal Capabilities

Application Version Number (Reader)

Card Data Input Capability

CVM Capability – CVM Required

CVM Capability – No CVM Required

Default UDOL

Hold Time Value

Kernel Configuration

Kernel ID

Default Value

'0000000000'

'0002'

'00'

'00'

'00'

'9F6A04'

'0D'

'00'

'02'

Mag-stripe Application Version Number (Reader)

'0001'

Mag-stripe CVM Capability – CVM Required

Mag-stripe CVM Capability – No CVM Required

Max Lifetime of Torn Transaction Log Record

Max Number of Torn Transaction Log Records

Message Hold Time

Maximum Relay Resistance Grace Period

Minimum Relay Resistance Grace Period

Phone Message Table

Reader Contactless Floor Limit

'F0'

'F0'

'012C'

'00'

'000013'

'0032'

'0014'

See Table 4.4

'000000000000'


### 4.5 Configuration Data

Data Object

Default Value

Reader Contactless Transaction Limit (No On-device CVM)

'000000000000'

Reader Contactless Transaction Limit (On-device CVM)

'000000000000'

Reader CVM Required Limit

'000000000000'

Relay Resistance Accuracy Threshold

'012C'

Relay Resistance Transmission Time Mismatch Threshold

'32'

Security Capability

Terminal Action Code – Default

Terminal Action Code – Denial

Terminal Action Code – Online

Terminal Country Code

Terminal Expected Transmission Time For Relay
Resistance C-APDU

Terminal Expected Transmission Time For Relay
Resistance R-APDU

Terminal Type

Time Out Value

Transaction Type

'00'

'840000000C'

'840000000C'

'840000000C'

'0000'

'0012'

'0018'

'00'

'01F4'

'00'

Table 4.4 gives the default value of the Phone Message Table for the current
definition of the POS Cardholder Interaction Information.

Table 4.4—Phone Message Table – Default Value

PCII Mask

PCII Value

Message Identifier

Status

'000800'

'000400'

'000100'

'000200'

'000000'

'000800'

'000400'

'000100'

'000200'

'000000'

SEE PHONE

NOT READY

SEE PHONE

NOT READY

SEE PHONE

NOT READY

SEE PHONE

NOT READY

DECLINED

NOT READY


### 4.5 Configuration Data


#### 4.5.2 CA Public Key Database

The Kernel has access to a CA Public Key Database containing the CA Public Keys applicable for the RID of the selected AID. This CA Public Key Database is made
available to the Kernel and is read-only.

The CA Public Key Index uniquely identifies the CA Public Key in the CA Public Key
Database.

Table 4.5 lists the set of data objects that must be available in the CA Public Key
Database for each CA Public Key.

Table 4.5—CA Public Key Related Data

Field Name

Length

Description

Format

CA Public Key Index


CA Hash Algorithm
Indicator


CA Public Key Algorithm
Indicator


CA Public Key Modulus   var.

(max 248)

CA Public Key Exponent   1 or 3


CA Public Key Check
Sum (Only necessary if used to verify the
integrity of the CA Public
Key)

b

b

b

b

b

b

Identifies the CA Public Key in conjunction with the RID

Identifies the hash algorithm used to produce the Hash
Result in the digital signature scheme

Identifies the digital signature algorithm to be used with the
CA Public Key

Value of the modulus part of the
CA Public Key

Value of the exponent part of the CA Public Key, equal to 3 or
216 + 1

A check value calculated on the concatenation of all parts of the
CA Public Key (RID, CA Public
Key Index, CA Public Key
Modulus, CA Public Key
Exponent) using SHA-1


### 4.5 Configuration Data

#### 4.5.3 Certification Revocation List

The Kernel has access to a CRL applicable for the RID of the selected AID. This CRL is made available to the Kernel and is read-only.

Table 4.6 lists the set of data objects that must be available in the CRL for each
revoked certificate. If, during CDA, a concatenation of the CA Public Key Index
(Card) and the Certificate Serial Number recovered from the Issuer Public Key
Certificate is on this list, then CDA fails.

Table 4.6—Certification Revocation List Related Data

Field Name

Length

Description

Format

CA Public Key Index


Certificate Serial
Number


Additional Data

var.

Identifies the CA Public Key in conjunction with the RID

Number unique to this certificate assigned by the certification
authority

Optional Terminal proprietary data, such as the date the
certificate was added to the revocation list

b

b

b




### 4.6  Lists of Data Objects in OUT

This section specifies the lists of data objects included in the OUT Signal: Data
Record and Discretionary Data.

#### 4.6.1 Data Record

Depending on the outcome of the transaction, the Kernel may provide the Terminal with an OUT Signal including a Data Record that contains the necessary data objects
for authorization and clearing. The Data Record is a list of data objects. Its content depends on the transaction profile.

The Data Record for an EMV mode transaction is as shown in Table 4.7. The Data
Record for a mag-stripe mode transaction is as shown in Table 4.8.


### 4.6 Lists of Data Objects in OUT

Table 4.7—Data Record Detail for EMV Mode Transaction

Data Object

Amount, Authorized (Numeric)

Amount, Other (Numeric)

Application Cryptogram

Application Expiration Date

Application Interchange Profile

Application Label

Application PAN

Application PAN Sequence Number

Application Preferred Name

Application Transaction Counter

Application Usage Control

Application Version Number (Reader)

Cryptogram Information Data

CVM Results

DF Name

Interface Device Serial Number

Issuer Application Data

Issuer Code Table Index

Payment Account Reference

Terminal Capabilities

Terminal Country Code

Terminal Type

Terminal Verification Results

Track 2 Equivalent Data

Transaction Category Code

Transaction Currency Code

Transaction Date

Transaction Type


### 4.6 Lists of Data Objects in OUT


Unpredictable Number

Data Object

Table 4.8—Data Record Detail for Mag-Stripe Mode Transaction

Data Object

Application Label

Application Preferred Name

DF Name

Issuer Code Table Index

Mag-stripe Application Version Number (Reader)

Track 1 Data

Track 2 Data

The following methods are used to create the Data Record:

CreateEMVDataRecord ()
Initialize(Data Record)
FOR every Data Object in Table 4.7
{

[IsPresent(TagOf(Data Object))]

IF
THEN

AddToList(GetTLV(TagOf(Data Object)), Data Record)

ENDIF

}

CreateMSDataRecord ()

Initialize(Data Record)
FOR every Data Object in Table 4.8
{

[IsPresent(TagOf(Data Object))]

IF
THEN

AddToList(GetTLV(TagOf(Data Object)), Data Record)

ENDIF

}



#### 4.6.2 Discretionary Data

The Kernel always includes Discretionary Data in the OUT Signal. The Discretionary
Data is a list of data objects. Its content depends on the transaction profile.

The Discretionary Data for an EMV mode transaction is as shown in Table 4.9. The
Discretionary Data for a mag-stripe mode transaction is as shown in Table 4.10.

Table 4.9—Discretionary Data for an EMV Mode Transaction

Data Object

Application Capabilities Information

Application Currency Code

Balance Read After Gen AC

Balance Read Before Gen AC

DS Summary 3

DS Summary Status

Error Indication

Post-Gen AC Put Data Status

Pre-Gen AC Put Data Status

Third Party Data

Torn Record

Table 4.10—Discretionary Data for a Mag-Stripe Mode Transaction

Application Capabilities Information

Data Object

DD Card (Track1)

DD Card (Track2)

Error Indication

Third Party Data


### 4.6 Lists of Data Objects in OUT


The following methods are used to create the Discretionary Data:

CreateEMVDiscretionaryData ()
Initialize(Discretionary Data)
FOR every Data Object in Table 4.9
{

[IsPresent(TagOf(Data Object))]

IF
THEN

AddToList(GetTLV(TagOf(Data Object)), Discretionary Data)

ENDIF

}

CreateMSDiscretionaryData ()

Initialize(Discretionary Data)
FOR every Data Object in Table 4.10
{

[IsPresent(TagOf(Data Object))]

IF
THEN

AddToList(GetTLV(TagOf(Data Object)), Discretionary Data)

ENDIF

}




#### 4.7.1 Format

All data objects known to the Kernel (other than local working variables) are listed in the data dictionary in Annex A.  All the length indications in the data dictionary are
given in number of bytes. Data object formats are binary (b), numeric (n), compressed numeric (cn), alphanumeric (an), or alphanumeric special (ans).

Data objects that have the numeric (n) format are BCD encoded, right justified with leading hexadecimal zeros. Data objects that have the compressed numeric (cn)
format are BCD encoded, left justified, and padded with trailing 'F's. Note that the length indicator in the numeric and compressed numeric format notations (e.g. n 4)
specifies the number of digits and not the number of bytes.

Data objects that have the alphanumeric (an) or alphanumeric special (ans) format are ASCII encoded, left justified, and padded with trailing hexadecimal zeros.

Data objects that have the binary (b) format consist of either unsigned binary numbers or bit combinations that are defined in the specification.

When moving data from one entity to another (for example Card to Reader) or when concatenating data, the data must always be passed in decreasing order, regardless
of how it is stored internally. The leftmost byte (byte 1) is the most significant byte.

Data objects are TLV encoded in the following cases:

  Data objects sent from the Card to the Kernel (RA Signal)

  Data objects sent to the Kernel at instantiation or with the ACT and DET Signals

  Data objects sent to the Terminal included in Data To Send

  Data objects included in the MSG and OUT Signals

  Data objects included in the records of the Torn Transaction Log

#### 4.7.2 Format Checking

It is the responsibility of the issuer to ensure that data in the Card is of the correct
format.  No format checking other than that specifically defined is mandated for the
Kernel.

However, if during normal processing it is recognized that data read from the Card or provided by the Terminal is incorrectly formatted, the Kernel must perform the
processing described in this section.

Other than exceptions specifically defined in this document, data object formatting that does not comply with the requirements in section 12.2.4 of [EMV Book 1] and
sections 7.5 and 10.5 of [EMV Book 3] can be considered as a format error.


### 4.7 Data Object Format


If a format error is detected in data received from the Card, the Kernel must update the Error Indication data object as follows:

'L2' in Error Indication := CARD DATA ERROR

If a format error is detected in data received from the Terminal, the Kernel must update the Error Indication data object as follows:

'L2' in Error Indication := TERMINAL DATA ERROR

The Kernel must then process the exception according to the state in which it occurs, as described here.

States 1, 2, 3, 4, 5, 6, 7, and 8

The Kernel must prepare the User Interface Request Data, the Discretionary Data and the Outcome Parameter Set and send an OUT Signal (as shown here):

'Message Identifier' in User Interface Request Data := ERROR – OTHER
CARD

'Status' in User Interface Request Data := NOT READY

'Hold Time' in User Interface Request Data := Message Hold Time

'Status' in Outcome Parameter Set := END APPLICATION

'Msg On Error' in Error Indication := ERROR – OTHER CARD

Initialize(Discretionary Data)

AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
SET 'UI Request on Outcome Present' in Outcome Parameter Set

Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

The Kernel must then exit.

States 9 and 10

The Kernel must process the error as “Invalid Response – 1”, as described under connector C in Figure 6.17.

State 11

The Kernel must process the error as “Invalid Response – 1”, as described under connector C in Figure 6.18.

State 13

The Kernel must process the error as “Invalid Response”, as described under connector A in Figure 6.20.


### 4.8 Bitmaps Used in Discretionary Data

State 14

The Kernel must process the error as “Invalid Response”, as described under connector A in Figure 6.21.

### 4.8  Bitmaps Used in Discretionary Data

Mag-stripe mode transactions use bitmaps to indicate positions in the discretionary data field.  These bitmaps are used when the Reader needs to put data into one of
the discretionary data fields.  The bits indicate the positions into which certain data should be placed.

Figure 4.1 indicates the numbering of the different positions in the discretionary data.
In this example there are m positions within the discretionary data field, labeled p1 to pm.

Figure 4.1—Numbering of Positions within the Discretionary Data

Discretionary Data

pm  pm-1  pm-2  pm-3  …

p5

p4

p3

p2

p1

Each bit in the bitmap refers to a position in the discretionary data.  The least significant bit of the bitmap, i.e. the rightmost bit b1, corresponds to position p1; as
indicated in Figure 4.2.

Figure 4.2—Relation between Discretionary Data and Bitmap



  

  

  

  

Discretionary Data




  


br

  
  

  
  

pm  pm-1  pm-2  pm-3  …
  
  
  
br-1  br-2  …  bm+1  bm  bm-1  bm-2  bm-3  …

  
  

  

  

  

p5
  
b5

p4
  
b4

p3
  
b3

p2
  
b2

p1

b1

Bitmap

The bitmap is composed of a number of bytes, and therefore the number of bits in the bitmap is always a multiple of 8.  To accommodate all the positions in a field, the
number of bytes in the bitmap will normally contain more bits than the number of positions.  If the number of bits in the bitmap is denoted by q, then

q = (r+1)*8    (where r is the integer quotient of (m-1)/8)

For Track 2 Data mTRACK2 is a maximum of 13 digits, resulting in a bitmap of 16 bits or
2 bytes.  For Track 1 Data the maximum value of mTRACK1 is 48 resulting in a bitmap of length 6 bytes or 48 bits.




### 4.9  Reserved for Future Use (RFU)

A bit specified as Reserved for Future Use (RFU) must be set as specified, or to 0b if no indication is given. An entity receiving a bit specified as RFU must ignore such a
bit and must not change its behaviour, unless explicitly stated otherwise.

A data field having a value coded on multiple bits or bytes must not be set to a value specified as RFU. An entity receiving a data field having a value specified as RFU
behaves as defined by a requirement that specifically addresses the situation.


## 5 C-APDU Commands

This chapter defines the commands and responses supported by the Kernel: Compute Cryptographic Checksum, Exchange Relay Resistance Data, Generate AC, Get Data, Get Processing Options, Put Data, Read Record, and Recover AC.

### 5.1 Introduction

The INS byte of the C-APDU is structured according to [EMV Book 1]. The coding of
INS and its relationship to CLA are shown in Table 5.1.

Table 5.1—Coding of the Instruction Byte

CLA

INS

Meaning

'80'

'80'

'80'

'80'

'80'

'80'

'00'

'80'

'2A'

COMPUTE CRYPTOGRAPHIC CHECKSUM

'EA'

EXCHANGE RELAY RESISTANCE DATA

'AE'  GENERATE AC

'CA'  GET DATA

'A8'  GET PROCESSING OPTIONS

'DA'

PUT DATA

'B2'

READ RECORD

'D0'

RECOVER AC


The status bytes returned by the Card are coded as specified in section 6.3.5 of
[EMV Book 3]. In addition to the status bytes specific to each command, the Card
may return the status bytes shown in Table 5.2.

Table 5.2—Generic Status Bytes

SW1

SW2

Meaning

'6D'

'6E'

'6F'

'00'

'00'

'00'

Instruction code not supported or invalid

Class not supported

No precise diagnosis


### 5.2  Compute Cryptographic Checksum

#### 5.2.1 Definition and Scope

The COMPUTE CRYPTOGRAPHIC CHECKSUM command initiates the computation of the dynamic CVC3 on the Card.

#### 5.2.2 Command Message

The COMPUTE CRYPTOGRAPHIC CHECKSUM command message is coded according to Table 5.3.

Table 5.3—Compute Cryptographic Checksum Command Message

Code

Value

CLA

INS

P1

P2

Lc

Data

Le

'80'

'2A'

'8E'

'80'

var.

UDOL related data

'00'

The data field of the command message is coded according to the UDOL following the rules defined in section 4.1.4. If the Card does not have a UDOL, the Kernel uses
the Default UDOL.


#### 5.2.3 Data Field Returned in the Response Message

The data field of the response message is a constructed data object with tag '77'
(Response Message Template) as shown in Table 5.4. The value field may include several TLV coded data objects, but always includes the Application Transaction
Counter. The value field may also include the CVC3 (Track1), CVC3 (Track2), and
POS Cardholder Interaction Information.

Data objects in Response Message Template Format 2 may appear in any order.

Table 5.4—Compute Cryptographic Checksum Response Message Data Field

Tag

Value

Presence

'77'

Response Message Template Format 2

'9F36'

Application Transaction Counter

'9F60'

CVC3 (Track1)

'9F61'

CVC3 (Track2)

'DF4B'

POS Cardholder Interaction Information

M

M

C

C

C

#### 5.2.4 Status Bytes

The status bytes that may be sent in response to the COMPUTE CRYPTOGRAPHIC
CHECKSUM command are listed in Table 5.5.

Table 5.5—Status Bytes for Compute Cryptographic Checksum Command

SW1

SW2

Meaning

'67'

'69'

'6A'

'90'

'00'

'85'

'86'

'00'

Wrong length

Conditions of use not satisfied

Incorrect parameters P1-P2

Normal processing


### 5.3  Exchange Relay Resistance Data

#### 5.3.1 Definition and Scope

The EXCHANGE RELAY RESISTANCE DATA command exchanges relay resistance related data with the Card.

#### 5.3.2 Command Message

The EXCHANGE RELAY RESISTANCE DATA command message is coded according to Table 5.6.

Table 5.6—Exchange Relay Resistance Data Command Message

Code

Value

CLA

INS

P1

P2

Lc

Data

Le

'80'

'EA'

'00'

'00'

'04'

Terminal Relay Resistance Entropy

'00'

#### 5.3.3 Data Field Returned in the Response Message

The data object returned in the response message is a primitive data object with tag
'80' and length '0A'.  The value field consists of the concatenation without delimiters
(tag and length) of the value fields of the data objects specified in Table 5.7.

Table 5.7—Exchange Relay Resistance Data Response Message Data Field

Byte

1-4

5-6

7-8

Device Relay Resistance Entropy

Value

Min Time For Processing Relay Resistance APDU

Max Time For Processing Relay Resistance APDU

9-10

Device Estimated Transmission Time For Relay Resistance R-APDU


#### 5.3.4 Status Bytes

The status bytes that may be sent in response to the EXCHANGE RELAY
RESISTANCE DATA command are listed in Table 5.8.

Table 5.8—Status Bytes for Exchange Relay Resistance Data Command

SW1

SW2

Meaning

'67'

'69'

'6A'

'90'

'00'

'85'

'86'

'00'

Wrong length

Conditions of use not satisfied

Incorrect parameters P1-P2

Normal processing


### 5.4  Generate AC

#### 5.4.1 Definition and Scope

The GENERATE AC command sends transaction-related data to the Card, which
then computes and returns an Application Cryptogram. Depending on the risk management in the Card, the cryptogram returned by the Card may differ from that
requested in the command message. The Card may return an AAC (transaction declined), an ARQC (online authorization request), or a TC (transaction approved).

#### 5.4.2 Command Message

The GENERATE AC command message is coded according to Table 5.9.

Code

CLA

INS

P1

P2

Lc

Data

Table 5.9—Generate AC Command Message

Value

'80'

'AE'

Reference Control Parameter (see Table 5.10)

'00'

var.

CDOL1 Related Data  || DSDOL related data (conditional (if IDS write performed))

Le

'00'


Table 5.10—Generate AC Reference Control Parameter

b8  b7  b6  b5  b4  b3  b2  b1

Meaning


x


AAC

TC

ARQC

RFU

RFU

Other values RFU

CDA not requested

CDA requested

x


x


x


x  RFU

0 Other values RFU

The data field of the command message contains CDOL1 Related Data coded according to CDOL1 following the rules defined in section 4.1.4.

In the case of IDS data writing, the data field of the command message is a concatenation of CDOL1 Related Data followed by DSDOL related data coded
according to DSDOL following the rules defined in section 4.1.4.


#### 5.4.3 Data Field Returned in the Response Message

The data field in the response message to the GENERATE AC command is coded according to either format 1 or format 2, as follows.

Format 1

In the case of format 1, the data object returned in the response message is a primitive data object Response Message Template Format 1 with tag equal to '80'.
The value field consists of the concatenation without delimiters (tag and length) of the value fields of the data objects specified in Table 5.11.

Format 1 is not used if CDA is performed.

Table 5.11—Generate AC Response Message Data Field (Format 1)

Value

Presence

Cryptogram Information Data

Application Transaction Counter

Application Cryptogram

Issuer Application Data

M

M

M

O


Format 2


In the case of format 2, the data object returned in the response message varies depending on whether CDA was performed or not.

CDA Not Performed

If CDA is not performed, the data object returned in the response message is a constructed data object with tag equal to '77' (Response Message Template
Format 2), as specified in Table 5.12.

Data objects in Response Message Template Format 2 may appear in any order.

Table 5.12—Generate AC Response Message Data Field (Format 2) – No CDA

Tag

Value

Presence

'77'

Response Message Template Format 2

'9F27'

Cryptogram Information Data

'9F36'

Application Transaction Counter

'9F26'

Application Cryptogram

'9F10'

Issuer Application Data

'DF4B'

POS Cardholder Interaction Information

M

M

M

M

O

O

CDA Performed

If CDA is performed, the data object returned in the response message is a constructed data object with tag equal to '77' (Response Message Template
Format 2). It contains at least the three mandatory data objects specified in
Table 5.13, and optionally the Issuer Application Data.

Data objects in Response Message Template Format 2 may appear in any order.

Table 5.13—Generate AC Response Message Data Field (Format 2) – CDA

Tag

Value

Presence

'77'

Response Message Template Format 2

'9F27'

Cryptogram Information Data

'9F36'

Application Transaction Counter

'9F4B'

Signed Dynamic Application Data

'9F10'

Issuer Application Data

'DF4B'

POS Cardholder Interaction Information

M

M

M

M

O

O


#### 5.4.4 Status Bytes

The status bytes that may be sent in response to the GENERATE AC command are listed in Table 5.14.

Table 5.14—Status Bytes for Generate AC Command

SW1

SW2

Meaning

'67'

'69'

'6A'

'90'

'00'

'85'

'86'

'00'

Wrong length

Conditions of use not satisfied

Incorrect parameters P1-P2

Normal processing


### 5.5  Get Data


#### 5.5.1 Definition and Scope

The GET DATA command is used to retrieve a primitive data object from the Card not encapsulated in a record.

#### 5.5.2 Command Message

The GET DATA command message is coded according to Table 5.15.

Table 5.15—Get Data Command Message

Value

Code

CLA

INS

P1 || P2

Lc

Data

Le

'80'

'CA'

Tag

Not present

Not present

'00'

Single byte tags are preceded with a leading '00' byte to fill P1 || P2. Table 5.16 lists the tag values supported for the GET DATA command.


Table 5.16—Supported P1 || P2 Values for Get Data Command

P1 || P2

Data Object

'9F50'

Offline Accumulator Balance

'9F70'

Protected Data Envelope 1

'9F71'

Protected Data Envelope 2

'9F72'

Protected Data Envelope 3

'9F73'

Protected Data Envelope 4

'9F74'

Protected Data Envelope 5

'9F75'

Unprotected Data Envelope 1

'9F76'

Unprotected Data Envelope 2

'9F77'

Unprotected Data Envelope 3

'9F78'

Unprotected Data Envelope 4

'9F79'

Unprotected Data Envelope 5

#### 5.5.3 Data Field Returned in the Response Message

The data field of the response message contains the primitive data object referred to in P1 || P2 of the command message (in other words, including its tag and its length).

#### 5.5.4 Status Bytes

The status bytes that may be sent in response to the GET DATA command are listed in Table 5.17.

Table 5.17—Status Bytes for Get Data Command

SW1

SW2

Meaning

'69'

'6A'

'6A'

'90'

'85'

'81'

'88'

'00'

Conditions of use not satisfied

Wrong parameter(s) P1 || P2; function not supported

Referenced data (data object) not found

Normal processing


### 5.6  Get Processing Options

#### 5.6.1 Definition and Scope

The GET PROCESSING OPTIONS command initiates the transaction within the
Card.

#### 5.6.2 Command Message

The GET PROCESSING OPTIONS command message is coded according to
Table 5.18.

Table 5.18—Get Processing Options Command Message

Code

Value

CLA

INS

P1

P2

Lc

Data

Le

'80'

'A8'

'00'

'00'

var.

PDOL Related Data

'00'

The data field of the command message is the Command Template with tag '83' and with a value field coded according to the PDOL provided by the Card in the response
to the SELECT command. If the PDOL is not provided by the Card, the length field of the template is set to zero. Otherwise the length field is the total length of the value
fields of the data objects transmitted to the Card. The value fields are concatenated according to the rules defined in section 4.1.4.

#### 5.6.3 Data Field Returned in the Response Message

The data field in the response message to the GET PROCESSING OPTIONS command is coded according to either format 1 or format 2, as follows.

Format 1

In the case of format 1, the data object returned in the response message is a primitive data object with tag equal to '80'. The value field consists of the
concatenation without delimiters (tag and length) of the value fields of the Application
Interchange Profile and the Application File Locator, as shown in Table 5.19.


Table 5.19—Get Processing Options Response Message Data Field (Format 1)

Value

Presence

Application Interchange Profile

Application File Locator

M

M

Format 2

In the case of format 2, the data object returned in the response message is a constructed data object with tag '77' (Response Message Template Format 2). The
value field may include several TLV coded objects, but always includes the
Application Interchange Profile and Application File Locator, as shown in Table 5.20.
If IDS is supported by both Card and Kernel, then also the IDS related data objects shown in Table 5.20 may be included in the Response Message Template Format 2.

Data objects in Response Message Template Format 2 may appear in any order.

Table 5.20—Get Processing Options Response Message Data Field (Format 2)

Tag

Value

Presence

'77'

Response Message Template Format 2

'82'

'94'

Application Interchange Profile

Application File Locator

'9F6F'

DS Slot Management Control

'9F5F'

DS Slot Availability

'9F7F'

DS Unpredictable Number

'9F7D'

DS Summary 1

'9F54'

DS ODS Card

M

M

M

O

O

O

O

O


#### 5.6.4 Status Bytes

The status bytes that may be sent in response to the GET PROCESSING OPTIONS command are listed in Table 5.21.

Table 5.21—Status Bytes for Get Processing Options Command

SW1

SW2

Meaning

'67'

'69'

'6A'

'90'

'00'

'85'

'86'

'00'

Wrong length

Conditions of use not satisfied

Incorrect parameters P1-P2

Normal processing


### 5.7  Put Data

#### 5.7.1 Definition and Scope


The PUT DATA command is used to store a primitive data object not encapsulated in a record in the Card.

#### 5.7.2 Command Message

The PUT DATA command message is coded according to Table 5.22.

Table 5.22—Put Data Command Message

Value

Code

CLA

INS

P1 || P2

Lc

Data

Le

'80'

'DA'

Tag

var.

New data value

Not present

Single byte tags are preceded with a leading '00' byte to fill P1 || P2. Table 5.23 lists the minimum set of tag values that must be supported for the PUT DATA command.

Table 5.23—Supported P1 || P2 values for Put Data Command

P1 || P2

Data Object

'9F75'

'9F76'

'9F77'

'9F78'

'9F79'

Unprotected Data Envelope 1

Unprotected Data Envelope 2

Unprotected Data Envelope 3

Unprotected Data Envelope 4

Unprotected Data Envelope 5

#### 5.7.3 Data Field Returned in the Response Message

There is no data field in the response message of the PUT DATA command.


#### 5.7.4 Status Bytes

The status bytes that may be sent in response to the PUT DATA command are listed in Table 5.24.

Table 5.24—Status Bytes for Put Data Command

SW1

SW2

Meaning

'67'

'6A'

'90'

'00'

'88'

'00'

Wrong length

Referenced data (data object) not found

Normal processing


### 5.8  Read Record

#### 5.8.1 Definition and Scope

The READ RECORD command reads a file record in a linear file. The response of the Card consists of returning the record.

#### 5.8.2 Command Message

The READ RECORD command message is coded according to Table 5.25.

Table 5.25—Read Record Command Message

Code

Value

CLA

INS

P1

P2

Lc

Data

Le

'00'

'B2'

Record number

See Table 5.26

Not present

Not present

'00'

Table 5.26 specifies the coding of P2 of the READ RECORD command.

Table 5.26—P2 of Read Record Command

b8  b7  b6  b5  b4  b3  b2  b1

Meaning

x

x

x

x

x

SFI


0 P1 is a record number

#### 5.8.3 Data Field Returned in the Response Message

The data field in the Card response contains the record requested by the command.
For SFIs in the range 1-10, the record is a TLV constructed data object with tag '70' as shown in Table 5.27.

Table 5.27—Read Record Response Message Data Field

'70'

Length

Record Template


#### 5.8.4 Status Bytes

The status bytes that may be sent in response to the READ RECORD command are listed in Table 5.28.

Table 5.28—Status Bytes for Read Record Command

SW1

SW2

Meaning

'69'

'6A'

'6A'

'6A'

'90'

'85'

'82'

'83'

'86'

'00'

Conditions of use not satisfied

Wrong parameters P1 P2; file not found

Wrong parameters P1 P2; record not found

Incorrect parameters P1 P2

Normal processing


### 5.9  Recover AC

#### 5.9.1 Definition and Scope

The RECOVER AC command recovers from the Card the last transaction that was completed by this Card.

#### 5.9.2 Command Message

The RECOVER AC command message is coded according to Table 5.29.

Table 5.29—Recover AC Command Message

Code

Value

CLA

INS

P1

P2

Lc

Data

Le

'80'

'D0'

'00'

'00'

var.

DRDOL Related Data

'00'

The data field of the command message contains DRDOL Related Data.


#### 5.9.3 Data Field Returned in the Response Message

The data object returned in the response message varies depending on whether
CDA was performed or not.

CDA Not Performed

If CDA is not performed, the data object returned in the response message is a constructed data object with tag equal to '77', as specified in Table 5.30.

Table 5.30—Recover AC Response Message Data Field – No CDA

Tag

Value

Presence

'77'

Response Message Template Format 2

'9F27'

'9F36'

'9F26'

'9F10'

Cryptogram Information Data

Application Transaction Counter

Application Cryptogram

Issuer Application Data

M

M

M

M

O

'DF4B'

POS Cardholder Interaction Information  O

CDA Performed

If CDA is performed, the data object returned in the response message is a constructed data object with tag equal to '77'. It contains at least the three mandatory
data objects specified in Table 5.31, and optionally the Issuer Application Data.

Table 5.31—Recover AC Response Message Data Field – CDA

Tag

Value

Presence

'77'

Response Message Template Format 2

'9F27'

'9F36'

Cryptogram Information Data

Application Transaction Counter

'9F4B'

Signed Dynamic Application Data

'9F10'

Issuer Application Data

M

M

M

M

O

'DF4B'

POS Cardholder Interaction Information  O


#### 5.9.4 Status Bytes

The status bytes that may be sent in response to the RECOVER AC command are listed in Table 5.32.

Table 5.32—Status Bytes for Recover AC Command

SW1

SW2

Meaning

'67'

'69'

'6A'

'6A'

'90'

'00'

'85'

'86'

'88'

'00'

Wrong length

Conditions of use not satisfied

Incorrect parameters P1-P2

Transaction cannot be recovered

Normal processing


## 6 Kernel State Diagrams

This chapter describes the transaction processing of the Kernel after it has been initiated by Process M.

Additional functionality that is not specified in this chapter (and the procedures it invokes) can be considered optional for the implementation, provided that the
principles contained in [EMV Book 3] and [EMV Book 4] are respected, and that the functionality specified here is not compromised.

### 6.1 Implementation Principles

The transaction processing is specified as a state machine that is triggered by external Signals that cause state transitions. The state machine is presented in more
detail in Annex D.

These principles are used in order to present the application concepts. The same principles do not have to be followed in the actual implementation. However, the
implementation must behave in a way that is indistinguishable from the behaviour specified in this chapter.

If there is a difference in priority between processes that generate events (see section 1.5.10), then pushing the STOP or DET Signal on the Queue of the Kernel
may be deferred until after the next Signal from Process P (i.e. a Signal that carries either an R-APDU or a Level 1 error in response to a C-APDU) is pushed on the
same Queue.

This implies that it may not be possible for the Terminal to force termination of a transaction via a STOP Signal if the Card erroneously requests more wait time whilst
never giving a response. It also means that a STOP Signal sent by the Terminal after the Kernel has sent the final READ RECORD command (and therefore before
procedures such as Terminal Action Analysis) will be ignored.

Similarly, if the queuing of a DET Signal is postponed, then in addition to the time penalty – the time spent waiting for a Card response could have been used for the
processing of the DET Signal – the updates to the TLV Database linked to the DET
Signal will be postponed or ignored.

A pending STOP Signal may not be put on the Queue of the Kernel immediately but it must be put on the Queue if there are no pending Signals from Process P, and will
therefore be processed in the next state before the next response from Process P.

In a similar manner, a DET Signal can only remain pending until there are no outstanding events from Process P.

As an alternative to processing a deferred Signal in the next state, an implementation may check whether there is an outstanding DET or STOP Signal on the Queue and
process it within the current state, immediately after the sending of each CA Signal to the Card.

For most use cases, this approach will give a Reader behaviour as if Signals were not deferred. More importantly, it does not suffer from a time penalty as the time
spent waiting for the Card response can still be used for the processing of the DET
Signal.


### 6.2  Kernel Started

#### 6.2.1 Local Variables

Name

Length

Format

Description

T

L

V

var.

var.

var. up to 253

b

b

b

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

#### 6.2.2 Flow Diagram

Figure 6.1 shows the flow diagram of startup of the Kernel. Symbols in this diagram
are labelled KS.X.


Figure 6.1—Kernel Started Flow Diagram


KSs1 - IdleKERNEL STARTEDInitialize generic payment-related data objects2Store default values for missing configuration data objects1


#### 6.2.3 Processing

KS.1
FOR every T for which a default value is defined in Table 4.3
{

[IsNotPresent(T)]

IF
THEN

Store LV as per Table 4.3 in the TLV Database for tag T

ENDIF

}

KS.2
Mobile Support Indicator := '01'

Initialize Outcome Parameter Set as follows:

Outcome Parameter Set := '0000 … 00'
'Status' in Outcome Parameter Set := N/A
'Start' in Outcome Parameter Set := N/A
'CVM' in Outcome Parameter Set := N/A
CLEAR 'UI Request on Outcome Present' in Outcome Parameter Set
CLEAR 'UI Request on Restart Present' in Outcome Parameter Set
CLEAR 'Data Record Present' in Outcome Parameter Set
SET 'Discretionary Data Present' in Outcome Parameter Set
'Receipt' in Outcome Parameter Set := N/A
'Alternate Interface Preference' in Outcome Parameter Set := N/A
'Field Off Request' in Outcome Parameter Set := N/A
'Removal Timeout' in Outcome Parameter Set := 0
'Online Response Data' in Outcome Parameter Set := N/A

Initialize User Interface Request Data as follows:

User Interface Request Data := '0000 … 00'
'Message Identifier' in User Interface Request Data := N/A
'Status' in User Interface Request Data := N/A
'Hold Time' in User Interface Request Data := Message Hold Time
'Language Preference' in User Interface Request Data := '0000000000000000'
'Value Qualifier' in User Interface Request Data := NONE
'Value' in User Interface Request Data := '000000000000'
'Currency Code' in User Interface Request Data := '0000'


Initialize Error Indication as follows:

Error Indication := '0000 … 00'
'L1' in Error Indication := OK
'L2' in Error Indication := OK
'L3' in Error Indication := OK
'SW12' in Error Indication := '0000'
'Msg On Error' in Error Indication := N/A


### 6.3  State 1 – Idle

#### 6.3.1 Local Variables

Name

Length  Format

Description

Sync Data

T

L

Missing PDOL Data
Flag

var.

var.

var.


b

b

b

b

List of data objects returned with ACT
Signal

Tag of TLV encoded string

Length of TLV encoded string

Boolean used to indicate if data referenced in PDOL is not present in
the TLV Database.

#### 6.3.2 Flow Diagram

Figure 6.2 shows the flow diagram of s1 – idle. Symbols in this diagram are
labelled S1.X.


Figure 6.2—State 1 Flow Diagram


S1CLEAN4ACT1s1 - idle7OUT (select next)Exit kernel8NOKOKOUT (end application)61Remove old records from Torn Trx Log5Parse FCI Template and add transaction data to TLV  DatabaseInitialize EMV data objects9STOP2OUT (end application)3


Clear Missing PDOL Data Flag12S112Prepare PDOL data and GPO command1413CA (GPO)NoMissingPDOLdata?11Yes15Add known data listed in Tags To Read Yet to Data To SendInitialize DE data objects10


19 NoYes20Card supports IDS?Yes17Reader  supports IDS?NoSet IDS Read Flag23S1Add DS ID and Appl. Cap. Info to Data To Send 18YesInitialize EMV/DE data objects16


21s3 – waiting for GPO responses2 – waiting for PDOL dataNoYes3S1Missing PDOL Data Flag set?DEKStart Timer2223


#### 6.3.3 Processing

S1.1
Receive ACT Signal with Sync Data

S1.2
Receive STOP Signal

S1.3
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
Initialize(Discretionary Data)
AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S1.4
Receive CLEAN Signal with Sync Data


S1.5
FOR every TLV in Sync Data
{

IF

[(IsKnown(T) OR IsPresent(T)) AND
  update conditions of T include ACT Signal]

THEN

Store LV in the TLV Database for tag T

ENDIF

}
'Status' in Outcome Parameter Set := END APPLICATION

Remove old records from Torn Transaction Log as follows:
FOR every Record in Torn Transaction Log
{

IF

[Difference between Transaction Date and Transaction Time in
Record and Transaction Date and Transaction Time in TLV Database is greater than Max Lifetime of Torn Transaction Log Record]

THEN

Initialize(Discretionary Data)
AddToList(Record, Discretionary Data)
Remove Record from Torn Transaction Log
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

ENDIF

}

S1.6
Initialize(Discretionary Data)
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal


S1.7
Add the transaction data provided in the ACT Signal to the TLV Database
Parse and store the File Control Information Template if included in Sync Data

FOR every TLV in Sync Data
{

[T = TagOf(File Control Information Template)]

IF
THEN

[NOT ParseAndStoreCardResponse(TLV)]

IF
THEN

'L2' in Error Indication := PARSING ERROR
GOTO S1.8

ENDIF

ELSE

IF

[(IsKnown(T) OR IsPresent(T)) AND
  update conditions of T include ACT Signal]

THEN

Store LV in the TLV Database for tag T

ENDIF

ENDIF

}

If the Language Preference is returned from the Card, then copy it to 'Language
Preference' in User Interface Request Data:
IF
THEN

[IsNotEmpty(TagOf(Language Preference))]

'Language Preference' in User Interface Request Data := Language Preference
If the length of Language Preference is less than 8 bytes, then pad 'Language
Preference' in User Interface Request Data with trailing hexadecimal zeroes to
8 bytes.

ENDIF

IF  [IsNotPresent(TagOf(DF Name)) OR IsEmpty(TagOf(DF Name))]
THEN

'L2' in Error Indication := CARD DATA MISSING
GOTO S1.8

ENDIF


IF [IsNotEmpty(TagOf(Application Capabilities Information))]
THEN

IF

['Support for field off detection' in Application Capabilities
Information is set]

THEN

'Field Off Request' in Outcome Parameter Set := Hold Time Value

ENDIF

ENDIF

GOTO S1.9

S1.8
'Status' in Outcome Parameter Set := SELECT NEXT
'Start' in Outcome Parameter Set := C
Initialize(Discretionary Data)
AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S1.9
CVM Results := '000000'
'AC type' in AC Type := TC
Terminal Verification Results := '0000000000'
ODA Status := '00'
RRP Counter := '00'
Terminal Capabilities[1] := Card Data Input Capability
Terminal Capabilities[2] := '00'
Terminal Capabilities[3] := Security Capability
Initialize(Static Data To Be Authenticated)
Generate Unpredictable Number as specified in section 8.1 and store in the TLV
Database for TagOf(Unpredictable Number)


S1.10
Initialize(Data Needed)
Initialize(Data To Send)
Initialize(Tags To Read Yet)
IF
THEN

[IsNotEmptyList(TagOf(Tags To Read))]

AddListToList(Tags To Read, Tags To Read Yet)

ENDIF
IF
THEN

[IsEmptyList(TagOf(Tags To Read))]

AddToList(TagOf(Tags To Read), Data Needed))

ENDIF

S1.11
CLEAR Missing PDOL Data Flag

S1.12
FOR every TL entry in the PDOL
{

[IsEmpty(T)]

IF
THEN

SET Missing PDOL Data Flag
AddToList(T, Data Needed)

ENDIF

}
IF
THEN

[Missing PDOL Data Flag]

ELSE

GOTO S1.15

GOTO S1.13

ENDIF

S1.13
Prepare GET PROCESSING OPTIONS command as specified in section 5.6. Use
PDOL to create PDOL Related Data as a concatenated list of data objects without tags or lengths following the rules specified in section 4.1.4.

S1.14
Send CA(GET PROCESSING OPTIONS) Signal


S1.15
FOR every T in Tags To Read Yet
{

[IsNotEmpty(T)]

IF
THEN

AddToList(GetTLV(T), Data To Send)
RemoveFromList(T, Tags To Read Yet)

ENDIF

}

S1.16
IDS Status := '00'
DS Summary Status := '00'
Post-Gen AC Put Data Status := '00'
Pre-Gen AC Put Data Status := '00'
DS Digest H := '0000000000000000'
Initialize(Tags To Write Yet After Gen AC)
Initialize(Tags To Write Yet Before Gen AC)
IF
THEN

[IsNotEmptyList(TagOf(Tags To Write Before Gen AC))]

AddListToList(Tags To Write Before Gen AC, Tags To Write Yet Before Gen
AC)

ENDIF
IF
THEN

[IsNotEmptyList(TagOf(Tags To Write After Gen AC))]

AddListToList(Tags To Write After Gen AC, Tags To Write Yet After Gen AC)

ENDIF
IF
THEN

[IsEmptyList(TagOf(Tags To Write Before Gen AC))]

AddToList(TagOf(Tags To Write Before Gen AC), Data Needed))

ENDIF
IF
THEN

[IsEmptyList(TagOf(Tags To Write After Gen AC))]

AddToList(TagOf(Tags To Write After Gen AC), Data Needed))

ENDIF


S1.17
IF

[IsNotEmpty(TagOf(DSVN Term))
AND IsPresent(TagOf(DS Requested Operator ID)) ]

THEN

ELSE

GOTO S1.18

GOTO S1.21

ENDIF

S1.18
IF
THEN

[IsPresent(TagOf(DS ID))]

AddToList(GetTLV(TagOf(DS ID)), Data To Send)

ELSE

Add empty DS ID to Data To Send:
AddToList(TagOf(DS ID) || '00', Data To Send)

ENDIF
IF
THEN

[IsPresent(TagOf(Application Capabilities Information))]

AddToList(GetTLV(TagOf(Application Capabilities Information)), Data To
Send)

ELSE

Add empty Application Capabilities Information to Data To Send:
AddToList(TagOf(Application Capabilities Information) || '00', Data To Send)

ENDIF

S1.19
IF

[IsNotEmpty(TagOf (Application Capabilities Information)) AND
(('Data Storage Version Number' in Application Capabilities Information =
  VERSION 1)
  OR
('Data Storage Version Number' in Application Capabilities Information =
  VERSION 2))
AND IsNotEmpty(TagOf (DS ID)) ]

THEN

ELSE

GOTO S1.20

GOTO S1.21

ENDIF

S1.20
SET 'Read' in IDS Status


S1.21
IF
THEN

[Missing PDOL Data Flag is set]

GOTO S1.22

ELSE

GOTO s3 – waiting for GPO response

ENDIF

S1.22
Send DEK(Data To Send, Data Needed) Signal
Initialize(Data To Send)
Initialize(Data Needed)

S1.23
Start Timer (Time Out Value)


### 6.4  State 2 – Waiting for PDOL Data

#### 6.4.1 Local Variables

Name

Length

Format

Description

Sync Data

var.

T

L

Missing PDOL
Data Flag

var.

var.


b

b

b

b

List of data objects returned with DET
Signal

Tag of TLV encoded string

Length of TLV encoded string

Boolean used to indicate if data referenced in PDOL is not present in
the TLV Database.

#### 6.4.2 Flow Diagram

Figure 6.3 shows the flow diagram of s2 – waiting for PDOL data.
Symbols in this diagram are labelled S2.X.


Figure 6.3—State 2 Flow Diagram


s2 – waiting for PDOL dataTIMEOUTSTOPDET125Update TLV Database6S2OUT (end application)3OUT (end application)4Exit kernel7CA (GPO)10s3 – waiting for GPO responses2 – waiting for PDOL dataYesPrepare PDOL data and GPO command8NoStop Timer9MissingPDOLdata?


#### 6.4.3 Processing

S2.1
Receive TIMEOUT Signal

S2.2
Receive STOP Signal

S2.3
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := TIME OUT
Initialize(Discretionary Data)
AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S2.4
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
Initialize(Discretionary Data)
AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S2.5
Receive DET Signal with Sync Data

S2.6
UpdateWithDetData(Sync Data)


S2.7
CLEAR Missing PDOL Data Flag
FOR every TL entry in PDOL
{

[IsEmpty(T)]

IF
THEN

SET Missing PDOL Data Flag

ENDIF

}
IF
THEN

[Missing PDOL Data Flag]

GOTO s2 – waiting for PDOL data

ELSE

GOTO S2.8

ENDIF

S2.8
Prepare GET PROCESSING OPTIONS command as specified in section 5.6. Use
PDOL to create PDOL Related Data as a concatenated list of data objects without tags or lengths following the rules specified in section 4.1.4.

S2.9
Stop Timer

S2.10
Send CA(GET PROCESSING OPTIONS) Signal


### 6.5  State 3 – Waiting for GPO Response

#### 6.5.1 Local Variables

Name

Length

Format

Description

Return Code


Sync Data

var.

Parsing Result


SW12


Response
Message Data
Field

T

L

V

var. up to

var.

var.

var. up to

b

b

b

b

b

b

b

b

#### 6.5.2 Flow Diagram

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

List of data objects returned with DET
Signal

Boolean used to store result of parsing a TLV string

Status bytes

TLV encoded string included in
R-APDU of GET PROCESSING
OPTIONS

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.4 shows the flow diagram of s3 – waiting for GPO response.
Symbols in this diagram are labelled S3.X.


Figure 6.4—State 3 Flow Diagram


1s3 – waiting for GPO response6S38NoYesParse response Update TLV Database 10RASW12 = '9000'STOP4L1RSPOUT (end application)7OUT (try again)52s3 – waiting for GPO responseDETUpdate TLV DatabaseExit kernel319.2OUT (select next)Exit kernel9.1Error Indication := STATUS BYTES


11 No15No13NoYesYesParsing OK?AFL, AIP not empty?Only  mag-stripe mode supported?Yes12141S332Error Indication := PARSING ERRORCInvalid responseError Indication := CARD DATA MISSING


1716 YesNoYesNoAIP indicatesEMV mode?AB18EMV modeMag-stripe modeS323Only EMV modesupported?Error Indication := MAGSTRIPE NOT SUPPORTEDCInvalid response


3032 No31Using optimisedAFL?YesSet Active AFL to optimised EMV Mode AFLSet Active AFL to AFLAEMV mode33On device cardholder verification supported?3534Contactless Trx Limit := Trx Limit with On-device CVMContactless Trx Limit := Trx Limit without On-device CVMNoYes4S3


60 RRP supported?Generate Terminal Entropy61No4S3YesS3R1DStart Timer6364CA (EXCHANGE RELAY RESISTANCE DATA)sR1 - waiting for exchange relay resistance data responseIndicate relay resistance not performed in TVR65Prepare EXCHANGE RELAY RESISTANCE DATA command62


70 NoYes72Set Active AFL to optimized Mag-stripe AFL71Set Active AFL to AFLBAdd known data listed in Tags To Read Yetto Data To Send76Using optimized AFL?Mag-stripe mode737574Contactless Trx Limit := Trx Limit with On-device CVMContactless Trx Limit := Trx Limit without On-device CVMNoYesS35On device cardholder verification supported?


Prepare READ RECORD command8081s7 - waiting for mag stripe read record responseCA (READ RECORD)7778YesNoDEKS35Data Needed not empty OR (Data To Send not empty AND Tags To Read Yet empty)?


S3CInvalid responseExit kernelOUT (end application)90.290.1Prepare UI Request (Other Card)


#### 6.5.3 Processing

S3.1
Receive RA Signal with Response Message Data Field and SW12

S3.2
Receive DET Signal with Sync Data

S3.3
UpdateWithDetData(Sync Data)

S3.4
Receive L1RSP Signal with Return Code

S3.5
'Status' in Outcome Parameter Set := TRY AGAIN
'Start' in Outcome Parameter Set := B
'L1' in Error Indication := Return Code
Initialize(Discretionary Data)
AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S3.6
Receive STOP Signal

S3.7
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
Initialize(Discretionary Data)
AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S3.8
IF
THEN

[SW12 = '9000']

ELSE

GOTO S3.10

GOTO S3.9.1

ENDIF

S3.9.1
'L2' in Error Indication := STATUS BYTES
'SW12' in Error Indication := SW12


S3.9.2
'Field Off Request' in Outcome Parameter Set := N/A
'Status' in Outcome Parameter Set := SELECT NEXT
'Start' in Outcome Parameter Set := C
Initialize(Discretionary Data)
AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S3.10
Parsing Result := FALSE
IF

[(Length of Response Message Data Field > 0) AND
  (Response Message Data Field[1] = '77') ]

THEN

Parsing Result := ParseAndStoreCardResponse(Response Message Data Field)

ELSE

IF

[(Length of Response Message Data Field > 0) AND
  (Response Message Data Field[1] = '80') ]

THEN

Parse the Response Message Data Field according to section 5.6.3 as follows:
IF

[The length of the value field of the Response Message Data
  Field is less than 6 OR
  The length of the value field of the Response Message Data
  Field – 2 is not a multiple of 4 OR
  IsNotEmpty(TagOf(Application Interchange Profile)) OR
  IsNotEmpty(TagOf(Application File Locator)) ]

THEN

Parsing Result := FALSE

ELSE

Store the first two bytes of the value field of Response Message
Data Field in the TLV Database for tag TagOf(Application
Interchange Profile).
Store from the third up to the last byte of the value field of
Response Message Data Field in the TLV Database for tag
TagOf(Application File Locator).
Parsing Result := TRUE

ENDIF

ENDIF

ENDIF


S3.11
IF
THEN

[Parsing Result]

ELSE

GOTO S3.13

GOTO S3.12

ENDIF

S3.12
'L2' in Error Indication := PARSING ERROR

S3.13
IF

[IsNotEmpty(TagOf(Application File Locator)) AND
 IsNotEmpty(TagOf(Application Interchange Profile))]

THEN

ELSE

GOTO S3.15

GOTO S3.14

ENDIF

S3.14
'L2' in Error Indication := CARD DATA MISSING

S3.15
IF

['EMV mode contactless transactions not supported' in Kernel Configuration is
set]

THEN

ELSE

GOTO S3.17

GOTO S3.16

ENDIF

S3.16
IF
THEN

['EMV mode is supported' in Application Interchange Profile is set]

ELSE

GOTO S3.30

GOTO S3.17

ENDIF


S3.17
IF

['Mag-stripe mode contactless transactions not supported' in Kernel
Configuration is set]

THEN

ELSE

GOTO S3.18

GOTO S3.70

ENDIF

S3.18
'L2' in Error Indication := MAGSTRIPE NOT SUPPORTED


EMV Mode

S3.30
IF

[(GetLength(TagOf(Application File Locator)) ≥ 4) AND
  (Application File Locator[1:4] = '08010100') AND
  'Mag-stripe mode contactless transactions not supported' in Kernel
Configuration is not set ]

THEN

ELSE

GOTO S3.32

GOTO S3.31

ENDIF

S3.31
Active AFL := Application File Locator

S3.32
Active AFL := Application File Locator[5:n], where n =
GetLength(TagOf(Application File Locator))

S3.33
IF

['On device cardholder verification is supported' in Application Interchange
Profile is set AND
'On device cardholder verification supported' in Kernel Configuration is set]

THEN

ELSE

GOTO S3.35

GOTO S3.34

ENDIF

S3.34
Reader Contactless Transaction Limit := Reader Contactless Transaction Limit (No
On-device CVM)

S3.35
Reader Contactless Transaction Limit := Reader Contactless Transaction Limit (On- device CVM)


S3.60
IF

['Relay resistance protocol supported' in Kernel Configuration is set AND
'Relay resistance protocol is supported' in Application Interchange Profile is set]

THEN

ELSE

GOTO S3.61

GOTO S3.65

ENDIF

S3.61
Generate Unpredictable Number as specified in section 8.1 and store in the TLV
Database for TagOf(Unpredictable Number)

Terminal Relay Resistance Entropy := Unpredictable Number

S3.62
Prepare EXCHANGE RELAY RESISTANCE DATA command as specified in section 5.3.

S3.63
A timer is started to measure the time taken by the EXCHANGE RELAY
RESISTANCE DATA command
Start Timer ()

S3.64
Send CA(EXCHANGE RELAY RESISTANCE DATA) Signal

S3.65
'Relay resistance performed' in Terminal Verification Results :=
RRP NOT PERFORMED


Mag-stripe Mode

S3.70
IF

[(GetLength(TagOf(Application File Locator)) ≥ 4) AND
  (Application File Locator[1:4] = '08010100') ]

THEN

ELSE

GOTO S3.72

GOTO S3.71

ENDIF

S3.71
Active AFL := Application File Locator

S3.72
Active AFL := Application File Locator[1:4]

S3.73
IF

['On device cardholder verification is supported' in Application Interchange
Profile is set AND
'On device cardholder verification supported' in Kernel Configuration is set]

THEN

ELSE

GOTO S3.75

GOTO S3.74

ENDIF

S3.74
Reader Contactless Transaction Limit := Reader Contactless Transaction Limit (No
On-device CVM)

S3.75
Reader Contactless Transaction Limit := Reader Contactless Transaction Limit (On- device CVM)

S3.76
FOR every entry T in Tags To Read Yet
{

[IsNotEmpty(T)]

IF
THEN

AddToList(GetTLV(T), Data To Send)
RemoveFromList(T, Tags To Read Yet)

ENDIF

}


S3.77
IF

[IsNotEmptyList(Data Needed) OR
 (IsNotEmptyList(Data To Send) AND IsEmptyList(Tags To Read Yet))]

THEN

ELSE

GOTO S3.78

GOTO S3.80

ENDIF

S3.78
Send DEK(Data To Send, Data Needed) Signal
Initialize(Data To Send)
Initialize(Data Needed)

S3.80
Build command data for READ RECORD for the first record indicated by Active AFL as defined in section 5.8

S3.81
Send CA(READ RECORD) Signal


Invalid Response

S3.90.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S3.90.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
Initialize(Discretionary Data)
AddToList(GetTLV(TagOf(Error Indication)), Discretionary Data)
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


### 6.6  State R1 – Waiting for Exchange Relay

Resistance Data Response

#### 6.6.1 Local Variables

Name

Length

Format

Description

Return Code


Sync Data

var.

Parsing Result


SW12


Response
Message Data
Field

var. up to

Time Taken


T

L

V

var.

var.

var. up to

#### 6.6.2 Flow Diagram

b

b

b

b

b

b

b

b

b

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

List of data objects returned with DET
Signal

Boolean used to store result of parsing a TLV string

Status bytes

TLV encoded string included in
R-APDU of EXCHANGE RELAY
RESISTANCE DATA

Time of processing the EXCHANGE
RELAY RESISTANCE DATA command measured by Timer.
Time Taken is expressed in microseconds.

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.5 shows the flow diagram of SR1 – waiting for exchange relay
resistance data response. Symbols in this diagram are labelled SR1.X.


6  Kernel State Diagrams
Kernel 2 Spec v2.6  6.6  State R1 – Waiting for Exchange Relay Resistance Data Response

Figure 6.5—State R1 Flow Diagram


9sR1 – waiting for exchange relay resistance data response6SR111NoYesParse response Update TLV Database 14RASW12 = '9000'STOP3L1RSPOUT (end application)8OUT (end application)5.21sR1 – waiting for exchange relay resistance data responseDETUpdate TLV DatabaseExit kernel21Exit kernelOUT (end application)1312Stop TimerCompute Time Taken10Prepare UI Request (Other Card)Stop Timer4Stop Timer75.1Prepare UI Request (Try Again)


15 NoParsing OK?1Exit kernelOUT (end application)1716YesCalculate Measured RRP Time18SR122Repeat EXCHANGE RELAY RESISTANCE DATA   command?Generate Terminal Entropy23Yes3No2Prepare UI Request (Other Card)Exit kernelOUT (end application)2120Prepare UI Request (Other Card)19Measured RRP Time < Minimum Time?YesNo

6  Kernel State Diagrams
Kernel 2 Spec v2.6  6.6  State R1 – Waiting for Exchange Relay Resistance Data Response


SR12Increment RRP Counter24Start Timer26Prepare EXCHANGE RELAY RESISTANCE DATA command2527CA (EXCHANGE RELAY RESISTANCE DATA)sR1 - waiting for exchange relay resistance data response


SR13Set 'Relay resistance time limits exceeded' in TVR29Yes2830Set 'Relay resistance threshold exceeded' in TVR31YesNoNoIndicate relay resistance performed in TVR32S3R1DTime Exceeds Limits?Accuracy threshold exceeded?

6  Kernel State Diagrams
Kernel 2 Spec v2.6  6.6  State R1 – Waiting for Exchange Relay Resistance Data Response

#### 6.6.3 Processing

SR1.1
Receive DET Signal with Sync Data

SR1.2
UpdateWithDetData(Sync Data)

SR1.3
Receive L1RSP Signal with Return Code

SR1.4
Stop Timer

SR1.5.1
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

SR1.5.2
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

SR1.6
Receive STOP Signal

SR1.7
Stop Timer

SR1.8
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

SR1.9
Receive RA Signal with Response Message Data Field and SW12

SR1.10
Stop Timer
Compute Time Taken from the start and stop times.


SR1.11
IF
THEN

[SW12 = '9000']

ELSE

GOTO SR1.14

GOTO SR1.12

ENDIF

SR1.12
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

SR1.13
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := STATUS BYTES
'SW12' in Error Indication := SW12
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

SR1.14
Parsing Result := FALSE
IF

[(Length of Response Message Data Field > 11) AND
(Response Message Data Field[1] = '80') AND
Length of the value field of the Response Message Data Field = 10]

THEN

Store the first four bytes of the value field of Response Message Data Field in
the TLV Database for tag TagOf(Device Relay Resistance Entropy).
Store from the fifth up to the sixth byte of the value field of Response Message
Data Field in the TLV Database for tag TagOf(Min Time For Processing Relay
Resistance APDU).
Store from the seventh up to the eighth byte of the value field of Response
Message Data Field in the TLV Database for tag TagOf(Max Time For
Processing Relay Resistance APDU).
Store from the ninth up to the tenth byte of the value field of Response Message
Data Field in the TLV Database for tag TagOf(Device Estimated Transmission
Time For Relay Resistance R-APDU).
Parsing Result := TRUE

ENDIF


6  Kernel State Diagrams
Kernel 2 Spec v2.6  6.6  State R1 – Waiting for Exchange Relay Resistance Data Response

SR1.15
IF
THEN

[Parsing Result]

ELSE

GOTO SR1.18

GOTO SR1.16

ENDIF

SR1.16
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

SR1.17
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := PARSING ERROR
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

SR1.18
Measured Relay Resistance Processing Time := (Time Taken / 100) – Terminal
Expected Transmission Time For Relay Resistance C-APDU – MIN (Device
Estimated Transmission Time For Relay Resistance R-APDU , Terminal Expected
Transmission Time For Relay Resistance R-APDU)

Note that the implementation should compensate for any known fixed timing latency.
All implementations will have some inevitable delay between starting the timer and sending the C-APDU and between receiving the R-APDU and stopping the timer.  If
this latency is predictable and can be compensated for by the implementation then it does not need to be compensated by increasing the maximum grace period.

SR1.19
IF

[Measured Relay Resistance Processing Time < (Minimum Time For
Processing Relay Resistance APDU – Minimum Relay Resistance Grace
Period)]

THEN

ELSE

GOTO SR1.20

GOTO SR1.22

ENDIF


SR1.20
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

SR1.21
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := CARD DATA ERROR
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

SR1.22
IF

[(RRP Counter < 2) AND
Measured Relay Resistance Processing Time > Max Time For Processing
Relay Resistance APDU + Maximum Relay Resistance Grace Period]

THEN

ELSE

GOTO SR1.23

GOTO SR1.28

ENDIF

SR1.23
Generate Unpredictable Number as specified in section 8.1 and store in the TLV
Database for TagOf(Unpredictable Number)

Terminal Relay Resistance Entropy := Unpredictable Number

SR1.24
RRP Counter := RRP Counter + 1

SR1.25
Prepare EXCHANGE RELAY RESISTANCE DATA command as specified in section 5.3.

SR1.26
A timer is started to measure the time taken by the EXCHANGE RELAY
RESISTANCE DATA command
Start Timer ()

SR1.27
Send CA(EXCHANGE RELAY RESISTANCE DATA) Signal


6  Kernel State Diagrams
Kernel 2 Spec v2.6  6.6  State R1 – Waiting for Exchange Relay Resistance Data Response

SR1.28
IF

[Measured Relay Resistance Processing Time > (Max Time For Processing
Relay Resistance APDU + Maximum Relay Resistance Grace Period)]

THEN

ELSE

GOTO SR1.29

GOTO SR1.30

ENDIF

SR1.29
SET 'Relay resistance time limits exceeded' in Terminal Verification Results

SR1.30
IF

[((Device Estimated Transmission Time For Relay Resistance R-APDU /
Terminal Expected Transmission Time For Relay Resistance R-APDU) * 100
< Relay Resistance Transmission Time Mismatch Threshold)
OR
((Terminal Expected Transmission Time For Relay Resistance R-APDU /
Device Estimated Transmission Time For Relay Resistance R-APDU) * 100 <
Relay Resistance Transmission Time Mismatch Threshold)
OR
((Measured Relay Resistance Processing Time – Min Time For Processing
Relay Resistance APDU) > Relay Resistance Accuracy Threshold)]

THEN

ELSE

GOTO SR1.31

GOTO SR1.32

ENDIF

SR1.31
SET 'Relay resistance threshold exceeded' in Terminal Verification Results

SR1.32
'Relay resistance performed' in Terminal Verification Results := RRP PERFORMED


### 6.7  States 3, R1 – Common Processing

#### 6.7.1 Local Variables

Local variables for common processing are defined in states 3 and R1.

#### 6.7.2 Flow Diagram

Figure 6.6 shows the flow diagram for common processing between states 3 and R1.
Symbols in this diagram are labelled S3R1.X.


Figure 6.6—States 3 and R1 – Common Processing – Flow Diagram


1 Any GET DATA to be done?Prepare GET DATA command2Prepare READ RECORD command73CA (GET DATA)8NoCA (READ RECORD)DS3R1Next Cmd := GET DATA4Next Cmd := READ RECORD965Active AFL empty?YesNo6CInvalid response(see State 3)Error Indication := CARD DATA ERRORYes


1210 Add IDS data to Data To SendClear IDS Read FlagYesIDS Read Flag set?11136S3R1NoAdd known data listed in Tags To Read Yetto Data To Send147Continue IDS?NoYes


15 Data Needed not empty OR (Data To Send not empty AND Tags To Read Yet empty)?16YesNoDEK7S3R11817Card andKernel supportCDA?YesIDS Read Flag set?Set CDA FlagSet ODA not performed in TVRNoYesNo20198


21 S3R1s5 – waiting forget data responses4 – waiting for EMV read record responseNext Cmd ?GET DATAREAD RECORD8


#### 6.7.3 Processing

S3R1.1
Active Tag := GetNextGetDataTagFromList(Tags To Read Yet)
IF
THEN

[Active Tag = NULL]

ELSE

GOTO S3R1.5

GOTO S3R1.2

ENDIF

S3R1.2
Build GET DATA command for Active Tag as defined in section 5.5

S3R1.3
Send CA(GET DATA) Signal

S3R1.4
'Next Cmd' in Next Cmd := GET DATA

S3R1.5
IF
THEN

[Active AFL is empty]

ELSE

GOTO S3R1.6

GOTO S3R1.7

ENDIF

S3R1.6
'L2' in Error Indication := CARD DATA ERROR

S3R1.7
Build READ RECORD command for the first record indicated by Active AFL as defined in section 5.8

S3R1.8
Send CA(READ RECORD) Signal

S3R1.9
'Next Cmd' in Next Cmd := READ RECORD


S3R1.10
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO S3R1.11

GOTO S3R1.14

ENDIF

S3R1.11
IF
THEN

[IsNotEmpty(TagOf(DS Slot Availability))]

AddToList(GetTLV(TagOf(DS Slot Availability)), Data To Send)

ENDIF
IF
THEN

[IsNotEmpty(TagOf(DS Summary 1))]

AddToList(GetTLV(TagOf(DS Summary 1)), Data To Send)

ENDIF
IF
THEN

[IsNotEmpty(TagOf(DS Unpredictable Number))]

AddToList(GetTLV(TagOf(DS Unpredictable Number)), Data To Send)

ENDIF
IF
THEN

[IsNotEmpty(TagOf(DS Slot Management Control))]

AddToList(GetTLV(TagOf(DS Slot Management Control)), Data To Send)

ENDIF
IF
THEN

[IsPresent(TagOf(DS ODS Card))]

AddToList(GetTLV(TagOf(DS ODS Card)), Data To Send)

ENDIF
AddToList(GetTLV(TagOf(Unpredictable Number)), Data To Send)


S3R1.12
Continue with IDS when:
  DS Requested Operator ID is not known by the Card, but all the necessary data

objects are returned by the Card to perform an IDS write, or

  DS Requested Operator ID is known by the Card

This is done as follows:
IF

[(IsNotEmpty(TagOf(DS Slot Availability)) AND
  IsNotEmpty(TagOf(DS Summary 1))  AND
  IsNotEmpty(TagOf(DS Unpredictable Number))  AND
  IsNotPresent(TagOf (DS ODS Card)))
OR
 (IsNotEmpty(TagOf(DS Summary 1)) AND
  IsPresent(TagOf (DS ODS Card))) ]

THEN

ELSE

GOTO S3R1.14

GOTO S3R1.13

ENDIF

S3R1.13
CLEAR 'Read' in IDS Status

S3R1.14
FOR every entry T in Tags To Read Yet
{

[IsNotEmpty(T)]

IF
THEN

AddToList(GetTLV(T), Data To Send)
RemoveFromList(T, Tags To Read Yet)

ENDIF

}

S3R1.15
IF

[IsNotEmptyList(Data Needed) OR
(IsNotEmptyList(Data To Send) AND IsEmptyList(Tags To Read Yet))]

THEN

ELSE

GOTO S3R1.16

GOTO S3R1.17

ENDIF


S3R1.16
Send DEK(Data To Send, Data Needed) Signal
Initialize(Data To Send)
Initialize(Data Needed)

S3R1.17
IF

['CDA supported' in Application Interchange Profile is set
AND  'CDA' in Terminal Capabilities is set)]

THEN

GOTO S3R1.19

ELSE

GOTO S3R1.18

ENDIF

S3R1.18
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO S3R1.19

GOTO S3R1.20

ENDIF

S3R1.19
SET 'CDA' in ODA Status

S3R1.20
SET 'Offline data authentication was not performed' in Terminal Verification Results

S3R1.21
IF
THEN

['Next Cmd' in Next Cmd = READ RECORD]

GOTO s4 – waiting for EMV read record response

ELSE

GOTO s5 – waiting for get data response

ENDIF


### 6.8  State 4 – Waiting for EMV Read Record

Response

#### 6.8.1 Local Variables

Name

Length

Format

Description

Return Code


Sync Data

var.

Parsing Result


SW12

Record

Signed Flag

Sfi

T

L

V


var. up to


var.

var.

var. up to

#### 6.8.2 Flow Diagram

b

b

b

b

b

b

b

b

b

b

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

List of data objects returned with DET
Signal

Boolean used to store result of parsing a TLV string

Status bytes

Response Message Data Field of the
R-APDU of READ RECORD

Boolean used to indicate if current record is signed

SFI of current record

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.7 shows the flow diagram of s4 – waiting for EMV read record
response. Symbols in this diagram are labelled S4.X.

Note: The preparation of data read from the Card for offline data authentication
begins in the following flow diagram. While the implementer may follow the steps described here, it is also possible to optimize the process as described in Annex C.


Figure 6.7—State 4 Flow Diagram


s4 - waiting for EMV read record responseDET Update TLV Databases4 - waiting for EMV read record responseExit kernelSTOP13472L1RSPRAOUT (end application)8S46OUT (end application)9Exit kernelSW12 = '9000'NoYes11Record is signed?CLEAR Signed Flag13SET Signed Flag12YesNo15OUT (end application)10.210.1Prepare UI Request (Other Card)Prepare UI Request (Try Again)


1915 GET DATA to be done?Prepare GET DATAYesCA (GET DATA)Active AFL empty?No1617CA (READ RECORD)Prepare READ RECORD2122Next Cmd := GET DATA18Next Cmd := READ RECORD23Next Cmd := NONE20YesNoS412Update Active AFL14


Parse responseUpdate TLV DatabaseParse CDOL1 Update Data NeededYesNo2425Parsing OK?28CDOL1 included inrecord?29NoS42426Next Cmd = NONE ?s4' – terminate on next RAExit kernelNoYesOUT (end application)27.227.1Prepare UI Request (Other Card)


3431 Parse DSDOL Update Data NeededYesNoNoAIDS Read Flag set ?NoYesCDA Flag set AND Signed Flag set?Include record in Static Data To Be AuthenticatedYes30DSDOL included inrecord?3335S44S45632Slot locked ?YesNo


#### 6.8.3 Processing

S4.1
Receive DET Signal with Sync Data

S4.2
UpdateWithDetData(Sync Data)

S4.3
Receive RA Signal with Record and SW12

S4.4
Receive L1RSP Signal with Return Code

S4.5
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S4.6
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S4.7
Receive STOP Signal

S4.8
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal


S4.9
IF
THEN

[SW12 = '9000']

ELSE

GOTO S4.11

GOTO S4.10.1

ENDIF

S4.10.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S4.10.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := STATUS BYTES
'SW12' in Error Indication := SW12
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S4.11
IF
THEN

[Active AFL indicates first record (i.e. current record) is signed]

ELSE

GOTO S4.12

GOTO S4.13

ENDIF

S4.12
SET Signed Flag

S4.13
CLEAR Signed Flag

S4.14
Sfi := SFI of first record in Active AFL
Remove first record from Active AFL


S4.15
Active Tag := GetNextGetDataTagFromList (Tags To Read Yet)
IF
THEN

[Active Tag is not NULL]

ELSE

GOTO S4.16

GOTO S4.19

ENDIF

S4.16
Prepare GET DATA command for Active Tag as specified in section 5.5

S4.17
Send CA(GET DATA command) Signal

S4.18
'Next Cmd' in Next Cmd := GET DATA

S4.19
IF
THEN

[Active AFL is empty]

ELSE

GOTO S4.20

GOTO S4.21

ENDIF

S4.20
'Next Cmd' in Next Cmd := NONE

S4.21
Prepare READ RECORD command for first record in Active AFL as specified in section 5.8

S4.22
Send CA(READ RECORD command) Signal

S4.23
'Next Cmd' in Next Cmd := READ RECORD


S4.24
IF
THEN

[Sfi ≤ 10]

[(Length of Record > 0) AND (Record[1] = '70')]

Parsing Result := ParseAndStoreCardResponse(Record)

IF
THEN

ELSE

Parsing Result := FALSE

ENDIF

ELSE

Processing of records in proprietary files is beyond the scope of this specification

ENDIF

S4.25
IF
THEN

[Parsing Result]

ELSE

GOTO S4.28

GOTO S4.26

ENDIF

S4.26
IF
THEN

['Next Cmd' in Next Cmd = NONE]

GOTO S4.27.1

ELSE

GOTO s4' – terminate on next RA

ENDIF

S4.27.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S4.27.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := PARSING ERROR
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


S4.28
IF
THEN

[Record includes data object with tag equal to TagOf(CDOL1)]

ELSE

GOTO S4.29

GOTO S4.30

ENDIF

S4.29
FOR every TL in CDOL1
{

[IsEmpty(T)]

IF
THEN

AddToList(T, Data Needed)

ENDIF

}

S4.30
IF
THEN

[Record includes data object with tag equal to TagOf(DSDOL)]

ELSE

GOTO S4.31

GOTO S4.34

ENDIF

S4.31
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO S4.32

GOTO S4.34

ENDIF

S4.32
IF

[IsNotEmpty(TagOf(DS Slot Management Control)) AND
  'Locked slot' in DS Slot Management Control is set]

THEN

ELSE

GOTO S4.34

GOTO S4.33

ENDIF


S4.33
FOR every TL in DSDOL
{

[IsEmpty(T)]

IF
THEN

AddToList(T, Data Needed)

ENDIF

}

S4.34
IF
THEN

[Signed Flag AND 'CDA' in ODA Status is set]

ELSE

GOTO S4.35

GOTO S456.1

ENDIF

S4.35
IF
THEN

[Sfi ≤ 10]

IF

[Enough space left in Static Data To Be Authenticated to append
Record (without tag '70' and length)]

THEN

Append Record (excluding tag '70' and length) at the end of Static
Data To Be Authenticated

ELSE

SET 'CDA failed' in Terminal Verification Results

ENDIF

ELSE

IF

THEN

[(Record[1] = '70') AND
  Record is TLV encoded AND
  Enough space left in Static Data To Be Authenticated to append
  Record]

Append Record (including tag '70' and length) at the end of Static Data
To Be Authenticated

ELSE

SET 'CDA failed' in Terminal Verification Results

ENDIF

ENDIF


### 6.9  State 4' – Terminate on Next RA

#### 6.9.1 Local Variables

None

#### 6.9.2 Flow Diagram

Figure 6.8 shows the flow diagram of s4' – terminate on next RA.
Symbols in this diagram are labelled S4'.X.


Figure 6.8—State 4' Flow Diagram


s4' – terminate on next RARASTOPL1RSP123Exit kernelOUT (end application)5OUT (end application)4.2S4'Exit kernel4.1Prepare UI Request (Other Card)


#### 6.9.3 Processing

S4'.E1
Receive RA Signal

S4'.E2
Receive L1RSP Signal

S4'.E3
Receive STOP Signal

S4'.E4.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S4'.E4.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := PARSING ERROR
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S4'.E5
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal


### 6.10  State 5 – Waiting for Get Data Response

#### 6.10.1  Local Variables

Name

Length

Format

Description

Return Code


Sync Data

var.

Parsing Result

SW12


Response Message
Data Field

var. up to

Current Tag

T

L

V

var.

var.

var.

var. up to

#### 6.10.2  Flow Diagram

b

b

b

b

b

b

b

b

b

Value returned with L1RSP
Signal (TIME OUT ERROR,
PROTOCOL ERROR,
TRANSMISSION ERROR)

List of data objects returned with DET Signal

Boolean used to store result of parsing a TLV string

Status bytes

TLV encoded string included in
R-APDU of GET DATA

Tag indicating the tag of the current GET DATA

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.9 shows the flow diagram of s5 – waiting for get data
response. Symbols in this diagram are labelled S5.X.


Figure 6.9—State 5 Flow Diagram


Update TLV Databases5 - waiting for get data responses5 - waiting for get data responseRADET STOPL1RSP13472Exit kernelOUT (end application)8S51Current Tag := Active Tag96OUT (end application)5Prepare UI Request (Try Again)


1410 GET DATA to be done?Prepare GET DATAYesCA (GET DATA)Active AFL empty?No1112CA (READ RECORD)Prepare READ RECORD1617Next Cmd := GET DATA13Next Cmd := READ RECORD18Next Cmd := NONE15YesNoS512


212023242219 Parse responseUpdate TLV databaseParsing OKUpdate Data To SendYesUpdate Data To Send (L=0)NoNoACurrent Tag = Tag in R-APDU?YesNoSW12 = '9000'YesS52S456


#### 6.10.3  Processing

S5.1
Receive DET Signal with Sync Data

S5.2
UpdateWithDetData(Sync Data)

S5.3
Receive RA Signal with Response Message Data Field and SW12

S5.4
Receive L1RSP Signal with Return Code

S5.5
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S5.6
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S5.7
Receive STOP Signal

S5.8
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S5.9
Current Tag := Active Tag


S5.10
Active Tag := GetNextGetDataTagFromList (Tags To Read Yet)
IF
THEN

[Active Tag is not NULL]

ELSE

GOTO S5.11

GOTO S5.14

ENDIF

S5.11
Prepare GET DATA command for Active Tag as specified in section 5.5

S5.12
Send CA(GET DATA command) Signal

S5.13
'Next Cmd' in Next Cmd := GET DATA

S5.14
IF
THEN

[Active AFL is empty]

ELSE

GOTO S5.15

GOTO S5.16

ENDIF

S5.15
'Next Cmd' in Next Cmd := NONE

S5.16
Prepare READ RECORD command for first record in Active AFL as specified in section 5.8

S5.17
Send CA(READ RECORD command) Signal

S5.18
'Next Cmd' in Next Cmd := READ RECORD

S5.19
IF
THEN

[SW12 = '9000']

ELSE

GOTO S5.20

GOTO S5.24

ENDIF


S5.20
Parsing Result := ParseAndStoreCardResponse(Response Message Data Field)

Retrieve T, L and V from Response Message Data Field

Table 6.1—Response Message Data Field

T

L

V

S5.21
IF
THEN

[Parsing Result]

ELSE

GOTO S5.22

GOTO S5.24

ENDIF

S5.22
IF
THEN

[Current Tag = T]

ELSE

GOTO S5.23

GOTO S5.24

ENDIF

S5.23
AddToList(TLV, Data To Send)

S5.24
Add Current Tag with zero length to Data To Send:
AddToList(Current Tag || '00', Data To Send)


### 6.11  State 6 – Waiting for EMV Mode First Write Flag

#### 6.11.1  Local Variables

Name

Length

Type

Description

Sync Data

var.

var.

var.

T

L

V

b

b

b

List of data objects returned with DET Signal

Tag of TLV encoded string

Length of TLV encoded string

var. up to 252  b

Value of TLV encoded string

#### 6.11.2  Flow Diagram

Figure 6.10 shows the flow diagram of s6 – waiting for EMV mode first
write flag. Symbols in this diagram are labelled S6.X.


Figure 6.10—State 6 Flow Diagram


s6 - waiting for EMV mode first write flagTIMEOUTSTOPDETExit kernelUpdate TLV Database1652OUT (end application)3OUT (end application)4S6Stop Timer71


8 GET DATA to be done?Prepare GET DATAYesCA (GET DATA)No910Next Cmd := GET DATA11Next Cmd := NONE12AS61S456


#### 6.11.3  Processing

S6.1
Receive TIMEOUT Signal

S6.2
Receive STOP Signal

S6.3
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := TIME OUT
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S6.4
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S6.5
Receive DET Signal with Sync Data

S6.6
UpdateWithDetData(Sync Data)

S6.7
Stop Timer

S6.8
Active Tag := GetNextGetDataTagFromList (Tags To Read Yet)
IF
THEN

[Active Tag is not NULL]

ELSE

GOTO S6.9

GOTO S6.12

ENDIF

S6.9
Prepare GET DATA command for Active Tag as specified in section 5.5

S6.10
Send CA(GET DATA command) Signal

S6.11
'Next Cmd' in Next Cmd := GET DATA


S6.12
'Next Cmd' in Next Cmd := NONE


### 6.12  States 4, 5, and 6 – Common Processing

#### 6.12.1  Local Variables

Local variables for common processing are defined in states 4, 5, and 6.

#### 6.12.2  Flow Diagram

Figure 6.11 shows the flow diagram for common processing between states 4, 5,
and 6. Symbols in this diagram are labelled S456.X.


Figure 6.11—States 4, 5, and 6 – Common Processing – Flow Diagram


531 Next Cmd ?Data To Send not empty AND Tags To Read Yet empty?DEKYesNos4 - waiting for EMV read record responseREAD RECORDNONEYesNoAdd known data listed in Tags To Read Yet to Data To SendA24s5 - waiting for get data responseGET DATAS45612Proceed To First Write Flag is empty?


  DEK Start Timers6 - waiting for EMV mode first write flagAdd Proceed To First Write Flag to Data NeededAdd known data listed in Tags To Read Yet to Data To Send679103S45611Proceed To First Write Flag = '00'YesNo128NoYesData Needed not empty OR (Data To Send not empty AND Tags To Read Yet empty)?


18161412 Max Trans Amount Limit exceeded?YesAmount Authorized present and not empty?YesNoNoMandatorydata objectspresent?OUT (end application)Exit kernel13S4563NoExit kernelIDS Read Flag set?Yes5Yes4NoExit kernelOUT (select next)15OUT (end application)17.217.1Prepare UI Request (Other Card)


2422 CDA Flag?Check mandatory data objects for CDAUpdate TVRNo  DEK Data To Send empty?NoYesAdd known data listed in Tags To Read Yet to Data To SendYesYes212325S45657819DS ID = PAN || PAN Seq Nr ?4NoExit kernelOUT (end application)20.220.1Prepare UI Request (Other Card)


2630 CVM Limit exceeded?CVM Capability := CVM Capability – CVM RequiredCVM Capability := CVM Capability – No CVM RequiredYesNoInclude AIP in Static Data To Be Authenticated283233SDA Tag List includes only AIP?YesNoS4567810Set Receipt in Outcome Parameter Set31OUT (end application)27.227.1Exit kernelPrepare UI Request (Other Card)


Process pre-gen ac balance readingProcessing RestrictionsCVM SelectionTerminal Action Analysis3435363937Floor Limit exceeded?Set ‘Transaction exceeds floor limit’ in TVRYes38NoS4561011


444342 Pre GEN AC PUT DATA?Prepare PUT DATA Update Tags To Write Yet Before Gen ACCA (PUT DATA)Yess12 - waiting for put data response before generate ACRecovery supported?NoYesNo5150Torn Transaction?If yes, store reference to torn record in Torn EntryNoS4561112YesPrepare GENERATE ACCA (GENERATE AC)s9 - waiting for generate AC response - 14546


S456Prepare RECOVER AC CA (RECOVER AC)s10 - waiting for recover ac response494812Copy record referenced by Torn Entry in Torn Temp Record47


#### 6.12.3  Processing

S456.1
IF
THEN

['Next Cmd' in Next Cmd = READ RECORD]

GOTO S456.2

ELSE

IF ['Next Cmd' in Next Cmd = GET DATA]
THEN

GOTO s5 – waiting for get data response

ELSE

GOTO S456.5

ENDIF

ENDIF

S456.2
FOR every T in Tags To Read Yet
{

[IsNotEmpty(T)]

IF
THEN

AddToList(GetTLV(T), Data To Send)
RemoveFromList(T, Tags To Read Yet)

ENDIF

}

S456.3
IF
THEN

[IsNotEmptyList(Data To Send) AND IsEmptyList(Tags To Read Yet)]

GOTO S456.4

ELSE

GOTO s4 – waiting for EMV read record response

ENDIF

S456.4
Send DEK(Data To Send, Data Needed) Signal
Initialize(Data To Send)
Initialize(Data Needed)


S456.5
IF
THEN

[IsEmpty(TagOf(Proceed To First Write Flag))]

ELSE

GOTO S456.6

GOTO S456.11

ENDIF

S456.6
AddToList (TagOf (Proceed To First Write Flag), Data Needed)

S456.7
FOR every T in Tags To Read Yet
{

[IsNotEmpty(T)]

IF
THEN

AddToList(GetTLV(T), Data To Send)
RemoveFromList(T, Tags To Read Yet)

ENDIF

}

S456.8
IF

[IsNotEmptyList(Data Needed) OR
 (IsNotEmptyList(Data To Send) AND IsEmptyList(Tags To Read Yet))]

THEN

GOTO S456.9

ELSE

GOTO S456.10

ENDIF

S456.9
Send DEK(Data To Send, Data Needed) Signal
Initialize(Data To Send)
Initialize(Data Needed)

S456.10
Start Timer (Time Out Value)


S456.11
IF

[IsPresent(TagOf(Proceed To First Write Flag)) AND
 (Proceed To First Write Flag = '00')]

THEN

GOTO S456.7

ELSE

GOTO S456.12

ENDIF

S456.12
IF
THEN

[IsNotEmpty(TagOf(Amount, Authorized (Numeric)))]

ELSE

GOTO S456.14

GOTO S456.13

ENDIF

S456.13
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := AMOUNT NOT PRESENT
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S456.14
IF
THEN

[Amount, Authorized (Numeric) > Reader Contactless Transaction Limit]

ELSE

GOTO S456.15

GOTO S456.16

ENDIF

S456.15
'Field Off Request' in Outcome Parameter Set := N/A
'Status' in Outcome Parameter Set := SELECT NEXT
'Start' in Outcome Parameter Set := C
'L2' in Error Indication := MAX LIMIT EXCEEDED
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal


S456.16
Check if all mandatory data objects are present in the TLV Database

Table 6.2—Mandatory EMV Mode Data Objects

Data Object

Application Expiration Date

Application PAN

CDOL1

IF

[IsNotEmpty(TagOf(Application Expiration Date)) AND
  IsNotEmpty(TagOf(Application PAN)) AND
  IsNotEmpty(TagOf(CDOL1))]

THEN

GOTO S456.18

ELSE

GOTO S456.17.1

ENDIF

S456.17.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S456.17.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := CARD DATA MISSING
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S456.18
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO S456.19

GOTO S456.21

ENDIF


S456.19
Concatenate from left to right the Application PAN (without any 'F' padding) with the
Application PAN Sequence Number (if the Application PAN Sequence Number is not present, then it is replaced by a '00' byte). The result, Y, must be padded to the left
with a hexadecimal zero if necessary to ensure whole bytes. It must also be padded to the left with hexadecimal zeroes if necessary to ensure a minimum length of 8 bytes.
IF
THEN

[DS ID = Y]

GOTO S456.21

ELSE

GOTO S456.20.1

ENDIF

S456.20.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S456.20.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := CARD DATA ERROR
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S456.21
FOR every T in Tags To Read Yet
{


[IsPresent(T)]

IF
THEN

AddToList(GetTLV(T), Data To Send)

ELSE

IF [IsKnown(T)]
THEN

Add an empty data object with tag T to Data To Send if the
TLV Database does not include a data object with tag T:
AddToList(T || '00', Data To Send)

ENDIF

ENDIF
RemoveFromList(T, Tags To Read Yet)

}

S456.22
IF
THEN

[IsEmptyList(Data To Send)]

ELSE

GOTO S456.24

GOTO S456.23

ENDIF

S456.23
Send DEK(Data To Send) Signal
Initialize(Data To Send)

S456.24
IF
THEN

['CDA' in ODA Status is set]

ELSE

GOTO S456.25

GOTO S456.30

ENDIF


S456.25
Check if all mandatory Card data objects for CDA are present in the TLV Database

Table 6.3—Mandatory Card CDA Data Objects

Data Object

CA Public Key Index (Card)

Issuer Public Key Certificate

Issuer Public Key Exponent

ICC Public Key Certificate

ICC Public Key Exponent

Static Data Authentication Tag List

IF

[NOT (
  IsNotEmpty(TagOf(CA Public Key Index (Card))) AND
  IsNotEmpty(TagOf(Issuer Public Key Certificate)) AND
  IsNotEmpty(TagOf(Issuer Public Key Exponent)) AND
  IsNotEmpty(TagOf(ICC Public Key Certificate)) AND
  IsNotEmpty(TagOf(ICC Public Key Exponent)) AND
  IsNotEmpty(TagOf(Static Data Authentication Tag List))
  )]

THEN

SET 'ICC data missing' in Terminal Verification Results
SET 'CDA failed' in Terminal Verification Results

ENDIF
IF

[The CA Public Key Index (Card) is not present in the CA Public Key
Database]

THEN

SET 'CDA failed' in Terminal Verification Results

ENDIF

S456.26
IF

[IsNotEmpty(TagOf(Static Data Authentication Tag List)) AND
 (Static Data Authentication Tag List = '82')]

THEN

GOTO S456.28

ELSE

GOTO S456.27.1

ENDIF


S456.27.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S456.27.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := CARD DATA ERROR
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)) ,
GetTLV(TagOf(User Interface Request Data))) Signal

S456.28
IF

[Enough space left in Static Data To Be Authenticated to append Application
Interchange Profile]

THEN

Append Application Interchange Profile at the end of Static Data To Be
Authenticated

ELSE

SET 'CDA failed' in Terminal Verification Results

ENDIF

S456.30
IF
THEN

[Amount, Authorized (Numeric) > Reader CVM Required Limit]

ELSE

GOTO S456.31

GOTO S456.33

ENDIF

S456.31
'Receipt' in Outcome Parameter Set := YES

S456.32
Terminal Capabilities[2] := CVM Capability – CVM Required

S456.33
Terminal Capabilities[2] := CVM Capability – No CVM Required

S456.34
Process pre-generate AC balance reading as specified in section 7.1

S456.35
Process Processing Restrictions as specified in section 7.7


S456.36
Process CVM Selection as specified in section 7.5

S456.37
IF
THEN

[Amount, Authorized (Numeric) > Reader Contactless Floor Limit]

ELSE

GOTO S456.38

GOTO S456.39

ENDIF

S456.38
SET 'Transaction exceeds floor limit' in Terminal Verification Results

S456.39
Process Terminal Action Analysis as specified in section 7.8

S456.42
IF
THEN

[IsNotEmptyList(Tags To Write Before Gen AC)]

ELSE

GOTO S456.50

GOTO S456.43

ENDIF

S456.43
IF

[IsNotEmpty(TagOf(DRDOL)) AND
 Max Number of Torn Transaction Log Records ≠ 0]

THEN

ELSE

GOTO S456.44

GOTO S456.45

ENDIF


S456.44
FOR every Record in Torn Transaction Log
{

[IsNotEmpty(TagOf(Application PAN Sequence Number))]

IF
THEN

IF

[Application PAN in Record = Application PAN  AND
 Application PAN Sequence Number in Record = Application
 PAN Sequence Number]

THEN

Store reference to Record in Torn Entry for later use
GOTO S456.47

ENDIF

ELSE

IF

[Application PAN in Record = Application PAN AND
 Application PAN Sequence Number is not present in Record]

THEN

Store reference to Record in Torn Entry for later use
GOTO S456.47

ENDIF

ENDIF

}
GOTO S456.45

S456.45
Prepare GENERATE AC command as specified in section 7.6

S456.46
Send CA(GENERATE AC command) Signal

S456.47
Copy record referenced by Torn Entry into Torn Temp Record

S456.48
DRDOL Related Data := DRDOL Related Data in Torn Temp Record
Prepare RECOVER AC command as specified in section 5.9

S456.49
Send CA(RECOVER AC) Signal

S456.50
TLV := GetAndRemoveFromList(Tags To Write Yet Before Gen AC)
Prepare PUT DATA command for TLV as specified in section 5.7

S456.51
Send CA(PUT DATA command) Signal


### 6.13  State 7 – Waiting for Mag-stripe Read Record

Response

#### 6.13.1  Local Variables

Name

Length

Format

Description

Return Code


Sync Data

var.

Parsing Result


SW12

Record

T

L

V


var. up to

var.

var.

var. up to

#### 6.13.2  Flow Diagram

b

b

b

b

b

b

b

b

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

List of data objects returned with DET
Signal

Boolean used to store result of parsing a TLV string

Status bytes

Response Message Data Field of the
R-APDU of READ RECORD

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.12 shows the flow diagram of s7 – waiting for mag stripe
read record response. Symbols in this diagram are labelled S7.X.


Figure 6.12—State 7 Flow Diagram


s7 - waiting for mag stripe read record response Update TLV Databases7 - waiting for mag stripe read record response DET STOP1234L1RSPRA7Exit kernelOUT (end application)8S716OUT (end application)5Prepare UI Request (Try Again)


141291115 NoYesYesYesNoNoS712SW12 = '9000'Parse responseUpdate TLV databaseParsing OK?UDOL includedParse UDOLUpdate Data NeededExit kernelOUT (end application)10.210.1Exit kernelOUT (end application)13.213.1Prepare UI Request (Other Card)Prepare UI Request (Other Card)


2217 Active AFL empty?NoYesYesYesNoPrepare READ RECORDs7 - waiting for mag stripe read record response CA (READ RECORD)Update Active AFLA16181920Mandatorydata objectspresent?Save discretionary data23NoS72S78Mag-stripe data OK?Exit kernelOUT (end application)21.221.1Exit kernelOUT (end application)24.224.1Prepare UI Request (Other Card)Prepare UI Request (Other Card)


#### 6.13.3  Processing

S7.1
Receive DET Signal with Sync Data

S7.2
UpdateWithDetData(Sync Data)

S7.3
Receive RA Signal with Record and SW12

S7.4
Receive L1RSP Signal with Return Code

S7.5
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S7.6
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S7.7
Receive STOP Signal

S7.8
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal


S7.9
IF
THEN

[SW12 = '9000']

ELSE

GOTO S7.11

GOTO S7.10.1

ENDIF

S7.10.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S7.10.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := STATUS BYTES
'SW12' in Error Indication := SW12
CreateMSDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S7.11
IF
THEN

[SFI of file of Record ≤ 10]

[(Length of Record > 0) AND (Record[1] = '70')]

IF
THEN

Parsing Result := ParseAndStoreCardResponse(Record)

ELSE

Parsing Result := FALSE

ENDIF

ELSE

Processing of records in proprietary files is beyond the scope of this specification

ENDIF


S7.12
IF
THEN

[Parsing Result]

ELSE

GOTO S7.14

GOTO S7.13.1

ENDIF

S7.13.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S7.13.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := PARSING ERROR
CreateMSDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S7.14
IF
THEN

[Record includes UDOL]

ELSE

GOTO S7.15

GOTO S7.16

ENDIF

S7.15
FOR every TL entry in the UDOL
{

[IsEmpty(T)]

IF
THEN

AddToList(T, Data Needed)

ENDIF

}

S7.16
Remove first record from Active AFL


S7.17
IF
THEN

[Active AFL is empty]

ELSE

GOTO S7.20

GOTO S7.18

ENDIF

S7.18
Prepare READ RECORD command for first record in Active AFL as specified in section 5.8

S7.19
Send CA(READ RECORD command) Signal

S7.20
Check if all mandatory data objects are present in the TLV Database

Table 6.4—Mandatory Mag-stripe Mode Data Objects

Data Object

Track 2 Data

PUNATC(Track2)

PCVC3(Track2)

NATC(Track2)

IF

[IsNotEmpty(TagOf(Track 2 Data)) AND
  IsNotEmpty(TagOf(PUNATC(Track2))) AND
  IsNotEmpty(TagOf(PCVC3(Track2))) AND
  IsNotEmpty(TagOf(NATC(Track2)))]

THEN

GOTO S7.22

ELSE

GOTO S7.21.1

ENDIF

S7.21.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY


S7.21.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := CARD DATA MISSING
CreateMSDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


S7.22
Verify correctness of the mag-stripe mode data objects as follows:
nUN := (Number of non-zero bits in PUNATC(Track2)) – NATC(Track2)
IF
THEN

[(nUN < 0) OR (nUN > 8)]

GOTO S7.24.1

ENDIF
IF
THEN

[IsNotEmpty(TagOf(Track 1 Data))]

IF

[(IsNotPresent(TagOf(NATC(Track1))) OR
   IsEmpty(TagOf(NATC(Track1))))
OR
 (IsNotPresent(TagOf(PCVC3(Track1))) OR
  IsEmpty(TagOf(PCVC3(Track1))))
OR
 (IsNotPresent(TagOf(PUNATC(Track1))) OR
  IsEmpty(TagOf(PUNATC(Track1))))
OR
 (Number of non-zero bits in PUNATC(Track1) – NATC(Track1) ≠ nUN) ]

THEN

ELSE

GOTO S7.24.1

GOTO S7.23

ENDIF

ELSE

GOTO S7.23

ENDIF

Note that the Kernel must not validate the individual data fields in Track 1 Data and
Track 2 Data. Specifically:
  Validation of the values 2 and 6 in the first digit of the service code present in

Track 1 Data or Track 2 Data to determine if a contact chip transaction is required must not be performed.

  Validation of the cardholder name, including the presence of the surname

separator, must not be performed.

Any existing data validation carried out to support individual payment products is outside the scope of this specification.
However, if the Kernel is not able to localize a required data field in Track 1 Data or
Track 2 Data due to one or more format errors, the Kernel must terminate the transaction as described in S7.24.1


S7.23
DD Card (Track2) := 'Discretionary Data' in Track 2 Data
IF
THEN

[IsNotEmpty(TagOf(Track 1 Data))]

DD Card (Track1) := 'Discretionary Data' in Track 1 Data

ENDIF

S7.24.1
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

S7.24.2
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L2' in Error Indication := CARD DATA ERROR
CreateMSDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


### 6.14  State 8 – Waiting for Mag-stripe First Write Flag

#### 6.14.1  Local Variables

Name

Length

Format

Description

Sync Data

var.

T

L

V

var.

var.

var. up to

#### 6.14.2  Flow Diagram

b

b

b

b

List of data objects returned with DET
Signal

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.13 shows the flow diagram of s8 – waiting for mag stripe
first write flag. Symbols in this diagram are labelled S8.X.


Figure 6.13—State 8 Flow Diagram


s8 - waiting for magstripe first write flagTIMEOUTSTOPDET OUT (end application)Exit kernelUpdate TLV DatabaseA13256OUT (end application)4S8S78Stop Timer7


#### 6.14.3  Processing

S8.1
Receive TIMEOUT Signal

S8.2
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := TIME OUT
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S8.3
Receive STOP Signal

S8.4
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S8.5
Receive DET Signal with Sync Data

S8.6
UpdateWithDetData(Sync Data)

S8.7
Stop Timer


### 6.15  States 7 and 8 – Common Processing

#### 6.15.1  Local Variables

Local variables for common processing are defined in states 7 and 8.

#### 6.15.2  Flow Diagram

Figure 6.14 shows the flow diagram for common processing between states 7 and 8.
Symbols in this diagram are labelled S78.X.


Figure 6.14—States 7 and 8 – Common Processing – Flow Diagram


81 NoAmountAuthorized present and not empty?YesOUT (end application)Exit kernelNoProceed To First Write Flag Is empty?  DEK YesStart Timers8 - waiting for magstripe first write flagYesAdd known data listed in Tags To Read Yet to Data To SendAYes6539S781No7Proceed To First Write Flag = '00'Yes4Add Proceed To First Write Flag to Data Needed2NoData Needed not empty OR (Data To Send not empty AND Tags To Read Yet empty)?


1310 NoMax Trans Amount Limit exceeded?  DEK YesAdd known data listed in Tags To Read Yet to Data To SendData To Send empty?NoYes1214S7812Exit kernelOUT (select next)11


1916s13 - waiting for CCC response - 1Prepare COMPUTE CRYPTOGRAPHIC CHECKSUMCA (COMPUTE CRYPTOGRAPHIC CHECKSUM)NoYesCVM RequiredLimit exceeded? Set Offline PIN Required in  MSI to 1b Set Transaction CVM to  Confirmation Code VerifiedYesNos14 - waiting for CCC response - 2Prepare COMPUTE CRYPTOGRAPHIC CHECKSUMCA (COMPUTE CRYPTOGRAPHIC CHECKSUM)1718202122S782Generate UN (Numeric)15On device cardholder verification supported?


#### 6.15.3  Processing

S78.1
IF
THEN

[IsEmpty(TagOf(Proceed To First Write Flag))]

ELSE

GOTO S78.2

GOTO S78.7

ENDIF

S78.2
AddToList(TagOf(Proceed To First Write Flag), Data Needed)

S78.3
FOR every T in Tags To Read Yet
{

[IsNotEmpty(T)]

IF
THEN

AddToList(GetTLV(T), Data To Send)
RemoveFromList(T, Tags To Read Yet)

ENDIF

}

S78.4
IF

[IsNotEmptyList(Data Needed) OR
 (IsNotEmptyList(Data To Send) AND IsEmptyList(Tags To Read Yet))]

THEN

ELSE

GOTO S78.5

GOTO S78.6

ENDIF

S78.5
Send DEK(Data To Send, Data Needed) Signal
Initialize Data To Send
Initialize Data Needed

S78.6
Start Timer (Time Out Value)


S78.7
IF

[IsPresent(TagOf(Proceed To First Write Flag)) AND
  (Proceed To First Write Flag = '00')]

THEN

ELSE

GOTO S78.3

GOTO S78.8

ENDIF

S78.8
IF
THEN

[IsNotEmpty(TagOf(Amount, Authorized (Numeric)))]

ELSE

GOTO S78.10

GOTO S78.9

ENDIF

S78.9
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := AMOUNT NOT PRESENT
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S78.10
IF
THEN

[Amount, Authorized (Numeric) > Reader Contactless Transaction Limit]

ELSE

GOTO S78.11

GOTO S78.12

ENDIF

S78.11
'Field Off Request' in Outcome Parameter Set := N/A
'Status' in Outcome Parameter Set := SELECT NEXT
'Start' in Outcome Parameter Set := C
'L2' in Error Indication := MAX LIMIT EXCEEDED
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal


S78.12
FOR every T in Tags To Read Yet
{

[IsPresent(T)]

IF
THEN

AddToList(GetTLV(T), Data To Send)

ELSE

IF [IsKnown(T)]
THEN

Add an empty data object with tag T to Data To Send if the
TLV Database does not include a data object with tag T:
AddToList(T || '00', Data To Send)

ENDIF

ENDIF
RemoveFromList(T, Tags To Read Yet)

}

S78.13
IF
THEN

[IsEmptyList(Data To Send)]

ELSE

GOTO S78.15

GOTO S78.14

ENDIF

S78.14
Send DEK(Data To Send) Signal
Initialize(Data To Send)

S78.15
Generate a 4 byte random value as described in section 8.1. Convert the random value to a 4 byte BCD encoded value and set the 8 – nUN most significant digits to zero.
Store this value in Unpredictable Number (Numeric).
Note that it is possible to generate the value of the Unpredictable Number (Numeric)
at other times in parallel with the processing of a CA Signal without changing the external behaviour of the Kernel. The Unpredictable Number (Numeric) could for
example be generated after S3.81.


S78.16
IF

['On device cardholder verification is supported' in Application Interchange
Profile is set AND
'On device cardholder verification supported' in Kernel Configuration is set]

THEN

ELSE

GOTO S78.19

GOTO S78.17

ENDIF

S78.17
Prepare COMPUTE CRYPTOGRAPHIC CHECKSUM command as specified in section 5.2.2

S78.18
Send CA(COMPUTE CRYPTOGRAPHIC CHECKSUM) Signal

S78.19
IF
THEN

[Amount, Authorized (Numeric) > Reader CVM Required Limit]

ELSE

GOTO S78.20

GOTO S78.21

ENDIF

S78.20
SET 'OD-CVM Required' in Mobile Support Indicator
'CVM' in Outcome Parameter Set := CONFIRMATION CODE VERIFIED

S78.21
Prepare COMPUTE CRYPTOGRAPHIC CHECKSUM command as specified in section 5.2.2

S78.22
Send CA(COMPUTE CRYPTOGRAPHIC CHECKSUM) Signal


### 6.16 State 9 – Waiting for Generate AC Response – 1

#### 6.16.1  Local Variables

Name

Length

Format

Description

Return Code


Parsing Result


SW12


Response
Message Data
Field

T

L

V

var. up to

var.

var.

var. up to

#### 6.16.2  Flow Diagram

b

b

b

b

b

b

b

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

Boolean used to store result of parsing a TLV string

Status bytes

TLV encoded string included in
R-APDU of GENERATE AC

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.15 shows the flow diagram of s9 – waiting for generate AC
response – 1. Symbols in this diagram are labelled S9.X.


Figure 6.15—State 9 Flow Diagram


s9 – waiting for generate AC response - 1RADET STOPL1RSP1234s9 – waiting for generate ACresponse - 15Transaction recovery supported?YesNoS96IDS Write Flag set ?21OUT (end application, Data Record)87Exit kernelYesOUT (end application)10No9Prepare UI Request (Try Again)Prepare UI Request (Other Card)


11 Prepare new record for Torn Transaction Log13Insert new record in Torn Transaction LogOUT (end application)15Exit kernel1S914Prepare UI Request (Try Again)


21191618172022 YesNoYesYesNoNoS923CS910Invalid response - 1CS910Invalid response - 1CS910Invalid response - 1SW12 = '9000'Parse OK?ATC, CID present?Parse responseUpdate TLV database Error Indication := STATUS BYTESError Indication := PARSING ERRORError Indication := CARD DATA MISSING


2328 SDAD present?YesABNoYesCID valid?NoS93S910CDAS910No CDA24Error Indication := CARD DATA ERRORCS910Invalid response - 125Post-gen ac balance reading26Post GenAC PUT DATA to do?NoMSG (card read OK)Yes27


#### 6.16.3  Processing

S9.1
Receive L1RSP Signal with Return Code

S9.2
Receive RA Signal with Response Message Data Field and SW12

S9.3
Receive STOP Signal

S9.4
Receive DET Signal

S9.5
IF

[Max Number of Torn Transaction Log Records > 0
AND IsNotEmpty(TagOf(DRDOL))]

THEN

ELSE

GOTO S9.11

GOTO S9.6

ENDIF

S9.6
IF
THEN

['Write' in IDS Status is set]

ELSE

GOTO S9.7

GOTO S9.9

ENDIF

S9.7
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY


S9.8
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
'L1' in Error Indication := Return Code
SET 'Data Record Present' in Outcome Parameter Set
CreateEMVDataRecord ()
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S9.9
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S9.10
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S9.11
Use DRDOL to create DRDOL Related Data as a concatenated list of data objects without tags and lengths following the rules specified in section 4.1.4.
Initialize(Torn Temp Record).
FOR every Data Object in Table 4.2
{

[IsNotEmpty(TagOf(Data Object))]

IF
THEN

AddToList(GetTLV(TagOf(Data Object)), Torn Temp Record)

ENDIF

}


S9.13
IF

[Number of records in Torn Transaction Log = Max Number of Torn
Transaction Log Records]

THEN

Copy oldest record of Torn Transaction Log to Torn Record
Replace oldest record of Torn Transaction Log with Torn Temp Record

ELSE

Add Torn Temp Record to Torn Transaction Log

ENDIF

S9.14
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S9.15
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S9.16
IF
THEN

[SW12 = '9000']

ELSE

GOTO S9.18

GOTO S9.17

ENDIF

S9.17
'L2' in Error Indication := STATUS BYTES
'SW12' in Error Indication := SW12


S9.18
Parsing Result := FALSE
IF

[(Length of Response Message Data Field > 0) AND
 (Response Message Data Field[1] = '77') ]

THEN

Parsing Result := ParseAndStoreCardResponse(Response Message Data Field)

ELSE

IF

[(Length of Response Message Data Field > 0) AND
 (Response Message Data Field[1] = '80') ]

THEN

Retrieve Cryptogram Information Data, Application Transaction
Counter, Application Cryptogram and Issuer Application Data from
Response Message Data Field according to section 5.4.3 as follows:
[The length of the value field of the Response Message Data
IF
  Field is less than 11 OR
  The length of the value field of the Response Message Data
  Field is greater than 43 OR
  IsNotEmpty(TagOf(Cryptogram Information Data)) OR
  IsNotEmpty(TagOf(Application Transaction Counter)) OR
  IsNotEmpty(TagOf(Application Cryptogram)) OR
  (The length of the value field of the Response Message Data
    Field is greater than 11 AND
    IsNotEmpty(TagOf(Issuer Application Data)))]

THEN

Parsing Result := FALSE

ELSE

Store the first byte of the value field of Response Message Data
Field in the TLV Database for tag TagOf(Cryptogram
Information Data).
Store from the second up to the third byte of the value field of
Response Message Data Field in the TLV Database for tag
TagOf(Application Transaction Counter).
Store from the fourth up to the eleventh byte of the value field
of Response Message Data Field in the TLV Database for tag
TagOf(Application Cryptogram).
If the length of the value field of the Response Message Data
Field is greater than 11, then store from the twelfth up to the last byte of the value field of Response Message Data Field in
the TLV Database for tag TagOf(Issuer Application Data).
Parsing Result := TRUE

ENDIF

ENDIF

ENDIF


S9.19
IF
THEN

[Parsing Result]

ELSE

GOTO S9.21

GOTO S9.20

ENDIF

S9.20
'L2' in Error Indication := PARSING ERROR

S9.21
IF

[IsNotEmpty(TagOf(Application Transaction Counter))
AND IsNotEmpty(TagOf(Cryptogram Information Data))]

THEN

ELSE

GOTO S9.23

GOTO S9.22

ENDIF

S9.22
'L2' in Error Indication := CARD DATA MISSING

S9.23
IF

[((Cryptogram Information Data AND 'C0' = '40')  AND
  ('AC type' in Reference Control Parameter = TC))
 OR
 ((Cryptogram Information Data AND 'C0' = '80')
   AND
   (('AC type' in Reference Control Parameter = TC) OR
     ('AC type' in Reference Control Parameter = ARQC)))
 OR
 (Cryptogram Information Data AND 'C0'= '00')]

THEN

ELSE

GOTO S9.25

GOTO S9.24

ENDIF

S9.24
'L2' in Error Indication := CARD DATA ERROR

S9.25
Perform Post-GenAC Balance Reading as specified in section 7.3


S9.26
IF
THEN

[IsNotEmptyList(Tags To Write After Gen AC)]

ELSE

GOTO S9.28

GOTO S9.27

ENDIF

S9.27
'Message Identifier' in User Interface Request Data := CLEAR DISPLAY
'Status' in User Interface Request Data := CARD READ SUCCESSFULLY
'Hold Time' in User Interface Request Data := '000000'
Send MSG(User Interface Request Data) Signal

S9.28
IF
THEN

[IsNotEmpty(TagOf(Signed Dynamic Application Data))]

ELSE

GOTO S910.1

GOTO S910.30

ENDIF


### 6.17  State 10 – Waiting for Recover AC Response

#### 6.17.1  Local Variables

Name

Length

Format

Description

Return Code


Parsing Result


SW12


Response
Message Data
Field

T

L

V

var. up to

var.

var.

var. up to

#### 6.17.2  Flow Diagram

b

b

b

b

b

b

b

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

Boolean used to store result of parsing a TLV string

Status bytes

TLV encoded string included in
R-APDU of RECOVER AC

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.16 shows the flow diagram of s10 – waiting for recover AC
response. Symbols in this diagram are labelled S10.X.


Figure 6.16—State 10 Flow Diagram


s10 – waiting for recover AC responseRADET STOPL1RSP1234s10 – waiting for recover AC responseOUT (end application)6S10Exit kernel7SW12 = '9000'YesNo5Remove Torn Entry from Torn Transaction Log10Prepare Generate ACCA (GENERATE AC)s11 – waiting for gen AC response - 289111Copy data from Torn Temp Record in TLV DatabasePrepare UI Request (Try Again)


1513 Parse OK?NoYesATC, CID present?YesNo12Parse responseUpdate TLV Database 16S101214Error Indication := PARSING ERRORError Indication := CARD DATA MISSING17YesCID valid?No18Error Indication := CARD DATA ERRORCS910Invalid Response - 1CS910Invalid response - 1CS910Invalid response - 1


19 Post-gen ac balance readingS10222SDAD present?YesABNoS910No CDAS910CDAE20Post GenAC PUT DATA to do?NoMSG (card read OK)Yes21


#### 6.17.3  Processing

S10.1
Receive L1RSP Signal with Return Code

S10.2
Receive RA Signal with Response Message Data Field and SW12

S10.3
Receive STOP Signal

S10.4
Receive DET Signal

S10.5
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S10.6
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S10.7
IF
THEN

[SW12 = '9000']

ELSE

GOTO S10.10

GOTO S10.8

ENDIF

S10.8
Prepare GENERATE AC command as specified in section 7.6

S10.9
Send the CA(GENERATE AC command) Signal

S10.10
Remove record referenced by Torn Entry from the Torn Transaction Log


S10.11
FOR every primitive TLV in Torn Temp Record
{

Store LV in the TLV Database for tag T

}

S10.12
Parsing Result := FALSE
IF

[(Length of Response Message Data Field > 0) AND
  (Response Message Data Field[1] = '77') ]

THEN

Parsing Result := ParseAndStoreCardResponse(Response Message Data Field)

ENDIF

S10.13
IF
THEN

[Parsing Result]

ELSE

GOTO S10.15

GOTO S10.14

ENDIF

S10.14
'L2' in Error Indication := PARSING ERROR

S10.15
IF

[IsNotEmpty(TagOf(Application Transaction Counter))
AND IsNotEmpty(TagOf(Cryptogram Information Data))]

THEN

ELSE

GOTO S10.17

GOTO S10.16

ENDIF

S10.16
'L2' in Error Indication := CARD DATA MISSING


S10.17
IF

[((Cryptogram Information Data AND 'C0' = '40') AND
  ('AC type' in Reference Control Parameter = TC))
OR
((Cryptogram Information Data AND 'C0' = '80')
    AND
    (('AC type' in Reference Control Parameter = TC) OR
      ('AC type' in Reference Control Parameter = ARQC)))
OR
(Cryptogram Information Data AND 'C0'= '00')]

THEN

ELSE

GOTO S10.19

GOTO S10.18

ENDIF

S10.18
'L2' in Error Indication := CARD DATA ERROR

S10.19
Perform Post-GenAC Balance Reading as specified in section 7.3

S10.20
IF
THEN

[IsNotEmptyList(Tags To Write After Gen AC)]

ELSE

GOTO S10.22

GOTO S10.21

ENDIF

S10.21
'Message Identifier' in User Interface Request Data := CLEAR DISPLAY
'Status' in User Interface Request Data := CARD READ SUCCESSFULLY
'Hold Time' in User Interface Request Data := '000000'
Send MSG(User Interface Request Data) Signal

S10.22
IF
THEN

[IsNotEmpty(TagOf(Signed Dynamic Application Data))]

ELSE

GOTO S910.1

GOTO S910.30

ENDIF


### 6.18  States 9 and 10 – Common Processing

#### 6.18.1  Local Variables

Local variables for common processing are defined in states 9 and 10.

#### 6.18.2  Flow Diagram

Figure 6.17 shows the flow diagram for common processing between states 9
and 10. Symbols in this diagram are labelled S910.X.


Figure 6.17—States 9 and 10 – Common Processing – Flow Diagram


24 ANOKOK1IDS Read Flag set?YesVerify SDAD and retrieve AC3Verify SDAD and retrieve AC, DS Summary 2, DS Summary 3NoS910CDARetrieve Issuer Public Key and ICC Public Key2.1RRP performed?2.2RRP performed?4.1Verify SDAD, retrieve AC and check relay dataYesNo3.1Verify SDAD, retrieve AC, DS Summary 2, DS Summary 3 and check relay dataYesNoF21


10 NoS910DS Summary 1 = DS Summary 2?3YesNoSet ‘Read’ in DS Summary Status128DS Summary 2 present ?Yes5OK?Yes9Error Indication := CARD DATA MISSINGCInvalid response - 1No11Error Indication := IDS READ ERRORCInvalid response - 1F6OK?NoEValid responseYes12


1816 S910313IDS Write Flag set?DS Summary 2 = DS Summary 3?YesNoNoSet ‘Write’ in DS Summary Status‘Stop if write failed’ in DS Info for Reader is set ?YesNoYes1714DS Summary 3 present ?YesNo19Error Indication := IDS WRITE ERRORDInvalid response - 2EValid response15Error Indication := CARD DATA MISSINGCInvalid response - 1


S910F7Error Indication := CAM FAILEDCInvalid response - 17.1Set 'CDA failed' in TVR


3034323331373536 BNoAC present?YesYesYesNoAAC?CDA requested?No CDAS910IDS Read Flag set?YesNoError Indication := CARD DATA MISSINGCInvalid response - 1Error Indication := CARD DATA ERRORCInvalid response - 16NoAAC requested?YesEValid responseNoCDA requested?YesNo


386 RRP performed?YesS910EValid responseNo39Store relay resistant data in Track 2 Equivalent Data


S91051IDS Write Flag set ?OUT (end application, Data Record)52Exit kernelYesOUT (end application)53NoCInvalid response - 150Prepare UI Request (Other Card)


OUT (end application)6261Exit kernelDInvalid response - 2S910Prepare UI Request (Other Card)


70 Build data recordS910E76Post GenAC PUT DATA to do?78YesCA (PUT DATA)Prepare PUT DATAUpdate Tags To Write Yet After Gen AC77Nos15 – waiting for put data response after generate AC75Prepare User Interface Request based on CIDValid response71YesNo73Prepare User Interface Request based on PCII72Prepare Outcome Parameter Set for PCII74Prepare Outcome Parameter Set for CIDPCIIindicates another tap needed?7


OUTExit kernel80MSG (User Interface Request)797OUTExit kernel8178.1PCIIindicates another tap needed?YesNo


#### 6.18.3  Processing

CDA

S910.1
Retrieve with the CA Public Key Index (Card) the Certification Authority Public Key
Modulus and Exponent and associated key related information, and the corresponding algorithm to be used from the CA Public Key Database (see section 4.5.2).
Retrieve the Issuer Public Key and ICC Public Key as described in section 6.3 and 6.4 of [EMV Book 2].
Check if the concatenation of the CA Public Key Index (Card) and the Certificate
Serial Number recovered from the Issuer Public Key Certificate appears in the CRL.
If this is the case, then ICC Public Key retrieval is not successful.
IF
THEN

[ICC Public Key retrieval was successful]

ELSE

GOTO S910.2

GOTO S910.7

ENDIF

S910.2
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO S910.2.2

GOTO S910.2.1

ENDIF

S910.2.1
IF

['Relay resistance performed' in Terminal Verification Results =
RRP PERFORMED]

THEN

GOTO S910.4.1

ELSE

GOTO S910.4

ENDIF


S910.2.2
IF

['Relay resistance performed' in Terminal Verification Results =
RRP PERFORMED]

THEN

GOTO S910.3.1

ELSE

GOTO S910.3

ENDIF

S910.3
Verify Signed Dynamic Application Data as in section 6.6 of [EMV Book 2].
If the length of ICC Dynamic Data is less than 30 + Length of ICC Dynamic Number bytes, then CDA fails.
Retrieve from the ICC Dynamic Data (see Table 6.5) the ICC Dynamic Number,
Application Cryptogram, DS Summary 2 and DS Summary 3 and store in the TLV
Database.
If the ICC Dynamic Data does not include DS Summary 3 (i.e. there are less than 16 bytes after Hash Result (if 'Data Storage Version Number' in Application Capabilities
Information = VERSION 1) or less than 32 bytes after Hash Result (if 'Data Storage
Version Number' in Application Capabilities Information = VERSION 2)), then do not store DS Summary 3. This is not a reason to fail CDA.
If the ICC Dynamic Data also does not include DS Summary 2 (i.e. there are less than
8 bytes after Hash Result (if 'Data Storage Version Number' in Application
Capabilities Information = VERSION 1) or less than 16 bytes after Hash Result (if
'Data Storage Version Number' in Application Capabilities Information = VERSION
2)), then do not store DS Summary 2. This is not a reason to fail CDA.

Table 6.5—ICC Dynamic Data (IDS)

Value

Length

Length of ICC Dynamic Number

ICC Dynamic Number

Cryptogram Information Data

Application Cryptogram

Hash Result

DS Summary 2

DS Summary 3


2-8


8 or 16

8 or 16


S910.3.1
Verify Signed Dynamic Application Data as in section 6.6 of [EMV Book 2].
If the length of ICC Dynamic Data is less than 60 + Length of ICC Dynamic Number bytes (if 'Data Storage Version Number' in Application Capabilities Information =
VERSION 1) or less than 76 + Length of ICC Dynamic Number bytes (if 'Data
Storage Version Number' in Application Capabilities Information = VERSION 2)),
then CDA fails.
Retrieve from the ICC Dynamic Data (see Table 6.6) the ICC Dynamic Number,
Application Cryptogram, DS Summary 2 and DS Summary 3 and store in the TLV
Database.
Check if the relay resistance related data objects in the ICC Dynamic Data match the corresponding data objects in the TLV Database  as follows:
Terminal Relay Resistance Entropy = Terminal Relay Resistance Entropy (CDA) and
Device Relay Resistance Entropy = Device Relay Resistance Entropy (CDA) and
Min Time For Processing Relay Resistance APDU = Min Time For Processing Relay
Resistance APDU (CDA) and
Max Time For Processing Relay Resistance APDU = Max Time For Processing Relay
Resistance APDU (CDA) and
Device Estimated Transmission Time For Relay Resistance R-APDU = Device
Estimated Transmission Time For Relay Resistance R-APDU (CDA).
If this is not the case, then CDA fails.

Table 6.6—ICC Dynamic Data (IDS + RRP)

Value

Length

Length of ICC Dynamic Number

ICC Dynamic Number

Cryptogram Information Data

Application Cryptogram

Hash Result

DS Summary 2

DS Summary 3

Terminal Relay Resistance Entropy (CDA)

Device Relay Resistance Entropy (CDA)

Min Time For Processing Relay Resistance APDU (CDA)

Max Time For Processing Relay Resistance APDU (CDA)

Device Estimated Transmission Time For Relay Resistance
R-APDU (CDA)


2-8


8 or 16

8 or 16


S910.4
Verify Signed Dynamic Application Data as in section 6.6 of [EMV Book 2].
If the length of ICC Dynamic Data is less than 30 + Length of ICC Dynamic Number bytes, then CDA fails.
Retrieve from the ICC Dynamic Data (see Table 6.7) the ICC Dynamic Number and
Application Cryptogram and store in the TLV Database.

Table 6.7—ICC Dynamic Data (No IDS)

Value

Length

Length of ICC Dynamic Number

ICC Dynamic Number

Cryptogram Information Data

Application Cryptogram

Hash Result


2-8


S910.4.1
Verify Signed Dynamic Application Data as in section 6.6 of [EMV Book 2].
If the length of ICC Dynamic Data is less than 44 + Length of ICC Dynamic Number bytes, then CDA fails.
Retrieve from the ICC Dynamic Data (see Table 6.8) the ICC Dynamic Number and
Application Cryptogram and store in the TLV Database.
Check if the relay resistance related data objects in the ICC Dynamic Data match the corresponding data objects in the TLV Database  as follows:
Terminal Relay Resistance Entropy = Terminal Relay Resistance Entropy (CDA) and
Device Relay Resistance Entropy = Device Relay Resistance Entropy (CDA) and
Min Time For Processing Relay Resistance APDU = Min Time For Processing Relay
Resistance APDU (CDA) and
Max Time For Processing Relay Resistance APDU = Max Time For Processing Relay
Resistance APDU (CDA) and
Device Estimated Transmission Time For Relay Resistance R-APDU = Device
Estimated Transmission Time For Relay Resistance R-APDU (CDA).
If this is not the case, then CDA fails.


Table 6.8—ICC Dynamic Data (RRP)

Value

Length


2-8


Length of ICC Dynamic Number

ICC Dynamic Number

Cryptogram Information Data

Application Cryptogram

Hash Result

Terminal Relay Resistance Entropy (CDA)

Device Relay Resistance Entropy (CDA)

Min Time For Processing Relay Resistance APDU (CDA)

Max Time For Processing Relay Resistance APDU (CDA)

Device Estimated Transmission Time For Relay Resistance
R-APDU (CDA)

S910.5
IF
THEN

[Signed Dynamic Application Data verification is OK]

ELSE

GOTO S910.8

GOTO S910.7

ENDIF

S910.6
IF
THEN

[Signed Dynamic Application Data verification is OK]

GOTO S910.70

ELSE

GOTO S910.7

ENDIF

S910.7
'L2' in Error Indication := CAM FAILED

S910.7.1
SET 'CDA Failed' in Terminal Verification Results


S910.8
IF
THEN

[IsNotEmpty(TagOf(DS Summary 2))]

GOTO S910.10

ELSE

GOTO S910.9

ENDIF

S910.9
'L2' in Error Indication := CARD DATA MISSING

S910.10
IF
THEN

[DS Summary 1 = DS Summary 2]

ELSE

GOTO S910.12

GOTO S910.11

ENDIF

S910.11
'L2' in Error Indication := IDS READ ERROR

S910.12
SET 'Successful Read' in DS Summary Status

S910.13
IF
THEN

['Write' in IDS Status is set]

ELSE

GOTO S910.14

GOTO S910.70

ENDIF

S910.14
IF
THEN

[IsPresent(TagOf(DS Summary 3))]

ELSE

GOTO S910.16

GOTO S910.15

ENDIF

S910.15
'L2' in Error Indication := CARD DATA MISSING


S910.16
IF
THEN

[DS Summary 2 = DS Summary 3]

ELSE

GOTO S910.18

GOTO S910.17

ENDIF

S910.17
SET 'Successful Write' in DS Summary Status

S910.18
IF
THEN

['Stop if write failed' in DS ODS Info For Reader is set]

ELSE

GOTO S910.19

GOTO S910.70

ENDIF

S910.19
'L2' in Error Indication := IDS WRITE ERROR


No CDA

S910.30
IF
THEN

[IsNotEmpty(TagOf(Application Cryptogram))]

ELSE

GOTO S910.32

GOTO S910.31

ENDIF

S910.31
'L2' in Error Indication := CARD DATA MISSING

S910.32
IF
THEN

[(Cryptogram Information Data AND 'C0') = '00']

ELSE

GOTO S910.33

GOTO S910.34

ENDIF

S910.33
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO S910.37

GOTO S910.35

ENDIF

S910.34
IF
THEN

['CDA signature requested' in Reference Control Parameter is set]

ELSE

GOTO S910.37

GOTO S910.38

ENDIF

S910.35
IF
THEN

['AC type' in Reference Control Parameter = AAC]

ELSE

GOTO S910.36

GOTO S910.70

ENDIF


S910.36
IF
THEN

['CDA signature requested' in Reference Control Parameter is set]

ELSE

GOTO S910.37

GOTO S910.70

ENDIF

S910.37
'L2' in Error Indication := CARD DATA ERROR

S910.38
IF

['Relay resistance performed' in Terminal Verification Results =
RRP PERFORMED]

THEN

ELSE

GOTO S910.39

GOTO S910.70

ENDIF

S910.39
IF
THEN

[IsNotEmpty(TagOf(Track 2 Equivalent Data))]

IF

[Number of digits in 'Primary Account Number' in Track 2 Equivalent
Data ≤ 16]

THEN

Replace 'Discretionary Data' in Track 2 Equivalent Data with
'0000000000000' (13 hexadecimal zeroes).  Pad with 'F' if needed to ensure whole bytes.

ELSE

Replace 'Discretionary Data' in Track 2 Equivalent Data with
'0000000000' (10 hexadecimal zeroes).  Pad with 'F' if needed to ensure whole bytes.

ENDIF

IF

[IsNotEmpty(TagOf(CA Public Key Index (Card))) AND
  CA Public Key Index (Card) < '0A']

THEN

Replace the most significant digit of the 'Discretionary Data' in Track 2
Equivalent Data with a digit representing CA Public Key Index (Card).

ENDIF
Replace the second most significant digit of the 'Discretionary Data' in Track 2
Equivalent Data with a digit representing RRP Counter.


Convert the two least significant bytes of the Device Relay Resistance Entropy from 2 byte binary to 5 digit decimal by considering the two bytes as an
integer in the range 0 to 65535.  Replace the 5 digits of 'Discretionary Data' in
Track 2 Equivalent Data that follow the RRP Counter digit with that value.

[GetLength(TagOf(Application PAN)) ≤ 8]

IF
THEN

Convert the third least significant byte of Device Relay Resistance
Entropy from binary to 3 digit decimal in the range 0 to 255.  Replace the next 3 digits of 'Discretionary Data' in Track 2 Equivalent Data
with that value.

ENDIF
Divide the Measured Relay Resistance Processing Time by 10 to give a count in milliseconds.  If the value exceeds '03E7' (999), then set the value to '03E7'.
Convert this value from 2 byte binary to 3 digit decimal by considering the 2 bytes as an integer. Replace the 3 least significant digits of 'Discretionary
Data' in Track 2 Equivalent Data with this 3 digit decimal value.

ENDIF


Invalid Response – 1

S910.50
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY
'Hold Time' in User Interface Request Data := Message Hold Time

S910.51
IF
THEN

['Write' in IDS Status is set]

ELSE

GOTO S910.52

GOTO S910.53

ENDIF

S910.52
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
SET 'Data Record Present' in Outcome Parameter Set
CreateEMVDataRecord ()
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S910.53
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
CreateEMVDiscretionaryData ()


Invalid Response – 2

S910.61
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY
'Hold Time' in User Interface Request Data := Message Hold Time

S910.62
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


Valid Response

S910.70
SET 'Data Record Present' in Outcome Parameter Set
CreateEMVDataRecord ()

S910.71
IF

[IsNotEmpty(TagOf(POS Cardholder Interaction Information)) AND
 (POS Cardholder Interaction Information AND '00030F' ≠ '000000')]

THEN

ELSE

GOTO S910.72

GOTO S910.74

ENDIF

S910.72
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B

S910.73
FOR every entry in the Phone Message Table
{

IF

[[(PCII Mask AND POS Cardholder Interaction Information) =
PCII Value]

THEN

'Hold Time' in User Interface Request Data := Message Hold Time
'Message Identifier' in User Interface Request Data := Message
Identifier
'Status' in User Interface Request Data := Status
EXIT loop

ENDIF

}


S910.74
IF
THEN

[(Cryptogram Information Data AND 'C0') = '40']

'Status' in Outcome Parameter Set := APPROVED

ELSE

IF [(Cryptogram Information Data AND 'C0') = '80']
THEN

'Status' in Outcome Parameter Set := ONLINE REQUEST

ELSE

Check if Transaction Type indicates a cash transaction (cash withdrawal or cash disbursement) or a purchase transaction (purchase
or purchase with cashback).
IF

[Transaction Type = '01' OR Transaction Type = '17' OR
 Transaction Type = '00' OR Transaction Type = '09']

THEN

IF

THEN

ELSE

[(IsNotEmpty(TagOf(Third Party Data)) AND
 ('Unique Identifier' in Third Party Data AND '8000' =
'0000') AND
 ('Device Type' in Third Party Data ≠ '3030'))
OR
('IC with contacts' in Terminal Capabilities is not set)]

'Status' in Outcome Parameter Set := DECLINED

'Status' in Outcome Parameter Set := TRY ANOTHER
INTERFACE

ENDIF

ELSE

'Status' in Outcome Parameter Set := END APPLICATION

ENDIF

ENDIF

ENDIF


S910.75
'Status' in User Interface Request Data := NOT READY
[(Cryptogram Information Data AND 'C0') = '40']
IF
THEN

'Hold Time' in User Interface Request Data := Message Hold Time
[IsNotEmpty(TagOf(Balance Read After Gen AC))]
IF
THEN

'Value Qualifier' in User Interface Request Data := BALANCE
'Value' in User Interface Request Data := Balance Read After Gen AC
IF
THEN

[IsNotEmpty(TagOf(Application Currency Code))]

'Currency Code' in User Interface Request Data := Application
Currency Code

ENDIF

ENDIF
IF
THEN

['CVM' in Outcome Parameter Set = OBTAIN SIGNATURE]

'Message Identifier' in User Interface Request Data := APPROVED –
SIGN

ELSE

'Message Identifier' in User Interface Request Data := APPROVED

ENDIF

ELSE

[(Cryptogram Information Data AND 'C0') = '80']

IF
THEN

'Hold Time' in User Interface Request Data := '000000'
'Message Identifier' in User Interface Request Data :=
AUTHORISING – PLEASE WAIT

ELSE

Check if Transaction Type indicates a cash transaction (cash withdrawal or cash disbursement) or a purchase transaction (purchase
or purchase with cashback).
IF

[Transaction Type = '01' OR Transaction Type = '17' OR
 Transaction Type = '00' OR Transaction Type = '09']

THEN

'Hold Time' in User Interface Request Data := Message Hold
Time


IF

[(IsNotEmpty(TagOf(Third Party Data)) AND
('Unique Identifier' in Third Party Data AND '8000' =
'0000') AND
('Device Type' in Third Party Data ≠ '3030'))
OR
('IC with contacts' in Terminal Capabilities is not set) ]

THEN

ELSE

'Message Identifier' in User Interface Request Data :=
DECLINED

'Message Identifier' in User Interface Request Data :=
INSERT CARD

ENDIF

ELSE

'Hold Time' in User Interface Request Data := '000000'
'Message Identifier' in User Interface Request Data :=
CLEAR DISPLAY

ENDIF

ENDIF

ENDIF

S910.76
IF
THEN

[IsNotEmptyList(Tags To Write After Gen AC)]

GOTO S910.77

ELSE

GOTO S910.78.1

ENDIF

S910.77
TLV = GetAndRemoveFromList(Tags To Write Yet After Gen AC)
Prepare the PUT DATA command with TLV as defined in section 5.7

S910.78
Send CA(PUT DATA command) Signal


S910.78.1
IF

[IsNotEmpty(TagOf(POS Cardholder Interaction Information)) AND
 (POS Cardholder Interaction Information AND '00030F' ≠ '000000')]

THEN

ELSE

GOTO S910.79

GOTO S910.81

ENDIF

S910.79
Send MSG(User Interface Request Data) Signal

S910.80
CreateEMVDiscretionaryData ()
SET 'UI Request on Restart Present' in Outcome Parameter Set
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S910.81
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data ))) Signal


### 6.19 State 11 – Waiting for Generate AC Response – 2

#### 6.19.1  Local Variables

Name

Length

Format

Description

Return Code


Parsing Result


SW12


Response
Message Data
Field

T

L

V

var. up to

var.

var.

var. up to

#### 6.19.2  Flow Diagram

b

b

b

b

b

b

b

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

Boolean used to store result of parsing a TLV string

Status bytes

TLV encoded string included in
R-APDU of GENERATE AC

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.18 shows the flow diagram of s11 – waiting for generate AC
response – 2. Symbols in this diagram are labelled S11.X.


Figure 6.18—State 11 Flow Diagram


61234879105s11 – waiting for generate AC response - 2RADET STOPL1RSPs11 – waiting for generate ACresponse - 2S11YesParse responseUpdate database NoError Indication := STATUS BYTESCParse OK?NoError Indication := PARSING ERRORCInvalid response - 13Yes1Remove Torn Entry from Torn Transaction LogSW12 = '9000'


13 Prepare new record for Torn Transaction Log15Insert new record in Torn Transaction LogOUT (end application)17Exit kernel1S111611IDS Write Flag in Torn Temp Record set ?Remove Torn Entry from Torn Transaction Log12NoYesPrepare UI Request (Try Again)


2518 SDADpresent?YesABNoATC, CID present?YesNoS113CDANo CDA19Error Indication := CARD DATA MISSINGCInvalid response - 120CID valid?No21Error Indication := CARD DATA ERRORCInvalid response - 1Yes22Post-gen ac balance reading23Post GenAC PUT DATA to do?NoMSG (card read OK)24Yes


41 ANOKOK40IDS Read Flag set?YesNoS11CDAFRetrieve Issuer Public Key and ICC Public Key43Verify SDAD and retrieve AC42Verify SDAD and retrieve AC, DS Summary 2, DS Summary 341.1RRP performed?41.2RRP performed?43.1Verify SDAD, retrieve AC and check relay dataYesNo42.1Verify SDAD, retrieve AC, DS Summary 2, DS Summary 3 and check relay dataYesNo67


4847 YesIDS Write Flag in Torn Temp Record set?YesNo45OK?NoS116DS Summary 1 = DS Summary 1 in Torn Temp Record ?8YesNo49Error Indication := IDS READ ERRORCInvalid response - 144OK?EValid responseYes7NoF


S1146Error Indication := CAM FAILEDCInvalid response - 146.1Set 'CDA failed' in TVRYesF


525450515355 S118DS Summary 1 = DS Summary 2?9YesNoSet ‘Read’ in DS Summary StatusDS Summary 2 present ?YesError Indication := CARD DATA MISSINGCInvalid response - 1NoError Indication := IDS READ ERRORCInvalid response - 1IDS Write Flag set?YesEValid responseNo


605859566157 Error Indication := IDS WRITE ERRORS119DS Summary 2 = DS Summary 3?NoSet ‘Write’ in DS Summary Status‘Stop if write failed’ in DS Info for Reader is set ?YesNoYesDS Summary 3 present ?YesNoDInvalid response - 2EValid responseError Indication := CARD DATA MISSINGCInvalid response - 1


7074727371777576 BNoAC present?YesYesYesNoAAC?CDA requested?NoNoNo CDAS11IDS Read Flag set?YesError Indication := CARD DATA MISSINGCInvalid response- 1Error Indication := CARD DATA ERRORCInvalid response - 110EValid responseAAC requested?YesCDA requested?NoYesNo


7810 RRP performed?YesS11EValid responseNo79Store relay resistant data in Track 2 Equivalent Data


S119194959293Exit kernelYesNoCInvalid response - 1YesNoIDS Write Flag in Torn Temp Record set ?OUT (end application, Data Record)OUT (end application)Torn Record := Torn Temp RecordIDS Write Flag set ?90Prepare UI Request (Other Card)


OUT (end application)102101Exit kernelDInvalid response - 2S11Prepare UI Request (Other Card)


110 Build data recordS11E116Post GenAC PUT DATA to do?118YesCA (PUT DATA)Prepare PUT DATAUpdate Tags To Write Yet After Gen AC117Nos15 – waiting for put data response after generate AC115Prepare User Interface Request based on CIDValid response111PCIIindicates another tap needed?YesNo113Prepare User Interface Request based on PCII112Prepare Outcome Parameter Set for PCII114Prepare Outcome Parameter Set for CID11


OUTExit kernel120MSG (User Interface Request)11911OUTExit kernel121118.1PCIIindicates another tap needed?YesNo


#### 6.19.3  Processing

S11.1
Receive L1RSP Signal with Return Code

S11.2
Receive RA Signal with Response Message Data Field and SW12

S11.3
Receive STOP Signal

S11.4
Receive DET Signal

S11.5
Remove record referenced by Torn Entry from the Torn Transaction Log

S11.6
IF
THEN

[SW12 = '9000']

ELSE

GOTO S11.8

GOTO S11.7

ENDIF

S11.7
'L2' in Error Indication := STATUS BYTES
'SW12' in Error Indication := SW12


S11.8
Parsing Result := FALSE
IF

[(Length of Response Message Data Field > 0) AND
 (Response Message Data Field[1] = '77') ]

THEN

Parsing Result := ParseAndStoreCardResponse(Response Message Data Field)

ELSE

IF

[(Length of Response Message Data Field > 0) AND
 (Response Message Data Field[1] = '80') ]

THEN

Retrieve Cryptogram Information Data, Application Transaction
Counter, Application Cryptogram and Issuer Application Data from
Response Message Data Field according to section 5.4.3 as follows:
[The length of the value field of the Response Message Data
IF
  Field is less than 11 OR
  The length of the value field of the Response Message Data
  Field is greater than 43 OR
  IsNotEmpty(TagOf(Cryptogram Information Data)) OR
  IsNotEmpty(TagOf(Application Transaction Counter)) OR
  IsNotEmpty(TagOf(Application Cryptogram)) OR
  (The length of the value field of the Response Message Data
    Field is greater than 11 AND
    IsNotEmpty(TagOf(Issuer Application Data)))]

THEN

Parsing Result := FALSE

ELSE

Store the first byte of the value field of Response Message Data
Field in the TLV Database for tag TagOf(Cryptogram
Information Data).
Store from the second up to the third byte of the value field of
Response Message Data Field in the TLV Database for tag
TagOf(Application Transaction Counter).
Store from the fourth up to the eleventh byte of the value field
of Response Message Data Field in the TLV Database for tag
TagOf(Application Cryptogram).
If the length of the value field of the Response Message Data
Field is greater than 11, then store from the twelfth up to the last byte of the value field of Response Message Data Field in
the TLV Database for tag TagOf(Issuer Application Data).
Parsing Result := TRUE

ENDIF

ENDIF

ENDIF


S11.9
IF
THEN

[Parsing Result]

ELSE

GOTO S11.18

GOTO S11.10

ENDIF

S11.10
'L2' in Error Indication := PARSING ERROR

S11.11
IF
THEN

['Write' in IDS Status in Torn Temp Record is set]

ELSE

GOTO S11.13

GOTO S11.12

ENDIF

S11.12
Remove record referenced by Torn Entry from the Torn Transaction Log

S11.13
Use DRDOL to create DRDOL Related Data as a concatenated list of data objects without tags and lengths following the rules specified in section 4.1.4
Initialize(Torn Temp Record)
FOR every Data Object in Table 4.2
{

[IsNotEmpty(TagOf(Data Object))]

IF
THEN

AddToList(GetTLV(TagOf(Data Object)), Torn Temp Record)

ENDIF

}

S11.15
IF

[Number of records in Torn Transaction Log  =  Max Number of Torn
Transaction Log Records]

THEN

Copy oldest record of Torn Transaction Log in Torn Record
Replace oldest record of Torn Transaction Log with Torn Temp Record

ELSE

Add Torn Temp Record to Torn Transaction Log

ENDIF


S11.16
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S11.17
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication := TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S11.18
IF

[IsNotEmpty(TagOf(Application Transaction Counter))
AND IsNotEmpty(TagOf(Cryptogram Information Data))]

THEN

ELSE

GOTO S11.20

GOTO S11.19

ENDIF

S11.19
'L2' in Error Indication := CARD DATA MISSING

S11.20
IF

[((Cryptogram Information Data AND 'C0' = '40') AND
  ('AC type' in Reference Control Parameter = TC))
OR
((Cryptogram Information Data AND 'C0' = '80')
    AND
    (('AC type' in Reference Control Parameter = TC) OR
      ('AC type' in Reference Control Parameter = ARQC)))
OR
(Cryptogram Information Data AND 'C0'= '00')]

THEN

ELSE

GOTO S11.22

GOTO S11.21

ENDIF


S11.21
'L2' in Error Indication := CARD DATA ERROR

S11.22
Perform Post-GenAC Balance Reading as specified in section 7.3

S11.23
IF
THEN

[IsNotEmptyList(Tags To Write After Gen AC)]

ELSE

GOTO S11.25

GOTO S11.24

ENDIF

S11.24
'Message Identifier' in User Interface Request Data := CLEAR DISPLAY
'Status' in User Interface Request Data := CARD READ SUCCESSFULLY
'Hold Time' in User Interface Request Data := '000000'
Send MSG(User Interface Request Data) Signal

S11.25
IF
THEN

[IsNotEmpty(TagOf(Signed Dynamic Application Data))]

ELSE

GOTO S11.40

GOTO S11.70

ENDIF


CDA

S11.40
Retrieve With the CA Public Key Index (Card) the Certification Authority Public Key
Modulus and Exponent and associated key related information, and the corresponding algorithm to be used from the CA Public Key Database (see section 4.5.2).
Retrieve the Issuer Public Key and ICC Public Key as described in section 6.3 and 6.4 of [EMV Book 2].
Check if the concatenation of the CA Public Key Index (Card) and the Certificate
Serial Number recovered from the Issuer Public Key Certificate appears in the CRL.
If this is the case, then ICC Public Key retrieval is not successful.
IF
THEN

[ICC Public Key retrieval was successful]

ELSE

GOTO S11.41

GOTO S11.46

ENDIF

S11.41
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO S11.41.2

GOTO S11.41.1

ENDIF

S11.41.1
IF

['Relay resistance performed' in Terminal Verification Results =
RRP PERFORMED]

THEN

GOTO

S11.43.1

ELSE

GOTO S11.43

ENDIF


S11.41.2
IF

['Relay resistance performed' in Terminal Verification Results =
RRP PERFORMED]

THEN

GOTO S11.42.1

ELSE

GOTO S11.42

ENDIF

S11.42
Verify Signed Dynamic Application Data as in section 6.6 of [EMV Book 2].
If the length of ICC Dynamic Data is less than 30 + Length of ICC Dynamic Number bytes, then CDA fails.
Retrieve from the ICC Dynamic Data (see Table 6.9) the ICC Dynamic Number,
Application Cryptogram, DS Summary 2 and DS Summary 3 and store in the TLV
Database.
If the ICC Dynamic Data does not include DS Summary 3 (i.e. there are less than 16 bytes after Hash Result (if 'Data Storage Version Number' in Application Capabilities
Information = VERSION 1) or less than 32 bytes after Hash Result (if 'Data Storage
Version Number' in Application Capabilities Information = VERSION 2)), then do not store DS Summary 3. This is not a reason to fail CDA.
If the ICC Dynamic Data does also not include DS Summary 2 (i.e. there are less than
8 bytes after Hash Result (if 'Data Storage Version Number' in Application
Capabilities Information = VERSION 1) or less than 16 bytes after Hash Result (if
'Data Storage Version Number' in Application Capabilities Information = VERSION
2)), then do not store DS Summary 2. This is not a reason to fail CDA.

Table 6.9—ICC Dynamic Data (IDS)

Value

Length

Length of ICC Dynamic Number

ICC Dynamic Number

Cryptogram Information Data

Application Cryptogram

Hash Result

DS Summary 2

DS Summary 3


2-8


8 or 16

8 or 16


S11.42.1
Verify Signed Dynamic Application Data as in section 6.6 of [EMV Book 2].
If the length of ICC Dynamic Data is less than 60 + Length of ICC Dynamic Number bytes (if 'Data Storage Version Number' in Application Capabilities Information =
VERSION 1) or less than 76 + Length of ICC Dynamic Number bytes (if 'Data
Storage Version Number' in Application Capabilities Information = VERSION 2)),
then CDA fails.
Retrieve from the ICC Dynamic Data (see Table 6.10) the ICC Dynamic Number,
Application Cryptogram, DS Summary 2 and DS Summary 3 and store in the TLV
Database.
Check if the relay resistance related data objects in the ICC Dynamic Data match the corresponding data objects in the TLV Database  as follows:
Terminal Relay Resistance Entropy = Terminal Relay Resistance Entropy (CDA) and
Device Relay Resistance Entropy = Device Relay Resistance Entropy (CDA) and
Min Time For Processing Relay Resistance APDU = Min Time For Processing Relay
Resistance APDU (CDA) and
Max Time For Processing Relay Resistance APDU = Max Time For Processing Relay
Resistance APDU (CDA) and
Device Estimated Transmission Time For Relay Resistance R-APDU = Device
Estimated Transmission Time For Relay Resistance R-APDU (CDA).
If this is not the case, then CDA fails.

Table 6.10—ICC Dynamic Data (IDS + RRP)

Value

Length

Length of ICC Dynamic Number

ICC Dynamic Number

Cryptogram Information Data

Application Cryptogram

Hash Result

DS Summary 2

DS Summary 3

Terminal Relay Resistance Entropy (CDA)

Device Relay Resistance Entropy (CDA)

Min Time For Processing Relay Resistance APDU (CDA)

Max Time For Processing Relay Resistance APDU (CDA)

Device Estimated Transmission Time For Relay Resistance
R-APDU (CDA)


2-8


8 or 16

8 or 16


S11.43
Verify Signed Dynamic Application Data as in section 6.6 of [EMV Book 2].
If the length of ICC Dynamic Data is less than 30 + Length of ICC Dynamic Number bytes, then CDA fails.
Retrieve from the ICC Dynamic Data (see Table 6.11) the ICC Dynamic Number and
Application Cryptogram and store in the TLV Database.

Table 6.11—ICC Dynamic Data (No IDS)

Value

Length

Length of ICC Dynamic Number

ICC Dynamic Number

Cryptogram Information Data

Application Cryptogram

Hash Result


2-8


S11.43.1
Verify Signed Dynamic Application Data as in section 6.6 of [EMV Book 2].
If the length of ICC Dynamic Data is less than 44 + Length of ICC Dynamic Number bytes, then CDA fails.
Retrieve from the ICC Dynamic Data (see Table 6.12) the ICC Dynamic Number and
Application Cryptogram and store in the TLV Database.
Check if the relay resistance related data objects in the ICC Dynamic Data match the corresponding data objects in the TLV Database  as follows:
Terminal Relay Resistance Entropy = Terminal Relay Resistance Entropy (CDA) and
Device Relay Resistance Entropy = Device Relay Resistance Entropy (CDA) and
Min Time For Processing Relay Resistance APDU = Min Time For Processing Relay
Resistance APDU (CDA) and
Max Time For Processing Relay Resistance APDU = Max Time For Processing Relay
Resistance APDU (CDA) and
Device Estimated Transmission Time For Relay Resistance R-APDU = Device
Estimated Transmission Time For Relay Resistance R-APDU (CDA).
If this is not the case, then CDA fails.


Table 6.12—ICC Dynamic Data (RRP)

Value

Length


2-8


Length of ICC Dynamic Number

ICC Dynamic Number

Cryptogram Information Data

Application Cryptogram

Hash Result

Terminal Relay Resistance Entropy (CDA)

Device Relay Resistance Entropy (CDA)

Min Time For Processing Relay Resistance APDU (CDA)

Max Time For Processing Relay Resistance APDU (CDA)

Device Estimated Transmission Time For Relay Resistance
R-APDU (CDA)

S11.44
IF
THEN

[Signed Dynamic Application Data verification is OK]

GOTO S11.110

ELSE

GOTO S11.46

ENDIF

S11.45
IF
THEN

[Signed Dynamic Application Data verification is OK]

ELSE

GOTO S11.47

GOTO S11.46

ENDIF

S11.46
'L2' in Error Indication := CAM FAILED

S11.46.1
SET 'CDA Failed' in Terminal Verification Results


S11.47
IF
THEN

['Write' in IDS Status in Torn Temp Record is set]

ELSE

GOTO S11.48

GOTO S11.50

ENDIF

S11.48
IF
THEN

[DS Summary 1 = DS Summary 1 in Torn Temp Record]

ELSE

GOTO S11.50

GOTO S11.49

ENDIF

S11.49
'L2' in Error Indication := IDS READ ERROR

S11.50
IF
THEN

[IsPresent(TagOf(DS Summary 2))]

ELSE

GOTO S11.52

GOTO S11.51

ENDIF

S11.51
'L2' in Error Indication := CARD DATA MISSING

S11.52
IF
THEN

[DS Summary 1 = DS Summary 2]

ELSE

GOTO S11.54

GOTO S11.53

ENDIF

S11.53
'L2' in Error Indication := IDS READ ERROR

S11.54
SET 'Successful Read' in DS Summary Status


S11.55
IF
THEN

['Write' in IDS Status is set]

ELSE

GOTO S11.56

GOTO S11.110

ENDIF

S11.56
IF
THEN

[IsPresent(TagOf(DS Summary 3))]

ELSE

GOTO S11.58

GOTO S11.57

ENDIF

S11.57
'L2' in Error Indication := CARD DATA MISSING

S11.58
IF
THEN

[DS Summary 2 = DS Summary 3]

ELSE

GOTO S11.60

GOTO S11.59

ENDIF

S11.59
SET 'Successful Write' in DS Summary Status

S11.60
IF
THEN

['Stop if write failed' in DS ODS Info For Reader is set]

ELSE

GOTO S11.61

GOTO S11.110

ENDIF

S11.61
'L2' in Error Indication := IDS WRITE ERROR


No CDA

S11.70
IF
THEN

[IsNotEmpty(TagOf(Application Cryptogram))]

ELSE

GOTO S11.72

GOTO S11.71

ENDIF

S11.71
'L2' in Error Indication := CARD DATA MISSING

S11.72
IF
THEN

[(Cryptogram Information Data AND 'C0') = '00']

ELSE

GOTO S11.73

GOTO S11.74

ENDIF

S11.73
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO S11.77

GOTO S11.75

ENDIF

S11.74
IF
THEN

['CDA signature requested' in Reference Control Parameter is set]

ELSE

GOTO S11.77

GOTO S11.78

ENDIF

S11.75
IF
THEN

['AC type' in Reference Control Parameter = AAC]

ELSE

GOTO S11.76

GOTO S11.110

ENDIF


S11.76
IF
THEN

['CDA signature requested' in Reference Control Parameter is set]

ELSE

GOTO S11.77

GOTO S11.110

ENDIF

S11.77
'L2' in Error Indication := CARD DATA ERROR

S11.78
IF

['Relay resistance performed' in Terminal Verification Results =
RRP PERFORMED]

THEN

GOTO S11.79

ELSE

GOTO S11.110

ENDIF

S11.79
IF
THEN

[IsNotEmpty(TagOf(Track 2 Equivalent Data))]

[GetLength(TagOf(Application PAN)) ≤ 8]

IF
THEN

Replace 'Discretionary Data' in Track 2 Equivalent Data with
'0000000000000' (13 hexadecimal zeroes).  Pad with 'F' if needed to ensure whole bytes.

ELSE

Replace 'Discretionary Data' in Track 2 Equivalent Data with
'0000000000' (10 hexadecimal zeroes).  Pad with 'F' if needed to ensure whole bytes.

ENDIF

IF

[IsNotEmpty(TagOf(CA Public Key Index (Card))) AND
  CA Public Key Index (Card) < '0A']

THEN

Replace the most significant digit of the 'Discretionary Data' in Track 2
Equivalent Data with a digit representing CA Public Key Index (Card).

ENDIF
Replace the second most significant digit of the 'Discretionary Data' in Track 2
Equivalent Data with a digit representing RRP Counter.


Convert the two least significant bytes of Device Relay Resistance Entropy from 2 byte binary to 5 digit decimal by considering the two bytes as an
integer in the range 0 to 65535.  Replace the 5 digits of 'Discretionary Data' in
Track 2 Equivalent Data that follow the RRP Counter digit with that value.

[GetLength(TagOf(Application PAN)) ≤ 8]

IF
THEN

Convert the third least significant byte of Device Relay Resistance
Entropy from binary to 3 digit decimal in the range 0 to 255. Replace the next 3 digits of 'Discretionary Data' in Track 2 Equivalent Data
with that value.

ENDIF
Divide the Measured Relay Resistance Processing Time by 10 to give a count in milliseconds.  If the value exceeds '03E7' (999), then set the value to '03E7'.
Convert this value from 2 byte binary to 3 digit decimal by considering the 2 bytes as an integer.  Replace the 3 least significant digits of 'Discretionary
Data' in Track 2 Equivalent Data with this 3 digit decimal value.

ENDIF


Invalid Response – 1

S11.90
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY
'Hold Time' in User Interface Request Data := Message Hold Time

S11.91
IF
THEN

['Write' in IDS Status in Torn Temp Record is set]

ELSE

GOTO S11.92

GOTO S11.93

ENDIF

S11.92
Torn Record := Torn Temp Record

S11.93
IF
THEN

['Write' in IDS Status is set]

ELSE

GOTO S11.94

GOTO S11.95

ENDIF

S11.94
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
SET 'Data Record Present' in Outcome Parameter Set
CreateEMVDataRecord ()
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


S11.95
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


Invalid Response – 2

S11.101
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY
'Hold Time' in User Interface Request Data := Message Hold Time

S11.102
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)) ,
GetTLV(TagOf(User Interface Request Data))) Signal


Valid Response

S11.110
SET 'Data Record Present' in Outcome Parameter Set
CreateEMVDataRecord ()

S11.111
IF

[IsNotEmpty(TagOf(POS Cardholder Interaction Information)) AND
 (POS Cardholder Interaction Information AND '00030F' ≠ '000000')]

THEN

ELSE

GOTO S11.112

GOTO S11.114

ENDIF

S11.112
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B

S11.113
FOR every entry in the Phone Message
{

IF

[(PCII Mask AND POS Cardholder Interaction Information) =
  PCII Value]

THEN

'Message Identifier' in User Interface Request Data := Message
Identifier
'Status' in User Interface Request Data := Status
'Hold Time' in User Interface Request Data := Message Hold Time
EXIT loop

ENDIF

}


S11.114
IF
THEN

[(Cryptogram Information Data AND 'C0') = '40']

'Status' in Outcome Parameter Set := APPROVED

ELSE

[(Cryptogram Information Data AND 'C0') = '80']

IF
THEN

'Status' in Outcome Parameter Set := ONLINE REQUEST

ELSE

Check if Transaction Type indicates a cash transaction (cash withdrawal or cash disbursement) or a purchase transaction (purchase
or purchase with cashback).
IF

[Transaction Type = '01' OR Transaction Type = '17' OR
 Transaction Type = '00' OR Transaction Type = '09']

THEN

IF

THEN

ELSE

[(IsNotEmpty(TagOf(Third Party Data)) AND
 ('Unique Identifier' in Third Party Data AND '8000' =
'0000') AND
 ('Device Type' in Third Party Data ≠ '3030'))
OR
('IC with contacts' in Terminal Capabilities is not set)]

'Status' in Outcome Parameter Set := DECLINED

'Status' in Outcome Parameter Set := TRY ANOTHER
INTERFACE

ENDIF

ELSE

'Status' in Outcome Parameter Set := END APPLICATION

ENDIF

ENDIF

ENDIF


S11.115
'Status' in User Interface Request Data := NOT READY
[(Cryptogram Information Data AND 'C0') = '40']
IF
THEN

'Hold Time' in User Interface Request Data := Message Hold Time
IF [IsNotEmpty(TagOf((Balance Read After Gen AC))]
THEN

'Value Qualifier' in User Interface Request Data := BALANCE
'Value' in User Interface Request Data := Balance Read After Gen AC
IF
THEN

[IsNotEmpty(TagOf(Application Currency Code))]

'Currency Code' in User Interface Request Data := Application
Currency Code

ENDIF

ENDIF
IF ['CVM' in Outcome Parameter Set = OBTAIN SIGNATURE]
THEN

'Message Identifier' in User Interface Request Data := APPROVED –
SIGN

ELSE

'Message Identifier' in User Interface Request Data := APPROVED

ENDIF

ELSE

IF [(Cryptogram Information Data AND 'C0') = '80']
THEN

'Hold Time' in User Interface Request Data :='000000'
'Message Identifier' in User Interface Request Data :=
AUTHORISING – PLEASE WAIT

ELSE

Check if Transaction Type indicates a cash transaction (cash withdrawal or cash disbursement) or a purchase transaction (purchase
or purchase with cashback).
IF

[Transaction Type = '01' OR Transaction Type = '17' OR
 Transaction Type = '00' OR Transaction Type = '09']

THEN

'Hold Time' in User Interface Request Data := Message Hold
Time


IF

[(IsNotEmpty(TagOf(Third Party Data)) AND
 ('Unique Identifier' in Third Party Data AND '8000' =
'0000') AND
 ('Device Type' in Third Party Data ≠ '3030'))
OR
('IC with contacts' in Terminal Capabilities is not set)]

THEN

ELSE

'Message Identifier' in User Interface Request Data :=
DECLINED

'Message Identifier' in User Interface Request Data :=
INSERT CARD

ENDIF

ELSE

'Hold Time' in User Interface Request Data := '000000'
'Message Identifier' in User Interface Request Data :=
CLEAR DISPLAY

ENDIF

ENDIF

ENDIF

S11.116
IF
THEN

[IsNotEmptyList(Tags To Write After Gen AC)]

GOTO S11.117

ELSE

GOTO S11.118.1

ENDIF

S11.117
TLV = GetAndRemoveFromList(Tags To Write Yet After Gen AC)
Prepare the PUT DATA command with TLV as defined in section 5.7

S11.118
Send CA(PUT DATA command) Signal


S11.118.1
IF

[IsNotEmpty(TagOf(POS Cardholder Interaction Information)) AND
 (POS Cardholder Interaction Information AND '00030F' ≠ '000000')]

THEN

ELSE

GOTO S11.119

GOTO S11.121

ENDIF

S11.119
Send MSG(User Interface Request Data) Signal

S11.120
CreateEMVDiscretionaryData ()
SET 'UI Request on Restart Present' in Outcome Parameter Set
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S11.121
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


### 6.20  State 12 – Waiting for Put Data Response Before

Generate AC

#### 6.20.1  Local Variables

Name

Length

Format

Description

Return Code


SW12

T

L

V


var.

var.

var. up to

#### 6.20.2  Flow Diagram

b

b

b

b

b

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

Status bytes

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Figure 6.19 shows the flow diagram of s12 – waiting for put data
response before generate AC. Symbols in this diagram are labelled S12.X.


Figure 6.19—State 12 Flow Diagram


s12 - waiting for put data response before generate ACSTOPRADET L1RSPOUT (end application)Exit kernel61234S12OUT (end application)Exit kernel798SW12 = '9000'YesNoPrepare PUT DATA Update Tags To Write Yet Before Gen ACCA (PUT DATA)Tags To Write Yet Before Gen AC Empty?NoYess12 - waiting for put data response before generate AC1011Pre-Gen AC Put Data Status := Completed1225Prepare UI Request (Try Again)


13151618191417s10 - waiting for recover AC responseYesNos9 - waiting for generate AC response - 1S122YesNoRecovery?Prepare RECOVER AC CA (RECOVER AC)Prepare GENERATE ACCA (GENERATE AC)Torn Transaction?If yes, store reference to torn record inTorn EntryCopy record referenced by Torn Entry in Torn Temp Record


#### 6.20.3  Processing

S12.1
Receive L1RSP Signal with Return Code

S12.2
Receive RA Signal with SW12

S12.3
Receive STOP Signal

S12.4
Receive DET Signal

S12.5
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S12.6
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S12.7
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S12.8
IF
THEN

[SW12 = '9000']

ELSE

GOTO S12.9

GOTO S12.13

ENDIF


S12.9
IF
THEN

[IsEmptyList(Tags To Write Yet Before Gen AC)]

ELSE

GOTO S12.12

GOTO S12.10

ENDIF

S12.10
TLV := GetAndRemoveFromList(Tags To Write Yet Before Gen AC)
Prepare PUT DATA command for TLV as specified in section 5.7

S12.11
Send CA(PUT DATA command) Signal

S12.12
SET 'Completed' in Pre-Gen AC Put Data Status

S12.13
IF

[IsNotEmpty(TagOf(DRDOL)) AND
 Max Number of Torn Transaction Log Records ≠ 0]

THEN

ELSE

GOTO S12.14

GOTO S12.15

ENDIF


S12.14
FOR every Record in Torn Transaction Log
{

[IsNotEmpty(TagOf(Application PAN Sequence Number))]

IF
THEN

IF

[Application PAN in Record = Application PAN  AND
 Application PAN Sequence Number in Record = Application
PAN Sequence Number ]

THEN

Store reference to Record in Torn Entry for later use
GOTO S12.17

ENDIF

ELSE

IF

[Application PAN in Record = Application PAN AND
 Application PAN Sequence Number is not present in Record]

THEN

Store reference to Record in Torn Entry for later use
GOTO S12.17

ENDIF

ENDIF

}
GOTO S12.15

S12.15
Prepare GENERATE AC command as specified in section 7.6

S12.16
Send CA(GENERATE AC) Signal

S12.17
Copy record referenced by Torn Entry into Torn Temp Record

S12.18
DRDOL Related Data := DRDOL Related Data in Torn Temp Record
Prepare RECOVER AC command as specified in section 5.9

S12.19
Send CA(RECOVER AC) Signal


### 6.21 State 13 – Waiting for CCC Response – 1

#### 6.21.1  Local Variables

Name

Length

Format

Description

Return Code


Parsing Result


SW12

nUN'


Response
Message Data
Field

var. up to

q

t


b

b

b

n

b

n

n

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

Boolean used to store result of parsing a TLV string

Status bytes

nUN' is used to store the value to be copied in the last digit of the
'Discretionary Data' in Track 1 Data and Track 2 Data

TLV encoded string included in
R-APDU of COMPUTE
CRYPTOGRAPHIC CHECKSUM

Number of CVC3 digits to be copied in the 'Discretionary Data' in Track 1 Data
and Track 2 Data

Number of ATC digits to be copied in the 'Discretionary Data' in Track 1 Data
and Track 2 Data

#### 6.21.2  Flow Diagram

Figure 6.20 shows the flow diagram of s13 – waiting for CCC response
– 1. Symbols in this diagram are labelled S13.X.


Figure 6.20—State 13 Flow Diagram


9s13 - waiting for CCC response - 1RADET SW12 = '9000'YesSTOPs13 - waiting for CCC response - 1Parse responseUpdate TLV DatabaseL1RSP167811NoS13110Error Indication := STATUS BYTESAInvalid responseExit kernel4OUT (end application)5Wait (2Failed MS Cntr * 300) ms2Failed MS Cntr := Min (Failed MS Cntr+1, 5)3Prepare UI Request (Try Again)


14.112 Parsing OKATC present?YesNoYesNoS131214.4Error Indication := CARD DATA MISSING14.2CVC3 (track 2)present?YesNoNoYesYesNonUN' = nUNNonUN' = (nUN + 5) modulo 10Yes414.3PCII present?14.5PCII present?14.614.714.8"Offline PINsuccessful" in PCII set?AInvalid response13Error Indication := PARSING ERRORMSG (card read OK)12.1


20 Track 1 Data present ?Copy CVC3(Track 1), UN, and ATC in Track 1 DataCopy nUN' in Track 1 DataYesNo2122S132Copy nUN' in Track 2 Data19315Track 1 Data present and CVC3 (Track 1)  not present ?Copy CVC3(Track 2), UN, and ATC in Track 2 Data18Failed MS Cntr := 017NoYesAInvalid responseError Indication := CARD DATA MISSING16


S13Exit kernel24CVM Limit exceeded?NoYes2526OUT (online, Mag Stripe CVM – No CVM Req)OUT (online, Mag Stripe CVM – CVM Req)3


OUT (end application)Exit kernel4445Display phone message441Second tap needed?YesExit kernelOUT (declined)43NoS13Wait (2Failed MS Cntr * 300) ms42.1Failed MS Cntr := Min (Failed MS Cntr+1, 5)42.2Wait (2Failed MS Cntr * 300) ms44.1Failed MS Cntr := Min (Failed MS Cntr+1, 5)44.2


S13Exit kernel32OUT (end application)33AInvalid responseWait (2Failed MS Cntr * 300) ms30Failed MS Cntr := Min (Failed MS Cntr+1, 5)31Prepare UI Request (Other Card)


#### 6.21.3  Processing

S13.1
Receive L1RSP Signal with Return Code

S13.2
Wait for (2Failed MS Cntr * 300) ms
Note that Failed MS Cntr is stored in the scratch pad provided to the Kernel at
instantiation. Dependent on the implementation, it may be that Failed MS Cntr does not exist the first time the Kernel is executed. In this case, Failed MS Cntr must be
created and initialized to zero.

S13.3
Failed MS Cntr := min(Failed MS Cntr + 1, 5)

S13.4
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S13.5
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S13.6
Receive RA Signal with Response Message Data Field and SW12

S13.7
Receive STOP Signal

S13.8
Receive DET Signal

S13.9
IF
THEN

[SW12 = '9000']

ELSE

GOTO S13.11

GOTO S13.10

ENDIF


S13.10
'L2' in Error Indication := STATUS BYTES
'SW12' in Error Indication := SW12

S13.11
IF

[(Length of Response Message Data Field > 0) AND
  (Response Message Data Field[1] = '77')]

THEN

Parsing Result := ParseAndStoreCardResponse(Response Message Data Field)

ELSE

Parsing Result := FALSE

ENDIF

S13.12
IF
THEN

[Parsing Result]

GOTO S13.12.1

ELSE

GOTO S13.13

ENDIF

S13.12.1
'Message Identifier' in User Interface Request Data := CLEAR DISPLAY
'Status' in User Interface Request Data := CARD READ SUCCESSFULLY
'Hold Time' in User Interface Request Data := '000000'
Send MSG(User Interface Request Data) Signal

S13.13
'L2' in Error Indication := PARSING ERROR

S13.14.1
IF
THEN

[IsNotEmpty(TagOf(Application Transaction Counter))]

ELSE

GOTO S13.14.2

GOTO S13.14.4

ENDIF


S13.14.2
IF
THEN

[IsNotEmpty(TagOf(CVC3 (Track2)))]

ELSE

GOTO S13.14.5

GOTO S13.14.3

ENDIF

S13.14.3
IF
THEN

[IsNotEmpty(TagOf(POS Cardholder Interaction Information))]

ELSE

GOTO S13.41

GOTO S13.14.4

ENDIF

S13.14.4
'L2' in Error Indication := CARD DATA MISSING

S13.14.5
IF
THEN

[IsNotEmpty(TagOf(POS Cardholder Interaction Information))]

ELSE

GOTO S13.14.6

GOTO S13.14.7

ENDIF

S13.14.6
IF

['OD-CVM verification successful' in POS Cardholder Interaction
Information is set]

THEN

ELSE

GOTO S13.14.8

GOTO S13.14.7

ENDIF

S13.14.7
nUN' := nUN

S13.14.8
nUN' := (nUN + 5) modulo 10


S13.15
IF

[IsNotEmpty(TagOf(Track 1 Data))
AND
 (IsNotPresent(TagOf(CVC3 (Track1))) OR
   IsEmpty(TagOf(CVC3 (Track1))))]

THEN

ELSE

GOTO S13.16

GOTO S13.17

ENDIF

S13.16
'L2' in Error Indication := CARD DATA MISSING

S13.17
Failed MS Cntr := 0

S13.18
q := Number of non-zero bits in PCVC3(Track2) t := NATC(Track2)

Convert the binary encoded CVC3 (Track2) to the BCD encoding of the corresponding number expressed in base 10. Copy the q least significant digits of the
BCD encoded CVC3 (Track2) in the eligible positions of the 'Discretionary Data' in
Track 2 Data. The eligible positions are indicated by the q non-zero bits in
PCVC3(Track2).

Replace the nUN least significant eligible positions of the 'Discretionary Data' in
Track 2 Data by the nUN least significant digits of Unpredictable Number (Numeric).
The eligible positions in the 'Discretionary Data' in Track 2 Data are indicated by the nUN least significant non-zero bits in PUNATC(Track2).

If t  0, convert the Application Transaction Counter to the BCD encoding of the corresponding number expressed in base 10. Replace the t most significant eligible
positions of the 'Discretionary Data' in Track 2 Data by the t least significant digits of the BCD encoded Application Transaction Counter. The eligible positions in the
'Discretionary Data' in Track 2 Data are indicated by the t most significant non-zero bits in PUNATC(Track2).

S13.19
Copy nUN' into the least significant digit of the 'Discretionary Data' in Track 2 Data


S13.20
IF
THEN

[IsNotEmpty(TagOf(Track 1 Data))]

ELSE

GOTO S13.21

GOTO S13.24

ENDIF

S13.21
q := Number of non-zero bits in PCVC3(Track1) t := NATC(Track1)

Convert the binary encoded CVC3 (Track1) to the BCD encoding of the corresponding number expressed in base 10. Convert the q least significant digits of
the BCD encoded CVC3 (Track1) into ASCII format and copy the q ASCII encoded
CVC3 (Track1) characters into the eligible positions of the 'Discretionary Data' in
Track 1 Data. The eligible positions are indicated by the q non-zero bits in
PCVC3(Track1).

Convert the BCD encoded Unpredictable Number (Numeric) into ASCII format and replace the nUN least significant eligible positions of the 'Discretionary Data' in Track
1 Data by the nUN least significant characters of the ASCII encoded Unpredictable
Number (Numeric). The eligible positions in the 'Discretionary Data' in Track 1 Data are indicated by the nUN least significant non-zero bits in PUNATC(Track1).

If t  0, convert the Application Transaction Counter to the BCD encoding of the corresponding number expressed in base 10. Convert the t least significant digits of
the BCD encoded Application Transaction Counter into ASCII format. Replace the t most significant eligible positions of the 'Discretionary Data' in Track 1 Data by the t
ASCII encoded Application Transaction Counter characters. The eligible positions in the 'Discretionary Data' in Track 1 Data are indicated by the t most significant non-
zero bits in PUNATC(Track1).

S13.22
Convert nUN' into the ASCII format
Copy the ASCII encoded nUN' character into the least significant position of the
'Discretionary Data' in Track 1 Data


S13.24
IF
THEN

[Amount, Authorized (Numeric) > Reader CVM Required Limit ]

ELSE

GOTO S13.26

GOTO S13.25

ENDIF

S13.25
'Status' in Outcome Parameter Set := ONLINE REQUEST
'CVM' in Outcome Parameter Set := 'CVM' in Mag-stripe CVM Capability – No CVM
Required
IF

['CVM' in Mag-stripe CVM Capability – No CVM Required = OBTAIN
SIGNATURE]

THEN

'Receipt' in Outcome Parameter Set := YES

ENDIF
SET 'Data Record Present' in Outcome Parameter Set
CreateMSDataRecord ()
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data))) Signal

S13.26
'Status' in Outcome Parameter Set := ONLINE REQUEST
'CVM' in Outcome Parameter Set := 'CVM' in Mag-stripe CVM Capability – CVM
Required
'Receipt' in Outcome Parameter Set := YES
SET 'Data Record Present' in Outcome Parameter Set
CreateMSDataRecord ()
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data))) Signal

S13.41
IF  [POS Cardholder Interaction Information AND '00030F' ≠ '000000']
THEN

ELSE

GOTO S13.44

GOTO S13.42.1


ENDIF

S13.42.1
Wait for (2Failed MS Cntr * 300) ms
Note that Failed MS Cntr is stored in the scratch pad provided to the Kernel at
instantiation. Dependent on the implementation, it may be that Failed MS Cntr does not exist the first time the Kernel is executed. In this case, Failed MS Cntr must be
created and initialized to zero.

S13.42.2
Failed MS Cntr := min(Failed MS Cntr + 1, 5)

S13.43
'Hold Time' in User Interface Request Data := Message Hold Time
'Message Identifier' in User Interface Request Data := DECLINED
'Status' in User Interface Request Data := NOT READY
'Status' in Outcome Parameter Set := DECLINED
SET 'Data Record Present' in Outcome Parameter Set
SET 'UI Request on Outcome Present' in Outcome Parameter Set
CreateMSDiscretionaryData ()
CreateMSDataRecord ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S13.44
FOR every entry in the Phone Message Table
{

IF

[(PCII Mask AND
 POS Cardholder Interaction Information) = PCII Value]

THEN

'Message Identifier' in User Interface Request Data := Message
Identifier
'Status' in User Interface Request Data := Status
Send MSG(User Interface Request Data) Signal
EXIT loop

ENDIF

}


S13.44.1
Wait for (2Failed MS Cntr * 300) ms
Note that Failed MS Cntr is stored in the scratch pad provided to the Kernel at
instantiation. Dependent on the implementation, it may be that Failed MS Cntr does not exist the first time the Kernel is executed. In this case, Failed MS Cntr must be
created and initialized to zero.

S13.44.2
Failed MS Cntr := min(Failed MS Cntr + 1, 5)

S13.45
'Hold Time' in User Interface Request Data := '000000'
'Status' in User Interface Request Data := READY TO READ
SET 'UI Request on Restart Present' in Outcome Parameter Set
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'Data Record Present' in Outcome Parameter Set
CreateMSDataRecord ()
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


Invalid Response

S13.30
Wait for (2Failed MS Cntr * 300) ms
Note that Failed MS Cntr is stored in the scratch pad provided to the Kernel at
instantiation. Dependent on the implementation, it may be that Failed MS Cntr does not exist the first time the Kernel is executed. In this case, Failed MS Cntr must be
created and initialized to zero.

S13.31
Failed MS Cntr := min(Failed MS Cntr + 1, 5)

S13.32
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY
'Hold Time' in User Interface Request Data := Message Hold Time

S13.33
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication:= 'Message Identifier' in User Interface Request
Data
CreateMSDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


### 6.22 State 14 – Waiting for CCC Response – 2

#### 6.22.1  Local Variables

Name

Length

Format

Description

Return Code


Parsing Result


SW12


Response
Message Data
Field

nUN'

q

t

var. up to


b

b

b

b

n

n

n

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

Boolean used to store result of parsing a TLV string

Status bytes

TLV encoded string included in
R-APDU of COMPUTE
CRYPTOGRAPHIC CHECKSUM

nUN' is used to store the value to be copied in the last digit of the
'Discretionary Data' in Track 1 Data and Track 2 Data

Number of CVC3 digits to be copied in the 'Discretionary Data' in Track 1 Data
and Track 2 Data

Number of ATC digits to be copied in the 'Discretionary Data' in Track 1 Data
and Track 2 Data

#### 6.22.2  Flow Diagram

Figure 6.21 shows the flow diagram of s14 – waiting for CCC response
– 2. Symbols in this diagram are labelled S14.X.


Figure 6.21—State 14 Flow Diagram


9s14 - waiting for CCC response - 2RADET SW12 = '9000'YesSTOPs14 - waiting for CCC response - 2Parse responseUpdate TLV databaseL1RSP118761NoS14110Error Indication := STATUS BYTESAInvalid responseExit kernel4OUT (end application)5Wait (2Failed MS Cntr * 300) ms2Failed MS Cntr := Min (Failed MS Cntr+1, 5)3Prepare UI Request (Try Again)


16151412 Parsing OKATC and PCII present ?YesNoCVC3 (Track 2)  present ?YesYesNoTrack 1 Data present and CVC3 (Track 1)  not present ?YesNoNoS1412313AInvalid responseError Indication := PARSING ERROR17AInvalid responseError Indication := CARD DATA MISSINGMSG (card read OK)12.1


2120‘Offline PIN Successful’ in PCII set?YesCVM Required Limit exceeded?NoYesNoCopy CVC3(Track 2), UN, and ATC in Track 2 DataCopy nUN' in Track 2 Data2627nUN' := (nUN + 5) modulo 1024nUN' := nUN252421.1Error Indication := CARD DATA ERRORAFailed MS Cntr := 025.1Invalid responseS14


OUT (end application)Exit kernel2223Display phone message319.1Second tap needed?YesExit kernelOUT (declined)19.3NoWait (2Failed MS Cntr * 300) ms22.1Failed MS Cntr := Min (Failed MS Cntr+1, 5)22.2Wait (2Failed MS Cntr * 300) ms19.2.1Failed MS Cntr := Min (Failed MS Cntr+1, 5)19.2.2S14


28 Exit kernelYesTrack 1 Data present ?Copy CVC3(Track 1), UN, and ATC in Track 1 DataCopy nUN' in Track 1 DataYesNo2930343332‘Offline PIN Successful’ in PCII set?NoOUT (online, no cvm)OUT (online, confirmation code verified)S144


S14Exit kernel42OUT (end application)43AInvalid responseWait (2Failed MS Cntr * 300) ms40Failed MS Cntr := Min (Failed MS Cntr+1, 5)41Prepare UI Request (Other Card)


#### 6.22.3  Processing

S14.1
Receive L1RSP Signal with Return Code

S14.2
Wait for (2Failed MS Cntr * 300) ms
Note that Failed MS Cntr is stored in the scratch pad provided to the Kernel at
instantiation. Dependent on the implementation, it may be that Failed MS Cntr does not exist the first time the Kernel is executed. In this case, Failed MS Cntr must be
created and initialized to zero.

S14.3
Failed MS Cntr := min(Failed MS Cntr + 1, 5)

S14.4
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S14.5
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S14.6
Receive RA Signal with Response Message Data Field and SW12

S14.7
Receive STOP Signal

S14.8
Receive DET Signal

S14.9
IF
THEN

[SW12 = '9000']

ELSE

GOTO S14.11

GOTO S14.10

ENDIF


S14.10
'L2' in Error Indication := STATUS BYTES
'SW12' in Error Indication := SW12

S14.11
IF

[(Length of Response Message Data Field > 0) AND
  (Response Message Data Field[1] = '77')]

THEN

Parsing Result := ParseAndStoreCardResponse(Response Message Data Field)

ELSE

Parsing Result := FALSE

ENDIF

S14.12
IF
THEN

[Parsing Result]

GOTO S14.12.1

ELSE

GOTO S14.13

ENDIF

S14.12.1
'Message Identifier' in User Interface Request Data := CLEAR DISPLAY
'Status' in User Interface Request Data := CARD READ SUCCESSFULLY
'Hold Time' in User Interface Request Data := '000000'
Send MSG(User Interface Request Data) Signal

S14.13
'L2' in Error Indication := PARSING ERROR

S14.14
IF

[IsNotEmpty(TagOf(Application Transaction Counter)) AND
 IsNotEmpty(TagOf(POS Cardholder Interaction Information))]

THEN

ELSE

GOTO S14.15

GOTO S14.17

ENDIF


S14.15
IF
THEN

[IsNotEmpty(TagOf(CVC3 (Track2)))]

ELSE

GOTO S14.16

GOTO S14.19.1

ENDIF

S14.16
IF

[IsNotEmpty(TagOf(Track 1 Data))
AND
 (IsNotPresent(TagOf(CVC3 (Track1))) OR
  IsEmpty(TagOf(CVC3 (Track1))))]

THEN

ELSE

GOTO S14.17

GOTO S14.20

ENDIF

S14.17
'L2' in Error Indication := CARD DATA MISSING

S14.19.1
IF  [POS Cardholder Interaction Information AND '00030F' ≠ '000000']
THEN

GOTO S14.22

ELSE

GOTO S14.19.2.1

ENDIF

S14.19.2.1
Wait for (2Failed MS Cntr * 300) ms
Note that Failed MS Cntr is stored in the scratch pad provided to the Kernel at
instantiation. Dependent on the implementation, it may be that Failed MS Cntr does not exist the first time the Kernel is executed. In this case, Failed MS Cntr must be
created and initialized to zero.

S14.19.2.2
Failed MS Cntr := min(Failed MS Cntr + 1, 5)

S14.19.3
'Hold Time' in User Interface Request Data := Message Hold Time
'Message Identifier' in User Interface Request Data := DECLINED
'Status' in User Interface Request Data := NOT READY


'Status' in Outcome Parameter Set := DECLINED
SET 'Data Record Present' in Outcome Parameter Set
SET 'UI Request on Outcome Present' in Outcome Parameter Set
CreateMSDiscretionaryData ()
CreateMSDataRecord ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)) ,
GetTLV(TagOf(User Interface Request Data))) Signal

S14.20
IF

['OD-CVM verification successful' in POS Cardholder Interaction
Information is set]

THEN

ELSE

GOTO S14.24

GOTO S14.21

ENDIF

S14.21
IF
THEN

[Amount, Authorized (Numeric) > Reader CVM Required Limit ]

GOTO S14.21.1

ELSE

GOTO S14.25

ENDIF

S14.21.1
'L2' in Error Indication := CARD DATA ERROR

S14.22
FOR every entry in the Phone Message Table
{

IF

[(PCII Mask AND
 POS Cardholder Interaction Information) = PCII Value]

THEN

'Message Identifier' in User Interface Request Data := Message
Identifier
'Status' in User Interface Request Data := Status
Send MSG(User Interface Request Data) Signal
EXIT loop

ENDIF

}


S14.22.1
Wait for (2Failed MS Cntr * 300) ms
Note that Failed MS Cntr is stored in the scratch pad provided to the Kernel at
instantiation. Dependent on the implementation, it may be that Failed MS Cntr does not exist the first time the Kernel is executed. In this case, Failed MS Cntr must be
created and initialized to zero.

S14.22.2
Failed MS Cntr := min(Failed MS Cntr + 1, 5)

S14.23
'Hold Time' in User Interface Request Data := '000000'
'Status' in User Interface Request Data := READY TO READ
SET 'UI Request on Restart Present' in Outcome Parameter Set
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'Data Record Present' in Outcome Parameter Set
CreateMSDataRecord ()
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S14.24
nUN' := (nUN + 5) modulo 10

S14.25
nUN' := nUN

S14.25.1
Failed MS Cntr := 0


S14.26
q := Number of non-zero bits in PCVC3(Track2) t := NATC(Track2)

Convert the binary encoded CVC3 (Track2) to the BCD encoding of the corresponding number expressed in base 10. Copy the q least significant digits of the
BCD encoded CVC3 (Track2) in the eligible positions of the 'Discretionary Data' in
Track 2 Data. The eligible positions are indicated by the q non-zero bits in
PCVC3(Track2).

Replace the nUN least significant eligible positions of the 'Discretionary Data' in
Track 2 Data by the nUN least significant digits of Unpredictable Number (Numeric).
The eligible positions in the 'Discretionary Data' in Track 2 Data are indicated by the nUN least significant non-zero bits in PUNATC(Track2).

If t  0, convert the Application Transaction Counter to the BCD encoding of the corresponding number expressed in base 10. Replace the t most significant eligible
positions of the 'Discretionary Data' in Track 2 Data by the t least significant digits of the BCD encoded Application Transaction Counter. The eligible positions in the
'Discretionary Data' in Track 2 Data are indicated by the t most significant non-zero bits in PUNATC(Track2).

S14.27
Copy nUN' into the least significant digit of the 'Discretionary Data' in Track 2 Data

S14.28
IF
THEN

[IsNotEmpty(TagOf(Track 1 Data))]

ELSE

GOTO S14.29

GOTO S14.32

ENDIF


S14.29
q := Number of non-zero bits in PCVC3(Track1) t := NATC(Track1)

Convert the binary encoded CVC3 (Track1) to the BCD encoding of the corresponding number expressed in base 10. Convert the q least significant digits of
the BCD encoded CVC3 (Track1) into the ASCII format and copy the q ASCII encoded CVC3 (Track1) characters into the eligible positions of the 'Discretionary
Data' in Track 1 Data. The eligible positions are indicated by the q non-zero bits in
PCVC3(Track1).

Convert the BCD encoded Unpredictable Number (Numeric) into the ASCII format and replace the nUN least significant eligible positions of the 'Discretionary Data' in
Track 1 Data by the nUN least significant characters of the ASCII encoded
Unpredictable Number (Numeric). The eligible positions in the 'Discretionary Data' in
Track 1 Data are indicated by the nUN least significant non-zero bits in
PUNATC(Track1).

If t  0, convert the Application Transaction Counter to the BCD encoding of the corresponding number expressed in base 10. Convert the t least significant digits of
the Application Transaction Counter into the ASCII format. Replace the t most significant eligible positions of the 'Discretionary Data' in Track 1 Data by the t
ASCII encoded Application Transaction Counter characters. The eligible positions in the 'Discretionary Data' in Track 1 Data are indicated by the t most significant non-
zero bits in PUNATC(Track1).

S14.30
Convert nUN' into the ASCII format
Copy the ASCII encoded nUN' character into the least significant position of the
'Discretionary Data' in Track 1 Data

S14.32
IF

['OD-CVM verification successful' in POS Cardholder Interaction
Information is set]

THEN

ELSE

GOTO S14.34

GOTO S14.33

ENDIF


S14.33
'Status' in Outcome Parameter Set := ONLINE REQUEST
'CVM' in Outcome Parameter Set := NO CVM
SET 'Data Record Present' in Outcome Parameter Set
CreateMSDataRecord ()
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data))) Signal

S14.34
'Status' in Outcome Parameter Set := ONLINE REQUEST
'CVM' in Outcome Parameter Set := CONFIRMATION CODE VERIFIED
IF
THEN

[Amount, Authorized (Numeric) > Reader CVM Required Limit ]

'Receipt' in Outcome Parameter Set := YES

ENDIF
SET 'Data Record Present' in Outcome Parameter Set
CreateMSDataRecord ()
CreateMSDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data))) Signal


Invalid Response

S14.40
Wait for (2Failed MS Cntr * 300) ms
Note that Failed MS Cntr is stored in the scratch pad provided to the Kernel at
instantiation. Dependent on the implementation, it may be that Failed MS Cntr does not exist the first time the Kernel is executed. In this case, Failed MS Cntr must be
created and initialized to zero.

S14.41
Failed MS Cntr := min(Failed MS Cntr + 1, 5)

S14.42
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY
'Hold Time' in User Interface Request Data := Message Hold Time

S14.43
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication:= 'Message Identifier' in User Interface Request
Data
CreateMSDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


### 6.23  State 15 – Waiting for Put Data Response After

Generate AC

#### 6.23.1  Local Variables

Name

Length

Format

Description

SW12

T

L

V


var.

var.

var. up to

Tmp UI Request
Data


b

b

b

b

b

Status bytes

Tag of TLV encoded string

Length of TLV encoded string

Value of TLV encoded string

Local User Interface Request Data to clear display and change status to
CARD READ SUCCESSFULLY

#### 6.23.2  Flow Diagram

Figure 6.15 shows the flow diagram of s15 – waiting for put data
response after generate AC. Symbols in this diagram are labelled S15.X.


Figure 6.22—State 15 Flow Diagram


65s15 - waiting for put data response after generate ACSTOPRADET SW12 = '9000'YesNoPrepare PUT DATA Update Tags To Write Yet After Gen ACCA (PUT DATA)Tags To Write Yet After Gen AC Empty?NoYess15 - waiting for put data response after generate ACL1RSPs15 - waiting for put data response after generate AC123478Post-Gen AC Put Data Status := Completed9S151


OUTExit kernel11MSG (User Interface Request)10S1519.1PCIIindicates another tap needed?YesOUTExit kernel13MSG (card read OK)12No


#### 6.23.3  Processing

S15.1
Receive L1RSP Signal

S15.2
Receive RA Signal with SW12

S15.3
Receive STOP Signal

S15.4
Receive DET Signal

S15.5
IF
THEN

[SW12 = '9000']

ELSE

GOTO S15.6

GOTO S15.10

ENDIF

S15.6
IF
THEN

[IsEmptyList(Tags To Write Yet After Gen AC)]

ELSE

GOTO S15.9

GOTO S15.7

ENDIF

S15.7
TLV := GetAndRemoveFromList(Tags To Write Yet After Gen AC)
Prepare PUT DATA command for TLV as specified in section 5.7

S15.8
Send CA(PUT DATA command) Signal

S15.9
SET 'Completed' in Post-Gen AC Put Data Status


S15.9.1
IF

[IsNotEmpty(TagOf(POS Cardholder Interaction Information)) AND
 (POS Cardholder Interaction Information AND '00030F' ≠ '000000')]

THEN

ELSE

GOTO S15.10

GOTO S15.12

ENDIF

S15.10
'Status' in User Interface Request Data := CARD READ SUCCESSFULLY
Send MSG(User Interface Request Data) Signal

S15.11
CreateEMVDiscretionaryData ()
SET 'UI Request on Restart Present' in Outcome Parameter Set
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S15.12
Tmp UI Request Data := '0000 … 00'
'Message Identifier' in Tmp UI Request Data:= CLEAR DISPLAY
'Status' in Tmp UI Request Data:= CARD READ SUCCESSFULLY
'Hold Time' in Tmp UI Request Data:= '000000'
Send MSG(Tmp UI Request Data) Signal

S15.13
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),
GetTLV(TagOf(Data Record)),
GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


## 7 Procedures

### 7.1  Procedure – Pre-gen AC Balance Reading

#### 7.1.1 Local Variables

None

#### 7.1.2 Flow Diagram

Figure 7.1 shows the flow diagram of the Pre-gen AC Balance Reading procedure.
Symbols in this diagram are labelled BR1.X.


Figure 7.1—Pre-gen AC Balance Reading Flow Diagram


1 Pre-gen ac balance readingCard supports balance reading?CA (GET DATA)Prepare GET DATAYesNos16 - waiting for pre-gen ac balance342Balance Read Before Gen AC is present?NoBR1


#### 7.1.3 Processing

BR1.1
IF

[IsNotEmpty(TagOf(Application Capabilities Information)) AND
  'Support for balance reading' in Application Capabilities Information is set]

THEN

GOTO BR1.2

ELSE

EXIT BR1

ENDIF

BR1.2
IF
THEN

[IsPresent(TagOf(Balance Read Before Gen AC))]

GOTO BR1.3

ELSE

EXIT BR1

ENDIF

BR1.3
Prepare GET DATA command for '9F50' (Offline Accumulator Balance) as specified in section 5.5

BR1.4
Send CA(GET DATA) Signal


### 7.2  State 16 – Waiting for Pre-gen AC Balance

#### 7.2.1 Local Variables

Name

Length

Format

Description

Return Code


SW12


Response
Message Data
Field

var. up to

#### 7.2.2 Flow Diagram

b

b

b

Value returned with L1RSP Signal
(TIME OUT ERROR, PROTOCOL
ERROR, TRANSMISSION ERROR)

Status bytes

TLV encoded string included in
R-APDU of GET DATA

Figure 7.2 shows the flow diagram of s16 – waiting for pre-gen AC
balance. Symbols in this diagram are labelled S16.X.


Figure 7.2—State 16 Flow Diagram


s16 - waiting for pre-gen ac balanceRAL1RSPOUT (end application)Exit kernel314S168SW12 = '9000'YesNo9STOP6OUT (end application)Exit kernel7DET s16 - waiting for pre-gen ac balance52Parse R-APDUStore balance in Balance Read Before Gen ACPrepare UI Request (Try Again)


#### 7.2.3 Processing

S16.1
Receive L1RSP Signal with Return Code

S16.2
'Message Identifier' in User Interface Request Data := TRY AGAIN
'Status' in User Interface Request Data := READY TO READ
'Hold Time' in User Interface Request Data := '000000'

S16.3
'Status' in Outcome Parameter Set := END APPLICATION
'Start' in Outcome Parameter Set := B
SET 'UI Request on Restart Present' in Outcome Parameter Set
'L1' in Error Indication := Return Code
'Msg On Error' in Error Indication:= TRY AGAIN
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal

S16.4
Receive RA Signal with Response Message Data Field and SW12

S16.5
Receive DET Signal

S16.6
Receive STOP Signal

S16.7
'Status' in Outcome Parameter Set := END APPLICATION
'L3' in Error Indication := STOP
CreateEMVDiscretionaryData ()
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data))) Signal

S16.8
IF
THEN

[SW12 = '9000']

GOTO S16.9

ELSE

EXIT BR1

ENDIF


S16.9

Table 7.1—Response Message Data Field

'9F50'

'06'

Offline balance

IF

[(Length of Response Message Data Field = 9) AND
  (Response Message Data Field[1:2] = '9F50') AND
  (Response Message Data Field[3] = '06')]

THEN

Balance Read Before Gen AC := Response Message Data Field[4:9]

ENDIF


### 7.3  Procedure – Post-gen AC Balance Reading

#### 7.3.1 Local Variables

None

#### 7.3.2 Flow Diagram

Figure 7.3 shows the flow diagram of the Post-gen AC Balance Reading procedure.
Symbols in this diagram are labelled BR2.X.


Figure 7.3—Post-gen AC Balance Reading Flow Diagram


21 Post-gen ac balance readingCard supports balance reading?CA (GET DATA)Prepare GET DATAYesNos17 - waiting for post-gen ac balance34NoBR2Balance Read After Gen AC is present?


#### 7.3.3 Processing

BR2.1
IF

[IsNotEmpty(TagOf(Application Capabilities Information)) AND
  'Support for balance reading' in Application Capabilities Information is set]

THEN

GOTO BR2.2

ELSE

EXIT BR2

ENDIF

BR2.2
IF
THEN

[IsPresent(TagOf(Balance Read After Gen AC))]

GOTO BR2.3

ELSE

EXIT BR2

ENDIF

BR2.3
Prepare GET DATA command for '9F50' (Offline Accumulator Balance) as specified in section 5.5

BR2.4
Send CA(GET DATA) Signal


### 7.4  State 17 – Waiting for Post-gen AC Balance

#### 7.4.1 Local Variables

Name

Length

Format

Description

SW12


b

Status bytes

Response Message
Data Field

var. up to 256  b

TLV encoded string included in
R-APDU of GET DATA

#### 7.4.2 Flow Diagram

Figure 7.4 shows the flow diagram of s17 – waiting for post-gen AC
balance. Symbols in this diagram are labelled S17.X.


Figure 7.4—State 17 Flow Diagram


5s17 - waiting for post-gen ac balanceSTOPRADET L1RSPs17 - waiting for post-gen ac balanceSW12 = '9000'YesNo12346S17Parse R-APDUStore balance in Balance Read After Gen AC


#### 7.4.3 Processing

S17.1
Receive L1RSP Signal

S17.2
Receive RA Signal with Response Message Data Field and SW12

S17.3
Receive STOP Signal

S17.4
Receive DET Signal

S17.5
IF
THEN

[SW12 = '9000']

GOTO S17.6

ELSE

EXIT BR2

ENDIF

S17.6

Table 7.2—Response Message Data Field

'9F50'

'06'

Offline balance

IF

[(Length of Response Message Data Field = 9) AND
 (Response Message Data Field[1:2] = '9F50') AND
 (Response Message Data Field[3] = '06')]

THEN

Balance Read After Gen AC := Response Message Data Field[4:9]

ENDIF


#### 7.5.1 Local Variables

Name

Length

Format

Description

CVR

CVM Condition Code

CVM Code


b

b

b

Cardholder Verification Rule

Second byte of a CVR

First byte of a CVR

#### 7.5.2 Flow Diagram

Figure 7.5 shows the flow diagram of the CVM Selection procedure. Symbols in this
diagram are labelled CVM.X.


Figure 7.5—CVM Selection Flow Diagram


521346 CVM SelectionCVM RequiredLimit exceeded?Transaction CVM :=   Confirmation Code VerifiedCVM Results := (Plaintext PIN  verification performed by ICC,   '00',successful)Transaction CVM := No CVMCVM Results := ('3F', '00',   successful)NoYesYes‘Cardholder verification is supported’ in AIP is set?NoTransaction CVM := No CVMCVM Results := ('3F', '00',   unknown)NoYesCVM1On device cardholder verification supported?


111078921 YesyesyesNoNoCVM1432NoCVM List is not present or CVM List without CVRs?Transaction CVM := No CVMCVM Results := ('3F', '00',  unknown)Set ‘ICC Data Missing’ bit in TVRCVR := first CVR in CVM ListData for CVM Condition Code present?CVM Condition Code understood?CVR := next CVR in CVM List


171513121416 NoYesYesNoYesCVM32456YesNoCVM Condition Code in CVR satisfied?No more CVR in CVM List ?Transaction CVM := No CVMCVM Results := ('3F', '00',  failed)Set ‘Cardholder verification was  not successful’ bit in TVRCVM Code recognized?Set ‘Unrecognized CVR’ bit in TVRCVM Code supported and CVM Code is not ‘Fail CVM’ ?No
7  Procedures
### 7.5 Procedure – CVM Selection


23201918222425 YesNoYesYesNoCVM465Set Transaction CVM as indicated  in CVM CodeCVM Results := (CVR,unknown/successful)b7 of CVM Code set?No more CVR in CVM List ?NoTransaction CVM := No CVMSet ‘Cardholder verification was  not successful’ bit in TVRCVM Code = “Fail CVM”? CVM Results := (CVR,failed) CVM Results := ('3F', '00', failed)


#### 7.5.3 Processing

CVM.1
IF

['On device cardholder verification is supported' in Application Interchange
Profile is set AND
'On device cardholder verification supported' in Kernel Configuration is set]

THEN

ELSE

GOTO CVM.2

GOTO CVM.5

ENDIF

CVM.2
IF
THEN

[Amount, Authorized (Numeric) > Reader CVM Required Limit]

ELSE

GOTO CVM.4

GOTO CVM.3

ENDIF

CVM.3
'CVM' in Outcome Parameter Set := NO CVM
'CVM Performed' in CVM Results := '3F' (No CVM performed)
'CVM Condition' in CVM Results := '00'
'CVM Result' in CVM Results := '02' (successful)

CVM.4
'CVM' in Outcome Parameter Set := CONFIRMATION CODE VERIFIED
'CVM Performed' in CVM Results := '01' (on-device cardholder verification performed)
'CVM Condition' in CVM Results := '00'
'CVM Result' in CVM Results := '02' (successful)

CVM.5
IF

['Cardholder verification is supported' in Application Interchange Profile is
set]

THEN

ELSE

GOTO CVM.7

GOTO CVM.6

ENDIF


CVM.6
'CVM' in Outcome Parameter Set := NO CVM
'CVM Performed' in CVM Results := '3F' (No CVM performed)
'CVM Condition' in CVM Results := '00'
'CVM Result' in CVM Results := '00' (unknown)

CVM.7
IF
THEN

[IsNotPresent(TagOf(CVM List)) OR IsEmpty(TagOf(CVM List))]

ELSE

GOTO CVM.8

GOTO CVM.9

ENDIF

CVM.8
'CVM' in Outcome Parameter Set := NO CVM
'CVM Performed' in CVM Results := '3F' (No CVM performed)
'CVM Condition' in CVM Results := '00'
'CVM Result' in CVM Results := '00' (unknown)
SET 'ICC data missing' in Terminal Verification Results

CVM.9
CVR := first CV Rule in CVM List
CVM Code := CVR[1]
CVM Condition Code := CVR[2]

CVM.10
IF

[CVM Condition Code is understood (i.e. the CVM Condition Code is
included in Table 40 of Annex C.3 of [EMV Book 3])]

THEN

ELSE

GOTO CVM.11

GOTO CVM.13

ENDIF
Note that the Kernel may also understand proprietary CVM condition codes not
defined in Annex C.3 of [EMV Book 3].


CVM.11
IF

[Data required by the conditions expressed by the CVM Condition Code are
present in the TLV Database]

THEN

ELSE

GOTO CVM.12

GOTO CVM.13

ENDIF

CVM.12
IF
THEN

[Conditions expressed by the CVM Condition Code are satisfied]

ELSE

GOTO CVM.15

GOTO CVM.13

ENDIF

CVM.13
IF
THEN

[CVR is last CV Rule in CVM List]

ELSE

GOTO CVM.14

GOTO CVM.21

ENDIF

CVM.14
'CVM' in Outcome Parameter Set := NO CVM
'CVM Performed' in CVM Results := '3F' (No CVM performed)
'CVM Condition' in CVM Results := '00'
'CVM Result' in CVM Results := '01' (failed)
SET 'Cardholder verification was not successful' in Terminal Verification Results

CVM.15
IF

[CVM Code is recognized (i.e. the CVM Code is included in Table 39 of
Annex C.3 of [EMV Book 3])]

THEN

ELSE

GOTO CVM.17

GOTO CVM.16

ENDIF
Note that the Kernel may also recognize proprietary CVM codes not defined in
Annex C.3 of [EMV Book 3].


CVM.16
SET 'Unrecognised CVM' in Terminal Verification Results

CVM.17
Verify if the CVM Code is supported:
  For CVM Codes defined in Annex C.3 of [EMV Book 3], support must be

indicated in Terminal Capabilities.

  For CVM Codes not defined in Annex C.3 of [EMV Book 3], support may be

known explicitly.

  For combination CVMs, both CVM codes must be supported.
  Fail CVM processing ('00' or '40') must always be supported.
IF
THEN

[CVM Code is supported AND ((CVM Code AND '3F') ≠ '00')]

ELSE

GOTO CVM.18

GOTO CVM.19

ENDIF


CVM.18
IF
THEN

[(CVM Code AND '3F')= '02']

'CVM' in Outcome Parameter Set := ONLINE PIN
'CVM Result' in CVM Results := '00' (unknown)
SET 'Online PIN entered' in Terminal Verification Results

ELSE

[(CVM Code AND '3F') = '1E']

IF
THEN

'CVM' in Outcome Parameter Set := OBTAIN SIGNATURE
'CVM Result' in CVM Results := '00' (unknown)
'Receipt' in Outcome Parameter Set := YES

ELSE

[(CVM Code AND '3F') = '1F']

IF
THEN

'CVM' in Outcome Parameter Set := NO CVM
'CVM Result' in CVM Results := '02' (successful)

ELSE

Set 'CVM' in Outcome Parameter Set to proprietary value
'CVM Result' in CVM Results := '00' or '02'

ENDIF

ENDIF

ENDIF

'CVM Performed' in CVM Results := CVM Code
'CVM Condition' in CVM Results := CVM Condition Code

CVM.19
IF

[CVM Code[7] is set (i.e. apply succeeding CV Rule if this CVM is
unsuccessful)]

THEN

ELSE

GOTO CVM.20

GOTO CVM.22

ENDIF


CVM.20
IF
THEN

[CVR is last CV Rule in CVM List]

ELSE

GOTO CVM.22

GOTO CVM.21

ENDIF

CVM.21
CVR := next CV Rule in CVM List
CVM Code := CVR[1]
CVM Condition Code := CVR[2]

CVM.22
'CVM' in Outcome Parameter Set := NO CVM
SET 'Cardholder verification was not successful' in Terminal Verification Results

CVM.23
IF
THEN

[(CVM Code AND '3F') = '00']

ELSE

GOTO CVM.24

GOTO CVM.25

ENDIF

CVM.24
'CVM Performed' in CVM Results := CVM Code
'CVM Condition' in CVM Results := 'CVM Condition Code
'CVM Result' in CVM Results := '01' (failed)

CVM.25
'CVM Performed' in CVM Results := '3F'
'CVM Condition' in CVM Results := '00'
'CVM Result' in CVM Results := '01' (failed)


### 7.6  Procedure – Prepare Generate AC Command

#### 7.6.1 Local Variables

None

#### 7.6.2 Flow Diagram

Figure 7.6 shows the flow diagram of the Prepare Generate AC Command
procedure. Symbols in this diagram are labelled GAC.X.


Figure 7.6—Prepare Generate AC Command Flow Diagram


2431 Prepare GENERATE ACDSDOLnot empty?YesNoNoIDS Read Flag set?NoYesDS ODS Info not empty?YesCIDS Read onlyCDA failed in TVR set?NoYesDCDA FailedGACBNo IDS1


75 DS AC Type ANDDS ODS Info for Reader present?NoAC Type ≥ DS AC TypeYesYesNoGAC1AC Type := DS AC Type8AIDS Write6Error Indication := IDS DATA ERROR29DS ODS Info for Reader indicates DS ODS Term is usable for AC Type ?YesNo10‘Stop if no DS ODS Term’ in DS ODS Info for Reader is set ?11Error Indication := IDS NO MATCHING AC2YesCIDS Read onlyNo


GAC2OUT (end application)1312Exit kernelPrepare UI Request (Other Card)


252421 BNo IDS20CDA Flag set? Set AC Type in  Ref Control Param Do not request CDA in Ref Control Param2622AC Type := AACCDA failed in TVR set?AC Type = AAC?YesYesNoYesNoYesNo Set AC Type in  Ref Control Param Request CDA in Ref Control Param27NoCDA supported over TC, ARQC and AAC?NoYes23CIDS Read onlyDCDA FailedGAC3On device cardholder verification supported?


Create Generate AC command with CDOL1 Related Data29GAC3


4140 DSDOL includes DS DIGEST H?DS Digest H := OWHF2 (DS Input Term)YesNoDS Input Term present?YesNoAIDS Write4342DSVN = Version 1 ?DS Digest H := OWHF2AES(DS Input Term)44YesNoGAC4


Create Generate AC command with CDOL1 Related Data and  DSDOL Related Data Set AC Type in Ref Control Param Request CDA in Ref Control Param4547GAC4Set IDS Write Flag48


#### 7.6.3 Processing

GAC.1
IF
THEN

['Read' in IDS Status is set]

ELSE

GOTO GAC.2

GOTO GAC.20

ENDIF

GAC.2
IF
THEN

['CDA failed' in Terminal Verification Results is set]

GOTO GAC.22

ELSE

GOTO GAC.3

ENDIF

GAC.3
IF
THEN

[IsNotEmpty(TagOf(DS ODS Info))]

ELSE

GOTO GAC.4

GOTO GAC.27

ENDIF

GAC.4
IF
THEN

[IsNotEmpty(TagOf(DSDOL))]

ELSE

GOTO GAC.5

GOTO GAC.27

ENDIF

GAC.5
IF

[IsNotEmpty(TagOf(DS AC Type)) AND
 IsNotEmpty(TagOf(DS ODS Info For Reader))]

THEN

ELSE

GOTO GAC.7

GOTO GAC.6

ENDIF


GAC.6
'L2' in Error Indication := IDS DATA ERROR

GAC.7
IF

[('AC type' in DS AC Type = AAC)
  OR
  ('AC type' in AC Type = 'AC type' in DS AC Type)
  OR
  (('AC type' in DS AC Type = ARQC) AND ('AC type' in AC Type = TC))]

THEN

ELSE

GOTO GAC.8

GOTO GAC.9

ENDIF

GAC.8
'AC type' in AC Type := 'AC type' in DS AC Type

GAC.9
IF

[(('AC type' in AC Type = AAC) AND 'Usable for AAC' in DS ODS Info For
Reader is set)
OR
(('AC type' in AC Type = ARQC) AND 'Usable for ARQC' in DS ODS Info
For Reader is set)]

THEN

ELSE

GOTO GAC.40

GOTO GAC.10

ENDIF

GAC.10
IF
THEN

['Stop if no DS ODS Term' in DS ODS Info For Reader is set]

ELSE

GOTO GAC.11

GOTO GAC.27

ENDIF

GAC.11
'L2' in Error Indication := IDS NO MATCHING AC


GAC.12
'Message Identifier' in User Interface Request Data := ERROR – OTHER CARD
'Status' in User Interface Request Data := NOT READY

GAC.13
'Status' in Outcome Parameter Set := END APPLICATION
'Msg On Error' in Error Indication := ERROR – OTHER CARD
CreateEMVDiscretionaryData ()
SET 'UI Request on Outcome Present' in Outcome Parameter Set
Send OUT(GetTLV(TagOf(Outcome Parameter Set)),

GetTLV(TagOf(Discretionary Data)),
GetTLV(TagOf(User Interface Request Data))) Signal


No IDS

GAC.20
IF
THEN

['CDA' in ODA Status is set]

ELSE

GOTO GAC.21

GOTO GAC.22

ENDIF

GAC.21
IF
THEN

['CDA failed' in Terminal Verification Results is set]

ELSE

GOTO GAC.22

GOTO GAC.24

ENDIF

GAC.22
IF

['On device cardholder verification is supported' in Application Interchange
Profile is set AND
'On device cardholder verification supported' in Kernel Configuration is set]

THEN

ELSE

GOTO GAC.23

GOTO GAC.26

ENDIF

GAC.23
'AC type' in AC Type := AAC

GAC.24
IF
THEN

['AC type' in AC Type = AAC]

ELSE

GOTO GAC.25

GOTO GAC.27

ENDIF


GAC.25
IF

[IsNotEmpty(TagOf(Application Capabilities Information)) AND
 'CDA Indicator' in Application Capabilities Information = CDA
 SUPPORTED OVER TC, ARQC AND AAC]

THEN

ELSE

GOTO GAC.27

GOTO GAC.26

ENDIF

GAC.26
Reference Control Parameter : = '00'
'AC type' in Reference Control Parameter := 'AC type' in AC Type

GAC.27
Reference Control Parameter : = '00'
'AC type' in Reference Control Parameter := 'AC type' in AC Type
SET 'CDA signature requested' in Reference Control Parameter

GAC.29
Prepare GENERATE AC command as specified in section 5.4.2. Use CDOL1 to create CDOL1 Related Data as a concatenated list of data objects without tags or
lengths following the rules specified in section 4.1.4.


IDS Write

GAC.40
IF
THEN

[DSDOL includes TagOf(DS Digest H)]

ELSE

GOTO GAC.41

GOTO GAC.45

ENDIF

GAC.41
IF
THEN

[IsPresent(TagOf(DS Input (Term)))]

ELSE

GOTO GAC.42

GOTO GAC.45

ENDIF

GAC.42
IF

['Data Storage Version Number' in Application Capabilities Information =
  VERSION 1]

THEN

ELSE

GOTO GAC.43

GOTO GAC.44

ENDIF

GAC.43
DS Digest H := OWHF2(DS Input (Term))
Refer to section 8.2 for the description of OWHF2

GAC.44
DS Digest H := OWHF2AES(DS Input (Term))
Refer to section 8.3 for the description of OWHF2AES

GAC.45
Reference Control Parameter : = '00'
'AC type' in Reference Control Parameter := 'AC type' in AC Type
SET 'CDA signature requested' in Reference Control Parameter

GAC.47
Prepare GENERATE AC command as specified in section 5.4.2. Use CDOL1 and
DSDOL to create CDOL1 Related Data and DSDOL related data as concatenated lists of data objects without tags or lengths following the rules specified in section 4.1.4.


GAC.48
SET 'Write' in IDS Status


### 7.7  Procedure – Processing Restrictions

#### 7.7.1 Local Variables

None

#### 7.7.2 Flow Diagram

Figure 7.7 shows the flow diagram of the Processing Restrictions procedure.
Symbols in this diagram are labelled PRE.X.


Figure 7.7—Processing Restrictions Flow Diagram


21 Processing RestrictionsAVN (Card) present?YesAVN (Card) = AVN (Reader)1Set ‘ICC and terminal have different application versions’ in TVRNoNoYesPRE3Application Version Number Checking


54 Application Effective Date present?Yes Transaction Date < Application Effective DateSet ‘Application not yet effective’ in TVR6Yes7Transaction Date > Application Expiration DateSet ‘Expired Application’ in TVR8Yes1NoNo2NoApplication Effective/Expiration Date CheckingPRE


11121091413 NoYes2NoNoYesYesNo3YesApplication Usage Control CheckingYesNoPRESet ‘Requested service not allowed for card product’ in TVRIssuer Country Code present?AUC present?‘Valid at ATMs’ in AUC is set?ATM ?‘Valid at terminals other than ATMs’ in AUC is set?


181716153 Terminal Country Code = Issuer Country Code Cash transaction?‘Valid for domestic cash transactions’ set in AUC?Set ‘Requested service not allowed for card product’ in TVR‘Valid for international cash transactions’ set in AUC?Yes4YesNoYesNoNoNo19YesPRE


232220214 Terminal Country Code = Issuer Country Code Purchase transaction?‘Valid for domestic goods’ or ‘Valid for domestic services’ set in AUC?Set ‘Requested service not allowed for card product’ in TVR‘Valid for international goods’ or ‘Valid for international services’ set in AUC?YesNoYesNoNoNo24YesYesPRE5


252627285 Terminal Country Code = Issuer Country Code Cash back amount ?‘Domestic cashback allowed’ set in AUC?Set ‘Requested service not allowed for card product’ in TVRYesNoYesNoNoYesNoYes‘International cashback allowed’ set in AUC?29PRE


#### 7.7.3 Processing

Application Version Number Checking

PRE.1
IF
THEN

[IsNotEmpty(TagOf(Application Version Number (Card)))]

ELSE

GOTO PRE.2

GOTO PRE.4

ENDIF

PRE.2
IF
THEN

[Application Version Number (Card) = Application Version Number (Reader)]

ELSE

GOTO PRE.4

GOTO PRE.3

ENDIF

PRE.3
SET 'ICC and terminal have different application versions' in Terminal Verification
Results


Application Effective/Expiration Date Checking

PRE.4
IF
THEN

[IsNotEmpty(TagOf(Application Effective Date))]

ELSE

GOTO PRE.5

GOTO PRE.7

ENDIF

PRE.5
IF
THEN

[Transaction Date is before Application Effective Date]

ELSE

GOTO PRE.6

GOTO PRE.7

ENDIF

PRE.6
SET 'Application not yet effective' in Terminal Verification Results

PRE.7
IF
THEN

[Transaction Date is after Application Expiration Date]

ELSE

GOTO PRE.8

GOTO PRE.9

ENDIF

PRE.8
SET 'Expired application' in Terminal Verification Results


Application Usage Control Checking

PRE.9
IF
THEN

[IsNotEmpty(TagOf(Application Usage Control))]

GOTO PRE.10

ELSE

EXIT Processing Restrictions

ENDIF

PRE.10
IF

[((Terminal Type = '14') OR
   (Terminal Type = '15') OR
   (Terminal Type = '16'))
AND
'Cash' in Additional Terminal Capabilities is set]

THEN

ELSE

GOTO PRE.12

GOTO PRE.11

ENDIF

PRE.11
IF
THEN

['Valid at terminals other than ATMs' in Application Usage Control is set]

ELSE

GOTO PRE.14

GOTO PRE.13

ENDIF

PRE.12
IF
THEN

['Valid at ATMs' in Application Usage Control is set]

ELSE

GOTO PRE.14

GOTO PRE.13

ENDIF

PRE.13
SET 'Requested service not allowed for card product' in Terminal Verification Results


PRE.14
IF
THEN

[IsNotEmpty(TagOf(Issuer Country Code))]

GOTO PRE.15

ELSE

EXIT Processing Restrictions

ENDIF

PRE.15
Check if Transaction Type indicates a cash transaction (cash withdrawal or cash disbursement).
IF
THEN

[Transaction Type = '01' OR Transaction Type = '17']

ELSE

GOTO PRE.16

GOTO PRE.20

ENDIF

PRE.16
IF
THEN

[Terminal Country Code = Issuer Country Code]

ELSE

GOTO PRE.17

GOTO PRE.18

ENDIF

PRE.17
IF
THEN

['Valid for domestic cash transactions' in Application Usage Control is set]

ELSE

GOTO PRE.20

GOTO PRE.19

ENDIF

PRE.18
IF
THEN

['Valid for international cash transactions' in Application Usage Control is set]

ELSE

GOTO PRE.20

GOTO PRE.19

ENDIF


PRE.19
SET 'Requested service not allowed for card product' in Terminal Verification Results

PRE.20
Check if Transaction Type indicates a purchase transaction (purchase or purchase with cashback).
IF
THEN

[Transaction Type = '00' OR Transaction Type = '09']

ELSE

GOTO PRE.21

GOTO PRE.25

ENDIF

PRE.21
IF
THEN

[Terminal Country Code = Issuer Country Code]

ELSE

GOTO PRE.22

GOTO PRE.23

ENDIF

PRE.22
IF

['Valid for domestic goods' in Application Usage Control is set OR
'Valid for domestic services' in Application Usage Control is set]

THEN

ELSE

GOTO PRE.25

GOTO PRE.24

ENDIF

PRE.23
IF

['Valid for international goods' in Application Usage Control is set OR
'Valid for international services' in Application Usage Control is set]

THEN

ELSE

GOTO PRE.25

GOTO PRE.24

ENDIF

PRE.24
SET 'Requested service not allowed for card product' in Terminal Verification Results


PRE.25
IF

[IsPresent(TagOf(Amount, Other (Numeric))) AND
 (Amount, Other (Numeric) ≠ '000000000000')]

THEN

GOTO PRE.26

ELSE

EXIT Processing Restrictions

ENDIF

PRE.26
IF
THEN

[Terminal Country Code = Issuer Country Code]

ELSE

GOTO PRE.27

GOTO PRE.28

ENDIF

PRE.27
IF
THEN

['Domestic cashback allowed' in Application Usage Control is set]

EXIT Processing Restrictions

ELSE

GOTO PRE.29

ENDIF

PRE.28
IF
THEN

['International cashback allowed' in Application Usage Control is set]

EXIT Processing Restrictions

ELSE

GOTO PRE.29

ENDIF

PRE.29
SET 'Requested service not allowed for card product' in Terminal Verification Results


### 7.8  Procedure – Terminal Action Analysis

#### 7.8.1 Local Variables

None

#### 7.8.2 Flow Diagram

Figure 7.8 shows the flow diagram of the Terminal Action Analysis procedure.
Symbols in this diagram are labelled TAA.X.


Figure 7.8—Terminal Action Analysis Flow Diagram


421 Terminal Action AnalysisIAC-Denial present?NoTAC-Denial AND TVR = '0000000000' ?No(TAC-Denial OR IAC-Denial) AND TVR = '0000000000' ?NoYesYesAC Type := AACAC Type := AAC35TAA1Yes4.1Online-only?NoAC Type := ARQC4.2Yes


10876 Offline-only?IAC-Online present?NoTVR = '0000000000' ?NoAC Type := ARQC(TAC-Online OR IAC-Online) AND TVR = '0000000000' ?NoYesNoAC Type := TCAC Type := TCYesYes91112TAA12Yes


161413 IAC-Default present?NoTVR = '0000000000' ?NoAC Type := AAC(TAC-Default OR IAC-Default) AND TVR = '0000000000' ?NoYesAC Type := TCAC Type := TCYesYes151718TAA2


#### 7.8.3 Processing

TAA.1
IF
THEN

[IsNotEmpty(TagOf(Issuer Action Code – Denial))]

ELSE

GOTO TAA.4

GOTO TAA.2

ENDIF

TAA.2
IF

[(Terminal Action Code – Denial AND Terminal Verification Results) =
'0000000000']

THEN

GOTO TAA.4.1

ELSE

GOTO TAA.3

ENDIF

TAA.3
'AC type' in AC Type := AAC

TAA.4
IF

[((Terminal Action Code – Denial OR Issuer Action Code – Denial) AND
Terminal Verification Results) = '0000000000']

THEN

GOTO TAA.4.1

ELSE

GOTO TAA.5

ENDIF

TAA.4.1
IF

[(Terminal Type = '11') OR (Terminal Type = '21') OR (Terminal Type = '14')
OR (Terminal Type = '24') OR (Terminal Type = '34')]

THEN

GOTO TAA.4.2

ELSE

GOTO TAA.6

ENDIF

TAA.4.2
'AC type' in AC Type := ARQC

TAA.5
'AC type' in AC Type := AAC


TAA.6
IF

[(Terminal Type = '23') OR (Terminal Type = '26') OR (Terminal Type = '36')
OR (Terminal Type = '13') OR (Terminal Type = '16')]

THEN

GOTO TAA.13

ELSE

GOTO TAA.7

ENDIF

TAA.7
IF
THEN

[IsNotEmpty(TagOf(Issuer Action Code – Online))]

GOTO TAA.10

ELSE

GOTO TAA.8

ENDIF

TAA.8
IF
THEN

[Terminal Verification Results = '0000000000']

ELSE

GOTO TAA.9

GOTO TAA.11

ENDIF

TAA.9
'AC type' in AC Type := TC

TAA.10
IF

[((Terminal Action Code – Online OR Issuer Action Code – Online) AND
Terminal Verification Results) = '0000000000']

THEN

ELSE

GOTO TAA.12

GOTO TAA.11

ENDIF

TAA.11
'AC type' in AC Type := ARQC

TAA.12
'AC type' in AC Type := TC


TAA.13
IF
THEN

[IsNotEmpty(TagOf(Issuer Action Code – Default))]

ELSE

GOTO TAA.16

GOTO TAA.14

ENDIF

TAA.14
IF
THEN

[Terminal Verification Results = '0000000000']

ELSE

GOTO TAA.15

GOTO TAA.17

ENDIF

TAA.15
'AC type' in AC Type := TC

TAA.16
IF

[((Terminal Action Code – Default OR Issuer Action Code – Default) AND
Terminal Verification Results) = '0000000000']

THEN

ELSE

GOTO TAA.18

GOTO TAA.17

ENDIF

TAA.17
'AC type' in AC Type := AAC

TAA.18
'AC type' in AC Type := TC


## 8 Security Algorithms

### 8.1  Unpredictable Number Generation

Random numbers needed by the Kernel (for example for the Unpredictable Number and Unpredictable Number (Numeric)) should be generated in a hardware Random
Number Generator. Any hardware random number generator must be tested in operation according to [NIST SP 800-22A]. A software random number generator
must be seeded from an unpredictable source of data. A software whitening process may be applied to a hardware Number Generator if required. Regardless of the
method used, there must be no observable correlation from one set of random data to a preceding set of random data and the Terminal must raise a suitable alarm in the
event of a random number generator failure. A software Number Generator may be temporarily used until a hardware Number Generator is reinstated.

All values of random number (for example when used as the 4 byte Unpredictable
Number) must be equally likely to occur, and the value of the random numbers must be unpredictable from the perspective of an attacker (even given knowledge of
previous values). This may be achieved using a Random Number Generator compliant with [ISO 18031:2005] and tested using [NIST SP800-22A].

As generation of random data can be a slow process and transaction performance is important, an implementation may consider generating random data before it is
needed, for example in a frequently refreshed buffer of random data. If random data is generated ahead of its use it must not be possible to observe this externally and
thus to predict all or part of a number that may be used for a specific transaction.

The random number generator must not be susceptible to external perturbation that might reduce its quality, for example EM fields, glitch or other attacks. It must also
not be possible for an attacker to deliberately cause fallback from the hardware RNG to a software one.

### 8.2 OWHF2


OWHF2 is the DES-based variant of the one-way function for computing the digest.
OWHF2 computes an 8-byte output R based on an 8-byte input PD.

Let PL be the length in bytes of DS ID.

Compute two 6-byte values DSPKL and DSPKR as follows:
DSPKL[i] := ((DS ID [i] div 16) x 10 + (DS ID [i] mod 16)) x 2, for i = 1, 2, . . . , 6
DSPKR[i] := ((DS ID [PL - 6 + i] div 16) x 10 + (DS ID [PL - 6 + i] mod 16)) x 2, for i = 1, 2, . . . , 6

Compute an 8 byte value OID as follows:
IF

[IsNotEmpty(TagOf(DS Slot Management Control)) AND
 'Permanent slot type' in DS Slot Management Control is set AND
 'Volatile slot type' in DS ODS Info is set]

THEN

OID := '0000000000000000'

ELSE

OID := DS Requested Operator ID

ENDIF

Generate two DES keys KL and KR as follows:

KL[i] := DSPKL[i], for i = 1, 2, . . . , 6
KL[i] := OID [i - 2], for i = 7, . . . , 8
KR[i] := DSPKR[i], for i = 1, 2, . . . , 6
KR[i] := OID[i], for i = 7, . . . , 8

Compute R as follows:

R := DES(KL)[DES-1(KR)[DES(KL)[OID ⊕ PD]]] ⊕ PD


### 8.3  OWHF2AES

OWHF2AES is the AES-based variant of the one-way function for computing the digest. OWHF2AES computes an 8-byte output R based on an 8-byte input C.

Compute an 8 byte value OID as follows:
IF

[IsNotEmpty(TagOf(DS Slot Management Control)) AND
 'Permanent slot type' in DS Slot Management Control is set AND
 'Volatile slot type' in DS ODS Info is set]

THEN

OID := '0000000000000000'

ELSE

OID := DS Requested Operator ID

ENDIF

Compute R as follows:
Create a 16-byte message M by concatenating the following data:

M := C || OID

Create an 11-byte value Y by padding DS ID to the left with zeroes up to 11 bytes
Create a 16-byte AES key K by concatenating the following data:

K := Y || OID[5..8] || '3F'
Compute a 16-byte value T as follows:
T := AES(K)[M] ⊕ M

Compute R as the 8 leftmost bytes from T


## Annex A  Data Dictionary

This section contains the data dictionary of the Kernel. It lists all the data objects known to the Kernel other than local working variables.

A.1 Data Objects by Name

A.1.1

Account Type

Tag:

Template:

Length:

Format:

Update:

Description:

'5F57'

—


n 2

K/ACT/DET

Indicates the type of account selected on the Terminal, coded as specified in Annex G of [EMV Book 3].

A.1.2

Acquirer Identifier

Tag:

Template:

Length:

Format:

Update:

'9F01'

—


n 6-11

K

Description:

Uniquely identifies the acquirer within each payment system.

A.1.3

Active AFL

Tag:

Template:

Length:

Format:

Update:

Description:

—

—

var. up to 248

b

K

Contains the AFL indicating the (remaining) terminal file records to be read from the Card. The Active AFL is updated
after each successful READ RECORD.


A.1  Data Objects by Name


A.1.4

Active Tag

Tag:

Template:

Length:

Format:

Update:

—

—

var. up to 2

b

K

Description:

Contains the tag requested by the GET DATA command.

A.1.5

AC Type

Tag:

Template:

Length:

Format:

Update:

Description:

—

—


b

K

Contains the AC type to be requested from the Card with the
GENERATE AC command. This is the outcome of Terminal
Action Analysis.

Byte 1

b8-7

AC type

AC Type

00: AAC

01: TC

10: ARQC

11: RFU

b6-1

Each bit RFU


A.1  Data Objects by Name

A.1.6

Additional Terminal Capabilities

Tag:

Template:

Length:

Format:

Update:

Description:

Byte 1

Byte 2

Byte 3

'9F40'

—


b

K

Indicates the data input and output capabilities of the Terminal and Reader.

The Additional Terminal Capabilities is coded according to
Annex A.3 of [EMV Book 4].

Additional Terminal Capabilities

b8

b7

b6

b5

b4

b3

b2

b1

b8

Cash

Goods

Services

Cashback

Inquiry

Transfer

Payment

Administrative

Cash Deposit

b7-1

Each bit RFU

b8

b7

b6

b5

Numeric keys

Alphabetical and special characters keys

Command keys

Function keys

b4-1

Each bit RFU


A.1  Data Objects by Name


Additional Terminal Capabilities

Byte 4

b8

b7

b6

b5

Print, attendant

Print, cardholder

Display, attendant

Display, cardholder

b4-3

Each bit RFU

Byte 5

b2

b1

b8

b7

b6

b5

b4

b3

b2

b1

Code table 10

Code table 9

Code table 8

Code table 7

Code table 6

Code table 5

Code table 4

Code table 3

Code table 2

Code table 1

A.1.7

Amount, Authorized (Numeric)

Tag:

Template:

Length:

Format:

Update:

'9F02'

—


n 12

K/ACT/DET

Description:

Authorized amount of the transaction (excluding adjustments).

This amount is expressed with implicit decimal point corresponding to the minor unit of currency as defined by
[ISO 4217] (for example the six bytes '00 00 00 00 01 23'
represent USD 1.23 when the currency code is '840').

If the initial transaction amount needs to be replaced with a revised transaction amount, the Terminal must provide it
before the chokepoint.


A.1  Data Objects by Name

A.1.8

Amount, Other (Numeric)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F03'

—


n 12

K/ACT/DET

Secondary amount associated with the transaction representing a cash back amount.

This amount is expressed with implicit decimal point corresponding to the minor unit of currency as defined by
[ISO 4217] (for example the 6 bytes '00 00 00 00 01 23'
represent GBP 1.23 when the currency code is '826').

A.1.9

Application Capabilities Information

Tag:

Template:

Length:

Format:

Update:

'9F5D'

'BF0C'


b

K/RA

Description:

Lists a number of card features beyond regular payment.

Application Capabilities Information

Byte 1

b8-5

ACI Version number

0000: VERSION 0

Other values: RFU

b4-1

Data Storage Version Number

0000: DATA STORAGE NOT SUPPORTED

0001: VERSION 1

0010: VERSION 2

Other values: RFU


A.1  Data Objects by Name


Application Capabilities Information

Byte 2

b8-4

Each bit RFU

b3

b2

b1

Support for field off detection

Support for balance reading

CDA Indicator

0: CDA SUPPORTED AS IN EMV

1: CDA SUPPORTED OVER TC, ARQC AND AAC

Byte 3

b8-1

SDS Scheme Indicator

00000000: Undefined SDS configuration

00000001: All 10 tags 32 bytes

00000010: All 10 tags 48 bytes

00000011: All 10 tags 64 bytes

00000100: All 10 tags 96 bytes

00000101: All 10 tags 128 bytes

00000110: All 10 tags 160 bytes

00000111: All 10 tags 192 bytes

00001000: All SDS tags 32 bytes except '9F78' which is
64 bytes

Other values: RFU

A.1.10  Application Cryptogram

Tag:

Template:

Length:

Format:

Update:

Description:

'9F26'

'77'


b

K/RA

Cryptogram returned by the Card in response to the
GENERATE AC or RECOVER AC command.


A.1  Data Objects by Name

A.1.11  Application Currency Code

Tag:

Template:

Length:

Format:

Update:

Description:

'9F42'

'70' or '77'


n 3

K/RA

Indicates the currency in which the account is managed in accordance with [ISO 4217].

A.1.12  Application Currency Exponent

Tag:

Template:

Length:

Format:

Update:

Description:

'9F44'

'70' or '77'


n 1

K/RA

Indicates the implied position of the decimal point from the right of the amount represented in accordance with [ISO 4217].

A.1.13  Application Effective Date

Tag:

Template:

Length:

Format:

Update:

Description:

'5F25'

'70' or '77'


n 6 (YYMMDD)

K/RA

Date from which the application may be used.  The date is expressed in the YYMMDD format.

A.1.14  Application Expiration Date

Tag:

Template:

Length:

Format:

Update:

Description:

'5F24'

'70' or '77'


n 6 (YYMMDD)

K/RA

Date after which application expires. The date is expressed in the YYMMDD format.


A.1  Data Objects by Name


A.1.15  Application File Locator

Tag:

Template:

Length:

Format:

Update:

Description:

'94'

'77'

var. multiple of 4 between 4 and 248

b

K/RA

Indicates the location (SFI range of records) of the Application
Elementary Files associated with a particular AID, and read by the Kernel during a transaction.

The Application File Locator is a list of entries of 4 bytes each.
Each entry codes an SFI and a range of records as follows:

  The five most significant bits of the first byte indicate the

SFI.

  The second byte indicates the first (or only) record number

to be read for that SFI.

  The third byte indicates the last record number to be read

for that SFI. When the third byte is greater than the second byte, all the records ranging from the record number in the
second byte to and including the record number in the third byte must be read for that SFI. When the third byte is equal
to the second byte, only the record number coded in the second byte must be read for that SFI.

  The fourth byte indicates the number of records involved in

offline data authentication starting with the record number coded in the second byte. The fourth byte may range from
zero to the value of the third byte less the value of the second byte plus 1.


A.1  Data Objects by Name

A.1.16  Application Interchange Profile

Tag:

Template:

Length:

Format:

Update:

Description:

'82'

'77'


b

K/RA

Indicates the capabilities of the Card to support specific functions in the application.

The Application Interchange Profile is returned in the response message of the GET PROCESSING OPTIONS command. It is
coded as specified in Annex C.1 of [EMV Book 3].  Bits that have been reserved for use by contactless specifications are
defined as shown.

Byte 1

Byte 2

b8

b7

b6

b5

b4

b3

b2

b1

b8

Application Interchange Profile

RFU

SDA Supported

DDA supported

Cardholder verification is supported

Terminal risk management is to be performed

Issuer Authentication is supported

On device cardholder verification is supported

CDA supported

EMV mode is supported

b7-2

Each bit RFU

b1

Relay resistance protocol is supported

A.1.17  Application Label

Tag:

Template:

Length:

Format:

Update:

Description:

'50'

'A5'

var. up to 16

ans

K/RA

Name associated with the AID, in accordance with
[ISO/IEC 7816-5].


A.1  Data Objects by Name


A.1.18  Application Preferred Name

Tag:

Template:

Length:

Format:

Update:

'9F12'

'A5'

var. up to 16

ans

K/RA

Description:

Preferred name associated with the AID.

A.1.19  Application PAN

Tag:

Template:

Length:

Format:

Update:

'5A'

'70' or '77'

var. up to 10

cn var. up to 19

K/RA

Description:

Valid cardholder account number.

A.1.20  Application PAN Sequence Number

Tag:

Template:

Length:

Format:

Update:

Description:

'5F34'

'70' or '77'


n 2

K/RA

Identifies and differentiates cards with the same Application
PAN.

A.1.21  Application Priority Indicator

Tag:

Template:

Length:

Format:

Update:

Description:

'87'

'A5'


b

K/RA

Indicates the priority of a given application or group of applications in a directory.


A.1  Data Objects by Name

A.1.22  Application Transaction Counter

Tag:

Template:

Length:

Format:

Update:

Description:

'9F36'

'77'


b

K/RA

Counter maintained by the application in the Card
(incrementing the Application Transaction Counter is managed by the Card).

A.1.23  Application Usage Control

Tag:

Template:

Length:

Format:

Update:

Description:

Byte 1

Byte 2

'9F07'

'70' or '77'


b

K/RA

Indicates the issuer's specified restrictions on the geographic use and services allowed for the application.

The Application Usage Control is coded as specified in
Annex C.2 of [EMV Book 3].

Application Usage Control

Valid for domestic cash transactions

Valid for international cash transactions

Valid for domestic goods

Valid for international goods

Valid for domestic services

Valid for international services

Valid at ATMs

Valid at terminals other than ATMs

Domestic cashback allowed

International cashback allowed

b8

b7

b6

b5

b4

b3

b2

b1

b8

b7

b6-1

Each bit RFU


A.1  Data Objects by Name


A.1.24  Application Version Number (Card)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F08'

'70' or '77'


b

K/RA

Version number assigned by the payment system for the application in the Card.

A.1.25  Application Version Number (Reader)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F09'

—


b

K

Version number assigned by the payment system for the
Kernel application.

A.1.26  Balance Read Before Gen AC

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8104'

—


n 12

K/ACT/DET

The presence of Balance Read Before Gen AC in the TLV
Database is an indication to the Kernel to read the offline balance from the Card before the GENERATE AC command.

The Kernel stores the offline balance read from the Card in
Balance Read Before Gen AC.


A.1  Data Objects by Name

A.1.27  Balance Read After Gen AC

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8105'

—


n 12

K/ACT/DET

The presence of Balance Read After Gen AC in the TLV
Database is an indication to the Kernel to read the offline balance from the Card after the GENERATE AC command.

The Kernel stores the offline balance read from the Card in
Balance Read After Gen AC.

A.1.28  CA Public Key Index (Card)

Tag:

'8F'

Template:

'70' or '77'

Length:

Format:

Update:


b

K/RA

Description:

Identifies the CA public key in conjunction with the RID.

A.1.29  Card Data Input Capability

Tag:

Template:

Length:

Format:

Update:

Description:

Byte 1

'DF8117'

—


b

K

Indicates the card data input capability of the Terminal and
Reader. The Card Data Input Capability is coded according to
Annex A.2 of [EMV Book 4].

Card Data Input Capability

b8

b7

b6

Manual key entry

Magnetic stripe

IC with contacts

b5-1

Each bit RFU


A.1  Data Objects by Name


A.1.30  CDOL1

Tag:

'8C'

Template:

'70' or '77'

Length:

Format:

Update:

Description:

var. up to 250

b

K/RA

A data object in the Card that provides the Kernel with a list of data objects that must be passed to the Card in the data field
of the GENERATE AC command.

A.1.31  CDOL1 Related Data

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8107'

—

var.

b

K

Command data field of the GENERATE AC command, coded according to CDOL1.

A.1.32  Cryptogram Information Data

Tag:

Template:

Length:

Format:

Update:

Description:

'9F27'

'77'


b

K/RA

Indicates the type of cryptogram and the actions to be performed by the Kernel. The Cryptogram Information Data is
coded according to Table 14 of [EMV Book 3].


A.1  Data Objects by Name

A.1.33  CVC3 (Track1)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F60'

'77'


b

K/RA

The CVC3 (Track1) is a 2-byte cryptogram returned by the
Card in the response to the COMPUTE CRYPTOGRAPHIC
CHECKSUM command.

A.1.34  CVC3 (Track2)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F61'

'77'


b

K/RA

The CVC3 (Track2) is a 2-byte cryptogram returned by the
Card in the response to the COMPUTE CRYPTOGRAPHIC
CHECKSUM command.

A.1.35  CVM Capability – CVM Required

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8118'

—


b

K

Indicates the CVM capability of the Terminal and Reader when the transaction amount is greater than the Reader CVM
Required Limit.

The CVM Capability – CVM Required is coded according to
Annex A.2 of [EMV Book 4].


A.1  Data Objects by Name


Byte 1

CVM Capability – CVM Required

Plaintext PIN for ICC verification

Enciphered PIN for online verification

Signature (paper)

Enciphered PIN for offline verification

No CVM required

b8

b7

b6

b5

b4

b3-1

Each bit RFU

A.1.36  CVM Capability – No CVM Required

Tag:

Template:

Length:

Format:

Update:

Description:

Byte 1

'DF8119'

—


b

K

Indicates the CVM capability of the Terminal and Reader when the transaction amount is less than or equal to the Reader
CVM Required Limit.

The CVM Capability – No CVM Required is coded according to
Annex A.2 of [EMV Book 4].

CVM Capability – No CVM Required

Plaintext PIN for ICC verification

Enciphered PIN for online verification

Signature (paper)

Enciphered PIN for offline verification

No CVM required

b8

b7

b6

b5

b4

b3-1

Each bit RFU


A.1  Data Objects by Name

A.1.37  CVM List

Tag:

'8E'

Template:

'70' or '77'

Length:

Format:

Update:

Description:

var. 10 to 250

b

K/RA

Identifies the methods of verification of the cardholder supported by the application.

The CVM List is coded as specified in section 10.5 of
[EMV Book 3].

A.1.38  CVM Results

Tag:

Template:

Length:

Format:

Update:

'9F34'

—


b

K

Description:

Indicates the results of the last CVM performed.

The CVM Results are coded as specified in Annex A.4 of [EMV
Book 4].

CVM Results

Byte 1

Byte 2

Byte 3

b8-1

b8-1

b8-1

CVM Performed

CVM Condition

CVM Result

A.1.39  Data Needed

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8106'

—

var.

b

K

List of tags included in the DEK Signal to request information from the Terminal.


A.1  Data Objects by Name


A.1.40  Data Record

Tag:

Template:

Length:

Format:

Update:

Description:

'FF8105'

—

var.

b

K

The Data Record is a list of TLV encoded data objects returned with the Outcome Parameter Set on the completion of
transaction processing.

A.1.41  Data To Send

Tag:

Template:

Length:

Format:

Update:

Description:

'FF8104'

—

var.

b

K

List of data objects that contains the accumulated data sent by the Kernel to the Terminal in a DEK Signal. These data may
correspond to Terminal reading requests, obtained from the
Card by means of GET DATA or READ RECORD commands, or may correspond to data that the Kernel posts to the
Terminal as part of its own processing.

A.1.42  DD Card (Track1)

Tag:

'DF812A'

Template:

—

Length:

Format:

Update:

Description:

var. up to 56

ans

K

If Track 1 Data is present, then DD Card (Track1) contains a copy of the discretionary data field of Track 1 Data as returned
by the Card in the file read using the READ RECORD command during a mag-stripe mode transaction (i.e. without
Unpredictable Number (Numeric), Application Transaction
Counter, CVC3 (Track1) and nUN included).


A.1  Data Objects by Name

A.1.43  DD Card (Track2)

Tag:

'DF812B'

Template:

—

Length:

Format:

Update:

Description:

var. up to 11 bytes

cn

K

DD Card (Track2) contains a copy of the discretionary data field of Track 2 Data as returned by the Card in the file read
using the READ RECORD command during a mag-stripe mode transaction (i.e. without Unpredictable Number
(Numeric), Application Transaction Counter, CVC3 (Track2) and nUN included).

A.1.44  Default UDOL

Tag:

Template:

Length:

Format:

Update:

Description:

'DF811A'

—


b

K

The Default UDOL is the UDOL to be used for constructing the value field of the COMPUTE CRYPTOGRAPHIC CHECKSUM
command if the UDOL in the Card is not present. The Default
UDOL must contain as its only entry the tag and length of the
Unpredictable Number (Numeric) and has the value: '9F6A04'.

A.1.45  Device Estimated Transmission Time For Relay

Resistance R-APDU

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8305'

—


b

K/RA

Indicates the time the Card expects to need for transmitting the
EXCHANGE RELAY RESISTANCE DATA R-APDU.  The
Device Estimated Transmission Time For Relay Resistance R-
APDU is expressed in units of hundreds of microseconds.


A.1  Data Objects by Name


A.1.46  Device Relay Resistance Entropy

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8302'

—


b

K/RA

Random number returned by the Card in the response to the
EXCHANGE RELAY RESISTANCE DATA command.

A.1.47  DF Name

Tag:

Template:

Length:

Format:

Update:

'84'

'6F'

5-16

b

K/RA

Description:

Identifies the name of the DF, as described in [ISO 7816-4].

A.1.48  Discretionary Data

Tag:

Template:

Length:

Format:

Update:

Description:

'FF8106'

—

var.

b

K

The Discretionary Data is a list of Kernel-specific data objects sent to the Terminal as a separate field in the OUT Signal.

A.1.49  DRDOL

Tag:

Template:

Length:

Format:

Update:

Description:

'9F51'

'70' or '77'

var. up to 250

b

K/RA

A data object in the Card that provides the Kernel with a list of data objects that must be passed to the Card in the data field
of the RECOVER AC command.


A.1  Data Objects by Name

A.1.50  DRDOL Related Data

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8113'

—

var.

b

K

Command data field of the RECOVER AC command, coded according to DRDOL.

A.1.51  DS AC Type

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8108'

—


b

K/ACT/DET

Contains the AC type indicated by the Terminal for which IDS data must be stored in the Card.

Byte 1

b8-7

AC type

DS AC Type

00: AAC

01: TC

10: ARQC

11: RFU

b6-1

Each bit RFU


A.1  Data Objects by Name


A.1.52  DS Digest H

Tag:

Template:

Length:

Format:

Update:

Description:

'DF61'

—


b

K

Contains the result of OWHF2(DS Input (Term)) or
OWHF2AES(DS Input (Term)), if DS Input (Term) is provided by the Terminal.

This data object is to be supplied to the Card with the
GENERATE AC command, as per DSDOL formatting.

A.1.53  DSDOL

Tag:

Template:

Length:

Format:

Update:

Description:

'9F5B'

'70' or '77'

var. up to 250

b

K/RA

A data object in the Card that provides the Kernel with a list of data objects that must be passed to the Card in the data field
of the GENERATE AC command after the CDOL1 Related
Data.

An example of value for DSDOL is
'DF6008DF6108DF6201DF63A0', representing TLDS Input
(Card) || TLDS Digest H || TLDS ODS Info || TLDS ODS Term.

The Kernel must not presume that this is a given though, as the sequence and presence of data objects can vary.

The presence of TL DS ODS Info is mandated and the processing of the last TL entry in DSDOL is different from
normal TL processing as described in section 4.1.4.


A.1  Data Objects by Name


A.1.54  DS ID

Tag:

Template:

Length:

Format:

Update:

'9F5E'

'BF0C'

var. 8 to 11

n, 16 to 22

K/RA

Description:

Data Storage Identifier constructed as follows:

Application PAN (without any 'F' padding) || Application PAN
Sequence Number

If necessary, it is padded to the left with one hexadecimal zero to ensure whole bytes.

If necessary, it is padded to the left with hexadecimal zeroes to ensure a minimum length of 8 bytes.

A.1.55  DS Input (Card)

Tag:

Template:

Length:

Format:

Update:

Description:

'DF60'

—


b

K/ACT/DET

Contains Terminal provided data if permanent data storage in the Card was applicable (DS Slot Management Control[8]=1b),
remains applicable, or becomes applicable (DS ODS
Info[8]=1b). Otherwise this data item is a filler to be supplied by the Kernel. The data is forwarded to the Card with the
GENERATE AC command, as per DSDOL formatting.


A.1  Data Objects by Name


A.1.56  DS Input (Term)

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8109'

—


b

K/ACT/DET

Contains Terminal provided data if permanent data storage in the Card was applicable (DS Slot Management Control[8]=1b),
remains applicable or becomes applicable (DS ODS
Info[8]=1b). DS Input (Term) is used by the Kernel as input to calculate DS Digest H.

A.1.57  DS ODS Card

Tag:

Template:

Length:

Format:

Update:

Description:

'9F54'

'77'

var. up to 160

b

K/RA

Contains the Card stored operator proprietary data obtained in the response to the GET PROCESSING OPTIONS command.


A.1  Data Objects by Name

A.1.58  DS ODS Info

Tag:

Template:

Length:

Format:

Update:

Description:

Byte 1

b8

b7

b6

b5

b4

'DF62'

—


b

K/ACT/DET

Contains Terminal provided data to be forwarded to the Card with the GENERATE AC command, as per DSDOL formatting.

DS ODS Info

Permanent slot type

Volatile slot type

Low volatility

RFU

Decline payment transaction in case of data storage error

b3-1

Each bit RFU

A.1.59  DS ODS Info For Reader

Tag:

Template:

Length:

Format:

Update:

Description:

'DF810A'

—


b

K/ACT/DET

Contains instructions from the Terminal on how to proceed with the transaction if:

  The AC requested by the Terminal does not match the AC

proposed by the Kernel

  The update of the slot data has failed


A.1  Data Objects by Name


DS ODS Info For Reader

Byte 1

b8

b7

b6

Usable for TC

Usable for ARQC

Usable for AAC

b5-4

Each bit RFU

b3

b2

b1

Stop if no DS ODS Term

Stop if write failed

RFU

A.1.60  DS ODS Term

Tag:

Template:

Length:

Format:

Update:

Description:

'DF63'

—

var. up to 160

b

K/ACT/DET

Contains Terminal provided data to be forwarded to the Card with the GENERATE AC command, as per DSDOL formatting.

A.1.61  DS Requested Operator ID

Tag:

Template:

Length:

Format:

Update:

Description:

'9F5C'

—


b

K/ACT/DET

Contains the Terminal determined operator identifier for data storage. It is sent to the Card in the GET PROCESSING
OPTIONS command.


A.1  Data Objects by Name

A.1.62  DS Slot Availability

Tag:

Template:

Length:

Format:

Update:

Description:

Byte 1

'9F5F'

'77'


b

K/RA

Contains the Card indication, obtained in the response to the
GET PROCESSING OPTIONS command, about the slot type(s) available for data storage.

b8

b7

b6-1

DS Slot Availability

Permanent slot type

Volatile slot type

Each bit RFU

A.1.63  DS Slot Management Control

Tag:

Template:

Length:

Format:

Update:

Description:

Byte 1

'9F6F'

'77'


b

K/RA

Contains the Card indication, obtained in the response to the
GET PROCESSING OPTIONS command, about the status of the slot containing data associated to the DS Requested
Operator ID.

DS Slot Management Control

b8

b7

b6

b5

b4-2

b1

Permanent slot type

Volatile slot type

Low volatility

Locked slot

Each bit RFU

Deactivated slot


A.1  Data Objects by Name


A.1.64  DS Summary 1

Tag:

Template:

Length:

Format:

Update:

Description:

'9F7D'

'77'

8 or 16

b

K/RA

Contains the Card indication, obtained in the response to the
GET PROCESSING OPTIONS command, about either the stored summary associated with DS ODS Card if present, or
about a default zero-filled summary if DS ODS Card is not present and DS Unpredictable Number is present.

A.1.65  DS Summary 2

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8101'

—

8 or 16

b

K/RA

This data allows the Kernel to check the consistency between
DS Summary 1 and DS Summary 2, and so to ensure that DS
ODS Card is provided by a genuine Card.

It is located in the ICC Dynamic Data recovered from the
Signed Dynamic Application Data.

A.1.66  DS Summary 3

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8102'

—

8 or 16

b

K/RA

This data allows the Kernel to check whether the Card has seen the same transaction data as were sent by the
Terminal/Kernel.

It is located in the ICC Dynamic Data recovered from the
Signed Dynamic Application Data.


A.1  Data Objects by Name

A.1.67  DS Summary Status

Tag:

Template:

Length:

Format:

Update:

'DF810B'

—


b

K

Description:

Information reported by the Kernel to the Terminal about:

  The consistency between DS Summary 1 and

DS Summary 2 (successful read)

  The difference between DS Summary 2 and

DS Summary 3 (successful write)

This data object is part of the Discretionary Data.

DS Summary Status

Byte 1

b8

b7

Successful Read

Successful Write

b6-1

Each bit RFU

A.1.68  DS Unpredictable Number

Tag:

Template:

Length:

Format:

Update:

Description:

'9F7F'

'77'


b

K/RA

Contains the Card challenge (random), obtained in the response to the GET PROCESSING OPTIONS command, to
be used by the Terminal in the summary calculation when providing DS ODS Term.


A.1  Data Objects by Name


A.1.69  DSVN Term

Tag:

Template:

Length:

Format:

Update:

Description:

'DF810D'

—

var.

b

K

Integrated data storage support by the Kernel depends on the presence of this data object. If it is absent, or is present with a
length of zero, integrated data storage is not supported.

Its value is '02' for this version of data storage functionality.

This variable length data item has an initial byte that defines the maximum version number supported by the Terminal and a
variable number of subsequent bytes that define how the
Terminal supports earlier versions of the specification. As this is the first version, no legacy support is described and no
additional bytes are present.

A.1.70  Error Indication

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8115'

—


b

K

Contains information regarding the nature of the error that has been encountered during the transaction processing.

This data object is part of the Discretionary Data.

Data Field

Length

Format

L1

L2

L3

SW12

Msg On Error


b (see below)

b (see below)

b (see below)

b

b (see Message Identifier as defined in
A.1.194)


A.1  Data Objects by Name

Byte 1

b8-1

L1

L1

00000000: OK

00000001: TIME OUT ERROR

00000010: TRANSMISSION ERROR

00000011: PROTOCOL ERROR

Other values: RFU

Byte 1

b8-1

L2

L2

00000000: OK

00000001: CARD DATA MISSING

00000010: CAM FAILED

00000011: STATUS BYTES

00000100: PARSING ERROR

00000101: MAX LIMIT EXCEEDED

00000110: CARD DATA ERROR

00000111: MAGSTRIPE NOT SUPPORTED

00001000: NO PPSE

00001001: PPSE FAULT

00001010: EMPTY CANDIDATE LIST

00001011: IDS READ ERROR

00001100: IDS WRITE ERROR

00001101: IDS DATA ERROR

00001110: IDS NO MATCHING AC

00001111: TERMINAL DATA ERROR

Other values: RFU


A.1  Data Objects by Name


Byte 1

b8-1

L3

L3

00000000: OK

00000001: TIME OUT

00000010: STOP

00000011: AMOUNT NOT PRESENT

Other values: RFU

A.1.71

Failed MS Cntr

Tag:

Template:

Length:

Format:

Update:

Description:

—

—


b

K

Counts the number of failed consecutive mag-stripe mode transactions. The Failed MS Cntr is stored in the scratch pad
provided to the Kernel at instantiation.

A.1.72

File Control Information Issuer Discretionary Data

Tag:

Template:

Length:

Format:

Update:

Description:

'BF0C'

'A5'

var. up to 220

b

K/RA

Issuer discretionary part of the File Control Information
Proprietary Template.


A.1  Data Objects by Name

A.1.73

File Control Information Proprietary Template

Tag:

Template:

Length:

Format:

Update:

Description:

'A5'

'6F'

var. up to 240

b

K/RA

Identifies the data object proprietary to this specification in the
File Control Information Template, in accordance with
[ISO 7816-4].

A.1.74

File Control Information Template

Tag:

Template:

Length:

Format:

Update:

Description:

'6F'

—

var. up to 250

b

K/RA

Identifies the File Control Information Template, in accordance with [ISO 7816-4].

A.1.75  Hold Time Value

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8130'

—


b

K

Indicates the time that the field is to be turned off after the transaction is completed if requested to do so by the
cardholder device. The Hold Time Value is in units of 100ms.


A.1  Data Objects by Name


A.1.76

ICC Dynamic Number

Tag:

Template:

Length:

Format:

Update:

Description:

'9F4C'

—

var. 2 to 8

b

K/RA

Time-variant number generated by the Card, to be captured by the Kernel.

A.1.77

ICC Public Key Certificate

Tag:

Template:

Length:

Format:

Update:

'9F46'

'70' or '77'

NI (var. up to 248)

b

K/RA

Description:

ICC public key certified by the issuer.

A.1.78

ICC Public Key Exponent

Tag:

Template:

Length:

Format:

Update:

Description:

'9F47'

'70' or '77'

1 or 3

b

K/RA

Exponent used for the verification of the Signed Dynamic
Application Data.

A.1.79

ICC Public Key Remainder

Tag:

Template:

Length:

Format:

Update:

'9F48'

'70' or '77'

var.

b

K/RA

Description:

Remaining digits of the modulus of the ICC public key.


A.1  Data Objects by Name

A.1.80

IDS Status

Tag:

Template:

Length:

Format:

Update:

'DF8128'

—


b

K

Description:

Indicates if the transaction performs an IDS read and/or write.

IDS Status

Byte 1

b8

b7

Read

Write

b6-1

Each bit RFU

A.1.81

Interface Device Serial Number

Tag:

Template:

Length:

Format:

Update:

Description:

'9F1E'

—


an

K

Unique and permanent serial number assigned to the IFD by the manufacturer.

A.1.82

Issuer Action Code – Default

Tag:

Template:

Length:

Format:

Update:

Description:

'9F0D'

'70' or '77'


b

K/RA

Specifies the issuer's conditions that cause a transaction to be rejected on an offline only Terminal.


A.1  Data Objects by Name


A.1.83

Issuer Action Code – Denial

Tag:

Template:

Length:

Format:

Update:

Description:

'9F0E'

'70' or '77'


b

K/RA

Specifies the issuer's conditions that cause the denial of a transaction without any attempt to go online.

A.1.84

Issuer Action Code – Online

Tag:

Template:

Length:

Format:

Update:

Description:

'9F0F'

'70' or '77'


b

K/RA

Specifies the issuer's conditions that cause a transaction to be transmitted online on an online capable Terminal.

A.1.85

Issuer Application Data

Tag:

Template:

Length:

Format:

Update:

Description:

'9F10'

'77'

var. up to 32

b

K/RA

Contains proprietary application data for transmission to the issuer in an online transaction.


A.1  Data Objects by Name

A.1.86

Issuer Code Table Index

Tag:

Template:

Length:

Format:

Update:

Description:

'9F11'

'A5'


n 2

K/RA

Indicates the code table, in accordance with [ISO/IEC 8859],
for displaying the Application Preferred Name.

The Issuer Code Table Index is coded as specified in
Annex C.4 of [EMV Book 3].

A.1.87

Issuer Country Code

Tag:

Template:

Length:

Format:

Update:

Description:

'5F28'

'70' or '77'


n 3

K/RA

Indicates the country of the issuer, in accordance with
[ISO 3166-1].

A.1.88

Issuer Public Key Certificate

Tag:

'90'

Template:

'70' or '77'

Length:

Format:

Update:

NCA (var. up to 248)

b

K/RA

Description:

Issuer public key certified by a certification authority.


A.1  Data Objects by Name


A.1.89

Issuer Public Key Exponent

Tag:

Template:

Length:

Format:

Update:

Description:

'9F32'

'70' or '77'

1 or 3

b

K/RA

Exponent used for the recovery and verification of the ICC
Public Key Certificate.

A.1.90

Issuer Public Key Remainder

Tag:

Template:

Length:

Format:

Update:

'92'

'70' or '77'

NI - NCA + 36

b

K/RA

Description:

Remaining digits of the modulus of the Issuer public key.

A.1.91  Kernel Configuration

Tag:

Template:

Length:

Format:

Update:

'DF811B'

—


b

K

Description:

Indicates the Kernel configuration options.

Byte 1

b8

Mag-stripe mode contactless transactions not supported

Kernel Configuration

b7

b6

b5

EMV mode contactless transactions not supported

On device cardholder verification supported

Relay resistance protocol supported

b4-1

Each bit RFU


A.1.92  Kernel ID

A.1  Data Objects by Name

Tag:

Template:

Length:

Format:

Update:

Description:

'DF810C'

—


b

K

Contains a value that uniquely identifies each Kernel. There is one occurrence of this data object for each Kernel in the
Reader.

A.1.93

Language Preference

Tag:

Template:

Length:

Format:

Update:

Description:

'5F2D'

'A5'

2-8

an

K/RA

1-4 languages stored in order of preference, each represented by two alphabetical characters, in accordance with [ISO 639-
1].

A.1.94

Log Entry

Tag:

Template:

Length:

Format:

Update:

Description:

'9F4D'

'BF0C'


b

K/RA

Provides the SFI of the Transaction Log file and its number of records.


A.1  Data Objects by Name


A.1.95  Mag-stripe Application Version Number (Reader)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F6D'

—


b

K

Version number assigned by the payment system for the specific mag-stripe mode functionality of the Kernel.

A.1.96  Mag-stripe CVM Capability – CVM Required

Tag:

Template:

Length:

Format:

Update:

Description:

'DF811E'

—


b

K

Indicates the CVM capability of the Terminal/Reader in the case of a mag-stripe mode transaction when the Amount,
Authorized (Numeric) is greater than the Reader CVM
Required Limit.

Mag-stripe CVM Capability – CVM Required

Byte 1

b8-5

CVM

0000: NO CVM

0001: OBTAIN SIGNATURE

0010: ONLINE PIN

1111: N/A

Other values: RFU

b4-1

Each bit RFU


A.1  Data Objects by Name

A.1.97  Mag-stripe CVM Capability – No CVM Required

Tag:

Template:

Length:

Format:

Update:

Description:

'DF812C'

—


b

K

Indicates the CVM capability of the Terminal/Reader in the case of a mag-stripe mode transaction when the Amount,
Authorized (Numeric) is less than or equal to the Reader CVM
Required Limit.

Mag-stripe CVM Capability – No CVM Required

Byte 1

b8-5

CVM

0000: NO CVM

0001: OBTAIN SIGNATURE

0010: ONLINE PIN

1111: N/A

Other values: RFU

b4-1

Each bit RFU

A.1.98  Maximum Relay Resistance Grace Period

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8133'

—


b

K

The Minimum Relay Resistance Grace Period and Maximum
Rela Resistance Grace Period represent how far outside the window defined by the Card that the measured time may be
and yet still be considered acceptable.  The Maximum Relay
Resistance Grace Period is expressed in units of hundreds of microseconds.


A.1  Data Objects by Name


A.1.99  Max Time For Processing Relay Resistance APDU

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8304'

—


b

K/RA

Indicates the maximum estimated time the Card requires for processing the EXCHANGE RELAY RESISTANCE DATA
command.  The Max Time For Processing Relay Resistance
APDU is expressed in units of hundreds of microseconds.

A.1.100  Max Lifetime of Torn Transaction Log Record

Tag:

Template:

Length:

Format:

Update:

Description:

'DF811C'

—


b

K

Maximum time, in seconds, that a record can remain in the
Torn Transaction Log.

A.1.101  Max Number of Torn Transaction Log Records

Tag:

Template:

Length:

Format:

Update:

Description:

'DF811D'

—


b

K

Indicates the maximum number of records that can be stored in the Torn Transaction Log.


A.1  Data Objects by Name

A.1.102  Measured Relay Resistance Processing Time

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8306'

—


b

K

Contains the time measured by the Kernel for processing the
EXCHANGE RELAY RESISTANCE DATA command.  The
Measured Relay Resistance Processing Time is expressed in units of hundreds of microseconds.

A.1.103  Merchant Category Code

Tag:

Template:

Length:

Format:

Update:

Description:

'9F15'

—


n 4

K

Classifies the type of business being done by the merchant, represented in accordance with [ISO 8583:1993] for Card
Acceptor Business Code.

A.1.104  Merchant Custom Data

Tag:

Template:

Length:

Format:

Update:

'9F7C'

—


b

K/ACT/DET

Description:

Proprietary merchant data that may be requested by the Card.


A.1  Data Objects by Name


A.1.105  Merchant Identifier

Tag:

Template:

Length:

Format:

Update:

Description:

'9F16'

—


ans 15

K

When concatenated with the Acquirer Identifier, uniquely identifies a given merchant.

A.1.106  Merchant Name and Location

Tag:

Template:

Length:

Format:

Update:

'9F4E'

—

var.

ans

K

Description:

Indicates the name and location of the merchant.

A.1.107  Message Hold Time

Tag:

Template:

Length:

Format:

Update:

Description:

'DF812D'

—


n 6

K

Indicates the default delay for the processing of the next MSG
Signal. The Message Hold Time is an integer in units of
100ms.


A.1  Data Objects by Name

A.1.108  Minimum Relay Resistance Grace Period

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8132'

—


b

K

The Minimum Relay Resistance Grace Period and Maximum
Relay Resistance Grace Period represent how far outside the window defined by the Card that the measured time may be
and yet still be considered acceptable.  The Minimum Relay
Resistance Grace Period is expressed in units of hundreds of microseconds.

A.1.109  Min Time For Processing Relay Resistance APDU

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8303'

—


b

K/RA

Indicates the mimimum estimated time the Card requires for processing the EXCHANGE RELAY RESISTANCE DATA
command.  The Min Time For Processing Relay Resistance
APDU is expressed in units of hundreds of microseconds.

A.1.110  Mobile Support Indicator

Tag:

Template:

Length:

Format:

Update:

Description:

'9F7E'

—


b

K

The Mobile Support Indicator informs the Card that the Kernel supports extensions for mobile and requires on device
cardholder verification.


A.1  Data Objects by Name


Mobile Support Indicator

Byte 1

b8-3

Each bit RFU

b2

b1

OD-CVM Required

Mobile supported

A.1.111  NATC(Track1)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F64'

'70'


b

K/RA

The value of NATC(Track1) represents the number of digits of the Application Transaction Counter to be included in the
discretionary data field of Track 1 Data.

A.1.112  NATC(Track2)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F67'

'70'


b

K/RA

The value of NATC(Track2) represents the number of digits of the Application Transaction Counter to be included in the
discretionary data field of Track 2 Data.


A.1  Data Objects by Name

A.1.113  Next Cmd

Tag:

Template:

Length:

Format:

Update:

Description:

—

—


b

K

An internal working variable used to indicate the C-APDU that is currently being processed by the Card.

Byte 1

b8-7

Next Cmd

Next Cmd

00: READ RECORD

01: GET DATA

10: NONE

11: RFU

b6-1

Each bit RFU

A.1.114  nUN

Tag:

Template:

Length:

Format:

Update:

—

—


b

K

Description:

Number of non-zero bits in PUNATC(Track2) – NATC(Track2)


A.1  Data Objects by Name


A.1.115  ODA Status

Tag:

Template:

Length:

Format:

Update:

Description:

—

—


b

K

Indicates if CDA is to be performed for the transaction in progress.

ODA Status

Byte 1

b8

CDA

b7-1

Each bit RFU

A.1.116  Offline Accumulator Balance

Tag:

Template:

Length:

Format:

Update:

Description:

'9F50'

—


n 12

K/RA

Represents the amount of offline spending available in the
Card.

The Offline Accumulator Balance is retrievable by the GET
DATA command, if allowed by the Card configuration.


A.1  Data Objects by Name

A.1.117  Outcome Parameter Set

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8129'

—


b

K

This data object is used to indicate to the Terminal the outcome of the transaction processing by the Kernel. Its value
is an accumulation of results about applicable parts of the transaction.

Byte 1

b8-5

Status

Outcome Parameter Set

0001: APPROVED

0010: DECLINED

0011: ONLINE REQUEST

0100: END APPLICATION

0101: SELECT NEXT

0110: TRY ANOTHER INTERFACE

0111: TRY AGAIN

1111: N/A

Other values: RFU

b4-1

Each bit RFU

Byte 2

b8-5

Start

0000: A

0001: B

0010: C

0011: D

1111: N/A

Other values: RFU

b4-1

Each bit RFU


A.1  Data Objects by Name


Byte 3

b8-5

Online Response Data

Outcome Parameter Set

1111: N/A

Other values: RFU

b4-1

Each bit RFU

Byte 4

b8-5

CVM

0000: NO CVM

0001: OBTAIN SIGNATURE

0010: ONLINE PIN

0011: CONFIRMATION CODE VERIFIED

1111: N/A

Other values: RFU

b4-1

Each bit RFU

Byte 5

b8

b7

b6

b5

b4

UI Request on Outcome Present

UI Request on Restart Present

Data Record Present

Discretionary Data Present

Receipt

0: N/A

1: YES

b3-1

Each bit RFU

Byte 6

b8-5

Alternate Interface Preference

1111: N/A

Other values: RFU

b4-1

Each bit RFU

Byte 7

b8-1

Field Off Request

11111111: N/A

Other values: Hold time in units of 100 ms

Byte 8

b8-1

Removal Timeout


A.1  Data Objects by Name

A.1.118  Payment Account Reference

Tag:

Template:

Length:

Format:

Update:

Description:

'9F24'

'70' or '77'


an

K/RA

The Payment Account Reference is a data object associated with an Application PAN. It allows acquirers and merchants to
link transactions, whether tokenised or not, that are associated to the same underlying Application PAN.

Lower case alphabetic characters are not permitted for the
Payment Account Reference, however the Kernel is not expected to check this.

A.1.119  PCVC3(Track1)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F62'

'70'


b

K/RA

PCVC3(Track1) indicates to the Kernel the positions in the discretionary data field of the Track 1 Data where the CVC3
(Track1) digits must be copied.

A.1.120  PCVC3(Track2)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F65'

'70'


b

K/RA

PCVC3(Track2) indicates to the Kernel the positions in the discretionary data field of the Track 2 Data where the CVC3
(Track2) digits must be copied.


A.1  Data Objects by Name

A.1.121  PDOL


Tag:

Template:

Length:

Format:

Update:

Description:

'9F38'

'A5'

var. up to 240

b

K/RA

A data object in the Card that provides the Kernel with a list of data objects that must be passed to the Card in the GET
PROCESSING OPTIONS command.

A.1.122  PDOL Related Data

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8111'

—

var.

b

K

Command data field of the GET PROCESSING OPTIONS command, coded according to PDOL.


A.1  Data Objects by Name

A.1.123  Phone Message Table

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8131'

—

var.

b

K

The Phone Message Table is a variable length list of entries of eight bytes each, and defines for the selected AID the
message and status identifiers as a function of the POS
Cardholder Interaction Information. Each entry in the Phone
Message Table contains the fields shown in the table below.

Data Field

Length

Format

PCII Mask

PCII Value

Message Identifier

Status


b

b

b

b

Note that the last entry in the Phone Message Table must
always have PCII Mask and PCII Value set to '000000'.


A.1  Data Objects by Name


A.1.124  POS Cardholder Interaction Information

Tag:

Template:

Length:

Format:

Update:

Description:

'DF4B'

'77'


b

K/RA

The POS Cardholder Interaction Information informs the
Kernel about the indicators set in the mobile phone that may influence the action flow of the merchant and cardholder.

POS Cardholder Interaction Information

Byte 1

b8-1

Version Number

Byte 2

b8-6

Each bit RFU

b5

b4

b3

b2

b1

OD-CVM verification successful

Context is conflicting

Offline change PIN required

ACK required

OD-CVM required

Byte 3

b8-1

Each bit RFU


A.1  Data Objects by Name

A.1.125  Post-Gen AC Put Data Status

Tag:

Template:

Length:

Format:

Update:

Description:

'DF810E'

—


b

K

Information reported by the Kernel to the Terminal, about the processing of PUT DATA commands after processing the
GENERATE AC command.

Possible values are 'completed' or 'not completed'. In the latter case, this status is not specific about which of the PUT DATA
commands failed, or about how many of these commands have failed or succeeded.

This data object is part of the Discretionary Data provided by the Kernel to the Terminal.

Post-Gen AC Put Data Status

Byte 1

b8

Completed

b7-1

Each bit RFU


A.1  Data Objects by Name


A.1.126  Pre-Gen AC Put Data Status

Tag:

Template:

Length:

Format:

Update:

Description:

'DF810F'

—


b

K

Information reported by the Kernel to the Terminal, about the processing of PUT DATA commands before sending the
GENERATE AC command.

Possible values are 'completed' or 'not completed'. In the latter case, this status is not specific about which of the PUT DATA
commands failed, or about how many of these commands have failed or succeeded.

This data object is part of the Discretionary Data provided by the Kernel to the Terminal.

Byte 1

Pre-Gen AC Put Data Status

b8

b7-1

Completed

Each bit RFU


A.1  Data Objects by Name

A.1.127  Proceed To First Write Flag

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8110'

—


b

K/ACT/DET

Indicates that the Terminal will send no more requests to read data other than as indicated in Tags To Read. This data item
indicates the point at which the Kernel shifts from the Card reading phase to the Card writing phase.

If Proceed To First Write Flag is not present or is present with non zero length and value different from zero, then the Kernel
proceeds without waiting.

If Proceed To First Write Flag is present with zero length, then the Kernel sends a DEK Signal to the Terminal and waits for
the DET Signal.

If Proceed To First Write Flag is present with non zero length and value equal to zero, then the Kernel waits for a DET Signal
from the Terminal without sending a DEK Signal.

A.1.128  Protected Data Envelope 1

Tag:

Template:

Length:

Format:

Update:

Description:

'9F70'

—

var. up to 192

b

K/RA/ACT/DET

The Protected Data Envelopes contain proprietary information from the issuer, payment system or third party. The Protected
Data Envelope can be retrieved with the GET DATA command. Updating the Protected Data Envelope with the
PUT DATA command requires secure messaging and is outside the scope of this specification.


A.1  Data Objects by Name


A.1.129  Protected Data Envelope 2

Tag:

Template:

Length:

Format:

Update:

'9F71'

—

var. up to 192

b

K/RA/ACT/DET

Description:

Same as Protected Data Envelope 1.

A.1.130  Protected Data Envelope 3

Tag:

Template:

Length:

Format:

Update:

'9F72'

—

var. up to 192

b

K/RA/ACT/DET

Description:

Same as Protected Data Envelope 1.

A.1.131  Protected Data Envelope 4

Tag:

Template:

Length:

Format:

Update:

'9F73'

—

var. up to 192

b

K/RA/ACT/DET

Description:

Same as Protected Data Envelope 1.

A.1.132  Protected Data Envelope 5

Tag:

Template:

Length:

Format:

Update:

'9F74'

—

var. up to 192

b

K/RA/ACT/DET

Description:

Same as Protected Data Envelope 1.


A.1  Data Objects by Name

A.1.133  PUNATC(Track1)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F63'

'70'


b

K/RA

PUNATC(Track1) indicates to the Kernel the positions in the discretionary data field of Track 1 Data where the
Unpredictable Number (Numeric) digits and Application
Transaction Counter digits have to be copied.

A.1.134  PUNATC(Track2)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F66'

'70'


b

K/RA

PUNATC(Track2) indicates to the Kernel the positions in the discretionary data field of Track 2 Data where the
Unpredictable Number (Numeric) digits and Application
Transaction Counter digits have to be copied.

A.1.135  Reader Contactless Floor Limit

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8123'

—


n 12

K

Indicates the transaction amount above which transactions must be authorized online.


A.1  Data Objects by Name


A.1.136  Reader Contactless Transaction Limit

Tag:

Template:

Length:

Format:

Update:

Description:

—

—


n 12

K

Indicates the transaction amount above which the transaction is not allowed. This data object is instantiated with Reader
Contactless Transaction Limit (On-device CVM) if on device cardholder verification is supported by the Card and with
Reader Contactless Transaction Limit (No On-device CVM) otherwise.

A.1.137  Reader Contactless Transaction Limit (No On-

device CVM)

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8124'

—


n 12

K

Indicates the transaction amount above which the transaction is not allowed, when on device cardholder verification is not
supported.

A.1.138  Reader Contactless Transaction Limit (On-device

CVM)

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8125'

—


n 12

K

Indicates the transaction amount above which the transaction is not allowed, when on device cardholder verification is
supported.


A.1  Data Objects by Name

A.1.139  Reader CVM Required Limit

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8126'

—


n 12

K

Indicates the transaction amount above which the Kernel instantiates the CVM capabilities field in Terminal Capabilities
with CVM Capability – CVM Required.

A.1.140  READ RECORD Response Message Template

Tag:

Template:

Length:

Format:

Update:

Description:

'70'

—

var. up to 253

b

K/RA

Template containing the data objects returned by the Card in response to a READ RECORD command.


A.1  Data Objects by Name


A.1.141  Reference Control Parameter

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8114'

—


b

K

Working variable to store the reference control parameter of the GENERATE AC command.

Byte 1

b8-7

AC type

Reference Control Parameter

00: AAC

01: TC

10: ARQC

11: RFU

b6

b5

RFU

CDA signature requested

b4-1

Each bit RFU

A.1.142  Relay Resistance Accuracy Threshold

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8136'

—


b

K

Represents the threshold above which the Kernel considers the variation between Measured Relay Resistance Processing
Time and Min Time For Processing Relay Resistance APDU no longer acceptable. The Relay Resistance Accuracy
Threshold is expressed in units of hundreds of microseconds.


A.1  Data Objects by Name

A.1.143  Relay Resistance Transmission Time Mismatch

Tag:

Template:

Length:

Format:

Update:

Description:

Threshold

'DF8137'

—


b

K

Represents the threshold above which the Kernel considers the variation between Device Estimated Transmission Time
For Relay Resistance R-APDU and Terminal Expected
Transmission Time For Relay Resistance R-APDU no longer acceptable. The Relay Resistance Transmission Time
Mismatch Threshold is a percentage and expressed as an integer.

A.1.144  Response Message Template Format 1

Tag:

Template:

Length:

Format:

Update:

Description:

'80'

—

var. up to 253

b

K/RA

Contains the data objects (without tags and lengths) returned by the Card in response to a command.

A.1.145  Response Message Template Format 2

Tag:

Template:

Length:

Format:

Update:

Description:

'77'

—

var. up to 253

b

K/RA

Contains the data objects (with tags and lengths) returned by the Card in response to a command.


A.1  Data Objects by Name


A.1.146  RRP Counter

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8307'

—


b

K

Represents the number of retry attempts to send the
EXCHANGE RELAY RESISTANCE DATA command to the
Card within one transaction.

A.1.147  Security Capability

Tag:

Template:

Length:

Format:

Update:

'DF811F'

—


b

K

Description:

Indicates the security capability of the Kernel.

The Security Capability is coded according to Annex A.2 of
[EMV Book 4].

Security Capability

Byte 1

b8

b7

b6

b5

b4

SDA

DDA

Card capture

RFU

CDA

b3-1

Each bit RFU

A.1.148  Service Code

Tag:

Template:

Length:

Format:

Update:

'5F30'

'70' or '77'


n 3

K/RA

Description:

Service code as defined in Track 1 Data and Track 2 Data.


A.1  Data Objects by Name

A.1.149  Signed Dynamic Application Data

Tag:

Template:

Length:

Format:

Update:

'9F4B'

'77'

NIC

b

K/RA

Description:

Digital signature on critical application parameters for CDA.

A.1.150  Static Data Authentication Tag List

Tag:

Template:

Length:

Format:

Update:

Description:

'9F4A'

'70' or '77'

var. up to 250

b

K/RA

List of tags of primitive data objects defined in this specification
for which the value fields must be included in the Signed
Dynamic Application Data.

A.1.151  Static Data To Be Authenticated

Tag:

Template:

Length:

Format:

Update:

Description:

—

—

var. up to 2048

b

K

Buffer used to concatenate records that are involved in offline data authentication.


A.1  Data Objects by Name


A.1.152  Tags To Read

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8112'

—

var.

b

K/ACT/DET

List of tags indicating the data the Terminal has requested to be read. This data item is present if the Terminal wants any
data back from the Card before the Data Record. This could be in the context of SDS, or for non data storage usage reasons,
for example the PAN. This data item may contain configured data.

This data object may be provided several times by the
Terminal. Therefore, the values of each of these tags must be accumulated in the Tags To Read Yet buffer.

A.1.153  Tags To Read Yet

Tag:

Template:

Length:

Format:

Update:

Description:

—

—

var.

b

K

List of tags that contains the accumulated Terminal data reading requests received in Tags To Read. Requested data
objects that are sent to the Terminal are spooled from this buffer.

Tags To Read Yet is initiated when the Kernel is started with
Tags To Read if present in the ACT Signal. This list can be augmented with Terminal requested data items provided
during Kernel processing in DET Signals.

The Kernel sends the requested data objects to the Terminal with the DEK Signal in Data To Send.


A.1  Data Objects by Name

A.1.154  Tags To Write After Gen AC

Tag:

Template:

Length:

Format:

Update:

Description:

'FF8103'

—

var.

b

K/ACT/DET

Contains the Terminal data writing requests to be sent to the
Card after processing the GENERATE AC command or the
RECOVER AC command. The value of this data object is composed of a series of TLVs. This data object may be
provided several times by the Terminal in a DET Signal.
Therefore, these values must be accumulated in Tags To Write
Yet After Gen AC.

A.1.155  Tags To Write Before Gen AC

Tag:

Template:

Length:

Format:

Update:

Description:

'FF8102'

—

var.

b

K/ACT/DET

List of data objects indicating the Terminal data writing requests to be sent to the Card before processing the
GENERATE AC command or the RECOVER AC command.

This data object may be provided several times by the
Terminal in a DET Signal. Therefore, these values must be accumulated in Tags To Write Yet Before Gen AC buffer.

A.1.156  Tags To Write Yet After Gen AC

Tag:

Template:

Length:

Format:

Update:

Description:

—

—

var.

b

K

List of data objects that contains the accumulated Terminal data writing requests received in Tags To Write After Gen AC.


A.1  Data Objects by Name


A.1.157  Tags To Write Yet Before Gen AC

Tag:

Template:

Length:

Format:

Update:

Description:

—

—

var.

b

K

List of data objects that contains the accumulated Terminal data writing requests received in Tags To Write Before Gen
AC.

A.1.158  Terminal Action Code – Default

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8120'

—


b

K

Specifies the acquirer's conditions that cause a transaction to be rejected on an offline only Terminal.

A.1.159  Terminal Action Code – Denial

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8121'

—


b

K

Specifies the acquirer's conditions that cause the denial of a transaction without attempting to go online.


A.1  Data Objects by Name

A.1.160  Terminal Action Code – Online

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8122'

—


b

K

Specifies the acquirer's conditions that cause a transaction to be transmitted online on an online capable Terminal.

A.1.161  Terminal Capabilities

Tag:

Template:

Length:

Format:

Update:

Description:

Byte 1

Byte 2

'9F33'

—


b

K

Indicates the card data input, CVM, and security capabilities of the Terminal and Reader. The CVM capability (Byte 2) is
instantiated with values depending on the transaction amount.

The Terminal Capabilities is coded according to Annex A.2 of
[EMV Book 4].

Terminal Capabilities

b8

b7

b6

Manual key entry

Magnetic stripe

IC with contacts

b5-1

Each bit RFU

b8

b7

b6

b5

b4

Plaintext PIN for ICC verification

Enciphered PIN for online verification

Signature (paper)

Enciphered PIN for offline verification

No CVM required

b3-1

Each bit RFU


A.1  Data Objects by Name


Terminal Capabilities

Byte 3

b8

b7

b6

b5

b4

SDA

DDA

Card capture

RFU

CDA

b3-1

Each bit RFU

A.1.162  Terminal Country Code

Tag:

Template:

Length:

Format:

Update:

Description:

'9F1A'

—


n 3

K

Indicates the country of the Terminal, represented in accordance with [ISO 3166-1].

A.1.163  Terminal Expected Transmission Time For Relay

Resistance C-APDU

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8134'

—


b

K

Represents the time that the Kernel expects to need for transmitting the EXCHANGE RELAY RESISTANCE DATA
command to the Card.  The Terminal Expected Transmission
Time For Relay Resistance C-APDU is expressed in units of hundreds of microseconds.


A.1  Data Objects by Name

A.1.164  Terminal Expected Transmission Time For Relay

Resistance R-APDU

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8135'

—


b

K

Represents the time that the Kernel expects that the Card will need for transmitting the EXCHANGE RELAY RESISTANCE
DATA R-APDU.  The Terminal Expected Transmission Time
For Relay Resistance R-APDU is expressed in units of hundreds of microseconds.

A.1.165  Terminal Identification

Tag:

Template:

Length:

Format:

Update:

'9F1C'

—


an 8

K

Description:

Designates the unique location of the Terminal.

A.1.166  Terminal Relay Resistance Entropy

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8301'

—


b

K

Contains a Kernel challenge (random) to be used in the value field of the EXCHANGE RELAY RESISTANCE DATA
command.


A.1  Data Objects by Name


A.1.167  Terminal Risk Management Data

Tag:

Template:

Length:

Format:

Update:

Description:

'9F1D'

—


b

K

Application-specific value used by the cardholder device for risk management purposes.

A.1.168  Terminal Type

Tag:

Template:

Length:

Format:

Update:

Description:

'9F35'

—


n 2

K

Indicates the environment of the Terminal, its communications capability, and its operational control.

The Terminal Type is coded according to Annex A.1 of [EMV
Book 4].


A.1  Data Objects by Name

A.1.169  Terminal Verification Results

Tag:

Template:

Length:

Format:

Update:

'95'

—


b

K

Description:

Status of the different functions from the Terminal perspective.

The Terminal Verification Results is coded according to Annex
C.5 of [EMV Book 3].  Bits that have been reserved for use by
contactless specifications are defined as shown.

Byte 1

Byte 2

Byte 3

Terminal Verification Results

Offline data authentication was not performed

SDA failed

ICC data missing

Card appears on terminal exception file

DDA failed

CDA failed

b8

b7

b6

b5

b4

b3

b2-1

Each bit RFU

b8

b7

b6

b5

b4

ICC and terminal have different application versions

Expired application

Application not yet effective

Requested service not allowed for card product

New card

b3-1

Each bit RFU

b8

b7

b6

b5

b4

b3

Cardholder verification was not successful

Unrecognised CVM

PIN Try Limit exceeded

PIN entry required and PIN pad not present or not working

PIN entry required, PIN pad present, but PIN was not entered

Online PIN entered

b2-1

Each bit RFU


A.1  Data Objects by Name


Byte 4

Byte 5

Terminal Verification Results

Transaction exceeds floor limit

Lower consecutive offline limit exceeded

Upper consecutive offline limit exceeded

Transaction selected randomly for online processing

Merchant forced transaction online

b8

b7

b6

b5

b4

b3-1

Each bit RFU

b8

b7

b6

b5

b4

b3

Default TDOL used

Issuer authentication failed

Script processing failed before final GENERATE AC

Script processing failed after final GENERATE AC

Relay resistance threshold exceeded

Relay resistance time limits exceeded

b2-1  Relay resistance performed

00:  Relay resistance protocol not supported (not used

by this version of the specification)

01:  RRP NOT PERFORMED

10:  RRP PERFORMED

11:  RFU


A.1  Data Objects by Name

A.1.170  Third Party Data

Tag:

Template:

Length:

Format:

Update:

Description:

'9F6E'

'BF0C' or '70'

var. 5 to 32

b

K/RA

The Third Party Data contains various information, possibly including information from a third party. If present in the Card,
the Third Party Data must be returned in a file read using the
READ RECORD command or in the File Control Information
Template.

'Device Type' is present when the most significant bit of byte 1 of 'Unique Identifier' is set to 0b. In this case, the maximum
length of 'Proprietary Data' is 26 bytes. Otherwise it is 28 bytes.

Data Field

Length

Format

Country Code

Unique Identifier


Country Code according to [ISO 3166-1]

b (value assigned by MasterCard)

Device Type

0 or 2

an

Proprietary Data

1-26 or 28

b

A.1.171  Time Out Value

Tag:

Template:

Length:

Format:

Update:

Description:

'DF8127'

—


b

K

Defines the time in ms before the timer generates a TIMEOUT
Signal.


A.1  Data Objects by Name


A.1.172  Torn Entry

Tag:

Template:

Length:

Format:

Update:

Description:

—

—

var.

b

K

Data object that is used to refer to a record in the Torn
Transaction Log. This may be the record number, but the actual implementation is proprietary.

A.1.173  Torn Record

Tag:

Template:

Length:

Format:

Update:

Description:

'FF8101'

—

var.

b

K

A copy of a record from the Torn Transaction Log that is expired. Torn Record is sent to the Terminal as part of the
Discretionary Data.

A.1.174  Torn Temp Record

Tag:

Template:

Length:

Format:

Update:

—

—

var.

b

K

Description:

Holds a copy of a record from the Torn Transaction Log.


A.1  Data Objects by Name

A.1.175  Track 1 Data

Tag:

Template:

Length:

Format:

Update:

Description:

'56'

'70'

var. up to 76

ans

K/RA

Track 1 Data contains the data objects of the track 1 according to [ISO/IEC 7813] Structure B, excluding start sentinel, end
sentinel and LRC. The Track 1 Data may be present in the file read using the READ RECORD command during a mag-stripe
mode transaction. It is made up of the following sub-fields:

Data Field

Length

Format

Format Code


'42'

Primary Account Number

var up to 19

digits

Field Separator

Name

Field Separator

Expiry Date

Service Code

Discretionary Data


2-26


var.

'5E'

(see ISO/IEC 7813)

'5E'

YYMM

digits

ans

A.1.176  Track 1 Discretionary Data

Tag:

Template:

Length:

Format:

Update:

'9F1F'

'70' or '77'

var. up to 54

ans

K/RA

Description:

Discretionary part of track 1 according to [ISO/IEC 7813].


A.1  Data Objects by Name


A.1.177  Track 2 Data

Tag:

Template:

Length:

Format:

Update:

Description:

'9F6B'

'70'

var. up to 19

b

K/RA

Track 2 Data contains the data objects of the track 2 according to [ISO/IEC 7813], excluding start sentinel, end sentinel and
LRC. The Track 2 Data has a maximum length of 37 positions and is present in the file read using the READ RECORD
command during a mag-stripe mode transaction. It is made up of the following sub-fields:

Data Field

Length

Format

Primary Account Number

var. up to 19 nibbles

n

Field Separator

Expiry Date

Service Code

Discretionary Data

Padded with 'F' if needed to ensure whole bytes.

1 nibble


3 nibbles

var.

1 nibble

b ('D')

n (YYMM)

n

n

b

A.1.178  Track 2 Discretionary Data

Tag:

Template:

Length:

Format:

Update:

'9F20'

'70' or '77'

var. up to 16

cn

K/RA

Description:

Discretionary part of track 2 according to [ISO/IEC 7813].


A.1  Data Objects by Name

A.1.179  Track 2 Equivalent Data

Tag:

Template:

Length:

Format:

Update:

Description:

'57'

'70' or '77'

var. up to 19

b

K/RA

Contains the data objects of the track 2, in accordance with
[ISO/IEC 7813], excluding start sentinel, end sentinel, and
LRC. The Track 2 Equivalent Data has a maximum length of
37 positions and is present in the file read using the READ
RECORD command during an EMV mode transaction. It is made up of the following sub-fields:

Data Field

Length

Format

Primary Account Number

var. up to 19 nibbles

n

Field Separator

Expiration Date (YYMM)

Service Code

Discretionary Data

Padded with 'F' if needed to ensure whole bytes

1 nibble


3 nibbles

var.

1 nibble

b ('D')

n (YYMM)

n

n

b

A.1.180  Transaction Category Code

Tag:

Template:

Length:

Format:

Update:

Description:

'9F53'

—


an

K/ACT/DET

This is a data object defined by MasterCard which indicates the type of transaction being performed, and which may be
used in card risk management.


A.1  Data Objects by Name


A.1.181  Transaction Currency Code

Tag:

Template:

Length:

Format:

Update:

Description:

'5F2A'

—


n 3

K/ACT/DET

Indicates the currency code of the transaction, in accordance with [ISO 4217].

A.1.182  Transaction Currency Exponent

Tag:

Template:

Length:

Format:

Update:

Description:

'5F36'

—


n 1

K/ACT/DET

Indicates the implied position of the decimal point from the right of the transaction amount represented, in accordance
with [ISO 4217].

A.1.183  Transaction Date

Tag:

Template:

Length:

Format:

Update:

'9A'

—


n 6 (YYMMDD)

K/ACT/DET

Description:

Local date that the transaction was performed.

A.1.184  Transaction Time

Tag:

Template:

Length:

Format:

Update:

'9F21'

—


n 6 (HHMMSS)

K/ACT/DET

Description:

Local time at which the transaction was performed.


A.1  Data Objects by Name

A.1.185  Transaction Type

Tag:

Template:

Length:

Format:

Update:

Description:

'9C'

—


n 2

K/ACT/DET

Indicates the type of financial transaction, represented by the first two digits of [ISO 8583:1987] Processing Code.

A.1.186  UDOL

Tag:

Template:

Length:

Format:

Update:

Description:

'9F69'

'70'

var. up to 250

b

K/RA

The UDOL is the DOL that specifies the data objects to be included in the data field of the COMPUTE CRYPTOGRAPHIC
CHECKSUM command. The UDOL must at least include the
Unpredictable Number (Numeric). The UDOL is not mandatory
for the Card. If it is not present in the Card, then the Default
UDOL is used.

A.1.187  Unpredictable Number

Tag:

Template:

Length:

Format:

Update:

Description:

'9F37'

—


b

K

Contains a Kernel challenge (random) to be used by the Card to ensure the variability and uniqueness to the generation of a
cryptogram during an EMV mode transaction.


A.1  Data Objects by Name


A.1.188  Unpredictable Number (Numeric)

Tag:

Template:

Length:

Format:

Update:

Description:

'9F6A'

—


n 8

K

Unpredictable number generated by the Kernel during a mag-stripe mode transaction. The Unpredictable Number
(Numeric) is passed to the Card in the data field of the
COMPUTE CRYPTOGRAPHIC CHECKSUM command.

The 8-nUN most significant digits must be set to zero.

A.1.189  Unprotected Data Envelope 1

Tag:

Template:

Length:

Format:

Update:

Description:

'9F75'

—

var. up to 192

b

K/RA/ACT/DET

The Unprotected Data Envelopes contain proprietary information from the issuer, payment system or third party.
Unprotected Data Envelopes can be retrieved with the GET
DATA command and can be updated with the PUT DATA
(CLA='80') command without secure messaging.

A.1.190  Unprotected Data Envelope 2

Tag:

Template:

Length:

Format:

Update:

'9F76'

—

var. up to 192

b

K/RA/ACT/DET

Description:

Same as Unprotected Data Envelope 1.


A.1  Data Objects by Name

A.1.191  Unprotected Data Envelope 3

Tag:

Template:

Length:

Format:

Update:

'9F77'

—

var. up to 192

b

K/RA/ACT/DET

Description:

Same as Unprotected Data Envelope 1.

A.1.192  Unprotected Data Envelope 4

Tag:

Template:

Length:

Format:

Update:

'9F78'

—

var. up to 192

b

K/RA/ACT/DET

Description:

Same as Unprotected Data Envelope 1.

A.1.193  Unprotected Data Envelope 5

Tag:

Template:

Length:

Format:

Update:

'9F79'

—

var. up to 192

b

K/RA/ACT/DET

Description:

Same as Unprotected Data Envelope 1.


A.1  Data Objects by Name


A.1.194  User Interface Request Data

Tag:

Template:

Length:

Format:

Update:

'DF8116'

—


b

K

Description:

Combines all parameters to be sent with the MSG Signal.

Data Field

Length

Format

Message Identifier

Status

Hold Time

Language Preference

Value Qualifier

Value

Currency Code


b (see below)

b (see below)

n 6

an (padded with hexadecimal zeroes if
length of tag '5F2D' is less than 8 bytes)

b (see below)

n 12

n 3


A.1  Data Objects by Name

Byte 1

b8-1

Message Identifier

Message Identifier

00010111: CARD READ OK

00100001: TRY AGAIN

00000011: APPROVED

00011010: APPROVED – SIGN

00000111: DECLINED

00011100: ERROR – OTHER CARD

00011101: INSERT CARD

00100000: SEE PHONE

00011011: AUTHORISING – PLEASE WAIT

00011110: CLEAR DISPLAY

11111111: N/A

Other values: RFU

Status

Byte 1

b8-1

Status

00000000: NOT READY

00000001: IDLE

00000010: READY TO READ

00000011: PROCESSING

00000100: CARD READ SUCCESSFULLY

00000101: PROCESSING ERROR

11111111: N/A

Other values: RFU


A.1  Data Objects by Name


Byte 1

b8-5

Value Qualifier

Value Qualifier

0000: NONE

0001: AMOUNT

0010: BALANCE

Other values: RFU

b4-1

Each bit RFU


A.2  Data Objects by Tag

A.2 Data Objects by Tag

Tag

Data Object

'50'

'56'

'57'

'5A'

'5F24'

'5F25'

'5F28'

'5F2A'

'5F2D'

'5F30'

'5F34'

'5F36'

'5F57'

'6F'

‘70’

'77'

'80'

'82'

'84'

'87'

'8C'

'8E'

'8F'

'90'

'92'

'94'

'95'

'9A'

Application Label

Track 1 Data

Track 2 Equivalent Data

Application PAN

Application Expiration Date

Application Effective Date

Issuer Country Code

Transaction Currency Code

Language Preference

Service Code

Application PAN Sequence Number

Transaction Currency Exponent

Account Type

File Control Information Template

Read Record Template

Response Message Template Format 2

Response Message Template Format 1

Application Interchange Profile

DF Name

Application Priority Indicator

CDOL1

CVM List

CA Public Key Index (Card)

Issuer Public Key Certificate

Issuer Public Key Remainder

Application File Locator

Terminal Verification Results

Transaction Date


A.2  Data Objects by Tag


Tag

Data Object

'9C'

'9F01'

'9F02'

'9F03'

'9F07'

'9F08'

'9F09'

'9F0D'

'9F0E'

'9F0F'

'9F10'

'9F11'

'9F12'

'9F15'

'9F16'

'9F1A'

'9F1C'

‘9F1D’

'9F1E'

'9F1F'

'9F20'

'9F21'

'9F26'

'9F27'

'9F32'

'9F33'

'9F34'

'9F35'

'9F36'

Transaction Type

Acquirer Identifier

Amount, Authorized (Numeric)

Amount, Other (Numeric)

Application Usage Control

Application Version Number (Card)

Application Version Number (Reader)

Issuer Action Code – Default

Issuer Action Code – Denial

Issuer Action Code – Online

Issuer Application Data

Issuer Code Table Index

Application Preferred Name

Merchant Category Code

Merchant Identifier

Terminal Country Code

Terminal Identification

Terminal Risk Management Data

Interface Device Serial Number

Track 1 Discretionary Data

Track 2 Discretionary Data

Transaction Time

Application Cryptogram

Cryptogram Information Data

Issuer Public Key Exponent

Terminal Capabilities

CVM Results

Terminal Type

Application Transaction Counter


A.2  Data Objects by Tag

Tag

Data Object

'9F37'

'9F38'

'9F40'

'9F42'

'9F44'

'9F46'

'9F47'

'9F48'

'9F4A'

'9F4B'

'9F4C'

'9F4D'

'9F4E'

'9F50'

'9F51'

'9F53'

'9F54'

'9F5B'

'9F5C'

'9F5D'

'9F5E'

'9F5F'

'9F60'

'9F61'

'9F62'

'9F63'

'9F64'

'9F65'

'9F66'

Unpredictable Number

PDOL

Additional Terminal Capabilities

Application Currency Code

Application Currency Exponent

ICC Public Key Certificate

ICC Public Key Exponent

ICC Public Key Remainder

Static Data Authentication Tag List

Signed Dynamic Application Data

ICC Dynamic Number

Log Entry

Merchant Name and Location

Offline Accumulator Balance

DRDOL

Transaction Category Code

DS ODS Card

DSDOL

DS Requested Operator ID

Application Capabilities Information

DS ID

DS Slot Availability

CVC3 (Track1)

CVC3 (Track2)

PCVC3(Track1)

PUNATC(Track1)

NATC(Track1)

PCVC3(Track2)

PUNATC(Track2)


A.2  Data Objects by Tag


Tag

Data Object

'9F67'

'9F69'

'9F6A'

'9F6B'

'9F6D'

'9F6E'

'9F6F'

'9F70'

'9F71'

'9F72'

'9F73'

'9F74'

'9F75'

'9F76'

'9F77'

'9F78'

'9F79'

'9F7C'

'9F7D'

'9F7E'

'9F7F'

'A5'

'BF0C'

'DF4B'

'DF60'

'DF61'

'DF62'

'DF63'

NATC(Track2)

UDOL

Unpredictable Number (Numeric)

Track 2 Data

Mag-stripe Application Version Number (Reader)

Third Party Data

DS Slot Management Control

Protected Data Envelope 1

Protected Data Envelope 2

Protected Data Envelope 3

Protected Data Envelope 4

Protected Data Envelope 5

Unprotected Data Envelope 1

Unprotected Data Envelope 2

Unprotected Data Envelope 3

Unprotected Data Envelope 4

Unprotected Data Envelope 5

Merchant Custom Data

DS Summary 1

Mobile Support Indicator

DS Unpredictable Number

File Control Information Proprietary Template

File Control Information Issuer Discretionary Data

POS Cardholder Interaction Information

DS Input (Card)

DS Digest H

DS ODS Info

DS ODS Term

'DF8104'

Balance Read Before Gen AC


A.2  Data Objects by Tag

Tag

Data Object

'DF8105'

Balance Read After Gen AC

'DF8106'

Data Needed

'DF8107'

CDOL1 Related Data

'DF8108'

DS AC Type

'DF8109'

DS Input (Term)

'DF810A'

DS ODS Info For Reader

'DF810B'

DS Summary Status

'DF810C'

Kernel ID

'DF810D'

DSVN Term

'DF810E'

Post-Gen AC Put Data Status

'DF810F'

Pre-Gen AC Put Data Status

'DF8110'

Proceed To First Write Flag

'DF8111'

PDOL Related Data

'DF8112'

Tags To Read

'DF8113'

DRDOL Related Data

'DF8114'

Reference Control Parameter

'DF8115'

Error Indication

'DF8116'

User Interface Request Data

'DF8117'

Card Data Input Capability

'DF8118'

CVM Capability – CVM Required

'DF8119'

CVM Capability – No CVM Required

'DF811A'

Default UDOL

'DF811B'

Kernel Configuration

'DF811C'

Max Lifetime of Torn Transaction Log Record

'DF811D'

Max Number of Torn Transaction Log Records

'DF811E'

Mag-stripe CVM Capability – CVM Required

'DF811F'

Security Capability

'DF8120'

Terminal Action Code – Default

'DF8121'

Terminal Action Code – Denial


A.2  Data Objects by Tag


Tag

Data Object

'DF8122'

Terminal Action Code – Online

'DF8123'

Reader Contactless Floor Limit

'DF8124'

Reader Contactless Transaction Limit (No On-device CVM)

'DF8125'

Reader Contactless Transaction Limit (On-device CVM)

'DF8126'

Reader CVM Required Limit

'DF8127'

Time Out Value

'DF8128'

IDS Status

'DF8129'

Outcome Parameter Set

'DF812A'

DD Card (Track1)

'DF812B'

DD Card (Track2)

'DF812C'

Mag-stripe CVM Capability – No CVM Required

'DF812D'

Message Hold Time

'DF8130'

Hold Time Value

'DF8131'

Phone Message Table

'DF8132'

Minimum Relay Resistance Grace Period

'DF8133'

Maximum Relay Resistance Grace Period

'DF8134'

'DF8135'

Terminal Expected Transmission Time For Relay Resistance C-
APDU

Terminal Expected Transmission Time For Relay Resistance R-
APDU

'DF8136'

Relay Resistance Accuracy Threshold

'DF8137'

Relay Resistance Transmission Time Mismatch Threshold

'FF8101'

Torn Record

'FF8102'

Tags To Write Before Gen AC

'FF8103'

Tags To Write After Gen AC

'FF8104'

Data To Send

'FF8105'

Data Record

'FF8106'

Discretionary Data


## Annex B  Data Exchange

B.1 Introduction

The full power of Data Exchange is achieved when the Terminal and Kernel process concurrently. The design of the Kernel aims at maximizing this concurrency by
allowing it to provide data to the Terminal in parallel to reading data from the Card and analyzing the results from the previous read instruction.

The Kernel prioritizes sending GET DATA requests over sending READ RECORD commands and permits multiple updates from the Terminal. It is designed to send
data to the Terminal when it has completed the (currently outstanding) requests from the Terminal rather than sending data piecemeal-wise for each request.

As a result of the above, most use cases can be addressed by a single DEK/DET exchange. Three examples of such use cases are given below.

B.2 Example 1 – Generic Data Exchange

The Terminal wants to make a simple purchase transaction that reads out the Third
Party Data (if any) and modifies the transaction amount accordingly.

The configuration settings of the Kernel TLV Database (for the selected AID and for the purchase transaction type) are then as follows:

  The following tags are present:

  Tags To Read with one entry: '9F6E'

  The following tags are absent:

  Tags To Write Before Gen AC

  Tags To Write After Gen AC

  DS Requested Operator ID

  Proceed To First Write Flag

The preferred setting is for the Proceed To First Write Flag to be not present and for the design of the system to be such that the Terminal will always respond in a timely
fashion. If this is not the case then the Proceed To First Write Flag should be present with a value of 0 and in the example that follows the Terminal must respond to the
Kernel with a Proceed To First Write Flag with a value of 1. The example below is written assuming a quick Terminal.

The resulting flow is illustrated in Figure B.1.


B.2  Example 1 – Generic Data Exchange


Figure B.1—Data Exchange Example

The transaction amount (Amount, Authorized (Numeric)) is included in the ACT
Signal, so that it is populated in the Kernel database with a length different from zero.
Therefore, it will not be requested from the Terminal.

The File Control Information Template is included in the ACT Signal as well.

If the Third Party Data (tag '9F6E') is part of the File Control Information Template, its length is now set to a value different from zero in the Kernel database. As Tags To
Read does not include a tag that is to be retrieved using a GET DATA command, no
GET DATA command is sent prior to the first READ RECORD command. As the
Third Party Data is the only entry data object in Tags To Read, the Kernel has all the data requested by the Terminal and sends the DEK Signal. The data objects Proceed
To First Write Flag, Tags To Write Before Gen AC, and Tags To Write After Gen AC are not included in the DEK Signal as they are absent from the Kernel database.

It will take the Kernel and card something in the region of 100 to 150 milliseconds to complete the GET PROCESSING OPTIONS command and the READ RECORD
commands, giving ample time to the Terminal to analyze the Third Party Data.

If the Third Party Data is not included in the File Control Information Template and after processing all the READ RECORD commands, the Third Party Data is still not
available, the Kernel sends the DEK Signal, with the length of tag '9F6E' set to zero – as an indication that the data object was not available.


Process KTerminalCardGET PROCESSING OPTIONSGENERATE AC[Transaction Amount,…]DEK[9F6E…]ACT[Transaction Amount,… ]DET[Transaction Amount]OUT[APPROVED, No CVM,…]…nx READ RECORD


B.3  Example 2 – Stand Alone Data Storage

Upon receipt of the DEK Signal, the Terminal now knows the Third Party Data or has an indication that the Third Party Data are not available. In case of the former, the
Terminal can send a DET Signal with an updated Transaction Amount.

The Kernel, after completing its read sequence, moves to its write sequence.

With Proceed To First Write Flag absent from the Kernel database, the Kernel will not wait for a confirmation that it can proceed with the GENERATE AC command.

Upon receipt of the Card response, the Kernel sends an OUT Signal to the Terminal that includes the outcome of the transaction.

B.3 Example 2 – Stand Alone Data Storage

The Terminal wants to configure the Reader to make a simple purchase transaction that reads out a tagged data object '9F75' from the Card, update this data object and
write it back to the Card. The information contained in this data object has no impact on the transaction amount.

The configuration settings of the Kernel TLV Database (for the selected AID and for the purchase transaction type) are then as follows:

  The following tags are present:

  Tags To Read, with one entry: '9F75'

  Proceed To First Write Flag, with value '00'

  The following tags are absent:

  Tags To Write Before Gen AC

  Tags To Write After Gen AC

  DS Requested Operator ID

The resulting flow is illustrated in Figure B.2.


B.3  Example 2 – Stand Alone Data Storage


Figure B.2—SDS Example

The transaction amount (Amount, Authorized (Numeric)) is included in the ACT
Signal, so that it is populated in the Kernel database with a length different from zero.
Therefore, it will not be requested from the Terminal.

With DS Requested Operator ID absent from the Kernel database, IDS will not be activated. If the PDOL of the Card includes the tag of the DS Requested Operator ID,
the corresponding field in the GET PROCESSING OPTIONS command will be zero filled.

As Tags To Read contains a single entry '9F75', which is a tag of a data object to be retrieved through a GET DATA command, the Kernel sends the GET DATA prior to
the first READ RECORD command. The TLV data object returned by the Card is sent to the Terminal in a DEK Signal. The Proceed To First Write Flag is not included
in the DEK Signal, as it has a length different from zero. Tags To Write Before Gen
AC and Tags To Write After Gen AC are not included in the DEK Signal either as they are absent from the Kernel database.

While the Kernel continues with the READ RECORD commands, the Terminal is presented with the content of tag '9F75'.


Process KTerminalCardGET PROCESSING OPTIONSGENERATE AC [Transaction Amount]…DEK[9F75…]DET[Proceed To First Write Flag, Tags To Write Before Gen AC [9F75...]]GET DATA [9F75]nx READ RECORDPUT DATA [9F75…]ACT[Transaction Amount,…]OUT[APPROVED, No CVM,…Pre-Gen AC Put Data Status][9F75 …]


B.3  Example 2 – Stand Alone Data Storage

It will take the Kernel and card something in the region of 100 milliseconds to complete the READ RECORD commands, so as long as the Terminal responds in
less than this, the transaction proceeds without interruption.

The Terminal replies with a single DET Signal that contains both Tags To Write
Before Gen AC with a single entry for '9F75' with the new data and with the Proceed
To First Write Flag set to a value different from zero.

The Kernel, after completing its read sequence, moves to its write sequence. As
Proceed To First Write Flag has now a value different from zero, there is no need for the Kernel to wait and the Kernel sends a single PUT DATA command with tag
'9F75', followed by the GENERATE AC command. Upon receipt of the Card response, the Kernel sends an OUT Signal to the Terminal that includes the outcome
of the transaction and the flags indicating completion of the writing of the data to
'9F75' (i.e. the Pre-Gen AC Put Data Status).


B.4  Example 3 – Integrated Data Storage


B.4 Example 3 – Integrated Data Storage

The Terminal wants to make a simple purchase transaction that reads out a slot from the Card for a particular operator identifier. The Terminal then updates the slot data
object and writes the updated slot data back to the Card. The information contained in the slot data has no impact on the transaction amount.

The configuration settings of the Kernel TLV Database (for the selected AID and for the purchase transaction type) are then as follows:

  The following tags are present:

  DS Requested Operator ID, with length different from zero

  Proceed To First Write Flag, with value '00'

  The following tags are absent:

  Tags To Read

  Tags To Write Before Gen AC

  Tags To Write After Gen AC

The resulting flow is illustrated in Figure B.3.

Figure B.3—IDS Example


Process KTerminalCardGET PROCESSING OPTIONS[DS Requested Operator ID][DS ODS Card, DS Summary 1,…]GENERATE AC[Transaction Amount, DS ODS Term,…]DS Summary 2, DS Summary 3,…DEK[DS ODS Card, DS Summary 1 …]ACT[Transaction Amount, …]DET[DS ODS Term,…]OUT[APPROVED, No CVM,… DS Summary Status]…nx READ RECORD


B.4  Example 3 – Integrated Data Storage

The transaction amount (Amount, Authorized (Numeric)) is included in the ACT
Signal, so that it is populated in the Kernel database with a length different from zero.
Therefore, it will not be requested from the Terminal.

If DS Requested Operator ID is present in the Kernel database with a length different from zero, it will not be requested from the Terminal. If the PDOL of the Card
includes the tag of the DS Requested Operator ID, IDS will be activated and the corresponding field in the GET PROCESSING OPTIONS command will be filled with
the value of DS Requested Operator ID (and padding, if needed).

With the IDS data available, the Kernel has all the data requested by the Terminal and sends the DEK Signal.

The DEK Signal sent to the Terminal does not include the Proceed To First Write
Flag, as this data object has a length different from zero. Tags To Read, Tags To
Write Before Gen AC, and Tags To Write After Gen AC are not included in the DEK
Signal either as they are absent from the Kernel database.

Upon receipt of the DEK Signal, the Terminal is now presented with the IDS data from the Card.

The Terminal replies with a single DET Signal that contains DS ODS Term (and other
IDS related data) if the Terminal wants to update the data. The DET Signal also includes the Proceed To First Write Flag with a value different from zero, indicating
that the Kernel no longer has to wait before proceeding with the GENERATE AC.

The Kernel, after completing its read sequence, moves to its write sequence. As
Proceed To First Write Flag has now a value different from zero, the Kernel sends the GENERATE AC command, including DS ODS Term (and other IDS related data)
appended after the CDOL1 data. Upon receipt of the Card response, the Kernel checks the Summaries and sends an OUT Signal to the Terminal that includes the
outcome of the transaction and the flags indicating completion of the writing of the data (i.e. the DS Summary Status).


B.4  Example 3 – Integrated Data Storage


## Annex C  Offline CAM Optimization

C.1 Introduction

Cryptographic processing and hashing of data are time-consuming but necessary operations. The design of the Reader should aim to minimise the processing time
after the Card has completed the GENERATE AC command. However it should do this without slowing down the critical time period when the Card is still in the field and
interacting with the Reader. Ideally recovery of the ICC key should be completed before the CDA response from the Card is available so that as little time is wasted as
is possible.

The time needed will depend on the hardware design of the Reader. Performing an
RSA operation using the public exponent on a fast implementation should only take a few milliseconds, but may take significantly longer on simpler hardware. Performing
the SHA-1 hashing operations may also take several tens of milliseconds.


C.2  Optimization Techniques


C.2 Optimization Techniques

The simplest tactic to use is to perform recovery of the ICC key while the Card is processing the GENERATE AC command because a budget of over 100 ms,
typically over 200 ms, will be available to the Reader. The time budget for
RECOVER AC will be less, perhaps 100 ms. It is also possible to begin the processing earlier, for example when the Issuer Public Key Certificate is first
available from a READ RECORD command.

The flow charts shown in this section illustrate one way in which this might be achieved. They illustrate how to perform the cryptographic operations sequentially,
as a procedure that is called at specific points in the main state model of the Kernel.

The performance benefit obtained (if any) depends on the hardware of the Reader and the personalisation of the Card.

The procedure "Do Background Crypto" would be called at the following points with the proviso that the process must either launch a parallel process, for example with a
crypto coprocessor, or must return before the next card response is available
(perhaps just 10 ms for a READ RECORD command)

  After S456.1 (GET DATA decision)

  After S456.4 and the 'No' branch of S456.3

  After S456.10

  After S456.51

  After S12.11


C.2  Optimization Techniques

Figure C.1—Do Background Crypto


Do Background CryptoDo Background CryptoCDA failed orODA not being performed?Start execution of EMV Book 2  Section 6.3 steps 5-12Completed EMV Book 2 Section 6.3?Got all data to recover issuer key?Key recoveryin progress?NoYesNoNoYesYesNoGot tags'8F' & '90' but not done steps 1-4?Key recoveryin progress?Start execution of EMV Book 2 Section 6.3 steps 1-4YesYesNoNoYes1

C.2  Optimization Techniques


Got tag'9F46'?Start EMV Book 2 Section 6.4 steps 1-4 & partial step 5Key recoveryin progress?YesNoNoYesCompleted EMV Book 2 Section 6.4 steps 1-4?NoData to hash inbuffer?NoContinue EMV Book 2 Section 6.4 step 5YesYes1


C.2  Optimization Techniques

The procedure "Finish Key Recovery" would be called at the following points, with the proviso that such processing must not delay completion of the Card / Reader
interaction.

  After S456.46

  After S456.49

  After S12.16

  After S12.19


C.2  Optimization Techniques


Figure C.2—Finish Key Recovery


Finish key recoveryCDA failed or ODA not being performed?Complete EMV Book 2 Section 6.4 steps 5-11YesNoYesDo Background CryptoICC keyrecovered and no data left tohash?NoFinish Key Recovery


C.2  Optimization Techniques

In designing a system to operate in this way, although it is important to minimise the processing time after the Card has finished its interaction with the Reader, this is less
critical than minimising the processing time when the Card is interacting with the
Reader.


C.2  Optimization Techniques


## Annex D  Kernel State Machine

D.1 Application States

The Kernel defined in this document is specified as an abstract state machine using states, transitions and Signals to model its behavior.

The application states are listed in Table D.1.

Table D.1—Kernel Application States

State

1 – Idle

Process has been created

Description

2 – Waiting for PDOL Data  Waiting for data to be provided by Terminal

3 – Waiting for GPO
Response

R1 – Waiting for Exchange
Relay Resistance Data
Response

4 – Waiting for EMV Read
Record Response

5 – Waiting for Get Data
Response

6 – Waiting for EMV Mode
First Write Flag

7 – Waiting for Mag-stripe
Read Record Response

8 – Waiting for Mag-stripe
Mode First Write Flag

9 – Waiting for Generate AC
Response – 1

10 – Waiting for Recover AC
Response

11 – Waiting for Generate
AC Response – 2

12 – Waiting for Put Data
Response Before Generate
AC

Waiting for Card response to GET PROCESSING
OPTIONS command

Waiting for Card response to EXCHANGE RELAY
RESISTANCE DATA command

Waiting for Card response to READ RECORD command during EMV mode transaction

Waiting for Card response to GET DATA command

Waiting for Terminal to indicate that transaction can be completed

Waiting for Card response to READ RECORD command during Mag-stripe mode transaction

Waiting for Terminal to indicate that transaction can be completed

Waiting for Card response to GENERATE AC command

Waiting for Card response to RECOVER AC command

Waiting for Card response to GENERATE AC command following failed transaction recovery

Waiting for Card response to PUT DATA command sent before GENERATE AC


D.1  Application States


State

13 – Waiting for CCC
Response – 1

14 – Waiting for CCC
Response – 2

Description

Waiting for Card response to COMPUTE
CRYPTOGRAPHIC CHECKSUM command (On device cardholder verification not supported)

Waiting for Card response to COMPUTE
CRYPTOGRAPHIC CHECKSUM command (On device cardholder verification supported)

15 – Waiting for Put Data
Response After Generate AC

Waiting for Card response to PUT DATA command sent after GENERATE AC


D.2  State Machine

D.2  State Machine

Figure D.1—Kernel State Machine


STARTS1 - IDLEACT / NOKSTOPCLEANS2 – PDOL DATAACT / MISSING PDOL DATAS3 – GPOACT / NO MISSING PDOL DATARA / NOKSTOPL1RSPEXITTIMEOUTSTOPDET / NO MISSING PDOL DATADET / MISSING PDOL DATAS4 – EMV READ RECORDS5 – GET DATAS7 – MS READ RECORDRA / NXT CMD = GET DATARA / NXT CMD = EMV RRDETRA / NOKSTOPL1RSPRA / NOKSTOPL1RSPEXITS6 – EMV FIRST WRITE FLAGDETRA / NOKSTOPL1RSPRA / NXT CMD = GET DATARA / NXT CMD = EMV RRDET / NXT CMD = GET DATARA / NXT CMD = GET DATARA / NXT CMD = EMV RRRA / FIRST WRITE FLAGRA / FIRST WRITE FLAGS9 – GEN AC - 1S12 – PUT DATA BEFORE GEN ACS10 – RECOVER ACDETRA/ MORE RECORDSRA / NXT CMD = MS RRDETDET / FIRST WRITE FLAGRA / NXT CMD = NONE /NO FIRST WRITE FLAGRA / NXT CMD = NONE /NO FIRST WRITE FLAGDET / NXT CMD = NONE /NO FIRST WRITE FLAGPUT DATA BEFORE GEN ACGENERATE AC RECOVER AC DETSTOPDETSTOPEXITS15 – PUT DATA AFTER GEN ACRA / NOKL1RSPRA / NO PUT DATA AFTER GEN ACRA / PUT DATA AFTER GEN ACS11 – GEN AC - 2RA / SW12 ≠ 9000EXITRA / NOKL1RSPRA / NO PUT DATA AFTER GEN ACRA / PUT DATA AFTER GEN AC RA / NOKL1RSPRA / NO PUT DATA AFTER GEN ACRA / PUT DATA AFTER GEN ACDETSTOPEXITL1RSPSTOPRA / PUT DATA BEFORE GEN ACRA / GENERATE AC RA / RECOVER ACDETSTOPDETRA / PUT DATA AFTER GEN ACRA / NOKL1RSPRA / NO PUT DATA AFTER GEN ACS8 – MAGSTRIPE FIRST WRITE FLAGEXITDET/NOKSTOPTIMEOUTDET/NOKSTOPTIMEOUTDET / FIRST WRITE FLAGS13 – CCC - 1S14 – CCC - 2RA / FIRST WRITE FLAGRA / NO ON DEVICE CVMRA / ON DEVICE CVMDET / NO ON DEVICE CVMDET / ON DEVICE CVMDETSTOPDETSTOPRAL1RSPRAL1RSPR1 – EXCHANGE RELAY RESISTANCE DATARA / ERRDRA / ERRDRA / NOKSTOPL1RSPRA / EMV RR

D.2  State Machine


## Annex E  Glossary

The following abbreviations are used in this document. For information on terms used in this specification, see section 1.5, Terminology.

Table E.1—Glossary

Abbreviation

Description

AAC

AC

ADF

AES

AFL

AID

AIP

an

ans

APDU

ARQC

ATC

b

BCD

BER

C

CA

Application Authentication Cryptogram

Application Cryptogram

Application Definition File

Advanced Encryption Standard

Application File Locator

Application Identifier

Application Interchange Profile

Alphanumeric characters

Alphanumeric and Special characters

Application Protocol Data Unit

Authorization Request Cryptogram

Application Transaction Counter

Binary

Binary Coded Decimal

Basic Encoding Rules

Conditional

Certification Authority

C-APDU

Command APDU

CDA

CDOL

CID

CLA

cn

CRL

CVC

CVM

Combined DDA/AC Generation

Card Risk Management Data Object List

Cryptogram Information Data

Class byte of command message

Compressed Numeric

Certification Revocation List

Card Verification Code

Cardholder Verification Method


Abbreviation

Description

DE

DEK

DES

DET

DF

DOL

DRDOL

DSDOL

ERRD

FCI

FIFO

IAD

ICC

IDS

INS

ISO

M

n

N/A

NCA

NI

NIC

O

Data Exchange

Data Exchange Kernel

Data Encryption Standard

Data Exchange Terminal

Dedicated File

Data Object List

Data Recovery Data Object List

Data Storage Data Object List

Exchange Relay Resistance Data

File Control Information

First In First Out

Issuer Application Data

Integrated Circuit Card

Integrated Data Storage

Instruction byte of command message

International Organization for Standardization

Mandatory

Numeric

Not applicable

Length of CA Public Key Modulus

Length of Issuer Public Key Modulus

Length of ICC Public Key Modulus

Optional

ODA

Offline Data Authentication

OD-CVM

On-Device Cardholder Verification Method

ODS

OWF

PAN

PCII

PDOL

POS

PPSE

PIN

Operator Data Set

One Way Function

Primary Account Number

POS Cardholder Interaction Information

Processing Options Data Object List

Point of Sale

Proximity Payment System Environment

Personal Identification Number


Abbreviation

Description

R/CNS

RFU

Rejected, Conditions Not Satisfied

Reserved for Future Use

R-APDU

Response APDU

RID

RRP

SDAD

SDS

SFI

SHA

SW12

TC

TL

TLV

TTQ

TVR

UDOL

UN

var.

Registered Application Provider Identifier

Relay Resistance Protocol

Signed Dynamic Application Data

Standalone Data Storage

Short File Identifier

Secure Hash Algorithm

Status bytes 1-2

Transaction Certificate

Tag Length

Tag Length Value

Terminal Transaction Qualifiers

Terminal Verification Results

Unpredictable Number Data Object List

Unpredictable Number

Variable
