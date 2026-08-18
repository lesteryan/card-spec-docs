---
title: 祖冲之序列密码算法 第2部分：基于祖冲之算法的保密性算法
standard: GM/T 0001.2-2012
version: "2012"
publisher: 国家密码管理局
topic: 128-EEA3 confidentiality algorithm based on ZUC stream cipher
---

# 祖冲之序列密码算法 第2部分：基于祖冲之算法的保密性算法

## 1 范围

本部分规定字的最高位总是位于字表示中的最左边，最低位总是位于字表示中的最右边。

## 2 符号和缩略语

### 2.1 符号

下列符号适用于本部分：

| 符号 | 含义 |
|------|------|
| XOR | 按比特位逐位异或运算 |
| \|\| | 字符串连接符 |
| ceil(x) | 不小于x的最小整数 |

### 2.2 缩略语

下列缩略语适用于本部分：

| 缩略语 | 含义 |
|--------|------|
| CK | 基于祖冲之算法的机密性算法密钥 |
| KEY | 祖冲之算法的初始密钥 |
| IV | 祖冲之算法的初始向量 |
| IBS | 输入比特流 |
| OBS | 输出比特流 |

## 3 算法描述

### 3.1 算法输入与输出

本算法的输入参数见表1，输出参数见表2。

**表1 输入参数表**

| 输入参数 | 比特长度 | 备注 |
|----------|----------|------|
| COUNT | 32 | 计数器 |
| BEARER | 5 | 承载层标识 |
| DIRECTION | 1 | 传输方向标识 |
| CK | 128 | 机密性密钥 |
| LENGTH | - | 明文消息流的比特长度 |

**表2 输出参数表**

| 输出参数 | 比特长度 | 备注 |
|----------|----------|------|
| OBS | LENGTH | 输出比特流 |

### 3.2 算法工作流程

#### 3.2.1 初始化

本算法的初始化是指根据机密性密钥CK及其他输入参数（见3.1的表1）构造祖冲之算法的初始密钥KEY和初始向量IV。

记机密性密钥：

```
CK = CK[0] || CK[1] || CK[2] || ... || CK[15]
```

和祖冲之算法的初始密钥：

```
KEY = KEY[0] || KEY[1] || KEY[2] || ... || KEY[15]
```

其中CK[i]、KEY[i]（0 <= i <= 15）都是8比特的字节。则有：

```
KEY[i] = CK[i], i = 0, 1, 2, ..., 15
```

记计数器：

```
COUNT = COUNT[0] || COUNT[1] || COUNT[2] || COUNT[3]
```

和祖冲之算法的初始向量：

```
IV = IV[0] || IV[1] || IV[2] || ... || IV[15]
```

其中COUNT[0]、COUNT[1]、COUNT[2]、COUNT[3]和IV[0]、IV[1]、...、IV[15]都是8比特的字节。则有：

```
IV[0] = COUNT[0], IV[1] = COUNT[1], IV[2] = COUNT[2], IV[3] = COUNT[3]
IV[4] = BEARER || DIRECTION || 00(2bit)
IV[5] = IV[6] = IV[7] = 00000000(binary)
IV[8] = IV[0], IV[9] = IV[1]
IV[10] = IV[2], IV[11] = IV[3]
IV[12] = IV[4], IV[13] = IV[5]
IV[14] = IV[6], IV[15] = IV[7]
```

#### 3.2.2 产生密钥流

利用3.2.1生成的初始密钥KEY和初始向量IV，祖冲之算法产生L个字的密钥流。将生成的密钥流用比特串表示为k[0], k[1], ..., k[32*L-1]，其中k[0]为祖冲之算法生成的第一个密钥字的最高位比特，k[31]为最低位比特，其他依此类推。为了处理LENGTH比特的输入比特流，L的取值为：

```
L = ceil(LENGTH / 32)
```

#### 3.2.3 加解密

设长度为LENGTH的输入比特流为：

```
IBS = IBS[0] || IBS[1] || IBS[2] || ... || IBS[LENGTH-1]
```

对应的输出比特流为：

```
OBS = OBS[0] || OBS[1] || OBS[2] || ... || OBS[LENGTH-1]
```

其中IBS[j]和OBS[j]均为比特，j = 0, 1, 2, ..., LENGTH-1。则有：

```
OBS[j] = IBS[j] XOR k[j], j = 0, 1, 2, ..., LENGTH-1
```

## 附录A（资料性附录）算法计算实例

以下为本算法的计算实例。数据采用16进制表示。

### 第一组加密实例

```
CK       = 17 3d 14 ba 50 03 73 1d 7a 60 04 94 70 f0 0a 29
COUNT    = 66035492
BEARER   = 0F
DIRECTION = 0
LENGTH   = 193
```

**IBS:**

```
6cf65340 73555 6f9 025fe0bd 675d9005 875b2000
```

**OBS:**

```
a6c85fc6 fc2518df e784940e e1e4b030 238cc800 00000000
```

### 第二组加密实例

```
CK       = (see test vector)
COUNT    = (see test vector)
BEARER   = (see test vector)
DIRECTION = (see test vector)
```

**IBS:**

```
14a8ef50 7bbe7675 18222
46c80d38 47a2a6c9 ad34a66
```

**OBS:**

```
131d43e0 de1bfd97 1d852cbf 712d7b4f 57961fea 3208afa8 ad09c741 7e58bc
69cf8866 d1351d20 2dfb3ecf f7fcbc3b 190fe82a 0f6f2613 b2f2bca6
df5a473a 57a4a00f 23864a07 b01
```

### 第三组加密实例

```
CK       = e13fed21 7ec31253 b2
COUNT    = 2738cdaa
BEARER   = (see test vector)
DIRECTION = (see test vector)
```

**IBS:**

```
8d74e20d 54894e06 d3cb13cb 3933065e 8674be62 adb1c72b 3a646965 ab63cb7b
7854dfdc 27e84929 f49c64b8 72a490b1 3f957b64 827e71f4 1fbd4269 a42c97f8
24537027 f86e9f4a d82d1df4 51690fdd 98b6d03f 3a0ebe3a 312d6b84 0ba5a182
0b2a2c97 09c090d2 45ed267c f845ae41 fa975d33 33ac3009 fd40eba9 eb5b8857
14b768b6 97138baf 21380eca 49f644d4 8689e421 5760b906 739f0d2b 3f091133
ca15d981 cbe401ba f72d05ac e05cccb2 d297f4ef 6a5f58d9 1246cfa7 7215b892
ab441d52 78452795 ccb7f5d7 9057a1c4 f77f80d4 6db2033c b79bedf8 e60551ce
10c667f6 2a97abaf abbcd677 2018df96 a282ea73 7ce2cb33 1211f60d 5354ce78
f9918d9c 206ca042 c9b62387 dd709604 a50af16d 8d35a890 6be484cf 2e74a928
99403643 53249b27 b4c9ae29 eddfc7da 6418791a 4e7baa06 60fa6451 1f2d685c
e0d2b742 92e3b8a0 c3a5ff70 cd6b04b1 c790b8ea d2703708 540dea2f c09c3da7
70f65449 c84d817a 4f551055 e19ab850 18a0028b 71a144d9 6791e9a3 57793350
4eee0060 340c69d2 74e1bf9d 805dcbcc 1a6faa97 6800b6ff 2b671dc4 63652fa8
a33ee509 74c1c21b e01eabb2 16743026 9d72ee51 1c9dde30 797c9a25 d86ce74f
5b961be5 fdfb6807 814039e7 137636bd 1d7fa9e0 9efd2007 505906a5 ac45dfde
ed7757bb ee745749 c2963335 0bee0ea6 f409df45 80160000
```

**OBS:**

```
94eaa4aa 30a57137 ddf09b97 b25618a2 0a13e2f1 0fa5bf81 61a879cc 2ae797a6
b4cf2d9d f31debb9 905ccfec 97de605d 21c61ab8 531de482 11f5f52f fea10f39
2a047669 985da454 a28f0809 61a6c248 117ace43 d708e6b7 7d3dc46d 8bc017d4
d1abb771 099bbd7d 6c1519ed e8f5eeb4 a610b349 1756bd10 5c974a53 eddb35d1
d4141f4c 5f2fde76 b59cb8b9 6d885cfd 636cc0ed c05800b7 6acca8fe f672084e
09933209 92c7ffba e17ca8b0 5e22f5ff 7f8d1b48 c74c468c 467a0284 1109a570
a2d5c4d5 f4fa045b b1b7c416 4ef2d7f8 5b53f1e5 83c5010a db948686 f7b9f4f5
20fd8b3e df2ea22c b69
```
