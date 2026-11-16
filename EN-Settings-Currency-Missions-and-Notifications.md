# Currency, mission and notification settings

[Home](Home) · [Latviski](LV-Settings-Currency-Missions-and-Notifications)

These settings control automatic currency use, mission assistance, prize claims and reminders. Defaults follow the [version covered by this guide](Home#version-coverage).

The project is independent and is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Open the right controls

Open **Settings → Core → Keys, Swaps & Fills** for automatic spending and reserves. For mission assistance, rewards and reminders, open **Settings → Application Settings**, then find **Missions**, **Rewards** or **Notifications**. These are groups within Application Settings, not separate tabs. Change the controls and click **Save**. Click **Start Auto Vote** on the main screen to run automatic work.

## Scope and shared timing rules

Currency automation supports global defaults and per-challenge settings through rules, profiles and overrides. Active scenario-phase values take priority for settings that a phase may change.

Reserves, all mission options, prize claiming and notifications are global. They cannot be given different values by a scenario phase.

Turn switches on or off. Automatic key use, swapping and exposure fills are off by default.

Currency timing fields combine with AND. All configured conditions must hold. A duration of 0 or elapsed percent of 0 removes that condition. With all three at 0, timing adds no restriction.

Enter after-start and before-end waits in the hours and minutes fields. Use whole values, with minutes from 0 to 59 and a total no greater than 720 hours. Set both fields to zero to remove that condition. Percentage fields use whole numbers from 0 to 99. Missing required timing information does not authorize spending.

For example, choose 11 hours and 0 minutes after start, 7 hours and 0 minutes before end, and 50 for elapsed percentage. All three must hold: at least 11 hours elapsed, no more than seven hours remaining and at least half the challenge completed. Auto Join instead uses its first active timing choice.

## Automatic key settings

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/currency.png)

| Setting | Default and bounds | Explanation and example |
|---|---|---|
| Auto-Use a Key | Off; switch | Unlocks an offered locked or missed Boost with a key. Enable only where unlocking is worth a key. It does not itself apply Boost. |
| Key: After Time From Start | 0 hours and 0 minutes; whole hours and minutes, total up to 720 hours. | Choose 11 hours and 0 minutes: this waits 11 hours after start. Both fields at zero remove the condition. |
| Key: Within Time Before End | 0 hours and 0 minutes; whole hours and minutes, total up to 720 hours. | Choose 7 hours and 0 minutes: this limits unlocking to the final seven hours. Both fields at zero remove the condition. |
| Key: After % Of Challenge | 0; 0–99% | `75` waits until three quarters elapsed. `0` removes this restriction. |

Automatic unlocking also needs a readable balance above the key reserve and a live challenge offering the action.

After unlocking, ordinary Boost application uses Auto-Apply Boost and Key-Unlocked Boost Time. Leaving that time at 0 disables ordinary application through that route, even though the key rule may still unlock.

## Automatic swap settings

| Setting | Default and bounds | Explanation and example |
|---|---|---|
| Auto-Swap a Photo | Off; switch | Spends a swap to replace an entry with an eligible selected photo. Enable for a specific challenge or profile. |
| Swap: After Time From Start | 0 hours and 0 minutes; whole hours and minutes, total up to 720 hours. | Choose 72 hours and 0 minutes: this waits three days after start. Both fields at zero remove the condition. |
| Swap: Within Time Before End | 0 hours and 0 minutes; whole hours and minutes, total up to 720 hours. | Choose 24 hours and 0 minutes: this limits swapping to the final day. Both fields at zero remove the condition. |
| Swap: After % Of Challenge | 0; 0–99% | `80` waits until 80% elapsed. `0` removes this restriction. |
| Swap Entry | 0; whole-number 0–4 | 1–4 select a slot. `0` means the last entry. With protection on, the search can move backward to another eligible entry. |
| Swap The Entry With Fewest Votes | Off; switch | Overrides Swap Entry with the eligible entry having fewest votes. Useful when the weakest photo is not always last. |
| Allow Swapping Boosted, Turbo or Guru-Picked Entries | Off; switch | Allows replacing protected entries, including relevant pinned targets. Leave off to avoid removing a photo with Boost, Turbo or Guru’s Pick. Known Guru’s Pick protection depends on readable server information. |
| Swap Only Below Votes | 0; whole-number 0–1,000,000 votes | Strict ceiling. `100` allows fewer than 100 votes. `0` removes the vote condition. |
| Max Swaps In This Challenge | 1; whole-number 1–10 swaps | Stops ordinary automatic swapping at this count. `2` permits up to two counted swaps. There is no zero/off value here: use Auto-Swap off. |

When server swap history is available, the maximum uses that history, including manual swaps. When history is absent, local counting covers only ordinary automatic swaps. Manual and scenario swaps do not count in that fallback. If an automatic swap is counted but its outcome is unknown, it remains counted.

The incoming photo is selected before spending. Chosen-photo preferences apply. With chosen-only active and no usable chosen replacement, the swap is skipped. Ordinary automatic swapping does not bring a previously removed photo back.

Votes, Boost, Turbo and Guru’s Pick remain with their original photo. A swap-back requires another swap and current eligibility.

## Automatic exposure-fill settings

In **Fill When Exposure Below**, enter a whole percentage. Click **Save** after setting the switch, threshold, timing and maximum.

| Setting | Default and bounds | Explanation and example |
|---|---|---|
| Auto-Use a Fill | Off; switch | Spends a fill only when low exposure cannot be adequately recovered by voting. Useful when there are no more photos to vote on in a Flash challenge. |
| Fill When Exposure Below | 50; 1–100% | Exposure must be strictly below this threshold, and voting must be unable to reach it. `50` does not trigger at exactly 50%. |
| Fill: After Time From Start | 0 hours and 0 minutes; whole hours and minutes, total up to 720 hours. | Choose 1 hour and 0 minutes: this waits one hour after start. Both fields at zero remove the condition. |
| Fill: Within Time Before End | 0 hours and 0 minutes; whole hours and minutes, total up to 720 hours. | Choose 0 hours and 30 minutes: this limits filling to the final half-hour. Both fields at zero remove the condition. |
| Fill: After % Of Challenge | 0; 0–99% | `90` restricts it to the final tenth. `0` removes this condition. |
| Max Auto Fills In This Challenge | 1; whole-number 1–10 fills | Caps ordinary automatic exposure fills in this challenge. `2` permits two. Use the main switch to disable spending. |

A fill raises exposure to 100%, rather than merely to the threshold. The threshold decides when spending is justified.

If exposure is 40% and voting can reach 60%, a threshold of 50% does not spend a fill. If readable voting information shows only 45% reachable, it can qualify. If the app cannot read the voting information, it does not assume that a fill is needed.

The cap does not include manual fills, mission fills or scenario fills. An ordinary automatic fill without a usable response remains counted. If the app cannot read the required fill counts, it stops further automatic fills.

On Android, automatic exposure fills run in the background service while auto-vote is on.

## Global currency reserves

| Setting | Default and bounds | Example |
|---|---|---|
| Keep At Least (Keys) | 0; whole-number 0–1,000 keys | Set 2 to keep at least two after automatic key use. |
| Keep At Least (Swaps) | 0; whole-number 0–1,000 swaps | Set 5 to preserve five for manual decisions. |
| Keep At Least (Fills) | 0; whole-number 0–1,000 fills | Set 3 to stop automatic and mission fills at a balance of three. |

Zero means no reserve. Automatic spending requires a readable balance that can remain at or above the reserve. Scenario spending also respects these reserves.

Explicit manual actions on challenge cards can spend below these reserves. Reserves do not forbid every account action and do not limit coins spent on joining. Check the displayed cost before confirming.

## Mission settings

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/missions.png)

Open **Settings → Application Settings → Missions**. All five switches are app-wide and off by default. Enable the assistance you want, click **Save**, then click **Start Auto Vote** if stopped. The [mission guide](EN-Missions-and-Rewards) gives the complete early-joining walkthrough.

| Setting | Effect, dependency and example |
|---|---|
| Save Turbos for Missions | Holds earnable Turbo for a Win Turbo mission, releasing it when that mission is active or one hour before its configured application time. Needs Auto-Earn Turbo. Use when early earning leaves no Turbo for missions. In-progress games finish immediately. |
| Join Early for Missions | Lets a joining or Turbo-winning mission bring joining forward for suitable open challenges that automatic joining is allowed to enter. Challenge filters and coin limits still apply. For a joining mission, enough suitable challenges must remain to finish it. For a Turbo mission, the app joins only the extra challenges needed and starts with those closing soonest. |
| Use Fills for Missions | While a supported mission needs progress, the app spends a fill before voting if exposure is below 100%. It uses at most one fill per challenge per cycle. Keeps the fill reserve. Use only if the reward is worth the fills. |
| Use Boosts for Missions | Applies a free or already unlocked Boost earlier. Needs Auto-Apply Boost and a nonzero applicable time setting. Does not spend a key. Use to advance a Boost mission without enabling key spending. |
| Vote for Missions | Shares needed votes across challenges without waiting for normal exposure triggers, stopping at 100%. Can exceed a lower final-window target. Only Boost, last-minute-only, pauses and scheduled-only restrictions remain. Single-challenge Run does not do this assistance. |

The app does not automate the all-star mission. Extra mission voting skips Flash; ordinary Flash voting can still advance the corresponding mission.

Mission fills have mission-specific counts rather than the ordinary automatic-fill cap. Spending stops when the requirement is met or confirmed fills fail to move progress. Review reserves before enabling this route.

## Prize claiming

Open **Settings → Application Settings → Rewards**. **Auto-Claim Prizes** is app-wide and off by default. Turn it on and click **Save** to allow claims during automatic voting.

It claims available resources from finished challenges and prizes from completed missions during automatic operation. It checks at most once an hour. It does not create rewards or automate every reward type.

For example, enable it when you want completed challenge resources collected while auto-vote runs, even with all five mission-assistance switches off.

## Notification settings

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/notifications.png)

Open **Settings → Application Settings → Notifications**. Choose the notices you want, set **Warn this far ahead** in minutes and click **Save**. All these choices are app-wide.

| Setting | Default | Purpose and example |
|---|---|---|
| Notify from scenarios | On | Allows scenario messages where the app supports these notifications. Leave on for a plan’s “review this challenge” notice. |
| Notify before boost | Off | Warns about an upcoming Boost action. Enable when you need a reminder to leave the app running. |
| Notify before turbo | Off | Warns before applying a won Turbo to a photo. A 10-minute lead can warn before its planned application. It does not warn before starting the game. |
| Notify before auto-submit | Off | Warns before a planned deadline-related automatic photo submission. |
| Notify before emergency submit | Off | Warns before the emergency submission window. It does not disable its overrides. |
| Warn this far ahead | 5; whole-number 1–60 minutes | Lead for deadline warnings. Set 10 for an approximately ten-minute warning when a running cycle observes it. |

Warnings are best effort and occur only on cycles the app actually runs. A coarse check interval can make a warning late or miss its intended lead. An operating system can suppress notifications. Neither a reminder nor a scenario notice keeps a sleeping computer awake.

Scenario system notifications are supported by the desktop app. Android notification permission does not provide every desktop notification behavior. If a notice is absent, check the operating system's notification permission and review the scenario or upcoming action in the app.

## Worked setups

To preserve resources, leave all spending switches off and set reserves to the balances you want retained. If you later enable a scenario or mission fill option, those automatic routes still respect reserves. Manual actions remain your responsibility.

For a cautious ordinary fill rule, enable Auto-Use a Fill for one challenge, keep the default 50% threshold and one-fill cap, and add a suitable fill reserve. At 40% exposure, the app avoids spending if it can confirm that voting can raise exposure to 55%.

For mission assistance without currency spending, enable Save Turbos for Missions and Vote for Missions while leaving Use Fills for Missions and Auto-Key off. Review the voting restrictions and ordinary Boost/Turbo settings separately.

## Related pages

[Currency actions](EN-Currency-Actions) · [Missions and rewards](EN-Missions-and-Rewards) · [Scenarios](EN-Scenarios) · [Joining challenges](EN-Joining-Challenges)
