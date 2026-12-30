# Ruski Tracker
 
A real-time web app that tracks games, rankings, and seasons for Ruski, a team beer pong game played in a Notre Dame residence hall. Live at [playruski.org](https://playruski.org).
 
Built with vanilla JavaScript and Firebase, with a custom ELO rating system designed for team games with individual scoring.
 
## Features
 
- **Home:** live stats, weekly/monthly/yearly highlights, and leaderboards for rating, cups, win rate, and biggest single-game gain
- **Submit:** log a game with teams, winner, individual scoring, and redemption or overtime results
- **Rankings:** all-time ELO leaderboard
- **Seasons:** ratings reset each season while all-time rankings are kept
- **Players:** career stats and a profile for each player
- **Rules:** the full rulebook, with worked examples of the rating formula
- **Admin:** game moderation, roster management, and tournament mode
 
## Rating system
 
Standard ELO only looks at who won. This version also accounts for how each player performed within their team. Everyone starts at 1000, with no floor or ceiling.
 
| Component | What it does |
|---|---|
| **Cup points** | Regular cup = 10, overtime = 15, redemption = 20 |
| **Performance multiplier** | Scales cup points up or down against a player's expected share (10 ÷ team size) |
| **Win/loss adjustment** | Flat bonus for winners, extra deduction for underperforming losers |
| **Clutch bonus** | Added for winning with a redemption or overtime cup |
| **Penalties** | Deductions for in-game penalties, including -100 for finishing with zero cups |
| **Multi-game bonus** | Scales gains for playing several games in one day |
 
The full formula and worked examples are on the in-app Rules page.
 
## Tech stack
 
There is no build step, bundler, or framework, just static files. See [`PORTING.md`](PORTING.md) for the reasoning.
 
- **Firebase Realtime Database:** stores games, roster, and tournament state, synced live to every visitor. Only `js/data.js` talks to it.
- **three.js r128:** lazy-loaded for the Home page hero only
- **GoatCounter:** cookie-free page views and events (`js/analytics.js`), disabled in test modes and on localhost
- **EmailJS:** loaded and initialized, but not sending mail yet
- **GitHub Pages:** static hosting, deployed from `main`
 
```
index.html          markup shell
css/                tokens, base, components, pages, tournament, motion
js/                 config, util, elo, stats, replay, ui, data (Firebase),
                    router, views/, celebration, tournament, hero, main
modules/            playable mini-game on the Home page
tools/elo-diff.mjs  regression check comparing old and new ELO on live data
```
 
## Running locally
 
There is nothing to install or build.
 
```bash
git clone https://github.com/abelru/ruski-elo.git
cd ruski-elo
python3 -m http.server 8000
```
 
Then open `http://localhost:8000/index.html`.
 
**This connects to the live database, so submit and admin actions are real writes.** To test safely, add one of these to the URL:
 
- `?mock=1` uses fake local data and saves nothing
- `?readonly=1` uses real data with writes blocked
 
## Deployment
 
Push to `main`. GitHub Pages rebuilds automatically, and the site updates within a minute or two.
 
