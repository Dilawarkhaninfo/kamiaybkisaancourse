# Day 13 — The Big Topics (Payments, Returns, Schemes, Geo, Security, Deployment)

> **Aim of today:** Tie together the cross-cutting topics that examiners love to ask about.

## What you'll learn today
- **Payments** in depth (COD, online slip, invoices).
- **Returns & late-fee policy**.
- **Government schemes**.
- **Geolocation** (delivery fee & nearby).
- **Security** & known gaps (honest answers).
- **Deployment** (where it runs).

---

## 1. Payments

- **COD (Cash on Delivery):** order stays `pending` and becomes `paid` when delivered.
- **Online:** the buyer uploads a **bank transfer slip** (image → Cloudinary). The order stays `pending` until
  the **admin verifies** the slip. The admin can mark it **paid**, **rejected**, or **unpaid** again.
- **Invoices:** a PDF bill (logo + Kamiyab Kisaan info) can be downloaded by buyer, seller, and admin. Web uses
  **jsPDF**; the mobile app builds it from HTML.

> There is **no card gateway** (Stripe/JazzCash) — payment is COD or manual bank transfer with admin verification.
> This is normal for a final-year project and a fair, honest thing to say in the viva.

---

## 2. Returns & late-fee policy

- The admin sets the **return policy** in **PlatformSettings**: return window (days), restocking fee %, on/off,
  and policy text. The mobile app reads these so buyers see the live rules.
- A buyer can return a **delivered** item within the window; the backend computes the refund and blocks duplicates.
- **Fair late fees:** if a delivery is late, the admin can apply a small per-day fee (with a grace period and a
  cap, so it's never punitive) and can waive it.

---

## 3. Government schemes

A social feature for farmers: the admin curates **subsidies, loans, emergency aid, and input support** (with a
**crawler** that pulls real Pakistani schemes). The admin can **broadcast** a scheme to sellers/buyers/everyone,
and users open the scheme details (deadline, eligibility, apply link) in the app.

---

## 4. Geolocation

The backend stores locations as **GeoJSON points** with a **2dsphere index** (MongoDB's geo feature). This powers:
- **Nearby products / sellers** (distance search),
- **Delivery fee** calculated from the distance between buyer and seller at checkout,
- **Delivery zone** checks (can this seller deliver to you?).

---

## 5. Security (what we do — and honest gaps)

**What we do:** hashed passwords (bcrypt), JWT auth, role checks, OTP verification, login rate limiting, security
headers (helmet), input validation (express-validator).

**Known gaps (good to mention honestly):**
- API keys/secrets were committed to the repo — should be rotated & hidden.
- CORS is open (`*`) — should be restricted to known origins.
- No automated tests yet; no payment gateway; no token refresh.

> Saying these calmly shows maturity — you understand the difference between a student project and production.

---

## 6. Deployment (where it runs)

| Part | Hosted on |
|------|-----------|
| Backend | **Vercel** (serverless) |
| Database | **MongoDB Atlas** (cloud) |
| Web admin | **Vercel** |
| Mobile app | Built as an **Android/iOS** app (APK / store) |
| Images | **Cloudinary** |

Environment variables (`.env`) hold secrets like the database URL and JWT secret — never hard-coded in the code.

---

## Key terms
- **GeoJSON / 2dsphere** — how locations are stored & searched in MongoDB.
- **Restocking fee** — a % kept from a refund.
- **Crawler** — a script that pulls scheme data automatically.
- **Environment variables** — secret settings kept out of the code.
- **Serverless** — code that runs on demand in the cloud (Vercel).

---

## 🎤 Viva Questions

**Q1. What payment methods does your system support?**
A. COD and online bank transfer with a buyer-uploaded slip verified by the admin. No card gateway.

**Q2. How is the return window enforced?**
A. The admin sets it in PlatformSettings; the backend checks the delivery date against the window before allowing
a return.

**Q3. How do you calculate delivery fees?**
A. From the geographic distance between buyer and seller using MongoDB's geo features at checkout.

**Q4. What security measures are in place?**
A. bcrypt password hashing, JWT, role-based access, OTP, rate limiting, helmet headers, and input validation.

**Q5. Where is the project deployed?**
A. Backend & admin on Vercel, database on MongoDB Atlas, images on Cloudinary; the mobile app is built for
Android/iOS.

**Q6. What would you improve for production?**
A. Hide/rotate secrets, restrict CORS, add automated tests, integrate a real payment gateway, add token refresh.

---
➡️ **Next:** Day 14 — **Viva Day**: full recap, question bank, glossary, and demo tips.
