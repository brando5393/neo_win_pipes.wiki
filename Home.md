# Neo Pipes

**[neowinpipes.com](https://neowinpipes.com)** — the project's splash
page, with download links and screenshots. This wiki is the deeper
reference; that site is the quick front door.

A modern, cross-platform recreation of the classic Windows "3D Pipes"
screensaver, written in Rust. Colored pipes grow through a 3D grid one
segment at a time — mostly straight, occasionally turning at a ball or
elbow joint — until the scene fills up and resets. Straight out of Windows
NT 4.0 nostalgia, rebuilt with `wgpu` so it actually runs on Windows,
Linux, and (eventually) macOS from one codebase.

![Neo Pipes running fullscreen](images/screensaver-fullscreen.png)

The original `sspipes.scr` shipped with Windows NT to show off the newly
hardware-accelerated OpenGL support of the era — a marketing choice as
much as a technical demo. This project isn't a byte-for-byte clone; it's
a fresh simulation with the same *feel*: a shared occupancy grid gives
pipes real collision detection against themselves and each other (not
every prior clone bothers), straight runs are weighted far more likely
than turns, and — yes — the classic teapot easter egg is in there too,
rendering at a joint instead of a ball or elbow if you're unlucky (lucky?)
enough to roll it.

## Where things stand, honestly

This project cares about not overclaiming what's actually been verified.
Status per platform, as of writing:

| Platform | Status |
|---|---|
| **Windows** | Fully shipped. Real `.msi` installer, installs as an actual selectable screensaver, settings app, auto-update. See [Installation](Installation) and [Usage](Usage). |
| **Linux** | Real X11 rendering code and a real `.deb`/AppImage exist, and everything compiles + lints clean on an actual Ubuntu CI runner — but nobody has yet installed it on a real machine with a display and GPU and watched a window render. Compiled-and-verified is not the same as watched-and-confirmed; see [Roadmap](Roadmap) for the exact distinction this project draws. |
| **macOS** | Not started. No code at all — not even argument parsing — because there's currently no way to compile Objective-C/Swift or link a Mach-O binary from this project's development machine. |

## Wiki contents

- **[Installation](Installation)** — getting it onto your machine (Windows `.msi`, Linux `.deb`/AppImage)
- **[Usage](Usage)** — running the screensaver, the Pipes Settings app, reporting feedback
- **[Configuration](Configuration)** — everything you can tune, and where the config file lives
- **[Development](Development)** — building from source, the crate layout, contribution conventions
- **[Roadmap](Roadmap)** — what's done, what's in progress, per platform
- **[FAQ](FAQ)** — common questions

For implementation-level detail (why things are built the way they are,
not just what they do), the repository's own [`docs/`](https://github.com/brando5393/neo_win_pipes/tree/main/docs)
folder goes deeper than this wiki does on purpose — this wiki is the
user/contributor-facing front door, `docs/ARCHITECTURE.md` and friends are
the engineering record. Found a security issue, or curious what's
actually verified about download integrity? See
[SECURITY.md](https://github.com/brando5393/neo_win_pipes/blob/main/SECURITY.md).

## License

MIT. See the [repository](https://github.com/brando5393/neo_win_pipes) for the full license text and source.
