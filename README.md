# Minimal Secure API

This project implements a minimal Spring Boot API with:
- Registration: `POST /auth/register` with JSON body `{ "email":..., "password":..., "admin": true|false }`
  - Password rules enforced via validation: >=10 chars, 1 upper, 1 lower, 1 digit.
  - Passwords stored with BCrypt cost 12.
- Login: `POST /login` (form-urlencoded `username`, `password`) — creates session cookie.
  - Set-Cookie is appended with `SameSite=Strict; Secure; HttpOnly`.
- Profile: `GET /auth/me` requires session.
- Notes CRUD: `/notes` endpoints. Notes are owned by user; all access restricted to owner.
- Admin: `GET /admin/users` requires ROLE_ADMIN.
- Lockout: after 5 failed attempts user is locked for 15 minutes.
- Security headers: CSP `default-src 'self'`, HSTS, X-Content-Type-Options, Referrer-Policy.

Run:
```
mvn spring-boot:run
```
H2 console: `/h2-console` (jdbc:h2:mem:db)

Default admin: `admin@example.com` / `Adminpass1` (created on startup)

Notes:
- For production, enable HTTPS and remove H2 console and frameOptions disable.
- CSRF is disabled for simplicity for API clients; consider enabling CSRF protections for browser-based clients.
