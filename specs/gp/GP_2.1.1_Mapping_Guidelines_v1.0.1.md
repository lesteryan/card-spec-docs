---
title: Mapping Guidelines of Existing GP v2.1.1 Implementation on v2.2.1
version: 1.0.1
publisher: GlobalPlatform
topic: Migration guidelines for mapping GP 2.1.1 card implementations to GP 2.2.1
---

# 1 Overview

This document provides implementation guidelines for mapping a GlobalPlatform card based on the Card Specification version 2.1.1 (GP CS 2.1.1 [0]) onto the Card Specification version 2.2.1 (GP CS 2.2.1 [1]). This guideline defines a subset of features defined in GP CS 2.1.1 [0] thus it defines sample of implementations. These implementations are based on the Java Card 2.1.1 or Java Card 2.2 specifications and implement the Java Card 2.1.1 API (JC 2.1.1 API [2]) or the Java Card 2.2 API (JC 2.2 API [5]).

Throughout this document, special clarification will be provided if a particular guideline does not apply to all implementations or only applies to a particular implementation.

## 1.1 Security Domains

Two types of Security Domains exist for this guideline; the Issuer Security Domain that is present and active for all implementations and a Security Domain application code (an Executable Load File) from which additional Security Domains can be installed for implementations supporting additional Security Domains (i.e. a Supplementary Security Domain).

From this point on in this document the term Security Domain usually refers to the behavior of both the Issuer Security Domain and any installed Security Domain. Wherever the behavior differs, this will be clarified with the terms Issuer Security Domain to identify the issuer's Security Domain and Supplementary Security Domain to identify an Application Provider's or Controlling Authorities' Security Domain.

## 1.2 Recommended Privileges

This guideline supports the following privileges only:

- Security Domain
- DAP Verification
- Card Lock
- Card Terminate
- Card reset
- CVM Management
- Mandated DAP Verification
- Trusted Path
- Authorized Management
- Global Lock
- Global Registry
- Final Application

## 1.3 Recommended Application Programming Interfaces

### 1.3.1 GlobalPlatform 2.2.1

The following are the Application Programming Interfaces (API) that are accessible to applications developed according to the GlobalPlatform 2.1.1 API [0]. (See description in Appendix A of GP CS 2.2.1 [1] and the recommendations in section 7 of this document).

The GPSystem methods to be present on all implementations:

- `setATRHistBytes`
- `setCardContentState`
- `getCardContentState`
- `getCardState`
- `getRegistryEntry`
- `getSecureChannel`
- `getService`
- `getCVM`
- `lockCard`
- `terminateCard`

The SecureChannel interface methods to be present for the Issuer Security Domain and for each instance of a Supplementary Security Domain if the implementation supports Supplementary Security Domains:

- `decryptData`
- `encryptData`
- `getSecurityLevel`
- `processSecurity`
- `resetSecurity`
- `unwrap`
- `wrap`

The GPRegistryEntry object interface to be present for the Issuer Security Domain, for each instance of a Supplementary Security Domain if the implementation supports Supplementary Security Domains and for each instance of Application. For each GPRegistryEntry object the interface methods to be present:

- `deregisterService`
- `getAID`
- `getPrivileges`
- `getState`
- `isAssociated`
- `isPrivileged`
- `registerService`
- `setState`

The CVM interface methods to be present on all implementations:

- `blockState`
- `getTriesRemaining`
- `isActive`
- `isBlocked`
- `isSubmitted`
- `isVerified`
- `resetState`
- `resetAndUnblockState`
- `setTryLimit`
- `update`
- `verify`

The SecureChannelx interface method to be present for the Issuer Security Domain and for each instance of a Supplementary Security Domain if the implementation supports Supplementary Security Domains:

- `setLevel`

### 1.3.2 Java Card

All implementations support the Java Card API and pass the corresponding compliance tests.

More specifically the following recommendations apply:

The package `javacard.security` defines a set of classes and interfaces for the Java Card security framework. The full set of classes is present and the presence of the interfaces depends on the implementation.

All implementations support symmetric cryptography (DES). Asymmetric cryptography is also supported on implementations supporting PKI functions.

The following interfaces are supported on all implementations:

- `DESKey`
- `Key`
- `SecretKey`

In addition to the above 3 interfaces, the following interfaces are also supported on implementations supporting PKI functions:

- `PrivateKey`
- `PublicKey`
- `RSAPrivateCrtKey`
- `RSAPrivateKey`
- `RSAPublicKey`

The `CryptoException` class is supported on all implementations.

The following fields within the `KeyBuilder` class are present on all implementations:

- `LENGTH_DES`
- `LENGTH_DES3_2KEY`
- `TYPE_DES`
- `TYPE_DES_TRANSIENT_DESELECT`
- `TYPE_DES_TRANSIENT_RESET`

In addition to the above 5 fields, the following fields within the `KeyBuilder` class are also present for implementations supporting PKI functions:

- `LENGTH_RSA_1024`
- `LENGTH_RSA_512`
- `LENGTH_RSA_768`
- `TYPE_RSA_CRT_PRIVATE`
- `TYPE_RSA_PRIVATE`
- `TYPE_RSA_PUBLIC`

For implementations supporting PKI functions, the `buildKey()` method supports any other keyLength parameter for a keyType; `TYPE_RSA_CRT_PRIVATE`, `TYPE_RSA_PRIVATE` or `TYPE_RSA_PUBLIC`, as long as the length is between 512 and the maximum length supported by the card and is a multiple of 32 bits.

The following field within the `MessageDigest` class is supported for implementations supporting PKI functions:

- `ALG_SHA`

The complete `RandomData` class is supported for all implementations.

The following fields within the `Signature` class are present for all implementations:

- `ALG_DES_MAC8_ISO9797_M1`
- `ALG_DES_MAC8_ISO9797_M2`
- `ALG_DES_MAC8_ISO9797_1_M2_ALG3`
- `ALG_DES_MAC8_NOPAD`
- `MODE_SIGN`
- `MODE_VERIFY`

In addition to the above fields, the following fields within the `Signature` class are also present for implementations supporting PKI functions:

- `ALG_RSA_SHA_ISO9796`
- `ALG_RSA_SHA_PKCS1`

The following fields within the `Cipher` class are present for all implementations:

- `ALG_DES_CBC_ISO9797_M1`
- `ALG_DES_CBC_ISO9797_M2`
- `ALG_DES_CBC_NOPAD`
- `ALG_DES_ECB_ISO9797_M1`
- `ALG_DES_ECB_ISO9797_M2`
- `ALG_DES_ECB_NOPAD`
- `MODE_DECRYPT`
- `MODE_ENCRYPT`

In addition to the above fields, the following fields within the `Cipher` class are also present for implementations supporting PKI functions:

- `ALG_RSA_PKCS1`
- `ALG_RSA_NOPAD`

The following field within the `Checksum` class is present for all implementations:

- `ALG_ISO3309_CRC16`

## 1.4 Clarifications for Java Card and EMV

While this implementation is based upon the Java Card specifications, the following areas exist where the information contained in GP CS 2.2.1 [1] overrides the Java Card 2.1.1 documentation (the Java Card 2.2 specifications have in some cases been updated to reflect these recommendations):

- The RID of an Application instance AID does not have to be the same as the RID of the Package or the same as the RID of the application class from which the Application was instantiated.

- The parameters defined for the `install()` method contain more than just the Application Specific Parameters i.e. the instance AID and Application Privileges are present in addition to the Application Specific Parameters (see section 6.6.2.3).

- The GP CS 2.2.1 [1] mandates the suitable order as noted in the Java Card Virtual Machine [6] specification for the components of the CAP file.

- If the GlobalPlatform implementation is for use on EMV compliant terminals, EMV level 1 requirements, except for item 2 and 3 below, take precedence over ISO/IEC 7816-4 [8] and the protocol rules described in the Java Card Runtime Environment (JCRE) Specification [7] and Java Card Application Programming Interface [6].

- There are 3 known protocol discrepancies between ISO, EMV and Java Card:

**1. Responding to a case 2 command issued with a length (Le) of binary zero (`00`) for a T=0 card.**

All implementations respond to such a command with a `6Cxx` response instead of the `61xx` response suggested by the Java Card specification and this, along with the subsequent re-issued command, are managed by the JCRE. Refer to section 8.4.1.1 of JC RE 2.1.1 [4], section 9.4.1.1 of JCRE 2.2 [7], and section 5.3.1.2.1 of EMV Book 1 [9].

A simple example of the expected behavior is as such:

When an applet invokes the `setOutGoingAndSend(bOff, len)` method, the JCRE responds with a `6Cxx` (xx = len) response if Le on the incoming command was `00`.

If the subsequent command is not the same as the previous incoming command, the card behavior can be unpredictable. If the subsequent command is the same as the previous incoming command with a Le not equal to `00`:

- The JCRE does not invoke the `process()` method of the currently selected application.
- The JCRE does output Le bytes of data from the APDU buffer followed by a `9000` or `61xx` returned code.

**2. Responding to a case 4 command with a warning return code for a T=0 card.**

While not defined as an option in EMV, a Java Card can only respond with the warning return code following the last GET RESPONSE command. Refer to section 5.3.1.1 of EMV Book 1 [9] and the JC 2.1.1 API [2] or JC 2.2 API [5] (specifically the APDU class).

A simple explanation of the issue relates to the SELECT command when the card is in the Life Cycle State CARD_LOCKED and is as such:

When the Issuer Security Domain invokes the `setOutGoingAndSend(bOff, len)` method, the JCRE does not at this point have any knowledge of the warning return code. The only option available to the JCRE is to use the `61xx` return code and the GET RESPONSE command sequence. Only when control is passed back to the Issuer Security Domain, it can set the value of the return code to `6283`.

**3. The class byte of the GET RESPONSE command.**

While EMV states that the class (CLA) byte of a GET RESPONSE command will always be zero (`00`), ISO/IEC 7816-4 and other specifications do not mandate this. From a GlobalPlatform point of view, in order to ensure that GlobalPlatform cards are accepted in the widest range of terminals possible and in order to support logical channels, these implementations do not limit the value of the CLA byte for a GET RESPONSE command.

# 2 Security Principles

The following are security principles as defined by this guideline for the possible entities on a GlobalPlatform card:

## 2.1 Privileges

The following table lists the Privileges supported by the Issuer Security Domain and by each instance of the Supplementary Security Domain if the implementation supports Supplementary Security Domain and by Applications:

| Privilege | ISD | SSD | Application |
|-----------|-----|-----|-------------|
| Security Domain | Y | Y | |
| DAP Verification | | O | |
| Delegated Management | | | |
| Card Lock | Y | | O |
| Card Terminate | Y | | O |
| Card Reset | Y | | O |
| CVM management | Y | | O |
| Mandated DAP Verification | | O | |
| Trusted Path | | O | |
| Authorized Management | Y | | |
| Token Verification | | | |
| Global Delete | Y | | |
| Global Lock | Y | | O |
| Global Registry | Y | | O |
| Final Application | Y | | |
| Global Service | | | |
| Receipt Generation | | | |

*Table 1: Supported Privileges*

Ticks (Y) denote recommended support. Blanks denote that the support of the privilege is beyond scope of this guideline. O denotes optional support.

## 2.2 Issuer Security Domain

When the Issuer Security Domain is the selected Application, all commands besides those required to setup the Secure Channel are performed within a Secure Channel Session. The one exception to this rule relates to the GET DATA command that can be issued to the Issuer Security Domain without first setting up a Secure Channel.

The Issuer Security Domain supports Secure Channel Protocol `02` and specifically implementation option `55`.

The card is not required to support more than one Secure Channel Session at a time.

If the implementation supports logical channels in addition to the Basic Logical Channel, and if the card supports only one Secure Channel session at a time, the Issuer Security Domain rejects the initiation of a Secure Channel if a Secure Channel Session is currently available on one of the other logical channels.

The level of security of the commands following the setup of the Secure Channel Session is defined within the Secure Channel setup and may be enforced by the Issuer Security Domain depending on the Life Cycle State of the card: (This is immaterial of whether the Issuer Security Domain is the selected Application or if an associated Application is using the services of the Issuer Security Domain.)

- For commands issued to the Issuer Security Domain when the card is in a Life Cycle State of OP_READY or INITIALIZED, it is only recommended that a Secure Channel Session has been setup with security level AUTHENTICATED.

- For commands issued to the Issuer Security Domain when the card is in a Life Cycle State of SECURED or CARD_LOCKED, a Secure Channel Session must have been setup and the security level must indicate AUTHENTICATED and C-MAC on all commands within the Secure Channel Session.

- Any additional security required by the issuer over and above that enforced by the card Life Cycle State must be indicated in the setup of the Secure Channel Session.

All DES keys are double length keys (16 bytes).

All MAC generations result in an 8-byte field. These 8 bytes constitute the MAC.

In the CARD_LOCKED Life Cycle State the level of security required for commands is the same as in the SECURED state but this only applies to certain commands, as Card Content management commands are not processed at all in the CARD_LOCKED Life Cycle State i.e. in the CARD_LOCKED Life Cycle State, the INSTALL command, and by association the LOAD command, the DELETE command, the PUT KEY command and the STORE DATA command are not processed.

The Issuer Security Domain has always the following privileges:

- Security Domain
- Card Lock
- Card Terminate
- CVM Management
- Authorized Management
- Global Delete
- Global Lock
- Global Registry
- Final Application

In addition to above list the Issuer Security Domain has initially the following privilege:

- Card reset

And if the implementation has support for personalization the Issuer Security Domain also has the following privilege:

- Trusted Path

## 2.3 Supplementary Security Domains present on an implementation

When a Supplementary Security Domain is the selected Application, all commands besides those required to setup the Secure Channel are performed within a Secure Channel Session. The one exception to this rule relates to the GET DATA command that can be issued to the Security Domain without first setting up a Secure Channel.

Following installation of a Security Domain, no keys exist in the Security Domain and the Security Domain uses the services of the Issuer Security Domain to set up a Secure Channel until one complete Secure Channel DES Key Version Number has been successfully loaded to the Security Domain. From that point on the Security Domain always uses its own Secure Channel keys to set up a subsequent Secure Channel.

The installable Security Domain code supports Secure Channel Protocol `02` and specifically implementation option `55`.

The card is not required to support more than one Secure Channel Session at a time.

If the implementation supports logical channels in addition to the Basic Logical Channel, and if the card supports only one Secure Channel session at a time, the Supplementary Security Domain rejects the initiation of a Secure Channel if a Secure Channel Session is currently available on one of the other logical channels. When the Security Domain is using its own keys, the level of security of the commands following the setup of the Secure Channel Session is defined within the Secure Channel setup and is enforced by the Security Domain depending on the Life Cycle State of the card: (This is immaterial of whether the Security Domain is the selected Application or if an associated Application is using the services of the Security Domain.)

- For commands issued to the Security Domain when the card is in a Life Cycle State of OP_READY or INITIALIZED, it is only recommended that a Secure Channel Session has been setup to security level AUTHENTICATED.

- For commands issued to the Security Domain when the card is in a Life Cycle State of SECURED, a Secure Channel Session must have been setup and the security level must indicate AUTHENTICATED and C-MAC on all commands within the Secure Channel Session.

- Any additional security required by the Application Provider over and above that enforced by the card Life Cycle State must be indicated in the setup of the Secure Channel Session.

All DES keys are double length keys (16 bytes).

All MAC generations result in an 8-byte field. These 8 bytes constitute the MAC.

If the Supplementary Security Domain is intended to perform Load File Data Block verification (DAP Verification) the use of a 1024-bit RSA key is recommended.

Any Supplementary Security Domain has the option to reject or accept Applications being extradited to it. This option is specified in the install parameters of the INSTALL [for install and make selectable] command. (By default, Supplementary Security Domains rejects any extradition request.)

A Supplementary Security Domain supports the following privileges in addition to Security Domain Privilege:

- DAP Verification
- Mandated DAP Verification

And if the implementation has support for personalization the following privilege is implicitly given during installation of an instance when install parameters are coded in 1 byte:

- Trusted Path

## 2.4 Applications

Application behavior is outside the scope of this guideline and the following is only included for informational purposes.

Applications may choose to follow exactly the same security principles as a Security Domain and to utilize the same APDU command structures to provide similar functionality e.g. GET STATUS, PUT KEY, STORE DATA etc.

If an application utilizes the services of its associated Security Domain to provide it with Secure Channel functionality, the Application developer must be aware that its associated Security Domain will enforce the same security principles that apply to the Security Domain to all Secure Channel functionality that the Security Domain is requested to process by the Application.

Each instance of an application may have the following privileges:

- Card Lock
- Card Terminate
- Card Reset
- CVM Management
- Global Lock
- Global Registry

# 3 Data Recommendations

The following are recommendations for support of data within the OPEN and Security Domains and for support of data within the CVM interface:

## 3.1 OPEN

The AID for the Issuer Security Domain Application within the GlobalPlatform Registry is initially `A0 00 00 01 51 00 00 00`. The Application Privileges of the Issuer Security Domain is initially set to `9E DE 00` if it implements support for personalization (i.e. it has the Trusted Path privilege) otherwise to `9E 5E 00`.

For implementations supporting Supplementary Security Domains, the AID for the installable Security Domain Executable Load File (package) within the GlobalPlatform Registry is `A0 00 00 01 51 53 50` and the Executable Module AID (applet) within the GlobalPlatform Registry is `A0 00 00 01 51 53 50 41`. The Issuer Security Domain is this Executable Load File's associated Security Domain.

If any other installable Executable Load Files exist within the GlobalPlatform Registry when the card reaches the OP_READY Life Cycle State, the Issuer Security Domain is the associated Security Domain for each of these Executable Load Files.

The GlobalPlatform Registry is able to store at least 21 entries of a combination of at least one Executable Load File, at least one Executable Module and Applications.

Implementations are not required to store the package AID for any API in the GlobalPlatform Registry. If the AID of any of these packages is stored in the GlobalPlatform Registry, they are not externally visible using the GET STATUS command.

For implementations supporting symmetric cryptography only, the internal APDU buffer has the capability of handling, at a minimum, a command or response data field of 128 bytes.

For implementations supporting symmetric and asymmetric cryptography, the internal APDU buffer has the capability of handling, at a minimum, a response data field of 256 bytes.

On implementations that support at least one Supplementary Logical Channel, the number of available logical channels and the fact that the card assigns logical channel numbers are indicated in the historical bytes of the Answer To Reset string as defined in ISO/IEC 7816-4 (specifically table 87).

This guideline defines the Answer to Reset string for a T=0 protocol card as:
`3B 68 00 00 00 73 C8 40 zz 00 90 00` or `3F 68 00 00 00 73 C8 40 zz 00 90 00`

This guideline defines the Answer to Reset string for a T=1 protocol card as:
`3B E8 00 00 81 31 20 45 00 73 C8 40 zz 00 90 00` + TCK or
`3F E8 00 00 81 31 20 45 00 73 C8 40 zz 00 90 00` + TCK

Further, for the historical bytes, the byte `zz` is either `00` (indicating support for the Basic Logical Channel only) or `11`, `12` or `13` (indicating logical channel assignment by the card only and support for 1, 2 or 3 Supplementary Logical Channels respectively).

Initially and unless an Application with the Card Reset privilege invokes the `setATRHistBytes()` method, the above recommendation applies to both the cold and warm reset (note that it is possible for the cold reset string to reflect alternative interface characters). If an Application with the Card Reset privilege does invoke the `setATRHistBytes()` method, the historical bytes for the warm reset is never altered.

## 3.2 Issuer Security Domain

### 3.2.1 Data Store

The Issuer Security Domain reserves or is able to allocate at least 250 bytes of space as a general data store (Data Store) used to maintain GlobalPlatform specified data (tags `42`, `45` and `66`), tag `CF` and issuer proprietary TLV coded data that may be personalized by the issuer. No data element can be larger than 127 bytes.

Due to the fact that the length of data written to the Data Store can vary, an implementation is aware of the maximum length of the data in addition to the actual length. The maximum length of each value is either defined in this section or is the actual length of the value the first time it is populated.

Data is populated to this Data Store using the STORE DATA command and retrieved from the Data Store using the GET DATA command except where the following cases define additional or contradictory recommendations.

- Additional recommendations, beyond storing the data in the Data Store, exist for tag `CF`. (see section 6.5)
- The GlobalPlatform defined tag `4F` has additional recommendations as defined in section 6.13. Although tag `4F` can be modified using the STORE DATA command, it cannot be retrieved using the GET DATA command, as it will not be found in the Data Store.
- The GlobalPlatform defined tags `C1`, `E0` and `C0` have additional recommendations as defined in sections 3.2.3 and 3.2.4 below and while they can be retrieved using the GET DATA command they cannot be directly personalized using the STORE DATA command.

A vendor does not place tag `45` in the Data Store unless it has been informed by the intended Card Issuer what the maximum length for this value is. If a vendor places tag `42` in the Data Store the maximum length for this value is 6 bytes.

#### 3.2.1.1 Card Recognition Data (tag `66`)

The Issuer Security Domain is able to store Card Recognition Data up to a maximum of 127 bytes. Initially the following information is recommended in the Card Recognition Data depending on the implementation. Subsequently this data can be updated using the STORE DATA command.

| Tag | Length | Data/Description |
|-----|--------|------------------|
| `66` | `4C` | Card Recognition Data |
| `73` | `4A` | Card Data |
| `06` | `07` | `2A 8648 86FC6B 01` |
| `60` | `0C` | Card management type and version |
| `06` | `09` | `2A 8648 86FC6B 02 02 02` |
| `63` | `09` | Card identification scheme |
| `06` | `07` | `2A 8648 86FC6B 03` |
| `64` | `0B` | Secure Channel Protocol of ISD and its implementation options |
| `06` | `09` | `2A 8648 86FC6B 04 02 55` |
| `65` | `0B` | Card configuration details |
| `06` | `09` | `2A 8648 86FC6B 02 01` concatenated with `01`, `02` or `03` |
| `66` | `0C` | Card/chip details |
| `06` | `0A` | `2B 06 01 04 01 2A 02 6E 01 01` Java Card 2.1.x |
| | | `2B 06 01 04 01 2A 02 6E 01 02` Java Card 2.2 |

*Table 2: Card Recognition Data*

Implementations are not responsible for insuring the integrity of Card Recognition Data.

The Card Recognition Data is retrievable using the GET DATA command.

Optionally the Card Recognition Data (tag `73`) is returned in response to a SELECT command sent to the Issuer Security Domain.

#### 3.2.1.2 Key Derivation Data (tag `CF`)

It is the responsibility of the issuer rather than the card to ensure that the Key Derivation Data and all keys within the Issuer Security Domain remain synchronized. The Issuer Security Domain is responsible for maintaining a maximum of 10 bytes of derivation data that presumably applies to all Secure Channel keys within the Issuer Security Domain.

Initially this data is set to the last 2 bytes of the Issuer Security Domains AID followed by a unique data assigned by the chip manufacturer.

It is possible to modify this derivation data using the STORE DATA command.

The content of the Key Derivation Data has no effect on the keys stored in the Issuer Security Domain i.e. there is no requirement that this derivation data actually be used by the issuer to derive keys.

The Key Derivation Data is returned as part of the response to the INITIALIZE UPDATE command.

The Key Derivation Data is also retrievable using the GET DATA command.

### 3.2.2 Secure Channel Keys

The Issuer Security Domain has three identical 16-byte initial static keys. The Key Version Numbers of these keys is set to `FF` and the Key Identifiers are set to `01`, `02` and `03` respectively. Unless otherwise requested by the Card Issuer, the value of any initial key is:

`40 41 42 43 44 45 46 47 48 49 4A 4B 4C 4D 4E 4F`

The Issuer Security Domain also reserves, or is able to allocate, space for an additional 3 Key Version Numbers each with 3 Key Identifiers, i.e. 9 keys of 16 bytes. These Key Version Numbers can range from `01` to `6F`. The Key Identifiers are always `01`, `02` and `03`.

Each Secure Channel Key Version Number has an associated Sequence Counter that is initially zero on creation of the Key Version Number, reset to zero any time values within the Key Version Number are updated and incremented following each successful issuer authentication performed using this Key Version Number. The Secure Channel Sequence Counter for a particular Key Version Number is returned as part of the response to the INITIALIZE UPDATE command.

Secure Channel keys are populated using the PUT KEY (DES keys) command or the STORE DATA commands.

### 3.2.3 Default Secure Channel Sequence Counter (tag `C1`)

The Issuer Security Domain identifies the Secure Channel Sequence Counter of its default Key Version Number. As with all Sequence Counters in the Issuer Security Domain the value of this Sequence Counter changes as defined in section 3.2.2 above. This is the only manner in which this data is updated.

In addition to being returned in the response to the INITIALIZE UPDATE command, this default Secure Channel Sequence Counter is also retrievable using the GET DATA command.

### 3.2.4 Key Information Template and Key Information Data (tags `E0` and `C0`)

The Issuer Security Domain is able to build a Key Information Template containing multiple Key Information Data depending on the available keys.

The Key Information Template is retrievable using the GET DATA command.

## 3.3 Supplementary Security Domains present on the implementations

### 3.3.1 Data Store

Each instance of the installable Security Domain reserves or is able to allocate 128 bytes of space as a general Data Store used to maintain tag `CF` and proprietary TLV coded data that may be personalized by the Application Provider or Controlling Authority. No data element can be larger than 127 bytes.

Due to the fact that the length of data written to the Data Store can vary, an implementation is aware of the maximum length of the data in addition to the actual length. The maximum length of each value is either defined in this section or is the actual length of the value the first time it is populated.

Data is populated to this Data Store using the STORE DATA command and retrieved from the Data Store using the GET DATA command except where the following cases define additional or contradictory recommendations.

- Additional recommendations, beyond storing the data in the Data Store, exist for tag `CF`. (see section 6.5)
- The GlobalPlatform defined tags `C1`, `E0` and `C0` have additional recommendations as defined in sections 3.3.4 and 3.3.5, below, and while they can be retrieved using the GET DATA command they cannot be directly personalized using the STORE DATA command.

**Key Derivation Data (tag `CF`)**

It is the responsibility of the Application Provider or the Controlling Authority rather than the card to ensure that the Key Derivation Data and all keys within the Security Domain remain synchronized. Each Supplementary Security Domain is responsible for maintaining a maximum of 10 bytes of derivation data that presumably applies to all Secure Channel keys within the Security Domain.

Following installation of the Security Domain this data is set to the last 2 bytes of the Security Domain's AID followed by a unique data assigned by the chip manufacturer.

It is possible to modify this derivation data using the STORE DATA command.

The content of Key Derivation Data has no effect on the keys stored in the Security Domain i.e. there is no requirement that this derivation data actually be used by the Application Provider or Controlling Authority to derive keys.

This information is returned as part of the response to the INITIALIZE UPDATE command once the Security Domain has been populated with its first Secure Channel Key Version Number.

The Key Derivation Data is also retrievable using the GET DATA command.

### 3.3.2 Secure Channel Keys

The Supplementary Security Domain code reserves, or is able to allocate, space for at least 3 Key Version Numbers each with 3 Key Identifiers i.e. 9 keys of 16 bytes. These Key Version Numbers can range from `01` to `6F`. The Key Identifiers are always `01`, `02` and `03`. Initially (i.e. on installation) this space is not populated with any key data.

Each Secure Channel Key Version Number has an associated Sequence Counter that is initially zero on creation of the Key Version Number, reset to zero any time values within the Key Version Number are updated and incremented following each successful Application Provider or Controlling Authority authentication performed using this Key Version Number. The Secure Channel Sequence Counter for a particular Key Version Number is returned as part of the response to the INITIALIZE UPDATE command.

Secure Channel keys are populated using the PUT KEY (DES keys) command or the STORE DATA command.

### 3.3.3 DAP Verification Key

A Supplementary Security Domain that has been installed with the privilege of performing DAP Verification reserves, or is able to allocate, space for a DAP Verification public key (Key Version Number `73` / Key Identifier `01`). Initially (i.e. on installation) this space is not populated with any key data.

The DAP Verification key is populated using the PUT KEY (RSA Public Key) command or the STORE DATA command.

### 3.3.4 Default Secure Channel Sequence Counter (tag `C1`)

Each Supplementary Security Domain identifies the Secure Channel Sequence Counter of its default Key Version Number. As with all Sequence Counters in the Supplementary Security Domain the value of this Sequence Counter changes as defined in section 3.3.2 above. This is the only manner in which this data is updated.

In addition to being returned in the response to the INITIALIZE UPDATE command, this default Secure Channel Sequence Counter is also retrievable using the GET DATA command.

### 3.3.5 Key Information Template and Key Information Data (tags `E0` and `C0`)

The Supplementary Security Domain is able to build a Key Information Template containing multiple Key Information Data depending on the available keys.

The Key Information Template is retrievable using the GET DATA command.

## 3.4 CVM Interface

The implementation initially stores the PIN value in BCD format and reserve space for a PIN that could be 12 numerical digits long i.e. stored in 6 bytes.

The following are the initial recommended values:

- The initial length of the PIN is 3 (i.e. number of bytes used to store the PIN).
- The initial value of the PIN is `12 34 5F`.
- The initial Retry Limit is 3.
- The CVM state of the PIN is ACTIVE.

These values can be modified using the `update()` and `setTryLimit()` of the new API. This guideline assumes that the PIN will always be presented to the card within a PIN data block as defined in EMV Book 1 [9].

# 4 Key Usage

Each Security Domain requires keys that will facilitate the setting up of a Secure Channel.

For the Issuer Security Domain, this is initially Key Version Number `FF` which has been deliberately chosen to be outside of the allowable range (`01` to `7F`) for a Key Version Number.

It is logical that the initial keys in the Issuer Security Domain be replaced by an initial issuer Key Version Number in the range `01` to `6F`.

Initially and when supported, for a Supplementary Security Domain on an implementation, no keys exist and the Security Domain uses the keys of its associated Security Domain to set up a Secure Channel. This Secure Channel Session is used to populate the Security Domain with its own initial Secure Channel Key Version Number in the range `01` to `6F`.

The 3 DES keys within a Key Version Number ranging from `01` to `6F` and the initial Key Version Number `FF` have the following functionality:

- The encryption key (Key Identifier `01`) is used to generate an encryption session key that is then used both for mutual authentication and, depending on the security level, to decrypt the complete APDU command data field.

- The MAC key (Key Identifier `02`) is used to generate a MAC session key that is then utilized to generate the card challenge value and to verify a MAC for APDU commands (command header and command data).

- The data encryption key (DEK) (Key Identifier `03`) is used to generate a data encryption session key (DEK session key) that is utilized to decrypt secret or application specific data.

Key Version Numbers `70` to `72` and `74` to `7F` are reserved for future use.

On an implementation supporting Supplementary Security Domains, the RSA public key with a Key Version Number `73` and a Key Identifier of `01` has the following functionality in a Supplementary Security Domain with the DAP Verification privilege:

- The DAP Verification key is used to verify the signature of a Load File Data Block generated by an Application Provider or Controlling Authority.

Management of any of the above keys is possible using either a PUT KEY command or the STORE DATA command.

# 5 Secure Channel

This section describes the generic recommendations of a Security Domain when processing a command within a Secure Channel Session (SCP `02`, implementation option `55`).

Within a Secure Channel, the mandatory level of security of each command is dependent on the security level defined in the EXTERNAL AUTHENTICATE command. If the security level mandates secure messaging the class byte for each command received by a Security Domain or passed to a Security Domain for processing should also reflect the presence of secure messaging i.e. bit 3 of the class byte is set.

It is the responsibility of the Security Domain to "unwrap" the command i.e. the Security Domain decrypts the data field (if necessary) and verifies the MAC.

Any command within a Secure Channel Session, immaterial of the security level defined in the EXTERNAL AUTHENTICATE command, may also contain data known by the Security Domain to be encrypted secret data (i.e. the PUT KEY (DES) command or a STORE DATA command containing DES keys). The Security Domain is also responsible for decrypting this data.

Regardless of the number of available logical channels only one Secure Channel Session is active at any one time. No Application, other than the Application context that initiated the Secure Channel, will be able make use of the Secure Channel.

## 5.1 Data Field Decryption

If so indicated by the security level, data field decryption is performed using the Secure Channel encryption session key as specified in Appendix E.4.6 of the GP CS 2.1.1 [1].

The format of the resulting decrypted data field is verified by checking the padding in the last block of the data field i.e. the block should contain an `80` possibly followed by up to 7 `00`s. If the format of the data field is invalid, a response of `6982` is returned and the Secure Channel terminates i.e. the card challenge, session keys and any other data relating to the Secure Channel Session are cleared.

## 5.2 MAC Verification

If so indicated by the security level, MAC verification is performed using the Secure Channel MAC session key as specified in Appendix E.4.4 of the GP CS 2.2.1 [1] and specifically on the modified APDU as defined in Figure E-4 of [1]. Except for the MAC of the EXTERNAL AUTHENTICATE command, that uses an ICV of binary zeroes, the MAC on all other commands uses an ICV that is the encrypted MAC of the previous command as specified in Appendix E.3.4 of the GP CS 2.2.1 [1]. If the verification of the MAC fails, a response of `6982` is returned and the Secure Channel terminates i.e. the card challenge, session keys and any other data relating to the Secure Channel are cleared.

## 5.3 Decryption using DEK

The presence of known encrypted secret data within the data field of a command is application dependant. A Security Domain decrypts DES key data when processing the PUT KEY (DES keys) command or when processing a STORE DATA command containing DES keys.

Decryption of the key is performed using the data encryption session key (DEK session key) as defined in Appendix E.4.7 of the GP CS 2.2.1 [1] and specifically the mechanism defined in Appendix B.1.1.2 of [1].
