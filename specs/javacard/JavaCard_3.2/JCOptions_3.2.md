---
title: Java Card Options List Specification
version: "3.2"
publisher: Oracle
topic: Optional features and configuration parameters for Java Card 3.2 Classic Edition
---

# Java Card Options List Specification

## 1 Overview

The Java Card Platform is extensible and offers a number of possible options for implementers to create products that fulfill a wide range of requirements and applications needs. In addition to these optional features, the specification also supports configuration parameters such as heap and stack sizes, transient memory size or transaction buffer size. All these enable the creation of products for a variety of hardware platforms with different resources constraints.

This document focuses only on optional features categorized as below.

### API Extensions

API extensions consist in a set of packages, each defining a feature set. Each extension package might optionally be supported in an implementation. If supported, all the classes and interfaces defined in an extension package must be implemented and embedded in the platform.

See section 3 - API - Extension packages (optional) for a detailed list of extension packages.

### API Optional Operations

The core API is made of a set of packages with classes or interfaces that must be included in any platform implementation. An application must be able to rely on these classes. However, some operations are specified as being optional and might throw an exception when used. This is specifically the case for cryptographic operations when the algorithm requested by the application is not supported by the implementation.

See section 4 - API - Optional operations for a detailed list of optional operations.

### Platform Optional Features

The Java Card Virtual Machine and Java Card Runtime Environment are also optionally supporting some features.

See section 5 - Platform optional features for a detailed list of platform options.

## 2 API - Core Packages (Mandatory)

These packages represent the minimal set of classes and interfaces that must be included in any Java Card platform implementation.

### Language Features

| Package | Description |
|---------|-------------|
| `java.lang`, `java.io` | Provides classes that are fundamental to the design of the Java Card technology subset of the Java programming language. |

### Application Framework

| Package | Description |
|---------|-------------|
| `javacard.framework` | Provides a framework of classes and interfaces for building, communicating with and working with Java Card technology-based applets. |

### Security and Cryptography

| Package | Description |
|---------|-------------|
| `javacard.security` | Provides classes and interfaces that contain publicly-available functionality for implementing a security and cryptography framework on the Java Card platform. |

## 3 API - Extension Packages (Optional)

The packages listed below can optionally be included in a specific Java Card platform implementation. When an optional feature is supported, the proposed API, which is defined based on the industry requirements, must be used instead of any other proprietary APIs to guarantee interoperability and avoid fragmentation.

| Package | Description |
|---------|-------------|
| `javacardx.apdu` | Extension package that enables support for ISO7816 specification defined optional APDU related mechanisms. See section 5 - Platform optional features - Extended APDU. |
| `javacardx.apdu.util` | Extension package containing helper classes to interpret APDU commands. |
| `javacardx.biometry` | Extension package that contains functionality for implementing a biometric framework on the Java Card platform. |
| `javacardx.biometry1toN` | Extension package that contains functionality for implementing a 1:N biometric framework on the Java Card platform. |
| `javacardx.crypto` | Extension package that contains functionality, which may be subject to export controls, for implementing a security and cryptography framework on the Java Card platform. |
| `javacardx.external` | Extension package that provides mechanisms to access memory subsystems which are not directly addressable by the Java Card runtime environment on the Java Card platform (e.g. Mifare). |
| `javacardx.framework.event` | Extension package that defines a framework to handle different source of events. |
| `javacardx.framework.math` | Extension package to perform operations on Big Numbers in either binary form or Binary Coded Decimal (BCD) form and perform parity computations. |
| `javacardx.framework.nio` | Extension package that defines buffers, which are containers for data. |
| `javacardx.framework.string` | Extension package that contains common utility functions for manipulating UTF-8 encoded character strings. |
| `javacardx.framework.time` | Extension package that defines classes to handle system uptime and perform operations on time durations. |
| `javacardx.framework.tlv` | Extension package for managing the storage of BER TLV formatted data, based on the ASN.1 BER encoding rules of ISO/IEC 8825-1:2002, as well as parsing and editing BER TLV formatted data in I/O buffers. |
| `javacardx.framework.util` | Extension package that contains common utility functions for manipulating arrays of primitive components - byte, short or int. |
| `javacardx.framework.util.intx` | Extension package that contains common utility functions for using int components. This package is optional and can only be implemented on a platform also supporting the int primitive type. It contains the `JCint` class which provides methods for functionality similar to that of the `javacard.framework.Util` class but with int component equivalents, like reading an int from a `byte[]`, writing an int into a `byte[]` or creating a transient `int[]`. |
| `javacard.framework.service`, `java.rmi` | Extension package providing a service framework of classes and interfaces that allow a Java Card technology-based applet to be designed as an aggregation of service components. |
| `javacardx.security` | Extension package that contains functionality for implementing security countermeasures to protect security relevant applet assets on the Java Card platform. |
| `javacardx.security.cert` | Extension package that provides classes to handle certificates (e.g. X.509 certificates). |
| `javacardx.security.derivation` | Extension package that provides classes implementing cryptographic derivation functions (e.g. KDF, PRF). |
| `javacardx.security.util` | Extension package defining utility classes for security framework (e.g. monotonic counters). |

## 4 API - Optional Operations

The operations listed in this section are optional. This means that the class and methods must be included but an implementation may throw an exception (e.g. `CryptoException.NO_SUCH_ALGORITHM`) if the specified combination of parameters is not supported.

### Package javacard.framework

#### javacard.framework.OwnerPINBuilder class

`OwnerPINBuilder.buildOwnerPIN(byte tryLimit, byte maxPINSize, byte ownerPINType)`

- `OWNER_PIN`
- `OWNER_PIN_X`
- `OWNER_PIN_X_WITH_PREDECREMENT`

> Note: method throws `SystemException.ILLEGAL_USE` if the specified ownerPINType is not supported.

#### javacard.framework.SensitiveArrays class

`SensitiveArrays.makeIntegritySensitiveArray(byte type, byte memory, byte length)`

> Note: method throws `SystemException.ILLEGAL_USE` if the sensitive arrays are not supported.

### Package javacard.security

#### javacard.security.Checksum class

`Checksum.getInstance(byte alg, boolean ext)`

- `ALG_ISO3309_CRC16`
- `ALG_ISO3309_CRC32`

#### javacard.security.KeyAgreement class

`KeyAgreement.getInstance(byte alg, boolean ext)`

- `ALG_DH_PLAIN`
- `ALG_EC_PACE_GM`
- `ALG_EC_SVDP_DH`
- `ALG_EC_SVDP_DH_KDF`
- `ALG_EC_SVDP_DH_PLAIN`
- `ALG_EC_SVDP_DH_PLAIN_XY`
- `ALG_EC_SVDP_DHC`
- `ALG_EC_SVDP_DHC_KDF`
- `ALG_EC_SVDP_DHC_PLAIN`
- `ALG_XDH` (since 3.0.1)
- `ALG_SM2` (since 3.0.1)
- `ALG_SM2_WITH_CONFIRMATION`

#### javacard.security.KeyBuilder class

##### `KeyBuilder.buildKey(byte type, short length, boolean ext)`

| Type | Supported Lengths |
|------|-------------------|
| `TYPE_AES` | LENGTH_AES_xxx |
| `TYPE_AES_TRANSIENT_DESELECT` | LENGTH_AES_xxx |
| `TYPE_AES_TRANSIENT_RESET` | LENGTH_AES_xxx |
| `TYPE_DES` | LENGTH_DES_xxx |
| `TYPE_DES_TRANSIENT_DESELECT` | LENGTH_DES_xxx |
| `TYPE_DES_TRANSIENT_RESET` | LENGTH_DES_xxx |
| `TYPE_DH_PARAMETERS` | LENGTH_DH_xxx |
| `TYPE_DH_PRIVATE` | LENGTH_DH_xxx |
| `TYPE_DH_PRIVATE_TRANSIENT_DESELECT` | LENGTH_DH_xxx |
| `TYPE_DH_PRIVATE_TRANSIENT_RESET` | LENGTH_DH_xxx |
| `TYPE_DH_PUBLIC` | LENGTH_DH_xxx |
| `TYPE_DH_PUBLIC_TRANSIENT_DESELECT` | LENGTH_DH_xxx |
| `TYPE_DH_PUBLIC_TRANSIENT_RESET` | LENGTH_DH_xxx |
| `TYPE_DSA_PARAMETERS` | LENGTH_DSA_xxx |
| `TYPE_DSA_PRIVATE` | LENGTH_DSA_xxx |
| `TYPE_DSA_PRIVATE_TRANSIENT_DESELECT` | LENGTH_DSA_xxx |
| `TYPE_DSA_PRIVATE_TRANSIENT_RESET` | LENGTH_DSA_xxx |
| `TYPE_DSA_PUBLIC` | LENGTH_DSA_xxx |
| `TYPE_EC_F2M_PARAMETERS` | LENGTH_EC_F2M_xxx |
| `TYPE_EC_F2M_PRIVATE` | LENGTH_EC_F2M_xxx |
| `TYPE_EC_F2M_PRIVATE_TRANSIENT_DESELECT` | LENGTH_EC_F2M_xxx |
| `TYPE_EC_F2M_PRIVATE_TRANSIENT_RESET` | LENGTH_EC_F2M_xxx |
| `TYPE_EC_F2M_PUBLIC` | LENGTH_EC_F2M_xxx |
| `TYPE_EC_FP_PARAMETERS` | LENGTH_EC_FP_xxx |
| `TYPE_EC_FP_PRIVATE` | LENGTH_EC_FP_xxx |
| `TYPE_EC_FP_PRIVATE_TRANSIENT_DESELECT` | LENGTH_EC_FP_xxx |
| `TYPE_EC_FP_PRIVATE_TRANSIENT_RESET` | LENGTH_EC_FP_xxx |
| `TYPE_EC_FP_PUBLIC` | LENGTH_EC_FP_xxx |
| `TYPE_GENERIC_SECRET` | 1..32 |
| `TYPE_HMAC` | LENGTH_HMAC_xxx |
| `TYPE_HMAC_TRANSIENT_DESELECT` | LENGTH_HMAC_xxx |
| `TYPE_HMAC_TRANSIENT_RESET` | LENGTH_HMAC_xxx |
| `TYPE_KOREAN_SEED` | LENGTH_KOREAN_SEED_xxx |
| `TYPE_KOREAN_SEED_TRANSIENT_DESELECT` | LENGTH_KOREAN_SEED_xxx |
| `TYPE_KOREAN_SEED_TRANSIENT_RESET` | LENGTH_KOREAN_SEED_xxx |
| `TYPE_RSA_CRT_PRIVATE` | LENGTH_RSA_xxx |
| `TYPE_RSA_CRT_PRIVATE_TRANSIENT_DESELECT` | LENGTH_RSA_xxx |
| `TYPE_RSA_CRT_PRIVATE_TRANSIENT_RESET` | LENGTH_RSA_xxx |
| `TYPE_RSA_PRIVATE` | LENGTH_RSA_xxx |
| `TYPE_RSA_PRIVATE_TRANSIENT_DESELECT` | LENGTH_RSA_xxx |
| `TYPE_RSA_PRIVATE_TRANSIENT_RESET` | LENGTH_RSA_xxx |
| `TYPE_RSA_PUBLIC` | LENGTH_RSA_xxx |
| `TYPE_SM4` | LENGTH_SM4 |
| `TYPE_XEC` | N/A (returned by `Key.getType()` for XEC keys created with `KeyBuilder.buildXECKey()`) |

> Note: The `LENGTH_XXX` constants are examples; an implementation may support more.

##### `KeyBuilder.buildKey(byte alg, byte memtype, short length, boolean ext)`

##### `KeyBuilder.buildKeyWithSharedDomain(byte alg, byte memtype, Key params, boolean ext)`

| Type | Supported Lengths |
|------|-------------------|
| `ALG_TYPE_AES` | LENGTH_AES_xxx |
| `ALG_TYPE_DES` | LENGTH_DES_xxx |
| `ALG_TYPE_DH_PARAMETERS` | LENGTH_DH_xxx |
| `ALG_TYPE_DH_PRIVATE` | LENGTH_DH_xxx |
| `ALG_TYPE_DH_PUBLIC` | LENGTH_DH_xxx |
| `ALG_TYPE_DSA_PARAMETERS` | LENGTH_DSA_xxx |
| `ALG_TYPE_DSA_PRIVATE` | LENGTH_DSA_xxx |
| `ALG_TYPE_DSA_PUBLIC` | LENGTH_DSA_xxx |
| `ALG_TYPE_EC_F2M_PARAMETERS` | LENGTH_EC_F2M_xxx |
| `ALG_TYPE_EC_F2M_PRIVATE` | LENGTH_EC_F2M_xxx |
| `ALG_TYPE_EC_F2M_PUBLIC` | LENGTH_EC_F2M_xxx |
| `ALG_TYPE_EC_FP_PARAMETERS` | LENGTH_EC_FP_xxx |
| `ALG_TYPE_EC_FP_PRIVATE` | LENGTH_EC_FP_xxx |
| `ALG_TYPE_EC_FP_PUBLIC` | LENGTH_EC_FP_xxx |
| `ALG_TYPE_GENERIC_SECRET` | 1..32 |
| `ALG_TYPE_HMAC` | LENGTH_HMAC_xxx |
| `ALG_TYPE_KOREAN_SEED` | LENGTH_KOREAN_SEED_xxx |
| `ALG_TYPE_RSA_CRT_PRIVATE` | LENGTH_RSA_xxx |
| `ALG_TYPE_RSA_PRIVATE` | LENGTH_RSA_xxx |
| `ALG_TYPE_RSA_PUBLIC` | LENGTH_RSA_xxx |
| `ALG_TYPE_SM4` | LENGTH_SM4 |

##### `KeyBuilder.buildXECKey(NamedParameterSpec, short, boolean)`

- `NamedParameterSpec.BRAINPOOLP192R1`
- `NamedParameterSpec.BRAINPOOLP192T1`
- `NamedParameterSpec.BRAINPOOLP224R1`
- `NamedParameterSpec.BRAINPOOLP224T1`
- `NamedParameterSpec.BRAINPOOLP256R1`
- `NamedParameterSpec.BRAINPOOLP256T1`
- `NamedParameterSpec.BRAINPOOLP320R1`
- `NamedParameterSpec.BRAINPOOLP320T1`
- `NamedParameterSpec.BRAINPOOLP384R1`
- `NamedParameterSpec.BRAINPOOLP384T1`
- `NamedParameterSpec.BRAINPOOLP512R1`
- `NamedParameterSpec.BRAINPOOLP512T1`
- `NamedParameterSpec.ED25519`
- `NamedParameterSpec.ED448`
- `NamedParameterSpec.FRP256V1`
- `NamedParameterSpec.SECP192R1`
- `NamedParameterSpec.SECP224R1`
- `NamedParameterSpec.SECP256R1`
- `NamedParameterSpec.SECP384R1`
- `NamedParameterSpec.SECP521R1`
- `NamedParameterSpec.SM2`
- `NamedParameterSpec.X25519`
- `NamedParameterSpec.X448`

#### javacard.security.KeyPair class

`KeyPair(byte algorithm, short length)`

- `ALG_DH`
- `ALG_DSA`
- `ALG_EC_F2M`
- `ALG_EC_F2P`
- `ALG_RSA`
- `ALG_RSA_CRT`

#### javacard.security.MessageDigest class

`MessageDigest.getInstance(byte alg, boolean ext)`

- `ALG_MD5`
- `ALG_NULL` (N/A - only used as digest parameter for Signature instances)
- `ALG_RIPEMD160`
- `ALG_SHA`
- `ALG_SHA_224` (since 3.0.1)
- `ALG_SHA_256`
- `ALG_SHA_384`
- `ALG_SHA_512`
- `ALG_SHA3_224`
- `ALG_SHA3_256`
- `ALG_SHA3_384`
- `ALG_SHA3_512`
- `ALG_SM3`

#### javacard.security.RandomData class

`RandomData.getInstance(byte alg)` [deprecated]

`RandomData.getInstance(byte alg, boolean ext)`

- `ALG_FAST`
- `ALG_KEYGENERATION`
- `ALG_PRESEEDED_DRBG`
- `ALG_PSEUDO_RANDOM` (deprecated)
- `ALG_SECURE_RANDOM` (deprecated)
- `ALG_TRNG`

#### javacard.security.Signature class

##### `Signature.getInstance(byte alg, boolean ext)`

| Algorithm | Corresponding (digest, cipher, padding) |
|-----------|----------------------------------------|
| `ALG_AES_CMAC_128` | SIG_CIPHER_AES_CMAC128 |
| `ALG_AES_MAC_128_NOPAD` | SIG_CIPHER_AES_MAC128 |
| `ALG_DES_MAC4_ISO9797_1_M1_ALG3` | ALG_NULL, SIG_CIPHER_DES_MAC4 |
| `ALG_DES_MAC4_ISO9797_1_M2_ALG3` | ALG_NULL, SIG_CIPHER_DES_MAC4 |
| `ALG_DES_MAC4_ISO9797_M1` | SIG_CIPHER_DES_MAC4 |
| `ALG_DES_MAC4_ISO9797_M2` | SIG_CIPHER_DES_MAC4 |
| `ALG_DES_MAC4_NOPAD` | SIG_CIPHER_DES_MAC4 |
| `ALG_DES_MAC4_PKCS5` | SIG_CIPHER_DES_MAC4 |
| `ALG_DES_MAC8_ISO9797_1_M1_ALG3` | ALG_NULL, SIG_CIPHER_DES_MAC8 |
| `ALG_DES_MAC8_ISO9797_1_M2_ALG3` | ALG_NULL, SIG_CIPHER_DES_MAC8 |
| `ALG_DES_MAC8_ISO9797_M1` | SIG_CIPHER_DES_MAC8 |
| `ALG_DES_MAC8_ISO9797_M2` | SIG_CIPHER_DES_MAC8 |
| `ALG_DES_MAC8_NOPAD` | SIG_CIPHER_DES_MAC8 |
| `ALG_DES_MAC8_PKCS5` | SIG_CIPHER_DES_MAC8 |
| `ALG_DSA_SHA` | SIG_CIPHER_DSA |
| `ALG_ECDSA_SHA` | SIG_CIPHER_ECDSA |
| `ALG_ECDSA_SHA_224` | ALG_SHA_224, SIG_CIPHER_ECDSA |
| `ALG_ECDSA_SHA_256` | SIG_CIPHER_ECDSA |
| `ALG_ECDSA_SHA_384` | SIG_CIPHER_ECDSA |
| `ALG_ECDSA_SHA_512` | SIG_CIPHER_ECDSA |
| `ALG_HMAC_MD5` | SIG_CIPHER_HMAC |
| `ALG_HMAC_RIPEMD160` | ALG_RIPEMD160, SIG_CIPHER_HMAC |
| `ALG_HMAC_SHA_256` | SIG_CIPHER_HMAC |
| `ALG_HMAC_SHA_384` | SIG_CIPHER_HMAC |
| `ALG_HMAC_SHA_512` | SIG_CIPHER_HMAC |
| `ALG_HMAC_SHA1` | SIG_CIPHER_HMAC |
| `ALG_KOREAN_SEED_MAC_NOPAD` | SIG_CIPHER_KOREAN_SEED_MAC, PAD_NOPAD |
| `ALG_RSA_MD5_PKCS1` | SIG_CIPHER_RSA |
| `ALG_RSA_MD5_PKCS1_PSS` | SIG_CIPHER_RSA |
| `ALG_RSA_MD5_RFC2409` | SIG_CIPHER_RSA |
| `ALG_RSA_RIPEMD160_ISO9796` | SIG_CIPHER_RSA |
| `ALG_RSA_RIPEMD160_ISO9796_MR` | SIG_CIPHER_RSA |
| `ALG_RSA_RIPEMD160_PKCS1` | SIG_CIPHER_RSA |
| `ALG_RSA_RIPEMD160_PKCS1_PSS` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_224_PKCS1` | ALG_SHA_224, SIG_CIPHER_RSA |
| `ALG_RSA_SHA_224_PKCS1_PSS` | ALG_SHA_224, SIG_CIPHER_RSA |
| `ALG_RSA_SHA_256_PKCS1` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_256_PKCS1_PSS` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_384_PKCS1` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_384_PKCS1_PSS` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_512_PKCS1` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_512_PKCS1_PSS` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_ISO9796` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_ISO9796_MR` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_PKCS1` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_PKCS1_PSS` | SIG_CIPHER_RSA |
| `ALG_RSA_SHA_RFC2409` | SIG_CIPHER_RSA |

##### `Signature.getInstance(byte digest, byte cipher, byte padding, boolean ext)`

**Digest algorithms:**

- `ALG_MD5`
- `ALG_RIPEMD160`
- `ALG_SHA`
- `ALG_SHA_224`
- `ALG_SHA_256`
- `ALG_SHA_384`
- `ALG_SHA_512`
- `ALG_SHA3_224`
- `ALG_SHA3_256`
- `ALG_SHA3_384`
- `ALG_SHA3_512`

**Cipher algorithms:**

- `SIG_CIPHER_AES_CMAC128`
- `SIG_CIPHER_AES_MAC128`
- `SIG_CIPHER_DES_MAC4`
- `SIG_CIPHER_DES_MAC8`
- `SIG_CIPHER_DSA`
- `SIG_CIPHER_ECDSA`
- `SIG_CIPHER_ECDSA_PLAIN`
- `SIG_CIPHER_EDDSA`
- `SIG_CIPHER_EDDSAPH`
- `SIG_CIPHER_EDDSA_ED25519`
- `SIG_CIPHER_EDDSA_ED448`
- `SIG_CIPHER_EDDSAPH_ED25519` (since 3.2)
- `SIG_CIPHER_EDDSAPH_ED448`
- `SIG_CIPHER_HMAC`
- `SIG_CIPHER_KOREAN_SEED_MAC`
- `SIG_CIPHER_RSA`
- `SIG_CIPHER_SM2`
- `SIG_CIPHER_SM4_MAC128` (since 3.2)

**Padding schemes:**

- `PAD_NOPAD` (since 3.2)
- `PAD_NULL` (since 3.2)
- `PAD_ISO9796_MR_SCHEME_1_OPTION_2`
- `PAD_ISO9796_MR_SCHEME_2_OPTION_2`
- `PAD_ISO9796_MR_SCHEME_3_OPTION_2`
- `PAD_PKCS1` (since 3.2)
- `PAD_PKCS1_OAEP` (since 3.2)
- `PAD_PKCS1_OAEP_EXT_PARAMETERS` (N/A for Signature operations, since 3.2)
- `PAD_PKCS1_OAEP_SHA224`
- `PAD_PKCS1_OAEP_SHA256`
- `PAD_PKCS1_OAEP_SHA3_224`
- `PAD_PKCS1_OAEP_SHA3_256`
- `PAD_PKCS1_OAEP_SHA3_384`
- `PAD_PKCS1_OAEP_SHA3_512`
- `PAD_PKCS1_OAEP_SHA384`
- `PAD_PKCS1_OAEP_SHA512`
- `PAD_PKCS1_PSS_EXT_PARAMETERS`

### Package javacardx.crypto

#### javacardx.crypto.Cipher class

##### `Cipher.getInstance(byte alg, boolean ext)`

- `ALG_AES_BLOCK_128_CBC_NOPAD`
- `ALG_AES_BLOCK_128_ECB_NOPAD`
- `ALG_AES_BLOCK_192_CBC_NOPAD`
- `ALG_AES_BLOCK_192_ECB_NOPAD`
- `ALG_AES_BLOCK_256_CBC_NOPAD`
- `ALG_AES_BLOCK_256_ECB_NOPAD`
- `ALG_AES_CBC_ISO9797_M1`
- `ALG_AES_CBC_ISO9797_M2`
- `ALG_AES_CBC_PKCS5`
- `ALG_AES_CFB`
- `ALG_AES_CTR`
- `ALG_AES_ECB_ISO9797_M1`
- `ALG_AES_ECB_ISO9797_M2`
- `ALG_AES_ECB_PKCS5`
- `ALG_AES_XTS`
- `ALG_DES_CBC_ISO9797_M1`
- `ALG_DES_CBC_ISO9797_M2`
- `ALG_DES_CBC_NOPAD`
- `ALG_DES_CBC_PKCS5`
- `ALG_DES_ECB_ISO9797_M1`
- `ALG_DES_ECB_ISO9797_M2`
- `ALG_DES_ECB_NOPAD`
- `ALG_DES_ECB_PKCS5`
- `ALG_KOREAN_SEED_CBC_NOPAD`
- `ALG_KOREAN_SEED_ECB_NOPAD`
- `ALG_RSA_ISO14888`
- `ALG_RSA_ISO9796`
- `ALG_RSA_NOPAD`
- `ALG_RSA_PKCS1`
- `ALG_RSA_PKCS1_OAEP`

##### `Cipher.getInstance(byte cipher, byte padding, boolean ext)`

**Cipher algorithms:**

- `CIPHER_AES_CBC`
- `CIPHER_AES_ECB`
- `CIPHER_AES_CTR`
- `CIPHER_AES_CFB`
- `CIPHER_AES_XTS`
- `CIPHER_DES_CBC`
- `CIPHER_DES_ECB`
- `CIPHER_KOREAN_SEED_CBC`
- `CIPHER_KOREAN_SEED_ECB`
- `CIPHER_RSA`
- `CIPHER_SM2`
- `CIPHER_SM4_CBC`
- `CIPHER_SM4_ECB`

**Padding schemes:**

- `PAD_NULL` (only used for algorithms where padding is not applicable: AES_CTR, AES_CFB, AES_XTS)
- `PAD_NOPAD`
- `PAD_ISO9797_M1`
- `PAD_ISO9797_M2`
- `PAD_PKCS5`
- `PAD_PKCS1`
- `PAD_PKCS1_OAEP`
- `PAD_PKCS1_OAEP_EXT_PARAMETERS`
- `PAD_PKCS1_OAEP_SHA224`
- `PAD_PKCS1_OAEP_SHA256`
- `PAD_PKCS1_OAEP_SHA3_224`
- `PAD_PKCS1_OAEP_SHA3_256`
- `PAD_PKCS1_OAEP_SHA3_384`
- `PAD_PKCS1_OAEP_SHA3_512`
- `PAD_PKCS1_OAEP_SHA384`
- `PAD_PKCS1_OAEP_SHA512`
- `PAD_PKCS1_PSS_EXT_PARAMETERS`
- `PAD_ISO9796_MR_SCHEME_1_OPTION_2` (N/A for Cipher operations)
- `PAD_ISO9796_MR_SCHEME_2_OPTION_2` (N/A for Cipher operations)
- `PAD_ISO9796_MR_SCHEME_3_OPTION_2` (N/A for Cipher operations)
- `PAD_ISO14888`

### Package javacardx.security.derivation

#### javacardx.security.derivation.DerivationFunction class

`DerivationFunction.getInstance(byte alg, boolean ext)`

- `ALG_KDF_COUNTER_MODE`
- `ALG_KDF_DPI_MODE`
- `ALG_KDF_FEEDBACK_MODE`
- `ALG_PRF_TLS11`
- `ALG_PRF_TLS_12`
- `ALG_KDF_IEEE_1363`
- `ALG_KDF_ICAO_MRTD`
- `ALG_KDF_ANSI_X9_63`
- `ALG_KDF_HKDF`
- `ALG_HKDF_EXPAND_LABEL_TLS13`

## 5 Platform Optional Features

### APDU Logical Channels

A Java Card platform implementation must support 1 basic logical channel and may optionally support up to 20 logical channels on each physical I/O interface. See [JCRE] specification section 4.

### Extended APDU

The support for extended APDU length (i.e. APDU payload greater than 255 bytes) is optional. If the extended length is supported by an implementation, the `javacardx.apdu` package must be included in the API allowing applications to use this feature. See [JCRE] specification section 9.4.

### 32-bit Integer Support

A Java Card platform implementation may optionally support 32-bit int type. See [JCVM] specification section 2.2.3.

### Garbage Collector

A Java Card platform implementation may optionally support Garbage Collection. See [JCVM] specification section 2.2.3.

### Extended CAP Format

A Java Card platform implementation must support the compact CAP file format. Support for extended CAP file format is optional. The Extended CAP file format is used to deploy applications and libraries made of multiple public or private packages and can embed a much larger amount of code compared to compact format. See [JCVM] specification section 2.2.3.
