# AI Football Predictions

AI analyses of football matches, with the reasoning behind every pick and a public record of how past picks turned out.

Built on the [AI Sports Predictions API](https://www.aisportspredictionsapi.com/), which collects the match data and runs the AI analysis.

[Website](https://www.predictiifootball.com/) ·
[Statistics](https://www.predictiifootball.com/statistics) ·
[How it works](https://www.predictiifootball.com/about) ·
[llms.txt](https://www.predictiifootball.com/llms.txt)

![Home page of AI Football Predictions](screenshots/home.jpg)

This repository only presents the project. The source code is private.

## What you get

* **Match analysis.** A written analysis for each match: form, head to head, table, team stats, lineups, missing players and risks. Reading it in full needs a free account.
* **AI daily ticket.** A ticket built each day from the matches the AI is most confident about.
* **Bet of the day.** The single bet the AI trusts most that day.
* **AI picks.** Picks for the other matches, each with a confidence level and a reason.
* **Statistics.** How past picks turned out, correct or missed, day by day.

![Match page with the score and the AI analysis](screenshots/match.jpg)

## How the AI works

Before writing anything, the AI reads the match details, the league table, a full season of team stats, past meetings, a comparison of the two teams, the squads and player stats, injuries and suspensions, the lineups once they are announced, and the odds.

It works out its own probability for each outcome first. Only then does it look at the bookmaker odds and compare. Every number comes with the reason behind it.

On match day, odds are refreshed every hour and lineups are checked every 5 minutes. When the official lineups arrive, usually 20 to 40 minutes before kickoff, the AI writes a new analysis with the real teams. The earlier one stays available, so you can see what changed.

![The analysis of a match, laid out as a book](screenshots/analysis.jpg)

## Track record

The [Statistics](https://www.predictiifootball.com/statistics) page covers the last 7 and 30 days and counts misses as well as hits. You can also compare the analyses written before the lineups with those written after. The screenshot is from 22 December 2026, so the numbers on the site will be different.

![Statistics page](screenshots/statistics.jpg)

## Coverage

* 35 competitions in 13 countries
* 12 languages, for the site and for the analyses: English, Romanian, Spanish, Italian, French, German, Dutch, Portuguese (Portugal), Portuguese (Brazil), Turkish, Danish and Swedish

## Virtual coins

You can test your own picks, or the AI's, with virtual coins. New accounts get 1000 coins, and there is a daily gift of 50 to 500. The coins have no real value and cannot be cashed out. The site does not take bets with real money.

## For developers

The site runs on the [AI Sports Predictions API](https://www.aisportspredictionsapi.com/), made by the same team. It offers the same data and analyses over REST and MCP. Documentation and examples are in [aisportspredictions-api-docs](https://github.com/gabrielpetrutbadicioiu/aisportspredictions-api-docs).

The website is built with React and TypeScript. It shares its logic with the mobile apps through Kotlin Multiplatform. The backend is built with Java and Spring Boot, and is presented in [ai-football-predictions-backend](https://github.com/gabrielpetrutbadicioiu/ai-football-predictions-backend).

## Limitations

A prediction is a probability, not a promise. The AI can be wrong, and football always has surprises. Nothing on the site is betting advice, and you must be at least 18 to use it.

[Terms of Service](https://www.predictiifootball.com/terms) ·
[Privacy Policy](https://www.predictiifootball.com/privacy)

## Copyright

AI Football Predictions is proprietary software. All rights reserved.
