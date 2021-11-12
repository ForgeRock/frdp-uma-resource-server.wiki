# Why

An organization may have resources that are not "owned" by a specific / unique (human) owner.  The resources are "owned" by the organization.

# How

The Resource Server (RS)

* A Resource Owner Service Account (ROSA) would be exclusively used by the Resource Server (RS)
* Resource life-cycle operations (create, register, update, share, delete) would be performed by the ROSA
* The ROSA would authenticate to the Authorization Server (AS) and generate / manage a UMA PAT
* The ROSA would create and maintain Authorization Server (AS) policies ... ForgeRock Access Manager
* The meta data could maintain information about a "real" owner of a resource
* Configuration could be extended to support ROSA capabilities

The Authorization Server (AS)

* Resources would be registered / owned by the Resource Owner Service Account (ROSA)
* Policies are managed by the Resource Owner Service Account (ROSA)

# What

This project would have the following changes / features:

* A Resource Owner Service Account (ROSA) would be used by the Resource Server to manage resources.  
  * Credentials for the Resource Owner Service Account (ROSA) are accessible by the Resource Server.
  * Multiple Resource Owner Service Accounts could be used.  
* Authorization Server (AS) resources are registered by the Resource Owner Service Account (ROSA).
* The Resource Server's metadata, for resources, would be enhanced:
  * Redefine the "owner" as the "UMA" Resource Owner (used for UMA and Policy operations), could be a "real" user or ROSA
  * If ROSA is used for the "owner", all operations are performed by the Resource Server (without need for real human interaction)
  * Define an "effective" Resource Owner.  This value can be changed and can be multi-valued

----

The project involves the following enhancements / features

## Resource Server 

### Resource `owner` option 1:

The resources `owner` would be changed from a String attribute to an object.  The `owner` object would contain the following attributes:

| Name | Type | Description | Example 
|-------|-------|--------------|---------
| `type` | String | The type indicates if the UMA / policy "owner" is a human person or a service account | `person` or `service`
| `id` | String | The UMA / policy resource owner value, either human or service | `bjensen` or `ro_sa`
| `effective` | Array | A collection of Strings that represent the "current" owner(s) of the resource | `[ "bjensen", "dcrane" ]`

Current Resource Server document for a `resource`:

```
{
    "uid": "...",
    "data": {
      "owner": "...",
      "access": "...",
      "meta": { ... },
      "content": { ... },
      "register": "..."
    },
    "timestamps": {
    }
}
```

Proposed Resource Server document for a `resource`:

```
{
    "uid": "...",
    "data": {
      "owner": {
        "type": "person | service",
        "id": "...",
        "effective": [ "..." ]
      },
      "access": "...",
      "meta": { ... },
      "content": { ... },
      "register": "..."
    },
    "timestamps": {
    }
}
```

### Resource `owner` option 2:

