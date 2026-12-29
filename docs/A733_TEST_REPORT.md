# A733 (Orange Pi 4 Pro) Compatibility Test Report

- **Date**: 2026-12-27
- **Tester**: [myxxr](https://github.com/myxxr)
- **Tested commit**: `main` @ `6dafd69` (Auto-detect Wayland vs X11 ozone platform in chromium flags)
- **Overall result**: **Works** — builds cleanly and FFmpeg VA-API H.264/HEVC decode + H.264/HEVC encode verified on Orange Pi 4 Pro (Allwinner A733 / `sun60iw2`). Chromium / mpv zero-copy paths were not tested.

## Test environment

| Item | Value |
| --- | --- |
| Board | Orange Pi 4 Pro (Allwinner A733 / `sun60iw2`) |
| OS | Ubuntu 26.04 Resolute (aarch64) |
| Kernel | `6.6.98-sun60iw2 #1.1.0 SMP PREEMPT` (vendor BSP kernel) |
| Vendor package | `libcedarc-dev-2.0.0-arm64 1.0.7` (Cedar Codec `stable_v1.3.0_common`, commit `02914e20`) |
| libva | runtime 2.23.0 / `vainfo` 2.22.0 (VA-API 1.23 runtime, driver `__vaDriverInit_1_22` loaded) |
| Compiler | gcc 15.2.0 |
| FFmpeg | 8.0.1 (`h264_vaapi` / `hevc_vaapi` encoders present) |
| GPU / DRM | PowerVR (no Panfrost), `/dev/dri/card0` only — **no `/dev/dri/renderD128`** |
| CedarX nodes | `/dev/cedar_dev`, `/dev/cedar_dev_ve2`, `/dev/dma_heap/system`, `/dev/dma_heap/reserved` |
| Mesa | 26.0.3 |

## Build & driver load

```bash
sudo apt-get install -y gcc make libva-dev vainfo   # on Ubuntu 26.04, vainfo is a standalone package (not libva-utils)
git clone --depth 1 https://github.com/dfsjklw/sunxi-cedar-vaapi.git
cd sunxi-cedar-vaapi
make        # builds cedar-vad and cedar_drv_video.so; only one -Wunused-function warning
make test   # ALL PS TESTS PASSED
```

`make install` was **not** run for this test. The daemon was started manually:

```bash
sudo mkdir -p /run/cedar-vad
sudo ./build/cedar-vad /run/cedar-vad/control.sock &

LIBVA_DRIVER_NAME=cedar LIBVA_DRIVERS_PATH=$PWD/build \
  vainfo --display drm --device /dev/dri/card0
```

`vainfo` reports `Driver version: CedarX A5E resident VA-API` and lists:

- `H264ConstrainedBaseline / H264Main / H264High`: `VLD`, `EncSlice`
- `HEVCMain`: `VLD`, `EncSlice`

`cedar-vad` log confirms `open /dev/cedar_dev fd = 7`, `/dev/dma_heap/system`, and `ic_version = 0x3331000021320`.

## FFmpeg VA-API results

Test streams were generated on the board with FFmpeg (`testsrc2`), except where noted.

| Test | Result |
| --- | --- |
| H.264 720p30 decode, 3 s / 90 frames | **OK**: `pics=89 delivered=89 errors=0`, `fps=84.2`. Full 90-frame run hits the known final-frame EOS `vaSyncSurface timeout` (token 1090); with `-frames:v 80` the command exits `0` |
| HEVC 720p30 decode, 3 s / 90 frames | **OK**: `pics=89 delivered=89 errors=0`, `fps=82.8`; same known final-frame EOS timeout, exits `0` with `-frames:v 80` |
| H.264 1080p decode (locally generated ultrafast / medium, 40 frames each) | **OK**: `rc=0`, `fps≈89 / 68.6`, `errors=0` |
| Pre-existing `/usr/local/test.mp4` (Constrained Baseline 1080p, 6.6 Mbps) | **Failed**: after ~9 frames `Failed to end picture decode issue: 1` (`pics=0`), reproducible; needs investigation (locally generated 1080p H.264 streams decode fine) |
| H.264 720p30 encode (`h264_vaapi`, 60 frames) | **OK**: `rc=0`, High 1280×720 60 frames, output decodes cleanly with software decoder |
| HEVC 720p30 encode (`hevc_vaapi`, 60 frames) | **OK**: `rc=0`, Main 1280×720 60 frames, output decodes cleanly; daemon logs `enc session 1280x720 done: frames=60` |
| Short-clip CPU comparison (720p H.264, 80 frames) | Software decode `user 0.738s`; VA-API decode `user 0.232s` (wall-clock affected by initialization on such a short clip) |

Repro commands:

```bash
# Decode
LIBVA_DRIVER_NAME=cedar LIBVA_DRIVERS_PATH=$PWD/build \
  ffmpeg -hide_banner -init_hw_device vaapi=va:/dev/dri/card0 \
  -hwaccel vaapi -hwaccel_device va -i test_h264.mp4 -frames:v 80 -f null -

# Encode (H.264; use hevc_vaapi for HEVC)
LIBVA_DRIVER_NAME=cedar LIBVA_DRIVERS_PATH=$PWD/build \
  ffmpeg -y -vaapi_device /dev/dri/card0 \
  -f lavfi -i testsrc2=size=1280x720:rate=30:duration=2 \
  -vf "format=nv12,hwupload" -c:v h264_vaapi -b:v 2M enc_h264.mp4
```

## Notes / differences vs A527

1. **HEVC encode appears to work on A733**: the README notes A527 hardware/vendor library does not support HEVC encoding (`H265EncOpen` unsupported, `ic 12011`). On this A733 with `libcedarc-dev 1.0.7`, `vainfo` advertises `HEVCMain: VAEntrypointEncSlice` and `hevc_vaapi` successfully encoded 60 frames of 720p HEVC that decodes cleanly. Only this resolution/frame count was tested.
2. **No `/dev/dri/renderD128`**: A733 uses a PowerVR GPU (no Panfrost). FFmpeg must be pointed at `/dev/dri/card0` (`-init_hw_device vaapi=va:/dev/dri/card0 ...` or `-vaapi_device /dev/dri/card0`), and `vainfo` needs `--device /dev/dri/card0`. The `panfrost_drv_video.so` symlink, `install-chromium` flags and zero-copy Chromium/mpv paths were **not** tested on A733.
3. **Same FFmpeg final-frame EOS timeout**: stock FFmpeg does not call the private `cedar_va_flush`; the last reordered frame triggers `vaSyncSurface timeout` on A733 as documented for A5E. Using `-frames:v N` avoids it.
4. **Vendor library version**: tested with `libcedarc-dev 1.0.7`, newer than the `1.0.5` verified by the author. It builds and runs, but no long-duration stress test was performed.
5. **One stream-specific decode failure**: `/usr/local/test.mp4` (Constrained Baseline 1080p) fails consistently with `Failed to end picture decode issue: 1` while locally generated 1080p streams succeed. Root cause unknown; may be worth checking with the original file.
6. **Board state**: the test was non-invasive — no `make install`; `libva-dev` and `vainfo` were installed via apt; test videos and encoded outputs remain in `/home/myxxr/`.

## Higher-resolution tests (1080p / 4K)

The default shim hard-codes a 1920×1088 maximum (`VAConfigAttribMaxPictureWidth/Height` and `VASurfaceAttribMaxWidth/Height` in `shim/cedar_drv_video.c`). Without source changes:

- **1080p H.264 / HEVC decode and encode work** (1080p HEVC decode: `fps=90.5`, `errors=0`; 1080p H.264/HEVC `h264_vaapi`/`hevc_vaapi` encode 60 frames each, outputs decode cleanly).
- **4K (3840×2160) is rejected by the default build**: decode prints `Hardware does not support image size 3840x2160 (constraints: width 16-1920 height 16-1088)` and FFmpeg falls back to software decoding (no 4K session in `cedar-vad` log); encode fails immediately with `Hardware does not support encoding at size 3840x2160`.

After **locally raising those constants to 3840×2160** (test only; reverted afterwards):

| Test | Result |
| --- | --- |
| 4K HEVC decode, 20 frames | **OK**: `rc=0`, `session 3840x2160 done: fps=27.3 aus=30 pics=29 delivered=22 errors=0` |
| 4K H.264 High profile decode, 20 frames | **OK**: `rc=0`, `session 3840x2160 done: fps=17.7 aus=30 pics=27 delivered=22 errors=0` |
| 4K H.264 Constrained Baseline decode | **Failed**: `hardware accelerator failed to decode picture` (`rc=69`); similar to the 1080p Constrained Baseline file failure noted above, cause unknown |
| 4K H.264 encode (`h264_vaapi`, 30 frames) | **OK**: `rc=0`, High 3840×2160 30 frames, output decodes cleanly; `enc session 3840x2160 done: frames=30` |
| 4K HEVC encode (`hevc_vaapi`, 30 frames) | **Failed / incomplete**: after 19 frames `cedar_va: encode wait timed out after 2000 ms` (`Failed to sync to picture completion`, `rc=251`); partial file contains 19 decodable frames |

Summary: out of the box the shim is limited to 1080p; with the max-size constants raised, A733 handles 4K HEVC decode, 4K H.264 High decode and 4K H.264 encode, while 4K H.264 Baseline decode and 4K HEVC encode still need work.

## Special formats & non-standard resolutions (default shim)

The shim only advertises 8-bit YUV420 (NV12) H.264/HEVC (`VA_RT_FORMAT_YUV420`, `VA_FOURCC_NV12`). Tested with default 1920×1088 cap:

| Test | Result |
| --- | --- |
| HEVC Main10 (10-bit 4:2:0) decode | **Not supported**: `Failed setup for format vaapi`, falls back to SW (no `cedar-vad` session) |
| H.264 High 10 (10-bit) decode | **Not supported**: `Failed setup for format vaapi`, SW fallback |
| H.264 High 4:2:2 / High 4:4:4 decode | **Not supported**: FFmpeg does not use VA-API, SW fallback (no `cedar-vad` session) |
| VP9 (Profile 0) decode | **Not supported**: `No support for codec vp9 profile 0`, SW fallback |
| AV1 (Main) decode | **Not supported**: `No support for codec av1 profile 0` / `platform doesn't support hardware accelerated AV1 decoding`, command fails with `rc=69` |
| MJPEG decode | **Not supported**: `No support for codec mjpeg profile 192`, SW fallback |
| H.264 1366×768 decode | **OK**: `session 1376x768 done: fps=93.3 delivered=12 errors=0` (width aligned to 1376) |
| H.264 1920×1200 / 1080×1920 portrait decode | **Not supported**: exceeds 1088 height cap, SW fallback |
| 10-bit HEVC / H.264 encode (`p010le`) | **Not supported**: `No usable encoding profile found` (`rc=218`) |
| H.264 1360×768 encode | **OK**: 30 frames |
| H.264 1366×768 / 1368×768 / 1376×768 encode | **Failed**: `Failed to sync to picture completion: 24` (`rc=251`) |

Note: CedarX registers MJPEG / VP9 decoder plugins in the daemon log (`libawmjpeg.so`, `libawvp9HwAL.so`), but the VA-API shim only exposes 8-bit NV12 H.264/HEVC profiles, so those formats cannot use hardware through VA-API. Encoding is sensitive to width alignment (1360 works; 1366/1368/1376 fail).

## Experimental build (max size raised, ENC_WAIT_MS raised)

To separate shim hard-coded limits from hardware/firmware limits, I temporarily patched `shim/cedar_drv_video.c` (max size to 3840×2160, later 7680×4320 for 8K; `ENC_WAIT_MS` 2000 → 10000), rebuilt and re-tested. Source was restored afterwards.

| Test | Result |
| --- | --- |
| 1920×1200 H.264 decode | **OK**: `session 1920x1200 done: fps=60.0 delivered=12 errors=0` |
| 1080×1920 portrait H.264 decode | **OK**: `session 1088x1920 done: fps=69.3 delivered=12 errors=0` |
| 2560×1440 H.264 / HEVC decode | **OK**: `fps=37.4` / `fps=56.2`, `errors=0` |
| 3840×2160 H.264 High / HEVC decode | **OK**: `fps=16.1` / `fps=25.3`, `errors=0` |
| 4096×2160 (DCI 4K) HEVC decode | **OK** (with max=7680): `session 4096x2160 done: fps=19.3` |
| 4096×2160 H.264 decode | Decodes some frames (`session 4096x2160`) but ends with `vaSyncSurface timeout` (`rc=251`) |
| 1920×1200 / 1080×1920 / 2560×1440 H.264 encode | **OK**: 30 frames each, outputs decode cleanly (portrait aligned to 1088×1920) |
| 2560×1440 HEVC encode | **OK**: 30 frames, decodes cleanly |
| 3840×2160 H.264 encode | **OK**: 30 frames, High profile, decodes cleanly |
| 3840×2160 HEVC encode (`ENC_WAIT_MS=10000`) | **OK**: 30 frames, Main profile, decodes cleanly; `wait ve mem sync idle bit too long` errors logged but non-fatal |
| 7680×4320 (8K) H.264 / HEVC decode | **Failed**: `hardware accelerator failed to decode picture`; **HEVC 8K reproducibly segfaults `cedar-vad`** (daemon exits), currently unusable |
| 10-bit HEVC / VP9 / AV1 / MJPEG decode | **Still unsupported**: shim only exposes 8-bit NV12 H.264/HEVC profiles; unrelated to resolution cap |

Conclusion: with the shim's hard-coded limits lifted, A733 + libcedarc-dev 1.0.7 handles H.264/HEVC decode and H.264/HEVC encode up to 4K (3840×2160), plus 4096×2160 HEVC decode; 4K HEVC encode succeeds once `ENC_WAIT_MS` is increased from 2 s to 10 s. 8K fails (and can crash the daemon); 10-bit and VP9/AV1/MJPEG remain unreachable through the current shim.
