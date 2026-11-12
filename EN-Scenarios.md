# Scenarios

[Home](Home) · [Latviski](LV-Scenarios)

A scenario is your plan for a joined challenge. It combines named phases, temporary settings and ordered rules. You can build it visually without writing JSON.

This page covers **1.15.8-beta.0**. Stable **1.15.7** can differ. This independent project is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Use one voting instance.

## How phases and rules run

A scenario starts in its selected phase. Each phase has settings and rules. Phase settings override every other setting layer, including a manual setting on that challenge. They disappear when the phase is left.

A phase cannot change **Scenario** or **Manual Only**. Global settings, such as currency reserves and notification switches, cannot be phase settings.

The runner selects the first ready rule in saved order and executes its actions in order. After a rule completes, it checks again. Several different rules can therefore run during one cycle. A rule is not selected twice in that same cycle. Returning to a phase already visited during the cycle defers further work to another cycle.

Scenario steps run before ordinary Turbo earning, automatic key/swap rules, deadline actions and voting. Ordinary automation still runs afterward, using the resulting phase’s settings. Assigning a scenario does not automatically disable those other actions.

Use phase settings to prevent unwanted overlap. For example, turn ordinary auto-submit and auto-Boost off when the scenario must control them. Set Emergency Submit to 0 if its late overrides would conflict with the plan. Mission options remain global and also need review.

## Build and assign a scenario

1. Open **Settings → Scenarios → New scenario**.
2. Stay on **Builder**.
3. Enter **Name**, an optional **Description**, and **Starts in phase**.
4. Add phases and name each one.
5. Add any **Settings while in this phase**.
6. Add rules, their conditions and ordered actions.
7. Select a challenge under **Simulate on challenge** and press **Simulate**.
8. Correct errors and press **Save scenario**.
9. Open the challenge’s settings and select it under **Scenario**.

Saving the scenario library is separate from saving the main settings form. A saved scenario does nothing until assigned.

The card’s compass line shows the assigned scenario, phase, next check and last problem. **Manual Only** pauses scenario steps without discarding progress.

## Names, fields and limits

**Name** identifies the saved scenario. It accepts 1–60 characters, starts with a letter or number, and permits letters, numbers, spaces and `. _ - ' ( )`. Names are trimmed. Reserved names are rejected.

**Description** is optional, up to 500 characters. It explains your plan without changing behavior.

The document’s format **version** is 1. This is the scenario format, not the app version.

**Phase name**, **Starts in phase**, action **Phase** and **Memory slot** use identifiers: start with an ASCII letter, then use letters, digits, `_` or `-`, up to 32 characters. Examples: `buildup`, `finalDay`, `held`.

**Rule name** is a display label, up to 60 characters. Each rule also has an internal `id`, unique within the scenario. The validator supplies IDs when needed. Keep IDs stable when revising a plan with progress.

When a phase sets `exposure`, also set `exposureTarget`. When it sets `finalWindowExposure`, also set `finalWindowExposureTarget`. Each pair must be supplied together.

In JSON, `id` accepts 1–40 ASCII letters, digits, `_` and `-`. Description, rule name and notification text cannot contain line breaks or control characters. Durations use whole seconds from 0, or whole-number parts with `d`, `h`, `m` and `s`. A scenario needs at least one phase. Each rule needs at least one action. The validator rejects unknown JSON fields.

Limits are 50 saved scenarios, 20 phases per scenario, 30 rules per phase, 20 conditions per list, 10 actions per rule and four levels of condition nesting. Imported text is limited to 256 KiB.

Durations accept seconds or forms such as `90m`, `6h`, `5d` and `1d 6h`, up to 60 days. Clock times use 24-hour `HH:MM`.

A range needs **At least**, **At most**, or both. Minimum cannot exceed maximum. Range endpoints are included. For time left, At least 1 day and At most 2 days means between one and two days before close.

## Choose how often a rule runs

| Runs | Identifier | Meaning |
|---|---|---|
| Every run while it holds | `always` | Eligible on each cycle while conditions hold. This is the default. |
| Only once | `once` | Runs once for this challenge’s scenario progress, until reset. |
| Once each time the phase starts | `oncePerPhase` | Can run again after leaving and re-entering that phase. |
| Once a day | `oncePerDay` | Can run once per calendar day in the app’s timezone. |

Once a day does not schedule midnight execution. The conditions still need to hold on a cycle that actually runs.

A rule without conditions is always ready, subject to its repeat restriction. Give spending rules explicit conditions and a suitable repeat mode.

## All condition types

Conditions at the top of a rule are combined with AND. **Comparison** chooses `<`, `<=`, `=`, `!=`, `>=` or `>`, and **Value** supplies the number.

| Builder condition | Identifier | Fields and use |
|---|---|---|
| Time of day | `dailyWindow` | **From**, **To**, in the app timezone. A 22:00–06:00 window crosses midnight. The two times must differ. |
| Time left until the end | `beforeEnd` | Optional minimum/maximum duration before close. Maximum `1d` selects the last day. |
| Time since the start | `afterStart` | Optional minimum/maximum elapsed duration. Minimum `3d` waits three days. |
| Time in this phase | `inPhaseFor` | Optional minimum/maximum duration since entering the current phase. Minimum `4m` creates a four-minute wait. |
| Share of the challenge run (%) | `elapsedPercent` | Optional minimum/maximum, 0–100%. Minimum 75 selects the last quarter. |
| Number of entries | `entries` | Compare the current entry count. Use `< 3` before another submission. |
| Free entry slots | `freeSlots` | Compare available slots. Use `> 0` before adding a photo. |
| Exposure (%) | `exposure` | Compare current exposure. Use `< 50` before a planned fill. |
| My rank in the challenge | `challengeRank` | Compare your challenge rank. Lower positive rank is better. |
| My votes in the challenge | `challengeVotes` | Compare your challenge vote total. |
| Boost state | `boostState` | Select one or more states under **Any of**. |
| Turbo state | `turboState` | Select one or more states under **Any of**. |
| My balance | `balance` | Choose keys, swaps, fills or coins, then compare the balance. This condition does not replace spending guards. |
| A remembered photo exists | `memorySet` | Enter a memory-slot name. True while that slot stores a photo. It does not prove the photo is currently entered. |
| One of my entries | `entry` | Choose an entry, a measurement, comparison and value. Speed fields optionally take **Measured over**. |
| All of these | `all` | Every nested condition must hold. |
| Any of these | `any` | At least one nested condition must hold. |
| Not this | `not` | Inverts one nested condition. |

Boost states are `LOCKED` (locked), `MISSED` (missed), `AVAILABLE` (available), `AVAILABLE_KEY` (key-unlocked), `USED` and `UNAVAILABLE`.

Turbo states are `FREE` (free to play), `IN_PROGRESS`, `TIMER` (waiting), `WON`, `LOCKED` and `USED`.

Entry measurements are:

- `votes`: that photo’s votes.
- `rank`: that photo’s rank.
- `votesPerHour`: measured vote gain per hour.
- `speedRatio`: speed divided by the median measurable speed of your other entries.
- `boosted`: whether it carries Boost.
- `turbo`: whether it carries Turbo.
- `boosting`: whether Boost is active now.

Boolean fields use yes/no and only `=` or `!=`. Numeric fields use numbers. **Measured over** applies only to votes per hour and speed ratio, with a default of one hour.

Speed measurements need at least ten minutes of history. A ratio also needs another measurable entry. Missing measurements do not become zero merely to make a condition match.

For example, speed ratio `>= 2` means at least twice the comparison speed. It is not a prediction of final rank.

## Every entry selector

**Which entry** selects the target, rather than naming a library photo.

| Selector | Identifier | Fields |
|---|---|---|
| Entry in slot | `slot` | **Slot** 1–4. Value 0, shown as last, selects the last entry. |
| Most votes | `mostVotes` | Entry with the most votes. |
| Fewest votes | `fewestVotes` | Entry with the fewest votes. |
| Best rank | `bestRank` | Best-ranked entry. |
| Worst rank | `worstRank` | Worst-ranked entry. |
| The boosted one | `boosted` | An entry carrying Boost. |
| The turbo one | `turbo` | An entry carrying Turbo. |
| The remembered photo | `memory` | **Memory slot** whose photo must currently be an entry. |
| Fastest (votes per hour) | `fastest` | Optional measurement window, default one hour. |

Ranking selectors and Fastest offer **Skip boosted/turbo entries**. It defaults to off. When enabled, those photos are excluded. A scenario refuses a Guru-picked swap target only when that selector enables Skip boosted/turbo entries. Slot and Memory do not offer this option.

When entries tie, the selector keeps the first listed entry. Best Rank and Worst Rank skip entries without a positive rank. If other measurable entries gain no votes while the selected photo gains votes, its speed ratio exceeds every finite threshold. If the selected photo also gains no votes, the ratio is 0.

A selector can find nothing. The runner does not substitute an arbitrary entry for a missing remembered photo.

## Every action and its fields

| Builder action | Identifier | What to enter and what it does |
|---|---|---|
| Enter a photo (new entry) | `enterPhoto` | **Photo**: best matching photo or a remembered photo. Optional **Remember it as** saves the submitted photo. Needs a free slot. |
| Swap an entry | `swap` | **Which entry**, **Swap in** best or remembered photo, optional **Remember the removed photo as** and **Remember the added photo as**. Spends a swap. |
| Boost an entry | `boost` | **Which entry** receives the available Boost. Does not unlock with a key. |
| Turbo an entry | `turbo` | **Which entry** receives a won Turbo. Does not play the earning game. |
| Unlock the boost with a key | `unlockBoost` | No further fields. Spends a key if permitted. |
| Fill exposure (spends a fill) | `fillExposure` | No further fields. Spends a fill to raise exposure. Does not submit a photo. |
| Vote up to an exposure | `vote` | **Up to exposure (%)**, a whole number 1–100. Voting can stop earlier if unavailable. |
| Remember an entry’s photo | `remember` | **Memory slot** and **Which entry**. Stores that photo’s identity. |
| Forget a remembered photo | `forget` | **Memory slot** to clear. Does not remove a photo from the challenge. |
| Go to a phase | `goto` | Existing **Phase** name. The new phase’s settings become applicable. |
| Send me a notification | `notify` | Nonempty **Message**, up to 120 characters. Supported notifications depend on the platform and notification settings. |

Place Go to phase last. The phase changes only after the whole rule finishes. If a later action interrupts the rule, resumption does not restore the earlier pending phase change.

Scenario actions that name a remembered photo use that photo directly. Submit Only Chosen Photos does not restrict this explicit choice.

Memory holds photo identities, not copies or reservations. The photo can later become ineligible. A memory slot used by the plan must have a writing action somewhere in that plan.

Swapping does not transfer votes, Boost, Turbo or Guru’s Pick to the incoming photo. They stay with the original photo.

Use Move up and Move down to order actions. For example, remember or swap before trying to act on the photo that results.

## Spending limits and ordinary automation

**Spending limits** has separate optional counts for swaps, keys and fills. Empty means no scenario-specific limit. Each accepts a whole number 0–100,000. Zero allows none of that currency.

These limits apply to this challenge’s scenario progress. They are not global account budgets. A reset restarts their counters. Global currency reserves also apply.

Boost and Turbo consume challenge powers but do not have separate fields in these currency limits. Review every imported Boost, Turbo, swap, key and fill action in the import preview.

Turning Auto-Boost off prevents ordinary auto-Boost. It does not cancel an explicit scenario Boost action. Similarly, a scenario action is not enabled merely by setting an ordinary automation switch: it needs its own ready rule.

## Example: daily entries, then a final-day Boost

This example suits an already joined multi-day challenge with up to four photo slots. It uses no keys, swaps or fills.

1. Create a scenario named `Daily entries`.
2. Add phases `buildup`, `finalDay` and `done`. Start in `buildup`.
3. Set all three spending limits to 0.
4. In each phase, set Auto-Submit off, Auto-Apply Boost off, Auto-Apply Turbo off, Auto-Key off, Auto-Swap off, Auto-Use a Fill off and Emergency Submit to 0.
5. In `buildup`, add a first rule named “Final day,” Runs Only once.
6. Give it Time left until the end, At most `1d`. Its action is Go to phase `finalDay`.
7. Add a second rule named “Morning photo,” Runs Once a day.
8. Give it Time of day 07:00–09:00, Time left until the end At most `5d`, and Free entry slots `> 0`.
9. Give it Enter a photo, using The best matching photo.
10. In `finalDay`, add a rule that runs Only once when Boost state is Available or Unlocked with a key.
11. Add Boost an entry, choosing Best rank, followed by Go to phase `done`.
12. Simulate, save and assign it to the challenge.

The final-day transition is above the morning rule so it takes priority when both become ready. The runner can then evaluate the final-day rule during that cycle.

No key is spent to create an available Boost. If Boost never becomes available, that rule waits. Ordinary voting still follows inherited voting settings. Global mission options can still alter ordinary behavior.

This plan does not promise a final-day Boost: the challenge can lack an eligible target, the app can be offline, or the power can be unavailable.

## Example: remember a photo and return it later

This example demonstrates memory and two paid swaps. It is a mechanism example, not a promise of a competitive advantage.

1. Create `Remember and return`, starting in `explore`, with phases `explore`, `holding` and `done`.
2. Set the scenario swap limit to 2, key limit to 0 and fill limit to 0.
3. In all phases, disable ordinary auto-submit, auto-swap, auto-Boost and auto-Turbo application. Set Emergency Submit to 0.
4. In `explore`, add an Only once rule.
5. Require Time since the start At least `3d`, Time left until the end At least `1d`, and swap balance `>= 3`.
6. Add Swap an entry. Select Most votes with Skip boosted/turbo entries enabled.
7. Swap in The best matching photo. Remember the removed photo as `held` and the added photo as `replacement`.
8. Add Go to phase `holding`.
9. In `holding`, add an Only once rule requiring Time left until the end At most `1d` and A remembered photo exists in `held`.
10. Add Swap an entry, selecting The remembered photo in `replacement`, with the remembered photo in `held` as the incoming photo.
11. Add Go to phase `done`.
12. Set the global swap reserve to 1. Simulate before saving and assigning.

A starting balance of three can fund two swaps while retaining one. Other spending can change that balance before the second action. The remembered original can also become unavailable. In either case, returning it is not guaranteed.

The first swap’s memories distinguish the removed photo from the temporary replacement. A memory existence test alone does not prove either is currently usable.

## Templates, import and export

Choose **Start from a template…**, select an example and press **Add copy**. The library includes:

- `exhibitionDoubleDip`: a multi-phase exhibition example with remembered photos.
- `eveningBoost`: Boost during an evening window before the last day.
- `morningSwap`: daily replacement of a weak entry after three days.
- `topTenTurbo`: apply won Turbo when an entry reaches the top ten.

Templates are editable examples. They do not run until copied, saved and assigned.

**Import…** checks the document and shows its phases, spending actions and limits. Inspect those before confirming. Blank, oversized, malformed or invalid documents are rejected.

**Export** produces shareable scenario text. Account-specific Chosen Photos are omitted. Review the omission notice and prepare your own photos after import. Never share credentials, pairing links or private account data with a plan.

Use **Rename** to rename a saved scenario. **Delete** removes it. A challenge referring to a missing scenario does not invent a replacement plan.

## Preview, failures and reset

Simulation accepts unsaved Builder edits and projects a timeline until close. It assumes actions succeed and votes/rank remain as currently read. It does not spend resources or predict future votes, eligibility, network responses or real success.

The app checks current challenge data for submissions, swaps, power application and currency spending. It does not check the rule’s original conditions before every action. After interruption, the rule resumes from its unfinished action. It can continue after the original time window ends.

If an action is unavailable before any action completes, the rule stops. A later cycle can check its conditions again. After an earlier action completes, the runner can skip an unavailable action and continue. For example, remembering a photo can precede an unavailable Boost target and a completed phase transition. A request failure or unreadable data stops the rule for later continuation.

Before a swap, key or fill spend, the app records the pending action. If recording fails, it spends nothing. It counts an unknown spend against the scenario limit and checks the challenge later instead of repeating the spend. Unreadable data delays that check. If readable data cannot confirm the spend, the rule ends without its remaining actions. An `always` rule then waits for phase re-entry or progress reset. Other repeat modes retain their own restrictions.

If progress is damaged or a phase or in-progress rule was removed, scenario execution stops instead of silently restarting. Correct the plan or inspect the reset warning. A failed save of reset state means the reset did not take effect.

**Reset scenario…** clears progress and spending counters. Completed rules become eligible again. A reset can repeat spending, including an action with an unknown outcome. Resetting every challenge affects all their plans.

On Android, normal builds let the background service own scenario execution. Failure to load progress into the app window does not establish corruption. Reopen or let it retry before resetting. If the service cannot read progress, it pauses plans and retries on later cycles.

`scenario-template` and `export-scenario` overwrite an existing output file without another confirmation. Use a new filename when you must retain its contents.

## CLI reference

```text
gurucli list-scenarios
gurucli scenario-template <template-id> [file]
gurucli import-scenario <file> [--overwrite] [--yes]
gurucli export-scenario "<name>" [file]
gurucli rename-scenario "<old>" "<new>"
gurucli delete-scenario "<name>"
gurucli scenario-status --challenge=<id>
gurucli scenario-dry-run --challenge=<id>
gurucli scenario-simulate --challenge=<id>
gurucli scenario-reset --challenge=<id>
gurucli scenario-reset --all
gurucli scenario-vocabulary
gurucli set-setting scenario "<name>" --challenge=<id>
```

Square brackets describe optional arguments. Do not type the brackets. Status, vocabulary, dry-run and simulation inspect without spending. Import, rename, delete, assignment and reset change saved configuration or progress. Export and template output can write files.

## Related pages

[Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Currency actions](EN-Currency-Actions) · [Photos and submission](EN-Photos-and-Submission) · [CLI](EN-CLI)
