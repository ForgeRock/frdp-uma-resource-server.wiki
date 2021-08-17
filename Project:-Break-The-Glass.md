# Overview

There are situations where the Requesting Party (RqP) needs access to a resource when the Resource Owner (RO) is not able to grant access.  A typical scenario would be an ER Doctor, a RqP, that needs emergency access to a patients medical records.  The patient, the RO, has not previously granted the ER Doctor access.  The ER Doctor needs to "Break The Glass" to obtain access.

A solution could involve a "privileged" Requesting Party, ER Doc, initiating a Request for access.  The system could verify the "privileged" user and automatically grant / allow access to the resource.  Transactions will be audited.

The existing applications and services shall be used, with minimal changes. There are no plans to implement a separate Client Application (RqP) to support this use case.

# Designs

## Assumptions

The "privileged" RqP (ER Doctor) would have a special Role / Group that would indicate they can "break the glass".  
The RqP would be a member of an LDAP Group for users that can "break the glass".