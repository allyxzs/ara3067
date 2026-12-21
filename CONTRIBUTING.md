# Contributing to ARA 3067 — Imaginary Cartographer · Heroes

Thanks for helping the Imaginary Cartographer grow. This is a local-first, trilingual (EN/PT/ES) dreams and fantasy agent: a single `index.html` that runs entirely in the browser, with no server, account or tracking.

## Ground rules
- **Local-first:** never add network calls, analytics, or anything that sends user text off the device. Favorites, notes and quiz score stay in `localStorage`. The page must work offline from a plain file.
- **i18n parity:** every user-facing string must exist in English, Portuguese and Spanish with the same meaning and tone. If you change one language, change all three in the same commit, and keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Role fidelity:** ARA 3067 is the Imaginary Cartographer — keep prompts and imagery about maps, routes, landmarks and heroic fantasy.
- **No build step:** plain HTML/CSS/JS only; do not add bundlers or dependencies.

## Before you commit
Run the test suite:

```sh
node tests/run.mjs
```

All checks must pass. The same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request.

## Making changes
1. Edit `index.html` for behavior or copy; edit the three READMEs together for documentation.
2. Update `docs/guide.md` and `examples/scenarios.md` when usage changes, keeping EN/PT/ES sections aligned.
3. Add a line to `CHANGELOG.md` describing the change.
4. Keep commits small and specific, with messages that say what changed and why.

## Pull requests
Describe the map or journey use case your change improves, list the languages you touched, and confirm `node tests/run.mjs` passes locally.
