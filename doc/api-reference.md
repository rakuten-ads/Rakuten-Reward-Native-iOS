# API Reference (Swift)

For the Objective-C API, see [Objective-C Guide](objective-c.md).

---

## Handling results and errors

### How errors are reported

Each API group under [RakutenReward](#rakutenreward) has `… errors` sections that list what its methods return when something goes wrong. Completion handlers run on the main thread.

Methods that report `Result<_, Error>` can fail with the SDK types in [Error Reference](#error-reference) as well as two system types:

- `URLError` for network failures, such as no internet connection (`.notConnectedToInternet`) or no data received for 60 seconds (`.timedOut`). This is the system default. If you provide your own `customURLSession`, its configuration applies.
- `DecodingError` when the server's response is not in the expected format.

Match the error with `as?`, for example `error as? RakutenReward.SDKError`.

Before most calls, the SDK may fetch a new token and refresh the session automatically. If that refresh fails, the call returns `SDKError.sessionNotInitialized`, not the underlying network or server error.

### What each API returns

| API | Completion receives | Failure type |
|---|---|---|
| `startSession(...)` | `Result<SDKUser, RewardSDKSessionError>` | `RewardSDKSessionError` |
| `openLoginPage(_:)` | `LoginPageCompletion` | None. Reported as a value. |
| `logout(completion:)` | No value | None |
| `logAction(actionCode:completionHandler:)` | `Result<Void, Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError`. See [`logAction` errors](#logaction-errors) |
| `getMissionListWithProgress(completion:)` | `Result<[Mission], Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError` |
| `getMissionLiteList(completion:)` | `Result<[MissionLite], Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError` |
| `getMissionDetails(actionCode:completion:)` | `Result<Mission, Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError` |
| `getUnclaimedMission(completion:)` | `Result<[UnclaimedItem], Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError` |
| `claim(...)` / `UnclaimedItem.claim(completion:)` | `PointClaimScreenEvent` | Reported as an event |
| `getPointHistory(completion:)` | `Result<PointHistory, Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError` |
| `loadMemberInfoRank(_:)` | `Result<MemberPointRank, Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError` |
| `getLSPointHistory(...)` | `Result<LinkShareItemPointHistory, Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError` |
| `getLSProcessingPoint(...)` | `Result<LinkShareProcessingPoint, Error>` | `SDKError`, `RPGRequestError`, `URLError`, `DecodingError` |
| `openPortal(completionHandler:)`, `openSpsPortal(...)` | `Result<Void, SDKError>` | `SDKError` |
| `requestForConsent(completion:)`, `showConsentBanner(completion:)` | `RakutenRewardConsentStatus` | None. Reported as a value. |
| `RewardJS.setupWebView(...completion:)` | `Result<Void, RewardJSError>` | `RewardJSError` |

An empty list or history is a success, not an error. The SDK does not automatically retry failed requests. See [Retry](#retry).

### Retry

The SDK does not automatically retry failed calls or replay them later. If a call fails, your app decides whether to call it again.

One exception: with RakutenAuth, `getMissionListWithProgress`, `getMissionLiteList`, `getUnclaimedMission` and `getMissionDetails` refresh the token and try once more when the server rejects the token.

---

## RakutenReward

The main entry point for all SDK operations. Access via `RakutenReward.shared`.

### Initialization

| Method | Description |
|---|---|
| `initSdk(appCode:tokenType:tokenProvider:)` | Initialize with a `MissionTokenProvider` (v9 recommended) |
| `initSdkThirdParty(appCode:)` | Initialize for RakutenAuth (SDK-provided login) |
| `startSession(appCode:tokenType:tokenProvider:completion:)` | Start a session with a `MissionTokenProvider` |
| `startSession(appCode:completion:)` | Start a session for RakutenAuth (SDK-provided login) |
| `startSession(appCode:accessToken:tokenType:completion:)` | *(Deprecated)* Start session by passing a token directly |

#### `startSession` errors

Applies to all `startSession` overloads. The failure type is `RewardSDKSessionError`.

| Condition | Error returned |
|---|---|
| App code is invalid | `RewardSDKSessionError.appcodeInvalid` |
| User has not accepted the Reward terms | `RewardSDKSessionError.userNotConsent` |
| Any other failure: server rejects the request, server error, unexpected response, no internet, timeout, or the token provider can't supply a token | `RewardSDKSessionError.userNotFound(error)`. `error` holds the cause: `RPGRequestError.badRequest`, `.tokenExpire` or `.serverError`, `URLError`, `DecodingError`, or an SDK error when the token provider can't supply a token. With RakutenAuth, this includes a user who is not logged in. |

After `.userNotConsent`, call `requestForConsent(completion:)` to show the consent screen. With RakutenAuth, call `isLogin()` before `startSession` to check that the user is logged in.

`initSdk(appCode:tokenType:tokenProvider:)` and `initSdkThirdParty(appCode:)` do not report errors. Problems with a session show up when you call `startSession` or the next API.

---

### Authentication

| Method | Description |
|---|---|
| `openLoginPage(_:)` | Present the SDK-provided login page (RakutenAuth only) |
| `isLogin()` | Returns `true` if the user is logged in and the token is valid (RakutenAuth only) |
| `logout(completion:)` | Log out and clear the session |

#### `openLoginPage` errors

The completion receives a [`LoginPageCompletion`](#loginpagecompletion) value.

| Condition | Value returned |
|---|---|
| The login page can't be shown (no screen to present on) | `.failToShowLoginPage` |
| User closes the login page | `.dismissByUser` |
| Login succeeded | `.logInCompleted` (then call `startSession`) |

`logout(completion:)` and `isLogin()` do not report errors.

---

### Mission APIs

| Method | Description |
|---|---|
| `logAction(actionCode:completionHandler:)` | Record a user action toward a mission |
| `getMissionListWithProgress(completion:)` | Fetch missions with user progress and cap status |
| `getMissionLiteList(completion:)` | Fetch missions without progress (lightweight) |
| `getMissionDetails(actionCode:completion:)` | Fetch details for a single mission |
| `getUnclaimedMission(completion:)` | Fetch achievements awaiting point claim |
| `claim(unclaimedItem:completion:)` | Show the claim UI for an unclaimed achievement |
| `claim(unclaimedItem:enableIchibaCallback:completion:)` | Claim with Ichiba deeplink support |
| `missionList` | Synchronous cache of the last-fetched mission list |

#### `logAction` errors

The completion receives `Result<Void, Error>`. `.success` means the action was recorded. If it completed a mission, the SDK has already called `didUpdateUnclaimedAchievement` before the completion runs.

| Condition | Error returned |
|---|---|
| No session, no app code, or the session could not be started or refreshed with a new token | `SDKError.sessionNotInitialized` |
| User has not accepted the Reward terms | `SDKError.sdkStatusUserNotConsent` |
| Reward is turned off (`RewardConfiguration.isUserOptingOut` is `true`) | `SDKError.featureDisabledByUser` |
| Action code is empty or whitespace only | `RPGRequestError.badRequest` |
| The server rejected this action code earlier (the same code is blocked for 1 hour) | `RPGRequestError.badRequest` |
| Mission already capped | `SDKError.missionReachedCap` |
| Server rejects the request as invalid | `RPGRequestError.badRequest` (the same code is then blocked for 1 hour) |
| Server rejects the access token | `RPGRequestError.tokenExpire` |
| Server requires the user's consent | `RPGRequestError.unavailableForLegalReasons` |
| Server error | `RPGRequestError.serverError` |

`didUpdateUnclaimedAchievement` can be called for the same action that returns `SDKError.missionReachedCap`.

#### `getMissionListWithProgress`, `getMissionLiteList`, `getUnclaimedMission` errors

| Condition | Error returned |
|---|---|
| SDK not started, or the session could not be started or refreshed with a new token | `SDKError.sessionNotInitialized` |
| User has not accepted the Reward terms | `SDKError.sdkStatusUserNotConsent` |
| Reward is turned off (`RewardConfiguration.isUserOptingOut` is `true`) | `SDKError.featureDisabledByUser` |
| Server rejects the request as invalid | `RPGRequestError.badRequest` |
| Server rejects the access token | `RPGRequestError.tokenExpire` |
| Server requires the user's consent | `RPGRequestError.unavailableForLegalReasons` |
| Server error | `RPGRequestError.serverError` |

An empty list is a success (`.success([])`), not an error.

#### `getMissionDetails` errors

| Condition | Error returned |
|---|---|
| SDK not started, or the session could not be started or refreshed with a new token | `SDKError.sessionNotInitialized` |
| User has not accepted the Reward terms | `SDKError.sdkStatusUserNotConsent` |
| SDK is not online (for example, the session failed or was never started, the user logged out, the user turned Reward off while the app was running, or the access token was rejected earlier) | `SDKError.sdkStatusNotOnline` |
| Reward is turned off (`RewardConfiguration.isUserOptingOut` is `true`) while the SDK is online | `SDKError.featureDisabledByUser` |
| Server rejects the request as invalid (for example, an unknown action code) | `RPGRequestError.badRequest` |
| Server rejects the access token | `RPGRequestError.tokenExpire` |
| Server requires the user's consent | `RPGRequestError.unavailableForLegalReasons` |
| Server error | `RPGRequestError.serverError` |

#### `claim` errors

Applies to `claim(unclaimedItem:completion:)`, `claim(unclaimedItem:enableIchibaCallback:completion:)` and `UnclaimedItem.claim(completion:)`.

Results are reported through [`PointClaimScreenEvent`](#pointclaimscreenevent). When the claim screen is shown, `.willPresent` is the first event. The first five rows below are reported without `.willPresent`. After `.didFailToClaim`, a `.didDismiss` can follow when the screen closes.

| Condition | Event returned |
|---|---|
| SDK not started (no app code) | `.didFailToShow(error: SDKError.sessionNotInitialized)` |
| The session could not be started or refreshed with a new token | `.didFailToShow(error: SDKError.sessionNotInitialized)`. With `enableIchibaCallback`: `.didFailToShow(error: SDKError.sdkStatusNotOnline)`. |
| User has not accepted the Reward terms | The consent screen is shown. If the user declines or consent fails: `.didFailToShow(error: SDKError.sdkStatusUserNotConsent)`. If the user accepts, the claim continues. With `enableIchibaCallback`, it continues without the Ichiba callbacks (no `.didTriggerIchibaDeeplink`). |
| SPS service is under maintenance | `.didFailToClaim(error: SDKError.onMaintenanceMode)` |
| User did not finish SPS registration | `.didFailToClaim(error: SDKError.spsRegisterUserDidNotFinish)`. With `enableIchibaCallback`: no event is delivered. |
| Server rejects the request as invalid | `.didFailToClaim(error: RPGRequestError.badRequest)` |
| Server rejects the access token | `.didFailToClaim(error: RPGRequestError.tokenExpire)` |
| Server requires the user's consent | `.didFailToClaim(error: RPGRequestError.unavailableForLegalReasons)` |
| Server error | `.didFailToClaim(error: RPGRequestError.serverError)` |

---

### Points and member data

| Method / Property | Description |
|---|---|
| `user` | The current `SDKUser` object (may be `nil` if offline) |
| `loadMemberInfoRank(_:)` | Reload member points and rank from the server |
| `getPointHistory(completion:)` | Fetch 3-month point history |
| `getLSPointHistory(requestData:offset:limit:completion:)` | Fetch Link Share item point history |
| `getLSProcessingPoint(requestData:completion:)` | Fetch Link Share processing point total |

#### `getPointHistory` errors

| Condition | Error returned |
|---|---|
| SDK not started, or the session could not be started or refreshed with a new token | `SDKError.sessionNotInitialized` |
| User has not accepted the Reward terms | `SDKError.sdkStatusUserNotConsent` |
| Reward is turned off (`RewardConfiguration.isUserOptingOut` is `true`) | `SDKError.featureDisabledByUser` |
| Server rejects the request as invalid | `RPGRequestError.badRequest` |
| Server rejects the access token | `RPGRequestError.tokenExpire` |
| Server requires the user's consent | `RPGRequestError.unavailableForLegalReasons` |
| Server error | `RPGRequestError.serverError` |

An empty history is a success (`.success`), not an error.

#### `loadMemberInfoRank` errors

This method does not check consent or whether Reward is turned off. The request is always sent to the server.

| Condition | Error returned |
|---|---|
| SDK not started, or the session could not be started or refreshed with a new token | `SDKError.sessionNotInitialized` |
| Server rejects the request as invalid | `RPGRequestError.badRequest` |
| Server rejects the access token | `RPGRequestError.tokenExpire` |
| User has not accepted the Reward terms (reported by the server) | `RPGRequestError.unavailableForLegalReasons` |
| Server error | `RPGRequestError.serverError` |

#### `getLSPointHistory`, `getLSProcessingPoint` errors

These methods do not check consent. The request is always sent to the server.

| Condition | Error returned |
|---|---|
| SDK not started, or the session could not be started or refreshed with a new token | `SDKError.sessionNotInitialized` |
| Reward is turned off (`RewardConfiguration.isUserOptingOut` is `true`) | `SDKError.featureDisabledByUser` |
| Server rejects the request as invalid | `RPGRequestError.badRequest` |
| Server rejects the access token | `RPGRequestError.tokenExpire` |
| User has not accepted the Reward terms (reported by the server) | `RPGRequestError.unavailableForLegalReasons` |
| Server error | `RPGRequestError.serverError` |

---

### Portals

| Method | Description |
|---|---|
| `openPortal(completionHandler:)` | Open the SDK Portal |
| `openSpsPortal(rzCookie:completionHandler:)` | Open the SPS Portal (v8.5.0+) |
| `openSpsPortal(rzCookie:deeplink:completionHandler:)` | Open the SPS Portal at a specific destination via deeplink |
| `openSupportPage(_:)` | Open a help/legal page in the mini browser |

#### `openPortal` errors

| Condition | Error returned |
|---|---|
| SDK not started, or the session could not be started or refreshed with a new token | `SDKError.sessionNotInitialized` |
| User has not accepted the Reward terms | The consent screen is shown. If the user declines or consent fails: `SDKError.sdkStatusUserNotConsent`. If the user accepts, the portal opens. |
| Reward is turned off (`RewardConfiguration.isUserOptingOut` is `true`) | `SDKError.featureDisabledByUser` |
| The portal is already open as the top screen | `SDKError.unexpectedError(message:)` |
| No screen to present on | The completion is not called |

Success is reported as soon as the portal is shown, not when it is closed.

#### `openSpsPortal` errors

Applies to both `openSpsPortal` overloads.

| Condition | Error returned |
|---|---|
| SDK not started, or the session could not be started or refreshed with a new token | `SDKError.sessionNotInitialized` |
| User has not accepted the Reward terms | The consent screen is shown. If the user declines or consent fails: `SDKError.sdkStatusUserNotConsent`. If the user accepts, the portal opens. |
| Reward is turned off (`RewardConfiguration.isUserOptingOut` is `true`) | `SDKError.featureDisabledByUser` |
| SPS is not enabled for this user | `SDKError.spsFeatureIsDisabled` |
| SPS service is under maintenance | `SDKError.onMaintenanceMode` |
| SPS registration request failed | `SDKError.spsRegisterUserError` |
| User did not finish SPS registration | `SDKError.spsRegisterUserDidNotFinish` |
| The portal can't be shown (already open, or no screen to present on) | `SDKError.unexpectedError(message:)` |

---

### User Consent

| Method | Description |
|---|---|
| `requestForConsent(completion:)` | Request user consent (shows dialog if not yet provided) |
| `showConsentBanner(completion:)` | Show consent notification banner |

#### `requestForConsent`, `showConsentBanner` errors

These methods report a [`RakutenRewardConsentStatus`](#rakutenrewardconsentstatus) value, not an error.

| Condition | Value returned |
|---|---|
| Consent is already given (SDK is online), or the user accepts | `.consentProvided` |
| User declines or closes the consent screen | `.consentNotProvided` |
| The acceptance could not be recorded | `.consentFailed` |
| Accepted, but restarting the session failed | `.consentProvidedRestartSessionFailed` |
| A consent banner is already showing (`showConsentBanner` only) | `.consentUIAlreadyPresented` |
| No screen to present on | The completion is not called |
| The SDK status is neither online nor "user has not consented" (`showConsentBanner` only, for example before the session starts or after logout) | The completion is not called |
| The user closes the banner, or it closes by itself (`showConsentBanner` only) | The completion is not called |

`requestForConsent` shows the consent screen even when the SDK is not online.

---

## Callbacks and Properties

### Callbacks

Set these on `RakutenReward.shared` to be told about changes. Set them before you start the session so you do not miss early updates. Unless the table says otherwise, the thread is not guaranteed, so dispatch to the main thread before you update your UI.

| Property | Type | When it fires | Thread |
|---|---|---|---|
| `didUpdateUser` | `((SDKUser?) -> Void)?` | Whenever `user` changes: a session starts, the user data is refreshed, a `logAction` updates it, or the user is cleared on logout (the value is then `nil`). It can fire several times for one action, so rely on the value and not on the number of calls. | Not guaranteed |
| `didUpdateStatus` | `((RakutenRewardStatus) -> Void)?` | Whenever `status` is set. It can fire with the same value. | Not guaranteed |
| `didUpdateUnclaimedAchievement` | `((UnclaimedItem) -> Void)?` | A mission is achieved after `logAction`. It fires before the `logAction` completion. | Typically a background thread |
| `didUpdateIsPortalPresentedStatus` | `((Bool) -> Void)?` | The SDK portal is shown (`true`) or hidden (`false`). | Not guaranteed |
| `didPresentConsentUI` | `(() -> Void)?` | The consent screen appears. | Main thread |
| `didDismissConsentUI` | `(() -> Void)?` | The consent screen is dismissed. | Main thread |
| `RakutenReward.userUpdatedNotification` | `Notification.Name` | Posted with `NotificationCenter` at the same time as `didUpdateUser`. | Not guaranteed |

```swift
RakutenReward.shared.didUpdateUnclaimedAchievement = { item in
    // Typically not called on the main thread.
    DispatchQueue.main.async {
        print("Mission achieved: \(item.name)")
    }
}
```

### Properties

| Property | Description |
|---|---|
| `status` | Current `RakutenRewardStatus` |
| `appCode` | Application code (read-only after init) |
| `accessToken` | Current access token (read-only) |
| `tokenType` | Token type (`.rid`, `.rakutenAuth`) |
| `region` | SDK region (`.japan`) |
| `environment` | `.staging` or `.production` |
| `blocklistURLs` | URLs the SDK will not access |
| `customURLSession` | Override the SDK's URLSession |

---

## RewardJS

Entry point for the JavaScript Extension feature. Access via `RewardJS.shared`. See [JavaScript Extension](js-extension.md) for full setup instructions.

| Method | Description |
|---|---|
| `setupWebView(appcode:domain:webview:)` | Configures a `WKWebView` for the JS extension. `async throws`. Must be called before loading web content. |
| `setupWebView(appcode:domain:webview:completion:)` | Completion-based version of the above. Calls back on the main thread. |

---

## RewardConfiguration

Global SDK configuration. All properties are static.

| Property / Method | Description |
|---|---|
| `isUserOptingOut` | `true` = user has opted out; all SDK functions are disabled |
| `isUserSettingUIEnabled` | `true` = notification UI is enabled |
| `isDebug` | `true` = verbose debug logging |
| `rzCookie` | Rz cookie value |
| `rpCookie` | Rp cookie value |
| `raCookie` | Ra cookie value (v5.1.0+) |
| `isPortalPresent` | `true` if the portal is currently displayed (read-only) |
| `isMissionEventFeatureEnabled` | Enable/disable Event Analytics feature |
| `isMissionFeaturedEnabled` | Enable/disable Mission Featured section |
| `isIchibaApp` | Set `true` for Rakuten Ichiba applications |
| `isUsingSDKPortal` | Set `true` if your app uses the SDK Portal |
| `getTheme()` | Returns the current `AppTheme` |
| `setTheme(_:)` | Set theme (`.panda` or `.simple`) |
| `setCustomDomain(_:)` | Override API domain (staging only) |
| `setCustomPath(_:)` | Override API path (staging only) |
| `setAppLanguage(_:)` | Force a UI language (`"ja"`, `"en"`, `"ko"`, `"zh-hans"`, `"zh-hant"`, or `""` for device default) |

---

## MissionTokenProvider Protocol

```swift
public protocol MissionTokenProvider {
    func getAccessToken() async throws -> String
}
```

Implement this protocol to provide tokens for RID authentication. See [Authentication](authentication.md) for implementation guidance.

---

## SDKUser

Accessed via `RakutenReward.shared.user`.

| Property / Method | Description |
|---|---|
| `signIn` | `true` if the user is signed in |
| `point` | Reward SDK points balance |
| `unclaimedMissionCount` | Number of unclaimed achievements |
| `getName()` | User's display name |
| `currentPointRank()` | Returns `MemberPointRank` with member points and rank |

---

## Enumerations

### RakutenRewardStatus

| Case | Description |
|---|---|
| `.online` | SDK ready; user data up to date |
| `.offline` | SDK not initialized or initialization failed |
| `.appcodeInvalid` | Wrong application code |
| `.tokenExpired` | Token expired (RakutenAuth: re-login required) |
| `.userNotConsent` | User has not accepted the terms of service |

### RakutenRewardConsentStatus

| Case | Description |
|---|---|
| `.consentProvided` | Consent has been given |
| `.consentNotProvided` | Consent has not been given |
| `.consentUIAlreadyPresented` | Consent UI is already on screen |
| `.consentFailed` | API error during consent check |
| `.consentProvidedRestartSessionFailed` | Consent given but session restart failed |

### TokenType

| Case | Description |
|---|---|
| `.rid` | Rakuten ID SDK token |
| `.rakutenAuth` | SDK-provided login token |

### RakutenRewardRegion

| Case | Description |
|---|---|
| `.japan` | Japan |

### SDKEnvironment

| Case | Description |
|---|---|
| `.production` | Production (default) |
| `.staging` | Staging (internal use only) |

### LoginPageCompletion

| Case | Description |
|---|---|
| `.logInCompleted` | User successfully logged in |
| `.dismissByUser` | User dismissed the login page |
| `.failToShowLoginPage` | Could not present the login UI |

### SupportPage

| Case | Description |
|---|---|
| `.help` | Reward SDK help page |
| `.termsCondition` | Reward terms and conditions |
| `.privacyPolicy` | Reward privacy policy |
| `.spsTermsCondition` | SPS terms and conditions |
| `.spsPrivacyPolicy` | SPS privacy policy |

### PointClaimScreenEvent

| Case | Description |
|---|---|
| `.willPresent` | Claim screen is about to appear |
| `.didFailToShow(error:)` | Could not show the claim screen |
| `.didDismiss` | Claim screen was dismissed (any reason) |
| `.didSelfDismiss` | Claim screen auto-dismissed |
| `.didDismissByUser` | User manually dismissed the claim screen |
| `.didFailToClaim(error:)` | Point claim request failed |
| `.didClaimSuccessfully(item:)` | Points were claimed successfully |
| `.didTriggerIchibaDeeplink(url:)` | Ichiba deeplink was triggered |

---

## Data Models

### Mission

| Property | Type | Description |
|---|---|---|
| `name` | `String` | Mission name |
| `actionCode` | `String` | Action key |
| `iconurl` | `String` | Mission icon URL |
| `instruction` | `String` | Instructions for the user |
| `condition` | `String` | Achievement cap description |
| `notificationtype` | `NotificationType` | `NONE`, `BANNER`, `MODAL`, `CUSTOM`, `BANNER_50`, `BANNER_250` |
| `point` | `Int` | Points awarded |
| `enddatestr` | `String` | End date string |
| `till` | `String` | Days remaining |
| `additional` | `String?` | Additional message |
| `reachedCap` | `Bool` | Whether the achievement cap has been reached |
| `times` | `Int` | Required number of actions |
| `progress` | `Int` | Current action count |
| `unclaimed` | `Int` | Number of unclaimed achievements |
| `achieveddatestr` | `String?` | Achievement date string |
| `getAchievedDate()` | `Date?` | Achievement date as `Date` |

### MissionLite

A lightweight version of `Mission` without `progress` and `reachedCap`. Shares all other properties.

### UnclaimedItem

| Property | Type | Description |
|---|---|---|
| `name` | `String` | Mission name |
| `iconurl` | `String` | Mission icon URL |
| `instruction` | `String` | Mission instruction |
| `actionCode` | `String` | Mission action code |
| `notificationtype` | `NotificationType` | Notification type |
| `point` | `Int` | Total points to claim |
| `pointsPerClaim` | `Int` | Points per individual claim |
| `unclaimedTimes` | `Int` | Number of unclaimed achievements |
| `achieveddatestr` | `String` | Achievement date string |
| `getAchievedDate()` | `Date?` | Achievement date as `Date` (format: `yyyy/MM/dd`) |

### MemberPointRank

| Property | Type | Description |
|---|---|---|
| `memberPoints` | `Int` | User's total Rakuten member points |
| `memberRank` | `String` | User's Rakuten member rank |

### PointHistory / PointRecord

`PointHistory` wraps a list of `PointRecord` objects:

| `PointRecord` property | Description |
|---|---|
| `point` | Points earned |
| `month` | Month string (`yyyyMM`) |

### RewardRedeemRequest

Used with Link Share APIs:

| Property | Type | Description |
|---|---|---|
| `tenantId` | `String` | Tenant ID |
| `appName` | `String` | Application name |

### LinkShareItemPointHistory

| Property | Description |
|---|---|
| `total` | Total records |
| `offset` | Pagination offset |
| `limit` | Pagination limit |
| `history` | `[LinkShareItemPoint]` |

### LinkShareItemPoint

| Property | Description |
|---|---|
| `point` | Point value |
| `isPointGranted` | Whether points have been granted |
| `advertiserName` | Advertiser name |
| `grantDate` | Date the points are granted, or will be granted (`yyyy-MM-dd`) |
| `transactionDate` | Transaction date (`yyyy-MM-dd`) |
| `orderId` | Order ID |
| `advertiserId` | Advertiser ID |

### LinkShareProcessingPoint

| Property | Description |
|---|---|
| `count` | Total processing points |

---

## Error Reference

### RewardJSError

Thrown by `RewardJS.setupWebView`. See [JavaScript Extension](js-extension.md) for usage.

| Case | Description |
|---|---|
| `invalidAppcode` | The app code is empty or structurally invalid |
| `failToGetTimeInterval` | Could not generate a cookie expiry date |
| `failToCreateCookie(String)` | Cookie creation failed; the associated value is the cookie name |
| `unknown` | An unexpected error occurred |

### RewardSDKSessionError

The failure type of `startSession`.

| Case | Description |
|---|---|
| `userNotFound(Error)` | The session could not start. The associated error holds the cause: `RPGRequestError`, `URLError`, `DecodingError`, or an SDK error when your token provider couldn't supply a token. |
| `appcodeInvalid` | The app code is invalid |
| `userNotConsent` | The user has not accepted the Reward terms. Call `requestForConsent(completion:)` |

### RPGRequestError

Returned by network/API calls.

| Case | Description |
|---|---|
| `tokenExpire` | The server rejected the access token |
| `serverError` | The server reported an error |
| `badRequest` | The server rejected the request as invalid. For `logAction`, it is also returned for an empty action code and for a code rejected earlier |
| `unavailableForLegalReasons` | The server requires the user's consent |

### SDKError

`RakutenReward.SDKError`. Returned by most SDK feature APIs.

| Case | Description |
|---|---|
| `sessionNotInitialized` | The SDK has not been started, or the session could not be started or refreshed with a new token |
| `sdkStatusUserNotConsent` | The user has not accepted the Reward terms |
| `featureDisabledByUser` | Reward is turned off (`RewardConfiguration.isUserOptingOut` is `true`) |
| `sdkStatusNotOnline` | The SDK is not online |
| `missionReachedCap` | The mission has reached its cap |
| `unexpectedError(message:)` | The portal could not be shown, for example because it is already open |
| `spsFeatureIsDisabled` | SPS is not enabled for this user |
| `onMaintenanceMode` | The SPS service is under maintenance |
| `spsRegisterUserError` | The SPS registration request failed |
| `spsRegisterUserDidNotFinish` | The user left SPS registration unfinished |

### URLError and DecodingError

These are system types, not SDK types. They can arrive from any method that talks to the server.

| Type | Description |
|---|---|
| `URLError` | A network failure. `.notConnectedToInternet` means there is no connection. `.timedOut` means no data was received for 60 seconds (the system default). If you provide your own `customURLSession`, its configuration applies |
| `DecodingError` | The server's response was not in the expected format |
