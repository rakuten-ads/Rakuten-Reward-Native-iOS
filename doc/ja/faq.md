# FAQ

Rakuten Reward SDK についてよくある質問をまとめています。セットアップ手順は [README](README.md#ドキュメント) のガイドを参照してください。

## 質問一覧

**はじめに・認証**
- [SDK のセッションを開始するには、どの API を使えばよいですか？](#sdk-のセッションを開始するにはどの-api-を使えばよいですか)
- [RakutenAuth ログインとは何ですか？](#rakutenauth-ログインとは何ですか)
- [SPS 用の `startSession` はありますか？](#sps-用の-startsession-はありますか)
- [SDK で 2 つのトークンプロバイダーが必要なのはなぜですか？](#sdk-で-2-つのトークンプロバイダーが必要なのはなぜですか)

**Mission SDK から SaaS への移行**
- [すでに Mission SDK を使用しているアプリです。SaaS に移行するには何が必要ですか？](#すでに-mission-sdk-を使用しているアプリですsaas-に移行するには何が必要ですか)
- [Mission のユーザー同意はすでに対応済みです。SaaS の同意のために何か対応が必要ですか？](#mission-のユーザー同意はすでに対応済みですsaas-の同意のために何か対応が必要ですか)

**ミッション**
- [カスタム通知 UI を実装するにはどうすればよいですか？](#カスタム通知-ui-を実装するにはどうすればよいですか)
- [ミッション達成後、どのようにポイントをクレイムすればよいですか？](#ミッション達成後どのようにポイントをクレイムすればよいですか)

**SPS（Super Point Screen）**
- [SPS を有効にするには、誰に連絡すればよいですか？](#sps-を有効にするには誰に連絡すればよいですか)
- [既存のユーザーを SPS ユーザーに変換してもらえますか？](#既存のユーザーを-sps-ユーザーに変換してもらえますか)
- [SPS ユーザーを通常のユーザーに戻すことはできますか？](#sps-ユーザーを通常のユーザーに戻すことはできますか)
- [SPS のオンボーディング画面は毎回表示されますか？](#sps-のオンボーディング画面は毎回表示されますか)
- [SDK は横向き（ランドスケープ）に対応していますか？](#sdk-は横向きランドスケープに対応していますか)

**テスト**
- [開発・テストのために、ステージング環境にアクセスできますか？](#開発テストのためにステージング環境にアクセスできますか)
- [SPS の登録をステージングでテストできますか？](#sps-の登録をステージングでテストできますか)
- [SaaS SDK を `checkProxy` でテストできますか？](#saas-sdk-を-checkproxy-でテストできますか)

---

## はじめに・認証

### SDK のセッションを開始するには、どの API を使えばよいですか？

ユーザーのログイン方法によって異なります。

**楽天 ID SDK（RID）：** 起動時に、`MissionTokenProvider` を渡して `initSdk(appCode:tokenType:tokenProvider:)` を 1 回呼び出します。SDK がセッションの開始とトークンの更新を行うため、`startSession` を呼び出す必要はありません。

```swift
RakutenReward.shared.initSdk(
    appCode: "YOUR_APP_CODE",
    tokenType: .rid,
    tokenProvider: RIDTokenProvider.shared
)
```

**SDK 提供ログイン（RakutenAuth）：** 起動時に `initSdkThirdParty(appCode:)` を 1 回呼び出し、`openLoginPage(_:)` でログインページを表示します。ユーザーがログインした後は、SDK がセッションを管理します。

```swift
RakutenReward.shared.initSdkThirdParty(appCode: "YOUR_APP_CODE")
```

アプリ起動の早い段階など、セッションを自分で開始する必要がある場合は、手動の `startSession` API も引き続き利用できます。詳しくは [認証と初期化](authentication.md) を参照してください。

### RakutenAuth ログインとは何ですか？

RakutenAuth は、楽天のログイン SDK（RID または RAE）を使用していないアプリ向けです。例えば、楽天グループ外のアプリが該当します。SDK が独自のログインページを提供します。すでに楽天のログイン SDK を使用している場合は、RakutenAuth を使う必要はありません。

### SPS 用の `startSession` はありますか？

いいえ。SPS 専用の `startSession` はありません。必要な場合は、現在の `startSession` を使用してください。

### SDK で 2 つのトークンプロバイダーが必要なのはなぜですか？

Rakuten Reward SDK は、最初はミッション機能のみで始まりました。SPS のコンテンツは後から追加され、別のバックエンドシステムから提供されるため、SPS には独自の認証があります。ミッション用に `MissionTokenProvider` を、SPS 用に `SdkTokenProvider` を提供してください。SPS 用のプロバイダーは、交換トークン（exchange token）を返します。SPS ガイドの [認証](sps.md#認証) を参照してください。

---

## Mission SDK から SaaS への移行

### すでに Mission SDK を使用しているアプリです。SaaS に移行するには何が必要ですか？

現在アプリで使用している SDK のバージョンを、SDK チーム（DU）にお知らせください。バージョンが 7.x 以上の場合は、こちら側で変更を行います。アプリ側の変更は不要です。

### Mission のユーザー同意はすでに対応済みです。SaaS の同意のために何か対応が必要ですか？

コードの変更は不要です。SaaS は、Mission SDK とは別に独自の同意情報を保持します。Mission SDK で同意したユーザーでも、アプリを SaaS に移行した際に、もう一度同意を求められる場合があります。SDK からの通知は同じです。ステータスが `.userNotConsent` になるので、これまでどおり `requestForConsent` で対応してください。詳しくは [利用規約への同意](user-consent.md) を参照してください。

---

## ミッション

### カスタム通知 UI を実装するにはどうすればよいですか？

`didUpdateUnclaimedAchievement` を使用します。`logAction` の後にミッションが達成されると、SDK がこのコールバックを呼び出します。例えば、Mission A に 3 回のアクションが必要な場合は、3 回目の呼び出しが成功した後にコールバックが呼び出されます。

```swift
RakutenReward.shared.logAction(actionCode: "Example") { result in
    // ...
}
```

通知タイプを確認してから、独自の UI を表示します。

```swift
RakutenReward.shared.didUpdateUnclaimedAchievement = { unclaimedItem in
    guard unclaimedItem.notificationType == .CUSTOM,    // ミッションがカスタム通知を指定している
          RewardConfiguration.isUserSettingUIEnabled,   // ユーザーが通知をオフにしていない
          !RewardConfiguration.isPortalPresent else {   // ポータル表示中は非対応
        return
    }

    DispatchQueue.main.async {
        // ここで独自の UI を表示します。このコールバックはメインスレッドで呼び出されるとは限りません。
    }
}
```

### ミッション達成後、どのようにポイントをクレイムすればよいですか？

ミッションが達成されると、`didUpdateUnclaimedAchievement` で `UnclaimedItem` が渡されます。これを `claim(unclaimedItem:completion:)` に渡すと、クレイム画面が表示されます。

```swift
RakutenReward.shared.didUpdateUnclaimedAchievement = { unclaimedItem in
    DispatchQueue.main.async {
        RakutenReward.shared.claim(unclaimedItem: unclaimedItem) { event in
            // PointClaimScreenEvent を処理します
        }
    }
}
```

受け取れるイベントについては、[ミッションとポイントのクレイム](missions.md) と [API リファレンス](api-reference.md#claim-のエラー) を参照してください。

---

## SPS（Super Point Screen）

### SPS を有効にするには、誰に連絡すればよいですか？

SDK チーム（DU）にご連絡ください。

### 既存のユーザーを SPS ユーザーに変換してもらえますか？

はい。通常のユーザーを SPS ユーザーに変換するには、SDK チーム（DU）にリクエストを送ってください。

### SPS ユーザーを通常のユーザーに戻すことはできますか？

いいえ。SPS に登録したユーザーを、SPS ユーザーではない状態に戻すことはできません。

### SPS のオンボーディング画面は毎回表示されますか？

いいえ。アプリをインストールした後、ユーザーが初めて SPS ポータルを開いたときに、SDK がオンボーディング画面を表示します。表示はインストールごとに 1 回です。ユーザーがアプリを再インストールすると、もう一度表示されます。アプリ側でこの動作を変更することはできません。

### SDK は横向き（ランドスケープ）に対応していますか？

SPS の画面は縦向きのみです。ミッションポータルは、アプリがサポートしている向きに従います。

---

## テスト

### 開発・テストのために、ステージング環境にアクセスできますか？

デフォルトでは、できません。開発者向けのステージング環境は提供していません。

### SPS の登録をステージングでテストできますか？

はい、可能です。詳細は SDK チーム（DU）にお問い合わせください。

### SaaS SDK を `checkProxy` でテストできますか？

SPS ではできません。SPS のステージング環境は `checkProxy` では動作しません。ミッション機能には影響しません。

---

> [![en](../images/en.png)](../faq.md) English version
