# 🚴 CycleX — E-commerce Platform for Cycling

A full-featured e-commerce platform for buying and selling bicycles, with built-in inspection verification, secure transaction flow, and real-time delivery tracking.

🔗 **Live Demo:** [http://directer.dnsfor.me:4495](http://directer.dnsfor.me:4495)

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI Library | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Icons | Lucide React |

---

## ✨ Features I Built

- **Authentication** — Login, Register, Email Verification, Forgot Password
- **Seller Dashboard** — Create listings (step-by-step form with image/video upload), manage active listings, track transaction status
- **Buyer Checkout Flow** — Browse verified listings, submit purchase requests, view transaction timeline
- **Shipper Module** — Manage delivery assignments, confirm delivery with proof, report failed deliveries
- **Notification System** — Real-time in-app notifications across all roles
- **Dispute Resolution** — Buyers can raise disputes; inspectors review and resolve

---

## 🏗️ Project Structure

```
app/
├── login / register / forgot-password   # Auth flows
├── listings/                            # Public listing search & detail
├── seller/                              # Seller dashboard & listing management
├── buyer/ & transactions/               # Purchase request & transaction detail
├── shipper/                             # Delivery management
├── inspector/                           # Inspection & dispute review
├── admin/                               # Admin user & platform management
├── components/                          # Shared UI components
├── services/                            # API service layer
├── hooks / utils / constants / types/   # Shared logic & types
```

---

## 🚀 Getting Started

```bash
# Install dependencies
pnpm install

# Run development server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📖 Documentation

- [API Integration Guide](./docs/API_INTEGRATION_GUIDE.md)
- [Clean Code Guidelines](./docs/CLEAN_CODE_GUIDELINES.md)
- [Postman Collection](./docs/CycleX_Full_API_Test.postman_collection.json)

---

*SWP391 — Spring 2026*
