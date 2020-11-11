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

```HTTP 
POST /meeting HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json

{
    "timestamp": "2341241",
    "location": "WALC",
    "meettype": "In-Person",
    "duration": 30,
    "user_list": ["sua@purdue.edu", "siyeon@purdue.edu"],
    "token": "IAMATOKEN"
}

```
<br />

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Meeting successfully created
`400` | Error in creating a unique ID for the new record, meeting creation failed.

Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | JSON | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| string | yes | NULL
```json
"data":{
    "timestamp": "2341241",
    "location": "WALC",
    "meettype": "In-Person",
    "user_list": {"sua@purdue.edu": 0, "siyeon@purdue.edu": 0},
    "duration": 30,
    "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
}
```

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
```HTTP 
GET REQUEST

https://hostname.com/meeting/64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA?email=sua@purdue.edu&token=dreamcatcher
```

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Meeting successfully retrieved
`400` | Meeting not found in the databse
Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | JSON | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| string | yes | NULL]

```json
"data":{
    "timestamp": "2341241",
    "location": "WALC",
    "meettype": "In-Person",
    "user_list": {"sua@purdue.edu": 1, "siyeon@purdue.edu": 1},
    "duration": 30,
    "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
}
```

<br />
## /meeting/[USER_ID]
## GET

### Summary of Function
Gets all meetings associated with the user_id
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email| the user's email | string | yes | NULL
token | User token | string | yes | NULL
```HTTP 
GET REQUEST

https://hostname.com/meeting/64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/sua@purdue.edu?email=sua@purdue.edu&token=dreamcatcher
```
<br />

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Meetings successfully retrieved
`400` | Username not found in the database

Within data is a **LIST** of the following contained in JS objects: 
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | JSON | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| string| yes | NULL
```json
"data":{
    "timestamp": "2341241",
    "location": "WALC",
    "meettype": "In-Person",
    "user_list": {"sua@purdue.edu": 0, "siyeon@purdue.edu": 0},
    "duration": 30,
    "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
}
```

### /meeting/[MEETING_ID]/accept
## PUT

### Summary of Function
Marks the user as accepted in the DB
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL
```HTTP 
PUT REQUEST

https://hostname.com/meeting/64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/accept?email=sua@purdue.edu&token=dreamcatcher
```

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Meeting successfully updated
`400` | Could not find meeting in database
`401` | User not authorized to update this meeting
`500` | Error in updating meeting in the database

Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | JSON | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| string| yes | NULL
```json
"data":{
    "timestamp": "2341241",
    "location": "WALC",
    "meettype": "In-Person",
    "user_list": {"sua@purdue.edu": 1, "siyeon@purdue.edu": 0},
    "duration": 30,
    "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
}
```

### /meeting/[MEETING_ID]/decline
## PUT

### Summary of Function
Marks the user as declined in the DB
<br />
### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
email | user email | string | yes | NULL
token| User token | string | yes | NULL

```HTTP 
PUT REQUEST

https://hostname.com/meeting/64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/decline?email=sua@purdue.edu&token=dreamcatcher
```
<br />

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Meeting successfully updated
`400` | Could not find meeting in database
`401` | User not authorized to update this meeting
`500` | Error in updating meeting in the database

Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | JSON | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| string| yes | NULL
```json
"data":{
    "timestamp": "2341241",
    "location": "WALC",
    "meettype": "In-Person",
    "user_list": {"sua@purdue.edu": -1, "siyeon@purdue.edu": 1},
    "duration": 30,
    "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
}
```

## /meeting/[MEETING_ID]/venue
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
```HTTP 
PUT REQUEST

https://hostname.com/meeting/64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/accept?email=sua@purdue.edu&token=dreamcatcher&venues=['walc']
```
<br />

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Meeting successfully updated
`400` | Could not find meeting in database
`401` | User not authorized to update this meeting
`500` | Error in updating meeting in the database

Within data:
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | JSON | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| string| yes | NULL
```json
"data":{
    "timestamp": "2341241",
    "location": "WALC",
    "meettype": "In-Person",
    "user_list": {"sua@purdue.edu": 1, "siyeon@purdue.edu": 1},
    "duration": 30,
    "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
}
```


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
```HTTP 
GET REQUEST

https://hostname.com/meeting/pending?email=sua@purdue.edu&token=dreamcatcher
```
<br />

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Meeting successfully updated
`400` | Could not find user in the database

Within data is a **LIST** of the following contained in JS objects: 
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | JSON | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| JS object| yes | NULL
```json
"data":[
    {
        "timestamp": "2341241",
        "location": "WALC",
        "meettype": "In-Person",
        "user_list": {"sua@purdue.edu": 0, "siyeon@purdue.edu": 1},
        "duration": 30,
        "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
    },
    {
        "timestamp": "132412341",
        "location": "WALC",
        "meettype": "In-Person",
        "user_list": {"sua@purdue.edu": 0, "siyeon@purdue.edu": 1},
        "duration": 30,
        "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAH"
    }
]
```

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
```HTTP 
GET REQUEST

https://hostname.com/meeting/64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/upcoming?email=sua@purdue.edu&token=dreamcatcher
```
### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Meeting successfully updated
`400` | Could not find user in the database

Within data is a **LIST** of the following contained in JS objects: 
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
timestamp| Time for the meeting | string | yes | NULL
location| Where the meeting takes place | string | yes | NULL
meettype| How the meeting will happen | string | yes | NULL
user_list| Who is in the meeting and if they accepted | JSON | yes | NULL
duration| how long the meeting lasts | string | yes | NULL
id| random 64bit string that describes the meeting| JS object| yes | NULL
```json
"data":[
    {
        "timestamp": "2341241",
        "location": "WALC",
        "meettype": "In-Person",
        "user_list": {"sua@purdue.edu": 1, "siyeon@purdue.edu": 1},
        "duration": 30,
        "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
    },
    {
        "timestamp": "132412341",
        "location": "WALC",
        "meettype": "In-Person",
        "user_list": {"sua@purdue.edu": 1, "siyeon@purdue.edu": 1},
        "duration": 30,
        "id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAH"
    }
]
```