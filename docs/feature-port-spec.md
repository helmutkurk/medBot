# Feature port spec: Helmut's medBot → MedBot (iceberg)

Helmut, 2026-11-28. Target repo: `IIICodeChrisIII/MedBot` (Vite + React, Express API, Upstash Redis on Vercel).
Reference implementation: `helmutkurk/medBot` branch `main` (Next.js). Paths in brackets point to the
reference so the behaviour can be copied exactly; the code itself has to be rewritten for your stack.

Ground rules
- Do not touch the disclosure gate, the `recall` tool, trust/emotion or the ledger. Everything below reads from
  the existing `Report` (`src/engine/feedback.ts`) and session data; nothing changes what the patient says.
- Learner data stays in the browser (`localStorage`, wrapped in try/catch, versioned key). Only the leaderboard
  and feedback go to the server (Redis).
- No XP or score is invented: every number comes from the finished report.
- Feature freeze Sat 18:00. Build in priority order; stop at the freeze and ship what is green.
- After each block: `npm run typecheck && npm test`, and a run of the demo script.

Category mapping used below (your 19 `CATEGORIES` → learner domains):
`presenting_complaint` → complaint · `site, onset, character, radiation, associated_symptoms, time_course,
exacerbating_relieving, severity` → symptom · `past_history` → history · `medication` → medication ·
`allergies` → allergy · `family_history` → family · `social` → social · `smoking, alcohol` → lifestyle ·
`ideas, concerns, expectations` → ice · `redFlag: true` facts → red_flags.

---

## P0 — Installable web app (PWA) and mobile layout  [docs/mobile-pwa.md, public/sw.js, app/manifest.ts, components/MobileNav.tsx, components/PwaClient.tsx]

1. **Manifest**: name, short name, `display: standalone`, start URL `/`, theme and background colours from your
   tokens, icons 192, 512, maskable 512 and a 180 apple-touch icon.
2. **Service worker** (`public/sw.js`), shell only:
   - Precache an offline page (`/offline.html`), the manifest and the icons.
   - Runtime-cache only same-origin hashed static assets (Vite `assets/*` JS, CSS, fonts, images), max 80 entries.
   - Never cache `/api/*`, non-GET, cross-origin, audio/video, range requests, query strings or HTML pages.
   - Navigation: network first, fall back to `/offline.html` ("voice, text interviews and creation need a
     connection; your progress is saved on this device").
   - Versioned cache name; on activate delete only older caches of this app. No `skipWaiting` during an
     interview (wait for tabs to close).
   - Do not register in dev (`import.meta.env.DEV`).
3. **Install UI**: button only when `beforeinstallprompt` fired; otherwise short instructions (iPhone: Share →
   Add to Home Screen).
4. **Mobile layout** at 375×812 and 390×844:
   - No horizontal page scroll; 16 px side gutter.
   - Bottom nav with four links (Patients, Learning, Review, Proof), 52 px high, `env(safe-area-inset-bottom)`.
   - Touch targets ≥ 44×44 px, form controls ≥ 44 px high; zoom stays enabled.
   - The board stacks below the student view on narrow screens.
5. **Daily reminder** (opt-in, default off):
   - The learner picks a time; the reminder fires once per local day, only if the daily goal is not met yet.
   - Checked every 30 s and on focus/visibility, with the Notifications API; no push server.
   - Say plainly that it cannot remind while the app is closed.
   - Never ask for notification permission automatically.

Acceptance: Lighthouse "installable"; offline reload of `/` shows the offline page; Cache Storage holds no API
or audio entries; screenshots at both widths with no overflow.

## P0 — Reflection before feedback  [components/Interview.tsx, lib/engine/learner.ts `Reflection`]

After "End interview" and before the drain animation, ask two things:
- "What is your main concern for this patient?" (free text, 1 line)
- "How confident are you that you covered the important points?" (1–5)

Store them with the session. They feed calibration, XP and the "Calibrated" badge.

## P0 — Learner profile and "next patient" recommendation  [lib/engine/learner.ts]

Local `LearnerProfile { version, sessions[], domainMastery, reviewQueue, calibration }`.

1. **SessionResult** saved per finished interview:
   - `id, caseId, personaId, completedAt, mode, reflection`
   - `outcome`: score 0–100, coverage per domain `{found,total}`, red flags `{factId,label,found}[]`,
     communication ratings 0–2 for the six skills below
   - `hintsUsed`, `elapsedMs`, `viva?`
2. **Mastery per domain**: exponential moving average, `value = 0.65*old + 0.35*new` (first observation =
   new). Recompute from all sessions on every save, so retries stay idempotent.
3. **Calibration**:
   - `confidence = (c−1)/4`; `performance = (score/100 + redFlagsFound/total)/2`.
   - Track mean absolute error, mean bias, and "high-confidence misses" (confidence ≥ 4 and a red flag missed).
4. **Difficulty**:
   - `supported` by default.
   - `stretch` when there are ≥ 3 calibrated sessions, mean mastery > 0.7 and red-flag mastery > 0.7.
   - `challenge` when both are > 0.85.
5. **Recommend next** (`recommendNext`):
   - Choose a different case than the last one (interleaving), ranked by `10 × due reviews` plus the number of
     the two weakest domains the case covers.
   - Persona: `supported` picks the most cooperative persona; otherwise the most demanding one (downplayer for
     Frank).
   - Show 2 goals (one per weak domain) and 3 reasons.
6. **`/learning` page** (`#/learning`):
   - Mastery bars per domain and the calibration line ("you rate yourself X points too high").
   - The recommended next patient with a one-click start.
   - "What adapts and why" (the list in `adaptationsActive`).

## P0 — Spaced red-flag reviews  [lib/engine/learner.ts, lib/engine/gamification.ts, app/learning/review]

1. **Scheduling**:
   - A missed red flag enters the queue at stage 0, due in 1 day.
   - Finding it again when due promotes it: stage 1 due in 3 days, stage 2 due in 7, then it leaves the queue.
   - A miss restarts it at stage 0.
   - Finding it before it is due does not promote it.
2. **Daily review page** (`#/review`): 3 cards a day from the queue.
   - Front: "Frank, chest pain: what safety question did you miss?"
   - Back: the fact in lay words plus a suggested question.
   - The learner rates the card again / hard / good / easy, which earns 2 / 3 / 5 / 6 XP.

## P1 — Gamification  [lib/engine/gamification.ts, components/Rewards.tsx]

1. **XP per interview** (shown as a breakdown after feedback):
   - base 20
   - coverage `round(40 × found/total)`
   - red flags `min(40, 10 per flag found)`, +10 if all were found
   - communication 3 per rating point across the 6 skills (max 36)
   - calibration +15 if |confidence − performance| ≤ 0.2
   - viva up to +20, sprint time bonus up to +20
   - minus 5 per hint (never below 0)
   - An interview without a report earns base 10 only.
2. **Levels**: `xpForLevel(n) = round(50 × (n−1)^1.5)`, max level 50. Level chip in the header with a progress bar.
3. **Daily goal and streak**:
   - Daily goal: 1 interview or 3 review cards.
   - Streak: consecutive days with the goal met. Today never breaks it before midnight.
   - One missed day per calendar week is bridged automatically (streak freeze).
4. **Badges** (7):
   - First interview
   - Red-flag hunter: all red flags in 3 interviews
   - Calgary-Cambridge communicator: all 6 skills shown, ≥ 3 rated 2/2
   - Same facts, different person: same case with 2 personas
   - 7-day streak
   - Calibrated: within 20 points in 3 interviews
   - Memory keeper: 10 review cards
5. **Rewards screen** appears only after the report (never during the interview): XP gained, level-up, new badges.

## P1 — Opt-in weekly leaderboard  [lib/server/leaderboard.ts, lib/engine/nickname.ts, app/leaderboard]

1. **Opt-in**: off by default. The learner picks a made-up nickname: 3–20 letters, digits, spaces, `_` or `-`;
   case-insensitive unique; the hint says "not your real name".
2. **Data**: `POST /api/leaderboard {nickname, xp, level}` stores weekly XP (week starts Monday) in Redis.
   - Clamp XP to 20,000 per week.
   - Rate limit: 10 requests per minute per client.
   - The learner can remove their entry.
3. **Display**: top 20 plus your own rank. Rank only on XP.

## P1 — Interview modes  [lib/engine/interview-mode.ts, components/Interview.tsx]

Mode picker on the patient card.
- **Practice**: untimed, hints allowed.
- **OSCE station**:
  - 60 s reading of a short stem (name, age, setting, task); the composer is disabled. Reading can be
    cancelled but not skipped.
  - Then an 8:00 timer.
  - No hints and no board answer key.
  - At expiry: close voice, cancel pending requests, ignore late replies, open reflection.
  - Switching from voice to text keeps the deadline.
- **Red-flag sprint**:
  - 3:00 timer, no hints. Score = red flags found / total.
  - Time bonus `floor(20 × remaining/180 s)` only if all flags were found.
  - "Done" ends it early.

Changing patient or restarting resets timers, hints and the report.

## P1 — Socratic hints (Practice only)  [app/api/hint/route.ts, lib/engine/hint.ts]

`POST /api/hint`:
- **Model input**: the transcript and the names of categories already covered. Never fact contents, case ids
  or locked facts.
- **Output**: one question that nudges ("What else might you want to know about how this affects his work?"),
  never the answer.
- **Request validation**: reject any other mode and unknown fields.
- **Cost**: 5 XP per hint, counted in the session export. A failed hint costs nothing.

## P1 — Calgary-Cambridge coaching with missed cues  [lib/engine/coach.ts, components/CoachPanel.tsx]

Add to your report, next to the existing coaching notes:
1. **Six communication ratings** (0–2), each with one line of evidence:
   - open questions
   - active listening / summarising
   - empathy
   - ICE exploration
   - signposting
   - jargon avoidance

   Seed them from your counts (openQuestions, empathy, jargon, interruptions); an LLM call may refine them.
2. **Missed-cue opportunities**: a patient cue, the student's reply, and a better reply.
   - Both quotes must appear verbatim in adjacent turns at the claimed index.
   - Drop any opportunity whose quote is not found (no invented quotes on stage).
3. **Phase map**: initiating → gathering → explanation/planning → closing, marked only where the transcript
   supports it.
4. **Brief / Detailed toggle**:
   - Brief: score, coverage, one next action.
   - Detailed: everything plus the replay.

## P1 — Annotated replay  [lib/engine/replay.ts, components/AnnotatedReplay.tsx]

Extend your Replay: on the transcript timeline, place chips where facts surfaced (from your `RevealEvent`s),
red-flag markers, ledger flags, phase markers and missed cues. Click a chip to jump to that turn.

## P1 — Viva after feedback  [app/api/viva/route.ts, lib/engine/viva.ts, components/VivaPanel.tsx]

After the coverage numbers, ask one clinical-reasoning question ("What is the most likely diagnosis and what
would you rule out first?").
1. **Generation**: the question generator gets the transcript only, no answer key.
2. **Grading**: grading gets the case facts only after a non-empty answer; it returns a 0–100 score and 2–3
   lines of feedback.
3. **Locking**: the full report, the answer key and the export unlock only after grading, so the answer cannot
   leak into the viva.
4. **Storage**: only the score is kept in the learner profile, never the answer text.

## P2 — Session export  [lib/engine/session-record.ts]

Add mode, hints, elapsed time, viva score, XP breakdown and reflection to your existing JSON history export. The
download happens fully in the browser.

## P2 — "Create a patient for my weak spots"  [lib/engine/creator.ts]

On your case creator, add the button "Target my weak spots": it passes only the two weakest domain labels as a
focus. No learner data beyond those labels goes to the model.

## P2 — Theme: system option without flash  [components/ThemeToggle, app/layout.tsx]

Extend F10 light/dark with "system" (`prefers-color-scheme`). Set the theme from an inline script in
`index.html` before React mounts, so there is no flash.

## P2 — Hosting extras  [lib/server/limits.ts, lib/server/budget.ts, app/feedback, app/privacy]

1. **Rate limits** per client on 10-minute windows: login 5, realtime 6, text 60, feedback 5.
2. **Daily spend cutoff**: estimated USD per UTC day from your cost tracking. Answer 503 with a readable message
   when it is reached.
3. **`/feedback` form**: rating plus text, stored in Redis; readable through an admin code.
4. **`/privacy` page**: synthetic cases only; what is stored where (browser vs. server); no real patient data.

## P2 — Evidence: confidence intervals on the Proof page  [lib/server/eval.ts, app/eval]

Show 95 % Wilson intervals for rates (leak rate, model-student coverage, clean-interview rate), plus n next to
every number. Judges asked for "beyond one lucky run"; the interval makes that visible.

---

## Also from our side: knowledge, not features (personalities excluded)

### K1 — P0 — Voice hardening (your biggest open risk: real microphone untested)  [docs/voice-plan.md, docs/realtime-latency-report.md, docs/voice-bench.md, components/realtime/*]
1. **What we measured** on a real headset with `gpt-realtime`:
   - From `speech_stopped` to first audio: 245–458 ms. Bench p50: 358–543 ms.
   - `gpt-realtime-mini` was not faster (480–570 ms) and contradicted itself in 3 of 4 runs.
   - Most of the felt delay is the end-of-turn wait of voice activity detection (VAD), not the model.
2. **What to copy**:
   - Configurable VAD eagerness (semantic VAD, high eagerness for demos).
   - Pre-warm the session (ephemeral key + WebRTC) while the student is on the patient card.
   - Audio-first turns.
   - A felt-latency meter that measures from end of student speech to first patient audio, shown in your HUD.
3. **Caution**: re-measure on your stack before saying any number on stage. Our numbers are not yours.

### K2 — P0 — Structured anamnesis record for Avelios (hospital IT)  [lib/engine/anamnesis.ts]
1. **The record**: turn your JSON history export into a documented anamnesis with seven sections:
   presenting complaint, history of present illness, past history, medication, allergies, family, social.
   - Each section lists what was documented (from revealed facts) and what is missing (red flags marked).
   - The record carries a completeness %.
2. **FHIR**: add a FHIR-like `Composition` export (`resourceType`, `title`, `subject`, `section[]` with
   `title`, `code.text`, `text`). Label it "FHIR-like, synthetic", not certified FHIR.
3. **Pitch line**: "structured case in, structured anamnesis out". This is the Avelios customer's world (the
   hospital information system).

### K3 — P1 — Case authoring rules for your validator and case creator  [.claude/skills/clinical-case-design/SKILL.md]
1. **Facts**:
   - Atomic: one proposition per fact.
   - Every red flag has explicit **pertinent negatives** (e.g. "no weight loss", "no night sweats") authored as
     facts. This is exactly where your 3 remaining v7 "inventions" came from.
2. **Patient knowledge**: author what the patient would plausibly *not* know, so "I don't know" is a
   case-backed answer rather than an improvisation (medication names vs. "the little white one", lab values).
3. **Clinical audit**: check clinical truth before polishing dialogue.
   - Onset, timeline and medication doses must be consistent.
   - Each fact must have a reason the patient would say it.
4. **Validator checks** for teacher-made cases: each red flag has ≥ 1 pertinent negative; no fact without a
   trigger; no lay text containing jargon from your jargon list; fact count ≤ 40.

### K4 — P1 — Evidence protocol for the Proof page  [.claude/skills/patient-evaluation/SKILL.md, eval/summary.md]
1. **Protocol**:
   - Paired before/after runs on the same seeds and student styles; n ≥ 5 per case.
   - Report failures and timeouts as rows, never drop them.
   - Wilson 95 % intervals (see P2 above).
   - A "clean interview rate": the share of interviews with 0 leaks, 0 contradictions, 0 inventions and 0
     character breaks. Judges understand it in one second.
2. **Labels**: every headline number names the prompt version and the date of the run.

### K5 — P1 — Robust LLM calls on stage  [.claude/skills/llm-integration/SKILL.md, lib/engine/openai.ts, lib/engine/trace.ts, app/usage]
1. **Retries**: retry transient errors (429, 5xx, network) with backoff; never retry 4xx validation errors.
2. **Coach**: split it into 2 parallel compact requests (coverage, communication). If one fails, show the other
   with a "partial" note instead of an error screen; our timeouts went from 4 failures to 0.
3. **Tracing**: metadata only (operation, model, tokens, latency, cost estimate, status; never content) to a
   JSONL file or Redis.
4. **`/usage` page**: spend per operation against the capped key, so nobody burns the key during rehearsals.

### K6 — P1 — Pitch positioning from our competitor research  [docs/research/competitors.md]
1. **Table stakes**: Quesmed OSCE-AI, Geeky Medics, Oscer and Body Interact already sell streaks, flashcards,
   replay, timed OSCE stations, hints and a viva. On their own these features do not count as innovation in
   the pitch.
2. **What none of them shows**: a deterministic disclosure gate (the model never sees locked facts), a live
   iceberg of what the student uncovered, and measured leak/contradiction rates. Lead with these; present the
   learning layer as "and it keeps you coming back".
3. **Answer for "how is this different from Quesmed?"** in one sentence: "They grade the conversation; we prove
   the patient never gives away what you didn't ask for."

### K7 — P2 — Event checklists  [docs/event/*, .claude/skills/demo-polish, submission-check, pitch-3min]
- `risk-register.md` (failure → fallback), `run-of-show.md` (minute-by-minute before judging),
  `devpost-template.md`, `questions-for-organizers.md`.
- Demo-polish rules: a known-good tag to roll back to, a seeded demo account (learner profile with a few
  sessions, so `/learning` is not empty on stage), offline fallback and backup video.
- If you adopt the learning layer, add the seeded-profile step to your demo script.

### K8 — P2 — Tests we found worth having  [.claude/skills/testing-qa/SKILL.md, scripts/smoke*.ts]
- An HTTP smoke test against the production build (every page returns 200; API 401 without the access code;
  `sw.js` and the manifest are served).
- Offline unit tests that stub `fetch` with real OpenAI response shapes for hint, viva, coach and leaderboard.

## Out of scope for the port
- Our cases and patient prompts (your gate and case format stay).
- Our Next.js routes, the guard and the voice stack.
- The brand mascot (your mood faces already cover it).

## Demo integration (3-minute script)
Keep your script. Add one 15-second beat after the report:
- the rewards screen (XP, badge);
- `/learning` showing "next patient: Frank as downplayer, goal: ask safety questions";
- the installed app icon on a phone.

That beat covers "innovation" (adaptive tutor) and "UI/UX" (mobile) without taking time from the iceberg.
