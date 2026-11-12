# Currency, mission and notification settings

[Home](Home) · [Latviski](LV-Settings-Currency-Missions-and-Notifications)

These settings control automatic currency use, mission assistance, prize claims and reminders. Defaults describe **1.15.8-beta.0**. Stable **1.15.7** can differ.

The project is independent and is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Scope and shared timing rules

Currency automation supports global defaults and per-challenge settings through rules, profiles and overrides. Active scenario-phase values take priority for settings that a phase may change.

Reserves, all mission options, prize claiming and notifications are global. They cannot be given different values by a scenario phase.

Every boolean below accepts `true` or `false`. Automatic key, swap and exposure-fill switches default to off.

Currency timing fields combine with AND. All configured conditions must hold. A duration of 0 or elapsed percent of 0 removes that condition. With all three at 0, timing adds no restriction.

After-start and before-end durations accept whole seconds from 0 to 2,592,000 (30 days). The GUI provides duration inputs. Percent fields accept 0–99%, including fractions. Missing required timing data does not authorize spending.

For example, after-start 39,600 seconds, before-end 25,200 seconds and elapsed percent 50 require at least 11 hours elapsed, no more than seven hours remaining and at least half the challenge completed. This differs from auto-join timing’s alternative conditions.

## Automatic key settings

| UI label and key | Default and bounds | Explanation and example |
|---|---|---|
| Auto-Use a Key — `autoKeyUnlock` | Off; boolean | Unlocks an offered locked or missed Boost with a key. Enable only where unlocking is worth a key. It does not itself apply Boost. |
| Key: After Time From Start — `autoKeyAfterStart` | 0 seconds; whole-number 0–2,592,000 seconds (30 days) | `39600` waits 11 hours after start. `0` imposes no after-start wait. |
| Key: Within Time Before End — `autoKeyBeforeEnd` | 0 seconds; whole-number 0–2,592,000 seconds (30 days) | `25200` restricts unlocking to the last seven hours. `0` removes this restriction. |
| Key: After % Of Challenge — `autoKeyAfterPercent` | 0; 0–99% | `75` waits until three quarters elapsed. `0` removes this restriction. |

Automatic unlocking also needs a readable balance above the key reserve and a live challenge offering the action.

After unlocking, ordinary Boost application uses Auto-Apply Boost and Key-Unlocked Boost Time. Leaving that time at 0 disables ordinary application through that route, even though the key rule may still unlock.

## Automatic swap settings

| UI label and key | Default and bounds | Explanation and example |
|---|---|---|
| Auto-Swap a Photo — `autoSwap` | Off; boolean | Spends a swap to replace an entry with an eligible selected photo. Enable for a specific challenge or profile. |
| Swap: After Time From Start — `autoSwapAfterStart` | 0 seconds; whole-number 0–2,592,000 seconds (30 days) | `259200` waits three days. `0` imposes no after-start wait. |
| Swap: Within Time Before End — `autoSwapBeforeEnd` | 0 seconds; whole-number 0–2,592,000 seconds (30 days) | `86400` limits swaps to the final day. `0` removes this restriction. |
| Swap: After % Of Challenge — `autoSwapAfterPercent` | 0; 0–99% | `80` waits until 80% elapsed. `0` removes this restriction. |
| Swap Entry — `autoSwapImageIndex` | 0; whole-number 0–4 | 1–4 select a slot. `0` means the last entry. With protection on, the search can move backward to another eligible entry. |
| Swap The Entry With Fewest Votes — `autoSwapLowestVotes` | Off; boolean | Overrides Swap Entry with the eligible entry having fewest votes. Useful when the weakest photo is not always last. |
| Allow Swapping Boosted, Turbo or Guru-Picked Entries — `autoSwapAllowBoosted` | Off; boolean | Allows replacing protected entries, including relevant pinned targets. Leave off to avoid removing a power-bearing photo. Known Guru’s Pick protection depends on readable server information. |
| Swap Only Below Votes — `autoSwapMaxVotes` | 0; whole-number 0–1,000,000 votes | Strict ceiling. `100` allows fewer than 100 votes. `0` removes the vote condition. |
| Max Swaps In This Challenge — `autoSwapMax` | 1; whole-number 1–10 swaps | Stops ordinary automatic swapping at this count. `2` permits up to two counted swaps. There is no zero/off value here: use Auto-Swap off. |

When server swap history is available, the maximum uses that history, including manual swaps. When history is absent, local counting covers only ordinary automatic swaps. Manual and scenario swaps do not count in that fallback. An unclear counted automatic swap remains counted.

The incoming photo is selected before spending. Chosen-photo preferences apply. With chosen-only active and no usable chosen replacement, the swap is skipped. Ordinary automatic swapping does not bring a previously removed photo back.

Votes, Boost, Turbo and Guru’s Pick remain with their original photo. A swap-back requires another swap and current eligibility.

## Automatic exposure-fill settings

The exposure threshold also accepts fractional percentages, such as 49.5%.

| UI label and key | Default and bounds | Explanation and example |
|---|---|---|
| Auto-Use a Fill — `autoExposureFill` | Off; boolean | Spends a fill only when low exposure cannot be adequately recovered by voting. Useful for an exhausted Flash vote pool. |
| Fill When Exposure Below — `autoExposureFillBelow` | 50; 1–100% | Exposure must be strictly below this threshold, and voting must be unable to reach it. `50` does not trigger at exactly 50%. |
| Fill: After Time From Start — `autoExposureFillAfterStart` | 0 seconds; whole-number 0–2,592,000 seconds (30 days) | `3600` waits an hour. `0` removes this condition. |
| Fill: Within Time Before End — `autoExposureFillBeforeEnd` | 0 seconds; whole-number 0–2,592,000 seconds (30 days) | `1800` limits it to the last half-hour. `0` removes this condition. |
| Fill: After % Of Challenge — `autoExposureFillAfterPercent` | 0; 0–99% | `90` restricts it to the final tenth. `0` removes this condition. |
| Max Auto Fills In This Challenge — `autoExposureFillMax` | 1; whole-number 1–10 fills | Caps ordinary automatic exposure fills in this challenge. `2` permits two. Use the main switch to disable spending. |

A fill raises exposure to 100%, rather than merely to the threshold. The threshold decides when spending is justified.

If exposure is 40% and voting can reach 60%, a threshold of 50% does not spend a fill. If readable voting information shows only 45% reachable, it can qualify. Unreadable voting information refuses this inference.

The cap does not include manual fills, mission fills or scenario fills. An ordinary automatic fill without a usable response remains counted. Unreadable required counts prevent further automatic filling.

On Android, automatic exposure fills run in the background service while auto-vote is on.

## Global currency reserves

| UI label and key | Default and bounds | Example |
|---|---|---|
| Keep At Least (Keys) — `currencyReserveKeys` | 0; whole-number 0–1,000 keys | Set 2 to keep at least two after automatic key use. |
| Keep At Least (Swaps) — `currencyReserveSwaps` | 0; whole-number 0–1,000 swaps | Set 5 to preserve five for manual decisions. |
| Keep At Least (Fills) — `currencyReserveFills` | 0; whole-number 0–1,000 fills | Set 3 to stop automatic and mission fills at a balance of three. |

Zero means no reserve. Automatic spending requires a readable balance that can remain at or above the reserve. Scenario spending also respects these reserves.

Manual card and CLI actions can spend below them. Reserves are not a ban on every account action, and they do not limit paid-join coins.

## Mission settings

All five are global booleans, default off.

| UI label and key | Effect, dependency and example |
|---|---|
| Save Turbos for Missions — `missionSaveTurbos` | Holds earnable Turbo for a Win Turbo mission, releasing it when that mission is active or one hour before its configured application time. Needs Auto-Earn Turbo. Use when early earning leaves no Turbo for missions. In-progress games finish immediately. |
| Join Early for Missions — `missionJoinEarly` | Can lift auto-join timing during Join or Win Turbo missions. Needs eligible auto-join candidates and retains scope/coin checks. A join mission needs enough eligible open candidates to finish. A Turbo mission joins only the shortage, preferring earlier closes. |
| Use Fills for Missions — `missionUseFills` | Spends below 100% exposure before voting, at most one fill per challenge per cycle, while a supported mission needs progress. Keeps the fill reserve. Use only if the reward is worth the fills. |
| Use Boosts for Missions — `missionUseBoosts` | Applies a free or already unlocked Boost earlier. Needs Auto-Apply Boost and a nonzero applicable time setting. Does not spend a key. Use to advance a Boost mission without enabling key spending. |
| Vote for Missions — `missionVote` | Shares needed votes across challenges without waiting for normal exposure triggers, stopping at 100%. Can exceed a lower final-window target. Only Boost, last-minute-only, pauses and scheduled-only restrictions remain. Single-challenge Run does not do this assistance. |

The app does not automate the all-star mission. Extra mission voting skips Flash; ordinary Flash voting can still advance the corresponding mission.

Mission fills have mission-specific counts rather than the ordinary automatic-fill cap. Spending stops when the requirement is met or confirmed fills fail to move progress. Review reserves before enabling this route.

## Prize claiming

**Auto-Claim Prizes — `autoClaimPrizes`** is global, boolean and off by default.

It claims available resources from finished challenges and prizes from completed missions during automatic operation. It checks at most once an hour. It does not create rewards or automate every reward type.

For example, enable it when you want completed challenge resources collected while auto-vote runs, even with all five mission-assistance switches off.

## Notification settings

All notification switches below are global booleans.

| UI label and key | Default | Purpose and example |
|---|---|---|
| Notify from scenarios — `notifyOnScenario` | On | Allows scenario messages on supported notification hosts. Leave on for a plan’s “review this challenge” notice. |
| Notify before boost — `notifyOnBoost` | Off | Warns about an upcoming Boost action. Enable when you need a reminder to leave the app running. |
| Notify before turbo — `notifyOnTurbo` | Off | Warns before applying a won Turbo to a photo. A 10-minute lead can warn before its planned application. It does not warn before starting the game. |
| Notify before auto-submit — `notifyOnAutoSubmit` | Off | Warns before a planned deadline-related automatic photo submission. |
| Notify before emergency submit — `notifyOnEmergencySubmit` | Off | Warns before the emergency submission window. It does not disable its overrides. |
| Warn this far ahead — `notifyLeadTime` | 5; whole-number 1–60 minutes | Lead for deadline warnings. Set 10 for an approximately ten-minute warning when a running cycle observes it. |

Warnings are best effort and occur only on cycles the app actually runs. A coarse check interval can make a warning late or miss its intended lead. An operating system can suppress notifications. Neither a reminder nor a scenario notice keeps a sleeping computer awake.

Scenario OS notifications are supported by the desktop app and CLI scheduler. Do not assume an Android notification permission supplies every desktop notification behavior.

## Worked setups

To preserve resources, leave all spending switches off and set reserves to the balances you want retained. If you later enable a scenario or mission fill option, those automatic routes still respect reserves. Manual actions remain your responsibility.

For a cautious ordinary fill rule, enable Auto-Use a Fill for one challenge, keep the default 50% threshold and one-fill cap, and add a suitable fill reserve. At 40% exposure, a readable vote pool that can reach 55% avoids spending.

For mission assistance without currency spending, enable Save Turbos for Missions and Vote for Missions while leaving Use Fills for Missions and Auto-Key off. Review the voting restrictions and ordinary Boost/Turbo settings separately.

## Related pages

[Currency actions](EN-Currency-Actions) · [Missions and rewards](EN-Missions-and-Rewards) · [Scenarios](EN-Scenarios) · [Joining challenges](EN-Joining-Challenges)
