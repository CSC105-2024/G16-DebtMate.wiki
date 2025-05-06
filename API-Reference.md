# API Reference

## Authentication
| Endpoint        | Method | Description                 | Body                            | Auth |
|-----------------|--------|-----------------------------|----------------------------------|------|
| /auth/register  | POST   | Register a new user         | { username, email, password }   | No   |
| /auth/login     | POST   | Login and set JWT cookie    | { username/email, password }    | No   |
| /auth/logout    | POST   | Logout and clear auth cookie| None                            | No   |

## Users
| Endpoint                     | Method | Description                   | Body          | Auth |
|------------------------------|--------|-------------------------------|---------------|------|
| /api/me                      | GET    | Check if user is authenticated| None          | Yes  |
| /api/users/me                | GET    | Get current user's profile    | None          | Yes  |
| /api/users/:userId/friends   | GET    | Get a user's friends list     | None          | Yes  |
| /api/users/friends/search    | GET    | Search users to add as friends| None          | Yes  |
| /api/users/friends           | POST   | Add a friend by username      | { username }  | Yes  |

## Groups
| Endpoint                                     | Method | Description                   | Body                                      | Auth |
|----------------------------------------------|--------|-------------------------------|-------------------------------------------|------|
| /api/groups                                  | POST   | Create a new group            | { name, description, memberIds[] }        | Yes  |
| /api/groups/:id                              | GET    | Get group details             | None                                      | Yes  |
| /api/groups/:id                              | PUT    | Update group info             | { name?, description?, memberIds? }       | Yes  |
| /api/groups/:id/members                      | POST   | Add a member to a group       | { userId }                                | Yes  |
| /api/groups/:id/members/:userId/paid         | PUT    | Mark a member as paid         | None                                      | Yes  |
| /api/groups/:id/members/:userId              | DELETE | Remove a member from a group  | None                                      | Yes  |
| /api/users/:userId/groups                    | GET    | Get all groups for a user     | None                                      | Yes  |
| /api/users/me/groups                         | GET    | Get groups for current user   | None                                      | Yes  |

## Items
| Endpoint                            | Method | Description               | Body                                          | Auth |
|-------------------------------------|--------|---------------------------|-----------------------------------------------|------|
| /api/groups/:groupId/items          | POST   | Add a new item            | { name, amount, paidBy, sharedWith }          | Yes  |
| /api/groups/:groupId/items          | GET    | Get all items in a group  | None                                          | Yes  |
| /api/items/:id                      | GET    | Get item details          | None                                          | Yes  |
| /api/items/:id                      | PUT    | Update an item            | { name?, amount?, paidBy?, sharedWith? }      | Yes  |
| /api/items/:id                      | DELETE | Delete an item            | None                                          | Yes  |

## Payments
| Endpoint                             | Method | Description                  | Body                                 | Auth |
|--------------------------------------|--------|------------------------------|--------------------------------------|------|
| /api/groups/:groupId/payments        | POST   | Record a new payment         | { fromUserId, toUserId, amount }     | Yes  |
| /api/groups/:groupId/payments        | GET    | Get all payments in a group  | None                                 | Yes  |

## Status Codes
- `200` OK  
- `201` Created  
- `400` Bad Request  
- `401` Unauthorized  
- `404` Not Found  
- `500` Server Error
