<!DOCTYPE html>
<html>
<body>

<h1>Welcome to the Battlefield 6 Portal SDK Wiki!</h1>

<p>
Battlefield 6 Portal SDK is the toolkit that powers custom experiences inside Battlefield 6 Portal — from simple logic tweaks to full-blown new game modes.
With it you can edit maps, place gameplay objects, script events, and build experiences that play directly through the official Portal browser and servers.
</p>

<hr>

<h2>🔗 Official Resources</h2>
<ul>
  <li><strong>EA Portal Overview:</strong> <a href="https://www.ea.com/en/games/battlefield/battlefield-6/news/portal-101-advanced-creations" target="_new">Portal 101 – Advanced Creations</a></li>
  <li><strong>Portal Builder:</strong> <a href="https://portal.battlefield.com" target="_new">https://portal.battlefield.com</a></li>
  <li><strong>Community Tutorials:</strong> <a href="https://github.com/florentpoujol/battlefield6_portal_tutorials" target="_new">florentpoujol/battlefield6_portal_tutorials on GitHub</a></li>
</ul>

<hr>

<h2>⚙️ Step 1 – Install and Launch the SDK</h2>
<ol>
  <li><strong>Extract</strong> the SDK package you downloaded from the Portal site.</li>
  <li><strong>Run the included Godot executable.</strong> A <em>Project Selection</em> window appears.</li>
  <li><strong>Import the Portal project:</strong>
    <ul>
      <li>Drag the <code>GodotProject</code> folder into the window, or</li>
      <li>Click <strong>Import</strong> and browse manually.</li>
    </ul>
  </li>
  <li><strong>Open the “Battlefield 6 Portal” project</strong> and wait for it to initialize (first load can take a few minutes).</li>
  <li>In the <strong>BFPortal</strong> tab on the right-hand side of the Godot UI, click <strong>Portal Setup</strong> and wait for setup to complete.</li>
</ol>

<blockquote>
💡 <em>Tip:</em> If you open a level and can’t see anything, the geometry is often <strong>above the default camera</strong>. Look up.
</blockquote>

<hr>

<h2>🗺️ Step 2 – Start Editing a Map</h2>
<ol>
  <li>From the <strong>Scene</strong> dropdown, choose <strong>Open Scene</strong> → navigate to <code>/levels/</code> and select a map (e.g. <code>MP_Dumbo</code>).</li>
  <li>Use the <strong>Spatial Editor</strong> to move, rotate, or scale objects.</li>
  <li>Add gameplay entities such as:
    <ul>
      <li><strong>HQ Spawners / Player Spawners</strong> – player entry points</li>
      <li><strong>Combat Areas</strong> – define map boundaries</li>
      <li><strong>AreaTriggers</strong> – drive scripted events</li>
      <li><strong>AI Spawners</strong> – spawn and control bots</li>
      <li><strong>InteractPoints</strong> – trigger interactions or logic</li>
    </ul>
  </li>
</ol>

<hr>

<h2>🧩 Step 3 – Basic Controls</h2>

<table style="width:100%; border-collapse: collapse; margin-top: 10px;">
  <thead>
    <tr>
      <th style="text-align:left; padding:6px; border-bottom:1px solid #444;">Action</th>
      <th style="text-align:left; padding:6px; border-bottom:1px solid #444;">Shortcut / Description</th>
    </tr>
  </thead>
  <tbody>
    <tr><td style="padding:6px;">Move camera</td><td style="padding:6px;"><strong>W A S D</strong> (hold <strong>Right Mouse Button</strong>)</td></tr>
    <tr><td style="padding:6px;">Tilt / Pan</td><td style="padding:6px;">Hold <strong>Right Mouse Button</strong> + move mouse</td></tr>
    <tr><td style="padding:6px;">Move object</td><td style="padding:6px;"><strong>W</strong></td></tr>
    <tr><td style="padding:6px;">Rotate object</td><td style="padding:6px;"><strong>E</strong></td></tr>
    <tr><td style="padding:6px;">Scale object</td><td style="padding:6px;"><strong>R</strong> <em>(use uniform scaling only)</em></td></tr>
    <tr><td style="padding:6px;">Focus selected</td><td style="padding:6px;"><strong>F</strong></td></tr>
  </tbody>
</table>

<p style="margin-top: 12px;">
  Drag objects from the <strong>Object Library</strong> into the 3D Scene.<br>
  Use only assets from the same level tab; cross-level objects aren’t supported.
</p>

<hr>

<h2>📤 Step 4 – Export Your Map</h2>
<ol>
  <li>In the <strong>BFPortal</strong> tab, click <strong>Export Current Level</strong>.</li>
  <li>The tool outputs a <code>.spatial.json</code> file.</li>
  <li>Upload that file to your custom experience via the <a href="https://portal.battlefield.com" target="_new">Portal Web Builder</a>.</li>
</ol>
<p>Each exported file contains your object placements, triggers, and map changes.</p>

<hr>

<h2>💻 Step 5 – Add Gameplay Logic</h2>
<p>Battlefield 6 Portal supports two scripting systems:</p>

<h3>1. Blockly Logic Editor</h3>
<p>Accessible directly in the Portal Web Builder — ideal for visual logic editing and learning fundamentals.</p>

<h3>2. TypeScript Scripting</h3>
<p>For advanced creators:</p>
<ul>
  <li>Edit scripts inline on the Portal Web Tool’s <strong>Script</strong> page, or locally in an editor.</li>
  <li>Reference the <code>index.d.ts</code> file inside the SDK for function definitions.</li>
  <li>Upload compiled scripts back to your Portal experience.</li>
</ul>

<pre><code class="language-ts">
SpawnPlayerFromSpawnPoint();
SpawnObject();
MoveObject();
EnableVFX();
PlaySound();
</code></pre>

<p>Custom AI bots, UI elements, and runtime object manipulation are fully scriptable.</p>

<hr>

<h2>🧠 Step 6 – Learn from Examples</h2>
<p>The SDK includes example “mods” inside the <code>/mods</code> directory:</p>
<ul>
  <li><code>modname.ts</code> → gameplay script</li>
  <li><code>modname.tscn</code> → level / spatial edits</li>
  <li><code>modname.strings.json</code> → localized UI strings</li>
</ul>
<p>Study these to understand structure, logic flow, and file naming conventions.</p>

<hr>

<h2>🌐 Step 7 – Test and Publish</h2>
<ol>
  <li>Upload your <code>.spatial.json</code> and any <code>.ts</code> scripts through the Portal Web Builder.</li>
  <li>Configure game-mode rules, spawn logic, and map rotation.</li>
  <li>Save → Publish → Play. Your creation appears under <strong>Community Experiences</strong> inside Battlefield 6 Portal.</li>
</ol>

<hr>

<h2>📚 Next Steps</h2>
<ul>
  <li><strong>Dive into Tutorials:</strong> <a href="https://github.com/florentpoujol/battlefield6_portal_tutorials" target="_new">florentpoujol/battlefield6_portal_tutorials</a></li>
  <li><strong>Experiment with Scripting:</strong> Review the <code>index.d.ts</code> definitions.</li>
  <li><strong>Join the Community:</strong> Share progress, ask for help, and post discoveries in <a href="https://reddit.com/r/Battlefield6PortalSDK" target="_new">r/Battlefield6PortalSDK</a>.</li>
</ul>

<hr>

<blockquote>
🛠️ <em>This wiki is community-maintained.</em><br>
If you find a missing step or new feature, <a href="#" target="_new">submit a Pull Request</a> to keep the knowledge base accurate.
</blockquote>

</body>
</html>
