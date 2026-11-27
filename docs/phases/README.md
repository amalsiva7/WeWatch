# WeWatch build phases

The design lives in [project.md](../../project.md). Each phase below turns part of it into working, tested code.

**Rules:**
- **One phase at a time.** A phase starts only when the previous one meets every exit criterion.
- **Security is built in every phase.** Each phase lists its own security deliverables and tests.
- **Keep these documents current.** Update the Status field, tick tasks as they're done, and record measurements in the phase's *Results* section.
- **Design changes go into `project.md` first**, then into the affected phase documents.
- **Branches:** `main` holds finished work. Each phase is built on its own branch (`phase/00-environment`, `phase/01-foundation`, …) and merged into `main` once its exit criteria pass.
- **No identifying details in committed files:** never IP addresses, MAC addresses, network names (SSIDs), router or ISP names, or serial numbers. *Results* sections record only non-identifying values (for example "CGNAT: no", "upload ≈ 20 Mbps"). The laptop's real details go in the git-ignored `ENVIRONMENT.local.md`.

| # | Phase | Status | Outcome |
|---|---|---|---|
| 0 | [Environment](00-environment.md) | Not started | Laptop and repo ready, toolchain pinned, encoder and network measured, direct connection proven |
| 1 | [Foundation](01-foundation.md) | Not started | Secure skeleton: two listeners, exact Host/Origin, headers + CSP, host bootstrap, launcher |
| 2 | [VLC control](02-vlc-control.md) | Not started | Host buttons drive VLC through a whitelisted localhost client |
| 3 | [Join and admission](03-join-admission.md) | Not started | Invite (token + key + PIN), encrypted claim and knock, admit/deny |
| 4 | [Call and verification](04-call-verification.md) | Not started | Video call, safety code, "Verified – start movie" gate, rejoin re-approval |
| 5 | [Movie stream](05-movie-stream.md) | Not started | VLC window + VB-Cable audio streamed with low delay |
| 6 | [Public access → **MVP**](06-public-access-mvp.md) | Not started | A phone on mobile data joins through the tunnel with QR + PIN and watches |
| 7 | [Talk-over audio](07-talk-over-audio.md) | Not started | Echo-free talk-over, ducking, sliders, push-to-talk |
| 8 | [Quality and resilience](08-quality-resilience.md) | Not started | Adaptive jitter buffer, Auto preset, delay meter, reconnects, timers |
| 9 | [Security review](09-security-review.md) | Not started | All tools and the manual attack checklist pass |
| 10 | [Polish and docs](10-polish-docs.md) | Not started | Complete README. A fresh setup works by following it |

**Status values:** Not started · In progress · Blocked (say why) · Done (date).

## Dependency chain
```
0 Environment → 1 Foundation → 2 VLC control → 3 Join & admission → 4 Call & verification
   → 5 Movie stream → 6 Public access (MVP) → 7 Talk-over audio → 8 Quality & resilience
   → 9 Security review → 10 Polish & docs
```

## Testing conventions (all phases)
- **One test runner, `pytest`**, with `pytest-django` (settings) and `pytest-asyncio`. Async consumers are tested with `channels.testing.WebsocketCommunicator`.
- **End-to-end tests:** Playwright (Python, `pytest-playwright`) with two browser contexts (host on `localhost:8001`, guest on `127.0.0.1:8000` in `DEV_ALLOW_LOCAL_GUEST` mode), using Chrome's fake camera and microphone.
- **Security tools:** bandit, semgrep, pip-audit and gitleaks run in phase 9, and earlier whenever a phase's security tests ask for them.
