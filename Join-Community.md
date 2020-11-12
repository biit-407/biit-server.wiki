# `/community/<community>/join`
`<community>` is the name of the community that is being joined

## POST
Adds a user to a community

### Request
Name | Desc | Type | Required | Default | Example
--- | --- | --- | --- | --- | --- |
email | user email | string | yes | NULL | "newuser@user.mail.com"
token| User token | string | yes | NULL | "newusertoken"


### Response
#### HTTP Response codes
200,400
<br />