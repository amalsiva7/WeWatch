# Phase 4: Call and verification

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 3 |
| **Design refs** | project.md §4.4 C (data channel), §4.5 (`CONNECTING`→`VERIFYING`, rejoin), §4.6 steps 5–8, §5.1 (`rtc.js`, `datachannel.js`, `safety.js`), §5.2, §6.2 rows 3, 7, 8, 11, §8 (pre-check) |

## Goal
After admission, host and guest are in a **WebRTC video call**. Both see the **safety code**, and the host must click **"Verified – start movie"** before anything else is shared. Rejoining after a reload requires the host's approval again. In this phase the movie tracks stay null; the movie itself comes in phase 5.

## Tasks

### Peer connection (`rtc.js`)
- [ ] The **host is the only offerer**. ICE servers are the static STUN list sent in the `admitted` event. There is no relay.
- [ ] Fixed transceiver layout (§5.2):
  - movie video `sendonly` (null track)
  - movie audio `sendonly` (null track)
  - call video `sendrecv` (host cam null)
  - call audio `sendrecv` (host mic live)
  - plus the `control` data channel, created by the host
- [ ] **Guest side:** only answers. It never calls `createOffer` on the real connection. It checks the host's offer has the expected layout.
- [ ] **Host side:** accepts only an **answer** whose m-line count, kinds and mids match its offer. Anything else ends the session.
- [ ] `ondatachannel` on either side: any channel not named `control` → closed immediately.
- [ ] **Fingerprint commitment** (project.md §4.6 step 5):
  1. Both sides create their DTLS certificate up front with `RTCPeerConnection.generateCertificate({name:'ECDSA', namedCurve:'P-256'})` and pass it in `certificates`.
  2. The host sends `commit = SHA-256(fp_host‖r)`, with 32 random bytes `r`.
  3. The guest replies with `fp_guest`. It reads the fingerprint from `getFingerprints()`, or, where that's missing, from the SDP of a throwaway connection using the same certificate.
  4. The host sends the offer + `r`. The guest checks the commitment and that the offer's `a=fingerprint` equals `fp_host`.
  5. The host checks that the answer's `a=fingerprint` equals `fp_guest`.
  - Any mismatch or out-of-order message ends the session. Later SDPs (ICE restarts) must carry the same fingerprints.
- [ ] **Candidate filter** on both sides, applied to everything sent through signaling:
  - drop RFC1918, 169.254/16, 100.64/10, fe80::/10, fc00::/7, WSL vEthernet and `.local` (mDNS) candidates
  - rewrite the `raddr rport` of srflx and prflx candidates to `0.0.0.0 0`, because after the camera is granted it can contain the private LAN IP
  - strip `a=candidate` lines from every SDP before sending, including ICE-restart offers
  - a "same-network test mode" toggle disables the filter
- [ ] Signaling path: host WS ↔ server ↔ guest WS (envelope). After the connection is up, ICE restarts are signaled over the `control` data channel, falling back to the WS when the channel is down.
- [ ] ICE restart is host-initiated. The guest can only send `restart-request`.

### Connection pre-check
- [ ] A 15 s timer starts after Admit. If ICE doesn't reach `connected`:
  - state → `FAILED_CONNECT`
  - both sides see the "Direct connection not possible between your networks" screen with suggestions (§8)
  - candidate types from each side go to the audit log
  - the host can press **Retry**

### Verification
- [ ] `safety.js`: the commitment and its check, plus the 6-digit code from SHA-256(`fp_host‖fp_guest`), using the committed fingerprints. Shown large on both sides.
- [ ] Host **verify panel:** the guest's live video, the code, and two buttons: **"Verified – start movie"** and **"Codes don't match – end"**.
- [ ] If verification isn't done within 60 s, a persistent warning banner appears.
- [ ] **Verified:** state → `WATCHING`. `replaceTrack(hostCam)` (and the movie tracks from phase 5). Guest controls are enabled over the data channel.

### Data channel (`datachannel.js`)
- [ ] JSON, ≤ 16 KB, schema-checked (`schemas.js`). More than 20 invalid messages closes the channel.
- [ ] Message types in this phase: `state`, `notice`, `settings`, `control`, `signal` (ICE restart), `restart-request`.
- [ ] The host forwards guest `control` messages to the host WS with `actor:'guest'`, only when the state is `WATCHING` **and** `guestCanControl` is true. Rate limit 5 per second.
- [ ] Host setting **"Guest can control playback"** (default on). It is mirrored to the guest, whose buttons are disabled when it's off.

### Call UI
- [ ] Tiles for both people, with name, mic, camera and speaking indicators. Mic mute uses `track.enabled=false`. **Camera off uses `track.stop()`**, and camera on re-acquires it.

### Kick and rejoin
- [ ] **Kick or End:** the host runs `pc.close()` immediately, and the server revokes the session and rotates the invite.
- [ ] **Rejoin:** a guest reload or new peer connection within 120 s goes to `REJOIN_PENDING`. The host sees **"Guest rejoined – allow?"**. Allowing it creates a new peer connection, then `VERIFYING` with a **new safety code**.
- [ ] An ICE restart on the same peer connection doesn't require re-verification.

## Files created or changed
`static/{host,guest}/js/{rtc,datachannel,safety,schemas}.js`, `static/host/js/ui/{verifyPanel,rejoinDialog,tiles}.js`, `static/guest/js/ui/tiles.js`, `room/{host_consumer,guest_consumer,state,ice}.py`, `tests/e2e/test_call.py`

## Security deliverables
- Host-only offerer with SDP layout checks.
- Unknown data channels closed.
- Candidate filtering, including `raddr` and SDP candidate lines.
- The safety code, made unforgeable by the fingerprint commitment, gates everything.
- Rejoin re-approval.
- Guest controls enforced twice (host browser and server).

## Tests
These are Playwright end-to-end tests with fake media.
- [ ] Full flow: admit → call connects → both safety codes are equal → host clicks Verified → state `WATCHING`.
- [ ] Before verification, guest stats show **no inbound video** on the host-cam transceiver.
- [ ] A crafted **offer** sent from the guest → the host ends the session.
- [ ] **Commitment:** an offer arriving before the commitment, a wrong `r`, or an offer or answer whose fingerprint differs from the committed one → the session ends.
- [ ] **MITM simulation:** a test relay that swaps in its own certificates on both legs → the two safety codes differ (or the commitment check fails).
- [ ] The guest creates a data channel `"evil"` → it's closed. More than 20 invalid messages → the channel closes.
- [ ] Guest control with guest control off → dropped by the host browser **and** refused by the server (when injected directly).
- [ ] A forced connection failure (guest `iceTransportPolicy:'relay'` with no relay configured) → the pre-check screen appears within 15 s.
- [ ] A guest reload → the host gets the rejoin prompt, and the new safety code differs from the old one.
- [ ] Kick → the guest's media stops within 1 s.
- [ ] Every signaling message captured during the e2e run (WS and data channel) contains no private, link-local, CGNAT-range, mDNS or vEthernet address, including in `raddr`. `webrtc-internals` agrees.
- [ ] An ICE restart while the data channel is open travels over the data channel, keeps the same fingerprints, and needs no re-verification.

## Exit criteria
- [ ] A two-way video call works locally and the verification gate works.
- [ ] All tests pass.

## Results
*(fill in during the phase)*
