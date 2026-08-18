---
title: Mastercard Identity Check Program Guide
standard: Mastercard
version: "2019 (19 November 2019)"
publisher: Mastercard
topic: Identity Check / 3DS
---

# Chapter 1: Mastercard Identity Check Introduction

This section describes the Mastercard authentication program known as Mastercard Identity Check, aimed at providing an optimized consumer experience.

## EMV 3-D Secure

EMV 3-D Secure (sometimes referred to as EMV 3DS) supports secure e-commerce transactions.

The world is rapidly moving to digital payments. The approval rates in digital remain lower than the physical world and fraud is on an incline. Payments in the digital world need to be safe and simple.

To meet this current and future need for better and safe authentication, EMVCo evolved the EMV specification and created the EMV 3-D Secure specification that supports secure e-commerce transactions in a globally interoperable manner. The specification supports not only traditional browser-based e-commerce transactions, but also app-based authentication, integration with digital wallets, and non-payment authentication.

**Benefits of EMV 3-D Secure:**

- Improved consumer experience - integrated into checkout experience
- Improved performance of payment authentication flows
- Supports a device agnostic approach - including app based flows
- Richer data set allows for better communication of data between merchants and issuers
- Supports frictionless authentication (Risk-Based) and low friction challenge such as biometrics
- Non-Payment Authentication flow added to support functions like adding a card to a wallet or cardholder verification as part of the tokenization process

## Mastercard Identity Check Program

The Mastercard Identity Check program is a global authentication program that builds upon the existing Mastercard SecureCode program and uses the current EMV 3-D Secure protocol.

Mastercard Identity Check is designed to help provide additional security for digital transactions and facilitate higher approval rates, by improving the authentication experience for merchants, issuers, and cardholders for e-commerce transactions. The program focuses on state of the art, user-friendly verification methods; and couples those methods with key performance indicators to ensure that fraud levels remain in check and consumer experience is optimal.

**Registrants of Mastercard Identity Check Program:**

Issuers, acquirers, Access Control Server (ACS) providers, and 3-D Secure servers (each a "Registrant") can register for and participate in the Identity Check Program if they agree to the Identity Check Program Registration Terms and Conditions using the Mastercard Identity Check Test Platform on Mastercard Connect, and meet the requirements set forth in this Program Guide.

> NOTE: Mastercard Identity Check program requirements are valid for all Mastercard Credit and Debit cards (consumer or commercial). Private label (PVL) closed network cards are excluded from network requirements as well as PSD2 RTS as these follow their own PVL rules instead of Mastercard rules.

## Anonymous Prepaid Cards

Currently, payments made through the use of anonymous payment instruments, such as anonymous prepaid (for example, gift) cards, are not subject to the Identity Check program requirements; therefore, do not have to be enrolled in the program. Some issuers may still consider enrolling these cards.

There are no specific Mastercard product code, or Mastercard BINs associated with the anonymous payment instruments. Acquirers cannot identify an anonymous prepaid card from the primary account number. These types of cards are only identified or known by the issuer.

Mastercard is introducing a new account range indicator ("Anonymous indicator") in its core network (authorization and clearing) which indicates to acquirers whether a Mastercard and Maestro prepaid account range is anonymous or non-anonymous.

## Why Mastercard Identity Check

Preventing fraud for Card Not Present (CNP) transactions has been a concern for several years. Methods for authentication that are widely used are very intrusive or cumbersome for cardholders, which has led to high abandonment rates at merchants.

The Mastercard Identity Check program replaces static passwords, burdensome security questions, and other such methods with risk-based authentication, single use codes, biometrics, and other next-generation solutions. These methods leverage advanced technology to provide cardholders with simple and secure authentication that makes it easy and safe to shop online.

## Audience and Scope

The Mastercard Identity Check Program Guide is a reference for both prospective and current Identity Check Program Participants. The term 'Program Participant' includes Registrants as well as other participating entities (including but not limited to merchants, processors and gateways), who want to implement or make changes to their existing implementation of the Identity Check Program.

## Program Participant Impact

The Mastercard Identity Check authentication program is the next generation program with its origin from Mastercard SecureCode. The same transaction liability structure, interchange program rates and fees, and authorization and clearing indicators apply to both authentication programs.

## Terminology

| Term | Definition |
|------|-----------|
| Shall | Defines a product or system capability which is mandatory |
| Must | Defines a product or system capability which is mandatory |
| May | Defines a product or system capability which is optional or informative only |
| Should | Defines a product or system capability which is recommended |

## Contact Information

Program Participants can reach Mastercard Global Customer Technical Support (CTS):

- Business hours: Monday through Friday, 08:00 CST - 17:00 CST
- Phone: 1-636-722-6176, Toll-free 1-800-999-0363
- Email: IDC_Customer_Support@mastercard.com
- After Hours/Critical Issues: OCC Phone 800-358-3060 or +1 636 722 6220
- IDC compliance: identity_solutions_compliance@mastercard.com
- Customer Implementation Services: Identity_Check_Mandate_Testing@mastercard.com

# Chapter 2: Mastercard Identity Check Program

## How Identity Check Uses EMV 3-D Secure Protocol

EMV 3-D Secure allows for an enhanced consumer authentication approach for greater security. Richer data and greater security allows for a stronger risk-based authentication experience and decisioning.

Whenever possible, Mastercard Identity Check recommends a risk-based authentication approach so that it can help authenticate consumers without friction in most Card Not Present (CNP) transactions, thereby offering a consistent experience.

The challenge or step-up authentication methods can be used in regulated markets or where the issuer feels the need for additional security. A dynamic step-up authentication method is required, instead of static methods.

> NOTE: Identity Check program requirements are valid for all Mastercard Credit and Debit cards (consumer and commercial). Payments made through the use of anonymous payment instruments are not subject to program requirements. Private label (PVL) closed network cards are excluded from mandates as well as PSD2 RTS.

## Mastercard Identity Check Ecosystem

The Mastercard Identity Check ecosystem includes several stakeholders:

| Stakeholder | Role Description |
|-------------|-----------------|
| Cardholder | Individual issued a Mastercard card authorized for e-commerce transactions |
| Issuer | Principal customer licensed by Mastercard; enrolls card ranges; authenticates cardholder; makes authorization decisions |
| Access Control Server (ACS) | Operates authentication software in issuer domain; verifies eligibility; authenticates cardholder; passes IAV |
| Merchant | Integrates with acquirer/PSP to accept card payments; acts as 3-D Secure service requestor |
| Acquirer | Determines merchant eligibility; enrollment/management on DS; provides authorization and clearing functions |
| Processor | Manages Mastercard activities for principal customers |
| 3-D Secure Server | Operates authentication software in Acquirer domain; communicates between requestor and DS |
| Directory Server | Operates in Interoperability domain; authenticates 3DS Server and routes messages; communicates with Decision Management Platform |
| Mastercard | Manages program compliance; provides testing platform; assigns Operator IDs; provides Smart Authentication services |

## How Mastercard Identity Check Works and Core Functionality

### 3-Domain Model

The Mastercard Identity Check Program operates on the core concept of three domains of the EMV 3-D Secure specification:

- **Acquirer Domain** - where transactions are initiated
- **Interoperability Domain** - where transactions are switched between acquirer and issuer domain
- **Issuer Domain** - where transactions are authenticated

### Directory Server and Smart Authentication Services

The Mastercard Directory Server (DS) operates in the Interoperability Domain and offers a robust authentication risk assessment and decisioning platform.

Mastercard has developed a RBA platform called Smart Authentication to enhance the authentication services for stakeholders with the ultimate objectives of increasing transaction approvals, reducing fraud and improving the cardholder experience.

### Smart Authentication Stand-In

Smart Authentication Stand-In is an on-behalf-of service provided for issuers by Mastercard to enable EMV 3-D Secure and facilitate a response to cardholder authentication requests on e-commerce transactions.

This service applies to issuers receiving EMV 3-D Secure authentication requests when:

- The issuer is not participating in EMV 3-D Secure
- The card range is not enrolled with the issuer's authentication solution
- The issuer's authentication solution is unable to authenticate (cardholder not enrolled, solution unavailable or not responding)

Smart Authentication Stand-In does not impact the liability shift of the transaction. The liability remains with the issuer.

### Smart Authentication for ACS/Issuers

Smart Authentication for ACS/Issuers is an optional service available to ACS and issuers. Mastercard sends the authentication risk assessment to the ACS as an extension to the Authentication Request (AReq) message within the EMV 3-D Secure protocol. The ACS can consume the intelligence as part of the authentication process.

### Digital Transaction Insights (DTI)

Digital Transaction Insights (DTI) is a solution intended to help issuers fine-tune their authorization decisions with the goal of approving genuine transactions and declining fraudulent ones.

DTI integrates the authentication and authorization platforms, facilitates a better customer experience and reduces the risk of fraud losses. DTI is populated in Authorization in DE 48 (Additional Data - Private Use) Subelement 56 (Security Services Additional Data for Issuers):

- Position 1: Risk Level (0-9, where 0 = low risk, 9 = high risk)
- Position 2: Reason Code 1 (A to Z) - supports Mastercard-determined risk level assessment
- Position 3: Reserved for future use (Reason Code 2)

### Message Types

Message types exchanged between the three domains:

- **AReq/ARes** (Authentication Request/Response): Used in frictionless and challenge flows for exchanging authentication information between 3-D Secure server and ACS through DS
- **CReq/CRes** (Challenge Request/Response): Used only in Challenge/step-up flow when ACS/issuer requires more information from cardholder
- **RReq/RRes** (Results Request/Response): Used to communicate authentication results after challenge completion
- **PReq/PRes** (Preparation Request/Response): Used for communication between 3-D Secure Server and DS to gather protocol version and method URL information

### Mastercard Identity Check Use Cases

Mastercard Identity Check supports two primary use cases:

**Frictionless Flow:** The cardholder initiates payment authentication, the transaction is authenticated by risk-based decisioning, and no additional interaction is required.

**Challenge/Step-up Flow:** The cardholder must perform additional steps such as entering a one-time pass code to successfully authenticate the transaction.

## Additional Features

### Identity Check Insights

Identity Check Insights (previously "Data Only") is a Mastercard defined payment message category that allows the merchant to share data through EMV 3DS rails to generate authentication insights without requesting authentication. Identified by Message Category = `80`.

**Process:**

1. Merchant submits EMV 3DS request with Message Category = `80`, Device channel = `01` (App) or `02` (BRW)
2. 3D Secure Server validates using same rules as `01`-payment request, creates AReq
3. Mastercard DS validates and forwards to Smart Authentication platform
4. ARes returned with unique DS Transaction ID
5. Merchant uses DS Transaction ID in Authorization message

### Acquirer Strong Consumer Authentication (SCA) Exemption

EMV 3DS version 2.2 has additional values in the 3DS Requestor Challenge Indicator field for SCA exemptions. Mastercard offers the same capability in version 2.1 via a Mastercard specific Message Extension.

**Version 2.1:**

- Request: Message Category `01`-PA or `02`-NPA, `scaExemptions` field = `05`, 3DS Requestor Challenge Indicator = `02`
- Response: Transaction Status = `N`, Transaction Status Reason = `81`, ECI = `06`, AAV leading indicator = `kN`
- Authorization SLI values: `01` (MIT), `02` (Acquirer low fraud/TRA), `03` (Recurring), `04` (Low value)

**Version 2.2:**

- Request: 3DS Requestor Challenge Indicator = `05`
- Response: Transaction Status = `I`, ECI = `06`, AAV leading indicator = `kN`

> NOTE: Liability for SCA exemption transactions is with the Acquirer.

### Merchant Fraud Rate

Merchant fraud rate can be shared with ACS/Issuer via Mastercard Message Extension field `merchantFraudRate`:

| Value | Fraud Rate |
|-------|-----------|
| 1 | <=1 |
| 2 | 1+ to 6 |
| 3 | 6+ to 13 |
| 4 | 13+ to 25 |
| 5 | >25 |

### Acquirer Country Code

Shared via Mastercard Message Extension field `acquirerCountryCode` with any numeric ISO country code.

### Merchant Whitelisting

Merchants can be whitelisted by a cardholder to bypass SCA whenever they make a purchase from that merchant. ACS can indicate eligible card ranges via the ISSM tool.

**Whitelisting Request during Authentication Transaction (Version 2.2 only):**

- 3DS Requestor Challenge Indicator = `09` (Challenge requested, whitelist prompt requested)
- Response includes Whitelist Status: Y/N/R/E/P/U

**Whitelist Status Response (Version 2.1):**

Via "ACS Data" Message Extension field `whitelistStatus` with values Y/N/E/P/R/U.

**Whitelist Exemption (Version 2.2 only):**

- Request: Whitelist Status = `Y`, Whitelist Status Source = `01`, 3DS Requestor Challenge Indicator = `08`
- Response: Transaction Status = `Y`, AAV leading indicator = `kA`
- Liability with issuer

**Whitelist Status Check (Version 2.2):**

Via 3RI transaction with Device Channel = `03`, 3RI Indicator = `10`.

### AAV Refresh

Mastercard generates AAV for every successfully authenticated payment transaction with retention period of 10-90 days. AAV Refresh allows merchants to request a refreshed AAV using NPA AReq.

- **Requirement 135:** Merchant shall only request AAV Refresh after current AAV is expired
- **Requirement 136:** Must use Device Channel = 3RI (`03`), Message Category = NPA (`02`), 3RI Indicator = `81` (version 2.1 only)
- **Requirement 137:** Must reference DS transaction ID of initial authentication
- **Requirement 138:** Purchase Amount must indicate amount for refreshed AAV
- **Requirement 139:** ACS shall respond with Transaction Status = `Y`, ECI = `N2`, and IAV

### Mastercard On-behalf AAV Validation Service

During authentication, a unique DS Transaction ID is generated by Mastercard. The merchant provides this along with AAV in authorization. Validation can be done by issuers (self-validation) or by Mastercard on behalf of the issuer.

- **Requirement 146:** Issuers must retain and validate AAVs for at least 90 days if self-validating

# Chapter 3: Mastercard Identity Check Global Program Requirements

## Mastercard Identity Check Engagement Requirements

- **Requirement 1:** Adhere to on-boarding rules and requirements
- **Requirement 2:** Adhere to all EMVCo 3-D Secure Specification rules
- **Requirement 3:** Keep contact information up to date in CCM tool
- **Requirement 4:** Issuers must educate cardholders about Identity Check and authentication experience
- **Requirement 141:** All issuer account ranges must support challenge and frictionless transactions
- **Requirement 142:** All issuer account ranges must support in-app and browser transactions
- **Requirement 152:** All issuer account ranges must support payment and non-payment transactions
- **Requirement 5:** All ACS and 3DS Server Providers must maintain compliance with applicable Mastercard Compliance Program

## Approved Methods for Authentication

**Primary Methods:**

- Frictionless Authentication through Risk Based Authentication (RBA)
- Challenge Authentication with approved methods:
  - Dynamic One-time Passcode (SMS, push notification, or mobile app)
  - Biometric Fingerprint Match
  - Biometric Facial Recognition
  - Biometric Voice Recognition (combined with device data and another factor)
  - ChipTAN / PhotoTAN
  - Interactive Cards with PIN Pads
  - Push notification requesting transaction approval (out of band)
  - Hand-held Token Generators/key fobs (when shared with online banking)
  - Issuer Portal Verification

**Fallback Methods:**

- Email with one-time use passcode
- SMS or push notification with one-time use passcode

## Authentication Methods Not Allowed

- Static passwords including random static passwords
- Bingo or TAN cards
- Static PIN entry into browser
- OTP delivery by ATM
- Security questions
- Static or dynamic knowledge-based questions
- Unapproved biometric or emerging technology

## Authentication Experience Requirements

- **Requirement 7:** Authentication experience must work without excessive customization or introductory pages
- **Requirement 8:** Authentication pages must contain information necessary for cardholder to authenticate
- **Requirement 9:** Must use Mastercard Identity Check logo on all authentication pages
- **Requirement 10:** Must respond with Transaction Status = `U` and Reason Code = `03` if device not supported
- **Requirement 11:** FAQs must be available on issuer website
- **Requirement 12:** Proper identification of authentication elements in authorization message (AAVs for both fully authenticated and attempts)
- **Requirement 13:** Display Identity Check identifier per branding guidelines
- **Requirement 14:** Support streamlined checkout experience

## Key Performance Indicators - Compliance Measures

| Stakeholder | KPI |
|-------------|-----|
| Issuer | Overall e-commerce authorization approval rate for fully-authenticated transactions must not be below 90% |
| Issuer, ACS Provider | RBA with challenge strategy: authentication failures (ARes status = N) must not exceed 2% |
| Issuer, ACS Provider | RBA without challenge: failures must not exceed 7% |
| ACS Provider, 3DS Server | Software must be available 99.0% of the time |
| Merchant, 3DS Server | Must complete processing of challenge authentication for 97% of transactions |
| Acquirer | Authorization data must remain compliant with Data Integrity Program Edits |

## Requirements for Authentication Method

### Risk Based Authentication

- **Requirement 40:** When ACS generates fully authenticated AAV, must generate IAV per Mastercard SPA algorithm with ECI = `02`
- **Requirement 41:** Issuers must ensure ACS provider complies with Mastercard ACS Compliance Program
- **Requirement 44:** Rejected/failed transaction must include customer service contact
- **Requirement 45:** Issuer customer service must be able to ensure rightful cardholder transaction is honored

### Biometric Authentication

- **Requirement 47:** Cardholder should be notified and provide consent for use and storage of Personal Data
- **Requirement 48:** Device ID must be part of solution

### Biometric - Fingerprint Match

- **Requirement 49:** Must meet CAST requirements

### Biometric - Facial Recognition

- **Requirement 52:** Cardholder must perform "liveness" testing (e.g., eye blink)
- **Requirement 53:** Cycle time for verification must be 20 seconds or less

### Biometric - Voice Recognition

- **Requirement 55:** Cycle time for verification must meet standard

### Push Notification Requesting Transaction Approval

- **Requirement 59:** Must work on both smart phones and feature phones
- **Requirement 60:** Must include bank name, merchant name, transaction amount, and currency
- **Requirement 61:** Cardholder must opt in to receive push notifications
- **Requirement 62:** Should include certificate validation or device fingerprint
- **Requirement 63:** Out-of-band channel setup should be assessed for risk of compromise

### One-Time Passcode through SMS

- **Requirement 65:** SMS must include bank name, transaction amount and currency
- **Requirement 66:** OTP must expire 10 minutes after issuance and be good for one purchase only
- **Requirement 67:** Channel setup should be assessed for risk of compromise

### One-Time Passcode through Mobile App

- **Requirement 68:** Must expire 10 minutes after issuance
- **Requirement 69:** PIN, code, gesture, or biometric required to open application
- **Requirement 70:** Channel setup assessed for risk of compromise

### Issuer Portal Verification

- **Requirement 72:** Cardholder should not need more than three screens
- **Requirement 73:** Direct back to merchant site must be graceful
- **Requirement 74:** Channel assessed for risk of compromise

### Fallback Method Using Email

- **Requirement 75:** Email must be recognizable as safe communications from issuer
- **Requirement 76:** Must include bank name, merchant name, transaction amount and currency
- **Requirement 77:** OTP validity period should be 10 minutes
- **Requirement 78:** Channel assessed for risk of compromise
- **Requirement 79:** Email addresses must have SPF and DKIM in DNS

## Payment Transactions

### Regular e-Commerce Payment Transaction

A regular e-commerce payment transaction refers to any business transaction involving buying/selling of goods/services over the internet. Authentication amount = Purchase amount.

### 3RI Payments

Version 2.2 introduces 3RI payments (Merchant Initiated Transactions), allowing merchants to system-generate a payment transaction when cardholder is not in session.

- **Requirement 128:** 3RI Payment's `threeDSReqPriorAuthData` field must reference DS transaction ID of initial authentication transaction

### Delayed Delivery/Charged

Recommendation: Authenticate while cardholder is in-session and send to authorization. Clearing is delayed until delivery.

### Partial Split Shipment

Recommendation: Authenticate for full amount while cardholder is in-session. Multiple clearing transactions based on shipments.

### Agent Payment (with Multiple Merchants)

- **Requirement 90:** AAVs in both authorizations must match the AAV in authentication

### Installment Payments

- **Requirement 91:** Indicated by value `03` in 3DS Requestor Authentication Indicator field
- **Requirement 92:** Authenticated for total value, no further authentications required
- **Requirement 93:** Authorization for total value; multiple clearing transactions per installment

### Recurring Payments

- **Requirement 94:** Indicated by value `02` in 3DS Requestor Authentication Indicator field

Recommendations:
- SCA for first transaction (3DS Requestor Challenge Indicator = `03`)
- SCA after Recurring Expiry date
- Best practice: use `99991231` for subscriptions with no end date

**Version 2.1:** Subsequent transactions go straight to authorization (no 3RI support).

**Version 2.2:** Subsequent transactions use 3RI payments with:
- Device Channel = `03` (3RI)
- 3RI Indicator = `01` (Recurring)
- 3DS Requestor Prior Transaction Authentication Data = DS Transaction ID of initial transaction
- ECI = `07`, AAV leading indicators `kO`/`kP`

### Adding Card-on-File

- **Requirement 149:** Issuer ACS must challenge a request to add Card-on-file regardless of payment/non-payment transaction type

### Mail Order / Telephone Order (MOTO)

In EMV 3DS version 2.2, 3RI Indicator = `08` (Mail Order) or `09` (Telephone Order). In authorization, MOTO uses DE61 SF4 = `2` or `3`.

### Use of Account Status Inquiry (ASI) in Recurring Payment

In recurring payment scenarios where authorization may not occur within seven days of authentication, Mastercard recommends sending an Account Status Inquiry (ASI; DE61 SF7 = `8`) from merchant/acquirer to issuer in authorization. ASI can carry authentication data (DS transaction ID, AAV, SLI). The first true authorization can also contain the same AAV. Subsequent authorizations shall not contain the same AAV.

## Privacy and Data Protection Matters

Key requirements for privacy, data protection, and information security:

- **Requirement 23:** Comply with all applicable Privacy, Data Protection, and Information Security Requirements (GDPR, e-Privacy Directive, GLBA, breach notification laws, PCIDSS, etc.)
- **Requirement 24:** Comply with all applicable requirements relating to collection, use, disclosure, transfer of Personal Data
- **Requirement 25:** All information processed by Identity Check is Confidential Information per Rule 3.10 of Mastercard Rules
- **Requirement 26:** Must rely on valid legal ground; obtain consent where required; inform Data Subjects of transfers to Mastercard in US
- **Requirement 27:** Customer must develop and implement appropriate procedures for handling requests by Data Subjects to exercise their Data Subject Rights with regard to Personal Data Processed by Customer or Mastercard for the service ("Data Subject Requests").
- **Requirement 28:** Where applicable, Customer must implement a process for allowing Data Subjects to withdraw their consent for the Processing of Personal Data and, to the extent applicable, for providing such opt-out requests to Mastercard without delay, as well as with respect to the implementation of any other choices that may be exercised by Data Subjects under the Customer's privacy notice and applicable Privacy, Data Protection, and Information Security Requirements.
- **Requirement 29:** Customer will be exclusively responsible for responding to any Data Subject Requests Mastercard or Customer may receive in the context of Mastercard Identity Check. Mastercard will inform Customer of any Data Subject Requests with respect to Personal Data that Mastercard or a Mastercard Sub-Processor received from that Customer's, and reasonably cooperate with that Customer in handling such request.
- **Requirement 30:** Customer is exclusively responsible for the accuracy, completeness, relevance and integrity of all Personal Data provided to Mastercard or to a Mastercard Sub-Processor.
- **Requirement 31:** Except to the extent prohibited by applicable legal, regulatory or law enforcement requirements, each of Mastercard and Customer shall promptly inform each other in writing if any competent authority, regulator or public authority of any jurisdiction requests disclosure of, or information about, the Personal Data that are Processed in connection with the Mastercard Identity Check program.
- **Requirement 32:** Each party shall, without limiting its rights under applicable law, cooperate with the other parties as reasonably necessary to comply with any direction or ruling made by such authorities.
- **Requirement 33:** Customer and Mastercard must develop, implement, maintain and adhere to a comprehensive written information security program that complies with all applicable Privacy, Data Protection, and Information Security Requirements.
- **Requirement 34:** Without limitation, their information security program shall include technical, physical, administrative and organizational safeguards designed to (1) ensure the security and confidentiality of Personal Data; (2) protect against any anticipated threats or hazards to the security and integrity of Personal Data; and (3) protect against any actual unauthorized Processing, destruction, loss, alteration, use, disclosure or acquisition of or access to any Personal Data ("Information Security Incident").
- **Requirement 35:** Customer and Mastercard must inform each other in writing in a commercially reasonable time frame, and in any event, no later than the time period required under applicable law, of any known Information Security Incident involving, in the case of Mastercard, any of Customer's cardholders' Personal Data processed for Identity Check, and in the case of Customer, any Personal Data processed through Identity Check.
- **Requirement 36:** Such notice shall describe, in reasonable detail, the nature of the Information Security Incident, the data elements involved, the identities of the affected individuals (if known), and the corrective action taken or to be taken to remedy the Information Security Incident.
- **Requirement 37:** Customer shall be solely responsible for any filings, communications, notices, press releases, or reports related to any Information Security Incident involving Personal Data processed by Customer or Mastercard in the context of the service.
- **Requirement 38:** Customer and Mastercard shall reasonably cooperate with each other in all matters relating to Information Security Incidents.
- **Requirement 39:** Transfer Personal Data outside collection country only per applicable requirements
- **Requirement 126:** Mastercard may use/disclose Personal Data per Rule 3.10 for fraud, security, risk management, and product development
- **Requirement 127:** Each Participant must comply with Privacy requirements when disclosing Personal Data to Mastercard

## Non-Payment Transactions

NPA flows support functions where there is no financial transaction but the requestor needs to validate a cardholder. Common use cases:
- Add card to a wallet
- White list verification
- Account creation without payment
- Tokenization

- **Requirement 95:** For version 2.1.0, all 3RI NPA transactions must be frictionless
- **Requirement 96:** NPA authentications shall not be submitted for authorization (except AAV Refresh)
- **Requirement 97:** No AAV generated for NPA transactions (except AAV Refresh)
- **Requirement 98:** ECI and Transaction Status Reason code shall be included in ARes and RReq for NPA

# Chapter 4: Liability Shift and Processing Matrix

## Liability Shift Rule Summary

Two types of liability shifts:

- **Merchant only (Attempts):** Only merchant participates in authentication. 3DS Server contacted DS but issuer range doesn't participate, cardholder not enrolled, ACS unreachable, or ACS responds with non-qualifying status.
- **Fully authenticated:** Both merchant and issuer participate; issuer ACS authenticated the cardholder and provided fully authenticated proof.

## Transaction Processing Matrix

The processing matrix shows flow of data elements through authentication, authorization, and clearing lifecycle.

Mastercard has enhanced edits for authorization and clearing data. Enhanced authorization edits downgrade SLI when AAV is not valid. Enhanced clearing rejects when authorization and clearing security levels are out of sync.

## Mastercard Identity Check Transaction Processing Requirements

### Multiversion Support

- **Requirement 144:** All ACSs and 3DS Servers must support the version they certify for plus every lower/previous active version

### PReq/PRes Processing

The PReq message requests information about Protocol Version(s) supported by ACSs and DS, and any 3DS Method URL. Two request types:
1. **Entire list request:** First-time cache load (no Serial Number). Recommended no more than once per 24 hours.
2. **Delta request:** Includes Serial Number from most recent PRes, returns only changes.

Card ranges included on PRes:
- All ranges enrolled in IDC
- All active Mastercard ranges not enrolled in IDC
- Token ranges
- Pay By Bank Account (PBA) card ranges

- **Requirement 153:** 3DS servers must use full card range data when determining eligibility (not just BIN)

### Mastercard DS Processing Requirements

- **Requirement 80:** ACS is not permitted to respond with ARes transaction status = `A`
- **Requirement 81:** Read timeout = 3000ms, connection timeout = 10000ms
- **Requirement 82:** All Merchants and 3DS servers must use PReq/PRes for version checking
- **Requirement 84:** ACS not permitted to respond with RReq status `A` or `C`
- **Requirement 99:** SPA2 AAV must be generated for all EMV 3DS Identity Check payment transactions
- **Requirement 140:** 3DS server shall submit all authentication messages to DS; shall not bypass DS
- **Requirement 145:** If cardholder not enrolled, ACS must respond with status = `N`, reason code = `13`
- **Requirement 147:** ACS shall respond with Transaction Status = `R` when authentication fails and authorization should not be attempted

### Authorization Requirements

- **Requirement 85:** All issuers must validate AAV at authorization (Mastercard service or self-validation)
- **Requirement 102:** DS transaction ID must be populated in authorization for all payment transactions
- **Requirement 103:** Program Protocol ID must be populated (`1` for 3DS 1.0, `2` for EMV 3DS)
- **Requirement 104:** Same AAV shall not be reused in multiple authorizations (except agent use case)
- **Requirement 118:** Authorization amount must be <= authentication amount (20% tolerance)
- **Requirement 129:** Authentication amount must use same currency as authorization
- **Requirement 148:** Merchants shall not submit to authorization if Transaction Status = `R`
- **Requirement 150:** Issuers must not systematically decline transactions with SLI = `211`
- **Requirement 151:** Issuers must have 90%+ approval rate for SLI = `212` transactions

### Clearing Requirements

- **Requirement 86:** Clearing messages must adhere to:
  - PDS 0052 (SLI) must match DE 48 SE42 of authorization
  - PDS 0185 (AAV) must match DE 48 SE43 of authorization
  - PDS 0186 (Program Protocol) must match DE 48 SE66 SF1 of authorization
  - PDS 0184 (DS Transaction ID) must match DE 48 SE66 SF2 of authorization

### Mastercard Identity Check Required Data Elements

**Authentication Request (AReq) key fields:**

| Data Element | Field Name | Requirement |
|-------------|-----------|-------------|
| 3DS Requestor ID | `threeDSRequestorID` | Requirement 105: Format 'DS defined prefix_3DS server defined ID' |
| 3DS Requestor Name | `threeDSRequestorName` | Requirement 107-109: Format '3DS Server name_requesting entity' |
| 3DS Server Operator ID | `threeDSServerOperatorID` | Requirement 110: Required by DS |
| Card/Token Expiry Date | `cardExpiryDate` | Requirement 111: Required by DS |
| Merchant Name | `merchantName` | Requirement 112: Must match name registered with DS |
| Message Category | `messageCategory` | Standard EMV values plus `80` |
| Message Extension | `messageExtension` | Required for specific Mastercard offerings |

**Authentication Response (ARes) key fields:**

| Data Element | Field Name | Requirement |
|-------------|-----------|-------------|
| ACS Operator ID | `acsOperatorID` | Requirement 113: Required by DS |
| ECI | `eci` | Requirement 114: Required for ARes and RReq, all transaction statuses |
| Transaction Status Reason | `transStatusReason` | Requirement 115: Required for NPA; required if status = N or U |

**Results Request (RReq):**

| Data Element | Field Name | Requirement |
|-------------|-----------|-------------|
| Authentication Type | `authenticationType` | DS will not allow standard EMV value of `01` |
| Transaction Status Reason | `transStatusReason` | Requirement 116: Required for NPA if status = N or U |

# Chapter 5: Identity Check Regional Program Requirements - EU

## Privacy and Data Protection - Europe

This section applies to Processing of Personal Data of Data Subjects subject to EU Data Protection Law in the context of the Mastercard Identity Check Program.

**Definitions:**

- "EU Data Protection Law" - GDPR 2016/679, e-Privacy Directive 2002/58/EC, national implementations, Swiss/Monaco/UK data protection acts
- "Europe" - EEA countries (Austria, Belgium, Bulgaria, Croatia, Cyprus, Czech Republic, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Iceland, Ireland, Italy, Latvia, Liechtenstein, Lithuania, Luxembourg, Malta, Netherlands, Norway, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, Sweden, UK)
- "GDPR" - EU General Data Protection Regulation 2016/679
- "Mastercard BCRs" - Mastercard Binding Corporate Rules approved by EEA data protection authorities
- "Personal Data Breach" - breach of security leading to unauthorized destruction, loss, alteration, disclosure of, or access to Personal Data

**Roles of the Parties:**

- Mastercard is Controller for building authentication and fraud models
- Participating Merchants and Issuers are Controllers; Mastercard is Processor for applying models to authentication requests
- Participating 3DS Service Providers act as Processors of Issuers/Acquirers
- Participating Acquirers act as Processors of merchants

**Obligations of Participants (as Controllers):**

- Give only lawful instructions to Mastercard as Processor
- Rely on valid legal ground for each Processing activity
- Provide appropriate notice to Data Subjects regarding Processing, existence of Processors outside Europe, and Mastercard BCRs
- Inform Mastercard of Data Subject Rights requests; respond in consultation with Mastercard
- Comply with automated decision-making requirements

**Obligations of Mastercard (as Processor):**

- Comply with Mastercard BCRs
- Process only per Participant's lawful written instructions
- Inform Participant if instructions infringe EU Data Protection Law
- Cooperate to fulfill compliance obligations, Data Subject Rights, breach notifications, and DPIAs
- On termination: delete, anonymize, or return all Personal Data

**Data Transfers:** Personal Data may be transferred outside Europe in accordance with EU Data Protection Law and Mastercard BCRs.

**Data Disclosures:** Only in accordance with EU Data Protection Law. Sub-Processing requires binding Sub-Processors to Mastercard BCRs or equivalent contractual obligations.

**Audit:** Regular audits for compliance. Mastercard provides summary audit reports. External independent auditor may be engaged if needed.

**Applicable Law:** Belgian law; Courts of Brussels.

## Revised Payment Service Directive (PSD2) Requirements

### Strong Customer Authentication

SCA increases security by requiring two-factor authentication. Factors: knowledge, possession, or inherence.

- **Requirement 117:** SCA shall be required according to PSD2 requirements
- **Requirement 130:** 3DS Requestor Challenge Indicator must always be filled by merchant

### Soft Decline or Decline as SCA Required

Issuer may decline and indicate SCA required by returning response code `65` (RC65 - Exceeds withdrawal count limit) in DE39.

### PSD2 SCA Exemptions and Maestro

From PSD2 RTS effective date:
- **Requirement 131:** Merchants wanting Maestro transactions without SCA need an RTS regulated exemption
- **Requirement 132:** Merchants leveraging Acquirer SCA exemptions must follow same specifications for Mastercard and Maestro

### Dynamic Linking

Merchant name and authentication amount shall be shown to cardholder during authentication on both merchant page and authentication page.

- Global requirement on transaction amount: Requirement 118
- Authorization amount tolerance: +20% of authentication amount

### Acquirer Strong Consumer Authentication (SCA) Exemption

Three options for providing exemption information to issuer:

| Option | Description | Benefits |
|--------|-------------|----------|
| 1 | EMV 3DS Authentication with SCA exemption fields, followed by Authorization | Highest approval rate |
| 2 | Identity Check Insights (message category = 80), followed by Authorization | Intermediate option |
| 3 | No EMV 3DS, straight to Authorization | Least preferred, lowest approval |

### Low-Value Payments and Management of Counters

Low value = <= 30 euros. SCA required after:
- 5 consecutive transactions without SCA
- 100 euros cumulative without SCA

LVP exemption indicated by 3DS Requestor Challenge Indicator = `05` and DE48 SE22 SF1 = `04`.

### Merchant Fraud Rate

For European requirements, refer to Authentication Express Program Guide.

### Secure Corporate Payments Exemptions

Indicated via Mastercard Message Extension field `secureCorporatePayment` = `Y`. Authorization: DE48 SE22 SF1 = `06`.

### Merchant Whitelisting

PSD2 Article 13 applies. Whitelisting exempts from SCA for any amount regardless of fraud rates.

### Recurring Payments/MITs

- **Requirement 133:** First transaction SCA must use 3DS Requestor Challenge Indicator = `04` (Mandate)
- **Requirement 134:** In EEA, 3DS Requestor Prior Transaction data must contain all nines for initial recurring authentication

### Mastercard Services in Support of PSD2 RTS

**Authentication Express (Europe):** Allows issuers to delegate SCA to authenticators (Device, Wallet or Merchant) without bilateral agreements.

# Appendix A: Mastercard Authentication Best Practices

## Definition of Strong Authentication

Strong authentication requires at least two of three factors:

1. **Knowledge** - something only the user knows (e.g., passcode or PIN)
2. **Possession** - something only the user possesses (e.g., mobile phone or token)
3. **Inherence** - something the user is (e.g., fingerprint, face, voice, or iris)

Factors must be:
- Mutually independent (breach of one does not compromise the other)
- Non-reusable and non-replicable (except for inherence)
- Not capable of being stolen through the internet

### Factor 1: Knowledge

Must permit at least 10,000 different possible equally probable responses. Minimum six digits for PIN. Static password entered on browser does not meet requirements - must be entered on separate device or used to open an application that generates OTP.

Not acceptable: Secret questions, card details (last four PAN digits, expiry, CVC2).

### Factor 2: Possession

Must not be intended for sharing by multiple persons. Must not be easily physically replicable. May include multiple devices owned by a single person.

### Factor 3: Inherence

Must protect against inanimate replicas. Frequency of identical biological characteristic should not be greater than 1 in 10,000. Protection level at least similar to a four-digit PIN.

## Best Practices for Enhancing Consumer Experience

- Provide solutions for each customer segment
- Consider if strong authentication can meet all customer communication security needs
- Keep profile of all devices used by each consumer
- Incorporate geo-location as criteria
- Use Risk-Based Authentication to reduce abandonment (typically only 10% or less require challenge)
- Use biometrics to improve consumer experience
- Enroll and activate cardholders before first online payment
- Monitor authentication process and contact cardholders after abandonment

# Appendix B: Branding Guidelines

The Mastercard Identity Check Identifier must be used by participating issuers and merchants, displayed on websites. May also be used in print and internet marketing collateral. Access guidelines via Mastercard Brand Center.

# Appendix C: Digital Transaction Insights

## Risk Levels 0-9

Risk level values 0-9; 0 = lowest risk, 9 = highest risk. Derived from Mastercard Smart Authentication model leveraging:

- Short-term PAN velocities and ratios (minutes, hours, days, weeks)
- Long-term PAN variables and ratios (months, years)

## Reason Codes

Hierarchical approach classifying model variables into entities (cardholder/payer, merchant/payee, environment):

| Code | Name | Description |
|------|------|-------------|
| A | Risk Event - Suspicious Account Activity | Suspicious activity detected with cardholder's account |
| B | Risk Event - Unknown Device/Account Relationship | No established relationship between device and account |
| C | Risk Event - Device/Profile associated with fraud | Device or profile associated with fraud event |
| D | Risk Event - Recent High Risk Change | High risk change to device or profile |
| E | Risk Event - Recent Change | Recent change to device or profile |
| F | Risk Event - PAN associated with fraud | Fraud detected associated with PAN |
| G | New Account or Insufficient Data | Cardholder new or insufficient data |
| H | Merchant fraud risk high | Merchant submitting transactions with high fraud rate |
| I | Merchant fraud risk low | Merchant with higher than average fraud rate |
| J | Good/Known IP | Trusted IP address |
| K | Cardholder: Billing address established | Positive billing address association |
| L | Cardholder: Email address established | Positive email association |
| M | Cardholder: Phone number established | Positive phone number association |
| N | Cardholder: Shipping address established | Positive shipping address association |
| O | Cardholder: PAN behavior high trust | High trust based on historical PAN behavior |
| P | Environment: Device known | Device seen before |
| Q | Environment: Account established on Device | Account authenticated on device |
| R | Environment: Trusted session | No MITM/bot/suspicious activity |
| S | Multiple Cardholder anchors established | Multiple cardholder category anchors |
| T | Multiple Merchant/Acquirer anchors established | Multiple merchant category anchors |
| U | Multiple Environment anchors established | Multiple environment category anchors |
| V | Co-occurring: Cardholder + Merchant link | Linkages across cardholder and merchant |
| W | Co-occurring: Cardholder + Environment link | Linkages across cardholder and environment |
| X | Co-occurring: Merchant + Environment link | Linkages across merchant and environment |
| Y | All three categories established | Linkages across all categories |
| Z | Most trusted | Reserved for Future Use |

# Appendix D: Merchant Data Message Extension

```json
{
  "messageExtension": [{
    "name": "Merchant Data",
    "id": "A000000004-merchantData",
    "criticalityIndicator": false,
    "data": {
      "A000000004-merchantData": {
        "scaExemptions": "05",
        "merchantFraudRate": "1",
        "acquirerCountryCode": "050",
        "secureCorporatePayment": "Y"
      }
    }
  }]
}
```

**Field Validations:**

| Field | Validations |
|-------|------------|
| `scaExemptions` | Optional. Version 2.1 only (dropped in 2.2). Numeric, 2 bytes. Values: `05`, `06`, `07` |
| `merchantFraudRate` | Optional. Both versions. Numeric, max 2 bytes. Values: `1`-`5` |
| `acquirerCountryCode` | Optional. Both versions. Numeric, 3 bytes. Any ISO country code |
| `secureCorporatePayment` | Optional. Both versions. Alphabetic, 1 byte. Values: `Y`, `N` |

# Appendix E: ACS Data Message Extension

```json
{
  "messageExtension": [{
    "name": "ACS Data",
    "id": "A000000004-acsData",
    "criticalityIndicator": false,
    "data": {
      "A000000004-acsData": {
        "whitelistStatus": "Y"
      }
    }
  }]
}
```

**Field Validations:**

| Field | Validations |
|-------|------------|
| `whitelistStatus` | Optional. Version 2.1 only (dropped in 2.2). Alphabetic, 1 byte. Values: Y, N, E, P, R, U |

# Appendix F: Payment Transaction Flow (Version 2.1 and 2.2)

Payment transaction flows for both versions 2.1 and 2.2 of EMV 3DS follow the standard 3-domain model with AReq/ARes for frictionless and CReq/CRes/RReq/RRes for challenge flows.

# Appendix G: Non-Payment Transaction Flow (Version 2.1 and 2.2)

Non-Payment transaction flows follow the same 3-domain model as payment flows but with Message Category = `02` (NPA) and no financial authorization.

# Appendix H: BIN Table Resource

The BIN Table Resource provides a list of active and valid issuing account ranges to help merchants and service providers successfully accept Mastercard transactions.

Key parameters:
- Authorization Only - identifies private label/prepaid cards
- Issuing Country Code - assists in e-commerce fraud management
- Local Use - identifies whether cards may be used outside country of issuance
- Brand Product Code - identifies Mastercard accepted brands
- Series 2 BINs - ranges beginning with "2"

Available at: https://developer.mastercard.com/product/bin-table-resource

# Appendix I: Identity Check Insights - Sample Responses

## Sample Success Response

```json
{
  "messageVersion": "2.1.0",
  "messageType": "ARes",
  "acsTransID": "3321de0d-0549-412a-9e1e-455a76a59053",
  "acsReferenceNumber": "EMVCoTrackUpto32EMVCoTrackUpto32",
  "dsReferenceNumber": "EMVCoTrackUpto32EMVCoTrackUpto32",
  "dsTransID": "3321de0d-0549-412a-9e1e-455a76a59053",
  "threeDSServerTransID": "0ea20865-b0df-44d1-9fda-10e6d07fc996",
  "transStatusReason": "80",
  "transStatus": "U",
  "sdkTransID": "d12345e0-67f3-23e5-a151-feff891cdc9f",
  "eci": "04"
}
```

## Sample Failed Response

```json
{
  "messageVersion": "2.1.0",
  "messageType": "ARes",
  "messageExtension": [{
    "name": "MAIQ response",
    "id": "A000000004-maiqRes",
    "criticalityIndicator": false,
    "data": {"A000000004-maiqRes": {"status": "fail"}}
  }],
  "acsTransID": "ae474c45-eaa5-4902-98d4-3364e9dbaebf",
  "acsReferenceNumber": "EMVCoTrackUpto32EMVCoTrackUpto32",
  "dsReferenceNumber": "EMVCoTrackUpto32EMVCoTrackUpto32",
  "dsTransID": "ae474c45-eaa5-4902-98d4-3364e9dbaebf",
  "threeDSServerTransID": "00060000-94f1-4583-8ea4-c4970b1b4409",
  "transStatusReason": "80",
  "transStatus": "U",
  "sdkTransID": "d12345e0-67f3-23e5-a151-feff891cdc9f"
}
```

# Appendix J: Regular E-commerce Payment Transaction - Authorization Data Elements

Key fields recommended for authorization message for a regular e-commerce payment transaction. R=Required, O=Optional, C=Conditional.

| Authentication Source | Data Element | Inclusion | Value |
|----------------------|--------------|-----------|-------|
| - | DE 3 SF1 (Cardholder Transaction Type Code) | R | `00` (Purchase) |
| `purchaseAmount` | DE 4 (Amount, Transaction) | R | Purchase Amount |
| - | DE 22 SF1 (POS Terminal PAN Entry Mode) | R | `81` (PAN entry via e-commerce) or `10` (Credential on File) |
| - | DE 48 TCC (Transaction Category Code) | R | P/T/U/X |
| 3DS Requestor Auth Indicator = `02` or Challenge Indicator = `05`/`07` | DE 48 SE22 SF1 (Low Risk Merchant indicator) | C* | `01` MIT, `02` Acquirer Low-Fraud/TRA, `03` Recurring, `04` Low-Value, `05` SCA Delegation |
| ECI from ARes | DE 48 SE42 (Electronic Commerce SLI) | R | Position 1=`2` (Channel), Position 2=`1` (e-commerce), Position 3=ECI from ARes |
| AAV from ARes | DE 48 SE43 (Universal Cardholder Authentication) | C | Required for all statuses except N, R, C |
| DS Transaction ID | DE 48 SE66 SF1 (Program Protocol) | R | `1` (3DS 1.0) or `2` (EMV 3DS) |
| DS Transaction ID | DE 48 SE66 SF2 (DS Transaction ID) | R | Value from ARes |
| - | DE 48 SE82 (Address Verification Service) | O | - |
| - | DE 48 SE92 (CVC 2 Value) | O | - |
| - | DE 61 SF1 (POS Terminal Location) | R | `1` (Unattended terminal) or `2` (No terminal) |
| - | DE 61 SF3 (POS Terminal Location) | R | `2` (Off premises) or `3` (No terminal) |
| - | DE 61 SF4 (POS Cardholder Presence) | R | `5` (Electronic order) |
| - | DE 61 SF5 (POS Card Presence) | R | `1` (Card not present) |
| - | DE 61 SF6 (Card Capture Capabilities) | R | `0` (No capture capability) |
| - | DE 61 SF7 (POS Transaction Status) | R | `0` (Normal request) |
| - | DE 61 SF8 (POS Transaction Security) | R | `0` (No security concern) |
| - | DE 61 SF10 (CAT level) | R | `6` (Electronic commerce) |
| - | DE 61 SF11 (Card Data Terminal Input Capability) | R | `0`/`1`/`6` (key entry) |
| - | DE 61 SF13 (POS Country Code) | R | ISO Country Code |
| - | DE 61 SF14 (POS Postal Code) | R | Merchant postal code |

*C = Required only for Europe; Optional globally.

# Appendix K: Recurring Payment Transaction - Authorization Data Elements

Key fields for recurring payment authorization. Two columns distinguish initial vs. subsequent recurring.

| Authentication Source | Data Element | Inclusion | Initial Recurring | Subsequent Recurring |
|----------------------|--------------|-----------|-------------------|---------------------|
| - | DE 3 SF1 (Transaction Type) | R | `00` (Purchase) | `00` (Purchase) |
| `purchaseAmount` | DE 4 (Amount) | R | Purchase Amount | Purchase Amount |
| - | DE 22 SF1 (PAN Entry Mode) | R | `81` (e-commerce) or `10` (CoF) | `10` (Credential on File) |
| - | DE 48 TCC | R | P/T/U/X | P/T/U/X |
| - | DE 48 SE22 SF1 | C* | `03` (Recurring Payment) | `01`-`05` (per exemption type) |
| ECI from ARes | DE 48 SE42 (SLI) | R | Pos1=`2`, Pos2=`1`, Pos3=ECI | Pos1=`2`, Pos2=`1`, Pos3=ECI |
| AAV from ARes | DE 48 SE43 (UCAF) | C | Authentication Value | Authentication Value |
| - | DE 48 SE63 (Trace Id) | C | Not Applicable | Trace Id of Initial Transaction |
| DS Transaction ID | DE 48 SE66 SF1 (Program Protocol) | R | `1` or `2` | `1` or `2` |
| DS Transaction ID | DE 48 SE66 SF2 (DS Transaction ID) | R | Value from ARes | Value from ARes |
| - | DE 61 SF1 (Terminal Location) | R | `1`/`2` | `1`/`2` |
| - | DE 61 SF3 (POS Terminal Location) | R | `2`/`3` | `2`/`3` |
| - | DE 61 SF4 (Cardholder Presence) | R | `5` (Electronic order) | `4` (Standing order/recurring) |
| - | DE 61 SF5 (Card Presence) | R | `1` (Not present) | `1` (Not present) |
| - | DE 61 SF7 (Transaction Status) | R | `0` (Normal) | `0` (Normal) |
| - | DE 61 SF8 (Transaction Security) | R | `0` (No concern) | `0` (No concern) |
| - | DE 61 SF10 (CAT level) | R | `6` (E-commerce) | `6` or `0` |
| - | DE 61 SF11 (Input Capability) | R | `0`/`1`/`6` | `6` (Key entry) |
| - | DE 61 SF13 (Country Code) | R | ISO Country Code | ISO Country Code |
| - | DE 61 SF14 (Postal Code) | R | Merchant postal code | Merchant postal code |

*C = Required for Europe if authentication fields used; Optional globally.

> NOTE: For subsequent recurring, DE 61 SF4 value `4` (Standing order/recurring transactions) is the recommended value globally. Value `4` allowed for Europe Region as of 14 September 2019.

> NOTE: Trace ID format for subsequent recurring: Positions 1-3 = "MCC", Positions 4-9 = "999999", Positions 10-13 = "1231", Positions 14-15 = blank.

# Appendix L: Transaction Status, SLI, and Liability Mapping

Maps payment scenarios with associated Transaction Status, ECI, SLI, SPA 2 AAV Leading Indicators and Transaction Liability. Refer to the Processing Matrix spreadsheet for complete details.

# Appendix M: 3RI Payment Transaction Flow

3RI Payment Transaction flow for Version 2.2 of EMV 3DS (not available for version 2.1) supports recurring and non-recurring merchant-initiated transactions.

# Appendix N: Mastercard Identity Check Insights Transaction Flow

The Identity Check Insights transaction flow depicts both positive and negative scenarios where merchants send data through EMV 3DS rails (Message Category = `80`) to generate authentication insights without triggering cardholder challenge.

# Appendix O: Security Measures

Minimum security measures required:

1. **Physical Access Control** - prevent unauthorized physical access to systems
2. **Virtual Access Control** - prevent unauthorized system use (authentication, auto-blocking, monitoring)
3. **Data Access Control** - ensure access only per rights (policies, roles, logging)
4. **Disclosure Control** - prevent unauthorized read/copy/modify during transmission (tunneling, logging, transport security)
5. **Entry Control** - monitor data entry/changes/removal (audit trails)
6. **Control of Instructions** - ensure processing per Controller instructions
7. **Availability Control** - protect against accidental destruction/loss (backup, RAID, UPS, disaster recovery)
8. **Separation Control** - ensure data for different purposes processed separately (database separation, segregation of functions)

# Appendix P: Acronyms

| Acronym | Definition |
|---------|-----------|
| 3DS | Three Domain Secure |
| 3RI | 3DS Requestor Initiated (Non-payment and Payment) |
| AAV | Accountholder Authentication Value |
| ABU | Automatic Billing Updater |
| ACS | Access Control Server |
| AuthE | Authentication |
| AuthO | Authorization |
| B2B | Business-to-Business |
| AReq | Authentication Request |
| ARes | Authentication Response |
| BAU | Business as Usual |
| BIN | Bank Identification Number |
| CAT | Cardholder-Activated Terminal |
| CDCVM | Consumer Device Cardholder Verification Method |
| CIS | Customer Interface Specifications |
| CIT | Cardholder/Consumer Initiated Transaction |
| CNP | Card Not Present |
| COF | Card-On-File |
| CReq | Challenge Request |
| CRes | Challenge Response |
| CVM | Cardholder Verification Method |
| DS | Directory Server |
| DTI | Digital Transaction Insights |
| EBA | European Banking Authority |
| ECI | Electronic Commerce Indicator |
| EEA | European Economic Area |
| EMV | Europay Mastercard VISA |
| GDS | Global Distribution System |
| GDPR | General Data Protection Regulation |
| ICA | Interbank Card Association |
| IPM | Integrated Product Messages |
| KBA | Knowledge-Based Authentication |
| KPI | Key Performance Indicator |
| LVP | Low-Value Payments |
| MCC | Merchant Category Code |
| MIT | Merchant-Initiated Transactions |
| MLRMP | Maestro Low Merchant Risk Program |
| MOTO | Mail Order Telephone Order |
| MPE | Member Parameter Extract |
| MRPP | Maestro Recurring Payment Program |
| MUPP | Maestro Utility Payment Program |
| OBS | On-Behalf Service |
| OOB | Out Of Band |
| OTP | One Time Password |
| PReq | Preparation Request |
| PRes | Preparation Response |
| PSD | Payment Services Directive |
| PSP | Payment Service Provider |
| PwBA | Pay with Bank Account |
| RBA | Risk-Based Authentication |
| RReq | Results Request |
| RRes | Results Response |
| RTS | Regulatory Technical Standards |
| SAFE | System to Avoid Fraud Effectively |
| SCA | Strong Customer Authentication |
| SLI | Security Level Indicator |
| SPA | Secure Payment Application |
| TCC | Transaction Category Code |
| TRA | Transaction Risk Analysis |
| TXN | Transaction |
| UCAF | Universal Cardholder Authentication Field |
| UI | User Interface |
| UX | User Experience |
| VCN | Virtual Card Number |
