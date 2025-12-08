# What's AWACS?

AWACS is a standalone system to interact, scrape and analyze the air freight rate market

In other words, aifreight market forensics

# Aifreight Market Forensics

Leveraging [WebCargo](https://www.webcargo.co/) API, AWACS checks airfreight rates in real time, aggregates them and provide useful stats & insights based on real data

AWACS allows you to search, place and handle a booking, but also let you know which destination Lufthansa has the best rate for a medium shipment, as well as which are the 3 cheapest carriers for the most common freight you ship to PVG or JFK

|                        Booking Management                       |                                                                       Live Rates Monitoring                                                                      |                                         Live Statistics & Analytics                                         |
|:---------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------:|
| search for flight options, book a shipment, modify or cancel it | 2-3 times a day checks the rates and flight options on a set of destinations for many freight configurations* and register rates from all carriers into database | aggregate historical rates data into statistics and analytics, updated live as the system ingests more data |

\* configurations means *prototypical shipments*, see [Core Concept](#core-concept) below

# Core Concept

The core idea is to derive a fixed set of *prototypical shipments* from real shipments data and over time track the rates of those *prototypical shipments* for a defined set of destinations

*prototypical shipments* are of 2 kinds:

- **fixed**: standard/manually set by user (like: 3pcs 1250.00kg 7.40cbm)
- **dynamic**: derived from real shipments booked, based on custom-tailored parameters (like: the median shipment, given density ratio between 1:4 and 1:5 and weight between 1200 and 2500 kg)

Use the data gathered on such *prototypical shipments* to produce precise statistics and analytics to understand the real trends on key market destinations and carriers
