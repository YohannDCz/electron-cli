# electron-cli

The [shared features](https://github.com/YohannDCz#shared-features) of my projects, turned into packages, with a native version for each platform.

🚧 **In creation.** This repository holds only this README for now: the list of packages to build, platform by platform. The goal is one command that adds a feature to a project, in the version made for its platform.

- [The rules](#the-rules)
- [Platforms](#platforms)
- [Packages to create](#packages-to-create)
- [How each feature is built, platform by platform](#how-each-feature-is-built-platform-by-platform)
- [What is specific to each platform](#what-is-specific-to-each-platform)
- [Planned structure](#planned-structure)
- [Order of work](#order-of-work)

## The rules

1. **One feature, one contract.** The API routes, the data types and the possible states (loading, error, offline) are written once. Every platform follows them.
2. **Native where it shows.** Sign-in, payments, notifications, file pickers and screens use what the platform itself provides.
3. **Shared where it doesn't.** Design tokens, translations and server code have one source, exported for each platform.
4. **Secrets stay on the server.** An app never holds an AI, email or database key.

## Platforms

| Target | Made with | Runs on | Screens | Delivered as | First project to use it |
| --- | --- | --- | --- | --- | --- |
| 🌐 **Web** | TypeScript, Next.js | Browser and server | React, Tailwind CSS | Workspace package (pnpm) | Recursive, Singularity, Wellbeing, Portfolio |
| ⚛️ **Expo** | TypeScript, plus Swift and Kotlin modules | iOS, Android | React Native, Expo UI | Workspace package with an Expo config plugin | Recursive, Wellbeing, Wordy |
| 🍎 **Swift** | Swift | iOS, macOS | SwiftUI | Swift package | Scheduler (macOS) |
| 🤖 **Kotlin** | Kotlin | Android | Jetpack Compose, Material 3 | Android library (Maven) | None yet |
| 🔀 **Kotlin Multiplatform** | Kotlin | Android, iOS, desktop (JVM), web in beta | Compose Multiplatform, or native screens on top of shared logic | Maven library, plus an XCFramework in a Swift package for iOS | None yet |
| 🐦 **Flutter** | Dart, plus Swift and Kotlin plugins | iOS, Android, web | Flutter widgets | Dart package | Binko |

**Kotlin or Kotlin Multiplatform?** The logic goes in the Kotlin Multiplatform package. The Kotlin package only adds what is Android-only on top of it: Compose screens, permissions and system services. Nothing is written twice.

## Packages to create

✅ already a package in one of my projects · 🟡 built inside an app, to extract · ⬜ to create · ➖ not needed on this platform

| Feature | Server | 🌐 Web | ⚛️ Expo | 🍎 Swift | 🤖 Kotlin | 🔀 KMP | 🐦 Flutter |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sign-in** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | 🟡 |
| **Organizations** | ✅ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Billing** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | 🟡 |
| **Admin panel** | ✅ | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ |
| **AI** | ✅ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 |
| **API** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Database** | ✅ | ➖ | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 |
| **Neon connection** | ✅ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Email** | ✅ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **File storage** | ✅ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 |
| **Blog and legal pages** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Languages** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | 🟡 |
| **Analytics** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Feature flags** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Monitoring** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **UI kit** | ➖ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | 🟡 |
| **Onboarding and paywall** | ➖ | ➖ | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 |
| **Notifications** | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 |
| **Waitlist** | 🟡 | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Contact form** | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **App tests** | ➖ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

On the phone and desktop side, **Database** means the storage on the device. **App tests** is the "Browser tests" feature, extended to apps.

## How each feature is built, platform by platform

<details open>
<summary><b>👤 Accounts and money</b>: Sign-in, Organizations, Billing, Onboarding and paywall</summary>

| Feature | 🌐 Web | ⚛️ Expo | 🍎 Swift | 🤖 Kotlin | 🔀 KMP | 🐦 Flutter |
| --- | --- | --- | --- | --- | --- | --- |
| **Sign-in** | Better Auth, passkeys in the browser (WebAuthn), session in a cookie | Better Auth for Expo, Apple and Google modules, session in SecureStore | Sign in with Apple and passkeys (AuthenticationServices), session in the Keychain | Credential Manager: passkeys, Google and passwords in one sheet, session encrypted with the Keystore | Shared session logic, each side calls its own system sheet | Apple and Google plugins, session in secure storage |
| **Organizations** | Pages, invitation by link | Screens, invitation opened by a deep link | SwiftUI screens, Universal Links | Compose screens, App Links | Shared logic, Compose Multiplatform screens | Widgets, deep links |
| **Billing** | Stripe Checkout | RevenueCat or Superwall | StoreKit 2 | Google Play Billing Library | RevenueCat for Android and iOS, Stripe on desktop | RevenueCat |
| **Onboarding and paywall** | ➖ | Expo Router steps | SwiftUI pages, StoreKit views | Compose pager | Shared steps, RevenueCat paywalls | Page view |

</details>

<details>
<summary><b>🗂️ Data and content</b>: API, Database, File storage, Blog and legal pages, Languages, AI, Contact form</summary>

| Feature | 🌐 Web | ⚛️ Expo | 🍎 Swift | 🤖 Kotlin | 🔀 KMP | 🐦 Flutter |
| --- | --- | --- | --- | --- | --- | --- |
| **API** | Hono typed client | Same typed client | Client generated by Swift OpenAPI Generator | Uses the KMP client | Ktor client | Generated Dart client |
| **Database** (on the device) | ➖ | SQLite (expo-sqlite) | SwiftData | Room, DataStore | Room for Android, iOS and desktop, DataStore for settings | SQLite (sqflite) |
| **File storage** | File input, direct upload to S3 | Expo ImagePicker | PhotosPicker, background URLSession | Photo Picker, WorkManager | Shared upload, picker of each system | image_picker |
| **Blog and legal pages** | Pages built from files | Markdown screens | Markdown in SwiftUI | Markdown in Compose | Shared Markdown screens | Markdown widgets |
| **Languages** | JSON (i18next) | JSON (i18next) | String Catalog (`.xcstrings`) | `strings.xml` | Compose resources | ARB files |
| **AI** | Vercel AI SDK, streamed chat | Same AI SDK hooks | Streamed with URLSession | Streamed with Ktor | Shared stream, shared states | Streamed over HTTP |
| **Contact form** | Page | Screen | SwiftUI form | Compose form | Shared form logic | Form widget |

</details>

<details>
<summary><b>🎛️ Interface and system</b>: UI kit, Notifications</summary>

| Feature | 🌐 Web | ⚛️ Expo | 🍎 Swift | 🤖 Kotlin | 🔀 KMP | 🐦 Flutter |
| --- | --- | --- | --- | --- | --- | --- |
| **UI kit** | React, Tailwind CSS | React Native primitives, Expo UI for native controls | SwiftUI | Compose, Material 3 | Compose Multiplatform | Widgets and theme |
| **Notifications** | Web Push with a service worker | expo-notifications | UserNotifications, sent through APNs | Firebase Cloud Messaging, one channel per type | Shared schedule, each side shows its own | flutter_local_notifications |

</details>

<details>
<summary><b>🔍 Quality</b>: Analytics, Feature flags, Monitoring, App tests</summary>

| Feature | 🌐 Web | ⚛️ Expo | 🍎 Swift | 🤖 Kotlin | 🔀 KMP | 🐦 Flutter |
| --- | --- | --- | --- | --- | --- | --- |
| **Analytics** | PostHog JS | PostHog React Native | PostHog iOS | PostHog Android | PostHog KMP | PostHog Flutter |
| **Feature flags** | OpenFeature | OpenFeature | OpenFeature Swift | OpenFeature Kotlin | OpenFeature Kotlin (alpha) or PostHog KMP | PostHog Flutter |
| **Monitoring** | Sentry for Next.js | Sentry React Native | Sentry Apple | Sentry Android | Sentry KMP | Sentry Flutter |
| **App tests** | Playwright | Maestro | XCUITest | Compose UI tests | Shared Compose UI tests | integration_test |

</details>

**Admin panel** and **Waitlist** stay on the web. **Email** and the **Neon connection** stay on the server, so they need no native version.

## What is specific to each platform

### 🌐 Web

- The page is built on the server first, so packages must work without a browser until it is loaded.
- Payments go through Stripe, with no store in between.
- Sessions live in a cookie that scripts can't read.

### ⚛️ Expo

- One TypeScript code for iOS and Android. When the system has something better, a small module written in Swift and Kotlin (Expo Modules API) brings it in.
- A package that needs a permission or a native setting ships a config plugin, so the project never edits the `ios` and `android` folders by hand.
- Native code needs a development build: it doesn't run in Expo Go.
- Expo Modules 2.0 is simpler to write but still in beta, from SDK 59. My projects are on SDK 58, so the packages start with the current version.

### 🍎 Swift (iOS and macOS)

- If the app offers Google sign-in, it must also offer a login that lets people hide their email, such as Sign in with Apple ([guideline 4.8](https://developer.apple.com/app-store/review/guidelines/)).
- If people can create an account, they must be able to [delete it inside the app](https://developer.apple.com/support/offering-account-deletion-in-your-app).
- Digital content and subscriptions are sold with in-app purchase.
- On macOS, the same package needs menus, windows and keyboard shortcuts instead of tabs and sheets.

### 🤖 Kotlin (Android)

- Credential Manager replaces the older Google Sign-In, One Tap and Smart Lock tools.
- Since Android 13, notifications are off until the person accepts them, so the app has to ask at the right moment.
- Google Play only accepts recent versions of its billing library. Version 8 is accepted until 31 August 2027 and version 9 until 31 August 2028 ([calendar](https://developer.android.com/google/play/billing/deprecation-faq)), so the package starts on version 9.
- Screens must adapt to foldables and tablets, and to the system back gesture.

### 🔀 Kotlin Multiplatform

- Common code goes in `commonMain`. What differs is declared with `expect` and written on each side with `actual`.
- Android, iOS and desktop are stable, for the logic and for Compose Multiplatform screens. The web version of Compose is in beta ([support table](https://kotlinlang.org/docs/multiplatform/supported-platforms.html)).
- iOS receives an XCFramework inside a Swift package. Swift export, which gives a cleaner Swift API, is in beta and needs iOS 18, so it comes later.
- Room covers Android, iOS and desktop but not the web.
- Desktop has no store billing, so it uses the web checkout.

### 🐦 Flutter

- Flutter draws its own widgets, so they don't follow a system redesign by themselves: the UI kit has to do it.
- System features go through plugins, written in Swift and Kotlin.
- Most of the code to extract is already in Binko.

## Planned structure

```
electron-cli/
├── cli/                  the command that adds a feature to a project
├── tokens/               colours, type and spacing, exported for each platform
├── translations/         one source, exported to JSON, .xcstrings, strings.xml and ARB
└── packages/
    └── auth/             one folder per feature
        ├── contract/     routes, types and states
        ├── server/
        ├── web/
        ├── expo/
        ├── swift/
        ├── kotlin/
        ├── kmp/
        └── flutter/
```

What the command could look like:

```bash
electron-cli add auth --platform expo
electron-cli add billing notifications --platform kmp
```

## Order of work

1. **Contracts, tokens and translations**, because every platform depends on them. The API also has to publish an OpenAPI description, so the Swift, Kotlin and Dart clients can be generated.
2. **Extract what exists**: the web and Expo packages of Recursive, Singularity and Wellbeing, then the Flutter code of Binko.
3. **Sign-in, Billing and Notifications** in Swift and Kotlin Multiplatform: the three features that differ the most from one system to another.
4. **UI kit** in SwiftUI and Compose.
5. **The other features**, then the command line.

## Licence

This repository holds documentation only. Several of the web and Expo packages listed here come from the TurboStarter base, whose licence forbids sharing its source code with people who don't have one, so their code stays in private repositories.

---

_Written on 31 December 2026. The platform rules and versions come from the official documentation on that date._
