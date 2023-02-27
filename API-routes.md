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
        "due_date": "Fri, 13 Sep 2002 00:00:00 GMT"
      }
    ]
  }
```

### - Get project details

Get details for a single project

- Require Authentication: true
- Require proper authorization: User must own or be part of project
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
     "due_date": "Fri, 13 Sep 2002 00:00:00 GMT"
   }
```
- Error response: Couldn't find a Project with the specified id or user is not part of project
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Project couldn't be found",
    "statusCode": 404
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
  "due_date": "2002-09-13"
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
   "due_date": "Fri, 13 Sep 2002 00:00:00 GMT"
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
    "due_date": "Invalid date format, must be formatted '2002-09-13'"
  }
}
```

### - Add a user to a project

Adds a user to a project

- Require Authentication: true
- Require proper authorization: Project must belong to the current user
- Request

  - Method: POST
  - URL:/api/projects/:projectId/users/:userId
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
    "user_id": 4,
    "project_id": 1,
    "username": "user"
}
```

- Error Response: User already assigned to project
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "user": "User is already assigned to project",
  }
}
```
* Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "User couldn't be found",
    "statusCode": 404
  }
  ```
* Error response: Couldn't find a Project with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Project couldn't be found",
    "statusCode": 404
  }
  ```

### - Remove a User from a project

- Require Authentication: True
- Require proper authorization: Project must belong to the current user
- Request
  - Method: DELETE
  - URL: /api/project/:projectId/user/:userId
  - Body: None

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "User successfully removed",
    "statusCode": 200
  }
  ```

* Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "User couldn't be found",
    "statusCode": 404
  }
  ```

* Error response: Couldn't find a Project with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Project couldn't be found",
    "statusCode": 404
  }
  ```
* Error response: User exists but is not added to project
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "User is not added to project",
    "statusCode": 400
  }
  ```

### - Update/Edit Project

Updates and returns an existing Project.

- Require Authentication: true
- Require proper authorization: Project must belong to the current user
- Request
  - Method: PUT
  - URL: /api/projects/:projectId
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "name": "Website Design",
  "description": "building a cool website",
  "due_date": "2002-09-13"
}
```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
   "id": 1,
   "owner_id": 1,
   "name": "Website Design",
   "description": "building a cool website",
   "due_date": "Fri, 13 Sep 2002 00:00:00 GMT"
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
    "due_date": "Invalid date format, must be formatted '2002-09-13'"
  }
}
```

- Error response: Couldn't find a Project with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Project couldn't be found",
    "statusCode": 404
  }
  ```

### - Delete a Project

Deletes an existing Project.

- Require Authentication: true
- Require proper authorization: Project must belong to the current user
- Request
  - Method: DELETE
  - URL:/api/projects/:projectId
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:

    - Content-Type: application.json
    - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Project with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Project couldn't be found",
    "statusCode": 404
  }
  ```

## Tasks

### - Get user's Tasks

Get Tasks the user is assigned

- Require Authentication: true
- Request
  - Method: GET
  - URL: /api/tasks/current
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
    "Tasks": [
      {
        "id": 1,
        "project_id": 1,
        "name": "Website Design",
        "description": "building a cool website",
        "due_date": "2002-09-13"
        "creation_date": "2002-09-10"
      }
    ]
  }
```

### - Get Tasks for a project

Get Tasks for the project

- Require Authentication: true
- Require proper authorization: User must own or be part of project
- Request
  - Method: GET
  - URL: /api/projects/:projectId/tasks
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
    "Tasks": [
      {
        "id": 1,
        "project_id": 1,
        "users": [
          { 
            "id": 1,
            "username": "Henry"
          },
          { 
            "id": 2,
            "username": "Diane"
          }
        "name": "Website Design",
        "description": "building a cool website",
        "due_date": "2002-09-13"
        "creation_date": "2002-09-10"
      }
    ]
  }
```

### - Create a new Task

Creates and returns a new Task

- Require Authentication: true
- Require proper authorization: User must be a part of the project
- Request

  - Method: POST
  - URL:/api/projects/:projectId/tasks
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "name": "Website Design",
  "description": "building a cool website",
  "due_date": "2002-09-13"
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
   "project_id": 1,
   "name": "Website Design",
   "description": "building a cool website",
   "due_date": "2002-09-13"
   "creation_date": "2002-09-10" (today's date)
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
    "due_date": "Invalid date format, must be formatted '2002-09-13",
    "due_date": "Due Date must exist",
    "creation_date": "Due date cannot come before today's Date"
  }
}
```

### - Add a user to a task

Adds a user to a task

- Require Authentication: true
- Require proper authorization: User must be a part of the project
- Request

  - Method: POST
  - URL:/api/tasks/:taskId/users/:userId
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
    "user_id": 4,
    "task_id": 1,
    "username": "user"
}
```

- Error Response Body User isn't added to project
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "user": "User has not been added to the project",
  }
}
```

- Error Response Body User already assigned to task
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "user": "User is already assigned to task",
  }
}
```

* Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "User couldn't be found",
    "statusCode": 404
  }
  ```
* Error response: Couldn't find a Task with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Task couldn't be found",
    "statusCode": 404
  }
  ```

### - Remove a User from a Task

- Require Authentication: True
- Require proper authorization: User must be a part of the project
- Request
  - Method: DELETE
  - URL: /api/tasks/:taskId/user/:userId
  - Body: None

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "User successfully removed",
    "statusCode": 200
  }
  ```

* Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "User couldn't be found",
    "statusCode": 404
  }
  ```

* Error response: Couldn't find a Task with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Task couldn't be found",
    "statusCode": 404
  }
  ```
* Error response: User exists but is not assigned to task
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "User is not assigned to task",
    "statusCode": 400
  }
  ```


### - Update/Edit Task

Updates and returns an existing Task.

- Require Authentication: true
- Require proper authorization: User must be a part of the project
- Request
  - Method: PUT
  - URL: /api/tasks/:taskId
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "name": "Website Design",
  "description": "building a cool website",
  "due_date": "2002-09-13"
}
```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
      {
        "id": 1,
        "project_id": 1,
        "users": [
          { 
            "id": 1,
            "username": "Henry"
          },
          { 
            "id": 2,
            "username": "Diane"
          }
        "name": "Website Design",
        "description": "building a cool website",
        "due_date": "2002-09-13"
        "creation_date": "2002-09-10"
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
    "due_date": "Invalid date format, must be formatted '2002-09-13",
    "due_date": "Due Date must exist",
    "creation_date": "Due date cannot come before today's Date"
  }
}
```

- Error response: Couldn't find a Task with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Task couldn't be found",
    "statusCode": 404
  }
  ```


### - Delete a Task

Deletes an existing Task.

- Require Authentication: true
- Require proper authorization: User must be a part of the project
- Request
  - Method: DELETE
  - URL:/api/tasks/:taskId
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:

    - Content-Type: application.json
    - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Task with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Task couldn't be found",
    "statusCode": 404
  }
  ```

