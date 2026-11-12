# Boost

[Home](Home) · [Latviski](LV-Boost)

Boost applies an available challenge Boost to one photo. Unlocking a Boost, selecting its photo and applying it are separate actions. Check which clock is shown before choosing a time.

This guide follows the current development version. See [version coverage](Home#version-coverage) before comparing it with your installed release.

## Two different Boost clocks

A **timer-based Boost** has its own expiry. **Boost Time** counts back from that expiry, not from challenge close. The default is 1 hour.

If the Boost expires at 16:00 and Boost Time is 1 hour, ordinary automatic application becomes due at 15:00. The challenge might close much later.

A **key-unlocked Boost** has no separate expiry countdown. **Key-Unlocked Boost Time** counts back from challenge close. Its default is 15 minutes.

If the challenge closes at 20:00, that Boost normally becomes due at 19:45. Unlocking it at 14:00 does not by itself apply it at 14:00.

A zero value disables the corresponding ordinary timing route. The clocks are independent: setting Boost Time to zero does not disable the key-unlocked route.

## Applying Boost and spending a key

**Auto-Apply Boost** is on by default. It uses a Boost that is already available; it does not itself authorize spending a key.

Automatic key use is a separate, opt-in currency feature. Manual **Unlock Boost** spends a key and unlocks the Boost without applying it. Automatic currency reserves constrain automatic spending, but do not constrain an explicit manual spend.

If you want to avoid automatic key spending, leave **Auto-Use a Key** off. Review scenario actions too: a scenario can contain its own unlock action.

See [Currency actions](EN-Currency-Actions) for timing conditions, reserves and uncertain spending outcomes.

## Choose the photo

Without a pin, **Boost Entry** starts with the selected slot. Values 1–4 address slots; `0` means the last entry. The default is slot 1.

Boost cannot share a photo with Turbo. If the requested entry conflicts, the picker walks backward through the entries, wrapping around, to find a usable photo. A live Turbo pin can also reserve a photo against Boost.

For example, with three entries, Boost Entry 2 and Turbo already on entry 2, the picker considers entry 1 next. This is why choosing a slot is less exact than pinning a photo.

### Pin a particular photo

A Boost pin identifies a photo rather than its current position. It changes the target, not the application time.

1. Open the challenge's photo controls.
2. Pin the intended photo for Boost.
3. Check that a different photo is reserved for Turbo.
4. Review the upcoming actions before starting automation.

A usable Boost pin takes priority over the slot and fresh-photo options. If its photo is missing, Boost waits. If that photo already carries Turbo, Boost does not switch to another photo, including during Emergency Submit.

**Submit the Photo Pinned for Boost When Boost Is Due** is on by default. It can submit the missing Boost-pinned photo when that photo is also among Chosen Photos, a slot is free and submission is eligible. A recorded definitive submission failure prevents repeated attempts in that Boost window. This option does not authorize a swap to make space.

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

A submitted photo can receive an uncertainty record when the visual check does not confirm the subject. When visual evidence is absent, the recorder also checks semantic and subject-tag evidence. Missing model evidence therefore does not guarantee that no uncertainty is recorded.

Manually submitted photos and user-chosen photos are exempt.

For Boost, the guard can skip an unpinned key-unlocked target outside the emergency window. It does not skip the target through this guard when it is pinned, taken at a reservation's release, timer-available or inside the challenge's emergency window.

The protection is not a universal ban on Boosting doubtful photos. A pin is an explicit target choice, and deadline exceptions can still use the resource. Full and lite builds can both encounter subject uncertainty through the evidence available to them.

## Missions and emergencies

**Use Boosts for Missions**, default off, can bring an already available Boost forward for an active mission. It does not spend a new key. Auto-Apply Boost must be on, and the timing setting for that Boost's kind must be positive.

**Emergency Submit**, default 5 minutes before challenge close, can apply an available Boost even when Auto-Apply Boost is off or its ordinary timing route is disabled. It does not create an unavailable Boost or remove an absolute target pin.

To disable that emergency override, set Emergency Submit to zero. To stop all automatic work for one challenge, use Manual Only.

## Sleep and quitting on desktop

**Boost Before Sleep** is on by default. While automatic voting is running, the desktop app attempts an available Boost early if it would become due within 30 minutes.

This is best effort. The request races the computer entering sleep and losing its connection. An unconfirmed response can mean the Boost landed without a usable reply. Check the challenge after waking.

The sleep action uses an existing valid photo. It does not submit a fresh one and does not wait out the normal fresh-entry delay. A missing or conflicting Boost pin can still prevent application.

Turning Boost Before Sleep off leaves that challenge's Boost at its normal time. It does not remove the quit warning. While voting is running, quitting or closing the main window can warn about Boosts due within 60 minutes. Shutdown, update installation and certain other exit paths do not use that prompt.

These features do not keep a sleeping computer voting.

## Manual and CLI actions

A manual application asks to use Boost now rather than waiting for automatic timing. Confirm that the intended photo is present and has no Turbo.

CLI syntax:

```text
gurucli deadlines --challenge=<challenge-id>
gurucli pin --challenge=<challenge-id>
gurucli pin --challenge=<challenge-id> --boost=<photo-id>
gurucli pin --challenge=<challenge-id> --boost=none
gurucli boost --challenge=<challenge-id> --image=<photo-id>
gurucli unlock-boost --challenge=<challenge-id>
```

Replace the placeholders before use. `deadlines` previews and `pin` without target flags lists pins; neither applies Boost. Setting a pin changes a future target. `boost` applies the available Boost. `unlock-boost` spends a key after its confirmation flow and does not apply Boost. Omitting `--image` from `boost` uses the configured entry selection.

## Related pages

[Boost and Turbo settings](EN-Settings-Boost-and-Turbo) · [Turbo](EN-Turbo) · [Photos and submission](EN-Photos-and-Submission) · [Currency actions](EN-Currency-Actions) · [Missions and rewards](EN-Missions-and-Rewards) · [Scenarios](EN-Scenarios)
