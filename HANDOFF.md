# HANDOFF — G-Hanz Remote (continue in any chat / AI model)

## Goal
Phone-based IR remote for the user's G-Hanz Android TV (Egyptian brand). Phone: Xiaomi Mi 11 Lite 5G NE (has IR blaster).
The physical remote exists but breaks; existing store apps did not work. Codes are unknown -> the app must discover them.
User preferences: Arabic + English UI, full UI customisation (colours/fonts), Close / Check / Manual buttons, summary for hand-off after every change.

## Current state (v0.3)
- Package `com.ghanz.irremote`, plain Android SDK (Activity, no AndroidX libs), Java 8, minSdk 19, targetSdk 28, compileSdk 34, AGP 8.6.1, Gradle 8.9.
- `NecCodec.java` — pure-Java NEC encoder (38 kHz, 9000/4500 header, 560 mark, 560/1690 space, LSB first). Unit-tested in a sandbox (round-trip all 65 536 std codes, frame = 67 980 µs).
- `Strings.java` — EN/AR string table (key -> {en, ar}). Add new UI text here.
- `MainActivity.java` — all UI built in code (no XML layouts): tabs Remote / Finder / Settings, settings in SharedPreferences "ghanz", code map stored as `map_<key>` = `addr:cmd:ext`.
- v0.3: Finder reworked. Sweep over an address LIST (default 00,01,04,08,10,20,40,80 — unverified guesses) x commands; 250 ms delay. 'TV reacted' replays the last N sent codes (window, default 20) in halves; user answers yes/no until one code remains (bisect) -> Resend to confirm -> Assign to a key. Remote layout now mirrors the physical remote (model 2200-EPR0GH): Power, Mute, digits, P.MODE, S.MODE, AUDIO, Menu, Source, D-pad/OK, EXIT, INFO, HOME, MOUSE, SLEEP, Vol/CH, colour keys. No BACK key (the physical remote has none).
- Confirmed by user: original remote IS infrared (purple flash on phone camera). TV is an old Android that hangs when opening stores/apps. Phone: Xiaomi (Mi Remote works there with famous brands only). Other apps tried: no code worked.
- CI: `.github/workflows/build.yml` builds `assembleDebug` and uploads the APK artifact.
- NOT yet compiled or run on a device (the authoring sandbox had no Android SDK / network). First CI build may reveal compile errors — fix them from the log.

## Known gaps / next steps
1. Compile via GitHub Actions, fix any errors, test on the phone.
1b. If NEC finds nothing, plan B: read the real remote with a cheap IR receiver module (VS1838B) + Arduino/ESP to capture protocol and codes.
2. Finder only does NEC. Add other protocols if NEC sweep finds nothing (e.g. RC5/RC6, Sony SIRC, Samsung32, raw/Pronto input).
3. Better discovery: preload candidate address lists; "auto-sweep with beep per step" to help sync with TV reaction.
4. Alternative if IR fails: control the Android TV over Wi-Fi (Android TV Remote protocol v2: pairing + TLS + protobuf) — much more reliable for smart TVs, needs network permission.
5. Release signing (currently debug-signed APK, fine for personal install).
6. Optional: export of codes to PDF/Excel, app icon polish.

## How to resume
Give the new chat this folder (or this file + the source files) and say: "Continue G-Hanz Remote from HANDOFF.md, fix build errors from this log: <paste GitHub Actions log>".
