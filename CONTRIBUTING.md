# Contributing to ARA 2990 · Host

Thanks for helping the Host welcome people better at Home Parties.

## Principles
- **Local-first:** no accounts, no tracking, no network calls for user data. Guest names, addresses, allergies and notes stay in the browser unless the user exports them.
- **Trilingual parity (i18n):** every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning and tone. When you add a label, prompt or checklist item in one language, add it in all three in the same change. Keep `README.md`, `README.pt-BR.md` and `README.es.md` in parity too.
- **Host-specific quality:** quantities, timelines and seating advice must be realistic for small homes, mixed ages and dietary restrictions. Prefer forgiving recipes and calm arrival sequences.

## Before you commit
Run the test suite:

```sh
node tests/run.mjs
```

All checks must pass. If you change page structure, update `tests/run.mjs` expectations in the same commit and explain why.

## Changes
- Keep commits small and descriptive (for example, `Add allergen cards to guide`).
- Update `docs/guide.md` and `examples/scenarios.md` when behavior changes, in EN with PT/ES summaries.
- Add a line to `CHANGELOG.md` under Unreleased.
- Do not add dependencies, build steps or external fonts; `index.html` must open directly from disk.

## Accessibility
Labels need text alternatives, color must not be the only signal, and interactive elements must work by keyboard in all three languages.
