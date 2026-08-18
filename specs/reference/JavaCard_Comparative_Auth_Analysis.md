---
title: "Comparative Analysis of Authentication Schemes on a Java Card Smart Card"
standard: Java Card 2.2.1
version: N/A
publisher: MEEC/IST/Technical University of Lisbon
topic: Authentication mechanism performance comparison on Java Card
---

# Comparative Analysis of Authentication Schemes on a Java Card Smart Card

**Author:** Jose Rafael Trigueiro de Carvalho, N. 56751, MEEC/IST/Technical University of Lisbon

## Abstract

Authentication schemes have been divided into two sorts: challenge-response and zero-knowledge protocols. This paper focuses on the performance of authentication schemes in Java Card, including a new challenge-response scheme based on a chaotic keystream generator.

Challenge-response authentication based on AES is faster and more secure than RSA, which is only feasible with coprocessor support. Due to the complexity of modular multiplication and modular exponentiation, the same applies to authentication based on zero-knowledge protocols. Demanding computations on the virtual machine are too slow for practical use. In addition, access to the cryptographic coprocessor is limited by the restrictive Java Card API.

We also present a challenge-response authentication scheme based on a stream-based chaotic cipher named eLoBa. The response time, for Java-based implementation, varies between 1.4sec for 16 rounds, and 2.5sec for 31 rounds. The eLoBa-based authentication scheme is about 10 times slower than the AES-based scheme, which is the fastest cryptosystem analysed. The maximum authentication time of 2.5 seconds is acceptable for most end-users, therefore, eLoBa-based authentication is suitable for contemporary smart cards.

**Index Terms:** Authentication, Java Card, Chaotic cryptography, Challenge-response, Zero-knowledge, Performance.

## 1 Introduction

With decreasing cost, as well as growing computational power and storage capacity, smart cards have become one of the electronic authentication tokens of choice.

Several authentication mechanisms have been proposed, some targeted to smart-cards, based on different cryptosystems. We propose the implementation of an authentication scheme based on chaotic-based keystream cipher eLoBa [27], and compare its performance against other known authentication schemes.

To allow reasonably fast implementations we must overcome the performance limitations of Java cards. However, the implementation of advanced cryptographic protocols is not trivial. The main performance bottlenecks are related to the inefficient execution of Java Card code, and to the inadequate access to the cryptographic coprocessor provided by the Java Card API. Workarounds have been proposed in order to allow reasonably fast implementations by exploiting the Java Card cryptographic library.

## 2 Authentication Mechanisms

Authentication schemes have been divided in two sorts: challenge-response and zero-knowledge protocols.

### 2.1 Challenge-Response

Challenge-response mechanism starts with the verifier sending a nonce value to the proofer, which replies with the ciphered result of the concatenation of the nonce value and verifier's identity. The optional verifier's identity prevents reflection attacks. The verifier authenticates the proofer if the ciphered result was generated with the proofer's secret key.

```
V -> P : n
P -> V : E_K(n, V*)
```

Several cryptosystems have been explored for smart cards, symmetric and asymmetric.

#### 2.1.1 Symmetric Cryptosystem AES

Symmetric cryptosystems are based on one secret key, shared only by the two communication participants. AES [8] processes data blocks of 128, 192 or 256 bits. Each data block is organized as a Byte matrix (designated State) of 4 lines times block size divided by 32.

AES has a variable number of rounds: 9 for 128-bit keys, 11 for 192-bit keys, and 13 for 256-bit keys.

Each regular round consists of four steps:
- SubstitutionByte according to a lookup table
- ShiftRows with every matrix row shifted a certain offset
- MixColumns that operates column multiplications in Galois field GF(2^8)
- AddRoundKey

MixColumn is the most expensive operation as it involves matrix multiplication in GF(2^8). A significant speed up can be achieved by using lookup tables with all the precomputed multiplications. We implemented the FIPS-197 [12] normalized version, as defined by NIST.

#### 2.1.2 Asymmetric Cryptosystem RSA

Asymmetric cryptosystem is based on two keys: a public key available to everyone, and a secret key known only by the owner.

RSA [26] explores factorization difficulty. Key generation steps:

1. Choose two distinct prime numbers p and q.
2. Compute modulus N = pq and Euler's totient function phi(N) = (p-1)(q-1).
3. Select an integer e such that 1 < e < phi(N) and gcd(e, phi(N)) = 1. The pair (e, N) is the public key.
4. Determine d = e^(-1) mod phi(N). The pair (d, N) is the secret key.

Ciphering and deciphering:

```
E_(e,N)(n) = n^e mod N
D_(d,N)(c) = c^d mod N
```

#### 2.1.3 Keystream Cryptosystem eLoBa

Keystream ciphers are a special kind of symmetric cipher systems, where plaintext bits are combined with an exclusive-or operation with a pseudorandom cipher bit stream.

We adopt eLoBa - a chaotic cipher bit stream [27]. The eLoBa architecture consists of:
- Chaotic Sub-System (based on discretization of 3D Lorenz non-linear differential equation)
- Chaotic Disturbance Sub-System (three 128-bit Linear Feedback Shift Registers)
- Key Mix Sub-System (receives triple (X,Y,Z) coordinates and generates two 128-bit keys)
- Init Sub-System (uses the key to settle initial values)

The Lorenz system:

```
X_{i+1} = X_i + Delta_i(sigma(y - x))
Y_{i+1} = Y_i + Delta_i(rho*x - y - xz)
Z_{i+1} = Z_i + Delta_i(xy - beta*z)
```

The system depicts chaotic behaviour when sigma > beta + 1, rho > 0 and rho > sigma(sigma+beta+3)/(sigma-beta-1). Chaotic properties interesting to cryptography:
- Values (Xj, Yj, Zj) are very sensitive to the initial value (X0, Y0, Z0)
- For real numbers, values never repeat (fixed-length integers do not satisfy this property)

**eLoBa Authentication:** The 128-bit challenge is divided as follows: (1) the upper 123 bits are XORed with eLoBa key, (2) the fifth bit selects the stream output, and (3) the lowest four bits are added to `0x10` to define the number of rounds that the chaotic subsystem must execute.

### 2.2 Zero-Knowledge Protocols

Zero-knowledge protocols (ZKP) are an interactive method for the prover to convince the verifier that he knows a value, without revealing it [14].

ZKP requires the prover to send first a witness to the verifier. The verifier sends interactively a challenge, and the prover replies with a value computed from the witness and his secret value. With a certain probability, the reply may be checked against a computation involving the challenge and the witness.

#### 2.2.1 Feige-Fiat-Shamir Protocol

Feige-Fiat-Shamir (FFS) [13] protocol is based on the difficulty to determine modular quadratic residues.

**Setup:** The product of two primes N = pq becomes publicly available. Primes must be at least 256 bits long and equal to 3 modulus 4. The proofer generates a secret set of k values S1, ..., Sk (all between 1 and N). From these values, proofer calculates the quadratic residues I1 = S1^(-2) mod N, ..., Sk^(-2) mod N and makes them publicly available. k should be 9.

**Protocol (executed t = 8 times):** The proofer selects a random value R (between 1 and N) and sends the witness X = R^2 mod N to the verifier. The verifier issues the challenge e (a random k-bit number), to which the proofer replies by calculating y = R * product(Sj^ej) mod N. The verifier computes y^2 * product(Vj^ej) mod N and accepts proof of identity if z = +/-x and z != 0.

#### 2.2.2 Guillou-Quisquater Protocol

Guillou-Quisquater (GQ) [16], particularly suitable for resource-constrained devices, is based on RSA. Implemented in three steps:

1. **Parameter selection:** A Trusted Authority makes publicly available N = pq, a public exponent v co-prime to phi(N). v should be at least 30 bits long. TA computes its private exponent s = v^(-1) mod phi.

2. **Certificate emission:** Proofer generates his string IDP. The verifier computes JP = hash(IDP, s), such that JP < N. TA delivers to Peggy the certificate sP = (JP)^(-1) mod N.

3. **Protocol (executed t times):** Proofer selects a nonce r in Z_N and sends witness x = r^v mod N. The verifier sends a nonce e (1 <= e <= v). Proofer computes y = r * sP^e mod N. Verifier computes z = JP^e * y^v mod N and accepts proof of identity if z = x and z != 0.

## 3 Smart Card Overview

Smart cards are tamper-resistant devices with an embedded chip, which allows data storage, processing and personal key management in a secure way.

### 3.1 Smart Card Hardware

The smart card hardware architecture consists of:
- CPU (mostly 8-bit, with internal clock multipliers, external clock 1-5 MHz)
- Memory system: ROM (16-400KB), EEPROM (1-500KB), RAM (256B-16KB)
- Contact points (VCC, GND, I/O serial line, CLK, RST)
- Optional dedicated cryptographic coprocessor (RSA/ECC, AES)

ROM stores the operating system routines, cryptographic algorithms and transmission protocols. RAM is used for temporal storage. EEPROM stores applications and OS parameters.

### 3.2 Communication Models

Smart cards adopt client-server paradigm (card = server, host = client). Communication is half duplex, achieved through a request-response protocol where APDUs are exchanged.

**Command APDU (C-APDU):**

| Mandatory header | | | | Optional body | |
|---|---|---|---|---|---|
| CLA | INS | P1 | P2 | Lc | Data field (up to 255 bytes) | Le |

**Response APDU (R-APDU):**

| Optional body | Mandatory trailer |
|---|---|
| Data field (up to 255 bytes) | SW1 | SW2 |

Transmission protocols: T=0 (asynchronous, half-duplex, byte oriented) and T=1 (asynchronous, half-duplex, block oriented).

### 3.3 Standards and Specifications

- **ISO/IEC 7816:** Physical characteristics, transmission protocols and security architecture
- **ISO/IEC 14443:** Properties and operation modes for contactless smart cards
- **GSM:** Smart cards in public and cellular systems
- **EMV:** Interoperability between payment systems based on smart cards
- **GlobalPlatform:** Secure and interoperable deployment and management of smart card applications
- **PC/SC:** General purpose architecture for using smart cards on personal computer systems

### 3.4 Smart Card Operating Systems

The chip operating system (COS) is a sequence of instructions permanently embedded in ROM. Basic functions include:
1. Management of interchange between the card and the outside world
2. Management of local files and data held in memory
3. Access control to information and functions
4. Management of card security and cryptographic algorithm procedures

MultOS and Java Card were the first platforms to allow hardware abstraction and multi-application deployment. Other platforms: Windows for Smart Cards (WfSC), BasicCard, SmartCard.NET.

### 3.5 Java Card

Java Card [7] enables applets (written in a subset of Java) to run on resource-constrained devices.

**Supported Java features:** boolean, byte, short; one-dimensional arrays; packages, classes, interfaces, exceptions; objects.

**Unsupported Java features:** int, long, double, float, char; string, multi-dimensional arrays; dynamical class loading; object cloning/serialization; threads; security manager; garbage collection.

Note: garbage collection and integer data type support are optional.

**Architecture:**
- Java Card Runtime Environment (JCRE) manages card resources, network communications, applet execution and security. Prevents applet interference through the applet firewall.
- Java Card Virtual Machine (JCVM) provides hardware abstraction. Distributed between smart card (on-card VM/interpreter) and workstation (off-card VM/converter).
- Application framework classes (APIs) provide functions coded in native instructions.

**Development steps:**
1. Java source files compiled with standard Java compiler (creates class file)
2. Java Card converter performs static tests and generates CAP file
3. CAP file loaded into smart card
4. On-card VM tests and interprets the CAP file

## 4 Performance

Performance measured with a Gemalto TOP GX4 smart card: Java Card 2.2.1 and Global Platform 2.1.1 compliant, approximately 68KB available memory. Dedicated coprocessor supports AES (128, 192, 256 bits) and RSA up to 2048 bits.

All values refer to total time required to carry out an authentication protocol.

**Overhead functions (mean over 5000 executions):**
- Smart card connection: 1.71ms
- Smart card disconnection: 0.20ms
- Applet selection: 3.21ms
- Data APDU (no data): 2.98ms

### 4.1 Coprocessor Efficiency

The most computationally expensive operation is modular exponentiation, followed by modular multiplication. Modular exponentiation is directly available through the RSA cipher in the Java Card Cryptographic API (coprocessors implement CRT optimization).

Modular multiplication cannot be directly executed on the cryptographic coprocessor (Java Card API does not provide support). Workaround: squaring multiplication method, based on the binomial theorem:

```
a * b mod n = ((a+b)^2 - a^2 - b^2) / 2
```

Limitation: RSA cipher on card operates only within valid RSA key bitlengths (starting from 512 bits), preventing use with short modulus values (e.g., eLoBa's 128-bit arithmetic).

Without coprocessor: Barrett reduction or Montgomery's method for modular multiplication (both have similar performance). Pure-java modular multiplication takes more than 2 seconds for 512-bit modulus. Squaring multiplication with coprocessor: 65ms for 512-bit operands, 120ms for 1024-bit operands.

### 4.2 Symmetric Cryptosystem AES

| Key size (bits) | 128 | 192 | 256 |
|---|---|---|---|
| Coprocessor (ms) | 16.09 | 16.70 | 16.97 |
| Programmed (ms) | 68.93 | 79.94 | 90.97 |

### 4.3 Asymmetric Cryptosystem RSA

Performance of public-key cryptosystems is heavily degraded by computationally expensive modular exponentiation. Without coprocessor, execution times for 64 and 128 bits are respectively 4.1s and 27.3s (based on Barrett reduction). These keysizes are nowadays unsafe.

### 4.4 Keystream Cryptosystem eLoBa

Execution times vary according to the number of rounds: 1.4 seconds for 16 rounds to 2.5 seconds for 31 rounds. These results refer to implementation without coprocessor support.

### 4.5 Zero-Knowledge Protocols

**With coprocessor (FFS: t=9 rounds, k=9-bit challenge; GQ: t=1, v=32 bits):**

| Modulus size (bits) | 512 | 1024 | 1536 | 2048 |
|---|---|---|---|---|
| FFS-C (s) | 2.6 | 3.9 | 5.1 | 7.7 |

With coprocessor, GQ is faster than FFS because modular exponentiation can be computed directly on the coprocessor (GQ computes two modular exponentiations and one modular multiplication, while FFS requires up to k+1 modular multiplications per round).

**Without coprocessor:**

| Modulus size (bits) | 512 | 1024 | 1536 |
|---|---|---|---|
| FFS-P (s) | 2.0 | 6.6 | 13.3 |
| GQ-P (s) | 2.3 | 7.0 | 14.8 |

Without coprocessor, execution costs for both protocols are similar and too slow for practical use.

## 5 Conclusions

- AES calculations are much faster than RSA calculations, even without dedicated coprocessors.
- GQ protocol stands similar in performance to RSA executed by a dedicated coprocessor.
- Without coprocessor, RSA and ZKP authentication on smart card is only feasible on short keylengths, which is unsafe.
- eLoBa keystream depicts excellent performance and does not require dedicated coprocessors.
- Java Card code is inherently inefficient; reasonably fast implementations are only possible for very efficient algorithms such as AES and eLoBa.
- Acceptable execution speeds can be obtained through clever usage of available high-level cryptographic methods. The main performance limitation remains the Java Card API, which provides very restrictive access to the cryptographic coprocessor.

## References

[1] PC/SC Workgroup. http://www.pcscworkgroup.com/

[2] Gemalto TOP GX4 Product Information. May 2010.

[3] P. Barrett. "Implementing the Rivest Shamir and Adleman public key encryption algorithm on a standard digital signal processor." Advances in Cryptology-Crypto'86, pages 311-323, 1987.

[4] L. Batina, J.-H. Hoepman, B. Jacobs, W. Mostowski, P. Vullers. "Developing efficient blinded attribute certificates on smart cards via pairings." 9th IFIP WG 8.8/11.1 CARDIS 2010, pages 209-222, April 2010.

[5] P. Bichsel, J. Camenisch, T. Gross, V. Shoup. "Anonymous credentials on a standard java card." ACM CCS '09, pages 600-610, 2009.

[6] A. Bosselaers, R. Govaerts, J. Vandewalle, V. Joos. "Comparison of three modular reduction functions." Crypto'93, LNCS 773, pages 175-186. Springer, 1994.

[7] Z. Chen. Java Card Technology for Smart Cards: Architecture and Programmer's Guide. Addison-Wesley, 2000.

[8] J. Daemen, V. Rijmen. The Design of Rijndael: AES. Springer, 2001.

[9] D.S. Dummit, R.M. Foote. Abstract Algebra. Wiley, 3rd edition, 2004.

[10] J. Elliot. "The MAOS trap [smart card platforms]." Computing Control Engineering Journal, 12(1):4-10, 2001.

[11] ETSI. Mobile technologies GSM.

[12] NIST FIPS-197. Advanced Encryption Standard. November 2001.

[13] U. Feige, A. Fiat, A. Shamir. "Zero-knowledge proofs of identity." Journal of Cryptology, 1(2):77-94, 1988.

[14] S. Goldwasser, S. Micali, C. Rackoff. "The knowledge complexity of interactive proof systems." 17th ACM STOC, pages 291-304, 1985.

[15] J. Grosschadl. "The Chinese Remainder Theorem and its application in a high-speed RSA crypto chip." ACSAC '00, pages 384-. IEEE, 2000.

[16] L.C. Guillou, J.-J. Quisquater. "A practical zero-knowledge protocol fitted to security microprocessor minimizing both transmission and memory." EUROCRYPT'88, pages 123-128, 1988.

[17] ISO/IEC 14443.

[18] ISO/IEC 7816.

[19] E.N. Lorenz. "Deterministic nonperiodic flow." Journal of the Atmospheric Sciences, 20(2):130-148, 1963.

[20] K. Markantonakis, K. Mayes. "An overview of the GlobalPlatform smart card specification." Information Security Technical Report, 8(1):17-29, 2003.

[21] K. Mayes, K. Markantonakis. Smart Cards, Tokens, Security and Applications. Springer, 2008.

[22] P.L. Montgomery. "Modular multiplication without trial division." Mathematics of Computation, 44(170):519-521, 1985.

[23] M. Mouly, M.-B. Pautet. The GSM System for Mobile Communications. Telecom Publishing, 1992.

[24] W. Rankl, W. Effing. Smart Card Handbook. Wiley, 3rd edition, 2003.

[25] W. Rankl, K. Cox. Smart Card Applications: Design models for using and programming smart cards. Wiley, 2007.

[26] R.L. Rivest, A. Shamir, L. Adleman. "A method for obtaining digital signatures and public-key cryptosystems." Communications of the ACM, 21(2):120-126, 1978.

[27] R.M. Silva, R.G. Crespo, M.S. Nunes. "Enhanced chaotic stream cipher for WSNs." Int'l Conference on Availability, Reliability and Security, pages 210-215, 2010.

[28] W. Stallings. Cryptography and Network Security: Principles and Practice. Prentice-Hall, 5th edition, 2010.

[29] M. Sterckx, B. Gierlichs, B. Preneel, I. Verbauwhede. "Efficient implementation of anonymous credentials on java card smart cards." IEEE WIFS 2009, pages 106-110, 2009.

[30] H. Tews, B. Jacobs. "Performance issues of selective disclosure and blinded issuing protocols on java card." WISTP '09, pages 95-111. Springer, 2009.
