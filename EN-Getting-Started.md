# Getting started

[Home](Home) · [Latviski](LV-Getting-Started)

Install the app for the device that will do the voting, sign in, then review the actions you want to allow. Keep only one active voter for your account.

This is an independent, unofficial project, with no GuruShots affiliation, endorsement or sponsorship. Automation may lead to account restrictions or suspension. No setup guarantees account safety or results.

## Choose a download

Use the [stable release page](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest) for stable downloads. The stable version identified for this guide is `1.15.7`. The [v1.15.8-beta.0 release page](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0) contains that beta's downloads.

This guide covers a development snapshot, which may contain changes absent from either download. Read [version coverage](Home#version-coverage), especially before using remote access.

Choose your operating system and processor architecture:

| Device | Download |
| --- | --- |
| Windows x64 | Portable `.exe` |
| macOS with Apple silicon | arm64 `.dmg` or `.app.zip` |
| Linux x64 | Matching `.AppImage` |
| Android 8 or later | `.apk` |

Full downloads include a local image model that helps check photo subjects. Lite downloads omit it, so automatic selection works without the visual check. Snap Turbo normally needs the model. A separate option allows simpler answers without it; read [Full and lite builds](EN-Desktop-Android-and-Web#full-and-lite-builds) before enabling that option. The model can make mistakes or be unable to judge a photo.

## Install on a computer

1. Download the asset from the intended release page.
2. On Windows, open the portable executable. On macOS, open the DMG or archive and move the app to Applications. On Linux, allow the AppImage to execute in the file's permissions, then open it.
3. Open the app and read the affiliation notice.

Downloads are not publisher-signed. Windows may show SmartScreen and macOS may show Gatekeeper. Check where the file came from before choosing to proceed.

If macOS blocks an app from an unidentified developer, first check its origin. If you decide to proceed, open System Settings → Privacy & Security after the blocked launch and use Open Anyway if macOS offers it. This creates an exception; it does not verify the app. Follow [Apple's instructions](https://support.apple.com/en-ie/102445) for your macOS version.

## Install on Android

1. Download the APK from the intended release page.
2. Open it and allow installation from the browser or file manager you used.
3. Grant notification permission and allow unrestricted battery use.
4. Check exact-alarm access in Android settings.

Android and device-vendor controls can still stop background work. See [platform limits](EN-Desktop-Android-and-Web).

## Sign in and choose session retention

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/login.png)

1. On the login screen, select your language and theme.
2. Enter your GuruShots email in Username and your password in Password.
3. Select Stay logged in if you want to retain the session, then click Login.

Session retention is off by default. With it off and automatic voting stopped, a later launch may ask you to sign in again. An armed Android voting session retains the session needed for background work.

The app stores an authentication token locally. Treat the app-data folder as private. Logout removes the current saved token, but does not erase all settings, logs or preserved files. See [data and privacy](EN-Troubleshooting-and-Data).

## Review before starting

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/overview.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/challenge-settings.png)

1. Click the top-bar cog, Settings. Open Application Settings and check Timezone. Daily clock schedules use this timezone; the default is Europe/Riga.
2. Open Core to review voting, Boost, Turbo and currency actions. Open Entries to review submission and joining. Open Timing Overrides for schedules and pauses.
3. Click Save. For a challenge that needs different behavior, open its card's cog, change its settings and click Save there.
4. On the main screen, click Start Auto Vote and check the first cycle's status. On desktop, choose Help → Logs from the application menu. On Android or a paired phone, use the document-shaped Logs button in the top bar to see what ran or was skipped.

Defaults do not mean that every action is off. Auto-Apply Boost and Auto-Earn Turbo are enabled by default. Ordinary Auto-Submit, Auto-Join, automatic key use, swaps and exposure fills are off. Emergency Submit is separately enabled with a five-minute window and can submit missing photos and apply available Boost or won Turbo.

To stop automatic actions for one challenge, open its card's cog → Core → General. Enable Manual Only and click Save. The card's explicit manual controls remain available.

## Keep one active voter

Do not let the computer and Android app vote independently for the same account at the same time. On the current voter, click Stop Auto Vote before starting on another device.

A paired phone is different: it controls the running desktop app. Closing the phone page does not stop that desktop voter. Closing the desktop window or allowing the computer to sleep prevents it from continuing normally.

Related: [Daily use](EN-Daily-Use) · [Examples](EN-Examples) · [Remote access](EN-Remote-Access)
