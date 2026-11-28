# Study Buddy

A small, offline-friendly study app for a 12-year-old (US grades 6–7), built to run in Safari on an
iPad Air 2 (iPadOS 15.8). One self-contained `index.html`, no build step, no accounts, no tracking.
Progress is saved only in the browser's local storage on the device.

## What's in it
- **Story mode – "The Big Family Reunion"** – 15 episodes in a warm family-comedy style, hosted by an
  original auntie character (Auntie Pearl). Each episode is a 10-question round; 6+ earns a star
  and unlocks the next episode. XP, levels with family titles, combo streaks, coins, and a hat shop.
  All characters are original. Do not add real people's names or copyrighted characters.
- **Season 2 – "The Family Road Trip"** – 12 harder math episodes (grades 7–8): mixed numbers,
  exponents, proportions, tax/tips/sales, percent change, area/perimeter, circles, mean/median/range,
  distributive property, two-step equations with negatives, speed/distance/time. Unlocks after
  Season 1 or at 10 Season 1 stars. Since 2026-11-28 all episodes are unlocked by default; Grown-ups can lock them again.
- **Math practice** – 10-question rounds: fractions (+ − × ÷), decimals, percents, ratios/unit
  rates, negative numbers, solving for x, order of operations, and a mix. On-screen keypad,
  hint after the first miss, worked steps after the second.
- **English** – spaced-repetition flashcards (vocabulary; reading & writing terms) and grammar
  quizzes (homophones, parts of speech, punctuation, figurative language).
- **My cards** – paste `front - back` lines to make custom flashcards from class notes.

## Grown-up tracking
Every activity's start, finish, or early quit is logged with score and active time. See
**👤 Grown-ups** on the home screen (PIN-protected), or set up live rows in your own Google Sheet:
[docs/progress-tracking.md](docs/progress-tracking.md). The student's name is entered on the device
and never stored in this repo.

## Use on the iPad
Open the GitHub Pages URL in Safari → Share → **Add to Home Screen**.

## Compatibility notes
Keep code to what Safari 15 supports: no `:has()`, `dvh`, `Array.prototype.at`, `structuredClone`,
or top-level `await`. Avoid global function names that collide with `window` properties (e.g. `top`).

## Status
- 2026-11-28 – Live Google Sheet tracking set up for the family (sheet + Apps Script web app,
  email on each start, finish, or quit). Verified end to end from the app in a desktop browser:
  rows landed and the test email arrived. **Owed:** first real session on the iPad Air 2.
- 2026-11-28 – Season 2 + 11 harder math topics, name personalization (stored on device only),
  activity log, PIN-protected grown-up progress view, share report, optional Google Sheet sync.
  84k generated questions checked by script; flows clicked through at iPad size in a desktop
  browser. **Owed:** real iPad Air 2 check; Google Sheet sync not yet tested against a live sheet.
- 2026-11-28 – Game layer and family-comedy theme added. Playtested episode flow, stars, unlocks,
  level-up and coins in a desktop browser at iPad size. **Owed:** a check on the real iPad Air 2.
- 2026-11-28 – First version. Math generators checked by script (24k questions); UI clicked through
  at iPad size in a desktop browser. **Owed:** a check on the real iPad Air 2 / Safari 15.
