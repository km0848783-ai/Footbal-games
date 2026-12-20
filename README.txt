FootballGames v2exports.handler = async (event) => {
  const token = process.env.FOOTBALL_DATA_TOKEN;

  if (!token) {
    return {
      statusCode: 500,
      body: JSON.stringify({
        error: "Football API token is not configured in Netlify."
      })
    };
  }

  const params = event.queryStringParameters || {};
  const competition = String(params.competition || "PL")
    .replace(/[^A-Z0-9]/g, "");

  const type = params.type === "standings"
    ? "standings"
    : "matches";

  const endpoint =
    `https://api.football-data.org/v4/competitions/${competition}/${type}`;

  try {
    const response = await fetch(endpoint, {
      headers: { "X-Auth-Token": token }
    });

    const body = await response.text();

    return {
      statusCode: response.status,
      headers: {
        "Content-Type": "application/json",
        "Cache-Control": "public, max-age=60"
      },
      body
    };
  } catch (error) {
    return {
      statusCode: 502,
      body: JSON.stringify({
        error: "Could not reach the football data service."
      })
    };
  }
};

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
