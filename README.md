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
