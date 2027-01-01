# Annke

C800 I91BM

## Description

Annke 4K/8MP Dome PoE outdoor security camera with color night vision

Turret Camera with 8.3MP (3840×2160) resolution, 102° field of view, and 30m IR night vision range.

## Settings

### Frame Rate

Set camera's I-frame (keyframe) interval to exactly match Frames Per Second (FPS) setting, a 1:1 ratio, so Shinobi receives one full reference frame every second. Apply this setting to both Main Stream and Sub-Stream.

- Prevents stream delay and latency. When Shinobi uses the copy video codec, avoiding re-encoding to save CPU, it relies directly on the camera's incoming I-frames to start playback. A high I-frame interval forces the browser player to wait several seconds for the next full keyframe before rendering video.
- Improves event and motion recording. Video players and event recorders must start cutting clips at a complete I-frame. A 1-second interval ensures motion recordings start promptly without missing the beginning of an event.
- Keeps CPU usage low. Matching I-frame rate with FPS rate lets Shinobi process streams and trigger event recordings without needing heavy server-side transcoding.

### Audio

Set AAC because web browsers play AAC natively which allows Shinobi to pass audio straight through using copy without transcoding or hanging FFmpeg.