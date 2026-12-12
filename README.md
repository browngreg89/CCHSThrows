# CCHS Throws

A phone-friendly training tracker for a high school shot putter. Log lifts, throws, meets and recovery in one place, then share a weekly summary with a coach or mentor.

> **Not a school program.** This is a personal training tool. It is not created, endorsed, sponsored or supervised by CCHS, its athletic department, its coaching staff or the MIAA. The coach's instructions always come first, and any pain or injury should go to the athletic trainer or a doctor.

## What it does

- **Daily plan, set by the coach in a Google Sheet.** Three lift days (cleans and front squats, bench, kettlebell and med ball), Tuesday and Thursday mobility, jumps and grip work, and an optional weekend speed session.
- **Smart around meets.** Days before a meet get lighter on their own, with two light days before meets marked "big." Meet days show a warm-up checklist.
- **Throw tracking.** Best full and stand throws in practice, how much the glide adds, and the full series at meets. Only meet marks count toward the qualifying goal.
- **Strength and power checks.** Monthly sub-max checks (no one-rep max testing) set the working weights for the weeks that follow, plus broad jump and overhead med ball throw tracking.
- **Deloads and phases.** Lighter weeks are scheduled automatically across the build, push and peak phases.
- **Recovery journal.** Effort, sleep, soreness, one thing that felt good and one thing to fix.
- **Video reminder.** A "Filmed today" box, with a reminder until the clips are sent to the coach.
- **Learn section.** Technique videos for the glide and rotation, a glossary with form links and iPhone filming tips, breathing techniques for nerves and intensity, and a how-to guide with prompts for reviewing the log with an AI assistant.
- **Progress charts.** Throw metrics, meet-by-meet series with places and finals, glide gap, strength, power and sleep.
- **Quick logging.** Fold-up sections, tap-to-log sets, 1 to 10 effort buttons, and feet and inches boxes for every distance.
- **Weekly summary.** On Sundays (and Mondays if missed) the Today screen offers to send the coach a summary of the week, which the athlete reviews before sending.
- **Sharing and backup.** Copy this week's log as plain text, and copy or restore a backup code.

## Privacy

There's no account, server or database. Everything an athlete logs stays in the browser on their own phone. Nobody else, including whoever hosts the page, can see it. Clearing the browser's data erases the log, so copy a backup now and then (Progress, then History).

## Using it

1. Open the site on a phone in Safari or Chrome.
2. Add it to the home screen: Share, then Add to Home Screen on iPhone, or the menu, then Add to Home screen on Android.
3. Use the same phone and browser every time.

## Changing the workouts (for the coach)

The workouts live in a **Google Sheet** that the coach edits. When the coach saves a change, every athlete's app picks it up the next time it opens, usually within 5 to 10 minutes. Logged history is never lost.

- **Editing:** open the sheet (shared with you as an editor) in the Google Sheets app or a browser and change the cells. There's no save button; Google saves as you type.
- **Undoing:** File, then Version history, shows every change and can restore an earlier version.
- **Backup copy:** `plan.csv` in this repo is a backup. If the sheet can't be reached, the app uses the last plan it loaded, or this file if it has never loaded the sheet.

**Tabs**

- **plan:** the daily workouts (columns below).
- **Exercises:** the exercise library (`exercise`, `id`, `type`, `log`, `minutes`). Plan rows pick an exercise by name and inherit the rest; ids are set once here and never changed.
- **Weekly focus:** one focus point or training thought per week, shown at the top of the Today screen (`week`, `focus`). A blank week is a standing focus.
- **Meets:** the meet schedule (`date`, `meet`, `location`, `time`, `team`, `big meet`, `competing by default`, `address`). The address powers a Directions button in the app.
- **Precompetition routine:** the meet-day warm-up checklist, one step per row (`step`, `details`, `minutes`).
- **Mobility:** the mobility checklist (`area`, `exercise`, `details`, `minutes`). Rows with the same area are grouped under that heading.
- **Glossary:** the Learn section's glossary (`section`, `term`, `description`, and up to three links, each a name plus a full `https://` address).
- **Technique:** the Technique page (`section`, `type`, `title`, `details`, `url`, `source`). Types: `intro`, `cue`, `video`, `extra`.
- **How to edit:** these instructions, for the coach.

The app finds each tab by its internal ID, so renaming or reordering tabs is fine, but deleting one breaks the link. Publish the **entire document** (File, then Share, then Publish to web) so the app can read every tab.

**The columns**

| Column | What to put in it |
|---|---|
| `day` | Mon, Tue, Wed, Thu, Fri, or Speed (the optional weekend speed session) |
| `type` | `info`, `lift`, `practice`, `jump`, `grip`, `speed` or `other` (see below) |
| `id` | A short permanent name, lowercase with dashes, like `front-squat`. Leave blank on `info` rows |
| `exercise` | The name the athlete sees. On an `info` row, the day's title |
| `details` | Sets and reps, like `5 x 5, moderate weight`. On an `info` row, the note shown at the top of the day |
| `log` | `lb: bar` (or `lb: each dumbbell`, etc.) for a pounds box, `none` for no box, or any other text to use as the hint in a notes box |
| `minutes` | Rough time for the time estimate. Can be blank |
| `week` | Leave blank for the standard week. Put a date (the Monday, like 1/4/2027) to plan that week ahead |

**What the types do**

- `info`: the day's title and note (one per day).
- `lift`: weight-room work. A day with any `lift` row counts as a lifting day.
- `practice`: team practice, with no log box. On a light day before a meet it switches to "a few crisp throws."
- `jump` and `grip`: dropped on light days before meets, and cut by one set in deload weeks.
- `speed`: the weekend speed session.
- `other`: anything else, like a warm-up.
- `deload`: marks a lighter week (weights about 20% lighter, jumps and grip cut by a set). Put only the week's date in the row.

**Planning weeks ahead**

- **Rows with no week** are the standard week and repeat every week.
- **Rows with a week** replace that day for that week only. List every exercise for that day, because the standard version of that day is skipped. Days you don't list for that week use the standard week.
- **A day row for a week** can also get its own `info` row to change the title and note for that day.
- **Deload weeks:** add one `deload` row per lighter week. Once the sheet has any deload rows, the sheet decides all deload weeks. With none, the app uses its built-in weeks (Dec 28 and Jan 25).
- **Weights:** the app still works out target pounds from the monthly strength checks. Plan sets, reps and intensity notes in the sheet.

**Rules that keep history safe**

- **Never reuse an id for a different exercise.** History is tied to the id, not the name or position. Rename, reorder or change sets freely.
- **To replace an exercise, give the new one a new id.** The old one's history stays in the log.
- **Keep these ids** for the automatic features: `clean`, `front-squat` and `bench` (monthly strength checks and target weights) and `broad-jump` (monthly power check).
- **Start sets and reps with a number and "x",** like `3 x 8`. That's what draws the tap-to-log set circles and lets light days halve the sets.
- **Every day from Mon to Fri needs at least an `info` row.** For a day with no extra work, leave just the `info` row.

**If something's wrong.** When the sheet has a mistake (a misspelled day, a duplicate id), the app keeps the last good plan and the How to use page names the row to fix.

Automatic adjustments still apply on top of the file: meet days, light days before meets, deload weeks, and the weekend speed rules. Phases and check weeks are still set in `index.html` (`PHASES`, `TESTW`); the meet list in `SCHED` is only a backup for when the sheet can't be reached. The sheet's address is `SHEET` in `index.html`.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `plan.csv`: backup copy of the workouts (the coach edits the Google Sheet)
- `logo.png`: header logo, shown for team spirit only
- `manifest.webmanifest`: app name, colors and icons for installing on a phone
- `sw.js`: offline support; pages load from GitHub when there's signal and from a saved copy when there isn't
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`: home screen icons
- `.nojekyll`: tells GitHub Pages to publish the files as they are

Hosted with GitHub Pages. No build step and nothing to install.

## Installing on an iPhone

Open the site in Safari, tap the Share button, then Add to Home Screen. Always open it from the home screen icon: it works without signal and the log is kept safer than in a regular Safari tab.

If you change any image or icon, change the version in the first lines of `sw.js` (for example from `raider-throws-v2` to `raider-throws-v3`) so phones pick up the new files.
