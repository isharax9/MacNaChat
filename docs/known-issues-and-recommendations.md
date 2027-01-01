# Known Issues & Recommendations

Findings observed during the source-code audit and live Android 17 (`SM_S948B`) device verification of MacNaChat.

## High Priority (Security & Correctness)

| # | Issue | Location | Recommendation |
| --- | --- | --- | --- |
| 1 | **Plaintext password stored and displayed** | `app/index.js:116-117`, `app/aboutme.js:58-59` | Never return or persist raw passwords in `AsyncStorage`, and remove the Password field from the About Me screen. Use server-side password hashing and session tokens (e.g., JWT) stored in `expo-secure-store`. |
| 2 | **Unencoded `GET` request for sending messages** | `app/chat.js:126` | `SendChat` interpolates `getChatText` directly into a query string via `GET`. Characters like `&`, `#`, `?`, `%`, or spaces/newlines can truncate or break requests. Switch to `POST` with a JSON body (or at minimum wrap params with `encodeURIComponent`). |
| 3 | **Unauthenticated user ID query params** | `app/home.js:39,81`, `app/chat.js:39,126` | Requests pass `id`, `userId`, or `logged_user_id` directly with no auth header or token. Add server-side token validation so users cannot read/send messages or sign out other accounts. |
| 4 | **Default backend URL unreachable** | `.env` | `https://chat-api.eer-wsd.com` did not resolve DNS during verification. Update `.env` (and EAS env config) to a live backend URL or document local backend setup. |
| 5 | **`SignOut` leaves `"userId"` in `AsyncStorage`** | `app/index.js:116`, `app/home.js:84` | `SignIn` stores the full user object under both `"user"` and `"userId"`, but `handleSignOut` only removes `"user"`. Remove the unused `"userId"` write (or remove both keys on logout). |

## Medium Priority (UX, Compatibility & Performance)

| # | Issue | Location | Recommendation |
| --- | --- | --- | --- |
| 6 | **Android 17 16 KB page-size warning** | Expo SDK 51 / RN `0.74.5` native libs | Debuggable builds on Android 17 (`SM_S948B`) show an OS compatibility dialog listing unaligned libraries (`libexpo-modules-core.so`, `libhermes.so`, etc.). Plan a full, coordinated upgrade to a newer Expo SDK / React Native version when Google Play's 16 KB requirement applies. |
| 7 | **Invisible light status bar icons on white screens** | `app/index.js`, `app/signup.js`, `app/home.js`, `app/chat.js` | `<StatusBar />` does not pass `style="dark"`, so system clock/network icons render nearly white-on-white (visible in all screenshots). Add `style="dark"` to `<StatusBar />`. |
| 8 | **5-second HTTP polling in Chat** | `app/chat.js:52-54` | `setInterval` fetches the full conversation every 5 seconds with no cancellation for in-flight requests, no scroll-to-bottom behavior, and no immediate refresh after `SendChat`. Switch to WebSockets/SSE or immediately call `fetchChatArray()` after sending a message. |
| 9 | **String `"undefined"` style value** | `app/index.js:183`, `app/signup.js:217` | `logo` style sets `height: "undefined"` (string) instead of `height: undefined` or omitting the property. It did not crash RN 0.74.5 on Android 17, but is invalid TypeScript/StyleSheet syntax and may fail on stricter RN versions. |
| 10 | **Inconsistent `avatar_image_found` type check** | `app/home.js:126` vs `app/chat.js:70` | Home checks boolean truthiness (`item.avatar_image_found`), while Chat checks string equality (`item.avatar_image_found == "true"`) because Expo Router stringifies navigation params. Normalize explicitly (e.g., `String(val) === "true"`). |
| 11 | **Missing `app/_layout.js` & navigation polish** | `app/` | There is no root layout file; `/chat` and `/aboutme` rely on system back gestures/buttons instead of a header back button, and `home.js` does not auto-close the dropdown menu on outside tap or navigation. Add `app/_layout.js` with explicit `<Stack>` options and close `showMenu` on navigation. |
| 12 | **Hardcoded PNG upload metadata & deprecated picker API** | `app/signup.js:116,147-149` | `SignUp` always uploads avatars with `type: "image/png"` / `name: "image.png"` regardless of source format (e.g. JPEG/WEBP), and uses `ImagePicker.MediaTypeOptions.Images`. Derive MIME type/extension from the selected asset URI and `mimeType`. |
| 13 | **Hardcoded `"Online"` status on About Me** | `app/aboutme.js:68` | Status always renders `"Online"` instead of reading `userData.user_status_id`. |

## Low Priority (Cleanup & Dependency Hygiene)

| # | Issue | Location | Recommendation |
| --- | --- | --- | --- |
| 14 | **Dependabot partial SDK bump** | `package.json`, `package-lock.json` | The `bumpup-by-dependabot` branch originally bumped `expo` to `~54.0.33` and `react-native` to `0.82.1` while keeping SDK 51 peer packages (`react 18.2.0`, `expo-router ~3.5.23`) and broke `expo prebuild` (`expo-modules-autolinking 3.0.24`). Restored to SDK 51 (`expo ~51.0.36`, `react-native 0.74.5`) from `origin/stable-v2.0`. When upgrading SDKs, run `npx expo install --fix` rather than isolated Dependabot bumps. |
| 15 | **Minor SDK 51 patch skew** | `npx expo start` warning | Installed versions slightly trail SDK 51 recommended patch levels: `expo` (`51.0.36` vs `~51.0.39`), `expo-image-picker` (`15.0.7` vs `~15.1.0`), `expo-router` (`3.5.23` vs `~3.5.24`), `expo-splash-screen` (`0.27.6` vs `~0.27.7`). |
| 16 | **Unused imports, dependency & permission** | `app/index.js:8`, `app/signup.js:11`, `package.json`, `app.json` | `registerRootComponent` is imported in `index.js` and `signup.js` but unused (Expo Router manages the root). `react-native-image-picker` is listed in `package.json` but unused (`expo-image-picker` is used). `android.permission.RECORD_AUDIO` is declared in `app.json` despite no audio feature existing. |
| 17 | **Mixed `Image` implementations** | `app/home.js:1` vs others | `home.js` imports `Image` from `react-native`, whereas `index.js`, `signup.js`, and `chat.js` use `expo-image`. Standardize on `expo-image` for consistent caching and rendering. |
| 18 | **Duplicate/unused assets & prebuild warning** | `assets/`, `app.json` | `assets/logo.png`, `assets/splash.png`, `assets/icon.png`, `assets/adaptive-icon.png`, and `assets/user.png` are not referenced by `app.json` or `app/*.js`. `expo prebuild` also notes `expo-system-ui` should be installed to support `userInterfaceStyle`. |

## Cross-Stack & Backend Integration Findings

Verified by auditing the companion backend repository ([isharax9/MacNaChat-BackEnd](https://github.com/isharax9/MacNaChat-BackEnd)). See the full [Backend Known Issues](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/docs/known-issues-and-recommendations.md) for server-side details.

| # | Issue | Frontend ↔ Backend Location | Impact & Recommendation |
| --- | --- | --- | --- |
| 19 | **`SignUp` string `"false"` evaluated as truthy** | `app/signup.js` ↔ `SignUp.java` | Backend returns `"success": "false"` / `"true"` as JSON **strings**. In JS, `if (json.success)` evaluates `"false"` as `true`, showing validation errors as success alerts and redirecting to Sign In. Return real JSON booleans and check `json.success === true`. |
| 20 | **Hibernate `Session` leak under 5-second chat polling** | `app/chat.js:52-54` ↔ `LoadChat.java:34` | `LoadChat.java` never closes its Hibernate `Session`. Combined with the app's 5-second polling interval, DB connections exhaust quickly. Close sessions in `try/finally` and consider WebSockets/SSE. |
| 21 | **`SignOut` returns HTTP 200 plain text on errors** | `app/home.js:81-86` ↔ `SignOut.java:44-54` | Backend returns `200 OK` plain text even for `"User not found."` and `"Error signing out."`, so `response.ok` always clears `"user"` locally. Return JSON with proper `4xx`/`5xx` status codes. |
| 22 | **Plaintext passwords & legacy SQL dumps on backend** | `hibernate.cfg.xml`, `SignIn.java`, `UserProfile.java` | `src/java/hibernate.cfg.xml` has been scrubbed to placeholders across git history (rotate any previously used DB password if still active), but backend passwords are still stored/logged unhashed, `user.password` is returned in JSON responses (consumed by `app/aboutme.js`), and legacy `DB & SQL files/*.sql` dumps remain. Hash passwords and omit `password` from response DTOs. |
| 23 | **Unintegrated backend endpoints (`/UserProfile`, `/SendImage`)** | `MacNaChatApp` ↔ `UserProfile.java`, `SendImage.java` | Backend implements profile lookup and chat image uploads, but neither is wired into `app/aboutme.js` or `app/chat.js`. |
