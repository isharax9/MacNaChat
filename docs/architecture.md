# Architecture

MacNaChat is an Expo Managed mobile client using **file-based routing (`expo-router`)**, local session persistence (`AsyncStorage`), and a REST-style HTTP backend under the `/MacNaChat/*` context path (characteristic of a Java / Jakarta EE servlet API).

## High-Level Architecture

```mermaid
flowchart LR
    subgraph Device["Mobile App (Expo SDK 51 / RN 0.74.5)"]
        direction TB
        SignIn["Sign In\n(app/index.js)"]
        SignUp["Sign Up\n(app/signup.js)"]
        Home["Home Chat List\n(app/home.js)"]
        Chat["Chat Screen\n(app/chat.js)"]
        About["About Me\n(app/aboutme.js)"]
        Storage[("AsyncStorage\nkeys: 'user', 'userId'")]
    end

    subgraph Backend["Backend Server (EXPO_PUBLIC_URL)"]
        API["/MacNaChat/*\nHTTP Endpoints"]
        Avatars["/MacNaChat/AvatarImages/\n{mobile}.png"]
    end

    SignIn -- "router.replace('/signup')" --> SignUp
    SignUp -- "router.replace('/')" --> SignIn
    SignIn -- "router.replace('/home')" --> Home
    Home -- "router.push({ pathname: '/chat', params: item })" --> Chat
    Home -- "router.push('/aboutme')" --> About
    Home -- "SignOut -> router.replace('/')" --> SignIn

    SignIn <--> Storage
    Home <--> Storage
    Chat --> Storage
    About --> Storage

    SignIn -- "POST /SignIn" --> API
    SignUp -- "POST /SignUp (multipart)" --> API
    Home -- "GET /LoadHomeData\nGET /SignOut" --> API
    Chat -- "GET /LoadChat (5s poll)\nGET /SendChat" --> API
    Home -- "Image URI" --> Avatars
    Chat -- "Image URI" --> Avatars
```

## Navigation & Routing

- **Entry point:** `package.json` sets `"main": "expo-router/entry"`.
- **URL scheme:** `"macnachat"` in `app.json`.
- **Layout file:** None — there is currently no `app/_layout.js`, so Expo Router uses its default Stack navigator without custom headers or screen options.

| Route | File | Transition Used | Auth Behavior |
| --- | --- | --- | --- |
| `/` | [`app/index.js`](../app/index.js) | Initial route; `router.replace("/home")` or `router.replace("/signup")` | On mount, checks `AsyncStorage.getItem("user")`; if non-null, immediately redirects to `/home`. |
| `/signup` | [`app/signup.js`](../app/signup.js) | `router.replace("/")` on success or link press | Public registration screen. |
| `/home` | [`app/home.js`](../app/home.js) | `router.push({ pathname: "/chat", params: item })` or `router.push("/aboutme")`; `router.replace("/")` on logout/missing user | On fetch, reads `"user"` from `AsyncStorage`; if missing or lacks `user.id`, redirects to `/`. |
| `/chat` | [`app/chat.js`](../app/chat.js) | Opened via `router.push` with serialized conversation params | Reads `"user"` from `AsyncStorage` to supply `logged_user_id`. |
| `/aboutme` | [`app/aboutme.js`](../app/aboutme.js) | Opened via `router.push("/aboutme")` from Home dropdown | Reads `"user"` from `AsyncStorage`; shows error message if missing. |

### Params Passed to `/chat`

When a conversation row is pressed in `app/home.js`, the entire conversation object is passed as Expo Router search params:

- `other_user_id`
- `other_user_name`
- `other_user_mobile`
- `other_user_status` (`1` = online, otherwise offline)
- `other_user_avatar_letters` (initials fallback)
- `avatar_image_found` (serialized by Expo Router as `"true"` / `"false"` string on Android/iOS)
- `message`, `dateTime`, `chat_status_id` (also forwarded on `item`, though unused inside `chat.js`)

## Local Storage Schema (`AsyncStorage`)

| Key | Written In | Read In | Removed In | Stored Value |
| --- | --- | --- | --- | --- |
| `"user"` | `app/index.js` (`SignIn`) | `index.js`, `home.js`, `chat.js`, `aboutme.js` | `app/home.js` (`handleSignOut`) | JSON-stringified user object returned by `/MacNaChat/SignIn` (`id`, `first_name`, `last_name`, `mobile`, `password`, `registered_date_time`, etc.) |
| `"userId"` | `app/index.js` (`SignIn`) | *(unused anywhere)* | *(never removed on sign-out)* | Duplicate JSON-stringified full `user` object (commented as "Save userId separately") |

## Fonts & Static Assets Inventory

### Custom Fonts (`assets/fonts/`)

Loaded via `expo-font`'s `useFonts` hook in individual screens (with `SplashScreen.preventAutoHideAsync()` held until loaded):

| Font Family Key | Asset File | Used In |
| --- | --- | --- |
| `PressStart2P-Regular` | `assets/fonts/PressStart2P-Regular.ttf` | Titles on `index.js`, `signup.js`, `home.js` (loaded in `chat.js` too) |
| `SourceCodePro-Bold` | `assets/fonts/static/SourceCodePro-Bold.ttf` | Inputs, buttons, links, unread preview, chat header & initials |
| `SourceCodePro-VariableFont_wght` | `assets/fonts/SourceCodePro-VariableFont_wght.ttf` | Welcome subtitle on `index.js`, `signup.js` (loaded in `home.js`) |
| `SourceCodePro-Regular` | `assets/fonts/static/SourceCodePro-Regular.ttf` | Message bubbles, status text, composer input in `chat.js` |
| `SourceCodePro-Light` | `assets/fonts/static/SourceCodePro-Light.ttf` | Message timestamps in `chat.js` |

*(Additional static weights/italics exist in `assets/fonts/static/` — 16 `.ttf` files total — plus `SourceCodePro-Italic-VariableFont_wght.ttf`, `OFL.txt`, and `README.txt`, which are not currently referenced by JS code.)*

### Images (`assets/`)

| File | Size | Referenced In |
| --- | --- | --- |
| `logo.gif` | 47,068 bytes | `app/index.js`, `app/signup.js` (animated header logo via `expo-image`) |
| `logomain.png` | 29,017 bytes | `app.json` (`expo.splash.image`) |
| `z.png` | 28,839 bytes | `app.json` (`expo.icon`, `expo.android.adaptiveIcon.foregroundImage`) |
| `favicon.png` | 1,466 bytes | `app.json` (`expo.web.favicon`) |
| `logo.png` | 29,017 bytes | Present in `assets/`, not currently referenced |
| `splash.png` | 47,346 bytes | Present in `assets/`, not currently referenced |
| `icon.png` | 22,380 bytes | Present in `assets/`, not currently referenced |
| `adaptive-icon.png` | 17,547 bytes | Present in `assets/`, not currently referenced |
| `user.png` | 11,091 bytes | Present in `assets/`, not currently referenced by app code |

## Configuration Files

- **[`app.json`](../app.json):** App name (`MacNaChat`), slug (`MacNaChat`), scheme (`macnachat`), version (`1.0.0`), portrait lock, light `userInterfaceStyle`, Android package `com.macknight141.MacNaChat`, `android.permission.RECORD_AUDIO`, plugins (`expo-font`, `expo-image-picker`, `expo-router`), and EAS `projectId` (`bfa46ef6-e1ff-40db-b54a-cb547e33067c`).
- **[`babel.config.js`](../babel.config.js):** Single preset `babel-preset-expo` with `api.cache(true)`.
- **[`eas.json`](../eas.json):** Requires EAS CLI `>= 5.4.0` and defines `development`, `preview`, and `production` build profiles plus `production` submit profile.
- **[`.env`](../.env):** Defines `EXPO_PUBLIC_URL`, inlined at bundle time by Expo CLI.
