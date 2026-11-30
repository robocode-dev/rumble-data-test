# Changelog

## Unreleased

- Bring the scripts, the result workflow, the result form, the dashboard script and the tests up to the public Rumble, keeping this environment's own page, data, engine pin and registration: each bot is ranked only in the game types it declares, a fault in the Rumble's own data holds a result issue open instead of refusing the batch, a result with an odd completion date is refused alone, a bot's ranking file keeps every game type it plays, bot names are shown as text, and the result form warns never to paste a secret.
- Make catalog-driven ranking publication change-aware, explicitly deploy changed generated site data, expose ranking freshness, and add immutable cumulative month-end snapshots selectable from the dashboard.
