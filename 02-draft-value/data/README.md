# Data

No data is included in this repository. The file was provided with the course and is described here so the analysis can be reproduced with the same or equivalent data.

## Source
NFL draft picks from the `draft_picks` release in the `nflverse/nflverse-data` repository, which mirrors Pro-Football-Reference draft data. Downloaded 2026-08-25 and frozen for course use. Not redistributed here.

## How to obtain
This file is an extract of the nflverse `draft_picks` data (draft classes 2000–2020), prepared for the course with renamed columns and a derived `career_maturity` field. To build an equivalent, download `draft_picks` from nflverse (for example with `nflreadr` in R or `nfl_data_py` in Python), keep the 2000–2020 classes, rename the columns to match the schema below, and derive `career_maturity` as 10+ seasons since the draft. The instructor's exact preparation steps are not documented here.

## Expected file (place in `data/raw/`)
| File | Description |
|---|---|
| `historical_draft_outcomes.csv` | One row per draft pick, 2000–2020 classes |

The `data/raw/` folder doesn't exist in a fresh clone. Create it inside the `02-draft-value/` folder.

## Schema: historical_draft_outcomes.csv (belongs in 02-draft-value/data/raw/)

| Column | Type | Meaning |
|---|---|---|
| season | int | Draft year |
| round | int | Draft round |
| pick | int | Overall pick number |
| team | string | Team that made the pick |
| player_name | string | Player's name |
| position | string | Position drafted at |
| college | string | College attended |
| career_seasons_started | int | Seasons in which the player was a starter |
| weighted_career_av | float | Career weighted Approximate Value (Pro-Football-Reference's AV metric); the value measure used in this analysis |
| career_games | float | Career games played |
| career_probowls | int | Career Pro Bowl selections |
| career_allpro_selections | int | Career All-Pro selections |
| last_season_played | float | Last season the player appeared; missing if unknown or still active |
| career_maturity | string | Whether the career is "mature" (10+ seasons since the draft) or "partial" |

## Processing
1. Keep picks with 10+ seasons since the draft ("mature" careers).
2. Compute average career weighted AV for each pick number.
3. 3. Fit an exponential decay curve (and a 9-pick moving average as a check).
4. Value each decision against holding the pick.
