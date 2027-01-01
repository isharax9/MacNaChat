# MacNaChat

MacNaChat is a cross-platform mobile chat application built with **Expo (SDK 51)**, **React Native (0.74.5)**, and **Expo Router**. It supports user registration (with optional profile avatar upload), mobile-number sign-in, session persistence via `AsyncStorage`, a live conversation list with online/offline indicators and read receipts, one-to-one messaging with periodic polling, and a profile summary screen.

> **Backend URL:** Configured via `EXPO_PUBLIC_URL` in [`.env`](.env) (default: `https://chat-api.eer-wsd.com`).
> **Note:** At the time these docs and screenshots were captured, `chat-api.eer-wsd.com` did not resolve DNS. All screenshots below were captured from the live Android app running on a **Samsung Galaxy S26 Ultra (`SM_S948B`, Android 17)** connected to a temporary local mock server via `adb reverse`.

## Features

- **Authentication:** Sign In with mobile number and password, Sign Up with first name, last name, mobile, password, and optional 1:1 cropped profile image (`expo-image-picker`).
- **Password Visibility Toggle:** Show/hide password toggle on both Sign In and Sign Up screens.
- **Persistent Session:** Saves signed-in user data in `AsyncStorage` and automatically redirects returning users to `/home`.
- **Conversation List (`/home`):** Powered by `@shopify/flash-list` with pull-to-refresh (`RefreshControl`), avatar images with letter-initial fallback, online/offline badges, unread bold message previews, timestamps, and single/double check-mark read receipts.
- **Dropdown Menu:** Quick access to **About Me** and **Logout** (with confirmation alert) from the Home header.
- **One-to-One Chat (`/chat`):** Left/right message bubbles over a `LinearGradient` background, online/offline header status, read/sent status ticks, message composer, and automatic 5-second message refresh.
- **Profile View (`/aboutme`):** Displays signed-in user details loaded from `AsyncStorage`.
- **Custom Typography:** Retro pixel display font (`PressStart2P-Regular`) paired with `SourceCodePro` across headings, forms, and chat bubbles.

## Screenshots

Captured directly from a physical **Samsung Galaxy S26 Ultra (`SM_S948B`, Android 17)** over Wireless Debugging:

| Sign In (`/`) | Sign Up (`/signup`) | Home Chat List (`/home`) |
| :---: | :---: | :---: |
| ![Sign In](./docs/screenshots/01-sign-in.png) | ![Sign Up](./docs/screenshots/02-sign-up.png) | ![Home Chat List](./docs/screenshots/03-home-chat-list.png) |

| Home Menu (`/home`) | Chat Screen (`/chat`) | About Me (`/aboutme`) |
| :---: | :---: | :---: |
| ![Home Menu](./docs/screenshots/04-home-menu.png) | ![Chat Screen](./docs/screenshots/05-chat-screen.png) | ![About Me](./docs/screenshots/06-about-me.png) |

## Tech Stack & Dependencies

Exact versions from [`package.json`](package.json):

| Package | Version | Purpose |
| --- | --- | --- |
| `expo` | `~51.0.36` | Managed React Native toolchain & runtime (SDK 51) |
| `react` | `18.2.0` | UI library |
| `react-native` | `0.74.5` | Native mobile runtime |
| `expo-router` | `~3.5.23` | File-based navigation (`expo-router/entry`) |
| `@react-native-async-storage/async-storage` | `1.23.1` | Local key-value session storage |
| `@shopify/flash-list` | `1.6.4` | High-performance list rendering (Home & Chat) |
| `expo-font` | `~12.0.10` | Custom `.ttf` font loading |
| `expo-image` | `~1.13.0` | Animated GIF logo & avatar rendering |
| `expo-image-picker` | `~15.0.7` | Profile photo selection & cropping on Sign Up |
| `expo-linear-gradient` | `~13.0.2` | Chat screen background gradient |
| `expo-splash-screen` | `~0.27.6` | Keeps splash visible until custom fonts load |
| `expo-status-bar` | `~1.12.1` | Status bar configuration |
| `react-native-safe-area-context` | `^4.10.5` | Safe-area support |
| `react-native-vector-icons` | `^10.2.0` | Icon sets (`@expo/vector-icons` used in screens) |
| `react-native-image-picker` | `^7.1.2` | Declared dependency (currently unused in `app/`) |
| `@babel/core` *(dev)* | `^7.20.0` | Babel transpilation (`babel-preset-expo`) |

## Project Structure

```text
MacNaChat/
├── .env                          # EXPO_PUBLIC_URL API base URL
├── app.json                      # Expo app config, Android package, plugins, EAS ID
├── babel.config.js               # Babel preset configuration
├── eas.json                      # EAS Build & Submit profiles
├── package.json                  # Scripts and pinned SDK 51 dependencies
├── package-lock.json             # Locked dependency graph (restored from stable-v2.0)
├── app/
│   ├── index.js                  # Sign In screen (/) & auto-login redirect
│   ├── signup.js                 # Sign Up screen (/signup) with avatar picker
│   ├── home.js                   # Conversation list (/home), menu, logout
│   ├── chat.js                   # Messaging screen (/chat) with 5s polling
│   └── aboutme.js                # Profile details screen (/aboutme)
├── assets/
│   ├── logo.gif, logo.png, logomain.png, z.png, user.png
│   ├── icon.png, adaptive-icon.png, splash.png, favicon.png
│   └── fonts/
│       ├── PressStart2P-Regular.ttf
│       ├── SourceCodePro-VariableFont_wght.ttf
│       ├── SourceCodePro-Italic-VariableFont_wght.ttf
│       └── static/               # 16 static Source Code Pro weights/italics
└── docs/
    ├── architecture.md
    ├── screens.md
    ├── api-reference.md
    ├── setup-and-deployment.md
    ├── known-issues-and-recommendations.md
    └── screenshots/              # 6 verified Galaxy S26 Ultra screenshots
```

## Quick Start

```bash
# 1. Install dependencies (Node 20 LTS recommended)
npm ci

# 2. Verify or update the backend URL in .env
cat .env
# EXPO_PUBLIC_URL=https://chat-api.eer-wsd.com

# 3. Start Expo dev server
npm start
# Or target a platform directly:
npm run android
npm run ios
npm run web
```

See [Setup & Deployment](./docs/setup-and-deployment.md) for Android Wireless Debugging, local Gradle APK builds, and EAS Build instructions.

## Documentation Index

- **[Architecture](./docs/architecture.md)** — High-level diagram, routing & auth flow, `AsyncStorage` schema, fonts & assets inventory.
- **[Screens](./docs/screens.md)** — Detailed reference for all 5 screens with screenshots, state, hooks, API calls, and alerts.
- **[API Reference](./docs/api-reference.md)** — Every `/MacNaChat/*` endpoint, parameters, response shapes, and status code legends.
- **[Setup & Deployment](./docs/setup-and-deployment.md)** — Prerequisites, `.env`, Wireless Debugging (`adb pair` / `adb connect` / `adb reverse`), local APK builds, and EAS profiles.
- **[Known Issues & Recommendations](./docs/known-issues-and-recommendations.md)** — Codebase and runtime audit findings (security, UX, Android 17 16 KB alignment, dependency notes).
