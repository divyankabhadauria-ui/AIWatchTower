# AI WatchTower

Enterprise AI governance platform — **Digital Twin MVP**.

## Stack

- **Frontend:** React + Vite + Tailwind CSS
- **Backend:** Node.js + Express
- **Database:** MongoDB

## Prerequisites

- Node.js 20+
- pnpm
- MongoDB running locally (or a MongoDB Atlas connection string)

## Setup

```bash
# Install dependencies
pnpm install

# Copy environment file and configure MongoDB
cp .env.example .env

# Seed development data
pnpm seed

# Start frontend + API (two processes via concurrently)
pnpm dev
```

- Frontend: http://localhost:3000
- API: http://localhost:3001

## Development Credentials

| Role     | ID        | Password       |
|----------|-----------|----------------|
| Staff    | staff-001 | watchtower-dev |
| Employee | emp-001 … emp-006 | employee-dev |

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/health` | — | Health check |
| POST | `/api/auth/login` | — | Login (staff or employee) |
| GET | `/api/staff/dashboard` | Staff | Organization risk summary |
| GET | `/api/staff/employees` | Staff | Employee list |
| GET | `/api/staff/digital-twin/:employeeId` | Staff | Digital Twin profile |

## Architecture

```
MongoDB → Mongoose models → Express API → React frontend → Digital Twin UI
```

Risk scores are calculated server-side using a transparent rule-based engine in `server/services/riskScoring.ts`.

## What is implemented

- Staff login with role-based API authorization
- Staff dashboard with live MongoDB metrics
- Employee risk ranking
- AI Digital Twin page with risk breakdown
- Seed data for 6 employees with interactions, signals, and policy events

## What is NOT implemented yet

- AI Immune System, Risk Weather, AI Black Box, AI Negotiator
- Production-grade authentication (JWT/sessions)
- Real AI Assistant integration
