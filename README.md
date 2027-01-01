# Still Water

A home-screen web app to replace the reflex of opening Instagram, LinkedIn, YouTube or news.

Files: `index.html` (the whole app), `manifest.webmanifest`, `sw.js` (offline cache), `icon-*.png`.
Data (your log, intentions) stays in the phone's browser storage only.

## Put it on your iPhone

It needs to be served over HTTPS. Any free static host works, for example:

- **Netlify Drop**: open app.netlify.com/drop, drag this folder in, get a URL.
- **GitHub Pages**: push this folder to a repo, Settings → Pages → deploy from branch.
- **Cloudflare Pages**: upload this folder as a direct upload project.

Then on the iPhone: open the URL in Safari → Share → Add to Home Screen.

## Make it intercept the feeds

Shortcuts → Automation → New → App → pick Instagram, LinkedIn, YouTube, News →
"Is Opened", Run Immediately → action "Open URLs" with `https://<your-url>/#urge`.

Direct links: `#urge`, `#focus`, `#calm`, `#gym`, `#log`, `#breathe`, `#still`, or with a length: `#still-5`, `#breathe-3`.

## App blocker

Breathe & reset → App blocker locks social apps behind a slow breath (15, 30 or 60 s, no skip).
Afterwards you either let it go or open the app for 10 minutes; then it locks again.
iPhone doesn't let web apps block apps, so two Shortcuts do it (steps are in the app):
"Still Gate" runs from an App "Is Opened" automation and opens `#gate-30` unless Still Pass ran in the last 10 minutes;
"Still Pass" saves the current time to `still-pass.txt` and opens the app by its URL scheme.
Links: `#gate`, `#gate-30` (seconds), `#gate-youtube`, `#gate-youtube-30`.

## Gym and weight

The Gym card on Today marks each day (went, rest day, didn't go) and logs your weight in kg, with a 14-day trend
and the change against a week ago. On the Gym page, set your goal (lose, keep or gain); History then marks each
weigh-in with ▼/▲, coral when it moves toward your goal, and shows the period's weight chart and change.

## Study focus

Pomodoro blocks (tap a 25/5 or 50/10 block, switchable between blocks; long break every 100 min) with a daily study goal.
Every finished block grows a lotus on the lake for the rest of the day; stopping after 5+ minutes leaves a lily pad.
The sun climbs while you focus and sets during the break. The timer keeps time across locking the phone or closing the app.
Study minutes are tracked separately from mindfulness practice; the log shows the last 7 days, subjects and a study streak.

On iPhone/iPad, turn on "Ring my iPhone when a block ends" in Study focus: with a one-time Shortcut called
"Still Timer" (action: Start Timer, duration = Shortcut Input seconds), each block also starts a Clock timer,
so the phone rings at the end even when the app is in the background.

## Calendar

The Calendar tab opens on a Day view like the iPhone Calendar: a week strip, an hour timeline with your events,
a red now line, and a coral rail where you actually studied. Tap + Add or an empty hour to add an event (Study, Meeting, Other).
In To-do, a task's Schedule button puts it on today's timeline; ticking the task marks the block done.
Archive finished tasks to clear them from To-do; they stay under Archived, can be put back, and still count in the Calendar.
The + after the list names adds your own list; tap the open list's name to rename or delete it. Its tasks count as "other".
The Board button shows the open list as To do, Doing and Done columns: hold and drag a card, or tap it for buttons.
To bring in your iPhone Calendar, make a "Still Calendar" Shortcut (steps are in the app under iPhone Calendar)
that copies upcoming events as `start|end|title|all day` lines, then tap Paste events.

## iPad and landscape

Turned sideways on a tablet or wider screen (landscape, 700px+), the lake fills the left side and the panel sits on the right,
with a large desk-clock countdown during focus. Prop the iPad up while you study and watch the lotus grow.
