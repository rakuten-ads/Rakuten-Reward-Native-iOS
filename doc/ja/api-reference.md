# API リファレンス（Swift）

Objective-C の API については [Objective-C ガイド](../objective-c.md) を参照してください。

---

## 結果とエラーの扱い

### エラーの通知方法

[RakutenReward](#rakutenreward) の各 API グループには、メソッドが失敗したときに何が返されるかを示す「…のエラー」セクションがあります。完了ハンドラーはメインスレッドで実行されます。

`Result<_, Error>` を返すメソッドは、[エラーリファレンス](#エラーリファレンス)の SDK の型に加えて、次の 2 つのシステム型で失敗する場合があります。

- `URLError`：インターネットに接続されていない場合（`.notConnectedToInternet`）や、60 秒以内に応答がない場合（`.timedOut`）などのネットワーク障害です。デフォルトではシステムの 60 秒のタイムアウト（60 秒間データを受信しない場合）が適用されます。独自の `customURLSession` を指定した場合は、その設定が適用されます。
- `DecodingError`：サーバーのレスポンスが想定された形式ではない場合です。

エラーの型は `as?` で判別します。例：`error as? RakutenReward.SDKError`

ほとんどの呼び出しの前に、SDK は新しいトークンを取得してセッションを自動的に更新することがあります。この更新に失敗した場合、呼び出しは元のネットワークエラーやサーバーエラーではなく `SDKError.sessionNotInitialized` を返します。

### 各 API が返すもの

| API | 完了ハンドラーが受け取るもの | 失敗の型 |
|---|---|---|
| `startSession(...)` | `Result<SDKUser, RewardSDKSessionError>` | `RewardSDKSessionError` |
| `openLoginPage(_:)` | `LoginPageCompletion` | なし。値として通知されます。 |
| `logout(completion:)` | 値なし | なし |
| `logAction(actionCode:completionHandler:)` | `Result<Void, Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError`。[`logAction` のエラー](#logaction-のエラー)を参照 |
| `getMissionListWithProgress(completion:)` | `Result<[Mission], Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError` |
| `getMissionLiteList(completion:)` | `Result<[MissionLite], Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError` |
| `getMissionDetails(actionCode:completion:)` | `Result<Mission, Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError` |
| `getUnclaimedMission(completion:)` | `Result<[UnclaimedItem], Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError` |
| `claim(...)` / `UnclaimedItem.claim(completion:)` | `PointClaimScreenEvent` | イベントとして通知されます |
| `getPointHistory(completion:)` | `Result<PointHistory, Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError` |
| `loadMemberInfoRank(_:)` | `Result<MemberPointRank, Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError` |
| `getLSPointHistory(...)` | `Result<LinkShareItemPointHistory, Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError` |
| `getLSProcessingPoint(...)` | `Result<LinkShareProcessingPoint, Error>` | `SDKError`、`RPGRequestError`、`URLError`、`DecodingError` |
| `openPortal(completionHandler:)`、`openSpsPortal(...)` | `Result<Void, SDKError>` | `SDKError` |
| `requestForConsent(completion:)`、`showConsentBanner(completion:)` | `RakutenRewardConsentStatus` | なし。値として通知されます。 |
| `RewardJS.setupWebView(...completion:)` | `Result<Void, RewardJSError>` | `RewardJSError` |

空のリストや履歴は、エラーではなく成功です。SDK は失敗したリクエストを自動的にリトライしません。[リトライ](#リトライ)を参照してください。

### リトライ

SDK は失敗した呼び出しを自動的にリトライしたり、後から再実行したりしません。呼び出しが失敗した場合、再度呼び出すかどうかはアプリ側で判断してください。

例外として、RakutenAuth では、`getMissionListWithProgress`、`getMissionLiteList`、`getUnclaimedMission`、`getMissionDetails` は、サーバーがトークンを拒否した場合にトークンを更新して 1 回だけやり直します。

---

## RakutenReward

すべての SDK 操作のメインエントリーポイントです。`RakutenReward.shared` 経由でアクセスします。

### 初期化

| メソッド | 説明 |
|---|---|
| `initSdk(appCode:tokenType:tokenProvider:)` | `MissionTokenProvider` で初期化（v9 推奨） |
| `initSdkThirdParty(appCode:)` | RakutenAuth（SDK 提供ログイン）向けに初期化 |
| `startSession(appCode:tokenType:tokenProvider:completion:)` | `MissionTokenProvider` でセッションを開始 |
| `startSession(appCode:completion:)` | RakutenAuth（SDK 提供ログイン）向けにセッションを開始 |
| `startSession(appCode:accessToken:tokenType:completion:)` | *（非推奨）* トークンを直接渡してセッションを開始 |

#### `startSession` のエラー

すべての `startSession` オーバーロードに適用されます。失敗の型は `RewardSDKSessionError` です。

| 条件 | 返されるエラー |
|---|---|
| アプリコードが無効 | `RewardSDKSessionError.appcodeInvalid` |
| ユーザーがリワードの利用規約に同意していない | `RewardSDKSessionError.userNotConsent` |
| その他の失敗：サーバーがリクエストを拒否、サーバーエラー、予期しないレスポンス、インターネット未接続、タイムアウト、またはトークンプロバイダーがトークンを提供できない | `RewardSDKSessionError.userNotFound(error)`。`error` に原因が入ります：`RPGRequestError.badRequest`、`.tokenExpire` または `.serverError`、`URLError`、`DecodingError`、またはトークンプロバイダーがトークンを提供できない場合の SDK エラー。RakutenAuth では、ユーザーがログインしていない場合も含まれます |

`.userNotConsent` の後は、`requestForConsent(completion:)` を呼び出して同意画面を表示してください。RakutenAuth では、`startSession` の前に `isLogin()` を呼び出して、ユーザーがログインしているか確認してください。

`initSdk(appCode:tokenType:tokenProvider:)` と `initSdkThirdParty(appCode:)` はエラーを通知しません。セッションの問題は、`startSession` または次の API の呼び出し時に通知されます。

---

### 認証

| メソッド | 説明 |
|---|---|
| `openLoginPage(_:)` | SDK 提供のログインページを表示（RakutenAuth のみ） |
| `isLogin()` | ユーザーがログイン済みかつトークンが有効な場合 `true` を返す（RakutenAuth のみ） |
| `logout(completion:)` | ログアウトしてセッションをクリアする |

#### `openLoginPage` のエラー

完了ハンドラーは [`LoginPageCompletion`](#loginpagecompletion) の値を受け取ります。

| 条件 | 返される値 |
|---|---|
| ログインページを表示できない（表示先の画面がない） | `.failToShowLoginPage` |
| ユーザーがログインページを閉じた | `.dismissByUser` |
| ログインに成功した | `.logInCompleted`（その後 `startSession` を呼び出してください） |

`logout(completion:)` と `isLogin()` はエラーを通知しません。

---

### ミッション API

| メソッド | 説明 |
|---|---|
| `logAction(actionCode:completionHandler:)` | ミッションに向けたユーザーアクションを記録する |
| `getMissionListWithProgress(completion:)` | 進捗・上限状況を含むミッションを取得する |
| `getMissionLiteList(completion:)` | 進捗なしの軽量ミッションを取得する |
| `getMissionDetails(actionCode:completion:)` | 特定ミッションの詳細を取得する |
| `getUnclaimedMission(completion:)` | クレイム待ちの達成済みミッションを取得する |
| `claim(unclaimedItem:completion:)` | 未クレイムのミッション達成に対してクレイム UI を表示する |
| `claim(unclaimedItem:enableIchibaCallback:completion:)` | 楽天市場ディープリンクサポート付きでクレイムする |
| `missionList` | 最後に取得したミッションリストの同期キャッシュ |

#### `logAction` のエラー

完了ハンドラーは `Result<Void, Error>` を受け取ります。`.success` はアクションが記録されたことを意味します。ミッションが達成された場合、完了ハンドラーが実行される前に SDK が `didUpdateUnclaimedAchievement` を呼び出し済みです。

| 条件 | 返されるエラー |
|---|---|
| セッションがない、アプリコードがない、または新しいトークンでセッションを開始・更新できなかった | `SDKError.sessionNotInitialized` |
| ユーザーがリワードの利用規約に同意していない | `SDKError.sdkStatusUserNotConsent` |
| リワードがオフになっている（`RewardConfiguration.isUserOptingOut` が `true`） | `SDKError.featureDisabledByUser` |
| アクションコードが空、または空白のみ | `RPGRequestError.badRequest` |
| このアクションコードが以前サーバーに拒否された（同じコードは 1 時間ブロックされます） | `RPGRequestError.badRequest` |
| ミッションが上限に達している | `SDKError.missionReachedCap` |
| サーバーがリクエストを不正として拒否 | `RPGRequestError.badRequest`（同じコードは 1 時間ブロックされます） |
| サーバーがアクセストークンを拒否 | `RPGRequestError.tokenExpire` |
| サーバーがユーザーの同意を必要としている | `RPGRequestError.unavailableForLegalReasons` |
| サーバーエラー | `RPGRequestError.serverError` |

`SDKError.missionReachedCap` が返されるアクションでも、`didUpdateUnclaimedAchievement` が呼び出される場合があります。

#### `getMissionListWithProgress`、`getMissionLiteList`、`getUnclaimedMission` のエラー

| 条件 | 返されるエラー |
|---|---|
| SDK が開始されていない、または新しいトークンでセッションを開始・更新できなかった | `SDKError.sessionNotInitialized` |
| ユーザーがリワードの利用規約に同意していない | `SDKError.sdkStatusUserNotConsent` |
| リワードがオフになっている（`RewardConfiguration.isUserOptingOut` が `true`） | `SDKError.featureDisabledByUser` |
| サーバーがリクエストを不正として拒否 | `RPGRequestError.badRequest` |
| サーバーがアクセストークンを拒否 | `RPGRequestError.tokenExpire` |
| サーバーがユーザーの同意を必要としている | `RPGRequestError.unavailableForLegalReasons` |
| サーバーエラー | `RPGRequestError.serverError` |

空のリストはエラーではなく成功（`.success([])`）です。

#### `getMissionDetails` のエラー

| 条件 | 返されるエラー |
|---|---|
| SDK が開始されていない、または新しいトークンでセッションを開始・更新できなかった | `SDKError.sessionNotInitialized` |
| ユーザーがリワードの利用規約に同意していない | `SDKError.sdkStatusUserNotConsent` |
| SDK がオンラインではない（例：セッションが失敗した、または開始されていない、ユーザーがログアウトした、アプリの実行中にユーザーがリワードをオフにした、以前アクセストークンが拒否された） | `SDKError.sdkStatusNotOnline` |
| SDK がオンラインの状態で、リワードがオフになっている（`RewardConfiguration.isUserOptingOut` が `true`） | `SDKError.featureDisabledByUser` |
| サーバーがリクエストを不正として拒否（例：不明なアクションコード） | `RPGRequestError.badRequest` |
| サーバーがアクセストークンを拒否 | `RPGRequestError.tokenExpire` |
| サーバーがユーザーの同意を必要としている | `RPGRequestError.unavailableForLegalReasons` |
| サーバーエラー | `RPGRequestError.serverError` |

#### `claim` のエラー

`claim(unclaimedItem:completion:)`、`claim(unclaimedItem:enableIchibaCallback:completion:)`、`UnclaimedItem.claim(completion:)` に適用されます。

結果は [`PointClaimScreenEvent`](#pointclaimscreenevent) で通知されます。クレイム画面が表示される場合、最初のイベントは `.willPresent` です。以下の表の最初の 5 行は `.willPresent` なしで通知されます。`.didFailToClaim` の後、画面が閉じる時に `.didDismiss` が続く場合があります。

| 条件 | 返されるイベント |
|---|---|
| SDK が開始されていない（アプリコードがない） | `.didFailToShow(error: SDKError.sessionNotInitialized)` |
| 新しいトークンでセッションを開始・更新できなかった | `.didFailToShow(error: SDKError.sessionNotInitialized)`。`enableIchibaCallback` 使用時：`.didFailToShow(error: SDKError.sdkStatusNotOnline)` |
| ユーザーがリワードの利用規約に同意していない | 同意画面が表示されます。ユーザーが拒否した場合、または同意に失敗した場合：`.didFailToShow(error: SDKError.sdkStatusUserNotConsent)`。ユーザーが同意した場合は、クレイムが続行されます。`enableIchibaCallback` 使用時は、楽天市場のコールバックなしで続行されます（`.didTriggerIchibaDeeplink` は届きません）。 |
| SPS サービスがメンテナンス中 | `.didFailToClaim(error: SDKError.onMaintenanceMode)` |
| ユーザーが SPS 登録を完了していない | `.didFailToClaim(error: SDKError.spsRegisterUserDidNotFinish)`。`enableIchibaCallback` 使用時：イベントは通知されません |
| サーバーがリクエストを不正として拒否 | `.didFailToClaim(error: RPGRequestError.badRequest)` |
| サーバーがアクセストークンを拒否 | `.didFailToClaim(error: RPGRequestError.tokenExpire)` |
| サーバーがユーザーの同意を必要としている | `.didFailToClaim(error: RPGRequestError.unavailableForLegalReasons)` |
| サーバーエラー | `.didFailToClaim(error: RPGRequestError.serverError)` |

---

### ポイントと会員データ

| メソッド / プロパティ | 説明 |
|---|---|
| `user` | 現在の `SDKUser` オブジェクト（オフライン時は `nil` の場合あり） |
| `loadMemberInfoRank(_:)` | サーバーから会員ポイントとランクを再取得する |
| `getPointHistory(completion:)` | 3ヶ月分のポイント履歴を取得する |
| `getLSPointHistory(requestData:offset:limit:completion:)` | Link Share アイテムのポイント履歴を取得する |
| `getLSProcessingPoint(requestData:completion:)` | Link Share の処理中ポイント合計を取得する |

#### `getPointHistory` のエラー

| 条件 | 返されるエラー |
|---|---|
| SDK が開始されていない、または新しいトークンでセッションを開始・更新できなかった | `SDKError.sessionNotInitialized` |
| ユーザーがリワードの利用規約に同意していない | `SDKError.sdkStatusUserNotConsent` |
| リワードがオフになっている（`RewardConfiguration.isUserOptingOut` が `true`） | `SDKError.featureDisabledByUser` |
| サーバーがリクエストを不正として拒否 | `RPGRequestError.badRequest` |
| サーバーがアクセストークンを拒否 | `RPGRequestError.tokenExpire` |
| サーバーがユーザーの同意を必要としている | `RPGRequestError.unavailableForLegalReasons` |
| サーバーエラー | `RPGRequestError.serverError` |

空の履歴はエラーではなく成功（`.success`）です。

#### `loadMemberInfoRank` のエラー

このメソッドは、同意の有無やリワードがオフかどうかを確認しません。リクエストは常にサーバーへ送信されます。

| 条件 | 返されるエラー |
|---|---|
| SDK が開始されていない、または新しいトークンでセッションを開始・更新できなかった | `SDKError.sessionNotInitialized` |
| サーバーがリクエストを不正として拒否 | `RPGRequestError.badRequest` |
| サーバーがアクセストークンを拒否 | `RPGRequestError.tokenExpire` |
| ユーザーがリワードの利用規約に同意していない（サーバーからの通知） | `RPGRequestError.unavailableForLegalReasons` |
| サーバーエラー | `RPGRequestError.serverError` |

#### `getLSPointHistory`、`getLSProcessingPoint` のエラー

これらのメソッドは同意の有無を確認しません。リクエストは常にサーバーへ送信されます。

| 条件 | 返されるエラー |
|---|---|
| SDK が開始されていない、または新しいトークンでセッションを開始・更新できなかった | `SDKError.sessionNotInitialized` |
| リワードがオフになっている（`RewardConfiguration.isUserOptingOut` が `true`） | `SDKError.featureDisabledByUser` |
| サーバーがリクエストを不正として拒否 | `RPGRequestError.badRequest` |
| サーバーがアクセストークンを拒否 | `RPGRequestError.tokenExpire` |
| ユーザーがリワードの利用規約に同意していない（サーバーからの通知） | `RPGRequestError.unavailableForLegalReasons` |
| サーバーエラー | `RPGRequestError.serverError` |

---

### ポータル

| メソッド | 説明 |
|---|---|
| `openPortal(completionHandler:)` | SDK ポータルを開く |
| `openSpsPortal(rzCookie:completionHandler:)` | SPS ポータルを開く（v8.5.0 以降） |
| `openSpsPortal(rzCookie:deeplink:completionHandler:)` | ディープリンクで特定の画面を指定して SPS ポータルを開く |
| `openSupportPage(_:)` | ヘルプ・法的ページをミニブラウザで開く |

#### `openPortal` のエラー

| 条件 | 返されるエラー |
|---|---|
| SDK が開始されていない、または新しいトークンでセッションを開始・更新できなかった | `SDKError.sessionNotInitialized` |
| ユーザーがリワードの利用規約に同意していない | 同意画面が表示されます。ユーザーが拒否した場合、または同意に失敗した場合：`SDKError.sdkStatusUserNotConsent`。ユーザーが同意した場合は、ポータルが開きます。 |
| リワードがオフになっている（`RewardConfiguration.isUserOptingOut` が `true`） | `SDKError.featureDisabledByUser` |
| ポータルがすでに最前面に開いている | `SDKError.unexpectedError(message:)` |
| 表示先の画面がない | 完了ハンドラーは呼び出されません |

成功は、ポータルが閉じられた時ではなく、表示された時点で通知されます。

#### `openSpsPortal` のエラー

2 つの `openSpsPortal` オーバーロードの両方に適用されます。

| 条件 | 返されるエラー |
|---|---|
| SDK が開始されていない、または新しいトークンでセッションを開始・更新できなかった | `SDKError.sessionNotInitialized` |
| ユーザーがリワードの利用規約に同意していない | 同意画面が表示されます。ユーザーが拒否した場合、または同意に失敗した場合：`SDKError.sdkStatusUserNotConsent`。ユーザーが同意した場合は、ポータルが開きます。 |
| リワードがオフになっている（`RewardConfiguration.isUserOptingOut` が `true`） | `SDKError.featureDisabledByUser` |
| このユーザーには SPS が有効になっていない | `SDKError.spsFeatureIsDisabled` |
| SPS サービスがメンテナンス中 | `SDKError.onMaintenanceMode` |
| SPS 登録リクエストが失敗した | `SDKError.spsRegisterUserError` |
| ユーザーが SPS 登録を完了していない | `SDKError.spsRegisterUserDidNotFinish` |
| ポータルを表示できない（すでに開いている、または表示先の画面がない） | `SDKError.unexpectedError(message:)` |

---

### ユーザー同意

| メソッド | 説明 |
|---|---|
| `requestForConsent(completion:)` | ユーザー同意をリクエストする（未提供の場合はダイアログを表示） |
| `showConsentBanner(completion:)` | 同意通知バナーを表示する |

#### `requestForConsent`、`showConsentBanner` のエラー

これらのメソッドはエラーではなく、[`RakutenRewardConsentStatus`](#rakutenrewardconsentstatus) の値を通知します。

| 条件 | 返される値 |
|---|---|
| すでに同意済み（SDK がオンライン）、またはユーザーが同意した | `.consentProvided` |
| ユーザーが同意画面で拒否した、または画面を閉じた | `.consentNotProvided` |
| 同意を記録できなかった | `.consentFailed` |
| 同意されたが、セッションの再起動に失敗した | `.consentProvidedRestartSessionFailed` |
| 同意バナーがすでに表示されている（`showConsentBanner` のみ） | `.consentUIAlreadyPresented` |
| 表示先の画面がない | 完了ハンドラーは呼び出されません |
| SDK のステータスがオンラインでも「ユーザー未同意」でもない（`showConsentBanner` のみ。例：セッション開始前、ログアウト後） | 完了ハンドラーは呼び出されません |
| ユーザーがバナーを閉じた、またはバナーが自動的に閉じた（`showConsentBanner` のみ） | 完了ハンドラーは呼び出されません |

`requestForConsent` は、SDK がオンラインでなくても同意画面を表示します。

---

## コールバックとプロパティ

### コールバック

変更の通知を受け取るには、`RakutenReward.shared` にこれらを設定します。最初の更新を受け取り損ねないよう、セッションを開始する前に設定してください。表に記載がない限りスレッドは保証されないため、UI を更新する前にメインスレッドへディスパッチしてください。

| プロパティ | 型 | 呼び出されるタイミング | スレッド |
|---|---|---|---|
| `didUpdateUser` | `((SDKUser?) -> Void)?` | `user` が変わるたび：セッション開始時、ユーザーデータの更新時、`logAction` による更新時、ログアウトでユーザーがクリアされた時（値は `nil`）。1 回の操作で複数回呼び出される場合があるため、呼び出し回数ではなく値を基に判断してください。 | 保証なし |
| `didUpdateStatus` | `((RakutenRewardStatus) -> Void)?` | `status` が設定されるたび。同じ値で呼び出される場合があります。 | 保証なし |
| `didUpdateUnclaimedAchievement` | `((UnclaimedItem) -> Void)?` | `logAction` の後にミッションが達成された時。`logAction` の完了ハンドラーより前に呼び出されます。 | 通常はバックグラウンドスレッド |
| `didUpdateIsPortalPresentedStatus` | `((Bool) -> Void)?` | SDK ポータルが表示（`true`）または非表示（`false`）になった時。 | 保証なし |
| `didPresentConsentUI` | `(() -> Void)?` | 同意画面が表示された時。 | メインスレッド |
| `didDismissConsentUI` | `(() -> Void)?` | 同意画面が閉じられた時。 | メインスレッド |
| `RakutenReward.userUpdatedNotification` | `Notification.Name` | `didUpdateUser` と同時に `NotificationCenter` へ通知されます。 | 保証なし |

```swift
RakutenReward.shared.didUpdateUnclaimedAchievement = { item in
    // 通常はメインスレッドでは呼び出されません。
    DispatchQueue.main.async {
        print("Mission achieved: \(item.name)")
    }
}
```

### プロパティ

| プロパティ | 説明 |
|---|---|
| `status` | 現在の `RakutenRewardStatus` |
| `appCode` | アプリコード（初期化後は読み取り専用） |
| `accessToken` | 現在のアクセストークン（読み取り専用） |
| `tokenType` | トークンタイプ（`.rid`、`.rakutenAuth`） |
| `region` | SDK リージョン（`.japan`） |
| `environment` | `.staging` または `.production` |
| `blocklistURLs` | SDK がアクセスしない URL |
| `customURLSession` | SDK の URLSession を上書きする |

---

## RewardJS

JavaScript 拡張機能のエントリーポイントです。`RewardJS.shared` 経由でアクセスします。セットアップの詳細は [JavaScript 拡張機能](js-extension.md) を参照してください。

| メソッド | 説明 |
|---|---|
| `setupWebView(appcode:domain:webview:)` | JS 拡張機能用に `WKWebView` を設定します。`async throws`。Web コンテンツを読み込む前に呼び出す必要があります。 |
| `setupWebView(appcode:domain:webview:completion:)` | 上記の completion 版です。メインスレッドでコールバックされます。 |

---

## RewardConfiguration

グローバルな SDK 設定です。すべてのプロパティは static です。

| プロパティ / メソッド | 説明 |
|---|---|
| `isUserOptingOut` | `true` = ユーザーがオプトアウト済み、すべての SDK 機能が無効 |
| `isUserSettingUIEnabled` | `true` = 通知 UI が有効 |
| `isDebug` | `true` = 詳細なデバッグログを出力 |
| `rzCookie` | Rz クッキーの値 |
| `rpCookie` | Rp クッキーの値 |
| `raCookie` | Ra クッキーの値（v5.1.0 以降） |
| `isPortalPresent` | ポータルが現在表示中かどうか（読み取り専用） |
| `isMissionEventFeatureEnabled` | イベントアナリティクス機能の有効・無効 |
| `isMissionFeaturedEnabled` | ミッション注目機能の有効・無効 |
| `isIchibaApp` | 楽天市場アプリの場合 `true` に設定 |
| `isUsingSDKPortal` | SDK ポータルを使用する場合 `true` に設定 |
| `getTheme()` | 現在の `AppTheme` を取得 |
| `setTheme(_:)` | テーマを設定（`.panda` または `.simple`） |
| `setCustomDomain(_:)` | API ドメインを上書き（ステージングのみ） |
| `setCustomPath(_:)` | API パスを上書き（ステージングのみ） |
| `setAppLanguage(_:)` | UI 言語を強制設定（`"ja"`、`"en"`、`"ko"`、`"zh-hans"`、`"zh-hant"`、またはデバイス設定に従う場合は `""`） |

---

## MissionTokenProvider プロトコル

```swift
public protocol MissionTokenProvider {
    func getAccessToken() async throws -> String
}
```

RID 認証のトークン提供のためにこのプロトコルを実装してください。実装のガイドは [認証と初期化](authentication.md) を参照してください。

---

## SDKUser

`RakutenReward.shared.user` 経由でアクセスします。

| プロパティ / メソッド | 説明 |
|---|---|
| `signIn` | ユーザーがサインイン中かどうか |
| `point` | リワード SDK のポイント残高 |
| `unclaimedMissionCount` | 未クレイムの達成数 |
| `getName()` | ユーザーの表示名 |
| `currentPointRank()` | 会員ポイントとランクを含む `MemberPointRank` を返す |

---

## 列挙型

### RakutenRewardStatus

| ケース | 説明 |
|---|---|
| `.online` | SDK 準備完了・ユーザーデータが最新 |
| `.offline` | SDK が未初期化または初期化失敗 |
| `.appcodeInvalid` | アプリコードが間違っている |
| `.tokenExpired` | トークン期限切れ（RakutenAuth: 再ログインが必要） |
| `.userNotConsent` | ユーザーが利用規約に同意していない |

### RakutenRewardConsentStatus

| ケース | 説明 |
|---|---|
| `.consentProvided` | 同意が提供された |
| `.consentNotProvided` | 同意がまだ提供されていない |
| `.consentUIAlreadyPresented` | 同意 UI が現在表示中 |
| `.consentFailed` | 同意確認中に API エラーが発生 |
| `.consentProvidedRestartSessionFailed` | 同意されたがセッション再起動に失敗 |

### TokenType

| ケース | 説明 |
|---|---|
| `.rid` | 楽天 ID SDK トークン |
| `.rakutenAuth` | SDK 提供ログイントークン |

### RakutenRewardRegion

| ケース | 説明 |
|---|---|
| `.japan` | 日本 |

### SDKEnvironment

| ケース | 説明 |
|---|---|
| `.production` | 本番環境（デフォルト） |
| `.staging` | ステージング環境（内部使用のみ） |

### LoginPageCompletion

| ケース | 説明 |
|---|---|
| `.logInCompleted` | ユーザーが正常にログインした |
| `.dismissByUser` | ユーザーがログインページを閉じた |
| `.failToShowLoginPage` | ログイン UI を表示できなかった |

### SupportPage

| ケース | 説明 |
|---|---|
| `.help` | Reward SDK ヘルプページ |
| `.termsCondition` | リワード利用規約 |
| `.privacyPolicy` | リワードプライバシーポリシー |
| `.spsTermsCondition` | SPS 利用規約 |
| `.spsPrivacyPolicy` | SPS プライバシーポリシー |

### PointClaimScreenEvent

| ケース | 説明 |
|---|---|
| `.willPresent` | クレイム画面が表示されようとしている |
| `.didFailToShow(error:)` | クレイム画面を表示できなかった |
| `.didDismiss` | クレイム画面が閉じられた（原因問わず） |
| `.didSelfDismiss` | クレイム画面が自動で閉じられた |
| `.didDismissByUser` | ユーザーが手動でクレイム画面を閉じた |
| `.didFailToClaim(error:)` | ポイントクレイムリクエストが失敗した |
| `.didClaimSuccessfully(item:)` | ポイントが正常にクレイムされた |
| `.didTriggerIchibaDeeplink(url:)` | 楽天市場のディープリンクがトリガーされた |

---

## データモデル

### Mission

| プロパティ | 型 | 説明 |
|---|---|---|
| `name` | `String` | ミッション名 |
| `actionCode` | `String` | アクションコード |
| `iconurl` | `String` | ミッションアイコンの URL |
| `instruction` | `String` | ユーザー向けの説明文 |
| `condition` | `String` | 達成上限の説明 |
| `notificationtype` | `NotificationType` | `NONE`、`BANNER`、`MODAL`、`CUSTOM`、`BANNER_50`、`BANNER_250` |
| `point` | `Int` | 付与ポイント |
| `enddatestr` | `String` | 終了日の文字列 |
| `till` | `String` | 残り日数 |
| `additional` | `String?` | 追加メッセージ |
| `reachedCap` | `Bool` | 達成上限に達したかどうか |
| `times` | `Int` | 必要アクション回数 |
| `progress` | `Int` | 現在のアクション回数 |
| `unclaimed` | `Int` | 未クレイムの達成数 |
| `achieveddatestr` | `String?` | 達成日の文字列 |
| `getAchievedDate()` | `Date?` | 達成日を `Date` 型で取得 |

### MissionLite

`progress` と `reachedCap` を含まない軽量版の `Mission` です。他のプロパティはすべて同じです。

### UnclaimedItem

| プロパティ | 型 | 説明 |
|---|---|---|
| `name` | `String` | ミッション名 |
| `iconurl` | `String` | ミッションアイコンの URL |
| `instruction` | `String` | ミッションの説明 |
| `actionCode` | `String` | ミッションアクションコード |
| `notificationtype` | `NotificationType` | 通知タイプ |
| `point` | `Int` | クレイムする合計ポイント |
| `pointsPerClaim` | `Int` | 1回のクレイムあたりのポイント |
| `unclaimedTimes` | `Int` | 未クレイムの達成数 |
| `achieveddatestr` | `String` | 達成日の文字列 |
| `getAchievedDate()` | `Date?` | 達成日を `Date` 型で取得（フォーマット：`yyyy/MM/dd`） |

### MemberPointRank

| プロパティ | 型 | 説明 |
|---|---|---|
| `memberPoints` | `Int` | ユーザーの楽天会員ポイント合計 |
| `memberRank` | `String` | ユーザーの楽天会員ランク |

### PointHistory / PointRecord

`PointHistory` は `PointRecord` のリストをラップします：

| `PointRecord` プロパティ | 説明 |
|---|---|
| `point` | 獲得ポイント |
| `month` | 月の文字列（YYYYMM） |

### RewardRedeemRequest

Link Share API で使用します：

| プロパティ | 型 | 説明 |
|---|---|---|
| `tenantId` | `String` | テナントID |
| `appName` | `String` | アプリケーション名 |

### LinkShareItemPointHistory

| プロパティ | 説明 |
|---|---|
| `total` | 総レコード数 |
| `offset` | ページネーションのオフセット |
| `limit` | ページネーションの上限 |
| `history` | `[LinkShareItemPoint]` |

### LinkShareItemPoint

| プロパティ | 説明 |
|---|---|
| `point` | ポイント値 |
| `isPointGranted` | ポイントが付与されているかどうか |
| `advertiserName` | 広告主名 |
| `grantDate` | ポイントが付与される/された日付（`yyyy-MM-dd`） |
| `transactionDate` | 取引日（`yyyy-MM-dd`） |
| `orderId` | 注文ID |
| `advertiserId` | 広告主ID |

### LinkShareProcessingPoint

| プロパティ | 説明 |
|---|---|
| `count` | 処理中ポイントの合計 |

---

## エラーリファレンス

### RewardJSError

`RewardJS.setupWebView` でスローされます。使い方は [JavaScript 拡張機能](js-extension.md) を参照してください。

| ケース | 説明 |
|---|---|
| `invalidAppcode` | アプリコードが空、または形式が不正です |
| `failToGetTimeInterval` | クッキーの有効期限を生成できませんでした |
| `failToCreateCookie(String)` | クッキーの作成に失敗しました。関連値はクッキー名です |
| `unknown` | 予期しないエラーが発生しました |

### RewardSDKSessionError

`startSession` の失敗の型です。

| ケース | 説明 |
|---|---|
| `userNotFound(Error)` | セッションを開始できませんでした。関連値のエラーに原因が入ります：`RPGRequestError`、`URLError`、`DecodingError`、またはトークンプロバイダーがトークンを提供できなかった場合の SDK エラー |
| `appcodeInvalid` | アプリコードが無効です |
| `userNotConsent` | ユーザーがリワードの利用規約に同意していません。`requestForConsent(completion:)` を呼び出してください |

### RPGRequestError

ネットワーク・API 呼び出しで返されます。

| ケース | 説明 |
|---|---|
| `tokenExpire` | サーバーがアクセストークンを拒否しました |
| `serverError` | サーバーがエラーを報告しました |
| `badRequest` | サーバーがリクエストを不正として拒否しました。`logAction` では、空のアクションコードや、以前拒否されたコードの場合にも返されます |
| `unavailableForLegalReasons` | サーバーがユーザーの同意を必要としています |

### SDKError

`RakutenReward.SDKError`。ほとんどの SDK 機能 API で返されます。

| ケース | 説明 |
|---|---|
| `sessionNotInitialized` | SDK が開始されていない、または新しいトークンでセッションを開始・更新できませんでした |
| `sdkStatusUserNotConsent` | ユーザーがリワードの利用規約に同意していません |
| `featureDisabledByUser` | リワードがオフになっています（`RewardConfiguration.isUserOptingOut` が `true`） |
| `sdkStatusNotOnline` | SDK がオンラインではありません |
| `missionReachedCap` | ミッションが上限に達しました |
| `unexpectedError(message:)` | ポータルを表示できませんでした（例：すでに開いている） |
| `spsFeatureIsDisabled` | このユーザーには SPS が有効になっていません |
| `onMaintenanceMode` | SPS サービスがメンテナンス中です |
| `spsRegisterUserError` | SPS 登録リクエストが失敗しました |
| `spsRegisterUserDidNotFinish` | ユーザーが SPS 登録を完了せずに離脱しました |

### URLError と DecodingError

これらは SDK の型ではなく、システムの型です。サーバーと通信するどのメソッドからも発生する可能性があります。

| 型 | 説明 |
|---|---|
| `URLError` | ネットワーク障害です。`.notConnectedToInternet` は接続がないこと、`.timedOut` は 60 秒間データを受信しなかったことを意味します（システムのデフォルト）。独自の `customURLSession` を指定した場合は、その設定が適用されます |
| `DecodingError` | サーバーのレスポンスが想定された形式ではありませんでした |

---

> [![en](../images/en.png)](../api-reference.md) English version
