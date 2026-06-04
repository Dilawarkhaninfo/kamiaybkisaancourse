# Day 14 — Viva Day (Recap, Q&A Bank, Glossary & Demo Tips)

> **Aim of today:** Pull everything together, rehearse a big question bank, and learn how to demo with confidence.

## 1. One-paragraph project summary (memorise this)

> "Kamiyab Kisaan is an online agricultural marketplace with three parts: a **backend** (Node.js + Express +
> MongoDB) that holds all the data and rules; a **mobile app** (React Native) that serves both **buyers** and
> **sellers** from one codebase; and a **web admin panel** (Next.js) for the admin. The apps talk to the backend
> through a **REST API** (and **Socket.IO** for real-time chat & tracking). Buyers browse and order products,
> sellers fulfil them, and the admin approves products, verifies online payments, and manages returns, disputes
> and government schemes."

## 2. Tech stack in one line each
- **Backend:** Node.js, Express, MongoDB (Mongoose), JWT auth, Cloudinary, Nodemailer, Socket.IO — on Vercel.
- **Mobile:** React Native, React Navigation, Context API, AsyncStorage, react-native-maps, socket.io-client.
- **Web admin:** Next.js (App Router), React, TypeScript, Tailwind, Radix/shadcn, Recharts, Axios, jsPDF.

## 3. The architecture in 5 lines
1. Clients = mobile app (buyer/seller) + admin website.
2. They call the backend's **REST API** (HTTP/JSON) and use **Socket.IO** for real-time.
3. The **backend** holds all logic & rules and is the single source of truth.
4. Data is stored in **MongoDB**; images on **Cloudinary**.
5. **JWT + roles** decide who can do what.

---

## 4. 🎤 Big Viva Question Bank

**General**
1. *What is your project?* → An agri-marketplace (Kamiyab Kisaan) with backend, mobile app, web admin.
2. *Why three separate parts?* → Different users (buyer/seller vs admin) and devices; shared backend keeps data consistent.
3. *What is client–server?* → Client asks, server answers; our backend is the server.

**Backend**
4. *Node.js vs Express?* → Node runs JS on the server; Express is the framework for routes/requests.
5. *What is MongoDB & Mongoose?* → NoSQL document DB; Mongoose defines schemas & queries it.
6. *Explain the request flow.* → Route → middleware → controller → model → database → response.
7. *How does login work?* → bcrypt-checked password → server issues a JWT → client sends it each request.
8. *What is RBAC?* → Role-based access control: buyer/seller/admin guards on routes (403 if wrong).
9. *How are images handled?* → Uploaded via Multer to Cloudinary; only the URL is stored.
10. *What is Socket.IO for?* → Real-time chat, live tracking, online status.

**Mobile**
11. *Why React Native?* → One JavaScript codebase for Android & iOS.
12. *Component vs screen?* → Reusable UI piece vs a full page.
13. *How is state shared?* → React Context (Cart, Notification, Chat, Translation, Location).
14. *How do buyers & sellers differ?* → Role decides BuyerStack vs SellerStack navigation.
15. *Where is the token stored?* → AsyncStorage on the device.

**Web Admin**
16. *What is Next.js App Router?* → Folders become pages; `(admin)` route group shares a layout + auth guard.
17. *How is it admin-only?* → JWT in localStorage; layout checks role === admin, else redirect.
18. *Name 5 admin features.* → Product approval, payment slip verification, returns, schemes broadcast, moderation.

**Cross-cutting**
19. *How is online payment verified?* → Buyer uploads slip; admin verifies → paid + order confirmed.
20. *How are returns controlled?* → Admin sets policy (window, fee); backend enforces; admin decides each return.
21. *How is the delivery fee found?* → Distance between buyer & seller (MongoDB geo) at checkout.
22. *What would you improve?* → Hide secrets, restrict CORS, add tests, real payment gateway.

---

## 5. Glossary (quick revision)

| Term | Meaning |
|------|---------|
| **API** | The set of endpoints the backend offers |
| **REST** | The style of HTTP API we use (GET/POST/…) |
| **JSON** | Text format for sending data |
| **JWT** | Signed token proving who you are |
| **bcrypt** | One-way password hashing |
| **RBAC** | Role-based access control |
| **Schema** | The shape of a database document |
| **Context** | React's way to share state across screens |
| **Socket.IO** | Real-time two-way connection |
| **Cloudinary** | Image hosting service |
| **Middleware** | Code that runs before a controller |
| **PlatformSettings** | One document holding return/late-fee rules |

---

## 6. How to demo (step by step)

1. **Start the story:** "This is an agri-marketplace with three parts." Show the architecture (Day 1).
2. **Buyer flow:** open the app → browse → add to cart → checkout → place an online order (upload a slip).
3. **Admin flow:** open the web panel → Orders → open the order → show the slip → **Verify & mark paid**.
4. **Seller flow:** switch to seller mode → confirm → ship the order.
5. **After-sale:** show **Download Invoice (PDF)**, request a **return**, and the admin approving it.
6. **Extras:** show real-time **chat**, **govt schemes** broadcast, and the **dashboard charts**.

> Tip: keep the backend running and have one test buyer, one seller, and the admin logged in on three windows.

## 7. Confidence checklist ✅
- [ ] I can name the 3 parts and their tech.
- [ ] I can draw the architecture diagram.
- [ ] I can explain a request's journey through the backend.
- [ ] I can explain JWT login and roles.
- [ ] I can tell the full order story end-to-end.
- [ ] I can demo buyer → admin → seller live.
- [ ] I can honestly state what I'd improve.

---

🎓 **You've completed the 14-day course. Take a breath — you understand the whole system now. Good luck in your viva!**
