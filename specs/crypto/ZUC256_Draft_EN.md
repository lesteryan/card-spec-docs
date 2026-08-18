---
title: "The ZUC-256 Stream Cipher"
standard: ZUC-256 (Draft)
version: "2018"
publisher: ZUC Design Team
topic: Stream cipher for 5G security with 256-bit key
---

# The ZUC-256 Stream Cipher

**Abstract.** In this paper, we describe the ZUC-256 stream cipher, a successor of the previous ZUC-128 stream cipher used in the 3GPP confidentiality and integrity algorithms 128-EEA3 and 128-EIA3. The aim is a new stream cipher that offers the 256-bit security for the upcoming applications in 5G. For the authentication, various tag sizes are supported with the IV-respecting restriction.

**Keywords:** Stream ciphers, ZUC, 256-bit security.

## 1 Introduction

The core of the 3GPP confidentiality and integrity algorithms 128-EEA3 and 128-EIA3 is the ZUC-128 stream cipher [1]. With the development of the communication and computing technology, there is an emerging need for the new core stream cipher in the upcoming 5G applications which offers 256-bit security. To be highly compatible with the current 128-bit version, we present the ZUC-256 stream cipher, which is a successor of the previous ZUC-128 stream cipher. The new ZUC-256 stream cipher differs from ZUC-128 only in the initialization phase and in the message authentication codes (MAC) generation phase, other aspects are all the same as the previous ZUC-128 algorithm.

This paper is structured as follows. In Section 2, we give the detailed description of the new ZUC-256 stream cipher, including both the initialization phase, the keystream generation phase and the MAC generation phase. Finally, some conclusions are drawn in Section 3.

## 2 The Description of the Cipher

In this section, we will present the detailed description of the ZUC-256 stream cipher. The following notations will be used hereafter.

- Denote the integer modular addition by +_32, i.e., for 0 <= x < 2^32 and 0 <= y < 2^32, x +_32 y is the integer addition mod 2^32.
- Denote the integer addition modulo 2^31 - 1 by x + y mod 2^31 - 1 for 1 <= x <= 2^31 - 1 and 1 <= y <= 2^31 - 1.
- Denote the bitwise exclusive OR by XOR.
- Denote the bit string concatenation by `||`.
- Denote the bitwise logic OR by `|`.
- K = (K31, K30, ..., K2, K1, K0), the 256-bit secret key used in the ZUC-256 where Ki for 0 <= i <= 31 are 8-bit bytes.
- IV = (IV24, IV23, ..., IV17, IV16, IV15, ..., IV1, IV0), the 184-bit initialization vector used in the ZUC-256 where IVi for 0 <= i <= 16 are 8-bit bytes and IVi for 17 <= i <= 24 are 6-bit string occupying the 6 least significant bits of a byte.
- di for 0 <= i <= 15 are the 7-bit constants used in the ZUC-256 stream cipher.
- `<<<` denotes the left rotation of a 64-bit operand; x <<< n means ((x << n) | (x >> (64 - n))).

As depicted in Fig.1 and Fig.2, there are 3 parts involved in ZUC-256:

1. A 496-bit linear feedback shift register (LFSR) defined over the field GF(2^31 - 1), consisting of 16 31-bit cells (s15, s14, ..., s2, s1, s0) defined over the set {1, 2, ..., 2^31 - 1}.
2. A bit reorganization layer (BR), which extracts the content of the LFSR to form 4 32-bit words, (X0, X1, X2, X3), used in the following finite state machine (FSM).
3. There are 2 32-bit words R1 and R2 used as the memory in the FSM.

### 2.1 Key/IV Loading

The Key/IV loading scheme is as follows:

```
s0  = K0  || d0  || K21 || K16
s1  = K1  || d1  || K22 || K17
s2  = K2  || d2  || K23 || K18
s3  = K3  || d3  || K24 || K19
s4  = K4  || d4  || K25 || K20
s5  = IV0 || (d5  | IV17) || K5  || K26
s6  = IV1 || (d6  | IV18) || K6  || K27
s7  = IV10 || (d7  | IV19) || K7  || IV2
s8  = K8  || (d8  | IV20) || IV3 || IV11
s9  = K9  || (d9  | IV21) || IV12 || IV4
s10 = IV5 || (d10 | IV22) || K10 || K28
s11 = K11 || (d11 | IV23) || IV6 || IV13
s12 = K12 || (d12 | IV24) || IV7 || IV14
s13 = K13 || d13 || IV15 || IV8
s14 = K14 || (d14 | (K31)_4H) || IV16 || IV9
s15 = K15 || (d15 | (K31)_4L) || K30 || K29
```

where (K31)_4H is the high 4 bits of the byte K31 and (K31)_4L is the low 4 bits of K31.

### 2.2 Constants

The constants di for 0 <= i <= 15 are defined as follows (7-bit binary values):

| Constant | Value (binary) |
|----------|---------------|
| d0  | `0100010` |
| d1  | `0101111` |
| d2  | `0100100` |
| d3  | `0101010` |
| d4  | `1101101` |
| d5  | `1000000` |
| d6  | `1000000` |
| d7  | `1000000` |
| d8  | `1000000` |
| d9  | `1000000` |
| d10 | `1000000` |
| d11 | `1000000` |
| d12 | `1000000` |
| d13 | `1010010` |
| d14 | `0010000` |
| d15 | `0110000` |

### 2.3 Initialization

There are 32 + 1 = 33 rounds of initialization in the ZUC-256:

1. Load the key, IV and constants into the LFSR as specified above.
2. Let R1 = R2 = 0.
3. For i = 0 to 31 do:
   - Bitreorganization()
   - Z = F(X0, X1, X2)
   - LFSRWithInitializationMode(Z >> 1)
4. Final round:
   - Bitreorganization()
   - Z = F(X0, X1, X2) and discard Z
   - LFSRWithWorkMode()

### 2.4 Subroutines

#### LFSRWithInitializationMode(u)

1. v = 2^15 * s15 + 2^17 * s13 + 2^21 * s10 + 2^20 * s4 + (1 + 2^8) * s0 mod (2^31 - 1)
2. If v = 0 then set v = 2^31 - 1
3. s16 = v + u mod (2^31 - 1)
4. If s16 = 0 then set s16 = 2^31 - 1
5. (s16, s15, ..., s2, s1) -> (s15, s14, ..., s1, s0)

#### LFSRWithWorkMode()

1. s16 = 2^15 * s15 + 2^17 * s13 + 2^21 * s10 + 2^20 * s4 + (1 + 2^8) * s0 mod (2^31 - 1)
2. If s16 = 0 then set s16 = 2^31 - 1
3. (s16, s15, ..., s2, s1) -> (s15, s14, ..., s1, s0)

#### Bitreorganization()

1. X0 = s15H || s14L
2. X1 = s11L || s9H
3. X2 = s7L || s5H
4. X3 = s2L || s0H

where siH is the high 16 bits of the cell si and sjL is the low 16 bits of the cell sj.

#### F(X0, X1, X2)

1. W = (X0 XOR R1) +_32 R2
2. W1 = R1 +_32 X1
3. W2 = R2 XOR X2
4. R1 = S(L1(W1L || W2H))
5. R2 = S(L2(W2L || W1H))

where S = (S0, S1, S0, S1) is the 4 parallel S-boxes which are the same as those used in the previous ZUC-128 and L1 and L2 are the two MDS matrices used in ZUC-128. The ZUC-256 stream cipher generates a 32-bit keystream word at each time instant.

#### KeystreamGeneration()

1. Bitreorganization()
2. Z = F(X0, X1, X2) XOR X3
3. LFSRWithWorkMode()

ZUC-256 generates 20000-bit keystream for each frame, i.e., for each frame it produces 625 keystream words; after that a key/IV re-synchronization is performed with the key/constants fixed and the IV changing into a new value.

## 3 MAC Generation

Let M = (m0, m1, ..., m_{l-1}) be the l-bit length plaintext message and the size t of the tag is selectively to be of 32, 64 and 128 bits.

#### MAC Generation(M)

1. Let ZUC-256 produce a keystream of L = ceil(l/32) + 2*(t/32) words. Denote the keystream bit string by z0, z1, ..., z_{32*L-1}, where z0 is the most significant bit of the first output keystream word and z31 is the least significant bit of the keystream word.
2. Initialize Tag = (z0, z1, ..., z_{t-1})
3. For i = 0 to l-1 do:
   - Let Wi = (z_{t+i}, ..., z_{i+2t-1})
   - If mi = 1 then Tag = Tag XOR Wi
4. Wl = (z_{l+t}, ..., z_{l+2t-1})
5. Tag = Tag XOR Wl
6. Return Tag

For the different sizes of the MAC tag, to prevent the forgery attack, the constants are specified as follows.

### 3.1 Constants for 32-bit Tag

| Constant | Value (binary) |
|----------|---------------|
| d0  | `0100010` |
| d1  | `0101111` |
| d2  | `0100101` |
| d3  | `0101010` |
| d4  | `1101101` |
| d5  | `1000000` |
| d6  | `1000000` |
| d7  | `1000000` |
| d8  | `1000000` |
| d9  | `1000000` |
| d10 | `1000000` |
| d11 | `1000000` |
| d12 | `1000000` |
| d13 | `1010010` |
| d14 | `0010000` |
| d15 | `0110000` |

### 3.2 Constants for 64-bit Tag

| Constant | Value (binary) |
|----------|---------------|
| d0  | `0100011` |
| d1  | `0101111` |
| d2  | `0100100` |
| d3  | `0101010` |
| d4  | `1101101` |
| d5  | `1000000` |
| d6  | `1000000` |
| d7  | `1000000` |
| d8  | `1000000` |
| d9  | `1000000` |
| d10 | `1000000` |
| d11 | `1000000` |
| d12 | `1000000` |
| d13 | `1010010` |
| d14 | `0010000` |
| d15 | `0110000` |

### 3.3 Constants for 128-bit Tag

| Constant | Value (binary) |
|----------|---------------|
| d0  | `0100011` |
| d1  | `0101111` |
| d2  | `0100101` |
| d3  | `0101010` |
| d4  | `1101101` |
| d5  | `1000000` |
| d6  | `1000000` |
| d7  | `1000000` |
| d8  | `1000000` |
| d9  | `1000000` |
| d10 | `1000000` |
| d11 | `1000000` |
| d12 | `1000000` |
| d13 | `1010010` |
| d14 | `0010000` |
| d15 | `0110000` |

## 4 Test Vectors

### 4.1 Keystream Generation

**Test Vector 1:** Ki = `0x00` for 0 <= i <= 31, IVi = `0x00` for 0 <= i <= 24.

First 20 keystream words:

```
58d03ad6, 2e032ce2, dafc683a, 39bdcb03, 52a2bc67,
f1b7de74, 163ce3a1, 01ef5558, 9639d75b, 95fa681b,
7f090df7, 56391ccc, 903b7612, 744d544c, 17bc3fad,
8b163b08, 21787c0b, 97775bb8, 4943c6bb, e8ad8afd
```

**Test Vector 2:** Ki = `0xff` for 0 <= i <= 31, IVi = `0xff` for 0 <= i <= 16, IVi = `0x3f` for 17 <= i <= 24.

First 20 keystream words:

```
3356cbae, d1a1c18b, 6baa4ffe, 343f777c, 9e15128f,
251ab65b, 949f7b26, ef7157f2, 96dd2fa9, df95e3ee,
7a5be02e, c32ba585, 505af316, c2f9ded2, 7cdbd935,
e441ce11, 15fd0a80, bb7aef67, 68989416, b8fac8c2
```

### 4.2 Tag Authentication

**Test Vector 1:** Ki = `0x00` for 0 <= i <= 31, IVi = `0x00` for 0 <= i <= 24, M = `0x00` repeated 100 bytes (l = 400 bits).

- 32-bit MAC: `9b972a74`
- 64-bit MAC: `673e5499 0034d38c`
- 128-bit MAC: `d85e54bb cb960096 7084c952 a1654b26`

**Test Vector 2:** Ki = `0x00` for 0 <= i <= 31, IVi = `0x00` for 0 <= i <= 24, M = `0x11` repeated 1000 bytes (l = 4000 bits).

- 32-bit MAC: `8754f5cf`
- 64-bit MAC: `130dc225 e72240cc`
- 128-bit MAC: `df1e8307 b31cc62b eca1ac6f 8190c22f`

**Test Vector 3:** Ki = `0xff` for 0 <= i <= 31, IVi = `0xff` for 0 <= i <= 16, IVi = `0x3f` for 17 <= i <= 24, M = `0x00` repeated 100 bytes (l = 400 bits).

- 32-bit MAC: `1f3079b4`
- 64-bit MAC: `8c71394d 39957725`
- 128-bit MAC: `a35bb274 b567c48b 28319f11 1af34fbd`

**Test Vector 4:** Ki = `0xff` for 0 <= i <= 31, IVi = `0xff` for 0 <= i <= 16, IVi = `0x3f` for 17 <= i <= 24, M = `0x11` repeated 1000 bytes (l = 4000 bits).

- 32-bit MAC: `5c7c8b88`
- 64-bit MAC: `ea1dee54 4bb6223b`
- 128-bit MAC: `3a83b554 be408ca5 494124ed 9d473205`

## 5 Security Claim

The security claim of the ZUC-256 stream cipher is the 256-bit security in the 5G application setting. For the forgery attacks on the authentication part, the security level is the same as the tag size and the IV is not allowed to be re-used. If the tag verification failed, no output should be generated.

## 6 Conclusions

In this paper, we have presented the details of the new ZUC-256 stream cipher. Any cryptanalysis is welcome.

## References

1. Specification of the 3GPP Confidentiality and Integrity Algorithms 128-EEA3 and 128-EIA3, Document 4: Design and Evaluation Report. http://www.gsmworld.com/documents/EEA3_EIA3_Design_Evaluation_v1_1.pdf
