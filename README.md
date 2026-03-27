# D308 Study Lab

Free AI-powered study app for the WGU D308 (ITSW 3034) Mobile Application Development OA.

## Deploy to Railway (5 minutes)

1. Push this folder to a GitHub repo (or use Railway's direct deploy)
2. Go to [railway.app](https://railway.app) → **New Project** → **Deploy from GitHub**
3. Add one environment variable:

   | Variable | Value |
   |----------|-------|
   | `ANTHROPIC_API_KEY` | Your key from console.anthropic.com |

4. Go to **Settings → Networking → Generate Domain**
5. Done. Share the URL with students.

Everything works from a single URL — no CORS config, no second service.

## What's Included

- 🃏 **Flashcards** — 30+ cards across all 6 competencies with spaced repetition
- 📝 **Quizzes** — 24-question bank, randomized 10-question sets, score tracking
- 📖 **Study Guide** — Full reference organized by OA competency weights
- 🤖 **AI Tutor** — Claude-powered chat locked to D308 topics
- 💬 **Community Tips** — Ranked advice from Reddit/DegreeForum
- 📊 **Progress** — Readiness gauge and per-competency mastery tracking

## Without an API Key

If you skip the `ANTHROPIC_API_KEY`, everything except the AI Tutor works.
Students still get flashcards, quizzes, study guide, tips, and progress tracking.

## Cost

AI Tutor is rate-limited to 30 requests/hour/IP. Using Claude Sonnet,
expect ~$0.01-0.03 per student per study session. A class of 50 active
students runs roughly $5-15/month.

## Adding Content

Edit `public/index.html` and find these arrays:
- `QUIZ_BANK` — add quiz questions
- `COMPETENCIES` → `topics` — add flashcard/study content
- `COMMUNITY_TIPS` — add student advice

Push changes and Railway auto-deploys.

## Files

```
d308-study-lab/
├── server.js          Express server (serves app + proxies AI)
├── package.json       Dependencies
└── public/
    └── index.html     Complete study app (single file)
```
