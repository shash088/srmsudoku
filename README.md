# SRM Sudoku Arena

A multiplayer Sudoku game for SRM students, with daily challenges, weekly tournaments and live friend rooms.

**Play:** https://srmsudoku.web.app

> A student project, not an official SRM service.

## Features

- 4×4, 6×6 and 9×9 grids, in Classic and Killer Sudoku
- Six levels: Easy, Medium, Hard, Expert, Master, Extreme
- Timer modes: Competitive, Regular, Relaxed
- Checking modes: Strict, Regular, Helpful
- Pencil notes, erase, undo, redo, hints, restart
- Daily challenge with streaks and a 5-round weekly tournament
- Awards, stats and a shared leaderboard
- Friend rooms with a 6-letter code, live progress and chat
- A unique player ID for every player
- Word filter that replaces rude names and chat words with `****`
- Sound effects and animations

## Sign in

1. Enter your `@srmist.edu.in` email and choose a password (6 or more characters).
2. Press **Create account**.
3. Click the verification link in your email (check Spam too).
4. Return to the game and press **Sign in**.

Forgot your password? Type your email and press **Forgot password**.

## Built with

- HTML, CSS and JavaScript in a single file
- Firebase Authentication, Cloud Firestore and Firebase Hosting

## Deploy your own copy

You need [Node.js](https://nodejs.org) and a Firebase project.

1. In Firebase, enable **Email/Password** sign-in and create a Firestore database.
2. Put your own Firebase config in `public/index.html`.
3. Set your site name in `firebase.json` and your project ID in `.firebaserc`.
4. Run:

```
npx firebase-tools login
npx firebase-tools deploy
```

## Project files

```
public/index.html   the game
firestore.rules     database access rules
firebase.json       hosting settings
.firebaserc         Firebase project ID
```

## Security

- Only verified `@srmist.edu.in` accounts can read or write game data.
- The Firebase web config is public by design. Never commit app passwords or service account keys.
- Scores are calculated in the browser, so they can be faked. Don't use the leaderboard for prizes.
