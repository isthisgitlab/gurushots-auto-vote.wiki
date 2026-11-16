# Desktop, Android and web

[Home](Home) · [Latviski](LV-Desktop-Android-and-Web)

Choose the platform that can remain available when your actions are due. Shared settings do not remove operating-system limits. Keep one active voter for the account.

## Compare the platforms

| Platform | What must remain running | Important limits |
| --- | --- | --- |
| Desktop | App window, awake computer and network | Sleep or closing the window interrupts voting; desktop hosts remote access |
| Android | Background voting started, with a persistent notification, and network access | Battery policies, exact-alarm access and vendor restrictions affect background work |
| Browser voting interface | Browser tab and the service providing the page | Closing the voting tab stops its voting; it does not host desktop pairing or install updates |
| Paired phone | Desktop host | Controls the host; does not independently run its voting loop |

Availability, timing and successful network actions are not guaranteed on any platform.

## Desktop sleep and quitting

The desktop app needs its window open. Do not rely on a minimized or hidden process after closing the window.

Open Settings → Core → Boost to find Boost Before Sleep. It is enabled by default; click Save after changing it. When the computer begins sleeping, the app can try a Boost due within the next 30 minutes, following the normal Boost rules. The quit warning draws attention to the same imminent Boosts.

These are best-effort measures. The network can disappear before the action is confirmed. They do not keep voting alive during sleep and do not cover every later deadline. Keep the computer awake when continued operation matters.

## Android background voting

Android requires version 8 or later. Install its APK from a release page, allow notifications and unrestricted battery use, and check exact-alarm access. Android 12 may require you to grant that access manually.

Start auto-vote while the app is open. A persistent foreground notification reports background activity. The service uses native alarms to start each background cycle. Swiping the app from recent apps is different from force-stopping it, but vendor battery controls can still terminate the service.

After changing permissions:

1. Open the app.
2. Start auto-vote.
3. Check the notification's last-cycle information.
4. Check again after the screen has been off.

If cycles stop, inspect the vendor's battery manager as well as Android's standard battery setting.

Snap Turbo games are skipped during Android background voting. Having the full image model available while the app is open does not make every Turbo game available in the background.

Control my computer switches Android to remote control and stops its own voter. Disconnect does not restart the local voter.

## Full and lite builds

Full downloads include the on-device image checker. Lite downloads leave it out. The app can still select photos using tags and other ranking information, but it cannot visually check them.

Open Settings → Core → Turbo to find Play Snap without the vision model. It is off by default. If you enable it and click Save, the app answers Yes to photo questions and gives scored videos the highest rating in supported Snap games without the model. This does not add image understanding or guarantee a win.

The model can be unable to judge a photo. Even without a visual result, the app can still flag weak subject evidence from the photo's tags and text matching. Lite does not mean that every automatically selected photo will be treated as a confirmed subject match.

## Updates

Download stable **1.16.0** from the [v1.16.0 release page](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.16.0). See [version coverage](Home#version-coverage) before comparing it with your installed version.

Desktop update dialogs can offer Skip, Remind later, Download and Restart. A beta channel can change which releases are considered. Lite desktop builds skip prereleases.

Android offers APK updates and checks the downloaded file against the published checksum, a value used to check whether the downloaded file matches the published file. If verification or installation cannot complete, use the release page offered by the app. The Android installation step still requires system approval. Lite installations use lite update assets.

The browser interface opens release information rather than installing an update. On the computer, use the update dialog's Download Update and Restart Now controls when offered. Save your work and review the restart before proceeding.

## Using a browser

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/login.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/overview.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/challenge-settings.png)

For phone control, start with Settings → Application Settings → Remote access on the computer and follow [Remote access](EN-Remote-Access). Keep its pairing link private. Closing the phone's control page does not stop the computer's voter.

A browser voting interface is different from a paired control page. If you already use that interface, keep its voting tab open and its supporting service running. There is no button in the desktop app that installs or starts a separate browser voting service. Use the desktop or Android app if you do not already have access to one.

Do not start independent voting in both places. Treat any private browser access link as a credential. If the screen says Mock mode, it is showing simulated activity, not proof of actions on your GuruShots account.

Related: [Getting started](EN-Getting-Started) · [Remote access](EN-Remote-Access) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
