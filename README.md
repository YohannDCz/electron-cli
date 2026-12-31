# electron-cli

The [shared features](https://github.com/YohannDCz#shared-features) of my projects, turned into packages, with a native version for each platform.

🚧 **In creation.** This repository holds only this README for now: the list of packages to build, platform by platform. The goal is one command that adds a feature to a project, in the version made for its platform.

- [The rules](#the-rules)
- [Platforms](#platforms)
- [Packages to create](#packages-to-create)
- [How each feature is built, platform by platform](#how-each-feature-is-built-platform-by-platform)
- [What is specific to each platform](#what-is-specific-to-each-platform)
- [Planned structure](#planned-structure)
- [Building across the folders](#building-across-the-folders)
- [Order of work](#order-of-work)

## The rules

1. **One feature, one contract.** The API routes, the data types and the possible states (loading, error, offline) are written once. Every platform follows them.
2. **Native where it shows.** Sign-in, payments, notifications, file pickers and screens use what the platform itself provides.
3. **Shared where it doesn't.** Design tokens, translations and server code have one source, exported for each platform.
4. **Secrets stay on the server.** An app never holds an AI, email or database key.

## Platforms

### Native: one version for each system

| Target | Made with | Runs on | Screens | Delivered as | First project to use it |
| --- | --- | --- | --- | --- | --- |
| 🌐 **Web** | TypeScript, Next.js | Browser and server | React, Tailwind CSS | Workspace package (pnpm) | Recursive, Singularity, Wellbeing, Portfolio |
| 🍎 **iOS** | Swift | iOS, iPadOS | SwiftUI | Swift package | None yet |
| 💻 **macOS** | Swift | macOS | SwiftUI, AppKit where needed | The same Swift package as iOS, with its own screens | Scheduler |
| 🤖 **Android** | Kotlin | Android | Jetpack Compose, Material 3 | Android library (Maven) | None yet |
| 🪟 **Windows** | C#, .NET | Windows 10 and 11 | WinUI 3 (Windows App SDK) | NuGet package | None yet |
| 🐧 **Linux** | Rust | Any distribution, through Flatpak | GTK 4, libadwaita | Rust crate | None yet |

### Cross-platform: one version for several systems

| Target | Made with | Runs on | Screens | Delivered as | First project to use it |
| --- | --- | --- | --- | --- | --- |
| ⚛️ **Expo** | TypeScript, plus Swift and Kotlin modules | iOS, Android | React Native, Expo UI | Workspace package with an Expo config plugin | Recursive, Wellbeing, Wordy |
| 🔀 **Kotlin Multiplatform** | Kotlin | Android, iOS, desktop (JVM), web in beta | Compose Multiplatform, or native screens on top of shared logic | Maven library, plus an XCFramework in a Swift package for iOS | None yet |
| 🐦 **Flutter** | Dart, plus native plugins | iOS, Android, web, macOS, Windows, Linux | Flutter widgets | Dart package | Binko |
| 🦀 **Tauri** | Rust, plus the web package | macOS, Windows, Linux, then iOS and Android | The web screens, in the system's own web view | Tauri plugin (Rust crate and JavaScript package) | None yet |

### Which one for which app?

- **It lives in the system** (menu bar, tray, shortcuts, widgets): the native packages.
- **It already exists on the web**: Tauri for the desktop and Expo for the phone.
- **It already exists in Flutter or Kotlin Multiplatform**: the same package, which also runs on the desktop.
- **Android or Kotlin Multiplatform?** The logic goes in the Kotlin Multiplatform package. The Android package only adds what exists on Android alone: Compose screens, permissions and system services. Nothing is written twice.

## Packages to create

✅ already a package in one of my projects · 🟡 built inside an app, to extract · ⬜ to create · ➖ not needed on this platform

### Native

| Feature | Server | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sign-in** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Organizations** | ✅ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Billing** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Admin panel** | ✅ | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ |
| **AI** | ✅ | 🟡 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **API** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Database** | ✅ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Neon connection** | ✅ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Email** | ✅ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **File storage** | ✅ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Blog and legal pages** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Languages** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Analytics** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Feature flags** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Monitoring** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **UI kit** | ➖ | ✅ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Onboarding and paywall** | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Notifications** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Waitlist** | 🟡 | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Contact form** | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **App tests** | ➖ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

iOS and macOS share the same logic, but each has its own screens. On macOS, AI and the UI kit are already built inside Scheduler.

### Cross-platform

They all use the same server packages as the native versions.

| Feature | ⚛️ Expo | 🔀 KMP | 🐦 Flutter | 🦀 Tauri |
| --- | :---: | :---: | :---: | :---: |
| **Sign-in** | ✅ | ⬜ | 🟡 | ⬜ |
| **Organizations** | 🟡 | ⬜ | ⬜ | ⬜ |
| **Billing** | ✅ | ⬜ | 🟡 | ⬜ |
| **AI** | 🟡 | ⬜ | 🟡 | ⬜ |
| **API** | ✅ | ⬜ | ⬜ | ⬜ |
| **Database** | 🟡 | ⬜ | 🟡 | ⬜ |
| **File storage** | 🟡 | ⬜ | 🟡 | ⬜ |
| **Blog and legal pages** | ⬜ | ⬜ | ⬜ | ⬜ |
| **Languages** | ✅ | ⬜ | 🟡 | ⬜ |
| **Analytics** | ✅ | ⬜ | ⬜ | ⬜ |
| **Feature flags** | ✅ | ⬜ | ⬜ | ⬜ |
| **Monitoring** | ✅ | ⬜ | ⬜ | ⬜ |
| **UI kit** | ✅ | ⬜ | 🟡 | ⬜ |
| **Onboarding and paywall** | 🟡 | ⬜ | 🟡 | ⬜ |
| **Notifications** | 🟡 | ⬜ | 🟡 | ⬜ |
| **Contact form** | ⬜ | ⬜ | ⬜ | ⬜ |
| **App tests** | ⬜ | ⬜ | ⬜ | ⬜ |

On the phone and desktop side, **Database** means the storage on the device. **App tests** is the "Browser tests" feature, extended to apps.

## How each feature is built, platform by platform

<details open>
<summary><b>👤 Accounts and money</b>: Sign-in, Organizations, Billing, Onboarding and paywall</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **Sign-in** | Better Auth, passkeys in the browser (WebAuthn), session in a cookie | Sign in with Apple and passkeys, session in the Keychain | Passkeys (AuthenticationServices), Sign in with Apple in the Mac App Store version, session in the Keychain | Credential Manager: passkeys, Google and passwords in one sheet, session encrypted with the Keystore | Passkeys with Windows Hello (WebAuthn), Google and Apple in the browser, session in the Credential Locker | In the browser, then back to the app by a link, session in the system keyring (Secret Service) |
| **Organizations** | Pages, invitation by link | SwiftUI screens, Universal Links | SwiftUI windows, Universal Links | Compose screens, App Links | WinUI pages, invitation opened by an app link | libadwaita pages, invitation opened by an app link |
| **Billing** | Stripe Checkout | StoreKit 2 | StoreKit 2 in the Mac App Store, Stripe Checkout for a direct download | Google Play Billing Library | Stripe Checkout in the browser, or Microsoft Store purchases | Stripe Checkout in the browser |
| **Onboarding and paywall** | ➖ | SwiftUI pages, StoreKit views | Welcome window, StoreKit views | Compose pager | WinUI pages | libadwaita carousel |

**Cross-platform**

| Feature | ⚛️ Expo | 🔀 KMP | 🐦 Flutter | 🦀 Tauri |
| --- | --- | --- | --- | --- |
| **Sign-in** | Better Auth for Expo, Apple and Google modules, session in SecureStore | Shared session logic, each side calls its own system sheet | Apple and Google plugins, session in secure storage | In the browser, then back to the app by a link (deep-link plugin), session in the system keyring |
| **Organizations** | Screens, invitation opened by a deep link | Shared logic, Compose Multiplatform screens | Widgets, deep links | Web pages, invitation opened by a link |
| **Billing** | RevenueCat or Superwall | RevenueCat for Android and iOS, Stripe on desktop | RevenueCat | Stripe Checkout in the browser |
| **Onboarding and paywall** | Expo Router steps | Shared steps, RevenueCat paywalls | Page view | Web pages |

</details>

<details>
<summary><b>🗂️ Data and content</b>: API, Database, File storage, Blog and legal pages, Languages, AI, Contact form</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **API** | Hono typed client | Client generated by Swift OpenAPI Generator | Same generated client as iOS | Uses the KMP client | C# client generated from the OpenAPI description | Rust client generated from the OpenAPI description |
| **Database** (on the device) | ➖ | SwiftData | SwiftData | Room, DataStore | SQLite (Entity Framework Core) | SQLite (rusqlite) |
| **File storage** | File input, direct upload to S3 | PhotosPicker, background URLSession | File importer, drag and drop, URLSession | Photo Picker, WorkManager | File picker, drag and drop, HttpClient | File chooser portal, drag and drop |
| **Blog and legal pages** | Pages built from files | Markdown in SwiftUI | Markdown in SwiftUI | Markdown in Compose | Markdown in WinUI | Markdown in GTK |
| **Languages** | JSON (i18next) | String Catalog (`.xcstrings`) | String Catalog (`.xcstrings`) | `strings.xml` | Resource files (`.resw`) | gettext (`.po`) |
| **AI** | Vercel AI SDK, streamed chat | Streamed with URLSession | Streamed with URLSession | Streamed with Ktor | Streamed with HttpClient | Streamed over HTTP |
| **Contact form** | Page | SwiftUI form | SwiftUI form | Compose form | WinUI form | libadwaita form |

**Cross-platform**

| Feature | ⚛️ Expo | 🔀 KMP | 🐦 Flutter | 🦀 Tauri |
| --- | --- | --- | --- | --- |
| **API** | Same typed client | Ktor client | Generated Dart client | Same typed client as the web |
| **Database** (on the device) | SQLite (expo-sqlite) | Room for Android, iOS and desktop, DataStore for settings | SQLite (sqflite) | SQLite (SQL plugin) |
| **File storage** | Expo ImagePicker | Shared upload, picker of each system | image_picker | File picker and upload plugins |
| **Blog and legal pages** | Markdown screens | Shared Markdown screens | Markdown widgets | Web pages |
| **Languages** | JSON (i18next) | Compose resources | ARB files | Same JSON as the web |
| **AI** | Same AI SDK hooks | Shared stream, shared states | Streamed over HTTP | Same AI SDK hooks as the web |
| **Contact form** | Screen | Shared form logic | Form widget | Web form |

</details>

<details>
<summary><b>🎛️ Interface and system</b>: UI kit, Notifications</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **UI kit** | React, Tailwind CSS | SwiftUI | SwiftUI, AppKit where needed | Compose, Material 3 | WinUI 3, Fluent Design | GTK 4, libadwaita |
| **Notifications** | Web Push with a service worker | UserNotifications, sent through APNs | UserNotifications, sent through APNs | Firebase Cloud Messaging, one channel per type | App notifications of the Windows App SDK, sent through WNS | Notification portal, shown by the app itself |

**Cross-platform**

| Feature | ⚛️ Expo | 🔀 KMP | 🐦 Flutter | 🦀 Tauri |
| --- | --- | --- | --- | --- |
| **UI kit** | React Native primitives, Expo UI for native controls | Compose Multiplatform | Widgets and theme | Same React and Tailwind CSS kit as the web |
| **Notifications** | expo-notifications | Shared schedule, each side shows its own | flutter_local_notifications | Notification plugin, shown by the app itself |

</details>

<details>
<summary><b>🔍 Quality</b>: Analytics, Feature flags, Monitoring, App tests</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **Analytics** | PostHog JS | PostHog iOS | PostHog iOS (also made for macOS) | PostHog Android | PostHog .NET | PostHog Rust |
| **Feature flags** | OpenFeature | OpenFeature Swift | OpenFeature Swift | OpenFeature Kotlin | OpenFeature .NET | OpenFeature Rust |
| **Monitoring** | Sentry for Next.js | Sentry Apple | Sentry Apple | Sentry Android | Sentry for WinUI | Sentry Rust |
| **App tests** | Playwright | XCUITest | XCUITest | Compose UI tests | MSTest on the WinUI thread | GTK tests run by `cargo test` |

**Cross-platform**

| Feature | ⚛️ Expo | 🔀 KMP | 🐦 Flutter | 🦀 Tauri |
| --- | --- | --- | --- | --- |
| **Analytics** | PostHog React Native | PostHog KMP | PostHog Flutter | PostHog JS |
| **Feature flags** | OpenFeature | OpenFeature Kotlin (alpha) or PostHog KMP | PostHog Flutter | OpenFeature, as on the web |
| **Monitoring** | Sentry React Native | Sentry KMP | Sentry Flutter | Sentry for the page, Sentry Rust for the rest |
| **App tests** | Maestro | Shared Compose UI tests | integration_test | WebdriverIO |

On Windows and Linux, the PostHog and OpenFeature versions are made for servers first, so the package has to add what an app needs, such as keeping events while offline.

</details>

**Admin panel** and **Waitlist** stay on the web. **Email** and the **Neon connection** stay on the server, so they need no native version.

## What is specific to each platform

### Native systems

#### 🌐 Web

- The page is built on the server first, so packages must work without a browser until it is loaded.
- Payments go through Stripe, with no store in between.
- Sessions live in a cookie that scripts can't read.

#### 🍎 iOS (Swift)

- If the app offers Google sign-in, it must also offer a login that lets people hide their email, such as Sign in with Apple ([guideline 4.8](https://developer.apple.com/app-store/review/guidelines/)).
- If people can create an account, they must be able to [delete it inside the app](https://developer.apple.com/support/offering-account-deletion-in-your-app).
- Digital content and subscriptions are sold with in-app purchase.

#### 💻 macOS (Swift)

- The package shares its logic with iOS, but needs menus, several windows, the menu bar and keyboard shortcuts instead of tabs and sheets.
- There are two ways to deliver an app, and [they don't give the same services](https://developer.apple.com/macos/distribution). The Mac App Store requires the sandbox and gives in-app purchase. A direct download is signed with a Developer ID and notarized by Apple, and handles its own payments and updates.
- Sign in with Apple [isn't available to apps downloaded directly](https://developer.apple.com/forums/thread/768236), so that version goes through the browser.

#### 🤖 Android (Kotlin)

- Credential Manager replaces the older Google Sign-In, One Tap and Smart Lock tools.
- Since Android 13, notifications are off until the person accepts them, so the app has to ask at the right moment.
- Google Play only accepts recent versions of its billing library. Version 8 is accepted until 31 August 2027 and version 9 until 31 August 2028 ([calendar](https://developer.android.com/google/play/billing/deprecation-faq)), so the package starts on version 9.
- Screens must adapt to foldables and tablets, and to the system back gesture.

#### 🪟 Windows (C#)

- Microsoft [recommends WinUI 3 with the Windows App SDK](https://learn.microsoft.com/en-us/windows/apps/get-started/windows-developer-faq) for a new desktop app, and C# in most cases.
- Apps are packaged as MSIX, for the Microsoft Store or a direct download. Several system features need this package to work.
- In the Microsoft Store, an app that isn't a game [can use its own payment](https://learn.microsoft.com/en-us/windows/apps/publish/store-policies), so the same Stripe checkout works in and out of the store.
- Sending notifications from a server [needs an Azure account](https://learn.microsoft.com/en-in/windows/apps/develop/notifications/push-notifications/push-quickstart). Notifications shown by the app itself don't.

#### 🐧 Linux (Rust)

- GTK accepts [several languages](https://developer.gnome.org/documentation/introduction/languages.html). Rust is chosen here because PostHog, Sentry and OpenFeature all have a Rust version.
- Flatpak runs the app in a sandbox. Files, links and notifications go through portals: the system asks the person, and the app only gets what was accepted.
- Passkeys have [no standard interface for native apps yet](https://fosdem.org/2026/schedule/event/credentials-for-linux-bringing-passkeys-to-linux), so sign-in goes through the browser.
- Flathub allows apps that ask for payment, if they [say so from the start](https://docs.flathub.org/docs/for-app-authors/requirements).

### Cross-platform frameworks

#### ⚛️ Expo

- One TypeScript code for iOS and Android. When the system has something better, a small module written in Swift and Kotlin (Expo Modules API) brings it in.
- A package that needs a permission or a native setting ships a config plugin, so the project never edits the `ios` and `android` folders by hand.
- Native code needs a development build: it doesn't run in Expo Go.
- Expo Modules 2.0 is simpler to write but still in beta, from SDK 59. My projects are on SDK 58, so the packages start with the current version.

#### 🔀 Kotlin Multiplatform

- Common code goes in `commonMain`. What differs is declared with `expect` and written on each side with `actual`.
- Android, iOS and desktop are stable, for the logic and for Compose Multiplatform screens. The web version of Compose is in beta ([support table](https://kotlinlang.org/docs/multiplatform/supported-platforms.html)).
- iOS receives an XCFramework inside a Swift package. Swift export, which gives a cleaner Swift API, is in beta and needs iOS 18, so it comes later.
- Room covers Android, iOS and desktop but not the web.
- Desktop has no store billing, so it uses the web checkout.

#### 🐦 Flutter

- Flutter draws its own widgets, on the phone as on the desktop, so they don't follow a system redesign by themselves: the UI kit has to do it.
- System features go through plugins, written in the language of each system.
- Most of the code to extract is already in Binko.

#### 🦀 Tauri

- The app shows the web screens in the web view that the system already has, so it doesn't ship a browser. That view isn't the same everywhere (Chromium on Windows, WebKit on macOS and Linux), so each system has to be tested.
- The screens must be [exported as static files](https://v2.tauri.app/start/frontend/nextjs/): a Next.js page that needs its server doesn't work inside the app, and calls the API instead.
- Everything that touches the system is written in Rust, as a plugin. This Rust code can be shared with the native Linux packages.
- The app only gets the permissions it declares, plugin by plugin.
- Tauri also makes iOS and Android apps, but [some plugins are missing there](https://github.com/tauri-apps/plugins-workspace), so the phone stays on Expo.

## Planned structure

One folder per feature, and inside it one folder per platform.

```
electron-cli/
├── cli/                  the command that adds a feature to a project
├── tokens/               colours, type and spacing, exported for each platform
├── translations/         one source, exported to JSON, .xcstrings, strings.xml, ARB, .resw and .po
└── packages/
    └── auth/             one folder per feature
        ├── contract/     routes, types and states, shared by all
        ├── server/
        │
        ├── web/          native
        ├── apple/        shared Swift logic, then ios/ and macos/ screens
        ├── android/
        ├── windows/
        ├── linux/
        │
        ├── expo/         cross-platform
        ├── kmp/
        ├── flutter/
        └── tauri/
```

What the command could look like:

```bash
electron-cli add auth --platform ios macos
electron-cli add billing notifications --platform kmp
electron-cli build auth --platform tauri
```

## Building across the folders

Each platform folder is a package for its own build tool. One file at the root of the repository tells each tool which folders are its own, so the packages of a platform are built together even though they are spread over the features.

| Tool | File at the root | Folders it takes |
| --- | --- | --- |
| **pnpm** | `pnpm-workspace.yaml` | `packages/*/{contract,server,web,expo,tauri}` |
| **Swift Package Manager** | `Package.swift` | `packages/*/apple`, one target per folder |
| **Gradle** | `settings.gradle.kts` | `packages/*/{android,kmp}` |
| **.NET** | `electron-cli.slnx` | `packages/*/windows` |
| **Cargo** | `Cargo.toml` | `packages/*/{linux,tauri}` |
| **Dart** (3.11 or later) | `pubspec.yaml` | `packages/*/flutter` |

- **A folder can use** the contract of its feature, and the same platform in another feature: `billing/web` uses `auth/web`.
- **Four bridges between platforms** are allowed: `android` uses `kmp`, `tauri` uses `web`, `tauri` and `linux` share their Rust code, and `expo` can call Swift and Kotlin code.
- **The contract is written once** as an OpenAPI description, and each language gets its types from it.
- **Swift is the strict one:** its targets [can't leave the package folder](https://developer.apple.com/documentation/packagedescription/target/path), so `Package.swift` has to stay at the root.
- **Three machines are needed:** a Mac for iOS and macOS, Windows for WinUI, and Linux for the rest.

✅ Tried on 31 December 2026 with two small sample features, without screens: pnpm, Gradle, .NET, Cargo and Dart each built `billing` on top of `auth` across the folders. Swift Package Manager is still to try on a Mac.

## Order of work

1. **Contracts, tokens and translations**, because every platform depends on them. The API also has to publish an OpenAPI description, so the Swift, Kotlin, Dart, C# and Rust clients can be generated.
2. **Extract what exists**: the web and Expo packages of Recursive, Singularity and Wellbeing, then the Flutter code of Binko.
3. **Sign-in, Billing and Notifications** in Swift and Kotlin Multiplatform: the three features that differ the most from one system to another.
4. **UI kit** in SwiftUI and Compose.
5. **The desktop**: Tauri first, because it reuses the web packages, then macOS, starting from Scheduler.
6. **Windows, then Linux**: UI kit, Sign-in and Billing first.
7. **The other features**, then the command line.

## Licence

This repository holds documentation only. Several of the web and Expo packages listed here come from the TurboStarter base, whose licence forbids sharing its source code with people who don't have one, so their code stays in private repositories.

---

_Written on 31 December 2026. The platform rules and versions come from the official documentation on that date._
