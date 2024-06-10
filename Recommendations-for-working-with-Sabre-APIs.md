
# Introduction

This document consolidates information on a variety of topics relevant to developers and agents. It serves as an extension to Sabre’s existing resources, providing recommendations for effectively working with Sabre APIs.

[Recommendations for Working with Sabre APIs.docx](https://github.com/user-attachments/files/15779327/Recommendations.for.Working.with.Sabre.APIs.docx)



## Beginning of Work

The purpose of these recommendations is to describe the basic concepts and approaches when
using Sabre APIs to build B2B and B2C solutions designed for booking airline tickets. Please
note that these recommendations do not replace the documentation for Sabre APIs and the Sabre
system, but complement them. The manual is aimed at software developers, but is compiled
taking into account the fact that the development is also accompanied by a specialist who has
been trained to work in the Sabre system.

## Sabre configuration

PCC (Pseudo City Code) is a unique identifier of a point of sale (office) in the Sabre
system. It is by this identifier that Sabre and carriers identify agencies.
One agency may have several PCCs, for example, for different points of sale or for
different purposes (for example, for booking and ticketing).
When working through Sabre APIs, a special type of PCC is used - iPCC (Internet
PCC). iPCC includes a tool for searching flights with the lowest price - Bargain
Finder Max (BFM) . iPCC is also used to create sessions for working with Sabre
services. In all other aspects, iPCC is no different from any other PCC.

## PCC settings

Each PCC has a number of settings called [TJR (Travel Journal Record)](https://central.sabre.com/s/article/tjr-components-index) . TJR settings define various aspects of the Sabre system operation and are applicable both for work through Sabre APIs and for work through the terminal. The following required and optional settings are recommended for all PCCs (including iPCCs) used.
PCC settings can be changed by the agency itself in the terminal (using the terminal commands below) or by request sent to Sabre helpdesk .

## Authentication

Two mechanisms can be used to authenticate with Sabre when using Sabre APIs:

• sessions

• access tokens

## List of services

This section provides a list of services used in these recommendations. A complete list of Sabre
severities is available on the Sabre Dev Studio [portal](https://developer.sabre.com/) .

## Postman collection

[Postman ](https://www.postman.com/) is a popular free API testing tool. To make it easier to work with Sabre
APIs, all examples from these recommendations are available as a Postman
collection.

LCC Content - Best Practices
[EXTERNAL - Draft - Sabre Air Connect - Best practices.pdf](https://github.com/user-attachments/files/15766406/EXTERNAL.-.Draft.-.Sabre.Air.Connect.-.Best.practices.pdf)


NDC Content - Sabre Offers and Orders APIS - Best Practices
[Sabre Offers and Orders APIs user guide v1.6.pdf](https://github.com/user-attachments/files/15766458/Sabre.Offers.and.Orders.APIs.user.guide.v1.6.pdf)



