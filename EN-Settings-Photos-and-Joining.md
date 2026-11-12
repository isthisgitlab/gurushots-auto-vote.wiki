# Photo and joining settings

[Home](Home) · [Latviski](LV-Settings-Photos-and-Joining)

Use these settings to control photo choice, submission and entry into new challenges. Defaults describe **1.15.8-beta.0**, not a promise about stable **1.15.7**.

The project is independent and is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Scope, values and inheritance

Unless marked global, every setting below supports a global default and per-challenge values through rules, profiles or challenge settings. For a joined challenge, active scenario-phase settings have highest priority, followed by its own settings, matching rules/profile values and global/schema defaults.

Before joining, the Auto-Join switch, type/tag filters, timing fields and coin cap use matching rules/profiles, then global defaults. Direct overrides saved for the candidate’s ID do not control those fields during joining. Discover’s own Chosen Photos controls and Manual Only still apply. Example: use a title rule to join that title at 75% elapsed.

A scenario’s photo list does not choose the first photo before joining. Discover’s own list, applicable rules and global defaults serve that purpose.

Boolean settings accept on/off (`true`/`false`). Empty lists remove the corresponding preference or trigger. In a saved higher layer, an explicit empty value can suppress inheritance, but clearing Discover’s own photo chooser removes its list and restores inheritance.

The complete schema has 107 keys: 103 grouped settings and four ungrouped internal values. This page covers the photo and joining families and the global upcoming-discovery window.

## Submission switches and timing

| UI label and key | Default and allowed values | Purpose and example |
|---|---|---|
| Auto-Submit Missing Entries — `autoSubmit` | Off; boolean | Enables ordinary scheduled submission into empty slots. Turn it on for a challenge where you want later entries added automatically. |
| Auto-Submit Schedule — `autoSubmitSchedule` | Two entries at 1,800 seconds left; three at 1,200; four at 600. Up to three rows, unique whole-number counts 2–4, each offset a whole number 0–2,592,000 seconds (30 days). | Each row means “have at least this many entries when this much time or less remains.” An empty list disables relative triggers. A zero-second row is at close, so it should not be relied on to submit before closing. |
| Auto-Submit Clock Times — `autoSubmitTime` | Empty; up to six `HH:MM` times | Daily windows in the app timezone. For example, 07:00 requests submissions during the morning window as well as any relative schedule. |
| Auto-Submit Clock Window (minutes) — `autoSubmitWindowMinutes` | 60; whole-number 5–720 minutes | Length of each clock-time window. At 07:00 with 60, ordinary cycles during that window can add photos. Needs Auto-Submit and at least one clock time. |
| Emergency Submit — `emergencySubmit` | 300 seconds; any finite nonnegative number of seconds. No fixed schema maximum. | Final window for emergency submission and late Boost/Turbo overrides. `0` disables both. For example, 300 means the final five minutes. |

The default clock list is empty. It accepts up to six unique times from `00:00` to `23:59`, written as `HH:MM`. Duplicate times are invalid. For example, `["07:00","19:00"]` is valid, but `["07:00","07:00"]` is invalid. An empty list disables clock triggers.

In the app’s schedule editor, setting a photo’s time to 0 hours and 0 minutes removes that photo’s relative schedule row. Use this to leave that later entry unscheduled. This differs from a raw zero-second row supplied through the CLI: that row points to challenge close and cannot be relied on for a submission before closing. Other clock windows and Emergency Submit can still request photos.

Ordinary submission adds at most one photo per cycle. Clock-time windows aim for the challenge’s maximum entry count. Relative and clock triggers complement each other: whichever currently requests more entries wins.

The default relative schedule shifts for smaller challenges. With two allowed entries, the second uses the final 600-second threshold. With three, entries two and three use the final two thresholds. An overdue target is caught up one photo per cycle.

An empty relative schedule does not disable clock windows or Emergency Submit. Turning Auto-Submit off does not disable manual buttons, explicit scenario submissions, fresh-photo Boost/Turbo routes or Emergency Submit.

Keep the emergency duration no longer than the Last Minute window if you want its faster checking throughout. Last Minute is entered in minutes, while `emergencySubmit` stores seconds. A closed app cannot act at the deadline.

## Photo tags and fallback

| UI label and key | Default and allowed values | Purpose and example |
|---|---|---|
| Must Include Tags — `mustIncludeTags` | Empty; up to 50 nonblank strings, each 1–50 characters | Hard photo filter requiring all tags. Use `bird` and `water` when both subjects must be represented by the photo’s tags. |
| Should Include Tags — `shouldIncludeTags` | Empty; same list limits | Preference rather than requirement. Add `sunset` when it is desirable but should not exclude other candidates. |
| Submit Even Without a Tag Match — `submitWithoutTagMatch` | On; boolean | Allows fallback when nothing satisfies the required tag filter. Turn off to leave a slot empty instead. Emergency submission can still override hard filters. |
| Ignore These Words in Challenge Titles — `ignoreTitleWords` | The complete list below; same tag-list limits | Removes non-subject qualifiers before theme interpretation. Remove a word if it is the actual subject. |

The full default ignored-word list is:

`epic`, `dramatic`, `captivating`, `fascinating`, `powerful`, `beautiful`, `amazing`, `stunning`, `incredible`, `breathtaking`, `gorgeous`, `glorious`, `spectacular`, `magical`, `majestic`, `striking`, `wonderful`, `awesome`, `lovely`, `perfect`, `ultimate`, `extreme`, `favorite`, `favourite`, `melodic`, `little`, `creative`, `creatively`.

For “Epic Lighthouses,” ignoring `epic` keeps the subject search focused on lighthouses. Do not add a real subject merely because it sometimes acts as an adjective.

Rule-provided must/should tags can be merged into the effective lists. These settings refer to photo tags. Auto-join challenge-tag settings below refer to the challenge itself.

## Chosen photos and subject protection

| UI label and key | Default and allowed values | Purpose and example |
|---|---|---|
| Chosen Photos — `chosenPhotos` | Empty; up to 20 unique IDs. Each ID is 1–64 letters, digits, `_` or `-`. | Gives your selected photos priority. Use the chooser instead of inventing IDs. A landscape list can feed recurring landscape challenges, subject to availability. |
| Submit Only Chosen Photos — `chosenPhotosOnly` | Off; boolean | With a chosen list in effect, ordinary automatic joins/submissions use only usable chosen photos. Enable it to prevent normal automatic replacement by an unrelated library pick. |
| Use Chosen Photos in the order I picked them — `chosenPhotosInOrder` | Off; boolean | Uses the first usable chosen photo in saved order instead of ranking the chosen block. Useful when entry order is part of your plan. Does nothing without a list. |
| Protect uncertain auto-submitted photos — `protectUncertainAutoSubmits` | On; boolean | Restricts some automatic Boost/Turbo uses on submitted photos lacking subject evidence. Keep on when you want ordinary automation to avoid committing those powers to uncertain subjects. |

Chosen photos must still meet eligibility requirements. This fallback requires Submit Even Without a Tag Match. With chosen-only mode on, the app evaluates hard-tag fallback within the chosen list. Otherwise, it evaluates the whole candidate pool. A matching unchosen candidate can therefore prevent relaxing the hard tags for an unmatched chosen photo.

With chosen-only mode off, the app removes entered IDs only from the challenge’s own Chosen Photos list. When that list becomes empty, the app removes it and inheritance can resume. Inherited lists remain unchanged. With chosen-only mode on, the list stays and entered photos are skipped. A list does not reserve one photo for several challenges.

Manual Join, +1/+N, Emergency Submit, some manual suggestions and a previously paid join’s submission retry are exceptions to chosen-only behavior. Automatic swaps and scenario swaps choosing “best” respect it. Read the photo guide before relying on it to keep slots empty.

Subject protection is not a network-submission safeguard. With no accepted visual evidence, semantic and subject-tag evidence can still determine uncertainty. Chosen and manual photos are exempt.

Boost protection permits pinned targets, targets selected when a Turbo reservation gives way, timer-based available Boosts and challenge emergency cases. Turbo protection permits pinned targets and challenge emergency cases. These exceptions do not guarantee an action.

## Automatic joining and scope filters

| UI label and key | Default and allowed values | Purpose and example |
|---|---|---|
| Auto-Join Challenges — `autoJoin` | Off; boolean | Discovers and joins qualifying open challenges during automatic cycles. Enable for a narrow rule before using a broad global default. |
| Only These Types — `autoJoinTypes` | Empty string; comma-separated type names | Empty means all types. `flash,exhibition` limits the ordinary include set to those types. |
| Never Join These Types — `autoJoinExcludeTypes` | Empty string; comma-separated type names | Removes types from ordinary scope. `flash` excludes Flash without requiring an include list. |
| Only Challenges Tagged — `autoJoinChallengeTags` | Empty string; comma-separated challenge tags | Includes challenges with a matching challenge tag. For example, use the tag shown on a desired exhibition. Empty imposes no tag requirement. |
| Never Challenges Tagged — `autoJoinExcludeChallengeTags` | Empty string; comma-separated challenge tags | Excludes matching challenge tags. Use a tag shown on a challenge class you do not want. Empty excludes none. |

The four list settings have no numeric units or fixed schema length cap. Values are trimmed and compared without case differences. Use actual types and tags shown by GuruShots.

A deliberate rule opt-in can bypass both include and exclude type/tag lists. A profile assigned only through type/photo-count/duration conditions does not provide that bypass merely by being selected. Timing, coin and eligibility checks still apply.

Manual Only prevents automatic joining. Auto-join cannot run on upcoming challenges before they open.

## Join timing

Elapsed percentages also accept fractions, such as 75.5%.

| UI label and key | Default and allowed values | Purpose and example |
|---|---|---|
| Join After Hours From Start — `autoJoinAfterHoursFromStart` | 0; 0–720 hours, fractional hours allowed | Waits after the start. `6` means six hours. `0` disables this condition. |
| Join After % Of Challenge Has Run — `autoJoinAfterPercentElapsed` | 0; 0–99% | Waits for that share of the challenge. `75` means the last quarter. `0` disables this condition. |
| Join Only Near The End — `autoJoinWithinHoursOfEnd` | 0; 0–720 hours, fractional hours allowed | Joins with that much time or less remaining. `2.5` means two hours thirty minutes. `0` disables this condition. |

Only the first positive condition applies: after-start, then percent elapsed, then before-end. All-zero timing means join as soon as otherwise eligible.

The three inherit as one group. An explicit zero in a higher rule can remove inherited waiting. After-start waiting cannot exceed 99% of the known challenge duration. Before-end windows do not use this clamp. For a two-hour challenge, an after-start wait of six hours becomes 118.8 minutes. A six-hour before-end window permits joining after opening if the other conditions pass. Missing required timing data defers joining.

For mixed challenge lengths, 75% is often easier to reason about than a fixed after-start delay. This is a timing example, not a guarantee that capacity or eligible photos remain.

## Coin caps and upcoming discovery

| UI label and key | Default and allowed values | Scope, purpose and example |
|---|---|---|
| Max Coins Per Challenge — `autoJoinMaxCoins` | 0; whole-number 0–1,000,000 coins | Per challenge. `0` permits free joins only. `20` permits a paid candidate up to 20 coins, subject to the cycle budget and balance. |
| Coin Budget Per Cycle — `autoJoinCycleCoinBudget` | 0; whole-number 0–1,000,000 coins | Global. `0` disables paid automatic joins. `40` caps one join pass at 40 coins. |
| Upcoming Challenges — `discoverUpcomingHours` | 24; whole-number 0–168 hours | Global. Controls how far ahead Discover displays not-yet-started challenges. `0` shows only open challenges. |

Paid automatic joining needs both coin caps above zero. A cycle budget is not a lifetime spending limit. Manual confirmed joins use their own confirmation ceiling rather than these automatic caps.

Before fresh paid unlocking, the app chooses a photo and rechecks the live price. An unclear charge retains payment memory. **I wasn’t charged** removes that memory and can allow payment again, so check GuruShots first.

## Two practical setups

For selected photos only, choose the photos, enable chosen-only and saved order, then enable ordinary Auto-Submit. Set Emergency Submit to 0 if remaining slots must stay empty. Manual actions can still choose differently.

For free late joins, enable Auto-Join, use percent elapsed 75, leave the other join timings at 0 and leave both coin caps at 0. Check any matching rules: an earlier timing group or explicit auto-join opt-in can change the outcome.

## Related pages

[Photos and submission](EN-Photos-and-Submission) · [Joining challenges](EN-Joining-Challenges) · [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Scenarios](EN-Scenarios)
