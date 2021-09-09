# Resource Aliases

## Why

There may be situations where it would be appropriate to have a "well known" URI to a resource.  The current Resource Server implementation exposes a resource with a generic/abstract URI ... 

- `http://FQDN/uma-rs/rest/manage/resources/17a899c4-46c9-4ca8-9184-46953d24f503`
- `http://FQDN/uma-rs/rest/share/resources/17a899c4-46c9-4ca8-9184-46953d24f503/?scopes=meta+print`

The Resource Owner and/or the Requesting Party might want to reference a resource with a friendly / predictable URI pattern ...

- `http://FQDN/uma-rs/rest/manage/resources/taxes/2021/q1-filling`
- `http://FQDN/uma-rs/rest/share/resources/taxes/2021/q1-filling/?scopes=meta+print`

## How

Implement a dynamic alternate "end point" that would be managed by the Resource Owner.  This would essentially be an "alias" for a resource.

Resource `alias` maps would be maintained in a persistent data store.

## What


**Proposed Alias Map**

```
{
   "alias": "taxes/2021/q1-filling",
   "resource": "17a899c4-46c9-4ca8-9184-46953d24f503"
}
```


