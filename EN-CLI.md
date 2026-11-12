# CLI

[Home](Home) · [Latviski](LV-CLI)

The CLI can inspect your account, run one action or keep the automatic strategy running. It uses the same business rules and app-data folder as the released desktop app. Run one voter at a time.

This reference follows the [development snapshot](Home#version-coverage). Your downloaded executable's `help` describes its own command set.

## Prepare the executable and login

Download the executable for macOS or your Linux architecture from the intended [stable](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest) or [beta](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0) release page. There is no Windows CLI download.

The examples use `./gurucli` as a local executable name. Rename the downloaded file to `gurucli`, or replace that name with its actual path.

On macOS or Linux, allow execution:

```sh
chmod +x ./gurucli
```

For a browser-downloaded macOS executable, removing quarantine is a separate choice. Check its origin before doing this:

```sh
xattr -d com.apple.quarantine ./gurucli
```

Read help and sign in from a real terminal:

```sh
./gurucli help
./gurucli login
```

Login prompts for credentials interactively. Piped or redirected input is not supported. Do not put your password in command arguments. If a mode choice appears, REAL uses GuruShots and MOCK simulates calls for development.

In the command tables, `<id>`, `<key>`, `<value>`, names and file paths are placeholders. Do not type angle brackets literally. Write flags with `=`, as shown. Quote names containing spaces and JSON list values.

## Read account and challenge information

These commands inspect state rather than request a spend.

| Command and supported arguments | Purpose |
| --- | --- |
| `help`, `--help`, `-h` | Show command help |
| `status` | Show session/settings information and available challenge standing |
| `bankroll`, `coins` | Show keys, swaps, fills and coins |
| `challenges [--challenge=<id>]` | List active challenge IDs, or show one challenge and its photo IDs |
| `list [--challenge=<id>]` | Same as `challenges` |
| `deadlines --challenge=<id>` | Preview due submissions, Boost, Turbo and conflicts; spends nothing |
| `discover` | List open challenges and upcoming challenges within `discoverUpcomingHours` |
| `check-updates` | Check release availability; does not install |
| `licenses` | Print third-party license notices |

Upcoming challenges cannot be joined before they start. Choosing photos for one does not join it.

## Voting and full automation

| Command and supported arguments | Behavior |
| --- | --- |
| `vote [--challenge=<id>]` | One manual cycle toward 100% exposure, ignoring configured voting thresholds and windows |
| `run [--challenge=<id>]` | One automatic strategy cycle, including enabled non-voting actions |
| `start` | Continuous automatic strategy until stopped with Ctrl+C |
| `logout` | Clear the current saved authentication token and restore the environment's default mock-mode choice |

Unscoped `vote` skips Manual Only challenges. `vote --challenge=<id>` allows an explicit manual vote on one. A scoped vote exits `1` if the vote did not run and `0` when it did.

`run` respects Manual Only and automatic rule priorities. It can submit photos, use resources or join challenges when enabled. It also prunes settings for challenges that have disappeared outside mock mode. Do not use it as a read-only preview.

`start` begins explicitly and does not wait for `autovoteStartupDelay`. Stop it with Ctrl+C before starting another voter.

## Spending and submission consequences

Unlocking Boost spends a key. Swapping or swapping back spends a swap. Exposure filling spends a fill. Paid joining spends coins. Applying Boost or an already-won Turbo uses that resource. Manual currency actions can bypass automatic reserve policies.

`unlock-boost`, `swap`, `swap-back` and `fill-exposure` show the cost without spending when `--yes` is absent. A free `join` acts immediately. A paid `join` needs `--yes`; `--max-coins` supplies a ceiling. Boost, Turbo application and photo submission do not use the same `--yes` confirmation pattern.

A request without an answer may already have succeeded. Refresh GuruShots and the challenge before retrying. `submit` exits `2` when the submission answer is unknown, `1` when nothing was submitted, and `0` on success.

`forget-payment` removes protection against repeating an uncertain paid join. Use it only after checking on GuruShots that the coins were not taken. Another join can charge again, including a later automatic join.

## Join and photo commands

| Command and supported arguments | Purpose |
| --- | --- |
| `join <id> [--yes [--max-coins=<coins>]]` | Join an open challenge; paid prices are rechecked against the approved limit |
| `forget-payment <id>` | Remove an unconfirmed join-payment record |
| `boost --challenge=<id> [--image=<id>]` | Apply available Boost, optionally to a named photo |
| `pin --challenge=<id> [--boost=<imageId\|none>] [--turbo=<imageId\|none>]` | Set or clear pins; without target flags, show existing pins |
| `turbo --challenge=<id> [--image=<id>]` | Without `--image`, play to earn Turbo; with it, apply an already-won Turbo |
| `submit --challenge=<id> [--all \| --image=<id>[,<id>…]]` | Submit one automatically chosen photo by default, all empty slots with `--all`, or exactly the listed photos |
| `unlock-boost --challenge=<id> [--yes]` | Spend a key to unlock Boost; does not apply it |
| `swap --challenge=<id> --image=<id> [--to=<id>] [--yes]` | Replace an entry; without `--to`, obtain a suggested replacement |
| `swap-back --challenge=<id> [--image=<id>] [--yes]` | Without an image, list offers; with one, restore its recorded predecessor |
| `fill-exposure --challenge=<id> [--yes]` | Spend a fill to top up exposure to 100% |

A pin changes the target, not timing. `none` clears the corresponding pin. Boost and Turbo cannot be used on the same entry together. `turbo` exits `1` if earning or application did not succeed.

## List and suggest photos

| Command and supported arguments | Purpose |
| --- | --- |
| `list-photos [--challenge=<id>] [--search=<tag>] [--sort=votes\|newest\|oldest] [--stats [--limit=<n>]]` | List library photos, optionally with eligibility and statistics |
| `list-photos --challenge=<id> --suggest` | Rank the top five suggestions without submitting |

`votes` is the default server order. `newest` and `oldest` use library upload dates. Search matches an exact tag and can show related complete tags for partial terms of at least three characters.

`--stats` reads additional votes, views, likes and Guru picks. It defaults to 30 photos and supports a limit up to 500. Unreadable statistics are reported as unavailable, not zero.

`--suggest` needs a challenge and cannot be combined with search, sort or statistics. Suggestions are a ranking under your selection rules, not a replay of the next scheduled submission.

## Settings, profiles and challenge rules

| Command and supported arguments | Purpose |
| --- | --- |
| `get-setting <key> [--challenge=<id>]` | Read a value; the challenge form reads its effective value |
| `set-setting <key> <value> [--challenge=<id>]` | Set a value or challenge override |
| `set-global-default <key> <value>` | Set a validated global default |
| `list-settings [--challenge=<id>]` | List settings, optionally for a challenge |
| `reset-setting <key> [--challenge=<id>]` | Reset a value; the challenge form removes its override |
| `reset-global-default <key>` | Restore one global voting default to its shipped value |
| `reset-all-settings` | Immediately reset all settings to defaults |
| `reset-all-global-defaults [--yes]` | Preview changed global defaults; add `--yes` to reset |
| `list-profiles` | List saved profiles |
| `save-profile "<name>" --challenge=<id>` | Save the challenge's own overrides as a profile |
| `apply-profile "<name>" --challenge=<id>` | Replace the challenge's own overrides with the profile |
| `delete-profile "<name>"` | Delete a saved profile |
| `list-title-rules` | Show ordered challenge rules |
| `export-title-rules [file] [--overwrite]` | Print rules or write a file; overwriting needs the flag |
| `import-title-rules <file> [--yes]` | Validate and preview replacement; `--yes` imports |
| `title-profile --challenge=<id>` | Show applicable rule/profile values |
| `help-settings` | Show detailed settings help |

Resetting an override restores inheritance, which can reveal a rule or profile value. An active scenario phase still takes priority. Applying a profile replaces overrides rather than adding only its differing values. Review that replacement first.

Imports replace the relevant stored content. Exports can contain private names, identifiers or choices; inspect them before sharing.

## Scenario commands

Treat an imported scenario as an executable plan that may spend resources.

Resetting scenario progress removes its completed-action history and restarts its spend counters. Previously completed actions can run again, including one whose outcome was unknown. Deleting a scenario clears its assignments.

| Command and supported arguments | Purpose |
| --- | --- |
| `list-scenarios` | List scenarios and available templates |
| `scenario-template <id> [file]` | Print or write a template |
| `import-scenario <file> [--overwrite] [--yes]` | Validate and preview; confirm import with `--yes`; allow replacement with `--overwrite` |
| `export-scenario "<name>" [file]` | Print or write the scenario |
| `rename-scenario "<old>" "<new>"` | Rename it and update assignments |
| `delete-scenario "<name>"` | Delete it and clear assignments |
| `scenario-status --challenge=<id>` | Show phase and progress |
| `scenario-dry-run --challenge=<id>` | Preview the decision now; spends nothing |
| `scenario-simulate --challenge=<id>` | Show a hypothetical timeline; spends nothing |
| `scenario-reset --challenge=<id>` | Forget one challenge's progress |
| `scenario-reset --all` | Forget all progress; also permits recovery from unreadable progress storage |
| `scenario-vocabulary` | List condition, selector and action fields |

`scenario-template` and `export-scenario` overwrite an existing output file without another confirmation. Use a new filename when you must retain its contents.

Simulation assumes successful actions and does not predict changing votes or rank. It cannot promise a real outcome.

## Logs, recovery and deletion

| Command and supported arguments | Purpose |
| --- | --- |
| `logs [--error\|--api\|--settings\|--lexicon] [--lines=<n>] [--follow]` | Show a category or lexicon report; default is 100 lines of app logs |
| `reset-windows` | Restore window positions |
| `settings-recovery retry` | Retry a pending settings import |
| `settings-recovery start-fresh [--force]` | Adopt defaults; `--force` permits this while import might still recover |
| `settings-recovery report` | Print unresolved import references |
| `settings-recovery acknowledge` | Mark the import report as seen |
| `reset-data --yes` | Irreversibly delete local app data |

Choose at most one log-category flag. `--lines` needs a positive whole number. `--follow` watches rotating files until Ctrl+C; it cannot follow `--lexicon`.

Start fresh leaves the import source file in place. It is not a retry. Acknowledging a report does not repair its references.

Before `reset-data --yes`, quit the desktop, stop the web server and stop or wait for other CLI sessions. It deletes saved login, settings, profiles, scenarios, progress, stores, logs and extracted runtime data. It does not delete the GuruShots account or reverse actions already sent.

## A first command session

The IDs below are fictitious. Replace them with values read from your own account. This example reads state and changes one challenge's future voting behavior; it does not start a voter.

```sh
./gurucli challenges
./gurucli challenges --challenge=12345
./gurucli bankroll
./gurucli set-setting exposure 80 --challenge=12345
./gurucli set-setting exposureTarget 95 --challenge=12345
./gurucli list-settings --challenge=12345
./gurucli deadlines --challenge=12345
```

With shipped defaults, lower the trigger first, then set the higher target. If this challenge already has overrides, inspect them before applying the example. Review inherited rules before starting continuous automation:

```sh
./gurucli start
```

## Optional source commands

From an existing source checkout, each command must use its pinned Node version:

```sh
source ~/.nvm/nvm.sh && nvm use && pnpm cli:help
source ~/.nvm/nvm.sh && nvm use && pnpm cli:login
source ~/.nvm/nvm.sh && nvm use && pnpm cli:status
source ~/.nvm/nvm.sh && nvm use && pnpm cli:vote
source ~/.nvm/nvm.sh && nvm use && pnpm cli:start
```

`cli:vote` performs manual voting. `cli:start` runs continuously. These are not inspection-only shortcuts.

Related: [Daily use](EN-Daily-Use) · [Currency actions](EN-Currency-Actions) · [Scenarios](EN-Scenarios) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
