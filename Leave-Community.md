# `/community/<community>/leave`
`<community>` is the name of the community that is being left

## POST
Removes a user to a community

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
email | user email | string | yes | NULL | "newuser@user.mail.com"
token| User token | string | yes | NULL | "newusertoken"

```HTTP
POST /community/<community_name>/leave HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json
Content-Length: 74

{
    "email": "postmannoob",
    "token":"seriouslyhowdoiusepostman"
}
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | Community was left successfully
| `400` | invalid input was sent in request

> A successful request will return the default response from the server (see this page for more information)