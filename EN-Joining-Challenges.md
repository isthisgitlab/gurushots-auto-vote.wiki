# Joining challenges

[Home](Home) · [Latviski](LV-Joining-Challenges)

Joining submits the first photo to a challenge. Automatic joining therefore needs a usable photo and permission to join. If the challenge requires coins, automatic joining also needs permission to spend them.

This page follows the [version coverage](Home#version-coverage) listed on Home. This independent project is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Keep one voting instance running.

## Join through Discover

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/discover.png)

1. Open **Discover Challenges** below the challenge list.
2. Inspect the challenge’s type, tags, closing time and coin cost.
3. Use **Choose photos** if you want to prepare the first photo.
4. Press **Join**.
5. If the challenge requires coins, review and confirm the coin cost.

Choosing photos does not join the challenge. Free joins proceed without a coin confirmation. Confirmation for a join with coins shows the coin cost and expected remaining balance.

A **Full** challenge has no player place available. **Price unknown** means the app cannot establish a usable coin cost. Fresh joins are refused in both cases. Refresh the list, or inspect the challenge on GuruShots.

A **Recommended by GuruShots** mark indicates that GuruShots supplied suggested photos. Those photos can also be marked in the chooser.

## Prepare an upcoming challenge

Open **Settings → Core → General** and find **Show upcoming challenges starting within**. Its default is 24 hours. Set it to 0 to show only open challenges, or increase it up to 168 hours, then click **Save**. Return to Discover Challenges to prepare photos for a listed upcoming challenge.

You can choose photos for an upcoming challenge. Join remains unavailable until the challenge opens. Automatic joining also waits for the open list.

When the start passes before GuruShots lists the challenge as open, Discover can retain it as “Starting now” for up to ten minutes while checking again. This does not mean a join has succeeded.

A chosen list in Discover belongs to that challenge. Without a list of its own, a row can inherit photos from rules or global defaults. Clearing Discover’s own selection removes that list and restores inheritance.

## Enable automatic joining

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/auto-join.png)

**Auto-Join Challenges** is off by default. When enabled, an automatic cycle discovers open, unjoined challenges before processing joined challenges.

Start narrowly:

1. Open the cog **Settings → Entries → Auto Join**.
2. Enter the challenge filters and desired join timing. Leave **Max Coins Per Challenge** and **Coin Budget Per Cycle** at 0 for free challenges only.
3. Review photo choices under **Entries → Auto-Submit**.
4. Enable **Auto-Join Challenges** and click **Save**.
5. On the main screen, click **Start Auto Vote** and inspect the results.

For one recurring title, use **Settings → Challenge Rules** to assign its joining choices instead of enabling every challenge. Before joining, the app uses matching rules and profiles, then global defaults, for these controls. Separately saved settings for that challenge do not replace those joining controls. Its Discover photo choices and Manual Only choice still apply.

An **auto-join on** badge means the app can join challenges automatically while auto-vote runs and the joining conditions are met. A rule can enable this even when the global switch is off.

On Android, automatic joining runs in the background service while auto-vote is on. **Vote All** in the app is not a substitute for that service’s automatic join pass.

## Decide which challenges qualify

The type and challenge-tag lists normally limit which challenges the app considers joining:

- **Only These Types** includes specified types. Empty means all.
- **Never Join These Types** excludes specified types.
- **Only Challenges Tagged** includes matching GuruShots challenge tags.
- **Never Challenges Tagged** excludes matching challenge tags.

These are challenge tags, not tags on photos. Lists are comma-separated and compared without case differences.

A rule can allow automatic joining even when the type or challenge-tag lists would exclude the challenge. This happens when the matching rules set auto-join to on, or when the selected profile comes from a rule with a title or challenge-tag condition. A profile assigned only by type, photo count or duration does not by itself allow this exception.

This bypass does not remove timing, coin cost, capacity, photo eligibility or Manual Only restrictions. Review broad rules carefully.

## Choose when joining happens

The three timing fields are alternatives, in this order:

1. **Join After Hours From Start**.
2. **Join After % Of Challenge Has Run**.
3. **Join Only Near The End**.

The first positive value wins. They do not combine.

For example, with after-start at 6 hours and percent elapsed at 75, the six-hour condition controls joining. The 75% condition is ignored.

The three fields also inherit as one group. The first applicable source supplying any timing field supplies the group. An explicit zero counts as supplied. A rule setting only percent elapsed to 0 can remove inherited waiting and allow joining as soon as the challenge is seen.

After-start waiting cannot exceed 99% of the known challenge duration. Before-end windows do not use this clamp. For a two-hour challenge, an after-start wait of six hours becomes 118.8 minutes. A six-hour before-end window permits joining after opening if the other conditions pass. Missing required timing data defers joining.

Use percent elapsed for different challenge lengths. At 75%, a 24-hour challenge becomes eligible after 18 hours, while an eight-day challenge becomes eligible after six days.

**Join Early for Missions** can lift timing for supported active missions. Other join restrictions remain.

## Join short challenges immediately

**Join Short Challenges Immediately** is available in version 1.16.2 and later. It is a global switch and is off by default (`false`).

Open **Settings → Entries → Auto Join**, enable **Join Short Challenges Immediately**, and click **Save**. Auto-join must be enabled for the challenge, and automatic voting must be running.

For a challenge lasting less than 24 hours from start to close, the app joins on the first eligible cycle. It ignores the after-start, percentage and before-end timing fields, including values from rules or profiles. No mission is required. For example, a three-hour challenge can join as soon as it appears in the open list and the other conditions pass.

This uses total runtime, not time remaining. Challenges lasting exactly 24 hours or longer, or with unreadable runtime, keep their normal timing. Scope filters, Manual Only, capacity, photo eligibility and coin limits still apply.

## Control coin spending

Automatic joining that spends coins needs both limits above zero:

- **Max Coins Per Challenge** caps one join.
- **Coin Budget Per Cycle** caps the total for that join pass.

Both default to 0. A per-challenge cap of 20 and cycle budget of 40 permit at most 40 coins in that pass, with no single join above 20. They do not reserve coins for later cycles.

The cycle budget is global. A matching rule can change a challenge’s individual cap.

The app selects a usable photo before attempting to spend coins. It rechecks the live challenge and coin cost before unlocking. If the coin cost exceeds the confirmed limit or cannot be read, the app refuses the spend.

A confirmed unlock can still be followed by a failed submission. The app saves the spending record so a later retry can submit without spending coins again. Selecting a photo before spending coins does not guarantee that the join finishes successfully.

## Handle an uncertain coin-spending outcome

A missing usable response does not prove that coins stayed in your account. The app saves a record of the attempted coin spend rather than automatically spending coins again.

Check GuruShots and your balance before using **I wasn't charged**. That action forgets the saved spending record. It does not return spent coins. Removing the record after coins were spent can allow the app to spend coins again.

While the spending record remains saved, retrying the join only attempts photo submission and does not spend coins again. A new attempt to spend coins with an unknown outcome reduces the remaining cycle coin budget like a confirmed spend.

If the app cannot read the spending records, it refuses new coin spending. Restore readable records rather than deleting them to make the join proceed.

Manual Only prevents automatic submission even when a join with coins is waiting for its photo. You can choose a photo and use the manual Join or retry control yourself.

## Retry a join with coins from Discover

Open **Discover Challenges** and find the affected challenge.

1. Check GuruShots and your coin balance before changing the saved spending record.
2. Use **Choose photos** to review the photo, then save with **Use these photos**.
3. Use **Retry submit** when it is offered. With the spending record retained, this retries photo submission without spending coins again.
4. Use **I wasn't charged** only when you established that no coins were taken. Read its warning before confirming that the app should forget the spending record.

For example, if the unlock succeeded but the photo did not enter, keep the spending record and retry submission. Do not forget the record merely to clear an error. That can allow the app to spend coins again.

For a fresh join with coins, the Join confirmation shows the coin cost you authorize. If the live coin cost rises beyond that confirmed cost, the app refuses the spend. Review the new situation rather than repeatedly confirming.

## Related pages

[Photos and submission](EN-Photos-and-Submission) · [Photo and joining settings](EN-Settings-Photos-and-Joining) · [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Missions and rewards](EN-Missions-and-Rewards)
