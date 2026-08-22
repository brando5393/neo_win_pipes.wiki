# Usage

## Running the screensaver

If you installed the [Windows `.msi`](Installation), select **neo_win_pipes**
in your screen saver settings and it just works like any other
screensaver — it goes fullscreen after your configured idle time, and
exits on any key press, click, or mouse movement. With more than one
monitor connected, it opens on every display by default, each with its own
independent scene — see [Configuration](Configuration#multi-monitor) for
the "one big screen" option (pipes travel across displays) or to switch to
primary-display-only instead.

On Linux, select **Neo Pipes** in `xscreensaver-demo` (see
[Installation](Installation)).

![The screensaver running fullscreen](images/screensaver-fullscreen.png)

## Pipes Settings

**Pipes Settings** is the live-preview settings app — a 3D preview on the
left, a settings drawer on the right. Every change you make updates the
preview immediately and autosaves, so the next time the screensaver runs
it picks up exactly what you configured.

![Pipes Settings window](images/pipes-settings.png)

What's in the drawer:

- **Themes** — one-click bundles ("Classic '96", "Neon", "Monochrome")
  that set palette, style, and speed together. Anything a theme sets can
  still be tweaked individually afterward.
- **Pipe style & count**, **Pipe behavior**, **Speed & camera**,
  **Multi-monitor**,
  **Color palette**, **Grid size & reset** — see [Configuration](Configuration)
  for exactly what each of these controls.
- **Reset to defaults** / **Export…** / **Import…** — export your current
  settings to a file to back them up or share them, or load someone
  else's.
- **Report Issue / Feedback…** — opens a small popup where you can pick a
  category (Bug / Feature request / Question), write a title and
  description, and it opens a pre-filled GitHub issue in your browser
  with the right label already applied. For a Bug report, there's an
  optional (on by default) checkbox to include recent log output — your
  home directory path is redacted first, best-effort — since logs are
  usually the single most helpful thing in a bug report. You'll still
  need a GitHub account to actually submit it, and nothing is sent
  anywhere until you click "Submit new issue" on the page that opens —
  this app itself never transmits your report anywhere on its own.

### If something goes wrong

A release build has no visible console window, but every run still
writes a plain-text log file (one per day, per app), and if something
crashes, a dialog appears pointing you straight at that file along with
the technical detail — so you're never left guessing where to look.
Windows: `%APPDATA%\neo-win-pipes\neo_win_pipes\data\logs\`.

## Configuring what to tune

See [Configuration](Configuration) for the full list of settings and where
the underlying config file lives if you'd rather hand-edit it directly
(it's validated on load, so a bad edit can't break the app — it just
falls back to sane defaults for anything out of range).
