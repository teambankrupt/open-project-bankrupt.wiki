## Admin API's for User Management

#### Search Users

All of the params are optional

```
GET /api/v1/admin/users?q=admin&role=Admin&page=0&size=10 HTTP/1.
Authorization: Bearer 53475ccd-eb68-480b-ab92-0f994628c7de
```

#### Enable/Disable a User

```
POST /api/v1/admin/users/1/access/toggle?enabled=true HTTP/1.1
Authorization: Bearer 53475ccd-eb68-480b-ab92-0f994628c7de
```

#### Get User Details

```
GET /api/v1/admin/users/{user_id} HTTP/1.1
Authorization: Bearer 53475ccd-eb68-480b-ab92-0f994628c7de
```

#### Change User Role

```
PUT /api/v1/admin/users/{user_id}/change_role?roles=1,2 HTTP/1.1
Authorization: Bearer 53475ccd-eb68-480b-ab92-0f994628c7de
```