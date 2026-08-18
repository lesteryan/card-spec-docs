---
title: "EMV in a Nutshell"
publisher: "Radboud University (cs.ru.nl)"
authors: "Joeri de Ruiter, Erik Poll"
topic: "Academic summary of EMV protocol: transaction flow, offline/online auth, known vulnerabilities"
---

# EMV in a Nutshell

Jordi van den Breekel (KPMG), Diego A. Ortiz-Yepes (IBM Research Zurich), Erik Poll and Joeri de Ruiter (Radboud University Nijmegen)

June 29, 2016

## Abstract

EMV is the leading international standard for payment smart cards, used by over a billion cards worldwide. EMV is not a single protocol, but a large family of complex protocols, with many variants and configurations: it can be used at ATMs and point-of-sale terminals, for internet banking, and more recently also for contactless payments, including so-called mobile payments with NFC phones.

This report tries to give an overview of common EMV variants, with concise descriptions of the essence of these protocols and an overview of security limitations and weaknesses that have been reported over the years.

We decided to write this report because it is so hard to keep an overview of all the EMV variants: it is hard to grasp the essence of the protocols from the long and complex official specifications. We also provide a guide to the scientific literature on EMV.

## Glossary

| Abbreviation | Full Name |
|---|---|
| AAC | Application Authentication Cryptogram |
| AC | Application Cryptogram (can be AAC, ARQC, or TC) |
| AFL | Application File Locator; identifies files on the card, indicates whether content is included in the SSAD |
| AIP | Application Interchange Profile; indicates which authentication options the card supports |
| ARQC | Authorisation Request Cryptogram |
| ATC | Application Transaction Counter |
| CAM | Card Authentication Method |
| CDA | Combined Data Authentication |
| CDOL | Card Risk Management DOL |
| CID | Cryptogram Information Data; indicates the type of the cryptogram and actions to be performed by the terminal |
| CVC | Card Verification Code |
| CVM | Cardholder Verification Method |
| dCVV | dynamic Card Verification Value |
| DDA | Dynamic Data Authentication |
| DDOL | Dynamic Data Authentication DOL |
| DOL | Data Object List |
| DRDOL | Data Recovery DOL |
| IAD | Issuer Application Data; proprietary data to be sent to the issuer |
| MAC | Message Authentication Code |
| PAN | Primary Account Number |
| PCII | POS Cardholder Interaction Information |
| PDOL | Processing Options DOL |
| PPSE | Proximity Payment System Environment |
| PSE | Payment System Environment |
| SDA | Static Data Authentication |
| SSAD | Signed Static Application Data; used in SDA |
| SDAD | Signed Dynamic Application Data; used in DDA and CDA |
| TC | Transaction Certificate |
| TDHC | Transaction Data Hash Code; used in CDA |
| TDOL | Transaction Certificate DOL |

## 1. Introduction

EMV is the leading international standard for payments using smartcards, also called chip cards or ICCs (Integrated Circuit Cards). The initiative for EMV was taken by Europay, MasterCard and Visa in the 1990s, with the view to replacing magnetic stripe cards (aka magstripe or swipe cards) with smart cards. The first EMV specifications were released in 1996. Note that two decades later, EMV smartcards still have a mag-stripe for backwards compatibility, and in the USA the adoption of EMV is still an ongoing process in 2016.

EMV has been a success in reducing skimming fraud, as can be seen from the fraud statistics for the UK and those for the Netherlands. Of course, as long as EMV smartcards still contain a mag-stripe, for backward-compatibility, criminals can still use skimmed card data in countries that have not migrated to EMV. One effective measure against this has been to block use of cards in such countries, called geo-blocking.

The EMV standard is maintained by EMVCo, a company jointly owned by MasterCard, Visa, American Express, and JCB. According to www.thatsemv.com, 45% of payment cards worldwide are EMV cards, which amounts to over 1.6 billion cards, and 76% of payment terminals are EMV-compliant.

### The EMV Standards

EMV specifies data formats and protocols for the interaction between a smart card and a terminal. A terminal can be an ATM, Point-of-Sale (POS) terminal, or a hand-held internet banking token. In official EMV jargon, a terminal is called a Card Acceptance Device (CAD).

The EMV specs build on top of other standards, namely ISO/IEC 7816 for contact smart cards and ISO/IEC 14443 for contactless smart cards (aka proximity cards).

It is wrong to think of EMV as a single protocol. Instead, it specifies building blocks which can be combined and configured in many ways to construct protocols. Indeed, EMV smartcards commonly contain several software applications (called applets) that support different EMV variants for different purposes. For instance, a bank card might contain one applet for cash withdrawals at ATMs, another for payments at a point-of-sale, and a third for internet banking.

Large parts of the EMV specs are public, but some are proprietary. The specs for EMV contact cards are written in four documents available from the EMVCo website [21-24]. The specifications for contactless cards are given in a further ten books [20, 26-34]. For contact cards there is one common set of documents for all brands; for contactless cards there is a common set of three books [20, 26, 34], plus kernel specifications for each card scheme (American Express, Discover, JCB, MasterCard, UnionPay, or Visa).

The specs of EMV-CAP, the EMV variants for internet banking and online payments, are not public. EMV-CAP was an initiative by MasterCard to use smartcards for online two-factor authentication. Here the smartcard is used in combination with a hand-held smartcard reader that has a small display and a numeric keypad. CAP stands for Chip Authentication Program.

### Scope of This Report

The overview of EMV in this report is incomplete in that it only discusses the more common EMV variants that the authors and other researchers have encountered over the years. In particular, only two of the seven variants (aka kernels) for EMV contactless are discussed.

The report does not discuss the specifics of EMV contactless payments using NFC mobile phones. As far as the interaction with the terminal is concerned, such payments are identical to one of the variants of EMV contactless. If a Secure Element in the phone is used, the chip in the phone plays the same role as the chip in a normal bank card. Only when HCE (Host Card Emulation) is used -- meaning the main processor in the phone rather than a separate chip performs the transaction -- is there an essential difference: the key management is different, as short-lived symmetric keys are used, valid for a single transaction only.

Another aspect not discussed is EMV Tokenisation [25], the process by which the sensitive account number (PAN) is replaced with a temporary, less valuable number.

### High Level Reflection on the Design

The age of EMV shows. EMV transactions still ultimately rely on symmetric cryptography (and then typically 3DES rather than AES). Given the capabilities of modern smartcards, using asymmetric crypto would make more sense, and provide stronger security guarantees. The more modern variants of EMV use asymmetric crypto, but then in addition to rather than instead of symmetric crypto.

More recent standards for chip cards, for example electronic passports [41] and electronic driving licenses (ISO 18013) look far more modern. Such protocols use the notion of a secure channel, which eliminates a lot of potential for problems. Also, e-passports include support for authentication of the terminal by the card, something which EMV protocols do not support.

The fact that EMV does not use some notion of a secure channel is a root cause of a lot of problems. It gives a lot of scope for Man-in-the-Middle attacks, as the attacker can reorder, replay, and change individual messages. With a secure channel this would not be possible. Moreover, such a channel would automatically authenticate all messages and rule out some of the known attacks on EMV, which abuse the fact that some responses of the card -- notably reporting whether the PIN code is correct -- are not authenticated. The EMV specs do include the specification of a secure tunnel, so-called Secure Messaging, but this is not used in normal EMV transactions, only for interaction between the card and the issuing bank outside normal transactions.

Not surprisingly, backward compatibility between the different protocol variants has proved a source of problems:
1. Backward compatibility of contact cards with magstripe
2. Forced fallback from encrypted to unencrypted offline PIN mode [6]
3. Backward compatibility of different types of contactless cards with magstripe cards [40, 51]

## 2. EMV Contact

This chapter describes the original EMV protocols for ISO/IEC 7816 contact smartcards (largely based on [14]).

### 2.1 Overview of Literature on EMV Contact

A brief overview of EMV is given in [15], discussing cryptographic primitives and key infrastructure. EMV security is analysed in [54], but only with the view to using it for internet payments.

Researchers at the University of Cambridge have been studying EMV for the past decade (overview in [4]). This research has looked at EMV protocols and the associated liability shift [3, 5]. The most famous paper, "Chip and PIN is broken" [46], demonstrated a weakness where a Man-in-the-Middle attack can fool a terminal in accepting a payment without PIN. More recently, they demonstrated an attack exploiting weak, predictable number generators in some ATMs [10]. They also looked at the security of the EMV API in HSMs [2] and tamper-resistance of POS terminals [16].

Research at Radboud University started with formal modelling of EMV in F# (700 lines) [13, 14], analysed with ProVerif [8] in combination with FS2PV [7]. This revealed known weaknesses but no new ones. State machine inference was then used to reverse-engineer EMV implementations [1], revealing surprising variety between implementations but no security flaws.

### 2.2 EMV Basics

The EMV specs for contact smartcards [21-24] define a highly configurable tool-kit offering a choice between:

- **Three Card Authentication Methods**: SDA, DDA, and CDA
- **Five Cardholder Verification Methods**: none, signature, online PIN, offline unencrypted PIN, and offline encrypted PIN
- **Two types of transactions**: on- and off-line

Many options are again parameterised, possibly using proprietary data and formats. For example, in the case of an online transaction, the EMV specs do not prescribe how the issuer authorises the card -- every issuer can implement their own proprietary protocol.

To determine which EMV applications are available on a card, the terminal reads the Payment System Environment (PSE), a list of EMV applications with corresponding priority found in the file `1PAY.SYS.DDF01`.

#### Key Infrastructure

- Every card has a unique symmetric key MK_AC shared with the issuer, derived from the issuer's master key MK_I using a key diversification scheme. Using this key, a session key SK_AC can be computed based on the Application Transaction Counter (ATC). The ATC is a simple counter increased on every interaction and included as a nonce in security-critical protocol steps to prevent replays.
- The issuer has a public-private key pair (P_I, S_I), and the terminal knows the public key P_I.
- Cards supporting asymmetric crypto also have a public-private key pair (P_IC, S_IC) and an associated certificate signed by the issuer (or card scheme owner).

Most cards nowadays are capable of asymmetric crypto. That EMV still relies on symmetric keys is essentially a legacy issue.

This key set-up provides two mechanisms to prove authenticity of data:

1. **MACs using symmetric keys**: All EMV cards can provide MACs on messages using keys shared with the issuer. The issuer can check these MACs but the terminal cannot. These MACs are included in the Application Cryptograms (ACs).
2. **Digital signatures using asymmetric keys**: Cards supporting asymmetric crypto can digitally sign messages. Both the issuer and the terminal can verify these signatures.

#### 2.2.1 Card Authentication Mechanism (CAM)

The EMV standard defines three card authentication mechanisms:

- **SDA (Static Data Authentication)**: The card provides digitally signed data (including card number and expiry date) to the terminal. The terminal can check authenticity since it knows the issuer's public key. However, this does not rule out cloning -- SDA cards are just as susceptible to cloning as mag-stripes.

- **DDA (Dynamic Data Authentication)**: DDA cards can do asymmetric crypto and have a public/private key pair with a signed certificate. DDA involves a challenge-response mechanism where the card proves authenticity by signing a terminal-chosen challenge. Unlike SDA, this rules out cloning. A design flaw: after authentication, the subsequent transaction is not tied to that authentication and only uses the symmetric key. The terminal can authenticate the card but cannot verify that the subsequent transaction is actually carried out by that card.

- **CDA (Combined Data Authentication)**: CDA repairs the deficiency of DDA. The card digitally signs all important transaction data, not only authenticating the card, but also authenticating the transaction.

#### 2.2.2 DOL (Data Object List)

A DOL specifies a list of data elements and their format. Example elements: ATC, transaction amount, currency, country code, and nonces.

An EMV card supplies several DOLs to the terminal. Different DOLs specify which data the card expects as inputs (and the format) or which data the card will provide as (signed) output.

The use of DOLs makes EMV highly parameterisable. The choices for DOLs are of crucial importance for security, as they control which data gets signed or MACed. For example, leaving out nonces or the transaction amount would obviously result in an insecure protocol.

### 2.3 An EMV Protocol Session

An EMV protocol session can roughly be divided into steps:

1. **Initialisation**: selection of the application and reading of data
2. **(Optional) Data authentication**: by means of SDA, DDA, or CDA
3. **(Optional) Cardholder verification**: by means of PIN or signature
4. **The actual transaction**
5. **(Optional) Issuer-to-card script processing**: allows issuers to update cards in the field

Below, C denotes the card and T the terminal. Square brackets indicate optional parts.

#### 2.3.1 Initialisation

In the first phase, the terminal obtains basic information about the card (card number, expiry date) and information about supported features and configurations.

```
T -> C: SELECT APPLICATION
C -> T: [PDOL]
T -> C: GET PROCESSING OPTIONS [(data specified by the PDOL)]
C -> T: (AIP, AFL)

Repeat for all records in the AFL:
  T -> C: READ RECORD (i)
  C -> T: (Contents of record i)
```

The protocol starts by selecting the payment application. The card optionally provides a Processing Options Data Object List (PDOL) specifying which data (e.g., Terminal Country Code, amount) the card wants from the terminal.

The card provides its Application Interchange Profile (AIP) and Application File Locator (AFL):
- **AIP**: Two bytes indicating supported features (SDA/DDA/CDA, offline PIN type, etc.) and whether terminal risk management should be performed.
- **AFL**: List identifying files to be used in the transaction, indicating which are included in offline data authentication.

Mandatory card files:
- Application Expiry Date
- Application Primary Account Number (PAN)
- Card Risk Management Data Object List 1 (CDOL1)
- Card Risk Management Data Object List 2 (CDOL2)
- Signed Static Application Data (SSAD) -- for SDA-supporting cards

None of the data provided at this stage is authenticated. Card authentication (below) will authenticate some of it.

#### 2.3.2 Card Authentication

The AIP tells the terminal which methods the card supports; the terminal should choose the "highest" method both support.

##### SDA

On cards supporting SDA, the Signed Static Application Data (SSAD) is the signed hash of the concatenation of files indicated by the AFL, optionally followed by the AIP value. Whether the AIP is included is indicated by the optional Static Data Authentication Tag List. No additional communication is needed -- the data was already retrieved during initialisation.

##### DDA

DDA consists of two steps:

1. The certificate containing the card's public key is checked. This certificate also contains the hash of files indicated by the AFL, authenticating the same static data as SDA.
2. A challenge-response protocol: the card proves knowledge of the private key matching its certificate.

```
T -> C: INTERNAL AUTHENTICATE(data specified by DDOL)
C -> T: sign_S_IC(ICC Dynamic Data,
         H(ICC Dynamic Data, data specified by DDOL))
```

The DDOL always contains at least a terminal-generated nonce. The ICC Dynamic Data contains at least a time-variant parameter (e.g., nonce or transaction counter).

##### CDA

Unlike DDA, CDA does not require additional messages but is part of the actual transaction. The SDAD provided during the transaction is:

```
SDAD = sign_S_IC(nonce_IC, CID, AC, TDHC,
         H(nonce_IC, CID, AC, TDHC, nonce_Terminal))
```

Where TDHC is a hash of elements specified by the PDOL, CDOL1, CDOL2 (in case of the second GENERATE AC), and elements returned by the card.

#### 2.3.3 Cardholder Verification

The card provides its CVM Rules list (specifying which CVMs are acceptable under which conditions, in decreasing preference). The terminal chooses the CVM. In all Dutch banking cards inspected, the CVM List is included in the Static Data to be Authenticated.

PIN options:
- **Online PIN**: the bank checks the PIN
- **Offline plaintext PIN**: the chip checks the PIN, transmitted in the clear
- **Offline encrypted PIN**: the chip checks the PIN, encrypted before sending to the card

The card is only involved in offline PIN verification. Online PIN verification occurs between terminal and bank. One reason to prefer online PIN: it forces the terminal to go online, allowing the bank to check if the card is reported stolen.

##### Offline Plaintext PIN Verification

```
T -> C: VERIFY(pin)
C -> T: Success / (PIN failed, tries left) / Failed
```

The response is unauthenticated.

##### Offline Enciphered PIN Verification

```
T -> C: GET CHALLENGE
C -> T: nonce_IC
T -> C: VERIFY(encrypt_P_IC(pin, nonce_IC, random padding))
C -> T: Success / (PIN failed, tries left) / Failed
```

#### 2.3.4 The Transaction

After optional card authentication and cardholder verification, the actual transaction is performed. Transactions can be offline or online. The terminal chooses, but the card may refuse offline and force online.

- **Offline transaction**: The card provides a Transaction Certificate (TC) as proof, which the terminal sends to the issuer later.
- **Online transaction**: The card first provides an Authorisation Request Cryptogram (ARQC) forwarded to the issuer. If approved, the card provides a TC as proof of completion.

In both cases the card can refuse/abort by providing an Application Authentication Cryptogram (AAC) instead of TC or ARQC.

##### Cryptograms

Using `GENERATE AC`, the terminal asks the card to compute TC, ARQC, or AAC. Arguments specify the type and whether CDA is used. Additional arguments are specified by CDOL1 and CDOL2.

The response always contains:
- Cryptogram Information Data (CID)
- Application Transaction Counter (ATC)
- Application Cryptogram (AC) or proprietary cryptogram

Optionally:
- Issuer Application Data (IAD)
- Other proprietary data
- Signed Dynamic Application Data (SDAD), if CDA requested and response type is not AAC

The cryptogram is a MAC computed using SK_AC (shared between card and issuer) on a minimum set of recommended data elements (Book 2, Section 8.1.1): amount, terminal country, terminal verification results, currency, date, transaction type, terminal nonce, AIP, and ATC.

**Offline transaction:**
```
T -> C: GENERATE AC(TC, cda_requested, data specified by CDOL1)
C -> T: TC = (CID, ATC, MAC, [IAD])

where MAC = MAC_SK_AC(amount, terminal_country, terminal_verification_results,
             currency, date, transaction_type, terminal_nonce, AIP, ATC)
```

The card may refuse offline and generate ARQC instead, forcing online.

**Online transaction:**
The `EXTERNAL AUTHENTICATE` command passes the issuer's response to the ARQC back to the card. Alternatively, this response can be a parameter of the next `GENERATE AC` command.

### 2.4 Known Attacks and Weaknesses of EMV

1. **Mag-stripe cloning using chip information**: Data from the chip may be sufficient to reconstruct the mag-stripe. A good design would ensure some mag-stripe information cannot be obtained from the chip. Exploited in practice (Netherlands, 2011) using manipulated EMV-CAP readers in bank branches.

2. **Reliance on symmetric keys for authenticity**: A fundamental limitation of all versions prior to CDA. The symmetric key is shared between card and back-end, providing no true non-repudiation. The terminal cannot check authenticity of cryptograms.

3. **Cloning SDA cards**: SDA cards can be cloned for offline transactions. A clone can approve any PIN (yes-card). The issuer can spot this (incorrect MACs) but the terminal cannot.

4. **Faking offline transactions with DDA cards**: A terminal can be fooled into accepting a fake offline transaction. Root cause: the terminal lacks the shared key for MAC verification. The design flaw is that a card with asymmetric crypto capability has no reason not to sign transactions.

5. **Faking offline PIN verification** [46]: A terminal can be fooled into thinking the PIN was correctly entered. Root cause: the card's reply about PIN correctness is not authenticated. The cryptogram reveals the transaction was without PIN, so online transactions could be blocked. Exploited by criminals [36] who also manipulated ATC and last-ATC-online values.

6. **Rollback to unencrypted PIN** [6]: A man-in-the-middle can force rollback to unencrypted offline PIN, allowing the plaintext PIN to be observed. The CVM list is modified. Surprisingly, this may work even when the CVM list is signed.

7. **Bad random-number generators** [10]: Weak, predictable number generators in some ATMs allow an attacker with temporary card access to harvest challenge-response data for later use at vulnerable ATMs.

## 3. EMV-CAP

EMV-CAP is a proprietary standard of MasterCard for using EMV banking cards for internet banking (also adopted by Visa as Dynamic Passcode Authentication / DPA).

For EMV-CAP, an EMV smartcard is used in a hand-held reader with a small display and numeric keyboard, providing a second factor to authenticate the user or authorise transactions. The user enters the smartcard, provides PIN, types in a challenge, and the display provides a response derived from an EMV cryptogram. An additional application is included on the card next to the regular EMV application.

EMV-CAP readers are typically stand-alone but some variants connect to a PC/laptop. Connected devices can reduce typing and display more meaningful text (helping against phishing and Man-in-the-Browser attacks). Examples: IBM ZTIC [55] (USB bidirectional), Sm@rtTAN-Optic (flickering barcode), CrontoSign (coloured dot pattern, used by Rabobank as "Rabo Scanner").

### 3.1 Overview of the Literature on EMV-CAP

EMV-CAP was first reverse-engineered by Drimer et al. [17] (British banks). Szikora and Teuwen reverse-engineered other variants from Belgian banks [52], providing a software emulation. An online document [11] describes different modes: Mode 1, Mode 2, Mode 2 + TDS, and Mode 3.

Their research revealed a security flaw in Mode 2 + TDS: a constant challenge (all zeroes) is sent to the card even though the user types in a challenge. This allows harvesting of responses for later use.

The authors confirmed these protocols for Dutch bank readers and investigated a USB-connected Gemalto reader, revealing a flaw where malware on the PC could force the reader to complete security-critical actions without user cooperation [9].

### 3.2 EMV-CAP Modes

For an EMV-CAP session, a full EMV transaction is performed: first requesting an ARQC followed by a request for an AAC (basically an online EMV transaction that is aborted).

A session starts by selecting the EMV-CAP applet, reading data (including CDOL1 and CDOL2), and requesting the user's PIN. The user is optionally presented with a challenge and/or transaction data by the bank.

The response is typically computed by applying the Issuer Proprietary Bitmap (tag 0x9F56, "CAP bit filter") on the concatenation of PSN, ATC, ARQC, and IAD, selecting only part of the bits. The PSN inclusion is indicated by the Issuer Authentication Flag (tag 0x9F55). The result is converted to digits for display.

From the card's perspective, all modes look the same: a regular EMV transaction that is aborted. The differences are in which data sent with GENERATE AC is fixed vs. transaction-specific, and how the response is computed by the reader.

#### Mode 1 and Mode 3

The bank provides a challenge sent to the card with GENERATE AC in the Unpredictable Number field (per CDOL). Amount and currency code can also be included. Values not included are replaced with zeroes. Mode 3 is Mode 1 without amount or currency code.

#### Mode 2

Identical to Mode 1, except no challenge or additional data is included at all -- no user input required apart from PIN. The response depends only on the ATC, making it possible to harvest responses in advance.

#### Mode 2 + TDS

Extends Mode 2 with Transaction Data Signing. The data fields from the bank are concatenated and used as input to a CBC-MAC using DES. The key is the ARQC itself; the resulting MAC replaces the ARQC when applying the bit filter.

As with regular Mode 2, no transaction-related data is sent to the card. Data can be harvested in advance. This is surprising because the user does enter input on the device -- the protocol would be more secure if dynamic data derived from user input were sent to the smartcard.

### 3.3 Known Attacks and Weaknesses of EMV-CAP

- **Cross channel vulnerabilities**: The PIN for EMV-CAP is typically identical to the regular EMV PIN. A rogue POS terminal with card access and PIN knowledge can complete EMV-CAP transactions. Banks mitigate by requiring additional data not on the chip (e.g., username/password, CVC code on card back).

- **Fixed challenge in Mode 2 + TDS** [52]: The protocol uses a fixed, predictable challenge (all zeroes), allowing response harvesting. The user-typed challenge is not sent to the smartcard.

- **Overloaded semantics** [17]: Mode 1 might be used for both login and signing, where login sets amount to 0. Logging in and transferring zero euros produce identical response codes. Social engineering can exploit this.

- **Lack of understandable semantics for the user**: The user does not know what is being signed. With Mode 1, the destination account is not included in the authorisation. With Mode 2 + TDS, additional data field meanings are not standardised. Criminals exploit this in social engineering attacks (phone calls pretending to be bank employees asking for EMV-CAP codes).

### 3.4 Usage of EMV-CAP and Some Variants

**UK banks** (NatWest, Barclays) [17]: Both use Mode 1; Barclays also uses Mode 2 for login. Reader operations:
1. **Identify** = Mode 2 (AA and UN both zero)
2. **Respond** = Mode 1 (AA zero, UN = challenge)
3. **Sign** = Mode 1 (AA = amount, UN = destination account number)

Response: 8 digit decimal from bit filter applied to ARQC.

**Belgian banks** [52]: Also use Mode 2 + TDS. Also used by Dutch Rabobank ("Random Reader").

**Dutch ABN-AMRO e.dentifier2** (Gemalto): Uses EMV-CAP variants both with and without USB connection. Without USB: Log on uses Mode 2; SecureCode uses Mode 1 with amount, currency, and challenge. Other operations use a tweaked Mode 3 where the challenge is mangled by an unknown function inside the device. With USB: Some operations correspond to Mode 1/2; others use SWYS ("Sign What You See") with more information shown on device display. However, this was seriously flawed -- malware could bypass user approval via USB instruction.

### 3.5 Internet Banking Fraud in the Netherlands

| Year | Fraud (millions EUR) |
|------|---------------------|
| 2008 | 2.1 |
| 2009 | 1.9 |
| 2010 | 9.8 |
| 2011 | 35 |
| 2012 | 34.8 |
| 2013 | 9.6 |
| 2014 | 4.7 |
| 2015 | 3.7 |

The reduction is not due to stronger authentication measures but rather better monitoring to spot suspicious transactions and detect money mules. Another factor: criminals moved to ransomware as a better business model.

## 4. EMV Contactless

The EMV contactless specs [20, 26-34] are publicly available from EMVCo and build on ISO/IEC 14443 for RFID communication.

Three common books (Book A [20], Book B [26], Book D [34]) apply to all contactless EMV cards. Book C (kernel specification) has different versions per card scheme:

| Kernel | Card Scheme |
|--------|-------------|
| Kernel 1 | Visa and JCB |
| Kernel 2 | MasterCard |
| Kernel 3 | Visa |
| Kernel 4 | American Express |
| Kernel 5 | JCB |
| Kernel 6 | Discover |
| Kernel 7 | UnionPay |

These kernel specs vary greatly in size (34 to over 500 pages).

### 4.1 Overview of Literature on EMV Contactless

- Heydt-Benjamin et al.: Reconstructing mag-stripes from eavesdropped contactless communication [40]
- Francis et al.: Using NFC phones for relay attacks [37], subsequently used by [43, 50, 53]
- Roland and Langer: Protocol weakness in mag-strip mode allowing card cloning [51]
- Emms et al.: Configuration flaw in UK dual-contact cards accepting PIN via contactless interface [19]; similar flaw found in Dutch cards

### 4.2 Known Attacks and Weaknesses in Contactless EMV Cards

Many security concerns stem from the wireless nature of cards rather than specific EMV protocol features, aggravated by transactions typically occurring without PIN entry.

#### 4.2.1 Passive and Active Attacks on the Contactless Interface

Two attack scenarios:
1. **Passive eavesdropping**: possible at much larger distances than activation (up to 18 meters reported [35])
2. **Active interaction**: more dangerous (relay attacks), limited by power delivery requirements (largest reported: 50 cm [38])

For relay attacks, NFC phones provide readily available hardware with range of several centimetres [12, 37, 53].

#### 4.2.2 Attacks and Weaknesses

- **Cloning cards for mag-stripe operations** [40]: On early RFID credit cards, the mag-stripe could be reconstructed from data obtained via the contactless interface.

- **Privacy**: Cards can be tracked contactlessly. Dutch payment cards reveal bank account number via PAN. Cards always send a fixed UID in the ISO 14443 anti-collision protocol (random UID is supported but typically only used in e-passports).

- **Cloning cards for contactless mag-stripe operations** [51]: Cards supporting contactless mag-stripe mode provide a dynamic CVC3, but Roland and Langer showed cloning may still be possible due to problems with unpredictable numbers.

- **Contactless PIN verification** [19]: Misconfigured dual-contact cards accept VERIFY command via contactless interface. Risk: Denial of Service by contactlessly guessing PIN 3 times.

- **Relay attacks** [12, 37, 50, 53]: Demonstrated using NFC phones. Terminal time-out is extremely long (above 50 seconds [53]). MasterCard Kernel 2 v2.5 (March 2015) introduced relay protection [28, Section 3.10]. As of spring 2016, no evidence that criminals find relay attacks attractive due to small amounts, traceability, and physical risks.

- **High value foreign currency transactions without PIN** [18]: May be possible to confuse a card into approving high-value foreign currency transactions without PIN, but not yet demonstrated in practice.

### 4.3 EMV Contactless Transactions

Two modes: EMV Mode and Mag-Stripe Mode. Which mode depends on terminal infrastructure. Important differences from EMV Contact:

1. Mag-stripe mode supports older infrastructure
2. Online transactions typically involve only one cryptogram (not two), reducing time the card must be near the reader
3. Additional CVM method: Consumer Device CVM (for NFC phone transactions)

#### 4.3.1 Kernel Selection

The terminal selects an applet from the Proximity Payment System Environment (PPSE) in file `2PAY.SYS.DDF01`, choosing the highest-priority applet it supports, then using the corresponding kernel.

**Visa/JCB (Kernel 3)**: Mag-Stripe Mode preferred if both terminal and card support it. Cards cannot indicate whether they support EMV Mode.

**MasterCard (Kernel 2)**: EMV Mode preferred if both support it. Cards cannot indicate support for Mag-Stripe Mode, only EMV Mode.

### 4.4 MasterCard PayPass (Kernel 2)

Specified in Book C-2 [28]. Supports EMV Mode and Mag-Stripe Mode.

- MasterCard-branded cards: must support Mag-Stripe Mode, may support EMV Mode
- Maestro-branded cards: must support EMV Mode, must not support Mag-Stripe Mode (but no way to indicate this to the reader)

#### 4.4.1 Initialisation

Similar to contact EMV: read PPSE, select application by priority, send GET PROCESSING OPTIONS, receive AIP and AFL. The AIP indicates EMV Mode support but not Mag-Stripe Mode support.

#### 4.4.2 Mag-Stripe Mode

Used for backward compatibility. No static data authentication, no cardholder verification without a cardholder device, no transaction data authentication. Roland and Langer showed successful cloning due to UN problems [51].

After initialisation, the terminal reads Track 1/Track 2 data via READ RECORD, then sends `COMPUTE CRYPTOGRAPHIC CHECKSUM` with Unpredictable Number. The card returns ATC, CVC3, and optionally PCII. The CVC3 is computed over the UN and used to construct Track data for legacy mag-stripe authorisation systems.

#### 4.4.3 EMV Mode

**Card Authentication**: DDA no longer supported for contactless (requires extra communication). SDA and CDA work as for contact. Older cards may support SDA but new cards must only support CDA [44].

**Cardholder Verification**: New method -- On-Device Cardholder Verification (priority over CVM list). The device verifies cardholder identity (method unspecified). The device responds with TC/ARQC only if verified; AAC otherwise. If On-Device CVM not supported, online PIN or signature is used.

**Completing the Transaction**: Terminal risk management determines online/offline. The GENERATE AC command carries amount, currency, country, date, and CVM decision.

Cryptogram meanings differ slightly from Contact:
- **TC**: Transaction performed offline (no online authorisation needed, unlike Contact where TC may follow online approval)
- **ARQC**: Card/terminal requires online authorisation (not followed by TC, unlike Contact)
- **AAC**: Transaction aborted

The interaction with the card completes after a single cryptogram. Online verification happens after the card leaves the field.

**Torn Transactions** [28, Section 3.7]: Cards indicate support via non-empty DRDOL. Terminals log torn transactions and can use `RECOVER AC` command on re-encounter to retrieve the previous response.

**Relay Protection** [28, Section 3.10]: Challenge-response mechanism with timing measurement using `EXCHANGE RELAY RESISTANCE DATA`. Terminal sends Terminal Relay Resistance Entropy (also used as Unpredictable Number); card responds with Device Relay Resistance Entropy and three timing estimates. Both random numbers and timings are included in CDA computation.

**Data Storage** [28, Section 3.6]: Two types:
- Standalone: uses `GET DATA` / `PUT DATA` commands
- Integrated: embedded in existing commands (GET PROCESSING OPTIONS, GENERATE AC)

**Limits** (not in EMV Contact):
- Reader Contactless Floor Limit (above = must go online)
- Reader Contactless Transaction Limit (above = not allowed)
- Reader Contactless Transaction Limit (No On-device CVM)
- Reader Contactless Transaction Limit (On-device CVM)
- Reader CVM Required Limit (above = CVM required)

#### Comparing EMV Contactless Mode with EMV Contact

1. SDA and CDA used; DDA no longer supported
2. Offline PIN verification no longer suitable [20, Section 5.9.3]
3. Cardholder verification with cardholder's device supported
4. Second GENERATE AC no longer supported
5. Torn transaction recovery added
6. Relay protection protocol introduced
7. Data Storage introduced (terminal read/write to card)
8. Offline card balance reading (privacy concern: criminals can learn balance contactlessly)
9. New limits for contactless decisions
10. Online PIN / signature verification completed after card interaction ends; On-Device CVM completed before interaction begins (counter-intuitive: amount not yet known)

### 4.5 Visa payWave (Kernel 1 and 3)

Specified in Book C-1 and C-3 [27, 29]. Transactions start with AID selection; card responds with PDOL. Terminal chooses one of three modes (in descending priority):

1. **Mag-Stripe Mode**
2. **qVSDC Mode**
3. **VSDC Mode**

If none possible, fall back to contact chip or magnetic stripe.

#### 4.5.1 Contactless Mag-Stripe Mode

Used when AIP indicates it. The card provides static Track 2 Equivalent data (and optionally Track 1 / Cardholder Name) plus dynamic information. If no cryptogram requested, the card generates a 3-digit dCVV included in Track 2 data (based only on PAN, ATC, and card data -- no terminal data included).

#### 4.5.2 qVSDC Mode

The number of commands is reduced: the card provides the cryptogram directly in the GET PROCESSING OPTIONS response (GENERATE AC not used).

- Online: ARQC returned, terminal goes online
- Offline: TC returned

Authentication uses **fDDA**: a signature including a card nonce (in Card Authentication Related Data), returned with the cryptogram. Unlike PayPass, the signed data does not include the cryptogram. An attacker could therefore send a valid SDAD with an invalid AC -- the shop would not discover this until sending the AC to its bank.

Certificates and Card Authentication Related Data are retrieved via READ RECORD from AFL-indicated files.

#### 4.5.3 VSDC Mode

A regular EMV transaction per the EMV Contact specifications, with only the communication medium differing (RFID vs. contact).

## Bibliography

[1] Aarts, Poll, de Ruiter. "Formal models of bank cards for free." ICSTW, pp. 461-468. IEEE, 2013.

[2] Adida, Bond, Clulow, Lin, Anderson, Rivest. "On the security of the EMV secure messaging API." Security Protocols, pp. 147-149. Springer, 2007.

[3] Adida, Bond, Clulow, Lin, Murdoch, Anderson, Rivest. "Phish and chips: Traditional and new recipes for attacking EMV." Security Protocols, LNCS 5087, pp. 40-48. Springer, 2009.

[4] Anderson, Murdoch. "EMV: why payment systems fail." Communications of the ACM, 57(6):24-28, 2014.

[5] Anderson, Bond, Murdoch. "Chip and spin." Computer Security Journal, 22(2):1-6, 2006.

[6] Barisani, Bianco, Laurie, Franken. "Chip & PIN is definitely broken." CanSecWest 2011.

[7] Bhargavan, Fournet, Gordon, Tse. "Verified interoperable implementations of security protocols." CSFW, pp. 139-152. IEEE, 2006.

[8] Blanchet. "An efficient cryptographic protocol verifier based on Prolog rules." CSFW, pp. 82-96. IEEE, 2001.

[9] Blom, de Koning Gans, Poll, de Ruiter, Verdult. "Designed to fail: A USB-connected reader for online banking." NordSec, LNCS 7616, pp. 1-16. Springer, 2012.

[10] Bond, Choudary, Murdoch, Skorobogatov, Anderson. "Chip and skim: cloning EMV cards with the pre-play attack." IEEE S&P, pp. 49-64. 2014.

[11] "Check-In-Phone -- Technology and Security." 2008.

[12] Chothia, Garcia, de Ruiter, van den Breekel, Thompson. "Relay cost bounding for contactless EMV payments." FC 2015, LNCS 8975, pp. 189-206. Springer, 2015.

[13] de Ruiter. "Lesson learned in the analysis of the EMV and TLS security protocols." PhD thesis, Radboud University, 2015.

[14] De Ruiter, Poll. "Formal analysis of the EMV protocol suite." TOSCA 2011, LNCS 6993, pp. 113-129. Springer, 2012.

[15] de Soete, Ward. "EMV." Encyclopedia of Cryptography and Security, pp. 197-202. Springer, 2005.

[16] Drimer, Murdoch, Anderson. "Thinking inside the box: system-level failures of tamper proofing." IEEE S&P, pp. 281-295. 2008.

[17] Drimer, Murdoch, Anderson. "Optimised to fail: Card readers for online banking." FC 2009, 5628:184-200, 2009.

[18] Emms, Arief, Freitas, Hannon, van Moorsel. "Harvesting high value foreign currency transactions from EMV contactless credit cards without the PIN." ACM CCS, pp. 716-726. 2014.

[19] Emms, Arief, Little, van Moorsel. "Risks of offline verify PIN on contactless cards." FC 2013, LNCS 7859, pp. 313-321. Springer, 2012.

[20] EMVCo. Book A: Architecture and General Requirements v2.6.

[21] EMVCo. Book 1: Application Independent ICC to Terminal Interface Requirements v4.3. 2011.

[22] EMVCo. Book 2: Security and Key Management v4.3. 2011.

[23] EMVCo. Book 3: Application Specification v4.3. 2011.

[24] EMVCo. Book 4: Cardholder, Attendant, and Acquirer Interface Requirements v4.3. 2011.

[25] EMVCo. EMV Payment Tokenization Specification. Technical Framework. 2014.

[26] EMVCo. Book B: Entry Point Specifications v2.5. March 2015.

[27] EMVCo. Book C-1 Kernel 1 Specification v2.5. March 2015.

[28] EMVCo. Book C-2 Kernel 2 Specification v2.5. March 2015.

[29] EMVCo. Book C-3 Kernel 3 Specification v2.5. March 2015.

[30] EMVCo. Book C-4 Kernel 4 Specification v2.5. March 2015.

[31] EMVCo. Book C-5 Kernel 5 Specification v2.5. March 2015.

[32] EMVCo. Book C-6 Kernel 6 Specification v2.5. March 2015.

[33] EMVCo. Book C-7 Kernel 7 Specification v2.5. March 2015.

[34] EMVCo. Book D: Contactless Communication Protocol v2.6. March 2016.

[35] Engelhardt, Pfeiffer, Finkenzeller, Biebl. "Extending ISO/IEC 14443 Type A eavesdropping range using higher harmonics." SmartSysTech, pp. 1-8. IEEE, 2013.

[36] Ferradi, Geraud, Naccache, Tria. "When organized crime applies academic results - a forensic analysis of an in-card listening device." J. Cryptographic Engineering, pp. 1-11, 2015.

[37] Francis, Hancke, Mayes, Markantonakis. "Practical NFC peer-to-peer relay attack using mobile phones." RFIDSec 2010, LNCS 6370, pp. 35-49. Springer, 2010.

[38] Habraken, Dolron, Poll, de Ruiter. "An RFID skimming gate using higher harmonics." RFIDsec 2015, LNCS 9440, pp. 122-137. Springer, 2015.

[39] Hancke. "Practical eavesdropping and skimming attacks on high-frequency RFID tokens." J. Comput. Secur., 19(2):259-288, 2011.

[40] Heydt-Benjamin, Bailey, Fu, Juels, O'Hare. "Vulnerabilities in first-generation RFID-enabled credit cards." FC 2007, LNCS 4886, pp. 2-14. Springer, 2007.

[41] ICAO Doc 9303 -- Machine readable travel documents -- Part 1-2. 2006.

[42] Kirschenbaum, Wool. "How to build a low-cost, extended-range RFID skimmer." USENIX Security, pp. 43-57. 2006.

[43] Markantonakis, Francis, Hancke, Mayes. "Practical relay attack on contactless transactions by using NFC mobile phones." RFIDsec, 12:21, 2012.

[44] MasterCard. PayPass M/Chip Requirements. July 2013.

[45] MasterCard. Mastercard Best Practices For Mobile Point of Sale Acceptance. November 2014.

[46] Murdoch, Drimer, Anderson, Bond. "Chip and PIN is Broken." IEEE S&P, pp. 433-446. 2010.

[47] Ortiz-Yepes. "A review of technical approaches to realize NFC mobile payments." (To appear.)

[48] Ortiz-Yepes. "A critical review of the EMV Payment Tokenisation Specification." Computer Fraud & Security, pp. 5-12. Elsevier, October 2014.

[49] Ortiz-Yepes. "Enhancing Authentication in eBanking with NFC-Enabled Mobile Phones." Master's thesis, TU Eindhoven, 2008.

[50] Roland, Langer, Scharinger. "Applying relay attacks to Google Wallet." NFC Workshop, pp. 1-6. 2013.

[51] Roland, Langer. "Cloning credit cards: A combined pre-play and downgrade attack on EMV Contactless." USENIX WOOT, pp. 1-12, 2013.

[52] Szikora, Teuwen. "Banques en ligne: a la decouverte d'EMV-CAP." MISC, 56, 2011.

[53] van den Breekel. "A Security Evaluation and Proof-of-Concept Relay Attack on Dutch EMV Contactless Transactions." Master's thesis, TU Eindhoven, 2014.

[54] Van Herreweghen, Wille. "Risks and potentials of using EMV for internet payments." USENIX Smartcard Technology Workshop. 1999.

[55] Weigold, Kramp, Hermann, Horing, Buhler, Baentsch. "The Zurich Trusted Information Channel -- an efficient defence against man-in-the-middle and malicious software attacks." Trust'08, LNCS, pp. 75-91. Springer, 2008.
