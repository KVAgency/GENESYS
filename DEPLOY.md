# GENESIS — Deployment Guide

## What You Have

A complete full-stack genetic profiling application:
- **React frontend** (Vite) — quiz engine + AI conversational profiling
- **Vercel serverless API** — proxies Claude API calls (keeps your key server-side)
- **Supabase backend** — auth, persistent profiles, Bayesian state, population stats
- **AI Engine** — 3,000+ word system prompt, Bayesian updating, compound detection

## Architecture

```
Browser (React)
    ↓ user answers
Vercel Serverless (/api/chat.js)
    ↓ proxied with API key
Anthropic Claude API
    ↓ response
Browser (Bayesian engine updates)
    ↓ results saved
Supabase (PostgreSQL + Auth + RLS)
```

---

## Step-by-Step Deployment

### 1. Create Supabase Project (Free Tier)

1. Go to https://supabase.com → Sign up / Sign in
2. Click "New Project"
3. Name it `genesis` (or whatever you want)
4. Set a database password (save this)
5. Choose the region closest to your users (EU West for UK clients)
6. Wait for project to spin up (~2 minutes)

**Run the database schema:**
1. In your Supabase dashboard → SQL Editor (left sidebar)
2. Click "New Query"
3. Paste the ENTIRE contents of `supabase/schema.sql`
4. Click "Run" (the green play button)
5. You should see all tables created successfully

**Get your keys:**
1. Go to Settings → API
2. Copy **Project URL** → this is `VITE_SUPABASE_URL`
3. Copy **anon public** key → this is `VITE_SUPABASE_ANON_KEY`

### 2. Get Anthropic API Key

1. Go to https://console.anthropic.com
2. Sign in → API Keys → Create Key
3. Copy the key → this is `ANTHROPIC_API_KEY`

### 3. Deploy to Vercel (Free Tier)

**Option A: GitHub Deploy (Recommended)**

1. Push code to a GitHub repo:
   ```bash
   cd genesis-app
   git init
   git add .
   git commit -m "GENESIS v2.0"
   git remote add origin https://github.com/YOUR_USERNAME/genesis.git
   git push -u origin main
   ```

2. Go to https://vercel.com → Sign up with GitHub
3. Click "Add New Project" → Import your `genesis` repo
4. **CRITICAL — Set Environment Variables:**
   - Click "Environment Variables" before deploying
   - Add these three:
     ```
     ANTHROPIC_API_KEY = sk-ant-...your key...
     VITE_SUPABASE_URL = https://xxxxx.supabase.co
     VITE_SUPABASE_ANON_KEY = eyJhbG...your key...
     ```
5. Click "Deploy"
6. Wait ~60 seconds → your app is live at `genesis-xxxxx.vercel.app`

**Option B: Vercel CLI**

```bash
npm install -g vercel
cd genesis-app
vercel login
vercel --prod
# It will ask you to set env vars — add all three
```

### 4. Custom Domain (Optional)

1. In Vercel → Settings → Domains
2. Add your domain (e.g., `genesis.yourdomain.com`)
3. Update DNS:
   - CNAME record: `genesis` → `cname.vercel-dns.com`
   - Or if apex domain: A record → `76.76.21.21`

---

## Testing Locally

```bash
cd genesis-app
npm install
```

Create `.env.local`:
```
ANTHROPIC_API_KEY=sk-ant-your-key-here
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbG-your-key-here
```

For local dev with the API proxy working, you need to also run Vercel dev:
```bash
npm install -g vercel
vercel dev
```
This runs the app at `localhost:3000` with the serverless function working.

Alternatively, for just the quiz (no AI chat):
```bash
npm run dev
```
This runs at `localhost:5173` — the quiz works fully, AI chat won't work without the API proxy.

---

## Security Notes

- **ANTHROPIC_API_KEY** is ONLY in the serverless function — never sent to browser
- **VITE_SUPABASE_ANON_KEY** is a public key — safe for browser (RLS protects data)
- All user data is protected by Row Level Security — users can only see their own data
- Supabase Auth handles all authentication securely

---

## Cost Breakdown

| Service | Free Tier | Paid |
|---------|-----------|------|
| Vercel | 100GB bandwidth, serverless functions | $20/mo for more |
| Supabase | 500MB DB, 50K auth users, 2GB bandwidth | $25/mo for more |
| Anthropic Claude | Pay per use (~$0.003/1K input tokens, $0.015/1K output) | ~$0.02-0.05 per AI session |

**Estimated cost per user:** AI profiling session = ~$0.03-0.08 (10-15 exchanges with Claude Sonnet). Quiz mode = $0.00 (no API calls).

---

## File Structure

```
genesis-app/
├── api/
│   └── chat.js              ← Vercel serverless (Claude proxy)
├── src/
│   ├── main.jsx             ← React entry
│   ├── App.jsx              ← Router + intro screen
│   ├── lib/
│   │   ├── ai-engine.js     ← AI system prompt + Bayesian engine
│   │   ├── supabase-client.js ← Full data layer
│   │   └── theme.js         ← Design tokens
│   └── components/
│       ├── GenesisQuiz.jsx   ← Quiz engine (30+ questions)
│       ├── AiChatScreen.jsx  ← AI conversational profiling
│       └── AuthScreen.jsx    ← Login/signup
├── supabase/
│   └── schema.sql           ← Full DB schema with RLS
├── .env.example             ← Template for keys
├── vercel.json              ← Deployment config
├── vite.config.js           ← Build config
├── package.json
└── index.html
```

## What Each Piece Does

### AI Engine (`ai-engine.js`)
The 3,000+ word system prompt encodes the full research knowledge. When Claude runs a session:
- Opens with calibration ("tell me about your last 48 hours")
- Reveals chronotype, DRD4 novelty patterns, COMT stress processing simultaneously
- Bayesian engine updates ALL gene probabilities after every exchange
- Conditional probability shifts encode real co-occurrence data
- Response STYLE is diagnostic (verbosity = Met/Met COMT signal)

### Serverless Proxy (`api/chat.js`)
Your Anthropic API key never touches the browser. The Vercel function:
1. Receives chat payload from browser
2. Adds `x-api-key` header server-side
3. Forwards to Anthropic
4. Returns response to browser

### Database (`schema.sql`)
- Row Level Security on every table
- Population stats auto-update via trigger
- `get_full_profile` function returns complete profile as JSON
- AI sessions store full conversation + Bayesian state for continuation
