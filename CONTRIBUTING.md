# Contributing to ARA 2673 — Seasons Chronicler · Clouds

Thanks for helping this small earth & climate agent grow. ARA 2673 is a local-first, trilingual (EN/PT/ES) Seasons Chronicler for the Clouds theme: a dated sky record that reads cloud genera as the handwriting of the turning year.

## Principles

- **Local-first, always.** The agent must work offline from a single `index.html`: no account, no server, no tracking, no required network calls. Favourites, notes and quiz scores stay in the visitor's browser storage.
- **i18n parity.** Every user-facing string exists in English, Portuguese and Spanish with the same meaning. Adding a fact, quiz question or UI label in one language means adding it in all three in the same change.
- **READMEs move together.** When behaviour changes, update `README.md`, `README.pt-BR.md` and `README.es.md` in the same commit or pull request.
- **Seasonal honesty.** Chronicle content must date its observations, name the hemisphere and observing conditions, and never claim a seasonal or climate shift from a single dramatic sky. Transitions are patterns across weeks and years, not anecdotes.
- **No build step.** Plain HTML, CSS and JavaScript only. No dependencies, no bundler, no framework. If a change needs a build to run, it does not belong here.

## Before you commit

1. Open `index.html` in a browser and click through the agent.
2. Switch between EN, PT and ES and confirm every screen is fully translated.
3. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

4. Confirm `docs/banner.svg` still renders and matches the agent's name and theme.
5. Keep commits small and specific: one logical change per commit, with a message that says what changed.

## Content changes

- Long-form guidance lives in `docs/guide.md`; worked examples live in `examples/scenarios.md`. Keep both trilingual: detailed English, substantial Portuguese and Spanish, never a stub.
- Cloud facts should be checkable against standard references (WMO cloud genera and species) and written for a curious non-specialist.
- Record user-visible changes in `CHANGELOG.md`.

## Pull requests

Describe what changed, how you tested it (`node tests/run.mjs` output), and list any new i18n strings in EN/PT/ES. CI runs the same test suite on every push and pull request, and the Pages workflow publishes `main` — a green CI and a working Pages deploy are part of done.
