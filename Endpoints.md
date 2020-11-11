Find here the current progress of endpoints:

## /ban (REQUIRES AUTH)
## POST

### Summary of Function
Bans a user from a given community
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
banner | Banning User | string | yes | NULL
bannee| User to be banned | string | yes | NULL
community| Name of Community | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />
## PUT

### Summary of Function
Unbans a user from a given community
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
banner | Banning User | string | yes | NULL
bannee| User to be banned | string | yes | NULL
community| Name of Community | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />

## /community
## POST

### Summary of Function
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

### Summary of Function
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

### Summary of Function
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

### Summary of Function
Deletes given community
<br />

### Request
Name | Desc | Type | Required | Default
--- | --- | --- | --- | --- |
name | community name | string | yes | NULL
email | user email | string | yes | NULL
token| User token | string | yes | NULL

<br />

### Response
#### HTTP Response codes
200,400
<br />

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
