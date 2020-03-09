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

There are 2 different endpoints available for queries in the repository:

 - [SOAP endpoint](Query-interface-SOAP): `/v1_2/Query.svc`
 - [XML endpoint](Query-interface-XML): `/v1_2/Query`

 ## Generalities

 The queries are executed synchronously against the PostgreSQL database, and the results are returned in the same HTTP connection the query was made.

 The specification allows the implementation of AS2 protocol for query interface, that allows to perform asynchronous queries, but this is not implemented yet in FasTnT EPCIS repository.