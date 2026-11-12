# Application settings

[Home](Home) · [Latviski](LV-Settings-Application)

Application preferences control the interface, clock interpretation, session retention and request behavior. They are separate from challenge voting settings and from values that the app manages automatically.

This guide follows the current development version. See [version coverage](Home#version-coverage) before comparing it with your installed release.

Open the cog button **Settings → Application Settings** for appearance, language, timezone and connection preferences. For startup and discovery controls, open **Core → General**.

## Find and save a setting

1. Open **Settings** and select **Application Settings** for interface and connection preferences.
2. Use the filter to find the setting by its displayed name or description.
3. Change the value and choose **Save**.
4. Check any highlighted invalid value before leaving.

When the filter finds a setting name, name matches take priority over description-only matches. A matching section title can reveal its whole section. Clear the filter if a nearby setting seems to have disappeared.

The main Save action is not a substitute for the separate save controls in profile, rule or scenario editors. Follow their own controls and any unsaved-work prompt. Hiding a section with the filter does not mean its draft was discarded.

A reset control restores the applicable default. In challenge settings, removing an override can reveal a rule or profile value rather than the built-in default. Read [Challenge rules and profiles](EN-Challenge-Rules-and-Profiles) before resetting inherited behavior.

## Appearance and language

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/application.png)

Open **Settings → Application Settings**. In **Theme**, choose a color scheme; in **Language**, choose **English** or **Latviešu**. Click **Save**.

| Setting | Default | Choice, purpose and example |
|---|---|---|
| **Theme** | **Light** | Choose a theme from the list. For example, choose **Dark** for a darker screen. This changes appearance, not voting. |
| **Language** | **English** | Choose **English** or **Latviešu**. The interface changes language while the voting choices stay the same. |

The theme list offers Light, Dark, Cupcake, Bumblebee, Emerald, Corporate, Synthwave, Retro, Cyberpunk, Valentine, Halloween, Garden, Forest, Aqua, Lo-Fi, Pastel, Fantasy, Wireframe, Black, Luxury, Dracula, CMYK, Autumn, Business, Acid, Lemonade, Night, Coffee, Winter, Dim, Nord, Sunset, Caramel Latte, Abyss and Silk.

On a paired remote page, theme, language and compact-card choices belong to that device. Changing the phone's view does not change how the app you are controlling votes.

## Timezone and custom zones

Open **Settings → Application Settings → Timezone**. The default is **Europe/Riga**. This app-wide choice controls daily voting and submission times, time display and challenge close-time rules.

1. Choose **Europe/Riga** or **UTC**, or use the **+** button to add a supported timezone such as **Europe/London**.
2. Select the zone you want to use.
3. Click **Save** and check the displayed challenge times.

Adding a valid custom zone selects it immediately in the form. The **×** button removes the selected custom zone and selects **Europe/Riga**. Click **Save** to keep either change. The built-in Europe/Riga and UTC choices cannot be removed this way.

For example, a daily voting time of 09:00 follows Europe/Riga while that zone is selected, even when the computer is elsewhere. A relative time such as 4 hours before close still follows the actual challenge deadline.

A timezone name the device does not recognize can result in UTC times. Check the display after adding a zone. Daily events can shift around daylight-saving changes. See [Voting and timing](EN-Voting-and-Timing).

## Check frequency

Open **Settings → Application Settings → Check Frequency**. Enter whole minutes in **Min** and **Max**, then click **Save**.

Keep **Max** at least as large as **Min**. The interface raises it when necessary.

The application preference **Check Frequency** has two fields:

| Field | Default | Bounds and unit |
|---|---|---|
| **Min** | 3 | 1–60 minutes. |
| **Max** | 3 | 1–60 minutes |

Both are global. Equal values give a fixed normal interval. Different values let each cycle choose a random interval between them.

Example: Min 3 and Max 5 gives normal checks between 3 and 5 minutes apart. It does not prevent an earlier check at a deadline boundary.

Do not make the normal interval shorter merely to imitate a final push. **Last Minute Check Frequency** separately controls the faster final checks. The timing page explains the boundaries, minimum gap and fetch-failure retry behavior.

## Request reliability

Open **Settings → Application Settings → Reliability**. Change the fields below and click **Save**. They apply to the whole app.

| Setting | Default and limits | What to choose and why |
|---|---|---|
| **API Retries** | 3; whole numbers 0–10 | Choose how many times eligible temporary failures can be retried. For example, 2 allows two retries after the initial request. Zero disables these retries. |
| **Retry Delay (ms)** | 1000; whole numbers 100–10,000, in 100 ms steps | Sets the starting delay before retries; later waits increase. One thousand milliseconds is one second. For example, choose 2000 for a two-second starting delay. |

These controls do not make every action retry. Currency spending is handled separately. An unanswered request can still have taken effect; do not treat it as permission to spend again. Changing retries cannot correct invalid login details.

## Login retention

On the login screen, turn **Stay logged in** on or off before signing in. It is off by default.

Enable it when you want the app to retain sign-in state for later launches. Leave it off when you want to sign in again. For example, a shared computer may call for retention off, while an unattended personal instance may need retention on to resume after relaunch.

This preference does not itself start voting. Session restoration and automatic-voting restoration are separate.

Never paste saved authentication data into a support issue, wiki example or shared configuration.

## Startup, discovery and compact cards

For the first two controls, open **Settings → Core → General**. For compact cards, open **Settings → Application Settings → Display**. Change the field or switch and click **Save**. Compact Cards also supports a challenge-specific choice through that challenge's settings.

| Setting | Default; choices; scope | Explanation and example |
|---|---|---|
| **Wait after launch before resuming auto-vote** | 60 seconds; integer 0–3600; global. | Delays restoration of an interrupted automatic session. `0` resumes immediately. For example, 120 gives you a launch-time opportunity to inspect settings before resumed automation acts. |
| **Show upcoming challenges starting within** | 24 hours; integer 0–168; global. | Shows challenges in Discover that will start within the number of hours you choose. `0` shows only open challenges. For example, 48 lets you prepare chosen photos for challenges starting within two days. |
| **Compact Cards** | Off; switch; global default with per-challenge overrides. | Uses a smaller challenge card. For example, keep most challenges compact and one important challenge detailed. It changes presentation, not automation. |
| **Actions on Compact Cards** | Off; switch; global. | Shows action buttons on compact cards. For example, enable it to reach manual actions without expanding each card. It has no effect on detailed-card automation. |

During the startup wait, **Start now** begins the session immediately and **Don't resume** cancels restoration. The delay is measured from app launch, not from when you happen to open the settings dialog.

An already running Android background service can continue without a new startup wait.

Discovering an upcoming challenge does not join it before it opens. Selecting photos in advance also does not join it.

On a paired remote, compact-card preferences belong to that device's view. They do not change the voting app's actions.

## Saved data and privacy

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/about-data.png)

Use the app's Start, Stop and update controls rather than trying to change saved session information yourself. The app remembers session restoration, skipped updates, notice acknowledgements and window placement automatically.

Saved local data can contain your sign-in details, preferences, challenge choices and scenario progress. A reset of preferences is not a promise that every credential or saved copy is removed. Before sharing logs or a backup, review it for private account information. See [Troubleshooting and data](EN-Troubleshooting-and-Data) for supported removal and recovery steps.

On a paired remote page, appearance and compact-card preferences belong to that device. Other choices control the app that is doing the voting. Closing a remote tab does not invalidate saved copies of its pairing link; use **Reset pairing** when access must be revoked.

## Related pages

[Voting settings](EN-Settings-Voting) · [Boost and Turbo settings](EN-Settings-Boost-and-Turbo) · [Voting and timing](EN-Voting-and-Timing) · [Remote access](EN-Remote-Access) · [Desktop, Android and web](EN-Desktop-Android-and-Web)
