# Day 3 — The Database (MongoDB & Data Models)

> **Aim of today:** Understand where all the data lives, and the main "tables" (models) in our project.

## What you'll learn today
- What a **database** is and why we use **MongoDB**.
- **Collections** vs **documents** (MongoDB words for tables vs rows).
- What **Mongoose** and a **schema** are.
- The main **data models** in Kamiyab Kisaan and how they connect.

---

## 1. What is a database?

A **database** is a place that stores data permanently and safely. Even if the server restarts, the data stays.
We use **MongoDB**, a **NoSQL** database that stores data as flexible **documents** (which look like JSON).

> **Analogy:** A big filing cabinet 🗄️. Each **drawer** is a *collection* (e.g. "Products"), and each **file**
> inside is a *document* (one product).

| SQL word | MongoDB word | In our project |
|----------|--------------|----------------|
| Table | **Collection** | `users`, `products`, `orders` … |
| Row | **Document** | one user, one product, one order |
| Column | **Field** | `name`, `price`, `stock` … |

---

## 2. Mongoose & Schemas

We don't talk to MongoDB directly — we use **Mongoose**, a helper library that:
- Defines a **schema** (the shape/rules of a document), and
- Gives easy functions like `find()`, `create()`, `save()`.

Example schema (simplified Product):

```js
const productSchema = new mongoose.Schema({
  name:    { type: String, required: true },
  price:   { type: Number, required: true },
  stock:   { type: Number, default: 0 },
  status:  { type: String, enum: ["pending", "approved", "rejected"], default: "pending" },
  farmer_id: { type: mongoose.Schema.Types.ObjectId, ref: "User" }, // who owns it
});
```

- `required: true` → must be provided.
- `enum` → only allowed values.
- `ref: "User"` → this field **links** to a User document (a relationship).

---

## 3. The main models in Kamiyab Kisaan

| Model | Stores | Key fields |
|-------|--------|-----------|
| **User** | Everyone (buyer/seller/admin) | `name, email, password, role, phone, location` |
| **Product** | Items for sale | `name, price, stock, status(approval), farmer_id, images` |
| **Order** | Purchases | `buyer, items[], totalAmount, status, paymentMethod, paymentStatus` |
| **Return** | Return requests | `order, buyer, seller, product, reason, status, refundAmount` |
| **Scheme** | Govt schemes | `title, category, provinces[], amount, deadline, applyUrl` |
| **Notification** | In-app alerts | `user, title, message, type, isRead` |
| **PlatformSettings** | Rules (one document) | `returnPolicy{windowDays…}, lateFee{…}` |
| Others | Cart, Wishlist, Review, Conversation, Message, Category, FAQ, Translation | — |

> One **User** model holds all roles, separated by a `role` field (`buyer` / `seller` / `admin`). This is
> called a **role-discriminated** collection.

---

## 4. How models connect (relationships)

Documents point to each other using **ObjectId references** (`ref`). Example:

```
User (a seller)  ◀── farmer_id ── Product
User (a buyer)   ◀── buyer ────── Order ── items[] ── Product
Order            ◀── order ─────── Return ── buyer / seller / product
```

So from an **Order** we can find the buyer, each product, and the seller of each item. This is how the app
shows "Order #989 by Zeeshan, 6 items, seller Fahad".

---

## 5. A special case — the multi-seller Order

In our project, one order can contain products from **different sellers**. So an `Order` has an `items[]` list,
and **each item** has its own `farmer_id` and its own `status` (pending → confirmed → shipped → delivered).
This lets each seller handle only their part of the order.

```
Order #989
 ├─ item: Wheat  (seller A)  status: shipped
 ├─ item: Corn   (seller A)  status: pending
 └─ item: Eggs   (seller B)  status: delivered
```

---

## Key terms
- **MongoDB** — our NoSQL database.
- **Collection / Document / Field** — table / row / column.
- **Mongoose** — the library we use to talk to MongoDB.
- **Schema** — the shape & rules of a document.
- **ObjectId / ref** — how one document links to another.
- **Enum** — a fixed list of allowed values.

---

## 🎤 Viva Questions

**Q1. Which database do you use and what type is it?**
A. MongoDB — a NoSQL document database that stores data as JSON-like documents.

**Q2. What is Mongoose?**
A. A library that lets us define schemas and easily read/write MongoDB from Node.js.

**Q3. What is a schema?**
A. The defined shape and rules of a document — its fields, types, required values, and allowed values.

**Q4. How are users of different roles stored?**
A. In a single `User` collection with a `role` field (buyer / seller / admin) — a role-discriminated model.

**Q5. How does your Order support multiple sellers?**
A. The order has an `items[]` array, and each item carries its own `farmer_id` and `status`, so each seller
manages only their items.

---
➡️ **Next:** Day 4 — the **Backend Part 1**: Node.js, Express, and how the server code is organised.
