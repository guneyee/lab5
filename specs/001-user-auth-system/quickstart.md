# Quickstart: User Authentication System

## Prerequisites
- Node.js 20+
- PostgreSQL 15+
- npm 10+

## Environment
Create `.env`:

```env
PORT=3000
DATABASE_URL=postgres://user:password@localhost:5432/authdb
JWT_ACCESS_SECRET=replace_me_access
JWT_REFRESH_SECRET=replace_me_refresh
JWT_ACCESS_TTL=15m
SESSION_TTL_HOURS=24
RESET_TOKEN_TTL_MINUTES=60
BCRYPT_ROUNDS=12
```

## Install and Run
```bash
npm install
npm run db:migrate
npm run dev
```

## Core API Checks
### 1. Register
```bash
curl -X POST http://localhost:3000/auth/register \\
  -H "Content-Type: application/json" \\
  -d '{"email":"user@example.com","password":"StrongPass!234"}'
```

### 2. Login
```bash
curl -X POST http://localhost:3000/auth/login \\
  -H "Content-Type: application/json" \\
  -d '{"email":"user@example.com","password":"StrongPass!234"}'
```

### 3. Refresh (token rotation expected)
```bash
curl -X POST http://localhost:3000/auth/refresh \\
  -H "Content-Type: application/json" \\
  -d '{"refreshToken":"<refresh-token>"}'
```

### 4. Password reset request
```bash
curl -X POST http://localhost:3000/auth/password-reset/request \\
  -H "Content-Type: application/json" \\
  -d '{"email":"user@example.com"}'
```

### 5. Password reset confirm
```bash
curl -X POST http://localhost:3000/auth/password-reset/confirm \\
  -H "Content-Type: application/json" \\
  -d '{"token":"<reset-token>","newPassword":"NewStrongPass!567"}'
```

## Testing
```bash
npm test
npm run test:unit
npm run test:integration
npm run test:coverage
```

## Expected Verification Points
- Access tokens expire after short TTL, refresh rotates token each call.
- Session hard-expiry enforced at 24 hours from login.
- Password reset token expires in 60 minutes.
- Login and reset request responses are anti-enumeration generic.
- Coverage report shows >=80% on business-logic modules.
