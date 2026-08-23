# Configuration

Everything below is set from [Pipes Settings](Usage#pipes-settings)' drawer
and takes effect live in the preview immediately. Windows and Linux share
the exact same config format and rendering code, so a config exported on
one works on the other.

## Themes

One-click bundles of palette + style + speed:

- **Classic '96** — the original's mixed style and moderate pace.
- **Neon** — bright, saturated palette, faster pace.
- **Monochrome** — grayscale, slower and calmer.

Anything a theme sets can still be tweaked individually afterward — it's
a starting point, not a lock.

## Pipe style & count

- **Style**: Mixed, Round, or Square joints.
- **Number of pipes**: how many grow concurrently.
- **Pipe thickness**: purely visual, no simulation effect.

## Pipe behavior

- **Straightness (vs. turning)** / **Turn eagerness** — together these
  control how often a pipe turns versus continues straight. Continuing
  straight is weighted far more likely by default, matching the original's
  "long runs, occasional turns" feel rather than constant zig-zagging.
- **Elbow joint chance (vs. ball joint)** — when a pipe does turn, whether
  it renders as a smooth elbow bend or a ball joint.
- **Teapot easter egg** — a nod to the original's own hidden feature: with
  this enabled, joints have a small, separately-configurable chance of
  rendering as the classic Utah teapot instead of a ball or elbow. It's an
  honest approximation (a lathed body/spout, torus-arc handle, sphere
  knob), not the exact historical control-point dataset.

## Speed & camera

- **Tick interval** — how fast the simulation advances (lower = faster).
- **Camera orbits the scene** — a slow automatic rotation around the whole
  grid, on by default; can be disabled for a fixed viewpoint. **Orbit
  speed** controls how fast when enabled.

## Multi-monitor

Only affects the actual fullscreen screensaver, not this live preview.

- **Independent per display** (default) — one independent instance per
  connected display, each with its own random scene rather than a mirror
  of the others.
- **One big screen** — a single shared scene, with pipes visually
  traveling from one monitor onto the next instead of each screen showing
  something unrelated. Works best with matching-resolution displays
  arranged in your OS's display settings to match how they actually sit on
  your desk — a mismatched arrangement just looks like a differently
  cropped view of the same wide scene, not broken.
- **Primary display only** — just one screen renders; others are left
  showing whatever was already on them.

## Color palette

Pick from preset palettes or edit individual colors — click a swatch for
the color picker, or type a hex code (`#22d3ee`) or `R, G, B` values
directly into the fields next to it for an exact brand/reference color.
**Lock colors across resets** makes color/style assignment cycle
deterministically by spawn order instead of randomizing, so every
generation reproduces an identical pattern rather than a fresh random
look each time the grid clears.

## Grid size & reset

- Grid dimensions (width/height/depth) for the simulation volume.
- **Reset occupancy ratio** — how full the grid gets before it clears and
  restarts.
- **Dissolve on reset** — when enabled, pipes shrink away over a
  configurable duration before the actual clear, instead of vanishing
  instantly.

## Where the config file lives

Autosaved after every change, shown at the bottom of the drawer. On
Windows: `%APPDATA%\neo-win-pipes\neo_win_pipes\config\config.toml`. It's
validated and clamped on load, so a hand-edited or corrupted file can't
produce broken geometry or crash the app — invalid values just fall back
to safe defaults.

**Export…** / **Import…** in the drawer let you save your settings to a
file to back them up or share them, and load someone else's.
