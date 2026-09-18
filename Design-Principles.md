<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Design Principles</h1>
<p>Five ideas the codebase actually pays for. If a change breaks one of these, it is the wrong change.</p>
<h2>1. A seed is a promise</h2>
<ul>
<li>Same seed plus same decisions reconstructs the same run, on any machine, forever.</li>
<li><code>Math.random()</code> is banned. Every draw comes off a keyed sub-stream: <code>rng.at('rewards:segment3:node2:offer')</code>.</li>
<li>Keys are stable strings. Never derive a key from turn count, party size or anything the player influences.</li>
<li>Adding a draw creates a new key, so it cannot shift an existing one. Stream isolation is structural, not a convention you test per stage.</li>
<li>The entire map generates at run creation, including branches the player never walks. Lazy draws make roll order depend on behaviour.</li>
<li>Save state stores the seed plus the decision sequence, never derived state.</li>
</ul>
<h2>2. Four version axes, not one</h2>

Axis | Bumps when
-- | --
contentHash | any data table under src/data/** changes. Computed at build, cannot be forgotten
run log version | the decision schema changes: a new logged decision, a reorder, a changed shape
randomizerVersion | draw composition changes
aiVersion | the opponent scorer changes


<ul>
<li>All four live in a <code>versions</code> block in the run log. Replay checks all four and fails loudly, naming which axis mismatched and both values.</li>
<li>Shareable seeds carry their content hash: <code>GYMRUN-b022fc-&lt;seed&gt;</code>. A foreign hash is refused at paste time, before the player commits.</li>
</ul>
<h2>3. The UI presents attributes, never verdicts</h2>
<ul>
<li>No recommendations, no "best" markers, no scores, no ordering that implies ranking, no highlighting a superior option.</li>
<li>No effectiveness against content the player has not reached yet.</li>
<li>One exception: live type effectiveness against the Pokemon currently on the field. That is a fact about the board, not a hint about a decision.</li>
<li>Corollary: omission is uniform across peers. All six stats or none. Hiding four stats to emphasise two is a verdict in disguise.</li>
<li>The player should be able to work out that a move is good. The UI should not tell them.</li>
</ul>
<h2>4. The randomizer randomizes you</h2>
<ul>
<li>Abilities are drawn from the <strong>full</strong> pool, not the species' legal abilities. That is the point.</li>
<li>Movesets are drawn from banded pools, not learnsets. Legality is already fiction here.</li>
<li>Consequence: any heuristic that assumes STAB exists, or reads offence off species typing, is wrong in this game. Offence reads the four slotted moves. Defence still reads species typing.</li>
<li>Consequence: labels derived from base stats (archetypes) are honest. Labels derived from movesets would leak.</li>
</ul>
<h2>5. The simulator is the centrepiece, and balance is not a gate</h2>
<ul>
<li>You cannot balance a roguelike by playing it. <code>npm run sim</code> plays N seeds headless with scripted policies and reports clear rates, diversity, take rates and outlier seeds.</li>
<li>Policies exist in pairs so a feature can be proven: <code>tier-greedy</code> vs <code>tier-averse</code>, <code>catch-greedy</code> vs <code>catch-averse</code>. If the two tie, the feature does nothing yet.</li>
<li><strong>Balance does not block progress.</strong> Record the number, keep building, compare against a pinned benchmark at each release. Mechanics land faster than tables settle.</li>
<li>Determinism, stream isolation, version guards and the test suite gate absolutely.</li>
<li>Benchmark metric is mean gyms cleared. Every row carries its seed prefix, seed count and <code>AI_VERSION</code>. Read down a prefix, never across.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>