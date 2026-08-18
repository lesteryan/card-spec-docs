---
title: "MIFARE DESFire with SAM AV3"
standard: AN12696
version: "1.3"
publisher: NXP Semiconductors
topic: Application note for MIFARE DESFire integration with SAM AV3 secure access module (S-mode)
---

## 1 Introduction

MIFARE SAMs (Secure Application Module) have been designed to provide the secure storage of cryptographic keys and cryptographic functions for the terminals to access the MIFARE products securely and to enable secure communication between terminals and host (backend).

### 1.1 Scope

This application note presents examples of using MIFARE SAM AV3 (referred to SAM in this document, if not otherwise mentioned) for MIFARE DESFire EV3 and previous versions. In this document, the SAM is used in S-mode (X interface is described in doc nr. 5219xx).

This application note is a supplement document for application development using MIFARE SAM AV3. Should there be any confusion please check MIFARE SAM AV3 data sheet [1].

> Note: This application note does not replace any of the relevant data sheets, application notes or design guides.

In this document, the term "MIFARE DESFire card" refers to a MIFARE DESFire IC-based contactless card. All examples are relevant for all MIFARE DESFire EV3, MIFARE DESFire EV2 and MIFARE DESFire EV1 products, if not explicitly stated otherwise.

### 1.2 Abbreviation

Refer to Application note "MIFARE SAM AV3 - Quick Start up Guide" [4].

### 1.3 Examples presented in this document

The following symbols have been used to mention the operations in the examples:

| Symbol | Meaning |
|---|---|
| `=` | Preparation of data by SAM, PICC or host |
| `>` | Data sent by the host to SAM or PICC (if not mentioned, SAM) |
| `<` | Data Response from SAM or PICC (if not mentioned, SAM) |

**C-APDU format:** CLA INS P1 P2 Lc Data(nc) Le

**R-APDU format:** Response data SW1 SW2

> Note: Numerical data are used solely as examples. Any data, values, cryptograms are expressed as hex string format if not otherwise mentioned, e.g., `0x563412` in hex string format represented as "123456". Byte[0] = `0x12`, Byte[1] = `0x34`, Byte[2] = `0x56`.

### 1.4 S interface

The host is managing the communication to SAM and MIFARE DESFire EV2.

## 2 Using MIFARE SAM AV3 for MIFARE DESFire

MIFARE SAM AV3 can be used to perform all the crypto and security features offered by MIFARE DESFire EV3, MIFARE DESFire EV2 and MIFARE DESFire EV1. If not otherwise stated, the examples are valid for all MIFARE DESFire versions.

### 2.1 Downloading the MIFARE DESFire keys to SAM from Host

Downloading of different keys is explained in [5]. The SAM key entry settings are different for different types of crypto used in MIFARE DESFire. The incorrect setting will result in authentication error.

**Table 1. SAM Key Entry setting for different MIFARE DESFire Keys**

| SAM Key entry setting | Native TDEA key | DESFire std. TDEA key | std. 3KTDEA key | DESFire std. AES key |
|---|---|---|---|---|
| b0: Allow dumping session key | Up to app '0'/'1' | Up to app '0'/'1' | Up to app '0'/'1' | Up to app '0'/'1' |
| b1: RFU (must be 0) | '0' | '0' | '0' | '0' |
| b2: Keep IV | '0' | '1' | '1' | '1' |
| b6b5b4b3: Key type | TDEA DESFire 4 ('000') | TDEA ISO 10116 (32-bit CRC, 8-byte MAC) ('011') | 3TDEA ('110') | AES 128 ('100') |
| b7: PL Key | '0' | '0' | '0' | '0' |
| b8: Host Auth Key for unlocking the LC | '0' | '0' | '0' | '0' |
| b9: Disable key entry | '0' | '0' | '0' | '0' |
| b10: Lock Key | '0' | '0' | '0' | '0' |
| b11: Disable SAM_ChangeKeyPICC | '0' card/'1' personalization/issuing terminal SAMs | '0' card/'1' in/out check SAMs | '0' card/'1' in/out check SAMs | '0' card/'1' in/out check SAMs |
| b15b14b13b12 | '0000' | '0000' | '0000' | '0000' |

**Extended setting "ExtSET":**

| Setting | Native TDEA | std. TDEA | 3KTDEA | AES 128 |
|---|---|---|---|---|
| b2b1b0: Key class | '001' PICC Key | '001' PICC Key | '001' PICC Key | '001' PICC Key |
| b3: Allow dumping secret key (not recommended) | '0' | '0' | '0' | '0' |
| b4: Restricted for diversification (strongly recommended) | '1' | '1' | '1' | '1' |
| b15...b5 | '00000000000' | '00000000000' | '00000000000' | '00000000000' |

### 2.2 Authenticating MIFARE DESFire using the SAM

The full authentication is managed by host microcontroller:

1. Host/uC sends the authentication command to MIFARE DESFire, MIFARE DESFire returns the challenge.
2. Host/uC sends the challenge to the SAM. SAM prepares the response of the MIFARE DESFire challenge and generates its own challenge.
3. Host/uC sends the response of SAM to MIFARE DESFire. MIFARE DESFire returns the response of the SAM challenge.
4. Host/uC sends the MIFARE DESFire response to the SAM for verification. SAM checks it and finally returns the status of the authentication.

#### 2.2.1 MIFARE DESFire Authentication, key type AES-128 (non-diversified key)

This example applies for all MIFARE DESFire types that support EV1 secure messaging (MIFARE DESFire EV1 and above).

Key entry number 1, attributes:
- Key Version A = `01`, Key Version B = `02`, Key Version C = `03`
- DF_AID = `AE0102`, DF_KeyNo = `03`
- SET = `2400`, Keep IV, Key type: AES 128
- Reference: SAM key entry number (using Key Version "01")

**Table 2. MIFARE DESFire EV2 AES Authentication (Non-Diversified key)**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Auth command to DESFire | `> AA03` | Authentication cmd AES and DESFire application key number |
| 2 | Challenge from DESFire | `< AF90F3859EA795A43F3A32144BAC2B9856` | AF = status byte + 16-byte Ek(RndB) |
| 3 | SAM_AuthenticatePICC (first part) | `> 800A000012010190F3859EA795A43F3A32144BAC2B985600` | P1=00 (no key diversification, key selection by key entry number). Data = SAM key entry number, version number, Ek(RndB) |
| 4 | Answer of SAM | `< 025CE60F614B27BEAFA60FDF733E65F7ED6F4A4A8B51B625D1C4ADC43BF0294D90AF` | Ek(RndA+RndB') + status byte `90AF` |
| 5 | SAM sent to DESFire | `> AF025CE60F614B27BEAFA60FDF733E65F7ED6F4A4A8B51B625D1C4ADC43BF0294D` | AF cmd + Ek(RndA+RndB') |
| 6 | Response of DESFire | `< 009B9080079A49F85FEF72C800264BA4DC` | Auth successful + Ek(RndA') |
| 7 | SAM_AuthenticatePICC (second part) | `> 800A0000109B9080079A49F85FEF72C800264BA4DC` | Ek(RndA') sent to SAM |
| 8 | Answer of SAM | `< 9000` | SAM confirms DESFire response is correct |

#### 2.2.2 MIFARE DESFire Authentication, key type AES-128 (diversified key)

Key entry number 3, same attributes as 2.2.1. Reference: DESFire key number (using Key Version "01"). SAM_SelectApplication must be called before step 1.

**Table 3. MIFARE DESFire EV1 AES Authentication (Diversified key)**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Auth command to DESFire | `> AA03` | Authentication cmd AES + DESFire key number |
| 2 | Challenge from DESFire | `< AFFEC675C728FCDED6C4822FFE00A3E6F6` | AF + 16-byte Ek(RndB) |
| 3 | SAM_AuthenticatePICC (first part) | `> 800A0300220301FEC675C728FCDED6C4822FFE00A3E6F68804084561801D808804084561801D8000` | P1=03 (key diversification, by DESFire key number). Data = DESFire key number, version, Ek(RndB), diversification input |
| 4 | Answer of SAM | `< 14CD4EC79AAC3AF1AEF0C2F4241E37C6723520FF28CDF17BBDC9798EF59FABDC90AF` | Ek(RndA+RndB') + `90AF` |
| 5 | SAM sent to DESFire | `> AF14CD4EC79AAC3AF1AEF0C2F4241E37C6723520FF28CDF17BBDC9798EF59FABDC` | AF + Ek(RndA+RndB') |
| 6 | Response of DESFire | `< 0036E87F56560FA0202F6D33EA94DA65C7` | Success + Ek(RndA') |
| 7 | SAM_AuthenticatePICC (second part) | `> 800A00001036E87F56560FA0202F6D33EA94DA65C7` | Ek(RndA') to SAM |
| 8 | Answer of SAM | `< 9000` | Correct |

#### 2.2.3 MIFARE DESFire Authentication, key type 3KTDES (non-diversified key)

Key entry number 2, attributes:
- Key Version A = `05`, Key Version B = `06`
- DF_AID = `3D0102`, DF_KeyNo = `04`
- SET = `1C00`, Keep IV, Key type: 3KTDES ISO 10116
- Reference: SAM key entry number (using Key Version "05")

**Table 4. MIFARE DESFire EV2 3KTDES Authentication (Non-Diversified key)**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Auth command to DESFire | `> 1A04` | Authentication cmd "standard 3DES" + key number |
| 2 | Challenge from DESFire | `< AFA0B9517BACC35E5B7A6AAEDA18116B5E` | AF + 16-byte Ek(RndB) |
| 3 | SAM_AuthenticatePICC (first part) | `> 800A0000120205A0B9517BACC35E5B7A6AAEDA18116B5E00` | P1=00, data = SAM key entry number, version, Ek(RndB) |
| 4 | Answer of SAM | `< 7B89FB9EFDE0EEA79B09FCA72F40D291640E08DBD56374023A7D1D626C8AF26190AF` | Ek(RndA+RndB') + `90AF` |
| 5 | SAM sent to DESFire | `> AF7B89FB9EFDE0EEA79B09FCA72F40D291640E08DBD56374023A7D1D626C8AF261` | AF + Ek(RndA+RndB') |
| 6 | Response of DESFire | `< 00C4580DB85C8F8F0CA7E981671AA0C12C` | Success + Ek(RndA') |
| 7 | SAM_AuthenticatePICC (second part) | `> 800A000010C4580DB85C8F8F0CA7E981671AA0C12C` | Ek(RndA') to SAM |
| 8 | Answer of SAM | `< 9000` | Correct |

#### 2.2.4 MIFARE DESFire Authentication - AuthenticateFirst

This command is exclusive to MIFARE DESFire EV2 and MIFARE DESFire EV3.

Key Entry "06", KeyVersion "01", attributes:
- DF_AID = `AE0102`, DF_KeyNo = `03`
- SET = `2400`, Key type: AES 128

**Table 5. MIFARE DESFire EV2 AES Authentication (Non-Diversified key) - AuthenticateFirst**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Auth command to DESFire | `> 710000` | AuthenticateFirst command |
| 2 | Challenge from DESFire | `< AF3C12D5A104C5E63102D39D60C5D1DBD3` | AF + 16-byte PDChal |
| 3 | SAM_AuthenticatePICC (first part) | `> 800A8000130601003C12D5A104C5E63102D39D60C5D1DBD300` | P1=80 (EVx auth, AuthenticateFirst, no diversification, by key entry number). Data = key entry, version, challenge |
| 4 | Answer of SAM | `< 43AAF5D75D40352FFD9194DE07026728C36839CC3CA4DF4EEA66DD4DBD10836390AF` | PCDChalResp + `90AF` |
| 5 | SAM sent to DESFire | `> AF43AAF5D75D40352FFD9194DE07026728C36839CC3CA4DF4EEA66DD4DBD1083639` | AF + PCDChalResp |
| 6 | Response of DESFire | `< 0029B033E337CD4FD21FC3E0B677D3D06FE62B689B540BC9767A2CFA7C00F09` | Success + PDResp |
| 7 | SAM_AuthenticatePICC (second part) | `> 800A00002029B033E337CD4FD21FC3E0B677D3D06FE62B689B540BC9767A2CFA7C00F0977000` | PDResp sent to SAM |
| 8 | Answer of SAM | `< 0000000000000000000000009000` | PICC Capabilities + `9000` |

For AuthenticateNonFirst, only Bit 6 from P1 of step 3 must be set to 1, resulting in `0xC0` for P1.

### 2.3 Encrypted Write to data file using SAM

All command flow is managed by host microcontroller:

1. Encipher the data to be written using SAM.
2. Send the encrypted data to DESFire.
3. Verify CMAC returned by DESFire using SAM. (For DESFire Native 3DES mode, this step is not required.)

#### 2.3.1 Encrypted Write to Data file using SAM, 3KTDES mode

DESFire application authenticated using 3KTDES mode.
- File Id = `01`, Offset = `000000`, No of bytes = `0B0000` (11 bytes)
- Data = `0102030405060708091011`
- File communication type = Encrypted

**Table 6. Write data file encrypted using SAM, 3KTDES mode**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Send data to SAM for encryption | `> 80ED0008133D010000000B0000010203040506070809101100` | P2=08: encryption starts from 8th byte of data field. Header = `3D010000000B0000` |
| 2 | Encrypted data | `< DBC715E2948F68C4BDAC454B8CE1C4149000` | SAM encrypts with session key (inserts CRC32 + padding before encryption) |
| 3 | Send write command to DESFire | `> 3D010000000B0000DBC715E2948F68C4BDAC454B8CE1C414` | Header + encrypted data |
| 4 | DESFire answer | `< 00511652BFFAB9680A` | Status byte `00` + CMAC |
| 5 | Verify CMAC using SAM | `> 805C00000900511652BFFAB9680A` | P2=00, whole CMAC will be verified |
| 6 | SAM confirms | `< 9000` | CMAC correct |

Notes:
- For AES mode: the write steps are similar.
- For DESFire Native TDES mode: In step 1 the header is not required (C-APDU `>80ED00000B010203040506070809101100`), steps 5 and 6 are not required.

### 2.4 Encrypted Read from data file using SAM

All command flow is managed by host microcontroller:

1. Send the Read data command header to SAM to update the IV. (For DESFire Native 3DES mode, this step is not required.)
2. Send Read data command to DESFire, DESFire replies the encrypted data.
3. Decrypt data using SAM.

#### 2.4.1 Encrypted Read from Data file using SAM, 3KTDES mode

DESFire application authenticated using 3KTDES mode.
- File Id = `01`, Offset = `000000`, No of bytes = `0B0000` (11 bytes)
- File communication type = Encrypted

**Table 7. Read data file encrypted using SAM, 3KTDES mode**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Send data to SAM for generating CMAC | `> 807C000008BD010000000B000000` | CMAC generated to update SAM IV. Read command header is data field |
| 2 | Generated CMAC from SAM | `< 176B5374BE4DF4699000` | CMAC is not sent to DESFire with read command |
| 3 | Send read command to DESFire | `> BD010000000B0000` | Read from file 1, offset `000000`, `0B0000` bytes |
| 4 | DESFire answer | `< 006D898674E4655D031CB76D0C0FAF6F50` | 1-byte status + 16-byte encrypted data (11 bytes user data + 4-byte CRC32 + padding) |
| 5 | Encrypted data sent to SAM for deciphering | `> 80DD0000140B00006D898674E4655D031CB76D0C0FAF6F500000` | Status byte appended at end of encrypted data in data field |
| 6 | SAM replies user data | `< 01020304050607080910119000` | 11-byte user data + status word |

Notes:
- In AES mode: the read data command is similar.
- In DESFire native 3DES mode: steps 1/2, and adding status byte in step 5 are not required.

### 2.5 Write data (C)MAC communication

#### 2.5.1 CMACed Write to Data file using SAM, AES mode

DESFire application authenticated using AES mode.
- File Id = `14`, Offset = `0A0000`, No of bytes = `0E0000` (14 bytes)
- Data = `112233445566778899AABBCCDDEE`
- File communication type = (C)MAC

**Table 8. Write data file CMACed AES mode**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Calculate CMAC from SAM | `> 807C0000163D140A00000E0000112233445566778899AABBCCDDEE00` | Data field contains header and data to be written |
| 2 | CMAC returned by SAM | `< 9C47E352194D48689000` | CMAC + status word |
| 3 | Write command sent to DESFire with CMAC | `> 3D140A00000E0000112233445566778899AABBCCDDEE9C47E352194D4868` | Header + data + CMAC |
| 4 | Answer of DESFire | `< 003F16CACD362B14D9` | 1-byte status `00` + CMAC |
| 5 | Status and CMAC sent to SAM for verification | `> 805C000009003F16CACD362B14D9` | Verify response CMAC |
| 6 | SAM confirms | `< 9000` | CMAC from DESFire is ok |

### 2.6 Read data (C)MAC communication

#### 2.6.1 MACed Read from Data file using SAM, AES mode

DESFire application authenticated using AES mode.
- File Id = `14`, Offset = `0A0000`, No of bytes = `0E0000` (14 bytes)
- File communication type = (C)MAC

**Table 9. Read data file CMAC communication AES mode**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Read command sent to SAM for CMAC generation | `> 807C000008BD140A00000E000000` | CMAC generated to update IV, won't be sent to DESFire |
| 2 | CMAC from SAM | `< CCC44BC88134433D9000` | 8-byte CMAC + status |
| 3 | Read command sent to DESFire | `> BD140A00000E0000` | No CMAC, only read command with parameters |
| 4 | Data + CMAC from DESFire | `< 00112233445566778899AABBCCDDEE75CC1B0B072B5A4E` | First byte = status, last 8 bytes = CMAC |
| 5 | Data sent to SAM for CMAC verification | `> 805C000017112233445566778899AABBCCDDEE0075CC1B0B072B5A4E` | Status appended after data and before CMAC |
| 6 | SAM response | `< 9000` | SAM confirms the CMAC |

### 2.7 Changing MIFARE DESFire Key using MIFARE SAM AV3

MIFARE SAM AV3 supports changing all keys in the MIFARE DESFire: card master key (key number 0 at card level) and application keys (key number 0 up to 13 in applications). Before changing the key, MIFARE DESFire card or application must be authenticated using the correct key using SAM.

#### 2.7.1 Changing DESFire Card Master Key TDES native to AES

MIFARE DESFire EV2 card crypto type and key are changed to AES mode from DESFire native mode. The old key is DESFire native key SET = "0000", ExtSET = "01".

**Table 10. SAM_ChangeKeyPICC for changing card master key**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| - | - | - | Authentication using SAM with a key entry of DESFire native type and PICC class |
| 1 | SAM_ChangeKeyPICC C-APDU | `> 80C4011004020003` | Current PICC master key = SAM key entry 02 v00. New PICC = SAM key entry 02 v00. b0 of P1 set (case 2), b4 of P2 set (card master key) |
| 2 | SAM_ChangeKeyPICC R-APDU | `< DDFBBC0092D4BB420931F67829D23866E5DE3D982CD0DFC09000` | Cryptogram for DESFire |
| 3 | Change key command to DESFire | `> C480DDFBBC0092D4BB420931F67829D23866E5DE3D982CD0DFC0` | Key number = `80` (new card crypto = AES) |
| 4 | DESFire response | `< 00` | Key changed successfully |

#### 2.7.2 Changing DESFire Card Master Key AES to AES

MIFARE DESFire EV2 card master key changed, crypto remains AES. Current key: AES 128, SET = "2400", ExtSET = "01".

**Table 11. SAM_ChangeKeyPICC for changing card master key**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| - | - | - | Authentication using SAM with a key entry of AES type and PICC class |
| 1 | SAM_ChangeKeyPICC C-APDU | `> 80C4011004030003` | Current PICC = key entry 03 v00, New PICC = key entry 03 v01. b0 of P1, b4 of P2 set |
| 2 | SAM_ChangeKeyPICC R-APDU | `< 8C3DDB802614AA15E93998FD00303B05C8B1D86AC99CE506DCDB36D10C1D82659000` | Cryptogram for DESFire |
| 3 | Change key command to DESFire | `> C4808C3DDB802614AA15E93998FD00303B05C8B1D86AC99CE506DCDB36D10C1D8265` | Key number = `80` (card crypto is AES) |
| 4 | DESFire response | `< 00` | Key changed successfully |

#### 2.7.3 Changing MIFARE DESFire Application Keys

Current key: AES 128, SET = "2400", ExtSET = "01". Application authenticated with change-key key using SAM.

**Table 12. Change application key number 1 using SAM**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | ChangeKeyPICC C-APDU | `> 80C422000B03000301041D7461801D8000` | P1=22 (App key case 1). New key diversified (CMAC-based). DivInp = `041D7461801D80` (7-byte UID). P2=01 (key number 01) |
| 2 | ChangeKeyPICC R-APDU | `< FFBE73AAE8E2DBE7A246395F46DCFAA4E504A0FCC288FA7DAE2A3E5E71A905359000` | Cryptogram for changing key |
| 3 | Send change key command to DESFire | `> C401FFBE73AAE8E2DBE7A246395F46DCFAA4E504A0FCC288FA7DAE2A3E5E71A90535` | DESFire change key command for key number 01 |
| 4 | Response of DESFire | `< 00DA03ABEA752659CE` | Status "00" + CMAC |
| 5 | Verify CMAC using SAM | `> 805C00000900DA03ABEA752659CE` | Status and CMAC sent to SAM |
| 6 | SAM response | `< 9000` | CMAC is correct |

#### 2.7.4 Changing MIFARE DESFire Application Master Key

Current key: AES 128, SET = "2400", ExtSET = "01". Application authenticated with application master key (key nr. 0) using SAM.

**Table 13. Change application master key using SAM**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | ChangeKeyPICC C-APDU | `> 80C423000B03000301041D7461801D8000` | P1=23 (case 2). New key diversified (CMAC-based). DivInp = `041D7461801D80` (7-byte UID). P2=00 (key 00) |
| 2 | ChangeKeyPICC R-APDU | `< B28DB23B8259B1A65CF2BD0B940C8FBE4D91BD4A02187F52D132F0E95D3D12159000` | Cryptogram |
| 3 | Send change key command to DESFire | `> C400B28DB23B8259B1A65CF2BD0B940C8FBE4D91BD4A02187F52D132F0E95D3D1215` | Change key number 00 |
| 4 | Response of DESFire | `< 00` | Status "00" + CMAC |

### 2.8 Full Transaction example using EV2 Secure Messaging

Example of a full transaction using EV2 Secure Messaging, demonstrating SAM_Apply_SM / SAM_Remove_SM commands:

1. AuthenticateFirst (CardKey `0x01`)
2. ReadData (CommMode.Full)
3. GetValue (CommMode.Plain)
4. AuthenticateFirst (CardKey `0x02`)
5. WriteRecord (CommMode.Full)
6. Debit (CommMode.Full)
7. CommitTransaction

The example assumes an application containing a StdDataFile, a RecordFile and a ValueFile. Key number `0x01` for read access, key number `0x02` for writing. CardKey number `0x00` (Application Master Key) is not used.

KeyEntry used in SAM AV3 is number `0x02`, configured as a PICC Key. Plain key values:
- `AA000000000000000000000000000000`, version `0x00`
- `AA333333333333333333333333333333`, version `0x01`
- `AA666666666666666666666666666666`, version `0x02`

The key versions represent the corresponding MIFARE DESFire card key number.

#### 2.8.1 AuthenticateFirst with CardKey 0x01

CardKey Number `0x01` corresponds to SAM AV3 KeyEntry `0x02` Version `0x01`.

**Table 14.**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | AuthenticateFirst to PICC | `> 710100` | AuthenticateFirst with KeyNumber `0x01` |
| 2 | Receive challenge from DESFire | `< AFD05950B359032E23D36E53418ECF5D26` | StatusByte (AF) + 16 bytes challenge |
| 3 | Send SAM_AuthenticatePICC | `> 800A800013020100D05950B359032E23D36E53418ECF5D2600` | P1=0x80 (EVx auth, no diversification), data = key number, version, AuthMode(EV2), 16 byte challenge |
| 4 | Receive data from SAM | `< 6EFC56347B9EABBAA565EEE45E30B19B36849336C40104F926AC8BBCE0F35CD490AF` | Data to provide to DESFire + `90AF` |
| 5 | Send data from SAM to PICC | `> AF6EFC56347B9EABBAA565EEE45E30B19B36849336C40104F926AC8BBCE0F35CD4` | Data field from SAM to DESFire |
| 6 | Receive PICC response | `< 0026AA64F56B37D8C925185F3D4CA34785DBF1D6ABE6AE60560B713CE59146A8C1` | Status `00` = success, 32 bytes PICC response |
| 7 | Provide PICC response to SAM | `> 800A00002026AA64F56B37D8C925185F3D4CA34785DBF1D6ABE6AE60560B713CE59146A8C100` | Forward to SAM (P1=P2=0x00) |
| 8 | Receive Capabilities | `< 0000000000000000000000009000` | Decrypted capabilities + `9000` |

Now, new session keys are created and the counters are reset.

#### 2.8.2 Read data file

After successful authentication, the standard data file can be read in CommMode.Full (fully enciphered + CMAC) using SAM_Apply_SM and SAM_Remove_SM commands.

- DataFile: `0x00`, Offset: `0x000000`, Length: `0x0F0000` (15 bytes)

**Table 15.**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | SAM_Apply_SM | `> 80AE001008BD000000000F000000` | Creates CMAC for read command. P2=0x10 (CommMode.MAC, no data to encrypt) |
| 2 | CMAC of command | `< C0B3B4A1C4F426D99000` | SAM replies with CMAC |
| 3 | Send ReadData + CMAC to PICC | `> BD000000000F0000C0B3B4A1C4F426D9` | Command + CMAC to DESFire |
| 4 | Encrypted Data + CMAC | `< 0037F632279295788522D9A13720073AF6831EB752ACC51BD0` | Status (00) + 16 byte encrypted data + 8 byte CMAC |
| 5 | Send cryptogram to SAM | `> 80AD0030190037F632279295788522D9A13720073AF6831EB752ACC51BD000` | P2 = CommMode.Full (0x30) |
| 6 | Decrypted data | `< 44454D4F496E7374616C6C6174696F9000` | "DEMOInstallatio" + `9000` |

#### 2.8.3 GetValue

"Free Get Value" allowed, command sent in CommMode.Plain. ValueFile number `0x01`.

**Table 16.**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | SAM_Apply_SM | `> 80AE0000010100` | Maintains internal counters (R_Ctr, W_Ctr) in sync. P2=0x00 (CommMode.Plain) |
| 2 | Status word | `< 9000` | No data returned (command sent in plain) |
| 3 | Command sent to DESFire | `> 6C01` | GetValue command |
| 4 | Response in plain | `< 0009000000` | Value = `0x09000000` (4 byte LSB first) |

#### 2.8.4 AuthenticateFirst with CardKey 0x02

CardKey Number `0x02` corresponds to SAM AV3 KeyEntry `0x02` Version `0x02`.

**Table 17.**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | AuthenticateFirst to PICC | `> 710200` | AuthenticateFirst with KeyNumber `0x02` |
| 2 | Receive challenge from DESFire | `< AF171CDB5D9309280691B01E48243A6AC2` | AF + 16 bytes challenge |
| 3 | Send SAM_AuthenticatePICC | `> 800A800013020200171CDB5D9309280691B01E48243A6AC200` | P1=0x80, data = key number, version, challenge |
| 4 | Receive data from SAM | `< AE63C37DEEB1A7DAF206EBD1597D10E4C2C0F3BA40892839C3E535DD88BA07E490AF` | Data for DESFire + `90AF` |
| 5 | Send data to PICC | `> AFAE63C37DEEB1A7DAF206EBD1597D10E4C2C0F3BA40892839C3E535DD88BA07E4` | Data field to DESFire |
| 6 | Receive PICC response | `< 008CCAC2A7D5339AE25EF8907EBFDF58422FF0B5B898328C7ED2F0BE1C309909FD` | Status `00` + 32 bytes |
| 7 | Provide response to SAM | `> 800A0000208CCAC2A7D5339AE25EF8907EBFDF58422FF0B5B898328C7ED2F0BE1C309909FD00` | P1=P2=0x00 |
| 8 | Receive Capabilities | `< 0000000000000000000000009000` | Capabilities + `9000` |

#### 2.8.5 WriteRecord

New record added to RecordFile.
- FileNumber: `0x02`, Record size: 32 bytes, CommMode.Full
- RecordData: `00112233445566778899AABBCCDDEEFF00112233445566778899AABBCCDDEEFF`

**Table 18.**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | SAM_Apply_SM | `> 80AE003029083B0200000020000000112233445566778899AABBCCDDEEFF00112233445566778899AABBCCDDEEFF00` | P2=0x30 (CommMode.Full). Offset byte (0x08) = DESFire command header length |
| 2 | Frame to send to PICC | `< 2F2F06EA824B39CA2B1A38FD284EE8996AF35FC9714AD09CD1AB21D5D72C2DA3EFF1D0EFB2ECC94F60F2CF5ADE35E55D3ED2733DBA9CC5E99000` | Encrypted command data + CMAC |
| 3 | Sent to DESFire (with chaining) | `> 3B020000002000002F2F06EA824B39CA2B1A38FD284EE8996AF35FC9714AD09CD1AB21D5D72C2DA3EFF1D0EFB2ECC94F60F2CF5ADE35E55D3ED2733D` | Frame exceeds DESFire receive buffer, chaining needed |
| 4 | Status Byte: Chaining | `< AF` | DESFire ready for next frame |
| 5 | Second part | `> AFBA9CC5E9` | Second part of command frame |
| 6 | Status byte + CMAC | `< 009BA3CB8F59EADE44` | Status `00` + CMAC |
| 7 | SAM_Remove_SM | `> 80AD001009009BA3CB8F59EADE4400` | P2=0x01 (CommMode.MAC), data = status + 8 byte CMAC |
| 8 | Status word | `< 9000` | Success |

#### 2.8.6 Debit

Debit command reduces value in value file. CommMode.Full, Value: `0x01000000` (4 byte LSB first).

**Table 19.**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | SAM_Apply_SM | `> 80AE00300702DC010100000000` | P2=0x30 (CommMode.Full). Payload: header length (0x02) + command header (`DC01`) + value |
| 2 | Frame to send to PICC | `< C68F8F5E8D13CDF808353DC20C8353830D47153855B7B7439000` | Encrypted frame |
| 3 | Sent to DESFire | `> DC01C68F8F5E8D13CDF808353DC20C8353830D47153855B7B743` | Command header + encrypted frame |
| 4 | Status byte + CMAC | `< 0013260828D0EF08E3` | Status + CMAC |
| 5 | SAM_Remove_SM | `> 80AD0010090013260828D0EF08E300` | P2=0x01 (CommMode.MAC), data = status + CMAC |
| 6 | Status word | `< 9000` | Success |

#### 2.8.7 CommitTransaction

Commits changes to the MIFARE DESFire PICC. Command sent in CommMode.MAC.

**Table 20.**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | SAM_Apply_SM | `> 80AE001001C700` | P2=0x01 (CommMode.MAC). Data = CommitTransaction cmd `C7` |
| 2 | CMAC for CommitTransaction | `< 066E6991B44751BA9000` | 8 byte CMAC + status |
| 3 | CommitTransaction + CMAC to PICC | `> C7066E6991B44751BA` | Command code + CMAC |
| 4 | Status byte + CMAC | `< 00A67A477A0EF1D152` | Response: Status + CMAC |
| 5 | SAM_Remove_SM | `> 80AD001009 00A67A477A0EF1D15200` | P2=0x01, data = status + CMAC |
| 6 | Status word | `< 9000` | Success |

### 2.9 Delegated Application Management

This section shows examples of creating delegated applications and changing DAM Keys on a DESFire EV2 Card. This feature is exclusive for MIFARE DESFire EV2 and MIFARE DESFire EV3.

#### 2.9.1 Card issuer

The delegated application feature allows card issuers to sell/rent space on their cards to 3rd parties. The card issuer needs to personalize the card in a way that allows a card user to install applications from 3rd parties (application providers) on the card. Some information needs to be secretly shared between the card issuer and the application provider.

#### 2.9.2 Card issuer - example

**Table 21. Key structure of the Master-SAM**

| Key No | Intended use | Key V 0x00 | Key V 0x01 | Comment |
|---|---|---|---|---|
| 0x01 | PICC Keys | `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFF` | `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA` | V0x00: PICC MasterKey, V0x01: DAMAuthKey |
| 0x02 | DAM Keys, Key Class PICC | `11111111111111111111111111111111` | `22222222222222222222222222222222` | V0x00: DAMMACKey, V0x01: DAMEncKey |
| 0x03 | DAM Default Key, AES192 | `000000000000000000000000000000000000000000000000` | - | Used to initialize application key(s). Export secret must be allowed |
| 0x04 | DAM Keys, Key Class OfflineCrypto | same as KeyNo 0x02 V 0x00 | same as KeyNo 0x02 V 0x01 | Same key values but different Key Class for OfflineCrypto (generating DAMMAC) |

First, the DAM Keys on the card need to be activated via ChangeKey Command, targeting DAMAuthKey(`0x10`), DAMMACKey(`0x11`) and DAMEncKey(`0x12`). Card must be authenticated with PICC Master Key (KeyNo 0x00, KeyV 0x00).

> Note: The ChangeKeyEV2 command needs to be used for backwards compatibility (card key number `0x1y` cannot be specified otherwise).

**Table 22. Change DAM Keys**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | ChangeKey Command to SAM | `> 80C4002006001001020101` | Change Key EV2, KeySett 0x00, card key 0x10, old key 0x01 v0x02 (all zeros AES128), new key 0x01 v0x01 (DAMAuthKey) |
| 2 | Response from SAM | `< 1789A708DAD267494A6A5A2C09DE9A4258C9DCB5A766BDE2DD432689F82981F31156CE173A7819589000` | Cryptogram + SW1SW2 |
| 3 | Send to DESFire EV2 | `> C600101789A708DAD267494A6A5A2C09DE9A4258C9DCB5A766BDE2DD432689F82981F31156CE173A7819` | ChangeKeyEV2 targeting KeySett 0x00, KeyNo 0x10 |
| 4 | Response from DESFire | `< 00A1EDB5BFD9E40AAE` | `00` + MAC |
| 5 | SAM_Remove_SM | `> 80AD00100900A1EDB5BFD9E40AAE00` | Removes secure messaging |
| 6 | Response | `< 9000` | Success |

Repeat for card keys `0x11` (SAM Key 0x02 v0x00) and `0x12` (SAM Key 0x02 v0x01).

**Table 23. Create the Encrypted DAM DefaultKey and DAMMAC**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| 1 | Export DAMDefault Key | `> 80D6000002030000` | Dump secret key entry 0x03 version 0x01 |
| 2 | Value of the Key | `< 0000000000000000000000000000000000000000000000009000` | Key value + SW1SW2 |
| 3 | DAMDefaultKey Version | `= 00` | - |
| 4 | Get 7 random bytes | `> 8084000007` | For padding |
| 5 | Response | `< F5E876FEE275609000` | 7 byte random + SW1SW2 |
| 6 | Input for Encryption | `= F5E876FEE27560000000000000000000000000000000000000000000000000000000000000` | random \|\| KeyValue \|\| KeyVersion |
| 7 | Activate OfflineKey | `> 80010000020401` | Activate KeyNo 0x04 v0x01 for offline usage |
| 8 | Response | `< 9000` | Success |
| 9 | EncipherOffline | `> 800E000020F5E876FEE2756000000000000000000000000000000000000000000000000000000000000` | Encipher value from step 6 using SAM_EncipherOffline |
| 10 | Encrypted DAMDefaultKey | `< 9232C82A913FA1CFCDC7ED5EC63AB45CE991C06A1F485156DB8C3CDCB689BD279000` | EncK + SW1SW2 |
| 11 | Input for DAMMAC | `= C91234560000004000EF819232C82A913FA1CFCDC7ED5EC63AB45CE991C06A1F485156DB8C3CDCB689BD27` | MAC_DAM(K_PICCDAMMAC, Cmd\|\|AID\|\|DAMSlotNo\|\|DAMSlotVersion\|\|QuotaLimit\|\|KeySett1\|\|KeySett2\|\|EncK) |
| 12 | Activate OfflineKey | `> 80010000020401` | Activate KeyNo 0x04 v0x00 for offline usage |
| 13 | Response | `< 9000` | Success |
| 14 | Generate DAMMAC | `> 807C00102BC91234560000004000EF819232C82A913FA1CFCDC7ED5EC63AB45CE991C06A1F485156DB8C3CDCB689BD2700` | Generate DAMMAC with input from step 11 |
| 15 | Returned MAC | `< FD5D929451161283E5B95C012261412B9000` | MAC + SW1SW2 |
| 16 | DAMMAC (truncated) | `= 5D941683B901612B` | Every second byte taken for final 8-byte MAC |

The card issuer can now transfer the DAMAuthKey, the EncK and the DAMMAC to the application provider.

#### 2.9.3 Create a Delegated Application

The application provider receives all needed data stored in a SAM AV3 ("Slave-SAM").

**Table 24. Key structure of the Slave-SAM**

| KeyNo | Intended use | Key V 0x00 | Comment |
|---|---|---|---|
| 0x11 | PICC Key (DAMAuthKey) | `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA` | A KUC can limit number of usages/installations. Key value not known to application provider |
| 0x12 | Data, KeyType AES256 (EncK storage) | `9232C82A913FA1CFCDC7ED5EC63AB45CE991C06A1F485156DB8C3CDCB689BD27` | Not a real key, just data storage. Export secret must be allowed |
| 0x13 | Data, KeyType AES256 (DAMMAC storage) | `5D941683B901612B000000000000000000000000000000000000000000000000` | Not a real key, just data storage. Export secret must be allowed |

> Note: For more security, Keys 0x12 and 0x13 should be only accessible if a host authentication with a secret key shared between card issuer and application provider is active.

**Table 25. Create delegated application**

| Step | Indication | Data/Message | Comment |
|---|---|---|---|
| - | - | - | Application provider authenticates with DAMAuthKey using SAM AV3. Data from Key 0x12 and 0x13 already dumped. |
| 1 | Send to DESFire EV2 | `> C91234560000004000EF81` | Create Delegated Application `0x123456` with parameters agreed with card issuer |
| 2 | Answer from DESFire EV2 | `< AF` | Expect more data |
| 3 | Send EncK + DAMMAC | `> AF9232C82A913FA1CFCDC7ED5EC63AB45CE991C06A1F485156DB8C3CDCB689BD275D941683B901612B306F1E706202ADB8` | AF \|\| EncK \|\| DAMMAC, dumped from SAM AV3 |
| 4 | Response from DESFire EV2 | `< 00482CD78C55219DE2` | Response `0x00` + MAC |
| 5 | Remove SM using SAM AV3 | `> 80AD00100900482CD78C55219DE200` | Verifies MAC using current active authentication |
| 6 | Success | `< 9000` | Delegated Application created |

### 2.10 MIFARE DESFire Light and SAM AV3

MIFARE DESFire Light is a subset of the MIFARE DESFire family. For MIFARE SAM AV3 in S-mode, all examples shown in this document also apply for MIFARE DESFire Light. The only difference is that commands sent to MIFARE DESFire Light need to be transferred in the ISO7816-4 APDU format (see datasheet). This is not influenced by the MIFARE SAM AV3.

For X-mode, especially for DESFire_AuthenticatePICC and DESFire_ChangeKeyPICC, bit 6 of P2 needs to be set in order to use ISO7816-4 APDU format. Other than that, everything works according to a DESFire EV2.

## 3 References

1. Data sheet - MIFARE SAM AV3, document number 3235xx
2. System guidance manual - MF4SAM3 (MIFARE SAM AV3), document number 5385xx
3. Data sheet - MIFARE DESFire EV3, document number 4489xx
4. Data sheet - MIFARE DESFire EV2, document number 2260xx
5. Data sheet - MIFARE DESFire Light, document number 4307xx
6. Application note - AN12695 - MIFARE SAM AV3 Quick Start up Guide, document number 5210xx
7. Application note - AN5212 - MIFARE SAM AV3 Key Management and Personalization, document number 5212xx
8. Application note - Symmetric Key Diversifications, document number 1653xx
9. Application note - MIFARE SAM AV3 for MIFARE Classic EV1, document number 1828xx
10. Application note - AN12704 - MIFARE SAM AV3 Host communication, document number 5213xx
11. Application note - MIFARE DESFire EV3 Feature and hints, document number 5881xx
12. Application note - MIFARE DESFire EV2 Feature and hints, document number 3630xx
