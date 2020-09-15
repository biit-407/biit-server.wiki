Find here the current progress of endpoints:

## /authorization

# /account
#### In-Progress
## POST

### Summary of Function
Handles the creation of the user in the database
<br />

## Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
fname | User's First Name | string | yes | NULL
lname | User's Last Name | string | yes | NULL
email | User's Email | string | yes | NULL
token | User oauth token | string | yes | NULL
<br />

## Response
#### HTTP Response codes
200,400
<br />

---
* GET (FETCH)
* PUT (CHANGE)
* DELETE (DELETE)

## /ban (REQUIRES AUTH)
* POST (HAN BAMMER)
* PUT (REMOVE BAN)

## /community
* POST (CREATION)
* GET (FETCH)
 * RETURNS: users in community, description, code of conduct
* PUT (CHANGE) (REQUIRES AUTH)
* DELETE (DELETE)

## /community/<community_id>/join
* POST (JOIN)

## /community/<community_id>/leave
* POST (LEAVE)

## /profile
* GET (FETCH)
* PUT (EDIT)