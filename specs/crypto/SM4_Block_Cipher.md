---
title: SM4 Block Cipher Algorithm
standard: GM/T 0002-2012
version: "2012"
publisher: State Cryptography Administration of China
topic: Symmetric block cipher, 128-bit block/key, 32-round Feistel
---

# SM4 Block Cipher Algorithm

## 1 Scope

This document specifies the SM4 block cipher algorithm, including its structure and description, and also the corresponding numerical examples. This document applies to cryptographic applications using block cipher algorithms.

## 2 Terms and Definitions

### 2.1 Block length

Bit size of one block plaintext.

### 2.2 Key length

Bit size of the key.

### 2.3 Key expansion algorithm

An algorithm that transforms the key into round keys.

### 2.4 Rounds

The number of round function iterations.

### 2.5 Word

A bit string of length 32.

### 2.6 S-box

A permutation with 8-bit input and 8-bit output, represented as *Sbox(.)*.

## 3 Symbols and Acronyms

| Symbol | Meaning |
|--------|---------|
| XOR | logical exclusive-or of 32-bit words |
| <<< *i* | left circular rotation by *i* bits |
| Z_2^n | a set of *n*-bit strings |

## 4 Algorithm Structure

SM4 is a block cipher algorithm. Its block length and key length are both 128 bits. SM4 adopts an unbalanced Feistel structure and iterates its round functions 32 times in both encryption and key expansion algorithm. The structure of decryption is the same as encryption, but the round keys for decryption are in the reverse order of the round keys for encryption.

## 5 Key and Key Parameters

The 128-bit key is represented as MK = (MK0, MK1, MK2, MK3), where MKi (i = 0,1,2,3) are 32-bit words.

The round keys are represented as (rk0, rk1, ..., rk31), where rki (i = 0, ..., 31) are 32-bit words. The round keys are generated from the key via key expansion algorithm.

The system parameter is FK = (FK0, FK1, FK2, FK3), and the fixed parameter is CK = (CK0, CK1, ..., CK31), where FKi (i = 0,1,2,3) and CKi (i = 0, ..., 31) are 32-bit words used in the key expansion algorithm.

## 6 Round Function F

### 6.1 Round Function Structure

Suppose the input to round function is (X0, X1, X2, X3) in (Z_2^32)^4 and the round key is rk in Z_2^32, then F can be represented as:

```
F(X0, X1, X2, X3, rk) = X0 XOR T(X1 XOR X2 XOR X3 XOR rk)
```

### 6.2 Permutation T

T: Z_2^32 -> Z_2^32 is an invertible transformation, composed of a nonlinear transformation tau and a linear transformation L. That is, T(.) = L(tau(.)).

#### (1) Nonlinear transformation tau

tau is composed of 4 S-boxes in parallel. Suppose A = (a0, a1, a2, a3) in (Z_2^8)^4 is input to tau, and B = (b0, b1, b2, b3) in (Z_2^8)^4 is the corresponding output, then:

```
(b0, b1, b2, b3) = tau(A) = (Sbox(a0), Sbox(a1), Sbox(a2), Sbox(a3))
```

The S-box is as follows:

|     | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | A  | B  | C  | D  | E  | F  |
|-----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| **0** | `D6` | `90` | `E9` | `FE` | `CC` | `E1` | `3D` | `B7` | `16` | `B6` | `14` | `C2` | `28` | `FB` | `2C` | `05` |
| **1** | `2B` | `67` | `9A` | `76` | `2A` | `BE` | `04` | `C3` | `AA` | `44` | `13` | `26` | `49` | `86` | `06` | `99` |
| **2** | `9C` | `42` | `50` | `F4` | `91` | `EF` | `98` | `7A` | `33` | `54` | `0B` | `43` | `ED` | `CF` | `AC` | `62` |
| **3** | `E4` | `B3` | `1C` | `A9` | `C9` | `08` | `E8` | `95` | `80` | `DF` | `94` | `FA` | `75` | `8F` | `3F` | `A6` |
| **4** | `47` | `07` | `A7` | `FC` | `F3` | `73` | `17` | `BA` | `83` | `59` | `3C` | `19` | `E6` | `85` | `4F` | `A8` |
| **5** | `68` | `6B` | `81` | `B2` | `71` | `64` | `DA` | `8B` | `F8` | `EB` | `0F` | `4B` | `70` | `56` | `9D` | `35` |
| **6** | `1E` | `24` | `0E` | `5E` | `63` | `58` | `D1` | `A2` | `25` | `22` | `7C` | `3B` | `01` | `21` | `78` | `87` |
| **7** | `D4` | `00` | `46` | `57` | `9F` | `D3` | `27` | `52` | `4C` | `36` | `02` | `E7` | `A0` | `C4` | `C8` | `9E` |
| **8** | `EA` | `BF` | `8A` | `D2` | `40` | `C7` | `38` | `B5` | `A3` | `F7` | `F2` | `CE` | `F9` | `61` | `15` | `A1` |
| **9** | `E0` | `AE` | `5D` | `A4` | `9B` | `34` | `1A` | `55` | `AD` | `93` | `32` | `30` | `F5` | `8C` | `B1` | `E3` |
| **A** | `1D` | `F6` | `E2` | `2E` | `82` | `66` | `CA` | `60` | `C0` | `29` | `23` | `AB` | `0D` | `53` | `4E` | `6F` |
| **B** | `D5` | `DB` | `37` | `45` | `DE` | `FD` | `8E` | `2F` | `03` | `FF` | `6A` | `72` | `6D` | `6C` | `5B` | `51` |
| **C** | `8D` | `1B` | `AF` | `92` | `BB` | `DD` | `BC` | `7F` | `11` | `D9` | `5C` | `41` | `1F` | `10` | `5A` | `D8` |
| **D** | `0A` | `C1` | `31` | `88` | `A5` | `CD` | `7B` | `BD` | `2D` | `74` | `D0` | `12` | `B8` | `E5` | `B4` | `B0` |
| **E** | `89` | `69` | `97` | `4A` | `0C` | `96` | `77` | `7E` | `65` | `B9` | `F1` | `09` | `C5` | `6E` | `C6` | `84` |
| **F** | `18` | `F0` | `7D` | `EC` | `3A` | `DC` | `4D` | `20` | `79` | `EE` | `5F` | `3E` | `D7` | `CB` | `39` | `48` |

Note: substitution values for the byte `xy` (in hexadecimal format), e.g. when the input is `EF`, the output is the value in row E and column F, i.e. Sbox(`EF`) = `84`.

#### (2) Linear transformation L

The output from the nonlinear transformation tau is the input to the linear transformation L. Suppose the input to L is B in Z_2^32, and the corresponding output is C in Z_2^32, then:

```
C = L(B) = B XOR (B <<< 2) XOR (B <<< 10) XOR (B <<< 18) XOR (B <<< 24)
```

## 7 Algorithm Description

### 7.1 Encryption

The encryption algorithm first iterates the round function F for 32 times, and then applies the reverse transformation R in the end.

Suppose its input plaintext is (X0, X1, X2, X3) in (Z_2^32)^4, the corresponding output ciphertext is (Y0, Y1, Y2, Y3) in (Z_2^32)^4, and the round keys are rki in Z_2^32, i = 0, 1, ..., 31, then the process of the encryption algorithm is as follows:

1. 32-round iterated operation: X_{i+4} = F(Xi, X_{i+1}, X_{i+2}, X_{i+3}, rki), i = 0, 1, ..., 31.
2. The reverse transformation: (Y0, Y1, Y2, Y3) = R(X32, X33, X34, X35) = (X35, X34, X33, X32).

### 7.2 Decryption

The structure of the decryption transformation is the same as the encryption transformation. The only difference is the order of the round keys. In decryption, the round keys are used in the order of (rk31, rk30, ..., rk0).

### 7.3 Key Expansion

The round keys in this algorithm are generated from the key via the key expansion algorithm.

Suppose the key is MK = (MK0, MK1, MK2, MK3) in (Z_2^32)^4, then the round keys are generated as follows:

```
(K0, K1, K2, K3) = (MK0 XOR FK0, MK1 XOR FK1, MK2 XOR FK2, MK3 XOR FK3)
rki = K_{i+4} = Ki XOR T'(K_{i+1} XOR K_{i+2} XOR K_{i+3} XOR CKi),  i = 0, 1, ..., 31
```

where:

**(1)** T' replaces the linear transformation L in permutation T by L':

```
L'(B) = B XOR (B <<< 13) XOR (B <<< 23)
```

**(2)** The system parameter FK is:

```
FK0 = `A3B1BAC6`,  FK1 = `56AA3350`
FK2 = `677D9197`,  FK3 = `B27022DC`
```

**(3)** The fixed parameter CK is used in the key expansion algorithm. Suppose ck_{i,j} is the j-th byte of CKi (i = 0, 1, ..., 31; j = 0, 1, 2, 3), i.e. CKi = (ck_{i,0}, ck_{i,1}, ck_{i,2}, ck_{i,3}) in (Z_2^8)^4, then ck_{i,j} = (4i + j) * 7 (mod 256). The values of CKi (i = 0, 1, ..., 31) are:

```
`00070E15`, `1C232A31`, `383F464D`, `545B6269`,
`70777E85`, `8C939AA1`, `A8AFB6BD`, `C4CBD2D9`,
`E0E7EEF5`, `FC030A11`, `181F262D`, `343B4249`,
`50575E65`, `6C737A81`, `888F969D`, `A4ABB2B9`,
`C0C7CED5`, `DCE3EAF1`, `F8FF060D`, `141B2229`,
`30373E45`, `4C535A61`, `686F767D`, `848B9299`,
`A0A7AEB5`, `BCC3CAD1`, `D8DFE6ED`, `F4FB0209`,
`10171E25`, `2C333A41`, `484F565D`, `646B7279`
```

## Annex A (Informative) -- SM4 Numerical Examples

### A.1 SM4 Encryption

Input plaintext: `0123456789ABCDEFFEDCBA9876543210`
Input key: `0123456789ABCDEFFEDCBA9876543210`

Round keys and output of each round:

| Round | rk | X |
|-------|------|------|
| 0 | `F12186F9` | `27FAD345` |
| 1 | `41662B61` | `A18B4CB2` |
| 2 | `5A6AB19A` | `11C1E22A` |
| 3 | `7BA92077` | `CC13E2EE` |
| 4 | `367360F4` | `F87C5BD5` |
| 5 | `776A0C61` | `33220757` |
| 6 | `B6BB89B3` | `77F4C297` |
| 7 | `24763151` | `7A96F2EB` |
| 8 | `A520307C` | `27DAC07F` |
| 9 | `B7584DBD` | `42DD0F19` |
| 10 | `C30753ED` | `B8A5DA02` |
| 11 | `7EE55B57` | `907127FA` |
| 12 | `6988608C` | `8B952B83` |
| 13 | `30D895B7` | `D42B7C59` |
| 14 | `44BA14AF` | `2FFC5831` |
| 15 | `104495A1` | `F69E6888` |
| 16 | `D120B428` | `AF2432C4` |
| 17 | `73B55FA3` | `ED1EC85E` |
| 18 | `CC874966` | `55A3BA22` |
| 19 | `92244439` | `124B18AA` |
| 20 | `E89E641F` | `6AE7725F` |
| 21 | `98CA015A` | `F4CBA1F9` |
| 22 | `C7159060` | `1DCDFA10` |
| 23 | `99E1FD2E` | `2FF60603` |
| 24 | `B79BD80C` | `EFF24FDC` |
| 25 | `1D2115B0` | `6FE46B75` |
| 26 | `0E228AEB` | `893450AD` |
| 27 | `F1780C81` | `7B938F4C` |
| 28 | `428D3654` | `536E4246` |
| 29 | `62293496` | `86B3E94F` |
| 30 | `01CF72E5` | `D206965E` |
| 31 | `9124A012` | `681EDF34` |

**Output ciphertext: `681EDF34D206965E86B3E94F536E4246`**

### A.2 SM4 Encryption 1,000,000 Times

Input plaintext: `0123456789ABCDEFFEDCBA9876543210`
Input key: `0123456789ABCDEFFEDCBA9876543210`

**Output ciphertext: `595298C7C6FD271F0402F804C33D3F66`**
