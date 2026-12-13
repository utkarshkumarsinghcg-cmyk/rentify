# Rentify — Zero-Brokerage Verified Rental Marketplace & Operations Ecosystem

[![Live Production](https://img.shields.io/badge/Live%20Demo-rentify--tan.vercel.app-E11D48?style=for-the-badge&logo=vercel&logoColor=white)](https://rentify-tan.vercel.app)
[![Next.js 16](https://img.shields.io/badge/Next.js-16.5%20App%20Router-000000?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![SQLite](https://img.shields.io/badge/Node.js-SQLite%20(node%3Asqlite)-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://nodejs.org/)

**Rentify** is a full-stack **Next.js (App Router) + TypeScript + SQLite** rental marketplace and property operations platform built around a **"Trust First"** philosophy. Drawing product inspiration from **NoBroker** (zero brokerage), **Airbnb** (verified discovery & transparent pricing), and **Razorpay** (structured rent ledgers & HRA receipts), Rentify unifies **Tenants**, **Property Owners**, **Field Inspectors**, **Service Providers**, and **Trust & Ops Admins** in a single state-driven platform.

> **Live Production App:** [https://rentify-tan.vercel.app](https://rentify-tan.vercel.app)  
> **GitHub Repository:** [utkarshkumarsinghcg-cmyk/rentify](https://github.com/utkarshkumarsinghcg-cmyk/rentify)

---

## 1. The Problem Statement — *Solving the Rental Trust Deficit*

Urban residential renting breaks down because listings, physical verification, rent payments, leases, and repairs are fragmented across brokers, spreadsheets, and unmonitored WhatsApp chats:

1. **Ghost Listings & High Brokerage Fees**  
   Traditional rental portals allow unverified or stale photos online and charge up to **1 month of rent in brokerage**, with zero accountability once keys are handed over.
2. **Opaque Rent Ledgers & Deposit Disputes**  
   Cash/UPI screenshots lack standardized documentation, leaving tenants without clean **HRA tax receipts** and creating friction over move-in property condition and security deposit refunds.
3. **Maintenance Black Holes**  
   Tenants message owners about leaks or electrical faults, owners lose track of follow-ups, and technicians arrive without property context or SLA tracking.
4. **Disconnected Stakeholders**  
   Owners, tenants, field auditors, and repair technicians operate in silos with no shared source of truth or real-time status propagation.

---

## 2. The Solution — *State-Gated Trust & Unified Operations*

Rentify eliminates middleman opacity by enforcing **verified state transitions** across a 5-role workflow:

| Real-World Problem | How Rentify Solves It |
| :--- | :--- |
| **Fake / Uninspected Homes** | New owner listings enter `PENDING_INSPECTION` (`isAvailable = 0`) and cannot go live until an Admin assigns a **Field Inspector** who passes a 4-point physical safety & title checklist, flipping the listing to `AVAILABLE`. |
| **Brokerage Commissions** | Direct owner-to-tenant messaging and guided tour booking (`TOUR_REQUEST`) display an explicit **₹0 Brokerage** savings breakdown on every property page. |
| **Rent & Receipt Chaos** | A Razorpay-inspired **Rent Ledger** (`/payments`) tracks monthly invoices (`DUE` → `PAID`), supports simulated UPI/Card/NetBanking checkouts, and generates printable **HRA Rent Receipts**. |
| **Paperwork Friction** | Standardized digital Leave & License agreements (`/lease`) support persistent e-signing (`signedAt` stored in SQLite) and print/PDF export. |
| **Untracked Repairs** | Renters raise prioritized tickets (`OPEN`), Admins or Service Providers claim work orders (`IN_PROGRESS`), and technicians resolve them (`RESOLVED`) while broadcasting live updates via **Server-Sent Events (`/api/events`)**. |

---

## 3. How It Works — End-to-End Architecture & Workflows

```mermaid
flowchart LR
  Owner["Owner Submits Property\nPOST /api/properties"] -->|status: PENDING_INSPECTION\n+ LEASE_APPROVAL| Admin["Admin Queue\nPATCH /api/workflow/:id"]
  Admin -->|status: ASSIGNED| Inspector["Field Inspector\n4-Point Safety & Title Audit"]
  Inspector -->|status: COMPLETED| Live["Marketplace Listing\nstatus: AVAILABLE"]
  Live -->|TOUR_REQUEST| Renter["Renter Books Tour / Lease\nPays Rent & E-Signs"]
  Renter -->|POST /api/maintenance| Ticket["Maintenance SLA Ticket\nstatus: OPEN"]
  Ticket -->|Dispatch / Claim| Service["Service Provider\nIN_PROGRESS -> RESOLVED"]
```

### Real-Time Event Loop (SSE)
- Mutations in `/api/properties`, `/api/workflow/[id]`, `/api/maintenance`, `/api/maintenance/[id]`, `/api/payments`, and `/api/auth/register` publish events to an in-process Node event bus (`src/lib/server/events.ts`).
- Authenticated clients subscribe to `GET /api/events` (`text/event-stream`), which sends an initial `connected` frame, 10s heartbeats, and closes cleanly at 20s with `retry: 5000` so `EventSource` reconnects seamlessly on serverless infrastructure without function timeouts.

---

## 4. Core Features & 5 Role-Based Workspaces

### Consumer Marketplace (`/`, `/properties`, `/properties/[id]`)
- **Search-Led Discovery:** Filter by city (`Mumbai`, `Bengaluru`, `Ahmedabad`, `Pune`, `Delhi NCR`), home type (`APARTMENT`, `VILLA`, `STUDIO`, `HOUSE`), max monthly budget in INR (`₹`), verified-only toggle, and rent sorting.
- **Property Detail & Cost Transparency:** Multi-photo showcase, 4-point physical audit badge, amenities list, transparent move-in cost breakdown (monthly rent, 2-month refundable deposit, exact brokerage saved), direct owner messaging (`POST /api/chat/send`), and guided tour application (`POST /api/workflow`).
- **Interactive 5-Role Ecosystem Switcher:** Lets visitors switch into any of the 5 seeded accounts in one click to test the full lifecycle.

### Role Workspaces (`/dashboard`)
1. **Tenant / Renter (`RENTER` — `RenterWorkspace`):**
   - Active lease summary with quick links to `/payments` and `/lease`.
   - Tour & lease application status tracker (`workflowRequests`).
   - Raise prioritized maintenance tickets (`LOW`, `MEDIUM`, `HIGH`) and monitor technician assignment.
2. **Property Owner (`OWNER` — `OwnerWorkspace`):**
   - Portfolio analytics (monthly rent run-rate, occupancy rate, active properties, open repairs).
   - **List New Property** modal (`POST /api/properties`) that triggers the inspection pipeline.
   - Verification pipeline tracker, property maintenance tickets, and recent tenant messages.
3. **Field Inspector (`INSPECTOR` — `InspectorWorkspace`):**
   - View assigned field audits (`status = ASSIGNED`).
   - Interactive **Field Certification Checklist** modal verifying ownership/KYC, plumbing, electrical earthing/MCB, and locks/fire safety before certifying the property live.
4. **Service Provider (`SERVICE` — `ServiceWorkspace`):**
   - View unassigned `OPEN` maintenance pool, claim work orders (`IN_PROGRESS`), mark tickets `RESOLVED`, and review completed job history.
5. **Trust & Ops Admin (`ADMIN` — `AdminWorkspace`):**
   - Platform KPIs (total users, properties, active lease volume, operational alerts).
   - **Inspection & Tour Queue:** Select from registered inspectors (`/api/users/inspectors`) and dispatch them to pending requests.
   - **Maintenance Dispatch:** Assign verified service providers (`/api/users/service-providers`) to open tickets and monitor ecosystem users.

### Financial & Legal Modules
- **Rent Ledger & HRA Receipts (`/payments`):** Persistent invoice ledger (`INV-YYYY-MM`), simulated UPI/Card/NetBanking checkout (`POST /api/payments`), and printable/PDF official HRA receipt modal.
- **Digital Lease Agreement (`/lease`):** Standardized 11-month Leave & License agreement displaying owner, tenant, premises, rent/deposit covenants, print view, and persistent e-signing (`PATCH /api/leases`).

---

## 5. Tech Stack & Engineering Highlights

| Layer | Technology & Implementation Details |
| :--- | :--- |
| **Framework** | **Next.js 16.5.1** (App Router, Turbopack), **React 19**, **TypeScript 5** |
| **Styling & UI** | **Tailwind CSS v4**, `lucide-react` icons, Airbnb/NoBroker-inspired responsive marketplace UI |
| **Database** | Built-in **Node.js 24 SQLite** (`node:sqlite` `DatabaseSync`) with WAL mode, foreign keys, zero external DB setup, automatic schema creation, and auto-seeding (`src/lib/server/db.ts`) |
| **Serverless Adaptability** | Dynamic storage resolution: uses `./data/rentify.db` locally and falls back to `os.tmpdir()/rentify-data/rentify.db` in read-only serverless environments (`VERCEL`) |
| **Authentication** | **HS256 JWT** (`jose`), **bcryptjs** password hashing, role-guarded API routes, and **Email OTP** login (`/api/auth/email-otp/*`) |
| **Real-Time** | **Server-Sent Events** (`GET /api/events`) backed by `node:events` |

---

## 6. Database Schema (`src/lib/server/db.ts`)

SQLite tables initialized automatically on boot:
- `users` — Multi-role accounts (`RENTER`, `OWNER`, `INSPECTOR`, `SERVICE`, `ADMIN`), hashed passwords, contact info, ratings.
- `properties` — Listings with rent (INR), city, type, bedrooms/bathrooms, availability, and inspection status (`PENDING_INSPECTION`, `AVAILABLE`, `BOOKED`).
- `leases` — Active rental contracts linking `propertyId` and `renterId` with `startDate`, `endDate`, `rentAmount`, and `signedAt`.
- `workflow_requests` — State machine for `LEASE_APPROVAL` and `TOUR_REQUEST` (`PENDING` → `ASSIGNED` → `COMPLETED`).
- `maintenance_tickets` — Categorized, prioritized repair tickets (`OPEN` → `IN_PROGRESS` → `RESOLVED`) assigned to `SERVICE` users.
- `payments` — Monthly rent invoices (`DUE` / `PAID`), payment method, transaction reference (`pay_RZP...`), and timestamps.
- `messages` — Direct owner-tenant chat history.
- `email_otps` — Expiring 6-digit verification codes for passwordless sign-in.

---

## 7. API Reference

| Method & Endpoint | Purpose | Auth |
| :--- | :--- | :--- |
| `GET /api/health` | Health check, DB engine & seeded user count | Public |
| `POST /api/auth/login` | Sign in with username/email + password (optional role guard) | Public |
| `POST /api/auth/register` | Register a new `RENTER`, `OWNER`, `INSPECTOR`, or `SERVICE` user | Public |
| `GET /api/auth/me` | Fetch authenticated user profile from JWT | Bearer JWT |
| `POST /api/auth/email-otp/send` | Generate 6-digit email OTP (returns `devOtp` when no SMTP configured) | Public |
| `POST /api/auth/email-otp/verify` | Verify OTP and issue JWT session | Public |
| `GET /api/properties` | Query listings with `city`, `type`, `minRent`, `maxRent` filters | Public |
| `POST /api/properties` | Create listing (`PENDING_INSPECTION`) + auto-create `LEASE_APPROVAL` | Owner / Admin |
| `GET/PUT/DELETE /api/properties/[id]` | Read, update, or remove a specific property | Public / Owner |
| `GET /api/dashboard/[role]` | Aggregated workspace payload for `owner`, `renter`, `inspector`, `service`, `admin` | Optional/JWT |
| `POST /api/workflow` | Submit `TOUR_REQUEST` or `LEASE_APPROVAL` | Bearer JWT |
| `GET /api/workflow/admin` | List all workflow requests for orchestration | Admin / Inspector |
| `PATCH /api/workflow/[id]` | Assign inspector or complete audit (`AVAILABLE` / `BOOKED` side effects) | Admin / Inspector |
| `GET/POST /api/maintenance` | List role-filtered tickets or raise a new repair ticket | Bearer JWT |
| `PATCH /api/maintenance/[id]` | Claim work order, assign technician, or update ticket status | Bearer JWT |
| `GET /api/users/inspectors` | List available field inspectors | Public |
| `GET /api/users/service-providers` | List available service providers | Public |
| `GET/POST /api/payments` | Fetch rent ledger or record simulated UPI/Card/NetBanking payment | Bearer JWT |
| `GET/PATCH /api/leases` | Fetch leases or record digital e-signature (`signedAt`) | Bearer JWT |
| `POST /api/chat/send` & `GET /api/chat/conversation/[otherUserId]` | Direct owner-tenant messaging | Bearer JWT |
| `GET /api/events` | Server-Sent Events stream for real-time workspace notifications | Public |

---

## 8. Project Structure

```text
rentify/
├── next.config.ts                # Next.js 16 config (node:sqlite external package + images)
├── package.json                  # Dependencies (next, react, jose, bcryptjs, lucide-react)
├── .env.example                  # Environment variable template
└── src/
    ├── app/
    │   ├── page.tsx              # Consumer marketplace landing page
    │   ├── properties/           # Filterable catalog & /properties/[id] detail page
    │   ├── login/ & signup/      # Password, Email OTP, and role-based onboarding
    │   ├── dashboard/            # Role-adaptive operations hub
    │   ├── payments/             # Rent ledger, checkout simulator & HRA receipts
    │   ├── lease/                # Digital Leave & License agreement + e-sign
    │   ├── profile/              # Account details & role demo switcher
    │   └── api/                  # Full-stack REST + SSE Route Handlers
    ├── components/
    │   ├── dashboard/            # Renter, Owner, Inspector, Service & Admin workspaces
    │   ├── marketplace/          # HeroSearchBar, PropertyCard, MarketplaceClient
    │   └── layout/               # Navbar (live connection + SSE notifications) & Footer
    ├── context/                  # AuthContext (JWT + SSE) & ToastContext
    ├── lib/
    │   ├── api.ts                # Typed frontend API client
    │   ├── demo-data.ts          # Preview fallback data
    │   ├── format.ts             # INR formatting, status badges & role metadata
    │   └── server/               # SQLite schema/seed (db.ts), auth.ts, events.ts
    └── types/                    # TypeScript domain models & node:sqlite declarations
```

---

## 9. Local Setup & Seeded Accounts

### Prerequisites
- **Node.js v22.13+ or v24.x** (required for built-in `node:sqlite`)

### Run Locally
```bash
git clone https://github.com/utkarshkumarsinghcg-cmyk/rentify.git
cd rentify
cp .env.example .env.local
npm install
npm run dev
```

Open `http://localhost:3000`. The SQLite database initializes and seeds automatically on the first request—no external MongoDB/PostgreSQL setup is needed.

### Pre-Seeded Test Credentials

| Role | Username | Password | Email |
| :--- | :--- | :--- | :--- |
| **Admin** | `arjun.admin` | `adminpassword` | `admin@rentify.com` |
| **Owner** | `priya.mehta` | `password123` | `owner@example.com` |
| **Tenant / Renter** | `amit.kumar` | `password123` | `tenant@example.com` |
| **Field Inspector** | `deepak.rao` | `password123` | `deepak.inspector@example.com` |
| **Service Provider** | `suresh.mistry` | `password123` | `suresh.service@example.com` |

---

## 10. Quality Assurance & Verification

- **Static Analysis & Build:** `npm run lint` (ESLint), `npx tsc --noEmit`, and `npm run build` pass with zero errors or warnings.
- **End-to-End API Lifecycle:** Verified locally against `next start` across property creation → Admin inspector assignment → Inspector certification (`AVAILABLE`) → Renter tour, maintenance ticket, payment, lease e-sign, and chat → Service Provider resolution → Email OTP & signup.
- **Production Deployment:** Deployed on **Vercel** (`Node 24.x`) at [https://rentify-tan.vercel.app](https://rentify-tan.vercel.app) with verified `200 OK` responses across all UI routes and API endpoints and clean runtime error logs.

---

**Built by [Utkarsh Kumar Singh](https://github.com/utkarshkumarsinghcg-cmyk)**
