# User Authentication System

## 1. Project overview
This project implements a secure user authentication system. Users can register, log in, log out, and access a protected dashboard only after successful authentication. It also includes an administrator-only route for role-based access control.

## 2. Technologies used
- Frontend: HTML, CSS and JavaScript
- Backend: Node.js and Express.js
- Database: SQLite
- Password hashing: bcryptjs
- Session management: express-session with SQLite session storage
- Security: Helmet, rate limiting, HTTP-only session cookie

## 3. Main features
1. User registration with name, email and password.
2. Password hashing before database storage.
3. Login using email and password.
4. Session creation after successful login.
5. Protected dashboard route.
6. Logout and session destruction.
7. Role-based access control (user/admin).
8. Administrator-only user-list API.

New registrations are always assigned the `user` role. This prevents a visitor from granting themselves administrator privileges.

## 4. Requirements
Install Node.js (LTS version) and npm. Internet access is required for the initial dependency installation.

## 5. Installation and execution

### Windows (PowerShell) / macOS / Linux
1. Extract `program.zip`.
2. Open a terminal in the extracted `user-authentication-project` folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Create your environment file by copying `.env.example` to `.env`.

   Windows PowerShell:
   ```powershell
   Copy-Item .env.example .env
   ```

   macOS / Linux:
   ```bash
   cp .env.example .env
   ```

5. Open `.env` and replace `SESSION_SECRET` with a long, random secret (at least 32 characters). Keep this value private.
6. Start the server:

   ```bash
   npm start
   ```

7. Open `http://localhost:3000` in your browser.

The SQLite database and session database are created automatically in the `database` folder.

## 6. Create an administrator account
Run this command from the project folder:

```bash
npm run create-admin -- "Project Admin" admin@example.com "StrongPassword123!"
```

Use your own email and a strong password. The command creates an administrator account directly; public registration cannot create admin accounts.

After logging in as an administrator, the admin-only API is available at:

```text
GET http://localhost:3000/api/admin/users
```

A normal user receives HTTP 403 from this route.

## 7. Important API routes

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/api/register` | Create a user account | Public |
| POST | `/api/login` | Authenticate a user | Public |
| POST | `/api/logout` | End the current session | Logged-in session |
| GET | `/api/me` | Check current login session | Public |
| GET | `/api/dashboard` | Access protected dashboard data | Authenticated |
| GET | `/api/admin/users` | List registered users | Admin only |

## 8. Security measures
- Passwords are hashed with bcrypt (12 salt rounds); plain-text passwords are not stored.
- SQL statements use parameterized queries.
- Session IDs are regenerated after successful login.
- Session cookies use `HttpOnly` and `SameSite=Lax`; `Secure` is enabled in production.
- Authentication endpoints are rate-limited.
- Helmet sets common HTTP security headers.
- The server validates registration input.
- Admin role assignment is not available through public registration.

## 9. Production notes
This is a learning/demo project. Before public deployment, use HTTPS, a strong secret stored in your hosting provider's secret manager, review CSRF protections for the deployment architecture, configure trusted proxy settings correctly, and add email verification/password reset if required. Do not use the development configuration as-is for a production service.
