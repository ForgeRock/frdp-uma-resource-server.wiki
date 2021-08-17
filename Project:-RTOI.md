# Why

A typical User Managed Access (UMA 2.0) scenario involves the sharing of a resource.  The Resource Owner (RO) decides who can access the resource and what operations are allowed.  The Resource Owner (RO) will typically use an application to manage their resources.  After the Resource Owner (RO) creates, registers and shares a resource ... "information" about the resource needs to be transferred to the Requesting Party (RqP).  The Requesting Party (RqP) uses the "information" to access the resource via a different  Client Application (CA).  The transfer of "information" needs to be secure and support data privacy for both the Resource Owner (RO) and Requesting Party (RqP).

The UMA 2.0 specification does not cover how resource "information" is communicated between the Resource Owner (RO) and the Requesting Party (RqP).

# How

This design will define what mechanisms, protocols and formats shall be used within the UMA Reference Implementation (UMA-RI) project to transfer resource "information".

When the Resource Owner (RO) has decided to share a resource, the following will be known:

* What resource is being shared
* Who is allowed to access the resource
* What operations are allowed

The Resource Owner (RO) may not know:

* The external / public identifier for the resource
* What application(s) the Requesting Party (RqP) will use (to access the resource)

## Scenarios:

The following scenarios describe how the resource information can be communicated from the Resource Owner (RO) to the Requesting Party (RqP).

### Raw data

The Resource Owner Application (ROA) provides "raw data" in JSON format to the Resource Owner (RO).  The Resource Owner (RO) extracts the "raw data" and delivers it to the Requesting Party (RqP) ... email, text message, chat, etc.  The Requesting Party (RqP) provides the "raw data" to the Client Application (CA) to access the resource.

### Client Application URL

The Resource Owner Application (ROA) generates a "sharable link" URL.  The URL references the Client Application (CA) that the Requesting Party (RqP) would use.  The URL contains the resource information as a query parameter.  The Requesting Party (RqP) would open the URL in a browser to access the Client Application (CA) and access the shared resource.

### Resolver Service 

Ideally, the Resource Owner Application (ROA) should know which application a Requesting Party (RqP) will / can use to access a resource.  The Resource Owner (RO) should be able to communicate the resource "information" to the Requesting Party (RqP) and  allow them to choose the appropriate Client Application (CA).

A "well know" resolver service (simple web site) could be used.  The Resource Owner (RO) could share a link, containing resource information, to the resolver service.  The Requesting Party (RqP) would open the link in a browser.  The resolver service would have knowledge about all of the Client Applications (CA) and present a chooser type interface.  When the user selects a Client Application (CA), the user is forwarded to that Client Application (CA), along with the resource information.  The resolver service could automatically route the user when there is only one Client Application (CA).

### Relationship Model

The Resource Owner Application (ROA), or a service it uses, could derive the proper URI to the intended Requesting Party (RqP).  The proper URI is a sharable link to an application that the Requesting Party (RqP) should already have access to and the application is configured with the Authorization Server (AS) as a valid OAuth client.

When the Client Application (CA) is "on-boarded", it would be registered as a OAuth client with the Authorization Server (AS).  The Client Application (CA) would be associated with an Organization and could be stored as a managed object in the Identity Manager (IdM).  The Client Application (CA) would have a URI attribute which indicates how to access the application.

The Requesting Party (RqP) will ultimately need to be provisioned to the Authorization Server (AS) to access the resource.  The Requesting Party (RqP) is "on-boarded" through the Identity Manager (IdM) and a relationship would be established with one or more Organizations via the email attribute.

At run-time, the Resource Owner (RO) chooses to share a resource and searches / selects a Requesting Party (RqP).  If the Requesting Party (RqP) is affiliated with multiple Organizations (via multiple emails) the Resource Owner (RO) would need to select an Organization.  The Resource Owner Application (ROA) would now be able to dynamically obtain the Requesting Party's (RqP) affiliate email address and associated application URI.

` RO -> ROA -> RqP -> email -> Org -> CA URI`

