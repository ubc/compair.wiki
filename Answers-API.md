##### Answer Resource 
```
{
    id: integer,
    course_id: integer,
    assignment_id: integer,
    user_id: integer,
    user: Shorted User Resource,
    file_id: integer,
    file: File Resource,
    score: Score Resource,
    content: string,
    flagged: boolean,
    comments_count: integer,
    private_comments_count: integer,
    public_comments_count: integer,
    user_displayname: string,
    user_avatar: string,
    created: datetime
}
```

#### API Calls
##### GET /api/courses/{course_id}/assignment/{assignment_id}/answers
##### POST /api/courses/{course_id}/assignment/{assignment_id}/answers
##### GET /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}
##### POST /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}
##### DELETE /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}
##### GET /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}/flag
Mark an answer as inappropriate or incomplete to instructors
##### GET /api/courses/{course_id}/assignment/{assignment_id}/answers/{answer_id}/user
Get current user's answer for assignment