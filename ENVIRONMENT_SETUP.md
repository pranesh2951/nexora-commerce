# Environment Setup (Windows PowerShell)

## Prerequisites

- Node.js 20+ (verified on v26.13.0)
- npm 10+ (verified on 11.20.0)

## Setup Steps

1. **Install dependencies:**
   ```powershell
   npm install
   ```

2. **Create `.env.local` from `.env.example`:**
   ```powershell
   Copy-Item .env.example .env.local
   ```

3. **Configure Backend Mode:**
   - For **Live Backend**: keep `VITE_ENABLE_DEMO_ADAPTER=false` and ensure your backend services are listening on ports `8080–8088` (or update the `VITE_*_API_URL` variables).
   - For **Offline UI Preview**: set `VITE_ENABLE_DEMO_ADAPTER=true` in `.env.local`.

4. **Run Development Server:**
   ```powershell
   npm run dev
   ```

5. **Typecheck & Production Build:**
   ```powershell
   npx tsc --noEmit
   npm run build
   npm run preview
   ```
