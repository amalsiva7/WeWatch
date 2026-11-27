# Phase 5: Movie stream

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 4 |
| **Design refs** | project.md §5.1 (`media.js`, `sdp.js`, `sender.js`, `receiver.js`, `audio.js`), §5.2, §6.2 row 9, §7 |

## Goal
After verification, the guest sees and hears the VLC movie, **in sync and with low delay**, at the best quality the link allows. Nothing except the VLC window is ever captured.

## Tasks

### Capture (`media.js`)
- [ ] `captureVlcWindow()`:
  - Calls `getDisplayMedia({video:{displaySurface:'window', frameRate:30, width:{ideal:1920}, height:{ideal:1080}}, audio:false, monitorTypeSurfaces:'exclude', selfBrowserSurface:'exclude', surfaceSwitching:'exclude'})`.
  - **Refuses** unless `track.getSettings().displaySurface === 'window'`.
  - Sets `contentHint='motion'`.
  - Warns if the captured size is under 1080p.
  - Warns when frames stop arriving (for example, VLC minimized). The host keeps VLC's window open behind the browser and watches the in-app preview (project.md §5.3).
- [ ] **Preview + confirm:** a local muted preview with "This is what your guest will see", then a **"Start sending"** button. The preview stays in the host's left pane as the host's own view of the movie. Only after that, and only in `WATCHING`, do the movie tracks get attached.
- [ ] `getMovieAudio()`:
  - Uses `enumerateDevices` to find the input labelled *CABLE Output*.
  - Calls `getUserMedia({audio:{deviceId, echoCancellation:false, noiseSuppression:false, autoGainControl:false, channelCount:2, sampleRate:48000}})`.
  - Shows a clear error if VB-Cable is missing (the fallback mode comes in phase 7).
- [ ] The capture ending (the user stops sharing, or VLC closes) swaps in the curtain automatically.

### Send path
- [ ] `audio.js` send path:
  - `AudioContext({latencyHint:'interactive', sampleRate:48000})`.
  - VB-Cable → optional `DelayNode` (A/V offset, **bypassed at 0**) → `MediaStreamDestination` → the movie audio sender.
- [ ] **On "Verified – start movie":** `replaceTrack` the movie video and movie audio into transceivers 0 and 1, both in MediaStream `movie`.
- [ ] `sdp.js`:
  - `setCodecPreferences` in the order recorded in phase 0 (default H.264 High → H.264 Baseline → VP8), with Chrome on the GPU setting chosen there.
  - Opus fmtp per m-line (movie stereo 192k, FEC on, DTX off; mic FEC + DTX).
  - `x-google-start-bitrate` ≈ 90% of the preset target.
  - `b=AS` cap on the guest cam m-line.
- [ ] `sender.js`:
  - Movie video: `priority/networkPriority:'high'`, `maxFramerate:30`, `degradationPreference:'maintain-framerate'`, `maxBitrate` from the preset. The full Auto controller comes in phase 8; here use a fixed 720p / 2.5 Mbps.
  - Cam: `'low'` priority, 500 kbps.

### Receive path
- [ ] `receiver.js`: `jitterBufferTarget=null` on both movie receivers (the adaptive controller comes in phase 8). Movie audio and video are always set together. Feature-detect it with `'jitterBufferTarget' in RTCRtpReceiver.prototype`, and keep the browser default where it's missing.
- [ ] Guest UI: the movie fills the left pane (16:9, letterboxed), with a "tap to start audio" overlay to satisfy autoplay rules.

### Privacy controls
- [ ] **Curtain:** `blackTrack()` (canvas) through `replaceTrack`. Hotkey **Ctrl+Shift+H** and a button. A **LIVE** badge shows whether the movie is being sent.
- [ ] **A/V offset slider** (0–500 ms, 10 ms steps, saved in `localStorage`). Calibrate on a scene with clear speech.

## Files created or changed
`static/host/js/{media,audio,sdp,sender}.js`, `static/guest/js/receiver.js`, `static/host/js/ui/{curtain,avOffset}.js`, `tests/e2e/fixtures/test-pattern.html`, `tests/e2e/test_movie.py`

## Security deliverables
- Window-only capture with the `displaySurface` check.
- Preview + "Start sending" confirmation.
- Movie tracks attached only after verification.
- Curtain and LIVE badge.

## Tests
- [ ] End to end: Chrome launched with `--auto-select-desktop-capture-source="WeWatch Test Pattern"` captures a second browser window showing `test-pattern.html` (monitors are excluded, so a window is used).
- [ ] **Movie `bytesReceived = 0` on transceivers 0 and 1 until "Verified – start movie"**, and > 0 afterwards.
- [ ] A capture whose `displaySurface` is `monitor` (forced through a test hook) is refused.
- [ ] Frames stopping (the test-pattern window minimized) → the host sees the "capture stopped" warning.
- [ ] Curtain on → the guest receives black frames. Curtain off → the picture returns.
- [ ] `webrtc-internals`: the negotiated codec matches the phase 0 choice, `encoderImplementation` is hardware (if phase 0 found it), about 30 fps, and the movie audio is stereo Opus.
- [ ] Manual with real VLC: a full scene plays with lip sync after the A/V offset is set, and the delay meter (basic RTT + jitter buffer) is noted below.

## Exit criteria
- [ ] The VLC movie plays on the guest (locally) in sync, with no desktop or other windows ever exposed.
- [ ] All tests pass.

## Results
*(fill in during the phase)*

| Item | Result |
|---|---|
| Codec / encoder implementation | |
| Host CPU % while streaming | |
| A/V offset that gives lip sync | |
| Observed end-to-end delay (local) | |
