# Desktop, Android and web

[Home](Home) · [Latviski](LV-Desktop-Android-and-Web)

Choose the platform that can remain available when your actions are due. Shared settings do not remove operating-system limits. Keep one active voter for the account.

## Compare the platforms

| Platform | What must remain running | Important limits |
| --- | --- | --- |
| Desktop | App window, awake computer and network | Sleep or closing the window interrupts voting; desktop hosts remote access |
| CLI | The `start` process, awake machine and network | No Windows download; one-shot commands exit |
| Android | Started foreground voting service and network | Battery policies, exact-alarm access and vendor restrictions affect background work |
| Web from source | Local server and browser tab | Closing the tab stops its voting; no desktop pairing host or update installation |
| Paired phone | Desktop host | Controls the host; does not independently run its voting loop |

Availability, timing and successful network actions are not guaranteed on any platform.

## Desktop sleep and quitting

The desktop app needs its window open. Do not rely on a minimized or hidden process after closing the window.

`boostOnSleep` is enabled by default. When the computer begins sleeping, it can try a Boost due within the next 30 minutes. It uses the shared Boost rules. The quit warning draws attention to the same imminent Boost selection.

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

The Android headless background service skips Snap Turbo games. Do not assume that full-model support in the foreground makes every Turbo game available in the background.

Control my computer switches Android to remote control and stops its own voter. Disconnect does not restart the local voter.

## Full and lite builds

Full builds include the local image model and runtime. Lite builds leave them out. Without the model, photo selection keeps working through the other ranking evidence, but the visual check is unavailable.

`snapYesWithoutModel` is off by default. Enabling it lets supported no-model Snap play answer Yes and give scored videos the highest rating. It does not add image understanding and does not guarantee a win.

The full CLI extracts its bundled model runtime into the app-data folder when needed. Allow space beyond the executable's download size. If extraction fails, inspect free space and permissions.

A model can abstain. Subject uncertainty can still be recorded from semantic and subject-tag evidence when no visual evidence is available.

## Updates

Use [stable releases](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest) or the [specified beta release](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0). Read the [coverage note](Home#version-coverage) before expecting development features in a download.

Desktop update dialogs can offer Skip, Remind later, Download and Restart. A beta channel can change which releases are considered. Lite desktop builds skip prereleases.

Android offers APK updates and checks the downloaded file against the published digest. If verification or installation cannot complete, use the release page offered by the app. The Android installation step still requires system approval. Lite installations use lite update assets.

The web interface opens release information rather than installing an update. CLI `check-updates` reports newer releases; it does not replace the executable.

## Optional: web from a source checkout

This is an advanced option for someone who already has the source checkout, nvm and the repository's pinned pnpm version. It is not required for ordinary desktop use.

From the checkout directory, install dependencies:

```sh
source ~/.nvm/nvm.sh && nvm use && pnpm install
```

Start the web interface:

```sh
source ~/.nvm/nvm.sh && nvm use && pnpm web
```

To select another port:

```sh
source ~/.nvm/nvm.sh && nvm use && pnpm web --port=5000
```

Port `0` requests any free port. Use the URL printed by the server. It contains a per-run access token; do not share it or remove its fragment.

Keep both the server and browser tab running. The web interface shares the development checkout's settings and login with source-run desktop and CLI sessions. Stop one voter before starting another. Development data uses a separate `gurushots-auto-vote-dev` folder.

Source builds can default to mock mode. Mock mode simulates the API and is not proof of actions on your real account. Check the displayed mode before starting.

Related: [Getting started](EN-Getting-Started) · [Remote access](EN-Remote-Access) · [CLI](EN-CLI) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
