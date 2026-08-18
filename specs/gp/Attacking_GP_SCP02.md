---
title: "Attacking GlobalPlatform SCP02"
publisher: "CHES 2018 (academic paper)"
topic: "SCP02 security analysis: side-channel attacks on MAC verification, timing attacks, key recovery"
---

# Attacking GlobalPlatform SCP02-compliant Smart Cards Using a Padding Oracle Attack

**Authors**: Gildas Avoine (Univ Rennes, INSA Rennes, CNRS, IRISA; Institut Universitaire de France), Loic Ferreira (Orange Labs, Applied Cryptography Group, Caen, France)

## Context

SCP02 is a security protocol promoted by GlobalPlatform (association that promotes standard, interoperable mechanisms related to chip technology).

- Element of a set of security protocols: SCP03, SCP80, SCP81, etc.
- Likely the most widely used SCP protocol

### Cryptographic Functions

Based on DES/3DES (encryption and MAC; cf. ISO 9797-1 and ISO 10116).

### Purpose

- Secure channel between an "off-card entity" and a card
- Different security levels: integrity, confidentiality, both
- Remote card management (e.g., applet upload into a UICC/SIM card)

## SCP02 Command Processing

### Command Encryption

1. Plaintext is padded for encryption (`PAD_ENC`: `80 00...`)
2. Encrypted with `K_ENC` using CBC mode, `IV_ENC = 0x0000000000000000`
3. Result is padded for MAC (`PAD_MAC`)
4. MAC computed with `K_CMAC` using `IV_MAC` (chained from previous command)
5. Final command: `HDR || CIPHERTEXT || TAG`

### Command Decryption (Card Side)

1. Verify MAC using `K_CMAC` and `IV_MAC`
2. Decrypt ciphertext using `K_ENC` with CBC mode, `IV_ENC = 0x0000000000000000`
3. Remove padding (`80 00 00...`)
4. Process plaintext

## CBC Mode and Padding Oracle Attack

### CBC Decryption Malleability

In CBC mode, for ciphertext block `C1` decrypted to intermediate value, the plaintext byte `b7` is recovered as:

```
plaintext_byte = DEC(C1) XOR previous_ciphertext_byte
```

By manipulating the previous ciphertext byte `c7` with a guess value `g`:

```
c7 XOR g → after decryption → b7 XOR g
```

When `b7 XOR g = 0x80` (valid single-byte padding), then `b7 = g XOR 0x80`.

### The Padding Oracle

The validity of padding data indicates whether `b7` can be found or not. This technique is called "padding oracle attack" due to Vaudenay in 2002 [V02].

**Example**: Iterating guesses for `g`:

| Guess `g` | Result `b7 XOR g` | Padding Status |
|---|---|---|
| `g = 13` | `b7 XOR 13` | invalid padding |
| `g = 14` | `b7 XOR 14` | invalid padding |
| `g = 15` | `b7 XOR 15` | invalid padding |
| `g = 16` | `b7 XOR 16` | invalid padding |
| `g = 17` | `b7 XOR 17 = 0x80` | **valid padding** |

Therefore: `b7 = g XOR 0x80 = 17 XOR 0x80 = 0x97`

## Building the Padding Oracle

How to know if the padding data is valid or invalid (after decryption)?

### Method 1: Error Messages

(e.g., WTLS [V02])

- Invalid padding returns `ERR_DEC`
- Valid padding but invalid MAC returns `ERR_MAC`

### Method 2: Computation Time

(e.g., TLS 1.0 [CHVV03])

- Invalid padding: shorter response time (decryption fails immediately)
- Valid padding: longer response time (proceeds to MAC verification)

### SCP02 Specifics

The smart card always sends a response (status word). Invalid padding data or invalid MAC produce the **same error code**.

However, the card response time reflects the card computation time, providing a suitable padding oracle via timing side-channel.

## Practical Experiments

### Experimental Setting

- Card connected to a card reader (4 card readers, wired and wireless)
- 10 smart cards from 6 card manufacturers
- SIM cards, generic Java cards

### Experiment

Find a 16-byte secret key sent to the smart card in an encrypted SCP02 command.

- 300 experiments per card: **100% success rate**
- Practical complexity: `2^[127.75, 133.38]` close to best average case (128 queries per byte)
- Time to find 16 bytes: **2.7 min to 11.4 min** (variable response time from the smart card)

### Results Table

| Card | m_W (ms) | m_R (ms) | t_min (ms) | m_t+ (%) | Z | Z/n |
|------|----------|----------|------------|----------|--------|--------|
| A | 39.60 | 42.59 | 41.00 | 0.16 | 2055.71 | 128.48 |
| B | 40.19 | 43.94 | 42.00 | 0.44 | 2077.78 | 129.86 |
| C | 25.17 | 84.34 | 75.00 | 0.00 | 2043.95 | 127.75 |
| D | 26.64 | 34.36 | 32.00 | 0.00 | 2066.54 | 129.16 |
| E | 15.61 | 25.65 | 23.00 | 0.00 | 2134.03 | 133.38 |
| F | 31.81 | 34.48 | 33.00 | 0.48 | 2109.71 | 131.86 |
| G | 15.64 | 18.53 | 17.00 | 0.28 | 2103.62 | 131.48 |
| H | 25.18 | 84.86 | 72.00 | 0.00 | 2048.34 | 128.02 |
| I | 25.90 | 35.85 | 32.00 | 0.06 | 2108.60 | 131.79 |
| J | 14.32 | 19.92 | 17.50 | 0.10 | 2094.85 | 130.93 |

Where:
- `m_W`: mean response time for invalid (wrong) padding
- `m_R`: mean response time for valid (right) padding
- `t_min`: threshold separating valid from invalid
- `m_t+`: false positive rate (wrong classified as right)
- `Z`: total number of queries for 16-byte key recovery
- `Z/n`: average queries per byte (theoretical best = 128)

## Attack Requirements

1. The attacker sits between the remote server and the card at a point where she can directly eavesdrop on SCP02 encrypted commands and send modified commands to the card.
2. The attacker is able to discriminate response times corresponding to valid and invalid padding.
3. The remote server repeatedly sets up a (new) secure channel with the card.
4. The same secret information is sent through each such secure channel.
5. The secret information is sent at a predictable position.

Note: requirement 4 implies requirement 3 (and 5).

## Attack Scenario

Possible real-life scenario: upload of an applet embedding a secret key (e.g., transportation, banking) into the UICC/SIM card.

1. The victim downloads from a popular store an infected application into his smartphone. The application embeds a Trojan (e.g., Tordow [K16], Dvmap [U17]).
2. The Trojan gets access to the memory space of the legitimate application (through privilege escalation).
3. The Trojan can apply the attack: it reads and modifies the encrypted SCP02 commands received by the legitimate application.
4. The Trojan repeatedly triggers the installation/deinstallation of the applet, causing the secret key to be repeatedly sent through (new) SCP02 channels.

## Countermeasures

- Correct implementation (not possible for deployed cards)
- Use additional security mechanisms (if such mechanisms are available)
- Use PUT KEY command to send sensitive data (dictionary attack applicable [ST16])
- Do not send too many times the same data (server side)

## Take-away

The padding oracle attack against SCP02-compliant smart cards is possible because of:

- A theoretical flaw lying in the SCP02 protocol (Encrypt-and-MAC scheme)
- Exploited by means of a timing side-channel provided by the smart cards (implementation)

Several requirements must be fulfilled for the attack to be successful.

### Practical Results

- 10 smart cards from 6 manufacturers tested
- 100% success rate across all cards
- Key recovery in 2.7 to 11.4 minutes

### Disclosure and Outcome

- Responsible disclosure (October 2017 - April 2018): card manufacturers, GlobalPlatform
- **SCP02 is now deprecated (March 2018): use SCP03 instead**

## References

- **[SCP02]** GlobalPlatform. Card Specification, version 2.3.1, ref. GPC_SPE_034, March 2018.
- **[SCP03]** GlobalPlatform. Secure Channel Protocol '03' - Card Specification v2.2 - Amendment D, version 1.1, ref. GPC_SPE_014, July 2014.
- **[ISO9797-1]** ISO/IEC 9797-1:2011 - Message Authentication Codes (MACs) - Part 1: Mechanisms using a block cipher.
- **[ISO10116]** ISO/IEC 10116:2017 - Modes of operation for an n-bit block cipher.
- **[ISO7816-4]** ISO/IEC 7816-4:2013 - Organization, security and commands for interchange.
- **[V02]** S. Vaudenay. Security Flaws Induced by CBC Padding - Applications to SSL, IPSEC, WTLS... EUROCRYPT 2002, LNCS vol. 2332, pp. 534-545. Springer, 2002.
- **[CHVV03]** B. Canvel, A. Hiltgen, S. Vaudenay, M. Vuagnoux. Password interception in a SSL/TLS channel. CRYPTO 2003, LNCS vol. 2729, pp. 583-599. Springer, 2003.
- **[ST16]** M. Sabt, J. Traore. Cryptanalysis of GlobalPlatform Secure Channel Protocols. SSR 2016, LNCS vol. 10074, pp. 62-91. Springer, 2016.
- **[K16]** A. Kivva. The banker that can steal anything, 2016. https://securelist.com/the-banker-that-can-steal-anything/76101/
- **[U17]** R. Unuchek. Dvmap: the first Android malware with code injection, 2017. https://securelist.com/dvmap-the-first-android-malware-with-code-injection/78648/
