# G-Hanz IR Finder — prototype 0.1

Android Studio project for an offline IR test utility.

## What it does
- Uses Android `ConsumerIrManager` (API 19+) to transmit 38 kHz NEC frames.
- Sends one manually entered address/command pair.
- Sweeps a command range in a batch with a configurable delay and a Stop button.
- No network permission and no Google Play dependency.

## Important limitations
- This is a first protocol probe, not a complete universal-remote database.
- It currently tests standard NEC only, with 8-bit address + inverse address + 8-bit command + inverse command.
- The TV cannot report IR reception back to the phone; the user must visually confirm a response.
- No automatic identification of the correct protocol is possible from transmission alone.
- A successful command should be repeated and tested before being treated as a confirmed button mapping.

## Build
Open this folder in Android Studio (JDK 17, Android Gradle Plugin 8.6.1), allow Gradle sync, then Build > Build Bundle(s) / APK(s) > Build APK(s).
Minimum Android version: 4.4 (API 19). Target SDK 28.

## First test procedure
1. Point the phone's IR emitter toward the TV's IR receiver.
2. Try a single known NEC test code only if you have one.
3. For scanning, begin with a small range and a delay of 350–500 ms.
4. If the TV reacts, stop immediately and note the displayed address and command.
5. Repeat the same code several times to confirm it was not accidental.

The first version deliberately does not claim that a no-response NEC sweep rules out other protocols.
