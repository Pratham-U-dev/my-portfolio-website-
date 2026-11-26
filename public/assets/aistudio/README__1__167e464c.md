# Sneha Bazar Supermarket - Express Reserve & Collect Platform

[![Next.js](https://img.shields.io/badge/Next.js-14.2-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-5.20-2D3748?style=flat-square&logo=prisma)](https://www.prisma.io/)
[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python)](https://www.python.org/)

An enterprise-grade, high-contrast, express supermarket web application featuring an instant Reserve & Collect customer portal, co-occurrence cross-sell recommendations ("Frequently Bought Together"), a gamified staff fulfillment Kanban board, and a cloaked TOTP 2FA-secured Owner Vault with PaddleOCR automated invoice ingestion.

---

## 📁 Modular Architecture Directory Layout

The codebase is organized into four clean, modular top-level directories:

```text
sneha-bazar/
├── frontend/             # Next.js 14 App Router UI (Customer, Staff, Owner Vault UI)
│   ├── src/              # React Components, Pages, Layout, Styles
│   ├── package.json      # Dependencies & Scripts
│   ├── tailwind.config.ts# Emerald Green & Physics Elevations Theme
│   └── tsconfig.json     # TypeScript Config
│
├── backend/              # Node.js / Next.js API Routes & Security Middleware
│   ├── api/              # Auth, Products, Orders, Tasks, OCR Sync, Owner 2FA Endpoints
│   └── middleware.ts     # Stealth Route Cloaking & HttpOnly Session Verification
│
├── ai_service/           # Python PaddleOCR Invoice Extraction Engine
│   ├── ocr_service.py    # FastAPI Microservice with Synthetic Parser Fallback
│   └── requirements.txt  # Python Dependencies
│
├── db/                   # Database ORM Layer (Prisma & SQLite/PostgreSQL)
│   ├── schema.prisma     # Unified Database Schema
│   └── seed.ts           # Supermarket Inventory & Historical Order Seeding
│
└── docs/                 # Enterprise Documentation Suite
    ├── PRD.md            # Product Requirements Document
    ├── SRS.md            # Software Requirements Specification
    └── TRD.md            # Technical Requirements Document
```

---

## 🎨 Visual Aesthetics & Brand Identity

- **Brand Name**: Sneha Bazar Supermarket
- **Visual Vibe**: Clean, modern, high-contrast, professional, and friction-free.
- **Color Palette**:
  - Primary Highlight: Emerald Green (`#059669`)
  - Accent Highlight: Forest Green (`#047857`)
  - Neutral Backgrounds: Clean White (`#ffffff`), Light Grey (`#f8fafc`, `#f1f5f9`), Slate (`#0f172a`)
- **Micro-Interactions**: Gentle card floating animations, responsive spring hover elevations, smooth drawer slides (`Framer Motion`).

---

## 🚀 1-Command Unified Startup (Recommended)

Run the entire platform (Database initialization, Next.js Web App, and Python AI OCR microservice) with a single command:

```bash
python start_service.py
```

This will automatically:
1. Verify Node.js, npm, and Python prerequisites.
2. Initialize `.env` and SQLite database (`dev.db`) with seed products.
3. Start the **Python AI OCR Service** on [`http://localhost:8000`](http://localhost:8000).
4. Start the **Next.js Fullstack Platform** on [`http://localhost:3000`](http://localhost:3000).
5. Automatically open the Customer Storefront in your browser!

---

## 🛠️ Manual Step-by-Step Installation

### 1. Prerequisites
- **Node.js**: v18.x or higher
- **npm**: v9.x or higher
- **Python**: v3.10 or higher

### 2. Database Initialization
```bash
# Push Prisma schema to SQLite database (dev.db)
npx prisma db push

# Seed database with supermarket products, staff, owner credentials, and past orders
npx tsx prisma/seed.ts
```

### 3. Running Web Application
```bash
# Install dependencies
npm install

# Start local dev server (port 3000)
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### 4. Running Python AI OCR Microservice
```bash
# Run microservice on http://localhost:8000
python -m uvicorn ocr_service:app --host 0.0.0.0 --port 8000 --app-dir ai_service
```

---

## 🔑 Key Features Overview

### 1. Customer Express Storefront (`/shop`)
- **Insta-Mart Style Categories**: Instant filter chips for `Groceries & Staples`, `Dairy & Bakery`, `Snacks & Munchies`, `Beverages`, `Fresh Produce`, `Personal Care`.
- **Live Search**: Instant product name and category searching.
- **Reserve & Collect Cart**: Slide-out drawer generating a unique 4-character pickup code (`SB-XXXX`).
- **Co-Occurrence Algorithm**: Recommends items frequently purchased together based on historical cart order pairs.
- **Unlisted Item Requests**: Modal form allowing customers to request out-of-stock items.

### 2. Staff Operations Portal (`/staff`)
- **Staff Auth**: Mobile number and 4-digit PIN authentication (`8888888888` / `1234`).
- **Live Fulfillment Kanban**: Drag/click order status progression (`PENDING` → `PACKING` → `READY_FOR_PICKUP` → `COMPLETED`).
- **Gamified Leaderboard**: Operational task completion awards points to staff users with real-time score ranking.

### 3. Cloaked Owner Vault (`/hidden-admin-x982`)
- **Stealth Protection**: Direct access to `/owner` returns a standard `404 Not Found`. Access is cloaked behind `/hidden-admin-x982`.
- **TOTP 2FA Security**: Authenticator app code verification using `otplib` and QR rendering.
- **Business Intelligence**: Metrics for revenue, item velocity alerts, and AI inventory restock suggestions.
- **PaddleOCR Scanner**: Drag-and-drop supplier invoice parser with 1-click database inventory sync.

---

## 📚 Documentation Suite

For detailed specifications, inspect the documents inside the [`docs/`](file:///d:/majorproject/snehaaa/docs) directory:
- [Product Requirements Document (PRD)](file:///d:/majorproject/snehaaa/docs/PRD.md)
- [Software Requirements Specification (SRS)](file:///d:/majorproject/snehaaa/docs/SRS.md)
- [Technical Requirements Document (TRD)](file:///d:/majorproject/snehaaa/docs/TRD.md)

---

## 📄 License
MIT License &copy; 2026 Sneha Bazar Supermarket.
