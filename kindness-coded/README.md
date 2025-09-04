
# Kindness, Coded (Vercel-ready)

A tiny Next.js app that rewrites harsh text into kinder phrasing with the OpenAI Responses API (streaming).

## Deploy on Vercel (no local tools required)

1. Create a new **GitHub repo** (via the GitHub website).
2. Upload these project files (drag-and-drop is fine).
3. In **Vercel → New Project → Import** your repo.
4. In **Vercel → Settings → Environment Variables**, add:
   - `OPENAI_API_KEY` = your `sk-...` key
5. Click **Deploy**. Open your URL and try it!

## Local run (optional)
```bash
npm install
echo "OPENAI_API_KEY=sk-..." > .env.local
npm run dev
# open http://localhost:3000
```

## Notes
- The `/api/rewrite` route uses Edge runtime and streams text tokens from OpenAI.
- Keep your key **private** (never commit `.env.local`).
