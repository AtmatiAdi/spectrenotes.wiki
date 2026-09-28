# Syncing and sharing

Everything on this page is optional. With all of it switched off, SpectreNotes
never opens a network connection except to ask GitHub whether a newer version
exists — and even that can be turned off.

## How a note can merge at all

A note is not a file that gets overwritten; it is an **append-only log of
operations** — "this stroke was added", "this stroke was erased" — each stamped
with who did it and a logical clock. Two machines that edited the same note
offline end up with two logs, and merging them is simply putting both sets of
operations together. Order does not matter, nothing is lost, and there is no
server deciding who wins.

That is why sync can be *just a Git repository*.

## GitHub sync

*Menu → Account → Sign in with GitHub.* Your browser opens, you authorise, and
it hands the token back to the app by itself (a loopback redirect — nothing is
pasted by hand). The app then creates **a private repository of your own** and
pushes your notes there.

- The token is stored in `%APPDATA%\SpectreNotes`, encrypted with Windows DPAPI
  — only your Windows account on that machine can read it.
- Sync happens 10 s after you stop drawing, and whenever the window hides or
  shows. *Sync now* in the menu forces it.
- The project's authors have no access to any of it: it is your repository and
  your token, and you can revoke it in your GitHub settings at any time.
- Traffic is metered in the Account tab, so you can see what it costs on a
  tethered connection.

A second machine signs in the same way and pulls the same repository. Both can
write at once.

## Live drawing on the local network

Two devices on the same network can have the same note **open at the same
time** and see each other's strokes appear as they are drawn — including the
wet stroke still under the pen.

- Switch it on in *Settings → Local network*, then share a specific note from
  *Menu → Notes → Share on LAN*.
- Only notes you explicitly share are announced. Everything else is invisible
  to the network.
- A share can have a password. The password itself never travels: it becomes a
  key, and the other side proves it knows that key against two per-connection
  nonces, so a captured proof cannot be replayed.
- **Be aware:** the note content itself travels as plaintext TCP. The trust
  boundary is your own network (or Tailscale). The password protects against
  someone opening your note by accident, not against someone capturing traffic.
- No multicast on your network (Tailscale, some corporate Wi-Fi)? Add the
  peer's address by hand in *Account → Add peer address*.

## Spaces and folders

A *space* is a directory of notes — by default `%APPDATA%\SpectreNotes\spaces\default`.
Starting the app with a path as its argument opens a different space, which
runs as a separate instance with its own sync. Folders, on the other hand, are
just labels stored inside the note, so moving a note between folders moves no
files and merges cleanly between machines.

## Privacy

The project runs no servers and collects nothing:
[PRIVACY.md](https://github.com/AtmatiAdi/spectrenotes/blob/main/PRIVACY.md).
