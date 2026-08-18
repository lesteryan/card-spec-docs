---
title: "GlobalPlatform Composition Model v1.1"
version: "1.1"
publisher: "GlobalPlatform"
topic: "Multi-stakeholder SE composition: actors, roles, trust model, content management delegation"
---

# GlobalPlatform Composition Model v1.1

## 1 Introduction

The objective of this document is to define a composition model for the evaluation of composite products. A composite product is a Secure Element that consists of an open platform and one or more applications. The model relies on the recognition of existing certificates and on significant reuse of existing certificates and evaluation activity results. This model is called the GlobalPlatform Composition Model.

The GlobalPlatform Composition Model currently addresses any open platform that includes GlobalPlatform on top of a hardware layer and is able to execute Java Card applications. It is applicable to any type of Secure Element (SE). This version of the document defines the GlobalPlatform Composition Model and its application to the Common Criteria and EMVCo evaluation schemes. Both of these schemes allow certifications of open platforms. Future versions of the model may address additional schemes. Closed platforms are outside of the scope of this document.

In order to provide a consistent model applicable to multiple security evaluation schemes, the GlobalPlatform Composition Model identifies common security evaluation activities, defines them in scheme-neutral language, and identifies elements of these activities for reuse during the evaluation of composite products.

The intended result is a model that paves the way for standardization of the reuse of elements of previous certifications, thus enabling application deployment on platforms while maintaining the security level required by the application issuers.

Addressing the intellectual property exchange issues pertaining to platform developers, application developers, or laboratories is outside the scope of this document. The contractual aspects of application deployments on platforms and the role of Trusted Service Managers (TSMs) are also not within the scope of this document.

### 1.1 Audience

This document is intended primarily for application issuers and product issuers.

### 1.2 References

Documents denoted with a "[P]" following the specification names are typically freely accessible to the public. Documents denoted with an "[R]" may be under restricted distribution by the publishing entity, typically available to members of the publishing entity or by paying a fee.

| Ref | Standard / Specification | Description |
|-----|--------------------------|-------------|
| [JCS OCPP] | Java Card System Open Configuration Protection Profile [P] | Java Card System - Open Configuration Protection Profile, Version 2.6, 19 April 2010, Certificate: ANSSI-CC-PP-2010/03. Java Card Protection Profile for Java Card Classic platforms in an open configuration. |
| [JC OCV] | Java Card Off-Card Byte Code Verifier [P] | Java Card 2.2 Off-Card Verifier, White Paper, Sun Microsystems, v1.0, June 2002 |
| [USIM PP] | USIM Protection Profile [P] | AFOM (U)SIM Java Card Platform Protection Profile - PU-2009-RT-79, Version 2.0.2. Basic Configuration (ANSSI-CC-PP-2010/04); SCWS Configuration (ANSSI-CC-PP-2010/05) |
| [Sec IC PP] | Security IC Platform Protection Profile [P] | Security IC Platform Protection Profile, Version 1.0, 15 June 2007, BSI-PP-0035 |
| [GSMA Cert Rqmts] | GSMA PBM UICC Certification Requirements [R] | GSMA Pay-Buy-Mobile UICC Certification Requirements, Issue 2.0, January 2010 |
| [GSMA PBM Opp] | GSMA PBM Business Opportunity Analysis [R] | GSMA Pay-Buy-Mobile Business Opportunity Analysis Public White Paper, Version 1.0, November 2007 |
| [JIL] | JIL Application of Attack Potential to Smartcards [P] | Common Criteria Supporting Document: Application of Attack Potential to Smartcards, Version 2.7, Revision 1, March 2009 (CCDB-2009-03-001) |
| [GP Sec Rqmts] | GlobalPlatform Security Requirements [R] | GlobalPlatform Card Security Requirements Specification, Version 1.0, May 2003 |
| [GP Sec Target] | GlobalPlatform Smart Card Security Target Guidelines [R] | GlobalPlatform Smart Card Security Target Guidelines, v1.0, October 2005 |
| [EMV Sec Gd] | EMVCo Security Evaluation Process [P] | EMV Security Guidelines (EMVCo Security Evaluation Process) v4.0, December 2010 |
| [EMV Bulletins] | EMVCo Product Evaluation and Renewal Bulletins [P] | Bulletin no.6 (ICCN and PCN Product Renewal Policy Update, Nov 2011); Bulletin no.5 (Platform Evaluation & Process update, Jan 2011); Bulletin no.3 (Evaluation review fees, Aug 2010); Bulletin no.2 (Product renewal and reuse of evaluation evidence, Aug 2010) |
| [EMV CPA Impl] | EMVCo CPA Secure Implementation Guidelines [R] | EMVCo CPA Secure Implementation Guidelines, Version 1, January 2007 |
| [EMV JC GP] | EMVCo Java Card & GlobalPlatform Guidelines [R] | EMVCo Security Guidelines for Java Card & Global Platform Implementations including Mobile Payments, Version 1, November 2010 |
| [EMV CPA] | EMV CPA Specification [P] | EMV Integrated Circuit Card Specifications for Payment Systems, Common Payment Application Specification, Version 1.0, December 2005 |
| [EMV Bk 3] | EMV ICC Specifications for Payment Systems: Book 3 [P] | EMV Integrated Circuit Card Specifications for Payment Systems, Book 3 - Application Specification, Version 4.2, June 2008 |
| [ISO 15408] | Common Criteria for Information Technology Security Evaluation [P] | Common Criteria for Information Technology Security Evaluation, Version 3.1, Revision 3, July 2009 (CCMB-2009-07-001, 002, and 003). Re-published as ISO 15408. Common Methodology (CCMB-2009-07-004). |
| [CC CEval] | Common Criteria Composite Evaluation [P] | Common Criteria Supporting Document: Composite Product Evaluation for Smart Cards and Similar Devices, Version 1.0, Revision 1, September 2007 (CCDB-2007-09-001) |
| [CC Reuse] | Common Criteria Statement on Reuse of Evaluation Results and Evidence [P] | Common Criteria Supporting Document: Information Statement on Reuse of Evaluation Results and Evidence, 26 October 2002 (2002-08-009-002) |
| [CC ETR] | Common Criteria ETR for Composition [P] | Common Criteria Supporting Document: ETR template for composite evaluation of Smart Cards and similar devices, Version 1.0, Revision 1, September 2007 (CCDB-2007-09-002) |

### 1.3 Terminology and Definitions

| Term | Definition |
|------|------------|
| Application | A Java Card application intended to be executed on top of a platform. |
| Application Developer | An entity responsible for development of an application. This entity may also be the application issuer. |
| Application Issuer | An entity responsible for the security of an application. |
| Basic Application | A Java Card application: (1) that does not have a negative impact on the certification status of the product, (2) that should have been verified to meet a set of basic security rules, and (3) that therefore may reside on a card along with one or more Sensitive Applications. |
| Basic Application Verifier | An entity verifying that a Basic Application complies with the set of rules defined for use by Basic Applications in the platform security guidance documentation. |
| Certification | Validation of the results of an evaluation. |
| Certificate | Formal acknowledgement by an evaluation scheme that a component or product has demonstrated sufficient assurance of security; the outcome of a successful evaluation. |
| Certified Platform | A platform that has achieved a security certification (that is, that has been issued a security certificate) by an evaluation scheme. |
| Common Criteria | The Common Criteria for Information Technology Security Evaluation and the companion Common Methodology for Information Technology Security Evaluation are the technical basis for the Common Criteria Recognition Agreement (CCRA). Products can be evaluated by competent and independent licensed laboratories. Supporting documents define how criteria and evaluation methods are applied. Certification of security properties can be issued by Certificate Authorizing Schemes. All signatories of the CCRA recognize these certificates. |
| Common Criteria (CC) Certification | IT security certification as described in Common Criteria for Information Technology Security Evaluation, also known as ISO 15408 [ISO 15408]. |
| Composite Certificate | A certificate that covers a combination of elements within a product. Based on Composite Product Certificate from [CC CEval], extended to cover certificates from other evaluation schemes. |
| Composite Product | A Secure Element that consists of an open platform and one or more applications. |
| Composition | See GlobalPlatform Composition. |
| Composition Model | See GlobalPlatform Composition Model. |
| EMVCo | The entity that manages, maintains, and enhances the EMV Integrated Circuit Card Specifications for chip-based payment cards and acceptance devices, extending to new payment devices (contactless and mobile payment). Currently owned by American Express, JCB, MasterCard, and Visa. |
| EMVCo Certification | EMVCo Security Evaluation Process that is common to MasterCard, Visa, JCB, and American Express. |
| ETR for Composition | An Evaluation Technical Report (ETR) to be exchanged between laboratories, summarizing evaluation results and providing recommendations for possible future compositions (see [CC ETR]). |
| ETR for Portability | Application evaluation report produced by a laboratory for use in further evaluations of the same application, with a specific focus on the interfaces and dependencies between the application and the platform. This is a new document not currently produced by a laboratory. |
| European Payments Council | The decision making and coordination body of the European banking industry in relation to payments. |
| Evaluation | The process of verifying that an IT product satisfies a given set of requirements based on a well-established methodology. |
| Evaluation Scheme | An organization or network of organizations that evaluates the security of IT components or products and issues certificates. For this version: EMVCo or Common Criteria. |
| Product | A composite product for which certification has been obtained using the GlobalPlatform Composition Model. |
| Product Certification Body | An entity responsible for performing GlobalPlatform Composite Product certification (e.g. EMVCo and CC certification bodies). |
| Product Evaluator | An entity performing the GlobalPlatform Composite Product security evaluation (e.g. an EMVCo or CC laboratory). |
| Product Integrator | An entity combining all elements of a product. |
| Product Issuer | An entity issuing a GlobalPlatform Composite Product and responsible for the security of the product during the entire product lifecycle. |
| GlobalPlatform Composition | A process to combine applications and certified platforms which results in a composite product. |
| GlobalPlatform Composition Model | A model for the evaluation of GlobalPlatform composite products. |
| Hostile Application | A well-formed application that can be used to attack other applications or the platform. |
| Independent Certificate | A certificate for the combination of exactly one application on one platform. The certificate's validity does not depend on other possible Basic and/or Sensitive Applications on the same platform. A multi-application product has one certificate for the platform and one independent certificate for each Sensitive Application installed. |
| Java Card | A technology that allows Java-based applications (applets) to be run securely on smart cards and similar small memory footprint devices. |
| Multi-Application Product | A product consisting of a platform and one or more Basic and/or Sensitive Applications. |
| Open Platform | A platform that allows the addition, deletion, or modification of applications after being issued to the end-user. |
| Open Product | A product that allows the addition, deletion, or modification of applications after being issued to the end-user. |
| Original Platform | A platform on which an application has been certified. Used in the context of describing the portability of an application from this original platform to a target platform. |
| Over-The-Air | Technology used to communicate with, download applications to, and manage a SIM card without being connected physically to the card. |
| Platform Certification Body | The entity responsible for issuing the security certificate for a platform, based upon the results of its security evaluation. |
| Platform Developer | The entity responsible for the development of a platform. This entity may also sponsor the platform evaluation. |
| Platform Evaluator | The entity performing the security evaluation of a platform (e.g. an EMVCo or CC laboratory). |
| Platform Issuer | The entity responsible for producing a certified platform and for maintaining the security certification to support future GlobalPlatform Composite Product evaluations. |
| Platform Security Guidance | A set of rules and recommendations for the secure usage of the platform by an application. In Common Criteria, identified as Operational User Guidance (AGD_OPE) in [ISO 15408]. |
| Portability | The ability of an application to run on multiple platforms. |
| Post-Issuance | The lifecycle phase of a product that has been issued to an end-user. |
| SAS Certification | The certification program defined by GSM World whereby suppliers subject their production sites and processes to a comprehensive security audit. |
| Scheme | See Evaluation Scheme. |
| Secure Element | A tamper-resistant smart card chip capable of embedding smart card-grade applications (e.g. payment, transport) with the required level of security features. In the NFC architecture, the SE embeds contactless and NFC-related applications and connects to the NFC chip. May be integrated in SIM cards, embedded in mobile phone, or SD card. |
| Security Certification | Certification based on security rules and recommendations defined by the CC and EMVCo schemes. |
| Security Guidance | See Platform Security Guidance. |
| Sensitive Application | A Java Card application that requires formal security certification by an evaluation scheme such as Common Criteria or EMVCo. |
| SIMalliance | A non-profit industry association made up of SIM card manufacturers, supporting the creation, deployment, and management of secure mobile services. |
| Target Platform | A platform receiving a new application as part of a GlobalPlatform Composition. |
| Well-formed Application | An application whose byte code complies with the Java Card byte code verification rules (as described in [JC OCV]). |

### 1.4 Abbreviations and Notations

| Abbreviation | Meaning |
|--------------|---------|
| AFOM | Association Francaises des Operateurs Mobiles |
| ADV | Development (Common Criteria) |
| AGD | Guidance Documents (Common Criteria) |
| ALC | Life-Cycle Support (Common Criteria) |
| API | Application Programming Interface |
| ASE | Security Target Evaluation (Common Criteria) |
| ATE | Tests (Common Criteria) |
| AVA | Vulnerability Assessment (Common Criteria) |
| CC | Common Criteria |
| CCRA | Common Criteria Recognition Arrangement |
| CEM | Common Evaluation Methodology (Common Criteria) |
| CPA | Common Payment Application (EMVCo) |
| EAL | Evaluation Assurance Level (Common Criteria) |
| EPC | European Payments Council |
| ETR | Evaluation Technical Report |
| ETSI | European Telecommunications Standards Institute |
| GSM | Global System for Mobile Communications |
| GSMA | GSM Association |
| IC | Integrated Circuit |
| ISCI | International Security Certification Initiative (Common Criteria) |
| IT | Information Technology |
| JHAS | JIL Hardware-related Attacks Subgroup |
| JIL | Joint Interpretation Library (of the JIWG in the European CC Scheme) |
| JIWG | Joint Interpretation Working Group |
| MNO | Mobile Network Operator (also referred to as Carrier) |
| NFC | Near Field Communication |
| OS | Operating System |
| OTA | Over-The-Air |
| RTE | Run Time Environment |
| SAS | Security Accreditation Scheme |
| SE | Secure Element |
| SIM | Subscriber Identity Module |
| TOE | Target of Evaluation |
| TSM | Trusted Service Manager |
| UICC | Universal Integrated Circuit Card |
| USIM | Universal Subscriber Identity Module |

### 1.5 Revision History

| Date | Version | Description |
|------|---------|-------------|
| January 2011 | 1.0 | Initial Release |
| June 2012 | 1.1 | Redefined Basic Application and Sensitive Application. General clarifications. Added discussion of anticipated cost savings. |

## 2 Use Case and Requirements

The initial use case for the GlobalPlatform Composition Model is the deployment of applications to the UICC. The GlobalPlatform Composition Model is defined in scheme- and market-neutral terms. The emerging Mobile Payments market (discussed in [GSMA PBM Opp]) provides the fundamental business requirements for this initial work. Future revisions of this model may address requirements derived from additional markets.

Open platform products enable the widespread deployment of secure services on mobile devices. The deployment of these secure services requires security certification for the Sensitive Applications providing these services, such as payment, digital signature, health informatics, and e-ID. Basic Applications are applications without security certification requirements, such as transit or loyalty applications, that will be loaded to these platforms as well.

### 2.1 Use Case: UICC Composite Product

In the specific case of the UICC composite product (the UICC platform carrying Sensitive and Basic Applications), the issuers are mainly the Mobile Network Operators (MNOs) who supply their customers with cards. These cards provide the platform on which applications are deployed either by the Mobile Network Operators or by third parties. These applications can be loaded on to the platform at any time.

In this example:

1. A platform issuer obtains an EMVCo certificate for the original platform (P1). The platform has been evaluated as open.

2. A platform issuer obtains a CC certificate for the target platform (P2). The platform has been evaluated as open.

3. The original and target platforms are issued by an MNO as Secure Elements. The MNO is therefore the product issuer in this example. The MNO is responsible for the management of the platforms, including any MNO-specific certifications. The MNO can use one or more TSMs to manage the platforms (e.g. loading/deleting applications, key management, etc.).

4. The CPA application issuer obtains EMVCo certification of the CPA application on the original platform (P1) and the target platform (P2).

5. The signature application issuer obtains the CC evaluation of the signature application on the target platform (P2).

6. The CPA application is securely loaded by the MNO or the TSM on the deployed Secure Element that is either P1 or P2.

7. The signature application is securely loaded by the MNO or the TSM on the deployed Secure Element that is P2.

8. An application issuer obtains validation of the transportation application on both platforms.

9. Because P1 and P2 are both open platforms, the transportation application can be securely loaded by the MNO or the TSM on one or both platforms.

Essentially, the UICC provides secure access (i.e. authentication) to the mobile network and secure management of the applications it carries (i.e. dynamic loading and updates). The authentication functionality (e.g. data and algorithms) is typically evaluated by proprietary processes of the Mobile Network Operator, while secure management and execution of the applications, loading, and storage are covered by a security certification process.

### 2.2 Security Certification

The goal of security certification is to provide confidence to each actor that its assets are protected against a known set of threats.

Security certification provides confidence to the actors by employing:

- an independent and comparable assessment of the claimed security level, and
- a common set of requirements for the products' security functionalities. Examples include [JCS OCPP], [USIM PP], and the EMVCo security guidelines ([EMV Sec Gd], [EMV Bulletins], [EMV CPA Impl], and [EMV JC GP]).

### 2.3 Current Approach

The current evaluation approaches are generally focused on one or more applications within a single market sector. With large-scale cross-market application deployment planned for the coming years, the current certification processes must be optimized to reflect the business requirements of new use cases. Dealing with multiple applications from different market sectors requires a different approach to security certification. The certification process becomes more complex when the Secure Element (SE) and the applications are not owned by the same actors because of:

- different lifecycles (e.g. loading a new application to a platform that has already been issued), and
- different certification approaches (e.g. the application and the platform were evaluated under different schemes).

Therefore the GlobalPlatform Composition Model needs to address these requirements.

Today, application and platform issuers engage security certification laboratories in the context of a specific scheme to perform an evaluation, which is used to obtain a certificate from an evaluation scheme such as EMVCo or Common Criteria. The laboratories operate independently to perform their evaluations. The reuse of certification artefacts is far below levels that are needed for a standardized, cooperative, and scalable model. Consequently, the evaluation and certification tasks become time consuming and expensive. Although presently the total number of certifications performed in the industry remains at levels that would appear to justify the traditional model and its business dynamics, this situation is rapidly changing. Recent innovations in the industry, along with consumer demands for mobile services, are resulting in an unprecedented increase in certification requests. The current model is not scalable and cannot sustain the rapid growth of demand for security certification.

### 2.4 New Approach

The GlobalPlatform Composition Model identifies reusable units of work that security evaluation laboratories could reference or reuse. Enabling reusability is the only way to address the scalability problem (as described in section 3.1.2). Reusability enables more creativity in product offerings, more commercial activity, and thus more business for all of the industry participants. By improving reusability, laboratories will be able to scale and address the market demands. Laboratories will further augment their niche and will be able to absorb more targeted business in their focus area due to an expected increase in application certification requests.

All participants will benefit from the GlobalPlatform Composition Model. For example, SE vendors, application providers and developers, MNOs, laboratories, and most importantly, consumers will all take advantage of the GlobalPlatform Composition Model, while maintaining the security expected by all of these participants. This pattern has repeatedly proven to be the most efficient way to scale and produce more business for all actors. The GlobalPlatform Composition Model is a proposal to initiate sustainable and standardized reusability within the security evaluation and certification industry, enable scalability, and produce more business for all the ecosystem participants.

GlobalPlatform, because of its unique cross-industry membership and expertise applicable to this initiative, proposes this optimized evaluation process for a composite product.

## 3 GlobalPlatform Composition Model Definition

The GlobalPlatform Composition Model defines a unified framework for composition. This model is not intended to replace any existing evaluation schemes. Rather, the model exists in order to facilitate achieving multi-application product certification by reusing the results of previous certifications.

### 3.1 Key Concepts

The following terms are used in describing the GlobalPlatform Composition Model:

- **Basic Application** - A Java Card application: (1) that does not have a negative impact on the certification status of the product, (2) that should have been verified to meet a set of basic security rules, and (3) that therefore may reside on a card along with one or more Sensitive Applications.

- **Sensitive Application** - A Java Card application that requires formal security certification by an evaluation scheme such as Common Criteria or EMVCo.

- **Multi-Application Product** - A product consisting of a platform and one or more Basic and/or Sensitive Applications.

- **Independent Certificate** - A certificate for the combination of exactly one application on one platform. The independence refers to the fact that the certificate's validity does not depend on other possible Basic and/or Sensitive Applications that reside on the same platform. A multi-application product has one certificate for the platform and one independent certificate for each Sensitive Application installed.

#### 3.1.1 Evaluation Processes

In security evaluations for Sensitive Applications, we distinguish four major activities:

- **Product Design Analysis** - Analyze the product documentation and source code in order to determine that the security functionality is implemented correctly and cannot be corrupted or bypassed.

- **Functional Testing** - Verify that the product functionality operates as designed.

- **Penetration Testing** - Perform vulnerability assessment and verify resistance to attacks at the level claimed.

- **Process Verification** - Analyze the development and production environment and processes to verify that the construction of the product is secure.

The GlobalPlatform Composition Model is applied to the following two evaluation schemes:

- Common Criteria [ISO 15408]
- EMVCo ([EMV Sec Gd], [EMV Bulletins], [EMV CPA Impl], and [EMV JC GP])

#### 3.1.2 Multi-Application Products

The GlobalPlatform Composition Model addresses Multi-Application Products by recognizing independent certificates per application on one product.

These separate certificates must allow for further composition with additional application(s). The applications may be certified in any order. Each time an application is composed with a platform, we assume that non-certified (Basic) and certified (Sensitive) applications may already exist on the target platform. The target platform shall have its own certificate.

A Composite Certificate is one that covers a combination of elements within a product. In the following discussion, the notation "[A + B]" shall indicate a Composite Certificate of A and B.

When multiple applications share the same target platform, the objective is to have "independent" and separate Composite Certificates. That is, the Multi-Application Product will not have one certificate for the whole product [Platform + App_Loyal + App_eSign + App_CPA]. Instead, it needs the certificates listed below:

| Combination | Certificate issued by |
|-------------|----------------------|
| [Platform] | CC or EMVCo |
| [Platform + App_Loyal (Basic)] | (no certificate) |
| [Platform + App_eSign] | CC (The platform must be CC-certified.) |
| [Platform + App_CPA] | EMVCo (The platform may be certified by either CC or EMVCo.) |

No additional certificate is required for a Basic Application. Depending on the platform requirements, Basic Applications may have a validation process.

Each of the separate certificates must allow for adding other applications. Therefore, any application may be added without affecting the certification status of the GlobalPlatform Composite Product.

In this example, three certificates are sufficient to cover all possible combinations of these three applications. Without independent certificates, the same coverage would require up to eight certifications in the most exhaustive scenario:

- [Platform]
- [Platform + App_CPA]
- [Platform + App_eSign]
- [Platform + App_Loyal]
- [Platform + App_CPA + App_eSign]
- [Platform + App_CPA + App_Loyal]
- [Platform + App_eSign + App_Loyal]
- [Platform + App_CPA + App_eSign + App_Loyal]

#### 3.1.3 Roles

The following roles are considered in the composition evaluation activities:

- Platform Developer
- Platform Issuer
- Platform Evaluator
- Platform Certification Body
- Application Issuer
- Application Developer
- GlobalPlatform Composite Product Issuer
- GlobalPlatform Composite Product Integrator
- GlobalPlatform Composite Product Evaluator
- GlobalPlatform Composite Product Certification Body
- Basic Application Verifier

#### 3.1.4 Assumptions

The following assumptions apply to the GlobalPlatform Composition Model:

- All platforms discussed in this document are assumed to be open platforms.
- In this document, "certification" means "security certification".
- The GlobalPlatform Composition Model applies only to certified platforms. (See section 3.2.5.2 for details.)
- Every certified platform is based on a certified IC.
- Any native application (e.g. USIM, Smart Card Web Server, etc.) is considered to be part of the platform and is evaluated during the platform certification process.
- All application certifications are performed by composition.
- The assessment of which evaluation activities are necessary in the GlobalPlatform Composition Model is based on the assumption that the input certificates are valid. In the CC context, the platform certificate is in maintenance while in the EMVCo context, the approval has not expired.
- The process described in this document applies only when the source code of the application and platform is identical between two certifications. The process may be adapted if source code changes.

#### 3.1.5 Limitations

The following limitations on the GlobalPlatform Composition Model exist:

- The security requirements of the applications should not be contradictory (e.g. a public transportation application requires a unique, fixed, product identifier and an electronic ID application requires a dynamic product identifier).

#### 3.1.6 Out of Scope

The following issues are out of scope of this document:

- The maintenance process and the management of the certificates' validity is scheme dependent. The maintenance process implementation is out of the scope of this document. Related questions will be addressed by each scheme when implementing this model.
- Defining the details of relationships between labs (including liability issues) is outside the scope of this document. Possible frameworks may be proposed by each scheme when implementing this model.
- SAS and MNO certifications that could be applied to each platform and application, while still performed, are out of the scope of this document.

### 3.2 GlobalPlatform Composition Model Platform Requirements

#### 3.2.1 Scope of a Platform

A platform consists of a certified IC, an operating system, a Java Card, and GlobalPlatform-enabled services. Additionally, the platform may contain non-Java Card applications; if so, they shall be included in the scope of the platform evaluation.

For the example of the UICC, the platform includes the SIM/USIM application and the API of the SIM Toolkit.

#### 3.2.2 IC Certification

The IC is certified within either the EMVCo or the CC schemes.

- In the CC scheme, the IC shall be evaluated against the state of the art Security IC Platform Protection Profile [Sec IC PP].
- In the EMVCo scheme, the IC shall be evaluated against EMVCo Security Evaluation Process [EMV Sec Gd], which may rely on a recognized CC evaluation.

#### 3.2.3 Applet Isolation

Application isolation is provided by the platform. The applications shall conform to isolation requirements as defined in the platform guidelines (i.e. [JCS OCPP], [GP Sec Rqmts] and [GP Sec Target], [EMV JC GP], and [USIM PP]).

#### 3.2.4 Secure Content Management

The platform provides secure mechanisms for content management, including post-issuance loading and deletion of applications.

#### 3.2.5 Platform Requirements for Application Portability

##### 3.2.5.1 Platform Interfaces

The platform interface includes a set of security functions that are accessible from the applications. The platform also includes a set of security mechanisms that make the platform open and secure. These are defined in several documents with different abstraction levels: functional specifications and security specifications (i.e. [JCS OCPP], [GP Sec Rqmts] and [GP Sec Target], [EMV JC GP], and [USIM PP]).

An application is portable from one platform to another if the set of relevant interfaces are the same with respect to functionality and security.

##### 3.2.5.2 Platform Certification

Security certification shall check that security functions fulfill security requirements. Platforms are currently required to be resistant against the attacks identified by JHAS in [JIL].

The GlobalPlatform Composition Model assumes that the evaluation level is at the CC EAL4+ level (where the "+" includes AVA_VAN.5) or the equivalent in EMVCo metrics. This evaluation level is required for payment, identification, and signature applications. It ensures the resistance of the product to the JHAS attacks catalogue [JIL] that is mandatory for this kind of product, including any kind of penetration attack such as side channel attacks, observation attacks, fault injection attacks, and logical attacks.

### 3.3 GlobalPlatform Composition of Sensitive Applications on Platforms

#### 3.3.1 Scope and Goal

A Sensitive Application is a Java Card application that requires security certification (because it includes assets that must be protected). Sensitive applications are found in several market sectors, such as payment, e-identity, digital signature, etc.

In the context of the GlobalPlatform Composition Model, a Sensitive Application has been certified, either using the CC composite evaluation methodology on a CC-certified platform (see [CC CEval]) or by an EMVCo certification on an EMVCo-certified platform. The platform complies with the requirements defined in section 3.2. The certification means that the composite product consisting of the Sensitive Application on a particular platform has been evaluated using the four phases described in section 3.1.1 (e.g. the security features of the application and those of the platform have been implemented correctly and cannot be bypassed). As the resulting product is open, it also means that the Sensitive Application on the platform is protected against any other application that could be downloaded on the same platform. The applications must fulfill the rules and recommendations in the platform security guidance.

The goal of the GlobalPlatform Composition Model is to enable a certified Sensitive Application to be evaluated on a different certified open platform, with the resulting composite product certified to be open as well. This latter certification must maximize the reuse of the previous certifications in order to facilitate the deployment.

#### 3.3.2 Evaluation Rules

This section describes four steps that are common among security evaluations (as identified in section 3.1.1), and identifies elements of each step that could be reused in composite evaluations.

##### 3.3.2.1 Product Design Analysis

The composite product evaluator needs to ensure that the design of the composite product satisfies the security requirements. All of the involved components (the original platform, the target platform, and the Sensitive Application) are unchanged from their previous evaluations and have valid certificates. Therefore, there is no need to repeat the design analysis of the individual components. The evaluator shall focus on the interface between platform and application, and therefore:

- The evaluator shall verify that the target platform fulfills all application requirements with respect to functionality and security. For example, an application requires a secure RSA implementation. The evaluator shall confirm that the target platform implements a secure RSA implementation.

- The evaluator shall verify that the application fulfills all security rules and recommendations of the target platform. For example, an application requires a secure RSA implementation. The evaluator shall confirm that the application fulfills any rules and recommendations given by the target platform on the use of its secure RSA implementation.

To enhance reusability, the following information should be easily located within the documentation provided to the composite product evaluator:

- a detailed list of application requirements that are to be fulfilled by the platform
- a list of the security services provided to the application through the target platform's interfaces

##### 3.3.2.2 Functional Testing

Two types of interfaces are exposed by the composite product:

**Platform Interface**: As the platform is an open platform, all the platform interfaces are still available in the composite product. However, this platform interface has already been certified. There is no need to repeat the functional testing of the platform interface.

**Application Interface**: The interface exposed by the application has already been tested during the evaluation of the application on top of the original platform. However, this result cannot simply be reused. The test plan, test cases, and test environment can be completely reused. The tests, however, shall be re-executed on the target platform and the result needs to be checked again for the new composite product.

To enhance reusability, the portability of the test environment is a key requirement. Application testing should be done as follows:

- Use a standard format for test case and test data specification.
- Use a standard language and framework for test implementation.
- Use standardized test vectors for standardized functionality (e.g. ISO/IEC 10373 for testing ISO/IEC 14443, or NIST test vectors for cryptographic algorithm functionality).
- Make sure that the test implementation does not depend on a certain PC operating system.
- Make sure that the test implementation does not depend on the smart card platform used.
- Use a standardized format for the test output.
- Use as much automation as possible for test execution.
- Make sure the test results give a clear test summary which doesn't require any further processing.

Rather than requiring that the composite product evaluator consider each of the listed topics separately, the product developer may provide the complete test environment to the composite product evaluator.

##### 3.3.2.3 Penetration Testing

Penetration Testing applies to the platform and the application:

**Platform**: The target platform has been certified as an open platform. This implies that the robustness of the security functionality of the target platform has been tested to the level stated by the certificate issued. Therefore, there is no need to repeat the penetration testing of the platform.

**Application**: The vulnerability analysis shall be repeated, considering the results of the previous evaluations (i.e. the evaluation of the application on the original platform and the evaluation of the target platform).

Using a standardized set of attack methods (e.g. as defined by JHAS) may enhance reusability. Additionally, the evaluation report of the composite product should be written with the expectation that it will be reused by a different laboratory.

##### 3.3.2.4 Process Verification

The development environment for the application has not changed since it was previously certified. Therefore it is not necessary to re-evaluate the application developer's environment. The development environment for the target platform has not changed; therefore it is not necessary to re-evaluate the target platform provider's environment. Previous audit report(s) shall be recognized.

Note: The GlobalPlatform Composite Product Integrator may not have been involved in any previous audits. The integrator's processes must be verified if they have not been audited previously.

### 3.4 GlobalPlatform Composition of Basic Applications on Platforms

#### 3.4.1 Scope and Goal

A Basic Application is a Java Card application that is not required to be certified. To ensure that the Basic Application does not pose a security risk to the Sensitive Application on the product, it should be verified that the Basic Application complies with the security guidance of the target platform. The goal is to deploy Basic Applications on certified open multi-application products without affecting the validity of the products' existing or future certificates.

#### 3.4.2 Evaluation Rules

The open multi-application products that will receive the Basic Applications have been evaluated and certified. This means that at least the following security features have been evaluated:

- Application isolation
- Secure loading of applications, including the security mechanism for application integrity
- Robustness of all platform interfaces
- Protection of applications and platform against hostile applications

Any Basic Application should be validated against the rules and recommendations, if any, given in the security guidance of the target platform for this kind of application.

The validation is split into platform-independent (e.g. no sharable interfaces, byte code verification, compliance to the functional specification of the application) and platform-dependent activities. Platform-independent validation is made once in the lifecycle of the application and may be conducted by a Basic Application Verifier. Platform-dependent validation (i.e. compliance to the target platform's user guidance) is done during the composition and managed by the GlobalPlatform Composite Product Issuer.

## 4 Application of GlobalPlatform Composition Model to EMVCo Scheme

### 4.1 EMVCo Evaluation Specifics

Table 4-1 identifies specific EMVCo evaluator activities in relation to the general evaluation activities defined in section 3.1.1 and further discussed in section 3.3.2.

| Activity | Related EMVCo Evaluator Activity |
|----------|----------------------------------|
| Product Design Analysis | Check EMVCo security guidelines (i.e. [EMV Sec Gd], [EMV Bulletins], [EMV CPA Impl], and [EMV JC GP]) |
| Functional Testing | EMVCo Type Approval (i.e. test compliance with [EMV CPA] and Part 5 (Common Core Definitions) of [EMV Bk 3]) |
| Penetration Testing | Test robustness of the application and platform functionalities. Perform vulnerability assessment. |
| Process Verification | EMVCo Audit |

### 4.2 Use Cases

This chapter explores the following use cases:

- EMVCo application on CC platform
- EMVCo application on EMVCo platform

#### 4.2.1 EMVCo Application on CC Platform

This example covers the case where an application has been certified as part of an EMVCo certification and is composed with a target platform that has been CC certified. The goal is to achieve an EMVCo certification for the composite product.

| Activity | Related EMVCo Evaluator Activity |
|----------|----------------------------------|
| Product Design Analysis | No additional considerations beyond the general model in section 3.3.2. |
| Functional Testing | No additional considerations beyond the general model in section 3.3.2. |
| Penetration Testing | EMVCo composite lab (i.e. Lab3) should use the ETR for Composition of the target platform and the evaluation report for the application on the original platform. |
| Process Verification | No additional considerations beyond the general model in section 3.3.2. |

#### 4.2.2 EMVCo Application on EMVCo Platform

This example covers the case where an application has been certified as part of an EMVCo certification and is composed with a target platform that has been EMVCo certified. The goal is to achieve an EMVCo certification for the composite product.

| Activity | Related EMVCo Evaluator Activity |
|----------|----------------------------------|
| Product Design Analysis | No additional considerations beyond the general model in section 3.3.2. |
| Functional Testing | No additional considerations beyond the general model in section 3.3.2. |
| Penetration Testing | EMVCo composite lab (i.e. Lab3) should use the evaluation report of the target platform and the evaluation report for the application on the original platform. |
| Process Verification | No additional considerations beyond the general model in section 3.3.2. |

## 5 Application of GlobalPlatform Composition Model to Common Criteria Scheme

### 5.1 CC Evaluation Specifics

The Common Criteria Composite Product Evaluation for Smartcards and Similar Devices document [CC CEval] specifies how a composite product evaluation shall be performed in the Common Criteria Scheme. Therefore, this document must be used to achieve a GlobalPlatform Composition in the Common Criteria Scheme. Evaluation results and evidence may be reused between evaluations, as discussed in [CC Reuse]. However, refinements should be made to address application portability issues and to maximize efficiency in achieving a resulting new product composition.

| Activity | Related CC Assurance Class (See [ISO 15408] and [CC CEval]) |
|----------|--------------------------------------------------------------|
| Product Design Analysis | ASE, ADV, AGD |
| Functional Testing | ATE |
| Penetration Testing | AVA |
| Process Verification | ALC |

### 5.2 CC Application on CC Platform

This use case describes a scenario where an application that is part of a CC certified product is moved to a target CC certified platform. The output shall be a CC certified open product consisting of the application on the target platform.

| Activity | Related CC Evaluator Activity |
|----------|-------------------------------|
| Product Design Analysis | No additional considerations beyond the general model in section 3.3.2. |
| Functional Testing | No additional considerations beyond the general model in section 3.3.2. |
| Penetration Testing | CC composite lab (i.e. Lab3) should use the ETR for Composition of the target platform and the ETR for Portability for the application on the original platform. |
| Process Verification | No additional considerations beyond the general model in section 3.3.2. |

In Common Criteria, the reuse of certificates, evaluation reports, and developer's evidences strongly depends on the security target of the composite product (i.e., ASE assurance class). As explained in the general model, the standard evaluation activities on the components (which rely on [ISO 15408]) are expected to require a limited inspection by the laboratory. The composite evaluation tasks (which rely on [CC CEval]) will have to be checked in-depth.

The ETR for Portability is a laboratory output that is comparable to the ETR for Composition, but with a specific focus on the interfaces and dependencies between the application and the original platform. The ETR for Portability is specifically designed to maximize efficiency of evaluation of a previously certified application on a target platform. Coordination with ISCI is required to define the contents of this new document.

These considerations, in particular the contents of the ETR for Portability, have to be developed in coordination with CC schemes and supporting working groups like ISCI and JHAS.

## 6 Conclusion

The GlobalPlatform Composition Model addresses the re-certification of multi-application products with additional applications, to facilitate post-issuance application loading while maintaining the security level required for the product.

The model introduces Basic and Sensitive Applications as the building blocks for multi-application products with post-issuance application loading. The model relies on the notion of independent certificates for applications on platforms. It describes how applications can be certified individually without dependencies on other applications. It thereby enables any combination of Sensitive and Basic Applications on a platform and thereby provides a scalable certification model that is needed for full multi-application support.

The model identifies items in a scheme-independent way for reuse in a future certification within either the EMVCo or CC schemes. The model addresses the application portability of previously certified applications from one certified platform to another certified platform with minimal certification effort.

Deploying certified services becomes easier and faster due to certification reusability and application portability described by the model. Evaluation time is decoupled from product lifecycle. Service providers will be able to offer new products by loading multiple certified applications in any combination with assurance that the existing certifications will remain valid. Application and platform issuers will benefit as certification items are identified for reuse.

The model can be further refined to provide a standardized definition of CC and EMVCo evaluation activities. This work will be done in close cooperation with JIWG, ISCI, and EMVCo.

## Annex A: Anticipated Cost Savings

This annex discusses the possible cost of a security evaluation based on the GlobalPlatform Composition Model compared to the cost of the security evaluations that would otherwise be required.

Evaluation of a product consisting of a new platform and a single new application is unaffected by the GlobalPlatform Composition Model. Cost savings can be anticipated when moving an existing application to a new platform or when loading multiple applications on a platform.

### A.1 Example Multi-Application Product

Section 3.1.2 introduced the example Multi-Application Product:

- Platform "Platform1" may be certified by CC or EMVCo.
- Application "App_eSign" is a Sensitive Application that may be certified by CC.
- Application "App_CPA" is a Sensitive Application that may be certified by EMVCo.
- "App_Loyal" is a Basic Application, so does not require certification (but may require validation).

The goal is to get the complete product certified.

Whatever the certification scheme (CC or EMVCo), without using the GlobalPlatform Composition Model, the evaluation can be done in a global evaluation that will cost Cost X.

### A.2 Certification Using Platform1

Using the GlobalPlatform Composition Model, the following evaluations will be performed:

- Platform1 will obtain a CC certificate for a Cost A.
- Then:
  - App_CPA on Platform1 will obtain an EMVCo certificate for a Cost B.
  - App_eSign on Platform1 will obtain a CC certificate for a Cost C.
  - App_Loyal (a Basic Application) on Platform1 will be checked to ensure that the application follows the security rules and recommendations of Platform1, of App_CPA, and of App_eSign. These validations do not lead to a further certificate, but a "stamp of validation" will be issued for a Cost D.

The sum of the Costs (A+B+C+D) will be less than Cost X, because:

- Platform1 will be evaluated and characterized once for all its capabilities.
- In evaluating App_CPA or App_eSign, the evaluator verifies that the security guidance of the platform has been taken properly into account without further tests on those aspects; the evaluator will focus mainly at the application level.

In addition to the cost savings, another advantage is that App_CPA and App_eSign can be used separately on Platform1. When new versions of the applications are available, the Platform1 certificate may still be valid; if so, then the re-evaluation of the application will focus on the differences in the new version.

### A.3 Certification Using Platform2

Now consider the following situation: Platform1 is replaced by a new platform "Platform2", because the OS is ported to another chip. The goal is to certify the product consisting of Platform2, App_CPA, App_eSign, and App_Loyal.

Using the GlobalPlatform Composition Model, the evaluations to be done depend on the OS source base.

#### A.3.1 Same OS Source Base

If Platform2 has the same OS source base as Platform1, then the rules and recommendations provided in the Platform2 security guidance may be very similar to those in the Platform1 security guidance. If so, then the following steps are required:

| Component | Evaluation | Cost |
|-----------|-----------|------|
| Platform2 | Only the IC dependencies will need to be evaluated. A new CC certificate is issued. | ~1/2 Cost A |
| App_CPA on Platform2 | Any differences in Platform2 security guidance will have to be checked; some physical tests need to be redone due to the new IC. A new EMVCo certificate is issued. | ~1/4 to 1/3 Cost B |
| App_eSign on Platform2 | Any differences in Platform2 security guidance will have to be checked; some physical tests need to be redone due to the new IC. A new CC certificate is issued. | ~1/4 to 1/3 Cost C |
| App_Loyal on Platform2 | Should be checked only against the Platform2 security guidance. A new "stamp of validation" is issued. | ~1/5 Cost D |

#### A.3.2 Different OS Source Base

If Platform2 has a different OS source base than Platform1, then the Platform2 security guidance is different from that of Platform1.

| Component | Evaluation | Cost |
|-----------|-----------|------|
| Platform2 | A full evaluation is to be done. A new CC certificate is issued. | ~Cost A |
| App_CPA on Platform2 | Any differences in Platform2 security guidance will have to be checked; some physical tests need to be redone due to the new IC. A new EMVCo certificate is issued. | ~1/3 to 2/3 Cost B |
| App_eSign on Platform2 | Any differences in Platform2 security guidance will have to be checked; some physical tests need to be redone due to the new IC. A new CC certificate is issued. | ~1/3 to 2/3 Cost C |
| App_Loyal on Platform2 | Should be checked against security guidance of Platform2, of App_CPA, and of App_eSign. A new "stamp of validation" is issued. | ~1/4 Cost D |

### A.4 Comparison of Costs

| Component | Platform1 (OS1) | Platform2 (OS1) | Platform2 (OS2) |
|-----------|----------------|----------------|----------------|
| Platform | Cost A | ~1/2 Cost A | ~Cost A |
| App_CPA | Cost B | ~1/4 to 1/3 Cost B | ~1/3 to 2/3 Cost B |
| App_eSign | Cost C | ~1/4 to 1/3 Cost C | ~1/3 to 2/3 Cost C |
| App_Loyal | Cost D | ~1/5 Cost D | ~1/4 Cost D |

Notes:
- The most favorable costs are obtained when evaluations are performed in the same evaluation laboratory, which permits the most efficient reusability.
- Cost D is significantly lower than Cost A, B, or C.
