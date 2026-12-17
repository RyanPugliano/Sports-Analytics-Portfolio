# Expected Wins: Should Ownership Expect a Better or Worse Season?

**Question:** Based on last year's record, should ownership expect a better or worse season?

**Answer:** Plan for a worse season. The 2024 St. Louis Cardinals won 83 games, but their runs scored (672) and runs allowed (719) imply about 76. Among comparable teams that beat their expected wins by 7+ games, the next season's wins averaged 1.25 below their prior-season expected wins, which points to about 75 wins for 2025, with a plausible range of 65–85.

*This is a student exercise using public statistics. It is not affiliated with or endorsed by any club.*

## Contents
- [`memo.pdf`](memo.pdf): decision memo for ownership
- [`notebook.ipynb`](notebook.ipynb): analysis that produces every number and figure in the memo
- [`data/README.md`](data/README.md): data source, schema, and how to obtain it

## Approach
- **Expected wins:** Pythagorean expectation from runs scored and runs allowed. I started with the standard exponent of 1.83 (Baseball-Reference's "Pythagorean Theorem of Baseball") and fitted my own by minimizing mean squared error over exponents 1.8–2.0, which gave 1.833.
- **Cross-check:** a linear regression of wins on run differential gave 76.4 expected wins for the Cardinals.
- **Comparable seasons:** teams that beat their expected wins by 7 or more games, and what happened the following season.
- **Forecast range:** the spread of those teams' outcomes around their expected win totals.

## Key results
- The Cardinals' +7 win gap was the largest of the 30 teams in 2024.
- Of the comparable teams, almost all won fewer games the next year (only one stayed even).
- On average, they won 1.25 fewer games than their prior-season expected wins, so the forecast is about 75.
- About 75% of comparable teams finished within 10 wins of that expected total, giving a 65–85 range.
- The fitted exponent (1.833) is essentially the same as the standard 1.83.

## Limitations
- The model uses only runs scored and allowed. It ignores injuries, free agency, strength of schedule, and how runs were distributed across games.
- The fitted exponent comes from roughly nine full 162-game seasons, so more data could refine it.
- The forecast range rests on [8] comparable teams. That's too few to be precise.

## Reproduce
1. Install the dependencies: `pip install -r requirements.txt` (Tested with Python [version].)
2. Obtain the data as described in [`data/README.md`](data/README.md) and place `mlb_pathway.csv` in `data/raw/`.
3. Run the notebook from this folder:
   ```bash
   jupyter nbconvert --execute notebook.ipynb
   ```

## Notes
I used Claude to help build the year-over-year comparison table and change a plot color. I checked outputs against the source data. This project was completed independently.
