---
title: "Developing Java Card Applications with B"
standard: Java Card
version: N/A
publisher: Electronic Notes in Theoretical Computer Science (Elsevier)
topic: Formal methods for Java Card applet development using B Method
---

# Developing Java Card Applications with B

**Authors:** Bruno Emerson Gurgel Gomes, Anamaria Martins Moreira, David Deharbe

**Affiliation:** Departamento de Informatica e Matematica Aplicada, Universidade Federal do Rio Grande do Norte (UFRN), Brazil

**Published in:** Electronic Notes in Theoretical Computer Science, July 2007. DOI: 10.1016/j.entcs.2007.03.016

## Abstract

This work proposes a methodology for the rigorous development of Java Card smart card applications, using the B Method. Its main feature is to abstract the particularities of Java Card and smart card aware applications from the specifier as much as possible. In the proposed approach, the specification of the application logic needs not be preoccupied with the specific aspects of the Java Card platform (in particular, communication between the card acceptance device and the smart card itself). Platform-specific code can then be automatically generated during the refinement and code generation process. An interesting side-effect of this approach is that the specification may be reused with any other platform of implementation.

## 1. Introduction

The smart card support is a component of the IT infrastructure in a growing number of sectors: banking, mobile and non-mobile communications, ID/access, leisure, retail and loyalty, transport, healthcare, government, multimedia, etc. Most applications require a high-degree of reliability, making smart card aware software design suitable for formal methods.

Java Card is one of the leading technologies in this sector, providing: multiple applications, portability, compatibility with Java. The B methodology, based on experience from VDM and Z, is a good candidate for rigorous development processes.

This paper proposes a specialization of the B methodology that aims at improving productivity in the development of Java Card software. Previous work showed the possibility to automatically generate Java Card code from B modules, but was limited to language aspects and ignored communication between the host application and the card applet. Our goal is to provide B design guidelines specific for the Java Card framework which make it possible to automate part of the specification and implementation needed to build the communication protocol between the card applet and the host application.

## 2. Smart Cards and Java Card

### 2.1 Smart Card System and Communication Model

A smart card system is composed of:

- **Host application:** Software responsible for communication between an external application and the card application. Sends commands and receives responses. Can be in a desktop computer, cell phone, or security subsystem.
- **Card Acceptance Device (CAD):** Device between the host application and the smart card. Supplies power to the card and provides the communication path.
- **Smart cards and their applications:** Applications installed in ROM (during manufacture) or in non-volatile writable memory (later). Java Card is supported in more than 95% of cards.
- **Support software:** Provides services to smart card applications (e.g., secure access to credit card operator services).

Communication uses the half-duplex APDU (Application Protocol Data Unit) protocol in a master-slave architecture.

**Command APDU structure:**
- Header (mandatory): `CLA` (instruction class), `INS` (instruction), `P1`, `P2` (parameters) - each 1 byte
- Body (optional): `Lc` (data length), `Data` field, `Le` (expected response length)

**Response APDU structure:**
- Body (optional): `Data` field (returned data)
- Trailer (mandatory): `SW1`, `SW2` (processing status)

### 2.2 Java Card Applets

A Java Card applet is a class inheriting from `javacard.framework.Applet`. Required methods:
- `install`: Creates the applet instance and registers it in the JCRE
- `process`: Receives APDU messages, does initial processing, dispatches to appropriate method

```java
import javacard.framework.*;
public class Transport extends Applet {
    private short balance;
    public static final ADD_CREDIT = 0x01;

    private Transport(byte[] bArray, short bOffset, byte bLength) {
        balance = 0;
        register();
    }

    public static void install(byte[] bArray, short bOffset, byte bLength) {
        new Transport(bArray, bOffset, bLength);
    }

    public void process(APDU apdu) {
        byte[] buffer = apdu.getBuffer();
        switch (buffer[ISO7816.OFFSET_INS]) {
            case ADD_CREDIT:
                addCredit(apdu);
        }
    }

    public final void addCredit(APDU apdu) {
        byte[] buffer = apdu.getBuffer();
        byte bytesRead = (byte) apdu.setIncomingAndReceive();
        balance = (short) (balance + buffer[ISO7816.OFFSET_CDATA]);
    }
}
```

## 3. Software Development with B

The B method for software development is based on the B Abstract Machine Notation (AMN) and formally proved refinements up to a specification sufficiently concrete that code can be automatically generated.

### 3.1 The B Methodology

A B specification is structured in modules at different abstraction levels:
- **MACHINE** (most abstract)
- **REFINEMENT** (intermediate)
- **IMPLEMENTATION** (most concrete)

The development process starts with MACHINEs, which are proved consistent with respect to their INVARIANT, then refined into REFINEMENTs, and finally into IMPLEMENTATIONs from which code is generated.

### 3.2 The B Notation

A B module contains:
- **State space:** VARIABLES and INVARIANT clauses
- **Operations:** Using substitutions (imperative-like constructions with formal semantics)

The basic substitution `v := E(V)` is similar to side-effect free assignment. B provides conditional, non-deterministic, parallel, and PRE-THEN-END (precondition) constructs.

Example B machine:
```
MACHINE Transport
VARIABLES
    balance
INVARIANT
    balance : NAT
INITIALISATION
    balance := 0
OPERATIONS
    addCredit(cr) =
        PRE
            cr : NAT &
            cr > 0 &
            balance + cr <= MAX_DATA
        THEN
            balance := balance + cr
        END
END
```

### 3.3 Proof Obligations

1. Initialization establishes the invariant: `[S]INV`
2. No operation takes the machine from valid to invalid state: `PRE ^ INV => [S]INV`

## 4. Applying the B Method to Java Card Development

From a B MACHINE specifying an API (API.mch), two parallel development lines are pursued:

1. **Smart card side:** Refinement to a full-function machine (API_FF.ref) where all operations handle invalid data through exceptions, plus API_Exceptions.mch
2. **Host side:** Implementation (API_Host_imp.imp) translating operations into APDU commands, acting as a wrapper so the host application remains unaware of the Java Card remote implementation

Generated components:
- **Host-side (Ch):** Class with interface I that performs remote method invocation on the smart card via APDU protocol (encoding, sending, receiving, decoding)
- **Card-side (Cs):** Reads APDU buffer, decodes parameters, dispatches to implementation logic, codes result into response APDU

### 4.1 Guidelines for the Specification Development

Constraints on the B machine for full automation:
1. B integer variables must be restricted to Java Card types (byte, short). Avoid int (not universally supported).
2. Java Card limitations must be respected (e.g., max 256 public/protected static fields per class).

Generation executes in two steps:
1. Generate a Java Card extended version of the original specification (B machines)
2. Generate Java Card code

### 4.2 The Development Process

#### 4.2.1 The Full Function API

The refinement API_FF.ref provides a robust specification where all operations internally validate parameter data and raise exceptions on non-conformance (standard Java Card programming style).

Example refinement:
```
REFINEMENT Transport_FF_ref
REFINES Transport
SEES Exceptions
OPERATIONS
    addCredit(cr) =
        BEGIN
            IF cr > 0 THEN
                IF balance + cr <= MAX_DATA THEN
                    balance := balance + cr
                ELSE
                    setException(data_overflow)
                END
            ELSE
                setException(credit_not_positive)
            END
        END
END
```

#### 4.2.2 Generation of a Java Card Version

A translation step converts operation interfaces from API_FF.ref to Java Card style (APDU as formal parameter), generating API_JC.mch. This step is fully automatable and uses a pre-defined JCRE.mch machine.

#### 4.2.3 Generating Auxiliary Machines

From API_FF.ref, two auxiliary machines are generated:
- **API_Process.mch:** Defines the `process` operation that dispatches APDU commands to appropriate operations based on INS byte
- **API_Conversions.mch:** Specifies encoding information (operation names to byte codes, enumerated types to bytes)

#### 4.2.4 The Host Application's Side

API_Host_imp.imp translates operations into APDU commands:
```
IMPLEMENTATION API_Host_imp
REFINES API
SEES API_Conversions
IMPORTS JCRE, card.API_JC
INVARIANT
    var = card.var  (for each variable)
OPERATIONS
    res <-- op(params) =
        VAR dd, st IN
            sendAPDUCmd(..APDU data..);
            dd <-- getAPDUResData;
            st <-- getAPDUResStatus;
            res := dd'data
        END
END
```

This implementation is automatically generable and amenable to automated refinement verification.

### 4.3 Case Study: Mass Transit System

Requirements:
1. Cards subdivided into three categories: full rate, student rate, gratuitous rate
   - Trip price is one token
   - Full and student cards need to be loaded with tokens
   - Rate difference only appears at token purchase
2. Information stored: category, current token amount, hour, date
3. Boarding: full/student cards debited one token; gratuitous cards pass free
4. Reloading necessary when token amount reaches zero

All B modules were derived and corresponding proof obligations generated.

### 4.4 Java Card Code Generation

Given a generic B machine specifying an API, the methodology generates a B implementation including data conversion and communication aspects. The user only needs to realize a refinement to a full-function version. An open-source Java code generator prototype configurable for Java Card restrictions is available.

## 5. Related Work and Conclusions

The main contribution is providing support for rigorous development of Java Card components based on the B method, while hiding Java Card and smart card idiosyncrasies. The specification focuses on application logic and ignores the communication protocol implementation aspect, remaining generic enough for other platforms.

The proposed approach treats Java Card specifics as a crosscutting concern (similar to AOP). Unlike AOP, the weaving happens at code generation time since aspect management overhead cannot be afforded on smart cards.

Future work: prototype implementation of all automatable steps, application to different case studies, investigation of security and authentication aspects within the proposed process.

## References

[1] J.-R. Abrial. The B-Book - Assigning Programs to Meanings. Cambridge University Press, 1996.

[2] B-Core Ltd. The B-Toolkit. http://www.b-core.com/btoolkit.html

[3] D. Bert, S. Boulme, M.-L. Potet, A. Requet, L. Voisin. "Adaptable translator of B specifications to embedded C programs." FME 2003, LNCS 2805, pages 94-113. Springer, 2003.

[4] Z. Chen. Java Card Technology for Smart Cards: Architecture and Programmer's Guide. Addison Wesley, 2000.

[5] Clearsy. B language reference manual version 1.8.5. 2004.

[6] H. Fekih, L. Jemmi, S. Merz. "Transformation des specifications B en des diagrammes UML." AFADL, 2004.

[7] A. Idani, Y. Ledru. "Object oriented concepts identifications from formal B specifications." FMICS'04, 2004.

[8] G. Kiczales et al. "Aspect-oriented programming." ECOOP, volume 1241, pages 220-242. Springer, 1997.

[9] E.C. Ortiz. "An introduction to Java Card technology." 2003.

[10] W. Rankl, W. Effing. Smart Card Handbook. Wiley, 3rd edition, 2003.

[11] D. Robinson. "The worldwide market for smart cards and semiconductors in smart cards, 2004 edition." IMS Research, 2005.

[12] J.M. Spivey. The Z Notation: a Reference Manual. Prentice Hall, 2nd edition, 1992.

[13] Sun Microsystems Inc. Java Card Platform Specification. 2003.

[14] Sun Microsystems Inc. Java Card technology at-a-glance. 2005.

[15] B. Tatibouet, A. Hammad, J.C. Voisinet. "From abstract B specification to UML class diagrams." ISSPIT 2002, Marrakech.

[16] B. Tatibouet, A. Requet, J.C. Voisinet, A. Hammad. "Java Card code generation from B specifications." ICFEM 2003, LNCS 2885, pages 306-318. 2003.

[17] J.B. Wordsworth. Software Engineering with B. Addison Wesley, 1996.
