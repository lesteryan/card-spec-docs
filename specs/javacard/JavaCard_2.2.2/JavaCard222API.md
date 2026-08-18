---
title: "Java Card Platform API Specification"
version: "2.2.2"
publisher: "Sun Microsystems"
topic: "Java Card API - classes, interfaces, cryptography, applet framework"
date: "March 2006"
---

# Overview

This document is the specification for the Java CardTM application programming interface(API), version 2.2.2,
which is a subset of the JavaTM programming language.

API Notes, Java Card Platform, v2.2.2

Referenced Standards

ISO - International Standards Organization

• Information Technology - Identification cards - integrated circuit cards with contacts:

ISO/IEC 7816

• Identification cards— Contactless integrated circuit(s) cards— Proximity cards:

ISO/IEC 14443

• Information Technology - Security Techniques - Digital Signature Scheme Giving Message

Recovery:

ISO/IEC 9796-2

• Information Technology - Data integrity mechanism using a cryptographic check function employing a

block cipher algorithm: ISO/IEC 9797

• Information technology - Security techniques - Digital signatures with appendix:

ISO/IEC 14888

• Information technology— ASN.1 encoding rules: Specification of Basic Encoding Rules (BER),

Canonical Encoding Rules (CER) and Distinguished Encoding Rules (DER):

ISO 8825-1:2002

RSA Data Security, Inc.

• RSA Encryption Standard: PKCS #1 Version 2.1

• Password-Based Encryption Standard: PKCS #5 Version 1.5

EMV

• The EMV 2000 ICC Specifications for Payments systems Version 4.0

• The EMV ’96 ICC Specifications for Payments systems Version 3.0

ANSI

• Public Key Cryptography for the Financial Industry: The Elliptic Curve Digital Signature Algorithm

(ECDSA): X9.62-1998

IEEE

• Standard Specifications for Public Key Cryptography, Institute of Electrical and Electronic Engineers, 2000

:

IEEE 1363

IETF (Internet Engineering Task Force) - IPSec Working Group

• The Internet Key Exchange ( IKE ) document RFC 2409 (STD 1)

IETF (Internet Engineering Task Force) - Network Working Group

• RFC 2104: Keyed-Hashing for Message Authentication

• RFC 1321: The MD5 Message-Digest Algorithm

Parameter Checking

FIPS

• Advanced Encryption Standard (AES): FIPS-197

KISA - Korea Information Security Agency

• SEED Algorithm Specification

Standard Names for Security and Crypto Packages

• SHA (also SHA-1): Secure Hash Algorithm, as defined in Secure Hash Standard, NIST FIPS 180-1

• SHA-256, SHA-384, SHA-512: Secure Hash Algorithm, as defined in Secure Hash Standard, NIST FIPS

180-2

• MD5: The Message Digest algorithm RSA-MD5, as defined by RSA DSI in RFC 1321

• RIPEMD-160:

as defined in ISO/IEC 10118-3:1998 Information technology - Security techniques -

Hash-functions - Part 3: Dedicated hash-functions

• DSA: Digital Signature Algorithm, as defined in Digital Signature Standard, NIST FIPS 186

• DES: The Data Encryption Standard, as defined by NIST in FIPS 46-1 and 46-2

• RSA: The Rivest, Shamir and Adleman Asymmetric Cipher algorithm

• ECDSA: Elliptic Curve Digital Signature Algorithm

• ECDH: Elliptic Curve Diffie-Hellman algorithm

• AES: Advanced Encryption Standard (AES), as defined by NIST in FIPS 197

• HMAC: Keyed-Hashing for Message Authentication, as defined in RFC-2104

Parameter Checking

Policy
All Java Card API implementations must conform to the Java model of parameter checking. That is, the API
code should not check for those parameter errors which the Java Card Virtual Machine(VM) is expected to
detect. These include all parameter errors, such as null pointers, index out of bounds, and so forth, that result in
standard runtime exceptions. The runtime exceptions that are thrown by the Java Card VM are:

• ArithmeticException

• ArrayStoreException

• ClassCastException

• IndexOutOfBoundsException

• ArrayIndexOutOfBoundsException

• NegativeArraySizeException

• NullPointerException

• SecurityException

Exceptions to the Policy
In some cases, it may be necessary to explicitly check parameters. These exceptions to the policy are
documented in the Java Card API specification. A Java Card API implementation must not perform parameter
checking with the intent to avoid runtime exceptions, unless this is clearly specified by the Java Card API
specification.

Note—If multiple erroneous input parameters exist, any one of several runtime exceptions will be thrown by the
VM. The terms “Java Virtual Machine” and “JVM” mean a Virtual Machine for the Java platform. Java
programmers rely on this behavior, but they do not rely on getting a specific exception. It is not necessary (nor is
it reasonable or practical) to document the precise error handling for all possible combinations of equivalence
classes of erroneous inputs. The value of this behavior is that the logic error in the calling program is detected
and exposed via the runtime exception mechanism, rather than being masked by a normal return.

Packages

java.io5

java.lang9

java.rmi33

Defines a subset of the java.io package in the standard Java programming language.

Provides classes that are fundamental to the design of the Java Card technology subset
of the Java programming language.

Defines the Remote interface which identifies interfaces whose methods can be
invoked from card acceptance device (CAD) client applications.

javacard.framework37

Provides a framework of classes and interfaces for building, communicating with and
working with Java Card technology-based applets.

javacard.framework.ser
vice117

Provides a service framework of classes and interfaces that allow a Java Card
technology-based applet to be designed as an aggregation of service components.

javacard.security147

Provides classes and interfaces that contain publicly-available functionality for
implementing a security and cryptography framework on the Java Card platform.

javacardx.apdu245

Extension package that enables support for ISO7816 specification defined optional
APDU related mechanisms.

javacardx.biometry247

Extension package that contains functionality for implementing a biometric framework
on the Java Card platform.

javacardx.crypto265

Extension package that contains functionality, which may be subject to export controls,
for implementing a security and cryptography framework on the Java Card platform.

javacardx.external277

Extension package that provides mechanisms to access memory subsystems which are
not directly addressable by the Java Card runtime environment(Java Card RE) on the
Java Card platform.

javacardx.framework287

Extension package that contains a framework of classes and interfaces for efficiently
implementing typical Java Card technology-based applets.

javacardx.framework.ma
th289

Extension package that contains common utility functions for BCD math and parity
computations.

javacardx.framework.tl
v303

Extension package that contains functionality, for managing storage for BER TLV
formatted data, based on the ASN.1 BER encoding rules of ISO/IEC 8825-1:2002, as
well as parsing and editing BER TLV formatted data in I/O buffers.

javacardx.framework.ut
il341

Extension package that contains common utility functions for manipulating arrays of
primitive components - byte, short or int.

javacardx.framework.ut
il.intx351

Extension package that contains common utility functions for using int components.

Defines a subset of the java.io package in the standard Java programming language.

The java.io.IOException class is included in the Java Card API to maintain a hierarchy of exceptions
identical to the standard Java programming language. The java.io.IOException class is the superclass of
java.rmi.RemoteException, that indicates an exception occurred during a remote method call.

IOException6

A Java Card runtime environment-owned instance of IOException is thrown to
signal that an I/O exception of some sort has occurred.

# Package: java.io
+--java.io.IOException

Direct Known Subclasses: RemoteException35

## public class IOException extends Exception19

A Java Card runtime environment-owned instance of IOException is thrown to signal that an I/O exception
of some sort has occurred. This class is the general class of exceptions produced by failed or interrupted I/O
operations.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

This Java Card platform class’s functionality is a strict subset of the definition in the Java 2 Platform Standard
Edition API Specification.

IOException6()

public IOException()

Constructs an IOException.

Provides classes that are fundamental to the design of the Java Card technology subset of the Java programming
language. The classes in this package are derived from java.lang in the standard Java programming
language and represent the core functionality required by the Java Card Virtual Machine. This core functionality
is represented by the Object class, which is the base class for all Java language classes and the Throwable
class, which is the base class for the exception and runtime exception classes.

The exceptions and runtime exceptions that are included in this package are those that can be thrown by the Java
Card Virtual Machine. They represent only a subset of the exceptions available in java.lang in the standard
Java programming language.

Throwable31

ArithmeticException11

Class Object is the root of the Java Card platform class hierarchy.

The Throwable class is the superclass of all errors and exceptions in the Java Card
platform’s subset of the Java programming language.

A Java Card runtime environment-owned instance of ArithmeticException is
thrown when an exceptional arithmetic condition has occurred.

ArrayIndexOutOfBoundsE
xception13

A Java Card runtime environment-owned instance of
ArrayIndexOutOfBoundsException is thrown to indicate that an array has
been accessed with an illegal index.

ArrayStoreException15

ClassCastException17

A Java Card runtime environment-owned instance of ArrayStoreException is
thrown to indicate that an attempt has been made to store the wrong type of object into
an array of objects.

A Java Card runtime environment-owned instance of ClassCastException is
thrown to indicate that the code has attempted to cast an object to a subclass of which it
is not an instance.

Exception19

The class Exception and its subclasses are a form of Throwable that indicate
conditions that a reasonable applet might want to catch.

IndexOutOfBoundsExcept
ion20

A Java Card runtime environment-owned instance of
IndexOutOfBoundsException is thrown to indicate that an index of some sort
(such as to an array) is out of range.

NegativeArraySizeExcep
tion22

A Java Card runtime environment-owned instance of
NegativeArraySizeException is thrown if an applet tries to create an array
with negative size.

NullPointerException23 A Java Card runtime environment-owned instance of NullPointerException is

thrown when an applet attempts to use null in a case where an object is required.

# Package: java.lang
RuntimeException27

RuntimeException is the superclass of those exceptions that can be thrown during
the normal operation of the Java Card Virtual Machine.

SecurityException29

A Java Card runtime environment-owned instance of SecurityException is
thrown by the Java Card Virtual Machine to indicate a security violation.

+--java.lang.ArithmeticException

## public class ArithmeticException extends RuntimeException27

A Java Card runtime environment-owned instance of ArithmeticException is thrown when an
exceptional arithmetic condition has occurred. For example, a “divide by zero” is an exceptional arithmetic
condition.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment
This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

ArithmeticException11()

public ArithmeticException()

Constructs an ArithmeticException.

+--IndexOutOfBoundsException20

+--java.lang.ArrayIndexOutOfBoundsException

## public class ArrayIndexOutOfBoundsException extends IndexOutOfBoundsException20

A Java Card runtime environment-owned instance of ArrayIndexOutOfBoundsException is thrown to
indicate that an array has been accessed with an illegal index. The index is either negative or greater than or
equal to the size of the array.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment
This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

ArrayIndexOutOfBoundsException14()

public ArrayIndexOutOfBoundsException()

Constructs an ArrayIndexOutOfBoundsException.

+--java.lang.ArrayStoreException

## public class ArrayStoreException extends RuntimeException27

A Java Card runtime environment-owned instance of ArrayStoreException is thrown to indicate that an
attempt has been made to store the wrong type of object into an array of objects. For example, the following
code generates an ArrayStoreException:

Object x[] = new AID[3];
x[0] = new OwnerPIN( (byte) 3, (byte) 8);

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

ArrayStoreException16()

public ArrayStoreException()

Constructs an ArrayStoreException.

+--java.lang.ClassCastException

## public class ClassCastException extends RuntimeException27

A Java Card runtime environment-owned instance of ClassCastException is thrown to indicate that the
code has attempted to cast an object to a subclass of which it is not an instance. For example, the following code
generates a ClassCastException:

Object x = new OwnerPIN( (byte)3, (byte)8);
JCSystem.getAppletShareableInterfaceObject( (AID)x, (byte)5 );

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

ClassCastException18()

public ClassCastException()

Constructs a ClassCastException.

+--java.lang.Exception

Direct Known Subclasses: CardException70, IOException6, RuntimeException27

## public class Exception extends Throwable31

The class Exception and its subclasses are a form of Throwable that indicate conditions that a reasonable
applet might want to catch.

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

Exception19()

Exception()

public Exception()

Constructs an Exception instance.

+--java.lang.IndexOutOfBoundsException

Direct Known Subclasses: ArrayIndexOutOfBoundsException13

## public class IndexOutOfBoundsException extends RuntimeException27

A Java Card runtime environment-owned instance of IndexOutOfBoundsException is thrown to indicate
that an index of some sort (such as to an array) is out of range.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See JRuntime Environment

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

IndexOutOfBoundsException21()

public IndexOutOfBoundsException()

Constructs an IndexOutOfBoundsException.

+--java.lang.NegativeArraySizeException

## public class NegativeArraySizeException extends RuntimeException27

A Java Card runtime environment-owned instance of NegativeArraySizeException is thrown if an
applet tries to create an array with negative size.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

NegativeArraySizeException22()

NegativeArraySizeException()

public NegativeArraySizeException()

Constructs a NegativeArraySizeException.

+--java.lang.NullPointerException

## public class NullPointerException extends RuntimeException27

A Java Card runtime environment-owned instance of NullPointerException is thrown when an applet
attempts to use null in a case where an object is required. These include:

• Calling the instance method of a null object.

• Accessing or modifying the field of a null object.

• Taking the length of null as if it were an array.

• Accessing or modifying the slots of null as if it were an array.

• Throwing null as if it were a Throwable value.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

NullPointerException24()

public NullPointerException()

Constructs a NullPointerException.

java.lang.Object

## public class Object

Class Object is the root of the Java Card platform class hierarchy. Every class has Object as a superclass.
All objects, including arrays, implement the methods of this class.

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

Object25()

 boolean equals25(Object25 obj)

Object()

public Object()

equals(Object25 obj)

public boolean equals(Object25 obj)

Compares two Objects for equality.

The equals method implements an equivalence relation:

• It is reflexive:

for any reference value x, x.equals(x) should return true.

• It is symmetric:

for any reference values x and y, x.equals(y) should return true if and only if

y.equals(x) returns true.

• It is transitive:

for any reference values x, y, and z, if x.equals(y) returns true and

y.equals(z) returns true, then x.equals(z) should return true.

• It is consistent:

for any reference values x and y, multiple invocations of x.equals(y)

equals(Object25 obj)

consistently return true or consistently return false.

• For any reference value x, x.equals(null) should return false.

The equals method for class Object implements the most discriminating possible equivalence relation
on objects; that is, for any reference values x and y, this method returns true if and only if x and y refer to
the same object (x==y has the value true).

obj - the reference object with which to compare.

Returns: true if this object is the same as the obj argument; false otherwise.

+--java.lang.RuntimeException

Direct Known Subclasses: ArithmeticException11, ArrayStoreException15,

CardRuntimeException72, ClassCastException17, IndexOutOfBoundsException20,
NegativeArraySizeException22, NullPointerException23, SecurityException29

## public class RuntimeException extends Exception19

RuntimeException is the superclass of those exceptions that can be thrown during the normal operation of
the Java Card Virtual Machine.

A method is not required to declare in its throws clause any subclasses of RuntimeException that might be
thrown during the execution of the method but not caught.

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

RuntimeException27()

public RuntimeException()

Constructs a RuntimeException instance.

+--java.lang.SecurityException

## public class SecurityException extends RuntimeException27

A Java Card runtime environment-owned instance of SecurityException is thrown by the Java Card
Virtual Machine to indicate a security violation.

This exception is thrown when an attempt is made to illegally access an object belonging to another applet. It
may optionally be thrown by a Java Card VM implementation to indicate fundamental language restrictions,
such as attempting to invoke a private method in another class.

For security reasons, the Java Card runtime environment implementation may mute the card instead of throwing
this exception.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

SecurityException30()

public SecurityException()

Constructs a SecurityException.

+--java.lang.Throwable

Direct Known Subclasses: Exception19

## public class Throwable

The Throwable class is the superclass of all errors and exceptions in the Java Card platform’s subset of the Java
programming language. Only objects that are instances of this class (or of one of its subclasses) are thrown by
the Java Card Virtual Machine or can be thrown by the Java programming language throw statement.
Similarly, only this class or one of its subclasses can be the argument type in a catch clause.

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

Throwable31()

public Throwable()

Constructs a new Throwable.

Defines the Remote interface which identifies interfaces whose methods can be invoked from card acceptance
device (CAD) client applications. It also defines a RemoteExceptionthat can be thrown to indicate an
exception occurred during the execution of a remote method call.

Remote34

RemoteException35

The Remote interface serves to identify interfaces whose methods may be invoked from
a CAD client application.

A Java Card runtime environment-owned instance of RemoteException is thrown
to indicate that a communication-related exception has occurred during the execution
of a remote method call.

# Package: java.rmi
All Known Implementing Classes: CardRemoteObject127

## public interface Remote

The Remote interface serves to identify interfaces whose methods may be invoked from a CAD client
application. An object that is a remote object must directly or indirectly implement this interface. Only those
methods specified in a “remote interface”, an interface that extends java.rmi.Remote are available
remotely. Implementation classes can implement any number of remote interfaces and can extend other remote
implementation classes. RMI for the Java Card platform provides a convenience class called
javacard.framework.service.CardRemoteObject that remote object implementations can
extend which facilitates remote object creation. For complete details on RMI for the Java Card platform, see the
Runtime Environment Specification for the Java Card Platform and the javacard.framework.service
API package.

+--IOException6

+--java.rmi.RemoteException

## public class RemoteException extends IOException6

A Java Card runtime environment-owned instance of RemoteException is thrown to indicate that a
communication-related exception has occurred during the execution of a remote method call. Each method of a
remote interface, an interface that extends java.rmi.Remote, must list RemoteException or a
superclass in its throws clause.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

This Java Card platform class’s functionality is a strict subset of the definition in the JavaTM 2 Platform

RemoteException36()

public RemoteException()

Constructs a RemoteException.

Provides a framework of classes and interfaces for building, communicating with and working with Java Card
technology-based applets. These classes and interfaces provide the minimum required functionality for a Java
Card environment. If additional functionality is desired, for example to specialize the card for a particular
market, other frameworks would need to be added.

The key classes and interfaces in this package are:

• AID-encapsulates the Application Identifier (AID) associated with an applet.

• APDU-provides methods for controlling card input and output.

• Applet-the base class for all Java Card technology-based applets on the card. It provides methods for

working with applets to be loaded onto, installed into and executed on a Java Card technology-compliant
smart card.

• CardException, CardRuntimeException-provide functionality similar to

java.lang.Exception and java.lang.RuntimeException in the standard Java programming
language, but specialized for the card environment.

• ISO7816-provides important constants for working with input and output data.

• JCSystem-provides methods for controlling system functions such as transaction management, transient

objects, object deletion mechanism, resource management, and inter-applet object sharing.

• MultiSelectable-provides methods that support advanced programming techniques with logical

channels.

• Shareable-provides a mechanism that lets objects that implement this interface be shared across an

applet firewall.

• Util-provides convenient methods for working with arrays and array data.

AppletEvent69

ISO781674

MultiSelectable91

PIN97

Shareable102

AID39

The AppletEvent interface provides a callback interface for the Java Card runtime
environment to inform the applet about life cycle events.

ISO7816 encapsulates constants related to ISO 7816-3 and ISO 7816-4.

The MultiSelectable interface identifies the implementing Applet subclass as
being capable of concurrent selections.

This interface represents a PIN.

The Shareable interface serves to identify all shared objects.

This class encapsulates the Application Identifier (AID) associated with an applet.

# Package: javacard.framework
APDU43

Applet62

JCSystem81

OwnerPIN93

Util111

Application Protocol Data Unit (APDU) is the communication format between the card
and the off-card applications.

This abstract class defines an Java Card technology-based applet.

The JCSystem class includes a collection of methods to control applet execution,
resource management, atomic transaction management, object deletion mechanism and
inter-applet object sharing in the Java Card environment.

This class represents an Owner PIN, implements Personal Identification Number
functionality as defined in the PIN interface, and provides the ability to update the PIN
and thus owner functionality.

The Util class contains common utility functions.

APDUException59

CardException70

APDUException represents an APDU related exception.

The CardException class defines a field reason and two accessor methods
getReason() and setReason().

CardRuntimeException72

The CardRuntimeException class defines a field reason and two accessor
methods  getReason() and setReason().

ISOException79

ISOException class encapsulates an ISO 7816-4 response status word as its
reason code.

PINException100

PINException represents a OwnerPIN class access-related exception.

SystemException103

SystemException represents a JCSystem class related exception.

TransactionException106 TransactionException represents an exception in the transaction subsystem.

UserException109

UserException represents a User exception.

+--javacard.framework.AID

## public class AID

This class encapsulates the Application Identifier (AID) associated with an applet. An AID is defined in ISO
7816-5 to be a sequence of bytes between 5 and 16 bytes in length.

The Java Card runtime environment creates instances of AID class to identify and manage every applet on the
card. Applets need not create instances of this class. An applet may request and use the Java Card runtime
environment-owned instances to identify itself and other applet instances.
Java Card runtime environment-owned instances of AID are permanent Java Card runtime environment Entry
Point Objects and can be accessed from any applet context. References to these permanent objects can be stored
and re-used.
An applet instance can obtain a reference to Java Card runtime environment-owned instances of its own AID
object by using the JCSystem.getAID() method and another applet’s AID object via the
JCSystem.lookupAID() method.
An applet uses AID instances to request to share another applet’s object or to control access to its own shared
object from another applet. See Runtime Environment Specification for the Java Card Platform, section 6.2 for
details.

See Also: JCSystem81, SystemException103

AID40(byte[] bArray, short offset, byte length)

 boolean equals40(byte[] bArray, short offset, byte length)
 boolean equals40(Object25 an Object)

 byte getBytes41(byte[] dest, short offset)
 byte getPartialBytes41(short aidOffset, byte[] dest, short oOffset,

byte oLength)

 boolean partialEquals42(byte[] bArray, short offset, byte length)
 boolean RIDEquals42(AID39 otherAID)

AID(byte[] bArray, short offset, byte length)

AID(byte[] bArray, short offset, byte length)

public AID(byte[] bArray, short offset, byte length)

throws SystemException, NullPointerException, ArrayIndexOutOfBoundsException, Sec
urityException

The Java Card runtime environment uses this constructor to create a new AID instance encapsulating the
specified AID bytes.

bArray - the byte array containing the AID bytes

offset - the start of AID bytes in bArray

length - the length of the AID bytes in bArray

SecurityException29 - if the bArray array is not accessible in the caller’s context
SystemException103 - with the following reason code:
• SystemException.ILLEGAL_VALUE if the length parameter is less than 5 or greater than

ArrayIndexOutOfBoundsException13 - if the offset parameter or length parameter is
negative or if offset+length is greater than the length of the bArray parameter

equals(Object25 an Object)

public final boolean equals(Object25 an Object)

Compares the AID bytes in this AID instance to the AID bytes in the specified object. The result is true
if and only if the argument is not null and is an AID object that encapsulates the same AID bytes as this
object.

Overrides: equals25 in class Object25

an Object - the object to compare this AID against

Returns: true if the AID byte values are equal, false otherwise

SecurityException29 - if an Object object is not accessible in the caller’s context

equals(byte[] bArray, short offset, byte length)

public final boolean equals(byte[] bArray, short offset, byte length)

getBytes(byte[] dest, short offset)

Checks if the specified AID bytes in bArray are the same as those encapsulated in this AID object. The
result is true if and only if the bArray argument is not null and the AID bytes encapsulated in this
AID object are equal to the specified AID bytes in bArray.

bArray - containing the AID bytes

offset - within bArray to begin

length - of AID bytes in bArray

Returns: true if equal, false otherwise

SecurityException29 - if the bArray array is not accessible in the caller’s context
ArrayIndexOutOfBoundsException13 - if the offset parameter or length parameter is
negative or if offset+length is greater than the length of the bArray parameter

getBytes(byte[] dest, short offset)

public final byte getBytes(byte[] dest, short offset)

throws NullPointerException, ArrayIndexOutOfBoundsException, SecurityException

Called to get all the AID bytes encapsulated within AID object.

dest - byte array to copy the AID bytes

offset - within dest where the AID bytes begin

Returns: the length of the AID bytes

SecurityException29 - if the dest array is not accessible in the caller’s context
NullPointerException23 - if the dest parameter is null
ArrayIndexOutOfBoundsException13 - if the offset parameter is negative or
offset+length of AID bytes is greater than the length of the dest array

getPartialBytes(short aidOffset, byte[] dest, short oOffset, byte oLength)

public final byte getPartialBytes(short aidOffset, byte[] dest, short oOffset, byte

oLength)
throws NullPointerException, ArrayIndexOutOfBoundsException, SecurityException

Called to get part of the AID bytes encapsulated within the AID object starting at the specified offset for the
specified length.

aidOffset - offset within AID array to begin copying bytes

dest - the destination byte array to copy the AID bytes into

oOffset - offset within dest where the output bytes begin

oLength - the length of bytes requested in dest. 0 implies a request to copy all remaining AID
bytes.

Returns: the actual length of the bytes returned in dest

partialEquals(byte[] bArray, short offset, byte length)

SecurityException29 - if the dest array is not accessible in the caller’s context
NullPointerException23 - if the dest parameter is null
ArrayIndexOutOfBoundsException13 - if the aidOffset parameter is negative or greater
than the length of the encapsulated AID bytes or the oOffset parameter is negative or
oOffset+length of bytes requested is greater than the length of the dest array

partialEquals(byte[] bArray, short offset, byte length)

public final boolean partialEquals(byte[] bArray, short offset, byte length)

Checks if the specified partial AID byte sequence matches the first length bytes of the encapsulated AID
bytes within this AID object. The result is true if and only if the bArray argument is not null and
the input length is less than or equal to the length of the encapsulated AID bytes within this AID object
and the specified bytes match.

bArray - containing the partial AID byte sequence

offset - within bArray to begin

length - of partial AID bytes in bArray

Returns: true if equal, false otherwise

SecurityException29 - if the bArray array is not accessible in the caller’s context
ArrayIndexOutOfBoundsException13 - if the offset parameter or length parameter is
negative or if offset+length is greater than the length of the bArray parameter

RIDEquals(AID39 otherAID)

public final boolean RIDEquals(AID39 otherAID)

Checks if the RID (National Registered Application provider identifier) portion of the encapsulated AID
bytes within the otherAID object matches that of this AID object. The first 5 bytes of an AID byte
sequence is the RID. See ISO 7816-5 for details. The result is true if and only if the argument is not null
and is an AID object that encapsulates the same RID bytes as this object.

otherAID - the AID to compare against

Returns: true if the RID bytes match, false otherwise

SecurityException29 - if the otherAID object is not accessible in the caller’s context

+--javacard.framework.APDU

## public final class APDU

Application Protocol Data Unit (APDU) is the communication format between the card and the off-card
applications. The format of the APDU is defined in ISO specification 7816-4.

This class only supports messages which conform to the structure of command and response defined in ISO
7816-4. The behavior of messages which use proprietary structure of messages is undefined. This class
optionally supports extended length fields but only when the currently selected applet implements the
javacardx.apdu.ExtendedLength interface.
The APDU object is owned by the Java Card runtime environment. The APDU class maintains a byte array buffer
which is used to transfer incoming APDU header and data bytes as well as outgoing data. The buffer length
must be at least 133 bytes ( 5 bytes of header and 128 bytes of data ). The Java Card runtime environment must
zero out the APDU buffer before each new message received from the CAD.
The Java Card runtime environment designates the APDU object as a temporary Java Card runtime environment
Entry Point Object (See Runtime Environment Specification for the Java Card Platform, section 6.2.1 for
details). A temporary Java Card runtime environment Entry Point Object can be accessed from any applet
context. References to these temporary objects cannot be stored in class variables or instance variables or array
components.

The Java Card runtime environment similarly marks the APDU buffer as a global array (See Runtime
Environment Specification for the Java Card Platform, section 6.2.2 for details). A global array can be accessed
from any applet context. References to global arrays cannot be stored in class variables or instance variables or
array components.
The applet receives the APDU instance to process from the Java Card runtime environment in the
Applet.process(APDU) method, and the first five header bytes [ CLA, INS, P1, P2, P3 ] are available in
the APDU buffer. (The header format is the ISO7816-4 defined 7 byte extended APDU format with a 3 byte Lc
field when the Lc field in the incoming APDU header is 3 bytes long).
The APDU class API is designed to be transport protocol independent. In other words, applets can use the same
APDU methods regardless of whether the underlying protocol in use is T=0 or T=1 (as defined in ISO 7816-3).

The incoming APDU data size may be bigger than the APDU buffer size and may therefore need to be read in
portions by the applet. Similarly, the outgoing response APDU data size may be bigger than the APDU buffer
size and may need to be written in portions by the applet. The APDU class has methods to facilitate this.
For sending large byte arrays as response data, the APDU class provides a special method sendBytesLong()
which manages the APDU buffer.

// The purpose of this example is to show most of the methods
// in use and not to depict any particular APDU processing

class MyApplet extends javacard.framework.Applet{
// ...
public void process(APDU apdu){

// ...
byte[] buffer = apdu.getBuffer();
byte cla = buffer[ISO7816.OFFSET_CLA];
byte ins = buffer[ISO7816.OFFSET_INS];
...
// assume this command has incoming data
// Lc tells us the incoming apdu command length
short bytesLeft = (short) (buffer[ISO7816.OFFSET_LC] & `0x00FF`);
if (bytesLeft < (short)55) ISOException.throwIt( ISO7816.SW_WRONG_LENGTH );

short readCount = apdu.setIncomingAndReceive();
while ( bytesLeft > 0){

// process bytes in buffer[5] to buffer[readCount+4];
bytesLeft -= readCount;
readCount = apdu.receiveBytes ( ISO7816.OFFSET_CDATA );

//
//...
//
// Note that for a short response as in the case illustrated here
// the three APDU method calls shown : setOutgoing(),setOutgoingLength() & sendBytes()
// could be replaced by one APDU method call : setOutgoingAndSend().

// construct the reply APDU
short le = apdu.setOutgoing();
if (le < (short)2) ISOException.throwIt( ISO7816.SW_WRONG_LENGTH );
apdu.setOutgoingLength( (short)3 );

// build response data in apdu.buffer[ 0.. out Count-1 ];
buffer[0] = (byte)1; buffer[1] = (byte)2; buffer[3] = (byte)3;
apdu.sendBytes ( (short)0 , (short)3 );
// return good complete status 90 00

// ...

The APDU class also defines a set of STATE_.. constants which represent the various processing states of the
APDU object based on the methods invoked and the state of the data transfers. The getCurrentState()
method returns the current state.

Note that the state number assignments are ordered as follows: STATE_INITIAL <
STATE_PARTIAL_INCOMING < STATE_FULL_INCOMING < STATE_OUTGOING <
STATE_OUTGOING_LENGTH_KNOWN < STATE_PARTIAL_OUTGOING <
STATE_FULL_OUTGOING.

The following are processing error states and have negative state number assignments :
STATE_ERROR_NO_T0_GETRESPONSE, STATE_ERROR_T1_IFD_ABORT, STATE_ERROR_IO and
STATE_ERROR_NO_T0_REISSUE.

• The method descriptions use the ISO7816-4 notation for the various APDU I/O cases of input and output

directions. For example - T=0 (Case 2S) protocol - refers to short length outbound only case using the T=0
protocol. The perspective of the notation used in the method descriptions is that of the card(ICC) as seen at
the transport layer(TPDU). External transformations of the APDU I/O case may have occurred at the CAD
and therefore not visible to the card.

See Also: APDUException59, ISOException79

static byte PROTOCOL_MEDIA_CONTACTLESS_TYPE_A46
static byte PROTOCOL_MEDIA_CONTACTLESS_TYPE_B46
static byte PROTOCOL_MEDIA_DEFAULT46
static byte PROTOCOL_MEDIA_MASK46
static byte PROTOCOL_MEDIA_USB46
static byte PROTOCOL_T046
static byte PROTOCOL_T146
static byte PROTOCOL_TYPE_MASK46
static byte STATE_ERROR_IO47
static byte STATE_ERROR_NO_T0_GETRESPONSE47
static byte STATE_ERROR_NO_T0_REISSUE47
static byte STATE_ERROR_T1_IFD_ABORT47
static byte STATE_FULL_INCOMING47
static byte STATE_FULL_OUTGOING47
static byte STATE_INITIAL47
static byte STATE_OUTGOING47
static byte STATE_OUTGOING_LENGTH_KNOWN47
static byte STATE_PARTIAL_INCOMING48
static byte STATE_PARTIAL_OUTGOING48

 byte[] getBuffer48()
static byte getCLAChannel48()
static APDU43 getCurrentAPDU48()
static byte[] getCurrentAPDUBuffer49()

 byte getCurrentState49()
static short getInBlockSize49()

 short getIncomingLength50()
 byte getNAD50()
 short getOffsetCdata50()
static short getOutBlockSize50()
static byte getProtocol51()

 boolean is CommandChainingCLA51()
 boolean isISOInterindustryCLA51()
 boolean is SecureMessagingCLA51()

 short receiveBytes52(short bOff)
 void sendBytes52(short bOff, short len)
 void sendBytesLong53(byte[] out Data, short bOff, short len)
 short setIncomingAndReceive54()
 short setOutgoing55()
 void setOutgoingAndSend56(short bOff, short len)
 void setOutgoingLength57(short len)
 short setOutgoingNoChaining57()

static void waitExtension58()

PROTOCOL_MEDIA_CONTACTLESS_TYPE_A

public static final byte PROTOCOL_MEDIA_CONTACTLESS_TYPE_A

Transport protocol Media - Contactless Type A

PROTOCOL_MEDIA_CONTACTLESS_TYPE_B

public static final byte PROTOCOL_MEDIA_CONTACTLESS_TYPE_B

Transport protocol Media - Contactless Type B

PROTOCOL_MEDIA_DEFAULT

public static final byte PROTOCOL_MEDIA_DEFAULT

Transport protocol Media - Contacted Asynchronous Half Duplex

PROTOCOL_MEDIA_MASK

public static final byte PROTOCOL_MEDIA_MASK

Media nibble mask in protocol byte

PROTOCOL_MEDIA_USB

public static final byte PROTOCOL_MEDIA_USB

Transport protocol Media - USB

PROTOCOL_T0

public static final byte PROTOCOL_T0

ISO 7816 transport protocol type T=0.

PROTOCOL_T1

public static final byte PROTOCOL_T1

ISO 7816 transport protocol type T=1. This constant is also used to denote the T=CL variant for contactless
cards defined in ISO14443-4.

PROTOCOL_TYPE_MASK

public static final byte PROTOCOL_TYPE_MASK

Type nibble mask in protocol byte

STATE_ERROR_IO

STATE_ERROR_IO

public static final byte STATE_ERROR_IO

APDUException.IO_ERROR has been thrown.

STATE_ERROR_NO_T0_GETRESPONSE

public static final byte STATE_ERROR_NO_T0_GETRESPONSE

APDUException.NO_T0_GETRESPONSE has been thrown.

STATE_ERROR_NO_T0_REISSUE

public static final byte STATE_ERROR_NO_T0_REISSUE

APDUException.NO_T0_REISSUE has been thrown.

STATE_ERROR_T1_IFD_ABORT

public static final byte STATE_ERROR_T1_IFD_ABORT

APDUException.T1_IFD_ABORT has been thrown.

STATE_FULL_INCOMING

public static final byte STATE_FULL_INCOMING

This is the state of a APDU object when all the incoming data been received.

STATE_FULL_OUTGOING

public static final byte STATE_FULL_OUTGOING

This is the state of a APDU object when all outbound data has been transferred.

STATE_INITIAL

public static final byte STATE_INITIAL

This is the state of a new APDU object when only the command header is valid.

STATE_OUTGOING

public static final byte STATE_OUTGOING

This is the state of a new APDU object when data transfer mode is outbound but length is not yet known.

STATE_OUTGOING_LENGTH_KNOWN

public static final byte STATE_OUTGOING_LENGTH_KNOWN

This is the state of a APDU object when data transfer mode is outbound and outbound length is known.

STATE_PARTIAL_INCOMING

STATE_PARTIAL_INCOMING

public static final byte STATE_PARTIAL_INCOMING

This is the state of a APDU object when incoming data has partially been received.

STATE_PARTIAL_OUTGOING

public static final byte STATE_PARTIAL_OUTGOING

This is the state of a APDU object when some outbound data has been transferred but not all.

getBuffer()

public byte[] getBuffer()

Returns the APDU buffer byte array.

• References to the APDU buffer byte array may be stored in local variables or method parameters.

• References to the APDU buffer byte array cannot be stored in class variables or instance variables or
array components. See Runtime Environment Specification for the Java Card Platform, section 6.2.2
for details.

Returns: byte array containing the APDU buffer

getCLAChannel()

public static byte getCLAChannel()

Returns the logical channel number associated with the current APDU command based on the CLA byte. A
number in the range 0-19 based on the CLA byte encoding is returned if the command contains logical
channel encoding. If the command does not contain logical channel information, 0 is returned. See Runtime
Environment Specification for the Java Card Platform, section 4.3 for encoding details.

Returns: logical channel number, if present, within the CLA byte, 0 otherwise

getCurrentAPDU()

public static APDU43 getCurrentAPDU()

This method is called during the Applet.process(APDU) method to obtain a reference to the current
APDU object. This method can only be called in the context of the currently selected applet.

• Do not call this method directly or indirectly from within a method invoked remotely via Java Card RMI

method invocation from the client. The APDU object and APDU buffer are reserved for use by
RMIService. Remote method parameter data may become corrupted.

Returns: the current APDU object being processed

SecurityException29 - if

getCurrentAPDUBuffer()

• the current context is not the context of the currently selected applet instance or

• this method was not called, directly or indirectly, from the applet’s process method (called directly by

the Java Card runtime environment), or

• the method is called during applet installation or deletion.

getCurrentAPDUBuffer()

public static byte[] getCurrentAPDUBuffer()

This method is called during the Applet.process(APDU) method to obtain a reference to the current
APDU buffer. This method can only be called in the context of the currently selected applet.

• Do not call this method directly or indirectly from within a method invoked remotely via Java Card RMI

method invocation from the client. The APDU object and APDU buffer are reserved for use by
RMIService. Remote method parameter data may become corrupted.

Returns: the APDU buffer of the APDU object being processed

SecurityException29 - if
• the current context is not the context of the currently selected applet or

• this method was not called, directly or indirectly, from the applet’s process method (called directly by

the Java Card runtime environment), or

• the method is called during applet installation or deletion.

getCurrentState()

public byte getCurrentState()

This method returns the current processing state of the APDU object. It is used by the BasicService
class to help services collaborate in the processing of an incoming APDU command. Valid codes are listed
in STATE_* constants above. See STATE_INITIAL47.
Returns: the current processing state of the APDU

See Also: javacard.framework.service.BasicService119

getInBlockSize()

public static short getInBlockSize()

Returns the configured incoming block size. In T=1 protocol, this corresponds to IFSC (information field
size for ICC), the maximum size of incoming data blocks into the card. In T=0 protocol, this method returns
1. IFSC is defined in ISO 7816-3.

This information may be used to ensure that there is enough space remaining in the APDU buffer when
receiveBytes() is invoked.

• On receiveBytes() the bOff param should account for this potential blocksize.

Returns: incoming block size setting

See Also: receiveBytes(short)52

getIncomingLength()

getIncomingLength()

public short getIncomingLength()

Returns the incoming data length(Lc). This method can be invoked whenever inbound data processing
methods can be invoked during case 1, 3 or 4 processing. It is most useful for an extended length enabled
applet to avoid  parsing the variable length Lc format in the APDU header.

Returns: the incoming byte length indicated by the Lc field in the APDU header. Return 0 if no incoming

data (Case 1)

• APDUException.ILLEGAL_USE if setIncomingAndReceive() not called or if

See Also: getOffsetCdata()50

getNAD()

public byte getNAD()

Returns the Node Address byte (NAD) in T=1 protocol, and 0 in T=0 protocol. This may be used as
additional information to maintain multiple contexts.

Returns: NAD transport byte as defined in ISO 7816-3

getOffsetCdata()

public short getOffsetCdata()

Returns the offset within the APDU buffer for incoming command data. This method can be invoked
whenever inbound data processing methods can be invoked during case 1, 3 or 4 processing. It is most
useful for an extended  length enabled applet to avoid parsing the variable length Lc format in the APDU
header.

Returns: the offset within the APDU buffer for incoming command data from the previous call to

setIncomingAndReceive() method. The value returned is either 5 (Lc is 1 byte), or 7 (when Lc
is 3 bytes)

• APDUException.ILLEGAL_USE if setIncomingAndReceive() not called or if

See Also: getIncomingLength()50

getOutBlockSize()

public static short getOutBlockSize()

Returns the configured outgoing block size. In T=1 protocol, this corresponds to IFSD (information field
size for interface device), the maximum size of outgoing data blocks to the CAD. In T=0 protocol, this
method returns 258 (accounts for 2 status bytes). IFSD is defined in ISO 7816-3.

getProtocol()

This information may be used prior to invoking the setOutgoingLength() method, to limit the length
of outgoing messages when BLOCK CHAINING is not allowed.

• On setOutgoingLength() the len param should account for this potential blocksize.

Returns: outgoing block size setting

See Also: setOutgoingLength(short)57

getProtocol()

public static byte getProtocol()

Returns the ISO 7816 transport protocol type, T=1 or T=0 in the low nibble and the transport media in the
upper nibble in use.

Returns: the protocol media and type in progress Valid nibble codes are listed in PROTOCOL_* constants

above. See PROTOCOL_T046.

is CommandChainingCLA()

public boolean is CommandChainingCLA()

Returns whether the current APDU command is the first or part of a command chain. Bit b5 of the CLA byte
if set, indicates that the APDU is the first or part of a chain of commands. See Runtime Environment
Specification for the Java Card Platform, section 4.3 for encoding details.

Returns: true if this APDU is not the last APDU of a command chain, false otherwise.

isISOInterindustryCLA()

public boolean isISOInterindustryCLA()

Returns whether the current APDU command CLA byte corresponds to an interindustry command as
defined in ISO 7816-4:2005 specification. Bit b8 of the CLA byte if 0, indicates that the APDU is an
interindustry command.

Returns: true if this APDU CLA byte corresponds to an interindustry command, false otherwise.

is SecureMessagingCLA()

public boolean is SecureMessagingCLA()

Returns true if the encoding of the current APDU command based on the CLA byte indicates secure
messaging. The secure messaging information is in bits (b4,b3) for commands with origin channel numbers
0-3, and in bit b6 for origin channel numbers 4-19. See Runtime Environment Specification for the Java
Card Platform, section 4.3 for encoding details.

Returns: true if the secure messaging bit(s) is(are) nonzero, false otherwise

receiveBytes(short bOff)

receiveBytes(short bOff)

public short receiveBytes(short bOff)

Gets as many data bytes as will fit without APDU buffer overflow, at the specified offset bOff. Gets all the
remaining bytes if they fit.

• The space in the buffer must allow for incoming block size.

• In T=1 protocol, if all the remaining bytes do not fit in the buffer, this method may return less bytes than

the maximum incoming block size (IFSC).

• In T=0 protocol, if all the remaining bytes do not fit in the buffer, this method may return less than a full

buffer of bytes to optimize and reduce protocol overhead.

• In T=1 protocol, if this method throws an APDUException with T1_IFD_ABORT reason code, the
Java Card runtime environment will restart APDU command processing using the newly received
command. No more input data can be received. No output data can be transmitted. No error status
response can be returned.

• This method sets the state of the APDU object to STATE_PARTIAL_INCOMING if all incoming bytes

are not received.

• This method sets the state of the APDU object to STATE_FULL_INCOMING if all incoming bytes are

received.

bOff - the offset into APDU buffer

Returns: number of bytes read. Returns 0 if no bytes are available

• APDUException.ILLEGAL_USE if setIncomingAndReceive() not called or if

• APDUException.BUFFER_BOUNDS if not enough buffer space for incoming block size.

See Also: getInBlockSize()49

sendBytes(short bOff, short len)

public void sendBytes(short bOff, short len)

Sends len more bytes from APDU buffer at specified offset bOff.

If the last part of the response is being sent by the invocation of this method, the APDU buffer must not be
altered. If the data is altered, incorrect output may be sent to the CAD. Requiring that the buffer not be
altered allows the implementation to reduce protocol overhead by transmitting the last part of the response
along with the status bytes.

sendBytesLong(byte[] out Data, short bOff, short len)

• If setOutgoingNoChaining() was invoked, output block chaining must not be used.

• In T=0 protocol, if setOutgoingNoChaining() was invoked, Le bytes must be transmitted before
(ISO7816.SW_BYTES_REMAINING_00+remaining bytes) response status is returned.

• In T=0 protocol, if this method throws an APDUException with NO_T0_GETRESPONSE or

NO_T0_REISSUE reason code, the Java Card runtime environment will restart APDU command
processing using the newly received command. No more output data can be transmitted. No error status
response can be returned.

• In T=1 protocol, if this method throws an APDUException with T1_IFD_ABORT reason code, the
Java Card runtime environment will restart APDU command processing using the newly received
command. No more output data can be transmitted. No error status response can be returned.

• This method sets the state of the APDU object to STATE_PARTIAL_OUTGOING if all outgoing bytes

have not been sent.

• This method sets the state of the APDU object to STATE_FULL_OUTGOING if all outgoing bytes have

been sent.

bOff - the offset into APDU buffer

len - the length of the data in bytes to send

• APDUException.ILLEGAL_USE if setOutgoingLength() not called or

setOutgoingAndSend() previously invoked or response byte count exceeded or if
APDUException.NO_T0_GETRESPONSE or APDUException.NO_T0_REISSUE or
APDUException.T1_IFD_ABORT previously thrown.

• APDUException.BUFFER_BOUNDS if bOff is negative or len is negative or bOff+len

exceeds the buffer size.

• APDUException.NO_T0_GETRESPONSE if T=0 protocol is in use and the CAD does not
respond to (ISO7816.SW_BYTES_REMAINING_00+count) response status with GET
RESPONSE command on the same origin logical channel number as that of the current APDU
command.

• APDUException.NO_T0_REISSUE if T=0 protocol is in use and the CAD does not respond to
(ISO7816.SW_CORRECT_LENGTH_00+count) response status by re-issuing same APDU
command on the same origin logical channel number as that of the current APDU command with the
corrected length.

See Also: setOutgoing()55, setOutgoingNoChaining()57

sendBytesLong(byte[] out Data, short bOff, short len)

public void sendBytesLong(byte[] out Data, short bOff, short len)

throws APDUException, SecurityException

Sends len more bytes from out Data byte array starting at specified offset bOff.

setIncomingAndReceive()

If the last of the response is being sent by the invocation of this method, the APDU buffer must not be
altered. If the data is altered, incorrect output may be sent to the CAD. Requiring that the buffer not be
altered allows the implementation to reduce protocol overhead by transmitting the last part of the response
along with the status bytes.

The Java Card runtime environment may use the APDU buffer to send data to the CAD.

• If setOutgoingNoChaining() was invoked, output block chaining must not be used.

• In T=0 protocol, if setOutgoingNoChaining() was invoked, Le bytes must be transmitted before
(ISO7816.SW_BYTES_REMAINING_00+remaining bytes) response status is returned.

• In T=0 protocol, if this method throws an APDUException with NO_T0_GETRESPONSE or

NO_T0_REISSUE reason code, the Java Card runtime environment will restart APDU command
processing using the newly received command. No more output data can be transmitted. No error status
response can be returned.

• In T=1 protocol, if this method throws an APDUException with T1_IFD_ABORT reason code, the
Java Card runtime environment will restart APDU command processing using the newly received
command. No more output data can be transmitted. No error status response can be returned.

• This method sets the state of the APDU object to STATE_PARTIAL_OUTGOING if all outgoing bytes

have not been sent.

• This method sets the state of the APDU object to STATE_FULL_OUTGOING if all outgoing bytes have

been sent.

out Data - the source data byte array

bOff - the offset into OutData array

len - the byte length of the data to send

SecurityException29 - if the out Data array is not accessible in the caller’s context
• APDUException.ILLEGAL_USE if setOutgoingLength() not called or

setOutgoingAndSend() previously invoked or response byte count exceeded or if
APDUException.NO_T0_GETRESPONSE or APDUException.NO_T0_REISSUE or
APDUException.NO_T0_REISSUE previously thrown.

• APDUException.NO_T0_GETRESPONSE if T=0 protocol is in use and CAD does not respond
to (ISO7816.SW_BYTES_REMAINING_00+count) response status with GET RESPONSE
command on the same origin logical channel number as that of the current APDU command.

See Also: setOutgoing()55, setOutgoingNoChaining()57

setIncomingAndReceive()

public short setIncomingAndReceive()

setOutgoing()

This is the primary receive method. Calling this method indicates that this APDU has incoming data. This
method gets as many bytes as will fit without buffer overflow in the APDU buffer following the header. It
gets all the incoming bytes if they fit.

This method should only be called on a case 3 or case 4 command, otherwise erroneous behavior may
result.

• In T=0 ( Case 3&4 ) protocol, the P3 param is assumed to be Lc.

• Data is read into the buffer at offset 5 for normal APDU semantics.

• Data is read into the buffer at offset 7 for an extended length APDU (Case 3E/4E).

• In T=1 protocol, if all the incoming bytes do not fit in the buffer, this method may return less bytes than

the maximum incoming block size (IFSC).

• In T=0 protocol, if all the incoming bytes do not fit in the buffer, this method may return less than a full

buffer of bytes to optimize and reduce protocol overhead.

• This method sets the transfer direction to be inbound and calls receiveBytes(5) for normal

semantics or receiveBytes(7) for extended semantics.

• This method may only be called once in a Applet.process() method.

• This method sets the state of the APDU object to STATE_PARTIAL_INCOMING if all incoming bytes

are not received.

• This method sets the state of the APDU object to STATE_FULL_INCOMING if all incoming bytes are

received.

Returns: number of data bytes read. The Le byte, if any, is not included in the count. Returns 0 if no bytes

are available.

• APDUException.ILLEGAL_USE if setIncomingAndReceive() already invoked or if

See Also: getIncomingLength()50, getOffsetCdata()50

setOutgoing()

public short setOutgoing()

This method is used to set the data transfer direction to outbound and to obtain the expected length of
response (Le). This method should only be called on a case 2 or case 4 command, otherwise erroneous
behavior may result.

Notes.

• On a case 4 command, the setIncomingAndReceive() must be invoked prior to calling this

method. Otherwise, erroneous behavior may result in T=0 protocol.

• Any remaining incoming data will be discarded.

setOutgoingAndSend(short bOff, short len)

• In T=0 (Case 4S) protocol, this method will return 256 with normal semantics.

• In T=0 (Case 2E, 4S) protocol, this method will return 32767 when the currently selected applet

implements the javacardx.apdu.ExtendedLength interface.

• In T=1 (Case 2E, 4E) protocol, this method will return 32767 when the Le field in the APDU command
is `0x0000` and the currently selected applet implements the javacardx.apdu.ExtendedLength
interface.

• This method sets the state of the APDU object to STATE_OUTGOING.

Returns: Le, the expected length of response

• APDUException.ILLEGAL_USE if this method, or setOutgoingNoChaining() method

already invoked.

setOutgoingAndSend(short bOff, short len)

public void setOutgoingAndSend(short bOff, short len)

This is the “convenience” send method. It provides for the most efficient way to send a short response
which fits in the buffer and needs the least protocol overhead. This method is a combination of
setOutgoing(), setOutgoingLength( len ) followed by sendBytes ( bOff, len ).
In addition, once this method is invoked, sendBytes() and sendBytesLong() methods cannot be
invoked and the APDU buffer must not be altered.

Sends len byte response from the APDU buffer starting at the specified offset bOff.

• No other APDU send methods can be invoked.

• The APDU buffer must not be altered. If the data is altered, incorrect output may be sent to the CAD.

• The actual data transmission may only take place on return from Applet.process()

• This method sets the state of the APDU object to STATE_FULL_OUTGOING.

bOff - the offset into APDU buffer

len - the bytelength of the data to send

• APDUException.ILLEGAL_USE if setOutgoing() or setOutgoingAndSend()

previously invoked.

• APDUException.BAD_LENGTH if len is negative or greater than 256 and the currently selected

applet does not implement the javacardx.apdu.ExtendedLength interface.

setOutgoingLength(short len)

setOutgoingLength(short len)

public void setOutgoingLength(short len)

Sets the actual length of response data. If a length of 0 is specified, no data will be output.

• In T=0 (Case 2&4) protocol, the length is used by the Java Card runtime environment to prompt the

CAD for GET RESPONSE commands.

• This method sets the state of the APDU object to STATE_OUTGOING_LENGTH_KNOWN.

len - the length of response data

• APDUException.ILLEGAL_USE if setOutgoing() or setOutgoingNoChaining()
not called or if setOutgoingAndSend() already invoked, or this method already invoked.

• APDUException.BAD_LENGTH if any one of the following is true:

• len is negative.

• len is greater than 256 and the currently selected applet does not implement the

javacardx.apdu.ExtendedLength interface.

• T=0 protocol is in use, non BLOCK CHAINED data transfer is requested and len is greater than

256.

• T=1 protocol is in use, non BLOCK CHAINED data transfer is requested and len is greater than
(IFSD-2), where IFSD is the Outgoing Block Size. The -2 accounts for the status bytes in T=1.

• APDUException.NO_T0_GETRESPONSE if T=0 protocol is in use and the CAD does not
respond to (ISO7816.SW_BYTES_REMAINING_00+count) response status with GET
RESPONSE command on the same origin logical channel number as that of the current APDU
command.

• APDUException.NO_T0_REISSUE if T=0 protocol is in use and the CAD does not respond to
(ISO7816.SW_CORRECT_LENGTH_00+count) response status by re-issuing same APDU
command on the same origin logical channel number as that of the current APDU command with the
corrected length.

See Also: getOutBlockSize()50

setOutgoingNoChaining()

public short setOutgoingNoChaining()

This method is used to set the data transfer direction to outbound without using BLOCK CHAINING (See
ISO 7816-3/4) and to obtain the expected length of response (Le). This method should be used in place of
the setOutgoing() method by applets which need to be compatible with legacy CAD/terminals which
do not support ISO 7816-3/4 defined block chaining. See Runtime Environment Specification for the Java
Card Platform, section 9.4 for details.

Notes.

waitExtension()

• On a case 4 command, the setIncomingAndReceive() must be invoked prior to calling this

method. Otherwise, erroneous behavior may result in T=0 protocol.

• Any remaining incoming data will be discarded.

• In T=0 (Case 4S) protocol, this method will return 256 with normal semantics.

• In T=0 (Case 2E, 4S) protocol, this method will return 256 when the currently selected applet

implements the javacardx.apdu.ExtendedLength interface.

• When this method is used, the waitExtension() method cannot be used.

• In T=1 protocol, retransmission on error may be restricted.

• In T=0 protocol, the outbound transfer must be performed without using

(ISO7816.SW_BYTES_REMAINING_00+count) response status chaining.

• In T=1 protocol, the outbound transfer must not set the More(M) Bit in the PCB of the I block. See ISO

7816-3.

• This method sets the state of the APDU object to STATE_OUTGOING.

Returns: Le, the expected length of response data

• APDUException.ILLEGAL_USE if this method, or setOutgoing() method already invoked.

• APDUException.IO_ERROR on I/O error

waitExtension()

public static void waitExtension()

Requests additional processing time from CAD. The implementation should ensure that this method needs
to be invoked only under unusual conditions requiring excessive processing times.

• In T=0 protocol, a NULL procedure byte is sent to reset the work waiting time (see ISO 7816-3).

• In T=1 protocol, the implementation needs to request the same T=0 protocol work waiting time

quantum by sending a T=1 protocol request for wait time extension(see ISO 7816-3).

• If the implementation uses an automatic timer mechanism instead, this method may do nothing.

• APDUException.ILLEGAL_USE if setOutgoingNoChaining() previously invoked.

+--javacard.framework.APDUException

## public class APDUException extends CardRuntimeException72

APDUException represents an APDU related exception.

The APDU class throws Java Card runtime environment-owned instances of APDUException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

See Also: APDU43

static short BAD_LENGTH60
static short BUFFER_BOUNDS60
static short ILLEGAL_USE60
static short IO_ERROR60
static short NO_T0_GETRESPONSE60
static short NO_T0_REISSUE60
static short T1_IFD_ABORT61

APDUException61(short reason)

static void throwIt61(short reason)

BAD_LENGTH

public static final short BAD_LENGTH

This reason code is used by the APDU.setOutgoingLength() method to indicate
APDUException.BAD_LENGTH if len is negative, or greater than 256 and the currently selected applet
does not implement the javacardx.apdu.ExtendedLength interface, or if non BLOCK CHAINED
data transfer is requested and len is greater than (IFSD-2), where IFSD is the Outgoing Block Size. The -2
accounts for the status bytes in T=1.

BUFFER_BOUNDS

public static final short BUFFER_BOUNDS

This reason code is used by the APDU.sendBytes() method to indicate that the sum of buffer offset
parameter and the byte length parameter exceeds the APDU buffer size.

This APDUException reason code indicates that the method should not be invoked based on the current
state of the APDU.

IO_ERROR

public static final short IO_ERROR

This reason code indicates that an unrecoverable error occurred in the I/O transmission layer.

NO_T0_GETRESPONSE

public static final short NO_T0_GETRESPONSE

This reason code indicates that during T=0 protocol, the CAD did not return a GET RESPONSE command
in response to a <61xx> response status to send additional data. The outgoing transfer has been aborted. No
more data or status can be sent to the CAD in this Applet.process() method.

NO_T0_REISSUE

public static final short NO_T0_REISSUE

This reason code indicates that during T=0 protocol, the CAD did not reissue the same APDU command
with the corrected length in response to a <6Cxx> response status  to request command reissue with the

T1_IFD_ABORT

specified length. The outgoing transfer has been aborted. No more data or status can be sent to the CAD in
this Applet.process() method.

T1_IFD_ABORT

public static final short T1_IFD_ABORT

This reason code indicates that during T=1 protocol, the CAD returned an ABORT S-Block command and
aborted the data transfer. The incoming or outgoing transfer has been aborted. No more data can be received
from the CAD. No more data or status can be sent to the CAD in this Applet.process() method.

APDUException(short reason)

public APDUException(short reason)

Constructs an APDUException. To conserve on resources use throwIt() to use the Java Card runtime
environment-owned instance of this class.

reason - the reason for the exception.

Throws the Java Card runtime environment-owned instance of APDUException with the specified

temporary objects cannot be stored in class variables or instance variables or array components. See

APDUException59 - always

+--javacard.framework.Applet

## public abstract class Applet

This abstract class defines an Java Card technology-based applet.

The Applet class must be extended by any applet that is intended to be loaded onto, installed into and
executed on a Java Card technology-compliant smart card.

A compliant Java Card platform may optionally support the ISO7816-4 defined extended length APDU
protocol. The applet subclass must implement the javacardx.apdu.ExtendedLength interface to
access this extended length APDU protocol capability of the javacard.framework.APDU object.
Example usage of Applet

## public class MyApplet extends javacard.framework.Applet{
static byte some ByteArray[];

public static void install( byte[] bArray, short bOffset, byte bLength

) throws ISOExc

eption {

// make all my allocations here, so I do not run
// out of memory later
MyApplet the Applet = new MyApplet();

// check incoming parameter data
byte iLen = bArray[bOffset]; // aid length
bOffset = (short) (bOffset+iLen+1);
byte cLen = bArray[bOffset]; // info length
bOffset = (short) (bOffset+cLen+1);
byte a Len = bArray[bOffset]; // applet data length
// read first applet data byte
byte bLen = bArray[(short)(bOffset+1)];
if ( bLen!=0 ) { some ByteArray = new byte[bLen]; the Applet.register(); return; }
else ISOException.throwIt(ISO7816.SW_FUNC_NOT_SUPPORTED);

public boolean select(){

// selection initialization
some ByteArray[17] = 42; // set selection state
return true;

public void process(APDU apdu) throws ISOException{

byte[] buffer = apdu.getBuffer();
// .. process the incoming data and reply
if ( buffer[ISO7816.OFFSET_CLA] == (byte)0 ) {
switch ( buffer[ISO7816.OFFSET_INS] ) {

case ISO.INS_SELECT:

apdu.setOutgoing();

...
// send response data to select command
short Le =
// assume data containing response bytes in replyData[] array.
if ( Le < ..) ISOException.throwIt( ISO7816.SW_WRONG_LENGTH);
apdu.setOutgoingLength( (short)replyData.length );
apdu.sendBytesLong(replyData, (short) 0, (short)replyData.length);
break;

case ...

See Also: SystemException103, JCSystem81

protected Applet64()

 void deselect64()

Shareable102 getShareableInterfaceObject65(AID39 clientAID, byte parameter)
static void install65(byte[] bArray, short bOffset, byte bLength)

abstract void process66(APDU43 apdu)
protected void register66()

protected void register67(byte[] bArray, short bOffset, byte bLength)

 boolean select67()
protected boolean selectingApplet68()

Applet()

protected Applet()

Only this class’s install() method should create the applet object.

deselect()

public void deselect()

Called by the Java Card runtime environment to inform that this currently selected applet is being
deselected on this logical channel and no applet from the same package is still active on any other logical
channel. After deselection, this logical channel will be closed or another applet (or the same applet) will be
selected on this logical channel. It is called when a SELECT APDU command or a MANAGE CHANNEL
CLOSE APDU command is received by the Java Card runtime environment. This method is invoked prior
to another applet’s or this very applet’s select() method being invoked.

A subclass of Applet should override this method if it has any cleanup or bookkeeping work to be
performed before another applet is selected.

The default implementation of this method provided by Applet class does nothing.

• The javacard.framework.MultiSelectable.deselect() method is not called if this method is invoked.

• Unchecked exceptions thrown by this method are caught by the Java Card runtime environment but the

applet is deselected.

• Transient objects of JCSystem.CLEAR_ON_DESELECT clear event type are cleared to their default

value by the Java Card runtime environment after this method.

• This method is NOT called on reset or power loss.

getShareableInterfaceObject(AID39 clientAID, byte parameter)

getShareableInterfaceObject(AID39 clientAID, byte parameter)

public Shareable102 getShareableInterfaceObject(AID39 clientAID, byte parameter)

Called by the Java Card runtime environment to obtain a shareable interface object from this server applet,
on behalf of a request from a client applet. This method executes in the applet context of this applet
instance. The client applet initiated this request by calling the
JCSystem.getAppletShareableInterfaceObject() method. See Runtime Environment
Specification for the Java Card Platform, section 6.2.4 for details.

• The clientAID parameter is a Java Card runtime environment-owned AID instance. Java Card
runtime environment-owned instances of AID are permanent Java Card runtime environment Entry
Point Objects and can be accessed from any applet context. References to these permanent objects can
be stored and re-used.

clientAID - the AID object of the client applet

parameter - optional parameter byte. The parameter byte may be used by the client to specify which
shareable interface object is being requested.

Returns: the shareable interface object or null

See Also: JCSystem.getAppletShareableInterfaceObject(AID, byte)84

install(byte[] bArray, short bOffset, byte bLength)

public static void install(byte[] bArray, short bOffset, byte bLength)

throws ISOException

To create an instance of the Applet subclass, the Java Card runtime environment will call this static
method first.

The applet should perform any necessary initializations and must call one of the register() methods.
Only one Applet instance can be successfully registered from within this install. The installation is
considered successful when the call to register() completes without an exception. The installation is
deemed unsuccessful if the install method does not call a register() method, or if an exception is
thrown from within the install method prior to the call to a register() method, or if every call to
the register() method results in an exception. If the installation is unsuccessful, the Java Card runtime
environment must perform all the necessary clean up when it receives control. Successful installation
makes the applet instance capable of being selected via a SELECT APDU command.

Installation parameters are supplied in the byte array parameter and must be in a format using length-value
(LV) pairs as defined below:

bArray[bOffset] = length(Li) of instance AID, bArray[bOffset+1..bOffset+Li] = instance

AID bytes,

bArray[bOffset+Li+1]= length(Lc) of control info, bArray[bOffset+Li+2..bOffset+Li+Lc+1]
= control info,
bArray[bOffset+Li+Lc+2] = length(La) of applet data, bArray[bOffset+Li+Lc+3..bOffset+Li

+Lc+La+2] = applet data

In the above format, any of the lengths: Li, Lc or La may be zero. The control information is
implementation dependent.

The bArray object is a global array. If the applet desires to preserve any of this data, it should copy the
data into its own object.

bArray is zeroed by the Java Card runtime environment after the return from the install() method.

process(APDU43 apdu)

References to the bArray object cannot be stored in class variables or instance variables or array
components. See Runtime Environment Specification for the Java Card Platform, section 6.2.2 for details.

The implementation of this method provided by Applet class throws an ISOException with reason
code = ISO7816.SW_FUNC_NOT_SUPPORTED.

• Exceptions thrown by this method after successful installation are caught by the Java Card runtime

environment and processed by the Installer.

bArray - the array containing installation parameters

bOffset - the starting offset in bArray

bLength - the length in bytes of the parameter data in bArray The maximum value of bLength is 127.

ISOException79 - if the install method failed

process(APDU43 apdu)

public abstract void process(APDU43 apdu)

throws ISOException

Called by the Java Card runtime environment to process an incoming APDU command. An applet is
expected to perform the action requested and return response data if any to the terminal.

Upon normal return from this method the Java Card runtime environment sends the ISO 7816-4 defined
success status (90 00) in APDU response. If this method throws an ISOException the Java Card runtime
environment sends the associated reason code as the response status instead.

The Java Card runtime environment zeroes out the APDU buffer before receiving a new APDU command
from the CAD. The five header bytes (or optionally the 7 extended header bytes) of the APDU command
are available in APDU buffer at the time this method is called.

The APDU object parameter is a temporary Java Card runtime environment Entry Point Object. A
temporary Java Card runtime environment Entry Point Object can be accessed from any applet context.
References to these temporary objects cannot be stored in class variables or instance variables or array
components.

• APDU buffer[5..] should not be written prior to invoking the APDU.setIncomingAndReceive()

method if incoming data is expected. Altering the APDU buffer[5..] could corrupt incoming data.

apdu - the incoming APDU object

ISOException79 - with the response bytes per ISO 7816-4

See Also: APDU43

register()

protected final void register()

register(byte[] bArray, short bOffset, byte bLength)

This method is used by the applet to register this applet instance with the Java Card runtime environment
and to assign the Java Card platform name of the applet as its instance AID bytes. One of the
register() methods must be called from within install() to be registered with the Java Card
runtime environment. See Runtime Environment Specification for the Java Card Platform, section 3.1 for
details.

• The phrase “Java Card platform name of the applet” is a reference to the AID[AID_length] item

in the applets[] item of the applet_component, as documented in Section 6.5 Applet
Component in the Virtual Machine Specification for the Java Card Platform.

• SystemException.ILLEGAL_AID if the Applet subclass AID bytes are in use or if the applet
instance has previously successfully registered with the Java Card runtime environment via one of
the register() methods or if a Java Card runtime environment initiated install() method
execution is not in progress.

register(byte[] bArray, short bOffset, byte bLength)

protected final void register(byte[] bArray, short bOffset, byte bLength)

This method is used by the applet to register this applet instance with the Java Card runtime environment
and assign the specified AID bytes as its instance AID bytes. One of the register() methods must be
called from within install() to be registered with the Java Card runtime environment. See Runtime
Environment Specification for the Java Card Platform, section 3.1 for details.

• The implementation may require that the instance AID bytes specified are the same as that supplied in

the install parameter data. An ILLEGAL_AID exception may be thrown otherwise.

bArray - the byte array containing the AID bytes

bOffset - the start of AID bytes in bArray

bLength - the length of the AID bytes in bArray

SystemException103 - with the following reason code:
• SystemException.ILLEGAL_VALUE if the bLength parameter is less than 5 or greater than

16.

• SystemException.ILLEGAL_AID if the specified instance AID bytes are in use or if the applet
instance has previously successfully registered with the Java Card runtime environment via one of
the register() methods or if a Java Card runtime environment-initiated install() method
execution is not in progress.

See Also: install(byte[],short,byte)65

select()

public boolean select()

Called by the Java Card runtime environment to inform this applet that it has been selected when no applet
from the same package is active on any other logical channel.

It is called when a SELECT APDU command or MANAGE CHANNEL OPEN APDU command is
received and before the applet is selected. SELECT APDU commands use instance AID bytes for applet
selection. See Runtime Environment Specification for the Java Card Platform, section 4.5 for details.

A subclass of Applet should override this method if it should perform any initialization that may be
required to process APDU commands that may follow. This method returns a boolean to indicate that it is
ready to accept incoming APDU commands via its process() method. If this method returns false, it
indicates to  the Java Card runtime environment that this Applet declines to be selected.

• The javacard.framework.MultiSelectable.select() method is not called if this method is invoked.

The implementation of this method provided by Applet class returns true.

Returns: true to indicate success, false otherwise

protected final boolean selectingApplet()

This method is used by the applet process() method to distinguish the SELECT APDU command
which selected this applet, from all other SELECT APDU commands which may relate to file or internal
applet state selection.

Returns: true if this applet is being selected

## public interface AppletEvent

The AppletEvent interface provides a callback interface for the Java Card runtime environment to inform
the applet about life cycle events. An applet instance - subclass of Applet - should implement this interface if
it needs to be informed about supported life cycle events.

See Runtime Environment Specification for the Java Card Platform for details.

 void uninstall69()

uninstall()

public void uninstall()

Called by the Java Card runtime environment to inform this applet instance that the Applet Deletion
Manager has been requested to delete it. This method is invoked by the Applet Deletion Manager before
any dependency checks are performed. The Applet Deletion Manager will perform dependency checks
upon return from this method. If the dependency check rules disallow it, the applet instance will not be
deleted.

See Runtime Environment Specification for the Java Card Platform, section 11.3.4 for details.

This method executes in the context of the applet instance and as the currently selected applet. This method
should make changes to state in a consistent manner using the transaction API to ensure atomicity and
proper behavior in the event of a tear or reset.

A subclass of Applet should, within this method, perform any cleanup required for deletion such as
release resources, backup data, or notify other dependent applets.

• Exceptions thrown by this method are caught by the Java Card runtime environment and ignored.

• The Java Card runtime environment will not rollback state automatically if applet deletion fails.

• This method may be called by the Java Card runtime environment multiple times, once for each attempt

to delete this applet instance.

+--javacard.framework.CardException

Direct Known Subclasses: UserException109

## public class CardException extends Exception19

The CardException class defines a field reason and two accessor methods  getReason() and
setReason(). The reason field encapsulates an exception cause identifier in the Java Card platform. All
Java Card platform checked Exception classes should extend CardException. This class also provides a
resource-saving mechanism (throwIt() method) for using a Java Card runtime environment-owned instance
of this class.

Even if a transaction is in progress, the update of the internal reason field shall not participate in the
transaction. The value of the internal reason field of Java Card runtime environment-owned instance is reset
to 0 on a tear or reset.

CardException71(short reason)

 short getReason71()
 void setReason71(short reason)

static void throwIt71(short reason)

CardException(short reason)

CardException(short reason)

public CardException(short reason)

Construct a CardException instance with the specified reason. To conserve on resources, use the
throwIt() method to use the Java Card runtime environment-owned instance of this class.

getReason()

public short getReason()

Get reason code

Returns: the reason for the exception

setReason(short reason)

public void setReason(short reason)

Set reason code

throws CardException

Throw the Java Card runtime environment-owned instance of CardException class with the specified

temporary objects cannot be stored in class variables or instance variables or array components. See

CardException70 - always

+--javacard.framework.CardRuntimeException

Direct Known Subclasses: APDUException59, BioException253, CryptoException155,

ExternalException278, ISOException79, PINException100, ServiceException143,
SystemException103, TLVException337, TransactionException106,
UtilException349

## public class CardRuntimeException extends RuntimeException27

The CardRuntimeException class defines a field reason and two accessor methods  getReason()
and setReason(). The reason field encapsulates an exception cause identifier in the Java Card platform.
All Java Card platform unchecked Exception classes should extend CardRuntimeException. This class
also provides a resource-saving mechanism (throwIt() method) for using a Java Card runtime environment-
owned instance of this class.

Even if a transaction is in progress, the update of the internal reason field shall not participate in the
transaction. The value of the internal reason field of Java Card runtime environment-owned instance is reset
to 0 on a tear or reset.

CardRuntimeException73(short reason)

 short getReason73()
 void setReason73(short reason)

static void throwIt73(short reason)

CardRuntimeException(short reason)

CardRuntimeException(short reason)

public CardRuntimeException(short reason)

Constructs a CardRuntimeException instance with the specified reason. To conserve on resources, use the
throwIt() method to employ the Java Card runtime environment-owned instance of this class.

getReason()

public short getReason()

Gets the reason code

Returns: the reason for the exception

setReason(short reason)

public void setReason(short reason)

Sets the reason code. Even if a transaction is in progress, the update of the internal reason field shall not

throws CardRuntimeException

Throws the Java Card runtime environment-owned instance of the CardRuntimeException class with
the specified reason.

temporary objects cannot be stored in class variables or instance variables or array components. See

CardRuntimeException72 - always

## public interface ISO7816

ISO7816 encapsulates constants related to ISO 7816-3 and ISO 7816-4. ISO7816 interface contains only
static fields.

The static fields with SW_ prefixes define constants for the ISO 7816-4 defined response status word. The fields
which use the _00 suffix require the low order byte to be customized appropriately e.g
(ISO7816.SW_CORRECT_LENGTH_00 + (`0x0025` & `0xFF`)).
The static fields with OFFSET_ prefixes define constants to be used to index into the APDU buffer byte array to
access ISO 7816-4 defined header information.

static byte CLA_ISO781675
static byte INS_EXTERNAL_AUTHENTICATE75
static byte INS_SELECT75
static byte OFFSET_CDATA75
static byte OFFSET_CLA75
static byte OFFSET_EXT_CDATA75
static byte OFFSET_INS75
static byte OFFSET_LC75
static byte OFFSET_P176
static byte OFFSET_P276
static short SW_APPLET_SELECT_FAILED76
static short SW_BYTES_REMAINING_0076
static short SW_CLA_NOT_SUPPORTED76
static short SW_COMMAND_CHAINING_NOT_SUPPORTED76
static short SW_COMMAND_NOT_ALLOWED76
static short SW_CONDITIONS_NOT_SATISFIED76
static short SW_CORRECT_LENGTH_0076
static short SW_DATA_INVALID76
static short SW_FILE_FULL77
static short SW_FILE_INVALID77
static short SW_FILE_NOT_FOUND77
static short SW_FUNC_NOT_SUPPORTED77
static short SW_INCORRECT_P1P277
static short SW_INS_NOT_SUPPORTED77
static short SW_LAST_COMMAND_EXPECTED77
static short SW_LOGICAL_CHANNEL_NOT_SUPPORTED77
static short SW_NO_ERROR77
static short SW_RECORD_NOT_FOUND77
static short SW_SECURE_MESSAGING_NOT_SUPPORTED78

CLA_ISO7816

static short SW_SECURITY_STATUS_NOT_SATISFIED78
static short SW_UNKNOWN78
static short SW_WARNING_STATE_UNCHANGED78
static short SW_WRONG_DATA78
static short SW_WRONG_LENGTH78
static short SW_WRONG_P1P278

CLA_ISO7816

public static final byte CLA_ISO7816

APDU command CLA :

ISO 7816 = `0x00`

INS_EXTERNAL_AUTHENTICATE

public static final byte INS_EXTERNAL_AUTHENTICATE

APDU command INS : EXTERNAL AUTHENTICATE = `0x82`

INS_SELECT

public static final byte INS_SELECT

APDU command INS : SELECT = `0xA4`

OFFSET_CDATA

public static final byte OFFSET_CDATA

APDU command data offset : CDATA = 5

OFFSET_CLA

public static final byte OFFSET_CLA

APDU header offset : CLA = 0

OFFSET_EXT_CDATA

public static final byte OFFSET_EXT_CDATA

APDU command data offset with extended length input data : EXT_CDATA = 7

OFFSET_INS

public static final byte OFFSET_INS

APDU header offset :

INS = 1

OFFSET_LC

public static final byte OFFSET_LC

APDU header offset : LC = 4

ISO7816   75

OFFSET_P1

OFFSET_P1

public static final byte OFFSET_P1

APDU header offset : P1 = 2

OFFSET_P2

public static final byte OFFSET_P2

APDU header offset : P2 = 3

SW_APPLET_SELECT_FAILED

public static final short SW_APPLET_SELECT_FAILED

Response status : Applet selection failed = `0x6999`;

SW_BYTES_REMAINING_00

public static final short SW_BYTES_REMAINING_00

Response status : Response bytes remaining = `0x6100`

SW_CLA_NOT_SUPPORTED

public static final short SW_CLA_NOT_SUPPORTED

Response status : CLA value not supported = `0x6E00`

SW_COMMAND_CHAINING_NOT_SUPPORTED

public static final short SW_COMMAND_CHAINING_NOT_SUPPORTED

Response status : Command chaining not supported = `0x6884`

SW_COMMAND_NOT_ALLOWED

public static final short SW_COMMAND_NOT_ALLOWED

Response status : Command not allowed (no current EF) = `0x6986`

SW_CONDITIONS_NOT_SATISFIED

public static final short SW_CONDITIONS_NOT_SATISFIED

Response status : Conditions of use not satisfied = `0x6985`

SW_CORRECT_LENGTH_00

public static final short SW_CORRECT_LENGTH_00

Response status : Correct Expected Length (Le) = `0x6C00`

SW_DATA_INVALID

public static final short SW_DATA_INVALID

Response status : Data invalid = `0x6984`

SW_FILE_FULL

SW_FILE_FULL

public static final short SW_FILE_FULL

Response status : Not enough memory space in the file = `0x6A84`

SW_FILE_INVALID

public static final short SW_FILE_INVALID

Response status : File invalid = `0x6983`

SW_FILE_NOT_FOUND

public static final short SW_FILE_NOT_FOUND

Response status : File not found = `0x6A82`

SW_FUNC_NOT_SUPPORTED

public static final short SW_FUNC_NOT_SUPPORTED

Response status : Function not supported = `0x6A81`

SW_INCORRECT_P1P2

public static final short SW_INCORRECT_P1P2

Response status :

Incorrect parameters (P1,P2) = `0x6A86`

SW_INS_NOT_SUPPORTED

public static final short SW_INS_NOT_SUPPORTED

Response status :

INS value not supported = `0x6D00`

SW_LAST_COMMAND_EXPECTED

public static final short SW_LAST_COMMAND_EXPECTED

Response status : Last command in chain expected = `0x6883`

SW_LOGICAL_CHANNEL_NOT_SUPPORTED

public static final short SW_LOGICAL_CHANNEL_NOT_SUPPORTED

Response status : Card does not support the operation on the specified logical channel = `0x6881`

SW_NO_ERROR

public static final short SW_NO_ERROR

Response status : No Error = (short)`0x9000`

SW_RECORD_NOT_FOUND

public static final short SW_RECORD_NOT_FOUND

Response status : Record not found = `0x6A83`

ISO7816   77

SW_SECURE_MESSAGING_NOT_SUPPORTED

SW_SECURE_MESSAGING_NOT_SUPPORTED

public static final short SW_SECURE_MESSAGING_NOT_SUPPORTED

Response status : Card does not support secure messaging = `0x6882`

SW_SECURITY_STATUS_NOT_SATISFIED

public static final short SW_SECURITY_STATUS_NOT_SATISFIED

Response status : Security condition not satisfied = `0x6982`

SW_UNKNOWN

public static final short SW_UNKNOWN

Response status : No precise diagnosis = `0x6F00`

SW_WARNING_STATE_UNCHANGED

public static final short SW_WARNING_STATE_UNCHANGED

Response status : Warning, card state unchanged = `0x6200`

SW_WRONG_DATA

public static final short SW_WRONG_DATA

Response status : Wrong data = `0x6A80`

SW_WRONG_LENGTH

public static final short SW_WRONG_LENGTH

Response status : Wrong length = `0x6700`

SW_WRONG_P1P2

public static final short SW_WRONG_P1P2

Response status :

Incorrect parameters (P1,P2) = `0x6B00`

+--javacard.framework.ISOException

## public class ISOException extends CardRuntimeException72

ISOException class encapsulates an ISO 7816-4 response status word as its reason code.

The APDU class throws Java Card runtime environment-owned instances of ISOException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

ISOException80(short sw)

static void throwIt80(short sw)

ISOException(short sw)

ISOException(short sw)

public ISOException(short sw)

Constructs an ISOException instance with the specified status word. To conserve on resources use
throwIt() to employ the Java Card runtime environment-owned instance of this class.

sw - the ISO 7816-4 defined status word

throwIt(short sw)

public static void throwIt(short sw)

Throws the Java Card runtime environment-owned instance of the ISOException class with the specified
status word.

temporary objects cannot be stored in class variables or instance variables or array components. See

sw - ISO 7816-4 defined status word

ISOException79 - always

+--javacard.framework.JCSystem

## public final class JCSystem

The JCSystem class includes a collection of methods to control applet execution, resource management,
atomic transaction management, object deletion mechanism and inter-applet object sharing in the Java Card
environment. All methods in JCSystem class are static methods.

This class also includes methods to control the persistence and transience of objects. The term persistent means
that objects and their values persist from one CAD session to the next, indefinitely. Persistent object values are
updated atomically using transactions.
The makeTransient...Array() methods can be used to create transient arrays. Transient array data is
lost (in an undefined state, but the real data is unavailable) immediately upon power loss, and is reset to the
default value at the occurrence of certain events such as card reset or deselect. Updates to the values of transient
arrays are not atomic and are not affected by transactions.

The Java Card runtime environment maintains an atomic transaction commit buffer which is initialized on card
reset (or power on). When a transaction is in progress, the Java Card runtime environment journals all updates to
persistent data space into this buffer so that it can always guarantee, at commit time, that everything in the buffer
is written or nothing at all is written. The JCSystem includes methods to control an atomic transaction. See
Runtime Environment Specification for the Java Card Platform for details.

See Also: SystemException103, TransactionException106, Applet62

static byte CLEAR_ON_DESELECT82
static byte CLEAR_ON_RESET82
static byte MEMORY_TYPE_PERSISTENT83
static byte MEMORY_TYPE_TRANSIENT_DESELECT83
static byte MEMORY_TYPE_TRANSIENT_RESET83
static byte NOT_A_TRANSIENT_OBJECT83

static void abortTransaction83()
static void beginTransaction83()
static void commitTransaction84()
static AID39 getAID84()

static Shareable102 getAppletShareableInterfaceObject84(AID39 serverAID, byte

parameter)

static byte getAssignedChannel85()
static short getAvailableMemory85(byte memoryType)
static short getMaxCommitCapacity86()
static AID39 getPreviousContextAID86()
static byte getTransactionDepth86()
static short getUnusedCommitCapacity86()
static short getVersion87()

static boolean is AppletActive87(AID39 the Applet)
static boolean is ObjectDeletionSupported87()
static byte is Transient87(Object25 the Obj)
static AID39 lookupAID87(byte[] buffer, short offset, byte length)
static boolean[] makeTransientBooleanArray88(short length, byte event)
static byte[] makeTransientByteArray88(short length, byte event)
static Object25[] makeTransientObjectArray89(short length, byte event)
static short[] makeTransientShortArray89(short length, byte event)

static void requestObjectDeletion89()

CLEAR_ON_DESELECT

public static final byte CLEAR_ON_DESELECT

This event code indicates that the contents of the transient object are cleared to the default value on applet
deselection event or in CLEAR_ON_RESET cases.

• CLEAR_ON_DESELECT transient objects can be accessed only when the applet which created the

object is in the same context as the currently selected applet.

• The Java Card runtime environment will throw a SecurityException if a

CLEAR_ON_DESELECT transient object is accessed when the currently selected applet is not in the
same context as the applet which created the object.

CLEAR_ON_RESET

public static final byte CLEAR_ON_RESET

This event code indicates that the contents of the transient object are cleared to the default value on card
reset (or power on) event.

MEMORY_TYPE_PERSISTENT

MEMORY_TYPE_PERSISTENT

public static final byte MEMORY_TYPE_PERSISTENT

Constant to indicate persistent memory type.

MEMORY_TYPE_TRANSIENT_DESELECT

public static final byte MEMORY_TYPE_TRANSIENT_DESELECT

Constant to indicate transient memory of CLEAR_ON_DESELECT type.

MEMORY_TYPE_TRANSIENT_RESET

public static final byte MEMORY_TYPE_TRANSIENT_RESET

Constant to indicate transient memory of CLEAR_ON_RESET type.

NOT_A_TRANSIENT_OBJECT

public static final byte NOT_A_TRANSIENT_OBJECT

This event code indicates that the object is not transient.

abortTransaction()

public static void abortTransaction()

throws TransactionException

Aborts the atomic transaction. The contents of the commit buffer is discarded.

• This method may do nothing if the Applet.register() method has not yet been invoked. In case of tear or
failure prior to successful registration, the Java Card runtime environment will roll back all atomically
updated persistent state.

• Do not call this method from within a transaction which creates new objects because the Java Card

runtime environment may not recover the heap space used by the new object instances.

• Do not call this method from within a transaction which creates new objects because the Java Card

runtime environment may, to ensure the security of the card and to avoid heap space loss, lock up the
card session to force tear/reset processing.

• The Java Card runtime environment ensures that any variable of reference type which references an

object instantiated from within this aborted transaction is equivalent to a null reference.

TransactionException106 - with the following reason codes:
• TransactionException.NOT_IN_PROGRESS if a transaction is not in progress.

See Also: beginTransaction()83, commitTransaction()84

beginTransaction()

public static void beginTransaction()

throws TransactionException

commitTransaction()

Begins an atomic transaction. If a transaction is already in progress (transaction nesting depth level != 0), a
TransactionException is thrown.

• This method may do nothing if the Applet.register() method has not yet been invoked. In case of tear or
failure prior to successful registration, the Java Card runtime environment will roll back all atomically
updated persistent state.

TransactionException106 - with the following reason codes:
• TransactionException.IN_PROGRESS if a transaction is already in progress.

See Also: commitTransaction()84, abortTransaction()83

commitTransaction()

public static void commitTransaction()

throws TransactionException

Commits an atomic transaction. The contents of commit buffer is atomically committed. If a transaction is
not in progress (transaction nesting depth level == 0) then a TransactionException is thrown.

• This method may do nothing if the Applet.register() method has not yet been invoked. In case of tear or
failure prior to successful registration, the Java Card runtime environment will roll back all atomically
updated persistent state.

TransactionException106 - with the following reason codes:
• TransactionException.NOT_IN_PROGRESS if a transaction is not in progress.

See Also: beginTransaction()83, abortTransaction()83

getAID()

public static AID39 getAID()

Returns the Java Card runtime environment-owned instance of the AID object associated with the current
applet context, or null if the Applet.register() method has not yet been invoked.

Java Card runtime environment-owned instances of AID are permanent Java Card runtime environment
Entry Point Objects and can be accessed from any applet context.  References to these permanent objects
can be stored and re-used.

See Runtime Environment Specification for the Java Card Platform, section 6.2.1 for details.

Returns: the AID object

getAppletShareableInterfaceObject(AID39 serverAID, byte parameter)

public static Shareable102 getAppletShareableInterfaceObject(AID39 serverAID, byte

parameter)

Called by a client applet to get a server applet’s shareable interface object.

This method returns null if:

• the Applet.register() has not yet been invoked

getAssignedChannel()

• the server applet does not exist

• the server applet returns null

• the server applet throws an uncaught exception

serverAID - the AID of the server applet

parameter - optional parameter data

Returns: the shareable interface object or null

SecurityException29 - if the server applet is not multiselectable and is currently active on
another logical channel

See Also: Applet.getShareableInterfaceObject(AID, byte)65

getAssignedChannel()

public static byte getAssignedChannel()

This method is called to obtain the logical channel number assigned to the currently selected applet
instance. The assigned logical channel is the logical channel on which the currently selected applet instance
is or will be the active applet instance. This logical channel number is always equal to the origin logical
channel number returned by the APDU.getCLAChannel() method except during selection and deselection
via the MANAGE CHANNEL APDU command. If this method is called from the Applet.select(),
Applet.deselect(), MultiSelectable.select(boolean) and
MultiSelectable.deselect(boolean) methods during MANAGE CHANNEL APDU
command processing, the logical channel number returned may be different.

Returns: the logical channel number in the range 0-19 assigned to the currently selected applet instance

getAvailableMemory(byte memoryType)

public static short getAvailableMemory(byte memoryType)

Obtains the amount of memory of the specified type that is available to the applet. Note that
implementation-dependent memory overhead structures may also use the same memory pool.

• The number of bytes returned is only an upper bound on the amount of memory available due to

overhead requirements.

• Allocation of CLEAR_ON_RESET transient objects may affect the amount of CLEAR_ON_DESELECT

transient memory available.

• Allocation of CLEAR_ON_DESELECT transient objects may affect the amount of CLEAR_ON_RESET

transient memory available.

• If the number of available bytes is greater than 32767, then this method returns 32767.

• The returned count is not an indicator of the size of object which may be created since memory

fragmentation is possible.

memoryType - the type of memory being queried. One of the MEMORY_TYPE_* constants defined
above. See MEMORY_TYPE_PERSISTENT83.

getMaxCommitCapacity()

Returns: the upper bound on available bytes of memory for the specified type

• SystemException.ILLEGAL_VALUE if memoryType is not a valid memory type.

getMaxCommitCapacity()

public static short getMaxCommitCapacity()

Returns the total number of bytes in the commit buffer. This is approximately the maximum number of
bytes of persistent data which can be modified during a transaction. However, the transaction subsystem
requires additional bytes of overhead data to be included in the commit buffer, and this depends on the
number of fields modified and the implementation of the transaction subsystem. The application cannot
determine the actual maximum amount of data which can be modified during a transaction without taking
these overhead bytes into consideration.

• If the total number of bytes in the commit buffer is greater than 32767, then this method returns 32767.

Returns: the total number of bytes in the commit buffer

See Also: getUnusedCommitCapacity()86

getPreviousContextAID()

public static AID39 getPreviousContextAID()

Obtains the Java Card runtime environment-owned instance of the AID object associated with the
previously active applet context. This method is typically used by a server applet, while executing a
shareable interface method to determine the identity of its client and thereby control access privileges.

Java Card runtime environment-owned instances of AID are permanent Java Card runtime environment
Entry Point Objects and can be accessed from any applet context.  References to these permanent objects
can be stored and re-used.

See Runtime Environment Specification for the Java Card Platform, section 6.2.1 for details.

Returns: the AID object of the previous context, or null if Java Card runtime environment

getTransactionDepth()

public static byte getTransactionDepth()

Returns the current transaction nesting depth level. At present, only 1 transaction can be in progress at a
time.

Returns: 1 if transaction in progress, 0 if not

getUnusedCommitCapacity()

public static short getUnusedCommitCapacity()

Returns the number of bytes left in the commit buffer.

• If the number of bytes left in the commit buffer is greater than 32767, then this method returns 32767.

Returns: the number of bytes left in the commit buffer

getVersion()

See Also: getMaxCommitCapacity()86

getVersion()

public static short getVersion()

Returns the current major and minor version of the Java Card API.

Returns: version number as byte.byte (major.minor)

is AppletActive(AID39 the Applet)

public static boolean is AppletActive(AID39 the Applet)

This method is used to determine if the specified applet is active on the card.

• This method returns false if the specified applet is not active, even if its context is active.

the Applet - the AID of the applet object being queried

Returns: true if and only if the applet specified by the AID parameter is currently active on this or

another logical channel

See Also: lookupAID( byte[] buffer, short offset, byte length )87

is ObjectDeletionSupported()

public static boolean is ObjectDeletionSupported()

This method is used to determine if the implementation for the Java Card platform supports the object
deletion mechanism.

Returns: true if the object deletion mechanism is supported, false otherwise

is Transient(Object25 the Obj)

public static byte is Transient(Object25 the Obj)

Checks if the specified object is transient.

This method returns NOT_A_TRANSIENT_OBJECT if the specified object is null or is not an array
type.

the Obj - the object being queried

Returns: NOT_A_TRANSIENT_OBJECT, CLEAR_ON_RESET, or CLEAR_ON_DESELECT

See Also: makeTransientBooleanArray(short, byte)88,

makeTransientByteArray(short, byte)88, makeTransientShortArray(short,
byte)89, makeTransientObjectArray(short, byte)89,
javacardx.framework.util.intx.JCint.makeTransientIntArray(short,
byte)353

lookupAID(byte[] buffer, short offset, byte length)

public static AID39 lookupAID(byte[] buffer, short offset, byte length)

makeTransientBooleanArray(short length, byte event)

Returns the Java Card runtime environment-owned instance of the AID object, if any, encapsulating the
specified AID bytes in the buffer parameter if there exists a successfully installed applet on the card
whose instance AID exactly matches that of the specified AID bytes.

Java Card runtime environment-owned instances of AID are permanent Java Card runtime environment
Entry Point Objects and can be accessed from any applet context.  References to these permanent objects
can be stored and re-used.

See Runtime Environment Specification for the Java Card Platform, section 6.2.1 for details.

buffer - byte array containing the AID bytes

offset - offset within buffer where AID bytes begin

length - length of AID bytes in buffer

Returns: the AID object, if any; null otherwise. A VM exception is thrown if buffer is null, or if

offset or length are out of range.

makeTransientBooleanArray(short length, byte event)

public static boolean[] makeTransientBooleanArray(short length, byte event)

Creates a transient boolean array with the specified array length.

length - the length of the boolean array

Returns: the new transient boolean array

makeTransientByteArray(short length, byte event)

public static byte[] makeTransientByteArray(short length, byte event)

Creates a transient byte array with the specified array length.

length - the length of the byte array

Returns: the new transient byte array

makeTransientObjectArray(short length, byte event)

makeTransientObjectArray(short length, byte event)

public static Object25[] makeTransientObjectArray(short length, byte event)

Creates a transient array of Object with the specified array length.

length - the length of the Object array

Returns: the new transient Object array

makeTransientShortArray(short length, byte event)

public static short[] makeTransientShortArray(short length, byte event)

Creates a transient short array with the specified array length.

length - the length of the short array

Returns: the new transient short array

requestObjectDeletion()

public static void requestObjectDeletion()

requestObjectDeletion()

This method is invoked by the applet to trigger the object deletion service of the Java Card runtime
environment. If the Java Card runtime environment implements the object deletion mechanism, the request
is merely logged at this time. The Java Card runtime environment must schedule the object deletion service
prior to the next invocation of the Applet.process() method. The object deletion mechanism must
ensure that :

• Any unreferenced persistent object owned by the current applet context is deleted and the associated

space is recovered for reuse prior to the next invocation of the Applet.process() method.

• Any unreferenced CLEAR_ON_DESELECT or CLEAR_ON_RESET transient object owned by the
current applet context is deleted and the associated space is recovered for reuse before the next card
reset session.

• SystemException.ILLEGAL_USE if the object deletion mechanism is not implemented.

## public interface MultiSelectable

The MultiSelectable interface identifies the implementing Applet subclass as being capable of concurrent
selections. A multiselectable applet is a subclass of javacard.framework.Applet which directly or
indirectly implements this interface. All of the applets within an applet package must be multiselectable. If they
are not, then none of the applets can be multiselectable.

An instance of a multiselectable applet can be selected on one logical channel while the same applet instance or
another applet instance from within the same package is active on another logical channel.

The methods of this interface are invoked by the Java Card runtime environment only when:

• the same applet instance is still active on another logical channel, or

• another applet instance from the same package is still active on another logical channel.

See Runtime Environment Specification for the Java Card Platform for details.

 void deselect91(boolean appInstStillActive)
 boolean select92(boolean appInstAlreadyActive)

deselect(boolean appInstStillActive)

public void deselect(boolean appInstStillActive)

Called by the Java Card runtime environment to inform that this currently selected applet instance is being
deselected on this logical channel while the same applet instance or another applet instance from the same
package is still active on another logical channel. After deselection, this logical channel will be closed or
another applet instance (or the same applet instance) will be selected on this logical channel. It is called
when a SELECT APDU command or a MANAGE CHANNEL (close) command is received by the Java
Card runtime environment. This method is called prior to invoking either another applet instance’s or this
applet instance’s select() method.

A subclass of Applet should, within this method, perform any cleanup or bookkeeping work before
another applet instance is selected or the logical channel is closed.

• The javacard.framework.Applet.deselect() method is not called if this method is invoked.

• Unchecked exceptions thrown by this method are caught and ignored by the Java Card runtime

select(boolean appInstAlreadyActive)

environment but the applet instance is deselected.

• The Java Card runtime environment does NOT clear any transient objects of

JCSystem.CLEAR_ON_DESELECT clear event type owned by this applet instance since at least one
applet instance from the same package is still active.

• This method is NOT called on reset or power loss.

appInstStillActive - boolean flag is true when the same applet instance is still active on
another logical channel and false otherwise

select(boolean appInstAlreadyActive)

public boolean select(boolean appInstAlreadyActive)

Called by the Java Card runtime environment to inform that this applet instance has been selected while the
same applet instance or another applet instance from the same package is active on another logical channel.

It is called either when the MANAGE CHANNEL APDU (open) command or the SELECT APDU
command is received and before the applet instance is selected. SELECT APDU commands use instance
AID bytes for applet selection. See Runtime Environment Specification for the Java Card Platform, section
4.5 for details.

A subclass of Applet should, within this method, perform any initialization that may be required to
process APDU commands that may follow. This method returns a boolean to indicate that it is ready to
accept incoming APDU commands via its process() method. If this method returns false, it indicates to
the Java Card runtime environment that this applet instance declines to be selected.

• The javacard.framework.Applet.select() method is not called if this method is invoked.

appInstAlreadyActive - boolean flag is true when the same applet instance is already active
on another logical channel and false otherwise

Returns: true if the applet instance accepts selection, false otherwise

+--javacard.framework.OwnerPIN

All Implemented Interfaces: PIN97

## public class OwnerPIN implements PIN97

This class represents an Owner PIN, implements Personal Identification Number functionality as defined in the
PIN interface, and provides the ability to update the PIN and thus owner functionality.

The implementation of this class must protect against attacks based on program flow prediction. In addition,
even if a transaction is in progress, update of internal state, such as the try counter, the validated flag, and the
blocking state, shall not participate in the transaction during PIN presentation.
If an implementation of this class creates transient arrays, it must ensure that they are CLEAR_ON_RESET
transient objects.
The protected methods getValidatedFlag and setValidatedFlag allow a subclass of this class to
optimize the storage for the validated boolean state.

Some methods of instances of this class are only suitable for sharing when there exists a trust relationship
among the applets. A typical shared usage would use a proxy PIN interface which extends both the PIN
interface and the Shareable interface and re-declares the methods of the PIN interface.
Any of the methods of the OwnerPIN may be called with a transaction in progress. None of the methods of
OwnerPIN class initiate or alter the state of the transaction if one is in progress.

See Also: PINException100, PIN97, Shareable102, JCSystem81

OwnerPIN94(byte tryLimit, byte maxPINSize)

 boolean check94(byte[] pin, short offset, byte length)

 byte getTriesRemaining95()
protected boolean getValidatedFlag95()

 boolean is Validated95()

 void reset95()
 void resetAndUnblock95()

protected void setValidatedFlag96(boolean value)

 void update96(byte[] pin, short offset, byte length)

OwnerPIN(byte tryLimit, byte maxPINSize)

public OwnerPIN(byte tryLimit, byte maxPINSize)

throws PINException

Constructor. Allocates a new PIN instance with validated flag set to false.

tryLimit - the maximum number of times an incorrect PIN can be presented. tryLimit must be
>=1

maxPINSize - the maximum allowed PIN size. maxPINSize must be >=1

PINException100 - with the following reason codes:
• PINException.ILLEGAL_VALUE if tryLimit parameter is less than 1.

• PINException.ILLEGAL_VALUE if maxPINSize parameter is less than 1.

check(byte[] pin, short offset, byte length)

public boolean check(byte[] pin, short offset, byte length)

Compares pin against the PIN value. If they match and the PIN is not blocked, it sets the validated flag
and resets the try counter to its maximum. If it does not match, it decrements the try counter and, if the
counter has reached zero, blocks the PIN. Even if a transaction is in progress, update of internal state - the
try counter, the validated flag, and the blocking state, shall not participate in the transaction.

• If NullPointerException or ArrayIndexOutOfBoundsException is thrown, the

validated flag must be set to false, the try counter must be decremented and, the PIN blocked if the
counter reaches zero.

• If offset or length parameter is negative an ArrayIndexOutOfBoundsException

• If offset+length is greater than pin.length, the length of the pin array, an

• If pin parameter is null a NullPointerException exception is thrown.

Specified By: check98 in interface PIN97

pin - the byte array containing the PIN value being checked

offset - the starting offset in the pin array

length - the length of pin

Returns: true if the PIN value matches; false otherwise

ArrayIndexOutOfBoundsException13 - if the check operation would cause access of data
outside array bounds.

NullPointerException23 - if pin is null

public byte getTriesRemaining()

Returns the number of times remaining that an incorrect PIN can be presented before the PIN is blocked.

Specified By: getTriesRemaining98 in interface PIN97
Returns: the number of times remaining

getValidatedFlag()

protected boolean getValidatedFlag()

This protected method returns the validated flag. This method is intended for subclass of this OwnerPIN to
access or override the internal PIN state of the OwnerPIN.

Returns: the boolean state of the PIN validated flag

public boolean is Validated()

Returns true if a valid PIN has been presented since the last card reset or last call to reset().

Specified By: is Validated98 in interface PIN97
Returns: true if validated; false otherwise

If the validated flag is set, this method resets the validated flag and resets the PIN try counter to the value of
the PIN try limit. Even if a transaction is in progress, update of internal state - the try counter, the validated
flag, and the blocking state, shall not participate in the transaction. If the validated flag is not set, this
method does nothing.

Specified By: reset98 in interface PIN97

resetAndUnblock()

public void resetAndUnblock()

This method resets the validated flag and resets the PIN try counter to the value of the PIN try limit. Even
if a transaction is in progress, update of internal state - the try counter, the validated flag, and the blocking

setValidatedFlag(boolean value)

state, shall not participate in the transaction. This method is used by the owner to re-enable the blocked
PIN.

setValidatedFlag(boolean value)

protected void setValidatedFlag(boolean value)

This protected method sets the value of the validated flag. This method is intended for subclass of this
OwnerPIN to control or override the internal PIN state of the OwnerPIN.

value - the new value for the validated flag

update(byte[] pin, short offset, byte length)

public void update(byte[] pin, short offset, byte length)

throws PINException

This method sets a new value for the PIN and resets the PIN try counter to the value of the PIN try limit. It
also resets the validated flag.

This method copies the input pin parameter into an internal representation. If a transaction is in progress,
the new pin and try counter update must be conditional i.e the copy operation must use the transaction
facility.

pin - the byte array containing the new PIN value

offset - the starting offset in the pin array

length - the length of the new PIN

PINException100 - with the following reason codes:
• PINException.ILLEGAL_VALUE if length is greater than configured maximum PIN size.

See Also: JCSystem.beginTransaction()83

All Known Implementing Classes: OwnerPIN93

## public interface PIN

This interface represents a PIN. An implementation must maintain these internal values:

• PIN value.

• Try limit - the maximum number of times an incorrect PIN can be presented before the PIN is blocked.

When the PIN is blocked, it cannot be validated even on valid PIN presentation.

• Max PIN size - the maximum length of PIN allowed.

• Try counter - the remaining number of times an incorrect PIN presentation is permitted before the PIN

becomes blocked.

• Validated flag - true if a valid PIN has been presented. This flag is reset on every card reset.

This interface does not make any assumptions about where the data for the PIN value comparison is stored.

An owner implementation of this interface must provide a way to initialize/update the PIN value. The owner
implementation of the interface must protect against attacks based on program flow prediction. In addition, even
if a transaction is in progress, update of internal state such as the try counter, the validated flag, and the blocking
state, shall not participate in the transaction during PIN presentation.
A typical card global PIN usage will combine an instance of OwnerPIN class and a a Proxy PIN interface
which extends both the PIN and the Shareable interfaces and re-declares the methods of the PIN interface.
The OwnerPIN instance would be manipulated only by the owner who has update privilege. All others would
access the global PIN functionality via the proxy PIN interface.

See Also: OwnerPIN93, Shareable102

 boolean check98(byte[] pin, short offset, byte length)

 byte getTriesRemaining98()

 boolean is Validated98()

 void reset98()

check(byte[] pin, short offset, byte length)

check(byte[] pin, short offset, byte length)

public boolean check(byte[] pin, short offset, byte length)

Compares pin against the PIN value. If they match and the PIN is not blocked, it sets the validated flag
and resets the try counter to its maximum. If it does not match, it decrements the try counter and, if the
counter has reached zero, blocks the PIN. Even if a transaction is in progress, update of internal state - the
try counter, the validated flag, and the blocking state, shall not participate in the transaction.

• If NullPointerException or ArrayIndexOutOfBoundsException is thrown, the

validated flag must be set to false, the try counter must be decremented and, the PIN blocked if the
counter reaches zero.

• If offset or length parameter is negative an ArrayIndexOutOfBoundsException

• If offset+length is greater than pin.length, the length of the pin array, an

• If pin parameter is null a NullPointerException exception is thrown.

pin - the byte array containing the PIN value being checked

offset - the starting offset in the pin array

length - the length of pin

Returns: true if the PIN value matches; false otherwise

ArrayIndexOutOfBoundsException13 - if the check operation would cause access of data
outside array bounds.

NullPointerException23 - if pin is null

public byte getTriesRemaining()

Returns the number of times remaining that an incorrect PIN can be presented before the PIN is blocked.

Returns: the number of times remaining

public boolean is Validated()

Returns true if a valid PIN value has been presented since the last card reset or last call to reset().

Returns: true if validated; false otherwise

If the validated flag is set, this method resets the validated flag and resets the PIN try counter to the value of
the PIN try limit. If the validated flag is not set, this method does nothing.

+--javacard.framework.PINException

## public class PINException extends CardRuntimeException72

PINException represents a OwnerPIN class access-related exception.

The OwnerPIN class throws Java Card runtime environment-owned instances of PINException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

See Also: OwnerPIN93

static short ILLEGAL_VALUE101

PINException101(short reason)

static void throwIt101(short reason)

PINException(short reason)

public PINException(short reason)

Constructs a PINException. To conserve on resources use throwIt() to employ the Java Card runtime
environment-owned instance of this class.

Throws the Java Card runtime environment-owned instance of PINException with the specified reason.

temporary objects cannot be stored in class variables or instance variables or array components. See

PINException100 - always

All Known Subinterfaces: SharedBioTemplate263

## public interface Shareable

The Shareable interface serves to identify all shared objects. Any object that needs to be shared through the
applet firewall must directly or indirectly implement this interface. Only those methods specified in a shareable
interface are available through the firewall. Implementation classes can implement any number of shareable
interfaces and can extend other shareable implementation classes.

+--javacard.framework.SystemException

## public class SystemException extends CardRuntimeException72

SystemException represents a JCSystem class related exception. It is also thrown by the
javacard.framework.Applet.register() methods and by the AID class constructor.

These API classes throw Java Card runtime environment-owned instances of SystemException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

See Also: JCSystem81, Applet62, AID39

static short ILLEGAL_AID104
static short ILLEGAL_TRANSIENT104
static short ILLEGAL_USE104
static short ILLEGAL_VALUE104
static short NO_RESOURCE104
static short NO_TRANSIENT_SPACE104

SystemException105(short reason)

static void throwIt105(short reason)

ILLEGAL_AID

public static final short ILLEGAL_AID

This reason code is used by the javacard.framework.Applet.register() method to indicate
that the input AID parameter is not a legal AID value.

ILLEGAL_TRANSIENT

public static final short ILLEGAL_TRANSIENT

This reason code is used to indicate that the request to create a transient object is not allowed in the current
applet context. See Runtime Environment Specification for the Java Card Platform, section 6.2.1 for details.

This reason code is used to indicate that the requested function is not allowed. For example,
JCSystem.requestObjectDeletion() method throws this exception if the object deletion
mechanism is not implemented.

NO_RESOURCE

public static final short NO_RESOURCE

This reason code is used to indicate that there is insufficient resource in the Card for the request.

For example, the Java Card Virtual Machine may throw this exception reason when there is insufficient
heap space to create a new instance.

NO_TRANSIENT_SPACE

public static final short NO_TRANSIENT_SPACE

This reason code is used by the makeTransient..() methods to indicate that no room is available in
volatile memory for the requested object.

SystemException(short reason)

SystemException(short reason)

public SystemException(short reason)

Constructs a SystemException. To conserve on resources use throwIt() to use the Java Card runtime
environment-owned instance of this class.

Throws the Java Card runtime environment-owned instance of SystemException with the specified

temporary objects cannot be stored in class variables or instance variables or array components. See

SystemException103 - always

+--javacard.framework.TransactionException

## public class TransactionException extends CardRuntimeException72

TransactionException represents an exception in the transaction subsystem. The methods referred to in
this class are in the JCSystem class.

The JCSystem class and the transaction facility throw Java Card runtime environment-owned instances of
TransactionException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

See Also: JCSystem81

static short BUFFER_FULL107
static short IN_PROGRESS107
static short INTERNAL_FAILURE107
static short NOT_IN_PROGRESS107

TransactionException107(short reason)

static void throwIt107(short reason)

BUFFER_FULL

public static final short BUFFER_FULL

This reason code is used during a transaction to indicate that the commit buffer is full.

IN_PROGRESS

public static final short IN_PROGRESS

This reason code is used by the beginTransaction method to indicate a transaction is already in
progress.

INTERNAL_FAILURE

public static final short INTERNAL_FAILURE

This reason code is used during a transaction to indicate an internal Java Card runtime environment
problem (fatal error).

NOT_IN_PROGRESS

public static final short NOT_IN_PROGRESS

This reason code is used by the abortTransaction and commitTransaction methods when a
transaction is not in progress.

TransactionException(short reason)

public TransactionException(short reason)

Constructs a TransactionException with the specified reason. To conserve on resources use throwIt() to
use the Java Card runtime environment-owned instance of this class.

Throws the Java Card runtime environment-owned instance of TransactionException with the
specified reason.

temporary objects cannot be stored in class variables or instance variables or array components. See

TransactionException106 - always

+--CardException70

+--javacard.framework.UserException

## public class UserException extends CardException70

UserException represents a User exception. This class also provides a resource-saving mechanism (the
throwIt() method) for user exceptions by using a Java Card runtime environment-owned instance.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

UserException110()
UserException110(short reason)

static void throwIt110(short reason)

Methods inherited from interface CardException70

getReason()71, setReason(short)71

public UserException()

Constructs a UserException with reason = 0. To conserve on resources use throwIt() to use the
Java Card runtime environment-owned instance of this class.

UserException(short reason)

public UserException(short reason)

Constructs a UserException with the specified reason. To conserve on resources use throwIt() to
use the Java Card runtime environment-owned instance of this class.

throws UserException

Throws the Java Card runtime environment-owned instance of UserException with the specified

temporary objects cannot be stored in class variables or instance variables or array components. See

UserException109 - always

+--javacard.framework.Util

## public class Util

The Util class contains common utility functions. Some of the methods may be implemented as native
functions for performance reasons. All methods in Util, class are static methods.

Some methods of Util, namely arrayCopy(), arrayCopyNonAtomic(),
arrayFillNonAtomic() and setShort(), refer to the persistence of array objects. The term persistent
means that arrays and their values persist from one CAD session to the next, indefinitely. The JCSystem class
is used to control the persistence and transience of objects.

See Also: JCSystem81

static byte arrayCompare112(byte[] src, short srcOff, byte[] dest, short

static short arrayCopy112(byte[] src, short srcOff, byte[] dest, short

static short arrayCopyNonAtomic113(byte[] src, short srcOff, byte[] dest,

short destOff, short length)

static short arrayFillNonAtomic114(byte[] bArray, short bOff, short bLen,

byte bValue)

static short getShort115(byte[] bArray, short bOff)
static short makeShort115(byte b1, byte b2)
static short setShort115(byte[] bArray, short bOff, short sValue)

arrayCompare(byte[] src, short srcOff, byte[] dest, short destOff, short length)

arrayCompare(byte[] src, short srcOff, byte[] dest, short destOff, short length)

public static final byte arrayCompare(byte[] src, short srcOff, byte[] dest, short

Compares an array from the specified source array, beginning at the specified position, with the specified
position of the destination array from left to right. Returns the ternary result of the comparison :
than(-1), equal(0) or greater than(1).

less

src - source byte array

srcOff - offset within source byte array to start compare

dest - destination byte array

destOff - offset within destination byte array to start compare

length - byte length to be compared

• 0 if identical

• -1 if the first miscomparing byte in source array is less than that in destination array

• 1 if the first miscomparing byte in source array is greater that that in destination array

ArrayIndexOutOfBoundsException13 - if comparing all bytes would cause access of data

arrayCopy(byte[] src, short srcOff, byte[] dest, short destOff, short length)

public static final short arrayCopy(byte[] src, short srcOff, byte[] dest, short destOff,

short length)
throws ArrayIndexOutOfBoundsException, NullPointerException, TransactionException

Copies an array from the specified source array, beginning at the specified position, to the specified position
of the destination array.

arrayCopyNonAtomic(byte[] src, short srcOff, byte[] dest, short destOff, short length)

• If the src and dest arguments refer to the same array object, then the copying is performed as if the
components at positions srcOff through srcOff+length-1 were first copied to a temporary
array with length components and then the contents of the temporary array were copied into
positions destOff through destOff+length-1 of the argument array.

• If the destination array is persistent, the entire copy is performed atomically.

• The copy operation is subject to atomic commit capacity limitations. If the commit capacity is
exceeded, no copy is performed and a TransactionException exception is thrown.

src - source byte array

srcOff - offset within source byte array to start copy from

dest - destination byte array

destOff - offset within destination byte array to start copy into

length - byte length to be copied

Returns: destOff+length

TransactionException106 - if copying would cause the commit capacity to be exceeded

arrayCopyNonAtomic(byte[] src, short srcOff, byte[] dest, short destOff, short length)

public static final short arrayCopyNonAtomic(byte[] src, short srcOff, byte[] dest, short

Copies an array from the specified source array, beginning at the specified position, to the specified position
of the destination array (non-atomically).

This method does not use the transaction facility during the copy operation even if a transaction is in
progress. Thus, this method is suitable for use only when the contents of the destination array can be left in
a partially modified state in the event of a power loss in the middle of the copy operation.

arrayFillNonAtomic(byte[] bArray, short bOff, short bLen, byte bValue)

• If the src and dest arguments refer to the same array object, then the copying is performed as if the
components at positions srcOff through srcOff+length-1 were first copied to a temporary
array with length components and then the contents of the temporary array were copied into
positions destOff through destOff+length-1 of the argument array.

• If power is lost during the copy operation and the destination array is persistent, a partially changed

destination array could result.

• The copy length parameter is not constrained by the atomic commit capacity limitations.

src - source byte array

srcOff - offset within source byte array to start copy from

dest - destination byte array

destOff - offset within destination byte array to start copy into

length - byte length to be copied

Returns: destOff+length

arrayFillNonAtomic(byte[] bArray, short bOff, short bLen, byte bValue)

public static final short arrayFillNonAtomic(byte[] bArray, short bOff, short bLen, byte

bValue)

Fills the byte array (non-atomically) beginning at the specified position, for the specified length with the
specified byte value.

This method does not use the transaction facility during the fill operation even if a transaction is in progress.
Thus, this method is suitable for use only when the contents of the byte array can be left in a partially filled
state in the event of a power loss in the middle of the fill operation.

• If bOff or bLen parameter is negative an ArrayIndexOutOfBoundsException exception is

thrown.

• If bOff+bLen is greater than bArray.length, the length of the bArray array an

• If bArray parameter is null a NullPointerException exception is thrown.

• If power is lost during the copy operation and the byte array is persistent, a partially changed byte

array could result.

• The bLen parameter is not constrained by the atomic commit capacity limitations.

getShort(byte[] bArray, short bOff)

bArray - the byte array

bOff - offset within byte array to start filling bValue into

bLen - byte length to be filled

bValue - the value to fill the byte array with

Returns: bOff+bLen

ArrayIndexOutOfBoundsException13 - if the fill operation would cause access of data

getShort(byte[] bArray, short bOff)

public static final short getShort(byte[] bArray, short bOff)

throws NullPointerException, ArrayIndexOutOfBoundsException

Concatenates two bytes in a byte array to form a short value.

Returns: the short value the concatenated result

ArrayIndexOutOfBoundsException13 - if the bOff parameter is negative or if bOff+2 is

makeShort(byte b1, byte b2)

public static final short makeShort(byte b1, byte b2)

Concatenates the two parameter bytes to form a short value.

b1 - the first byte ( high order byte )

b2 - the second byte ( low order byte )

Returns: the short value the concatenated result

setShort(byte[] bArray, short bOff, short sValue)

public static final short setShort(byte[] bArray, short bOff, short sValue)

throws TransactionException, NullPointerException, ArrayIndexOutOfBoundsException

Deposits the short value as two successive bytes at the specified offset in the byte array.

bOff - offset within byte array to deposit the first byte (the high order byte)

setShort(byte[] bArray, short bOff, short sValue)

sValue - the short value to set into array.

Returns: bOff+2

• If the byte array is persistent, this operation is performed atomically. If the commit capacity is
exceeded, no operation is performed and a TransactionException exception is thrown.

TransactionException106 - if the operation would cause the commit capacity to be exceeded
ArrayIndexOutOfBoundsException13 - if the bOff parameter is negative or if bOff+2 is

Provides a service framework of classes and interfaces that allow a Java Card technology-based applet to be
designed as an aggregation of service components. The package contains an aggregator class called
Dispatcher which includes methods to add services to its registry, dispatch APDU commands to registered
services, and remove services from its registry.

The package also contains the Service interface which contains methods to process APDU commands, and
allow the dispatcher to be aware of multiple services. Subinterfaces allow an implementation services with
added functionality:

• RemoteService-use this subinterface to define services that allow remote processes to access the

services present on a card that supports the Java Card platform.

• SecurityService-use this subinterface to define services that provide methods to query the current

security status.

The class BasicService provides the basic functionality of a service, and all services are built as subclasses
of this class. BasicService provides a default implementation for the methods defined in the Service
interface, and defines a set of helper methods that allow the APDU buffer to enable cooperation among different
services.

RMI Classes for the Java Card Platform
The CardRemoteObject and RMIService classes allow a Java programming language program running
on a virtual machine on the client platform to invoke methods on remote objects in a Java Card technology-
based applet. These classes contain the minimum required functionality to implement Remote Method
Invocation for the Java Card platform (RMI for the Java Card platform).

RemoteService133

This interface defines the generic API for remote object access services, which allow
remote processes to access the services present on a Java Card technology-enabled
smart card.

SecurityService138

This interface describes the functions of a generic security service.

Service141

This is the base interface for the service framework on the Java Card platform.

BasicService119

This class should be used as the base class for implementing services.

CardRemoteObject127

A convenient base class for remote objects for the Java Card platform.

Dispatcher129

RMIService134

A Dispatcher is used to build an application by aggregating several services.

An implementation of a service that is used to process Java Card platform RMI requests
for remotely accessible objects.

# Package: javacard.framework.service
ServiceException143

ServiceException represents a service framework-related exception.

+--javacard.framework.service.BasicService

All Implemented Interfaces: Service141

Direct Known Subclasses: RMIService134

## public class BasicService implements Service141

This class should be used as the base class for implementing services. It provides a default implementation for
the methods defined in the Service interface, and defines a set of helper methods that manage the APDU
buffer to enable co-operation among different Services.

The BasicService class uses the state of APDU processing to enforce the validity of the various helper
operations. It expects and maintains the following Common Service Format (CSF) of data in the APDU Buffer
corresponding to the various APDU processing states (See APDU43 ):

Init State format of APDU Buffer. This format corresponds to the
APDU processing state - STATE_INITIAL :
<- offset

| CLA | INS | P1 | P2 | P3 | ... Implementation dependent ...|

Input Ready format of APDU Buffer. This format corresponds
to the APDU processing state - STATE_FULL_INCOMING.

<- offset

| CLA | INS | P1 | P2 | Lc | Incoming Data( Lc bytes )

Output Ready format of APDU Buffer. This format corresponds
to the APDU processing status - STATE_OUTGOING .. STATE_FULL_OUTGOING
5 <- offset

| CLA | INS | SW1 | SW2 | La | Outgoing Data( La bytes )

When the APDU buffer is in the Init and Input Ready formats, the helper methods allow input access methods
but flag errors if output access is attempted. Conversely, when the APDU buffer is in the Output format, input
access methods result in exceptions.

The Common Service Format (CSF) of the APDU Buffer is only defined for APDUs using the short length
(normal semantics) of the ISO7816 protocol. When an implementation supports extended length APDU format

(see ExtendedLength246) and an APDU with more than 255 input or output data bytes is being processed,
the behavior of BasicService class is undefined.
If the header areas maintained by the BasicService helper methods are modified directly in the APDU
buffer and the format of the APDU buffer described above is not maintained, unexpected behavior might result.

In addition, both La=0 and La=256 are represented in the CSF format as La=0. The distinction is
implementation dependent. The getOutputLength method must be used to avoid ambiguity.

Many of the helper methods also throw exceptions if the APDU object is in an error state ( processing status
code < 0 ).

See Also: APDU43, javacardx.apdu.ExtendedLength246

BasicService120()

 boolean fail121(APDU43 apdu, short sw)

 byte getCLA121(APDU43 apdu)
 byte getINS121(APDU43 apdu)
 short getOutputLength121(APDU43 apdu)
 byte getP1122(APDU43 apdu)
 byte getP2122(APDU43 apdu)
 short getStatusWord122(APDU43 apdu)

 boolean is Processed123(APDU43 apdu)
 boolean processCommand123(APDU43 apdu)
 boolean processDataIn123(APDU43 apdu)
 boolean processDataOut123(APDU43 apdu)
 short receiveInData124(APDU43 apdu)

 boolean selectingApplet124()

 void setOutputLength124(APDU43 apdu, short length)
 void setProcessed124(APDU43 apdu)
 void setStatusWord125(APDU43 apdu, short sw)

 boolean succeed125(APDU43 apdu)
 boolean succeedWithStatusWord125(APDU43 apdu, short sw)

BasicService()

public BasicService()

fail(APDU43 apdu, short sw)

Creates new BasicService.

fail(APDU43 apdu, short sw)

public boolean fail(APDU43 apdu, short sw)

Sets the processing state for the command in the APDU object to processed, and indicates that the
processing has failed. Sets the output length to 0 and the status word of the response to the specified value.

sw - the status word response for this command

Returns: true

getCLA(APDU43 apdu)

public byte getCLA(APDU43 apdu)

Returns the class byte for the command in the APDU object. This method can be called regardless of the
APDU processing state of the current command.

Returns: the value of the CLA byte

getINS(APDU43 apdu)

public byte getINS(APDU43 apdu)

Returns the instruction byte for the command in the APDU object. This method can be called regardless of
the APDU processing state of the current command.

Returns: the value of the INS byte

getOutputLength(APDU43 apdu)

public short getOutputLength(APDU43 apdu)

Returns the output length for the command in the APDU object. This method can only be called if the
APDU processing state indicates that the command has been processed.

getP1(APDU43 apdu)

Returns: a value in the range:

0 to 256(inclusive), that represents the number of bytes to be returned for

this command

• ServiceException.CANNOT_ACCESS_OUT_COMMAND if the command is not processed or if

the APDU object is not accessible (APDU object in STATE_ERROR_.. )

getP1(APDU43 apdu)

public byte getP1(APDU43 apdu)

Returns the first parameter byte for the command in the APDU object. When invoked, the APDU object must
be in STATE_INITIAL or STATE_FULL_INCOMING.

Returns: the value of the P1 byte

• ServiceException.CANNOT_ACCESS_IN_COMMAND if the APDU object is not in

STATE_INITIAL or in STATE_FULL_INCOMING.

getP2(APDU43 apdu)

public byte getP2(APDU43 apdu)

Returns the second parameter byte for the command in the APDU object. When invoked, the APDU object
must be in STATE_INITIAL or STATE_FULL_INCOMING.

Returns: the value of the P2 byte

• ServiceException.CANNOT_ACCESS_IN_COMMAND if the APDU object is not in

STATE_INITIAL or in STATE_FULL_INCOMING.

getStatusWord(APDU43 apdu)

public short getStatusWord(APDU43 apdu)

Returns the response status word for the command in the APDU object. This method can only be called if
the APDU processing state indicates that the command has been processed.

is Processed(APDU43 apdu)

Returns: the status word response for this command

• ServiceException.CANNOT_ACCESS_OUT_COMMAND if the command is not processed or if

the APDU object is not accessible (APDU object in STATE_ERROR_.. )

is Processed(APDU43 apdu)

public boolean is Processed(APDU43 apdu)

Checks if the command in the APDU object has already been processed. This is done by checking whether
or not the APDU object has been set in outgoing mode via a previous invocation of the
APDU.setOutgoing method.

• This method returns true if the APDU object is not accessible (APDU object in STATE_ERROR_.. ).

Returns: true if the command has been processed, false otherwise

processCommand(APDU43 apdu)

public boolean processCommand(APDU43 apdu)

This BasicService method is a default implementation and simply returns false without performing
any processing.

Specified By: processCommand141 in interface Service141

Returns: false

processDataIn(APDU43 apdu)

public boolean processDataIn(APDU43 apdu)

This BasicService method is a default implementation and simply returns false without performing
any processing.

Specified By: processDataIn142 in interface Service141

Returns: false

processDataOut(APDU43 apdu)

public boolean processDataOut(APDU43 apdu)

This BasicService method is a default implementation and simply returns false without performing
any processing.

Specified By: processDataOut142 in interface Service141

receiveInData(APDU43 apdu)

Returns: false

receiveInData(APDU43 apdu)

public short receiveInData(APDU43 apdu)

Receives the input data for the command in the APDU object if the input has not already been received. The
entire input data must fit in the APDU buffer starting at offset 5. When invoked, the APDU object must
either be in STATE_INITIAL with the APDU buffer in the Init format or in STATE_FULL_INCOMING
with the APDU buffer in the Input Ready format

apdu - the APDU object containing the apdu being processed

Returns: the length of input data received and present in the APDU Buffer

• ServiceException.CANNOT_ACCESS_IN_COMMAND if the APDU object is not in

STATE_INITIAL or in STATE_FULL_INCOMING or,

• ServiceException.COMMAND_DATA_TOO_LONG if the input data does not fit in the APDU

buffer starting at offset 5.

public boolean selectingApplet()

This method is used to determine if the command in the APDU object is the applet SELECT FILE command
which selected the currently selected applet.

Returns: true if applet SELECT FILE command is being processed

setOutputLength(APDU43 apdu, short length)

public void setOutputLength(APDU43 apdu, short length)

Sets the output length of the outgoing response for the command in the APDU object. This method can be
called regardless of the current state of the APDU processing.

length - the number of bytes in the response to the command

• ServiceException.ILLEGAL_PARAM if the length parameter is greater than 256 or if the

outgoing response will not fit within the APDU Buffer.

setProcessed(APDU43 apdu)

public void setProcessed(APDU43 apdu)

setStatusWord(APDU43 apdu, short sw)

Sets the processing state of the command in the APDU object to processed. This is done by setting the APDU
object in outgoing mode by invoking the APDU.setOutgoing method. If the APDU is already in
outgoing mode, this method does nothing (allowing the method to be called several times).

setStatusWord(APDU43 apdu, short sw)

public void setStatusWord(APDU43 apdu, short sw)

Sets the response status word for the command in the APDU object. This method can be called regardless of
the APDU processing state of the current command.

sw - the status word response for this command

succeed(APDU43 apdu)

public boolean succeed(APDU43 apdu)

Sets the processing state for the command in the APDU object to processed, and indicates that the
processing has succeeded. Sets the status word of the response to `0x9000`. The output length of the
response must be set separately.

apdu - the APDU object containing the command being processed.

Returns: true

succeedWithStatusWord(APDU43 apdu, short sw)

public boolean succeedWithStatusWord(APDU43 apdu, short sw)

Sets the processing state for the command in the APDU object to processed, and indicates that the
processing has partially succeeded. Sets the the status word of the response to the specified value. The
output length of the response must be set separately.

succeedWithStatusWord(APDU43 apdu, short sw)

sw - the status word to be returned for this command

Returns: true

+--javacard.framework.service.CardRemoteObject

All Implemented Interfaces: Remote34

## public class CardRemoteObject implements Remote34

A convenient base class for remote objects for the Java Card platform. An instance of a subclass of this
CardRemoteObject class will be exported automatically upon construction.

CardRemoteObject127()

static void export128(Remote34 obj)
static void unexport128(Remote34 obj)

CardRemoteObject()

public CardRemoteObject()

Creates a new CardRemoteObject and automatically exports it. When exported, the object is enabled
for remote access from outside the card until unexported. Only when the object is enabled for remote access
can it be returned as the initial reference during selection or returned by a remote method. In addition,
remote methods can be invoked only on objects enabled for remote access.

export(Remote34 obj)

export(Remote34 obj)

public static void export(Remote34 obj)

Exports the specified remote object. The object is now enabled for remote access from outside the card until
unexported. In order to remotely access the remote object from the terminal client, it must either be set as
the initial reference or be returned by a remote method.

obj - the remotely accessible object

SecurityException29 - if the specified obj parameter is not owned by the caller context
• SystemException.NO_RESOURCE if too many exported remote objects. All implementations

must support a minimum of 16 exported remote objects.

unexport(Remote34 obj)

public static void unexport(Remote34 obj)

Unexports the specified remote object. After applying this method, the object cannot be remotely accessed
from outside the card until it is exported again.

• If this method is called during the session in which the specified remote object parameter is the initial
reference object or has been returned by a remote method, the specified remote object will continue to
be remotely accessible until the end of the associated selection session(s).

obj - the remotely accessible object

SecurityException29 - if the specified obj parameter is not owned by the caller context

+--javacard.framework.service.Dispatcher

## public class Dispatcher

A Dispatcher is used to build an application by aggregating several services.

The dispatcher maintains a registry of Service objects. A Service is categorized by the type of processing
it performs:

• A pre-processing service pre-processes input data for the command being processed. It is associated with

the PROCESS_INPUT_DATA phase.

• A command processing service processes the input data and generates output data. It is associated with the

PROCESS_COMMAND phase.

• A post-processing service post-processes the generated output data. It is associated with the

PROCESS_OUTPUT_DATA phase.

The dispatcher simply dispatches incoming APDU object containing the command being processed to the
registered services.

static byte PROCESS_COMMAND130
static byte PROCESS_INPUT_DATA130
static byte PROCESS_NONE130
static byte PROCESS_OUTPUT_DATA130

Dispatcher130(short maxServices)

 void addService130(Service141 service, byte phase)

Exception19 dispatch131(APDU43 command, byte phase)

 void process132(APDU43 command)
 void removeService132(Service141 service, byte phase)

PROCESS_COMMAND

PROCESS_COMMAND

public static final byte PROCESS_COMMAND

Identifies the main command processing phase.

PROCESS_INPUT_DATA

public static final byte PROCESS_INPUT_DATA

Identifies the input data processing phase.

PROCESS_NONE

public static final byte PROCESS_NONE

Identifies the null processing phase.

PROCESS_OUTPUT_DATA

public static final byte PROCESS_OUTPUT_DATA

Identifies the output data processing phase.

Dispatcher(short maxServices)

public Dispatcher(short maxServices)

Creates a Dispatcher with a designated maximum number of services.

maxServices - the maximum number of services that can be registered to this dispatcher

• ServiceException.ILLEGAL_PARAM if the maxServices parameter is negative.

addService(Service141 service, byte phase)

public void addService(Service141 service, byte phase)

dispatch(APDU43 command, byte phase)

Atomically adds the specified service to the dispatcher registry for the specified processing phase. Services
are invoked in the order in which they are added to the registry during the processing of that phase. If the
requested service is already registered for the specified processing phase, this method does nothing.

service - the Service to be added to the dispatcher

phase - the processing phase associated with this service

• ServiceException.DISPATCH_TABLE_FULL if the maximum number of registered services

is exceeded.

• ServiceException.ILLEGAL_PARAM if the phase parameter is undefined or if the service

parameter is null.

dispatch(APDU43 command, byte phase)

public Exception19 dispatch(APDU43 command, byte phase)

Manages the processing of the command in the APDU object. This method is called when only partial
processing using the registered services is required or when the APDU response following an error during
the processing needs to be controlled.

It sequences through the registered services by calling the appropriate processing methods. Processing
starts with the phase indicated in the input parameter. Services registered for that processing phase are
called in the sequence in which they were registered until all the services for the processing phase have
been called or a service indicates that processing for that phase is complete by returning true from its
processing method. The dispatcher then processes the next phases in a similar manner until all the phases
have been processed. The PROCESS_OUTPUT_DATA processing phase is performed only if the command
processing has completed normally (APDU object state is APDU.STATE_OUTGOING).

The processing sequence is PROCESS_INPUT_DATA phase, followed by the PROCESS_COMMAND phase
and lastly the PROCESS_OUTPUT_DATA. The processing is performed as follows:

• PROCESS_INPUT_DATA phase invokes the Service.processDataIn(APDU) method

• PROCESS_COMMAND phase invokes the Service.processCommand(APDU) method

• PROCESS_OUTPUT_DATA phase invokes the Service.processDataOut(APDU) method

If the command processing completes normally, the output data, assumed to be in the APDU buffer in the
Common Service Format (CSF) defined in BasicService, is sent using APDU.sendBytes and the
response status is generated by throwing an ISOException exception. If the command could not be
processed, null is returned. If any exception is thrown by a Service during the processing, that exception
is returned.

command - the APDU object containing the command to be processed

phase - the processing phase to perform first

Returns: an exception that occurred during the processing of the command, or null if the command

could not be processed

process(APDU43 command)

• ServiceException.ILLEGAL_PARAM if the phase parameter is PROCESS_NONE or an

undefined value.

See Also: BasicService119

process(APDU43 command)

public void process(APDU43 command)
throws ISOException

Manages the entire processing of the command in the APDU object input parameter. This method is called
to delegate the complete processing of the incoming APDU command to the configured services.

This method uses the dispatch(APDU,byte)131 method with PROCESS_INPUT_DATA as the input
phase parameter to sequence through the services registered for all three phases
: PROCESS_INPUT_DATA followed by PROCESS_COMMAND and lastly PROCESS_OUTPUT_DATA.

If the command processing completes normally, the output data is sent using APDU.sendBytes and the
response status is generated by throwing an ISOException exception or by simply returning (for status
= `0x9000`). If an exception is thrown by any Service during the processing, ISO7816.SW_UNKNOWN
response status code is generated by throwing an ISOException. If the command could not be processed
ISO7816.SW_INS_NOT_SUPPORTED response status is generated by throwing an ISOException.

• If additional command processing is required following a call to this method, the caller should catch

and process exceptions thrown by this method.

command - the APDU object containing command to be processed

ISOException79 - with the response bytes per ISO 7816-4

removeService(Service141 service, byte phase)

public void removeService(Service141 service, byte phase)

Atomically removes the specified service for the specified processing phase from the dispatcher registry.
Upon removal, the slot used by the specified service in the dispatcher registry is available for re-use. If the
specified service is not registered for the specified processing phase, this method does nothing.

service - the Service to be deleted from the dispatcher

phase - the processing phase associated with this service

• ServiceException.ILLEGAL_PARAM if the phase parameter is unknown or if the service

parameter is null.

All Superinterfaces: Service141

All Known Implementing Classes: RMIService134

## public interface RemoteService extends Service141

This interface defines the generic API for remote object access services, which allow remote processes to access
the services present on a Java Card technology-enabled smart card.

Methods inherited from interface Service141

processCommand(APDU)141, processDataIn(APDU)142, processDataOut(APDU)142

+--BasicService119

+--javacard.framework.service.RMIService

All Implemented Interfaces: RemoteService133, Service141

## public class RMIService extends BasicService119 implements RemoteService133

An implementation of a service that is used to process Java Card platform RMI requests for remotely accessible
objects.

static byte DEFAULT_RMI_INVOKE_INSTRUCTION135

RMIService135(Remote34 initialObject)

 boolean processCommand135(APDU43 apdu)

 void setInvokeInstructionByte136(byte ins)

Methods inherited from class BasicService119

fail(APDU, short)121, getCLA(APDU)121, getINS(APDU)121, getOutputLength(APDU)121,
getP1(APDU)122, getP2(APDU)122, getStatusWord(APDU)122, is Processed(APDU)123,
processDataIn(APDU)123, processDataOut(APDU)123, receiveInData(APDU)124,
selectingApplet()124, setOutputLength(APDU, short)124, setProcessed(APDU)124,
setStatusWord(APDU, short)125, succeed(APDU)125, succeedWithStatusWord(APDU, short)125

Methods inherited from interface Service141

processDataIn(APDU)142, processDataOut(APDU)142

DEFAULT_RMI_INVOKE_INSTRUCTION

DEFAULT_RMI_INVOKE_INSTRUCTION

public static final byte DEFAULT_RMI_INVOKE_INSTRUCTION

The default INS value (`0x38`) used for the remote method invocation command (INVOKE) in the Java Card
platform RMI protocol.

RMIService(Remote34 initialObject)

public RMIService(Remote34 initialObject)
throws NullPointerException

Creates a new RMIService and sets the specified remote object as the initial reference for the applet. The
initial reference will be published to the client in response to the SELECT APDU command processed by
this object.

The RMIService instance may create session data to manage exported remote objects for the current
applet session in CLEAR_ON_DESELECT transient space.

initialObject - the remotely accessible initial object

NullPointerException23 - if the initialObject parameter is null

processCommand(APDU43 apdu)

public boolean processCommand(APDU43 apdu)

Processes the command within the APDU object. When invoked, the APDU object should either be in
STATE_INITIAL with the APDU buffer in the Init format or in STATE_FULL_INCOMING with the
APDU buffer in the Input Ready format defined in BasicService.

This method first checks if the command in the APDU object is a Java Card platform RMI access command.
The Java Card platform RMI access commands currently defined are: Applet SELECT and INVOKE. If it
is not a Java Card platform RMI access command, this method does nothing and returns false.

If the command is a Java Card platform RMI access command, this method processes the command and
generates the response to be returned to the terminal. For a detailed description of the APDU protocol used
in Java Card platform RMI access commands please see the Remote Method Invocation Service chapter of
Runtime Environment Specification for the Java Card Platform.

Java Card platform RMI access commands are processed as follows:

• An applet SELECT command results in a Java Card platform RMI information structure in FCI format

containing the initial reference object as the response to be returned to the terminal.

• An INVOKE command results in the following sequence -

setInvokeInstructionByte(byte ins)

1. The remote object is located. A remote object is accessible only if it was returned by this RMIService

instance and since that time some applet instance or the other from within the applet package has been
an active applet instance.

2. The method of the object is identified

3. Primitive input parameters are unmarshalled onto the stack. Array type input parameters are created
as global arrays(See Runtime Environment Specification for the Java Card Platform) and references to
these are pushed onto the stack.

4. An INVOKEVIRTUAL bytecode to the remote method is simulated

5. Upon return from the method, method return or exception information is marshalled from the stack as

the response to be returned to the terminal

After normal completion, this method returns true and the APDU object is in STATE_OUTGOING and
the output response is in the APDU buffer in the Output Ready format defined in BasicService.

Specified By: processCommand141 in interface Service141
Overrides: processCommand123 in class BasicService119

apdu - the APDU object containing the command being processed.

Returns: true if the command has been processed, false otherwise

ServiceException143 - with the following reason codes:
• ServiceException.CANNOT_ACCESS_IN_COMMAND if this is a Java Card platform RMI

access command and the APDU object is not in STATE_INITIAL or in STATE_FULL_INCOMING

• ServiceException.REMOTE_OBJECT_NOT_EXPORTED if the remote method returned a

remote object which has not been exported.

TransactionException106 - with the following reason code:
• TransactionException.IN_PROGRESS if this is a Java Card platform RMI INVOKE
command and the remote method returned a remote object which has been exported within a
transaction which is still in progress or if this is an applet SELECT command and the response
information in the APDU buffer includes an initial reference object which has been exported within a
transaction which is still in progress.

SecurityException29 - if one of the following conditions is met:
• if this is a Java Card platform RMI INVOKE command and a firewall security violation occurred

while trying to simulate an INVOKEVIRTUAL bytecode on the remote object.

• if internal storage in CLEAR_ON_DESELECT transient space is accessed when the currently active

context is not the context of the currently selected applet.

• if this is a Java Card platform RMI INVOKE command and the invoked remote method returns an
object or throws an exception object which is not accessible in the context of the currently selected
applet.

See Also: CardRemoteObject127

setInvokeInstructionByte(byte ins)

public void setInvokeInstructionByte(byte ins)

setInvokeInstructionByte(byte ins)

Defines the instruction byte to be used in place of DEFAULT_RMI_INVOKE_INSTRUCTION in the Java
Card platform RMI protocol for the INVOKE commands used to access the RMIService for remote
method invocations.

• The new instruction byte goes into effect next time this RMIService instance processes an applet

SELECT command. The Java Card platform RMI protocol until then is unchanged.

ins - the instruction byte

All Superinterfaces: Service141

## public interface SecurityService extends Service141

This interface describes the functions of a generic security service. It extends the base Service interface and
defines methods to query the current security status. Note that this interface is generic and does not include
methods to initialize and change the security status of the service; initialization is assumed to be performed
through APDU commands that the service is able to process.

A security service implementation class should extend BasicService and implement this interface.

static short PRINCIPAL_APP_PROVIDER138
static short PRINCIPAL_CARD_ISSUER139
static short PRINCIPAL_CARDHOLDER139
static byte PROPERTY_INPUT_CONFIDENTIALITY139
static byte PROPERTY_INPUT_INTEGRITY139
static byte PROPERTY_OUTPUT_CONFIDENTIALITY139
static byte PROPERTY_OUTPUT_INTEGRITY139

 boolean is Authenticated139(short principal)
 boolean is ChannelSecure140(byte properties)
 boolean is CommandSecure140(byte properties)

Methods inherited from interface Service141

processCommand(APDU)141, processDataIn(APDU)142, processDataOut(APDU)142

PRINCIPAL_APP_PROVIDER

public static final short PRINCIPAL_APP_PROVIDER

The principal identifier for the application provider.

PRINCIPAL_CARD_ISSUER

PRINCIPAL_CARD_ISSUER

public static final short PRINCIPAL_CARD_ISSUER

The principal identifier for the card issuer.

PRINCIPAL_CARDHOLDER

public static final short PRINCIPAL_CARDHOLDER

The principal identifier for the cardholder.

PROPERTY_INPUT_CONFIDENTIALITY

public static final byte PROPERTY_INPUT_CONFIDENTIALITY

This security property provides input confidentiality through encryption of the incoming command. Note
that this is a bit mask and security properties can be combined by simply adding them together.

PROPERTY_INPUT_INTEGRITY

public static final byte PROPERTY_INPUT_INTEGRITY

This security property provides input integrity through MAC signature checking of the incoming command.
Note that this is a bit mask and security properties can be combined by simply adding them together.

PROPERTY_OUTPUT_CONFIDENTIALITY

public static final byte PROPERTY_OUTPUT_CONFIDENTIALITY

This security property provides output confidentiality through encryption of the outgoing response. Note
that this is a bit mask and security properties can be combined by simply adding them together.

PROPERTY_OUTPUT_INTEGRITY

public static final byte PROPERTY_OUTPUT_INTEGRITY

This security property provides output integrity through MAC signature generation for the outgoing
response. Note that this is a bit mask and security properties can be combined by simply adding them
together.

is Authenticated(short principal)

public boolean is Authenticated(short principal)

Checks whether or not the specified principal is currently authenticated. The validity timeframe (selection
or reset) and authentication method as well as the exact interpretation of the specified principal parameter
needs to be detailed by the implementation class. The only generic guarantee is that the authentication has
been performed in the current card session.

principal - an identifier of the principal that needs to be authenticated

Returns: true if the expected principal is authenticated

is ChannelSecure(byte properties)

• ServiceException.ILLEGAL_PARAM if the specified principal is unknown.

is ChannelSecure(byte properties)

public boolean is ChannelSecure(byte properties)

Checks whether a secure channel is established between the card and the host for the ongoing session that
guarantees the indicated properties.

properties - the required properties

Returns: true if the required properties are true, false otherwise

• ServiceException.ILLEGAL_PARAM if the specified property is unknown.

is CommandSecure(byte properties)

public boolean is CommandSecure(byte properties)

Checks whether a secure channel is in use between the card and the host for the ongoing command that
guarantees the indicated properties. The result is only correct after pre-processing the command (for
instance during the processing of the command). For properties on incoming data, the result is guaranteed
to be correct; for outgoing data, the result reflects the expectations of the client software, with no other
guarantee.

properties - the required properties

Returns: true if the required properties are true, false otherwise

• ServiceException.ILLEGAL_PARAM if the specified property is unknown.

All Known Subinterfaces: RemoteService133, SecurityService138

All Known Implementing Classes: BasicService119, RMIService134

## public interface Service

This is the base interface for the service framework on the Java Card platform. A Service is an object that is
able to perform partial or complete processing on a set of incoming commands encapsulated in an APDU.

Services collaborate in pre-processing, command processing and post-processing of incoming APDU
commands. They share the same APDU object by using the communication framework and the Common
Service Format (CSF) defined in BasicService. An application is built by combining pre-built and newly
defined Services within a Dispatcher object.

See Also: BasicService119

 boolean processCommand141(APDU43 apdu)
 boolean processDataIn142(APDU43 apdu)
 boolean processDataOut142(APDU43 apdu)

processCommand(APDU43 apdu)

public boolean processCommand(APDU43 apdu)

Processes the command in the APDU object. When invoked, the APDU object should normally be in
STATE_INITIAL with the APDU buffer in the Init format or in STATE_FULL_INCOMING with the
APDU buffer in the Input Ready format defined in BasicService. However, in some cases, if a pre-
processing service has processed the command entirely, the APDU object may be in STATE_OUTGOING
with the APDU buffer in the Output Ready format defined in BasicService.

The method must return true if no more command processing is required, and false otherwise. In
particular, it should return false if it has not performed any processing on the command.

After normal completion, the APDU object must be in STATE_OUTGOING and the output response must be
in the APDU buffer in the Output Ready format defined in BasicService.

processDataIn(APDU43 apdu)

Returns: true if the command has been processed, false otherwise

processDataIn(APDU43 apdu)

public boolean processDataIn(APDU43 apdu)

Pre-processes the input data for the command in the APDU object. When invoked, the APDU object should
either be in STATE_INITIAL with the APDU buffer in the Init format or in STATE_FULL_INCOMING
with the APDU buffer in the Input Ready format defined in BasicService.

The method must return true if no more pre-processing should be performed, and false otherwise. In
particular, it must return false if it has not performed any processing on the command.

After normal completion, the APDU object is usually in STATE_FULL_INCOMING with the APDU buffer
in the Input Ready format defined in BasicService. However, in some cases if the Service processes the
command entirely, the APDU object may be in STATE_OUTGOING with the APDU buffer in the Output
Ready format defined in BasicService.

Returns: true if input processing is finished, false otherwise

processDataOut(APDU43 apdu)

public boolean processDataOut(APDU43 apdu)

Post-processes the output data for the command in the APDU object. When invoked, the APDU object
should be in STATE_OUTGOING with the APDU buffer in the Output Ready format defined in
BasicService.

The method should return true if no more post-processing is required, and false otherwise. In
particular, it should return false if it has not performed any processing on the command.

After normal completion, the APDU object should must be in STATE_OUTGOING and the output response
must be in the APDU buffer in the Output Ready format defined in BasicService.

Returns: true if output processing is finished, false otherwise

+--javacard.framework.service.ServiceException

## public class ServiceException extends CardRuntimeException72

ServiceException represents a service framework-related exception.

The service framework classes throw Java Card runtime environment-owned instances of
ServiceException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components. See Runtime Environment

static short CANNOT_ACCESS_IN_COMMAND144
static short CANNOT_ACCESS_OUT_COMMAND144
static short COMMAND_DATA_TOO_LONG144
static short COMMAND_IS_FINISHED144
static short DISPATCH_TABLE_FULL144
static short ILLEGAL_PARAM144
static short REMOTE_OBJECT_NOT_EXPORTED144

ServiceException145(short reason)

static void throwIt145(short reason)

CANNOT_ACCESS_IN_COMMAND

public static final short CANNOT_ACCESS_IN_COMMAND

This reason code is used to indicate that the command in the APDU object cannot be accessed for input
processing.

CANNOT_ACCESS_OUT_COMMAND

public static final short CANNOT_ACCESS_OUT_COMMAND

This reason code is used to indicate that the command in the APDU object cannot be accessed for output
processing.

COMMAND_DATA_TOO_LONG

public static final short COMMAND_DATA_TOO_LONG

This reason code is used to indicate that the incoming data for a command in the APDU object does not fit in
the APDU buffer.

COMMAND_IS_FINISHED

public static final short COMMAND_IS_FINISHED

This reason code is used to indicate that the command in the APDU object has been completely processed.

DISPATCH_TABLE_FULL

public static final short DISPATCH_TABLE_FULL

This reason code is used to indicate that a dispatch table is full.

ILLEGAL_PARAM

public static final short ILLEGAL_PARAM

This reason code is used to indicate that an input parameter is not allowed.

REMOTE_OBJECT_NOT_EXPORTED

public static final short REMOTE_OBJECT_NOT_EXPORTED

This reason code is used by RMIService to indicate that the remote method returned a remote object which
has not been exported.

ServiceException(short reason)

ServiceException(short reason)

public ServiceException(short reason)

Constructs a ServiceException. To conserve on resources use throwIt() to use the Java Card
runtime environment-owned instance of this class.

Throws the Java Card runtime environment-owned instance of ServiceException with the specified

temporary objects cannot be stored in class variables or instance variables or array components. See

ServiceException143 - always

Provides classes and interfaces that contain publicly-available functionality for implementing a security and
cryptography framework on the Java Card platform. Classes which contain security and cryptography
functionality which may be subject to export controls are contained in the optional package
javacardx.crypto265.
Classes in the javacard.security package provide the definitions of algorithms that perform these
security and cryptography functions:

• Implementations for a variety of different cryptographic keys

• Factory for building keys (see KeyBuilder189)

• Data hashing (see MessageDigest203)

• Random data generation (see RandomData210)

• Signing using cryptographic keys (see Signature226)

• Session key exchanges (see KeyAgreement186)

AESKey149

DESKey158

DSAKey160

DSAPrivateKey164

DSAPublicKey166

ECKey168

ECPrivateKey175

ECPublicKey177

HMACKey179

Key184

AESKey contains a 16/24/32 byte key for AES computations based on the Rijndael
algorithm.

DESKey contains an 8/16/24-byte key for single/2 key triple DES/3 key triple DES
operations.

The DSAKey interface is the base interface for the DSA algorithm’s private and public
key implementations.

The DSAPrivateKey interface is used to sign data using the DSA algorithm.

The DSAPublicKey interface is used to verify signatures on signed data using the
DSA algorithm.

The ECKey interface is the base interface for the EC algorithm’s private and public key
implementations.

The ECPrivateKey interface is used to generate signatures on data using the
ECDSA (Elliptic Curve Digital Signature Algorithm) and to generate shared secrets
using the ECDH (Elliptic Curve Diffie-Hellman) algorithm.

The ECPublicKey interface is used to verify signatures on signed data  using the
ECDSA algorithm and to generate shared secrets using the ECDH algorithm.

HMACKey contains a key for HMAC operations.

The Key interface is the base interface for all keys.

KoreanSEEDKey201

KoreanSEEDKey contains an 16-byte key for Korean Seed Algorithm operations.

# Package: javacard.security
PrivateKey208

PublicKey209

The PrivateKey interface is the base interface for private keys used in asymmetric
algorithms.

The PublicKey interface is the base interface for public keys used in asymmetric
algorithms.

RSAPrivateCrtKey213

The RSAPrivateCrtKey interface is used to sign data using the RSA algorithm in
its Chinese Remainder Theorem form.

RSAPrivateKey219

RSAPublicKey222

SecretKey225

The RSAPrivateKey class is used to sign data using the RSA algorithm in its
modulus/exponent form.

The RSAPublicKey is used to verify signatures on signed data using the RSA
algorithm.

The SecretKey class is the base interface for keys used in symmetric algorithms
(DES, for example).

SignatureMessageRecove
ry239

A subclass of the abstract Signature class must implement this
SignatureMessageRecovery interface to provide message recovery
functionality.

Checksum151

The Checksum class is the base class for CRC (cyclic redundancy check) checksum
algorithms.

InitializedMessageDige
st181

The InitializedMessageDigest class is a subclass of the base class
MessageDigest.

KeyAgreement186

KeyBuilder189

KeyPair197

The KeyAgreement class is the base class for key agreement algorithms such as
Diffie-Hellman and EC Diffie-Hellman [IEEE P1363].

The KeyBuilder class is a key object factory.

This class is a container for a key pair (a public key and a private key).

MessageDigest203

The MessageDigest class is the base class for hashing algorithms.

RandomData210

Signature226

The RandomData abstract class is the base class for random number generation.

The Signature class is the base class for Signature algorithms.

CryptoException155

CryptoException represents a cryptography-related exception.

## public interface AESKey extends SecretKey225

AESKey contains a 16/24/32 byte key for AES computations based on the Rijndael algorithm.

Since: Java Card 2.2

 byte getKey149(byte[] keyData, short kOff)
 void setKey150(byte[] keyData, short kOff)

Returns the Key data in plain text. The length of output key data is 16/24/32 bytes. The data format is big-
endian and right-aligned (the least significant bit is the least significant bit of last byte).

public void setKey(byte[] keyData, short kOff)

Sets the Key data. The plaintext length of input key data is 16/24/32 bytes. The data format is big-endian
and right-aligned (the least significant bit is the least significant  bit of last byte). Input key data is copied
into the internal representation.

short.

NullPointerException23 - if the keyData parameter is null.

+--javacard.security.Checksum

## public abstract class Checksum

The Checksum class is the base class for CRC (cyclic redundancy check) checksum algorithms.
Implementations of Checksum algorithms must extend this class and implement all the abstract methods.

A tear or card reset event resets a Checksum object to the initial state (state upon construction).

Even if a transaction is in progress, update of intermediate result state in the implementation instance shall not

static byte ALG_ISO3309_CRC16152
static byte ALG_ISO3309_CRC32152

protected Checksum152()

abstract short do Final153(byte[] in Buff, short in Offset, short in Length,

abstract byte getAlgorithm153()

static Checksum151 getInstance153(byte algorithm, boolean externalAccess)

abstract void init154(byte[] bArray, short bOff, short bLen)
abstract void update154(byte[] in Buff, short in Offset, short in Length)

ALG_ISO3309_CRC16

ALG_ISO3309_CRC16

public static final byte ALG_ISO3309_CRC16

ISO/IEC 3309 compliant 16 bit CRC algorithm. This algorithm uses the generator polynomial
: x^16+x^12+x^5+1. The default initial checksum value used by this algorithm is 0. This algorithm is
also compliant with the frame checking sequence as specified in section 4.2.5.2 of the ISO/IEC 13239
specification.

To obtain the commonly used CCITT behavior:

• Initialize with `0xFFFF` via the init() method

• One’s complement the result.

Algorithm specifics:

• The input data is not reversed (reflected)

• The ISO 3309 algorithm is used with the polynomial value `0x1021`

• The resulting 16 bit FCS is not reversed (reflected)

• The 16 bit FCS is xor’d with OxFFFF. This is the CRC16 result.

ALG_ISO3309_CRC32

public static final byte ALG_ISO3309_CRC32

ISO/IEC 3309 compliant 32 bit CRC algorithm. This algorithm uses the generator polynomial : X^32
+X^26 +X^23 +X^22 +X^16 +X^12 +X^11 +X^10 +X^8 +X^7 +X^5 +X^4 +X^2 +X +1.
The default initial checksum value used by this algorithm is 0. This algorithm is also compliant with the
frame checking sequence as specified in section 4.2.5.3 of the ISO/IEC 13239 specification.
To obtain the PKZIP (also JDKTM java.util.zip.CRC32 class) behavior:

• Initialize with `0xFFFFFFFF` via the init() method

Algorithm specifics:

• The input data is reversed (reflected)

• The ISO 3309 algorithm is used with the polynomial value `0x04C11DB7`

• The resulting 32 bit FCS is reversed (reflected)

• The reversed 32 bit FCS is xor’d with OxFFFFFFFF. This is the CRC32 result.

Checksum()

protected Checksum()

Protected Constructor

public abstract short do Final(byte[] in Buff, short in Offset, short in Length, byte[]

Generates a CRC checksum of all/last input data. The CRC engine processes input data starting with the
byte at offset in Offset and continuing on until the byte at (in Offset+in Length-1) of the
in Buff array. Within each byte the processing proceeds from the least significant bit to the most.

Completes and returns the checksum computation. The Checksum object is reset to the initial state(state
upon construction) when this method completes.

• The ALG_ISO3309_CRC16 and ALG_ISO3309_CRC32 algorithms reset the initial checksum value to
0. The initial checksum value can be re-initialized using the init(byte[], short, short)154

in Buff - the input buffer of data to be checksummed

in Offset - the offset into the input buffer at which to begin checksum generation

in Length - the byte length to checksum

out Offset - the offset into the output buffer where the resulting checksum value begins

Returns: number of bytes of checksum output in out Buff

Gets the Checksum algorithm. Valid codes listed in ALG_* constants above, for example,
ALG_ISO3309_CRC16152.

public static final Checksum151 getInstance(byte algorithm, boolean externalAccess)

Creates a Checksum object instance of the selected algorithm.

algorithm - the desired checksum algorithm. Valid codes listed in ALG_* constants above, for
example, ALG_ISO3309_CRC16152.
and that the Checksum instance will also be accessed (via a Shareable. interface) when the owner
of the Checksum instance is not the currently selected applet. If true the implementation must not
allocate CLEAR_ON_DESELECT transient space for internal data.

Returns: the Checksum object instance of the requested algorithm.

public abstract void init(byte[] bArray, short bOff, short bLen)

Resets and initializes the Checksum object with the algorithm specific parameters.

• The ALG_ISO3309_CRC16 algorithm expects 2 bytes of parameter information in bArray

representing the initial checksum value.

• The ALG_ISO3309_CRC32 algorithm expects 4 bytes of parameter information in bArray

representing the initial checksum value.

bArray - byte array containing algorithm specific initialization information

bOff - offset within bArray where the algorithm specific data begins

bLen - byte length of algorithm specific parameter data

• CryptoException.ILLEGAL_VALUE if a byte array parameter option is not supported by the

algorithm or if the bLen is an incorrect byte length for the algorithm specific data.

public abstract void update(byte[] in Buff, short in Offset, short in Length)

Accumulates a partial checksum of the input data. The CRC engine processes input data starting with the
byte at offset in Offset and continuing on until the byte at (in Offset+in Length-1) of the
in Buff array. Within each byte the processing proceeds from the least significant bit to the most.

This method requires temporary storage of intermediate results. This may result in additional resource
consumption and/or slow performance. This method should only be used if all the input data required for
the checksum  is not available in one byte array. The do Final(byte[], short, short,
byte[], short)153 method is recommended whenever possible.

in Buff - the input buffer of data to be checksummed

in Offset - the offset into the input buffer at which to begin checksum generation

in Length - the byte length to checksum

See Also: do Final153

+--javacard.security.CryptoException

## public class CryptoException extends CardRuntimeException72

CryptoException represents a cryptography-related exception.

The API classes throw Java Card runtime environment-owned instances of CryptoException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components.

See Also: KeyBuilder189, MessageDigest203, Signature226, RandomData210,

javacardx.crypto.Cipher266

static short ILLEGAL_USE156
static short ILLEGAL_VALUE156
static short INVALID_INIT156
static short NO_SUCH_ALGORITHM156
static short UNINITIALIZED_KEY156

CryptoException156(short reason)

static void throwIt157(short reason)

This reason code is used to indicate that the signature or cipher algorithm does not pad the incoming
message and the input message is not block aligned.

INVALID_INIT

public static final short INVALID_INIT

This reason code is used to indicate that the signature or cipher object has not been correctly initialized for
the requested operation.

NO_SUCH_ALGORITHM

public static final short NO_SUCH_ALGORITHM

This reason code is used to indicate that the requested algorithm or key type is not supported.

UNINITIALIZED_KEY

public static final short UNINITIALIZED_KEY

This reason code is used to indicate that the key is uninitialized.

CryptoException(short reason)

public CryptoException(short reason)

Constructs a CryptoException with the specified reason. To conserve on resources use throwIt()
to use the Java Card runtime environment-owned instance of this class.

Throws the Java Card runtime environment-owned instance of CryptoException with the specified

temporary objects cannot be stored in class variables or instance variables or array components. See

CryptoException155 - always

## public interface DESKey extends SecretKey225

DESKey contains an 8/16/24-byte key for single/2 key triple DES/3 key triple DES operations.

 byte getKey158(byte[] keyData, short kOff)
 void setKey159(byte[] keyData, short kOff)

Returns the Key data in plain text. The length of output key data is 8 bytes for DES, 16 bytes for 2-key
triple DES and 24 bytes for 3-key triple DES. The data format is big-endian and right-aligned (the least

public void setKey(byte[] keyData, short kOff)

Sets the Key data. The plain text length of input key data is 8 bytes for DES, 16 bytes for 2-key triple DES
and 24 bytes for 3-key triple DES. The data format is big-endian and right-aligned (the least significant bit
is the least significant bit of last byte). Input key data is copied into the internal representation.

short

NullPointerException23 - if the keyData parameter is null

All Known Subinterfaces: DSAPrivateKey164, DSAPublicKey166

## public interface DSAKey

The DSAKey interface is the base interface for the DSA algorithm’s private and public key implementations. A
DSA private key implementation must also implement the DSAPrivateKey interface methods. A DSA public
key implementation must also implement the DSAPublicKey interface methods.

When all four components of the key (X or Y,P,Q,G) are set, the key is initialized and ready for use.

See Also: DSAPublicKey166, DSAPrivateKey164, KeyBuilder189, Signature226,

 short getG160(byte[] buffer, short offset)
 short getP161(byte[] buffer, short offset)
 short getQ161(byte[] buffer, short offset)
 void setG161(byte[] buffer, short offset, short length)
 void setP162(byte[] buffer, short offset, short length)
 void setQ162(byte[] buffer, short offset, short length)

getG(byte[] buffer, short offset)

public short getG(byte[] buffer, short offset)

Returns the base parameter value of the key in plain text. The data format is big-endian and right-aligned

offset - the offset into the output buffer at which the base parameter value begins

Returns: the byte length of the base parameter value returned

• CryptoException.UNINITIALIZED_KEY if the base parameter has not been successfully

getP(byte[] buffer, short offset)

getP(byte[] buffer, short offset)

public short getP(byte[] buffer, short offset)

Returns the prime parameter value of the key in plain text. The data format is big-endian and right-aligned

offset - the offset into the output buffer at which the prime parameter value starts

Returns: the byte length of the prime parameter value returned

• CryptoException.UNINITIALIZED_KEY if the prime parameter has not been successfully

getQ(byte[] buffer, short offset)

public short getQ(byte[] buffer, short offset)

Returns the subprime parameter value of the key in plain text. The data format is big-endian and right-

offset - the offset into the output buffer at which the subprime parameter value begins

Returns: the byte length of the subprime parameter value returned

• CryptoException.UNINITIALIZED_KEY if the subprime parameter has not been

setG(byte[] buffer, short offset, short length)

public void setG(byte[] buffer, short offset, short length)

Sets the base parameter value of the key. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input base parameter data is copied into the internal

Cipher object specified via setKeyCipher() is not null, the base parameter value is decrypted

setP(byte[] buffer, short offset, short length)

offset - the offset into the input buffer at which the base parameter value begins

length - the length of the base parameter value

setP(byte[] buffer, short offset, short length)

public void setP(byte[] buffer, short offset, short length)

Sets the prime parameter value of the key. The plain text data format is big-endian and right-aligned (the
least significant bit is the least significant bit of last byte). Input prime parameter data is copied into the
internal representation.

Cipher object specified via setKeyCipher() is not null, the prime parameter value is
decrypted using the Cipher object.

offset - the offset into the input buffer at which the prime parameter value begins

length - the length of the prime parameter value

public void setQ(byte[] buffer, short offset, short length)

Sets the subprime parameter value of the key. The plain text data format is big-endian and right-aligned (the
least significant bit is the least significant bit of last byte). Input subprime parameter data is copied into the
internal representation.

Cipher object specified via setKeyCipher() is not null, the subprime parameter value is
decrypted using the Cipher object.

offset - the offset into the input buffer at which the subprime parameter value begins

length - the length of the subprime parameter value

All Superinterfaces: DSAKey160, Key184, PrivateKey208

## public interface DSAPrivateKey extends PrivateKey208, DSAKey160

The DSAPrivateKey interface is used to sign data using the DSA algorithm. An implementation of
DSAPrivateKey interface must also implement the DSAKey interface methods.

When all four components of the key (X,P,Q,G) are set, the key is initialized and ready for use.

See Also: DSAPublicKey166, KeyBuilder189, Signature226,

 short getX164(byte[] buffer, short offset)
 void setX165(byte[] buffer, short offset, short length)

Methods inherited from interface DSAKey160

getG(byte[], short)160, getP(byte[], short)161, getQ(byte[], short)161, setG(byte[],
short, short)161, setP(byte[], short, short)162, setQ(byte[], short, short)162

getX(byte[] buffer, short offset)

public short getX(byte[] buffer, short offset)

Returns the value of the key in plain text. The data format is big-endian and right-aligned (the least

setX(byte[] buffer, short offset, short length)

offset - the offset into the output buffer at which the key value starts

Returns: the byte length of the key value returned

• CryptoException.UNINITIALIZED_KEY if the value of the key has not been successfully

setX(byte[] buffer, short offset, short length)

public void setX(byte[] buffer, short offset, short length)

Sets the value of the key. When the base, prime and subprime parameters are initialized and the key value is
set, the key is ready for use. The plain text data format is big-endian and right-aligned (the least significant
bit is the least significant bit of last byte). Input key data is copied into the internal representation.

offset - the offset into the input buffer at which the modulus value begins

length - the length of the modulus

• CryptoException.ILLEGAL_VALUE if the input key data length is inconsistent with the

All Superinterfaces: DSAKey160, Key184, PublicKey209

## public interface DSAPublicKey extends PublicKey209, DSAKey160

The DSAPublicKey interface is used to verify signatures on signed data using the DSA algorithm. An
implementation of DSAPublicKey interface must also implement the DSAKey interface methods.

When all four components of the key (Y,P,Q,G) are set, the key is initialized and ready for use.

See Also: DSAPrivateKey164, KeyBuilder189, Signature226,

 short getY166(byte[] buffer, short offset)
 void setY167(byte[] buffer, short offset, short length)

Methods inherited from interface DSAKey160

getG(byte[], short)160, getP(byte[], short)161, getQ(byte[], short)161, setG(byte[],
short, short)161, setP(byte[], short, short)162, setQ(byte[], short, short)162

getY(byte[] buffer, short offset)

public short getY(byte[] buffer, short offset)

Returns the value of the key in plain text. The data format is big-endian and right-aligned (the least

setY(byte[] buffer, short offset, short length)

offset - the offset into the input buffer at which the key value starts

Returns: the byte length of the key value returned

• CryptoException.UNINITIALIZED_KEY if the value of the key has not been successfully

setY(byte[] buffer, short offset, short length)

public void setY(byte[] buffer, short offset, short length)

Sets the value of the key. When the base, prime and subprime parameters are initialized and the key value is
set, the key is ready for use. The plain text data format is big-endian and right-aligned (the least significant
bit is the least significant bit of last byte). Input key data is copied into the internal representation.

offset - the offset into the input buffer at which the key value begins

length - the length of the key value

• CryptoException.ILLEGAL_VALUE if the input key data length is inconsistent with the

All Known Subinterfaces: ECPrivateKey175, ECPublicKey177

## public interface ECKey

The ECKey interface is the base interface for the EC algorithm’s private and public key implementations. An
EC private key implementation must also implement the ECPrivateKey interface methods. An EC public
key implementation must also implement the ECPublicKey interface methods.

The equation of the curves for keys of type TYPE_EC_FP_PUBLIC or TYPE_EC_FP_PRIVATE is y^2 = x^3
+ A * x + B. The equation of the curves for keys of type TYPE_EC_F2M_PUBLIC or
TYPE_EC_F2M_PRIVATE is y^2 + x * y = x^3 + A * x^2 + B.

The notation used to describe parameters specific to the EC algorithm is based on the naming conventions
established in [IEEE P1363].

See Also: ECPublicKey177, ECPrivateKey175, KeyBuilder189, Signature226,

javacardx.crypto.KeyEncryption275, KeyAgreement186

 short getA168(byte[] buffer, short offset)
 short getB169(byte[] buffer, short offset)
 short getField169(byte[] buffer, short offset)
 short getG170(byte[] buffer, short offset)
 short getK170()
 short getR170(byte[] buffer, short offset)
 void setA171(byte[] buffer, short offset, short length)
 void setB171(byte[] buffer, short offset, short length)
 void setFieldF2M172(short e)
 void setFieldF2M172(short e1, short e2, short e3)
 void setFieldFP173(byte[] buffer, short offset, short length)
 void setG173(byte[] buffer, short offset, short length)
 void setK174(short K)
 void setR174(byte[] buffer, short offset, short length)

getA(byte[] buffer, short offset)

public short getA(byte[] buffer, short offset)

getB(byte[] buffer, short offset)

Returns the first coefficient of the curve of the key.  For keys of type TYPE_EC_FP_PRIVATE or
TYPE_EC_FP_PUBLIC, this is the value of A as an integer modulo the field specification parameter p,
coefficients which represents the value of A in the field. The plain text data format is big-endian and right-

offset - the offset into the output buffer at which the coefficient value is to begin

Returns: the byte length of the coefficient

• CryptoException.UNINITIALIZED_KEY if the coefficient of the curve of the key has not

been successfully initialized since the time the initialized state of the key was set to false.

getB(byte[] buffer, short offset)

public short getB(byte[] buffer, short offset)

Returns the second coefficient of the curve of the key. For keys of type TYPE_EC_FP_PRIVATE or
TYPE_EC_FP_PUBLIC, this is the value of B as an integer modulo the field specification parameter p,
coefficients which represents the value of B in the field. The plain text data format is big-endian and right-

offset - the offset into the output buffer at which the coefficient value is to begin

Returns: the byte length of the coefficient

• CryptoException.UNINITIALIZED_KEY if the second coefficient of the curve of the key has

not been successfully initialized since the time the initialized state of the key was set to false.

getField(byte[] buffer, short offset)

public short getField(byte[] buffer, short offset)

Returns the field specification parameter value of the key. For keys of type TYPE_EC_FP_PRIVATE or
TYPE_EC_FP_PUBLIC, this is the value of the prime p corresponding to the field GF(p). For keys of type
TYPE_EC_F2M_PRIVATE or TYPE_EC_F2M_PUBLIC, it is the value whose bit representation specifies
the polynomial with binary coefficients used to define the arithmetic operations in the field GF(2^n) The
plain text data format is big-endian and right-aligned (the least significant bit is the least significant bit of
last byte).

getG(byte[] buffer, short offset)

offset - the offset into the output buffer at which the parameter value is to begin

Returns: the byte length of the parameter

• CryptoException.UNINITIALIZED_KEY if the field specification parameter value of the key
has not been successfully initialized since the time the initialized state of the key was set to false.

getG(byte[] buffer, short offset)

public short getG(byte[] buffer, short offset)

Returns the fixed point of the curve. The point is represented as an octet string in compressed or
uncompressed forms as per ANSI X9.62. The plain text data format is big-endian and right-aligned (the

offset - the offset into the output buffer at which the point specification data is to begin

Returns: the byte length of the point specification

• CryptoException.UNINITIALIZED_KEY if the fixed point of the curve of the key has not

been successfully initialized since the time the initialized state of the key was set to false.

getK()

public short getK()

Returns the cofactor of the order of the fixed point G of the curve.

Returns: the value of the cofactor

• CryptoException.UNINITIALIZED_KEY if the cofactor of the order of the fixed point G of
the curve of the key has not been successfully initialized since the time the initialized state of the key
was set to false.

getR(byte[] buffer, short offset)

public short getR(byte[] buffer, short offset)

setA(byte[] buffer, short offset, short length)

Returns the order of the fixed point G of the curve. The plain text data format is big-endian and right-

offset - the offset into the input buffer at which the order begins

Returns: the byte length of the order

• CryptoException.UNINITIALIZED_KEY if the order of the fixed point G of the curve of the
key has not been successfully initialized since the time the initialized state of the key was set to false.

setA(byte[] buffer, short offset, short length)

public void setA(byte[] buffer, short offset, short length)

Sets the first coefficient of the curve of the key. For keys of type TYPE_EC_FP_PRIVATE or
TYPE_EC_FP_PUBLIC, this is the value of A as an integer modulo the field specification parameter p,
coefficients which represents the value of A in the field. The plain text data format is big-endian and right-
aligned (the least significant bit is the least significant bit of last byte). Input parameter data is copied into
the internal representation.

offset - the offset into the input buffer at which the coefficient value begins

length - the byte length of the coefficient value

length or if input data decryption is required and fails.

setB(byte[] buffer, short offset, short length)

public void setB(byte[] buffer, short offset, short length)

Sets the second coefficient of the curve of the key. For keys of type TYPE_EC_FP_PRIVATE or
TYPE_EC_FP_PUBLIC, this is the value of B as an integer modulo the field specification parameter p,
coefficients which represents the value of B in the field. The plain text data format is big-endian and right-

setFieldF2M(short e)

aligned (the least significant bit is the least significant bit of last byte). Input parameter data is copied into
the internal representation.

offset - the offset into the input buffer at which the coefficient value begins

length - the byte length of the coefficient value

length or if input data decryption is required and fails.

setFieldF2M(short e)

public void setFieldF2M(short e)

Sets the field specification parameter value for keys of type TYPE_EC_F2M_PUBLIC or
TYPE_EC_F2M_PRIVATE in the case where the polynomial is a trinomial, of the form x^n + x^e + 1
(where n is the bit length of the key). It is required that n > e > 0.

e - the value of the intermediate exponent of the trinomial

• CryptoException.ILLEGAL_VALUE if the input parameter e is not such that 0 < e < n.

• CryptoException.NO_SUCH_ALGORITHM if the key is neither of type

TYPE_EC_F2M_PUBLIC nor TYPE_EC_F2M_PRIVATE.

setFieldF2M(short e1, short e2, short e3)

public void setFieldF2M(short e1, short e2, short e3)

Sets the field specification parameter value for keys of type TYPE_EC_F2M_PUBLIC or
TYPE_EC_F2M_PRIVATE in the case where the polynomial is a pentanomial, of the form x^n + x^e1 +
x^e2 + x^e3 + 1 (where n is the bit length of the key). It is required for all ei where ei = {e1, e2, e3} that n
> ei > 0.

e1 - the value of the first of the intermediate exponents of the pentanomial

e2 - the value of the second of the intermediate exponent of the pentanomial

e3 - the value of the third of the intermediate exponents

setFieldFP(byte[] buffer, short offset, short length)

• CryptoException.ILLEGAL_VALUE if the input parameters ei where ei = {e1, e2, e3} are

not such that for all ei, n > ei > 0.

• CryptoException.NO_SUCH_ALGORITHM if the key is neither of type

TYPE_EC_F2M_PUBLIC nor TYPE_EC_F2M_PRIVATE.

setFieldFP(byte[] buffer, short offset, short length)

public void setFieldFP(byte[] buffer, short offset, short length)

Sets the field specification parameter value for keys of type TYPE_EC_FP_PRIVATE or
TYPE_EC_FP_PUBLIC. The specified value is the prime p corresponding to the field GF(p). The plain
text data format is big-endian and right-aligned (the least significant bit is the least significant bit of last
byte). Input parameter data is copied into the internal representation.

length - the byte length of the parameter value

length or if input data decryption is required and fails.

• CryptoException.NO_SUCH_ALGORITHM if the key is neither of type

TYPE_EC_FP_PUBLIC nor TYPE_EC_FP_PRIVATE.

setG(byte[] buffer, short offset, short length)

public void setG(byte[] buffer, short offset, short length)

Sets the fixed point of the curve. The point should be specified as an octet string as per ANSI X9.62. A
specific implementation need not support the compressed form, but must support the uncompressed form of
the point.  The plain text data format is big-endian and right-aligned (the least significant bit is the least
significant bit of last byte). Input parameter data is copied into the internal representation.

offset - the offset into the input buffer at which the point specification begins

length - the byte length of the point specification

setK(short K)

• CryptoException.ILLEGAL_VALUE if the input parameter data format is incorrect, or if the
input parameter data is inconsistent with the key length, or if input data decryption is required and
fails.

setK(short K)

public void setK(short K)

Sets the cofactor of the order of the fixed point G of the curve. The cofactor need not be specified for the
key to be initialized. However, the KeyAgreement algorithm type ALG_EC_SVDP_DHC requires that
the cofactor, K, be initialized.

K - the value of the cofactor

setR(byte[] buffer, short offset, short length)

public void setR(byte[] buffer, short offset, short length)

Sets the order of the fixed point G of the curve. The plain text data format is big-endian and right-aligned
(the least significant bit is the least significant bit of last byte). Input parameter data is copied into the
internal representation.

offset - the offset into the input buffer at which the order begins

length - the byte length of the order

length, or if input data decryption is required and fails.

All Superinterfaces: ECKey168, Key184, PrivateKey208

## public interface ECPrivateKey extends PrivateKey208, ECKey168

The ECPrivateKey interface is used to generate signatures on data using the ECDSA (Elliptic Curve Digital
Signature Algorithm) and to generate shared secrets using the ECDH (Elliptic Curve Diffie-Hellman)
algorithm. An implementation of ECPrivateKey interface must also implement the ECKey interface
methods.

When all components of the key (S, A, B, G, R, Field) are set, the key is initialized and ready for use. In
addition, the KeyAgreement algorithm type ALG_EC_SVDP_DHC requires that the cofactor, K, be
initialized.

The notation used to describe parameters specific to the EC algorithm is based on the naming conventions
established in [IEEE P1363].

See Also: ECPublicKey177, KeyBuilder189, Signature226,

javacardx.crypto.KeyEncryption275, KeyAgreement186

 short getS176(byte[] buffer, short offset)
 void setS176(byte[] buffer, short offset, short length)

Methods inherited from interface ECKey168

getA(byte[], short)168, getB(byte[], short)169, getField(byte[], short)169,
getG(byte[], short)170, getK()170, getR(byte[], short)170, setA(byte[], short,
short)171, setB(byte[], short, short)171, setFieldF2M(short)172, setFieldF2M(short,
short, short)172, setFieldFP(byte[], short, short)173, setG(byte[], short, short)173,
setK(short)174, setR(byte[], short, short)174

getS(byte[] buffer, short offset)

getS(byte[] buffer, short offset)

public short getS(byte[] buffer, short offset)

Returns the value of the secret key in plaintext form.  The data format is big-endian and right-aligned (the

offset - the offset into the input buffer at which the secret value is to begin

Returns: the byte length of the secret value

• CryptoException.UNINITIALIZED_KEY if the value of the secret key has not been

setS(byte[] buffer, short offset, short length)

public void setS(byte[] buffer, short offset, short length)

Sets the value of the secret key. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input parameter data is copied into the internal

offset - the offset into the input buffer at which the secret value is to begin

length - the byte length of the secret value

• CryptoException.ILLEGAL_VALUE if the input key data is inconsistent with the key length or

if input data decryption is required and fails.

All Superinterfaces: ECKey168, Key184, PublicKey209

## public interface ECPublicKey extends PublicKey209, ECKey168

The ECPublicKey interface is used to verify signatures on signed data  using the ECDSA algorithm and to
generate shared secrets using the ECDH algorithm. An implementation of ECPublicKey interface must also
implement the ECKey interface methods.

When all components of the key (W, A, B, G, R, Field) are set, the key is initialized and ready for use.

The notation used to describe parameters specific to the EC algorithm is based on the naming conventions
established in [IEEE P1363].

See Also: ECPrivateKey175, KeyBuilder189, Signature226,

javacardx.crypto.KeyEncryption275, KeyAgreement186

 short getW178(byte[] buffer, short offset)
 void setW178(byte[] buffer, short offset, short length)

Methods inherited from interface ECKey168

getA(byte[], short)168, getB(byte[], short)169, getField(byte[], short)169,
getG(byte[], short)170, getK()170, getR(byte[], short)170, setA(byte[], short,
short)171, setB(byte[], short, short)171, setFieldF2M(short)172, setFieldF2M(short,
short, short)172, setFieldFP(byte[], short, short)173, setG(byte[], short, short)173,
setK(short)174, setR(byte[], short, short)174

getW(byte[] buffer, short offset)

getW(byte[] buffer, short offset)

public short getW(byte[] buffer, short offset)

Returns the point of the curve comprising the public key in plain text form. The point is represented as an
octet string in compressed or uncompressed forms as per ANSI X9.62. The data format is big-endian and
right-aligned (the least significant bit is the least significant bit of last byte).

offset - the offset into the output buffer at which the point specification data is to begin

Returns: the byte length of the point specification

• CryptoException.UNINITIALIZED_KEY if the point of the curve comprising the public key
has not been successfully initialized since the time the initialized state of the key was set to false.

setW(byte[] buffer, short offset, short length)

public void setW(byte[] buffer, short offset, short length)

Sets the point of the curve comprising the public key. The point should be specified as an octet string as per
ANSI X9.62. A specific implementation need not support the compressed form, but must support the
uncompressed form of the point. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input parameter data is copied into the internal

offset - the offset into the input buffer at which the point specification begins

length - the byte length of the point specification

• CryptoException.ILLEGAL_VALUE if the input parameter data format is incorrect, or if the
input parameter data is inconsistent with the key length, or if input data decryption is required and
fails.

## public interface HMACKey extends SecretKey225

HMACKey contains a key for HMAC operations. This key can be of any length, but it is strongly recommended
that the key is not shorter than the byte length of the hash output used in the HMAC implementation. Keys with
length greater than the hash block length are first hashed with the hash algorithm used for the HMAC

Implementations must support an HMAC key length equal to the length of the supported hash algorithm block
size (e.g 64 bits for SHA-1)

 byte getKey179(byte[] keyData, short kOff)
 void setKey180(byte[] keyData, short kOff, short kLen)

setKey(byte[] keyData, short kOff, short kLen)

Returns the Key data in plain text. The key can be any length, but should be longer than the byte length of
the hash algorithm output used. The data format is big-endian and right-aligned (the least significant bit is
the least significant bit of last byte).

setKey(byte[] keyData, short kOff, short kLen)

public void setKey(byte[] keyData, short kOff, short kLen)

Sets the Key data. The data format is big-endian and right-aligned (the least significant bit is the least
significant bit of last byte). Input key data is copied into the internal representation.

kLen - the byte length of the key initialization data

short

NullPointerException23 - if the keyData parameter is null

+--MessageDigest203

+--javacard.security.InitializedMessageDigest

## public abstract class InitializedMessageDigest extends MessageDigest203

The InitializedMessageDigest class is a subclass of the base class MessageDigest. This class is
used to generate a hash representing a specified message but with the additional capability to initialize the
starting hash value corresponding to a previously hashed part of the message. Implementations of
InitializedMessageDigest algorithms must extend this class and implement all the abstract methods.

A tear or card reset event resets a InitializedMessageDigest object to the initial state (state upon
construction).

Even if a transaction is in progress, update of intermediate result state in the implementation instance shall not

protected InitializedMessageDigest182()

abstract void setInitialDigest182(byte[] initialDigestBuf, short

initialDigestOffset, short initialDigestLength, byte[]
digestedMsgLenBuf, short digestedMsgLenOffset, short
digestedMsgLenLength)

Fields inherited from class MessageDigest203

ALG_MD5204, ALG_RIPEMD160204, ALG_SHA204, ALG_SHA_256204, ALG_SHA_384204,
ALG_SHA_512204, LENGTH_MD5204, LENGTH_RIPEMD160205, LENGTH_SHA205, LENGTH_SHA_256205,
LENGTH_SHA_384205, LENGTH_SHA_512205

Methods inherited from class MessageDigest203

do Final(byte[], short, short, byte[], short)205, getAlgorithm()206,
getInitializedMessageDigestInstance(byte, boolean)206, getInstance(byte, boolean)206,
getLength()207, reset()207, update(byte[], short, short)207

protected InitializedMessageDigest()

protected constructor

setInitialDigest(byte[] initialDigestBuf, short initialDigestOffset, short initialDigestLength, byte[]

digestedMsgLenBuf, short digestedMsgLenOffset, short digestedMsgLenLength)

public abstract void setInitialDigest(byte[] initialDigestBuf, short

initialDigestOffset, short initialDigestLength, byte[] digestedMsgLenBuf, short
digestedMsgLenOffset, short digestedMsgLenLength)

This method initializes the starting hash value in place of the default value used by the MessageDigest
superclass. The starting hash value represents the previously computed hash (using the same algorithm) of
the first part of the message. The remaining bytes of the message must be presented to this
InitializedMessageDigest object via the update and do Final methods to generate the final
message digest.

• The maximum allowed value of the byte length of the first part of the message is algorithm specific

initialDigestBuf - input buffer containing the starting hash value representing the previously
computed hash (using the same algorithm) of first part of the message

initialDigestOffset - offset into initialDigestBuf array where initial digest value data
begins

initialDigestLength - the length of data in initialDigestBuf array.

digestedMsgLenBuf - the byte array containing the number of bytes in the first part of the message
that has previously been hashed to obtain the specified initial digest value value

digestedMsgLenOffset - the offset within digestedMsgLenBuf where the digested length
begins(the bytes starting at this offset for digestedMsgLenLength bytes are concatenated to form
the actual digested message length value)

digestedMsgLenLength - byte length of the digested length

setInitialDigest(byte[] initialDigestBuf, short initialDigestOffset, short initialDigestLength, byte[]

• CryptoException.ILLEGAL_VALUE if the parameter initialDigestLength is not

equal to the length of message digest of the algorithm (see LENGTH_* constants LENGTH_SHA205)
or if the number of bytes in the first part of the message that has previously been hashed is 0 or not a
multiple of the algorithm’s block size or greater than the maximum length supported by the algorithm
(see ALG_* algorithm descriptions ALG_SHA204).

All Known Subinterfaces: AESKey149, DESKey158, DSAPrivateKey164, DSAPublicKey166,
ECPrivateKey175, ECPublicKey177, HMACKey179, KoreanSEEDKey201, PrivateKey208,
PublicKey209, RSAPrivateCrtKey213, RSAPrivateKey219, RSAPublicKey222,
SecretKey225

## public interface Key

The Key interface is the base interface for all keys.

A Key object sets its initialized state to true only when all the associated Key object parameters have been set at
least once since the time the initialized state was set to false.
A newly created Key object sets its initialized state to false. Invocation of the clearKey() method sets the
initialized state to false. A key with transient key data sets its initialized state to false on the associated clear
events.

See Also: KeyBuilder189

 void clearKey184()
 short getSize184()
 byte getType185()

 boolean is Initialized185()

clearKey()

public void clearKey()

Clears the key and sets its initialized state to false.

getSize()

public short getSize()

Returns the key size in number of bits.

Returns: the key size in number of bits

getType()

getType()

public byte getType()

Returns the key interface type.

Returns: the key interface type. Valid codes listed in TYPE_* constants See

TYPE_DES_TRANSIENT_RESET194.

See Also: KeyBuilder189

is Initialized()

public boolean is Initialized()

Reports the initialized state of the key. Keys must be initialized before being used.

A Key object sets its initialized state to true only when all the associated Key object parameters have been
set at least once since the time the initialized state was set to false.

A newly created Key object sets its initialized state to false. Invocation of the clearKey() method sets
the initialized state to false. A key with transient key data sets its initialized state to false on the associated
clear events.

Returns: true if the key has been initialized

+--javacard.security.KeyAgreement

## public abstract class KeyAgreement

The KeyAgreement class is the base class for key agreement algorithms such as Diffie-Hellman and EC
Diffie-Hellman [IEEE P1363]. Implementations of KeyAgreement algorithms must extend this class and
implement all the abstract methods. A tear or card reset event resets an initialized KeyAgreement object to
the state it was in when previously initialized via a call to init().

static byte ALG_EC_SVDP_DH186
static byte ALG_EC_SVDP_DHC187

protected KeyAgreement187()

abstract short generateSecret187(byte[] publicData, short publicOffset, short

publicLength, byte[] secret, short secretOffset)

abstract byte getAlgorithm187()

static KeyAgreement186 getInstance188(byte algorithm, boolean externalAccess)

abstract void init188(PrivateKey208 privKey)

ALG_EC_SVDP_DH

public static final byte ALG_EC_SVDP_DH

Elliptic curve secret value derivation primitive, Diffie-Hellman version, as per [IEEE P1363].

ALG_EC_SVDP_DHC

ALG_EC_SVDP_DHC

public static final byte ALG_EC_SVDP_DHC

Elliptic curve secret value derivation primitive, Diffie-Hellman version, with cofactor multiplication, as per
[IEEE P1363]. (output value is to be equal to that from ALG_EC_SVDP_DH)

KeyAgreement()

protected KeyAgreement()

Protected constructor.

generateSecret(byte[] publicData, short publicOffset, short publicLength, byte[] secret, short

secretOffset)

public abstract short generateSecret(byte[] publicData, short publicOffset, short

publicLength, byte[] secret, short secretOffset)

Generates the secret data as per the requested algorithm using the PrivateKey specified during
initialization and the public key data provided. Note that in the case of the algorithms ALG_EC_SVDP_DH
and ALG_EC_SVDP_DHC the public key data provided should be the public elliptic curve point of the
second party in the protocol, specified as per ANSI X9.62. A specific implementation need not support the
compressed form, but must support the uncompressed form of the point.

publicData - buffer holding the public data of the second party

publicOffset - offset into the publicData buffer at which the data begins

publicLength - byte length of the public data

secret - buffer to hold the secret output

secretOffset - offset into the secret array at which to start writing  the secret

Returns: byte length of the secret

• CryptoException.ILLEGAL_VALUE if the publicData data format is incorrect, or if the

publicData data is inconsistent with the PrivateKey specified during initialization.

• CryptoException.INVALID_INIT if this KeyAgreement object is not initialized.

Gets the KeyAgreement algorithm.

public static final KeyAgreement186 getInstance(byte algorithm, boolean externalAccess)

Creates a KeyAgreement object instance of the selected algorithm.

algorithm - the desired key agreement algorithm Valid codes listed in ALG_* constants above, for
example, ALG_EC_SVDP_DH186.
externalAccess - if true indicates that the instance will be shared among multiple applet
instances and that the KeyAgreement instance will also be accessed (via a Shareable interface)
when the owner of the KeyAgreement instance is not the currently selected applet. If true the
implementation must not allocate CLEAR_ON_DESELECT transient space for internal data.

Returns: the KeyAgreement object instance of the requested algorithm

init(PrivateKey208 privKey)

public abstract void init(PrivateKey208 privKey)

Initializes the object with the given private key.

privKey - the private key

• CryptoException.ILLEGAL_VALUE if the input key type is inconsistent with the

KeyAgreement algorithm, for example, if the KeyAgreement algorithm is ALG_EC_SVDP_DH
and the key type is TYPE_RSA_PRIVATE, or if privKey is inconsistent with the implementation.

• CryptoException.UNINITIALIZED_KEY if privKey is uninitialized, or if the

KeyAgreement algorithm is set to ALG_EC_SVDP_DHC and the cofactor, K, has not been

+--javacard.security.KeyBuilder

## public class KeyBuilder

The KeyBuilder class is a key object factory.

static short LENGTH_AES_128190
static short LENGTH_AES_192190
static short LENGTH_AES_256190
static short LENGTH_DES191
static short LENGTH_DES3_2KEY191
static short LENGTH_DES3_3KEY191
static short LENGTH_DSA_1024191
static short LENGTH_DSA_512191
static short LENGTH_DSA_768191
static short LENGTH_EC_F2M_113191
static short LENGTH_EC_F2M_131191
static short LENGTH_EC_F2M_163191
static short LENGTH_EC_F2M_193191
static short LENGTH_EC_FP_112192
static short LENGTH_EC_FP_128192
static short LENGTH_EC_FP_160192
static short LENGTH_EC_FP_192192
static short LENGTH_HMAC_SHA_1_BLOCK_64192
static short LENGTH_HMAC_SHA_256_BLOCK_64192
static short LENGTH_HMAC_SHA_384_BLOCK_128192
static short LENGTH_HMAC_SHA_512_BLOCK_128192
static short LENGTH_KOREAN_SEED_128192
static short LENGTH_RSA_1024192
static short LENGTH_RSA_1280193
static short LENGTH_RSA_1536193
static short LENGTH_RSA_1984193
static short LENGTH_RSA_2048193
static short LENGTH_RSA_512193
static short LENGTH_RSA_736193
static short LENGTH_RSA_768193
static short LENGTH_RSA_896193
static byte TYPE_AES193

static byte TYPE_AES_TRANSIENT_DESELECT193
static byte TYPE_AES_TRANSIENT_RESET194
static byte TYPE_DES194
static byte TYPE_DES_TRANSIENT_DESELECT194
static byte TYPE_DES_TRANSIENT_RESET194
static byte TYPE_DSA_PRIVATE194
static byte TYPE_DSA_PUBLIC194
static byte TYPE_EC_F2M_PRIVATE194
static byte TYPE_EC_F2M_PUBLIC194
static byte TYPE_EC_FP_PRIVATE194
static byte TYPE_EC_FP_PUBLIC195
static byte TYPE_HMAC195
static byte TYPE_HMAC_TRANSIENT_DESELECT195
static byte TYPE_HMAC_TRANSIENT_RESET195
static byte TYPE_KOREAN_SEED195
static byte TYPE_KOREAN_SEED_TRANSIENT_DESELECT195
static byte TYPE_KOREAN_SEED_TRANSIENT_RESET195
static byte TYPE_RSA_CRT_PRIVATE195
static byte TYPE_RSA_PRIVATE196
static byte TYPE_RSA_PUBLIC196

static Key184 buildKey196(byte keyType, short keyLength, boolean

keyEncryption)

LENGTH_AES_128

public static final short LENGTH_AES_128

AES Key Length LENGTH_AES_128 = 128.

LENGTH_AES_192

public static final short LENGTH_AES_192

AES Key Length LENGTH_AES_192 = 192.

LENGTH_AES_256

public static final short LENGTH_AES_256

AES Key Length LENGTH_AES_256 = 256.

LENGTH_DES

LENGTH_DES

public static final short LENGTH_DES

DES Key Length LENGTH_DES = 64.

LENGTH_DES3_2KEY

public static final short LENGTH_DES3_2KEY

DES Key Length LENGTH_DES3_2KEY = 128.

LENGTH_DES3_3KEY

public static final short LENGTH_DES3_3KEY

DES Key Length LENGTH_DES3_3KEY = 192.

LENGTH_DSA_1024

public static final short LENGTH_DSA_1024

DSA Key Length LENGTH_DSA_1024 = 1024.

LENGTH_DSA_512

public static final short LENGTH_DSA_512

DSA Key Length LENGTH_DSA_512 = 512.

LENGTH_DSA_768

public static final short LENGTH_DSA_768

DSA Key Length LENGTH_DSA_768 = 768.

LENGTH_EC_F2M_113

public static final short LENGTH_EC_F2M_113

EC Key Length LENGTH_EC_F2M_113 = 113.

LENGTH_EC_F2M_131

public static final short LENGTH_EC_F2M_131

EC Key Length LENGTH_EC_F2M_131 = 131.

LENGTH_EC_F2M_163

public static final short LENGTH_EC_F2M_163

EC Key Length LENGTH_EC_F2M_163 = 163.

LENGTH_EC_F2M_193

public static final short LENGTH_EC_F2M_193

EC Key Length LENGTH_EC_F2M_193 = 193.

LENGTH_EC_FP_112

LENGTH_EC_FP_112

public static final short LENGTH_EC_FP_112

EC Key Length LENGTH_EC_FP_112 = 112.

LENGTH_EC_FP_128

public static final short LENGTH_EC_FP_128

EC Key Length LENGTH_EC_FP_128 = 128.

LENGTH_EC_FP_160

public static final short LENGTH_EC_FP_160

EC Key Length LENGTH_EC_FP_160 = 160.

LENGTH_EC_FP_192

public static final short LENGTH_EC_FP_192

EC Key Length LENGTH_EC_FP_192 = 192.

LENGTH_HMAC_SHA_1_BLOCK_64

public static final short LENGTH_HMAC_SHA_1_BLOCK_64

HMAC Key Length LENGTH_HMAC_SHA_1_BLOCK_64 = 64.

LENGTH_HMAC_SHA_256_BLOCK_64

public static final short LENGTH_HMAC_SHA_256_BLOCK_64

HMAC Key Length LENGTH_HMAC_SHA_256_BLOCK_64 = 64.

LENGTH_HMAC_SHA_384_BLOCK_128

public static final short LENGTH_HMAC_SHA_384_BLOCK_128

HMAC Key Length LENGTH_HMAC_SHA_384_BLOCK_128 = 64.

LENGTH_HMAC_SHA_512_BLOCK_128

public static final short LENGTH_HMAC_SHA_512_BLOCK_128

HMAC Key Length LENGTH_HMAC_SHA_512_BLOCK_128 = 64.

LENGTH_KOREAN_SEED_128

public static final short LENGTH_KOREAN_SEED_128

Korean Seed Key Length LENGTH_KOREAN_SEED_128 = 128.

LENGTH_RSA_1024

public static final short LENGTH_RSA_1024

RSA Key Length LENGTH_RSA_1024 = 1024.

LENGTH_RSA_1280

LENGTH_RSA_1280

public static final short LENGTH_RSA_1280

RSA Key Length LENGTH_RSA_1280 = 1280.

LENGTH_RSA_1536

public static final short LENGTH_RSA_1536

RSA Key Length LENGTH_RSA_1536 = 1536.

LENGTH_RSA_1984

public static final short LENGTH_RSA_1984

RSA Key Length LENGTH_RSA_1984 = 1984.

LENGTH_RSA_2048

public static final short LENGTH_RSA_2048

RSA Key Length LENGTH_RSA_2048 = 2048.

LENGTH_RSA_512

public static final short LENGTH_RSA_512

RSA Key Length LENGTH_RSA_512 = 512.

LENGTH_RSA_736

public static final short LENGTH_RSA_736

RSA Key Length LENGTH_RSA_736 = 736.

LENGTH_RSA_768

public static final short LENGTH_RSA_768

RSA Key Length LENGTH_RSA_768 = 768.

LENGTH_RSA_896

public static final short LENGTH_RSA_896

RSA Key Length LENGTH_RSA_896 = 896.

TYPE_AES

public static final byte TYPE_AES

Key object which implements interface type AESKey with persistent key data.

TYPE_AES_TRANSIENT_DESELECT

public static final byte TYPE_AES_TRANSIENT_DESELECT

Key object which implements interface type AESKey with CLEAR_ON_DESELECT transient key data.

This Key object implicitly performs a clearKey() on power on, card reset and applet deselection.

TYPE_AES_TRANSIENT_RESET

TYPE_AES_TRANSIENT_RESET

public static final byte TYPE_AES_TRANSIENT_RESET

Key object which implements interface type AESKey with CLEAR_ON_RESET transient key data.

TYPE_DES

public static final byte TYPE_DES

Key object which implements interface type DESKey with persistent key data.

TYPE_DES_TRANSIENT_DESELECT

public static final byte TYPE_DES_TRANSIENT_DESELECT

Key object which implements interface type DESKey with CLEAR_ON_DESELECT transient key data.

This Key object implicitly performs a clearKey() on power on, card reset and applet deselection.

TYPE_DES_TRANSIENT_RESET

public static final byte TYPE_DES_TRANSIENT_RESET

Key object which implements interface type DESKey with CLEAR_ON_RESET transient key data.

TYPE_DSA_PRIVATE

public static final byte TYPE_DSA_PRIVATE

Key object which implements the interface type DSAPrivateKey for the DSA algorithm.

TYPE_DSA_PUBLIC

public static final byte TYPE_DSA_PUBLIC

Key object which implements the interface type DSAPublicKey for the DSA algorithm.

TYPE_EC_F2M_PRIVATE

public static final byte TYPE_EC_F2M_PRIVATE

Key object which implements the interface type ECPrivateKey for EC operations over fields of
characteristic 2 with polynomial basis.

TYPE_EC_F2M_PUBLIC

public static final byte TYPE_EC_F2M_PUBLIC

Key object which implements the interface type ECPublicKey for EC operations over fields of
characteristic 2 with polynomial basis.

TYPE_EC_FP_PRIVATE

public static final byte TYPE_EC_FP_PRIVATE

Key object which implements the interface type ECPrivateKey for EC operations over large prime
fields.

TYPE_EC_FP_PUBLIC

TYPE_EC_FP_PUBLIC

public static final byte TYPE_EC_FP_PUBLIC

Key object which implements the interface type ECPublicKey for EC operations over large prime fields.

TYPE_HMAC

public static final byte TYPE_HMAC

Key object which implements interface type HMACKey with persistent key data.

TYPE_HMAC_TRANSIENT_DESELECT

public static final byte TYPE_HMAC_TRANSIENT_DESELECT

Key object which implements interface type HMACKey with CLEAR_ON_DESELECT transient key data.

TYPE_HMAC_TRANSIENT_RESET

public static final byte TYPE_HMAC_TRANSIENT_RESET

Key object which implements interface type HMACKey with CLEAR_ON_RESET transient key data.

This Key object implicitly performs a clearKey() on power on or card reset. Note, there is no length
constant associated with HMAC, since the specification states that the key can have any length.

TYPE_KOREAN_SEED

public static final byte TYPE_KOREAN_SEED

Key object which implements interface type KoreanSEEDKey with persistent key data.

TYPE_KOREAN_SEED_TRANSIENT_DESELECT

public static final byte TYPE_KOREAN_SEED_TRANSIENT_DESELECT

Key object which implements interface type KoreanSEEDKey with CLEAR_ON_DESELECT transient
key data.

TYPE_KOREAN_SEED_TRANSIENT_RESET

public static final byte TYPE_KOREAN_SEED_TRANSIENT_RESET

Key object which implements interface type KoreanSEEDKey with CLEAR_ON_RESET transient key
data.

TYPE_RSA_CRT_PRIVATE

public static final byte TYPE_RSA_CRT_PRIVATE

Key object which implements interface type RSAPrivateCrtKey which uses Chinese Remainder
Theorem.

TYPE_RSA_PRIVATE

TYPE_RSA_PRIVATE

public static final byte TYPE_RSA_PRIVATE

Key object which implements interface type RSAPrivateKey which uses modulus/exponent form.

TYPE_RSA_PUBLIC

public static final byte TYPE_RSA_PUBLIC

Key object which implements interface type RSAPublicKey.

buildKey(byte keyType, short keyLength, boolean keyEncryption)

public static Key184 buildKey(byte keyType, short keyLength, boolean keyEncryption)

Creates uninitialized cryptographic keys for signature and cipher algorithms. Only instances created by this
method may be the key objects used to initialize instances of Signature, Cipher and KeyPair. Note
that the object returned must be cast to their appropriate key type interface.

keyType - the type of key to be generated. Valid codes listed in TYPE_* constants. See
TYPE_DES_TRANSIENT_RESET194.
keyLength - the key size in bits. The valid key bit lengths are key type dependent. Some common
key lengths are listed above above in the LENGTH_* constants. See LENGTH_DES191.
keyEncryption - if true this boolean requests a key implementation which implements the
javacardx.crypto.KeyEncryption interface. The key implementation returned may
implement the javacardx.crypto.KeyEncryption interface even when this parameter is
false.

Returns: the key object instance of the requested key type, length and encrypted access

• CryptoException.NO_SUCH_ALGORITHM if the requested algorithm associated with the

specified type, size of key and key encryption interface is not supported.

+--javacard.security.KeyPair

## public final class KeyPair

This class is a container for a key pair (a public key and a private key). It does not enforce any security, and,
when initialized, should be treated like a PrivateKey.

In addition, this class features a key generation method.

See Also: PublicKey209, PrivateKey208

static byte ALG_DSA198
static byte ALG_EC_F2M198
static byte ALG_EC_FP198
static byte ALG_RSA198
static byte ALG_RSA_CRT198

KeyPair198(byte algorithm, short keyLength)
KeyPair199(PublicKey209 publicKey, PrivateKey208 privateKey)

 void genKeyPair199()
PrivateKey208 getPrivate200()
PublicKey209 getPublic200()

ALG_DSA

ALG_DSA

public static final byte ALG_DSA

KeyPair object containing a DSA key pair.

ALG_EC_F2M

public static final byte ALG_EC_F2M

KeyPair object containing an EC key pair for EC operations over fields of characteristic 2 with
polynomial basis.

ALG_EC_FP

public static final byte ALG_EC_FP

KeyPair object containing an EC key pair for EC operations over large prime fields

ALG_RSA

public static final byte ALG_RSA

KeyPair object containing a RSA key pair.

ALG_RSA_CRT

public static final byte ALG_RSA_CRT

KeyPair object containing a RSA key pair with private key in its Chinese Remainder Theorem form.

KeyPair(byte algorithm, short keyLength)

public KeyPair(byte algorithm, short keyLength)

Constructs a KeyPair instance for the specified algorithm and keylength; the encapsulated keys are
uninitialized. To initialize the KeyPair instance use the genKeyPair() method.

The encapsulated key objects are of the specified keyLength size and implement the appropriate Key
interface associated with the specified algorithm (example - RSAPublicKey interface for the public key
and RSAPrivateKey interface for the private key within an ALG_RSA key pair).

• The key objects encapsulated in the generated KeyPair object need not support the

KeyEncryption interface.

algorithm - the type of algorithm whose key pair needs to be generated. Valid codes listed in
ALG_* constants above. See ALG_RSA198.

KeyPair(PublicKey209 publicKey, PrivateKey208 privateKey)

keyLength - the key size in bits. The valid key bit lengths are key type dependent. See the
KeyBuilder class.

• CryptoException.NO_SUCH_ALGORITHM if the requested algorithm associated with the

specified type, size of key is not supported.

KeyPair(PublicKey209 publicKey, PrivateKey208 privateKey)

public KeyPair(PublicKey209 publicKey, PrivateKey208 privateKey)

Constructs a new KeyPair object containing the specified public key and private key.

Note that this constructor only stores references to the public and private key components in the generated
KeyPair object. It does not throw an exception if the key parameter objects are uninitialized.

publicKey - the public key.

privateKey - the private key.

• CryptoException.ILLEGAL_VALUE if the input parameter key objects are mismatched -

different algorithms or different key sizes. Parameter values are not checked.

• CryptoException.NO_SUCH_ALGORITHM if the algorithm associated with the specified type,

size of key is not supported.

genKeyPair()

public final void genKeyPair()

(Re)Initializes the key objects encapsulated in this KeyPair instance with new key values. The initialized
public and private key objects encapsulated in this instance will then be suitable for use with the
Signature, Cipher and KeyAgreement objects. An internal secure random number generator is
used during new key pair generation.

• For the RSA algorithm, if the exponent value in the public key object is pre-initialized, it will be

retained. Otherwise, a default value of 65537 will be used.

• For the DSA algorithm, if the p, q and g parameters of the public key object are pre-initialized, they will

be retained. Otherwise, default precomputed parameter sets will be used. The required default
precomputed values are listed in Appendix B of Java Cryptography Architecture API Specification &
Reference document.

• For the EC case, if the Field, A, B, G and R parameters of the public key object are pre-initialized, then

getPrivate()

they will be retained. Otherwise default pre-specified values MAY be used (e.g. WAP predefined
curves), since computation of random generic EC keys is infeasible on the smart card platform.

• If the time taken to generate the key values is excessive, the implementation may automatically request

additional APDU processing time from the CAD.

• CryptoException.ILLEGAL_VALUE if the pre-initialized exponent value parameter in the

RSA public key or the pre-initialized p, q, g parameter set in the DSA public key or the pre-initialized
Field, A, B, G and R parameter set in public EC key is invalid.

See Also: javacard.framework.APDU43, Signature226, javacardx.crypto.Cipher266,

RSAPublicKey222, ECKey168, DSAKey160

getPrivate()

public PrivateKey208 getPrivate()

Returns a reference to the private key component of this KeyPair object.

Returns: a reference to the private key.

getPublic()

public PublicKey209 getPublic()

Returns a reference to the public key component of this KeyPair object.

Returns: a reference to the public key.

## public interface KoreanSEEDKey extends SecretKey225

KoreanSEEDKey contains an 16-byte key for Korean Seed Algorithm operations.

 byte getKey201(byte[] keyData, short kOff)
 void setKey202(byte[] keyData, short kOff)

Returns the Key data in plain text. The length of output key data is 16 bytes for Korean Seed Algorithm.
The data format is big-endian and right-aligned (the least significant bit is the least significant bit of last
byte).

public void setKey(byte[] keyData, short kOff)

Sets the Key data. The plain text length of input key data is The data format is big-endian and right-aligned
(the least significant bit is the least significant bit of last byte). Input key data is copied into the internal

short

NullPointerException23 - if the keyData parameter is null

+--javacard.security.MessageDigest

Direct Known Subclasses: InitializedMessageDigest181

## public abstract class MessageDigest

The MessageDigest class is the base class for hashing algorithms. Implementations of MessageDigest
algorithms must extend this class and implement all the abstract methods.

A tear or card reset event resets a MessageDigest object to the initial state (state upon construction).

Even if a transaction is in progress, update of intermediate result state in the implementation instance shall not

static byte ALG_MD5204
static byte ALG_RIPEMD160204
static byte ALG_SHA204
static byte ALG_SHA_256204
static byte ALG_SHA_384204
static byte ALG_SHA_512204
static byte LENGTH_MD5204
static byte LENGTH_RIPEMD160205
static byte LENGTH_SHA205
static byte LENGTH_SHA_256205
static byte LENGTH_SHA_384205
static byte LENGTH_SHA_512205

protected MessageDigest205()

abstract short do Final205(byte[] in Buff, short in Offset, short in Length,

abstract byte getAlgorithm206()

InitializedMessageDige
st181

getInitializedMessageDigestInstance206(byte algorithm, boolean
externalAccess)

static MessageDigest203 getInstance206(byte algorithm, boolean externalAccess)

abstract byte getLength207()
abstract void reset207()

abstract void update207(byte[] in Buff, short in Offset, short in Length)

ALG_MD5

public static final byte ALG_MD5

Message Digest algorithm MD5. The block size used by this algorithm is 64 bytes.

ALG_RIPEMD160

public static final byte ALG_RIPEMD160

Message Digest algorithm RIPE MD-160. The block size used by this algorithm is 64 bytes.

ALG_SHA

public static final byte ALG_SHA

Message Digest algorithm SHA. The block size used by this algorithm is 64 bytes.

ALG_SHA_256

public static final byte ALG_SHA_256

Message Digest algorithm SHA-256. The block size used by this algorithm is 64 bytes.

ALG_SHA_384

public static final byte ALG_SHA_384

Message Digest algorithm SHA-384. The block size used by this algorithm is 128 bytes.

ALG_SHA_512

public static final byte ALG_SHA_512

Message Digest algorithm SHA-512. The block size used by this algorithm is 128 bytes.

LENGTH_MD5

public static final byte LENGTH_MD5

Length of digest in bytes for SHA

LENGTH_RIPEMD160

LENGTH_RIPEMD160

public static final byte LENGTH_RIPEMD160

Length of digest in bytes for RIPE MD-160

LENGTH_SHA

public static final byte LENGTH_SHA

Length of digest in bytes for SHA-256

LENGTH_SHA_256

public static final byte LENGTH_SHA_256

Length of digest in bytes for MD5

LENGTH_SHA_384

public static final byte LENGTH_SHA_384

Length of digest in bytes for SHA-384

LENGTH_SHA_512

public static final byte LENGTH_SHA_512

Length of digest in bytes for SHA-512

MessageDigest()

protected MessageDigest()

Protected Constructor

public abstract short do Final(byte[] in Buff, short in Offset, short in Length, byte[]

Generates a hash of all/last input data. Completes and returns the hash computation after performing final
operations such as padding. The MessageDigest object is reset to the initial state after this call is made.

in Buff - the input buffer of data to be hashed

in Offset - the offset into the input buffer at which to begin hash generation

in Length - the byte length to hash

out Offset - the offset into the output buffer where the resulting hash value begins

Returns: number of bytes of hash output in out Buff

• CryptoException.ILLEGAL_USE if the accumulated message length is greater than the

maximum length supported by the algorithm.

Gets the Message digest algorithm.

getInitializedMessageDigestInstance(byte algorithm, boolean externalAccess)

public static final InitializedMessageDigest181 getInitializedMessageDigestInstance(byte

algorithm, boolean externalAccess)

Creates a InitializedMessageDigest object instance of the selected algorithm.

algorithm - the desired message digest algorithm. Valid codes listed in ALG_* constants above, for
example, ALG_SHA204.
and that the InitializedMessageDigest instance will also be accessed (via a Shareable.
interface) when the owner of the InitializedMessageDigest instance is not the currently
selected applet. If true the implementation must not allocate CLEAR_ON_DESELECT transient
space for internal data.

Returns: the InitializedMessageDigest object instance of the requested algorithm

public static final MessageDigest203 getInstance(byte algorithm, boolean externalAccess)

Creates a MessageDigest object instance of the selected algorithm.

algorithm - the desired message digest algorithm. Valid codes listed in ALG_* constants above, for
example, ALG_SHA204.
and that the MessageDigest instance will also be accessed (via a Shareable. interface) when the

owner of the MessageDigest instance is not the currently selected applet. If true the
implementation must not allocate CLEAR_ON_DESELECT transient space for internal data.

Returns: the MessageDigest object instance of the requested algorithm

public abstract byte getLength()

Returns the byte length of the hash.

Returns: hash length

public abstract void reset()

Resets the MessageDigest object to the initial state for further use.

public abstract void update(byte[] in Buff, short in Offset, short in Length)

Accumulates a hash of the input data. This method requires temporary storage of intermediate results. In
addition, if the input data length is not block aligned (multiple of block size) then additional internal storage
may be allocated at this time to store a partial input data block. This may result in additional resource
consumption and/or slow performance. This method should only be used if all the input data required for
the hash is not available in one byte array. If all of the input data required for the hash is located in a single
byte array, use of the do Final() method is recommended. The do Final() method must be called to
complete processing of input data accumulated by one or more calls to the update() method.

in Buff - the input buffer of data to be hashed

in Offset - the offset into the input buffer at which to begin hash generation

in Length - the byte length to hash

• CryptoException.ILLEGAL_USE if the accumulated message length is greater than the

maximum length supported by the algorithm.

See Also: do Final205

All Superinterfaces: Key184

All Known Subinterfaces: DSAPrivateKey164, ECPrivateKey175, RSAPrivateCrtKey213,

RSAPrivateKey219

## public interface PrivateKey extends Key184

The PrivateKey interface is the base interface for private keys used in asymmetric algorithms.

All Superinterfaces: Key184

All Known Subinterfaces: DSAPublicKey166, ECPublicKey177, RSAPublicKey222

## public interface PublicKey extends Key184

The PublicKey interface is the base interface for public keys used in asymmetric algorithms.

+--javacard.security.RandomData

## public abstract class RandomData

The RandomData abstract class is the base class for random number generation. Implementations of
RandomData algorithms must extend this class and implement all the abstract methods.

static byte ALG_PSEUDO_RANDOM210
static byte ALG_SECURE_RANDOM211

protected RandomData211()

abstract void generateData211(byte[] buffer, short offset, short length)

static RandomData210 getInstance211(byte algorithm)

abstract void setSeed211(byte[] buffer, short offset, short length)

ALG_PSEUDO_RANDOM

public static final byte ALG_PSEUDO_RANDOM

Utility pseudo-random number generation algorithms. The random number sequence generated by this
algorithm need not be the same even if seeded with the same seed data.

Even if a transaction is in progress, the update of the internal state shall not participate in the transaction.

ALG_SECURE_RANDOM

ALG_SECURE_RANDOM

public static final byte ALG_SECURE_RANDOM

Cryptographically secure random number generation algorithms.

RandomData()

protected RandomData()

Protected constructor for subclassing.

generateData(byte[] buffer, short offset, short length)

public abstract void generateData(byte[] buffer, short offset, short length)

Generates random data.

offset - the offset into the output buffer

length - the length of random data to generate

• CryptoException.ILLEGAL_VALUE if the length parameter is zero.

getInstance(byte algorithm)

public static final RandomData210 getInstance(byte algorithm)

Creates a RandomData instance of the selected algorithm. The pseudo random RandomData instance’s
seed is initialized to a internal default value.

algorithm - the desired random number algorithm. Valid codes listed in ALG_* constants above.
See ALG_PSEUDO_RANDOM210.

Returns: the RandomData object instance of the requested algorithm

• CryptoException.NO_SUCH_ALGORITHM if the requested algorithm is not supported.

setSeed(byte[] buffer, short offset, short length)

public abstract void setSeed(byte[] buffer, short offset, short length)

Seeds the random data generator.

setSeed(byte[] buffer, short offset, short length)

offset - the offset into the input buffer

length - the length of the seed data

All Superinterfaces: Key184, PrivateKey208

## public interface RSAPrivateCrtKey extends PrivateKey208

The RSAPrivateCrtKey interface is used to sign data using the RSA algorithm in its Chinese Remainder
Theorem form. It may also be used by the javacardx.crypto.Cipher class to encrypt/decrypt messages.
Let S = md mod n, where m is the data to be signed, d is the private key exponent, and n is private key modulus
composed of two prime numbers p and q. The following names are used in the initializer methods in this
interface:

• P, the prime factor p

• Q, the prime factor q

• PQ = q-1 mod p

• DP1 = d mod (p - 1)

• DQ1 = d mod (q - 1)

When all five components (P,Q,PQ,DP1,DQ1) of the key are set, the key is initialized and ready for use.

See Also: RSAPrivateKey219, RSAPublicKey222, KeyBuilder189, Signature226,
javacardx.crypto.Cipher266, javacardx.crypto.KeyEncryption275

 short getDP1214(byte[] buffer, short offset)
 short getDQ1214(byte[] buffer, short offset)
 short getP214(byte[] buffer, short offset)
 short getPQ215(byte[] buffer, short offset)
 short getQ215(byte[] buffer, short offset)
 void setDP1215(byte[] buffer, short offset, short length)
 void setDQ1216(byte[] buffer, short offset, short length)
 void setP216(byte[] buffer, short offset, short length)
 void setPQ217(byte[] buffer, short offset, short length)
 void setQ217(byte[] buffer, short offset, short length)

getDP1(byte[] buffer, short offset)

public short getDP1(byte[] buffer, short offset)

Returns the value of the DP1 parameter in plain text. The data format is big-endian and right-aligned (the

Returns: the byte length of the DP1 parameter value returned

• CryptoException.UNINITIALIZED_KEY if the value of DP1 parameter has not been

getDQ1(byte[] buffer, short offset)

public short getDQ1(byte[] buffer, short offset)

Returns the value of the DQ1 parameter in plain text. The data format is big-endian and right-aligned (the

Returns: the byte length of the DQ1 parameter value returned

• CryptoException.UNINITIALIZED_KEY if the value of DQ1 parameter has not been

getP(byte[] buffer, short offset)

public short getP(byte[] buffer, short offset)

Returns the value of the P parameter in plain text. The data format is big-endian and right-aligned (the least

getPQ(byte[] buffer, short offset)

Returns: the byte length of the P parameter value returned

• CryptoException.UNINITIALIZED_KEY if the value of P parameter has not been

getPQ(byte[] buffer, short offset)

public short getPQ(byte[] buffer, short offset)

Returns the value of the PQ parameter in plain text. The data format is big-endian and right-aligned (the

Returns: the byte length of the PQ parameter value returned

• CryptoException.UNINITIALIZED_KEY if the value of PQ parameter has not been

getQ(byte[] buffer, short offset)

public short getQ(byte[] buffer, short offset)

Returns the value of the Q parameter in plain text. The data format is big-endian and right-aligned (the least

Returns: the byte length of the Q parameter value returned

• CryptoException.UNINITIALIZED_KEY if the value of Q parameter has not been

setDP1(byte[] buffer, short offset, short length)

public void setDP1(byte[] buffer, short offset, short length)

setDQ1(byte[] buffer, short offset, short length)

Sets the value of the DP1 parameter. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input DP1 parameter data is copied into the internal

Cipher object specified via setKeyCipher() is not null, the DP1 parameter value is decrypted

setDQ1(byte[] buffer, short offset, short length)

public void setDQ1(byte[] buffer, short offset, short length)

Sets the value of the DQ1 parameter. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input DQ1 parameter data is copied into the internal

Cipher object specified via setKeyCipher() is not null, the DQ1 parameter value is decrypted

setP(byte[] buffer, short offset, short length)

public void setP(byte[] buffer, short offset, short length)

Sets the value of the P parameter. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input P parameter data is copied into the internal

setPQ(byte[] buffer, short offset, short length)

Cipher object specified via setKeyCipher() is not null, the P parameter value is decrypted

setPQ(byte[] buffer, short offset, short length)

public void setPQ(byte[] buffer, short offset, short length)

Sets the value of the PQ parameter. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input PQ parameter data is copied into the internal

Cipher object specified via setKeyCipher() is not null, the PQ parameter value is decrypted

public void setQ(byte[] buffer, short offset, short length)

Sets the value of the Q parameter. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input Q parameter data is copied into the internal

Cipher object specified via setKeyCipher() is not null, the Q parameter value is decrypted

All Superinterfaces: Key184, PrivateKey208

## public interface RSAPrivateKey extends PrivateKey208

The RSAPrivateKey class is used to sign data using the RSA algorithm in its modulus/exponent form. It
may also be used by the javacardx.crypto.Cipher class to encrypt/decrypt messages.

When both the modulus and exponent of the key are set, the key is initialized and ready for use.

See Also: RSAPublicKey222, RSAPrivateCrtKey213, KeyBuilder189, Signature226,

javacardx.crypto.Cipher266, javacardx.crypto.KeyEncryption275

 short getExponent219(byte[] buffer, short offset)
 short getModulus220(byte[] buffer, short offset)
 void setExponent220(byte[] buffer, short offset, short length)
 void setModulus221(byte[] buffer, short offset, short length)

getExponent(byte[] buffer, short offset)

public short getExponent(byte[] buffer, short offset)

Returns the private exponent value of the key in plain text. The data format is big-endian and right-aligned

offset - the offset into the output buffer at which the exponent value begins

Returns: the byte length of the private exponent value returned

• CryptoException.UNINITIALIZED_KEY if the private exponent value of the key has not

been  successfully initialized since the time the initialized state of the key was set to false.

public short getModulus(byte[] buffer, short offset)

Returns the modulus value of the key in plain text. The data format is big-endian and right-aligned (the least

offset - the offset into the output buffer at which the modulus value starts

Returns: the byte length of the modulus value returned

• CryptoException.UNINITIALIZED_KEY if the modulus value of the key has not been

setExponent(byte[] buffer, short offset, short length)

public void setExponent(byte[] buffer, short offset, short length)

Sets the private exponent value of the key. The plain text data format is big-endian and right-aligned (the
least significant bit is the least significant bit of last byte). Input exponent data is copied into the internal

Cipher object specified via setKeyCipher() is not null, the exponent value is decrypted using

offset - the offset into the input buffer at which the exponent value begins

length - the length of the exponent

• CryptoException.ILLEGAL_VALUE if the input exponent data length is inconsistent with the

public void setModulus(byte[] buffer, short offset, short length)

Sets the modulus value of the key. The plain text data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input modulus data is copied into the internal

Cipher object specified via setKeyCipher() is not null, the modulus value is decrypted using

offset - the offset into the input buffer at which the modulus value begins

length - the length of the modulus

• CryptoException.ILLEGAL_VALUE if the input modulus data length is inconsistent with the

All Superinterfaces: Key184, PublicKey209

## public interface RSAPublicKey extends PublicKey209

The RSAPublicKey is used to verify signatures on signed data using the RSA algorithm. It may also used by
the javacardx.crypto.Cipher class to encrypt/decrypt messages.

When both the modulus and exponent of the key are set, the key is initialized and ready for use.

See Also: RSAPrivateKey219, RSAPrivateCrtKey213, KeyBuilder189, Signature226,

javacardx.crypto.Cipher266, javacardx.crypto.KeyEncryption275

 short getExponent222(byte[] buffer, short offset)
 short getModulus223(byte[] buffer, short offset)
 void setExponent223(byte[] buffer, short offset, short length)
 void setModulus224(byte[] buffer, short offset, short length)

getExponent(byte[] buffer, short offset)

public short getExponent(byte[] buffer, short offset)

Returns the public exponent value of the key in plain text. The data format is big-endian and right-aligned

offset - the offset into the output buffer at which the exponent value begins

Returns: the byte length of the public exponent returned

• CryptoException.UNINITIALIZED_KEY if the public exponent value of the key has not

been successfully initialized since the time the initialized state of the key was set to false.

public short getModulus(byte[] buffer, short offset)

Returns the modulus value of the key in plain text. The data format is big-endian and right-aligned (the least

offset - the offset into the input buffer at which the modulus value starts

Returns: the byte length of the modulus value returned

• CryptoException.UNINITIALIZED_KEY if the modulus value of the key has not been

setExponent(byte[] buffer, short offset, short length)

public void setExponent(byte[] buffer, short offset, short length)

Sets the public exponent value of the key. The plaintext data format is big-endian and right-aligned (the
least significant bit is the least significant bit of last byte). Input exponent data is copied into the internal

• All implementations must support exponent values up to 4 bytes in length. Implementations may also

support exponent values greater than 4 bytes in length.

Cipher object specified via setKeyCipher() is not null, the exponent value is decrypted using

offset - the offset into the input buffer at which the exponent value begins

length - the byte length of the exponent

• CryptoException.ILLEGAL_VALUE if the input exponent data length is inconsistent with the
implementation or if input data decryption is required and fails or if the implementation does not
support the specified exponent length.

public void setModulus(byte[] buffer, short offset, short length)

Sets the modulus value of the key. The plaintext data format is big-endian and right-aligned (the least
significant bit is the least significant bit of last byte). Input modulus data is copied into the internal

Cipher object specified via setKeyCipher() is not null, the modulus value is decrypted using

offset - the offset into the input buffer at which the modulus value begins

length - the byte length of the modulus

• CryptoException.ILLEGAL_VALUE if the input modulus data length is inconsistent with the

All Superinterfaces: Key184

All Known Subinterfaces: AESKey149, DESKey158, HMACKey179, KoreanSEEDKey201

## public interface SecretKey extends Key184

The SecretKey class is the base interface for keys used in symmetric algorithms (DES, for example).

+--javacard.security.Signature

## public abstract class Signature

The Signature class is the base class for Signature algorithms. Implementations of Signature algorithms
must extend this class and implement all the abstract methods.

The term “pad” is used in the public key signature algorithms below to refer to all the operations specified in the
referenced scheme to transform the message digest into the encryption block size.
A tear or card reset event resets an initialized Signature object to the state it was in when previously
initialized via a call to init(). For algorithms which support keys with transient key data sets, such as DES,
triple DES, AES, and Korean SEED the Signature object key becomes uninitialized on clear events
associated with the Key object used to initialize the Signature object.

Even if a transaction is in progress, update of intermediate result state in the implementation instance shall not

• On a tear or card reset event, the AES, DES, triple DES and Korean SEED algorithms in CBC mode reset

the initial vector(IV) to 0. The initial vector(IV) can be re-initialized using the init(Key, byte,
byte[], short, short) method.

static byte ALG_AES_MAC_128_NOPAD227
static byte ALG_DES_MAC4_ISO9797_1_M2_ALG3228
static byte ALG_DES_MAC4_ISO9797_M1228
static byte ALG_DES_MAC4_ISO9797_M2228
static byte ALG_DES_MAC4_NOPAD228
static byte ALG_DES_MAC4_PKCS5228
static byte ALG_DES_MAC8_ISO9797_1_M2_ALG3228
static byte ALG_DES_MAC8_ISO9797_M1229
static byte ALG_DES_MAC8_ISO9797_M2229
static byte ALG_DES_MAC8_NOPAD229
static byte ALG_DES_MAC8_PKCS5229
static byte ALG_DSA_SHA229
static byte ALG_ECDSA_SHA229
static byte ALG_HMAC_MD5230
static byte ALG_HMAC_RIPEMD160230

static byte ALG_HMAC_SHA_256230
static byte ALG_HMAC_SHA_384230
static byte ALG_HMAC_SHA_512230
static byte ALG_HMAC_SHA1230
static byte ALG_KOREAN_SEED_MAC_NOPAD230
static byte ALG_RSA_MD5_PKCS1231
static byte ALG_RSA_MD5_PKCS1_PSS231
static byte ALG_RSA_MD5_RFC2409231
static byte ALG_RSA_RIPEMD160_ISO9796231
static byte ALG_RSA_RIPEMD160_ISO9796_MR231
static byte ALG_RSA_RIPEMD160_PKCS1231
static byte ALG_RSA_RIPEMD160_PKCS1_PSS232
static byte ALG_RSA_SHA_ISO9796232
static byte ALG_RSA_SHA_ISO9796_MR232
static byte ALG_RSA_SHA_PKCS1232
static byte ALG_RSA_SHA_PKCS1_PSS233
static byte ALG_RSA_SHA_RFC2409233
static byte MODE_SIGN233
static byte MODE_VERIFY233

protected Signature233()

abstract byte getAlgorithm233()

static Signature226 getInstance234(byte algorithm, boolean externalAccess)

abstract short getLength234()
abstract void init234(Key184 the Key, byte the Mode)
abstract void init235(Key184 the Key, byte the Mode, byte[] bArray, short bOff,

short bLen)

abstract short sign235(byte[] in Buff, short in Offset, short in Length, byte[]

sigBuff, short sigOffset)

abstract void update236(byte[] in Buff, short in Offset, short in Length)
abstract boolean verify237(byte[] in Buff, short in Offset, short in Length,

byte[] sigBuff, short sigOffset, short sigLength)

ALG_AES_MAC_128_NOPAD

public static final byte ALG_AES_MAC_128_NOPAD

ALG_DES_MAC4_ISO9797_1_M2_ALG3

Signature algorithm ALG_AES_MAC_128_NOPAD generates a 16-byte MAC using AES with blocksize
128 in CBC mode and does not pad input data. If the input data is not (16-byte) block aligned it throws

ALG_DES_MAC4_ISO9797_1_M2_ALG3

public static final byte ALG_DES_MAC4_ISO9797_1_M2_ALG3

Signature algorithm ALG_DES_MAC4_ISO9797_1_M2_ALG3 generates a 4-byte MAC using a 2-key
DES3 key according to ISO9797-1 MAC algorithm 3 with method 2 (also EMV’96, EMV’2000), where
input data is padded using method 2 and the data is processed as described in MAC Algorithm 3 of the ISO
9797-1 specification. The left key block of the triple DES key is used as a single DES key(K) and the right
key block of the triple DES key is used as a single DES Key (K’) during MAC processing. The final result
is truncated to 4 bytes as described in ISO9797-1.

ALG_DES_MAC4_ISO9797_M1

public static final byte ALG_DES_MAC4_ISO9797_M1

Signature algorithm ALG_DES_MAC4_ISO9797_M1 generates a 4-byte MAC (most significant 4 bytes
of encrypted block) using DES in CBC mode or triple DES in outer CBC mode. Input data is padded
according to the ISO 9797 method 1 scheme.

ALG_DES_MAC4_ISO9797_M2

public static final byte ALG_DES_MAC4_ISO9797_M2

Signature algorithm ALG_DES_MAC4_ISO9797_M2 generates a 4-byte MAC (most significant 4 bytes
of encrypted block) using DES in CBC mode or triple DES in outer CBC mode. Input data is padded
according to the ISO 9797 method 2 (ISO 7816-4, EMV’96) scheme.

ALG_DES_MAC4_NOPAD

public static final byte ALG_DES_MAC4_NOPAD

Signature algorithm ALG_DES_MAC4_NOPAD generates a 4-byte MAC (most significant 4 bytes of
encrypted block) using DES in CBC mode or triple DES in outer CBC mode. This algorithm does not pad
input data.  If the input data is not (8 byte) block aligned it throws CryptoException with the reason
code ILLEGAL_USE.

ALG_DES_MAC4_PKCS5

public static final byte ALG_DES_MAC4_PKCS5

Signature algorithm ALG_DES_MAC4_PKCS5 generates a 4-byte MAC (most significant 4 bytes of
encrypted block) using DES in CBC mode or triple DES in outer CBC mode. Input data is padded
according to the PKCS#5 scheme.

ALG_DES_MAC8_ISO9797_1_M2_ALG3

public static final byte ALG_DES_MAC8_ISO9797_1_M2_ALG3

Signature algorithm ALG_DES_MAC8_ISO9797_1_M2_ALG3 generates an 8-byte MAC using a 2-key
DES3 key according to ISO9797-1 MAC algorithm 3 with method 2 (also EMV’96, EMV’2000), where
input data is padded using method 2 and the data is processed as described in MAC Algorithm 3 of the ISO
9797-1 specification. The left key block of the triple DES key is used as a single DES key(K) and the right

ALG_DES_MAC8_ISO9797_M1

key block of the triple DES key is used as a single DES Key (K’) during MAC processing. The final result
is truncated to 8 bytes as described in ISO9797-1.

ALG_DES_MAC8_ISO9797_M1

public static final byte ALG_DES_MAC8_ISO9797_M1

Signature algorithm ALG_DES_MAC8_ISO9797_M1 generates an 8-byte MAC using DES in CBC mode
or triple DES in outer CBC mode. Input data is padded according to the ISO 9797 method 1 scheme.

ALG_DES_MAC8_ISO9797_M2

public static final byte ALG_DES_MAC8_ISO9797_M2

Signature algorithm ALG_DES_MAC8_ISO9797_M2 generates an 8-byte MAC using DES in CBC mode
or triple DES in outer CBC mode. Input data is padded according to the ISO 9797 method 2 (ISO 7816-4,
EMV’96) scheme.

ALG_DES_MAC8_NOPAD

public static final byte ALG_DES_MAC8_NOPAD

Signature algorithm ALG_DES_MAC_8_NOPAD generates an 8-byte MAC using DES in CBC mode or
triple DES in outer CBC mode. This algorithm does not pad input data. If the input data is not (8 byte)
block aligned it throws CryptoException with the reason code ILLEGAL_USE.

ALG_DES_MAC8_PKCS5

public static final byte ALG_DES_MAC8_PKCS5

Signature algorithm ALG_DES_MAC8_PKCS5 generates an 8-byte MAC using DES in CBC mode or
triple DES in outer CBC mode. Input data is padded according to the PKCS#5 scheme.

ALG_DSA_SHA

public static final byte ALG_DSA_SHA

Signature algorithm ALG_DSA_SHA generates a 20-byte SHA digest and signs/verifies the digests using
DSA. The signature is encoded as an ASN.1 sequence of two INTEGER values, r and s, in that order:
SEQUENCE ::= { r INTEGER, s INTEGER }

ALG_ECDSA_SHA

public static final byte ALG_ECDSA_SHA

ALG_HMAC_MD5

Signature algorithm ALG_ECDSA_SHA generates a 20-byte SHA digest and signs/verifies the digest using
ECDSA. The signature is encoded as an ASN.1 sequence of two INTEGER values, r and s, in that order:
SEQUENCE ::= { r INTEGER, s INTEGER }

ALG_HMAC_MD5

public static final byte ALG_HMAC_MD5

HMAC message authentication algorithm ALG_HMAC_MD5 This algorithm generates an HMAC following
the steps found in RFC:

2104 using MD5 as the hashing algorithm.

ALG_HMAC_RIPEMD160

public static final byte ALG_HMAC_RIPEMD160

HMAC message authentication algorithm ALG_HMAC_RIPEMD160 This algorithm generates an HMAC

2104 using RIPEMD160 as the hashing algorithm.

ALG_HMAC_SHA1

public static final byte ALG_HMAC_SHA1

HMAC message authentication algorithm ALG_HMAC_SHA1 This algorithm generates an HMAC

2104 using SHA1 as the hashing algorithm.

ALG_HMAC_SHA_256

public static final byte ALG_HMAC_SHA_256

HMAC message authentication algorithm ALG_HMAC_SHA_256 This algorithm generates an HMAC

2104 using SHA-256 as the hashing algorithm.

ALG_HMAC_SHA_384

public static final byte ALG_HMAC_SHA_384

HMAC message authentication algorithm ALG_HMAC_SHA_384 This algorithm generates an HMAC

2104 using SHA-384 as the hashing algorithm.

ALG_HMAC_SHA_512

public static final byte ALG_HMAC_SHA_512

HMAC message authentication algorithm ALG_HMAC_SHA_512 This algorithm generates an HMAC

2104 using SHA-512 as the hashing algorithm.

ALG_KOREAN_SEED_MAC_NOPAD

public static final byte ALG_KOREAN_SEED_MAC_NOPAD

Signature algorithm ALG_KOREAN_SEED_MAC_NOPAD generates an 16-byte MAC using Korean SEED
in CBC mode. This algorithm does not pad input data. If the input data is not (16 byte) block aligned it
throws CryptoException with the reason code ILLEGAL_USE.

ALG_RSA_MD5_PKCS1

ALG_RSA_MD5_PKCS1

public static final byte ALG_RSA_MD5_PKCS1

Signature algorithm ALG_RSA_MD5_PKCS1 generates a 16-byte MD5 digest, pads the digest according to
the PKCS#1 (v1.5) scheme, and encrypts it using RSA.

• The encryption block(EB) during signing is built as follows:

< EB = 00 || 01 || PS || 00 || T
:: where T is the DER encoding of :
digestInfo ::= SEQUENCE {
digestAlgorithm AlgorithmIdentifier of MD5,
digest OCTET STRING
:: PS is an octet string of length k-3-||T|| with value FF. The length of PS must be at least 8 octets.
DER encoded MD5 AlgorithmIdentifier = 30 20 30 0C 06 08 2A 86 48 86 F7 0D 02 05 05 00 04 10.

ALG_RSA_MD5_PKCS1_PSS

public static final byte ALG_RSA_MD5_PKCS1_PSS

Signature algorithm ALG_RSA_MD5_PKCS1_PSS generates a 16-byte MD5 digest, pads it according to
the PKCS#1-PSS scheme (IEEE 1363-2000), and encrypts it using RSA.

ALG_RSA_MD5_RFC2409

public static final byte ALG_RSA_MD5_RFC2409

Signature algorithm ALG_RSA_MD5_RFC2409 generates a 16-byte MD5 digest, pads the digest
according to the RFC2409 scheme, and encrypts it using RSA.

ALG_RSA_RIPEMD160_ISO9796

public static final byte ALG_RSA_RIPEMD160_ISO9796

Signature algorithm ALG_RSA_RIPEMD160_ISO9796 generates a 20-byte RIPE MD-160 digest, pads
the digest according to the ISO 9796 scheme, and encrypts it using RSA.

ALG_RSA_RIPEMD160_ISO9796_MR

public static final byte ALG_RSA_RIPEMD160_ISO9796_MR

Signature algorithmALG_RSA_RIPEMD160_ISO9796_MR generates 20-byte RIPE MD-160 digest,
pads it according to the ISO9796-2 specification and encrypts using RSA.

This algorithm uses the first part of the input message as padding bytes during signing. During verification,
these message bytes (recoverable message) can be recovered to reconstruct the message.

To use this algorithm the Signature object instance returned by the getInstance method must be
cast to the SignatureMessageRecovery interface to invoke the applicable methods.

ALG_RSA_RIPEMD160_PKCS1

public static final byte ALG_RSA_RIPEMD160_PKCS1

ALG_RSA_RIPEMD160_PKCS1_PSS

Signature algorithm ALG_RSA_RIPEMD160_PKCS1 generates a 20-byte RIPE MD-160 digest, pads the
digest according to the PKCS#1 (v1.5) scheme, and encrypts it using RSA.

• The encryption block(EB) during signing is built as follows:

< EB = 00 || 01 || PS || 00 || T
:: where T is the DER encoding of :
digestInfo ::= SEQUENCE {
digestAlgorithm AlgorithmIdentifier of RIPEMD160,
digest OCTET STRING
:: PS is an octet string of length k-3-||T|| with value FF. The length of PS must be at least 8 octets.

ALG_RSA_RIPEMD160_PKCS1_PSS

public static final byte ALG_RSA_RIPEMD160_PKCS1_PSS

Signature algorithm ALG_RSA_RIPEMD160_PKCS1_PSS generates a 20-byte RIPE MD-160 digest,
pads it according to the PKCS#1-PSS scheme (IEEE 1363-2000), and encrypts it using RSA.

ALG_RSA_SHA_ISO9796

public static final byte ALG_RSA_SHA_ISO9796

Signature algorithm ALG_RSA_SHA_ISO9796 generates a 20-byte SHA digest, pads the digest
according to the ISO 9796-2 scheme as specified in EMV ’96 and EMV 2000, and encrypts it using RSA.

• The verify method does not support the message recovery semantics of this algorithm.

ALG_RSA_SHA_ISO9796_MR

public static final byte ALG_RSA_SHA_ISO9796_MR

Signature algorithmALG_RSA_SHA_ISO9796_MR generates 20-byte SHA-1 digest, pads it according to
the ISO9796-2 specification and encrypts using RSA. This algorithm is conformant with EMV2000.

This algorithm uses the first part of the input message as padding bytes during signing. During verification,
these message bytes (recoverable message) can be recovered to reconstruct the message.

To use this algorithm the Signature object instance returned by the getInstance method must be
cast to the SignatureMessageRecovery interface to invoke the applicable methods.

ALG_RSA_SHA_PKCS1

public static final byte ALG_RSA_SHA_PKCS1

Signature algorithm ALG_RSA_SHA_PKCS1 generates a 20-byte SHA digest, pads the digest according to
the PKCS#1 (v1.5) scheme, and encrypts it using RSA.

• The encryption block(EB) during signing is built as follows:

EB = 00 || 01 || PS || 00 || T
:: where T is the DER encoding of :

ALG_RSA_SHA_PKCS1_PSS

digestInfo ::= SEQUENCE {
digestAlgorithm AlgorithmIdentifier of SHA-1,
digest OCTET STRING
:: PS is an octet string of length k-3-||T|| with value FF. The length of PS must be at least 8 octets.
DER encoded SHA-1 AlgorithmIdentifier = 30 21 30 09 06 05 2B 0E 03 02 1A 05 00 04 14.

ALG_RSA_SHA_PKCS1_PSS

public static final byte ALG_RSA_SHA_PKCS1_PSS

Signature algorithm ALG_RSA_SHA_PKCS1_PSS generates a 20-byte SHA-1 digest, pads it according to
the PKCS#1-PSS scheme (IEEE 1363-2000), and encrypts it using RSA.

ALG_RSA_SHA_RFC2409

public static final byte ALG_RSA_SHA_RFC2409

Signature algorithm ALG_RSA_SHA_RFC2409 generates a 20-byte SHA digest, pads the digest
according to the RFC2409 scheme, and encrypts it using RSA.

MODE_SIGN

public static final byte MODE_SIGN

Used in init() methods to indicate signature sign mode.

MODE_VERIFY

public static final byte MODE_VERIFY

Used in init() methods to indicate signature verify mode.

Signature()

protected Signature()

Protected Constructor

Gets the Signature algorithm.

public static final Signature226 getInstance(byte algorithm, boolean externalAccess)

Creates a Signature object instance of the selected algorithm.

algorithm - the desired Signature algorithm. Valid codes listed in ALG_* constants above e.g.
ALG_DES_MAC4_NOPAD228.
and that the Signature instance will also be accessed (via a Shareable interface) when the owner
of the Signature instance is not the currently selected applet. If true the implementation must not
allocate CLEAR_ON_DESELECT transient space for internal data.

Returns: the Signature object instance of the requested algorithm

public abstract short getLength()

Returns the byte length of the signature data.

Returns: the byte length of the signature data

public abstract void init(Key184 the Key, byte the Mode)

Initializes the Signature object with the appropriate Key. This method should be used for algorithms
which do not need initialization parameters or use default parameter values.

init() must be used to update the Signature object with a new key. If the Key object is modified after
invoking the init() method, the behavior of the update(), sign(), and verify() methods is
unspecified.

• AES, DES, triple DES, and Korean SEED algorithms in CBC mode will use 0 for initial vector(IV) if

this method is used.

the Key - the key object to use for signing or verifying

init(Key184 the Key, byte the Mode, byte[] bArray, short bOff, short bLen)

the Mode - one of MODE_SIGN or MODE_VERIFY

• CryptoException.ILLEGAL_VALUE if the Mode option is an undefined value or if the Key

is inconsistent with the Mode or with the Signature implementation.

init(Key184 the Key, byte the Mode, byte[] bArray, short bOff, short bLen)

public abstract void init(Key184 the Key, byte the Mode, byte[] bArray, short bOff, short

bLen)

Initializes the Signature object with the appropriate Key and algorithm specific parameters.

init() must be used to update the Signature object with a new key. If the Key object is modified after
invoking the init() method, the behavior of the update(), sign(), and verify() methods is
unspecified.

• DES and triple DES algorithms in CBC mode expect an 8-byte parameter value for the initial

vector(IV) in bArray.

• AES algorithms in CBC mode expect a 16-byte parameter value for the initial vector(IV) in bArray.

• Korean SEED algorithms in CBC mode expect a 16-byte parameter value for the initial vector(IV) in

bArray.

• ECDSA, RSA, and DSA algorithms throw CryptoException.ILLEGAL_VALUE.

the Key - the key object to use for signing

the Mode - one of MODE_SIGN or MODE_VERIFY

bArray - byte array containing algorithm specific initialization information

bOff - offset within bArray where the algorithm specific data begins

bLen - byte length of algorithm specific parameter data

• CryptoException.ILLEGAL_VALUE if the Mode option is an undefined value or if a byte

array parameter option is not supported by the algorithm or if the bLen is an incorrect byte length for
the algorithm specific data or if the Key is inconsistent with the Mode or with the Signature

sign(byte[] in Buff, short in Offset, short in Length, byte[] sigBuff, short sigOffset)

public abstract short sign(byte[] in Buff, short in Offset, short in Length, byte[] sigBuff,

short sigOffset)

Generates the signature of all/last input data.

A call to this method also resets this Signature object to the state it was in when previously initialized
via a call to init(). That is, the object is reset and available to sign another message. In addition, note
that the initial vector(IV) used in AES, DES and Korean SEED algorithms in CBC mode will be reset to 0.

• AES, DES, triple DES, and Korean SEED algorithms in CBC mode reset the initial vector(IV) to 0. The
initial vector(IV) can be re-initialized using the init(Key, byte, byte[], short, short)

in Buff - the input buffer of data to be signed

sigBuff - the output buffer to store signature data

sigOffset - the offset into sigBuff at which to begin signature data

Returns: number of bytes of signature output in sigBuff

for signature verify mode.

• if this Signature algorithm does not pad the message and the message is not block aligned.

• if this Signature algorithm does not pad the message and no input data has been provided in

in Buff or via the update() method.

• if this Signature algorithm includes message recovery functionality.

public abstract void update(byte[] in Buff, short in Offset, short in Length)

Accumulates a signature of the input data. This method requires temporary storage of intermediate results.
In addition, if the input data length is not block aligned (multiple of block size) then additional internal
storage may be allocated at this time to store a partial input data block. This may result in additional
resource consumption and/or slow performance. This method should only be used if all the input data
required for signing/verifying is not available in one byte array. If all of the input data required for signing/
verifying is located in a single byte array, use of the sign() or verify() method is recommended. The
sign() or verify() method must be called to complete processing of input data accumulated by one or
more calls to the update() method.

verify(byte[] in Buff, short in Offset, short in Length, byte[] sigBuff, short sigOffset, short sigLength)

in Buff - the input buffer of data to be signed/verified

in Offset - the offset into the input buffer where input data begins

in Length - the byte length to sign/verify

See Also: sign(byte[], short, short, byte[], short)235, verify(byte[],

short, short, byte[], short, short)237

verify(byte[] in Buff, short in Offset, short in Length, byte[] sigBuff, short sigOffset, short sigLength)

public abstract boolean verify(byte[] in Buff, short in Offset, short in Length, byte[]

sigBuff, short sigOffset, short sigLength)

Verifies the signature of all/last input data against the passed in signature.

A call to this method also resets this Signature object to the state it was in when previously initialized
via a call to init(). That is, the object is reset and available to verify another message. In addition, note
that the initial vector(IV) used in AES, DES and Korean SEED algorithms in CBC mode will be reset to 0.

• AES, DES, triple DES, and Korean SEED algorithms in CBC mode reset the initial vector(IV) to 0. The
initial vector(IV) can be re-initialized using the init(Key, byte, byte[], short, short)

in Buff - the input buffer of data to be verified

sigBuff - the input buffer containing signature data

sigOffset - the offset into sigBuff where signature data begins

sigLength - the byte length of the signature data

Returns: true if the signature verifies, false otherwise Note, if sigLength is inconsistent with this

Signature algorithm, false is returned.

for signature sign mode.

• if this Signature algorithm does not pad the message and the message is not block aligned.

• if this Signature algorithm does not pad the message and no input data has been provided in

in Buff or via the update() method.

verify(byte[] in Buff, short in Offset, short in Length, byte[] sigBuff, short sigOffset, short sigLength)

• if this Signature algorithm includes message recovery functionality.

## public interface SignatureMessageRecovery

A subclass of the abstract Signature class must implement this SignatureMessageRecovery
interface to provide message recovery functionality. An instance implementing this interface is returned by the
Signature.getInstance(byte, boolean)234 method when algorithm type with suffix *_MR is
specified. e.g.Signature.ALG_RSA_SHA_ISO9796_MR232.
This interface provides specialized versions of some of the methods defined in the Signature class to provide
message recovery functions. An alternate version of the sign() and verify() methods is supported here
along with a new beginVerify method to allow the message encoded in the signature to be recovered.
For signing a message with message recovery functionality, the user must cast the Signature object to this
interface, initialize the object for signing with a private key using the init() method, and issue 0 or more
update() method calls and then finally call the sign() method to obtain the signature.
For recovering the encoded message and verifying functionality, the user must cast the Signature object to
this interface, initialize the object for verifying with a public key using the init() method, first recover the
message using the beginVerify() method and then issue 0 or more update() method calls and then
finally call the verify() method to verify the signature.

A Signature object implementing this interface must throw CryptoException with
CryptoException.ILLEGAL_USE reason code when one of the following methods applicable only to a
Signature object which does not include message recovery functionality, is called:

• init(Key, byte, byte[], short, short)

• sign(byte[], short, short, byte[], short)

• verify(byte[], short, short, byte[], short, short)

 short beginVerify240(byte[] sigAndRecDataBuff, short buffOffset,

short sigLength)
 byte getAlgorithm240()
 short getLength240()
 void init241(Key184 the Key, byte the Mode)
 short sign241(byte[] in Buff, short in Offset, short in Length, byte[]

sigBuff, short sigOffset, short[] recMsgLen, short
recMsgLenOffset)

 void update242(byte[] in Buff, short in Offset, short in Length)
 boolean verify242(byte[] in Buff, short in Offset, short in Length)

beginVerify(byte[] sigAndRecDataBuff, short buffOffset, short sigLength)

beginVerify(byte[] sigAndRecDataBuff, short buffOffset, short sigLength)

public short beginVerify(byte[] sigAndRecDataBuff, short buffOffset, short sigLength)

This method begins the verification sequence by recovering the message encoded within the signature itself
and initializing the internal hash function. The recovered message data overwrites the signature data in the
sigAndRecDataBuff input byte array.

• This method must be called during the verification sequence prior to either the update() or the

verify() methods during verification.

• The trailing (sigLength - recovered message length) bytes of signature data in

sigAndRecDataBuff may also be overwritten by this method.

sigAndRecDataBuff - contains the signature data as input and also contains the recoverable part of
the message as output.

buffOffset - offset into the sigAndRecDataBuff array where data begins for signature and where
this method will start writing recovered message data.

sigLength - the length of signature data

Returns: byte length of recovered message data written to sigAndRecDataBuff

• CryptoException.ILLEGAL_USE for the following conditions:

• if this object is initialized for signature sign mode

• if sigLength is inconsistent with this Signature algorithm

• if the decrypted message representative does not meet the algorithm specifications

• if the bit length of the decrypted message representative is not a multiple of 8.

public byte getAlgorithm()

Gets the Signature algorithm.

Returns: the algorithm code implemented by this Signature instance.

public short getLength()

Returns the byte length of the signature data.

Returns: the byte length of the signature data

public void init(Key184 the Key, byte the Mode)

Initializes the Signature object with the appropriate Key. This method should be used for algorithms
which do not need initialization parameters or use default parameter values.

init() must be used to update the Signature object with a new key. If the Key object is modified after
invoking the init() method, the behavior of the update(), sign(), and verify() methods is
unspecified.

the Key - the key object to use for signing or verifying

the Mode - one of MODE_SIGN or MODE_VERIFY

• CryptoException.ILLEGAL_VALUE if the Mode option is an undefined value or if the Key

is inconsistent with the Mode or with the Signature implementation.

sign(byte[] in Buff, short in Offset, short in Length, byte[] sigBuff, short sigOffset, short[] recMsgLen,

short recMsgLenOffset)

public short sign(byte[] in Buff, short in Offset, short in Length, byte[] sigBuff, short

sigOffset, short[] recMsgLen, short recMsgLenOffset)

Generates the signature of all/last input data. In addition, this method returns the number of bytes beginning
with the first byte of the message that was encoded into the signature itself. The encoded message is called
the recoverable message and its length is called the recoverable message length. This recoverable message
need not be transmitted and can be recovered during verification.

A call to this method also resets this Signature object to the state it was in when previously initialized
via a call to init(). That is, the object is reset and available to sign another message.

in Buff - the input buffer of data to be signed

sigBuff - the output buffer to store signature data

sigOffset - the offset into sigBuff at which to begin signature data

recMsgLen - the output buffer containing the number of bytes of the recoverable message beginning
with the first byte of the message that was encoded into the signature itself

recMsgLenOffset - offset into the recMsgLen output buffer where the byte length of the
recoverable message is stored. Note that a single short value is stored at recMsgLenOffset offset.

Returns: number of bytes of signature output in sigBuff

for signature verify mode.

public void update(byte[] in Buff, short in Offset, short in Length)

Accumulates a signature of the input data. This method requires temporary storage of intermediate results.
In addition, if the input data length is not block aligned (multiple of block size) then additional internal
storage may be allocated at this time to store a partial input data block. This may result in additional
resource consumption and/or slow performance. This method should only be used if all the input data
required for signing/verifying is not available in one byte array. If all of the input data required for signing/
verifying is located in a single byte array, use of the sign() or beginVerify method and verify()
method is recommended. The sign() or verify() method must be called to complete processing of
input data accumulated by one or more calls to the update() method.

in Buff - the input buffer of data to be signed/verified

in Offset - the offset into the input buffer where input data begins

in Length - the byte length to sign/verify

• CryptoException.ILLEGAL_USE if the mode set in the init() method is MODE_VERIFY

and the beginVerify() method is not yet called.

See Also: sign(byte[], short, short, byte[], short, short[], short)241,

verify(byte[], short, short)242

verify(byte[] in Buff, short in Offset, short in Length)

public boolean verify(byte[] in Buff, short in Offset, short in Length)

Verifies the signature of all/last input data against the passed in signature.

A call to this method also resets this Signature object to the state it was in when previously initialized
via a call to init(). That is, the object is reset and available to verify another message.

verify(byte[] in Buff, short in Offset, short in Length)

in Buff - the input buffer of data to be verified

Returns: true if the signature verifies, false otherwise

for signature sign mode.

• if beginVerify method has not been called.

verify(byte[] in Buff, short in Offset, short in Length)

Extension package that enables support for ISO7816 specification defined optional APDU related mechanisms.
The platform must support this optional package only if the features enabled are included in the

The javacardx.apdu package contains the ExtendedLength interface class. The ExtendedLength
interface provides a tagging interface to allow an applet to declare that it requires support for the ISO7816-4
defined extended length APDU messages via the javacard.framework.APDU class.

ExtendedLength246

The ExtendedLength interface serves as a tagging interface to indicate that the
applet supports extended length APDU.

# Package: javacardx.apdu
## public interface ExtendedLength

The ExtendedLength interface serves as a tagging interface to indicate that the applet supports extended
length APDU. If this interface is implemented by the applet instance, the applet may receive and send up to
32767 bytes of APDU data.

The APDU command header in the APDU buffer will use the variable length header defined in ISO7816-4 with
a 3 byte Lc value when the Lc field in the incoming APDU header is 3 bytes long. The incoming data in that
case will begin at APDU buffer offset 7.

See Runtime Environment Specification for the Java Card Platform for details.

Extension package that contains functionality for implementing a biometric framework on the Java Card
platform. The platform must support this optional package only if biometry support is included in the

The javacardx.biometry package contains classes and interfaces which can be used to build a biometric
server application. These classes also enable a client application on the card to obtain biometric services from
the biometric server application.

BioTemplate256

OwnerBioTemplate260

The BioTemplate interface is the base interface for all biometric templates.

The OwnerBioTemplate interface should be implemented by the applet which
owns the biometric template.

SharedBioTemplate263

The SharedBioTemplate interface provides the means for accessing unrestricted
biometric functionality, e.g., the biometric matching functions.

BioBuilder248

BioException253

Builds an empty/blank biometric reference template.

The BioException class encapsulates specific exceptions which can be thrown by
the methods of the javacardx.biometry package in case of error.

# Package: javacardx.biometry
+--javacardx.biometry.BioBuilder

## public final class BioBuilder

Builds an empty/blank biometric reference template.

static byte BODY_ODOR249
static byte DEFAULT_INITPARAM249
static byte DNA_SCAN249
static byte EAR_GEOMETRY249
static byte FACIAL_FEATURE249
static byte FINGER_GEOMETRY249
static byte FINGERPRINT249
static byte GAIT_STYLE249
static byte HAND_GEOMETRY250
static byte IRIS_SCAN250
static byte KEYSTROKES250
static byte LIP_MOVEMENT250
static byte PALM_GEOMETRY250
static byte PASSWORD250
static byte RETINA_SCAN250
static byte SIGNATURE250
static byte THERMAL_FACE250
static byte THERMAL_HAND250
static byte VEIN_PATTERN251
static byte VOICE_PRINT251

OwnerBioTemplate260
OwnerBioTemplate260

buildBioTemplate251(byte bioType, byte tryLimit)

buildBioTemplate251(byte bioType, byte tryLimit, byte[] RID,
byte initParam)

BODY_ODOR

public static final byte BODY_ODOR

Body Odor.

DEFAULT_INITPARAM

public static final byte DEFAULT_INITPARAM

The default value of the provider specific initialization information, initParam parameter in the
buildBioTemplate() method.

DNA_SCAN

public static final byte DNA_SCAN

Pattern is a DNA sample for matching.

EAR_GEOMETRY

public static final byte EAR_GEOMETRY

Ear geometry ID is based on overall geometry/shape of the ear.

FACIAL_FEATURE

public static final byte FACIAL_FEATURE

Facial feature recognition (visage).

FINGER_GEOMETRY

public static final byte FINGER_GEOMETRY

Finger geometry ID is based on overall geometry/shape of a finger.

FINGERPRINT

public static final byte FINGERPRINT

Fingerprint identification (any finger).

GAIT_STYLE

public static final byte GAIT_STYLE

Gait (behavioral).

HAND_GEOMETRY

HAND_GEOMETRY

public static final byte HAND_GEOMETRY

Hand geometry ID is based on overall geometry/shape of the hand.

IRIS_SCAN

public static final byte IRIS_SCAN

Pattern is a scan of the eye’s iris.

KEYSTROKES

public static final byte KEYSTROKES

Keystrokes dynamics (behavioral).

LIP_MOVEMENT

public static final byte LIP_MOVEMENT

Lip movement (behavioral).

PALM_GEOMETRY

public static final byte PALM_GEOMETRY

Palm geometry ID is based on overall geometry/shape of a palm.

PASSWORD

public static final byte PASSWORD

General password (a PIN is a special case of the password). Note that this is not a biometric, but is
nevertheless a pattern that must be matched for security purposes, and since it is frequently combined with
biometrics for security, we provide a code here to assist with that combination.

RETINA_SCAN

public static final byte RETINA_SCAN

Pattern is an infrared scan of the blood vessels of the retina of the eye.

SIGNATURE

public static final byte SIGNATURE

Written signature dynamics ID (behavioral).

THERMAL_FACE

public static final byte THERMAL_FACE

Thermal Face Image.

THERMAL_HAND

public static final byte THERMAL_HAND

Thermal Hand Image.

VEIN_PATTERN

VEIN_PATTERN

public static final byte VEIN_PATTERN

Pattern is an infrared scan of the vein pattern in a face, wrist, or, hand.

VOICE_PRINT

public static final byte VOICE_PRINT

Pattern is a voice sample (specific or unspecified speech).

buildBioTemplate(byte bioType, byte tryLimit)

public static OwnerBioTemplate260 buildBioTemplate(byte bioType, byte tryLimit)

Creates an empty/blank biometric reference template instance of the default biometric provider with default
initialization parameter.

bioType - the type of the template to be generated. Valid codes are listed in the biometric pattern type
constants.

tryLimit - maximum unsuccessful matches before template is blocked. tryLimit must be at least
1.

Returns: the OwnerBioTemplate object instance of the requested bioType and tryLimit access.

• BioException.ILLEGAL_VALUE if tryLimit parameter is less than 1.

• BioException.NO_SUCH_BIO_TEMPLATE if the requested template associated with the

specified bioType is not supported.

buildBioTemplate(byte bioType, byte tryLimit, byte[] RID, byte initParam)

public static OwnerBioTemplate260 buildBioTemplate(byte bioType, byte tryLimit, byte[]

RID, byte initParam)

Creates an empty/blank biometric reference template. This method takes in a provider identifier (RID) and
an initialization parameter which should be passed to the constructor of the appropriate
OwnerBioTemplate implementation.

bioType - the type of the template to be generated. Valid codes are listed in the biometric pattern type
constants.

tryLimit - maximum unsuccessful matches before template is blocked. tryLimit must be at least
1.

RID - the RID of the provider of OwnerBioTemplate implementation. null value means default
provider

buildBioTemplate(byte bioType, byte tryLimit, byte[] RID, byte initParam)

initParam - the provider specific initialization information for the OwnerBioTemplate instance.
DEFAULT_INITPARAM is default value.

Returns: the OwnerBioTemplate object instance of the requested bioType and tryLimit access.

• BioException.ILLEGAL_VALUE if tryLimit parameter is less than 1.

• BioException.NO_SUCH_BIO_TEMPLATE if the requested template associated with the

specified bioType is not supported.

+--javacardx.biometry.BioException

## public class BioException extends CardRuntimeException72

The BioException class encapsulates specific exceptions which can be thrown by the methods of the
javacardx.biometry package in case of error.

static short ILLEGAL_USE254
static short ILLEGAL_VALUE254
static short INVALID_DATA254
static short NO_SUCH_BIO_TEMPLATE254
static short NO_TEMPLATES_ENROLLED254

BioException254(short reason)

static void throwIt254(short reason)

This reason code is used to indicate that the method should not be invoked based on the current state of the
card.

INVALID_DATA

public static final short INVALID_DATA

This reason code is used to indicate that the data the system encountered is illegible.

NO_SUCH_BIO_TEMPLATE

public static final short NO_SUCH_BIO_TEMPLATE

This reason code is used to indicate that the provided bio template type is not supported by the template
builder.

NO_TEMPLATES_ENROLLED

public static final short NO_TEMPLATES_ENROLLED

This reason code is used to indicate that no reference template is available for matching, or that the
reference template is uninitialized.

BioException(short reason)

public BioException(short reason)

Construct a new biometric exception using a provided reason code. To conserve on resources use
throwIt() to use the Java Card runtime environment instance of this class.

reason - the reason code for this exception.

Throws the Java Card runtime environment owned instance of BioException with the specified reason. Java
Card runtime environment owned instances of exception classes are temporary Java Card runtime
environment Entry Point Objects and can be accessed from any applet context. References to these objects
cannot be stored in class variables or instance variables or array components.

reason - the reason for the exception.

BioException253 - always.

All Known Subinterfaces: OwnerBioTemplate260, SharedBioTemplate263

## public interface BioTemplate

The BioTemplate interface is the base interface for all biometric templates. It provides the user interface for
accessing biometric functionality.

static short MATCH_NEEDS_MORE_DATA256
static short MINIMUM_SUCCESSFUL_MATCH_SCORE256

 byte getBioType257()
 short getPublicTemplateData257(short publicOffset, byte[] dest,

short destOffset, short length)

 byte getTriesRemaining257()
 short getVersion257(byte[] dest, short offset)
 short initMatch258(byte[] candidate, short offset, short length)

 boolean is Initialized258()
 boolean is Validated259()

 short match259(byte[] candidate, short offset, short length)
 void reset259()

MATCH_NEEDS_MORE_DATA

public static final short MATCH_NEEDS_MORE_DATA

This negative score value indicates that more data are needed to continue the matching session.

MINIMUM_SUCCESSFUL_MATCH_SCORE

public static final short MINIMUM_SUCCESSFUL_MATCH_SCORE

The minimum successful matching score.

getBioType()

getBioType()

public byte getBioType()

Get the biometric type. Valid type are described in BioBuilder.

Returns: biometric general type.

getPublicTemplateData(short publicOffset, byte[] dest, short destOffset, short length)

public short getPublicTemplateData(short publicOffset, byte[] dest, short destOffset,

short length)

Get public part of the reference template. This method copies all or a portion of the reference public data to
the destination array.

publicOffset - starting offset within the public data.

dest - destination byte array.

destOffset - starting offset within the destination byte array.

length - maximum length in bytes of the requested data.

Returns: number of bytes written to the destination byte array.  0 if public data are not available.

public byte getTriesRemaining()

Returns the number of times remaining that an incorrect candidate template can be presented before the
reference template is blocked.

Returns: the number of tries remaining

getVersion(byte[] dest, short offset)

public short getVersion(byte[] dest, short offset)

Get the matching algorithm version and ID.

dest - destination byte array.

offset - starting offset within the destination byte array.

Returns: number of bytes written in the destination byte array.

initMatch(byte[] candidate, short offset, short length)

initMatch(byte[] candidate, short offset, short length)

public short initMatch(byte[] candidate, short offset, short length)

Initialize or re-initialize a biometric matching session. The exact return score value is implementation
dependent and can be used, for example, to code a confidence rate. If the reference is not blocked, a
matching session starts and, before any other processing, the validated flag is reset and the try counter is
decremented if the try counter has reached zero, the reference is blocked. This method results in one of the
following:

• The matching session ends with success state if the templates match. The validated flag is set and the

try counter is reset to its maximum.

• The matching session ends with failed state if the templates don’t match.

• The matching session continues if the matching needs more data. The match method has to be called

to continue the matching session.

If the reference is blocked, no matching session starts and this method returns 0. Notes:

• A correct matching sequence is : initMatch,[match]. Calling initMatch is mandatory, calling

match is optional.

• If a matching session is in progress (case needs more data), a call to initMatch makes the current

session to fail and starts a new matching session.

• Even if a transaction is in progress, internal state such as the try counter, the validated flag and the

blocking state must not be conditionally updated.

candidate - - the data or part of the data of the candidate template.

offset - - starting offset into the candidate array where the candidate data is to be found.

length - - number of bytes to be taken from the candidate array.

Returns: the matching score with the following meaning :

• >= MINIMUM_SUCCESSFUL_MATCH_SCORE :

the matching session is successful

• >= 0 and < MINIMUM_SUCCESSFUL_MATCH_SCORE :

the matching session has failed

• = MATCH_NEEDS_MORE_DATA :

the matching session needs more data

• BioException.INVALID_DATA if the submitted candidate template data does not have the

required format.

is Initialized()

public boolean is Initialized()

Returns true if the reference template is completely loaded and ready for matching functions. This is
independent of whether or not the match process has been initialized (see initMatch).

Returns: true if initialized, false otherwise.

public boolean is Validated()

Returns true if the template has been successfully checked since the last card reset or last call to reset().

Returns: true if validated, false otherwise.

match(byte[] candidate, short offset, short length)

public short match(byte[] candidate, short offset, short length)

Continues a biometric matching session. The exact return score value is implementation dependent and can
be used, for example, to code a confidence rate. If a matching session is in progress, this method results in
one of the following:

• The matching session ends with success state if the templates match. The validated flag is set and the

try counter is reset to its maximum.

• The matching session ends with failed state if the templates don’t match.

• The matching session continues if the matching needs more data. The match method has to be called

to continue the matching session.

• A correct matching sequence is : initMatch,[match]. Calling initMatch is mandatory, calling

match is optional.

• Even if a transaction is in progress, internal state such as the try counter, the validated flag and the

blocking state must not be conditionally updated.

candidate - - the data or part of the data of the candidate template.

offset - - starting offset into the candidate array where the candidate data is to be found.

length - - number of bytes to be taken from the candidate array.

Returns: the matching score with the following meaning :

• >= MINIMUM_SUCCESSFUL_MATCH_SCORE :

the matching session is successful

• >= 0 and < MINIMUM_SUCCESSFUL_MATCH_SCORE :

the matching session has failed

• = MATCH_NEEDS_MORE_DATA :

the matching session needs more data

• BioException.ILLEGAL_USE if used outside a matching session.

• BioException.INVALID_DATA if the submitted candidate template data does not have the

required format.

Resets the validated flag associated with the reference template. This could be appropriate as a last action
after an access is completed.

All Superinterfaces: BioTemplate256

## public interface OwnerBioTemplate extends BioTemplate256

The OwnerBioTemplate interface should be implemented by the applet which owns the biometric template.
It extends the BioTemplate interface and adds functionality to enroll a reference template.

 void do Final260()
 void init261(byte[] bArray, short offset, short length)
 void resetUnblockAndSetTryLimit261(byte new TryLimit)
 void update261(byte[] bArray, short offset, short length)

Fields inherited from interface BioTemplate256

MATCH_NEEDS_MORE_DATA256, MINIMUM_SUCCESSFUL_MATCH_SCORE256

Methods inherited from interface BioTemplate256

getBioType()257, getPublicTemplateData(short, byte[], short, short)257,
getTriesRemaining()257, getVersion(byte[], short)257, initMatch(byte[], short,
short)258, is Initialized()258, is Validated()259, match(byte[], short, short)259,
reset()259

do Final()

public void do Final()

Finalizes the enrollment of a reference template. Final action of enrollment is to designate a reference
template as being complete and ready for use (marks the reference as initialized, resets the try counter and

init(byte[] bArray, short offset, short length)

unblocks the reference). This routine may also include some error checking prior to the validation of
reference template as ready for use. Note: A correct enrollment sequence is
: init,[update],do Final. Calling init and do Final is mandatory, calling update is optional.

• BioException.ILLEGAL_USE if the reference is already initialized or the current enrollment

state doesn’t expect this method.

• BioException.INVALID_DATA if the submitted template data does not have the required

format.

init(byte[] bArray, short offset, short length)

public void init(byte[] bArray, short offset, short length)

Initializes the enrollment of a reference template. This method is also used to update a reference template. It
resets the validated flag and, in the update case, uninitializes the previous reference. Note: A correct
enrollment sequence is : init,[update],do Final. Calling init and do Final is mandatory, calling
update is optional.

bArray - - byte array containing the data of the template

offset - - starting offset in the bArray

length - - byte length of the template data in the bArray

• BioException.INVALID_DATA if the submitted template data does not have the required

format.

resetUnblockAndSetTryLimit(byte new TryLimit)

public void resetUnblockAndSetTryLimit(byte new TryLimit)

Resets the validated flag, unblocks the reference, updates the try limit value and resets the try counter to the
try limit value.

new TryLimit - - the number of tries allowed before the reference is blocked. new TryLimit must
be at least 1.

• BioException.ILLEGAL_VALUE if the new TryLimit parameter is less than 1.

update(byte[] bArray, short offset, short length)

public void update(byte[] bArray, short offset, short length)

Continues the enrollment of a reference template. This method should only be used if all the input data
required for enrollment is not available in one byte array. It can be called several times. Note: A correct

update(byte[] bArray, short offset, short length)

enrollment sequence is : init,[update],do Final. Calling init and do Final is mandatory, calling
update is optional.

bArray - - byte array containing the data of the template

offset - - starting offset in the bArray

length - - byte length of the template data in the bArray

• BioException.ILLEGAL_USE if the reference is already initialized or the current enrollment

state doesn’t expect this method.

• BioException.INVALID_DATA if the submitted template data does not have the required

format.

All Superinterfaces: BioTemplate256, Shareable102

## public interface SharedBioTemplate extends BioTemplate256, Shareable102

The SharedBioTemplate interface provides the means for accessing unrestricted biometric functionality,
e.g., the biometric matching functions. A biometric manager/server can implement this interface with a proxy to
the public matching functions; thus giving a biometric client access to matching  functions but not to the
enrollment functions. Without this interface, the client could potentially cast a biometric reference to gain
access to enrollment functionality and thereby circumvent security measures.

Fields inherited from interface BioTemplate256

MATCH_NEEDS_MORE_DATA256, MINIMUM_SUCCESSFUL_MATCH_SCORE256

Methods inherited from interface BioTemplate256

getBioType()257, getPublicTemplateData(short, byte[], short, short)257,
getTriesRemaining()257, getVersion(byte[], short)257, initMatch(byte[], short,
short)258, is Initialized()258, is Validated()259, match(byte[], short, short)259,
reset()259

Extension package that contains functionality, which may be subject to export controls, for implementing a
security and cryptography framework on the Java Card platform. Classes that contain security and cryptography
functionality that are not subject to export control restrictions are contained in the package
javacard.security.

The javacardx.crypto package contains the Cipher class and the KeyEncryption interface.
Cipher provides methods for encrypting and decrypting messages. KeyEncryption provides functionality
that allows keys to be updated in a secure end-to-end fashion.

KeyEncryption275

Cipher266

KeyEncryption interface defines the methods used to enable encrypted key data
access to a key implementation.

The Cipher class is the abstract base class for Cipher algorithms.

# Package: javacardx.crypto
+--javacardx.crypto.Cipher

## public abstract class Cipher

The Cipher class is the abstract base class for Cipher algorithms. Implementations of Cipher algorithms must
extend this class and implement all the abstract methods.

The term “pad” is used in the public key cipher algorithms below to refer to all the operations specified in the
referenced scheme to transform the message block into the cipher block size.

The asymmetric key algorithms encrypt using either a public key (to cipher) or a private key (to sign). In
addition they decrypt using the either a private key (to decipher) or a public key (to verify).
A tear or card reset event resets an initialized Cipher object to the state it was in when previously initialized
via a call to init(). For algorithms which support keys with transient key data sets, such as DES, triple DES
and AES, and Korean SEED the Cipher object key becomes uninitialized on clear events associated with the
Key object used to initialize the Cipher object.

Even if a transaction is in progress, update of intermediate result state in the implementation instance shall not

• On a tear or card reset event, the AES, DES, triple DES and Korean SEED algorithms in CBC mode reset

the initial vector(IV) to 0. The initial vector(IV) can be re-initialized using the init(Key, byte,
byte[], short, short) method.

static byte ALG_AES_BLOCK_128_CBC_NOPAD267
static byte ALG_AES_BLOCK_128_ECB_NOPAD267
static byte ALG_DES_CBC_ISO9797_M1267
static byte ALG_DES_CBC_ISO9797_M2268
static byte ALG_DES_CBC_NOPAD268
static byte ALG_DES_CBC_PKCS5268
static byte ALG_DES_ECB_ISO9797_M1268
static byte ALG_DES_ECB_ISO9797_M2268
static byte ALG_DES_ECB_NOPAD268
static byte ALG_DES_ECB_PKCS5268
static byte ALG_KOREAN_SEED_CBC_NOPAD268
static byte ALG_KOREAN_SEED_ECB_NOPAD269
static byte ALG_RSA_ISO14888269

static byte ALG_RSA_ISO9796269
static byte ALG_RSA_NOPAD269
static byte ALG_RSA_PKCS1269
static byte ALG_RSA_PKCS1_OAEP270
static byte MODE_DECRYPT270
static byte MODE_ENCRYPT270

protected Cipher270()

abstract short do Final270(byte[] in Buff, short in Offset, short in Length,

abstract byte getAlgorithm271()

static Cipher266 getInstance271(byte algorithm, boolean externalAccess)

abstract void init272(Key184 the Key, byte the Mode)
abstract void init272(Key184 the Key, byte the Mode, byte[] bArray, short bOff,

short bLen)

abstract short update273(byte[] in Buff, short in Offset, short in Length,

ALG_AES_BLOCK_128_CBC_NOPAD

public static final byte ALG_AES_BLOCK_128_CBC_NOPAD

Cipher algorithm ALG_AES_BLOCK_128_CBC_NOPAD provides a cipher using AES with block size 128
in CBC mode and does not pad input data. If the input data is not block aligned it throws

ALG_AES_BLOCK_128_ECB_NOPAD

public static final byte ALG_AES_BLOCK_128_ECB_NOPAD

Cipher algorithm ALG_AES_BLOCK_128_ECB_NOPAD provides a cipher using AES with block size 128
in ECB mode and does not pad input data. If the input data is not block aligned it throws

ALG_DES_CBC_ISO9797_M1

public static final byte ALG_DES_CBC_ISO9797_M1

Cipher algorithm ALG_DES_CBC_ISO9797_M1 provides a cipher using DES in CBC mode or triple
DES in outer CBC mode, and pads input data according to the ISO 9797 method 1 scheme.

ALG_DES_CBC_ISO9797_M2

ALG_DES_CBC_ISO9797_M2

public static final byte ALG_DES_CBC_ISO9797_M2

Cipher algorithm ALG_DES_CBC_ISO9797_M2 provides a cipher using DES in CBC mode or triple
DES in outer CBC mode, and pads input data according to the ISO 9797 method 2 (ISO 7816-4, EMV’96)
scheme.

ALG_DES_CBC_NOPAD

public static final byte ALG_DES_CBC_NOPAD

Cipher algorithm ALG_DES_CBC_NOPAD provides a cipher using DES in CBC mode or triple DES in
outer CBC mode, and does not pad input data. If the input data is not (8-byte) block aligned it throws

ALG_DES_CBC_PKCS5

public static final byte ALG_DES_CBC_PKCS5

Cipher algorithm ALG_DES_CBC_PKCS5 provides a cipher using DES in CBC mode or triple DES in
outer CBC mode, and pads input data according to the PKCS#5 scheme.

ALG_DES_ECB_ISO9797_M1

public static final byte ALG_DES_ECB_ISO9797_M1

Cipher algorithm ALG_DES_ECB_ISO9797_M1 provides a cipher using DES in ECB mode, and pads
input data according to the ISO 9797 method 1 scheme.

ALG_DES_ECB_ISO9797_M2

public static final byte ALG_DES_ECB_ISO9797_M2

Cipher algorithm ALG_DES_ECB_ISO9797_M2 provides a cipher using DES in ECB mode, and pads
input data according to the ISO 9797 method 2 (ISO 7816-4, EMV’96) scheme.

ALG_DES_ECB_NOPAD

public static final byte ALG_DES_ECB_NOPAD

Cipher algorithm ALG_DES_ECB_NOPAD provides a cipher using DES in ECB mode, and does not pad
input data. If the input data is not (8-byte) block aligned it throws CryptoException with the reason
code ILLEGAL_USE.

ALG_DES_ECB_PKCS5

public static final byte ALG_DES_ECB_PKCS5

Cipher algorithm ALG_DES_ECB_PKCS5 provides a cipher using DES in ECB mode, and pads input data
according to the PKCS#5 scheme.

ALG_KOREAN_SEED_CBC_NOPAD

public static final byte ALG_KOREAN_SEED_CBC_NOPAD

Cipher algorithm ALG_KOREAN_SEED_CBC_NOPAD provides a cipher using the Korean SEED
algorithm specified in the Korean SEED Algorithm specification provided by KISA, Korea Information

ALG_KOREAN_SEED_ECB_NOPAD

Security Agency in ECB mode and does not pad input data. If the input data is not block aligned it throws

ALG_KOREAN_SEED_ECB_NOPAD

public static final byte ALG_KOREAN_SEED_ECB_NOPAD

Cipher algorithm ALG_KOREAN_SEED_ECB_NOPAD provides a cipher using the Korean SEED
algorithm specified in the Korean SEED Algorithm specification provided by KISA, Korea Information
Security Agency in ECB mode and does not pad input data. If the input data is not block aligned it throws

ALG_RSA_ISO14888

public static final byte ALG_RSA_ISO14888

Cipher algorithm ALG_RSA_ISO14888 provides a cipher using RSA, and pads input data according to
the ISO 14888 scheme.

ALG_RSA_ISO9796

public static final byte ALG_RSA_ISO9796

Deprecated. This Cipher algorithm ALG_RSA_ISO9796 should not be used. The ISO 9796-1 algorithm
was withdrawn by ISO in July 2000.

ALG_RSA_NOPAD

public static final byte ALG_RSA_NOPAD

Cipher algorithm ALG_RSA_NOPAD provides a cipher using RSA and does not pad input data. If the input
data is bounded by incorrect padding bytes while using RSAPrivateCrtKey, incorrect output may result. If
the input data is not block aligned it throws CryptoException with the reason code ILLEGAL_USE.

ALG_RSA_PKCS1

public static final byte ALG_RSA_PKCS1

Cipher algorithm ALG_RSA_PKCS1 provides a cipher using RSA, and pads input data according to the
PKCS#1 (v1.5) scheme.

• This algorithm is only suitable for messages of limited length. The total number of input bytes

processed during encryption may not be more than k-11, where k is the RSA key’s modulus size in bytes.

• The encryption block(EB) during encryption with a Public key is built as follows:

EB = 00 || 02 || PS || 00 || M
:: M (input bytes) is the plaintext message
:: PS is an octet string of length k-3-||M|| of pseudo random nonzero octets. The length of PS must be
at least 8 octets.

• The encryption block(EB) during encryption with a Private key (used to compute signatures when the

message digest is computed off-card) is built as follows:
EB = 00 || 01 || PS || 00 || D
:: D (input bytes) is the DER encoding of the hash computed elsewhere with an algorithm ID

ALG_RSA_PKCS1_OAEP

prepended if appropriate
:: PS is an octet string of length k-3-||D|| with value FF. The length of PS must be at least 8 octets.

ALG_RSA_PKCS1_OAEP

public static final byte ALG_RSA_PKCS1_OAEP

Cipher algorithm ALG_RSA_PKCS1_OAEP provides a cipher using RSA, and pads input data according to
the PKCS#1-OAEP scheme (IEEE 1363-2000).

MODE_DECRYPT

public static final byte MODE_DECRYPT

Used in init() methods to indicate decryption mode.

MODE_ENCRYPT

public static final byte MODE_ENCRYPT

Used in init() methods to indicate encryption mode.

Cipher()

protected Cipher()

Protected constructor.

public abstract short do Final(byte[] in Buff, short in Offset, short in Length, byte[]

Generates encrypted/decrypted output from all/last input data. This method must be invoked to complete a
cipher operation. This method processes any remaining input data buffered by one or more calls to the
update() method as well as input data supplied in the in Buff parameter.

A call to this method also resets this Cipher object to the state it was in when previously initialized via a
call to init(). That is, the object is reset and available to encrypt or decrypt (depending on the operation
mode that was specified in the call to init()) more data. In addition, note that the initial vector(IV) used
in AES, DES and Korean SEED algorithms will be reset to 0.

• When using block-aligned data (multiple of block size), if the input buffer, in Buff and the output
buffer, out Buff are the same array, then the output data area must not partially overlap the input
data area such that the input data is modified before it is used; if in Buff==out Buff and

in Offset < out Offset < in Offset+in Length, incorrect output may result.

• When non-block aligned data is presented as input data, no amount of input and output buffer data

overlap is allowed; if in Buff==out Buff and
out Offset < in Offset+in Length, incorrect output may result.

• AES, DES, triple DES and Korean SEED algorithms in CBC mode reset the initial vector(IV) to 0. The
initial vector(IV) can be re-initialized using the init(Key, byte, byte[], short, short)

• On decryption operations (except when ISO 9797 method 1 padding is used), the padding bytes are not

written to out Buff.

• On encryption and decryption operations, the number of bytes output into out Buff may be larger or

smaller than in Length or even 0.

• On decryption operations resulting in an ArrayIndexOutOfBoundsException, out Buff may

be partially modified.

in Buff - the input buffer of data to be encrypted/decrypted

in Offset - the offset into the input buffer at which to begin encryption/decryption

in Length - the byte length to be encrypted/decrypted

out Offset - the offset into the output buffer where the resulting output data begins

Returns: number of bytes output in out Buff

• CryptoException.INVALID_INIT if this Cipher object is not initialized.

• This Cipher algorithm does not pad the message and the message is not block aligned.

• This Cipher algorithm does not pad the message and no input data has been provided in in Buff

or via the update() method.

• The input message length is not supported.

• The decrypted data is not bounded by appropriate padding bytes.

Gets the Cipher algorithm.

public static final Cipher266 getInstance(byte algorithm, boolean externalAccess)

Creates a Cipher object instance of the selected algorithm.

algorithm - the desired Cipher algorithm. Valid codes listed in ALG_* constants above, for
example, ALG_DES_CBC_NOPAD268.
and that the Cipher instance will also be accessed (via a Shareable interface) when the owner of
the Cipher instance is not the currently selected applet. If true the implementation must not allocate
CLEAR_ON_DESELECT transient space for internal data.

Returns: the Cipher object instance of the requested algorithm

• CryptoException.NO_SUCH_ALGORITHM if the requested algorithm is not supported or

shared access mode is not supported.

public abstract void init(Key184 the Key, byte the Mode)

Initializes the Cipher object with the appropriate Key. This method should be used for algorithms which
do not need initialization parameters or use default parameter values.

init() must be used to update the Cipher object with a new key. If the Key object is modified after
invoking the init() method, the behavior of the update() and do Final() methods is unspecified.

• AES, DES, triple DES and Korean SEED algorithms in CBC mode will use 0 for initial vector(IV) if

this method is used.

the Key - the key object to use for encrypting or decrypting

the Mode - one of MODE_DECRYPT or MODE_ENCRYPT

• CryptoException.ILLEGAL_VALUE if the Mode option is an undefined value or if the Key

is inconsistent with the Cipher implementation.

init(Key184 the Key, byte the Mode, byte[] bArray, short bOff, short bLen)

public abstract void init(Key184 the Key, byte the Mode, byte[] bArray, short bOff, short

bLen)

Initializes the Cipher object with the appropriate Key and algorithm specific parameters.

init() must be used to update the Cipher object with a new key. If the Key object is modified after
invoking the init() method, the behavior of the update() and do Final() methods is unspecified.

update(byte[] in Buff, short in Offset, short in Length, byte[] out Buff, short out Offset)

• DES and triple DES algorithms in CBC mode expect an 8-byte parameter value for the initial

vector(IV) in bArray.

• AES algorithms in CBC mode expect a 16-byte parameter value for the initial vector(IV) in bArray.

• Korean SEED algorithms in CBC mode expect a 16-byte parameter value for the initial vector(IV) in

bArray.

• AES algorithms in ECB mode, DES algorithms in ECB mode, Korean SEED algorithm in ECB mode,

RSA and DSA algorithms throw CryptoException.ILLEGAL_VALUE.

the Key - the key object to use for encrypting or decrypting.

the Mode - one of MODE_DECRYPT or MODE_ENCRYPT

bArray - byte array containing algorithm specific initialization info

bOff - offset within bArray where the algorithm specific data begins

bLen - byte length of algorithm specific parameter data

• CryptoException.ILLEGAL_VALUE if the Mode option is an undefined value or if a byte

array parameter option is not supported by the algorithm or if the bLen is an incorrect byte length for
the algorithm specific data or if the Key is inconsistent with the Cipher implementation.

update(byte[] in Buff, short in Offset, short in Length, byte[] out Buff, short out Offset)

public abstract short update(byte[] in Buff, short in Offset, short in Length, byte[]

Generates encrypted/decrypted output from input data. This method is intended for multiple-part
encryption/decryption operations.

This method requires temporary storage of intermediate results. In addition, if the input data length is not
block aligned (multiple of block size) then additional internal storage may be allocated at this time to store
a partial input data block. This may result in additional resource consumption and/or slow performance.

This method should only be used if all the input data required for the cipher is not available in one byte
array. If all the input data required for the cipher is located in a single byte array, use of the do Final()
method to process all of the input data is recommended. The do Final() method must be invoked to
complete processing of any remaining input data buffered by one or more calls to the update() method.

• When using block-aligned data (multiple of block size), if the input buffer, in Buff and the output
buffer, out Buff are the same array, then the output data area must not partially overlap the input
data area such that the input data is modified before it is used; if in Buff==out Buff and
in Offset < out Offset < in Offset+in Length, incorrect output may result.

• When non-block aligned data is presented as input data, no amount of input and output buffer data

overlap is allowed; if in Buff==out Buff and

update(byte[] in Buff, short in Offset, short in Length, byte[] out Buff, short out Offset)

out Offset < in Offset+in Length, incorrect output may result.

• On decryption operations(except when ISO 9797 method 1 padding is used), the padding bytes are not

written to out Buff.

• On encryption and decryption operations, block alignment considerations may require that the number

of bytes output into out Buff be larger or smaller than in Length or even 0.

in Buff - the input buffer of data to be encrypted/decrypted

in Offset - the offset into the input buffer at which to begin encryption/decryption

in Length - the byte length to be encrypted/decrypted

out Offset - the offset into the output buffer where the resulting ciphertext/plaintext begins

Returns: number of bytes output in out Buff

• CryptoException.INVALID_INIT if this Cipher object is not initialized.

• CryptoException.ILLEGAL_USE if the input message length is not supported.

## public interface KeyEncryption

KeyEncryption interface defines the methods used to enable encrypted key data access to a key

See Also: javacard.security.KeyBuilder189, Cipher266

Cipher266 getKeyCipher275()

 void setKeyCipher275(Cipher266 keyCipher)

getKeyCipher()

public Cipher266 getKeyCipher()

Returns the Cipher object to be used to decrypt the input key data and key parameters in the set methods.

Default is null - no decryption performed.

Returns: keyCipher, the decryption Cipher object to decrypt the input key data. The null return

indicates that no decryption is performed.

setKeyCipher(Cipher266 keyCipher)

public void setKeyCipher(Cipher266 keyCipher)

Sets the Cipher object to be used to decrypt the input key data and key parameters in the set methods.

Default Cipher object is null - no decryption performed.

keyCipher - the decryption Cipher object to decrypt the input key data. The null parameter
indicates that no decryption is required.

setKeyCipher(Cipher266 keyCipher)

Extension package that provides mechanisms to access memory subsystems which are not directly addressable
by the Java Card runtime environment(Java Card RE) on the Java Card platform. The platform must support this
optional package if an external memory access feature is included in the implementation.

The javacardx.external package contains the Memory class and the MemoryAccess interface. The
Memory class provides a factory method for creating an instance of the MemoryAccess interface suitable for
accessing supported memory subsystems.

MemoryAccess284

Memory281

This interface provides methods to read and write the external memory space.

This class provides access to memory subsystems that are not directly addressable,
typically that of other contactless state machine handlers such as MifareTM.

ExternalException278

ExternalException represents an external subsystem related exception.

# Package: javacardx.external
+--javacardx.external.ExternalException

## public class ExternalException extends CardRuntimeException72

ExternalException represents an external subsystem related exception.

The API classes throw Java Card runtime environment-owned instances of ExternalException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables or instance variables or array components.

static short INTERNAL_ERROR279
static short INVALID_PARAM279
static short NO_SUCH_SUBSYSTEM279

ExternalException279(short reason)

static void throwIt279(short reason)

INTERNAL_ERROR

INTERNAL_ERROR

public static final short INTERNAL_ERROR

This reason code is used to indicate that an unrecoverable external access error occurred.

INVALID_PARAM

public static final short INVALID_PARAM

This reason code is used to indicate that an input parameter is invalid.

NO_SUCH_SUBSYSTEM

public static final short NO_SUCH_SUBSYSTEM

This reason code is used to indicate that specified external subsystem is not available.

ExternalException(short reason)

public ExternalException(short reason)

Constructs a ExternalException with the specified reason. To conserve on resources use
throwIt() to use the Java Card runtime environment-owned instance of this class.

Throws the Java Card runtime environment-owned instance of ExternalException with the specified

temporary objects cannot be stored in class variables or instance variables or array components. See

ExternalException278 - always

+--javacardx.external.Memory

## public final class Memory

This class provides access to memory subsystems that are not directly addressable, typically that of other
contactless state machine handlers such as MifareTM. This class could also be used to access specialized
memory spaces such as that of a mass storage device.

static byte MEMORY_TYPE_EXTENDED_STORE281
static byte MEMORY_TYPE_MIFARE282

static MemoryAccess284 getMemoryAccessInstance282(byte memoryType, short[]

memorySize, short memorySizeOffset)

MEMORY_TYPE_EXTENDED_STORE

public static final byte MEMORY_TYPE_EXTENDED_STORE

Extended Memory Store type constant. When a MemoryAccess instance of this type is requested, the
memorySize parameter contains the 32 bit number representing the size in bytes of the memory access
required and must be a positive number less than or equal to 2,147,483,647 (2^31 - 1).

To use the MemoryAccess instance the following parameters are applicable.

MEMORY_TYPE_MIFARE

• auth_key parameter is not required; it is ignored

• other_len <= 32767

• (other_sector, other_block) concatenated is a 32 bit address

Note.

• To ensure optimal performance on all mass storage memory types when accessing different areas of

memory, use monotonically increasing addresses.

• Each time the getMemoryAccessInstance method is called with this memory type parameter, a

new memory access object to access a distinct memory chunk is returned. A previously obtained
memory access object cannot be used to access the memory chunk obtained via this new memory
access object. The new memory access object cannot be used to access the memory chuck accessible
via any previously allocated memory access object.

MEMORY_TYPE_MIFARE

public static final byte MEMORY_TYPE_MIFARE
MIFARETM memory type constant. When a MemoryAccess instance of this type is requested, the
memorySize and memorySizeOffset parameters are ignored.

To use the MemoryAccess instance the following parameters are applicable :

• auth_key is an 8 byte password, other_len <=16

• other_sector = 0, 0<= other_block <= 63

• other_block = (%4==3) returns 0 on readData

• other_block = 0 returns false on writeData

getMemoryAccessInstance(byte memoryType, short[] memorySize, short memorySizeOffset)

public static final MemoryAccess284 getMemoryAccessInstance(byte memoryType, short[]

memorySize, short memorySizeOffset)
throws ExternalException

Creates a MemoryAccess object instance for the selected memory subsystem.

memoryType - the desired external memory subsystem. Valid codes listed in MEMORY_TYPE_*
constants above, for example MEMORY_TYPE_MIFARE282.
memorySize - the array containing the desired size in bytes, if applicable, in the external memory
subsystem. Check the descriptions of the MEMORY_TYPE_* constants above for more details. The
32 bit number representing the memory size in bytes is formed by concatenating the two short values at
offset memorySizeOffset (most significant 16 bits) and memorySizeOffset+1 (least
significant 16 bits) in this array

memorySizeOffset - the offset within the memorySize array where the 32 bit memory size
number in bytes is specified

Returns: the MemoryAccess object instance of the requested memory subsystem

getMemoryAccessInstance(byte memoryType, short[] memorySize, short memorySizeOffset)

ExternalException278 - with the following reason codes:
• ExternalException.NO_SUCH_SUBSYSTEM if the requested memory subsystem is not

available.

• ExternalException.INVALID_PARAM if the memorySize parameter is invalid.

## public interface MemoryAccess

This interface provides methods to read and write the external memory space. Note that it is up to the
implementation to ensure that no instance of this interface can ever be created or used to access memory that is
directly accessed and managed by the Java Card RE for code, heap and other data structures.

An instance of this interface suitable for the available external memory subsystem can be obtained via the
Memory class.

See Also: Memory282

 short readData284(byte[] dest, short dest_off, byte[] auth_key,

short auth_key_off, short auth_key_blen, short other_sector,
short other_block, short other_len)

 boolean writeData285(byte[] src, short src_off, short src_blen, byte[]

auth_key, short auth_key_off, short auth_key_blen, short
other_sector, short other_block)

readData(byte[] dest, short dest_off, byte[] auth_key, short auth_key_off, short auth_key_blen, short

other_sector, short other_block, short other_len)

public short readData(byte[] dest, short dest_off, byte[] auth_key, short auth_key_off,

short auth_key_blen, short other_sector, short other_block, short other_len)
throws ExternalException

This method is used to read data from non-directly addressable memory after providing the correct
key(password) to authenticate.

dest - the destination data byte array

dest_off - the byte offset into the dest array where data should begin

auth_key - the byte array containing the key(password)

auth_key_off - the byte offset into the auth_key array where the key data begins

writeData(byte[] src, short src_off, short src_blen, byte[] auth_key, short auth_key_off, short auth_key_blen, short

auth_key_blen - the length in bytes of the key in the auth_key array

other_sector - the other memory subsystem sector number

other_block - the other memory subsystem block number

other_len - the number of bytes of memory to be read

Returns: the length in bytes of the data returned in the dest array. 0 if none.

ExternalException278 - with the following reason codes:
• ExternalException.INVALID_PARAM if any of the input parameters are invalid.

• ExternalException.INTERNAL_ERROR if an unrecoverable external memory access error

occurred.

writeData(byte[] src, short src_off, short src_blen, byte[] auth_key, short auth_key_off, short

auth_key_blen, short other_sector, short other_block)

public boolean writeData(byte[] src, short src_off, short src_blen, byte[] auth_key,

short auth_key_off, short auth_key_blen, short other_sector, short other_block)
throws ExternalException

This method is used to write data into non-directly addressable memory after providing the correct
key(password) to authenticate.

src - the source data byte array

src_off - the byte offset into the src array where data begins

src_blen - the byte length of the data to be written

auth_key - the byte array containing the key(password)

auth_key_off - the byte offset into the auth_key array where the key data begins

auth_key_blen - the length in bytes of the key in the auth_key array

other_sector - the external memory subsystem sector number

other_block - the external memory subsystem block number

Returns: true if the write was successful, false otherwise

ExternalException278 - with the following reason codes:
• ExternalException.INVALID_PARAM if any of the input parameters are invalid.

• ExternalException.INTERNAL_ERROR if an unrecoverable external memory access error

occurred.

writeData(byte[] src, short src_off, short src_blen, byte[] auth_key, short auth_key_off, short auth_key_blen, short

Extension package that contains a framework of classes and interfaces for efficiently implementing typical Java
Card technology-based applets. If implemented, this package must include all the contained sub-packages -
util, math, and tlv.

The sub-packages in this package are:

• util package provides convenience functions for manipulating short and int primitive and array

components.

• math package provides classes for a stored value, BCD arithmetic and parity computations.

• tlv package provides classes for building and parsing TLV objects and TLV structures in arrays.

# Package: javacardx.framework
Extension package that contains common utility functions for BCD math and parity computations.

The javacardx.framework.math package contains the BCDUtil class, the BigNumber class, the
ParityBit class. The BCDUtil class provides methods for converting array data from hexadecimal format
to BCD and vice versa. The BigNumber class supports a stored value paradigm for a storing large unsigned
value and performing arithmetic operations on it. The ParityBit class is useful for computing the parity bits
on a derived DES key.

BCDUtil290

BigNumber294

The BCDUtil class contains common BCD(binary coded decimal) related utility
functions.

The BigNumber class encapsulates an unsigned number whose value is represented in
internal hexadecimal format using an implementation specific maximum number of
bytes.

ParityBit301

The ParityBit class is a utility to assist with DES key parity bit generation.

# Package: javacardx.framework.math
+--javacardx.framework.math.BCDUtil

## public final class BCDUtil

The BCDUtil class contains common BCD(binary coded decimal) related utility functions. This class supports
Packed BCD format. All methods in this class are static.

The BCDUtil class only supports unsigned numbers whose value can are represented in hexadecimal format
using an implementation specific maximum number of bytes.

BCDUtil290()

static short convertToBCD291(byte[] hexArray, short bOff, short bLen,

byte[] bcdArray, short out Off)

static short convertToHex291(byte[] bcdArray, short bOff, short bLen,

byte[] hexArray, short out Off)

static short getMaxBytesSupported292()

static boolean isBCDFormat292(byte[] bcdArray, short bOff, short bLen)

BCDUtil()

public BCDUtil()

convertToBCD(byte[] hexArray, short bOff, short bLen, byte[] bcdArray, short out Off)

convertToBCD(byte[] hexArray, short bOff, short bLen, byte[] bcdArray, short out Off)

public static short convertToBCD(byte[] hexArray, short bOff, short bLen, byte[]

bcdArray, short out Off)

Converts the input hexadecimal data into BCD format. The output data is right justified. If the number of
output BCD nibbles is odd, the first BCD nibble written is 0.

• If bOff or bLen or out Off parameter is negative an ArrayIndexOutOfBoundsException

• If bOff+bLen is greater than hexArray.length, the length of the hexArray array a

ArrayIndexOutOfBoundsException exception is thrown and no conversion is performed.

• If the output bytes need to be written at an offset greater than bcdArray.length, the length of the

bcdArray array an ArrayIndexOutOfBoundsException exception is thrown and no
conversion is performed.

• If bcdArray or hexArray parameter is null a NullPointerException exception is thrown.

• If the bcdArray and hexArray arguments refer to the same array object, then the conversion is

performed as if the components at positions bOff through bOff+bLen-1 were first copied to a
temporary array with bLen components and then the contents of the temporary array were converted
into positions out Off onwards for the converted bytes of the output array.

hexArray - input byte array

bLen - byte length of input hex data

bcdArray - output byte array

out Off - offset within bcdArray where output data begins

Returns: the byte length of the output bcd formatted data

ArrayIndexOutOfBoundsException13 - if converting would cause access of data outside array
bounds or if bLen is negative

NullPointerException23 - if either bcdArray or hexArray is null
• if the length of the input hex value is larger than the supported maximum number of bytes

convertToHex(byte[] bcdArray, short bOff, short bLen, byte[] hexArray, short out Off)

public static short convertToHex(byte[] bcdArray, short bOff, short bLen, byte[]

hexArray, short out Off)

Converts the input BCD data into hexadecimal format.

• If bOff or bLen or out Off parameter is negative an ArrayIndexOutOfBoundsException

• If bOff+bLen is greater than bcdArray.length, the length of the bcdArray array a

ArrayIndexOutOfBoundsException exception is thrown and no conversion is performed.

• If the output bytes need to be written at an offset greater than hexArray.length, the length of the

hexArray array an ArrayIndexOutOfBoundsException exception is thrown and no
conversion is performed.

• If bcdArray or hexArray parameter is null a NullPointerException exception is thrown.

• If the bcdArray and hexArray arguments refer to the same array object, then the conversion is

performed as if the components at positions bOff through bOff+bLen-1 were first copied to a
temporary array with bLen components and then the contents of the temporary array were converted
into positions out Off onwards for the converted bytes of the output array.

bcdArray - input byte array

bLen - byte length of input BCD data

hexArray - output byte array

out Off - offset within hexArray where output data begins

Returns: the byte length of the output hexadecimal data

ArrayIndexOutOfBoundsException13 - if converting would cause access of data outside array
bounds or if bLen is negative

NullPointerException23 - if either bcdArray or hexArray is null
• if the input byte array format is not a correctly formed BCD value

• the size of the BCD value requires greater than supported maximum number of bytes to represent in

hex format

public static short getMaxBytesSupported()

This method returns the largest value that can be used with the BCD utility functions. This number
represents the the byte length of the largest value in hex byte representation. All implementations must
support at least 8 byte length usage capacity.

Returns: the byte length of the largest hex value supported

isBCDFormat(byte[] bcdArray, short bOff, short bLen)

public static boolean isBCDFormat(byte[] bcdArray, short bOff, short bLen)

Checks if the input data is in BCD format. Note that this method does not enforce an upper bound on the
length of the input BCD value.

isBCDFormat(byte[] bcdArray, short bOff, short bLen)

bcdArray - input byte array

bLen - byte length of input BCD data

Returns: true if input data is in BCD format, false otherwise

NullPointerException23 - if bcdArray is null
ArithmeticException11 - if bLen is 0

+--javacardx.framework.math.BigNumber

## public final class BigNumber

The BigNumber class encapsulates an unsigned number whose value is represented in internal hexadecimal
format using an implementation specific maximum number of bytes. This class supports the BCD (binary coded
decimal) format for I/O.

static byte FORMAT_BCD295
static byte FORMAT_HEX295

BigNumber295(short maxBytes)

 void add295(byte[] bArray, short bOff, short bLen, byte

 byte compareTo296(BigNumber294 operand)
 byte compareTo296(byte[] bArray, short bOff, short bLen, byte

 short getByteLength297(byte arrayFormat)

static short getMaxBytesSupported297()

 void init297(byte[] bArray, short bOff, short bLen, byte

 void multiply298(byte[] bArray, short bOff, short bLen, byte

 void reset298()
 void setMaximum298(byte[] maxValue, short bOff, short bLen, byte

 void subtract299(byte[] bArray, short bOff, short bLen, byte

 void to Bytes299(byte[] out Buf, short bOff, short numBytes, byte

FORMAT_BCD

public static final byte FORMAT_BCD

Constant to indicate a BCD (binary coded decimal) data format. When this format is used a binary coded
decimal digit is stored in 1 nibble (4 bits). A byte is packed with 2 BCD digits.

FORMAT_HEX

public static final byte FORMAT_HEX

Constant to indicate a hexadecimal (simple binary) data format.

BigNumber(short maxBytes)

public BigNumber(short maxBytes)

Creates a BigNumber instance with initial value 0. All implementations must support at least 8 byte length
internal representation capacity.

maxBytes - maximum number of bytes needed in the hexadecimal format for the largest unsigned big
number. For example, maxBytes = 2 allows a big number representation range 0-65535.

ArithmeticException11 - if maxBytes is 0, negative or larger than the supported maximum

add(byte[] bArray, short bOff, short bLen, byte arrayFormat)

public void add(byte[] bArray, short bOff, short bLen, byte arrayFormat)

throws NullPointerException, ArrayIndexOutOfBoundsException, ArithmeticException

Increments the internal big number by the specified operand value

compareTo(BigNumber294 operand)

• if the result of the addition results in a big number which cannot be represented within the maximum

supported bytes or is greater than the configured max value. The internal big number is left
unchanged.

• if arrayFormat is not one of the FORMAT_ constants

compareTo(BigNumber294 operand)

public byte compareTo(BigNumber294 operand)

Compares the internal big number against the specified operand

operand - contains the BigNumber operand

• 0 if equal

• -1 if the internal big number is less than the specified operand

• 1 if the internal big number is greater than the specified operand

NullPointerException23 - if operand is null

compareTo(byte[] bArray, short bOff, short bLen, byte arrayFormat)

public byte compareTo(byte[] bArray, short bOff, short bLen, byte arrayFormat)

Compares the internal big number against the specified operand. The operand is specified in an input byte
array.

• 0 if equal

• -1 if the internal big number is less than the specified operand

• 1 if the internal big number is greater than the specified operand

getByteLength(byte arrayFormat)

getByteLength(byte arrayFormat)

public short getByteLength(byte arrayFormat)

Returns the number of bytes required to represent the big number using the desired format

arrayFormat - indicates the format of the output data. Valid codes listed in FORMAT_* constants.

Returns: the byte length of big number

ArithmeticException11 - if arrayFormat is not one of the FORMAT_ constants.

public static short getMaxBytesSupported()

This method returns the byte length of the hex array that can store the biggest BigNumber supported. This
number is the maximum number in hex byte representation. All implementations must support at least 8
bytes.

Returns: the byte length of the biggest number supported

init(byte[] bArray, short bOff, short bLen, byte arrayFormat)

public void init(byte[] bArray, short bOff, short bLen, byte arrayFormat)

throws NullPointerException, ArrayIndexOutOfBoundsException, ArithmeticException

Initializes the big number using the input data

ArrayIndexOutOfBoundsException13 - if accessing the input array would cause access
outside array bounds or if bLen is negative

multiply(byte[] bArray, short bOff, short bLen, byte arrayFormat)

• if the specified input data represents a number which is larger than the maximum value configured or

larger than will fit within the supported maximum number of bytes

multiply(byte[] bArray, short bOff, short bLen, byte arrayFormat)

public void multiply(byte[] bArray, short bOff, short bLen, byte arrayFormat)

Multiplies the internal big number by the specified operand value

• if the result of the multiplication results in a big number which cannot be represented within the

maximum supported bytes or is greater than the configured max value. The internal big number is left
unchanged.

Resets the big number to 0

setMaximum(byte[] maxValue, short bOff, short bLen, byte arrayFormat)

public void setMaximum(byte[] maxValue, short bOff, short bLen, byte arrayFormat)

Sets the maximum value that the BigNumber may contain. Attempts to increase beyond the maximum
results in an exception. If this method is not called, the maximum value is the maximum hex value that fits
within the configured maximum number of bytes.

• This method may allocate internal storage to store the specified maximum value.

maxValue - input byte array

subtract(byte[] bArray, short bOff, short bLen, byte arrayFormat)

NullPointerException23 - if maxValue is null

• if the specified maximum value is smaller than the encapsulated big number

• if the specified maximum value is larger than will fit within the supported maximum number of bytes

subtract(byte[] bArray, short bOff, short bLen, byte arrayFormat)

public void subtract(byte[] bArray, short bOff, short bLen, byte arrayFormat)

Decrements the internal big number by the specified operand value

• if the result of the subtraction results in a negative number. The internal big number is left

unchanged.

to Bytes(byte[] out Buf, short bOff, short numBytes, byte arrayFormat)

public void to Bytes(byte[] out Buf, short bOff, short numBytes, byte arrayFormat)

to Bytes(byte[] out Buf, short bOff, short numBytes, byte arrayFormat)

Writes the internal big number out in the desired format. Note that the value output into the specified byte
array is right justified for the number of requested bytes. BCD 0 nibbles are prepended to the output BCD
data written out.

out Buf - output byte array

numBytes - number of output bytes required

data outside array bounds or if numBytes is negative

NullPointerException23 - if out Buf is null
• if numBytes is not sufficient to represent the big number in the desired format

• if numBytes is 0

+--javacardx.framework.math.ParityBit

## public final class ParityBit

The ParityBit class is a utility to assist with DES key parity bit generation.

ParityBit301()

static void set301(byte[] bArray, short bOff, short bLen, boolean is Even)

ParityBit()

public ParityBit()

set(byte[] bArray, short bOff, short bLen, boolean is Even)

public static void set(byte[] bArray, short bOff, short bLen, boolean is Even)

set(byte[] bArray, short bOff, short bLen, boolean is Even)

Inserts the computed parity bit of the specified type as the last bit(LSB) in each of the bytes of the specified
byte array. The parity is computed over the first(MS) 7 bits of each byte. The incoming last bit of each byte
is ignored.

• If bOff or bLen is negative an ArrayIndexOutOfBoundsException exception is thrown.

• If bLen parameter is equal to 0 no parity bits are inserted.

• If bOff+bLen is greater than bArray.length, the length of the bArray array a

ArrayIndexOutOfBoundsException exception is thrown and no parity bits are inserted.

• If bArray parameter is null a NullPointerException exception is thrown.

bArray - input/output byte array

bOff - offset within byte array to start setting parity on

bLen - byte length of input/output bytes

is Even - true if even parity is required and false if odd parity is required

Extension package that contains functionality, for managing storage for BER TLV formatted data, based on the
ASN.1 BER encoding rules of ISO/IEC 8825-1:2002, as well as parsing and editing BER TLV formatted data in
I/O buffers.

The javacardx.framework.tlv package contains the BERTag abstract class, and its concrete subclasses
PrimitiveBERTag and ConstructedBERTag. These classes encapsulate the BER tag functionality.
The javacardx.framework.tlv package also contains the BERTLV abstract class, and its concrete
subclasses PrimitiveBERTLV and ConstructedBERTLV. These classes encapsulate the BER TLV
functionality.

BERTag304

BERTLV312

The abstract BERTag class encapsulates a BER TLV tag.

The abstract BERTLV class encapsulates a BER TLV structure.

ConstructedBERTag317

The ConstructedBERTag class encapsulates a constructed BER TLV tag.

ConstructedBERTLV320

The ConstructedBERTLV class encapsulates a constructed BER TLV structure.

PrimitiveBERTag327

PrimitiveBERTLV330

The PrimitiveBERTag class encapsulates a primitive BER TLV tag.

The PrimitiveBERTLV class encapsulates a primitive BER TLV structure.

TLVException337

TLVException represents a TLV-related exception.

# Package: javacardx.framework.tlv
+--javacardx.framework.tlv.BERTag

Direct Known Subclasses: ConstructedBERTag317, PrimitiveBERTag327

## public abstract class BERTag

The abstract BERTag class encapsulates a BER TLV tag. The rules on the allowed encoding of the Tag field are
based on the ASN.1 BER encoding rules of ISO/IEC 8825-1:2002.

The BERTag class and the subclasses ConstructedBERTag and PrimitiveBERTag, also provide static
methods to parse or edit a BER Tag structure representation in a byte array.

static byte BER_TAG_CLASS_MASK_APPLICATION305
static byte BER_TAG_CLASS_MASK_CONTEXT_SPECIFIC305
static byte BER_TAG_CLASS_MASK_PRIVATE305
static byte BER_TAG_CLASS_MASK_UNIVERSAL305

static boolean BER_TAG_TYPE_CONSTRUCTED305
static boolean BER_TAG_TYPE_PRIMITIVE305

protected BERTag306()

 boolean equals306(BERTag304 other Tag)

static BERTag304 getInstance306(byte[] bArray, short bOff)

abstract void init306(byte[] bArray, short bOff)

 boolean is Constructed307()

static boolean is Constructed307(byte[] berTagArray, short bOff)

 byte size307()

static byte size308(byte[] berTagArray, short bOff)

 byte tagClass308()

static byte tagClass308(byte[] berTagArray, short bOff)

 short tagNumber309()

static short tagNumber309(byte[] berTagArray, short bOff)
 short to Bytes309(byte[] out Buf, short bOffset)

static short to Bytes310(short tagClass, boolean is Constructed, short
tagNumber, byte[] out Array, short bOff)

static boolean verifyFormat310(byte[] berTagArray, short bOff)

BER_TAG_CLASS_MASK_APPLICATION

public static final byte BER_TAG_CLASS_MASK_APPLICATION

Constant for BER Tag Class Application

BER_TAG_CLASS_MASK_CONTEXT_SPECIFIC

public static final byte BER_TAG_CLASS_MASK_CONTEXT_SPECIFIC

Constant for BER Tag Class Context-Specific

BER_TAG_CLASS_MASK_PRIVATE

public static final byte BER_TAG_CLASS_MASK_PRIVATE

Constant for BER Tag Class Private

BER_TAG_CLASS_MASK_UNIVERSAL

public static final byte BER_TAG_CLASS_MASK_UNIVERSAL

Constant for BER Tag Class Universal

BER_TAG_TYPE_CONSTRUCTED

public static final boolean BER_TAG_TYPE_CONSTRUCTED

Constant for constructed BER Tag type

BER_TAG_TYPE_PRIMITIVE

public static final boolean BER_TAG_TYPE_PRIMITIVE

Constant for primitive BER Tag type

protected BERTag()

Constructor creates an empty BERTLV Tag object capable of encapsulating a BER TLV Tag. All
implementations must support at least 3 byte Tags which can encode tag numbers up to `0x3FFF`.

equals(BERTag304 other Tag)

public boolean equals(BERTag304 other Tag)

Compares this BER Tag with another. Note that this method does not throw exceptions. If the parameter
other Tag is null, the method returns false

Returns: true if the tag data encapsulated are equal, false otherwise

getInstance(byte[] bArray, short bOff)

public static BERTag304 getInstance(byte[] bArray, short bOff)

Create a BERTLV Tag object from the binary representation in the byte array. All implementations must
support tag numbers up to `0x3FFF`. Note that the returned BERTag must be cast to the correct subclass:
PrimitiveBERTag or ConstructedBERTag to access their specialized API.

bOff - the offset within bArray where the tag binary begins

public abstract void init(byte[] bArray, short bOff)

Abstract init method. (Re-)Initialize this BERTag object from the binary representation in the byte array.
All implementations must support tag numbers up to `0x3FFF`.

is Constructed()

bOff - the offset within bArray where the tag binary begins

• TLVException.MALFORMED_TAG if tag representation in the byte array is malformed

is Constructed()

public boolean is Constructed()

Used to query if this BER tag structure is constructed

Returns: true if constructed, false if primitive

is Constructed(byte[] berTagArray, short bOff)

public static boolean is Constructed(byte[] berTagArray, short bOff)

Returns the constructed flag part of the BER Tag from its representation in the specified byte array

Returns: true if constructed, false if primitive

size()

public byte size()

Returns the byte size required to represent this tag structure

Returns: size of BER Tag in bytes

• TLVException.TAG_SIZE_GREATER_THAN_127 if the size of the BER Tag is > 127.

size(byte[] berTagArray, short bOff)

size(byte[] berTagArray, short bOff)

public static byte size(byte[] berTagArray, short bOff)

Returns the byte size required to represent the BER Tag from its representation in the specified byte array

berTagArray - input byte array containing the BER Tag representation

Returns: size of BER Tag in bytes

• TLVException.ILLEGAL_SIZE if the size of the BER Tag is greater than the maximum Tag

size supported

• TLVException.TAG_SIZE_GREATER_THAN_127 if the size of the BER Tag is > 127.

• TLVException.MALFORMED_TAG if tag representation in the byte array is malformed

tagClass()

public byte tagClass()

Returns the tag class part of this BER Tag structure

Returns: the BER Tag class. One of the BER_TAG_CLASS_MASK_*.. constants defined above. See

BER_TAG_CLASS_MASK_APPLICATION305.

tagClass(byte[] berTagArray, short bOff)

public static byte tagClass(byte[] berTagArray, short bOff)

Returns the tag class part of the BER Tag from its representation in the specified byte array

Returns: the BER Tag class. One of the BER_TAG_CLASS_MASK_*.. constants defined above. See

BER_TAG_CLASS_MASK_APPLICATION305.

tagNumber()

tagNumber()

public short tagNumber()

Returns the tag number part of this BER Tag structure

Returns: the BER Tag tag number

• TLVException.TAG_NUMBER_GREATER_THAN_32767 if the tag number is > 32767.

tagNumber(byte[] berTagArray, short bOff)

public static short tagNumber(byte[] berTagArray, short bOff)

Returns the tag number part of the BER Tag from its representation in the specified byte array

Returns: the BER Tag tag number

• TLVException.ILLEGAL_SIZE if the size of the BER Tag is greater than the maximum Tag

size supported

• TLVException.TAG_NUMBER_GREATER_THAN_32767 if the tag number is > 32767.

to Bytes(byte[] out Buf, short bOffset)

public short to Bytes(byte[] out Buf, short bOffset)

Writes the representation of this BER tag structure to the byte array

out Buf - the byteArray where the BER tag is written

bOffset - offset within out Buf where BER tag value starts

Returns: size of BER Tag in bytes

to Bytes(short tagClass, boolean is Constructed, short tagNumber, byte[] out Array, short bOff)

NullPointerException23 - if out Buf is null

to Bytes(short tagClass, boolean is Constructed, short tagNumber, byte[] out Array, short bOff)

public static short to Bytes(short tagClass, boolean is Constructed, short tagNumber,

byte[] out Array, short bOff)

Writes the BER Tag bytes representing the specified tag class, constructed flag and the tag number as a
BER Tag representation in the specified byte array

tagClass - encodes the tag class. Valid codes are the BER_TAG_CLASS_MASK_* constants
defined above. See BER_TAG_CLASS_MASK_APPLICATION305.
is Constructed - true if the tag is constructed, false if primitive

tagNumber - is the tag number.

out Array - output byte array

Returns: size of BER Tag output bytes

NullPointerException23 - if out Array is null
• TLVException.ILLEGAL_SIZE if the tag size is larger than the supported maximum size or

32767

• TLVException.INVALID_PARAM if tagClass parameter is invalid or if the tagNumber

parameter is negative

verifyFormat(byte[] berTagArray, short bOff)

public static boolean verifyFormat(byte[] berTagArray, short bOff)

Checks if the input data is a well-formed BER Tag representation

Returns: true if input data is a well formed BER Tag structure of tag size equal to or less than the

supported maximum size, false otherwise

verifyFormat(byte[] berTagArray, short bOff)

+--javacardx.framework.tlv.BERTLV

Direct Known Subclasses: ConstructedBERTLV320, PrimitiveBERTLV330

## public abstract class BERTLV

The abstract BERTLV class encapsulates a BER TLV structure. The rules on the allowed encoding of the Tag,
length and value fields are based on the ASN.1 BER encoding rules ISO/IEC 8825-1:2002.

The BERTLV class and the subclasses - ConstructedBERTLV and PrimitiveBERTLV only support
encoding of the length(L) octets in definite form. These classes do not provide support for the encoding rules of
the contents octets of the value(V) field as described in ISO/IEC 8825-1:2002.
The BERTLV class and the subclasses - ConstructedBERTLV and PrimitiveBERTLV also provide static
methods to parse/edit a TLV structure representation in a byte array.

protected BERTLV313()

static BERTLV312 getInstance313(byte[] bArray, short bOff, short bLen)

 short getLength313()

static short getLength314(byte[] berTLVArray, short bOff)

BERTag304 getTag314()

static short getTag314(byte[] berTLVArray, short bTLVOff, byte[]

berTagArray, short bTagOff)

abstract short init315(byte[] bArray, short bOff, short bLen)

 short size315()
 short to Bytes316(byte[] out Buf, short bOff)

static boolean verifyFormat316(byte[] berTlvArray, short bOff, short bLen)

protected BERTLV()

Constructor creates an empty BERTLV object capable of encapsulating a BER TLV structure.

getInstance(byte[] bArray, short bOff, short bLen)

public static BERTLV312 getInstance(byte[] bArray, short bOff, short bLen)

Creates the BERTLV using the input binary data. The resulting BER TLV object may be a primitive or a
constructed TLV object. The object must be cast to the correct sub-class: ConstructedBERTLV or
PrimitiveBERTLV to access the specialized API. The init( byte[] bArray, short bOff,
short bLen ) methods of the appropriate BERTLV classes will be used to initialize the created TLV
object.

bOff - offset within byte array containing the tlv data

• TLVException.ILLEGAL_SIZE if the TLV structure requested is larger than the supported

• TLVException.MALFORMED_TLV if the input data is not a well-formed BER TLV.

public short getLength()

Returns the value of this TLV object’s Length component

getLength(byte[] berTLVArray, short bOff)

• TLVException.TLV_LENGTH_GREATER_THAN_32767 if the value of the Length component

is > 32767.

getLength(byte[] berTLVArray, short bOff)

public static short getLength(byte[] berTLVArray, short bOff)

Returns the value of the TLV Structure’s Length component in the specified input byte array

bOff - offset within byte array containing the tlv data

Returns: the length value in the TLV representation in the specified byte array

NullPointerException23 - if berTLVArray
• TLVException.TLV_LENGTH_GREATER_THAN_32767 if the length element(L) > 32767.

• TLVException.MALFORMED_TLV if the input data is not a well-formed BER TLV.

getTag()

public BERTag304 getTag()

Returns this value of the TLV object’s Tag component

Returns: the Tag for this BERTLV object

getTag(byte[] berTLVArray, short bTLVOff, byte[] berTagArray, short bTagOff)

public static short getTag(byte[] berTLVArray, short bTLVOff, byte[] berTagArray, short

bTagOff)

Copies the tag component in the TLV representation in the specified input byte array to the specified output
byte array

bTLVOff - offset within byte array containing the tlv data

berTagArray - output Tag byte array

bTagOff - offset within byte array where output begins

Returns: the size of the output BER Tag

ArrayIndexOutOfBoundsException13 - if accessing the input or output array would cause
access of data outside array bounds, or if either array offset parameter is negative

NullPointerException23 - if either berTLVArray or berTagArray is null
• TLVException.ILLEGAL_SIZE if the size of the Tag component is > 32767.

• TLVException.MALFORMED_TLV if the input data is not a well-formed BER TLV.

public abstract short init(byte[] bArray, short bOff, short bLen)

Abstract init method. (Re-)Initializes this BERTLV using the input byte data.

If this is an empty TLV object the initial capacity of this BERTLV is set based on the size of the input
TLV data structure.

bOff - offset within byte array containing the TLV data

• TLVException.MALFORMED_TLV if the input data is not a well-formed BER TLV or the input
data represents a primitive BER TLV structure and this is a ConstructedBERTLV object or the
input data represents a constructed BER TLV structure and this is a PrimiitveBERTLV object.

size()

public short size()

Returns the number of bytes required to represent this TLV structure

Returns: the byte length of the TLV

to Bytes(byte[] out Buf, short bOff)

• TLVException.TLV_SIZE_GREATER_THAN_32767 if the size of TLV structure is > 32767.

to Bytes(byte[] out Buf, short bOff)

public short to Bytes(byte[] out Buf, short bOff)

Writes this TLV structure to the specified byte array.

out Buf - output byte array

bOff - offset within byte array output data begins

Returns: the byte length written to the output array

NullPointerException23 - if out Buf is null
• TLVException.TLV_SIZE_GREATER_THAN_32767 if the size of the BER TLV is > 32767.

verifyFormat(byte[] berTlvArray, short bOff, short bLen)

public static boolean verifyFormat(byte[] berTlvArray, short bOff, short bLen)

Checks if the input data is a well-formed BER TLV representation.

• If bOff+bLen is greater than berTlvArray.length, the length of the berTlvArray array, an

berTlvArray - input byte array

bLen - byte length of input BER TLV data

Returns: true if input data is a well formed BER TLV structure, false otherwise

NullPointerException23 - if berTlvArray is null

+--BERTag304

+--javacardx.framework.tlv.ConstructedBERTag

## public final class ConstructedBERTag extends BERTag304

The ConstructedBERTag class encapsulates a constructed BER TLV tag. The rules on the allowed
encoding of the Tag field is based on the ASN.1 BER encoding rules of ISO/IEC 8825-1:2002.

The BERTag class and the subclasses ConstructedBERTag and PrimitiveBERTag, also provide static
methods to parse or edit a BER Tag structure representation in a byte array.

ConstructedBERTag318()

 void init318(byte[] bArray, short bOff)
 void init318(byte tagClass, short tagNumber)

Fields inherited from class BERTag304

BER_TAG_CLASS_MASK_APPLICATION305, BER_TAG_CLASS_MASK_CONTEXT_SPECIFIC305,
BER_TAG_CLASS_MASK_PRIVATE305, BER_TAG_CLASS_MASK_UNIVERSAL305,
BER_TAG_TYPE_CONSTRUCTED305, BER_TAG_TYPE_PRIMITIVE305

Methods inherited from class BERTag304

equals(BERTag)306, getInstance(byte[], short)306, is Constructed()307,
is Constructed(byte[], short)307, size()307, size(byte[], short)308, tagClass()308,
tagClass(byte[], short)308, tagNumber()309, tagNumber(byte[], short)309,
to Bytes(byte[], short)309, to Bytes(short, boolean, short, byte[], short)310,
verifyFormat(byte[], short)310

public ConstructedBERTag()

Constructor creates an empty constructed BERTLV Tag object capable of encapsulating a constructed BER
TLV Tag. All implementations must support at least 3 byte Tags which can encode tag numbers up to
`0x3FFF`.

init(byte tagClass, short tagNumber)

public void init(byte tagClass, short tagNumber)

(Re-)Initialize this ConstructedBERTag object with the specified tag class, and tag number. All

tagClass - encodes the tag class. Valid codes listed in BER_TAG_CLASS_.. constants.

tagNumber - is the tag number.

• TLVException.INVALID_PARAM if tag class parameter is invalid or if the tag number

parameter is negative.

See Also: BERTag304

public void init(byte[] bArray, short bOff)

(Re-)Initialize this ConstructedBERTag object from the binary representation in the byte array. All

Overrides: init306 in class BERTag304

bOff - the offset within bArray where the tag binary begins

• TLVException.MALFORMED_TAG if tag representation in the byte array is malformed or is a

primitive array tag

+--BERTLV312

+--javacardx.framework.tlv.ConstructedBERTLV

## public final class ConstructedBERTLV extends BERTLV312

The ConstructedBERTLV class encapsulates a constructed BER TLV structure. It extends the generic BER
TLV class. The rules on the allowed encoding of the Tag, length and value fields is based on the ASN.1 BER
encoding rules ISO/IEC 8825-1:2002.

The ConstructedBERTLV class only supports encoding of the length(L) octets in definite form. The
value(V) field which encodes the contents octets are merely viewed as a set of other BERTLVs.
Every ConstructedBERTLV has a capacity which represents the size of the allocated internal data structures
to reference all the contained BER TLV objects. As long as the number of contained BER TLV objects of the
ConstructedBERTLV does not exceed the capacity, it is not necessary to allocate new internal data. If the
internal buffer overflows, and the implementation supports automatic expansion which might require new data
allocation and possibly old data/object deletion, it is automatically made larger. Otherwise a TLVException is
thrown.
The BERTLV class and the subclasses ConstructedBERTLV and PrimitiveBERTLV, also provide static
methods to parse or edit a TLV structure representation in a byte array.

ConstructedBERTLV321(short numTLVs)

 short append321(BERTLV312 aTLV)

static short append322(byte[] berTLVInArray, short bTLVInOff, byte[]

berTLVOutArray, short bTLVOutOff)

 short delete322(BERTLV312 aTLV, short occurrenceNum)

BERTLV312 find323(BERTag304 tag)

static short find323(byte[] berTLVArray, short bTLVOff, byte[] berTagArray,

short bTagOff)

BERTLV312 findNext323(BERTag304 tag, BERTLV312 aTLV, short occurrenceNum)

static short findNext324(byte[] berTLVArray, short bTLVOff, short

startOffset, byte[] berTagArray, short bTagOff)

 short init324(byte[] bArray, short bOff, short bLen)
 short init325(ConstructedBERTag317 tag, BERTLV312 aTLV)

 short init326(ConstructedBERTag317 tag, byte[] vArray, short vOff,

short vLen)

Methods inherited from class BERTLV312

getInstance(byte[], short, short)313, getLength()313, getLength(byte[], short)314,
getTag()314, getTag(byte[], short, byte[], short)314, size()315, to Bytes(byte[],
short)316, verifyFormat(byte[], short, short)316

ConstructedBERTLV(short numTLVs)

public ConstructedBERTLV(short numTLVs)

Constructor creates an empty ConstructedBERTLV object capable of encapsulating a
ConstructedBERTLV structure.

The initial capacity is specified by the numTLVs argument.

numTLVs - is the number of contained TLVs to allocate

• TLVException.INVALID_PARAM if numTLVs parameter is negative or larger than the

maximum capacity supported by the implementation.

append(BERTLV312 aTLV)

public short append(BERTLV312 aTLV)

Append the specified TLV to the end of ConstructedBERTLV. Note that a reference to the BER TLV
object parameter is retained by this object. A change in the BER TLV object contents affects this TLV
instance.

aTLV - a BER TLV object

append(byte[] berTLVInArray, short bTLVInOff, byte[] berTLVOutArray, short bTLVOutOff)

NullPointerException23 - if aTLV is null

• TLVException.INVALID_PARAM if aTLV is this or this TLV object is contained in any of

the constructed TLV objects in the hierarchy of the aTLV object.

append(byte[] berTLVInArray, short bTLVInOff, byte[] berTLVOutArray, short bTLVOutOff)

public static short append(byte[] berTLVInArray, short bTLVInOff, byte[] berTLVOutArray,

short bTLVOutOff)

Append the TLV representation in the specified byte array to the constructed BER tlv representation in the
specified output byte array.

berTLVInArray - input byte array

bTLVInOff - offset within byte array containing the tlv data

berTLVOutArray - output TLV byte array

bTLVOutOff - offset within byte array where output begins

Returns: the size of the resulting output TLV

ArrayIndexOutOfBoundsException13 - if accessing the input or output array would cause
access of data outside array bounds, or if either array offset parameter is negative

NullPointerException23 - if either berTLVInArray or berTLVOutArray is null
• TLVException.MALFORMED_TLV if the TLV representation in the input byte array is not a well-

formed constructed BER TLV.

delete(BERTLV312 aTLV, short occurrenceNum)

public short delete(BERTLV312 aTLV, short occurrenceNum)

Delete the specified occurrence of the specified BER TLV from this ConstructedBERTLV. The
internal reference at the specified occurrence to the specified BER TLV object is removed.

aTLV - the BER TLV object to delete from this

occurrenceNum - specifies which occurrence of aTLV within this BER TLV to use

NullPointerException23 - if aTLV is null
• TLVException.INVALID_PARAM if the specified BER TLV object parameter is not an element

find(BERTag304 tag)

of this or occurs less than occurrenceNum times in this or occurrenceNum is 0 or
negative.

find(BERTag304 tag)

public BERTLV312 find(BERTag304 tag)

Find the contained BERTLV within this ConstructedBERTLV object that matches the specified BER
Tag. If the tag parameter is null, the first contained BER TLV object is returned.

tag - the BERTag to be found

Returns: TLV object matching the indicated tag or null if none found.

find(byte[] berTLVArray, short bTLVOff, byte[] berTagArray, short bTagOff)

public static short find(byte[] berTLVArray, short bTLVOff, byte[] berTagArray, short

bTagOff)

Find the offset of the contained TLV representation at the top level within the TLV structure representation
in the specified byte array that matches the specified tag representation in the specified byte array If the tag
array parameter is null, the offset of the first contained TLV is returned.

bTLVOff - offset within byte array containing the tlv data

berTagArray - byte array containing the Tag to be searched

bTagOff - offset within berTagArray byte array where tag data begins

Returns: offset into berTLVArray where the indicated tag was found or -1 if none found.

ArrayIndexOutOfBoundsException13 - if accessing the input arrays would cause access of
data outside array bounds, or if either array offset parameter is negative

NullPointerException23 - if berTLVArray is null
• TLVException.MALFORMED_TLV if the TLV representation in the specified byte array is not a

well-formed constructed BER TLV structure.

• TLVException.MALFORMED_TAG if tag representation in the specified byte array is is not a

well-formed BER Tag structure.

findNext(BERTag304 tag, BERTLV312 aTLV, short occurrenceNum)

public BERTLV312 findNext(BERTag304 tag, BERTLV312 aTLV, short occurrenceNum)

Find the next contained BERTLV within this ConstructedBERTLV object that matches the specified
BER Tag. The search must be started from the TLV position following the specified occurrence of the
specified BER TLV object parameter. If the tag parameter is null, the next contained BER TLV object is
returned.

tag - the BERTag to be found

findNext(byte[] berTLVArray, short bTLVOff, short startOffset, byte[] berTagArray, short bTagOff)

aTLV - tlv object contained within this BER TLV following which the search begins

occurrenceNum - specifies which occurrence of aTLV within this BER TLV to use

Returns: TLV object matching the indicated tag or null if none found.

NullPointerException23 - if aTLV is null
• TLVException.INVALID_PARAM if the specified BER TLV object parameter is not an element

of this or occurs less than occurrenceNum times in this or if occurrenceNum is 0 or
negative.

findNext(byte[] berTLVArray, short bTLVOff, short startOffset, byte[] berTagArray, short bTagOff)

public static short findNext(byte[] berTLVArray, short bTLVOff, short startOffset, byte[]

berTagArray, short bTagOff)

Find the offset of the next contained TLV representation at the top level within the TLV structure
representation in the specified byte array that matches the specified tag representation in the specified byte
array. The search must be started from the TLV position following the specified startOffset parameter
where a contained TLV exists at the top level. If the tag array parameter - berTagArray - is null, the
offset of the next contained TLV representation at the top level is returned.

bTLVOff - offset within byte array containing the TLV data

startOffset - offset within the input berTLVArray to begin the search

berTagArray - byte array containing the Tag to be searched

bTagOff - offset within berTagArray byte array where tag data begins

Returns: offset into berTLVArray where the indicated tag was found or -1 if none found.

ArrayIndexOutOfBoundsException13 - if accessing the input arrays would cause access of
data outside array bounds, or if any of the array offset parameters is negative

NullPointerException23 - if berTLVArray is null
• TLVException.MALFORMED_TLV if the TLV representation in the specified byte array is not a

well-formed constructed BER TLV structure.

• TLVException.MALFORMED_TAG if the tag representation in the specified byte array is not a

well-formed BER Tag structure.

• TLVException.INVALID_PARAM if the berTLVArray array does not contain a top level

contained TLV element at the specified startOffset offset.

public short init(byte[] bArray, short bOff, short bLen)

(Re-)Initializes this ConstructedBERTLV using the input byte data.

init(ConstructedBERTag317 tag, BERTLV312 aTLV)

If this ConstructedBERTLV is not empty, internal references to the previously contained BER TLV
objects is removed.

Each contained BERTLV is constructed and initialized using this init method. The initial capacity of each of
the contained ConstructedBERTLV objects is set to the number of TLVs contained at the top level of
that TLV structure in the byte array.

Overrides: init315 in class BERTLV312

bOff - offset within byte array containing the tlv data

• TLVException.ILLEGAL_SIZE if the required capacity is not available and the implementation

does not support automatic expansion.

• TLVException.MALFORMED_TLV if the input data is not a well-formed constructed BER TLV

structure.

init(ConstructedBERTag317 tag, BERTLV312 aTLV)

public short init(ConstructedBERTag317 tag, BERTLV312 aTLV)

(Re-)Initializes this ConstructedBERTLV object with the input tag and TLV parameter. Note that a
reference to the BER Tag object parameter is retained by this object. If the input BER Tag object is
modified, the TLV structure encapsulated by this TLV instance is also modified. Similarly, a reference to
the BER TLV object parameter is also retained by this object. If the input BER TLV object is modified,
the TLV structure encapsulated by this TLV instance is also modified.

tag - a BERTag object

aTLV - to use to initialize as the value of this TLV

NullPointerException23 - if either tag or aTLV is null

implementation does not support automatic expansion

init(ConstructedBERTag317 tag, byte[] vArray, short vOff, short vLen)

• TLVException.INVALID_PARAM if aTLV is this or this TLV object is contained in any of

the constructed TLV objects in the hierarchy of the aTLV object.

init(ConstructedBERTag317 tag, byte[] vArray, short vOff, short vLen)

public short init(ConstructedBERTag317 tag, byte[] vArray, short vOff, short vLen)

(Re-)Initializes this ConstructedBERTLV object with the input tag and specified data as value of the
object. Note that a reference to the BER Tag object is retained by this object. If the input BER Tag object
is modified, the TLV structure encapsulated by this TLV instance is also modified.

Each contained BERTLV is constructed and initialized using this init method. The initial capacity of each of
the contained ConstructedBERTLV objects is set to the number of TLVs contained at the top level of
that TLV structure in the byte array.

tag - a BERTag object

vArray - the byte array containing vLen bytes of TLV Value

vLen - byte length of the value data in vArray

NullPointerException23 - if either tag or vArray is null
• TLVException.INSUFFICIENT_STORAGE or if the required capacity is not available and the

+--BERTag304

+--javacardx.framework.tlv.PrimitiveBERTag

## public final class PrimitiveBERTag extends BERTag304

The PrimitiveBERTag class encapsulates a primitive BER TLV tag. The rules on the allowed encoding of
the Tag field is based on the ASN.1 BER encoding rules of ISO/IEC 8825-1:2002.

The BERTag class and the subclasses ConstructedBERTag and PrimitiveBERTag, also provide static
methods to parse or edit a BER Tag structure representation in a byte array.

PrimitiveBERTag328()

 void init328(byte[] bArray, short bOff)
 void init328(byte tagClass, short tagNumber)

Fields inherited from class BERTag304

BER_TAG_CLASS_MASK_APPLICATION305, BER_TAG_CLASS_MASK_CONTEXT_SPECIFIC305,
BER_TAG_CLASS_MASK_PRIVATE305, BER_TAG_CLASS_MASK_UNIVERSAL305,
BER_TAG_TYPE_CONSTRUCTED305, BER_TAG_TYPE_PRIMITIVE305

Methods inherited from class BERTag304

equals(BERTag)306, getInstance(byte[], short)306, is Constructed()307,
is Constructed(byte[], short)307, size()307, size(byte[], short)308, tagClass()308,
tagClass(byte[], short)308, tagNumber()309, tagNumber(byte[], short)309,
to Bytes(byte[], short)309, to Bytes(short, boolean, short, byte[], short)310,
verifyFormat(byte[], short)310

public PrimitiveBERTag()

Constructor creates an empty PrimitiveBERTag object capable of encapsulating a primitive BER TLV
Tag. All implementations must support at least 3 byte Tags which can encode tag numbers up to `0x3FFF`.

init(byte tagClass, short tagNumber)

public void init(byte tagClass, short tagNumber)

(Re-)Initialize this PrimitiveBERTag object with the specified tag class, and tag number. All

tagClass - encodes the tag class. Valid codes listed in BERTAG_CLASS_* constants.

tagNumber - is the tag number.

• TLVException.INVALID_PARAM if tag class parameter is invalid or if the tag number

parameter is negative.

See Also: BERTag304

public void init(byte[] bArray, short bOff)

(Re-)Initialize this PrimitiveBERTLV Tag object from the binary representation in the byte array. All

Overrides: init306 in class BERTag304

bOff - the offset within bArray where the tag binary value begins

• TLVException.ILLEGAL_SIZE if the tag number is larger than the supported maximum size

• TLVException.MALFORMED_TAG if tag representation in the byte array is malformed or is a

constructed array tag

+--BERTLV312

+--javacardx.framework.tlv.PrimitiveBERTLV

## public class PrimitiveBERTLV extends BERTLV312

The PrimitiveBERTLV class encapsulates a primitive BER TLV structure. It extends the generic BERTLV
class. The rules on the allowed encoding of the Tag, length and value fields is based on the ASN.1 BER
encoding rules ISO/IEC 8825-1:2002.

The PrimitiveBERTLV class only supports encoding of the length(L) octets in definite form. The value(V)
field which encodes the contents octets are merely viewed as a series of bytes.
Every PrimitiveBERTLV has a capacity which represents the allocated internal buffer to represent the Value
of this TLV object. As long as the number of bytes required to represent the Value of the TLV object does not
exceed  the capacity, it is not necessary to allocate additional internal buffer space. If the internal buffer
overflows, and the implementation supports automatic expansion which might require new data allocation and
possibly old data/object deletion, it is automatically made larger. Otherwise a TLVException is thrown.
The BERTLV class and the subclasses ConstructedBERTLV and PrimitiveBERTLV, also provide static
methods to parse or edit a TLV structure representation in a byte array.

PrimitiveBERTLV331(short numValueBytes)

static short appendValue332(byte[] berTLVArray, short bTLVOff, byte[]

vArray, short vOff, short vLen)

 short appendValue331(byte[] vArray, short vOff, short vLen)
 short getValue332(byte[] tlvValue, short tOff)

static short getValueOffset333(byte[] berTLVArray, short bTLVOff)
 short init333(byte[] bArray, short bOff, short bLen)
 short init334(PrimitiveBERTag327 tag, byte[] vArray, short vOff,

short vLen)

 short replaceValue335(byte[] vArray, short vOff, short vLen)
static short to Bytes335(byte[] berTagArray, short berTagOff, byte[]

valueArray, short vOff, short vLen, byte[] out Buf, short bOff)

Methods inherited from class BERTLV312

getInstance(byte[], short, short)313, getLength()313, getLength(byte[], short)314,
getTag()314, getTag(byte[], short, byte[], short)314, size()315, to Bytes(byte[],
short)316, verifyFormat(byte[], short, short)316

PrimitiveBERTLV(short numValueBytes)

public PrimitiveBERTLV(short numValueBytes)

Constructor creates an empty PrimitiveBERTLV object capable of encapsulating a Primitive BER TLV
structure.

The initial capacity is specified by the numValueBytes argument.

numValueBytes - is the number of Value bytes to allocate

• TLVException.INVALID_PARAM if numValueBytes parameter is negative or larger than the

maximum capacity supported by the implementation.

appendValue(byte[] vArray, short vOff, short vLen)

public short appendValue(byte[] vArray, short vOff, short vLen)

Appends the specified data to the end of this Primitive BER TLV object.

vArray - the byte array containing length bytes of TLV value

vLen - the byte length of the value in the input vArray

Returns: the resulting size of this if represented in bytes

appendValue(byte[] berTLVArray, short bTLVOff, byte[] vArray, short vOff, short vLen)

data outside array bounds, or if the array offset or length parameter is negative

NullPointerException23 - if vArray is null

implementation does not support automatic expansion

• TLVException.EMPTY_TLV if this PrimitiveBERTLV object is empty.

appendValue(byte[] berTLVArray, short bTLVOff, byte[] vArray, short vOff, short vLen)

public static short appendValue(byte[] berTLVArray, short bTLVOff, byte[] vArray, short

vOff, short vLen)

Appends the specified data to the end of the Primitive TLV representation in the specified byte array. Note
that this method is only applicable to a primitive TLV representation, otherwise an exception is thrown.

bTLVOff - offset within byte array containing the TLV data

vArray - the byte array containing value to be appended

vOff - offset within the vArray byte array where the data begins

vLen - the byte length of the value in the input vArray

Returns: the resulting size of this if represented in bytes

ArrayIndexOutOfBoundsException13 - if accessing the input arrays would cause access of
data outside array bounds, or if any of the array offset or array length parameters is negative

NullPointerException23 - if berTLVArray or vArray is null
• TLVException.TLV_SIZE_GREATER_THAN_32767 if the size of the resulting Primitive

BER TLV is > 32767.

• TLVException.MALFORMED_TLV if the TLV representation in the input byte array is not a well-

formed primitive BER TLV structure

getValue(byte[] tlvValue, short tOff)

public short getValue(byte[] tlvValue, short tOff)

Writes the value (V) part of this Primitive BER TLV object into the output buffer. Returns the length of
data written to tlvValue output array

getValueOffset(byte[] berTLVArray, short bTLVOff)

tlvValue - the output byte array

tOff - offset within the tlvValue byte array where output data begins

Returns: the byte length of data written to tlvValue output array

NullPointerException23 - if tlvValue is null
• TLVException.TLV_SIZE_GREATER_THAN_32767 if the size of the Primitive BER TLV is

> 32767

• TLVException.EMPTY_TLV if this PrimitiveBERTLV object is empty.

getValueOffset(byte[] berTLVArray, short bTLVOff)

public static short getValueOffset(byte[] berTLVArray, short bTLVOff)

Returns the offset into the specified input byte array of the value (V) part of the BER TLV structure
representation in the input array.

bTLVOff - offset within byte array containing the TLV data

Returns: the offset into the specified input byte array of the value (V) part

NullPointerException23 - if tlvValue or berTLVArray is null
• TLVException.TLV_SIZE_GREATER_THAN_32767 if the size of the Primitive BER TLV is

> 32767.

• TLVException.MALFORMED_TLV if the TLV representation in the input byte array is not a well-

formed primitive BER TLV structure.

public short init(byte[] bArray, short bOff, short bLen)

(Re-)Initializes this PrimitiveBERTLV using the input byte data.

If this primitive TLV object is empty, the initial capacity of this PrimitiveBERTLV is set to the byte
length of the Value represented in the primitive TLV structure of the input byte array.

init(PrimitiveBERTag327 tag, byte[] vArray, short vOff, short vLen)

Overrides: init315 in class BERTLV312

bOff - offset within byte array containing the TLV data

• TLVException.MALFORMED_TLV if the input data is not a well-formed primitive BER TLV

structure.

init(PrimitiveBERTag327 tag, byte[] vArray, short vOff, short vLen)

public short init(PrimitiveBERTag327 tag, byte[] vArray, short vOff, short vLen)

(Re-)Initializes this PrimitiveBERTLV object with the input tag, length and data. Note that a
reference to the BER Tag object is retained by this object. A change in the BER Tag object contents
affects this TLV instance.

If this primitive TLV object is empty, the initial capacity of this PrimitiveBERTLV is set to the
value of the vLen argument.

tag - a BERTag object

vArray - the byte array containing length bytes of TLV value

vLen - byte length of the value data in vArray

NullPointerException23 - if either tag or vArray parameter is null

replaceValue(byte[] vArray, short vOff, short vLen)

replaceValue(byte[] vArray, short vOff, short vLen)

public short replaceValue(byte[] vArray, short vOff, short vLen)

Replaces the specified data in place of the current value of this Primitive BER TLV object.

vArray - the byte array containing length bytes of TLV value

vLen - the byte length of the value in the input vArray

Returns: the resulting size of this if represented in bytes

data outside array bounds, or if the array offset or length parameter is negative

NullPointerException23 - if vArray is null

implementation does not support automatic expansion

• TLVException.EMPTY_TLV if this PrimitiveBERTLV object is empty.

to Bytes(byte[] berTagArray, short berTagOff, byte[] valueArray, short vOff, short vLen, byte[]

out Buf, short bOff)

public static short to Bytes(byte[] berTagArray, short berTagOff, byte[] valueArray, short

vOff, short vLen, byte[] out Buf, short bOff)

Writes a primitive TLV representation to the specified byte array using as input a Primitive BER tag
representation in a byte array and a value representation in another byte array.

• If vOff+vLen is greater than valueArray.length, the length of the valueArray array, an

berTagOff - offset within byte array containing first byte of tag

valueArray - input byte array containing primitive value

vOff - offset within byte array containing the first byte of value

vLen - length in bytes of the value component of the TLV

out Buf - output byte array

bOff - offset within byte array output data begins

Returns: the byte length written to the output array

to Bytes(byte[] berTagArray, short berTagOff, byte[] valueArray, short vOff, short vLen, byte[] out Buf, short bOff)

ArrayIndexOutOfBoundsException13 - if accessing the input or output arrays would cause
access of data outside array bounds, or if any of the array offset or array length parameters is negative

NullPointerException23 - if berTagArray or valueArray or out Buf is null
• TLVException.TLV_SIZE_GREATER_THAN_32767 if the size of the resulting Primitive

BER TLV is > 32767.

• TLVException.MALFORMED_TAG if the tag representation in the byte array is not a well-formed

constructed array tag.

+--javacardx.framework.tlv.TLVException

## public class TLVException extends CardRuntimeException72

TLVException represents a TLV-related exception.

The API classes throw Java Card runtime environment-owned instances of TLVException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables, instance variables, or array components.

static short EMPTY_TAG338
static short EMPTY_TLV338
static short ILLEGAL_SIZE338
static short INSUFFICIENT_STORAGE338
static short INVALID_PARAM338
static short MALFORMED_TAG338
static short MALFORMED_TLV338
static short TAG_NUMBER_GREATER_THAN_32767338
static short TAG_SIZE_GREATER_THAN_127339
static short TLV_LENGTH_GREATER_THAN_32767339
static short TLV_SIZE_GREATER_THAN_32767339

TLVException339(short reason)

static void throwIt339(short reason)

EMPTY_TAG

public static final short EMPTY_TAG

This reason code is used to indicate that the Tag object is empty

EMPTY_TLV

public static final short EMPTY_TLV

This reason code is used to indicate that the TLV object is empty

ILLEGAL_SIZE

public static final short ILLEGAL_SIZE

This reason code is used to indicate that the size of a TLV or Tag representation in the input parameter is
greater than the supported size or will result in in a TLV structure of greater than supported size

INSUFFICIENT_STORAGE

public static final short INSUFFICIENT_STORAGE

This reason code is used to indicate that the configured storage capacity of the object will be exceeded

INVALID_PARAM

public static final short INVALID_PARAM

This reason code is used to indicate that one or more input parameters is invalid.

MALFORMED_TAG

public static final short MALFORMED_TAG

This reason code is used to indicate that the tag representation is not a well-formed BER Tag

MALFORMED_TLV

public static final short MALFORMED_TLV

This reason code is used to indicate that the TLV representation is not a well-formed BER TLV

TAG_NUMBER_GREATER_THAN_32767

public static final short TAG_NUMBER_GREATER_THAN_32767

TAG_SIZE_GREATER_THAN_127

This reason code is used to indicate that the tag number value greater than 32767

TAG_SIZE_GREATER_THAN_127

public static final short TAG_SIZE_GREATER_THAN_127

This reason code is used to indicate that the size of the tag representation is greater than 127 bytes

TLV_LENGTH_GREATER_THAN_32767

public static final short TLV_LENGTH_GREATER_THAN_32767

This reason code is used to indicate that the Length component value in the TLV is greater than 32767

TLV_SIZE_GREATER_THAN_32767

public static final short TLV_SIZE_GREATER_THAN_32767

This reason code is used to indicate that the TLV requires more that 32767 bytes to represent

TLVException(short reason)

public TLVException(short reason)

Constructs a TLVException with the specified reason. To conserve on resources use throwIt() to use
the Java Card runtime environment-owned instance of this class.

Throws the Java Card runtime environment-owned instance of TLVException with the specified reason.

temporary objects cannot be stored in class variables or instance variables or array components. See

TLVException337 - always

Extension package that contains common utility functions for manipulating arrays of primitive components -
byte, short or int. If the int primitive type is supported by the platform, the intx sub-package must be
included.

The javacardx.framework.util package contains the ArrayLogic class. The ArrayLogic class
provides methods for functionality similar to that of the javacard.framework.Util class but with
generic Object component equivalents.

ArrayLogic342

The ArrayLogic class contains common utility functions for manipulating arrays of
primitive components - byte, short or int.

UtilException349

UtilException represents a util related exception.

# Package: javacardx.framework.util
+--javacardx.framework.util.ArrayLogic

## public final class ArrayLogic

The ArrayLogic class contains common utility functions for manipulating arrays of primitive components -
byte, short or int. Some of the methods may be implemented as native functions for performance reasons. All
the methods in ArrayLogic class are static methods.

Some methods of ArrayLogic, namely arrayCopyRepack(), arrayCopyRepackNonAtomic()
and arrayFillGenericNonAtomic(), refer to the persistence of array objects. The term persistent
means that arrays and their values persist from one CAD session to the next, indefinitely. The JCSystem class
is used to control the persistence and transience of objects.

See Also: javacard.framework.JCSystem81

static byte arrayCompareGeneric343(Object25 src, short srcOff, Object25

dest, short destOff, short length)

static short arrayCopyRepack344(Object25 src, short srcOff, short srcLen,

Object25 dest, short destOff)

static short arrayCopyRepackNonAtomic345(Object25 src, short srcOff, short

srcLen, Object25 dest, short destOff)

static short arrayFillGenericNonAtomic347(Object25 the Array, short off,
short len, Object25 valArray, short valOff)
static short arrayFindGeneric348(Object25 the Array, short off, byte[]

valArray, short valOff)

arrayCompareGeneric(Object25 src, short srcOff, Object25 dest, short destOff, short length)

arrayCompareGeneric(Object25 src, short srcOff, Object25 dest, short destOff, short length)

public static final byte arrayCompareGeneric(Object25 src, short srcOff, Object25 dest,

short destOff, short length)

Compares an array from the specified source array, beginning at the specified position, with the specified
position of the destination array from left to right. Note that this method may be used to compare any two
arrays of the same primitive component type - byte, short or int. Returns the ternary result of the
comparison :

less than(-1), equal(0) or greater than(1).

src - source array object

srcOff - offset within source array to start compare

dest - destination array object

destOff - offset within destination array to start compare

length - length to be compared

• 0 if identical

• -1 if the first miscomparing primitive component in source array is less than that in destination array

• 1 if the first miscomparing primitive component in source array is greater than that in destination

array

ArrayIndexOutOfBoundsException13 - if comparing all the components would cause access
of data outside array bounds

• UtilException.ILLEGAL_VALUE if src or dest is not an array of primitive components, or

if the length parameter is incorrect

• UtilException.TYPE_MISMATCHED if the dest parameter is not an array of the same

primitive component type.

arrayCopyRepack(Object25 src, short srcOff, short srcLen, Object25 dest, short destOff)

arrayCopyRepack(Object25 src, short srcOff, short srcLen, Object25 dest, short destOff)
public static final short arrayCopyRepack(Object25 src, short srcOff, short srcLen,

Object25 dest, short destOff)
throws ArrayIndexOutOfBoundsException, NullPointerException, TransactionException
, UtilException

Copies data from the specified source array, beginning at the specified position, to the specified position of
the destination array. Note that this method may be used to copy from an array of any primitive component
- byte, short or int to another (or same) array of any primitive component - byte, short or int. If the source
array primitive component size is smaller than that of the destination array, a packing conversion is
performed; if the source array primitive component size is larger than that of the destination array, an
unpacking operation is performed; if the source and destination arrays are of the same component type,
simple copy without any repacking is performed.

• If the source array is a byte array and the destination is a short array, then pairs of source array bytes
are concatenated (high order byte component first) to form short components before being written to
the destination short array. If the srcLen parameter is not a multiple of 2, an UtilException

• If the source array is a byte array and the destination is an int array, 4 bytes of the source array are

concatenated at a time (high order byte component first) to form int components before being written to
the destination int array. If the srcLen parameter is not a multiple of 4, an UtilException

• If the source array is a short array and the destination is an int array, then pairs of source array bytes
are concatenated (high order short component first) to form int components before being written to the
destination int array. If the srcLen parameter is not a multiple of 2, an UtilException exception
is thrown.

• If the source array is a short array and the destination is a byte array, then each short component is

split into 2 bytes (high order byte component first) before being written sequentially to the destination
byte array.

• If the source array is a int array and the destination is a short array, then each int component is split
into 2 shorts (high order short component first) before being written sequentially to the destination
short array.

• If the source array is a int array and the destination is a byte array, then each int component is split

into 4 bytes (high order byte component first) before being written sequentially to the destination byte
array.

• If srcOff or destOff or srcLen parameter is negative an

• If srcOff+srcLen is greater than src.length, the length of the src array a

• If offset into the dest array would become greater than dest.length, the length of the dest array
during the copy operation ArrayIndexOutOfBoundsException exception is thrown and no
copy is performed.

• If the src and dest arguments refer to the same array object, then the copying is performed as if the
components at positions srcOff through srcOff+srcLen-1 were first copied to a temporary
array with srcLen components and then the contents of the temporary array were copied into positions

arrayCopyRepackNonAtomic(Object25 src, short srcOff, short srcLen, Object25 dest, short destOff)

destOff through destOff+srcLen-1 of the destination array.

• If the destination array is persistent, the entire copy is performed atomically.

• The copy operation is subject to atomic commit capacity limitations. If the commit capacity is
exceeded, no copy is performed and a TransactionException exception is thrown.

src - source array object

srcOff - offset within source array to start copy from

srcLen - number of source component values to be copied from the source array

dest - destination array object

destOff - offset within destination array to start copy into

Returns: a value of one more than the offset within the dest array where the last copy was performed

TransactionException106 - if copying would cause the commit capacity to be exceeded
• UtilException.ILLEGAL_VALUE if src or dest is not an array of primitive components, or

if the srcLen parameter is incorrect

See Also: javacard.framework.JCSystem.getUnusedCommitCapacity()86

arrayCopyRepackNonAtomic(Object25 src, short srcOff, short srcLen, Object25 dest, short

destOff)

public static final short arrayCopyRepackNonAtomic(Object25 src, short srcOff, short

srcLen, Object25 dest, short destOff)

Non-atomically copies data from the specified source array, beginning at the specified position, to the
specified position of the destination array. Note that this method may be used to copy from an array of any
primitive component - byte, short or int to another (or same) array of any primitive component - byte, short
or int. If the source array primitive component size is smaller than that of the destination array, a packing
conversion is performed; if the source array primitive component size is larger than that of the destination
array, an unpacking operation is performed; if the source and destination arrays are of the same component
type, simple copy without any repacking is performed.

This method does not use the transaction facility during the copy operation even if a transaction is in
progress. Thus, this method is suitable for use only when the contents of the destination array can be left in
a partially modified state in the event of a power loss in the middle of the copy operation.

• If the source array is a byte array and the destination is a short array, then pairs of source array bytes
are concatenated (high order byte component first) to form short components before being written to
the destination short array. If the srcLen parameter is not a multiple of 2, an UtilException

• If the source array is a byte array and the destination is an int array, 4 bytes of the source array are

arrayCopyRepackNonAtomic(Object25 src, short srcOff, short srcLen, Object25 dest, short destOff)

concatenated at a time (high order byte component first) to form int components before being written to
the destination int array. If the srcLen parameter is not a multiple of 4, an UtilException

• If the source array is a short array and the destination is an int array, then pairs of source array bytes
are concatenated (high order short component first) to form int components before being written to the
destination int array. If the srcLen parameter is not a multiple of 2, an UtilException exception
is thrown.

• If the source array is a short array and the destination is a byte array, then each short component is

split into 2 bytes (high order byte component first) before being written sequentially to the destination
byte array.

• If the source array is a int array and the destination is a short array, then each int component is split
into 2 shorts (high order short component first) before being written sequentially to the destination
short array.

• If the source array is a int array and the destination is a byte array, then each int component is split

into 4 bytes (high order byte component first) before being written sequentially to the destination byte
array.

• If srcOff or destOff or srcLen parameter is negative an

• If srcOff+srcLen is greater than src.length, the length of the src array a

• If offset into the dest array would become greater than dest.length, the length of the dest array
during the copy operation ArrayIndexOutOfBoundsException exception is thrown and no
copy is performed.

• If the src and dest arguments refer to the same array object, then the copying is performed as if the
components at positions srcOff through srcOff+srcLen-1 were first copied to a temporary
array with srcLen components and then the contents of the temporary array were copied into positions
destOff through destOff+srcLen-1 of the destination array.

src - source array object

srcOff - offset within source array to start copy from

srcLen - number of source component values to be copied from the source array

dest - destination array object

destOff - offset within destination array to start copy into

Returns: a value of one more than the offset within the dest array where the last copy was performed

• UtilException.ILLEGAL_VALUE if src or dest is not an array of primitive components, or

if the srcLen parameter is incorrect

arrayFillGenericNonAtomic(Object25 the Array, short off, short len, Object25 valArray, short valOff)

arrayFillGenericNonAtomic(Object25 the Array, short off, short len, Object25 valArray, short

valOff)

public static final short arrayFillGenericNonAtomic(Object25 the Array, short off, short

len, Object25 valArray, short valOff)

Fills the array of primitive components(non-atomically) beginning at the specified position, for the
specified length with the specified value. Note that this method may be used to fill an array of any primitive
component type - byte, short or int. The value used for the fill operation is itself specified using an array
(valArray) of the same primitive component type at offset valOff.

This method does not use the transaction facility during the fill operation even if a transaction is in progress.
Thus, this method is suitable for use only when the contents of the array can be left in a partially filled state
in the event of a power loss in the middle of the fill operation.

The following code snippet shows how this method is typically used:

public short[] myArray = new short[10];

..
// Fill the entire array myArray of 10 short components with the value `0x1234`
myArray[0] = (short)`0x1234`;
ArrayLogic.arrayFillGenericNonAtomic(myArray, (short)0, (short)10, myArray, (short)0);
..

• If off or len or valOff parameter is negative an ArrayIndexOutOfBoundsException

• If off+len is greater than the Array.length, the length of the the Array array an

• If valOff is equal to or greater than valArray.length, the length of the valArray array an

• If the Array or valArray parameter is null a NullPointerException exception is thrown.

• If power is lost during the copy operation and the array is persistent, a partially changed array could

result.

• The len parameter is not constrained by the atomic commit capacity limitations.

the Array - the array object

off - offset within array to start filling the specified value

len - the number of component values to be filled

valArray - the array object containing the fill value

valOff - the offset within the valArray array containing the fill value

Returns: off+len

ArrayIndexOutOfBoundsException13 - if the fill operation would cause access of data

NullPointerException23 - if the Array or valArray is null
• UtilException.ILLEGAL_VALUE if the Array or valArray is not an array of primitive

arrayFindGeneric(Object25 the Array, short off, byte[] valArray, short valOff)

components

• UtilException.TYPE_MISMATCHED if the valArray parameter is not an array of the same

primitive component type as the the Array.

arrayFindGeneric(Object25 the Array, short off, byte[] valArray, short valOff)

public static final short arrayFindGeneric(Object25 the Array, short off, byte[] valArray,

short valOff)

Finds the first occurrence of the specified value within the specified array. The search begins at the specified
position and proceeds until the end of the array. Note that this method may be used to search an array of any
primitive component type - byte, short or int. The value used in the search operation is itself specified by the
appropriate number of consecutive bytes at offset valOff in the byte array parameter valArray.

• If off or valOff parameter is negative an ArrayIndexOutOfBoundsException exception is

thrown.

• If off is greater than the Array.length, the length of the the Array array an

• If the Array or valArray parameter is null a NullPointerException exception is thrown.

• If the specified array is an array of byte components, then the byte at valOff in the valArray is used as
the search value. If valOff+1 is greater than valArray.length, the length of the valArray
array an ArrayIndexOutOfBoundsException exception is thrown.

• If the specified array is an array of short components, then 2 consecutive bytes beginning at valOff in

the valArray are concatenated (high order byte component first) to form the search value. If
valOff+2 is greater than valArray.length, the length of the valArray array an

• If the specified array is an array of int components, then 4 consecutive bytes beginning at valOff in the
valArray are concatenated (high order byte component first) to form the search value. If valOff+4 is
greater than valArray.length, the length of the valArray array an

the Array - the array object to search

off - offset within the array to start serching for the specified value

valArray - the array object containing the search value

valOff - the offset within the valArray array containing the search value

Returns: the offset into the specified array where the first occurrence of specified value was found or -1 if

the specified value does not occur in the specified portion of the array

ArrayIndexOutOfBoundsException13 - if the search operation would cause access of data

NullPointerException23 - if the Array is null
UtilException349 - with the following reason code:
• UtilException.ILLEGAL_VALUE if the Array is not an array of primitive components.

+--javacardx.framework.util.UtilException

## public class UtilException extends CardRuntimeException72

UtilException represents a util related exception.

The API classes throw Java Card runtime environment-owned instances of UtilException.

environment Entry Point Objects and can be accessed from any applet context. References to these temporary
objects cannot be stored in class variables, instance variables, or array components.

static short ILLEGAL_VALUE350
static short TYPE_MISMATCHED350

UtilException350(short reason)

static void throwIt350(short reason)

This reason code is used to indicate that one or more input parameters is not the correct type or is out of
allowed bounds.

TYPE_MISMATCHED

public static final short TYPE_MISMATCHED

This reason code is used to indicate that input parameters are not the same type.

UtilException(short reason)

public UtilException(short reason)

Constructs a UtilException with the specified reason. To conserve on resources use throwIt() to
use the Java Card runtime environment-owned instance of this class.

Throws the Java Card runtime environment-owned instance of UtilException with the specified

temporary objects cannot be stored in class variables or instance variables or array components. See

UtilException349 - always

Extension package that contains common utility functions for using int components.

The javacardx.framework.util.intx package contains the JCint class. The JCint class provides
methods for functionality similar to that of the javacard.framework.Util class but with int
component equivalents.

JCint352

The JCint class contains common utility functions using ints.

# Package: javacardx.framework.util.intx
+--javacardx.framework.util.intx.JCint

## public final class JCint

The JCint class contains common utility functions using ints. Some of the methods may be implemented as
native functions for performance reasons. All the methods in JCint class are static methods.

The methods makeTransientIntArray() and and setInt(), refer to the persistence of array objects.
The term persistent means that arrays and their values persist from one CAD session to the next, indefinitely.
The makeTransientIntArray() method is used to create transient int arrays. Constants related to
transience control are available in the JCSystem class.

See Also: javacard.framework.JCSystem81

static int getInt353(byte[] bArray, short bOff)
static int makeInt353(byte b1, byte b2, byte b3, byte b4)
static int makeInt353(short s1, short s2)

static int[] makeTransientIntArray353(short length, byte event)
static short setInt354(byte[] bArray, short bOff, int iValue)

getInt(byte[] bArray, short bOff)

getInt(byte[] bArray, short bOff)

public static final int getInt(byte[] bArray, short bOff)

throws NullPointerException, ArrayIndexOutOfBoundsException

Concatenates four bytes in a byte array to form a int value.

Returns: the int value the concatenated result

ArrayIndexOutOfBoundsException13 - if the bOff parameter is negative or if bOff+4 is

makeInt(byte b1, byte b2, byte b3, byte b4)

public static final int makeInt(byte b1, byte b2, byte b3, byte b4)

Concatenates the four parameter bytes to form an int value.

b1 - the first byte ( high order byte )

b2 - the second byte

b3 - the third byte

b4 - the fourth byte ( low order byte )

Returns: the int value the concatenated result

makeInt(short s1, short s2)

public static final int makeInt(short s1, short s2)

Concatenates the two parameter short values to form an int value.

s1 - the first short value ( high order short value )

s2 - the second short value ( low order short value )

Returns: the int value the concatenated result

makeTransientIntArray(short length, byte event)

public static int[] makeTransientIntArray(short length, byte event)

Creates a transient int array with the specified array length.

length - the length of the int array

setInt(byte[] bArray, short bOff, int iValue)

Returns: the new transient int array

See Also: javacard.framework.JCSystem81

setInt(byte[] bArray, short bOff, int iValue)

public static final short setInt(byte[] bArray, short bOff, int iValue)

throws TransactionException, NullPointerException, ArrayIndexOutOfBoundsException

Deposits the int value as four successive bytes at the specified offset in the byte array.

bOff - offset within byte array to deposit the first byte (the high order byte)

iValue - the short value to set into array.

Returns: bOff+4

• If the byte array is persistent, this operation is performed atomically. If the commit capacity is
exceeded, no operation is performed and a TransactionException exception is thrown.

TransactionException106 - if the operation would cause the commit capacity to be exceeded
ArrayIndexOutOfBoundsException13 - if the bOff parameter is negative or if bOff+4 is

See Also: javacard.framework.JCSystem.getUnusedCommitCapacity()86
