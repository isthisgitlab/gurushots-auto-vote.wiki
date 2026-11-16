# Examples

[Home](Home) · [Latviski](LV-Examples)

These setups show how settings interact. Apply them to a single challenge first. Check inherited values, active scenario settings and logs before extending them to other challenges.

Open a challenge card's cog for examples that affect one joined challenge. The top-bar Settings cog changes defaults for all applicable challenges. Use the visible hour, minute and percentage fields, then click Save. Clock times use the app's Timezone. Expected behavior assumes readable challenge data, eligibility, network access and a running voter. It is not a guarantee of delivery or results.

## First session with explicit control

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/login.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/overview.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/challenge-settings.png)

Goal: inspect one challenge and make the first action yourself.

1. Open the challenge card's cog → Core → General.
2. Enable Manual Only and click Save.
3. Review the card's photos, exposure and available resources. Click Vote on that card when you want a manual top-up to 100%.
4. Return to the same settings and turn Manual Only off only after reviewing the automatic actions.

Expected: automatic voting, submission, Boost, Turbo, currency and scenario actions stay stopped for this challenge. Vote All skips it, but its individual manual Vote works. Other challenges are unaffected.

Trade-off: Run is hidden while Manual Only is enabled. You must deliberately re-enable automatic work.

## Vote only near the end

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/last-minute.png)

Goal: avoid routine voting until the final ten minutes.

1. Open the challenge card's cog → Timing Overrides → Last Minute.
2. Enable Vote Only in Last Minute and set Last Minute Threshold to 10 minutes.
3. Click Save. On the main screen, click Start Auto Vote if voting is stopped.

Expected: an ordinary challenge closing at 18:00 waits until its final ten-minute window, then votes toward 100%. A three-minute normal check interval can shorten around the boundary; it does not guarantee an exact 17:50 network action.

Exceptions: Flash is evaluated before the last-minute-only block. Manual Vote remains explicit. This option blocks automatic voting, not every Boost, Turbo or submission action.

## Pause overnight

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/voting-pause.png)

Goal: pause routine voting from 01:30 to 06:00.

1. Open the challenge card's cog → Timing Overrides → Voting Pause.
2. Enable Pause Voting. Under Pause Times, click Add time and enter 01:30.
3. Set Pause Duration (minutes) to 270 and click Save.
4. Check the next-pause information. In the selected app timezone, it should describe a pause ending at 06:00.

Expected: normal threshold voting and scheduled voting are blocked during the pause.

Exceptions: Flash, final last-minute voting and eligible pre-Boost voting take priority over the pause. Boost and Turbo have their own action paths. If a new photo arrives during the pause, its voting request is retained until the pause ends, but it still cannot vote past the then-resolved target.

Trade-off: exposure can decay while routine voting is paused.

## Vote around match rounds

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scheduled-voting.png)

Goal: top up during two daily windows.

1. Open the challenge card's cog → Timing Overrides → Scheduled Voting.
2. Enable Use Scheduled Voting. Under Voting Times, click Add time to add 08:00 and 20:00 as separate rows.
3. Set Voting Window (minutes) to 30 and enable Scheduled Voting Only.
4. Click Save and check the next voting window shown in the form.

Expected: inside either window, automatic voting targets 100%. Outside them, normal and final-window threshold voting is blocked.

Exceptions: Flash, last-minute and pre-Boost voting can still win earlier in the rule order. An overlapping voting pause blocks the scheduled window. Scheduled voting casts votes; it does not spend fill currency.

## Separate the trigger from the target

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/core-general.png)

Goal: allow exposure to fall before a larger top-up.

1. Open the challenge card's cog → Core → General.
2. Set Exposure to 80% and Exposure Target to 95%.
3. Enable Vote on New Entry and click Save.

Expected under the normal rule:

| Exposure | New entry detected | Result |
| --- | --- | --- |
| 79% | No | Vote toward 95% |
| 85% | No | Wait |
| 85% | Yes | Vote toward 95% |
| 95% | Yes | Wait |

The new-entry trigger bridges the gap between trigger and target. It does not exceed the winning target or bypass a block.

An Exposure Target of 0 means use the Exposure trigger value. It does not turn voting off. For this example, leave the target at 95% and check both fields before clicking Save.

## Taper before the final push

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/final-window.png)

Goal: maintain 95% normally, allow a lower level during the final hour, then finish at 100%.

1. Open the challenge card's cog → Core → General. Set Exposure to 90% and Exposure Target to 95%.
2. Open Timing Overrides → Final Window Exposure. Enable Use Final Window Exposure and set Final Window Duration to one hour.
3. Set Final Window Exposure to 40% and Final Window Exposure Target to 60%.
4. Enable Vote Before Final Window and set Vote Before Final Window Lead to 15 minutes.
5. In Last Minute, set Last Minute Threshold to 10 minutes. Click Save.

For an 18:00 close, the pre-final top-up window spans 16:45–17:15. It uses the normal 90/95 pair, including the first 15 minutes inside the final hour. At 17:20, the final-window 40/60 pair applies. In the final ten minutes, the higher-priority final push targets 100%.

Trade-off: a low final-window trigger deliberately permits lower exposure. A scheduled window can instead target 100%, while a pause can block the discretionary top-ups.

## Keep Boost and Turbo on different photos

Goal: apply Boost to the first entry and a won Turbo to the second.

1. Open the challenge card's cog → Core → Boost. Enable Auto-Apply Boost and set Boost Entry to 1.
2. In Core → Turbo, enable Auto-Earn Turbo and Auto-Apply Turbo. Set Turbo Entry to 2.
3. Click Save. On the card, check that the intended photos occupy those entry positions.
4. For a particular photo instead of a position, open Details and use Pin for Boost on one photo and Pin for Turbo on a different photo.

Expected: the two resources have different targets and retain their separate timing rules. Earning Turbo is distinct from applying it.

Exceptions: a missing or ineligible target can prevent use. A Turbo pin waits if its photo is absent or Boosted. Fresh-photo waits and uncertainty protection can delay ordinary automatic actions. A pin is an explicit photo choice, so it bypasses the subject-uncertainty guard. It does not create a free slot or make a rejected photo eligible.

## Submit only the photos you chose

Goal: control the normal automatic photo pool.

1. Open the challenge card's cog → Entries → Auto-Submit.
2. In Chosen Photos, click Choose photos. Select the intended photos and save the selection.
3. Enable Submit Only Chosen Photos. If order matters, also enable Use Chosen Photos in the order I picked them.
4. Enable Auto-Submit Missing Entries if you want scheduled submission. Click Save and check the chosen-photo thumbnails and their order.

Expected: normal automatic join and submission use usable photos from that list. With ordered selection, the first usable chosen photo takes priority.

Trade-offs: unavailable photos or a GuruShots refusal can leave no usable choice. This restriction needs an effective chosen-photo list; the switch alone does not create one. Emergency Submit and explicit manual actions have exceptions. Scenario actions naming a remembered photo also use that photo directly. A join with a saved record of coin spending can retry submission using an automatic choice unless Manual Only is enabled. To stop all automatic work, use Manual Only instead.

## Stagger additional entries

Goal: add later photos as the deadline approaches.

1. Open the challenge card's cog → Entries → Auto-Submit.
2. Enable Auto-Submit Missing Entries.
3. In Auto-Submit Schedule, keep Image 2 at 30 minutes before the end, Image 3 at 20 minutes and Image 4 at 10 minutes.
4. Click Save. Check Upcoming actions on the card as those times approach.

Expected: ordinary auto-submit adds at most one photo per cycle. A late start catches up over cycles. A challenge with fewer allowed entries uses the shifted schedule for its available slots.

In the same Auto-Submit group, Emergency Submit defaults to five minutes. It separately permits missing entries in that final window, even if Auto-Submit Missing Entries is off. It can relax normal selection restrictions and apply available Boost or won Turbo despite their ordinary auto-apply switches being off. To disable that emergency route, set Emergency Submit to zero hours and zero minutes, then click Save.

## Put a limit on joining with coins

Goal: allow joins that use a small number of coins while limiting each automatic join pass.

1. Open the top-bar Settings cog → Entries → Auto Join.
2. Enable Auto-Join Challenges. Set Max Coins Per Challenge to 20 and Coin Budget Per Cycle to 40.
3. Review the type and challenge-tag filters. Click Save.
4. Start automatic voting and check the join results and currency balance. Use Challenge Rules for the titles you choose. Settings on a joined challenge's card do not control when the app joins other challenges.

Expected: a challenge's coin cost must fit both its resolved per-challenge cap and the remaining cycle budget. Free challenges do not require a positive coin budget. A later cycle has a new cycle budget; 40 is not a daily or lifetime cap.

The app selects a usable photo and rechecks the coin cost before attempting to spend coins. These checks do not guarantee an outcome. If the spending outcome is unknown, check GuruShots before clearing the saved spending record. Clearing it can permit the app to spend coins again.

For a manual join with coins, open Discover and select Join on the intended challenge. Read the displayed coin cost and expected balance before confirming. Cancel if the coin cost is not acceptable. Free joins act immediately. Manual confirmation of coin spending is separate from the automatic cycle budget.

A new attempt to spend coins with an unknown outcome still reduces that cycle's remaining budget. Keep its spending record while checking GuruShots. A retry with that record retained attempts photo submission without spending coins again. Only use **I wasn't charged** after verifying that no coins were taken. Clearing the record can permit the app to spend coins again.

## Preserve currency reserves

Goal: keep five keys, ten swaps and three fills for later manual choices.

1. Open Settings → Core → Keys, Swaps & Fills.
2. Set Keep At Least (Keys) to 5, Keep At Least (Swaps) to 10 and Keep At Least (Fills) to 3.
3. Click Save. Review the balance and any skipped-action explanation when the remaining spendable amount reaches a reserve.

Expected: automatic spending routes that honor reserves retain these amounts. Scenario spending limits add another ceiling. Use Fills for Missions still honors the fill reserve.

Trade-off: a due automatic action can be skipped even though the balance is not zero. Manual currency actions can bypass reserves. Review their confirmation rather than assuming the reserve protects every click.

## A two-phase plan for a multi-day challenge

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-builder.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-builder-finish.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-simulation.png)

Goal: use a lower normal trigger early, then raise it in the last day without spending keys, swaps or fills through scenario actions.

1. Open Settings → Scenarios → New scenario. Stay on Builder and name it Two-stage example.
2. Use Phase name and Add phase to create Early and Finish. In Starts in phase, select Early.
3. Under Early → Settings while in this phase, use Add setting to add both Exposure and Exposure Target. Enter 70% and 85%.
4. In Early, click Add rule. Set Runs to Only once. Click Add condition and choose Time left until the end. In At most, enter 1d, meaning one day.
5. Click Add action, choose Go to a phase and select Finish. Leave this phase-change action last.
6. Under Finish → Settings while in this phase, add both Exposure and Exposure Target. Enter 90% and 100%. Click Save scenario.
7. Open a joined multi-day challenge's cog → Core → General. Select Two-stage example in Scenario and click Save.
8. Return to the scenario's editor. In Simulate on challenge, select that challenge and click Simulate. Review the proposed phase change without spending resources.

Expected: the phase overlay supplies the normal exposure values. When the rule runs within the last day, the phase changes. The normal voter uses the new phase values.

Exceptions: Flash, last-minute, pause, schedules and final-window rules retain their own behavior. Set unwanted automatic spending options off separately; this scenario does not disable unrelated automation. Phase settings outrank manual challenge overrides. Simulation assumes success and cannot predict votes or rank.

Do not reset progress to make a preview look different. Resetting a real scenario can repeat actions and restart spend counters.

## Control one computer from a phone

Goal: inspect and control the desktop without creating a second voter.

1. On the computer's main screen, click Start Auto Vote.
2. Open Settings → Application Settings → Remote access and enable Allow control from your phone.
3. Click Show and scan the QR code with the phone. Wait for Connected.
4. Keep the computer awake with its window open. Use the phone page to inspect the same challenge cards.

Expected: the phone controls that desktop instance. Phone-local theme and compact-view choices do not change the computer.

Trade-off: the link grants spending access. If the connection drops during a spending action, its result may be unknown. Reset pairing if the link leaks; verify an unknown action before repeating it.

## Let Android be the voter

Goal: run a session on the phone instead of the computer.

1. On the computer, click Stop Auto Vote.
2. In Android's system settings for the app, allow notifications, unrestricted battery use and exact alarms where required.
3. Open the Android app and click Start Auto Vote.
4. Turn off the screen, then inspect the persistent notification and its last-cycle information.

Expected: the foreground service schedules background cycles. Vendor controls and network loss can still interrupt them. Snap Turbo is skipped during background voting.

Do not use Control my computer for this setup; that changes the phone into a controller and stops its own voter.

Related: [Voting and timing](EN-Voting-and-Timing) · [Scenarios](EN-Scenarios) · [Photo and joining settings](EN-Settings-Photos-and-Joining) · [Currency, mission and notification settings](EN-Settings-Currency-Missions-and-Notifications)
