# Security

Security is WeWatch's first priority. The full threat model is in [project.md §6](project.md#6-security-model). This page summarizes it.

## Security goals
Only the host and the one admitted, verified guest can see or hear the movie or the call, or control playback. **Nobody on the internet can reach the host's controls, files or desktop.**

## How WeWatch protects a session
- **The host app is not reachable from the internet.** It runs on `127.0.0.1:8001` and is never tunneled. The tunnel reaches only a minimal guest app on `127.0.0.1:8000`. VLC's control interface is localhost-only, with a random port and password.
- **Joining needs four things:**
  1. The single-use link (it expires in 15 min).
  2. A **6-digit PIN** told separately (3 wrong tries and the link is burned).
  3. The host's **Admit**.
  4. A **live verification**, where both people compare a 6-digit safety code before any movie data is sent. Each side's connection fingerprint is locked in (committed) before it sees the other's, so a party in the middle can't search for fake certificates that make the codes match.
  
  Rejoining after a reload needs the host's approval again.
- **The tunnel provider can't read joining traffic.** Every message through the tunnel is AES-GCM encrypted with keys derived from a secret carried in the link's `#fragment`, which browsers never send to servers. Each connection gets its own key, so replays and reordering are rejected, even across reconnects.
- **Media and controls are end to end.** WebRTC (DTLS-SRTP) runs directly between the two browsers, and controls go over an encrypted data channel. There is no relay server.
- **Your screen is safe.** Only a single window (VLC) can be captured, never an entire screen. A preview and a "Start sending" confirmation come first, and a privacy curtain (Ctrl+Shift+H) is available.
- **The app's own code is hardened:**
  - exact Host and Origin checks
  - `__Host-` SameSite=Strict cookies, with separate names and hosts for the host and guest apps, and the guest session rotated on admit
  - strict CSP with Trusted Types and SRI
  - no inline scripts, no CDN or npm code
  - input sanitization
  - private IP addresses removed from everything sent during connection setup (candidates, their related-address field and the SDP)
  - secrets never logged
  - child processes cleaned up even after a crash
- **Supply chain:**
  - Django 5.2 LTS
  - hash-pinned dependencies
  - Dependabot
  - gitleaks pre-commit
  - commits use a GitHub noreply email, and machine or network details never go into the repo
  - bandit, semgrep, pip-audit and OWASP ZAP in the security review
  - VLC older than 3.0.22 is refused

## Residual risks
These can't be fully removed by this design:
- **Cloudflare serves the guest page's JavaScript** and could, in theory, actively modify it. Passive snooping is not possible. The upgrade path is a tunnel whose TLS ends on the laptop (for example Tailscale Funnel).
- **The guest can record their screen.** No app can prevent this.
- **Malware already running on the host's Windows account** can read anything on the laptop.
- **Browser bugs:** keep Chrome, Edge and Safari updated.
- **IP addresses:** the STUN servers (Google, Cloudflare) see both public IPs during setup, and the admitted guest and the host learn each other's public IP.

## Safe use
- Send the **PIN separately** from the link (say it on a call, or send it in a different app).
- **Always compare the safety code** out loud before clicking "Verified – start movie". If it doesn't match, end the session.
- Admit only people you recognise in the live video.
- End the session (or use the kill switch) when you're done. The link dies with it.
- Keep VLC, Chrome/Edge and cloudflared updated.

## Supported versions
WeWatch is pre-release. Only the latest commit of the active branch is supported.

## Reporting a vulnerability
Please **don't open a public issue** for security problems. Use GitHub's **private vulnerability reporting** on this repository (Security tab → *Report a vulnerability*). Include steps to reproduce and the impact you saw.
