---
title: Smart Cards and their Operating Systems
standard: ISO/IEC 7816
version: N/A
publisher: Helsinki University of Technology (Academic)
topic: Smart card operating systems and their architectures
---

# Smart Cards and their Operating Systems

This paper presents smart cards and their operating systems. First smart cards categories, evolution, their hardware, their software and general operating systems are discussed. Then main open operating systems that have bigger market exposure such as Java Card, MULTOS, Windows Card are described.

## Introduction

The smart card is one of the latest additions to the world of information technology. The smart card has a microprocessor or memory chip embedded in it. The chip stores electronic data and programs that are protected by advanced security features. When coupled with a reader, the smart card has the processing power to serve many different applications. Smart cards provide data portability, security and convenience.

Smart cards currently are used in telephone, transportation, banking, and healthcare transactions, and soon to be used in Internet applications. Smart cards are already being used extensively in Japan and Europe and are gaining popularity in the U.S.

## Smart Card Overview

A smart card is a credit card size plastic card with an embedded microchip. They are highly secure and contain significantly more memory than a magnetic stripe card. There are two basic types of smart cards: contact and contact-less.

**Contact cards** have a one-centimeter diameter gold plated pad that has 8 contacts on it. These contacts are in turn wired to a microchip underneath the pad. The microchip can be a memory only chip or a microprocessor chip containing memory and a CPU.

**Memory cards** are used mostly as telephone cards whereas microprocessor cards can be used for multiple applications on the same card. Although both cards can have stored value and stored data areas, the microprocessor card can in addition process the data since it contains a CPU, RAM and an operating system in read only memory (ROM).

**Contact-less cards** have an embedded microprocessor chip but also contain a miniature radio transceiver and antenna. They only operate within close proximity to the reader. Instead of inserting the card you simply pass the card close to the reader. Contact-less cards tend to be more costly than contact cards and are best suited for transportation and building access applications.

**Magnetic stripe cards** have no processing capability and are limited to less than 100 bytes of memory. They are significantly less secure than smart cards but they do cost less. However, magnetic stripe card readers are often 10 times more expensive than smart card readers and are less reliable.

**Hybrid cards** can be any combination of contact, contact-less and magnetic stripe cards. Since 1982 the French banks have used the combination of chip and magnetic stripe cards as a bank credit card, allowing the banks to migrate to smart chip cards. They get the advantage of a more secure card while allowing a reasonable time to upgrade locations from magnetic stripe. There are even some hybrid cards that contain a microchip, magnetic stripe, bar code, optical code, picture and signature panel all in one card.

## Smart Card Hardware

The computer on a smart card is a single integrated circuit chip that includes the central processing unit (CPU), the memory system, and the input/output lines.

### Memory System

Smart cards have three kinds of memory: read-only memory (ROM), nonvolatile memory (NVM), and a relatively tiny amount of random access memory (RAM).

**ROM** is where the smart card operating system is stored. Here one finds various utility routines such as doing communication and for maintaining an on-card file system along with encryption routines and special-purpose arithmetic routines. Code and data are placed in read-only memory when the card is manufactured and cannot be changed; this information is hardwired into the card.

**NVM** is where the variable data such as account numbers, number of loyalty points, or amount of e-cash is stored. NVM can be read and written by application programs, but it cannot be used like RAM. NVM gets its name from the fact that it retains its contents when power is removed from the card.

**RAM** is the most precious resource on the smart card from the card software developer's point of view. Even when using a high-level language on the smart card, the programmer is acutely aware of the need to economize on the use of temporary variables. Furthermore, the RAM is not only used by the programmer's application, but also by all the utility routines.

### Central Processing Unit

For earlier 8-bit microcontrollers, the CPU in a smart card chip typically uses the Motorola 6805 or Intel 8051 instruction set. CPUs execute machine instructions at the rate of about 400,000 instructions per second (400 KIP), although speeds of up to 1 million instructions per second (1 MIP) are becoming available on the latest chips.

The demand for stronger encryption has outstripped the ability of software for these modest computers to generate results in a reasonable amount of time. Typically 1 to 3 seconds is all that a transaction involving a smart card should take; however, a 1024-bit key RSA encryption can take 10-20 seconds on a typical smart card processor. As a result, some smart card chips include coprocessors to accelerate specifically the computations done in strong encryption.

After more than 20 years of development, smart cards are evolving quickly. Memory sizes are increasing and processor architectures are moving from 8-bit to 16-bit and 32-bit configurations.

### Smart Card Input/Output

The input/output channel on a smart card is a unidirectional serial channel. The smart card hardware can handle data at up to 115,200 bps, but smart card readers typically communicate with the card at speeds far below this.

The communication protocol between the host and the smart card is based on a master (host) and slave (smart card) relationship. The host sends commands to the card and listens for a reply. The smart card never sends data to the host except in response to a command from the host.

## Smart Card Software

There are fundamentally two types of smart card software:

1. **Host software** (reader-side): runs on a computer connected to a smart card. Most smart card software is host software. It is written for personal computers and workstation servers, accesses existing smart cards and incorporates these cards into larger systems.

2. **Card software** (card-side): runs on the smart card itself. Usually written in a safe computing language such as Java, machine-level language such as Forth, or assembly language.

Host software typically includes end-user application software, system-level software that supports the attachment of smart card readers to the host platform, and system-level software that supports the use of specific smart cards needed for the end-user application.

Card application software is typically used to customize an existing smart card for a particular application and amounts to moving some functionality from host application software onto the card itself. This may be done in the interest of efficiency (to speed up interaction between host and card) or security (to protect a proprietary part of the system).

### Security Model

Unlike most computer software which relies on supporting services from its surrounding context, smart card software begins with the assumption that the context in which it finds itself is hostile and is not to be trusted. Until presented with convincing evidence to the contrary, smart cards don't trust the hosts they are inserted into, and smart card hosts don't trust cards that are inserted into them. A smart card program only trusts itself. Everything outside the program has to prove itself trustworthy before the program will interact with it.

## Smart Card Standards

The basic contact smart card standard is the ISO 7816 series, parts 1-10, while contactless cards are governed by the ISO 14443 standard. These standards are derived from the identification card standards and detail the physical, electrical, mechanical, and application programming interfaces.

| Standard | Year | Description |
|----------|------|-------------|
| ISO 7816-1 | 1987 | Physical characteristics (Amendment 1, 1998) |
| ISO 7816-2 | 1988 | Dimension and location of contacts (Revised 1998) |
| ISO 7816-3 | 1989 | Electronic signals and transmission protocol |
| ISO 7816-4 | 1995 | Inter-industry commands and responses |
| ISO 7816-5 | 1994 | Registration system for application identifiers |
| ISO 7816-6 | 1995 | Data elements for interchange |
| ISO 7816-7 | 1998 | Smart Card Query Language commands |
| ISO 7816-8 | DIS | Inter-industry Security Commands |
| ISO 7816-9 | CD | Inter-industry Enhanced Commands |
| ISO 7816-10 | 1999 | Synchronous cards |

Notable amendments to ISO 7816-3:
- Amendment 1 (1992): Protocol `T=1`
- Amendment 2 (1994): Revision of Protocol Type Selection
- Amendment 3 (1998): Introduction of 3 Volts ICCs

## Smart Card Operating System

The smart card's Chip Operating System (COS, sometimes referred to as the Mask) is a sequence of instructions permanently embedded in the ROM of the smart card. Like the familiar PC DOS or Windows Operating System, COS instructions are not dependent on any particular application but are frequently used by most applications.

Chip Operating Systems are divided into two families:

- **General purpose COS**: features a generic command set in which the various sequences cover most applications
- **Dedicated COS**: commands designed for specific applications which can even contain the application itself (e.g. a card designed specifically to support an electronic purse application)

### Baseline COS Functions

- Management of interchanges between the card and the outside world (interchange protocol)
- Management of the files and data held in memory
- Access control to information and functions (select file, read, write, update data)
- Management of card security and cryptographic algorithm procedures
- Maintaining reliability (data consistency, sequence interrupts, error recovery)
- Management of card life cycle phases (microchip fabrication, personalization, active life, end of life)

### Smart Card File Systems

Most smart card operating systems support a modest file system based on ISO 7816. Because a smart card has no peripherals, a smart card file is really just a contiguous block of smart card memory. A smart card file system is a singly rooted directory-based hierarchical file system in which files can have long alphanumeric names, short numeric names, and relative names.

File types:
- **Linear files**: series of fixed-size records accessed by record number or read sequentially
- **Cyclic files**: linear files that cycle back to the first record after the last record
- **Purse files**: cyclic files where each record contains the log of an electronic purse transaction
- **Transparent files**: single undifferentiated blocks of memory that the application can structure freely

Associated with each file is an access control list recording what operations each card identity is authorized to perform.

### Application Protocol Data Units (APDUs)

The basic unit of exchange with a smart card is the APDU packet. ISO 7816-4 defines two types of APDUs: Command APDUs (sent from off-card application to smart card) and Response APDUs (sent back from smart card).

**Command APDU Format:**

| Field | Description |
|-------|-------------|
| `CLA` | Class type - identifies instruction class (ISO conformant or proprietary, secure messaging) |
| `INS` | Instruction byte - determines the specific command |
| `P1` | Parameter byte 1 - command specific |
| `P2` | Parameter byte 2 - command specific |
| `Lc` | Length of optional data sent to card |
| Data | Actual data for processing (optional) |
| `Le` | Expected length of response data (`0x00` = send all available data) |

**Response APDU Format:**

| Field | Description |
|-------|-------------|
| Data | Response data (optional) |
| `SW1` | Status word byte 1 |
| `SW2` | Status word byte 2 |

The application software uses `T=0` and `T=1` link-layer protocols to exchange APDUs between reader and card.

## Java Card

Java Card was introduced by Schlumberger and submitted as a standard by JavaSoft. A smart card with the potential to set the overall smart card standard, JavaCard is comprised of standard classes and APIs that let Java applets run directly on a standard ISO 7816 compliant card. JavaCards enable secure and chip-independent execution of different applications.

### Java Card OS Architecture

Layers (bottom to top):
1. Native Methods (OS Kernel)
2. Java Virtual Machine (JVM)
3. Java Card Framework
4. Card Executive
5. Applets (multiple)
6. APDUs (communication)

Java Card OS allows applications on a smart card to be written in Java. This brings platform independence to on-card software development, which used to be very proprietary for each card OS manufacturer. It provides a good basis for multi-application cards supporting more than one application at a time. The on-card executables are referred to as Card applets and consist of Java Card specific bytecode interpreted by the Java Card Runtime Environment.

### Development Process

1. Write source (`.java`)
2. Compile with Java compiler (`.class`)
3. Test in Java Card Simulator
4. Convert with Byte Code Converter (`.cap`)
5. Test in Java Card Emulator
6. Download to Java Card

The bytecode converter verifies the class file and optimizes it for the limited resources of a smart card. Files are statically linked and converted into CAP files.

## MULTOS

MULTOS, originally developed by Mondex International, is an open high-security multi-application operating system for smart cards, enabling a number of different applications to be held securely on the card at the same time. The MULTOS specification is openly licensed and controlled by the MAOSCO Consortium.

### Language Independence

The most important feature of MULTOS is language independence:

**Assembler (MEL)**: MULTOS is the only platform with an easy-to-use assembler language. Applications were originally developed in MEL (MULTOS Executable Language), containing typical assembler instructions plus "smart card friendly functions" called primitives.

**C**: MULTOS has a C compiler. The SwiftC development tool from SwiftCard is an ANSI compliant compiler that allows quick porting of existing applications. Generated MEL code is only about 25% larger than 8051 native code generated by the best 8051 C compiler.

**Java**: Both JavaCard and MULTOS support Java. For JavaCard, classes are converted to JavaCard bytecode. For MULTOS, the SwiftJ compiler translates Java classes to MEL code.

**Visual Basic**: SwiftCard Technology developed a Visual Basic to MEL translator.

### Architecture

MULTOS is a complete scheme for managing smart card applications. The scheme defines a secure, efficient and cost-effective process for application management where a single card may house many applications from different sources. MULTOS is designed and independently evaluated to a high level of security.

## Windows for Smart Cards

In 1999, Microsoft presented their Windows for Smart Cards operating system. It is an 8-bit, multi-application operating system for smart cards with 8K of ROM, designed to be a low-cost, easy-to-program platform that runs Visual Basic applications.

### Architecture

Layers (bottom to top):
1. Hardware Layer
2. Operating System: I/O, Crypto, FAT, Authentication and Authorization
3. Native Code
4. Visual Basic Runtime
5. Visual Basic Byte Code (on-card application)
6. PC/SC Services (off-card application)

Similar to Java Card, the development of applications is leveraged by providing a high-level programming language. Microsoft chose Visual Basic bytecode to be executed in a runtime environment on the card. The on-card applet communicates with a corresponding off-card application using common APDUs.

The operating system API provides:
1. **File Interface**: 18 functions for working with files
2. **Authentication and Authorization Interface**: functions for authenticating principals and changing access rights using Known Principals and ACL mechanisms
3. **Cryptography Interface**: similar to PKCS#11, exposes cryptographic algorithms
4. **Utility Interface**: general utility functions

## Conclusion

The important thing about smart cards is that they are everyday objects that people can carry in their pockets. They have the capacity to retain and protect critical information stored in electronic form. Smart cards are a relatively new technology that already affects the everyday lives of millions of people, influencing the way we shop, see the doctor, use the telephone and enjoy leisure.

## References

- JCI Smart Card System Consulting, 2001. Smart Card Operating System.
- Sun Microsystems Inc, 2001. Java Card Technology.
- Java Card Forum. http://www.javacardforum.org
- MAOSCO Consortium, 2000. MULTOS: The Multi-Application Operating System for Smart Cards. http://www.multos.com/
- Microsoft, 2000. Windows for Smart Card. http://www.microsoft.com/windowsce/smartcard/
- Hansmann, U., Merk, L., Nicklous, M.S., Stober, T., 2001, Pervasive Computing Handbook, 409p.
- R. Merckling, A. Anderson, March 1994. RFC 57.0. Smart Card Introduction.
- Scott Guthery, Tim Jurgensen, 1998. Smart Card Developer's Kit. Macmillan Computer Publishing.
- Smart Card Industry Association, 2000. Knowledge Base.
- Rinaldo Di Giorgio, 1997. Smart cards: A primer. Java World, December 1997.
