# SpectreNotes

A pen-first notebook for Windows. It is built for AMOLED laptops and MPP 2.0
styluses, and its first design rule is that ink must appear under the pen tip
with as little delay as the hardware allows.

![The main window](images/note.png)

Everything you see above is the whole interface: a note, and one toolbar that
gets out of the way. There is no ribbon, no document chrome, no sign-in wall —
the app opens on the note you had open last time and you write.

## What makes it different

- **Latency first.** Ink is drawn straight onto a Direct2D swap chain, in Rust
  on plain Win32, with no GUI framework in between. The pen is sampled at its
  full rate (266 Hz on the reference hardware), including the samples Windows
  batches between messages.
- **Your files, your machine.** A note is a folder of plain files in
  `%APPDATA%\SpectreNotes`. No account is needed, and nothing is uploaded
  anywhere unless you switch it on.
- **Two machines, one note, no server.** Notes are an append-only op-log
  (a CRDT), so the same note edited on a laptop and on a tablet merges by
  itself. Optional synchronisation goes through **a Git repository you own**.
- **Made for OLED.** The palette avoids pure white, and after a while of not
  writing, soft bands of dimming drift across the screen so that no pixel
  burns in — see [AMOLED protection](AMOLED-protection).
- **It lives in the tray.** Closing hides it (about 2 MB of memory in the
  background); `Win+Shift+N` brings the window back in roughly 20 ms.

## Start here

| | |
|---|---|
| [Getting started](Getting-started) | install it, draw the first stroke, find your notes on disk |
| [The toolbar](Toolbar) | every button, top to bottom |
| [Menu and settings](Menu-and-settings) | notes, folders, and what each setting does |
| [AMOLED protection](AMOLED-protection) | the dimming waves, and how to tame them |
| [Syncing and sharing](Syncing-and-sharing) | GitHub sync, live drawing over the local network |
| [Keyboard shortcuts](Keyboard-shortcuts) | the whole list |
| [Troubleshooting](Troubleshooting) | SmartScreen, antivirus, autostart, updates |

## Status

SpectreNotes is young and openly developed. Source code and design notes:
<https://github.com/AtmatiAdi/spectrenotes> (GPL-3.0-or-later).
Downloads: <https://github.com/AtmatiAdi/spectrenotes-releases/releases/latest>.
Bugs and ideas are welcome — the quickest route is *Settings → Send feedback*
inside the app, which opens an issue for you.
