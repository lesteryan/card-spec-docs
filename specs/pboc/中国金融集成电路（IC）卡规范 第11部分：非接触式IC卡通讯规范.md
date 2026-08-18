---
title: "中国金融集成电路（IC）卡规范 第11部分：非接触式IC卡通讯规范"
standard: PBOC 3.0
version: "JR/T 0025.11—2013"
publisher: 中国人民银行
topic: 非接触式IC卡通讯
---

## 1 范围

本部分主要包括以下内容：

- 规定了非接触式通讯所使用的符号编码技术，并根据符号和符号序列定义了不同的逻辑值。根据从PCD到PICC和从PICC到PCD通信的位编码需求，对Type A和Type B分别进行了定义；
- 规定了Type A和Type B使用的数据帧格式。数据位被组合成帧的形式在PCD和PICC之间进行传输；
- 规定了Type A和Type B数据帧的组成方式、帧大小和帧时序等详细内容；
- 规定了PCD在轮询、冲突检测和激活PICC过程中的有效命令格式；
- 规定了Type A和Type B的PICC在初始化、轮询、冲突检测和状态机等方面内容；
- 规定了在PICC初始化、轮询、冲突检测和PICC激活、移出过程中，PCD的处理流程。

本部分定义的半双工块传输协议对Type A和Type B是通用的，它用于传输应用层所定义的信息（C-APDU和R-APDU）。对应用层的规定超出本部分定义范围。

本部分适用于由银行发行或接受的非接触式金融IC卡。其使用对象主要是与非接触式金融IC卡应用相关的卡片设计、制造、管理、发行、受理以及应用系统的研制、开发、集成和维护等相关部门（单位）。

## 2 规范性引用文件

下列文件对于本文件的应用是必不可少的。凡是注日期的引用文件，仅注日期的版本适用于本文件。凡是不注日期的引用文件，其最新版本（包括所有的修改单）适用于本文件。

- GB/T 16649.4 识别卡 带触点的集成电路卡 第4部分：用于交换的结构、安全和命令（GB/T 16649.4－2010，ISO/IEC 7816-4:2005，IDT）
- JR/T 0025.8 中国金融集成电路（IC）卡规范 第8部分：与应用无关的非接触式规范
- ISO/IEC 13239 信息技术 系统间远程通信和信息交换 高级数据链路控制（HDLC）规程

## 3 术语和定义

下列术语和定义适用于本文件。

**3.1 集成电路（IC）** integrated circuit（IC）
用于执行处理和/或存储功能的电子器件。

**3.2 无触点的** contactless
完成与卡交换信号和给卡供应能量，而无需使用通电流元件（即不存在从外部接口设备到卡内所包含集成电路的直接通路）。

**3.3 无触点集成电路卡** contactless integrated circuit(s) card
一种ID-1型卡（如GB/T 14916中所规定），在它上面已装入集成电路，并且与集成电路的通信是用无触点的方式完成的。

**3.4 接近式卡（PICC）** proximity IC card（PICC）
一种ID-1型卡，在它上面已装入集成电路和耦合电路，并且与集成电路的通信是通过与接近式耦合设备的电感耦合完成的。

**3.5 接近式耦合设备（PCD）** proximity coupling device（PCD）
用电感耦合给PICC提供能量并控制与PICC交换数据的读/写设备。

**3.6 位持续时间** bit duration
确定一逻辑状态的时间，在这段时间结束时，一个新的位将开始。

**3.7 二进制移相键控（BPSK）** binary phase shift keying（BPSK）
移相为180°的移相键控，从而导致两个可能的相位状态。

**3.8 调制指数** modulation index
定义为[a-b]/[a+b]，其中a和b分别是信号幅度的峰值和最小值。

**3.9 不归零电平（NRZ-L）** non-return to zero（NRZ-L）
位编码的方式，位持续期间的逻辑状态可以通过通信媒介的两个已定义的物理状态之一来表示。

**3.10 副载波** subcarrier
以频率f_s调制载波频率f_c而产生的RF信号。

**3.11 防冲突环** anticollision loop
在PCD激励场中，PCD准备和几个PICC中的一张或多张之间的对话所使用的算法。

**3.12 位冲突检测协议** bit collision detection protocol
在帧内比特级使用冲突检测的防冲突方法。冲突出现在至少两张PICC把互补位模式发送给PCD时。在这种情况下，位模式被合并，在整个（100%）位持续时间内载波以副载波来调制。PCD检测出冲突位并按串联次序识别所有PICC ID。

**3.13 字节** byte
由指明的8位数据b1到b8组成，从最高有效位（MSB，b8）到最低有效位（LSB，b1）。

**3.14 冲突** collision
在同一时间周期内，在同一PCD的工作场中，有两张或两张以上的PICC进行数据传输，使得PCD不能辨别数据是从哪一张PICC发出的。

**3.15 基本时间单元（etu）** elementary time unit（etu）
对于本部分，基本时间单元（etu）定义为：`1 etu = 128/f_c`。

**3.16 帧** frame
帧是一序列数据位和任选差错检测位，它在开始和结束处有定界符。Type A PICC使用为Type A定义的标准帧，Type B PICC使用为Type B定义的标准帧。

**3.17 上层** higher layer
属于应用或上层协议，它不在本部分描述。

**3.18 时间槽协议** time slot protocol
PCD与一张或多张PICC建立逻辑通道的方法，该方法对于PICC响应使用时间槽定位，类似于slotted-Aloha方法。

**3.19 唯一识别符（UID）** unique identifier（UID）
Type A防冲突算法所需的一个编号。

**3.20 块** block
帧的一种特殊类型，它包含有效协议数据格式。有效协议数据格式包括I-块、R-块或S-块。

**3.21 头域** prologue field
块的第一部分，包含协议控制字节（PCB）（在JR/T 0025.8中定义的CID和NAD未使用）。

**3.22 尾域** epilogue field
块的最后一部分，包括错误校验码（EDC）。

## 4 符号和缩略语

下列符号和缩略语适用于本文件。

| 缩略语 | 全称 |
|--------|------|
| AC | 防冲突（AntiCollision） |
| ACK | 肯定确认（Positive ACKnowledgement） |
| ADC | Type B的应用数据编码（Application Data Coding, Type B） |
| AFI | Type B的应用族识别符（Application Family Identifier, Type B） |
| AM | 调幅（Amplitude Modulation） |
| ASK | 移幅键控（Amplitude Shift Keying） |
| ATQA | Type A的请求应答（Answer To reQuest, Type A） |
| ATQB | Type B的请求应答（Answer To reQuest, Type B） |
| ATS | Type A的选择应答（Answer To Select, Type A） |
| ATTRIB | Type B的PICC选择命令（PICC selection command, Type B） |
| BCC | Type A的UID CLn校验字节（UID CLn check byte, Type A） |
| BPSK | 二进制移相键控（Binary Phase Shift Keying） |
| CID | 卡标识符（Card IDentifier） |
| CLn | Type A的串联级n，3>=n>=1（Cascade Level n, Type A） |
| CRC_A | Type A的循环冗余校验差错检测码 |
| CRC_B | Type B的循环冗余校验差错检测码 |
| CT | Type A的串联标记（Cascade Tag, Type A） |
| D | 除数（Divisor） |
| EDC | 错误校验码（Error Detection Code） |
| EGT | Type B的额外保护时间（Extra Guard Time, Type B） |
| EoF | 帧结束（End of Frame） |
| EoS | 序列结束（End of Sequence） |
| etu | 基本时间单元（Elementary time unit） |
| f_c | 载波频率（Carrier frequency） |
| FDT | 帧延迟时间（Frame Delay Time） |
| FO | Type B帧选项（Frame Option, Type B） |
| f_s | 副载波调制频率（Subcarrier frequency） |
| FSC | 接近式卡帧长度（Frame Size for proximity Card） |
| FSCI | 接近式卡帧长度整数（Frame Size for proximity Card Integer） |
| FSD | 接近式耦合设备帧长度（Frame Size for proximity coupling Device） |
| FSDI | 接近式耦合设备帧长度整数（Frame Size for proximity coupling Device Integer） |
| FWI | 帧等待时间整数（Frame Waiting time Integer） |
| FWT | 帧等待时间（Frame Waiting Time） |
| HLTA | Type A的暂停命令（HaLT command, Type A） |
| HLTB | Type B的暂停命令（HaLT command, Type B） |
| INF | 信息域（INFormation field） |
| LSB | 最低有效位（Least Significant Bit） |
| MBL | 最大缓冲长度（Maximum Buffer Length） |
| MBLI | 最大缓冲长度指数（Maximum Buffer Length Index） |
| MSB | 最高有效位（Most Significant Bit） |
| NAD | 结点地址（Node ADdress） |
| NAK | 否定确认（Negative AcKnowledgement） |
| NRZ-L | 不归零电平（Non-Return to Zero, L for level） |
| OOK | 开/关键控（On/Off Keying） |
| P | Type A奇偶校验的奇校验位（Odd Parity bit, Type A） |
| PCB | 协议控制字节（Protocol Control Byte） |
| PCD | 接近式耦合设备/读写器（Proximity Coupling Device） |
| PICC | 接近式IC卡（Proximity IC Card） |
| PM | 调相（Phase Modulation） |
| PUPI | Type B的伪唯一PICC标识符（Pseudo-Unique PICC Identifier, Type B） |
| RATS | Type A的选择应答请求（Request for Answer To Select, Type A） |
| REQA | Type A的请求命令（REQuest command, Type A） |
| REQB | Type B的请求命令（REQuest command, Type B） |
| RF | 射频（Radio Frequency） |
| RFU | 预留（Reserved for Future Use） |
| SAK | Type A的选择确认（Select AcKnowledge, Type A） |
| SEL | Type A的选择码（SELect code, Type A） |
| SFGI | 启动帧保护时间整数（Start-up Frame Guard time Integer） |
| SFGT | 启动帧保护时间（Start-up Frame Guard Time） |
| SoF | 帧开始（Start of Frame） |
| SoS | 序列开始（Start of Sequence） |
| UID | Type A的唯一标识符（Unique Identifier, Type A） |
| uid_n | Type A的唯一标识符的字节数目n，n>=0 |
| WTX | 等待时间延迟（Waiting Time eXtension） |
| WTXM | 等待时间延迟乘数（Waiting Time eXtension Multiplier） |
| WUPA | Type A的唤醒命令（Wake-UP command, Type A） |
| WUPB | Type B的唤醒命令（Wake-UP command, Type B） |

## 5 非接触式系统

非接触式系统基本组成部分包括非接触读写器（或者是PCD）和响应器（或者是PICC）。非接触读写器主要由连接在电路上的天线构成。响应器包括一个感应天线和接在天线尾部的集成电路。读写器和响应器结合起来，功能类似于一个变压器。当交流电通过主线圈（读写器天线）后可形成电磁场，并在次线圈（响应器天线）生成感应电流。响应器将非接触读写器传播的电磁场（或射频场）通过一个二极管整流器转换成直流电，为响应器的内部电路供电。两个天线的配置和调整决定了两个设备之间的耦合率。

对电子（或光）载波信号添加信息称之为调制，载波信号通过它的振幅、相位和频率来具体定义。因此，可以通过改变这些特征中的一个或多个来向载波添加信息。本部分中所用的调制方法包括：

- 振幅调制（AM）：信号载波的振幅随时间的变化而变化；
- 相位调制（PM）：信号载波的相位随时间的变化而变化。

对于非接触卡，由非接触读写器（PCD）传输并由非接触卡（PICC）接收的射频能量不仅用来对非接触卡上电，而且通过调制载波传输数据。PICC对PCD传输的数据进行解码和处理，然后通过加载调制反馈给读写器。非接触读写器（PCD）应可以正确识别正向和反向负载调制的非接触卡片。

加载调制的实现基于PICC和PCD之间的电磁耦合（即相互感应），与PCD到PICC的能量转移和通信类似。PICC天线中电流的变化将对PCD天线中的电流产生微弱的影响，而被PCD感应到，典型的感应情况是PCD天线中串联电阻上电压的升高。

## 6 序列

按本部分要求正确定义的信号称之为序列。接收设备需要有关信息确定如何识别需要解调的序列以及何时开始和终止解调。此外，如果使用相位调制，发送方和接收方应设置共同的参考相位，即两者之间必须同步。

在Type A或Type B中，序列以一个特定的波形开始，称之为序列开始（SoS），以一个特定的波形结束，称之为序列结束（EoS）。SoS和EoS帮助接收设备与发送方同步，并识别一个有效序列，以实现对序列中信息的提取，此信息是帧中位的集合，详细内容见第7章。

本部分使用术语"命令"表示PCD发送的命令序列，采用术语"响应"表示PICC的响应序列。

### 6.1 编码方式概述

在数字通信系统中，数字数据要被转换成可传输符号。典型情况是，这些符号由脉冲序列（或"低电平"）组成。最常见的数据传输方法是切换发送装置的开关，开时发送1，关时发送0。这种编码方式被称为开/关键控（OOK）。

因为0比特位和发送装置开关确实关闭之间的差别很难区分，数据信号需要额外的规则，即它必须是被编码的。本部分使用下列编码方式：

- NRZ-L 编码；
- 曼彻斯特编码；
- 改进的米勒编码。

Type A和Type B采用不同的编码方式：

| 通信方向 | Type A | Type B |
|---------|--------|--------|
| PCD到PICC | 改进的米勒编码 | NRZ-L编码 |
| PICC到PCD | 曼彻斯特编码 | NRZ-L编码 |

### 6.2 位速率

数字信号的计时是通过基本时间单元（etu）表示的。在本部分中，1 etu等于一个位周期，即发送一个单位信息的时间。

从PCD到PICC的通信中，etu定义为：

```
1 etu = 128 / (f_c x D_PCD->PICC)
```

从PICC到PCD的通信中，etu定义为：

```
1 etu = 8 / (f_s x D_PICC->PCD)
```

其中f_c是由PCD产生的载波频率，f_s是PICC产生的副载波频率。除数D_PCD->PICC和D_PICC->PCD的初始值是1，初始位速率是106 kbits/s。初始etu定义如下：

```
1 etu = 128/f_c = 8/f_s
```

**6.2.1.1** 在本部分的这个版本中，通讯的位速率在双方向上设为f_c/128（约106 kbits/s）（即D_PCD->PICC = D_PICC->PCD = 1）。

### 6.3 Type A - 位编码要求

本条规定了Type A是如何定义逻辑值的。

#### 6.3.1 从PCD到PICC的位编码

PCD使用ASK 100%调制的改进的米勒编码方式进行位编码。

本部分定义了下列符号：

- **符号X**：在半个位持续时间之后，出现一个低电平；
- **符号Y**：在整个位持续时间中，没有出现调制；
- **符号Z**：在位持续时间开始时，出现一个低电平。

PCD编码规则：

- 逻辑1：符号X
- 逻辑0：符号Y（下列情况除外）
  - 符号Z用于编码第一个逻辑0（SoF）
  - 如果存在两个或以上的连续逻辑0，则从第二个开始以及紧随其后的逻辑0都使用符号Z编码

PICC解码规则：

- 第一个符号Z应解码为逻辑0
- 如果有符号X，应解码为逻辑1
- 如果在符号X后是符号Y，则将符号Y解码为逻辑0
- 如果在符号Y后是符号Z，则将符号Z解码为逻辑0
- 如果在符号Z后是符号Z，则后一个符号Z解码为逻辑0

#### 6.3.2 从PICC到PCD的位编码

PICC使用OOK副载波调制的曼彻斯特编码方式进行位编码。

本部分定义了下列符号：

- **符号D**：载波在位持续时间的前半部分被副载波调制，在位持续时间的后半部分未被副载波调制；
- **符号E**：载波在位持续时间的前半部分未被副载波调制，在位持续时间的后半部分被副载波调制；
- **符号F**：载波在整个位持续时间内未被副载波调制。

PICC编码规则：

- 逻辑1：符号D
- 逻辑0：符号E

PCD解码规则：

- 如果检测到符号D，解码为逻辑1
- 如果检测到符号E，解码为逻辑0

**6.3.2.1** 如果载波在位持续时间的前半部分被副载波调制（符号D），则位周期应从副载波加载状态开始。

### 6.4 Type B - 位编码要求

本条规定了Type B是如何定义逻辑值的。

#### 6.4.1 从PCD到PICC的位编码

PCD使用ASK 10%调制的NRZ-L编码方式进行位编码。

本部分定义了下列符号：

- **符号L**：在整个位持续时间内，载波保持为低（调制）；
- **符号H**：在整个位持续时间内，载波保持为高（未调制）。

编码/解码规则：

- 逻辑0：符号L
- 逻辑1：符号H

#### 6.4.2 从PICC到PCD的位编码

PICC使用BPSK调制的NRZ-L编码方式进行编码，其中，逻辑电平的改变是通过副载波的相位变换（180度）来表示。

编码/解码规则：

- 逻辑1：副载波相位发生了Phi0到Phi0或Phi0+180度到Phi0的变化，随后副载波在一个位持续时间内保持相位为Phi0
- 逻辑0：副载波相位发生了Phi0到Phi0+180度或Phi0+180度到Phi0+180度的变化，随后副载波在一个位持续时间内保持相位为Phi0+180度

### 6.5 同步和去同步化

#### 6.5.1 Type A - 同步

Type A没有单独定义同步序列，主要原因：

- 从PCD到PICC的通讯，使用ASK 100%的方法调制，其低电平足以触发解调和指明第一个符号的开始；
- 对于PICC到PCD的通讯，采用同步固定格式，从PCD命令的最后一个低电平起，在等待规定的载波周期后，PICC应发送SoS。

#### 6.5.2 Type B - 同步

**从PCD到PICC的同步：**

- PCD编码SoS：载波在t_PCD,S,1内保持低电平（调制），其后在t_PCD,S,2内保持高电平（未调制）。t_PCD,S,1和t_PCD,S,2的取值见附录A。
- PICC解码SoS：在t_PCD,S,1期间，载波为低电平（调制），并且其后在t_PCD,S,2内保持高电平（未调制）。

**从PICC到PCD的同步：**

- PCD发送完命令之后，应忽略在TR0时间内PICC产生的任何副载波
- PCD在TR1时间内检测到的副载波应为参考相位Phi0
- 在TR0时间后，PICC应在同步时间TR1内产生没有相位变化的副载波，此副载波的相位即为参考相位Phi0

**SoS编码（PICC到PCD）：**

在同步时间TR1之后：

- 副载波相位发生Phi0到Phi0+180度的变化
- 随后副载波在t_PICC,S,1时间内保持相位为Phi0+180度
- 随后副载波相位发生Phi0+180度到Phi0变化
- 最后副载波在t_PICC,S,2时间内保持相位为Phi0

t_PICC,S,1和t_PICC,S,2的取值见附录A。

#### 6.5.3 符号同步

Type A的符号无需同步。对于Type B，一个字符和下一个字符之间的时间间隔被称之为额外保护时间（EGT）。EGT_PCD是从PCD发送到PICC的两个连续字符之间的时间间隔；EGT_PICC是从PICC发送到PCD的两个连续字符之间的时间间隔。EGT_PCD和EGT_PICC的取值见附录A。

对于Type B一个字符中的两个位（bit）之间的分隔，应遵循以下要求：

- 从PCD到PICC传输字符中，位的分界线应在 n etu +/- 8/f_c 之间，此处n为从起始位下降沿计算的位的分界线个数（1<=n<=9）
- 从PICC到PCD传输字符中，位分界线只发生在副载波上升或下降沿位置，即 n etu +/- 1/f_s

#### 6.5.4 去同步化

去同步化是通过采取违反正常逻辑0和逻辑1的编码/解码规则的方式来实现的。

**从PCD到PICC - Type A的序列结束：**

- PCD编码EoS：符号Y
- PICC解码EoS：如果在符号Y后检测到符号Y，则将后一个符号Y解码为EoS；如果PICC在符号Z后检测到符号Y，则将符号Y解码为EoS

**从PICC到PCD - Type A的序列结束：**

- PICC编码EoS：符号F
- PCD解码EoS：如果PCD检测到符号F，则解码为EoS

**从PCD到PICC - Type B的序列结束：**

- PCD将低电平（调制）持续t_PCD,E时间后变为高电平（未调制）的载波编码为EoS
- PICC应将低电平（调制）持续t_PCD,E时间后变为高电平（未调制）的载波解码为EoS

**从PICC到PCD - Type B的序列结束：**

- 副载波相位发生Phi0到Phi0+180度的变化
- 随后，副载波在t_PICC,E时间内保持相位为Phi0+180度
- 最后，副载波相位发生Phi0+180度到Phi0变化

EoS之后，PICC应保持副载波t_FSOFF时间，然后停止副载波。t_PICC,E和t_FSOFF的取值见附录A。

## 7 帧

### 7.1 帧格式

#### 7.1.1 介绍

数据组合成帧的形式在PCD和PICC之间传输，Type A和Type B的帧格式不同。Type A的帧是由所有数据位加上一个帧开始（SoF）和一个帧结束（EoF），并且在每8个数据位之后有一个奇偶校验位（P）组成（短帧除外），EoF只用于PCD到PICC的通讯，PICC到PCD的通讯不使用EoF。

Type B是基于字符的协议，首先要将数据字节（= 8 bits）组合成字符，一个字符包括一个起始位，8个数据位和一个停止位，然后字符再组成帧进行传输。Type B不使用SoF和EoF。

两种协议都假设数据都已经编码成字节格式（即数据位的个数是8的整数倍），且LSB（或b1）先传。本部分后续的命令和数据都按照传统的方式定义，即MSB（b8）在左，LSB（b1）在右。字节用相反的顺序组织：字节1在最左边或最高有效字节，字节的传输首先从最高有效字节开始。

#### 7.1.2 Type A - 帧格式

Type A使用两种帧：短帧和标准帧，短帧用于通讯初始化，标准帧用于数据交换。

**7.1.2.1 短帧**

短帧用于通讯初始化，按以下次序组成：

- 帧开始（SoF）
- 从LSB开始传输的7个数据位
- 帧结束（EoF）

不加奇偶校验位。

**7.1.2.2 标准帧**

标准帧用于数据交换，按以下次序组成：

- 帧开始（SoF）
- n x（8个数据位 + 奇校验位），n >= 1
- 帧结束（EoF）（只用于PCD到PICC通讯）

对于Type A帧格式，PCD和PICC应遵循以下要求：

- 帧应以SoF开始。从PCD到PICC的通讯，SoF应为逻辑0；从PICC到PCD的通讯，SoF为逻辑1
- 从PCD到PICC的通讯，帧应以EoF结束，EoF为逻辑0
- 帧中的每8个数据位应跟一个奇校验位P，设置P值，使得（b1到b8，P）中1的个数为奇数

#### 7.1.3 Type B - 帧格式

**7.1.3.1 字符格式**

PICC和PCD之间的数据传输使用低位（LSB）在前的数据格式。每8个数据位都要加一个逻辑0起始位和一个逻辑1停止位一起传输。一个字符包括一个起始位、8个数据位和一个停止位。停止位、起始位和每个数据位都占用一个基本时间单元（etu）。

**7.1.3.2 帧格式**

PCD和PICC之间以帧形式传输字符。Type B不使用SoF和EoF。

#### 7.1.4 帧长度

**7.1.4.1 FSD（PCD的帧长度）**

FSD定义了PCD可以接收的单一帧的最大长度，表示帧中数据字节的个数。对于Type A，PCD通过RATS命令中的FSDI向PICC指明FSD；对于Type B，PCD用ATTRIB命令中的参数2向PICC指明FSD。

PCD和PICC遵循以下规定：

- PCD应能接收数据字节数为FSD的帧，如果数据字节数超过FSD，PCD应认为发生协议错误
- PICC应只发送小于或等于FSD数据字节数的帧
- PCD支持的FSD应为FSD_MIN
- PICC应支持FSD为FSD_MIN的PCD，可支持FSD小于FSD_MIN的PCD

**7.1.4.2 FSC（PICC的帧长度）**

FSC定义了PICC可以接收的单一帧的最大长度，表示帧中数据字节的个数。对于Type A，PICC通过ATS的T0中的FSCI向PCD指明FSC；对于Type B，PICC通过ATQB中的Max_Frame_Size向PCD指明FSC。

PCD和PICC应遵循以下规定：

- PCD发送的帧，其数据字节数应小于或等于FSC
- PICC应能接收数据字节数为FSC的帧，如果数据字节数超过FSC，PICC应认为发生协议错误
- PCD应能发送数据字节数大于或等于FSC_MIN的帧，并可支持FSC小于FSC_MIN的PICC
- PICC支持的FSC应至少为FSC_MIN

### 7.2 帧时序

本条规定了Type A和Type B对不同的帧延迟时间的要求。帧延迟时间（FDT）定义为在相反方向传输的两个序列之间的间隔时间。

#### 7.2.1 从PCD到PICC的帧延迟时间

从PCD命令发送结束到PICC响应开始的时间间隔，定义为从PCD到PICC的帧延迟时间（FDT_PICC）。FDT_A,PICC表示Type A的FDT_PICC，FDT_B,PICC表示Type B的FDT_PICC。

**7.2.1.1 FDT_A,PICC**

对于Type A，FDT_A,PICC是从PCD命令的最后一个低电平的上升沿开始，到PICC响应的SoF起始为止的时间间隔。

FDT_A,PICC取决于PCD发送的在EoF之前的最后一位逻辑值：

| 逻辑值 | FDT_A,PICC |
|--------|------------|
| 0 | (n x 128 + 20) / f_c |
| 1 | (n x 128 + 84) / f_c |

n值为整数，根据命令类型设置：

| 命令类型 | N |
|---------|---|
| WUPA | 9 |
| ANTICOLLISION | 9 |
| SELECT | 9 |
| 所有其它Type A命令 | >= 9 |

PCD在发送完命令之后，PICC返回响应的起始位的第一个调制沿应在FDT_A,PICC时出现，FDT的误差范围为0到0.44 us。

对于WUPA、SELECT和ANTICOLLISION命令，PICC应准确地在FDT_A,PICC,MIN（n=9时的FDT_A,PICC）时返回响应。

**7.2.1.2 FDT_B,PICC**

对于Type B，FDT_B,PICC是从PCD命令的EoS结束到PICC响应的SoS开始之间的时间间隔，为TR0与TR1之和。

FDT_B,PICC,MIN（= TR0_MIN + TR1_MIN）定义为从PCD命令结束到PICC响应的SoS开始，PICC应需等待的最少时间。

**7.2.1.3 FDT_PICC,MAX**

从PCD命令结束后，到PICC响应开始的最长等待时间（FDT_PICC,MAX）被定义为帧等待时间（FWT）。

FWT按如下公式计算：

```
FWT = (256 x 16 / f_c) x 2^FWI
```

其中，FWI的取值范围是0到14。Type B的FWI在ATQB中，Type A的FWI在ATS的接口字节TB(1)中。例如，当FWI=0时，FWT约302 us；FWI=7时，FWT约39 ms。

PCD和PICC应遵循以下规则：

- 除WUPA、SELECT、ANTICOLLISION、RATS和WUPB命令外，PCD等待PICC响应的时间至少应为FWT + Delta_FWT。如果在此时间内没有收到PICC的响应，则应认为发生了超时错误。Delta_FWT的取值见附录A
- 除WUPA、SELECT、ANTICOLLISION、RATS和WUPB命令外，PICC应在PCD命令结束后的FWT时间内发起响应
- PCD应支持FWT小于或等于FWT_MAX的PICC，FWT_MAX的取值见附录A
- PICC的FWT最大值应为FWT_MAX

对于Type A的RATS命令，PICC应在激活帧等待时间（FWT_ACTIVATION）内开始响应。FWT_ACTIVATION的取值见附录A。

对于Type B的WUPB命令，PICC应在FWT_ATQB时间内开始响应。FWT_ATQB的取值见附录A。

**7.2.1.4 t_nn**

t_nn是PICC在发送响应前不应产生任何可察觉扰动的最小时间周期。

对于Type A，t_nn,min被定义为FDT_A,PICC - (FDT_A,PICC,MIN - 128/f_c)和t_nn两者中的最小值。

对于Type B，t_nn,min被定义为TR0 - TR0_MIN和t_nn两者中的最小值。

t_nn的取值见附录A。

#### 7.2.2 从PICC到PCD的帧延迟时间

从PICC响应结束到PCD新命令开始之间的时间间隔，定义为从PICC到PCD的帧延迟时间（FDT_PCD）。

**7.2.2.1 FDT_A,PCD**

对于Type A，FDT_A,PCD是从PICC传输的最后一个调制信号开始，到PCD下一个命令的SoF中低电平的开始为止的时间间隔。

**7.2.2.2 FDT_B,PCD**

对于Type B，FDT_B,PCD是从PICC传输的EoS开始起，到PCD传输的SoS开始为止的时间间隔。

**7.2.2.3 FDT_PCD,MIN**

FDT_PCD,MIN是从PICC响应结束到PCD发送一个新命令的开始，PCD应等待的最少时间（除了PICC在RATS和ATTRIB命令的响应中指明需要保护时间SFGT）。FDT_PCD,MIN对于Type A和Type B是通用的，定义为FDT_A,PCD和FDT_B,PCD的最小值。FDT_PCD,MIN的取值见附录A。

PICC响应结束之后，PCD应至少等待FDT_PCD,MIN时间方可发送新的命令；PICC响应结束之后，PICC应能在FDT_PCD,MIN时间后接收新的PCD命令的开始。

**7.2.2.4 SFGT**

对于Type A，SFGT是PICC在发送完ATS后到准备好接收下一个命令之前所需要的保护时间；对于Type B，SFGT是PICC在发送完ATTRIB响应后到准备好接收下一个命令之前所需要的保护时间。

使用下列公式计算SFGT：

```
SFGT = (256 x 16 / f_c) x 2^SFGI
```

其中，SFGI的范围是1到14。如果PICC返回的SFGI为零或没有返回，则不需要SFGT而只使用FDT_PCD,MIN。

PCD和PICC应遵循以下规则：

- 如果PICC返回非零的SFGI，在PICC发送ATS（Type A）或ATTRIB响应（Type B）后，PCD应至少等待SFGT + Delta_SFGT时间，再发送下一条命令
- 如果PICC返回非零的SFGI，在PICC发送ATS（Type A）或ATTRIB响应（Type B）后，PICC应能接收在SFGT时间后的PCD新命令的开始
- 如果PICC返回的SFGI为0或者没有返回SFGI，PCD应至少等待FDT_PCD,MIN时间，再发送新的命令

#### 7.2.3 小结

帧延迟时间（FDT）的最小值和最大值：

| FDT | 最小值 | 最大值 |
|-----|--------|--------|
| FDT_A,PCD | FDT_PCD,MIN | N/A |
| FDT_A,PICC | FDT_A,PICC (n=9) | WUPA/ANTICOLLISION/SELECT: FDT_A,PICC (n=9); RATS: FWT_ACTIVATION; 其它Type A命令: FWT |
| FDT_B,PCD | FDT_PCD,MIN | N/A |
| FDT_B,PICC | TR0_MIN + TR1_MIN | ATQB: FWT_ATQB; 其它Type B命令: FWT |

## 8 Type A - 命令与响应

本章说明了在轮询、冲突检测、激活和移出过程中PCD可用的Type A命令。

### 8.1 Type A - 命令集

| PCD命令 | PICC响应 |
|---------|---------|
| WUPA | ATQA |
| ANTICOLLISION CL1 | UID CL1 |
| ANTICOLLISION CL2 | UID CL2 |
| ANTICOLLISION CL3 | UID CL3 |
| SELECT CL1 | SAK |
| SELECT CL2 | SAK |
| SELECT CL3 | SAK |
| HLTA | -- |
| RATS | ATS |

**8.1.1.1** PCD应将任何以有效帧传输（无传输错误）但编码规则与本部分不兼容的PICC响应视为协议错误。

**8.1.1.2** PICC应将任何以有效帧传输（无传输错误）但编码规则与本部分不兼容的PCD命令视为协议错误。

### 8.2 Type A - CRC_A

在表5中列出的部分命令使用CRC进行差错校验。CRC_A是用来对k个数据位的数据进行差错校验的，这k个数据位是由命令内所有数据位组成。由于所有使用CRC_A的命令以字节编码，因此k是8的整数倍。

CRC_A1是最低有效字节，CRC_A2是最高有效字节。

**8.2.1.1** 当标准帧中包含CRC_A时，CRC_A应插入到帧中数据位的最后一个奇偶校验位之后。每个CRC_A字节后应跟随一个奇偶校验位。短帧不需要CRC_A。

**8.2.1.2** CRC_A如ISO/IEC 13239中定义，但其寄存器初始值应为`6363`并且计算后寄存器值不应取反。

### 8.3 WUPA

WUPA命令用于PCD检测工作场内的Type A PICC。

#### 8.3.1 WUPA命令

WUPA命令采用短帧格式传输，编码格式：

| b7 | b6 | b5 | b4 | b3 | b2 | b1 | 说明 |
|----|----|----|----|----|----|----|------|
| 1 | 0 | 1 | 0 | 0 | 1 | 0 | WUPA |

即`52`。

#### 8.3.2 WUPA响应（ATQA）

ATQA为两字节长度，采用不包含CRC_A字节的标准帧传输。

**ATQA Byte 1编码：**

| b8 b7-b6 | b5 | b4-b1 | 说明 |
|----------|-----|-------|------|
| 0 0 | 0 | -- | UID长度：1级（4字节） |
| 0 1 | 0 | -- | UID长度：2级（7字节） |
| 1 0 | 0 | -- | UID长度：3级（10字节） |
| 1 1 | -- | -- | 禁止 |
| -- | -- | 位帧防冲突 | b5-b1中仅一位为1 |

**ATQA Byte 2编码：**

| b8-b5 | b4-b1 | 说明 |
|-------|-------|------|
| 0000 | x x x x | b8-b5预留；b4-b1任意值 |

**8.3.2.1** PCD应忽略PICC返回的ATQA中Byte 2的最低有效半字节（b4-b1）。

**8.3.2.2** PCD应能成功恢复长度为4、7或者10字节的UID。

**8.3.2.3** PICC应拥有一个长度为4、7或者10字节的UID。UID应为固定值或为PICC动态生成的随机数。

**8.3.2.4** 随机UID应只在POWER-OFF状态转换到IDLE状态时生成。

**8.3.2.5** 随机UID的长度应为4个字节。

### 8.4 ANTICOLLISION

ANTICOLLISION命令用于获得一张Type A PICC完整的UID，并检测工作场内是否存在多张Type A PICC。

#### 8.4.1 ANTICOLLISION命令

ANTICOLLISION命令采用不含CRC_A字节的标准帧传输：

| Byte 1 | Byte 2 |
|--------|--------|
| SEL | `20` |

SEL编码：

| 值 | 说明 |
|----|------|
| `93` | 防冲突串联级别1 |
| `95` | 防冲突串联级别2 |
| `97` | 防冲突串联级别3 |

#### 8.4.2 ANTICOLLISION响应（UID CLn）

响应信息的长度固定为5字节，采用无CRC_A的标准帧传输：

| SEL | UID长度 | 响应（UID CLn） |
|-----|---------|----------------|
| `93` | 4 | uid0 uid1 uid2 uid3 BCC |
| `93` | >4 | CT uid0 uid1 uid2 BCC |
| `95` | 7 | uid3 uid4 uid5 uid6 BCC |
| `95` | >7 | CT uid3 uid4 uid5 BCC |
| `97` | 10 | uid6 uid7 uid8 uid9 BCC |

说明：

- CT是值为`88`的串联标签。1级UID的uid0和2级UID的uid3的值不能是`88`
- BCC是UID CLn的校验字节，为前4个字节的异或值
- uid_n是UID的第n个字节，其中uid0是最高有效字节

**8.4.2.1** PCD应校验UID各串联级别的BCC。PCD应把BCC错误视为传输错误。

### 8.5 SELECT

SELECT命令通过使用Type A PICC的UID来选择该PICC。

#### 8.5.1 SELECT命令

SELECT命令采用带有CRC_A的标准帧传输：

| Byte 1 | Byte 2 | Byte 3-7 |
|--------|--------|----------|
| SEL | `70` | UID CLn |

SEL编码：

| 值 | 说明 |
|----|------|
| `93` | 选择串联级别1 |
| `95` | 选择串联级别2 |
| `97` | 选择串联级别3 |

#### 8.5.2 SELECT确认响应（SAK）

SAK长度为1字节，使用带有CRC_A的标准帧传输：

| b8-b7 | b6 | b5-b4 | b3 | b2-b1 | 说明 |
|-------|-----|-------|-----|-------|------|
| x x | x | x x | x | x x | b6=1: PICC遵循JR/T 0025.8第8章; b3=1: UID不完整 |

**8.5.2.1** PCD应支持遵循JR/T 0025.8第8章的PICC。

**8.5.2.2** 当UID是完整的（b3=0），PICC应通过设置SAK的b6=1向PCD指出自己遵循JR/T 0025.8。

**8.5.2.3** 对于b3=1，PCD应忽略SAK中的任何其它位的值。对于b3=0，PCD应解释b6，并忽略SAK中的剩余的其它位的值。

### 8.6 HLTA

HLTA命令用于使处于轮询和移出过程中的PICC返回IDLE状态。

#### 8.6.1 HLTA命令

HLTA命令包含两个字节，采用带有CRC_A的标准帧传输：

| Byte 1 | Byte 2 |
|--------|--------|
| `50` | `00` |

#### 8.6.2 HLTA响应

PICC对HLTA命令不做任何响应，PCD总是假设PICC已经确认收到HLTA命令。

### 8.7 选择应答请求（RATS）

PCD在协议激活过程中使用RATS命令和PICC协商通讯的最大帧长度（FSD和FSC）、帧等待时间（FWT）和启动帧保护时间（SFGT）。

#### 8.7.1 RATS命令

RATS命令使用带有CRC_A的标准帧进行传输：

| Byte 1 | Byte 2 |
|--------|--------|
| `E0` | PARAM |

PARAM格式：

| b8-b5 | b4-b1 | 说明 |
|-------|-------|------|
| FSDI | CID | FSDI编码FSD; CID为卡标识符 |

FSDI到FSD的转换：

| FSDI | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` | `8` | `9`-`F` |
|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|---------|
| FSD(bytes) | 16 | 24 | 32 | 40 | 48 | 64 | 96 | 128 | 256 | 预留 |

**8.7.1.1** PCD应设置FSDI为FSDI_MIN。FSDI_MIN的取值见附录A。

**8.7.1.2** 当接收到的FSDI的值为`9`-`F`时，PICC应按照FSDI为`8`处理。

**8.7.1.3** PCD应不使用CID，设置b1-b4的值为`0000`。

**8.7.1.4** PICC应接受CID值为0-14的RATS命令。PICC可忽略RATS中的CID值，并在TC(1)中指明不支持CID。

#### 8.7.2 RATS响应（ATS）

PICC使用ATS响应RATS命令。ATS使用带有CRC_A的标准帧进行传输。

ATS结构：

| Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 - 6+k-1 |
|--------|--------|--------|--------|--------|-----------------|
| TL | T0 | TA(1) | TB(1) | TC(1) | T1...Tk |

**8.7.2.1 长度字节TL**

TL是必备的，它规定了ATS（包括TL自身）的长度，不包括两个CRC_A字节。

- **8.7.2.1.1** ATS的第一个字节TL指定ATS（包括TL）的长度。
- **8.7.2.1.2** PCD应能支持PICC返回TL值不大于20的ATS。
- **8.7.2.1.3** TL值不应大于20。

**8.7.2.2 格式字节T0**

T0编码格式：

| b8 | b7 | b6 | b5 | b4-b1 | 说明 |
|----|----|----|-----|-------|------|
| 0 | x | x | x | FSCI | b7=1: TC(1)被传输; b6=1: TB(1)被传输; b5=1: TA(1)被传输 |

FSCI到FSC的转换：

| FSCI | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` | `8` | `9`-`F` |
|------|-----|-----|-----|-----|-----|-----|-----|-----|-----|---------|
| FSC(bytes) | 16 | 24 | 32 | 40 | 48 | 64 | 96 | 128 | 256 | 预留 |

缺省FSCI值为2，即FSC为32字节。

- **8.7.2.2.1** PICC应设置FSCI大于或等于FSCI_MIN，FSCI最大值是8。
- **8.7.2.2.2** 当FSCI的值为`9`-`F`时，PCD应按照FSCI为`8`处理。
- **8.7.2.2.3** PCD应支持PICC返回包含T0、TA(1)、TB(1)和TC(1)的ATS。如果ATS缺少其中一个或多个，则PCD使用本条指定的缺省值。
- **8.7.2.2.4** TA(1)、TB(1)和TC(1)应包含在ATS中，并在T0中指示。

**8.7.2.3 接口字节TA(1)**

TA(1)传送了PICC支持的位速率能力信息。b7-b5编码从PICC到PCD的位速率能力（D_PICC->PCD），缺省值为(000)b（D=1）。b3-b1编码从PCD到PICC的位速率能力（D_PCD->PICC），缺省值为(000)b（D=1）。

| 位 | 说明 |
|----|------|
| b8 | b8=1: 仅支持两个方向上相同的位速率除数D; b8=0: 支持每个方向上不同的位速率除数 |
| b7 | b7=1: 支持D_PICC->PCD = 8 |
| b6 | b6=1: 支持D_PICC->PCD = 4 |
| b5 | b5=1: 支持D_PICC->PCD = 2 |
| b4 | 预留 |
| b3 | b3=1: 支持D_PCD->PICC = 8 |
| b2 | b2=1: 支持D_PCD->PICC = 4 |
| b1 | b1=1: 支持D_PCD->PICC = 2 |

- **8.7.2.3.1** PCD应支持双向的106 kbits/s的位速率。
- **8.7.2.3.2** PICC应设置TA(1)的b1-b3、b5-b7为0，即PICC仅支持两个方向都采用106 kbits/s的位速率。

**8.7.2.4 接口字节TB(1)**

TB(1)传送了定义帧等待时间（FWT）和启动帧保护时间（SFGT）的信息：

| b8-b5 | b4-b1 | 说明 |
|-------|-------|------|
| FWI | SFGI | FWI编码FWT; SFGI编码SFGT |

FWI缺省值为4，即FWT的值为4.8 ms。SFGI缺省值为0。

- **8.7.2.4.1** PICC应设置FWI不大于FWI_MAX。FWI_MAX的取值见附录A。
- **8.7.2.4.2** PCD应支持SFGI小于或等于SFGI_MAX的PICC。
- **8.7.2.4.3** PICC应设置SFGI小于或等于SFGI_MAX。

**8.7.2.5 接口字节TC(1)**

TC(1)指出PICC是否支持NAD和CID：

| b8-b3 | b2 | b1 | 说明 |
|-------|-----|-----|------|
| 000000 | x | x | b2=1: 支持CID; b1=1: 支持NAD |

- **8.7.2.5.1** PCD应不使用CID和NAD，并应忽略PICC返回TC(1)中的b1-b2的任何值。

**8.7.2.6 历史字节**

历史字节T1-Tk可选，PICC用它来指明一般信息。

- **8.7.2.6.1** PCD应允许PICC发送最多15个历史字节。
- **8.7.2.6.2** PICC发送的历史字节应不多于15个。

## 9 Type B - 命令与响应

本章说明了在轮询、冲突检测、激活和移出过程中PCD可用的Type B命令。命令与响应均按7.1.3所规定的帧进行传输。

### 9.1 Type B - 命令集

所有命令和响应都使用7.1.3定义的包含CRC_B的帧格式进行通讯。

| PCD命令 | PICC响应 |
|---------|---------|
| WUPB | ATQB |
| ATTRIB | Answer to ATTRIB |
| HLTB | `00` |

**9.1.1.1** PCD应将任何以有效帧传输（无传输错误）但编码规则与本部分不兼容的PICC响应视为协议错误。

**9.1.1.2** PICC应将任何以有效帧传输（无传输错误）但编码规则与本部分不兼容的PCD命令视为协议错误。

### 9.2 Type B - CRC_B

所有命令使用CRC进行差错校验。CRC_B1是最低有效字节，CRC_B2是最高有效字节。

**9.2.1.1** 两个CRC_B字节应位于帧中的数据字节之后。

**9.2.1.2** CRC_B如ISO/IEC 13239中定义，寄存器的初始值应为`FFFF`。

### 9.3 WUPB

WUPB命令被PCD用于检测工作场内的Type B PICC。

#### 9.3.1 WUPB命令

WUPB命令格式：

| Byte 1 | Byte 2 | Byte 3 |
|--------|--------|--------|
| `05` | AFI | PARAM |

**9.3.1.1 AFI编码**

应用族识别符（AFI）用于PCD指明选择的应用族。

- **9.3.1.1.1** AFI应设为`00`，表示选择所有应用族。

**9.3.1.2 PARAM编码**

| b8-b6 | b5 | b4-b1 | 说明 |
|-------|-----|-------|------|
| 000 | x | x x x | b5: PCD是否支持扩展的ATQB; b4=1: WUPB; b3-b1: 时间槽个数(N) |

- **9.3.1.3** 时间槽个数（N）应一直设为(000)b，以强制所有的PICC在第一时间槽以ATQB响应。
- **9.3.1.4** PCD应设置b5=(0)b（表示不支持扩展的ATQB）。当对一个b5=0的WUPB命令进行响应时，PICC不应在其ATQB响应中包含ATQB扩展字节。

#### 9.3.2 WUPB响应（ATQB）

ATQB格式：

| Byte 1 | Byte 2-5 | Byte 6-9 | Byte 10-13 |
|--------|----------|----------|------------|
| `50` | PUPI | Application Data | Protocol Info |

ATQB的第13字节是可选字节。如果它没有被使用，ATQB也需由13个字节组成。

**9.3.2.1 PUPI（伪唯一PICC标识符）**

- **9.3.2.1.1** PUPI长度应为4字节，PUPI应为固定值或为PICC动态生成的随机数。
- **9.3.2.1.2** 随机产生的PUPI只应在PICC从POWER-OFF状态向IDLE状态转换时生成。

**9.3.2.2 Application Data（应用数据）**

- **9.3.2.2.1** PCD应当忽略任何PICC返回的应用数据的值。

**9.3.2.3 Protocol Info（协议信息）**

协议信息格式：

| Byte 1 | Byte 2 | Byte 3 | Byte 4(可选) |
|--------|--------|--------|-------------|
| Bit_Rate_Capability (8 bits) | Max_Frame_Size (4 bits) + Protocol_Type (4 bits) | FWI (4 bits) + ADC (2 bits) + FO (2 bits) | SFGI (4 bits) + RFU (4 bits) |

**9.3.2.3.1 Bit_Rate_Capability（位速率能力）**

| 位 | 说明 |
|----|------|
| b8 | b8=1: 在两个传输方向上只支持同样的位速率除数 |
| b7 | b7=1: D_PICC->PCD = 8 |
| b6 | b6=1: D_PICC->PCD = 4 |
| b5 | b5=1: D_PICC->PCD = 2 |
| b4 | 预留 |
| b3 | b3=1: D_PCD->PICC = 8 |
| b2 | b2=1: D_PCD->PICC = 4 |
| b1 | b1=1: D_PCD->PICC = 2 |

- **9.3.2.3.1.1** PCD应在两个方向上支持106 kbits/s的位速率。
- **9.3.2.3.1.2** PICC应分别设置b7-b5位、b3-b1位的值为(000)b，即PICC仅支持两个方向都采用106 kbits/s的位速率。

**9.3.2.3.2 Max_Frame_Size（最大帧长度）**

Max_Frame_Size用于编码最大的帧长度（FSC）：

| Max_Frame_Size | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` | `8` | `9`-`F` |
|----------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|---------|
| FSC(bytes) | 16 | 24 | 32 | 40 | 48 | 64 | 96 | 128 | 256 | 预留 |

- **9.3.2.3.2.1** PICC应设置Max_Frame_Size的值大于等于FSCI_MIN，最大值为8。
- **9.3.2.3.2.2** 如果接收到的Max_Frame_Size值为`9`-`F`，则PCD应按照Max_Frame_Size=`8`处理。

**9.3.2.3.3 Protocol_Type（协议类型）**

| b4 | b3-b2 | b1 | 说明 |
|----|-------|-----|------|
| 0 | TR2最小值 | 协议类型 | b1=1: PICC遵循JR/T 0025.8第8章 |

TR2最小值编码：

| b3 | b2 | 值 |
|----|-----|------|
| 0 | 0 | 1792/f_c (约134 us) |
| 0 | 1 | 3328/f_c (约250 us) |
| 1 | 0 | 5376/f_c (约403 us) |
| 1 | 1 | 9472/f_c (约710 us) |

- **9.3.2.3.3.1** PCD应支持声明遵循JR/T 0025.8第8章的PICC。
- **9.3.2.3.3.2** PICC应声明它支持JR/T 0025.8第8章，即Protocol_Type的b1=1。
- **9.3.2.3.3.3** PCD应当忽略所有由PICC返回的Protocol_Type的b3、b2值，并总是把FDT值作为TR2的最小值。
- **9.3.2.3.3.4** PICC应设置Protocol_Type的b3、b2为(00)b。

**9.3.2.3.4 FWI（帧等待时间整数）**

帧等待时间整数用于定义帧等待时间（FWT）。

- **9.3.2.3.4.1** PICC应设置FWI的值小于或等于FWI_MAX。FWI_MAX的定义见附录A。

**9.3.2.3.5 ADC（应用数据编码）**

| b4 | b3 | 说明 |
|----|-----|------|
| 0 | x | (0)b: 私有; (1)b: JR/T 0025.8中定义 |

- **9.3.2.3.5.1** PCD应忽略由PICC在ADC中返回的b3的值。

**9.3.2.3.6 FO（帧选项）**

| b2 | b1 | 说明 |
|----|-----|------|
| x | x | b2=1: 支持NAD; b1=1: 支持CID |

- **9.3.2.3.6.1** PCD应不使用CID和NAD，并忽略PICC返回的FO。

**9.3.2.3.7 SFGI（启动帧保护时间整数）**

可选的ATQB扩展字节的最高有效半字节b8-b5用于编码SFGI，PICC使用SFGI定义SFGT。SFGI的缺省值为0。

- **9.3.2.3.7.1** PICC应设置SFGI小于或等于SFGI_MAX。

### 9.4 ATTRIB

PCD发送的ATTRIB命令包含了选择PICC所需的信息。PICC在收到一条有效的ATTRIB命令并发送ATTRIB响应后，PICC仅应按第13章的规定进行响应。

#### 9.4.1 ATTRIB命令

ATTRIB命令格式：

| Byte 1 | Byte 2-5 | Byte 6 | Byte 7 | Byte 8 | Byte 9 | Byte 10-(10+k-1) |
|--------|----------|--------|--------|--------|--------|-----------------|
| `1D` | PUPI | Param 1 | Param 2 | Param 3 | Param 4 | 上层信息域 |

**9.4.1.1 PUPI**

Byte2-Byte5是PICC在ATQB中发送的PUPI值。

- **9.4.1.1.1** PCD发送的ATTRIB命令中的PUPI，应使用PICC返回的有效ATQB中的PUPI。
- **9.4.1.1.2** PICC应识别其自身的PUPI，并且仅响应包含自身PUPI的有效ATTRIB命令。

**9.4.1.2 Param 1编码**

| b8-b7 | b6-b5 | b4-b3 | b2-b1 | 说明 |
|-------|-------|-------|-------|------|
| x x | x x | x x | 0 0 | b8-b7: TR0最小值; b6-b5: TR1最小值; b4-b3: 禁止SoS/EoS; b2-b1: 预留 |

- **9.4.1.2.1** PCD应设置b8、b7的值为(00)b，表示必须使用TR0的缺省最小值。
- **9.4.1.2.2** PCD应设置b6、b5的值为(00)b，表示必须使用TR1的缺省最小值。
- **9.4.1.2.3** PCD应设置b4、b3的值为(00)b，表示不支持禁止SoS/EoS。

**9.4.1.3 Param 2编码**

| b8-b7 | b6-b5 | b4-b1 | 说明 |
|-------|-------|-------|------|
| x x | x x | x x x x | b8-b7: PICC到PCD的位速率; b6-b5: PCD到PICC的位速率; b4-b1: Max_Frame_Size(FSD) |

FSD与Max_Frame_Size的对应关系同表40（与FSDI到FSD转换相同）。

- **9.4.1.3.1** PCD应设置Max_Frame_Size的值为FSDI_MIN。
- **9.4.1.3.2** 如果PICC接收到的Max_Frame_Size为`9`-`F`，按照Max_Frame_Size=`8`处理。

位速率编码（b8-b7: PICC->PCD; b6-b5: PCD->PICC）：

| 值 | D |
|----|---|
| 00 | 1 |
| 01 | 2 |
| 10 | 4 |
| 11 | 8 |

- **9.4.1.3.3** 如果PCD在ATTRIB命令中请求的位速率与PICC在ATQB响应中要求的位速率一致，则PICC应使用该位速率。

**9.4.1.4 Param 3编码**

| b8 | b7-b5 | b4-b1 | 说明 |
|----|-------|-------|------|
| 0 | 000 | 0001 | PICC遵循JR/T 0025.8第8章 |

- **9.4.1.4.1** PCD应设置最低有效半字节b4-b1为(0001)b，用来响应遵循JR/T 0025.8第8章的PICC。

**9.4.1.5 Param 4编码**

| b8-b5 | b4-b1 | 说明 |
|-------|-------|------|
| 0000 | CID | 预留 + CID |

- **9.4.1.5.1** PCD应不使用CID。Param 4的最低有效半字节b4-b1应设置为(0000)b。
- **9.4.1.5.2** PICC应接受不使用CID的PCD。

**9.4.1.6 Higher layer - INF（上层信息域）**

上层信息域可包含任何能在信息域（INF）中传输的上层命令。

- **9.4.1.6.1** PCD不应在上层信息域中包含上层的命令。在卡片个人化时，PCD可在上层信息域包含上层命令。
- **9.4.1.6.2** 无论ATTRIB命令是否带有上层信息域，PICC都应接受。

#### 9.4.2 ATTRIB响应

ATTRIB响应格式：

| Byte 1 | Byte 2-(2+n-1) |
|--------|----------------|
| MBLI (b8-b5) + CID (b4-b1) | 上层响应域 |

- **9.4.2.1** 当ATTRIB命令中的CID为(0000)b时，ATTRIB响应中的CID值应为(0000)b。

MBLI编码最大缓冲长度：`MBL = FSC x 2^(MBLI-1)`。如果MBLI=0，表示PICC不提供其MBL信息。

- **9.4.2.2** PCD应忽略在MBLI域返回的任何值。
- **9.4.2.3** 在ATTRIB响应中返回的MBLI总为(0000)b。
- **9.4.2.4** PCD应接受一个上层响应域为空的ATTRIB响应。
- **9.4.2.5** 对一个上层信息域为空的ATTRIB命令，PICC应返回一个上层响应域为空的ATTRIB响应。

### 9.5 HLTB

HLTB命令用于将Type B PICC状态设置为HALT状态。

#### 9.5.1 HLTB命令

| Byte 1 | Byte 2-5 |
|--------|----------|
| `50` | PUPI |

HLTB命令中的PUPI是PICC在ATQB中返回的PUPI。

#### 9.5.2 HLTB响应

| Byte 1 |
|--------|
| `00` |

## 10 Type A - PICC状态机

本章规定了Type A PICC状态机的行为。

### 10.1 状态图

以下是对Type A状态机的要求：

- **10.1.1.1** 对任何非PROTOCOL状态，应使用缺省的通讯参数。
- **10.1.1.2** 当检测到传输错误时，PICC应不发送响应。在ACTIVE状态，当PICC检测到传输错误时，可返回(0001)b或(0101)b。
- **10.1.1.3** PICC应只对本部分中规定的命令做出响应。当检测到协议错误时，PICC应不发送响应。
- **10.1.1.4** PICC应不对任何Type B命令做出响应。

### 10.2 Type A PICC的状态

#### 10.2.1 POWER-OFF状态

当处于POWER-OFF状态时，PICC由于缺少载波能量而未上电。当PICC被置于未调制载波中时，它在t时间内进入IDLE状态。当工作场关闭时，PICC在t时间内退回到POWER-OFF状态。

#### 10.2.2 IDLE状态

在IDLE状态，PICC上电并且准备好接收WUPA命令。

- **10.2.2.1** PICC应在接收到一条有效的WUPA命令并且发送其ATQA后进入READY状态。
- **10.2.2.2** 在收到任何Type B命令后，PICC应保持IDLE状态，并能在未调制载波时间t内对一个WUPA命令做出响应。
- **10.2.2.3** PICC应忽略所有其它的命令和错误，并保持IDLE状态。

#### 10.2.3 READY状态

在READY状态，ANTICOLLISION命令用于获得PICC的完整UID。

- **10.2.3.1** 在接收到有效的ANTICOLLISION CL1命令并且发送了其UID CL1后，PICC应保持READY状态。
- **10.2.3.2** 在接收到和其UID CL1匹配的有效SELECT CL1命令并发送了其SAK后，1级UID的PICC应进入ACTIVE状态。PICC应在SAK响应中指明UID是完整的。
- **10.2.3.3** 在接收到和其UID CL1匹配的有效SELECT CL1命令并发送了其SAK后，2级或3级UID的PICC应进入READY'状态。
- **10.2.3.4** 在所有其它的情况，PICC应返回到IDLE状态并不应发送响应至PCD。

#### 10.2.4 READY'状态

READY'状态是一个中间状态，仅2级和3级UID的PICC存在此状态。在READY'状态，UID的串联级别1已被选择。

- **10.2.4.1** 在接收到有效的ANTICOLLISION CL2命令并发送其UID CL2后，PICC应保持READY'状态。
- **10.2.4.2** 在接收到和其UID CL2匹配的有效SELECT CL2命令并发送其SAK后，2级UID的PICC应进入ACTIVE状态。PICC应在其SAK响应中指示UID是完整的。
- **10.2.4.3** 在接收到和其UID CL2匹配的有效SELECT CL2命令并发送其SAK后，3级UID的PICC应进入READY"状态。
- **10.2.4.4** 在其它情况下，PICC应返回到IDLE状态，并不应发送响应至PCD。

#### 10.2.5 READY"状态

READY"状态是一个中间状态，仅3级UID的PICC存在此状态。在READY"状态，UID的串联级别1和2已被选择。

- **10.2.5.1** 在接收到有效的ANTICOLLISION CL3命令并发送其UID CL3后，PICC应保持READY"状态。
- **10.2.5.2** 在接收到和其UID CL3匹配的有效SELECT CL3命令并发送其SAK后，3级UID的PICC应进入ACTIVE状态。PICC应在SAK响应中指明UID是完整的。
- **10.2.5.3** 在其它情况下，PICC应返回IDLE状态，并且不应发送响应至PCD。

#### 10.2.6 ACTIVE状态

在ACTIVE状态，PICC监听RATS命令。

- **10.2.6.1** 在接收到有效的RATS命令并发送其ATS后，PICC应进入PROTOCOL状态。
- **10.2.6.2** 当检测到传输错误时，PICC应进入IDLE状态，并且：不对PCD发送响应，或者发送(0001)b或(0101)b给PCD（之前应有一个SoF）。
- **10.2.6.3** 在其它情况下，PICC应返回IDLE状态，并且不应发送响应至PCD。

#### 10.2.7 PROTOCOL状态

在PROTOCOL状态，PICC监听所有上层的消息。

- **10.2.7.1** PICC应只对第13章定义的有效块做出响应。PICC应忽略所有其它的Type A命令（即WUPA、AC、SELECT、HLTA和RATS）和错误。

## 11 Type B - PICC状态机

本章说明了Type B PICC状态机的行为。

### 11.1 状态图

以下是对状态机的要求：

- **11.1.1.1** 在非ACTIVE状态时，PICC应使用缺省的通讯参数。
- **11.1.1.2** 当检测到传送错误时，PICC应不发送响应。
- **11.1.1.3** PICC应只对本部分中规定的命令做出响应。当检测到协议错误时，PICC应不发送响应。
- **11.1.1.4** PICC应不响应任何Type A命令。

### 11.2 Type B PICC的状态

#### 11.2.1 POWER-OFF状态

当处于POWER-OFF状态时，PICC由于缺少载波能量而未上电。当PICC被置于未调制载波中时，它在t时间内进入IDLE状态。

#### 11.2.2 IDLE状态

在IDLE状态时，PICC上电并准备好接收WUPB命令。

- **11.2.2.1** 在接收到有效WUPB命令并发送其ATQB后，PICC进入READY状态。
- **11.2.2.2** 在接收到任何Type A命令后，PICC应保持IDLE状态并能在未调制载波时间t内对WUPB命令进行响应。
- **11.2.2.3** PICC应忽略所有其它的命令和错误，并保持IDLE状态。

#### 11.2.3 READY状态

在READY状态，PICC识别ATTRIB命令。

- **11.2.3.1** 如果接收到的有效ATTRIB命令中的PUPI与PICC的PUPI相匹配，则PICC在发送了其ATTRIB响应后应进入ACTIVE状态。
- **11.2.3.2** 如果接收到的ATTRIB命令中的PUPI与PICC的PUPI不匹配，PICC应该保持READY状态，不发送任何响应。
- **11.2.3.3** 在接收到有效的WUPB命令并发送了其ATQB后，PICC应保持READY状态。
- **11.2.3.4** 在接收到有效的HLTB命令并发送了其HLTB响应后，PICC应进入到HALT状态。
- **11.2.3.5** 在接收到任何Type A命令后，PICC应保持READY状态或回退到IDLE状态，并应能在未调制载波时间t内对WUPB命令进行响应。
- **11.2.3.6** PICC应忽略所有其它命令和错误，并保持READY状态。

#### 11.2.4 ACTIVE状态

在ACTIVE状态，PICC已进入了上层模式。

- **11.2.4.1** 在ACTIVE状态，PICC应只对在13章定义的有效块做出响应，并应忽略所有的Type B命令（即WUPB、HLTB和ATTRIB）和错误。

#### 11.2.5 HALT状态

在HALT状态，PICC仅响应WUPB命令。

- **11.2.5.1** 在收到有效的WUPB命令并发送其ATQB后，PICC应进入READY状态。
- **11.2.5.2** PICC应忽略所有其它的Type B命令和错误，并保持HALT状态。
- **11.2.5.3** 在收到WUPA命令后，具有固定PUPI的PICC应保持HALT状态或回退到IDLE状态并应能在未调制载波时间t内对WUPB命令进行响应。
- **11.2.5.4** 在接收到WUPA命令后，具有随机PUPI的PICC应保持HALT状态。

## 12 PCD处理

本章详细说明在PCD中执行的功能，包括：轮询、冲突检测、激活和移出过程。用于处理交易的传输协议在第13章中详细说明，实际的交易处理属于应用层，超出了本部分的范畴。

本章将PCD视为终端的一个外围设备，终端包含主循环和不同的应用。

### 12.1 主循环

#### 12.1.1 主循环 - 描述

终端和PCD处理如下：

1. 为了检测在工作场中的PICC，PCD轮询其支持的不同通讯信号接口（Type A和Type B是强制要求的，其它技术可选）。轮询过程在12.2条中详细说明
2. 在冲突检测过程中，PCD确保工作场中仅有单张PICC。如果收到多张PICC的响应，则PCD向终端报告一个冲突，复位工作场并重新开始轮询。冲突检测过程在12.3条中详细说明
3. 如果工作场中仅有一张PICC，则PCD激活该PICC。激活过程在12.4条中详细说明
4. 在PICC被激活之后，PCD使用第13章定义的半双工传输协议，终端应用执行交易
5. 当交易完成后，PCD等待至PICC移出工作场。移出过程在12.5条详细说明。当PICC从工作场移出后，PCD复位工作场并等待未调制载波时间t_PAUSE（可选），然后重新开始轮询和冲突检测（可选）

#### 12.1.2 主循环 - 要求

- **12.1.2.1** PCD在通讯会话期间应该只有一种技术处于激活状态。除了在12.1.2.2描述的条件下，PCD不应混用不同的技术。
- **12.1.2.2** PCD应只在轮询期间从一种技术变为另一种。
- **12.1.2.3** PCD应使用不同技术交替轮询。一旦在冲突检测过程期间检测到唯一的PICC，PCD应激活PICC以初始化交易处理。在交易处理过程中，PCD不应发起与其它PICC的通讯。当交易完成后，PCD应继续执行移出过程（除了发生不可恢复错误的情况，见13.3.5.9）。

### 12.2 轮询

在轮询期间，PCD发送轮询命令直至收到一个响应。在一个轮询周期内，PCD将发送所有支持技术的轮询命令。PCD通过发送WUPA和WUPB命令来轮询Type A和Type B。

- **12.2.1.1** PCD应轮询Type A和Type B。
- **12.2.1.2** PCD应为每一种支持的技术分配一个轮询标志并初始化为0。
- **12.2.1.3** PCD应检查轮询标志TYPE_A的值。如果TYPE_A不为0，PCD应结束轮询过程，进入冲突检测过程。如果TYPE_A为0，PCD应在发送WUPA命令之前等待未调制载波时间t。如果PCD收到WUPA命令的任何响应（不管正确与否），PCD应设置TYPE_A为1，并应发送HLTA命令将PICC置回IDLE状态。
- **12.2.1.4** PCD应检查轮询标志TYPE_B的值。如果TYPE_B不为0，PCD应结束轮询过程，进入冲突检测过程。如果TYPE_B为0，PCD应在发送WUPB命令之前等待未调制载波时间t。如果PCD收到WUPB命令的任何响应（不管正确与否），PCD应设置TYPE_B为1。

### 12.3 冲突检测

本条详细说明PCD如何确保在工作场内只有一张PICC。

- **12.3.1.1** PCD应检查轮询标志。如果有多个轮询标志设置为1，则PCD应向终端报告一个冲突、复位工作场并返回轮询过程。如果仅有一个轮询标志设置为1，PCD应继续步骤12.3.1.2。
- **12.3.1.2** 如果TYPE_A设置为1，则PCD应进入Type A冲突检测过程。如果TYPE_B设置为1，则PCD应进入Type B冲突检测过程。

#### 12.3.2 Type A冲突检测

当Type A PICC使用曼彻斯特编码同步响应一个WUPA命令时，PCD应能检测Type A PICC在比特级的冲突。

- **12.3.2.1** PCD应在发送WUPA命令之前等待未调制载波时间t。如果PCD在WUPA命令的响应中检测到一个传输错误，则它应继续步骤12.3.2.8。否则，PCD应继续步骤12.3.2.2。
- **12.3.2.2** PCD应发送一个ANTICOLLISION命令（SEL=`93`）。如果检测到传输错误，继续12.3.2.8。否则继续12.3.2.3。
- **12.3.2.3** 如果ATQA表明一个1级UID，则PCD检索到完整的UID。PCD应通过发送SELECT命令（SEL=`93`, UID CL1）将PICC置为ACTIVE状态，并进入Type A激活过程。
- **12.3.2.4** 如果ATQA表明2级或3级UID，则PCD应先发送SELECT命令（SEL=`93`，UID CL1）选择串联级别1，再发送ANTICOLLISION命令（SEL=`95`）处理串联级别2。
- **12.3.2.5** 如果ATQA表明2级UID，则PCD检索到完整的UID。PCD应通过发送SELECT命令（SEL=`95`, UID CL2）将PICC置为ACTIVE状态。
- **12.3.2.6** 如果ATQA表明3级UID，则PCD应先通过SELECT命令（SEL=`95`, UID CL2）选择串联级别2，再发送ANTICOLLISION命令（SEL=`97`）处理串联级别3。
- **12.3.2.7** PCD检索到完整的3级UID后，应通过发送SELECT命令（SEL=`97`，UID CL3）将PICC置为ACTIVE状态。
- **12.3.2.8** PCD应向终端报告一个冲突、复位工作场并返回轮询过程。

#### 12.3.3 Type B冲突检测

Type B PICC不同步响应WUPB命令。PCD将执行WUPB命令（N=1），强迫所有Type B PICC在首个时间槽响应。

- **12.3.3.1** PCD应在发送WUPB命令之前等待未调制载波时间t。如果PCD在WUPB命令的响应中检测到一个传输错误，则PCD应向终端报告一个冲突、复位工作场并返回轮询过程。否则，PCD应进入Type B激活过程。

### 12.4 激活

#### 12.4.1 Type A激活

- **12.4.1.1** PCD应发送一个RATS命令将PICC从ACTIVE状态变为PROTOCOL状态。
- **12.4.1.2** 在发送RATS并收到有效的ATS后，PCD应进入交易处理过程。

#### 12.4.2 Type B激活

- **12.4.2.1** PCD应发送一个ATTRIB命令将PICC从READY状态变为ACTIVE状态。
- **12.4.2.2** 在PCD发送ATTRIB命令并收到有效的ATTRIB响应后，PCD应进入交易处理过程。

### 12.5 移出

**Type A移出过程：**

- **12.5.1.1** PCD应复位工作场，并且等待未调制载波时间t。
- **12.5.1.2** PCD应通过发送WUPA命令轮询一张Type A PICC。如果PCD收到任何响应，则继续步骤12.5.1.3；如果未收到响应，则继续步骤12.5.1.4。
- **12.5.1.3** PCD应发送一个HLTA命令将PICC置回IDLE状态。发送HLTA命令后，PCD在继续步骤12.5.1.2之前应等待未调制载波时间t。
- **12.5.1.4** PCD应至多再发送两个WUPA命令。如果PCD收到任何响应，则继续步骤12.5.1.3；如果没有收到第三个WUPA命令的响应，PCD应向终端报告一个超时错误，并且终止移出过程。

**Type B移出过程：**

- **12.5.1.5** PCD应复位工作场，并且等待未调制载波时间t。
- **12.5.1.6** PCD应通过发送WUPB命令轮询一张Type B PICC。如果PCD收到任何响应，则继续步骤12.5.1.7；如果未收到响应，则继续步骤12.5.1.8。
- **12.5.1.7** PCD应等待未调制载波时间t，再继续步骤12.5.1.6。
- **12.5.1.8** PCD应至多再发送两个WUPB命令。如果PCD收到任何响应，则继续步骤12.5.1.7；如果没有收到第三个WUPB命令的响应，PCD应向终端报告一个超时错误，并且终止移出过程。

### 12.6 异常处理

- **12.6.1.1** 在激活过程中，如果检测到传输错误的响应，并且以下条件全部成立，PCD应向终端报告传输错误、复位工作场并且返回轮询过程：
  - 响应封装在至少4个字符长的帧内
  - 响应封装在没有多余位的一个帧内（即数据位数是8的整数倍）
  - 响应包含一个CRC并且CRC是错误的，或者响应封装在一个存在奇偶校验错的帧内

- **12.6.1.2** 如果检测到协议错误（除了在轮询和移出过程中），PCD应向终端报告协议错误、复位工作场并且返回轮询过程。

- **12.6.1.3** 如果检测到超时错误（除了在轮询和移出过程中），PCD应至多重新发送命令两次。如果在第三次尝试不能收到有效响应，PCD应向终端报告一个超时错误、复位工作场并且返回轮询过程。

## 13 半双工块传输协议

本章定义了高级数据传输协议。在本章中定义的半双工块传输协议对Type A和Type B是通用的。本章中定义的块作为帧中数据字节进行传输（如第7章的定义）。

### 13.1 块格式

块格式由一个头域（必备）、一个信息域（可选）和一个尾域（必备）组成。

| 头域 | 信息域 | 尾域 |
|------|--------|------|
| PCB (1 byte) | [INF] | EDC (2 bytes) |

#### 13.1.1 块长度

- **13.1.1.1** PCD发送的块的总长度应小于或等于FSC（FSC在协议安装时由PICC指定）。
- **13.1.1.2** PICC发送的块的总长度应小于或等于FSD（FSD在协议安装时由PCD指定）。
- **13.1.1.3** PCD应能接受长度小于或等于FSD个字节的块。字节数超过FSD的块应被PCD视为协议错误块。
- **13.1.1.4** PICC应能接受长度小于或等于FSC个字节的块。字节数超过FSC的块应被PICC视为协议错误块。

#### 13.1.2 头域

头域是必备的，包含协议控制字节（PCB）。协议定义了三种基本的传输块类型：

- **I块**：用于应用层的信息传送
- **R块**：用于传送肯定或否定的确认。R块不包含INF域
- **S块**：用于在PCD和PICC之间交换控制信息
  - WTX（等待时间延迟）：包含1字节长的INF域
  - DESELECT：不包含INF域（本部分未使用）

**I块的PCB编码：**

| b8-b7 | b6 | b5 | b4 | b3 | b2 | b1 | 说明 |
|-------|-----|-----|-----|-----|-----|-----|------|
| 0 0 | 0(预留) | x(链接位) | 0(CID) | 0(NAD) | 1(固定) | x(块编号) | I块 |

**R块的PCB编码：**

| b8-b7 | b6 | b5 | b4 | b3 | b2 | b1 | 说明 |
|-------|-----|-----|-----|-----|-----|-----|------|
| 1 0 | 1(固定) | x | 0(CID) | 0(固定) | 1(预留) | x(块序号) | b5=0: ACK; b5=1: NAK |

**S(WTX)块的PCB编码：**

| b8-b7 | b6-b5 | b4 | b3 | b2 | b1 | 说明 |
|-------|-------|-----|-----|-----|-----|------|
| 1 1 | 1 1 | 0(CID) | 0(固定) | 1(预留) | 0(预留) | S块 WTX |

#### 13.1.3 信息域（INF）

信息域是可选的。当出现在I块中时，信息域传送的是应用数据；当出现在S块中时，它传送的是非应用数据和状态信息。

#### 13.1.4 尾域

尾域包含传输块的错误校验码（EDC）。对于Type A PICC，EDC为CRC_A；对于Type B PICC，EDC为CRC_B。

#### 13.1.5 协议错误

- **13.1.5.1** 如果接收到有效帧中的块，其编码不符合本部分规定（例如，PCB不符合本部分规定），则应视为一个协议错误。

### 13.2 帧等待时间延迟

如果PICC需要比FWT更长的时间来处理接收到的块，应发送一个S(WTX)请求等待时间延迟。

S(WTX)请求的信息域编码：

| b8-b7 | b6-b1 | 说明 |
|-------|-------|------|
| 功率水平指示 | WTXM | WTXM范围1-59 |

#### 13.2.1 功率水平指示

- **13.2.1.1** 不使用功率水平指示。b8、b7应置为(00)b。

#### 13.2.2 WTXM

PCD通过发送S(WTX)响应确认PICC的S(WTX)请求。FWT_TEMP按以下公式计算：

```
FWT_TEMP = FWT x WTXM
```

PICC请求的FWT_TEMP时间从PCD发送S(WTX)响应之后开始。

- **13.2.2.1** PCD应接受一个WTXM取值范围在1-59的S(WTX)。WTXM值为0时PCD应采取异常处理（协议错误）。WTXM取值60-63时应被当做59处理。
- **13.2.2.2** PICC应将WTXM编码为1-59。
- **13.2.2.3** PCD应支持帧等待时间延迟小于或等于FWT_MAX（即FWT_TEMP <= FWT_MAX）。
- **13.2.2.4** PICC应对WTXM进行编码使FWT_TEMP小于或等于FWT_MAX。
- **13.2.2.5** PCD应在S(WTX)响应中使用与S(WTX)请求中相同的WTXM。
- **13.2.2.6** S(WTX)响应中的WTXM值与S(WTX)请求中的WTXM值不同时，PICC应视为协议错误。
- **13.2.2.7** 在发送S(WTX)响应块之后，PCD持续时间FWT_TEMP + (Delta_FWT x WTXM)等待接收PICC发送的块。如果PCD在此时间内没有接收到PICC发送的块，则PCD应采取异常处理（超时错误）。
- **13.2.2.8** 在接收到PCD发送的S(WTX)响应块之后，PICC应在时间FWT_TEMP内开始发送下一个块。

### 13.3 协议操作

#### 13.3.1 通用规则

- **13.3.1.1** 在发送一个块之后，PCD应切换至接收模式，在转回传输模式之前等待接收块。
- **13.3.1.2** 在PICC激活之后，PICC应等待由PCD发送的块。
- **13.3.1.3** 在当前的命令/响应对已经完成或帧等待时间已经超限之前，PCD不应初始化一个新的命令/响应对。
- **13.3.1.4** 只有在接收到PCD发送的一个有效块之后，PICC才能发送块。在响应之后，PICC应返回到接收模式。

#### 13.3.2 链接

当需要传送的数据不适合放在由FSC或FSD各自定义的单个数据块中时，链接功能允许PCD或PICC将信息拆分成若干块传送。

- **13.3.2.1** 块的链接由I块中PCB的链接位控制。每个设置链接位的I块必须用R(ACK)块确认。
- **13.3.2.2** 当PCD发送一组链接的I块，每个指示了链接的块的大小应等于FSC。

#### 13.3.3 块编号规则

- **13.3.3.1** 对于当前被激活的PICC，PCD块编号应初始化为0。
- **13.3.3.2** 在激活时，PICC块编号应初始化为1。
- **13.3.3.3** 当接收到一个块编号与当前块编号相等的正确的I块或正确的R(ACK)块时，PCD在发送任意一个块之前，为当前PICC反转当前块编号。
- **13.3.3.4** 当接收到一个I块，PICC应在接收I块之后立即反转它的块编号。
- **13.3.3.5** 当接收到一个块编号不等于目前的PICC的块编号的R(ACK)块时，PICC应在接收R(ACK)块之后立即反转它的块编号。

#### 13.3.4 块处理规则

- **13.3.4.1** 第一个块应由PCD发送。
- **13.3.4.2** S(WTX)块只能成对使用。一个S(WTX)请求块后应总是跟随一个S(WTX)响应块。

**PCD块处理规则：**

- **13.3.4.3** 如果收到的R(ACK)块的块编号与PCD当前的块编号不相等，并且这个R(ACK)块是PCD发送的通知PICC超时的R(NAK)块的响应，则PCD应重发最后的I块。
- **13.3.4.4** 如果PCD已经重发了一个I块两次（即相同的I块发送了3次），并且接收到R(ACK)块的编号与PCD的当前块编号不相等时，应认为发生协议错误。
- **13.3.4.5** 如果收到R(ACK)块的块编号与PCD当前的块编号相等，并且PCD最后所发的I块指示链接，则链接应继续；如果PCD最后所发的I块未指示链接，则PCD应视收到R(ACK)块为协议错误。
- **13.3.4.6** 如果PCD接收到R(NAK)块，则应视为协议错误。

**PICC的块处理规则：**

- **13.3.4.7** 允许PICC发送S(WTX)块代替I块或R(ACK)块（除了重发的情况）。
- **13.3.4.8** 当接收到一个未指示链接的I块时，PICC应使用I块确认。
- **13.3.4.9** 当接收到一个R(ACK)块或一个R(NAK)块，并且它的块编号与PICC当前的块编号相等，则：如果最后的块是由PICC所发，应重发最后的块；如果最后的块是由PCD所发，应发送下一块。
- **13.3.4.10** 当接收到一个R(NAK)块时，如果它的块编号与PICC当前的块编号不相等，则PICC应发送一个R(ACK)块。
- **13.3.4.11** 当接收到一个R(ACK)块时，如果它的块编号与PICC当前的块编号不相等，并且PICC所发最后的I块指示了链接，链接应继续。

#### 13.3.5 异常处理

**PICC异常处理：**

- **13.3.5.1** PICC应检测传输错误（帧错误或EDC错误）和协议错误（违背协议规则）。
- **13.3.5.2** PICC不应尝试错误恢复。当一个传输错误或一个协议错误发生时，PICC总是保持接收状态。PICC不应发送R(NAK)块。

**PCD异常处理：**

- **13.3.5.3** 如果在收到一个未指示链接的块之后，又接收到发生传输错误的块，在以下条件全部成立的情况下，PCD应发送R(NAK)块：
  - 块封装在至少4个字符长的帧内
  - 块封装在没有多余位的一个帧内（即数据位数是8的整数倍）
  - CRC不正确或者帧存在奇偶校验错

  PCD应至多连续发送两次R(NAK)块请求重新传输。如果没有接收到对第二个R(NAK)块的正确响应，PCD应向终端报告传输错误，并按13.3.5.9的规定继续处理。

- **13.3.5.4** 如果在收到一个未指示链接的块之后，又接收到一个发生协议错误的块，则PCD应向终端报告协议错误，并按13.3.5.9的规定继续处理。

- **13.3.5.5** 如果在接收到一个未指示链接的块之后，发生了超时错误，PCD应重发R(NAK)块，至多发送两次。如果没有收到有效响应或者PCD在连续三个S(WTX)响应块之后检测到超时，PCD应向终端报告超时错误，然后按13.3.5.9的规定继续处理。

- **13.3.5.6** 如果在收到一个指示了链接的块之后接收到一个发生传输错误的块，在条件成立的情况下，PCD发送的最后一个R(ACK)块应重发。PCD应至多连续发送两次R(ACK)块以请求重新传输。

- **13.3.5.7** 如果在收到一个指示了链接的块之后接收到一个发生协议错误的块，PCD应向终端报告协议错误，并按13.3.5.9的规定继续处理。

- **13.3.5.8** 如果在接收到一个指示链接的块之后发生了超时错误，PCD发送的最后一个R(ACK)块应重发，最多连续发送两次。

- **13.3.5.9** 如果错误恢复是不可能的，则PCD应复位工作场。可以（但不限于）：
  - 等待未调制载波时间t_PAUSE，按12.2条的规定重新开始轮询过程
  - 按12.5条的规定继续移出过程
  - PCD返回POWER-OFF状态

## 附录A（规范性附录）数值

表A.1列出了本部分内用于表示参数的符号真实数值。

| 标题 | 参数 | PCD Min | PCD Max | PICC Min | PICC Max | 单位 |
|------|------|---------|---------|----------|----------|------|
| Type A | FWT_ACTIVATION | -- | 71680 | -- | 65536 | 1/f_c |
| Type B | t_PCD,S,1 | 1280 | 1408 | 1264 | 1424 | 1/f_c |
| | t_PCD,S,2 | 256 | 384 | 240 | 400 | 1/f_c |
| | t_PCD,E | 1280 | 1408 | 1264 | 1424 | 1/f_c |
| | t_PICC,S,1 | 1264 | 1424 | 1280 | 1408 | 1/f_c |
| | t_PICC,S,2 | 240 | 400 | 256 | 384 | 1/f_c |
| | t_PICC,E | 1264 | 1424 | 1280 | 1408 | 1/f_c |
| | TR0_MIN | -- | 1024 | -- | 1152 | 1/f_c |
| | TR1_MIN | -- | 1152 | -- | 1280 | 1/f_c |
| | TR1_MAX | -- | 3328 | -- | 3200 | 1/f_c |
| | t_FSOFF | 0 | 272 | 0 | 256 | 1/f_c |
| | EGT_PCD | 0 | 752 | 0 | 768 | 1/f_c |
| | EGT_PICC | 0 | 272 | 0 | 256 | 1/f_c |
| | FWT_ATQB | -- | 7680 | -- | 7296 | 1/f_c |
| 通用 | FWT_MAX | -- | 4096 x 2^FWI_MAX | -- | 4096 x 2^FWI_MAX | 1/f_c |
| | Delta_FWT | -- | 384 x 2^FWI | -- | -- | 1/f_c |
| | FDT_PCD,MIN | -- | 6780 | -- | 5376 | 1/f_c |
| | FSD_MIN | -- | 256 | -- | 256 | bytes |
| | FSC_MIN | -- | 16 | -- | 32 | bytes |
| | SFGI_MAX | -- | 8 | -- | 8 | -- |
| | Delta_SFGT | -- | 384 x 2^SFGI | -- | -- | 1/f_c |
| | FWI_MAX | -- | 14 | -- | 7 | -- |
| | FSDI_MIN | -- | 8 | -- | 8 | -- |
| | FSCI_MIN | -- | 0 | -- | 2 | -- |
| | t_nn | -- | -- | -- | 1408 | 1/f_c |
| PCD处理 | t (轮询/冲突等待) | 5.1 | 10 | 5 | -- | ms |
| | t (移出等待) | 0 | 33 | -- | -- | ms |
| | t_RECOVERY | 0 | 1280 | -- | -- | 1/f_c |

## 参考文献

[1] EMV支付系统非接触规范：2.2，第D册
