# Development

## Prerequisites

- [Rust](https://rustup.rs/) (stable channel).
- A platform C/C++ toolchain (needed by the native linker):
  - **Windows**: Visual Studio Build Tools, "Desktop development with C++" workload.
  - **macOS**: Xcode Command Line Tools (`xcode-select --install`).
  - **Linux**: `build-essential` (Debian/Ubuntu) or your distro's equivalent.

## Build & test

```sh
cargo build --workspace
cargo test --workspace
cargo run -p pipes-app -- --seed 1     # the screensaver, dev mode
cargo run -p pipes-settings            # live preview + settings drawer
```

`cargo test --workspace` is the source of truth for "does this change
work" — CI runs this exact command on Windows, macOS, and Linux on every
push.

## Crate layout

```
crates/
  pipes-core/          the engine: grid, pipe growth, joints, scene
                        lifecycle. No rendering/windowing dependencies at
                        all — fully unit-tested headlessly, no GPU or
                        display needed.
  pipes-render/         shared layer: procedural geometry, GPU instancing,
                        the wgpu renderer, and the persisted config format
                        both apps below read and write.
  pipes-app/            the actual screensaver — a fullscreen-friendly
                        window loading the config and rendering via
                        pipes-render. Also implements Windows' .scr
                        contract directly (/s, /c, /p <hwnd>).
  pipes-settings/       "Pipes Settings" — live preview + settings drawer
                        in one window, built by combining pipes-render's
                        renderer with egui.
  pipes-xscreensaver/   the Linux xscreensaver "hack" wrapper — reuses the
                        exact same pipes-core/pipes-render pipeline
                        through a raw X11 window handle instead of a
                        winit window.
```

The engine/rendering split is deliberate, not incidental: the simulation
never depends on a GPU, a window, or a display, which is what makes the
full test suite runnable headlessly on every CI runner on every commit,
and what makes a pipe-growth bug reproducible with `cargo test` instead of
"run the app and eyeball it."

## Contribution conventions

A few rules this project holds itself to, worth knowing before sending a
change:

- **Every change to simulation logic (`pipes-core`) ships with tests in
  the same commit.** Not a follow-up.
- **Determinism is load-bearing.** The simulation takes an explicit seeded
  RNG and never reaches for thread-local/OS randomness — given a seed, an
  entire run is bit-for-bit reproducible. If you touch RNG call order,
  expect the determinism tests to need updating; that's a real behavior
  change to review, not noise.
- **Prefer property-based assertions** ("never re-enters an occupied
  cell") over asserting one exact golden path, except where reproducibility
  itself is the property under test.
- **Never ship unverifiable platform-specific code as if it were tested.**
  If something can't be compiled or run on the machine making the change
  (macOS/Linux-specific FFI from a Windows box, for instance), the
  untestable native part gets documented as an explicit plan rather than
  guessed code implied to be working.
- **Actually run what you build before calling it done.** More than one
  real bug in this project was only caught by launching the app and
  looking, not by reading the code or passing `cargo test` — compiling and
  passing tests is necessary but not sufficient for anything involving a
  window, an event loop, or native platform APIs.
- **Check whether the [splash site](https://neowinpipes.com) needs
  updating** for anything genuinely user-facing (a new feature, a
  platform going from unverified to working, a new install method). It's
  a hand-maintained static site (`site/` in the repo) — nothing keeps it
  in sync with this wiki or the docs automatically.

Full technical rationale for all of the above lives in the repository's
own [`docs/`](https://github.com/brando5393/neo_win_pipes/tree/main/docs)
folder, particularly `ARCHITECTURE.md` and `DEVELOPMENT.md`.

## Cutting a release

Maintainer-only: `git tag vX.Y.Z && git push origin vX.Y.Z` triggers CI to
build and publish everything — the Windows `.msi`, the Linux `.deb` and
AppImage — to a GitHub Release automatically.
