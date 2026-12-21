# Contributing to ARA 2907 — Home Chronicler · Garden

Thanks for helping this local-first, trilingual garden chronicler grow.

## Ground rules
- **Local-first:** no accounts, tracking or network calls for core features. Diary entries, names and photos stay on the device.
- **i18n parity:** every user-facing string exists in EN, PT-BR and ES across `README.md`, `README.pt-BR.md`, `README.es.md` and `docs/guide.md`.
- **Chronicler focus:** bloom diaries, harvest logs, photo points, seasonal comparison and year reviews.

## Develop and test
1. Open `index.html` directly; there is no build step.
2. Run before committing:

   ```bash
   node tests/run.mjs
   ```

3. CI runs the same command on Node 20 for every push and pull request.

## Pull requests
- Small, descriptive commits; update `CHANGELOG.md` for user-visible changes.
- Test narrow (phone) and wide layouts; screenshots welcome.
- Never commit personal data: real diary entries, family names, addresses or photos.
