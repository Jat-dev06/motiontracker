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

## Controls

| Control | Effect |
| --- | --- |
| Sensitivity | Lower threshold = more reactive detection |
| Motion pixels | Show raw diff cells (green) |
| Bounding box | Outline + crosshair around detected motion |
| Heatmap | Decaying motion heat trail (green → red) |
| Alarm beep | Beep while motion is active |
| Suspicion delay | Seconds of sustained motion before it is flagged suspicious |
| Notify me | System notification when suspicious movement is detected |
| Voice | Spoken announcements for alerts, digits, and completed codes |
| Clips | Evidence clip capture on suspicious movement (rolling 12s buffer + 2.5s after) |
| Digit track | Write numbers in the air with your index finger; recognized digits build a code |
| Grid | Reference grid overlay |

<img src="assets/icon.svg" width="64" height="64" alt="">