# WeWatch: secure watch-together over your own laptop

> **Status:** design finalised. Next step: [Phase 0: Environment](docs/phases/00-environment.md).
> This document describes the **current** design only. Earlier versions are in git history.

**Documents**
| Document | Purpose |
|---|---|
| `project.md` (this file) | The full current design: decisions, architecture, protocols, security model, quality, connectivity |
| [docs/phases/](docs/phases/README.md) | One document per build phase: tasks, files, security deliverables, tests, exit criteria |
| [SECURITY.md](SECURITY.md) | Security goals, design summary, residual risks, how to report a vulnerability |
| [README.md](README.md) | Project overview and quick links |

## 1. Goal
The host plays a movie in **VLC** on a Windows laptop. One remote guest on any network joins with a QR code or link plus a **PIN**, and the host must **admit and verify** them. Both people watch the movie live, see each other in webcam tiles on a right-side panel, can **talk at any time without pausing**, and can both control playback (when the host allows it). Nothing is publicly hosted, and the **operating cost is zero**: only free services and open-source or free tools.

**Priorities:**
1. Security.
2. Lowest delay and stream quality.
3. Simplicity.

The scope is 2 people, and the design allows more later.

## 2. Key decisions
| Topic | Decision | Why |
|---|---|---|
| Server | Python **Django 5.2 LTS + Channels**, served by **two Uvicorn listeners** in one asyncio loop, single process, no database | Security patches until 2028. HTTP + WS. Host and guest apps separated by construction |
| Host app | Listens on `127.0.0.1:8001`, opened only as `http://localhost:8001`, **never tunneled** | Host routes don't exist from the internet |
| Guest app | `127.0.0.1:8000`, the only thing the tunnel reaches, with a minimal set of routes | Smallest possible attack surface |
| Public access | **Cloudflare quick tunnel** (`cloudflared`, Apache-2.0, no account) behind a swappable `Tunnel` interface. Optional backups: `localhost.run`, Pinggy | Free. Used **only for joining** |
| Signaling privacy | **AES-GCM envelope** with a 256-bit key carried in the invite URL `#fragment` | Cloudflare relays only ciphertext: no SDP, IPs, PIN, name or snapshot |
| Media | **WebRTC peer-to-peer**, DTLS-SRTP end to end | Lowest delay, encrypted between the two browsers |
| NAT traversal | **Direct only**: public STUN (`stun.cloudflare.com`, `stun.l.google.com:19302`). Optional free fix: Chrome UDP port range + router port forward | No relay, no accounts, no cost |
| In-session control | **WebRTC data channel `control`** | End to end. The session survives a tunnel drop |
| Movie video | `getDisplayMedia` of VLC's **borderless video-only window**, window surfaces only | Clean picture with subtitles included and no desktop exposure |
| Movie audio | **VB-Cable** (fallback: system audio from a screen share plus headphones) | Clean stereo and talk-over without echo |
| Playback | VLC **HTTP interface** on 127.0.0.1, random port and password, whitelisted commands. **VLC ≥ 3.0.22 required** | Both users control the real VLC |
| Admission | Single-use link + **6-digit PIN** (3 tries) + host admit + **live verification with a safety code** before the movie starts | A leaked link or a stolen photo can't get the movie |
| Browsers | Host: Chrome/Edge (latest). Guest: modern Chrome, Safari or Edge, **not in-app browsers** | Capture, codecs, security features |

### 2.1 Zero-cost bill of materials
| Component | Cost | Licence |
|---|---|---|
| Python, Django, Channels, Uvicorn, httpx, qrcode, cryptography | Free | Open source |
| cloudflared quick tunnel (no account) | Free | Apache-2.0 |
| Public STUN servers (Cloudflare, Google) | Free | Service |
| VLC media player | Free | GPL |
| Chrome / Edge | Free | Freeware |
| VB-Cable | Free (donationware) | Not open source (the only one) |
| Security tools: bandit, semgrep, pip-audit, gitleaks, OWASP ZAP, Playwright | Free | Open source |
| GitHub repo, Dependabot, secret scanning | Free | Service |

There are no accounts, cards or subscriptions. The real costs are your internet upload and **the guest's mobile data**: HD for 2.5 hours ≈ 6.7 GB, Data saver ≈ 2.8 GB.

## 3. System architecture
```
┌──────────────────────────────── Host laptop (Windows) ─────────────────────────────────┐
│                                                                                         │
│  Host browser ──http://localhost:8001──► HOST APP (Uvicorn #1, 127.0.0.1:8001)          │
│   · getDisplayMedia(VLC window)           host UI, host WS, QR, admit/verify/kick       │
│   · getUserMedia(VB-Cable, cam, mic)               │                                    │
│                                                    │ shared RoomState (memory)          │
│  cloudflared ──────────────────────────► GUEST APP (Uvicorn #2, 127.0.0.1:8000)         │
│   (quick tunnel → 8000 only)              /j/<token>, claim, /room, /ws/guest, static   │
│                                                    │                                    │
│                                          VLC client ──HTTP 127.0.0.1:rand──► VLC.exe ──► VB-Cable
└─────────────────────────────────────────────────────────────────────────────────────────┘
        ▲ https (join + encrypted signaling only)
 Guest browser ◄═════════ WebRTC DTLS-SRTP, direct P2P ═════════► Host browser
   stream "movie": VLC video + movie stereo audio    stream "call": webcam + mic (both ways)
   data channel "control": play/pause/seek, VLC status, state, stats, quality requests
```

**Trust boundaries:**
- **Cloudflare edge:** sees TLS-terminated joining traffic, but every application payload inside is AES-GCM ciphertext. It sees the token in the URL path, timing and IPs. It **serves the guest page's JavaScript**, which is the main residual risk (§6.4).
- **STUN servers:** see both public IPs during connection setup.
- **Media and data channel:** end to end between the two browsers.
- **Host app, VLC, guest app:** loopback only. Only cloudflared reaches the guest app.

**Control path in a session:**
1. The guest presses a button, which goes over the data channel to the host browser.
2. The host browser checks the "guest can control" setting and the schema.
3. It sends the command to the host app over the localhost WS. The server checks it again and calls VLC.
4. VLC status (polled every 1 s) goes back to the host browser over the localhost WS, then over the data channel to the guest.

## 4. Backend architecture

### 4.1 Process and lifecycle (`python manage.py wewatch`)
1. Load `.env` and generate per-launch secrets: `SECRET_KEY`, single-use `HOST_BOOTSTRAP_KEY`, `VLC_PASSWORD`, `HEALTH_NONCE`.
2. **Pre-flight checks** (refuse to start on a failure marked ✖):
   - ✖ VLC ≥ 3.0.22 (read from `vlc.exe`'s file version, because `vlc --version` doesn't print reliably on Windows)
   - ✖ ports 8000 and 8001 free
   - ✖ no `~/.cloudflared/config.yaml` (it breaks quick tunnels)
   - ✖ `DEV_ALLOW_LOCAL_GUEST` is not set. This local-testing mode lets the guest app accept `127.0.0.1:8000`, so it can never run together with the tunnel
   - ⚠ VB-Cable device present
   - ⚠ Windows default output is not CABLE
   - ⚠ Wi-Fi band and link speed
   - Kill stale child processes from a previous run (PID file).
3. Create a **Windows Job Object** (kill-on-close). Every child process (VLC, cloudflared) joins it, so none survive a launcher crash.
4. Launch VLC:
   - `--extraintf=http --http-host=127.0.0.1 --http-port=<random free> --http-password=<secret>` for the HTTP interface
   - `--no-embedded-video --no-video-deco --no-video-title-show --no-qt-fs-controller` for the clean video window
   
   Wait until `status.json` answers.
5. Start both Uvicorn servers with `proxy_headers=False`, `server_header=False`, `access_log=False` and `ws_max_size=65536`:
   - Host app on 127.0.0.1:8001.
   - Guest app on 127.0.0.1:8000.
   
   Background tasks: VLC poller (1 s), janitor (5 s: expiries, timeouts), tunnel monitor.
6. Confirm **we own port 8000**: `GET 127.0.0.1:8000/healthz` must return `HEALTH_NONCE`.
7. Start `cloudflared tunnel --url http://127.0.0.1:8000 --no-autoupdate --metrics 127.0.0.1:<port>`.
   - Read the hostname from the metrics `/quicktunnel` endpoint (more robust than parsing logs).
   - Store the exact tunnel host and origin in `RoomState`.
   - Run `/healthz` through the tunnel and check the nonce.
8. Open `http://localhost:8001/host?key=HOST_BOOTSTRAP_KEY`. The key is **single-use**: it is exchanged for the host cookie and then invalid.
9. Shutdown (Ctrl+C, kill switch, max session 6 h, idle 30 min with no guest):
   - Send `end` to clients and kill cloudflared.
   - The Job Object guarantees cleanup. VLC can optionally keep running.
10. If cloudflared dies: the active session continues over WebRTC, and ICE restarts are signaled over the data channel. Restart the tunnel with a new URL, rotate the invite and notify the host. A guest who reloads after a tunnel restart needs the new link, because their cookie belongs to the old tunnel host.

### 4.2 Modules
| File | Responsibility |
|---|---|
| `wewatch/settings.py` | DEBUG=False, no DB/admin/auth/sessions apps, Django 5.2 LTS, logging with a redaction filter, Channels in-memory layer |
| `wewatch/host_asgi.py` / `wewatch/guest_asgi.py` | Two ASGI apps with **separate URLconfs**. The guest app has no host routes at all |
| `wewatch/middleware.py` | `ExactHostMiddleware` (host app: only `localhost:8001` and no `Cf-*` headers; guest app: exactly the current tunnel host, or `127.0.0.1:8000` in DEV mode), `SecurityHeadersMiddleware` (per-app CSP and headers, §6.3), `NoStoreMiddleware` |
| `room/origin.py` | `ExactOriginValidator` for WS: the Origin must equal the exact host or tunnel origin (no wildcards, a missing Origin is refused) |
| `room/state.py` | `RoomState` singleton behind `asyncio.Lock`: invite (token hash, key K, PIN hash, expiry, attempts), tunnel host, host connection, guest session, phase (§4.5), `guest_can_control`, rate limiters, timers |
| `room/crypto.py` | AES-GCM envelope (`cryptography` lib). Keys are derived from K with HKDF-SHA256: a claim key and one key per WS connection (§4.4). Random 96-bit IV, sequence numbers per direction, AAD. Constant-time compares. Token and PIN hashing |
| `room/host_views.py` | Host bootstrap, host UI, QR SVG, invite rotate, settings |
| `room/guest_views.py` | `GET /j/<token>` (no side effects), `POST /j/<token>/claim`, `GET /room`, `POST /room/session`, `GET /healthz` |
| `room/host_consumer.py` | Host WS: admit, deny, verify, kick, end, settings, controls → VLC, signaling relay to the guest |
| `room/guest_consumer.py` | Guest WS: encrypted envelope only. Knock, signaling relay to the host, ICE-restart request |
| `room/schemas.py` | Strict validators for each message type (keys, types, lengths, ranges). Mirrored in `static/*/js/schemas.js` |
| `room/sanitize.py` | Name normalization (NFKC, strip control and bidirectional-override characters, 1–32 chars), JPEG snapshot validation (FFD8FF header, ≤ 64 KB, decodable) |
| `room/vlc.py` | `VlcProcess` (launch, version gate from `vlc.exe`'s file version via `win32api.GetFileVersionInfo`, Job Object). `VlcClient` (httpx, Basic auth, short timeouts): `status`, `toggle`, `pause`, `resume`, `seek_abs`, `seek_rel`, `volume` (host only). Values bounded |
| `room/ice.py` | Static STUN list, no credentials |
| `room/tunnel.py` | `Tunnel` interface. `QuickTunnel` (start, metrics hostname, nonce health, stop). Optional `SshTunnel` (localhost.run / Pinggy) |
| `room/jobobject.py` | Windows Job Object (via `pywin32`) + PID file |
| `room/qr.py` | QR SVG of the invite URL including `#k` (rendered only in the host app) |
| `room/static_serve.py` | Allowlisted static files per app (host and guest bundles kept separate), SRI hash manifest computed at startup. Django's DEBUG static serving is never used |
| `room/audit.py` | JSON-lines `logs/audit.log`: event, time, IP, sanitized name, control actor. No secrets. Daily rotation, 7-day retention |
| `room/management/commands/wewatch.py` | Orchestrates §4.1 |

### 4.3 HTTP endpoints
**Host app (listens on 127.0.0.1:8001, reached only as `http://localhost:8001`):**

| Method / path | Access | Purpose |
|---|---|---|
| GET `/host?key=` | Bootstrap key (single-use) | Sets `__Host-ww_host` (Secure, HttpOnly, SameSite=Strict, Path=/), invalidates the key, redirects to `/host` |
| GET `/host` | Host cookie | Host UI |
| GET `/host/qr.svg` | Host cookie | QR of the current invite (URL + `#k`) |
| POST `/host/invite/rotate` | Host cookie + CSRF | New token, key and PIN |

**Guest app (127.0.0.1:8000, the only thing the tunnel reaches):**

| Method / path | Access | Purpose |
|---|---|---|
| GET `/j/<token>` | Public | **No side effects.** Static join page: browser check, in-app browser warning, reads and strips `#k`, PIN and name form. Invalid or expired tokens show the same generic page (no oracle) |
| POST `/j/<token>/claim` | Token + envelope under K | Decrypts `{name, pin, nonce}` and checks the token and PIN. **Success:** burns the token, issues the `__Host-ww_guest` session cookie. **Failure:** attempts+1, and the 3rd failure burns the token, alerts the host and rotates the invite. Rate limit 10 per minute per `Cf-Connecting-IP`. CSRF-exempt by design: a forged request can't build a valid envelope without K |
| GET `/room` | Guest cookie | Waiting, verify and watching UI (one page with states) |
| POST `/room/session` | Guest cookie + one-time `rotate_ticket` inside an envelope | Called once, right after `admitted`. Sets a new `__Host-ww_guest` value and invalidates the old one (a WebSocket can't set cookies) |
| GET `/healthz` | Public | Returns `HEALTH_NONCE` (used by the launcher. It is not a secret, it just proves ownership of the port) |
| `/static/guest/*` | Public | Guest JS and CSS only, with SRI hashes |

**Cookies:**
- All cookies use the `__Host-` prefix, Secure, HttpOnly, SameSite=Strict.
- Distinct names: `__Host-ww_host` (host session), `__Host-ww_host_csrf` (host CSRF), `__Host-ww_guest` (guest session). The guest app sets no CSRF cookie.
- **Cookies aren't isolated by port**, so the host app answers only on `localhost` and DEV guest mode only on `127.0.0.1`. These are two different hosts, so each gets its own cookie jar.
- The guest session ID rotates on admit (`POST /room/session`).
- Tokens are stored only as SHA-256 hashes.

### 4.4 Message protocols
**Envelope** (every guest WS frame and the claim body):
`{v:1, seq:<n>, iv:<96-bit b64>, ct:<AES-GCM(key, json, aad)>}`.
- **Keys** are derived from K with HKDF-SHA256. K itself never encrypts anything.
  - **Claim:** key = `HKDF(K, info="ww-claim")`, AAD = `v‖"claim"‖token_hash`, `seq` = 0.
  - **Guest WS:** on every connect, the server's first frame is a plaintext `hello{conn_id}` (128-bit random). Key = `HKDF(K, salt=conn_id, info="ww-ws")`, AAD = `v‖dir‖seq`. `seq` starts at 0 on each connection, so frames recorded on an older connection fail authentication on a new one.
- Frames whose sequence number doesn't increase, or that fail to authenticate, close the socket (4400).
- Frames are capped at 64 KB.

**A. Guest WS `/ws/guest`** (guest app, through the tunnel, encrypted):

| type | dir | payload | notes |
|---|---|---|---|
| `knock` | G→S | `name`, `snapshot` (JPEG data, ≤ 64 KB) | once per session. Rate-limited |
| `signal` | both | `{commit}` H→G, `{fp}` G→H, `{sdp, r}` offer H→G, `{sdp}` answer G→H, `{candidate}` both | relayed to or from the host only after admission. Order enforced: commit → fp → offer → answer (§4.6) |
| `restart-request` | G→S | — | asks the host for an ICE restart (used when the data channel is down) |
| `ping` | both | — | every 20 s |
| server events | S→G | `hello` (plaintext, first frame), `waiting`, `admitted`, `denied`, `kicked`, `ended`, `rejoin-pending`, `error` | `hello` carries `conn_id`. `admitted` carries the STUN server list and a one-time `rotate_ticket` |

**B. Host WS `/ws/host`** (host app, localhost, not encrypted at the app layer because it's loopback):
- **Host → server:**
  - `admit`, `deny`, `verified`, `kick`, `end`
  - `settings{guestCanControl}`
  - `control{action, value, actor}`: `actor:'guest'` is re-checked against `guest_can_control`, and volume is refused for the guest
  - `signal`
  - `rejoin-allow` / `rejoin-deny`
  - `invite-rotate`
- **Server → host:**
  - `knock` (name, snapshot, IP)
  - `pin-failed`
  - `signal`
  - `vlc` (status every 1 s)
  - `invite` (URL, PIN, expiry)
  - `rejoin-request`
  - `tunnel` (status)

**C. Data channel `control`** (host ↔ guest, end to end, JSON ≤ 16 KB, schema-checked, more than 20 invalid messages closes the channel):

| type | dir | payload |
|---|---|---|
| `control` | G→H | `action`: `toggle`/`pause`/`resume`/`seek_rel`/`seek_abs`, `value`. The host browser drops it if control is off or rate exceeded (5/s), otherwise forwards to the host WS with `actor:'guest'` |
| `vlc` | H→G | `{state, time, length, title, volume}` every 1 s (only after verification) |
| `notice` | both | `{actor, action, at}` → toasts |
| `state` | both | `{mic, cam, curtain, speaking}` |
| `stats` | both | small numbers object |
| `settings` | H→G | `{guestCanControl}` |
| `quality-request` | G→H | `{preset:'auto'\|'saver'\|'hd'}` (the host applies it, subject to its own cap) |
| `signal` | both | ICE-restart offer (H→G), answer (G→H) and candidates, with the same filters and checks as the WS path |
| `restart-request` | G→H | asks the host for an ICE restart |

**Rules:**
- Any data channel other than `control` is closed immediately.
- **The host is the only offerer.** A guest SDP that isn't an answer, or an answer whose m-line layout differs from the host's offer, is rejected and ends the session.
- **Fingerprints are fixed by the commitment (§4.6).** An SDP whose fingerprint differs from the committed one, including in an ICE restart, ends the session.
- ICE restarts are signaled over the data channel while it's open, and over the guest WS otherwise.

### 4.5 State machines
- **Invite:** `ACTIVE` (15 min, 3 PIN attempts) → `CLAIMED`, `EXPIRED`, `BURNED` (3 failures) or `ROTATED`. Exactly one invite is active at a time. Token, K and PIN rotate together.
- **Guest session:**
  1. `CLAIMED` → (knock) `KNOCKING` → (admit) `CONNECTING` (cookie rotation, fingerprint commitment, ICE, 15 s pre-check) → `VERIFYING` (call only, safety code) → (host "Verified – start movie") `WATCHING`.
  2. `WATCHING` ⇄ `RECONNECTING`. An ICE restart on the same peer connection needs no re-verification.
  3. A reload or new peer connection → `REJOIN_PENDING` → (host allows) `CONNECTING` → `VERIFYING` (new safety code). Grace window 120 s.
  4. Any state → `DENIED`, `KICKED`, `ENDED` or `FAILED_CONNECT`.
- **Room:** one host connection (a new host tab replaces the old one) and **one guest session at most**. A knock exists only for a claimed session, so knock spam needs the PIN.

### 4.6 Join and admission flow
1. **Invite:** the host UI shows the QR code and the link `https://<tunnel>/j/<token>#k=<K>`, plus a **6-digit PIN** shown only on the host screen. The host tells the guest the PIN by voice or phone, separately from the link.
2. **The guest opens the link:**
   - `GET` has no side effects, so link-preview bots and in-app browsers don't burn it.
   - The page checks WebRTC and getUserMedia support and detects in-app browsers ("Open in Safari/Chrome" + copy link).
   - JS moves `#k` into `sessionStorage` and strips it from the URL (`history.replaceState`).
3. **Claim:** the guest enters name + PIN and grants camera and mic. A notice says "The host will see a snapshot from your camera before admitting you". The browser sends `POST /claim` with the envelope. On success the token is burned and the session cookie set.
4. **Knock:** sent over the encrypted guest WS with name + snapshot. The host sees the name, the snapshot (rendered through `createImageBitmap`) and the IP.
5. **Admit:**
   - The guest receives `admitted` and immediately calls `POST /room/session` with the one-time `rotate_ticket`, which rotates the session cookie.
   - **Fingerprint commitment** (this is what makes the safety code unforgeable):
     1. The host creates its DTLS certificate (`RTCPeerConnection.generateCertificate`, ECDSA P-256) and sends `commit = SHA-256(fp_host‖r)`, where `r` is 32 random bytes.
     2. The guest creates its own certificate the same way and replies with its fingerprint `fp_guest`.
     3. The host sends the offer together with `r`. The guest checks that the commitment matches and that the offer's fingerprint equals `fp_host`.
     4. The host checks that the guest's answer carries `fp_guest`.
     
     A mismatch, or a message out of order, ends the session.
   - The host creates the peer connection: movie video and movie audio transceivers with **null tracks**, host cam with a **null track**, the host mic live, and receivers for the guest's cam and mic. It also creates the `control` data channel.
   - The host is the only offerer. The connection pre-check has a 15 s timeout (§8).
6. **Verify:** both screens show the **safety code**: 6 digits from SHA-256(`fp_host‖fp_guest`). The host sees the guest live, and they read the code aloud to each other.
   - **Why the commitment matters:** without it, a party in the middle of signaling could try millions of fake certificates in seconds until both codes matched. With it, each side's fingerprint is fixed before it sees the other's, so a fake has a 1 in a million chance, and a mismatch ends the session.
   - The host clicks **"Verified – start movie"**, which calls `replaceTrack` for the movie video, movie audio and host cam.
   - A mismatch, or Deny, ends the session.
   - If verification isn't done within 60 s, a persistent warning appears.
7. **Watching:** VLC status and guest controls go live over the data channel.
8. **Kick or End:** the host browser runs `pc.close()` immediately (the media stops at the source). The server revokes the session and rotates the invite.

## 5. Frontend architecture
Plain ES modules with no build step and no CDN, served locally with SRI. Two separate bundles: `static/host/` and `static/guest/`, so guest pages never load host code.

### 5.1 Modules
| Module | Responsibility |
|---|---|
| `envelope.js` (guest) | WebCrypto HKDF + AES-GCM: the claim key and per-connection keys derived from K (kept in `sessionStorage`), sequence numbers, AAD. Wraps the guest WS and waits for `hello{conn_id}` |
| `signaling.js` | WS client: reconnect with backoff, typed `send()`, event emitter |
| `rtc.js` | `PeerSession`: the host is the only offerer, pre-generated certificates and the fingerprint commitment (§4.6), fixed transceiver layout (§5.2), null tracks until verified, SDP layout and fingerprint checks, unknown data channels rejected, ICE restart (host-initiated, over the data channel when open). **Candidate filter** applied to everything sent: drops RFC1918, 169.254/16, 100.64/10, fe80::/10, fc00::/7, WSL vEthernet and `.local` (mDNS) candidates. Rewrites the `raddr rport` of srflx and prflx candidates to `0.0.0.0 0`, because it can contain the private LAN IP. Strips `a=candidate` lines from every SDP before sending. A "same-network test mode" turns the filter off |
| `datachannel.js` | `control` channel wrapper: schema check (`schemas.js`), rate limits. The host side enforces guest permissions before forwarding |
| `sdp.js` | Codec order H.264 **High** → H.264 Baseline → VP8. Opus fmtp per m-line (movie: `stereo=1;sprop-stereo=1;maxaveragebitrate=192000;useinbandfec=1;usedtx=0`; mic: `useinbandfec=1;usedtx=1`). `x-google-start-bitrate`. `b=AS` cap on the guest cam m-line |
| `media.js` | `getCall()` (cam 640×360@24, mic with echo cancellation, noise suppression and auto gain). `captureVlcWindow()` (`displaySurface:'window'`, `monitorTypeSurfaces:'exclude'`, `selfBrowserSurface:'exclude'`, `surfaceSwitching:'exclude'`, refuses unless `getSettings().displaySurface==='window'`, warns if under 1080p, warns when frames stop arriving, e.g. VLC minimized). `getMovieAudio()` (VB-Cable by label, all processing off). `fallbackSystemAudio()` (screen video track stopped immediately, `restrictOwnAudio`, an "all system audio will be sent" warning). `blackTrack()` for the curtain. Camera off = `track.stop()` |
| `sender.js` | Movie video: `priority/networkPriority:'high'`, `maxFramerate:30`, `degradationPreference:'maintain-framerate'`. Cam: `'low'`, 500 kbps. **Auto preset** controller (§7) |
| `receiver.js` | **Adaptive-minimum** `jitterBufferTarget` controller (§7), movie audio and video matched. Feature-detected: where the browser lacks `jitterBufferTarget`, its default is kept |
| `audio.js` | `AudioContext({latencyHint:'interactive', sampleRate:48000})`. Host send path: VB-Cable → optional `DelayNode` (A/V offset, bypassed at 0) → `MediaStreamDestination`. Playback: movie gain, voice gain, ducking (voice activity detection: −60%, 150 ms attack, 600 ms release). Host local playback of the movie audio so echo cancellation can cancel it |
| `stats.js` | `getStats` every 2 s: candidate type, RTT, loss, fps, bitrate, codec, `encoderImplementation`, `powerEfficientEncoder`/`Decoder`, jitter buffer, decode time, freezes, **estimated end-to-end delay**, Wi-Fi spike detection |
| `safety.js` | Commitment `SHA-256(fp_host‖r)` and its check. 6-digit code from SHA-256(`fp_host‖fp_guest`) |
| `controls.js` | Play/pause, ±10 s, seek slider (smooth between updates, `seek_abs` on release), VLC volume (host only), shortcuts, disabled state |
| `browsercheck.js` (guest) | In-app browser detection (WhatsApp, Instagram, FB, Telegram, Line, etc.), capability checks |
| `sanitize.js` | Text only through `textContent`, through a Trusted Types policy that rejects HTML |
| `ui/*.js` | `layout`, `tiles`, `toasts`, `admitDialog` (snapshot via `createImageBitmap` → canvas), `verifyPanel` (safety code + "Verified – start movie"), `rejoinDialog`, `statsPanel`, `curtain`, `qrCard` (QR + PIN), `avOffset`, `qualityPicker` (guest) |
| `host.js` / `guest.js` | Entry points |
| `wakelock.js` (guest) | Screen wake lock, re-acquired when the page becomes visible again |

### 5.2 Transceiver layout (fixed, host is the offerer)
| Order | Kind | Direction (host) | Stream | Initial track |
|---|---|---|---|---|
| 0 | video | sendonly | `movie` | **null** until verified |
| 1 | audio | sendonly | `movie` | **null** until verified |
| 2 | video | sendrecv | `call` | host cam **null** until verified. Receives the guest cam |
| 3 | audio | sendrecv | `call` | host mic live. Receives the guest mic |
| — | data | `control` | — | created by the host |

Verification, the curtain, source changes and presets use `replaceTrack` or `setParameters`, with no renegotiation.

### 5.3 UI layout
```
┌──────────────────────────────────────────────┬──────────────────┐
│                                              │  ┌────────────┐  │
│              MOVIE (16:9, letterboxed)       │  │  Them cam  │  │
│                                              │  └────────────┘  │
│   [LIVE] [Curtain]       [● Direct 142ms ▾]  │  ┌────────────┐  │
│                                              │  │  Me cam    │  │
│                                              │  └────────────┘  │
│                                              │  Safety 482 913 ✓│
├──────────────────────────────────────────────┤  Host: QR + PIN  │
│ ⏯  -10 +10  ━━━━━━●━━━━━ 1:12:05 / 2:31:40   │  Admit / Verify  │
│ 🎬 vol ▬▬  🗣 vol ▬▬  🎤 📷  Ducking ☑  ⛶     │  ☑ Guest control │
│                                              │  A/V offset ▬▬   │
│                                              │  Quality: Auto ▾ │
└──────────────────────────────────────────────┴──────────────────┘
```
- Desktop: CSS grid `1fr 320px`.
- **Host viewing:** the host watches the in-app preview in the left pane, which stays in sync with the movie audio the browser plays. VLC's video window stays open behind the browser and must **not be minimized**, because a minimized window stops the capture. The app warns if frames stop.
- Mobile portrait: movie on top, tiles side by side, then controls. Landscape: fullscreen with floating tiles.
- Verify screen: big safety code, the guest's live video and **"Verified – start movie"** / **"Codes don't match – end"**.
- Guest "tap to start" overlay (autoplay rules). Toasts like "Guest paused at 1:12:05".

## 6. Security model

### 6.1 Assets
1. Movie and call media.
2. The host's desktop and privacy.
3. The integrity of the host laptop.
4. Control of VLC.
5. The guest's camera, mic and IP.
6. Secrets: bootstrap key, host cookie, VLC password, K, PIN, tokens.
7. Session availability.

### 6.2 Adversaries and controls
| # | Adversary | Attack | Controls |
|---|---|---|---|
| 1 | Internet scanner | Probes the tunnel URL | Only the minimal guest app is reachable, and host routes don't exist there. Random URL. Generic 404s. No server banner. Rate limits |
| 2 | Someone who obtained the link (forwarded, leaked, preview bot) | Uses the link before the guest, or a photo of the guest | `GET` has no side effects. **PIN (3 tries then burned)** sent inside the envelope. Single-use claim. 15-minute TTL. **Two-step admission with live verification** before any movie byte |
| 3 | Cloudflare (curious or compromised) | Reads or tampers with signaling, sits in the middle | **AES-GCM envelope with the fragment key** (never sent to servers), with HKDF keys per connection. Sequence numbers + AAD stop replays and reordering, including across reconnects. **Safety code with fingerprint commitment**, so it can't be brute-forced. DTLS-SRTP. In-session traffic over the data channel |
| 4 | Malicious website in the host's browser | CSRF or DNS rebinding to localhost:8001/8000 or VLC | Exact Host allowlists (host app only on `localhost:8001`). ExactOriginValidator. SameSite=Strict `__Host-` cookies with distinct names per app. CSRF with exact trusted origins. Chrome Local Network Access. VLC random port and password |
| 5 | Sibling `*.trycloudflare.com` tunnel | Cross-site WebSocket hijacking or cookie tricks | `trycloudflare.com` is on the **Public Suffix List**, so siblings are cross-site. Exact origin (no wildcard). Host-only `__Host-` cookies |
| 6 | Attacker on the host's or guest's Wi-Fi | Eavesdropping or MITM | HTTPS to Cloudflare, the envelope, DTLS-SRTP |
| 7 | Misbehaving admitted guest | Control spam, volume blasting, renegotiation tricks, extra channels, junk messages | Play/pause/seek only. Values bounded. 5/s limit. Host-only offerer + SDP layout check. Unknown data channels closed. Schemas. `b=AS` cap. Kick = host `pc.close()` |
| 8 | Stolen guest cookie | Rejoins as the guest | Session ID rotates on admit (`POST /room/session`, one-time ticket). **A rejoin needs host approval + a new safety code** |
| 9 | Host capture mistakes | Desktop, other windows or system sounds leak | Window-only picker constraints + `displaySurface` check. Preview + "Start sending". Borderless VLC video window. LIVE badge. Curtain hotkey (Ctrl+Shift+H). Fallback-mode warning. Check that the default output isn't CABLE |
| 10 | XSS (highest impact) | Script in the host page could control the capture | `textContent` only. CSP `default-src 'none'` + **Trusted Types**. SRI. Separate host and guest bundles. Name sanitization. Snapshot via `createImageBitmap`. VLC metadata treated as untrusted |
| 11 | Data leaks | Tokens in logs, LAN IPs in candidates, caching, previews | Access logs off + redaction filter. **Private, link-local, ULA, CGNAT-range, mDNS and vEthernet candidates filtered, `raddr` rewritten to `0.0.0.0`, no candidates inside SDP.** `Cache-Control: no-store`. `X-Robots-Tag: noindex`. No OG tags. Snapshots only in memory |
| 12 | Leftover exposure | A crash leaves the tunnel up, or the tunnel points at another program | **Job Object** kill-on-close. PID cleanup. **Nonce health check** before and after the tunnel starts. Idle and max-session timers. Kill switch |
| 13 | Supply chain | Malicious or vulnerable dependency | Django 5.2 LTS. Minimal deps. `--require-hashes`. No CDN or npm. pip-audit, bandit, semgrep, gitleaks. Dependabot + secret scanning |
| 14 | Known software holes | Old VLC, cloudflared or browser | **VLC ≥ 3.0.22 enforced.** Update cloudflared. Chrome auto-update |
| 15 | Host bootstrap leak | The key in browser history is reused | **Single-use** bootstrap key |
| 16 | Header and proxy tricks | Spoofed `X-Forwarded-*` | `proxy_headers=False`. IP only from `Cf-Connecting-IP` on the guest app. Host app refuses any `Cf-*` header |

### 6.3 Headers (both apps unless noted)
- **CSP:**
  - `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' blob: data:; media-src 'self' blob: mediastream:`
  - `connect-src 'self' <exact ws(s) origin>`
  - `base-uri 'none'; form-action 'self'; frame-ancestors 'none'`
  - `require-trusted-types-for 'script'; trusted-types wewatch`
- **Permissions-Policy:**
  - guest: `camera=(self), microphone=(self), display-capture=(), geolocation=(), usb=()`
  - host: also `display-capture=(self)`
- **Always:** `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Resource-Policy: same-origin`, `Cache-Control: no-store` (HTML/API), `X-Robots-Tag: noindex, nofollow`.
- **Guest app only:** `Strict-Transport-Security: max-age=31536000`.

### 6.4 Residual risks (also in SECURITY.md)
- **Cloudflare could actively modify the guest page's JavaScript** (for example to exfiltrate K). It would have to be an active, targeted attack, and passive snooping is impossible. The upgrade path is Tailscale Funnel (TLS ends on the laptop) through the `Tunnel` interface.
- The guest can screen-record what they see.
- Malware running as the host's Windows user can read anything, including the VLC password visible on the command line.
- Browser zero-days: keep browsers updated.
- The STUN providers (Google, Cloudflare) see both public IPs during setup. The admitted guest learns the host's public IP, and the host learns the guest's.
- WebRTC IPv6 candidates would reveal a global IPv6 address. Windows temporary addresses and the firewall limit this.

## 7. Stream quality and latency
**Target:** about **120–250 ms** from host screen to guest screen when the connection is direct. Voice under 200 ms.

| Area | Setting |
|---|---|
| VB-Cable | Max Latency from 7168 samples (≈150 ms) to **1536–2048** (≈32–43 ms), following the "≥ 3× app buffer" rule. Watch for crackle |
| Jitter buffer | **Adaptive minimum:** `jitterBufferTarget=null`. +50 ms steps (max 300 ms) when freezes or concealed audio rise over 10 s. Step down after 60 s stable. Movie audio and video always matched. Call tracks stay at the default. Feature-detected: browsers without `jitterBufferTarget` keep their default, and the stats panel says so |
| Encoder | **H.264 High** first so Chrome uses the Media Foundation hardware encoder. On laptops with two GPUs, Phase 0 tests which GPU Chrome should run on. Verify with `encoderImplementation` and `powerEfficientEncoder`. Fallback: Baseline (OpenH264) or VP8 |
| Movie sender | `contentHint='motion'`, `maintain-framerate`, 30 fps, high priority. Cam low priority at 500 kbps (drops first under congestion) |
| Bandwidth | **Auto preset (default):** total send ≤ about 70% of `availableOutgoingBitrate` (avoids bufferbloat lag spikes). Start at 720p / 2.5 Mbps and step up to 1080p / 6 Mbps after 20 s of headroom. Presets: Data saver 720p / 2.5, HD 1080p / 6, Max 1080p / 10. The guest can request lower quality |
| Start-up | `x-google-start-bitrate` ≈ 90% of the target (avoids 5–15 s of blur) |
| Audio | Movie: Opus stereo at 192 kbps, FEC on, DTX off, no processing. Mic: mono with echo cancellation, noise suppression, auto gain, FEC and DTX. `AudioContext` latencyHint `interactive`, 48 kHz. DelayNode bypassed at 0 |
| Lip sync | Movie audio and video share one MediaStream. A/V offset slider (0–500 ms, saved per device) fixes the capture-delay difference. Calibrate by watching a scene with clear speech |
| Delay meter | RTT, jitter buffer, decode time, estimated end-to-end delay, freezes, candidate type |
| Network | Host on Wi-Fi: band and link check at launch, warning on RTT spikes ("move closer / use 5 GHz"). Recommended: 5 GHz or Ethernet, laptop plugged in, "Best performance" power mode, NVIDIA driver current, no big uploads or cloud sync |

**Audio limitations:**
- **Host on speakers:** echo cancellation can briefly cut the host's voice in loud scenes. Headphones give the best quality.
- **iPhone guests:** with the mic on, iOS switches to "call mode", which lowers the volume and makes the sound mono. Recommend earphones.
- **In-app browsers** are blocked from joining and asked to open the link in Safari or Chrome.
- The host watches the in-app preview, which is in sync with the movie audio the browser plays. VLC's own window runs slightly ahead of that audio, so it isn't used for watching (§5.3).

## 8. Connectivity (direct only, zero cost)
- **ICE:** public STUN only (`stun.cloudflare.com:3478`, `stun.l.google.com:19302`), UDP preferred, no relay.
- **Without IPv6 on both ends**, connections depend on IPv4 NAT traversal. Most home NAT ↔ mobile NAT pairs connect. Strict (symmetric) carrier NATs may not.
- **Tested before any app code:** the Phase 0 direct-connection test (`tools/p2p/p2p-test.html`) checks the NAT type and makes a real direct connection between the host's network and the guest's usual networks (an Android phone on mobile data, the guest's home Wi-Fi).
  - **Decision gate:** if it fails, first try IPv6 on the router, then the port-range fix below. If it still fails, the relay question is decided before Phase 1.
- **Connection pre-check:** after Admit, ICE has a 15 s timeout. If it fails, both sides see "Direct connection not possible between your networks", with suggestions (guest: switch Wi-Fi↔mobile data; host: enable the port-range fix or IPv6 on the router). Candidate types on each side are logged.
- **Optional free fix** (documented in phase 0, needs admin and router access):
  1. Check the router WAN IP against the public IP. This fix is **useless behind ISP CGNAT**.
  2. Set the Chrome policy `WebRtcUdpPortRange = 50000-50100` (HKLM\SOFTWARE\Policies\Google\Chrome).
  3. Add a router DHCP reservation for the laptop and a UDP forward of 50000–50100 to it.
  4. Add a Windows Firewall inbound rule: UDP 50000–50100, `chrome.exe` only.
  5. Security note: only Chrome's ICE agent listens there, and only during calls. It needs ICE credentials, and DTLS follows.
- **Also:** enable IPv6 on the router if the ISP offers it (free, and greatly improves direct connections).

## 9. Phases
Each phase has its own document in [docs/phases/](docs/phases/README.md) with tasks, files, security deliverables, tests and exit criteria.
- Each phase ships **its own security work and tests**.
- No phase starts until the previous one meets its exit criteria.
- The phase documents are the working checklists. This table is the overview.

| # | Phase | Outcome |
|---|---|---|
| 0 | [Environment](docs/phases/00-environment.md) | Laptop and repo ready: VLC ≥ 3.0.22, VB-Cable tuned, toolchain pinned, encoder, GPU and network measured, **direct connection proven on real networks** |
| 1 | [Foundation](docs/phases/01-foundation.md) | Secure skeleton: two listeners, exact Host/Origin, headers + CSP, single-use host bootstrap, Job Object launcher |
| 2 | [VLC control](docs/phases/02-vlc-control.md) | Host buttons drive the real VLC through a whitelisted, localhost-only client |
| 3 | [Join and admission](docs/phases/03-join-admission.md) | Invite (token + key + PIN), encrypted claim and knock, admit/deny |
| 4 | [Call and verification](docs/phases/04-call-verification.md) | Video call, safety code, "Verified – start movie" gate, rejoin re-approval |
| 5 | [Movie stream](docs/phases/05-movie-stream.md) | VLC window + VB-Cable audio streamed with low delay, curtain, A/V offset |
| 6 | [Public access → **MVP**](docs/phases/06-public-access-mvp.md) | Quick tunnel. A phone on mobile data joins with QR + PIN and watches |
| 7 | [Talk-over audio](docs/phases/07-talk-over-audio.md) | Echo-free talk-over, ducking, volume sliders, push-to-talk |
| 8 | [Quality and resilience](docs/phases/08-quality-resilience.md) | Adaptive jitter buffer, Auto preset, delay meter, reconnects, timers |
| 9 | [Security review](docs/phases/09-security-review.md) | All tools and the manual attack checklist pass |
| 10 | [Polish and docs](docs/phases/10-polish-docs.md) | Complete README. A fresh setup works by following it |

## 10. Verification checklist
**Automated** (`pytest`, with pytest-django and pytest-asyncio):
- Listener separation: host routes absent on 8000.
- Exact Host/Origin on both apps. Missing Origin refused. The host app refuses `127.0.0.1:8001`.
- Cookie flags: `__Host-`, Secure, HttpOnly, SameSite=Strict. Distinct cookie names per app.
- Single-use bootstrap key.
- Invite tokens:
  - `GET /j/<token>` has no side effects.
  - A claim works once. Expired tokens fail.
  - 3 wrong PINs burn the token.
- Envelope: tampered frames rejected. Replays, reordering and frames from an older connection rejected. Python and JS HKDF/AES-GCM test vectors match.
- Session rotation: the `rotate_ticket` works once, and the old cookie stops working.
- WS auth, schemas, rate limits.
- VLC whitelist and bounds. Guest volume rejected.
- Name sanitization and snapshot validation.
- No tokens, K or PIN in logs.
- Job Object cleanup. Nonce health check.

**End to end** (Playwright with `--use-fake-device-for-media-stream --use-fake-ui-for-media-stream --auto-select-desktop-capture-source`):
- Full flow: link → PIN → knock → admit → verify → watch.
- Wrong PIN ×3.
- A preview-bot GET doesn't burn the link.
- A sibling-origin WS is refused.
- A guest offer is rejected.
- Fingerprint commitment: an offer before the commitment, a wrong `r`, or a fingerprint that differs from the committed one ends the session. A simulated signaling MITM produces different safety codes.
- No private, link-local, mDNS or vEthernet address appears anywhere in signaling, including `raddr`.
- An unknown data channel is closed.
- **Movie `bytesReceived = 0` before "Start movie".**
- Kick stops media within 1 s.
- Rejoin needs approval and shows a new safety code.
- Guest controls are blocked when the switch is off.

**Tools:** bandit, semgrep (python, django, javascript rulesets), pip-audit, gitleaks, OWASP ZAP baseline scan against the tunnel URL.

**Manual:**
- `netstat` shows only 127.0.0.1 listeners.
- nmap from another LAN device finds nothing.
- `chrome://webrtc-internals`:
  - no private candidates sent
  - H.264 with a hardware encoder
  - bitrate matches the preset
  - about 30 fps
- DevTools shows the cookie flags.
- The capture picker offers windows only.
- A 2.5-hour soak test.
- iOS Safari and Android Chrome guests.
- Killing the tunnel mid-session doesn't stop the session.

## 11. Host environment checks
| Item | Check | Why |
|---|---|---|
| GPU | Which GPU Chrome runs on (laptops with two GPUs) and whether H.264 hardware encoding works (Phase 0 encoder test) | Lowest CPU use and delay |
| Network | Wi-Fi band and link speed, IPv6, CGNAT, upload speed, direct-connection test | Quality presets and connectivity |
| Firewall | On for all profiles. Wi-Fi network profile **Public** | Keep it. Answer the Python firewall prompt with Deny (loopback only) |
| VLC | ≥ 3.0.22 | Security fixes. Enforced at launch |
| cloudflared | Current release | Security fixes |
| Chrome / Edge | Current, auto-update on | Capture APIs and security fixes |
| Python | 3.14 (3.13 fallback) | Django 5.2 LTS support |
| VB-Cable | Installed, Max Latency tuned | Movie audio path. It's the only non-open-source component |

**Machine details stay local:** the actual values for the host laptop are kept in `ENVIRONMENT.local.md`, which git ignores. Committed docs never contain IP addresses, MAC addresses, network names (SSIDs), router or ISP names, or serial numbers.

## 12. Future
- More than 2 viewers: mesh for 3–4 people, then an SFU.
- Chat and reactions over the data channel.
- Tailscale Funnel tunnel option, which closes the residual risk of Cloudflare serving the guest JS.
- Self-hosted coturn on the laptop with a port forward, only if the home connection has a public IPv4.
- Electron wrapper.
