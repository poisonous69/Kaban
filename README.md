# KABaNata Launcher (Android)

A home-screen launcher themed like the KABaNata website: PUP maroon and gold, the Marcellus and IBM Plex Mono fonts,
the website's quick-links strip, a P.R.I.N.C.E.S.S. shortcut, a dock and an all-apps drawer.

**Status:** this project was written and checked for XML validity, resource references and Kotlin syntax, but it
has **not been compiled or run on a device** (the Android SDK was not available where it was written).
Expect to fix, at most, small version or lint messages on the first build.

## What it does
- **Home screen**: PUP seal + KABaNata wordmark, big clock and date, the **P.R.I.N.C.E.S.S.** card (opens `princess.pupkaban.com`),
  six **quick-link tiles** (same links and colours as the website strip), and chips for Tutorial, Tools & Resources, Videos, Offices, Roadmap, About.
- **Dock** (5 apps): starts with phone, messages, browser, camera; long-press any app to add or remove it.
- **All apps**: swipe up from the bottom (or tap "All apps") for the drawer with search. Press the keyboard's search key to open the first match.
  Long-press an app for *Add to dock / App info / Uninstall*.
- Links open in a maroon-themed Chrome Custom Tab. **No permissions** are requested and the app itself uses no internet.

## Build and run
1. Install **Android Studio** (Koala 2024.1.1 or newer). It includes the JDK 17 this project needs.
2. **File > Open** and choose the `KabanataLauncher` folder. Wait for the Gradle sync (it downloads Gradle 8.7 and the libraries).
3. Plug in an Android phone (Android 8.0 / API 26 or newer, USB debugging on) or start an emulator, then press **Run**.
4. Press the phone's **Home** button, pick **KABaNata**, and choose **Always** to make it your default home screen.
   To go back: Settings > Apps > Default apps > Home app.

If Android Studio offers the *Android Gradle Plugin Upgrade Assistant*, accepting it is fine.
Command line users: run `gradle wrapper` once in this folder to create `gradlew`.

## Get an APK without installing Android Studio
The project includes `.github/workflows/build-apk.yml`. Put the folder in a GitHub repository, open the **Actions** tab,
choose **Build APK** and press **Run workflow**. About 5 minutes later, download `KabanataLauncher-debug-apk` from the
run's *Artifacts* section and unzip it to get `app-debug.apk`. Install it on a phone that allows "install unknown apps".
(This workflow has not been run yet either; if it fails, the log shows the exact line to fix.)

## Use your website images
Copy files from your website's `assets/` folder into `app/src/main/assets/` **with the same names**. No code changes:

| File | Used for |
|---|---|
| `pup-seal.webp` | the seal in the header |
| `avatar.png` | P.R.I.N.C.E.S.S. avatar on the Ask card |
| `image_0.png` | campus photo, faintly behind the home screen (optional) |
| `campus-wallpaper.jpg` | used instead of `image_0.png` if present (optional) |

Until you add them, drawn placeholders are used.

## Customise
- **Colours**: `app/src/main/res/values/colors.xml` (same values as `css/style.css`).
- **Quick links and chips**: `Links.kt`. Set `RAINBOW = false` when the gender-awareness campaign ends to get maroon and gold tiles.
- **Text**: `app/src/main/res/values/strings.xml`.
- **App icon**: `ic_launcher_foreground.xml` (a PUP-style star). Replace it with your own logo if you like.
- **App id / name**: `applicationId` in `app/build.gradle.kts`, `app_name` in `strings.xml`.

## Share it with colleagues
**Build > Generate Signed App Bundle / APK > APK**, create a keystore (keep it safe), then send the APK.
Colleagues must allow "install unknown apps" for whichever app opens it. Publishing on Google Play is a separate process
with its own policies, and you should confirm you may use the PUP seal and name there.

## Known limits (first version)
Portrait only. No home-screen widgets, folders, notification badges, icon packs or themed icons.
Apps from a work profile are not listed. The dock holds 5 apps.

## Licences
Fonts are open source under the SIL Open Font License: Marcellus and IBM Plex Mono (see `licenses/`).
