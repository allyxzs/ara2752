# Contributing to ARA 2752 — Wildlife Chronicler · Wolves

Thank you for helping improve this local-first, trilingual wolf chronicling agent.

## Principles
- **Local-first:** the page must work offline from `index.html`, with no account, tracking, analytics or network calls. Drafts stay on the user's device.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. Update all three languages in the same commit and keep the READMEs in sync.
- **Editorial accuracy:** stories must separate observation from inference, quote people fairly, and never publish den or rendezvous locations.

## Before you commit
1. Open `index.html` locally and check the chronicling workflow in EN, PT and ES.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and focused, with a clear imperative message.

## Português
Mantenha o funcionamento local e offline, a paridade EN/PT/ES e a precisão editorial. Rode `node tests/run.mjs` antes de enviar.

## Español
Mantén el funcionamiento local y sin conexión, la paridad EN/PT/ES y la precisión editorial. Ejecuta `node tests/run.mjs` antes de enviar.
