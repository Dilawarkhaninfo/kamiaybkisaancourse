# Day 7 — Mobile App Part 1 (React Native & Navigation)

> **Aim of today:** Understand the mobile app: what React Native is, how screens are built, and how buyers and sellers see different things.

## What you'll learn today
- What **React Native** is and why we chose it.
- **Components**, **screens**, and **props/state** (the building blocks).
- How **navigation** works (stacks & tabs).
- How the app shows a **different experience** for buyers vs sellers.

---

## 1. What is React Native?

**React Native** lets us build a **real Android & iOS app** using **JavaScript/React** — one codebase for both
platforms. Our app is **one app, two experiences**: buyers and sellers share the same code, separated at runtime
by their **role**.

> **Analogy:** One building 🏢 with two entrances — buyers enter one door, sellers another, but it's the same building.

---

## 2. Building blocks: components & screens

- A **component** is a reusable piece of UI (a button, a card, a header).
- A **screen** is a full page made of components (e.g. the Home screen, the Cart screen).
- Components use **props** (inputs passed in) and **state** (data that can change and re-draw the screen).

```jsx
function ProductCard({ name, price }) {        // props: name, price
  return (
    <View style={styles.card}>
      <Text>{name}</Text>
      <Text>PKR {price}</Text>
    </View>
  );
}
```

When state changes (e.g. you add to cart), React Native **re-renders** only what changed.

---

## 3. Navigation — moving between screens

We use **React Navigation**. Two main kinds:

- **Stack navigator** — screens stacked like cards; you push a new one and go *back* (e.g. Product → Cart → Checkout).
- **Bottom-tab navigator** — the bar at the bottom (Home, Products, Orders, Chat, Profile…).

The very top decides what you see:

```
Not logged in ──▶ Auth screens (Splash → Login → SignUp → Verify OTP)
Logged in     ──▶ role === "seller" ? SellerStack : BuyerStack
```

So your **role** (saved on the phone) decides whether you get the **BuyerStack** or the **SellerStack**.

---

## 4. Buyer vs Seller navigation

Each role has its own **6-tab** bottom bar plus extra "pushed" screens:

| | Buyer | Seller |
|--|-------|--------|
| **Tabs** | Home · Products · Categories · Chat · Orders · Profile | Dashboard · Products · Categories · Orders · Chat · Profile |
| **Examples of pushed screens** | ProductDetail, Cart, Checkout, OrderTracking, MyReturns, GovtSchemes | AddProduct, SellerOrderDetail, Analytics, Returns, Weather, GovtSchemes |

> Files: `src/navigation/AppNavigator.tsx` (top-level), `buyer/BuyerStack.tsx`, `seller/SellerStack.tsx`.

---

## 5. How the app starts

`App.tsx` wraps everything in **context providers** (we'll learn these tomorrow) and then shows `AppNavigator`,
which checks if a **token** exists on the phone (AsyncStorage). If yes → dashboard for the saved role; if no →
login screens.

```
App.tsx ──▶ AppNavigator ──▶ (token?) ──▶ BuyerStack / SellerStack
                                └─ no ──▶ Auth screens
```

---

## Key terms
- **React Native** — framework to build Android/iOS apps with JavaScript.
- **Component** — a reusable piece of UI.
- **Screen** — a full page.
- **Props / State** — inputs / changeable data.
- **Stack / Tab navigator** — push-back screens / bottom bar.
- **Role-based navigation** — buyers and sellers get different stacks.

---

## 🎤 Viva Questions

**Q1. What is React Native and why use it?**
A. A framework to build real Android & iOS apps from one JavaScript/React codebase, saving time.

**Q2. Difference between a component and a screen?**
A. A component is a small reusable UI piece; a screen is a full page made of components.

**Q3. What is the difference between props and state?**
A. Props are inputs passed into a component; state is data inside a component that can change and re-render the UI.

**Q4. How does the app show different screens for buyers and sellers?**
A. The saved role decides which navigator loads — BuyerStack or SellerStack — each with its own tabs and screens.

**Q5. What decides whether the user sees login or the dashboard?**
A. Whether a JWT token exists in AsyncStorage on the phone.

---
➡️ **Next:** Day 8 — **Mobile App Part 2**: state, the API layer, and the buyer journey.
