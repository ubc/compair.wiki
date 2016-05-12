### Overview

This is a work in progress of the new API structure for 0.9.0

### Resources
***

#### Users

##### User Resource 
```
{
    id: Integer,
    displayname: String,
    avatar: String,
    last_online: DateTime,
    created: DateTime
}
```
Additional unrestricted access fields:
```
{
    system_role: String,
    username: String,
    student_number: String,
    firstname: String,
    lastname: String,
    fullname: String,
    email: String,
    modified: DateTime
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
    description: String
}
```
Additional unrestricted access fields:
```
{
    start_date: DateTime,
    end_date: DateTime,
    modified: DateTime,
    created: DateTime
}
```

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses | Paginated list all courses |
| post | /api/courses | Create a course |
| get | /api/courses/{course_id} | Get course |
| post | /api/courses/{course_id} | Update course |
| get | /api/courses/{course_id}/answered | List of assignments current user has answered for in course |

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
    file: File Resource,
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

#### Assignment Comment

##### Assignment Comment Resource 
```
{
    id: Integer,
    course_id: Integer,
    assignment_id: Integer,
    user_id: Integer,
    content: String,
    user_displayname: String,
    user_avatar: String,
    created: DateTime
}
```
Additional unrestricted access fields:
```
{
    user_fullname: String
}
```

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/assignment/{assignment_id}/comments | List all comments in assignment |
| post | /api/courses/{course_id}/assignment/{assignment_id}/comments | Create a comment for assignment |
| get | /api/courses/{course_id}/assignment/{assignment_id}/comments/{comment_id} | Get comment |
| post | /api/courses/{course_id}/assignments/{assignment_id}/comments/{comment_id} | Update comment |
| delete | /api/courses/{course_id}/assignments/{assignment_id}/comments/{comment_id} | Remove comment |

***

#### Answer

##### Answer Resource 
```
{
    id: Integer,
    course_id: Integer,
    assignment_id: Integer,
    user_id: Integer,
    content: String,
    file: File Resource,
    flagged: Boolean,
    score: Score Resource,
    comments_count: Integer,
    private_comments_count: Integer,
    public_comments_count: Integer,
    user_displayname: String,
    user_avatar: String,
    created: DateTime
}
```
Additional unrestricted access fields:
```
{
    user_fullname: String
}
```

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/assignment/{assignment_id}/answers | Paginated list all answers in assignment. Can be filtered by user_id, group, list of answer ids |
| post | /api/courses/{course_id}/assignment/{assignment_id}/answers | Create an answer for assignment |
| get | /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id} | Get answer |
| post | /api/courses/{course_id}/assignment/{assignment_id}/answers{answer_id}  | Update answer |
| delete | /api/courses/{course_id}/assignment/{assignment_id}/answers{answer_id}  | Remove answer |
| get | /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}/flag  | Mark an answer as inappropriate or incomplete to instructors |
| get | /api/courses/{course_id}/assignment/{assignment_id}/answers/user | Get current user's answer for assignment |
| get | /api/courses/{course_id}/assignment/{assignment_id}/answers/count | Get number of answers submitted for the assignment by current user |

***


#### Answer Comment

##### Answer Comment Resource 
```
{
    id: Integer,
    course_id: Integer,
    assignment_id: Integer,
    answer_id: Integer,
    user_id: Integer,
    content: String,
    private: String,
    self_eval: String,
    user_displayname: String,
    user_avatar: String,
    created: DateTime
}
```
Additional unrestricted access fields:
```
{
    user_fullname: String
}
```

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}/comments | Paginated list all comments for an answer. Can be filtered by user_id, group, list of answer ids |
| get | /api/courses/{course_id}/assignment/{assignment_id}/answer_comments | Paginated list all answer comments for an assignment. Can be filtered by list of user ids, only self evals, no self evals, list of comment ids |
| post | /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}/comments | Create a comment for answer |
| get | /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}/comments/{comment_id} | Get comment |
| post | /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}/comments/{comment_id} | Update comment |
| delete | /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}/comments/{comment_id} | Remove comment |

***
