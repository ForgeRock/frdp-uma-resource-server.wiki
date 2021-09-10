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

A single valid URI (alias) is associated to a single UUID (resource).

- Syntax:
```
{
   "alias": "RELATIVE_URI_PATH",
   "resource": "RESOURCE_UUID"
}
```
- Example:
  - 2021 Quarter 1 filling tax document for Alice

```
{
   "alias": "Alice/taxes/2021/q1-filling",
   "resource": "17a899c4-46c9-4ca8-9184-46953d24f503"
}
```

### One-2-Many

A single valid URI (alias) is associated to multiple UUIDs (resources).  Operations against a give `alias` will apply to all associated UUIDs.

- Syntax:
```
{
   "alias": "RELATIVE_URI_PATH",
   "resources": [ 
      "RESOURCE_UUID_1", 
      "RESOURCE_UUID_x"
   ]
}
```
- Example:
  - All tax documents for Alice's tax year 2021
```
{
   "alias": "Alice/taxes/2021",
   "resources": [
      "17a899c4-46c9-4ca8-9184-46953d24f503",
      "239bb78a-3490-aa4b-725c-72601ef210ae"
   ]
}
```

### Many-2-One

Multiple URIs (aliases) can be associated to a single UUID (resource).

- Syntax:
```
{
   "aliases": [
      "RELATIVE_URI_PATH_1",
      "RELATIVE_URI_PATH_x"
   ],
   "resource": "RESOURCE_UUID"
}
```
- Example:
  - Be able to reference a specific UUID (resource) with a URI (alias) that uses an absolute version or a URI (alias) that specifies the "latest" version.
```
{
   "aliases": [
      "products/widget/documentation/userguide/1.2.3",
      "products/widget/documentation/userguide/latest"
   ],
   "resource": "239bb78a-3490-aa4b-725c-72601ef210ae"
}
```

### Many-2-Many

Multiple URIs (aliases) can be associated to a multiple UUIDs (resources).

- Syntax:
```
{
   "aliases": [
      "RELATIVE_URI_PATH_1",
      "RELATIVE_URI_PATH_x"
   ],
   "resources": [
      "RESOURCE_UUID_1",
      "RESOURCE_UUID_x"
   ]
}
```
- Example:
  - Be able to reference a collection of UUIDs (resources) with a URI (alias) that reference a specific year or a URI (alias) that references the "current" year.
```
{
   "aliases": [
      "Alice/medical/records/current_year",
      "Alice/medical/records/2021"
   ],
   "resources": [
      "239bb78a-3490-aa4b-725c-72601ef210ae",
      "17a899c4-46c9-4ca8-9184-46953d24f503"
   ]
}
```