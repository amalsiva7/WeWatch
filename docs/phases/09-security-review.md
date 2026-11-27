# Phase 9: Security review

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 8 |
| **Design refs** | project.md §6 (entire), §10 (verification checklist) |

## Goal
Independently check the finished app against the threat model with **automated tools and a full manual attack checklist**, fix every finding, and record the residual risks honestly.

## Tasks

### Automated tools (all free)
- [ ] `bandit -r room wewatch`. Fix all medium and high findings.
- [ ] `semgrep --config p/python --config p/django --config p/javascript`. Triage every finding.
- [ ] `pip-audit -r requirements.txt`. No known vulnerabilities. Update pins if needed.
- [ ] `gitleaks detect` over the **full git history**. No secrets.
- [ ] **OWASP ZAP baseline** against the live tunnel (the join page, claim endpoint and room page). No high or medium findings.
- [ ] The full unit, integration and end-to-end suite passes.

### Manual attack checklist
- [ ] Through the tunnel, `/host`, `/host/qr.svg` and `/ws/host` → 404.
- [ ] Replaying an old invite link, or one already claimed → generic failure.
- [ ] 3 wrong PINs → the link is burned and the host alerted.
- [ ] A preview bot (`curl` GET of the join link) doesn't burn the link.
- [ ] A third device knocking while a guest is in → refused.
- [ ] A sibling-origin WebSocket → refused. A DNS-rebinding style request (`Host: evil.com` to localhost) → refused.
- [ ] Tampered, replayed or reordered envelope frames → rejected. A frame from an older WS connection → rejected.
- [ ] A reused `rotate_ticket` → refused. The pre-rotation guest cookie → refused.
- [ ] Fingerprint commitment: a relay that swaps certificates → the safety codes differ or the session ends.
- [ ] From another LAN device, `nmap -p- <laptop LAN IP>` shows **no** WeWatch or VLC ports. Locally, `netstat -ano` shows only 127.0.0.1 listeners.
- [ ] `webrtc-internals` and the signaling log: no private, link-local, CGNAT-range, mDNS or vEthernet addresses sent, including in `raddr`.
- [ ] The host app refuses `Host: 127.0.0.1:8001`. Host and guest cookies have distinct names.
- [ ] `git log -p` over the full history: no IP addresses, MAC addresses, SSIDs, router or ISP names, or personal emails (commits use the GitHub noreply address).
- [ ] DevTools: cookies are `__Host-`, Secure, HttpOnly, SameSite=Strict. No CSP or Trusted Types violations. SRI present on every script.
- [ ] The capture picker offers **windows only**. The curtain hotkey works. The fallback mode never sends video.
- [ ] Guest controls are blocked when the switch is off. Guest `volume` is refused.
- [ ] Kick stops media within 1 s. A rejoin needs approval and shows a new safety code.
- [ ] The kill switch, idle timer and max-session timer work. After a launcher crash, no cloudflared or VLC processes remain.
- [ ] Logs contain no tokens, K, PINs, keys or cookies. The audit log rotates and keeps 7 days.
- [ ] Starting with VLC below 3.0.22 → refused.

### Threat model review
- [ ] Walk through every row of project.md §6.2 and confirm its control is implemented and tested. Link the test for each row in *Results*.
- [ ] Update §6.4 (residual risks) and `SECURITY.md` if anything changed.

## Files created or changed
Fixes as needed, `SECURITY.md`, `project.md` §6 (if needed), and this file's Results.

## Security deliverables
All tools clean, the manual checklist passed, and the threat model and residual risks are current.

## Exit criteria
- [ ] Every item above is ticked, with no open high or medium findings.

## Results
*(fill in during the phase)*

| Threat row (§6.2) | Control verified by (test / manual check) |
|---|---|
| 1 Internet scanner | |
| 2 Link holder / leak | |
| 3 Cloudflare | |
| 4 Malicious site in host browser | |
| 5 Sibling tunnel | |
| 6 Wi-Fi attacker | |
| 7 Misbehaving guest | |
| 8 Stolen guest cookie | |
| 9 Capture mistakes | |
| 10 XSS | |
| 11 Data leaks | |
| 12 Leftover exposure | |
| 13 Supply chain | |
| 14 Known software holes | |
| 15 Bootstrap leak | |
| 16 Header / proxy tricks | |
