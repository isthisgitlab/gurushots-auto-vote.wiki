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
| macOS or Linux terminal | Matching CLI executable |

There is no Windows CLI download. Full builds include the local image model. Lite builds omit it and its runtime, so automatic selection works without the visual check. Snap Turbo needs model support unless its explicit no-model option is enabled. The model can make mistakes or abstain.

## Install on a computer

1. Download the asset from the intended release page.
2. On Windows, open the portable executable. On macOS, open the DMG or archive and move the app to Applications. On Linux, allow the AppImage to execute in the file's permissions, then open it.
3. Open the app and read the affiliation notice.

Downloads are not publisher-signed. Windows may show SmartScreen and macOS may show Gatekeeper. Check where the file came from before choosing to proceed.

If you choose to remove quarantine from the downloaded macOS app, the command for the standard Applications location is:

```sh
xattr -rd com.apple.quarantine /Applications/GuruShotsAutoVote.app
```

This removes the quarantine flag from that app. It does not verify the download or make it trustworthy.

## Install on Android

1. Download the APK from the intended release page.
2. Open it and allow installation from the browser or file manager you used.
3. Grant notification permission and allow unrestricted battery use.
4. Check exact-alarm access in Android settings.

Android and device-vendor controls can still stop background work. See [platform limits](EN-Desktop-Android-and-Web).

## Sign in and choose session retention

1. Select your language and theme.
2. Enter your GuruShots email and password in the login screen.
3. Choose whether to remember the login, then sign in.

Session retention is off by default. With it off and automatic voting stopped, a later launch may ask you to sign in again. An armed Android voting session retains the session needed for background work.

The app stores an authentication token locally. Treat the app-data folder as private. Logout removes the current saved token, but does not erase all settings, logs or preserved files. See [data and privacy](EN-Troubleshooting-and-Data).

## Review before starting

1. Open Settings and confirm the timezone. Daily clock schedules use the app timezone, whose default is `Europe/Riga`.
2. Review voting, Boost, Turbo, submission and currency settings.
3. Open each challenge's settings if it needs different behavior.
4. Start auto-vote and inspect the first cycle's status and logs.

Defaults do not mean that every action is off. Auto-Apply Boost and Auto-Earn Turbo are enabled by default. Ordinary Auto-Submit, Auto-Join, automatic key use, swaps and exposure fills are off. Emergency Submit is separately enabled with a five-minute window and can submit missing photos and apply available Boost or won Turbo.

Use Manual Only on a challenge if you want its automatic actions stopped. Its explicit manual controls remain available.

## Keep one active voter

Do not start the desktop app, CLI and Android voter together for the same account. Stop the current voter before moving to another device.

A paired phone is different: it controls the running desktop app. Closing the phone page does not stop that desktop voter. Closing the desktop window or allowing the computer to sleep prevents it from continuing normally.

Related: [Daily use](EN-Daily-Use) · [Examples](EN-Examples) · [Remote access](EN-Remote-Access) · [CLI](EN-CLI)
