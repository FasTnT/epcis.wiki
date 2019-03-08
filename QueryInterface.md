# Query interface

FasTnT EPCIS repository implements a full query interface as defined in the 1.2 specification. The available queries are:
 - GetStandardVeresion
 - GetVendorVersion
 - GetQueryNames
 - Poll
 - Subscribe
 - Unsubscribe
 - GetSubscriptionIDs

All the different queries supports multiple content-types:
 - XML: `test/xml` or `application/xml`
 - SOAP: `application/soap+xml`

The requests examples in this wiki are in XML format, you can find more details and SOAP examples in the Postman collections in the source code.

## GetStandardVersion

This query returns the currently implemented version of GS1's EPCIS standard. The returned value is **1.2**.

Query: 
```
$curl -X POST http://localhost:54805/EpcisServices/1.2/Query -d
<?xml version="1.0" encoding="UTF-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" schemaVersion="1" creationDate="2019-03-07T14:06:20.685Z">
  <EPCISBody>
    <epcisq:GetStandardVersion />
  </EPCISBody>
</epcisq:EPCISQueryDocument>
```

Response:
```
HTTP/1.1 200 OK

<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" creationDate="2019-03-08T14:06:20.954Z" schemaVersion="1">
    <EPCISBody>
        <epcisq:GetStandardVersionResult>1.2</epcisq:GetStandardVersionResult>
    </EPCISBody>
</epcisq:EPCISQueryDocument>
```

## GetVendorVersion

This query returns the current version of FasTnT EPCIS repository.

Query: 
```
$curl -X POST http://localhost:54805/EpcisServices/1.2/Query -d
<?xml version="1.0" encoding="UTF-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1" schemaVersion="1" creationDate="2019-03-08T14:08:15.257Z">
  <EPCISBody>
    <epcisq:GetVendorVersion />
  </EPCISBody>
</epcisq:EPCISQueryDocument>
```

Response:
```
HTTP/1.1 200 OK

<?xml version="1.0" encoding="utf-8"?>
<epcisq:EPCISQueryDocument xmlns:epcisq="urn:epcglobal:epcis-query:xsd:1"  creationDate="2019-03-08T14:08:15.639Z" schemaVersion="1">
    <EPCISBody>
        <epcisq:GetVendorVersionResult>0.4.0</epcisq:GetVendorVersionResult>
    </EPCISBody>
</epcisq:EPCISQueryDocument>
```

## GetQueryNames


## Poll

There are 2 available queries by default:
 - SimpleEventQuery
 - SimpleMasterDataQuery

## Subscribe

Create a new subscription on the EPCIS server.
See the [subscription](subscription.md) page for more details.

## Unsubscribe

Remove an existing subscription from the EPCIS server.
See the [subscription](subscription.md) page for more details.