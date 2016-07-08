##### Comparison Resource 
```
{
    course_id: integer,
    assignment_id: integer,
    criteria_id: integer,
    criterion: Criteria Resource,
    user_id: integer,
    user: Shortened User Resource,
    answer1_id: integer,
    answer1: Answer Resource,
    answer2_id: integer,
    answer2: Answer Resource,
    winner_id: integer,
    content: string,
    created: datetime
}
```

#### API Calls
##### GET /api/courses/{course_id}/assignment/{assignment_id}/comparisons

Get the next or current comparison set (if incomplete) for current user for the assignment

##### POST /api/courses/{course_id}/assignment/{assignment_id}/comparisons