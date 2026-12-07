# Brief: capture the launch crash on Android 11 (API 30)

You are debugging a **native launch crash**, not exploring the app.

App under test: `com.shounak.localmeshai` (already installed on this phone).
This phone is an Android 11 (API 30) emulator. The app is known to SIGSEGV on
every launch before any UI is drawn on this device. Your job is evidence, not
a UI review.

## Do this

1. Capture the pre-crash state: `adb shell pm path com.shounak.localmeshai`
   and `adb shell dumpsys package com.shounak.localmeshai | head -40`.
2. Clear old tombstones: `adb shell rm -f /data/tombstones/tombstone_* 2>/dev/null; adb logcat -c`.
3. Launch: `adb shell am start -n com.shounak.localmeshai/.MainActivity`.
4. Wait 3 seconds, then collect:
   - `adb shell ls -la /data/tombstones/`
   - The **complete** newest tombstone: `adb shell cat /data/tombstones/tombstone_00`
     (if `cat` fails, try `adb shell su 0 cat /data/tombstones/tombstone_00`, or
     `adb bugreport /sdcard/bug.zip` and read it). Save it to `results/tombstone.txt`.
   - `adb logcat -d -b crash` and `adb logcat -d | grep -iE "DEBUG|SIGSEGV|fatal|localmeshai" | tail -100`.
5. Repeat one more launch to confirm the crash signature is identical.

## What to report

In `report.md`, give me:

1. The **full native backtrace** verbatim: every `#NN pc` line from the
   tombstone, plus the `signal`, `Cause`, `Abort message`, register dump
   summary, and which `.so` (or `<anonymous>` mapping) each frame is in.
2. The `memory map` lines around the crash PC (the mapping that contains it:
   size, permissions, name).
3. Whether the crash is in the main thread, and the thread name.
4. Any Java stack in `logcat -d -b crash` (tombstone + Java exception if any).
5. Your one-paragraph diagnosis: which library or code region the null deref
   is in, and whether it looks like an app bug, a native-lib init bug, or an
   arm64-translation artifact.

Screenshots are optional — the evidence is the tombstone text.
Keep the report tight; paste the raw tombstone into `results/tombstone.txt`
with `Write` and reference it.
