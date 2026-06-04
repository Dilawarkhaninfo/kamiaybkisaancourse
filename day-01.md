# Day 1 — The Big Picture (System Architecture)

> **Aim of today:** Understand *what* Kamiyab Kisaan is, its *three parts*, and *how* they talk to each
> other — so the rest of the course makes sense. This is the most important day. 🎯

## What you'll learn today
- What problem the project solves and who uses it.
- The three parts of the system: **Backend**, **Mobile App**, **Web Admin Panel**.
- How these parts communicate (client–server, API, internet).
- The technologies used in each part (just the names for now).

---

## 1. What is Kamiyab Kisaan?

**Kamiyab Kisaan** ("Successful Farmer") is an online **agricultural marketplace** — like a small "Daraz/Amazon"
but for farm products. Three types of people use it:

| User (role) | What they do |
|-------------|--------------|
| **Buyer** | Browses products, places orders, pays, tracks delivery, can return items |
| **Seller** (farmer) | Lists crops/produce, accepts orders, ships them, sees their sales |
| **Admin** | Runs the platform: approves products, verifies payments, handles disputes & returns |

---

## 2. The three parts of the system

Think of a **restaurant** 🍽️:

- The **waiter** takes your order and brings food → this is the **Mobile App** (what customers touch).
- The **manager's office** controls the menu and staff → this is the **Web Admin Panel**.
- The **kitchen** actually cooks and stores ingredients → this is the **Backend + Database** (the brain).

In real terms:

| Part | Folder | Built with | Who uses it |
|------|--------|-----------|-------------|
| **Backend** | `kamiyab-kisaan-backend` | Node.js + Express + MongoDB | Everyone (indirectly) |
| **Mobile App** | `KamiyabKisaan` | React Native | Buyers & Sellers |
| **Web Admin Panel** | `KamiyabKisaan-web` | Next.js (React) | Admin only |

**Key idea:** The mobile app and the admin panel **never touch the database directly**. They always ask the
**backend**, and the backend talks to the database. This keeps data safe and the rules in one place.

---

## 3. How do the parts talk? (Client–Server)

- A **client** is anything that *asks* for something (the mobile app, the admin website).
- A **server** is the program that *answers* (our backend).
- They talk over the **internet** using **HTTP requests** (asking) and **responses** (answering).
- The data they send each other is written in **JSON** (a simple text format like a labelled box).

The set of "doors" the backend opens for clients to knock on is called the **API**
(Application Programming Interface). Example door: `GET /api/products` = "give me the products".

```
Mobile App  ──(asks: GET /api/products)──▶   Backend  ──▶  Database
Mobile App  ◀──(answers: list of products)── Backend  ◀──  Database
```

There is also a **real-time** channel called **Socket.IO** for things that must update instantly, like
**chat messages** and **live order tracking** (more on Day 6 & 9).

---

## 4. The whole system in one picture

```
            ┌─────────────────────┐        ┌─────────────────────┐
            │     MOBILE APP       │        │   WEB ADMIN PANEL    │
            │   (React Native)     │        │     (Next.js)        │
            │  Buyers & Sellers    │        │       Admin          │
            └──────────┬──────────┘        └──────────┬──────────┘
                       │  REST API (HTTP/JSON)         │
                       │  + Socket.IO (real-time)      │
                       └───────────────┬───────────────┘
                                       ▼
                          ┌─────────────────────────┐
                          │        BACKEND          │
                          │  Node.js + Express API  │
                          │  (rules & logic live    │
                          │        here)            │
                          └────────────┬────────────┘
                                       ▼
                          ┌─────────────────────────┐
                          │   MongoDB  (Database)    │
                          │  stores users, products, │
                          │  orders, returns, …      │
                          └─────────────────────────┘

   Helpers the backend uses: Cloudinary (image storage),
   Nodemailer (OTP emails), Google/Facebook login, OpenWeather (weather).
```

---

## 5. Technologies at a glance (don't memorise yet)

| Area | Technology | In simple words |
|------|-----------|-----------------|
| Backend language/framework | **Node.js + Express** | Lets us write a web server in JavaScript |
| Database | **MongoDB + Mongoose** | Stores data as flexible "documents" |
| Mobile | **React Native** | One codebase → Android & iOS app |
| Web admin | **Next.js (React)** | Modern website framework |
| Login security | **JWT + bcrypt** | Safe login tokens & scrambled passwords |
| Real-time | **Socket.IO** | Instant chat & live tracking |
| Images | **Cloudinary** | Stores product/payment images online |
| Email | **Nodemailer** | Sends OTP / verification emails |
| Hosting | **Vercel + MongoDB Atlas** | Where the app runs on the internet |

We will cover each of these in detail on its own day.

---

## Key terms
- **Client** — the program that asks (mobile app, admin website).
- **Server** — the program that answers (our backend).
- **API** — the set of "doors"/endpoints the backend offers.
- **HTTP** — the language of asking & answering on the web.
- **JSON** — the simple text format used to send data.
- **Database** — where all the data is stored permanently.
- **Real-time (Socket.IO)** — instant updates without re-asking.

---

## 🎤 Viva Questions (practise out loud)

**Q1. What is your project about?**
A. It is an online agricultural marketplace called Kamiyab Kisaan where farmers sell produce, buyers order it,
and an admin manages the platform. It has three parts: a backend, a mobile app, and a web admin panel.

**Q2. What are the three main parts and what is each built with?**
A. Backend (Node.js + Express + MongoDB), Mobile app (React Native, for buyers & sellers), and Web admin panel
(Next.js, for the admin).

**Q3. How do the mobile app and admin panel get data?**
A. They send HTTP requests to the backend's REST API and get JSON responses. They never touch the database
directly — only the backend does.

**Q4. Why keep the database away from the app?**
A. Security and consistency — all the rules and validation live in one place (the backend), so no client can
break the data.

**Q5. What is used for instant features like chat?**
A. Socket.IO, a real-time connection, in addition to the normal REST API.

---
➡️ **Next:** Day 2 explains *how the web works* (client, server, API, JSON) so the backend days are easy.
