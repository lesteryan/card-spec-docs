---
title: FIDO U2F Raw Message Formats
version: "1.2"
publisher: FIDO Alliance
topic: U2F protocol raw message encoding for registration and authentication
date: 2017-04-11
status: Proposed Standard
---

# FIDO U2F Raw Message Formats

## 1. Notation

Type names, attribute names and element names are written as `code`.

String literals are enclosed in `""`, e.g. `"UAF-TLV"`.

In formulas, `|` denotes byte-wise concatenation.

DOM APIs are described using the ECMAScript [ECMA-262] bindings for WebIDL [WebIDL].

U2F specific terminology used in this document is defined in [FIDOGlossary].

Symbolic constants such as `U2F_REGISTER`, referred to when defining messages in this document, have their values defined in [U2FHeader].

### 1.1 Key Words

The key words "must", "must not", "required", "shall", "shall not", "should", "should not", "recommended", "may", and "optional" in this document are to be interpreted as described in [RFC2119].

## 2. Introduction

> **Note:** Reading the 'FIDO U2F Overview' (see [U2FOverview]) is recommended as background for this document.

U2F Tokens provide cryptographic assertions that can be verified by relying parties. Typically, the relying party is a web server, and the cryptographic assertions are used as second-factors (in addition to passwords) during user authentication.

U2F Tokens are typically small special-purpose devices that aren't directly connected to the Internet (and hence, able to talk directly to the relying party). Therefore, they rely on a FIDO Client to relay messages between the token and the relying party. Typically, the FIDO Client is a web browser.

The U2F protocol supports two operations: registration and authentication. The registration operation introduces the relying party to a freshly-minted keypair under control of the U2F token. The authentication operation proves possession of a previously-registered keypair to the relying party. Both operations consist of three phases:

1. **Setup**: The FIDO Client contacts the relying party and obtains a challenge. Using the challenge (and possibly other data obtained from the relying party and/or prepared by the FIDO Client itself), the FIDO Client prepares a request message for the U2F Token.

2. **Processing**: The FIDO Client sends the request message to the token, and the token performs cryptographic operations on the message, creating a response message. This response message is sent back to the FIDO Client.

3. **Verification**: The FIDO Client transmits the token's response message, along with other data necessary for the relying party to verify the token response, to the relying party. The relying party then processes the token response and verifies its correctness. A correct registration response causes the relying party to register a new public key for a user; a correct authentication response causes the relying party to accept that the client is in possession of the corresponding private key.

Request messages are created by the relying party and consumed by the U2F token. Response messages are created by the U2F token and consumed by the relying party.

As the messages flow from relying party (through the FIDO Client) to the U2F token and back, they undergo various transformations and encodings. Some of these transformations are up to individual implementations and are not standardized as part of FIDO U2F. For example, FIDO U2F does not prescribe how request and response messages are encoded between the FIDO Client and the relying party.

However, to ensure that U2F tokens from different vendors can work across U2F-compliant web sites, certain encodings are standardized:

1. FIDO U2F standardizes a Javascript API prescribing how a web application can pass request messages into the FIDO Client (when the web browser is the FIDO Client), and the encoding of response messages.

2. FIDO U2F standardizes how request and response messages are encoded when sent over USB, NFC, Bluetooth, and Bluetooth Low-Energy transports to U2F tokens. In addition to specifying the encoding, the transport level specification also specifies the format for control messages and error responses.

This document describes the "raw", or canonical, format of the messages — without regard to the various encodings prescribed in U2F transport standards or that implementors might choose. The raw format is important for two reasons:

1. Encodings described elsewhere may refer to the raw messages in this document. For example, a Javascript API might refer to a parameter as the Base64-encoding of a raw registration response message.

2. Cryptographic signatures are calculated over raw data. For example, the standard might prescribe that a certain cryptographic signature is taken over bytes 5 through 60 of a certain raw message.

## 3. U2F Message Framing

The U2F protocol is based on a request-response mechanism, where a requester sends a request message to a U2F device, which always results in a response message being sent back.

The request message must be "framed" to send to the lower layer. The framing tells the lower transport layer which command is being sent and carries the raw message contents. The framing also specifies how the transport carries back the response and any meta-information such as an error code.

Framing is defined based on the ISO 7816-4:2005 APDU format.

### 3.1 Request Message Framing

The raw request message is framed as a command APDU:

```
CLA INS P1 P2 [Lc <request-data>] [Le]
```

Where:

- **CLA**: Reserved for the underlying transport protocol (if applicable). The host application shall set this byte to zero.
- **INS**: U2F command code, defined in the following sections.
- **P1, P2**: Parameter 1 and 2, defined by each command.
- **Lc**: The length of the request-data. Omitted if there are no request data bytes.
- **Le**: The maximum expected length of the response data. May be omitted if no response data are expected.

The precise APDU format depends on the encoding choice. There are two different encodings: short and extended length. The differences are in how Lc and Le are encoded. Refer to transport-specific encoding documents for which encodings are allowed.

#### 3.1.1 Command and Parameter Values

| INS  | Command              | P1                    | P2     |
|------|----------------------|-----------------------|--------|
| `0x01` | `U2F_REGISTER`     | `0x03` \| `0x07` \| `0x08` | `0x00` |
| `0x02` | `U2F_AUTHENTICATE` | `0x03` \| `0x07` \| `0x08` | `0x00` |
| `0x03` | `U2F_VERSION`      | `0x00`                | `0x00` |
| `0x40`–`0xbf` | `VENDOR_SPECIFIC` | NA               | NA     |

#### 3.1.2 Short Encoding

In short encoding, the maximum length of request-data is 255 bytes. Let `Nc = |<request-data>|`:

- If `Nc = 0`, Lc is omitted.
- Otherwise, Lc is encoded as a single byte containing the value of `Nc`.

Let `Ne` = the maximum length of the response data. In short encoding, the maximum value of `Ne` is 256 bytes:

- For `Ne` between 1 and 255, Le contains the value of `Ne`.
- When `Ne = 256`, Le contains the value `0`.

If no response bytes are expected, Le may be omitted.

#### 3.1.3 Extended Length Encoding

In extended length encoding, the maximum length of request-data is 65,535 bytes. Let `Nc = |<request-data>|`:

- If `Nc = 0`, Lc is omitted.
- Otherwise, Lc is encoded as: `0x00 MSB(Nc) LSB(Nc)` — three bytes, a leading zero followed by the big-endian length.

Let `Ne` = the maximum length of the response data. Maximum value is 65,536 bytes. Let `Le1 = MSB(Ne)` and `Le2 = LSB(Ne)`:

- When `Ne = 65536`, `Le1 = 0` and `Le2 = 0`.
- When Lc is present (`Nc > 0`), Le is encoded as: `Le1 Le2`
- When Lc is absent (`Nc = 0`), Le is encoded as: `0x00 Le1 Le2`

### 3.2 Response Message Framing

The raw response data is framed as a response APDU:

```
<response-data> SW1 SW2
```

SW1 and SW2 are the status word bytes 1 and 2, respectively, forming a 16-bit status word. SW1 is the most-significant byte; SW2 is the least-significant byte.

### 3.3 Status Codes

The following ISO 7816-4 defined status words have special meaning in U2F:

| Status Word | Constant | Meaning |
|-------------|----------|---------|
| `0x9000` | `SW_NO_ERROR` | The command completed successfully without error. |
| `0x6985` | `SW_CONDITIONS_NOT_SATISFIED` | The request was rejected due to test-of-user-presence being required. |
| `0x6A80` | `SW_WRONG_DATA` | The request was rejected due to an invalid key handle. |
| `0x6700` | `SW_WRONG_LENGTH` | The length of the request was invalid. |
| `0x6E00` | `SW_CLA_NOT_SUPPORTED` | The Class byte of the request is not supported. |
| `0x6D00` | `SW_INS_NOT_SUPPORTED` | The Instruction of the request is not supported. |

Each implementation may define vendor-specific status codes providing additional error information. Only the error codes listed above will be handled by U2F FIDO Client; others are treated as general errors.

## 4. Registration Messages

### 4.1 Registration Request Message — U2F_REGISTER

This message initiates a U2F token registration. The FIDO Client first contacts the relying party to obtain a challenge, then constructs the registration request message. The message has two parts:

- **Challenge parameter [32 bytes]**: The SHA-256 hash of the Client Data — a stringified JSON data structure prepared by the FIDO Client. Among other things, the Client Data contains the challenge from the relying party. See Section 7 for a detailed explanation of Client Data.

- **Application parameter [32 bytes]**: The SHA-256 hash of the UTF-8 encoding of the application identity of the application requesting the registration. (See [FIDOAppIDAndFacets] for details.)

### 4.2 Registration Response Message: Error — Test-of-User-Presence Required

This error message is output by the U2F token if no test-of-user-presence could be obtained. The error message details are specified in the framing for the underlying transport (see Section 3).

### 4.3 Registration Response Message: Success

This message is output by the U2F token once it has created a new keypair in response to the registration request. U2F tokens should verify user presence before returning a success message (otherwise they should return a test-of-user-presence-required message). Its raw representation is the concatenation of the following:

- **Reserved byte [1 byte]**: For legacy reasons, has the value `0x05`.

- **User public key [65 bytes]**: The uncompressed x,y-representation of a curve point on the P-256 NIST elliptic curve.

- **Key handle length byte [1 byte]**: Specifies the length of the key handle. Unsigned (range 0–255).

- **Key handle [variable length]**: A handle that allows the U2F token to identify the generated key pair. U2F tokens may wrap the generated private key and the application id it was generated for, and output that as the key handle.

- **Attestation certificate [variable length]**: An X.509 DER format certificate. Parsing the X.509 certificate unambiguously establishes its ending.

- **Signature [variable length, 71–73 bytes]**: An ECDSA signature (on P-256) over the following byte string:
  - A byte reserved for future use [1 byte] with the value `0x00`.
  - The application parameter [32 bytes] from the registration request message.
  - The challenge parameter [32 bytes] from the registration request message.
  - The key handle [variable length]. (The key handle length is not included in the signature base string — this causes no ambiguity because all other parameters are fixed-length.)
  - The user public key [65 bytes].

The signature is encoded in ANSI X9.62 format (see [ECDSA-ANSI]).

The signature is verified by the relying party using the public key certified in the attestation certificate. The relying party should also verify that the attestation certificate was issued by a trusted certification authority.

Once the relying party verifies the signature, it should store the public key and key handle for use in future authentication operations.

## 5. Authentication Messages

### 5.1 Authentication Request Message — U2F_AUTHENTICATE

This message initiates a U2F token authentication. The FIDO Client first contacts the relying party to obtain a challenge, then constructs the authentication request message. The message has five parts:

- **Control byte (P1)**: Determined by the FIDO Client — the relying party cannot specify its value. The FIDO Client sets the control byte to one of the following:

  - `0x07` ("check-only"): The U2F token simply checks whether the provided key handle was originally created by this token, and whether it was created for the provided application parameter. If so, the token must respond with authentication response message: error: test-of-user-presence-required (which signals a success condition despite the name). If the key handle was not created by this token, or was created for a different application parameter, the token must respond with authentication response message: error: bad-key-handle.

  - `0x03` ("enforce-user-presence-and-sign"): The U2F token performs a real signature and responds with either an authentication response message: success or an appropriate error response. The signature should only be provided if user presence could be validated.

  - `0x08` ("dont-enforce-user-presence-and-sign"): The U2F token performs a real signature and responds with either an authentication response message: success or an appropriate error response. The signature may be provided without validating user presence.

  Other control byte values are reserved for future use.

  During registration, the FIDO Client may send authentication requests to figure out whether the U2F token has already been registered, using the check-only value. In all other cases (i.e., during authentication), the FIDO Client must use enforce-user-presence-and-sign or don't-enforce-user-presence-and-sign.

- **Challenge parameter [32 bytes]**: The SHA-256 hash of the Client Data — a stringified JSON data structure prepared by the FIDO Client. See Section 7 for details.

- **Application parameter [32 bytes]**: The SHA-256 hash of the UTF-8 encoding of the application identity as provided by the relying party.

- **Key handle length byte [1 byte]**: Specifies the length of the key handle. Unsigned (range 0–255).

- **Key handle [variable length]**: The key handle, provided by the relying party, obtained during registration.

### 5.2 Authentication Response Message: Error — Test-of-User-Presence Required

This error message is output by the U2F token if no test-of-user-presence could be obtained. The error message details are specified in the framing for the underlying transport (see Section 3).

### 5.3 Authentication Response Message: Error — Bad Key Handle

This error message is output by the U2F token if the provided key handle was not originally created by this token, or if it was created by this token but for a different application parameter. The error message details are specified in the framing for the underlying transport (see Section 3).

### 5.4 Authentication Response Message: Success

This message is output by the U2F token after processing/signing the authentication request message. Its raw representation is the concatenation of the following:

- **User presence byte [1 byte]**: Bit 0 indicates whether user presence was verified. If Bit 0 is set to `1`, user presence was verified. If Bit 0 is set to `0`, user presence was not verified. Bits 1 through 7 shall be `0`; other values are reserved for future use.

- **Counter [4 bytes]**: Big-endian representation of a counter value that the U2F token increments every time it performs an authentication operation. (See [U2FImplCons] for more detail.)

- **Signature**: An ECDSA signature (on P-256) over the following byte string:
  - The application parameter [32 bytes] from the authentication request message.
  - The user presence byte [1 byte].
  - The counter [4 bytes].
  - The challenge parameter [32 bytes] from the authentication request message.

The signature is encoded in ANSI X9.62 format (see [ECDSA-ANSI]).

The signature is verified by the relying party using the public key obtained during registration.

## 6. Other Messages

### 6.1 GetVersion Request and Response — U2F_VERSION

The FIDO Client can query the U2F token about the U2F protocol version it implements. The protocol version described in this document is `U2F_V2`.

The response message's raw representation is the ASCII representation of the string `'U2F_V2'` (without quotes, without NUL terminator).

The command takes no flags — P1 and P2 are `0`, and takes no data as input.

Short encoding layout (hexadecimal):

```
CLA  INS  P1   P2   Le
00   03   00   00   00
```

Extended length encoding layout (hexadecimal):

```
CLA  INS  P1   P2   Le
00   03   00   00   00   00
```

### 6.2 Extensions and Vendor-Specific Messages

Command codes in the range `U2F_VENDOR_FIRST` to `U2F_VENDOR_LAST` (`0x40`–`0xbf`) may be used for vendor-specific implementations (e.g., testing commands). The FIDO client will never generate these commands. All other command codes are RFU and may not be used.

## 7. Client Data

| Term | Definition |
|------|------------|
| websafe-base64 encoding | "Base 64 Encoding with URL and Filename Safe Alphabet" from Section 5 of [RFC4648], without padding. |
| stringified javascript object | A JSON object (starting with `{` and ending with `}`) whose keys are property names and values are corresponding property values. Only "data objects" can be stringified. |

The registration and authentication request messages contain a challenge parameter defined as the SHA-256 hash of a stringified JSON data structure (UTF-8 encoded) prepared by the FIDO client. The FIDO Client must send the Client Data (rather than its hash — the challenge parameter) to the relying party during the verification phase, where the relying party re-generates the challenge parameter by hashing the client data, in order to verify signatures on both registration and authentication response messages.

When the FIDO Client is a web browser, the client data is defined as follows (WebIDL):

```webidl
dictionary ClientData {
    DOMString             typ;
    DOMString             challenge;
    DOMString             origin;
    (DOMString or JwkKey) cid_pubkey;
};
```

### 7.1 Dictionary ClientData Members

**`typ`** of type `DOMString`
The constant `'navigator.id.getAssertion'` for authentication, and `'navigator.id.finishEnrollment'` for registration.

**`challenge`** of type `DOMString`
The websafe-base64-encoded challenge provided by the relying party.

**`origin`** of type `DOMString`
The facet id of the caller, i.e., the web origin of the relying party. (Note: this might be more accurately called `'facet_id'`, but the legacy name is kept for compatibility with existing implementations in Chrome.)

**`cid_pubkey`** of type `(DOMString or JwkKey)`
The Channel ID public key used by this browser to communicate with the above origin. This parameter is optional:
- Missing if the browser doesn't support Channel ID.
- Present and set to the constant `'unused'` if the browser supports Channel ID but is not using it for the above origin.
- Otherwise present and of type `JwkKey` (when both browser and origin server support Channel ID).

The `JwkKey` is a dictionary representing the public key used by a browser for the Channel ID TLS extension. The current version of the Channel ID draft prescribes the algorithm ([ECDSA-ANSI]) and curve, so the dictionary has the following parameters:

```webidl
dictionary JwkKey {
    DOMString kty;
    DOMString crv;
    DOMString x;
    DOMString y;
};
```

### 7.2 Dictionary JwkKey Members

**`kty`** of type `DOMString`
Signature algorithm used for Channel ID, i.e., the constant `'EC'`.

**`crv`** of type `DOMString`
Elliptic curve on which this public key is defined, i.e., the constant `'P-256'`.

**`x`** of type `DOMString`
Websafe-base64-encoding of the x coordinate of the public key (big-endian, 32-byte value).

**`y`** of type `DOMString`
Websafe-base64-encoding of the y coordinate of the public key (big-endian, 32-byte value).

## 8. Examples

### 8.1 Registration Example

Attestation private key:
```
f3fccc0d00d8031954f90864d43c247f4bf5f0665c6b50cc17749a27d1cf7664
```

Corresponding attestation public key:
```
048d617e65c9508e64bcc5673ac82a6799da3c1446682c258c463fffdf58dfd2fa
3e6c378b53d795c4a4dffb4199edd7862f23abaf0203b4b8911ba0569994e101
```

Attestation certificate (DER hex):
```
3082013c3081e4a003020102020a47901280001155957352300a06082a8648ce3d
0403023017311530130603550403130c476e756262792050696c6f74301e170d31
32303831343138323933325a170d3133303831343138323933325a3031312f302d
0603550403132650696c6f74476e756262792d302e342e312d343739303132383030
30313135353935373335323059301306072a8648ce3d020106082a8648ce3d030107
034200048d617e65c9508e64bcc5673ac82a6799da3c1446682c258c463fffdf58
dfd2fa3e6c378b53d795c4a4dffb4199edd7862f23abaf0203b4b8911ba0569994
e101300a06082a8648ce3d0403020347003044022060cdb6061e9c22262d1aac1d
96d8c70829b2366531dda268832cb836bcd30dfa0220631b1459f09e6330055722
c8d89b7f48883b9089b88d60d1d9795902b30410df
```

Client data:
```json
{"typ":"navigator.id.finishEnrollment","challenge":"vqrS6WXDe1JUs5_c3i4-LkKIHRr-3XVb3azuA5TifHo","cid_pubkey":{"kty":"EC","crv":"P-256","x":"HzQwlfXX7Q4S5MtCCnZUNBw3RMzPO9tOyWjBqRl4tJ8","y":"XVguGFLIZx1fXg3wNqfdbn75hi4-_7-BxhMljw42Ht4"},"origin":"http://example.com"}
```

Client data hash (challenge parameter):
```
4142d21c00d94ffb9d504ada8f99b721f4b191ae4e37ca0140f696b6983cfacb
```

Application id: `http://example.com`

Application id hash (application parameter):
```
f0e6a6a97042a4f1f1c87f5f7d44315b2d852c2df5c7991cc66241bf7072d1c4
```

Generated key pair:

Private key:
```
9a9684b127c5e3a706d618c86401c7cf6fd827fd0bc18d24b0eb842e36d16df1
```

Public key:
```
04b174bc49c7ca254b70d2e5c207cee9cf174820ebd77ea3c65508c26da51b657
c1cc6b952f8621697936482da0a6d3d3826a59095daf6cd7c03e2e60385d2f6d9
```

Key handle:
```
2a552dfdb7477ed65fd84133f86196010b2215b57da75d315b7b9e8fe2e3925a
6019551bab61d16591659cbaf00b4950f7abfe6660e2e006f76868b772d70c25
```

Signature base string for the registration response message:
```
00f0e6a6a97042a4f1f1c87f5f7d44315b2d852c2df5c7991cc66241bf7072d1c4
4142d21c00d94ffb9d504ada8f99b721f4b191ae4e37ca0140f696b6983cfacb
2a552dfdb7477ed65fd84133f86196010b2215b57da75d315b7b9e8fe2e3925a
6019551bab61d16591659cbaf00b4950f7abfe6660e2e006f76868b772d70c25
04b174bc49c7ca254b70d2e5c207cee9cf174820ebd77ea3c65508c26da51b657
c1cc6b952f8621697936482da0a6d3d3826a59095daf6cd7c03e2e60385d2f6d9
```

Signature over the base string (using attestation private key):
```
304502201471899bcc3987e62e8202c9b39c33c19033f7340352dba80fcab017db9230e4
02210082677d673d891933ade6f617e5dbde2e247e70423fd5ad7804a6d3d3961ef871
```

Complete registration response message:
```
0504b174bc49c7ca254b70d2e5c207cee9cf174820ebd77ea3c65508c26da51b657
c1cc6b952f8621697936482da0a6d3d3826a59095daf6cd7c03e2e60385d2f6d9
402a552dfdb7477ed65fd84133f86196010b2215b57da75d315b7b9e8fe2e3925a
6019551bab61d16591659cbaf00b4950f7abfe6660e2e006f76868b772d70c25
3082013c3081e4a003020102020a47901280001155957352300a06082a8648ce3d
0403023017311530130603550403130c476e756262792050696c6f74301e170d31
32303831343138323933325a170d3133303831343138323933325a3031312f302d
0603550403132650696c6f74476e756262792d302e342e312d343739303132383030
30313135353935373335323059301306072a8648ce3d020106082a8648ce3d030107
034200048d617e65c9508e64bcc5673ac82a6799da3c1446682c258c463fffdf58
dfd2fa3e6c378b53d795c4a4dffb4199edd7862f23abaf0203b4b8911ba0569994
e101300a06082a8648ce3d0403020347003044022060cdb6061e9c22262d1aac1d
96d8c70829b2366531dda268832cb836bcd30dfa0220631b1459f09e6330055722
c8d89b7f48883b9089b88d60d1d9795902b30410df304502201471899bcc3987e6
2e8202c9b39c33c19033f7340352dba80fcab017db9230e402210082677d673d89
1933ade6f617e5dbde2e247e70423fd5ad7804a6d3d3961ef871
```

From the registration response message (together with challenge and application parameters), the signature base string and signature can be extracted and verified with the public key from the attestation certificate.

### 8.2 Authentication Example

Device private key:
```
ffa1e110dde5a2f8d93c4df71e2d4337b7bf5ddb60c75dc2b6b81433b54dd3c0
```

Corresponding public key:
```
04d368f1b665bade3c33a20f1e429c7750d5033660c019119d29aa4ba7abc04aa
7c80a46bbe11ca8cb5674d74f31f8a903f6bad105fb6ab74aefef4db8b0025e1d
```

Application id: `https://gstatic.com/securitykey/a/example.com`

Client data:
```json
{"typ":"navigator.id.getAssertion","challenge":"opsXqUifDriAAmWclinfbS0e-USY0CgyJHe_Otd7z8o","cid_pubkey":{"kty":"EC","crv":"P-256","x":"HzQwlfXX7Q4S5MtCCnZUNBw3RMzPO9tOyWjBqRl4tJ8","y":"XVguGFLIZx1fXg3wNqfdbn75hi4-_7-BxhMljw42Ht4"},"origin":"http://example.com"}
```

Client data hash (challenge parameter):
```
ccd6ee2e47baef244d49a222db496bad0ef5b6f93aa7cc4d30c4821b3b9dbc57
```

Application id hash (application parameter):
```
4b0be934baebb5d12d26011b69227fa5e86df94e7d94aa2949a89f2d493992ca
```

Assuming `counter = 1` and `user_presence = 1`, signature base string:
```
4b0be934baebb5d12d26011b69227fa5e86df94e7d94aa2949a89f2d493992ca
0100000001ccd6ee2e47baef244d49a222db496bad0ef5b6f93aa7cc4d30c4821b3b9dbc57
```

Signature:
```
304402204b5f0cd17534cedd8c34ee09570ef542a353df4436030ce43d406de870b84778
0220267bb998fac9b7266eb60e7cb0b5eabdfd5ba9614f53c7b22272ec10047a923f
```

Authentication Response Message:
```
0100000001304402204b5f0cd17534cedd8c34ee09570ef542a353df4436030ce43d406de8
70b847780220267bb998fac9b7266eb60e7cb0b5eabdfd5ba9614f53c7b22272ec10047a923f
```

The signature and signature base string can be reconstructed from the authentication response message and the challenge and application parameters, and verified with the above public key.

## 9. Implementation Considerations

Earlier revisions of the FIDO U2F specifications defined the `U2F_VERSION` command with the following byte layout:

```
CL   IN   P1   P2   L0   L1   L2   Le
00   03   00   00   00   00   00   00   00
```

This is not compatible with ISO 7816-4. Compatible encodings are defined in Section 6.1.

For maximum compatibility with U2F Authenticators that followed the earlier specification for the `U2F_VERSION` command, U2F Clients may choose to support this older encoding over the HID protocol — the only protocol that used this encoding.

## Appendix A. References

### A.1 Normative References

**[ECDSA-ANSI]**
Public Key Cryptography for the Financial Services Industry: The Elliptic Curve Digital Signature Algorithm (ECDSA), ANSI X9.62-2005. American National Standards Institute, November 2005. URL: http://webstore.ansi.org/RecordDetail.aspx?sku=ANSI+X9.62%3A2005

**[ECMA-262]**
ECMAScript Language Specification. URL: https://tc39.github.io/ecma262/

**[FIDOAppIDAndFacets]**
D. Balfanz, B. Hill, R. Lindemann, D. Baghdasaryan. FIDO AppID and Facets v1.0. FIDO Alliance Proposed Standard. URLs:
- HTML: https://fidoalliance.org/specs/fido-u2f-v1.2-ps-20170411/fido-appid-and-facets-v1.2-ps-20170411.html
- PDF: https://fidoalliance.org/specs/fido-u2f-v1.2-ps-20170411/fido-appid-and-facets-v1.2-ps-20170411.pdf

**[FIDOGlossary]**
R. Lindemann, D. Baghdasaryan, B. Hill, J. Hodges. FIDO Technical Glossary. FIDO Alliance Implementation Draft. URLs:
- HTML: https://fidoalliance.org/specs/fido-u2f-v1.2-ps-20170411/fido-glossary-v1.2-ps-20170411.html
- PDF: https://fidoalliance.org/specs/fido-u2f-v1.2-ps-20170411/fido-glossary-v1.2-ps-20170411.pdf

**[RFC2119]**
S. Bradner. Key words for use in RFCs to Indicate Requirement Levels. March 1997. Best Current Practice. URL: https://tools.ietf.org/html/rfc2119

**[RFC4648]**
S. Josefsson. The Base16, Base32, and Base64 Data Encodings. IETF, October 2006. URL: http://www.ietf.org/rfc/rfc4648.txt

**[U2FHeader]**
J. Ehrensvard. FIDO U2F HID Header Files v1.0. FIDO Alliance Review Draft. URL: https://github.com/fido-alliance/u2f-specs/blob/master/inc/u2f.h

**[WebIDL]**
Cameron McCormack; Boris Zbarsky; Tobie Langel. Web IDL. 15 December 2016. W3C Editor's Draft. URL: https://heycam.github.io/webidl/

### A.2 Informative References

**[U2FImplCons]**
D. Balfanz. FIDO U2F Implementation Considerations v1.0. FIDO Alliance Review Draft. URL: https://fidoalliance.org/specs/fido-u2f-v1.2-ps-20170411/fido-u2f-implementation-considerations-v1.2-ps-20170411.pdf

**[U2FOverview]**
S. Srinivas, D. Balfanz, E. Tiffany. FIDO U2F Overview v1.0. FIDO Alliance Review Draft. URL: https://fidoalliance.org/specs/fido-u2f-v1.2-ps-20170411/fido-u2f-overview-v1.2-ps-20170411.pdf
