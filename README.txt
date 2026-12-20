FootballGames v2
================

Files:
- index.html
- netlify.toml
- netlify/functions/matches.js

Features:
- Match filters: All, Live, Results, Upcoming
- Automatic match refresh every 2 minutes while viewing matches
- League standings
- Competition selector: Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Champions League
- Baghdad local match times

IMPORTANT DEPLOYMENT NOTE
This project uses a Netlify Function to keep FOOTBALL_DATA_TOKEN private.
A static Netlify Drop upload may publish the page without building/deploying the function.
Deploy the extracted project folder through a Git-connected Netlify build or Netlify CLI.
Do not put the API token in index.html or share it in public.

Netlify environment variable:
FOOTBALL_DATA_TOKEN = your Football-Data.org API token

Data note:
The Football-Data.org free plan may provide delayed scores and does not guarantee real-time live updates.
