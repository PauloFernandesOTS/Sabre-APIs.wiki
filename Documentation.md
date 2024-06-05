Dev Studio [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#dev-studio)
[Saber Dev Studio](https://developer.sabre.com/) is a portal for Saber APIs developers, which hosts:

[service documentation](https://developer.sabre.com/product-catalog)
[general documentation](https://developer.sabre.com/guides/travel-agency)
[examples of using](https://developer.sabre.com/solutions)
[list of updates](https://developer.sabre.com/release_notes)
[blog](https://developer.sabre.com/blog)
For each service on Dev Studio there is a page with a description and example of a request and response, as well as a page with resources, which presents:

history of service version changes (Release Notes)
documentation for a service request (Request Documentation)
Response Documentation
examples of requests and responses (Samples)
link to WSDL file (WSDL)
link to XSD request and response schemas (Schemas)
Saber APIs Newsletter [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d1%80%d0%b0%d1%81%d1%81%d1%8b%d0%bb%d0%ba%d0%b0-sabre-apis)
The Saber APIs mailing list contains information about new services and products, important changes and other news. To subscribe to the newsletter, you must send an email address to your Saber supervisor.

Saber Central [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#sabre-central)
[Saber Central](https://central.sabre.com/) is the Saber agent portal that provides Saber news, training, product documentation, and other information. Any [Saber account](https://andreypolyak.github.io/sabre-apis-ru/configuration.html#%d1%83%d1%87%d0%b5%d1%82%d0%bd%d1%8b%d0%b5-%d0%b7%d0%b0%d0%bf%d0%b8%d1%81%d0%b8-%d0%bf%d0%be%d0%bb%d1%8c%d0%b7%d0%be%d0%b2%d0%b0%d1%82%d0%b5%d0%bb%d0%b5%d0%b9-epr) can be used to login .

Saber Central Marketpace [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#sabre-central-marketpace)
[Saber Central Marketplace](https://central.sabre.com/marketplace) is Saber's agent portal where descriptions of all Saber products are available. Any [Saber account](https://andreypolyak.github.io/sabre-apis-ru/configuration.html#%d1%83%d1%87%d0%b5%d1%82%d0%bd%d1%8b%d0%b5-%d0%b7%d0%b0%d0%bf%d0%b8%d1%81%d0%b8-%d0%bf%d0%be%d0%bb%d1%8c%d0%b7%d0%be%d0%b2%d0%b0%d1%82%d0%b5%d0%bb%d0%b5%d0%b9-epr) can be used to login .

Finder [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#finder)
[Finder](https://central.sabre.com/s/finder) is a reference system for all Saber terminal commands and settings. Any [Saber account](https://andreypolyak.github.io/sabre-apis-ru/configuration.html#%d1%83%d1%87%d0%b5%d1%82%d0%bd%d1%8b%d0%b5-%d0%b7%d0%b0%d0%bf%d0%b8%d1%81%d0%b8-%d0%bf%d0%be%d0%bb%d1%8c%d0%b7%d0%be%d0%b2%d0%b0%d1%82%d0%b5%d0%bb%d0%b5%d0%b9-epr) can be used to login .

Saber format reference [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d1%81%d0%bf%d1%80%d0%b0%d0%b2%d0%be%d1%87%d0%bd%d0%b8%d0%ba-%d1%84%d0%be%d1%80%d0%bc%d0%b0%d1%82%d0%be%d0%b2-sabre)
The Saber Formats Reference is available for download on the [Saber Helpdesk](http://airts.ru/upload/Manuals_and_Installers/Manuals/Practice_manuals/Format.pdf) .

Saber Services [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d1%81%d0%b5%d1%80%d0%b2%d0%b8%d1%81%d1%8b-sabre)
There are two types of services in Saber: SOAP and REST. This guide describes interaction only with SOAP services.

SOAP protocol [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d0%bf%d1%80%d0%be%d1%82%d0%be%d0%ba%d0%be%d0%bb-soap)
SOAP is a messaging protocol between multiple systems that uses XML markup language for messages.

To interact with Saber SOAP services, you must send a specially structured message in XML format via the HTTPS protocol. In response, the Saber service will send a message with the results of the request. All messages originating from Saber services must always be initiated by a request from the agency system.

To encrypt data when sending requests to Saber services and receiving responses from them, the TLS cryptographic protocol version 1.2 and higher is used.

Messages [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d1%81%d0%be%d0%be%d0%b1%d1%89%d0%b5%d0%bd%d0%b8%d1%8f)
Messages sent using SOAP services must be wrapped in so-called. envelope (Envelope). A SOAP envelope must contain a message header (Header) and its body (Body).

`Copy
SOAP envelope
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
  <SOAP-ENV:Header>
    <!-- Заголовок сообщения-->
  </SOAP-ENV:Header>
  <SOAP-ENV:Body>
    <!-- Тело сообщения-->
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
The following elements must be added to the message header:

/SOAP-ENV:Envelope/SOAP-ENV:Header/MessageHeader/From/PartyId— sender identifier. Can be chosen randomly by the sender. In the response to the request it will be indicated as the recipient ID
/SOAP-ENV:Envelope/SOAP-ENV:Header/MessageHeader/To/PartyId— recipient identifier. Can be chosen randomly by the sender. In the response to the request it will be indicated as the sender ID
/SOAP-ENV:Envelope/SOAP-ENV:Header/MessageHeader/ConversationId— dialogue identifier. Can be chosen randomly by the sender. It will be used in the request response as the dialog identifier
/SOAP-ENV:Envelope/SOAP-ENV:Header/MessageHeader/MessageData/MessageId— message identifier. Can be chosen randomly by the sender. It will be used in the request response as the ID of the message for which the response is sent
/SOAP-ENV:Envelope/SOAP-ENV:Header/MessageHeader/MessageData/Timestamp— time of sending the message. Can be specified arbitrarily by the sender
/SOAP-ENV:Envelope/SOAP-ENV:Header/MessageHeader/Action— name of [the service used](https://andreypolyak.github.io/sabre-apis-ru/services.html)
/SOAP-ENV:Envelope/SOAP-ENV:Header/Security/BinarySecurityToken— session token or access token (used for all requests except the request to create a session or access token, for more details see [Authentication](https://andreypolyak.github.io/sabre-apis-ru/authentication.html) )
Copy
Example
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
  <SOAP-ENV:Header>
    <MessageHeader xmlns="http://www.ebxml.org/namespaces/messageHeader">
      <From>
        <PartyId>Agency</PartyId>
      </From>
      <To>
        <PartyId>Sabre</PartyId>
      </To>
      <ConversationId>694ec185-72b5-40c8-bdb8-2d11efb16e0a</ConversationId>
      <MessageData>
        <MessageId>21d22b9c-69d1-4f82-a602-f814be4c0ac7</MessageId>
        <Timestamp>2018-04-02T19:35:13</Timestamp>
      </MessageData>
      <Action>CreatePassengerNameRecordRQ</Action>
    </MessageHeader>
    <Security xmlns="http://schemas.xmlsoap.org/ws/2002/12/secext">
      <BinarySecurityToken>Shared/IDL:IceSess\/SessMgr:1\.0.IDL/Common/!ICESMS\/ACPCRTC!ICESMSLB\/CRT.LB!-3161758208100314490!1658458!0</BinarySecurityToken>
    </Security>
  </SOAP-ENV:Header>
  <SOAP-ENV:Body>
    <!-- Тело сообщения -->
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>`
Data compression [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d0%ba%d0%be%d0%bc%d0%bf%d1%80%d0%b5%d1%81%d1%81%d0%b8%d1%8f-%d0%b4%d0%b0%d0%bd%d0%bd%d1%8b%d1%85)
Accept-EncodingTo speed up receiving responses from Saber services, it is recommended to enable gzip compression of responses by specifying a parameter with the value in the HTTP request headers gzip, deflate:

Copy
Heading
Accept-Encoding: gzip, deflate
Environments and addresses for sending requests [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d1%81%d1%80%d0%b5%d0%b4%d1%8b-%d0%b8-%d0%b0%d0%b4%d1%80%d0%b5%d1%81%d0%b0-%d0%b4%d0%bb%d1%8f-%d0%be%d1%82%d0%bf%d1%80%d0%b0%d0%b2%d0%ba%d0%b8-%d0%b7%d0%b0%d0%bf%d1%80%d0%be%d1%81%d0%be%d0%b2)
There are two work environments in Saber:

CERT . Test environment for developing and debugging applications. In this environment, you can create test bookings and issue tickets without having to cancel them. The environment is connected to carrier test environments, so some activities may not be available there (see below). Address for sending requests:https://webservices.cert.platform.sabre.com
PROD . “Combat” environment for use in applications. The environment is connected to the carriers' combat environments. Address for sending requests:https://webservices.platform.sabre.com
Each environment corresponds to a special assembly of the Saber Red terminal: [PROD](http://updatesite.my.sabre.com/updatesite/installers/jre/srw.html) , [CERT](http://updatesite.my.cert.sabre.com/updatesite/installers/jre/srw.html) .

The environments are independent of each other, meaning that if you make any changes in one environment (creating a reservation, changing settings, creating or changing accounts, etc.), these changes will not be transferred to the other environment. However, twice a year the test environment is cleaned and a previously completed copy of the production environment is deployed on it. Agencies are notified of this in advance [by mail](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d1%80%d0%b0%d1%81%d1%81%d1%8b%d0%bb%d0%ba%d0%b0-sabre-apis) .

The nugget that is created contains PCC [accounts](https://andreypolyak.github.io/sabre-apis-ru/configuration.html#%d1%83%d1%87%d0%b5%d1%82%d0%bd%d1%8b%d0%b5-%d0%b7%d0%b0%d0%bf%d0%b8%d1%81%d0%b8-%d0%bf%d0%be%d0%bb%d1%8c%d0%b7%d0%be%d0%b2%d0%b0%d1%82%d0%b5%d0%bb%d0%b5%d0%b9-epr) and [settings](https://andreypolyak.github.io/sabre-apis-ru/tjr-settings.html) , but does not contain reservations or tickets. Therefore, it is not recommended to change or create accounts or settings in the test environment between creating an environment snapshot and deploying it to the test environment.

When working in a CERT environment , you may encounter problems obtaining availability information, confirming reservations, and issuing tickets for some carriers. To avoid these problems, it is recommended to test on the following carriers:

EY - Etihad
B2 - Belavia
DV - SCAT Airlines
KC - Air Astana
AA - American Airlines
It is also recommended to create reservations with earlier departure dates (no more than a week from the current date).

Terminal commands [#](https://andreypolyak.github.io/sabre-apis-ru/introduction.html#%d1%82%d0%b5%d1%80%d0%bc%d0%b8%d0%bd%d0%b0%d0%bb%d1%8c%d0%bd%d1%8b%d0%b5-%d0%ba%d0%be%d0%bc%d0%b0%d0%bd%d0%b4%d1%8b)
Many Saber services have similar commands available in the Saber terminal (blue screen). The corresponding command can be seen in the documentation for some services, as well as in the response to the request, if you specify the value trueof the attribute in the root element of the latter ReturnHostCommand. This option is provided for those services whose name contains the letters LLS, for example the [IgnoreTransactionLLSRQ](https://developer.sabre.com/docs/read/soap_apis/management/itinerary/Ignore_Transaction) service (ignoring a reservation).

Copy
Example request
<IgnoreTransactionRQ ReturnHostCommand="true" Version="2.0.0" xmlns="http://webservices.sabre.com/sabreXML/2011/10"/>
The response to this request will indicate a similar command for the Saber terminal - I.

Copy
Sample answer
<IgnoreTransactionRS Version="2.0.0" xmlns="http://webservices.sabre.com/sabreXML/2011/10" xmlns:stl="http://services.sabre.com/STL/v01" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <stl:ApplicationResults status="Complete">
    <stl:Success timeStamp="2018-04-03T12:05:22-05:00">
      <stl:SystemSpecificResults>
        <stl:HostCommand LNIATA="10EB49">I</stl:HostCommand>
      </stl:SystemSpecificResults>
    </stl:Success>
  </stl:ApplicationResults>
</IgnoreTransactionRS>