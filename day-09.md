# Day 9 — Mobile App Part 3 (Seller Side & Extra Features)

> **Aim of today:** Understand the seller's side of the app and the special features (maps, languages, charts, real-time).

## What you'll learn today
- The **seller journey** (list → receive → ship → earn).
- Seller-only features: **Analytics**, **Returns**, **Govt Schemes**, **Weather**.
- **Maps** (live tracking & location).
- **Languages / RTL** (i18n).
- **Real-time chat**.

---

## 1. The seller journey 🧑‍🌾

```
Dashboard (stats)  ──▶  Add Product (with images)  ──▶  Product waits for admin approval
        │
        ▼
Receive Order  ──▶  Confirm  ──▶  Ship (optional live tracking)  ──▶  Delivered
        │
        ▼
See Earnings · See Returns on my products · Download Invoice
```

The seller **Dashboard** (Home) shows live stats: active orders, total products, pending orders, low stock,
featured, total views — plus quick actions (Add Product, Orders, Returns, Analytics, Weather, Schemes).

---

## 2. Managing products & orders

- **Add Product** — pick images, set price/stock/category. The product starts as **pending** and only appears
  publicly after the **admin approves** it (Day 11).
- **Orders** — the seller sees orders containing *their* items, and updates each item's status
  (confirm → ship → deliver).

---

## 3. Seller-only features

| Feature | What it does |
|---------|--------------|
| **Analytics** | Charts of sales & performance (using `react-native-chart-kit`) |
| **Returns** | View returns buyers raised on the seller's products, with reasons & refund |
| **Govt Schemes** | Browse subsidies/loans relevant to farmers |
| **Weather** | Weather + crop advisories (OpenWeather) |
| **Route Optimization / Voice** | Helper tools for delivery & accessibility |

> A red **badge** appears (Orders tab, dashboard, header menu, profile) when there are pending returns —
> so the seller never misses one.

---

## 4. Maps

We use **react-native-maps**. Used for:
- **Live order tracking** — the buyer sees the courier move on a map (updated via Socket.IO).
- **Location picker** — sellers set their delivery area; buyers find nearby products.

---

## 5. Languages (i18n) and RTL

The app supports **multiple languages** (English, Urdu, Punjabi). The text comes from the backend
(**TranslationContext**). For Urdu, the layout flips to **Right-to-Left (RTL)** automatically using
`I18nManager`. This makes the app friendly for local farmers.

---

## 6. Real-time chat

Buyers and sellers can chat about an order. Using **Socket.IO**:
- messages appear instantly (`newMessage`),
- you can see typing indicators and online status,
- if the other person is offline, a **notification** is saved so they see it later.

---

## Key terms
- **Seller dashboard** — the seller's home with stats & quick actions.
- **Product approval** — admin must approve before a product is public.
- **i18n / RTL** — multiple languages; right-to-left for Urdu.
- **react-native-maps** — the map library for tracking & location.

---

## 🎤 Viva Questions

**Q1. Describe the seller journey.**
A. Add a product (waits for admin approval) → receive orders → confirm → ship (optional live tracking) →
delivered → see earnings and any returns.

**Q2. Can a seller's product appear immediately?**
A. No — it starts as "pending" and only shows publicly after the admin approves it.

**Q3. What seller-only features does the app have?**
A. Analytics charts, returns on their products, government schemes, weather advisories, route/voice tools.

**Q4. How are multiple languages handled?**
A. Translation strings come from the backend via TranslationContext; Urdu switches the layout to RTL.

**Q5. How does live order tracking work?**
A. The seller/courier location updates over Socket.IO and is drawn on a map (react-native-maps) for the buyer.

---
➡️ **Next:** Day 10 — the **Web Admin Panel Part 1**: Next.js, React & TypeScript.
