# 🚀 TransitOps: Smart Transport Operations Platform

## Overview
**TransitOps** is a centralized, production-grade Enterprise Logistics & Fleet Management system. It is built to digitize vehicle registries, driver compliance, atomic trip dispatching, maintenance locking, fuel expense logging, and real-time financial ROI analytics.

Built strictly with **Next.js App Router**, **Prisma ORM**, **SQLite**, **Tailwind CSS + shadcn/ui**, and **Zod validation**, this platform is engineered for high performance and strict business rule enforcement.

## Key Features
* **Atomic Dual-Entity Locking:** Dispatching a trip triggers a database transaction that simultaneously flips both Vehicle and Driver status to `On Trip`.
* **Hard Business Rules Enforcement:** Zod + backend schemas mathematically prevent dispatching `In Shop` vehicles, `Suspended` drivers, expired licenses, or overloaded vehicles.
* **Live Mathematical Engine:** Instant calculation and visualization of Fuel Efficiency and Vehicle ROI.
* **Role-Based Workflows (RBAC):**
  * **Fleet Manager:** Oversees physical vehicle registry and maintenance.
  * **Driver / Dispatch Controller:** Initiates trip drafts and assigns drivers/vehicles.
  * **Safety Officer:** Audits driver profiles and enforces safety compliance.
  * **Financial Analyst:** Tracks expenses, fuel consumption, and evaluates Vehicle ROI.

## Tech Stack
- **Framework:** Next.js (App Router)
- **Database:** SQLite with Prisma ORM
- **Styling:** Tailwind CSS, shadcn/ui, Framer Motion
- **Validation:** Zod
- **State Management:** Zustand
- **Charts:** Recharts

## Getting Started

### Prerequisites
- Node.js (v18+)
- npm or pnpm

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```
2. Initialize the database:
   ```bash
   npx prisma generate
   npx prisma db push
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000) in your browser.