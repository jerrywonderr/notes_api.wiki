# Welcome to the notes_api wiki! 
## Introduction
This is a simple API built on Node.js to help users create and manage notes. Basically, it's synonymous with an API-based backend of a note-taking application where users can create notes and perform basic CRUD operations on them. This API can be used for exactly that (or bent to fit your need), excusing the need to build out a full-fledged backend application to handle the notes.
## How to consume this API
To get started, [create an account](https://notesapi.cyclic.app/), and then you can use those credentials to get an access token. This token should be placed in the header of every request with the key of `X-Access-Token`.

Here is a summary of actions that can be carried out on this API and their corresponding endpoint:
<table>
  <thead>
    <tr>
      <th>NO</th>
      <th>Action</th>
      <th>Endpoint</th>
      <th>Method</th>
      <th>Description</th>
  </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Create a user</td>
      <td>/auth/user/new</td>
      <td>POST</td>
      <td>This endpoint is responsible for creating a user account. This endpoint can be accessed without an access token, i.e., it doesn't require authentication. Alternatively, users can create accounts directly on the project's page.</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Get an access token</td>
      <td>/auth/login</td>
      <td>POST</td>
      <td>This endpoint returns the token that should be placed in the header of all requests sent to protected endpoints (this token must be sent with the key of X-Access-Token). It expects the user's email and password to verify the user's identity. It also doesn't require authentication.</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Create a note</td>
      <td>/notes/new</td>
      <td>POST</td>
      <td>This endpoint is responsible for creating a note.</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Get all notes</td>
      <td>/notes/all</td>
      <td>GET</td>
      <td>This endpoint fetches all notes owned by the auth user.</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Get a note</td>
      <td>/notes/"hash_code"</td>
      <td>GET</td>
      <td>This endpoint finds and returns the note with the <code>id</code> of <code>hash_code</code> from the auth user's notes.</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Update a note</td>
      <td>/notes/"hash_code"</td>
      <td>PUT</td>
      <td>
        This endpoint updates the note with the <code>id</code> of <code>hash_code</code> from the auth user's notes.
      </td>
    </tr>
    <tr>
      <td>7</td>
      <td>Delete a note</td>
      <td>/notes/"hash_code"</td>
      <td>DELETE</td>
      <td>This endpoint deletes the note with the <code>id</code> of <code>hash_code</code> from the auth user's notes.</td>
    </tr>
  </tbody>
</table>

## API Endpoints
> NOTE: From this point onward, "ReturnType" refers to the type of the data prop in the response object.
### Authentication
#### Get an access token - */auth/login*
> Authenticates a user. Returns an access token that must be placed in the header of every request to all other endpoints. The key to be used is `X-Access-Token`.
- method - POST
- body - `email: string`, `password: string`
- ReturnType - `TToken[]`. Only one token object is returned in this case

