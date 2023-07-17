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
To check for an error, check the truthiness of the error property of the response. In the case of an error, the message property of the response contains details on the nature of the error.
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