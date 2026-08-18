# Smartcard Knowledge Base Index

223 documents covering EMV, GlobalPlatform, PBOC, ISO 7816/14443, Java Card, national crypto (SM2/SM3/SM4/ZUC), NFC, FIDO, MIFARE, OpenPGP, Visa, Mastercard, ETSI UICC.

All files have YAML frontmatter with `title`, `standard` (or `source`), `publisher`, `topic`.

## crypto/ (22 files)

National crypto standards — SM2/SM3/SM4/ZUC algorithms, GM/T key management and certificate specs.

| File | Description |
|------|-------------|
| SM2_Part1_General.md | GM/T 0003.1 — SM2 elliptic curve general |
| SM2_Part2_Digital_Signature.md | GM/T 0003.2 — SM2 digital signature |
| SM2_Part3_Key_Exchange.md | GM/T 0003.3 — SM2 key exchange |
| SM2_Part4_PublicKey_Encryption.md | GM/T 0003.4 — SM2 public key encryption |
| SM2_Part5_Parameters.md | GM/T 0003.5 — SM2 recommended parameters |
| SM3_Hash.md | GM/T 0004 — SM3 hash algorithm |
| SM4_Block_Cipher.md | GM/T 0002 — SM4 block cipher |
| ZUC_Part1_Algorithm.md | ZUC stream cipher algorithm |
| ZUC_Part2_Confidentiality.md | ZUC confidentiality algorithm (128-EEA3) |
| ZUC_Part3_Integrity.md | ZUC integrity algorithm (128-EIA3) |
| ZUC256_Draft_EN.md | ZUC-256 draft specification |
| GMT_0009-2012_SM2密码算法使用规范.md | SM2 usage specification |
| GMT_0010-2012_SM2密码算法加密签名消息语法规范.md | SM2 encrypted/signed message syntax |
| GMT_0014-2012_数字证书认证系统密码协议规范.md | CA system crypto protocol (2012) |
| GMT_0014-2023_数字证书认证系统密码协议规范.md | CA system crypto protocol (2023) |
| GMT_0015-2012_基于SM2密码算法的数字证书格式规范.md | SM2 digital certificate format (2012) |
| GMT_0015-2023_数字证书格式.md | Digital certificate format (2023) |
| GMT_0016-2012_智能密码钥匙密码应用接口规范.md | Smart crypto key API (2012) |
| GMT_0016-2023_智能密码钥匙密码应用接口规范.md | Smart crypto key API (2023) |
| GMT_0017-2012_智能密码钥匙密码应用接口数据格式规范.md | Smart crypto key data format (2012) |
| GMT_0017-2023_智能密码钥匙密码应用接口数据格式规范.md | Smart crypto key data format (2023) |
| GMT_0045-2016_金融数据密码机技术规范.md | Financial HSM technical spec |

## emv/ (37 files)

EMVCo specifications — contact/contactless, 3D Secure, tokenisation, QR, security analysis.

| File | Description |
|------|-------------|
| EMV_v4.1_Book1_ICC_Terminal_Interface.md | EMV 4.1 Book 1 — ICC to Terminal Interface |
| EMV_v4.1_Book3_Application_Spec.md | EMV 4.1 Book 3 — Application Specification |
| EMV_v4.1_Book4_Cardholder_Attendant.md | EMV 4.1 Book 4 — Cardholder/Attendant |
| EMV_v4.2_Book4_Other_Interfaces.md | EMV 4.2 Book 4 — Other Interfaces |
| EMV_v4.3_Book_1_ICC_to_Terminal_Interface.md | EMV 4.3 Book 1 — ICC to Terminal Interface |
| EMV_v4.3_Book2_Security.md | EMV 4.3 Book 2 — Security and Key Mgmt |
| EMV_v4.3_Book_3_Application_Specification.md | EMV 4.3 Book 3 — Application Specification |
| EMV_v4.3_Book4_Other_Interfaces.md | EMV 4.3 Book 4 — Other Interfaces |
| EMV_v4.4_Book3_Application_Spec.md | EMV 4.4 Book 3 — Application Specification |
| EMV_v4.4_Book4_Other_Interfaces.md | EMV 4.4 Book 4 — Other Interfaces |
| EMV96_ICC_Spec_Payment_Systems.md | EMV '96 ICC Specification |
| EMV_Contactless_Book_A.md | Contactless Book A — Architecture |
| EMV_Contactless_BookB_Entry_Point_v2.1.md | Contactless Book B — Entry Point |
| EMV_Contactless_Book_C-2.md | Contactless Book C-2 — Kernel 2 (MasterCard) |
| EMV_Contactless_Book_D.md | Contactless Book D — Communication Protocol |
| contactless/EMV_Contactless_Book_C-1_Kernel1_v2.1.md | Kernel 1 v2.1 |
| contactless/EMV_Contactless_Book_C-3_Kernel3_v2.1.md | Kernel 3 v2.1 (Visa) |
| contactless/EMV-Contactless-Book-C1-Kernel1-v2.1.md | Kernel 1 v2.1 (alt) |
| EMV_Card_Personalization_Spec.md | Card Personalization Specification |
| EMV_Chip_Technology_Guide_v2.0.md | EMV Chip Technology Guide |
| EMV_Overview.md | EMV technology overview |
| EMV_in_a_Nutshell.md | EMV introduction/primer |
| EMV_QR_Consumer_Spec_v1.1.md | QR Code — Consumer Presented |
| EMV_QR_Merchant_Spec_v1.1.md | QR Code — Merchant Presented |
| EMV_Payment_Security_Stanford.md | Stanford: EMV payment security analysis |
| EMV_Standard_Break_Fix_Verify.md | EMV standard break/fix/verify research |
| EMV_Talk_29c3.md | 29C3 talk on EMV |
| EMV_Thesis_KhuongNguyen.md | Khuong Nguyen EMV thesis |
| Formal_Analysis_EMV_Protocol.md | Formal analysis of EMV protocol |
| EPC_SCS_Book1_General.md | EPC SCS Volume 1 — General |
| ACS_EMV_Specification_Reference.md | ACS EMV specification reference |
| US_Debit_EMV_Technical_Solution.md | US debit EMV technical solution |
| 3ds/EMV-3DS-SDK-Program-Guide-PCI.md | 3DS SDK Program Guide (PCI) |
| 3ds/EMV-3DS-Whitepaper-US-Payments-Forum-2020.md | 3DS Whitepaper 2020 |
| tokenisation/EMVCo-Tokenisation-Webinar-2015.md | EMVCo Tokenisation Webinar |
| tokenisation/EMV-Payment-Tokenization-Primer-2019.md | Payment Tokenization Primer |
| tokenisation/EMV-Payment-Tokenization-Evolution-BostonFed.md | Tokenization Evolution (Boston Fed) |

## gp/ (34 files)

GlobalPlatform card specifications, amendments, secure channel protocols, SE management.

| File | Description |
|------|-------------|
| GP_Card_Spec_v2.1.1.md | Card Specification v2.1.1 |
| GP_Card_Spec_v2.2.md | Card Specification v2.2 |
| GP_Card_Spec_v2.2.1.md | Card Specification v2.2.1 |
| GP_Card_Spec_v2.3.md | Card Specification v2.3 |
| GP_Card_Spec_v2.3.1.md | Card Specification v2.3.1 |
| GP_Card_Spec_v2.3.1_PublicRelease.md | Card Specification v2.3.1 (public) |
| GP_SCP03_v1.0.md | SCP03 Specification v1.0 |
| GP_SCP03_Amendment_D_v1.1.1.md | SCP03 Amendment D v1.1.1 |
| GP_SCP03_Amendment_D_v1.1.2.md | SCP03 Amendment D v1.1.2 |
| GP_SCP11_Amendment_F_v1.0.md | SCP11 Amendment F v1.0 |
| GP_Security_Upgrade_Amendment_E_v1.1.md | Security Upgrade Amendment E v1.1 |
| GP_Confidential_Card_Content_Mgmt_v1.1.1.md | Confidential Card Content Mgmt v1.1.1 |
| GP_Confidential_CCM_Amendment_A_v1.0.1.md | CCM Amendment A v1.0.1 |
| GP_Confidential_CCM_Amendment_A_v1.2.md | CCM Amendment A v1.2 |
| GP_Contactless_Services_Amendment_C_v1.2.md | Contactless Services Amendment C v1.2 |
| GP_Complete_LifeCycle_v1.1.md | Complete Lifecycle v1.1 |
| GP_Composition_Model_v1.1.md | Composition Model v1.1 |
| GP_Composition_Model_Security_Guidelines.md | Composition Model Security Guidelines |
| GP_ISO_Framework_v1.0.md | ISO Framework v1.0 |
| GP_Networked_Framework_v1.0.md | Networked Framework v1.0 |
| GP_Remote_App_Mgmt_HTTP_v1.1.3.md | Remote App Mgmt over HTTP v1.1.3 |
| GP_SE_Access_Control_v1.0.md | SE Access Control v1.0 |
| GP_SE_Access_Control_v1.1.md | SE Access Control v1.1 |
| GP_SE_Management_Service.md | SE Management Service |
| GP_SE_Remote_AppMgmt_v1.0.1.md | SE Remote App Mgmt v1.0.1 |
| GP_NFC_Mobile_SE_Management.md | NFC Mobile SE Management |
| GP_TEE_Internal_Core_API_v1.3.1.md | TEE Internal Core API v1.3.1 |
| GP_UICC_Contactless_Extension_v1.0.md | UICC Contactless Extension v1.0 |
| GP_2.1.1_Mapping_Guidelines_v1.0.1.md | v2.1.1 Mapping Guidelines |
| GP_Overview.md | GlobalPlatform overview |
| Attacking_GP_SCP02.md | SCP02 security analysis |
| IBM_JCOP_Family.md | IBM JCOP product family |
| JCOP10Brief.md | JCOP 1.0 brief |
| JCOP20Brief.md | JCOP 2.0 brief |

## pboc/ (26 files)

PBOC/UnionPay IC card specifications (Parts 1-17), QPBOC, digital yuan, test cards.

| File | Description |
|------|-------------|
| 中国金融集成电路（IC）卡规范 第1部分：电子钱包电子存折.md | Part 1: e-Purse |
| 中国金融集成电路（IC）卡规范 第2部分：电子钱包电子存折应用规范.md | Part 2: e-Purse Application |
| R - 中国金融集成电路（IC）卡规范 第3部分：与应用无关的IC卡与终端接口规范.md | Part 3: Application-independent Interface |
| 中国金融集成电路（IC）卡规范 第4部分：借记贷记应用规范.md | Part 4: Debit/Credit Application |
| 中国金融集成电路（IC）卡规范 第5部分：借记贷记应用卡片规范.md | Part 5: Debit/Credit Card Spec |
| 中国金融集成电路（IC）卡规范 第6部分：借记贷记应用终端规范.md | Part 6: Debit/Credit Terminal |
| 中国金融集成电路（IC）卡规范 第7部分：借记贷记应用安全规范.md | Part 7: Debit/Credit Security |
| 中国金融集成电路（IC）卡规范 第8部分：与应用无关的非接触式规范.md | Part 8: Application-independent Contactless |
| 中国金融集成电路（IC）卡规范 第9部分：电子钱包扩展应用指南.md | Part 9: e-Purse Extended App Guide |
| 中国金融集成电路（IC）卡规范 第10部分：借记贷记应用个人化指南.md | Part 10: Personalization Guide |
| 中国金融集成电路（IC）卡规范 第11部分：非接触式IC卡通讯规范.md | Part 11: Contactless Communication |
| 中国金融集成电路（IC）卡规范 第12部分：非接触式IC卡支付规范.md | Part 12: Contactless Payment |
| 中国金融集成电路（IC）卡规范 第13部分：基于借记贷记应用的小额支付规范.md | Part 13: Small-value Payment |
| 中国金融集成电路（IC）卡规范 第14部分：非接触式IC卡小额支付扩展应用规范.md | Part 14: Contactless Small Payment Extension |
| 中国金融集成电路（IC）卡规范 第15部分：电子现金双币支付应用规范.md | Part 15: Dual-currency e-Cash |
| 中国金融集成电路（IC）卡规范 第16部分：IC卡互联网终端规范.md | Part 16: Internet Terminal |
| 中国金融集成电路（IC）卡规范 第17部分：借记贷记应用安全增强规范.md | Part 17: Security Enhancement |
| JRT_0025.12-2010_非接触式IC卡支付规范_QPBOC.md | JR/T 0025.12 QPBOC |
| JRT_0149-2016_金融移动支付_支付标记化技术规范.md | JR/T 0149 Payment Tokenisation |
| 银联直联POS终端规范.md | UnionPay direct-connect POS spec |
| 银联卡芯片安全认证实施规则_UPCA-GZ-13-01_V4.1.md | UnionPay chip security certification |
| UnionPay-QuickPass-Test-Card-Set-v1.md | QuickPass test card set |
| ACOSJ-P-PBOC3.0-Specification.md | ACOSJ PBOC 3.0 spec |
| 数字人民币研发进展白皮书_2021_人民银行.md | Digital yuan whitepaper (PBOC 2021) |
| 数字人民币发展研究报告_2021.md | Digital yuan research report (iResearch) |
| eCNY_BIS_Paper123.md | BIS papers on e-CNY |

## iso/ (25 files)

ISO 7816 series, ISO 14443, NIST PIV, ETSI UICC, smart card security.

| File | Description |
|------|-------------|
| ISO_7816-1.md | Physical characteristics |
| ISO_7816-3_2006.md | Electrical interface and transmission protocols |
| ISO_7816-3_2006_Amd1_2025.md | Amendment 1: additional voltage classes |
| ISO_7816-4_2005.md | Interindustry commands (2005) |
| ISO_7816-4_2013.md | Interindustry commands (2013) |
| ISO_7816-4_Amd1_2008.md | Amendment 1 to 7816-4 |
| ISO_7816-5_1994.md | Registration of application providers |
| ISO_7816-6_2023.md | Interindustry data elements |
| ISO_7816-8_2019.md | Security operations commands |
| ISO_7816-9_2017.md | Card management commands |
| ISO_7816-11_2022.md | Personal verification by biometric |
| ISO_7816-13_2007.md | Multi-application environment mgmt |
| ISO_7816-15_2016.md | Cryptographic information application |
| ISO_IEC_7816-8_2021.md | Security operations (2021) |
| ISO_IEC_7816-9_2017.md | Card management (2017) |
| ISO_14443-1_2018.md | Contactless Part 1: Physical |
| ISO_14443-2_2020.md | Contactless Part 2: RF Power/Signal |
| ISO_IEC_14443-3_2011.md | Contactless Part 3: Init/Anticollision |
| ISO_14443-4_2018.md | Contactless Part 4: Transmission Protocol |
| iso14443-reference-NXP-AN10834.md | NXP AN10834 — ISO 14443 reference |
| ETSI_TS_102_221_V18.1.0_UICC.md | ETSI TS 102 221 V18 UICC |
| NIST-SP-800-73-4.md | NIST SP 800-73-4 PIV |
| HighPerformanceJavaCardOS_HAI.md | High-perf Java Card OS (thesis) |
| SmartCard_Security_WP.md | Smart card security whitepaper |
| Integrated_Circuit_Cards_Tags_Tokens.md | IC cards/tags/tokens overview |

## javacard/ (18 files)

Java Card specifications across versions (2.1.1, 2.2.2, 3.0.5, 3.1, 3.2) — VM, RE, API, options.

| File | Description |
|------|-------------|
| JavaCard_2.1.1/JCVMSpec.md | JCVM Spec 2.1.1 |
| JavaCard_2.1.1/JCRESpec.md | JCRE Spec 2.1.1 |
| JavaCard_2.1.1/JavaCard211API.md | API Spec 2.1.1 |
| JavaCard_2.1.1/JC211SpecRelease.md | Spec release notes 2.1.1 |
| JavaCard_2.2.2/JavaCard222VMspec.md | JCVM Spec 2.2.2 |
| JavaCard_2.2.2/JavaCard222JCREspec.md | JCRE Spec 2.2.2 |
| JavaCard_2.2.2/JavaCard222API.md | API Spec 2.2.2 |
| JavaCard_3.0.5/JCVMspecCLASSIC_3-0-5-RR.md | JCVM Classic 3.0.5 |
| JavaCard_3.0.5/JCREspecCLASSIC-3_0_5-RR.md | JCRE Classic 3.0.5 |
| JavaCard_3.1/JCVM_3.1.md | JCVM 3.1 |
| JavaCard_3.1/JCRE_3.1.md | JCRE 3.1 |
| JavaCard_3.2/JCVM_3.2.md | JCVM 3.2 |
| JavaCard_3.2/JCRE_3.2.md | JCRE 3.2 |
| JavaCard_3.2/JCOptions_3.2.md | Options 3.2 |
| JavaCard_Introduction_Oracle.md | Oracle Java Card introduction |
| JavaCard_Lecture.md | Java Card lecture notes |

## visa/ (9 files)

Visa specifications — VSDC, payWave, 3-D Secure, terminal configuration.

| File | Description |
|------|-------------|
| Visa_ICC_Application_Spec_v1.4.md | ICC Application Spec v1.4 |
| Visa_VSDC_US_Acquirer_Guide.md | VSDC US Acquirer Guide |
| Visa_VSDC_payWave_US_Acquirer_Guide.md | VSDC/payWave US Acquirer Guide |
| Visa_Quick_Chip_EMV_Spec.md | Quick Chip for EMV |
| Visa_TADG_v3.3.md | Terminal Acquirer Data Guide v3.3 |
| Visa_Verified_By_Visa_Guide.md | Verified by Visa Guide |
| Visa_Contactless_RFID_Security.md | Contactless/RFID security |
| Visa_Online_Only_Terminal_Config.md | Online-only terminal config |
| Visa_Core_Rules.md | Visa Core Rules |

## mastercard/ (6 files)

| File | Description |
|------|-------------|
| Mastercard_MChip4_PayPass_Spec.md | M/Chip 4 PayPass card spec |
| Mastercard_Identity_Check_Guide.md | Identity Check program guide |
| Mastercard_Rules_2018.md | Mastercard Rules 2018 |
| Mastercard_KMS_Case_Study.md | KMS case study |
| Mastercard_MTIP_LOA.md | MTIP Letter of Approval |
| MChip4_for_MULTOS_SecurityTarget.md | MChip4 MULTOS security target |

## etsi/ (4 files)

| File | Description |
|------|-------------|
| ETSI_TS_102_221_V17.1.0.md | TS 102 221 V17 — UICC-Terminal interface |
| ETSI_TS_102_222_V4.0.0.md | TS 102 222 — Admin commands for UICC |
| ETSI_TS_102_223_V10.6.0.md | TS 102 223 — Card Application Toolkit (CAT) |
| ETSI_TS_102_226_V13.1.0.md | TS 102 226 — Remote APDU structure |

## reference/ (42 files)

Cross-cutting references — NFC Forum, FIDO, MIFARE, OpenPGP, PIV, HCE, academic papers.

### reference/nfc/ (8)
NFC Forum specifications — NDEF, SNEP, Tag Operations, Glossary, Device Requirements.

### reference/fido/ (5)
FIDO U2F and CTAP v2.2 — authentication protocol, NFC transport, raw messages.

### reference/openpgp/ (3)
OpenPGP smart card application specs (v2.2, v3.4.0, v3.4.1).

### reference/mifare/ (4)
NXP MIFARE DESFire application notes — EV3, SAM AV3, Type 4 Tag.

### reference/hce/ (3)
Host Card Emulation — GP multiple CL card emulation, HCE 101, mobile wallets.

### reference/piv/ (2)
NIST SP 800-73-4 PIV interface specification.

### reference/ (17 top-level)
Academic papers, tutorials, and cross-domain references on Java Card, EMV security, smart card protocols.
