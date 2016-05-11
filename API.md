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
##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/users[?search={name}] | Paginated list all users. Optionally searchable by first/last name |
| post | /api/users | Create a user |
| get | /api/users/{user_id} | Get a user |
| post | /api/users/{user_id} | Update a user |
| post | /api/password | Update current user's password |
| get | /api/users/{user_id}/courses | List all courses for user |
| get | /api/users/{user_id}/edit | Check if current user has edit permissions for user |

***

#### Courses

##### Course Resource 
```
{
    id: Integer,
    name: String,
    description: String,
    start_date: DateTime,
    end_date: DateTime,
    modified: DateTime,
    created: DateTime
}
```
##### Shortened Course Resource
```
{
    id: Integer,
    name: String,
    description: String
}
```
##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses | Paginated list all courses |
| post | /api/courses | Create a course |
| get | /api/courses/{course_id} | Get a course |
| post | /api/courses/{course_id} | Update a course |
| post | /api/password | Update current user's password |
| get | /api/users/{user_id}/courses | List all courses for user |
| get | /api/users/{user_id}/edit | Check if current user has edit permissions for user |

***




