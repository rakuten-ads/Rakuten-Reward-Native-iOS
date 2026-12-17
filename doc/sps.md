# Super Point Screen (SPS)

Super Point Screen (SPS) is an ad-based feature that lets users earn SPS points by viewing and interacting with ads. It is an optional add-on to the main Reward SDK.

<img src="images/lockscreen.png" alt="SPS lock screen ad" width="250">

---

## Prerequisites

- The SPS feature must be **enabled for your application**. Contact the SDK team (DU) before starting integration.
- Requires Reward SDK 7.0.0 or later.

---

## Existing Mission SDK Apps

If your app already uses the Mission SDK and is moving to SaaS, tell the SDK team (DU) which SDK version your app uses now. If it is 7.x or above, we make a change on our side. Your app doesn't need to change.

SaaS keeps its own user consent, so a user who accepted consent in the Mission SDK may be asked again. See [Moving from the Mission SDK to SaaS](user-consent.md#moving-from-the-mission-sdk-to-saas).

To convert existing users to SPS users, raise a request to the SDK team (DU).

More answers about SPS are in the [FAQ](faq.md#sps-super-point-screen).

---

## Installation

SPS requires two additional XCFrameworks — `ScreenSDK` and `ScreenSDKCore` — alongside the main `RakutenRewardNativeSDK`.

### CocoaPods

```ruby
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/rakuten-ads/Rakuten-Reward-Native-iOS.git'

target 'YourApp' do
  pod 'RakutenRewardNativeSDK', '9.0.0'
end
```

---

## Authentication

SPS uses a separate authentication system from the main Reward SDK. You must obtain an SPS-compatible token using the CAT exchange mechanism.

### Required CAT Scopes

If you need information about the required audience and scope configuration for SPS, please contact us for guidance.

### Implementing `SdkTokenProvider`

`SdkTokenProvider` is a class from `ScreenSDKCore`. Import the framework to use it:

```swift
import ScreenSDKCore

class SPSTokenProvider: SdkTokenProvider {
    static let shared = SPSTokenProvider()

    func getSpsCompatToken(completionHandler: @escaping (SpsCompatToken?, Error?) -> Void) {
        // Pass your CAT exchange token here
        let token = SpsCompatToken.CatExchange(tokenValue: "YOUR_EXCHANGE_TOKEN")
        completionHandler(token, nil)
    }
}
```

---

## Initialization

Initialize SPS once at app launch, after initializing the main Reward SDK:

```swift
RakutenMissionSps.shared.initSps(platform: "YOUR_PLATFORM_NAME") {
    SPSTokenProvider.shared
}
```

Contact the SPS team for the correct `platform` name for your application.

---

## Opening the SPS Portal

```swift
RakutenReward.shared.openSpsPortal(rzCookie: yourRzCookie) { result in
    switch result {
    case .success:
        break
    case .failure(let error):
        // Handle SDKError
    }
}
```

`openSpsPortal(rzCookie:)` always needs the user's rz cookie (required from v8.5.0). You can set it once with `RewardConfiguration.rzCookie` and pass that value each time:

```swift
RewardConfiguration.rzCookie = "your_rz_cookie"

RakutenReward.shared.openSpsPortal(rzCookie: RewardConfiguration.rzCookie ?? "") { result in
    // ...
}
```

If you pass a value, the SDK also remembers it.

<img src="images/spshomescreen.png" alt="SPS home screen" width="250"> <img src="images/missionscreen.png" alt="Mission screen" width="250">

### Non-SPS Members

If the logged-in user is not yet an SPS member, a registration screen is displayed before the main portal. The user can register from that screen.

<img src="images/registrationscreen.png" alt="SPS registration screen" width="250">

### SPS Flow

For the full SPS flow, including the registration screen, see the [SPS flow documentation](https://confluence.rakuten-it.com/confluence/x/fC9xoQE).

---

## Claim Point Screen

When the SPS library is present, the standard Reward SDK claim point screen is replaced with an SPS-enhanced version.

<img src="images/claimscreen.png" alt="SPS claim point screen" width="250">

---

## Theme Synchronization

Users can choose between two themes in the SPS Portal settings screen:

<img src="images/modesettingsscreen.png" alt="Theme settings screen" width="250">

| Theme | Description |
|---|---|
| Panda | Okaimono Panda themed UI |
| Simple | Clean, minimal UI |

### Listening for Theme Changes

React to theme changes the user makes inside SPS:

```swift
RakutenMissionSps.shared.didUpdateAppTheme = { theme in
    // Sync theme to your app's settings if desired
}
```

### Setting the Theme from Your App

Push a theme selection to the SDK:

```swift
// Panda theme
RewardConfiguration.setTheme(.panda)

// Simple theme
RewardConfiguration.setTheme(.simple)
```

---

## Optional: AdMob Interstitial Ads

You can optionally show a Google AdMob interstitial ad after a user earns SPS points. This is handled by a separate pod (`RakutenRewardAdMob`) and requires no changes to your SPS integration.

See the [AdMob Integration Guide](admob.md) for setup instructions.
