# Echo Show 8 (1st Gen / CROWN) Flashing Checklist

Quick reference extracted from the full walkthrough at
[localsmarthomeguide.com/articles/echo-show-8-to-home-assistant-smart-display/](https://localsmarthomeguide.com/articles/echo-show-8-to-home-assistant-smart-display/).

> **Hardware check:** Only the **1st-generation Echo Show 8 (`CROWN`, MT8183)** is covered here. Use a verified **data-capable micro-USB cable** (many cheap cables are charge-only and cause silent fastboot failures).

## 1. Confirm hardware identity in fastboot

Boot into fastboot and verify `product: CROWN` before flashing anything:

```text
fastboot getvar all
# Confirm: product: CROWN
```

## 2. Unlock and install TWRP

Follow the current XDA `CROWN` unlock / `fastbrick` package instructions:

```text
fastboot flash brick bin\fastbrick.img
```

```powershell
.\fastbrick.bat
```

Flash TWRP recovery and verify adb sees `omni_crown`:

```text
fastboot flash recovery bin\twrp.img
adb devices -l
# Expected: recovery product:omni_crown model:Echo_Show_8 device:crown
```

## 3. Back up Fire OS before wiping

Take a full backup before erasing Fire OS:

```text
adb backup -f data.ab --twrp data
```

## 4. Wipe and sideload LineageOS

In TWRP: Wipe Data/Cache/Dalvik, start ADB Sideload, then push the LineageOS zip:

```powershell
& 'C:\path\to\adb.exe' sideload `
  'lineage-18.1-crown.zip'
```

## 5. Install VACA (View Assist Companion App)

Install the 32-bit ARM (`armeabi-v7a`) VACA APK and verify the main activity:

```powershell
adb install app-armeabi-v7a-release.apk
```

```text
# Main kiosk activity:
com.msp1974.vacompanion/.MainActivity
```

Then configure VACA with the baseline settings in the root [`README.md`](../README.md) and connect it to Home Assistant's View Assist integration.
