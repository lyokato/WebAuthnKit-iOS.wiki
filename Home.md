## WIP

I'll translate this document into English, later.

## Description

This library provides you a way to handle WebAuthn flow easily.

https://www.w3.org/TR/webauthn/

## Features

### Not implemented yet

- [ ] Token Binding
- [ ] Extensions
- [ ] BLE Authenticator
- [ ] BLE Roaming Service

### Key Algorithm Support

- ES256

### Resident Key

This library force to use resident-key

## Getting Started

### Info.plist

Beforehand, modify your Info.plist for FaceID permission.

Add `Privacy - Face ID Usage Description (NSFaceIDUsageDescription)` item, and write your purpose.

![webauthn_plist](https://user-images.githubusercontent.com/30877/48976918-3d2e2480-f0d3-11e8-8c8a-2406fd36d189.png)

### Setup your WebAuthnClient

At first, compose your client object like following.

```swift
import WebAuthnKit

let userConsentUI = UserConsentUI(viewController: self)
let authenticator = InternalAuthenticator(ui: self.userConsentUI)
        
self.webAuthnClient = WebAuthnClient(
    origin:        "https://example.org",
    authenticator: authenticator
)
```

このように、最低限`origin`と`authenticator`を設定する必要があります。
`authenticator`については後述します。

## Registration

まず鍵の登録です。

Webブラウザの上で、JavaScriptを使ってWebAuthnの実装をするとき、以下のように記述されます。

```javascript

// サーバーから受け取ったパラメータ
// 詳細は省略します。

var publicKey = {
  challenge: new Uint8Array(...)
  rp: { ... },
  user: { ...  },
}

navigator.credentials.create({ publicKey })
  .then(function (newCredential) {
    // 生成したパラメータをサーバーに送信して検証
  }).catch(function (err) {
    // エラー処理
  }
```

SwiftでWebAuthnKitを使って同様の処理をするには、以下のようにして下さい。

```swift

var options = PublicKeyCreationOptions()
options.challenge = [0x01, 0x02, ...]
options.rp.id = [0x01, 0x02, ...]
options.rp.name = "https://example.org"

client.create(options).then { credential in
  // 生成したパラメータをサーバーに送信して検証
}.catch { error in
  // エラー処理
}
```

JavaScriptのAPIとほぼ同じように書くことが出来ます。

**WebAuthnKit**は **PromiseKit** を採用していて、**WebAuthnClient** の`create`メソッドは`Promise`を返します。

PromiseKitを使った全体の流れは以下のように記述できるでしょう。

```swift
firstly {

  YourServiceHTTPClient.getRegistrationOptions()

}.then { options in

  fidoClient.create(options)

}.then { credential in

  YourServiceHTTPClient.postdRegistrationCredential(credential)

}.done { resp

  // 登録完了の旨をUIに反映

}.catch { error in

  // ...エラー処理

}
```

処理の途中で中断したい場合は以下のように`cancel`メソッドを呼びます。

```swift
fidoClient.cancel()
```

待機中のPromiseのエラーとして、`WAKError.cancelled`がディスパッチされます。


## AUTHENTICATION

認証時も登録時と同じように、ほぼJavaScriptのAPIと同じような書き方が出来ます。

```swift

firstly {

  YourServiceHTTPClient.getAuthenticationOptions()

}.then { options in

  fidoClient.get(options)

}.then { assertion in

  YourServiceHTTPClient.postAssertion(assertion)

}.done {

  // 認証成功をUIに反映させる

}.catch { error in

  // ...エラー処理

}

```
## SETUP

全体の流れが把握できたところで、もう一度最初に戻り、省略した箇所を説明していきます。


```swift
let fidoClient = WebAuthnClient(
  origin:        "https://example.org",
  authenticator: authenticator
)
```

**WebAuthnClient** の初期化には`authenticator`が必要でした。

### Authenticator

WebAuthnKitは２つのtypeのauthenticatorを用意しています。

**WebAuthn** で利用できるAuthenticatorには、　ClientとAuthenticatorが同じデバイス上で動くタイプである`Platform Authenticator`と、
Clientが、`外部デバイスとしてのAuthenticator(YubiKeyのようなものをイメージしてください)`と連動するタイプである`Cross-Platform Authenticator`があります。


WebAuthnKitでは、まずPlatformタイプの`InternalAuthenticator`が用意されています。

iOSアプリ自体に`Client`,`Authenticator`両方が組み込まれます。鍵情報の保存にはKeyChainを使い、ユーザーの検証には`TouchID`や`FaceID`のようなiOS固有の機能を利用します。


**WebAuthn** の`Cross-Platform Authenticator`では以下の３つのトランスポートタイプが定義されています

- USB
- NFC
- BLE(Bluetooth LowEnergy)

iOSの制限もあるため、WebAuthnKitでは`BLE`のみをサポートしています。

## IntenralAuthenticator

**WebAuthn**における`Authenticator`は鍵の発行や管理、ユーザーのVerificationやPresenceの確認などの責務を持ちます。

## BLECentralAuthenticator
