# Day 2 — How the Web Works (Client, Server, API, JSON)

> **Aim of today:** Understand the basic "rules of the web" so that the backend days feel easy.

## What you'll learn today
- Client vs Server (who asks, who answers).
- What an **API** and an **endpoint** are.
- **HTTP methods** (GET, POST, PUT, PATCH, DELETE) and **status codes**.
- **JSON** — the language data travels in.
- What a **request** and a **response** look like in our project.

---

## 1. Client and Server

- **Client** = asks for something. In our project: the **mobile app** and the **admin website**.
- **Server** = answers. In our project: the **backend** running at
  `https://kamiyab-kisaan-backend.vercel.app/api`.

Every time you tap "View Products", the app sends a small letter (a **request**) to the server, and the
server sends a reply (a **response**).

---

## 2. API and Endpoints

An **API** is a menu of things the server can do. Each item on the menu is an **endpoint** — a web address
plus a method. Examples from our project:

| Endpoint | Meaning |
|----------|---------|
| `GET /api/products` | Get the list of products |
| `POST /api/orders` | Place a new order |
| `GET /api/returns/my` | Get my return requests |
| `POST /api/schemes/:id/notify` | Send a scheme notification to users |

The `:id` part is a **placeholder** — you put a real id there, e.g. `/api/schemes/123/notify`.

---

## 3. HTTP Methods (the verbs)

The **method** says *what kind* of action you want:

| Method | Means | Example |
|--------|-------|---------|
| **GET** | Read / fetch | Get products |
| **POST** | Create something new | Place an order |
| **PUT** | Replace/update fully | Update settings |
| **PATCH** | Update a small part | Verify a payment slip |
| **DELETE** | Remove | Delete a scheme |

> **Analogy:** A library 📚 — GET = read a book, POST = add a new book, PATCH = fix one page, DELETE = throw a book away.

---

## 4. Status codes (the answer's mood)

Every response comes with a **number** that says how it went:

| Code | Meaning | When |
|------|---------|------|
| **200** | OK | It worked |
| **201** | Created | New thing made (e.g. order placed) |
| **400** | Bad request | You sent something wrong |
| **401** | Unauthorized | You're not logged in |
| **403** | Forbidden | Logged in, but not allowed (e.g. buyer trying admin action) |
| **404** | Not found | That thing doesn't exist |
| **409** | Conflict | Clash (e.g. a return already exists for this item) |
| **500** | Server error | Something broke on the server |

---

## 5. JSON — how data is written

**JSON** (JavaScript Object Notation) is just **labelled data** in text. It uses `{ }` for objects and `[ ]`
for lists. Example product:

```json
{
  "name": "Fresh Wheat",
  "price": 1200,
  "stock": 50,
  "category": "Grains",
  "images": ["https://res.cloudinary.com/.../wheat.jpg"]
}
```

Both the request body (what you send) and the response (what you get back) are usually JSON.

---

## 6. A real request & response in our project

**Buyer places an order** — the app sends:

```
POST /api/orders          (with the login token in the header)
Body (JSON): { shippingAddress: {...}, paymentMethod: "online", deliverySlot: {...} }
```

**Backend answers:**

```json
201 Created
{ "success": true, "order": { "_id": "989fd666", "status": "pending", "totalAmount": 22370 } }
```

The app reads `success: true` and shows "Order placed!".

```
App ──POST /api/orders──▶ Backend ──save──▶ Database
App ◀── 201 { order } ─── Backend ◀── ok ── Database
```

---

## Key terms
- **Request** — the message a client sends to ask for something.
- **Response** — the server's reply.
- **Endpoint** — one address+method on the API.
- **Header** — extra info sent with a request (e.g. the login token).
- **Body** — the JSON data sent with POST/PUT/PATCH.
- **Status code** — the number that says how the request went.

---

## 🎤 Viva Questions

**Q1. What is the difference between a client and a server?**
A. The client asks (mobile app, admin site); the server answers (our backend).

**Q2. What is an API endpoint? Give an example.**
A. A single address + method the server offers, e.g. `GET /api/products` to fetch products.

**Q3. What is the difference between GET and POST?**
A. GET reads data; POST creates new data.

**Q4. What does status code 401 vs 403 mean?**
A. 401 = not logged in; 403 = logged in but not allowed to do that action.

**Q5. What format does your data travel in, and why?**
A. JSON — it is simple, human-readable text that both JavaScript front-ends and the Node backend understand easily.

---
➡️ **Next:** Day 3 — the **Database**: where all this data is actually stored.
