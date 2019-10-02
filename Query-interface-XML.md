# XML query interface

The endpoint for the query interface is `/v1_2/Query`.
All the different queries are made on the EPCIS 1.2 repository using XML binding and content-type `application/xml` or `text/xml`.

## GetStandardVersion

This query returns the currently implemented version of GS1's EPCIS standard. The returned value is **1.2**.

Query: 
```
$curl -X POST http://localhost:54805/v1_2/Query -d
<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-01-26T20:10:01.8111457Z" schemaVersion="1">
  <EPCISBody>
    <epcisq:GetStandardVersion />
  </EPCISBody>
</epcisq:EPCISQueryDocument>
```

Response:
```
HTTP/1.1 200 OK

<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-10-02T09:35:52.7056476Z" schemaVersion="1">
    <EPCISBody>
        <epcisq:GetStandardVersionResult>1.2</epcisq:GetStandardVersionResult>
    </EPCISBody>
</epcisq:EPCISQueryDocument>
```

## GetVendorVersion

This query returns the current version of FasTnT EPCIS repository.

Query: 
```
$curl -X POST http://localhost:54805/v1_2/Query -d
<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-01-26T20:10:01.8111457Z" schemaVersion="1">
  <EPCISBody>
    <epcisq:GetVendorVersion />
  </EPCISBody>
</epcisq:EPCISQueryDocument>
```

Response:
```
HTTP/1.1 200 OK

<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-10-02T09:36:12.4854576Z" schemaVersion="1">
    <EPCISBody>
        <epcisq:GetVendorVersionResult>1.2.0</epcisq:GetVendorVersionResult>
    </EPCISBody>
</epcisq:EPCISQueryDocument>
```

## GetQueryNames

This query returns the implemented queries allowed by this EPCIS repository implementation.

Query: 
```
$curl -X POST http://localhost:54805/v1_2/Query -d
<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-01-26T20:10:01.8111457Z" schemaVersion="1">
  <EPCISBody>
    <epcisq:GetQueryNames />
  </EPCISBody>
</epcisq:EPCISQueryDocument>
```

Response:
```
HTTP/1.1 200 OK

<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-10-02T09:35:34.3544635Z" schemaVersion="1">
    <EPCISBody>
        <epcisq:GetQueryNamesResult>
            <string>SimpleEventQuery</string>
            <string>SimpleMasterDataQuery</string>
        </epcisq:GetQueryNamesResult>
    </EPCISBody>
</epcisq:EPCISQueryDocument>
```

## Poll

There are 2 available queries by default:
 - SimpleEventQuery
 - SimpleMasterDataQuery

Each of these queries have a set of accepted parameters that you can find in the specification document, and you can find examples of most of them in the Postmand example collection.

## Subscribe

Create a new subscription on the EPCIS server.
See the [subscription](Subscription.md) page for more details.

## Unsubscribe

Remove an existing subscription from the EPCIS server.
See the [subscription](Subscription.md) page for more details.

## List all subscription IDs

This query returns the existing subscription IDs registered in the EPCIS repository.

Query: 
```
$curl -X POST http://localhost:54805/v1_2/Query -d
<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-01-26T20:10:01.8111457Z" schemaVersion="1">
  <EPCISBody>
  	<epcisq:GetSubscriptionIDs>
    	<queryName>SimpleEventQuery</queryName>
    </epcisq:GetSubscriptionIDs>
  </EPCISBody>
</epcisq:EPCISQueryDocument>
```

Response:

``` 
HTTP/1.1 200 OK

<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-10-02T09:53:21.1887075Z" schemaVersion="1">
    <EPCISBody>
        <epcisq:GetSubscriptionIDsResult />
    </EPCISBody>
</epcisq:EPCISQueryDocument>
```