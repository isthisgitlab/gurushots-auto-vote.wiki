# Voting settings

[Home](Home) · [Latviski](LV-Settings-Voting)

Use these settings to choose exposure thresholds, final voting periods, daily voting windows and pauses. A timing setting matters only when its feature is enabled and no earlier rule takes priority.

This guide follows the current development version. See [version coverage](Home#version-coverage) before comparing it with your installed release.

## Scope, inheritance and units

Unless marked otherwise, the settings below support a global default and per-challenge values.

For a joined challenge, the active scenario phase's value has highest priority. Next come the challenge's explicit value, matching rule/profile values, the saved global default and finally the schema default. Rules resolve values individually in their stored order. A later rule can supply a value that an earlier rule leaves unset.

`scenario` and `manualPhotosOnly` are challenge-only. `lastMinuteCheckFrequency` is global.

Times labelled as durations are stored in seconds even when the UI uses hours and minutes. Daily times use `HH:MM` in the application's timezone.

Boolean values are `true` for on and `false` for off. Exposure percentages and the 1–59-minute fields below can contain fractional values. Fields explicitly marked integer require whole numbers.

See [Voting and timing](EN-Voting-and-Timing) for the complete decision order and worked overlaps.

## Normal exposure and general controls

| UI label and key | Default; bounds | Purpose and example |
|---|---|---|
| **Exposure** — `exposure` | 100%; 1–100%. | Starts normal voting below this trigger. Example: 80 waits at 85% but starts at 79%. |
| **Exposure Target** — `exposureTarget` | `0`; 0–100%. | Stops the normal voting attempt at the resolved target. `0` follows Exposure. A positive target must be at least the trigger. Example: trigger 80 and target 95 starts below 80% and continues toward 95%. |
| **Only Boost Mode** — `onlyBoost` | `false`; boolean. | Blocks automatic voting before Flash and other voting rules. Example: enable it to leave exposure alone while allowing independently enabled Boost work. It does not disable every other automatic action. |
| **Vote on New Entry** — `voteOnNewEntry` | `false`; boolean. | Lets a newly detected photo bridge the gap between the winning trigger and target. Example: with 80/95 and exposure 85%, a new entry can cause voting toward 95%; at 95% it cannot. Blocking rules still win. |
| **Manual Only** — `manualPhotosOnly` | `false`; boolean; challenge-only. | Stops automatic joining, submission, swaps, voting, Boost, Turbo, keys, fills and scenario actions for that challenge. Example: enable it while you manage a special challenge yourself. Explicit manual actions remain available; Vote All skips it and Run performs no automatic work. |
| **Scenario** — `scenario` | `''`; string up to 60 characters; challenge-only. | Assigns a saved scenario by name. Empty means none. An unknown name runs no scenario. Example: assign your saved `Evening plan` to one challenge through its settings or an applicable profile/rule. |

A new-entry request retained during a pause is reconsidered after the pause. It does not guarantee voting if the resolved target has already been met.

Scenario phase settings can override manual challenge values while that phase is active. A phase cannot assign `scenario` or turn off Manual Only. Read [Scenarios](EN-Scenarios) before using a phase to change these voting controls.

### Example: separate start and stop levels

1. Set Exposure to 80.
2. Set Exposure Target to 95.
3. Leave Vote on New Entry off unless you want new photos to bridge the 80–95% gap.
4. Save and inspect the challenge's effective settings.

At 79%, normal voting aims for 95%. At 85%, it waits. Flash, scheduled voting, pre-Boost voting and the final push can still use 100% instead.

## Final-window exposure

These six settings are per challenge, with global defaults.

| UI label and key | Default; bounds | Purpose and example |
|---|---|---|
| **Use Final Window Exposure** — `useFinalWindowExposure` | `false`; boolean. | Enables a different exposure pair near close. Example: turn it on to reduce ordinary recovery voting during the final hour. |
| **Final Window Duration** — `finalWindowDuration` | 3600 seconds, 1 hour; integer 60–2,592,000 seconds, up to 30 days. | Determines when the final-window pair starts. Example: 7200 starts it 2 hours before close. Zero is not allowed. |
| **Final Window Exposure** — `finalWindowExposure` | 100%; 1–100%, no greater than normal Exposure. | Recovery trigger inside the final window. Example: 40 waits at 55% and starts below 40%, unless an earlier rule applies. |
| **Final Window Exposure Target** — `finalWindowExposureTarget` | `0`; 0–100%. | Target inside the final window. `0` follows Final Window Exposure. A positive value must be at least that trigger. Example: trigger 40 and target 60 recovers toward 60%. |
| **Vote Before Final Window** — `voteBeforeFinalWindow` | `false`; boolean. | Uses the normal trigger/target around the boundary. Requires Use Final Window Exposure. Example: top up before switching to a low final-window recovery trigger. |
| **Vote Before Final Window Lead** — `voteBeforeFinalWindowLeadMin` | 15 minutes; 1–59 minutes. | Extends the boundary top-up window this far before and after final-window start. Example: 15 around a 19:00 boundary gives 18:45–19:15. Zero is not allowed; use the feature switch to disable it. |

### Example: taper without abandoning the final push

Set normal exposure to 80/95, final-window duration to 1 hour and final-window exposure to 40/60. Enable the final-window rule and its boundary top-up with a 15-minute lead.

For a 20:00 close, the top-up uses 80/95 from 18:45 through 19:15. Afterwards, the final-window rule uses 40/60. The last-minute rule still takes over later and aims for 100%.

This setup does not lower existing exposure. At 90%, switching to a 60% target simply means waiting. Scheduled voting can also win over the boundary top-up and aim for 100%.

## Last-minute voting

The label "Last Minute" refers to your configured final period, not necessarily one literal minute.

| UI label and key | Default; bounds; scope | Purpose and example |
|---|---|---|
| **Vote Only in Last Minute** — `voteOnlyInLastMinute` | `false`; boolean; per challenge. | Blocks automatic votes before the final period. Example: enable with a 10-minute threshold for late-only voting. Flash wins earlier; pre-Boost voting does not defeat this block. |
| **Last Minute Threshold** — `lastMinuteThreshold` | 10 minutes; 1–59 minutes; per challenge. | Defines the final push toward 100%. Example: 20 starts the final push 20 minutes before close, even when last-minute-only is off. |
| **Last Minute Check Frequency** — `lastMinuteCheckFrequency` | 1 minute; 1–59 minutes; global. | Sets the faster check interval inside the final period and certain Auto-Submit periods. Example: 2 checks about every 2 minutes while the fast cadence is active. This is not the length of the final period. |

For a 20:00 close with a 10-minute threshold, the final push begins at 19:50. A 1-minute check frequency gives repeated opportunities before close. Network delays, earlier work in a pass or device suspension can still prevent an action.

Choose a frequency short enough for the windows you rely on. A 30-minute check interval cannot provide repeated checks inside a 10-minute final period.

## Scheduled voting

These five settings are per challenge, with global defaults. Despite the `scheduledFill` identifiers, this feature votes. It neither submits photos nor spends fill currency.

| UI label and key | Default; bounds | Purpose and example |
|---|---|---|
| **Use Scheduled Voting** — `useScheduledFill` | `false`; boolean. | Enables the configured clock and before-end voting windows. Example: turn it on for match-round times. |
| **Voting Times** — `scheduledFillTime` | `[]`; up to six unique `HH:MM` strings, `00:00`–`23:59`. | Daily starts in the app timezone. Empty disables this trigger list. Example: `["09:00","18:00"]`. |
| **Voting Before End** — `scheduledFillBeforeEnd` | `[]`; up to six unique integer offsets, 1–2,592,000 seconds each. | Starts windows before challenge close. Empty disables this list. Example: `[36000,14400]` starts 10 and 4 hours before close. |
| **Voting Window (minutes)** — `scheduledFillWindowMinutes` | 60 minutes; integer 5–720. | Duration of every scheduled window. Example: 30 with `09:00` keeps the scheduled rule active until 09:30. |
| **Scheduled Voting Only** — `scheduledFillReplaces` | `false`; boolean. | With an active configured schedule, blocks normal and final-window voting outside windows. Example: enable to reserve ordinary voting for round starts. Flash, the final push and pre-Boost voting still take priority. |

The two trigger lists are alternatives. You do not need both a clock time and a before-end offset to match. Duplicate entries within a list are not allowed. With no triggers, there is no active schedule; the switches alone do not create a voting window.

### Example: two round starts

Enable scheduled voting, set Voting Times to `["09:00","18:00"]`, set the window to 30 minutes and enable Scheduled Voting Only.

The scheduled rule aims for 100% during 09:00–09:30 and 18:00–18:30. Outside those windows, ordinary threshold voting waits. A pause can block these windows, and the final push remains an exception.

A window missed entirely while the instance is stopped is not replayed. If you want normal voting between scheduled windows, leave Scheduled Voting Only off.

## Voting pauses

These four settings are per challenge, with global defaults.

| UI label and key | Default; bounds | Purpose and example |
|---|---|---|
| **Pause Voting** — `useVotingPause` | `false`; boolean. | Enables pause windows for ordinary automatic voting. Example: turn it on for a quiet overnight period. |
| **Pause Times** — `votingPauseTime` | `[]`; up to six unique `HH:MM` strings, `00:00`–`23:59`. | Daily pause starts in the app timezone. Empty disables this list. Example: `["01:30"]`. |
| **Pause Before End** — `votingPauseBeforeEnd` | `[]`; up to six unique integer offsets, 1–2,592,000 seconds each. | Pause starts relative to close. Empty disables this list. Example: `[21600]` starts a pause 6 hours before close. |
| **Pause Duration (minutes)** — `votingPauseDurationMinutes` | 240 minutes; integer 5–720. | Duration of each pause. Example: 270 with `01:30` pauses until 06:00. |

Clock and before-end starts are alternatives, as with scheduled voting.

A pause blocks scheduled voting and normal/final-window threshold voting. Flash, the final push and pre-Boost voting take priority over it. Manual votes, Boost and Turbo are not paused.

Example: for an overnight pause, enable Pause Voting, add `01:30` and set 270 minutes. Keep scheduled voting at 09:00 if you want a later morning round. The app still checks during the pause and can perform independently enabled actions.

## Inspect and change values from the CLI

Read-only syntax:

```text
gurucli list-settings --challenge=<challenge-id>
gurucli get-setting exposure --challenge=<challenge-id>
gurucli deadlines --challenge=<challenge-id>
```

Settings changes:

```text
gurucli set-setting exposure 80 --challenge=<challenge-id>
gurucli set-setting exposureTarget 95 --challenge=<challenge-id>
gurucli set-setting scheduledFillTime '["09:00","18:00"]' --challenge=<challenge-id>
gurucli set-global-default lastMinuteCheckFrequency 1
gurucli reset-setting exposure --challenge=<challenge-id>
```

Replace `<challenge-id>` before use. These commands read or change configuration; they do not themselves start the continuous voter. However, saved changes can affect an already running instance.

Resetting a challenge value removes that override and can reveal an inherited rule/profile value. Previewed deadlines describe a snapshot, not a guarantee of successful execution.

## Related pages

[Voting and timing](EN-Voting-and-Timing) · [Application settings](EN-Settings-Application) · [Boost and Turbo settings](EN-Settings-Boost-and-Turbo) · [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Scenarios](EN-Scenarios) · [Examples](EN-Examples)
