#### Course Resources
##### Limited Access
```
{
    id: integer,
    name: string,
    description: string
}
```
##### Full Access
```
{
    id: integer,
    name: string,
    description: string,
    start_date: dateTime,
    end_date: dateTime,
    modified: dateTime,
    created: dateTime
}
```

#### API Calls

| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/courses | Paginated list all courses |
| post | /api/courses | Create a course |
| get | /api/courses/{course_id} | Get course |
| post | /api/courses/{course_id} | Update course |