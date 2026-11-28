# 9-ball-app

A single-page SvelteKit app (Svelte 5 runes, TypeScript, Bootstrap 5) that keeps score for an APA-style 9-ball match between two players on one phone.

## Commands

- `npm run dev` starts the dev server.
- `npm run check` runs svelte-check with strict TypeScript settings. It must report 0 errors and 0 warnings.
- `npm run format` formats everything with Prettier. `npm run format:check` only reports.
- `npm run build` writes a static site to `build/` with adapter-static. `npm run preview` serves it.

## Files

- `src/routes/+page.svelte` holds the match state and scoring logic.
- `src/lib/match.ts` defines the match types, a new match and rack, and saving to localStorage. Bump `STORAGE_KEY` if the saved shape changes incompatibly.
- `src/lib/components/GameSetup.svelte` is the setup form: two names and a race target per player, 14 to 100.
- `src/lib/components/Ball.svelte` draws one tappable ball.
- `src/routes/+layout.svelte` loads Bootstrap from npm and `src/app.css`, which sets the font, the `--felt` color, and the `.btn-felt` button.
- `src/routes/+layout.ts` turns off SSR and turns on prerendering, so the page renders only in the browser and can read localStorage while it sets up.
- `src/app.html` sets `data-bs-theme` from the system light or dark setting.

## Scoring rules

- Balls 1 to 8 score 1 point and the 9 scores 2. The first player to reach their own race target wins.
- Tapping a ball cycles on table, made, dead. A second tap on the same ball within 400 ms is ignored. Tapping the 9 opens a confirmation dialog; confirming ends the rack at once, so a made 9 is never shown and only "Undo 9-ball" takes it back.
- "End match" needs a second tap within 3 seconds, then returns to setup with the names and race targets kept.
- Making the 9 ends the rack. Balls left on the table count as dead, and the player who made the 9 breaks the next rack.
- Dead balls are one shared match total.
- Each made or dead ball records whose turn it was. The opponent cannot change it during the same rack. Un-making a ball takes the points back from the player who made it.
- The first player listed breaks the first rack. An inning ends only when that player's opponent ends a turn. Making the 9 never ends an inning, so an inning in progress carries into the next rack.
- The opponent's made and dead balls are shrunk inside a dashed ring, with an outlined badge showing the opponent's initial.
- After a win, balls can only be un-made, and the bottom bar shows the winner and New Game instead of End Turn.
- "Undo 9-ball" restores the match from before the last 9 until the next ball tap or End Turn.
- Open tabs follow each other's saves through the `storage` event.

## Testing

Test in a browser at phone width (about 400px). There are no automated tests.
