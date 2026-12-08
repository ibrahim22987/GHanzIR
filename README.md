# G-Hanz Remote — v0.3 (ريموت G-Hanz)

Offline Android IR remote for a G-Hanz Android TV, built on the 0.1 NEC finder prototype.
Bilingual (Arabic / English), no network permission, no external libraries.

## Features
- Remote tab: Power, Source, Mute, D-pad + OK, Back/Home/Menu, Vol/CH, digits 0–9. Hold arrows/Vol/CH to repeat.
- Finder tab: sweep NEC address list × command range (std 8-bit or extended 16-bit address); 'TV reacted' replays the last codes in halves (yes/no) to pinpoint the exact code, then assign it to a remote key.
- Settings: language, dark/light, accent colour, font, text size, button roundness, vibration, export/import codes (CSV text), reset.
- Top bar: ✓ device check, ? manual, ✕ close.

## Build the APK
### Option A — GitHub (no Android Studio needed)
1. Create a free GitHub repo, upload ALL files of this folder (including the hidden `.github` folder).
2. Open the repo > Actions > "Build APK" > Run workflow (it also runs on every push).
3. When it finishes, open the run > Artifacts > download `GHanz-Remote-APK` > unzip > `app-debug.apk`.
4. Copy the APK to the phone and install it (allow "install unknown apps").

### Option B — Android Studio
Open this folder, let Gradle sync (JDK 17), then Build > Build APK(s). Output: `app/build/outputs/apk/debug/app-debug.apk`.

## Limitations
- NEC protocol only. If the TV uses another protocol, sweeping cannot find it.
- The TV cannot report reception; the user confirms visually.
