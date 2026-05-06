# MechaniX — On-Demand Vehicle Repair Marketplace

An Uber-style marketplace connecting vehicle owners with skilled mechanics for on-demand roadside and home repairs.

## Architecture

### Monorepo Structure
- `artifacts/web` — React + Vite web dashboard (port 22333, served at `/`)
- `artifacts/api-server` — Express 5 REST API + WebSocket server (port 8080, served at `/api`)
- `artifacts/mobile` — Expo React Native mobile app (port 18115, preview at `/mobile/`)
- `artifacts/mockup-sandbox` — Canvas component preview server
- `lib/db` — Drizzle ORM + PostgreSQL schema and migrations
- `lib/api-spec` — OpenAPI 3.0 specification (source of truth)
- `lib/api-zod` — Auto-generated Zod schemas from OpenAPI spec
- `lib/api-client-react` — Auto-generated TanStack Query hooks from OpenAPI spec

### Tech Stack
- **Web Frontend**: React 19, Vite, TailwindCSS v4, shadcn/ui, Wouter routing, TanStack Query
- **Mobile**: Expo (SDK 54), React Native, expo-router, react-native-maps, expo-location
- **Backend**: Express 5, Drizzle ORM, PostgreSQL
- **Auth (web)**: Clerk (email/password + social providers)
- **Auth (mobile)**: JWT (bcryptjs + jsonwebtoken), stored in AsyncStorage
- **Real-time**: WebSocket server (`ws` package) at `/ws`
- **Payments**: Stripe (configured via `STRIPE_SECRET_KEY` env var)
- **Codegen**: Orval (OpenAPI → Zod + React Query hooks)

## Mobile App (Expo)
Screens:
- `(auth)/login` — Email/password login with JWT auth
- `(auth)/register` — Register as vehicle owner or mechanic
- `(tabs)/index` — Find mechanics: map view + mechanic cards + booking modal
- `(tabs)/bookings` — User booking history with cancel support
- `(tabs)/mechanic` — Mechanic job dashboard (online/offline toggle, accept/reject)
- `(tabs)/profile` — User profile, stats, sign out

Key files:
- `context/AuthContext.tsx` — JWT auth state, AsyncStorage persistence, setAuthTokenGetter
- `components/PlatformMap.native.tsx` — react-native-maps wrapper for native
- `components/PlatformMap.web.tsx` — Web fallback for map view
- `constants/colors.ts` — Design tokens synced from web (orange #f97316 primary, navy dark bg)
- `app/_layout.tsx` — Root layout: setBaseUrl, AuthProvider, AuthGate routing

## Database Schema
All tables in `lib/db/src/schema/`:
- `users` — clerkId, name, email, phone, role (user/mechanic/admin), avatarUrl, passwordHash
- `mechanics` — userId, specializations[], vehicleTypes[], visitCharge, rating, totalJobs, status (online/offline), approved, lat, lng, address, walletBalance
- `bookings` — userId, mechanicId, vehicleType, issueDescription, status, userLat/Lng/Address, visitCharge, finalAmount, paymentStatus, scheduledAt, completedAt
- `payments` — bookingId, userId, mechanicId, totalAmount, commissionRate, adminAmount, mechanicAmount, stripePaymentIntentId, status
- `commission` — rate (platform commission %, default 10%)

## API Routes (all under `/api`)
- `GET /healthz` — health check
- `POST /auth/register` — register with email/password
- `POST /auth/login` — login with email/password  
- `GET /auth/me` — get current user from JWT
- `GET /users/:id`, `PATCH /users/:id` — user profile
- `GET /mechanics` — list mechanics (filter: status, approved)
- `POST /mechanics/apply` — apply as mechanic
- `GET /mechanics/:id`, `PATCH /mechanics/:id` — mechanic profile
- `PATCH /mechanics/:id/status` — toggle online/offline
- `PATCH /mechanics/:id/location` — update GPS location
- `GET /bookings` — list bookings (filter: userId, mechanicId, status)
- `POST /bookings` — create booking
- `GET /bookings/:id` — booking details
- `PATCH /bookings/:id/accept|reject|complete|cancel` — booking actions
- `POST /payments/create-intent` — create Stripe payment intent
- `POST /payments/confirm` — confirm payment + split commission
- `GET /payments/history` — payment history
- `GET /admin/stats` — platform metrics
- `GET|PATCH /admin/commission` — commission rate management
- `GET /admin/mechanics` — all mechanics list
- `PATCH /admin/mechanics/:id/approve|reject` — mechanic approval
- `GET /admin/bookings` — all bookings

## Web Dashboard Pages
- `/` — Public landing page with role-selection CTAs
- `/sign-in`, `/sign-up` — Clerk auth pages (dark themed)
- `/dashboard` — Role-aware redirect (→ /user, /mechanic-dashboard, or /admin)
- `/user` — Find mechanics: map view + mechanic cards + booking modal
- `/user/bookings` — User booking history with cancel
- `/mechanic-dashboard` — Live dashboard: online/offline toggle, accept/reject requests
- `/mechanic-dashboard/history` — Completed jobs + earnings
- `/admin` — Stats overview + commission rate editor
- `/admin/mechanics` — Approve/reject mechanic applications
- `/admin/bookings` — All platform bookings with search
- `/apply-mechanic` — Form to apply as a mechanic

## Real-time WebSocket
- Server at `/ws?room=<roomId>`
- Broadcasts: `location_update`, `new_booking`, `booking_accepted`, `booking_rejected`, `booking_completed`
- Rooms: `global` (all clients), `user_<userId>` (targeted)

## Environment Variables
- `DATABASE_URL` — PostgreSQL connection string (auto-provisioned)
- `SESSION_SECRET` — JWT signing secret
- `CLERK_SECRET_KEY` — Clerk server-side key
- `CLERK_PUBLISHABLE_KEY` — Clerk publishable key
- `VITE_CLERK_PUBLISHABLE_KEY` — Clerk key for frontend
- `STRIPE_SECRET_KEY` — Stripe secret (add to enable payments)
- `PORT` — Server port (set by Replit per artifact)
- `BASE_PATH` — Vite base path (set by Replit per artifact)

## Codegen
Run after changing `lib/api-spec/openapi.yaml`:
```bash
pnpm --filter @workspace/api-spec run codegen
```

## DB Schema Push
```bash
pnpm --filter @workspace/db run push
```

## Design
- Dark/light mode support (defaults to light)
- Orange primary accent (#F97316) — suits the repair/mechanic domain
- shadcn/ui components throughout
- `data-testid` attributes on all interactive elements
