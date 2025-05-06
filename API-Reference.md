# API Reference
## authentication
| endpoint | method | desc | body | auth |
|-------------------|--------|--------------------------|------------------------------|------|
| /auth/register | POST | register new user | {username,email,password} | no |
| /auth/login | POST | login & set JWT cookie | {username/email,password} | no |
| /auth/logout | POST | clear auth cookie | none | no |
## users
- GET `/api/me`
- GET `/api/users/:id`
- POST `/api/users/friends` {username}
## groups
- POST `/api/groups` {name,description,memberIds[]}
- GET/PUT `/api/groups/:id`
- GET `/api/users/me/groups`
## items
- POST GET/PUT DELETE `/api/groups/:groupId/items`
## payments
- POST GET `/api/groups/:groupId/payments`
## status codes
- `200` ok, `201` created, `400` bad req, `401` unauth, `404` not found, `500` server err

