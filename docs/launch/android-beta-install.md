# Android beta: APK and install note

Build: **1.0.0 (build 1)**, built 6 December 2026 from `main` at `f5645eb`.
File: `build/beta/36-pics-1.0.0-beta.apk` (54 MB, git-ignored; rebuild with `flutter build apk --release`).

| Check | Result |
|---|---|
| Package | `com.ankit.thirtysixpics`, name "36 Pics" |
| Signed with | The upload key (`~/.android/36pics-upload.jks`), not the debug key. v2 signature verified |
| Certificate SHA-256 | `9a310e09c6367fdab2da5b766a6a36887e932e84ca212d2abc94c125ca308e72` |
| APK SHA-256 | `b235e908eff2346176519b95371f85185e908ba9bbcf68dc8d8ed6910cc7921a` |
| Android versions | 7.0 (API 24) and up |
| Permissions | Camera only. Storage permissions apply to Android 9 and below. No internet permission |
| ABIs | Universal APK: runs on any phone |

---

## For you (before sending)

1. **Share by link, not as an attachment.** WhatsApp and Gmail can block or rename `.apk` files. Upload the file to Google Drive (or Dropbox), set it to "Anyone with the link can view", and send the link. Telegram sends APKs as-is. Turn link sharing off when the beta ends.
2. **Send it only to people who replied.** The post said "reach out", so reply to each person with the message below.
3. **The app has not been tested on a real Android phone yet.** The message says so. Test it on one device first if you can (camera, save to Photos, develop timer after the app is closed).
4. **Updating:** a new APK signed with the same key installs over the old one and keeps rolls. Testers should not uninstall first.
5. **When Play goes live:** the Play version is re-signed with Google's key, so a sideloaded copy cannot be updated from Play. Tell testers to save their photos to Photos, uninstall the beta, then install from Play. Uninstalling deletes every roll in the app.
6. **iPhone friends:** no APK. They need TestFlight, which needs the $99 Apple Developer Program.

---

## Message to send (copy and paste)

> Hi! Thanks for offering to try 36 Pics. It's an early test version for Android, so expect rough edges, and you're one of the first people to use it.
>
> **Install (about 2 minutes)**
> 1. Open this link on your Android phone and download the file: `<LINK>`
> 2. Open the downloaded file (`36-pics-1.0.0-beta.apk`). If your phone says it can't install apps from this source, tap **Settings** and switch on **Allow from this source** for the app you used (Chrome, Drive or Files). Then go back and tap **Install**.
> 3. If Google Play Protect says "App not scanned" or "Unknown developer", tap **More details**, then **Install anyway**. That warning shows for any app that isn't from the Play Store yet.
> 4. Open **36 Pics** and allow camera access.
>
> **Try this**
> - Load a roll, name it and shoot a few photos. A full roll is 36, but you don't have to finish. On Home, tap **Abandon film** and the roll develops in 5 seconds.
> - Open the developed roll, then try **Save to Photos**.
> - Go to the person icon and set a longer develop time. Close the app and see whether it tells you when the roll is ready.
>
> **Tell me**
> - Your phone model and Android version
> - Anything that crashed, looked wrong or confused you
> - Whether you liked waiting for the roll, or it annoyed you
>
> A screenshot or a voice note is fine. Your photos stay on your phone, and the app has no internet access, so nothing is sent to me. Thank you!

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "App not installed" | Delete any older copy of 36 Pics first. The same app signed with a different key cannot install over it. If they had a debug build, this is why |
| "Can't install from this source" | Settings, Apps, special access, Install unknown apps. Allow it for the browser or file manager used |
| Play Protect blocks it with no "Install anyway" | Settings, Play Protect, turn off "Scan apps with Play Protect" temporarily, install, turn it back on |
| Camera is black | Check Settings, Apps, 36 Pics, Permissions, Camera. Ask for the phone model |
| Save to Photos fails | Ask for the Android version. Android 13 and up is the case still to be checked on a real phone |
| Downloaded file is `.apk.zip` or `.bin` | Rename it to end in `.apk` |

## Feedback log

| Tester | Phone, Android version | Findings |
|---|---|---|
| | | |
