# API Reference

MacNaChat communicates with an external backend configured via `EXPO_PUBLIC_URL` in [`.env`](../.env).

```text
Base URL: ${EXPO_PUBLIC_URL}
Default:  https://chat-api.eer-wsd.com
```

All endpoints live under the `/MacNaChat/` context path provided by [isharax9/MacNaChat-BackEnd](https://github.com/isharax9/MacNaChat-BackEnd) (`MacNaChat.war`) and return JSON (except `SignOut`, which returns plain text, and avatar/chat images, which return image bytes). No authentication headers, cookies, or bearer tokens are sent by the client; user identity is passed via `id` / `userId` / `logged_user_id`.

For full server-side source details, see the [Backend API Reference (`MacNaChat-BackEnd`)](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/docs/api-reference.md).

---

## Endpoints Summary

| Method | Path | Frontend Caller | Backend Servlet (`MacNaChat-BackEnd`) | Purpose |
| --- | --- | --- | --- | --- |
| `POST` | `/MacNaChat/SignIn` | `app/index.js` | [`SignIn.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SignIn.java) | Authenticate with mobile & password |
| `POST` | `/MacNaChat/SignUp` | `app/signup.js` | [`SignUp.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SignUp.java) | Register new user (+ optional avatar) |
| `GET` | `/MacNaChat/LoadHomeData` | `app/home.js` | [`LoadHomeData.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/LoadHomeData.java) | Mark user online & fetch conversation list |
| `GET` | `/MacNaChat/LoadChat` | `app/chat.js` | [`LoadChat.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/LoadChat.java) | Fetch message history & mark incoming unseen as Seen |
| `GET` | `/MacNaChat/SendChat` | `app/chat.js` | [`SendChat.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SendChat.java) | Send a text message (`chat_status_id = 2`) |
| `GET` | `/MacNaChat/SignOut` | `app/home.js` | [`SignOut.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SignOut.java) | Mark user offline (`text/plain` response) |
| `GET` | `/MacNaChat/AvatarImages/{mobile}.png` | `app/home.js`, `app/chat.js` | Static (`web/AvatarImages/`) | Fetch user avatar PNG image |
| `GET` | `/MacNaChat/UserProfile` | *(not yet used)* | [`UserProfile.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/UserProfile.java) | Fetch user object by `userId` |
| `POST` | `/MacNaChat/SendImage` | *(not yet used)* | [`SendImage.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SendImage.java) | Upload chat image to `ChatImages/` |

---

## 1. Sign In

- **Request:** `POST /MacNaChat/SignIn` ([`SignIn.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SignIn.java))
- **Headers:** `Content-Type: application/json`
- **Server Validation:** Sri Lankan mobile regex `^07[01245678]{1}[0-9]{7}$` (`Validations.isMobileNumberValid`) and `password.length() >= 8`.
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
    "message": "Sign In Success",
    "user": {
      "id": 1,
      "first_name": "Ishara",
      "last_name": "Madusanka",
      "mobile": "0771234567",
      "password": "demo-password",
      "registered_date_time": "Oct 15, 2026 9:30:00 AM",
      "user_Status": { "id": 1, "name": "Online" }
    }
  }
  ```
- **Failure Response (`200 OK`):**
  ```json
  {
    "success": false,
    "message": "Invalid Credentials!"
  }
  ```

---

## 2. Sign Up

- **Request:** `POST /MacNaChat/SignUp` ([`SignUp.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SignUp.java))
- **Body:** `multipart/form-data` (`FormData`)
  - `mobile` (string; validated with `^07[01245678]{1}[0-9]{7}$`)
  - `firstName` (string)
  - `lastName` (string)
  - `password` (string; minimum 8 characters)
  - `avatarImage` *(optional file)* — `{ uri, type: "image/png", name: "image.png" }`, saved to `web/AvatarImages/{mobile}.png`
- **Server Behavior:** Creates user with `user_status_id = 2` (Offline) and `Asia/Colombo` timestamp.
- **Success Response (`200 OK`):**
  ```json
  {
    "success": "true",
    "message": "Registration complete"
  }
  ```
  > **Backend Contract Quirk:** `SignUp.java` returns `success` as a **string** (`"true"` / `"false"`) rather than a JSON boolean. Because `"false"` is truthy in JavaScript, `if (json.success)` in `app/signup.js` treats validation failures as success. See [Known Issues](./known-issues-and-recommendations.md).

---

## 3. Load Home Data

- **Request:** `GET /MacNaChat/LoadHomeData?id={user.id}` ([`LoadHomeData.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/LoadHomeData.java))
- **Server Behavior:** Sets the calling user's `user_status_id = 1` (Online), lists all other users, formats timestamps as `"MMM dd hh:mm a"`, and falls back to `"Start this Legendary Chat !!"` (`chat_status_id: 1`) when no messages exist yet.
- **Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Success",
    "user": { "id": 1, "mobile": "0771234567", "...": "..." },
    "jsonChatArray": [
      {
        "other_user_id": 2,
        "other_user_name": "Kasun Perera",
        "other_user_mobile": "0772345678",
        "other_user_status": 1,
        "other_user_avatar_letters": "KP",
        "avatar_image_found": false,
        "message": "Start this Legendary Chat !!",
        "dateTime": "Oct 15 09:30 AM",
        "chat_status_id": 1
      }
    ]
  }
  ```

---

## 4. Load Chat

- **Request:** `GET /MacNaChat/LoadChat?logged_user_id={user.id}&other_user_id={other_user_id}` ([`LoadChat.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/LoadChat.java))
- **Server Behavior:** Returns messages ordered by `date_time ASC` formatted as `"MMM dd, hh:mm a"`, and automatically updates unseen incoming messages (`chat_status_id = 2`) to `Seen` (`1`).
- **Response (`200 OK`):** JSON array (polled every `5000` ms while `/chat` is mounted):
  ```json
  [
    {
      "message": "Hey Ishara! How is MacNa Chat coming along?",
      "datetime": "Oct 15, 10:30 AM",
      "side": "left"
    },
    {
      "message": "Going great! Just restored SDK 51 and built the APK.",
      "datetime": "Oct 15, 10:32 AM",
      "side": "right",
      "status": 1
    }
  ]
  ```

---

## 5. Send Chat

- **Request:** `GET /MacNaChat/SendChat?logged_user_id={user.id}&other_user_id={other_user_id}&message={text}` ([`SendChat.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SendChat.java))
  > Note: `app/chat.js` currently interpolates `getChatText` directly without `encodeURIComponent`.
- **Server Behavior:** Inserts a `Chat` row with `chat_status_id = 2` (Unseen) and current `Asia/Colombo` timestamp.
- **Response (`200 OK`):**
  ```json
  {
    "success": true
  }
  ```

---

## 6. Sign Out

- **Request:** `GET /MacNaChat/SignOut?userId={user.id}` ([`SignOut.java`](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/src/java/controller/SignOut.java))
- **Response (`200 OK`, plain text):** Returns `"User successfully signed out."`, `"User not found."`, or `"Error signing out."` (all with HTTP `200`). `app/home.js` checks `response.ok`, removes `"user"` from `AsyncStorage`, and redirects to `/`.

---

## 7. Avatar Images

- **Request:** `GET /MacNaChat/AvatarImages/{other_user_mobile}.png`
- **Response:** PNG image stream rendered by `<Image source={{ uri }} />` on `/home` and `/chat`.

---

## 8. Backend-Only Endpoints (Not Yet Integrated in App)

The backend exposes additional endpoints not yet called by `MacNaChatApp`:
- **`GET /MacNaChat/UserProfile?userId={id}`** — Returns `{ success, user | message }`.
- **`POST /MacNaChat/SendImage`** (`multipart/form-data`: `logged_user_id`, `chat_id`, `image`) — Saves to `ChatImages/{loggedUserId}_{chatId}.jpeg` and returns `{ image_url }`.
- **`GET /MacNaChat/Test`** — Dev/test servlet (inserts a `Chat_Status("Seen")` row; not for production).

See [Backend API Reference](https://github.com/isharax9/MacNaChat-BackEnd/blob/master/docs/api-reference.md) for full details.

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
