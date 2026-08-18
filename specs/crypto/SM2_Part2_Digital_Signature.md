---
title: "SM2 Digital Signature Algorithm"
standard: "GM/T 0003.2-2012"
version: "2012"
publisher: "State Cryptography Administration of China"
topic: "SM2 elliptic curve public key cryptography - Part 2: Digital signature algorithm"
---

# SM2 Digital Signature Algorithm

## 1 Scope

This part of GM/T 0003 specifies the digital signature algorithm of the public key cryptographic algorithm SM2 based on elliptic curves, including the digital signature generation and verification algorithms, and demonstrates examples of digital signature and verification and the corresponding processes.

This part is applicable to digital signature generation and verification in commercial cryptographic applications. It meets the security requirements of identity authentication and data integrity and authenticity in many kinds of cryptographic applications. Besides, this part also provides standardization positioning and reference to product and technology for manufacturers of security products, improves the creditability and maneuverability of security products.

## 2 Normative references

The following parts are necessary for the application of this document. For all the references with noted dates, only the version with noted date is suitable for this document. For the references without dates, the newest version (including all the modified lists) are suitable for this part.

GM/T 0003.1-2012, Public key cryptographic algorithm SM2 based on elliptic curves - Part 1: General

## 3 Terms and definitions

The following terms and definitions are applicable to this document.

### 3.1 message

any bit string of finite length

### 3.2 signed message

a list of data entry comprised of a message and a digital signature of this message

### 3.3 signature key

the secret data reserved by the signer in the digital signature process, i.e. the secret key of the signer

### 3.4 signature process

the process of inputting a message, a signature secret key and system parameters of an elliptic curve and outputting a digital signature

### 3.5 distinguishing identifier

the information that can identify the identity of an entity without ambiguity

## 4 Symbols

The following symbols are applicable to this part.

| Symbol | Description |
|--------|-------------|
| A, B | two users who use the public key cryptography system |
| a, b | elements in F_q which define an elliptic curve E over F_q |
| d_A | the private key of user A |
| E(F_q) | the set of rational points on elliptic curves E over F_q (including the infinity point O) |
| e | the output of a cryptographic hash function on input M |
| e' | the output of a cryptographic hash function on input M' |
| F_q | the finite field with q elements |
| G | a base point of an elliptic curve with prime order |
| H_v() | a cryptographic hash function with v bits message digest |
| ID_A | the distinguishing identifier of user A |
| M | the message to be signed |
| M' | the message to be verified |
| mod n | the operation of modulo n, for example, 23 mod 7 = 2 |
| n | the order of a base point G where n is a prime factor of #E(F_q) |
| O | the infinity point or zero point, identity of the additive group of elliptic curve |
| P_A | the public key of user A |
| q | the number of elements of finite field F_q |
| x\|\|y | the concatenation of x and y, where x and y are bit strings or byte strings |
| Z_A | the hash value of the distinguishing identifier of user A, part of the system parameters of elliptic curves and the public key of user A |
| (r, s) | the sent signature |
| (r', s') | the received signature |
| [k]P | a point which is k times of point P on elliptic curves, i.e. [k]P = P + P + ... + P (k times), where k is a positive integer |
| [x, y] | the set of integers which are greater than or equal to x and less than or equal to y |

## 5 Digital signature algorithm

### 5.1 General

The digital signature algorithm generates a digital signature of data by a signer and verifies the validity of the signature by a verifier. Every signer has a private key and a corresponding public key, where the private key is used to generate a signature and the public key is used by the verifier to verify the signature. Before the signature process, message M_bar (including Z_A and M) should be compressed using a cryptographic hash function. Before the verification process, M_bar' (including Z_A and M') should be compressed using a cryptographic hash function.

### 5.2 System parameters of elliptic curves

The system parameters of elliptic curves includes the size q of finite field F_q (when q = 2^m, also identifiers of representation of elements and reduced polynomial are involved), two element a, b in F_q which define a equation of the elliptic curves E(F_q), a base point G = (x_G, y_G) (G != O) over E(F_q) where x_G and y_G are two elements of F_q, the order n of G and other optional parameters (e.g. the cofactor h of n).

The system parameters of elliptic curves and their validation shall be in line with the regulations in Clause 5 of GM/T 0003.1-2012.

### 5.3 User's key pair

The key pair of the user A includes the private key d_A and the public key P_A = [d_A]G = (x_A, y_A).

The generation algorithm of user's key pair and the verification of public key should be in line with the regulations in Clause 6 of GM/T 0003.1-2012.

### 5.4 Auxiliary functions

#### 5.4.1 Overview

Two kinds of auxiliary functions are involved in the digital signature algorithm based on elliptic curves specified in this part: cryptographic hash functions and random number generators.

#### 5.4.2 Cryptographic hash functions

This part adopts the cryptographic hash functions approved by the State Cryptography Administration such as the SM3 cryptographic hash algorithm.

#### 5.4.3 Random number generators

This part adopts random number generators approved by the State Cryptography Administration.

### 5.5 Other information of user

User A, as the signer, has a distinguishing identifier ID_A of length entlen_A bits. Notation ENTL_A are the two bytes converted from integer entlen_A. In the digital signature algorithm based on elliptic curves specified in this part, both the signer and the verifier shall use cryptographic hash functions to obtain user A's hash value Z_A. Convert the data types of the elliptic curve equation parameters a, b, the coordinates (x_G, y_G) of G and P_A's coordinates (x_A, y_A) to bit string as specified in Clauses 4.2.6 and 4.2.5 of GM/T 0003.1-2012. Then:

Z_A = H_256(ENTL_A || ID_A || a || b || x_G || y_G || x_A || y_A)

## 6 Digital signature generation algorithm and its process

### 6.1 Digital signature generation algorithm

Let M be the message to be signed. In order to obtain a signature (r, s) of the message M, user A as a signer should do the following:

- **A1**: Set M_bar = Z_A || M
- **A2**: Compute e = H_v(M_bar), and convert the type of data e to be integer as specified in Clauses 4.2.4 and 4.2.3 of GM/T 0003.1-2012
- **A3**: Generate a random number k in [1, n-1] using random number generators
- **A4**: Compute (x_1, y_1) = [k]G, and convert the type of data x_1 to be integer as specified in Clause 4.2.8 of GM/T 0003.1-2012
- **A5**: Compute r = (e + x_1) mod n. If r = 0 or r + k = n, then go to A3
- **A6**: Compute s = ((1 + d_A)^(-1) * (k - r * d_A)) mod n. If s = 0, then go to A3
- **A7**: Convert the type of data r, s to be bit strings according to the details in Clause 4.2.2 of GM/T 0003.1-2012. Then the signature of message M is (r, s).

Note: examples of digital signature generation process, see Annex A.

### 6.2 Process of digital signature generation algorithm

```
Initial data of user A: (elliptic curve system parameters, Z_A, M, P_A, d_A)

Step 1: set M_bar = Z_A || M
Step 2: compute e = H_v(M_bar)
Step 3: generate a random number k in [1, n-1]
Step 4: compute a point (x_1, y_1) = [k]G
Step 5: compute r = (e + x_1) mod n
        if r = 0 or r + k = n → go to Step 3
Step 6: compute s = ((1 + d_A)^(-1) * (k - r * d_A)) mod n
        if s = 0 → go to Step 3
Step 7: the signature is (r, s)

Output: message M and its signature (r, s)
```

## 7 Digital signature verification algorithm and its process

### 7.1 Digital signature verification algorithm

To verify the received message M' and its digital signature (r', s'), as a verifier, user B should implement the following operations:

- **B1**: Verify whether r' in [1, n-1] holds; If not, the verifier outputs reject.
- **B2**: Verify whether s' in [1, n-1] holds; If not, the verifier outputs reject.
- **B3**: Set M_bar' = Z_A || M'.
- **B4**: Compute e' = H_v(M_bar') and convert the type of data e' to be integer as specified in Clauses 4.2.4 and 4.2.3 of GM/T 0003.1-2012.
- **B5**: Convert the type of data r', s' to be integers as specified in Clause 4.2.3 of GM/T 0003.1-2012 and compute t = (r' + s') mod n. If t = 0, then the verifier output reject.
- **B6**: Compute the point (x_1', y_1') = [s']G + [t]P_A.
- **B7**: Convert the type of data x_1' to be integer with the way in Clause 4.2.8 of GM/T 0003.1-2012. Compute R = (e' + x_1') mod n and verify whether R = r' holds. If so, the verifier outputs accept, otherwise outputs reject.

Note: If Z_A is not the hash function value of user A, the verifier obviously outputs reject. For examples of digital signature verification process illustration, see Annex A.

### 7.2 Process of digital signature verification algorithm

```
Initial data of user B: (elliptic curve system parameters, Z_A, P_A, M', (r', s'))

Step 1: verify r' in [1, n-1]
        if not → reject
Step 2: verify s' in [1, n-1]
        if not → reject
Step 3: set M_bar' = Z_A || M'
Step 4: compute e' = H_v(M_bar')
Step 5: compute t = (r' + s') mod n
        if t = 0 → reject
Step 6: compute a point (x_1', y_1') = [s']G + [t]P_A
Step 7: compute R = (e' + x_1') mod n
        if R = r' → accept
        else → reject
```

## Annex A (informative) - Examples of digital signature and verification

### A.1 General requirements

This annex adopts the cryptographic hash function which is specified in the GM/T 0004-2012 Cryptographic Hash Algorithm SM3, whose input is bit strings of length less than 2^64, and output is a hash values of length 256 bits, denoted by H_256(.).

In this annex, for all values represented in hexadecimal form, the left is the most significant side and the right is the least significant side.

In this annex, all messages are denoted as ASCII encoding.

Suppose user A's identity is ALICE123@YAHOO.COM. Its ASCII encoding ID_A is `414C49434531323340594148 4F4F2E434F4D`. ENTL_A = `0090`.

### A.2 Digital signature of elliptic curves over F_p

The elliptic curve equation is: y^2 = x^3 + ax + b

**Example 1: F_p-256**

| Parameter | Value |
|-----------|-------|
| prime p | `8542D69E4C044F18E8B92435BF6FF7DE457283915C45517D722EDB8B08F1DFC3` |
| coefficient a | `787968B4FA32C3FD2417842E73BBFEFF2F3C848B6831D7E0EC65228B3937E498` |
| coefficient b | `63E4C6D3B23B0C849CF84241484BFE48F61D59A5B16BA06E6E12D1DA27C5249A` |
| coordinate x_G | `421DEBD61B62EAB6746434EBC3CC315E32220B3BADD50BDC4C4E6C147FEDD43D` |
| coordinate y_G | `0680512BCBB42C07D47349D2153B70C4E5D7FDFCBFA36EA1A85841B9E46E09A2` |
| order n | `8542D69E4C044F18E8B92435BF6FF7DD297720630485628D5AE74EE7C32E79B7` |
| message M | message digest |
| private key d_A | `128B2FA8BD433C6C068C8D803DFF79792A519A55171B1B650C23661D15897263` |
| coordinate x_A | `0AE4C7988AA0F119471BEE11825BE46202BB79E2A5844495E97C04FF4DF2548A` |
| coordinate y_A | `7C0240F88F1CD4E16352A73C17B7F16F07353E53A176D684A9FE0C6BB798E857` |

**Hash value Z_A** = H_256(ENTL_A || ID_A || a || b || x_G || y_G || x_A || y_A):

`F4A38489E32B45B6F876E3AC2168CA392362DC8F23459C1D1146FC3DBFB7BC9A`

**Intermediate values in signature generation:**

M_bar = Z_A || M:
`F4A38489E32B45B6F876E3AC2168CA392362DC8F23459C1D1146FC3DBFB7BC9A6D65737361676520646967657374`

e = H_256(M_bar):
`B524F552CD82B8B028476E005C377FB19A87E6FC682D48BB5D42E3D9B9EFFE76`

random number k:
`6CB28D99385C175C94F94E934817663FC176D925DD72B727260DBAAE1FB2F96F`

point (x_1, y_1) = [k]G:
- x_1: `110FCDA57615705D5E7B9324AC4B856D23E6D9188B2AE47759514657CE25D112`
- y_1: `1C65D68A4A08601DF24B431E0CAB4EBE084772B3817E85811A8510B2DF7ECA1A`

r = (e + x_1) mod n:
`40F1EC59F793D9F49E09DCEF49130D4194F79FB1EED2CAA55BACDB49C4E755D1`

(1 + d_A)^(-1):
`79BFCF3052C80DA7B939E0C6914A18CBB2D96D8555256E83122743A7D4F5F956`

s = (1 + d_A)^(-1) * (k - r * d_A) mod n:
`6FC6DAC32C5D5CF10C77DFB20F7C2EB667A457872FB09EC56327A67EC7DEEBE7`

**Signature (r, s):**
- r: `40F1EC59F793D9F49E09DCEF49130D4194F79FB1EED2CAA55BACDB49C4E755D1`
- s: `6FC6DAC32C5D5CF10C77DFB20F7C2EB667A457872FB09EC56327A67EC7DEEBE7`

**Verification intermediate values:**

e' = H_256(M_bar'):
`B524F552CD82B8B028476E005C377FB19A87E6FC682D48BB5D42E3D9B9EFFE76`

t = (r' + s') mod n:
`2B75F07ED7ECE7CCC1C8986B991F441AD324D6D619FE06DD63ED32E0C997C801`

point (x_0', y_0') = [s']G:
- x_0': `7DEACE5FD121BC385A3C6317249F413D28C17291A60DFD83B835A45392D22B0A`
- y_0': `2E49D5E5279E5FA91E71FD8F693A64A3C4A9461115A4FC9D79F34EDC8BDDEBD0`

point (x_00', y_00') = [t]P_A:
- x_00': `1657FA75BF2ADCDC3C1F6CF05AB7B45E04D3ACBE8E4085CFA669CB2564F17A9F`
- y_00': `19F0115F21E16D2F5C3A485F8575A128BBCDDF80296A62F6AC2EB842DD058E50`

point (x_1', y_1') = [s']G + [t]P_A:
- x_1': `110FCDA57615705D5E7B9324AC4B856D23E6D9188B2AE47759514657CE25D112`
- y_1': `1C65D68A4A08601DF24B431E0CAB4EBE084772B3817E85811A8510B2DF7ECA1A`

R = (e' + x_1') mod n:
`40F1EC59F793D9F49E09DCEF49130D4194F79FB1EED2CAA55BACDB49C4E755D1`

### A.3 Digital signature of elliptic curves over F_2^m

The elliptic curve equation is: y^2 + xy = x^3 + ax^2 + b

**Example 2: F_2^m-257**

| Parameter | Value |
|-----------|-------|
| generator polynomial | x^257 + x^12 + 1 |
| coefficient a | 0 |
| coefficient b | `00E78BCD09746C202378A7E72B12BCE00266B9627ECB0B5A25367AD1AD4CC6242B` |
| coordinate x_G | `00CDB9CA7F1E6B0441F658343F4B10297C0EF9B6491082400A62E7A7485735FADD` |
| coordinate y_G | `013DE74DA65951C4D76DC89220D5F7777A611B1C38BAE260B175951DC8060C2B3E` |
| order n | `7FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFBC972CF7E6B6F900945B3C6A0CF6161D` |
| message M | message digest |
| private key d_A | `771EF3DBFF5F1CDC32B9C57293047619 1998B2BF7CB981D7F5B39202645F0931` |
| coordinate x_A | `0165961645281A8626607B917F657D7E9382F1EA5CD931F40F6627F357542653B2` |
| coordinate y_A | `01686522130D590FB8DE635D8FCA715CC6BF3D05BEF3F75DA5D543454448166612` |

**Hash value Z_A** = H_256(ENTL_A || ID_A || a || b || x_G || y_G || x_A || y_A):

`26352AF82EC19F207BBC6F9474E11E90CE0F7DDACE03B27F801817E897A81FD5`

**Intermediate values in signature generation:**

M_bar = Z_A || M:
`26352AF82EC19F207BBC6F9474E11E90CE0F7DDACE03B27F801817E897A81FD56D65737361676520646967657374`

e = H_256(M_bar):
`AD673CBDA311417129A9EAA5F9AB1AA1633AD47718A84DFD46C17C6FA0AA3B12`

random number k:
`36CD79FC8E24B7357A8A7B4A46D454C397703D6498158C605399B341ADA186D6`

point (x_1, y_1) = [k]G:
- x_1: `003FD87D6947A15F9425B32EDD39381ADFD5E71CD4BB357E3C6A6E0397EEA7CD66`
- y_1: `0080771114 6D73951E9EB373A658214054B7B56D1D50B4CD6EB32ED387A65AA6A2`

r = (e + x_1) mod n:
`6D3FBA26EAB2A1054F5D198332E335817C8AC453ED26D3391CD4439D825BF25B`

(1 + d_A)^(-1):
`73AF2954F951A9DFF5B4C8F7119DAA1C230C9BADE60568D05BC3F4321E1F4260`

s = (1 + d_A)^(-1) * (k - r * d_A) mod n:
`3124C5688D95F0A10252A9BED033BEC84439DA384621B6D6FAD77F94B74A9556`

**Signature (r, s):**
- r: `6D3FBA26EAB2A1054F5D198332E335817C8AC453ED26D3391CD4439D825BF25B`
- s: `3124C5688D95F0A10252A9BED033BEC84439DA384621B6D6FAD77F94B74A9556`

**Verification intermediate values:**

e' = H_256(M_bar'):
`AD673CBDA311417129A9EAA5F9AB1AA1633AD47718A84DFD46C17C6FA0AA3B12`

t = (r' + s') mod n:
`1E647F8F784891A651AFC3420316F44A042D71944C91910F835086C82CB07194`

point (x_0', y_0') = [s']G:
- x_0': `00252CF6B63A044FCE553EAA773E1E926444E0DAA10E4B887389D11552EA6418F7`
- y_0': `00776F3C5DB3A0D3129EAE44E021C2866792E4264BE1BEEBCA3B8159DCA382653A`

point (x_00', y_00') = [t]P_A:
- x_00': `0007DA3F040EFB9C281BE107ECC389F56FE76A680BB5FDEE1DD554DC11EB477C88`
- y_00': `017BA2845DC65945C3D48926C70C953A1AF29CE2E19A7EEE6BE0269FB4803CA68B`

point (x_1', y_1') = [s']G + [t]P_A:
- x_1': `003FD87D6947A15F9425B32EDD39381ADFD5E71CD4BB357E3C6A6E0397EEA7CD66`
- y_1': `00807711146D73951E9EB373A658214054B7B56D1D50B4CD6EB32ED387A65AA6A2`

R = (e' + x_1') mod n:
`6D3FBA26EAB2A1054F5D198332E335817C8AC453ED26D3391CD4439D825BF25B`
