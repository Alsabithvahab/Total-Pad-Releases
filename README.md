![Total Pad logo](app/src/main/res/drawable/mint_green_tp_game_controller_logo.webp)

# Total Pad

![Android min SDK](https://img.shields.io/badge/Android-min%20SDK%2026-green)

Total Pad turns an Android phone into a customizable Xbox 360-style controller for Windows PC games. The Android app sends controller input over your local network to a Windows receiver, which creates a virtual Xbox 360 controller.

## Features

### Controller layouts

- Use the default controller layout or create named custom layouts.
- Move, resize, and adjust the opacity of on-screen controls.
- Save each custom layout separately.

### Phone gyro

- Use phone motion to control the right stick.
- Adjust overall, horizontal, and vertical sensitivity.
- Invert the Y-axis, tune smoothing, and recenter the neutral position.

### Input settings

- Configure stick dead zone and response curves.
- Adjust trigger response and stick spring-back.
- Choose a 60 Hz or 100 Hz send rate and see the measured rate.
- Optionally enable button-press vibration.

### PC connection

- Discover the receiver on your local network (Wi-Fi or USB Ethernet).
- Approve or deny incoming connections directly on the PC receiver.
- Reconnect to a previously paired PC.
- Approve each new or reconnecting phone with Accept or Deny on the PC receiver.
- Controller and discovery traffic work without an internet connection.

## Requirements

| Component | Requirement |
| --- | --- |
| Android phone | Android 8.0 (API 26) or later |
| Windows PC | Windows 10 or later |
| PC receiver | Total Pad Windows receiver |
| Virtual controller driver | [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases/latest) installed on the Windows PC (archived project) |
| Network | Phone and PC on the same local network |

Gyro controls require a compatible motion sensor. Without one, the app's regular touch controls remain available.

## Getting started

### Android app

Install the APK from the [Total Pad Releases](https://github.com/Alsabithvahab/Total-Pad-Releases/releases/latest) page when one is available. To build a debug APK from the repository root:

```powershell
.\gradlew.bat assembleDebug
```

The APK is written to:

```text
app\build\outputs\apk\debug\app-debug.apk
```

### Windows receiver

Install the `TotalPadSetup.exe` installer from the [Total Pad Releases](https://github.com/Alsabithvahab/Total-Pad-Releases/releases/latest) page when one is available (it installs ViGEmBus if needed and the receiver). Or, to build and run from source, install ViGEmBus on the Windows PC and run:

```powershell
Set-Location .\pc-receiver
cargo build --release
.\target\release\TotalPadReceiver.exe
```

The receiver opens a GUI window and waits for connections. In Total Pad, open **Connect**, select the receiver, tap **Connect**, and click **Accept** on the PC. Keep the receiver's network access limited to private networks; do not expose it to the public internet.

For receiver details and troubleshooting, see the [Windows receiver README](pc-receiver/README.md).

## License

This project is licensed under the [MIT License](LICENSE).
