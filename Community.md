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
Deletes given community
<br />

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
name | community name | string | yes | NULL | "Wendys"
email | user email | string | yes | NULL | "wendy@gmail.com"
token| User token | string | yes | NULL | "betterthanmcdanks"

```HTTP
DELETE /community HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json
Content-Length: 87

{
    "email": "frosty@gmail.com",
    "community": "wendys",
    "token":"nekot"
}
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | Community was deleted successfully
| `400` | invalid input was sent in request

> A successful request will return the default response from the server (see this page for more information)
