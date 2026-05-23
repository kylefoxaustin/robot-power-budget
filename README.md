# Robot Power Budget

A single-page interactive tool for visualizing power consumption across two reference robot platforms: a Class III autonomous pallet mover and a 28-DOF bipedal humanoid. Compare draw across Charging, Transition, and High-Activity modes with a configurable Brain SoC budget and battery capacity.

**The point:** the "brain" SoC is a rounding error compared to the rest of the robot. A 40W peak SoC on a humanoid is ~1.8% of high-activity draw; on a pallet mover, ~0.6%. Cutting your SoC in half saves nothing meaningful — the motors and actuators are where the energy actually goes.

## Live Demo

👉 Once GitHub Pages is enabled (see below): **`https://kylefoxaustin.github.io/robot-power-budget/`**

## Features

- **Two robot platforms** — wire-frame schematics with components labeled down to individual joint motors
- **Three operating modes** — animated state changes (charging idle, slow transition, full walking/lifting motion)
- **Configurable Brain SoC power** — slider 5W → 100W
- **Configurable battery** — 0.5 → 50 kWh, with live runtime estimate that switches between hours and minutes
- **Live component ledger** — sorted breakdown showing every subsystem's draw and percentage of total

## Reference Numbers

Component power numbers derive from public specs for Class III AGVs (Crown/Toyota/Raymond class) and 28-DOF humanoids (Figure/Optimus/Atlas class). All data lives in the `ROBOTS` object near the top of the `<script>` block in `index.html` — easy to fork and tune.

Includes explicit line items for motor control electronics (the dedicated MCUs on each motor controller board running the PID loops), so the breakdown holds up under "wait, did you count the motor controllers?" scrutiny.

## Deploy to GitHub Pages

```bash
# from inside the unzipped directory:
git init -b main
git add .
git commit -m "Initial commit"
gh repo create robot-power-budget --public --source=. --push
```

Then in the GitHub web UI: **Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / root → Save.**

~30 seconds later the site is live at `https://<your-username>.github.io/robot-power-budget/`.

If you don't have the `gh` CLI, create the repo on github.com manually, then:

```bash
git init -b main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/<your-username>/robot-power-budget.git
git push -u origin main
```

## Local Development

It's one self-contained HTML file with no build step.

```bash
# Just open directly:
open index.html

# Or serve locally if you want a real URL:
python3 -m http.server 8000
# → http://localhost:8000
```

## Tech

- Vanilla HTML / CSS / JS — zero dependencies, zero build pipeline
- SVG wire-frame illustrations
- CSS keyframe animations driven by `body[data-mode]` and `body[data-robot]` attribute selectors
- Google Fonts (JetBrains Mono, Major Mono Display) loaded from CDN

## Maintainer

[Kyle Fox](https://github.com/kylefoxaustin) — issues and PRs welcome.

## License

MIT — see [LICENSE](LICENSE).

---

TTA
