# Lexvera — Legal Document Intelligence (Frontend)

Production frontend for an AI-powered legal document analysis platform.
Connects directly to a FastAPI backend that returns the full `AnalysisResult` payload.

## Stack
React 19 · TypeScript · Vite · Tailwind CSS · shadcn/ui · React Router 7 ·
Axios · Framer Motion · Recharts · React Dropzone · React PDF · Lucide Icons

## Getting started
```bash
npm install
cp .env.example .env   # set VITE_API_BASE_URL to your FastAPI URL
npm run dev            # http://localhost:5173
```
In dev, requests to `/api/*` proxy to `http://localhost:8000` (see vite.config.ts).
Set `VITE_API_BASE_URL` to override.

## Architecture
```
src/
  components/      reusable + landing/ + ui/ (shadcn)
  pages/           route-level pages
  hooks/           shared hooks
  services/        Axios client + analysisService (backend integration)
  types/           AnalysisResult domain model (mirrors backend JSON)
  utils/           formatting + risk helpers
  layouts/         page chrome (MarketingLayout, AppLayout)
  lib/             cn() and low-level helpers
```

## Backend contract
`services/analysisService.ts` is the single integration point. Endpoints assumed:
- `POST /analyze` (multipart `file`) → `AnalysisResult`
- `GET  /analysis/:id` → `AnalysisResult`
- `GET  /analysis/:id/report?format=pdf` → binary report

Adjust the paths there to match your routes.

## Build status
- [x] Landing Page
- [ ] Upload Page
- [ ] Dashboard
- [ ] Clause Details
- [ ] Similar Cases
- [ ] Judge Report
