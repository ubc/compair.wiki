#### Assignment Resources
```
{
    id: integer,
    user_id: integer,
    file_id: integer,
    criteria: [Criteria Resources],
    file: File Resource,
    user: Shortened User Resource,
    name: string,
    description: string,
    answer_start: datetime,
    answer_end: datetime,
    compare_start: datetime,
    compare_end: datetime,
    students_can_reply: boolean,
    enable_self_eval: boolean,
    number_of_comparisons: integer,
    available: boolean,
    answer_period: boolean,
    compare_period: boolean,
    after_comparing: boolean,
    compared: boolean,
    evaluation_count: integer,
    comments_count: integer,
    answers_count: integer,
    modified: datetime,
    created: datetime
}
```

#### API Calls

| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses/{course_id}/assignments | List all assignments in course |
| post | /api/courses/{course_id}/assignments | Create an assignment for course |
| get | /api/courses/{course_id}/assignments/{assignment_id} | Get assignment |
| post | /api/courses/{course_id}/assignments/{assignment_id} | Update assignment |
| delete | /api/courses/{course_id}/assignments/{assignment_id} | Remove assignment |
| get | /api/courses/{course_id}/assignments /current_user/status | Returns the current user's assignment status for all assignments in course |
| get | /api/courses/{course_id}/assignments/{assignment_id} /current_user/status | Returns the current user's assignment status for the assignment |
