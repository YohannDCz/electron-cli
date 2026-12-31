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
| 🍎 **Swift** | Swift | iOS, iPadOS | SwiftUI | Swift package | None yet |
| 🤖 **Kotlin** | Kotlin | Android | Jetpack Compose, Material 3 | Android library (Maven) | None yet |
| 🔀 **Kotlin Multiplatform** | Kotlin | Android, iOS, desktop (JVM), web in beta | Compose Multiplatform, or native screens on top of shared logic | Maven library, plus an XCFramework in a Swift package for iOS | None yet |
| 🐦 **Flutter** | Dart, plus native plugins | iOS, Android, web, macOS, Windows, Linux | Flutter widgets | Dart package | Binko |

**The desktop, in its own native tools:**

| Target | Made with | Runs on | Screens | Delivered as | First project to use it |
| --- | --- | --- | --- | --- | --- |
| 💻 **macOS** | Swift | macOS | SwiftUI, AppKit where needed | The same Swift package as iOS, with its own screens | Scheduler |
| 🪟 **Windows** | C#, .NET | Windows 10 and 11 | WinUI 3 (Windows App SDK) | NuGet package | None yet |
| 🐧 **Linux** | Rust | Any distribution, through Flatpak | GTK 4, libadwaita | Rust crate | None yet |

**Native or cross-platform on the desktop?** An app that lives in the system (menu bar, tray, shortcuts, widgets) takes the native packages. An app that already exists on the phone in Kotlin Multiplatform or Flutter keeps its own package, which also runs on the desktop.

**Kotlin or Kotlin Multiplatform?** The logic goes in the Kotlin Multiplatform package. The Kotlin package only adds what is Android-only on top of it: Compose screens, permissions and system services. Nothing is written twice.

## Packages to create

✅ already a package in one of my projects · 🟡 built inside an app, to extract · ⬜ to create · ➖ not needed on this platform

| Feature | Server | 🌐 Web | ⚛️ Expo | 🍎 Swift | 🤖 Kotlin | 🔀 KMP | 🐦 Flutter | 💻 macOS | 🪟 Windows | 🐧 Linux |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sign-in** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Organizations** | ✅ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Billing** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Admin panel** | ✅ | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **AI** | ✅ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 | 🟡 | ⬜ | ⬜ |
| **API** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Database** | ✅ | ➖ | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Neon connection** | ✅ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Email** | ✅ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **File storage** | ✅ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Blog and legal pages** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Languages** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Analytics** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Feature flags** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Monitoring** | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **UI kit** | ➖ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | 🟡 | 🟡 | ⬜ | ⬜ |
| **Onboarding and paywall** | ➖ | ➖ | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Notifications** | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Waitlist** | 🟡 | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Contact form** | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **App tests** | ➖ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

**Swift** is the iPhone and iPad version. macOS has its own column because its screens differ, but both share the same logic. On macOS, AI and the UI kit are already built inside Scheduler.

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

**On the desktop**

| Feature | 💻 macOS | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- |
| **Sign-in** | Passkeys (AuthenticationServices), Sign in with Apple in the Mac App Store version, session in the Keychain | Passkeys with Windows Hello (WebAuthn), Google and Apple in the browser, session in the Credential Locker | In the browser, then back to the app by a link, session in the system keyring (Secret Service) |
| **Organizations** | SwiftUI windows, Universal Links | WinUI pages, invitation opened by an app link | libadwaita pages, invitation opened by an app link |
| **Billing** | StoreKit 2 in the Mac App Store, Stripe Checkout for a direct download | Stripe Checkout in the browser, or Microsoft Store purchases | Stripe Checkout in the browser |
| **Onboarding and paywall** | Welcome window, StoreKit views | WinUI pages | libadwaita carousel |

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

**On the desktop**

| Feature | 💻 macOS | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- |
| **API** | Same generated client as iOS | C# client generated from the OpenAPI description | Rust client generated from the OpenAPI description |
| **Database** (on the device) | SwiftData | SQLite (Entity Framework Core) | SQLite (rusqlite) |
| **File storage** | File importer, drag and drop, URLSession | File picker, drag and drop, HttpClient | File chooser portal, drag and drop |
| **Blog and legal pages** | Markdown in SwiftUI | Markdown in WinUI | Markdown in GTK |
| **Languages** | String Catalog (`.xcstrings`) | Resource files (`.resw`) | gettext (`.po`) |
| **AI** | Streamed with URLSession | Streamed with HttpClient | Streamed over HTTP |
| **Contact form** | SwiftUI form | WinUI form | libadwaita form |

</details>

<details>
<summary><b>🎛️ Interface and system</b>: UI kit, Notifications</summary>

| Feature | 🌐 Web | ⚛️ Expo | 🍎 Swift | 🤖 Kotlin | 🔀 KMP | 🐦 Flutter |
| --- | --- | --- | --- | --- | --- | --- |
| **UI kit** | React, Tailwind CSS | React Native primitives, Expo UI for native controls | SwiftUI | Compose, Material 3 | Compose Multiplatform | Widgets and theme |
| **Notifications** | Web Push with a service worker | expo-notifications | UserNotifications, sent through APNs | Firebase Cloud Messaging, one channel per type | Shared schedule, each side shows its own | flutter_local_notifications |

**On the desktop**

| Feature | 💻 macOS | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- |
| **UI kit** | SwiftUI, AppKit where needed | WinUI 3, Fluent Design | GTK 4, libadwaita |
| **Notifications** | UserNotifications, sent through APNs | App notifications of the Windows App SDK, sent through WNS | Notification portal, shown by the app itself |

</details>

<details>
<summary><b>🔍 Quality</b>: Analytics, Feature flags, Monitoring, App tests</summary>

| Feature | 🌐 Web | ⚛️ Expo | 🍎 Swift | 🤖 Kotlin | 🔀 KMP | 🐦 Flutter |
| --- | --- | --- | --- | --- | --- | --- |
| **Analytics** | PostHog JS | PostHog React Native | PostHog iOS | PostHog Android | PostHog KMP | PostHog Flutter |
| **Feature flags** | OpenFeature | OpenFeature | OpenFeature Swift | OpenFeature Kotlin | OpenFeature Kotlin (alpha) or PostHog KMP | PostHog Flutter |
| **Monitoring** | Sentry for Next.js | Sentry React Native | Sentry Apple | Sentry Android | Sentry KMP | Sentry Flutter |
| **App tests** | Playwright | Maestro | XCUITest | Compose UI tests | Shared Compose UI tests | integration_test |

**On the desktop**

| Feature | 💻 macOS | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- |
| **Analytics** | PostHog iOS (also made for macOS) | PostHog .NET | PostHog Rust |
| **Feature flags** | OpenFeature Swift | OpenFeature .NET | OpenFeature Rust |
| **Monitoring** | Sentry Apple | Sentry for WinUI | Sentry Rust |
| **App tests** | XCUITest | MSTest on the WinUI thread | GTK tests run by `cargo test` |

On Windows and Linux, the PostHog and OpenFeature versions are made for servers first, so the package has to add what an app needs, such as keeping events while offline.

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

### 🍎 Swift (iOS)

- If the app offers Google sign-in, it must also offer a login that lets people hide their email, such as Sign in with Apple ([guideline 4.8](https://developer.apple.com/app-store/review/guidelines/)).
- If people can create an account, they must be able to [delete it inside the app](https://developer.apple.com/support/offering-account-deletion-in-your-app).
- Digital content and subscriptions are sold with in-app purchase.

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

- Flutter draws its own widgets, on the phone as on the desktop, so they don't follow a system redesign by themselves: the UI kit has to do it.
- System features go through plugins, written in the language of each system.
- Most of the code to extract is already in Binko.

### 💻 macOS

- The package shares its logic with iOS, but needs menus, several windows, the menu bar and keyboard shortcuts instead of tabs and sheets.
- There are two ways to deliver an app, and [they don't give the same services](https://developer.apple.com/macos/distribution). The Mac App Store requires the sandbox and gives in-app purchase. A direct download is signed with a Developer ID and notarized by Apple, and handles its own payments and updates.
- Sign in with Apple [isn't available to apps downloaded directly](https://developer.apple.com/forums/thread/768236), so that version goes through the browser.

### 🪟 Windows

- Microsoft [recommends WinUI 3 with the Windows App SDK](https://learn.microsoft.com/en-us/windows/apps/get-started/windows-developer-faq) for a new desktop app, and C# in most cases.
- Apps are packaged as MSIX, for the Microsoft Store or a direct download. Several system features need this package to work.
- In the Microsoft Store, an app that isn't a game [can use its own payment](https://learn.microsoft.com/en-us/windows/apps/publish/store-policies), so the same Stripe checkout works in and out of the store.
- Sending notifications from a server [needs an Azure account](https://learn.microsoft.com/en-in/windows/apps/develop/notifications/push-notifications/push-quickstart). Notifications shown by the app itself don't.

### 🐧 Linux

- GTK accepts [several languages](https://developer.gnome.org/documentation/introduction/languages.html). Rust is chosen here because PostHog, Sentry and OpenFeature all have a Rust version.
- Flatpak runs the app in a sandbox. Files, links and notifications go through portals: the system asks the person, and the app only gets what was accepted.
- Passkeys have [no standard interface for native apps yet](https://fosdem.org/2026/schedule/event/credentials-for-linux-bringing-passkeys-to-linux), so sign-in goes through the browser.
- Flathub allows apps that ask for payment, if they [say so from the start](https://docs.flathub.org/docs/for-app-authors/requirements).

## Planned structure

```
electron-cli/
├── cli/                  the command that adds a feature to a project
├── tokens/               colours, type and spacing, exported for each platform
├── translations/         one source, exported to JSON, .xcstrings, strings.xml, ARB, .resw and .po
└── packages/
    └── auth/             one folder per feature
        ├── contract/     routes, types and states
        ├── server/
        ├── web/
        ├── expo/
        ├── swift/        shared logic, then ios/ and macos/ screens
        ├── kotlin/
        ├── kmp/
        ├── flutter/
        ├── windows/
        └── linux/
```

What the command could look like:

```bash
electron-cli add auth --platform expo
electron-cli add billing notifications --platform kmp
electron-cli add auth --platform macos windows linux
```

## Order of work

1. **Contracts, tokens and translations**, because every platform depends on them. The API also has to publish an OpenAPI description, so the Swift, Kotlin, Dart, C# and Rust clients can be generated.
2. **Extract what exists**: the web and Expo packages of Recursive, Singularity and Wellbeing, then the Flutter code of Binko.
3. **Sign-in, Billing and Notifications** in Swift and Kotlin Multiplatform: the three features that differ the most from one system to another.
4. **UI kit** in SwiftUI and Compose.
5. **macOS**, starting from Scheduler, because it shares its logic with iOS.
6. **Windows, then Linux**: UI kit, Sign-in and Billing first.
7. **The other features**, then the command line.

## Licence

This repository holds documentation only. Several of the web and Expo packages listed here come from the TurboStarter base, whose licence forbids sharing its source code with people who don't have one, so their code stays in private repositories.

---

_Written on 31 December 2026. The platform rules and versions come from the official documentation on that date._
