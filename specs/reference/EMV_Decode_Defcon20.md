---
title: Decoding EMV Data
standard: EMV 4.3
version: N/A
publisher: DEF CON 20
topic: EMV TLV data decoding and magnetic stripe formats
---

# Decoding EMV Data

## Reading EMV Records

READ RECORD Command [EMV 4.3, Book 1, 11.2]

## TLV Format

TLV items consist of a tag (1 or more bytes, up to three is common), a length (1 or more bytes, up to two is common), and a value.

### Decoding the Tag Field

Tag field structure (first byte) [EMV 4.3, Book 3, Annex B]

Tag field structure (subsequent bytes) [EMV 4.3, Book 3, Annex B]

### Decoding the Length Field

"When bit b8 of the most significant byte of the length field is set to 0, the length field consists of only one byte. Bits b7 to b1 code the number of bytes of the value field. The length field is within the range 1 to 127. When bit b8 of the most significant byte of the length field is set to 1, the subsequent bits b7 to b1 of the most significant byte code the number of subsequent bytes in the length field. The subsequent bytes code an integer representing the number of bytes in the value field. Two bytes are necessary to express up to 255 bytes in the value field." [EMV 4.3, Book 3, Annex B]

## EMV Tag Dictionary

Data Elements Dictionary [EMV 4.3, Book 3, Annex A1]

## Magnetic Stripe Format

### Track 1 Format

- Start sentinel -- one character (generally `%`)
- Format code=`B` -- one character (alpha only)
- Primary account number (PAN) -- up to 19 characters. Usually, but not always, matches the credit card number printed on the front of the card.
- Field Separator -- one character (generally `^`)
- Name -- 2 to 26 characters, surnames separated by space if necessary, Surname separator: `/`
- Field Separator -- one character (generally `^`)
- Expiration date -- four characters in the form `YYMM`
- Service code -- three characters
- Discretionary data -- may include Pin Verification Key Indicator (PVKI, 1 character), PIN Verification Value (PVV, 4 characters), Card Verification Value or Card Verification Code (CVV or CVC, 3 characters)
- End sentinel -- one character (generally `?`)
- Longitudinal redundancy check (LRC) -- one character and a validity character calculated from other data on the track.

[Wikipedia (Magnetic stripe card), 17 June 2020, 23:48 UTC]

### Track 2 Format

- Start sentinel -- one character (generally `;`)
- Primary account number (PAN) -- up to 19 characters. Usually, but not always, matches the credit card number printed on the front of the card.
- Separator -- one character (generally `=`)
- Expiration date -- four characters in the form `YYMM`
- Service code -- three digits. The first digit specifies the interchange rules, the second specifies authorization processing and the third specifies the range of services
- Discretionary data -- as in track one
- End sentinel -- one character (generally `?`)
- Longitudinal redundancy check (LRC) -- one character and a validity character calculated from other data on the track. Most reader devices do not return this value when the card is swiped to the presentation layer, and use it only to verify the input internally to the reader.

[Wikipedia (Magnetic stripe card), 17 June 2020, 23:48 UTC]

### Service Code

| Digit | Value | Meaning |
|-------|-------|---------|
| First | 1 | International interchange OK |
| First | 2 | International interchange, use IC (chip) where feasible |
| First | 5 | National interchange only except under bilateral agreement |
| First | 6 | National interchange only except under bilateral agreement, use IC (chip) where feasible |
| First | 7 | No interchange except under bilateral agreement (closed loop) |
| First | 9 | Test |
| Second | 0 | Normal |
| Second | 2 | Contact issuer via online means |
| Second | 4 | Contact issuer via online means except under bilateral agreement |
| Third | 0 | No restrictions, PIN required |
| Third | 1 | No restrictions |
| Third | 2 | Goods and services only (no cash) |
| Third | 3 | ATM only, PIN required |
| Third | 4 | Cash only |
| Third | 5 | Goods and services only (no cash), PIN required |
| Third | 6 | No restrictions, use PIN where feasible |
| Third | 7 | Goods and services only (no cash), use PIN where feasible |

[Wikipedia (Magnetic stripe card), 17 June 2020, 23:48 UTC]

## EMV Lab TLV Decoder

I created the EMV Lab TLV decoder as an easy way to decode TLV data. It knows about many (but not all) EMV tags.

## Acknowledgements

Images from Wikimedia Commons: EMV contact pads, magnetic strip card.
