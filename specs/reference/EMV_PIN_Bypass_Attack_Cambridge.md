---
title: "Chip and PIN is Broken"
standard: Academic Paper (IEEE S&P 2010)
version: "2010"
publisher: University of Cambridge
topic: [EMV, PIN verification, protocol analysis, cardholder verification, smartcard security]
---

# Chip and PIN is Broken

Steven J. Murdoch, Saar Drimer, Ross Anderson, Mike Bond
University of Cambridge
Computer Laboratory
Cambridge, UK
http://www.cl.cam.ac.uk/users/{sjm217,sd410,rja14,mkb23}
Abstract—EMVisthedominantprotocolusedforsmartcard
paymentsworldwide,withover730millioncardsincirculation.
Known to bank customers as “Chip and PIN”, it is used in
Europe;itisbeingintroducedinCanada;andthereispressure
from banks to introduce it in the USA too. EMV secures
credit and debit card transactions by authenticating both the
card and the customer presenting it through a combination of
cryptographicauthenticationcodes,digitalsignatures,andthe
entry of a PIN. In this paper we describe and demonstrate a
protocol flaw which allows criminals to use a genuine card
to make a payment without knowing the card’s PIN, and
to remain undetected even when the merchant has an online
connection to the banking network. The fraudster performs a
man-in-the-middle attack to trick the terminal into believing
Year
the PIN verified correctly, while telling the card that no PIN
was entered at all. The paper considers how the flaws arose,
why they remained unknown despite EMV’s wide deployment
for the best part of a decade, and how they might be fixed.
Becausewehavefoundandvalidatedapracticalattackagainst
the core functionality of EMV, we conclude that the protocol
is broken. This failure is significant in the field of protocol
design, and also has important public policy implications,
in light of growing reports of fraud on stolen EMV cards.
Frequently, banks deny such fraud victims a refund, asserting
that a card cannot be used without the correct PIN, and
concludingthatthecustomermustbegrosslynegligentorlying.
Our attack can explain a number of these cases, and exposes
the need for further research to bridge the gap between the
theoretical and practical security of bank payment systems. It
also demonstrates the need for the next version of EMV to be
engineered properly.
Keywords-EMV; Chip and PIN; card fraud; bank security;
protocol failure; security economics; authentication
I. INTRODUCTION
Smart cards have gradually replaced magnetic strip cards
for point-of-sale and ATM transactions in many countries.
The leading system, EMV [1], [2], [3], [4] (named after
Europay,MasterCard,andVisa),hasbeendeployedthrough-
out most of Europe, and is currently being rolled out in
Canada.Asofearly2008,therewereover730millionEMV-
compliantsmartcardsincirculationworldwide[5].InEMV,
customers authorize a credit or debit card transaction by
inserting their card and entering a PIN into a point-of-sale
terminal;thePINistypicallyverifiedbythesmartcardchip,
which is in turn authenticated to the terminal by a digital
certificate. The transaction details are also authenticated by
a cryptographic message authentication code (MAC), using
)m£(
sessoL
2004 2005 2006 2007 2008
Total (£m) 563.1 503 491.2 591.4 704.3


2010 IEEE Symposium on Security and Privacy
Chip & PIN deployment period
Card−not−present
Counterfeit
Lost and stolen
Mail non−receipt
Cheque fraud
ID theft
Online banking
Figure1. FraudstatisticsonUK-issuedcards[6]
a symmetric key shared between the payment card and the
bank that issued the card to the customer (the issuer).
EMV was heavily promoted under the “Chip and PIN”
brand during its national rollout in the UK. The technology
was advertised as a solution to increasing card fraud: a chip
to prevent card counterfeiting, and a PIN to prevent abuse
of stolen cards. Since its introduction in the UK the fraud
landscape has changed significantly: lost and stolen card
fraud is down, and counterfeit card fraud experienced a two
year lull. But no type of fraud has been eliminated, and the
overall fraud levels have actually risen (see Figure 1). The
likely explanation for this is that EMV has simply moved
fraud, not eliminated it.
One goal of EMV was to externalise the costs of dispute
from the issuing bank, in that if a disputed transaction
has been authorised by a manuscript signature, it would be
chargedtothemerchant,whileifithadbeenauthorisedbya
PINthenitwouldbechargedtothecustomer.Theneteffect
is that the banking industry, which was responsible for the
design of the system, carries less liability for the fraud. The
industry describes this as a ‘liability shift’.
Security economics teaches us that such arrangements
create “moral hazard,” by insulating banks from the risk
of their poor system design, so it is no surprise when such
plans go awry. Several papers have documented technical
attacks on EMV. However, it is now so deeply entrenched
that changes can be very hard to make. Fundamental pro-
1081-6011/10 $26.00 © 2010 IEEE 433
DOI 10.1109/SP.2010.33

tocol changes may now require mutual agreement between Transaction authorization:
banks,merchants,point-of-salehardwaremanufacturers,and Assures the terminal that the bank which issued
internationalcardschemes(Visa,MasterCard,andAmerican the card authorizes the transaction
Express), all of which lobby hard to protect their interests. 1) Card authentication: EMV smart cards may contain
AswiththeInternetcommunicationsprotocols,wearestuck multiple separate applications with different cryptographic
with suboptimal design decisions made a decade ago. So keys, such as a debit or credit card for use at shops,
few system changes have been made, and meanwhile the ATM functionality, and MasterCard Chip Authentication
volume of customer complaints about disputed transactions Programme (CAP) applications for online banking. Thus
continues to rise. A June 2009 survey revealed that one in when a card is inserted into a point of sale terminal, the
five UK victims of fraud are left out of pocket [7]. terminal first requests a list of supported applications (by
Inthepastfewyears,theUKmediahavereportednumer- reading the file “1PAY.SYS.DDF01”) and selects one of
ous cases where cardholders’ complaints have been rejected them. The actual transaction is then initiated by sending the
by their bank and by government-approved mediators such GetProcessingOptions command to the card.
as the Financial Ombudsman Service, using stock excuses
Next, the terminal reads cardholder information from the
such as ‘Your card was CHIP read and a PIN was used so
card by sending a ReadRecord command with the appro-
you must have been negligent.’ Interestingly, an increasing
priatefileidentifiers.Theserecordsincludecarddetails(e.g.
numberofcomplaintsfrombelievablewitnessesindicatethat
primary account number, start and expiry date), backwards
their EMV cards were fraudulently used shortly after being
compatibility data (e.g. a copy of the magnetic strip), and
stolen,despitetherehavingbeennopossibilitythatthethief
control parameters for the protocol (e.g. the cardholder
could have learned the PIN.
verification method list, and card data object lists, which
Inthispaper,wedescribeapotentialexplanation.Wehave
will be discussed later).
demonstrated how criminals can use stolen “Chip and PIN”
The records also include an RSA digital signature over a
(EMV)smartcardswithoutknowingthePIN.Since“verified
subsetoftherecords,togetherwithacertificatechainlinking
by PIN” – the essence of the system – does not work, we
the signing key to a card scheme root key known to the
declare the Chip and PIN system to be broken.
terminal.InonevariantofEMV,knownasSDA(staticdata
authentication), the card itself is not capable of performing
II. PROTOCOLFAILURE
RSA operations, so it can only present the terminal with a
EMV is both a protocol suite and a proprietary protocol
static certificate. Cards employing the DDA (dynamic data
framework: a general toolkit from which protocols can be
authentication)variantadditionallycontainRSAprivatekeys
built. In practice, it works as follows. A bank that issues
which are used to sign a nonce sent by the terminal and
EMVcardsselectsasubsetoftheEMVprotocols,choosing
whose corresponding public keys are authenticated by the
for instance between digital signature methods, selecting a
certificate chain.
MAC algorithm, and deciding on hundreds of customisable
SDAcards(whichpriorto2009allUKbanksissued)are
optionsregardingauthenticationandriskmanagement.Their
vulnerabletoatrivialandwell-knownreplayattackinwhich
selectionmustcomplywithcardschemerulesaswellasthe
thecertificateisreadfromacardandwrittentoacounterfeit
EMVframework.Meanwhilemerchantsandacquiringbanks
one (these are often called “yes cards” because they will
(who receive payments on behalf of merchants) simply
respond “yes” to a PIN verification request, no matter what
procureEMV-complianthardwareandsoftwareandconnect
PIN is entered). The card is then used at a point-of-sale
it to the payment networks (operated by card schemes).
terminal which has no online connection to the banking
Since we cannot enumerate the many possible protocols,
network, and because there is no real-time interaction, the
we mainly describe the protocol as it is deployed within
MAC produced during transaction authorization cannot be
theUK.However,itisimplementedsimilarlyinmanyother
checked before the goods are handed over.
countries.Inparticular,theattackweintroduceinthispaper
However, the vast majority of UK point-of-sale terminals
results both from a protocol failure of the EMV framework,
maintain a permanent online connection, so yes cards could
andafailureoftheproprietaryMACprotocolsthatareused
normally be detected1. Since 2009, some UK banks have
by issuing banks (and approved by the card schemes).
started issuing DDA cards, which resist counterfeiting even
As Figure 2 shows in detail, the EMV protocol can be
in offline transactions, by giving the cards the capability to
split into three phases:
sign a terminal-provided nonce under an asymmetric key.
Card authentication:
However the attack presented in this paper does not rely
Assures the terminal which bank issued the card,
on the yes card attack; it is entirely independent of card
and that the card data have not been altered
authentication, whether by SDA or DDA.
Cardholder verification:
Assures the terminal that the PIN entered by the
1 There are viable criminal attack scenarios involving yes cards, and
customer matches the one for this card criminalbusinessmodels,butthesearebeyondthescopeofthispaper.

Figure2. AcompleterunofaChipandPINprotocol.
2) Cardholder verification: The cardholder verification atall.Thesecardsareissuedtocustomerswhorequestthem,
stepstartswithamechanismnegotiation,performedbetween normally because they are unable to remember a PIN or are
the card and the terminal, to establish what cardholder visually impaired. Some customers also request such cards
authenticationmethodtheycan(ormust)use.Thisisdriven becausetheyareconcernedabouttheadditionalliabilitythat
by a data element called the cardholder verification method PIN-based transactions would place on them.
(CVM) list. The CVM list states the card’s policy on when However, the vast majority of transactions are ‘PIN ver-
touseaPIN,orasignature,ornothingatall,toauthenticate ified’, which means the customer enters the PIN on a PIN
the cardholder. entry device. The PIN is sent to the card, and the card
Protocolsfornegotiatinganauthenticationmechanismare compares it to the PIN it stores. If they match, the card
notoriously hard to get right. EMV specifies a complex returns 0x9000, and if it fails the card returns 0x63Cx,
negotiation algorithm by which the terminal can decide where x is the number of further PIN verification attempts
the appropriate method depending on the value of the the card will permit before locking up. Note that the card’s
transaction, its type (e.g. cash, purchase), and the terminal’s response is not directly authenticated.
capabilities.TheCVMlistalsospecifieswhatactionshould ATMcardholderverificationworksdifferently,andusesa
betakenifcardholderverificationfails,i.e.,whetherthenext methodknownas“onlinePIN”,asopposedto“offlinePIN”
method should be tried or the transaction rejected. described above. Here, the PIN is encrypted by the ATM,
In practice, however, only a small subset of these ca- and sent to the issuer over a payment network. The issuer
pabilities is used. UK cards we have examined specify, then verifies the PIN centrally, and sends the result back to
in descending order of preference, PIN verification, sig- the ATM. The attack we present in this paper only applies
nature verification, and no verification. A terminal may to offline PIN cardholder verification.
skip an option of which it is not capable; for example, We have observed variations between countries. While
unattended terminals cannot do signature verification, and cards from Belgium and Estonia work like British cards,
some vending machines are not equipped with PIN entry we have tested cards from Switzerland and Germany whose
devices/keypads. There may also be scope for operator CVM lists specify either chip and signature or online PIN,
discretion.Forexample,thecardmaypermittheterminalto at least while used abroad. The attack described here is
attemptsignatureverificationifPINverificationfails,butin not applicable to them. However, because UK point-of-sale
practice merchants will normally reject such a transaction. terminals do not support online PIN, a stolen card of such
IntheUKtherealsoexistsatypeofcardknownasa“Chip a type could easily be used in the UK, by forging the
& Signature” card, which does not support PIN verification cardholder’s signature.

3) Transaction authorization: In the third step, the ter-   
| minal asks | the | card to | generate | a   | cryptographic |     | MAC over |     |     |     |     |     |
| ---------- | --- | ------- | -------- | --- | ------------- | --- | -------- | --- | --- | --- | --- | --- |
| the transaction |       | details,     | to be | sent | to the   | issuing | bank. The  |     |     |     |     |     |
| --------------- | ----- | ------------ | ----- | ---- | -------- | ------- | ---------- | --- | --- | --- | --- | --- |
| terminal        | calls | the Generate |       | AC   | command, | to      | request an |     |     |     |     |     |
ARQC (authorization request cryptogram) from the card. 
Thepayloadofthiscommandisadescriptionofthetransac-
| tion,createdbyconcatenatingdataelementsspecifiedbythe |     |     |     |     |     |     |     |  |     |     |     |     |
| ----------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | ----------------------------------------------------------------------- | --- | --- | --- | --- |
card in the CDOL 1 (card data object list 1). Typically this 
| includes | details | like the | transaction |     | amount, | currency, | type, |     |     |     |     |     |
| -------- | ------- | -------- | ----------- | --- | ------- | --------- | ----- | --- | --- | --- | --- | --- |
a nonce generated by the terminal, and the TVR (terminal 
| verification   | results), | which       | will   | be              | discussed | later. |          |     |     |     |     |     |
| -------------- | --------- | ----------- | ------ | --------------- | --------- | ------ | -------- | --- | --- | --- | --- | --- |
| The cryptogram |           | sent        | to the | bank            | includes  | a type | code, a  |     |     |     |     |     |
| sequence       | counter   | identifying |        | the transaction |           | (ATC   | – appli- |     |     |     |     |     |
cationtransactioncounter),avariablelengthfieldcontaining
Figure3. Theman-in-the-middlesuppressesthePINVerifycommandto
thecard,andtellstheterminalthatthePINhasbeenverifiedcorrectly.A
| data generated |     | by the | card | (IAD – | issuer | application | data), |     |     |     |     |     |
| -------------- | --- | ------ | ---- | ------ | ------ | ----------- | ------ | --- | --- | --- | --- | --- |
completetransactionisdetailedinAppendixA.
| and a message |     | authentication |             | code | (MAC),    | which | is calcu-   |     |     |     |     |     |
| ------------- | --- | -------------- | ----------- | ---- | --------- | ----- | ----------- | --- | --- | --- | --- | --- |
| lated over    | the | rest of        | the message |      | including | a     | description |     |     |     |     |     |
TableI
of the transaction. The MAC is computed, typically using TERMINALVERIFICATIONRESULTS(TVR)BYTE3.
| 3DES, with  | a     | symmetric | key | shared | between | the | card and |     |     |     |     |     |
| ----------- | ----- | --------- | --- | ------ | ------- | --- | -------- | --- | --- | --- | --- | --- |
| the issuing | bank. |           |     |        |         |     |          |     |     |     |     |     |
Bit Meaningwhenbitisset
If the card permits the transaction, it returns an ARQC; 8 Cardholderverificationwasnotsuccessful
otherwise, it returns an AAC (application authentication 7 UnrecognizedCVM
cryptogram) which aborts the transaction. The ARQC is 6 PINTryLimitexceeded
## 5 PINentryrequiredandPINpadnotpresentornotworking
then sent by the terminal to the issuing bank, via the 4 PINentryrequired,PINpadpresent,butPINwasnotentered
acquirerandpaymentnetwork.Theissuerwillthenperform 3 OnlinePINentered
## 2 Reservedforfutureuse
| various | cryptographic, |     | anti-fraud | and | financial | checks: | such |     |     |     |     |     |
| ------- | -------------- | --- | ---------- | --- | --------- | ------- | ---- | --- | --- | --- | --- | --- |
## 1 Reservedforfutureuse
| as whether   | the    | card has    | been        | listed | as stolen, | whether    | there     |     |     |     |     |     |
| ------------ | ------ | ----------- | ----------- | ------ | ---------- | ---------- | --------- | --- | --- | --- | --- | --- |
| are adequate | funds, | and         | whether     | the    | risk       | analysis   | algorithm |     |     |     |     |     |
| considers    | the    | transaction | acceptable. |        | If         | the checks | pass,     |     |     |     |     |     |
the issuer returns a two byte ARC (authorization response card may then either decide to accept the transaction offline
code), indicating how the transaction should proceed, and by returning a TC, force the transaction online by returning
|          |                |     |          |     |              |     |          | an ARQC, | or reject the transaction | entirely | by returning | an  |
| -------- | -------------- | --- | -------- | --- | ------------ | --- | -------- | -------- | ------------------------- | -------- | ------------ | --- |
| the ARPC | (authorization |     | response |     | cryptogram), |     | which is |          |                           |          |              |     |
typically a MAC over ARQC ⊕ ARC. Both items are AAC. Our attack applies just as well to the offline case.
| forwarded    | by  | the terminal |     | to the | card with | the | External |     |      |           |     |     |
| ------------ | --- | ------------ | --- | ------ | --------- | --- | -------- | --- | ---- | --------- | --- | --- |
|              |     |              |     |        |           |     |          |     | III. | THEATTACK |     |     |
| Authenticate |     | command.     |     |        |           |     |          |     |      |           |     |     |
The card validates the MAC contained within the ARPC, The central flaw in the protocol is that the PIN veri-
and if successful updates its internal state to note that the fication step is never explicitly authenticated. Whilst the
issuer authorized the transaction. The terminal then calls authenticateddatasenttothebankcontainstwofieldswhich
GenerateACagain,butnowusingtheCDOL2,requesting incorporate information about the result of the cardholder
thatthecardissuesaTC(transactioncertificate)cryptogram, verification – the Terminal Verification Results (TVR) and
signifying that it is authorizing the transaction to proceed. the Issuer Application Data (IAD), they do not together
Finally, the terminal sends the TC to the issuer, and stores provide an unambiguous encoding of the events which took
a copy in its own records in case there is a dispute. At this place during the protocol run. The TVR mainly enumerates
point it will typically print a receipt, which may contain variouspossiblefailureconditionsfortheauthentication,and
|            |           |     |         |     |              |     |           | in the event | of success does | not indicate | which particular |     |
| ---------- | --------- | --- | ------- | --- | ------------ | --- | --------- | ------------ | --------------- | ------------ | ---------------- | --- |
| the legend | ‘Verified |     | by PIN’ | if  | the response |     | to Verify |              |                 |              |                  |     |
indicated success. One copy of the receipt is given to the method was used (see Table I).
cardholderandasecondcopyisretained.Wehavealsoseen Therefore a man-in-the-middle device, which can inter-
different receipts with ‘confirmed’ for the cardholder and cept and modify the communications between card and
‘PIN verified’ on the merchant copy (perhaps to assure the terminal, can trick the terminal into believing that PIN ver-
merchantthattheliabilityfordisputesisnolongeronthem). ification succeeded by responding with 0x9000 to Verify,
The above description assumes that the terminal chose to without actually sending the PIN to the card. A dummy
perform an online transaction and contacted the issuer. In PIN must be entered, but the attack allows any PIN to be
theeventofanofflinetransaction,theterminalrequeststhat accepted.Thecardwillthenbelievethattheterminaldidnot
the card return TC on the first call to Generate AC. The support PIN verification, and has either skipped cardholder

|     |     |     |     |     |     |     | The attack | we describe | in this | paper | may explain | some | of  |
| --- | --- | --- | --- | --- | --- | --- | ---------- | ----------- | ------- | ----- | ----------- | ---- | --- |
TableII
IADFORMAT,BYTE5(BITS4–1)FROMAVISAVERSION10
these cases.
CRYPTOGRAM[8,APPENDIXA-13,P222].
|     | Bit Meaningwhenbitisset |     |     |     |     |     |     | IV. ATTACKDEMONSTRATION |     |     |     |     |     |
| --- | ----------------------- | --- | --- | --- | --- | --- | --- | ----------------------- | --- | --- | --- | --- | --- |
## 4 IssuerAuthenticationperformedandfailed
3 OfflinePINperformed Wesuccessfullyexecutedtheattackusingseveraldifferent
2 OfflinePINverificationfailed Chip and PIN cards at a live terminal. The schematic and a
1 Unabletogoonline photograph of the equipment used is shown in Figure 4.
|     |     |     |     |     |     |     | Stills from | a video       | of us     | carrying | this attack    | out | are in |
| --- | --- | --- | --- | --- | --- | --- | ----------- | ------------- | --------- | -------- | -------------- | --- | ------ |
|     |     |     |     |     |     |     | Figure 5;   | a film by BBC | Newsnight |          | of us carrying | out | the    |
verificationorusedasignatureinstead.Becausethedummy attack is also available [9]. The hardware for the attack was
PIN never gets to the card, the PIN retry counter is not made of cheap off-the-shelf components and required only
|          |              |          |     |         |       |              | elementary | programming | and | engineering | skills. |     |     |
| -------- | ------------ | -------- | --- | ------- | ----- | ------------ | ---------- | ----------- | --- | ----------- | ------- | --- | --- |
| altered. | The modified | protocol |     | flow is | shown | in Figure 3. |            |             |     |             |         |     |     |
Neither the card nor terminal will spot this subterfuge The man-in-the-middle circuit connects to the terminal
because the cardholder verification byte of the TVR is only through a fake card. This card has thin wires embedded
|            |              |     |      |           |     |                 | in the plastic | substrate, | which | connect | the card’s | contact |     |
| ---------- | ------------ | --- | ---- | --------- | --- | --------------- | -------------- | ---------- | ----- | ------- | ---------- | ------- | --- |
| set if PIN | verification | has | been | attempted |     | and failed. The |                |            |       |         |            |         |     |
terminal believes that PIN verification succeeded (and so pads to an interface chip ($2 Maxim 1740 [10]) for voltage
generates a zero byte), and the card believes it was not level-shifting.Thisis connected toageneral-purposeFPGA
attempted (so will accept the zero byte). board($189Spartan-3EStarterKit[11])thatdrivesthecard
The IAD (Table II) does often indicate whether PIN ver- and converts between the card and PC interfaces. Through
aseriallink,theFPGAisconnectedtoalaptop,whichisin
| ification | was attempted. |     | However, | it  | is in an | issuer-specific |     |     |     |     |     |     |     |
| --------- | -------------- | --- | -------- | --- | -------- | --------------- | --- | --- | --- | --- | --- | --- | --- |
proprietary format, and not specified in EMV. Therefore the turn connected to a standard smart card reader from Alcor
terminal, which knows the cardholder verification method Micro($8)intowhichthegenuinecardisinserted.APython
|         |        |        |         |         |       |                | script running | on the | laptop | relays | the transaction |     | while |
| ------- | ------ | ------ | ------- | ------- | ----- | -------------- | -------------- | ------ | ------ | ------ | --------------- | --- | ----- |
| chosen, | cannot | decode | it. The | issuer, | which | can decode the |                |        |        |        |                 |     |       |
IAD, does not know which cardholder verification method waiting for the Verify command being sent by the terminal;
itthensuppressesittothecard,andrespondswith0x9000:
| was used, | and    | so cannot | use | it to   | prevent   | the attack. |     |     |     |     |     |     |     |
| --------- | ------ | --------- | --- | ------- | --------- | ----------- | --- | --- | --- | --- | --- | --- | --- |
| Because   | of the | ambiguity | in  | the TVR | encoding, | neither     |     |     |     |     |     |     |     |
party can identify the inconsistency between the cardholder if VERIFY_PRE and command[0:4] == "0020":
verificationmethodstheyeachbelievewereused.Theissuer debug("Spoofing VERIFY response")
willthusbelievethattheterminalwasincapableofsoliciting return binascii.a2b_hex("9000")
| a PIN – | an entirely | plausible |     | yet inaccurate |     | conclusion. |     |     |     |     |     |     |     |
| ------- | ----------- | --------- | --- | -------------- | --- | ----------- | --- | --- | --- | --- | --- | --- | --- |
For offline transactions, the issuer will not be contacted The rest of the communication is unaltered.
until after the transaction has been completed, so has even Where the merchant colludes with the attacker for a cut
less ability to detect the attack. Some cards may refuse to of the profit, the hardware bulk is not a factor. When the
authorize an offline transaction without having successfully merchant is unwitting, the security measures introduced to
verified the PIN. This however is no obstacle to the attack, protect the customer from a corrupt merchant skimming the
because the man-in-the-middle can simply change the cryp- magnetic strip work in the attackers’ favour. Cardholders
togram type field in the response to the GenerateAC call, are instructed not to hand their card to the merchant, and
turninganARQCorAACintoaTC.Thismodificationwill the merchant is under social pressure to look away during
possibly cause the cryptogram verification to fail, but this a transaction while the cardholder enters their PIN. The
would only be detected after the cardholder has left with attack could easily be miniaturized: it can be ported to
the goods. smaller hardware devices, and would not require a PC at
IntheUK,PIN-basedcardholderverificationismandatory all if the FPGA or microcontroller is programmed to parse
and all cards support offline PIN verification. Although the the transaction and interface with the card. Miniaturized
CVM list permits merchants to fall back to signature, they hardware could be entirely hidden in a coat sleeve and used
rarely offer this (they become liable for fraud if they do). immediately after the card is stolen.
Therefore, unless a thief can somehow discover the PIN, Finally, we can envision a carrier card that hosts a cutout
using a stolen card is difficult. Here, our attack could be of the original card, which interfaces with a microcontroller
used by criminals to carry out a point-of-sale transaction. that communicates with the terminal. This way, the attack
In fact, the authors are regularly contacted by bank is entirely encapsulated in a card form factor and can be
customers who have had fraudulent transactions carried out moderately industrialized. Miniturized “shims” with an em-
shortly after their card has been stolen, and who state that bedded microcontroller have already been created for SIM
theydidnotwritedowntheirPIN,butfoundthattheirbank cards for unlocking phones from a particular network [12];
accusedthemofnegligenceandrefusedtorefundthelosses. the simple code required for our attack can be ported to

|     |     |     |     |     |     |     |     |     |  |     |     |  |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ---------------------------- | --- | --- | ---------------------------- | --- |
|     |     |     |     | Figure4. | Componentsoftheattack. |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | -------- | ---------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
run on a similar device. Miniaturization is mostly a me- of possible failures represented by a bit mask, rather than
chanicalchallenge,andwellwithintheexpertiseofcriminal as a report of the authentication protocol run.
gangs: such expertise has already been demonstrated in the This is not to say that issuing banks cannot in future
miniaturised transaction interceptors that have been used to implement secure proprietary schemes within the EMV
| sabotage | point | of sale terminals | and skim | magnetic | strip |            |         |     |          |           |     |             |     |
| -------- | ----- | ----------------- | -------- | -------- | ----- | ---------- | ------- | --- | -------- | --------- | --- | ----------- | --- |
|          |       |                   |          |          |       | framework: | because | the | internal | protocols | are | proprietary |     |
data. Miniaturization is not critical, though, as criminals anything is possible, and some potential options will be
| can target | businesses | where | a card can | be used | with wires |           |            |     |         |              |     |      |      |
| ---------- | ---------- | ----- | ---------- | ------- | ---------- | --------- | ---------- | --- | ------- | ------------ | --- | ---- | ---- |
|            |            |       |            |         |            | discussed | in Section |     | VI. But | such schemes |     | must | make |
runningupthecashoutoperative’ssleeve,whilealaptopand
|     |     |     |     |     |     | ever more | complex | and | intricate | analysis | of the | transaction |     |
| --- | --- | --- | --- | --- | --- | --------- | ------- | --- | --------- | -------- | ------ | ----------- | --- |
FPGA board can be hidden easily in his backpack. There data returned, driving up the complexity and fragility of
| are firms | such as     | supermarkets | and money      | changers | whose        |              |      |           |               |            |     |              |     |
| --------- | ----------- | ------------ | -------------- | -------- | ------------ | ------------ | ---- | --------- | ------------- | ---------- | --- | ------------ | --- |
|           |             |              |                |          |              | the existing | EMV  | card      | authorization | systems.   |     | Essentially, |     |
| terminals | are located | on           | the other side | of a     | barrier from |              |      |           |               |            |     |              |     |
|           |             |              |                |          |              | they will    | have | to ignore | the           | framework, | and | without      | a   |
the checkout staff, who therefore do not scrutinise the cards changeintheframeworkitself,theauthorizationcalculations
| their customers |     | use. |     |     |     |              |          |         |               |               |             |              |     |
| --------------- | --- | ---- | --- | --- | --- | ------------ | -------- | ------- | ------------- | ------------- | ----------- | ------------ | --- |
|                 |     |      |     |     |     | will remain  | so       | complex | and dependent |               | on external | factors      |     |
|                 |     |      |     |     |     | that further | mistakes | are     | very          | likely. Also, | as          | the protocol |     |
V. CAUSES becomes more customized by the issuer, the introduction
|             |     |          |               |         |            | of new | system-wide   | features | sought    | for | other      | purposes | will |
| ----------- | --- | -------- | ------------- | ------- | ---------- | ------ | ------------- | -------- | --------- | --- | ---------- | -------- | ---- |
| The failure | we  | identify | here might be | patched | in various |        |               |          |           |     |            |          |      |
|             |     |          |               |         |            | become | progressively | more     | difficult | and | expensive. |          |      |
wayswhichwewilldiscusslater.Butatheartthereisapro-
tocol design error in EMV: it compartmentalises the issuer- The failure of EMV has many other aspects which will
|     |     |     |     |     |     | be familiar | to security |     | engineers. | There | was a | closed design |     |
| --- | --- | --- | --- | --- | --- | ----------- | ----------- | --- | ---------- | ----- | ----- | ------------- | --- |
specificMACprotocoltoodistinctlyfromthenegotiationof
the cardholder verification method. Both of the parties who process, with no open external review of the architecture
|                     |     |                |       |          |         | and its | supporting | protocols. | The | protocol | documentation |     |     |
| ------------------- | --- | -------------- | ----- | -------- | ------- | ------- | ---------- | ---------- | --- | -------- | ------------- | --- | --- |
| rely on transaction |     | authentication | – the | merchant | and the |         |            |            |     |          |               |     |     |
issuing bank – need to have a full and trustworthy view of appeared eventually in the public domain – nothing imple-
the method used to verify the cardholder; and because the mented by 20,000 banks could have been kept secret – but
|          |             |              |        |           |            | too late | for the | research | community | to give | useful | feedback |     |
| -------- | ----------- | ------------ | ------ | --------- | ---------- | -------- | ------- | -------- | --------- | ------- | ------ | -------- | --- |
| relevant | data cannot | be collected | neatly | by either | party, the |          |         |          |           |         |        |          |     |
framework itself is flawed. before a lot of money was spent on implementation.
A key misconception of the designers was to think of the The economics of security work out not just in the
TVR and card verification results primarily as separate lists interaction between banks, customers and merchants – with

Figure5. Carryingouttheattack.AlthoughweenteredthewrongPIN,thereceiptindicatesthatthetransactionwas“VerifiedbyPIN”.
|     |     |     |     |     |     | some twenty | years | pitching | its products | to the | banks before |
| --- | --- | --- | --- | --- | --- | ----------- | ----- | -------- | ------------ | ------ | ------------ |
thebanksusingtheircontrolofthesystemtodumpliability,
and thus undermining their own incentive to maintain it. it managed to overcome the collective action problem and
|             |          |            |         |          |                | get the | industry to  | move.    | In the absence | of a     | catastrophe, |
| ----------- | -------- | ---------- | ------- | -------- | -------------- | ------- | ------------ | -------- | -------------- | -------- | ------------ |
| There are   | also     | mismatches | between | acquirer | and            | issuer  |              |          |                |          |              |
|             |          |            |         |          |                | changes | that require | everyone | to act         | together | are going to |
| banks, with | only     | the latter | feeling | any      | real incentive | to      |              |          |                |          |              |
| remediate   | security | failures;  | between | banks    | and suppliers, | be slow | at best.     |          |                |          |              |
with the latter being squeezed on costs to the point that A major contributing factor to the fact that these protocol
they have little incentive to innovate; and between banks flaws remained undiscovered is the size and complexity of
|         |            |            |       |         |      | the specification, |     | and its | poor structure. | The | core EMV |
| ------- | ---------- | ---------- | ----- | ------- | ---- | ------------------ | --- | ------- | --------------- | --- | -------- |
| and the | facilities | management | firms | to whom | much | of the             |     |         |                 |     |          |
business of card personalisation, network operation, and so protocols are now 707 pages long, there are a further
on gets outsourced. The industry as a whole suffers from a 2126 pages of testing documentation, and card schemes
|             |            |        |          |     |                     | also specify | extensions | (Visa | publishes | 810 pages | of public |
| ----------- | ---------- | ------ | -------- | --- | ------------------- | ------------ | ---------- | ----- | --------- | --------- | --------- |
| significant | collective | action | problem. | It  | will be interesting |              |            |       |           |           |           |
to see which of the dozens of national bank regulators, documentation, and there is more which is secret). Many
or which of the three card schemes, will initiate action to optionsaregiven,andatypicalimplementationmixessome
deal with those aspects of the problems described here that of the functionality from the published manuals with some
cannot be tackled by issuer banks acting alone. It may be issuer-specific enhancements. Security critical details are
|               |     |         |                |      |          | scattered | throughout, | and | there is no | one section | which is |
| ------------- | --- | ------- | -------------- | ---- | -------- | --------- | ----------- | --- | ----------- | ----------- | -------- |
| worth bearing |     | in mind | that the smart | card | industry | spent     |             |     |             |             |          |

sufficienttounderstandtheprotocol,thethreatmodel,orthe additionally has a digital signature under a private key held
security policy. In fact, much detail is not specified at all, by the card. This is because the attack we present does
beinglefttoimplementationdecisionsbyindividualissuers. not interfere with either the input or output of transaction
For example, to confirm the existence of the security authentication,soreplacingatransactionMACwithadigital
vulnerabilitydiscussedinthispaper,weneededtoestablish: signature will not help.
• Lack of authentication in transport layer (EMV Book One possible work-around is for the terminal to parse
1 [1]) the IAD, which does include the result of PIN verification
• Encoding of Verify (EMV Book 3 [3, p71]) (TableII).Thiswillonlybeeffectiveforonlinetransactions,
• Encoding of the TVR (EMV Book 3, Annex C [3, and offline transactions where CDA is used, otherwise the
p171]) man-in-the-middledevicecouldtamperwiththeIADasitis
• Recommended generation algorithm for the ARPC returnedbythecard.Itwouldalsobedifficulttoimplement
(EMV Book 2 [2, p89]) because the IAD was intended only for the issuer, and there
• Recommended transaction data items to be included in areseveraldifferentformats,withoutanyreliablemethodto
the ARQC and TC (EMV Book 2 [2, p88]) establish which one is used by a particular card. However
• AbsenceofcardholderverificationresultinARQCand a solution along these lines would require the acquiring
TC requests (EMV Book 2 [2, p73], EMV Book 3 [3, banks and the terminal vendors to act together, which for
p58]) the incentive reasons discussed above would be both slow
• Encoding of the CVM list (EMV Book 3, Annex C [3, and difficult.
p168]) The realities of security economics mean that we have to
• Algorithm for selecting cardholder verification method lookforafixwhichrequireschangesonlytocustomercards
(EMV Book 3 [3, p103]) or to the issuer’s back-end systems. Such a repair may in
• Transaction flow (EMV Book 3 [3, p83]) fact be possible: the card can change its CDOL to request
• Values of the TVR for signature transaction (EMV that the CVMR (cardholder verification method results) be
Book 4 [4, p49]) includedinthepayloadtotheGenerateACcommand.This
• Whethertheactualcardholderverificationmethodused specifies which cardholder verification method the terminal
is included in the CDOL (unspecified, found by exper- believes was used, and so should allow the card and issuer
iment) to identify the inconsistency. Out of many, we have only
• Whether the issuer checks value of IAD in online seen one EMV card which requests this field, and it is not
transactions (unspecified, found by experiment) clearthattheissueractuallyvalidatestheCVMRagainstthe
• Whether the terminal attempts to decode the IAD IAD. Whether this fix works for a given bank will depend
(unspecified, found by experiment) on its systems; we have not been able to test it, and given
• Encoding of the IAD (proprietary, specified in Visa that it involves reissuing the card base it would take years
Integrated Circuit Card Specification, Appendix A [8, to roll out.
p222]) In addition to the global EMV specifications, and ones
Ultimately EMV is a compatibility system and protocol from card-scheme operators such as Visa and MasterCard,
toolkit. It allows interoperable protocols to be built, but there are also country-specific standards. In the UK, the
following the specification – even including the optional standardforcommunicationsbetweenmerchantterminaland
recommendations – does not ensure a secure protocol. This acquirer is APACS 70, Book 2 [13], which specifies that
may explain why there has been little analysis of EMV. both the IAD and CVMR must be sent. This is sufficient
The specification does not contain enough detail to support information for the issuer to detect the attack, but our
any claims about the security of implementations, as they results clearly show that they are not currently doing so.
depend on proprietary, and often unpublished, details. It is One possible reason is that the data items are dropped or
necessarytodoexperiments,aswedid.Butresearchers,and corrupted between the acquirer and issuer (industry experts
merchantswhoassistthem,maybeafraidofretributionfrom disagreeoverwhetherthisisthecase).Anotherpossibilityis
thebankingindustry,whichmakesexperimentationdifficult. thatsometerminalsdonotsettheCVMRcorrectly,resulting
in too many false positives if it were compared against the
VI. SOLUTIONSANDNON-SOLUTIONS IAD. In any case, unless the CVMR is included in the
Core protocol failures are difficult to fix. None of the CDOLitmaynotbeintegrity-protected,soasecondman-in-
security improvements already planned by banks will help: the-middle between terminal and acquirer (perhaps installed
moving from SDA to DDA will not have any effect, as withco-operationofacorruptmerchantstaffmember)could
these are both methods for card authentication, which oc- tamper with it too.
curs before the cardholder verification stage. Neither will These workarounds should resolve the particular flaw
a further proposed enhancement – CDA (combined data discussed in this paper, but there are likely to be more.
authentication)–inwhichthetransactionauthorizationstage A more prudent approach would be to follow established

designprinciplesforrobustsecurityprotocols.Forexample, hadbeennotifiedthatthetransactionwasbeingdisputed,the
adopting the “Fail-stop” [14] principles would prevent this logswerethendestroyedindefianceofVisaguidelines[16].)
attack; so would the explicitness principle, of ensuring you These general issues are discussed by Murdoch [17], but
authenticatealldatathatmightbereliedon.Eitherapproach thevulnerabilitydescribedinthispaperposesaproblemfor
would be likely to prevent other attacks too, and it would such banks. If they have indeed destroyed all record of the
also make the protocols easier to analyze. Alternatively an IAD, they will be unable to show that disputed transactions
industry standard transport-layer confidentiality and authen- actually used the correct PIN. So our findings might help
ticity standard, such as TLS [15], could be wrapped around banksunderstandthatitisintheirinteresttoretainevidence
the existing command set. However, it’s important that a fix rather than destroy it.
shouldnotjustbeanad-hochack.ThenextversionofEMV Anotherevidentialissueisthateveniftheissuerwereable
needs a proper security engineering exercise; regulators toestablishwhethertheattackwepresentherehadoccurred,
shouldinsistthatathreatmodel,securitypolicyandprotocol this may not help customers because the typical receipt
specification are published for open review. still states that the PIN was verified. Although this may be
false,manypeopleevaluatingevidence(adjudicators,judges,
VII. EVIDENCEINCHIPANDPINDISPUTES
and jury members) will not know this. In one particular
Even if it turns out to be too expensive in the short term case,from2009,theissuingbank,andgovernment-approved
topreventtheattackwepresentinthispaper,itisimportant adjudicator, explicitly relied upon the “Verified by PIN”
to detect whether it occurred when resolving cases where indicator on the merchant receipt, in concluding that the
a customer disputes a transaction. While assisting fraud transactionwasPIN-verifiedandthereforethecustomerwas
victims who have been refused a refund by their bank, we liable. For this reason we propose that terminals no longer
have requested the IAD so as to discover whether the card print“VerifiedbyPIN”unlesstheprotocolactuallysupports
believesPINverificationsucceeded,buthavealmostalways this assertion.
been refused. This paper illustrates that while the IAD can
beconsideredtrustworthy(afteritsMAChasbeenverified),
VIII. RELATEDWORK
the TVR and merchant receipt must not. EMV has been available for 14 years and is now widely
In fact, dispute resolution processes we have seen in the deployed despite little published research on its security. In
UKareseriouslyflawed,evenexcludingtheprotocolfailure 1999, Herreweghen and Wille [18] evaluated the suitability
described here. In one disputed transaction case we assisted ofEMVforInternetpaymentsandidentifiedtheproblemof
in, the customer had his card stolen while on holiday, and notbeingabletodetermineiftheVerifycommandwasever
then used in an EMV transaction. The issuer refused to executed because it is not authenticated. In their proposed
refund this customer on the basis that their records showed Internet-based payment scheme, they suggested that the
the PIN was used. Luckily, the customer managed to obtain ARQCshouldonlybegeneratedifthe Verifycommandhas
the merchant receipts, and these contained the TVR. This been successful. But their paper did not consider that the
indicatedthatthePINwasnotused,andthemerchantopted result of PIN verification is included in the IAD, nor that
tofallbacktosignature.WedecodedtheTVRandinformed theVerifymessagecouldbetamperedwithbyaman-in-the-
the customer, who was then able to get a refund. middle in a point-of-sale transaction.
Other customers are less fortunate: it is unusual for the More recently, interest in EMV has increased since it
TVR to be included on the receipt, and often the merchant was widely deployed in 2005, but perhaps due to the
receipt has been destroyed by the time the dispute is being specification’s complexity and incompleteness, the closed
considered. In these cases we have not been able to obtain usercommunity,anddifficultiesincarryingoutexperiments,
the TVR, IAD, or even a statement by the bank as to how researchers have not done much work on it. Anderson et
theyestablishedthatthecardholderwasverifiedthroughthe al.[19]describedhowbankcustomersmighthavedifficulty
correct PIN being entered. in obtaining refunds once transactions were authorized by
Our demonstration therefore exposes a deeper flaw in PIN.Thatpaperalsooutlinedsomepotentialattacksagainst
EMV and the associated systems: they fail to produce Chip and PIN, such as cloning SDA cards for use in offline
adequate evidence for dispute resolution or litigation. Pro- transactions,andthelikelihoodthatcriminalswouldmigrate
cedures are also a mess. For example, once a transaction towards cross-border fraud if and when legacy magnetic
is disputed a typical bank either destroys the card or asks strip transactions were disabled at domestic ATMs. It also
the customer to do so, preventing information from being brieflyconsideredtheattacklinedescribedinthispaper,but
extracted which might show whether the card was actually did not follow though at the time with detailed analysis or
used.Transactionlogsarecommonlyonlykeptfor120days, performing experiments.
and by the time the dispute is being heard the bank may AnotherpotentialEMVweaknessoutlinedin[19]wasthe
have destroyed most of the records. (This was the case in relayattack,whichwasrefinedanddemonstratedbyDrimer
thewell-knownJobv.Halifaxtrial:eventhoughtheHalifax and Murdoch [20]. Here, the criminal sets up a tampered

Chip and PIN terminal, which the victim uses to make a the EMV specification. The Fed should then satisfy itself of
smalltransaction(e.g.buyingamealatarestaurant).Rather three things.
than placing the transaction, the terminal relays the session First, will the fix work technically? For this, only open
toafakecardwhichisbeingusedforafarlargertransaction peerreviewwilldo.Second,willthehighlevelofconsumer
elsewhere (e.g. buying diamonds at a jewelery shop). The protection so far enjoyed by US cardholders be preserved?
authorsalsodescribedadefenceagainstthisattack,inwhich Third, will the introduction of the remediated system intro-
the terminal and card engage in a cryptographic exchange duce any systemic risks, because of moral hazard effects?
which not only establishes authenticity but also a maximum For these last two questions to be answered in the affirma-
distance bound, either eliminating or greatly limiting the tive, we believe that there must be no associated ‘liability
applicability of the attack. shift’ as there has been in Europe and Canada.
Another attack is to tamper a terminal to merely record
card details, and then use them for a fraudulent transaction
IX. RESPONSE
later. Drimer et al. [21] demonstrated that current Chip and The response to our paper has been largely positive, with
PIN payment terminals have inadequate tamper resistance, most knowledgeable respondents agreeing that the attack
and a tapping device can be surreptitiously added to record works. However there was substantial discord regarding our
the customer’s PIN and enough details to allow a cloned conclusionthat“ChipandPINisbroken”,whichcanmainly
magnetic strip card to be created. Criminals are now known be explained by differences in the way that respondents
to have carried out variants of this attack, so banks are now define and measure success. In this section we summarise
takingaction:thechipnolongerhasacopyofthemagnetic and comment only on the discordant responses: the positive
strip(onedatafieldisreplaced),andmagneticstripfallback responses speak for themselves.
transactions are gradually being phased out. Respondentswhomeasuresuccessdifferentlyhaveargued
The work presented in this paper is a significant advance thatChipandPINisdefactosuccessfulbecauseitsdeploy-
in our understanding of attacks against EMV because it is ment has reduced lost and stolen card fraud; others argued
applicable to online transactions (unlike cloned SDA “yes that it is successful because the chip itself still has not been
cards”); it does not require criminals to synchronise their fully cloned by criminals.
fraudulent purchase with that of an unwitting customer (as We measure the success of Chip and PIN by its two core
the relay attack does); and it does not depend on mag- goals: first, to prevent counterfeit card fraud using the chip,
netic strip fallback (unlike the payment terminal tampering and second to prevent lost and stolen card fraud using the
attacks). As a consequence, it may be one of the most PIN. Because stolen cards can be used without knowing the
realistic and attractive attacks for criminals, if and when PIN, by our definition, Chip and PIN is broken. We do not
magnetic strip transactions are no longer permitted. It could believethatthesystemisbrokenbeyondrepair,butneitheris
even be used at the moment, by criminals who wish to itthecasethatasimplefixwillsuffice,duetotheunmanage-
make purchases in countries which now mandate EMV ablecomplexityofEMV.Thishasbeendemonstratedbythe
transactions at point of sale. It may explain a number of spirited disagreement among experts discussing the attack
the transaction dispute cases reported to us. onourblog[22]andproposingdifferentfavouredsolutions,
If this attack becomes more widely used, its net effect andbythecontinuedabsenceofafixatthetimeofwriting,
will be that criminals can use stolen cards in shops without almost three months since the industry was notified.
the cardholder being negligent – exactly as was the case Some of our respondents argued that Chip and PIN was
with magnetic strip cards before the introduction of EMV. asuccessoneconomicgrounds,claimingthatitsavedmore
However,solongasthepublicisnotawareofthis,thebanks money from fraud than it cost to deploy. However they did
willbeabletogetawaywithblamingcardholdersforfraud. notpresentfigurestobackupthisclaim.Andcounterfactual
We have therefore decided on a policy of responsible dis- history is hard: how would one show that in the absence of
closure, of publishing this paper some time after informing EMV, fraud would have increased even more than it in fact
bank regulators in the UK, Europe and North America of has? Other respondents agreed that Chip and PIN simply
the vulnerability. pushed fraud to other areas such as card-not-present fraud,
At present, we understand that there is a lot of pressure undermining the argument of economic success.
on the US Federal Reserve from the banks it regulates to Some respondents argued that our attack would be dif-
countenance a move from magnetic strip cards to EMV. ficult to deploy, for instance because of the bulk of the
This paper shows that such a move may be premature. It’s equipmentandbecauseofthenarrowwindowofopportunity
not reasonable for the smart card industry to foist a broken between theft of a card and its cancellation once the card-
framework on the US banking industry and then leave it holderreportsitstolen.Someeveninsistedoncharacterising
to individual issuer banks to come up with patches. The itastheoretical,despitethefactitwasdeployedagainstlive
EMV consortium should first publish its plans for fixing terminalsatrealmerchantsatthreedifferentsites.Whilstour
the framework, presumably with the next version (v 5) of demonstration equipment was indeed bulky, miniaturization

is straightforward and well within the capabilities of crimi- it was not EMV that was at fault, or the card schemes’
nalswhoalreadyminiaturizehi-techpoint-of-saleskimmers specifications, but the issuing banks. When contacted for
and ATM skimmers. Skimmers perform far more complex comment, these same issuing banks referred us back to
actionsthanblockingasinglecommandfromaprotocolrun. central bodies such as card schemes or trade associations.
Thosewhoarguedthatthewindowofopportunityforabuse No-one wants to take responsibility. It is true that EMV is
issmallfailtorecognisethattheveryreasonthePINisused a protocol framework, and that its scope does not extend to
is to prevent abuse of lost/stolen cards, so clearly the threat issuerchecks.Wewouldarguethatforanyprotocolspecifi-
must have been substantial enough to justify investment in cation to be valid, it must necessarily include statements of
PINtechnologyinthefirstplace.Alargerwindowforabuse checksthatmustbeperformedbyeachpartyontheprotocol
can also be achieved by postal interception of replacement messages. In the absence of named specification authors
cards,bystealingthevictim’smobilephoneatthesametime who accept responsibility, we feel it is fair to attribute
as a card, or by pickpocketing rather than mugging: there responsibility to the “Chip and PIN” system, which is after
really is no shortage of opportunity to abuse stolen cards. all amarketing termthat covers awhole specificationstack.
Other respondents argued that the problem was not sig-
nificant because systems could be patched to prevent it.
X. CONCLUSION
Commentersproposedvariouscross-checkingmeasuresthat We have shown how the PIN verification feature of the
might be performed by the issuing banks: checking the EMV protocol is flawed. A lack of authentication on the
correspondencebetweenCVMRandIAD(wealsoproposed PIN verification response, coupled with an ambiguity in the
thisourselves),orcheckingterminalcapabilitiesandvarious encoding of the result of cardholder verification as included
acquirer fields such as POS data entry mode (defined in in the TVR, allows an attacker with a man-in-the-middle
standard ISO 8583) against the IAD. But definite suggested to use a card without the correct PIN. This attack can be
fixes are generally remarkable by their absence. Indeed, used to make fraudulent purchases on a stolen card. We
some respondents claimed that card schemes were aware have shown that the live banking network is vulnerable by
of this attack as far back as 2002; so if any straightforward placingatransactionusingthewrongPIN,witheverymajor
cross-checks could fix the problem, surely they would have UK bank and foreign banks too. The records indeed falsely
been implemented either now, or within the three months show that the PIN was verified, and the money was actually
during which our paper circulated privately in the industry. withdrawn from an account.
Others argued that banks might simply move to online PIN Attackssuchasthiscouldhelpexplainthemanycasesin
at point-of-sale – in essence to abandon Chip and PIN in whichacardhassupposedlybeenusedwiththePIN,despite
favour of an older approach – or move to CDA, where the customer being adamant that they have not divulged it.
proprietary card checks such as the “terminal erroneously So far, banks have refused to refund such victims, because
considers PIN OK” flag might help detect the subterfuge. they assert that a card cannot be used without the correct
Unfortunately none of these patches are easy. They require PIN. This paper shows that their claim is false.
either a card re-issue, or re-engineering of the POS acquirer We have discussed how this protocol flaw has remained
networksinthosecountriesnotsetuptosupportonlinePIN. undetected; not only are the public specifications complex,
Both would be expensive. In particular, CDA has not been but they also fail to specify security-critical details. Finally,
widely adopted because it is very sensitive to cryptographic we have discussed ways in which this vulnerability may
errors:becausemoredataareauthenticated,itismorelikely be fixed by issuer banks, while maintaining backwards
that a bug or incompatibility will cause an authentication compatibilitywithexistingsystems.However,itisclearthat
failure. Many countries simply do not have the quality of theEMVframeworkisseriouslyflawed.Ratherthanleaving
engineering in their payment networks to be able to use its member banks to patch each successive vulnerability,
CDA – a symptom of the excessive complexity of EMV. the EMV consortium must start planning a redesign and an
A third class of respondents admitted the attack worked, orderly migration to the next version. In the meantime, the
but argued that because the IAD would be the most trusted EMVprotocolshouldbeconsideredbroken.Werecommend
source, and since this would not record PIN use, customers thattheFederalReserveshouldresitpressurefrombanksto
wouldneverbeliableforthelosses.Unfortunately,innearly allow its deployment in the USA until it is fixed.
all the disputes where we have assisted, banks have been
extremely reluctant to provide any cryptographic evidence
ACKNOWLEDGMENTS
atall.Insteadtheyhaverelieduponsummaryrecordsofthe Wethanktheanonymousreviewers,ColinWhittaker,and
transaction(notonanyrawtransactiondata),orevenonthe the contributors to the Light Blue Touchpaper blog for their
printed receipts from the merchant, which we have proven comments. We also thank the merchants and cardholders
to be untrustworthy. whoallowedustocarryoutexperiments,andMarkusKuhn
Finally, some respondents agreed there was a problem for photography assistance. Steven Murdoch is funded by
but felt we had misattributed the blame. They argued that the Tor Project and employed part-time by Cronto Ltd.

REFERENCES
|     |     |     |     |     |     |     | [12] “BLADOX | Turbo | SIM,” | March | 2010. | [Online]. | Available: |
| --- | --- | --- | --- | --- | --- | --- | ------------ | ----- | ----- | ----- | ----- | --------- | ---------- |
http://www.bladox.com/
| [1] EMV – Integrated |     | Circuit | Card Specifications |     | for | Payment |     |     |     |     |     |     |     |
| -------------------- | --- | ------- | ------------------- | --- | --- | ------- | --- | --- | --- | --- | --- | --- | --- |
Systems, Book 1: Application Independent ICC to Terminal [13] Standard 70, Book 2 – Card Acceptor to Acquirer Interface
InterfaceRequirements,Version4.2ed.,EMVCo,LLC,June Standards: Messages, Data Elements and Code Values for
| 2008. |     |     |     |     |     |     | Real-timeSystems,TheUKCardsAssociation,October2009. |     |     |     |     |     |     |
| ----- | --- | --- | --- | --- | --- | --- | --------------------------------------------------- | --- | --- | --- | --- | --- | --- |
[2] EMV – Integrated Circuit Card Specifications for Payment [14] L. Gong and P. Syverson, “Fail-stop protocols: An approach
Systems, Book 2: Security and Key Management, Version todesigningsecureprotocols,”inInternationalWorkingCon-
4.2 ed., EMVCo, LLC, June 2008. ference on Dependable Computing for Critical Applications,
|                       |      |             |                     |             |              |          | September                                              | 1995,    | pp. 44–55. |         |           |                 |            |
| --------------------- | ---- | ----------- | ------------------- | ----------- | ------------ | -------- | ------------------------------------------------------ | -------- | ---------- | ------- | --------- | --------------- | ---------- |
| [3] EMV – Integrated  |      | Circuit     | Card Specifications |             | for          | Payment  |                                                        |          |            |         |           |                 |            |
| Systems, Book         | 3:   | Application | Specification,      |             | Version      | 4.2 ed., |                                                        |          |            |         |           |                 |            |
|                       |      |             |                     |             |              |          | [15] T.DierksandC.Allen,“TheTLSprotocol,”IETF,RFC2246, |          |            |         |           |                 |            |
| EMVCo, LLC,           | June | 2008.       |                     |             |              |          |                                                        |          |            |         |           |                 |            |
|                       |      |             |                     |             |              |          | January                                                | 1999.    |            |         |           |                 |            |
| [4] EMV – Integrated  |      | Circuit     | Card Specifications |             | for          | Payment  |                                                        |          |            |         |           |                 |            |
|                       |      |             |                     |             |              |          | [16] “Job v                                            | Halifax  | PLC, case  | number  | 7BQ00307, | commentary      |            |
| Systems, Book         | 4:   | Cardholder, | Attendant,          |             | and Acquirer | In-      |                                                        |          |            |         |           |                 |            |
|                       |      |             |                     |             |              |          | by Alistair                                            | Kelman,” | in         | Digital | Evidence  | and             | Electronic |
| terface Requirements, |      | Version     | 4.2                 | ed., EMVCo, | LLC,         | June     |                                                        |          |            |         |           |                 |            |
|                       |      |             |                     |             |              |          | Signature                                              | Law      | Review,    | vol. 6. | Pario     | Communications, |            |
2008.
|     |     |     |     |     |     |     | November | 2009, | ISBN 0-9543245-9-5; |     |     | see also http://www. |     |
| --- | --- | --- | --- | --- | --- | --- | -------- | ----- | ------------------- | --- | --- | -------------------- | --- |
alikelman.com/jobhbos.pdf.
[5] EMVCo,“AboutEMV,”November2009.[Online].Available:
| http://www.emvco.com/about |        |                                      | emv.aspx                      |     |          |       |                                                          |             |                                      |            |            |                |     |
| -------------------------- | ------ | ------------------------------------ | ----------------------------- | --- | -------- | ----- | -------------------------------------------------------- | ----------- | ------------------------------------ | ---------- | ---------- | -------------- | --- |
|                            |        |                                      |                               |     |          |       | [17] S.J.Murdoch,“Reliabilityofchip&PINevidenceinbanking |             |                                      |            |            |                |     |
|                            |        |                                      |                               |     |          |       | disputes,”                                               | in Digital  | Evidence                             | and        | Electronic | Signature      | Law |
| [6] APACS, “2008           | fraud  | figures                              | announced                     | by  | APACS,”  | March |                                                          |             |                                      |            |            |                |     |
|                            |        |                                      |                               |     |          |       | Review,vol.6.                                            |             | ParioCommunications,November2009,pp. |            |            |                |     |
| 2009. [Online].            |        | Available:                           | http://www.ukpayments.org.uk/ |     |          |       |                                                          |             |                                      |            |            |                |     |
|                            |        |                                      |                               |     |          |       | 98–115,                                                  | ISBN        | 0-9543245-9-5.                       |            |            |                |     |
| media centre/press         |        | releases/-/page/685/                 |                               |     |          |       |                                                          |             |                                      |            |            |                |     |
|                            |        |                                      |                               |     |          |       | [18] E. V. Herreweghen                                   |             | and                                  | U. Wille,  | “Risks     | and potentials | of  |
| [7] Which?,                | “Fraud |                                      | victims                       |     | struggle | to    |                                                          |             |                                      |            |            |                |     |
|                            |        |                                      |                               |     |          |       | using EMV                                                | for         | Internet                             | payments,” | USENIX     | Workshop       | on  |
| get money                  |        | back,”                               | June                          |     | 2009.    | [On-  |                                                          |             |                                      |            |            |                |     |
|                            |        |                                      |                               |     |          |       | Smartcard                                                | Technology, | May                                  | 1999.      |            |                |     |
| line]. Available:          |        | http://www.which.co.uk/news/2009/06/ |                               |     |          |       |                                                          |             |                                      |            |            |                |     |
fraud-victims-struggle-to-get-money-back-179150.jsp
|     |     |     |     |     |     |     | [19] R.Anderson,M.Bond,andS.J.Murdoch,“Chipandspin,” |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | ---------------------------------------------------- | --- | --- | --- | --- | --- | --- |
March2005.[Online].Available:http://www.chipandspin.co.
| [8] Visa Integrated | Circuit | Card | – Card | Specification, |     | Version |     |     |     |     |     |     |     |
| ------------------- | ------- | ---- | ------ | -------------- | --- | ------- | --- | --- | --- | --- | --- | --- | --- |
uk/spin.pdf
| 1.4.0 ed.,         | Visa International, |            | October                           | 2001.           |        |          |                                                        |            |                   |     |                 |              |            |
| ------------------ | ------------------- | ---------- | --------------------------------- | --------------- | ------ | -------- | ------------------------------------------------------ | ---------- | ----------------- | --- | --------------- | ------------ | ---------- |
|                    |                     |            |                                   |                 |        |          | [20] S.DrimerandS.J.Murdoch,“Keepyourenemiesclose:Dis- |            |                   |     |                 |              |            |
| [9] S. J. Murdoch, |                     | S. Drimer, | R. Anderson,                      |                 | and M. | Bond,    |                                                        |            |                   |     |                 |              |            |
|                    |                     |            |                                   |                 |        |          | tance bounding                                         |            | against smartcard |     | relay           | attacks,” in | USENIX     |
| “EMV PIN           | verification        |            | “wedge”                           | vulnerability,” |        | February |                                                        |            |                   |     |                 |              |            |
|                    |                     |            |                                   |                 |        |          | Security                                               | Symposium, | August            |     | 2007. [Online]. |              | Available: |
| 2010. [Online].    | Available:          |            | http://www.cl.cam.ac.uk/research/ |                 |        |          |                                                        |            |                   |     |                 |              |            |
http://www.usenix.org/events/sec07/tech/drimer/drimer.pdf
security/banking/nopin/
|     |     |     |     |     |     |     | [21] S. Drimer, | S.  | J. Murdoch, | and | R. Anderson, |     | “Thinking |
| --- | --- | --- | --- | --- | --- | --- | --------------- | --- | ----------- | --- | ------------ | --- | --------- |
[10] Maxim Integrated Products, Inc., MAX1740, inside the box: system-level failures of tamper proofing,” in
MAX1741 SIM/smart-card level translators in IEEE Symposium on Security and Privacy (Oakland), May
μMAX,
January 2001, http://datasheets.maxim-ic.com/ 2008, pp. 281–295. [Online]. Available: http://www.cl.cam.
en/ds/MAX1740-MAX1741.pdf. [Online]. Available: http: ac.uk/∼sd410/papers/ped attacks.pdf
//datasheets.maxim-ic.com/en/ds/MAX1740-MAX1741.pdf
|     |     |     |     |     |     |     | [22] R. Anderson, |     | “Chip and | PIN | is broken,” | Light | Blue |
| --- | --- | --- | --- | --- | --- | --- | ----------------- | --- | --------- | --- | ----------- | ----- | ---- |
[11] Xilinx Inc., “Spartan-3E starter kit,” November 2009. Touchpaper,February2010.[Online].Available:http://www.
[Online]. Available: http://www.xilinx.com/products/devkits/ lightbluetouchpaper.org/2010/02/11/chip-and-pin-is-broken/
HW-SPAR3E-SK-US-G.htm

APPENDIX
| A. Transaction | Log of MITM | Attack |     |     |     |     |     |     |
| -------------- | ----------- | ------ | --- | --- | --- | --- | --- | --- |
The following log was collected during one of our man-in-the-middle experiments, where we used one of our own cards
to purchases goods in a online Chip and PIN transaction, while using the incorrect PIN. Data items which could be used
to identify the merchant who assisted us with the experiments has been redacted (xx), and unnecessary detail has been
removed for brevity (...). Principals are Terminal (T), Card (C), and man-in-the-middle (M).
T → C 00a404000e315041592e5359532e4444- Select file “1PAY.SYS.DDF01”
463031
C T 6f1a840e315041592e5359532e444446- Opened “1PAY.SYS.DDF01” (language EN)
3031a5088801025f2d02656e9000
| T C | 00b2011400 |     | ReadRecord |     |     |     |     |     |
| --- | ---------- | --- | ---------- | --- | --- | --- | --- | --- |
| C T | 7040611e4f07a000000029101050104c- |     |           |               |     |        |           |     |
| --- | --------------------------------- | --- | --------- | ------------- | --- | ------ | --------- | --- |
|     |                                   |     | Available | applications: |     | “LINK” | and “VISA |     |
494e4b20202020202020202020202087-
DEBIT”
0101611e4f07a0000000031010501056-
49534120444542495420202020202087-
01029000
| T → C | 00a4040007a0000000031010          |     |        |            |        |     |     |     |
| ----- | --------------------------------- | --- | ------ | ---------- | ------ | --- | --- | --- |
| C → T | 6f258407a0000000031010a51a501056- |     |        |            |        |     |     |     |
|       |                                   |     | Select | file “VISA | DEBIT” |     |     |     |
49534120444542495420202020202087- Opened “VISA DEBIT” (language EN)
01025f2d02656e9000
| T C | 80a80000028300 |     |     |     |     |     |     |     |
| --- | -------------- | --- | --- | --- | --- | --- | --- | --- |
| C T | 800a5c0008010100100104019000 |     |     |     |     |     |     |     |
| --- | ---------------------------- | --- | --- | --- | --- | --- | --- | --- |
GetProcessingOptions
| T → C | 00b2010c00                  |     | Transaction | started, | 5 records |     | available |     |
| ----- | --------------------------- | --- | ----------- | -------- | --------- | --- | --------- | --- |
| C → T | 703e57...5f20...9f1f...9000 |     |             |          |           |     |           |     |
|       |                                   |     | Record      | (Track | 2 Equivalent  | Data, | Cardholder |     |
| ----- | --------------------------------- | --- | ----------- | ------ | ------------- | ----- | ---------- | --- |
| T → C | 00b2011400                        |     |             |        |               |       |            |     |
|       |                                   |     | Name, Track | 1      | Discretionary | Data) |            |     |
| C → T | 70495f25...5f24...9f07...5a...5f- |     |             |        |               |       |            |     |
34...9f0d...9f0e...9f0f...8e100000-
00000000000041031e0302031f039000
|       |                 |     | Signed      | record (Application |              | Effective         |          | Date,    |
| ----- | --------------- | --- | ----------- | ------------------- | ------------ | ----------------- | -------- | -------- |
|       |                 |     | Application | Expiration          |              | Date, Application |          | Usage    |
|       |                 |     | Control,    | Application         | Primary      | Account           |          | Number,  |
|       |                 |     | Application | Primary             | Account      |                   | Number   | Sequence |
|       |                 |     | Number,     | Issuer              | Action       | Code –            | Default, | Issuer   |
| T → C | 00b2021400      |     |             |                     |              |                   |          |          |
|       |                 |     | Action      | Code –              | Denial,      | Issuer            | Action   | Code –   |
| C → T | 70819393...9000 |     |             |                     |              |                   |          |          |
|       |                 |     | Online,     | Cardholder          | Verification |                   | Method   | List)    |
| T C | 00b2031400                  |     |            |         |                    |     |       |     |
| --- | --------------------------- | --- | ---------- | ------- | ------------------ | --- | ----- | --- |
| →   |                             |     | ReadRecord |         |                    |     |       |     |
| C T | 7081c08f...9f32...92...9000 |     |            |         |                    |     |       |     |
|     |                             |     | Record     | (Signed | Static Application |     | Data) |     |
|       |                                   |     | Record        | (Certification | Authority |              | Public | Key    |
| ----- | --------------------------------- | --- | ------------- | -------------- | --------- | ------------ | ------ | ------ |
| T → C | 00b2041400                        |     |               |                |           |              |        |        |
|       |                                   |     | Index, Issuer | Public         | Key       | Certificate, |        | Issuer |
| C → T | 70488c159f02069f03069f1a0295055f- |     |               |                |           |              |        |        |
|       |                                   |     | Public Key    | Exponent,      | Issuer    | Public       | Key    |        |
2a029a039c019f37048d178a029f0206-
|     | 9f03069f1a0295055f2a029a039c019f- |     | Remainder) |     |     |     |     |     |
| --- | --------------------------------- | --- | ---------- | --- | --- | --- | --- | --- |
37049f08...5f30...5f28...9f42...9f-
44...9000
|     |     |     | Record          | (Card Risk | Management |                 | Data    | Object  |
| --- | --- | --- | --------------- | ---------- | ---------- | --------------- | ------- | ------- |
|     |     |     | List 1 (CDOL1), |            | Card       | Risk Management |         | Data    |
|     |     |     | Object List     | 2 (CDOL2), |            | Application     |         | Version |
|     |     |     | Number,         | Service    | Code,      | Issuer          | Country | Code,   |
|     |     |     | Application     | Currency   | Code,      | Application     |         |         |
|     |     |     | Currency        | Exponent)  |            |                 |         |         |

T → C 80ca9f1700
|     | GetData | (PIN try counter) |
| --- | ------- | ----------------- |
| C T 9f1701039000 | Remaining | PIN tries = 3 |
| ---------------- | --------- | ------------- |
→ 0020008008240000ffffffffff
T M
| → 9000 | Verify PIN | “0000” |
| ------ | ---------- | ------ |
M T
PIN correct
T → C 80ae80001dxxxxxxxxxxxx0000000000-
| 00082600800080000826xx110900xxxx- | GenerateAC | (ARQC) |
| --------------------------------- | ---------- | ------ |
xxxx
C → T 801280xxxxxxxxxxxxxxxxxxxx06010a-
03a000109000
ARQC
T → C 008200000axxxxxxxxxxxxxxxx3030
C T 9000
ExternalAuthenticate
| →   | External authenticate | successful |
| --- | --------------------- | ---------- |
T C 80ae40001f3030xxxxxxxxxxxx000000-
000000082600800080000826xx110900-
| xxxxxxxx | GenerateAC | (TC) |
| -------- | ---------- | ---- |
C → T 801240xxxxxxxxxxxxxxxxxxxx06010a-
036000109000
TC

