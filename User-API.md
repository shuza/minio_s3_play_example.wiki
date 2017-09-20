# User API
You will find here user api request and response for create user, log in.

## Create User

#### Request
```
{
	"user_name": "user_name-1",
	"user_email": "user1@gmail.com",
	"user_password": "abcd1234"
}
```
#### Response
Successful response
```
{
    "code": 200,
    "message": "User has been created successfully",
    "data": {
        "user_name": "user_name-1",
        "user_email": "user1@gmail.com",
        "user_hash": "65fbdd9175b6414689190e0dbae680e9"
    }
}
```

Error response
```
{
    "code": 501,
    "message": "user_name already exist"
}
```
```
{
    "errors": [
        "user_name is required."
    ],
    "code": 500
}
```