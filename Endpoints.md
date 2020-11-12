Find here the current progress of endpoints:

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
