# The toolbar

![The toolbar on the left edge](images/note.png)

The toolbar is the only permanent piece of interface. Top to bottom:

| control | what it does |
|---|---|
| **☰** | opens the [menu](Menu-and-settings): notes, settings, account (`M`) |
| **●** pen | draw (the default tool) |
| **▭** eraser | erase whole strokes you touch (`E`); the stylus' eraser end does the same without switching tools |
| **⬚** select | draw an outline around or across content, then move, scale or rotate it (`S`) — see below |
| **six dots** | the colour palette, tuned for OLED: no pure white, so large areas never blaze (`1`–`6`) |
| **− 3.2 +** | pen width in steps of 0.1 px (`[` and `]`) |
| **↶ ↷** | undo and redo (`Ctrl+Z`, `Ctrl+Y`). Undoing an erase brings the stroke back |
| **⧉ 📋** | copy and paste (`Ctrl+C`, `Ctrl+V`) — the clipboard lives in the app, so you can copy in one note and paste in another |
| **⊖ ⊕** | zoom out and in, around the middle of the window |
| **56 %** | current zoom; tap it to fit the column width to the window (`0`) |
| **▣** view lock | locked: the note's column stays centred and you cannot drift sideways. Unlocked: the canvas is infinite in both directions |
| **🔒** | locks the computer, exactly like `Win+L` — it is a deliberate button at the far end, not something you hit by accident |
| **⠿** | grip: drag the toolbar to any edge of the window. The layout turns horizontal on the top and bottom edges |

Two details worth knowing:

- **It can hide.** With *Always visible* off (*Settings → Toolbar*), the bar
  slides away after 2.5 s of not being used and comes back when the pen
  approaches its edge. It never disappears in one frame — it slides and fades
  over about 200 ms, so nothing flickers.
- **Docked at the top, it swallows the tabs.** The note title and the window
  buttons become part of the bar, and empty space on the bar drags the window,
  the way a title bar would.

## Selecting, moving, scaling, rotating

![A selection with its frame and handles](images/selection.png)

Pick the select tool and draw an outline. **Everything the outline passes
through is selected** — what you circled completely and what you merely crossed.
Then:

- **inside the frame** — drag to move,
- **corner handles** — scale proportionally; the opposite corner stays put and
  stroke width scales with the content,
- **the handle above the frame** — rotate around the centre,
- **touching the note outside the frame** — puts the selection down exactly
  where it is (nothing jumps) and starts a new outline. `Esc`, switching tools
  and tapping the toolbar do the same.

The selection survives each gesture, so you can nudge, scale and rotate the
same content repeatedly. The whole gesture becomes **one entry in the undo
history**: one `Ctrl+Z` puts everything back.
