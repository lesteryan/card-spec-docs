---
title: "EMVCo Tokenisation Webinar 2015"
date: "2015"
publisher: "EMVCo"
topic: "Tokenization webinar: token architecture, provisioning flow, domain controls, industry Q&A"
---

# EMVCo Tokenisation Webinar 2015

Smart Card Alliance and EMVCo Webinar, November 4, 2015.

Presenters:
- Randy Vanderhoof, Executive Director, Smart Card Alliance & EMV Migration Forum
- Clinton Allen, American Express, Chair of EMVCo Tokenisation Working Group

## Tokenization as a Layered Security Approach

### Technologies to Mitigate Fraud

- **EMV chip technology**: Use of chip cards/devices and POS chip acceptance devices that comply with the global EMV specification
- **Encryption**: Encryption of cardholder primary account number (PAN) and/or transaction data while at rest and/or in transit
- **Tokenization**: Replacement of a card's PAN with an alternative card number that is used in the transaction process

### Tokenization Fundamentals

- Tokens vary in format and in methodology for generation
- Tokens may be merchant- or channel-specific and single or multi-use
- If compromised or stolen, tokens reduce the impact of fraud since they have no value outside a specific merchant or acceptance channel

### Types of Tokens

- **Acquirer Tokens**: Created within the closed environment of the merchant and acquirer; removes sensitive account data from the merchant environment; provides protection for data at rest and in transit between the merchant and acquirer
- **Payment Tokens**: Created by token service provider on behalf of the token requestor to substitute for a PAN during the entire transaction process; provides protection from transaction initiation until de-tokenization
- **Issuer Tokens**: Created by issuers to serve as "virtual card numbers"

### Use Cases

- **Mobile Contactless Transactions**: Tokens stored in mobile device and used at contactless terminals
- **Mobile Remote Payment Transactions**: Tokens stored in mobile device and used for in-app or e-commerce transactions
- **E-commerce / Card-on-File Merchants**: Tokens replace stored customer PANs
- **Other**: Tokens used by merchants for related applications (e.g., loyalty or returns)

### What Tokenization Solves

- **Security**: Distributed copies of PANs is a security problem; one PAN across multiple technologies reduces the value of the more secure technologies
- **User Experience**: Customers don't want to do data entry; card replacement has become a major pain point

### EMV + Tokenization Security Layers

| Threat | Card-Present (EMV + Token) | Card-Not-Present (Token) |
|--------|---------------------------|--------------------------|
| Counterfeit cards | EMV chip: unique cryptogram replaces static data | Not applicable |
| Lost/stolen cards | EMV chip + PIN: cryptogram plus PIN for stronger CVM | Not applicable |
| Prevention of stolen data re-use | Mobile token: specific/limited-use token replacement | Tokenization: specific/limited-use token replacement |
| Theft of data at rest | Mobile token: specific/limited-use token replacement | Tokenization: specific/limited-use token replacement |
| Theft of data in transit | Mobile token: specific/limited-use token replacement | Tokenization: specific/limited-use token replacement |

### Layered Approach Best Practices

- Complete migration to EMV chip cards with dynamic authentication data in the card-present environment
- Protect data-at-rest and data-in-transit through the payment process in both card-present and card-not-present environments with tokenization and encryption
- Remove sensitive payment data present across multiple domains and isolate where and when tokens are used
- Wrap entire transaction environment in secure IT best practices

## EMV Payment Tokenisation Technical Framework

### Overview of EMV Payment Tokens

EMV Payment Tokens further enhance security of digital payments and simplify purchase experience when shopping on mobile, computers or other smart devices.

Key properties:
- Replaces a traditional PAN with a unique EMV Payment Token
- Restricts the use of an EMV Payment Token by device, merchant, transaction type or channel

Fraud reduction mechanisms:
- EMV Payment Tokens are limited to a specific acceptance domain
- EMV Payment Tokens can be unlinked from PAN as required
- Merchants that accept EMV Payment Tokenised transactions will not have access to full PAN

### Evolution: Non-Payment vs. Payment Tokens

- **Non-payment tokens**: Generally used to protect data at rest in a specific environment; replace a PAN typically after payment has occurred; a data protection measure but not designed as a replacement for the PAN
- **EMV Payment Tokenisation**: An interoperable framework that works throughout the payments ecosystem

### EMV Payment Token Activity Models

| Model | Description |
|-------|-------------|
| Card-on-File Merchant | Merchant uses Payment Tokens in lieu of PANs in card-on-file database |
| Digital Wallet | Branded Digital Wallet presents "Pay with Wallet" in front of card-on-file |
| QR and Bar Code | QR or Bar Code supplier puts a barcode in front of card-on-file |
| NFC | Payment Tokens in NFC device |
| EMV Chip Card | Payment Tokens in EMV chip device |

### Role of EMVCo

**EMVCo Does:**
- Develop specifications that support secure and globally interoperable transactions (Version 1 published March 2014)
- Enhance the specifications based on industry feedback
- Maintain relationships with vendors/service providers
- Collaborate with other industry bodies (PCI DSS, ISO, etc.)

**EMVCo Does NOT:**
- Develop EMV Payment Token solutions or services
- Implement EMV Payment Token solutions or services
- Maintain ecosystem implementation and governance requirements
- Mandate, incentivise or shape policies for EMV Payment Token solutions

### Complementary to EMV

- EMV allows secure authentication of payment applications
- EMV Payment Tokenisation protects against misuse in other domains/channels and can be used with EMV cards and NFC devices

## EMV Payment Token Technical Details

### Token Format Requirements

EMV Payment Tokens will:
- Not collide or conflict with an actual card issuer assigned PAN
- Pass basic validation rules of an account number, while reinforcing interoperability
- Be mapped and associated with an underlying PAN by the entity that generates it
- Be accepted, processed and routed by entities within the ecosystem (merchants, acquirers, payment processors, payment networks, card issuers)
- Be a 13 to 19 digit numerical value that conforms to the account number rules of an ISO message (like-to-like formatting)

### Token Attributes

- Global and multi-channel
- Interoperable with BIN enabled payments
- Bound, mapped or affiliated with underlying credential
- Distinct and identifiable in systems
- Able to be passed through or routed by existing ecosystem players
- Compatible with current payment technologies (web, NFC, POS standards, ISO 8583)
- Capable of supporting future payment channel technologies (QR code, etc.)
- Deployable as static or dynamic (limited use, time limits)
- Able to support authentication by different entities and types (card issuer, wallet, merchant, etc.)
- Supports all regulatory obligations (e.g. routing decisions)

### Entity Participation

| Entity | Category | Description |
|--------|----------|-------------|
| Cardholder | Current | Consumer enrolled card issuer / payment network |
| Card Acceptor | Current | Merchant enrolled acquirer / payment network |
| Card Issuer | Current | Financial institution / processor |
| Acquirer | Current | Financial institution / processor |
| Payment Network | Current | Card payment network / processor |
| Token Requestor | New | Enrolled entity requesting EMV Payment Tokens |
| Token Service Provider | New | Authorised entity providing EMV Payment Tokens |

### BIN/PAN Utilisation Principles

- EMV Payment Token BINs/PAN ranges require mapping to base/core credentials
- EMV Payment Token BINs/PAN ranges must reflect product attributes (e.g. debit, signature)
- New BINs/PAN ranges may be introduced at payment network level for EMV Payment Token use
- Current BINs/PAN ranges may be reallocated at a card issuer level for EMV Payment Token use
- Token service providers (TSPs) will store and manage EMV Payment Token BINs/PAN ranges
- TSPs may be managed by a card issuer, payment network or authorised 3rd party

### Token Related Data Elements

| Data Element | Description |
|--------------|-------------|
| EMV Payment Token | Format preserving, looks like a PAN, guaranteed not to overlap |
| Token expiry date | Identical format, may be same value or different from PAN expiry date |
| Token requestor ID | Included in some transaction types |
| Token cryptogram | Included in some transaction types |
| Token assurance level | Provided to card issuer from TSP |
| Token assurance data | Provided to card issuer from TSP |
| Token request indicator | Used during identification and verification only |

### Identification and Verification (ID&V)

ID&V of the consumer and card credentials during EMV Payment Token issuance is critical for increasing trust, particularly in card-not-present environments.

Principles:
- Card issuers provide the highest level of ID&V
- Other parties may provide ID&V services on behalf of card issuers
- Token requestors increasingly have robust ID&V capabilities
- A good ID&V program supports multiple levels of assurance (multi-party)
- Card issuers and payment networks may assign or adjust risk/authorisation metrics based on token assurance levels and performance over time

## Transaction Flows

### Token Request Flow

1. Token requestor sends a cardholder PAN to the TSP (a request)
2. As part of the token request process, the TSP alerts the card issuer that ID&V is needed
3. Card issuer (or TSP on issuer's behalf) performs ID&V and passes results to the token vault (binding)
4. TSP passes the registered EMV Payment Token to the token requestor

```
Token Requestor --[PAN/Token Request]--> TSP --[ID&V]--> Card Issuer
Token Requestor <--[EMV Payment Token]-- TSP <--[ID&V Result]-- Card Issuer
```

### Authorisation Processing Flow

1. Cardholder initiates a purchase with a payment instrument (EMV Payment Token)
2. EMV Payment Token flows through the merchant and acquirer as if it were a PAN
3. Payment token is de-tokenised into a PAN by the TSP; card issuer makes authorisation decision and returns PAN to TSP
4. TSP re-tokenises the PAN and the authorisation response flows back through the acquirer to the merchant

```
Cardholder -> Merchant -> Acquirer -> Payment Network -> TSP (de-tokenise) -> Issuer
Cardholder <- Merchant <- Acquirer <- Payment Network <- TSP (re-tokenise) <- Issuer
```

## Industry Feedback and Evolution

### Common Feedback and Questions

- There is flexibility designed in the specification that allows entities to innovate beyond current payment acceptance methods and to not prevent interoperability amongst traditional and emerging solutions
- PCI SSC's/ANSI's current efforts on tokens do not conflict with EMV Payment Tokenisation; they are complementary. EMVCo TWG is working with PCI SSC to explore data security standards for TSPs
- TSPs must have authorised access to issue EMV Payment Tokens from actual BINs. These can be payment networks, card issuers, or third party providers acting on behalf of a card issuer or payment network. TSPs are responsible for their own interfaces and vault
- Token assurance levels can be used by card issuers for fraud risk scoring and enriches the data currently available for ID&V and authorisation
- EMV Payment Tokens may be deployed on EMV chip cards to help prevent account misuse

### TSP Registration and Listing Programme

EMVCo TSP Code Registration process (nearing finalisation as of Nov 2015):

Timeline:
1. Nov 2014: TWG reviewed certification areas with EMVCo Associates
2. Based on feedback, determined to focus on a registration and listing programme
3. Three areas defined: registration, renewal, and listing management
4. Registered TSPs receive a 3-digit TSP code from EMVCo
5. Process defined late 2015, operational readiness thereafter

Token Requestor ID format:
```
[3-digit TSP Code][8-digit Unique Identifier]
Example: 619-12876543
```

### Payment Account Reference (PAR)

With EMV Payment Tokenisation, acquirers and merchants are unable to link transactions performed using EMV Payment Tokens to those performed using underlying PANs.

Interim needs for full or partial PAN:
- Pre-authorisation fraud checks
- Anti-money laundering checks
- Other merchant operations (receipt-less returns, transit ticketing)

The specification v1.0 recognises this need (heading 2.1) but states merchants must not get full PAN data back in authorisation response messages. PAR is proposed as the long-term PAN replacement.

#### PAR Characteristics

- Not 16 digits in length (too easily confused with PAN), but consistent length across all network entities
- Actual method of generation by network entity does not need to be consistent
- Can be read at the terminal before the transaction where practical
- Should not force hardware terminal upgrades

#### PAR Principles

- Must be unique across and within network entities
- Must be unique to the PAN, not the cardholder
- Must exist outside of the TSP environment and not create a dependency on it
- Cannot be reverse engineered to obtain the PAN
- Provide consistent definition for use within the acceptance community

#### PAR Format

Fixed 27 characters, uppercase Roman alphanumeric (2 + 25):
```
[2-char Network Identifier (assigned by EMVCo)][25-char unique value per PAN]
Example: Q1Z28RKA1EBL470G9XYG90R5D3E
```

ISO field assignments:
- EMV personalisation: Tag '9F24'
- ISO 8583 (1987): Field 56
- ISO 8583 (1998): Field 112
- ISO 8583 (2003): Field 51

## Industry Engagement Timeline

| Phase | Period | Activities |
|-------|--------|------------|
| DEFINE | Oct-Dec 2013 | Define payment token ecosystem, new actors, definitions/interoperable data elements; task force scope defined |
| REFINE & RELEASE | Jan-Mar 2014 | Refine Token Assurance Data, ISO data fields, use cases; v1.0 spec framework released March 11, 2014 |
| FEEDBACK | Mar 2014 - Sep 2015 | UK Cards Association, PCI SSC, Advisors meetings, NGTF, PST, US Fed Reserve MPIW, Associates workshops, TA face-to-face sessions |

## Roadmap (as of Nov 2015)

- **Q1-4 2015**: Ongoing industry engagement (regional payments bodies, global standards bodies, merchants, processors, issuers, acquirers, payment innovators)
- **Q4 2015**: TSP registration and listing programme; ongoing work with PCI SSC for TSP security requirements
- **Dec 2015**: PAR Special Bulletin; Network Identifier registration and programme management
- **Q2 2016**: Payment Tokenisation Specification updates (integration of PAR, clarifications on token assurance levels and aggregator concept, expanded use cases, impacts to special transactions)
