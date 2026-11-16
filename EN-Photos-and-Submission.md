# Photos and submission

[Home](Home) · [Latviski](LV-Photos-and-Submission)

Submitting a photo adds it to a challenge. Spending a fill raises exposure. These are separate actions: submitting photos does not spend your fill balance.

This page follows the [version coverage](Home#version-coverage) listed on Home. The project is independent and is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run only one voting instance.

## Submit photos yourself

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/photo-chooser.png)

A challenge card with empty entry slots offers **+1**, **+N** and **Pick photos…**.

- **+1** chooses and submits one photo.
- **+N** chooses photos for all remaining slots immediately. It ignores the automatic spacing between submissions.
- **Pick photos…** lets you inspect and select photos before submitting.

These manual actions work with **Auto-Submit Missing Entries** off. They also remain available under **Manual Only**.

To choose a photo:

1. Open **Pick photos…** on the challenge card.
2. Press **Load photos**, search for a tag, or press **Auto**.
3. Select the photos you want.
4. Check the number of available slots and confirm the submission.

**Auto** displays up to five suggestions. It does not submit them. Select suggestions individually or use **Add suggestions**. With one free slot, Add suggestions replaces the selection with the top suggestion. Suggestions follow the photo-ranking rules, but the next scheduled submission may choose a different photo.

## Search, sort and refresh the library

Typing at least three letters offers matching library tags. Selecting a tag searches for that tag.

**Order** controls how the library is read: **Votes**, **Newest** or **Oldest**. **Then sort loaded photos by** rearranges only photos already loaded:

- **Library order** keeps the library order.
- **Ratio (votes per view)** compares votes with views.
- **Likes** sorts by likes.
- **Guru picks** sorts by Guru picks.

The last three need **Show stats**. Reading statistics makes additional GuruShots requests.

Use **Load more photos** to read another batch. The chooser hides photos refused by the challenge and reports the hidden count. Photos that won a challenge are excluded because they cannot be entered again.

The app can reuse a recent challenge list for five minutes. After a submission or swap elsewhere, the list may therefore show outdated information about which photos are allowed. Press **Refresh** after uploading a photo, entering it in another challenge, or receiving a win. A won photo already saved in Chosen Photos remains there until you remove it.

## Chosen Photos

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/chosen-photos.png)

**Chosen Photos** is a preference list of up to 20 unique photos. Automatic joining, submission and swap selection consider usable chosen photos first. GuruShots eligibility still applies.

Normally the app ranks the chosen photos among themselves, then uses its normal ranking for any remaining places. **Use Chosen Photos in the order I picked them** instead tries the saved order. It skips unusable photos without moving other usable photos ahead through ranking.

To prepare a list:

1. Open the challenge card’s cog, find **Chosen Photos**, and click **Choose photos**. For an unjoined challenge, use **Choose photos** in **Discover Challenges**.
2. Select the photos in your preferred order and click **Use these photos**.
3. In the challenge’s settings, enable **Submit Only Chosen Photos** if ordinary automatic selection must stay within that list.
4. Click **Save** in the settings window.

For defaults shared by challenges, open **Settings → Entries → Auto-Submit** instead. A chosen list prepares future selection; use Pick photos… when you want to submit selected photos now.

Deselecting and selecting a photo again puts it last. The chooser numbers the saved order.

With chosen-only mode off, the app removes submitted photos only from the challenge’s own Chosen Photos list. When that list becomes empty, the app removes it and inheritance can resume. Inherited lists remain unchanged. With chosen-only mode on, the list stays and entered photos are skipped. A list does not reserve one photo for several challenges.

With Submit Only on and a chosen list in effect, entered photos remain listed but are skipped for further submissions. When none is usable, ordinary automatic joining or submission waits. Turning on the switch does not select photos. It limits selection only when a Chosen Photos list applies to the challenge.

### Exceptions to chosen-only submission

Submit Only is not a universal prohibition on other photos:

- Manual **Join**, **+1** and **+N** can choose another photo.
- **Emergency Submit** ignores it.
- A join with a saved record of coin spending can retry with an automatic photo, unless Manual Only prevents that automatic retry.
- Manual swap suggestions and **Pick photos… → Auto** can offer other photos.
- Automatic swaps and scenario swaps using “best” do enforce the chosen-only restriction.

Scenario actions that name a remembered photo use that photo directly. Submit Only Chosen Photos does not restrict this explicit choice.

For a plan that must leave unused slots empty, disable Emergency Submit for that challenge as well. Use Manual Only when all automatic actions must stop.

A list does not reserve one photo for several challenges.

## How automatic photo selection works

The app searches GuruShots’ photo-tag index using your photo tags or words from the challenge theme. It also tries related library tags. If that search finds nothing suitable, it can search the eligible library.

The app compares the meaning of the challenge theme with the words describing each photo. When it cannot compare those meanings, it looks for matching words and labels instead. Photo popularity also helps determine the order. When joining a challenge, the app gives preference to GuruShots-recommended photos.

**Must Include Tags** requires every specified tag. **Should Include Tags** gives preference without requiring a match. **Submit Even Without a Tag Match** allows a fallback when nothing satisfies the hard tag filter.

Chosen photos must still meet the challenge’s entry requirements. Allowing a photo without all required tags needs Submit Even Without a Tag Match to be on. With chosen-only mode on, the app checks only your chosen list for photos matching all required tags. Otherwise, it checks all photos being considered for submission. If a photo outside your chosen list matches all required tags, the app will not relax those requirements for a chosen photo that does not match.

The app reads the title and description together. Descriptive words such as “epic” can be removed through **Ignore These Words in Challenge Titles**. Remove a word from that list if it matters to the actual subject.

For open themes, the app skips searching for a particular subject, comparing photos with a theme and checking their images. Popularity and your explicit tag preferences still matter. Description exclusions, such as “no people,” and letter challenges also affect selection. Those restrictions can relax when no photo fits and Submit Even Without a Tag Match allows it.

Automatic swaps do not bring back photos previously swapped out of that challenge. Ordinary submission can reuse a swapped-out photo named in Chosen Photos, subject to current eligibility.

## Local image review and uncertain subjects

In a full build, the app can check the images of up to 12 of its highest-ranked photos on your device. It can change their order based on what they appear to show, how well they fit the theme and their popularity. This check cannot guarantee that a photo meets the challenge rules.

The image check can leave the order unchanged when it cannot confidently match a photo to the subject. Missing files, an error or cancellation can also leave the existing order in use. Lite builds do not include this image check.

An image check that gives no answer does not confirm that a photo fits the theme. After an automatic submission, the app can also compare the meaning of the words describing the photo and its subject tags with the challenge theme. It can therefore treat the photo as possibly off-topic even when the image check gives no answer.

The app does not treat user-chosen or manually submitted photos as possibly off-topic for this protection. It does not apply this check to open themes either.

**Protect uncertain auto-submitted photos**, on by default, protects against some automatic Boost and Turbo uses:

- Boost protection does not block a photo pinned for Boost, a photo selected after a Turbo reservation stops blocking Boost, a Boost with its own time limit for use or an action in the emergency window.
- Turbo protection skips an uncertain target unless it is pinned or the challenge is in the emergency window.

This setting concerns whether the photo appears to show the subject. It does not resolve an uncertain network submission or guarantee protection from every action.

## Automatic and emergency submission

![App screen in test mode](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/en/auto-submit.png)

Open **Settings → Entries → Auto-Submit**. Enable **Auto-Submit Missing Entries**, adjust **Auto-Submit Schedule** or **Auto-Submit Clock Times**, and click **Save**. To keep the change within one challenge, use its card’s cog. Review **Emergency Submit** separately because it can act even when ordinary auto-submit is off.

Ordinary auto-submit adds at most one photo per cycle. The default four-photo schedule aims for two entries with 30 minutes left, three with 20 minutes left and four with 10 minutes left.

With **Submit the Photo Pinned for Boost Automatically** enabled, the next due Auto-Submit gives an eligible missing Boost-pinned photo priority over other choices. The photo must be among Chosen Photos. If Boost is due first, the photo can be submitted then. This does not advance Boost application. See [Boost](EN-Boost) for free-slot, wait and failure conditions.

For fewer allowed entries, the schedule shifts toward the end. In a two-photo challenge, the second entry uses the final schedule time: 10 minutes before close. Starting late causes catch-up one photo per cycle.

Clock-time windows can also request submissions. A window targets all allowed slots, but ordinary submission still adds one photo per cycle.

Emergency Submit defaults to the last five minutes. It can submit remaining photos despite ordinary waiting, hard tag restrictions or chosen-only selection. The same window can apply available Boost and won Turbo even when ordinary automatic application is off. Pins still restrict their targets.

**Vote on New Entry** can trigger voting after a new entry is detected. It respects blocking rules and never votes beyond the target selected by the winning voting rule.

For example, with a normal trigger of 60% and target of 80%, a new photo at 70% can trigger voting to 80%. It does not request voting beyond 80%. A voting pause postpones that request.

## Keep one challenge entirely manual

Enable **Manual Only** in that challenge’s settings. It stops automatic joining, submission, swapping, voting, Boost, Turbo, key use, exposure fills and scenario steps. Manual buttons remain available. **Run** is hidden and Vote All skips the challenge.

Turning Manual Only off resumes automation from the saved situation. A scenario can then encounter conditions that became true while it was paused.

## Related pages

[Photo and joining settings](EN-Settings-Photos-and-Joining) · [Joining challenges](EN-Joining-Challenges) · [Boost](EN-Boost) · [Turbo](EN-Turbo) · [Voting and timing](EN-Voting-and-Timing)
