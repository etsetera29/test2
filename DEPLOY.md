# AcadCode — Vercel + Neon Deployment Guide
> 100% free. Everything lives inside Vercel + Neon's free tiers.

---

## Stack

| Layer    | Service                              | Free tier              |
|----------|--------------------------------------|------------------------|
| Hosting  | Vercel Hobby                         | Unlimited deployments  |
| Database | Neon Serverless Postgres             | 0.5 GB, 190 hrs/month  |
| Runtime  | Node.js Serverless Functions         | 100 GB-hrs / month     |

---

## Step 1 — Push your code to GitHub

Vercel deploys from Git. Create a repo and push this folder:

```bash
git init && git add . && git commit -m "init"
gh repo create acadcode --public --push
```

---

## Step 2 — Create a Vercel project

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your GitHub repo
3. Click **Deploy** — it will fail (no DB yet), that's fine

---

## Step 3 — Create a Neon database

1. Go to [neon.tech](https://neon.tech) → **Sign up free**
2. Create a project (name it anything, pick the region closest to you)
3. On the dashboard, click **Connect** → copy the **Connection string**
   It looks like: `postgresql://user:pass@ep-xxx.neon.tech/neondb?sslmode=require`

---

## Step 4 — Add DATABASE_URL to Vercel

1. Vercel dashboard → your project → **Settings** → **Environment Variables**
2. Add:
   - **Key:** `DATABASE_URL`
   - **Value:** *(paste your Neon connection string)*
   - **Environments:** Production, Preview, Development ✓ all three
3. Click **Save**

---

## Step 5 — Run the schema

1. Back in Neon dashboard → **SQL Editor**
2. Paste the entire contents of `db/schema.sql`
3. Click **Run** — you should see three tables created: `users`, `sessions`, `scores`

---

## Step 6 — Redeploy

```bash
vercel --prod
```

Or just push a commit — Vercel auto-deploys on every push.

---

## Local development

```bash
npm i -g vercel
vercel link                   # connect local folder to your Vercel project
vercel env pull .env.local    # pulls DATABASE_URL into local env
vercel dev                    # local server at http://localhost:3000
```

---

## File reference

| File                  | Purpose                                         |
|-----------------------|-------------------------------------------------|
| `index.html`          | Entire frontend (static)                        |
| `api/_helpers.js`     | Shared: DB client, auth, CORS, streak logic     |
| `api/login.js`        | POST /api/login                                 |
| `api/register.js`     | POST /api/register                              |
| `api/logout.js`       | POST /api/logout                                |
| `api/me.js`           | GET  /api/me                                    |
| `api/submit.js`       | POST /api/submit                                |
| `api/leaderboard.js`  | GET  /api/leaderboard                           |
| `db/schema.sql`       | PostgreSQL schema — run once in Neon SQL Editor |
| `vercel.json`         | Security headers                                |
| `.env.local`          | Local env template (populated by CLI)           |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `DATABASE_URL is not defined` | Check Vercel env vars — make sure all 3 environments are ticked |
| 500 on any API call after deploy | Run `db/schema.sql` in Neon SQL Editor |
| `vercel dev` can't connect | Run `vercel env pull .env.local` first |
| "already submitted today" on wrong day | Neon uses UTC — expected behaviour |

---

## Free tier limits (Neon)

| Resource       | Free limit        |
|----------------|-------------------|
| Storage        | 0.5 GB            |
| Compute        | 190 hrs / month   |
| Projects       | 1                 |
| Branches       | 10                |

More than enough for a school quiz app with hundreds of users.
