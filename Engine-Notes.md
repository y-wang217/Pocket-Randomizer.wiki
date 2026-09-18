# Engine Notes

Findings about `@pkmn/sim` that cost time to discover. Full versions live in `docs/engine-notes.md`.

## Showdown ignores gender ratio

- Gender is assigned by a flat coin flip, not by the species' `genderRatio`.
- GYMRUN's fix is a **relocated draw**, not a new one, so RNG consumption is unchanged.

## Priority was never broken

- `@pkmn/sim` resolves turn order natively, including priority brackets. GYMRUN never computes turn order.
- Reported as a bug in playtest; verified against the raw protocol (slower Snorlax with Quick Attack beats faster Jolteon with Tackle). It was a display problem.
- Rule that came out of it: mark a move as bracket-driven **only when the bracket decided it**. Same-bracket turns stay unmarked. Two systems disagreeing about what counts as priority is worse than one.

## Illegal specs pass straight through

- A species can be handed an ability it can never legally have, and the ability fires normally in battle.
- This is what makes full ability randomization possible without a validation fight.

## The bundle trim is narrower than assumed

- `build-config/trim-sim-data.ts` strips only learnsets, legality data and Pokemon GO data.
- Base stats and every move field survive, so accuracy, priority, flags, secondary chance and boosts need no generated tables.
- The stripped learnsets are the reason a legality-based `latent` capability check needed a generated table, and part of why the design moved to relics.

## AI position

- `core/battle/ai.ts` already uses `@smogon/calc`, so accuracy, multi-hit and boost stages are accounted for. Held item is the gap.
- The AI sits **below seen-knowledge**: no foe moves, ability always null, no bench awareness.
- The null ability is worse than ignorance. The calc silently substitutes the species default, which is a wrong number.
- The opponent has switched on both axes since Stage 4, at roughly 0.46 voluntary switches per battle.
- **Watch out:** the simulator's greedy player policy shares code with the opponent AI, so every historical balance figure was measured against a control that drifts. Greedy is pinned to a fixed feature set and every benchmark row stamps `AI_VERSION`.
- Reference point from the literature: one step of lookahead is worth about 222 Elo, more than every heuristic refinement combined.