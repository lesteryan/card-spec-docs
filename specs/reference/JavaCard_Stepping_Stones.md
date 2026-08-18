---
title: "Stepping Stones for Java Card Applet Developers"
standard: Java Card 3.0.5 / 3.1.0
version: "1.0"
publisher: Trusted Connectivity Alliance (TCA)
topic: Java Card applet development best practices and interoperability
---

# Stepping Stones for Java Card Applet Developers

**Version:** 1.0 | **Date:** April 2024

## 1. References

| Reference | Description | Date |
|---|---|---|
| Java Card 3.0.5 | VM Specification, RE Specification, API (Classic Edition v3.0.5) | Nov 2017 |
| Java Card 3.1.0 | VM Specification, RE Specification, API (Classic Edition v3.1) | Nov 2017 |
| GSMA SGP.22 | RSP Technical Specification Version 3.0 | Feb 2021 |
| GSMA SGP.05 | Embedded UICC Protection Profile Version 4.1 | Feb 2021 |
| GSMA SGP.25 | Embedded UICC for Consumer Devices Protection Profile v1.0 | October 2022 |
| ETSI TS 102 221 | UICC-Terminal interface; Physical and logical characteristics (Release 16) | March 2023 |
| ETSI TS 102 226 | Remote APDU structure for UICC based applications (Release 16) | October 2022 |
| ETSI TS 102 241 | UICC Application Programming Interface for Java Card (Release 16) | August 2021 |
| ETSI TS 102 267 | Connection Oriented Service API for Java Card (Release 16) | August 2021 |
| 3GPP 31.102 | Characteristics of the USIM application (Release 16) | December |
| GlobalPlatform | Card API (org.globalplatform) v1.7 | July 2019 |
| GlobalPlatform | Card Composition Model Security Guidelines for Basic Applications v2.0 | November |
| TCA | Integrated SIM: A Practical Approach | April 2022 |
| TCA | Recommended 5G SIM Technical Definition: Enhanced for 3GPP Release 17 | December |
| TCA | Interoperability Stepping Stones Release 7 | December |
| TCA | Interoperable Format Technical Specification v3.3.1 | August 2023 |

## 2. Abbreviations

| Abbreviation | Meaning |
|---|---|
| 3GPP | 3rd Generation Partnership Project |
| 5G SA | 5G Standalone |
| APDU | Application Protocol Data Unit |
| API | Application Programming Interface |
| APN | Access Point Name |
| CAP | Converted Applet |
| CAT-TP | Card Application Toolkit - Transport Protocol |
| CoD | Transient Clear on Deselect |
| eSIM | Embedded SIM (Subscriber Identity Module) |
| EEP | Electrically erasable programmable |
| ETSI | European Telecommunications Standards Institute |
| eUICC | Embedded UICC (Universal Integrated Circuit Card) |
| FCP | File control parameters |
| GSMA | Global System for Mobile Communications Association |
| ICC | Integrated Circuit Card |
| iUICC | Integrated UICC |
| JCVM | Java Card Virtual Machine |
| LTE | Long Term Evolution |
| M2M | Machine to machine |
| MNO | Mobile Network Operator |
| MVNO | Mobile Virtual Network Operator |
| NAA | Network Access Application |
| NVM | Non Volatile Memory |
| OEM | Original Equipment Manufacturer |
| OS | Operating System |
| OTA | Over the air |
| PIN | Personal identification number |
| RAM | Random access memory |
| RE | Runtime Environment |
| RMI | Remote Method Invocation |
| RSP | Remote SIM Provisioning |
| SCP | Secure Channel Protocol |
| SDOs | Standardization organizations |
| SIM | Subscriber Identity Module |
| SM-DP+ | Subscription management - data preparation (as in SGP.22) |
| SMS | Short Message Service |
| TLV | Tag-length-value |
| UE | User equipment |
| UICC | Universal Integrated Circuit Card |
| UST | USIM Service Table |

## 3. Definitions

- **eSIM:** Generic term applied to devices and eUICCs that support Remote SIM Provisioning as defined by GSMA.
- **eUICC:** A UICC which enables remote and/or local management of profiles in a secure way that meets GSMA requirements for Remote SIM Provisioning. The term originates from "embedded UICC".
- **GlobalPlatform API:** Provides services to applications (e.g. cardholder verification, personalisation, or security services).
- **Java Card:** Technology that allows Java-based applications to be run securely on smart cards and similar secure small memory devices.
- **Remote SIM Provisioning (RSP):** Specification developed by GSMA that allows consumers to remotely manage the SIM embedded in a device.
- **SIM:** Generic term for the application(s) residing on the UICC that identifies a subscriber and allows them to securely access a mobile network.
- **UICC:** The platform, specified by ETSI, which can be used to run multiple security applications (SIM for 2G, USIM for 3G/4G/5G, CSIM for CDMA, ISIM for IP multimedia services).

## 4. Introduction

For several decades, the UICC has been leveraged to deliver advanced and innovative value-added services. The emergence of eUICC technology is having a transformative impact, but also presents new interoperability challenges as several profiles containing applets by third parties are downloaded with minimal or no integration activity.

This document serves as a resource for Java Card applet developers, offering best practices, security considerations, and interoperability guidelines for smart card development.

### 4.1 Target Audience

Java Card applet developers interested in developing interoperable applets targeting Secure Elements and SIM/USIM applications from TCA members, particularly for devices used in Remote SIM Provisioning (RSP) environments.

### 4.2 Problem Statement

The focus is to provide guidelines to help prevent issues that could result in incorrect operation of and/or permanent damage to the SIM/eSIM/eUICC/iUICC. This is critical in the eUICC/iUICC context since damaged eUICCs cannot be replaced like traditional removable UICCs.

### 4.3 Notes for Readers

The GSMA specifies Subscription Management solutions for three markets (M2M, IoT, Consumer), each with a dedicated technical specification. While the guidelines broadly remain the same, applets would differ in functionality per eUICC variant.

## 5. Understanding the Java Card Applet Ecosystem

### 5.1 Java Card Technology (JC 3.0.5, JC 3.1.0, ...)

Java Card technology evolution:
- **Java Card 2.2.1** (2003)
- **Java Card 3.0 Classic Edition** (2008)
- **Java Card 3.1** (2018) - Java Card RMI, extended APDUs, Certificate Management APIs, new cryptographic algorithms
- **Java Card 3.2** (2023) - Advanced security algorithms, improved cryptographic performance, diverse form factors

Key interoperability guidance: Choose the minimal Java Card version required by the service. A Java Card 3.0.5 applet can be downloaded on both 3.0.5 and 3.1.0 eUICCs, but a 3.1.0 applet cannot run on a 3.0.5 eUICC.

Reference: GSMA SGP.22 consumer eUICCs v2.x requires at least Java Card 3.0.4; ETSI Release 18 APIs require at least Java Card 3.1.0.

### 5.2 GSMA and 3GPP: Understanding Major Updates for Java Card Developers

**Key features of SGP.22 v2.4:**
- Remote provisioning: eSIMs can be provisioned remotely without physical access
- Remote management: firmware and profile updates over the air
- Support for new applications: 5G, IoT, and M2M

**3GPP Rel-17:** Enhanced 5G-SA architecture with microservices topology in a cloud environment. Only a 5G SIM unlocks the full potential of 5G-SA with adequate security levels.

## 6. Java Card Applet Developer Best Practices

### 6.1 Non-Volatile Memory (NVM) Update

NVM typically has 200,000 or 500,000 memory cycle limits. Applets must minimise NVM updates, especially for frequent events:

- `EVENT_STATUS_COMMAND` - can be received twice a minute (over 1 million triggers/year)
- `EVENT_EVENT_DOWNLOAD_LOCATION_STATUS` - very frequent with unstable signal
- `EVENT_EXTERNAL_FILE_UPDATE` - frequent for files with "High Update activity"

**Avoid during frequent events:**
- File updates
- Java Card fields updates
- Java Card persistent array content updates
- Invoking object constructors
- Invoking system APIs that result in NVM updates (event registration/de-registration)
- Invocation of Garbage Collection (`JCSystem.requestObjectDeletion`)

**Use OneShot class** (Java Card 3.0.5+) for cryptographic operations to reduce NVM updates:

```java
Cipher.OneShot enc = null;
try {
    enc = Cipher.OneShot.open(Cipher.CIPHER_RSA, Cipher.PAD_PKCS1);
    enc.init(someRSAKey, Cipher.MODE_ENCRYPT);
    enc.doFinal(someInData, (short) 0, (short) someInData.length, encData, (short) 0);
} catch (CryptoException ce) {
    // Handle exception
} finally {
    if (enc != null) {
        enc.close();
        enc = null;
    }
}
```

**KeyPair consideration:** For ephemeral key pairs, use `KeyPair(PublicKey, PrivateKey)` constructor with transient memory keys to reduce NVM updates. Instantiate keys with `KeyBuilder.buildKey()` specifying transient memory.

**Initialised arrays:** Declare constant arrays as `static final` to avoid NVM initialisation at installation.

**Transient working buffers:** Use transient arrays as scratchpads, perform manipulation there, then copy back to NVM in a single operation.

**Single contiguous array:** Instead of creating several arrays of the same type, create one array with offset constants.

### 6.2 Fields and Local Variables

- Avoid frequent updates to NVM-stored field variables; perform calculations in local variables
- Copy frequently-accessed field members to local variables
- Limit local variables and parameters per method due to stack size constraints
- Reuse local variables and limit their scope

### 6.3 Applet Deletion

- Dereference shared objects before deleting the owning applet instance (use `uninstall` method)
- Static methods/fields belong to the class; CAP files whose statics are used by other CAP files cannot be deleted until dependents are removed first

### 6.4 Object Constructors

- Create objects (keys, PIN, signature, etc.) in the applet's constructor, not at runtime
- Byte array initialisation should be done in the applet constructor
- Methods that create new objects: `getInstance`, `makeTransientByteArray`, `makeTransientBooleanArray`, `makeTransientObjectArray`, `makeTransientShortArray`, `buildKey`, `UICCSystem.getTheUICCView`, `buildTLVHandler`
- Use Java Card RE owned exception objects (e.g. `ISOException`) instead of creating new ones
- Use `javacard.framework.UserException` for custom exceptions

### 6.5 Stack Management

- Limit local variables and parameters per method
- Avoid deeply nested method calls and recursion
- Flatten call chains where possible

### 6.6 Handlers (Re-entrance)

When retrieving the `ProactiveHandler`:
- Surround `getTheHandler` with try-catch
- Set a flag if handler is unavailable
- Register for `EVENT_PROACTIVE_HANDLER_AVAILABLE` for re-entrance
- Use `EVENT_STATUS_COMMAND` as alternative to avoid NVM wearing from event registration

### 6.7 Execution Time

- Limit execution time of single commands to below 30 seconds
- Include margins as execution time varies across JCVM implementations
- For operations exceeding 30 seconds, use MORE TIME proactive command to interrupt and continue at TERMINAL RESPONSE

### 6.8 RAM Management

- Limit RAM usage to the minimum
- Reuse scratch buffers or use system-allocated buffers (APDU buffer, toolkit volatile byte array)
- APDU buffer is only available to the currently selected applet
- Toolkit volatile byte array requires buffer reference retrieval by current applet

### 6.9 Object Creation within Transactions

Per Java Card RE specification section 7.6.3: "Programmatic abortion after creating objects within the transaction can be deemed to be a programming error. When this occurs, the Java Card RE may lock up the card session to force tear or reset processing."

Avoid creating objects within transactions to prevent interoperability issues.

### 6.10 Shareable Interface and Multi-Selection

Server applets providing shareable interfaces should also implement the `MultiSelectable` interface to avoid `SecurityException` when the shareable interface is accessed while the server applet context is active on another logical channel.

Some standard APIs (e.g. ETSI 102 267 `uicc.connection`, ETSI 102 241 `uicc.suspendresume`) define interfaces not extending `javacard.framework.Shareable`. Implement `MultiSelectable` if such APIs are used.

### 6.11 CLEAR_ON_DESELECT Memory Access

Avoid use of `CLEAR_ON_DESELECT` memory within shareable interface APIs where those APIs are not executing in the currently selected applet context.

### 6.12 Exception Handling

Handle all exceptions arising from Java Card/GlobalPlatform/ETSI API invocations to continue processing based on business logic (e.g. ensure `ProactiveHandler` availability before invoking related APIs or properly handle `HANDLER_NOT_AVAILABLE` exception).

### 6.13 Transactions

Transaction capacity is implementation-dependent:
- Commit buffer capacity varies across manufacturers
- Number of bytes consumed per conditional update may exceed actual bytes written

Handle `TransactionException` for commit capacity overflow and abort the transaction in exception handling logic. Nested transactions shall be avoided per Java Card specification.

### 6.14 CAP File Generation

Only standard converters shall be used. Proprietary bytecodes within CAP content affect interoperability and shall be avoided.

### 6.15 Toolkit Install Parameters

Per ETSI 102 226 section 8.2.1.3.2:
- Applets implementing `uicc.toolkit.ToolkitInterface` or using `uicc.access.FileView` shall be installed with UICC System Specific Parameters (Tag `EA`) TLV object
- Applets implementing `sim.toolkit.ToolkitInterface` or using `sim.access.SIMView` shall be installed with SIM File Access and Toolkit Application Specific Parameters (Tag `CA`) TLV object

Recommendation: Avoid `sim.toolkit.ToolkitInterface` and `sim.access.SIMView` since eUICC is not mandated to support 2G SIM applications. Use `uicc.toolkit.ToolkitInterface` and `uicc.access.FileView` instead.

### 6.16 FileView API Usage

Do not use FileView and SIMView APIs interchangeably (e.g. selecting with one API type and reading/updating with another).

### 6.17 Menu Entry Initialisation

Toolkit applets shall ensure Menu Entries are initialised correctly during installation using `initMenuEntry()` method of `ToolkitRegistry` interface. Otherwise menu entry state may be undefined.

### 6.18 Optimised API Usage

- Use file selection API that does not require FCP generation when only selecting for operations
- Avoid passing NVM buffers as arguments when not intended
- Avoid invoking read/update APIs with length argument of 0

### 6.19 SUCI API

For applets implementing `SUCICalculator` interface:
- Home network public key provisioned in uncompressed format for ProfileB scheme
- Avoid storing sensitive data in the buffer passed to `getSUCI()` (it is a global array)
- SUCI output length must be within the "bLength" parameter limit
- Ephemeral keys must be regenerated for every `getSUCI()` call
- Sensitive data must be erased securely immediately after use (including exception scenarios)

The profile creator must ensure the SUCI applet is granted required access rights in the Access Domain field of install parameters.

## 7. Java Card Applet Development Guidelines for Secure Products

### 7.1 Security Recommendations for All Applets

**Generic Rules:**
- Follow "GlobalPlatform Card Composition Model Security Guidelines for Basic Applications"
- Pass byte code verification using latest Oracle tools
- Applet AID must conform to ETSI 101220; use own RID registered at ISO per 7816-5

**Standard APIs:**
Use standard APIs whenever possible:
- Java Card standard API
- GlobalPlatform API
- UICC API
- USIM API

### 7.2 Additional Security Recommendations for Sensitive Applets

**Sensitive Data Management:**
- Initialise sensitive data at session beginning, clear at end
- Store sensitive data in transient memory
- Always clear (with random data) global arrays used for temporary sensitive data
- Never store confidential data in plain (use cipher or masking)
- Avoid `0x00` or `0xFF` as reference values for sensitive actions

**Rollback Attacks:**
- Protect sensitive data against rollback attacks

**Flow Control:**
- Implement countermeasures to detect execution flow changes from multiple perturbations
- Apply appropriate measures on inconsistent state (block application, reset)

**Sensitive Standard API:**
- Perform consistency checking after executing critical API methods
- Use `SensitiveResult` class (Java Card 3.0.5+) for asserting results

**Random:**
- Avoid deprecated `ALG_PSEUDO_RANDOM` and `ALG_SECURE_RANDOM`
- Use `ALG_KEYGENERATION` or `ALG_TRNG` for sensitive use cases

**Programmatic Exceptions:**
- Do not use exceptions to exit loops (e.g. parsing until index out of bounds)

**Java Card RMI:**
- Usage prohibited due to lack of security features (no authentication, no secure channels)

## 8. Interoperability Testing Tools, Services and Events

### 8.1 TCA Loader

Free-to-use tool (v3.0) for interoperable deployment of SIM-based value-added services. Capabilities:
- Explore card contents
- Download, install and delete applications
- Supports SCP02, SCP03, SCP80, SCP81 and CAT-TP
- Applet compilation with configurable library classpath and export file path
- Simulate card behaviour for application management via OTA or I/O

### 8.2 TCA eSIM Interoperability Service

Service delivered by COMPRION to test how eSIM profiles interact with consumer eSIM devices.

**Testing options:**
- Self-testing (on-site in Paderborn, Germany)
- Self-testing remotely
- Testing-by-COMPRION

**Test scenarios:**
- Profile download, initiating/receiving calls, sending/receiving SMS, internet connection setup
- Java Card applet behaviour testing (with customer-provided behaviour description)

### 8.3 GlobalPlatform Test Fest

Cross-testing events for product vendors to demonstrate compliance with specifications from GlobalPlatform, GSMA, or TCA.

### 8.4 GSMA LITE Event

GSMA's Live Interoperability Test Event enabling various eSIM profiles to be tested against multiple eUICCs across MNOs/MVNOs, eUICC manufacturers, device OEMs and test companies.

## 9. Interoperability Checklists

### Checklist for Applet Developers

| # | Title | Description |
|---|---|---|
| 1 | No object creation within a transaction | Ensure objects are not created within a transaction |
| 2 | CLEAR_ON_DESELECT memory access | Ensure COD memory is not accessed within shareable interface APIs executing in different context |
| 3 | Exception handling | Ensure exceptions from APIs are caught and handled with try-catch |
| 4 | Transaction capacity | Ensure conditional updates are within commit buffer capacity |
| 5 | Transaction exception handling | Ensure exceptions within transactions are caught and handled |
| 6 | Aborting transaction | Abort transaction in exception handling logic on any error |
| 7 | CAP file generation | Avoid proprietary byte codes; use standard converters |
| 8 | Avoid sim.toolkit/SIMView | Use uicc.toolkit.ToolkitInterface and uicc.access.FileView instead |
| 9 | FileView and SIMView APIs | Do not use interchangeably within the same applet |
| 10 | Menu Entry initialisation | Ensure correct initialisation during installation |
| 11 | Optimised API usage | Use right APIs, avoid NVM buffers, pass correct arguments |
| 12 | SUCI API - Sensitive data | Do not store sensitive data in getSUCI() buffer; erase securely after use |
| 13 | SUCI API - Ephemeral keys | Regenerate for every getSUCI() call |
| 14 | SUCI API - SUCI output | Length strictly within bLength parameter |
| 15 | NVM update | Limit same-area updates to less than 200,000 over applet lifecycle |
| 16 | NVM update on STATUS | Avoid NVM update on EVENT_STATUS_COMMAND |
| 17 | NVM update on Location Status | Avoid NVM update on EVENT_EVENT_DOWNLOAD_LOCATION_STATUS |
| 18 | NVM update on File Update Event | Avoid NVM update for files with "High Update activity" |
| 19 | Limit NVM update operations | Minimise all NVM-causing operations (file/field/array updates, constructors, system APIs) |
| 20 | Use OneShot class | Use OneShot for crypto operations on Java Card v3.0.5+ |
| 21 | Execution time | Verify toolkit execution under 30 seconds; use MORE TIME if needed |
| 22 | RAM usage | Minimise by reusing scratch buffers or system-allocated buffers |
| 23 | Object creation | Avoid invoking constructors/factory methods outside installation/personalisation |
| 24 | Data integrity | Update interdependent fields in atomic transaction; sensitive arrays atomically |
| 25 | API usage | Verify no proprietary library usage |
| 26 | Converter usage | Use standard Oracle converter |
| 27 | Bytecode verification | Pass latest Oracle off-card bytecode verification |
| 28 | Java Card RMI | Do not use |
| 29 | Sensitive data management | All rules on sensitive data implemented |
| 30 | Rollback protection | Sensitive data rollback protected |
| 31 | Flow control | Flow control countermeasures implemented |
| 32 | Sensitive standard API | Use SensitiveResult class when possible |
| 33 | Random | Use ALG_KEYGENERATION or ALG_TRNG |
| 34 | Shareable interface and multi-selection | Implement MultiSelectable for server applets with shareable interfaces |

### Checklist for Applet Installation and Configuration

| # | Title | Description |
|---|---|---|
| 1 | Toolkit installation parameter | Install with correct TLV objects (Tag `EA` for uicc, Tag `CA` for sim) |
| 2 | SUCI API - key format | Home network public key in uncompressed format for ProfileB |
| 3 | SUCI calculator applet - installation parameter | Grant required access rights in Access Domain field |
