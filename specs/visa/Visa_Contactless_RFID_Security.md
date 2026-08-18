---
title: "Contactless Payments: EMV Security and Relay Attacks"
publisher: University of Birmingham
topic: EMV contactless payment security, relay attacks, payWave, PayPass
---

# Contactless Payments: EMV Security and Relay Attacks

Joeri de Ruiter, University of Birmingham (some slides borrowed from Tom Chothia)

## What is EMV?

Standard for communication between chip-based payment cards and terminals. Developed and maintained by EMVCo (owned by Visa, Mastercard, JCB, American Express).

- Initiated in 1993
- Worldwide over 1.5 billion cards
- Variants for contactless and internet banking
- Required for Single Euro Payment Area (SEPA)

## Why EMV?

Reducing fraud by:

- Skimming
- Stolen credit cards used with forged signatures
- Card-not-present fraud (EMV-CAP)

Liability shift:

- Merchant: if no EMV is used
- Customer: if PIN is used

## Complexity

Specification over 700 pages (4 books):

- Book 1 - Application Independent ICC to Terminal Interface Requirements
- Book 2 - Security and Key Management
- Book 3 - Application Specification
- Book 4 - Cardholder, Attendant, and Acquirer Interface Requirements
- Additional proprietary specifications

Many options:

- 3 card authentication methods
- 5 cardholder authentication methods
- 2 types of transactions

Everything can be parameterised using Data Object Lists (DOLs).

## Key Set-up

Card and issuer/bank: symmetric key (3DES)

- Authenticate transactions to bank
- Usually bank has master key and card a derived key

Payment scheme: asymmetric keypair (RSA)

- Authenticate issuers

Issuer: asymmetric keypair (RSA)

- Authenticate cards

Cards (optional): asymmetric keypair (RSA)

- Authenticate cards/transactions to terminal

Terminal holds:

- Payment scheme's public keys

Card holds:

- Issuer's public key certificate signed by payment scheme
- Card's public key certificate signed by issuer

## Communication

ISO 7816, Master-slave, using Application Protocol Data Units (APDUs).

Command APDU structure:

| CLA | INS | P1 | P2 | Lc | Data | Le |
|-----|-----|----|----|----|----- |----|

Response APDU structure:

| Data | SW1 | SW2 |
|------|-----|-----|

Example - VERIFY command:

```
> 00 20 00 80 08 24 12 34 FF FF FF FF FF
```

- `00 20` - VERIFY
- `00 80` - Plaintext PIN
- `08` - Length data
- `24 12 34 FF FF FF FF FF` - Data

```
< 90 00
```

- PIN code correct

## EMV Session

1. Initialisation
2. Card authentication
3. Cardholder verification
4. Transaction
5. (Scripting)

### Initialisation

- Read file `1PAY.SYS.DDF01` - contains list of EMV applets on card
- Select EMV applet - Processing Options Data Object List (PDOL) returned indicating data the reader must provide to the card
- Send GET PROCESSING OPTIONS command:
  - Send data specified in PDOL
  - Application Interchange Profile (AIP) and Application File Locator (AFL) returned
  - AIP indicates support for data authentication methods
  - AFL lists available files

### Card Authentication

**Static Data Authentication (SDA)**

- Static data signed by issuer in Signed Static Authentication Data (SSAD)
- Data to be included indicated in AFL and optionally the AIP added

Flow: Terminal sends READ RECORD, card returns `Sig((PAN, PAN Seq.nr., ...), skBank)`

**Dynamic Data Authentication (DDA)**

- Public key cryptography used
- Challenge/response mechanism
- Challenge data specified by Dynamic Data Authentication Data Object List (DDOL)

Flow:

1. Terminal sends READ RECORD, card returns `Sig((PAN,..,pkCard), skBank)`, DDOL
2. Terminal sends INTERNAL AUTH with `nonceT`, card returns `Sig((nonceT, nonceK), skCard)`

**Combined Data Authentication (CDA)**

- Transaction data signed
- Data from PDOL, CDOL1, (CDOL2) and other data returned in GENERATE AC command

Flow:

1. Terminal sends READ RECORD, card returns `Sig((PAN,..,pkCard), skBank)`, CDOL1
2. Terminal sends GENERATE AC with amount, nonceT, etc., card returns `Sig((amount, nonceT,.., AC), skCard)`

### Cardholder Verification Methods (CVM)

Based on a list of rules in the CVM List:

- None
- Signature
- PIN code (offline with or without encryption, or online)

Example CVM List:

| Rule | Condition | Method | If Unsuccessful |
|------|-----------|--------|-----------------|
| 0 | Unattended cash | Enciphered PIN verified online | Apply succeeding CV rule |
| 1 | Manual cash | Enciphered PIN verified online | Fail cardholder verification |
| 2 | Terminal supports CVM | Enciphered PIN verification performed by card | Fail cardholder verification |
| 3 | Terminal supports CVM | Enciphered PIN verified online | Fail cardholder verification |
| 4 | Always | Plaintext PIN verification performed by card | Fail cardholder verification |

Plaintext PIN verification flow: Terminal sends `VERIFY '1234'`, card returns `OK (9000)`.

### Transaction

Three different application cryptograms:

- **Transaction Certificate (TC)** - Transaction approved
- **Authorisation Request Cryptogram (ARQC)** - Online authorisation requested
- **Application Authentication Cryptogram (AAC)** - Transaction declined

Data used in GENERATE AC command specified by Card Risk Management Data Object Lists (CDOL1 and CDOL2). Issuer-specific MAC over transaction data and Application Transaction Counter (ATC) using session key derived from symmetric key and ATC.

**Offline transaction:**

- Terminal requests a TC in the GENERATE AC command
- Card replies with a TC or AAC

**Online transaction:**

- Terminal initiated: Terminal requests an ARQC and card replies with an ARQC or AAC
- Card initiated: Terminal requests a TC and card replies with an ARQC
- Terminal forwards ARQC to the issuer and receives an Authorisation Response Code (ARC) in return
- The ARC is included in the EXTERNAL AUTHENTICATE or the second GENERATE AC command to authenticate the issuer to the card
- Card replies with a TC or AAC

## Attacking Smartcards

- No direct copying possible
- Eavesdropping on communication (existing hardware used for pay TV and SIM cards)
- Active / wedge attacks (modifying traffic between card and terminal)

### Known Weaknesses

**Skimming**

- Data on magnetic stripe also on chip
- Fake e.dentifiers ABN AMRO replaced in branches (2008, 2009; 1.5 million euro damages)
- Download-card

**Cloning SDA cards**

- Possible for offline transactions
- Only static data authenticated
- Yes-card: all PIN codes accepted
- SDA no longer allowed for offline capable cards

**DDA man-in-the-middle attack**

- Possible for offline transactions
- Terminal cannot determine authenticity of a transaction
- Transaction not connected to card authentication

Flow: MitM intercepts INTERNAL AUTH/GENERATE AC exchange; card signs `(nonceT, nonceK)` with `skCard` but AC is generated independently.

**"Chip & PIN is broken" [Murdoch et al. 2010]**

- Possible for both offline and online transactions
- If card is not blocked and transactions without PIN are accepted
- Man-in-the-middle attack: all PIN codes accepted

Source: https://www.cl.cam.ac.uk/research/security/banking/nopin/

**"Chip & PIN is definitely broken" [Barisani et al. 2011]**

- Rollback to plaintext PIN by modifying the CVM List
- Possible to perform an online transaction in case of failed data authentication
- Terminals in the Netherlands patched
- Attack was still possible (detected in backend)

## EMV-Contactless

4 books:

- Book A: Architecture and General Requirements
- Book B: Entry Point
- Book C: Kernel Specification (7 variants)
- Book D: Contactless Communication Protocol

Uses ISO 14443. All EMV applications listed in `2PAY.SYS.DDF01`.

### MasterCard PayPass

Kernel 2. Supports EMV mode and Mag-stripe mode.

**EMV mode:**

- No DDA
- Only one application cryptogram for online transactions
- Torn transactions can be restored using RECOVER AC command
- Terminal can store data on card in 'scratch pad'

EMV mode flow:

1. SELECT `2PAY.SYS.DDF01` -> AIDs of all payment applets
2. SELECT MasterCard PayPass AID -> PDOL
3. GET PROCESSING OPTION -> AIP, AFL
4. READ RECORD -> PAN, issuer cert., card cert., CDOL1, ...
5. GENERATE AC (Unpredictable Number, ..) -> SDAD, ATC

Cryptogram computation:

```
Ks = Enc_Kcard(ATC)
AC = MAC_Ks(amount, ATC, currency, UN, ..)
SDAD = Sign(AC, amount, ATC, currency, UN, ..)
```

**Mag-stripe mode:**

- Backwards compatibility for old mag-stripe systems
- COMPUTE CRYPTOGRAPHIC CHECKSUM command to generate CVC3 (Card Verification Code)
- CVC3 based on: Unpredictable Number (UN), Application Transaction Counter, Secret Key
- CVC3 and UN used to construct valid mag-stripe data

**Pre-play attack on mag-stripe mode** ["Cloning Credit Cards: A combined pre-play and downgrade attack on EMV Contactless", Roland and Langer, 2013]:

- Unpredictable Number provided in BCD notation
- Card indicates length of UN (1 to 3 digits in practice)
- Fallback possible to mag-stripe mode or shorter UN

### Visa payWave

Kernel 1 and 3. Supports EMV modes (VSDC and qVSDC) and Mag-stripe mode (MSD).

- VSDC uses original EMV with minor changes
- qVSDC is quite different from original EMV:
  - Minimises number of messages
  - Uses fDDA (fast DDA)
  - No separate command for cryptogram generation
- No offline plaintext PIN allowed

**qVSDC (offline) flow:**

1. SELECT `2PAY.SYS.DDF01` -> AIDs of all payment apps
2. SELECT Visa app ID -> PDOL
3. GPO (amount, currency, UN, ...) -> ATC, AC, SDAD, PAN
4. READ RECORD -> Certificates
5. READ RECORD -> PAN, ..., Nc

PDOL example (tag 9F38, length 0x18):

| Tag | Length | Description |
|-----|--------|-------------|
| 9F66 | 04 | Card Production Life Cycle |
| 9F02 | 06 | Amount, Authorised (Numeric) |
| 9F03 | 06 | Amount, Other (Numeric) |
| 9F1A | 02 | Terminal Country Code |
| 95 | 05 | Terminal Verification Results |
| 5F2A | 02 | Transaction Currency Code |
| 9A | 03 | Transaction Date |
| 9C | 01 | Transaction Type |
| 9F37 | 04 | Unpredictable Number |

Cryptogram computation:

```
Nc = generated nonce
Ks = Enc_Kbank(ATC)
AC = MAC_Ks(amount, currency, UN, ..)
SDAD = Sign(amount, currency, UN, Nc, ..)
```

The shop reader checks the signature on the SDAD data. If correct, it accepts the payment and sends the AC to the bank. The bank checks the AC and transfers the money.

**MSD mode:**

- Mag-stripe data returned in response to GET PROCESSING OPTIONS or READ RECORD command
- Option for dynamic CVV (dCVV) based on account number and transaction counter

### PIN Verification on Contactless

On certain cards PIN verification is still enabled. Found by Emms et al. and students from Nijmegen.

"The dangers of verify PIN on contactless cards" [Emms et al. 2012]:

- Possible to guess two PIN codes for free
- Or perform denial-of-service attack

## Relay Attacks

- Reader to interact with victim's card
- Emulator to use at shop's terminal
- Requires good timing
- Demonstrated several times before

References:

- "Practical NFC peer-to-peer relay attack using mobile phones" - Lishoy Francis, Gerhard Hancke, Keith Mayes, and Konstantinos Markantonakis. Proceedings of the 6th International Conference on Radio Frequency Identification: Security and Privacy Issues, RFIDSec'10.
- "The dangers of verify PIN on contactless cards" - M. Emms, B. Arief, T. Defty, J. Hannon, F. Hao, and A. van Moorsel. Technical report CS-TR-1332.

### Implementation

Two Android devices (before Android 4.4 using CyanogenMod, now using host-based card emulation). Cheap, easily available, not suspicious.

Relay is faster than genuine card using caching (ABN Amro, Dutch):

- Time for card to complete a purchase: 637ms
- Time for relay to complete a purchase: 627ms

### Relay Flow with Phones

```
Shop <-> Phone1 <-> Phone2 <-> Card
```

1. Phone1 sends SELECT to Shop, receives AIDs
2. Phone2 sends SELECT AID to Card, receives PDOL
3. Phone1 sends GPO (UN, amount) to Shop
4. Phone2 sends GPO to Card, receives ATC, AC, SDAD, PAN
5. Phone1 forwards AC, SDAD to Shop
6. Phone1 sends READ1 to Shop, receives static data
7. Phone2 sends READ2 to Card, receives SSAD, Nc
8. Phone1 forwards SSAD, Nc to Shop

Only the relay hop adds time delay.

### Payment Using Phones

Same protocols as contactless cards. Key management on untrusted device via:

- Secure element
- SIM-card
- Whitebox crypto

On-device cardholder verification. EMV tokenisation.

## Stopping Relay Attacks

### Idea 1: Full Transaction Timeout

Relaying all messages takes over a second. The transaction should complete in under 500ms. Can we stop relay attacks by adding a time out to the reader?

### Idea 2: Time-bound the Crypto Message

Time-bound the important crypto message:

- GET PROCESSING OPTIONS for Visa's payWave
- GENERATE AC for Mastercard's PayPass

Problem: these steps require the card to do crypto, which shows more variance than any other messages.

- Fastest payWave GPO: 105ms
- Slowest payWave GPO: 364ms
- Relay of fastest response: 208ms

### Key Observation

The non-crypto messages are predictable and therefore can be time-bound. But in the current protocols all non-crypto messages can be cached. The protocol must be tweaked so there is a non-crypto message that can be time-bound.

### PaySafe Protocol

A modified protocol ("PaySafe") introduces a time-bounded non-crypto challenge.

**PaySafe Timing:**

- Time for cards to respond to a message of this length: 28 to 36ms
- Time to relay a message of this length: 100ms
- Reader times out after 80ms
- No phone or USB reader will be able to relay this message
- Faster purpose-built hardware costs tens of thousands of dollars
