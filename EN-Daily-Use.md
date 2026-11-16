# Daily use

[Home](Home) · [Latviski](LV-Daily-Use)

Use the challenge cards to review what is happening now. Use Upcoming actions and the logs to understand what the app intends to do next. A preview reflects the current state and can change after a new submission or updated challenge data.

## Start, stop and resume

1. On the main screen, check that no other device is voting independently for the account.
2. Review the challenge cards and currency balances.
3. Click Start Auto Vote.
4. Check the status badge, last-run time and cycle count. To stop, click Stop Auto Vote.

Stop auto-vote before changing devices or removing data. Allow an in-progress operation to finish before assuming all work has stopped.

If the app resumes a previously running session, it normally waits 60 seconds. Click Start now to bypass the wait, or Don't resume to leave voting stopped. To change the wait, open Settings → Core → General and edit Wait after launch before resuming auto-vote, then click Save. An already-running Android background service does not use this startup wait.

Normal checks use the configured frequency range. Checks become more frequent around relevant boundaries. This does not make an offline, sleeping or suspended device able to act.

## Read the overview and cards

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/overview.png)

The status header shows active challenges, ready Boosts and Turbos, missed Boost windows, low exposure and the next planned automatic action. Bankroll shows keys, swaps, fills and coins.

Use the challenge navigation bar to jump to a card. Its markers distinguish personal overrides, values supplied by a profile or rule, team matches, Boost windows and low exposure. The challenge list follows its current order; it has no general challenge sort or filter control.

Detailed cards can show:

- Exposure, votes, rank and submission times.
- Entered photos and their Boost, Turbo or Guru's Pick status.
- Team-match totals and whether your team is ahead, behind or tied.
- Benchmark gaps, prize tiers and track badges.
- Upcoming submissions, Boost, Turbo and emergency actions.

Unavailable data can reduce what a card shows. Refresh before treating a missing value as a real zero.

Above the challenge list, click Compact or Details to change the view. An individual card can also have its own view choice. To keep action buttons visible in compact cards, open Settings → Application Settings → Display, enable Actions on Compact Cards and click Save.

## Vote, Run and explicit actions

Vote is an explicit manual top-up toward 100% exposure. Vote All does this for eligible active challenges and skips Manual Only challenges. An individual manual Vote remains available on a Manual Only challenge.

Run follows the automatic rules: configured submissions, Boost, Turbo, other enabled automation and voting based on exposure thresholds. It does not guarantee that a vote will occur. Manual Only prevents automatic work, including Run for one challenge.

Refresh reads current data. It does not submit a photo or spend a fill.

Before using a currency action, read its cost:

- Unlock Boost spends a key and makes Boost available; it does not apply it.
- Swap replaces an entered photo and spends a swap.
- Fill exposure spends a fill to raise exposure toward 100%.
- Join spends coins when the challenge requires them.
- Apply Boost and Apply Turbo use those available challenge resources.

Manual spending can bypass automatic reserves. A fill is exposure currency; submitting a photo is a separate action.

## Choose and manage photos

Open the photo picker to choose photos for empty slots. Auto provides suggestions; it does not submit them until you confirm a submission.

Library order can be votes, newest or oldest. Tag search matches an exact tag; partial text of at least three characters can suggest complete tags. Show stats reads additional photo statistics. The picker can sort loaded photos using those statistics.

Pin for Boost or Pin for Turbo selects the intended photo without changing timing. Boost and Turbo cannot occupy the same photo together. Read the relevant guide before setting conflicting pins.

Swap with replaces a photo you name. Recorded swap-back offers can restore a previously swapped-out photo and its associated status. Review the offer and cost before confirming.

## Edit settings and preserve changes

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/challenge-settings.png)

1. Click the top-bar cog, Settings, for global choices. Use a challenge card's cog to change only that challenge.
2. In global Settings, use Filter settings… to find a control. Clear the filter if a tab seems to be missing.
3. Review the value's source before changing it. Core contains General, Boost, Turbo and currency actions; Entries contains submission and joining; Timing Overrides contains final-window, last-minute, scheduled-voting and pause controls.
4. Click Save. For example, a challenge-specific Exposure change affects that challenge rather than every card.

Closing a form with unsaved edits offers Discard changes or Keep editing. Clearing a challenge override lets the other settings determine its value; it does not necessarily restore the app's original default.

A scenario phase is one stage of a scenario. Its settings have highest priority while that phase is active. Below it, the challenge's own values, matching rules and profiles, your global defaults and the app's original defaults determine the value. Different settings can come from different rules.

Settings can be changed while auto-vote runs. Saving them does not stop the loop.

## Logs, notices and the end of a session

On desktop, choose Help → Logs from the application menu to open the Logs window. On Android or a paired phone, use the document-shaped Logs button in the top bar to open the in-app viewer. The live view uses the interface language; stored logs remain in English. Use the context and category to find a challenge's skip reason.

To choose deadline notices, open Settings → Application Settings → Notifications. Enable the action types you want, set Warn this far ahead and click Save. The default lead is five minutes, but a long check interval can make a notice later. A notice before Turbo concerns applying an already-won Turbo, not starting its game. Notifications do not perform the action themselves.

Before leaving the computer, inspect upcoming Boosts and deadlines. Sleep Boost is a best-effort early action, not continued voting during sleep. Stop the session if you no longer want automatic work. Logout removes the current saved authentication token; it does not delete all local data.

Related: [Voting and timing](EN-Voting-and-Timing) · [Photos and submission](EN-Photos-and-Submission) · [Currency actions](EN-Currency-Actions) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
