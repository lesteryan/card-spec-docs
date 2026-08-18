---
title: "EMV in a Nutshell"
standard: EMV
version: N/A
publisher: Radboud University / KPMG / IBM Research
topic: EMV protocol security analysis
---

# EMV in a Nutshell

**Authors:** Jordi van den Breekel (KPMG), Diego A. Ortiz-Yepes (IBM Research Zurich), Erik Poll and Joeri de Ruiter (Radboud University Nijmegen)

**Date:** June 29, 2016

## Abstract

EMV is the leading international standard for payment smart cards, used by over a billion cards worldwide. EMV is not a single protocol, but a large family of complex protocols, with many variants and configurations: it can be used at ATMs and point-of-sale terminals, for internet banking, and more recently also for contactless payments, including so-called mobile payments with NFC phones.

This report tries to give an overview of common EMV variants, with concise descriptions of the essence of these protocols and an overview of security limitations and weaknesses that have been reported over the years.

We decided to write this report because it is so hard to keep an overview of all the EMV variants: it is hard to grasp the essence of the protocols from the long and complex official specifications. We also provide a guide to the scientific literature on EMV.

## Glossary

- **AAC** - Application Authentication Cryptogram
- **AC** - Application Cryptogram (can be AAC, ARQC, or TC)
- **AFL** - Application File Locator; identifies files on the card, indicates whether their content is included in the SSAD
- **AIP** - Application Interchange Profile; indicates which authentication options the card supports
- **ARQC** - Authorisation Request Cryptogram
- **ATC** - Application Transaction Counter
- **CAM** - Card Authentication Method
- **CDA** - Combined Data Authentication
- **CDOL** - Card Risk Management DOL
- **CID** - Cryptogram Information Data; indicates the type of the cryptogram and actions to be performed by the terminal
- **CVC** - Card Verification Code
- **CVM** - Cardholder Verification Method
- **dCVV** - dynamic Card Verification Value
- **DDA** - Dynamic Data Authentication
- **DDOL** - Dynamic Data Authentication DOL
- **DOL** - Data Object List
- **DRDOL** - Data Recovery DOL
- **IAD** - Issuer Application Data; proprietary data to be sent to the issuer
- **MAC** - Message Authentication Code
- **PAN** - Primary Account Number
- **PCII** - POS Cardholder Interaction Information
- **PDOL** - Processing Options DOL
- **PPSE** - Proximity Payment System Environment
- **PSE** - Payment System Environment
- **SDA** - Static Data Authentication
- **SSAD** - Signed Static Application Data; used in SDA
- **SDAD** - Signed Dynamic Application Data; used in DDA and CDA
- **TC** - Transaction Certificate
- **TDHC** - Transaction Data Hash Code; used in CDA
- **TDOL** - Transaction Certificate DOL

## 1 Introduction

EMV is the leading international standard for payments using smartcards, also called chip cards or ICCs (Integrated Circuit Cards). The initiative for EMV was taken by Europay, MasterCard and Visa in the 1990s, with the view to replacing magnetic stripe cards with smartcards. The first EMV specifications were released in 1996. Note that two decades later, EMV smartcards still have a mag-stripe for backwards compatibility, and in the USA the adoption of EMV is still an ongoing process in 2016.

EMV has been a success in reducing skimming fraud. Of course, as long as EMV smartcards still contain a mag-stripe, for backward-compatibility, criminals can still use skimmed card data in countries that have not migrated to EMV. One effective measure against this has been to block use of cards in such countries, called geo-blocking.

The EMV standard is maintained by EMVCo, a company jointly owned by MasterCard, Visa, American Express, and JCB. According to www.thatsemv.com, 45% of payment cards worldwide are EMV cards, which amounts to over 1.6 billion cards, and 76% of payment terminals are EMV-compliant.

### The EMV Standards

EMV specifies data formats and protocols for the interaction between a smart card and a terminal. A terminal can be an ATM, Point-of-Sale (POS) terminal, or a hand-held internet banking token. In official EMV jargon, a terminal is called a Card Acceptance Device (CAD). The EMV specs built on top of other standards, namely ISO/IEC 7816 for contact smartcards and ISO/IEC 14443 for contactless smartcards (aka proximity cards).

It is wrong to think of EMV as a single protocol. Instead, it specifies building blocks which can be combined and configured in many ways to construct protocols. Indeed, EMV smartcards commonly contain several software applications (called applets) that support different EMV variants for different purposes. For instance, a bank card might contain one applet for cash withdrawals at ATMs, another for payments at a point-of-sale, and a third for internet banking.

Large parts of the EMV specs are public, but some are proprietary. The specs for EMV contact cards are written in four documents available from the EMVCo website. The specifications for contactless cards are given in a further ten books, also available from the EMVCo website. For contact cards there is one common set of documents for all brands of EMV cards; for contactless cards there is a common set of three books, and then a so-called kernel specification for each specific card scheme (American Express, Discover, JCB, MasterCard, UnionPay, or Visa).

The specs of EMV-CAP, the EMV variants for internet banking and online payments, are not public. EMV-CAP was an initiative by MasterCard to use smartcards for online two-factor authentication. Here the smartcard is used in combination with a hand-held smartcard reader that has a small display and a numeric keypad. CAP stands for Chip Authentication Program.

### Scope of This Report

The overview of EMV in this report is incomplete in that it only discusses the more common EMV variants that we and other researchers have encountered over the years. In particular, we only discuss two of the seven variants (aka kernels) for EMV contactless.

We do not discuss the specifics of EMV contactless payments using NFC mobile phones. As far as the interaction with the terminal is concerned, such payments are identical to one of the variants of EMV contactless. Only in case that HCE (Host Card Emulation) is used, which means that the main processor in the phone rather than a separate chip is performing the transaction, is there essential difference with card-based transactions: even then the transaction is the same, but the key management is different, as short-lived symmetric keys are used, which are only valid for a single transaction.

Another aspect of EMV we do not discuss is EMV Tokenisation. This is the process by which the sensitive account number (PAN) that is used in EMV transactions is replaced with a temporary, less valuable number.

### High Level Reflection on the Design

The age of EMV shows. EMV transactions still ultimately rely on symmetric cryptography (and then typically 3DES rather than AES). Given the capabilities of modern smartcards, using asymmetric crypto would make more sense, and provide stronger security guarantees. Indeed, the more modern variants of EMV use asymmetric crypto, but then in addition to rather than instead of symmetric crypto.

More recent standards for chip cards, for example the international standards for electronic passports (Doc 9303), and the standard for electronic driving licenses (ISO 18013) look far more modern. Such protocols use the notion of a secure channel, which eliminates a lot of potential for problems. Also, e-passports include support for authentication of the terminal by the card, something which EMV protocols do not support.

The fact that EMV does not use some notion of a secure channel is a root cause of a lot of problems. It gives a lot of scope for Man-in-the-Middle attacks, as the attacker can reorder, replay, and change individual messages. With a secure channel this would not be possible. Moreover, such a channel would automatically authenticate all messages and rule out some of the known attacks on EMV, which abuse the fact that some responses of the card (notably reporting whether the PIN code is correct) are not authenticated. The EMV specs do include the specification of a secure tunnel, so-called Secure Messaging, but this is not used in normal EMV transactions, only for interaction between the card and the issuing bank outside normal transactions.

Not surprisingly, backward compatibility between the different protocol variants has proved a source of problems. This is the case in (1) the backward compatibility of contact cards with magstripe, (2) the forced fallback from encrypted to unencrypted offline PIN mode, and (3) the backward compatibility of different types of contactless cards with magstripe cards.

## 2 EMV Contact

This chapter describes the original EMV protocols for ISO/IEC 7816 contact smartcards.

### 2.1 Overview of Literature on EMV Contact

A brief overview of EMV is given in [15], but this mainly discusses the cryptographic primitives and the key infrastructure, and does not go into details about the actual protocol. EMV security is analysed in [54], but only with the view to using it for internet payments.

Researchers at the University of Cambridge have been studying EMV for the past decade. An overview of this research is given in [4]. This research has for instance looked at the EMV protocols and the associated liability shift [3, 5]. The most famous paper, entitled "Chip and PIN is broken" [46], demonstrated a weakness in some EMV configurations where a Man-in-the-Middle attack can fool a terminal in accepting a payment without PIN. More recently, they demonstrated an attack which exploited the use of weak, predictable number generators in some ATMs [10]. Researchers at Cambridge also looked at the security of the EMV API in HSMs [2] and the tamper-resistance of Point-of-Sale terminals [16].

Our own research into EMV started with an attempt to make a formal model of EMV. For this we used F#: we demonstrated that EMV Contact could be formalised in 700 lines of F# code [13, 14] and that this formal model could be analysed with the protocol verification tool ProVerif [8] in combination with FS2PV [7]. This verification inevitably revealed the known security weaknesses of EMV, but did not report new ones. In an effort to systematically look for implementation bugs we then investigated the use of state machine inference to automatically reverse-engineer EMV implementations [1]. We showed it is easy to obtain protocol state machines from cards by black box testing, using standard tools for learning state machines. This revealed a surprising variety between EMV implementations on different cards, but no security flaws.

### 2.2 EMV Basics

The EMV specs for contact smartcards are given in four books [21-24]. These define a highly configurable tool-kit for payment protocols, offering a choice between:

- Three Card Authentication Methods: SDA, DDA, and CDA
- Five Cardholder Verification Methods: none, signature, online PIN, offline unencrypted PIN, and offline encrypted PIN
- Two types of transactions: on- and off-line transactions

Many of these options are again parameterised, possibly using proprietary data and formats. For example, in the case of an online transaction, where the issuer has to authorise the card to complete a transaction, the EMV specs do not prescribe how this works, and every issuer can implement their own proprietary protocol solution.

To determine which EMV applications are available on a card, the terminal can read out the Payment System Environment (PSE). This is a list of EMV applications with corresponding priority that can be found in the file `1PAY.SYS.DDF01` on a card.

#### Key Infrastructure

The essence of the key infrastructure used in EMV is as follows:

- Every card has a unique symmetric key MK_AC that it shares with the issuer. This key is derived from the issuer's master key MK_I using some key diversification scheme. Using this key a session key SK_AC can be computed, based on the Application Transaction Counter (ATC). The ATC is a simple counter on the card, which is increased on every interaction and included as a nonce in security-critical protocol steps to prevent replays.
- The issuer has a public-private key pair (P_I, S_I), and the terminal knows this public key P_I.
- Cards that support asymmetric crypto also have a public-private key pair (P_IC, S_IC) and an associated certificate, signed by the issuer (or the owner of the card scheme).

Most cards nowadays are capable of asymmetric crypto. That EMV still relies on the symmetric keys to a large extent is essentially a legacy issue.

This key set-up provides cards with two mechanisms to prove authenticity of data:

1. All EMV cards can provide MACs (Message Authentication Codes) on messages, using the symmetric keys they share with the issuer. The issuer can check these MACs to verify authenticity of the messages, but the terminal cannot. These MACs are included in the Application Cryptograms (ACs) that the card provides as evidence that it has taken some steps in a transaction.
2. Cards that support asymmetric crypto can also digitally sign messages. Not only the issuer can then check the authenticity of these messages, but also the terminal.

#### 2.2.1 Card Authentication Mechanism (CAM)

The EMV standard defines three card authentication mechanisms: SDA, DDA, and CDA.

- **SDA (Static Data Authentication):** The card provides some digitally signed data (including e.g. the card number and expiry date) to the terminal to authenticate itself. This allows the terminal to check the authenticity of this data, since it knows the issuer's public key. However, this does not rule out cloning. SDA cards are just as susceptible to cloning as mag-stripes.

- **DDA (Dynamic Data Authentication):** DDA cards can do asymmetric crypto and have a public/private key pair, and a signature of the public key to prove its authenticity. DDA then involves a challenge-response mechanism, where the card proves its authenticity by signing a challenge chosen by the terminal using a private asymmetric key. Unlike SDA, this does rule out cloning. A design flaw in DDA is that after authentication of the card, the subsequent transaction is not tied to that authentication, and only uses the card's symmetric key. In other words, the terminal can authenticate the card but cannot verify that the subsequent transaction is actually carried out by that card.

- **CDA (Combined Data Authentication):** CDA repairs this deficiency of DDA. With CDA the card digitally signs all important transaction data, not only authenticating the card, but also authenticating the transaction.

#### 2.2.2 DOL (Data Object List)

An important concept in the EMV specification is that of Data Object List, or DOL. A DOL specifies a list of data elements, and the format of such a list. Example data elements are the card's Application Transaction Counter (ATC), the transaction amount, the currency, the country code, and card- or terminal-chosen nonces.

An EMV card supplies several DOLs to the terminal. Different DOLs specify which data the card expects as inputs in some protocol step (and then also the format that this data has to be in) or which data the card will provide as (signed) output in some protocol step.

The use of these DOLs make EMV highly parameterisable. The choices for DOLs are of crucial importance for the overall security, as they control which data gets signed or MACed, so no security analysis is possible without making some assumptions on the DOLs.

### 2.3 An EMV Protocol Session

An EMV protocol session can roughly be divided into four steps:

1. Initialisation: selection of the application on the smartcard and reading of some data
2. (Optionally) data authentication, by means of SDA, DDA, or CDA
3. (Optionally) cardholder verification, by means of PIN or signature
4. The actual transaction
5. (Optionally) issuer-to-card script processing, which allows issuers to update cards in the field

#### 2.3.1 Initialisation

In the first phase of the EMV session, the terminal obtains basic information about the card (such as card number and expiry date) and the information about the features the card supports and their configurations.

```
T -> C: SELECT APPLICATION
C -> T: [PDOL]
T -> C: GET PROCESSING OPTIONS [(data specified by the PDOL)]
C -> T: (AIP, AFL)
     Repeat for all records in the AFL:
T -> C: READ RECORD (i)
C -> T: (Contents of record i)
```

The protocol starts by selecting the payment application. In response, the card optionally provides a Processing Options Data Object List (PDOL). The PDOL specifies which data, if any, the card wants from the terminal (e.g. Terminal Country Code or amount).

The card then provides its Application Interchange Profile (AIP) and the Application File Locator (AFL). The AIP consists of two bytes indicating the supported features (SDA, DDA, or CDA, offline PIN, etc.) and whether terminal risk management should be performed.

The AFL is a list identifying the files to be used in the transaction. For each file it is indicated whether it is included in the offline data authentication.

The following files are mandatory for the card to have:

- Application Expiry Date
- Application Primary Account Number (PAN)
- Card Risk Management Data Object List 1 (CDOL1)
- Card Risk Management Data Object List 2 (CDOL2)

For cards that support SDA the Signed Static Application Data (SSAD) is also mandatory.

Note that none of the data provided by the card or by the terminal is authenticated at this stage.

#### 2.3.2 Card Authentication

There are three data authentication methods. The AIP tells the terminal which methods the card supports, and the terminal should then choose the "highest" method that both the card and itself support.

**SDA:** On cards that support SDA, the Signed Static Application Data (SSAD) is the signed hash of the concatenation of the files indicated by the AFL, optionally followed by the value of the AIP. For SDA no additional communication is needed, since the data needed to verify the SSAD was already retrieved in the initialisation phase.

**DDA:** For DDA some additional communication is needed. DDA consists of two steps.

First, the certificate containing the card's public key is checked. This certificate also contains the hash of the concatenation of the files indicated by the AFL, so this authenticates the same static data that is authenticated with SDA.

Second, a challenge-response protocol is performed, where the card proves knowledge of the private key matching the public key in its certificate:

```
T -> C: INTERNAL AUTHENTICATE(data specified by DDOL)
C -> T: sign_SIC(ICC Dynamic Data, H(ICC Dynamic Data, data specified by DDOL))
```

The DDOL always has to contain at least a terminal-generated nonce. The ICC Dynamic Data contains at least a time-variant parameter (e.g. a nonce or transaction counter).

**CDA:** Unlike DDA, Card authentication using CDA does not require additional messages, but is part of the actual transaction. With CDA, the Signed Dynamic Application Data (SDAD) is a signature on a card-generated nonce, the CID, the cryptogram, the Transaction Data Hash Code (TDHC) and a terminal-generated nonce:

```
SDAD = sign_SIC(nonce_IC, CID, AC, TDHC, H(nonce_IC, CID, AC, TDHC, nonce_Terminal))
```

Here the TDHC is a hash of the elements specified by the PDOL, the elements specified by the CDOL1, the elements specified by the CDOL2 (in case of the second GENERATE AC command) and the elements returned by the card in the response.

#### 2.3.3 Cardholder Verification

Cardholder verification can be done in several ways: by a PIN, a handwritten signature, or it can simply not be done. The card provides the terminal with its list of CVM Rules, that specify under which conditions which CVMs are acceptable, in order of decreasing preference. The terminal then chooses the CVM to be used.

If cardholder verification is done by means of a PIN, there are three options:

- **Online PIN:** the bank checks the PIN
- **Offline plaintext PIN:** the chip checks the PIN, transmitted in the clear
- **Offline encrypted PIN:** the chip checks the PIN, encrypted before sent to the card

**Offline Plaintext PIN Verification:**

```
T -> C: VERIFY(pin)
C -> T: Success / (PIN failed, tries left) / Failed
```

**Offline Enciphered PIN Verification:**

```
T -> C: GET CHALLENGE
C -> T: nonce_IC
T -> C: VERIFY(encrypt_PIC(pin, nonce_IC, random padding))
C -> T: Success / (PIN failed, tries left) / Failed
```

#### 2.3.4 The Transaction

In the final step, after the optional card authentication and cardholder verification, the actual transaction is performed. Transactions can be offline or online.

- **Offline transaction:** the card provides a proof to the terminal that a transaction took place by means of a Transaction Certificate (TC), which the terminal sends to the issuer later.
- **Online transaction:** the card first provides an Authorisation Request Cryptogram (ARQC) which the terminal forwards to the issuer for approval. If the card receives approval, the card then provides a TC as proof that the transaction has been completed.

In both cases the card can refuse or abort the transaction, providing an Application Authentication Cryptogram (AAC) instead.

**Cryptograms:**

Using the GENERATE AC command, the terminal can ask the card to compute TC, ARQC or AAC. The response always contains:

- the Cryptogram Information Data (CID)
- the Application Transaction Counter (ATC)
- an Application Cryptogram (AC) or proprietary cryptogram

Optionally: the Issuer Application Data (IAD), other proprietary data, and the SDAD (if CDA is requested).

The cryptogram is a MAC computed using SK_AC on a minimum set of recommended data elements: amount, terminal country, terminal verification results, currency, date, transaction type, terminal nonce, AIP and ATC.

```
T -> C: GENERATE AC(TC, cda_requested, data specified by CDOL1)
C -> T: TC = (CID, ATC, MAC, [IAD])
where MAC = MAC_MKAC(amount, terminal_country, terminal_verification_results,
                      currency, date, transaction_type, terminal_nonce, AIP, ATC)
```

The card may refuse to do the transaction offline and generate an ARQC cryptogram instead of the requested TC, forcing the terminal to go online.

In an online transaction the EXTERNAL AUTHENTICATE command is used to pass the issuer's response to the ARQC back to the card.

### 2.4 Known Attacks and Weaknesses of EMV

1. **Mag-stripe cloning using chip information:** Data obtained from the chip may be sufficient to reconstruct the mag-stripe. A good design would have ensured that some information needed for the mag-strip cannot be obtained by the chip.

2. **Reliance on symmetric keys for authenticity:** A fundamental limitation of all versions prior to CDA. The symmetric key is only shared between the card and the back-end, so the terminal cannot check the authenticity of cryptograms from the card.

3. **Cloning SDA cards:** SDA cards can be cloned, and these clones can be used for offline transactions. When offline PIN verification is used, a clone can be programmed to approve any PIN (a "yes-card"). The issuer can spot this fraud because the MACs will be incorrect, but the terminal cannot.

4. **Faking offline transactions with DDA cards:** With a genuine DDA card, a terminal can still be fooled into accepting a fake offline transaction. The root cause is that the terminal does not have the shared key used to compute the MAC in the cryptogram.

5. **Faking offline PIN verification:** A terminal can be fooled into thinking a PIN was correctly entered [46]. The root cause is that the card's reply to say whether the PIN was correct is not authenticated. This attack has been used in practice by criminals [36].

6. **Rollback to unencrypted PIN:** A man-in-the-middle attack can force a rollback to unencrypted offline PIN, which then allows the plaintext PIN code to be observed [6].

7. **Bad random-number generators:** Bond et al. demonstrated an attack which exploited weak, predictable number generators found in some ATMs [10]. An attacker with temporary access to a card could harvest challenge-response data that could be used at a later stage to fool an ATM with a bad random-number generator.

## 3 EMV-CAP

EMV-CAP is a proprietary standard of Mastercard for using EMV banking cards for internet banking. It was also adopted by Visa, under the name Dynamic Passcode Authentication (DPA).

For EMV-CAP, an EMV smartcard is used in a hand-held reader that has a small display and a numeric keyboard. This provides a second-factor to authenticate the user logging in to the bank's website or authorising transactions. The user enters his smartcard, provides his PIN code, and types in some challenge, after which the display provides a response derived from an EMV cryptogram. An additional application is included on the card next to the regular EMV application.

The EMV-CAP readers are typically stand-alone devices but there are some variants connected to a PC or laptop. Some use USB for bi-directional communication (e.g. the IBM ZTIC [55]). Others use one-way optical communication from the laptop to the reader (e.g. Sm@rtTAN-Optic, CrontoSign).

### 3.1 Overview of the Literature on EMV-CAP

EMV-CAP was first reverse-engineered by Drimer et al. [17], who studied versions used by British banks. Szikora and Teuwen then reverse-engineered other variants based on observations of EMV-CAP readers issued by Belgian banks [52]. They also provide a software emulation. Their research revealed a security flaw in Mode 2 + TDS, where a constant challenge (all zeroes) is sent to the card, even though the user has typed in a challenge on the EMV-CAP reader.

### 3.2 EMV-CAP Modes

For an EMV-CAP session, a full EMV transaction is performed by first requesting an ARQC followed by a request for an AAC. This is basically an online EMV transaction that is aborted. The response is typically computed by applying the Issuer Proprietary Bitmap (tag `0x9F56`, called the CAP bit filter) on the concatenation of the PSN, ATC, ARQC and IAD, selecting only part of the bits from these values. The result is converted to digits for the user to enter on the bank's website.

From the perspective of the card, all modes look the same: the card performs a regular EMV transaction that is aborted. The differences are in which parts of the data sent along with the GENERATE AC command are fixed or contain transaction-specific data, and how the response is computed by the reader.

#### 3.2.1 Mode 1 and Mode 3

In Mode 1 the bank provides a challenge to the user. This challenge is sent to the card with the GENERATE AC command in the field for the Unpredictable Number, as specified in the CDOL. The amount and currency code can also be included. If a value is not included it is replaced with all zeroes. The variant where no amount or currency code is set is referred to as Mode 3.

#### 3.2.2 Mode 2

Mode 2 is identical to Mode 1, except that no challenge or additional data is included in the GENERATE AC commands at all, so no user input is required apart from the PIN. The response value is therefore only dependent on the ATC, which makes it possible to harvest these responses in advance.

#### 3.2.3 Mode 2 + TDS

Mode 2 + TDS (Transaction Data Signing) extends Mode 2 with the possibility to sign additional data from the bank in the authorisation. The different data fields from the bank are concatenated and used as input to a CBC-MAC using DES. The key used for this MAC is the ARQC, and the resulting MAC is used instead of the ARQC when applying the bitfilter.

As with regular Mode 2, no transaction related data is sent to the card. So data can be harvested in advance and then used at a later stage to compute the correct response.

### 3.3 Known Attacks and Weaknesses of EMV-CAP

- **Cross channel vulnerabilities:** The PIN code used for the EMV-CAP application is usually identical to the one used for regular EMV transactions. A rogue POS terminal could simultaneously contact the bank and set up an online transfer. Banks typically mitigate this by asking for additional data not present on the chip.

- **Fixed challenge in Mode 2 + TDS:** An obvious weakness is the fixed, predictable challenge (all zeroes), meaning responses could be harvested and used later for internet banking.

- **Overloaded semantics:** Mode 1 might be used both for logging in and signing transactions, where for logging in the transaction amount is set to 0. Logging in and transferring zero euros result in an identical response code.

- **Lack of understandable semantics for the user:** The user does not really know what he is exactly signing. The destination account is not included in the authorisation. Criminals have used this weakness in social engineering attacks.

### 3.4 Usage of EMV-CAP and Some Variants

Drimer et al. describe the EMV-CAP modes used by NatWest and Barclays in the UK [17]. Both banks use Mode 1, but Barclays also uses Mode 2 to log in. Two fields used for the cryptogram generation are Authorized Amount (AA, tag `0x9F02`) and Unpredictable Number (UN, tag `0x9F37`):

1. **identify** - Mode 2, with AA and UN both fixed to zero
2. **respond** - Mode 1, with AA zero and UN the challenge
3. **sign** - Mode 1, with AA the amount and UN the destination account number

All other fields have hard-coded default values. The response is obtained by applying the bit filter to the ARQC returned by the card, providing an 8 digit decimal response.

### 3.5 Internet Banking Fraud in the Netherlands

In the Netherlands, internet banking fraud rose sharply to peak in 2011-2012 and has been drastically reduced since. The reduction in fraud is not due to stronger authentication measures with EMV-CAP readers. Instead, it seems largely due to better monitoring to spot suspicious transactions and to detect money mules.

## 4 EMV Contactless

The EMV contactless specs are publicly available from the EMVCo website. These specs refer to the original EMV contact specs and build on ISO/IEC 14443 for the RFID communication.

Three books (Book A, Book B, Book D) are common for all contactless EMV cards. For Book C (the kernel specification), there are different versions for each card scheme:

- Kernel 1 for Visa and JCB
- Kernel 2 for MasterCard
- Kernel 3 for Visa
- Kernel 4 for American Express
- Kernel 5 for JCB
- Kernel 6 for Discover
- Kernel 7 for UnionPay

### 4.1 Overview of Literature on EMV Contactless

Heydt-Benjamin et al. report the possibility of re-constructing mag-stripes from eavesdropped contactless communication [40]. The possibility of using NFC phones for relay attacks is first described in [37]. Roland and Langer demonstrated a protocol weakness in EMV contactless mag-strip mode which allows cards to be cloned [51]. Emms et al. found a configuration flaw in dual-contact cards issued in the UK: the flaw allows cards to accept the PIN verification check via the contactless interface [19].

### 4.2 Known Attacks and Weaknesses in Contactless EMV Cards

#### 4.2.1 Passive and Active Attacks on the Contactless Interface

One disadvantage of contactless cards is that the card holder does not have to insert his card in a reader to explicitly give consent. Two attack scenarios exist:

1. An attacker could passively eavesdrop on the interaction between card and terminal
2. An attacker could actively interact with a card without the card holder realising

Passive eavesdropping is possible at much larger distances than activation. The largest distance for passive eavesdropping reported in the literature is 18 meters [35]. The largest distance for activation is only 50 cm [38].

#### 4.2.2 Attacks and Weaknesses in Contactless EMV Cards

- **Cloning cards for mag-stripe operations:** On some early RFID credit cards, it was possible to reconstruct the mag-strip using data obtained via the contactless interface [40].

- **Privacy:** People can be tracked by contactless cards and possibly linked to their identity without physical contact. Cards always send out a fixed UID as part of the ISO 14443 anti-collision protocol.

- **Cloning cards for contactless mag-stripe operations:** Some contactless EMV cards support a contactless mag-stripe mode with a dynamic 3 digit code (CVC3). Roland and Langer showed it may still be possible to clone a contactless card in this mode due to problems with unpredictable numbers [51].

- **Contactless PIN verification:** Emms et al. discovered some UK cards were misconfigured, with the VERIFY command available via the contactless interface [19]. A realistic risk is a Denial of Service attack where the attacker blocks a card by contactlessly guessing the PIN 3 times.

- **Relay attacks:** Demonstrated on EMV contactless transactions by several researchers [12, 37, 50, 53]. Phones with NFC support provide readily available hardware. The time-out for contactless terminals is extremely long (above 50 seconds). MasterCard's Kernel 2 specification v2.5 (March 2015) introduces a protocol to make relay attacks harder [28, Section 3.10].

- **High value transactions in foreign currencies without PIN:** Emms et al. suggest it might be possible for an attacker to confuse a card into approving a high value foreign currency transaction without PIN [18].

### 4.3 EMV Contactless Transactions

The EMV contactless specifications specify two modes of operations: EMV Mode and Mag-Stripe Mode. Important differences from EMV Contact:

1. A mag-stripe mode is provided to support older infrastructure
2. Online contactless transactions typically involve only one cryptogram (not two), since the check with the issuer takes place after the card has left the proximity of the reader
3. An additional CVM method is added: Consumer Device CVM

#### 4.3.1 Kernel Selection

To start a contactless transaction the terminal selects an applet on the card. Contactless cards contain a list of AIDs in the Proximity Payment System Environment (PPSE), in the file `2PAY.SYS.DDF01`. The terminal selects the applet with the highest priority that it supports and uses the corresponding kernel specification.

For Visa/JCB Kernel 3: Mag-Stripe Mode is preferred if both terminal and card support it. Cards using Kernel 3 cannot indicate whether they support EMV Mode.

For MasterCard Kernel 2: it is the other way around. Cards cannot indicate support for Mag-Stripe Mode but only whether EMV Mode is supported. If EMV Mode is supported by both terminal and card, it is preferred.

### 4.4 MasterCard PayPass (Kernel 2)

The MasterCard contactless implementation PayPass is specified in Book C-2 [28]. It supports two transaction types: EMV Mode and Mag-Stripe Mode.

Terminals can be configured to only support one mode. Cards can only indicate whether they support EMV Mode. The PayPass M/Chip requirements [44] specify: MasterCard-branded cards must support Mag-Stripe Mode and may support EMV Mode; Maestro-branded cards must support EMV Mode and must not support Mag-Stripe Mode.

#### 4.4.1 MasterCard Contactless Transaction Initialisation

The terminal reads the PPSE, the card responds with available payment applications. The terminal selects the highest-priority application and sends GET PROCESSING OPTIONS. The card responds with AIP (to determine transaction type) and AFL (list of readable files).

#### 4.4.2 MasterCard Contactless Mag-Stripe Mode

Mag-stripe mode is mainly used for backward compatibility. It does not authenticate static data on the card. Cardholder verification without a cardholder device or authentication of transaction data are not possible.

Instead of GENERATE AC, the COMPUTE CRYPTOGRAPHIC CHECKSUM command is sent with the Unpredictable Number as parameter. The card returns the ATC, the CVC3, and optionally the PCII. The CVC3 is a cryptogram calculated over the UN used to construct the Track 1/Track 2 data.

#### 4.4.3 MasterCard Contactless EMV Mode

**Card Authentication:** DDA is no longer supported for contactless transactions. SDA and CDA work as for contact transactions. Older cards may support SDA but new cards must only support CDA [44].

**Cardholder Verification:** A new method called On-Device Cardholder Verification is introduced. If both card and terminal support it and CVM is required, it has priority over the CVM list. The terminal passes "offline (plaintext) PIN was performed" with the GENERATE AC command. The device responds with TC or ARQC only if the cardholder is authenticated, otherwise AAC.

If On-Device CVM is not supported, either online PIN or signature must be performed, depending on capabilities and priorities.

**Completing the Transaction:** The terminal risk management determines whether the transaction should be online or offline. Unlike EMV Contact:

- A TC indicates offline transaction (no online authorisation step follows)
- An ARQC indicates the issuer must authorise online (not followed by a TC)
- An AAC indicates the transaction was aborted

**Torn Transactions:** A procedure to recover interrupted transactions using the RECOVER AC command [28, Section 3.7].

**Relay Protection:** A challenge-response mechanism where the terminal measures the time it takes the card to reply using the EXCHANGE RELAY RESISTANCE DATA command [28, Section 3.10]. Both the random numbers and timings are included in the CDA computation.

**Data Storage:** Terminals can use a "scratch pad" on the card via GET DATA and PUT DATA commands (Standalone) or integrated into existing commands (Integrated).

**Limits:** EMV Mode terminals have additional limits not available for EMV Contact:

- Reader Contactless Floor Limit (amount above which online authorisation is required)
- Reader Contactless Transaction Limit (amount above which transaction is not allowed)
- Reader Contactless Transaction Limit (No On-device CVM)
- Reader Contactless Transaction Limit (On-device CVM)
- Reader CVM Required Limit (amount above which CVM must be performed)

**Comparing EMV Contactless Mode with EMV Contact:**

1. SDA and CDA still used, but DDA no longer is
2. Offline PIN verification no longer considered suitable
3. On-Device Cardholder Verification is supported
4. The second GENERATE AC is no longer supported
5. Torn transactions can be recovered
6. A relay protection protocol is introduced
7. Data Storage feature added for terminals to write/read data to the card
8. Offline card balance reading is offered
9. New limits for contactless/CVM/online decisions
10. When online PIN or signature is used, verification is completed after card interaction

### 4.5 Visa payWave (Kernel 1 and 3)

Visa payWave specifications are in Book C-1 and C-3 [27, 29]. Transactions start with AID selection. The card's response includes the PDOL. In addition to GET PROCESSING OPTIONS, the EXTENDED GET PROCESSING OPTIONS command supports Integrated Data Storage.

Three contactless options in order of descending priority:

1. Mag-Stripe Mode
2. qVSDC Mode
3. VSDC Mode

If none are possible, the terminal falls back to contact chip or magnetic stripe.

#### 4.5.1 Contactless Mag-Stripe Mode

The card provides static information similar to a traditional mag-stripe (Track 2 Equivalent data) plus dynamic information. The terminal can request an online cryptogram. If no cryptogram is requested, the card generates a 3-digit dCVV (dynamic Card Verification Value) based on the PAN, ATC and other card data (no terminal data included).

#### 4.5.2 qVSDC Mode

The number of commands is reduced: the card provides the cryptogram directly with the response to GET PROCESSING OPTIONS (GENERATE AC is not used). The transaction is either:

- **Online:** an ARQC is returned, forwarded to the issuer
- **Offline:** a TC is returned

A new data authentication mechanism called fDDA is used. A signature is computed including a card nonce, but unlike PayPass the signed data does not include the cryptogram. Therefore, an attacker could potentially send a valid SDAD with an invalid AC that would not be discovered until sent to the bank.

#### 4.5.3 VSDC Mode

For Visa's VSDC mode, a regular EMV transaction is performed according to the EMV Contact specifications. The only difference is the communication medium (RFID vs contact).

## Bibliography

[1] Aarts, Poll, de Ruiter. "Formal models of bank cards for free." ICSTW, pages 461-468. IEEE, 2013.

[2] Adida, Bond, Clulow, Lin, Anderson, Rivest. "On the security of the EMV secure messaging API." Security Protocols, pages 147-149. Springer, 2007.

[3] Adida, Bond, Clulow, Lin, Murdoch, Anderson, Rivest. "Phish and chips: Traditional and new recipes for attacking EMV." Security Protocols, LNCS 5087, pages 40-48. Springer, 2009.

[4] Anderson, Murdoch. "EMV: why payment systems fail." Communications of the ACM, 57(6):24-28, 2014.

[5] Anderson, Bond, Murdoch. "Chip and spin." Computer Security Journal, 22(2):1-6, 2006.

[6] Barisani, Bianco, Laurie, Franken. "Chip & PIN is definitely broken." CanSecWest 2011.

[7] Bhargavan, Fournet, Gordon, Tse. "Verified interoperable implementations of security protocols." CSFW, pages 139-152. IEEE, 2006.

[8] Blanchet. "An efficient cryptographic protocol verifier based on Prolog rules." CSFW, pages 82-96. IEEE, 2001.

[9] Blom, de Koning Gans, Poll, de Ruiter, Verdult. "Designed to fail: A USB-connected reader for online banking." NordSec, LNCS 7616, pages 1-16. Springer, 2012.

[10] Bond, Choudary, Murdoch, Skorobogatov, Anderson. "Chip and skim: cloning EMV cards with the pre-play attack." IEEE S&P, pages 49-64. 2014.

[11] Check-In-Phone - Technology and Security, 2008.

[12] Chothia, Garcia, de Ruiter, van den Breekel, Thompson. "Relay cost bounding for contactless EMV payments." FC, LNCS 8975, pages 189-206. Springer, 2015.

[13] de Ruiter. "Lesson learned in the analysis of the EMV and TLS security protocols." PhD thesis, Radboud University Nijmegen, 2015.

[14] De Ruiter, Poll. "Formal analysis of the EMV protocol suite." TOSCA 2011, LNCS 6993, pages 113-129. Springer, 2012.

[15] de Soete, Ward. "EMV." Encyclopedia of cryptography and security, pages 197-202. Springer, 2005.

[16] Drimer, Murdoch, Anderson. "Thinking inside the box: system-level failures of tamper proofing." IEEE S&P, pages 281-295. 2008.

[17] Drimer, Murdoch, Anderson. "Optimised to fail: Card readers for online banking." FC, 5628:184-200, 2009.

[18] Emms, Arief, Freitas, Hannon, van Moorsel. "Harvesting high value foreign currency transactions from EMV contactless credit cards without the pin." ACM CCS, pages 716-726. 2014.

[19] Emms, Arief, Little, van Moorsel. "Risks of offline verify PIN on contactless cards." FC 2013, LNCS 7859, pages 313-321. Springer, 2012.

[20] EMVCo. Book A: Architecture and General Requirements v2.6.

[21-24] EMVCo. Books 1-4: EMV Contact Specifications for Payment Systems v4.3. 2011.

[25] EMVCo. EMV Payment Tokenization Specification. Technical Framework. 2014.

[26] EMVCo. Book B: Entry Point Specifications v2.5. March 2015.

[27-33] EMVCo. Books C-1 through C-7: Kernel Specifications v2.5. March 2015.

[34] EMVCo. Book D: Contactless Communication Protocol v2.6. March 2016.

[35] Engelhardt et al. "Extending ISO/IEC 14443 Type A eavesdropping range using higher harmonics." SmartSysTech, pages 1-8. IEEE, 2013.

[36] Ferradi, Geraud, Naccache, Tria. "When organized crime applies academic results - a forensic analysis of an in-card listening device." J. Cryptographic Engineering, pages 1-11, 2015.

[37] Francis, Hancke, Mayes, Markantonakis. "Practical NFC peer-to-peer relay attack using mobile phones." RFIDSec 2010, LNCS 6370, pages 35-49. Springer, 2010.

[38] Habraken, Dolron, Poll, de Ruiter. "An RFID skimming gate using higher harmonics." RFIDsec 2015, LNCS 9440, pages 122-137. Springer, 2015.

[39] Hancke. "Practical eavesdropping and skimming attacks on high-frequency RFID tokens." J. Comput. Secur., 19(2):259-288, 2011.

[40] Heydt-Benjamin, Bailey, Fu, Juels, OHare. "Vulnerabilities in first-generation RFID-enabled credit cards." FC, LNCS 4886, pages 2-14. Springer, 2007.

[41] ICAO Doc 9303 - Machine readable travel documents. 6th edition, 2006.

[42] Kirschenbaum, Wool. "How to build a low-cost, extended-range RFID skimmer." USENIX Security, pages 43-57. 2006.

[43] Markantonakis, Francis, Hancke, Mayes. "Practical relay attack on contactless transactions by using NFC mobile phones." RFIDsec, 12:21, 2012.

[44] MasterCard. PayPass M/Chip Requirements, July 2013.

[45] MasterCard. Mastercard Best Practices For Mobile Point of Sale Acceptance, November 2014.

[46] Murdoch, Drimer, Anderson, Bond. "Chip and PIN is Broken." IEEE S&P, pages 433-446. 2010.

[47] Ortiz-Yepes. "A review of technical approaches to realize NFC mobile payments." To appear.

[48] Ortiz-Yepes. "A critical review of the EMV Payment Tokenisation Specification." Computer Fraud and Security, pages 5-12. Elsevier, October 2014.

[49] Ortiz-Yepes. "Enhancing Authentication in eBanking with NFC-Enabled Mobile Phones." Master's thesis, TU Eindhoven, 2008.

[50] Roland, Langer, Scharinger. "Applying relay attacks to Google Wallet." NFC Workshop, pages 1-6, February 2013.

[51] Roland, Langer. "Cloning credit cards: A combined pre-play and downgrade attack on EMV Contactless." USENIX WOOT, pages 1-12, 2013.

[52] Szikora, Teuwen. "Banques en ligne: a la decouverte d'EMV-CAP." MISC, 56, 2011.

[53] van den Breekel. "A Security Evaluation and Proof-of-Concept Relay Attack on Dutch EMV Contactless Transactions." Master's thesis, TU Eindhoven, 2014.

[54] Van Herreweghen, Wille. "Risks and potentials of using EMV for internet payments." USENIX Smartcard Technology Workshop, 1999.

[55] Weigold, Kramp, Hermann, Horing, Buhler, Baentsch. "The Zurich Trusted Information Channel." Trust'08, LNCS, pages 75-91. Springer, 2008.
