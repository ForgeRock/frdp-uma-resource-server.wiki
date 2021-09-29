# Why

The Protection API Token (PAT) may have an expired `refresh token` which would disable operations for the given Resource Owner

# How

Have a mechanism that would check the collection of Protection API Tokens (PATs) for a "expiring soon" `refresh token`.  
For those expiring PATs, perform an operation that would generate a new token.

# What

