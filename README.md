# Earth vs Aliens: T20 Team Selection Dashboard

A Power BI dashboard that picks a balanced T20 playing XI from player performance data. Players are grouped by the role they play, compared on batting and bowling metrics, and the final eleven are chosen on one page that shows how the team performs together.

The story: Earth has been challenged to a T20 by aliens. Instead of picking players on gut feeling, this dashboard picks them on numbers.


## What the dashboard does

| Page | Purpose |
|------|---------|
| **Power Hitters / Openers** | Who should open: runs, strike rate, boundary %, batting position |
| **Anchors / Middle Order** | Reliable middle-order batters: runs, balls faced, strike rate, batting position |
| **Finishers / Lower Order Anchors** | Late-innings options: total runs, balls faced, strike rate, bowling style |
| **All Rounders / Lower Middle Order** | Players who contribute with both bat and ball |
| **Specialist Fast Bowlers / Tail End** | Pace options: wickets, bowling average, economy, balls bowled |
| **Final 11** | Tick any 11 players and see the team's combined strike rate, batting average, balls faced, bowling strike rate, bowling average, economy, and dot-ball % |
| **Player Details** | One player's bio, plus match-by-match batting and bowling performance |

Each role page has a ranked player table, four trend charts over time, and a scatter plot for comparing players on two metrics at once.

![Final 11 page]

## Data preparation (Power Query)

- Cleaned and transformed the raw player and match data before modelling
- Fixed broken player image links by adding a conditional column (`image_new`) with direct image URLs, set as an Image URL field so photos display in the report
- Prepared batting and bowling summary tables for use in the report

## Data model

| Table | Contents |
|-------|----------|
| `dim_players` | name, team, battingStyle, bowlingStyle, playingRole, description, image, image_new |
| `fact_batting_summary` | per-player, per-match batting records |
| `fact_bowling_summary` | per-player, per-match bowling records |
| `dim_match_summary` | match details (match id, date, stage, teams, winner) |

Metrics shown across the pages (strike rate, batting average, boundary %, average balls faced, economy, bowling average, bowling strike rate, dot-ball %) are built as DAX measures.

## A few findings

- Suryakumar Yadav has the highest strike rate among the batters shown: 189.68
- Anrich Nortje has the best economy among the fast bowlers shown: 5.37 runs per over
- Sam Curran took the most wickets among the fast bowlers shown: 13
- Virat Kohli scored 296 runs in 6 innings, the most on the Power Hitters page

## The selected Final 11

Jos Buttler, Alex Hales, Virat Kohli, Suryakumar Yadav, Glenn Maxwell, Marcus Stoinis, Rashid Khan, Sam Curran, Shaheen Shah Afridi, Anrich Nortje, Josh Little

## Design

A custom dark theme built for readability: navy background (`#1D1D2E`), teal header and panels (`#105959`), and gold and yellow accents for calls to action. Custom page backgrounds, icons, and a navigation bar link the role pages together.

## Limitations and next steps

- **Small sample:** most players have only 3 to 8 innings in the data, so the numbers are a snapshot, not a verdict
- **Data window:** the trend charts cover 16 Oct to 13 Nov
- **To review:** the Batting Average measure used in the role-page tables and scatter plots needs checking, because it currently matches total runs for several players
- **Planned:** a single dynamic Player Details page that updates for whichever player is selected

## Tech stack

Power BI Desktop · Power Query · DAX

## Repository contents

```
├── README.md
├── T20_cricket.pbix
├── T20_cricket.pdf
```

## How to open

Download the `.pbix` file and open it in Power BI Desktop (Windows). The PDF has every page if you just want a quick look.

## Credits

Player photos and biography text belong to their respective owners and are shown for portfolio purposes only.

## Author

**Gayathri**
[LinkedIn](https://www.linkedin.com/in/gayathri-akuthota-06773a2a5) · [GitHub](https://github.com/Gayithri1509)
