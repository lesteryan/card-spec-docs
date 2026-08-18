---
title: "Integrated Circuit Cards, Tags and Tokens: New Technology and Applications"
standard: N/A
version: "1990"
publisher: BSP Professional Books
topic: Smart card technology including biometric identification, security protocols, and token applications
---

## Chapter 7: Automated Personal Identification Methods for Use with Smart Cards

**JOHN R. PARKS** (J R P Consultants)

The PIN is insecure. Biometric measurements on card holders are needed to confirm their rights of possession.

### 7.1 Introduction

The  validation  of  a  claimed  identity  or  claim  to  represent  some  third  ·
party has historically depended on one or more of four characteristics of
the  person presenting  themselves.  These  are:

(1)  some  recognisable  thing  that  he  has,  e.g.  a  key,  a  ring,  a  personal
sign (signature), a card (magnetic, smart or otherwise), etc.  In short a
token.

(2)  some  piece  of knowledge  known  only  to  authorised  persons,  e.g.  a
password (PIN),  intimate personal detail  (mother-in-law's sister's car
registration  number,  or something  simpler!),  etc.

(3)  some  inimitable  characteristic of a  physical  nature,  e.g.  fingerprints,

facial  features,  hand  geometry  etc.

( 4)  some  characteristic  behaviour,  e.g.  speech  pattern,  gait,  writing

dynamics,  etc.

#### 7 .1.1  Tokens  and thlngs  possessed

The problem with using tokens  to validate a  claimed identity is  that such
tokens can be obtained by impostors, by finding,  stealing, coercion, deceit
or collusion.  According to the uniqueness and technology involved tokens
can,  more  or  less  easily,  be  copied  or  counterfeited.  A  token  once

'detached'  from  its  rightful  owner  has  clearly  compromised  the  security
system which depended on it.  Unless widely duplicated the risk is however
limited  to  the  new  holder.

The  credit  card  is  the  best  known  and  most widely  used  token  today;
recognising  its  vulnerability  the  card  is  often  supported  by  'something
known'  i.e.  the  ubiquitous  Personal  Identification  Number  (PIN).  The
snags  with  PINs·  are  well  known  though  they  are  still  the  preferred
method for cash access purposes at autotellers.  In a  complex modern life
any individual has several cards each with  a different associated PIN. The
problem of remembering the number which supports each card is significant
and  often  (frequently)  solved  by  writing  down  the  number  or  a  simple
coding  of  it  and  storing  it  in  close  proximity  to  the  card.  There  are
documented accounts in the USA of a large proportion of recovered 'lost'
cards having  the  associated  PIN written  on them.

The advent of the 'watermark' magnetic card made 'skimming' (transfer
of data  from  one  to  one or many  other cards)  more  difficult  as  the card
stock is validatable and very difficult to counterfeit, though this would not
immediately  prevent  collusive  µse  of  two  or  more  watermarked  cards.
The  so-called  'smart  card'  or  'IC  card',  the  central  topic  of  this  book,
brings  a  further  dimension  to  card  tokens,  namely  their  inbuilt  and
tamper resistant  'intelligence',  and  also  the extreme difficulty of counter
feiting  them.

However, no matter how intelligent a token is,  it is  still independent of
its valid user and can be 'obtained', by fair means or foul, and is dependent
on associated knowledge  in  the  user  to  'activate'  it.  Such knowledge  can
similarly  be  'obtained'.

#### 7 .1.2  PINs  and  other  knowledge

In  a  face  to  face  interrogation  the  bona  tides  of  a  person  presenting
himself and claiming a particular identity can be tested by cross-questioning
him on the basis  of personal details  including  knowledge of specific  facts
which  the  inquisitor  knows  that  the  presenting  person  also  knows.  If
taken to sufficient depth and in time then such methods can be secure and
impostors detected. However their use in a day-to-day commercial context
would be unrealistic where speed is generally of the essence.  Some recent
work in Japan has attempted to mechanise this Q/ A interrogative approach
[1].

Secure  commercial  techniques  have  been developed  for  validating  the
authenticity  of  (coded)  messages;  systems  of  numeric  'passwords'  have
been  devised  and  encryption  techniques  for  protecting  communication
channels  are  well  known,  these  are  described  elsewhere  in  this  book.
There are also  simpler methods based on the  knowledge of a  simple four

or five  digit number to support a presented token, the ubiquitous Personal
Identification  Number  (PIN)  or  its  counterpart  for  access  control  the
Personal Access Number (PAN). These are only useful to protect modest
value  because  their intrinsic  security  is .not very high.

As  already  mentioned,  the practical  problems  of remembering  several
multidigit numbers are often overcome by writing the numbers down and
storing this  record close to the relevant cards.  Banks are still very depen
dent on  simple  PIN systems  but have  eased  the  user's  memory  problem
somewhat  by  allowing  him  to  invent  his  own  number.  This  eases  one
problem but creates others  in  that  numbers  invented  are likely  to relate
closely to the individual (e.g. birthdate (self or spouse), telephone number,
etc.)  and to  be used as  'universal PIN numbers' for  all the cards  held  by
that individual.  Non-random numbers are likely to be more easily guessed
or observed;  universal  numbers  once  'cracked'  then  compromise  all  that
individual's  cards.

There  is  therefore  a  place  for  automatic  techniques  to  verify  the  pre
senter of a  token  as  well  as  to  verify  the  token.  The  rest  of this  paper
concentrates on this possibility with  no further comment on the design  of
tokens  or of the  use  of 'knowledge'  to  support them.

#### 7 .1.3  Automatic Perno.11al  Ide.11tificatfo.11  (API)

The topic of automatic verification of claimed identity or of direct recog
nition  of  persons  has  been  current  for  at  least  15  years,  for  example,
palmprints (Palmguard 1969), fingerprints (IBM 1965), speech (IBM 1967),

· and  signatures  (Connetta  1969)).

After several years research commercial products have emerged during
the  past  decade,  e.g.  Identimat  (1978),  Qsign  (1982).  More  recently  a
spate  of products  have  appeared  and  an  API  vendors'  trade  association
has  emerged  in  the  USA.

Several signature-based systems using dynamic signatures, i.e.  using the
dynamic  as  well  as  pictorial  nature  of  a  signature  as  it  is  written,  have
been developed (Quest, AITSL, Signify,  Confirma).  There are also  some
systems  for  verifying  'cold'  or  static  signatures  for  use  in  for  example,
clearing cheques for payment (ROCC, AutoSig). IBM have been working
on a dynamic signature verification system continuously for some 15 years
and  are widely  rumoured  to  be  releasing  a  product  'soon'.

Fingerprintlf,ystems for commercial (Fingermatrix, Thumbscan, Identix)
or forensic  (De La Rue Printrak, NEC,  Morpho)  purposes are available.
Retinal patterns  of blood  vessels  (EyeDentify)  are  used  for  high  security
low  throughput  access  control.  Hand  geometry  (Stellar  (IDENTIMAT),
Recognition  Systems  Inc.)  and  palmprints  (Palmgµard)  find  favour  for
mass  access  control.  Keystroking  rhythms  (BioAccess)  at  the  keyboard

offer  a  method  for  continuously  verifying  the  user  of  a  terminal.  Much
has  been  written  about  voice-based  systems  and  some  useful  demon
strations have been staged (though generally for security applications and
behind  closed  doors);  two. commercial  products  are  available  (ECCO,
Votran).  Facial  recognition  continues  to  be  researched  but,  so  far,  no'
commercial system is  yet  on offer.

#### 7.1.4  Alllatomy,  and performance specification and measurement

Before  describing  individual  approaches  and methods  of API it is  useful
to outline the anatomy of any API system in schematic form  (Figure 7.1).
The general form begins with an input transducer to capture the property
being  used  for  verification;  i.e.  a microphone for  speech,  xy digitiser  for
written signatures, video-camera for fingerprints etc. The transducer output
signal is  then subject to  signal  analysis.  After analysis  the signal  changes
for  the  process  of  enrolling  new  users  or  for  live-use  with  previously
enrolled  users.  The  enrolment  algorithm  manages  the  collection  and
storage of reference inputs from the enrollee.  In live-use these references
are  used  in  a  comparison  process  to  assess  the  mismatch  between  an
offered  specimen  and  the stored  references.  A  decision  mechanism  then
either accepts the specimen.against the references, requests another speci
men, or, after repeated unsuccessful attempts rejects the user. This decision
mechanism  is  often  part  of  the  host-system,  this  is  discussed  further
below.

Clearly before a potential user of an API device  can proceed he has to

,_,_ ___  ~D

Enrolment
algorithm

,....._---~·C

r ' - - - - - , ,B

A

Stored
customer
reference
characteristics

Jn put
device

Signal
analysis

Enrolment

Live  use

'

r---
-t

-

___ _

.---~-'---,

Comparison  f--:.._,.-<

Interface to
application system

J --

Yes
(Accept)

>-- Doubtful
(Retry)

No
(Reject -
system assistance)

Fig.  7.1  Biometric  system  schematic.

be admitted to the system through an enrolment process, subsequent live
use  of  the  system  then  refers  to  the  results  of  this  enrolment  process.
Effective management of the security of the enrolment process is  manda
tory  if the total  system  security is  to  be of a  high  order.

Thus  all  API  systems  have  two  aspects  to  their  operation,  namely
enrolment, and live-use.  The enrolment process requires the collection of
one  or  more  certified  examples  of  the  verification  phenomenon  being
·employed (speech sample, fingerprint,  signature,  or whatever) to be pro
vided by the person being enrolled.  These reference inputs can be stored
individually  (fingerprints)  or,  more  generally  as  the  statistical properties
of  the  provided  set  of  nominally  identical  inputs.  These  references  are
stored with other user information  - possibly withill  his  'smart card'.  In
live-use these references are recovered upon the user claiming an identity,
and  he  is  then  challenged  to  reproduce  the  action  used  to  generate  the
references.  Comparison of this specimen with the stored references yields
a  value  indicating  the  degree  of mismatch  of the specimen.

If the  mismatch  is  small  enough  then  the  user  can  be  allowed  the
facility  being  sought,  or he  can  be refused  if the  mismatch  is  excessive.
Refusal  would  generally be the result after allowing  one  or more further
unsuccessful  attempts  to  produce  a  satisfactory  match  with  additional
specimens.

Assuming  that  the  application  being  protected  through  the  use  of  an
API  (sub)system  is  one  for  monetary  value  transfer  then  the  degree  of
mismatch judged to be tolerable is  modified by such system considerations
as  the  value  of the transaction,  the  value  of the client  and  other aspects
including the history of attack of that user's  'account'.  It follows  that this
judgement has to be made by  the host  system  based upon the quantified
assessment,  by  the  API  device,  of  the  mismatch  existing.  For  simpler
tasks  such  as  access  control  where  only  an  unmoderated  decision  is
possible  the  decision  threshold  would  normally  be  incorporated  in  the
API device.

In  discussing  performance  of  the  various  API  devices  there  are  two
characteristics  which  have  to  be  specified.  These  are  the  type  1 or false
rejection error rate (i.e.  the 'insult rate' when the genuine user is refused);
and  the  type  2  or false  acceptance  error rate  (i.e.  the  'penetration'  rate
when  an  impostor  is  accepted  as  genuine).  These  characteristics  are
illustrated  in  Figure  7 .2.  It is  clear that  the  two  error characteristics  are
opposed,  and that one can be reduced at the cost of increasing the other.
This trade-off is  effected by adjusting the tolerance setting applied to  the
mismatch value (and also by the number of retries allowed if first attempts
fail).  The  curves  shown  are  for  illustrative  purposes  only  and  do  not
represent the detailed behaviour of any particular device.  Apart from  the
two classical error rates indicated there is  a third characteristic which has
significance  in  API  devices  based  on  user  behaviour,  such  as  speech  or

Type  1 errors

Type 2 errors

False rejection

Forgery acceptance

Zero  effort
forgery  .
,/

_,,,,_/,/,/

?

- - - - - - - - - ; / - equal-error point

_______ .,,,,.

(Tight)

Tolerance  setting
Reducing  false  rejection  rate

(Slack)

Fig.  7 .2  False reject/false  acceptance  trade-off.

written  signatures;  this  is  the  zero  effort  error  rate  obtained  when  an
arbitrary  action  is  offered  rather  than  an  explicit  attempt  to  forge  or
mimic a target object, i.e. an arbitrary spoken phrase or scribbled writing.
Measurement  of the  performance  of API  systems  is  a  subject  fraught
with  problems,  in  common  with  most  other  man-machine  interaction
situations. In this particular context the usual method of evaluating perform
ance  is  through  user  or  field  trials.  While  a  well  conducted  field  trial,
hopefully  managed  by  an  organisation  independent  of the  supplier,  can
give  a  good  indication  of the  performance  obtainable  in  the  specific  ap
plication  tested,  the  validity  of  the  results  in  any  other  situation  with
another  user  population  is  questionable.  The  problems  of  comparing
dissimilar devices in different applications with a different user population
are  not  well  understood.  There  have  been  attempts  to  take  a  statistical
approach  in  estimating  the  achievable  performance  of  a  given  system.
This  is  an  obvious  ploy  in  measuring  the  change  in  behaviour  of  a
developing experimental system using the same database of input 'signals',
but in spite of its more scientific basis such techniques are still  dependent
on a user situation to validate  the model and cannot accurately reflect the
change in performance due to change of application site, user population
motivation  of  users  or  the  control  of  the  experiment.  Caution  must
therefore  be  exercised  in  comparing  quoted  performance  figures.  Com
mercial  pressures  can  lead  to  overly  optimistic  extrapolation  from  very
limited  (supplier)  trials.

In  the  USA  there  have  been  several  comparative  exercises  (MITRE
Corp.,  Sandia  Labs)  aimed  at  determining  the  performance  of  (near)

commercial  systems for  possible  use  by  US  armed forces.  These  are  the
most objective figures  available but are limited to what was  judged to  be
the  state-of-the-art  at  the  time  the  tests  were  mounted.  This  topic  is
explored  further  later in  this  paper.

There is  then, much activity in the laboratories and a range of products

available.

#### 7 .1.5  Product development

It is  no surprise that the major efforts in  this field,  judged by the volume
of literature  in  evidence,  are  to  be  found  in  the  USA with  major  firms
such  as  IBM,  Rockwell,  TRW,  Sylvania  and  Westinghouse  much  in
evidence  plus  a  plethora of small entrepreneurial companies,  some  spun
off from institutions such as  SRI and TRW.  Activity is  also evident in the
UK,  Japan,  Canada,  Israel,  France,  West  Germany  and  Scandinavia.
European firms have acquired some US technology - De La Rue Printrak
exploits  Rockwell International technology and Siemens have bought out
Threshold Technology Inc.  Over a hundred firms,  institutions and govern
ment  agencies  worldwide  have  been  identified  as  having  or  having  had
substantial  activity  in·the topic of API  (see  section 7.8).

For  commercial  application  of  API  devices  in  other  than  specialist
applications it is  essential that the devices  be user friendly,  offering little
offence  or  insult  to  the  user  through  rejecting  him,  and  that  they  be
economic, in most instances this means very cheap if the devices are to be
used in  large  numbers  in  support  say  of ATMs.

While the processing power to support a particular technique is relatively
cheap  and  abundantly  available,  the  input  transducer  is  often  complex
and hence expensive.  For instance the input transducer for a facial recog
nition  or  fingerprint  system  is  in  essence  a  TV  camera  and  associated
optical components which are relatively expensive;  the input microphone
for  a  speech-based  system  is,  on the  other hand,  cheap.

There are also  social niceties which have to be observed in a system for
use  by  the  general public  (or valued  customers).  The  authorisation of a
cash debit by signature is  conventional and unexceptionable; the use of a
fingerprint  with  its  overtones  of criminality  may  not  be  received  well.

### 7.2  PHYSICAL FEATURES

This group of API methods exploit the fact that all  people have a variety
of uniquely identifying features in their physique.  Personal recognition of
known individuals through their characteristic stance or facial appearance
is  a  common  exp~rience. Their  use  is,  and  has  been  for  many  years,  a

basis  for  proving  identity.  Fingerprints  are  a  classic  example,  though  in
passing;  it  is  worth  commenting  that  the  forensic  use  of fingerprints  is
used  at  least  as  much  to  break  aliases  as  to  identify miscreants  through
scene-of-crime  prints  (partials).  Other  forensic  methods  regularly  use
body  fluids,  hair  and  other  material  samples,  and  dental  state.  'Mug
shots' are used in police records and on identity cards of all sorts whether
for  claiming  advantageous  travel  fares  or  on  formal  documents  such  as
passports  and  other official  instruments.

Forensic methods  are  not generally  adaptable  to  commercial use  on  a
day-to-day  transaction  basis  and  will  not  be pursued  in  any  depth  here.
All such systems depend upon human interpretation which often includes
a variety of other inferences about the suspected intent or purpose of the
individual being investigated.  Automatic systems have no such secondary
information unless  two  or more methods  are  explicitly  combined.

The  variety  of physical  characteristics  which  have  been suggested  and
investigated  for  automation  is  extensive.  The  list  of candidate  characte
ristics  include.

(1)  Facial features,  full  face  and profile
(2)  Fingerprints
(3)  Palmprints
( 4)  Footprints
(5)  Hand geometry  (shape)
(6)  Ear (pinna)  shape
(7)  Retinal blood vessels
(8)  Striation  of the  iris
(9)  Surface  blood vessels  (e.g.  in  the wrist)
(10)  Electrocardiac waveforms.

#### 7.2.1  Facial featw-es

There  are  a  variety  of systems  for  constructing  facial  images  in  use  by
police authorities e.g. Identikit, SIGMA/IRIS, [2]  but there are no known
automated  systems  in or near comJilercial  products  which  base  personal
verification  on the  analysis  of facial  images.

There  are  however,  significant  activities  evident  in  the  literature  of
attempts, largely in academic institutions, to devise methods for describing
faces.  The  activity  is  purely  scientific  and  aimed  at developing  the  basic
(AI)  techniques  for  deriving  usable  facial  descriptions.  The  best  results
reported under rather favourable conditions,  using 121  subjects, are from
Case  Western  Reserve  University  [3]  who  claim  a  false  rejection  rate
(FRR)  or Type  1  error rate  of 4%  and  essentially  zero  false  acceptance
rate  (FAR)  or Type 2  errors.

#### 7.2.2  Finger  and palmptints

The  literature  on  finger  and  palmprint  technology  is,  curiously,  largely
confined  to  patent  documents  which  .contain  little  if  anything  on  per
formance attainable. Most of the material relates to analysis of fingerprints
for  forensic  purposes  and  is  usually  only  semiautomatic,  i.e.  a man  aid.
Firms which clearly major in forensic systems include: Fingermatrix (active
from  1970  to  date),  Sperry  Rand  (active  from  1973  to  1978),  Rockwell
International  (work,  products  and  further  development  now  taken  over
by  De  La  Rue  Printrak,  active  from  1976  to  date).  There  were  also  a
number  of  short  lived  activities  in  the  late  1960s  to  early  1970s  in  the
USA and Europe in the early days of development of pattern recognition
technology  often  using  optical  processing  - many  salutary  lessons  were
learnt  at  this  time!  Late  arrivals  on  the  scene  include  Logica  and  CAP
(1985,  both  supported  by  the  UK  Home  Office),  Siemens  1980  [4],
Fujitsu  1985,  NEC  1980  [5]  and  a  major  exercise  by NBS  between  1982
and  1985  [ 6].

Substantial  academic  work has  recently  been published  by  !senor and
Zaky,  1986  [7]  on  topological-graph  representation  of  fingerprints  in
which all individual ridges are characterised with their topological relation
ships to adjacent ridges.  This work appears to be the most thorough going
approach of recent times with  a real chance of overcoming problems due
to distortion of the prints associated with geometrically matching spatially
distributed minutiae.  The graph representation of a significant fraction  of
a  fingerprint  is  likely  to  be  very  extensive.  Regrettably  the  authors  give
no indication of the computing power needed to implement their approach,
either in  volume  or run-time  terms,  though  they  are clearly  substantial.
It is  therefore  a  contribution  to  the  forensic  interests in fingerprints  and
not easily  adapted for  low  cost  requirements.

De  La  Rue/Rockwell  are  the  largest  supplier  of  forensic  systems  -
some  35  out  of  40+  installed;  NEC  is  in  second  place.  These  highly
expensive  forensic  systems  will  not be discussed  further  here.

Entrants to the (much) lower cost API device development and market

include:

e  Sibany Mfg Corp,  1966 [8].  An integral geometry approach of supreme

optimism.

11>  Stellar Systems  1983  [9].  A  primitive system for  comparing local patch

(density)  of a  certified  and  test  fingerprint.

11>  Identix  1985  [10].  Have  developed  an  optical  system  for  scanning  a

curved  (270°)  longitudinal  area  of  a  fingertip.

•  Fingermatrix 1984  [11].  Direct  comparison  of small  areas  of prints  by
correhition  under  scanned  translation  to  accom.modate  misplacement
and distortion.

•  ThumbScan.

Of  these,  Fingermatrix,  Thumbscan  and  Identix  are  currently  offering
products.·

Palmprints  have  been  explored  as  an  alternative  to  fingerprints.  An
early system proposal from IBM in 1977 [12]  used mechanical 'probes'  to
. determine the 2D surface contour of a hand.  Palmguard have been active
since  1971  [13]  and  have  products  on  the  market.  The  palm  offers  not
only a much larger test object but also  a system of crease lines which are
at  once  simpler  to  analyse  and  less  in  number  than  the  ridges  of  a
fingerprint  but  are  acceptable  as  sufficiently  characteristic  of individuals
for  the  purpose  of APL

#### 7 .2.3  Hand shape

The product IDENTIMAT currently available from Stellar Systems Inc.,
San  Jose,  Ca.  [14]  has  been on  the  market  from  changing  sources  since
1978.  It has probably the biggest installed equipment base of any method
of API,  with  over 300  units in the field  for up to 7 years.  Such literature
as  there  is  implies  an  equal  error  rate  (i.e.  FRR  =  FAR)  of  the  order
0.1%.

The  Identimat product was  generally used for  access  control though  it
is  known  that  the  US  Army  trialed  the  device  in  support  of pay  cheque
encashment  security  (against  impersonation)  in  1984.

Mitsubishi Denki appear to have entered the field  in  1983  [15]  with an
overhead  illuminated  hand  silhouette  system.  No  significant  details  are
available  on  the  Mitsubishi  device.

#### 7 .2.4  Ear shape

The  shape  of the  pinna  (external  ear structure)  is  seen  to vary  between
individuals and could perhaps form the basis for  a PI  technique, but little
if  anything  is  known  about  the  uniqueness  of  pinnae  shape.  Methods
which  suggest  themselves  for  testing  the  shape  of  individual  pinnae  are
optical image processing and acoustic measurements. There are from time
to  time  conjectures  that  the  internal ear  generates  sound  as  part  of the
action  of sound  analysis  (parallels  with  optical  holography?}.  The  most
recent  conjecture  appeared  in  The  New  Scientist  1983  [16].  No  work  on
this  possibility  is  evident.

#### 7 .2.5  Retinal/iris  patterns

The  analysis  of patterns of blood  vessels  on  the  retina  has  been evident
since  1977 when intellectual property was  registered  by  Eye-D  Develop
ment  II  Ltd,  and  finally  manufactured  by  EyeDentify  Inc  in  1985  (17].

Integrated· Circuit  Cards

The EyeDentification System-7.5  access control system verifies users by
scanning  the  pattern  of  blood  vessels  of  their  retina.  This  pattern  is
claimed  to  be  stable  after  infancy  and  unique  to  each  individual (in the
same way as  a fingerprint?).  An optical system using a low powered infra
red LED scans  an annular  ring  of the retina centred on the fovea  (align
ment is  achieved  by requiring  the user to  focus  on and align  two  sighting
marks).  The  analogue  signal  from  this  ring  is  reduced  to  a  binary  form
and a code of 40 bytes (320 bits) generated (indicating an angular resolution
of  the  order  1  degree).  The  earlier  patents  on  the  device  describe  two
concentric· scans  centred  on  the  fundus  of  the  eye  where  blood  vessels
enter the eye but the active participation of the user eases the problem of
locating  the  fundus  automatically.

False  acceptance  rate  is  claimed  to  be  0.0001 %  and  false  rejection
better than  0 .1 % . It is  not clear how  the false  acceptance error rate was
measured.  Clearly  to  prove  a  performance  of parts  in  a  million  several
million verifications have to be performed; it is understood that the figure
is  obtained by theoretical  extrapolation  from  field  trials.

This device requires considerable skill/training of the user and is clearly
intended  for  high  security  closed  population  access  control  where  it  is
highly  successful,  though  expensive.

In  the  search  for  new  methods  of personal  identification  it  is  conjec
tured that the striations of the iris are essentially unchanging with time for
any individual and vary widely in  their pigmentation, intensity and struc
ture  between  individuals.  No  work  is  in  evidence  on  this  possibility.

#### 7.2.6  Electrocaurclliac  waveforms

Work on this technique is  hinted at by SRI as  part of a multiclient project
proposal.  No  information is  forthcoming,  even  as  to  whether  the project
is  being pursued or not.  It is  known  that individuals do  show variation in
their  ECG  traces  but  this  variation  between  individuals  is  likely  to  be
confused  by  the  level  of  activity  of  the  individual  immediately  prior  to
being  tested  for  PI purposes.  While  instrumentation  exists  for  detecting
and  first  order  analysis  and  monitoring  of ECG,  this  approach  is  highly
conjectural for  API use  on  a routine  basis.

7 .2. 7  Surface blood  vessels

A  device recently patented by BTG [18]  describes  methods for  obtaining  ·
a one dimensional scan of blood vessels in the wrist or across the back of
the  hand.  It is  contended that such  distributions  are  characteristic of the
individual.  As  in. the retinal blood  vessel  system  there  appears  to  be  no

universally prescribed position for blood vessels though it is  assumed that
whatever pattern is  established is  fixed  for  a  substantial period  of years.
Subject  to  changes  due  to  thrombosis  or  other mechanical  disturbances
this  seems  intuitively  reasonable  but  has  not,  so  far  as  this  author  is
·aware,  been  subjected  to  scientific  tests.

### 7.3  BEHAVIOURAL  CHARACTERISTICS

This  group  includes  individual  behavioural  characteristics.  These  are
characteristic  actions  which  are  highly  learned,  are  performed  more  or
less  unconsciously  and  are  much practised.  They  are  real-time  in  nature
and  therefore include  a  measurement period during which the behaviour
of interest  is  monitored.  Being  behavioural  in  nature  the  methods  used
have to contend with variation in the individual's behaviour which may be
affected by environmental conditions  and distraction  as  well  as  the. state
of health  of the individual.  Behavioural functions  include:

(1)  Speech
(2)  Writing
(3)  Gait  and  Grasp
(4)  Keyboarding

#### 7.3.1  Speech  parameters

The use of speech to establish user identity has excited more interest than
any other form of user verification (also some activity for identification of
speaker in  order to  aid speaker independent  speech  recognition).

Applications  are  split  into  two  major  classes,  namely:

(1)  forensic systems to establish identity of suspects in criminal cases, e.g.

kidnap  case  phone calls,  blackmail  etC.

(2)  automatic  personal  identification  systems  for  use  in  e.g.  banking,

access  control  etc.

Forensic methods,  'Voice-print'  and the like,  are at best semiautomatic
and  generally implemented  in laboratory situations.  Such  techniques  are
controversial  and  have  been,  and  continue  to  be,  subject  to  substantial
attack by phoneticians  and other scientists for  their lack of scientific base
[19,  20,  21] ..  Though interesting,  this  subject is not relevant here  and will
not be pursued.  There  is  also  some  work  evident  on  detection  of stress
(e.g.  lie  detection)  through  voice  tremor  [22].

Speaker identification and verification has received substantial attention
by Texas Instruments [23],  Bell Laboratories  (24],  Threshold Technology

Integrated  Circuit  Cards ·

(now  a  subsidiary  of Siemens)  [25]  and  Philips  (Hamburg)  [26,  27,  28).
Significant  activity  and  prineipal  results  reported  date  from  mid  to  late
1970s.  Some product development has  been evident in the  1980s  (Identi
cator,  Votran  (using  TI  technology),  Computer  Gesellschaft  Konstanz
(i.e.  Siemens).

Other firms  and  University Departments are  also  in evidence but with
out much  depth.  These include IBM  [29],  Perkin  Elmer [30],  NCR [31],
Purdue  University  [32],  Tokyo  Shibaura  Denki  [33).  Publications  by
Westinghouse [34]  and University of Windsor,  Ontario [35]  are of particu
lar interesf as  they explicitly address the problems encountered in the use
of  noisy  and  distorting  channels  - dialled  lines.  Recently  workers  at
Carnegie-Mellon  University  [36]  have  shown techniques for  context  free
speaker  recognition.  This  is  significant  as  it  potentially  offers  a  method
for continuously verifying the user of a speech circuit, this may be necess
ary  to  detect  impersonation.

All techniques (except C-MU) rely on the use of a nominated utterance

as  the  test  object.

The four principal firms  in this field  have adopted different approaches;

@  TI based their work  on characterisation of (vowel)  segments in mono

syllabic  four  word  phrases.

G  Bell  used  temporal  features  derived  from  a  sentence-long  utterance

(12.5  s).

G  Threshold Technology/CGK used a technique based on formant features

of selected  words.

11  Philips  used  long-term  spectra  over complete  utterance  (12  s)

The  work  at  TI  and  Bell  appears  to  be  contemporary  with  the  'Speech
Understanding  Project'  mounted  by  DARPA  in  the  early  1970s  and  no
doubt  gained  much impetus  from  that  (over)  ambitious  project.

Most of the work reported has employed filter banks to perform initial
analysis of the speech waveform, other possible techniques staying entirely
in  the  time  domain  such  as  (multiple)  auto-correllation  have  not  been
reported for  PI;  they comment on the convenience of filters  plus rectifier
and  !pf for  the front-end.  Bell used  linear prediction techniques in their
early work.

Several  of  the  experiments  use  non-linear  time  warping  to  align  suc
cessive  utterances  from  users;  this  rather  expensive  technique  may  give
way  to  more  easily  computed  hidden  Markov  models  now  used  in  the
speech recognition world [e.g.  RSRE, 37)  but this has not yet penetrated
to  speaker recognition/verification.

While  more  work  is  evident  in  speech  than  for  example  signature
methods,  the  latter  report  much  more  thorough  field  trialling;  quoted
results  from  trials  are  comparable  for  the  two  though  speech  systems
appear  to  be  more  vulnerable  to  mimics  (let  alone  tape  recorders)  than
signature-based  systems.

In  comparing  the  performances  of different  speech  systems  it  is  again
necessary to note that tests are performed on different populations under
different  circumstances;  it  should  also  be  noted  in  comparing  speech
systems with  others,  particularly signature-based systems,  that the  simple
· impostor attack is not the same as  a forger's attack but corresponds to the
so-called  'zero-effort  forgery'  in  which  other  user's  (normal)  signatures
are used to attack·a specific user.  In a  speech-based system  the attack by
mimics  is  the  appropriate  attack  corresponding  to  a  forger  in  signature
systems.  A  more detailed description of published work on speaker verifi
cation is  given  in  the  appendices  to  this  paper.

#### 7 .3.2  Writing dynamics  and statics

We  must  distinguish  between  the  two  possible  signature  presentation
situations, namely static and dynamic.  The appearance of a signature on a
document in the  absence of the signer (as in an authorised cash transfer)
is  said  to  be  'static'  or  'cold'  and  the  signature  can  only be  treated  as  a
two  dimensional image.  In the  second  situation the  signer is  present  and
is  required  to write  a  normal  signature  on a  prepared surface,  or with  a
designated stylus. This surface or stylus measures the motion and pressure of
the writing stylus in real-time.  This  'dynamic'  situation is  under real-time
direction  by  the  system.

##### 7.3.2.1  Static  signature  verification
There  have  been  a  number  of  systems  and  products  for  automatically
comparing  stored  facsimiles  of  individual  signatures  with  a  presented
specimen,  for  example,  a  bank  teller's  desk  or  for  a  centralised  cheque
clearing  operation  [38,  39].

The  security  actually  achieved  with  static  signatures  must  be  open  to
question  as  it is  a  triyial  task,  given  a  modern photocopying  machine,  to
copy  a  signature  from  one  document  to  another.

##### 7.3.2.2  Dynamic signature  verification
The  user  writes  with  a  particular  apparatus  for  the  act  of signing.  This
may  be  either  an  instrumented  pen  (as  preferred  by  IBM  [40]  and  SRI
[41]  for  example)  or  an  instrumented  platten  on  which  the  document  to
be  signed  is  laid  during  signing,  e.g.  [42]  or  both  a  special  pen  and  a
platten  which  interact  (e.g.  Signify,  AITSL).

Instrumented  pens  variously  measure  the  force  applied  to  the  stylus
(e.g.  SRI)  and/or the  acceleration of the  pen in  two  or three orthogonal
directions including  the pen axis  (e.g.  IBM).  The instrumented platten is
typically  a  digitiser which is  either  pressure  activated  (Quest)  or couples
electrically  or magnetically  with  the  pen  (Signify,  AITSL).  Most  platten
devices measure the absolute position of the peh at frequent intervals and

yield an accurate and continuous representation of the position of the pen
during  writing.

Instrumented  pen  systems  are  responsive  only  to  the  first  or  second
derivative of the pen's motion (velocity or acceleration) and  are therefore
not capable  of absolute  positional measurement.  This  may  not be signifi
cant but  only the  digitiser  approach  gains  enough  information  about  the.
signature  to  reproduce it graphically  and  allow  absolute  spatial measure
ment of the writing  . The instrumented pen approach  can  measure vari
ation  in  writing  pressure  (rather  than  simply  pen-up  or  pen-down)  and
this may compensate to  some degreeJor the loss  of positional absolutes.
It is, of course, possible to combine the digitiser approach with mechan
isms in the pen or the platten to  also measure writing pressure.  Such  has
not been  used,  presumably for  cost  reasons.

The instrumented pen approach has the advantage that users will always
use  the  particular  writing  instrument  supplied  by  the  system,  but  even
with an estimated manufacture cost of $50 (IBM) the cost and interruption
of service if an instrumented pen is 'lost' or damaged is  an obvious hazard
and  effectively  excludes  the  use  of  such  an  approach  in  unsupervised
situations.

The  digitising  platten  on  the  other  hand,  has  to  cope  with  whatever
instrument  the  user  chooses;  though  the  user  is  generally  motivated  to
achieve  whatever  service  is  being  offered  and  will  probably  be  readily
persuaded to use  a preferred 'hard' writing instrument such as a ballpoint
pen.

A  number  of  low  cost  devices  have  been  proposed  for  extracting

information  on  the  dynamics  of writing.  For example:

®  J11e  velocity  of  a  writing  stylus  can  be  assessed  as  it  moves  over  a
document  resting  on  a  ruled  (ridged)  surface  which  includes  a  micro
phone in either the pen [43]  or the surface [44]  to pick up the resulting
'noise'  of writing.  A  pressure  sensitive  device  measuring  velocity  in  a
single dimension (i.e. vertical) intended for inclusion in a POS terminal
has  been proposed  [45].

®  Use  of  styli  incorporating  accelerometers  is  reported  fully  ·by  IBM

[46].

®  Instrumented  pens  measuring  the  three  orthogonal  forces  (vertical,
horizontal and  pressure)  induced in writing have been reported exten-
sively  by  SRI  [ 41]  and  others  [ 47].

®  Techniques  for  analysing  writing  pressure  alone  are  reported;  binary

pen-up  and  pen-down  signal  [47]  and  continuous  pressure  [48].

®  Several  techniques  are  described  which . exploit  magnetic  coupling

between pen and  platten  [49].

@)  Acoustic radar has been used at ETH, Zurich to track the motion of a

stylus  [50].

Descriptions  now  follow  of  several  methods  developed  for  dynamic
signature recognition which have been pursued and reported in substantial
detail.

There  are  two  fundamentally  different  approaches  to  writing-motion
.. analysis,  namely those which attempt to match the analogue waveform(s)
produced with known reference waveforms  (possibly exploiting the natu
ral  segmentation  of  the  waveforms  due  to  pen-down  or  pen-up  state
changes), and those which attempt to determine overall, holistic, measures
of a  signature  for  statistical matching  with  reference  values.

These  two  approaches  will  be  treated  separately.

Both  ETH  and  particularly  IBM  have  explored
Waveform  matching
this  approach over the last decade.  The following  remarks outline  a well
documented  experimental  situation  devised  by IBM  and  described  more
fully  in the  appendices.  Further work by Lew  also  of IBM [51]  indicates
further  benefit to be gained from  a  more  thorough understanding of the
kinematics  of writing  (but  requiring  more  instrumentation  of the  pen to
fully  determine  all  six  dimensions  of motion).

The  IBM  approach  uses  an instrumented-pen  [52,  53]  which  contains
two accelerometers and a tip-pressure transducer. The accelerometers are
mutually orthogonal and measure acceleration normally to the axis  of the
pen.  The pen is  of cylindrical form  thus making no demands on the user
with  respect  to orientation.  As the attitude of the accelerometers is  thus
undefined in use the signals from  them are combined during  a  (software)
signal  conditioning  process,  to  indicate  acceleration  with  rotational  in
variance  but  retaining  sign.  The  pressure  transducer,  like  the  accelero
meters,  is  piezo-electric  giving  an  analogue  output,  and  because  of  its
rigid structure imparts no additional 'feel'  to  the user (as is  the  case with
mechanical  switch  mechanisms  to  detect pen-down).

After initial signal  conditioning the  analogue signals  are sampled at 80

Hz into  eight  bits  per sample  per signal  channel.

In the most recent (and detailed) description of the IBM approach [46]
the  algorithms  used  for  comparing  signals  from  a  given  signature  with
those from a nominated target for verification are presented. All processing
is on the basis of waveform comparison, taking each segment individually,
with  adjustments  for  segments  of very  long  duration.

Signal analysis begins with examination of the pressure signal; segments
are separated and used as a basis for all further processing and comparison.
Segments  extending  for  more  than  0.7 s  are  artificially  segmented  and
components marked as  coming from  the beginning, end, or middle of the
large  segment.

Assessment  of the  similarity  of an  offered  signature  to  a  reference  is

based on a  set of five  measures:

Ml  Segment  alignment

M2  Pressure  correlation  -
M3  Acceleration  correlation
M4  Pressure  coherence  (based  on· the  spectral  density  of  the  pressure

signal)

MS  Acceleration  coherence  (using  spectral  density  of acceleration).

These  are  defined fully  in  the  appendix.

For  Ml  it  is  necessary  that  the  number  of  segments  are  the  same  in
specimen  and  reference;  this  condition  is  not  likely  to  be  met  reliably
from  one signing  to  another.  Accordingly  individual  segments  in  the
specimen may be merged (adjacently) or divided in such a way  that Ml is
minimised.  (This  is  done before  any  long  segments are  split  up).

The  Similarity  Measure,  SM,  between  a  specimen  and  a  reference

signature  pair is  computed  as:

SM=  ~Smi

Where  Smi  is  calculated  as  following:
(Mi  - MID;) 3
Smi  =  (HI;  - MIDi)3

(Mi  - MID;)3
Smi  =  (MID;  - L0;)3

in which MIDi, LOi and HI; are chosen by a mechanism which reflects the
expected values  of that measure  when applied to  a  body  of genuine  and
forged  signatures.  See  reference for  more details.

These  formulae  yield  an  index  which  indicates  the  degree  of  match
between  the  specimen  and  the  reference  signatures.  A  threshold  value
applied  to  this  index  then  adjudicates  acceptability  or  otherwise  of the
specimen.

References  for  each  individual  user  are  established  by  a  set  of  two

more  signatures which  are  collected from  a  user  at enrolment.

From these signatures two are selected as first and second references by
computing the SM for  each signature against every other signature in the
set collected.  Find the minimum of these maximum values.  Finally select
the  two  signatures that have  the  maximum  of the  hand  found  minima.

This technique is claimed to detect and accommodate users who present
two signature styles,  but can be confused by more than a single maverick
(e.g.  incomplete  or  otherwise  damaged)  signature. -If  a  maverick  is
detected  it is  discarded  and  a  new  pair selected  from  the  reduced  set.

In a practical enrolment situation some six sample specimen signatures  .

are  collected.  Apart  from  the  first  and  second  references  a  'bucket'  of
four more signatures is  maintained which  contains the four most recently
accepted signatures so  that a set of six is  always  available from  which the

two references can be selected. This mechanism ensures that user's graduai
changes  in  behaviour with  the  system  are  accommodated.

The decision  mechanism is  based  on the  SM values  obtained from  the
first  and  then  second  reference  or  if  either  is  only  marginally  rejected

· then the  signatures  in  the  bucket are  also  used.

In  order  to  increase  the  protection  against  successful  forgery  and  to
reflect the difference in the  degree of variability between users  a  number
of individual  parameters are  determined  at enrnlment (and subsequently
updated)  for  each  user  and  are  stored  with  his  references.  Namely,  the
length  of quiet  sections  for  lift-off  detection;  the  maximum  segment
length; the amount of translation needed to obtain acceptable correlation,
and some  ad  hoc factors  determined  empirically.

If an initial specimen  signature is  found  unacceptable  then  one or two

more samples  are  requested.  If they  also  fail  then  the  user  is  rejected.

In discussing  the measurement of performance IBM note  that all  users
should receive  a  similar level of service  however variable  their  signature
and  define  two  further  useful  factors  to  characterise  overall  system  per
formance.  These are  a  utilisation index indicating the cumulative percen
tage of a user's particular performance, and percentage of users with zero
errors;  again  detailed  in  the  appendix.

During  Autumn  1983  a  trial  was  undertaken  with  a  group  of  108
'manufacturing employees' in IBM's plant in Charlotte, NC.  After enrol
ment,  users  were  asked  to  sign  twice  daily  for  nine  weeks.  A  signing
session consisted of up to two  attempts while  standing  at  a  podium,  thus
mimicking a  POS situation.  Financial incentives were given  as  a  function
of performance.  Error rates obtained show false  reject (Type 1)  =  0.2%,
false  accepts  (Type  2)  =  0.6%.

Storage  required  for  the  references  is  non-trivial;  six  signatures  are
stored, three analogue signals from each for 12.5 s:  =  6  x  3  x  1000 bytes,
plus  the  individual's  parameters plus  other system overheads unspecified
say  19  K  bytes  altogether.  Later information  indicates  that  this  require
ment  has  been  reduced  to  about  1  Kbyte.  This  amount  of  storage  is
unlikely  to  be  an  embarrassment with on line  systems  or those using  an
IC card as a portable database, but would frustrate' a magnetic card-based
system.

De Bruyne at ETH has been active for  some  years in the  development
of  signature  verification  methods  using  a  modified  form  of  waveform
matching,  in  which  only  salient  features  are  correlated.  He  has  also
developed  a  novel  'acoustic radar'  digitiser  [54].

The  method  of  signature  analysis  used  depends  upon  the  (absolute)

timing  of several  series  of similar:  events.  Events  used  include:

(1)  Pen-down  pen-up
(2)  Isolated  reversal  of velocity  in  vertical  direction

(

(3)  Isolated  reversal  of velocity in horizontal  direction
( 4)  Coincidental reversal  in vertical  and zero  in horizontal  velocity
(5)  Coincidental  reversal  in  horizontal  and  zero  in vertical  velocity

Events  (4)  and  (5)  correspond to  cusps  for  example.
Time intervals of events from 5 ms to 20 s are recorded on a logarithmic
scale  of increment approximately 9%  giving  a  99  point scale.  References
.are  scored  as  mean  and  standard  deviation  on  this  log  scale  (9
increments  =  ±2.3 SD  range).

The  correlation  techniques  used  are  based  on  the  comparison  of the
string of timed events  obtained;  clearly  simple  correlation is  likely  to be
unreliable due to the missed or extraneous events.  'Losable' segments i.e.
those  not appearing in all  samples collected at enrolment,  are flagged  by
setting their deviate code to 0.  Stored references are updated as signatures
are  verified  and  thus  changes  in. user  behaviour  accommodated.

This  technique  is  much  more  economical  than  the  IBM  approach;

though  no  large  scale  trials  have  been undertaken.

A  substantial  exercise  was  mounted  in  the  early
Holistic  approach
1970s  at  the  National  Physical  Laboratory  to  explore  techniques  for
signature  verification  following  concern  in  the  UK Inter-Bank  Research
Organisation  for  the  vulnerability  of cheque  and  credit  card  operations
which  were  then beginning  to be used  extensively  [55].

The work at NPL was completed in about eighteen months and included
collection of a database of signatures  (at IBRO offices)  and  a trial in  the
entrance hall of a building at NPL.  The results of this work were taken up
and  exploited  by  Quest  Automation  [56],  and  Transaction  Security  Ltd
(now  owned  by  Analytical  Instruments,  Cambs).

The digitiser used at NPL was pressure sensitive and hence independent

of the writing  stylus  used.

The  work  at  NPL was  based  on  (quasi)-holistic  methods  in  which  an
arbitrarily  fixed  number  (10)  of  overall  statistical  feature  values  were
obtained  from  a  signature.

There are four  independent writing  'dimensions'  of a  signature written

on  a  digitising  platten  as  used  in  the  NPL work,  these  are:

(1)  time
(2)  x  instantaneous position
(3)  y instantaneous  position
(4)  pen-up  pen-down.

From these four properties a range of simple properties or features  can

be derived;

(5)  time  to write signature (pen-up for  >  1.5  s taken to indicate action

finished)1

( 6)  total distance  travelled  (also  x  and y  components)

(7)  pen velocity  (also  independent  x  and y velocities)
(8)  acceleration  (also  x  and y  accelerations)

In tum higher  order and  'combined'  metrics  can  be derived:

(9) aspect  ratio
(10)  sum of distances  to pen-downs  (also  pen-ups)
(11)  sum of distances  to  turning points  in  x  (also  in  y)
(12)  sum of time  to  pen-downs (also  pen-ups)
(13)  sum  of time  to  turning  points  in .x  (also  in  y)
(14)  number of segments
(15)  sum  of distances  (and times)  to  peaks in  acceleration in  x  (and y).

These features  are  to a large degree independent.  Normalisation by time
and/or spatial dimension increases their independence and largely elimin
ates  the  effects  of those  variables.

The  original NPL experiments  adopted  a  group  of ten measures  from
the much larger set which can be devised as  the basis for experiment. The
most  useful were  ranked  on an information theoretic criterion and using
this  ranking  as  a  basis,  the  best  set  of features  was  selected  empirically.
The reverse process of selectively discarding the least beneficial ones was
too  slow  with  the  computing  resources  available.  This  early  work  was
undertaken with only  16  K words of RAM and 1.5  M words of magnetic
disc;  selection procedures can now be much improved and more formally
based.

Subsequent  commercial  products  (Quest,  Signify,  AITSL produced  in
the  early  1980s)  have  maintained  the  original  philosophy  and  to  a  large
extent  the  feature  set  outlined  above,  but  Signify  and  TSL  have  used
electromagnetic digitisers which derive some information on pen movement
when  out  of  contact  with  the  writing  surface  and  have  increased  the
number  of features  used.

The potential advantage of-allowing measurement of the motion of the
pen while out of contact with the surface incurs the penalty of an attached
and hence  vulnerable pen,  a situation strenuously avoided by NPL.  Such
pens have included a mechanical switch mechanism to detect a pen-down
condition.

For experimental purposes a  database of signatures was  collected inde
pendently of the  experimenters;  this  data base  contained 3483  signatures
from 41  individuals over a period of 13 weeks early in 1973.  This data was
viewed and cleaned by NPL using a semiautomatic process which discarded
21  maverick signatures  (i.e.  those with major defects).  This  material was
used  exclusively  for  system  design  purposes;  results  quoted  below  are
based on subsequent field  trials.

Tne process  of enrolling  users is  similar to  all  other systems;  the NPL
experiment  collected  an  initial  five  samples  _which  were  immediately

examined for  the presence  of any 'wild'  samples which were  replaced by
further  samples until  a  satisfactory  'compact'  set was  obtained or a  total
of ten samples  still  failed  to  meet  the  criterion  whereupon  the  user was
recorded  as  unreliable  and  the  set  obtained  whittled  down  to  five  by
successively  discarding  the  'worst'  specimens.
.  Some  of  the  commercial  versions  seek  only  two  initial  signatures  for
enrolment,  depending  on  subsequent  use  to  improve  the  user  statistics.
This stratagem removes the 'session effect' (collection of several signatures
at one time  exhibited  a nontypical consistency between  them)  but leaves
the system vulnerable whilst a better, estimate of user signatures is obtained
(after several uses ·of the system).

In  use,  comparison  of the  stored  reference  feature values  (mean  and
SD)  with  an  input  specimen were  used  to derive  an error index.  A  suf
ficiently  low  index  was  accepted  (possibly  weighted  to  reflect  the  indi
vidual user's behaviour relative to the behaviour of the user population).
Failure to be accepted after two retries resulted in refusal.  Individual user
statistics  were  updated  on  achieving  a  'good'  match.  The  criterion  for
updating  was  more  severe  than  that  for  acceptance  so  that  marginally
acceptable  behaviour  was  not  used  to  update  the  measure  values.  The
'session  effect'  was  noted  at  NPL  and  initial  references  statistics  were
modified  to  reduce  its  effect  by  combining  statistics  derived  from  the
whole  user population with  the individual's statistics,  thus weakening  the
consistency  evident  in  a  repetitive  signing -session  and  also  reducing  the
effect  of novelty  at  the user's  first  encounter with  the  device.

A  number of extended· trials  have  been undertaken by the commercial
producers,  including  some  in  the  hands  of  potential  users.  These. have
generally  shown  equal Type  1 and Type  2  error rates  better than  2%.

The NPL work was  the first  thorough exploration of dynamic signature
verification  techniques.  The  author  was  manager  for  the  NPL  project
Vensign and also  for  its  exploitation by Quest.  There is  much more that
could be said about the design of experimental situations and the interpret
ation of results and particularly the problems of comparing results quoted
from  different sources  and situations.  The paper by Fox  (also  part of the
Quest  team [56])  is  illuminating  on  this  topic.

SRI approach
The SRI approach has also been developed over a decade and is currently
offered commercially by Confirma Inc. It uses  an instrumented pen which
is  constructed  to  encourage  the  writer  to  maintain  the  tip  vertical.  The
instrumentation consists of three strain gauges coupled to the three ortho
gonal axes of the writing tip corresponding to nominal vertical (normal to
writing  surface)  and  'x'  and  'y'  nominal  directions  in  the  (writing)  plane
normal to the tip axis. The appearance of the pen is  similar to the familiar
UNO STENCIL pen which has a writing head containing an ink reservoir
attached  to  an  inclined  handle.

Output from the SRI pen is three signals P( t), X( t), and Y ( t)  represent

ing  the  forces  determined  by  the  three strain  gauges.

SRI  defined  an  initial  set  of 44  features  which  are  derived  from  these

three signals.  These  include:

Scaled  mean
Standard  deviation
Minimum
Maximum
Average  absolute
Average  positive
Number of positive  samples
Average  negative
Number of negative  samples
Number of zero  crossings
Maximum minus  scaled mean
Scaled mean  minus  minimum

Also· overall features

Total time
Number of segments
Time  in  contact  (pressure  >  0)

No  use  of  higher  order  features  such  as  relative  timing  of  discrete

events,  e.g.  pen-up or pen-down,  zero-crossing  in  x  or y,  is  reported.

Discarding formal statistical methods SRI devised an empirical approach
for  feature  selection,  based  on  discarding  iteratively  the  least  effective
features  in  a  group.  As  useless  or  redundant  features  are  removed  the
equal  error  rate  (Tl=T2)  decreases  to  a  minimum  after  which  further
removals cause the error rate to  rise  again.  The feature  set that produces
this  minimum  error  rate  is  taken  as  the  best  set.  This  procedure  is  an
approximation  but effective  and  efficient.

Derived  features  from  a  specimen  are  compared  against  stored  mean
and standard deviation values and a  simple  Euclidean distance computed
between  the  specimen  and  a  reference.

Five  to  ten ·true  signatures  are  used  to  establish  initial  values  for  user
behaviour statistics  at  enrolment. 'If the feature  set is  reduced  to say  ten
then  two  numbers  must  be  stored for  each  feature  (mean  and  standard
deviation)  for  each  user i.e.  20  numbers,  say  25  bytes.

As described above a common feature set is  derived for all users, but it
is  possible  to  undertake  the  feature  selection  procedure  individually  for
each  individual  user,  thus  generating  a  personalised  set.  While  10-12
specimen  enrolment  signatures  are  adequate  for  establishing  the  user
values  for  a  standard  feature  set  many  more  are  required  to  establish
personal  sets.  Starting  with  44 features  at  least  100  specimens  should be
used.  It is  possible  that  personalised  sets  could  be  built  up  during  the

j
l

course  of  several  transactions  with  the  device.  The  use  of personalised
feature  sets reduced the equal error rate for some individuals from  about
6% to essentially zero. (This limited experiment may not be representative) .
. SRI  experiments  reported  in  1983  used  a  database  containing  5220  ·
signatures  obtained  from  58  subjects  (approximately  equal  numbers  of
men  and  women  and  including  10%  left  handers)  over  a  four  month
period.  At  each  data  collection  session  three  signatures  were  obtained
while  sitting  and  a  further  three  while  standing.  All  subjects  were  told
how  the  system  worked  and  asked  to  use  a  consistent  signature  form.
Obvious  mistakes  were ·removed  from  the  database.  648  attempts  at
forgery  were  collected from  12  'trained'  forgers  who  were  told  explicitly
how  the  system  worked  and  were  allowed  video  recordings  of  their
targets  as  they  signed.  Prizes  of up  to  $100  were  available  for  the  best
forgeries  and most  consistent  signers.

Results  quoted  appear  to  be  based  on  the  use  of  this  database  in  a

simulation situation.  The following  results  are given  by  SRI:

Error rate
standing
sitting

Type  1.
(true  v.  true)
1.5%
1.6%

Type 2
forged  v.  true)
2.25%
3.0%

As is common experience in this type of situation the majority of the false
rejections  (Type  1  errors)  occurred  for  a  small  number  of  users.  -If
subjects were excluded on the basis of largest standard deviations in their
sample  set  then  equal  error rate fell  to  1. 75%  with  three  users  excluded
and  to  0.7%  if seven were  excluded  (from  58  total).

Fuller  details  of this  work  are  given  in  the  appendices.

#### 7.3.3  Gait  and grasp

SRI  are  working  on  a  system  for  'gait  verification'  in  which  "the  user
simply  walks  over  an instrumented  surface  that  records  the  dynamics  of
the gait".  The verification  process is  based upon  comparing various  (un
specified)  measures  of  these  dynamics  with  a  suitable  computer-stored
reference.  A research prototype has been developed at SRI and evaluated
(1982)  but  does  not appear  to  have  been  reported.

#### 7.3.4  Keyboard  rhythms

The  potential  for  identifying  (verifying)  individmj]  keyboard  users  by
their 'keyboarding characteristics' is  reported in some detail by Umphress

and  Williams  in  1985  [57].  SRI  also  worked  on  this  technique,  but  no
information has been forthcoming from that source.  It is  understood that
the system from International Bioaccess Systems  Corp~, Ca.  is using their
technology.

The  Umphress  and  Williams'  work  follows  earlier  use  of  keystroke
characteristics  in  the  evaluation  of  interactive 'software  systems.  They
characterise the typing task by a series of models.  At the lowest level this
reduces  to

Te  =  2:  (Tmi  +  Tk;)

where

Te  =  the  total time  to  execute  i  keystrokes,

Tmi  =  the  'mental time'  to  select the  ith  keystroke,  and
Tki  =  the  time  to  operate  the  ith key.

In their  experiments  they  collect  statistics,  mean  and  SD,  of Te,  and
the  i  individual  time  latencies  between  keystrokes,  (Tmi  +  Tk;),  as
follows:

Individual users  were enrolled by typing a passage of prose containing
1,400  characters  and,  at  a  separate  time  another  prose  passage  of  300
characters.

The  initial passage,  subject to constraints  detailed  below,  was  used to
determine a matrix of character pair (digraph) mean latency and standard
deviation;  also  the  mean  latency  and  standard  deviation  for  the  whole  .
passage.

The  second,  i.e.  test,  passage  was  processed  in  real-time  and  the
number of times  the latency between a pair of character strokes was  less
than half a SD from  the stored mean counted.  The mean and SD  for  the
whole  test  passage  was  also  determined,  together  with  the  number  of
usable  keystrokes.  Comparison  of the  overall  statistics  was  based  on  a
standard two-tail  t-test,  computed  and  tested  as  follows:

where

abs  (z)  >  Zs3

Z53  =  bounds  containing  central 5%  of the  area under  a  normal curve
and
z
i.e.  the  estimate  of Student's t.

=  ( testmean-refmean)/ ( testSD I ( ( testsize )112

))

More than 60%  of the character pair latencies  have  to be within  these

limits.

Any word containing a spelling or other mistake, or a latency exceeding
0.75  s  was  discarded,  and  only  the  first  six  characters  of  any  character
group  were  accepted  and the  remainder  discarded.

The  values  of  critical  parameters  used  above  were  determined

empirically.

From  a  population  of  17  programmers,  including  facile  touch  typists
and  others with  no formal  training  the  Type  1 error rate  was  12%,  and
Type  2  6%.  Unsurprisingly  touch typists  produced  the  best  results.

Umphress  and  Williams  are  at  some  pains  to  avoid  over  optimistic
claims for the use of keyboard rhythms alone and suggest that it would be
a useful technique in combination with other methods. This is a technique
which  can  be  completely  covert,  requiring. only that a  user  log  in  in. his
normal manner.  Also that a  user can be continuously monitored and any
change  of  operator  detected,  more  or  less  instantly.  This  is  a  major
advantage  and  the only system currently  offering  such  a  benefit.

### 7.4  PERFORMANCE

In  considering  applications  of API one of the  prime  determinants  of its
effectiveness  is  the  type  of user that will  be expected  to  use  the  system,
their motivation, and the level of control that the system management has
over  the  users.  In general the  use  of API systems  is  to  provide  the user
with  a  positive  benefit,  namely  to  achieve  some  desired  objective,  be it
entry, money or information. We can assume an initial positive motivation
in the user  though this may be moderated by  apprehension of an unfam
iliar 'gadget', and, if the system is unfriendly, a degree of antagonism due
to  frustration.

The  user  population  can  usefully  be  divided  into  two  distinct  classes.

Namely:

(1)  The  open population,  and
(2)  the  closed  population.

The open population is  essentially the general public which  presents it
self largely as  customers seeking a service from  a public service provider;
the bank or Post Office  are classic examples ·of such.  They are character
ised  by  the  large  size  of  their  customer  base,  the  wide  variety  of states
amongst their customers,  their age,  education,  tolerance level  and so on.
Above  all  the  mechanics  of  the  offered  service  must  not  offend  the
customer  and  must at  all  times  be friendly  and helpful.

The closed system,  by contrast,  is  characterised by a· firm's  employees,
and  is  generally  a  much  smaller  popuiation  (perhaps  tens  to  hundreds
rather  than millions).  Employees  are  more  inclined to  behave  according
to the firm's  instructions; they already accept the requirement to  do  so in
employment.  Also  they  can  be  penalised  for  failure  to  behave  in  a
required .manner.

Clearly the performance of a given system is critically dependent on the
attitude of its users and no apology is  made for labouring the point a little
here.

7.4.1.  Open  popmations

This is the ultimate application population for any mechanism  - exposure
to the  general public.  No API device yet  produced is  up to this  arena.  It
is  essential  that any  device  offer ready use  with  a  minimum  chance  of a
genuine user being refused (and thus 'insulted'). Conversely the protection
against  fraud  must  be  of  a  reasonable,  but  not  necessarily  very  high
order,  provided  that  the  detection  of  a  potential  fraud  is  reacted  to
quickly by e.g.  a bank operative offering 'assistance', or at least a photo
graph  being  automatically  taken  of  the  'user'.  If a  Type  2  error rate  of
only 5%  is  achievable  then  this  represents  a  19:1  chance  against  a fraud
being  successful  and  a  substantial  chance  (odds  on)  of  a  fraudster  being
identified and apprehended.  This is  probably adequate for most practical
purposes,  though  bankers will  take  some  persuading.

A  potential weakness  in such  a  system  attaches  to  the  variability  of a
few individual users in their behaviour. It follows  that an inconsistent user
is  more  vulnerable  to  fraudulent  attack than  are  consistent  users.  There
are  two  acceptable  answers  to  this  situation:

(1)  Require  the inconsistent user to perform  additional  tests  to  establish
verification,  possibly  involving  assistance  from  a  central  operator  if
the value of the transaction is  significant.  The use of an IC card goes
some  way  in  this  direction,  and/or

(2)  limit  the  amount  of value  which  said  user  can  obtain.

It is assumed that banking services will be disinclined to refuse facilities
to  an  applicant  customer  on the  basis. of inconsistent  behaviour,  though
they have  that option.  IBM have commented upon  the  need for  all users
of a  system  to  get  comparable  levels  of service.

The  above  comments  are  related  to  protection  of financial  resources.
Applications  such  as  time  and  attendance  recording  at  works  entrances
need rapid response  to  cope  with  mass  flow  of empfoyees.  This  require
ment  precludes  many  techniques  needing  a  relatively  complex  protocol
to  be  observed.  The  use  of  hand  geometry  seems  appropriate  in  this
situation  as  it  can  be  rapid  and  calls  for  no  performance  of  writing  or
speaking.

It follows  from  these  remarks  that  such  systems  would  be  introduced
within  protective  premises  rather than  as  required  in  the  longer  term  in
support  of unattended  terminals  in  public places.

'i

Performance  requirements  in  this  bracket  are  characterised  by  a  very
small  Type  1  error,  coupled  with  a  modest  Type  2  rate  say  Type  1  =
0.1%  and Type  2  =  5%.

#### 7.4.2  Closed  populations

This is  the group of 'professional' users of access to controlled facilities.  It
is  typified  by  the  'back office'  staff in  a  bank who  handle  and  authorise
transfer of large funds, or computer facility staff whose access to sensitive
parts of a DP operating system has to be protected and logged to prevent
unauthorised
to  protected
information.

the  system  or  access

interference  with

Such  personnel  are  usually  already  sensitive  to  the  need  for  security
and  can be expected  (required)  to  use  API systems in  a  responsible  and
consistent  way.  They  can  also  be  required  to  use  techniques  which  are
inappropriate  with  the  open  population.  Such  techniques  would  include
retinal scanning, fingerprint verification, keyboard monitoring and speaker
recognition under the direction of the system.  Speed of operation is likely
to  be  very  important  but  a  relatively  high  rejection  rate  calling  for  an
independent clearance will  be  accepted  as  a  concomitant  of security.

False  acceptance  rate  Type  2  must  be  very  low,  while  false  rejection
Type 1 error may be tolerable at a relatively high level;  say Type 1 =  2%
and Type 2  =  0.01 % . Only EyeDentify and emerging fingerprint  systems
claim  to  be substantially better than  this  though  they leave  no  auditable
trail,  such  as  written  signatures.

#### 7.4.3  Pedoirrnance  assessments

At least two major comparative performance exercises have been mounted
in the USA under contract to USAF at MITRE Corp.  in 1976 and Sandia
Laboratories  in  1985.  So  far  the  Sandia  results  have  not  been  openly
published;  they  have  been  quoted  in  Personal  Indentification  News
(Washington)  though  without  details  of  the  experiments  mounted.
MITRE's  early results  are  fully  quoted in  the  literature  (58].

As  all  trials  are  representative  only of the situation  in which  they  are

mounted  it is  most  important  to  exercise  caution  in  comparing trials.

### 7.5  INSTRUMENTATION

In the above description of API devices it is  clear that a  major effort  has
gone into  the  design  of input transducer  devices.  These must be at once
cheap  (for  use  in  large  quantity),  familiar  to  the· user,  and  above  all

robust in the field.  Less evidence is  seen of the processing power needed
to implement the  various  algorithms.  This must be limited  subject to the
process time being short, in psychological time, ideally less than a  second
or so. While on line systems can call upon a large computing resource this
will  get overstretched in a  situation in which a  large  number of users  will
present simultaneously but  still  expect instant  service.

Uuder these circumstances it may be desirable to use the IC card as the
processing  engine  as  well  as  the  carrier  for  the  user's  database.  Such  a
consideration  imposes  further  limitations  on  the  input  transducer  to  be
used which might now be incorporated into the card as well.  While it may
be possible to include a writing surface, it is unlikely that optical elements
can  be  so  the  inclusion  of  a  microphone  (e.g.  electret)  is  probably  the
most plausible.  An electret element contains  little  more  than an  electro
statically charged membrane capacitor and  is  compatible with the  plastic
lamination  construction  likely for  IC (or other)  cards.

### 7.6  CURRENT RAND D  ACTIVITY

It is  no surprise that the major efforts in this field,  judged by  the volume
of literature  in  evidence,  are  to  be  found  in  the  USA  with  major firms
such  as  IBM, ,Rockwell,  TRW,  Sylvania  and  Westinghouse  much  in
evidence over the  years,  plus  a  plethora  of small entrepreneurial oppor
tunist  companies,  many  associated  with  or  spun  off  from  the  larger
concerns.  Activity is  also  evident in  UK,  Japan,  Canada,  Israel,  France,
West Germany and Scandinavia.  Some European firms  have bought in by
acquiring US technology  - De La Rue Printrak exploits  Rockwell Inter
natiorlal technology and Siemens have bought out Threshold Technology
Inc. Over a hundred firins, institutions and government agencies worldwide
have  been  identified  as  having  or  having  had  substantial  activity  in  the
topic  of APL

It is  evident that much of the  innovative  work was  done  in  the  1970s.
Since  that  time  good  products  have  appeared  and  much  effort  has  gone
into marketing.  This  effort  is  now  (at  last)  beginning  to  bear fruit.  New
products are  again being brought to the market place though  apart from
the typing rhythm approach, there are no totally novel methods in evidence.
Many of the larger firms  have technology developed and await the market
requiremt';nt.  This is  perhaps a circular situation for it is  also  evident that
the  entry of a major company product will legitimise  the use  of API and
hence  produce  its  own  market;  there  is  no  shortage  of concern  for  the
security  against  intrusion  of more  or  less  public  transaction  and  access
control  systems.

Brief details of some R  and D  activity past and present can be found in

the  appendices  to  this  paper.

·1
i'

" ' ,,

:i

il ,,
l1
ti

\I
:i

### 7.7  CONCLUSIONS

From  the  foregoing  it  is  evident  that  there  is  a  wide  range  of  API
technology which might be adapted to extend the security obtained on the
communications  and  message  authentication  aspects  of  the  use  of  ic
cards  to  include  also  a  more  thorough  authentication of the  person pre
senting  such  a  card.  There  are  a  number  of major  companies  who  have
developed  the technology over  the  past  15  years  or so  with  the  clout  to
introduce complete secure systems,  there are also  a  number of small new
companies  with  novel  devices  which,  can  trade  at  the  OEM  or  other
licence  arrangements  with  the  system  implementors.  There  is  growing
evidence that,  at the  third  iteration,  the market is  now  convinced  of the
need for automatic personal identification in support of electronic security
systems.

### 7.8  APPENDICES

#### 7.8.1  Outline of selected  API teclmiques.  Speech  based

##### 7.8.1.1  Texas  Instruments
Tl's primary objective was that of physical access control. Their work has
been exploited since late 1985  by VoxTron Systems Inc., New Braunfels,
Texas for  that  market.

For verification the user is required to speak a phrase of four monosyllabic
words  with  a  consonant-vowel-consonant  structure.  The  audio  signal  is
analysed by a  bank of 14  filters  over the band 300-3,000 Hz.  The rectic
fied output of the filters  after smoothing is  sampled at 10 ms intervals and
digitised into 7 bits in  a  dynamic range determined by the total energy of
the  utterance.

Sample utterances collected during an enrolment phase are time aligned
on  a ·'key  point'  corresponding  to  the  region  of maximum  energy  in  the
vowel portion of each word. The positions of these key points are recorded
for  use  in  subsequent  verification  procedures.  The  reference  for  each
word  is  reduced  to  a  sequence  of  six  spectral  amplitude  samples  taken
over a  100  ms  period centred  on the  key  point.

In  use  a  four  word  phrase  spoken  by  the  user  is  split  into  the  four
component  words  and  the  key  point  in  each  located.  The  reference  six
spectral  samples  are  then  slid  along  the  input  sample  and  the  minimum
error  between  them  detected.  Decision  is  based  on  the  simple  sum  of
these  errors.

Two laboratory trials and a field  trial in a TI computer facility produced

the  following  details  and results:

(1)  The  initial  trials  used  a  population  of  10  female  and  40  male  users
who provided 100 recordings of five phrases over a two month interval.
Another group of 70  people providing 20  sessions  each were  used  to
represent  impostors.

The  samples  from  the  true  users  were  divided  into  two  sets  for

design  and test  purposes.

Data samples were collected under system control but the data was
used  in  purely  off  line  evaluations.  Type  2  error  performance  was
derived  by  using  the  utterances  in  the  database  spoken  by  notional
impostors.

In the first laboratory experiments an equal error rate of 1.6%  was
obtained for  a  single  phrase plus  a reserve  for  use if  the  first  phrase
failed.  Failure to  correctly locate the key point was  less  than  1 %  for
the  true  user  but rose  to  about  50%  for  impostors.

When the test was  extended to  require  two  or more  phrases  to  be
verified  the  error  rate  fell  to  0.42%  and  0.23%  for  two  and  three
phrases  respectively.

The number of phrases required to achieve an average Type 1 error

rate  of 1 %  was  1.5,  with  a  corresponding Type  2  of 0.01 %

The performance of this initial system degraded with time, indicating
that  the  user's  behaviour  changed  as  he  became  familiar  with  the
system.

Reported 'non-normal' voices, e.g. with upper respiratory infection,

caused  a  doubling  of the  Type  1 error rate for  affected  users.
,  (2)  In  the  second  evaluation  the  user  population  was  63  male  speakers
who  attended  25  verification  sessions  over  a  month.  The  impostors
were  60  males  each  attending  two  sessions.  The  sample  utterances
consisted  of  16  monosyllabic  words  organised  into  32  four  word
nonsense  phrases.

At  enrolment  each  of  the  16  words  was  spoken  five  times.  This
initial training was extended by four subsequent sessions.  These were
used  to  establish es.timates  of user variability from  session  to  session
and  moderated  weighting  factors  in  the  total  error  measurement.
Values obtained from subsequent successful verification were used to
update the user's reference. To this extent the system is then adaptive.
Verification  required  four  test  phrases.

In this  evaluation  the  single  phrase  equal  error rate was  4 % . This
improved to 1.5%  with two phrases and 0.5% for all four.  On average
1.3  phrases  were  required  for  Type  1  =  0.3%  and  Type  2  =  1 % .

It was  found  that  the  use  of adaptive  updating  of references  pro
gressively  reduced  the  error rates  as  further utterances  were  given.
(3)  A  field  trial was mounted at a TI computer facility  to  control  access.
Of 180  users,  23  female,  an  average  of 400  entries  were  made  each

Ii

1\

day.  A  four  phrase sequential decision  strategy achieved  a 0.3%  and
1 %  Type  1  and  Type  2 error rate  respectively.

The average  number of utterances  was  1.3  per admission,  with  an
average  verification  time  of 5.8  s.  To  maintain  this  performance  TI
required  a  signal/noise ratio  of at  least 30  dB.

These results were reported in the late 1970s; it is probable that compar
able  results  are  now  being  achieved  in  the  commercial  developments
derived  from  this  work.  The  need  for  a  high  S/N  ratio  is  worrying.

##### 7.8.1.2  Bell  Laboratories
Bell  Laboratories  began work  on speaker verification  about  1970.  Some
members  of  the  team  joined  Tl  to  perform  the  work  described  above.
Bell's  main  interest  is  the  protection  of phone  channels.  The  approach
adopted chose  to employ 'prescribed texts'  as  test utterances rather than
to  attempt  to-detect  specific  speech  events  assumed  to  occur  in  a  text
independent  approach.

The Bell approach operates in the time domain, based on extraction of
'contours' from  the speech signal.  These contours correspond to the time
function  of:

(1)  pitch  period
(2)  gain  (intensity)
(3)  fourth  and  eighth  coefficients  of an  eighth  order linear predictor  (in
earlier experiments tracked formant frequencies  were  used  and were
replaced with LPC as detection of pitch and 'formants' is difficult with
a  filter  bank).

A  sentence-long  utterance  is  used  which  is  sampled  at  10  kHz  rate.
Period  and intensity  are determined  at  10  ms  intervals  and the formants
or  LPCs  output  at  20  ms.  The  intensity  function  is  used  to  delimit  the
beginning and end of the utterance.  The four time functions  are low-pass
filtered  and  the  intensity function  is  normalised to peak  value.

Bell claim that this analysis relates closely to physiological characteristics
of inflection  and  prosody  (metre)  being  "relatively  slowly  time  varying,
phase  insensitive  and broad-band".

Reference  utterances  collected  at  enrolment  are  combined  after  time
registration (using intensity contour and dynamic programming methods)
and  are  length  standardised.  Each  contour  is  reduced  to  20  equispaced
samples  for  storage  as  a  sequence  of 80  means  and variances  after  time
registration  and  length  standardisation.

The comparison process consists of accumulating the (squared, weighted)
difference between reference and sample and. a measure of the amount of  ·
warp  needed  to  minimise  error.  The  error  distance  may  be  either  the
simple  sum  of distances  at  each  sample  point  or a  set  of points  selected
separately  for  each individual.

Four evalilation  experiments  and  a field  trial  have  been undertaken:

(1)  Using  40  male  speakers  and  high  quality  recordings,  eight  as  real
customers giving  15  utterances  at two  day  intervals  the remainder  as
impostors  giving  one  utterance.  Using  three  different  sets  of  ten
utterances for  references  and  the  remaining  five  for  test,  an  average
equal error rate of 1.5%  was  obtained.  This  increased to  6%  if only
end point  alignment  was  used'.

In this evaluation formants were used as  contours to be replaced in
later experiments by LPCs.  The formant (or LPCs)  were found  to be
of little  value  in  confirming  the  true  user.

(2)  In\roducing  attack  from  four  trained  mimics  Type  2  error  rose  to
27%.  It was  evident  that  the  formant  or  LPCs  were  very  important
here under this  form  of attack.

(3)  Human  listeners  to  attempt  recognition  of  paired  utterances  as  the
same speaker or not.  These tests  attained an equal error rate of 4 % ;
with mimics  included Type 2 increased to 22%.  Clearly the system is
better  at  straightforward  test · and  significantly  worse  with  mimics
included.

(4)  With  another  database  of 22.male  users  giving  50  recordings  over a
two  month period,  and 50 impostors giving one utterance each;  then,
using  fourth  and  eighth  prediction  coefficients:
(a)  using  speaker  dependent  contours  references,  equal  error  =
1.5%;  this  rises  to  4%  .using  speaker  independent  reference
methods.  The Type  2  error  rate  with  the  mimics  was  4 % .
(b)  if only pitch period  and intensity are  used,  equal error rates rise

to  3%,  6%,  and  16%  respectively.

(5)  In a limited  'real-world'  trial a  100  'customers'  used  the system over
dial-up  lines  within  Bell;  five  samples  collected  in  a  single  session
were  used  as  references,  daily  use  was  required,  sessions  were  con
trolled  by  spoken  instruction  and  users  claimed  identity  by  numeric
code.  References  were  updated  as  described  above,  each  reference
required 1200 bytes per customer.  Only the pitch-period and intensity
profiles  were  used.

The  equal  error  rate  was  9-10%  over  a  five  month  trial  period
during which  customers managed on average  some  50  sessions  each;
some 4500 verification sessions in total. This performance had improved
to  4 %  after 20  sessions  per user.

Clearly  the  vulnerability  to  mimicry  is  very  worrying,  but  results  are

not markedly  different from  other techniques.

##### 7.8.1.3  Threshold  Technology
Experiments  were  reported  in  1981,  by  Threshold  Technology,  using
much of their standard speech recognition hardware as  a front-end speech

;j

!

\i

processqr.  They  comment  that  typical  phone  system  distortion  does  not
encourage the use of techniques based on spectral power or zerocrossings.
Instead  they  perfottned  formant  tracking  on  the  output  from  a  filter
bank of 16 channels in the band 260 Hz to 4.5 kHz.  32 binary features are
extracted from  this data every 2.2 ms; these features consist of ten energy
maxima  (formants)  in  the  range  260-1892  Hz,  18  energy  slopes  in  the
range  260-1405  Hz,  and  four  'miscellaneous'  features.  Phoneme-like
features  used in the recognition  product were. discarded  as  too expensive
for  the  purpose.  Word  boundaries  were  detected  and  the  utterance  (of
single  words)  divided  into  16  equal time  slots.

In  the  enrolment  procedure  a  repertoire  of  16  selected  words  were
spoken five  or ten times.  An average template is  constructed whilst using
non-linear time warping (using  dynamic programming)  to obtain the best
fit  between  them.

For verification  the processed sample utterance  is  matched  against  the
corresponding reference, again using time warping,  to determine the sum
of the  individual  errors in matching  a  number of words.
Published results  are rather sparse  and  preliminary.
Tests used 42 speakers (27 male), trained in one session and verified on
ten subsequent  days.  Training was  undertaken in two  ways,  sequentially
when a list of words is read through five  times;  and repetitively when  the
same words  are  individually  repeated five  times.

The performance was  analysed  for  male  and female  customers.

Sequential training

Repetitive  training

Equal error rate
%
1.5
1.3
2.4
1.4
0.9
2.2

All  speakers
Males
Female
All speakers
Male
Female

The relatively poorer performance for  females  is  attributed  to  the wider
separation of spectral lines  due  to the higher pitch of female  voices,  this
results  in  poorer definition  of the  formant  structure.

This approach is  akin to the (earlier) Bell work.  Threshold Technology
have  now  become part of the  Siemens  empire  and  they  are  marketing  a
system SIP ASS which uses speaker verification, presumably based on this
technology.

##### 7. 8.1.4  Philips
The first  publications  by  Philips  on speaker  verification  date  from  1977.
The  primary interest  for  the  work has  been access  control.

Work at Philips prior to 1982 used long-term spectra {LTS) of speaker's
prescribed utterances.  The  use  of LTS  avoids  the need  to  detennine any
internal detailed structure  of the utterance beyond the approximate  start
and  finish  points.

A  43  channel filter  bank is  used in  the  band  100 Hz-6200 Hz which  is
sampled every 20  ms.  The filter  outputs are integrated over the  duration
of the utterance. By averaging adjacent channels the number of components
is  reduced  to  15  and  their  dynamic  range  represented  on  a  nonlinear
(quasi  log)  scale  of 6  bits.

An experimental database was collected from 50 speakers who gave ten
12  second utterances  at five  sessions  with  at  least  a  week  between  each
session,  2500  sample  utterances  in  all.  The  first  20  sessions'  utterances
were taken as a training set and the remainder as a test set in experiments
detailed  below.

References  were  generat.;od  by  detennining  the  mean  amplitude  and
variance  of  the  15  components  from  the  design  set  of  utterances.  A·
clustering test was  applied  to the reference  utterances in order to  discard
'outliers'  i.e.  utterances  which  for  some  reason  were  not  characteristic
(due  for  example  to  incomplete  utterances for  whatever reason).

Test specimens were compared against the references by both a simple
threshold  on  the  summed  weighted  difference  between  the  individual
pairs of corresponding averaged spectral components, and a more complex
criterion  using  a  nearest  neighbour  distance  criterion  on  each  of  the
reference  utterances  (thus  defining  a  piecewise  linear bounded  volume).
The  latter is  a  more  powerful  classifier  as  it  discriminates  on  the  errors
occurring with  each of the individual references rather than on the  error
against  the  mean  (weighted by  the  variance)  for  the  pooled  references.
The nearest neighbour metric requires approx n/2 times as much ~tor.age
as  the  simpler  minimum  distance  approach,  where  n  is  the  number  of
utterances  in  the  reference  set.

Experimental results  reported are limited  to  the  statement that for  the
minimum  distance  classifier  an  equal  error  rate  was  around  0.9%.  This
increased markedly if the resolution of the stored data was reduced, while
increasing  it  had no significant  effect.  The  storage  required was  188  bits
per reference.  The best result  with  the nearest neighbour approach  gave
an  equal  error rate  of 0.8%  requiring  1298  bits  per reference.

Later work  using  a  Bayesian  classifier  and  methods  of data processing
and storage in logarithmic form  (thus avoiding the need for multiplication
in  the  associated  arithmetic)  used  the  same  processing  method  but with
the  sampling  interval  increased  to  27  ms.  References  were  updated  as
utterances  were  accepted,  thus  improving  the  representativeness  of  the
references  as  more  samples  became  available.  Up  to  three  tries  were
allowed  to  gain  acceptance.

Performance  is  then  said  to  better  the  USAF  (BISS)  requirement  of

I ::

:1
:l

Type 1 error rate  <1 %  and Type 2 error <2%.  References were allowed
256  bytes  per user.

Later work  by  Philips  characterises  speech  utterances  by  the  contours
of  intensity  and  pitch  in  processes  very  similar  to  Bell  Laboratories.
Philips  have,  however,  investigated  more  sophisticated  weighting  pro
cedures  for  use  in  the  comparison  phase.  These  include .effects  of both
amplitude and temporal variation by the user and aspects of the total user
population variation for each feature (corresponding to short-term spectra).
By including aspects of the total population's behaviour it is  shown that a
two-fold  improvement  in perlormance  is  achievable.

The  additional  storage requirement  for  nearest  neighbour  comparison
techniques is only relevant if storage is at a premium (e.g. on a mag-stripe
card).  The smart  card will  not be so  restrictive.

##### 7.8.1.5  Carnegie-Mellon  University
Work by  Shikano  presented in  1985  and  other earlier workers  describes
recent  work  aimed  at  developing  a  speaker  and  context  independent
speech recognition system in which as  a first  requirement the user, from  a
closed population of users, is first identified in order to select the appropriate
set of speech 'templates' for that speaker.  A little introspection will reveal
that  as  facile  speech  recognisers  we  adjust  our perception  of a  person's
utterance  to  accommodate  idiosyncratic  properties  of  that  speech  e.g.
lisp,  regional  accent,  even  expected  vocabulary,  so  this  approach  for
mechanical  speech recogniser  is  not without  precedent.

This  work used  a  population  of nine  male  speakers  who  each  spoke  a
set of ten  sentences  of approximately  2.5  s  duration  (the  Harvard  Sen-
tences).  These signals were  stored digitally  after sampling at 16  kHz.  Of
these  ten  sentences  five  were  used  for  analysis  purposes  the  remaining
five  for  testing,  thus  ensuring  context  freedom.

·•

Processing consisted of LPC  analysis  to  yield  up  to 256  vectors  for  the
utterance.  Using  the  full  set  of  vectors  and  the  complete  utterance,  a
recognition rate of 98%  was  attained.  Less detailed representation and/or
truncated  utterances  produced  inferior results.

Use  of  64  vectors  on  the  full  utterances  or  128  vectors  on  half  the

length  reduced  perlormance  to  93%.  See  paper for  much  more  detail.

#### 7 .8.2  Methods  ll!sing  sigmitw-es

IBM approach

##### 7.8.2.1  The  remarks  below  describe  a  well  documented  experimental  situation,  ·
other work  by  Lew  indicates  further  benefit  to  be  gained  from  a  more
thorough  understanding  of  the  kinematics  of  writing  (but  requiring
more  instrumentation of the pen  to  fully  determine  all  six  dimensions  of
motion).

The  IBM  approach  uses  an  instrumented  pen  which  contains  two  ac
celerometers  and  a  tip-pressure  transducer.  The  accelerometers  are
mutually  orthogonal  and measure  acceleration  normal  to  the axis  of the
pen.  The pen is  of cylindrical form  thus making  no  demands  on the user
. with respect  to orientation.  As the attitude  of the  accelerometers  is  thus
undefined in use,  the signals from them are combined during a (software)
signal  conditioning  process,  to  indicate  acceleration  with  rotational  in
variance but retaining sign. The pressure transducer like the accelerometers
is  piezo-electric  and  gives  an  analogue  output,  and  because  of  its  rigid
structure  imparts  no  additional  'feel'  to  the  user  (as  is  the  case  with
mechanical  switch  mechanisms  to  detect  pen-down).

After  signal  conditioning  which  includes  band  limiting  filtering,  the
analogue  signals  are  sampled  at  80  Hz  into  eight  bits  per  sample  per
signal channel.  The pressure signal is the first  differential of pressure due
to  the  nature  of the  transducer  (piezo-electric)  and  associated  amplifier.
In the most recent  (and detailed)  description  of the  IBM approach the
algorithms  used for  comparing  signals  from  a  given  signature  with  those
from  a  nominated  target for  verification  are  presented.  All  processing  is
on  the  basis  waveform  comparison,  taking  each  segment  individually,
with  adjustments  for  very  long  duration  segments.

Through  examination of the  pressure  (derivative)  signal,  segments  are
separated  and  used as  a  basis  for  all  further  processing  and comparison.
Segments  extending for  more than 0.7  s  are  artificially  segmented.

Assessment  of  the  similarity  of an  offered  signature  to  a  reference  is

based  on a  set  of five  measures:

Ml  Segment  alignment
M2  Pressure  correlation
M3  Acceleration  correlation
M4  Pressure  coherence
MS  Acceleration  coherence.

These  are  defined  as  follows:

Ml  =  NSEGS

NSEGs  (seglri  - seglsi)2
i~l
seglri  X  seglsi

where  seglri>  seglsi  are  the  segment  lengths  (duration)  of  segment  i  of
reference  and  specimen respectively.

M2  =

2.:  olappi  x  pscorei

i=l'

where  olappi  is  a  weighting  factor  computed  as  the  amount  of  time  the
two segments overlap divided by the total pen-down time of the reference;
and

MAX {  ·ts~ (t)  R~ (t  +tau)

}
(:t S~ (t)2}~ x  (:t R~ (t)2}~

pscorei  =  tau

pscorei is  the maximum value found  over an allowed time lag tau.  This is
dependent upon  the  initial  alignment  position  of the  segment.

M3  =  2:  olapai  X.  ascore1

i=l

where olapa;  and  ascorei represent acceleration and are  defined in  a way
analogous  to  olapp;  and  pscore;  respectively.

M4  =  2:  wp(nf0)  x  zp(nfo)

5  .

n=l

where  zp(nf)  represents  the  relative  power  contained  in  the  signals  at
frequency  f  and  is  evaluated  as

z  (f)  - {
p

MOD(Grs(f))

}}

- MOD(Grr(f))  x  MOD  (Gss  (f))

and wP  (nf0 )  is  a  suitable weighting  function.
Grs(f), Grr(f) and Gss(f) are the cross- and auto-spectral density functions
of the reference and specimen pressure signals respectively,  evaluated as:

;~1  Sf(f);  x  Rf(f);

Sf(f);,  Rf(f) 1 are  the  Fourier  coefficients  of the  specimen  and  reference
pseudo-signature's  ith  segment.  Frequency range  2.5-40 Hz.

MS  =  2:  wa(nf0)  X  z.(nfo)

n=2

which  is  analogous  to  the pressure coherence measure but the frequency
range  is  from  5-12.5 Hz.

In determining Ml it is  necessary  that the number of segments  are  the
same  in  specimen  and  reference;  this  condition  is  not  likely  to  be  met
reliably from  one signing  to  another. Accordingly individual  segments  in
the  specimen  may be  merged  (adjacently)  or divided in such  a way  that
Ml  is  minimised,  before  any  long  segments  are  split  up.

A Similarity Measure, SM, between a specimen and a reference signature

pair  is  computed  as:

SM= 2:  Sm1

where  Sm1 is  calculated  as  following:

(M;  - MID,) 3
Sm;  =  (HI  - MID·)3
(M;  - MID,)3
Sm;  =  (MID;  - L0,)3

'

M,  >=MID,

in which MID;, LO;  and HI; are chosen by a mechanism which reflects the
expected  values  of that measure when  applied  to  a  body  of genuine  and
forged  signatures.

These formulae yield an index which indicates the degree of match on a
monotonically  increasing  scale,  A  threshold  value  applied  to  this  index
then adjudicates acceptability or otherwise of the specimen offered against a
reference.

User  references  are  established  as  follows:
A  set  of N  signatures  are  collected  from  a  user  at enrolment,  N  >  2.
From these signatures two are selected as first  and second references by
computing the SM for each signature  against every other signature in the
set (of N). Find the minimum of these maximum values.  Finally select the
two  signatures that  have the  maximum  of  the found  minima.

This technique is used to accommodate users who present two signature
styles.  If a  'maverick'  is  detected  it  is  discarded  and  a  new  pair selected
from  the  reduced  set.

In a practical enrolment situation some six  sample specimen signatures
are  collected.  Apart  from  the  first  and  second  references  a  'bucket'  of
four more signatures is  maintained which  contains the four most recently
accepted signatures so that a set of six signatures is  always available from
which  the  two  references  can  be  selected.  This  mechanism  ensures  that
the  system  accommodates  gradual  changes  in  the  user's  behaviour.

The decision mechanism is  based  on the  SM  values  obtained from  the
first  and  then  second  reference  or  if  either  are  only  marginally  rejected
then  the  signatures  in  the  bucket  are  also  used.

In  order  to  increase  the  protection  against  successful  forgery  and  to
reflect the difference in the degree of variability be.tween users a  number
of individual  parameters are  determined  at  enrolment  (and  subsequently
updated)  for  each  user  and  are  stored with  his  references.  Namely:

QUIET
-
MAXPTS  -
-
SHIFTS

the  length  of quiet  sections  i.e.  pen out of contact
the  maximum  segment  length
the percentage of shift needed to maximise regional pressure
correlation.

LO;,  MID;, and HI;  -
REF  - an overall  'adjustment  parameter'  for  the  SM

five  sets of similarity component parameters

If a  signature  is  found  unacceptable  then  one  or  two  more  samples  are
requested.  If they  also  fail  then  the  user  is  rejected.

In discussing the measurement of performance IBM note that all  users

should  receive  a  similar  level of  service  and  define  two  further  useful
factors  to  characterise  performance  in  addition to  the  averaged  Type  1
and  Type  2  values  obtained.  These  are:

U(X)  -

the  utilisation  index  =  1/CP(X)
where CP(X)  =  the cumulative percentage of users who  achieve
X%  of Type  1 errors

Z  -

the  percentage  of users  with  zero  Type  1 errors  =  CP(O)

Of 4,625 sessions only nine Type 1 yrrors occurred and 4,700 signatures
were  collected;  no  user  had  more  than  one refusal.  Type  2  errors  were
based on 2,133 signatures collected in 1,068 sessions.  The total number of
forger-target  combinations  was  592.  Six  Type  2  errors  occurred.  In two
cases successful forgeries were obtained in the two sessions in  a single day
(it  is  implied  by  this  remark  that  the  targets  were  changed  on  a  daily
basis).

In order to investigate the effect of variation in manufacturing tolerances
in  the  pen,  several  pens  were  used  and  interchanged  during  field  trial
tests.

Error rates obtained show  false  reject  (Type  1)  =  0.2%,  false  accepts

(Type  2)  =  0.6%.

The parameter Z  =  91.6%, U(lOO)  =  4.8%, U(99)  =  2.8%  and  U(95)

=  2.0%.

The system has been implemented on the VM network (using a remote

PC  as  a  terminal)  and  on  an IBM/PC  (standalone).

This  work  has  progressed  continuously  over  at  least  ten  years  and  is
well documented. The above account is abstracted from the comprehensive
paper by Worthington ei al.  which should be consulted for further.detail.

##### 7.8.2.2  de  Bruyne approach  (ETH}
De Bruyne at JETH  has been active for some years in the development of
signature  verification  methods  and  the  concomitant  development  of  a
digitiser using  acoustic ranging  techniques.  This digitiser uses  linear strip
microphones on two  orthogonal  axes  to receive  an  acoustic transient  (by
electrical discharge)  from  a stylus which  has a  spark gap  near the writing
tip  and  a  pressure  operated  switch  to  indicate  pen-up  pen-down.  The
spark  is  initiated  by  the  measurement  system  so  that  delay  between
triggering  the spark and  the  arrival  of the  associated  event  at the  micro
phones  indicates  range.  The  electrostatic  microphones· used  can  also  be
used  as  transmitter/receivers  in  a  fully  active  'acoustic radar'  approach.
The  method  of  signature  analysis  used  depends  upon  the  (absolute)
timing  of  several  series  of  similar  events.  Events  in  a  signature
include:

(1)  Pen-dowri  pen-up
(2)  Isolated  reversal  of velocity  in  vertical direction
(3)  Isolated  reversal  of velocity  in  horizontal  direction
(4)  Coincidental  reversal  in. vertical  and zero  in  horizontal velocity
· (5)  Coincidental  reversal  in horizontal  and zero  in  vertical  velocity

Events (4)  and (5) correspond to cusps for example.

Periods  between  events  from  5  ms  to  20  s  are  exhibited  and  are
recorded on a logarithmic scale  of increment  approximately 9%  giving  a
99  point scale.  References are scored as  mean and standard  deviation on
this log scale  (9 increments=  ±2.3 SD range).

Nq  details  are given of the correlation techniques used on the string of
timed events obtained; clearly simple correlation is  likely to be unreliable
due  to the inevitable missing  or inclusion  of events.  'Lost' segments  (i.e.
not appearing in  all  samples collected  at  enrolment)  detected  during  the
enrolment sequence  are  flagged  by  setting  the  deviate  code  to  0.

A  method  is  referred  for  updating  stored  references  as  signatures  are
verified  in  order  to  track  changes  in  user  behaviour.  This  technique  is
much  more  economical  than  the  IBM  approach;  so  far  no  large  scale
trials  have  been reported.

##### 7.8.2.3  SRI approach
·sru use  a pen fitted with strain gauges to measure writing forces  in three
orthogonal directions,  namely pressure (P),  and the  two  directions in the
plane (X,  Y).  They defined  ari initial set of 44 features  which  are derived
from  these  three  signals;  these  include  viz:

X(t)

Source signal
Y(t)
Feature number

P(t)

F ea tu re property

Scaled  mean
Standard deviation
Minimum
Maxim nm
Average  absolute
Average positive
Number of positive  samples
Average negative
Number of negative  samples
Number of zero crossings
Maximum  minus  scaled  mean
Scaled  mean minus minimum

Also overall features

,

Total  time
Number of segments  - 1
Time  up  (P  =  0)
Number of segments
Time  down  (P >  0)

Clearly some of these later features  are directly related.  No attempt to
define  or  use  higher  order  features  ,such  as  relative  timing  of  discrete
events,  e.g,  pen-up  or pen-down,  zero-crossing  in  x or y,  is  reported.

SRI have tlied a number of standard statistical methods to computerise
feature  selection  from  the  group  of  44  for  use.  These  methods  have
included:  univariate  F-ratio  evaluation,  Fisher's  discrimination  analysis,
information measures such as divergence. Although these methods perform
reasonably well they are all based on a number of unrealistic assumptions; of
Gaussian  distribution,  equality  of the  covariance  matrices  and  the  like.
SRI devised an approach which resulted in an improved feature selection

and  lower Type  1/Type 2  error rates.  It is  summarised  as  follows:

(1)  Assume  that the  initial feature  set  contains  N  features.
(2)  Calculate  Type  1/Type 2  error curves  for  all  N:1  subsets.
(3)  Using  the  criterion  of minimal  equal  error  rate  calculate  the  Tl/T2

error curve  for  all  N-2  subsets  of the  best N-1  subset.

and  so  on.

As  useless  or  redundant  features  are  removed  the  equal  error  rate
(Tl =  T2) decreases to a minimum after which further.removals cause the
error rate to rise  again.  The feature set that produces the minimum error
rate is taken as.the best set. This procedure is an approximation and more
complex processes are possible but require a large amount of computing.
The  method  described  makes  no  assumption  about  the  underlying
probability distribution of the feature  set;  involves  simple and intuitively
reasonable  calculations;  selects  a  'best'  set  of  features;  and  reduces  the
feature  set while  converging on a  minimum  error point.

In computing the  distance  metric it  was  assumed  that  the  features  are
statistically independent (which they are  not,  but they do  not conform to
any convenient form of e.g.  multivariate Gaussian so no other assumption
can reasonably be made either). The distance metric used· was the intuitively
satisfying  and  simply calculated weighted  Euclidean:

where Sis the sample feature vector of components Si  (i=l to f) and Ti is
the  true  (reference)  feature  mean  value  of variance  Vi.

This  distance  measure  requires  only  five  to  ten  true  signatures  to

establish  initial values  for  user behaviour statistics  at  enrolment .

. The 'best' feature set selected as  standard by the above method contained
features:  1,  2,  3,  6,  11,  12,  13,  14,  16,  20,  22,  25,  26,  27,  28,  29,  30,  32,
33,  40,  41,  42,  43 .and 44.  24  features  in  all.

REFERENCES

[1]  Masuyama,  H.  (1985)  'Properties  of  personal  identification  systems  using
question-answer  techniques'  Trans  Int  Electronics  and  Communications
Engineering J69Df4,  613-620.

[2]  Kniessler,  H.  (1985)  Identification  of individuals  with computer graphics  SRI

Report,  SRI International Inc.

[3]  Harmon,  L. D., Khan,  M.  K.,  Lasch,  R.  and  Ramig,  P.  F.  (1981)  'Machine

identification  of human  faces'  Pattern  Recognition  13(2)  97-110.

[4]  Siemens,  A.  G.  (19!)2)  Fingerprint  personal  identification  system  DE  3036

912.  13  May  1982.

[5]  Asai Koh  (1980)  Device for extracting a density  as  one of a number of pattern
features  extracted  for  each  feature  point  . . .  GB  2050026. 31  Dec  1980.
Nippon  Electric  Co  Ltd.

[6]  Sparrow,  M.  K.  and  Sparrow,  P.  J.  (1985)  A  Topological  approach  to  the
Matching  of Single  Fingerprints  US  Dept of Commerce,  NBS.  Oct.  1985.
[7]  Isenor,  D.  K.  and Zaky,  S.  G.  (1986)  'Fingerprint identification  using graph

matching'  Pattern  Recognition  19(2)  113-122.

[8]  Sibany  Mfg.  Corp.  (1966)  Recognising  fingerprints  GB  1150511.  29  April

1966.

[9]  Stellar Systems Inc.  (1983)  Personnel identification system  using characteristic

data  US  Au8335163.  31  March  1983.

[10]  Fowler,  R.  C.,  Ruby,  K.,  Sartor,  F.  F.  and  Sartor, T.  F.  (1985)  Fingerprint

Imaging  Apparatus  US  4537484.  27  Aug 1985.  Identix  Inc,  Palo  Alto,  Ca.

[11]  Fingermatrix  Inc.  (1984)  Fast  action  fingerprint  check  for  access  control  US

EP125-532.  21  Nov  1984.

[12]  IBM  Corp.  (1979)  Palm print identifier  GB  1535467.
[13]  Palmguard Inc.  (1982)  Image  recognition system for recognising human palm.

US  4186378.  20  Jan  1982.

[14]  Stellar  Systems  Inc.  (1984)  Personnel  Identification  Devices  "Using  Hand

Measurement  Techniques  April,  1984.

[15]  Mitsubishi  Denki  K.  K.  (1985)  Individual  identification  apparatus  based  on

finger  length  comparison  JP  EP132665A.  13  Feb  1985.

[16]  Zuccarelli,  H.  (1983)  'Ears  hear by  making  sounds'  New  Scientist  100  BPC.
[17]  EYE-D  Developments II Ltd (1984)  Ocular fundus  reflectivity  pattern  identi

fication  apparatus  US  EP126549A.  28  Nov  1984.

[18]  Rice, J.  (1986)  Method of,  and Apparatus for  the  Identification  of Individuals

UK 8509389  86.

[19]  Abberton, E. and Fourcin, A .• J; (1978) 'Intonation and speaker identification'

Language  &  Speech  21(4)  305.

[20]  Bolt,  R.  H.,  Cooper,  F.  S.,  David  Jr,  E.  E.  and  Denes,  P.  B.  (1973)
'Speaker  identification  by  speech  spectrograms:  some  further  observations'
JASA  54(2)  531-537.  Acoustic  Society  of America.

[21]  Holden,  A.  D.  C.  and  Cheung,  J.  Y.  (1977)  The  role  of idiosyncracies  in
linguistic stress cues,  and accurate formant  analysis, in Speaker Identification
Carnahan  Conference  1977,  University  of Kentucky,  33-37.

[22]  McGlone, R.  E.  and Hollien,  H.  (1976)  'Partial analysis of acoustic signal of
stressed and unstressed speech' Carnahan Conference, University of Kentucky,

[23]  Davis,  R.  L.,  Sinnamon,  J.  T.  and  Cox,  D.  L.  (1982)  Voice  verification

upgrade.  Report Texas  Instruments  Inc.

[24]  Rosenberg,  A.  E.  (1976)  'Automatic 'speaker  verification:  a  review'  Proc

IEEE 64(4)  475~487.

[25]  DeGeorge,  M.  (1981)

'Experiments  in  automatic  speaker  verification'

Carnahan  Conference  1981,  University  of Kentucky,  103-110.

[26]  Bunge, E., Hofker, U., Hohne, H. D. and Kriener,  B.  (1977)  'Report about
speaker-recognition investigations with theAUROS system' Frequenz  31(12)
382.

[27]  Kuhn, M.  H.  and Geppert, R.  (1980)  'A low cost speaker verification device'

Carnahan  Conf 1980,  University  of Kentucky,  57-61.

[28]  Ney,  H.  and  Gierloff,  R.  (1982)  'Speaker  recognition  using  a  weighting
technique'  IEEE  Int.  Conf.  on  Acoustics,  Speech  and  Signal  Processing
1645-1648

[29]  IBM  Corp.  (1967)  Speech  recognition  GB  1179029.  19  April  1967.
[30]  Perkin  Elmer  Corp.  (1970)  Speech  recognition  GB  1289202.  21  April  1970.
[31]  NCR  Corp  (1977)  Verification  GB  1532944.  21  Feb  1977.
[32]  Kashyap, R. L.  'Speaker recognition from an unknown utterance and speaker
speech interaction'  Tr  Acou.  Speech  &  Signal  Processing ASSP 24(6)  451.

[33]  Tokyo  Shibaura  Denki  (1983)  Individual  verification  apparatus  based  on

speech  recognition  JP  EP-86__:064.  27  Jan  1983.

[34]  Reitboeck,  H.  J.  (1977).  'Speaker identification  over telephone  transmission

channels'  Carnahan  1977,  University  of Kentucky,  237-238.

[35]  Shridhar,  M.,  Baraniecki,  M.  and  Mohankrishnan,  N.  (1982)  'A  unified
approach  to speaker verification with  noisy  speech  input'  Speech  Communi
cation  103-112.

[36]  Kiyohiro,  S.  (1985)  Text-Independent Speaker Recognition Experiments  using

Codebook  Computer Science  Dept  C-M  U,  9  April  1985.

[37]  Moore,  R.  K.  'Systems for  isolated  and connected word  recognition'  NATO

ASI 16  74-143  Springer-Vierlag.

[38]  Nagel,  R.  N.  and  Rosenfeld,  A.  (1977)  'Computer  detection  of  freehand

forgeries'  Trans  on  Computers  C 26(9)  895.

[39]  Rediffusion Computers Ltd (1983)  'Rediffusion introduces low-cost signature

verifier'  Financial  Times  24  Feb  1983,  19.

[40]  Chainer,  T.  J.,  Scranton,  R.  A.  and  Worthington  T.  K.  (1985)  Data  input

pen for  signature  verification  US  4513437.  23  April  1985.

[41]  Crane,  H.  D.  and  Ostrem,  J.  S.  (1983)  'Automatic  signature  verification

using a  three-axis force-sensitive  pen'  Trans  on  Sys.,  Man  &  Cybernet SMC-
13(3)  329-337.

[42]  Quest Automation Ltd (1979)  Transducer pad for electrographics GB 1539755.
[43]  Greenaway, D. L.  (1978)  Apparatus and Method for  Producing an  Electrical
Signal  Responsive  to  Handwriting  Characteristics  US  4122435.  24  Oct  1978.
[44]  Darringer, J.  A., Denil, N.  J.  and Evangelisti,  C.  J.  (1975)  'Speed pen' IBM

Tech  Disclosure  Bulletin  18(7)  2374-5.

[45]  Radice,  P.  F.  (l980)  Personal  Verification Device US  4234868.  18  Nov 1980.
[46]  Worthington,  T.  K.,  Chainer  T.  J.,  Williford,  J.  D.  and  Gundersen,  S.  C.
(1985)  'IBM  dynamic  signature  verification.'  Computer  Security,  Elsevier
Science  Publishers  BV,  129-54.

[47]  Zimmermann, K.  P. and Varady, M. J.  'Handwriter, identification from one

bit quantized  pressure  patterns'  Pattern  Recognition  18[1]  63-72.

[48]  Hale,  W.  J.  and  Paganini,  B.  J.  (1980)  'An automatic  personal verification

system based on signature writing habits'  Carnahan  Conf.  on Crime  Counter,  ·
University  of Kentucky,  121-125.

[49]  Stuckert,  P.  E.  (1979)  'Magnetic  pen  and  tablet'  IBM  Technical  Disclosure

Bui 22( 3)  1245-1251.

[50]  de  Bruyne,  P.  (1984)  'An  ultrasonic  radar  graphic  input  tablet'  Scienta

Electrica  1-26.

[51]  Lew,  J.  S.  (1980).  'Optimal  accelerometer  layouts  for  data  recovery  in

signature  verification'  IBM Journal  of R  &  D  24(4)  496-511.

[52]  Herbst, N.  M.  and Liu,  C.  N.  (1977)  'Automatic signature verification based

on  accelerometry'  IBM lour of R  &  D  245.

[53]  Liu,  C.  N.,  Herbst,  N.  M.  and Anthony, N:  J.  (1979)  'Automatic signature
verification:  system description and field  test results'  TR Sys.,  Man  &  Cyber
netics  SNC  9(1)  35.

[54]  de  Bruyne,  P.  (1977)  'Developments  in signature  verification'  Int  Conf on

Crime  Countermeasure,  Oxford  Univ.

[55]  Watson,  R.  S.  and  Pobgee,  P.  J.  (1980)  'A  computer  to  check  signatures'

Visible  Language  13(3).

[56]  Fox, P.  F.  (1982)  'A practical method of personal identification by signature

validation'  IACSS  Conference,  Zurich,  Switzerland.

[57]  Umphress, D. and Williams, G. (1985) 'Identity verification through keyboard

characteristics'  Int J  Man-Machine  Studies  263-273.

[58]  Haberman,  W.  and  Fejfar,  A.  (1976)  'Automatic identification of personnel
system  design  and  testing'

through,  speaker  and  signature  verification  -
Carnahan  Conference  1976,  Unive~sity of Kentucky,  23-30.

