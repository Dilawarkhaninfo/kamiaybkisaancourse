# Day 5 — Backend Part 2 (Login & Security)

> **Aim of today:** Understand how users log in safely and how the backend knows who you are and what you're allowed to do.

## What you'll learn today
- How **passwords** are stored safely (**bcrypt**).
- What a **JWT token** is and how login works.
- **OTP** email verification & password reset.
- **Roles** and **authorization** (who can do what).
- **Google/Facebook login** (OAuth) and **rate limiting**.

---

## 1. Passwords are never stored as plain text

If we saved passwords as-is and the database leaked, every account would be exposed. So we **hash** them with
**bcrypt** — a one-way scramble. You can check a password but never un-scramble it.

```js
// when registering
user.password = await bcrypt.hash(plainPassword, 10); // 10 = strength
// when logging in
const ok = await bcrypt.compare(typedPassword, user.password); // true / false
```

> **Analogy:** Hashing is like turning a fruit into juice 🧃 — easy to do, impossible to turn juice back into the fruit.

---

## 2. JWT — staying logged in

After a correct login, the server gives the client a **JWT** (JSON Web Token) — a signed ID card. The client
stores it and sends it with every future request in the header:

```
Authorization: Bearer <token>
```

The server checks the signature with a secret key (`JWT_SECRET`). If valid, it trusts who you are. Our tokens
expire after **7 days**.

```
Login OK ──▶ server creates JWT ──▶ client saves it
Next request ──▶ sends JWT ──▶ verifyToken checks it ──▶ allowed
```

> **Why JWT?** The server doesn't have to remember every logged-in user — the token itself proves identity.

---

## 3. OTP — email verification & password reset

When you register, the backend emails a **6-digit OTP** (one-time code) using **Nodemailer**. You type it back
to verify your email. The same idea is used to **reset a forgotten password**. Codes **expire** (e.g. 10 minutes)
so they can't be reused later.

```
Register ──▶ email a 6-digit code ──▶ user types it ──▶ account verified
```

---

## 4. Roles & Authorization (RBAC)

Logging in (**authentication**) is "who are you?". **Authorization** is "what are you allowed to do?".
Every user has a `role`: **buyer**, **seller**, or **admin**. Routes are protected by role guards:

```js
router.get("/", verifyToken, isAdmin, getAllReturns);     // admin only
router.get("/seller", verifyToken, isFarmer, getSellerReturns); // sellers only
```

If a buyer tries an admin route, the server replies **403 Forbidden**.

| Guard | Allows |
|-------|--------|
| `verifyToken` | Any logged-in user |
| `isBuyer` | Buyers |
| `isFarmer` (seller) | Sellers |
| `isAdmin` | Admins |

---

## 5. Google / Facebook login (OAuth) & rate limiting

- **OAuth** lets users log in with their Google/Facebook account instead of a password. We use **Passport**.
  If the email is new, we create a buyer account automatically and mark it verified.
- **Rate limiting** stops attackers from guessing passwords by limiting login attempts (e.g. **5 tries / 15 min**
  per IP).

---

## Key terms
- **Hashing / bcrypt** — one-way password scrambling.
- **Authentication** — proving who you are (login).
- **Authorization** — what you're allowed to do (roles).
- **JWT** — a signed token that proves your identity on each request.
- **OTP** — a one-time code sent by email.
- **OAuth** — login using Google/Facebook.
- **Rate limiting** — limiting how often an action can be tried.

---

## 🎤 Viva Questions

**Q1. How are passwords stored?**
A. Hashed with bcrypt (one-way), never as plain text. On login we use `bcrypt.compare`.

**Q2. What is a JWT and how is it used?**
A. A signed token the server issues after login; the client sends it in the `Authorization` header on every
request, and the server verifies it to know who you are.

**Q3. Difference between authentication and authorization?**
A. Authentication = who you are (login); authorization = what you can do (role checks).

**Q4. How does role-based access work in your project?**
A. Each user has a role (buyer/seller/admin). Middleware like `isAdmin`/`isFarmer` guards routes; wrong role → 403.

**Q5. What is OTP used for?**
A. Verifying a new email at registration and resetting a forgotten password, via a time-limited 6-digit code.

---
➡️ **Next:** Day 6 — **Backend Part 3**: big features, image uploads, and real-time.
