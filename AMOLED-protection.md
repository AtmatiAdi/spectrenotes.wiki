# AMOLED protection

An OLED panel wears out where it shines. A notebook is the worst case for it:
the same toolbar, the same title, the same white page, in the same pixels, for
hours.

![Dimming waves drifting across a note](images/amoled-waves.png)

So after a while of you not writing, SpectreNotes hides its whole interface and
lets soft, slanted **bands of dimming drift across the screen**. Under a band
the note fades to black; next to it, it still glows. The bands are wavy, they
cross at different angles and move at different speeds, so within a couple of
minutes every pixel has been dark at least once — while the note stays readable
the whole time. In the picture above, a band is passing over the sketch on the
right while the list on the left is still lit.

Why bands and not the two usual tricks:

- **Pixel shift** (nudging everything by a pixel) is visible and irritating
  when you are looking at your own handwriting.
- **Global dimming** makes the note unreadable exactly when you are reading it.

The effect enters slowly on purpose: the note dims towards the brightness you
chose over 25 s, the bands only start appearing after 12 s and reach full
opacity over another 35 s, all on smooth curves. You are not supposed to notice
it beginning. **Any input ends it instantly** — the pen is enough, and it wakes
in a single frame.

## Settings

| setting | meaning |
|---|---|
| **Dimming waves** | the whole feature, on or off |
| **Laptop screen only** | protect only the built-in panel. External monitors are usually LCDs, which do not burn in, and the waves there are just annoying. The built-in panel is recognised by its connector type, not by "is it the primary monitor" |
| **Maximized only** | on by default: in a small window the waves never start, because a window jumping to fullscreen while you work next to it is obtrusive |
| **Waves after idle** | 10 s to 10 minutes, or off |
| **Note brightness during waves** | how bright the note stays between the bands, 0–100 % |

`W` turns the waves on immediately, for a look, and off again.

## Working at a docking station

With **Laptop screen only** on, the screen being protected is the laptop panel
— so work on another monitor does not count as activity for it. Typing all
afternoon on a docked display no longer keeps the laptop panel lit: it dims as
if you had walked away, while you keep working. The moment the cursor or the
focused window comes back to the panel — or the pen touches the note — the
waves end.

If the laptop panel is switched off entirely (closed lid, or a multi-monitor
mode such as NVIDIA Surround), there is nothing to protect and the protection
simply does not start anywhere.

## Working together with Spectre

On machines that also run [Spectre](https://github.com/AtmatiAdi) — a companion
tool that blacks out the laptop panel — the two would otherwise fight. When
SpectreNotes is visible on the panel and protecting it, it asks Spectre to hold
its overlay back, as a 30-second lease renewed every 10 s. If SpectreNotes is
closed, hidden or crashes, the lease expires and Spectre takes over on its own,
so the panel is never left unprotected. The diagnostic HUD (`H`) says which of
the two is in charge and why.
