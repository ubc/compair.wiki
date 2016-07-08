#### User Resources
##### Limited Access
```
{
    id: integer,
    displayname: string,
    avatar: string,
    last_online: datetime,
    created: datetime
}
```
##### Full Access
```
{
    id: integer,
    system_role: string,
    displayname: string,
    username: string,
    student_number: string,
    firstname: string,
    lastname: string,
    fullname: string,
    email: string,
    avatar: string,
    last_online: datetime,
    modified: datetime,
    created: datetime
}
```

#### API Calls
| Method | HTTP request | Description |
| --- | --- | --- |
| get | /api/users[?search={name}] | Paginated list all users. Optionally searchable by first/last name |
| post | /api/users | Create a user |
| get | /api/users/{user_id} | Get user |
| post | /api/users/{user_id} | Update user |
| post | /api/password | Update current user's password |
| get | /api/users/{user_id}/courses | List all courses for user |
| get | /api/users/{user_id}/edit | Check if current user has edit permissions for user |