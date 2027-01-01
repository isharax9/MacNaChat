# Setup & Deployment Guide

## Prerequisites

- **Node.js:** `v20.x` LTS and `npm` `10.x`
- **Java (JDK):** OpenJDK 17 (for local Android Gradle builds)
- **Android SDK:** Command-line tools with `platform-tools`, `build-tools;34.0.0`, `platforms;android-34` (Gradle also auto-downloads `platforms;android-33` and `ndk;26.1.10909125` if missing)
- **EAS CLI** *(optional, for cloud builds):* `>= 5.4.0` (`eas.json`)

On macOS with Homebrew (`openjdk@17` and `android-commandlinetools`), export:

```zsh
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
export PATH="$JAVA_HOME/bin:$ANDROID_HOME/platform-tools:$PATH"
```

---

## Local Setup

1. **Install dependencies (clean SDK 51 lockfile):**
   ```bash
   npm ci
   ```
   > **Note:** An earlier Dependabot branch (`bumpup-by-dependabot`) bumped `expo` to `~54.0.33` and `react-native` to `0.82.1` while leaving the rest of the packages on SDK 51. This repo has been restored to SDK 51 (`expo ~51.0.36`, `react-native 0.74.5`) with the matching lockfile from `origin/stable-v2.0` (`expo-modules-autolinking 1.11.3`).

2. **Configure environment variables (`.env`):**
   ```env
   EXPO_PUBLIC_URL=https://chat-api.eer-wsd.com
   ```
   Update `EXPO_PUBLIC_URL` to point to a reachable MacNaChat backend instance (without a trailing slash). Restart Metro with `--clear` after changing `.env`, because Expo inlines `EXPO_PUBLIC_*` values at bundle time.

3. **Start the dev server:**
   ```bash
   npm start        # Expo CLI interactive menu
   npm run android  # Start and open on Android
   npm run ios      # Start and open on iOS simulator
   npm run web      # Start web preview
   ```

---

## Full-Stack Local Setup (Frontend + Backend)

To run MacNaChat end-to-end against the real Java EE 7 backend ([isharax9/MacNaChat-BackEnd](https://github.com/isharax9/MacNaChat-BackEnd)), keep both repositories side by side:

```text
MacNaChat/
├── MacNaChatApp/        # This repository (Expo SDK 51)
└── MacNaChat-BackEnd/   # Java EE 7 / Hibernate / MySQL backend
```

1. Follow [Backend Setup & Deployment](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/docs/setup-and-deployment.md) to set up MySQL `macna_chat`, configure `hibernate.cfg.xml`, and deploy `MacNaChat.war` on GlassFish 4 (`http://localhost:8080/MacNaChat/`).
2. Update `MacNaChatApp/.env`:
   ```env
   EXPO_PUBLIC_URL=http://127.0.0.1:8080
   ```
3. On a physical Android device over USB or Wireless Debugging, forward GlassFish port `8080` alongside Metro (`8081`):
   ```zsh
   adb reverse tcp:8081 tcp:8081
   adb reverse tcp:8080 tcp:8080
   ```
4. Restart Metro with `--clear` so the updated `EXPO_PUBLIC_URL` is inlined. *(Note: use HTTPS/reverse proxy for Release builds, as Android blocks cleartext HTTP by default in release mode.)*

---

## Running on a Physical Android Device (Wireless Debugging)

1. Ensure your computer and Android phone are on the **same Wi-Fi network**.
2. On the phone, enable **Developer options** (*Settings → About phone → Software information → tap Build number 7 times*).
3. Open **Settings → Developer options → Wireless debugging** and toggle it **On**.
4. Tap **Wireless debugging → Pair device with pairing code** to get the pairing `IP:PORT` and 6-digit code, then run:
   ```zsh
   adb pair <IP>:<PAIRING_PORT>
   # Enter the 6-digit code when prompted

   # Connect using the IP:PORT shown on the main Wireless debugging screen
   adb connect <IP>:<CONNECT_PORT>

   # Verify connection
   adb devices -l
   ```
5. **Samsung Secure Folder note:** On Samsung devices with Secure Folder (user `150`), running `adb shell pm list packages` without a user flag fails with `SecurityException: Shell does not have permission to access user 150`. Always pass `--user 0`:
   ```zsh
   adb shell pm list packages --user 0 | grep macnachat
   adb shell pm path --user 0 com.macknight141.MacNaChat
   ```
6. **Port forwarding for local Metro / local backend:**
   ```zsh
   adb reverse tcp:8081 tcp:8081   # Metro bundler
   adb reverse tcp:8089 tcp:8089   # Optional local API server
   ```
   Remove forwards when done:
   ```zsh
   adb reverse --remove-all
   ```

---

## Local Android APK Build (`expo prebuild` + Gradle)

MacNaChat is an Expo Managed project (`android/` is not committed). To build an APK locally:

```zsh
# 1. Generate the native Android project
npx expo prebuild --platform android --clean --no-install

# 2a. Build a Debug APK (requires Metro running on port 8081; cleartext HTTP enabled)
cd android && ./gradlew assembleDebug

# 2b. Or build a standalone arm64-v8a Release APK (faster & smaller for modern phones)
cd android && ./gradlew assembleRelease -PreactNativeArchitectures=arm64-v8a

# 3. Install onto the connected device
adb install -r android/app/build/outputs/apk/release/app-release.apk
# (For debug build: app/build/outputs/apk/debug/app-debug.apk)

# 4. Optional: remove generated native directory to keep git clean
cd .. && rm -rf android
```

> **Note:** On `expo prebuild`, Expo updates `package.json` scripts (`android` / `ios`) to `expo run:android` / `expo run:ios`. Revert those two lines if removing `android/` afterward.
>
> **Android 17+ note:** Debuggable SDK 51 / RN 0.74.5 APKs display a system compatibility dialog warning that native `.so` libraries are not 16 KB page-size aligned.

---

## EAS Build & Submit Profiles

Configured in [`eas.json`](../eas.json) (project ID `bfa46ef6-e1ff-40db-b54a-cb547e33067c` in `app.json`):

| Profile | Configuration | Typical Command |
| --- | --- | --- |
| `development` | `developmentClient: true`, `distribution: "internal"` | `eas build --profile development --platform android` |
| `preview` | `distribution: "internal"` | `eas build --profile preview --platform android` |
| `production` | default store build | `eas build --profile production --platform android` |
| Submit (`production`) | default submit config | `eas submit --profile production --platform android` |

> **Remember:** In EAS builds, configure `EXPO_PUBLIC_URL` as an EAS environment variable/secret if you do not rely on the committed `.env` file.
