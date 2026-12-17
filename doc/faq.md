# FAQ

Answers to common questions about the Rakuten Reward SDK. For setup steps, see the guides in the [README](../README.md#documentation).

## Questions

**Getting started and authentication**
- [Which API should I use to start the SDK session?](#which-api-should-i-use-to-start-the-sdk-session)
- [What is RakutenAuth login for?](#what-is-rakutenauth-login-for)
- [Is there a `startSession` for SPS?](#is-there-a-startsession-for-sps)
- [Why does the SDK use two token providers?](#why-does-the-sdk-use-two-token-providers)

**Moving from the Mission SDK to SaaS**
- [My app already uses the Mission SDK. What do I need to do to move to SaaS?](#my-app-already-uses-the-mission-sdk-what-do-i-need-to-do-to-move-to-saas)
- [I already handle Mission user consent. Do I need to do anything for SaaS consent?](#i-already-handle-mission-user-consent-do-i-need-to-do-anything-for-saas-consent)

**Missions**
- [How can I implement the custom notification UI?](#how-can-i-implement-the-custom-notification-ui)
- [How do I claim a mission after it is achieved?](#how-do-i-claim-a-mission-after-it-is-achieved)

**SPS (Super Point Screen)**
- [Who do I contact to enable SPS?](#who-do-i-contact-to-enable-sps)
- [Can you convert my existing users to SPS users?](#can-you-convert-my-existing-users-to-sps-users)
- [Can I turn an SPS user back into a normal user?](#can-i-turn-an-sps-user-back-into-a-normal-user)
- [Does the SPS onboarding screen show every time?](#does-the-sps-onboarding-screen-show-every-time)
- [Does the SDK support landscape mode?](#does-the-sdk-support-landscape-mode)

**Testing**
- [Can I access the staging environment for development and testing?](#can-i-access-the-staging-environment-for-development-and-testing)
- [Can I test SPS registration in staging?](#can-i-test-sps-registration-in-staging)
- [Can I test the SaaS SDK with `checkProxy`?](#can-i-test-the-saas-sdk-with-checkproxy)

---

## Getting started and authentication

### Which API should I use to start the SDK session?

It depends on how your users log in.

**Rakuten ID SDK (RID):** call `initSdk(appCode:tokenType:tokenProvider:)` once at launch with your `MissionTokenProvider`. The SDK starts the session and refreshes the token for you, so you don't call `startSession`.

```swift
RakutenReward.shared.initSdk(
    appCode: "YOUR_APP_CODE",
    tokenType: .rid,
    tokenProvider: RIDTokenProvider.shared
)
```

**SDK-provided login (RakutenAuth):** call `initSdkThirdParty(appCode:)` once at launch, then show the login page with `openLoginPage(_:)`. After the user logs in, the SDK manages the session.

```swift
RakutenReward.shared.initSdkThirdParty(appCode: "YOUR_APP_CODE")
```

The manual `startSession` APIs are still available if you need to start the session yourself, for example early during app launch. See [Authentication & Initialization](authentication.md).

### What is RakutenAuth login for?

RakutenAuth is for apps that don't use a Rakuten login SDK (RID or RAE), for example apps outside Rakuten. The SDK provides its own login page. If your app already uses a Rakuten login SDK, you don't need RakutenAuth.

### Is there a `startSession` for SPS?

No. There is no `startSession` just for SPS. Use the current `startSession` when you need it.

### Why does the SDK use two token providers?

The Rakuten Reward SDK started with missions only. SPS content was added later and is served by a separate backend system, so SPS has its own authentication. You provide a `MissionTokenProvider` for missions and an `SdkTokenProvider` for SPS. The SPS provider returns an exchange token. See [Authentication](sps.md#authentication) in the SPS guide.

---

## Moving from the Mission SDK to SaaS

### My app already uses the Mission SDK. What do I need to do to move to SaaS?

Tell the SDK team (DU) which SDK version your app uses now. If it is 7.x or above, we make a change on our side. Your app doesn't need to change.

### I already handle Mission user consent. Do I need to do anything for SaaS consent?

No change to your code. SaaS keeps its own consent record, separate from the Mission SDK's. A user who accepted consent in the Mission SDK may be asked to accept again when your app moves to SaaS. The SDK reports this the same way: the status becomes `.userNotConsent`, and you handle it with `requestForConsent` as before. See [User Consent](user-consent.md).

---

## Missions

### How can I implement the custom notification UI?

Use `didUpdateUnclaimedAchievement`. The SDK calls it when a mission is achieved after `logAction`. For example, if Mission A needs 3 actions, the callback fires after the third successful call.

```swift
RakutenReward.shared.logAction(actionCode: "Example") { result in
    // ...
}
```

Check the notification type, then show your own UI:

```swift
RakutenReward.shared.didUpdateUnclaimedAchievement = { unclaimedItem in
    guard unclaimedItem.notificationType == .CUSTOM,    // Mission asks for a custom notification
          RewardConfiguration.isUserSettingUIEnabled,   // User has not turned notifications off
          !RewardConfiguration.isPortalPresent else {   // Not supported while the portal is open
        return
    }

    DispatchQueue.main.async {
        // Show your custom UI here. This callback is not guaranteed to run on the main thread.
    }
}
```

### How do I claim a mission after it is achieved?

When a mission is achieved, `didUpdateUnclaimedAchievement` gives you the `UnclaimedItem`. Pass it to `claim(unclaimedItem:completion:)` to show the claim screen:

```swift
RakutenReward.shared.didUpdateUnclaimedAchievement = { unclaimedItem in
    DispatchQueue.main.async {
        RakutenReward.shared.claim(unclaimedItem: unclaimedItem) { event in
            // Handle the PointClaimScreenEvent
        }
    }
}
```

See [Missions & Point Claiming](missions.md) and the [API Reference](api-reference.md#claim-errors) for the events you can receive.

---

## SPS (Super Point Screen)

### Who do I contact to enable SPS?

Contact the SDK team (DU).

### Can you convert my existing users to SPS users?

Yes. Raise a request to the SDK team (DU) to convert normal users to SPS users.

### Can I turn an SPS user back into a normal user?

No. Once a user is registered for SPS, they can't be changed back to a non-SPS user.

### Does the SPS onboarding screen show every time?

No. The first time a user opens the SPS portal after installing the app, the SDK shows an onboarding screen. It is shown once per install. If the user reinstalls the app, it appears again. The app can't change this.

### Does the SDK support landscape mode?

SPS screens are portrait only. The Mission portal follows your app's supported orientations.

---

## Testing

### Can I access the staging environment for development and testing?

By default, no. We don't provide a staging environment for developers.

### Can I test SPS registration in staging?

Yes, it is possible. Contact the SDK team (DU) for the details.

### Can I test the SaaS SDK with `checkProxy`?

Not for SPS. The SPS staging environment doesn't work with `checkProxy`. Mission features aren't affected.
