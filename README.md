# Chinese Memory Arena — GitHub Pages (Zero Setup)

## Deploy

1. Create a GitHub repository.
2. Upload **all files in this folder** to the repository root. Make sure `index.html` is at the root, not inside another folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Open the Pages URL shown by GitHub.

No Supabase project, API key, database, environment variable, build command, or code edit is required.

## What works

- 10 vocabulary categories / 100 words
- 5-second ready countdown
- Memorize 10 words for 30 seconds
- 5-second transition countdown
- 5-question recall round (up to 5 minutes)
- Score calculation and F–SSS ranks
- Result summary and replay with the same team name; the next round chooses a different category and shuffles the vocabulary
- Local statistics, leaderboard, and history
- Responsive layout for phones and desktop

## Important data note

Scores and history are saved in the browser's local storage on the device that played. GitHub Pages is a static host; without a shared backend, accounts, or another data service, scores cannot be combined across different devices or browsers. Clearing browser data can remove local scores. Use the same browser and same Pages URL to retain them.

## Dependencies

The game has no backend dependency. Google Fonts and the optional confetti animation are loaded from public CDNs; if those services are unavailable, the game itself still works with local fallback fonts and without confetti.
