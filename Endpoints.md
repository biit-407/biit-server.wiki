Find here the current progress of endpoints:

# /account
#### Done
## POST

### Summary of Function
Handles the creation of the user in the database
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
fname | User's First Name | string | yes | NULL
lname | User's Last Name | string | yes | NULL
email | User's Email | string | yes | NULL
token | User oauth token | string | yes | NULL
<br />

### Response
#### HTTP Response codes
200
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
fname| Last name of user | string | yes 
lname| First name of user | string | yes 
email| Email of user | string | yes 
400
<br />

## GET

### Summary of Function
Handles the Retrieval of User information
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | User's Email | string | yes | NULL
token | User oauth token | string | yes | NULL
<br />

### Response
#### HTTP Response codes
200,400
200 
Name | Desc | Type | Required 
--- | --- | --- | --- | --- |
fname| Last name of user | string | yes 
lname| First name of user | string | yes 
email| Email of user | string | yes |



<br />
---

## PUT

### Summary of Function
Handles the update of the user in the database
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | User's Email | string | yes | NULL
token | User oauth token | string | yes | NULL
updateFields| fields to be changed | dict| yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />

## DELETE

### Summary of Function
Handles the delete of the user in the database
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | User's Email | string | yes | NULL
token | User oauth token | string | yes | NULL
<br />

### Response
#### HTTP Response codes
200,400
<br />

## /ban (REQUIRES AUTH)
## POST

### Summary of Function
Bans a user from a given community
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
banner | Banning User | string | yes | NULL
bannee| User to be banned | string | yes | NULL
community| Name of Community | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />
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