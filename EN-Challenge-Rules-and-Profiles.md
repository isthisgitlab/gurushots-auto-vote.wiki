# Challenge rules and profiles

[Home](Home) · [Latviski](LV-Challenge-Rules-and-Profiles)

A profile stores reusable settings. A challenge rule decides which recurring challenges inherit settings or a profile. A later recurrence has a different challenge ID, but its title or other challenge details can still match the rule.

This page follows the [version coverage](Home#version-coverage) listed on Home. The independent project is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Understand the setting layers

For a joined challenge, the first layer supplying a value wins:

1. The active scenario phase.
2. An explicit setting for this challenge.
3. Matching challenge rules, in saved order.
4. The global default.
5. The app’s built-in default.

A phase cannot change which scenario the challenge uses. A phase cannot set Scenario or Manual Only.

Rules resolve settings individually. One rule can supply exposure while another supplies auto-submit. A rule’s direct value is considered before its selected profile’s value.

Only one matching profile is inherited: the profile selected by the first matching rule that names an applicable profile. Later matching rules can still supply direct values for settings not already supplied.

Manual Only and Scenario are choices for individual challenges rather than global defaults. Without a challenge choice or an applicable rule or profile, Manual Only is off and no scenario is selected.

## Match a recurring challenge

Open **Settings → Challenge Rules**. A rule can combine:

| Condition | Meaning |
|---|---|
| Titles | Any listed title can match. Each title has its own **Is exactly**, **Starts with** or **Contains** mode. Matching ignores case. |
| Challenge tag | Matches a GuruShots challenge tag, not a photo tag. |
| Type | Matches the challenge type shown on the card, such as Flash or an exhibition. |
| Photo count | Matches the number of allowed submissions. The rule field accepts whole numbers 1–10, although current challenges allow at most four photos. |
| Runs at least / runs at most | Limits total start-to-end duration in hours. Positive values up to 2,000 hours are accepted. |
| Close time | Matches any listed `HH:MM` closing time in the app’s Timezone, on any date. |

All populated condition families must match. Title alternatives and close-time alternatives are each “any of these.” Blank fields impose no condition.

Missing start/end data prevents duration matching. Missing closing data prevents close-time matching. A rule without conditions matches nothing.

The optional rule name is only a display label. Naming a rule “Birds” does not make it match birds. A name-only rule is dropped on save.

## Add and edit a rule

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/rules.png)

1. Open the cog **Settings → Challenge Rules** and add a rule.
2. Give it a useful name, such as “Long exhibitions.”
3. Enter its conditions.
4. Choose a profile or set its direct behavior.
5. Move it to the intended position.
6. Click **Save**.

For the example, copy the exhibition type shown on its challenge card into **Type** and set **Runs at least** to 168 hours. It will not match a three-day exhibition.

Direct behavior can include auto-join, auto-submit, Manual Only, Scenario, Chosen Photos, chosen-only and chosen-order behavior, join timing and photo tags. Leave a field inherited when that rule should not decide it.

Selecting a rule in the dropdown opens its form. Use the arrows to move the selected rule. The removal control requires a second confirmation. Save to persist the changed rule list.

For a similar rule, add another rule and repeat the required conditions. Select the same profile when both rules should share voting, Boost or Turbo choices. The rule editor does not provide a rule-file import or export control.

## What rule order changes

Create two profiles: “Title exposure” sets Exposure to 60%, and “Exhibition exposure” sets Exposure to 80%. Leave Auto-Submit inherited in both profiles.

Suppose the saved rule order is:

1. An exact-title rule assigns “Title exposure.”
2. An exhibition rule assigns “Exhibition exposure” and directly enables Auto-Submit.
3. A four-photo rule directly disables Auto-Submit.

For a matching four-photo exhibition with that exact title, exposure is 60% and auto-submit is on. The first rule supplies the selected profile. The second rule’s profile is not selected, but its direct Auto-Submit value still applies because the first rule left that value inherited. The third rule cannot replace it.

If the exact-title rule does not match, the exhibition rule can supply its profile’s 80% exposure instead.

Setting exposure to 90% directly on this challenge beats those rules. An active scenario phase setting exposure to 40% then beats the 90% override while that phase lasts.

When the scenario leaves a phase, that phase’s values stop applying. If the next phase supplies a value, that value applies. Other fields use the remaining setting layers. The phase did not copy its values into saved challenge overrides.

Photo tags have an additional behavior: matching rule tags are merged into the effective must/should tag lists. Do not assume that one matching tag rule prevents later tag additions.

## Sort by default order

**Sort by default order** is a convenience, not an ongoing automatic priority system. Saving preserves the resulting order or your manual order.

The sort compares these priorities, highest first:

1. Rules with title patterns before rules without them.
2. Specificity score: weakest title mode, plus the number of other condition families.
3. Longest title pattern.
4. Presence of a photo-count condition.
5. Presence of a duration condition.
6. Presence of a close-time condition.
7. Presence of a type condition.
8. Presence of a challenge-tag condition.

Exact title contributes 3, starts-with 2 and contains 1. A rule with several title modes uses its weakest mode. Each other populated condition family contributes one.

Thus an exact-title rule and a starts-with rule with one additional class condition can tie on score. The longest title and subsequent comparisons decide. Fully tied rules keep their previous relative order.

After sorting, reselect a rule before editing it. The editor clears the selection.

## Join timing is one group

The three join timing values are not independently assembled from different rules. The first source supplying any join timing field supplies the group. Explicit 0 counts as supplied.

Within that group, the first positive timing wins: after-start, then percent elapsed, then before-end.

For example, a higher rule with percent elapsed explicitly 0 prevents a lower rule’s 75% wait from being inherited. All-zero timing means no timing restriction.

A broad auto-join rule can also bypass the general type/tag filters. Read the join guide before enabling auto-join across a whole class.

## Create and revise profiles

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/profiles.png)

Open **Settings → Profiles**. The selector shows each profile’s name and number of stored values. A star marks a built-in intent profile. Available built-in intents include **Just Participate**, **Finish Strong** and **Max Exposure**. Inspect their actual values before using them.

To create a separate profile:

1. Select an existing profile as a starting point.
2. Enable the per-challenge settings you want that profile to set.
3. Enter a different name under **Save as new profile**.
4. Save it.

The selected original remains unchanged when you save under a different new name. Saving under an existing name can overwrite it, with confirmation.

For an existing profile, **Save profile** saves changes and **Discard changes** restores its saved form. Both are available when the form has unsaved changes. Switching away from edits offers Discard changes or Keep editing.

Some profile fields apply only to individual challenges and have no global default. If the profile leaves such a field inherited, the form shows the app’s built-in choice. Manual Only can be enabled by a profile; removing that profile choice restores inheritance rather than forcing Manual Only off against another matching rule.

Profile names are trimmed and compared without case differences. Empty names, reserved names and invalid values are rejected. An empty profile is allowed. A save can also be refused when its assigned rules conflict with known manual challenge settings.

## Apply, inherit or remove a profile

Assigning a profile through a rule keeps it inherited. Editing that profile can affect every matching challenge.

Open a challenge card’s cog and find **Profiles**.

1. Select the saved profile.
2. Click **Apply**.
3. Review the values shown below.
4. Click **Save** to save the challenge’s changes.

Applying a profile this way sets values for that challenge. It is different from inheriting a profile through a recurring rule.

To save the challenge’s current choices for reuse, enter a profile name and click **Save current as profile**. Review the confirmation when replacing an existing profile.

The global Profiles tab does not offer deletion. The profile controls inside a challenge’s settings do: select a profile, click **Delete**, and confirm with **Confirm delete?**. Deleting it removes its assignments from rules but keeps those rules’ tags and direct settings.

For example, apply “Title exposure” to one challenge, inspect its Exposure value, and save. If the goal is to affect each future recurrence instead, select that profile in a matching challenge rule. Review broad rules before saving because they can enable automatic submissions or spending.

## Related pages

[Joining challenges](EN-Joining-Challenges) · [Scenarios](EN-Scenarios) · [Photo and joining settings](EN-Settings-Photos-and-Joining) · [Voting settings](EN-Settings-Voting)
