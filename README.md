# AREE - Welcome to my world

**Status: source code complete, not yet compiled.** No APK has been built or run on a phone.
The first cloud build is the first real compile; if it fails, copy the red error lines back to Claude.

## Get the APK (no Android Studio needed)
1. Create a free account on github.com and a **Private** repository.
2. Unzip this project. Upload everything inside the `AREE` folder (including the hidden `.github` folder;
   on Windows/Mac enable "show hidden files"). GitHub Desktop is the easiest way to upload all folders.
3. Open the **Actions** tab, choose **Build AREE APK**, and wait for the green tick (about 5-10 minutes).
   If nothing is listed, the `.github` folder did not upload.
4. Open that run, download **AREE-apk**, unzip it, and copy `app-release.apk` to your phone.
5. Open it on the phone and allow "Install unknown apps" when asked. Needs Android 8.0 or newer.

## Or use Android Studio
Open the `AREE` folder, let it sync (JDK 17 or newer), then Run, or Build > Build APK(s).
Command line: `./gradlew testDebugUnitTest assembleDebug assembleRelease`
Output: `app/build/outputs/apk/`.

## Keep safe
`aree.keystore` and `keystore.properties` sign your app. Keep them private and keep a copy.
Updates signed with the same key install over the old app without losing data. Never uninstall to update.

## Implemented (untested on a device)
- Typing welcome screen, dashboard, light/dark themes, transitions, bounce and entrance animations, reduced motion
- Daily check-in: 5 prayers, gym with rest day, Sabaq/Sabqi/Manzil/Revision, custom activities, past-date editing
- Current and longest streaks, monthly progress with chart and comparison, calendar
- Separate app lock and gallery lock: PIN, password, fingerprint, PIN + fingerprint, recovery code, retry delay
- Changing or removing a lock asks for the current one first
- 36 editable notification messages, categories, random or in order, up to 3 a day, quiet hours, test button
- Original cartoon cats on welcome, dashboard, lock and empty screens; logo on the welcome screen
- Mood calendar
- Encrypted gallery: import, albums, zoom, swipe, video, details, Recently Deleted (never auto-purged)
- Music: local songs, artwork, background playback, notification / lock-screen / headset controls
- Poetry, notes, goals, mood journal
- Daily reminder (default 10 PM, off until you turn it on), survives reboot
- Password-encrypted backup and restore

## Choices and limits
- **Google Drive:** backup works through Android's file window, where you can choose Drive. There is no
  direct Drive API sign-in. That needs your own Google Cloud project, an OAuth Android client
  (package `com.aree.personal` + your key's SHA-1) and extra code.
- Songs and lock settings are not in backups.
- Version 1.1 changes were not compiled: only the streak and reminder logic tests were run.
- Importing copies media into AREE. The originals stay in your phone gallery until you delete them.
- A recovery code removes the old lock so you can set a new one. Lose both and the only way in is
  clearing app data, which erases everything.
- Reminders can arrive a few minutes late.
- A poem or note is saved when you press Save or Back. If Android kills the app mid-edit, unsaved text may be lost.
- Built-in activities can be disabled but not renamed or deleted.
- Fonts: DM Sans and Lora, both SIL Open Font Licence. Lora stands in for Playfair Display.

## Test checklist on your phone
- [ ] Mark Fajr Done, then Dhuhr; Fajr stays Done. Close and reopen: both remain.
- [ ] Edit yesterday; streaks update.
- [ ] Add, rename, disable, enable and delete a custom activity.
- [ ] Set each lock type; wrong PIN is refused; recovery code works.
- [ ] Gallery: add photo and video, swipe, zoom, delete, restore, erase.
- [ ] Music: play, skip, lock the phone, use notification controls.
- [ ] Back button and back gesture on every screen; double back on the dashboard exits.
- [ ] Back up, change something, restore. Try airplane mode.
- [ ] Turn the reminder on for a few minutes ahead, lock the phone and wait.
- [ ] Add, edit, disable and delete a notification message; press its test button.
- [ ] Set different app and gallery PINs; neither opens the other.
