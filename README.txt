FootballGames v2

Project files:
- index.html
- netlify.toml
- netlify/functions/matches.js

Deploy:
1. Upload the CONTENTS of this extracted folder to the root of your GitHub repository (not the ZIP file).
2. In Netlify, import/link that GitHub repository and deploy it.
3. In Netlify site environment variables, set FOOTBALL_DATA_TOKEN to your Football-Data.org API token. Never put the token in public files or chat.
4. Trigger a new deploy after adding/changing the environment variable.

Features: match filters, competition selector, standings, Baghdad local time, two-minute match refresh.
The Football-Data.org free plan may delay scores and does not guarantee real-time updates.
