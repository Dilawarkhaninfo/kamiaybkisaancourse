# Day 4 — Backend Part 1 (Node.js, Express & Structure)

> **Aim of today:** Understand the backend server: the tools it uses and how its code is organised.

## What you'll learn today
- What **Node.js** and **Express** are.
- The **request journey**: route → middleware → controller → model → database.
- How our backend code is **organised** (feature-modular structure).
- What **middleware** is.

---

## 1. Node.js and Express

- **Node.js** lets us run **JavaScript on the server** (not just in the browser). So one language (JS) is used
  everywhere — backend, mobile, web.
- **Express** is a small framework on top of Node that makes it easy to define **routes** (endpoints) and handle
  requests.

```js
import express from "express";
const app = express();
app.get("/api/products", (req, res) => res.json({ products: [...] }));
app.listen(5000); // server now waits for requests on port 5000
```

---

## 2. The request journey (very important)

When a request arrives, it passes through several steps:

```
Request ──▶ Route ──▶ Middleware ──▶ Controller ──▶ Model ──▶ Database
                       (checks)        (logic)      (data)
Response ◀───────────────────────────────┘
```

- **Route** — matches the URL + method (e.g. `POST /api/orders`).
- **Middleware** — runs *before* the controller to check things (logged in? valid data?).
- **Controller** — the function that does the actual work and sends a response.
- **Model** — reads/writes the database (Mongoose).

---

## 3. How our backend is organised (feature-modular)

Instead of throwing all controllers in one folder, each **feature** has its own folder under `src/modules/`.
Each folder bundles everything that feature needs:

```
src/modules/orders/
  ├─ order.model.js        ← the data shape (schema)
  ├─ order.controller.js   ← the logic (place order, cancel, refund…)
  ├─ order.routes.js       ← the endpoints (URLs)
  ├─ order.service.js      ← extra business logic (where needed)
  └─ order.validation.js   ← rules to check incoming data
```

There are ~17 such feature folders: `auth`, `users`, `products`, `orders`, `cart`, `checkout`, `returns`,
`schemes`, `notifications`, `chat`, `reviews`, `admin`, `settings`, `geolocation`, `weather`, `moderation`, `faq`.

> **Why this is good:** Each feature is self-contained and easy to find. To change "returns", you only open the
> `returns` folder.

Supporting folders:
- `config/` — database connection, Cloudinary, mailer, Socket.IO, Passport (OAuth).
- `middlewares/` — auth check, error handler, file upload, rate limiting.
- `utils/` — small helpers (generate token, logger, send email).

---

## 4. The app's starting point

- `index.js` — starts the HTTP server, connects to MongoDB, attaches Socket.IO.
- `app.js` — sets up Express: security headers, JSON parsing, then mounts all the route groups like
  `/api/auth`, `/api/products`, `/api/orders`, `/api/returns`, `/api/schemes`, `/api/admin`…

```js
app.use("/api/products", productRoutes);
app.use("/api/orders",   orderRoutes);
app.use("/api/returns",  returnRoutes);
// ...one line per feature
```

---

## 5. What is middleware? (with a real example)

**Middleware** is a function that runs *between* the request and the controller. Example: only logged-in users
can place an order, so the route uses a `verifyToken` middleware first:

```js
router.post("/", verifyToken, placeOrder);
//                  ▲ checks login   ▲ runs only if login is OK
```

If `verifyToken` fails, it replies `401 Unauthorized` and the controller never runs.

> **Analogy:** A **security guard** 🛡️ at a door — checks your pass before letting you into the room.

---

## Key terms
- **Node.js** — runs JavaScript on the server.
- **Express** — framework to build the API easily.
- **Route** — connects a URL+method to a controller.
- **Controller** — the function that handles the request.
- **Middleware** — a checker that runs before the controller.
- **Feature-modular** — each feature has its own folder.

---

## 🎤 Viva Questions

**Q1. What is Node.js and why use it?**
A. It runs JavaScript on the server, so we use one language across backend, mobile and web.

**Q2. What is Express?**
A. A lightweight framework on Node.js to define routes/endpoints and handle requests easily.

**Q3. Describe what happens when a request arrives.**
A. It matches a route, passes through middleware (checks), reaches the controller (logic), which uses a model to
read/write MongoDB, then sends a JSON response.

**Q4. How is your backend code organised?**
A. Feature-modular: each feature (orders, returns, schemes…) has its own folder with model, controller, routes,
validation.

**Q5. What is middleware? Give an example.**
A. A function that runs before the controller, e.g. `verifyToken` checks the login token and blocks the request
with 401 if it's invalid.

---
➡️ **Next:** Day 5 — **Backend Part 2**: login & security (passwords, JWT, OTP, roles).
