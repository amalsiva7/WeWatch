# Phase 6: Public access → MVP

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 5 |
| **Design refs** | project.md §3 (trust boundaries), §4.1 steps 6–8 and 10, §4.2 (`tunnel.py`), §6.2 rows 1, 5, 12, §8 |

## Goal
A real guest on **another network (a phone on mobile data)** joins through the Cloudflare quick tunnel with QR + PIN, is verified, and watches the movie with the call and controls. **This is the MVP.**

## Tasks

### Tunnel (`room/tunnel.py`)
- [ ] `Tunnel` interface with `start()`, `public_origin`, `healthy()` and `stop()`.
- [ ] `QuickTunnel`:
  - Runs `cloudflared tunnel --url http://127.0.0.1:8000 --no-autoupdate --metrics 127.0.0.1:<free port>`, added to the Job Object.
  - Reads the hostname from the metrics `/quicktunnel` endpoint. Falls back to parsing stderr for `https://*.trycloudflare.com`.
- [ ] Startup order:
  1. Confirm we own port 8000 with the `/healthz` nonce.
  2. Start the tunnel.
  3. Call `https://<tunnel>/healthz` and compare the nonce.
  4. Only then publish the invite.
- [ ] The runtime config gets the **exact** tunnel host and origin: `ALLOWED_HOSTS` gets the exact host appended, `CSRF_TRUSTED_ORIGINS` gets the exact origin, and `ExactHostMiddleware` and `ExactOriginValidator` use them on the guest app.
- [ ] **Pre-flight:** refuse to start the tunnel if `DEV_ALLOW_LOCAL_GUEST=1`.
- [ ] **Tunnel monitor:**
  - If cloudflared exits or health fails, restart it. The new URL rotates the invite, and the host gets `tunnel` status.
  - **An active WebRTC session continues.**
- [ ] **Kill switch:** a host UI button (and Ctrl+C) runs `end`. It stops cloudflared immediately, so the URL dies at once.
- [ ] Client IP comes only from `Cf-Connecting-IP` on the guest app (for rate limits and audit).

### Host UI
- [ ] The invite card shows the real tunnel URL as a QR code, with the PIN, an expiry countdown and the tunnel status (connected or restarting).

### Real-world testing
- [ ] Android Chrome on **mobile data, with Wi-Fi off**.
- [ ] iOS Safari on mobile data.
- [ ] A guest on a different home Wi-Fi.
- [ ] If any of these fail at the pre-check: try the guest swapping networks. If CGNAT is absent (phase 0), apply the optional port-range fix (§8) and retest. Record the outcome.

### Optional (stretch)
- [ ] `SshTunnel` backup implementation (`localhost.run` / Pinggy) for when quick tunnels are unavailable. Joining only.

## Files created or changed
`room/tunnel.py`, `room/management/commands/wewatch.py`, `wewatch/middleware.py`, `room/origin.py`, `static/host/js/ui/qrCard.js`, `tests/tunnel/test_live_tunnel.py`

## Security deliverables
- The tunnel reaches port 8000 (guest app) only.
- Exact tunnel host and origin.
- Nonce-verified ownership of the port.
- DEV mode can't be combined with the tunnel.
- Kill switch.
- The session survives a tunnel drop.

## Tests
These run against the live tunnel.
- [ ] `https://<tunnel>/host`, `/host/qr.svg`, `/ws/host` → 404 (they don't exist on the guest app).
- [ ] A WS to `wss://<tunnel>/ws/guest` with `Origin: https://other.trycloudflare.com` → refused.
- [ ] A request with a spoofed `X-Forwarded-For` doesn't change the IP recorded in the audit log.
- [ ] **OWASP ZAP baseline scan** against `https://<tunnel>/j/<dummy-token>` → no high or medium findings. Record the low ones below.
- [ ] Killing cloudflared mid-movie → the movie, call and controls keep working. A new invite URL is issued.
- [ ] Kill switch → the tunnel URL stops resolving within a few seconds.

## Exit criteria (MVP)
- [ ] A phone on mobile data scans the QR code, enters the PIN, knocks, is admitted and verified, and watches the movie with the call and working controls.
- [ ] All tests pass. The ZAP baseline shows no high or medium findings.

## Results
*(fill in during the phase)*

| Guest network / device | Connected? | Candidate pair | Delay meter |
|---|---|---|---|
| Android, mobile data | | | |
| iOS, mobile data | | | |
| Other home Wi-Fi | | | |
