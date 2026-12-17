# Data

No data is included in this repository. The file was provided with the course and is described here so the analysis can be reproduced with the same or equivalent data.

## Source
Team season statistics from the Lahman Baseball Database (Sean Lahman / SABR), provided by the course as `mlb_pathway.csv`. Accessed 2026-09-29. Used unmodified.

## Expected file (place in `data/raw/`)
| File | Description |
|---|---|
| `mlb_pathway.csv` | Team-season records and runs scored/allowed |

The `data/raw/` folder doesn't exist in a fresh clone. Create it inside this project folder.

## Schema: mlb_pathway.csv

| Column | Type | Meaning |
|---|---|---|
| season | int | Season year |
| league | string | League (for example AL or NL) |
| franchID | string | Lahman franchise identifier |
| team_name | string | Team name |
| games | int | Games played |
| wins | int | Wins |
| losses | int | Losses |
| runs_for | int | Runs scored |
| runs_against | int | Runs allowed |
| win_pct | float | Winning percentage (wins / games) |

## Processing
1. Compute Pythagorean expected wins with the standard exponent (1.83) and a fitted exponent (1.833).
2. Fit a linear regression of wins on run differential for a second expectation.
3. Select seasons where a team beat its expected wins by 7+ games and compare the following season.

Lahman data is licensed CC BY-SA 3.0 (verify at the source). It is not redistributed here.
