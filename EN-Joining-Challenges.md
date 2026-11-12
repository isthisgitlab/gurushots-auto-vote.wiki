# Joining challenges

[Home](Home) · [Latviski](LV-Joining-Challenges)

Joining submits the first photo to a challenge. Automatic joining therefore needs a usable photo as well as permission to join and, for paid challenges, permission to spend coins.

This page covers **1.15.8-beta.0**. Stable **1.15.7** can differ. This independent project is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Keep one voting instance running.

## Join through Discover

1. Open **Discover** below the challenge list.
2. Inspect the challenge’s type, tags, closing time and price.
3. Use **Choose photos** if you want to prepare the first photo.
4. Press **Join**.
5. For a paid challenge, review and confirm the coin cost.

Choosing photos does not join the challenge. Free joins proceed without a coin confirmation. A paid confirmation shows the cost and expected remaining balance.

A **Full** challenge has no player place available. **Price unknown** means the app cannot establish a usable price. Fresh joins are refused in both cases. Refresh the list, or inspect the challenge on GuruShots.

A **Recommended by GuruShots** mark indicates that GuruShots supplied suggested photos. Those photos can also be marked in the chooser.

## Prepare an upcoming challenge

Discover includes challenges starting within **Upcoming Challenges**, normally 24 hours. Set it to 0 to show open challenges only, or increase it up to 168 hours.

You can choose photos for an upcoming challenge. Join remains unavailable until the challenge opens. Automatic joining also waits for the open list.

When the start passes before GuruShots lists the challenge as open, Discover can retain it as “Starting now” for up to ten minutes while checking again. This does not mean a join has succeeded.

A chosen list in Discover belongs to that challenge. Without a list of its own, a row can inherit photos from rules or global defaults. Clearing Discover’s own selection removes that list and restores inheritance.

## Enable automatic joining

**Auto-Join Challenges** is off by default. When enabled, an automatic cycle discovers open, unjoined challenges before processing joined challenges.

Start narrowly:

1. Choose the challenge types or create a specific challenge rule.
2. Set the desired join timing.
3. Leave both coin limits at 0 for free challenges only.
4. Review the photo settings and enable Auto-Join.
5. Start auto-vote and inspect the join results.

An **auto-join on** badge indicates that joining is armed while auto-vote runs. A rule can arm it even when the global switch is off.

On Android, automatic joining runs in the background service while auto-vote is on. **Vote All** in the app is not a substitute for that service’s automatic join pass.

## Decide which challenges qualify

The type and challenge-tag lists normally narrow the candidates:

- **Only These Types** includes specified types. Empty means all.
- **Never Join These Types** excludes specified types.
- **Only Challenges Tagged** includes matching GuruShots challenge tags.
- **Never Challenges Tagged** excludes matching challenge tags.

These are challenge tags, not tags on photos. Lists are comma-separated and compared without case differences.

A deliberate rule opt-in can bypass both include and exclude type/tag lists. This happens when resolved rule values enable auto-join, or when the selected profile comes from a rule with a title or challenge-tag condition. A profile assigned only by type, photo count or duration does not, by that association alone, provide this bypass.

This bypass does not remove timing, price, capacity, photo eligibility or Manual Only restrictions. Review broad rules carefully.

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

## Control coin spending

Paid automatic joining needs both limits above zero:

- **Max Coins Per Challenge** caps one join.
- **Coin Budget Per Cycle** caps the total for that join pass.

Both default to 0. A per-challenge cap of 20 and cycle budget of 40 permit at most 40 coins in that pass, with no single join above 20. They do not reserve coins for later cycles.

The cycle budget is global. A matching rule can change a challenge’s individual cap.

The app selects a usable photo before a fresh charge. It rechecks the live challenge and price before unlocking. A price above the confirmed limit or an unreadable price refuses the spend.

A confirmed unlock can still be followed by a failed submission. The app saves that payment state so a later retry can submit without paying again. Do not interpret photo-selection-before-payment as a guarantee that every charged join finishes successfully.

## Handle uncertain payments

A missing usable response does not prove that coins stayed in your account. The app keeps an uncertain payment claim rather than automatically charging again.

Check GuruShots and your balance before using **I wasn’t charged**. That action forgets the local claim. It does not refund coins. Removing a claim after an actual charge can allow another charge.

While the payment claim remains saved, retrying the join only attempts photo submission and does not pay again. A new uncertain payment reduces the remaining cycle coin budget like a confirmed payment.

If payment state cannot be read, fresh spending is refused. Restore readable state rather than deleting records to make the join proceed.

Manual Only prevents automatic submission even for a paid join awaiting its photo. You can choose a photo and use the manual Join or retry control yourself.

## CLI actions

Replace the placeholders with IDs from your own listing. Do not type the angle brackets.

```text
gurucli discover
gurucli list-photos --challenge=<id> --suggest
gurucli join <id>
gurucli join <id> --yes --max-coins=20
gurucli forget-payment <id>
```

`discover` and `list-photos` read information. `join` can submit a photo and spend coins. `--yes --max-coins=20` authorizes a paid join only within that ceiling. `forget-payment` removes payment memory and requires the checks described above.

## Related pages

[Photos and submission](EN-Photos-and-Submission) · [Photo and joining settings](EN-Settings-Photos-and-Joining) · [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Missions and rewards](EN-Missions-and-Rewards)
