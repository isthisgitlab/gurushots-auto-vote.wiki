# Scenarios

[Home](Home) · [Latviski](LV-Scenarios)

A scenario is your plan for a joined challenge. It combines named phases, temporary settings and ordered rules. Build it in **Settings → Scenarios → New scenario → Builder** using the choices explained below.

This page follows the [version coverage](Home#version-coverage) listed on Home. This independent project is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Use one voting instance.

## How phases and rules run

A scenario starts in its selected phase. Each phase has settings and rules. Phase settings override every other setting layer, including a manual setting on that challenge. They disappear when the phase is left.

A phase cannot change **Scenario** or **Manual Only**. Global settings, such as currency reserves and notification switches, cannot be phase settings.

The runner selects the first ready rule in saved order and executes its actions in order. After a rule completes, it checks again. Several different rules can therefore run during one cycle. A rule is not selected twice in that same cycle. Returning to a phase already visited during the cycle defers further work to another cycle.

Scenario steps run before ordinary Turbo earning, automatic key/swap rules, deadline actions and voting. Ordinary automation still runs afterward, using the resulting phase’s settings. Assigning a scenario does not automatically disable those other actions.

Use phase settings to prevent unwanted overlap. For example, turn ordinary auto-submit and auto-Boost off when the scenario must control them. Set Emergency Submit to 0 if its late overrides would conflict with the plan. Mission options remain global and also need review.

## Build and assign a scenario

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-library.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-builder.png)

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-builder-finish.png)

1. Open **Settings → Scenarios → New scenario**.
2. Stay on **Builder**.
3. Enter **Name**, an optional **Description**, and **Starts in phase**.
4. Add phases and name each one.
5. Add any **Settings while in this phase**.
6. Add rules, their conditions and ordered actions.
7. Select a challenge under **Simulate on challenge** and press **Simulate**.
8. Correct errors and press **Save scenario**.
9. Open the challenge card’s cog, select the saved plan under **Scenario**, and click **Save**. On the main screen, use **Start Auto Vote** when you want it to run.

Saving the scenario library is separate from saving the main settings form. A saved scenario does nothing until assigned.

The card’s compass line shows the assigned scenario, phase, next check and last problem. **Manual Only** pauses scenario steps without discarding progress.

## Names, fields and limits

**Name** identifies the saved scenario. It accepts 1–60 characters, starts with a letter or number, and permits letters, numbers, spaces and `. _ - ' ( )`. Names are trimmed. Reserved names are rejected.

**Description** is optional, up to 500 characters. It explains your plan without changing behavior.

Use **Add phase**, **Add setting**, **Add rule**, **Add condition** and **Add action** to assemble the plan. **Move up** and **Move down** change the order; **Remove** removes the selected item. A scenario needs at least one phase, and each rule needs at least one action.

For **Phase name** and **Memory slot**, use a short name of up to 32 characters. Start with an English letter; continue with English letters, digits, underscores or hyphens. For example, name a phase “Start” and a memory slot “Held”. **Starts in phase** and an action’s **Phase** select one of the phases you created.

**Rule name** is a display label, up to 60 characters. Use a name that explains its purpose, such as “Morning photo”. If a challenge already has scenario progress, avoid removing its unfinished rule: the plan can stop when that rule no longer exists.

Under **Settings while in this phase**, add **Exposure** together with **Exposure Target** whenever the phase changes that pair. Add **Final Window Exposure** together with **Final Window Exposure Target** when changing the final-window pair. Each target must be at least its trigger, or 0 to use the trigger. A partial pair is refused when saving.

Keep the description, rule names and notification messages on one line. Duration fields accept whole seconds or whole-number time parts: d for days, h for hours, m for minutes and s for seconds. The examples below use this notation because these are the values entered in the Builder’s visible duration fields.

Limits are 50 saved scenarios, 20 phases per scenario, 30 rules per phase, 20 conditions per list, 10 actions per rule and four levels of condition nesting. Imported text is limited to 256 KiB.

Durations accept seconds or forms such as `90m`, `6h`, `5d` and `1d 6h`, up to 60 days. Clock times use 24-hour `HH:MM`.

A range needs **At least**, **At most**, or both. Minimum cannot exceed maximum. Range endpoints are included. For time left, At least 1 day and At most 2 days means between one and two days before close.

## Choose how often a rule runs

| Runs | Meaning |
|---|---|
| Every run while it holds | Eligible on each cycle while conditions hold. This is the default. |
| Only once | Runs once for this challenge’s scenario progress, until reset. |
| Once each time the phase starts | Can run again after leaving and re-entering that phase. |
| Once a day | Can run once per calendar day in the app’s timezone. |

Once a day does not schedule midnight execution. The conditions still need to hold on a cycle that actually runs.

A rule without conditions is always ready, subject to its repeat restriction. Give spending rules explicit conditions and a suitable repeat mode.

## All condition types

In the Builder, open a rule and use **Add condition** under **When all of these hold**. Every condition listed there must hold. Choose **All of these**, **Any of these** or **Not this** when you need a nested group.

**Comparison** offers less than, at most, equal, not equal, at least and greater than, shown as `<`, `<=`, `=`, `!=`, `>=` and `>`. Enter the number in **Value**. For example, Free entry slots, comparison `>`, value 0 requires room for another photo.

| Builder condition | Fields and use |
|---|---|
| Time of day | **From**, **To**, in the app timezone. A 22:00–06:00 window crosses midnight. The two times must differ. |
| Time left until the end | Optional minimum/maximum duration before close. Maximum `1d` selects the last day. |
| Time since the start | Optional minimum/maximum elapsed duration. Minimum `3d` waits three days. |
| Time in this phase | Optional minimum/maximum duration since entering the current phase. Minimum `4m` creates a four-minute wait. |
| Share of the challenge run (%) | Optional minimum/maximum, 0–100%. Minimum 75 selects the last quarter. |
| Number of entries | Compare the current entry count. Use `< 3` before another submission. |
| Free entry slots | Compare available slots. Use `> 0` before adding a photo. |
| Exposure (%) | Compare current exposure. Use `< 50` before a planned fill. |
| My rank in the challenge | Compare your challenge rank. Lower positive rank is better. |
| My votes in the challenge | Compare your challenge vote total. |
| Boost state | Select one or more states under **Any of**. |
| Turbo state | Select one or more states under **Any of**. |
| My balance | Choose keys, swaps, fills or coins, then compare the balance. This condition does not replace spending guards. |
| A remembered photo exists | Enter a memory-slot name. True while that slot stores a photo. It does not prove the photo is currently entered. |
| One of my entries | Choose an entry, a measurement, comparison and value. Speed fields optionally take **Measured over**. |
| All of these | Every nested condition must hold. |
| Any of these | At least one nested condition must hold. |
| Not this | Inverts one nested condition. |

Under **Boost state → Any of**, select one or more visible choices: **Locked**, **Missed**, **Available**, **Unlocked with a key**, **Used** or **Unavailable**. For a rule that applies an existing Boost, choose Available and Unlocked with a key; that condition does not spend a key.

Under **Turbo state → Any of**, the choices are **Free to play**, **Game in progress**, **Waiting on its timer**, **Won**, **Locked** and **Used**. Choose Won when the next action must use an already earned Turbo.

Entry measurements are:

- **votes**: that photo’s votes.
- **rank**: that photo’s rank.
- **votes per hour**: measured vote gain per hour.
- **speed vs my other entries (×)**: its speed divided by the middle measurable speed of your other entries. With an even number of comparison entries, the two middle speeds are averaged.
- **is boosted**: whether the photo carries Boost.
- **has turbo**: whether it carries Turbo.
- **is boosting now**: whether Boost is active now.

For is boosted, has turbo and is boosting now, select **yes** or **no** and compare with `=` or `!=`. The other measurements use numbers. **Measured over** applies only to votes per hour and speed ratio, with a default of one hour.

Speed measurements need at least ten minutes of history. A ratio also needs another measurable entry. Missing measurements do not become zero merely to make a condition match.

For example, speed ratio `>= 2` means at least twice the comparison speed. It is not a prediction of final rank.

## Every entry selector

In an entry condition or action, open **Which entry** and choose how to find the submitted photo. This selects a target in the challenge, rather than choosing a library photo.

| Selector | Fields |
|---|---|
| Entry in slot | **Slot** 1–4. Value 0, shown as last, selects the last entry. |
| Most votes | Entry with the most votes. |
| Fewest votes | Entry with the fewest votes. |
| Best rank | Best-ranked entry. |
| Worst rank | Worst-ranked entry. |
| The boosted one | An entry carrying Boost. |
| The turbo one | An entry carrying Turbo. |
| The remembered photo | **Memory slot** whose photo must currently be an entry. |
| Fastest (votes per hour) | Optional measurement window, default one hour. |

The comparison-based choices and Fastest offer **Skip boosted/turbo entries; never swap a guru-picked one**, off by default. Enabling it excludes photos carrying Boost or Turbo. For a swap, it also refuses a selected Guru-picked photo rather than choosing another one. Entry in slot and The remembered photo do not offer this option, so do not assume they protect Guru-picked targets.

When entries tie, the selector keeps the first listed entry. Best Rank and Worst Rank skip entries without a positive rank. If other measurable entries gain no votes while the selected photo gains votes, its speed ratio exceeds every finite threshold. If the selected photo also gains no votes, the ratio is 0.

A selector can find nothing. The runner does not substitute an arbitrary entry for a missing remembered photo.

## Every action and its fields

In the Builder, open a rule and use **Add action** under **Then do**. Choose the action and fill in the visible fields listed below. **Photo** and **Swap in** let you choose **The best matching photo** or **A remembered photo**. For the remembered choice, enter its **Memory slot** name.

| Builder action | What to enter and what it does |
|---|---|
| Enter a photo (new entry) | **Photo**: best matching photo or a remembered photo. Optional **Remember it as** saves the submitted photo. Needs a free slot. |
| Swap an entry | **Which entry**, **Swap in** best or remembered photo, optional **Remember the removed photo as** and **Remember the added photo as**. Spends a swap. |
| Boost an entry | **Which entry** receives the available Boost. Does not unlock with a key. |
| Turbo an entry | **Which entry** receives a won Turbo. Does not play the earning game. |
| Unlock the boost with a key | No further fields. Spends a key if permitted. |
| Fill exposure (spends a fill) | No further fields. Spends a fill to raise exposure. Does not submit a photo. |
| Vote up to an exposure | **Up to exposure (%)**, a whole number 1–100. Voting can stop earlier if unavailable. |
| Remember an entry’s photo | **Memory slot** and **Which entry**. Stores that photo’s identity. |
| Forget a remembered photo | **Memory slot** to clear. Does not remove a photo from the challenge. |
| Go to a phase | Select an existing **Phase**. Its settings become applicable after the whole rule finishes. |
| Send me a notification | Nonempty **Message**, up to 120 characters. Supported notifications depend on the platform and notification settings. |

Place Go to phase last. The phase changes only after the whole rule finishes. If a later action interrupts the rule, resumption does not restore the earlier pending phase change.

Scenario actions that name a remembered photo use that photo directly. Submit Only Chosen Photos does not restrict this explicit choice.

Memory holds photo identities, not copies or reservations. The photo can later become ineligible. If the plan uses a memory slot, it must also include an action that saves a photo in that slot.

Swapping does not transfer votes, Boost, Turbo or Guru’s Pick to the incoming photo. They stay with the original photo.

Use Move up and Move down to order actions. For example, remember or swap before trying to act on the photo that results.

## Spending limits and ordinary automation

**Spending limits** has separate optional counts for swaps, keys and fills. Empty means no scenario-specific limit. Each accepts a whole number 0–100,000. Zero allows none of that currency.

These limits apply to this challenge’s scenario progress. They are not global account budgets. A reset restarts their counters. Global currency reserves also apply.

Boost and Turbo consume challenge powers but do not have separate fields in these currency limits. Review every imported Boost, Turbo, swap, key and fill action in the import preview.

Turning Auto-Boost off prevents ordinary auto-Boost. It does not cancel an explicit scenario Boost action. Similarly, a scenario action is not enabled merely by setting an ordinary automation switch: it needs its own ready rule.

## Example: daily entries, then a final-day Boost

This example suits an already joined multi-day challenge with up to four photo slots. It uses no keys, swaps or fills.

1. Open **Settings → Scenarios → New scenario → Builder** and name the plan “Daily entries”.
2. Use **Add phase** to create “Start”, “Final” and “Done”. Select Start under **Starts in phase**.
3. Under **Spending limits**, enter 0 for swaps, keys and fills.
4. In each phase’s **Settings while in this phase**, disable **Auto-Submit Missing Entries**, **Auto-Apply Boost**, **Auto-Apply Turbo**, **Auto-Use a Key**, **Auto-Swap a Photo** and **Auto-Use a Fill**. Set **Emergency Submit** to 0.
5. In Start, use **Add rule**. Name it “Final day” and choose **Only once** under **Runs**.
6. Add **Time left until the end**, with **At most** `1d`. Add **Go to a phase** and choose Final.
7. Add a second rule named “Morning photo”, with **Runs → Once a day**.
8. Add **Time of day** from 07:00 to 09:00, **Time left until the end** at most `5d`, and **Free entry slots**, comparison `>`, value 0.
9. Add **Enter a photo (new entry)** and choose **The best matching photo**.
10. In Final, add an **Only once** rule with **Boost state → Any of → Available** and **Unlocked with a key**.
11. Add **Boost an entry**, selecting **Best rank**, followed by **Go to a phase → Done**.
12. Simulate it on a challenge, click **Save scenario**, then assign it through that challenge’s cog and click **Save**.

The final-day transition is above the morning rule so it takes priority when both become ready. The runner can then evaluate the final-day rule during that cycle.

No key is spent to create an available Boost. If Boost never becomes available, that rule waits. Ordinary voting still follows inherited voting settings. Global mission options can still alter ordinary behavior.

This plan does not promise a final-day Boost: the challenge can lack an eligible target, the app can be offline, or the power can be unavailable.

## Example: remember a photo and return it later

This example demonstrates memory and two photo replacements. Each replacement spends one swap. It is a mechanism example, not a promise of a competitive advantage.

1. Open **Settings → Scenarios → New scenario → Builder** and name the plan “Remember and return”. Create phases “Explore”, “Holding” and “Done”, starting in Explore.
2. Set the scenario swap limit to 2 and the key and fill limits to 0.
3. In all phases, disable **Auto-Submit Missing Entries**, **Auto-Swap a Photo**, **Auto-Apply Boost** and **Auto-Apply Turbo**. Set **Emergency Submit** to 0.
4. In Explore, add a rule with **Runs → Only once**.
5. Add **Time since the start**, at least `3d`; **Time left until the end**, at least `1d`; and **My balance**, currency swaps, comparison `>=`, value 3.
6. Add **Swap an entry**. Under **Which entry**, select **Most votes** and enable the option to skip Boost/Turbo entries.
7. For **Swap in**, choose **The best matching photo**. Enter “Held” under **Remember the removed photo as** and “Replacement” under **Remember the added photo as**.
8. Add **Go to a phase → Holding** as the last action.
9. In Holding, add an **Only once** rule requiring **Time left until the end** at most `1d` and **A remembered photo exists**, memory slot Held.
10. Add **Swap an entry**. Select **The remembered photo**, memory slot Replacement. For **Swap in**, select **A remembered photo**, memory slot Held.
11. Add **Go to a phase → Done** last.
12. Set **Settings → Core → Keys, Swaps & Fills → Keep At Least (Swaps)** to 1 and save. Simulate the scenario before saving and assigning it.

A starting balance of three can fund two swaps while retaining one. Other spending can change that balance before the second action. The remembered original can also become unavailable. In either case, returning it is not guaranteed.

The first swap’s memories distinguish the removed photo from the temporary replacement. A memory existence test alone does not prove either is currently usable.

## Templates, import and export

Open **Settings → Scenarios → Start from a template…**, select an example and press **Add copy**. The choices are:

- **Exhibition double-dip**: a multi-phase exhibition example with remembered photos.
- **Evening boost before the last day**: Boost during an evening window before the last day.
- **Morning swap of the weakest entry**: daily replacement of a weak entry after three days.
- **Turbo in the top 10**: use won Turbo when an entry reaches the top ten.

Templates are editable examples. They do not run until copied, saved and assigned.

To use a shared plan, open **Settings → Scenarios → Import…**. Paste the plan you received into the large box shown below. Click **Check**, inspect the phases, spending actions and limits, then click **Import**. If replacing a saved plan, review that choice before confirming. Blank, oversized or invalid plans are refused.

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-import.png)

To share a saved plan, click its **Export** button. Copy the displayed text and use **Hide** when finished. This screen displays text; it does not automatically save a file. Account-specific Chosen Photos are omitted. Review that notice and prepare your own photos after importing. Never include credentials, pairing links or private account data when sharing a plan.

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-export.png)

Use **Rename** to rename a saved scenario. **Delete** removes it. A challenge referring to a missing scenario does not invent a replacement plan.

## Preview, failures and reset

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/scenario-simulation.png)

Simulation accepts unsaved Builder edits and projects a timeline until close. It assumes actions succeed and votes/rank remain as currently read. It does not spend resources or predict future votes, eligibility, network responses or real success.

The app checks current challenge data for submissions, swaps, power application and currency spending. It does not check the rule’s original conditions before every action. After interruption, the rule resumes from its unfinished action. It can continue after the original time window ends.

If an action is unavailable before any action completes, the rule stops. A later cycle can check its conditions again. After an earlier action completes, the runner can skip an unavailable action and continue. For example, after remembering a photo, the app can skip Boost if no target is available and still change phase. A request failure or unreadable data stops the rule for later continuation.

Before a swap, key or fill spend, the app records the pending action. If recording fails, it spends nothing. It counts an unknown spend against the scenario limit and checks the challenge later instead of repeating the spend. Unreadable data delays that check. If readable data cannot confirm the spend, the rule ends without its remaining actions. A rule set to **Every run while it holds** then waits for phase re-entry or progress reset. Other repeat modes retain their own restrictions.

If progress is damaged or a phase or in-progress rule was removed, scenario execution stops instead of silently restarting. Correct the plan or inspect the reset warning. A failed save of reset state means the reset did not take effect.

**Reset scenario…** clears progress and spending counters. Completed rules become eligible again. A reset can repeat spending, including an action with an unknown outcome. Resetting every challenge affects all their plans.

On Android, normal builds let the background service own scenario execution. Failure to load progress into the app window does not establish corruption. Reopen or let it retry before resetting. If the service cannot read progress, it pauses plans and retries on later cycles.

## Inspect or reset from the card

Open the challenge card and inspect its scenario line. Open the card’s details to read the current phase, last problem and available recovery controls.

1. Read the problem before changing the plan.
2. To correct the saved plan, open **Settings → Scenarios**, find it and click **Edit**. Save the correction with **Save scenario**.
3. For unreadable progress for this challenge, or a rule stopped after an unknown spend, use **Reset scenario…** when offered.
4. If the complete progress store is unreadable, the card instead offers **Reset every challenge’s progress…**. This clears progress for every challenge.
5. Read the repeated-spend warning before confirming **Reset**.

A normal or completed plan has no general GUI progress-reset button. A missing scenario, phase or unfinished rule does not by itself expose one. A temporary Android loading failure offers no reset.

A reset does not return spent resources or undo completed actions. It can make completed rules and uncertain spends eligible again. If the app reports that the reset could not be saved, nothing was reset. For a temporary failed Android progress read, allow another read or reopen the app before deciding that reset is needed.

## Related pages

[Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) · [Currency actions](EN-Currency-Actions) · [Photos and submission](EN-Photos-and-Submission)
