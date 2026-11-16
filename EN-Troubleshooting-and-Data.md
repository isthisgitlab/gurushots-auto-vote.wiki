# Troubleshooting and data

[Home](Home) · [Latviski](LV-Troubleshooting-and-Data)

Open Settings → Application Settings → About and data to check the installed version. Then inspect the affected challenge. For its latest skip reason, choose Help → Logs from the desktop application menu, or use the document-shaped Logs button in the top bar on Android or a paired phone. An empty field, failed request or unknown result is not proof that an action did not happen.

## Find the cause

| Symptom | Likely cause and next step |
| --- | --- |
| Login required or token expired | Sign in again; check the system clock if it recurs |
| Network errors | Check connectivity and firewall; retry later if GuruShots is unavailable |
| Requests time out | Check connectivity and try again later; if it persists, open Logs and report the version and affected action |
| Rate limiting | Stop other apps voting for the same account. Pause automatic voting and try again later with only one voting app running |
| Running but no vote | Check exposure against the active trigger, Manual Only, Only Boost, last-minute-only, pauses, schedules and scenario values |
| Manual Vote acts differently from Run | Vote explicitly targets 100%; Run follows automatic rules |
| Photo not offered | Refresh eligibility; it may be used elsewhere, won, refused, or excluded by your selection |
| Photo seems off-theme | Review actual subject tags and chosen photos; model ranking cannot guarantee subject accuracy |
| Visual check unavailable | You may be using the Lite download, required files may be missing, the image check may have failed, or the device may be short of space. The app can still choose photos using other information |
| Boost or Turbo not applied | Check availability, the planned time, the selected photo, conflicting pins, any wait for a newly submitted photo, and protection for photos that may not fit the theme |
| Deadline missed during sleep | The device could not act; keep it awake or use a suitable continuously running device |
| Android stops in background | Check notification, battery, vendor and exact-alarm permissions |
| Remote cannot connect | Check host availability, key reset, version compatibility, phone count and macOS Local Network permission |
| Window is off-screen | The app has no graphical window-position reset. Close and reopen it. If the window remains inaccessible, request help with your operating system and display arrangement |
| Second desktop launch shows no window | Another copy of the app may be frozen. Close it using the computer's task manager, then reopen the app |
| Settings cannot be saved | Read the recovery notice; check data-folder ownership, access and disk space |
| Coin-spending outcome unknown when joining | Check the GuruShots balance and challenge before clearing any spending record |
| Scenario halted | Read the progress error; do not reset until you understand possible repeated actions |

For ordinary request retries, open Settings → Application Settings and find API Retries and Retry Delay (ms). These control retries after temporary connection failures; click Save after changing them. They do not authorize retrying an uncertain spend. Currency spend requests are sent once.

## Subject uncertainty and unknown outcomes

These are separate problems.

Open the challenge card's cog → Entries → Auto-Submit to find Protect uncertain auto-submitted photos. This concerns whether an automatically submitted photo has evidence of the challenge's subject. It does not mean that the submission result is unknown. Photos you chose and photos submitted manually are exempt from this subject-uncertainty check.

Without a visual result, the app can still use text matching and subject tags to judge the evidence. A missing model, or a model unable to judge, does not guarantee that a photo avoids an uncertainty warning.

With protection enabled:

- Ordinary key-unlocked Boost can skip an uncertain target.
- Photos pinned for Boost, photos selected after a Turbo reservation stops blocking Boost, Boosts available on their own countdown and emergency cases bypass this Boost protection.
- Turbo skips an uncertain target unless pinned or in the emergency window.

An unknown network outcome means the app did not obtain confirmation. Check the actual challenge before repeating a submission, spend or remote action.

## Inspect logs without exposing your account

On desktop, choose Help → Logs from the application menu. On Android or a paired phone, use the document-shaped Logs button in the top bar. The viewer shows live messages in the interface language. Find the time of the action and read its level, category and challenge context. For example, a skipped challenge can explain which voting rule prevented a vote. Stored log files use English.

Logs can contain account-related values. The app hides private values only in fields it recognizes. Review excerpts before sharing them.

Copies built locally can also create detailed debug logs without hiding private values. These can contain passwords, login tokens, pairing keys and account replies. Never upload those debug logs. Release downloads and Android do not write that additional debug log.

If you report a problem, give the version, operating system, action, expected result and observed result. Include only reviewed, credential-free excerpts. [GitHub issues are public](https://github.com/isthisgitlab/gurushots-auto-vote/issues).

## What stays on this device

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/about-data.png)

Open Settings → Application Settings → About and data for the installed version, licenses and local-data deletion controls.

The app keeps your settings, saved login token, profiles, scenarios, progress, logs, caches and pairing information on this device. The saved token is readable local data, not an encrypted password vault. Do not share the app's data or include it in a public support attachment.

The app manages session and update state itself. Do not try to repair a session by changing its stored values. Use the recovery notice and supported controls instead.

The app tries to limit file access to your user account on the device. A filesystem without suitable permissions can leave data readable by other local users. Treat that location as private even when the app saves successfully.

## Recover settings

A recovery notice explains whether default settings are temporarily in use and whether saving is blocked.

If saved settings are damaged and can be preserved separately, the app starts with defaults and explains what happened. The preserved copy can still contain login data after logout. Remove it when it is no longer needed; Delete all local data removes these local copies too.

If stored settings cannot be read or preserved, saving is blocked to avoid overwriting them. Check free space and device access, then reopen the app. If no recovery action is offered and the problem remains, request support rather than searching for a general restore button; the app has no such graphical repair control.

For a pending import, use Retry in the recovery notice. If the notice offers Start fresh, it chooses defaults and leaves the saved import source in place. Read and confirm that choice only if you accept starting without those imported settings.

Open Settings → Application Settings → About and data → Settings import to see references to profiles or scenarios that still need correction. Marking the report as seen does not repair them. Correct the named profile or scenario through its editor.

Saved import sources and preserved settings copies may retain login data. Logout does not remove those copies, and they are not the settings currently in use.

## Reset or delete deliberately

Resetting settings is different from deleting all data. Resetting a challenge override restores inheritance. Applying a profile replaces overrides. Scenario reset removes progress and spend counters, so completed or uncertain actions may run again.

Delete all local data is irreversible. It removes saved login, settings and preserved copies, profiles, scenarios, progress, statistics, logs, caches, pairing information and background-session data. It does not delete your GuruShots account, undo submissions or return spent resources.

1. On the main screen, click Stop Auto Vote and allow the current pass to end.
2. Close any other app or browser voting session using the same local data.
3. Open Settings → Application Settings → About and data → Danger zone → Delete all local data….
4. Read and confirm the deletion only if you accept losing the local data.

If deletion is refused because another session is using the data, close that session and try the same control again. After deletion, the desktop returns to login. On Android, clearing the app's storage in system settings or uninstalling also removes local app data.

A downloaded desktop update installer can remain in the system's cache outside the deleted app data. Phone bookmarks, history and saved pairing links require separate removal. See [Remote access](EN-Remote-Access#reset-or-remove-pairing) for the copies that can remain on a phone.

## Privacy in everyday use

The app sends its saved login token to GuruShots over an encrypted connection when it makes account requests. Local image analysis runs on your device. This does not make logs, settings or remote-control access safe to publish.

The project's website privacy statements are separate from the app's account processing. Remote relays have the limits described in [Remote access](EN-Remote-Access).

Logout clears the current saved token but leaves other local data. If logout reports that it could not save, do not assume the token was removed. Fix the settings-storage problem and retry.

Related: [Remote access](EN-Remote-Access) · [Desktop, Android and web](EN-Desktop-Android-and-Web) · [Application settings](EN-Settings-Application)
