# Data

Third-party data is not included in this repository. The files below were provided with the course and are described so the analysis can be reproduced with the same or equivalent data.

## Sources
- **Comparable pitchers:** Pitching and People tables from the Lahman Baseball Database (Sean Lahman / SABR), loaded from the `cdalzell/Lahman` GitHub mirror. Accessed 2026-08-25.
- **Subject pitcher:** a fictional player (`Marcus Steele`, `fictional_composite = True`). Not real player data.

## Expected files (place in `data/raw/`)
| File | Description | Inclusion Status |
|---|---|---|
| `pitcher_comparable_seasons.csv` | One row per pitcher-season, 2005–2017 | Not Included |
| `subject_pitcher_history.csv` | Season history of the fictional subject pitcher | Included |

## Schema: pitcher_comparable_seasons.csv

| Column | Type | Meaning |
|---|---|---|
| playerID | string | Lahman player identifier |
| pitcher_name | string | Pitcher's name |
| yearID | int | Season year |
| age | int | Pitcher's age that season |
| IP | float | Innings pitched that season |
| GS | int | Games started |
| G | int | Games pitched |
| BFP | int | Batters faced |
| W | int | Wins |
| L | int | Losses |
| SO | int | Strikeouts |
| BB | int | Walks |
| HR | int | Home runs allowed |
| ERA | float | Earned run average |
| stints* | int | Number of team stints that season |
| IP_prior | float | Innings pitched in the prior season |
| GS_prior | float | Games started in the prior season |
| BFP_prior | float | Batters faced in the prior season |
| IP_next | float | Innings pitched in the following season |
| GS_next | float | Games started in the following season |
| G_next | float | Games pitched in the following season |
| BFP_next | float | Batters faced in the following season |
| next_season_status* | string | Status of the pitcher in the following season, either played in mlb or didn't play in mlb |

## Processing
1. Filter to ages 29–33.
2. Assign each pitcher-season to a prior-season IP cohort.
3. Mark as available if IP ≥ 150 in each of the next two seasons.
4. Exclude 2018–2019 (two-year window overlaps 2020).

Lahman data is licensed CC BY-SA 3.0 (verify at the source). The Lahman data is not redistributed here.
