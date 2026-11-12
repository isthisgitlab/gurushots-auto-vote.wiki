# Troubleshooting and data

[Home](Home) · [Latviski](LV-Troubleshooting-and-Data)

Begin with the installed version, the affected challenge and its latest skip reason. An empty field, failed request or unknown result is not proof that an action did not happen.

## Find the cause

| Symptom | Likely cause and next step |
| --- | --- |
| Login required or token expired | Sign in again; check the system clock if it recurs |
| Network errors | Check connectivity and firewall; retry later if GuruShots is unavailable |
| Requests time out | Review `apiTimeout`; increase it within its supported 1–300 second range if appropriate |
| Rate limiting | Stop duplicate voters, pause requests and resume with one instance |
| Running but no vote | Check exposure against the active trigger, Manual Only, Only Boost, last-minute-only, pauses, schedules and scenario values |
| Manual Vote acts differently from Run | Vote explicitly targets 100%; Run follows automatic rules |
| Photo not offered | Refresh eligibility; it may be used elsewhere, won, refused, or excluded by your selection |
| Photo seems off-theme | Review actual subject tags and chosen photos; model ranking cannot guarantee subject accuracy |
| Visual check unavailable | Lite build, unavailable assets, runtime failure or insufficient disk space; selection can continue without visual evidence |
| Boost or Turbo not applied | Check availability, time, target, conflicting pins, fresh-entry wait and subject uncertainty |
| Deadline missed during sleep | The device could not act; keep it awake or use a suitable continuously running device |
| Android stops in background | Check notification, battery, vendor and exact-alarm permissions |
| Remote cannot connect | Check host availability, key reset, version compatibility, phone count and macOS Local Network permission |
| Window is off-screen | Use CLI `reset-windows` |
| Second desktop launch shows no window | An existing instance may be frozen; close that process using the system task manager, then reopen |
| Settings cannot be saved | Read the recovery notice; check data-folder ownership, access and disk space |
| Paid join outcome unknown | Check the GuruShots balance and challenge before clearing any payment record |
| Scenario halted | Read the progress error; do not reset until you understand possible repeated actions |

For ordinary request retries, `apiMaxRetries` and `apiRetryBaseDelayMs` control transient retry behavior. They do not authorize retrying an uncertain spend. Currency spend requests are sent once.

## Subject uncertainty and unknown outcomes

These are separate problems.

`protectUncertainAutoSubmits` concerns whether an automatically submitted photo has evidence of the challenge's subject. It does not mean that the network submission result is unknown. Chosen and manually submitted photos are exempt from the subject-uncertainty recorder.

When visual evidence is absent, semantic and subject-tag evidence can still determine whether uncertainty is recorded. A missing or abstaining model does not guarantee that a photo avoids the uncertainty record.

With protection enabled:

- Ordinary key-unlocked Boost can skip an uncertain target.
- Pinned targets, release-time targets, timer-available Boosts and emergency cases bypass that Boost guard.
- Turbo skips an uncertain target unless pinned or in the emergency window.

An unknown network outcome means the app did not obtain confirmation. Check the actual challenge before repeating a submission, spend or remote action.

## Inspect logs without exposing your account

Open Logs for a live translated view. Stored files use English. CLI examples that only read logs are:

```sh
./gurucli logs --error --lines=50
./gurucli logs --settings --lines=50
./gurucli logs --follow
```

Logs can contain account-related values. Redaction is limited to known fields. Review excerpts before sharing them.

Local source or dirty builds can write unredacted debug logs containing credentials, tokens, pairing keys and API data. Never upload those logs. Released builds and Android do not write that debug log.

If you report a problem, give the version, operating system, action, expected result and observed result. Include only reviewed, credential-free excerpts. [GitHub issues are public](https://github.com/isthisgitlab/gurushots-auto-vote/issues).

## Locate app data

| System | Released app-data folder |
| --- | --- |
| macOS | `~/Library/Application Support/gurushots-auto-vote/` |
| Windows | `%APPDATA%\gurushots-auto-vote\` |
| Linux | `~/.config/gurushots-auto-vote/` |
| Android | Private app storage |

Desktop and released CLI share their data folder. Source runs use `gurushots-auto-vote-dev` beside it.

`config.json` is the current settings source and includes the saved login token in plain text. Other files hold progress, metadata, logs, caches and pairing state. Full CLI builds can extract their vision runtime there.

Do not edit authentication or internal session state by hand. The four ungrouped schema values are app-managed:

| Key | Meaning |
| --- | --- |
| `autovoteRunning` | Whether an automatic session was armed |
| `autovoteStartedLaunch` | Launch timestamp associated with the session |
| `skipUpdateVersion` | Skipped-update version state where stored through settings |
| `noticeAcknowledgedVersion` | Acknowledged affiliation-notice version |

The app attempts account-only file permissions. A filesystem without suitable permissions can leave data readable by other local users. Treat that location as private even when the app saves successfully.

## Recover settings

A recovery notice explains whether default settings are temporarily in use and whether saving is blocked.

If `config.json` is damaged and can be moved aside, the app preserves it as `config.json.corrupt-<timestamp>` and uses defaults. The damaged copy can still contain the login token. Delete it when you no longer need it.

If the file cannot be read or moved aside, saving remains blocked to avoid overwriting it. Restore access and let the app read again.

When an import is pending, Retry attempts it again. Start fresh chooses defaults and leaves the import source in place. The CLI requires `--force` to choose defaults while that import could still recover. Review the consequence before using it.

The import report lists unresolved profile or scenario references. Acknowledge marks the report as seen; it does not repair those references.

Preserved `settings.json` and `settings.json.original` files may contain login data. Logout does not remove those copies. They are not the current settings source.

## Reset or delete deliberately

Resetting settings is different from deleting all data. Resetting a challenge override restores inheritance. Applying a profile replaces overrides. Scenario reset removes progress and spend counters, so completed or uncertain actions may run again.

Delete all local data is irreversible. It removes saved login, settings, profiles, scenarios, progress, stores, statistics, logs, background-service state and extracted CLI runtime. It does not delete your GuruShots account, undo submissions or refund resources.

1. Stop auto-vote and allow the current pass to end.
2. Close other desktop, web and CLI users of the same data.
3. In the app, open Settings → Application Settings → About and data → Danger zone → Delete all local data.
4. Read and confirm the deletion.

For CLI deletion, quit the desktop and stop the web server first. Only after accepting the loss, run:

```sh
./gurucli reset-data --yes
```

The command refuses while another session uses the data. After deletion, the desktop restarts to login. A web server must be started again. On Android, clearing app storage or uninstalling also removes local app data.

A downloaded desktop update installer can remain outside app data in the user cache's `gurushots-auto-vote-updater` folder. Phone bookmarks, history and saved pairing links require separate removal.

## Privacy in everyday use

The app sends the authentication token to GuruShots for account requests over HTTPS. Local image analysis runs on your device. This does not make logs, settings or remote-control access public-safe.

The project's website privacy statements are separate from the app's account processing. Remote relays have the limits described in [Remote access](EN-Remote-Access).

Logout clears the current saved token but leaves other local data. If logout reports that it could not save, do not assume the token was removed. Fix the settings-storage problem and retry.

Related: [CLI](EN-CLI) · [Remote access](EN-Remote-Access) · [Desktop, Android and web](EN-Desktop-Android-and-Web) · [Application settings](EN-Settings-Application)
