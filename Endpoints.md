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
200,400
<br />
200
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
fname| Last name of user | string | yes 
lname| First name of user | string | yes 
email| Email of user | string | yes 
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
<br />
200
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
fname| Last name of user | string | yes |
lname| First name of user | string | yes |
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

Possible Fields in updateFields
*         "age": Users Age
*         "agePref": Age Preference
*         "covid": None, mask, gloves, social distancing, other
*         "fname": Users first name
*         "lname": Users last name
*         "meetType": The type of meetup, Virtual or in-person
*         "opt-in": To be opt-in or out of meetups
*         "schedule": Avalibility schedule
<br />

### Response
#### HTTP Response codes
200,400
<br />
200
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
fname| Last name of user | string | yes 
lname| First name of user | string | yes 
email| Email of user | string | yes 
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
## PUT

### Summary of Function
Unbans a user from a given community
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

## /community
## POST

### Summary of Function
Creates a new community
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
name | community name | string | yes | NULL
codeofconduct | Communities code of conduct  | string | yes | NULL
Admins| Admins of community | dict| yes | NULL
Members| Members in community | dict| yes | NULL
mpm| Members per Meetup | int| yes | NULL
meettype| Meeting Type | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />
200
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
name | community name | string | yes | NULL
codeofconduct | Communities code of conduct  | string | yes | NULL
Admins| Admins of community | dict| yes | NULL
Members| Members in community | dict| yes | NULL
mpm| Members per Meetup | int| yes | NULL
meettype| Meeting Type | string | yes | NULL
token| User token | string | yes | NULL
<br />

## GET

### Summary of Function
Gets community information
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
name | community name | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
200
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
name | community name | string | yes | NULL
codeofconduct | Communities code of conduct  | string | yes | NULL
Admins| Admins of community | dict| yes | NULL
Members| Members in community | dict| yes | NULL
mpm| Members per Meetup | int| yes | NULL
meettype| Meeting Type | string | yes | NULL
token| User token | string | yes | NULL
<br />

## PUT

### Summary of Function
Updates Community Information
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
name | community name | string | yes | NULL
email | user email | string | yes | NULL
updateFields| fields to update | dict| yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
200
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
name | community name | string | yes | NULL
codeofconduct | Communities code of conduct  | string | yes | NULL
Admins| Admins of community | dict| yes | NULL
Members| Members in community | dict| yes | NULL
mpm| Members per Meetup | int| yes | NULL
meettype| Meeting Type | string | yes | NULL
token| User token | string | yes | NULL
<br />

## DELETE

### Summary of Function
Deletes given community
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
name | community name | string | yes | NULL
email | user email | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />

## /community/<community>/join
## POST

### Summary of Function
Adds a user to a community
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />
## /community/<community>/leave
## POST

### Summary of Function
Removes a user to a community
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />

## /profile
## POST

### Summary of Function
Adds a profile picture
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL
file| Base64 encoded file | string | yes | NULL
filename| Name of file to save | string | yes | NULL


<br />

### Response
#### HTTP Response codes
200,400
<br />
## GET

### Summary of Function
Adds a profile picture
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL
filename| Name of file to save | string | yes | NULL


<br />

### Response
#### HTTP Response codes
200,400
200
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
data| File in base64 | string | yes | NULL
<br />

### /meeting/<id>/accept
## PUT

### Summary of Function
Marks the user as accepted in the DB
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeitng and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL

<br />

### /meeting/<id>/decline
## PUT

### Summary of Function
Marks the user as declined in the DB
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeitng and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL

<br />

## /meeting/<id>/venue
## PUT

### Summary of Function
Updates the venue of a given meeting
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL
venues| Contains up to 3 venues a user has chosen| list| yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeitng and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL

<br />
## /meeting/<id>/decline
## PUT

### Summary of Function
Marks the user as declined in the DB
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeitng and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| JS object| yes | NULL

<br />

## /meeting
## POST

### Summary of Function
Creates a meeting
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp | When the meeting will take place | string | yes | NULL
token | User token | string | yes | NULL
location | Where the meeting will take place| string| yes | NULL
meettype | How the meeting will take place| string| yes | NULL
duration | How long the meeting will go for | int| yes | NULL
user_list | Who is in the meeting {email(str) : bool}| JS object| yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeitng and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| JS object| yes | NULL

<br />

## /meeting
## GET

### Summary of Function
Retrieves a meeting
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
id| random 64bit string that describes the meeting| JS object| yes | NULL
token | User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeitng and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| JS object| yes | NULL

<br />

## /meeting/[user_id]
## GET

### Summary of Function
Gets all meetings associated with the user_id
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email| the user's email | string | yes | NULL
token | User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data is a **LIST** of the following contained in JS objects: 
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeitng and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| JS object| yes | NULL

<br />

## /meeting/pending
## GET

### Summary of Function
Gets all meetings associated with the user_id that are pending an invite status
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email| the user's email | string | yes | NULL
token | User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data is a **LIST** of the following contained in JS objects: 
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| JS object| yes | NULL

<br />

## /meeting/upcoming
## GET

### Summary of Function
Gets all meetings associated with the user_id that have yet to take place and have been accepted
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email| the user's email | string | yes | NULL
token | User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data is a **LIST** of the following contained in JS objects: 
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeitng and if they accepted | string | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| JS object| yes | NULL

<br />

## /rating
## GET

### Summary of Function
Gets a rating associated with the meeting id.
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
meeting_id| the 64-bit string associated with the meeting to be rated | string | yes | NULL
token | User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data is a js object containing the following
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
meeting_id| the 64-bit string associated with the meeting to be rated | string | yes | NULL
rating_id| a dictionary of users and their rating | JSON object | yes | NULL

<br />

## /rating
## POST

### Summary of Function
Gets a rating associated with the meeting id.
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
meeting_id| the 64-bit string associated with the meeting to be rated | string | yes | NULL
user| the user's email | string | yes | NULL
rating| the **_integer_** rating of the meeting| int | yes | NULL
token | User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data is a JS object containing the following
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
meeting_id| the 64-bit string associated with the meeting to be rated | string | yes | NULL
rating_id| a dictionary of users and their rating | JSON object | yes | NULL

<br />

## /rating/pending
## GET

### Summary of Function
Gets the rating objects that need rating.
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email| the user's email | string | yes | NULL
token | User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
Within data is a **list** of JSON objects containing the follow attributes
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
meeting_id| the 64-bit string associated with the meeting to be rated | string | yes | NULL
rating_dict| a dictionary of users and their rating | JSON object | yes | NULL

<br />


## /feedback
## POST
### Summary of function 
Creates a new feedback record in the database

### Request 
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
email | The email of the user submitting feedback | string | True | NULL | "myemail@email.com"
title | A title describing your feedback | string | True | NULL | "I LOVE this APP"
text | The full description of your feedback | string | True | NULL | "this is the best app ever. it should come preloaded on new devices"
feedback_type | The type of feedback you are sending. potential values are `BUG=0`, `SUGESTION=1`, `USER=2` | int | True | NULL | 1
feedback_status | The current status of the feedback you sent. `NOT_RESOLVED = 1`, `WILL_BE_RESOLVED = 2`, `WILL_NOT_BE_RESOLVED = 3` `RESOLVED = 4` | int | True | NULL | 1
token | The authentication token used with this request | string | True | NULL | "thisisanexampletokenthatisinvalidandwillnotwork"

```HTTP 
POST /feedback HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json

{
    "email":"email@mail.com",
    "token":"ah yes a token",
    "title": "this is my title",
    "text": "this is my text",
    "feedback_type": 1,
    "feedback_status": 1
}

```


### Response 
#### HTTP Response codes
200,400
Within data is a JSON objects containing the follow attributes
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
feedback | the feedback object with the values saved by the server | JSON Object | True | NULL

```json
"data":{
    "title": "this is my title",
    "text": "this is my text",
    "timestamp": "08:00UTC",
    "feedback_type": 1,
    "feedback_status": 1
}
```


## GET 
## DELETE