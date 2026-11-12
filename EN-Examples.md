# Examples

[Home](Home) · [Latviski](LV-Examples)

These setups show how settings interact. Apply them to a single challenge first. Check inherited values, active scenario settings and logs before extending them to other challenges.

Durations below use the stored key's units. Clock times use the app timezone. Expected behavior assumes readable challenge data, eligibility, network access and a running voter. It is not a guarantee of delivery or results.

## First session with explicit control

Goal: inspect one challenge and make the first action yourself.

1. Set that challenge's `manualPhotosOnly` to `true`.
2. Review its photos, exposure and available resources.
3. Use its individual Vote action when you want a top-up to 100%.
4. Turn Manual Only off only after reviewing the automatic actions.

Expected: automatic voting, submission, Boost, Turbo, currency and scenario actions stay stopped for this challenge. Vote All skips it, but its individual manual Vote works. Other challenges are unaffected.

Trade-off: Run also does nothing for this challenge. You must deliberately re-enable automatic work.

## Vote only near the end

Goal: avoid routine voting until the final ten minutes.

Set `voteOnlyInLastMinute=true` and `lastMinuteThreshold=10`.

Expected: an ordinary challenge closing at 18:00 waits until its final ten-minute window, then votes toward 100%. A three-minute normal check interval can shorten around the boundary; it does not guarantee an exact 17:50 network action.

Exceptions: Flash is evaluated before the last-minute-only block. Manual Vote remains explicit. This option blocks automatic voting, not every Boost, Turbo or submission action.

## Pause overnight

Goal: pause routine voting from 01:30 to 06:00.

Set:

- `useVotingPause=true`
- `votingPauseTime=["01:30"]`
- `votingPauseDurationMinutes=270`

Expected: normal threshold voting and scheduled voting are blocked during the pause.

Exceptions: Flash, final last-minute voting and eligible pre-Boost voting take priority over the pause. Boost and Turbo have their own action paths. If a new photo arrives during the pause, its voting request is retained until the pause ends, but it still cannot vote past the then-resolved target.

Trade-off: exposure can decay while routine voting is paused.

## Vote around match rounds

Goal: top up during two daily windows.

Set `useScheduledFill=true`, `scheduledFillTime=["08:00","20:00"]`, `scheduledFillWindowMinutes=30` and `scheduledFillReplaces=true`.

Expected: inside either window, automatic voting targets 100%. Outside them, normal and final-window threshold voting is blocked.

Exceptions: Flash, last-minute and pre-Boost voting can still win earlier in the rule order. An overlapping voting pause blocks the scheduled window. The word “Fill” in these identifiers does not mean the app spends fill currency for scheduled voting.

## Separate the trigger from the target

Goal: allow exposure to fall before a larger top-up.

Set `exposure=80`, `exposureTarget=95` and `voteOnNewEntry=true`.

Expected under the normal rule:

| Exposure | New entry detected | Result |
| --- | --- | --- |
| 79% | No | Vote toward 95% |
| 85% | No | Wait |
| 85% | Yes | Vote toward 95% |
| 95% | Yes | Wait |

The new-entry trigger bridges the gap between trigger and target. It does not exceed the winning target or bypass a block.

`exposureTarget=0` means “use the trigger.” It does not turn voting off. When changing values through the CLI, use a valid intermediate pair; lower the trigger before setting a target below the current trigger.

## Taper before the final push

Goal: maintain 95% normally, allow a lower level during the final hour, then finish at 100%.

Set:

- `exposure=90`, `exposureTarget=95`
- `useFinalWindowExposure=true`, `finalWindowDuration=3600`
- `finalWindowExposure=40`, `finalWindowExposureTarget=60`
- `voteBeforeFinalWindow=true`, `voteBeforeFinalWindowLeadMin=15`
- `lastMinuteThreshold=10`

For an 18:00 close, the pre-final top-up window spans 16:45–17:15. It uses the normal 90/95 pair, including the first 15 minutes inside the final hour. At 17:20, the final-window 40/60 pair applies. In the final ten minutes, the higher-priority final push targets 100%.

Trade-off: a low final-window trigger deliberately permits lower exposure. A scheduled window can instead target 100%, while a pause can block the discretionary top-ups.

## Keep Boost and Turbo on different photos

Goal: apply Boost to the first entry and a won Turbo to the second.

Set `boostImageIndex=1`, `turboImageIndex=2`, `autoBoost=true`, `useTurbo=true` and `autoTurbo=true`. Alternatively, pin each feature to the intended photo.

Expected: the two resources have different targets and retain their separate timing rules. Earning Turbo is distinct from applying it.

Exceptions: a missing or ineligible target can prevent use. A Turbo pin waits if its photo is absent or Boosted. Fresh-photo waits and uncertainty protection can delay ordinary automatic actions. A pin is an explicit photo choice, so it bypasses the subject-uncertainty guard. It does not create a free slot or make a rejected photo eligible.

## Submit only the photos you chose

Goal: control the normal automatic photo pool.

1. Select the intended photos in Chosen Photos.
2. Set `chosenPhotosOnly=true`.
3. Set `chosenPhotosInOrder=true` if selection order matters.
4. Enable `autoSubmit` if you want scheduled submission.

Expected: normal automatic join and submission use usable photos from that list. With ordered selection, the first usable chosen photo takes priority.

Trade-offs: a photo already used elsewhere or refused by GuruShots can leave no usable choice. Emergency Submit and explicit manual actions have exceptions to chosen-only behavior. To stop all automatic work, use Manual Only instead.

## Stagger additional entries

Goal: add later photos as the deadline approaches.

Enable `autoSubmit`. Keep the default `autoSubmitSchedule`: two entries with 30 minutes left, three with 20 minutes left and four with 10 minutes left.

Expected: ordinary auto-submit adds at most one photo per cycle. A late start catches up over cycles. A challenge with fewer allowed entries uses the shifted schedule for its available slots.

`emergencySubmit=300` separately permits missing entries in the final five minutes, even if ordinary Auto-Submit is off. It can relax normal selection restrictions and apply available Boost or won Turbo despite their ordinary auto-apply switches being off. Set `emergencySubmit=0` if you do not want that emergency route.

## Put a limit on paid joining

Goal: allow small paid joins while limiting each automatic join pass.

Set `autoJoin=true`, `autoJoinMaxCoins=20` and `autoJoinCycleCoinBudget=40`. Add the type and challenge-tag restrictions you actually want.

Expected: a paid challenge must fit both its resolved per-challenge cap and the remaining cycle budget. Free challenges do not require a positive coin budget. A later cycle has a new cycle budget; 40 is not a daily or lifetime cap.

The app selects a usable photo and rechecks the price before a fresh charge. These checks do not guarantee an outcome. If a payment answer is unknown, check GuruShots before clearing its payment record. Clearing it can permit a second charge.

For manual CLI joining, first inspect the cost. This fictitious ID must be replaced:

```sh
./gurucli join 12345
```

If you choose to approve payment of no more than 20 coins:

```sh
./gurucli join 12345 --yes --max-coins=20
```

Manual joining does not use the automatic cycle budget as your confirmation.

## Preserve currency reserves

Goal: keep five keys, ten swaps and three fills for later manual choices.

Set `currencyReserveKeys=5`, `currencyReserveSwaps=10` and `currencyReserveFills=3`.

Expected: automatic spending routes that honor reserves retain these amounts. Scenario spending limits add another ceiling. `missionUseFills` still honors the fill reserve.

Trade-off: a due automatic action can be skipped even though the balance is not zero. Manual currency actions can bypass reserves. Review their confirmation rather than assuming the reserve protects every click.

## A two-phase plan for a multi-day challenge

Goal: use a lower normal trigger early, then raise it in the last day without spending keys, swaps or fills through scenario actions.

1. In Scenarios, create a scenario named `Two-stage example`.
2. Create phases `Early` and `Finish`. Select `Early` as the start phase.
3. In `Early` phase settings, set `exposure=70` and `exposureTarget=85`.
4. Add a rule with repeat Once, condition Before end with maximum `1d`, and action Go to phase `Finish`.
5. In `Finish` phase settings, set `exposure=90` and `exposureTarget=100`.
6. Save and assign the scenario to one joined multi-day challenge.
7. Preview it with the current-state preview and simulation.

Expected: the phase overlay supplies the normal exposure values. When the rule runs within the last day, the phase changes. The normal voter uses the new phase values.

Exceptions: Flash, last-minute, pause, schedules and final-window rules retain their own behavior. Set unwanted automatic spending options off separately; this scenario does not disable unrelated automation. Phase settings outrank manual challenge overrides. Simulation assumes success and cannot predict votes or rank.

Do not reset progress to make a preview look different. Resetting a real scenario can repeat actions and restart spend counters.

## Control one computer from a phone

Goal: inspect and control the desktop without creating a second voter.

Start desktop voting, enable remote access, and open its private pairing link on the phone. Confirm Connected. Keep the computer awake with its window open.

Expected: the phone controls that desktop instance. Phone-local theme and compact-view choices do not change the computer.

Trade-off: the link grants spending access. A disconnected spend may have an unknown result. Reset pairing if the link leaks; verify an unknown action before repeating it.

## Let Android be the voter

Goal: run a session on the phone instead of the computer.

Stop desktop and CLI voting. On Android, allow notifications, unrestricted battery use and exact alarms where required. Start auto-vote and check the persistent notification after turning off the screen.

Expected: the foreground service schedules background cycles. Vendor controls and network loss can still interrupt them. Snap Turbo is skipped by the headless background service.

Do not use Control my computer for this setup; that changes the phone into a controller and stops its own voter.

Related: [Voting and timing](EN-Voting-and-Timing) · [Scenarios](EN-Scenarios) · [Photo and joining settings](EN-Settings-Photos-and-Joining) · [Currency, mission and notification settings](EN-Settings-Currency-Missions-and-Notifications)
