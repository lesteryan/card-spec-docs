---
title: NFC Forum Type 2 Tag Operation Specification
standard: NFCForum-TS-Type-2-Tag_1.1
version: "1.1"
publisher: NFC Forum
topic: Type 2 Tag read/write operations and NDEF data management
---

## 1 Introduction

This specification is part of the NFC Forum documentation about tag types that an NFC Forum Device needs to support in reader/writer mode.

This specification documents how an NFC Forum Device SHALL operate an NFC Forum Type 2 Tag Platform. This is not a specification of the NFC Forum Type 2 Tag Platform itself.

### 1.1 Objectives

The purpose of this specification is to document the requirements and to specify, with a set of rules and guidelines, the NFC Forum Device operation and management of the Type 2 Tag Platform.

This specification assumes that the Collision Detection and Device Activation activities have been performed as documented in [DIGITAL], [ACTIVITY], and [ANALOG].

This specification also defines the data mapping and how the NFC Forum Device detects, reads, and writes NDEF data into the Type 2 Tag Platform in order to achieve and maintain interchangeability and interoperability.

### 1.2 Applicable Documents or References

- **[ACTIVITY]** - NFC Activity Specification
- **[ANALOG]** - NFC Analog (In progress)
- **[DIGITAL]** - NFC Digital Protocol
- **[NDEF]** - NFC Data Exchange Format
- **[RFC2119]** - Key words for use in RFCs to Indicate Requirement Levels, RFC 2119, S. Bradner, March 1997, Internet Engineering Task Force

### 1.3 Administration

The NFC Forum Type 2 Tag Operation Specification is an open specification supported by the Near Field Communication Forum, Inc.

The NFC Devices Technical Working Group maintains this specification.

### 1.6 Special Word Usage

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC2119].

### 1.7 Convention and Notations

#### 1.7.1 Representation of Numbers

- Binary numbers are represented by strings of digits 0 and 1 shown with the most significant bit (msb) left and the least significant bit (lsb) right, "b" is added at the end. Example: `11110101b`
- Hexadecimal numbers are represented using the numbers 0-9 and the characters A-F, an "h" is added at the end. The most significant byte (MSB) is shown on the left, the least significant byte (LSB) on the right. Example: `F5h`
- Decimal numbers are represented as is (without any trailing character). Example: 245

### 1.8 Abbreviations

| Abbreviation | Description |
|---|---|
| CC | Capability Container |
| lsb | least significant bit |
| LSB | Least Significant Byte |
| msb | most significant bit |
| MSB | Most Significant Byte |
| NDEF | NFC Data Exchange Format |
| RF | Radio Frequency |
| RFU | Reserved for Future Use |

### 1.9 Glossary

- **Mandatory NDEF Message TLV / first NDEF Message TLV** - NDEF Message TLV detected by the NDEF detection procedure
- **NFC Forum Device** - A device that supports the following modus operandi: Initiator, Target and Reader/Writer. It may also support Card Emulator.
- **NFC-Forum-Compliant Device** - In this document, the NFC-Forum-Compliant device is always using the Reader/Writer modus operandi (for more information, see [DIGITAL]).
- **Type 2 Tag Platform** - A legacy platform supporting a subset of a Technology (also called Technology Subset). Type 2 Tag Platform uses a particular subset of NFC-Type A technology including anticollision (for more information, see [DIGITAL]).

## 2 Memory Structure and Management

Type 2 Tag Platform is based on a particular memory chip with a certain memory size and space for data.

The memory structure (or layout) depends on the memory size of the tag:

- A static memory structure is used for tags with memory size equal to 64 bytes
- A dynamic memory structure is used by tags with memory size bigger than 64 bytes

The memory structure is divided in blocks containing 4 bytes each. Each block is numbered from 0 to 15 for static memory structure or from 0 to k for dynamic memory structure. The number associated with a block is also called "block number". The 4 bytes inside each block are numbered from 0 to 3. For each block, byte 0 is the MSB and byte 3 is the LSB. Regarding the whole memory structure, Byte 0 of block 0 indicates the MSB, and the LSB is indicated either by Byte 3 of block 15 for static memory structure or byte 3 of block k for dynamic memory structure.

The blocks are grouped in sectors. A sector is defined as 256 contiguous blocks (1024 bytes or 1 KB).

In this document, the bit and byte ordering when defining packets and messages follows the big-endian byte order.

### 2.1 Static Memory Structure

This memory structure is used by Type 2 Tag Platform with a physical memory size equal to 64 bytes. It is composed of different fields:

- **Internal**: Reserved bytes for manufacturing usage (see Section 2.1.1)
- **Lock**: Static lock bytes (see Section 2.1.2) to switch the tag from READ/WRITE state to READ-ONLY state (see Section 6.3)
- **CC**: Capability Container bytes (see Section 2.1.3)
- **Data**: Bytes used to store information (see Section 2.1.4)

```
Block 0: [ Internal0 ] [ Internal1 ] [ Internal2 ] [ Internal3 ]
Block 1: [ Internal4 ] [ Internal5 ] [ Internal6 ] [ Internal7 ]
Block 2: [ Internal8 ] [ Internal9 ] [ Lock0     ] [ Lock1     ]
Block 3: [ CC0       ] [ CC1       ] [ CC2       ] [ CC3       ]
Block 4: [ Data0     ] [ Data1     ] [ Data2     ] [ Data3     ]
  ...
Block 15:[ Data44    ] [ Data45    ] [ Data46    ] [ Data47    ]
```

#### 2.1.1 Internal Bytes

These bytes are reserved for manufacturing use.

**[RQ_T2T_MEM_001]** The NFC Forum Device SHALL NOT use internal bytes to store information data.

#### 2.1.2 Static Lock bytes

The bits of byte 2 and 3 of block 2 represent the field-programmable read-only locking mechanism called "static lock bytes". Depending on the value of the bits of the static lock bytes, two configurations are possible:

- All bits are set to `0b`, and the CC area and the data area of the tag can be read and written.
- All bits are set to `1b`, and the CC area and the data area of the tag can only be read.

The locking bits are set to `1b` via a standard write command to block 2 (BNo = 2).

**[RQ_T2T_MEM_002]** To set all static lock bits to `1b`, the NFC Forum Device SHALL set Byte 3-4 of the WRITE command to `FFh` and set the remaining Byte 5-6 to any value.

This process is irreversible: if one bit of the lock bytes is set to `1b`, it cannot be changed back to `0b`.

#### 2.1.3 Capability Container

The Capability Container (CC) manages the information of the Type 2 Tag Platform. The four bytes of block 3 contain the CC. See Section 6.1 for a detailed description of the CC.

#### 2.1.4 Data Area for Static Memory Structure

Block 4 to 15 is the available data area for information storage.

**[RQ_T2T_MEM_003]** The NFC Forum Device SHALL write the data area consecutively in order starting from byte 0 of block 4 up to byte 3 of block 15. For static memory structure, the data area size is equal to 48 bytes.

### 2.2 Dynamic Memory Structure

This memory structure (or layout) is applied to Type 2 Tag Platform with a memory size bigger than 64 bytes. It is composed of different fields:

- **Internal**: Bytes for manufacturing usage as defined in Section 2.1.1
- **Reserved**: Reserved bytes (see Section 2.2.1)
- **Lock**: Static and dynamic lock bytes (see Section 2.2.2) to switch the tag from READ/WRITE state to READ-ONLY state (see Section 6.3)
- **CC**: Capability Container bytes (see Section 2.1.3)
- **Data**: Bytes used to store information (see Section 2.2.3)

Each block is numbered from 0 to k. The block n indicates the last block of the data area. Blocks from n+1 to k contain reserved or lock bytes.

> **Note:** Dynamic lock bytes and reserved bytes might be located at any byte address in between or at the end of the data areas starting from block 16.

Compared to the static memory structure, the dynamic memory structure might contain optional configuration information to describe details of dynamic lock bits and to identify reserved memory areas in the data area using the Lock Control TLV and the Memory Control TLV (see Section 2.3).

#### 2.2.1 Reserved Bytes

The reserved bytes belong to reserved memory areas.

**[RQ_T2T_MEM_004]** The NFC Forum Device SHALL ignore and jump over the reserved bytes during read and write operations. Reserved bytes are identified by one or more Memory Control TLV blocks (see Section 2.3.3).

#### 2.2.2 Static and Dynamic Lock Bits

A tag with a dynamic memory structure contains two kinds of lock bits:

- Static lock bits as specified in Section 2.1.2
- Dynamic lock bits described below in this section

The dynamic lock bits are called "dynamic" because their position(s) inside the tag can change. This is in contrast to the static lock bytes because their position is fixed (see Section 2.1.2).

Lock areas are only needed on Type 2 Tag Platform that allows the transition from READ/WRITE state to READ-ONLY state (see Section 6.4.4).

**[RQ_T2T_MEM_005]** The NFC Forum Device SHALL ignore and jump over the bytes that belong to lock areas during read operations of NFC Forum data inside Type 2 Tag Platform in READ-ONLY state (see Section 6.3).

The default settings of the dynamic lock bits are:

- The position of the dynamic lock bits starts from the first byte after the data area. The bytes that contain the dynamic lock bits are called "dynamic lock bytes".
- The number of dynamic lock bits = ceil((DataAreaSize - 48) / 8)
- The number of dynamic lock bytes = ceil((DataAreaSize - 48) / 64)

**[RQ_T2T_MEM_006]** When the number of the dynamic lock bits is not a multiple of 8, the last dynamic lock byte is partially filled with these bits. In this byte, the dynamic lock bits are located starting from the lsb to the msb. The part of the byte that does not contain dynamic lock bits is filled with reserved bits that the NFC Forum Device SHALL always set to `0b`.

**[RQ_T2T_MEM_007]** The NFC Forum Device SHALL overrule the default settings of the dynamic lock bits when one or more Lock Control TLV blocks are present (see Section 2.3). The NFC Forum Device SHALL calculate the position and the number of the dynamic lock bits from the information contained in the Lock Control TLV.

Type 2 Tag Platforms that are delivered in READ-ONLY state can indicate the lock areas as reserved memory areas. This allows you to use one Memory Control TLV to indicate contiguous and alternating lock areas, and reserved areas.

Depending on the values of the static and dynamic lock bits, two configurations are possible:

- All bits are set to `0b`, and the CC area and the data area of the tag can be read and written.
- All bits are set to `1b`, and the CC area and the data area of the tag can be only read.

**[RQ_T2T_MEM_008]** The NFC Forum Device SHALL set the dynamic locking bits to `1b` via a standard WRITE command (see Section 5.2).

**[RQ_T2T_MEM_009]** Because the WRITE command is a block-wise command, the NFC Forum Device SHALL set to `1b` only the bits that belong to the dynamic lock bits of the block.

If a block contains one or more dynamic lock bytes and one or more non-lock bytes, the NFC Forum Device MAY first send a READ command (see Section 5.1) and then a WRITE command on the same block. From the response of the READ command, the values of the non-lock bytes are retrieved. The NFC Forum Device MAY use these values in the WRITE command to avoid changing the value of the non-lock bytes and to set the dynamic lock bits to `1b`.

The setting of the static and dynamic lock bits is irreversible: if one bit lock bit is set to `1b`, it cannot be changed back to `0b`.

#### 2.2.3 Data Area for Dynamic Memory Structure

**[RQ_T2T_MEM_010, RQ_T2T_MEM_011]** The data area for dynamic memory structure is contained from block 4 up to the last block of the memory, including the 48 bytes of the static memory structure and excluding dynamic lock bytes and reserved bytes. The data area is the only memory area where the NFC Forum Device SHALL read and write the TLV blocks (see Section 2.3).

**[RQ_T2T_MEM_012]** The NFC Forum Device SHALL write the data area sequentially starting from byte 0 of block 4 to byte 3 of block k, jumping over dynamic lock bytes and reserved bytes.

The data area size in bytes is equal to: `(k + 1) * 4 - DynamicLockBytes - ReservedBytes`

The previous calculation includes the data area of the static memory structure equal to 48 bytes and supposes that the first block is numbered starting from 0 (i.e., block 0). The value k indicates the overall number of blocks that belong to one or more sectors is reduced by 1. E.g., a dynamic memory structure composed of 2 sectors has 512 blocks; hence, k is equal to 511. For dynamic memory structure, k is bigger than 15 (i.e., k>15).

### 2.3 TLV blocks

A TLV block consists of one to three fields:

**[RQ_T2T_MEM_013]** **T (tag field or T field)** identifies the type of the TLV block and consists of a single byte encoding a number from `00h` to `FFh`. The tag values `04h` to `FCh` and `FFh` are reserved for future use by the NFC Forum.

**[RQ_T2T_MEM_014, RQ_T2T_MEM_015]** **L (length field or L field)** provides the size in bytes of the value field. It has two different formats composed of one or three bytes. The NFC Forum Device SHALL understand both length field structures:

- **One byte format**: The NFC Forum Device SHALL use the one byte format to code the length of the value field between `00h` and `FEh` bytes. If the byte contains `FFh`, the NFC Forum Device SHALL interpret it as a flag that specifies that the length field is composed of more than one byte.
- **Three consecutive bytes format**: The NFC Forum Device SHALL use this format to code the length of the value field between `00FFh` and `FFFEh` bytes. The first byte is `FFh` indicating that two more bytes follow. The value `FFFFh` is reserved for future use (RFU).

**[RQ_T2T_MEM_016, RQ_T2T_MEM_017]** **V (value field or V field)** indicates the value field. If the length field is equal to `00h` or there is no length field, the value field is not present. If the length field indicates a length of N bigger than zero (N>0), the value field consists of N consecutive bytes.

#### Defined TLV Blocks

| TLV block name | Tag Field Value | Short Description |
|---|---|---|
| NULL TLV | `00h` | Might be used for padding of memory areas; the NFC Forum Device SHALL ignore this |
| Lock Control TLV | `01h` | Defines details of the lock bits |
| Memory Control TLV | `02h` | Identifies reserved memory areas |
| NDEF Message TLV | `03h` | Contains an NDEF message (see [NDEF]) |
| Proprietary TLV | `FDh` | Tag proprietary information |
| Terminator TLV | `FEh` | Last TLV block in the data area |

**[RQ_T2T_MEM_018, RQ_T2T_MEM_019]** The NFC Forum Device SHALL write the TLV blocks in a specific order inside the data area following the rules below:

- NDEF Message TLVs and Proprietary TLVs are present after all Lock Control TLVs and Memory Control TLVs.
- If present, the Terminator TLV is the last TLV block on the Type 2 Tag Platform.

NULL TLV and Terminator TLV are the only TLV blocks that are 1 byte long (i.e., composed of only the Tag field).

**[RQ_T2T_MEM_020]** NFC Forum Devices SHALL ignore and jump over those TLV blocks that make use of reserved tag field values. To jump over a TLV block with reserved tag field values, the NFC Forum Device SHALL read the length field to understand the length of the value field.

> **Note:** Future definitions of TLV blocks composed of only the tag field are not backward compatible with this NFC Forum specification.

#### 2.3.1 NULL TLV

**[RQ_T2T_MEM_032]** The Null TLV can be used for padding of the data area. A Type 2 Tag Platform contains zero, one, or more NULL TLVs. The NFC Forum Device SHALL ignore and jump over this TLV block. NULL TLV is composed of a 1 byte tag field:

- T = `00h`
- L is not present
- V is not present

#### 2.3.2 Lock Control TLV

**[RQ_T2T_MEM_021]** The Lock Control TLV can be present inside the Type 2 Tag Platform. An NFC Forum Device SHALL be able to read and process it.

The Lock Control TLV provides control information about the lock areas where the dynamic lock bytes are located. Each Lock Control TLV indicates a single lock area. More lock areas are indicated using more Lock Control TLV blocks.

**[RQ_T2T_MEM_022]** Encoding of the 3 TLV fields of the Lock Control TLV:

- T = `01h`
- L = `03h`
- V is composed of 3 bytes that uniquely identify the position and the size of the lock area, and the number of bytes locked by each bit of the dynamic lock bytes:
  - **Position (MSB)**: Codes the position inside the tag of the lock area.
    - PagesAddr: Most significant nibble (4 bits), coded as number of pages (`0h`=0 ... `Fh`=15)
    - ByteOffset: Least significant nibble, coded as number of bytes (`0h`=0 ... `Fh`=15)
  - **Size (middle byte)**: Coded as number of bits (`01h`=1 ... `FFh`=255, `00h`=256). It indicates the size in bits of the lock area (i.e., the number of dynamic lock bits).
  - **Page control (LSB)**: Provides general control information:
    - **[RQ_T2T_MEM_024]** BytesPerPage: Least significant nibble, coded as 2^n (`0h`=RFU, `1h`=1 ... `Fh`=15). It indicates the number of bytes per page.
    - **[RQ_T2T_MEM_025]** BytesLockedPerLockBit: Most significant nibble, coded as 2^n (`0h`=RFU, `1h`=1 ... `Fh`=15). It indicates the number of bytes that each dynamic lock bit is able to lock.

**[RQ_T2T_MEM_023]** The NFC Forum Device SHALL calculate the byte address (ByteAddr) of the beginning of the lock area as follows:

```
ByteAddr = PageAddr * 2^BytesPerPage + ByteOffset
```

ByteAddr is calculated from the beginning of the overall memory tag; Byte 0 of Block 0 is indicated by ByteAddr equal to 0.

> **Note:** The Lock Control TLV might be skipped if a Type 2 Tag Platform is in READ-ONLY state. Lock Control TLV blocks can be replaced by Memory Control TLV, indicating the same memory areas for Type 2 Tag Platform in READ-ONLY state.

#### 2.3.3 Memory Control TLV

**[RQ_T2T_MEM_026]** The Memory Control TLV can be present inside the Type 2 Tag Platform and an NFC Forum Device SHALL be able to read and process it. It provides control information about the reserved areas where the reserved bytes are located and the size of the reserved bytes.

If the Type 2 Tag Platform is delivered by the vendors in READ-ONLY state, the NFC Forum Device MAY use the Memory Control TLV to indicate control information for reserved and lock areas.

**[RQ_T2T_MEM_027]** The encoding of the 3 TLV fields of Memory Control TLV is:

- T = `02h`
- L = `03h`
- V uniquely identifies the position and the size of the reserved area:
  - **Position (MSB)**: Codes the position inside the tag of the reserved area.
    - PagesAddr: Most significant nibble, coded as number of pages (`0h`=0 ... `Fh`=15)
    - ByteOffset: Least significant nibble, coded as number of bytes (`0h`=0 ... `Fh`=15)
  - **Size (middle byte)**: Coded as number of bytes (`1h`=1, `FFh`=255, `0h`=256). It indicates the size in bytes of the reserved area.
  - **Partial Page Control (LSB)**:
    - **[RQ_T2T_MEM_029]** BytesPerPage: Least significant nibble, coded as 2^n (`0h`=RFU, `1h`=1 ... `Fh`=15). It indicates the number of bytes per page.
    - Most significant nibble is RFU.

**[RQ_T2T_MEM_028]** The NFC Forum Device SHALL calculate the byte address (ByteAddr) of each reserved area as follows:

```
ByteAddr = PageAddr * 2^BytesPerPage + ByteOffset
```

#### 2.3.4 NDEF Message TLV

NDEF Message TLV is always present inside the Type 2 Tag Platform. It stores the NDEF message inside the Value field (see [NDEF]).

**[RQ_T2T_MEM_030]** The NFC Forum Device SHALL be able to read and process the first (or mandatory) NDEF message (see Section 6.4.1); further NDEF Message TLV blocks can be present.

**[RQ_T2T_MEM_031]** The encoding of the 3 TLV fields of NDEF Message TLV is:

- T = `03h`
- L = the size in bytes of the stored NDEF message
- V stores the NDEF message (see [NDEF])

An empty NDEF Message TLV is defined as an NDEF Message TLV with L field equal to `00h` and no V field.

### 2.3.5 Proprietary TLV

The Proprietary TLV contains proprietary information. A Type 2 Tag Platform contains zero, one, or more Proprietary TLVs. The NFC Forum Device MAY ignore the data contained in this TLV block:

- T = `FDh`
- L = the size in bytes of the proprietary data in the Value field
- V contains any proprietary data

#### 2.3.6 Terminator TLV

**[RQ_T2T_MEM_033]** The Terminator TLV can be present inside the Type 2 Tag Platform, and an NFC Forum Device SHALL be able to read and process it. The Terminator TLV is the last TLV block in the data area:

- T = `FEh`
- L is not present
- V is not present

## 3 RF Interface

The RF interface of the NFC Forum Device is defined in [ANALOG].

**[RQ_T2T_RFI_001]** The NFC Forum Device SHALL comply with the RF interface as defined in the relevant clauses of [ANALOG].

## 4 Framing / Transmission Handling

This section describes the framing (also called packet structures) and the transmission handling of the NFC Forum Device.

**[RQ_T2T_FTH_001]** The NFC Forum Device SHALL comply with the sequence format, the bit level coding, the frame format, the data and payload format, and the command set related to the Type 2 Tag Platform as defined in [DIGITAL], including the activation sequence of the Type 2 Tag Platform as defined in [ACTIVITY].

The NFC Forum Device SHALL comply with the commands and responses defined in Section 5.

## 5 Command Set

This section describes the command set of the NFC Forum Device. The Command Set is described in Section 9.5 of [DIGITAL].

### 5.1 READ

**[RQ_T2T_CSE_001]** The NFC Forum Device SHALL comply with the READ Command described in Section 9.6 of [DIGITAL].

| Field | Value |
|---|---|
| READ Command Code | `30h` |
| BNo (Block Number) | `00h` - `FFh` |
| READ Response | 16 bytes payload (Byte 1-16) |
| Error Response | NACK (4 bits) |

The READ command has command code `30h` and needs the block number (BNo) as a parameter. The Type 2 Tag Platform responds to a READ command by sending 16 bytes, starting from the block number defined in the READ command (e.g., if BNo is equal to `03h`, then blocks 3, 4, 5, and 6 are returned). In case of error, the Type 2 Tag Platform sends a NACK response.

**[RQ_T2T_CSE_002]** The READ command is unable to select the sector. The READ command reads blocks that belong to the currently selected sector. To select a different sector, the SECTOR SELECT command is used. To calculate the block number (BNo) from the byte address (ByteAddr):

```
BNo = ByteAddr / 4
SecNo = BNo / 256
BNo' = BNo mod 256
```

If BNo > 255, the NFC Forum Device SHALL use the SECTOR SELECT command first to switch to the correct sector (SecNo), then use the READ command with the adapted block number (BNo').

### 5.2 WRITE

**[RQ_T2T_CSE_004]** The NFC Forum Device SHALL comply with the WRITE Command described in Section 9.7 of [DIGITAL].

| Field | Value |
|---|---|
| WRITE Command Code | `A2h` |
| BNo (Block Number) | `00h` - `FFh` |
| Data | 4 bytes (Byte 3-6) |
| ACK Response | 4 bits |
| Error Response | NACK |

The WRITE command has the command code `A2h` followed by the block number (BNo) parameter.

**[RQ_T2T_CSE_005]** The NFC Forum Device SHALL use the WRITE command for programming data. This MAY be the CC bytes (see Section 6.1), the lock bytes, or the data area bytes.

**[RQ_T2T_CSE_006]** The NFC Forum Device SHALL use the WRITE command block-wise, programming 4 bytes at once.

If the WRITE command is executed successfully by the Type 2 Tag Platform, the ACK response is sent back. In case of error, the Type 2 Tag Platform sends a NACK response.

**[RQ_T2T_CSE_007]** The WRITE operation is block-wise (i.e., it always writes the 4 bytes of the whole block). The NFC Forum Device SHALL write the new byte values and overwrite with the same values the bytes that remain unchanged. The NFC Forum Device MAY read the block first (i.e., READ operation), if the values of the bytes that remain unchanged are not known in advance.

**[RQ_T2T_CSE_008]** To calculate the block number (BNo) from the byte address (ByteAddr):

```
BNo = ByteAddr / 4
SecNo = BNo / 256
BNo' = BNo mod 256
```

If BNo > 255, the NFC Forum Device SHALL use the SECTOR SELECT command first to switch to the correct sector (SecNo), then use the WRITE command with the adapted block number (BNo').

### 5.3 SECTOR SELECT

The NFC Forum Device SHALL comply with the SECTOR SELECT Command described in Section 9.7 of [DIGITAL].

| Packet | Field | Value |
|---|---|---|
| Packet 1 | Command Code | `C2h` |
| Packet 1 | Parameter | `FFh` (4 bits) |
| Packet 1 | Response | ACK |
| Packet 2 | SecNo | `00h` - `FEh` (`FFh` is RFU) |
| Packet 2 | Byte 2 | `FFh` |
| Packet 2 | Byte 3-4 | RFU (3 bytes) |
| Packet 2 | Response | Passive ACK or NACK |

**[RQ_T2T_CSE_013]** The NFC Forum Device SHALL use the SECTOR SELECT command to address physical memory bigger than 1 KB (>1024 bytes).

Using SECTOR SELECT, it is possible to select a specific memory sector. The size of each sector is 1 KB.

The SECTOR SELECT command is divided into two packets called Command Packet 1 and Command Packet 2.

**[RQ_T2T_CSE_015]** The Command Packet 1 contains the 1 byte command code (`C2h`), the 1 byte parameter (`FFh`), and the 2 bytes CRC. The NFC Forum Device SHALL send the SECTOR SELECT Command Packet 1 first. A Type 2 Tag Platform with memory smaller than 1KB answers with a NACK Response to a SECTOR SELECT Command Packet 1. Type 2 Tag Platform with memory bigger than 1KB answers with an ACK to a SECTOR SELECT Command Packet 1. After receiving an ACK, the NFC Forum Device SHALL send the SECTOR SELECT Command Packet 2.

**[RQ_T2T_CSE_017]** The first byte in the SECTOR SELECT Command Packet 2 is the chosen sector number (SecNo). The following 3 bytes are reserved for future use and set to `00h`. If the sector number is inside the addressable data memory, no further packet is sent (passive ACK Response), and the sector is selected accordingly by the Type 2 Tag Platform. A NACK Response is sent if the addressable data memory space is exceeded.

The chosen sector stays valid until a protocol infringement occurs or a new sector is addressed. The default sector after power up (and after a protocol infringement) is `00h` (called sector 0).

**[RQ_T2T_CSE_018]** The SECTOR SELECT command can select up to 254 different sectors: the SecNo range is from `00h` to `FEh` and the value `FFh` MUST be reserved for future use (RFU).

### 5.4 ACK and NACK

The NFC Forum Device SHALL comply with the ACK Response, Passive ACK Response, and NACK Response described in Section 9 of [DIGITAL].

## 6 NDEF Detection and Access

This section describes how the NFC Forum Device stores and accesses the NFC Forum data in the Type 2 Tag Platform.

### 6.1 NDEF Management

The NFC Forum Device reads the Capability Container (CC) to detect and access the NFC Forum defined data inside the Type 2 Tag Platform. The CC contains NFC Forum management data.

The CC is stored in the block 3 of the static or dynamic memory structure. The CC bytes can be written using the WRITE command (see Section 5.2). The 4 data bytes of the WRITE command and the current contents of the 4 CC bytes are bit-wise "OR-ed" and the result is the new contents of the CC bytes. This process is irreversible. If a bit is set to `1b`, it cannot be changed back to `0b` again.

**[RQ_T2T_NDA_001]** The NFC Forum Device SHALL NOT use the CC to store any application related data.

**[RQ_T2T_NDA_002, RQ_T2T_NDA_003]** The NFC Forum Device SHALL code the CC bytes of block 3 as follows:

1. **Byte 0** = `E1h` (magic number) to indicate that NFC Forum defined data is stored in the data area.
2. **Byte 1** = version number of this document supported by the Type 2 Tag Platform (see Section 6.1.1). The most significant nibble indicates the major version number and the least significant nibble indicates the minor version number. The version number of this specification has major version number equal to `1h` and minor version number equal to `0h` (i.e., the version is v1.0 and Byte 1 is equal to `10h`).
3. **Byte 2** indicates the memory size of the data area. The value of byte 2 multiplied by 8 is equal to the data area size in bytes. Examples:
   - 48 bytes = `06h`
   - 128 bytes = `10h`
   - 2040 bytes = `FFh`
4. **Byte 3** indicates the read and write access capability:
   - Most significant nibble (read access condition):
     - `0h` = read access granted without any security
     - `1h` to `7h` and `Fh` = reserved for future use
     - `8h` to `Eh` = proprietary
   - Least significant nibble (write access condition):
     - `0h` = write access granted without any security
     - `1h` to `7h` = reserved for future use
     - `8h` to `Eh` = proprietary
     - `Fh` = no write access granted at all

**Example CC bytes (block 3):**

| Byte 0 | Byte 1 | Byte 2 | Byte 3 |
|---|---|---|---|
| `E1h` | `10h` | `10h` | `00h` |

This example indicates: NFC Forum data present, version 1.0, 128 bytes data area, read/write access without security.

### 6.1.1 Version Treating

Byte 1 of the CC contains the version of the applied mapping document. The handling of different mapping document version numbers applied to the Type 2 Tag Platform (T2VNo) and implemented in the NFC Forum Device (NFCDevVNo):

| Case | Condition | Handling |
|---|---|---|
| 1 | Major NFCDevVNo = major T2VNo, minor NFCDevVNo >= minor T2VNo | Device SHALL access the tag and use all features |
| 2 | Major NFCDevVNo = major T2VNo, minor NFCDevVNo < minor T2VNo | Not all features may be accessible. Device SHALL use all its features and access the tag |
| 3 | Major NFCDevVNo < major T2VNo | Incompatible data format. Device SHALL reject this tag |
| 4 | Major NFCDevVNo > major T2VNo | Device might support previous versions. If supported, SHALL access; otherwise SHALL reject |

### 6.2 NDEF Storage

The data format of the NDEF message is defined in [NDEF]. The NDEF message is stored inside the value field of the NDEF Message TLV in the data area of the Type 2 Tag Platform.

### 6.3 Life Cycle

An NFC Forum Device MAY detect a Type 2 Tag Platform in different states. The state is reflected by the content of the Type 2 Tag Platform.

**[RQ_T2T_NDA_005]** The Type 2 Tag Platform can be in one of the following states: INITIALIZED, READ/WRITE, or READ-ONLY.

**[RQ_T2T_NDA_006]** If the Type 2 Tag Platform is not in a valid state according to the specification of the NFC Forum, the NFC Forum Device SHALL ignore the Type 2 Tag Platform and its data.

#### 6.3.1 INITIALIZED State

In this state the NFC Forum Device MAY modify the content of the NFC Forum defined data (i.e., NDEF Message TLV in the Type 2 Tag Platform).

**[RQ_T2T_NDA_007]** The NFC Forum Device SHALL detect a Type 2 Tag Platform in INITIALIZED state when all of the following are true:

- The CC area is set as described in Section 6.1 with byte 3 equal to `00h` (read/write access granted)
- The data area contains an NDEF Message TLV
- The length field of NDEF Message TLV is equal to `00h`

#### 6.3.2 READ/WRITE State

In this state, the NFC Forum Device MAY modify the content of the NFC Forum defined data.

**[RQ_T2T_NDA_008]** The NFC Forum Device SHALL detect a Type 2 Tag Platform in READ/WRITE state when all of the following are true:

- The CC area is set as described in Section 6.1 with byte 3 equal to `00h` (read/write access granted)
- The data area contains an NDEF Message TLV
- The length field of NDEF Message TLV is different from zero and equal to the actual length of the NDEF message in the value field

#### 6.3.3 READ-ONLY State

In this state, the CC and the whole data area are set to read-only.

**[RQ_T2T_NDA_009]** The NFC Forum Device SHALL detect a Type 2 Tag Platform in READ-ONLY state when all of the following are true:

- The CC area is set as described in Section 6.1 with byte 3 equal to `0Fh` (only read access granted)
- The data area contains an NDEF Message TLV
- The length field of NDEF Message TLV SHALL be different from zero and equal to the actual length of the NDEF message in the value field

> **Note:** To detect the READ-ONLY state, the lock bits are not checked.

### 6.4 Command Sequence Description

#### 6.4.1 NDEF Detection Procedure

**[RQ_T2T_NDA_010]** The NFC Forum Device SHALL use the NDEF detection procedure to detect the presence of an NDEF message inside a Type 2 Tag Platform.

The NDEF Message TLV that is found by the NDEF detection procedure is also called "mandatory NDEF Message TLV" or "first NDEF Message TLV".

**[RQ_T2T_NDA_011]** The NDEF detection procedure is:

1. Read the CC (block 3) using the READ command specified in Section 5.1.
2. If byte 0 is equal to `E1h`, byte 1 describes the right version number (see Section 6.1.1), and the most significant nibble of byte 3 in block 3 is equal to `0h`, then go to item 3. Otherwise, no NDEF data is detected in the Type 2 Tag Platform.
3. Read the data area sequentially using the READ command specified in Section 5.1, starting from block 4 and search for NDEF Message TLV. Stop searching as soon as a first NDEF Message TLV is found. If no NDEF message TLV is detected, the tag is not in a valid state.
4. If NDEF Message TLV is found:
   - If the length field is different from zero, the NDEF message is detected in the Type 2 Tag Platform.
   - If the length field is equal to zero, no NDEF Message is detected. The tag might be in an INITIALIZED state.

**[RQ_T2T_NDA_013]** If the data to be read exceeds one or more sectors, the NFC Forum Device SHALL use the SECTOR SELECT command.

**[RQ_T2T_NDA_012]** During the NDEF detection procedure, the NFC Forum Device SHALL ignore and jump over reserved memory areas or dynamic lock bit areas indicated by Memory Control TLVs or Lock Control TLVs.

> **Note:** The NDEF detection procedure does not relate to a valid NDEF message. It reads the length of the stored NDEF data and does not parse the NDEF data itself.

#### 6.4.2 NDEF Read Procedure

The NDEF read procedure makes use of the READ command.

**[RQ_T2T_NDA_014]** The NFC Forum Device SHALL use the NDEF read procedure to read the NDEF message after having detected the NDEF message using the NDEF detection procedure.

**[RQ_T2T_NDA_015]** If the NDEF detection procedure does not detect the presence of the NDEF message inside the value field of the first NDEF Message TLV, the NFC Forum Device SHALL NOT use the NDEF read procedure.

**[RQ_T2T_NDA_016]** The NDEF read procedure uses one or more READ commands to retrieve the whole NDEF message from NDEF Message TLV. The length of the NDEF message is provided from the length field of NDEF Message TLV.

**[RQ_T2T_NDA_018]** If the data to be read exceeds one or more sectors, the NFC Forum Device SHALL use the SECTOR SELECT command.

**[RQ_T2T_NDA_017]** During the NDEF read procedure, the NFC Forum Device SHALL ignore and jump over reserved memory areas or dynamic lock bit areas indicated by Memory Control TLVs or Lock Control TLVs.

#### 6.4.3 NDEF Write Procedure

**[RQ_T2T_NDA_019]** The NFC Forum Device SHALL use the NDEF write procedure to write NFC Forum defined data (i.e., the NDEF message inside the first NDEF Message TLV of the Type 2 Tag Platform).

**[RQ_T2T_NDA_020]** The NFC Forum Device SHALL only write the NDEF message into Type 2 Tag Platform in INITIALIZED or READ/WRITE state.

**[RQ_T2T_NDA_021]** During the NDEF write procedure, the NFC Forum Device SHALL ignore and jump over reserved memory areas or dynamic lock bit areas indicated by Memory Control TLVs or Lock Control TLVs.

**[RQ_T2T_NDA_022]** The NDEF write procedure is:

1. Check if the Type 2 Tag Platform is in INITIALIZED or READ/WRITE state, and use the NDEF detection procedure.
2. If the Type 2 Tag Platform is in INITIALIZED or READ/WRITE state, the first NDEF Message TLV is found, and the available memory size for NDEF Message TLV is big enough to contain the NDEF message, the operations below are allowed in the following order using one or more WRITE commands:
   a. The length field of the found NDEF Message TLV is set to one byte long and the value of the length field is set to `00h`.
   b. The new NDEF message is written in the memory area starting from: the 2nd byte after the tag field if the new NDEF Message length is less than 255 bytes, or fourth bytes after the tag field if the new NDEF Message length is bigger than 254 bytes.
   c. The 1 or 3 bytes of the length field of the found NDEF Message TLV is updated with the length of the new NDEF message.
3. The Terminator TLV is written in the next byte after the first NDEF Message TLV using the WRITE command, if the NDEF Message TLV block does not end at the last byte of the available data area.

**[RQ_T2T_NDA_023]** If the data to be read or written exceeds one or more sectors, the NFC Forum Device SHALL use the SECTOR SELECT command.

> **Note:** The NDEF write procedure overwrites the first NDEF Message TLV and makes unusable the TLV blocks that were stored after it.

#### 6.4.4 State Changes

The possible state changes (also called transitions) performed by the NFC Forum Device:

- Transition from INITIALIZED to READ/WRITE
- Transition from INITIALIZED to READ-ONLY
- Transition from READ/WRITE to READ-ONLY

```
                    +--------------+
                    | INITIALIZED  |
                    +------+-------+
                           |
              +------------+------------+
              |                         |
              v                         v
     +--------+--------+      +--------+--------+
     |   READ/WRITE    +----->|    READ-ONLY    |
     +-----------------+      +-----------------+
```

**[RQ_T2T_NDA_024]** The NFC Forum Device SHALL be able to perform the three transitions for static and dynamic memory structure.

##### 6.4.4.1 Transitions from INITIALIZED to READ/WRITE

**[RQ_T2T_NDA_025]** To perform the transition from INITIALIZED to READ/WRITE, the NFC Forum Device SHALL use the NDEF write procedure to replace the empty NDEF Message TLV with a non-empty NDEF Message TLV (length field different from zero).

The NFC Forum Device MAY perform the transition only if the Type 2 Tag Platform is in INITIALIZED state; otherwise, it SHALL NOT perform it.

The transition from READ/WRITE to INITIALIZED is not defined. To delete or remove the NDEF message in NDEF Message TLV, the NFC Forum Device MAY write an empty NDEF message (see Appendix A).

##### 6.4.4.2 Transitions from READ/WRITE to READ-ONLY

**[RQ_T2T_NDA_026]** To perform the transition from READ/WRITE to READ-ONLY, the NFC Forum Device SHALL set Byte 3 of the CC to `0Fh` and all lock bits to `1b` (including static and possible dynamic lock bits).

**[RQ_T2T_NDA_027]** The NFC Forum Device MAY perform the transition only if the Type 2 Tag Platform is in READ/WRITE state; otherwise, it SHALL NOT perform it.

**[RQ_T2T_NDA_028]** If the Type 2 Tag Platform has a dynamic memory structure as indicated by the CC byte 2 value bigger than `06h`, the NFC Forum Device SHALL do the following operations to set to `1b` the dynamic lock bits:

1. Check if any Lock Control TLV(s) is present in the data area.
2. If one or more Lock Control TLVs are present, set the dynamic lock bits identified by these Lock Control TLVs to `1b`.
3. If no Lock Control TLV is present, set the dynamic lock bits identified by the default setting of the dynamic lock bits to `1b`.

**[RQ_T2T_NDA_029]** For the WRITE command, the reading of not completely updated blocks SHALL be done by the NFC Forum Device first.

**[RQ_T2T_NDA_030]** If the data to be read or written exceeds one or more sectors, the NFC Forum Device SHALL use the SECTOR SELECT command.

##### 6.4.4.3 Transition from INITIALIZED to READ-ONLY

**[RQ_T2T_NDA_031]** To perform the transition from INITIALIZED to READ-ONLY, the NFC Forum Device SHALL execute the following steps:

1. The transition from INITIALIZED to READ/WRITE (see Section 6.4.4.1)
2. The transition from READ/WRITE to READ-ONLY (see Section 6.4.4.2)

The NFC Forum Device MAY perform the transition only if the Type 2 Tag Platform is in INITIALIZED state; otherwise, it SHALL NOT perform it.

## Appendix A: Empty NDEF Message

An empty NDEF message (see [NDEF]) is defined as an NDEF message composed of one NDEF record. The NDEF record uses the NDEF short-record layout (SR=1b) with:

- Type Name Format (TNF) field value = `00h` (empty, TYPE_LENGTH=`00h`, PAYLOAD_LENGTH=`00h`)
- No ID_LENGTH field (IL=0b)
- MB=1b
- ME=1b
- CF=0b

The empty NDEF record (i.e., the empty NDEF message) is composed of 3 bytes and it is equal to `D00000h`.

## Appendix B: Memory Structure Examples

### B.1 Example of Static Memory Structure

A static memory structure with 16 blocks in INITIALIZED state:

- All lock bits set to `0b`: Lock0 = `00h`, Lock1 = `00h`
- CC:
  - CC0 = `E1h` (NDEF data present)
  - CC1 = `10h` (version 1.0)
  - CC2 = `06h` (48 bytes data area)
  - CC3 = `00h` (read/write access granted)
- Data area contains 2 TLV blocks:
  - NDEF Message TLV: T = `03h`, L = `00h` (empty)
  - Terminator TLV: T = `FEh`

### B.2 Example of Dynamic Memory Structure

A dynamic memory structure with 32 blocks (k = 31) and 4 blocks of reserved data at the end in INITIALIZED state:

- All lock bits set to `0b`: Lock0 = Lock1 = Lock2 = `00h`
- CC:
  - CC0 = `E1h` (NDEF data present)
  - CC1 = `10h` (version 1.0)
  - CC2 = `0Ch` (96 bytes data area)
  - CC3 = `00h` (read/write access granted)
- Data area contains 4 TLV blocks:
  - **Lock Control TLV**: T = `01h`, L = `03h`, V = `E00633h`
    - ByteAddr = PageAddr * 2^BytesPerPage + ByteOffset = 14 * 2^3 + 0 = 112
    - Position = `E0h` (PageAddr = `Eh`, ByteOffset = `0h`)
    - Size = `06h`
    - PageControl = `33h` (BytesPerPage = `3h` = 8 bytes, BytesLockedPerLockBit = `3h` = 8 bytes)
  - **Memory Control TLV**: T = `02h`, L = `03h`, V = `E10F03h`
    - ByteAddr = 14 * 2^3 + 1 = 113
    - Position = `E1h` (PageAddr = `Eh`, ByteOffset = `1h`)
    - Size = `0Fh`
    - PageControl = `03h` (BytesPerPage = `3h`, MSN = `0h` RFU)
  - **NDEF Message TLV**: T = `03h`, L = `00h` (empty)
  - **Terminator TLV**: T = `FEh`

## Appendix C: Examples of Command Flow

The commands and the responses are written in hexadecimal form with a space between each byte (e.g., `30 F3 AB 9C`) without the "h" character at the end.

### C.1 Static Memory Structure Examples

The following examples are based on static memory structure.

### C.2 Positive Detection of NDEF Message

A READ command is issued to read blocks 3 to 6 (BNo = 3-6):

```
Response: E1 10 06 00 03 03 D0 00 00 FE Data6...Data11 CRC0 CRC1
```

- `E1h` = CC0: NDEF data present
- `10h` = CC1: version 1.0
- `06h` = CC2: 48 bytes data area
- `00h` = CC3: read/write access
- `03h` = T field of NDEF Message TLV
- `03h` = L field (3 bytes value present)
- `D00000h` = empty NDEF message (see Appendix A)
- `FEh` = Terminator TLV

The NDEF message is detected because the L field of NDEF Message TLV is different from `00h`.

### C.3 Negative Detection of NDEF Message

```
Response: E1 10 06 00 03 00 FE Data3...Data11 CRC0 CRC1
```

- `00h` = L field indicates no value field present (length = 0)

The NDEF message is not detected because the L field of NDEF Message TLV is equal to `00h`.

### C.4 Write of an NDEF message in the Data Area

Type 2 Tag Platform in INITIALIZED state. An empty NDEF message `D00000h` is written inside an NDEF Message TLV starting from block 4.

**Step 1 - READ block 4:**
```
Command:  30 04 CRC0 CRC1
Response: 03 00 FE Data3...Data15 CRC0 CRC1
```

**Step 2 - WRITE block 4 (set L field to `00h`, write first 2 bytes of V field):**
```
Command:  A2 04 03 00 D0 00 CRC0 CRC1
Response: Ah (ACK)
```

**Step 3 - WRITE block 5 (last byte of V field + Terminator TLV):**
```
Command:  A2 05 00 FE Data6 Data7 CRC0 CRC1
Response: Ah (ACK)
```

**Step 4 - WRITE block 4 (update L field to `03h`):**
```
Command:  A2 04 03 03 D0 00 CRC0 CRC1
Response: Ah (ACK)
```

### C.5 Dynamic Memory Structure Examples

The following examples are based on dynamic memory structure.

### C.6 Positive Detection of NDEF Message (Dynamic)

```
Response: E1 10 0C 00 01 03 C0 01 31 02 03 C1 0F 30 03 03 CRC0 CRC1
```

- `E1h` = CC0: NDEF data present
- `10h` = CC1: version 1.0
- `0Ch` = CC2: 96 bytes data area
- `0103C00131h` = Lock Control TLV
- `0203C10F30h` = Memory Control TLV
- `03h` = T field of NDEF Message TLV
- `03h` = L field (3 bytes value present)

### C.7 Write of an NDEF message (Dynamic)

NDEF Message TLV found in Byte 2 of block 6.

**Step 1 - READ block 6:**
```
Command:  30 06 CRC0 CRC1
Response: 0F 30 03 00 FE Data13...Data23 CRC0 CRC1
```

**Step 2 - WRITE block 6 (set L field to `00h`):**
```
Command:  A2 06 0F 30 03 00 CRC0 CRC1
Response: Ah (ACK)
```

**Step 3 - WRITE block 7 (V field + Terminator TLV):**
```
Command:  A2 07 D0 00 00 FE CRC0 CRC1
Response: Ah (ACK)
```

**Step 4 - WRITE block 6 (update L field to `03h`):**
```
Command:  A2 06 0F 30 03 03 CRC0 CRC1
Response: Ah (ACK)
```

## Appendix D: Type 2 Tag Platform State Machine

The state machine of the NFC Forum Device emulating the Type 2 Tag Platform.

### State Transitions

| Begin State | Trigger | End State |
|---|---|---|
| POWER-OFF | Remote Field Present | IDLE |
| IDLE | SENS_REQ, ALL_REQ | READY-A |
| READY-A | SDD_REQ CL1 (double/triple NFCID1) | READY-A' |
| READY-A | SEL_REQ CL1 (single NFCID1) | ACTIVE_A |
| READY-A' | SDD_REQ CL2 (triple NFCID1) | READY-A'' |
| READY-A' | SEL_REQ CL2 (double NFCID1) | ACTIVE_A |
| READY-A'' | SEL_REQ | ACTIVE_A |
| ACTIVE_A | Valid READ/WRITE | CARD_EMULATION_2 |
| ACTIVE_A | Valid SECTOR SELECT Pkt 1 | SECTOR_SELECT |
| ACTIVE_A | OTHER | IDLE |
| ACTIVE_A | SLP_REQ | SLEEP_A |
| CARD_EMULATION_2 | Valid READ/WRITE | CARD_EMULATION_2 |
| CARD_EMULATION_2 | Valid SECTOR SELECT Pkt 1 | SECTOR_SELECT |
| CARD_EMULATION_2 | OTHER | IDLE |
| CARD_EMULATION_2 | SLP_REQ | SLEEP_A |
| SECTOR_SELECT | Valid SECTOR SELECT Pkt 2 | CARD_EMULATION_2 |
| SECTOR_SELECT | OTHER | IDLE |

The same transitions apply for the starred variants (ACTIVE_A*, CARD_EMULATION_2*, SECTOR_SELECT*) when entering from SLEEP_A state via ALL_REQ, with the difference that OTHER transitions return to SLEEP_A instead of IDLE.

### Requirements

**Requirements 1: ACTIVE_A and ACTIVE_A* Sub-states**

- Upon receipt of a Valid READ/WRITE Command, the NFC Forum Device HAS TO send a response and enter the CARD_EMULATOR_2 (or CARD_EMULATOR_2*) Sub-state.
- In case of OTHER, the NFC Forum Device HAS TO refrain from sending a Response and return to IDLE (or SLEEP_A) State.
- Upon receipt of a Valid SLP_REQ Command, the NFC Forum Device HAS TO enter the SLEEP_A Sub-state.
- Upon receipt of a Valid SECTOR SELECT Command Packet 1, the NFC Forum Device HAS TO send a response and enter the SECTOR_SELECT (or SECTOR_SELECT*) Sub-state.

**Requirements 2: CARD_EMULATOR_2 and CARD_EMULATOR_2* Sub-states**

- Upon receipt of a Valid READ/WRITE Command, the NFC Forum Device HAS TO send the Response and stay in the current Sub-state.
- In case of OTHER, return to IDLE (or SLEEP_A) State.
- Upon receipt of a Valid SLP_REQ Command, enter SLEEP_A Sub-state.
- Upon receipt of a Valid SECTOR SELECT Command Packet 1, enter SECTOR_SELECT (or SECTOR_SELECT*) Sub-state.

**Requirements 3: SECTOR_SELECT and SECTOR_SELECT* Sub-states**

- Upon receipt of a Valid SECTOR SELECT Command Packet 2, enter CARD_EMULATION_2 (or CARD_EMULATION_2*) Sub-state.
- In case of OTHER, return to IDLE (or SLEEP_A) State.

> **Note:** Additional proprietary Commands are allowed in the CARD_EMULATOR_2 or CARD_EMULATOR_2* Sub-state.
