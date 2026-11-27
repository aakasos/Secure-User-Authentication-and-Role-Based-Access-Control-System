# Output Result – User Authentication System

This file records the expected application output and test cases for the project. These are expected results based on the implemented routes; run the project to capture actual screenshots for your submission.

## 1. Application home page
When the server is running and the browser opens `http://localhost:3000`, the page displays:
- Secure Account Portal heading
- Create account form (Name, Email, Password)
- Log in form (Email, Password)

## 2. Registration result
**Input:** Name = Test User, Email = test@example.com, Password = TestPass123!

**Expected response:**
```json
{
  "message": "Registration successful. You can now log in."
}
```
The new account is saved in the SQLite database. The password is stored as a bcrypt hash, not as plain text.

## 3. Login result
**Input:** Email = test@example.com, Password = TestPass123!

**Expected response:**
```json
{
  "message": "Login successful.",
  "user": {
    "id": 1,
    "name": "Test User",
    "email": "test@example.com",
    "role": "user"
  }
}
```
The browser displays the dashboard welcome message and account role. The exact user ID depends on the database.

## 4. Protected route result
**Test:** Open `GET /api/dashboard` after logging in.

**Expected result:** HTTP 200 with a welcome message and `protected: true`.

**Test:** Open `GET /api/dashboard` without logging in.

**Expected response (HTTP 401):**
```json
{
  "error": "Please log in to access this resource."
}
```

## 5. Invalid login result
**Input:** Correct email with an incorrect password.

**Expected response (HTTP 401):**
```json
{
  "error": "Invalid email or password."
}
```

## 6. Duplicate registration result
**Input:** Register again using an email that already exists.

**Expected response (HTTP 409):**
```json
{
  "error": "An account with this email already exists."
}
```

## 7. Logout result
**Test:** Click the Log out button.

**Expected response:**
```json
{
  "message": "Logged out successfully."
}
```
The session is destroyed and the registration/login forms are displayed again.

## 8. Role-based access result
- A normal user requesting `GET /api/admin/users` receives HTTP 403.
- An administrator created using the `create-admin` command can access the route and receive the user list.

## 9. Test summary

| Test case | Expected result |
|---|---|
| Open application | Registration and login forms appear |
| Register valid details | Account created |
| Register duplicate email | Rejected with HTTP 409 |
| Login with valid details | Dashboard appears |
| Login with invalid details | Rejected with HTTP 401 |
| Access dashboard without login | Rejected with HTTP 401 |
| Logout | Session destroyed |
| Normal user opens admin route | Rejected with HTTP 403 |
| Admin opens admin route | User list returned |

**Note:** These are expected outputs, not screenshots or claims of a completed live test run. Start the application and perform the tests to obtain your actual execution screenshots.
