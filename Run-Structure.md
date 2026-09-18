<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Run Structure</h1>
<h2>The loop</h2>
<ol>
<li>Enter a seed, or take the one offered.</li>
<li>Pick 1 of 3 starters from a curated pool. No duds in the pool.</li>
<li><strong>Per segment (8 of them):</strong>
<ul>
<li>Pick a locale from 2 or 3 offered. This commits the region.</li>
<li>Walk a route: at each step, choose 1 of 2 or 3 nodes.</li>
<li>Take a reward after every battle node. Always 3 cards, one pick, no skip, no reroll.</li>
<li>Fight the gym leader. Gyms pay twice: a guaranteed higher-band move plus a relic-or-gold choice.</li>
</ul>
</li>
<li>Party wipe ends the run. Clearing gym 8 wins it.</li>
<li>Summary screen: seed, gyms cleared, final team, cause of death, graveyard, share text.</li>
</ol>
<h2>Node kinds</h2>
<ul>
<li><strong>Wild battle.</strong> Victory offers a capture.</li>
<li><strong>Trainer battle.</strong></li>
<li><strong>Rest.</strong> Full HP, full PP, status cleared. No tier, no currency.</li>
<li><strong>Shop.</strong> Generated stock, buy any affordable subset, no selling, no reroll.</li>
<li><strong>Event.</strong> Prompt, choices, declarative outcomes. Resolves into one of three capability bands.</li>
<li><strong>Gym.</strong> Not a choice. No tier.</li>
</ul>
<h2>Guarantees enforced at generation</h2>
<ul>
<li>Exactly one wild encounter per segment, reachable on every path.</li>
<li>At least one event node offered.</li>
<li>At least one rest node reachable.</li>
<li>Tiers are spread across a step's options. Three elite options is not a choice.</li>
</ul>
<h2>Progression</h2>
<ul>
<li>No XP, no grinding. Level is a function of segment index, read from <code>data/scaling.ts</code>.</li>
<li>Node choice decides what you get, never how strong you are.</li>
<li>Party slots unlock on gym clears: 3 to start, +1 at gyms 2, 4 and 6, capped at 6. Schedule ships as <code>[3,3,4,4,5,5,6,6,6]</code>.</li>
<li>Attrition is real. HP and PP persist across nodes. Fainted members revive at <code>tuning.reviveHpPercent</code> (0.5), not full. Status clears between nodes.</li>
</ul>
<h2>The eight locales</h2>
<p>Four types each, exact coverage of all 18 types. Dragon, Psychic, Fairy and Steel appear once, everything else twice.</p>

Locale | Types
-- | --
Cave | Rock, Ground, Dark, Steel
Shore | Water, Poison, Ground, Normal
Summit | Flying, Rock, Ice, Dragon
City | Normal, Electric, Poison, Fairy
Forest | Grass, Bug, Fighting, Flying
Ruins | Ghost, Dark, Psychic, Fire
Marsh | Water, Grass, Bug, Ghost
Badlands | Fire, Ice, Electric, Fighting


<ul>
<li>A locale sets the wild species pool and which events appear.</li>
<li>It does not set trainers, shops, rests or tiers. A locale is where you are, not how hard it is.</li>
<li>No locale is offered in two consecutive segments.</li>
</ul>
<h2>Gyms</h2>
<ul>
<li>Eight leaders, each with a fixed type identity. Teams are generated within that type and scale by segment.</li>
<li>Gym identity is shown at locale select, so routing toward a matchup is a plan rather than a surprise.</li>
<li>Gym leaders draw moves at +1 band. That number is the difficulty spike and it lives in <code>scaling.ts</code>.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>