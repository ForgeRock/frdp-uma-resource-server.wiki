# Why

* An organization may have resources that are not "owned" by a specific / unique (human) owner.  
* The resources are "owned" by the organization.  
* There may be a need to change the owner of a resource.  
* A resource needs to have more than one owner.
* Complexity of managing tokens (PAT).

# How

**The Resource Server (RS)**

* A Resource Owner Service Account (ROSA) would be exclusively used by the Resource Server (RS)
* Resource life-cycle operations (create, register, update, share, delete) would be performed by the ROSA
* The ROSA would authenticate to the Authorization Server (AS) and generate / manage a UMA PAT
* The ROSA would create and maintain Authorization Server (AS) policies ... ForgeRock Access Manager
* The meta data could maintain information about a "real" owner ("effective" owner) of a resource
* Configuration could be extended to support ROSA capabilities
* Each resource can use either a "human" owner or a service account owner
* Extend the `manage` API to support "effective" owners (changing, adding, removing)

**The Authorization Server (AS)**

* Resources would be registered / owned by the Resource Owner Service Account (ROSA)
* Policies are managed by the Resource Owner Service Account (ROSA)

**Configuration options**

Implementing a solution could be done by setting a system wide option that would effect all resources, providing a means (API) where the owner type could be set on a per resource basis, a policy driven system to determine if the owner should be a human or service account.

* System wide setting that either enables one of the following:
  * Resources will use the authenticated user as the "owner" with `type` set to `person` (current implementation)
  * Resources will use a defined service account with `type` set to `service`
* Provide an API option to set the owner as a `person` or `service` type on a per resource basis
* Implement a policy system that sets owner type to `service` based on meta data of the resource

# What

Two ways that this project could be implemented:

1. Support existing model where the authenticated end-user, to the RS, registers the resource to the Authorization Server ... and, enable the use of a Resource Owner Service Account (ROSA) to register resources to the Authorization Server.
1. Only use a Resource Owner Service Account (ROSA) to register all resource with the Authorization Server, of behave of the "effective" owner(s).

This project would have the following changes / features:

* A Resource Owner Service Account (ROSA) would be used by the Resource Server to manage resources.  
  * Credentials for the Resource Owner Service Account (ROSA) are accessible by the Resource Server.
  * Different Resource Owner Service Accounts could be used.  
* Authorization Server (AS) resources would be registered by the Resource Owner Service Account (ROSA).
* The Resource Server's metadata, for resources, would be enhanced:
  * Redefine the meaning of "owner" as the "UMA" Resource Owner (used for UMA and Policy operations), could be a "real" user or ROSA
  * If ROSA is used for the "owner", all operations are performed by the Resource Server (without need for real human interaction)
  * Define an "effective" Resource Owner.  This value can be changed and can be multi-valued

The use of a Resource Owner Service Account (ROSA) to manage the life-cycle of resources has the following "pros" and "cons":

* **Pros:**
  * Management of the PAT can be completely controlled by the Resource Server
  * The "effective" owner can be easily changed
  * There can be more than one "effective" owner
  * The "effective" owner could use other means to authenticate to the Resource Server
  * Ability to create policy "on behalf" of another user.
* **Cons:**
  * Authorization Server does not know who the "effective" owner is
  * Owner(s) would not be able to manage resources through Authorization Server (AS) User Interfaces or APIs, ForgeRock Access Manager
  * From the Authorization Server (AS), a (human) resource owner would not have visibility about resources across different Resource 
  * Access Requests (from failed Requesting Party flow) are generated for the "registered" owner, in this case the Resource Owner Service Account (ROSA).  Would need a way for the "effective" owner to manage requests for access.


----

The project involves the following enhancements / features

## Resource Server 

### Resource document `owner` change:

The resource's `owner` would be changed from a String attribute to an object.  The `owner` object would contain the following attributes:

| Name | Type | Description | Example 
|-------|-------|--------------|---------
| `type` | String | The type indicates if the UMA / policy "owner" is a human person or a service account | `person` or `service`
| `id` | String | The UMA / policy resource owner value, either human or service | `bjensen` or `ro_sa`
| `effective` | Array | A collection of Strings that represent the "current" owner(s) of the resource | `[ "bjensen", "dcrane" ]`

Owner `type` values have the following meaning:

| Type | Description | Meaning
| ---- | ----------- | ----------
| `person` | Human User | A person that can authenticate with the Authorization Server
| `service` | Org / System User | An account that can represent an organization / department

The documents stored in the `resources` collection will need to be updated to support these features.

_Current_ Resource Server document for a `resource`:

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

_Proposed_ Resource Server document for a `resource`:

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

"effective": [
{
   "id":"bsmith",
   "primary": true,
   "actions": [ "create_policy", .... ]
},
{
   "id":"msmith",
   "action": [ "read_policy" ]
}
]
```

The above _proposed_ example resource record uses a `type` attribute in the `owner` record.  This would not be needed if an implementation exclusively uses a Resource Owner Service Account (ROSA) for all operations and resources.


### Configuration of service accounts:

The Resource Server would use a JSON file to configure Resource Owner Service Accounts (ROSA).  Each account would define allowed Service Accounts that could be used to manage the life-cycle of resources.

A new `service-accounts.json` file would be created:

```
{
  "rosa1": {
    "comment": "Resource Owner Service Account One"
    "id": "umarosa1"
  },
  "orgsa1": {
    "comment": "Service Account for an organization"
    "id": "orgserviceaccount"
  }
}
```
Service Accounts are authenticated by using matching `id` data from the `credential` collection.
