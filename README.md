# AI Viral Radar

Research-first X content intelligence dashboard using Next.js, Supabase and Vercel.

## Features
- Daily RSS ingestion from Google News topic searches at 08:30 Asia/Kolkata (Vercel cron).
- URL-based deduplication and Supabase storage.
- Transparent recency/topic/headline scoring and ranked dashboard.
- Outcome backtest based only on recorded performance data.
- No automatic X publishing; a human reviews facts and drafts before posting.

## Setup
1. Create a Supabase project and run `supabase/migrations/0001_initial.sql` in its SQL editor.
2. Import this repository into Vercel.
3. Add `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, and a strong random `CRON_SECRET` as Vercel environment variables. Never expose the service-role key to the browser.
4. Deploy, then test `/api/health`.
5. Trigger ingestion with a GET to `/api/ingest` and header `Authorization: Bearer <CRON_SECRET>`. Vercel cron will run it daily after deployment.

## Backtesting
Run `npm run backtest` after real post outcomes have been entered into `performance_events`. Until a representative sample exists, the result is not evidence of predictive performance. No synthetic data is used.

## Local checks
`npm install`, `npm test`, `npm run build`.

## Limitations
RSS is not the X firehose and does not provide verified X impressions. The score is a transparent heuristic, not a viral prediction. Direct posting and LLM-generated factual claims are intentionally not enabled without appropriate API credentials and human approval.
