# `/community`
## POST
Creates a new community
<br />

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
name | community name | string | yes | NULL | "Johnsons"
codeofconduct | Communities code of conduct  | string | yes | NULL | "dont be mean. thats not nice"
Admins| Admins of community | array | yes | NULL | ["John"]
Members| Members in community | array | yes | NULL | ["Jack", "Jett" , "Jill" ]
mpm| Members per Meetup | int| yes | NULL | 2
meettype| Meeting Type | string | yes | NULL | "online"
token| User token | string | yes | NULL | "nosnhoj"

```HTTP
POST /community HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json
Content-Length: 283

{
    "name": "r/gonewild",
    "codeofconduct": "Oh no no no no",
    "Admins": ["ricksanchez@getalifejerry.com"],
    "Members": ["jerrysmith@simplemail.net", "mortysmith@jessicapleaserespond.com"],
    "mpm": 3,
    "meettype": "in-person",
    "token":"goddammitsummer"
}
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | Community was deleted successfully
| `400` | invalid input was sent in request

A successful response will have the following attributes under the `data` field

Name | Desc | Type | Always Present | Default | Example
--- | --- | --- | --- | --- | ---|
name | community name | string | yes | NULL | "r/ipromisethisisntaredditknockoff"
codeofconduct | Communities code of conduct  | string | yes | NULL | "just be chill bro"
Admins| Admins of community | dict| yes | NULL | ["K4renKill3r" , "notaninternettroll"]
Members| Members in community | dict| yes | NULL | ["unsuspiciousperson3", "stepsister"]
mpm| Members per Meetup | int| yes | NULL | 4
meettype| Meeting Type | string | yes | NULL | "online"
token| User token | string | yes | NULL | "reddit"

```JSON
"data": {
    "name": "r/gonewild",
    "codeofconduct": "Oh no no no no",
    "Admins": ["ricksanchez@getalifejerry.com"],
    "Members": ["jerrysmith@simplemail.net", "mortysmith@jessicapleaserespond.com"],
    "mpm": 3,
    "meettype": "in-person",
    "token":"goddammitsummer"
}
```

## GET
Gets community information

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- | 
name | community name | string | yes | NULL | "Lawson Loners"
token| User token | string | yes | NULL | "lolthisoneisjustsad"

```HTTP
GET /community?name=r/gonewild&token=goddammitsummer HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | Community was retrieved successfully
| `400` | invalid input was sent in request

A successful response will have the following attributes under the `data` field

Name | Desc | Type | Always Present | Default | Example
--- | --- | --- | --- | --- | ---|
name | community name | string | yes | NULL | "r/ipromisethisisntaredditknockoff"
codeofconduct | Communities code of conduct  | string | yes | NULL | "just be chill bro"
Admins| Admins of community | dict| yes | NULL | ["K4renKill3r" , "notaninternettroll"]
Members| Members in community | dict| yes | NULL | ["unsuspiciousperson3", "stepsister"]
mpm| Members per Meetup | int| yes | NULL | 4
meettype| Meeting Type | string | yes | NULL | "online"
token| User token | string | yes | NULL | "reddit"

```JSON
"data": {
    "name": "r/gonewild",
    "codeofconduct": "Oh no no no no",
    "Admins": ["ricksanchez@getalifejerry.com"],
    "Members": ["jerrysmith@simplemail.net", "mortysmith@jessicapleaserespond.com"],
    "mpm": 3,
    "meettype": "in-person",
    "token":"goddammitsummer"
}
```

# `/community/all`
## GET
Gets all communities
<br />

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
email| User Email | string | yes | NULL | "purdue@purdue.edu"
token| User token | string | yes | NULL | "nosnhoj"

```HTTP
GET /community/all HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json
Content-Length: 283

{
    "email":"purdue@purdue.edu"
    "token":"goddammitsummer"
}
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | Commnuities Received
| `400` | invalid input was sent in request

A successful response will have a list containing the following attributes under the `data` field

Name | Desc | Type | Always Present | Default | Example
--- | --- | --- | --- | --- | ---|
name | community name | string | yes | NULL | "r/ipromisethisisntaredditknockoff"
codeofconduct | Communities code of conduct  | string | yes | NULL | "just be chill bro"
Admins| Admins of community | dict| yes | NULL | ["K4renKill3r" , "notaninternettroll"]
Members| Members in community | dict| yes | NULL | ["unsuspiciousperson3", "stepsister"]
mpm| Members per Meetup | int| yes | NULL | 4
meettype| Meeting Type | string | yes | NULL | "online"
token| User token | string | yes | NULL | "reddit"

## PUT
Updates Community Information

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- | 
name | community name | string | yes | NULL | "Team 2"
email | user email of an admin in the community | string | yes | NULL | "team2@mail.com"
updateFields| fields to update (see below) | dict| yes | NULL | `{"codeofconduct": "we making changes", "meettype": "online"}`
token| User token | string | yes | NULL | "yepthisisavalidtoken"

#### Update Fields
Name | Description | Type | Example
| --- | --- | --- | --- |
codeofconduct | the code of conduct to display for this community | string | "this is a code of conduct"
meettype | this is the default meet type for this community | string | "online"
mpm | the number of members per meetup | int | 4

```HTTP
PUT /community?email="mymail"&token="mytoken"&name="thecommunityname"&updateFields="{"codeofconduct": "testing a new code of conduct"}" HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | Community was updated successfully
| `400` | invalid input was sent in request

A successful response will have the following attributes under the `data` field

Name | Desc | Type | Always Present | Default | Example
--- | --- | --- | --- | --- | ---|
name | community name | string | yes | NULL | "r/ipromisethisisntaredditknockoff"
codeofconduct | Communities code of conduct  | string | yes | NULL | "just be chill bro"
Admins| Admins of community | dict| yes | NULL | ["K4renKill3r" , "notaninternettroll"]
Members| Members in community | dict| yes | NULL | ["unsuspiciousperson3", "stepsister"]
mpm| Members per Meetup | int| yes | NULL | 4
meettype| Meeting Type | string | yes | NULL | "online"
token| User token | string | yes | NULL | "reddit"

```JSON
"data": {
    "name": "r/gonewild",
    "codeofconduct": "Oh no no no no",
    "Admins": ["ricksanchez@getalifejerry.com"],
    "Members": ["jerrysmith@simplemail.net", "mortysmith@jessicapleaserespond.com"],
    "mpm": 3,
    "meettype": "in-person",
    "token":"goddammitsummer"
}
```

## DELETE
Deletes given community
<br />

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
name | community name | string | yes | NULL | "Wendys"
email | user email | string | yes | NULL | "wendy@gmail.com"
token| User token | string | yes | NULL | "betterthanmcdanks"

```HTTP
DELETE /community?email=frosty@gmail.com&community=wendys&token=nekot HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | Community was deleted successfully
| `400` | invalid input was sent in request

> A successful request will return the default response from the server (see this page for more information)
