# Resource Aliases

## Why

There may be situations where it would be appropriate to have a "well known" URI to a resource.  The current Resource Server implementation exposes a resource with a generic/abstract URI ... 

- `http://FQDN/uma-rs/rest/manage/resources/17a899c4-46c9-4ca8-9184-46953d24f503`
- `http://FQDN/uma-rs/rest/share/resources/17a899c4-46c9-4ca8-9184-46953d24f503/?scopes=meta+print`

The Resource Owner and/or the Requesting Party might want to reference a resource with a friendly / predictable URI pattern ...

- `http://FQDN/uma-rs/rest/manage/path/alice/taxes/2021/q1-filling`
- `http://FQDN/uma-rs/rest/share/path/alice/taxes/2021/q1-filling/?scopes=meta+print`

## How

Implement a dynamic alternate "end point" that would be managed by the Resource Owner.  This would essentially be an "alias" for a resource.

Resource `alias` maps would be maintained in a persistent data store.

## What

**Requirements**

- Any valid relative URI could be used for the `alias`.  
- The `alias` must be unique within a given Resource Server.  
- The resource must exist before the `alias` can be created.
- If the resource is deleted, the `alias` will be deleted.

**Proposed Alias Configurations**

The table below describes possible combinations of mapping an "alias" to a "resource":

| **Type** | **Description** |
| -----|-------------|
| One-2-One | One relative URI path (alias) maps to a single UUID (resource) |
| One-2-Many | One relative URI path (alias) maps to multiple UUIDs (resources) |
| Many-2-One | Multiple relative URI paths (aliases) map to a single UUID (resource) |
| Many-2-Many | Multiple relative URI paths (aliases) map to multiple UUIDs (resources) |

### One-2-One

A single valid URI is associated to a single resource UUID.

Syntax:
```
{
   "alias": "RELATIVE_URI_PATH",
   "resource": "RESOURCE_UUID"
}
```
Example:
```
{
   "alias": "Alice/taxes/2021/q1-filling",
   "resource": "17a899c4-46c9-4ca8-9184-46953d24f503"
}
...
{
   "alias": "fhir/Patient/16687",
   "resource": "bbeb9b75-2f63-460e-b906-92d729a901f7"
}
```


