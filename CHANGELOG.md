# Changelog

## 0.3.3 — 7 December 2026

- The menu bar panel always fits its content, with no empty space after it changes.
- Route map: click "+N more" to see all of a connection's routes, "Show fewer" to fold them up.
- Routes a gateway announces more than once are listed and added only once.

## 0.3.2 — 7 December 2026

- Reach everything behind your VPN: when a gateway announces routes only to
  its own DNS servers, Switchyard still routes the private network behind them.
- No more false red graphs on networks that block ping: the reply-time graph
  now measures with a DNS question.
- Route checks also try DNS and common ports (web, Remote Desktop) when an
  address ignores ping.

## 0.3.1 — 7 December 2026

- Runs on macOS 14 Sonoma and later. Earlier versions could not connect on
  macOS older than the newest release.
- The download is about half the size.

## 0.3.0 — 7 December 2026

Switchyard gets its own look, and shows you where your traffic goes.

- Route map: your Mac's traffic drawn as a rail yard, one track per VPN
- "Which VPN handles this?": type any address to see which connection it goes through
- Reply time: a live graph of how fast your VPN answers
- Log timeline with today's connected time at a glance
- Detect works out which kind of VPN an address is
- Help for every field in the connection editor; common options are simple switches
- New icon, a fresh dark look and animations
- Smaller, see-through menu with a settings button
- Reconnect and Show log buttons on notifications
- Fixed: the icon animation sometimes stopped halfway

## 0.2.0 — 7 December 2026

First release with automatic updates.

- New window with Status, Routes, Log, Connections, Settings and Updates pages
- Routes and DNS domains taken from the VPN; your own routes on top, each with a switch and a reachability check
- Saved passwords unlocked with Touch ID
- Helper set up through the macOS administrator prompt (Touch ID)
- Signed updates; the helper updates itself without a password
- Log filters and export, session history, menu bar timer, drop notifications
- Duplicate, export and import connections
- GlobalProtect tunnels stay up through rekeys and HIP checks
