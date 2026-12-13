# The Grind Log

A small shared workout log for a group of friends. Everyone logs bodyweight exercises (pushups, squats, pullups) every night, and the app tracks streaks and skipped days so nobody quietly falls off.

**Live demo:** https://ramikaber.github.io/grind-log/

Built with vanilla HTML, CSS and JavaScript in a single `index.html`, with Firebase Firestore for storage and live sync. No framework, no build step.

## What it does

- **Nightly log:** enter reps x sets for each exercise (for example `30 x 10`), plus an optional note.
- **Skip with an excuse:** mark a night as skipped and write why.
- **Streaks and weekly skips:** current streak and skips used this week (2 per week max) are computed from the log.
- **Per-person lanes:** every account has its own colour, streak, exercises and history, and an overview shows everyone side by side.
- **Custom exercises:** add or remove exercises on your own account (at least one must remain).
- **Full history:** a filterable table of every entry, with a date filter and a day-detail view.
- **Live sync:** changes show up for everyone without refreshing (Firestore real-time listeners).
- **Delete account:** type `DELETE` to confirm; removes your account and all your entries.
- **Admin panel:** one hard-coded admin name can delete other accounts.

## The rules baked into the app

- Format is reps x sets.
- 2 skips per week max.
- Log every night.
- 10 sets max per exercise, 6 for pullups.
- All sets of an exercise use the same rep count.

## How it works

- `accounts` collection: one document per person (name, colour, exercise list).
- `logs` collection: one document per person holding their dated entries (`logged` or `skip`).
- Streak = consecutive days with status `logged`, counted back from today (or yesterday if today isn't logged yet).
- The logged-in name is remembered in `localStorage`.

## Run it locally

1. Clone the repo.
2. Open `index.html` in a browser (or serve the folder with `python -m http.server`).

It talks to the project's Firebase backend, so you'll need your own Firebase project if you fork it: create a Firestore database and replace the config object near the top of the script.

## Known limitations

This was a fun project for a small group of friends, and these are things I know are not production-grade:

- **No real authentication.** You type a name and you get that account. It only works if everyone plays fair. Names are case-sensitive.
- **The admin is just a hard-coded name** checked in client-side code, so it is not secure.
- **Firebase config is in the client code.** That is normal for Firebase web apps, but it means access control depends entirely on Firestore security rules, which should be locked down before real use.
- Everything lives in one file; no tests.

## What I'd do next

- Add Firebase Authentication instead of name-only login.
- Tighten Firestore rules so users can only write their own data.
- Split the script into modules and add a few tests for the streak logic.
