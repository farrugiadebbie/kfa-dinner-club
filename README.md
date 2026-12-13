# KFA Dinner Club

The club's installable app: restaurant wishlist, ratings, leaderboard, map and "pick our next dinner".

- The app is a static site served by GitHub Pages. Install it from the browser menu ("Install app" / "Add to Home Screen").
- Data lives in the club's Google Sheet. The app talks to the Apps Script attached to that Sheet (Code.gs, kept in the Sheet and not in this repo because it holds the passcode), whose web app URL goes in `config.js`.
- Club data is protected by the club passcode, which is checked by the Apps Script.
- Avatars are in `avatars/`, icons in `icons/`.
