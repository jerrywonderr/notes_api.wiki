> NOTE: From this point onward, "ReturnType" refers to the type of the data prop in the response object.
## Create an account
> Create an account.
- endpoint - */auth/user/new*
- method - POST
- body - `email: string`, `password: string`

## Get an access token
> Authenticates a user. Returns an access token that must be placed in the header of every request to all other endpoints. The key to be used is `X-Access-Token`.
- endpoint - */auth/login*
- method - POST
- body - `email: string`, `password: string`
- ReturnType - `TToken[]`. Only one token object is returned in this case