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

## Shinobi Settings

### Input

Set both `Analyzation Duration` and `Probe Size` to 1000000 (1 million microseconds) as a starting baseline. According to the [Shinobi RTSP Camera Optimization Guide](https://docs.shinobi.video/faqs/optimize-rtsp-camera), these two settings control how long and how much data FFmpeg reads before locking onto the video and audio tracks. This baseline setting gives FFmpeg enough headroom to reliably detect both tracks without adding noticeable delay.

| Connection Scenario | Analyzation Duration | Probe Size | Why Use This |
| :--- | :---: | :---: | :--- |
| Standard / Recommended Baseline | 1000000 microseconds (1 second) | 1000000 bytes (~1 MB) | Reliably detects both 4K video and AAC audio streams while keeping startup fast. |
| Optimal Local Wired Network | 0 | 32 | Lowest possible latency if camera connects immediately with zero dropped audio/video tracks. (i.e. directly wired) |
| Slow / Unreliable Stream | 5000000 microseconds (5 seconds) | 5000000 bytes (~5 MB) | Matches FFmpeg's default; gives extra time to catch an I-frame if your camera is slow to respond. |

Set `Use Camera Timestamps` to `Yes` tells FFmpeg to trust the Annke C800’s internal clock rather than generating wall-clock timestamps on the server. According to the [Shinobi Camera Troubleshooting Guide](https://docs.shinobi.video/configure/troubleshoot-camera), enabling this option prevents dropped frames, eliminates DTS/PTS timestamp errors, and keeps 4K video and AAC audio tracks tightly synchronized.

Set `Accelerator` to `Yes`, `Acceleration Engine` to `Auto`, and `Video Decoder` to `Auto`. This instructs FFmpeg to offload video decoding to the server's GPU or integrated graphics (like Intel QuickSync, VA-API, or NVIDIA NVDEC) whenever decoding is actually needed.

### Stream / Substream

- For streaming and recording, if `Video Codec` is set to `copy`, without motion detection enabled, then Shinobi does not decode video and passes the raw `H.264` packets straight through to the browser and hard drive. Because no decoding takes place the setting `Accelerator: Yes` stays idle with zero effect on CPU load.

- If Motion Detection or Object Detection is enabled then Shinobi must decode incoming video frames into raw images to analyze pixel changes. Offloading decoding to the GPU saves significant CPU on a 4K stream.

- If the stream requires transcoding, update `Video Codec` to a specific value such as `libx264` instead of `copy`.
