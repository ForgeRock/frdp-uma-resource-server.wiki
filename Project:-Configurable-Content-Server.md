# Why 

The Content Server (CS) contains "content" that is associated to a resource.  It is assumed that the "content" is JSON data.  The "content" is used during the UMA use cases.  The Content Server may be an existing system or may be a new service.  The Resource Server needs a flexible way to configure access to different Content Servers that expose a REST interface.

# How

An UMA resource may be associated with content.  If there is content, the Resource Server can be configured to either store the content (JSON) in a default Content Server or provide a reference (URL) to an external Content Server.

The system needs to support multiple Content Server configurations.  Each content server may be configured to support the following operations:
- Create
- Read
- Update
- Delete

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
| `csid` | Attribute | Content Server identifier | true |
| `url` | Attribute | HTTP URL | true

### Examples

The embedded (default) content server:
```json
{
    "meta": { },
    "content" : {
        "csid": "default",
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

## Content life-cycle:

When content is associated with a resource the following procedures will apply:

### Create, option 1: URL is provided

1. The Resource Owner application provides the following data: \
the Content Server Identifier (`csid`) ... if missing, use the default `csid` \
a **URL that references the content**
1. The "create" operation, for a provided "url", supports two configurations for an **action** \
If **action** is `get` ... the URL is tested, if the response is not a `200:OK`, an error is generated \
If **action** is `reference` ... no test is performed
1. Store the URL and the `csid` in the resource record

Sample "create" POST with URL:

```json
{
    "meta": { },
    "content": {
        "csid": "fhir",
        "uri": "https://content.example.com/data/mydata"
    }
}
```

### Create, option 2: JSON data is provided

1. The Resource Owner application provides the following data: \
the Content Server Identifier (`csid`) ... if missing, use the default `csid` \
the JSON data
1. The configured Content Server "create" operation is used to store the JSON data, if not successful an error is returned \
It is assumed that the **action** will be `post`. (mapped to HTTP POST Method) \
The "url" attribute (`servers.{csid}.operations.create.url`) will be used for the create operation \
Get any headers that are defined (`servers.{csid}.operations.create.headers`) \
The operation, for storing the JSON data, MUST return the URL in the HTTP Response Header named `Location`
1. Store the URL (returned from the create operation) and the csid in the resource record

Sample "create" POST with data, default `csid` is used:

```json
{
    "meta": { },
    "content": {
        "csid": "default",
        "data": { }
    }
}
```

### Read

1. Get the content URL from the resource data (`content.url`) and the Content Server Id (`content.csid`)
1. Get the **action** defined for the "read" operation (`servers.{csid}.operations.read.action`)
1. If **action** is `get` \
Get any headers that are defined for the "read" operation (`servers.{csid}.operations.read.headers`) \
Execute HTTP GET method to obtain the content data, assumed JSON \
Return the content \
1. Else (**action** is `reference`) \
Return the URL

### Update

1. Get the content URL from the resource data (`content.url`) and the Content Server Id (`content.csid`)
1. Does the Content Server implement the "update" operation, if not return error
1. Get the HTTP method defined for the "update" operation (`servers.{csid}.operations.update.method`)
1. Get any headers that are defined for the "update" operation (`servers.{csid}.operations.update.headers`)
1. Use the provided JSON data to replace the existing content
1. Execute HTTP method to update the content data

### Delete

1. Get the content URL from the resource data (`content.url`) and the Content Server Id (`content.csid`)
1. Does the Content Server implement the "delete" operation, if not return error
1. Get the HTTP method defined for the "delete" operation (`servers.{csid}.operations.delete.method`)
1. Get any headers that are defined for the "delete" operation (`servers.{csid}.operations.delete.headers`)
1. Execute HTTP method to delete the content data

## Configuration:


A JSON file content-server.json will contain the configuration of all Content Servers.

| Elements | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| `default` | Attribute | The default Content Server id | true
| `servers` | Array | A collection of JSON objects that represent a REST service | true
| `servers.{csid}` | Object | Identifier for the content server | true
| `servers.{csid}.label` | Attribute | Short name for the service, used by an end-user interface | false
| `servers.{csid}.description` | Attribute | Details about the service, used by an end-user interface | false
| `servers.{csid}.comment` | Attribute | Any comment related to the service | false
| `servers.{csid}.enabled` | Attribute | Is the server available for use | true
| `servers.{csid}.reference` | Attribute | URL is "reference" only, do not process operations (default: false) | false
| `servers.{csid}.operations` | Object | Contains available processing operations (see below) | true
| `servers.{csid}.operations.{opid}` | Object | Identifier for the operation | true
| `servers.{csid}.operations.{opid}.action` | Attribute | What should be done with the URL | true
| `servers.{csid}.operations.{opid}.url` | Attribute | HTTP URL, primarily for create [POST] | true 
| `servers.{csid}.operations.{opid}.headers` | Object | Contains HTTP headers that will be added to the request | false
| `servers.{csid}.operations.{opid}.headers.{name}` | Attribute | Header name and its value | false

### Operations

These define what capabilities the Resource Server will allow for a given Content Server

- create \
Creates / stores new content related to a given resource.  \
If the method is "post", the returned URL is saved \
If the method is "get", the URL is derived and then tested, if success (200: OK) then the URL is saved
- read \
Obtains the resource's related content by using the "method" and the URL
- update \
Replaces the resource's related content by using the "method" and the URL
- delete \
Removes the resource's related content by using the "method" and the URL

### Actions

| Name | Description | Notes |
| ---- | ----------- | ----- |
| `post` | HTTP POST Method | Requires setting the "url" attribute. Will use defined headers
| `get` | HTTP GET Method	| Will use defined headers
| `put` | HTTP PUT Method	| Will use defined headers
| `delete` | HTTP DELETE Method | Will use defined headers
| `reference` | manage URL value only | The URL will not be used to access any external service

### Example

`content-server.json`

The `default` attribute is set to a configured server.  This is used when an application (RO and RqP) does not specify the Content Server Identifier (`csid`). There are three configured Content Servers, only one is enabled

| CSid | Description | Operations
| ---- | ----------- | ----------
| `mongo` | Default reference Content Server which used MongoDB to store resource content | **create**: Uses HTTP POST to the URL defined in the "url" attribute Will include the declared headers
| | | **read**: Uses HTTP GET with the stored resource `content.url` attribute. Will include the declared headers
| | | **update**: Uses HTTP PUT with the stored resource `content.url` attribute. Will include the declared headers
| | | **delete**: Uses HTTP GET with the stored resource `content.url` attribute
| `fhir` | No JSON content is ever provided ... a URL is provided when the resource is created | **create**: Uses HTTP GET with the content.url attribute, test the existence of a valid URL. Will include the declared headers. Generates an error if GET fails (not 200:OK)
| | | **read**: Uses HTTP GET with the stored resource content.url attribute, obtains the content from the external service. Will include the declared headers
| | | **update**: Will replace the value of the content.url attribute
| | | **delete**: Will delete the value of the content.url attribute
| `refurl` | No JSON content is ever provided ... a URL is provided when the resource is created | **create**: Will set the value of the content.url attribute.
| | | **read**: Will read the value of the content.url attribute, and return the URL 
| | | **update**: Will replace the value of the content.url attribute
| | | **delete**: Will delete the value of the content.url attribute

```json
{
    "comment": "Content Services",
    "services": [
        {
            "id": "default",
            "label": "MongoDB Content Server",
            "description": "The reference implementation sample Content Service, using MongoDB",
            "comment": "The default Content Server, REST interface to MongoDB",
            "enabled": true,
            "operations": {
                "create": {
                    "action": "post",
                    "uri": "https://uma.example.com:443/content-server/rest/content-server/content",
                    "headers": {
                        "Content-Type": "application/json"
                    }
                },
                "read": {
                    "action": "get",
                    "headers": {
                        "Accept": "application/json"
                    }
                },
                "replace": {
                    "action": "put",
                    "headers": {
                        "Content-Type": "application/json"
                    }
                },
                "delete": {
                    "action": "delete"
                }
            }
        },
        {
            "id": "fhir",
            "label": "FHIR",
            "description": "This is the sample FHIR service",
            "comment": "Example FHIR URL https://fhir.example.com:443/fhir-request/Claim?patient=1234",
            "enabled": false,
            "operations": {
                "create": {
                    "comment": "Test the provided URL, returns error if not 200:OK",
                    "action": "get",
                    "headers": {
                        "Accept": "application/json"
                    }
                },
                "read": {
                    "action": "get",
                    "headers": {
                        "Accept": "application/json"
                    }
                },
                "replace": {
                    "action": "reference"
                },
                "delete": {
                    "action": "reference"
                }
            }
        },
        {
            "id": "refonly",
            "comment": "The URL is only for reference, it is NOT use to manage/access external content",
            "enabled": false,
            "operations": {
                "create": {
                    "action": "reference"
                },
                "read": {
                    "action": "reference"
                },
                "replace": {
                    "action": "reference"
                },
                "delete": {
                    "action": "reference"
                }
            }
        }
    ]
}
```

