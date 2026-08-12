# OpenBar downloads

Release builds of **OpenBar** — a floating, always-on-top dock that keeps five design tools one
click away in every app: screen measure, colour picker, screen capture, a special-character
palette, and clipboard history.

- **Buy a licence:** https://ctrlcolab.com/openbar
- **Latest download:** see [Releases](../../releases/latest)

| Platform | Build |
| --- | --- |
| Windows 10 & 11 (64-bit) | `.msi` installer |
| macOS 11+ (Apple silicon) | `.dmg`, signed and notarized |

This repository hosts published builds only; it is not the source tree. Stable download links are
served through `https://ctrlcolab.com/openbar/download/win` and `/mac`, which always resolve to the
newest release — use those rather than linking to an asset URL directly, so old links keep working
across releases.

Each release lists the SHA-256 of every file it publishes.

## Licensing

OpenBar requires a licence, which arrives by email after purchase. One licence covers **two
installs — one Windows and one Mac** — and every 1.x update.

The check is entirely offline. There is no account, no activation server, and no expiry, and the
app makes no network requests at runtime, so it keeps working on a machine that is never connected.
Downloads themselves are not gated: the installer is inert without the licence from your purchase
email, and reinstalling later needs no account and no token.

## Open source

OpenBar is built on [Electron](https://www.electronjs.org/) and Chromium, whose components are used
under their own permissive licences. The full text of those licences ships inside each download.
