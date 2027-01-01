# API Reference

MacNaChat communicates with an external backend configured via `EXPO_PUBLIC_URL` in [`.env`](../.env).

```text
Base URL: ${EXPO_PUBLIC_URL}
Default:  https://chat-api.eer-wsd.com
```

All endpoints live under the `/MacNaChat/` path prefix and return JSON (except avatar images, which return PNG bytes). No authentication headers, cookies, or bearer tokens are sent by the client; user identity is passed via `id` / `userId` / `logged_user_id`.

---

## Endpoints Summary

| Method | Path | Caller | Purpose |
| --- | --- | --- | --- |
| `POST` | `/MacNaChat/SignIn` | `app/index.js` | Authenticate with mobile & password |
| `POST` | `/MacNaChat/SignUp` | `app/signup.js` | Register new user (+ optional avatar) |
| `GET` | `/MacNaChat/LoadHomeData` | `app/home.js` | Fetch conversation list for user |
| `GET` | `/MacNaChat/LoadChat` | `app/chat.js` | Fetch message history between two users |
| `GET` | `/MacNaChat/SendChat` | `app/chat.js` | Send a text message |
| `GET` | `/MacNaChat/SignOut` | `app/home.js` | Mark user offline / sign out |
| `GET` | `/MacNaChat/AvatarImages/{mobile}.png` | `app/home.js`, `app/chat.js` | Fetch user avatar PNG image |

---

## 1. Sign In

- **Request:** `POST /MacNaChat/SignIn`
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  {
    "mobile": "0771234567",
    "password": "demo-password"
  }
  ```
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Welcome back!",
    "user": {
      "id": 1,
      "first_name": "Ishara",
      "last_name": "Madusanka",
      "mobile": "0771234567",
      "password": "demo-password",
      "registered_date_time": "2026-10-15 09:30:00",
      "user_status_id": 1
    }
  }
  ```
- **Failure Response (`200 OK`):**
  ```json
  {
    "success": false,
    "message": "Invalid credentials"
  }
  ```

---

## 2. Sign Up

- **Request:** `POST /MacNaChat/SignUp`
- **Body:** `multipart/form-data` (`FormData`)
  - `mobile` (string)
  - `firstName` (string)
  - `lastName` (string)
  - `password` (string)
  - `avatarImage` *(optional file)* — `{ uri, type: "image/png", name: "image.png" }`
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Account created successfully!"
  }
  ```
- **Failure Response (`200 OK`):**
  ```json
  {
    "success": false,
    "message": "Mobile number already registered"
  }
  ```

---

## 3. Load Home Data

- **Request:** `GET /MacNaChat/LoadHomeData?id={user.id}`
- **Response (`200 OK`):**
  ```json
  {
    "success": true,
    "jsonChatArray": [
      {
        "other_user_id": 2,
        "other_user_name": "Kasun Perera",
        "other_user_mobile": "0772345678",
        "other_user_status": 1,
        "other_user_avatar_letters": "KP",
        "avatar_image_found": true,
        "message": "Did you push the latest Expo build?",
        "dateTime": "10:42 AM",
        "chat_status_id": 1
      }
    ]
  }
  ```

---

## 4. Load Chat

- **Request:** `GET /MacNaChat/LoadChat?logged_user_id={user.id}&other_user_id={other_user_id}`
- **Response (`200 OK`):** JSON array (polled every `5000` ms while `/chat` is mounted):
  ```json
  [
    {
      "message": "Hey Ishara! How is MacNa Chat coming along?",
      "datetime": "10:30 AM",
      "side": "left",
      "status": 1
    },
    {
      "message": "Going great! Just restored SDK 51 and built the APK.",
      "datetime": "10:32 AM",
      "side": "right",
      "status": 1
    }
  ]
  ```

---

## 5. Send Chat

- **Request:** `GET /MacNaChat/SendChat?logged_user_id={user.id}&other_user_id={other_user_id}&message={text}`
  > Note: `app/chat.js` currently interpolates `getChatText` directly without `encodeURIComponent`.
- **Response (`200 OK`):**
  ```json
  {
    "success": true
  }
  ```

---

## 6. Sign Out

- **Request:** `GET /MacNaChat/SignOut?userId={user.id}`
- **Response:** Any `2xx` HTTP response (`response.ok`) triggers removal of `"user"` from `AsyncStorage` and redirect to `/`.

---

## 7. Avatar Images

- **Request:** `GET /MacNaChat/AvatarImages/{other_user_mobile}.png`
- **Response:** PNG image stream rendered by `<Image source={{ uri }} />` on `/home` and `/chat`.

---

## Status Codes & Field Legends

| Field | Value | Meaning in App UI |
| --- | --- | --- |
| `other_user_status` | `1` | **Online** — blue pill (`#0099ff`) on Home; `"Online"` in Chat header |
| `other_user_status` | any other value (e.g. `2`) | **Offline** — gray pill (`gray`) on Home; `"Offline"` in Chat header |
| `chat_status_id` (Home) | `1` | Read/seen — regular preview text + blue double check (`check-double`, `#0066ff`) |
| `chat_status_id` (Home) | `!= 1` (e.g. `2`) | Unread/unseen — bold preview (`SourceCodePro-Bold`) + grey single check (`check`, `grey`) |
| `side` (Chat) | `"right"` | Outgoing message bubble (`#e6f7ff`, right-aligned, shows status tick) |
| `side` (Chat) | any other value (e.g. `"left"`) | Incoming message bubble (`#fff`, left-aligned, no status tick) |
| `status` (Chat) | `1` | Seen — blue double check (`#0066ff`) |
| `status` (Chat) | `!= 1` (e.g. `2`) | Sent/unseen — gray single check (`gray`) |
| `avatar_image_found` | `true` (Home) / `"true"` (Chat) | Loads PNG from `/MacNaChat/AvatarImages/{other_user_mobile}.png` |
| `avatar_image_found` | `false` / `"false"` | Falls back to `other_user_avatar_letters` initials |
