#### SDK導入のための`build.gradle`設定

`build.gradle`の`repositories`に`maven`リポジトリを追加します。

```gradle
repositories {
    maven { url 'https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-Analytics-android/' }
}
```

次に、`build.gradle`の`dependencies`にSDKの情報を追加します。

```gradle
dependencies {
    // 省略

    // PolymorphicAds-Analytics Android SDK
    compile 'jp.co.fs.sp:polymorphicads-analytics-sdk:1.0.0'
}
```
※'jp.co.fs.sp:polymorphicads-analytics-sdk:1.0.0' ここのバージョン番号を対応するものに変更してください

#### 依存ライブラリの導入
本SDKは広告SDKであるため、下記のライブラリを`dependencies`に追加してください。

```gradle
dependencies {
    // 省略

    // Google Mobile Ads利用
    compile 'com.google.android.gms:play-services-ads:9.2.0'
}

```