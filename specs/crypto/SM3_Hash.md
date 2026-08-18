---
title: SM3 Cryptographic Hash Algorithm
standard: GM/T 0004-2012
version: "2012"
publisher: State Cryptography Administration of China
topic: Hash Algorithm (256-bit digest)
---

# SM3 Cryptographic Hash Algorithm

## 1 Scope

This document specifies the SM3 cryptographic hash algorithm, including the details of the computation process and the computation examples.

This document applies to cryptographic applications using cryptographic hash algorithm, such as the digital signatures, the generation of the message authentication codes and the pseudorandom numbers (bits).

## 2 Terms and definitions

### 2.1 bit string

A sequence of binary digits with values of 0 or 1.

### 2.2 big-endian

A data representation format in computer memory where the most significant bit (leftmost) is stored at the lowest memory address, and the least significant bit (rightmost) is stored at the highest memory address.

### 2.3 message

Any bit string of finite length.

Note: In this document, a message is used as the input data of the hash algorithm.

### 2.4 hash value

The output of a cryptographic hash algorithm, also called the digest.

Note: The length of the hash value in this document is 256 bits.

### 2.5 word

A bit string of length 32.

## 3 Symbols

| Symbol | Meaning |
|--------|---------|
| *ABCDEFGH* | the concatenation of eight 32-bit registers or their values |
| B^(i) | the *i*-th message block |
| *CF* | a compression function |
| *FF_j* | a Boolean function with an expression that varies depending on *j* |
| *GG_j* | a Boolean function with an expression that varies depending on *j* |
| *IV* | the initial value, used to initialize the register of the compression function |
| *P0* | the permutation involved in the compression function |
| *P1* | the permutation involved in the message expansion |
| *T_j* | a set of constants, that vary depending on *j* |
| *m* | a message |
| *m'* | a message after padding |
| *n* | the number of blocks in a padded message |
| mod | the modular operation |
| AND | 32-bit bitwise AND operation |
| OR | 32-bit bitwise OR operation |
| XOR | 32-bit bitwise XOR operation |
| NOT | 32-bit bitwise NOT operation |
| + | addition modulo 2^32 operation |
| <<< *k* | the 32-bit left circular shift by *k* bits |
| <- | the left assignment operation |

## 4 Constants and functions

### 4.1 Initial Value

```
IV = 7380166f 4914b2b9 172442d7 da8a0600 a96f30bc 163138aa e38dee4d b0fb0e4e
```

### 4.2 Constants

```
T_j = 79cc4519,  0 <= j <= 15
T_j = 7a879d8a, 16 <= j <= 63
```

### 4.3 Boolean Functions

```
FF_j(X, Y, Z) = X XOR Y XOR Z,                          0 <= j <= 15
FF_j(X, Y, Z) = (X AND Y) OR (X AND Z) OR (Y AND Z),  16 <= j <= 63

GG_j(X, Y, Z) = X XOR Y XOR Z,                          0 <= j <= 15
GG_j(X, Y, Z) = (X AND Y) OR (NOT X AND Z),            16 <= j <= 63
```

where X, Y, Z are 32-bit words.

### 4.4 Permutations

```
P0(X) = X XOR (X <<< 9) XOR (X <<< 17)
P1(X) = X XOR (X <<< 15) XOR (X <<< 23)
```

where X is a 32-bit word.

## 5 Algorithm description

### 5.1 Overview

For a message *m* of length *l* (where *l* < 2^64) in bits, the SM3 hash algorithm generates a 256-bit hash value through the processes of padding and iterative compression.

### 5.2 Padding

Assume the length of the message *m* is *l* bits. Firstly, append bit '1' to the end of the message. Then, append *k* bits of '0', such that *k* is the smallest non-negative integer satisfying *l* + 1 + *k* = 448 (mod 512). Finally, append a 64-bit bit string, representing the binary form of the length *l*. The resulting padded message *m'* will have a bit length that is a multiple of 512.

**Example:** For the message `011000010110001001100011`, with length *l* = 24, the padded bit string is:

```
01100001 01100010 01100011 1 00...00 00...011000
                              |--423 bits--| |--64 bits--|
                                             (binary form of l)
```

### 5.3 Iterative Compression

#### 5.3.1 Iteration Procedure

The padded message *m'* is split into 512-bit blocks: m' = B^(0) B^(1) ... B^(n-1), where n = (l + k + 65) / 512. The iteration procedure is:

```
FOR i = 0 TO n-1
    V(i+1) = CF(V(i), B(i))
ENDFOR
```

Here, *CF* is the compression function, V(0) is the 256-bit *IV*, and B(i) is the *i*-th block of the padded message. The result of the iterative procedure is V(n).

#### 5.3.2 Message Expansion

The message block B(i) is expanded to 132 words W_0, W_1, ..., W_67, W'_0, W'_1, ... W'_63, for use in the compression function *CF*:

a) Split the message block B(i) into 16 words W_0, W_1, ..., W_15.

b) FOR j = 16 TO 67:
```
W_j <- P1(W_{j-16} XOR W_{j-9} XOR (W_{j-3} <<< 15)) XOR (W_{j-13} <<< 7) XOR W_{j-6}
```

c) FOR j = 0 TO 63:
```
W'_j = W_j XOR W_{j+4}
```

#### 5.3.3 Compression Function

Let A, B, C, D, E, F, G, H be eight word registers, SS1, SS2, TT1, TT2 be four intermediate variables, and the compression function be V(i+1) = CF(V(i), B(i)), where 0 <= i <= n-1.

The computation procedure is:

```
ABCDEFGH <- V(i)
FOR j = 0 TO 63
    SS1 <- ((A <<< 12) + E + (T_j <<< (j mod 32))) <<< 7
    SS2 <- SS1 XOR (A <<< 12)
    TT1 <- FF_j(A, B, C) + D + SS2 + W'_j
    TT2 <- GG_j(E, F, G) + H + SS1 + W_j
    D <- C
    C <- B <<< 9
    B <- A
    A <- TT1
    H <- G
    G <- F <<< 19
    F <- E
    E <- P0(TT2)
ENDFOR
V(i+1) <- ABCDEFGH XOR V(i)
```

Words are stored in big-endian format.

### 5.4 Hash Value

```
ABCDEFGH <- V(n)
```

Output a 256-bit hash value: y = ABCDEFGH

## Annex A — Computation Examples

### A.1 Example 1

Input message: "abc" (ASCII: `616263`)

Padded message:

```
61626380 00000000 00000000 00000000 00000000 00000000 00000000 00000000
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000018
```

Expanded message W_0 ... W_67:

```
61626380 00000000 00000000 00000000 00000000 00000000 00000000 00000000
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000018
9092e200 00000000 000c0606 719c70ed 00000000 8001801f 939f7da9 00000000
2c6fa1f9 adaaef14 00000000 0001801e 9a965f89 49710048 23ce86a1 b2d12f1b
e1dae338 f8061807 055d68be 86cfd481 1f447d83 d9023dbf 185898e0 e0061807
050df55c cde0104c a5b9c955 a7df0184 6e46cd08 e3babdf8 70caa422 0353af50
a92dbca1 5f33cfd2 e16f6e89 f70fe941 ca5462dc 85a90152 76af6296 c922bdb2
68378cf5 97585344 09008723 86faee74 2ab908b0 4a64bc50 864e6e08 f07e6590
325c8f78 accb8011 e11db9dd b99c0545
```

Expanded message W'_0 ... W'_63:

```
61626380 00000000 00000000 00000000 00000000 00000000 00000000 00000000
00000000 00000000 00000000 00000018 9092e200 00000000 000c0606 719c70f5
00000000 00000000 00000000 00000018 9092e200 00000000 000c0606 719c70ed
b6f9fe70 e4dbef5c 23ce86a1 b2d0af05 7b4cbcb1 b177184f 2693ee1f 341efb9a
fe9e9ebb 210425b8 1d05f05e 66c9cc86 1a4988df 14e22df3 bde151b5 47d91983
6b4b3854 2e5aadb4 d5736d77 a48caed4 c76b71a9 bc89722a 91a5caab f45c4611
6379de7d da9ace80 97c00c1f 3e2d54f3 a263ee29 12f15216 7fafe5b5 4fd853c6
428e8445 dd3cef14 8f4ee92b 76848be4 18e587c8 e6af3c41 6753d7d5 49e260d5
```

**Hash value:**

```
66c7f0f4 62eeedd9 d1f2d46b dc10e4e2 4167c487 5cf2f7a2 297da02b 8f4ba8e0
```

### A.2 Example 2

Input message: "abcd" repeated 16 times (512 bits total, hex `61626364` repeated 16 times)

**Hash value:**

```
debe9ff9 2275b8a1 38604889 c18e5a4d 6fdb70e5 387e5765 293dcba3 9c0c5732
```
