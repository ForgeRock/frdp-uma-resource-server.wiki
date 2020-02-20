# Why 

The Content Server (CS) contains "content" that is associated to a resource.  It is assumed that the "content" is JSON data.  The "content" is used during the UMA use cases.  The Content Server may be an existing system or may be a new service.  The Resource Server needs a flexible way to configure access to different Content Servers that expose a REST interface.

# How

An UMA resource may be associated with content.  If there is content, the Resource Server can be configured to either store the content (JSON) in a default Content Server or provide a reference (URL) to an external Content Server.

The system needs to support multiple Content Server configurations.  Each content server may be configured to support the following operations:
* Create
* Read
* Update
* Delete

The system needs to support the two types of Content Servers:
* Content that can be managed (created / updated / deleted) by the Resource Server
When creating / registering a new UMA resource, the Resource Server may be configured to managed the content's life-cycle (via a RO application)
For a "create" operation, the full URL, of the newly created content, is stored in the resource's meta data (`content.url`)
* Content is only "referenced' by the Resource Server
When creating / registering a new UMA resource, the Resource Server is given a URL, this should be verified
For a "create" operation, the URL is stored in the resource's meta data (`content.url`)

# What

## Resources:

All resources, in the Resource Server, have meta-data.  When a resource is associated to content (JSON) a content object is added to the meta-data.

The content object supports the following elements:

| Element | Type | Description | Required |
| ------- | ---- | ----------- | -------- |
| csid | Attribute | Content Server identifier | true |
| url | Attribute | HTTP URL | true

### Examples

The embedded (default) content server:
```json
{
    "meta": { },
    "content" : {
        "csid": "mongo",
        "url": "https://content.example.com:443/content-server/data/3580def2-c1f5-4043-b955-46e0ced14a47"
    },
    "register": "..."
}
```

An external (FHIR) server:
```json
{
    "meta": { },
    "content" : {
        "csid": "fhir",
        "url": "https://thinkon.smilecdr.com/fhir-request/Claim?patient=4702"
    },
    "register": "..."
}
```


