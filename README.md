# StarterPack

The [shared features](https://github.com/YohannDCz#shared-features) of my projects, turned into packages, with a native version for each platform. Fifteen more packages serve the steps of the [D9 system](https://github.com/YohannDCz/YohannDCz/tree/main/d9), from the database to the stores.

🚧 **In creation.** This repository holds only this README for now: the list of packages to build, platform by platform. The goal is one command that adds a feature to a project, in the version made for its platform.

- [The rules](#the-rules)
- [Platforms](#platforms)
- [Packages to create](#packages-to-create)
- [Checked against the eight phases](#checked-against-the-eight-phases)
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

**With TypeScript screens**

| Target | Made with | Runs on | Screens | Delivered as | First project to use it |
| --- | --- | --- | --- | --- | --- |
| ⚛️ **Expo** | TypeScript, plus Swift and Kotlin modules | iOS, Android | React Native, Expo UI | Workspace package with an Expo config plugin | Recursive, Wellbeing, Wordy |
| ⚡ **Capacitor** | TypeScript, plus Swift and Kotlin plugins | iOS, Android, web | The web screens, in a web view | npm package with its native part | None yet |
| 🖥️ **React Native desktop** | TypeScript, plus Swift and C++ or C# modules | macOS, Windows | React Native, the same screens as Expo | Workspace package | None yet |
| 🧲 **Electron** | TypeScript, Node.js | macOS, Windows, Linux | The web screens, in a browser shipped with the app | Workspace package | None yet |
| 🦀 **Tauri** | Rust, plus the web package | macOS, Windows, Linux, then iOS and Android | The web screens, in the system's own web view | Tauri plugin (Rust crate and JavaScript package) | None yet |

**With their own language**

| Target | Made with | Runs on | Screens | Delivered as | First project to use it |
| --- | --- | --- | --- | --- | --- |
| 🔀 **Kotlin Multiplatform** | Kotlin | Android, iOS, desktop (JVM), web in beta | Compose Multiplatform, or native screens on top of shared logic | Maven library, plus an XCFramework in a Swift package for iOS | None yet |
| 🐦 **Flutter** | Dart, plus native plugins | iOS, Android, web, macOS, Windows, Linux | Flutter widgets | Dart package | Binko |
| 🔷 **.NET MAUI** | C#, .NET | iOS, Android, macOS, Windows | Native controls of each system | NuGet package | None yet |
| 🏝️ **Avalonia** | C#, .NET | Windows, macOS, Linux, iOS, Android, web | Avalonia controls, drawn by the framework | NuGet package | None yet |
| ⏭️ **Skip** | Swift | iOS, Android | SwiftUI, shown with Jetpack Compose on Android | Swift package | None yet |
| 🧩 **Qt** | C++, QML | Windows, macOS, Linux, iOS, Android, web | Qt Quick, drawn by the framework | CMake library | None yet |

The Electron framework is one target among the others.

### Which one for which app?

- **It lives in the system** (menu bar, tray, shortcuts, widgets): the native packages.
- **It already exists on the web**: Tauri for the desktop and Expo for the phone. Electron if the screens must look exactly the same on every computer, Capacitor to put the web pages on the phone as they are.
- **It already exists in Expo**: React Native desktop for macOS and Windows.
- **It already exists in Flutter or Kotlin Multiplatform**: the same package, which also runs on the desktop.
- **It already exists in Swift**: Skip for Android.
- **It already exists in C#**: .NET MAUI for the phone, Avalonia if it also needs Linux.
- **It starts from C++ code, or runs on a device other than a phone or a computer**: Qt.
- **Android or Kotlin Multiplatform?** The logic goes in the Kotlin Multiplatform package. The Android package only adds what exists on Android alone: Compose screens, permissions and system services. Nothing is written twice.

## Packages to create

✅ already a package in one of my projects · 🟡 built inside an app, to extract · ⬜ to create · ➖ not needed on this platform · 🆕 added after the [check against the eight phases](#checked-against-the-eight-phases)

The packages are grouped by type, in the order I build them. Of the 31, 16 are the shared features of my profile. The 15 others serve D9 steps: Code quality, Database, Neon connection, Languages, Contact form, Scheduled jobs, AI, Accessibility, Animations, Offline and lite version, Performance, App tests, Monitoring, SEO and sharing, and Delivery.

### Native

| Feature | Server | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 🧱 **1. Foundations** | | | | | | | |
| **Settings check** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Code quality** 🆕 | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Database** | ✅ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Neon connection** | ✅ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **API** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **UI kit** | ➖ | ✅ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Languages** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| 👤 **2. Accounts** | | | | | | | |
| **Email** | ✅ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Sign-in** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Organizations** | ✅ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Admin panel** | ✅ | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Activity log** | ⬜ | ⬜ | ➖ | ➖ | ➖ | ➖ | ➖ |
| 🗂️ **3. Content and contact** | | | | | | | |
| **File storage** | ✅ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Blog and legal pages** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Contact form** | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Notifications** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Scheduled jobs** 🆕 | 🟡 | 🟡 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **AI** | ✅ | 🟡 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| 🔍 **4. Quality** | | | | | | | |
| **Accessibility** 🆕 | ➖ | 🟡 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Animations** 🆕 | ➖ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Offline and lite version** 🆕 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Performance** 🆕 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **App tests** | ➖ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Monitoring** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Feature flags** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Analytics** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| 🚀 **5. Launch and growth** | | | | | | | |
| **SEO and sharing** 🆕 | ➖ | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Delivery** 🆕 | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Waitlist** | 🟡 | 🟡 | ➖ | ➖ | ➖ | ➖ | ➖ |
| **Billing** | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Onboarding and paywall** | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

iOS and macOS share the same logic, but each has its own screens. On macOS, AI, the UI kit and part of the accessibility are already built inside Scheduler, and so is an hourly refresh.

### Cross-platform

They all use the same server packages as the native versions.

**With TypeScript screens**

| Feature | ⚛️ Expo | ⚡ Capacitor | 🖥️ RN desktop | 🧲 Electron | 🦀 Tauri |
| --- | :---: | :---: | :---: | :---: | :---: |
| 🧱 **1. Foundations** | | | | | |
| **Settings check** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Code quality** 🆕 | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Database** | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **API** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **UI kit** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Languages** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| 👤 **2. Accounts** | | | | | |
| **Sign-in** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Organizations** | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| 🗂️ **3. Content and contact** | | | | | |
| **File storage** | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Blog and legal pages** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Contact form** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Notifications** | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Scheduled jobs** 🆕 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **AI** | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| 🔍 **4. Quality** | | | | | |
| **Accessibility** 🆕 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Animations** 🆕 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Offline and lite version** 🆕 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Performance** 🆕 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **App tests** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Monitoring** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Feature flags** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Analytics** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| 🚀 **5. Launch and growth** | | | | | |
| **Delivery** 🆕 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Billing** | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Onboarding and paywall** | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |

**With their own language**

| Feature | 🔀 KMP | 🐦 Flutter | 🔷 .NET MAUI | 🏝️ Avalonia | ⏭️ Skip | 🧩 Qt |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| 🧱 **1. Foundations** | | | | | | |
| **Settings check** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Code quality** 🆕 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Database** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **API** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **UI kit** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Languages** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| 👤 **2. Accounts** | | | | | | |
| **Sign-in** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Organizations** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| 🗂️ **3. Content and contact** | | | | | | |
| **File storage** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Blog and legal pages** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Contact form** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Notifications** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Scheduled jobs** 🆕 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **AI** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| 🔍 **4. Quality** | | | | | | |
| **Accessibility** 🆕 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Animations** 🆕 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Offline and lite version** 🆕 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Performance** 🆕 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **App tests** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Monitoring** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Feature flags** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Analytics** | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| 🚀 **5. Launch and growth** | | | | | | |
| **Delivery** 🆕 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Billing** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Onboarding and paywall** | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |

On the phone and desktop side, **Database** means the storage on the device. **App tests** is the "Browser tests" feature, extended to apps.

## Checked against the eight phases

My [GitHub profile](https://github.com/YohannDCz#project-status) follows each project through eight phases and 81 steps. Each step should be served by a package, a template, or nothing on purpose.

| Phase | Already covered | New package | Not a package |
| --- | --- | --- | --- |
| 🧭 **Drive** | | | The seven documents: templates<br>Name check, User tests: by hand |
| 📚 **Docs** | Legal notice, Privacy policy, Terms, Cookie policy: **Blog and legal pages** | | README, Setup, Architecture, Decisions, License, User help: templates<br>Linear: by hand |
| 🎨 **Design** | Design system, Empty states, Navigation, Responsive, Theming: **UI kit**<br>Tokens: the `tokens` folder | Animations: **Animations** | User flow, Mockups, Store visuals: made in Figma |
| 🌍 **Diversity** | i18n, RTL, Local formats: **Languages**<br>Compatibility, Orientation: **App tests** | A11y, Easy to tap, Large text: **Accessibility**<br>Reduced motion: **Animations**<br>Low connection: **Offline and lite version** | |
| 🛠️ **Develop** | Features: the 12 other features<br>Debug: **Monitoring**<br>E2E: **App tests** | Scheduled: **Scheduled jobs**<br>Lint & types, Unit, Integration, Coverage, Security, Updates: **Code quality**<br>Clean install: **Delivery** | |
| ✨ **Differentiate** | AI features: **AI**<br>Shortcuts, Undo, Sharing: **UI kit**<br>Newsletter: **Email** | Performance: **Performance**<br>SEO: **SEO and sharing**<br>Offline, Lite version: **Offline and lite version** | Refactoring: by hand |
| 🗄️ **Database** | Schema, Migrations, Seeds, Database rules, Fast queries, Populate, Export & delete: **Database**<br>Hosted, Backups: **Neon connection** | | |
| 🚀 **Deploy** | Monitoring, Status: **Monitoring**<br>Feedback: **Contact form**<br>Maintenance: **Feature flags** | Build, CI, Stores, Rollback: **Delivery** | Hosting, Domain, Spending limit: set for each project |

- **36 steps** were already covered by the first 21 packages. Some packages still have to grow for it: an import of real content, a data export and a speed check of the searches in Database, shortcuts, an undo and a share button in UI kit, a newsletter in Email, runs on earlier system and browser versions and with the phone on its side in App tests, and a maintenance page in Feature flags. The legal pages come with a structure to fill in, and each project writes its own text.
- **22 steps** had no package. Eight new ones cover them. With Settings check and Activity log, added later, that makes **31 packages**.
- **13 steps** are documents, so the command creates them from templates.
- **10 steps** stay by hand.

In the other direction, 12 features have no step of their own, because they are the code of the app itself: Sign-in, Organizations, Billing, Admin panel, API, File storage, Analytics, Onboarding and paywall, Notifications, Waitlist, Settings check and Activity log.

## How each feature is built, platform by platform

<details open>
<summary><b>🧱 1. Foundations</b>: Settings check, Code quality, Database, API, UI kit, Languages</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **Settings check** | Zod schema read at build time | Check of the build settings at start | Same check as iOS | Gradle check, `BuildConfig` | Options validation (.NET) | Typed settings (serde) |
| **Code quality** | oxlint, oxfmt, TypeScript, Vitest | swift-format, Swift Testing | swift-format, Swift Testing | Android Lint, ktlint, JUnit | .NET analyzers, dotnet format, MSTest | Clippy, rustfmt, cargo test |
| **Database** (on the device) | ➖ | SwiftData | SwiftData | Room, DataStore | SQLite (Entity Framework Core) | SQLite (rusqlite) |
| **API** | Hono typed client | Client generated by Swift OpenAPI Generator | Same generated client as iOS | Uses the KMP client | C# client generated from the OpenAPI description | Rust client generated from the OpenAPI description |
| **UI kit** | React, Tailwind CSS | SwiftUI | SwiftUI, AppKit where needed | Compose, Material 3 | WinUI 3, Fluent Design | GTK 4, libadwaita |
| **Languages** | JSON (i18next) | String Catalog (`.xcstrings`) | String Catalog (`.xcstrings`) | `strings.xml` | Resource files (`.resw`) | gettext (`.po`) |

**Cross-platform, with TypeScript screens**

| Feature | ⚛️ Expo | ⚡ Capacitor | 🖥️ RN desktop | 🧲 Electron | 🦀 Tauri |
| --- | --- | --- | --- | --- | --- |
| **Settings check** | Same Zod schema, in the app config | Same check as the web | Same check as Expo | Same check as the web | Same check as the web, and serde on the Rust side |
| **Code quality** | Same tools as the web | Same tools as the web | Same tools as the web | Same tools as the web | Web tools, plus Clippy and rustfmt |
| **Database** (on the device) | SQLite (expo-sqlite) | SQLite plugin | SQLite module | SQLite (better-sqlite3) | SQLite (SQL plugin) |
| **API** | Same typed client | Same typed client as the web | Same typed client as the web | Same typed client as the web | Same typed client as the web |
| **UI kit** | React Native primitives, Expo UI for native controls | Same React and Tailwind CSS kit as the web | Same kit as Expo, plus menus and shortcuts | Same React and Tailwind CSS kit as the web | Same React and Tailwind CSS kit as the web |
| **Languages** | JSON (i18next) | Same JSON as the web | JSON (i18next) | Same JSON as the web | Same JSON as the web |

**Cross-platform, with their own language**

| Feature | 🔀 KMP | 🐦 Flutter | 🔷 .NET MAUI | 🏝️ Avalonia | ⏭️ Skip | 🧩 Qt |
| --- | --- | --- | --- | --- | --- | --- |
| **Settings check** | Gradle check, shared with Android | Check of the `--dart-define` values at start | Options validation (.NET) | Options validation (.NET) | Same check as iOS | Check at start |
| **Code quality** | ktlint, kotlin.test | flutter_lints, dart format, flutter test | .NET analyzers, dotnet format, MSTest | .NET analyzers, dotnet format, MSTest | swift-format, Swift tests | clang-format, clang-tidy, Qt Test |
| **Database** (on the device) | Room for Android, iOS and desktop, DataStore for settings | SQLite (sqflite) | SQLite (Entity Framework Core) | SQLite (Entity Framework Core) | SQLite (skip-sql) | SQLite (Qt SQL) |
| **API** | Ktor client | Generated Dart client | C# client, shared with Windows | C# client, shared with Windows | Same Swift client as iOS | C++ client generated from the OpenAPI description |
| **UI kit** | Compose Multiplatform | Widgets and theme | MAUI controls | Avalonia themes | SwiftUI, Compose on Android | Qt Quick Controls |
| **Languages** | Compose resources | ARB files | Resource files (`.resx`) | Resource files (`.resx`) | String Catalog, as on iOS | Qt Linguist (`.ts`) |

</details>

<details>
<summary><b>👤 2. Accounts</b>: Sign-in, Organizations</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **Sign-in** | Better Auth, passkeys in the browser (WebAuthn), session in a cookie | Sign in with Apple and passkeys, session in the Keychain | Passkeys (AuthenticationServices), Sign in with Apple in the Mac App Store version, session in the Keychain | Credential Manager: passkeys, Google and passwords in one sheet, session encrypted with the Keystore | Passkeys with Windows Hello (WebAuthn), Google and Apple in the browser, session in the Credential Locker | In the browser, then back to the app by a link, session in the system keyring (Secret Service) |
| **Organizations** | Pages, invitation by link | SwiftUI screens, Universal Links | SwiftUI windows, Universal Links | Compose screens, App Links | WinUI pages, invitation opened by an app link | libadwaita pages, invitation opened by an app link |

**Cross-platform, with TypeScript screens**

| Feature | ⚛️ Expo | ⚡ Capacitor | 🖥️ RN desktop | 🧲 Electron | 🦀 Tauri |
| --- | --- | --- | --- | --- | --- |
| **Sign-in** | Better Auth for Expo, Apple and Google modules, session in SecureStore | Apple, Google and passkey plugins, session in secure storage | In the browser, session in the Keychain or the Credential Locker | In the browser, then back to the app by a link, session encrypted by safeStorage | In the browser, then back to the app by a link (deep-link plugin), session in the system keyring |
| **Organizations** | Screens, invitation opened by a deep link | Web pages, invitation opened by a link | Same screens as Expo, app links | Web pages, invitation opened by a link | Web pages, invitation opened by a link |

**Cross-platform, with their own language**

| Feature | 🔀 KMP | 🐦 Flutter | 🔷 .NET MAUI | 🏝️ Avalonia | ⏭️ Skip | 🧩 Qt |
| --- | --- | --- | --- | --- | --- | --- |
| **Sign-in** | Shared session logic, each side calls its own system sheet | Apple and Google plugins, session in secure storage | Passkeys (.NET 11), WebAuthenticator, session in SecureStorage | In the browser, then back to the app by a link, session in the keychain of each system | Same Swift code as iOS, Android side by skip-authentication-services and skip-keychain | In the browser (Qt Network Authorization), session in the keychain of each system |
| **Organizations** | Shared logic, Compose Multiplatform screens | Widgets, deep links | MAUI pages, app links | Avalonia pages, app links | Same SwiftUI screens as iOS, App Links | Qt Quick pages, app links |

</details>

<details>
<summary><b>🗂️ 3. Content and contact</b>: File storage, Blog and legal pages, Contact form, Notifications, Scheduled jobs, AI</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **File storage** | File input, direct upload to S3 | PhotosPicker, background URLSession | File importer, drag and drop, URLSession | Photo Picker, WorkManager | File picker, drag and drop, HttpClient | File chooser portal, drag and drop |
| **Blog and legal pages** | Pages built from files | Markdown in SwiftUI | Markdown in SwiftUI | Markdown in Compose | Markdown in WinUI | Markdown in GTK |
| **Contact form** | Page | SwiftUI form | SwiftUI form | Compose form | WinUI form | libadwaita form |
| **Notifications** | Web Push with a service worker | UserNotifications, sent through APNs | UserNotifications, sent through APNs | Firebase Cloud Messaging, one channel per type | App notifications of the Windows App SDK, sent through WNS | Notification portal, shown by the app itself |
| **Scheduled jobs** | Daily jobs on the server (Vercel Cron), pages refreshed on a timer | BackgroundTasks | NSBackgroundActivityScheduler | WorkManager | Background tasks of the Windows App SDK | Timer while the app is open |
| **AI** | Vercel AI SDK, streamed chat | Streamed with URLSession | Streamed with URLSession | Streamed with Ktor | Streamed with HttpClient | Streamed over HTTP |

**Cross-platform, with TypeScript screens**

| Feature | ⚛️ Expo | ⚡ Capacitor | 🖥️ RN desktop | 🧲 Electron | 🦀 Tauri |
| --- | --- | --- | --- | --- | --- |
| **File storage** | Expo ImagePicker | Camera and file plugins | File picker module | System file windows, drag and drop | File picker and upload plugins |
| **Blog and legal pages** | Markdown screens | Web pages | Markdown screens | Web pages | Web pages |
| **Contact form** | Screen | Web form | Same screen as Expo | Web form | Web form |
| **Notifications** | expo-notifications | Push and local notification plugins | One small module per system | Electron notifications, shown by the app itself | Notification plugin, shown by the app itself |
| **Scheduled jobs** | expo-background-task | Background Runner plugin | Timer while the app is open | Timer in the main process | Timer on the Rust side |
| **AI** | Same AI SDK hooks | Same AI SDK hooks as the web | Same AI SDK hooks as the web | Same AI SDK hooks as the web | Same AI SDK hooks as the web |

**Cross-platform, with their own language**

| Feature | 🔀 KMP | 🐦 Flutter | 🔷 .NET MAUI | 🏝️ Avalonia | ⏭️ Skip | 🧩 Qt |
| --- | --- | --- | --- | --- | --- | --- |
| **File storage** | Shared upload, picker of each system | image_picker | Media picker, file picker | File picker, drag and drop | Media picker (skip-kit) | File window, drag and drop |
| **Blog and legal pages** | Shared Markdown screens | Markdown widgets | Markdown pages | Markdown pages | Markdown in SwiftUI | Markdown in Qt Quick |
| **Contact form** | Shared form logic | Form widget | MAUI form | Avalonia form | SwiftUI form | Qt Quick form |
| **Notifications** | Shared schedule, each side shows its own | flutter_local_notifications | One small native part per system | One small native part per system | skip-notify | Tray messages on the desktop, a native part on the phone |
| **Scheduled jobs** | WorkManager and BackgroundTasks behind one shared interface | workmanager | System scheduler of each platform | Timer while the app is open | BackgroundTasks on iOS, WorkManager on Android | Timer while the app is open |
| **AI** | Shared stream, shared states | Streamed over HTTP | Streamed with HttpClient | Streamed with HttpClient | Same stream as iOS | Streamed with Qt Network |

</details>

<details>
<summary><b>🔍 4. Quality</b>: Accessibility, Animations, Offline and lite version, Performance, App tests, Monitoring, Feature flags, Analytics</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **Accessibility** | ARIA, keyboard, automatic checks | VoiceOver, Dynamic Type | VoiceOver, full keyboard access | TalkBack, Compose semantics | Narrator, UI Automation | Orca, GTK accessible roles |
| **Animations** | Motion and CSS, off with `prefers-reduced-motion` | SwiftUI, Reduce Motion | SwiftUI, Reduce Motion | Compose, follows the system animation setting | WinUI, follows the system animation setting | libadwaita, follows the system animation setting |
| **Offline and lite version** | Service worker, lighter pages when the browser asks to save data | SwiftData copy, Low Data Mode | SwiftData copy, Low Data Mode | Room copy, WorkManager, Data Saver | SQLite copy, metered connections | SQLite copy, metered connections |
| **Performance** | Lighthouse, Web Vitals | Instruments, MetricKit | Instruments | Macrobenchmark, Baseline Profiles | Windows Performance Analyzer | Sysprof |
| **App tests** | Playwright | XCUITest | XCUITest | Compose UI tests | MSTest on the WinUI thread | GTK tests run by `cargo test` |
| **Monitoring** | Sentry for Next.js | Sentry Apple | Sentry Apple | Sentry Android | Sentry for WinUI | Sentry Rust |
| **Feature flags** | OpenFeature | OpenFeature Swift | OpenFeature Swift | OpenFeature Kotlin | OpenFeature .NET | OpenFeature Rust |
| **Analytics** | PostHog JS | PostHog iOS | PostHog iOS (also made for macOS) | PostHog Android | PostHog .NET | PostHog Rust |

**Cross-platform, with TypeScript screens**

| Feature | ⚛️ Expo | ⚡ Capacitor | 🖥️ RN desktop | 🧲 Electron | 🦀 Tauri |
| --- | --- | --- | --- | --- | --- |
| **Accessibility** | Labels and roles for VoiceOver and TalkBack | Same as the web | Labels and roles for VoiceOver and Narrator | Same as the web | Same as the web |
| **Animations** | Reanimated and its reduced motion setting | Same as the web | React Native Animated | Same as the web | Same as the web |
| **Offline and lite version** | SQLite copy, expo-network | SQLite plugin, network plugin | SQLite copy | SQLite copy, lighter web pages | SQL plugin, lighter web pages |
| **Performance** | Start-up time and smooth lists | Web tools, plus start-up time | Start-up time and memory | Web tools, plus memory and start-up time | Web tools, plus start-up time |
| **App tests** | Maestro | Playwright on the pages, Maestro on the phone | Appium | Playwright | WebdriverIO |
| **Monitoring** | Sentry React Native | Sentry Capacitor | Sentry React Native, to be tested on the desktop | Sentry Electron | Sentry for the page, Sentry Rust for the rest |
| **Feature flags** | OpenFeature | OpenFeature, as on the web | OpenFeature | OpenFeature, as on the web | OpenFeature, as on the web |
| **Analytics** | PostHog React Native | PostHog JS | PostHog React Native, to be tested on the desktop | PostHog JS | PostHog JS |

**Cross-platform, with their own language**

| Feature | 🔀 KMP | 🐦 Flutter | 🔷 .NET MAUI | 🏝️ Avalonia | ⏭️ Skip | 🧩 Qt |
| --- | --- | --- | --- | --- | --- | --- |
| **Accessibility** | Compose semantics | Semantics widgets | Semantic properties | Automation peers | SwiftUI labels for VoiceOver and TalkBack | Accessible properties |
| **Animations** | Compose animations | Flutter animations, Lottie | MAUI animations, Lottie | Avalonia animations | SwiftUI animations, Lottie (skip-motion) | Qt Quick animations |
| **Offline and lite version** | Room copy, Ktor cache | sqflite copy, connectivity_plus | SQLite copy, connectivity check | SQLite copy | SQLite copy | SQLite copy, network information |
| **Performance** | The tools of each system | Flutter DevTools | dotnet-trace, start-up time | dotnet-trace, start-up time | Instruments, Android Studio profiler | QML Profiler |
| **App tests** | Shared Compose UI tests | integration_test | Appium | Avalonia headless tests | Swift tests run on both systems (SkipUnit) | Qt Test |
| **Monitoring** | Sentry KMP | Sentry Flutter | Sentry for .NET MAUI | Sentry .NET | Sentry (skip-sentry) | Sentry Native, with its Qt guide |
| **Feature flags** | OpenFeature Kotlin (alpha) or PostHog KMP | PostHog Flutter | OpenFeature .NET | OpenFeature .NET | PostHog (skip-posthog) | PostHog web API |
| **Analytics** | PostHog KMP | PostHog Flutter | PostHog .NET | PostHog .NET | PostHog (skip-posthog) | PostHog web API |

On Windows and Linux, the PostHog and OpenFeature versions are made for servers first, so the package has to add what an app needs, such as keeping events while offline.

</details>

<details>
<summary><b>🚀 5. Launch and growth</b>: Delivery, Billing, Onboarding and paywall</summary>

**Native**

| Feature | 🌐 Web | 🍎 iOS | 💻 macOS | 🤖 Android | 🪟 Windows | 🐧 Linux |
| --- | --- | --- | --- | --- | --- | --- |
| **Delivery** | GitHub Actions, Vercel | TestFlight, App Store | Mac App Store, or notarized download with Sparkle for updates | App bundle, Google Play tracks | MSIX, Microsoft Store, winget | Flatpak, Flathub |
| **Billing** | Stripe Checkout | StoreKit 2 | StoreKit 2 in the Mac App Store, Stripe Checkout for a direct download | Google Play Billing Library | Stripe Checkout in the browser, or Microsoft Store purchases | Stripe Checkout in the browser |
| **Onboarding and paywall** | ➖ | SwiftUI pages, StoreKit views | Welcome window, StoreKit views | Compose pager | WinUI pages | libadwaita carousel |

**Cross-platform, with TypeScript screens**

| Feature | ⚛️ Expo | ⚡ Capacitor | 🖥️ RN desktop | 🧲 Electron | 🦀 Tauri |
| --- | --- | --- | --- | --- | --- |
| **Delivery** | EAS Build, Submit and Update | App Store and Google Play | Mac App Store or notarized download, MSIX | Electron Forge, updater on macOS and Windows | Tauri bundler and updater plugin |
| **Billing** | RevenueCat or Superwall | RevenueCat | Stripe Checkout in the browser | Stripe Checkout in the browser | Stripe Checkout in the browser |
| **Onboarding and paywall** | Expo Router steps | Web pages, RevenueCat paywalls | Same steps as Expo | Web pages | Web pages |

**Cross-platform, with their own language**

| Feature | 🔀 KMP | 🐦 Flutter | 🔷 .NET MAUI | 🏝️ Avalonia | ⏭️ Skip | 🧩 Qt |
| --- | --- | --- | --- | --- | --- | --- |
| **Delivery** | The store of each system | Flutter build, then the store of each system | The store of each system | One package per system | App Store and Google Play | Qt deployment tools, one package per system |
| **Billing** | RevenueCat for Android and iOS, Stripe on desktop | RevenueCat | Store library of each phone, Stripe Checkout on Windows | Stripe Checkout in the browser on the desktop | RevenueCat (skip-revenue) | Stripe Checkout in the browser on the desktop |
| **Onboarding and paywall** | Shared steps, RevenueCat paywalls | Page view | Carousel | Carousel | Same SwiftUI pages as iOS | Swipe view |

</details>

**Admin panel**, **Activity log**, **Waitlist** and **SEO and sharing** (sitemap, page descriptions, sharing images) stay on the web. The share button of the apps is part of the **UI kit**. **Email** and the **Neon connection** stay on the server, so they need no native version.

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

#### ⚡ Capacitor

- It puts the web pages in a phone app. Everything that touches the phone goes through a plugin, written in Swift and Kotlin.
- As with Tauri, the pages must be exported as static files.
- Version 8 uses the [Swift Package Manager by default](https://ionic.io/blog/announcing-capacitor-8), so its iOS part fits with the other Swift packages.

#### 🖥️ React Native desktop

- Microsoft makes React Native for macOS and Windows. The screens of the Expo packages can be reused, but the Expo modules made for the phone need a replacement.
- Both follow React Native with a delay: [0.85 for Windows](https://devblogs.microsoft.com/react-native/react-native-windows-v0-85-is-here/) and [0.83 for macOS](https://github.com/microsoft/react-native-macos) at the end of 2026. The packages must work with both versions.
- There is no Linux version.

#### 🧲 Electron

- The app ships its own browser, so the screens look the same on every computer. In exchange, it is heavier than Tauri.
- That browser has to be kept up to date: a major version comes out about every eight weeks, and only [the latest three](https://endoflife.date/electron) are supported.
- The pages must stay separate from the code that touches the system, as the [security guide](https://electronjs.org/docs/latest/tutorial/security) asks.
- The built-in updater works on [macOS and Windows](https://electronjs.org/docs/latest/api/auto-updater). On Linux, updates go through Flatpak.

#### 🦀 Tauri

- The app shows the web screens in the web view that the system already has, so it doesn't ship a browser. That view isn't the same everywhere (Chromium on Windows, WebKit on macOS and Linux), so each system has to be tested.
- The screens must be [exported as static files](https://v2.tauri.app/start/frontend/nextjs/): a Next.js page that needs its server doesn't work inside the app, and calls the API instead.
- Everything that touches the system is written in Rust, as a plugin. This Rust code can be shared with the native Linux packages.
- The app only gets the permissions it declares, plugin by plugin.
- Tauri also makes iOS and Android apps, but [some plugins are missing there](https://github.com/tauri-apps/plugins-workspace), so the phone stays on Expo.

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

#### 🔷 .NET MAUI

- It uses the native controls of each system: iOS, Android, macOS and Windows.
- Linux isn't supported by Microsoft. Avalonia is preparing [a version for Linux and the browser](https://avaloniaui.net/blog/maui-avalonia-preview-1), still in preview.
- The logic is shared with the Windows package, because both are in C#.

#### 🏝️ Avalonia

- It draws its own controls, so an app looks the same everywhere, and it covers [the six systems](https://docs.avaloniaui.net/docs/supported-platforms), Linux included.
- It also shares its C# logic with the Windows package.

#### ⏭️ Skip

- It turns the iOS package into an Android app: SwiftUI screens are shown with Jetpack Compose. It has been [free and open source](https://www.infoq.com/news/2026/01/swift-skip-open-sourced) since January 2026.
- It only accepts Swift packages, and fits new apps better than existing ones.
- PostHog, Sentry, RevenueCat and Lottie already have [their module](https://skip.dev/docs/modules/).

#### 🧩 Qt

- It suits apps written in C++ and devices such as screens in a car or a machine.
- The free licence asks for [conditions that some app stores may not allow](https://www.qt.io/development/open-source-lgpl-obligations), so a closed app on the phone may need the paid licence.

## Planned structure

One folder per feature, and inside it one folder per platform.

```
starterpack/
├── cli/                  the command that adds a feature to a project
├── tokens/               colours, type and spacing, exported for each platform
├── translations/         one source, exported to JSON, .xcstrings, strings.xml, ARB, .resw, .resx, .po and .ts
├── templates/            outlines of the Drive and Docs documents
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
        ├── expo/         cross-platform, TypeScript screens
        ├── capacitor/
        ├── rn-desktop/
        ├── electron/
        ├── tauri/
        │
        ├── kmp/          cross-platform, own language
        ├── flutter/
        ├── maui/
        ├── avalonia/
        ├── skip/
        └── qt/
```

What the command could look like:

```bash
starterpack add auth --platform ios macos
starterpack add billing notifications --platform kmp
starterpack build auth --platform tauri
```

## Building across the folders

Each platform folder is a package for its own build tool. One file at the root of the repository tells each tool which folders are its own, so the packages of a platform are built together even though they are spread over the features.

| Tool | File at the root | Folders it takes |
| --- | --- | --- |
| **pnpm** | `pnpm-workspace.yaml` | `packages/*/{contract,server,web,expo,capacitor,rn-desktop,electron,tauri}` |
| **Swift Package Manager** | `Package.swift` | `packages/*/{apple,skip}`, one target per folder |
| **Gradle** | `settings.gradle.kts` | `packages/*/{android,kmp}` |
| **.NET** | `starterpack.slnx` | `packages/*/{windows,maui,avalonia}` |
| **Cargo** | `Cargo.toml` | `packages/*/{linux,tauri}` |
| **Dart** (3.11 or later) | `pubspec.yaml` | `packages/*/flutter` |
| **CMake** | `CMakeLists.txt` | `packages/*/qt` |

- **A folder can use** the contract of its feature, and the same platform in another feature: `billing/web` uses `auth/web`.
- **A few bridges between platforms** are allowed, so nothing is written twice:
  - `tauri`, `electron` and `capacitor` use `web`
  - `rn-desktop` uses `expo`
  - `android` uses `kmp`
  - `skip` uses `apple`
  - `maui` and `avalonia` share their C# code with `windows`
  - `tauri` shares its Rust code with `linux`
- **The contract is written once** as an OpenAPI description, and each language gets its types from it.
- **Swift is the strict one:** its targets [can't leave the package folder](https://developer.apple.com/documentation/packagedescription/target/path), so `Package.swift` has to stay at the root.
- **Three machines are needed:** a Mac for iOS and macOS, Windows for WinUI, and Linux for the rest.

✅ Tried on 31 December 2026 with two small sample features, almost without screens: pnpm, Gradle, .NET (Avalonia included), Cargo, Dart and CMake each built `billing` on top of `auth` across the folders. Swift Package Manager, which also builds Skip, is still to try on a Mac.

## Order of work

1. **Contracts, tokens and translations**, because every platform depends on them. The API also has to publish an OpenAPI description, so the Swift, Kotlin, Dart, C#, Rust and C++ clients can be generated.
2. **Extract what exists**, starting with Code quality because every package uses it: the web and Expo packages of Recursive, Singularity and Wellbeing, then the Flutter code of Binko.
3. **Sign-in, Billing and Notifications** in Swift and Kotlin Multiplatform: the three features that differ the most from one system to another.
4. **UI kit** in SwiftUI and Compose.
5. **The desktop**: Tauri first, because it reuses the web packages, then macOS, starting from Scheduler.
6. **Windows, then Linux**: UI kit, Sign-in and Billing first.
7. **The other features**, then the command line.
8. **On demand**: Capacitor, React Native desktop, Electron, .NET MAUI, Avalonia, Skip and Qt. None of my projects uses them yet, so each one starts with the first project that needs it.

## Licence

This repository holds documentation only. Several of the web and Expo packages listed here come from the TurboStarter base, whose licence forbids sharing its source code with people who don't have one, so their code stays in private repositories.

---

_Written on 31 December 2026. The platform rules and versions come from the official documentation on that date._
