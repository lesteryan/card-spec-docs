---
title: "Crash and Pay: Owning and Cloning Payment Devices"
standard: EMV Contactless
version: N/A
publisher: Black Hat
topic: Contactless payment cloning, EMV magstripe mode attacks, Apple Pay
---

# Crash and Pay: Owning and Cloning Payment Devices

## Definitions

| Term | Full Name | Description |
|------|-----------|-------------|
| ATC | Application Transaction Counter | Monotonic counter of transactions performed |
| UN | Unpredictable Number | Random number used in transaction |
| CVV/CVC | Card Verification Value (VISA) / Card Verification Code (Mastercard) | Used to prevent alteration of data on the card |
| dCVV/CVC3 | Dynamic CVV (Visa) / CVC3 (MasterCard) | Used to prevent alteration of card data and prevent cloning of cards |
| TTQ | Terminal Transaction Qualifiers (Visa) | Indicates what kind of card verification the terminal supports |
| PAN | Personal Account Number | Account Number assigned to the user |
| PSE | Payment Systems Environment | Tells terminal that the card is a banking card |
| AID | Application Identifier | Tells terminal what brands the card supports (MasterCard, Visa etc.) |
| PDOL | Processing Data Options List | List of tags we need the terminal to send the card (amount, UN etc.) |
| AFL | Application File Locator | Indicate what records the terminal needs to read |
| AIP | Application Interchange Profile | Field to tell the terminal what authentications the card supports |

## The Payment Transaction Flow

### Transaction Initialization

Select PSE and application, then select the specific AID for the card brand.

### Get Transaction Parameters and Records

The terminal reads card records and retrieves processing options needed for the transaction.

### MasterCard Magstripe Transaction

The terminal issues GET PROCESSING OPTIONS and reads records containing track data, certificates, and issuer public keys. The card generates dynamic data signed with the ICC private key.

## A Review of Attacks

### Steal Someone's Card

- This is the major form of fraud from contactless transactions.
- Contactless (and Chip in the US) require no authentication.
- Limited by transaction amounts (e.g. 20 GBP in the UK, AUD$80 in Australia).

### Relay Attack

- Contactless/contact transactions contain no distance bounding protections.
- Made easier with the emergence of native support for Host Card Emulation on Android.

Related work:
- 2007 -- "Keep Your Enemies Close: Distance Bounding Against Smartcard Relay Attacks." Saar Drimer and Steven J. Murdoch @ Cambridge
- 2012 -- "NFC Hacking: The Easy Way" Eddie Lee @ Defcon
- 2015 -- "Relay Attacks in EMV Contactless Cards with Android OTS Devices" Ricardo Rodriguez and Pepe Vila @ HITB

### Card Cloning -- Why?

Cards are mini HSMs:
- Cards have hardware crypto accelerators and key storage.
- Physical protections against attack.
- Small attack surface.
- Normally EAL CC 5+ certified (semiformally designed and tested, includes testing for side-channel attacks).

## Dynamic CVCs

| Key | Name | Description |
|-----|------|-------------|
| `KDCVC3` | ICC Derived Key for CVC3 Generation | Symmetric Key used for generating the CVC3 |
| `MKAC` | ICC Application Cryptogram Master Key | Symmetric Key used to derive the session key for generation of the Application Cryptogram |
| `SKAC` | ICC Application Cryptogram Session Key | Symmetric Key used to generate the Application Cryptogram |

### Dynamic Signing

The transaction cryptogram is generated from:
- PDOL Elements (Amount Authorized, Unpredictable Number, AIP, ATC)
- CDOL Elements (Transaction Data)
- CID, ATC, Issuer Application Data (encrypted by AC Session Key `SKAC`)
- ICC Dynamic Data (ICC Dynamic Number, Cryptogram Information Data, TC or ARQC, Transaction Data Hash Code hashed with SHA-1)
- Signed with ICC Private Key

## Transaction Cloning

- Full chip based EMV transactions take time.
- Requires upstream equipment to support (terminal upgrades, new HSMs etc.).
- The contactless standards include modes to support old equipment and quick transactions.
- Key to the cloning of transactions is the "Magstripe" modes, designed to be used with equipment that can only support magnetic card data.
- MasterCard -- Magstripe Mode
- VISA -- dCVV and CVN17

## Cloning MasterCard Transactions

### Magstripe Mode

- Magstripe mode consists of the terminal generating track data similar to the physical magstripe.
- The card generates a dynamic CVV that the terminal inserts into the track.
- This is sent off to the payment processor for verification.
- The weakness is how the CVVs are generated.

### Compute Cryptographic Checksum

| CLA | INS | P1 | P2 | Lc | Data | Le |
|-----|-----|----|----|----|------|----|
| `2A` | `8E` | `80` | Var. | UDOL related data | |

The CVC3 is computed using 3DES with:
- `eIMKcvc3(PAN)` -- Issuer derived key
- `IVCVC3` -- Initial vector
- Unpredictable Number
- Card ATC

### Forming the UN

Length of UN = `NumBitsSet(Ktrack) - Ttrack`

- `Ktrack` = Number of non zero bits in the track 1 bit map
- `Ttrack` = Number of digits of ATC to be included

CVV is formatted as Binary Coded Decimal:
- 4 bytes binary = 2^32 values = 4,294,967,296
- 4 bytes BCD = 10^8 values = 100,000,000
- UN length of 2 = 10^2 values = 100

### How to Clone a Transaction

1. Read and copy card records
2. Generate dictionary of COMPUTE CRYPTOGRAPHIC CHECKSUM responses for all possible terminal random numbers
3. Flip the M/CHIP support bit (tag `82`)
4. Replay stored records to the terminal
5. Look up UN returned by the terminal in the dictionary
6. Collect purchase and get out of there

Tool: https://github.com/peterfillmore/Check-Paypass-Random-Number

### Fixes

- Attack can be detected on the card issuer's side (ATC will jump).
- Card issuers need to issue cards with UN lengths of at least 4.
- Issuers should prompt for a second factor of authentication on failed transaction (PIN, Insert Chip Card).
- Payment Processors should reject non M/Chip transactions over contactless.
- Terminals must be tested on RNG generation.

## Cloning a VISA

### VISA Modes

| Mode | Description |
|------|-------------|
| Dynamic CVV (dCVV) | Legacy magstripe equivalent mode. Terrible, broken on release. |
| Cryptogram Version Number 17 (CVN17) | Updated magstripe equivalent mode. Lot better than dCVV. |
| Quick VSDC (qVSDC) | Reduced EMV mode. Defined in standard for speed. |
| VSDC | Full EMV mode (i.e. CDA). Slower -- requires card to be in field for complete transaction. |

Terminal Transaction Qualifier (`9F66` TTQ) determines which mode is used.

### dCVV Cloning

1. Read and copy card records
2. Turn the magstripe bit on (set AIP bytes to `0x0080`)
3. Replay stored records to the terminal
4. Collect purchase and get out of there

### dCVV Prevention

- Requires explicit support from the terminal.
- This mode has been obsoleted by the CVN17 method.
- Payment processor should disable dCVV mode on the terminal.
- Issued cards should not support this mode.

### CVN17

- Uses the GET PROCESSING OPTIONS command to generate the Application Cryptogram.
- Cryptogram is transmitted separately from the track data.
- Also contains amounts, currency and a terminal UN.

## Inbuilt EMV Issues

### Terminals

- EMV-only terminals require no tamper resistance.
- Certification only covers interoperability (does the terminal play well?).
- Terminals are not required to be tested for any logical security.
- Update mechanisms are not defined by EMVco.

### Unpredictable Numbers

- UNs are an integral part of EMV security, yet:
  - UN is not defined to be generated by a cryptographic random number source.
  - Frequently will include a date or counter value.

## Apple Pay

### Hardware

- AMS AS3923 Power Booster
- NXP 65v10 (PN548) -- NFC Controller
- Secure Element

### Software Stack

| Layer | Components |
|-------|-----------|
| Applications | Passkit, PasskitUI |
| Frameworks | Nearfield.framework, Passkit.Framework |
| Daemons | nfcd, seld, passd |
| Hardware Drivers | PN548_HAL.dylib, PN548_API.dylib, PN548.dylib |

### Secure Element

- Holds the token, keys, certificates and commands needed to perform a transaction.
- Can be managed remotely by the issuer.
- Loaded over a remote connection by the card issuer.

### PN548 Controller

- Handles the rest of the transaction.
- Interfaces with the secure element to perform the transaction.
- Performs the transaction by itself.
- Returns the necessary values back as EMV data to the Nearfield.Framework to form the payment token.

### PKPaymentToken

Contains: Transaction ID, Payment Network, Payment Token Data, Signature, Encrypted Payment Data (Expiry Date, PAN, EMV Data).

Reference: https://github.com/beatty/applepay_crypto_demo

### Is Apple Pay Vulnerable?

Yes, but with caveats:
- The NFC controller handles all the transaction when enabled.
- However either the user has to authorize the payment with Touch ID or passcode, or using a jailbroken device with malware that has enabled the transaction.
- Additionally any purchase over the contactless limit will be verified through "Consumer Device Cardholder Verification Method" (CDCVM).

## Tools Used

### ACR-122U

- Around AUD$60 off eBay.
- Reads lots of stuff.
- Fickle -- loves to crash, horrible drivers.
- Can be made to support card emulation.
- Limitations: limited APDU length (~260 bytes), stuck with what the interface chip gives you, no command chaining support.

### Proxmark 3

- Available for around US$200.
- Supports 125/134KHz, 13.56MHz.
- FPGA handles raw signals, ARM handles higher protocol stuff.
- Super powerful / super painful.
- API is a bit hairy.
- Lots of bugs but good development community.

Fork for EMV: https://github.com/peterfillmore/proxmark3

### Android Phones with NFC

- Prior to 4.4.4 (KitKat) Card Emulation not officially supported (CyanogenMod lets you).
- NXP chip supports emulation but not in official AOSP; watch out for pre-2013 Android NFC phones.
- Broadcom chip does support it, added in Nexus 4, Samsung Galaxy S4 etc.
- Better than ACR-122U (less buggy) but limited by chip support -- can't spoof UID, limited by internal buffer lengths (2472 in Nexus 4).

## Software Developed

### Additions to RFIDiot

https://github.com/peterfillmore/RFIDIOt

Scripts to perform contactless transactions:

MasterCard:
- `python ChAP-paypass.py -dv -C MSR` (MagStripe)
- `python ChAP-paypass.py -dv -C MCHIP` (M/Chip)

VISA:
- `python ChAP-paywave.py -dv -C dCVV`
- `python ChAP-paywave.py -dv -C CVN17`
- `python ChAP-paywave.py -dv -C fDDA0`
- `python ChAP-paywave.py -dv -C EMV`

### NFC Fuzzing

https://github.com/peterfillmore/EMVFuzzer

- Work in progress.
- Uses Sulley generated text files as input.
- Requires a rooted phone -- need to programmatically power cycle the NFC from the command line.

## Key Takeaways

- You can't clone cards (economically).
- You can clone transactions.
- Legacy support reduces EMV security.
- Random numbers aren't random.
- Current standards do not mitigate these attacks sufficiently.
- EMV Terminals and software are a huge worry.
- Apple Pay is a solid implementation of existing technologies.

## Credits and References

- "Don't Stand So Close To Me, An analysis of the NFC attack surface" -- Charlie Miller
- "PinPadPwn" -- Nils & Rafael Dominguez Vega, 2012
- "Credit Card Fraud - The Contactless Generation" -- Kristian Paget, 2012
- "Mission Mpossible" -- Nils and Jon Butler, 2013
- "Cloning Credit Cards: A combined pre-play and downgrade attack on EMV Contactless" -- Michael Roland, 2013
- Standards: http://www.emvco.com
- Utilities: http://www.emvlab.org/tlvutils/
- http://www.cl.cam.ac.uk/research/security/
