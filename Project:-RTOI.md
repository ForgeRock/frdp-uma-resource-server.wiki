# Resource Transfer Of Information (RTOI)


## Why

The various use cases and specifications of UMA use "scopes" to define functionality and/or capabilities that can associated to a Resource and therefore assigned to a Requesting Party (Subject).  The collection of "scopes" can change over time and may be contextual specific.  There needs to be a clear definition of what "scopes" are applicable to a particular use case and context.

## How

Define a scope `category` system that defines the various scope sets.  A scope `category` shall explain how is shall be used ... the context and audience.

The following scope `categories` apply to all use case:


| Category | Description |
|----------| ------------|
| `registered` | Scopes Currently associated with a Registered Resource.  A Resource will have an initial set of scopes when it is registered.  The set of registered scopes can change over time.
| `template` | Scopes associated to a Resource Type. These scopes could be considered "public" and known by anyone, Theses scopes may be used as a set of "default" scopes by either the Resource Owner or the Requesting Party
| `private` | Scopes that are assigned to a Resource either initially (in addition to the "template" scopes) or are added after the Resource is registered.  These scopes should not be publicly known. They can be "adhoc" added to a Resource
| `request` | Scopes the Requesting Party specifies when trying to access a Resource
| `token` | Scopes related to the current Requesting Party Token (RPT)
| `policy` | Scopes currently allowed for the Requesting Party based on a Policy

