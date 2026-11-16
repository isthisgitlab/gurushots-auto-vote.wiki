# Remote access

[Home](Home) · [Latviski](LV-Remote-Access)

Remote access lets a phone control the app running on your computer. The computer remains the voter. Keep the computer awake and connected to the network, and keep the app open.

This page follows the [version coverage](Home#version-coverage) listed on Home.

## Understand the pairing link first

The pairing link contains a control key. Anyone who obtains the link or its QR code can control allowed actions, including spending keys, swaps, fills and coins. It is not a read-only dashboard.

Do not post the link in an issue, message, screenshot or shared note. Avoid putting it into services that sync or share clipboard contents.

## Pair a phone

1. On the computer, click the Settings cog → Application Settings → Remote access.
2. Enable Allow control from your phone.
3. Click Show to reveal the QR code, or Copy link.
4. Open the link on your phone.
5. Wait for Connected before sending an action. The desktop's connection count increases when pairing succeeds.

You can add the connected page to the phone's Home Screen. This saves access to the pairing link. The desktop shows how many phones are connected. Up to three phones can connect at once.

A paired phone does not need a second GuruShots login. Account login and logout remain on the computer.

## Use the phone as a controller

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/application.png)

The phone can inspect challenges and balances, change allowed settings and request supported challenge actions. Automatic voting still runs on the computer.

Theme, language, Compact Cards and Actions on Compact Cards are phone-local view preferences. Change them in the phone page's Settings. They affect that phone's view, not the computer's view.

Some operations remain on the computer, including:

- Signing in and out.
- Turning remote access on or off and resetting pairing.
- Downloading and installing updates.
- Deleting local data or resetting all settings or global defaults.
- Reading local log files.
- Importing scenarios and resetting all scenario progress.

The remote page can show earlier messages from the live log and request some narrower changes, such as resetting one challenge's scenario progress. Treat those as real changes with the same consequences as local actions.

## Handle a disconnected spend

Spending actions are sent once while connected. They are not queued for later delivery.

If the connection ends after an action was sent, the outcome may be unknown. Unknown does not mean failed. The computer or GuruShots may already have accepted the action.

1. Reconnect or inspect the desktop.
2. Refresh the challenge and balance.
3. Check whether the action took effect before trying again.

Do not clear saved records of coin spending or reset scenario progress merely to clear an unknown-result message. These changes can permit repeated spending or actions.

## Reset or remove pairing

If the link may have leaked, press Reset pairing on the computer. This creates a new key, disconnects all phones and invalidates the old link. Pair each trusted phone again.

The computer keeps its pairing key with the app's local data. Delete all local data removes that key as well as your other app data. Use Reset pairing when you only need to revoke the old link; it does not require deleting your settings.

Copies can remain on the phone in bookmarks, Home Screen icons, browser history, synced history, the clipboard and QR-scanner history. The active tab also uses session storage, temporary browser storage for that tab. Closing the tab removes that session copy, but not the other copies. Remove saved links and clear the relevant history separately.

## Android remote mode

On Android, open Control my computer from the login screen or Settings. Paste the computer's whole pairing link into Pairing link and click Connect. The phone stops its own voting before entering remote mode.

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

The connection can use public relay services to find the computer and carry encrypted messages when a direct connection is unavailable. Those services can see connection information, traffic timing and approximate message sizes, and can record encrypted messages. Someone who later obtains the pairing key may be able to decrypt captured messages. The paired computer also sees the phone's IP address. Encryption does not remove these privacy limits.

Related: [Desktop, Android and web](EN-Desktop-Android-and-Web) · [Daily use](EN-Daily-Use) · [Troubleshooting and data](EN-Troubleshooting-and-Data)
