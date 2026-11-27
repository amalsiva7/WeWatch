# Phase 3: Join and admission

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 2 |
| **Design refs** | project.md §4.3 (guest app), §4.4 (envelope, A, B), §4.5 (invite and session states), §4.6 steps 1–5, §6.2 rows 2, 3, 8, 10, 11 |

## Goal
A guest with the link and PIN can claim the invite, knock with a name and snapshot, and be **admitted or denied** by the host. Every tunneled payload is **AES-GCM encrypted with the fragment key**. The WebRTC call itself comes in phase 4.

Testing in this phase is local: the guest uses `127.0.0.1:8000` with `DEV_ALLOW_LOCAL_GUEST=1`.

## Tasks

### Invite (server)
- [ ] `RoomState` invite:
  - **token:** 32 random bytes, base64url. Only its SHA-256 is stored.
  - **K:** 32 random bytes, goes in the URL fragment.
  - **PIN:** 6 digits from `secrets.randbelow(10**6)`. Stored as a salted SHA-256.
  - Expires after 15 minutes. `attempts=0`.
- [ ] Token, K and PIN rotate **together** on claim, burn, expiry, kick, deny or manual rotation.
- [ ] Host UI **invite card:** QR code (`/host/qr.svg`, encoding `https://<host>/j/<token>#k=<K>`), copy-link button, the **PIN in large digits**, an expiry countdown and a "New link" button (POST + CSRF).

### Envelope (`room/crypto.py` + `static/guest/js/envelope.js`)
- [ ] Format: `{v:1, seq, iv, ct}`. AES-GCM with a random 96-bit IV. Python uses `cryptography` (AESGCM, HKDF); JS uses WebCrypto (AES-GCM, HKDF).
- [ ] **Keys from K with HKDF-SHA256** (K itself never encrypts anything):
  - Claim: key = `HKDF(K, info="ww-claim")`, AAD = `v‖"claim"‖token_hash`, `seq` = 0.
  - Guest WS: the server's first frame on every connection is a plaintext `hello{conn_id}` (128-bit random). Key = `HKDF(K, salt=conn_id, info="ww-ws")`, AAD = `v‖dir‖seq`. `seq` starts at 0 on each connection.
- [ ] The receiver rejects a `seq` that doesn't increase, any authentication failure and unknown `v`, then closes the connection (4400).
- [ ] Shared test vectors (HKDF outputs and ciphertexts) so Python and JS produce compatible output.

### Guest pages
- [ ] `GET /j/<token>`: **no side effects** (no state change, no attempt counting). Static join page.
  - `browsercheck.js`: detects in-app browsers (WhatsApp, Instagram, Facebook, Telegram, Line, Snapchat, and others) and missing WebRTC or getUserMedia support. Shows "Open in Safari/Chrome" with a copy-link button.
  - Moves `#k` into `sessionStorage` and strips the fragment with `history.replaceState`.
  - Form: name + PIN. A camera preview after permission. A notice: *"The host will see a snapshot from your camera before admitting you."*
- [ ] `POST /j/<token>/claim`, body = envelope `{name, pin, nonce}`:
  1. Rate limit: 10 per minute per `Cf-Connecting-IP` (per client IP in DEV mode).
  2. Look up the token by hash with a constant-time compare.
  3. Check expiry, then the PIN (constant time).
  4. **Wrong PIN:** `attempts+1`. On the 3rd failure the token is **burned**, the host gets `pin-failed`, and the invite rotates.
  5. **Success:** the token is burned. A session is created with `__Host-ww_guest` (Secure, HttpOnly, SameSite=Strict). Redirect to `/room`.
  - Invalid, expired and burned tokens all get the same generic response.
  - The view is `csrf_exempt`, with the reason in a code comment: a forged cross-site request can't build a valid envelope without K, and the guest app sets no CSRF cookie.
- [ ] `GET /room`: requires the guest cookie. A single page whose states are waiting → admitted → denied.

### Knock and admit
- [ ] Guest WS `/ws/guest`: cookie → session, `ExactOriginValidator`, plaintext `hello{conn_id}` first and envelope-only frames after it, one connection per session.
- [ ] The **knock** is sent once per session. It contains `name` + `snapshot`: a 320×240 JPEG at quality 0.7 from a canvas, ≤ 64 KB.
- [ ] `room/sanitize.py`:
  - Name: NFKC, strip `Cc`/`Cf` characters and bidirectional overrides, trim, 1–32 characters.
  - Snapshot: checks the `FFD8FF` header, size, and that it decodes.
- [ ] Host **admit dialog:** name, snapshot (`createImageBitmap(blob)` → canvas, never `innerHTML`), IP and time, with **Admit** / **Deny** buttons.
- [ ] **Admit:** the state becomes `CONNECTING`, and the guest gets `admitted` with a one-time `rotate_ticket`.
- [ ] **Session rotation** (a WebSocket can't set cookies): the guest JS immediately calls `POST /room/session` with the ticket inside an envelope. The server sets a new `__Host-ww_guest` value and invalidates the old one. The ticket works once and expires after 30 s.
- [ ] **Deny:** the session is revoked, the guest gets `denied`, and the invite rotates.
- [ ] Every claim, PIN failure, knock, admit and deny is written to the audit log (sanitized name, IP, time; no secrets).

## Files created or changed
`room/{state,crypto,sanitize,guest_views,guest_consumer,host_views,host_consumer,qr,schemas}.py`, `room/templates/room/{join,room}.html`, `static/guest/js/{envelope,browsercheck,signaling,guest,schemas}.js`, `static/host/js/ui/{qrCard,admitDialog}.js`, `room/tests/test_admission.py`, `tests/e2e/test_join.py`

## Security deliverables
- Fragment-key envelope with HKDF keys per connection and replay protection.
- Side-effect-free GET.
- PIN with a 3-strike burn.
- Single-use claim and 15-minute TTL.
- `__Host-` session cookie, rotated on admit through `POST /room/session`.
- Name and snapshot sanitization.
- Rate limits.
- Audit log.

## Tests
- [ ] **GET has no side effects:** 20 GETs of `/j/<token>` (simulated preview bots) → the token is still claimable.
- [ ] A claim works once. A second claim → generic failure. An expired token → generic failure.
- [ ] 2 wrong PINs then the right one → success. 3 wrong PINs → token burned, host notified, invite rotated.
- [ ] A tampered ciphertext, a replayed frame, a reordered `seq`, or a wrong K → rejected and the socket closed.
- [ ] A frame recorded on connection 1 and replayed on connection 2 (new `conn_id`) → rejected.
- [ ] Python and JS agree on the shared HKDF and AES-GCM test vectors.
- [ ] The claim rate limit triggers at 11 requests a minute from one IP.
- [ ] A guest WS without a cookie → 4401. A second WS for the same session → refused.
- [ ] A knock with a non-JPEG, an oversized snapshot, or an empty or over-long name → rejected. Bidirectional-override characters in the name → stripped.
- [ ] After admit and `POST /room/session`, the old session cookie value no longer works. A reused or expired `rotate_ticket` → refused.
- [ ] No token, K or PIN appears in any log file.
- [ ] End to end: claim with the PIN → knock → host admits → guest sees "admitted". Deny → guest sees "denied".

## Exit criteria
- [ ] A second browser profile can join with the link and PIN, and is admitted or denied by the host.
- [ ] All tests pass.

## Results
*(fill in during the phase)*
