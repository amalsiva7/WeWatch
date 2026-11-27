# WeWatch

Watch a movie together, live, from your own laptop. You play it in **VLC**, and one friend anywhere (another Wi-Fi network or mobile data) joins with a **QR code + PIN**. You both see the movie, see and talk to each other in small webcam tiles, and control playback together.

> **Status: design finalised, build not started.** Next: [Phase 0: Environment](docs/phases/00-environment.md).
> Setup and usage instructions will be completed in [Phase 10](docs/phases/10-polish-docs.md).

## What it does
- **Live movie streaming** from VLC on your laptop to one guest. VLC's own subtitles are included.
- **Video call** at the same time, with webcam tiles on the right and talk-over at any time without pausing (echo-free).
- **Shared controls:** play, pause and seek from either side. The host can turn guest control off.
- **Low delay:** about 120–250 ms from your screen to theirs on a direct connection, with adaptive quality.
- **Private by design:** media is encrypted end to end between the two browsers. Nobody joins without the link, the PIN, your approval and a live safety-code check.
- **Zero cost:** no hosting, no accounts, no subscriptions. See the bill of materials in [project.md §2.1](project.md#21-zero-cost-bill-of-materials).

## How it works (short)
```
Your laptop: VLC → (window capture + VB-Cable audio) → your browser ══ WebRTC, encrypted P2P ══► guest's browser
             WeWatch server (localhost only) ◄── Cloudflare quick tunnel ◄── guest joins (QR + PIN)
```
The tunnel is used **only for joining**, and everything sent through it is encrypted with a key Cloudflare never sees. After that, the movie, the call and the controls flow directly between the two browsers.

## Requirements
| Host (you) | Guest |
|---|---|
| Windows 10/11 laptop | Phone or computer with current **Chrome, Safari or Edge** (not an in-app browser) |
| VLC **≥ 3.0.22** | Camera and microphone |
| Chrome or Edge (latest) | Internet (mobile data works: about 2.8–6.7 GB per 2.5 h movie) |
| Python 3.13 / 3.14 | |
| cloudflared (free, no account) | |
| VB-Cable (free) | |
| Upload of about 4 Mbps or more (8+ for HD) | |

## Documents
| Document | What's in it |
|---|---|
| [project.md](project.md) | The full design: decisions, architecture, protocols, security model, quality, connectivity |
| [docs/phases/](docs/phases/README.md) | Build phases 0–10 with tasks, tests and exit criteria |
| [SECURITY.md](SECURITY.md) | Security goals, design summary, residual risks, vulnerability reporting |
