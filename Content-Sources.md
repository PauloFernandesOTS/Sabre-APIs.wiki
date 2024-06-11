# ATPCO - Traditional FSC - Edifact

Airline Tariff Publishing Company. ATPCO is the world's leader in the collection and distribution of airline fare and fare-related data. It collects this information from more than 450 airlines worldwide and distribute it to global distribution systems (GDS) such as Amadeus, Travelport, and Sabre; online travel agents (Expedia and ITA); and other computer reservation systems (CRS). ATPCO makes this process more efficient by permitting each airline to submit and distribute its information through its systems, thereby giving each CRS/GDS the opportunity for a single source of fare-related data. 

One of its unique features is an Automated Rules product. It permits a CRS/GDS to automatically load its pricing rule data tables without significant human intervention, thereby allowing new fares to be sold in the marketplace in the shortest possible time.

# NDC - New Distribution Capability

NDC (New Distribution Capability) is a travel industry-supported program (NDC Program) launched by IATA for the development and market adoption of a new, XML-based data transmission standard (NDC Standard).

NDC Capabilities Highlights

MULTI-PASSENGER   / TYPE​

 
SHOP \|   complex itineraries and offers by bound​

 
PRICE \|   reprice​

 
BOOK​

 
PAY \|   Deferred payment model​

 
CANCEL​

 
VOID​

 
REFUND​

 
VOL.   EXCHANGE \| Deferred Payment​

 
CANCEL TICKET   & RETAIN VALUE​

 
USE RETAINED   VALUE AGAINST NEW ORDER​

 
SEATS \| Shop, book, pay, cancel, void, refund​

 
ENHANCED ORDER   SYNCHRONIZATION​

 
MIXED CONTENT   PNR ​

 
BACK   OFFICE \| IUR​





# LCC - Low Cost Carriers

LCCs stands for Low-Cost Carriers. There are numerous Sabre Instant Purchase carriers which are also known as LCCs. Instant Purchase enables direct payment to the carrier and seamlessly integrates into the travel agency's back-office accounting system.
This solution allows you to shop, book and fulfill Air Extras, such as bags, seats, etc.

## Agency Activation

Today agency activation is done upon request from Agency account manager, or OTS team. This means that PCC/TJR will need to be updated to have the XML airline active, to be able to shop, book and fulfill this content.

Product Management is working on global agency activation, meaning all PCCs/TJRs will be updated to have these XML airlines active, and be able to shop, book and fulfill this content.  
a.	PCCs/TJR set up process with TJR team.

## Creating LCC Sabre booking

For of most of these LCCs advanced purchase is 180 days, and this could dynamically vary per airline.

• Post booking services soon will be available (Q3/Q4 2024). Post booking services means transactions on a
purchased reservation.

• Currently for Sabre Air Connect only credit card is supported as form of payment.

• It will depend per airline, which Credit/Debit card types are accepted.

• Suggested in booking flow references to add 3DOCs as part of mandatory info.

Most of the airlines require date of birth, gender, passport, and Nationality details to allow purchase. In case
the airline requires so and the customer did not add into the booking, ticketing will be rejected by the airline
and a message will be received indicating DOB required.

**Note**: Sabre PNR mandatory fields such as Name, itinerary, phone, ticketing time limit etc

**➢ E-mail Address**

**➢ Credit or Debit card data**

**➢ Credit Card Holder Details CC/**

   **Suggested to add 3DOCS (DOB, gender, passport, Nationality)**


In the table below, you will find info, for LCC airlines which requires DOB/docs to complete the LCC booking. Please be aware, this info it is based on testing conducted in lower environments and is subject to changes, especially in production.


Carrier | Test Route | Mandatory pax data
-- | -- | --
G9 | SHJKTM | DOB, gender,   nationality
E5 | HBEJED | DOB, gender,   nationality
W6 | STNKRK | DOB, gender
W4 | MXPBCN | DOB, gender
W9 | LNTBOJ | DOB, gender
5W | ALAAUH | DOB, gender
DG | BCDCEB | DOB, gender,   nationality
5J | BCDCEB | DOB, gender,   nationality
XC | AYTDUS | DOB, gender
XR | FUEDUS | DOB, gender
MM | KMIKIX | DOB, gender,   nationality
3L | MUXAUH | DOB, gender,   nationality
3O | RMUOUD | DOB, gender,   nationality
N0 | BKKOSL | DOB, gender
Z0 | LONMIA | DOB, gender
3F | LEDEVN | DOB, gender,   nationality
5F | RMOMUC | DOB, gender,   nationality
CD | AMSCUR | DOB, gender
H4 | CLJDUB | DOB, gender,   nationality
6E | DELHGI | gender
MZ | AXJFUK | DOB, gender
SY | DENMPS | DOB, gender
[2nd phase] carriers to be activated on 12 June 24
9P | ISBMCT | DOB, gender,   nationality
G4 | DSMAUS | DOB, gender
DI | HRGHAM | gender
D7 (airasia) | KULHND | DOB, gender
AK (airasia) | SINKUL | DOB, gender



