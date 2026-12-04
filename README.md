# Revenew Android SDK

Revenew runs your app's monetization from remote configuration: interstitials, ad pop-ups and native offers from AdMob, AppLovin MAX and LevelPlay, paywalls from RevenueCat or Purchasely, and the analytics and attribution behind them.

## Requirements

- Android 7.0 (API 24) or later; `compileSdk 36`
- Android Gradle Plugin 8.13 or later, Kotlin 2.3 or later, Java 17
- A `google-services.json` from your Firebase project, with the Google Services Gradle plugin applied to your app. The SDK reports analytics through Firebase.

## Installation

1. Add the repositories to `settings.gradle.kts`. The last three serve partner SDKs behind the bundled mediation adapters, which their vendors publish only on their own repositories, so Gradle needs them too:

   ```kotlin
   dependencyResolutionManagement {
       repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
       repositories {
           google()
           mavenCentral()
           maven { url = uri("https://raw.githubusercontent.com/apprevenew-com/revenew-sdk-android/deploy/maven/") }
           maven {
               url = uri("https://artifact.bytedance.com/repository/pangle/")
               content { includeGroup("com.pangle.global") }
           }
           maven {
               url = uri("https://artifactory.bidmachine.io/bidmachine")
               content {
                   includeGroupByRegex("io\\.bidmachine.*")
                   includeGroup("com.explorestack")
               }
           }
           maven {
               url = uri("https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea")
               content { includeGroup("com.mbridge.msdk.oversea") }
           }
       }
   }
   ```

2. Add the modules you need to your app's `build.gradle.kts`:

   ```kotlin
   dependencies {
       implementation("com.library.revenew:core:3.13.7")
       implementation("com.library.revenew:paywall-revenuecat:3.13.7") // or paywall-purchasely
       implementation("com.library.revenew:remoteconfig-firebase:3.13.7") // optional
   }
   ```

   | Module | Add it when |
   | --- | --- |
   | `core` | Always. The SDK itself: ads, the offers engine, analytics, attribution. |
   | `paywall-revenuecat` | Your paywalls come from RevenueCat. |
   | `paywall-purchasely` | Your paywalls come from Purchasely. |
   | `remoteconfig-firebase` | The offers engine should read its configuration from your Firebase Remote Config. |

   The modules are obfuscated and carry their own R8 rules, so your app needs no keep rules for them.

## Start the SDK

Start it once, from your `Application`:

```kotlin
import com.library.revenew.RevenewSDK
import com.library.revenew.paywall.revenuecat.RevenueCatPaywallProvider
import com.library.revenew.revenewkit.RevenewKitConfiguration

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        RevenewSDK.Builder()
            .setRevenewKit(RevenewKitConfiguration(apiKey = "your_revenewkit_key"))
            .setRudderKey("your_rudderstack_key")
            .setRudderDataPlanUrl("https://your-dataplane.com")
            .setAppsflyerKey("your_appsflyer_key")
            .setPaywallProvider(RevenueCatPaywallProvider(context = this, apiKey = "your_revenuecat_key"))
            .setContext(this)
            .build()
    }
}
```

The RevenewKit key turns on Revenew's remote configuration, which runs the offers engine; without it, and without the `remoteconfig-firebase` module, the engine has no configuration. Set every key your Revenew account manager gave you, and leave out the services you don't use. Each ad network you serve still needs its own setup in `AndroidManifest.xml`, as its documentation describes, such as AdMob's `com.google.android.gms.ads.APPLICATION_ID` meta-data.

## Usage

Everything below is a member of `RevenewSDK`.

### Knowing when the SDK is ready

At launch the SDK loads its configuration and the user's segment. To hold a splash screen until then, register `setOnConfigFinished` on the builder. It fires once, within 10 seconds; every result means the SDK is ready, so release your gate on all of them:

```kotlin
RevenewSDK.Builder()
    // ...
    .setOnConfigFinished { showMainScreen() }
    .build()
```

### The user

```kotlin
RevenewSDK.setUserId("user-123", createdAt = signUpTimeMillis)
RevenewSDK.logoutUser()
```

### Screens and events

Screens and events feed your analytics and are what remote configuration uses to decide when an offer shows:

```kotlin
RevenewSDK.screenViewed("home")
RevenewSDK.trackEvent("level_completed", mapOf("level" to 3))
```

### User properties

```kotlin
RevenewSDK.setAnalyticsUserProperty("favorite_genre", "puzzle")
val genre = RevenewSDK.getUserProperty("favorite_genre")
```

### Paywalls

Show the paywall configured for a placement, with the paywall provider set on the builder:

```kotlin
RevenewSDK.showPaywall("onboarding", onEvent = { _, _ -> }, onResult = { result ->
    when (result) {
        is PaywallResult.Purchased, is PaywallResult.Restored -> unlockPremium()
        PaywallResult.Cancelled -> Unit
        is PaywallResult.Error -> Log.w("Paywall", result.message)
    }
})
```

`PaywallResult` is `com.library.revenew.paywall.PaywallResult`. `onPurchaseCompletion` is called when a purchase made on a paywall completes, with the plan bought:

```kotlin
RevenewSDK.onPurchaseCompletion = { purchase -> unlockPremium() }
```

### Purchases without a paywall

Your own purchase screen can use the same paywall provider:

```kotlin
RevenewSDK.getProducts { result ->
    val product = result.getOrNull()?.firstOrNull() ?: return@getProducts
    RevenewSDK.purchase(product) { }
}

RevenewSDK.getPurchases { result -> /* what the user owns */ }
RevenewSDK.restorePurchases { result -> /* RestoreResult.Success or RestoreResult.Error */ }
```

### Native offers

A single offer for a fixed slot, such as a banner on the home screen:

```kotlin
RevenewSDK.loadStaticOffer("home_banner", activity = this, onOfferLoaded = { offer ->
    val heightPx = (offer.heightDp * resources.displayMetrics.density).toInt()
    container.addView(offer.view, ViewGroup.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, heightPx))
})
```

Offers placed between the items of a feed. Pass how many content items the page has; call `loadNextRepeatingOffers` for each next page:

```kotlin
RevenewSDK.loadRepeatingOffers("feed", contentItemCount = items.size, activity = this, onOffersLoaded = { offers ->
    insertIntoFeed(offers)
})
```

### Remote configuration

Read your own keys from the same configuration. It answers from Revenew's remote configuration when the RevenewKit key is set, or from Firebase with the `remoteconfig-firebase` module:

```kotlin
val showSale = RevenewSDK.remoteConfig.getBoolean("show_sale").value
```

### Store review

When remote configuration decides to ask for a rating, the SDK shows Google Play's review card. To show your own pre-prompt first, set `onPresentReview` and call `presentStoreReview()` when the person agrees:

```kotlin
RevenewSDK.onPresentReview = { _ ->
    showEnjoyingTheAppPrompt(onYes = { RevenewSDK.presentStoreReview() })
}
```

### Analytics consent

Collection is on by default. Record the person's choice from your consent flow, and read it back with `analyticsConsent`:

```kotlin
RevenewSDK.optOutAnalytics()
RevenewSDK.optInAnalytics()
```

### Logging

Turn on the SDK's logs while you integrate, with `setLoggingEnabled(true)` on the builder.

## Privacy

Events and user properties your app logs through the SDK are yours to declare in Google Play's Data safety form, as are the ad networks and analytics SDKs that `core` brings.

## App size

`core` brings the SDKs and mediation adapters of every supported ad network, so expect your app to grow. A network serves ads only after you enable it in its dashboard.

## Versions

Each release is a tag of this repository, with its notes in [CHANGELOG.md](CHANGELOG.md) and on the Releases page. The version is the same as the Revenew Android SDK it is built from.

## Support

Contact your Revenew account manager.
