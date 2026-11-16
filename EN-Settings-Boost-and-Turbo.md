# Boost and Turbo settings

[Home](Home) · [Latviski](LV-Settings-Boost-and-Turbo)

These settings control when Boost and Turbo are applied, which photos receive them and whether a fresh photo is attempted. Turbo earning is separate from application, and key spending is separate from Boost application.

This page follows the [version coverage](Home#version-coverage) listed on Home.

## Scope and value conventions

Open **Settings → Core → Boost** or **Settings → Core → Turbo**. For a single challenge, open its own settings. Change the switches and fields below, then click **Save**. Click **Start Auto Vote** on the main screen to run automatic cycles.

Every Boost setting and every Turbo setting below supports a global default and per-challenge values, except **Play Snap without the vision model**, which is global.

For a challenge with an active scenario, a phase's setting has highest priority. Below it come the challenge's explicit value, matching rule/profile values, the global default and the built-in default.

Turn switches on or off. Enter durations as whole hours and minutes, using 0–59 in the minutes field. These duration controls have no displayed upper hours limit. For a half-hour, choose 0 hours and 30 minutes.

For **Boost Time**, **Key-Unlocked Boost Time** and **Turbo Apply Time**, choose 0 hours and 0 minutes to disable the corresponding ordinary application route. For **Wait Before Boosting a New Photo**, the same choice removes the wait. An exposure target of zero instead follows its trigger.

## Boost timing and exposure preparation

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/boost.png)

| Setting | Default; bounds | Explanation and example |
|---|---|---|
| **Auto-Apply Boost** | On; switch. | Enables ordinary application of an available Boost. It does not enable key spending. Example: leave it on to use a free timer-based Boost near its expiry. |
| **Boost Time** | 1 hour; whole hours and minutes starting at zero. | Uses the Boost's own expiry. For expiry at 16:00, choose 0 hours and 30 minutes to make it due from 15:30. Both fields at zero disable this ordinary route. |
| **Key-Unlocked Boost Time** | 0 hours and 15 minutes; whole hours and minutes starting at zero. | Uses challenge close for an already unlocked Boost. For close at 20:00, choose 0 hours and 30 minutes to make it due from 19:30. Both fields at zero disable this ordinary route. It does not unlock Boost. |
| **Fill Exposure Before Boost** | Off; switch. | Enables voting toward 100% before ordinary Boost application. It spends votes, not fill currency. Requires Auto-Apply Boost, an available Boost and a positive timing value for its kind. Example: enable to prepare exposure before a planned Boost. |
| **Fill Before Boost Lead** | 15 minutes; whole minutes 1–59. | Length of that lead window. Zero is not allowed. Example: a 15-minute lead ahead of a 15:00 Boost opens at 14:45 and ends just before 15:00. |

The two Boost timing fields follow different clocks. Changing one does not replace the other.

Pre-Boost voting wins over a voting pause and scheduled-only voting, but it does not defeat Only Boost Mode, Manual Only or an earlier last-minute-only block. It does not postpone Boost until exposure is full.

### Example: a key-unlocked evening Boost

Open **Settings → Core → Boost**. For a challenge closing at 20:00, set **Key-Unlocked Boost Time** to 0 hours and 15 minutes, turn on **Fill Exposure Before Boost**, leave **Fill Before Boost Lead** at 15 and click **Save**.

Once the Boost is available, voting can prepare exposure from 19:30 until just before 19:45. Boost becomes due at 19:45. Unlock it separately, manually or through an enabled key rule. If it is still locked, the pre-Boost preparation is not an active available-Boost window.

## Boost target and fresh-photo options

| Setting | Default; bounds | Explanation and example |
|---|---|---|
| **Boost Entry** | 1; integer 0–4. | Preferred entry slot. `0` means the last entry. Example: 2 starts selection at the second photo; a Turbo conflict can make the picker choose another usable entry. A usable Boost pin wins. |
| **Boost a Freshly Submitted Photo** | Off; switch. | Attempts a fresh photo when Boost is due, even with ordinary Auto-Submit off. Requires a free slot and eligible photo. Example: reserve an empty slot for a late Boost photo. |
| **Boost a Freshly Submitted Photo Only on Conflict** | Off; switch. | Attempts a fresh photo only when existing entries conflict with Turbo or its reservation. Example: use it when your only entered photo is already reserved for Turbo. The always-fresh option takes precedence. |
| **Submit the Photo Pinned for Boost Automatically** | On; switch. | Submits an eligible missing Boost-pinned chosen photo at the next due Auto-Submit, or when Boost is due if that comes first. It needs a free slot and does not swap another photo out. Boost timing and the fresh-photo wait still apply. While the photo can still be submitted, Auto-Submit keeps the last free slot for it. Example: keep the pinned photo in Chosen Photos while reserving a free slot. |
| **Wait Before Boosting a New Photo** | 0 hours and 3 minutes; whole hours and minutes starting at zero. | Delays Boost for a newly observed photo. Both fields at zero remove the wait. For example, a photo observed at 15:00 can wait until 15:03, unless that would leave less than one minute before the Boost deadline. |

A valid photo you pinned for Boost takes priority over fresh-photo modes. A missing Boost-pinned photo waits unless the pinned-submission path can submit it. A Boost-pinned photo carrying Turbo does not redirect the Boost to another photo.

When a fresh-photo attempt is unavailable, the app can fall back to a valid existing target. It cannot manufacture an empty slot or put Boost on a Turbo photo. A successfully submitted pending Boost photo is remembered while its wait runs.

### Example: keep Boost and Turbo separate

Pin the first photo for Turbo and leave an empty slot. Turn on Boost's conflict-only fresh-photo option. If no existing entry can take Boost when it is due, the app attempts another photo.

This plan depends on a free slot and a photo that meets the challenge's entry requirements. In a one-photo challenge it cannot create a second entry. Pinning Boost and Turbo to two different entered photos is a more direct choice when both are already present.

## Boost before desktop sleep

| Setting | Default; bounds | Explanation and example |
|---|---|---|
| **Boost Before Sleep** | On; switch; per challenge, effective on desktop. | While automatic voting runs, attempts an available Boost early if it would become due within 30 minutes. Example: a due time 20 minutes away can be brought forward when you put the computer to sleep. |

The sleep attempt does not submit a fresh photo and skips the ordinary fresh-entry wait. The app still respects pins, Boost and Turbo conflicts, and the applicable protection for photos whose match to the challenge subject is uncertain. It is best effort because the machine can lose network access before a reply arrives.

Turning this off does not remove the quit warning for a Boost due within 60 minutes. Neither feature makes the sleeping computer run future cycles.

## Turbo earning and application

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/turbo.png)

| Setting | Default; bounds | Explanation and example |
|---|---|---|
| **Auto-Earn Turbo** | On; switch. | Plays a recognized available game or resumes one. It is not gated by Turbo Apply Time. Example: earn at noon and retain the win for later application. |
| **Auto-Apply Turbo** | Off; switch. | Enables ordinary application of a won Turbo. Example: turn it on to use a won Turbo in the final 2 hours. Earning alone does not enable this. |
| **Turbo Apply Time** | 2 hours and 0 minutes; whole hours and minutes starting at zero. | Uses the time before challenge close. For close at 20:00, choose 1 hour and 0 minutes to allow ordinary application from 19:00. Both fields at zero disable this ordinary route. |
| **Turbo Entry** | 1; integer 0–4. | Preferred entry slot; `0` means last. Example: 2 starts at the second entry. Boost and live Boost reservations can redirect selection. A usable photo you pinned for Turbo takes priority. |
| **Turbo a Freshly Submitted Photo** | Off; switch. | Attempts a new eligible photo when Turbo is due. Requires a free slot. Example: hold an empty slot for a late Turbo photo without enabling ordinary Auto-Submit. |
| **Turbo a Freshly Submitted Photo Only on Conflict** | Off; switch. | Attempts a new photo only when existing targets conflict with Boost or its reservation. Example: create a second target when the only existing photo has Boost. The always-fresh option takes precedence. |
| **Play Snap without the vision model** | Off; switch; global. | Allows model-free Snap answers when no usable vision model is available: Yes for photo questions and the highest rating for scored videos. Example: a lite-build user can deliberately enable this fallback instead of leaving Snap unplayed. It does not verify subject accuracy. |

A Turbo pin is absolute: an absent photo means wait, and a pinned photo with Boost means no application. Turbo does not have the Boost pinned-submission option or its fresh-photo wait setting.

Snap is not played during Android background voting. Opening the app can provide the separate app-side opportunity to play. Automatic passes normally limit answering to one Snap game per pass. Unsupported or unavailable games do not become playable merely because the application time has arrived.

### Example: earn early and apply late

Open **Settings → Core → Turbo**. Leave **Auto-Earn Turbo** on, turn on **Auto-Apply Turbo**, set **Turbo Apply Time** to 2 hours and 0 minutes, then click **Save**. In a challenge closing at 20:00, a Turbo earned at noon waits until the final two-hour window.

If Save Turbos for Missions is also on, earning can wait for a mission or until one hour before the application window. In this example that fallback earning point is 17:00. The mission option is global, defaults off and is documented in [Missions and rewards](EN-Missions-and-Rewards).

## Shared subject protection

Open **Settings → Entries → Auto-Submit** for **Protect uncertain auto-submitted photos**. Leave the switch on for the protection below or turn it off to stop applying this protection, then click **Save**.

| Setting | Default; bounds; scope | Explanation and example |
|---|---|---|
| **Protect uncertain auto-submitted photos** | On; switch; global default with per-challenge values. | Can skip some automatic Boost or Turbo uses when an automatically submitted photo may not show the challenge subject. For example, ordinary Turbo can skip an unpinned, possibly off-topic photo rather than use the won Turbo on it. |

This setting concerns whether a submitted photo appears to fit the challenge. It does not tell you whether a submission succeeded. If the app cannot confirm a submission, check the challenge before trying again.

The app can treat an automatically submitted photo as possibly off-topic when the image check does not confirm the subject. If that check gives no answer or is unavailable, the app also compares the meaning of the words describing the photo and its subject tags with the challenge theme. This can still happen in a lite build. Photos you chose yourself and photos you submitted manually are exempt from this protection.

The exceptions differ:

| Action | When this protection still allows the photo to be used |
|---|---|
| Boost | You pinned the photo for Boost; the photo is selected when Turbo stops reserving it; the Boost has its own active expiry countdown; or the challenge is in its Emergency Submit window. |
| Turbo | You pinned the photo for Turbo, or the challenge is in its Emergency Submit window. |

Turning this protection off does not remove the entry requirements, Boost and Turbo target conflicts or the restrictions imposed by pins.

## Emergency overrides and zero values

Open **Settings → Entries → Auto-Submit → Emergency Submit**, or the challenge's own settings. The default is 0 hours and 5 minutes before close. Choose whole hours and minutes; both fields at zero disable the emergency window. Click **Save**. The hours field has no displayed upper limit.

It can submit missing photos and apply an available Boost or won Turbo even when the ordinary application switch is off or its time is zero. Example: Auto-Apply Turbo off does not preserve a won Turbo through an enabled final 5-minute emergency window.

An emergency still cannot put Boost and Turbo on the same photo or choose a different photo instead of the one you pinned for that action. Manual Only blocks automatic emergency work too.

For a plan with no automatic application, review all of these together:

1. Disable the ordinary Boost and Turbo application switches as appropriate.
2. Set Emergency Submit to zero if you also want no emergency application or emergency photo submission.
3. Inspect assigned scenarios for explicit Boost, Turbo or unlock actions.

Keep the emergency interval no longer than **Last Minute Threshold** if you want faster checks throughout it. For example, 0 hours and 5 minutes of emergency time fits inside a 10-minute final period.

## Missions, manual actions and spending

Open **Settings → Application Settings → Missions** for the two mission switches below. Change the switch and click **Save**.

**Use Boosts for Missions**, global and off by default, can bring an available Boost forward without spending a new key. It requires Auto-Apply Boost and a positive timing value for that kind of Boost.

**Save Turbos for Missions**, global and off by default, delays starting an earnable Turbo game. It does not enable automatic application.

Key unlocks, swaps and exposure fills have separate enable switches, timing conditions and reserve policies. Fresh-photo submission is not spending a fill. Explicit manual spending can bypass automatic reserve rules.

Manual application asks to use a resource now, rather than waiting for ordinary automatic timing. A pin only chooses the future photo. Review the action and target before confirming.

## Related pages

[Boost](EN-Boost) · [Turbo](EN-Turbo) · [Voting settings](EN-Settings-Voting) · [Photos and joining settings](EN-Settings-Photos-and-Joining) · [Currency, missions and notification settings](EN-Settings-Currency-Missions-and-Notifications) · [Scenarios](EN-Scenarios)
