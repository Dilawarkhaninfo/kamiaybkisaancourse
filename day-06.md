# Day 6 — Backend Part 3 (Features, File Uploads & Real-time)

> **Aim of today:** See the backend's main features in action, plus how images and instant messages work.

## What you'll learn today
- The **order lifecycle** and **payments** (COD vs online slip).
- **Returns** and **government scheme** broadcasts.
- **Notifications**.
- **File uploads** with **Cloudinary**.
- **Real-time** features with **Socket.IO**.

---

## 1. The order lifecycle

An order moves through clear stages, controlled by the backend:

```
pending ──▶ confirmed ──▶ shipped ──▶ delivered
                 └──────────────▶ cancelled
```

- **Buyer** places the order (`POST /api/orders`) → starts as `pending`.
- **Seller** confirms & ships their items (`PATCH /api/orders/:id/items/:itemId/status`).
- On delivery, the buyer can **return** an item or **review** the product.

---

## 2. Payments — COD vs Online slip verification

Two payment methods:

| Method | How it works |
|--------|--------------|
| **COD** (cash on delivery) | `paymentStatus` stays `pending` until delivered, then becomes `paid`. |
| **Online** | Buyer uploads a **bank transfer slip** (image). Order stays `pending` until the **admin verifies** the slip. |

The admin verifies via `PATCH /api/admin/orders/:orderId/payment/verify` with action `approve` / `reject` /
`unpaid`. Approving sets `paymentStatus: paid` **and confirms the order**.

> **Important rule:** an online order is **not** "paid" just because a slip was uploaded — only the admin's
> verification makes it paid. This prevents fake payments.

---

## 3. Returns (a full feature)

- Buyer requests a return on a **delivered** item (`POST /api/returns`) within the **return window**
  (e.g. 7 days, set by the admin in **PlatformSettings**).
- The backend computes the **refund** (item price minus any restocking fee).
- **Admin** approves / rejects / completes it (`PATCH /api/returns/:id/decide`).
- **Seller** can view returns on their products (`GET /api/returns/seller`).
- A duplicate-return guard stops two open returns for the same item (`409 Conflict`).

---

## 4. Government schemes & broadcasts

- Admin creates govt schemes (subsidy / loan / emergency / input support).
- Admin can **broadcast** a scheme to users (`POST /api/schemes/:id/notify`) choosing the audience:
  **sellers**, **buyers**, or **everyone**. The backend creates a **notification** for each chosen user.

---

## 5. Notifications

The **Notification** model stores in-app alerts (order updates, refunds, payments, schemes, chat…). Endpoints let
a user fetch them, see the unread count (for the badge), and mark them read. When a chat recipient is offline, a
notification is created automatically.

---

## 6. File uploads — Cloudinary

Images (product photos, payment slips, review images) are **not** stored in our database. Instead:

```
App picks image ──▶ sends to backend (multipart) ──▶ backend uploads to Cloudinary ──▶ saves the URL
```

We use **Multer** to receive the file in memory and **Cloudinary** to host it. Only the resulting **URL** is
saved in MongoDB. This keeps the database small and serves images fast.

---

## 7. Real-time — Socket.IO

Some things must update **instantly**, without re-asking the server. **Socket.IO** keeps a live connection:

| Real-time feature | What happens |
|-------------------|--------------|
| **Chat** | A message appears instantly for the other person (`newMessage` event) |
| **Live order tracking** | The courier's location updates on the buyer's map |
| **Online status** | Shows if a user is online / last seen |

The socket connection is also secured with the **JWT token**.

---

## Key terms
- **Order lifecycle** — pending → confirmed → shipped → delivered / cancelled.
- **Slip verification** — admin confirms an online payment manually.
- **Return window** — days after delivery a return is allowed.
- **Broadcast** — sending one message to many users.
- **Cloudinary / Multer** — image hosting / receiving uploads.
- **Socket.IO** — real-time two-way connection.

---

## 🎤 Viva Questions

**Q1. What are the stages of an order?**
A. pending → confirmed → shipped → delivered, or cancelled.

**Q2. How does online payment verification work?**
A. The buyer uploads a transfer slip; the order stays pending until the admin verifies the slip, which marks it
paid and confirms the order.

**Q3. Where are images stored?**
A. On Cloudinary; only the image URL is saved in MongoDB. Multer receives the upload on the backend.

**Q4. What is Socket.IO used for?**
A. Real-time features — chat messages, live order tracking, and online status — without re-requesting.

**Q5. How does the admin send a scheme to many users?**
A. Via the broadcast endpoint that creates a notification for each user of the chosen audience (sellers/buyers/all).

---
➡️ **Next:** Day 7 — the **Mobile App Part 1**: React Native & navigation.
