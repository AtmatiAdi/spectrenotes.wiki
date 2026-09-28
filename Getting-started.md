# Getting started

## Install

1. Download **[SpectreNotes-Setup.exe](https://github.com/AtmatiAdi/spectrenotes-releases/releases/latest/download/SpectreNotes-Setup.exe)**
   and run it.
2. The installer fetches the current version, checks its SHA-256 sum and
   installs it **for your user account only** — no administrator rights, no
   service, no driver. It lands in `%LOCALAPPDATA%\SpectreNotes\app`, with a
   Start menu shortcut and an entry under *Installed apps*.
3. Windows SmartScreen will probably warn you about an unsigned installer:
   *More info → Run anyway*. This is expected today and explained in
   [Troubleshooting](Troubleshooting).

Prefer to build it yourself? You need Rust (the toolchain is pinned in
`rust-toolchain.toml`) and Visual Studio Build Tools, then
`cargo build --release -p spectre-app`. `.\dev.cmd -Install` installs whatever
is missing.

## The window

There is no title bar. The canvas starts at the very top of the window, and two
small tabs float above it: the **note title** in the middle (tap it, type,
press `Enter`) and the **window buttons** on the right — fullscreen, minimise,
maximise, and close (which hides the app to the tray rather than quitting it).
Each tab has a grip (⠿) you can drag to move the window.

The toolbar is docked on the left by default. It can live on any edge — see
[The toolbar](Toolbar).

## Write something

Put the pen down and draw. A stroke is committed the moment you lift the pen:
it is written to disk immediately, and `fsync` follows after 400 ms of quiet,
so pulling the power cord costs you at most the stroke you were drawing.

- Pressure controls width. How strongly is up to you — *Settings → Pen*.
- The **barrel button** on the stylus pans the canvas instead of drawing.
- The **eraser end** of the stylus erases, as does the eraser tool or `E`.
- Touch is deliberately ignored, so your palm can rest on the screen.

## Move around

- **Scroll**: the mouse wheel, the pen's side button, or two fingers on a
  precision touchpad.
- **Zoom**: `Ctrl` + wheel around the cursor, or the magnifier buttons.
- **`0`** (or the percentage on the toolbar) fits the column width to the
  window. A note is a column 2880 units wide that grows downwards.
- The **view lock** on the toolbar keeps that column centred; unlocked, the
  canvas is infinite sideways too.

## Where your notes live

```
%APPDATA%\SpectreNotes\
├─ config.txt              settings of this machine (plain text)
├─ spaces\default\         your notes: one folder per note
└─ thumbs\                 thumbnails for the note list
```

The application itself is elsewhere (`%LOCALAPPDATA%\SpectreNotes\app`), so
uninstalling it never touches your notes. Backing up means copying that folder
— or letting the app push it to a Git repository, see
[Syncing and sharing](Syncing-and-sharing).

## It hides instead of closing

`Esc`, the window's close button and `Win+Shift+N` all put the app in the tray,
where it keeps about 2 MB of memory and no GPU buffers. `Win+Shift+N` or a click
on the tray icon brings it back in about 20 ms, on the note you were writing.
To actually quit: `Ctrl+Q`, or right-click the tray icon → *Quit*.
