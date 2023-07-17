# Welcome to the notes_api wiki! 
## Introduction
This is a simple API built on Node.js to help users create and manage notes. Basically, it's synonymous with an API-based backend of a note-taking application where users can create notes and perform basic CRUD operations on them. This API can be used for exactly that (or bent to fit your need), excusing the need to build out a full-fledged backend application to handle the notes.

## Getting started
To use this API, you need to [create an account](https://notesapi.cyclic.app/). Alternatively, you can do this programmatically (more info). Here is a sample implementation using JavaScript.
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
Once you're good with this part, you're all set.

## Getting started
Every endpoint exposed by this API requires an access token placed in the header of every request with the key of `X-Access-Token` (excluding the auth endpoints). Details on the endpoint for retrieving an access token can be found here. Here is a sample implementation of how to get an access token using JavaScript.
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

## API Endpoints
> NOTE: From this point onward, "ReturnType" refers to the type of the data prop in the response object.
### Authentication
#### Get an access token - */auth/login*
> Authenticates a user. Returns an access token that must be placed in the header of every request to all other endpoints. The key to be used is `X-Access-Token`.
- method - POST
- body - `email: string`, `password: string`
- ReturnType - `TToken[]`. Only one token object is returned in this case

### Manage notes
#### Create a note - */notes/new*
> Creates a new note and returns the newly created note.
- method - POST 
- body - `title: string`, `content: string`
- ReturnType - `TNote[]`. Only the created note is returned in this case

#### Get all notes - */notes/all*
> Get all notes owned by the current auth user
- method - GET
- ReturnType - `TNote[]`

#### Find note by hash_code - */notes/<hash_code>*
> Gets the note with a hash code of `hash_code` from the auth user's note
- method - GET
- ReturnType - `TNote[] | []`. Only the found note is returned in this case else an empty array is returned

#### Update note - */notes/<hash_code>*
> Updates the note with a hash code of `hash_code` from the auth user's note
- method - PUT
- body: `title: string`, `content: string`
- ReturnType - `TNote[]`. Only the updated note is returned in this case

#### Delete a note - */notes/<hash_code>*
> Deletes the note with a hash code of `hash_code` from the auth user's note
- method - DELETE
- ReturnType - `[]`

## Types
### Response body type
Every request body should be in the form of a JSON string, with the content type set appropriately. All responses are also JSON strings, and they are of this form:
```javascript
type TResponse = {
    error: boolean, // Tells you if an error occurred
    message: string, // Contains details on the status of the request. Always 'success' on successful requests.
    data: any[] // Data returned from the requests (if any),
}
```
To check for an error, simply check the truthiness of the error property of the response. In the case of an error, the message property of the response contains details on the nature of the error.
> The data prop of the response object can be better typed depending on the endpoint being requested. For instance, in the case of the get an access token endpoint, it can be typed as `data: TToken[]`. Do check the description of each endpoint to know the type of data they return.
### Other types
####  Note type
The notes returned by this API are of this type
```javascript
type TNote = {
  title: string;
  content: string;
  hash_code: string; // Unique hash code for the note
};
```
#### Token response type
When you request an access token, the object returned in the data prop of the response is of this type
```javascript
type TToken = {
  token: string
};
```
