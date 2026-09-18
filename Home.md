<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GYMRUN</h1>
<p>Seeded Pokemon roguelike in the browser. No overworld, no story, no walking. Pick a starter, choose a path of encounters, beat eight gyms or die trying.</p>
<ul>
<li><strong>Repo:</strong> <code>y-wang217/Pocket-Randomizer</code></li>
<li><strong>Stack:</strong> Vite + TypeScript, <code>@pkmn/sim</code> for battles, <code>@pkmn/dex</code> for data, <code>@smogon/calc</code> for AI scoring, static deploy</li>
<li><strong>State:</strong> Stage 4.8 merged. See [[Build State]].</li>
</ul>
<h2>Start here</h2>

If you want | Read
-- | --
Why the game is built this way | [[Design Principles]]
What a run actually looks like | [[Run Structure]]
How a specific system works | [[Systems]]
Where code is allowed to live | [[Architecture]]
Surprises found in the sim engine | [[Engine Notes]]
How the project works on itself | [[Working Conventions]]
What is done and what is not | [[Build State]]


<h2>The one-line version</h2>
<p>The engine is not ours. Showdown's simulator is wrapped, not rebuilt. Everything we wrote sits around it: a seeded run generator, a randomizer that ignores legality, a reward economy, and a headless simulator that plays thousands of runs so balance is measured instead of guessed.</p>
<h2>Things this wiki deliberately does not carry</h2>
<ul>
<li>Balance figures. They move weekly and <code>docs/balance.md</code> owns them.</li>
<li>A stage-by-stage changelog. <code>README.md</code> owns that.</li>
<li>Current-state and open items. <code>docs/README.md</code> owns those, and [[Build State]] is a snapshot, not the source of truth.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>