# Troubleshooting
## common errors
- `JWT expired` → check system clock & token age
- `DB connection refused` → verify DATABASE_URL & Docker
## debug tips
- use `console.log` + Postman
- check Prisma Studio: `npx prisma studio`
## env issues
- ensure `.env` is in `/backend`
- run `npm run db:setup` after env changes
## FAQ
- **Q:** How to reset DB?
**A:** `npm run db:reset`
- **Q:** Switching to PG?
**A:** see Database page
