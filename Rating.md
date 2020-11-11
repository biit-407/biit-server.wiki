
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

```
Example Request

https://hostname.com?meeting_id=<MEETING_ID>&token=<TOKEN>
```

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Rating was successfully retrieved
`400` | Could not find the meeting

Within data is a JSON object containing the following
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
meeting_id| the 64-bit string associated with the meeting to be rated | string | yes | NULL
rating_dict| a dictionary of users and their rating | JSON object | yes | NULL

```json
"data": {
  "meeting_id": "1213984712309847120938740129o3",
  "rating_dict": {
    "chen2485@purdue.edu": 5
  }
}
```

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

```HTTP 
POST /rating HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json

{
    "meeting_id":"64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
    "user":"sua@purdue.edu",
    "rating": 5,
    "token": "token_example"
}

```

<br />

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Rating was successfully created
`400` | Could not create the meeting

Within data is a JS object containing the following
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
meeting_id| the 64-bit string associated with the meeting to be rated | string | yes | NULL
rating_dict| a dictionary of users and their rating | JSON object | yes | NULL

```JSON
"data": {
  "meeting_id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
  "rating_dict": {
    "sua@purdue.edu": 5
  }
}
```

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
```
Example Request

https://hostname.com?email=sua@purdue.edu&token=dreamcatcher
```

### Response
#### HTTP Response codes
Code | Desc
--- | --- |
`200` | Ratings were successfully retrieved
`400` | Could not find the user

Within data is a **list** of JSON objects containing the follow attributes
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
meeting_id| the 64-bit string associated with the meeting to be rated | string | yes | NULL
rating_dict| a dictionary of users and their rating | JSON object | yes | NULL

```JSON
"data": [
  {
    "meeting_id": "64charactersofAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
    "rating_dict": {
      "sua@purdue.edu": -1
    }
  },
  {
    "meeting_id": "64charactersofAGHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHH",
    "rating_dict": {
      "sua@purdue.edu": -1
    }
  }
]
```

<br />