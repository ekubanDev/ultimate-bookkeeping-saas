# Ultimate Bookkeeping — Enhanced Mobile Edition

A real-time, cloud-based business management system built for small businesses in Ghana. Features inventory management, POS, sales tracking, AI-powered insights, multi-outlet support, and full offline capability.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Core App** | Vanilla JavaScript (ES6), HTML5, CSS3 |
| **React Shell** | React 19, shadcn/ui, Tailwind CSS |
| **Backend** | Python FastAPI |
| **Database** | Firebase Firestore (real-time, offline persistence) |
| **Auth** | Firebase Authentication (email/password, role-based) |
| **AI** | OpenAI GPT-5.2 via Emergent LLM |
| **Mobile** | PWA + Capacitor (Android & iOS) |
| **Hosting** | Firebase Hosting + Google Cloud Run |

## Features

- **Dashboard** — 8 KPI cards, interactive charts, AI-powered insights panel
- **Inventory** — Product management, barcode scanning, stock alerts, min-stock thresholds
- **POS** — Dedicated point-of-sale interface with cart, checkout, and receipt printing
- **Sales** — Single and bulk sales recording, discounts, tax, customer tracking
- **Expenses** — Categorized expense tracking with recurring expense automation
- **Multi-Outlet** — Branch management, consignments, settlements, commission tracking
- **Suppliers** — Supplier management, purchase orders, accounts payable
- **AI Assistant** — Business insights, sales forecasting, and Q&A chat (GPT-5.2)
- **Reports** — Financial reports, PDF/Excel export, invoice generation
- **Offline** — Full offline mode with IndexedDB queue and background sync
- **i18n** — English, Twi (Akan), and French

## Prerequisites

- **Node.js** >= 20.x (use `nvm use 20`)
- **Python** 3.11+ (for backend)
- **Firebase CLI** (`npm install -g firebase-tools`)
- **Android Studio** (for Android builds)
- **Xcode** (for iOS builds, macOS only)

## Getting Started

```bash
# Clone the repo
git clone <repo-url> && cd Ultimate-Bookkeeping-Enhanced-mobile-edition

# Install frontend dependencies
cd frontend && npm install && cd ..

# Set up backend
cd backend && python3 -m venv venv && source venv/bin/activate && pip install -r requirements.txt && cd ..

# Create environment files
cp frontend/.env.example frontend/.env
cp backend/.env.example backend/.env
# Edit frontend/.env and backend/.env with your keys/secrets
```

## Development

```bash
# Start the dev server (builds frontend + Express proxy)
npm run dev

# Start the backend API server
npm run backend

# Build frontend only
npm run build
```

On `localhost`, the app calls the API at `http://localhost:8000` so `/api/*` does not go through Firebase Hosting’s Cloud Run rewrite (which fails locally and can return 500). Run the FastAPI server with `npm run backend` while using `firebase serve`, `npm run dev`, or any static server on another port.

`npm run backend` uses `backend/venv/bin/python` so the API does not accidentally run under Conda or another global Python. If you see `ModuleNotFoundError` (for example `aiosmtplib`), create the venv with Python 3.11 and install dependencies:

```bash
cd backend
python3.11 -m venv venv
./venv/bin/pip install -r requirements.txt
```

Use Python 3.11 for the venv to match CI and avoid wheel compatibility issues with some optional packages.

The package `emergentintegrations` is not published on PyPI and is no longer listed in `requirements.txt`. AI features use the OpenAI SDK when that package is absent. If your environment provides Emergent’s SDK, see `backend/requirements-emergent.txt`.

## Mobile Development

```bash
# Build and sync to native projects
npm run mobile:build

# Open in Android Studio
npm run mobile:android

# Open in Xcode (run pod install first)
cd frontend/ios/App && pod install && cd ../../..
npm run mobile:ios

# Run on connected device
npm run mobile:run:android
npm run mobile:run:ios
```

## Deployment

```bash
# Deploy frontend to Firebase Hosting
npm run deploy

# Deploy backend to Google Cloud Run
npm run deploy:backend
```

## Project Structure

```
├── backend/                  # FastAPI backend (AI, email, scheduling)
│   ├── server.py             # Main API server
│   ├── email_service.py      # Gmail SMTP email
│   ├── scheduler.py          # APScheduler for reports
│   └── Dockerfile            # Cloud Run container
├── frontend/
│   ├── public/
│   │   ├── bookkeeping/      # Core bookkeeping SPA
│   │   │   ├── js/           # ES6 modules (controllers, services, utils)
│   │   │   ├── css/          # Stylesheets (responsive, dark theme, POS)
│   │   │   ├── locales/      # i18n translations (en, fr, tw)
│   │   │   └── sw.js         # Service worker
│   │   ├── assets/icons/     # PWA app icons
│   │   └── manifest.json     # PWA manifest
│   ├── src/                  # React shell (redirects to /bookkeeping/)
│   ├── capacitor.config.ts   # Capacitor native config
│   └── package.json
├── firebase.json             # Firebase hosting & Firestore config
├── firestore.rules           # Firestore security rules
└── memory/PRD.md             # Product requirements document
```

## Environment Variables

### Frontend (`frontend/.env`)
```
REACT_APP_BACKEND_URL=https://your-backend-url
```

### Backend (`backend/.env`)
```
MONGO_URL=mongodb://localhost:27017
DB_NAME=bookkeeping
JWT_SECRET=long-random-secret   # required in production for /api/auth/login
OPENAI_API_KEY=your-key
GMAIL_USER=your-email
GMAIL_APP_PASSWORD=your-app-password
BOOTSTRAP_TOKEN=strong-one-time-setup-token   # optional; see First-Run Setup
CORS_ORIGINS=https://your-domain.com
```

## Commercial First-Run Setup

On a fresh deployment, the app opens a first-run wizard at `/setup`.

### Backend data (MongoDB)

- **API, setup, admin users, and system config** live in **MongoDB** (`MONGO_URL`, `DB_NAME`).
- Bootstrap creates `ubk_system` documents (`setup`, `config`) and an **admin** row in `ubk_users` (bcrypt password).
- **Login API:** `POST /api/auth/login` with JSON `{ "email", "password" }` returns a **JWT** (`access_token`).
- The **report scheduler** reads `products`, `sales`, `expenses`, and `customers` from **MongoDB** (same collection names as before in Firestore).

### Bookkeeping SPA (still on Firebase today)

The **browser app** under `frontend/public/bookkeeping/` still uses the **Firebase client SDK** for Auth + Firestore. Moving **inventory, sales, POS, etc.** to MongoDB requires a **second phase**: replace direct Firestore access with REST (or WebSocket) calls to this API and swap **Firebase Auth** for JWT (or keep Firebase Auth only as identity while data is API-backed).

Until that phase ships, you can keep a Firebase project for the SPA only, or start building API routes that mirror Firestore operations.

### Wizard (end customer)

- **Instance / tenant key** (logical label stored in MongoDB config).
- Business profile + admin email/password (stored in MongoDB).
- **Bootstrap token** — optional `BOOTSTRAP_TOKEN` in env; otherwise an ephemeral token is returned from `GET /api/setup/status`.

Optional: generate a token locally and set it in `.env`:
```bash
npm run generate:bootstrap-token
```

Backend setup / auth endpoints:
- `GET /api/setup/status`
- `POST /api/setup/validate`
- `POST /api/setup/bootstrap`
- `GET /api/public/client-config` (`datastore: "mongodb"`, `firebase: null` after bootstrap)
- `POST /api/auth/login`

The bookkeeping SPA loads `js/app-entry.js`, which prefetches client-config (metadata only once Mongo bootstrap is done).

After successful bootstrap, normal app routes are unlocked and repeat bootstrap attempts are blocked.

For production operations and rollback procedures, see `docs/operations-runbook.md`.

## License

Private — All rights reserved.
