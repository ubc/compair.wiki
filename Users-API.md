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

##### GET /api/users[?search={name}]
Paginated list all users. Optionally searchable by first/last name
##### POST /api/users
##### GET /api/users/{user_id}
##### POST /api/users/{user_id}
##### POST /api/password
Update current user's password
##### GET /api/users/{user_id}/edit
Check if current user has edit permissions for user
##### GET /api/users/{user_id}/courses
List all courses the user is enrolled in