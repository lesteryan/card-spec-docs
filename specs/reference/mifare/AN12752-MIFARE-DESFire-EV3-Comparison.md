---
title: "MIFARE DESFire EV3 Feature and Functionality Comparison"
standard: AN12752
version: "1.4"
publisher: NXP Semiconductors
topic: Feature comparison between MIFARE DESFire EV1, EV2, and EV3
---

# MIFARE DESFire EV3 Feature and Functionality Comparison

## 1 Introduction

MIFARE DESFire EV3 is the successor of MIFARE DESFire EV2, [2].

Additionally, MIFARE DESFire EV3 is the latest member of the MIFARE DESFire family. The MIFARE DESFire family offers products which are based on a flexible, secure and scalable platform, offering continuous innovation and the important aspects security as well as privacy. Extending the MIFARE DESFire EV2 which is a very powerful, flexible and complex platform for dynamic multi-application use cases, the MIFARE DESFire EV3 offers even more advanced hardware and software implementation on a brand new IC.

MIFARE DESFire EV3 is covering all well-known commands and features from MIFARE DESFire EV2, plus adding some new features like Transaction Timer and Secure Dynamic Messaging on top [1].

In this document the detailed comparison of the products MIFARE DESFire EV3, MIFARE DESFire EV2 and EV1 is presented and all different functionalities are outlined.

### 1.1 About the content of this document

This document addresses developers, project leaders and system integrators who have a general technical understanding or are already familiar with the MIFARE DESFire product family. Knowledge of the reader terminal infrastructure or complete service infrastructure is good to have.

Please note that this document does not cover the general working principle of the MIFARE DESFire EV3, but only gives a high-level functional overview and comparison to the MIFARE DESFire EV2 product. Read Ref [1] in order to get the full overview and description of MIFARE DESFire EV3 and the associated command set.

This application note is a supplementary document for implementations using the MIFARE DESFire EV3. Should there be any confusion, please check the MIFARE DESFire EV3 data sheet Ref [1].

### 1.2 Structure of this document

This document describes the relevant information for being able to compare the products MIFARE DESFire EV3, MIFARE DESFire EV1 / EV2, starting with an Introduction.

In Section 2.1, the key differences of the products will be outlined and supported commands are listed.

In the following Section 3, all key management relevant infos are discussed.

Section 4 highlights configuration settings of the IC.

Application management and application level functionality are discussed in Section 5.

Functionality related to file management is compared in Section 6.

The advanced and new features are finally discussed in Section 7.

## 2 Key differences

This section highlights the most important differences between MIFARE DESFire EV1, MIFARE DESFire EV2 and its successor MIFARE DESFire EV3. Starting with an overview of the feature differences and followed by the differences of available and supported commands.

### 2.1 Key and feature differences

| Item | MIFARE DESFire EV2 | MIFARE DESFire EV3 |
|------|---------------------|---------------------|
| Application deletion using the DAMMAC | Not Supported | New Feature (See Section 4.4.2) |
| Secure Dynamic Messaging and Mirroring | Not Supported | New Feature (See Section 7.5) |
| Transaction Timer | Not Supported | New Feature (See Section 7.4) |

### 2.2 Supported commands

| Command Name | Command Code | EV1 | EV2 | EV3 |
|---|---|---|---|---|
| Authenticate | `0x0A` | Yes | Yes | Yes |
| AuthenticateISO | `0x1A` | Yes | Yes | Yes |
| AuthenticateAES | `0xAA` | Yes | Yes | Yes |
| AuthenticateEV2First | `0x71` | - | Yes | Yes |
| AuthenticateEV2NonFirst | `0x77` | - | Yes | Yes |
| FreeMem | `0x6E` | Yes | Yes | Yes |
| Format | `0xFC` | Yes | Yes | Yes |
| SetConfiguration | `0x5C` | Yes | Yes | Yes but differences |
| GetVersion | `0x60` | Yes | Yes | Yes |
| GetCardUID | `0x51` | Yes | Yes | Yes |
| ChangeKey | `0xC4` | Yes | Yes | Yes |
| ChangeKeyEV2 | `0xC6` | - | Yes | Yes |
| InitializeKeySet | `0x56` | - | Yes | Yes |
| FinalizeKeySet | `0x57` | - | Yes | Yes |
| RollKeySet | `0x55` | - | Yes | Yes |
| GetKeySettings | `0x45` | Yes | Yes | Yes |
| ChangeKeySettings | `0x54` | Yes | Yes | Yes |
| GetKeyVersion | `0x64` | Yes | Yes | Yes |
| CreateApplication | `0xCA` | Yes | Yes | Yes (KeySett3 parameter) |
| DeleteApplication | `0xDA` | Yes | Yes | Yes but differences in how a delegated application can be deleted |
| CreateDelegatedApplication | `0xC9` | - | Yes | Yes (KeySett3 parameter) |
| SelectApplication | `0x5A` | Yes | Yes | Yes |
| GetApplicationIDs | `0x6A` | Yes | Yes | Yes |
| GetDFNames | `0x6D` | Yes | Yes | Yes |
| GetDelegatedInfo | `0x69` | - | Yes | Yes |
| CreateStdDataFile | `0xCD` | Yes | Yes | Yes |
| CreateBackupDataFile | `0xCB` | Yes | Yes | Yes |
| CreateValueFile | `0xCC` | Yes | Yes | Yes |
| CreateLinearRecordFile | `0xC1` | Yes | Yes | Yes |
| CreateCyclicRecordFile | `0xC0` | Yes | Yes | Yes |
| CreateTransactionMACFile | `0xCE` | - | Yes | Yes |
| DeleteFile | `0xDF` | Yes | Yes | Yes |
| GetFileIDs | `0x6F` | Yes | Yes | Yes |
| GetISOFileIDs | `0x61` | Yes | Yes | Yes |
| GetFileSettings | `0xF5` | Yes | Yes | Yes (response for Standard, Backup and Value File) |
| GetFileCounters | `0xF6` | - | Yes | Yes, new command |
| ChangeFileSettings | `0x5F` | Yes | Yes | Yes, but differences in FileOption and new additional parameters |
| ReadData | `0xBD` / `0xAD` | Yes | Yes | Yes |
| WriteData | `0x3D` / `0x8D` | Yes | Yes | Yes |
| GetValue | `0x6C` | Yes | Yes | Yes |
| Credit | `0x0C` | Yes | Yes | Yes |
| Debit | `0xDC` | Yes | Yes | Yes |
| LimitedCredit | `0x1C` | Yes | Yes | Yes |
| ReadRecords | `0xBB` / `0xAB` | Yes | Yes | Yes |
| WriteRecord | `0x3B` / `0x8B` | Yes | Yes | Yes |
| UpdateRecord | `0xDB` / `0xBA` | - | Yes | Yes |
| ClearRecordFile | `0xEB` | Yes | Yes | Yes |
| CommitTransaction | `0xC7` | Yes | Yes | Yes |
| AbortTransaction | `0xA7` | Yes | Yes | Yes |
| CommitReaderID | `0xC8` | - | Yes | Yes but new response parameters depending on the Option byte |
| ISOSelectFile | `0xA4` | Yes | Yes | Yes |
| ISOReadBinary | `0xB0` | Yes | Yes | Yes |
| ISOUpdateBinary | `0xD6` | Yes | Yes | Yes |
| ISOReadRecord | `0xB2` | Yes | Yes | Yes |
| ISOAppendRecord | `0xE2` | Yes | Yes | Yes |
| ISOGetChallenge | `0x84` | Yes | Yes | Yes |
| ISOExternalAuthenticate | `0x82` | Yes | Yes | Yes |
| ISOInternalAuthenticate | `0x88` | Yes | Yes | Yes |
| ISOSelectFile (VC) | `0xA4` | - | Yes | Yes |
| ISOExternalAuthenticate (VC) | `0x82` | - | Yes | Yes |
| PreparePC | `0xF0` | - | Yes | Yes |
| ProximityCheck | `0xF2` | - | Yes | Yes |
| VerifyPC | `0xFD` | - | Yes | Yes |
| Read_Sig | `0x3C` | Yes | Yes | Yes |

## 3 Keys and key management

This chapter compares the differences in the available keys and key management scenarios between MIFARE DESFire EV2 and MIFARE DESFire EV3.

### 3.1 PICC keys

| Key | Key Number | EV1 | EV2 | EV3 | Comment |
|-----|-----------|-----|-----|-----|---------|
| PICC Master Key | `0x00` | Yes | Yes | Yes | Similar functionality |
| Originality Keys | `0x01`, `0x02`, `0x03`, `0x04` | - | Yes | Yes | Keys for the Originality Check feature, written into the IC during manufacturing |
| DAM Keys | `0x10`, `0x11`, `0x12` | - | Yes | Yes | Keys for the delegated application management |
| NXP DAM Keys | `0x18`, `0x19`, `0x1A` | - | Yes | Yes | Keys for the delegated application management by NXP, through the App Xplorer with NXP as card issuer |
| VC and PC Keys | `0x20`, `0x21`, `0x22`, `0x23` | - | Yes | Yes | Keys for the virtual card and proximity check features |
| Application Default Key | - | - | Yes | Yes | Default key value with which all application keys are initialized, once a new application is created on PICC level |

### 3.2 Application keys

The application key set concept is the same in MIFARE DESFire EV3 as it is already well-known from MIFARE DESFire EV2.

One application on MIFARE DESFire EV3 can have up to 16 keysets, with each keyset holding up to 14 keys. The number of keysets and keys per keyset can be defined during application creation. At a time, only one keyset is active. There is a process defined to role from one to the other keyset dynamically. On MIFARE DESFire EV1 only one keyset is available, not multiple ones.

Multiple application keysets are available for standard applications, created with the CreateApplication command, and also available for delegated applications, created with the CreateDelegatedApplication command.

The default key value for applications keys is taken from the Application Default Key which is available on PICC level. This default key value is used for initializing all application keys with the same value, once a new application is created with the CreateApplication command.

When creating a new delegated application with the CreateDelegatedApplication command, the default key value for the applications keys is defined directly in the command, but not coming from the Application Default Key from PICC level.

Keyset rolling can be used inside an application on MIFARE DESFire EV2 and MIFARE DESFire EV3 in the same way. Keyset rolling is needed for switching from one currently used keyset, to another keyset in a very fast and secure way. This keyset rolling can be done securely in the field, if the keyset personalization process has been completed during the application personalization process.

Keyset rolling was not available on MIFARE DESFire EV1.

## 4 Configuration and settings on PICC level

### 4.1 PICC level memory size

The non-volatile flash-based memory, that is available for user data, is allocated in a page size of 256 bytes on MIFARE DESFire EV3. The complete user memory is available for application and file creation (including overhead). All PICC level keys and configuration data are located outside the user memory.

| Product type | 2 kB | 4 kB | 8 kB | 16 kB |
|---|---|---|---|---|
| MIFARE DESFire EV1 | 2304 bytes | 4864 bytes | 7936 bytes | - |
| MIFARE DESFire EV2 | 2560 bytes | 5120 bytes | 8192 bytes | 16384 bytes |
| MIFARE DESFire EV3 | 2560 bytes | 5120 bytes | 8192 bytes | 16384 bytes |

### 4.2 Configuration settings on PICC level

MIFARE DESFire EV3 offers the SetConfiguration command for configuring features on PICC as well as on Application level. Most options of this command are the same as already known from MIFARE DESFire EV2, but some more functionality was added additionally.

| Option | Bit Index and Meaning | EV1 | EV2 | EV3 |
|--------|----------------------|-----|-----|-----|
| `0x00` | Bit 6 - 4-byte NUID configuration | - | Yes | Yes (Setting a 4-byte NUID for the PICC) |
| `0x00` | Bit 5 - Random ID configuration | - | Yes | Yes (Configuring the format of the Random ID: ISO compliant or legacy Random ID format) |
| `0x00` | Bit 4 - Error code binding | - | Yes | Yes |
| `0x00` | Bit 3 - AuthVCMandatory | - | Yes | Yes |
| `0x00` | Bit 2 - PCMandatory | - | Yes | Yes |
| `0x00` | Bit 1 - Random ID enablement | Yes | Yes | Yes |
| `0x00` | Bit 0 - Format disabling | Yes | Yes | Yes |
| `0x01` | Updating the PICCAppDefaultKey | - | Yes | Yes |
| `0x02` | Setting a user-defined ATS | Yes | Yes | Yes |
| `0x03` | Setting a user-defined SAK | - | Yes | Yes |
| `0x04` | Secure Messaging configuration | - | Yes | Yes |
| `0x05` | 71...64 - VCTID Override | - | Yes | Yes (VC Type Identifier Override) |
| `0x05` | 55...48 - PDCap 1.2 | - | Yes | Yes |
| `0x05` | 39...32 - PDCap 2.2 | - | - | Yes (TransactionTimer enablement and configuration) |
| `0x05` | 15...8 - PDCap 2.5 | - | Yes | Yes |
| `0x05` | 7...0 - PDCap 2.6 | - | Yes | Yes |
| `0x06` | VCIID configuration | - | Yes | Yes (VCIID reconfiguration: Changing the default ISO DF Name for MIFARE DESFire to a customized one) |
| `0x0C` | ATQA configuration | - | - | Yes (User ATQA: Defining a customized ATQA value) |

### 4.3 Retrieving the Card UID

The GetCardUID command which is already well-known from MIFARE DESFire EV1 and EV2 is existing in the same way also on MIFARE DESFire EV3.

### 4.4 Application management

#### 4.4.1 Application creation

On MIFARE DESFire EV3, two ways for application creation are existing - the CreateApplication command for creating a standard application by the card owner, or CreateDelegatedApplication command for creating a delegated application by a third party application provider.

The two mentioned commands have the same purpose and functionality as they already had on MIFARE DESFire EV2. But on MIFARE DESFire EV3 some minor functional add-ons were included in the command parameters.

One parameter of the commands, which was extended is the parameter KeySett3:

| Parameter | Bit Index and Meaning | EV2 | EV3 |
|-----------|----------------------|-----|-----|
| KeySett3 | 4 - Application deletion with Application MasterKey | NOT supported | Application deletion with the Application MasterKey can be always enabled, independent of the PICCKeySettings |
| KeySett3 | 2 - Application-specific capability data | Yes | Enabling / disabling capability data |
| KeySett3 | 1 - Application-specific VC keys | Yes | Enabling / disabling VC keys |
| KeySett3 | 0 - Application keysets | Supported | Enabling / disabling multiple application keysets |

On MIFARE DESFire EV1 in contrast, only the CreateApplication command was available.

#### 4.4.2 Application deletion

The application deletion functionality on MIFARE DESFire EV3 was extended, with one more possible way of deletion. Option 1 and 2 were already well-known and Option 3 was added for an easier deletion of delegated applications:

1. On PICC Level: Application deletion after authentication with PICCMasterKey
2. On Application Level: Application deletion (standard and delegated application) after authentication with ApplicationMasterKey
3. On PICC Level: Delegated application deletion after authentication with PICCDAMAuthKey

## 5 Application level functionality

### 5.1 Application configuration

On application level, MIFARE DESFire EV3 offers the same configuration options and settings as were already available on MIFARE DESFire EV2. Some new options have been added additionally, which can be seen in the options of the SetConfiguration command, in Section 4.

### 5.2 File types and their configurability

MIFARE DESFire EV3 offers the six already well-known file types which were already available on MIFARE DESFire EV2.

The file access rights and, also the possibility of having multiple file access right sets per file, remain in the same already known way.

As new available feature, one of the available file types support the so-called Secure Dynamic Messaging and Mirroring on MIFARE DESFire EV3:

- Standard Data File

For enabling the mentioned feature, the FileOption parameter of the file creation command needs to be set accordingly:

| Parameter | Bit Index and Meaning | EV1 | EV2 | EV3 |
|-----------|----------------------|-----|-----|-----|
| FileOption | 7 - Additional Access Rights | NOT Supported | Yes | Yes (Enabling additional access right sets for this file) |
| FileOption | 6 - Secure Dynamic Messaging & Mirroring | NOT Supported | NOT Supported | Supported for Standard Data File (Enabling the SDM functionality) |
| FileOption | 1...0 - Communication Mode | Yes | Yes | Yes (Set the communication mode: Plain, MACed, Fully Encrypted) |

#### 5.2.1 File settings and options

The file settings are chosen during the creation of the file, as outlined in Section 5.2.

For again retrieving the file settings from the IC, the GetFileSettings command is available.

The GetFileSettings command returns the already known settings in the same way as it was already done for MIFARE DESFire EV2 for these file types:

- Linear Record File
- Cyclic Record File
- Transaction MAC File

For the Standard Data File, which additionally supports the Secure Dynamic Messaging (SDM) feature on MIFARE DESFire EV3, all SDM relevant parameters and settings are returned.

The SDM parameters are listed below:

| SDM Parameter | Description |
|---------------|-------------|
| SDM Options | Bit settings for indicating whether SDM-specific options like the VCUID mirroring, SDMReadCtr, SDMReadCtrLimit, SDMEncFileData are enabled or disabled |
| SDM Access Rights | Access rights for the SDM-specific data and the mirrored data (Meta Data Read access and SDM File Read access) |
| VCUID Offset | Mirror position for the VCUID (LSB first) |
| SDM Read Ctr Offset | Mirror position for the SDM Read Counter (LSB first) |
| PICC Data Offset | Mirror position for encrypted PICC Data (LSB first) |
| SDM MAC Input Offset | Offset in the file where the SDM MAC computation starts (LSB first) |
| SDM ENC Offset | Mirror position for the SDM ENC (LSB first) |
| SDM ENC Length | Length of the SDM ENC File Data (LSB first) |
| SDM MAC Offset | Mirror position for the SDM MAC |
| SDM Read Ctr Limit | The limit of the SDMReadCtr. Limiting the number of reads that can be done with a single device applying Secure Dynamic Messaging. Main use case is to limit the number of usage from the card side. |

For retrieving file counters from Standard Data Files on MIFARE DESFire EV3 that are related to the Secure Dynamic Messaging, the command GetFileCounters is available for execution.

This command returns the SDMReadCtr (LSB first) of the targeted file.

For changing all available file options and settings, the dedicated ChangeFileSettings command can be used.

Using this well-known command from MIFARE DESFire EV1 and EV2, all possible file settings can be changed. The available settings that can be modified are different between all available file types. For MIFARE DESFire EV3 the command is fully backward compatible and has been extended with the optional settings for configuring new IC features.

## 6 File level functionality

All file level commands which are intended to execute data manipulation, are already well-known from the older MIFARE DESFire versions. On MIFARE DESFire EV3, the same commands can be utilized.

For data exchange, MIFARE DESFire EV3 supports a frame size of up to 256 bytes. The default frame size equals 64 bytes, but can be extended or reduced by using the SetConfiguration command and modifying the relevant T0 byte inside the ATS.

MIFARE DESFire EV3 also supports two different chaining modes: ISO/IEC 14443-4 chaining or native chaining (using `0xAF`).

### 6.1 File access rights

As already well-known from MIFARE DESFire EV1 and EV2, the file access rights management is implemented in the same way for MIFARE DESFire EV3.

Every file can be associated with 4 basic access rights:

- Read
- Write
- ReadWrite
- ChangeConfiguration

These 4 access rights form one so called access condition set. Every file can be optionally equipped with up to 8 access condition sets. Each set is containing three access conditions: one for each of Read, Write and ReadWrite. The first set is called the mandatory set as it needs to be always present for every file and is already defined during file creation. The ChangeConfiguration access right is only available in the first, mandatory access condition set as it can only be available once for each file.

**File Access Rights for Secure Dynamic Messaging**

For MIFARE DESFire EV3 the described access rights and access condition sets are existing in the same way. But they have been extended with access conditions reflecting the access rights that are needed for Secure Dynamic Messaging (SDM).

Once SDM is enabled for a Standard Data File, additionally 3 access rights can be defined:

- SDM Meta Read
- SDM File Read
- SDM Counter Retrieval

The SDM-related access rights can only be set, if SDM was enabled for the Standard Data File during file creation, and if SDM is activated for the file. For all three mentioned access rights, an available application key number or the FREE (`0xE`) or NEVER (`0xF`) access right can be set.

The purpose / functionality of the three mentioned access rights is the following:

- SDM Meta Read - Encryption of the PICCData (metadata) using the specified application key number
- SDM File Read - Encryption of the mirrored file data using the specified application key number
- SDM Counter Retrieval - Possibility to retrieve the associated SDMReadCtr using the GetFileCounters command after an authentication with the specified application key number

## 7 Advanced and new features

All advanced and new features that are highlighted in this chapter are valid for the MIFARE DESFire EV3 product.

### 7.1 Virtual card

The virtual card feature and concept is unchanged in MIFARE DESFire EV3 and works in the same way as it is already known from MIFARE DESFire EV2.

There is only one difference in the handling of ISOSelect responses if the targeted VCIID is not present on the card.

| MIFARE DESFire EV2 | MIFARE DESFire EV3 |
|---------------------|---------------------|
| If the targeted IID is not supported, always the FCI template holding random data + `9000` is returned | If the targeted IID is not supported, it depends on whether the card is holding any VC configured for AuthVCMandatory. If yes, the FCI template holding random data + `9000` is returned. If no, the error code `6A82` is returned. (see Table 30. in [1]) |

Please refer to [1] for MIFARE DESFire EV3 virtual card architecture details.

### 7.2 Proximity check

The proximity check feature and concept is unchanged in MIFARE DESFire EV3 and works in the same way as it is already known from MIFARE DESFire EV2.

Please refer to [1] for MIFARE DESFire EV3 proximity check details.

As small extension to the existing three proximity check related commands, they have been extended with an optional parameter.

The three proximity check commands are:

- PreparePC
- ProximityCheck
- VerifyPC

The optional parameter actBitRate (activated bit rate) can be included as response parameter of the PreparePC command, which also means that the VerifyPC command needs to take this into consideration. However, this is only optional and there is no strong need to include the actBitRate, which guarantees complete backward compatibility of the proximity check protocol.

### 7.3 Originality check

The originality check feature and concept is unchanged in MIFARE DESFire EV3 and works in the same way as it is already known from MIFARE DESFire EV2.

There are two originality check procedures available on MIFARE DESFire EV3:

- Symmetric originality check concept using AES
- Asymmetric originality check concept based on signature checking and ECC

Please refer to [1] for MIFARE DESFire EV3 originality check details.

### 7.4 Transaction timer

The transaction timer is a new feature of MIFARE DESFire EV3 which was not existing on any of the prior MIFARE DESFire products.

To mitigate attacks where a Man-in-the-Middle (MitM) attacker would delay execution of the CommitTransaction command or a final write command to complete a transaction on the card, by keeping the card powered until, for example, he is being controlled by a control agent during public transport, MIFARE DESFire EV3 supports a transaction timer feature.

This feature allows the card issuer to configure a maximum time a transaction can take. Once the threshold is exceeded, the card will automatically reset.

The transaction timer is by default turned off, and can be configured and activated by using the command SetConfiguration with Option `0x05`, to configure the PDCap2.2.

Once enabled, the timer shall be activated on any subsequent transaction start via application selection with Cmd.SelectApplication or Cmd.ISOSelect / Cmd.ISOSelectFile.

If the timer expires, the card will be reset similar as with full power-off reset, i.e. moving the card into ISO/IEC 14443-3 IDLE state.

As long as the timer has not expired, regular command execution is not influenced by the feature. Once enabled, the transaction timer value shall be reflected via the PDCap2.2 as returned on a Cmd.AuthenticateEV2First.

Please refer to [1] for MIFARE DESFire EV3 transaction timer details.

### 7.5 Secure dynamic messaging

Secure dynamic messaging is a new feature that was introduced with MIFARE DESFire EV3. The Secure Dynamic Messaging (SDM) allows for confidential and integrity protected data exchange, without requiring a preceding authentication.

MIFARE DESFire EV3 supports SDM for reading from one or more Standard Data Files on the PICC. Secure Dynamic Messaging allows adding security to the data read, while still being able to access it with standard NDEF readers for NTAG Type 4 cards. The typical use case is an NDEF holding a URI and some meta-data, where SDM allows this meta-data to be communicated confidentiality and integrity protected toward a backend server.

Please refer to [1] for MIFARE DESFire EV3 secure dynamic messaging details.

## 8 References

- [1] Product data sheet - MIFARE DESFire EV3 contactless multi-application IC, document number DS4870xx, available in https://www.nxp.com/mynxp/secure-files
- [2] Product data sheet - MIFARE DESFire EV2 contactless multi-application IC, document number DS2260xx, available in https://www.nxp.com/mynxp/secure-files
