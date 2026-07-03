# Cloud Architecture — Live Dashboard

Deployed 2026-07-02. **The cloud stack is now the source of truth for content queues and the post log.** The markdown files in this folder remain the source of truth for strategy, voice, hooks, and B-roll.

## The stack

| Piece | What | Where |
|-------|------|-------|
| Dashboard | Static single-page app, accessible anywhere, login required | **https://growth-os-colby.netlify.app** |
| Hosting | Netlify site `growth-os-colby` (team: "spotlight Pr" / jettcroftmusic), siteId `6757e9cf-24b4-4bf4-afa6-d8535743c13a`. ⚠ Old site `brian-growth-dashboard` (team realspotlightpr) is RETIRED — that team ran out of credits and deploys are disabled there. | app.netlify.com/projects/growth-os-colby |
| Database + auth | Supabase project `growth-dashboard` (ref `cxkhtqledpbinocdntdl`, org: Spotlight PR) — separate from `spotlight-pr-production`, $0/mo | https://cxkhtqledpbinocdntdl.supabase.co |
| Login | Supabase email/password: **marquemedialtd@gmail.com** (Colby). Row-level security denies data to any other account, even if one gets created | password known to Colby; change via ⚙️ in the dashboard |

## Database schema (Supabase, `public` schema)

- **content_items** — the queue. Columns: `code` (FB-001/REEL-001), `kind` (post/reel), `pillar` (P1–P5), `status` (READY/POSTED/ARCHIVED), `body` (posts), `script`/`broll`/`caption`/`post_to` (reels), `needs_personalization`, `source`, `posted_at`.
- **post_log** — one row per published post; same columns as the old CSV (reach, likes, comments, shares, link_clicks, earnings_note, rating_1to5, learnings).
- **insights** — dated learnings (`kind`: hypothesis/proven/note, `content`).
- **competitors** — tracked accounts (`name`, `handle`, `platform`, `url`, `niche`: pr-discovery/ai-business/personal-brand, `notes`).
- **competitor_content** — their winning posts (`competitor_id`, `url`, `format`, `hook`, `summary`, views/likes/comments, `why_it_won`, `status`: new→modeled). `content_items.modeled_on` links generated content back to the winner it was modeled on.

RLS on all tables: full access only when the JWT email = marquemedialtd@gmail.com.

## Dashboard v3 additions (2026-07-02)

- **goals** table (single row, id=1): `north_star`, `money_goal`, `money_now`, `deadline`, `focus_notes`. Edited via the 🎯 Goals modal; injected into EVERY AI prompt (generation, modeling, coach) so all output steers toward the current goal. OpenClaw: read this first in any session, and update `money_now` when Colby reports earnings.
- **🧠 AI growth plan** (coach): analyzes goals + queue + top/bottom performers + competitor pipeline and returns the 5 highest-leverage moves for the week; savable to `insights`. OpenClaw should produce the same analysis in its Monday review.
- **Reel length strategy:** FB needs 60s+ to monetize → long scripts (170–230 words) are the default and get a "✓ FB monetizable" badge. Shorter cuts (15–40s) are allowed as IG tests — see insight H7. Track results per platform and shift the mix toward what wins.
- Owner name is **Colby** everywhere in the platform.

## Dashboard v2 ("Growth OS", deployed 2026-07-02)

- **⚡ Today screen** (home after login): computed next actions — which post to publish for the current time slot (morning=P1/P5, midday=P2/P3/P4, evening=best), today's reel with one-tap teleprompter, competitor winners awaiting modeling, queue-refill and stale-metrics warnings. Plus queue chips and navigation tiles.
- **🔍 Competitors tab**: track accounts per niche → log their winning content (hook, structure, stats) → "✨ My reel/post version" has AI identify the psychological mechanism behind the winner and write an original piece using the same mechanism in Colby's voice (never copying wording), auto-queued with a `modeled` trail.
- Posts/Reels tabs have pillar filter chips + per-pillar account routing badges.

## How the pieces behave

- Dashboard reads live from Supabase (refresh every 30s + on every action).
- **✅ Mark posted** → sets `status='POSTED'` + `posted_at`, inserts a `post_log` row. This is how the system knows when/what was posted.
- **✨ Generate** → optional, browser-side OpenAI call (gpt-4o-mini, ~pennies). Colby pastes an OpenAI API key in ⚙️; it lives only in that browser's localStorage. Without a key, refills are OpenClaw's job (see below).
- The publishable/anon key embedded in index.html is safe to expose by design; RLS is the security boundary. The service_role key is NOT used anywhere — never put it in the frontend.

## AI generation — the affordable route (Codex, $20/mo)

A ChatGPT/Codex subscription can't be called from a deployed website (no API access) — it works locally via the Codex CLI. So:

- **OpenClaw runs generation locally using Codex CLI** (covered by the existing $20/mo ChatGPT plan): draft content following `02_CONTENT_ENGINE/strategy.md`, `hooks_library.md`, current `insights` rows, and recent `post_log` hooks — then insert into Supabase (below).
- Optional fallback: OpenAI API key in the dashboard's ⚙️ for instant in-browser generation (gpt-4o-mini ≈ $0.001/post).

## OpenClaw: reading/writing Supabase

Authenticate as Colby (his login passes RLS), then use PostgREST:

```bash
SUPA=https://cxkhtqledpbinocdntdl.supabase.co
ANON=sb_publishable_fEfZkoqtrNJa11JtxEyS8Q_Ru5N1u-t   # public key, safe here

# 1) Get a token (ask Colby for the password or store it in a local .env, never in this repo)
TOKEN=$(curl -s "$SUPA/auth/v1/token?grant_type=password" -H "apikey: $ANON" \
  -H "Content-Type: application/json" \
  -d '{"email":"marquemedialtd@gmail.com","password":"<PASSWORD>"}' | jq -r .access_token)

# 2) Read queue state
curl -s "$SUPA/rest/v1/content_items?status=eq.READY&select=code,kind,pillar" \
  -H "apikey: $ANON" -H "Authorization: Bearer $TOKEN"

# 3) Insert a new post (refill)
curl -s "$SUPA/rest/v1/content_items" -H "apikey: $ANON" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code":"FB-022","kind":"post","pillar":"P2","body":"...","source":"openclaw-codex"}'

# 4) Weekly: update metrics on a log row
curl -s "$SUPA/rest/v1/post_log?code=eq.FB-001" -X PATCH \
  -H "apikey: $ANON" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"reach":12500,"likes":340,"comments":210,"rating_1to5":5}'

# 5) Add an insight
curl -s "$SUPA/rest/v1/insights" -H "apikey: $ANON" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"kind":"proven","content":"..."}'
```

Queue minimums unchanged: 15 READY posts / 4 READY reels; refill to 21 + 5 weekly per strategy.md ratios. Codes continue the sequence (FB-022…, REEL-006…).

## Redeploying the dashboard UI

`cloud_dashboard/index.html` is the whole frontend. To ship a change: edit it, zip it, and drag-drop onto app.netlify.com/projects/growth-os-colby/deploys. No build step.

## Dashboard v5 additions (2026-07-03) — English/Spanish copy

- `content_items` gained `body_es`, `script_es`, `caption_es` columns.
- Every post and reel card has a **🌐 ES / 🌐 EN** toggle. First tap on ES translates via AI (Puerto Rican Spanish, voice/emojis/links/hashtags preserved) and CACHES the result in the DB — instant after that. Copy, caption, and teleprompter all follow the displayed language; per-card choice remembered in the browser.
- Needs the OpenAI key in ⚙️ for on-demand translation. **OpenClaw: pre-fill the `_es` columns via Codex when refilling queues** so translations are ready before Colby ever taps — especially P2/P3 Spotlight content, where Spanish is the natural first language of the audience.

## Dashboard v4 additions (2026-07-03) — Voice Coach

- **🎙️ Orb** (floating button, bottom-right after login): tap to talk. Audio → OpenAI Whisper (`whisper-1`) → gpt-4o-mini with vision → spoken reply (browser TTS, toggleable). Runs entirely on Colby's OpenAI key from ⚙️ (browser localStorage).
- **📷 Photo → reel**: attach a photo of wherever Colby is; the coach uses what it sees to pitch reels he can film on the spot. When it outputs a script in the standard POST_TO/SCRIPT/B-ROLL/CAPTION format, an "➕ Add to reel queue" button inserts it into `content_items` (`source='voice-coach'`).
- Requires HTTPS + mic permission (both satisfied on the Netlify URL, works on phones).

## Legacy local version

`dashboard/server.py` + `01_READY_TO_POST/*.md` still work as an offline backup, but they do NOT sync with Supabase. To avoid two sources of truth: **use the cloud dashboard.** The md queue files are now a frozen snapshot of the launch batch.
