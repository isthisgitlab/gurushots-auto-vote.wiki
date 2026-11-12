# Remote access

[Home](Home) · [Latviski](LV-Remote-Access)

Remote access lets a phone control the app running on your computer. The computer remains the voter. Keep it awake, connected and open.

This page follows the [development version coverage](Home#version-coverage). Do not assume that stable `1.15.7` or the published beta has identical remote behavior.

## Understand the pairing link first

The pairing link contains a control key. Anyone who obtains the link or its QR code can control allowed actions, including spending keys, swaps, fills and coins. It is not a read-only dashboard.

Do not post the link in an issue, message, screenshot or shared note. Avoid putting it into services that sync or share clipboard contents.

## Pair a phone

1. On the computer, open Settings → Application Settings → Remote access.
2. Enable Allow control from your phone.
3. Press Show to reveal the QR code, or Copy link.
4. Open the link on your phone.
5. Wait for Connected before sending an action.

You can add the connected page to the phone's Home Screen. This saves access to the pairing link. The desktop shows how many phones are connected. Up to three phones can connect at once.

A paired phone does not need a second GuruShots login. Account login and logout remain on the computer.

## Use the phone as a controller

The phone can inspect challenges and balances, change allowed settings and request supported challenge actions. Automatic voting still runs on the computer.

Theme, language, `compactCards` and `compactCardActions` are phone-local view preferences. Changing them on the remote page does not change the computer's view.

Some operations remain on the computer, including:

- Signing in and out.
- Turning remote access on or off and resetting pairing.
- Downloading and installing updates.
- Deleting local data or resetting all settings or global defaults.
- Reading local log files.
- Importing scenarios and resetting all scenario progress.

The remote page can show the live log backlog and request some narrower changes, such as resetting one challenge's scenario progress. Treat those as real changes with the same consequences as local actions.

## Handle a disconnected spend

Spending actions are sent once while connected. They are not queued for later delivery.

If the connection ends after an action was sent, the outcome may be unknown. Unknown does not mean failed. The computer or GuruShots may already have accepted the action.

1. Reconnect or inspect the desktop.
2. Refresh the challenge and balance.
3. Check whether the action landed before trying again.

Do not reset payment claims or scenario progress merely to clear an unknown-result message. Those resets can permit another charge or repeated action.

## Reset or remove pairing

If the link may have leaked, press Reset pairing on the computer. This creates a new key, disconnects all phones and invalidates the old link. Pair each trusted phone again.

The desktop stores pairing state in `remote-access.json` in its app-data folder. Deleting all local data removes it.

Copies can remain on the phone in bookmarks, Home Screen icons, browser history, synced history, the clipboard and QR-scanner history. The active tab also uses session storage. Closing the tab removes that session copy, but not the other copies. Remove saved links and clear the relevant history separately.

## Android remote mode

Control my computer is available from the Android login screen and Settings. It accepts the computer's pairing link and stops the phone's own voting before entering remote mode.

Disconnect leaves remote mode and removes its saved Android pairing key. The phone's own auto-vote remains off until you start it again. Check which device is responsible before starting another voter.

## Connection problems and privacy

| Status or symptom | What to check |
| --- | --- |
| Connecting or Offline | Computer awake, app window open, network available |
| Offline or reset after a key change | Scan the current QR code |
| Too many phones | Close another connected phone page, then reload |
| Browser too old | Update the browser |
| Update the computer or phone app | Update the side named in the message |
| Cannot connect on this network | Try another network or Wi-Fi |
| macOS connection remains pending | Allow Local Network access in system Privacy & Security settings |
| Connected via relays | The connection works through public relays and may be slower |

The current development transport uses public Nostr relays and STUN. Relays can see connection information, encrypted traffic, timing and approximate message sizes. They can record encrypted messages. Someone who later obtains the pairing key may be able to decrypt captured messages. The paired computer also sees the phone's IP address. Encryption does not remove these privacy limits.

Related: [Desktop, Android and web](EN-Desktop-Android-and-Web) · [Daily use](EN-Daily-Use) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
