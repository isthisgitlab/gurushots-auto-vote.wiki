# Boost and Turbo settings

[Home](Home) · [Latviski](LV-Settings-Boost-and-Turbo)

These settings control when Boost and Turbo are applied, which photos receive them and whether a fresh photo is attempted. Turbo earning is separate from application, and key spending is separate from Boost application.

This guide follows the current development version. See [version coverage](Home#version-coverage) before comparing it with your installed release.

## Scope and value conventions

These duration values also accept finite fractions of a second. For example, `boostFreshEntryWait=180.5` means 180.5 seconds. The interface displays durations in hours and minutes.

Every Boost setting and every Turbo setting below supports a global default and per-challenge values, except **Play Snap without the vision model**, which is global.

For a challenge with an active scenario, a phase's setting has highest priority. Below it come the challenge's explicit value, matching rule/profile values, the global default and the schema default.

Boolean values accept `true` or `false`. Duration fields use non-negative seconds in stored values; the UI presents time controls. The basic Boost/Turbo duration validators do not specify a maximum. A positive duration is not restricted to the final hour.

For `boostTime`, `keyUnlockedBoostTime` and `turboTime`, zero disables that ordinary application route. For `boostFreshEntryWait`, zero removes the age wait. These meanings differ from an exposure target of zero, which follows its trigger.

## Boost timing and exposure preparation

| Current UI label and key | Default; bounds | Explanation and example |
|---|---|---|
| **Auto-Apply Boost** — `autoBoost` | `true`; boolean. | Enables ordinary application of an available Boost. It does not enable key spending. Example: leave it on to use a free timer-based Boost near its expiry. |
| **Boost Time** — `boostTime` | 3600 seconds, 1 hour; non-negative seconds. | Applies a timer-based Boost when its own remaining lifetime is within this interval. `0` disables this route. Example: expiry 16:00 and value 1800 makes it due from 15:30. |
| **Key-Unlocked Boost Time** — `keyUnlockedBoostTime` | 900 seconds, 15 minutes; non-negative seconds. | Uses challenge close for a Boost without its own expiry countdown. `0` disables this route. Example: close 20:00 and value 1800 makes an already unlocked Boost due from 19:30. It does not unlock the Boost. |
| **Fill Exposure Before Boost** — `voteBeforeBoost` | `false`; boolean. | Enables voting toward 100% before ordinary Boost application. It spends votes, not fill currency. Requires Auto-Apply Boost, an available Boost and a positive timing value for its kind. Example: enable to prepare exposure before a planned Boost. |
| **Fill Before Boost Lead** — `voteBeforeBoostLeadMin` | 15 minutes; 1–59 minutes, fractional values allowed. | Length of that lead window. Zero is not allowed. Example: a 15-minute lead ahead of a 15:00 Boost opens at 14:45 and ends just before 15:00. |

The two Boost timing fields follow different clocks. Changing one does not replace the other.

Pre-Boost voting wins over a voting pause and scheduled-only voting, but it does not defeat Only Boost Mode, Manual Only or an earlier last-minute-only block. It does not postpone Boost until exposure is full.

### Example: a key-unlocked evening Boost

For a challenge closing at 20:00, use Key-Unlocked Boost Time 900, enable pre-Boost voting and keep its lead at 15 minutes.

Once the Boost is available, voting can prepare exposure from 19:30 until just before 19:45. Boost becomes due at 19:45. Unlock it separately, manually or through an enabled key rule. If it is still locked, the pre-Boost preparation is not an active available-Boost window.

## Boost target and fresh-photo options

| Current UI label and key | Default; bounds | Explanation and example |
|---|---|---|
| **Boost Entry** — `boostImageIndex` | 1; integer 0–4. | Preferred entry slot. `0` means the last entry. Example: 2 starts selection at the second photo; a Turbo conflict can make the picker choose another usable entry. A usable Boost pin wins. |
| **Boost a Freshly Submitted Photo** — `boostNewSubmit` | `false`; boolean. | Attempts a fresh photo when Boost is due, even with ordinary Auto-Submit off. Requires a free slot and eligible photo. Example: reserve an empty slot for a late Boost photo. |
| **Boost a Freshly Submitted Photo Only on Conflict** — `boostNewSubmitOnConflict` | `false`; boolean. | Attempts a fresh photo only when existing entries conflict with Turbo or its reservation. Example: use it when your only entered photo is already reserved for Turbo. The always-fresh option takes precedence. |
| **Submit the Photo Pinned for Boost When Boost Is Due** — `boostPinnedSubmit` | `true`; boolean. | Can submit a missing Boost-pinned photo if it is in Chosen Photos and a slot is free. Example: keep the pinned photo in Chosen Photos while reserving a free slot. It does not swap another photo out. |
| **Wait Before Boosting a New Photo** — `boostFreshEntryWait` | 180 seconds, 3 minutes; non-negative seconds. | Holds a newly observed target before Boost. `0` means no wait. Example: a photo observed at 15:00 can wait until 15:03, unless that would leave less than 60 seconds before the Boost deadline. |

A valid own pin takes priority over fresh-photo modes. A missing Boost-pinned photo waits unless the pinned-submission path can submit it. A Boost-pinned photo carrying Turbo does not redirect the Boost to another photo.

When a fresh-photo attempt is unavailable, the app can fall back to a valid existing target. It cannot manufacture an empty slot or put Boost on a Turbo photo. A successfully submitted pending Boost photo is remembered while its wait runs.

### Example: keep Boost and Turbo separate

Pin the first photo for Turbo and leave an empty slot. Turn on Boost's conflict-only fresh-photo option. If no existing entry can take Boost when it is due, the app attempts another photo.

This plan depends on a free slot and an eligible candidate. In a one-photo challenge it cannot create a second entry. Pinning Boost and Turbo to two different entered photos is a more direct choice when both are already present.

## Boost before desktop sleep

| Current UI label and key | Default; bounds | Explanation and example |
|---|---|---|
| **Boost Before Sleep** — `boostOnSleep` | `true`; boolean; per challenge, effective on desktop. | While automatic voting runs, attempts an available Boost early if it would become due within 30 minutes. Example: a due time 20 minutes away can be brought forward when you put the computer to sleep. |

The sleep attempt does not submit a fresh photo and skips the ordinary fresh-entry wait. Pins, conflicts and applicable uncertainty protection still matter. It is best effort because the machine can lose network access before a reply arrives.

Turning this off does not remove the quit warning for a Boost due within 60 minutes. Neither feature makes the sleeping computer run future cycles.

## Turbo earning and application

| Current UI label and key | Default; bounds | Explanation and example |
|---|---|---|
| **Auto-Earn Turbo** — `autoTurbo` | `true`; boolean. | Plays a recognized available game or resumes one. It is not gated by Turbo Apply Time. Example: earn at noon and retain the win for later application. |
| **Auto-Apply Turbo** — `useTurbo` | `false`; boolean. | Enables ordinary application of a won Turbo. Example: turn it on to use a won Turbo in the final 2 hours. Earning alone does not enable this. |
| **Turbo Apply Time** — `turboTime` | 7200 seconds, 2 hours; non-negative seconds. | Application interval before challenge close. `0` disables the ordinary route. Example: 3600 with a 20:00 close permits ordinary application from 19:00. |
| **Turbo Entry** — `turboImageIndex` | 1; integer 0–4. | Preferred entry slot; `0` means last. Example: 2 starts at the second entry. Boost and live Boost reservations can redirect selection. A usable own Turbo pin wins. |
| **Turbo a Freshly Submitted Photo** — `turboNewSubmit` | `false`; boolean. | Attempts a new eligible photo when Turbo is due. Requires a free slot. Example: hold an empty slot for a late Turbo photo without enabling ordinary Auto-Submit. |
| **Turbo a Freshly Submitted Photo Only on Conflict** — `turboNewSubmitOnConflict` | `false`; boolean. | Attempts a new photo only when existing targets conflict with Boost or its reservation. Example: create a second target when the only existing photo has Boost. The always-fresh option takes precedence. |
| **Play Snap without the vision model** — `snapYesWithoutModel` | `false`; boolean; global. | Allows model-free Snap answers when no usable vision model is available: Yes for photo questions and the highest rating for scored videos. Example: a lite-build user can deliberately enable this fallback instead of leaving Snap unplayed. It does not verify subject accuracy. |

A Turbo pin is absolute: an absent photo means wait, and a pinned photo with Boost means no application. Turbo does not have the Boost pinned-submission option or its fresh-photo wait setting.

Snap is not played by the Android headless service. Opening the app can provide the separate app-side opportunity to play. Automatic passes normally limit answering to one Snap game per pass. Unsupported or unavailable games do not become playable merely because the application time has arrived.

### Example: earn early and apply late

Leave Auto-Earn Turbo on, enable Auto-Apply Turbo and set Turbo Apply Time to 7200. In a challenge closing at 20:00, a Turbo earned at noon waits until the final 2-hour window.

If Save Turbos for Missions is also on, earning can wait for a mission or until one hour before the application window. In this example that fallback earning point is 17:00. The mission option is global, defaults off and is documented in [Missions and rewards](EN-Missions-and-Rewards).

## Shared subject protection

This setting belongs to **Auto-Submit**, but it affects both action families.

| Current UI label and key | Default; bounds; scope | Explanation and example |
|---|---|---|
| **Protect uncertain auto-submitted photos** — `protectUncertainAutoSubmits` | `true`; boolean; global default with per-challenge values. | Avoids some automatic resource use on an automatically submitted photo without convincing subject evidence. Example: an unpinned uncertain photo can be skipped for ordinary Turbo rather than using the won resource on it. |

This is subject uncertainty after submission, not uncertainty about whether a network request succeeded.

Visual rejection can supply the weak-evidence signal. Without visual evidence, the recorder also checks semantic and subject-tag evidence. Model abstention or a lite build therefore does not guarantee an exemption. Chosen photos and manual submissions are exempt.

The exceptions differ:

| Action | When this uncertainty guard does not skip the target |
|---|---|
| Boost | The target is pinned, taken at the other reservation's release, timer-available, or inside the challenge's emergency window. |
| Turbo | The target is pinned or inside the challenge's emergency window. |

Turning protection off removes this particular guard, not photo eligibility, target conflicts or pin restrictions.

## Emergency overrides and zero values

**Emergency Submit** (`emergencySubmit`) belongs to Auto-Submit. Its default is 300 seconds, or 5 minutes, before challenge close. It accepts non-negative seconds without a schema maximum; `0` disables the emergency window. It supports global defaults and per-challenge values.

It can submit missing photos and apply an available Boost or won Turbo even when the ordinary application switch is off or its time is zero. Example: Auto-Apply Turbo off does not preserve a won Turbo through an enabled final 5-minute emergency window.

An emergency still cannot put Boost and Turbo on the same photo or redirect an absolute own pin. Manual Only blocks automatic emergency work too.

For a plan with no automatic application, review all of these together:

1. Disable the ordinary Boost and Turbo application switches as appropriate.
2. Set Emergency Submit to zero if you also want no emergency application or emergency photo submission.
3. Inspect assigned scenarios for explicit Boost, Turbo or unlock actions.

Setting the emergency interval no longer than the last-minute period keeps it within the period normally checked at the faster cadence. Compare their units: emergency time is stored in seconds; Last Minute Threshold is in minutes.

## Missions, manual actions and spending

**Use Boosts for Missions**, global and off by default, can bring an available Boost forward without spending a new key. It requires Auto-Apply Boost and a positive timing value for that kind of Boost.

**Save Turbos for Missions**, global and off by default, delays starting an earnable Turbo game. It does not enable automatic application.

Key unlocks, swaps and exposure fills have separate enable switches, timing conditions and reserve policies. Fresh-photo submission is not spending a fill. Explicit manual spending can bypass automatic reserve rules.

Manual application asks to use a resource now, rather than waiting for ordinary automatic timing. A pin only chooses the future photo. Review the action and target before confirming.

## Related pages

[Boost](EN-Boost) · [Turbo](EN-Turbo) · [Voting settings](EN-Settings-Voting) · [Photos and joining settings](EN-Settings-Photos-and-Joining) · [Currency, missions and notification settings](EN-Settings-Currency-Missions-and-Notifications) · [Scenarios](EN-Scenarios)
