# `/community`
## POST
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
DELETE /ban HTTP/1.1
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
