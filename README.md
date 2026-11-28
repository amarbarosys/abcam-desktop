# ABCam desktop client

The desktop half of [ABCam](https://amarbaro.com/mobile/android/abcam/): it receives the live video from the ABCam Android app over USB or Wi-Fi.

Downloads are on the [Releases](https://github.com/amarbarosys/abcam-desktop/releases) page:

- `abcam-desktop-windows-<version>.zip`: Windows 10 and 11, 64-bit. Unzip and run `amarbaro-desktop.exe`; keep the DLLs next to it.
- `abcam-desktop-linux-<version>.tar.gz`: Linux x86-64. Needs the FFmpeg 9 shared libraries, `adb`, and `v4l2loopback` (`exclusive_caps=1`) to appear as a webcam.

Install steps and connection routes: https://amarbaro.com/mobile/android/abcam/

Licence: Apache-2.0 (see `LICENSE`). The Windows zip bundles the FFmpeg 9.0 LGPL shared libraries from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds); they are linked dynamically and you may replace them. FFmpeg source: https://ffmpeg.org/download.html
