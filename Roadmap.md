# Roadmap

Condensed status. The repository's own
[`docs/ROADMAP.md`](https://github.com/brando5393/neo_win_pipes/blob/main/docs/ROADMAP.md)
has the full, detailed history — this page is the summary.

## Windows — done

Real, tested, shipped: the `.scr` contract (`/s` fullscreen, `/c` opens
settings, `/p <hwnd>` embeds a live preview into the screensaver picker's
thumbnail), a real `.msi` installer, and an in-app updater that checks
GitHub Releases in the background.

## Linux — real code, one honest gap left

`pipes-xscreensaver` genuinely renders now: it opens a real X11
connection, resolves the window xscreensaver's driver hands it (or the
root window for manual testing), and reuses the exact same simulation and
rendering pipeline the Windows screensaver uses. A real `.deb` (the hack
plus the settings app) and a `pipes-settings`-only AppImage both build
successfully.

**What's actually been verified**: it compiles, type-checks, and passes
`clippy` with warnings-as-errors — against a real Ubuntu CI runner, not
just assumed to work. The `.deb`'s contents have been inspected directly
(`dpkg-deb --info`/`--contents`) and match the intended file layout
exactly.

**What hasn't**: nobody has installed it on a real Linux machine with a
display and a GPU and watched a window actually render. This project
treats "compiles and lints clean in CI" and "confirmed working on a real
screen" as two genuinely different claims, and won't say the second until
it's true. If you have Linux hardware and are willing to try it, that's
the single most valuable thing you could report back.

Also unconfirmed: the exact behavior of `xscreensaver`'s driver when it
actually launches a hack (the config XML was built from xscreensaver's
own real upstream examples, not guessed, but the driver's live invocation
behavior is still unconfirmed against a real install).

## macOS — not started

No code exists at all, not even argument parsing. A `.saver` bundle needs
Objective-C/Cocoa bridging and Xcode's toolchain to build a proper bundle
— neither of which this project's development machine has any way to do.
This is the most honest gap in the project: rather than write
speculative, unbuildable, unverifiable Swift/Objective-C glue, nothing
was written at all until there's a way to actually compile and test it.

## Known smaller items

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
  device as permanently lost, so every render/resize call after that just
  gets skipped instead of crashing again — verified by deliberately
  reproducing the exact same crash against a real build and confirming
  the app survives, the window stays open (showing its last good frame,
  not resuming live rendering — true hot recovery is still a possible
  future improvement), and no error dialog interrupts the user. See
  `docs/ROADMAP.md` in the repo for the full technical writeup.
