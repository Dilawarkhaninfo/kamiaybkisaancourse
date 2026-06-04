# Day 10 — Web Admin Panel Part 1 (Next.js, React & TypeScript)

> **Aim of today:** Understand the admin website: its tools, structure, and how it is kept admin-only.

## What you'll learn today
- What **Next.js**, **React**, and **TypeScript** are.
- How the admin site is **organised** (App Router & route groups).
- How the site is **protected** (admin-only).
- How it **talks to the backend** (Axios + services).

---

## 1. The tools

| Tool | In simple words |
|------|-----------------|
| **React** | Build the UI from components (same idea as the mobile app) |
| **Next.js** | A framework on top of React for building full websites (routing, pages, layouts) |
| **TypeScript** | JavaScript + types — catches mistakes before running (e.g. wrong field name) |
| **Tailwind CSS** | Styling with small utility classes directly in the markup |
| **Radix UI / shadcn** | Ready-made accessible components (dialogs, dropdowns) |
| **Recharts** | Charts & graphs for the dashboard |
| **Axios** | Library to call the backend API |

> The admin panel is a **website** opened in a browser — different from the mobile app, but it talks to the
> **same backend**.

---

## 2. The App Router & folder structure

Next.js (App Router) turns **folders into pages**. Each folder with a `page.tsx` becomes a URL:

```
src/app/
  ├─ login/page.tsx          → /login
  └─ (admin)/                ← a "route group" (brackets = not in the URL)
      ├─ layout.tsx          ← shared layout + the auth guard
      └─ admin/
          ├─ page.tsx        → /admin           (Dashboard)
          ├─ products/       → /admin/products
          ├─ orders/         → /admin/orders  (+ [id] detail page)
          ├─ disputes/       → /admin/disputes
          ├─ returns/        → /admin/returns
          ├─ schemes/        → /admin/schemes
          ├─ users/, moderation/, weather/, analytics/, settings/
```

The `(admin)` brackets make a **route group**: it shares one layout (sidebar + topbar + guard) without adding
`(admin)` to the URL.

---

## 3. How the site is protected (admin-only)

There is no public sign-up here. The flow:
1. Admin logs in at `/login` (email + password). The backend returns a **JWT**; it's saved in the browser's
   **localStorage**.
2. The `(admin)/layout.tsx` runs on every admin page: it calls `getProfile()` and checks `role === "admin"`.
3. If not an admin (or not logged in) → it **redirects to /login**.

```
Open /admin ──▶ layout checks profile ──▶ admin? ──▶ show page
                                          └─ no ──▶ redirect to /login
```

---

## 4. Talking to the backend (Axios + services)

The admin site uses **Axios** with one configured instance (`services/api.ts`) that automatically attaches the
**token** from localStorage. Components never call Axios directly — they use **service files**:

```ts
// services/returns.service.ts
export const getAllReturns = async (status?) => {
  const { data } = await api.get(`/returns${status ? `?status=${status}` : ""}`);
  return data;
};
```

Same idea as the mobile app's services — clean and reusable.

---

## 5. How a page loads data

A typical admin page pattern:

```
useState (loading) ──▶ useEffect runs on load ──▶ call service (fetch) ──▶ show data
                                                  └─ on error ──▶ toast message
```

Some pages **auto-refresh** every few seconds (e.g. orders ~15s) so the admin sees fresh data.

---

## Key terms
- **Next.js** — React framework for websites (App Router turns folders into pages).
- **TypeScript** — typed JavaScript that catches errors early.
- **Route group** — `(name)` folder that shares a layout without changing the URL.
- **Auth guard** — code that blocks non-admins.
- **localStorage** — browser storage for the token.
- **Service file** — wraps Axios calls to the backend.

---

## 🎤 Viva Questions

**Q1. What is the admin panel built with?**
A. Next.js (React) with TypeScript, Tailwind CSS, Radix/shadcn components, Recharts, and Axios for API calls.

**Q2. How does Next.js routing work here?**
A. App Router — each folder with a `page.tsx` becomes a URL; `(admin)` is a route group that shares a layout.

**Q3. How is the admin panel kept admin-only?**
A. After login a JWT is stored in localStorage; the `(admin)` layout checks the profile's role is "admin" and
redirects to /login otherwise.

**Q4. Why use TypeScript?**
A. It adds types to JavaScript, catching mistakes (like a wrong field name) before the code runs.

**Q5. How does the admin site call the backend?**
A. Through an Axios instance that attaches the token, wrapped by per-feature service files.

---
➡️ **Next:** Day 11 — **Web Admin Part 2**: the admin features in detail.
