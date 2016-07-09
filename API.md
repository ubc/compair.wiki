### Overview

This is a work in progress of the new API structure for 0.9.0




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