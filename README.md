# CCHS Throws

A phone-friendly training tracker for a high school shot putter. Log lifts, throws, meets and recovery in one place, then share a weekly summary with a coach or mentor.

> **Not a school program.** This is a personal training tool. It is not created, endorsed, sponsored or supervised by CCHS, its athletic department, its coaching staff or the MIAA. The coach's instructions always come first, and any pain or injury should go to the athletic trainer or a doctor.

## What it does

- **Daily plan, set by the coach.** Three lift days (cleans and front squats, bench, kettlebell and med ball), Tuesday and Thursday mobility, jumps and grip work, and an optional weekend speed session.
- **Smart around meets.** Days before a meet get lighter on their own, with two light days before meets marked "big." Meet days show a warm-up checklist.
- **Throw tracking.** Best full and stand throws in practice, how much the glide adds, and the full series at meets. Only meet marks count toward the qualifying goal.
- **Strength and power checks.** Monthly sub-max checks (no one-rep max testing) set the working weights for the weeks that follow, plus broad jump and overhead med ball throw tracking.
- **Deloads and phases.** Lighter weeks are scheduled automatically across the build, push and peak phases.
- **Recovery journal.** Effort, sleep, soreness, one thing that felt good and one thing to fix.
- **Video reminder.** A "Filmed today" box, with a reminder until the clips are sent to the coach.
- **Learn section.** Technique videos for the glide and rotation, a glossary with form links and iPhone filming tips, breathing techniques for nerves and intensity, and a how-to guide with prompts for reviewing the log with an AI assistant.
- **Progress charts.** Throw metrics, meet-by-meet series with places and finals, glide gap, strength, power and sleep.
- **Quick logging.** Fold-up sections, tap-to-log sets, 1 to 10 effort buttons, and feet and inches boxes for every distance.
- **Sharing and backup.** Copy this week's log as plain text, and copy or restore a backup code.

## Privacy

There's no account, server or database. Everything an athlete logs stays in the browser on their own phone. Nobody else, including whoever hosts the page, can see it. Clearing the browser's data erases the log, so copy a backup now and then (Progress, then History).

## Using it

1. Open the site on a phone in Safari or Chrome.
2. Add it to the home screen: Share, then Add to Home Screen on iPhone, or the menu, then Add to Home screen on Android.
3. Use the same phone and browser every time.

## Changing the workouts (for the coach)

The weekly workouts live in **`plan.csv`**. Edit that one file and every athlete's app picks up the change the next time it opens, usually within about 10 minutes. Logged history is never lost.

**Two ways to edit it**

- **On GitHub:** open `plan.csv`, tap the pencil icon, make the change, then tap **Commit changes**.
- **In Excel or Google Sheets:** download `plan.csv`, edit it as a spreadsheet, save it as CSV, then on GitHub choose **Add file**, then **Upload files**, and upload it with the same name.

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

**What the types do**

- `info`: the day's title and note (one per day).
- `lift`: weight-room work. A day with any `lift` row counts as a lifting day.
- `practice`: team practice, with no log box. On a light day before a meet it switches to "a few crisp throws."
- `jump` and `grip`: dropped on light days before meets, and cut by one set in deload weeks.
- `speed`: the weekend speed session.
- `other`: anything else, like a warm-up.

**Rules that keep history safe**

- **Never reuse an id for a different exercise.** History is tied to the id, not the name or position. Rename, reorder or change sets freely.
- **To replace an exercise, give the new one a new id.** The old one's history stays in the log.
- **Keep these ids** for the automatic features: `clean`, `front-squat` and `bench` (monthly strength checks and target weights) and `broad-jump` (monthly power check).
- **Start sets and reps with a number and "x",** like `3 x 8`. That's what draws the tap-to-log set circles and lets light days halve the sets.
- **Every day from Mon to Fri needs at least an `info` row.** For a day with no extra work, leave just the `info` row.

**If something's wrong.** When the file has a mistake (a misspelled day, a duplicate id), the app keeps the last good plan and the How to use page names the row to fix.

Automatic adjustments still apply on top of the file: meet days, light days before meets, deload weeks, and the weekend speed rules. Meets, deloads and phases are still set in `index.html` (`SCHED`, `DELOAD`, `PHASES`, `TESTW`).

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `plan.csv`: the weekly workouts, editable by the coach
- `logo.png`: header logo, shown for team spirit only
- `manifest.webmanifest`: app name, colors and icons for installing on a phone
- `sw.js`: offline support; pages load from GitHub when there's signal and from a saved copy when there isn't
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`: home screen icons
- `.nojekyll`: tells GitHub Pages to publish the files as they are

Hosted with GitHub Pages. No build step and nothing to install.

## Installing on an iPhone

Open the site in Safari, tap the Share button, then Add to Home Screen. Always open it from the home screen icon: it works without signal and the log is kept safer than in a regular Safari tab.

If you change any image or icon, change the version in the first lines of `sw.js` (for example from `raider-throws-v2` to `raider-throws-v3`) so phones pick up the new files.
