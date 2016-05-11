### Overview

This is a work in progress of the new API structure for 0.9.0

### Resources
***

#### Users

##### Restricted User Resource 
```
{
    id: Integer,
    displayname: String,
    avatar: String,
    last_online: DateTime,
    created: DateTime
}
```
##### Unrestricted User Resource
```
{
    id: Integer,
    system_role: String,
    username: String,
    student_number: String,
    displayname: String,
    firstname: String,
    lastname: String,
    fullname: String,
    email: String,
    avatar: String,
    last_online: DateTime,
    modified: DateTime,
    created: DateTime
}
```

| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/users[?search={name}] | Paginated list all users. Optionally searchable by first/last name |
| post | /api/users | Create a user |
| get | /api/users/{user_id} | Find a user |
| post | /api/users/{user_id} | Update a user |
| post | /api/password | Update signed in user's password |
| get | /api/users/{user_id}/courses | List all courses for user |
| get | /api/users/{user_id}/edit | Check if signed in user has edit permissions for user |






