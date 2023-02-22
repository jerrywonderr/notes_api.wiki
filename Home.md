Welcome to the notes_api wiki! 

This API simply helps users create notes and manage them. To get started, [create an account](https://notesapi.cyclic.app) then use those credentials to access the endpoints.

Generally, the API expects the data in the body of every requests to be JSON and it returns a JSON response of this form 
```javascript
{
    error: boolean, // Tells you if an error occured
    message: string, // Contains details on the status of the request. Always 'success' on successful requests.
    data: [] // Data returned from the requests (if any)
}
```
So, to check for error, you can simply check if the error attribute of the response object is true or false. Whenever there's an error, the message attribute of the response object contains details on the nature of the error.

## Authentication
* /auth/login

   - POST - Authenticates a user. Returns an access token that must be placed in the header of every requests to all other endpoints. The key to be used is `X-Access-Token`.
body: `{email: string, password: string}`

Response status code 200 OK
```javascript
{
    error: false,
    message: 'success',
    data: [
        {
            token: <token_string>
        }
    ]
}
```

Response status code 401 BAD
```javascript
{
     error: true,
     message: <error_message>,
     data: []
}
```

## Other endpoints
* /notes/new

POST - Creates a new note

body: `{title: string, content: string}`

Response status code 200 OK
```javascript
{
    error: false,
    message: 'success',
    data: [
        {
            title: string, 
            content: string,
            hash_code: string // Unique hash code for the note
        }
    ]
}
```

Response status code 401 BAD
```javascript
{
    error: true,
    message: <error_message>,
    data: []
}
```
* /notes/all

GET - Gets all notes

Response status code 200 OK
```javascript
{
    error: false,
    message: 'success',
    data: [
        {
            title: string, 
            content: string,
            hash_code: string // Unique hash code for the note
        },
        // More note objects (if any)
    ]
}
```

Response status code 401 BAD
```javascript
{
    error: true,
    message: <error_message>,
    data: []
}
```
* /notes/<hash_code>

GET - Gets the note with a hash code of `hash_code`

Response status code 200 OK
```javascript
{
    error: false,
    message: 'success',
    data: [
        {
            title: string, 
            content: string,
            hash_code: string // Unique hash code for the note
        },
        
    ]
}
```

Response status code 401 BAD
```javascript
{
    error: true,
    message: <error_message>,
    data: []
}
```

PUT - Updates the note with a hash code of `hash_code`

body: `{title: string, content: string}`

Response status code 200 OK
```javascript
{
    error: false,
    message: 'success',
    data: [
        {
            title: string, 
            content: string,
            hash_code: string // Unique hash code for the note
        },
        
    ]
}
```

Response status code 401 BAD
```javascript
{
    error: true,
    message: <error_message>,
    data: []
}
```


DELETE - Delete the note with a hash code of `hash_code`

Response status code 200 OK
```javascript
{
    error: false,
    message: 'success',
    data: []
}
```

Response status code 401 BAD
```javascript
{
    error: true,
    message: <error_message>,
    data: []
}
```