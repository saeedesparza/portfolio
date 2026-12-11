# Dev Log — Artifact 1: Portfolio

Running log of AI interactions and the modifications made while building this site, for TCSS 490.

## 2026-10-11

**Tool used:** Claude (Claude Code CLI)

**Prompt / interaction:**
- Shared the assignment page (TCSS 490 Artifact 1 spec) and asked Claude to fetch and summarize the requirements.
- Claude identified the assignment: a front-end-only portfolio with 5 artifact cards (1 live, 4 placeholders), a personal intro, and a dev log — due the same day.
- Claude asked for: display name / GitHub username, intro content, and hosting preference.
- Provided: name (Saeed Esparza), GitHub username (`saeedesparza`), hosting choice (GitHub Pages), and a short personal bio (CS senior at UW Tacoma, into full-stack dev and AI, hobbies: hiking, gym, music).

**What Claude built:**
- `index.html` — full page structure: masthead with name/intro, five artifact cards (card 1 live with links + reflection; cards 2–5 as placeholder project ideas), footer.
- `styles.css` — custom "field notes / trail log" visual theme (hand-picked to tie together hiking + coding + music interests) using Fraunces, Source Serif 4, and JetBrains Mono from Google Fonts; a topographic-contour background texture; staggered card reveal animation; postcard-style card treatment with rotation and stamp badges for "live" vs "planned" status.
- This `devlog.md` file.
- `README.md` with setup/deploy notes.

**Modifications made after AI output:**
- (fill in here as I tweak copy, colors, or placeholder ideas before/after submission)

**Reflection:**
- The actual work was less about writing code and more about being specific with Claude about who I am and what the site should feel like — generic prompts would've gotten a generic result.
- Next step: replace placeholder ideas for Artifacts 2–5 with real projects as they're built throughout the quarter, and log each change here.

## 2026-10-18 — Artifact 2

**Tool used:** Claude Code CLI

**Interaction:** Shared the Artifact 2 spec ("Something You Will Use") and told Claude to do whatever was needed. Claude built the Trailhead Gym Log idea from card 02 in its own repo: [saeedesparza/trailhead-gym-log](https://github.com/saeedesparza/trailhead-gym-log). That repo's `LOG.md` has the full plan and change log.

**Changes here:** Card 02 went from "planned" to "live", with links to the app, repo, and log, plus a reflection.

## 2026-10-24 — Artifact 3

**Tool used:** Claude Code CLI

**Interaction:** Shared the Artifact 3 spec ("AI Inside It"). Chose to extend the gym log with a weekly coach that runs Claude Code headless (`claude -p`), so it costs nothing beyond my plan. It's built in the gym-log repo under [`coach/`](https://github.com/saeedesparza/trailhead-gym-log/tree/main/coach). That repo's `LOG.md` has the plan, the changes, and the verification.

**Changes here:** Card 03 swapped the Riff Sketchpad placeholder for Trailhead Coach (live), with links to the code, a sample review, and the log.

## 2026-11-01 — Artifact 4 (checkpoint)

**Tool used:** Claude Code CLI

**Interaction:** Shared the Artifact 4 spec ("For Someone Else"). Teamed up with Vaughn DeTray. We're building a trail finder for UW Tacoma students, which grew out of my old Trail Finder idea. Claude drafted the team repo docs in [saeedesparza/uwt-trail-finder](https://github.com/saeedesparza/uwt-trail-finder): `PLAN.md` (what we're building, who owns what, branch/PR/merge rules), `LOG.md` (shared log), and a shared `CLAUDE.md` so both of our agents follow the same plan.

**Changes here:** Card 04 went from "Idea: Trail Finder · planned" to "UWT Trail Finder · in progress", with the team, the audience, a progress note for the Nov 1 checkpoint, and links to the repo, plan, and log. Added an "in progress" stamp style.

## 2026-11-15 — Artifact 5 (Week 6 checkpoint)

**Tool used:** Claude Code CLI

**Interaction:** Shared the Artifact 5 spec ("The Moonshot"). Chose to go solo and grow the Trailhead Gym Log and Coach into a full-stack app: accounts, offline-first sync, the coach in the app, and gym friends. Claude scaffolded a new repo, [saeedesparza/trailhead](https://github.com/saeedesparza/trailhead), with `PLAN.md` (milestones split into single-session tasks), `CLAUDE.md`, `LOG.md`, a Vite + TypeScript skeleton with tests, a Supabase schema, and a Pages deploy workflow.

**Changes here:** Card 05 swapped the "AI Pair-Programming Retro" placeholder for Trailhead (in progress), with a Week 6 progress note and links to the repo, plan, and log.

## 2026-11-28 — Artifact 5 (Week 8 checkpoint)

**Tool used:** Claude Code CLI

**Interaction:** Shared the Artifact 5 spec again for the Week 8 checkpoint. Claude checked the Trailhead repo and pointed out that nothing had landed since Nov 15 and M1 (due Nov 22) hadn't started. I chose to build M1 now rather than only update the card. Claude built M1.1–M1.4 in [saeedesparza/trailhead](https://github.com/saeedesparza/trailhead): an IndexedDB store with a sync outbox, the Today/History/Lifts views ported from Artifact 2, merge-style import/export, and a one-tap bring-over from the old gym log. It verified the work with unit tests and a Playwright run in a real browser. It also re-dated `PLAN.md` and cut the friends feed. The repo's `LOG.md` has the details.

**Changes here:** Card 05 got a Week 8 progress note and a "try it" link. The friends sentence is gone from its description. Card 04's "Shipped (Nov 8)" note and live stamp (my earlier edit) are committed separately.

## 2026-12-06 — Artifact 5 (Week 9 checkpoint)

**Tool used:** Claude Code CLI

**Interaction:** Shared the Artifact 5 spec for the Week 9 checkpoint (week 4 of 5). Again nothing had landed since the last checkpoint, so I told Claude to build whatever was needed. In [saeedesparza/trailhead](https://github.com/saeedesparza/trailhead) it built the installable offline app (M1.5), accounts and sync on Supabase (M2), and the coach as a server function with a Coach tab (M3.1–M3.3). It also wrote a show-and-tell script (`DEMO.md`). I gave it a Supabase access token and an Anthropic key, and it set up and deployed the backend. It tested against a real Postgres locally, then against the live project and the deployed site in two browsers. Four bugs were caught before shipping; they're in the repo's `LOG.md`. The coach is deployed, but the Claude API account needs credits before it can write a review.

**Changes here:** Card 05 got a Week 9 progress note, and its status now says "core live".

## 2026-12-11 — Artifact 5 (final)

**Tool used:** Claude Code CLI

**Interaction:** Shared the Artifact 5 spec in the final week and asked Claude to finish it. It found that the remaining work was the scripted demo video, the final log entry, and this card. It wrote `demo/record.mjs` in [saeedesparza/trailhead](https://github.com/saeedesparza/trailhead). The script uses Playwright to record a phone and a laptop against the live site, then ffmpeg to put them side by side with captions and ffprobe to enforce the 60–120 s limit. The first recording showed a "new version is ready" banner on every screen. The cause was a CSS `display` rule overriding the `hidden` attribute, so every visitor had been seeing it since Dec 6. Claude fixed it, added an e2e check that fails without the fix, redeployed, and re-recorded (84 s). The repo's `LOG.md` has the details, including what's still unverified.

**Changes here:** Card 05 is now live, with a Dec 11 "shipped" note, a demo video link, and a reflection.
