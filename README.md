# Student OS

Career interest survey and planning platform for Indian students, based on the **MY Career! Choice! Workbook** framework.

## Features

- 40-pair (80-option) career interest survey mapped to 18 areas (A–R)
- Server-side scoring, confidence indicator, and **freemium paywall** (top 3 free, full A–R for Plus)
- **Email OTP sign-in** with anonymous session merge (dev OTP: `123456`)
- **Student Plus / Family** demo activation (Razorpay-ready billing routes)
- Career plan builder with version history (Plus)
- College shortlist (Plus), campus checklist, money/education modules
- Pricing page, legal/DPDP notices, journey progress bar, PWA manifest

## Quick start

### Prerequisites

- [Node.js](https://nodejs.org/) 22.5 or newer (uses built-in `node:sqlite`; no native addons)

### Development

```bash
cp .env.example .env
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

**Port already in use?** Stop the old Node process, or start on another port:

```powershell
# PowerShell (note: "set PORT=..." is CMD only)
$env:PORT=3001; npm start
```

```bash
npm run start:3001
```

### Production

```bash
cp .env.example .env
# Set NODE_ENV=production in .env
npm install
npm start
```

## Project structure

```
├── public/           # Frontend (HTML, CSS, JS)
├── server/           # Express API + SQLite
│   ├── routes/       # REST endpoints
│   ├── services/     # Scoring logic
│   └── data/         # Career area metadata
├── data/             # SQLite database (created at runtime)
└── Dockerfile
```

## API

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Health check |
| POST | `/api/auth/send-otp` | Send login code |
| POST | `/api/auth/verify-otp` | Verify code + merge session |
| GET | `/api/auth/me` | Current user (Bearer token) |
| PATCH | `/api/auth/profile` | Update profile |
| GET | `/api/billing/plans` | Pricing tiers |
| POST | `/api/billing/activate` | Demo plan upgrade (plus/family) |
| POST | `/api/sessions` | Create anonymous session |
| GET/PUT | `/api/sessions/:id/survey` | Load/save survey answers |
| POST | `/api/sessions/:id/survey/results` | Compute results (min 20 pairs) |
| GET/PUT | `/api/sessions/:id/plan` | Career plan |
| GET/PUT | `/api/sessions/:id/checklist` | Campus visit checklist |

Sessions are identified by a UUID stored in the browser (`localStorage`).

## Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | HTTP port |
| `NODE_ENV` | `development` | `production` enables stricter caching |
| `DATABASE_PATH` | `./data/student-os.db` | SQLite file path |
| `CORS_ORIGIN` | same origin | Comma-separated origins if needed |
| `TRUST_PROXY` | `0` | Set to `1` behind reverse proxy |
| `JWT_SECRET` | (required in prod) | Signs auth tokens |

### Try Plus (development)

1. Sign in with any email → OTP in server console or use `123456`
2. Complete profile → go to **Pricing** → **Get Plus**
3. View **Results** for full A–R breakdown and PDF export

## Docker

```bash
docker build -t student-os .
docker run -p 3000:3000 -v student-os-data:/app/data student-os
```

## License

Private / educational use.
# STUDENT-OS
