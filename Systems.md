<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Systems</h1>
<h2>Capture</h2>
<ul>
<li>Offered on every wild victory. <strong>Guaranteed, never rolled.</strong> A capture roll on a seeded run is a punch with no counterplay.</li>
<li>The mon arrives at the level, moveset and held item it was fought with.</li>
<li>Empty slot fills it. Full party means picking a member to replace, and the replaced member is gone. No box, no PC.</li>
<li>Declining is always available and is logged.</li>
<li>The card shows offensive coverage before and after, as a factual readout: "adds Dragon, Steel. Loses Ghost." Never "improves your coverage."</li>
</ul>
<h2>Moves and bands</h2>
<ul>
<li>Every move sits in a base-power band. Shipped cuts: band 1 up to 55, band 2 to 75, band 3 to 95, band 4 above.</li>
<li>An override table handles moves where base power lies: boosting, multi-hit, priority, drain, fixed damage, heavy drawback. Populated from simulator evidence only, one comment per entry.</li>
<li>Multi-hit bands on total power, so a 20 BP move can read band 4. Both numbers must be shown or the badge looks broken.</li>
<li>Status moves are band free, gated by an <code>impact</code> tag.</li>
<li>Segment to band mapping is a weighted distribution in <code>scaling.ts</code>, not a hard step. The starter draws band 1 only.</li>
<li><code>BAND n</code> renders on every move card surface, resolved through <code>bandOfMove</code>.</li>
</ul>
<h2>Move learning</h2>
<ul>
<li>A move reward asks two questions: who learns it, then what it displaces. Both are logged player decisions and consume no RNG.</li>
<li>Which move you give up is the more interesting decision than which you gain.</li>
<li>The displaced move is gone. No relearner, no storage.</li>
<li>An empty slot skips the replacement prompt.</li>
<li>Replacement is confirmed behind an overlay. Nothing permanent happens on a single tap.</li>
</ul>
<h2>Items and backpack</h2>
<ul>
<li><code>RunState.backpack</code> is a flat <code>ItemId[]</code>, capacity <code>party size + 2</code>, and it serializes.</li>
<li>Freely reassignable between members outside battle, locked during battle.</li>
<li>Over capacity forces an explicit discard choice. Nothing is ever silently dropped or refused.</li>
<li>Held items are a curated whitelist, roughly 15 to 25 legible entries, not the full item dex.</li>
<li><strong>Berries are the low denomination.</strong> Consumption is synced off the <code>-enditem</code> protocol line and the berry is destroyed permanently. They carry the early game and get discarded for gear later. That fade is the design.</li>
</ul>
<h2>Rewards</h2>

Tier | Pays
-- | --
Normal | a berry, or a move in the segment's current band
Hard | a move one band up, or a held item
Elite | a move two bands up, or a competitive item, or a currency lump
Gym | keyed by segment, not tier. Strictly better than elite


<ul>
<li>Every offer is exactly 3 distinct options, drawn at map generation from the <code>rewards</code> key.</li>
<li>Elite pools are strictly better entries, not more rolls of the same table. More rolls produce no gradient.</li>
<li>Species rewards are gone. Capture is the acquisition path.</li>
</ul>
<h2>Events, capabilities and relics</h2>
<ul>
<li>Every event names one required capability (<code>cut</code>, <code>surf</code>, <code>strength</code>, <code>rockSmash</code>, <code>fly</code>, <code>waterfall</code>, <code>dive</code>, <code>flash</code>) and carries three outcome sets.</li>
<li><code>resolveCapability</code> returns <code>none</code>, <code>latent</code> or <code>known</code>. Pure, no RNG.</li>
<li>Bands pay differently: <code>none</code> pays a little, <code>latent</code> pays properly, <code>known</code> spawns an encounter with a Pokemon holding a good item.</li>
<li>All three outcomes are drawn at map generation, so RNG consumption is identical regardless of how the party is built.</li>
<li>The map reveals the requirement and your band, never the reward. "Requires Cut. Your party: latent." is an attribute. "Take this, you will do well" is a verdict.</li>
<li><strong>Capabilities are satisfied by relics</strong>: permanent run-scoped passives, no move slot, no backpack cost. This is the third design and the committed one. Two dead versions (HM items, HMs as ordinary attacks) still sit in <code>docs/spec/</code> and will mislead a reader.</li>
</ul>
<h2>Economy</h2>
<ul>
<li>One scalar on <code>RunState</code>. Earned per battle node, scaled by tier, never from rests.</li>
<li>Validated in <code>core/economy.ts</code>. Can never go negative, including through a replayed log.</li>
</ul>
<h2>Score and graveyard</h2>
<ul>
<li><code>core/scoring.ts</code> produces a run score. <code>core/graveyard.ts</code> records every faint with a nickname.</li>
<li>Both feed the summary screen and the shareable result text.</li>
</ul>
<h2>Presentation</h2>
<ul>
<li>Three density modes: Detailed, Simple, Pocket. <strong>No mode removes a fact</strong>; Pocket moves secondary facts behind one tap.</li>
<li>Decision surfaces must fit 390x844 with zero scroll in Pocket. Archive surfaces need only the complete outcome in the first screenful.</li>
<li>Battle feedback is read off the protocol, never recomputed: HP chunk with fading shadow, turn-order jiggle in resolution order, post-resolution flag words (STAB, super effective, crit, miss, contact, priority, berry fired).</li>
<li>Post-resolution flags and the pre-selection effectiveness marker are different things. One is a truth, one is a forecast. Never merge them.</li>
<li>Tutorial is 29 first-run coach marks over eight screens, forcing Detailed per screen rather than per run.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>