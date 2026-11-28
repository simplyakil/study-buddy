# Study Buddy

A small, offline-friendly study app for a 12-year-old (US grades 6–7), built to run in Safari on an
iPad Air 2 (iPadOS 15.8). One self-contained `index.html`, no build step, no accounts, no tracking.
Progress is saved only in the browser's local storage on the device.

## What's in it
- **Math practice** – 10-question rounds: fractions (+ − × ÷), decimals, percents, ratios/unit
  rates, negative numbers, solving for x, order of operations, and a mix. On-screen keypad,
  hint after the first miss, worked steps after the second.
- **English** – spaced-repetition flashcards (vocabulary; reading & writing terms) and grammar
  quizzes (homophones, parts of speech, punctuation, figurative language).
- **My cards** – paste `front - back` lines to make custom flashcards from class notes.

## Use on the iPad
Open the GitHub Pages URL in Safari → Share → **Add to Home Screen**.

## Compatibility notes
Keep code to what Safari 15 supports: no `:has()`, `dvh`, `Array.prototype.at`, `structuredClone`,
or top-level `await`. Avoid global function names that collide with `window` properties (e.g. `top`).

## Status
- 2026-11-28 – First version. Math generators checked by script (24k questions); UI clicked through
  at iPad size in a desktop browser. **Owed:** a check on the real iPad Air 2 / Safari 15.
