---
title: Java Card Lecture Notes
publisher: Radboud University Nijmegen
topic: Java Card architecture, APDUs, transactions, and security mechanisms
---

# Smartcard Operating Systems

## Smartcard OS

No management of multiple processes, user accounts, loads of device drivers, etc. as in normal modern OSs.

Tasks:

- Life-cycle management of card
- Application management
- Memory management
- Some libraries for I/O & crypto (just one simple device driver for I/O using ISO7816 APDUs)
- Hardware error handling

## Smartcard OS Evolution

1. No OS: one application, burnt into ROM
2. Standard libraries in ROM, applications in EEPROM
3. Proprietary operating systems — programmed in machine code with proprietary instruction set, often providing ISO7816-4 file system
4. Modern multi-application smartcards — MULTOS, JavaCard, Windows for smartcards

## Smartcard Life Cycle (ISO 10202-1)

1. Production of chip & card — testing & removing test functionality
2. Card preparation — putting it in plastic card & 'completing' the OS
3. Application preparation incl. personalisation — initialising applications, personalisation both electronically & optically
4. Card utilisation — (de)activation of applications
5. End of card utilisation — de-activating applications and/or card

## OS Completion

1. Initially, card contains ROM mask
2. Simple loader in ROM executed to load remaining OS functionality into EEPROM
3. Checksum computed
4. Switch to mode where code in ROM and EEPROM can be executed

## Typical Application Life Cycle

1. Installation of application (aka applet) — uploading & installing code
2. Personalisation — uploading application data; afterwards, application starts in normal active life
3. End-of-life — disabling all functionality, possibly leaving logging functionality enabled; switch to end-of-life state can happen by external command or when card notices something suspicious

## Traditional Smartcard vs JavaCard (or MULTOS)

Traditional smartcard:
- One program
- Written in machine-code for a specific chip
- Burnt into ROM or uploaded once to EEPROM

JavaCard:
- Programs (applets) written in high-level language
- Compiled into bytecode
- Stored in EEPROM, interpreted on card
- Multi-application: several applets on one card
- Post-issuance: adding or deleting applets on cards "in the field"

# Java Card Architecture

The Java Card platform consists of:
- Java Card Virtual Machine
- Java Card API ('mini OS')
- Smartcard hardware
- JCRE (Java Card runtime environment)

## Java Card vs Java Architecture

Java Card applets are executed in a sandbox, like Java applets on a Java VM.

Important differences with the Java sandbox model:
- No bytecode verifier on most cards (due to memory required)
- Downloading applets is controlled by digital signatures using the Global Platform API (formerly Visa Open Platform)
- Sandbox more restrictive, and includes runtime firewall to provide protection between applets and between applets and the OS — in particular: applets cannot share references

## Java Card Firewall

JCRE = VM + API

RUNTIME checks to prevent access to:
- Fields & methods of other applets
- Objects owned by other applets — even if these are public!

Exceptions:
- Applets can access some JCRE-owned objects, eg APDU buffer

There is a way for applets to expose functionality to each other, using Shareable interfaces.

## Advantages of JavaCard

- **Vendor-independence**
- **Easy to program** — higher-level language means smaller programs with fewer bugs; standard functionality (eg for PINs) provided once by the API, especially security-sensitive functionality so people don't mess things up by implementing this themselves
- **Open standard** — no reliance on security-by-obscurity; specs can be studied and criticised. BUT: all implementations tightly closed, and bug-fixes in the specs happen secretly

## Disadvantages of JavaCard

- **Overhead of VM** — makes cards slow and requires lots of memory (expensive)
- **Trust** — how secure is the whole JavaCard infrastructure? Complicated platform, and complexity does not equal security
- **Ease of programming** — may be deceptive, and invite non-experts to program cards and make silly mistakes
- **Easy for attackers to experiment with cards** — especially if they can get blank JavaCard of the same brand to look for bugs or weaknesses. NB security by obscurity has its merits!

Does simpler application code using a standard API outweigh having to trust a bigger platform? It is hard to compare the TCBs for JavaCard vs proprietary OS.

# The Java Card Language

A dialect of Java tailored to smartcard — superset of a subset of Java.

## Subset of Java (due to hardware constraints)

- No threads, doubles, Strings, multi-dimensional arrays, and a very restricted API
- Support for int optional
- Garbage collection optional

## Extras (due to hardware peculiarities)

- Communication via APDUs
- Persistent & transient data in EEPROM & RAM
- Transaction mechanism

## Don't Create Garbage

JavaCards usually have no garbage collector, and very limited memory! Hence no calls of `new ...` anywhere in your code except in the installation phase (e.g. the applet's constructor).

More generally, JavaCard programs should not look like normal Java programs, but more like C code written in Java syntax. In particular, go easy on the OO: most objects should be byte arrays.

## Cap Files and Arithmetic

- JavaCard uses an optimized form of class files, called cap-files:
  1. Compiler translates `.java` to `.class`
  2. Converter translates `.class` to `.cap` — compressing code, eg replacing method & field names by offsets
- JavaCard uses 16 bit arithmetic, not 32 bit

## 16 Bit Arithmetic

JavaCard code contains many `(short)` casts: all intermediate results (which are of type int) must be cast to short so that results are the same on a 16 bits JavaCard VM as on a normal 32 or 64 bits Java VM.

```java
short s; byte b;
s = b+s+1;
     // not ok, compiler complains; there is an
     // implicit cast from 32 to 16 bit
s = (short)(b+s+1);
     // not ok, converter complains; a 16 bit CPU will
     // implicitly cast intermediate result to 16 bit
s = (short)(b+(short)(s+1)) // ok
```

Moral: your JavaCard code should look really ugly, with `(short)` casts all over the place.

## (Un)signed Bytes

- Bytes in Java and Java Card are signed: for any byte b, `b` is in {-128, ..., 127}
- To interpret byte as unsigned, write `b & 0x00FF` which gives {0, ..., 255}

Moral: your JavaCard code should look REALLY ugly, with `(short)` casts and `& 0x00FF` all over the place.

# The Java Card API

A subset of Java's API:
- No need for most standard I/O classes
- No Strings
- No `clone()` in Object

Plus some extras for:
- Smartcard I/O with APDUs using ISO7816
- Persistent and transient data
- Transactions

## Java Card API Packages

- `java.lang` — Object, Exception, ...
- `javacard.framework` — ISO7816, APDU, Applet, OwnerPIN, JCSystem
- `javacard.security` — KeyBuilder, RSAPrivateKey, CryptoException
- `javacardx.crypto` — Cipher

# Card-Terminal Communication

Communication via APDUs, as defined in ISO7816, using API class `javacard.framework.APDU`.

1. JavaCard OS sends a command APDU to an applet, by invoking the `process(APDU the_apdu)` method of an applet. This APDU object `the_apdu` contains a byte array buffer via `the_apdu.getBuffer()`.
2. Card sends a response APDU back, by invoking API methods on this APDU object, eg `the_apdu.sendBytes(offset, length)`.

## RMI (Remote Method Invocation)

- Dealing with APDUs is cumbersome
- JavaCard 2.2 introduced RMI:
  - Terminal invokes methods on applet on the smartcard, eg `int doPayment(short amount, boolean PIN_required, byte[] description)`
  - Platform translates this method invocation into APDUs by (un)marshalling the parameters & return value
  - BUT: only works if method parameters fit in the APDU buffer — there is a limit on total size of all method arguments combined

Nobody in industry is using RMI; easier if you don't.

# Transient and Persistent Data

## Recall the Smartcard Hardware

- **ROM** — program code of VM, API, and pre-installed applets (though most of that will be in EEPROM)
- **EEPROM** — program code of applets; persistent storage of the data
- **RAM** — transient storage of data

JavaCard programmer only has to worry about RAM and EEPROM. Data stored in EEPROM is persistent and is kept when power is lost. Data stored in RAM is transient and is lost as soon as power is lost.

## Memory Layout

- Heap in EEPROM, stack in RAM
- Objects (incl. their fields) are stored in EEPROM
- Local variables and method arguments are in RAM

Only exception: API methods allow allocation of arrays in RAM instead of EEPROM. NB only the content of these arrays in RAM; the array header, incl. its length, are in EEPROM.

```java
byte[] p; // persistent, ie in EEPROM
short s;  // transient, ie in RAM
Object oo = new Someobject(); // potential garbage if called after init!
```

## Allocating Arrays in RAM

```java
byte[] t, p;

// persistent array p and persistent object o
// transient array t
t = JCSystem.makeTransientByteArray((short)128,
                                JCSystem.CLEAR_ON_RESET);
```

NB `t` is persistent, `t.length` is persistent, and only the contents `t[..]` is transient.

## Why Use Transient Arrays?

For efficiency, functionality or security:

- "Scratchpad" memory — RAM is faster & consumes less power than EEPROM; EEPROM has limited lifetime
- Automatic clearing of transient array — on power-down, and on card reset or applet selection; can be useful for functionality and/or security

NB there's only a very limited amount of RAM (in the order of 1 KByte). Use one or two global transient arrays, allocated once, as scratchpad. Don't allocate different scratchpad arrays for different purposes.

## Programming Trick: Transient Arrays for Session State

```java
public class MyApplet {
  boolean keysLoaded, blocked; // persistent state
  private RSAprivateKey priv;

  byte[] protocolState; // transient session state

  protocolState = JCSystem.makeTransientByteArray((short)1,
                         JCSystem.CLEAR_ON_RESET);
  // protocolState[0] will automatically reset to 0
  // when card powers down & starts up
```

## Remember: Don't Create Garbage

JavaCards have no garbage collector, and very limited memory! Hence NO CALLS OF `new ...` or `makeTransientByteArray(..)` in your code anywhere except in the installation phase (e.g. the applet's constructor).

# Transactions

## Transaction Example

```java
private short     balance;
private short[24] log;
private short     n;
//   log[n-23..n %24] record previous balances

JCSystem.beginTransaction();
  // Update log
  n++;
  log[n % 24] = balance;
  // Update balance
  balance = balance - amount;
JCSystem.commitTransaction();
```

What if a card tear occurs between updating the log and updating the balance? The transaction mechanism prevents inconsistency.

## Transaction Mechanism

- Power supply can be interrupted at any moment, by so-called card tear
- JavaCard VM guarantees atomicity of bytecode instructions (like a normal VM does, except for operations on doubles)
- API methods can be used to join several instructions into one atomic action (atomic update of the EEPROM), called a transaction:
  - If power supply stops halfway during a transaction, all assignments of that transaction are rolled back. This happens the next time the card powers up.

## API Methods for Transactions

The class `javacard.framework.JCSystem` provides:

```java
static void beginTransaction()
static void endTransaction()
static void abortTransaction()
```

- Transactions affect all persistent data in EEPROM (ie. the heap) — except some very specific EEPROM fields: eg. the try-counter fields of PIN-objects
- Transactions do not roll back changes to transient data in RAM (ie. the stack)

# The JavaCard 3 Connected Edition

The next-generation smart card OS:
- Not just arrays, but arbitrary objects can be in RAM
- Garbage collection
- Multi-threading — security worries!
- Communication with HTTPS — the smartcard is a web-server!

But who will use it? Intended market: telco. Not all card manufacturers are producing JC 3.0 cards.

# Java Card Crypto

## Crypto Keys in Project Code

Do not 'hard code' key material in source code. If you do it (as temporary shortcut), then document this in your final report.

## Crypto in Java vs JavaCard

Beware of confusion between the different APIs for crypto in Java and Java Card.

Java Crypto Extension (JCE) provides classes:
- SecureRandom
- MessageDigest
- Signature and Mac
- SecretKey, PublicKey and PrivateKey
- Cipher — this is the object that does the crypto work
- Certificate

Crypto in JavaCard works the same except algorithms specified with a short instead of a String.

## SecureRandom

```java
SecureRandom random =
               SecureRandom.getInstance("SHA1PRNG");
random.setSeed(0x3141592653589793L);

byte[] output = new byte[8];
random.nextBytes(output);
```

Calling `getInstance` may use up memory, so only call this method once, e.g. in the constructor for your applet class, to avoid memory leaks.

## MessageDigest (Hash)

```java
byte[] input1 = ...;
byte[] input2 = ...;
MessageDigest digest = MessageDigest.getInstance("SHA-1");
digest.update(input1);
digest.update(input2);

byte[] output = digest.digest(); // returns 20 byte digest
```

Calling `getInstance` may use up memory, so only call this method once, e.g. in the constructor of your applet class, to avoid memory leaks.

## Signed Message Digest (MAC)

```java
byte[] input = ...;
PrivateKey privkey = ...;
Signature signature = Signature.getInstance("SHA1withRSA");
signature.initSign(privkey);
signature.update(input);

byte[] output = signature.sign(); // returns signed digest
```

Such a signed message digest or Message Authentication Code (MAC) ensures integrity of the message. Calling `getInstance` may use up memory, so only call this method once.

## Encryption

```java
byte[] input = ...;
PublicKey pubkey = ...;
Cipher cipher = Cipher.getInstance("RSA");
cipher.init(Cipher.ENCRYPT_MODE, pubkey);
cipher.update(input);

byte[] output = cipher.doFinal();
```

## Miscellaneous Issues

- You can generate keys on card and/or in the terminal
- The card can only generate RSA keys in CRT format
- To pass keys from terminal to card or vv, you need to extract the raw byte arrays from the Key-objects
- Beware that the maximum size of an APDU is limited!
- If you create RSA keys in the terminal, beware that the JCE may provide a 1024 bit (= 128 byte) key as a byte array of length 129, because it uses a signed representation, with a leading 0x00. Remove the leading 0x00 to use such values on the card.
- Read the JavaDocs specs of the APIs! Which eg. say that `ALG_RSA_PKCS1` is only suitable for limited length messages.

# Checklist for Writing Code

- Double-check that there are no calls to `new ...`, `makeTransientByteArray(...)`, or `...getInstance(...)` after personalisation is finished, to prevent memory leaks & running out of memory
- Do not implement your own PIN codes! Use the `(Owner)PIN` API class instead
- Are transactions needed to prevent against card tears?
- Can/do you need to store some fields in transient memory to ensure reset upon power-down?

# Fun with Transactions (Security)

The JavaCard transaction mechanism fundamentally affects the semantics of the language! Presenting the transaction feature in a few apparently simple API calls is a bit misleading. The complexity it introduces can cause major security headaches.

## Transaction Rollback Examples

**Example 1**: Persistent field rollback

```java
private short i = 5;
JCSystem.beginTransaction();
i++;
JCSystem.abortTransaction();
// Value of i? => 5, as assignment to i is rolled back
```

**Example 2**: RAM vs EEPROM rollback

```java
private short i = 5;
short j = 5;
JCSystem.beginTransaction();
i++; j++;
JCSystem.abortTransaction();
// Value of i? => 5, as assignment to i is rolled back
// Value of j? => 6, as RAM-allocated j is not rolled back
```

**Example 3**: Object creation rollback

```java
private short[] a;
JCSystem.beginTransaction();
a = null;
a = new short[4];
JCSystem.abortTransaction();
// Value of a? => a should be reset to null
```

**Example 4**: Dangling references

```java
private short[] a;
short[] b;
JCSystem.beginTransaction();
a = new short[4]; b = a;
JCSystem.abortTransaction();
// Value of b? => should be null, as creation of a is rolled back
// Buggy VMs have been known to mess this up...
// The JCRE specs have since been updated to allow
// cards to block completely if objects have been
// allocated in an aborted transaction
```

**Example 5**: Memory aliasing attack (on buggy VMs)

```java
private short[] a;
short[] b;
JCSystem.beginTransaction();
a = new short[4]; b = a;
JCSystem.abortTransaction();
// Assume buggy VM does not reset b to null
byte[] c = new byte[2000];
// short array b and byte array c may be aliased!
// What will b.length be?
// What happens if we read/write b[0..999]?
```

**Example 6**: Type confusion attack (on buggy VMs)

```java
class SimpleObject { public short len; }
private short[] a;
short[] b;
JCSystem.beginTransaction();
a = new short[4]; b = a;
JCSystem.abortTransaction();
// Assume buggy VM forgets to reset b to null
Object x = new SimpleObject();
x.len = (short)0x7FFF;
// b.length might be 0x7FFF...
```

## Papers on Such Attacks

- "Logical Attacks on Secured Containers of the Java Card Platform" — Sergei Volokitin and Erik Poll, CARDIS 2016
- "Malicious Code on Java Card Smartcards: Attacks and Countermeasures" — Wojciech Mostowski and Erik Poll, CARDIS 2008

NB the attacker model is a bit far-fetched: malicious, possibly ill-typed, applets on a Java Card that attack other applets or the JavaCard platform via its API are not a likely attack scenario.
