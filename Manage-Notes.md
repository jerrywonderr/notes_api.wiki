> NOTE: From this point onward, "ReturnType" refers to the type of the data prop in the response object.
## Create a note - */notes/new*
> Creates a new note and returns the newly created note.
- method - POST 
- body - `title: string`, `content: string`
- ReturnType - `TNote[]`. Only the created note is returned in this case

## Get all notes - */notes/all*
> Get all notes owned by the current auth user
- method - GET
- ReturnType - `TNote[]`

## Find note by hash_code - */notes/<hash_code>*
> Gets the note with a hash code of `hash_code` from the auth user's note
- method - GET
- ReturnType - `TNote[] | []`. Only the found note is returned in this case else an empty array is returned

## Update note - */notes/<hash_code>*
> Updates the note with a hash code of `hash_code` from the auth user's note
- method - PUT
- body: `title: string`, `content: string`
- ReturnType - `TNote[]`. Only the updated note is returned in this case

## Delete a note - */notes/<hash_code>*
> Deletes the note with a hash code of `hash_code` from the auth user's note
- method - DELETE
- ReturnType - `[]`

