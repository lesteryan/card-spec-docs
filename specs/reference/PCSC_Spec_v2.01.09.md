---
title: "PC/SC Interoperability Specification for ICCs and Personal Computer Systems"
standard: PC/SC
version: 2.01.09
publisher: PC/SC Workgroup
topic: Smart card reader interoperability - Part 3 Requirements for PC-Connected Interface Devices
---

# PC/SC Specification Part 3: Requirements for PC-Connected Interface Devices

## Scope

This document discusses requirements for Interface Devices compliant with the Interoperability Specification for ICCs and Personal Computer Systems. Interface Devices are PC-connected peripherals designed to interface to contact cards and/or contactless cards (commonly called ICC smart card "Readers" or "Terminals"). Cards must comply with ISO/IEC 7816 for contact cards and ISO/IEC 14443/15693 for contactless cards.

The term "IFD Subsystem" denotes a PC peripheral subsystem consisting of:

- An Interface Device (IFD), which provides principally the interface for ICCs
- An I/O channel managed by an I/O device driver on the PC side
- PC-hosted IFD handler software, which interfaces with the upper layer of the overall architecture and the low-level I/O device drivers

Architecture layers (top to bottom):
1. ICC-Aware Application
2. ICC Service Provider
3. ICC Resource Manager
4. IFD Handler Interface (scope of Part 3)
5. Handler + I/O Device Driver
6. I/O Channel (PS/2, RS-232, USB)
7. Interface Device
8. ICC

A vendor must fully implement the IFD Subsystem supporting:
- An ICC interface as described in Part 2
- A PC software interface and associated functionality as described in this document

## IFD Subsystem Components

### Interface Device

The Interface Device is a PC peripheral that:
- Interfaces to ICCs as described in Part 2
- Supports bidirectional data communications between ICCs and PC
- Incorporates functionality required to support the IFD Handler interface
- Optionally interfaces additional enhanced capabilities (display, keyboard)

Design recommendations for contact ICCs:
- A landing card or landing contact design
- A microswitch for card detection

The Interface Device should employ a tamper-evident design if it incorporates optional security assurance features (see ISO 13491:1995).

### I/O Channel

This specification is compatible with IFD Subsystems using any available PC I/O channel. The USB interface is likely the best solution for desktop PCs. Alternate designs include:

- PS/2 Keyboard Integrated Interface Device
- Serial Port (RS-232C) interface
- Interface Devices employing custom interface boards
- Parallel Port interfaces
- PC Card-based Interface Devices
- SCSI interfaces

### IFD Handler

The IFD Handler is software running on the PC that implements a standard, hardware-independent and I/O channel-independent interface into the IFD subsystem. It exposes two types of logical devices:

- **Slot logical device**: provides a communication channel with an ICC. For contact card readers, there are as many slot logical devices as ICC slots. For contactless readers, the slot logical channel corresponds to a data link layer channel.
- **Functional logical device**: interfaces the extended capabilities of an IFD (display, keypad), described in Part 9.

Compatible IFD Handlers may be implemented as statically linked libraries, dynamically linked libraries (shared libraries), or device drivers.

## Functionality Requirements

### Mandatory Functionality

#### Common Functionality

**General Operational Characteristics**

The IFD Handler shall only support a single, active, logical connection between a PC-based application and a logical device at any given time. It is not required to support multiple active connections nor manage multiple logical connections and associated command streams.

**Enumeration of Device Capabilities**

The slot logical device shall provide an interface supporting enumeration of functionality using a TLV (tag-length-value) structure.

| Category | Tag | Size | Description |
|----------|-----|------|-------------|
| Vendor Name | `0x0100` | 32 bytes | ASCII string |
| Vendor IFD Type | `0x0101` | 32 bytes | ASCII string |
| Vendor IFD Version | `0x0102` | 4 bytes | `0xMMmmbbbb` (MM=major, mm=minor, bbbb=build) |
| IFD Serial Number | `0x0103` | 32 bytes | ASCII string |
| Channel ID | `0x0110` | 4 bytes | `0xDDDDCCCC` (DDDD=channel type, CCCC=channel number) |
| Protocol | `0x0120` | 4 bytes | `0x00RRPPPP` (PPPP=supported protocol bitmask) |
| Synchronous Protocol Types | `0x0126` | 4 bytes | `0x40RRPPPP` (bitmask: `0x0001`=2-wire, `0x0002`=3-wire, `0x0004`=I2C) |
| Default CLK | `0x0121` | 4 bytes | Default ICC CLK frequency in KHz (e.g. 3580 for 3.58 MHz, 13560 for contactless) |
| Max CLK | `0x0122` | 4 bytes | Maximum supported ICC CLK frequency in KHz |
| Default Data Rate | `0x0123` | 4 bytes | Default ICC I/O data rate in bps |
| Max Data Rate | `0x0124` | 4 bytes | Maximum supported ICC I/O data rate in bps |
| Max IFSD | `0x0125` | 4 bytes | Maximum IFSD supported (at least 32,254 recommended) |
| Power Mgmt Supported | `0x0131` | 4 bytes | 0=no power down while ICC inserted, non-zero=supported |
| User to Card Auth Devices | `0x0140` | 4 bytes | Bitwise OR of device flags |
| User Auth Input Device | `0x0142` | 4 bytes | Bitwise OR of device flags |
| Mechanical Characteristics | `0x0150` | 4 bytes | Bitwise OR of mechanism flags |

Channel ID type encodings for DDDD:
- `0x01`: Serial I/O (CCCC=port number)
- `0x02`: Parallel I/O (CCCC=port number)
- `0x04`: PS/2 keyboard port (CCCC=zero)
- `0x08`: SCSI (CCCC=SCSI ID)
- `0x10`: IDE (CCCC=device number)
- `0x20`: USB (CCCC=device number)
- `0xFy`: Vendor-defined (y=0..15, CCCC=vendor defined)

Protocol example: `0x00000003` indicates support for `T=0` and `T=1`. Contactless devices may return `0x00010000`.

Authentication device flags:
- `0x00000000`: No devices
- `0x00000002`: Numeric (PIN) pad
- `0x00000004`: Keyboard
- `0x00000008`: Fingerprint
- `0x00000010`: Retinal
- `0x00000020`: Image
- `0x00000040`: Voice print
- `0x00000080`: Display device
- `0x00008000`: Encrypted input supported

Mechanical characteristics flags:
- `0x00000000`: No special characteristics
- `0x00000001`: Card swallowing mechanism
- `0x00000002`: Card ejection mechanism
- `0x00000004`: Card capture mechanism
- `0x00000008`: Contactless

**ICC Events**

The slot logical device shall support:
- Card insertion notification
- Card removal notification

When an event occurs, the IFD Handler notifies the ICC Resource Manager layer.

**Behavior under System Power Management Events**

System power down event: If an event request occurs during I/O command processing, the IFD subsystem must refuse the request. Otherwise, the IFD handler must record the card state and power off any inserted smart card.

System power up event behavior per slot:

| Before Power-Down | At Power-Up | Action |
|-------------------|-------------|--------|
| No card | No card | No notification |
| No card | Card present | Complete insertion notification |
| Card present | No card | Complete removal notification |
| Card present | Card present | Complete removal notification (card may have been swapped) |

**ICC Interface Management**

The IFD Subsystem manages the electrical interface to ICCs including:
- For ISO/IEC 7816: proper activation of ICC contacts, cold reset, ATR retrieval and parsing
- For contactless: initialization, anticollision, retrieval of ATS/ATQB, ATR construction

ICC State TLV structure:

| Parameter | Tag | Size | Values |
|-----------|-----|------|--------|
| ICC presence | `0x0300` | 1 byte | 0=not present, 1=present not swallowed, 2=present (swallowed), 4=confiscated |
| ICC interface status | `0x0301` | 1 byte | 0=contact inactive, 1=contact active |
| ATR string | `0x0303` | 32 bytes | ATR as returned by IFD subsystem |
| ICC type | `0x0304` | 1 byte | 0=unknown, 1=7816 async, 2=7816 sync (unspecified), 3=7816-10 sync type 1, 4=7816-10 sync type 2, 5=14443 Type A, 6=14443 Type B, 7=ISO 15693 |

**Protocol Support**

Each IFD subsystem shall implement the physical layers and proper link layers in accordance with each standard.

**Channel Mechanism Support**

Slot logical devices provide implicit support for the "channel" mechanisms of ISO/IEC 7816-4. Implementation is the responsibility of the ICC and associated ICC Service Provider(s).

#### Contact Environment Specifics

**ISO/IEC 7816 Protocol Support**

The IFD Subsystem implements physical and data link layers as defined in 7816-3 and 7816-10. It hides protocol details from the application level and presents a standard interface based on ISO 7816-4 commands/responses structure.

**Protocol Negotiation**

A compliant Interface Device must support both `T=0` and `T=1` protocols, default global parameters, and a default CLK frequency in the range of 1 to 5 MHz. It is not required to support flexible protocol and parameter selection.

Protocol parameters TLV:

| Parameter | Tag | Size | Description |
|-----------|-----|------|-------------|
| Current Protocol | `0x0201` | 4 bytes | Same encoding as Available Protocol Types |
| Current CLK | `0x0202` | 4 bytes | Current ICC CLK in KHz |
| Current F | `0x0203` | 4 bytes | Clock conversion factor |
| Current D | `0x0204` | 4 bytes | Bit rate conversion factor |
| Current N | `0x0205` | 4 bytes | Guard time factor |
| Current W | `0x0206` | 4 bytes | Work waiting time (`T=0` only) |
| Current IFSC | `0x0207` | 4 bytes | Information field size card |
| Current IFSD | `0x0208` | 4 bytes | Information field size reader |
| Current BWT | `0x0209` | 4 bytes | Block waiting time |
| Current CWT | `0x020A` | 4 bytes | Character waiting time |
| Current EBC | `0x020B` | 4 bytes | 0=LRC, 1=CRC (`T=1` only) |

**T=0 Protocol Support**

The IFD Subsystem shall accept Case 1, 2, or 3 short APDUs as defined in ISO 7816-4. Direct Case 4 APDU support is not required. The IFD Subsystem shall convert APDU to TPDU for `T=0`, specifically converting APDU Case 1 format (`CLA INS P1 P2`) to TPDU with P3=`00` (`CLA INS P1 P2 00`).

The IFD Subsystem is responsible for detecting and responding to physical link errors (bit parity errors). It correctly processes ICC ACK responses and either sends remaining data or retrieves remaining data from the ICC.

**T=1 Protocol Support**

The IFD Subsystem shall accept 7816-4 APDUs, construct the necessary `T=1` blocks, and asynchronously return the response. It must track whether the IFD or ICC has the right to transmit.

Error detection:
- Transmission error (incorrect parity or EDC error)
- BWT time-out
- Loss of synchronization (wrong number of characters received)

Error recovery procedures:
1. No response from ICC within BWT: follow scenario 33 or 35 in ISO 7816-3 Annex A; if recovery fails, deactivate ICC
2. Invalid block received in response to R-block: retransmit the R-block
3. S(response) not received for S(request): retransmit the S(request)
4. Invalid block in response to S(response): transmit R-block with bit 5 = sequence number of next expected I-block
5. Underrun/overrun condition: wait the greater of CWT or BWT before retransmitting
6. ICC sends S(IFS request) with invalid response: retransmit once, then remain in receive mode

Maximum 3 retransmission attempts, after which the ICC shall be deactivated.

The IFD Subsystem should establish IFSD larger than default 32 bytes as the first block following negotiation of `T=1`. Compliant subsystems provide implicit support for chaining and may support Node Addressing mechanisms (DAD and SAD set to 0 if not supported).

**ICC Power Management**

An Interface Device must support activation and deactivation of an inserted ICC under control of an ICC Service Provider.

#### Contactless Environment Specifics

**General Operational Characteristics**

The underlying requirement is to emulate the contact card environment for consistent system functionality. The IFD subsystem is responsible for anticollision management.

A contactless environment allows multiple ICCs simultaneously. The IFD Handler can support multiple logical connections, presenting each as an ICC slot logical device. A logical connection is associated to a card when it enters the energizing field and is recognized.

**Contactless Protocol Support**

The IFD Subsystem implements physical and data link layers as defined in ISO/IEC 14443-2, -3, -4 or ISO 15693. Applications communicate using `SCARD_PROTOCOL_T0`, `SCARD_PROTOCOL_T1`, or `SCARD_PROTOCOL_RAW`.

Contactless protocol parameters:

| Parameter | Tag | Size | Description |
|-----------|-----|------|-------------|
| Current Protocol | `0x0201` | 4 bytes | `SCARD_PROTOCOL_RAW` |
| Current RF frequency | `0x0202` | 4 bytes | Fixed 13560 (13.56 MHz) |
| Current D | `0x0204` | 4 bytes | DS (MSB 2 bytes, PICC to PCD) + DR (LSB 2 bytes, PCD to PICC) |
| Current FSC | `0x0207` | 4 bytes | Max frame size PICC can receive |
| Current FSD | `0x0208` | 4 bytes | Max frame size IFD can receive |
| Current FWT | `0x0209` | 4 bytes | Frame waiting time |

**Protocol Negotiation**

Card insertion notification is sent only after the PICC/VICC is recognized:
- ISO 14443-4 Type A: Active State after ATS received and PPS performed
- ISO 14443-3/15693: After recognizing, record properties and halt immediately
- ISO 14443 Type B: Active State after ATTRIB command issued

**Error Recovery**

The IFD Subsystem detects protocol errors and applies recovery procedures from ISO/IEC 14443 or 15693. On unrecoverable errors, the PICC must be deactivated and a card removal notification generated.

**ATR Construction**

For contactless ICCs, the IFD subsystem constructs an ATR from fixed elements.

Contactless Smart Card ATR structure:
- Initial Header: `3B`
- T0: `8n` (n = number of historical bytes)
- TD1: Higher nibble 8 (only TD2 following), lower nibble 0 (`T=0`)
- TD2: Higher nibble 0 (no more interface bytes), lower nibble 1 (`T=1`)
- T1...Tk: Historical bytes (from ATS for ISO 14443A; Application Data + Protocol Info from ATQB + MBLI for ISO 14443B)
- TCK: XOR of bytes T0 to Tk

Contactless Storage Card ATR structure:
- Initial Header: `3B`
- T0: `8n`
- TD1: `80` (only TD2 following, `T=0`)
- TD2: `01` (`T=1`)
- Historical bytes: Category indicator `80`, Application identifier presence indicator, RID (5 bytes), Standard byte (SS), Card Name bytes (NN), PIX (max 7 bytes), RFU (UU)
- TCK: XOR of all bytes T0 to Tk

Storage Card Standard and Card Name bytes are interpreted per the Part 3 Supplemental Document.

**ICC Events (Contactless)**

Card removal is detected via polling when a card no longer answers. The IFD subsystem must not affect states of other ICCs present in the field.

Card removal notification triggers:
- Polling timeout detects PICC/VICC left the energizing field
- Resource Manager instructs power off (ISO 14443-4: send DESELECT, free CID, keep slot logically occupied; ISO 14443-3/15693: no action needed, continue polling)
- Warm reset maps to: halt card, wake up, reactivate in same slot; if card removed during this process, generate removal notification

### Optional Functionality

#### Vendor-Specific Features

Accessible through a general purpose "escape" interface with Command Code parameter and optional variable-length data structures.

#### Storage Card Functionality Support

**General Aspects**

IFD subsystems implementing synchronous protocols must implement both types 1 and 2 (ISO 7816-10). Devices operating ISO/IEC 14443-3 and/or ISO/IEC 15693 cards fall into scope.

The IFD Subsystem maps APDUs to storage card commands. For cards that natively understand ISO 7816-4 APDUs (e.g. ISO 14443-4), no mapping is performed.

Required commands:
- Read Binary: Read data from card
- Update Binary: Write data to card
- Load Keys: Load keys to IFD system
- General Authenticate: Perform authentication between IFD and card
- Verify: For cards with security code (CHV)
- Get Data: Retrieve UID/PUPI/serial number

Memory addressing: `ByteAddress = MSB * 256 + LSB` (max 64 KB for file-oriented) or `BlockAddress = MSB * 256 + LSB` (max 65536 blocks for block-oriented).

**Common Error Codes**

| SW1 | SW2 | Meaning |
|-----|-----|---------|
| `67` | - | Wrong length |
| `68` | - | Class byte is not correct |
| `6A` | - | Function not supported |
| `6B` | - | Wrong parameter P1-P2 |

**Get Data Command**

Command APDU: CLA=`FF`, INS=`CA`, P1=`00`, P2=`00` (UID) or `01` (ATS historical bytes).

Le=`0x00` means return full length (ISO 14443A: 4/7/10 bytes; ISO 14443B: 4 bytes PUPI; ISO 15693: 8 bytes UID).

UID format rules:
- Exposed as string of expected length, zero-padded if shorter
- No casting of UID bytes to integers
- Byte order matches order received from card during anti-collision
- Bit order: LSB/MSB matches card-defined UID

Error codes:

| SW1 | SW2 | Meaning |
|-----|-----|---------|
| `62` | - | End of data reached before Le bytes |
| `6A` | `81` | Function not supported |
| `6C` | `xx` | Wrong length (xx=exact number available) |

**Load Keys Command**

Command APDU: CLA=`FF`, INS=`82`, P1=Key Structure, P2=Key Number, Data=Key.

P1 structure (bit fields):
- b0: 0=Card Key, 1=Reader Key
- b1: 0=Plain Transmission, 1=Secured Transmission
- b2: 0=Volatile memory, 1=Non-volatile memory
- b3-b6: If b1 set, Reader Key number used for encryption (max 16 reader keys)

Error codes:

| SW1 | SW2 | Meaning |
|-----|-----|---------|
| `63` | - | No information given |
| `69` | `83` | Card key not supported |
| `69` | `84` | Reader key not supported |
| `69` | `85` | Plain transmission not supported |
| `69` | `86` | Secured transmission not supported |
| `69` | `87` | Volatile memory not available |
| `69` | `88` | Non-volatile memory not available |
| `69` | `89` | Key number not valid / Key length not correct |

**General Authenticate Command**

Command APDU: CLA=`FF`, INS=`86`, P1=`00`, P2=`00`, Lc=`05`, Data=[Version, Address MSB, Address LSB, Key Type, Key Number], Le.

Data bytes:
- Byte 1 (Version): `0x01`
- Byte 2-3 (Address): Block number or starting byte number
- Byte 4 (Key Type): e.g. Mifare KEY_A (`0x60`) or KEY_B (`0x61`)
- Byte 5 (Key Number): Card key number for authentication

Error codes:

| SW1 | SW2 | Meaning |
|-----|-----|---------|
| `63` | - | No information given |
| `65` | - | Memory failure (address does not exist) |
| `69` | `83` | Security status not satisfied |
| `69` | `84` | Authentication cannot be done |
| `69` | `86` | Reference key not usable / Key type not known |
| `69` | `88` | Key number not valid |

**Verify Command**

Command APDU: CLA=`FF`, INS=`20`, P1=PIN structure, P2=Reference data, Lc=PIN length, Data=PIN.

P1 structure:
- b0: 0=Plain transmission, 1=Secured transmission
- b1-b4: If b0 set, Reader Key number used for encryption

Error codes:

| SW1 | SW2 | Meaning |
|-----|-----|---------|
| `63` | - | No information given |
| `63` | `CX` | Verification failed (X=remaining retries) |
| `65` | - | Memory failure (unsuccessful storing) |
| `69` | `82`/`83`/`84` | Security not satisfied / Verify blocked / Reference data not usable |
| `69` | `88` | Reference data not found |

**Read Binary Command**

Command APDU: CLA=`FF`, INS=`B0`, P1-P2=Address (MSB, LSB), Le=bytes to read (`00`=read to end of file, max 256 short / 65536 extended).

Error codes:

| SW1 | SW2 | Meaning |
|-----|-----|---------|
| `62` | - | Part of data may be corrupted / End of file reached early |
| `69` | `81`/`82`/`86` | Command incompatible / Security not satisfied / Not allowed / Not supported |
| `6A` | `81`/`82` | File not found / Address does not exist |
| `6C` | `XX` | Wrong length (XX=exact number) |

**Update Binary Command**

Command APDU: CLA=`FF`, INS=`D6`, P1-P2=Address, Lc=XX, Data=bytes to write.

Error codes:

| SW1 | SW2 | Meaning |
|-----|-----|---------|
| `62` | - | Part of data may be corrupted / End of file reached before Lc bytes |
| `65` | - | Memory failure (unsuccessful writing) |
| `69` | `81`/`82`/`86` | Command incompatible / Security not satisfied / Not allowed / Not supported |
| `6A` | `81`/`82` | File not found / Address does not exist |

#### Mechanical Characteristics

Optional support for ICC swallowing, ejection, and confiscation (e.g. PC-based ATMs).

#### Security Assurance Devices

Optional features including:
- Isolated numeric keypad (PIN pad) for user authentication data presented to ICC
- Isolated keyboard for alphanumeric authentication data
- Isolated biometric measurement device
- Isolated display for ICC-generated security-critical data

The routing of authentication data must be under control of logic in the Interface Device such that security-critical operations cannot be circumvented by PC software.

## Logical Device Interface Reference

### Syntax

```
RESPONSECODE Name_Of_Service (
    IN/OUT  TYPE  param1
    IN/OUT  TYPE  param2
)
```

- RESPONSECODE is a DWORD quantity
- Parameters are IN, OUT, or IN/OUT
- Parameters are data typed

### Common Methods

```
RESPONSECODE Device_List_Devices (
    OUT  DEVICE_DESCRIPTOR[]  DeviceList
)
```

Lists all sibling logical device descriptors (slot and functional) for the same physical IFD.

DEVICE_DESCRIPTOR structure:
- `STR DeviceName` (system specific name)
- `DWORD DeviceType` (`DEVICE_TYPE_SLOT`=1, `DEVICE_TYPE_FUNCTIONAL`=2)

```
RESPONSECODE Device_Control (
    IN   DWORD   ControlCode
    IN   BYTE[]  InBuffer
    OUT  BYTE[]  OutBuffer
)
```

Direct vendor-defined communication channel with any logical device.

### Slot Logical Device Methods

#### Administrative Services

**IFD_Get_Capabilities**

```
RESPONSECODE IFD_Get_Capabilities (
    IN   DWORD   Tag
    OUT  BYTE[]  Value
)
```

Retrieves values for Reader Capabilities (Table 3-1), ICC Interface State (Table 3-2), or Protocol Parameters (Tables 3-3 through 3-6).

**IFD_Set_Capabilities**

```
RESPONSECODE IFD_Set_Capabilities (
    IN  DWORD   Tag
    IN  BYTE[]  Value
)
```

Sets parameters such as current IFSD or Block Waiting Time extension.

Return codes: `IFD_SUCCESS`, `IFD_Error_Set_Failure`, `IFD_Error_Tag`, `IFD_Error_Value_Read_Only`.

**IFD_Set_Protocol_Parameters**

```
RESPONSECODE IFD_Set_Protocol_Parameters (
    IN  DWORD  ProtocolType
    IN  DWORD  SelectionFlags
    IN  BYTE   PPS1
    IN  BYTE   PPS2
    IN  BYTE   PPS3
)
```

Called by the ICC Resource Manager layer only. Protocol type can be a bitmask (same as tag `0x0120`/`0x0126`) or `IFD_DEFAULT_PROTOCOL` (`0x80000000`).

SelectionFlags (bitwise OR):
- `IFD_NEGOTIATE_PPS1` = 1
- `IFD_NEGOTIATE_PPS2` = 2
- `IFD_NEGOTIATE_PPS3` = 4

For ISO 14443: PPS1 most significant nibble = DS, least significant nibble = DR.

Return codes: `IFD_SUCCESS`, `IFD_Error_PTS_Failure`, `IFD_Error_PTS_Not_Supported`, `IFD_Protocol_Not_Supported`.

**IFD_Power_ICC**

```
RESPONSECODE IFD_Power_ICC (
    IN  WORD  ActionRequested
)
```

| Action | Contact (ISO 7816) | Contactless |
|--------|-------------------|-------------|
| `IFD_POWER_UP` | Activate contacts | No effect if PICC active; error otherwise |
| `IFD_POWER_DOWN` | Deactivate contacts | ISO 14443-4: DESELECT, free CID, keep slot occupied. ISO 15693/14443-3: No state change |
| `IFD_RESET` | Warm reset | ISO 14443-4: DESELECT + reactivate in same slot. ISO 15693/14443-3: No action |
| `IFD_COLD_RESET` | Cold reset | Same as RESET |

On success with reset/power-up, ATR and Protocol Parameters are accessible via `IFD_Get_Capabilities`.

**Mechanical Characteristics (Optional)**

```
RESPONSECODE IFD_Swallow_ICC ()
RESPONSECODE IFD_Eject_ICC ()
RESPONSECODE IFD_Confiscate_ICC ()
```

#### Communication Services

**IFD_Transmit_to_ICC**

```
RESPONSECODE IFD_Transmit_to_ICC (
    IN   BYTE[]  CommandData
    OUT  BYTE[]  ResponseData
)
```

CommandData structure: `SCARD_IO_HEADER` + Protocol Data.

```c
typedef struct {
    DWORD Protocol;
    DWORD Length;
} SCARD_IO_HEADER;
```

Protocol identifiers:

| Effective Protocol | Allowed Values |
|-------------------|----------------|
| ISO/IEC 7816-3 `T=0` | `SCARD_PROTOCOL_T0` |
| ISO/IEC 7816-3 `T=1` | `SCARD_PROTOCOL_T1` or `SCARD_PROTOCOL_APPDATA` |
| ISO/IEC 7816-10 | `SCARD_PROTOCOL_APPDATA` |
| ISO/IEC 14443-4/14443-3/15693 | `SCARD_PROTOCOL_T0`, `SCARD_PROTOCOL_T1`, or `SCARD_PROTOCOL_RAW` |

`SCARD_PROTOCOL_T0` provisions:
- Case 1: `CLA INS P1 P2`
- Case 2: `CLA INS P1 P2 Le`
- Case 3: `CLA INS P1 P2 Lc [Data]`
- Case 4 not supported (application must issue GET RESPONSE separately)
- Only short format (1 byte) for Lc and Le
- Command `CLA INS P1 P2 00` sent as Case 1 TPDU

`SCARD_PROTOCOL_T1` provisions:
- All 4 APDU cases supported
- ResponseData contains optional data followed by `SW1 SW2`

`SCARD_PROTOCOL_APPDATA`/`RAW` provisions: arbitrary application data transport.

Return codes: `IFD_SUCCESS`, `IFD_Communication_Error`, `IFD_Response_TimeOut`.

**ICC Insertion and Removal**

```
RESPONSECODE IFD_Is_ICC_Present ()
RESPONSECODE IFD_Is_ICC_Absent ()
```

Asynchronously signals ICC insertion/removal.

#### IFDSP Related Methods (Optional)

```
RESPONSECODE IFD_List_Contexts (OUT ACID[] ApplicationContextList)
RESPONSECODE IFD_Is_Context_Supported (IN ACID ApplicationContext, OUT BOOL SupportResult)
RESPONSECODE IFD_GetIFDSP (OUT GUID IFDSP_ID)
RESPONSECODE IFD_ListInterfaces (OUT IID[] Interfaces)
```

These apply to IFDs with extended capabilities as defined in Part 9.
