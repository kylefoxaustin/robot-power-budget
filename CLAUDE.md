# Robot Power Budget — Project Context

## What This Is

A single-page interactive tool arguing one specific point: the "brain" SoC is a rounding error in a robot's power budget compared to motors and actuators. A 40W compute budget on a humanoid is ~2% of high-activity draw; on a pallet mover, less than 1%.

Built to settle the "why are you spending so much energy on the SoC" argument with system architects who don't grok robot mechanics.

Live: `https://kylefoxaustin.github.io/robot-power-budget/` (after GitHub Pages activation)

## Hard Constraints

* Single self-contained HTML file. No build step. No npm. No bundler. No framework.
* Zero runtime dependencies beyond Google Fonts (loaded from CDN).
* No employer references. Don't reintroduce NXP, i.MX, NPU, or any company-specific product naming. The page is deliberately vendor-neutral.
* Engineering blueprint aesthetic. Dark CAD-style grid, cyan wireframes, amber callouts, monospace type, corner brackets. Do NOT replace with "modern" rounded-card UI, purple gradients, or anything that reads as AI-dashboard slop. Think oscilloscope, not Vercel landing page.

## File Structure

```
robot-power-budget/
├── index.html       # the entire app — HTML, CSS, JS all inline
├── README.md        # repo description, deploy instructions
├── LICENSE          # MIT
├── .gitignore
└── CLAUDE.md        # you are here
```

## Architecture (inside index.html)

### Data model

The `ROBOTS` object near the top of the `<script>` block is the source of truth. Two entries: `pallet` and `humanoid`. Each has:

```js
{
  label: "AGV-3T-Ax",
  desc: "AGV / Class III autonomous forklift",
  dof: "DOF: 4 ... ",
  defaultBatt: 25.0,           // kWh, applied on robot switch
  components: [
    { n: "Hydraulic Lift Pump", c: "motor", v: [0, 200, 3500] },
    // n = display name
    // c = class: "motor" | "aux"  (the third class "soc" is reserved for the Brain SoC and synthesized at render time)
    // v = [chargeW, transitionW, activeW]
  ]
}
```

The Brain SoC is not in the components array. It's synthesized in `render()` from `state.socMax * SOC_MODE_FRACTION[state.mode]`, where:

```js
const SOC_MODE_FRACTION = { charge: 0.12, transition: 0.5, active: 1.0 };
```

This models real SoC behavior — deep idle in charging mode (~12% of TDP), partial in transition (~50%), full in active.

### State

```js
state = {
  robot: "pallet" | "humanoid",
  mode: "charge" | "transition" | "active",
  socMax: <5..100>,    // Watts — the slider value
  batt: <0.5..50>      // kWh
}
```

State changes propagate to `document.body.dataset.robot` and `document.body.dataset.mode`. CSS uses those attribute selectors to (a) show the right SVG and (b) trigger the right animations.

### Animations

All CSS keyframes, no JS animation. Each mode has a distinct visual signature:

* charge: charge port pulses amber, LiDAR sweeps slowly, everything else still
* transition: wheels and limbs move slowly, head scans, LiDAR scans faster
* active: full motion (wheels spin fast, limbs swing/step, mast lifts), motor joints turn orange to indicate heat dissipation

Animation routing happens via selectors like `body[data-mode="active"] .leg-L { animation: leg-step-L 1.2s ease-in-out infinite; }`.

### Rendering

`render()` is called on every state change. It:

1. Builds the full row list (components + synthesized SoC row), sorted descending by watts
2. Computes totals, percentages, runtime
3. Writes to the DOM
4. Updates the verdict text in the summary panel

There is no virtual DOM, no framework. Just `innerHTML` and `textContent` writes. Re-renders are cheap.

## Critical Gotchas (already hit, don't redo)

### 1. CSS `transform` vs SVG `transform` attribute don't compose

If an SVG element has `transform="translate(248 165)"` as an attribute, and CSS applies `transform: rotate(15deg)` to the same element, CSS wins and the translate attribute is discarded entirely. The element snaps to (0,0) and rotates from there.

Solution used in this project: wrap the limb. Outer `<g transform="translate(...)">` handles positioning, inner `<g class="arm-L">` (or leg-L/R, arm-R) handles rotation animation. See the humanoid SVG — every animated limb uses this two-layer pattern. Labels live in the outer group so they stay static while the limb swings under them, mimicking how real schematic callouts behave.

If you add a new animated limb, use this pattern. Don't put translate and animation class on the same element.

### 2. CSS specificity for SVG show/hide

The rule `.robot-svg { display: none }` has specificity 0,1,0. A naive `.viewport svg { display: block }` has 0,1,1 and wins, causing both SVGs to render simultaneously (the second one then gets clipped by `overflow: hidden` and appears missing).

Don't add `display: block` to the generic viewport svg rule. The ID-based show/hide rules (`body[data-robot="pallet"] #robot-pallet { display: block }`) are the only display declarations that should win.

### 3. Verdict template literal

The verdict HTML uses backticks with embedded `${...}` expressions and inline `<strong>`/`<span>` tags. Edit with care — a stray backtick or unescaped quote breaks the whole function. If reformatting, keep it as one logical line per branch.

## Design System

### Colors (CSS variables in `:root`)

```
--bg / --bg-2     near-black canvas
--line            #38c4dc   cyan, primary wireframe stroke
--line-dim        cyan @ 35% — secondary strokes and dashed lines
--accent          #ffb547   amber, used for SoC and key highlights
--accent-2        #ff7a45   orange, hot motor indicator in active mode
--warn            #ff4d6d   used sparingly for critical labels
--motor / --aux   bar chart fill colors
```

### Typography

* Display: `Major Mono Display` (header brand only)
* Body: `JetBrains Mono` (everything else)
* Numbers: `font-variant-numeric: tabular-nums` on all numeric readouts

### Component conventions

* Every panel has a `::before` (top-left) and `::after` (bottom-right) corner bracket
* Section headers use `FIG. N — DESCRIPTION // ID` format
* Labels inside the SVG are 8px monospace, all caps for headings (`STEREO CAM`, `WAIST×3`), mixed case for proper nouns (`LiDAR`)

## Common Tasks

### Tune a power number

Edit the `v: [chargeW, transitionW, activeW]` array for the component in the `ROBOTS` object. Save, reload. Done.

### Add a component

Append to the relevant `components[]` array:

```js
{ n: "Component Name", c: "motor" | "aux", v: [charge, transition, active] }
```

It'll auto-appear in the breakdown, sorted by power.

### Add a new robot

1. Add a key to the `ROBOTS` object
2. Add an `<svg class="robot-svg" id="robot-<yourid>" viewBox="0 0 600 600">` block inside `.viewport`
3. Add a toggle button: `<button class="toggle-btn" data-robot="<yourid>">Label</button>`
4. Add a CSS rule: `body[data-robot="<yourid>"] #robot-<yourid> { display: block; }`
5. If the robot has animated limbs, wire animation keyframes the same way as existing ones

### Deploy an update

```bash
git add -A
git commit -m "Tune humanoid leg motor draw"
git push
```

GitHub Pages republishes in ~30 seconds.

## Owner Voice

Kyle signs notes with TTA (Trust the Awesomeness). Match his tone in commit messages, comments, and any docs: casual, technical, direct. No corporate hedging, no marketing voice.

## History

Built collaboratively with Claude in a single claude.ai session (May 23, 2026). Iterations included:

* Initial scaffolding with both robot SVGs, mode animations, breakdown table
* Fix: CSS/SVG transform conflict on humanoid limbs (the "legs floating in top-left" bug)
* Fix: SVG show/hide specificity bug (the "humanoid toggle does nothing" bug)
* Removed vendor-specific naming (i.MX 95, NPU references)
* Renamed compute identifier to "Brain SoC" / "Brain Control"
* Added "Motor Control Electronics" line item so the breakdown holds up to scrutiny on distributed control silicon
* Wrote README, LICENSE, deploy steps for GitHub Pages

TTA
