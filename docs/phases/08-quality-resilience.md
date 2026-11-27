# Phase 8: Quality and resilience

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 7 |
| **Design refs** | project.md §4.1 step 9 (timers), §4.5 (`RECONNECTING`), §5.1 (`receiver.js`, `sender.js`, `stats.js`, `wakelock.js`), §7 |

## Goal
The **lowest possible delay** that stays smooth on real networks, an honest delay meter, and sessions that survive network blips. Target: **about 120–250 ms** from host screen to guest screen when the connection is direct.

## Tasks

### Adaptive jitter buffer (`receiver.js`)
- [ ] Start with `jitterBufferTarget=null` (browser minimum) on both movie receivers. Where the browser lacks `jitterBufferTarget`, the controller stays off, the default is kept, and the stats panel shows "adaptive buffer unsupported".
- [ ] Every 2 s, read `freezeCount` (video) and `concealedSamples` (audio) deltas over a sliding 10 s window. If they rise, raise the target by **+50 ms** (max 300 ms).
- [ ] After 60 s stable, step down by 50 ms, back towards `null`.
- [ ] Movie audio and video always get the same value. Call receivers stay at the default.

### Auto preset (`sender.js`)
- [ ] Read `candidate-pair.availableOutgoingBitrate` and keep the **total send rate at or below 70% of it** (avoids bufferbloat on the host's upload).
- [ ] Start at 720p / 2.5 Mbps. Step up to 1080p / 6 Mbps after 20 s of consistent headroom. Step down immediately under pressure.
- [ ] Changes apply through `setParameters` only (`maxBitrate`, `scaleResolutionDownBy`), with no renegotiation.
- [ ] Manual presets: Data saver 720p / 2.5, HD 1080p / 6, Max 1080p / 10. Auto is the default.
- [ ] **Guest quality request** (`quality-request` over the data channel, guest UI picker). The host applies the lower of the guest's request and its own cap. Show the estimated data use (HD ≈ 6.7 GB, Saver ≈ 2.8 GB per 2.5 h).

### Stats and delay meter (`stats.js`, `ui/statsPanel.js`)
- [ ] Every 2 s collect:
  - candidate pair type
  - RTT
  - packet loss
  - fps and resolution
  - bitrate
  - codec and `encoderImplementation`
  - `powerEfficientEncoder` / `powerEfficientDecoder`
  - jitter buffer (`jitterBufferDelay/jitterBufferEmittedCount`)
  - decode time (`totalDecodeTime/framesDecoded`)
  - freezes
- [ ] **Estimated end-to-end delay** ≈ capture/encode estimate + RTT/2 + jitter buffer + decode. Shown in a quality badge (`● Direct 142 ms`) and a details panel. Each side sends its summary to the other over the data channel.
- [ ] **Wi-Fi spike warning:** repeated RTT spikes over 2× the median → *"Wi-Fi unstable: move closer to the router or use 5 GHz."*

### Resilience
- [ ] ICE restart (host-initiated) when the connection is `disconnected` for more than 3 s or reaches `failed`. The guest sends `restart-request`. Signaling goes over the data channel while it's open, and over the guest WS otherwise.
- [ ] Both WebSockets reconnect with exponential backoff. Each guest WS reconnect gets a new `conn_id` and key, and `seq` restarts at 0, so frames from an older connection can't be replayed.
- [ ] Rejoin grace of 120 s (re-approval as in phase 4).
- [ ] Guest **screen wake lock** (`navigator.wakeLock`), re-acquired when the page becomes visible again.
- [ ] Mobile layout: in portrait, the movie is on top with the tiles side by side underneath, then controls. In landscape, fullscreen with floating tiles.

### Timers (security)
- [ ] Idle timeout: 30 min with no guest → the session ends and the tunnel stops.
- [ ] Max session length: 6 h → warning at 5 h 50 m, then end.
- [ ] The kill switch from phase 6 is verified again here.

## Files created or changed
`static/{host,guest}/js/{receiver,sender,stats,wakelock}.js`, `static/{host,guest}/js/ui/{statsPanel,qualityPicker}.js`, `room/state.py` (timers), `tests/e2e/test_resilience.py`

## Security deliverables
- Idle and max-session timers.
- Kill switch verified.
- Reconnects never skip re-approval when a new peer connection is created.

## Tests
- [ ] **clumsy** (Windows network-impairment tool) on the host: 3% loss + 100 ms delay → the movie stays smooth (freezes under 1 a minute), the webcams degrade first, and the jitter target rises, then falls after clumsy is turned off.
- [ ] Throttle the upload to 3 Mbps → Auto stays at 720p and the RTT stays stable (no bufferbloat spike).
- [ ] Turn Wi-Fi off and on for 5 s → the ICE restart recovers without re-verification.
- [ ] A guest reload → rejoin prompt plus a new safety code.
- [ ] Idle and max timers fire (shortened for the test).
- [ ] **2.5-hour soak test:** no A/V drift, no disconnects, memory stable. Record the delay meter readings below.

## Exit criteria
- [ ] Delay meter ≈ 120–250 ms on a direct connection. The clumsy and soak tests pass.
- [ ] All tests pass.

## Results
*(fill in during the phase)*

| Test | Result |
|---|---|
| Delay meter, good network | |
| Delay meter, clumsy 3% / 100 ms | |
| Soak 2.5 h: drift / disconnects / memory | |
