# Atlas – step tracking test

A single-page test for browser-based pedestrian dead reckoning (step detection + compass heading), built to check whether Atlas can offer live indoor tracking without beacons.

Open on a phone in Safari or Chrome: https://raedowkfupm.github.io/atlas-steptest/

- Test 1: step count accuracy (adjustable threshold, live signal graph)
- Test 2: stride calibration over a known distance
- Test 3: loop test, raw path vs path snapped to aisle directions
- CSV export of every detected step

## v2 (4 Dec 2026): gyro and combined direction
- Records three direction sources on every walk: **compass**, **gyro** (rotation rate projected on the vertical axis, ignores magnets, drifts slowly) and **combined** (gyro for turns; compass slowly corrects drift and is ignored when it disagrees by more than 35°).
- Live "compass vs gyro" difference (a magnetic disturbance indicator) and a results table comparing end-to-start gaps for all three sources.
- Gyro sign is auto-checked against the compass during the first turns (browsers differ); a manual "Flip gyro direction" button is the fallback.

## v3 (4 Dec 2026): GPS readout and leaving-the-page test
- Test 11: browser GPS (watchPosition, high accuracy) showing accuracy radius, fix age, count, best/median accuracy, distance moved since first fix; "Mark this spot" saves named readings; GPS CSV export.
- Test 12: records how long the page was hidden (screen locked / other app) and the distance a person could have walked in that time (1.2 m/s).

## v4 (4 Dec 2026): estimator without a map (Test 13)
- Free 2D estimate (no snapping) from steps × stride + heading, in a local frame (x = metres ahead along A → B, y = metres to the right).
- Four combinations side by side: steps + compass, steps + gyro, steps + combined, combined + GPS (GPS converted to the local frame from the first anchor's averaged fix and compass direction; blended by inverse variance, fixes with radius > 20 m ignored).
- Uncertainty grows 6% of distance walked, and 1.2 m per second the page was hidden.
- Ground-truth marks (volleyball court 18 × 9, corridor 20 m, or custom): first tap sets the start; later taps measure error (or reset, if "every mark resets" is on).
- Downloads: results CSV (error per mark per combination) and a raw JSON Lines recording of every sensor reading, for replay in the tracking library.

## v5 (4 Dec 2026): satellite reference for marks
- Optional "exact GPS positions of the marks": paste `name, lat, lng` lines (e.g. court corners from Google Maps satellite view). The page fits rotation + offset from these to the local course frame (2+ marks; least squares with more) and reports the A→B distance check and fit error. The GPS row then uses this instead of the phone's GPS at mark A + compass direction.

## v6 (4 Dec 2026): survey marks with the phone's GPS
- "Mark this spot" now averages the last 15 s of readings near the latest fix (accuracy-weighted) instead of one reading.
- "Use my GPS spots A, B, C, D" copies Test 11 marks named after the course marks into the reference positions (for courts newer than the satellite imagery). Shows the A→B distance check, fit error and worst corner accuracy.
