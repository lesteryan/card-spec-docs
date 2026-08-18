---
title: "EMV Talk — 29C3"
date: "2012"
authors: "Tim Becker"
publisher: "29th Chaos Communication Congress"
topic: "EMV protocol walkthrough: live card communication examples, APDU traces, vulnerability demos"
---

# EMV Talk — 29C3

## Motivation

- No hacks, nothing new — really old, actually
- Basics, specs, TLAs
- Crypto fundamentals

## Specifications

### PC/SC

- Originally Windows, supported on most OS
- Bindings for most languages
- Resources:
  - https://github.com/costan/smartcard
  - https://github.com/a2800276/29c3
  - http://www.openscdp.org/scsh3/

### ISO 7816

**ISO 7816-3**: Cards with contacts — Electrical interface and transmission protocols

**ISO 7816-4**: Organization, security and commands for interchange

#### ATR (Answer to Reset)

- Describes physical card characteristics
- Contains "historical bytes"

#### APDU: Application Protocol Data Unit

Structure:

```
CLA | INS | P1 | P2 | Lc | Data | Le
```

Example — SELECT command:

```
00 A4 04 00 07 A0 00 00 00 03 10 10
```

- Just a bunch of bytes

#### T=0 vs T=1

- Low-level communication: UART, character vs. block
- Key facts:
  - T=0 cannot send and receive data in one APDU
  - Difference does not matter in practice
  - Nobody uses T=1

### EMV Specifications

Source: http://www.emvco.com

**Book 1** — Basics, review of ISO 7816-3 and ISO 7816-4

**Book 2** — Security and Key Management:
- Cryptograms and Certificates (not X.509!)
- Keys and Key Derivation

**Book 3** — Application Specification (most important):
- EMV APDUs and functionality
- Data Dictionary

**Book 4** — Cardholder, Attendant and Acquirer Interface Requirements

### X.690 / ASN.1

- Everything is TLV (BER encoded)
- Reference: EMV Book 2 Data Dictionary
- Spec: http://www.itu.int/ITU-T/studygroups/com17/languages/X.690-0207.pdf

### CPS (Common Personalization Specification)

Industry standard describing how data is personalized onto the card. Provides insight into data arrangement.

### CPA (Common Payment Application)

Books 1-4 describe a "Framework" to create payment applications. CPA describes a concrete implementation (CCD).

### M/Chip and VSDC

- Proprietary, not publicly available (except from Chinese PDF sharing sites)
- https://technologypartner.visa.com/Library/Specifications.aspx

## Transaction Flow

1. Shake Hands (Application Selection)
2. Worst first date ever (Read Application Data)
3. Confirm data (Offline Data Authentication)
4. Confirm cardholder (Cardholder Verification)
5. Seal the deal (Transaction Decision / Cryptogram)

## GET PROCESSING OPTIONS

- Terminal sends PDOL (Processing Data Object List) data
- Card returns AIP (Application Interchange Profile) and AFL (Application File Locator)

### AFL Structure

Example AFL response:

```
08 01 01 00 10 01 03 00 18 01 02 01
```

AFL is a list of 4-byte entries indicating what data to read from the card:

| Byte | Meaning |
|------|---------|
| 1 | Five MSBs = SFI (Short File Identifier) |
| 2 | First record number to read |
| 3 | Last record number to read |
| 4 | Number of records for offline data authentication |

Example parsing:

```
Byte 1 values:
  0x08 = 0000 1000 → SFI 1
  0x10 = 0001 0000 → SFI 2
  0x18 = 0001 1000 → SFI 3

Decoded:
  SFI 1: from rec #1 to rec #1
  SFI 2: from rec #1 to rec #3
  SFI 3: from rec #1 to rec #2
```

## Application Data

### Service Code (ISO 7813 Section 7.5)

### Application Usage Control (EMV Book 3, Section 10.4.2)

Indicates restrictions limiting the application geographically or to certain types of transactions.

Example value: `FF80` (see EMV Book 3 Annex C2)

### CVM List (Cardholder Verification Method)

Reference: EMV Book 3, Section 10.5

Example:

```
00 00 00 00 00 00 00 00 01 03 1E 03 02 03 1F 00
```

Structure:
- First 8 bytes: Amount 1 and Amount 2 (seldom used)
- Remaining: variable-length list of 2-byte CV Rules

Each CV Rule = CVM code (1 byte) + condition code (1 byte):

| CVM Code | Meaning |
|----------|---------|
| `01` | Plaintext PIN verification performed by ICC |
| `1E` | Signature (paper) |
| `02` | Enciphered PIN verified online |
| `1F` | No CVM required |

| Condition Code | Meaning |
|----------------|---------|
| `03` | If terminal supports the CVM |
| `00` | Always |

### Issuer Action Codes (EMV Book 3, Annex C5)

```
IAC Default:  F0 40 00 88 00
IAC Denial:   00 10 00 00 00
IAC Online:   F0 40 00 98 00
```

## Offline Data Authentication

### Getting the Issuer's Public Key (EMV Book 2, Section 6.3)

1. Scheme CA certificates are bootstrapped in terminal, identified by Certification Authority Public Key Index on card
2. Issuer Certificate (signed by CA) is on card — contains part of Issuer Modulus, combined with Issuer Public Key Remainder

#### Decrypted Issuer Certificate structure:

```
6a 02 47 61 73 ff 12 30   00 02 90 01 01 70 01 bd
ba db 8e c4 f4 89 c0 d6   0e 14 63 2c ce aa 41 c8
df d1 2e cf 36 51 db 4c   84 7d ba 8c 75 5d 6e 2f
46 2c fd 99 e1 75 61 ee   6e 6a c6 0f 31 58 57 90
c6 f9 5f 06 5e 7d 2a 2c   73 19 07 0b fc b9 44 8b
51 27 b6 c9 09 63 de 7f   62 11 fd 34 eb aa 00 47
50 62 81 47 a8 d4 db 9a   a9 0d a8 16 de a9 8a 99
8f 2f 96 ee a5 79 30 88   b0 e4 f5 7c 06 fb 86 bc
```

Layout:
- `6A` = Header
- Expiration date field
- Leftmost digits of the Issuer Public Key (middle portion)
- SHA-1 hash of Issuer PK data (last 20 bytes before trailer)
- `BC` = Trailer

### SDA (Static Data Authentication) — EMV Book 2, Section 5.4

Issuer Certificate contains hash of data to be verified.

Signed data format example:

```
6a 03 01 da c5 bb bb bb   bb bb bb bb bb bb bb bb
bb bb bb bb bb bb bb bb   bb bb bb bb bb bb bb bb
bb bb bb bb bb bb bb bb   bb bb bb bb bb bb bb bb
bb bb bb bb bb bb bb bb   bb bb bb bb bb bb bb bb
bb bb bb bb bb bb bb bb   bb bb bb bb bb bb bb bb
bb bb bb bb bb bb bb bb   bb bb bb 99 d7 b7 55 50
aa fc fb 90 67 21 96 ad   79 a6 f4 6f 37 25 3b bc
```

- `BB` bytes = padding
- Last 20 bytes before trailer = SHA-1 hash of signed data (records indicated by AFL)

### ICC Public Key Certificate

- ICC PK Certificate (signed by Issuer) contains card's public key (if DDA/CDA supported)
- ICC PIN PK Certificate (signed by Issuer) contains key for PIN encipherment (optional)

### DDA (Dynamic Data Authentication)

- Card signs random challenge (DDOL) provided by terminal using ICC private key
- Uses INTERNAL AUTHENTICATE command

## Cardholder Verification

VERIFY command used for PIN entry.

## Transaction Decision (GENERATE AC)

### CDOL1 (Card Risk Management Data Object List 1)

Reference: EMV Book 3, Section 6.5.5.1

```
9F02 06  Amount, Authorised (Numeric)
9F03 06  Amount, Other (Numeric)
9F1A 02  Terminal Country Code
95   05  Terminal Verification Results
5F2A 02  Transaction Currency Code
9A   03  Transaction Date
9C   01  Transaction Type
9F37 04  Unpredictable Number
```

### First GENERATE AC Response (EMV Book 3, Section 6.5.5.4)

```
80 00 03 8D E6 D3 FD F1 F1 D9 5B 06 01 0A 03 A4 10 00
```

| Field | Value |
|-------|-------|
| CID | `80` (ARQC — go online) |
| ATC | `00 03` |
| Cryptogram | `8D E6 D3 FD F1 F1 D9 5B` |
| IAD including CVR | `06 01 0A 03 A4 10 00` |

### CDOL2 (Card Risk Management Data Object List 2)

Reference: EMV Book 3, Section 6.5.5.4

```
8A   02  Authorisation Response Code
9F02 06  Amount, Authorised (Numeric)
9F03 06  Amount, Other (Numeric)
9F1A 02  Terminal Country Code
95   05  Terminal Verification Results
5F2A 02  Transaction Currency Code
9A   03  Transaction Date
9C   01  Transaction Type
9F37 04  Unpredictable Number
```

### Second GENERATE AC Response

```
40 00 03 9E 76 73 7A 43 7B 9E 2D 06 01 0A 03 64 14 00
```

| Field | Value |
|-------|-------|
| CID | `40` (TC — transaction approved) |
| ATC | `00 03` |
| Cryptogram | `9E 76 73 7A 43 7B 9E 2D` |
| IAD including CVR | `06 01 0A 03 64 14 00` |

Reference: EMV Book 3, Annex C.7.3 (CCD)

## Conclusion

- Old protocol, widely used
- Wrong risks mitigated
- Security by obscurity
- Reluctance to part with legacy
