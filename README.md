# Social Media Growth Dashboard

One system to keep you posting constantly, growing spotlightpuertorico.com + skool.com/day1, and getting smarter from every post. Built 2026-07-02 · Maintained by OpenClaw (see OPENCLAW_HANDOFF.md).

## Start here: the live dashboard (works anywhere)

**→ https://brian-growth-dashboard.netlify.app** — sign in with your email + password (sent in chat, change it via ⚙️). Works on your phone, laptop, anywhere. Data lives in Supabase and updates live. Full technical details: `CLOUD_ARCHITECTURE.md`.

AI generation on a budget: refills are handled by OpenClaw using your Codex/ChatGPT $20 plan locally (subscriptions can't be called from a website). Optionally paste an OpenAI API key in ⚙️ for instant in-browser generation (~pennies with gpt-4o-mini).

<details><summary>Offline backup: local dashboard (optional)</summary>

**Double-click `START_DASHBOARD.bat`** → opens http://localhost:8765 in your browser.
(Needs Python installed — free from python.org, check "Add to PATH" during install.)
Note: the local version reads the .md files, NOT Supabase — use the cloud dashboard as your daily driver.
</details>

The dashboard reads your files live (refreshes every 15s) and gives you:

- **Queue counts** with red warnings when you're running low
- **Facebook Posts tab** — 📋 Copy → post it → ✅ Mark posted (updates the file AND logs it to post_log.csv automatically — this is how the system "knows when you post")
- **Reel Scripts tab** — 🎥 built-in fullscreen TELEPROMPTER (auto-scroll, speed slider, mirror mode for teleprompter rigs, space = play/pause) + B-roll shot list + copy-paste caption
- **Post Log + Insights tabs** — your performance history and learnings, live
- **✨ Generate buttons** — AI writes a new post or reel script straight into your queue, using your strategy, insights, and posting history. To enable: set the `ANTHROPIC_API_KEY` environment variable (Windows: search "environment variables" → add it), restart the dashboard.

## Your daily process (2 minutes)

1. Open the dashboard → copy a post → post it on Facebook → hit ✅ Mark posted.
2. Recording day? Reels tab → 🎥 Teleprompter → record → grab the listed B-roll → post with the caption → ✅ Mark posted.
3. Queue running low? Hit ✨ Generate (or let OpenClaw refill on its weekly run).

That's the whole job. Everything below runs itself.

## What's where

| Folder | What it is | You touch it? |
|--------|-----------|----------------|
| `01_READY_TO_POST/` | 21 FB posts + 5 reel scripts, always stocked | ✅ Daily — grab & mark POSTED |
| `02_CONTENT_ENGINE/` | Strategy, hooks, B-roll shot library | Once: shoot the B-roll list, paste folder link |
| `03_TRACKING/` | Post log, weekly reviews, learnings | Weekly: get OpenClaw your metrics |
| `04_ACCOUNTS/` | Profiles of all your accounts + voice | Rarely |

## The loop that makes it improve

You post → OpenClaw logs it → Monday it pulls your numbers → writes what worked/what didn't into `insights.md` → next week's batch is written using those learnings. The system compounds.

## What YOU need to do once (setup)

1. **Shoot the 1-hour B-roll list** in `02_CONTENT_ENGINE/b_roll_library.md` — this unlocks every reel edit.
2. **Paste your B-roll folder link** into that same file.
3. **Weekly:** export your Meta insights (or just tell OpenClaw your top/bottom posts) so the learning loop has fuel.
4. Anything in **[brackets]** in a post = add your real detail before posting.

## Handing to OpenClaw

Point it at `OPENCLAW_HANDOFF.md`. It contains the full file map, daily/weekly routines, refill rules, quality bar, and what to escalate to you. Nothing else is needed.
