# Photos and submission

[Home](Home) · [Latviski](LV-Photos-and-Submission)

Submitting a photo adds it to a challenge. Spending a fill raises exposure. These are separate actions: submitting photos does not spend your fill balance.

This guide covers **1.15.8-beta.0**. Stable **1.15.7** can behave differently. The project is independent and is not affiliated with, endorsed or sponsored by GuruShots. Automation can cause account restrictions or suspension. Run only one voting instance.

## Submit photos yourself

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

**Auto** displays up to five suggestions. It does not submit them. Select suggestions individually or use **Add suggestions**. With one free slot, Add suggestions replaces the selection with the top suggestion. Suggestions use the photo-ranking rules, but do not reproduce the exact next scheduled submission.

## Search, sort and refresh the library

Typing at least three letters offers matching library tags. Selecting a tag searches for that tag.

**Order** controls how the library is read: **Votes**, **Newest** or **Oldest**. **Then sort loaded photos by** rearranges only photos already loaded:

- **Library order** keeps the library order.
- **Ratio (votes per view)** compares votes with views.
- **Likes** sorts by likes.
- **Guru picks** sorts by Guru picks.

The last three need **Show stats**. Reading statistics makes additional GuruShots requests.

Use **Load more photos** to read another batch. The chooser hides photos refused by the challenge and reports the hidden count. Photos that won a challenge are excluded because they cannot be entered again.

A recent challenge listing can be reused for five minutes. Eligibility can therefore lag behind a submission or swap elsewhere. Press **Refresh** after uploading a photo, entering it in another challenge, or receiving a win. A won photo already saved in Chosen Photos remains there until you remove it.

## Chosen Photos

**Chosen Photos** is a preference list of up to 20 unique photos. Automatic joining, submission and swap selection consider usable chosen photos first. GuruShots eligibility still applies.

Normally the app ranks the chosen photos among themselves, then uses its normal ranking for any remaining places. **Use Chosen Photos in the order I picked them** instead tries the saved order. It skips unusable photos without moving other usable photos ahead through ranking.

To prepare a list:

1. Open the challenge settings or **Choose photos** in Discover.
2. Select the photos in your preferred order.
3. Set **Submit Only Chosen Photos** if automatic selection must stay within that list.
4. Save with **Use these photos**.

Deselecting and selecting a photo again puts it last. The chooser numbers the saved order.

With chosen-only mode off, the app removes entered IDs only from the challenge’s own Chosen Photos list. When that list becomes empty, the app removes it and inheritance can resume. Inherited lists remain unchanged. With chosen-only mode on, the list stays and entered photos are skipped. A list does not reserve one photo for several challenges.

With Submit Only on and a chosen list in effect, entered photos remain listed but are skipped for further submissions. When none is usable, ordinary automatic joining or submission waits. The switch alone supplies no photos and has no limiting effect when no chosen list reaches the challenge.

### Exceptions to chosen-only submission

Submit Only is not a universal prohibition on other photos:

- Manual **Join**, **+1** and **+N** can choose another photo.
- **Emergency Submit** ignores it.
- A paid join already charged can retry with an automatic photo, unless Manual Only prevents that automatic retry.
- Manual swap suggestions and **Pick photos… → Auto** can offer other photos.
- Automatic swaps and scenario swaps using “best” do enforce the chosen-only restriction.

Scenario actions that name a remembered photo use that photo directly. Submit Only Chosen Photos does not restrict this explicit choice.

For a plan that must leave unused slots empty, disable Emergency Submit for that challenge as well. Use Manual Only when all automatic actions must stop.

A list does not reserve one photo for several challenges.

## How automatic photo selection works

The app searches GuruShots’ photo-tag index using your photo tags or words from the challenge theme. It also tries related library tags. If that search finds nothing suitable, it can search the eligible library.

The ranking considers semantic theme fit, or keyword and label matches when semantic information is unavailable. Popularity information helps distinguish candidates. For joining, GuruShots-recommended photos receive preference.

**Must Include Tags** requires every specified tag. **Should Include Tags** gives preference without requiring a match. **Submit Even Without a Tag Match** allows a fallback when nothing satisfies the hard tag filter.

Chosen photos must still meet eligibility requirements. This fallback requires Submit Even Without a Tag Match. With chosen-only mode on, the app evaluates hard-tag fallback within the chosen list. Otherwise, it evaluates the whole candidate pool. A matching unchosen candidate can therefore prevent relaxing the hard tags for an unmatched chosen photo.

The app reads the title and description together. Descriptive words such as “epic” can be removed through **Ignore These Words in Challenge Titles**. Remove a word from that list if it matters to the actual subject.

Open themes skip themed search, semantic theme ranking and visual review. Popularity and your explicit tag preferences still matter. Description exclusions, such as “no people,” and letter challenges also affect selection. Their filters can relax when no photo fits and Submit Even Without a Tag Match allows fallback.

Automatic swaps do not bring back photos previously swapped out of that challenge. Ordinary submission can reuse a swapped-out photo named in Chosen Photos, subject to current eligibility.

## Local image review and uncertain subjects

Full builds can review up to 12 leading candidates with the local image model. It can reorder photos according to subject evidence, theme fit and popularity. It cannot guarantee that a photo meets the challenge rules.

The model can abstain when it has no confident visual match. Missing assets, errors or cancellation can also leave the existing ranking in use. Lite builds do not provide the bundled local image review.

No visual judgment is different from confirmed subject evidence. After an automatic submission, the app can also use semantic and subject-tag evidence to record uncertainty. A model that abstains does not guarantee that no uncertainty is recorded.

Chosen photos and manually submitted photos are exempt from this uncertainty recording. Open themes are exempt too.

**Protect uncertain auto-submitted photos**, on by default, protects against some automatic Boost and Turbo uses:

- Boost protection does not block a pinned target, a release-time target, a timer-available Boost or an action in the emergency window.
- Turbo protection skips an uncertain target unless it is pinned or the challenge is in the emergency window.

This setting concerns whether the photo appears to show the subject. It does not resolve an uncertain network submission or guarantee protection from every action.

## Automatic and emergency submission

Ordinary auto-submit adds at most one photo per cycle. The default four-photo schedule aims for two entries with 30 minutes left, three with 20 minutes left and four with 10 minutes left.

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
