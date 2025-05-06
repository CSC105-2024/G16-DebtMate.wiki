# Authentication
## jwt implementation
- using `jsonwebtoken`
- secret + expiresIn from env
## auth flow
1. register → hash pw (bcrypt) → generate JWT → set cookie
2. login → validate → generate JWT → set cookie
3. each protected route checks token via `authMiddleware`
4. logout → clear cookie
## middleware
```ts
export const authMiddleware = async (c,next) => {
const token = c.req.cookie('auth_token')
if (!token) return c.json({message:'auth required'},401)
try {
const decoded = jwt.verify(token,JWT_SECRET)
// load user
c.set('user',user)
return next()
} catch {
return c.json({message:'invalid/expired'},401)
}
}
