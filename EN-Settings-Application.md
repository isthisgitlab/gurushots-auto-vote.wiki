# Application settings

[Home](Home) · [Latviski](LV-Settings-Application)

Application preferences control the interface, clock interpretation, session retention and request behavior. They are separate from challenge voting settings and from values that the app manages automatically.

This guide follows the current development version. See [version coverage](Home#version-coverage) before comparing it with your installed release.

The complete schema contains **107 keys: 103 grouped settings and four ungrouped internal state values**. Application preferences outside that schema do not add to those 107.

## Find and save a setting

1. Open **Settings** and select **Application Settings** for interface and connection preferences.
2. Use the filter to find the setting by its displayed name or description.
3. Change the value and choose **Save**.
4. Check any highlighted invalid value before leaving.

When the filter finds a setting name, name matches take priority over description-only matches. A matching section title can reveal its whole section. Clear the filter if a nearby setting seems to have disappeared.

The main Save action is not a substitute for the separate save controls in profile, rule or scenario editors. Follow their own controls and any unsaved-work prompt. Hiding a section with the filter does not mean its draft was discarded.

A reset control restores the applicable default. In challenge settings, removing an override can reveal a rule or profile value rather than the schema default. Read [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) before resetting inherited behavior.

## Appearance and language

These are application preferences, not schema keys.

| UI label and key | Default and allowed values | What it does and example |
|---|---|---|
| **Theme** — `theme` | `light`; choose a supported theme listed below. | Changes interface colors. For example, choose `dark` for a darker screen; it does not change voting. |
| **Language** — `language` | `en`; `en` or `lv`. | Selects English or Latvian interface text. For example, choose Latvian while keeping the same voting values. |

Supported theme identifiers are:

`light`, `dark`, `cupcake`, `bumblebee`, `emerald`, `corporate`, `synthwave`, `retro`, `cyberpunk`, `valentine`, `halloween`, `garden`, `forest`, `aqua`, `lofi`, `pastel`, `fantasy`, `wireframe`, `black`, `luxury`, `dracula`, `cmyk`, `autumn`, `business`, `acid`, `lemonade`, `night`, `coffee`, `winter`, `dim`, `nord`, `sunset`, `caramellatte`, `abyss`, `silk`.

These preferences normally belong to the running app. On a paired remote page, theme, language and the two compact-card preferences are stored on that remote device instead. Changing the phone's view does not change how the host votes.

## Timezone and custom zones

**Timezone** (`timezone`) defaults to `Europe/Riga`. It controls daily clock rules, close-time interpretation and time display. It is global, not per challenge.

The built-in choices include `Europe/Riga` and `UTC`. You can add a supported IANA zone, such as `Europe/London`, through the timezone control. The value `local` follows the device's timezone.

A missing value uses `Europe/Riga`. A blank or unknown value resolves to UTC. Which names are recognized depends on the platform's timezone data, so check the displayed times after adding a custom zone.

Example: a daily voting time of `09:00` follows Europe/Riga while that zone is selected, even if the computer is elsewhere. A relative trigger such as 4 hours before challenge close still follows the challenge's actual deadline.

`customTimezones` defaults to `[]`. It is the stored list of additional accepted timezone names used by the picker, not a second active timezone. Adding `Europe/London` makes it available for selection; it does not change the active zone until selected. The list contains strings and has no schema count limit. Built-in choices are not removed through the custom-entry control.

Daily clock events can shift around daylight-saving changes. See [Voting and timing](EN-Voting-and-Timing).

## Check frequency

Both frequency fields accept fractional minutes. For example, 1.5 minutes means 90 seconds.

The interface raises Max to Min when needed. If a stored Max is below Min, normal scheduling uses Min as the fixed interval.

The application preference **Check Frequency** has two fields:

| Field and key | Default | Bounds and unit |
|---|---|---|
| **Min** — `checkFrequencyMin` | 3 | 1–60 minutes. |
| **Max** — `checkFrequencyMax` | 3 | 1–60 minutes |

Both are global. Equal values give a fixed normal interval. Different values let each cycle choose a random interval between them.

Example: Min 3 and Max 5 gives normal checks between 3 and 5 minutes apart. It does not prevent an earlier check at a deadline boundary.

Do not make the normal interval shorter merely to imitate a final push. **Last Minute Check Frequency** separately controls the faster final checks. The timing page explains the boundaries, minimum gap and fetch-failure retry behavior.

## Request reliability and timeout

API Timeout also accepts fractional seconds. For example, 1.5 seconds means 1500 milliseconds.

These are global application preferences. They are not per-challenge settings.

| UI label or stored preference | Default | Allowed values and example |
|---|---|---|
| **API Retries** — `apiMaxRetries` | 3 | Integer 0–10 retries. `0` disables transient-request retries. For example, 2 allows two retries after the initial eligible request. |
| **Retry Delay (ms)** — `apiRetryBaseDelayMs` | 1000 ms | Integer 100–10,000 ms; the UI uses 100 ms steps. It is the base for exponential backoff, not a fixed total delay. For example, 2000 starts the backoff from a 2-second base. |
| **API Timeout** — `apiTimeout` | 30 seconds | 1–300 seconds. This stored request preference is not a numeric control in the current Application Settings panel. For example, 60 allows an ordinary request to wait up to a minute before timeout handling. |

Retries apply to eligible transient failures. They do not mean every action is retried. Currency spends use a separate send-once path; an unclear result must not be interpreted as permission to spend again.

A longer timeout can make an unsuccessful cycle take longer. It does not fix incorrect login details or guarantee that a timed-out action did not reach GuruShots.

## Login retention

**Stay Logged In** (`stayLoggedIn`) is a login-screen preference. Its default is `false`; allowed values are `true` and `false`.

Enable it when you want the app to retain sign-in state for later launches. Leave it off when you want to sign in again. For example, a shared computer may call for retention off, while an unattended personal instance may need retention on to resume after relaunch.

This preference does not itself start voting. Session restoration and automatic-voting restoration are separate.

Never paste saved authentication data into a support issue, wiki example or shared configuration.

## Startup, discovery and compact cards

These four entries belong to the grouped schema.

| UI label and key | Default; values; scope | Explanation and example |
|---|---|---|
| **Wait after launch before resuming auto-vote** — `autovoteStartupDelay` | 60 seconds; integer 0–3600; global. | Delays restoration of an interrupted automatic session. `0` resumes immediately. For example, 120 gives you a launch-time opportunity to inspect settings before resumed automation acts. |
| **Show upcoming challenges starting within** — `discoverUpcomingHours` | 24 hours; integer 0–168; global. | Adds upcoming challenges within that horizon to Discover. `0` shows only open challenges. For example, 48 lets you prepare chosen photos for challenges starting within two days. |
| **Compact Cards** — `compactCards` | `false`; boolean; global default with per-challenge overrides. | Uses a smaller challenge card. For example, keep most challenges compact and one important challenge detailed. It changes presentation, not automation. |
| **Actions on Compact Cards** — `compactCardActions` | `false`; boolean; global. | Shows action buttons on compact cards. For example, enable it to reach manual actions without expanding each card. It has no effect on detailed-card automation. |

During the startup wait, **Start now** begins the session immediately and **Don't resume** cancels restoration. The delay is measured from app launch, not from when you happen to open the settings dialog.

An explicit CLI `start` does not wait for this restoration delay. An already running native Android service can also be adopted without starting a new hold.

Discovering an upcoming challenge does not join it before it opens. Selecting photos in advance also does not join it.

On a paired remote, compact-card preferences belong to that device's view. They do not retarget host actions.

## Internal schema state

These four schema keys have no settings group. They are maintained by app actions, not presented as ordinary settings to tune.

| Key | Default and valid form | Purpose and example |
|---|---|---|
| `autovoteRunning` | `false`; boolean. | Records Start/Stop state for restoration. Starting voting sets it; a later launch can offer to resume. |
| `autovoteStartedLaunch` | `0`; non-negative integer milliseconds since Unix epoch. | Identifies the launch that actually started the session. `0` means unknown or never started. It lets desktop sleep and quit handling distinguish a live session from a pending restoration. |
| `skipUpdateVersion` | `''`; string. | Records a skipped update version where the platform uses this settings value. Empty means none. Choosing Skip in the updater manages it; desktop also uses update metadata. |
| `noticeAcknowledgedVersion` | `0`; non-negative integer. | Records acknowledgement of the unofficial-app notice. `0` means not acknowledged. A newer notice can require acknowledgement again. |

Do not start a session by editing these values. Use the interface or CLI actions so the running session and its saved state agree.

## Other stored application data

The following are outside the four internal schema keys:

- `app.mock`: selects mock behavior. Released builds default to off; development defaults can be on. Mock actions are demonstrations, not activity on a real account.
- `app.onboardingCompleted`: defaults to `false` and records completion of the welcome flow.
- `app.windowBounds`: stores desktop window positions and sizes. Initial login and main windows use 800 × 960, with position chosen by the system.
- `auth`: stores sign-in state, including private authentication values and the last username.
- `defaults`, `profiles`, `rules` and `challenges`: hold global values, reusable profiles, ordered challenge rules and challenge-specific choices or pins.
- `scenarios`: stores scenario documents. Progress and other runtime records, such as entry ages and currency-use history, are managed state rather than editable setting rows.
- `version` and `imported`: describe the configuration format and import record.

For example, moving a desktop window updates window state; it does not create a voting override. Pinning a photo updates that challenge's choices; it does not add a new schema setting.

`config.json` is the stored settings source of truth. The paired remote's local view preferences are the stated exception. Do not manually alter authentication or running-state values to repair a session; use [Troubleshooting and data](EN-Troubleshooting-and-Data).

## Related pages

[Voting settings](EN-Settings-Voting) · [Boost and Turbo settings](EN-Settings-Boost-and-Turbo) · [Voting and timing](EN-Voting-and-Timing) · [Remote access](EN-Remote-Access) · [Desktop, Android and web](EN-Desktop-Android-and-Web) · [CLI](EN-CLI)
