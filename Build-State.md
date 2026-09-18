# Build State

Snapshot at **11 Sep 2026**. This page goes stale. `docs/README.md` is the source of truth.

## Done

**Stages**
- 0 battle slice, 1 the loop, 2 full run and randomizer, 3 roguelike layer, 4 team building
- 4.5 display pass, 4.5.1 attrition, backpack, move replacement
- 4.6a locales and capture, 4.6b reward ramp and berries, 4.6c relics and capability events
- 4.7 legibility, 4.7.1/4.7.2 legibility and verbosity, 4.8 stakes and progression

**Patches and passes**
- Playtest round 2 patch (turn order, per-move effectiveness, result screen, gym rewards, mobile pass)
- Visual identity V0 through V5, including the scene layer and sprites
- Release C battle feedback visuals, R12 band badge on the shared move card, R7 move explanations across six card surfaces
- Tutorial: 29 coach marks over eight screens
- `contentHash`, `previewRun`, versioned seed strings, unkeyed stream API deleted
- Priority and speed aware AI patch
- Docs pass and the Release 0.5 audit sweep

## Outstanding

**Merge and infra**
- Fast-forward `main` to the integration branch. Not done deliberately, left for review.
- `main` carries nine unrelated failing tests: vertical-budget pixel checks, two summary world checks, threat-readout toggle, resume timeout.
- Strict-trim fix branch unmerged. Presentation patches branch off `main` and exclude its gate until it lands.

**Decisions left open**
- Freeze the `contentHash` or not.
- Keep, retune or revert the AI patch.
- Review the tutorial copy table.
- Type wheel: decided 10 Sep, still unimplemented.
- `balance.md` §14.2: at a 6-a-side engine cap, sizing opponents against a full party and keeping a team-size tier gradient are mutually exclusive.

**Specced, not built**
- Release A: move learning flow (recipient stats, pinned card, cancel, confirm overlay) plus the sim move-scorer fix.
- Release B closeout: battle move buttons through `moveFacts`, plus the type wheel.
- Density modes / Pocket. Prompt written and committed.
- AI difficulty tiers. Prompt and report committed, rulings given.

**Known violations**
- `Math.random` in `scripts/measure-bundle.mjs`, escaping both the test glob and the eslint scope.
- Verdict copy ("best rewards") in `run-map.ts:87`, against the attributes-never-verdicts rule.

**Doc staleness**
- `docs/architecture.md` layer diagram still says Stage 2 will replace `data/mons.ts`. Stage 2 did.
- `docs/generation.md` §9 contradicts itself on `contentHash` composition. Reconcile to the shipped glob over `src/data/**`.
- Two dead capability designs (HM items, HMs as ordinary attacks) still sit in `docs/spec/` and will mislead.

**Balance, recorded not gating**
- Opponent sizing curve assumes about one fewer party member than the player fields.
- Species frequency, berry clog at gym 6 plus, gym currency pick share (re-read after the scorer fix), fight length, lead-select unproven, sample-size adequacy.
- Graveyard records level-now rather than level-at-faint.
- Gym pool narrowed to relic-or-currency, so premium and Choice items arrive only via elite nodes and shop.

**Backlog, untouched**
- Harder encounters. Revives and no free faint recovery. Longer runs feeling like more investment. Leaderboard and daily seed. Scoring inventive results.