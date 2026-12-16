# Hike (`com.hikeapp`) — API & Referral Attribution Analysis

Static and runtime analysis of the Hike Android application (`com.hikeapp`, version `1.5.0`, `versionCode 19`) based on `base.apk` (`classes.dex` & `classes2.dex`), OneLink HTTP inspection (`https://hikeapp.onelink.me/J4Qr/8h0if8fc`), and Android emulator testing (`meesho_bot_1`).

---

## 1. Base URLs & Services

| Service | Base URL | Purpose |
| :--- | :--- | :--- |
| **Core App API** | `https://api-ext.hikeapp.com/` | Auth, messaging, groups, contacts, media, stickers, user profiles |
| **Rewards API** | `https://rewards.hikeapp.com` | Missions, streaks, leaderboards, referrals, wallet, redemptions |
| **Web Client** | `https://web.hikeapp.com/` | Web pairing & QR login |
| **Real-Time Messaging** | `https://mqtt.local/` | MQTT broker configuration for real-time delivery |
| **Giphy** | `https://api.giphy.com/` | `v1/gifs/search`, `v1/gifs/trending` |
| **Google Maps / Places** | `https://maps.googleapis.com/` | `/api/place/` |
| **Analytics & Attribution** | Mixpanel, AppsFlyer, Firebase | Telemetry, attribution, Crashlytics, Remote Config |

---

## 2. Discovered REST API Endpoints

### Authentication & Sessions (`api-ext.hikeapp.com`)
* `POST /auth/v1/initiate` — Initiate OTP login (`Lpf0->a`)
* `POST /auth/v1/verify` — Verify OTP (`Lpf0->g`)
* `POST /auth/v1/refresh` — Refresh session token (`Lpf0->i`)
* `POST /auth/v1/logout` — Log out (`Lpf0->b`)
* `GET /auth/v1/web-sessions` / `DELETE /auth/v1/web-sessions` (`Lpf0->h`, `Lpf0->c`)
* `DELETE /auth/v1/web-sessions/{deviceId}` (`Lpf0->m`)
* `POST /auth/v1/qr/scan` (`Lpf0->j`), `/v1/qr-login`

### User & Contacts (`api-ext.hikeapp.com`)
* `GET /auth/v1/user/{userId}/profile` (`Lpf0->d`)
* `PUT /auth/v1/user/{userId}/profile` (`Lpf0->l`)
* `DELETE /auth/v1/user/{userId}/account` (`Lpf0->e`)
* `PUT /auth/v1/user/{userId}/device-config` (`Lpf0->n`)
* `PUT /auth/v1/user/privacy-settings` (`Lpf0->f`)
* `POST /auth/v1/user/profiles/by-phone` (`Lpf0->k`)
* `POST /auth/v1/user/profiles/sync` (`Lpf0->o`)
* `/v1/contacts/sync`, `/v1/users/{targetUserId}/block`

### Messaging, Groups, Rooms & Media (`api-ext.hikeapp.com`)
* **Conversations & Messages:** `/v1/conversations`, `/v1/conversations/{conversationId}`, `/v1/messages/fetch/{conversationId}`, `/v1/message-states/{conversationId}/{messageId}`, `/v1/starred-messages/fetch`
* **Groups:** `/v1/groups`, `/v1/groups/{groupId}`, `/v1/groups/{groupId}/members`, `/v1/groups/{groupId}/members/admin`, `/v1/groups/{groupId}/members/{userId}`, `/v1/groups/{groupId}/members/{userId}/permissions`, `/v1/groups/{groupId}/permissions`, `/v1/groups/{groupId}/invites`, `/v1/groups/{groupId}/{inviteCode}`, `/v1/invites/{inviteCode}/join`, `/v1/groups/{groupId}/leave`
* **Rooms:** `/api/v1/create`, `/api/v1/history`, `/api/v1/rooms/{roomId}`, `/api/v1/{roomId}/add-participant`, `/api/v1/{roomId}/leave`
* **Media, Stickers & Logs:** `/v1/upload/initiate`, `/v1/upload/{sessionId}/complete`, `/v1/{fileId}/download-url`, `/v1/packs`, `/v1/packs/{packId}`, `/v1/packs/{packId}/stickers/{stickerId}`, `/v1/reports`, `/v1/logs/upload`, `api/v1/client-logs`

### Referral & Rewards (`rewards.hikeapp.com` & Core)
* `GET /referral/v1/link?appId=...` — Fetch current user's own referral link (`Lpdc->a`)
* `GET api/v1/referrals` — Referral screen & slabs (`Lesc->k`)
* `GET api/v1/referrals/friends?page=...&size=...` — Referred friends list (`Lesc->c`)
* `GET api/v1/signup-reward` — Signup reward status (`Lesc->h`)
* `POST api/v1/signup-reward/claim` — Claim signup reward (`Lesc->b`, **no body/query params**)
* **Other Rewards Endpoints (`Lesc`):** `api/v1/today`, `api/v1/earn`, `api/v1/missions/missed`, `api/v1/missions/{userMissionId}/claim`, `api/v1/streak/restart`, `api/v1/spin/{campaignId}`, `api/v1/leaderboard`, `api/v1/leaderboard/previous`, `api/v1/leaderboard/prizes`, `api/v1/wallet/transactions`, `api/v1/store`, `api/v1/redemptions`

---

## 3. Request & Response Models (`kotlinx.serialization` + Retrofit)

| Endpoint | Model Class | Fields |
| :--- | :--- | :--- |
| `POST /auth/v1/initiate` (Req) | `AuthInitiateRequest` (`Lnf0;`) | `mobileNumber: String`, `countryCode: String`, `deviceId: String`, `deviceType: String`, `integrity: Li37` (Play Integrity token) |
| `POST /auth/v1/initiate` (Res) | `OtpChallenge` (`Lnwa;`) | `challengeId: String`, `expiresInSeconds: int` |
| `POST /auth/v1/verify` (Req) | `AuthVerifyRequest` (`Lkg0;`) | `challengeId: String`, `otp: String`, `deviceId: String`, `deviceType: String` |
| `POST /auth/v1/verify` (Res) | `AuthSession` (`Lcg0;`) | `accessToken: String`, `refreshToken: String`, `userId: String`, `isNewUser: boolean`, `profile: Lb7g` |
| `GET /referral/v1/link` (Res) | `ReferralLink` (`Lkdc;`) / `RewardsReferralLink` (`Lpxc;`) | `referralCode: String`, `referralUrl: String` |
| `GET api/v1/referrals` (Res) | `ReferralScreenResponse` | `bannerUrl: String`, `slabs: List<ReferralSlab>` (`minCount`, `maxCount`, `coinsPerReferral`, `current`) |
| `GET api/v1/referrals/friends` (Res) | `ReferredFriendsResponse` | `content: List<ReferredFriend>` (`userId`, `name`, `joinedAt`, `coinsEarned`), `hasNext`, `page`, `size`, `totalElements` |
| `GET/POST api/v1/signup-reward(/claim)` | `SignupRewardResponse` | `status: String`, `rewardAmount: int`, `claimedAt: String` |

> **Key Finding:** None of `/auth/v1/initiate`, `/auth/v1/verify`, or `api/v1/signup-reward/claim` accept a `referralCode` parameter.

---

## 4. Referral & AppsFlyer Attribution Architecture

Disassembly of `classes.dex` and `classes2.dex` shows the exact client-side attribution lifecycle:

1. **Deep-Link Parsing (`Lq20->onDeepLinking` in `classes.dex`):**
   * Extracts `deep_link_value`, `af_sub1`, `deep_link_sub1`, `isDeferred`, `link`, and `timestamp` into `Ll3c(a, b, c, d, e)` (with a SHA-256 hash).
2. **Client-Side Validation (`Lha0->a` in `classes2.dex`):**
   * Trims `deep_link_value` (empty → `MISSING_DEEP_LINK_VALUE`).
   * If `deep_link_value == "refer_friend"`, reads `deep_link_sub1` with fallback to `af_sub1`, validates non-empty alphanumeric (`Character.isLetterOrDigit`), and emits `Lea0` (or `MISSING_REFERRAL_CODE` / `INVALID_REFERRAL_CODE`).
   * Also supports `"campaign"` → `Lba0`; otherwise `UNKNOWN_DEEP_LINK_VALUE`.
3. **Local Persistence & Expiry (`Lla0->b`, `Lla0->a`, `AttributionPreferencesSnapshot` / `Lma0;`):**
   * Persists `pendingReferralCode`, `pendingReferralReceivedAtMs`, and `pendingReferralIsDeferred` in DataStore (`Loa0` / `Leo3`).
   * `Lla0->c` enforces a **30-day TTL** (`0x9a7ec800` ms = `2,592,000,000` ms), and `Lla0->a` clears expired/consumed entries.
   * `Lma0` is not read outside `Lla0->a` and `Lla0->b`.
4. **Identity Linkage (`Ls20;` / `AppsFlyerAttributionBootstrap` in `classes.dex`):**
   * `Ls20->b`: Reads `userId` (`Lkz.e`) from `AppPreferences` and calls `AppsFlyerLib.getInstance().setCustomerUserId(userId)`.
   * `Ls20->a`: Logs `"af_complete_registration"` via `AppsFlyerLib.getInstance().logEvent(...)`.

---

## 5. OneLink & Emulator Test Results

### HTTP Redirect Check (`https://hikeapp.onelink.me/J4Qr/8h0if8fc`)
* Returns `301` to:
  ```text
  market://details?id=com.hikeapp&referrer=af_tranid%3DMTQzMjQwNzk1ODI5ODk3MDU4NzU%3D%26pid%3DUser_invite
  ```
* `af_tranid` (`MTQzMjQwNzk1ODI5ODk3MDU4NzU=`, Base64 → `14324079582989705875`) is an AppsFlyer transaction ID; the underlying `deep_link_sub1` / `referralCode` is stored server-side on AppsFlyer.

### Android Emulator Test (`meesho_bot_1`, Android 12 `google_apis` x86_64 + `arm64-v8a` translation)
* Installed full split APK bundle (`base.apk`, `split_config.arm64_v8a.apk`, `split_config.xhdpi.apk`).
* **Pre-install browser click → install → launch** produced **Non-organic** attribution in `/data/data/com.hikeapp/shared_prefs/appsflyer-data.xml`:
  * `af_status`: `"Non-organic"`
  * `media_source`: `"User_invite"`
  * `shortlink`: `"8h0if8fc"`
  * `match_type`: `"probabilistic"`
  * `af_sub1`: `null`
  * `ddl_sent`: `true` (no `AttributionPreferencesSnapshot` file created)
* **Play Integrity:** `hikeanalytics` logged `integrity_prepare_failed (-9): Standard Integrity API error: Binding to the service in the Play Store has failed` because `meesho_bot_1` uses a `google_apis` image without Google Play Store.

---

## 6. Summary of Blockers for Python / Non-Play-Store Automation

1. **OneLink Payload:** Shortened OneLink `8h0if8fc` does not expose `deep_link_sub1` in public HTTP redirects; retrieving it without the Android SDK + Play Install Referrer requires authorized AppsFlyer OneLink API v2 credentials (`GET https://onelink.appsflyer.com/api/v2.0/shortlinks/J4Qr/8h0if8fc`).
2. **Play Integrity & OTP:** `POST /auth/v1/initiate` requires a Google Play Integrity token (`integrity`), and `POST /auth/v1/verify` requires an SMS OTP.
3. **Server-Side Attribution:** Referral credit is linked server-side via AppsFlyer (`setCustomerUserId` + `af_complete_registration`), not via a request parameter in Hike's REST auth/claim endpoints.
