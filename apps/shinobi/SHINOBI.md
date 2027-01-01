# Shinobi

## microk8s

```BASH
microk8s enable dns hostpath-storage ingress
```

## Expose to the Internet

### Cloudflare Tunnels

A Cloudflare Tunnel establishes a secure, encrypted link between your local Ubuntu machine and the Cloudflare edge network, bypassing port forwarding altogether

1. Create a free account at Cloudflare and register a custom domain name
2. In your Cloudflare Dashboard, go to `Zero Trust > Networks > Tunnels`
3. Select `Create a Tunnel`, name it, and follow the instructions to install the cloudflared utility natively on your Ubuntu server or deploy it as a pod inside MicroK8s
4. Route your custom domain (e.g., ://yourdomain.com) in the Cloudflare settings to point directly to http://localhost:8080 or your cluster's local ingress IP address


### Tailscale VPN (Private Remote Access)

If you do not want your dashboard indexed by public search engines, install [Tailscale](https://tailscale.com/) on your Ubuntu server

1. Install Tailscale on Ubuntu and authenticate your machine
2. Install Tailscale on your mobile phone or laptop
3. Access your Shinobi instance from anywhere in the world using the private Tailscale IP address assigned to your Ubuntu machine (e.g., http://100.x.y.z:8080)

## Hardware Acceleration

```bash
sudo snap install ffmpeg
```

### Confirm Device Exists

#### Shinobi Container

```bash
kubectl exec -it -n shinobi deploy/shinobi -- ls -la /dev/dri
total 0
drwxr-xr-x   3 root root                 100 Nov  1 06:20 .
drwxr-xr-x  14 root root                4620 Dec 31 05:47 ..
drwxr-xr-x   2 root root                 100 Nov  1 06:20 by-path
crw-rw----+  1 root video           226,   1 Nov  4 20:10 card1
crw-rw----+  1 root shinobi_dev_991 226, 128 Nov  4 20:10 renderD128
```

#### Kubernetes Node
```
ls -la /dev/dri
total 0
drwxr-xr-x   3 root root        100 Nov  1 06:20 .
drwxr-xr-x  20 root root       4780 Dec  9 06:20 ..
drwxr-xr-x   2 root root        100 Nov  1 06:20 by-path
crw-rw----+  1 root video  226,   1 Nov  4 20:10 card1
crw-rw----+  1 root render 226, 128 Nov  4 20:10 renderD128
```

### Test Device with FFmpeg

```bash
kubectl exec -it -n shinobi deploy/shinobi -- ffmpeg -init_hw_device vaapi=intel:/dev/dri/renderD128 -f lavfi -i testsrc=duration=1:size=1280x720:rate=30 -vf 'format=nv12,hwupload' -c:v h264_vaapi -f null -

ffmpeg version 5.1.9-0+deb12u1 Copyright (c) 2000-2026 the FFmpeg developers
  built with gcc 12 (Debian 12.2.0-14+deb12u1)
  configuration: --prefix=/usr --extra-version=0+deb12u1 --toolchain=hardened --libdir=/usr/lib/x86_64-linux-gnu --incdir=/usr/include/x86_64-linux-gnu --arch=amd64 --enable-gpl --disable-stripping --enable-gnutls --enable-ladspa --enable-libaom --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libcdio --enable-libcodec2 --enable-libdav1d --enable-libflite --enable-libfontconfig --enable-libfreetype --enable-libfribidi --enable-libglslang --enable-libgme --enable-libgsm --enable-libjack --enable-libmp3lame --enable-libmysofa --enable-libopenjpeg --enable-libopenmpt --enable-libopus --enable-libpulse --enable-librabbitmq --enable-librist --enable-librubberband --enable-libshine --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libsrt --enable-libssh --enable-libsvtav1 --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvorbis --enable-libvpx --enable-libwebp --enable-libx265 --enable-libxml2 --enable-libxvid --enable-libzimg --enable-libzmq --enable-libzvbi --enable-lv2 --enable-omx --enable-openal --enable-opencl --enable-opengl --enable-sdl2 --disable-sndio --enable-libjxl --enable-pocketsphinx --enable-librsvg --enable-libmfx --enable-libdc1394 --enable-libdrm --enable-libiec61883 --enable-chromaprint --enable-frei0r --enable-libx264 --enable-libplacebo --enable-librav1e --enable-shared
  libavutil      57. 28.100 / 57. 28.100
  libavcodec     59. 37.100 / 59. 37.100
  libavformat    59. 27.100 / 59. 27.100
  libavdevice    59.  7.100 / 59.  7.100
  libavfilter     8. 44.100 /  8. 44.100
  libswscale      6.  7.100 /  6.  7.100
  libswresample   4.  7.100 /  4.  7.100
  libpostproc    56.  6.100 / 56.  6.100
Input #0, lavfi, from 'testsrc=duration=1:size=1280x720:rate=30':
  Duration: N/A, start: 0.000000, bitrate: N/A
  Stream #0:0: Video: rawvideo (RGB[24] / 0x18424752), rgb24, 1280x720 [SAR 1:1 DAR 16:9], 30 tbr, 30 tbn
Stream mapping:
  Stream #0:0 -> #0:0 (rawvideo (native) -> h264 (h264_vaapi))
Press [q] to stop, [?] for help
[h264_vaapi @ 0x5cfc7ef18440] No quality level set; using default (20).
Output #0, null, to 'pipe:':
  Metadata:
    encoder         : Lavf59.27.100
  Stream #0:0: Video: h264 (High), vaapi(tv, progressive), 1280x720 [SAR 1:1 DAR 16:9], q=2-31, 30 fps, 30 tbn
    Metadata:
      encoder         : Lavc59.37.100 h264_vaapi
frame=   30 fps=0.0 q=-0.0 Lsize=N/A time=00:00:01.00 bitrate=N/A speed=11.5x    
video:32kB audio:0kB subtitle:0kB other streams:0kB global headers:0kB muxing overhead: unknown
```

### Verify FFmpeg is Writing Playable Segments

```bash
# /dev/shm/streams/<GROUP_KEY>/<MONITOR_ID>/
kubectl exec -it -n shinobi deploy/shinobi -- ls -la /dev/shm/streams
```

If `.ts` and `.m3u8` (or `.mp4`) files are actively updating, under the monitor directory, then the backend is working properly

If the folder is empty or frozen, set `Use Camera Timestamps` to `Yes` under the monitor's Input settings as bad camera timestamps often cause FFmpeg to stay alive ("Watching") while dropping every single frame.

### Verify Audio Track

Run ffprobe inside Shinobi container to see if an audio track exists

```bash
# ffprobe -rtsp_transport tcp -i 'rtsp://USER:PASS@CAMERA_IP:554/YOUR_PATH'

kubectl exec -it -n shinobi deploy/shinobi -- ffprobe -rtsp_transport tcp -i 'rtsp://admin:<PASSWORD>@10.10.0.5:554/Streaming/Channels/101' 

ffprobe version 5.1.9-0+deb12u1 Copyright (c) 2007-2026 the FFmpeg developers
  built with gcc 12 (Debian 12.2.0-14+deb12u1)
  configuration: --prefix=/usr --extra-version=0+deb12u1 --toolchain=hardened --libdir=/usr/lib/x86_64-linux-gnu --incdir=/usr/include/x86_64-linux-gnu --arch=amd64 --enable-gpl --disable-stripping --enable-gnutls --enable-ladspa --enable-libaom --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libcdio --enable-libcodec2 --enable-libdav1d --enable-libflite --enable-libfontconfig --enable-libfreetype --enable-libfribidi --enable-libglslang --enable-libgme --enable-libgsm --enable-libjack --enable-libmp3lame --enable-libmysofa --enable-libopenjpeg --enable-libopenmpt --enable-libopus --enable-libpulse --enable-librabbitmq --enable-librist --enable-librubberband --enable-libshine --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libsrt --enable-libssh --enable-libsvtav1 --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvorbis --enable-libvpx --enable-libwebp --enable-libx265 --enable-libxml2 --enable-libxvid --enable-libzimg --enable-libzmq --enable-libzvbi --enable-lv2 --enable-omx --enable-openal --enable-opencl --enable-opengl --enable-sdl2 --disable-sndio --enable-libjxl --enable-pocketsphinx --enable-librsvg --enable-libmfx --enable-libdc1394 --enable-libdrm --enable-libiec61883 --enable-chromaprint --enable-frei0r --enable-libx264 --enable-libplacebo --enable-librav1e --enable-shared
  libavutil      57. 28.100 / 57. 28.100
  libavcodec     59. 37.100 / 59. 37.100
  libavformat    59. 27.100 / 59. 27.100
  libavdevice    59.  7.100 / 59.  7.100
  libavfilter     8. 44.100 /  8. 44.100
  libswscale      6.  7.100 /  6.  7.100
  libswresample   4.  7.100 /  4.  7.100
  libpostproc    56.  6.100 / 56.  6.100
Input #0, rtsp, from 'rtsp://admin:<PASSWORD>@10.10.0.5:554/Streaming/Channels/101':
  Metadata:
    title           : Media Presentation
  Duration: N/A, start: 0.000000, bitrate: N/A
  Stream #0:0: Video: hevc (Main), yuvj420p(pc), 3840x2160 [SAR 1:1 DAR 16:9], 14.99 tbr, 90k tbn
  Stream #0:1: Audio: aac (LC), 16000 Hz, mono, fltp
```

### Testing RTSP + VA-API Decode

```bash
kubectl exec -it -n shinobi deploy/shinobi -- ffmpeg -loglevel debug -hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -rtsp_transport tcp -i 'rtsp://admin:<PASSWORD>@10.10.0.5:554/Streaming/Channels/101' -t 5 -f null -

kubectl exec -it -n shinobi deploy/shinobi -- ffmpeg -rtsp_transport tcp -vaapi_device /dev/dri/renderD128 -i 'rtsp://admin:<PASSWORD>@10.10.0.5:554/Streaming/Channels/101' -vf 'format=nv12,hwupload' -c:v h264_vaapi -c:a aac -b:a 128k -t 10 /tmp/test_with_audio.mp4
```

## References
[How to Access Shinobi outside your Network (LAN) Link 1](https://hub.shinobi.video/articles/view/pYUnteHIep5wUS0)<br>
[How to Access Shinobi outside your Network (LAN) Link 2](docs.shinobi.video/remote/vpn)<br>
[How to Troubleshoot a Camera in Shinobi](https://docs.shinobi.video/configure/troubleshoot-camera)<br>