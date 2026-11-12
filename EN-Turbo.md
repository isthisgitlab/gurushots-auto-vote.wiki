# Turbo

[Home](Home) · [Latviski](LV-Turbo)

Turbo has two stages: play its game to earn it, then apply the won Turbo to a photo. The two automatic switches control these stages separately.

This guide follows the current development version. See [version coverage](Home#version-coverage) before comparing it with your installed release.

## Earn now, apply later

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/turbo.png)

Open the top-bar cog **Settings → Core → Turbo**. Review **Auto-Earn Turbo**, **Auto-Apply Turbo** and **Turbo Apply Time**, then click **Save**. For a different choice in one challenge, use that card’s cog. The example below shows why earning and applying have separate controls.

**Auto-Earn Turbo** defaults to on. When the recognized game is available, the app can play it without waiting for the application time. It can also resume a game already in progress or start one after its opening countdown expires.

**Auto-Apply Turbo** defaults to off. Turning on earning does not turn on ordinary automatic application.

**Turbo Apply Time** defaults to 2 hours before challenge close. With automatic application enabled, a won Turbo becomes eligible within that final interval. Zero disables the ordinary timing route.

Example: a challenge closes at 20:00. The app earns Turbo at 12:00. With automatic application on and a 2-hour setting, it can apply the won Turbo from 18:00. With automatic application off, ordinary cycles leave it won but unused.

Emergency Submit is an important exception described below.

## Classic and Snap games

The app supports recognized Classic and Snap game modes. An unknown mode is not guessed.

Snap uses judgments about photos or scored videos. Full builds include the local vision model used for these judgments. The model can be unavailable, fail or be unable to interpret a question; its presence is not a guarantee of a win.

Without a usable model, automatic Snap waits by default. **Play Snap without the vision model**, default off, permits model-free answers: photo questions receive "Yes", and scored videos receive the highest rating. These answers do not establish that the content matches the question.

This fallback setting is global. It does not turn on automatic application, and it does not replace the photo-selection model used by Auto-Submit.

Automatic processing normally plays at most one Snap game that has begun answering per pass. Other Snap games wait for later passes. Some unavailable or failed games can also be deferred or left alone rather than retried immediately.

Android’s background service does not play Snap because its cycle is too short. Use the open Android app or the desktop app when the necessary support is available. Enabling model-free Snap does not make the background service play it.

## Save an earning opportunity for a mission

Open **Settings → Application Settings → Missions**, enable **Save Turbos for Missions**, and click **Save**. Check **Core → Turbo → Auto-Earn Turbo** too: saving an opportunity does not enable earning by itself.

**Save Turbos for Missions**, default off, delays starting an earnable game so it can contribute to a later Win Turbo mission. It requires Auto-Earn Turbo.

A matching mission can release the saved game. Without such a mission, saving ends one hour before the normal Turbo application window. For a 20:00 close and a 2-hour Turbo time, the app can start earning from 17:00 rather than waiting until 18:00.

A game already in progress is not deliberately held for a future mission, although Snap's platform and availability restrictions still apply.

Keep checks frequent enough to reach the earning opportunity. The normal check-frequency controls allow at most 60 minutes. Saving the game does not promise that the mission or game will remain available.

## Select the photo

**Turbo Entry** defaults to slot 1. Values 1–4 select a slot; `0` selects the last entry.

Turbo cannot share a photo with Boost. Without a Turbo pin, the picker starts at the requested slot and walks backward, wrapping around, to find a photo without Boost or a blocking Boost reservation.

For example, with two entries and Boost on entry 1, Turbo Entry 1 can resolve to entry 2. It does not remove Boost.

### Pin the target

Pin a photo for Turbo when its identity matters more than its position.

1. Open the challenge card so its submitted photos are visible.
2. Click **Pin for Turbo** beside the intended photo.
3. Check the **Pinned for Turbo** label and use a different photo for Boost.
4. Check the upcoming-action display for conflicts.

Click **Pinned for Turbo** again to clear it. Pinning reserves the future target without applying the won Turbo.

The pin changes the target, not the time. A usable pin takes precedence over both fresh-photo modes.

A Turbo pin is absolute. If its photo is absent, Turbo waits; it does not submit that missing photo automatically or choose another one. If the pinned photo already has Boost, Turbo does not apply. Emergency Submit does not remove these own-pin restrictions.

A live pin for the other feature can reserve a photo. Near the blocked action's deadline, an enabled emergency interval can release that other reservation if its feature is still not ready. A ready reservation does not give way. See [Boost](EN-Boost) for the distinction between your own target pin and the other feature's reservation.

## Use a freshly submitted photo

**Turbo a Freshly Submitted Photo** attempts a new eligible submission when Turbo is due. Ordinary Auto-Submit need not be enabled. An empty slot is still required.

**Turbo a Freshly Submitted Photo Only on Conflict** requests a new photo only when existing entries are blocked by Boost or its reservation. The always-fresh option takes precedence if both are enabled.

If submission is unavailable, the app can use a valid existing fallback. It will not apply Turbo to a Boosted photo. If no valid fallback exists, Turbo waits or remains unused. A challenge that has left the active list is skipped.

Example: a challenge has only one entered photo, already Boosted, plus one empty slot. Enable the conflict-only Turbo option and automatic application. When a won Turbo is due, the app attempts a second photo and can apply Turbo to it. If the challenge allows only one photo, that plan cannot create the required extra slot.

Unlike Boost, Turbo has no fresh-entry age wait setting.

## Subject uncertainty protection

**Protect uncertain auto-submitted photos** defaults to on. It concerns weak evidence that an automatically submitted photo matches the challenge subject.

The app checks whether the photo appears to show the challenge subject. When the image check provides no answer, it also compares the meaning of the words describing the photo and its subject tags with the challenge theme. A lite build can therefore still treat an automatically submitted photo as possibly off-topic. Manually submitted photos and user-chosen photos are exempt.

For Turbo, an uncertain automatic target is skipped while protection is on, unless it is pinned or the challenge is inside Emergency Submit's window.

This differs from Boost: being a won Turbo near its ordinary application time is not an additional exception. Pinning is an explicit choice of target, not proof that the model was correct.

The setting does not resolve unanswered network requests. If an action's result is unknown, inspect the challenge before repeating a manual action.

## Emergency application and other restrictions

Emergency Submit defaults to the final 5 minutes. Inside that window, an already won Turbo can be applied even when Auto-Apply Turbo is off or its ordinary timing route is disabled.

It still needs a recognized mode and usable target. It cannot share a photo with Boost, and an absolute Turbo pin remains binding. Emergency Submit does not by itself guarantee the game will be played and won.

Set Emergency Submit to zero to remove this emergency override. Use Manual Only to stop all automatic actions on a challenge.

A voting pause affects voting, not Turbo earning or application. Only Boost Mode also does not serve as a general Turbo-off switch. Review Turbo's own switches and any assigned scenario.

## Earn and apply Turbo yourself

Open the challenge card. **Earn Turbo** plays or resumes an offered game. It is different from using a Turbo you already won. The earning button appears only when that action is available.

1. To earn Turbo, click **Earn Turbo** and wait for the result.
2. Once the challenge holds a won Turbo, find the submitted photo that should receive it.
3. Click **⚡ Turbo** beside that photo.
4. Check the updated card before repeating an uncertain action.

Manual application does not wait for Turbo Apply Time. A photo already carrying Boost or Turbo does not offer this application button.

For example, earn Turbo earlier in the day, then use the second photo’s Turbo button when you choose. If you want later automatic application instead, click **Pin for Turbo** on that photo and review the automatic application settings.

The upcoming-action display is a preview. It does not play a game or apply Turbo merely because you inspect it.

## Related pages

[Boost and Turbo settings](EN-Settings-Boost-and-Turbo) · [Boost](EN-Boost) · [Photos and submission](EN-Photos-and-Submission) · [Missions and rewards](EN-Missions-and-Rewards) · [Desktop, Android and web](EN-Desktop-Android-and-Web) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
