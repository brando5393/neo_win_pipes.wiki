# Installation

## System requirements

This project is deliberately lightweight, so requirements are modest —
any GPU with Vulkan/DirectX 12/Metal support from roughly the last decade
(integrated graphics included) and any CPU from the same era. On the
modest end of what's actually been measured — a Qualcomm Adreno X1-85
(an ARM64 laptop's integrated GPU) — the shipped defaults render at
~350 FPS, and a deliberately heavy stress scene (a 64³ grid, 150 pipes at
once) still holds ~158 FPS. See the repo's
[docs/USAGE.md](https://github.com/brando5393/neo_win_pipes/blob/main/docs/USAGE.md#system-requirements)
for the full writeup.

Rather than trust a number measured on someone else's machine, Pipes
Settings has a **Run Benchmark** button (under Performance in the
settings drawer) that tests your own real hardware and lets you export
the result as text or PDF.

## Windows

1. Download `neo_win_pipes.msi` from the [latest release](https://github.com/brando5393/neo_win_pipes/releases/latest).
2. Double-click it. Windows will ask for administrator approval (UAC) —
   that's expected, not a red flag: the screensaver itself has to live in
   `System32`, which is the OS's own convention for `.scr` files, not a
   choice this project made.
3. Click through Welcome → License → Install → Finish.
4. Open **Settings → Personalization → Lock screen → Screen saver** and
   pick **neo_win_pipes** from the dropdown. Installing does *not* select
   it for you automatically — it only makes it available, the same as
   installing any other screensaver, so it never silently overrides
   whatever you already had configured.
5. A **Pipes Settings** shortcut also lands in your Start Menu, so you can
   open the live-preview settings app any time, independent of the
   screensaver being active.
6. To uninstall later: **Settings → Apps**, same as any other program —
   removes both the `.scr` and the settings app cleanly.

Once installed, **Pipes Settings** checks for updates in the background
each time you open it and offers a one-click **Update Now** banner when a
newer version is available — plus a native Windows toast notification the
first time, clickable to bring the window to the front. The downloaded
installer's checksum is verified against GitHub's own record for that
file before it ever runs; see
[SECURITY.md](https://github.com/brando5393/neo_win_pipes/blob/main/SECURITY.md)
for what that does and doesn't protect against.

## Linux

> Real rendering code and real packages exist and build/lint clean on an
> actual Ubuntu CI runner, but nobody has installed either on a real
> machine yet and watched it render — see [Roadmap](Roadmap) for the
> honest breakdown.

Download `pipes-xscreensaver_<version>_amd64.deb` from the
[latest release](https://github.com/brando5393/neo_win_pipes/releases/latest):

```sh
sudo apt install ./pipes-xscreensaver_<version>_amd64.deb
```

This installs:
- The screensaver "hack" itself, into `/usr/libexec/xscreensaver/`,
  alongside a config file so `xscreensaver-demo` knows it exists and what
  its settings dialog should look like.
- **Pipes Settings** as a regular application, with a launcher entry in
  your applications menu.

Then:
1. Open `xscreensaver-demo` (or your desktop environment's screen saver
   settings, if it wraps xscreensaver) and select **Neo Pipes** from the
   list. It's named "Neo Pipes," not "Pipes" — the real xscreensaver
   package already ships its own, unrelated hack called "Pipes."
2. Open **Pipes Settings** from your applications menu whenever you want
   to tweak things — same shared config file and rendering code as
   Windows.
3. `sudo apt remove pipes-xscreensaver` removes it.

**No root, or not on a Debian-based distro?** Download
`PipesSettings-<version>-x86_64.AppImage`, `chmod +x` it, and run it
directly. This packages **Pipes Settings only** — not the screensaver
hack. An AppImage is an isolated, portable bundle by design, and
`xscreensaver`'s driver discovers hacks by finding real files in real
system locations, which a portable bundle structurally can't provide (the
same reason a portable `.zip` can't register itself in Windows' Screen
Saver dropdown without a real installer). The `.deb` above is the only
path to actually installing the screensaver itself.

## macOS

Not available. There's no code for macOS at all yet — see the
[Roadmap](Roadmap) and [FAQ](FAQ) for why.
