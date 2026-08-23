# FAQ

### Is this an official Microsoft product?

No. This is an independent, fan-made recreation of the classic Windows
3D Pipes screensaver, built from scratch in Rust. It isn't affiliated
with or endorsed by Microsoft.

### Is it safe to install?

It's unsigned (no code-signing certificate — see [Roadmap](Roadmap) for
why), so Windows SmartScreen may warn on first run or update. That's a
cost/bureaucracy issue, not a security one; the source is entirely public
in this repository if you want to verify what it does before installing.
Every release file also has a SHA-256 checksum you can verify yourself —
shown on the [splash site](https://neowinpipes.com)'s "Verify your
download" panel — and the in-app updater checks it automatically before
running a downloaded installer. See
[SECURITY.md](https://github.com/brando5393/neo_win_pipes/blob/main/SECURITY.md)
for the full policy, including how to report a vulnerability.

### Why isn't macOS supported yet?

Because there's currently no way to compile Objective-C/Swift or link a
Mach-O binary (what a macOS `.saver` bundle needs) from this project's
development machine. Rather than write untestable, unverifiable
platform-specific code and hope it works, nothing was written for macOS
at all — see [Roadmap](Roadmap). If you have a Mac and want to help get
this started, that's genuinely useful.

### What does "xscreensaver hack" mean?

On Linux, `xscreensaver` is the long-standing daemon/framework that
manages screensavers, and an individual screensaver within it is called a
"hack" (the term predates any negative connotation — it's just
xscreensaver's own name for a screensaver module). "Neo Pipes" is
packaged as one of these hacks; see [Installation](Installation) for
getting it running.

### I found a bug / have a feature idea. How do I report it?

Easiest way: open **Pipes Settings** and click **Report Issue /
Feedback…** in the drawer. Pick a category, write a title and
description, and it opens a pre-filled GitHub issue in your browser with
the right label already applied — you just need a GitHub account to
submit it. Alternatively, open an issue directly on the
[repository](https://github.com/brando5393/neo_win_pipes/issues).

### Does this "phone home" or collect any data?

No telemetry. The only network activity is: (1) Pipes Settings checking
GitHub's public Releases API in the background for a newer version, and
(2) the feedback button opening a GitHub issue page in your own browser
if you choose to use it — nothing is sent anywhere automatically.

### Can I use my own colors/config on both Windows and Linux?

Yes — both platforms read and write the exact same config file format.
Use **Export…** in Pipes Settings on one machine and **Import…** on the
other.
