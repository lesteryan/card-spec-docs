---
title: NFC Forum Technical Committee Glossary
standard: NFC Forum TC Glossary
version: "1.1.00"
publisher: NFC Forum
topic:
  - NFC
  - glossary
  - terminology
  - near field communication
---

# NFC Forum Technical Committee Glossary

## Glossary Terms

**Access Attribute**
The Access Attribute is part of each Service Code (the lowest 6 bits). This value determines the access control setting for the Blocks belonging to this Service.

**Access Mode**
A field specified in the Block List Element that identifies the method of access to use when accessing Block Data.

**Account Type**
The type of a payment account, such as payment application account type or bank account type.

**Active Communication Mode**
A communication mode in which each device generates an Operating Field when it has to send a frame to a peer device.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[NCI]`, `[PROFILES]`

**Activity**
A process within an NFC Forum Device.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`, `[TNEP]`, `[WLC]`

**Advertising and Scan Response Data (Bluetooth SIG)**
A message that provides information about the local Bluetooth device sent in an Advertising or Scan Response event from Bluetooth Low Energy (LE) devices. Defined in `[BLUETOOTH_CORE]`.

**Alternative Carrier**
A communication technology that can be used for data transfers between a Handover Requester and a Handover Selector.

**Application IDentifier (AID)**
Defined in `[ISO/IEC_7816-4]`, this is a specific type of Dedicated File (DF) name that is used in a SELECT command to identify applications.
References: `[NCI]`, `[T4T]`

**Application User**
A person who interacts with an application based on this specification through a user interface.

**Attribute Information**
A set of fields that contain information about the NDEF capabilities of the Type 3 Tag and about the length of stored NDEF data.

**Attribute Information Block**
The Block of a Type 3 Tag that is used to store the Attribute Information.

**Auxiliary Information Reference**
A pointer to an NFC Data Exchange Format (NDEF) record that contains additional contextual information.

**Background FOD**
Mechanism to provide Foreign Objects Detections (FODs) of Foreign Objects (FOs) that are inserted into the Wireless Charging Operating Volume (WLC OV) during Wireless Power Transfer (WPT).

**Bail-out Option**
A configuration option that allows the NFC Forum Device to conclude the Technology Detection Activity, if the respective Bail-out parameter is set.

**Battery Off State**
State in which an internal battery or external power source is not available. For example, the battery is removed or empty, so the Device Host (DH) is switched off. The NFC Forum Device can only act in Listen Mode when the NFC Controller (NFCC) and certain NFC Execution Environments (NFCEEs) might be powered by a Remote NFC Endpoint via magnetic coupling.

**Big Endian**
A method of recording or transmitting numerical data of more than one byte, with the highest byte placed at the beginning.
References: `[NCI]`, `[NDEF]`, `[RTD_SIG]`, `[TxT]`, `[TNEP]`

**Block (DIGITAL)**
Unit of data bytes transmitted as part of the `ISO-DEP` Protocol.

**Block (TxT)**
The smallest data unit written to or read from memory.
References: `[T2T]`, `[T3T]`, `[T5T]`

**Block Data**
Command or Response parameter for the Data to be written to or read from a Block or a set of Blocks.

**Block List**
A sequence of Block List Elements.

**Block List Element**
Indicates the Block Number, the position of the Service within the Service Code List, and the Access Mode for one Block.

**Block Number**
Identifier of a Block in memory.
References: `[T2T]`, `[T3T]`, `[T5T]`

**Bluetooth Device**
A device that implements `[BLUETOOTH_CORE]`.

**Byte Sequence**
Concatenation of hexadecimal values.

**Card Emulator**
Role of an NFC Forum Device reached when an NFC Forum Device in Listen Mode has gone through a number of States. In this mode the NFC Forum Device behaves as one of the Technology Subsets.
References: `[ACTIVITY]`, `[ANALOG]`, `[NAP]`, `[NMT]`, `[PROFILES]`, `[T2T]`, `[T3T]`, `[T5T]`, `[TNEP]`

**Carrier Configuration Data**
The information needed to connect to an alternative carrier. The exact information depends on the carrier technology.
References: `[BTSSP]`, `[CH]`

**CCC Digital Key CE Device**
A CCC Digital Key Card Emulation Device.

**CCC Digital Key Reader Device**
A CCC Digital Key Reader Device.

**Chunked Payload**
Application data that has been partitioned into multiple chunks each carried in a separate NDEF Record.

**Clean-up**
Clean-up is the final step in a Poll Profile. It erases the Greedy Collection and the Operating Field is turned to the Operating Field Off condition.

**Collision**
For `NFC-A`, a collision is a superposition of a '0' and a '1' as defined in `[DIGITAL]`. For `NFC-B`, `NFC-F` and `NFC-V`, a collision is a superposition of multiple Responses, resulting in a Transmission Error.

**Command**
An instruction transmitted from one device to another device in order to move the other device through a state machine.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`, `[TxT]`, `[TNEP]`, `[WLC]`

**Command Message**
A request sent from the Device Host (DH) to the NFC Controller (NFCC) for action by the NFCC.

**Configuration Parameters**
Parameters that influence the execution of an Activity and which do not depend on the output of a previous Activity.

**Connection Identifier (Conn ID)**
A unique 4-bit identifier for a Logical Connection.

**Connectionless Transport**
An unacknowledged data transmission service with minimal protocol complexity.

**Connection-oriented Transport**
A data transmission service with sequenced and guaranteed delivery of Service Data Units.

**Control Message**
A generic name that refers to a Command, Response, or Notification Message, but not a Data Message. NOTE: The terms 'Command', 'Response', and 'Notification', as used in this document, mean the same as 'Command Message', 'Response Message', and 'Notification Message'.

**Correct Frame**
A frame without Transmission Error.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[T2T]`, `[T3T]`, `[T4T]`

**Cyclic Redundancy Check (CRC)**
A checksum appended within the data segment before transmission and verified afterward by the recipient to detect Transmission Errors.
References: `[NCI]`, `[DIGITAL]`

**Data Link Connection**
A unique combination of source and destination Service Access Point addresses used for numbered information transfer.
References: `[LLCP]`, `[PHDC]`

**Data Message**
A message containing data carried over a Logical Connection.

**Destination Type**
Identifies an entity (NFCC, NFCEE, or Remote NFC Endpoint) for which a Dynamic Logical Connection is intended.

**Device Host (DH)**
An Execution Environment responsible for the overall management of the NFC Forum Device and any peripherals. This includes the management (e.g., initialization, configuration, power management, etc.) of the NFC Controller peripheral.

**Device Information**
Attributes describing information for a particular device.

**DH-NFCEE**
An NFCEE residing on or connected to the DH. There is logically only one DH-NFCEE, but it might be composed of more than one environment (for example, an environment on the DH and an environment on a peripheral connected to the DH). The manner in which the DH manages the DH-NFCEE is implementation-specific.

**Dynamic Logical Connection**
A Logical Connection that is created and closed as needed.

**Extended Inquiry Response (Bluetooth SIG)**
A response message providing information about the local Bluetooth device sent in response to an Inquiry from remote Bluetooth devices. Defined in `[BLUETOOTH_CORE]`.

**Extended Memory**
Offers up to 65536 Blocks (n <= 65535) addressed by two bytes.

**File identifier**
Data element (two bytes) used to address a file.

**Foreign Object**
Any metallic object or tag, excluding Wireless Charging Listeners (WLC-Ls), that can be heated or be damaged when exposed to a radio frequency (RF) field in which the field strength exceeds `Vov,max`. For example: a contactless legacy tag or a metallic object such as coin or paperclip.

**Greedy Collection**
Temporary storage for information collected as part of the Activity and used during processing.

**Handover Mediator**
An NFC Forum Device that is currently intending to facilitate connection handover between two other NFC-enabled devices.

**Handover Requester**
An NFC Forum Device that begins the Handover Protocol by issuing a Handover Request Message to another NFC Forum Device.

**Handover Selector**
An NFC Forum Device that constructs and replies to a Handover Select Message as a result of a previously received Handover Request Message, or an NFC Tag Device that provides a pre-set Handover Select Message for reading.

**HCI Network**
A Network as defined in `[ETSI_102622]`, consisting of a host controller and one or more hosts.

**HCI-NFCEE**
A specific type of NFCEE that is connected via the NFCC HCI Network, as described in `[ETSI_102622]`.

**Identity Attribute**
A type-length-value block in a Device Internet Protocol Identity Record that specifies an attribute.

**IEEE Agent**
A software component that uses the ISO/IEEE 11073-20601 Optimized Exchange Protocol to communicate with an IEEE Manager.

**IEEE APDU**
IEEE APDUs are Application Protocol Data Units defined in `[IEEE-20601]` that are exchanged between an IEEE Agent and IEEE Manager.

**IEEE Manager**
A software component that uses the ISO/IEEE 11073-20601 Optimized Exchange Protocol to communicate with an IEEE Agent.

**Initial FOD**
Initial Foreign Object Detection (iFOD) is used before entering Wireless Power Transfer (WPT) to detect foreign objects (FOs) that cannot be detected by the NFC Polling FOD.

**Initial NDEF message**
An NDEF message provided in the Service Ready state by the NFC Tag Device that supports the Tag NDEF Exchange Protocol and announces its supported Services.
References: `[CH]`, `[TNEP]`

**Initialization**
Initialization is the first step in a Poll Profile. It sets the configuration parameters of the Activity to their initial values.

**Initiator**
Role of a Poller when it has gone through a number of Activities. In this mode, the NFC Forum Device communicates using the `NFC-DEP` Protocol.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`

**ISO-DEP Protocol**
The half-duplex block transmission protocol as defined in `[DIGITAL]`.
References: `[ACTIVITY]`, `[NCI]`, `[PROFILES]`, `[T4T]`

**ISO-DEP Protocol (DIGITAL)**
Half-duplex block transmission protocol defined in Section 16 and based on `[ISO/IEC_14443]` and `[EMV_CLESS]`.

**Joint Initial FOD**
Joint initial Foreign Object Detection (JiFOD) requires both a Wireless Charging Poller device (WLC-P) and a Wireless Charging Listener device (WLC-L) to agree on a specific initial Foreign Object Detection (iFOD) method. It also implies an agreed time interval prior to the Wireless Power Transfer (WPT) in which the JiFOD is performed.

**LE legacy pairing**
Bluetooth Low Energy (LE) device pairing as defined in Bluetooth Core Specification Version 4.0 and 4.1.

**LE Secure Connections pairing**
Bluetooth Low Energy (LE) device pairing introduced in Bluetooth Core Specification Version 4.2 which uses different security algorithms compared to LE legacy pairing.

**Link Maximum Information Unit (MIU)**
The maximum number of octets in the Information field of any possible Logical Link Control (LLC) Protocol Data Unit.

**Listen Frame**
A frame sent by a Listener.

**Listen Mode**
The mode of an NFC Forum Device where it receives Commands and sends Responses.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`, `[TxT]`, `[WLC]`

**Listen Mode (NCI)**
The mode of an NFC Forum Device in which it receives RF commands and sends RF responses as defined in `[DIGITAL]`.

**Listen Profile**
A set of Listen Mode configuration parameter values and device response rules that together enable the NFC Forum Device in Listen Mode to operate as either a P2P Target or as a Card Emulator for one of the defined Tag Platforms.

**Listener**
An NFC Forum Device in Listen Mode.
References: `[ACTIVITY]`, `[ANALOG]`, `[NCI]`, `[PROFILES]`, `[TxT]`

**Little Endian**
A method of recording or transmitting numerical data of at least two bytes, with the lowest byte placed at the beginning.
References: `[NCI]`, `[T3T]`

**LLCP Link**
The reliable communication channel between the local and the remote Logical Link Control (LLC) that provides the transport for all data link connections and logical data links.

**Ln**
Length of the NDEF data in bytes.

**Local LLC**
The Logical Link Control (LLC) component running on the local device.

**Logical Connection**
A communication channel between the Device Host (DH) and the NFC Controller (NFCC) that is used for data communication toward the NFCC itself, an NFCEE or a Remote NFC Endpoint.

**Logical Data Link**
A combination of source and destination Service Access Point addresses used for unnumbered information transfer.

**Lower Level**
Term used in `[DIGITAL]` to mean V2 for `NFC-A`.

**Maximum Information Unit (MIU)**
The maximum length of the information field in a single Logical Link Control (LLC) Protocol Data Unit (PDU).

**Mediated Handover**
The exchange of NDEF messages that allows a Handover Mediator to facilitate connection handover between two other NFC-enabled devices.

**Message**
A generic term for a Command, Response, Notification, or Data object communicated between the DH and NFCC.

**Modulation Index**
The modulation index of an amplitude modulated signal.

**Money Transfer Information**
A block of information that might be carried in the Money Transfer Request Message or Money Transfer Response Message. This information can include items such as Account Type and Payment Account, Payment Application Identifier, payment role (i.e., payer or payee), and Transaction Amount.

**Money Transfer Method Record**
An NFC Data Exchange Format (NDEF) record used to describe a single set of Money Transfer Information options for a money transfer transaction.

**Money Transfer Method Type**
Money Transfer Method Type identifies the type of the Money Transfer Information, it includes an Account Type, and depending on the value of Account Type, it also includes a Payment Application Identifier if the Account Type is `PAYMENT_APP_ACCOUNT_TYPE` or it could optionally include a bank identifier if the Account Type is `BANK_ACCOUNT_TYPE`.

**Money Transfer Protocol**
A procedure for transferring money over the NFC communications medium.

**Money Transfer Request Message**
A message that can only be sent by a Money Transfer Requester to a Money Transfer Selector. This message is sent asynchronously and typically contains at least one block of Money Transfer Information.

**Money Transfer Requester**
A role of an NFC Forum Device that begins the NFC Money Transfer Protocol by sending a Money Transfer Request Message to another NFC Forum Device.

**Money Transfer Response Message**
A message that is only sent by a Money Transfer Selector in response to each Money Transfer Request Message received from the Money Transfer Requester. It is sent asynchronously and might contain at least one block of Money Transfer Information.

**Money Transfer Selector**
An NFC Forum Device that constructs and replies with a Money Transfer Response Message as a result of a previously received Money Transfer Request Message, or an NFC Tag Device that provides a pre-set Money Transfer Response Message for reading.

**Money Transfer Transaction Request**
A specific message to a payment server that corresponds to the selected payment application, providing the necessary information (e.g. Payment Account, Transaction Amount, role of payer or payee, and other possibly related information) for the payment server to process the money transfer transaction.

**Nbc**
The number of Blocks used by the NDEF data stored on the Type 3 Tag.

**Nbr**
The number of Blocks that can be read by the Check Command at one time.

**Nbw**
The number of Blocks that can be written by the Update Command at one time.

**NCI**
The logical interface between a Device Host (DH) and an NFC Controller (NFCC).

**NCI Core**
The basic NCI functionality between the Device Host (DH) and NFC Controller (NFCC).

**NCI Transport**
The physical connection (e.g., SPI, I2C, UART, USB, etc.) and any associated link level protocol between the DH and NFCC. Each supported NCI Transport has a transport mapping that defines the characteristics of the NCI Transport. An NCI Transport provides the ability to reliably transfer data without intimate knowledge of the data being transferred. The NCI specification defines multiple transport mappings.

**NDEF Application**
The logical, higher-layer application on an NFC Forum Device using NDEF to format information for exchange with other NFC Forum Devices.
References: `[CH]`, `[CPUX]`, `[NDEF]`, `[RTD]`, `[RTD_DI]`, `[RTD_SP]`, `[RTD_TEXT]`, `[RTD_URI]`

**NDEF Generator**
An entity or module that encapsulates application-defined payloads within NDEF.
References: `[CH]`, `[NDEF]`, `[RTD]`, `[RTD_VERB]`

**NDEF Message**
The basic message construct defined by the NFC Data Exchange Format Specification. An NDEF Message contains one or more NDEF Records.
References: `[NCI]`, `[NDEF]`, `[NMT]`, `[RTD]`, `[RTD_DI]`, `[RTD_SIG]`, `[RTD_SP]`, `[RTD_TEXT]`, `[RTD_URI]`, `[RTD_VERB]`, `[TNEP]`, `[TxT]`, `[WLC]`

**NDEF-NFCEE**
An NFCEE configured to emulate an NFC Tag Device. An NDEF-NFCEE always stores an NDEF Message, which might be empty, as defined in `[NDEF]`.

**NDEF Parser**
An entity or module that parses NDEF Messages and hands off the payloads to an NDEF Application.
References: `[CH]`, `[NDEF]`, `[RTD]`, `[RTD_DI]`

**NDEF Payload**
The application data carried in an NDEF Record.
References: `[CH]`, `[CPUX]`, `[NDEF]`, `[RTD]`, `[RTD_DI]`, `[RTD_SP]`, `[RTD_TEXT]`, `[RTD_URI]`, `[TNEP]`, `[WLC]`

**NDEF Payload Identifier**
An optional Uniform Resource Identifier (URI) that can be used to identify a payload.

**NDEF Payload Length**
The size of the payload in a single NDEF Record indicated as the number of octets.
References: `[CH]`, `[NDEF]`, `[RTD_SP]`, `[RTD_TEXT]`, `[RTD_URI]`

**NDEF Payload Type**
An identifier that indicates the type of the payload.
References: `[CH]`, `[CPUX]`, `[NDEF]`, `[RTD_TEXT]`, `[RTD_URI]`, `[TNEP]`

**NDEF Record**
An NDEF Record contains a payload described by a type, a length, and an optional identifier.
References: `[CH]`, `[CPUX]`, `[NDEF]`, `[NMT]`, `[RTD]`, `[RTD_DI]`, `[RTD_SIG]`, `[RTD_SP]`, `[RTD_TEXT]`, `[RTD_URI]`, `[RTD_VERB]`, `[TNEP]`, `[TxT]`, `[WLC]`

**NDEF Record Chunk**
An NDEF Record that contains a chunk of a payload rather than a full payload.

**NDEF Short Record**
An NDEF Record allowing payloads or chunks of up to 255 bytes to be carried.
References: `[NDEF]`, `[RTD_URI]`

**NDEF Tag application**
An application with AID `D2760000850101h` that contains all information related to storing and retrieving the NDEF Message.

**Negotiated Handover**
An exchange of NFC Data Exchange Format (NDEF) messages that allows two NFC Forum Devices to agree on a set of alternative carrier(s) to be used for further data exchange.

**Negotiated Money Transfer**
A money transfer process in which both NFC Forum Devices communicate by NFC Forum Peer Mode.

**Negotiated WLC Control Protocol**
A variant of the Wireless Charging (WLC) Control Protocol which uses the Wireless Charging Capability (`WLC_CAP`) message to inform the Wireless Charging Poller device (WLC-P) about the Wireless Charging Listener device (WLC-L) capabilities and uses the `WLCP_INFO` and `WLCL_CTL` messages to negotiate the parameters for the next Wireless Power Transfer (WPT) phase.

**NFC Card Emulation Device**
An NFC Forum Device operating in Card Emulation mode.

**NFC Controller (NFCC)**
The entity responsible for the transmission of data via NFC. The NFC Controller has a connection to the Device Host (DH) and might have connections to additional NFC Execution Environments (NFCEEs). Those connections are out of scope of this specification, but the impacts to the NCI are in scope.

**NFC Execution Environment (NFCEE)**
An environment, in which NFC applications are executed. The NFCEE is either built into the NFCC or connected to the NFCC. The NFCEE might be included in entities with various form factors, some of which can be removable or replaceable.

**NFC Forum Device**
A device that supports at least one communication protocol for at least one communication mode defined by the NFC Forum specifications. Currently the following NFC Forum Devices are defined: NFC Universal Device, NFC Tag Device and NFC Reader Device.
References: `[ACTIVITY]`, `[ANALOG]`, `[BTSSP]`, `[CH]`, `[DIGITAL]`, `[NAP]`, `[NCI]`, `[NDEF]`, `[NMT]`, `[PROFILES]`, `[RTD]`, `[RTD_DI]`, `[RTD_SIG]`, `[RTD_TEXT]`, `[TNEP]`, `[TxT]`

**NFC Forum Reference Equipment**
A set of NFC Forum Reference Poller and NFC Forum Reference Listener devices in conjunction with which the RF characteristics of this specification are valid.

**NFC Forum Tag**
A contactless tag or (smart) card supporting NDEF.
References: `[ACTIVITY]`, `[ANALOG]`, `[BTSSP]`, `[CH]`, `[CPUX]`, `[PROFILES]`, `[RTD]`, `[RTD_SP]`, `[T3T]`, `[WLC]`

**NFC Link Establishment**
Process to establish an NFC communication link.

**NFC Mobile Device**
An NFC Forum Device in a mobile form factor.

**NFC Polling FOD**
Mechanism to detect Foreign Objects (FOs) during NFC Link Establishment.

**NFC Reader Device**
An NFC Forum Device that supports Reader/Writer mode.

**NFC Tag Device**
An NFC Forum Device that operates as a tag.

**NFC Universal Device**
An NFC Forum Device that supports all NFC communication modes.

**NFC Wireless Charging Device**
An NFC Forum Device with wireless charging capability.

**NFC-DEP Initiator**
The role of an NFC Forum Device reached when the Poller has gone through a number of Activities. In this mode, the NFC Forum Device communicates using the `NFC-DEP` Protocol. See `[DIGITAL]`.

**NFC-DEP Protocol**
The half-duplex block transmission protocol as defined in `[DIGITAL]`.
References: `[ACTIVITY]`, `[ANALOG]`, `[LLCP]`, `[NCI]`, `[PROFILES]`

**NFC-DEP Protocol (DIGITAL)**
Half-duplex block transmission protocol defined in Section 17 and based on `[ISO/IEC_18092]`.

**NFC-DEP Target**
Role of an NFC Forum Device reached when the Listener has gone through a number of Activities. In this mode, the NFC Forum Device communicates using the `NFC-DEP` Protocol.
References: `[NCI]`, `[WLC]`

**NFCEE Discovery Process**
Functionality that allows detection of NFCEEs that are physically connected to the NFCC.

**NFCEE Interface**
A logical entity on the NFCC that communicates with the DH on one side and an NFCEE on the other side.

**NFCEE Protocol**
A protocol used in the communication between the NFCC and an NFCEE.

**NFCIDx**
The identifiers `NFCID0`, `NFCID1`, `NFCID2`, `NFCID3` and `UID` for `NFC-B`, `NFC-A`, `NFC-F`, `NFC-DEP` and `NFC-V` respectively. Identifiers subsumed under the term NFCIDx always belong to the same Technology.

**Nibble**
Four bits, half of a byte.
References: `[T2T]`, `[TNEP]`

**NmaxB**
Maximum number of Blocks available for NDEF data on a Type 3 Tag.

**No Remote Field Sensed**
A condition that indicates the absence of the Remote Field for a certain time.
References: `[ACTIVITY]`, `[ANALOG]`, `[T3T]`, `[WLC]`

**Notification Message**
A message that can only be sent by an NFCC to the DH. It is sent asynchronously and typically contains informational parameters.

**Operating Field**
The radio frequency field created by the NFC Forum Device.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`, `[TNEP]`, `[TxT]`

**Operating Field (WLC)**
The radio frequency field created by the NFC Forum Device or Reference Wireless Charging Poller (WLC-P).

**Operating Field Off**
A condition of the Operating Field when the field strength is below a well-defined threshold.
References: `[ACTIVITY]`, `[ANALOG]`, `[PROFILES]`, `[WLC]`

**Operating Field On**
A condition of the Operating Field when the field strength is equal to or higher than a well-defined threshold for a minimum period of time.
References: `[ACTIVITY]`, `[ANALOG]`, `[WLC]`

**Operating Volume**
The three-dimensional space, as defined by the NFC Forum, in which an NFC Forum Device in Poll Mode can communicate with an NFC Forum Device in Listen Mode.
References: `[DIGITAL]`, `[ANALOG]`

**OTHER**
A Protocol Error or Transmission Error.
References: `[ACTIVITY]`, `[T3T]`

**Out-of-Band (Bluetooth SIG)**
Communication that belongs to but occurs outside of an intended communication channel or method. In this document, "out-of-band" refers to data transmission over NFC for the purpose of pairing devices using Bluetooth SSP and discovering Bluetooth services.

**Overlap Service**
A Service that shares the same Blocks with another Service.

**Packet**
A structure that is used to transmit a Message over the NCI Transport. There are both Control Packets (for transporting Control Messages) and Data Packets (for transporting Data Messages).

**Passive Communication Mode**
A communication mode in which one device generates an Operating Field and sends Commands to a second device. To respond, this second device uses load modulation -- that is, it does not generate an Operating Field but it draws power from a Remote Field.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[NCI]`, `[PROFILES]`

**Payment Account**
Either an account of a payer that can be used to pay money or an account of a payee that can be used to receive money. This account could be a payment application account, a bank account, or another specified type of account.

**Payment Application Determination Process**
A process to determine the corresponding payment application to be used for the money transfer transaction when one or more Money Transfer Method Records are matched.

**Payment Application Identifier**
A unique identifier that can be used to identify a specific payment application.

**Peer**
A role either equal to the role of an Initiator or to the role of a Target.
References: `[ACTIVITY]`, `[DIGITAL]`, `[PHDC]`

**Peer Mode**
NFC operation mode using an LLCP Link to exchange data between an Initiator and Target.
References: `[CH]`, `[PHDC]`

**PHDC Agent**
A software component that communicates with a remote PHDC Manager to allow a local IEEE Agent to exchange data with a remote IEEE Manager.

**PHDC Manager**
A software component that communicates with a remote PHDC Agent to allow a local IEEE Manager to exchange data with a remote IEEE Agent.

**PHD Message**
A PHD Message is an NDEF Message that starts with a PHD Record and is exchanged between a PHDC Tag Agent and a PHDC Manager in NFC Forum Reader/Writer operation mode.

**PHDC PDU**
PHDC PDUs are Protocol Data Units that are exchanged between a PHDC Agent and a PHDC Manager in NFC Forum Peer mode of operation.

**PHDC Peer Agent**
A PHDC Agent that communicates with a remote PHDC Manager in NFC Forum Peer mode.

**PHDC Tag Agent**
A PHDC Agent that communicates with a remote PHDC Manager in NFC Forum Reader/Writer mode.

**PMm**
Manufacturer Parameter that is pre-configured by the Type 3 Tag manufacturer.

**Poll Command**
A Command to probe for Listeners:
- `ALL_REQ` Command or `SENS_REQ` Command for `NFC-A`
- `ALLB_REQ` Command or `SENSB_REQ` Command for `NFC-B`
- `SENSF_REQ` Command for `NFC-F`
- `INVENTORY_REQ` Command for `NFC-V`
- `ATR_REQ` Command for `NFC-ACM`

References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`

**Poll Frame**
A frame sent by an NFC Forum Device in Poll Mode.

**Poll Mode**
The mode of an NFC Forum Device where it sends Commands and receives Responses.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PHDC]`, `[PROFILES]`, `[TNEP]`, `[TxT]`, `[WLC]`

**Poll Mode (NCI)**
The mode of an NFC Forum Device in which it sends RF commands and receives RF responses, as defined in `[DIGITAL]`.

**Poll Profile**
The combination of a Resolution Process managing a set of Activities, an Initialization that chooses a set of values as Configuration Parameters, and Clean-up.

**Poller**
An NFC Forum Device in Poll Mode.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[NCI]`, `[PHDC]`, `[PROFILES]`, `[TNEP]`, `[TxT]`

**Profile**
A set of definitions that determines the behavior of the NFC Forum Device in either Poll Mode (Poll Profile) or Listen Mode (Listen Profile).

**Proprietary Command**
Any Command from one of the NFC technologies of which the meaning is outside of the scope of this specification.
References: `[ACTIVITY]`, `[T2T]`, `[T3T]`

**Proprietary Technology**
Any technology of which the Command(s) used in the Technology Detection Activity do(es) not move the NFC Forum Device (in Listen Mode) out of the IDLE State.

**Protocol Data Unit (PDU)**
The sequence of contiguous octets delivered as a unit to the adjacent lower layer or received as a unit from the adjacent lower layer.

**Protocol Error**
A Semantic Error or Syntax Error.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[TxT]`

**R/W_Vno**
Mapping Version number implemented in the NFC Forum Device.

**Read-Alike Command**
Any Command that does not change the persistent state of the Type 5 Tag.
References: `[DIGITAL]`, `[T5T]`

**Reader/Writer**
Role of a Poller when it has gone through a number of Activities. In this mode the Poller communicates with Type 2 Tags, Type 3 Tags, Type 4 Tags or Type 5 Tags.
References: `[ACTIVITY]`, `[ANALOG]`, `[CH]`, `[DIGITAL]`, `[PHDC]`, `[PROFILES]`, `[RTD_VERB]`, `[TNEP]`, `[TxT]`, `[WLC]`

**Reader/Writer Mode**
NFC operation mode using a communication link between a Reader/Writer and a Card Emulator.
References: `[CH]`, `[PHDC]`, `[TNEP]`

**Reference Listener**
Part of the NFC Forum Reference Equipment employed to evaluate RF characteristics of Pollers.

**Reference Poller**
Part of the NFC Forum Reference Equipment employed to evaluate RF characteristics of Listeners.

**Reference WLC-L**
The part of the NFC Forum Reference Equipment employed to evaluate the radio frequency (RF), power and digital characteristics of Wireless Charging Pollers (WLC-Ps).

**Reference WLC-P**
The part of the NFC Forum Reference Equipment employed to evaluate the radio frequency (RF), power and digital characteristics of Wireless Charging Listeners (WLC-Ls).

**Regular Memory**
Offers up to 256 blocks (n <= 255) addressed by one byte.

**Remote Field**
The radio frequency field generated by a remote device and sensed by the NFC Forum Device.
References: `[ACTIVITY]`, `[ANALOG]`, `[NCI]`, `[PROFILES]`, `[T3T]`, `[T4T]`, `[WLC]`

**Remote Field Off**
A condition where the Remote Field is below a certain threshold as defined in `[ANALOG]`.
References: `[ACTIVITY]`, `[WLC]`

**Remote Field On**
A condition of the Remote Field being stable and strong enough to put the NFC Forum Device in a state that it can operate in Passive Communication Mode. Defined in `[ANALOG]`.
References: `[ACTIVITY]`, `[T3T]`, `[T4T]`, `[WLC]`

**Remote LLC**
The LLC component running on the remote device.

**Remote NFC Endpoint**
A remote device, card, or tag, that is connected wirelessly via NFC to the local NFC Forum Device.

**Requestor**
An NFC Forum Device that requests a connection.

**Resolution Process**
The part of the adjacent upper layer managing the Activities. The Resolution Process decides the next Activity to perform and hands over the Parameters needed.

**Resonance Frequency**
The frequency where the imaginary part of the impedance is zero is defined as resonance frequency. At this frequency the phase angle of the impedance is zero.

**Responder**
An NFC Forum Device that responds to a requested connection from another NFC Forum Device.

**Response**
Information sent from one device to another device upon receipt of a Command. The information received by the other device allows it to continue the data exchange.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`, `[TNEP]`, `[TxT]`, `[WLC]`

**Response Message**
Message sent by the NFCC for each Command Message received from the DH. The Response Message might contain status information pertaining to the results of the Command Message.

**Result Record**
A record used in the Money Transfer Response Record to indicate the result of the processing of the most recently received Money Transfer Request Message.

**RF Discovery Process**
Functionality that allows detection of a Remote NFC Endpoint and detection by a Remote NFC Endpoint. The DH can configure the RF Discovery Process, which then runs autonomously within the NFCC.

**RF Interface**
Logical entities that might contain some protocol logic (e.g., an `ISO-DEP` RF Interface or an `NFC-DEP` RF Interface) or might be a transparent conduit (e.g. a Frame RF Interface). The DH can only communicate with a Remote NFC Endpoint via an RF Interface, designated as the "Active RF Interface". The NFCC contains multiple RF Interfaces.

**RF Interface Extension**
Extends the functionality of an RF Interface. An Extension is a defined set of tasks in the NFCC that can be invoked by the DH via NCI Commands. Each RF Interface Extension defines its own behavior. Each RF Interface Extension defines the conditions -- e.g. active RF Interface(s), Protocol(s) and Mode(s) -- under which the RF Interface Extension can be started and stopped. Each RF Interface Extension also defines relationships and conflicts, if any, with other RF Interface Extensions.

**RF Protocol**
A protocol used in the communication between the NFCC and a Remote NFC Endpoint.

**Rwflag**
Shows whether NDEF data on a Type 3 Tag is read-only or whether it can also be written.

**Sector**
Part of the memory consisting of 256 contiguous blocks (1024 bytes or 1 KB).

**Semantic Error**
A Correct Frame with no Syntax Error is received when it is not expected.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[TxT]`

**Service (LLCP)**
The capabilities and features provided to the adjacent upper layer.
References: `[LLCP]`, `[TNEP]`

**Service (T3T)**
A Service groups a set of Blocks and provides access control to those Blocks. A Type 3 Tag can contain more than one Service. Each Service is identified using its Service Code. A Service Code is also required for addressing Blocks in Commands.

**Service Block Count**
The number of Blocks assigned to a Service.

**Service Code**
The value that uniquely identifies each Service.

**Service Code List**
A field in the Check and Update Commands that lists the Service Codes the Commands intend to access.

**Service Code List Order**
A field inside a Block List Element. Its value identifies the Service Code that the Block belongs to by providing the index of the corresponding entry in the Service Code List.

**Service Data Unit (SDU)**
The sequence of contiguous octets received as a unit from the adjacent upper layer or delivered as a unit to the adjacent upper layer.

**Service Discovery Protocol (SDP)**
An application protocol to discover Service Access Point users bound at the Remote LLC.

**Service Parameter Record**
An NDEF record that announces the parameter for a Service.
References: `[CH]`, `[TNEP]`

**Service Ready State**
A state of the NFC Tag Device that supports the Tag NDEF Exchange Protocol and provides the Initial NDEF Message.

**Service Select Message**
An NDEF message that contains a Service Select Record.

**Service Select Record**
An NDEF record that is used to select or deselect a Service.

**Service Selected State**
A state of the NFC Tag Device that supports the Tag NDEF Exchange Protocol when a Service is selected.

**Service User**
The user of a Service provided by the adjacent lower layer.

**Simple Money Transfer**
A money transfer process in which the Money Transfer Selector is an NFC Tag Device.

**State**
A state of the Listener.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`, `[TxT]`

**Static Handover**
Provision of a "Handover Select" message on an NFC Forum Tag that allows a reading NFC Forum Device to select and use alternative carriers for further data exchange.

**Static RF Connection**
A Logical Connection with a fixed Connection Identifier that always exists after NFCC initialization and is never closed. It is used by the DH to communicate with a Remote NFC Endpoint via an active RF Interface.

**Static WLC Control Protocol**
A variant of the WLC Control Protocol in which only the Wireless Charging Capability (`WLC_CAP`) message is used.

**Status Flags**
Fields in some Type 3 Tag Responses which indicate error conditions occurred while executing the corresponding Command.

**Switched Off State**
In this state, the DH power is off, and the NFCC and all connected NFCEEs are powered either by internal battery or external power source. The NFC Forum Device can only act in Listen Mode.

**Switched On State**
In this state, the DH, the NFCC, and all connected NFCEEs are switched on and powered either by internal battery or external power source. The NFC Forum Device can act in both Poll and Listen Modes. NCI is only applicable in the Switched On State.

**Syntax Error**
A Correct Frame is received with invalid content. In this case, the coding of the Command or the block within the frame is not consistent with `[DIGITAL]`.
References: `[ACTIVITY]`, `[ANALOG]`, `[T2T]`, `[T3T]`, `[T4T]`

**T4T_Vno**
Mapping version number implemented in the Type 4 Tag.

**Target**
Role of a Listener when it has gone through a number of States. In this mode, the NFC Forum Device communicates using the `NFC-DEP` Protocol.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`

**Technology**
A group of transmission parameters defined by the NFC Forum specifications that make a complete communication protocol. A non-exhaustive list of transmission parameters is: RF carrier, communication mode, bit rate, modulation scheme, bit-level coding, frame format, protocol, and command set. NFC Forum defines four groups and therefore four Technologies: `NFC-A`, `NFC-B`, `NFC-F` and `NFC-V`. The four Technologies use the same RF carrier (13.56 MHz). Each Technology uses its own modulation scheme, bit-level coding, and frame format, but can have the same protocol and Command set.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`, `[T2T]`, `[T3T]`, `[T5T]`

**Technology Subset**
A legacy platform supporting a subset of a Technology. A Technology Subset supports at least the Poll Command of the Technology. The Technology Subsets are:
- Type 2 Tag Platform, which uses a particular subset of `NFC-A`, including anti-collision
- Type 3 Tag Platform, which uses a particular subset of `NFC-F`
- Type 4 Tag Platform, which uses a particular subset of `NFC-A` or `NFC-B`, including anti-collision
- Type 5 Tag Platform, which uses a particular subset of `NFC-V`, including anti-collision

References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[PROFILES]`, `[T2T]`, `[T3T]`, `[T5T]`, `[TNEP]`

**Timeout Error**
No Response has been received within the Response Waiting Time (RWT). See `[DIGITAL]`.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[T2T]`, `[T3T]`

**TNEP Status Message**
An NDEF Message that contains a Tag NDEF Exchange Protocol Status Record.

**TNEP Status Record**
An NDEF Record that describes the actual state of the Tag NDEF Exchange Protocol communication.

**Transaction Amount**
The amount of money, in a given currency type, to be paid in a money transfer transaction.

**Transmission Error**
An incorrect frame is received. In this case, the signal modulation, the bit coding, the frame format, the timing, or the checksum is not as specified with `[DIGITAL]`.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[T2T]`, `[T3T]`

**Transport connect indication**
The Indication that is received by IEEE Agent or IEEE Manager from PHDC Agent or PHDC Manager once the NFC Communication link is established.

**Transport disconnect indication**
The Indication that is received by IEEE Agent or IEEE Manager from PHDC Agent or PHDC Manager once the NFC Communication link is terminated.

**Type 2 Tag**
Role of a Listener when it has gone through a number of States. In this mode, the Listener supports the execution of Type 2 Tag Commands to read or write NDEF.

**Type 2 Tag Platform**
A legacy platform supporting a subset of a Technology (also called Technology Subset). Type 2 Tag Platform uses a particular subset of NFC Type A technology including anti-collision. For more information, see `[DIGITAL]`.

**Type 3 Tag**
Role of a Listener when it has gone through a number of States. In this mode, the Listener supports the execution of Type 3 Tag commands to read or write NDEF.

**Type 3 Tag Platform**
A legacy platform supporting a subset of a Technology (also called Technology Subset). Type 3 Tag Platform uses a particular subset of NFC Type F technology including anti-collision. For more information, see `[DIGITAL]`.

**Type 4 Tag**
Role of a Listener when it has gone through a number of States. In this mode the Listener supports the execution of Type 4 Tag Commands to read or write NDEF Messages.

**Type 4 Tag Platform**
A legacy platform supporting a subset of a Technology (also called Technology Subset), which uses a particular subset of NFC Type A technology or NFC Type B technology, including anti-collision. For more information, see `[DIGITAL]`.

**Type 5 Tag**
Role of a Listener when it has gone through a number of States. In this mode, the Listener supports the execution of Type 5 Tag commands to read or write NDEF.

**Type 5 Tag Area**
Area that is allocated for storing the NDEF Message. The size is declared in the Capability Container (CC) area.

**Type 5 Tag Platform**
A legacy platform supporting a subset of a Technology (also called Technology Subset). Type 5 Tag platform uses a particular subset of NFC Type V technology including anti-collision. For more information, see `[DIGITAL]`.

**Type X Tag**
A contactless tag or smart card that supports NDEF and can be accessed by a device that implements the tag operation defined in the tag specifications. NOTE: "X" must be replaced by "2", "3", "4" or "5".

**Type-Length-Value (TLV) (LLCP)**
A coding method for parameters in which the Type field specifies the parameter type, the Length field specifies the length of the parameter value, and the Value field contains the actual parameter value octets.

**Type-Length-Value Element**
A method of encoding optional information "elements" where each element has a different type, and some types are not fixed length (such as text strings). The value is prefixed with a type field and a length field, both of which have a fixed length.

**UICC**
A Smart Card that conforms to the specifications written and maintained by the TC ETSI Smart Card Platform. It is a platform to resident applications (e.g., USIM, CSIM, ISIM, banking, transport, etc.).

**Unmodulated Carrier**
A condition of the Operating Field with no modulation present. For the purposes of this specification an unmodulated carrier is defined as one with no discernible, detectable or measurable modulation.

**Unmodulated Carrier (ACTIVITY)**
A condition of the Operating Field with no modulation present. Defined in `[ANALOG]`.

**User Application**
See NDEF Application.
References: `[NDEF]`, `[RTD]`

**USI WLC Reader Device**
A USI Wireless Charging Reader Device.

**Valid Block, Valid PDU**
A block or PDU without Protocol Error within a Correct Frame.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`

**Valid Command, Valid Response**
A Command or Response without Protocol Error within a Correct Frame.
References: `[ACTIVITY]`, `[ANALOG]`, `[DIGITAL]`, `[TxT]`

**Verb**
A capability for action and interaction.
References: `[RTD_VERB]`

**Wireless Charging Control**
A process performed using NFC communication methods as defined by the NFC Forum, to control the wireless power delivery between a Wireless Charging Poller (WLC-P) and a Wireless Charging Listener (WLC-L).

**Wireless Charging Listener**
An NFC Forum Device having NFC Wireless Charging capability, which allows such device to receive power from a Wireless Charging Poller (WLC-P).

**Wireless Charging Operating Volume**
The three-dimensional space, as defined by the NFC Forum, in which a Wireless Charging Poller can communicate with and charge a Wireless Charging Listener.

**Wireless Charging Poller**
An NFC Forum Device having NFC Wireless Charging capability, which allows such device to perform Wireless Power Transfer (WPT) to a Wireless Charging Listener (WLC-L).

**Wireless Charging Technology**
General term referring to any wireless charging technology existing in the market today or in the future, including the NFC Wireless Charging.

**Wireless Power Transfer**
A process during which power is wirelessly transferred from a Wireless Charging Poller (WLC-P) to a Wireless Charging Listener (WLC-L).

**WLC Control Protocol**
The protocol used to control the Wireless Power Transfer (WPT) between a Wireless Charging Poller (WLC-P) and a Wireless Charging Listener (WLC-L). The Wireless Charging Control Protocol exists in two variants: the Static WLC Control Protocol and the Negotiated WLC Control Protocol.

**WLC Protocol Error**
Wireless Charging (WLC) Semantic Error: A correct WLC record is received when it is not expected. WLC Syntax Error: An NFC Data Exchange Format (NDEF) record is received with invalid content.

**WLC Reader Device**
A Wireless Charging Reader Device.

**WLC Tag Device**
A Wireless Charging Tag Device.

**WPC Ki Reader Device**
A WPC Ki standard Reader Device.

**WPC Ki Receiver Device**
A WPC Ki standard Receiver Device.

**Write Alike Command**
Any Command that both changes the persistent state of the Type 5 Tag Platform and allows a long response time. For more information, see `[DIGITAL]`.
References: `[DIGITAL]`, `[T5T]`

**WriteFlag**
A Flag in the Attribute Information that indicates whether a previous NDEF write procedure has finished or not.

## Abbreviations

| Abbreviation | Full Form |
|---|---|
| A2DP | Advanced Audio Distribution Profile |
| AAR | Android Application Record |
| ABM | Asynchronous Balanced Mode |
| ac | Alternative Carrier |
| AD | Advertising and Scan Response Data |
| ADC | Application Data Coding |
| AES | Advanced Encryption Standard |
| AES_CCM | Advanced Encryption Standard Cipher Block Chaining-Message Authentication Code |
| AES_CMAC | Advanced Encryption Standard Cipher-based Message Authentication Code |
| AFI | Application Family Identifier |
| AGF | Aggregated Frame |
| AID | Application Identifier |
| AID_NDEF | Application ID of NDEF Tag application, value `D2760000850101h` |
| ALL_REQ | ALL NFC-A REQuest |
| ALLB_REQ (AFI, N1) | ALL NFC-B REQuest with matching AFI and N equal to 1 |
| ALLB_REQ (AFI, N>) | ALL NFC-B REQuest with matching AFI and N greater than 1 |
| ALLB_REQ (nAFI) | ALL NFC-B REQuest with not matching AFI |
| AM | Amplitude Modulation |
| AMS | Address Mode Selector |
| ANTICOLL | ANTICOLLision |
| APDU | Application Protocol Data Unit |
| API | Application Programming Interface |
| ASK | Amplitude Shift Keying |
| ATN | Attention |
| ATR_REQ | Attribute Request |
| ATR_RES | Attribute Response |
| ATS | Answer to Select |
| ATTRIB | Attribute |
| BCC | NFCID1 CLn check byte for NFC-A |
| bd | Bit Duration |
| BD_ADDR | Bluetooth Device Address |
| bFOD | Background Foreign Object Detection |
| BI | Bonding Identifier |
| BITR | BIT Rate |
| BLEN | Block Length |
| Bno | Block Number |
| BOM | Unicode Byte Order Mark |
| BOM | Bill of Materials |
| BR | Basic Rate |
| BPSK | Binary Phase Shift Keying |
| C-APDU | Command APDU |
| CA | Certificate Authority |
| CC | Connection Complete |
| CC | Capability Container |
| CC-File | Capability Container file |
| CCM | Counter with CBC-MAC |
| CF | Chunk Flag |
| CLn | Cascade Level n (1 <= n <= 3) |
| CMAC | Cipher-based Message Authentication Code |
| CMD | CoMmanD |
| CMR | Common Mode Rejection |
| CoD | Class of Device |
| COLL | COLLision |
| Conn ID | Connection Identifier |
| CONNECT | Connect |
| CPS | Carrier Power State |
| CRC | Cyclic Redundancy Check |
| CRC_A | CRC error detection code for NFC-A |
| CRC_B | CRC error detection code for NFC-B |
| CRC_F | CRC error detection code for NFC-F |
| CRC_V | CRC error detection code for NFC-V |
| CRLF | Carriage Return - Line Feed |
| CSN | Connect with Service Name |
| CT | Cascade Tag |
| CTF | Carrier Type Format |
| CUP | CHECK Command or UPDATE Command or Proprietary Command for the Type 3 Tag Platform |
| DA | Device Activation |
| DC | Direct Current |
| DD | Device Deactivation |
| DDO | Discretionary Data Object (see `[ISO/IEC_7816-4]`) |
| DE | Data Exchange |
| DECL | DECLared |
| DEP | Data Exchange Protocol |
| DEP_REQ | Data Exchange Protocol Request |
| DEP_RES | Data Exchange Protocol Response |
| DF | Dedicated File |
| DH | Device Host |
| DID | Device Identification Number |
| DISC | Disconnect |
| DLISTEN->POLL | Divisor for communication direction Listen to Poll |
| DM | Disconnected Mode |
| DNS-SD | DNS Based Service Discovery [RFC6763] |
| DPC | Data Protection Class |
| DPOLL->LISTEN | Divisor for communication direction Poll to Listen |
| DPS | Data Protection Setup |
| DRI | Data rate Received by Initiator |
| DSA | Digital Signature Algorithm |
| DSAP | Destination Service Access Point |
| DSFID | Data Storage Format Identifier |
| DSI | Data rate Send by Initiator |
| DSL | DeSeLect |
| DUT | Device Under Test |
| DVR | Delta Vov Ratio |
| ECDH | Elliptic Curve Diffie-Hellman |
| ECDSA | Elliptic Curve Digital Signature Algorithm |
| ECPK | Elliptic Curve Public Key |
| EDR | Enhanced Data Rate |
| EF | Elementary File |
| EGT | Extra Guard Time |
| EIR | Extended Inquiry Response |
| EMD | Electro-Magnetic Disturbance |
| EoD | End of Data |
| EoF | End of Frame |
| EoS | End of Sequence |
| EPC | Electronic Product Code |
| fC | Carrier Frequency |
| FDT | Frame Delay Time |
| FID_CC-File | File identifier of CC Files, value `E103h` |
| FO | Frame Options |
| FO | Foreign Object |
| FOD | Foreign Object Detection |
| FRMR | Frame Reject |
| fS | Subcarrier Frequency |
| FSC | Frame Size for proximity Card |
| FSCI | Frame Size for proximity Card Integer |
| FWI | Frame Waiting Time Integer |
| FWT | Frame Waiting Time |
| GB | General Bytes |
| GID | Group Identifier |
| GT | Guard Time |
| HCI | Host Controller Interface |
| HCP | Host Controller Protocol |
| HF | Hands-Free Unit |
| HFP | Hands-Free Profile |
| Hr | Handover Request Message |
| Hs | Handover Select Message |
| HTTPS | HyperText Transfer Protocol Secure |
| I | Information |
| ICV | Integrity Check Value |
| ID | Identifier |
| IEC | International Electrotechnical Commission |
| IEEE | Institute of Electrical and Electronics Engineers |
| IETF | Internet Engineering Task Force |
| iFOD | Initial Foreign Object Detection |
| IL | ID Length |
| IP | Internet Protocol |
| Ipv4 | Internet Protocol Version 4 [RFC791] |
| Ipv6 | Internet Protocol Version 6 [RFC2460] |
| IRI | International Resource Identifier |
| ISO | International Organization for Standardization |
| JiFOD | Joint initial Foreign Object Detection |
| JIS | Japanese Industrial Standard |
| KB | Kilobytes (1024 bytes) |
| kb | Kilobits (1024 bits) |
| LC | Link Connected |
| Lc | Length field |
| LE | Low Energy |
| Le | Length expected |
| LLC | Logical Link Control |
| LLCP | Logical Link Control Protocol |
| LR | Length Reduction |
| LSB | Least Significant Byte |
| lsb | Least Significant Bit |
| LSC | Link Service Class |
| LTO | Link Timeout |
| M | Mandatory |
| MAC | Media Access Control |
| Max | Maximum |
| MB | Message Begin |
| MBL | Maximum Buffer Length |
| MBLI | Maximum Buffer Length Index |
| MC | Message Counter |
| ME | Message End |
| Min | Minimum |
| MIME | Multipurpose Internet Mail Extensions. A standard specifying the format of strongly-typed data transferred over the Internet. Defined in [RFC 2045-2049] |
| MITM | Man In The Middle |
| MIU | Maximum Information Unit |
| MIUX | Maximum Information Unit Extension |
| MLEN | Memory Length |
| MLc | Maximum data size that can be written by the Type 4 Tag in one WRITE Command |
| MLe | Maximum data size that can be read from the Type 4 Tag in one READ Command |
| MRT | Maximum Response Time |
| MRTI | Maximum Response Time Information |
| ms | millisecond |
| MSB | Most Significant Byte |
| msb | Most Significant Bit |
| MT | Message Type |
| MT | Money Transfer |
| MTI | Money Transfer Information |
| MTU | Maximum Transmission Unit |
| N | Number of slots |
| N(R) | Receive Sequence Number |
| N(S) | Send Sequence Number |
| n.a. | Not Applicable |
| NAD | Node Address |
| NB | Number of Blocks |
| NCI | NFC Controller Interface |
| NCR | NAP Configuration Protocol |
| NDEF | NFC Data Exchange Format |
| NFC | Near Field Communication |
| NFC-A | Near Field Communication - Type A |
| NFC-ACM | Near Field Communication - Active Communication Mode (based on either NFC-A or NFC-F) |
| NFC-B | Near Field Communication - Type B |
| NFC-F | Near Field Communication - Type F |
| NFC-V | Near Field Communication - Type V |
| NFC LE | NFC Link Establishment |
| NFCC | NFC Controller |
| NFCEE | NFC Execution Environment |
| NFCID0 | NFC-B identifier (always 4 bytes long) |
| NFCID1 | NFC-A identifier (can be 4, 7, or 10 bytes long) |
| NFCID1 CLn | Contains the portion of the NFCID1 relative to the cascade level n (always 4 bytes long) |
| NFCID2 | NFC-F identifier (always 8 bytes long) |
| NFCID3 | NFC-DEP identifier (always 10 bytes long) |
| NFCIP-1 | Near Field Communication Interface and Protocol as specified in `[ISO/IEC_18092]` |
| NID | Namespace Identifier. Identifies uniquely an URN namespace. See [RFC 2141] |
| NoB | Number of Blocks |
| NoS | Number of Services |
| NRZ-L | Non-Return to Zero (L for Level) |
| NSS | Namespace Specific String. The rest of the URN after the NID. See [RFC 2141] |
| NVM | Non Volatile Memory |
| O | Optional |
| OBEX | Object Exchange |
| ODO | Offset Data Object (see `[ISO/IEC_7816-4]`) |
| OEM | Original Equipment Manufacturer |
| OF | Option Flag |
| OID | Opcode Identifier |
| OOB | Out-of-Band |
| OOK | On-Off Keying |
| OPT | Option |
| OSL | Open, Short, Load |
| P2P | Peer-to-Peer |
| PAT | Passive ACK Timeout |
| PAX | Parameter Exchange |
| PBF | Packet Boundary Flag |
| PCB | Printed Circuit Board |
| PCD | Proximity Coupling Device `[ISO/IEC_14443]` |
| PC(R) | Receive Packet Counter |
| PC(S) | Send Packet Counter |
| PDU | Protocol Data Unit |
| PEND | PENDing |
| PHD | Personal Health Device |
| PHDC | Personal Health Device Communication |
| PICC | Proximity Integrated Circuit Card |
| PIN | Personal Identification Number |
| PKI | Public Key Infrastructure |
| POS | Point of Sale |
| PSL_REQ (A) | Parameter SeLection REQuest with DSI indicating NFC-A |
| PSL_REQ (F) | Parameter SeLection REQuest with DSI indicating NFC-F |
| PTGT | Proprietary Technology Guard Time |
| PTYPE | Protocol Data Unit Type |
| QoS | Quality of Service |
| R | Randomly chosen slot number, NFC-B |
| R-APDU | Response APDU |
| R/W | Reader/Writer |
| RATS | Request for Answer To Select |
| RC | Request Code |
| RD | Request Data |
| REQU | REQUested |
| RF | Radio Frequency |
| RFC | Request For Comments |
| RFU | Reserved for Future Use |
| RLS | ReLeaSe |
| RN | Random Nonce |
| RNR | Receive Not Ready |
| RR | Receive Ready |
| RRDD | Reader-Reader Data Delay |
| RSA | Rivest-Shamir-Adleman encryption algorithm (public key encryption algorithm) |
| RTD | Record Type Definition |
| RTOX | Response Timeout Extension |
| RW | Receive Window |
| RWT | Response Waiting Time |
| SAP | Service Access Point |
| SAR | Segmentation and Reassembly |
| SC | System Code |
| SDD | Single Device Detection |
| SDP | Service Discovery Protocol |
| SDREQ | Service Discovery Request |
| SDRES | Service Discovery Response |
| SDU | Service Data Unit |
| SEL | SELection |
| SENSB_REQ (AFI, N1) | SENS NFC-B REQuest with matching AFI and N equal to 1 |
| SENSB_REQ (AFI, N>) | SENS NFC-B REQuest with matching AFI and N greater than 1 |
| SENSB_REQ (nAFI) | SENS NFC-B REQuest with not matching AFI |
| SFGI | Start-up Frame Guard time Integer |
| SFGT | Start-up Frame Guard Time |
| SHA-256 | Secure Hash Algorithm |
| SIG | Special Interest Group |
| SMA | Subminiature version A (plug) |
| SMS | Select Mode Selector |
| SMS | Short Message Service |
| SN | Service Name |
| SNEP | Simple NDEF Exchange Protocol |
| SNL | Service Name Lookup |
| SNK | Sink |
| SoD | Start of Data |
| SoF | Start of Frame |
| SoS | Start of Sequence |
| SR | Short Record |
| SSAP | Source Service Access Point |
| SSP | Secure Simple Pairing |
| SWIO | Single Wire protocol Input/Output |
| SYMM | Symmetry |
| T2T | Type 2 Tag |
| T3T | Type 3 Tag |
| T4T | Type 4 Tag |
| T5T | Type 5 Tag |
| T5T_Area | Type 5 Tag Area |
| TECH | TECHnology |
| TID | Initial Delay Time |
| TID | Transaction Identifier |
| TK | Temporary Key |
| TLV | Type-Length-Value |
| TNEP | Tag NDEF Exchange Protocol |
| TNF | Type Name Format |
| TO | Timeout |
| TRFW | RF Waiting Time |
| TSN | Time Slot Number |
| UART | Universal Asynchronous Receiver/Transmitter |
| UI | User Interface |
| UI | Unnumbered Information |
| UID | NFC-V Unique Identifier |
| UID | Unique Identifier |
| URI | Uniform Resource Identifier |
| URL | Uniform Resource Locator (a special case of a URI) |
| URN | Uniform Resource Name. A particular type of URI defined in [RFC 8141] |
| UTF-8 | 8-bit Universal Character Set Transformation Format |
| UUID | Universal Unique Identifier [RFC4122] |
| V(R) | Receive State Variable |
| V(RA) | Receive Acknowledgement State Variable |
| V(S) | Send State Variable |
| V(SA) | Send Acknowledgement State Variable |
| VERSION | Version Number |
| VNA | Vector Network Analyzer |
| VNo | Version Number |
| WCC | Wireless Charging Control |
| WCCA | Wireless Charging Control Activation |
| WKS | Well-Known Service List |
| WLC | Wireless Charging |
| WLC_CAP | Wireless Charging Capability |
| WLC-L | Wireless Charging Listener device |
| WLC-P | Wireless Charging Poller device |
| WLC OV | Wireless Charging Operating Volume |
| WLCL_CTL | Wireless Charging Listen Control |
| WLCP_INFO | Wireless Charging Poll Information |
| WLCS | Wireless Charging System |
| WPT | Wireless Power Transfer |
| WT | Waiting Time, parameter to code Response Waiting Time |

## Notations

| Notation | Description |
|---|---|
| `XYh` | Hexadecimal notation. Hexadecimal numbers are represented using the numbers 0-9 and the characters A-F. An "h" is added at the end. The most significant byte (MSB) is shown on the left; the least significant byte (LSB) on the right. Example: `F5h` |
| `xyb` | Binary notation. Binary numbers are represented by strings of the digits 0 and 1, shown with the most significant bit (msb) on the left and the least significant bit (lsb) on the right. A "b" is added at the end. Example: `11110101b` |
| `xy` | Decimal notation. Decimal numbers are represented without any trailing character. Example: `245` |
| `..` | A roundup integer function is expressed by the brackets. Example: 7/8 = 1, 8/8 = 1, 9/8 = 2 |
| Specially Defined Names | Terms defined in the Glossary or other NFC Technical Specification Glossaries are written with initial capital letters. |
| **STATE** | Names of defined States are written in bold all-capital COURIER FONT letters. |
| COMMAND and RESPONSE | The defined Command and Response names are written in non-bold all-capital letters. |
| PARAMETER | Parameter names are written in non-bold all-capital letters. Parameter names start with one of the following prefixes: `CON_` (Configuration Parameters, e.g., `CON_DEVICES_LIMIT_A`), `INT_` (variables used in the Activities, e.g., `INT_COLL_PEND`), `GRE_` (variables used in the Greedy Collection, e.g., `GRE_POLL_A`). |
