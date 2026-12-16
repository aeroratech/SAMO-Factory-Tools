# SAMO Factory Tools

Desktop GUI tool (PySide6) for SAMO (`qrb5165-rb5`) factory operations over `adb` and `fastboot`.

Repository: [aeroratech/SAMO-Factory-Tools](https://github.com/aeroratech/SAMO-Factory-Tools).

## Overview

The app has 4 tabs:

- `Info`: Read camera/gimbal version files from target device.
- `Update`: Flash bootloader, kernel, and filesystem images.
- `Settings`: Read and set the connected device's hardware version.
- `Test`: Run factory checks (dual mode, SD card test, reset).

## Requirements

- Python `3.7+`
- `adb` in `PATH`
- `fastboot` in `PATH`
- GUI-capable host (Linux/Windows/macOS)

Python dependencies:

```bash
pip install -r requirements.txt
```

## Quick Start

```bash
python3 -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Sanity check tools:

```bash
adb version
fastboot --version
```

## Update Package Layout

When selecting an update folder in the `Update` tab, it must include:

- `abl.elf`
- `qti-ubuntu-robotics-image-qrb5165-rb5-boot.img`
- `qti-ubuntu-robotics-image-qrb5165-rb5-sysfs.ext4`

## Tab Behavior

A global device status is shown above all four tabs:

- `Upgrade`: `fastboot devices` returns a device.
- `Online`: no Fastboot device is present and `adb get-state` returns `device`.
- `Offline`: neither Fastboot nor ADB reports a device.

### Info Tab

- `Version` runs:
  - `adb shell cat /etc/aerora-version`
  - `adb shell cat /etc/gimbal-version`
- `Clear` clears the log.

### Update Tab

1. Click `Select Update Folder`.
2. Click `Entry update mode` (runs `adb root`, waits for the device, then `adb reboot bootloader`).
3. Tool waits and checks `fastboot devices`.
4. Click `Update` to run full chain:
   - `fastboot flash abl_a abl.elf`
   - `fastboot flash abl_b abl.elf`
   - `fastboot --slot all flash boot ...boot.img`
   - `fastboot --slot all flash system ...sysfs.ext4`
5. Click `Reboot` (runs `fastboot reboot`) after successful flash.

Notes:

- The fixed `Update Package` area shows whether each required firmware file was found. All three files are mandatory.
- `Update` is enabled only when all three firmware files are present and a Fastboot device is detected. Files are checked again before flashing.
- Each action shows its result inside the button: green `✓` for success, red `✗` for failure, and blank before or during execution.
- Entry clears all operation results; Update clears Update/Reboot; Reboot clears only its own result. Changing the firmware folder clears Update/Reboot results.
- Offline clears operation icons. Temporary Offline reports during mode switching or flashing preserve the active workflow; its command result determines success or failure.
- Background device probing pauses during flashing to avoid concurrent Fastboot access. The displayed global device status may remain unchanged until flashing finishes.
- Any failed flash stage stops the chain. Update shows success only after all stages finish successfully.
- `Reboot` is enabled after full update success (and can also be enabled after fastboot detection).

### Test Tab

- Factory test actions are enabled only while the global status is `Online`.
- Each action has a result indicator inside the button: blank means not run/currently running, green `✓` means the complete workflow passed, and red `✗` means it failed.
- Clicking an action clears that action's previous result; going Offline or entering Upgrade mode clears all results.
- Dual Mode and Reset pass only after their camera-service restart succeeds. SDCard passes only after mount detection and the write/read/remove test succeed.
- `Dual Mode Test` updates `CAM_DIS_MODE` to `"3"` in `/data/camera/cam_param.bin`, then restarts the `mav_client` camera service.
- `SDCard Test` checks mount state (`/mnt/sdcard`) and runs write/read/remove test.
- `Reset` removes `/data/camera/cam_param.bin`, syncs, then restarts the `mav_client` camera service.

### Settings Tab

- Settings controls are enabled only while the global status is `Online`.
- Opening the tab reads `persist.usb.hardware.version` with `adb shell getprop`.
- Only `v2` or `V2` is shown as V2; an empty or any other value is shown as V1.
- Applying V1 clears the property.
- Applying V2 writes `v2` to the property.

## Build Executable

```bash
pyinstaller \
  --onefile \
  --windowed \
  --name samo-factory-tools \
  --icon assets/app-icon.ico \
  --add-data "assets/app-icon.png:assets" \
  main.py
```

Local builds produce `dist/samo-factory-tools` (`dist/samo-factory-tools.exe` on Windows).
The GitHub Actions Windows package is `samo-factory-tools-<version>-windows-package.zip`
and contains `samo-factory-tools-<version>.exe`.

On Windows PowerShell, use `;` instead of `:` in the `--add-data`
value: `"assets/app-icon.png;assets"`.

## Project Files

- `main.py`: Main window and tab container.
- `device_monitor.py`: Shared ADB/Fastboot device status monitor.
- `assets/app-icon.png`: Runtime window/taskbar icon.
- `assets/app-icon.ico`: Multi-size Windows executable icon.
- `info.py`: Device version read UI/logic.
- `update.py`: Full update workflow and fastboot logging.
- `test.py`: Factory test actions and ADB online monitor thread.
- `settings.py`: Hardware-version property UI and ADB read/write logic.

## Troubleshooting

- Device not visible in app:
  - Run `adb devices` and accept device authorization prompt.
  - Confirm USB cable/port and power.
- `Update` button stays disabled:
  - Confirm device is in bootloader mode and visible in `fastboot devices`.
- Flash failures:
  - Verify exact filenames in selected update folder.
  - Re-enter bootloader and retry.
- Linux USB permission issues:
  - Configure proper udev rules for your device vendor and reload udev.

## License

Internal factory use only.
