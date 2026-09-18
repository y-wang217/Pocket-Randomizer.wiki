<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Working Conventions</h1>
<p>How the project is built, not what it contains.</p>
<h2>Stages and prompts</h2>
<ul>
<li>Work lands as numbered stages, each specced as a written prompt before any code.</li>
<li>Every prompt opens with a <strong>report-before-you-code</strong> section. Questions that could invalidate existing seeds are answered and reviewed first.</li>
<li>Order inside a stage is always: core logic with tests, then simulator, then UI. <strong>UI comes last, every time.</strong> If the feature does not show up in a simulator report, polish does not fix it.</li>
<li>Commit at each checkpoint and stop for review.</li>
<li>Prompts are archived in <code>docs/spec/</code>. A lost prompt is not reconstructed from memory; a reconstruction that drifts on a load-bearing rule is a bug waiting to surface.</li>
</ul>
<h2>Document ownership</h2>
<ul>
<li>One fact, one owner. <code>README.md</code> owns quick start, changelog and the pointer table. <code>docs/balance.md</code> owns every number. <code>docs/generation.md</code> owns draw order and deviations. <code>docs/architecture.md</code> owns the layer diagram. <code>docs/spec/</code> owns prompts.</li>
<li>When a doc stops owning a fact it becomes a pointer, not a copy.</li>
</ul>
<h2>Deviations</h2>
<ul>
<li>Any departure from a prompt is recorded as a numbered deviation in <code>docs/generation.md</code> with its reason, not quietly absorbed.</li>
<li>Same for blacklist and override entries: one comment per entry explaining why it is there, populated from simulator evidence only.</li>
</ul>
<h2>Gates that never move</h2>
<ul>
<li>No <code>core/</code> to <code>ui/</code> imports, no <code>Math.random</code>.</li>
<li>Determinism and stream isolation pass unchanged.</li>
<li>Version guards: an old log throws loudly, naming the axis and both values.</li>
<li>Full suite green, <code>tsc</code> clean, lint clean, seeded output byte identical where the patch is presentation only.</li>
<li>Browser smoke (<code>SMOKE24</code>) plus recorded height baselines. <strong>Chromium smoke has caught bugs every unit test missed</strong>, including a <code>display: flex</code> overriding a <code>hidden</code> attribute so an invisible scrim ate all clicks.</li>
</ul>
<h2>Simulator policies</h2>
<ul>
<li>Every scripted policy heuristic is deterministic and written down in a comment, because it shows up in every future balance report.</li>
<li>Policies are built in opposing pairs so a feature can be falsified rather than admired.</li>
</ul>
<h2>Tooling</h2>

Command | Does
-- | --
npm run sim | headless balance report to stdout and sim-reports/
test suite | unit, property and determinism tests
visual bot | screenshots across every router screen
height baselines | records screen heights against the 390x844 phone budget
bundle measure | size tracking

</body></html><!--EndFragment-->
</body>
</html>