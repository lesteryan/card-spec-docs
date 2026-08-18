---
title: "PIV Card Interface - Part 1 Draft"
standard: "NIST SP 800-73-4"
version: "Draft"
publisher: "NIST"
topic: "PIV Card Application Part 1"
---

# Interfaces for Personal Identity Verification -- Part 1: PIV Card Application Namespace, Data Model and Representation

## 1. Introduction

Homeland Security Presidential Directive-12 (HSPD-12) called for a common identification standard to be adopted governing the interoperable use of identity credentials to allow physical and logical access to Federally controlled facilities and information systems. Personal Identity Verification (PIV) of Federal Employees and Contractors, Federal Information Processing Standard 201 (FIPS 201) [FIPS201] was developed to establish standards for identity credentials. Special Publication 800-73-4 (SP 800-73-4) contains technical specifications to interface with the smart card (PIV Card) to retrieve and use the identity credentials.

### 1.1 Purpose

FIPS 201 defines procedures for the PIV lifecycle activities including identity proofing, registration, PIV Card issuance, and PIV Card usage. FIPS 201 also specifies that the identity credentials must be stored on a smart card. SP 800-73-4 contains the technical specifications to interface with the smart card to retrieve and use the identity credentials. The specifications reflect the design goals of interoperability and PIV Card functions. The goals are addressed by specifying a PIV data model, card edge interface, and application programming interface. Moreover, this document enumerates requirements where the international integrated circuit card standards [ISO7816] include options and branches. The specifications go further by constraining implementers' interpretations of the normative standards. Such restrictions are designed to ease implementation, facilitate interoperability, and ensure performance, in a manner tailored for PIV applications.

### 1.2 Scope

SP 800-73-4 specifies the PIV data model, application programming interface (API), and card interface requirements necessary to comply with the use cases, as defined in Section 6 of FIPS 201 and further described in this document. Interoperability is defined as the use of PIV identity credentials such that client-application programs, compliant card applications, and compliant integrated circuits cards (ICC) can be used interchangeably by all information processing systems across Federal agencies. SP 800-73-4 defines the PIV data elements' identifiers, structure, and format. SP 800-73-4 also describes the client application programming interface and card command interface for use with the PIV Card.

This part, SP 800-73-4, Part 1 -- PIV Card Application Namespace, Data Model and Representation, specifies the PIV Card Application Namespace, the PIV Data Model and its logical representation on the PIV Card, and is a companion document to FIPS 201.

### 1.3 Effective Date

Federal departments and agencies may implement these recommendations, rather than the previous version, immediately upon publication. With the exception of the requirement for the PIV Card Application to enforce the minimum length requirements for the PINs, pairing code, and PUK, Federal departments and agencies must implement these recommendations no later than 12 months after the effective date of FIPS 201-2.

The requirement to enforce minimum length for the PINs, pairing code, and PUK, at the card level is a security requirement that did not appear in previous versions of SP 800-73. The implementation schedule for this new requirement shall be phased in as part of new card stock acquisition by Federal departments and agencies after final publication of this document.

### 1.4 Audience and Assumptions

This document is targeted at Federal agencies and implementers of PIV systems. Readers are assumed to have a working knowledge of smart card standards and applications.

### 1.5 Document Overview and Structure

All sections in this document are normative (i.e., mandatory for compliance) unless specified as informative (i.e., non-mandatory). Following is the structure of this document:

- **Section 1, Introduction** -- provides the purpose, scope, effective date, audience, and assumptions, of the document and outlines its structure.
- **Section 2, PIV Card Application Namespaces** -- defines the three NIST managed namespaces used by the PIV Card Application.
- **Section 3, PIV Data Model Elements** -- describes the PIV Data Model elements in detail.
- **Section 4, PIV Data Objects Representation** -- describes the format and coding of the PIV data structures used by the PIV client-application programming interface and the PIV Card Application.
- **Section 5, Data Types and Their Representation** -- provides the details of the data types found on the PIV client-application programming interface and the PIV Card Application card command interface.
- **Appendices** -- informative material to aid in understanding information in the body of the document.

## 2. PIV Card Application Namespaces

### 2.1 Namespaces of the PIV Card Application

Names used on the PIV interfaces are drawn from three namespaces managed by NIST:

- Proprietary Identifier eXtension (PIX) of the NIST Registered Application Provider IDentifier (RID)
- ASN.1 object identifiers (OIDs) in the personal identity verification subset of the OIDs managed by NIST
- Basic Encoding Rules -- Tag Length Value (BER-TLV) tags of the NIST PIV coexistent tag allocation scheme

All unspecified names in these managed namespaces are reserved for future use.

All interindustry tags defined in ISO/IEC 7816, Information Technology -- Identification Cards -- Integrated Circuit(s) Card with Contacts [ISO7816], and used in the NIST coexistent tag allocation scheme without redefinition have the same meaning as they have in [ISO7816].

All unspecified values in the following identifier and value namespaces are reserved for future use:

- algorithm identifiers
- key reference values
- cryptographic mechanism identifiers

### 2.2 PIV Card Application AID

The Application IDentifier (AID) of the Personal Identity Verification Card Application (PIV Card Application) shall be:

`A0 00 00 03 08  00 00 10 00  01 00`

The AID of the PIV Card Application consists of the NIST RID (`A0 00 00 03 08`) followed by the application portion of the NIST PIX indicating the PIV Card Application (`00 00 10 00`) and then the version portion of the NIST PIX (`01 00`) for the first version of the PIV Card Application. All other PIX sequences on the NIST RID are reserved for future use.

The PIV Card Application can be selected as the current application by providing the full AID as listed above or by providing the right-truncated version; that is, without the two-byte version, as follows:

`A0 00 00 03 08  00 00 10 00`

## 3. PIV Data Model Elements

This section contains the description of the data elements for personal identity verification, the PIV data model.

A PIV Card Application shall contain seven mandatory interoperable data objects, two conditionally mandatory data objects, and may contain twenty-four optional data objects. The seven mandatory data objects for interoperable use are as follows:

1. Card Capability Container
2. Card Holder Unique Identifier
3. X.509 Certificate for PIV Authentication
4. X.509 Certificate for Card Authentication
5. Cardholder Fingerprints
6. Cardholder Facial Image
7. Security Object

The two data objects that are mandatory if the cardholder has a government-issued email account at the time of credential issuance are:

1. X.509 Certificate for Digital Signature
2. X.509 Certificate for Key Management

The twenty-four optional data objects are as follows:

1. Printed Information
2. Discovery Object
3. Key History Object
4. 20 retired X.509 Certificates for Key Management
5. Cardholder Iris Images

### 3.1 Mandatory Data Elements

This section describes the seven mandatory data objects for interagency interoperable use.

#### 3.1.1 Card Capability Container

The Card Capability Container (CCC) is a mandatory data object whose purpose is to facilitate compatibility of Government Smart Card Interoperability Specification (GSC-IS) applications with PIV Cards.

The CCC supports minimum capability for retrieval of the data model and optionally the application information as specified in [GSC-IS]. The data model of the PIV Card Application shall be identified by data model number `0x10`. Deployed applications use `0x00` through `0x04`. This enables the GSC-IS application domain to correctly identify a new data model namespace and structure as defined in this document.

For PIV Card Applications, the PIV data objects exist in a namespace tightly managed by NIST and a CCC discovery mechanism is not needed by client applications that are not based on GSC-IS. Therefore, all data elements of the CCC, except for the data model number, may optionally have a length value set to zero bytes (i.e., no value field will be supplied). The content of the CCC data elements, other than the data model number, are out of scope for this specification.

#### 3.1.2 Card Holder Unique Identifier

The Card Holder Unique Identifier (CHUID) data object is defined in accordance with the Technical Implementation Guidance: Smart Card Enabled Physical Access Control Systems (TIG SCEPACS) [TIG SCEPACS]. For this specification, the CHUID is common between the contact and contactless interfaces. For dual chip implementations, the CHUID is copied in its entirety between the two chips.

In addition to the requirements specified in TIG SCEPACS, the CHUID on the PIV Card shall meet the following requirements:

- The Buffer Length field is an optional TLV element. This element is the length in bytes of the entire CHUID, excluding the Buffer Length element itself, but including the CHUID's Asymmetric Signature element. The calculation of the asymmetric signature must exclude the Buffer Length element if it is present.
- The Federal Agency Smart Credential Number (FASC-N) shall be in accordance with TIG SCEPACS [TIG SCEPACS] with the exception that credential series, individual credential issue, person identifier, organizational category, organizational identifier, and person/organization association category may be set to zero. A subset of the FASC-N, the FASC-N Identifier, shall be the unique identifier as described in [TIG SCEPACS, Section 6.6]: "The combination of an Agency Code, System Code, and Credential Number is a fully qualified number that is uniquely assigned to a single individual." The Agency Code is assigned to each department or agency by SP 800-87, Codes for Identification of Federal and Federally-Assisted Organizations [SP800-87]. The subordinate System Code and Credential Number value assignment is subject to department or agency policy, provided that the FASC-N identifier (i.e., the concatenated Agency Code, System Code, and Credential Number) is unique for each card. The same FASC-N value shall be used in all the PIV data objects that include the FASC-N.
- The DUNS and Organizational Code fields are optional.
- The Global Unique Identification number (GUID) field must be present, and shall include a Card Universally Unique Identifier (UUID) (see Section 3.4.1).
- The Expiration Date is mapped to the reserved for future use (RFU) tag `0x35`, keeping that within the existing scope of the TIG SCEPACS specification. This field shall be 8 bytes in length and shall be encoded in ASCII as YYYYMMDD. The expiration date shall be the same as printed on the card.
- The optional Cardholder Unique Identification Number field is mapped to RFU tag `0x36`. If present, it shall include a Cardholder UUID as described in Section 3.4.2.
- The CHUID shall be signed in accordance with Section 3.1.2.1. The card issuer's digital signature key shall be used to sign the CHUID and the associated certificate shall be placed in the signature field of the CHUID.

##### 3.1.2.1 Asymmetric Signature Field in CHUID

FIPS 201 requires inclusion of the asymmetric signature field in the CHUID data object. The asymmetric signature data element of the CHUID shall be encoded as a Cryptographic Message Syntax (CMS) external digital signature, as defined in RFC 5652 [RFC5652].

The issuer asymmetric signature field is implemented as a SignedData type, as specified in [RFC5652], and shall include the following information:

- The message shall include a version field specifying version v3
- The digestAlgorithms field shall be as specified in [SP800-78]
- The encapContentInfo shall:
  - Specify an eContentType of id-PIV-CHUIDSecurityObject
  - Omit the eContent field
- The certificates field shall include only a single X.509 certificate, which can be used to verify the signature in the SignerInfo field
- The crls field shall be omitted
- signerInfos shall be present and include only a single SignerInfo
- The SignerInfo shall:
  - Use the issuerAndSerialNumber choice for SignerIdentifier
  - Specify a digestAlgorithm in accordance with [SP800-78]
  - Include, at a minimum, the following signed attributes:
    - A MessageDigest attribute containing the hash computed in accordance with [SP800-78]
    - A pivSigner-DN attribute containing the subject name that appears in the PKI certificate for the entity that signed the CHUID
  - Include the digital signature.

The public key required to verify the digital signature shall be provided in the certificates field in an X.509 digital signature certificate that has been issued in accordance with Section 4.2.1 of FIPS 201-2.

#### 3.1.3 X.509 Certificate for PIV Authentication

The X.509 Certificate for PIV Authentication and its associated private key, as defined in FIPS 201, is used to authenticate the card and the cardholder. The read access control rule for the X.509 Certificate for PIV Authentication is "Always," meaning the certificate can be read without access control restrictions. The Public Key Infrastructure (PKI) cryptographic function (see Table 4) is protected with a Personal Identification Number (PIN) or On-Card biometric Comparison (OCC) access rule. In other words, private key operations using the PIV Authentication key require the PIN or OCC data to be submitted and verified, but a successful submission enables multiple private key operations without additional cardholder consent.

#### 3.1.4 X.509 Certificate for Card Authentication

FIPS 201 specifies the mandatory asymmetric Card Authentication key (CAK) as a private key that may be used to support physical access applications. The read access control rule of the corresponding X.509 Certificate for Card Authentication is "Always," meaning the certificate can be read without access control restrictions. The PKI cryptographic function (see Table 4) is protected with an "Always" access rule. In other words, private key operations can be performed without access control restrictions. The asymmetric CAK is generated by the PIV Card Issuer in accordance with FIPS 140-2 requirements for key generation. An asymmetric CAK may be generated on-card or off-card. If an asymmetric CAK is generated off-card, the result of each key generation shall be injected into at most one PIV Card.

#### 3.1.5 Cardholder Fingerprints

The fingerprint data object specifies the primary and secondary fingerprints for off-card matching in accordance with FIPS 201.

#### 3.1.6 Cardholder Facial Image

The facial image data object supports visual authentication by a guard, and may also be used for automated facial authentication in operator-attended PIV issuance, reissuance, and verification data reset processes.

#### 3.1.7 Security Object

The Security Object is in accordance with Appendix C of PKI for Machine Readable Travel Documents (MRTD) Offering ICC Read-Only Access Version 1.1 [MRTD]. Tag `0xBA` is used to map the ContainerIDs in the PIV data model to the 16 Data Groups specified in the MRTD. The mapping enables the Security Object to be fully compliant for future activities with identity documents.

The "DG-number-to-Container-ID" mapping object TLV in tag `0xBA` encapsulates a series of three-byte sequences -- one for each PIV data object included in the Security Object. The first byte is the Data Group (DG) number, and the second and third bytes are the most and least significant bytes (respectively) of the Container ID value. The DG number assignment is arbitrary; however, the same number assignment applies to the DataGroupNumber(s) in the DataGroupHash(es). This will ensure that the ContainerIDs in the mapping object refer to the correct hash values in the Security Object (`0xBB`).

The `0xBB` Security Object is formatted according to [MRTD, Appendix C]. The Logical Data Structure (LDS) Security Object itself must be in ASN.1 DER format, formatted as specified in [MRTD, Appendix C.2]. This structure is then inserted into the encapContentInfo field of the Cryptographic Message Syntax (CMS) object specified in [MRTD, Appendix C.1].

The card issuer's digital signature key used to sign the CHUID shall also be used to sign the Security Object. The signature field of the Security Object, tag `0xBB`, shall omit the issuer's certificate, since it is included in the CHUID. At a minimum, unsigned data objects, such as the Printed Information data object, shall be included in the Security Object if present. For maximum protection against credential splicing attacks (credential substitution), it is recommended, however, that all PIV data objects, except the PIV X.509 certificates, be included in the Security Object.

### 3.2 Conditional Data Elements

The following two data elements are mandatory if the cardholder has a government-issued email account at the time of credential issuance. These two data elements, when implemented, shall conform to the specifications provided in this document.

#### 3.2.1 X.509 Certificate for Digital Signature

The X.509 Certificate for Digital Signature and its associated private key, as defined in FIPS 201, support the use of digital signatures for the purpose of document signing. The read access control rule for the X.509 Certificate for Digital Signing is "Always," meaning the certificate can be read without access control restrictions. The PKI cryptographic function (see Table 4) is protected with a "PIN Always" or "OCC Always" access rule. In other words, the PIN or OCC data must be submitted and verified every time immediately before a digital signature key operation. This ensures cardholder participation every time the private key is used for digital signature generation.

#### 3.2.2 X.509 Certificate for Key Management

The X.509 Certificate for Key Management and its associated private key, as defined in FIPS 201, support the use of encryption for the purpose of confidentiality. This key pair may be escrowed by the issuer for key recovery purposes. The read access control rule for the X.509 certificate is "Always," meaning the certificate can be read without access control restrictions. The PKI cryptographic function (see Table 4) is protected with a "PIN" or "OCC" access rule. In other words, once the PIN or OCC data is submitted and verified, subsequent key management key operations can be performed without requiring the PIN or OCC data again. This enables multiple private key operations without additional cardholder consent.

### 3.3 Optional Data Elements

The twenty-four optional data elements of FIPS 201, when implemented, shall conform to the specifications provided in this document.

#### 3.3.1 Printed Information

All FIPS 201 mandatory information printed on the card is duplicated on the chip in this data object. The printed information data object shall not be modified post-issuance. The Security Object enforces integrity of this information according to the issuer. This provides specific protection that the card information must match the printed information, mitigating alteration risks on the printed media.

#### 3.3.2 Discovery Object

The Discovery Object, if implemented, is the `0x7E` interindustry ISO/IEC 7816-6 template that nests interindustry data objects. For the Discovery Object, the `0x7E` template nests two mandatory BER-TLV structured interindustry data elements: 1) tag `0x4F` contains the AID of the PIV Card Application and 2) tag `0x5F2F` lists the PIN Usage Policy. The Discovery Object may optionally include tag `0x7F61`, the Biometric Information Template (BIT), and tag `0x5F50`, the Uniform Resource Locator (URL).

- Tag `0x4F` encodes the PIV Card Application AID as follows:
  `4F 0B A0 00 00 03 08 00 00 10 00 01 00`

- Tag `0x5F2F` encodes the PIN Usage Policy as follows:

  **First byte:**

  | Bit | Meaning |
  |-----|---------|
  | Bit 7 | Indicates whether the PIV Card Application PIN satisfies the PIV Access Control Rules (ACRs) for command execution and data object access. Bit 7 shall always be set to 1. |
  | Bit 6 | Indicates whether the Global PIN satisfies the PIV ACRs for command execution and PIV data object access. |
  | Bit 5 | Indicates whether the pairing code is implemented. |
  | Bits 8, 4-1 | Shall be set to zero. |

  **Table 1. First Byte of PIN Usage Policy Discovery**

  | Value | Definition |
  |-------|-----------|
  | `0x40` | PIV Card Application PIN alone satisfies the PIV ACRs. Pairing code has not been implemented. |
  | `0x50` | PIV Card Application PIN alone satisfies the PIV ACRs. Pairing code has been implemented. |
  | `0x60` | Both PIV Card Application PIN and Global PIN satisfy PIV ACRs. Pairing code has not been implemented. |
  | `0x70` | Both PIV Card Application PIN and Global PIN satisfy PIV ACRs. Pairing code has been implemented. |

  **Second byte:** The second byte of the PIN Usage Policy encodes the cardholder's PIN preference for PIV Cards with both the PIV Card Application PIN and the Global PIN enabled:

  | Value | Meaning |
  |-------|---------|
  | `0x10` | PIV Card Application PIN is the primary PIN used to satisfy the PIV ACRs for command execution and object access. |
  | `0x20` | Global PIN is the primary PIN used to satisfy the PIV ACRs for command execution and object access. |

  PIV Card Applications that implement the pairing code shall implement the Discovery Object with the first byte of the PIN Usage Policy set to `0x50` or `0x70`. PIV Card Applications for which both the PIV Card Application PIN and the Global PIN satisfy the PIV ACRs for PIV data object access and command execution shall implement the Discovery Object with the PIN Usage Policy set to `0x60 zz` or `0x70 zz` where zz is either `0x10` or `0x20`.

  > Note: If the first byte is set to `0x40` or `0x50`, then the second byte is RFU and shall be set to `0x00`.

- Tag `0x7F61` encodes the configuration information of the OCC data. The encoding of the BIT shall be as specified in Table 7 of SP 800-76-2. This tag shall be absent if OCC does not satisfy the PIV ACRs for command execution and data object access. The Discovery Object shall be implemented and tag `0x7F61` shall be present when OCC satisfies the PIV ACRs for PIV data objects access and command execution.

- Tag `0x5F50` contains an HTTP URL [RFC2616] that specifies the location of the content signing certificate needed to verify the signature on the PIV Card's card verifiable certificate (see Section 5.1.2). The location specified by the URL shall contain exactly one certificate, encoded in DER format, in accordance with [RFC2585]. The Discovery Object shall be implemented and tag `0x5F50` shall be present if the PIV Card supports secure messaging.

**Encoding examples:**

If the card does not support either OCC or secure messaging:

```
7E 12  4F 0B A0 00 00 03 08 00 00 10 00 01 00  5F 2F 02 xx yy
```

If OCC and secure messaging are supported by the card:

```
7E L1  4F 0B A0 00 00 03 08 00 00 10 00 01 00  5F 2F 02 xx yy  7F 61 L2 ...  5F 50 L3 ...
```

Where xx and yy encode the first and second byte of the PIN Usage Policy, and L1, L2, and L3 provide the lengths of `7E`, `7F61`, and `5F50` respectively.

The Security Object enforces integrity of the Discovery Object according to the issuer.

#### 3.3.3 Key History Object

Up to twenty retired key management private keys may be stored in the PIV Card Application. The Key History object provides information about the retired key management private keys that are present within the PIV Card Application. Retired key management private keys are private keys that correspond to X.509 Certificates for Key Management that have expired, have been revoked, or have otherwise been superseded. The Key History object shall be present in the PIV Card Application if the PIV Card Application contains any retired key management private keys, but may be present even if no such keys are present in the PIV Card Application. For each retired key management private key in the PIV Card Application, the corresponding certificate may either be present within the PIV Card Application or may only be available from an on-line repository.

The Key History object includes two mandatory fields, keysWithOnCardCerts and keysWithOffCardCerts, and one optional field, offCardCertURL. The keysWithOnCardCerts field indicates the number of retired private keys within the PIV Card Application for which the corresponding certificates are also stored within the PIV Card Application. The keysWithOffCardCerts field indicates the number of retired private keys within the PIV Card Application for which the corresponding certificates are not stored within the PIV Card Application. The numeric values in both keysWithOnCardCerts and keysWithOffCardCerts are represented as unsigned binary integers. The offCardCertURL field contains a URL that points to a file containing the certificates corresponding to all of the retired private keys within the PIV Card Application, including those for which the corresponding certificate is also stored within the PIV Card Application. The offCardCertURL field shall be present if the keysWithOffCardCerts value is greater than zero and shall be absent if the values of both keysWithOnCardCerts and keysWithOffCardCerts are zero. The offCardCertURL field may be present if the keysWithOffCardCerts value is zero but the keysWithOnCardCerts value is greater than zero.

The file that is pointed to by the offCardCertURL field shall contain the DER encoding of the following data structure:

```asn1
OffCardKeyHistoryFile ::= SEQUENCE SIZE (1..20) OF SEQUENCE {
    keyReference    OCTET STRING (SIZE(1))
    cert            Certificate
}
```

Where keyReference is the key reference for the private key on the card and cert is the corresponding X.509 certificate. The offCardCertURL field shall have the following format:

```
http://<DNS name>/<ASCII-HEX encoded SHA-256 hash of OffCardKeyHistoryFile>
```

The private keys for which the corresponding certificates are stored within the PIV Card Application shall be assigned to the lowest numbered key references reserved for retired key management private keys. For example if keysWithOnCardCerts is 5, then the corresponding private keys shall be assigned to key references `82`, `83`, `84`, `85`, and `86`.

The private keys for which the corresponding certificates are not stored within the PIV Card Application shall be assigned to the highest numbered key references reserved for retired key management private keys. For example, if keysWithOffCardCerts is 3, then the corresponding private keys shall be assigned to key references `93`, `94`, and `95`.

Private keys do not have to be stored within the PIV Card Application in the order of their age. However, if the certificates corresponding to only some of the retired key management private keys are available within the PIV Card Application then the certificates that are stored in the PIV Card Application shall be the ones that were most recently issued.

The Key History object is only available over the contact and virtual contact interfaces (VCI). The read access control rule for the Key History object is "Always," meaning that it can be read without access control restrictions.

The Security Object enforces integrity of the Key History object according to the issuer.

#### 3.3.4 Retired X.509 Certificates for Key Management

These objects hold the X.509 Certificates for Key Management corresponding to retired key management private keys, as described in Section 3.3.3. Retired key management private keys and their corresponding certificates are only available over the contact interface or VCI. The read access control rule for these certificates is "Always," meaning the certificates can be read without access control restrictions. The PKI cryptographic function (see Table 4) for all of the retired key management private keys is protected with a "PIN" or "OCC" access rule. In other words, once the PIN or OCC data is submitted and verified, subsequent key management key operations can be performed with any of the retired key management private keys without requiring the PIN or OCC data again. This enables multiple private key operations without additional cardholder consent.

#### 3.3.5 Cardholder Iris Images

The iris images data object specifies compact images of the cardholder's irises. The images are suitable for use in iris recognition systems for automated identity verification.

### 3.4 Inclusion of Universally Unique Identifiers (UUIDs)

This specification provides support for two UUIDs on a PIV Card. The Card UUID is a UUID that is unique for each card, and it shall be present on all PIV Cards. The Cardholder UUID is a UUID that is a persistent identifier for the cardholder, and it is optional to implement. The requirements for these UUIDs are provided in the following subsections.

#### 3.4.1 Card UUID

FIPS 201 requires PIV Cards to include a Card UUID. The Card UUID shall be included on PIV Cards as follows:

1. The value of the GUID data element of the CHUID data object shall be a 16-byte binary representation of a valid UUID [RFC4122]. The UUID should be version 1, 4, or 5, as specified in [RFC4122, Section 4.1.3].
2. The same 16-byte binary representation of the UUID value shall be present as the value of an entryUUID attribute, as defined in [RFC4530], in any CMS-signed data object that is required to contain a pivFASC-N attribute on a PIV Card, i.e., in the mandatory cardholder fingerprint template and facial image data objects as well as in the optional cardholder iris images data object when present.
3. If the PIV Card supports secure messaging, then the same 16-byte binary representation of the UUID value shall be used as the Subject Identifier in the card verifiable certificate (CVC), as specified in Part 2, Section 4.1.5.
4. The string representation of the same UUID value shall be present in the X.509 Certificate for PIV Authentication and the X.509 Certificate for Card Authentication, in the subjectAltName extension encoded as a URI, as specified by [RFC4122, Section 3].

#### 3.4.2 Cardholder UUID

As defined in Section 3.1.2, the CHUID may optionally include a Cardholder UUID. When present, the Cardholder UUID shall be a 16-byte binary representation of a valid UUID, and it shall be version 1, 4, or 5, as specified in [RFC4122, Section 4.1.3].

### 3.5 Data Object Containers and Associated Access Rules and Interface Modes

Table 2 defines a high level view of the data model. Each on-card storage container is labeled either as Mandatory (M), Optional (O), or Conditional (C). The conditional data objects are digital signature key and key management key, which are mandatory if the cardholder has a government-issued email account at the time of credential issuance. This data model is designed to enable and support dual interface cards. Note that access conditions based on the interface mode (contact vs. contactless) take precedence over all Access Rules defined in Table 2, Column 3.

**Table 2. Data Model Containers**

| Container Name | ID | Interface | M/O/C |
|---|---|---|---|
| Card Capability Container | `0xDB00` | Contact and Contactless | M |
| Card Holder Unique Identifier | `0x3000` | Contact and Contactless | M |
| X.509 Certificate for PIV Authentication | `0x0101` | Contact and Contactless | M |
| X.509 Certificate for Card Authentication | `0x0500` | Contact and Contactless | M |
| Cardholder Fingerprints | `0x6010` | Contact | M |
| Cardholder Facial Image | `0x6030` | Contact | M |
| Security Object | `0x9000` | Contact and Contactless | M |
| X.509 Certificate for Digital Signature | `0x0100` | Contact | C |
| X.509 Certificate for Key Management | `0x0102` | Contact | C |
| Printed Information | `0x3001` | Contact | O |
| Discovery Object | `0x6050` | Contact and Contactless | O |
| Key History Object | `0x6060` | Contact | O |
| Cardholder Iris Images | `0x1015` | Contact | O |
| Retired X.509 Certificate for Key Management 1 | `0x1001` | Contact | O |
| Retired X.509 Certificate for Key Management 2 | `0x1002` | Contact | O |
| Retired X.509 Certificate for Key Management 3 | `0x1003` | Contact | O |
| Retired X.509 Certificate for Key Management 4 | `0x1004` | Contact | O |
| Retired X.509 Certificate for Key Management 5 | `0x1005` | Contact | O |
| Retired X.509 Certificate for Key Management 6 | `0x1006` | Contact | O |
| Retired X.509 Certificate for Key Management 7 | `0x1007` | Contact | O |
| Retired X.509 Certificate for Key Management 8 | `0x1008` | Contact | O |
| Retired X.509 Certificate for Key Management 9 | `0x1009` | Contact | O |
| Retired X.509 Certificate for Key Management 10 | `0x100A` | Contact | O |
| Retired X.509 Certificate for Key Management 11 | `0x100B` | Contact | O |
| Retired X.509 Certificate for Key Management 12 | `0x100C` | Contact | O |
| Retired X.509 Certificate for Key Management 13 | `0x100D` | Contact | O |
| Retired X.509 Certificate for Key Management 14 | `0x100E` | Contact | O |
| Retired X.509 Certificate for Key Management 15 | `0x100F` | Contact | O |
| Retired X.509 Certificate for Key Management 16 | `0x1010` | Contact | O |
| Retired X.509 Certificate for Key Management 17 | `0x1011` | Contact | O |
| Retired X.509 Certificate for Key Management 18 | `0x1012` | Contact | O |
| Retired X.509 Certificate for Key Management 19 | `0x1013` | Contact | O |
| Retired X.509 Certificate for Key Management 20 | `0x1014` | Contact | O |

Appendix A provides a detailed spreadsheet for the data model. ContainerIDs and tags within the containers for each data object are defined by this data model in accordance with SP 800-73-4 naming conventions.

## 4. PIV Data Objects Representation

### 4.1 Data Objects Definition

A data object is an item of information seen on the card command interface for which is specified a name, a description of logical content, a format, and a coding. Each data object has a globally unique name called its object identifier (OID), as defined in ISO/IEC 8824-2:2002 [ISO8824].

A data object whose data content is encoded as a BER-TLV data structure as in ISO/IEC 8825-1:2002 [ISO8825] is called a BER-TLV data object.

#### 4.1.1 Data Object Content

The content of a data object is the sequence of bytes that are said to be contained in or to be the value of the data object. The number of bytes in this byte sequence is referred to as the length of the data content and also as the size of the data object. The first byte in the sequence is regarded as being at byte position or offset zero in the content of the data object.

The data content of a BER-TLV data object may consist of other BER-TLV data objects. In this case the tag of the data object indicates that the data object is a constructed data object. A BER-TLV data object that is not a constructed data object is called a primitive data object.

The PIV data objects are BER-TLV objects encoded as per [ISO8825], except that tag values of the PIV data object's inner tag assignments do not conform to BER-TLV requirements. This is due to the need to accommodate legacy tags inherited from [GSC-IS].

When a data object is created and not personalized, the data object shall be set to zero-length value.

### 4.2 OIDs and Tags of PIV Card Application Data Objects

Table 3 lists the ASN.1 object identifiers and BER-TLV tags of the thirty-three PIV Card Application data objects. For the purpose of constructing PIV Card Application data object names in the CardApplicationURL in the CCC of the PIV Card Application, the NIST RID (`A0 00 00 03 08`) shall be used and the card application type shall be set to `00`.

### 4.3 Object Identifiers

Each of the data objects in the PIV Card Application has been provided with a three-byte BER-TLV tag and an ASN.1 OID from the NIST personal identity verification arc. These object identifier assignments are given in Table 3.

A data object shall be identified on the PIV client-application programming interface using its OID. An object identifier on the PIV client-application programming interface shall be a dot-delimited string of the integer components of the OID. For example, the representation of the OID of the CHUID on the PIV client-application programming interface is "2.16.840.1.101.3.7.2.48.0."

A data object shall be identified on the PIV Card Application card command interface using its BER-TLV tag. For example, the CHUID is identified on the card command interface to the PIV Card Application by the three-byte identifier `5FC102`.

Table 2 lists the ACRs of the thirty-three PIV Card Application data objects. See Table 4 in Section 5.1 and Table 6-3 in Special Publication 800-78 [SP800-78] for the key references and permitted algorithms associated with these authenticable entities.

**Table 3. Object Identifiers of the PIV Data Objects for Interoperable Use**

| Data Object | ASN.1 OID | BER-TLV Tag |
|---|---|---|
| Card Capability Container | 2.16.840.1.101.3.7.1.219.0 | `5FC107` |
| Card Holder Unique Identifier | 2.16.840.1.101.3.7.2.48.0 | `5FC102` |
| X.509 Certificate for PIV Authentication | 2.16.840.1.101.3.7.2.1.1 | `5FC105` |
| Cardholder Fingerprints | 2.16.840.1.101.3.7.2.96.16 | `5FC103` |
| Security Object | 2.16.840.1.101.3.7.2.144.0 | `5FC106` |
| Cardholder Facial Image | 2.16.840.1.101.3.7.2.96.48 | `5FC108` |
| X.509 Certificate for Card Authentication | 2.16.840.1.101.3.7.2.5.0 | `5FC101` |
| X.509 Certificate for Digital Signature | 2.16.840.1.101.3.7.2.1.0 | `5FC10A` |
| X.509 Certificate for Key Management | 2.16.840.1.101.3.7.2.1.2 | `5FC10B` |
| Printed Information | 2.16.840.1.101.3.7.2.48.1 | `5FC109` |
| Discovery Object | 2.16.840.1.101.3.7.2.96.80 | `7E` |
| Key History Object | 2.16.840.1.101.3.7.2.96.96 | `5FC10C` |
| Retired X.509 Certificate for Key Management 1 | 2.16.840.1.101.3.7.2.16.1 | `5FC10D` |
| Retired X.509 Certificate for Key Management 2 | 2.16.840.1.101.3.7.2.16.2 | `5FC10E` |
| Retired X.509 Certificate for Key Management 3 | 2.16.840.1.101.3.7.2.16.3 | `5FC10F` |
| Retired X.509 Certificate for Key Management 4 | 2.16.840.1.101.3.7.2.16.4 | `5FC110` |
| Retired X.509 Certificate for Key Management 5 | 2.16.840.1.101.3.7.2.16.5 | `5FC111` |
| Retired X.509 Certificate for Key Management 6 | 2.16.840.1.101.3.7.2.16.6 | `5FC112` |
| Retired X.509 Certificate for Key Management 7 | 2.16.840.1.101.3.7.2.16.7 | `5FC113` |
| Retired X.509 Certificate for Key Management 8 | 2.16.840.1.101.3.7.2.16.8 | `5FC114` |
| Retired X.509 Certificate for Key Management 9 | 2.16.840.1.101.3.7.2.16.9 | `5FC115` |
| Retired X.509 Certificate for Key Management 10 | 2.16.840.1.101.3.7.2.16.10 | `5FC116` |
| Retired X.509 Certificate for Key Management 11 | 2.16.840.1.101.3.7.2.16.11 | `5FC117` |
| Retired X.509 Certificate for Key Management 12 | 2.16.840.1.101.3.7.2.16.12 | `5FC118` |
| Retired X.509 Certificate for Key Management 13 | 2.16.840.1.101.3.7.2.16.13 | `5FC119` |
| Retired X.509 Certificate for Key Management 14 | 2.16.840.1.101.3.7.2.16.14 | `5FC11A` |
| Retired X.509 Certificate for Key Management 15 | 2.16.840.1.101.3.7.2.16.15 | `5FC11B` |
| Retired X.509 Certificate for Key Management 16 | 2.16.840.1.101.3.7.2.16.16 | `5FC11C` |
| Retired X.509 Certificate for Key Management 17 | 2.16.840.1.101.3.7.2.16.17 | `5FC11D` |
| Retired X.509 Certificate for Key Management 18 | 2.16.840.1.101.3.7.2.16.18 | `5FC11E` |
| Retired X.509 Certificate for Key Management 19 | 2.16.840.1.101.3.7.2.16.19 | `5FC11F` |
| Retired X.509 Certificate for Key Management 20 | 2.16.840.1.101.3.7.2.16.20 | `5FC120` |
| Cardholder Iris Images | 2.16.840.1.101.3.7.2.16.21 | `5FC121` |

## 5. Data Types and Their Representation

This section provides a description of the data types used in the PIV Client Application Programming Interface (SP 800-73-4, Part 3) and PIV Card Command Interface (SP 800-73-4, Part 2). Unless otherwise indicated, the representation shall be the same on both interfaces.

The data types are defined in Part 1, rather than in Parts 2 and 3 in order to achieve smart card platform independence from Part 1. Thus, non-government smart card programs can readily adopt the interface specifications in Parts 2 and 3 while customizing Part 1 to their own data model, data types, and namespaces.

### 5.1 Key References

A key reference is a one-byte reference data identifier that specifies a cryptographic key or PIN according to its PIV Key Type. Table 4 and SP 800-78, Table 6-1, define the key reference values that shall be used on the PIV interfaces. The key reference values are used, for example, in a cryptographic protocol such as an authentication or a signing protocol. Key references are only assigned to private and secret (symmetric) keys, PINs, PUK, OCC, and the pairing code. All other PIV Card Application key reference values are reserved for future use.

Secure Messaging (SM) is defined in Section 5.4 and VCI is defined in Section 5.5.

**Table 4. PIV Card Application Authentication and Key References**

| Reference | PIV Key Type | Security Condition for Use | Retry Reset | Unblocks |
|---|---|---|---|---|
| `00` | Global PIN | PIN (contact); VCI (contactless) | Platform | Platform |
| `80` | PIV Card Application PIN | PIN (contact); VCI (contactless) | Platform | Platform |
| `81` | PIN Unblocking Key (PUK) | Never | -- | -- |
| `96` | Primary Finger OCC | OCC (contact); VCI (contactless) | Never | -- |
| `97` | Secondary Finger OCC | OCC (contact); VCI (contactless) | Never | -- |
| `98` | Pairing Code | Always | Platform | Platform |
| `03` | PIV Secure Messaging Key | Always | Never | -- |
| `9A` | PIV Authentication Key | PIN or OCC | Never | -- |
| `9B` | PIV Card Application Administration Key | Never (external) | Never | -- |
| `9C` | Digital Signature Key | PIN Always or OCC Always | Never | -- |
| `9D` | Key Management Key | PIN or OCC | Never | -- |
| `9E` | Card Authentication Key | Always | Never | -- |
| `82`-`95` | Retired Key Management Keys (20 keys) | PIN or OCC | Never | -- |

When represented as a byte, the key reference occupies bits b8 and b5-b1, while b7 and b6 shall be set to 0. If b8 is 0 then the key reference names global reference data. If b8 is 1, then the key reference names application-specific reference data.

The access control rules for PIV data object access shall reference the PIV Card Application PIN and may optionally reference the cardholder Global PIN or OCC data. If the Global PIN is used by the PIV Card Application then the Global PIN format shall follow the PIV Card Application PIN format defined in Section 2.4.3 of Part 2.

PIV Card Applications with the Discovery Object, and the first byte of the PIN Usage Policy value set to `0x60` or `0x70` as per Section 3.3.2, shall reference the PIV Card Application PIN as well as the cardholder Global PIN in the access control rules for PIV data object access. Additionally, the PIV Card Application card commands can change the status of the Global PIN, and may change its reference data while the PIV Card Application is the currently selected application.

> Note: The rest of the document uses "PIN" to mean either the PIV Card Application PIN or the Global PIN.

#### 5.1.1 OCC Data

This document does not specify how the biometric reference data and comparison parameters are stored internally on the card. Moreover, the export of the biometric reference data shall not be allowed. Configuration data tag `0x7F61` related to the biometric reference data may be read as described in Section 3.3.2. Configuration data is defined in Table 7 of [SP 800-76].

#### 5.1.2 PIV Secure Messaging Key

If the PIV Card supports secure messaging, the PIV Secure Messaging key shall be generated on the PIV Card and the PIV Card shall not permit exportation of the PIV Secure Messaging key. The cryptographic operations that use the PIV Secure Messaging key shall be available through the contact and contactless interfaces of the PIV Card. The PKI cryptographic function (see Table 4) is protected with an "Always" access rule. In other words, private key operations (i.e., use of the key to establish session keys for secure messaging) may be performed without access control restrictions.

The PIV Card shall store a corresponding card verifiable certificate (CVC) to support validation of the public key by the relying party. The format for CVC shall be as specified in Part 2, Section 4.1.5. The public key required to verify the digital signature of the CVC shall be provided in a content signing certificate, which shall be an X.509 digital signature certificate issued under the id-fpki-common-piv-contentSigning policy of [COMMON]. The content signing certificate shall also include an extended key usage (extKeyUsage) extension asserting id-PIV-content-signing. The content signing certificate shall be publicly available via a URL specified in the Discovery Object (see Section 3.3.2). The content signing certificate needed to verify the digital signature of a CVC of a valid PIV Card shall not be expired.

### 5.2 PIV Algorithm Identifier

A PIV algorithm identifier is a one-byte identifier of a cryptographic algorithm. The identifier specifies a cryptographic algorithm and key size. For symmetric cryptographic operations, the algorithm identifier also specifies a mode of operation (i.e., ECB). SP 800-78, Table 6-2 lists the PIV algorithm identifiers for the cryptographic algorithms that may be recognized on the PIV interfaces.

### 5.3 Cryptographic Mechanism Identifiers

Cryptographic Mechanism Identifiers are defined in Table 5. These identifiers serve as inputs to the GENERATE ASYMMETRIC KEY PAIR card command and the Part 3 pivGenerateKeyPair() client API function call, which initiates the generation and storage of the asymmetric key pair.

**Table 5. Cryptographic Mechanism Identifiers**

| Identifier | Description | Parameter |
|---|---|---|
| `06` | RSA 1024 | Optional public exponent encoded big-endian |
| `07` | RSA 2048 | Optional public exponent encoded big-endian |
| `11` | ECC: Curve P-256 | None |
| `14` | ECC: Curve P-384 | None |

All other cryptographic mechanism identifier values are reserved for future use.

### 5.4 Secure Messaging

A PIV Card Application may optionally support Secure Messaging (SM). When secure messaging is established, the PIV Card Application is authenticated to the relying system and a set of symmetric session keys are established, which are used to provide confidentiality and integrity protection for the card commands that are sent to the card using secure messaging as well as for the responses from the PIV Card.

If implemented, SM for non-card-management operations shall only be established using the PIV Secure Messaging key specified in Table 4 and the SM protocol in accordance with the specifications in Section 4 of Part 2.

### 5.5 Virtual Contact Interface

Once secure messaging has been established over the contactless interface, a VCI may be established by the presentation of a valid pairing code to the PIV Card using secure messaging. All non-card-management operations that are allowed over contact interface may be carried out over the VCI. Support for the VCI and the pairing code is optional.

### 5.6 Status Words

A Status Word (SW) is a 2-byte value returned by a card command at the card edge. The first byte of a status word is referred to as SW1 and the second byte of a status word is referred to as SW2.

Recognized values of all SW1-SW2 pairs used as return values on the card command interface and their interpretation are given in Table 6. The descriptions of individual card commands provide additional information for interpreting returned status words.

**Table 6. Status Words**

| SW1 | SW2 | Meaning |
|---|---|---|
| `61` | `xx` | Successful execution where SW2 encodes the number of response data bytes still available |
| `63` | `CX` | Verification failed, X indicates the number of further allowed retries or resets |
| `68` | `82` | Secure messaging not supported |
| `69` | `82` | Security condition not satisfied |
| `69` | `83` | Authentication method blocked |
| `69` | `87` | Expected secure messaging data objects are missing |
| `69` | `88` | Secure messaging data objects are incorrect |
| `6A` | `80` | Incorrect parameter in command data field |
| `6A` | `81` | Function not supported |
| `6A` | `82` | Data object or application not found |
| `6A` | `84` | Not enough memory |
| `6A` | `86` | Incorrect parameter in P1 or P2 |
| `6A` | `88` | Referenced data or reference data not found |
| `90` | `00` | Successful execution |

## Appendix A -- PIV Data Model

The PIV data model number is `0x10`, and the data model version number is `0x01`.

The SP 800-73-4 specification does not provide mechanisms to read partial contents of a PIV data object. Individual access to the TLV elements within a container is not supported. For each container, compliant cards shall return all TLV elements of the container in the order listed in this appendix.

Both single-chip/dual-interface and dual-chip implementations are feasible. In the single-chip/dual-interface configuration, the PIV Card Application shall be provided the information regarding which interface is in use. In the dual-chip configuration, a separate PIV Card Application shall be loaded on each chip.

**Table 7. PIV Data Containers**

| Container Description | ContainerID | BER-TLV Tag | Interface |
|---|---|---|---|
| Card Capability Container | `0xDB00` | `5FC107` | Contact and Contactless |
| Card Holder Unique Identifier | `0x3000` | `5FC102` | Contact and Contactless |
| X.509 Certificate for PIV Authentication (Key Reference `9A`) | `0x0101` | `5FC105` | Contact and Contactless |
| Cardholder Fingerprints | `0x6010` | `5FC103` | Contact |
| Security Object | `0x9000` | `5FC106` | Contact and Contactless |
| Cardholder Facial Image | `0x6030` | `5FC108` | Contact |
| X.509 Certificate for Card Authentication (Key Reference `9E`) | `0x0500` | `5FC101` | Contact and Contactless |
| X.509 Certificate for Digital Signature (Key Reference `9C`) | `0x0100` | `5FC10A` | Contact |
| X.509 Certificate for Key Management (Key Reference `9D`) | `0x0102` | `5FC10B` | Contact |
| Printed Information | `0x3001` | `5FC109` | Contact |
| Discovery Object | `0x6050` | `7E` | Contact and Contactless |
| Key History Object | `0x6060` | `5FC10C` | Contact |
| Retired X.509 Certificate for Key Management 1 (Key reference `82`) | `0x1001` | `5FC10D` | Contact |
| Retired X.509 Certificate for Key Management 2 (Key reference `83`) | `0x1002` | `5FC10E` | Contact |
| Retired X.509 Certificate for Key Management 3 (Key reference `84`) | `0x1003` | `5FC10F` | Contact |
| Retired X.509 Certificate for Key Management 4 (Key reference `85`) | `0x1004` | `5FC110` | Contact |
| Retired X.509 Certificate for Key Management 5 (Key reference `86`) | `0x1005` | `5FC111` | Contact |
| Retired X.509 Certificate for Key Management 6 (Key reference `87`) | `0x1006` | `5FC112` | Contact |
| Retired X.509 Certificate for Key Management 7 (Key reference `88`) | `0x1007` | `5FC113` | Contact |
| Retired X.509 Certificate for Key Management 8 (Key reference `89`) | `0x1008` | `5FC114` | Contact |
| Retired X.509 Certificate for Key Management 9 (Key reference `8A`) | `0x1009` | `5FC115` | Contact |
| Retired X.509 Certificate for Key Management 10 (Key reference `8B`) | `0x100A` | `5FC116` | Contact |
| Retired X.509 Certificate for Key Management 11 (Key reference `8C`) | `0x100B` | `5FC117` | Contact |
| Retired X.509 Certificate for Key Management 12 (Key reference `8D`) | `0x100C` | `5FC118` | Contact |
| Retired X.509 Certificate for Key Management 13 (Key reference `8E`) | `0x100D` | `5FC119` | Contact |
| Retired X.509 Certificate for Key Management 14 (Key reference `8F`) | `0x100E` | `5FC11A` | Contact |
| Retired X.509 Certificate for Key Management 15 (Key reference `90`) | `0x100F` | `5FC11B` | Contact |
| Retired X.509 Certificate for Key Management 16 (Key reference `91`) | `0x1010` | `5FC11C` | Contact |
| Retired X.509 Certificate for Key Management 17 (Key reference `92`) | `0x1011` | `5FC11D` | Contact |
| Retired X.509 Certificate for Key Management 18 (Key reference `93`) | `0x1012` | `5FC11E` | Contact |
| Retired X.509 Certificate for Key Management 19 (Key reference `94`) | `0x1013` | `5FC11F` | Contact |
| Retired X.509 Certificate for Key Management 20 (Key reference `95`) | `0x1014` | `5FC120` | Contact |
| Cardholder Iris Images | `0x1015` | `5FC121` | Contact |

Note that all data elements of the following data objects are mandatory unless specified as optional or conditional.

**Table 8. Card Capability Container (ContainerID `0xDB00`)**

| Data Element | Tag | Notes |
|---|---|---|
| Card Identifier | `0xF0` | |
| Capability Container version number | `0xF1` | |
| Capability Grammar version number | `0xF2` | |
| Applications CardURL | `0xF3` | |
| PKCS#15 | `0xF4` | |
| Registered Data Model number | `0xF5` | |
| Access Control Rule Table | `0xF6` | |
| Card APDUs | `0xF7` | |
| Redirection Tag | `0xFA` | |
| Capability Tuples (CTs) | `0xFB` | |
| Status Tuples (STs) | `0xFC` | |
| Next CCC | `0xFD` | |
| Extended Application CardURL (Optional) | `0xE3` | |
| Security Object Buffer (Optional) | `0xB4` | |

**Table 9. Card Holder Unique Identifier (ContainerID `0x3000`)**

| Data Element | Tag | Notes |
|---|---|---|
| Buffer Length (Optional) | `0xEE` | |
| FASC-N | `0x30` | |
| Organization Identifier (Optional) | `0x32` | |
| DUNS (Optional) | `0x33` | |
| GUID | `0x34` | |
| Expiration Date | `0x35` | YYYYMMDD |
| Cardholder Unique Identification Number (Optional) | `0x36` | |
| Issuer Asymmetric Signature | `0x3E` | |
| Error Detection Code | `0xFE` | Length set to 0 bytes |

**Table 10. X.509 Certificate for PIV Authentication (ContainerID `0x0101`)**

| Data Element | Tag | Notes |
|---|---|---|
| Certificate | `0x70` | |
| CertInfo | `0x71` | |
| MSCUID (Optional) | `0x72` | |
| Error Detection Code | `0xFE` | |

**Table 11. Cardholder Fingerprints (ContainerID `0x6010`)**

| Data Element | Tag | Notes |
|---|---|---|
| Fingerprint I & II | `0xBC` | Max 4000 bytes (recommended) |
| Error Detection Code | `0xFE` | |

**Table 12. Security Object (ContainerID `0x9000`)**

| Data Element | Tag | Notes |
|---|---|---|
| Mapping of DG to ContainerID | `0xBA` | |
| Security Object | `0xBB` | |
| Error Detection Code | `0xFE` | |

**Table 13. Cardholder Facial Image (ContainerID `0x6030`)**

| Data Element | Tag | Notes |
|---|---|---|
| Image for Visual Verification | `0xBC` | Max 12704 bytes (recommended) |
| Error Detection Code | `0xFE` | |

**Table 14. Printed Information (ContainerID `0x3001`)**

| Data Element | Tag | Notes |
|---|---|---|
| Name | `0x01` | |
| Employee Affiliation | `0x02` | |
| Expiration date | `0x04` | YYYYMMMDD |
| Agency Card Serial Number | `0x05` | Fixed Text |
| Issuer Identification | `0x06` | |
| Organization Affiliation (Line 1) (Optional) | `0x07` | |
| Organization Affiliation (Line 2) (Optional) | `0x08` | |
| Error Detection Code | `0xFE` | |

**Table 15. X.509 Certificate for Digital Signature (ContainerID `0x0100`)**

| Data Element | Tag | Notes |
|---|---|---|
| Certificate | `0x70` | |
| CertInfo | `0x71` | |
| MSCUID (Optional) | `0x72` | |
| Error Detection Code | `0xFE` | |

**Table 16. X.509 Certificate for Key Management (ContainerID `0x0102`)**

| Data Element | Tag | Notes |
|---|---|---|
| Certificate | `0x70` | |
| CertInfo | `0x71` | |
| MSCUID (Optional) | `0x72` | |
| Error Detection Code | `0xFE` | |

**Table 17. X.509 Certificate for Card Authentication (ContainerID `0x0500`)**

| Data Element | Tag | Notes |
|---|---|---|
| Certificate | `0x70` | |
| CertInfo | `0x71` | |
| MSCUID (Optional) | `0x72` | |
| Error Detection Code | `0xFE` | |

**Table 18. Discovery Object (ContainerID `0x6050`)**

| Data Element | Tag | Notes |
|---|---|---|
| PIV Card Application AID | `0x4F` | |
| PIN Usage Policy | `0x5F2F` | |
| Biometric Information Template (Conditional) | `0x7F61` | Present if OCC satisfies PIV ACRs |
| Uniform Resource Locator (Conditional) | `0x5F50` | Mandatory if PIV Card supports SM |

**Table 19. Key History Object (ContainerID `0x6060`)**

| Data Element | Tag | Notes |
|---|---|---|
| keysWithOnCardCerts | `0xC1` | Unsigned binary integer |
| keysWithOffCardCerts | `0xC2` | Unsigned binary integer |
| offCardCertURL (Conditional) | `0xF3` | Present if keysWithOffCardCerts > 0 |

**Tables 20-39. Retired X.509 Certificates for Key Management 1-20**

Each retired certificate container (ContainerIDs `0x1001` through `0x1014`) has the same structure:

| Data Element | Tag | Notes |
|---|---|---|
| Certificate | `0x70` | |
| CertInfo | `0x71` | |
| MSCUID (Optional) | `0x72` | |
| Error Detection Code | `0xFE` | |

**Table 40. Cardholder Iris Images (ContainerID `0x1015`)**

| Data Element | Tag | Notes |
|---|---|---|
| Images for Iris | `0xBC` | Max 7100 bytes (recommended) |
| Error Detection Code | `0xFE` | |

**CertInfo Encoding:**

The CertInfo byte in the certificate data objects shall be encoded as follows:

| Bit | Meaning |
|---|---|
| b8-b3 | RFU (set to 0) |
| b2 | CompressionTypeMsb: 0 = uncompressed, 1 = GZIP compression |
| b1 | IsX509 (set to 0 for PIV) |

- Uncompressed certificate: CertInfo = `0x00`
- GZIP compressed certificate: CertInfo = `0x01`

## Appendix B -- PIV Authentication Mechanisms

To provide guidelines on the usage and behavior supported by the PIV Card, PIV authentication mechanisms and application scenarios are described in this section. FIPS 201 describes PIV authentication as "the process of establishing confidence in the identity of the cardholder presenting a PIV Card." The fundamental goal of using the PIV Card is to authenticate the identity of the cardholder to a system or person that is controlling access to a protected resource or facility.

This end goal may be reached by various combinations of one or more of the validation steps described below:

**Card Validation (CardV)** -- The process of verifying that a PIV Card is authentic (i.e., not a counterfeit card). Card validation mechanisms include:

- Visual inspection of the tamper-proofing and tamper-resistant features of the PIV Card as per Section 4.1.2 of FIPS 201
- Use of cryptographic challenge-response schemes with symmetric keys
- Use of asymmetric authentication schemes to validate private keys embedded within the PIV Card

**Credential Validation (CredV)** -- The process of verifying the various types of credentials (such as visual credentials, CHUID, biometrics, and certificates) held by the PIV Card. Credential validation mechanisms include:

- Visual inspection of PIV Card visual elements (such as the photo, the printed name, and rank, if present)
- Verification of certificates on the PIV Card
- Verification of signatures on the PIV biometrics and the CHUID
- Checking the expiration date
- Checking the revocation status of the credentials on the PIV Card

**Cardholder Validation (HolderV)** -- The process of establishing that the PIV Card is in the possession of the individual to whom the card has been issued. Mechanisms include:

- Presentation of a PIV Card by the cardholder
- Matching the visual characteristics of the cardholder with the photo on the PIV Card
- Matching the PIN provided with the PIN on the PIV Card
- Matching the live fingerprint samples provided by the cardholder with the biometric information embedded within the PIV Card

### B.1 Authentication Mechanism Diagrams

This section describes the activities and interactions involved in interoperable usage and authentication of the PIV Card. The authentication mechanisms represent how a relying party will authenticate the cardholder (regardless of which agency issued the card) in order to provide access to its systems or facilities.

Each of the PIV authentication mechanisms described in this section can be broken into a sequence of one or more validation steps where Card, Credential, and Cardholder validation is performed. The validation steps are marked as CardV, CredV, and HolderV to signify Card, Credential, and Cardholder validation respectively.

#### B.1.1 Authentication Using PIV Biometrics (BIO)

The general authentication mechanism using the PIV biometrics involves:

1. Present card and submit PIN (HolderV)
2. Read biometric data from card
3. Verify CHUID signature (CredV)
4. Verify biometric signature (CredV)
5. Match CHUID FASC-N with PIV Bio FASC-N (CredV)
6. Match cardholder biometric with PIV biometric (HolderV)

The assurance of authentication using the PIV biometric can be further increased if the live biometric sample is collected in an attended environment, with a human overseeing the process. This is the attended biometric authentication mechanism (BIO-A).

#### B.1.2 Authentication Using PIV Authentication Key

The authentication mechanism using the PIV Authentication key involves:

1. Present card and submit PIN or OCC (HolderV)
2. Retrieve and validate X.509 Certificate for PIV Authentication (CredV)
3. Perform challenge-response with the PIV Authentication key (CardV)
4. Verify signature on response using the public key from the certificate

#### B.1.3 Authentication Using Card Authentication Key

Authentication mechanisms using the Card Authentication key:

**Asymmetric Card Authentication Key:**
1. Read X.509 Certificate for Card Authentication
2. Validate certificate (CredV)
3. Perform challenge-response with the asymmetric Card Authentication key (CardV)
4. Verify signature on response

**Symmetric Card Authentication Key:**
1. Read CHUID and extract unique identifier
2. Perform challenge-response with the symmetric Card Authentication key (CardV)

#### B.1.4 Authentication Using OCC (OCC-AUTH)

The OCC-AUTH authentication mechanism is implemented by performing on-card biometric comparison (OCC) over secure messaging. The PIV Application authenticates the PIV Card as part of the process of establishing secure messaging. When the live-scan biometric is supplied to the card for OCC over secure messaging, both the request and the response are protected using message authentication codes (MAC), allowing the PIV Application on the local system to verify that the response has not been altered and that it was created by the PIV Card that was authenticated during the establishment of secure messaging.

The OCC-AUTH authentication mechanism is performed by establishing secure messaging as described in Section 4 of Part 2 and then performing the VERIFY command.

#### B.1.5 Authentication Using PIV Visual Credentials

This is the authentication mechanism where a human guard authenticates the cardholder using the visual credentials held by the PIV Card:

1. Counterfeit, tamper, and forgery check (CardV)
2. Match visual characteristics of cardholder with photo and printed info (HolderV)

#### B.1.6 Authentication Using PIV CHUID

The PIV CHUID may be used for authentication in several variations:

1. Present card (HolderV)
2. Select PIV Card Application
3. Read CHUID
4. Validate expiration date (CredV)
5. Verify CHUID signature (CredV)
6. Extract cardholder identifier

### B.2 Summary Table

**Table 41. Summary of PIV Authentication Mechanisms**

| PIV Authentication Mechanism | Card Validation Steps (CardV) | Credential Validation Steps (CredV) | Cardholder Validation Steps (HolderV) |
|---|---|---|---|
| PIV Biometric (BIO) | -- | CHUID signature check; PIV Bio signature check; Match CHUID FASC-N with PIV Bio FASC-N | Match PIN; Match cardholder bio with PIV bio |
| PIV Biometric Attended (BIO-A) | -- | CHUID signature check; PIV Bio signature check; Match CHUID FASC-N with PIV Bio FASC-N | Match PIN; Match cardholder bio to PIV bio in view of attendant |
| PIV Authentication Key | Challenge-response with PIV asymmetric key, validate signature | Certificate validation of PIV certificate | Match PIN or OCC data |
| Asymmetric Card Authentication Key | Challenge-response with PIV asymmetric Card Authentication key, validate signature | Certificate validation of PIV certificate | -- |
| Symmetric Card Authentication Key | Challenge-response with PIV symmetric key | -- | -- |
| On-card Biometric Comparison (OCC-AUTH) | Establish Secure Messaging | Certificate validation of PIV certificate | Match OCC data |
| PIV Visual | Counterfeit, tamper, and forgery check | -- | Match card visual characteristics with cardholder |
| PIV CHUID | -- | CHUID signature check | -- |

## Appendix C -- PIV Algorithm Identifier Discovery

Relying parties interact with many PIV Cards with the same native key type implemented by different key sizes and algorithms. For example, a relying party performing the authentication mechanism described in Appendix B.1.2 (Authentication using the PIV Authentication key) can expect to perform a challenge and response cryptographic authentication with 1) a 1024-bit RSA key, 2) a 2048-bit RSA key, or 3) an ECDSA (Curve P-256) key.

This appendix describes recommended procedures for key size and algorithm discovery (PIV algorithm ID discovery) to facilitate cryptographic authentication initiated by the relying party.

### C.1 PIV Algorithm Identifier Discovery for Asymmetric Cryptographic Authentication

An asymmetric cryptographic authentication involves issuing a challenge (request to sign a nonce) to the PIV Card. The relying party issuing the command provides the nonce to be signed, the key reference, and the PIV algorithm identifier as parameters of the command. The PIV algorithm identifier can be derived from the previous steps of the authentication mechanism.

The relying party, prior to issuing the challenge command, retrieved and parsed the X.509 certificate from the card in order to 1) validate the certificate and 2) extract the public key for the pending verification of the signed nonce once returned from the card. It is during the parsing of the X.509 certificate that the PIV algorithm identifier can be identified in two steps:

**Step 1: Algorithm Type Discovery:**
The X.509 certificate stores the public key in the subjectPublicKeyInfo field. The subjectPublicKeyInfo data structure has an algorithm field, which includes an OID that identifies the public key's algorithm (RSA or ECC) as listed in Table 3-4 of SP 800-78.

**Step 2: Key Size Discovery:**
- If the algorithm type is ECC then the key size is determined by the elliptic curve on which the key has been generated, which is P-256 for all elliptic curve PIV Authentication keys and Card Authentication keys.
- If the algorithm type is RSA then the key size is determined by the public key's modulus. The public key appears in the subjectPublicKey field of subjectPublicKeyInfo and is encoded as a sequence that includes both the key's modulus and public exponent.

As a final step, the discovered X.509 algorithm OID and key size are mapped to the PIV algorithm identifiers as defined in Table 6-2 of SP 800-78. The relying party then proceeds to issue the GENERAL AUTHENTICATE command to the card.

### C.2 PIV Algorithm Identifier Discovery for Symmetric Cryptographic Authentication

In the absence of an X.509 certificate, as is the case with symmetric cryptography, the PIV algorithm identifier discovery mechanism has to rely on a lookup table residing at the local system. The table maps a unique card identifier and key reference (inputs) to an associated PIV algorithm identifier (output). The unique identifier supplied by the card may be the Agency Code || System Code || Credential Number of the FASC-N or the Card UUID.

The symmetric Card Authentication key is optional to implement and a relying party has no prior knowledge of the key's existence. The following routine discovers the Card Authentication key's native implementation:

- Read the CHUID and extract the Agency Code || System Code || Credential Number or the Card UUID from the CHUID's FASC-N.
- Retrieve the PIV algorithm identifier from the local lookup table. If no algorithm identifier is returned, authentication cannot be performed using the optional symmetric Card Authentication key either because the PIV Card does not implement the key or the local system cannot authenticate the response from the card.

### C.3 PIV Algorithm Identifier Discovery for Secure Messaging

The Application Property Template, which is included in the response to the SELECT command, optionally includes a tag `0xAC`, which indicates what cryptographic algorithms the PIV Card Application supports. The presence of algorithm identifier `27` or `2B` indicates that the corresponding cipher suite is supported by the PIV Card Application for secure messaging and that the PIV Card Application possesses a PIV Secure Messaging key of the appropriate size for the specified cipher suite.

## Appendix D -- Terms, Acronyms, and Notation

### D.1 Terms

| Term | Definition |
|---|---|
| Algorithm Identifier | A one-byte identifier that specifies a cryptographic algorithm and key size. For symmetric operations, also specifies a mode of operation (i.e., ECB). |
| Application Identifier | A globally unique identifier of a card application as defined in ISO/IEC 7816-4. |
| Application Session | The period of time within a card session between when a card application is selected and a different card application is selected or the card session ends. |
| Authenticable Entity | An entity that can successfully participate in an authentication protocol with a card application. |
| BER-TLV Data Object | A data object coded according to ISO/IEC 8825-2. |
| Card | An integrated circuit card. |
| Card Application | A set of data objects and card commands that can be selected using an application identifier. |
| Client Application | A program running on a computer in communication with a card interface device. |
| Card Verifiable Certificate | A certificate stored on the card that includes a public key, the signature of a certification authority, and further information needed to verify the certificate. |
| Data Object | An item of information seen at the card command interface for which is specified a name, a description of logical content, a format, and a coding. |
| Key Reference | A one-byte identifier that specifies a cryptographic key according to its PIV Key Type. |
| MSCUID | An optional legacy identifier included for compatibility with Common Access Card and Government Smart Card Interoperability Specifications. |
| Object Identifier | A globally unique identifier of a data object as defined in ISO/IEC 8824-2. |
| Pairing Code | A 6 to 8 digit code used to establish a relationship between the PIV Card and a device for the purpose of creating the virtual contact interface after secure messaging has been established. |
| PIV Key Type | The type of a key: 1) PIV Authentication key, 2) Card Authentication key, 3) digital signature key, 4) key management key, 5) retired key management key, 6) PIV Secure Messaging key, and 7) PIV Card Application Administration key. |
| Relying Party | An entity that relies upon the subscriber's credentials, typically to process a transaction or grant access to information or a system. |
| Status Word | Two bytes returned by an integrated circuit card after processing any command that signify the success of or errors encountered during said processing. |

### D.2 Acronyms

| Acronym | Expansion |
|---|---|
| ACR | Access Control Rule |
| AID | Application Identifier |
| APDU | Application Protocol Data Unit |
| API | Application Programming Interface |
| ASCII | American Standard Code for Information Interchange |
| ASN.1 | Abstract Syntax Notation One |
| BER | Basic Encoding Rules |
| CAK | Card Authentication Key |
| CBEFF | Common Biometric Exchange Formats Framework |
| CCC | Card Capability Container |
| CHUID | Card Holder Unique Identifier |
| CMS | Cryptographic Message Syntax |
| DER | Distinguished Encoding Rules |
| DG | Data Group |
| DTR | Derived Test Requirement |
| ECB | Electronic Code Book |
| ECC | Elliptic Curve Cryptography |
| ECDH | Elliptic Curve Diffie-Hellman |
| ECDSA | Elliptic Curve Digital Signature Algorithm |
| FASC-N | Federal Agency Smart Credential Number |
| FIPS | Federal Information Processing Standards |
| FISMA | Federal Information Security Management Act |
| GSC-IAB | Government Smart Card Interagency Advisory Board |
| GSC-IS | Government Smart Card Interoperability Specification |
| GUID | Global Unique Identification number |
| HSPD | Homeland Security Presidential Directive |
| HTTP | Hypertext Transfer Protocol |
| ICC | Integrated Circuit Card |
| IEC | International Electrotechnical Commission |
| INCITS | InterNational Committee for Information Technology Standards |
| ISO | International Organization for Standardization |
| ITL | Information Technology Laboratory |
| LSB | Least Significant Bit |
| MAC | Message Authentication Code |
| MRTD | Machine Readable Travel Document |
| MSB | Most Significant Bit |
| NIST | National Institute of Standards and Technology |
| NPIVP | NIST Personal Identity Verification Program |
| OCC | On-Card biometric Comparison |
| OID | Object Identifier |
| OMB | Office of Management and Budget |
| PACS | Physical Access Control System |
| PI | Person Identifier (a field in the FASC-N) |
| PIN | Personal Identification Number |
| PIV | Personal Identity Verification |
| PIX | Proprietary Identifier Extension |
| PKCS | Public-Key Cryptography Standards |
| PKI | Public Key Infrastructure |
| PUK | PIN Unblocking Key |
| RFU | Reserved for Future Use |
| RID | Registered application provider IDentifier |
| RSA | Rivest, Shamir, Adleman |
| SCEPACS | Smart Card Enabled Physical Access Control System |
| SHA | Secure Hash Algorithm |
| SM | Secure Messaging |
| SP | Special Publication |
| SW1 | First byte of a two-byte status word |
| SW2 | Second byte of a two-byte status word |
| TIG | Technical Implementation Guidance |
| TLV | Tag-Length-Value |
| URI | Uniform Resource Identifier |
| URL | Uniform Resource Locator |
| UUID | Universally Unique Identifier |
| VCI | Virtual Contact Interface |

### D.3 Notation

The sixteen hexadecimal digits shall be denoted using the alphanumeric characters 0, 1, 2, ..., 9, A, B, C, D, E, and F. A byte consists of two hexadecimal digits, for example, `2D`. The two hexadecimal digits are represented in quotations `2D` or as `0x2D`. A sequence of bytes may be enclosed in single quotation marks, for example `A0 00 00 01 16`, rather than given as a sequence of individual bytes.

A byte can also be represented by bits b8 to b1, where b8 is the most significant bit (MSB) and b1 is the least significant bit (LSB) of the byte. In textual or graphic representations, the leftmost bit is the MSB. Thus, for example, the most significant bit, b8, of `80` is 1 and the least significant bit, b1, is 0.

All bytes specified as RFU shall be set to `00` and all bits specified as RFU shall be set to 0.

All lengths shall be measured in number of bytes unless otherwise noted.

The expression `X` & `Y` is a bitwise AND operation between bytes X and Y.

The symbol `||` means concatenation of byte strings. For example, if X is `00 01 02` and Y is `03 04 05`, then X || Y is `00 01 02 03 04 05`.

Data objects in templates are described as being mandatory (M), optional (O), or conditional (C). "Mandatory" means the data object shall appear in the template. "Optional" means the data object may appear in the template. In the case of "Conditional" data objects, the conditions under which they are required are provided.

BER-TLV data object tags are represented as byte sequences as described above. Thus, for example, `0x4F` is the interindustry data object tag for an application identifier and `0x7F61` is the interindustry data object tag for the Biometric Information Template.

## Appendix E -- References

| Reference | Citation |
|---|---|
| [FIPS180] | Federal Information Processing Standard 180-4, Secure Hash Standard (SHS), March 2012. |
| [FIPS201] | Federal Information Processing Standard 201-2, Personal Identity Verification (PIV) of Federal Employees and Contractors. |
| [GSC-IS] | Government Smart Card Interoperability Specification, Version 2.1, NIST Interagency Report 6887 -- 2003 Edition, July 16, 2003. |
| [IR7676] | NIST Interagency Report 7676, Maintaining and Using Key History on Personal Identity Verification (PIV) Cards, June 2010. |
| [ISO7816] | ISO/IEC 7816 (Parts 4, 5, 6, 8, and 9), Information technology -- Identification cards -- Integrated circuit(s) cards with contacts. |
| [ISO8824] | ISO/IEC 8824-2:2002, Information technology -- Abstract Syntax Notation One (ASN.1): Information object specification. |
| [ISO8825] | ISO/IEC 8825-1:2002, Information technology -- ASN.1 encoding rules: Specification of Basic Encoding Rules (BER), Canonical Encoding Rules (CER) and Distinguished Encoding Rules (DER). |
| [MRTD] | PKI for Machine Readable Travel Documents Offering ICC Read-Only Access Version 1.1, October 01, 2004. International Civil Aviation Organization. |
| [RFC2585] | IETF RFC 2585, "Internet X.509 Public Key Infrastructure Operational Protocols: FTP and HTTP," May 1999. |
| [RFC2616] | IETF RFC 2616, "Hypertext Transfer Protocol -- HTTP/1.1," June 1999. |
| [RFC4122] | IETF RFC 4122, "A Universally Unique IDentifier (UUID) URN Namespace," July 2005. |
| [RFC4530] | IETF RFC 4530, "Lightweight Directory Access Protocol (LDAP) entryUUID Operational Attribute," June 2006. |
| [RFC5280] | IETF RFC 5280, "Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile," May 2008. |
| [RFC5652] | IETF RFC 5652, Cryptographic Message Syntax (CMS), September 2009. |
| [SP800-76] | Draft NIST Special Publication 800-76-2, Biometric Data Specification for Personal Identity Verification, April 2011. |
| [SP800-78] | Draft NIST Special Publication 800-78-4, Cryptographic Algorithms and Key Sizes for Personal Identity Verification. |
| [SP800-87] | NIST Special Publication 800-87 Revision 1, Codes for Identification of Federal and Federally-Assisted Organizations, April 2008. |
| [TIG SCEPACS] | PACS v2.2, Technical Implementation Guidance: Smart Card Enabled Physical Access Control Systems, Version 2.2, July 30, 2004. |
