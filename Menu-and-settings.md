# Menu and settings

The **☰** button (or `M`) opens one panel with three tabs. The header above the
tabs is always the same: your avatar and name, how long ago the note was saved,
and a button that syncs right now.

## Notes

![The Notes tab](images/menu-notes.png)

Every note as a thumbnail with its title and date; the one you are in has a
frame around it. Tap a thumbnail to switch (or `PgUp` / `PgDn`).

- **New note** (`Ctrl+N`) and **New folder**. A folder is just a label stored
  with the note, so moving a note between folders never moves files around.
- **Export this note to PDF…** writes the whole column as vector paths — not a
  screenshot. You can choose a white or a black background, and with a white
  one the colours are inverted in brightness so a light palette stays readable
  on paper.
- **This note on LAN / Shared on LAN** — see [Syncing and sharing](Syncing-and-sharing).

The same list appears as a picker when the window opens, so you can jump
straight to the note you want instead of landing in the last one.

## Settings

![The Settings tab](images/settings-top.png)

Everything here is written to `config.txt` in plain text, and everything applies
to this machine only.

**Send feedback** opens a small form; what you type becomes an issue in the
public releases repository, filed **from your own GitHub account**, with a short
technical footer (version, Windows build, GPU, window size). You see it before
it is sent.

**Application** — the version you run, whether a newer one exists, and
*Check automatically*. Nothing downloads or installs without you clicking.

**Pen**
- *Ignore pressure below* — a threshold for digitisers that report a feather
  touch as ink; raise it if strokes start before you actually press.
- *Width at lightest touch* — how thin the lightest touch gets, as a percentage
  of the pen width. Lower means more dramatic pressure response.

**Display**
- *Cursor under the pen* — hidden by default: the cross-hair under a stylus is
  a distraction, and the pen tip is already where the ink is. A mouse always
  keeps its cross-hair.
- *VSync* — off by default. Off means the frame goes out as soon as it is
  drawn, which is the lowest latency; the price is occasional tearing, which is
  a deliberate trade here.
- *Tearing while scrolling*, *Fullscreen* (`F11`), *Diagnostic HUD* (`H`) —
  the HUD shows pen rate, samples per message, input-to-present time and which
  GPU is being used. It is the tool for checking that the pen path is healthy.

**Toolbar** — which edge it is docked to, and whether it stays visible.

**Navigation** — *Scroll multiplier* from x1 to x6, for the wheel and the
stylus' side button.

![AMOLED protection settings](images/settings-amoled.png)

**AMOLED protection** — the dimming waves and when they may start. Explained on
its own page: [AMOLED protection](AMOLED-protection).

**Local network** — live drawing on the LAN, on or off.

**System** — *Autostart*: an entry in your user's `Run` key that starts the app
hidden in the tray when you log in.

## Account

![The Account tab](images/account.png)

- **This computer** — `user@computer`. Every stroke is signed with it, which is
  how two machines can merge the same note without a server.
- **Local network (live)** — whether live drawing is listening, and a field for
  a fixed peer address (useful over Tailscale, where multicast does not work).
- **GitHub** — *Sign in with GitHub* opens your browser; after you authorise,
  the browser hands the token back to the app by itself. A private repository
  for your notes is created for you. You can also paste a personal access token
  instead. Not signing in is a perfectly normal way to use the app — notes then
  simply stay on this machine.
- **Sync** — how many local commits are waiting, when the last save to disk,
  GitHub and a LAN peer happened, and how much traffic has been used. Syncing
  is automatic 10 s after you stop drawing, and when the window hides or shows.
