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

### Copy by USB and install from Files

1. Unlock the phone and connect it to the computer with a USB cable that
   supports data. On the phone, tap the **Charging this device via USB**
   notification and choose **File transfer**. On the computer, open the
   phone's storage in your file manager and copy `app-debug.apk` to
   **Download**. If the phone only charges, try a different data cable.
2. Allow installs from the app that will open the APK. On Pixel-style Android
   (the project tests on a Pixel 5 emulator profile running Android 16 / API
   36), go to **Settings → Apps → Special app access → Install unknown apps**.
   Select **Files** (or your browser if you open the APK there) and turn on
   **Allow from this source**, then tap the APK in **Files → Downloads**.
   Android blocks these installs by default, so if you open the APK first,
   tap **Settings** in the prompt, turn on the same permission, and go back
   to the installer. Tap the APK again if the installer does not reopen.
   Menu names vary by manufacturer; if needed, search Settings for
   **Install unknown apps**.
3. If a Google Play Protect prompt appears during installation, read it. On
   some devices, **More details** shows the available choices. Choose
   **Install anyway** only for an APK you built yourself or received directly
   from the project owner. Keep Play Protect on. If it identifies the APK as
   harmful or the phone blocks the install without a way to continue, stop
   and check with the owner.
4. Confirm **Install** in the Android install dialog, if it is still shown.
   Some devices show **Install** before the Play Protect check, and some do
   not show a separate check. When installation finishes, tap **Open** or find
   **Use or Lose** in your app list.
5. Return to **Install unknown apps** and turn off **Allow from this source**
   for the app you enabled. This does not remove Use or Lose.

### Install with adb instead

1. On the phone, enable **USB debugging** in **Settings → System → Developer
   options**. If **Developer options** is hidden, go to **Settings → About
   phone**, tap **Build number** seven times, and return to Settings. Search
   Settings for **Developer options** if your phone uses a different menu.
2. Connect and unlock the phone. When asked to **Allow USB debugging**, approve
   only your own development computer. On that computer, check the connection:

   ```bash
   ~/Android/Sdk/platform-tools/adb devices
   ```

   Continue when your phone is listed as `device`. If it is `unauthorized`,
   unlock the phone and accept the prompt. If multiple devices are listed,
   disconnect the others or stop the emulator before continuing.
3. From `android/`, run the following commands. This method sends and
   installs the APK directly; you do not need to allow installs from Files.

   ```bash
   cd app/build/outputs/apk/debug
   ~/Android/Sdk/platform-tools/adb install -r app-debug.apk
   ```

   Wait for `Success`. The `-r` option replaces an existing compatible install
   without removing its data. If Android reports a signing conflict (for
   example, when switching from debug to a differently signed release APK),
   do not uninstall until you have verified a separate backup.
4. Open **Use or Lose** from the app list. Turn off **USB debugging** when you
   no longer need it.

### First launch and backups

1. On a fresh install, **Welcome to Use or Lose** offers **Set up leave year**
   to start a new ledger or **Restore backup** to open a saved JSON backup.
2. Finish setup or review and confirm the restore. Calendar opens with the
   new or restored leave year. See the [Android Operator Manual — First launch and local data](Operator-Manual-Android#1-first-launch-and-local-data)
   for the candidate walkthrough.

Use or Lose works offline and never sends your leave data anywhere on its own.
The working store is private to the app, in `noBackupFilesDir/useorlose`, not
in a shared folder. Android does not back up this store to the cloud.
**Uninstalling removes the store.** Before uninstalling, use **Settings →
Share backup** and verify that the JSON file is saved outside the app. Use
**Restore backup** after reinstalling. See [Back up, restore, or move a ledger](Operator-Manual-Android#7-back-up-restore-or-move-a-ledger).
