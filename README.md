# Courtside Fantasy

Courtside Fantasy is a private, mobile-first companion app for one Yahoo Fantasy Basketball league. It's a personal, non-commercial project with one user: me.

## What it does

- Shows my weekly head-to-head matchup, category by category, with projections.
- Shows league standings and every matchup of the week.
- Shows my roster with daily lineups, games left and recent stats.
- Lets me browse and compare players: season, last 7/14/30 days, game logs and news.

## How it uses the Yahoo Fantasy Sports API

| | |
| --- | --- |
| Access | Read-only (OAuth scope `fspt-r`), signed in with my own Yahoo account |
| Scope | One league that I play in. No other leagues or users. |
| Data read | League settings, standings, scoreboard and matchups, team rosters, player stats and ownership, league transactions |
| Frequency | One sync per day, about 100–300 calls |
| Storage | Kept on my own computer and shown in a private page only I can open |
| Sharing | None. No redistribution, resale, ads or public release. |
| Write access | Not needed or requested |

Courtside Fantasy isn't affiliated with or endorsed by Yahoo. Yahoo Fantasy Sports data belongs to Yahoo and is used under the Yahoo Fantasy Sports API terms.
