# Multi-Role Food Delivery Platform

A full food delivery system: a customer website, an admin and seller panel, a rider app, a restaurant staff app, and one FastAPI backend that connects them.

**Project page:** [deliverytemplate.shop](https://deliverytemplate.shop/)

This is the parent repository. Each application lives in its own repository and is included here as a Git submodule.

| Folder | What it is | Built with |
|---|---|---|
| [`server`](https://github.com/vinnamalaSukesh/delivery_fastAPI_backend) | REST API, background jobs, AI assistant | FastAPI, MongoDB (Beanie), Redis, Celery, Qdrant, LangGraph |
| [`user_web`](https://github.com/vinnamalaSukesh/delivery_user_website) | Customer website | Next.js, TanStack Query, Zustand, next-intl |
| [`admin_web`](https://github.com/vinnamalaSukesh/delivery_admin_website) | Super admin, regional admin, seller and store manager panels | Next.js, Leaflet, h3-js |
| [`delivery_boy_app`](https://github.com/vinnamalaSukesh/delivery-boy-app) | Rider app | React Native (Expo), Firebase |
| [`staff_app`](https://github.com/vinnamalaSukesh/delivery_staff_app) | Restaurant staff app | React Native (Expo), NativeWind |
| [`delivery_template`](https://github.com/vinnamalaSukesh/delivery-template) | Project page | HTML, Tailwind CSS |
| [`docs`](docs) | Auth, route access, Redis/Celery and Azure guides | Markdown |

## Architecture

```mermaid
flowchart TB
    subgraph Clients
        UW[Customer website]
        AW[Admin and seller panel]
        RA[Rider app]
        SA[Staff app]
    end

    API[FastAPI backend]

    UW --> API
    AW --> API
    RA --> API
    SA --> API

    API --> M[(MongoDB)]
    API --> R[(Redis: OTPs, config cache, rider locations)]
    API --> Q[(Qdrant: vector search)]
    API -- queue jobs --> C[Celery worker]
    B[Celery beat] -- scheduled jobs --> C
    C --> M
    C --> R
    C --> F[(Firebase Realtime DB)]
    API --> F
    F -- job offers --> RA
    F -- live location --> UW
    API <-- payments and webhooks --> P[Razorpay, Stripe, PayPal]
```

MongoDB is the only service the backend needs in order to start. The others are optional at startup, so the API still boots if one is unavailable, but the features that use it won't work.

## How the main parts work

### Service regions with H3

Regions are sets of [H3](https://h3geo.org/) hexagonal cells instead of a radius or a hand-drawn polygon.

- The super admin selects cells on a Leaflet map. Large cells (resolution 6) give quick coverage, and finer cells (resolution 9) give precise borders.
- Selections made on the map must form one connected group.
- When a region is created or extended, cells that already belong to another region are left out.
- To find the region for a GPS point, the point is converted to a cell and looked up in the region's cells.

Regions are used for region-specific coupons, rider signup and deciding which regional admin can review a rider.

### Rider assignment

1. When an order is ready for pickup, a Celery task searches the Redis geo index within 1 km, then 2 km, then 5 km.
2. Up to 3 of the nearest online riders get the offer through Firebase and a push notification.
3. If nobody accepts within 20 seconds, the next round goes to riders who haven't been asked, for up to 6 rounds.
4. Accepting is a single atomic MongoDB update that only succeeds if the order has no rider, so two riders can't get the same order.

Riders who stop sending updates for 90 seconds are treated as offline. Scheduled jobs reassign an order if its rider goes silent or doesn't pick it up in time.

### Payments

- Razorpay, Stripe and PayPal, chosen in the admin panel, plus cash and wallet.
- Webhooks confirm a payment even if the customer closes the page. Signatures are verified, and orders already marked as paid are skipped.

### AI assistant

A LangGraph workflow classifies each message as discovery or tracking and passes it to the matching agent.

- **Discovery** searches restaurants, dishes and policy documents with Qdrant, combined with database filters such as location and vegetarian-only. It also accepts a photo of a dish.
- **Tracking** looks up the logged-in customer's own orders.

### Sign-in and roles

- Customers and riders sign in with an OTP. Admins and sellers use email and password. Staff use a PIN after the store manager signs in.
- JWT access and refresh tokens, with role checks on protected routes. See [docs/auth.md](docs/auth.md) and [docs/api-access.md](docs/api-access.md).

## Run it locally

**You need:** Python 3.13 with [uv](https://docs.astral.sh/uv/), Node.js 20.9 or later, Docker, and a MongoDB database (local or Atlas; it isn't part of the Docker Compose file).

### 1. Clone with submodules

The submodules use SSH addresses. This command fetches them over HTTPS, so no SSH key is needed:

```bash
git -c url."https://github.com/".insteadOf="git@github.com:" \
  clone --recurse-submodules https://github.com/vinnamalaSukesh/delivery-modules.git
cd delivery-modules
```

### 2. Backend

Create `server/.env`:

```env
DATABASE_URL=mongodb://localhost:27017
DATABASE_NAME=delivery
ALLOW_ORIGINS=["http://localhost:3001","http://localhost:3002"]
JWT_SECRET_KEY=replace-with-a-long-random-value
JWT_REFRESH_SECRET_KEY=replace-with-another-long-random-value
SUPER_ADMIN_EMAIL=admin@example.com
SUPER_ADMIN_PASSWORD=choose-a-password
SUPER_ADMIN_PHONE=9000000000
SUPER_ADMIN_NAME=Admin
# Local development only: every OTP becomes this value
STATIC_OTP=123456
```

If MongoDB runs on your own machine, the Celery containers can't reach it at `localhost`. Use an address both can reach, such as an Atlas connection string.

```bash
cd server
docker compose up -d
uv sync
uv run uvicorn core.main:app --reload --port 8000
```

API docs: `http://localhost:8000/docs`. The super admin account is created on first start.

### 3. Websites

Set `NEXT_PUBLIC_API_URL` to the backend address in a `.env.local` file inside `admin_web` and `user_web`, then in each folder:

```bash
npm install
npm run dev
```

The admin panel runs on port 3001 and the customer website on port 3002.

### 4. Mobile apps

In `delivery_boy_app` and `staff_app`:

```bash
npm install
npm run android   # or: npm run ios
```

The rider app reads `EXPO_PUBLIC_API_URL`, `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` and the `EXPO_PUBLIC_FIREBASE_*` values from `.env`. A phone can't reach `localhost`, so use your computer's network address.

Payment, email, SMS, storage, Firebase and AI model settings are entered in the super admin panel, not in code.

## Current status

**Built:** ordering, rider assignment, live tracking, payments, coupons, gift cards, wallet, table booking, reviews, region management, rider onboarding and review, role dashboards.

**In progress:**
- OTPs are generated, but sending them by SMS (Twilio, MSG91) isn't switched on yet
- Rider payout history screen
- Refunds, and automatic cleanup of unpaid orders
- Orders and reviews pages in the seller panel
- Wider automated test coverage

The AI assistant is turned off when `IS_PRODUCTION=true`, because the current server doesn't have enough memory for it.

## Author

**Sukesh Reddy Vinnamala** · [GitHub](https://github.com/vinnamalaSukesh) · [LinkedIn](https://www.linkedin.com/in/sukesh-reddy-vinnamala-20684320b)
