# Voting and timing

[Home](Home) · [Latviski](LV-Voting-and-Timing)

Automatic voting raises exposure when a challenge's active voting rule allows it. The rule that wins determines both when voting starts and how far it continues. Boost, Turbo, photo submission and currency actions have their own decisions.

This guide follows the current development version. See [version coverage](Home#version-coverage) before comparing it with your installed release.

GuruShots Auto Voter is an independent, unofficial project. It is not affiliated with, endorsed by or sponsored by GuruShots. Automation can lead to account restrictions or suspension. Run only one voting instance for your account. A paired remote controls that instance.

## Vote, Run and continuous voting

**Vote** explicitly votes a challenge toward 100% exposure. It does not wait for your normal exposure trigger, scheduled voting window or voting pause. The challenge must have started, must still be open and must be below 100%.

**Vote All** performs manual voting across active challenges. It skips challenges marked **Manual Only**. You can still explicitly vote an individual Manual Only challenge.

**Run** performs one automatic strategy cycle. It can earn or apply Turbo, apply Boost, submit photos, spend enabled currencies and vote according to the automatic rules. Clicking Run is therefore different from asking only for votes.

Starting continuous automatic voting repeats automatic cycles. Stopping it cancels further automatic work; an already sent request can still have taken effect.

On the main screen:

1. Find the challenge you want to control.
2. Click **Vote** for a manual vote, or **Run** to perform its enabled automatic actions once.
3. Click **Start Auto Vote** to repeat automatic cycles across your challenges.
4. Click **Stop Auto Vote** when you want automatic work to stop.

For example, use Vote when you want exposure raised now without running the challenge’s other automatic actions. Before using Run or Start Auto Vote, review enabled photo, Boost, Turbo and currency actions: those controls can cause more than voting.

## Trigger and target

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/core-general.png)

Open the top-bar cog **Settings**, select **Core**, and find **General**. Set **Exposure** and **Exposure Target**, then click **Save**. These are defaults for challenges that do not have a more specific choice. To change one challenge, open that card’s cog and change its values there instead.

The **trigger** answers "Is exposure low enough to start voting?" The **target** answers "Where should this voting attempt stop?"

With **Exposure** set to 80% and **Exposure Target** set to 95%:

- At 79%, normal voting starts and aims for 95%.
- At 85%, normal voting waits because exposure is not below 80%.
- After reaching 95%, later cycles wait until exposure falls below 80% again.

A target of `0` means "use the trigger". It does not disable voting. Trigger 80% with target `0` therefore aims for 80%.

The target is an intended stopping point, not a promise that GuruShots will provide enough votable photos or that the request will succeed. Exposure can also change between reads.

## Which automatic rule wins

The app first skips challenges whose data cannot be read safely. **Manual Only** stops automatic actions for that challenge, including scenarios.

For the built-in voting decision, read this table from top to bottom. The first applicable row decides. A later rule cannot overturn an earlier block.

| Order | Rule | Result |
|---|---|---|
| 1 | **Only Boost Mode** is enabled | No automatic voting. |
| 2 | The challenge has not started | No automatic voting. |
| 3 | The challenge has ended | No automatic voting. |
| 4 | The challenge is Flash | Vote toward 100%. |
| 5 | **Vote Only in Last Minute** is enabled, but its window has not begun | No automatic voting. |
| 6 | The challenge is inside **Last Minute Threshold** | Vote toward 100%. |
| 7 | An enabled pre-Boost voting window is active | Vote toward 100%. |
| 8 | An enabled voting pause is active | Defer automatic voting. |
| 9 | An enabled scheduled voting window is active | Vote toward 100%. |
| 10 | An active schedule uses **Scheduled Voting Only**, but no window is active | No normal or final-window voting. |
| 11 | The pre-final-window top-up window is active | Use the normal trigger and target. |
| 12 | Final-window exposure is enabled and its window is active | Use the final-window trigger and target. |
| 13 | None of the above applies | Use the normal trigger and target. |

The final push in row 6 applies even when **Vote Only in Last Minute** is off. That switch restricts earlier voting; it does not enable the final push.

**Only Boost Mode** blocks the voting decision. It is not a general switch that disables every other automatic feature. Use Manual Only when you want no automatic action on a challenge.

## Worked overlaps

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/final-window.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/last-minute.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scheduled-voting.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/voting-pause.png)

Open **Settings → Timing Overrides** for **Voting Pause**, **Scheduled Voting**, **Final Window Exposure** and **Last Minute**. Open **Settings → Core → Boost** for **Fill Exposure Before Boost** and its lead time. Click **Save** after entering a setup. For one challenge, use its card’s cog instead of changing the global defaults.

The seven examples below show what happens when these visible options overlap. All times below use the app's selected timezone. Unless stated otherwise, the challenge is open, readable, not Flash and not Manual Only.

### A night pause and the final push

Set a pause from 01:30 for 270 minutes, ending at 06:00. Set Last Minute Threshold to 10 minutes.

A challenge closes at 03:00. At 02:40 and 70% exposure, the pause blocks ordinary voting. At 02:50, the final-push rule wins and aims for 100%, even though the pause continues.

A Flash challenge at 70% also aims for 100% during the pause, because Flash is evaluated earlier.

### A pause and a scheduled round

Set a scheduled window at 05:30 lasting 60 minutes. Keep the 01:30–06:00 pause.

At 05:40, the pause wins over the scheduled window. On the first cycle after the pause ends, the scheduled window is still active until 06:30, so voting can aim for 100%.

If that scheduled window lasted only 20 minutes, it would end during the pause. There is no later catch-up for the missed window.

### Last-minute-only and pre-Boost voting

A challenge closes at 20:00. A key-unlocked Boost is set for the final 15 minutes, with a 15-minute pre-Boost voting lead.

Without another restriction, pre-Boost voting runs from 19:30 until just before 19:45. However, with Vote Only in Last Minute enabled and a 10-minute threshold, voting is blocked at 19:35. That earlier block wins over pre-Boost voting.

At 19:50, the final push aims for 100%. Boost application follows its own action path and need not wait for that vote.

### Pre-Boost voting during a pause

Use the same 20:00 close, 15-minute key-unlocked Boost time and 15-minute lead. Disable last-minute-only and set a pause that includes 19:35.

At 19:35, pre-Boost voting wins over the pause and aims for 100%. At the Boost application time, the Boost action runs separately. The lead gives earlier cycles a chance to raise exposure before it lands.

### Scheduled-only and the final push

Schedule voting at 10 hours and 4 hours before close. Enable Scheduled Voting Only.

Outside those windows, normal and final-window threshold voting wait. With 10 minutes remaining and a 10-minute Last Minute Threshold, the final push still aims for 100%. Flash and eligible pre-Boost voting also remain exceptions.

### A top-up across the final-window boundary

A challenge closes at 20:00. Set:

- Normal trigger 80%, normal target 95%.
- Final Window Duration 1 hour.
- Final-window trigger 40%, final-window target 60%.
- Vote Before Final Window on, with a 15-minute lead.

The top-up window runs from 18:45 through 19:15. At 19:05 and 70% exposure, it uses the normal 80% trigger and aims for 95%, even though the final window has started.

After 19:15, the final-window rule takes over. At 19:20 and 55%, it waits because 55% is not below the 40% trigger. At 39%, it aims for 60%.

At 19:50, a 10-minute final push replaces both pairs and aims for 100%.

### A scheduled window and the boundary top-up

Add a scheduled voting window from 18:30 to 19:30 to the previous setup.

At 19:05 and 70%, scheduled voting wins and aims for 100%. The boundary top-up would aim for 95%, but it is lower in priority.

## Voting after a new entry

Open **Settings → Core → General**, enable **Vote on New Entry**, and click **Save**. Use a challenge card’s cog for a choice that applies only there.

**Vote on New Entry** is off by default. When enabled, a newly detected photo can trigger voting between the winning rule's trigger and its higher target.

For trigger 80%, target 95%:

- A new entry at 85% can trigger voting toward 95%.
- A new entry at 95% or 100% does not trigger extra voting.
- Below 80%, normal voting already applies.

The app checks which photos are present, so changing their order alone is not a new entry.

A new entry never defeats Manual Only, Only Boost Mode, last-minute-only, a voting pause or scheduled-only blocking. During a voting pause, the app retains the new-entry request. After the pause, the current winning rule and current exposure decide whether it can vote. It still cannot vote past that rule's target.

New entries submitted by automatic actions can be detected in the same cycle. This does not itself guarantee post-submission voting: the setting, blocks and resolved target still apply.

## Missions and scenarios

**Vote for Missions** can add a limited mission vote when ordinary voting is waiting at its trigger. It stops at 100%, skips Flash and respects voting blocks. A run scoped to one challenge does not perform mission voting.

Scenarios are separate action plans. They run before the built-in challenge actions and can explicitly request votes or change the active settings. A phase's settings have the highest priority, above a challenge's manual setting. Manual Only still prevents the scenario from running.

See [Missions and rewards](EN-Missions-and-Rewards) and [Scenarios](EN-Scenarios) before combining these features with a timing plan.

## When the next check happens

Open **Settings → Application Settings** to change **Check Frequency**. Open **Timing Overrides → Last Minute** for **Last Minute Check Frequency**. Click **Save** after changing them.

Normal checks use a random interval between **Min** and **Max** under check frequency. Both default to 3 minutes, giving a fixed interval. The interval is measured from the previous cycle's start, so time spent working is not simply added again.

The app can bring a check forward to an upcoming boundary, such as:

- Entry into a final-push window.
- A scheduled voting or Auto-Submit time.
- A relative photo-submission threshold.
- A pre-final-window or pre-Boost voting window.
- A fresh-photo Boost wait ending or a blocking pin releasing.
- A currency rule or scenario time condition becoming due.

For example, if the ordinary next check would be at 19:52 but the final push begins at 19:50, the app plans the next cycle for that earlier boundary.

Inside a final-push window, the app uses **Last Minute Check Frequency**, default 1 minute. Active or due Auto-Submit schedules can also use this faster cadence. These checks share one cycle schedule; actions do not each start a separate voting loop.

A cycle that overruns still leaves a minimum 5-second gap. Failed challenge fetching caps the next normal wait at 30 seconds. Neither rule makes an unavailable network usable.

A voting pause does not stop checking. Other challenges and time-sensitive actions still need attention. The pause ending does not have its own special wake-up; voting resumes when a subsequent cycle permits it.

Flash does not itself request the final-push cadence. Other enabled actions can still affect the next check.

## Clock times, missed windows and sleep

Daily `HH:MM` times use **Timezone** in Application Settings, not necessarily the device's local timezone. Relative times such as "4 hours before close" follow the challenge deadline.

Scheduled voting maintains exposure during its window. It is not a single remembered vote. Restarting inside the window allows further voting; restarting after the whole window has passed does not replay it. Daylight-saving changes can move the real instant of a daily clock event.

Timing requires a running instance. A sleeping computer cannot vote. Closing the desktop voting window or the web voting tab stops its loop. Android's background service has a different lifecycle and depends on device permissions and battery controls.

Desktop sleep Boost is a best-effort action before sleep, not voting while asleep. See [Boost](EN-Boost) and [Desktop, Android and web](EN-Desktop-Android-and-Web).

## Related pages

[Complete voting settings](EN-Settings-Voting) · [Application settings](EN-Settings-Application) · [Boost](EN-Boost) · [Turbo](EN-Turbo) · [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
