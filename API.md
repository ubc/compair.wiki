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
| get | /api/courses/{course_id}/assignment/{assignment_id}/ answers/{answer_id}/comments | Paginated list all comments for an answer. Can be filtered by user_id, group, list of answer ids |
| get | /api/courses/{course_id}/assignment/{assignment_id}/ answer_comments | Paginated list all answer comments for an assignment. Can be filtered by list of user ids, only self evals, no self evals, list of comment ids |
| post | /api/courses/{course_id}/assignment/{assignment_id}/ answers/{answer_id}/comments | Create a comment for answer |
| get | /api/courses/{course_id}/assignment/{assignment_id}/ answers/{answer_id}/comments/{comment_id} | Get comment |
| post | /api/courses/{course_id}/assignment/{assignment_id}/ answers/{answer_id}/comments/{comment_id} | Update comment |
| delete | /api/courses/{course_id}/assignment/{assignment_id}/ answers/{answer_id}/comments/{comment_id} | Remove comment |

***


#### Comparisons

##### Comparison Resource 
```
{
    id: Integer,
    course_id: Integer,
    assignment_id: Integer,
    criteria_id: Integer,
    user_id: Integer,
    answer1_id: Integer,
    answer2_id: Integer,
    winner_id: Integer,
    content: String,
    answer1: Answer Resource,
    answer2: Answer Resource,
    criterion: Criteria Resource,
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
| get | /api/courses/{course_id}/comparisons/count | List of comparison counts for current user for all assignments in course |
| get | /api/courses/{course_id}/comparisons/comparison_available | Boolean list if new comparison pairs are available for current user for all assignments in course |
| get | /api/courses/{course_id}/assignment/{assignment_id}/comparisons | Get the next or current comparison set for current user for the assignment |
| post | /api/courses/{course_id}/assignment/{assignment_id}/comparisons | Updates current comparison set for current user for the assignment |
| get | /api/courses/{course_id}/assignment/{assignment_id}/comparisons/users /{user_id}/count | Get the number of comparison sets the user has completed for the assignment |
| get | /api/courses/{course_id}/assignment/{assignment_id}/comparisons/users /{user_id}/comparison_available | Get if the user has a comparison set available for them |

***


#### Class List


##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/users | Paginated list all users in a course |
| post | /api/courses/{course_id}/users | Add a user to a course |
| post | /api/courses/{course_id}/users/{user_id} | Update course role for a user in a course |
| delete | /api/courses/{course_id}/users/{user_id} | Remove a user from a course |
| get | /api/courses/{course_id}/users/instructors/labels | list of TAs and Instructors labels |
| get | /api/courses/{course_id}/users/students | list of Students in the course |

***

#### Course Groups

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/groups | List of all group names in a course |
| post | /api/courses/{course_id}/groups | Import CSV file containing all group listing for course  |
| get | /api/courses/{course_id}/groups/{group_name} | List of members of a group in a course |
| post | /api/courses/{course_id}/users/{user_id}/groups/{group_name}  | Add a user to a group in a course |
| delete | /api/courses/{course_id}/users/{user_id}/groups | Remove a user from any group in a course |

***


#### Attachments

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| post | /api/attachment | Upload a new file attachment  |
| get | /api/attachment/{file_id} | Get a file attachment |
| delete | /api/attachment/{file_id} | Remove a file attachment |

***


#### Timer

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/timer | Get the system's current time |

***

#### Course Report

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| post | /api/courses/{course_id}/report | Generate report on all or selected assignments for a course |

***


#### Course Report

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/report | Exports CSV file report on all or selected assignments for a course |

***



#### Assignment Gradebook

##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/assignment/{assignment_id}/gradebook | Get grades for all students for an assignemnt |

***



#### Criteria

##### Criteria Resource 
```
{
    id: Integer,
    user_id: Integer,
    name: String,
    description: String,
    default: Boolean,
    compared: Boolean,
    modified: DateTime,
    created: DateTime
}
```


##### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/criteria | Get all criteria for current user |
| post | /api/criteria | Add a criteria for current user |
| get | /api/criteria/{criteria_id} | Get a criteria |
| post | /api/criteria/{criteria_id} | Update a criteria |

***