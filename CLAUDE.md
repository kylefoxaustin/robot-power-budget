# Robot Power Budget — Project Context

## What This Is

A single-page interactive tool arguing one specific point: **the "brain" SoC is a rounding error in a robot's power budget compared to motors and actuators.** A 40W peak SoC on a humanoid is ~1.8% of high-activity draw; on a pallet mover, ~0.6%.

Built to settle the "why are you spending so much energy on the SoC" argument with system architects who don't grok robot mechanics.

**Live:** `https://kylefoxaustin.github.io/robot-power-budget/` (after GitHub Pages activation)

## Hard Constraints

- **Single self-contained HTML file.** No build step. No npm. No bundler. No framework.
- **Zero runtime dependencies** beyond Google Fonts (loaded from CDN).
- **No employer references.** Don't reintroduce NXP, i.MX, NPU, or any company-specific product naming. The page is deliberately vendor-neutral.
- **Engineering blueprint aesthetic.** Dark CAD-style grid, cyan wireframes, amber callouts, monospace type, corner brackets. Do NOT replace with "modern" rounded-card UI, purple gradients, or anything that reads as AI-dashboard slop. Think oscilloscope, not Vercel landing page.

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

### Brain SoC — peak TDP + mode scaling

The SoC is **not** in the components array. It's synthesized in `render()` from the slider (peak TDP, 5–100W) multiplied by a per-mode scaling fraction:

```js
const SOC_MODE_FRACTION = { charge: 0.10, transition: 0.70, active: 1.00 };
const socW = state.socMax * SOC_MODE_FRACTION[state.mode];
```

This models real SoC DVFS behavior — deep idle on the charger (~10% of TDP), partial in transition (~70%), full TDP only in active mode.

**The scaling assumption is visible in three places in the UI** (don't remove any of these — they're load-bearing for credibility):
1. **Under the SoC slider:** a "MODE SCALING: CHARGE 10% · TRANSITION 70% · ACTIVE 100%" reference line. The current mode is highlighted in amber via the `data-scalemode` attribute + JS in `render()`.
2. **Under the mode buttons:** the `MODE_DESC` text prefixes with "SoC at X% peak (state)".
3. **In the summary panel:** a dim subtitle under the Brain Control current draw reads "X% of Y W peak — deep idle/partial load/full TDP".

### State

```js
state = {
  robot: "pallet" | "humanoid",
  mode: "charge" | "transition" | "active",
  socMax: <5..100>,    // Watts — the slider value, treated as PEAK TDP
  batt: <0.5..50>      // kWh
}
```

State changes write to `document.body.dataset.robot` and `document.body.dataset.mode`. CSS uses those attribute selectors to (a) show the right SVG and (b) trigger the right animations.

### Animations

All CSS keyframes, no JS animation. Each mode has a distinct visual signature:

- **charge:** charge port pulses amber, LiDAR sweeps slowly, everything else still
- **transition:** wheels and limbs move slowly, head scans, LiDAR scans faster
- **active:** full motion (wheels spin fast, limbs swing/step, mast lifts), motor joints turn orange to indicate heat dissipation

Animation routing happens via selectors like `body[data-mode="active"] .leg-L { animation: leg-step-L 1.2s ease-in-out infinite; }`.

### Rendering

`render()` is called on every state change. It:
1. Builds the full row list (components + synthesized SoC row), sorted descending by watts
2. Computes totals, percentages, runtime
3. Writes to the DOM, including the scaling subtitle and the current-mode highlight in the scaling map
4. Updates the verdict text in the summary panel (different copy for charging vs transition/active)

There is no virtual DOM, no framework. Just `innerHTML` and `textContent` writes. Re-renders are cheap.

### Verdict text — important detail

The summary panel's verdict text has two branches:

- **Charging mode:** explicitly references `socW` (scaled draw, e.g. 4W) and explains the scaling — "Brain SoC scales to 4W (10% of the 40W peak you set — deep idle)". **Do NOT use `state.socMax` here** — that was a bug we already fixed where the verdict claimed "40W still dominates" while the table correctly showed 4W.
- **Transition / Active:** uses `socW` for "Brain SoC's XW" and `motorW` for the motor multiple. This branch was always correct.

## Critical Gotchas (already hit, don't redo)

### 1. CSS `transform` vs SVG `transform` attribute don't compose

If an SVG element has `transform="translate(248 165)"` as an attribute, and CSS applies `transform: rotate(15deg)` to the same element, **CSS wins and the translate attribute is discarded entirely**. The element snaps to (0,0) and rotates from there.

**Solution used in this project:** wrap the limb. Outer `<g transform="translate(...)">` handles positioning, inner `<g class="arm-L">` (or leg-L/R, arm-R) handles rotation animation. See the humanoid SVG — every animated limb uses this two-layer pattern. Labels live in the outer group so they stay static while the limb swings under them, mimicking how real schematic callouts behave.

If you add a new animated limb, **use this pattern**. Don't put translate and animation class on the same element.

### 2. CSS specificity for SVG show/hide

The rule `.robot-svg { display: none }` has specificity 0,1,0. A naive `.viewport svg { display: block }` has 0,1,1 and **wins**, causing both SVGs to render simultaneously (the second one then gets clipped by `overflow: hidden` and appears missing).

Don't add `display: block` to the generic viewport svg rule. The ID-based show/hide rules (`body[data-robot="pallet"] #robot-pallet { display: block }`) are the only display declarations that should win.

### 3. Verdict template literal

The verdict HTML uses backticks with embedded `${...}` expressions and inline `<strong>`/`<span>` tags. Edit with care — a stray backtick or unescaped quote breaks the whole function. If reformatting, keep it as one logical line per branch.

### 4. SoC value displays — peak vs actual

There are intentionally **two different SoC numbers** shown on the page:
- The big number in the controls box (above the slider): **peak TDP** (what the slider value is). Currently 40 by default.
- The big number in the summary panel ("Brain Control · Compute"): **current scaled draw** (peak × `SOC_MODE_FRACTION[mode]`).

These are different on purpose. The page now makes the relationship explicit in three places (see Architecture > Brain SoC). Don't conflate them.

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

- Display: `Major Mono Display` (header brand only)
- Body: `JetBrains Mono` (everything else)
- Numbers: `font-variant-numeric: tabular-nums` on all numeric readouts

### Component conventions

- Every panel has a `::before` (top-left) and `::after` (bottom-right) corner bracket
- Section headers use `FIG. N — DESCRIPTION // ID` format
- Labels inside the SVG are 8px monospace, all caps for headings (`STEREO CAM`, `WAIST×3`), mixed case for proper nouns (`LiDAR`)

## Common Tasks

### Tune a power number
Edit the `v: [chargeW, transitionW, activeW]` array for the component in the `ROBOTS` object. Save, reload. Done.

### Tune the SoC scaling fractions
Edit `SOC_MODE_FRACTION` near the top of the script. If you change the values, **also update the static text** in the scaling map (`<div id="socScaleMap">`) and `MODE_DESC` so all three locations remain consistent.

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
5. If the robot has animated limbs, wire animation keyframes the same way as existing ones (remember the wrap-translate-outside-rotate-inside pattern)

### Deploy an update
```bash
git add -A
git commit -m "Tune humanoid leg motor draw"
git push
```
GitHub Pages republishes in ~30 seconds.

## Owner Voice

Kyle signs notes with **TTA** (Trust the Awesomeness). Match his tone in commit messages, comments, and any docs: casual, technical, direct. No corporate hedging, no marketing voice.

## History

Built collaboratively with Claude in claude.ai sessions (May 23, 2026). Iterations included:
- Initial scaffolding with both robot SVGs, mode animations, breakdown table
- Fix: CSS/SVG transform conflict on humanoid limbs (the "legs floating in top-left" bug)
- Fix: SVG show/hide specificity bug (the "humanoid toggle does nothing" bug)
- Removed vendor-specific naming (i.MX 95, NPU references)
- Renamed compute identifier to "Brain SoC" / "Brain Control"
- Added "Motor Control Electronics" line item so the breakdown holds up to scrutiny on distributed control silicon
- Wrote README, LICENSE, deploy steps for GitHub Pages
- **SoC scaling rework:** updated `SOC_MODE_FRACTION` to {charge: 0.10, transition: 0.70, active: 1.00}; renamed slider label to "BRAIN SoC // PEAK TDP"; added scaling subtitle in summary panel; added MODE SCALING reference line under the SoC slider with live current-mode highlight; updated `MODE_DESC` to prefix with "SoC at X% peak"; fixed charge-mode verdict to use scaled `socW` instead of `state.socMax`

---

TTA
