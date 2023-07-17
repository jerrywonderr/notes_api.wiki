
## Step One - Create an account
> This is only required for users without an account, If you have an account already, skip to step 2.

To use this API, you need to [create an account](https://notesapi.cyclic.app/). Alternatively, you can do this programmatically ([details on the endpoint](https://github.com/jerrywonderr/notes_api/wiki/Authentication#create-an-account)). Here is a sample implementation using JavaScript.
```javascript
const data = {
    email: "<your_email>",
    password: "<your_password>",
  };

  // Create an account
  const query = await fetch({
    url: `https://notesapi.cyclic.app/auth/login`,
    method: "POST",
    body: JSON.stringify(data),
    headers: {
      "Content-Type": "application/json",
    },
  });

  const response = await query.json()

  if (!query.ok) {
    // Handle error here
    console.log(response.message) // Log the error message
  }
```

## Step Two - Request an access token

Every endpoint exposed by this API requires an access token placed in the header of every request with the key of `X-Access-Token` (excluding the auth endpoints). Details on the endpoint for retrieving an access token can be found [here](https://github.com/jerrywonderr/notes_api/wiki/Authentication#get-an-access-token). Here is a sample implementation of how to get an access token using JavaScript.
```javascript
const data = {
    email: "<your_email>",
    password: "<your_password>",
  };

  // Login (asynchronous to requesting an access token)
  const query = await fetch({
    url: `https://notesapi.cyclic.app/auth/login`,
    method: "POST",
    body: JSON.stringify(data),
    headers: {
      "Content-Type": "application/json",
    },
  });

  const response = await query.json();

  if (!query.ok) {
    // Handle error here
    console.log(response.message); // Log the error message
    return ;
  }

  console.log(response.data[0].token)
```
