# Boost

[Home](Home) · [Latviski](LV-Boost)

Boost applies an available challenge Boost to one photo. Unlocking a Boost, selecting its photo and applying it are separate actions. Check which clock is shown before choosing a time.

This page follows the [version coverage](Home#version-coverage) listed on Home.

## Two different Boost clocks

Open the top-bar cog **Settings → Core → Boost** to set the default Boost behavior. For one challenge, open its card’s cog and find Boost. Click **Save** after changing the options. Start with the two time fields below, because they count from different events.

A **timer-based Boost** has its own expiry. **Boost Time** counts back from that expiry, not from challenge close. The default is 1 hour.

If the Boost expires at 16:00 and Boost Time is 1 hour, ordinary automatic application becomes due at 15:00. The challenge might close much later.

A **key-unlocked Boost** has no separate expiry countdown. **Key-Unlocked Boost Time** counts back from challenge close. Its default is 15 minutes.

If the challenge closes at 20:00, that Boost normally becomes due at 19:45. Unlocking it at 14:00 does not by itself apply it at 14:00.

A zero value disables the corresponding ordinary timing route. The clocks are independent: setting Boost Time to zero does not disable the key-unlocked route.

## Applying Boost and spending a key

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/boost.png)

**Auto-Apply Boost** is on by default. It uses a Boost that is already available; it does not itself authorize spending a key.

Automatic key use is a separate, opt-in currency feature. The card’s **Unlock** action spends a key and unlocks Boost without applying it. Automatic currency reserves constrain automatic spending, but do not constrain an explicit manual spend.

If you want to avoid automatic key spending, leave **Auto-Use a Key** off. Review scenario actions too: a scenario can contain its own unlock action.

See [Currency actions](EN-Currency-Actions) for timing conditions, reserves and uncertain spending outcomes.

## Choose the photo

Without a pin, **Boost Entry** starts with the selected slot. Values 1–4 address slots; `0` means the last entry. The default is slot 1.

Boost cannot share a photo with Turbo. If the requested entry conflicts, the picker walks backward through the entries, wrapping around, to find a usable photo. A live Turbo pin can also reserve a photo against Boost.

For example, with three entries, Boost Entry 2 and Turbo already on entry 2, the picker considers entry 1 next. This is why choosing a slot is less exact than pinning a photo.

### Pin a particular photo

A Boost pin identifies a photo rather than its current position. It changes the target, not the application time.

1. Open the challenge card so its submitted photos and their actions are visible.
2. Click **Pin for Boost** beside the intended photo.
3. Check that the button changes to **Pinned for Boost** and that Turbo is assigned to a different photo.
4. Review the upcoming actions before starting automation.

Click **Pinned for Boost** again to clear that pin. You can also pin a chosen photo in **Choose photos** and save it with **Use these photos**. A pin selects a future target; it does not apply Boost immediately.

A usable Boost pin takes priority over the slot and fresh-photo options. If its photo is missing, Boost waits. If that photo already carries Turbo, Boost does not switch to another photo, including during Emergency Submit.

**Submit the Photo Pinned for Boost Automatically** is on by default. If the Boost-pinned photo is missing, it must be among Chosen Photos and eligible for submission. The next due Auto-Submit submits it instead of another photo. If Boost is due first, the photo can be submitted then. It needs a free slot. While the photo can still be submitted, Auto-Submit keeps the last free slot for it. Boost is applied at its usual time and respects **Wait Before Boosting a New Photo**. A recorded definitive submission failure prevents repeated attempts in that Boost window. This option does not authorize a swap to make space.

There is no equivalent automatic submission option for a missing Turbo pin.

### When another feature's reservation gives way

A pin for the other feature can temporarily block the available target. If that other feature is still not ready and the blocked action approaches its own deadline, an enabled Emergency Submit interval can release that reservation.

For a timer-based Boost, this release is measured against the Boost's own expiry. For Turbo, it is measured against challenge close. A ready reservation does not give way, and an Emergency Submit value of zero disables this release.

This exception does not move your own Boost pin to another photo. Avoid depending on it by pinning Boost and Turbo to different usable photos.

## Submit a fresh photo for Boost

**Boost a Freshly Submitted Photo** attempts a new submission when Boost is due. It can run even when ordinary Auto-Submit is off. It needs an empty slot and an eligible photo.

**Boost a Freshly Submitted Photo Only on Conflict** attempts that new submission only when existing entries cannot take Boost because of Turbo or its reservation. If the always-fresh option is on, it already takes precedence.

If a fresh submission is unavailable, the app can use a valid existing target. It never resolves the problem by applying Boost to a photo already carrying Turbo. If the challenge has left the active list, it skips the action.

After a successful fresh submission, the app remembers that photo while waiting to Boost it. It does not intentionally submit a different fresh photo on every waiting cycle.

Example: reserve entry 1 for Turbo and leave one slot empty. Turn on the conflict-only Boost option. When Boost is due and no existing photo can take it, the app attempts to submit another photo for Boost. If no suitable photo can be submitted, the conflict can leave Boost unused.

## Wait before boosting a new photo

**Wait Before Boosting a New Photo** defaults to 3 minutes. It lets a newly observed entry spend some time in the challenge before Boost is applied.

The age comes from when the app first observed the entry, including its own submissions. An existing photo with unknown entry age is not held.

With a 3-minute wait, a photo observed at 15:00 can be held until 15:03. The app skips the wait if it would finish less than 60 seconds before the relevant deadline. For a timer-based Boost, the deadline is its expiry; for a key-unlocked Boost, it is challenge close.

If expiry is 15:03:30, waiting until 15:03 would leave only 30 seconds. Boost can therefore go immediately. This is a deadline safeguard, not a guarantee that the request will arrive in time.

## Raise exposure before Boost

The UI calls this option **Fill Exposure Before Boost**. It raises exposure by voting; it does not spend fill currency.

It is off by default. With it enabled, **Fill Before Boost Lead** opens a voting window before the normal application time, default 15 minutes. Auto-Apply Boost must be on, the Boost must be available and the relevant timing value must be positive.

For a timer Boost expiring at 16:00 with Boost Time 1 hour and lead 15 minutes, voting can aim for 100% from 14:45 until just before 15:00. The Boost then becomes due at 15:00.

A voting pause and scheduled-only mode do not block this pre-Boost vote. Manual Only, Only Boost Mode and last-minute-only outside its window can still prevent it.

Do not assume this option makes Boost wait until exposure reaches 100%. Deadline actions run before the ordinary voting decision. An unusually large Emergency Submit interval can also apply Boost earlier than the normal pre-Boost window.

See [Voting and timing](EN-Voting-and-Timing) for complete priority examples.

## Subject uncertainty protection

**Protect uncertain auto-submitted photos** is on by default. It concerns whether an automatically selected photo appears to match the challenge subject. It does not describe an uncertain network submission.

The app can treat an automatically submitted photo as possibly off-topic when the image check does not confirm the subject. If that check provides no answer, the app also compares the meaning of the words describing the photo and its subject tags with the challenge theme. A photo can therefore still be treated as possibly off-topic when the image check is unavailable.

Manually submitted photos and user-chosen photos are exempt.

Outside the emergency window, this protection can stop a key-unlocked Boost from being applied to an unpinned photo. This protection does not stop Boost if the photo is pinned, if the photo is selected after a Turbo reservation stops blocking Boost, if Boost has its own expiry timer or if the challenge is inside its emergency window.

The protection does not prevent every Boost on a possibly off-topic photo. A pin is an explicit target choice, and deadline exceptions can still use Boost. Both full and lite builds can treat a photo as possibly off-topic based on the checks available.

## Missions and emergencies

Open **Settings → Application Settings → Missions** for **Use Boosts for Missions**. **Emergency Submit** is under **Entries → Auto-Submit**. Click **Save** after changing either. A challenge card’s cog lets you change its emergency duration without changing every challenge.

**Use Boosts for Missions**, default off, can bring an already available Boost forward for an active mission. It does not spend a new key. Auto-Apply Boost must be on, and the timing setting for that Boost's kind must be positive.

**Emergency Submit**, default 5 minutes before challenge close, can apply an available Boost even when Auto-Apply Boost is off or its ordinary timing route is disabled. It does not create an unavailable Boost or remove an absolute target pin.

To disable that emergency override, set Emergency Submit to zero. To stop all automatic work for one challenge, use Manual Only.

## Sleep and quitting on desktop

**Boost Before Sleep** is on by default. While automatic voting is running, the desktop app attempts an available Boost early if it would become due within 30 minutes.

This is best effort. The request races the computer entering sleep and losing its connection. An unconfirmed response can mean the Boost landed without a usable reply. Check the challenge after waking.

The sleep action uses an existing valid photo. It does not submit a fresh one and does not wait out the normal fresh-entry delay. A missing or conflicting Boost pin can still prevent application.

Turning Boost Before Sleep off leaves that challenge's Boost at its normal time. It does not remove the quit warning. While voting is running, quitting or closing the main window can warn about Boosts due within 60 minutes. Shutdown, update installation and certain other exit paths do not use that prompt.

These features do not keep a sleeping computer voting.

## Apply Boost yourself

Open the challenge card and find the intended submitted photo. When Boost is available, that photo’s **🚀 Boost** button applies it now without waiting for automatic timing. The button is not offered on a photo already carrying Boost or Turbo.

1. Check the photo and the challenge’s available Boost.
2. Click **🚀 Boost** beside that photo.
3. Read the result on the card before trying again.

If Boost first needs a key, use **Unlock** on the card and review the spending confirmation. Unlocking spends a key but does not apply Boost. After a successful unlock, choose the intended photo’s Boost button.

For example, to Boost the second photo immediately, use the button beside that photo. To reserve it for a later automatic action instead, use **Pin for Boost**. Inspecting upcoming actions and setting a pin do not apply Boost.

If a request has no confirmed result, check the challenge before pressing Boost again.

## Related pages

[Boost and Turbo settings](EN-Settings-Boost-and-Turbo) · [Turbo](EN-Turbo) · [Photos and submission](EN-Photos-and-Submission) · [Currency actions](EN-Currency-Actions) · [Missions and rewards](EN-Missions-and-Rewards) · [Scenarios](EN-Scenarios)
