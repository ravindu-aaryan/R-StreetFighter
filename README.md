# Cyber Arena 3D (Android / Android TV)

Camera-controlled 3D street-fighter game, wrapped as an offline Android app.

## Get the APK
1. Create an empty GitHub repo and push this folder to `main`.
2. Open the repo > **Actions** > "Build APK" (runs automatically on push, ~4 min).
3. Download `CyberArena3D.apk` from the new **Release** (or the run's Artifacts).

## Install
- **Phone:** open the APK, allow "install unknown apps" for your browser/files app.
- **Android TV / Google TV / Chromecast:** use "Send Files to TV" or a USB stick + a file manager app, or `adb connect <tv-ip>` then `adb install CyberArena3D.apk`. It appears in the TV launcher as "Cyber Arena 3D".

## Play on TV
- **Option A, screen mirroring (phone camera):** start the app on the phone, cast/mirror the screen to the TV, stand in front of the phone's front camera (2 players side by side).
- **Option B, native on TV:** plug a USB webcam into the TV/Chromecast (needs a USB hub/OTG with power). Launch the app from the TV launcher and allow the camera. No camera? Use a gamepad or keyboard.

## Controls
- Camera: punch, kick, jump, raise both arms. Left half of camera view = P1, right = P2.
- Gamepad: stick/D-pad move, A/X punch, B kick, LB/RT special, Start = menu.
- Keyboard: P1 A/D/W/S + F/G/H, P2 arrows + J/K/L.
- Menus are hidden during a fight. Show them with **Back**, **Esc**, gamepad **Start**, or tap the top-right corner. Back again returns to character select.
