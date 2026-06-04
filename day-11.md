# Day 11 — Web Admin Panel Part 2 (Admin Features)

> **Aim of today:** Know every page of the admin panel and what the admin can do there.

## What you'll learn today
- The admin **Dashboard** & **Analytics**.
- **Products** approval, **Orders** + payment verification + invoice.
- **Disputes & Slips**, **Returns & Policy**, **Schemes** broadcast.
- **Users**, **Moderation**, **Weather**, **Settings**.

---

## 1. Dashboard & Analytics

The **Dashboard** (`/admin`) shows the health of the platform at a glance: KPI cards (revenue, orders, products,
users), a revenue chart, an order-status donut, a category bar chart, recent orders, and a pending-products alert.
**Analytics** (`/admin/analytics`) expands these with deeper insights. Charts use **Recharts**.

---

## 2. Products — the approval workflow

Sellers add products, but the admin is the **gatekeeper**:

```
Seller adds product (pending) ──▶ Admin reviews ──▶ Approve  ──▶ visible to buyers
                                              └──▶ Reject (with reason) ──▶ hidden
```

`/admin/products` lets the admin search, approve/reject (with a reason), and soft-delete products.

---

## 3. Orders + payment verification + invoice

- `/admin/orders` lists all orders with status & payment columns; `/admin/orders/[id]` is the full detail page.
- On an **online** order, the admin sees the **payment slip image** and can **Verify & mark paid**, **Reject**,
  or **Mark unpaid**. Verifying also **confirms the order**.
- The admin can **Download invoice (PDF)** from the order row or the detail page (logo + Kamiyab Kisaan info,
  built in the browser with **jsPDF**).

---

## 4. Disputes & Slips

`/admin/disputes` is the **Resolution Centre** with two tabs:
- **Disputes** — resolve buyer↔seller disputes with a note.
- **Payment Slips** — every online order's slip with its status; verify / reject / mark-unpaid right there.

---

## 5. Returns & Policy

`/admin/returns` has three tabs:
- **Return Requests** — approve / reject / complete buyer returns.
- **Return Policy** — set the **return window** (days), **restocking fee %**, on/off, and policy text.
- **Late Fees** — a fair late-delivery fee report (per-day, grace, cap) with waive/apply.

> These policy values are saved in **PlatformSettings** and are read by the mobile app, so the app always shows
> the current rules.

---

## 6. Schemes (with broadcast)

`/admin/schemes` manages government schemes (CRUD) and includes a **crawler** that pulls real Pakistani
agri-schemes. The admin can **"Send to all"** — choosing **sellers / buyers / everyone** — which sends an
in-app notification that opens the scheme in the app.

---

## 7. Other admin pages

| Page | What the admin does |
|------|---------------------|
| **Users** | View buyers/sellers/admins, verify, **block/unblock**, delete |
| **Moderation** | Hide / restore / delete reported reviews & chat messages |
| **Weather** | City weather + national crop advisory |
| **Categories** | Create/edit product categories |
| **Settings** | Profile, language, password, theme, notifications |

---

## Key terms
- **Approval workflow** — products need admin approval to go live.
- **Slip verification** — admin confirms online payments.
- **Resolution Centre** — the disputes + slips page.
- **PlatformSettings** — one document holding return & late-fee rules.
- **Broadcast** — sending a scheme notification to many users.
- **Moderation** — hiding/removing reported content.

---

## 🎤 Viva Questions

**Q1. What is the product approval workflow?**
A. Sellers add products as "pending"; the admin approves (then visible) or rejects with a reason (then hidden).

**Q2. What can the admin do about online payments?**
A. View the uploaded slip and verify (mark paid + confirm order), reject, or mark unpaid — from the order page or
the disputes "Payment Slips" tab.

**Q3. Where does the admin set the return policy?**
A. On `/admin/returns` → Return Policy tab; it saves to PlatformSettings, which the app reads.

**Q4. How does the admin send a government scheme to users?**
A. On `/admin/schemes`, "Send to all" with a chosen audience (sellers/buyers/everyone) creates in-app notifications.

**Q5. How are invoices generated?**
A. In the browser with jsPDF, embedding the logo and company info; downloadable from the order list or detail page.

---
➡️ **Next:** Day 12 — **Putting It Together**: one order, end to end across all three parts.
