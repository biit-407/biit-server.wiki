# `/ban`
## POST
Bans a user from a given community
<br />

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
banner | Banning User | string | yes | NULL | "batman"
bannee| User to be banned | string | yes | NULL | "joker"
community| Name of Community | string | yes | NULL | "gotham"
token| User token | string | yes | NULL | "not64charactersofA"

<br />

```HTTP
POST /ban HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json
Content-Length: 109

{
    "banner": "bruce",
    "bannee": "albert",
    "community": "batcave",
    "token":"imnotbatman"
}
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | feedback record was created successfully
| `400` |	invalid input was sent in request

<br />

> A successful request will return the default response from the server (see this page for more information)

## PUT
Unbans a user from a given community
<br />

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
banner | Banning User | string | yes | NULL | "peter"
bannee| User to be banned | string | yes | NULL | "harry"
community| Name of Community | string | yes | NULL | "brooklyn"
token| User token | string | yes | NULL | "thesethingsareeverywhere"

```HTTP
PUT /ban HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json
Content-Length: 109

{
    "banner": "bruce",
    "bannee": "albert",
    "community": "batcave",
    "token":"imnotbatman"
}
```

### Response
#### HTTP Response codes
| Code | Description
| --- | --- |
| `200` | feedback record was created successfully
| `400` |	invalid input was sent in request

<br />

> A successful request will return the default response from the server (see this page for more information)

