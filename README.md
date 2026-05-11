# Vantro Flow

Collections Management SaaS for Indian MSMEs.

## Live URLs
- **Frontend**: https://vantro-flow-frontend.vercel.app
- **Backend**: https://vantro-flow-backend-production.up.railway.app

## Stack
- **Frontend**: React CRA (Vercel)
- **Backend**: Node.js + Express (Railway)
- **Database**: PostgreSQL (Supabase)
- **AI**: Groq API — llama-3.3-70b-versatile

## Structure
```
vantro-flow/
├── backend/    → Express API (deployed to Railway)
├── frontend/   → React app (deployed to Vercel)
├── database/   → SQL schema (run in Supabase)
└── docs/       → Documentation
```

## Quick Start

```bash
# Backend (runs on :3001)
cd backend && npm install && npm run dev

# Frontend (runs on :3000)
cd frontend && npm install && npm start
```

## CSV Upload Format
```
Customer Name,Invoice Amount,Invoice Date,Payment Status
Sharma Industries,50000,2026-04-01,Pending
Kumar Distributors,75000,2026-03-15,Pending
```

## Environment Variables

**backend/.env**
```
PORT=3001
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-service-role-key
GROQ_API_KEY=your-groq-key
```

**frontend/.env**
```
REACT_APP_API_URL=https://vantro-flow-backend-production.up.railway.app
```
