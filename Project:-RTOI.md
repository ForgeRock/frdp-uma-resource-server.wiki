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