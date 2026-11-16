# Photo and joining settings

[Home](Home) · [Latviski](LV-Settings-Photos-and-Joining)

Use these settings to control photo choice, submission and entry into new challenges. Defaults follow the [version covered by this guide](Home#version-coverage).

The project is independent and is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Open the photo and joining controls

Open the cog **Settings → Entries**. Choose the **Auto-Submit** group for photo selection and submission, or **Auto Join** for joining. Change the controls below and click **Save**. For a single joined challenge, use its own settings. Click **Start Auto Vote** on the main screen when you want automatic cycles to run.

## Scope, values and inheritance

Unless marked global, every setting below supports a global default and per-challenge values through rules, profiles or challenge settings. For a joined challenge, active scenario-phase settings have highest priority, followed by its own settings, matching rules/profile values and global and built-in defaults.

Before joining, the Auto-Join switch, type/tag filters, timing fields and coin cap use matching rules/profiles, then global defaults. To control joining for a particular title, use **Challenge Rules** or **Profiles**; the settings saved for a challenge you have not joined do not replace those joining controls. Discover’s own Chosen Photos controls and Manual Only still apply. Example: use a title rule to join that title at 75% elapsed.

A scenario’s photo list does not choose the first photo before joining. Discover’s own list, applicable rules and global defaults serve that purpose.

Turn switches on or off. Remove unwanted time rows to stop those triggers. A challenge-specific empty choice can suppress an inherited preference. Clearing the photo selection in Discover instead restores the inherited list.

Open **Settings → Core → General** to choose how many hours ahead Discover shows challenges that have not started yet.

## Submission switches and timing

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/auto-submit.png)

| Setting | Default and allowed values | Purpose and example |
|---|---|---|
| Auto-Submit Missing Entries | Off; switch | Enables ordinary scheduled submission into empty slots. Turn it on for a challenge where you want later entries added automatically. |
| Auto-Submit Schedule | Image 2: 0 hours 30 minutes; Image 3: 0 hours 20 minutes; Image 4: 0 hours 10 minutes. Each row permits up to 720 hours, with minutes 0–59 and a total no greater than 720 hours. | Enter how long before close the app should have at least that many photos. Set both fields to zero to remove that row's own trigger. For example, Image 3 at 0 hours 20 minutes requests at least three entries in the final 20 minutes. |
| Auto-Submit Clock Times | No times; up to six different daily times, 00:00–23:59. | Use **Add time** for each clock time, for example 07:00 and 19:00. These use the app timezone. Removing all rows stops clock triggers. |
| Auto-Submit Clock Window (minutes) | 60; whole-number 5–720 minutes | Length of each clock-time window. At 07:00 with 60, ordinary cycles during that window can add photos. Needs Auto-Submit and at least one clock time. |
| Emergency Submit | 0 hours and 5 minutes; whole hours and minutes, with minutes 0–59. No displayed upper hours limit. | Uses the final interval before close for emergency submission and late Boost/Turbo overrides. Choose 0 hours and 0 minutes to disable both. For example, 0 hours and 5 minutes means the final five minutes. |

Add each clock time as its own row. Do not add 07:00 twice; duplicate times are refused. For a morning and evening window, add one row for 07:00 and another for 19:00.

Setting a photo's schedule to 0 hours and 0 minutes removes that row's own trigger. A later row can still request enough entries to include that photo slot. Clock windows and Emergency Submit can also request photos.

Ordinary submission adds at most one photo per cycle. Clock-time windows aim for the challenge’s maximum entry count. Relative and clock triggers complement each other: whichever currently requests more entries wins.

The default relative schedule shifts for smaller challenges. With two allowed entries, the second uses the final 10-minute threshold. With three, entries two and three use the final two thresholds. An overdue target is caught up one photo per cycle.

An empty relative schedule does not disable clock windows or Emergency Submit. Turning Auto-Submit off does not disable manual buttons, explicit scenario submissions, fresh-photo Boost/Turbo routes or Emergency Submit.

Keep **Emergency Submit** no longer than **Last Minute Threshold** for faster checks throughout the emergency window. For example, 0 hours and 5 minutes fits inside a 10-minute final period. A closed app cannot act at the deadline.

## Photo tags and fallback

Open **Settings → Entries → Auto-Submit**, or the challenge's own settings. Type tags in the named field, separated by commas. Change the fallback switch if needed and click **Save**.

| Setting | Default and allowed values | Purpose and example |
|---|---|---|
| Must Include Tags | Empty; up to 50 tags, each 1–50 characters | Hard photo filter requiring all tags. Use `bird` and `water` when both subjects must be represented by the photo’s tags. |
| Should Include Tags | Empty; same list limits | Preference rather than requirement. Add `sunset` when it is desirable but should not exclude other photos. |
| Submit Even Without a Tag Match | On; switch | Allows fallback when nothing satisfies the required tag filter. Turn off to leave a slot empty instead. Emergency submission can still override hard filters. |
| Ignore These Words in Challenge Titles | The complete list below; same tag-list limits | Removes non-subject qualifiers before theme interpretation. Remove a word if it is the actual subject. |

The full default ignored-word list is:

`epic`, `dramatic`, `captivating`, `fascinating`, `powerful`, `beautiful`, `amazing`, `stunning`, `incredible`, `breathtaking`, `gorgeous`, `glorious`, `spectacular`, `magical`, `majestic`, `striking`, `wonderful`, `awesome`, `lovely`, `perfect`, `ultimate`, `extreme`, `favorite`, `favourite`, `melodic`, `little`, `creative`, `creatively`.

For “Epic Lighthouses,” ignoring `epic` keeps the subject search focused on lighthouses. Do not add a real subject merely because it sometimes acts as an adjective.

Rule-provided must/should tags can be merged into the effective lists. These settings refer to photo tags. Auto-join challenge-tag settings below refer to the challenge itself.

## Chosen photos and subject protection

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/chosen-photos.png)

| Setting | Default and allowed values | Purpose and example |
|---|---|---|
| Chosen Photos | No photos selected; up to 20 different photos. | Click **Choose photos**, select the intended library photos and confirm the selection, then save the settings. For example, prepare landscape photos for a landscape challenge. Availability still matters. |
| Submit Only Chosen Photos | Off; switch | With a chosen list in effect, ordinary automatic joins/submissions use only usable chosen photos. Enable it to prevent normal automatic replacement by an unrelated library pick. |
| Use Chosen Photos in the order I picked them | Off; switch | Uses the first usable chosen photo in saved order instead of ranking the chosen photos against each other. Useful when entry order is part of your plan. Does nothing without a list. |
| Protect uncertain auto-submitted photos | On; switch | Can skip some automatic Boost or Turbo uses on automatically submitted photos that may not fit the challenge theme. Leave on if you want this protection. The exceptions below still apply. |

Chosen photos must still meet the challenge's entry requirements. **Submit Even Without a Tag Match** must be on before the app can use a photo without all required tags. With **Submit Only Chosen Photos** on, it checks only your chosen list for photos matching every required tag. Otherwise, it also checks the other photos being considered for submission. If a photo outside your chosen list matches every required tag, the app will not relax those requirements for a chosen photo that does not match.

With chosen-only mode off, the app removes entered photos only from the challenge's own Chosen Photos list. When that list becomes empty, the app removes it and inheritance can resume. Inherited lists remain unchanged. With chosen-only mode on, the list stays and entered photos are skipped. A list does not reserve one photo for several challenges.

**Submit Only Chosen Photos** limits selection only when an effective chosen list exists. Manual joining, the photo-add buttons, Emergency Submit and manual suggestions can use other photos. A submission retry for a join with a saved record of coin spending can also use other photos. **Manual Only** still prevents automatic recovery submission. Automatic swaps and scenario actions selecting the best available photo respect chosen-only selection; a scenario that explicitly names a remembered photo uses that photo directly. Read the photo guide before relying on chosen-only mode to keep slots empty.

This protection concerns whether the photo appears to show the challenge subject. An image check that gives no answer does not confirm a match: the app can also compare the meaning of the words describing the photo and its subject tags with the challenge theme. It can therefore still treat a photo as possibly off-topic when the image check is unavailable, including in a lite build. Photos you chose yourself or submitted manually are exempt. If a submission itself has no confirmed result, check the challenge before trying again; this setting does not tell you whether it succeeded.

For Boost, this protection does not block a photo pinned for Boost, a photo selected when Turbo stops reserving it, a Boost with its own active expiry countdown or an action inside the challenge's Emergency Submit window. For Turbo, it does not block a photo pinned for Turbo or an action inside that emergency window. These exceptions do not guarantee an action.

## Automatic joining and scope filters

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/auto-join.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/discover.png)

| Setting | Default and allowed values | Purpose and example |
|---|---|---|
| Auto-Join Challenges | Off; switch | Discovers and joins qualifying open challenges during automatic cycles. Enable for a narrow rule before using a broad global default. |
| Join Short Challenges Immediately | Off (`false`); global switch; version 1.16.2 and later | `autoJoinShortChallengesImmediately`: joins challenges lasting less than 24 hours on the first eligible cycle, ignoring join timing without needing a mission. Uses total runtime, not time remaining. Exactly 24 hours, longer or unreadable runtime keeps normal timing. Auto-join enablement, scope, Manual Only, capacity, photo eligibility and coin limits still apply. |
| Only These Types | Blank; comma-separated type names | Empty means all types. `flash,exhibition` limits the ordinary include set to those types. |
| Never Join These Types | Blank; comma-separated type names | Removes types from ordinary scope. `flash` excludes Flash without requiring an include list. |
| Only Challenges Tagged | Blank; comma-separated challenge tags | Includes challenges with a matching challenge tag. For example, use the tag shown on a desired exhibition. Empty imposes no tag requirement. |
| Never Challenges Tagged | Blank; comma-separated challenge tags | Excludes matching challenge tags. Use a tag shown on a challenge class you do not want. Empty excludes none. |

Enter the actual challenge types or tags in the named text fields, separated by commas. Letter case and surrounding spaces do not affect matching. These fields have no displayed character limit. Click **Save**.

A deliberate rule opt-in can bypass both include and exclude type/tag lists. A profile assigned only through type/photo-count/duration conditions does not provide that bypass merely by being selected. Timing, coin and eligibility checks still apply.

Manual Only prevents automatic joining. Auto-join cannot run on upcoming challenges before they open.

## Join timing

Open **Settings → Entries → Auto Join**. Use whole hours and minutes for the two duration controls and a whole percentage for elapsed time. Click **Save**.

| Setting | Default and allowed values | Purpose and example |
|---|---|---|
| Join After Hours From Start | 0 hours and 0 minutes; up to 720 hours, minutes 0–59, total no more than 720 hours. | Enter the wait after opening, for example 6 hours and 0 minutes. Both fields at zero remove this condition. |
| Join After % Of Challenge Has Run | 0; 0–99% | Waits for that share of the challenge. `75` means the last quarter. `0` disables this condition. |
| Join Only Near The End | 0 hours and 0 minutes; up to 720 hours, minutes 0–59, total no more than 720 hours. | Enter the interval before close, for example 2 hours and 30 minutes. Both fields at zero remove this condition. |

The global **Join Short Challenges Immediately** switch overrides these three timing fields for challenges lasting less than 24 hours. Other join conditions and spending limits still apply. See [Joining challenges](EN-Joining-Challenges#join-short-challenges-immediately).

Only the first positive condition applies: after-start, then percent elapsed, then before-end. All-zero timing means join as soon as otherwise eligible.

The app takes all three timing values from the same settings source. An explicit zero in a higher-priority rule can remove a waiting period from lower-priority settings. After-start waiting cannot exceed 99% of the known challenge duration. Before-end windows do not use this clamp. For a two-hour challenge, an after-start wait of six hours becomes 118.8 minutes. A six-hour before-end window permits joining after opening if the other conditions pass. Missing required timing data defers joining.

For mixed challenge lengths, 75% is often easier to reason about than a fixed after-start delay. This is a timing example, not a guarantee that capacity or eligible photos remain.

## Coin caps and upcoming discovery

| Setting | Default and allowed values | Scope, purpose and example |
|---|---|---|
| Max Coins Per Challenge | 0; whole-number 0–1,000,000 coins | Per challenge. `0` permits free joins only. `20` permits joining a challenge costing up to 20 coins, subject to the cycle budget and balance. |
| Coin Budget Per Cycle | 0; whole-number 0–1,000,000 coins | Global. `0` disables automatic joins that spend coins. `40` caps one join pass at 40 coins. |
| Show upcoming challenges starting within | 24; whole hours 0–168; app-wide. | Open **Settings → Core → General**. Choose, for example, 48 to show challenges starting within two days. Zero shows only open challenges. Save, then open Discover. |

Automatic joining that spends coins needs both coin caps above zero. A cycle budget is not a lifetime spending limit. Manual confirmed joins use their own confirmation ceiling rather than these automatic caps.

Before a fresh join with coins, the app chooses a photo and rechecks the coin cost. The app records an attempt to spend coins when the outcome is unknown. It reduces the remaining cycle budget as for a confirmed spend.

In Discover, **Retry submit** retries the photo without spending coins again while the saved spending record remains. Use **I wasn't charged** only after checking GuruShots and confirming that no coins were spent. Removing the record can allow another coin spend. If the app cannot read the spending records, it prevents new automatic coin spending.

## Two practical setups

For selected photos only, choose the photos, enable chosen-only and saved order, then enable ordinary Auto-Submit. Set Emergency Submit to 0 if remaining slots must stay empty. Manual actions can still choose differently.

For free late joins, enable Auto-Join, use percent elapsed 75, leave the other join timings at 0 and leave both coin caps at 0. Check any matching rules: an earlier timing group or explicit auto-join opt-in can change the outcome.

## Related pages

[Photos and submission](EN-Photos-and-Submission) · [Joining challenges](EN-Joining-Challenges) · [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Scenarios](EN-Scenarios)
