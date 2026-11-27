# Phase 2: VLC control

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 1 |
| **Design refs** | project.md §4.1 step 4, §4.2 (`vlc.py`), §4.4 B (host WS `control`, `vlc`), §6.2 rows 4, 7, 14 |

## Goal
The host's buttons control the real VLC through a **localhost-only, password-protected, whitelisted** client. VLC status reaches the host UI every second.

## Tasks
- [ ] **`VlcProcess`** (`room/vlc.py`):
  1. Find VLC from `VLC_PATH`, or the default install path.
  2. **Version gate:** read `vlc.exe`'s file version (`win32api.GetFileVersionInfo`; `vlc --version` doesn't print reliably on Windows) and refuse to start below 3.0.22.
  3. Pick a random free loopback port (bind `127.0.0.1:0`) and a random 24-byte password.
  4. Launch VLC with:
     - `--extraintf=http --http-host=127.0.0.1 --http-port=<port> --http-password=<pw>` for the HTTP interface
     - `--no-embedded-video --no-video-deco --no-video-title-show --no-qt-fs-controller` for the clean video window
  5. Add the process to the Job Object.
  6. Wait until `status.json` answers (10 s timeout).
- [ ] **`VlcClient`:**
  - `httpx.AsyncClient` with Basic auth (empty user) and a 2 s timeout.
  - Methods: `status()`, `toggle()` (`pl_pause`), `pause()` (`pl_forcepause`), `resume()` (`pl_forceresume`), `seek_abs(s)`, `seek_rel(±s)`, `volume(v)`.
  - **No other commands exist** in the client.
- [ ] **Bounds:**
  - `seek_abs`: 0..length.
  - `seek_rel`: −3600..3600.
  - `volume`: 0..320, **host only**.
  - Values must be finite numbers. Anything else is rejected before any HTTP call.
- [ ] **Poller** (every 1 s):
  - Normalizes status to `{state, time, length, title, volume}`. `title` is treated as untrusted: run it through `sanitize.py`, max 120 characters.
  - Sends it to the host WS group.
  - Survives VLC restarts and errors.
- [ ] **Host WS `control` handler:**
  - Accepts `{action, value, actor}`. In this phase `actor` is always `host`.
  - The server re-validates everything.
- [ ] **Host UI control bar** (`static/host/js/controls.js`):
  - play/pause, −10 s / +10 s
  - seek slider (smooth progress between updates, sends `seek_abs` on release)
  - VLC volume
  - keyboard shortcuts: Space = play/pause, ←/→ = ±10 s

## Files created or changed
`room/vlc.py`, `room/sanitize.py` (title part), `room/host_consumer.py`, `room/templates/room/host.html`, `static/host/js/controls.js`, `room/tests/test_vlc.py`

## Security deliverables
- VLC bound to 127.0.0.1 with a random port and password.
- Command whitelist and bounds.
- Version gate.
- VLC titles sanitized.
- VLC's own web UI is never opened or proxied.

## Tests
These use `httpx.MockTransport` as a fake VLC.
- [ ] Only the whitelisted commands are ever sent. Any other action → rejected.
- [ ] Out-of-range, `NaN`, `Infinity` and string values → rejected, with no HTTP call made.
- [ ] `volume` with `actor:'guest'` → rejected (enforced from phase 4 on, tested here).
- [ ] A mocked file version of 3.0.21 → the launcher refuses to start. 3.0.22 → it starts.
- [ ] A title containing `<script>`, control characters or bidirectional overrides comes out sanitized.
- [ ] Manual: `netstat -ano` shows VLC listening only on `127.0.0.1:<random port>`.

## Exit criteria
- [ ] The launcher starts VLC with a borderless video window. The host buttons and shortcuts control playback.
- [ ] The seek bar and time update every second.
- [ ] All tests pass.

## Results
*(fill in during the phase)*
