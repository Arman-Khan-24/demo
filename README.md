# Basic Login Demo (GitHub + Supabase + Render + Vercel)

## 1. GitHub Push
```bash
cd basic-login-demo
git init
git add .
git commit -m "init: basic login demo"
git branch -M main
git remote add origin https://github.com/<USERNAME>/<REPO>.git
git push -u origin main
```

## 2. Supabase (Auth + DB)
1. Create project at [supabase.com](https://supabase.com).
2. Go to **Project Settings → API** and copy:
   - `Project URL` → `SUPABASE_URL`
   - `anon public` key → `SUPABASE_ANON_KEY`
3. *(Optional for quick demo)*: **Authentication → Providers → Email** → disable **Confirm email** so signup works immediately without email verification.

## 3. Render (Backend)
1. Go to [render.com](https://render.com) → **New + → Web Service** → connect your GitHub repo.
2. Settings:
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
3. **Environment Variables**:
   - `SUPABASE_URL` = your Supabase URL
   - `SUPABASE_ANON_KEY` = your Supabase anon key
4. Deploy and copy your Render URL (e.g., `https://your-app.onrender.com`).

## 4. Vercel (Frontend)
1. Update `API_URL` in `frontend/index.html` to your Render URL, then commit & push to GitHub.
2. Go to [vercel.com](https://vercel.com) → **Add New → Project** → import your GitHub repo.
3. Settings:
   - **Root Directory**: `frontend`
   - **Framework Preset**: `Other`
4. Click **Deploy**.

