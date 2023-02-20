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

## Projects

### - Get user's projects

Get projects the user is owner or member of

- Require Authentication: true
- Request
  - Method: GET
  - URL: /api/projects/current
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
    "Projects": [
      {
        "id": 1,
        "owner_id": 1,
        "name": "Website Design",
        "description": "building a cool website",
        "due_date": "September 19th, 2003"
      }
    ]
  }
```

### - Get project details

Get details for a single project

- Require Authentication: true
- Request
  - Method: GET
  - URL: /api/projects/:projectId
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
   {
     "id": 1,
     "owner": { 
       "id": 1,
       "username": "Henry"
     },
     "users": [
       { 
          "id": 1,
          "username": "Henry"
       },
       { 
          "id": 2,
          "username": "Diane"
       }
     ],
     "name": "Website Design",
     "description": "building a cool website",
     "due_date": "September 19th, 2003"
   }
}
```

### - Create a new project

Creates and returns a new project

- Require Authentication: true
- Request

  - Method: POST
  - URL:/api/projects
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "name": "Website Design",
  "description": "building a cool website",
  "due_date": "September 19th, 2003"
}
```

- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
   "id": 1,
   "owner_id": 1,
   "name": "Website Design",
   "description": "building a cool website",
   "due_date": "September 19th, 2003"
}
```

- Error Response Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "name": "Project name must be between 3 and 25 characters",
    "description": "Project description must be less than 250 characters",
  }
}
```
