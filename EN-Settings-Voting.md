# Voting settings

[Home](Home) · [Latviski](LV-Settings-Voting)

Use these settings to choose exposure thresholds, final voting periods, daily voting windows and pauses. A timing setting matters only when its feature is enabled and no earlier rule takes priority.

This guide follows the current development version. See [version coverage](Home#version-coverage) before comparing it with your installed release.

## Open the right settings

Open the cog **Settings → Core → General** for exposure and general controls. Open **Settings → Timing Overrides** for **Final Window Exposure**, **Last Minute**, **Scheduled Voting** and **Voting Pause**. Change the controls described below, then click **Save**.

For one challenge, open its own settings instead of changing the global default. **Scenario** and **Manual Only** are selected there or through a profile, not as global defaults.

## Scope, inheritance and units

Unless marked otherwise, the settings below support a global default and per-challenge values.

For a joined challenge, the active scenario phase's value has highest priority. Next come the challenge's explicit value, matching rule/profile values, the saved global default and finally the built-in default. Rules resolve values individually in their stored order. A later rule can supply a value that an earlier rule leaves unset.

**Scenario** and **Manual Only** apply to individual challenges. **Last Minute Check Frequency** is app-wide.

Enter durations in the displayed hours and minutes controls. Daily times use the clock fields in the app's selected timezone.

Turn switches on or off. Enter whole numbers in the displayed numeric fields.

See [Voting and timing](EN-Voting-and-Timing) for the complete decision order and worked overlaps.

## Normal exposure and general controls

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/core-general.png)

| Setting | Default; bounds | Purpose and example |
|---|---|---|
| **Exposure** | 100%; 1–100%. | Starts normal voting below this trigger. Example: 80 waits at 85% but starts at 79%. |
| **Exposure Target** | `0`; 0–100%. | Stops the normal voting attempt at the resolved target. `0` follows Exposure. A positive target must be at least the trigger. Example: trigger 80 and target 95 starts below 80% and continues toward 95%. |
| **Only Boost Mode** | Off; switch. | Blocks automatic voting before Flash and other voting rules. Example: enable it to leave exposure alone while allowing independently enabled Boost work. It does not disable every other automatic action. |
| **Vote on New Entry** | Off; switch. | Lets a newly detected photo bridge the gap between the winning trigger and target. Example: with 80/95 and exposure 85%, a new entry can cause voting toward 95%; at 95% it cannot. Blocking rules still win. |
| **Manual Only** | Off; switch; challenge-only. | Stops automatic joining, submission, swaps, voting, Boost, Turbo, keys, fills and scenario actions for that challenge. Example: enable it while you manage a special challenge yourself. Explicit manual actions remain available; Vote All skips it and Run performs no automatic work. |
| **Scenario** | None selected; choose a saved scenario. | Open the challenge's settings and select **Scenario**. For example, choose your saved Evening plan. To stop assigning a scenario, choose **None**. |

A new-entry request retained during a pause is reconsidered after the pause. It does not guarantee voting if the resolved target has already been met.

Scenario phase settings can override manual challenge values while that phase is active. A phase cannot change the scenario assignment or turn off **Manual Only**. Read [Scenarios](EN-Scenarios) before using a phase to change these voting controls.

### Example: separate start and stop levels

1. Open **Settings → Core → General**, or open the chosen challenge's settings. Set **Exposure** to 80.
2. Set Exposure Target to 95.
3. Leave Vote on New Entry off unless you want new photos to bridge the 80–95% gap.
4. Save and inspect the challenge's effective settings.

At 79%, normal voting aims for 95%. At 85%, it waits. Flash, scheduled voting, pre-Boost voting and the final push can still use 100% instead.

## Final-window exposure

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/final-window.png)

These six settings are per challenge, with global defaults.

| Setting | Default; bounds | Purpose and example |
|---|---|---|
| **Use Final Window Exposure** | Off; switch. | Enables a different exposure pair near close. Example: turn it on to reduce ordinary recovery voting during the final hour. |
| **Final Window Duration** | 1 hour; from 1 minute to 720 hours. | Use the hours and minutes fields. For example, choose 2 hours and 0 minutes to start the final-window pair 2 hours before close. Zero is not allowed. |
| **Final Window Exposure** | 100%; 1–100%, no greater than normal Exposure. | Recovery trigger inside the final window. Example: 40 waits at 55% and starts below 40%, unless an earlier rule applies. |
| **Final Window Exposure Target** | `0`; 0–100%. | Target inside the final window. `0` follows Final Window Exposure. A positive value must be at least that trigger. Example: trigger 40 and target 60 recovers toward 60%. |
| **Vote Before Final Window** | Off; switch. | Uses the normal trigger/target around the boundary. Requires Use Final Window Exposure. Example: top up before switching to a low final-window recovery trigger. |
| **Vote Before Final Window Lead** | 15 minutes; 1–59 minutes. | Extends the boundary top-up window this far before and after final-window start. Example: 15 around a 19:00 boundary gives 18:45–19:15. Zero is not allowed; use the feature switch to disable it. |

### Example: taper without abandoning the final push

Set normal exposure to 80/95, final-window duration to 1 hour and final-window exposure to 40/60. Enable the final-window rule and its boundary top-up with a 15-minute lead.

For a 20:00 close, the top-up uses 80/95 from 18:45 through 19:15. Afterwards, the final-window rule uses 40/60. The last-minute rule still takes over later and aims for 100%.

This setup does not lower existing exposure. At 90%, switching to a 60% target simply means waiting. Scheduled voting can also win over the boundary top-up and aim for 100%.

## Last-minute voting

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/last-minute.png)

The label "Last Minute" refers to your configured final period, not necessarily one literal minute.

| Setting | Default; bounds; scope | Purpose and example |
|---|---|---|
| **Vote Only in Last Minute** | Off; switch; per challenge. | Blocks automatic votes before the final period. Example: enable with a 10-minute threshold for late-only voting. Flash wins earlier; pre-Boost voting does not defeat this block. |
| **Last Minute Threshold** | 10 minutes; 1–59 minutes; per challenge. | Defines the final push toward 100%. Example: 20 starts the final push 20 minutes before close, even when last-minute-only is off. |
| **Last Minute Check Frequency** | 1 minute; 1–59 minutes; global. | Sets the faster check interval inside the final period and certain Auto-Submit periods. Example: 2 checks about every 2 minutes while the fast cadence is active. This is not the length of the final period. |

For a 20:00 close with a 10-minute threshold, the final push begins at 19:50. A 1-minute check frequency gives repeated opportunities before close. Network delays, earlier work in a pass or device suspension can still prevent an action.

Choose a frequency short enough for the windows you rely on. A 30-minute check interval cannot provide repeated checks inside a 10-minute final period.

## Scheduled voting

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scheduled-voting.png)

Open **Settings → Timing Overrides → Scheduled Voting**, or use the challenge's own settings. This feature votes; it neither submits photos nor spends fill currency. Click **Save** after changing it.

| Setting | Default; bounds | Purpose and example |
|---|---|---|
| **Use Scheduled Voting** | Off; switch. | Enables the configured clock and before-end voting windows. Example: turn it on for match-round times. |
| **Voting Times** | No times; up to six different daily times from 00:00 to 23:59. | Click **Add time** and choose a clock time for each row, for example 09:00 and 18:00. Remove all rows to stop daily clock triggers. |
| **Voting Before End** | No intervals; up to six different intervals, from 1 minute to 720 hours each. | Click **Add offset** and enter hours and minutes. For example, add 10 hours and 4 hours as separate rows. A row with 0 hours and 0 minutes adds no trigger. |
| **Voting Window (minutes)** | 60 minutes; integer 5–720. | Duration of every scheduled window. Example: 30 with `09:00` keeps the scheduled rule active until 09:30. |
| **Scheduled Voting Only** | Off; switch. | With an active configured schedule, blocks normal and final-window voting outside windows. Example: enable to reserve ordinary voting for round starts. Flash, the final push and pre-Boost voting still take priority. |

The two trigger lists are alternatives. You do not need both a clock time and a before-end offset to match. Duplicate entries within a list are not allowed. With no triggers, there is no active schedule; the switches alone do not create a voting window.

### Example: two round starts

Open **Settings → Timing Overrides → Scheduled Voting**. Turn on **Use Scheduled Voting**, use **Add time** twice for 09:00 and 18:00, set **Voting Window (minutes)** to 30 and turn on **Scheduled Voting Only**. Click **Save**, then **Start Auto Vote** on the main screen if stopped.

The scheduled rule aims for 100% during 09:00–09:30 and 18:00–18:30. Outside those windows, ordinary threshold voting waits. A pause can block these windows, and the final push remains an exception.

A window missed entirely while automatic voting is stopped is not replayed. If you want normal voting between scheduled windows, leave Scheduled Voting Only off.

## Voting pauses

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/voting-pause.png)

Open **Settings → Timing Overrides → Voting Pause**, or the challenge's own settings. Set the switch, start times and duration, then click **Save**.

These four settings are per challenge, with global defaults.

| Setting | Default; bounds | Purpose and example |
|---|---|---|
| **Pause Voting** | Off; switch. | Enables pause windows for ordinary automatic voting. Example: turn it on for a quiet overnight period. |
| **Pause Times** | No times; up to six different daily times from 00:00 to 23:59. | Use **Add time** for each daily start, for example 01:30. Remove all rows to stop daily pauses. |
| **Pause Before End** | No intervals; up to six different intervals, from 1 minute to 720 hours each. | Use **Add offset** and enter hours and minutes. For example, 6 hours starts the pause 6 hours before close. A row with both fields at zero adds no trigger. |
| **Pause Duration (minutes)** | 240 minutes; integer 5–720. | Duration of each pause. Example: 270 with `01:30` pauses until 06:00. |

Clock and before-end starts are alternatives, as with scheduled voting.

A pause blocks scheduled voting and normal/final-window threshold voting. Flash, the final push and pre-Boost voting take priority over it. Manual votes, Boost and Turbo are not paused.

Example: for an overnight pause, enable Pause Voting, add `01:30` and set 270 minutes. Keep scheduled voting at 09:00 if you want a later morning round. The app still checks during the pause and can perform independently enabled actions.

## Review a saved choice

Open the challenge's own settings to review its choices. Use its reset control to remove a challenge-specific value when you want the inherited rule or profile to apply again. That may reveal an inherited value rather than the built-in default.

Click **Save** and review the upcoming actions on the challenge card. Saving can affect an already running voter. Upcoming actions describe the current plan, not a guarantee that the network or photo eligibility will permit every action.

## Related pages

[Voting and timing](EN-Voting-and-Timing) · [Application settings](EN-Settings-Application) · [Boost and Turbo settings](EN-Settings-Boost-and-Turbo) · [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Scenarios](EN-Scenarios) · [Examples](EN-Examples)
