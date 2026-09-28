# Troubleshooting

## "Windows protected your PC" when installing

The installer is not signed with a code-signing certificate yet, so SmartScreen
warns about it: *More info → Run anyway*. Every release ships
`SHA256SUMS.txt`, so you can check that the file you downloaded is exactly the
file that was published:

```powershell
Get-FileHash .\SpectreNotes-Setup.exe -Algorithm SHA256
```

Free code signing for open-source projects is provided by
[SignPath Foundation](https://signpath.org/), and an application is in
progress. Until it is granted, expect the warning.

## The antivirus removed the app

It has happened: Microsoft Defender flagged a release as
`Trojan:Win32/Barefoos.A!ml`. The `!ml` suffix means a machine-learning verdict
rather than a signature match. What the model sees is a brand-new, unsigned
executable with no download history that, on first run, adds itself to
autostart, hides into the tray, and can download a new version of itself and
replace its own binary. Each of those is a feature here; together they look
like a pattern.

If it happens to you:

1. *Virus & threat protection → Protection history → Restore*.
2. Check the restored file against `SHA256SUMS.txt` from the release.
3. Please report the false positive to Microsoft —
   <https://www.microsoft.com/en-us/wdsi/filesubmission>, category *Software
   developer*, "Incorrectly detected as malware". Verdicts usually come back
   within hours and are pushed to everyone as a definitions update.

Every release is now scanned with Defender **before** it is published, and the
in-app updater verifies SHA-256 sums before replacing anything. Do not add an
antivirus exclusion for the application folder — that is exactly the folder
that should be scanned.

## It did not start with Windows

Autostart is an entry in your user's `Run` key. Antivirus remediation, cleanup
tools and moving the application can remove it, and until recently the app had
no way of knowing that had happened — it simply did not start, and the setting
showed *off*.

Now the choice is remembered in `config.txt`, and the installed copy restores
the `Run` entry at startup whenever it is missing or points at an old path. If
you want it off, turn it off in *Settings → System*; the app never turns it on
by itself. Repairs are noted in `%APPDATA%\SpectreNotes\partner.log`.

## Ink lags, or the pen feels wrong

Press `H` for the diagnostic HUD and look at:

- **pen Hz** — should be well above your screen's refresh rate (180–240 is
  normal). If it shows about 120, sample history is not working and half the
  data is being lost.
- **samples per message / from history** — proof that the batched samples
  Windows holds back are actually being collected.
- **input→present** — from the newest sample's timestamp to the frame being
  presented. That is the part of the chain the application controls.
- **GPU** — must show the integrated GPU. If it shows a discrete card, the
  adapter choice is wrong and the app is waking hardware it should not.

Also try *Settings → Display → VSync: off*, which trades occasional tearing for
the lowest latency, and check *Pen → Ignore pressure below* if strokes start
before you actually press.

## Strokes from another machine are missing

Check *Menu → Account → Sync*: it says how many local commits are waiting and
when the last exchange with GitHub or a LAN peer happened. *Sync now* forces
it. Merging never overwrites: both sides' strokes end up in the note, because
the note is an append-only log rather than a file that gets replaced.

## Something else

Use *Settings → Send feedback* in the app — it opens an issue for you, with the
version, Windows build and GPU already filled in. Existing reports:
<https://github.com/AtmatiAdi/spectrenotes-releases/issues>.
