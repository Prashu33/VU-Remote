# VU Remote — Android App

A full-featured IR remote control app for **VU Premium / Android TV** models.

## Features
- Power on/off
- Volume up/down/mute
- Channel up/down
- D-pad navigation (Up/Down/Left/Right/OK)
- Back, Home, Menu, Settings
- Media controls (Play/Pause, Stop, Rewind, Fast Forward)
- Number pad 0–9 (direct channel entry)
- Input switcher (HDMI 1/2/3, USB, AV)
- OTT shortcuts: Netflix, YouTube, Prime Video, Hotstar
- Picture Mode / Sound Mode / Subtitle / Sleep
- Color function keys (Red/Green/Yellow/Blue)
- Haptic feedback on every button press

## Requirements
- Android 5.0+ (API 21+)
- **Phone must have an IR blaster** (Xiaomi, Poco, Redmi, Samsung Note series, etc.)

## How to Build

### Step 1 — Install Android Studio
Download from: https://developer.android.com/studio

### Step 2 — Open project
1. Open Android Studio
2. Click **File → Open**
3. Select the `VURemote` folder

### Step 3 — Build APK
1. Wait for Gradle sync to complete (~2 min first time)
2. Go to **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. APK will be at: `app/build/outputs/apk/debug/app-debug.apk`

### Step 4 — Install on phone
- Enable **Developer Options** on your phone
- Turn on **USB Debugging**
- Connect via USB and click **Run** in Android Studio, OR
- Transfer the APK file to your phone and tap to install (allow unknown sources)

## Troubleshooting IR

If buttons don't work:
1. Confirm your phone has IR blaster (check specs)
2. Point phone's IR port directly at TV (top edge of most phones)
3. Distance: 1–5 metres works best
4. If still not working, the VU IR code set may vary by model — open `IrCodes.java` and try adjusting the address byte (currently `0x04`) to `0x40`, `0x00`, or `0x08`

## Project Structure
```
VURemote/
├── app/src/main/
│   ├── java/com/vuremote/
│   │   ├── MainActivity.java   ← UI + button binding
│   │   ├── IrManager.java      ← IR blaster handler
│   │   └── IrCodes.java        ← All VU IR codes (NEC protocol)
│   └── res/
│       ├── layout/activity_main.xml   ← Full remote UI
│       ├── values/colors.xml
│       ├── values/themes.xml
│       └── drawable/                  ← Button styles
```
