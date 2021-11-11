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

The project involves the following enhancements / features

