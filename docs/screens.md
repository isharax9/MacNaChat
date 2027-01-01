# Screens Reference

Detailed breakdown of all five application screens in `app/`. All screenshots were captured on a **Samsung Galaxy S26 Ultra (`SM_S948B`, Android 17)** running against a local mock API.

---

## 1. Sign In (`/`)

- **Source:** [`app/index.js`](../app/index.js)
- **Component:** `index()` (default export)

<img src="./screenshots/01-sign-in.png" alt="Sign In screen" width="280" />

### State & Hooks
- `getmobile`, `getpassword`: Form input strings.
- `showPassword`: Boolean toggling `secureTextEntry` and icon (`eye-outline` / `eye-off-outline`).
- `focusedInput`: `'mobile' | 'password' | null` — switches border highlight to `#007bff` (width `2`).
- `useFonts`: Loads `SourceCodePro-Bold`, `PressStart2P-Regular`, and `SourceCodePro-VariableFont_wght`. Returns `null` until loaded/errored.
- `useEffect` (auto-login): Reads `AsyncStorage.getItem('user')`; if present, calls `router.replace('/home')`.
- `useEffect` (splash): Calls `SplashScreen.hideAsync()` once fonts finish loading.

### Interactions & API Calls
- **SIGN IN button (`Pressable`):** Sends `POST ${EXPO_PUBLIC_URL}/MacNaChat/SignIn` with JSON body `{ mobile, password }`.
  - On `json.success === true`: saves `json.user` to both `"userId"` and `"user"` in `AsyncStorage`, shows `Alert.alert("Success", "Hi <first_name> <last_name>, <message>")`, and calls `router.replace("/home")`.
  - On `json.success === false`: shows `Alert.alert("Error", json.message)`.
  - On non-2xx HTTP response: shows `Alert.alert("Error", "Failed to sign in")`.
  - On fetch exception: shows `Alert.alert("Error", "Network error occurred")`.
- **Sign Up link:** Calls `router.replace("/signup")`.

---

## 2. Sign Up (`/signup`)

- **Source:** [`app/signup.js`](../app/signup.js)
- **Components:** `signup()` (default export) and helper `ProfileImage({ uri })`.

<img src="./screenshots/02-sign-up.png" alt="Sign Up screen" width="280" />

### State & Hooks
- `getFirstName`, `getLastName`, `getMobile`, `getPassword`: Registration form strings.
- `getImage`: URI string of the chosen avatar image (optional).
- `showPassword`: Boolean toggling password visibility.
- `focusedInput`: Highlights focused input border (`#007bff`).
- `useFonts` & `SplashScreen.hideAsync()`: Same font set and splash behavior as Sign In.

### Interactions & API Calls
- **Select a Profile Image:** Calls `ImagePicker.launchImageLibraryAsync({ mediaTypes: ImagePicker.MediaTypeOptions.Images, allowsEditing: true, aspect: [1, 1], quality: 1 })`. Displays the 200×200 preview (`ProfileImage`) with `"Profile Image Uploaded"` caption when selected.
- **SIGN UP YOUR ACCOUNT button:** Constructs a `FormData` payload with `mobile`, `firstName`, `lastName`, `password`, and (if `getImage != null`) `avatarImage` (`{ uri, type: "image/png", name: "image.png" }`).
  - Sends `POST ${EXPO_PUBLIC_URL}/MacNaChat/SignUp`.
  - On `json.success === true`: shows `Alert.alert("Success", json.message)` and calls `router.replace("/")`.
  - On `json.success === false`: shows `Alert.alert("Error", json.message)`.
  - On non-2xx response: `Alert.alert("Error", "Failed to register")`.
  - On fetch error: `Alert.alert("Error", "Network error occurred")`.
- **Sign In link:** Calls `router.replace("/")`.

---

## 3. Home — Chat List (`/home`)

- **Source:** [`app/home.js`](../app/home.js)
- **Component:** `Home()` (default export)

| Chat List | Dropdown Menu Open |
| :---: | :---: |
| <img src="./screenshots/03-home-chat-list.png" alt="Home chat list" width="260" /> | <img src="./screenshots/04-home-menu.png" alt="Home menu open" width="260" /> |

### State & Hooks
- `getChatArray`: Array of conversation summaries displayed in `FlashList` (`estimatedItemSize={200}`).
- `refreshing`: Boolean controlling `RefreshControl` pull-to-refresh spinner.
- `showMenu`: Boolean toggling the floating three-dot (`ellipsis-vertical`) dropdown menu (`About Me`, `Logout`).
- `isMounted` (`useRef`): Guards state updates and navigation calls after unmount.
- `fetchData` (`useCallback`): Reads `"user"` from `AsyncStorage`, validates `user.id` (redirects to `/` if missing), and fetches `GET ${EXPO_PUBLIC_URL}/MacNaChat/LoadHomeData?id=${user.id}`. Updates `getChatArray` when `json.success` is truthy.
- `useFonts`: Same font set as Sign In; renders a centered `ActivityIndicator` until loaded.

### Row Rendering & Visual Indicators
- **Avatar:** Renders `<Image source={{ uri: ${EXPO_PUBLIC_URL}/MacNaChat/AvatarImages/${item.other_user_mobile}.png }} />` when `item.avatar_image_found` is truthy, otherwise circular initials (`item.other_user_avatar_letters`).
- **Presence badge:** Positioned pill over the bottom of the avatar — `"online"` (`#0099ff`) when `other_user_status === 1`, otherwise `"offline"` (`gray`).
- **Message preview:** Single-line truncated text (`numberOfLines={1}`). Uses bold `SourceCodePro-Bold` (`styles.unreadMessage`) when `item.chat_status_id !== 1`.
- **Read receipt icon (`FontAwesome6`):**
  - `item.chat_status_id === 1`: `check-double` in `#0066ff` (read/seen).
  - `item.chat_status_id !== 1`: `check` in `grey` (sent/unread).
- **Row tap:** Navigates with `router.push({ pathname: "/chat", params: item })`.

### Dropdown Menu Actions
- **About Me:** Calls `router.push("/aboutme")`.
- **Logout:** Shows confirmation `Alert.alert("Sign Out", "Are you sure you want to sign out?", ...)`. On confirm, calls `GET ${EXPO_PUBLIC_URL}/MacNaChat/SignOut?userId=${user.id}`; if `response.ok`, removes `"user"` from `AsyncStorage` and calls `router.replace("/")`.

---

## 4. Chat (`/chat`)

- **Source:** [`app/chat.js`](../app/chat.js)
- **Component:** `ChatScreen()` (default export)

<img src="./screenshots/05-chat-screen.png" alt="Chat screen" width="280" />

### State, Params & Hooks
- `item = useLocalSearchParams()`: Receives the serialized conversation object from `/home`.
- `getChatArray`: Array of messages rendered in `FlashList` (`estimatedItemSize={200}`).
- `getChatText`: Controlled value of the message composer `TextInput`.
- `useFonts`: Loads `SourceCodePro-Bold`, `PressStart2P-Regular`, `SourceCodePro-Light`, and `SourceCodePro-Regular`.
- `useEffect` (polling): Fetches `GET ${EXPO_PUBLIC_URL}/MacNaChat/LoadChat?logged_user_id=${user.id}&other_user_id=${item.other_user_id}` immediately on mount and repeats every **5,000 ms** via `setInterval` (cleared on unmount).

### UI Layout
- **Background:** `LinearGradient` (`["#f0f0f0", "#e0e0e0"]`).
- **Header:** Circular avatar (`item.avatar_image_found == "true"` loads PNG from `/MacNaChat/AvatarImages/${item.other_user_mobile}.png`, else renders `item.other_user_avatar_letters`), `item.other_user_name`, and `"Online"` / `"Offline"` (`item.other_user_status == 1`).
- **Message bubbles:**
  - Outgoing (`item.side == "right"`): Light blue `#e6f7ff`, right-aligned, shows timestamp + `FontAwesome6` tick (`check-double` `#0066ff` when `item.status == 1`, `check` `gray` when `item.status != 1`).
  - Incoming (`item.side != "right"`): White `#fff`, left-aligned, shows message text and timestamp.
- **Composer:** Rounded `TextInput` (`placeholder="Type a message..."`) + circular blue send button (`paper-plane` icon).

### Interactions & Error Handling
- **Send button:** If `!getChatText.trim()`, shows `Alert.alert("Error", "Please enter a message")`. Otherwise sends `GET ${EXPO_PUBLIC_URL}/MacNaChat/SendChat?logged_user_id=${user.id}&other_user_id=${item.other_user_id}&message=${getChatText}`. Clears `getChatText` when `json.success` is truthy (the sent message appears on the next 5-second poll). Network/HTTP failures are logged via `console.log`.

---

## 5. About Me (`/aboutme`)

- **Source:** [`app/aboutme.js`](../app/aboutme.js)
- **Component:** `UserProfileScreen()` (default export)

<img src="./screenshots/06-about-me.png" alt="About Me screen" width="280" />

### State & Hooks
- `userData`: Parsed JSON object from `AsyncStorage.getItem("user")`.
- `loading`: Displays `ActivityIndicator` (`#3498db`) while reading storage.
- `error`: Displays red error text (`"No user data found in AsyncStorage"` or `"Failed to fetch user data from AsyncStorage"`) if reading fails.

### Displayed Fields
- **First Name:** `userData.first_name`
- **Last Name:** `userData.last_name`
- **Password:** `userData.password` *(displayed in plaintext — see [Known Issues](./known-issues-and-recommendations.md))*
- **Mobile:** `userData.mobile`
- **Registered On:** `userData.registered_date_time`
- **Status:** Hardcoded string `"Online"`

*(No network requests are made by this screen.)*
