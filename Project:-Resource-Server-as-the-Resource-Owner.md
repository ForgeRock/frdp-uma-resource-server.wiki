# Why

An organization may have resources that are not "owned" by a specific / unique (human) owner.  The resources are "owned" by the organization.

# How

The Resource Server (RS) would be the "owner" of the resources.

* A Resource Owner Service Account (ROSA) would be exclusively used by the Resource Server (RS)
* Resource life-cycle operations (create, register, update, share, delete) would be performed by the ROSA
* The ROSA would authenticate to the Authorization Server (AS) and generate / manage a UMA PAT
* The ROSA would create and maintain Authorization Server (AS) policies 

# What