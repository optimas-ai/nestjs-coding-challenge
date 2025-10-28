# Nest.js Backend Practical (90 Minutes)

**Goal:** Build a small Hackathon Projects API using **Nest.js** and **Prisma (SQLite)**.

You’ll implement a few REST endpoints that demonstrate your ability to structure modules, handle validation, manage authentication, and write clean service logic.

---

## Timeboxing (total 90 minutes)
- Buffer (10 min) - Self-QA + README
- Task 1 (25 min) - CRUD + Validation
- Task 2 (30 min) - Auth + Guarded routes
- Task 3 (25 min) - Ownership + Filtering + Pagination

## Tasks

### **Task 1 — CRUD + Validation (25 min)**

Create a `projects` module.

#### **Entity (Project):**
- `id: string (uuid)`
- `name: string (2–80 chars, required)`
- `description?: string (max 500)`
- `track: 'AI' | 'DATA' | 'WEB' (enum, required)`
- `createdAt: Date (auto)`

#### **Endpoints:**
- `POST /projects` — create (validate DTO)
- `GET /projects/:id` — read
- `DELETE /projects/:id` — delete

#### **Acceptance criteria:**
- DTOs with `class-validator`
- Global validation pipe
- Proper HTTP codes & error handling (`NotFoundException`, `BadRequestException`)
- Clean module/service/controller separation

---

### **Task 2 — Auth + Guarded Routes (30 min)**

Add `users` + `auth` modules.

#### **User:**
- `id: string (uuid)`
- `email: string (unique)`
- `passwordHash: string`

#### **Auth flow:**
- `POST /auth/register` — `{ email, password }` → creates user
- `POST /auth/login` — `{ email, password }` → returns `{ accessToken }`

#### **Guarding:**
- All `/projects/*` routes must require a valid JWT.
- Add a `@CurrentUser()` (or `@User()`) param decorator that exposes `user.id` in controllers.

#### **Acceptance criteria:**
- `Passport`, `JwtModule`, `JwtStrategy`, `AuthGuard('jwt')`
- Password hashing (`bcrypt` or Node `crypto`)
- Clear `401`/`403` responses where appropriate

---

### **Task 3 — Ownership + Filtering + Pagination (25 min)**

- A project belongs to the user who created it (`ownerId`).
- `GET /projects` returns only the caller’s projects.
- Supports query params:
  - `track` (optional) — filter by track
  - `page` (default `1`)
  - `pageSize` (default `10`, max `50`)

#### **Response shape:**
```json
{
  "data": [ /* projects */ ],
  "page": 1,
  "pageSize": 10,
  "total": 23
}
```

### Notes
- Keep .env simple (e.g., DATABASE_URL="file:./dev.db", JWT_SECRET="devsecret")
- Focus on working code and clean structure
- No frontend or extra tooling required