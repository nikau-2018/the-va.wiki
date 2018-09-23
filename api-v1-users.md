# /api/v1/users

## GET ROUTES

### Retrieve x
#### GET /api/v1/users
#### GET http://localhost:3001/api/v1/users

#### Response (200):
```
{
    "ok": true,
    "records": [
        {
            "id": 1000,
            "username": "church"
        },
        {
            "id": 1002,
            "username": "dummyadmin"
        },
        {
            "id": 1001,
            "username": "ngatulip"
        },
        {
            "id": 1003,
            "username": "replier"
        }
    ]
}
```
### Retrieve user by ID
#### GET /api/v1/users/user
#### GET http://localhost:3001/api/v1/users/user

#### Response (200):
```
{}
```
## POST ROUTES
### Create new user record
#### POST /api/v1/users/register
#### POST http://localhost:3001/api/v1/users/register

#### Response (200):
```
{
    "ok": true,
    "message": "Authenticated successfully.",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6e30sImlhdCI6MTUzNzc0NDMyNywiZXhwIjoxNTM3ODMwNzI3fQ.jyy1PMsuvGvx1g8B8IepaWrmFv38Yg5vmCodC9Ri6Hc"
}
```
***