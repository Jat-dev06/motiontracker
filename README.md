# Motion tracker

Browser-based motion detection using webcam frame differencing — everything runs locally, no video leaves the device.

## Run

Camera access needs a page served over `http(s)` (or `localhost`), not a plain file open. From this folder:

```
python -m http.server 8300
```

Then open http://localhost:8300/index.html and press **▶ START TRACKING** (or the space bar).

> If 8300 is already in use (or you get a 404), pick any other port — just make sure the
> command is run from this folder, otherwise the server won't find `index.html`.

## How it works

- Each frame is downscaled to a 160-wide grayscale grid and diffed against the previous frame.
- Pixel differences above a threshold (set by the **Sensitivity** slider) count as changed pixels; more than 0.5% of the grid triggers a motion event.
- Overlays: changed-pixel cells, a bounding box around motion with a crosshair, an optional decaying heatmap, and a HUD (time, FPS, motion level).
- Events (start/stop, duration, level) are written to the event log; stats track event count, current/longest streak, and peak level.
- A short grace period bridges single quiet frames, so camera frame gaps don't break a motion streak into many tiny events.
- **Suspicious movement**: motion that is very intense (> 15% of the frame changing) or continues past the **Suspicion delay** slider is flagged — a blinking ⚠ SUSPICIOUS ACTIVITY warning appears over the feed, the state turns red, the log records a bold alert (and when it ended), and with **NOTIFY ME** enabled a system notification is sent (the browser asks for notification permission when you enable it).
- **Digit / code tracking**: enable **DIGIT TRACK** and write a number (0–9) in the air with your index finger. MediaPipe hand tracking follows your actual fingertip (a live blue hand skeleton is drawn on the feed); curl the finger to end a stroke, which is then recognized with a $1-style gesture matcher. Recognized digits stack into an 8-slot code buffer and are spoken aloud. If the hand model can't load (no internet), it falls back to the old frame-difference centroid stroke. (Suspicion alerts are suppressed in this mode — writing is intentional motion.)
- **Voice announcements**: when suspicious movement is detected the page speaks "Warning. Suspicious activity detected" via the Web Speech API, plus each recognized digit and the completed code.
- **Alert clips**: a rolling ~12-second recording is always buffered while the camera is on. When suspicious movement fires, the buffered clip plus ~2.5s after the alert is saved into the **Alert clips** gallery (last 5 clips, in-browser playback). Nothing is uploaded.
- **Tactical CV HUD**: motion is clustered into **multiple targets** (up to 6), each tracked with an ID (`TGT #7`), speed read-out, velocity vector, and a fading **velocity trail**.
- **AI person/object detection**: enable **AI DETECT** to run MediaPipe EfficientDet-Lite0 (fetched once from a CDN) at ~5 Hz — objects are boxed in dashed orange with class + confidence (e.g. `PERSON 92%`).
- **Zones & tripwires**: draw straight on the feed — **+ TRIPWIRE** (drag a line; counts every crossing with a pip sound and target ID), **+ RESTRICTED ZONE** (drag a rect; repeated "breached!" alerts while occupied), **+ IGNORE MASK** (drag a rect; motion inside is excluded from detection). Zones persist in localStorage across reloads and can be cleared with **CLEAR ZONES**.
- **Air-control**: when **GESTURES** is on and the system is armed, air-written digits feed a PIN buffer — write the full PIN to disarm without touching the keyboard. **PIN / ARM-DISARM** opens the pad to change the PIN (stored locally, default `1234`).
- **Vision modes**: NORMAL / NIGHT / THERMAL / EDGE HUD filters, plus a MIRROR toggle and a motion-level sparkline.
- **Sector readout**: the 3×3 grid cell with the most motion is marked on the feed (`HOT C2 61%`) so you know where activity concentrates.
- **Code-complete flash**: when the 8-digit code buffer fills, a green banner flashes on the feed and the full code is copied to the clipboard.
- **Alert stills**: every suspicion alert saves a snapshot (video + overlays) into the clip gallery next to the evidence video.

## Controls

| Control | Effect |
| --- | --- |
| Sensitivity | Lower threshold = more reactive detection |
| Motion pixels | Show raw diff cells (green) |
| Multi-target | ID'd boxes + speed + velocity vector per tracked object |
| Trails | Fading motion trail behind each target |
| AI detect | EfficientDet object/person boxes with confidence |
| + Tripwire / + Zone / + Mask | Drag on the feed to draw tripwires, restricted zones, ignore masks (persisted) |
| Night / Thermal / Edge | HUD vision filter modes |
| Heatmap | Decaying motion heat trail (green → red) |
| Heatmap | Decaying motion heat trail (green → red) |
| Alarm beep | Beep while motion is active |
| Suspicion delay | Seconds of sustained motion before it is flagged suspicious |
| Notify me | System notification when suspicious movement is detected |
| Voice | Spoken announcements for alerts, digits, and completed codes |
| Clips | Evidence clip capture on suspicious movement (rolling 12s buffer + 2.5s after) |
| Digit track | Write numbers in the air with your index finger; recognized digits build a code |
| Grid | Reference grid overlay |

<img src="assets/icon.svg" width="64" height="64" alt="">