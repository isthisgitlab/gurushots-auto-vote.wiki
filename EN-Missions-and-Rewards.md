# Missions and rewards

[Home](Home) · [Latviski](LV-Missions-and-Rewards)

Mission options adjust existing automation to help with an active mission. They do not complete every mission type, guarantee progress or make spending free.

This page covers **1.15.8-beta.0**. Stable **1.15.7** can differ. The project is independent and is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Choose mission assistance

The five mission settings are global and off by default. While mission assistance is enabled, missions are read once per cycle. The app recognizes supported missions from their wording and tracks the remaining requirement.

Supported assistance covers joining challenges, winning Turbo, using fills, using Boost and voting on photos. The all-star mission is not automated.

A mission mentioning a reward is not necessarily a spending mission. For example, “Join 3 challenges and get 2 fills” is a join mission.

## Save Turbos for Missions

`missionSaveTurbos` delays earning an available Turbo so a later Win Turbo mission has something left to earn.

The app releases that hold when a Win Turbo mission is active, or one hour before the challenge’s configured Turbo application time. A game already in progress finishes without this wait.

This needs **Auto-Earn Turbo** (`autoTurbo`). Earning Turbo and applying a won Turbo are separate actions. **Auto-Apply Turbo** (`useTurbo`) still controls ordinary application.

Use this when ordinary early earning leaves no Turbo available for the next mission. The app must keep running and checking regularly. Delaying earning cannot guarantee that a suitable mission will appear.

## Join Early for Missions

`missionJoinEarly` can remove auto-join’s timing wait during Join or Win Turbo missions.

For a join mission, early joining happens only when enough eligible open challenges remain to complete the requirement. Otherwise joining follows its ordinary timing.

For a Turbo mission, the app considers Turbo opportunities already waiting in joined challenges, including timed ones. It joins only as many additional challenges as needed and prefers those closing soonest.

Auto-join must be enabled for the candidate. Type, tag and coin rules still apply, including any deliberate rule opt-in. This option does not authorize a paid join beyond your caps.

Example: you need two more Turbo wins and already have one usable waiting opportunity. The mission can justify one additional early join, rather than joining every open challenge.

## Use Fills for Missions

`missionUseFills` spends actual fill currency while a Use Fill mission needs progress.

It acts on challenges below 100% exposure, at most once per challenge per cycle. It runs before voting because voting may raise exposure and remove the opportunity to spend a fill.

The global fill reserve applies. Mission fills have their own mission count. They are not limited by **Max Auto Fills In This Challenge**, which belongs to the ordinary low-exposure fill rule.

Spending stops when the mission requirement is met or a confirmed fill fails to advance mission progress. A missing response can mean the fill was spent, so the app retains the relevant count rather than treating it as a free retry.

Use this only if completing the mission is worth spending fills. To retain five fills, set the fill reserve to 5. At a balance of five, automatic mission fills stop.

## Use Boosts for Missions

`missionUseBoosts` can apply an already available Boost before its usual application time.

It uses a free or already key-unlocked Boost. It does not spend a key to unlock one. Automatic key spending is a separate setting.

**Auto-Apply Boost** must be enabled. A zero ordinary Boost time or key-unlocked Boost time disables the corresponding mission route. Fresh-photo submission and waiting still matter when that target mode is selected.

This option changes timing. It does not remove target conflicts or guarantee that the desired photo is available.

## Vote for Missions

`missionVote` shares remaining mission votes across challenges, rounded up. It can vote without waiting for the normal exposure trigger.

Mission voting stops at 100% exposure. It can therefore exceed a lower Final Window Exposure target. It skips challenges already handled by normal voting and those already at 100%.

Only Boost, Vote Only in Last Minute, Voting Pause and Scheduled Voting Only still restrict this assistance. Flash challenges are not handled through this extra mission-vote route. Their ordinary voting to 100% can advance a Flash voting mission.

A single-challenge **Run** or `run --challenge=<id>` does not perform mission voting. Use the normal whole-account cycle for this assistance.

For example, with 11 votes remaining and three eligible challenges, the share rounds up to four each. Actual progress can exceed the required count because normal voting and rounded shares also count.

## Claim completed rewards

**Auto-Claim Prizes** (`autoClaimPrizes`) is separate from mission assistance. It defaults to off and claims available resources from finished challenges and prizes from completed missions.

With auto-vote running, it checks at most once an hour. Turning it on does not make every cycle issue another claim. Claiming requires an available reward and server confirmation.

To use it:

1. Open settings and enable Auto-Claim Prizes.
2. Start auto-vote.
3. Review claim status or logs after a claim check.

This option does not automate a daily bonus or an unsupported mission. A completed mission can be claimed even if the app did not help complete it.

## Combine assistance deliberately

For a Turbo mission, enable Save Turbos for Missions and Auto-Earn Turbo first. Add Join Early for Missions only if you also want qualifying challenges joined early.

For a fill mission, set your reserve before enabling Use Fills for Missions. Ordinary Auto-Use a Fill remains a separate decision: it avoids spending when voting can recover enough exposure.

On Android, mission fills use the background service while auto-vote is on. Keep the required background and notification permissions enabled. A sleeping computer or a closed browser tab does not keep desktop or browser automation running.

## Related pages

[Currency actions](EN-Currency-Actions) · [Currency, mission and notification settings](EN-Settings-Currency-Missions-and-Notifications) · [Joining challenges](EN-Joining-Challenges) · [Turbo](EN-Turbo) · [Voting and timing](EN-Voting-and-Timing)
