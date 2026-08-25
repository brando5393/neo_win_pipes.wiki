# Roadmap

Condensed status. The repository's own
[`docs/ROADMAP.md`](https://github.com/brando5393/neo_win_pipes/blob/main/docs/ROADMAP.md)
has the full, detailed history — this page is the summary.

## Windows — done

Real, tested, shipped: the `.scr` contract (`/s` fullscreen, `/c` opens
settings, `/p <hwnd>` embeds a live preview into the screensaver picker's
thumbnail), a real `.msi` installer, and an in-app updater that checks
GitHub Releases in the background.

## Linux — done, verified on real hardware

`pipes-xscreensaver` renders for real: it opens a real X11 connection,
resolves the window xscreensaver's driver hands it (or the root window
for manual testing), and reuses the exact same simulation and rendering
pipeline the Windows screensaver uses. A real `.deb` (the hack plus the
settings app) and a `pipes-settings`-only AppImage both build
successfully.

**What's been verified**: beyond compiling, type-checking, and passing
`clippy` with warnings-as-errors on a real Ubuntu CI runner, this has now
actually been watched rendering on real Linux hardware (NVIDIA RTX 3060
Ti, wgpu Vulkan backend) — both into a bare X server's root window and
into the window a live `xscreensaver` 6.08 daemon hands it.

That second case needed a real fix, contributed by
[d4rkd0s](https://github.com/d4rkd0s): the daemon actually passes a hack
*no command-line arguments at all* — only the `XSCREENSAVER_WINDOW`
environment variable. The old argv-only parser fell back to the root
window and drew behind xscreensaver's own saver window, producing a
black screen. `pipes-xscreensaver` now reads both channels
(`-window-id`/`-root` on argv, then `$XSCREENSAVER_WINDOW`, then root),
with argv taking precedence — deliberately, since the daemon's own
config XML convention puts `-root` on every invocation, so letting the
environment lose to it would have reintroduced the same bug. See
`docs/ROADMAP.md` in the repo for the full writeup.

## macOS — not started

No code exists at all, not even argument parsing. A `.saver` bundle needs
Objective-C/Cocoa bridging and Xcode's toolchain to build a proper bundle
— neither of which this project's development machine has any way to do.
This is the most honest gap in the project: rather than write
speculative, unbuildable, unverifiable Swift/Objective-C glue, nothing
was written at all until there's a way to actually compile and test it.

## Known smaller items

- **In-app performance benchmark — shipped**: Pipes Settings' Performance
  section runs the live renderer through three progressively heavier
  preset scenes and measures real per-frame time on your own GPU, with
  results exportable as text or a branded PDF. See
  [Installation](Installation)'s system requirements section for what
  it's for and some real numbers from this project's own dev hardware.
- **True chrome material — shipped**: pipes now reflect a procedural sky
  environment (a hand-rolled analytic gradient, not a texture/cubemap
  asset) sampled by a real per-fragment reflection vector off the actual
  orbiting camera, tinted toward each pipe's own color — replacing the
  old fixed-view-vector Blinn-Phong specular that read as plain grey.
- **Elbow joints — shipped as a real smooth torus bend**: turns now bend
  through an actual curved tube instead of a plain sphere, rotated to
  match each joint's real incoming/outgoing pipe directions. Caught three
  real bugs along the way, each found by actually looking at a rendered
  scene (a user reported the last two against real screenshots): a
  pipe's very first move can itself count as a "turn" with no real
  predecessor to bend from and crashed (fixed with a sphere fallback);
  the tube's open ends looked hollow and curled-open (fixed by capping
  them); and a round bend against a square pipe left a visible step at
  the seam (fixed by keeping square pipes on the sphere too).
- No live resize handling yet for the `/p` preview thumbnail on Windows
  (assumed fixed-size for the settings dialog's lifetime).
- **Multi-monitor — shipped**: a three-way Pipes Settings toggle —
  independent per-display instances by default, "one big screen" (pipes
  travel across displays via a shared scene), or primary-display-only.
  Only physically verified on this project's single-monitor dev machine so
  far — the tile-projection math behind "one big screen" is precisely
  unit-tested, but the actual seam hasn't been watched on real hardware
  with more than one screen.
- No code-signing certificate — Windows SmartScreen will warn on first
  run/update. Deliberately out of scope for a free hobby project unless
  that changes (a certificate costs real money).
- **Custom installer artwork — shipped**: the Windows `.msi`'s welcome
  screen and progress banner show real pipes screenshots instead of WiX's
  generic default graphic, with light-colored text fixed to stay readable
  over the dark art (the default black text was briefly, genuinely
  unreadable there — caught by actually running the wizard, not just
  reading the XML).
- **Download checksum verification — shipped**: the auto-updater checks a
  downloaded installer's SHA-256 against GitHub's own record for that
  file before running it; the same checksums are shown on the splash
  site. See [SECURITY.md](https://github.com/brando5393/neo_win_pipes/blob/main/SECURITY.md).
- **Native update toast — shipped, click-through bug found and fixed**:
  a real Windows toast notification (not just the in-app banner) fires
  when an update is found. A real user confirmed the toast itself
  displays correctly on a real install, but reported that clicking it
  didn't open Pipes Settings. Root cause: the toast object was being
  dropped immediately after being shown, and its click event only works
  for as long as that object stays alive — fixed by keeping it alive for
  the life of the app. Not yet re-confirmed against a real install.
- **GPU device-loss crash, found 2026-08-23, fixed and verified the same
  day**: `pipes-settings` hit a real `wgpu` "Parent device is lost" panic
  after running ~12 minutes on a Windows-on-ARM64 (Qualcomm Adreno)
  machine. Fixed by catching the panic at its source and marking the GPU
  device as lost, so every render/resize call after that just gets
  skipped instead of crashing again.
- **True GPU hot recovery — shipped and verified**, on top of the fix
  above: instead of just freezing on the last good frame forever, the app
  now rebuilds the GPU device/surface and everything built from them, and
  actually resumes live rendering. Verified by deliberately triggering a
  real device loss against a real build (not a hypothetical) and
  screenshotting both `pipes-app` and `pipes-settings` rendering normally
  again afterward — `pipes-settings`'s settings drawer (its own separate
  `egui` UI layer) needed its own fix too, since it holds GPU resources
  tied to the same device. See `docs/ROADMAP.md` in the repo for the full
  technical writeup, including two real bugs this surfaced along the way.
