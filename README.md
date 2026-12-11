# Attention Bay

A free focus-training game for the browser. You steer a lantern boat down a winding night river with one thumb while watching for one kind of firefly with the other. Difficulty adapts after every run, so you're always practicing right at the edge of your ability.

**Play it:** `https://guvnor357.github.io/attention-bay/` (2D) · `https://guvnor357.github.io/attention-bay/3d/` (3D) · `https://guvnor357.github.io/attention-bay/beta/` (Beta V1) · `https://guvnor357.github.io/attention-bay/beta-test/` (Beta Test) · `https://guvnor357.github.io/attention-bay/flatbush-run/` (Flatbush Run)

> Attention Bay is a free practice tool, not a medical treatment, and it has not been clinically tested. It borrows the general idea behind adaptive multitasking games for ADHD but isn't affiliated with, or endorsed by, any company that makes them.

## How to play

Each session is five 1-minute runs.

- **Steer (left thumb):** keep the boat on the water and follow the trails of orange life jackets through the bends. Each jacket is +10, and collecting every jacket in a trail adds a +30 bonus.
- **Tap (right thumb):** before each run you're shown your firefly, such as a teal triangle. Fireflies fly across the screen one at a time. Press TAP only while yours is on screen.
- **Hold back:** let decoys fly by. Ignoring a decoy earns a plink and +10.
- **Avoid hazards:** purple spikes cost 30 points and break your streak.
- **Power-ups (rare):** shields block one mistake. Slow time slows fireflies for 5 seconds.

Correct taps are worth 25 points plus a bonus for your current streak.

## Adaptive difficulty

After each run, the game looks at two skills:

- **Focus:** correct taps and ignored decoys versus misses and wrong taps.
- **Steering:** time on the water and life jackets collected, minus spikes hit.

If both are strong, you level up: the river narrows, twists more and moves faster, fireflies cross faster, decoys look more alike, and life jacket trails get shorter and sit nearer the banks. If either skill drops, the game eases off. There are 30 levels.

## Beta V1 (`/beta/`)

The 3D game plus two new challenges:

- **Firefly switches:** during a run, a lighthouse flash and a two-note chime mean your target firefly has changed. For a while after a switch, the old target keeps showing up as a decoy. Level 1 has one switch per run; higher levels have up to three.
- **Listening runs:** runs 3 and 5 are about sound. Every firefly looks the same and rings a bell as it appears. Tap only on the high bell. As you level up, the two bells get closer in pitch. With sound off, these become normal runs.

## Beta Test (`/beta-test/`)

The same as Beta V1, but fireflies never cross the screen in less than 1 second (slower ones take up to about 2.7 seconds). It keeps its own progress.

## Flatbush Run (`/flatbush-run/`)

The Beta Test game with a new skin: same levels, scoring, switches and listening runs, set on a night street in Brooklyn. You're a runner in a red hoodie. Life jackets become gold subway tokens, purple spikes become construction barriers, fireflies become drones carrying the glowing shapes, the lighthouse flash becomes a streetlight flash with a horn beep, and the listening-run bells become high and low horns. It keeps its own progress.

## Versions

| | 2D (`/`) | 3D (`/3d/`) |
|---|---|---|
| View | Top-down river | Behind-the-boat 3D river |
| Controls | Steering strip + TAP button | Steering strip + TAP button, or tilt to steer and tap anywhere |
| Settings | Sound | Sound, steering style, sensitivity, left-handed mode, shape-only decoys |

Each version keeps its own level, streak and history.

## Controls

- **Phone:** drag the strip at the bottom left to steer and press TAP at the bottom right. In the 3D version you can switch to tilt steering in Settings.
- **Keyboard:** ← → (or A / D) to steer, Space to tap, P or Esc to pause.

Tilt steering needs the page to be served from its own site (like GitHub Pages) over HTTPS. On iPhone, the browser asks for motion permission the first time you start a run.

## Saving progress

Progress is stored in your browser's local storage, on the device you play on. Clearing site data resets it, and it doesn't sync between devices.

## Project structure

```
attention-bay/
├── index.html        2D game (single file: HTML, CSS and JavaScript)
├── manifest.json     app name and icons for "Add to Home Screen"
├── icon-*.png        red triangle app icon
├── 3d/
│   ├── index.html    3D game (uses three.js r128 from cdnjs)
│   ├── manifest.json
│   └── icon-*.png
├── beta/
│   ├── index.html    Beta V1: 3D plus firefly switches and listening runs
│   ├── manifest.json
│   └── icon-*.png
├── beta-test/
│   ├── index.html    Beta Test: Beta V1 with fireflies capped at 1 second per crossing
│   ├── manifest.json
│   └── icon-*.png
└── flatbush-run/
    ├── index.html    Flatbush Run: Beta Test reskinned as a night street with a runner in a red hoodie
    ├── manifest.json
    └── icon-*.png  red hoodie app icon
```

There's no build step. Everything runs as static files.

## Run it locally

Open `index.html` in a browser, or serve the folder so tilt and the app manifest behave like the live site:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000` (2D) or `http://localhost:8000/3d/` (3D).

## Publish with GitHub Pages

1. Push this repository to GitHub as a public repo.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two, the site is live at `https://<username>.github.io/attention-bay/`.

## Roadmap ideas

- Accounts and cloud saves (for example with Supabase or Firebase)
- Landscape split-screen controls
- More worlds and missions
- Installable app (PWA, then app stores)
