# Currency actions

[Home](Home) · [Latviski](LV-Currency-Actions)

Keys unlock Boost, swaps replace entered photos, fills restore exposure and coins can unlock challenges that require them for joining. Each uses a different balance. Applying an available Boost and applying a won Turbo use those challenge powers, rather than a fill.

This page follows the [version coverage](Home#version-coverage) listed on Home. The independent project is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run one voting instance.

## Inspect balances before spending

On the main screen, inspect the currency balances for keys, swaps, fills and coins before spending. The spending confirmation also lets you review the relevant balance when it is available.

An unreadable balance is not a balance of zero or permission to spend. Automatic spending refuses when it cannot establish the needed balance.

Automatic key, swap and exposure-fill rules are off by default. Open **Settings → Core → Keys, Swaps & Fills** to review their switches, conditions, limits and reserves, then click **Save**. Mission fills and scenario actions are separate possible spending routes. Joining with coins has separate coin caps.

## Unlock Boost with a key

A key can unlock a locked or missed Boost when GuruShots offers that action.

Unlocking does not itself apply Boost to a photo. Ordinary automatic application still depends on Auto-Apply Boost and **Key-Unlocked Boost Time**. A zero application time can therefore leave an unlocked Boost unapplied through that route.

To unlock manually, inspect the challenge’s key action and confirm its spend. Automatic key use additionally requires its timing rule and key reserve.

Example: keep a reserve of two keys and enable automatic key use near close. With three keys, one can be spent. With two, automatic use waits. Manual use can cross that reserve.

## Swap an entered photo

A swap replaces an existing entry with another eligible photo. It spends a swap. It is different from submitting to an empty slot.

Votes, Boost, Turbo and a Guru’s Pick stay with the photo. They do not transfer to the replacement. Swapping out a strong photo can therefore remove its contribution from the active entries.

Automatic target selection uses the configured slot, or the entry with fewest votes when that option is enabled. Slot 0 means the last entry. With protected entries disallowed, slot selection searches backward for an eligible target.

By default automatic swapping protects Boosted, Turbo and known Guru-picked entries, as well as relevant pending pinned targets. **Allow Swapping Boosted, Turbo or Guru-Picked Entries** relaxes that protection. Detection of a Guru’s Pick depends on available server information.

**Swap Only Below Votes** is a strict ceiling. A ceiling of 100 permits an entry with 99 votes, but not one with 100. Zero removes this vote test.

Automatic replacement selection ranks chosen photos first. With a chosen list and Submit Only active, it does not spend when no usable chosen replacement remains. Automatic swaps avoid bringing a previously removed photo back into the same challenge.

## Swap back deliberately

The card can offer to swap a recorded original photo back. This spends another swap and still depends on the photo and challenge allowing the action.

A swap-back record is not a reservation. The removed photo can become unavailable. Check the target and replacement before confirming.

Scenario swaps differ from ordinary automatic swaps. A scenario can remember a removed photo by name and explicitly request it later. A scenario refuses a Guru-picked swap target only when that selector enables Skip boosted/turbo entries. Slot and Memory do not offer this option.

## Spend a fill on exposure

A fill raises exposure to 100%. It does not submit a photo and does not add an entry slot.

Manual fill use can spend whenever the challenge permits it. The automatic exposure rule is more selective:

1. Its switch and timing conditions must allow the action.
2. Exposure must be below the configured fill threshold.
3. Available voting must be unable to reach that threshold.
4. The reserve and automatic count limit must permit spending.

For example, with a threshold of 50%, exposure at 40% does not justify a fill if voting can reach 65%. It can justify one if readable voting data shows that voting cannot reach 50%.

If the app cannot retrieve or read the photos available for voting, that does not mean voting cannot help. Automatic filling does not spend on that assumption.

Mission fills intentionally follow a different rule. They can spend below 100% to advance a mission even when voting would help. Scenario fills follow the plan’s conditions and spending limits.

## Understand timing and reserves

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/currency.png)

For each automatic currency action, all nonzero timing conditions must hold:

- enough time has passed since the start;
- the challenge is within the specified time before close;
- enough of its total duration has elapsed.

This differs from join timing, where only one alternative wins.

The global reserves for keys, swaps and fills default to 0. Automatic spending, including scenario spending and mission fills, keeps the corresponding balance at or above the reserve. Manual spending from the card can bypass these automatic reserves.

An automatic count limit is not an account-wide budget. Swap and fill limits belong to a challenge or scenario, while reserves protect the account’s remaining resources.

## Counts and uncertain outcomes

With server swap history available, **Max Swaps In This Challenge** counts that history, including manual swaps. Without it, the local fallback counts only the app’s ordinary automatic swaps. Manual and scenario swaps are not included in that fallback count.

**Max Auto Fills In This Challenge** counts ordinary automatic exposure fills. It does not cap mission fills or scenario fills.

An automatic spend with no usable answer can still have happened. If the app records that automatic spend, it keeps the spend in the count even without a usable answer. Unreadable local counts prevent spending that depends on them. Deleting those records starts counts over and can permit additional spending.

Check GuruShots before repeating an unclear manual action. An error message is not proof that the server did nothing.

## Spend from the challenge card

Open the challenge card so the photo actions are visible. Controls appear only when the challenge offers the action and the app has the information needed to offer it.

### Unlock or fill exposure

1. For a key, click **Unlock**. For a fill, click **Fill exposure**.
2. Read the confirmation, including the resource being spent and the available balance.
3. Confirm only if you want that spend now.
4. Check the updated challenge before repeating an action with an uncertain result.

Unlock spends a key without applying Boost. Fill exposure spends a fill and raises exposure to 100%; it does not submit a photo.

### Choose a replacement photo

1. Click **Swap** beside the photo to replace.
2. Inspect the proposed replacement. Use **Choose another photo…** to open the library chooser when you want a different one.
3. In the chooser, load or search your photos, select one, and click **Use this photo**.
4. Review the current and replacement photos and the resource warning, then confirm the swap.

For example, replacing the third entry means opening Swap beside the third photo, not changing the automatic slot setting. Choosing a replacement is not yet the spend; the confirmation authorizes it.

### Restore a recorded original

If **Swap back** is offered beside the current replacement photo, click it to review the original and the cost. Confirm only after checking both photos. This uses another swap. The offer does not guarantee that the original is still eligible.

To use an available Boost or won Turbo, use **🚀 Boost** or **⚡ Turbo** beside the intended photo. Those actions use the challenge’s power. They do not unlock it with a key or spend coins for joining. For coin spending and recovery, see [Joining challenges](EN-Joining-Challenges).

## Related pages

[Currency, mission and notification settings](EN-Settings-Currency-Missions-and-Notifications) · [Joining challenges](EN-Joining-Challenges) · [Missions and rewards](EN-Missions-and-Rewards) · [Scenarios](EN-Scenarios)
