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
| get | /api/users/{user_id} | Get user |
| post | /api/users/{user_id} | Update user |
| post | /api/password | Update current user's password |
| get | /api/users/{user_id}/courses | List all courses for user |
| get | /api/users/{user_id}/edit | Check if current user has edit permissions for user |

***

#### System & Course Roles

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/system_roles | List all system roles |
| get | /api/course_roles | List all course roles |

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
| get | /api/courses/{course_id} | Get course |
| post | /api/courses/{course_id} | Update course |

***

#### Assignment

##### Assignment Resource 
```
{
    id: Integer,
    name: String,
    description: String,
    criteria: [{
        id: Integer,
        active: fields.Boolean,
        criterion: Criteria Resource,
    }],
    answer_start: DateTime,
    answer_end: DateTime,
    compare_start: DateTime,
    compare_end: DateTime,
    students_can_reply: Boolean,
    enable_self_eval: Boolean,
    number_of_comparisons: Integer,
    available: Boolean,
    answer_period: Boolean,
    compare_period: Boolean,
    after_comparing: Boolean,
    compared: Boolean,
    evaluation_count: Integer,
    comments_count: Integer,
    answers_count: Integer,
    modified: DateTime
}
```
##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/assignments | List all assignments in course |
| post | /api/courses/{course_id}/assignments | Create an assignment for course |
| get | /api/courses/{course_id}/assignments/{assignment_id} | Get assignment |
| post | /api/courses/{course_id}/assignments/{assignment_id} | Update assignment |
| delete | /api/courses/{course_id}/assignments/{assignment_id} | Remove assignment |

***



