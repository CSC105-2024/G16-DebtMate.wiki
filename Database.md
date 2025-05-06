
# Database

## Schema Overview

* Entities: `User`, `Group`, `Item`, `Payment`, `GroupMember`, `ItemUser`

## Entity Relationships

* `user` ↔ `user` (friends)
* `user` ↔ `group` (memberships)
* `group` → `items` → `itemUsers`
* `user` → `payments`

## Prisma Usage

* `prisma.user.create`
* `prisma.group.findMany`
* ...and other CRUDs

## SQLite Config

```prisma
datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}
```

## PostgreSQL Config (docker branch)

```bash
git checkout docker/postgres
# .env → postgresql://postgres:password@localhost:5432/debtmate?schema=public
docker-compose up -d
```

