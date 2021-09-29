# Why

The Protection API Token (PAT) may have an expired `refresh token` which would disable operations for the given Resource Owner

# How

Have a mechanism that would check the collection of Protection API Tokens (PATs) for a "expiring soon" `refresh token`.  
For those expiring PATs, perform an operation that would generate a new token.

## PAT credential

The Resource Server stores the PAT in a `credential` database and it has the following format:

```
{
    "access_token" : "goHn5EWMDtq3-0btOC_3SgLTehc",
    "refresh_token" : "z8T-Nsd-aleh94-5n82vhxdmxyw",
    "scope" : "uma_protection",
    "token_type" : "Bearer",
    "expires_in" : 3599
}
```

The `expires_in` attribute is for the `access_token`, there is no information on when the `refresh_token` will expire.  It is assumed that the `refresh_token` is longer-lived then the `access_token`.  The expiration of the `refresh_token` is determined by the Authorization Server and could be any value from minutes to "never expire".

# What

