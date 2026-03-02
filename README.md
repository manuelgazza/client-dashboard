# Client Dashboard 🖥️

**White-label portal for your automation agency clients.**

## Features

- **Client Login** - Role-based access (Admin, User)
- **Automation Status** - Real-time monitoring
- **Usage Stats** - Run counts, API usage
- **White-Label** - Your branding (logo, colors)
- **Billing** - Subscription status, invoices

## Tech Stack

- **Frontend:** React + Tailwind
- **Backend:** FastAPI (Python)
- **Database:** PostgreSQL (from Industrial OpenClaw)

## Architecture

```
┌─────────────────────────────────────┐
│         Client Dashboard               │
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐    │
│  │   Auth (JWT + Roles)        │    │
│  │   - Client Admin            │    │
│  │   - Client User             │    │
│  └─────────────────────────────┘    │
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐    │
│  │   Dashboard Widgets         │    │
│  │   - Active Automations     │    │
│  │   - Usage Charts           │    │
│  │   - Recent Activity        │    │
│  └─────────────────────────────┘    │
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐    │
│  │   Settings                   │    │
│  │   - Profile                 │    │
│  │   - API Keys                │    │
│  │   - Webhooks               │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/clients` | List clients |
| POST | `/api/clients` | Create client |
| GET | `/api/clients/{id}/usage` | Get usage stats |
| GET | `/api/clients/{id}/automations` | List automations |

## Quick Start

```bash
cd client-dashboard
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your settings
uvicorn app.main:app --reload
```

## Status

 setup
- [- [ ] Project ] Auth system
- [ ] Dashboard UI
- [ ] Usage tracking
- [ ] White-label config
