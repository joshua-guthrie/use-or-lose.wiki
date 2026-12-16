# Android development

The phone app is under active development in `android/` and is **not yet
published**. Status: the milestone board **I01–I20 is complete** (calendar,
editing, history, maintenance, expirations, parental, preferences, reports,
charts, share, share backup and restore). The release sits at the owner gate:
the Play test-track manifest draft is at `deliverables/0.1.0-test-draft.md`,
and nothing has been signed or uploaded. Remediation rounds for rows 6–9 and
the Leave Category terminology task are in progress — see the repository
passdown for the current list.

- The app is Kotlin + Jetpack Compose and runs the **same `src/useorlose/`
  accounting core** in-process via Chaquopy — no duplicated accounting code.
- The specification, mockups, acceptance cases and QA evidence live under
  `android/specification/`, `android/qa/` and `android/implementation/`.
- Build and test commands are in `android/README.md`.

Remaining before the owner gate: the rows 6–9 remediation rounds (shared
save safeguards, expirations and settings data, reports and charts, calendar
lifecycle and walkthrough), the Leave Category terminology change, and the
release rehearsal.

## Install a local build on a phone

> **Draft for the owner and developers.** Use or Lose for Android is
> unpublished. There is no Google Play Store listing, and the I20 Play
> test-track manifest is still a draft pending owner approval. These steps
> install a local build based on the `0.1.0-test-draft` candidate on your own
> phone, not a public release. Verify against the approved distribution build
> before publishing as instructions for operators.

The app requires **Android 8.0 or later** (API 26 or later). The current APK
supports `arm64-v8a` and `x86_64`. The application ID is
`com.westmouthbay.useorlose`.

### Build the APK

1. On the development computer, start at the root of your source checkout.
   See [Build and release](Admin-Manual-Build-and-Release#development-setup)
   for general development setup and the [Android development README](https://github.com/joshua-guthrie/use-or-lose/blob/master/android/README.md#open-and-run-in-android-studio)
   for Android SDK setup. Use JDK 21 and the repository's `.venv` with Python
   3.13.
2. Build the debug APK. The `JAVA_HOME` path below is for Ubuntu; change it if
   your JDK 21 is installed elsewhere.

   ```bash
   cd android
   export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
   export PATH="$PWD/../.venv/bin:$PATH"
   ./gradlew :app:assembleDebug
   ```

3. Find the APK at `app/build/outputs/apk/debug/app-debug.apk` under `android/`.
   Choose one of the two install methods below. If the owner later authorizes
   a signed release APK, use that file instead. The Play draft calls for an
   app bundle (`.aab`); that file is not a directly installable APK.

