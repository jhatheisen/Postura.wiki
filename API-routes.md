## User

### - Sign Up

Signs up with user details

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/auth/signup
  - Body: 
```json
{
    "username": "user",
    "email": "user1@aa.io",
    "password": "password"
}
```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
    "email": "user1@aa.io",
    "id": 4,
    "username": "user"
}
```
### - Log in

Log in with user details

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/auth/login
  - Body: 
```json
{
    "email": "user1@aa.io",
    "password": "password"
}
```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
    "email": "user1@aa.io",
    "id": 4,
    "username": "user"
}
```
### - Log out

Log out of user

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/auth/logout
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
    "message": "User logged out"
}
```