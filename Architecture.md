# Architecture

## Layers

```
src/
  core/       pure, deterministic, zero DOM, fully unit testable
    rng.ts          keyed sub-streams
    run.ts          run state machine
    randomizer.ts   species, ability, moveset, gym teams
    encounters.ts   node and map generation
    rewards.ts      offers, keyed to tier
    items.ts        held item state
    events.ts       event resolution
    economy.ts      currency, pricing, shop stock
    capabilities.ts capability bands
    scoring.ts      run score
    graveyard.ts    faint log
    battle/         adapter over @pkmn/sim (driver.ts, ai.ts)
  ui/         rendering only, no game logic
  data/       every tunable number and table
```

## The rules

1. `core/` never imports from `ui/`. Enforced by test.
2. `Math.random()` is banned. Enforced by lint and test. **Two known holes:** the test glob and eslint's `files: ['**/*.ts']` scope both exclude `.mjs`.
3. Every balance or copy number a tuning pass would touch lives in `data/`. If tuning requires editing `randomizer.ts`, the split is wrong.
4. Core functions take an explicit RNG stream. They never read global state.
5. Presentation flags are unreachable from `core/`. Asserted by test.

## Seams that made later stages cheap

- **`RunPolicy`.** The UI is a policy. A scripted bot is a policy. `playRun(seed, policy, tuning)` completes a full run headless under Node with no DOM. Every new player decision is a method on this interface, which is why the simulator gets each one for free.
- **Segments, not a segment.** `RunState` holds `segments[]` from Stage 1, when there was one.
- **Party, not a starter.** Wipe has always meant "every member fainted", never "the starter fainted".
- **`resolveNode`.** The single path by which a node completes. Rewards, results and captures hang off it. There is no second path.
- **`tier` on `NodeSpec`.** Present and unused from Stage 1, populated at Stage 3.
- **`PARTY_SIZE`.** A constant read everywhere, so raising it was a number change rather than a rewrite.

## previewRun

- `previewRun(seed, contentHash)` produces the entire run topology in milliseconds with no battles simulated: locale offers, routes under each, node types and tiers, wild placement, reward offers, event bands, shop stock.
- It cannot produce anything downstream of a player decision or a battle roll.
- Uses: inspecting a thousand maps without simulating a thousand runs, complete structural bug repros from a seed, and everything Stage 5 seed sharing needs.