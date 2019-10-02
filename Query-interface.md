# Query interface

FasTnT EPCIS repository implements a full query interface as defined in the GS1 EPCIS 1.2 specification. The available queries are:
 - GetStandardVeresion
 - GetVendorVersion
 - GetQueryNames
 - Poll
 - Subscribe
 - Unsubscribe
 - GetSubscriptionIDs

## Endpoints

There are multiple endpoints available for queries in the repositories:

 - [SOAP endpoint](Query-interface-SOAP): `/v1_2/Query.svc`
 - [XML endpoint](Query-interface-XML): `/v1_2/Query`

 There is also another REST endpoint for the EPCIS 2.0 specification compliance *(still in draft)*: [EPCIS 2.0 query endpoint](Query-interface-2.0)

 ## Generalities

 The queries are executed synchronously against the PostgreSQL database, and the results are returned in the same HTTP connection the query was made.

 The specification allows the implementation of AS2 protocol for query interface, that allows to perform asynchronous queries, but this is not implemented yet in FasTnT EPCIS repository.