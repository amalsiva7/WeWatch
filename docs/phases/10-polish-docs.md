# Phase 10: Polish and docs

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 9 |
| **Design refs** | project.md §7 (audio limitations), §8 (connectivity fix), §6.4 (residual risks), §11 |

## Goal
Someone setting up from scratch can install, run and use WeWatch **just by following the README**, and understands its limits and safe use.

## Tasks
- [ ] **README.md**, complete:
  - what it is
  - requirements (host and guest)
  - zero-cost note
  - one-time setup: VLC ≥ 3.0.22, cloudflared, VB-Cable and its Max Latency, VLC audio output, Python venv with `--require-hashes`
  - how to run (`python manage.py wewatch`)
  - how to invite (QR + PIN sent separately)
  - how to admit and verify (safety code)
  - controls and keyboard shortcuts
  - quality presets and guest data use
- [ ] **Troubleshooting:**
  - "Direct connection not possible" (network swap, optional port-range fix, IPv6)
  - no movie audio (VB-Cable and VLC output device)
  - echo (headphones, default output)
  - in-app browser blocked
  - blurry start
  - Wi-Fi spikes
  - VLC version refused
  - the guest's picture froze (VLC was minimized; keep it open behind the browser)
- [ ] **Audio limitations** and **residual risks** sections (copied from project.md §7 and §6.4, kept in sync).
- [ ] **Shortcuts help overlay** in the app (`?` key).
- [ ] Final cleanup: remove dead code and debug flags. Confirm `DEV_ALLOW_LOCAL_GUEST=0` in `.env.example`.
- [ ] **Fresh-setup test:** new clone + new venv on the laptop, follow only the README, and do a full session with a phone on mobile data.
- [ ] Update every phase document's Status to *Done* with dates. Update `SECURITY.md` *Supported versions*.

## Files created or changed
`README.md`, `SECURITY.md`, `static/{host,guest}/js/ui/help.js`, `docs/phases/*.md`

## Security deliverables
- The README's safe-use guidance: share the PIN separately, always compare the safety code, end the session when done, keep VLC and the browser updated.
- No debug paths are left enabled.

## Exit criteria
- [ ] The fresh-setup test passes by following only the README.
- [ ] Every phase document is marked Done.

## Results
*(fill in during the phase)*
