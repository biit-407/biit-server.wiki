# `/feedback`
## POST
Creates a new feedback record in the database

### Request 
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
email | The email of the user submitting feedback | string | True | NULL | "myemail@email.com"
title | A title describing your feedback | string | True | NULL | "I LOVE this APP"
text | The full description of your feedback | string | True | NULL | "this is the best app ever. it should come preloaded on new devices"
feedback_type | The type of feedback you are sending. potential values are `BUG=0`, `SUGESTION=1`, `USER=2` | int | True | NULL | 1
feedback_status | The current status of the feedback you sent. `NOT_RESOLVED = 1`, `WILL_BE_RESOLVED = 2`, `WILL_NOT_BE_RESOLVED = 3` `RESOLVED = 4` | int | True | NULL | 1
token | The authentication token used with this request | string | True | NULL | "thisisanexampletoken"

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
Code | Desc
--- | --- |
`200` | feedback record was created successfully
`400` | invalid input was sent in request 


A successful response will have the following attributes under the `data` field

Name | Desc | Type | Always Present | Example
--- | --- | --- | --- | --- |
title | the title of the feedback | string | True | "this is my title"
text | the long description of the feedback | string | True | "this is my text"
timestamp | the time at which the feedback was created in UTC format | string | True | "08:00UTC"
feedback_type | the type of feedback, see above for more details | int | True | 1
feedback_status | the current status of the feedback, see above for more details | int | True | 1
 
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