##### Assignment Comment Resource 
```
{
    id: integer,
    course_id: integer,
    assignment_id: integer,
    user_id: integer,
    user: Shortened User Resource,
    content: string,
    created: datetime
}
```

#### API Calls
##### GET /api/courses/{course_id}/assignment/{assignment_id}/comments
##### POST /api/courses/{course_id}/assignment/{assignment_id}/comments
##### GET /api/courses/{course_id}/assignment/{assignment_id}/comments/{comment_id}
##### POST /api/courses/{course_id}/assignment/{assignment_id}/comments/{comment_id}
##### DELETE /api/courses/{course_id}/assignment/{assignment_id}/comments/{comment_id}