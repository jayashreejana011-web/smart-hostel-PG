# StayFinder – Smart Hostel & PG Finder (Kolkata)

A complete, multi-page, role-based full-stack web application built for a final-year B.Tech CSE capstone project. Designed with a crisp Airbnb-inspired aesthetic (white surfaces, navy blue, violet accents) for discovering, verifying, booking, and managing student hostels and PG accommodations across **Salt Lake, New Town, Jadavpur, Park Street, Howrah, and Behala**.

## Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Lucide Icons
- **Backend & Database:** Supabase PostgreSQL, Row Level Security (RLS), Supabase Auth, Private Supabase Storage
- **Payments:** Razorpay **Test Mode Only** (`rzp_test_*`) with server-side HMAC-SHA256 verification
- **Hosting:** Vercel-ready (`next build`)

## All 32 Pages Implemented

### Public Pages (10)
1. `/` — Home (Search hero, Kolkata locality guide, featured demo listings, portal overview)
2. `/explore` — Explore Properties (Search, locality, type, gender policy, budget slider, sort)
3. `/hostels` — Hostel Listings
4. `/pgs` — PG Listings
5. `/properties/[id]` — Property Details (Interactive gallery, room pricing, booking widget, reviews, report modal)
6. `/about` — About Us & Architecture Pillars
7. `/contact` — Contact Us (`/api/contact`)
8. `/login` — Login (Supabase Auth + Demo Role & RBAC Testing Panel)
9. `/register` — Register (Student / Owner role onboarding)
10. `/forgot-password` — Forgot Password

### Student Portal Pages (6)
11. `/student/dashboard` — Student Dashboard
12. `/student/profile` — My Profile
13. `/student/bookings` — My Bookings (Status tracking + Razorpay Test Checkout trigger)
14. `/student/favourites` — Favourite Properties
15. `/student/payments` — Payment History
16. `/student/reviews` — My Reviews

### Owner Portal Pages (7)
17. `/owner/dashboard` — Owner Dashboard (KPIs, Revenue & Occupancy charts, booking queue)
18. `/owner/profile` — Owner Profile
19. `/owner/verification` — Owner Verification (Private `owner-documents` KYC upload)
20. `/owner/add-property` — Add Property (Submits listing to Admin Approval queue)
21. `/owner/properties` — Manage Properties
22. `/owner/bookings` — Booking Requests (Approve / Reject student requests)
23. `/owner/analytics` — Owner Analytics

### Admin Portal Pages (9)
24. `/admin/dashboard` — Admin Dashboard
25. `/admin/students` — Manage Students (Activate / Suspend)
26. `/admin/owners` — Manage Owners
27. `/admin/verifications` — Owner Verification Requests (Signed URL inspection + Approve / Reject)
28. `/admin/approvals` — Property Approval Queue
29. `/admin/bookings` — Manage Bookings
30. `/admin/payments` — Manage Payments
31. `/admin/audit-logs` — Security Audit Logs
32. `/admin/reports` — Reports and Complaints

## Environment & Backend Setup

1. Copy `.env.example` to `.env.local` and configure:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY` *(server-only)*
   - `NEXT_PUBLIC_RAZORPAY_KEY_ID` *(must begin with `rzp_test_`)*
   - `RAZORPAY_KEY_ID` *(must begin with `rzp_test_`)*
   - `RAZORPAY_KEY_SECRET` *(server-only)*
2. In your Supabase SQL Editor, execute the migrations in order:
   - `supabase/migrations/001_schema.sql`
   - `supabase/migrations/002_rls_and_storage.sql`
   - `supabase/migrations/003_seed_kolkata_demo.sql` *(after creating an owner account in Supabase Auth)*
3. Run locally:
   ```bash
   npm install
   npm run dev
   ```

## Security & Integrity Notes

- **Demo Preview Mode:** When Supabase keys are absent in `.env.local`, StayFinder clearly operates in Demo Preview Mode using Kolkata sample data explicitly badged `Demo Data`.
- **No Fake Payments:** Razorpay checkout calls `/api/payments/create-order` and `/api/payments/verify` with HMAC-SHA256 verification. If Razorpay Test credentials are missing, the app reports the missing credentials and never simulates a fake payment success.
- **Private Owner KYC Storage:** `owner-documents` bucket is configured `public = false`. Access is restricted via RLS and short-lived server-generated signed URLs.
