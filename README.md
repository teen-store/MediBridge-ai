# MediBridge AI — demo prototype

A responsive React + Vite frontend and Express backend for a fictional doctor/patient health-history assistant. All seeded patient records are fake. Claude calls are real and happen only on the server.

## Requirements
- Node.js 20+
- An Anthropic API key with access to `claude-sonnet-5-5`

## Setup
```bash
npm install
cp .env.example .env
```
Add your key to `.env` (loaded by the backend at startup):
```env
ANTHROPIC_API_KEY=your_real_key_here
PORT=8787
```
**Keep this key server-side. Never prefix it with `VITE_`, commit `.env`, or put it in frontend code.**

Run both services:
```bash
npm run dev
```
Open the Vite URL printed by the client (usually http://localhost:5173). The API runs on http://localhost:8787.

For a production-style single server build:
```bash
npm run build
NODE_ENV=production npm start
```
Then open http://localhost:8787.

## Demo logins
- Doctor: `dr.sharma@medibridge.demo` / `demo123`
- Patient: any 10-digit mobile number / OTP `123456`
- ABHA simulation: any 14-digit number / OTP `123456`

## Included flows
- Doctor dashboard, search, patient record tabs, audit events on record open
- Claude-backed strict-JSON clinical summary, report analysis, and bilingual patient explanation
- Patient explanation is stored as doctor-approved only after clicking **Approve & Send**
- Patient medicines and local reminder toggles, reports/visits, ABHA consent simulation
- Patient-selected AI share summary, explicit consent, QR code and PDF download
- Patient-visible audit log and role-specific navigation

## Important prototype limitations
- Data and audit events are stored in the browser's `localStorage`; this is not a production database or multi-user identity system.
- Demo login and OTP are intentionally hard-coded and are not authentication.
- QR/share URL is a demo artifact, not a hosted, access-controlled medical-record share endpoint.
- ABDM/ABHA is simulated; no real ABDM APIs are called.
- No clinical output is a diagnosis or treatment instruction. Every AI output requires clinician verification.
- Before real use, add proper authentication/authorization, database encryption, audit integrity, consent lifecycle, rate limiting, security review, data retention controls, and applicable Indian health-data/privacy compliance. Do not enter real patient data in this prototype.
