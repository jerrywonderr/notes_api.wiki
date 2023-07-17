> NOTE: From this point onward, "ReturnType" refers to the type of the data prop in the response object.
## Create an account - */auth/user/new*
> Create an account.
- method - POST
- body - `email: string`, `password: string`

## Get an access token - */auth/login*
> Authenticates a user. Returns an access token that must be placed in the header of every request to all other endpoints. The key to be used is `X-Access-Token`.
- method - POST
- body - `email: string`, `password: string`
- ReturnType - `TToken[]`. Only one token object is returned in this case