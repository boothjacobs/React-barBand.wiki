## Frontend Routes

**/signup**
GET: display signup page

**/login**
GET: display login page

**/user/:id**
GET: display collection

**/album/:id**
GET: display album page

**/**
GET: display home page

## Backend Routes

**/signup** POST: create user

**/login** POST: authenticate user

**/user/:id/album/:id**
* PUT: add an album to a collection
* DELETE: remove an album from a collection

**/albums**
GET: search route 

**/album/:id/comments**
* POST: create a comment
* PUT: edit comment
* DELETE: delete comment