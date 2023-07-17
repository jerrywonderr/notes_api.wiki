> NOTE: From this point onward, "ReturnType" refers to the type of the data prop in the response object.
## Create a note
> Creates a new note and returns the newly created note.
- endpoint - */notes/new*
- method - POST 
- body - `title: string`, `content: string`
- ReturnType - `TNote[]`. Only the created note is returned in this case

## Get all notes
> Get all notes owned by the current auth user
- endpoint - */notes/all*
- method - GET
- ReturnType - `TNote[]`

## Find note by hash_code
> Gets the note with a hash code of `hash_code` from the auth user's note
- endpoint - */notes/<hash_code>*
- method - GET
- ReturnType - `TNote[] | []`. Only the found note is returned in this case else an empty array is returned

## Update note
> Updates the note with a hash code of `hash_code` from the auth user's note
- endpoint - */notes/<hash_code>*
- method - PUT
- body: `title: string`, `content: string`
- ReturnType - `TNote[]`. Only the updated note is returned in this case

## Delete a note
> Deletes the note with a hash code of `hash_code` from the auth user's note
- endpoint - */notes/<hash_code>*
- method - DELETE
- ReturnType - `[]`

