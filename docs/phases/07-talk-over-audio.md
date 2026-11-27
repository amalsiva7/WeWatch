# Phase 7: Talk-over audio

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 6 |
| **Design refs** | project.md §5.1 (`audio.js`, `media.js` fallback), §6.2 row 9, §7 (audio settings, audio limitations) |

## Goal
Both people can **talk at any time without pausing**, even with the host on laptop speakers. The guest never hears the movie echoed back through the host's microphone.

## Tasks

### Host local playback (needed for echo cancellation)
- [ ] The host plays the VB-Cable movie audio through the page (WebAudio → default output). Chrome's echo canceller then knows the movie sound and removes it from the host microphone.
- [ ] A **browser-side check:** if the default `audiooutput` label contains "CABLE", warn *"Windows default output is VB-Cable. Set it back to your speakers."*

### Mixing on each side (`audio.js`)
- [ ] Separate **movie volume** and **voice volume** sliders on both sides, saved in `localStorage`.
- [ ] **Ducking** (a toggle, default on):
  - Voice activity detection (AnalyserNode RMS with a hold time) runs on the incoming voice and on your own mic.
  - When either person speaks, the movie volume drops about 60% (150 ms attack, 600 ms release).
  - It only affects local playback, never the outgoing stream.
- [ ] **Push-to-talk** (hold Space, when the mic is muted) as an alternative to always-on mic. Space is play/pause only when the PTT mode is off.
- [ ] A speaking indicator on the tiles (from the voice activity detection).

### Fallback audio mode (no VB-Cable)
- [ ] `fallbackSystemAudio()`:
  - Calls `getDisplayMedia({audio:{restrictOwnAudio:true, ...no processing}, video:true, systemAudio:'include'})` on an entire screen.
  - **Stops the video track immediately.** It is never attached to any sender.
  - Uses the audio track as the movie audio.
- [ ] A big warning before starting: *"This sends ALL sounds from your computer (notifications, other apps). Use headphones to avoid echo."*
- [ ] Mode selector on the host UI: **VB-Cable (recommended)** / **System audio (fallback)**.

## Files created or changed
`static/{host,guest}/js/audio.js`, `static/host/js/media.js`, `static/{host,guest}/js/ui/tiles.js`, `tests/e2e/test_audio.py`

## Security deliverables
- Fallback mode: video track stopped and never sent, with the system-audio warning.
- Warning when the default output is CABLE (prevents accidentally sending other sounds through VB-Cable).

## Tests
- [ ] End to end (fake audio): with ducking on, the guest's movie gain node drops while the fake host mic is "speaking", then recovers.
- [ ] In fallback mode, no video sender ever carries the screen track (checked by inspecting `getSenders()`).
- [ ] Manual, host on **speakers**: talk continuously over a loud scene. The guest hears the host's voice but **no delayed copy of the movie**. Record the results below.
- [ ] Manual, iOS guest: check volume and quality with and without earphones (iOS "call mode" limitation, §7).

## Exit criteria
- [ ] Talk-over works in both directions on speakers with no movie echo. Ducking and sliders work.
- [ ] All tests pass.

## Results
*(fill in during the phase)*
