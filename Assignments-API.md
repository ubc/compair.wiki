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

##### GET /api/courses/{course_id}/assignments
##### POST /api/courses/{course_id}/assignments
##### GET /api/courses/{course_id}/assignments/{assignment_id}
##### POST /api/courses/{course_id}/assignments/{assignment_id}
##### DELETE /api/courses/{course_id}/assignments/{assignment_id}