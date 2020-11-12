# `/account`

## POST

Handles the creation of the user in the database

### Request

| Name  | Desc              | Type   | Required | Default | Example             |
| ----- | ----------------- | ------ | -------- | ------- | ------------------- |
| fname | User's First Name | string | True     | NULL    | "Test"              |
| lname | User's Last Name  | string | True     | NULL    | "User"              |
| email | User's Email      | string | True     | NULL    | "testuser@test.com" |
| token | User oauth token  | string | True     | NULL    | "EXAMPLETOKEN"      |

```HTTP
POST /account HTTP/1.1
Host: dev-yu3covlh6a-uc.a.run.app
Content-Type: application/json

{
    "email":"testuser@test.com",
    "token":"ah yes a token",
    "fname": "test",
    "lname": "user",
}

```

### Response

#### HTTP Response codes

| Code  | Desc                                    |
| ----- | --------------------------------------- |
| `200` | account record was created successfully |
| `400` | invalid input was sent in request       |

A successful response will have the following attributes:

| Name          | Desc               | Type   | Allways Present | Example             |
| ------------- | ------------------ | ------ | --------------- | ------------------- |
| fname         | User's First Name  | string | True            | "Test"              |
| lname         | User's Last Name   | string | True            | "User"              |
| email         | User's Email       | string | True            | "testuser@test.com" |
| refresh_token | User refresh token | string | True            | "EXAMPLETOKEN"      |
| access_token  | User access token  | string | True            | "EXAMPLETOKEN"      |

```json
{
  "email": "testuser@test.com",
  "refresh_token": "ah yes a token",
  "refresh_token": "ah yes another token",
  "fname": "test",
  "lname": "user"
}
```

## GET

Handles the Retrieval of User information

### Request

| Name  | Desc             | Type   | Required | Default | Example             |
| ----- | ---------------- | ------ | -------- | ------- | ------------------- |
| email | User's Email     | string | True     | NULL    | "testuser@test.com" |
| token | User oauth token | string | True     | NULL    | "EXAMPLETOKEN"      |

```HTTP
GET /account
https://hostname.com/account/?email=sua@purdue.edu&token=dreamcatcher
```

### Response

#### HTTP Response codes

| Code  | Desc                                    |
| ----- | --------------------------------------- |
| `200` | account record was created successfully |
| `400` | invalid input was sent in request       |

A successful response will have the following attributes in `data`:

| Name    | Desc              | Type   | Allways Present | Example             |
| ------- | ----------------- | ------ | --------------- | ------------------- |
| fname   | User's First Name | string | True            | "Test"              |
| lname   | User's Last Name  | string | True            | "User"              |
| email   | User's Email      | string | True            | "testuser@test.com" |
| age     | User Age          | int    | false           | 21                  |
| agePref | Range of ages     | list   | false           | [18,100],           |
| meetType | Type of meeting a user prefers | string | false | "mask" |
| opt-in | Value if a user is opted into meetings | int | false | 1 |
| schedule | list of lists containing epoch times| list[list[]] | false | [[1604421932,1604439040]] |
| birthday | A Users Birthday | string | false | "2020-11-05T14:18:21.866Z" |
| meetLength | Length in minutes a user wants to meet for | int | false | 30 |

```json
    "data": {
        "agePref": [],
        "birthday": "2020-11-05T14:18:21.866Z",
        "covid": "gloves",
        "email": "Test@Test.edu",
        "fname": "Test",
        "lname": "Test",
        "meetType": "inPerson",
        "optIn": 1,
        "schedule": [
            "1604421932",
            "1604439040"
        ]
    },
}
```

## PUT

Handles the update of the user in the database

### Request

| Name         | Desc                 | Type   | Required | Default | Example |
| ------------ | -------------------- | ------ | -------- | ------- | ------- |
| email        | User's Email         | string | yes      | NULL    |"test@test.com"|
| token        | User oauth token     | string | yes      | NULL    |"token"|
| updateFields | fields to be changed | dict   | yes      | NULL    ||

Possible Fields in updateFields

| Name    | Desc              | Type   | Allways Present | Example             |
| ------- | ----------------- | ------ | --------------- | ------------------- |
| fname   | User's First Name | string | false            | "Test"              |
| lname   | User's Last Name  | string | false            | "User"              |
| age     | User Age          | int    | false           | 21                  |
| agePref | Range of ages     | list   | false           | [18,100],           |
| meetType | Type of meeting a user prefers | string | false | "mask" |
| opt-in | Value if a user is opted into meetings | int | false | 1 |
| schedule | list of lists containing epoch times| list[list[]] | false | [[1604421932,1604439040]] |
| birthday | A Users Birthday | string | false | "2020-11-05T14:18:21.866Z" |
| meetLength | Length in minutes a user wants to meet for | int | false | 30 |

```HTTP
PUT /account
https://hostname/account?email=Test@purdue.edu&token=Test&updateFields=%7B%22fname%22:%22Daniel%22,%22lname%22:%22Kambich%22,%22email%22:%22dkambich@purdue.edu%22,%22agePref%22:None%7D```
```
### Response

#### HTTP Response codes
| Code  | Desc                                    |
| ----- | --------------------------------------- |
| `200` | account record was created successfully |
| `400` | invalid input was sent in request       |

A successful response will have the following attributes in `data`:

| Name    | Desc              | Type   | Allways Present | Example             |
| ------- | ----------------- | ------ | --------------- | ------------------- |
| fname   | User's First Name | string | True            | "Test"              |
| lname   | User's Last Name  | string | True            | "User"              |
| email   | User's Email      | string | True            | "testuser@test.com" |
| age     | User Age          | int    | false           | 21                  |
| agePref | Range of ages     | list   | false           | [18,100],           |
| meetType | Type of meeting a user prefers | string | false | "mask" |
| opt-in | Value if a user is opted into meetings | int | false | 1 |
| schedule | list of lists containing epoch times| list[list[]] | false | [[1604421932,1604439040]] |
| birthday | A Users Birthday | string | false | "2020-11-05T14:18:21.866Z" |
| meetLength | Length in minutes a user wants to meet for | int | false | 30 |

```json
    "data": {
        "agePref": [],
        "birthday": "2020-11-05T14:18:21.866Z",
        "covid": "gloves",
        "email": "Test@Test.edu",
        "fname": "Test",
        "lname": "Test",
        "meetType": "inPerson",
        "optIn": 1,
        "schedule": [
            "1604421932",
            "1604439040"
        ]
    },
}
```

## DELETE

### Summary of Function

Handles the delete of the user in the database
<br />

### Request

| Name  | Desc             | Type   | Required | Default |
| ----- | ---------------- | ------ | -------- | ------- |
| email | User's Email     | string | yes      | NULL    |
| token | User oauth token | string | yes      | NULL    |

<br />
```HTTP
DELETE /account
https://hostname.com/account/?email=sua@purdue.edu&token=dreamcatcher
```

### Response

#### HTTP Response codes

### Response

#### HTTP Response codes
| Code  | Desc                                    |
| ----- | --------------------------------------- |
| `200` | account record was created successfully |
| `400` | invalid input was sent in request       |

