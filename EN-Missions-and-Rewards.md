# Missions and rewards

[Home](Home) · [Latviski](LV-Missions-and-Rewards)

Mission options adjust existing automation to help with an active mission. They do not complete every mission type, guarantee progress or make spending free.

This page follows the [version coverage](Home#version-coverage) listed on Home. The project is independent and is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Choose mission assistance

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/missions.png)

Open the cog **Settings → Application Settings** and find **Missions**. The five switches apply to the whole app and are off by default. Turn on only the assistance you want and click **Save**. On the main screen, click **Start Auto Vote** if stopped. During automatic cycles the app checks supported missions and their remaining requirements.

Supported assistance covers joining challenges, winning Turbo, using fills, using Boost and voting on photos. The all-star mission is not automated.

A mission mentioning a reward is not necessarily a spending mission. For example, “Join 3 challenges and get 2 fills” is a join mission.

## Save Turbos for Missions

Open **Settings → Application Settings → Missions**. Turn on **Save Turbos for Missions** and click **Save**. It delays starting an available Turbo game so a later Win Turbo mission has an earning opportunity left.

The app releases that hold when a Win Turbo mission is active, or one hour before the challenge’s configured Turbo application time. A game already in progress finishes without this wait.

Open **Settings → Core → Turbo**, enable **Auto-Earn Turbo** and click **Save**. Earning and applying are separate: **Auto-Apply Turbo** still controls ordinary application. For a 20:00 close and **Turbo Apply Time** of 2 hours, a saved game can start from 17:00 even without a mission. A mission can release it earlier.

Use this when ordinary early earning leaves no Turbo available for the next mission. The app must keep running and checking regularly. Delaying earning cannot guarantee that a suitable mission will appear.

## Join Early for Missions

**Join Early for Missions** lets an active mission bring joining forward instead of waiting for your usual joining time.

1. Open the cog button **Settings**. Select **Entries**, then find **Auto Join**. Enable **Auto-Join Challenges** for the challenges you want the app to join. Check the challenge filters and coin limits.
2. Select **Application Settings** and find **Missions**. Enable **Join Early for Missions**.
3. Click **Save**. On the main screen, click **Start Auto Vote** if automatic voting is stopped.

For example, you normally join after 75% of a challenge has passed. Your current mission still needs two challenge joins. If at least two suitable open challenges are available, the app can join them earlier to help finish that mission. If too few suitable challenges remain, it keeps your usual joining time. Challenge filters and coin limits still apply.

The same option can bring joining forward for a mission to win Turbo. The app first counts usable Turbo opportunities in challenges you have already joined, then joins only the extra challenges needed. This count can include Turbo games still waiting for their timers. A game that opens before the mission and challenge end can reduce the extra joins needed. Enable **Auto-Earn Turbo** under **Core → Turbo** if you want the app to play those Turbo opportunities automatically. Joining early does not guarantee a Turbo win or mission completion.

## Use Fills for Missions

Open **Settings → Core → Keys, Swaps & Fills** and set **Keep At Least (Fills)** before allowing mission spending. Then open **Application Settings → Missions**, enable **Use Fills for Missions** and click **Save**. It spends actual fill currency while a supported Use Fill mission needs progress.

It acts on challenges below 100% exposure, at most once per challenge per cycle. It runs before voting because voting may raise exposure and remove the opportunity to spend a fill.

The global fill reserve applies. Mission fills have their own mission count. They are not limited by **Max Auto Fills In This Challenge**, which belongs to the ordinary low-exposure fill rule.

Spending stops when the mission requirement is met or a confirmed fill fails to advance mission progress. A missing response can mean the fill was spent, so the app retains the relevant count rather than treating it as a free retry.

Use this only if completing the mission is worth spending fills. To retain five fills, set the fill reserve to 5. At a balance of five, automatic mission fills stop.

## Use Boosts for Missions

Open **Settings → Application Settings → Missions**, enable **Use Boosts for Missions** and click **Save**. It can apply an already available Boost before its usual time. For example, a Boost otherwise due at 19:45 can be used earlier while an active mission needs it.

It uses a free or already key-unlocked Boost. It does not spend a key to unlock one. Automatic key spending is a separate setting.

Under **Settings → Core → Boost**, enable **Auto-Apply Boost**. For the Boost type you want to use, set **Boost Time** or **Key-Unlocked Boost Time** to more than zero in total. If its hours and minutes are both zero, the app will not use that type of Boost for the mission. Fresh-photo selection and waiting still apply.

This option changes timing. It does not remove target conflicts or guarantee that the desired photo is available.

## Vote for Missions

Open **Settings → Application Settings → Missions**, enable **Vote for Missions** and click **Save**. It shares remaining mission votes across suitable challenges, rounding the share up. It can vote without waiting for the normal exposure trigger.

Mission voting stops at 100% exposure. It can therefore exceed a lower Final Window Exposure target. It skips challenges already handled by normal voting and those already at 100%.

Only Boost, Vote Only in Last Minute, Voting Pause and Scheduled Voting Only still restrict this assistance. Flash challenges are not handled through this extra mission-vote route. Their ordinary voting to 100% can advance a Flash voting mission.

A single-challenge **Run** does not perform mission voting. On the main screen, use **Start Auto Vote** for whole-account automatic cycles.

For example, with 11 votes remaining and three eligible challenges, the share rounds up to four each. Actual progress can exceed the required count because normal voting and rounded shares also count.

## Claim completed rewards

**Auto-Claim Prizes** is separate from mission assistance. It is off by default and claims available resources from finished challenges and prizes from completed missions.

With auto-vote running, it checks at most once an hour. Turning it on does not make every cycle issue another claim. Claiming requires an available reward and server confirmation.

To use it:

1. Open the cog **Settings → Application Settings**, find **Rewards** and enable **Auto-Claim Prizes**.
2. Click **Save**, then **Start Auto Vote** on the main screen if stopped.
3. After a claim check, review the result or open **Logs**. Review logs for private account information before sharing them.

This option does not automate a daily bonus or an unsupported mission. A completed mission can be claimed even if the app did not help complete it.

## Combine assistance deliberately

For a Turbo mission, enable Save Turbos for Missions and Auto-Earn Turbo first. Add Join Early for Missions only if you also want qualifying challenges joined early.

For a fill mission, set your reserve before enabling Use Fills for Missions. Ordinary Auto-Use a Fill remains a separate decision: it avoids spending when voting can recover enough exposure.

On Android, mission fills use the background service while auto-vote is on. Keep the required background and notification permissions enabled. A sleeping computer or a closed browser tab does not keep desktop or browser automation running.

## Related pages

[Currency actions](EN-Currency-Actions) · [Currency, mission and notification settings](EN-Settings-Currency-Missions-and-Notifications) · [Joining challenges](EN-Joining-Challenges) · [Turbo](EN-Turbo) · [Voting and timing](EN-Voting-and-Timing)
