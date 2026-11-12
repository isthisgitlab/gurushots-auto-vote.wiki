# Challenge rules and profiles

[Home](Home) · [Latviski](LV-Challenge-Rules-and-Profiles)

A profile stores reusable settings. A challenge rule decides which recurring challenges inherit settings or a profile. Unlike a one-off challenge ID, title and class conditions can match a later rotation.

This page covers **1.15.8-beta.0**. Stable **1.15.7** can differ. The independent project is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Understand the setting layers

For a joined challenge, the first layer supplying a value wins:

1. The active scenario phase.
2. An explicit setting for this challenge.
3. Matching challenge rules, in saved order.
4. The global default.
5. The schema default.

The scenario assignment itself is not overlaid by a phase. A phase cannot set Scenario or Manual Only.

Rules resolve settings individually. One rule can supply exposure while another supplies auto-submit. A rule’s direct value is considered before its selected profile’s value.

Only one matching profile is inherited: the profile selected by the first matching rule that names an applicable profile. Later matching rules can still supply direct values for settings not already supplied.

A challenge-only setting, such as Manual Only or Scenario, has no operative global value. It starts from its schema default unless a challenge setting or applicable rule/profile supplies it.

## Match a recurring challenge

Open **Settings → Challenge Rules**. A rule can combine:

| Condition | Meaning |
|---|---|
| Titles | Any listed title can match. Each title has its own **Is exactly**, **Starts with** or **Contains** mode. Matching ignores case. |
| Challenge tag | Matches a GuruShots challenge tag, not a photo tag. |
| Type | Matches the challenge type, such as `flash` or `exhibition`. |
| Photo count | Matches the number of allowed submissions. The rule field accepts whole numbers 1–10, although current challenges allow at most four photos. |
| Runs at least / runs at most | Limits total start-to-end duration in hours. Positive values up to 2,000 hours are accepted. |
| Close time | Matches any listed `HH:MM` closing time in the app’s Timezone, on any date. |

All populated condition families must match. Title alternatives and close-time alternatives are each “any of these.” Blank fields impose no condition.

Missing start/end data prevents duration matching. Missing closing data prevents close-time matching. A rule without conditions matches nothing.

The optional rule name is only a display label. Naming a rule “Birds” does not make it match birds. A name-only rule is dropped on save.

## Add and edit a rule

1. Open Challenge Rules and add a rule.
2. Give it a useful name, such as “Long exhibitions.”
3. Enter its conditions.
4. Choose a profile or set its direct behavior.
5. Move it to the intended position.
6. Save the settings.

For the example, use type `exhibition` and a minimum duration of 168 hours. It will not match a three-day exhibition.

Direct behavior can include auto-join, auto-submit, Manual Only, Scenario, Chosen Photos, chosen-only and chosen-order behavior, join timing and photo tags. Leave a field inherited when that rule should not decide it.

Selecting a rule in the dropdown opens its form. Use the arrows to move the selected rule. The removal control requires a second confirmation. Save to persist the changed rule list.

There is no need to copy a whole settings collection for a similar rule. Add another rule and repeat only the conditions or direct fields it needs. For portable copies, use rule export/import through the CLI.

## What rule order changes

Create two profiles: “Title exposure” sets Exposure to 60%, and “Exhibition exposure” sets Exposure to 80%. Leave Auto-Submit inherited in both profiles.

Suppose the saved rule order is:

1. An exact-title rule assigns “Title exposure.”
2. An exhibition rule assigns “Exhibition exposure” and directly enables Auto-Submit.
3. A four-photo rule directly disables Auto-Submit.

For a matching four-photo exhibition with that exact title, exposure is 60% and auto-submit is on. The first rule supplies the selected profile. The second rule’s profile is not selected, but its direct Auto-Submit value still applies because the first rule left that value inherited. The third rule cannot replace it.

If the exact-title rule does not match, the exhibition rule can supply its profile’s 80% exposure instead.

Setting exposure to 90% directly on this challenge beats those rules. An active scenario phase setting exposure to 40% then beats the 90% override while that phase lasts.

When leaving a scenario phase, ordinary inheritance returns. The phase did not copy its values into saved challenge overrides.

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

Open **Settings → Profiles**. The selector shows each profile’s name and number of stored values. A star marks a built-in intent profile. Available built-in intents include **Just Participate**, **Finish Strong** and **Max Exposure**. Inspect their actual values before using them.

To create a separate profile:

1. Select an existing profile as a starting point.
2. Enable the per-challenge settings you want that profile to set.
3. Enter a different name under **Save as new profile**.
4. Save it.

The selected original remains unchanged when you save under a different new name. Saving under an existing name can overwrite it, with confirmation.

For an existing profile, **Save profile** saves changes and **Discard changes** restores its saved form. Both are available when the form has unsaved changes. Switching away from edits offers Discard changes or Keep editing.

A challenge-only field displays its schema default when inherited. For fields supported only as an enabled override, turning them off removes that profile value rather than storing false.

Profile names are trimmed and compared without case differences. Empty names, reserved names and invalid values are rejected. An empty profile is allowed. A save can also be refused when its assigned rules conflict with known manual challenge settings.

## Apply, inherit or remove a profile

Assigning a profile through a rule keeps it inherited. Editing that profile can affect every matching challenge.

Applying a profile to one challenge through its profile control or CLI creates that challenge’s selected values. Treat this as a deliberate change to the challenge, rather than assuming it will behave like rule inheritance.

The Profiles tab does not provide a delete button. The CLI supports deletion. Deleting a profile removes its rule assignments but preserves those rules’ tags and direct settings.

Use these commands with your own challenge ID and profile name:

```text
gurucli list-profiles
gurucli save-profile "Late exhibitions" --challenge=<id>
gurucli apply-profile "Late exhibitions" --challenge=<id>
gurucli delete-profile "Late exhibitions"
gurucli title-profile --challenge=<id>
gurucli list-title-rules
gurucli export-title-rules rules.json
gurucli import-title-rules rules.json --yes
```

`list-profiles`, `title-profile` and `list-title-rules` inspect configuration. Saving, applying, deleting and importing change it. Export writes a local file. Inspect an imported rule set before authorizing it: broad rules can enable spending.

## Related pages

[Joining challenges](EN-Joining-Challenges) · [Scenarios](EN-Scenarios) · [Photo and joining settings](EN-Settings-Photos-and-Joining) · [Voting settings](EN-Settings-Voting)
