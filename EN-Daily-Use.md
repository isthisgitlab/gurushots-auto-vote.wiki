# Daily use

[Home](Home) · [Latviski](LV-Daily-Use)

Use the challenge cards to review what is happening now. Use Upcoming actions and the logs to understand what the app intends to do next. A preview reflects the current state and can change after a new submission or updated challenge data.

## Start, stop and resume

1. Check that no other device or CLI session is voting for the account.
2. Review challenge settings and resource balances.
3. Press Start Auto Vote.
4. Check the status badge, last-run time and cycle count.

Stop auto-vote before changing devices or removing data. Allow an in-progress operation to finish before assuming all work has stopped.

If the app resumes a previously running session, it normally waits `autovoteStartupDelay`, which defaults to 60 seconds. Start now bypasses the wait. Don't resume leaves automatic voting stopped. An already-running Android background service does not use this startup wait.

Normal checks use the configured frequency range. Checks become more frequent around relevant boundaries. This does not make an offline, sleeping or suspended device able to act.

## Read the overview and cards

The status header shows active challenges, ready Boosts and Turbos, missed Boost windows, low exposure and the next armed action. Bankroll shows keys, swaps, fills and coins.

Use the challenge navigation bar to jump to a card. Its markers distinguish personal overrides, values supplied by a profile or rule, team matches, Boost windows and low exposure. The challenge list follows its current order; it has no general challenge sort or filter control.

Detailed cards can show:

- Exposure, votes, rank and submission times.
- Entered photos and their Boost, Turbo or Guru's Pick status.
- Team-match totals and whether your team is ahead, behind or tied.
- Benchmark gaps, prize tiers and track badges.
- Upcoming submissions, Boost, Turbo and emergency actions.

Unavailable data can reduce what a card shows. Refresh before treating a missing value as a real zero.

Compact and Details change presentation. `compactCards` controls compact cards; `compactCardActions` keeps action buttons visible on compact cards. An individual card can also have its own view choice.

## Vote, Run and explicit actions

Vote is an explicit manual top-up toward 100% exposure. Vote All does this for eligible active challenges and skips Manual Only challenges. An individual manual Vote remains available on a Manual Only challenge.

Run uses the automatic strategy: configured submissions, Boost, Turbo, other enabled automation and threshold-aware voting. It is not a promise that a vote will occur. Manual Only prevents automatic work, including a scoped Run.

Refresh reads current data. It does not submit a photo or spend a fill.

Before using a currency action, read its cost:

- Unlock Boost spends a key and makes Boost available; it does not apply it.
- Swap replaces an entered photo and spends a swap.
- Fill exposure spends a fill to raise exposure toward 100%.
- A paid Join spends coins.
- Apply Boost and Apply Turbo use those available challenge resources.

Manual spending can bypass automatic reserves. A fill is exposure currency; submitting a photo is a separate action.

## Choose and manage photos

Open the photo picker to choose photos for empty slots. Auto provides suggestions; it does not submit them until you confirm a submission.

Library order can be votes, newest or oldest. Tag search matches an exact tag; partial text of at least three characters can suggest complete tags. Show stats reads additional photo statistics. The picker can sort loaded photos using those statistics.

Pin for Boost or Pin for Turbo selects the intended photo without changing timing. Boost and Turbo cannot occupy the same photo together. Read the relevant guide before setting conflicting pins.

Swap with replaces a photo you name. Recorded swap-back offers can restore a previously swapped-out photo and its associated status. Review the offer and cost before confirming.

## Edit settings and preserve changes

1. Open Settings for global choices, or a card's settings for that challenge.
2. Use Filter settings to find the relevant control.
3. Review inherited values before adding an override.
4. Save your changes.

Closing a form with unsaved edits offers Discard changes or Keep editing. Clearing a challenge override restores inheritance; it does not necessarily restore the shipped default.

The active scenario phase has highest priority. Below it, challenge overrides, matching rules and profiles, global defaults and schema defaults determine the value. Different settings can come from different rules.

Settings can be changed while auto-vote runs. Saving them does not stop the loop.

## Logs, notices and the end of a session

Logs opens a live view in the interface language. Stored logs remain in English. Use the context and category to find a challenge's skip reason.

Deadline notices must be enabled for the relevant action. `notifyLeadTime` defaults to five minutes, but a long check interval can make a notice later. Notifications do not perform the action themselves.

Before leaving the computer, inspect upcoming Boosts and deadlines. Sleep Boost is a best-effort early action, not continued voting during sleep. Stop the session if you no longer want automatic work. Logout removes the current saved authentication token; it does not delete all local data.

Related: [Voting and timing](EN-Voting-and-Timing) · [Photos and submission](EN-Photos-and-Submission) · [Currency actions](EN-Currency-Actions) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
