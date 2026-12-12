# CCHS Throws

A phone-friendly training tracker for a high school shot putter. Log lifts, throws, meets and recovery in one place, then share a weekly summary with a coach or mentor.

> **Not a school program.** This is a personal training tool. It is not created, endorsed, sponsored or supervised by CCHS, its athletic department, its coaching staff or the MIAA. The coach's instructions always come first, and any pain or injury should go to the athletic trainer or a doctor.

## What it does

- **Daily plan.** Three lift days (cleans and front squats, bench, kettlebell and med ball), Tuesday and Thursday mobility, jumps and grip work, and an optional weekend speed session.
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

## Changing the plan

The schedule lives near the top of the script in `index.html`:

| List | What it controls |
|---|---|
| `PLAN` | Each weekday's title, notes and exercises |
| `SPRINT` | The weekend speed session |
| `MIN` | Time estimates |
| `SCHED`, `KEYD` | Preset meets and key dates |
| `PHASES`, `DELOAD`, `TESTW` | Training phases, deload weeks and check weeks |

To change sets, reps or notes, edit the text. Add new exercises at the **end** of a day's list. Saved entries are matched to an exercise's position in the list, so reordering or deleting earlier exercises can attach old weights to the wrong one.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `logo.png`: header logo, shown for team spirit only
- `manifest.webmanifest`: app name, colors and icons for installing on a phone
- `sw.js`: offline support; pages load from GitHub when there's signal and from a saved copy when there isn't
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`: home screen icons
- `.nojekyll`: tells GitHub Pages to publish the files as they are

Hosted with GitHub Pages. No build step and nothing to install.

## Installing on an iPhone

Open the site in Safari, tap the Share button, then Add to Home Screen. Always open it from the home screen icon: it works without signal and the log is kept safer than in a regular Safari tab.

If you change any image or icon, change the version in the first lines of `sw.js` (for example `raider-throws-v2`) so phones pick up the new files.
