# ADBENTO

**Made by Jashan** · GitHub: [mighty-jerry](https://github.com/mighty-jerry)

Browser-based ADB toolkit with a bold editorial design and 4 themes. No install.

**Features:** real scrcpy mirroring (WebCodecs/WebGL, up to 60 fps) with touch, swipe, scroll and keyboard control · resizable screen · **phone screen off while mirroring** (saves battery) · rotate, notifications, screenshot, fullscreen · shell · logcat · app manager · APK install (drag & drop) · file browser with upload/download · wireless ADB · quick tools.

## Use
1. Phone: **Developer options → USB debugging**.
2. Open the site in **desktop Chrome or Edge** (HTTPS, so GitHub Pages works).
3. Click **Connect device**, then tap **Allow** on the phone.

## Can't connect?
- Run `adb kill-server` and close scrcpy / Android Studio. Only one program can use the phone.
- **"Already in use" on Linux:** eject the phone in your file manager (MTP), run `adb kill-server; pkill adb; pkill gvfsd-mtp`, and set USB mode to No data transfer.
- **Windows:** install the **WinUSB** driver for the "ADB Interface" with [Zadig](https://zadig.akeo.ie).
- **Linux:** add a udev rule (`SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666"`).
- Use a data cable with USB mode set to File transfer.

## Deploy
Push `index.html` to a repo, then Settings → Pages → `main` / root.

The ADB library and the scrcpy 3.3.3 server are bundled inside `index.html`, so no CDN is needed. Built on [Tango / ya-webadb](https://github.com/yume-chan/ya-webadb).


---
ADBENTO by Jashan · [github.com/mighty-jerry](https://github.com/mighty-jerry)
