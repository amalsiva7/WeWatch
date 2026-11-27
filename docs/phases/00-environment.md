# Phase 0: Environment

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Nothing |
| **Design refs** | project.md §2.1 (bill of materials), §5.3 (host viewing), §7 (VB-Cable, encoder), §8 (connectivity), §11 (host environment checks) |

## Goal
Prepare the host laptop and the repository so that phase 1 can start on a secure, pinned, zero-cost toolchain. Also prove the things the design depends on **before any app code is written**:
- **a direct connection works** between the host's network and the guest's usual networks (there is no relay)
- **hardware H.264 encoding** works, and on which GPU
- **VLC window capture** behaves as expected
- the **network** (Wi-Fi, IPv6, CGNAT, upload) is measured

## Tasks

### Software on the laptop
- [ ] **Update VLC to ≥ 3.0.22.** Older versions have known security holes. Download only from videolan.org. Check that the installer's digital signature says *VideoLAN*. Confirm in VLC → Help → About. (The launcher reads `vlc.exe`'s file version, because `vlc --version` doesn't print reliably on Windows.)
- [ ] **Update cloudflared** (`winget upgrade --id Cloudflare.cloudflared`, or the official GitHub release). Confirm with `cloudflared --version`. Make sure `%USERPROFILE%\.cloudflared\config.yaml` does **not** exist.
- [ ] **Install VB-Cable** from vb-audio.com (admin, then reboot).
- [ ] Set VB-Cable *Max Latency* to **2048 samples** at 48 kHz. Lower it to **1536** if there's no crackle (§7).
- [ ] In VLC (Tools → Preferences → Audio), set the output device to **CABLE Input**. Keep the **Windows default playback device = your speakers or headphones** (never CABLE).
- [ ] Confirm Chrome or Edge is current and auto-update is on.
- [ ] Confirm Windows Firewall is on for all profiles and the Wi-Fi network profile is **Public**.

### Python toolchain
- [ ] Create a venv: `py -3.14 -m venv .venv`. If any dependency below has no Python 3.14 wheel, use Python 3.13 instead and record why.
- [ ] Write `requirements.in`:
  - `django>=5.2,<5.3` (5.2 LTS; 5.2.8+ is needed for Python 3.14)
  - `channels`
  - `uvicorn`
  - `websockets`
  - `httpx`
  - `cryptography`
  - `qrcode`
  - `python-dotenv`
  - `pywin32`
- [ ] Write `requirements-dev.in`:
  - `pip-tools`
  - `pre-commit`
  - `bandit`
  - `pip-audit`
  - `pytest`
  - `pytest-django`
  - `pytest-asyncio`
  - `pytest-playwright`
- [ ] Pin both with hashes: `pip-compile --generate-hashes`. Install with `pip install --require-hashes -r requirements.txt`.
- [ ] Install Playwright's Chromium: `playwright install chromium`.
- [ ] Get **semgrep**. Run it natively if supported on Windows, otherwise through WSL (already installed).

### Repository hygiene
- [ ] `.gitignore`: `.venv/`, `.env`, `logs/`, `__pycache__/`, `*.pid`, `test-results/`, `*.local.md`.
- [ ] `ENVIRONMENT.local.md` (ignored by git): the real hardware, software versions and network details of this laptop. **Committed docs never contain IP addresses, MAC addresses, SSIDs, router or ISP names, or serial numbers.**
- [ ] `.env.example`: `VLC_PATH`, `GUEST_PORT=8000`, `HOST_PORT=8001`, `DEFAULT_PRESET=auto`, `MAX_SESSION_HOURS=6`, `IDLE_TIMEOUT_MIN=30`, `DEV_ALLOW_LOCAL_GUEST=0`.
- [ ] `.pre-commit-config.yaml` with the **gitleaks** hook (blocks committing secrets).
- [ ] `.github/dependabot.yml` for `pip`, checked weekly.
- [ ] GitHub repo settings (manual):
  - Turn on Dependabot alerts.
  - If the repo is public, also turn on secret scanning with push protection, and *Private vulnerability reporting* (used by SECURITY.md).
- [ ] pip-audit baseline: `pip-audit -r requirements.txt`. Record the result below.

### Direct-connection test (the go/no-go check for "no relay")
- [ ] **`tools/p2p/p2p-test.html`:** one static page with no server logic.
  1. **NAT check:** gathers srflx candidates from both STUN servers (§8). If one local socket maps to different public ports, the NAT is strict (symmetric). The page shows only the NAT *type*, never IP addresses.
  2. **Connection test** with copy-paste signaling:
     - The laptop creates an offer and shows it as a text blob.
     - Copy the blob to the phone (for example in a chat with yourself). The phone shows an answer blob. Paste that back on the laptop.
     - The test uses the production candidate filter (project.md §5.1), then sends a test-pattern video for 60 s.
     - It shows the connection state, the candidate pair type (host / srflx / prflx), RTT and bitrate.
  - The blobs contain your public IP. Share them only with the person you're testing with.
- [ ] **Serving it to the phone:**
  - Run `python -m http.server 8091 --bind 127.0.0.1 -d tools/p2p` and `cloudflared tunnel --url http://127.0.0.1:8091`. Only that folder is served.
  - The laptop opens `http://127.0.0.1:8091/p2p-test.html`. The phone opens the tunnel URL.
  - **Stop both right after the test.**
- [ ] **Run in this order** and record each result:
  1. Your own phone on mobile data, with Wi-Fi off.
  2. An Android phone on mobile data (the guest's usual setup).
  3. A device on the guest's own home Wi-Fi.
- [ ] **Decision gate:**
  - All pass → continue with direct-only.
  - Any fail:
    1. Enable IPv6 on the router if the ISP allows it, then retest.
    2. If there's no CGNAT, apply the port-range fix (project.md §8), then retest.
    3. If it still fails, **stop and decide the relay question before phase 1**.

### Measurements
- [ ] **Encoder test page** `tools/encoder-test.html`, served with `python -m http.server 8090 --bind 127.0.0.1 -d tools` (localhost counts as a secure context):
  1. Capture the VLC video window with `getDisplayMedia`.
  2. Loop it back between two `RTCPeerConnection`s in the same page, with H.264 **High** preferred.
  3. Print `encoderImplementation`, `powerEfficientEncoder`, frame rate, resolution and bitrate. Repeat with Baseline and VP8.
  4. Watch CPU and GPU in Task Manager.
  5. **Two GPUs:** repeat with Chrome set to *Power saving* and then *High performance* in Windows Settings → System → Display → Graphics. Keep whichever gives the hardware encoder with lower CPU use.
  6. Record the results below and **decide the codec order and the GPU setting**.
- [ ] **VLC capture checks** (using the encoder test page):
  - VLC's video window covered by the browser → still captured.
  - VLC minimized → frames stop. The app must warn about this (project.md §5.3).
  - The captured resolution at the current display scaling, and the VLC window size that gives 1920×1080.
- [ ] **Wi-Fi:** `netsh wlan show interfaces`. Note the band, signal and receive/transmit rate (in `ENVIRONMENT.local.md`). Switch to 5 GHz if it's available.
- [ ] **IPv6:** check whether the laptop has IPv6 connectivity, and whether the router or ISP can enable it.
- [ ] **CGNAT:** compare the router's WAN IP (on its status page) with the public IP (the NAT check's *Show my public IP* button, hidden by default). A WAN IP in 100.64.0.0/10, or one different from the public IP, means CGNAT, and the port-range fix (§8) won't work. **Never write either IP into a committed file.**
- [ ] **Upload speed:** run any speed test and record upload Mbps. Auto 720p needs about 4 Mbps. HD needs about 8 Mbps.

## Files created
`.gitignore`, `ENVIRONMENT.local.md` (not committed), `.env.example`, `requirements.in`, `requirements.txt`, `requirements-dev.in`, `requirements-dev.txt`, `.pre-commit-config.yaml`, `.github/dependabot.yml`, `tools/encoder-test.html`, `tools/p2p/p2p-test.html`

## Security deliverables
- VLC ≥ 3.0.22 and cloudflared updated.
- The direct-connection test page shows no IP addresses by default, its server serves only `tools/p2p/`, and the temporary tunnel is stopped right after the test.
- Machine details kept in the git-ignored `ENVIRONMENT.local.md`.
- Dependencies pinned with hashes.
- gitleaks pre-commit hook active.
- Dependabot on.
- pip-audit baseline clean, or findings recorded.

## Exit criteria
- [ ] The direct-connection test passed on mobile data and the guest's Wi-Fi, or the decision gate was resolved with the user.
- [ ] VLC ≥ 3.0.22 plays a movie with audio going into CABLE Input (VB-Cable's meter moves) and no sound from the speakers.
- [ ] `pip install --require-hashes` succeeds in the venv, and `python -c "import django, channels, uvicorn, cryptography"` works.
- [ ] gitleaks blocks a test commit containing a fake secret.
- [ ] The encoder result, GPU setting and chosen codec order are recorded below.
- [ ] The capture checks, IPv6, CGNAT and upload results are recorded below.

## Results
*(fill in during the phase. Only non-identifying values here; details go in `ENVIRONMENT.local.md`.)*

| Item | Result |
|---|---|
| Direct connection: own phone, mobile data | |
| Direct connection: Android, mobile data | |
| Direct connection: guest's home Wi-Fi | |
| NAT type (host / guest networks) | |
| VLC ≥ 3.0.22 installed | |
| cloudflared updated | |
| Python version used | |
| VB-Cable Max Latency (no crackle) | |
| H.264 High `encoderImplementation` / `powerEfficientEncoder` (Power saving / High performance GPU) | |
| CPU % at 1080p30 (High / Baseline / VP8) | |
| **Chosen GPU setting and codec order** | |
| Capture: covered / minimized / 1080p window size | |
| Wi-Fi band | |
| IPv6 available? | |
| CGNAT? | |
| Upload Mbps (approx.) | |
| pip-audit | |
