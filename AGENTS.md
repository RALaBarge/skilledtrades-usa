# AGENTS.md

**What to expect:** Static site (one self-contained HTML file per page) for skilled-trades careers, hosted on Cloudflare Workers static assets.
**Entry:** `node scripts/build.mjs` builds `dist/`; deploy with `npx wrangler deploy`.
**Tests:** `node test/quiz-test.js` (quiz scoring sanity checks).
**Docs:** `README.md`.
