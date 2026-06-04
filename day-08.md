# Day 8 — Mobile App Part 2 (State, API & the Buyer Journey)

> **Aim of today:** Understand how the app remembers things, how it talks to the backend, and the full buyer flow.

## What you'll learn today
- **State management** with the **Context API**.
- The **API layer** (how the app calls the backend).
- **AsyncStorage** (saving data on the phone).
- The complete **buyer journey** from browsing to returning.

---

## 1. State management — Context API

Some data is needed by **many screens** — like the cart count, unread chat count, or chosen language.
Instead of passing it screen-to-screen, we put it in a **Context** (a shared box any screen can read).

Our app wraps everything in these providers:

| Context | Holds | Used for |
|---------|-------|----------|
| **CartContext** | cart items & count | the cart badge, add/remove |
| **WishlistContext** | saved products | wishlist heart |
| **NotificationContext** | unread count | the bell badge |
| **ChatContext** | unread messages, socket | chat badge, real-time |
| **TranslationContext** | language & text | English / Urdu / Punjabi (with RTL) |
| **LocationContext** | user location | nearby products, delivery |

> **Analogy:** A **shared noticeboard** 📌 in the building — any room can read/update it without passing notes around.

---

## 2. The API layer — talking to the backend

All network calls go through one helper, `apiRequest()` in `src/services/api.ts`:

```ts
apiRequest(endpoint, method = "GET", body?, token?, isMultipart?)
```

It automatically:
- adds the **base URL** (`...vercel.app/api`),
- attaches the **login token** in the header,
- sends/receives **JSON**, and
- times out after 30 seconds.

On top of it sit **domain services** — one file per feature, e.g. `orders.ts`, `product.ts`, `returns.ts`,
`schemes.ts`. Screens call these (not raw fetch), keeping code clean:

```ts
// returns.ts
export const getMyReturns = () => apiRequest("/returns/my", "GET", undefined, token);
```

---

## 3. AsyncStorage — memory on the phone

**AsyncStorage** stores small bits of data on the device so they survive app restarts: the **login token**,
the **role**, and the **language**. On launch the app reads the token to decide login vs dashboard.

---

## 4. The complete buyer journey 🛒

```
Home / Products  ──▶  Product Detail  ──▶  Add to Cart  ──▶  Cart
      │                                                        │
      ▼                                                        ▼
   Search / Nearby                                         Checkout (address + delivery slot)
                                                              │
                                                              ▼
                                                    Payment (COD or upload slip)
                                                              │
                                                              ▼
                                                    Order placed → Orders list
                                                              │
                            ┌─────────────────────────────────┼────────────────────────┐
                            ▼                                   ▼                        ▼
                     Order Detail                        Order Tracking            Download Invoice
                     (View / Chat seller)                (live map)                (PDF)
                            │
                            ▼  (after delivery)
                     Request a Return  ──▶  My Returns (track status & refund)
```

Each step calls the matching backend endpoint we learned earlier (`/products`, `/cart`, `/checkout`, `/orders`,
`/returns`).

---

## 5. Extra buyer features

- **Wishlist** — save products, get notified on sale / back-in-stock.
- **Nearby products** — uses the phone's location to find close sellers.
- **Reviews** — rate & review delivered products.
- **Chat** — message the seller about an order (real-time).
- **Invoice** — download a PDF bill from the order (list or detail).

---

## Key terms
- **Context API** — React's built-in way to share state across screens.
- **Provider** — wraps the app and supplies a context's data.
- **API layer / service** — the code that calls the backend.
- **AsyncStorage** — small permanent storage on the device.

---

## 🎤 Viva Questions

**Q1. How do you manage shared state in the app?**
A. With React's Context API — providers like CartContext, NotificationContext, ChatContext share data across screens.

**Q2. How does the app call the backend?**
A. Through a central `apiRequest` helper that adds the base URL, attaches the JWT token, and sends/receives JSON;
feature-specific service files wrap it.

**Q3. What is stored in AsyncStorage and why?**
A. The login token, role, and language — so they persist between app launches.

**Q4. Describe the buyer journey.**
A. Browse products → product detail → cart → checkout (address & slot) → payment (COD/slip) → order placed →
track / chat → after delivery, return or review.

**Q5. Why not call fetch directly in every screen?**
A. The central helper avoids repeating the URL/token/JSON logic and keeps screens clean and consistent.

---
➡️ **Next:** Day 9 — **Mobile App Part 3**: the seller side & extra features.
